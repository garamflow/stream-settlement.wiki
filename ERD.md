![stream-settlement](https://github.com/user-attachments/assets/a5f02bf1-d662-4228-b2be-1d36e479a765)


# 스트리밍 서비스 ERD 설명

## 1. 핵심 도메인 엔티티

### 1.1 Member (회원)
- 시스템의 사용자를 관리하는 엔티티
- **역할(Role)**: ANONYMOUS, MEMBER, CREATOR로 구분
- 컨텐츠 제작자와 일반 사용자를 구분하여 관리
- 이메일 기반의 유니크한 식별자 관리

### 1.2 ContentPost (컨텐츠)
- 크리에이터가 업로드한 영상 컨텐츠 정보
- 조회수(total_views)와 시청 시간(total_watch_time) 추적
- 상태(ContentStatus)를 통해 ACTIVE, INACTIVE, DELETED 관리
- Member와 1:N 관계 (한 회원이 여러 컨텐츠 제작 가능)

### 1.3 Advertisement (광고)
- 광고주가 등록한 광고 정보
- 조회당 단가(price_per_view) 관리
- Member(광고주)와 1:N 관계
- ContentPost와 N:M 관계 (AdvertisementContentPost를 통해 매핑)

## 2. 통계 및 로그 엔티티

### 2.1 ContentStatistics (컨텐츠 통계)
- 컨텐츠별 통계 정보 관리
- 기간별(DAILY, WEEKLY, MONTHLY, YEARLY) 통계 데이터 저장
- 조회수, 시청시간 등의 누적 데이터 관리
- ContentPost와 1:N 관계

### 2.2 MemberContentWatchLog (컨텐츠 시청 로그)
- 사용자의 컨텐츠 시청 기록
- 재생 위치, 총 시청 시간 추적
- 시청 상태(StreamingStatus) 관리: IN_PROGRESS, PAUSED, STOPPED, COMPLETED
- Member, ContentPost와 각각 N:1 관계

### 2.3 MemberAdWatchLog (광고 시청 로그)
- 사용자의 광고 시청 기록
- 광고 재생 위치 및 상태 추적
- Member, Advertisement, ContentPost와 각각 N:1 관계

### 2.4 DailyWatchedContent (일일 시청 컨텐츠)
- 일별 시청된 컨텐츠 목록 관리
- 중복 조회수 방지를 위한 기록
- ContentPost와 N:1 관계

## 3. 정산 관련 엔티티

### 3.1 Settlement (정산)
- 컨텐츠별 수익 정산 정보
- 컨텐츠 수익과 광고 수익 구분 관리
- 정산 상태(SettlementStatus) 관리: CALCULATED, COMPLETED, FAILED
- ContentPost와 N:1 관계

### 3.2 SettlementRate (정산 비율)
- 정산 유형별 수익 분배 비율 관리
- 조회수 구간별 차등 정산 비율 적용
- 기간별 정산 비율 이력 관리 (applied_at, expired_at)

## 4. 매핑 엔티티

### 4.1 AdvertisementContentPost
- 광고와 컨텐츠 간의 N:M 관계 매핑
- 어떤 컨텐츠에 어떤 광고가 삽입되었는지 관리
- Advertisement, ContentPost와 각각 N:1 관계

## 5. 주요 연관관계 설명

1. **Member - ContentPost**
   - 크리에이터가 제작한 컨텐츠 관리
   - 1:N 관계 (한 회원이 여러 컨텐츠 보유)

2. **Member - Advertisement**
   - 광고주가 등록한 광고 관리
   - 1:N 관계 (한 회원이 여러 광고 보유)

3. **ContentPost - Advertisement**
   - 컨텐츠에 삽입된 광고 관리
   - N:M 관계 (AdvertisementContentPost 엔티티를 통해 매핑)

4. **ContentPost - ContentStatistics**
   - 컨텐츠별 통계 데이터 관리
   - 1:N 관계 (하나의 컨텐츠가 여러 기간의 통계 보유)

5. **ContentPost - Settlement**
   - 컨텐츠별 정산 정보 관리
   - 1:N 관계 (하나의 컨텐츠가 여러 정산 기록 보유)