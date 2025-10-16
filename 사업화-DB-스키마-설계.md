# 🎯 Traveling 최종 DB 스키마 설계

## 사용자 시나리오 기반 - 단순하고 명확하게

---

## 📋 목차

0. [현황 분석](#0-현황-분석)
1. [핵심 개념](#1-핵심-개념)
2. [DB 테이블 목록](#2-db-테이블-목록)
3. [테이블 상세 설계](#3-테이블-상세-설계)
4. [사용자 시나리오별 DB 흐름](#4-사용자-시나리오별-db-흐름)
5. [제거된 기능과 이유](#5-제거된-기능과-이유)
6. [마이그레이션 계획](#6-마이그레이션-계획)

---

## 0. 현황 분석

### 0.1 현재 구현된 기능

✅ **운영 중인 핵심 기능**

```
1. AI 기반 여행 계획 생성
   - GPT API 연동
   - 자동 일정 생성
   - 초안(Draft) 저장 기능

2. 여행 일정 관리
   - Itinerary (일차별 일정)
   - Activity (활동별 상세 정보)
   - 일정 수정/삭제

3. 사용자 인증 및 관리
   - JWT 기반 인증
   - Firebase 소셜 로그인
   - 사용자 프로필 관리

4. 소셜 기능
   - 여행 계획 좋아요
   - 여행 후기 작성
   - 후기 댓글
   - 사용자 팔로우/팔로잉

5. 푸시 알림
   - FCM 토큰 관리
   - 실시간 알림 발송
```

### 0.2 현재 DB 테이블 구조

```
✅ 기존 운영 중인 테이블 (11개)

[사용자 관리]
├── users (사용자)
│   ├── id, nickname, email, password
│   ├── profile_image_url
│   ├── preferred_travel_style
│   ├── fcm_token
│   └── favorite_destinations

[여행 계획]
├── travel_plan (여행 계획)
│   ├── id, title, country, city
│   ├── start_date, end_date
│   ├── user_id (작성자)
│   ├── status (PUBLISHED, DELETED)
│   ├── like_count, view_count
│   └── deleted_at
│
├── draft_travel_plan (임시 여행 계획)
│   ├── AI 생성 후 확정 전 상태
│   └── travel_plan으로 변환 가능
│
├── itinerary (일정)
│   ├── day (몇째 날)
│   ├── date, location
│   └── travel_plan_id 또는 draft_travel_plan_id
│
└── itinerary_activity (활동)
    ├── title, description
    ├── location_name, cost
    ├── notes, order_index
    └── itinerary_id

[여행 스타일/관심사]
├── travel_style (여행 스타일)
│   └── name (Adventure, Relaxation 등)
│
└── interest (관심사)
    └── name (Food, Culture 등)

[소셜 기능]
├── plan_like (계획 좋아요)
│   ├── user_id
│   └── travel_plan_id
│
├── trip_review (여행 후기)
│   ├── travel_plan_id
│   ├── user_id, content, rating
│   └── created_at
│
├── review_comment (후기 댓글)
│   ├── trip_review_id
│   ├── user_id, content
│   └── created_at
│
├── review_like (후기 좋아요)
│   ├── trip_review_id
│   └── user_id
│
└── user_follow (팔로우)
    ├── follower_id (팔로우하는 사람)
    └── following_id (팔로우받는 사람)
```

### 0.3 최신 마이그레이션 상태

```sql
-- 최근 Flyway 마이그레이션 히스토리 (V2 ~ V11)

V2__fix_add_order_index.sql
  → itinerary_activity에 order_index 추가

V3__drop_accommodation_and_transportation.sql
  → 초기 복잡한 테이블 제거

V4__drop_restaurant_recommendation.sql
  → 레스토랑 추천 테이블 제거

V5__create_draft_travel_plan_and_update_relations.sql
  → 임시 여행 계획 테이블 생성

V6__add_day_to_itinerary_and_address_notes_to_activity.sql
  → 일정에 day 필드, 활동에 notes 추가

V7__add_fcm_token_and_anonymous_user.sql
  → FCM 토큰 및 익명 사용자 지원

V8__rename_address_to_search_keyword_in_itinerary_activity.sql
  → 주소 → 검색 키워드로 리네임

V9__drop_search_keyword_column_from_itinerary_activity.sql
  → 검색 키워드 컬럼 제거

V10__fix_add_created_at.sql
  → created_at 필드 수정

V11__fix_type_description_from_itinerary_activity.sql
  → description 타입 수정

→ 다음 마이그레이션: V12부터 시작
```

### 0.4 현재 상태 평가

#### ✅ 잘 구축된 부분

```
1. 기본 기능 완성도 높음
   - AI 여행 계획 생성 ✅
   - 일정 관리 완성 ✅
   - 소셜 기능 구현 ✅

2. 인증/보안 안정적
   - JWT 인증 ✅
   - Firebase 연동 ✅
   - 사용자 관리 ✅

3. DB 구조 단순하고 명확
   - 정규화 잘 되어 있음
   - 관계 설정 적절
   - 인덱스 최적화 필요 시 추가 가능
```

#### 🔧 추가 필요한 부분

```
1. 그룹 여행 기능 없음 ❌
   → travel_participant 테이블 필요
   → invitation_link 테이블 필요
   → "혼자/그룹" 구분 없음

2. 공동저금 기능 없음 ❌
   → travel_fund 테이블 필요
   → fund_participant 테이블 필요
   → fund_transaction 테이블 필요
   → PG 연동 필요

3. 여행 계획 소유자 개념 부족
   → travel_plan.owner_user_id 필요
   → 현재는 user_id만 있음
   → 참여자 구분 불가능

4. 제휴 링크 기능 없음 ❌
   → 수익화 모델 부재
   → 제휴사 관리 테이블 필요
```

### 0.5 수정 전략

#### 🎯 Phase 1: 기존 테이블 수정 (최소 영향)

```sql
-- travel_plan 테이블 확장
ALTER TABLE travel_plan ADD COLUMN:
  - owner_user_id (방장 개념)
  - trip_type (SOLO/GROUP)
  - has_fund (공동저금 여부)
  - participant_count (참여자 수)
  - estimated_budget (예상 예산)
  - budget_per_person (1인당 비용)
  - visibility (PRIVATE/PUBLIC)

→ 기존 데이터 영향 없음
→ 기존 API 호환 가능
→ 새 기능만 추가
```

#### 🆕 Phase 2: 신규 테이블 추가 (독립적)

```
1주차: 참여자 관리
  - travel_participant
  - invitation_link

2주차: 공동저금
  - travel_fund
  - fund_participant
  - fund_transaction
  - participant_nudge

3주차: 제휴 링크
  - affiliate_partner
  - affiliate_link
  - affiliate_click

→ 기존 기능에 영향 없음
→ 점진적 배포 가능
→ 롤백 쉬움
```

#### 🔄 Phase 3: 데이터 마이그레이션

```sql
-- 기존 여행 계획 → 새 구조
1. owner_user_id = user_id로 복사
2. 모든 계획의 방장을 travel_participant에 등록
3. trip_type = 'SOLO' (기본값)
4. has_fund = FALSE (기본값)
5. participant_count = 1 (기본값)

→ 기존 사용자 경험 유지
→ 신규 기능 활성화 준비
```

---

## 1. 핵심 개념

### 🎯 서비스의 명확한 역할

```
Traveling = 여행을 위한 공동 저금통

✅ 우리가 제공하는 것:
   - AI 기반 여행 계획 자동 생성
   - 친구들과 함께 쓰는 공동 저금통
   - 실시간 모금 현황 추적
   - 목표 달성 시 알림

❌ 우리가 하지 않는 것:
   - 숙소/항공권 예약 대행
   - 항목별 비용 관리
   - 실제 여행 상품 판매

핵심:
- 모인 돈을 "어떻게 쓸지"는 사용자가 결정
- 우리는 "함께 모으기"만 도와줌
- 여행 취소 = 100% 환불 (당연!)
```

### 🔑 핵심 원칙

1. **간단함이 최고**

   - 복잡한 정산 기능 없음
   - 영수증 업로드 없음
   - 공동 비용만 모금

2. **명확한 역할**

   - 방장(OWNER)이 모든 권한
   - 참여자(MEMBER)는 제한된 권한
   - 권한 부여는 방장 재량

3. **유연한 구조**
   - 혼자 → 그룹 전환 가능
   - 일반 여행 → 공동저금 활성화 가능
   - 나중에 참여자 추가 가능

---

## 2. DB 테이블 목록

### 기존 테이블 (유지)

```
✅ users (사용자)
✅ travel_plan (여행 계획) - 수정
✅ itinerary (일정)
✅ itinerary_activity (활동)
✅ travel_style (여행 스타일)
✅ interest (관심사)
✅ plan_like (계획 좋아요)
✅ trip_review (여행 후기)
✅ review_comment (후기 댓글)
✅ review_like (후기 좋아요)
✅ user_follow (팔로우)
```

### 신규 테이블 (추가)

```
🆕 travel_participant (여행 참여자) - 핵심!
🆕 invitation_link (초대 링크)
🆕 travel_fund (여행 펀드)
🆕 fund_participant (펀드 참여자)
🆕 fund_transaction (펀드 거래)
🆕 participant_nudge (찌르기 기록) - 재미 요소!
```

### 제휴 링크 테이블 (수익화)

```
🆕 affiliate_partner (제휴사)
🆕 affiliate_link (제휴 링크)
🆕 affiliate_click (클릭 추적)
```

### ❌ 제거된 테이블

```
❌ travel_expense (여행 지출) - 불필요
❌ expense_settlement (정산) - 불필요
❌ travel_plan_analytics (통계) - 나중에
❌ destination_popularity (인기도) - 나중에
```

---

## 3. 테이블 상세 설계

### 3.1 travel_plan (여행 계획) - 수정

```sql
CREATE TABLE travel_plan (
    id BIGSERIAL PRIMARY KEY,

    -- 기본 정보
    title VARCHAR(200) NOT NULL,
    country VARCHAR(100) NOT NULL,
    city VARCHAR(100) NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,

    -- 소유자 (방장)
    owner_user_id BIGINT NOT NULL,

    -- 여행 유형
    trip_type VARCHAR(20) NOT NULL DEFAULT 'SOLO',
    -- SOLO: 혼자, GROUP: 그룹 (2명 이상)

    -- 예산 정보
    estimated_budget DECIMAL(12, 2),
    budget_per_person DECIMAL(12, 2),  -- 1인당 예상 비용
    budget_currency VARCHAR(3) DEFAULT 'KRW',

    -- 공동저금 여부
    has_fund BOOLEAN DEFAULT FALSE,

    -- 여행 상태
    status VARCHAR(20) NOT NULL DEFAULT 'DRAFT',
    -- DRAFT: 초안
    -- ACTIVE: 활성 (친구 초대 가능)
    -- FUNDING: 공동저금 진행 중
    -- FUNDED: 목표 달성
    -- READY: 여행 준비 완료
    -- ONGOING: 여행 중
    -- COMPLETED: 여행 완료
    -- CANCELLED: 취소

    -- 공개 설정
    visibility VARCHAR(20) DEFAULT 'PRIVATE',
    -- PRIVATE: 비공개 (참여자만)
    -- PUBLIC: 전체 공개

    -- 통계
    view_count INT DEFAULT 0,
    like_count INT DEFAULT 0,
    participant_count INT DEFAULT 1,  -- 참여자 수

    -- 감사 필드
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP,

    FOREIGN KEY (owner_user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE INDEX idx_travel_plan_owner ON travel_plan(owner_user_id);
CREATE INDEX idx_travel_plan_status ON travel_plan(status);
CREATE INDEX idx_travel_plan_type ON travel_plan(trip_type);
CREATE INDEX idx_travel_plan_dates ON travel_plan(start_date, end_date);
```

### 3.2 travel_participant (여행 참여자) - 신규 핵심!

```sql
CREATE TABLE travel_participant (
    id BIGSERIAL PRIMARY KEY,
    travel_plan_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,

    -- 역할
    role VARCHAR(20) NOT NULL DEFAULT 'MEMBER',
    -- OWNER: 방장
    -- MEMBER: 일반 참여자

    -- 권한 (방장이 부여)
    can_edit_itinerary BOOLEAN DEFAULT FALSE,     -- 일정 수정 권한
    can_invite_others BOOLEAN DEFAULT FALSE,      -- 친구 초대 권한

    -- 초대 정보
    invited_by_user_id BIGINT,
    invitation_code VARCHAR(100),

    -- 참여 상태
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    -- PENDING: 리더 승인 대기 중 🔒
    -- ACTIVE: 승인 완료 (활성)
    -- LEFT: 자진 탈퇴
    -- KICKED: 강제 퇴장
    -- REJECTED: 리더가 거절

    -- 알림 설정
    notification_enabled BOOLEAN DEFAULT TRUE,

    -- 메모 (방장이 참여자에 대해 메모)
    note TEXT,

    -- 감사 필드
    invited_at TIMESTAMP,
    joined_at TIMESTAMP,
    approved_at TIMESTAMP,  -- 리더 승인 시간
    approved_by_user_id BIGINT,  -- 승인한 사람 (보통 OWNER)
    left_at TIMESTAMP,

    FOREIGN KEY (travel_plan_id) REFERENCES travel_plan(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (invited_by_user_id) REFERENCES users(id) ON DELETE SET NULL,
    FOREIGN KEY (approved_by_user_id) REFERENCES users(id) ON DELETE SET NULL,

    UNIQUE(travel_plan_id, user_id)  -- 한 여행에 한 번만 참여
);

CREATE INDEX idx_participant_plan ON travel_participant(travel_plan_id);
CREATE INDEX idx_participant_user ON travel_participant(user_id);
CREATE INDEX idx_participant_role ON travel_participant(role);
CREATE INDEX idx_participant_status ON travel_participant(status);
```

### 3.3 invitation_link (초대 링크) - 신규

```sql
CREATE TABLE invitation_link (
    id BIGSERIAL PRIMARY KEY,
    travel_plan_id BIGINT NOT NULL,

    -- 초대 코드 (8자리 랜덤)
    invitation_code VARCHAR(100) NOT NULL UNIQUE,
    -- 예: JEJU2026XYZ

    -- 초대 URL
    invitation_url TEXT NOT NULL,
    -- 예: https://traveling.app/join/JEJU2026XYZ

    -- 생성자 (보통 방장)
    created_by_user_id BIGINT NOT NULL,

    -- 제한 설정
    max_participants INT,  -- 최대 참여 인원
    current_uses INT DEFAULT 0,  -- 현재 사용 횟수
    expires_at TIMESTAMP,  -- 만료 시간

    -- 🔒 보안 설정 (리더 승인 모드)
    require_approval BOOLEAN DEFAULT TRUE,  -- 리더 승인 필요 여부

    -- 상태
    is_active BOOLEAN DEFAULT TRUE,

    -- 감사 필드
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deactivated_at TIMESTAMP,

    FOREIGN KEY (travel_plan_id) REFERENCES travel_plan(id) ON DELETE CASCADE,
    FOREIGN KEY (created_by_user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE INDEX idx_invitation_code ON invitation_link(invitation_code);
CREATE INDEX idx_invitation_plan ON invitation_link(travel_plan_id);
CREATE INDEX idx_invitation_active ON invitation_link(is_active, expires_at);
```

### 3.4 travel_fund (여행 펀드) - 신규

```sql
CREATE TABLE travel_fund (
    id BIGSERIAL PRIMARY KEY,
    travel_plan_id BIGINT NOT NULL UNIQUE,  -- 1:1 관계

    -- 펀드 이름
    fund_name VARCHAR(200) NOT NULL,
    description TEXT,

    -- 목표 금액
    target_amount DECIMAL(12, 2) NOT NULL DEFAULT 0.00,
    current_amount DECIMAL(12, 2) NOT NULL DEFAULT 0.00,
    currency VARCHAR(3) DEFAULT 'KRW',

    -- 가상계좌 정보 (PG사 발급)
    virtual_account_number VARCHAR(50),
    virtual_account_bank VARCHAR(50),
    virtual_account_holder VARCHAR(100),
    pg_provider VARCHAR(50),  -- 'TOSS', 'STRIPE', 'NICE'
    pg_account_id VARCHAR(200),  -- PG사 계정 ID

    -- 펀드 상태
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    -- ACTIVE: 모금 중
    -- ACHIEVED: 목표 달성
    -- FAILED: 기한 내 미달성
    -- CANCELLED: 취소됨
    -- REFUNDED: 환불 완료

    -- 기한
    deadline_date DATE,

    -- 초과 금액 처리
    allow_surplus BOOLEAN DEFAULT TRUE,  -- 초과 입금 허용 여부
    surplus_amount DECIMAL(12, 2) DEFAULT 0.00,  -- 초과 금액

    -- 통계
    total_deposits INT DEFAULT 0,  -- 총 입금 횟수

    -- 감사 필드
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    achieved_at TIMESTAMP,  -- 목표 달성 시간
    cancelled_at TIMESTAMP,

    FOREIGN KEY (travel_plan_id) REFERENCES travel_plan(id) ON DELETE CASCADE
);

CREATE INDEX idx_fund_plan ON travel_fund(travel_plan_id);
CREATE INDEX idx_fund_status ON travel_fund(status);
CREATE INDEX idx_fund_deadline ON travel_fund(deadline_date);
```

### 3.5 fund_participant (펀드 참여자) - 신규

```sql
CREATE TABLE fund_participant (
    id BIGSERIAL PRIMARY KEY,
    fund_id BIGINT NOT NULL,
    participant_id BIGINT NOT NULL,  -- travel_participant.id 참조

    -- 개인 목표 금액 (1/N 자동 분배)
    personal_goal DECIMAL(12, 2) NOT NULL DEFAULT 0.00,
    -- 💡 1/N 자동 분배: 모든 참여자 동일 금액
    -- 예: 전체 600만원 ÷ 6명 = 각자 100만원

    -- 실제 입금 금액 (자유 입금)
    personal_current DECIMAL(12, 2) NOT NULL DEFAULT 0.00,
    -- 💡 자유 입금: 목표보다 적게/많게 입금 가능
    -- 예: 목표 100만원 → 80만원 입금 (80%) ✅
    --     목표 100만원 → 120만원 입금 (120%) ✅

    -- 참여 상태
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    -- ACTIVE: 활성
    -- ACHIEVED: 개인 목표 달성 (100% 이상)
    -- LEFT: 탈퇴

    -- 통계
    deposit_count INT DEFAULT 0,
    last_deposit_at TIMESTAMP,
    first_deposit_at TIMESTAMP,

    -- 목표 달성
    goal_achieved_at TIMESTAMP,

    -- 감사 필드
    joined_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    left_at TIMESTAMP,

    FOREIGN KEY (fund_id) REFERENCES travel_fund(id) ON DELETE CASCADE,
    FOREIGN KEY (participant_id) REFERENCES travel_participant(id) ON DELETE CASCADE,

    UNIQUE(fund_id, participant_id)
);

CREATE INDEX idx_fund_participant_fund ON fund_participant(fund_id);
CREATE INDEX idx_fund_participant_status ON fund_participant(status);
```

### 3.6 fund_transaction (펀드 거래) - 신규

```sql
CREATE TABLE fund_transaction (
    id BIGSERIAL PRIMARY KEY,
    fund_id BIGINT NOT NULL,
    fund_participant_id BIGINT NOT NULL,

    -- 거래 유형
    transaction_type VARCHAR(20) NOT NULL,
    -- DEPOSIT: 입금
    -- REFUND: 환불

    -- 금액
    amount DECIMAL(12, 2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'KRW',

    -- 결제 정보
    payment_method VARCHAR(50),  -- 'BANK_TRANSFER', 'CARD'
    pg_transaction_id VARCHAR(200),  -- PG사 거래 ID

    -- 입금자 정보 (가상계좌 입금 시)
    depositor_name VARCHAR(100),

    -- 거래 상태
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    -- PENDING: 확인 대기
    -- COMPLETED: 완료
    -- FAILED: 실패
    -- REFUNDED: 환불됨

    -- 메모
    memo TEXT,

    -- 시간
    transaction_date TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP,

    FOREIGN KEY (fund_id) REFERENCES travel_fund(id) ON DELETE CASCADE,
    FOREIGN KEY (fund_participant_id) REFERENCES fund_participant(id) ON DELETE CASCADE
);

CREATE INDEX idx_transaction_fund ON fund_transaction(fund_id);
CREATE INDEX idx_transaction_participant ON fund_transaction(fund_participant_id);
CREATE INDEX idx_transaction_date ON fund_transaction(transaction_date DESC);
CREATE INDEX idx_transaction_status ON fund_transaction(status);
```

### 3.7 participant_nudge (찌르기) - 신규 재미 요소!

```sql
CREATE TABLE participant_nudge (
    id BIGSERIAL PRIMARY KEY,
    fund_id BIGINT NOT NULL,

    -- 찌른 사람
    sender_participant_id BIGINT NOT NULL,

    -- 찔린 사람
    receiver_participant_id BIGINT NOT NULL,

    -- 메시지
    message TEXT,

    -- 찔린 시점의 진행률 (기록용)
    receiver_progress_rate DECIMAL(5, 2),  -- 예: 50.00 (50%)

    -- 시간
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (fund_id) REFERENCES travel_fund(id) ON DELETE CASCADE,
    FOREIGN KEY (sender_participant_id) REFERENCES fund_participant(id) ON DELETE CASCADE,
    FOREIGN KEY (receiver_participant_id) REFERENCES fund_participant(id) ON DELETE CASCADE
);

CREATE INDEX idx_nudge_fund ON participant_nudge(fund_id);
CREATE INDEX idx_nudge_receiver ON participant_nudge(receiver_participant_id);
CREATE INDEX idx_nudge_date ON participant_nudge(created_at DESC);
```

### 3.8 제휴 링크 테이블

#### 3.8.1 affiliate_partner (제휴사)

```sql
CREATE TABLE affiliate_partner (
    id BIGSERIAL PRIMARY KEY,

    -- 제휴사 정보
    partner_name VARCHAR(100) NOT NULL,
    partner_code VARCHAR(50) NOT NULL UNIQUE,

    -- 카테고리
    category VARCHAR(50) NOT NULL,
    -- 'ACCOMMODATION': 숙박
    -- 'FLIGHT': 항공
    -- 'CAR_RENTAL': 렌터카
    -- 'TOUR': 투어/액티비티

    -- 커미션 정보
    commission_rate DECIMAL(5, 2) NOT NULL,  -- 예: 5.00 (5%)

    -- API 정보
    api_base_url VARCHAR(500),
    api_key_encrypted TEXT,

    -- 로고
    logo_url VARCHAR(500),

    -- 상태
    is_active BOOLEAN DEFAULT TRUE,

    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_partner_category ON affiliate_partner(category);
CREATE INDEX idx_partner_active ON affiliate_partner(is_active);
```

#### 3.8.2 affiliate_link (제휴 링크)

```sql
CREATE TABLE affiliate_link (
    id BIGSERIAL PRIMARY KEY,
    travel_plan_id BIGINT NOT NULL,
    partner_id BIGINT NOT NULL,

    -- 상품 정보
    product_name VARCHAR(200) NOT NULL,
    product_url TEXT NOT NULL,
    tracking_url TEXT NOT NULL,  -- 추적 코드 포함된 URL

    -- 가격
    price DECIMAL(12, 2),
    currency VARCHAR(3) DEFAULT 'KRW',

    -- 카테고리
    category VARCHAR(50) NOT NULL,

    -- AI 추천 정보
    ai_score DECIMAL(3, 2),  -- 0.00 ~ 1.00
    ai_reason TEXT,

    -- 이미지
    thumbnail_url VARCHAR(500),

    -- 통계
    click_count INT DEFAULT 0,
    conversion_count INT DEFAULT 0,

    -- 상태
    is_active BOOLEAN DEFAULT TRUE,

    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (travel_plan_id) REFERENCES travel_plan(id) ON DELETE CASCADE,
    FOREIGN KEY (partner_id) REFERENCES affiliate_partner(id) ON DELETE CASCADE
);

CREATE INDEX idx_link_plan ON affiliate_link(travel_plan_id);
CREATE INDEX idx_link_partner ON affiliate_link(partner_id);
CREATE INDEX idx_link_category ON affiliate_link(category);
```

#### 3.8.3 affiliate_click (클릭 추적)

```sql
CREATE TABLE affiliate_click (
    id BIGSERIAL PRIMARY KEY,
    link_id BIGINT NOT NULL,
    user_id BIGINT,

    -- 클릭 정보
    clicked_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    ip_address VARCHAR(45),
    user_agent TEXT,

    -- 전환 여부
    is_converted BOOLEAN DEFAULT FALSE,
    converted_at TIMESTAMP,
    conversion_amount DECIMAL(12, 2),
    commission_earned DECIMAL(12, 2),

    FOREIGN KEY (link_id) REFERENCES affiliate_link(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET NULL
);

CREATE INDEX idx_click_link ON affiliate_click(link_id);
CREATE INDEX idx_click_user ON affiliate_click(user_id);
CREATE INDEX idx_click_date ON affiliate_click(clicked_at DESC);
CREATE INDEX idx_click_converted ON affiliate_click(is_converted);
```

---

## 4. 사용자 시나리오별 DB 흐름

### 시나리오 1: 혼자 여행

```sql
-- 1. 여행 계획 생성
INSERT INTO travel_plan (
    title, country, city, start_date, end_date,
    owner_user_id, trip_type, status
) VALUES (
    '제주도 3박4일', '대한민국', '제주도',
    '2025-12-20', '2025-12-23',
    1, 'SOLO', 'ACTIVE'
);

-- 2. 방장 자동 참여자 등록
INSERT INTO travel_participant (
    travel_plan_id, user_id, role, status, joined_at
) VALUES (
    1, 1, 'OWNER', 'ACTIVE', NOW()
);

-- 결과: 참여자 1명, 공동저금 없음
```

### 시나리오 2: 친구들과 여행 (저금 없이)

```sql
-- 1. 여행 계획 생성 (위와 동일)
INSERT INTO travel_plan (...) VALUES (...);

-- 2. 방장 참여자 등록
INSERT INTO travel_participant (...) VALUES (...);

-- 3. 초대 링크 생성
INSERT INTO invitation_link (
    travel_plan_id, invitation_code, invitation_url,
    created_by_user_id, max_participants, expires_at
) VALUES (
    1, 'BUSAN2025ABC', 'https://traveling.app/join/BUSAN2025ABC',
    1, 3, NOW() + INTERVAL '7 days'
);

-- 4. 친구들이 링크로 참여
INSERT INTO travel_participant (
    travel_plan_id, user_id, role, status,
    invited_by_user_id, invitation_code, joined_at
) VALUES
    (1, 2, 'MEMBER', 'ACTIVE', 1, 'BUSAN2025ABC', NOW()),
    (1, 3, 'MEMBER', 'ACTIVE', 1, 'BUSAN2025ABC', NOW()),
    (1, 4, 'MEMBER', 'ACTIVE', 1, 'BUSAN2025ABC', NOW());

-- 5. 초대 링크 사용 횟수 업데이트
UPDATE invitation_link
SET current_uses = 3
WHERE invitation_code = 'BUSAN2025ABC';

-- 6. 여행 계획 참여자 수 업데이트
UPDATE travel_plan
SET participant_count = 4, trip_type = 'GROUP'
WHERE id = 1;

-- 결과: 참여자 4명, 공동저금 없음
```

### 시나리오 3: 친구들과 여행 + 공동저금 (완전체)

```sql
-- 1~4: 위와 동일 (여행 계획 생성, 초대, 참여)

-- 5. 공동저금 활성화
INSERT INTO travel_fund (
    travel_plan_id, fund_name, target_amount,
    deadline_date, status
) VALUES (
    1, '제주도 힐링여행 💰', 6000000.00,
    '2026-03-10', 'ACTIVE'
);

-- 6. 가상계좌 발급 (PG사 API 호출 후 저장)
UPDATE travel_fund
SET
    virtual_account_number = '110-123-456789',
    virtual_account_bank = '신한은행',
    virtual_account_holder = 'Traveling',
    pg_provider = 'TOSS',
    pg_account_id = 'TOSS_ACCOUNT_001'
WHERE travel_plan_id = 1;

-- 7. 여행 계획 상태 업데이트
UPDATE travel_plan
SET status = 'FUNDING', has_fund = TRUE
WHERE id = 1;

-- 8. 모든 참여자를 펀드 참여자로 등록
-- (1/N 자동 분배 - 모두 동일한 목표 금액)
INSERT INTO fund_participant (
    fund_id, participant_id, personal_goal, status
)
SELECT
    1 AS fund_id,
    tp.id AS participant_id,
    1000000.00 AS personal_goal,  -- 1/N 자동 분배: 600만원 ÷ 6명 = 100만원
    'ACTIVE' AS status
FROM travel_participant tp
WHERE tp.travel_plan_id = 1;

-- 💡 1/N 자동 분배 로직:
-- personal_goal = travel_fund.target_amount / COUNT(participants)
-- 예: 6,000,000 ÷ 6 = 1,000,000원
-- 소수점 이하는 리더가 부담
-- 예: 6,000,001 ÷ 3 → 리더 2,000,001원, 나머지 2,000,000원

-- 9. 입금 처리 (Webhook으로 자동 처리)
-- 서연이 30만원 입금
INSERT INTO fund_transaction (
    fund_id, fund_participant_id,
    transaction_type, amount, payment_method,
    depositor_name, status, completed_at
) VALUES (
    1, 1, 'DEPOSIT', 300000.00, 'BANK_TRANSFER',
    '김서연', 'COMPLETED', NOW()
);

-- 10. 펀드 참여자 금액 업데이트
UPDATE fund_participant
SET
    personal_current = personal_current + 300000.00,
    deposit_count = deposit_count + 1,
    last_deposit_at = NOW()
WHERE id = 1;

-- 11. 전체 펀드 금액 업데이트
UPDATE travel_fund
SET
    current_amount = current_amount + 300000.00,
    total_deposits = total_deposits + 1
WHERE id = 1;

-- 12. 찌르기 기능
-- 서연이 재현을 찌름
INSERT INTO participant_nudge (
    fund_id, sender_participant_id, receiver_participant_id,
    message, receiver_progress_rate
) VALUES (
    1, 1, 4,
    '재현아! 이번주 안에 입금해',
    50.00  -- 재현의 현재 진행률
);

-- 13. 목표 달성 확인 (트리거 또는 배치 작업)
UPDATE travel_fund
SET
    status = 'ACHIEVED',
    achieved_at = NOW()
WHERE id = 1
AND current_amount >= target_amount;

-- 14. 여행 계획 상태 업데이트
UPDATE travel_plan
SET status = 'FUNDED'
WHERE id = 1
AND has_fund = TRUE
AND EXISTS (
    SELECT 1 FROM travel_fund
    WHERE travel_plan_id = 1
    AND status = 'ACHIEVED'
);
```

---

## 5. 제거된 기능과 이유

### ❌ 제거: 여행 중 지출 관리 및 정산

#### 제거된 테이블

```sql
❌ travel_expense (여행 지출 내역)
❌ expense_settlement (정산 내역)
```

#### 제거 이유

**1. 서비스 본질에 집중**

```
Traveling의 역할 = "공동 저금통"

✅ 우리가 하는 것:
   - 여행 계획 AI 생성
   - 공동저금 기능 제공
   - 모금 현황 투명하게 보여주기

❌ 우리가 안 하는 것:
   - 항목별 비용 관리
   - 실제 예약 대행
   - 여행 중 지출 추적
   - 사후 정산

→ 모인 돈을 어떻게 쓸지는 사용자가 결정!
```

**2. 단순함이 강점**

```
복잡한 기능 추가 시:
- 사용자 피로도 ↑
- 개발/유지보수 비용 ↑
- 핵심 가치 희석

단순한 구조:
- 공동 저금통만 제공
- 사용은 자유롭게
- 명확하고 쉬움
```

**3. 대안이 있음**

```
실제 비용 관리는:
- 토스, 카카오페이 등 정산 앱
- 엑셀 스프레드시트
- 카카오톡 더치페이

Traveling은 "모으기"만 도와줌
```

**4. 환불 규정이 단순해짐**

```
정산 기능 없으면:
✅ 여행 취소 = 100% 환불 (당연!)
✅ 개인 탈퇴 = 입금액 100% 환불
✅ 분쟁 가능성 ↓

정산 기능 있으면:
❌ 누가 얼마 썼는지 추적 필요
❌ 환불 계산 복잡
❌ 분쟁 가능성 ↑
```

### ❌ 제거: 통계 및 분석 (B2B)

#### 제거된 테이블

```sql
❌ travel_plan_analytics (여행 계획 통계)
❌ destination_popularity (여행지 인기도)
```

#### 제거 이유 (최소 2년 후)

**1. 우선순위 매우 낮음**

```
Phase 1 (0~6개월): 핵심 기능
✅ 여행 계획 생성
✅ 친구 초대
✅ 공동저금

Phase 2 (6~18개월): 수익화
✅ 제휴 링크
✅ 플랫폼 수수료

Phase 3 (2년 이후): B2B
📊 통계 및 분석
📈 데이터 판매
```

**2. 데이터 신뢰도 확보 필요**

```
B2B 판매를 위해:
- 최소 10,000명 사용자
- 최소 5,000개 여행 계획
- 최소 2년간 데이터 축적
- 무료 리포트로 신뢰도 구축

→ 지금은 생각도 하지 말기!
```

**3. 개발 리소스 집중**

```
초기에는:
- 핵심 기능 완성도 ↑
- 사용자 경험 개선
- 버그 수정
- 성능 최적화

B2B는:
- 충분히 성장한 후
- 별도 팀 구성
- 전문가 영입
```

---

## 6. 비즈니스 규칙

### 6.1 여행 계획 규칙

```sql
-- 규칙 1: 생성자는 자동으로 OWNER
CREATE OR REPLACE FUNCTION auto_create_owner_participant()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO travel_participant (
        travel_plan_id, user_id, role, status, joined_at
    ) VALUES (
        NEW.id, NEW.owner_user_id, 'OWNER', 'ACTIVE', NOW()
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_auto_owner_participant
AFTER INSERT ON travel_plan
FOR EACH ROW
EXECUTE FUNCTION auto_create_owner_participant();
```

### 6.2 공동저금 규칙

```sql
-- 규칙 2: 펀드 생성 시 여행 계획 상태 업데이트
CREATE OR REPLACE FUNCTION update_plan_on_fund_create()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE travel_plan
    SET
        status = 'FUNDING',
        has_fund = TRUE
    WHERE id = NEW.travel_plan_id;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_plan_funding_status
AFTER INSERT ON travel_fund
FOR EACH ROW
EXECUTE FUNCTION update_plan_on_fund_create();

-- 규칙 3: 입금 시 자동 금액 업데이트
CREATE OR REPLACE FUNCTION update_amounts_on_deposit()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.status = 'COMPLETED' AND NEW.transaction_type = 'DEPOSIT' THEN
        -- 개인 금액 업데이트
        UPDATE fund_participant
        SET
            personal_current = personal_current + NEW.amount,
            deposit_count = deposit_count + 1,
            last_deposit_at = NEW.completed_at
        WHERE id = NEW.fund_participant_id;

        -- 전체 펀드 금액 업데이트
        UPDATE travel_fund
        SET
            current_amount = current_amount + NEW.amount,
            total_deposits = total_deposits + 1
        WHERE id = NEW.fund_id;

        -- 목표 달성 확인
        UPDATE travel_fund
        SET
            status = 'ACHIEVED',
            achieved_at = NOW()
        WHERE id = NEW.fund_id
        AND current_amount >= target_amount
        AND status = 'ACTIVE';
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_amounts
AFTER INSERT OR UPDATE ON fund_transaction
FOR EACH ROW
EXECUTE FUNCTION update_amounts_on_deposit();
```

### 6.3 참여자 규칙

```sql
-- 규칙 4: 참여자 추가 시 카운트 업데이트
CREATE OR REPLACE FUNCTION update_participant_count()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' AND NEW.status = 'ACTIVE' THEN
        UPDATE travel_plan
        SET
            participant_count = participant_count + 1,
            trip_type = CASE
                WHEN participant_count + 1 >= 2 THEN 'GROUP'
                ELSE trip_type
            END
        WHERE id = NEW.travel_plan_id;
    ELSIF TG_OP = 'UPDATE' AND OLD.status = 'ACTIVE' AND NEW.status != 'ACTIVE' THEN
        UPDATE travel_plan
        SET
            participant_count = participant_count - 1,
            trip_type = CASE
                WHEN participant_count - 1 = 1 THEN 'SOLO'
                ELSE trip_type
            END
        WHERE id = NEW.travel_plan_id;
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_participant_count
AFTER INSERT OR UPDATE ON travel_participant
FOR EACH ROW
EXECUTE FUNCTION update_participant_count();
```

### 6.4 초대 및 승인 규칙 🔒

```
리더 승인 모드 (기본값)

1. 초대 링크 생성
   - 리더(OWNER)만 생성 가능
   - require_approval = TRUE (기본)
   - 만료 기간 설정 (권장: 7일)

2. 초대 수락 프로세스
   Step 1: 사용자가 초대 링크 클릭
   Step 2: 앱 설치/로그인
   Step 3: [참여 신청] 버튼 클릭
   → travel_participant 생성
   → status = 'PENDING' (리더 승인 대기)
   → invited_at = NOW()

   Step 4: 리더에게 푸시 알림
   "홍길동님이 참여를 신청했어요"

   Step 5: 리더가 승인/거절
   - 승인: status = 'ACTIVE'
          approved_at = NOW()
          approved_by_user_id = OWNER의 user_id
   - 거절: status = 'REJECTED'

3. 자동 승인 모드 (선택 사항)
   - require_approval = FALSE 설정 가능
   - 링크 클릭 즉시 status = 'ACTIVE'
   - 단, 리더가 나중에 추방(KICKED) 가능

4. 승인 대기 목록
   - 리더는 PENDING 상태의 참여자 목록 확인
   - 프로필 정보 확인 가능
   - 일괄 승인/거절 기능

보안 장점:
✅ 모르는 사람 차단 가능
✅ 링크 유출 시에도 안전
✅ 리더가 통제권 유지
```

### 6.5 펀딩 중 참여자 추가 규칙 💡

```
Option 2: 기존 금액 고정 + 추가 목표

상황:
- 펀딩이 이미 시작된 상태
- 새로운 참여자가 추가되고 싶어함

처리 방식:

1. 기존 참여자 목표는 변경 없음 ✅
   - 기존 참여자들의 personal_goal 고정
   - 이미 입금한 금액도 그대로
   - 💡 초기 1/N 분배는 유지 불가 (중간 추가이므로)

2. 전체 목표 금액만 증가
   - travel_fund.target_amount += 새 참여자 목표

3. 새 참여자 추가
   INSERT INTO fund_participant (
       fund_id,
       participant_id,
       personal_goal,
       personal_current
   ) VALUES (
       ?, ?, 신규목표, 0
   );

예시 (1/N 자동 분배):
초기 설정:
- 전체 목표: 300만원
- 참여자: A, B, C (1/N 자동 분배 → 각 100만원)
- 현재 진행: 150만원 (50%)

새 참여자 D 추가:
- A, B, C 목표: 그대로! (각 100만원) ✅
- D의 목표: 100만원 (새로 설정)
- 새로운 전체 목표: 400만원 (300 + 100)
- 현재 진행: 150만원 (37.5%)

💡 참고:
- 초기 3명: 1/N 자동 분배 (각 100만원)
- 중간 추가: 추가 목표만 설정 (1/N 유지 불가)
- 기존 참여자는 영향 없음

장점:
✅ 기존 참여자에게 영향 없음
✅ 명확함
✅ 분쟁 가능성 낮음
✅ 추가 인원 환영!
```

### 6.6 환불 규칙 ⭐ (단순하고 명확!)

```
핵심 원칙: 무조건 100% 환불

이유:
- 우리는 "공동 저금통"만 제공
- 실제 여행 상품 판매 아님
- 모인 돈은 사용자 것!
- 취소 수수료 부과 불필요

환불 케이스:

케이스 1: 여행 전체 취소
- 리더가 [여행 취소] 버튼
- travel_plan.status = 'CANCELLED'
- travel_fund.status = 'CANCELLED'
- 모든 참여자에게 100% 자동 환불
- 플랫폼 수수료 없음 ✅

케이스 2: 개인 탈퇴
- 참여자가 [여행 나가기] 버튼
- travel_participant.status = 'LEFT'
- 해당 참여자에게 입금액 100% 환불
- 전체 목표 금액 자동 조정:
  target_amount -= 탈퇴자의 personal_goal

예시:
- 초기: 600만원 (6명 × 100만원)
- 1명 탈퇴 → 500만원 (5명 × 100만원)
- 탈퇴자 입금액: 100% 환불 ✅

케이스 3: 펀드 해산 (목표 포기)
- 리더가 [펀드 해산] 버튼
- travel_fund.status = 'CANCELLED'
- 모든 참여자에게 100% 환불
- 여행 계획은 유지 가능 (펀드만 해산)

환불 처리 프로세스:
1. PG사 API 호출 (자동)
2. 환불 상태: fund_transaction.status = 'REFUNDED'
3. 처리 기간: 영업일 3~5일
4. 환불 수수료: 없음 (우리가 부담)

예외:
❌ 목표 달성 후 7일 이내: 환불 제한 (검토 필요)
   → 악용 방지 (모금하고 바로 환불)
   → 단, 정당한 사유(질병 등)는 환불
```

---

## 7. 데이터 무결성 체크리스트

### 7.1 필수 체크 사항

```sql
-- 체크 1: OWNER는 한 여행당 1명만
SELECT travel_plan_id, COUNT(*)
FROM travel_participant
WHERE role = 'OWNER'
GROUP BY travel_plan_id
HAVING COUNT(*) != 1;
-- 결과가 있으면 문제!

-- 체크 2: 펀드는 여행당 1개만
SELECT travel_plan_id, COUNT(*)
FROM travel_fund
GROUP BY travel_plan_id
HAVING COUNT(*) > 1;
-- 결과가 있으면 문제!

-- 체크 3: 펀드 금액 = 모든 입금 합계
SELECT
    tf.id,
    tf.current_amount,
    COALESCE(SUM(ft.amount), 0) as calculated_amount
FROM travel_fund tf
LEFT JOIN fund_transaction ft
    ON tf.id = ft.fund_id
    AND ft.status = 'COMPLETED'
    AND ft.transaction_type = 'DEPOSIT'
GROUP BY tf.id, tf.current_amount
HAVING tf.current_amount != COALESCE(SUM(ft.amount), 0);
-- 결과가 있으면 문제!

-- 체크 4: 참여자 수 일치
SELECT
    tp.id,
    tp.participant_count,
    COUNT(tpart.id) as actual_count
FROM travel_plan tp
LEFT JOIN travel_participant tpart
    ON tp.id = tpart.travel_plan_id
    AND tpart.status = 'ACTIVE'
GROUP BY tp.id, tp.participant_count
HAVING tp.participant_count != COUNT(tpart.id);
-- 결과가 있으면 문제!
```

---

## 6. 마이그레이션 계획

### 6.1 전체 마이그레이션 로드맵

```
📅 Phase 1: 기존 테이블 수정 (1주차)
  ├── V12__add_group_travel_fields_to_travel_plan.sql
  │   ├── owner_user_id 추가
  │   ├── trip_type 추가 (SOLO/GROUP)
  │   ├── has_fund, participant_count 추가
  │   ├── estimated_budget, budget_per_person 추가
  │   └── visibility 추가
  │
  └── V13__migrate_existing_travel_plans.sql
      ├── owner_user_id = user_id 데이터 복사
      ├── 기본값 설정 (SOLO, FALSE, 1)
      └── 제약조건 추가

📅 Phase 2: 참여자 관리 (2주차)
  ├── V14__create_travel_participant_table.sql
  │   ├── travel_participant 테이블 생성
  │   └── 기존 여행의 방장 자동 등록
  │
  └── V15__create_invitation_link_table.sql
      ├── invitation_link 테이블 생성
      └── 인덱스 및 제약조건 추가

📅 Phase 3: 공동저금 기능 (3~4주차)
  ├── V16__create_travel_fund_table.sql
  │   ├── travel_fund 테이블 생성
  │   └── 가상계좌 필드 포함
  │
  ├── V17__create_fund_participant_table.sql
  │   ├── fund_participant 테이블 생성
  │   └── 1/N 자동 분배 필드
  │
  ├── V18__create_fund_transaction_table.sql
  │   ├── fund_transaction 테이블 생성
  │   └── 입금/환불 내역 추적
  │
  └── V19__create_participant_nudge_table.sql
      ├── participant_nudge 테이블 생성
      └── 찌르기 기능 지원

📅 Phase 4: 제휴 링크 (5~6주차)
  ├── V20__create_affiliate_partner_table.sql
  ├── V21__create_affiliate_link_table.sql
  └── V22__create_affiliate_click_table.sql

📅 Phase 5: 트리거 및 최적화 (7주차)
  ├── V23__create_triggers_for_auto_updates.sql
  │   ├── 방장 자동 등록 트리거
  │   ├── 펀드 금액 자동 업데이트 트리거
  │   └── 참여자 수 자동 계산 트리거
  │
  └── V24__create_performance_indexes.sql
      ├── 복합 인덱스 추가
      └── 쿼리 최적화
```

### 6.2 상세 마이그레이션 스크립트

#### 6.2.1 V12: travel_plan 테이블 확장

```sql
-- V12__add_group_travel_fields_to_travel_plan.sql

-- 1. 새 컬럼 추가 (NULL 허용)
ALTER TABLE travel_plan
ADD COLUMN owner_user_id BIGINT,
ADD COLUMN trip_type VARCHAR(20) DEFAULT 'SOLO',
ADD COLUMN has_fund BOOLEAN DEFAULT FALSE,
ADD COLUMN participant_count INT DEFAULT 1,
ADD COLUMN estimated_budget DECIMAL(12, 2),
ADD COLUMN budget_per_person DECIMAL(12, 2),
ADD COLUMN budget_currency VARCHAR(3) DEFAULT 'KRW',
ADD COLUMN visibility VARCHAR(20) DEFAULT 'PRIVATE';

-- 2. 주석 추가
COMMENT ON COLUMN travel_plan.owner_user_id IS '여행 계획 방장(소유자) ID';
COMMENT ON COLUMN travel_plan.trip_type IS '여행 유형: SOLO(혼자), GROUP(그룹)';
COMMENT ON COLUMN travel_plan.has_fund IS '공동저금 활성화 여부';
COMMENT ON COLUMN travel_plan.participant_count IS '참여자 수';
COMMENT ON COLUMN travel_plan.visibility IS '공개 설정: PRIVATE(비공개), PUBLIC(전체공개)';

-- 3. 인덱스 생성
CREATE INDEX idx_travel_plan_owner_temp ON travel_plan(owner_user_id);
CREATE INDEX idx_travel_plan_type ON travel_plan(trip_type);
CREATE INDEX idx_travel_plan_has_fund ON travel_plan(has_fund);
```

#### 6.2.2 V13: 기존 데이터 마이그레이션

```sql
-- V13__migrate_existing_travel_plans.sql

-- 1. 기존 데이터 마이그레이션
UPDATE travel_plan
SET
    owner_user_id = user_id,
    trip_type = 'SOLO',
    has_fund = FALSE,
    participant_count = 1,
    visibility = 'PRIVATE'
WHERE owner_user_id IS NULL;

-- 2. NOT NULL 제약조건 추가
ALTER TABLE travel_plan
ALTER COLUMN owner_user_id SET NOT NULL;

-- 3. 외래키 제약조건 추가
ALTER TABLE travel_plan
ADD CONSTRAINT fk_travel_plan_owner
FOREIGN KEY (owner_user_id) REFERENCES users(id) ON DELETE CASCADE;

-- 4. 기존 인덱스 제거 후 재생성 (owner_user_id에 NOT NULL 적용)
DROP INDEX IF EXISTS idx_travel_plan_owner_temp;
CREATE INDEX idx_travel_plan_owner ON travel_plan(owner_user_id);

-- 5. status ENUM 확장 (기존: PUBLISHED, DELETED)
-- 새로 추가: DRAFT, ACTIVE, FUNDING, FUNDED, READY, ONGOING, COMPLETED, CANCELLED
-- PostgreSQL의 경우
ALTER TYPE plan_status ADD VALUE IF NOT EXISTS 'DRAFT';
ALTER TYPE plan_status ADD VALUE IF NOT EXISTS 'ACTIVE';
ALTER TYPE plan_status ADD VALUE IF NOT EXISTS 'FUNDING';
ALTER TYPE plan_status ADD VALUE IF NOT EXISTS 'FUNDED';
ALTER TYPE plan_status ADD VALUE IF NOT EXISTS 'READY';
ALTER TYPE plan_status ADD VALUE IF NOT EXISTS 'ONGOING';
ALTER TYPE plan_status ADD VALUE IF NOT EXISTS 'COMPLETED';
ALTER TYPE plan_status ADD VALUE IF NOT EXISTS 'CANCELLED';

-- 6. 검증 쿼리
-- 모든 travel_plan에 owner가 있는지 확인
SELECT COUNT(*) as plans_without_owner
FROM travel_plan
WHERE owner_user_id IS NULL;
-- 결과가 0이어야 함!
```

#### 6.2.3 V14: travel_participant 테이블 생성

```sql
-- V14__create_travel_participant_table.sql

CREATE TABLE travel_participant (
    id BIGSERIAL PRIMARY KEY,
    travel_plan_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,

    -- 역할
    role VARCHAR(20) NOT NULL DEFAULT 'MEMBER',
    -- OWNER: 방장, MEMBER: 일반 참여자

    -- 권한
    can_edit_itinerary BOOLEAN DEFAULT FALSE,
    can_invite_others BOOLEAN DEFAULT FALSE,

    -- 초대 정보
    invited_by_user_id BIGINT,
    invitation_code VARCHAR(100),

    -- 상태
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    -- PENDING: 승인 대기, ACTIVE: 활성, LEFT: 탈퇴, KICKED: 강퇴, REJECTED: 거절

    -- 알림 설정
    notification_enabled BOOLEAN DEFAULT TRUE,

    -- 메모
    note TEXT,

    -- 타임스탬프
    invited_at TIMESTAMP,
    joined_at TIMESTAMP,
    approved_at TIMESTAMP,
    approved_by_user_id BIGINT,
    left_at TIMESTAMP,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (travel_plan_id) REFERENCES travel_plan(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (invited_by_user_id) REFERENCES users(id) ON DELETE SET NULL,
    FOREIGN KEY (approved_by_user_id) REFERENCES users(id) ON DELETE SET NULL,

    UNIQUE(travel_plan_id, user_id)
);

-- 인덱스 생성
CREATE INDEX idx_participant_plan ON travel_participant(travel_plan_id);
CREATE INDEX idx_participant_user ON travel_participant(user_id);
CREATE INDEX idx_participant_role ON travel_participant(role);
CREATE INDEX idx_participant_status ON travel_participant(status);
CREATE INDEX idx_participant_composite ON travel_participant(travel_plan_id, status)
WHERE status = 'ACTIVE';

-- 기존 여행 계획의 방장을 자동으로 참여자로 등록
INSERT INTO travel_participant (
    travel_plan_id,
    user_id,
    role,
    status,
    joined_at,
    approved_at,
    approved_by_user_id
)
SELECT
    tp.id,
    tp.owner_user_id,
    'OWNER',
    'ACTIVE',
    tp.created_at,
    tp.created_at,
    tp.owner_user_id
FROM travel_plan tp
WHERE tp.deleted_at IS NULL;

-- 검증: 모든 travel_plan에 OWNER가 정확히 1명씩 있는지 확인
SELECT
    tp.id,
    tp.title,
    COUNT(tpart.id) as owner_count
FROM travel_plan tp
LEFT JOIN travel_participant tpart
    ON tp.id = tpart.travel_plan_id
    AND tpart.role = 'OWNER'
    AND tpart.status = 'ACTIVE'
WHERE tp.deleted_at IS NULL
GROUP BY tp.id, tp.title
HAVING COUNT(tpart.id) != 1;
-- 결과가 비어있어야 함!
```

#### 6.2.4 V15: invitation_link 테이블 생성

```sql
-- V15__create_invitation_link_table.sql

CREATE TABLE invitation_link (
    id BIGSERIAL PRIMARY KEY,
    travel_plan_id BIGINT NOT NULL,

    -- 초대 코드
    invitation_code VARCHAR(100) NOT NULL UNIQUE,
    invitation_url TEXT NOT NULL,

    -- 생성자
    created_by_user_id BIGINT NOT NULL,

    -- 제한 설정
    max_participants INT,
    current_uses INT DEFAULT 0,
    expires_at TIMESTAMP,

    -- 보안 설정
    require_approval BOOLEAN DEFAULT TRUE,

    -- 상태
    is_active BOOLEAN DEFAULT TRUE,

    -- 타임스탬프
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deactivated_at TIMESTAMP,

    FOREIGN KEY (travel_plan_id) REFERENCES travel_plan(id) ON DELETE CASCADE,
    FOREIGN KEY (created_by_user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- 인덱스 생성
CREATE UNIQUE INDEX idx_invitation_code ON invitation_link(invitation_code);
CREATE INDEX idx_invitation_plan ON invitation_link(travel_plan_id);
CREATE INDEX idx_invitation_active ON invitation_link(is_active, expires_at)
WHERE is_active = TRUE;

COMMENT ON TABLE invitation_link IS '여행 참여 초대 링크';
COMMENT ON COLUMN invitation_link.require_approval IS '리더 승인 필요 여부 (기본: TRUE)';
```

#### 6.2.5 V16~V19: 공동저금 테이블 생성

```sql
-- V16__create_travel_fund_table.sql
-- (섹션 3.4의 CREATE TABLE 코드 사용)

-- V17__create_fund_participant_table.sql
-- (섹션 3.5의 CREATE TABLE 코드 사용)

-- V18__create_fund_transaction_table.sql
-- (섹션 3.6의 CREATE TABLE 코드 사용)

-- V19__create_participant_nudge_table.sql
-- (섹션 3.7의 CREATE TABLE 코드 사용)
```

#### 6.2.6 V20~V22: 제휴 링크 테이블 생성

```sql
-- V20__create_affiliate_partner_table.sql
-- (섹션 3.8.1의 CREATE TABLE 코드 사용)

-- V21__create_affiliate_link_table.sql
-- (섹션 3.8.2의 CREATE TABLE 코드 사용)

-- V22__create_affiliate_click_table.sql
-- (섹션 3.8.3의 CREATE TABLE 코드 사용)
```

### 6.3 트리거 및 자동화

#### 6.3.1 V23: 자동 업데이트 트리거

```sql
-- V23__create_triggers_for_auto_updates.sql

-- 트리거 1: 여행 계획 생성 시 방장 자동 참여자 등록
CREATE OR REPLACE FUNCTION auto_create_owner_participant()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO travel_participant (
        travel_plan_id,
        user_id,
        role,
        status,
        joined_at,
        approved_at,
        approved_by_user_id
    ) VALUES (
        NEW.id,
        NEW.owner_user_id,
        'OWNER',
        'ACTIVE',
        NOW(),
        NOW(),
        NEW.owner_user_id
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_auto_owner_participant
AFTER INSERT ON travel_plan
FOR EACH ROW
EXECUTE FUNCTION auto_create_owner_participant();

-- 트리거 2: 펀드 생성 시 여행 계획 상태 업데이트
CREATE OR REPLACE FUNCTION update_plan_on_fund_create()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE travel_plan
    SET
        status = 'FUNDING',
        has_fund = TRUE
    WHERE id = NEW.travel_plan_id;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_plan_funding_status
AFTER INSERT ON travel_fund
FOR EACH ROW
EXECUTE FUNCTION update_plan_on_fund_create();

-- 트리거 3: 입금 완료 시 자동 금액 업데이트
CREATE OR REPLACE FUNCTION update_amounts_on_deposit()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.status = 'COMPLETED' AND NEW.transaction_type = 'DEPOSIT' THEN
        -- 개인 금액 업데이트
        UPDATE fund_participant
        SET
            personal_current = personal_current + NEW.amount,
            deposit_count = deposit_count + 1,
            last_deposit_at = NEW.completed_at,
            first_deposit_at = COALESCE(first_deposit_at, NEW.completed_at)
        WHERE id = NEW.fund_participant_id;

        -- 100% 이상 달성 시 상태 변경
        UPDATE fund_participant
        SET
            status = 'ACHIEVED',
            goal_achieved_at = NOW()
        WHERE id = NEW.fund_participant_id
        AND personal_current >= personal_goal
        AND status = 'ACTIVE';

        -- 전체 펀드 금액 업데이트
        UPDATE travel_fund
        SET
            current_amount = current_amount + NEW.amount,
            total_deposits = total_deposits + 1
        WHERE id = NEW.fund_id;

        -- 전체 목표 달성 확인
        UPDATE travel_fund
        SET
            status = 'ACHIEVED',
            achieved_at = NOW()
        WHERE id = NEW.fund_id
        AND current_amount >= target_amount
        AND status = 'ACTIVE';
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_amounts
AFTER INSERT OR UPDATE ON fund_transaction
FOR EACH ROW
EXECUTE FUNCTION update_amounts_on_deposit();

-- 트리거 4: 참여자 수 자동 업데이트
CREATE OR REPLACE FUNCTION update_participant_count()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' AND NEW.status = 'ACTIVE' THEN
        UPDATE travel_plan
        SET
            participant_count = participant_count + 1,
            trip_type = CASE
                WHEN participant_count + 1 >= 2 THEN 'GROUP'
                ELSE trip_type
            END
        WHERE id = NEW.travel_plan_id;
    ELSIF TG_OP = 'UPDATE' AND OLD.status = 'ACTIVE' AND NEW.status != 'ACTIVE' THEN
        UPDATE travel_plan
        SET
            participant_count = participant_count - 1,
            trip_type = CASE
                WHEN participant_count - 1 = 1 THEN 'SOLO'
                ELSE trip_type
            END
        WHERE id = NEW.travel_plan_id;
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_participant_count
AFTER INSERT OR UPDATE ON travel_participant
FOR EACH ROW
EXECUTE FUNCTION update_participant_count();
```

#### 6.3.2 V24: 성능 최적화 인덱스

```sql
-- V24__create_performance_indexes.sql

-- 복합 인덱스 (자주 조회되는 쿼리 최적화)
CREATE INDEX idx_composite_plan_owner_status
ON travel_plan(owner_user_id, status)
WHERE deleted_at IS NULL;

CREATE INDEX idx_composite_fund_status_deadline
ON travel_fund(status, deadline_date)
WHERE status IN ('ACTIVE', 'ACHIEVED');

CREATE INDEX idx_composite_transaction_fund_date
ON fund_transaction(fund_id, transaction_date DESC)
WHERE status = 'COMPLETED';

-- 부분 인덱스 (조건부 인덱스로 공간 절약)
CREATE INDEX idx_active_participants
ON travel_participant(travel_plan_id)
WHERE status = 'ACTIVE';

CREATE INDEX idx_pending_approvals
ON travel_participant(travel_plan_id, invited_at DESC)
WHERE status = 'PENDING';

CREATE INDEX idx_active_funds
ON travel_fund(travel_plan_id)
WHERE status = 'ACTIVE';

-- Full-text search 인덱스 (검색 기능용)
CREATE INDEX idx_travel_plan_title_search
ON travel_plan USING gin(to_tsvector('english', title))
WHERE deleted_at IS NULL;

-- 통계 업데이트
ANALYZE travel_plan;
ANALYZE travel_participant;
ANALYZE travel_fund;
ANALYZE fund_participant;
ANALYZE fund_transaction;
```

### 6.4 롤백 전략

```sql
-- 각 마이그레이션 스크립트마다 롤백 스크립트 준비

-- V12 롤백
-- R__V12__rollback.sql
ALTER TABLE travel_plan
DROP COLUMN IF EXISTS owner_user_id,
DROP COLUMN IF EXISTS trip_type,
DROP COLUMN IF EXISTS has_fund,
DROP COLUMN IF EXISTS participant_count,
DROP COLUMN IF EXISTS estimated_budget,
DROP COLUMN IF EXISTS budget_per_person,
DROP COLUMN IF EXISTS budget_currency,
DROP COLUMN IF EXISTS visibility;

-- V14 롤백
DROP TABLE IF EXISTS travel_participant CASCADE;

-- V15 롤백
DROP TABLE IF EXISTS invitation_link CASCADE;

-- V16~V19 롤백
DROP TABLE IF EXISTS participant_nudge CASCADE;
DROP TABLE IF EXISTS fund_transaction CASCADE;
DROP TABLE IF EXISTS fund_participant CASCADE;
DROP TABLE IF EXISTS travel_fund CASCADE;

-- V20~V22 롤백
DROP TABLE IF EXISTS affiliate_click CASCADE;
DROP TABLE IF EXISTS affiliate_link CASCADE;
DROP TABLE IF EXISTS affiliate_partner CASCADE;

-- V23 롤백
DROP TRIGGER IF EXISTS trigger_auto_owner_participant ON travel_plan;
DROP TRIGGER IF EXISTS trigger_plan_funding_status ON travel_fund;
DROP TRIGGER IF EXISTS trigger_update_amounts ON fund_transaction;
DROP TRIGGER IF EXISTS trigger_participant_count ON travel_participant;

DROP FUNCTION IF EXISTS auto_create_owner_participant();
DROP FUNCTION IF EXISTS update_plan_on_fund_create();
DROP FUNCTION IF EXISTS update_amounts_on_deposit();
DROP FUNCTION IF EXISTS update_participant_count();
```

### 6.5 마이그레이션 체크리스트

```
✅ Phase 1 완료 조건:
  □ travel_plan 테이블에 새 컬럼 모두 추가됨
  □ 기존 데이터 마이그레이션 완료 (owner_user_id 복사)
  □ 외래키 및 인덱스 생성 완료
  □ 검증 쿼리 통과 (plans_without_owner = 0)

✅ Phase 2 완료 조건:
  □ travel_participant 테이블 생성 완료
  □ 기존 여행 계획의 방장 자동 등록 완료
  □ 검증 쿼리 통과 (모든 계획에 OWNER 1명)
  □ invitation_link 테이블 생성 완료

✅ Phase 3 완료 조건:
  □ travel_fund 테이블 생성 완료
  □ fund_participant 테이블 생성 완료
  □ fund_transaction 테이블 생성 완료
  □ participant_nudge 테이블 생성 완료
  □ 외래키 관계 모두 정상 작동

✅ Phase 4 완료 조건:
  □ affiliate_partner 테이블 생성 완료
  □ affiliate_link 테이블 생성 완료
  □ affiliate_click 테이블 생성 완료

✅ Phase 5 완료 조건:
  □ 4개 트리거 모두 정상 작동
  □ 성능 최적화 인덱스 생성 완료
  □ EXPLAIN ANALYZE로 쿼리 성능 검증

📝 각 Phase 완료 후:
  □ 로컬 환경 테스트
  □ 개발 환경 배포 및 테스트
  □ 스테이징 환경 배포 및 통합 테스트
  □ 프로덕션 배포 (백업 완료 후)
  □ 모니터링 24시간
```

### 6.6 무중단 배포 전략

```
1. Blue-Green 배포 사용
   ├── Blue (현재): 기존 DB 스키마
   └── Green (신규): 새 DB 스키마

2. 호환성 유지 기간
   ├── 2주간: 기존 API와 신규 API 병행
   ├── 기존 user_id 컬럼: 유지
   └── 신규 owner_user_id: 추가

3. 점진적 전환
   Week 1: 기존 테이블 확장 (읽기 전용)
   Week 2: 신규 테이블 추가 (신규 기능만)
   Week 3: 신규 API 배포
   Week 4: 트래픽 10% 신규 API로 전환
   Week 5: 트래픽 50% 신규 API로 전환
   Week 6: 트래픽 100% 신규 API로 전환
   Week 7~8: 기존 코드 제거, 구 컬럼 제거

4. 롤백 계획
   - 각 단계마다 롤백 스크립트 준비
   - DB 백업 (매 마이그레이션 전)
   - 트래픽 전환 즉시 롤백 가능
```

---

## 7. 데이터 무결성 체크리스트

### 7.1 필수 체크 사항

```sql
-- 체크 1: OWNER는 한 여행당 1명만
SELECT travel_plan_id, COUNT(*)
FROM travel_participant
WHERE role = 'OWNER'
GROUP BY travel_plan_id
HAVING COUNT(*) != 1;
-- 결과가 있으면 문제!

-- 체크 2: 펀드는 여행당 1개만
SELECT travel_plan_id, COUNT(*)
FROM travel_fund
GROUP BY travel_plan_id
HAVING COUNT(*) > 1;
-- 결과가 있으면 문제!

-- 체크 3: 펀드 금액 = 모든 입금 합계
SELECT
    tf.id,
    tf.current_amount,
    COALESCE(SUM(ft.amount), 0) as calculated_amount
FROM travel_fund tf
LEFT JOIN fund_transaction ft
    ON tf.id = ft.fund_id
    AND ft.status = 'COMPLETED'
    AND ft.transaction_type = 'DEPOSIT'
GROUP BY tf.id, tf.current_amount
HAVING tf.current_amount != COALESCE(SUM(ft.amount), 0);
-- 결과가 있으면 문제!

-- 체크 4: 참여자 수 일치
SELECT
    tp.id,
    tp.participant_count,
    COUNT(tpart.id) as actual_count
FROM travel_plan tp
LEFT JOIN travel_participant tpart
    ON tp.id = tpart.travel_plan_id
    AND tpart.status = 'ACTIVE'
GROUP BY tp.id, tp.participant_count
HAVING tp.participant_count != COUNT(tpart.id);
-- 결과가 있으면 문제!
```

---

## 8. 성능 최적화 및 모니터링

### 8.1 자주 사용되는 쿼리 최적화

```sql
-- 쿼리 1: 여행 계획 상세 조회 (참여자 포함)
CREATE INDEX idx_composite_plan_participants
ON travel_participant(travel_plan_id, status)
WHERE status = 'ACTIVE';

-- 쿼리 2: 펀드 진행 상황 조회
CREATE INDEX idx_composite_fund_status
ON travel_fund(travel_plan_id, status)
WHERE status IN ('ACTIVE', 'ACHIEVED');

-- 쿼리 3: 최근 입금 내역 조회
CREATE INDEX idx_transaction_recent
ON fund_transaction(fund_id, transaction_date DESC)
WHERE status = 'COMPLETED';
```

### 8.2 Redis 캐싱 전략

```
캐싱 대상:
1. 여행 계획 상세 (TTL: 5분)
   - Key: travel_plan:{id}

2. 펀드 진행률 (TTL: 1분)
   - Key: fund_progress:{fund_id}

3. 초대 링크 정보 (TTL: 1시간)
   - Key: invitation:{code}
```

### 8.3 모니터링 핵심 메트릭

```
📊 DB 성능 모니터링:
1. 쿼리 응답 시간
   - 목표: 평균 < 100ms
   - 경고: 평균 > 500ms
   - 위험: 평균 > 1000ms

2. 커넥션 풀 사용률
   - 정상: < 70%
   - 경고: 70~85%
   - 위험: > 85%

3. 데드락 발생 횟수
   - 목표: 0건/일
   - 경고: 1~5건/일
   - 위험: > 5건/일

💰 비즈니스 메트릭:
1. 펀드 생성 수 (일간/주간/월간)
2. 펀드 목표 달성률
3. 평균 모금 기간
4. 참여자당 평균 입금액
5. 제휴 링크 클릭률
6. 제휴 링크 전환율
```

---

## 9. 다음 단계

### Phase 1 완료 후 (3개월)

- [ ] 핵심 기능 안정화
- [ ] 사용자 피드백 수집
- [ ] 버그 수정
- [ ] 리더 승인 모드 UX 개선

### Phase 2 계획 (6~18개월)

- [ ] 제휴 링크 기능 추가
- [ ] 정기 입금 알림 기능 (선택)
- [ ] 찌르기 기능 고도화 (게이미피케이션)
- [ ] 채팅 기능 추가 검토

### Phase 3 계획 (2년 이후)

- [ ] 통계 및 분석 테이블 추가
- [ ] B2B 데이터 판매 준비
- [ ] 전문 분석 팀 구성

---

**작성일**: 2025년 10월 16일  
**버전**: 3.3 (최종 - 1/N 자동 분배 반영)  
**작성자**: Traveling 개발팀

> 💡 **핵심 원칙**: 단순하고 명확하게! 우리는 "공동 저금통"을 제공합니다.  
> 💰 **플랫폼 수수료 0원** - 제휴 수익으로만 운영!  
> 🎯 **1/N 자동 분배** - 모두 공평하게!

---

## 개선사항 요약 (v3.2)

### ✅ 최종 확정 사항 (사용자 피드백 반영)

1. **1/N 자동 분배** ⭐⭐⭐ NEW!

   - 전체 목표 금액을 참여자 수로 나눔
   - 모든 참여자 동일한 목표 금액
   - 예: 600만원 ÷ 6명 = 각자 100만원
   - 소수점 이하는 리더가 부담
   - 공평하고 명확함!
   - 💡 실제 입금은 자유 (80만원 or 120만원도 OK)

2. **리더가 전액 인출** ⭐

   - 리더(OWNER)만 전액 인출 가능
   - 리더가 숙소/항공 예약 책임
   - 명확한 권한과 책임

3. **플랫폼 수수료 폐지** ⭐⭐⭐

   - 플랫폼 이용 수수료 0원!
   - 제휴 수익 + 광고로만 운영
   - 사용자 부담 완전 제로

4. **입금자명 사전 등록**

   - 입금 전 입금자명 등록 필수
   - 동명이인, 영문, 별칭 대응
   - 자동 매칭 정확도 ↑

5. **모금 기한 만료 시 리더 선택**

   - 기한 연장 (7일, 최대 3회)
   - 목표 하향 조정
   - 부족해도 진행
   - 전액 환불
   - 리더가 유연하게 대응

6. **계획 확정 단계 추가**

   - AI 일정 생성 후 확정 필요
   - 확정 시 공동저금 사용 여부 선택
   - 초대 링크에 펀드 여부 표시

7. **가상계좌 보관 기간** ⏰

   - 기본: 목표 달성 후 30일
   - 예외: 여행 종료 +7일까지
   - 만료 전 알림 (D-7, D-3, D-1)
   - 만료 시 자동 100% 환불

8. **남은 돈 환불** (실제 입금 비율)

   - 여행 후 남은 돈
   - 각자 실제 입금 비율로 환불
   - 예: 서연 100만원/600만원 = 16.67%
   - 공정하고 투명함

9. **리더 승인 모드** (보안 강화)

   - 초대 링크: require_approval = TRUE (기본)
   - travel_participant.status: PENDING → ACTIVE
   - 신청자는 링크 만료 영향 없음

10. **펀딩 중 참여자 추가** (Option 2)

    - 기존 참여자 목표 고정 (1/N 유지 불가)
    - 전체 목표만 증가
    - 분쟁 최소화

11. **100% 환불 정책** (명확한 규칙)
    - 여행 취소: 100% 환불
    - 개인 탈퇴: 100% 환불
    - 가상계좌 만료: 100% 환불
    - 환불 수수료 없음

### ⏸️ 보류된 항목

1. **B2B 데이터 분석** - 최소 2년 후
2. **찌르기 스팸 방지** - 현재 규칙으로 충분
