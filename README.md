# Cotree — 회원·인증 도메인 & 리뷰 조회 성능 최적화

> 이 저장소는 프로그래머스 데브코스 클라우드 백엔드 최종 팀 프로젝트 **[Cotree](https://github.com/prgrms-web-devcourse-final-project/WEB3_4_SsamMuDan_BE)** (5인 · `2025.03 — 2025.05`)의 fork로, **김해찬**([@k-haechan](https://github.com/k-haechan))이 전담한 **회원·인증 도메인**과 **리뷰 조회 성능 최적화**를 중심으로 재정리한 문서입니다.

**Cotree**는 강의 콘텐츠(`TechTube`), 학습 자료(`TechBook`), 리뷰, 프로젝트 모집, 이력서, 커뮤니티 기능을 제공하는 개발자 역량 강화 플랫폼입니다.  
다인원 팀의 PR·이슈 기반 협업으로 도메인 경계를 나눠 개발했으며, **회원/인증 도메인 전반**을 책임지고 **"측정 → 병목 분석(`EXPLAIN`) → 인덱스·쿼리 설계 → 재측정"** 의 데이터 기반 성능 개선 사이클을 직접 수행했습니다.

- **배포 도메인**: ~~[www.cotree.site](https://www.cotree.site)~~ (서비스 종료)
- **원본 팀 저장소**: [prgrms-web-devcourse-final-project/WEB3_4_SsamMuDan_BE](https://github.com/prgrms-web-devcourse-final-project/WEB3_4_SsamMuDan_BE)
- **협업 기록**: [Cotree Project Notion](https://witty-wedelia-088.notion.site/Cotree-Project-1d873f8767a280f9afb0fbee49d83ed4)

---

## 담당 영역 한눈에 보기

| 영역 | 역할 | 스택 | 핵심 |
|---|---|---|---|
| **리뷰 조회 성능 최적화** | 병목 분석 · 인덱스/쿼리 개선 | MySQL · Flyway · QueryDSL · JMeter · Prometheus · Grafana | 복합 인덱스 설계 + 반정규화 `COUNT(*)` 제거 + DTO 프로젝션 → **응답 속도 2배 이상 개선** (783ms → P95 500ms 충족) |
| **JWT 인증 · 보안** | 설계 · 구현 | Spring Security · JJWT · Redis | HttpOnly 쿠키 기반 Stateless 인증 + **매 요청 DB 조회 제거** + 로그아웃 Refresh Token Redis 블랙리스트 |
| **소셜 로그인 · 이메일 인증** | 설계 · 구현 | OAuth 2.0 (Kakao) · Spring Mail (`@Async`) · Redis | 카카오 OAuth Fetch Join 최적화 + **`@Async` 비동기 메일 전송** + 이메일·SMS 이중 검증 회원가입 |

---

## 발표 영상

[![Cotree 팀 발표 영상](https://img.youtube.com/vi/gm7or86NtPI/maxresdefault.jpg)](https://www.youtube.com/watch?v=gm7or86NtPI)

> 이미지를 클릭하면 YouTube 팀 발표 영상으로 이동합니다.

---

## 1. 리뷰 조회 성능 최적화

### 문제 정의

JMeter, Prometheus, Grafana로 부하 테스트를 진행한 결과, 테크북 조회 API의 **평균 응답 속도가 783ms**로 목표 P95 기준(500ms)을 초과했습니다.  
`EXPLAIN`으로 실행 계획을 추적해 보니 리뷰 조회 경로에 세 가지 병목이 겹쳐 있었습니다.

1. `techEducation_review` 테이블에서 조건 필터(`tech_education_type_id`, `item_id`)와 최신순 정렬(`created_at DESC`)을 커버하는 인덱스가 없어 **Full Scan + filesort** 및 **N+1 조회** 발생
2. 페이지네이션마다 별도의 **`COUNT(*)` 집계 쿼리**가 추가 실행
3. 평점·리뷰 수만 필요한 시점에 `TechBook` / `TechTube` **전체 엔티티를 로딩**

### 개선 전 · 후 구조

```mermaid
flowchart LR
    subgraph Before["개선 전 (평균 783ms · P95 500ms 초과)"]
        B1["리뷰 목록 조회<br>Full Scan + filesort"] --> B2["COUNT(*) 추가 쿼리"] --> B3["TechBook / TechTube<br>전체 엔티티 로딩"]
    end

    subgraph After["개선 후 (응답 속도 2배 이상 개선)"]
        A1["복합 인덱스 스캔<br>(type_id, item_id, created_at DESC)"] --> A2["반정규화 컬럼 활용<br>COUNT(*) 제거"] --> A3["QueryDSL DTO 프로젝션<br>3개 컬럼만 조회"]
    end

    Before -. "EXPLAIN 분석 · commit #263" .-> After
```

### 3단계 개선 (코드 근거)

**① 쿼리 패턴에 1:1 매칭한 복합 인덱스 설계** — [`V3.1__create_review_index.sql`](src/main/resources/db/migration/V3.1__create_review_index.sql)  
리뷰 조회 쿼리(`WHERE tech_education_type_id = ? AND item_id = ? ORDER BY created_at DESC`)의 동등 조건 2개를 선두에 두고 정렬 컬럼을 뒤에 배치해, 인덱스 정렬 순서를 그대로 읽고 filesort와 Full Scan을 회피하도록 컬럼 순서를 의도적으로 설계했습니다.

```sql
-- src/main/resources/db/migration/V3.1__create_review_index.sql (commit #263)
CREATE INDEX idx_type_item_created_at
    ON techEducation_review (tech_education_type_id, item_id, created_at DESC);
```

**② 반정규화 컬럼 활용으로 `COUNT(*)` 쿼리 제거** — [`TechEducationReviewServiceImpl.java`](src/main/java/ssammudan/cotree/domain/review/service/TechEducationReviewServiceImpl.java)  
리뷰 등록 시 `TechBook` / `TechTube`에 누적 저장되는 `totalRating`, `totalReviewCount`를 재활용해, 리뷰 목록 조회 시 별도의 `SELECT COUNT(*)` 없이 `PageResponse.from(reviewList, pageable, totalReviewCount, avgRating)`을 조립하도록 변경했습니다.

**③ QueryDSL DTO 프로젝션 적용** — [`TechBookQueryRepository.java`](src/main/java/ssammudan/cotree/model/education/techbook/techbook/repository/TechBookQueryRepository.java), [`TechTubeQueryRepository.java`](src/main/java/ssammudan/cotree/model/education/techtube/techtube/repository/TechTubeQueryRepository.java)  
전체 엔티티 대신 `(id, totalRating, totalReviewCount)` 3개 컬럼만 `Projections.constructor`로 선택 조회해 불필요한 컬럼 전송과 영속성 컨텍스트 오버헤드를 줄였습니다.

**결과**: 불필요한 Full Scan·filesort·카운트 쿼리를 제거해 **API 응답 속도를 2배 이상 개선**했고, P95 500ms 기준을 안정적으로 충족했습니다.

---

## 2. 회원 · 인증 도메인 (`member` · `email` · `security`)

### 문제 정의

회원·인증 도메인은 "로그인을 붙이는 것"보다 운영 환경에서 드러나는 네 가지 문제를 해결하는 데 집중했습니다.

- **세션 부하 & 매 요청 DB 조회**: 세션은 확장성에 한계가 있고, JWT를 쓰더라도 매 필터 요청마다 DB에서 회원을 조회하면 Stateless의 이점이 사라집니다.
- **로그아웃된 토큰의 보안 공백**: 순수 JWT는 로그아웃 후에도 만료 전까지 토큰이 재사용될 수 있습니다.
- **가입 진입장벽**: 일반 폼 가입만 제공하면 이탈률이 높습니다.
- **동기 메일 발송 지연**: 외부 SMTP 서버 I/O를 요청 스레드에서 동기 처리하면 가입·인증 API 응답이 그대로 지연됩니다.

### 인증 · 자동 재발급 · 블랙리스트 흐름

```mermaid
sequenceDiagram
    participant C as Client (HttpOnly Cookie)
    participant F as JwtAuthenticationFilter
    participant R as Redis (Blacklist)
    participant API as Controller / Service

    C->>F: API 요청 (access_token, refresh_token)
    alt access_token 유효
        F->>F: JWT 클레임(mid, sub)으로 CustomUser 생성 (DB 조회 없음)
        F->>API: SecurityContext 인증 전달
    else access_token 만료 또는 누락
        F->>R: refresh_token 블랙리스트 여부 확인
        alt 블랙리스트 미등록 & 서명 유효
            F->>F: 새 access_token 발급 (Set-Cookie)
            F->>API: SecurityContext 인증 전달
        else 블랙리스트 등록 또는 만료
            F-->>C: 401 Unauthorized (CustomAuthenticationEntryPoint)
        end
    end
```

### 핵심 설계 (코드 근거)

**① Stateless JWT + 매 요청 DB 조회 제거** — [`JwtAuthenticationFilter.java`](src/main/java/ssammudan/cotree/global/config/security/filter/JwtAuthenticationFilter.java), [`CustomUserDetailsService.java`](src/main/java/ssammudan/cotree/global/config/security/user/CustomUserDetailsService.java), [`MemberFactory.java`](src/main/java/ssammudan/cotree/model/member/member/entity/MemberFactory.java)  
초기에는 `JwtAuthenticationFilter`에서 매 요청마다 `memberRepository.findById()`를 호출했습니다. 커밋 `#263`에서 이를 리팩토링해 JWT 클레임(`mid`, `sub`)만으로 경량 `Member`를 생성하고, 실제 DB 조회는 필요한 MVC/Service 계층에서만 수행하도록 책임을 분리했습니다. 또한 `/api/v1/member/signup`, `/api/v1/member/signin` 같은 `permitAll` 경로는 JWT 필터 검증 자체를 건너뛰도록 처리했습니다.

**② HttpOnly 쿠키 + Redis Refresh Token 블랙리스트** — [`AccessTokenService.java`](src/main/java/ssammudan/cotree/global/config/security/jwt/AccessTokenService.java), [`RefreshTokenService.java`](src/main/java/ssammudan/cotree/global/config/security/jwt/RefreshTokenService.java), [`TokenBlacklistService.java`](src/main/java/ssammudan/cotree/global/config/security/jwt/TokenBlacklistService.java), [`MemberController.java`](src/main/java/ssammudan/cotree/domain/member/controller/MemberController.java)  
- XSS 방어를 위해 토큰을 `HttpOnly; Secure; SameSite=None` 쿠키로 발급하고, Refresh Token에 고유 식별자 `jti`(UUID)를 포함했습니다.
- 로그아웃(`/api/v1/member/signout`) 시 쿠키를 즉시 만료(`Max-Age=0`)시키는 동시에, Refresh Token의 남은 유효 기간만큼 Redis(`blacklist:<token>`)에 등록해 재발급 경로에서의 무단 재사용을 차단했습니다.
- 인증·인가 예외는 [`CustomAuthenticationEntryPoint.java`](src/main/java/ssammudan/cotree/global/config/security/exception/CustomAuthenticationEntryPoint.java) · [`CustomAccessDeniedHandler.java`](src/main/java/ssammudan/cotree/global/config/security/exception/CustomAccessDeniedHandler.java)로 일관된 응답 포맷으로 통합했습니다.

**③ 카카오 OAuth 2.0 연동 + Fetch Join 최적화** — [`OAuth2UserService.java`](src/main/java/ssammudan/cotree/global/config/security/oauth/OAuth2UserService.java), [`OAuth2Response.java`](src/main/java/ssammudan/cotree/global/config/security/oauth/dto/OAuth2Response.java), [`KakaoResponse.java`](src/main/java/ssammudan/cotree/global/config/security/oauth/dto/KakaoResponse.java), [`OAuthRepository.java`](src/main/java/ssammudan/cotree/model/member/oauth/repository/OAuthRepository.java), [`OAuth2SuccessHandler.java`](src/main/java/ssammudan/cotree/global/config/security/oauth/handler/OAuth2SuccessHandler.java)  
- `OAuth2Response` 인터페이스로 제공자별 응답 스펙을 추상화(`KakaoResponse` 구현)해 추후 타 소셜 공급자 확장에 대비했습니다.
- `OAuthRepository.findByProviderId()`에 `@EntityGraph(attributePaths = {"member"})`를 적용해 소셜 로그인 시 `OAuth → Member`를 단일 쿼리로 조회했습니다.
- 기존 이메일로 가입된 회원은 최초 소셜 로그인 시 `OAuth` 엔티티를 자동 연결한 뒤 JWT 쿠키를 발급하고 프론트 콜백(`/login/callback`)으로 리다이렉트합니다.

**④ `@Async` 비동기 이메일 인증 & 이중 검증 회원가입** — [`EmailService.java`](src/main/java/ssammudan/cotree/domain/email/service/EmailService.java), [`MemberServiceImpl.java`](src/main/java/ssammudan/cotree/domain/member/service/MemberServiceImpl.java)  
- 느린 외부 SMTP I/O가 사용자 응답을 블로킹하지 않도록 `EmailService.sendCode()`에 `@Async`를 적용해 요청 스레드에서 분리했습니다.
- `SecureRandom`으로 6자리 인증 코드를 생성해 Redis(`signup:email:<email>`)에 3분 TTL로 저장하고, 검증 성공 시 가입 완료까지 여유를 두기 위해 TTL을 10분으로 연장합니다.
- 회원가입 시 Redis의 이메일·SMS 인증 상태를 모두 확인한 뒤 키를 즉시 삭제하며, DB UNIQUE 제약 위반(`DataIntegrityViolationException`)을 캐치해 동시 중복 가입을 방어했습니다.
- 비밀번호 재설정(`/api/v1/member/update/password`)은 비로그인 상태에서도 동작해야 하므로 Security 인증 객체 의존성을 제거하고 Redis 이메일 인증 상태 기반으로 처리하도록 개선했습니다(`#237`, `#263`).

---

## 기술 스택

| 구분 | 기술 |
|---|---|
| **Backend** | Java 21 · Spring Boot 3.4.4 · Spring Data JPA · QueryDSL 5.0 |
| **Security / Auth** | Spring Security · JJWT 0.12.6 · OAuth 2.0 (Kakao) · Redis 7.4 · Spring Mail |
| **Database / Migration** | MySQL 8.0 · Flyway · H2 (Test) |
| **Infra / CI·CD** | AWS EC2 / S3 / SSM · Terraform (IaC) · Docker Compose · GitHub Actions (Blue-Green 무중단 배포) |
| **Monitoring / Test** | JMeter · Prometheus · Grafana · Spring Boot Actuator · JUnit 5 · Fixture Monkey · AutoParams · JaCoCo |

---

## 실행 및 테스트

```bash
# 1. 로컬 인프라 (MySQL 8.0, Redis 7.4, MySQL Exporter)
docker compose -f docker/database/db-docker-compose.yml up -d

# 2. 모니터링 스택 (Prometheus, Grafana)
docker compose -f docker/monitoring/monitoring-docker-compose.yml up -d

# 3. 테스트 실행 (H2 인메모리 DB · test 프로파일)
./gradlew test
```

- 주요 단위/컨트롤러 테스트: [`MemberControllerTest`](src/test/java/ssammudan/cotree/domain/member/controller/MemberControllerTest.java), [`MemberServiceTest`](src/test/java/ssammudan/cotree/domain/member/service/MemberServiceTest.java), [`TechEducationReviewServiceTest`](src/test/java/ssammudan/cotree/domain/review/service/TechEducationReviewServiceTest.java), [`TechEducationReviewRepositoryTest`](src/test/java/ssammudan/cotree/model/review/review/repository/TechEducationReviewRepositoryTest.java)