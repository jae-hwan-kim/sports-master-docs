# 개발 진행 현황

> 새 세션 시작 시 이 문서를 먼저 읽어 컨텍스트를 복원하세요.
> 최종 갱신: 2026-12-07 (git + 파일 실측 기준)

---

## 현재 단계

**스토어 심사 대응 기능 구현·운영 배포 완료 · 마켓 출시 준비 중**

- BE: 15개 도메인 모듈 가동 중 (Railway 운영 배포). 신고·차단, 탈퇴 익명화, 관리 화면, 약관 웹페이지 추가. 채팅/일정/광고 모듈 미구현
- FE: 명인·고객 화면 전량 구현 + 신고·차단·약관 동의. Android preview APK + iOS TestFlight 배포 중
- 출시: Google·Apple 모두 개인 계정으로 먼저 출시 후 회사 계정으로 이전 (2026-11-29 확정, 대한민국만 배포)

---

## 리포 구조

루트 `sports-master/`는 껍데기이고, 3개 서브 디렉터리가 **각각 독립 git 리포**다.

| 리포 | 최근 커밋 | 작업 상태 |
|------|-----------|-----------|
| `sports-master-web` | `c9a7cc9` feat: 탈퇴 시 Apple 연결 해제를 위한 재인증 추가 | **`feat/store-review` 브랜치**, origin 푸시됨, main 미병합 |
| `sports-master-api` | `d5d3a50` feat: /legal 목차 페이지 추가 | **`feat/store-review` 브랜치**, origin 푸시됨, main 미병합 |
| `sports-master-docs` | 이 문서 갱신 커밋 | main (HTTPS 리모트 인증 실패 시 SSH URL로 푸시) |
| `sports-master` (루트) | `0fc6e4e` feat: 명인 탭 네비게이터 구성 | 서브 디렉터리 전부 untracked 상태 유지, 리모트 없음 |

---

## 배포

| 대상 | 방법 | 최근 배포 |
|------|------|-----------|
| API | `railway up -p c47ff39d-74a9-48d0-a6f6-c10750fe602c -e production -s sports-master-api` (작업트리 업로드) → `sports-master-api-production.up.railway.app` | 2026-12-07 (`feat/store-review` 작업트리) |
| Android (테스트) | `eas build -p android --profile preview` (APK) | 12/4 이후 빌드에 심사 대응 기능 포함 |
| Android (스토어) | `eas build -p android --profile production` (AAB) → `eas submit` (internal 트랙) | Play 계정 준비 중 |
| iOS | `eas build -p ios --profile production --auto-submit` → TestFlight | 12/4 이후 빌드에 심사 대응 기능 포함 |

- **운영 Railway 프로젝트는 `accurate-art`(`c47ff39d-…`, Postgres 포함)**. api 폴더에 연결된 `sports-master-api` 프로젝트는 비어 있는 옛 프로젝트라 railway 명령에 `-p`/`-e`/`-s`를 반드시 붙인다 (12/7 한 번 잘못 배포한 적 있음)
- Railway `NODE_ENV=staging` (12/7 확인) → TypeORM `synchronize: true`, `migrationsRun: false`. `src/migrations`에 마이그레이션 5개가 있지만 `NODE_ENV=production`으로 바꿀 때부터 실행됨
- 파일 업로드: Cloudflare R2 (`common/storage/storage.service.ts`)
- EAS 무료 플랜은 월 Android 빌드 한도가 있음 → 소진 시 `eas build --local` 사용
- `railway logs`에 `Starting Container`만 보이는 경우가 있음 → `/swagger` 응답으로 기동 확인

---

## BE (NestJS + TypeORM + PostgreSQL)

### 가동 중인 모듈 — `app.module.ts` 등록

| 모듈 | 주요 엔드포인트 |
|------|-----------------|
| `auth` | `POST /auth/login` `register` `refresh` `logout`, 소셜 3종(`kakao`/`google`/`apple`), `GET kakao/callback`, `check-email` `check-nickname`, `DELETE withdraw` |
| `users` | `GET/PATCH /users/me` |
| `expert-profiles` | `GET/POST/PATCH /expert-profiles/me`, `POST me/uploads`, `GET /expert-profiles`(명인탐색 목록), `GET /:id` |
| `certifications` | `POST /certifications`, `GET me`, `GET`, `PATCH /:id/status`(관리자 승인) |
| `diagnoses` | `POST /diagnoses`, `GET my-sent`, `GET incoming`, `PATCH /:id/view`, `DELETE /:id` |
| `reviews` | `POST`, `GET link`, `GET me` `me/summary`, `GET experts/:id` `experts/:id/summary`, `GET written-by-me`, `PATCH/DELETE /:id`, `POST /:id/delete-request` |
| `home` | `GET expert-grade` `featured-experts`(이달의 소개 명인) `diagnosis-requests/preview`, `POST review-request`, `PATCH mode`(명인↔고객 전환) |
| `customer-profiles` | `GET regions`, `GET/PATCH me` |
| `favorite-experts` | `POST/DELETE /:expertProfileId`, `GET /:id/status`, `GET me` |
| `ai-recommendations` | `GET /recommendations/masters` (빠른 추천) |
| `r` (리뷰 링크 중계) | `GET /r/review` — https 링크 → 앱 딥링크 리다이렉트 |
| `moderation` | `POST /reports`(신고), `POST/GET /blocks`, `DELETE /blocks/:id`(차단·해제). 금칙어 검사, 차단·숨김 콘텐츠 노출 필터 |
| `admin-auth` | `POST /admin/login` — 관리자 계정 로그인. 같은 아이디 5회 실패 시 15분 잠금(서버 메모리, 재시작 시 초기화) |
| `admin` | `GET /admin`(관리 화면 HTML), `summary`, 신고 `reports/:id/resolve·reject·revert`, 리뷰 삭제요청 `delete-requests/:id/approve·reject`, `users` 검색·`users/:id/delete`, 자격증 `certifications/:id/approve·reject` |
| `legal` | `GET /legal`(목차), `terms`, `privacy`, `account-deletion`, `support` — 스토어 제출용 웹페이지 |

### 공통 인프라

- `common/interceptors/response.interceptor.ts` + `common/dto/response.dto.ts` — 응답 래핑
- `common/filters/global-exception.filter.ts`
- `common/guards/` — `jwt-auth.guard.ts`, `admin-guard.ts`
- `common/decorators/api-data-response.decorator.ts` — Swagger 응답 스키마
- `common/storage/` — R2 업로드
- `config/logger.config.ts` — Winston

### 주요 변경 (2026-09-29 이후)

- 탈퇴 시 unique 컬럼 null 처리 → 같은 email/nickname 재가입 허용, 소셜 탈퇴 후 재로그인 시 온보딩 재진입
- 명인 프로필 자동 생성, 리뷰 평점 반영, 명인 단위 리뷰 링크
- 이달의 소개 명인 승인 조건 제거, 닉네임 fallback(`name` 컬럼)

### 스토어 심사 대응 (2026-12-04 ~ 12-07, `feat/store-review`)

- DB: 숨김(`hiddenAt`)·약관 동의·신고·차단·관리자 계정 테이블/컬럼 추가 (마이그레이션 `1794200000000`~`1794400000000`)
- 이용약관 동의 기록, 정지 계정 로그인 차단
- **탈퇴 = 익명화**: 이메일·닉네임·전화번호 삭제 + 비활성화, 명인은 프로필·자격증 URL 삭제와 받은 리뷰 숨김, 고객이 쓴 리뷰는 숨김·내용 삭제. Apple 로그인은 연결 해제. 기존 탈퇴자는 `scripts/anonymize-withdrawn.ts`
- 관리 화면(`/admin`): 로그인 + 탭(신고 / 리뷰 삭제 요청 / 자격증 검수 / 계정 삭제). 처리자는 DB에 기록, 계정 삭제만 서버 로그에 기록. 기존 `X-Admin-Key`는 API용으로만 남음
  - 신고 조치 시 같은 대상의 다른 대기 신고도 함께 조치 완료, 기각은 한 건만
  - 리뷰 삭제 요청 승인 = 숨김 + 평점 재계산 (복구 버튼 없음)
  - 계정 삭제 탭은 가입 이메일을 정확히 입력해야 검색됨. 앱과 같은 익명화, 되돌릴 수 없음
- 관리자 계정 생성·비밀번호 변경: `railway run -p c47ff39d-74a9-48d0-a6f6-c10750fe602c -e production -s Postgres node dist/scripts/create-admin.js --username=<아이디> --name=<표시이름>` (별도 터미널, 같은 아이디면 비밀번호 재설정). 운영에 `admin` 계정 생성됨 — 임시 비밀번호라 변경 필요

### Entity/DTO만 있고 모듈 미구현

`chat-rooms`, `schedules`, `ad-campaigns`

---

## FE (React Native + Expo)

### 명인 플로우

- **인증**: `Onboarding` → `Login`(소셜 3종) → `SignUp` → `SignUpRoleSelect` → `MasterVerification` → `MasterWelcome`
- **명인 탭** (`MasterTabNavigator`): `MasterHome` / `MasterDiagnosis` / `MasterProfile`
- **명인 프로필 스택** (`MasterProfileStackNavigator`): `MasterDetailProfile`, `MasterDetailProfileEdit`, `MasterProfileEdit`, `MasterReview`, `MasterSettings`, `MasterMessageGuide`, `MasterPhoneChange`

### 고객 플로우

- **고객 탭** (`CustomerTabNavigator`): `CustomerHome` / `CustomerExplore`(명인탐색) / `CustomerProfile`
- **온보딩 설문**: `CustomerWelcome` → `RegionSelectQ1` → `OnboardingQ2GenderAge` → `SurveyKeywordSelect` → `RecommendedMasters`
- **명인 빠른추천**: `MasterQuickRecommend` → `RecommendedMasters`
- **명인 상세·저장**: `CustomerMasterDetail`, `FavoriteExperts`
- **리뷰**: `ReviewWrite`, `MyReviews`, `MyReviewEdit`
- **설정**: `CustomerSettings` (명인 모드 전환 토글)
- **신고·차단** (12/4): 신고·차단 화면, 차단 목록, 문의하기. 가입 시 이용약관 필수 동의, 약관·처리방침 모달(11/27)에 신고·차단·탈퇴 처리·위탁 업체 반영. 탈퇴 시 Apple 재인증 후 연결 해제
- `ModeHomeNavigator`가 명인/고객 모드에 따라 홈 분기

### 공통

- 컴포넌트: `components/` 루트 + `expert/` `onboarding/` `profile/` `review/`
- 훅 44개 (`src/hooks/`) — TanStack Query 연동
- `Text` → `AppText` 전환, 폰트 스케일 제한 적용. Pretendard Regular/SemiBold/Bold
- `schema.ts`는 운영 API Swagger 기준으로 재생성

### QA 진행

| 차수 | 날짜 | 주요 내용 |
|------|------|-----------|
| 1~2차 | 10-25 | 홈 인사말, 링크 보내기, 온보딩 여백, 뒤로가기 정리 |
| 3차 | 10-26 | 빈 화면, 모드 토글, 프로필 저장·업로드 연동 |
| 4차 | 10-26 | 계정설정·명인홈·상세수정·진단요청·명인탐색 400 |
| 5차 | 10-27 | 빠른추천·설문 Q1~Q3, 리뷰 작성/수정·삭제, 저장한명인 |
| 6차 | 10-28 | 명인 상세 키워드 칩 레이어, 상세프로필 이미지 크게보기, 추천명인 종료 버튼 위치 |
| 이후 | 11-17 ~ 12-02 | 명인 등급 메달, 표시 이름·소개글 편집, 채팅URL 분리, 고객 설정·마이페이지 스타일, 닉네임 색상 Figma 맞춤 |

### 소셜 로그인 구현 방식

| 제공자 | 앱 구현 | 서버로 넘기는 값 |
|--------|---------|------------------|
| 구글 | `@react-native-google-signin/google-signin` (네이티브 SDK) | `idToken` |
| 애플 | `expo-apple-authentication` (iOS 전용) | `identityToken` |
| 카카오 | `expo-web-browser`로 웹 OAuth 직접 구성 | `code` + `redirectUri` |

구글은 2026-09-29에 브라우저 OAuth(`expo-auth-session`)에서 네이티브 SDK로 전환했다 — Google이 Android 유형 클라이언트의 custom URI scheme을 차단하기 때문. [ADR 005](../adr/005-android-google-native-signin.md) 참고.

훅: `hooks/useGoogleAuth.ts` `useKakaoAuth.ts` `useAppleAuth.ts`(SDK 호출) + `useGoogleLogin.ts` `useKakaoLogin.ts` `useAppleLogin.ts`(서버 전송).

---

## Claude Code Workflow (Harness)

| 스크립트 | 상태 |
|----------|------|
| `sports-master/.claude/workflows/ia-to-dto.workflow.js` | 실행 완료 — Entity/DTO 전량 생성 |
| `sports-master/.claude/workflows/review-and-fix.workflow.js` | 실행 완료 (구조/코드품질/기능/IA스펙 4 리뷰어 + Fixer, Notion 리뷰어는 `syncNotion: true`일 때만) |
| `sports-master-web/.claude/workflows/figma-to-screen.workflow.js` | 1회 실행 (로그인 화면). 이후 화면은 전부 수작업 진행 |
| `sports-master-api/.claude/workflows/dto-to-module.workflow.js` | **미실행** — 7개 모듈 모두 수작업으로 구현됨 (`0d4e2bb`에서 커밋됨) |

> 알려진 이슈: `Workflow` 툴이 `args`를 파싱된 객체가 아닌 JSON 문자열로 넘김. 두 워크플로우 최상단에 `typeof args === 'string' ? JSON.parse(args) : args` 방어 코드 적용됨.

---

## 다음 할 일

1. **운영 `admin` 비밀번호 변경**, 기획자용 계정(예: `planner`) 생성 — 처리자 구분용
2. **기획자 확인** — 관리 화면·`/legal` 페이지·12/4 이후 앱 빌드 점검 요청
   - 기획 결정 대기 A~F (탈퇴자 리뷰는 일단 평점에서 제외로 구현 — 답이 다르면 `refresh-expert-stats.ts` 수정)
   - 처리방침 법적 검토: 국외 이전 국가, 증상(건강정보) 별도 동의, 운영자 개인 이메일 공개 여부
3. **남은 실기기 확인** — Android 신고·차단·탈퇴, 소셜 로그인 탈퇴 시 Apple 연결 해제, R2 파일 실제 삭제 (iOS 시뮬레이터는 12/4 확인 완료). Apple 연결 해제용 키 3종은 Railway에 직접 입력 필요
4. **자격증 검수 결과의 앱 반영 여부 기획 결정** — 지금은 승인해도 명인 프로필 인증 표시가 바뀌지 않고, 명인은 반려 사실·사유를 알 수 없음
5. **`feat/store-review` → main 병합** (web·api)
6. **마켓 출시** — Play: 비판매자 선언(개인 계정), production AAB 빌드·internal 트랙 제출. iOS: App Store 정보 입력·심사 제출
7. **회사 계정 이전 준비** — 대표 서면 합의, D-U-N-S 신청. 수익 기능 출시·퇴사·2027-03 중 가장 빠른 시점 전에 이전
8. **운영 `NODE_ENV=production` 전환** — 전환 시 synchronize 꺼지고 마이그레이션 자동 실행
9. **미구현 모듈** — `chat-rooms`, `schedules`, `ad-campaigns` (기획 확정 후)
10. **docs 리모트 SSH 전환 검토** — HTTPS 푸시 인증 실패

---

## 주요 결정사항 (ADR 외)

| 항목 | 결정 |
|------|------|
| Workflow 위치 | cross-project는 `sports-master/.claude/workflows/`, 전용은 각 프로젝트 `.claude/workflows/` |
| Notion 동기화 | 기본 off, `syncNotion: true` 옵션으로 수동 실행 |
| RN 리스트 렌더링 | `map()` 전면 금지, 무조건 `FlatList`/`FlashList` (`sports-master-web/CLAUDE.md`) |
| 자동 커밋 | 금지 — 명시적 요청 시에만 커밋 |
| Prettier | `arrowParens: "avoid"`, `semi: true`, `printWidth: 120` |
| API baseURL | `EXPO_PUBLIC_API_URL`, 미설정 시 dev fallback (Android는 `10.0.2.2:3000`, iOS는 `localhost:3000`) |
| 구글 클라이언트 ID | iOS는 iOS 유형, Android는 **Web 유형**(네이티브 SDK가 사용). Android 유형 클라이언트는 패키지명+SHA-1 검증 전용으로 콘솔에만 존재 — 삭제 시 `DEVELOPER_ERROR` |
| `session/` git 추적 | 추적함 — docs 레포의 문서이고 세션 간 컨텍스트 복원이 목적 |
| 탈퇴 처리 | hard delete 대신 익명화 (2026-12-04) |
| 스토어 계정 | Google·Apple 개인 계정으로 먼저 출시 → 회사 계정으로 이전. 배포 국가는 대한민국만 (2026-11-29) |

---

## Notion 연동 정보

- 통합 이름: `운동명인 mcp`
- 부모 페이지: `3998ff2f-ac0d-80ea-8f00-eb91bbd37aa0`
- 명인IA data_source ID: `26b8ff2f-ac0d-8362-8ea5-07cdaae25d1e`
- 고객IA data_source ID: `bb48ff2f-ac0d-8253-8756-0789ec060bf4`

---

## 기술 스택

| 영역 | 스택 |
|------|------|
| API | NestJS + TypeORM + PostgreSQL (Railway) |
| 앱 | React Native (Expo 57) + NativeWind + Zustand + TanStack Query + Axios + Zod |
| 소셜 인증 | google-signin (네이티브 SDK) + expo-apple-authentication + expo-web-browser(카카오) |
| 패키지 매니저 | pnpm |
| API 문서 | Swagger (`/swagger`) |
| 파일 저장 | Cloudflare R2 |
| 배포 | Railway (API), EAS Build/Submit (앱) |
| 에러 트래킹 | Sentry |
| 로깅 | Winston + nest-winston |
