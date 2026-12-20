# 포빗(Pobbit) 출시 준비 현황 — 2026-12-20

밤사이 진행한 상용화 마무리 스프린트의 결과와, 실제 출시 전에 **사람이 직접 해야 할 항목**을 정리합니다.
이 문서는 공개 저장소에 올라가므로 비밀 값·계정 정보·개인 경로는 담지 않습니다.

---

## 1. 한눈에 보기

- 상용화 준비도를 한 화면에서 확인하는 **시작 점검**을 엔진(`friday-core`)과 PC·휴대폰 화면(`friday-web` · `friday-mobile`, 공용 코드 `friday-ui`)에 추가했습니다.
- `friday-core`의 `GET /api/readiness`는 DB · 모델 엔진 · 요청 대기열 · 결과물 내보내기 · 스케줄러 · 승인 정책(GUARDIAN) · 외부 연동 7개 항목을 **실제 런타임 상태**로 점검해 `ok` / `warn` / `missing` 과 짧은 조치 안내를 돌려줍니다. 비밀 값·계정 주소·개인 경로·예외 원문은 담지 않습니다.
- `friday-web` README의 구 명칭(`FRIDAY`)을 **포빗(Pobbit)** 기준으로 정리했습니다.
- 운영 안정성(대기열 · 내보내기 · API · 테스트) 점검 결과 **추가로 고쳐야 할 확실한 결함은 없었습니다** (아래 5절).
- 로컬 검증(린트 · API 계약 · 테스트 · 공용 코드 SHA-256 · 정적 검사)은 통과했고, **Node.js가 없는 환경이라 화면 빌드·타입 검사·E2E는 실행하지 못했습니다**(아래 4절). GitHub Actions CI도 결제(Billing) 문제로 실행되지 않아, 발표 전에 아래 7절의 첫 항목을 먼저 처리해야 합니다.

---

## 2. 밤사이 병합된 변경

| 저장소 | PR | 브랜치 | 머지 커밋 | 내용 |
|---|---|---|---|---|
| `friday-core` | [#115](https://github.com/Friday-Interface/friday-core/pull/115) | `feat/readiness-api` | `31c4ae0` | `GET /api/readiness` · `readiness.py` · `Scheduler.active` · 테스트 15개 · `openapi.json` · README API 요약 |
| `friday-ui` | [#52](https://github.com/Friday-Interface/friday-ui/pull/52) | `feat/readiness-app` | `a902b82` | `ReadinessApp.vue` · `ReadinessStatus`/`ReadinessItem`/`ReadinessReport` 타입 · 타입 검사 대역 `platform/stores/windows.ts` |
| `friday-web` | [#76](https://github.com/Friday-Interface/friday-web/pull/76) | `feat/readiness-app` | `e4bfe8b` | `ui:sync`(144개 파일) · 창/아이콘/전체 앱 "도구" 등록 · `README.md` 제품 명칭 정리 |
| `friday-mobile` | [#56](https://github.com/Friday-Interface/friday-mobile/pull/56) | `feat/readiness-app` | `bfbd95b` | `ui:sync`(144개 파일) · 페이지/아이콘/전체 앱 "도구" 등록 |
| `.github` | 이 문서의 PR | `docs/release-readiness-report` | 이 PR 머지 커밋 | 출시 준비 현황과 남은 사람 작업 체크리스트 |

머지 후 `origin/main` 최신 HEAD:

| 저장소 | HEAD |
|---|---|
| `friday-core` | `31c4ae0` |
| `friday-ui` | `a902b82` |
| `friday-web` | `e4bfe8b` |
| `friday-mobile` | `bfbd95b` |
| `friday-cloud` | `5ee46df` (이번 작업에서 수정하지 않음) |
| `.github` | 이 PR 머지 커밋 |

---

## 3. 시작 점검 사용법

- **화면**: PC는 `전체 앱 → 도구 → 시작 점검`(또는 ⌘K에서 "시작 점검 열기"), 휴대폰은 `전체 → 도구 → 시작 점검`.
- **요약**: 상단 배너에 `N / M 준비 완료`와 `확인 필요`·`미설정` 개수. 항목별 배지(`정상` / `확인 필요` / `미설정`), 상세 설명, 조치 안내.
- **바로가기**: 정상이 아닌 항목에 따라 `엔진 설정` · `연동 설정` · `요청 대기열 확인` · `결과물 보관함` 버튼이 나타납니다.
- **API**: `GET /api/readiness` (로그인 필요, `GET /api/health`처럼 공개하지 않음)

응답 구조(요약):

```json
{
  "ready": false,
  "ok_count": 4,
  "warn_count": 2,
  "missing_count": 1,
  "total_count": 7,
  "checked_at": "2026-12-20T03:00:00+00:00",
  "items": [
    { "id": "db", "label": "데이터베이스", "status": "ok", "detail": "SQLite 정상 · 테이블 N개", "hint": "" }
  ]
}
```

| 항목 `id` | 점검 내용 | `ok`가 아닐 때 |
|---|---|---|
| `db` | SQLite 응답과 테이블 수 | `missing` — 디스크·권한 확인 후 엔진 재시작 |
| `model` | 엔진 모드(live/mock) · 사용량 출처(내 API 키/포빗 계정/없음) · 준비 여부 | `warn` mock 모드 / `missing` live인데 자격 없음 |
| `queue` | 상태별 카운트(pending·processing·completed·failed) | `warn` 실패 격리 1건 이상 — 요청 대기열에서 재시도·삭제 |
| `exports` | 내보내기 폴더 쓰기 가능 여부 · 보관 건수/한도 | `missing` 쓰기 불가 / `warn` 한도 도달 |
| `scheduler` | 점검 루프 활성 여부 · 등록 일정 수 | `warn` 비활성 — 엔진 실행 여부 확인 |
| `guardian` | `config/policies/tools.yaml` 존재 · 도구에 정책 적용 여부 | `missing` 정책 파일·적용 확인 |
| `integrations` | Google · GitHub 연결 여부 · MCP 실행 수(이름·오류 원문 없음) | `warn` 연동 없음·MCP 오류 |

---

## 4. 역할별 게이트와 검증 결과

각 PR 본문에 기획(PM) · 개발(DEV) · 검수(REVIEW) · QA 결과를 기록했습니다. 요약:

| 단계 | 점검 내용 | 결과 |
|---|---|---|
| **기획(PM)** | 항목별 가치·수용 기준·예외 케이스 정의, 범위 밖 기능(자동 수정·이력·알림) 명시 | 4개 PR + 이 문서에 반영 |
| **개발(DEV)** | 최소 구현, `openapi.json` 재생성, `ui:sync` SHA-256 동기화 | 완료 |
| **검수(REVIEW)** | diff 재검토 — 비밀 값·토큰·계정 주소·개인 경로·예외 원문 비노출, 인증 미들웨어(401) 확인, 명칭 일관성(포빗 vs 내부 식별자) 확인, 공개 저장소 민감 정보 없음 | 결함 1건(`try/except: pass` 린트) 수정 후 머지 |
| **QA** | 아래 수치 | 통과(항목별 미실행은 환경 제한으로 명시) |

실행한 검증과 수치:

| 저장소 | 검증 | 결과 |
|---|---|---|
| `friday-core` | `uv run ruff check src tests scripts` | 통과 (All checks passed) |
| `friday-core` | `uv run python scripts/export_openapi.py --check` | 통과 (`openapi.json` 최신) |
| `friday-core` | `uv run pytest -q tests/test_readiness.py` | **15 passed** (정상/경고/누락, 비밀·경로·원문 비노출, 인증 401, lifespan 스케줄러 활성, 요약 경계값, `checked_at` UTC 변환) |
| `friday-core` | `uv run pytest -q` | **385 passed, 2 failed, 1 skipped** — 실패 2건은 이전부터 있던 `tests/test_sense.py`(Linux 환경 `/sys/class/power_supply` 부재)로 **신규 실패 0건** |
| `friday-web` | SHA-256 `ui:check`(Python 동일 로직) | 공용 파일 **144개 = friday-ui `d1e4164` (0 mismatch)** |
| `friday-web` | 정적 UI 검사(Python) | Vue 49개 블록 균형·TS 20개·import 342개 해석 이상 없음, `AppId↔APP_META↔AppIcon↔VIEWS` 27=27=27=27, LauncherApp 26개 id 정상, 사용 API `/api/readiness`가 `openapi.json`에 존재 |
| `friday-mobile` | SHA-256 `ui:check`(Python 동일 로직) | 공용 파일 **144개 = friday-ui `d1e4164` (0 mismatch)** |
| `friday-mobile` | 정적 UI 검사(Python) | Vue 62개·TS 32개·import 469개 해석 이상 없음, `AppId↔APP_META↔AppIcon↔VIEWS` 26=26=26=26, LauncherApp 25개 id 정상, `/api/readiness` 존재 |
| `friday-ui` | 정적 UI 검사(Python) | Vue 38개·TS 15개·import 246개 해석 이상 없음 |

**미실행(환경 제한 — Node.js 없음)**: `friday-ui`의 `npm run check`(vue-tsc) · `node --test tests/*.test.mjs`, `friday-web`의 `npm run api:check` · `npm run ui:check`(JS) · `npm run build` · `npm run e2e`, `friday-mobile`의 `npm test`(vitest) · `npm run api:check` · `npm run ui:check`(JS) · `npm run build` · `npx vite build --mode app` · `npm run e2e`.

---

## 5. 운영 안정성 점검 (3단계)

`friday-core`의 `tests/`, `src/friday/queue/`, `src/friday/exports/`, `src/friday/api/`를 훑었습니다.

- 대기열: 상태 전이·원자적 점유·백오프·만료·격리·수동 재시도·감사 로그 비식별 확인.
- 내보내기: 경로 순회 차단·HTML escape·CSP·파일명 안전화·보관 한도·다운로드 헤더 확인.
- API: 인증 미들웨어(401)·CSRF(상태 변경 요청 Origin 검사)·경계값(길이·형식) 테스트 확인.

**추가 결함 없음** — 이번 스프린트에서 억지 수정은 하지 않았습니다.

---

## 6. 공개 저장소 점검

이 저장소(`.github`)는 공개이므로 이 문서에 다음이 없는지 확인했습니다.

- API 키·토큰·비밀번호·환경 변수 **값** 없음 (변수 **이름**만 안내)
- 개인 이메일 주소·개인 홈 경로·서버 IP 없음
- 다른 제품·다른 AI 비서 언급 없음

---

## 7. 출시 전 — 사람이 직접 해야 할 일 (우선순위)

### P0 — 출시를 막는 항목

- [ ] **GitHub Actions Billing 해결**
  - 현재 모든 저장소의 push·PR CI가 실행되지 않고 7초 만에 실패합니다: `The job was not started because recent account payments have failed or your spending limit needs to be increased. Please check the 'Billing & plans' section in your settings`.
  - GitHub → Settings → **Billing & plans**에서 결제 수단·spending limit을 확인한 뒤, 최소 한 번 CI를 수동 재실행(`gh run rerun` 또는 Actions 화면)해 아래가 실제로 통과하는지 확인하세요.
  - CI가 돌기 시작하면 `friday-web`·`friday-mobile`의 `npm run api:check`가 `api/openapi.json`(120개 경로)이 `friday-core` 계약(127개 경로, `/api/queue`·`/api/exports`·`/api/readiness` 포함)보다 오래됐다고 알려 줄 수 있습니다. 그때 Node가 있는 환경에서 `npm run api:sync`로 `api/openapi.json`과 `src/api/schema.d.ts`를 함께 커밋하세요(이번 작업에서는 Node 부재로 재생성하지 않음).
- [ ] **로컬 화면 빌드·E2E 스모크 테스트** (Node.js 22+ / 모바일은 24+)
  - `friday-ui`: `npm install && npm run check && node --test tests/*.test.mjs`
  - `friday-web`: `npm run build` → `npm run e2e` (시작 점검 창이 열리고 `/api/readiness` 응답으로 요약 배너·항목 배지·바로가기가 보이는지 눈으로 확인)
  - `friday-mobile`: `npm test` → `npm run build` → `npx vite build --mode app` → `npm run e2e`
- [ ] **법률 약관·개인정보 처리방침 최종 검토 + `LEGAL_VERSION`**
  - `friday-cloud` `site/src/legal/terms.md` · `privacy.md`, `friday-core` `legal/` 초안의 `[대괄호]` 자리(판매자·연락처·보관 기간 등)를 채우고 **법률 검토**를 마칩니다.
  - 문서를 고치면 `friday-cloud` `src/cloud/app.py`의 `LEGAL_VERSION`(현재 `2026-12-06`)을 올립니다 — 가입 때 동의한 판으로 기록됩니다.
  - `.env`(또는 배포 환경)의 `DORI_TERMS_URL` · `DORI_PRIVACY_URL`을 채웁니다.
- [ ] **메일 — 가입 인증 여부 결정과 비밀번호 재설정 SMTP**
  - `friday-cloud`의 `src/cloud/mailer.py`는 `Mailer` 인터페이스만 있고 실제 구현이 없습니다. `create_app(mailer=…)`에 넘기지 않으면 `/api/password/forgot`은 503 "준비 중"으로 막힙니다.
  - 사용할 메일 서비스(SMTP 등)를 골라 `Mailer` 구현을 넣고, 가입 이메일 인증을 할지 지금처럼 가입 즉시 사용할지 결정해 문서에 반영하세요. 재설정 링크(토큰 원문)는 로그에 남기지 않습니다.
- [ ] **Paddle 실계정·가격 (먼저 sandbox)**
  - `friday-cloud` `.env` 계열 설정: `PADDLE_ENV=sandbox` → `PADDLE_CLIENT_TOKEN` · `PADDLE_API_KEY` · `PADDLE_WEBHOOK_SECRET` · `PADDLE_PRICE_MONTHLY` · `PADDLE_PRICE_YEARLY` · `PADDLE_PRICE_TOPUP`(가격 라벨 포함).
  - 웹훅 대상 URL `https://<도메인>/api/paddle/webhook`(구독·거래 이벤트), 승인 도메인, 도메인·HTTPS(`DORI_DOMAIN`)를 함께 확인하세요. 결제 반영은 서명이 확인된 웹훅으로만 이뤄집니다.

### P1 — 출시 직전에 마무리할 항목

- [ ] **Google Play 서비스 계정·`google-services.json`**
  - Play Console에서 서비스 계정을 연결하고, `google-services.json`으로 Android 앱을 빌드(`VITE_PUSH=1`)한 뒤 `/api/play/verify` · `/api/play/rtdn`을 확인합니다.
  - 앱 ID는 `com.dori.app`(Play 업로드 후 변경 불가). Android 구독 화면은 아직 자리만 있고 Play 결제 연결은 다음 단계입니다.
- [ ] **Mac 앱 Developer ID 서명 + 공증**
  - Apple Developer Program 가입 후 `xcrun notarytool store-credentials`로 프로필을 만들고 `friday-mac`에서 `SIGN_IDENTITY="Developer ID Application: … (TEAMID)" NOTARY_PROFILE=<프로필> scripts/release.sh`를 실행합니다.
  - 서명 ID가 없으면 ad-hoc, 공증 프로필이 없으면 공증을 건너뛰고 경고만 남습니다(Gatekeeper 경고 발생).
  - `FRIDAY_LICENSE_PUBKEY` · `UPDATE_SIGNING_KEY` · `FRIDAY_UPDATE_URL` 값을 저장소 밖 비밀 관리에 두고 설정합니다.
- [ ] **`friday-cloud` 열린 PR 두 건 검토** (이번 작업에서는 건드리지 않음)
  - [#26](https://github.com/Friday-Interface/friday-cloud/pull/26): 랜딩 제품 이름 변경 PR(구 브랜드명 기준으로 작성됨 — **포빗(Pobbit)** 반영은 후속 작업) — `main` 대상. `mergeable` 상태 미확인(UNKNOWN)이라 리베이스·충돌 확인 후 검토.
  - [#29](https://github.com/Friday-Interface/friday-cloud/pull/29): 친구 초대 안내 페이지·처리방침 친구 비서 항목 — **대상 브랜치가 `main`이 아닌 다른 기능 브랜치**입니다. 제목대로 **상표 확인 전 병합 금지**이며, 먼저 기반 브랜치를 `main`에 정리할지 결정해야 합니다.
- [ ] **시작 점검 화면 실제 확인**
  - Mac에서 `friday-core` 실행(`make dev` 등) → PC 화면 `전체 앱 → 도구 → 시작 점검`에서 7개 항목이 실제 상태와 맞는지, 정상이 아닌 항목의 바로가기가 해당 화면으로 이동하는지 확인합니다.
  - `GET /api/readiness`는 로그인 없이 401인지, 응답에 키·경로·이메일이 없는지 한 번 더 눈으로 확인하세요.

### P2 — 여유가 있을 때

- [ ] `docs/beta-onboarding.md`의 베타 테스터 안내와 알려진 제한(현재 상태 그대로)을 최신화하고, 테스터에게 배포 전에 공유.
- [ ] 내려받기(dmg)와 `update.json`을 오브젝트 스토리지·`UPDATE_MANIFEST`에 올리고 실제 내려받기→업데이트 경로 확인.
- [ ] 베타 서버 배포·백업 복원 리허설: `friday-cloud` `docs/배포.md`.
- [ ] 진단 정보 zip(`GET /api/admin/diagnostics`)에 개인 내용·키가 없는지 실제 데이터로 확인.
- [ ] 여러 서버로 늘릴 계획이면 요청 제한(프로세스 메모리 → Redis 등)과 SQLite → Postgres 전환 시점 결정.
