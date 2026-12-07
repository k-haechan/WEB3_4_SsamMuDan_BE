# 🌳 Cotree - 개발자 교육 플랫폼 (2025.03 ~ 2025.05)

> **인프런과 유사한 개발자 교육 플랫폼 백엔드**  
> 안정적인 인증·보안 환경 구축과 데이터 기반 성능 최적화에 중점을 두었으며, **회원/인증 도메인을 전담**하고 **리뷰 조회 성능을 2배 이상 개선**했습니다.

| 항목 | 내용 |
|---|---|
| **진행 기간** | 2025.03 ~ 2025.05 (프로그래머스 데브코스 클라우드 백엔드 최종 프로젝트) |
| **팀 구성** | 백엔드 팀 프로젝트 (5인) · PR·이슈 기반 협업 |
| **담당 역할** | 회원/인증 도메인 전담 (JWT, OAuth2, 이메일 인증) & 리뷰 조회 성능 최적화 |
| **핵심 성과** | 리뷰 조회 API 응답 속도 **2배 이상 개선** (개선 전 평균 **783ms** → P95 500ms 기준 충족) |

- **발표 영상**: [YouTube 팀 발표 영상](https://www.youtube.com/watch?v=gm7or86NtPI)
- **서비스 링크**: [https://www.cotree.site](https://www.cotree.site)
- **원본 팀 GitHub**: [prgrms-web-devcourse-final-project/WEB3_4_SsamMuDan_BE](https://github.com/prgrms-web-devcourse-final-project/WEB3_4_SsamMuDan_BE)
- **협업 기록**: [Cotree Project Notion](https://witty-wedelia-088.notion.site/Cotree-Project-1d873f8767a280f9afb0fbee49d83ed4)
- **포트폴리오**: [https://k-haechan.github.io/](https://k-haechan.github.io/)

---

## 📌 프로젝트 소개

강의 콘텐츠(TechTube), 학습 자료(TechBook), 리뷰, 커뮤니티, 프로젝트/이력서 기능을 제공하는 개발자 교육 플랫폼입니다.  
다인원 팀(5인)의 PR·이슈 기반 협업으로 도메인 경계를 나눠 개발했으며, **회원/인증 도메인 전반**을 책임지고 **"측정 → 병목 분석(`EXPLAIN`) → 인덱스 설계 → 재측정"** 의 데이터 기반 성능 개선 사이클을 직접 수행했습니다.

---

## 🛠 기술 스택

| 분류 | 기술 |
|---|---|
| **Language / Framework** | Java 21, Spring Boot 3.4.4, Spring Data JPA, QueryDSL 5.0 |
| **Security / Auth** | Spring Security, JWT (JJWT 0.12.6), OAuth 2.0 (Kakao), Redis |
| **Database / Migration** | MySQL, Flyway, H2 (Test) |
| **Infra / CI·CD** | AWS S3, Terraform (AWS IaC), Docker / Docker Compose, GitHub Actions |
| **Monitoring / Perf** | JMeter, Prometheus, Grafana, Spring Boot Actuator |
| **Docs / Test** | SpringDoc OpenAPI (Swagger UI), JUnit 5, Fixture Monkey, AutoParams, JaCoCo |

---

## 🚀 주요 기능

- **회원 및 인증**: 이메일 인증 회원가입, JWT 기반 로그인/로그아웃, 카카오 OAuth 2.0 소셜 로그인, 회원 정보 조회·수정, 비밀번호 재설정
- **교육 콘텐츠**: TechTube(강의) · TechBook(학습 자료) 조회 및 결제
- **리뷰**: 교육 콘텐츠별 리뷰 등록·조회 및 최신순/평점순 정렬
- **커뮤니티 & 커리어**: 커뮤니티 게시글·댓글, 프로젝트 모집, 이력서 관리

---

## 🙋‍♂️ 나의 역할

**회원·인증 도메인 전반의 설계 및 개발과 리뷰 조회 성능 최적화를 담당했습니다.**

- **JWT Stateless 인증/인가 시스템 구축**
  - Spring Security + JWT 기반으로 `JwtAuthenticationFilter`, `AccessTokenService`, `RefreshTokenService`를 구현하여 HttpOnly 쿠키 기반의 무상태(stateless) 인증 체계를 구성했습니다.
  - Access Token 만료 시 유효한 Refresh Token으로 Access Token을 자동 재발급하도록 처리하고, `permitAll` 경로는 JWT 필터 검증을 건너뛰도록 최적화했습니다.
  - API 경로별 보안 규칙과 예외 핸들러(`CustomAuthenticationEntryPoint`, `CustomAccessDeniedHandler`)를 구성해 일관된 인증/인가 에러 응답을 제공했습니다.
- **Redis 기반 로그아웃 토큰 블랙리스트**
  - 로그아웃 시 쿠키의 토큰을 제거함과 동시에 `TokenBlacklistService`를 통해 Refresh Token을 남은 만료 시간만큼 Redis 블랙리스트에 등록하여, 로그아웃된 토큰의 재사용을 차단했습니다.
- **카카오 OAuth 2.0 소셜 로그인 연동**
  - `OAuth2UserService`, `KakaoResponse`, `OAuth2SuccessHandler`, `OAuth2FailureHandler`를 구현해 카카오 소셜 로그인을 도입했습니다.
  - 소셜 계정 조회 시 `OAuth → Member` Fetch Join을 적용해 추가 조회 쿼리를 방지했습니다.
- **이메일 인증 회원가입 및 비동기 메일 전송**
  - `EmailService`에서 6자리 인증 코드를 생성해 Redis TTL(3분, 검증 성공 시 10분 연장)로 관리하는 이메일 인증 회원가입 및 비밀번호 재설정 절차를 구현했습니다.
  - 이메일 전송 메서드(`sendCode`)에 `@Async` 비동기 처리를 적용해 외부 SMTP I/O로 인한 응답 지연을 제거했습니다.
- **회원 관리 기능 구현 및 버그 개선**
  - 회원가입(중복 가입 방지), 회원 정보 조회·수정(프로필 이미지 포함), 비밀번호 변경(Redis 인증 상태 기반) 기능을 구현했습니다.

---

## 📈 트러블슈팅 및 성능 개선

### 1. [성능] 리뷰 조회 지연 → 복합 인덱스 직접 설계 및 쿼리 최적화

- **문제 발견**
  - JMeter, Prometheus, Grafana를 활용해 부하 테스트를 진행한 결과, 테크북 조회 API의 **평균 응답 속도가 783ms**로 목표 P95 기준(500ms)을 초과하는 병목을 확인했습니다.
- **원인 분석**
  - `EXPLAIN` 실행 계획 분석을 통해 리뷰 목록 조회 쿼리에서 **정렬 풀스캔(Full Scan / filesort) 및 N+1 쿼리**가 발생하고 있음을 파악했습니다.
- **해결 방법**
  - 리뷰 조회 쿼리 패턴(`WHERE tech_education_type_id = ? AND item_id = ? ORDER BY created_at DESC`)에 정확히 맞춘 **복합 인덱스를 직접 설계·적용**했습니다.
  - QueryDSL DTO 프로젝션으로 필요한 컬럼만 선택 조회하고, 반정규화를 활용해 불필요한 `count` 쿼리를 제거했습니다.

```sql
-- src/main/resources/db/migration/V3.1__create_review_index.sql (commit #263)
-- 최신순 정렬 최적화를 위한 복합 인덱스
CREATE INDEX idx_type_item_created_at
    ON techEducation_review (tech_education_type_id, item_id, created_at DESC);
```

- **개선 결과**
  - 인덱스 컬럼 순서가 필터 조건(2개) + 정렬(`created_at DESC`)과 일치해 불필요한 Full Scan 및 filesort를 회피했습니다.
  - **API 응답 속도가 2배 이상 향상**되어 안정적인 응답 속도를 확보했습니다.

---

### 2. [보안] 인증 상태 관리 → JWT Stateless + Redis 토큰 블랙리스트

- **문제**: 세션 기반 인증은 서버 메모리 부하 및 수평 확장성 한계가 있고, 순수 JWT만 사용할 경우 로그아웃된 토큰이 만료 전까지 재사용될 수 있는 보안 공백이 존재했습니다.
- **해결**: `JwtAuthenticationFilter` · `AccessTokenService` · `RefreshTokenService`로 Stateless 인증 구조를 구현하고, `TokenBlacklistService`로 로그아웃된 Refresh Token을 남은 유효 기간 동안 Redis 블랙리스트에 보관해 보안 공백을 해소했습니다.

---

### 3. [UX] 가입 진입장벽·응답 지연 → 카카오 OAuth 2.0 + 이메일 비동기 처리

- **문제**: 일반 회원가입 절차가 번거로워 가입 진입장벽이 있었고, 이메일 인증 코드 발송 시 동기 SMTP I/O가 API 응답을 지연시켰습니다.
- **해결**: 카카오 OAuth 2.0 소셜 로그인을 연동해 가입 접근성을 높이고, 이메일 인증 발송 로직(`EmailService.sendCode`)을 `@Async` 비동기 처리로 분리해 사용자 응답 지연을 제거했습니다.

---

## 💡 기술 선택 근거

| 기술 / 설계 | 선택 이유 |
|---|---|
| **복합 인덱스 컬럼 순서 설계** | 쿼리의 `WHERE` 조건(`tech_education_type_id`, `item_id`)과 `ORDER BY`(`created_at DESC`)를 1:1로 매칭해야 인덱스 정렬을 그대로 활용하고 filesort와 Full Scan을 회피할 수 있어 컬럼 순서를 의도적으로 설계했습니다. |
| **JWT + Redis 블랙리스트** | Stateless 구조로 서버 세션 부하를 줄이면서, 로그아웃 시 Redis 블랙리스트로 토큰 무효화 보안 공백을 메웠습니다. |
| **이메일 전송 `@Async` 비동기 분리** | 외부 메일 서버 통신은 느린 I/O 작업이므로 요청 스레드와 분리해 사용자 응답 속도를 보호했습니다. |

---

## 🔗 담당 주요 API

### 회원 (`/api/v1/member`)

| Method | Endpoint | 설명 |
|---|---|---|
| `POST` | `/api/v1/member/signup` | 회원가입 |
| `POST` | `/api/v1/member/signin` | 로그인 (Access / Refresh Token 쿠키 발급) |
| `GET` | `/api/v1/member/signout` | 로그아웃 (쿠키 삭제 및 Refresh Token 블랙리스트 등록) |
| `GET` | `/api/v1/member` | 내 회원 정보 조회 |
| `PUT` | `/api/v1/member` | 회원 정보 수정 |
| `PATCH` | `/api/v1/member/update/password` | 비밀번호 변경 (Redis 이메일 인증 확인) |

### 이메일 인증 (`/api/v1/email`)

| Method | Endpoint | 설명 |
|---|---|---|
| `POST` | `/api/v1/email/code` | 이메일 인증 코드 비동기 발송 (`@Async`, Redis TTL 3분) |
| `POST` | `/api/v1/email/code/verify` | 이메일 인증 코드 검증 (검증 시 TTL 10분 연장) |

---

## 📂 주요 관련 디렉토리 구조

```text
src/main/
├── java/ssammudan/cotree/
│   ├── domain/
│   │   ├── member/                    # 회원가입, 로그인/로그아웃, 회원 정보 조회·수정, 비밀번호 변경
│   │   ├── email/                     # 비동기 이메일 인증 코드 발송 및 검증
│   │   ├── education/                 # TechTube, TechBook
│   │   └── review/                    # 교육 콘텐츠 리뷰
│   ├── global/config/security/
│   │   ├── filter/                    # JwtAuthenticationFilter
│   │   ├── jwt/                       # AccessTokenService, RefreshTokenService, TokenBlacklistService
│   │   ├── oauth/                     # OAuth2UserService, KakaoResponse, Success/Failure Handler
│   │   └── user/                      # CustomUser, CustomUserDetailsService
│   └── model/                         # JPA Entity 및 QueryDSL Repository
└── resources/
    └── db/migration/
        └── V3.1__create_review_index.sql  # 리뷰 최신순 조회 복합 인덱스 마이그레이션
```