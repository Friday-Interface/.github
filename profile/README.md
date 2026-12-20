# Pobbit

**Friday-Interface — 모두의 AI 비서 Pobbit.** 부를 때는 “포빗아”.

휴대폰·웹에서 카드 없이 무료로 쓰고(기간 제한 없음, 처음 30일은 넉넉하게, 그 뒤엔 짧은 대화로 하루 약 15~25번),
더 쓰고 싶으면 구독(월 4,900원)합니다. **Mac 앱은 구독자 전용**입니다.
메일 전송처럼 되돌릴 수 없는 일은 화면에서 원문을 확인하고 승인한 뒤에만 실행합니다.

> 로컬 우선 · 승인 기반 · 모델은 교체 가능한 부품

공개 랜딩 페이지: <https://friday-interface.github.io/>

---

## 이름 규칙

| 어디 | 쓰는 이름 | 예 |
|---|---|---|
| 사용자에게 보이는 글자 (화면·알림·랜딩·약관·스토어) | **Pobbit** — 부르는 말은 “포빗아” | 앱 이름 `Pobbit`, 인사·알림 문구, 호출어 “포빗아”(옛 “프라이데이”도 계속 인식) |
| 내부 id·경로·키·저장소 이름 | **FRIDAY / Dori / `friday-*` 그대로** | 저장소 `friday-*`, 에이전트 ID `FRIDAY`, 환경 변수 `FRIDAY_*`·`DORI_*`, API `/api/dori/*`, 화면 컴포넌트 `Dori.vue`, 라이선스 키 `FRIDAY1-…`, `friday://`, 서버 경로 `/srv/dori`, 번들 ID·`FRIDAY.app` 파일 이름, DB·키체인 이름 |

내부 이름을 바꾸면 발급된 키·저장된 데이터·제자리 업데이트가 끊기므로 바꾸지 않습니다. 새로 쓰는 글자가 사용자에게 보이면 Pobbit, 아니면 기존 내부 이름을 따릅니다.

## 저장소

저장소 7개의 역할 (한 줄씩):

| 저장소 | 역할 | 기술 | 공개 여부 |
|---|---|---|---|
| **friday-core** | 엔진 — 에이전트 런타임(위임·스트리밍), GUARDIAN 승인, 기억, 연동, 스케줄러, 로컬 음성 인식 | Python 3.12 · FastAPI · SQLite | 비공개 |
| **friday-ui** | PC·모바일 공용 화면 코드 — 상태 스토어, API 클라이언트·타입, 페이지, 디자인 토큰, 캐릭터 **포빗** 에셋. `ui:sync`로 두 화면 저장소에 넣고 `ui:check`(해시)로 직접 수정을 막음 | Vue 3 · TypeScript | 비공개 |
| **friday-web** | PC 화면 — 시작 화면 · 로그인 · 웹 OS(바탕화면·창·작업표시줄) | Vue 3 · Pinia · Vite · TypeScript | 비공개 |
| **friday-mobile** | 휴대폰 화면 — 홈 화면 앱(PWA), `friday-core`가 `/m/`에서 서비스. 같은 화면을 Capacitor로 감싼 Android 앱 포함 | Vue 3 · Pinia · Vite | 비공개 |
| **friday-mac** | Mac 메뉴 막대 앱(구독자 전용) — 로그인 시 자동 실행, 서버 관리, ⌥Space로 창 열기, macOS 알림 | Swift · AppKit | 비공개 |
| **friday-browser** | 포빗 브라우저 — 비서에게 안전하게 맡기는 Chromium 제어(무포트 `--remote-debugging-pipe`, 심부름 모드, 민감 입력 차단·사람 넘기기) | Electron · Chromium · Python | 비공개 |
| **friday-cloud** | 판매 사이트·계정·결제·베타 서버 — 가입·구독(Paddle · Google Play), Ed25519 라이선스, 서버 포빗(`/api/dori/*`), 친구 비서 암호화 우편함(`/friends/*`) | Python | 비공개 |
| **Friday-Interface.github.io** | 공개 랜딩 페이지 — `friday-cloud`에서 자동 배포 | HTML | 공개 |

화면 저장소(`friday-web` · `friday-mobile`)는 `friday-core`의 `openapi.json` 계약 하나로 엔진과 연결됩니다.
이 `.github` 저장소는 조직 페이지에 표시되는 이 프로필만 담은 공개 저장소입니다.

## 구조

```
friday-ui (공용 화면 코드 · 캐릭터 포빗) ── ui:sync ──▶ friday-web · friday-mobile

friday-mac ─────┐  Mac 메뉴 막대 앱 · 로그인 시 자동 실행 · ⌥Space
friday-web ─────┤  PC 웹 OS
friday-mobile ──┤  휴대폰 홈 화면 앱 PWA · /m/ · Tailscale(사설)
friday-browser ─┘  포빗 브라우저 · 유닉스 소켓 제어 · 심부름 · 사람 넘기기
        │
        │  HTTP / SSE · openapi.json
        ▼
  friday-core (Python 3.12 · FastAPI · SQLite)
        ├─ 에이전트 런타임: FRIDAY → OPS · CODE · RESEARCH · SHELL · SENSE · BROWSER
        ├─ GUARDIAN ── 모든 도구 호출의 승인 관문 (R0 ~ R3)
        ├─ 기억 · 연동 · 스케줄러 · 로컬 음성 인식
        └─▶ 모델 (Claude · 로컬 Ollama)   연동 (Google · GitHub · 웹 · MCP)

friday-cloud (판매·계정 서버)
  ├─ 계정 · 구독 결제(Paddle · Google Play) · Ed25519 라이선스 ──▶ Mac 앱이 오프라인 확인
  ├─ /api/dori/*  서버 포빗 (휴대폰 중심)
  ├─ /friends/*   친구 비서 암호화 우편함
  └─ 랜딩 정적 빌드 ──▶ Friday-Interface.github.io
```

## 비서

| 비서 | 맡는 일 |
|---|---|
| **FRIDAY** | 총괄 — 요청을 나누고 결과를 정리 (오케스트레이터) |
| **OPS** | 일정 · 메일 · 리마인더 |
| **CODE** | PR 리뷰 · 코드 위험 분석 |
| **RESEARCH** | 웹 검색 · 웹 페이지 · PDF·로컬 문서 요약 |
| **SHELL** | 터미널 명령 · 파일 정리 · 맥 제어 |
| **SENSE** | 지금 화면 · 클립보드 · 컴퓨터 상태 |
| **BROWSER** | 포빗 브라우저에서 웹사이트 열기 · 읽기 · 클릭 · 입력 · 심부름 |

GUARDIAN은 비서가 아니라 모든 비서의 도구 호출이 지나는 정책 관문입니다.

## 원칙

- **승인 기반 (R0 ~ R3)** — GUARDIAN은 결정론적 규칙 엔진입니다. 작업마다 위험 등급(R0 읽기 / R1 가역 쓰기 / R2 외부·비가역 / R3 거부)을 판정하며 LLM을 쓰지 않습니다. 외부로 나가거나 되돌릴 수 없는 일은 화면 승인 후에만 실행하고, 메일·웹 페이지 같은 외부 텍스트를 읽은 뒤의 쓰기는 한 단계 더 엄격하게 다룹니다.
- **로컬 우선** — 음성 인식 · 화면 글자 읽기 · 기억 검색은 이 컴퓨터 안에서 처리합니다. 민감한 기억은 클라우드 모델로 보내지 않고, 민감한 일은 로컬 모델로만 돌릴 수 있습니다.
- **교체 가능한 엔진** — 비서 = 모델 + 성격 + 권한 + 기억 + 도구. 모델을 바꿔도 나머지는 그대로입니다.
- **사람이 확인한 기억만** — 비서는 기억 후보만 올리고, 사용자가 확인해야 저장됩니다. 비서 프로필 화면에서 보고 고치고 지웁니다.
- **내 기기끼리만 (Tailscale)** — 원격 접속은 Tailscale 사설 네트워크로만 합니다. 인터넷 전체에 공개하지 않으며, 원격 세션은 짧게 만료되고 원격 승인은 비밀번호를 다시 확인합니다.
- **브라우저 안전 제어** — 포빗 브라우저는 디버깅 포트 없이 `--remote-debugging-pipe`로만 제어합니다. 비서는 열기 · 스냅샷 · 읽기 · 클릭 · 입력 · 키 · 스크롤 · 뒤로만 할 수 있고, 비밀번호·카드번호·인증번호 칸에는 입력하지 않으며, 로그인·보안문자·인증번호 화면은 사람에게 넘깁니다. 전용 프로필을 쓰고 http·https만 엽니다.

## 포빗 브라우저

비서가 조작하는 Chromium 제어 서비스(`friday-browser`)와, Electron으로 만든 **포빗 브라우저** 앱이 있습니다.
사이드바의 **심부름** 모드에 “다음 주 금요일 서울→부산 KTX 오후 표 찾아줘”처럼 적으면 계획 카드를 보여 주고, 비서가 사이트를 찾고 입력합니다.
결제 · 예매 확정 · 신청 제출 앞에서는 금액을 보여 주고 승인을 받고, 로그인 · 보안문자 · 카드 입력은 늘 사람에게 넘깁니다.

## 휴대폰

아이폰에서는 앱스토어 앱이 아니라 **홈 화면 앱(PWA)** 입니다. 휴대폰 Safari에서 `/m/`을 열고 **공유 → 홈 화면에 추가** 하면 전체 화면 앱처럼 열리고, 푸시 알림과 Face ID 로그인이 됩니다.
Mac과 같은 Tailscale 계정으로 연결하며, 앱이 화면에 떠 있을 때만 호출어 “포빗아”(옛 “프라이데이”도 인식)와 음성을 듣습니다. 알림에는 내용 없이 종류만 표시합니다.

## 기여 규칙

- 커밋: `TYPE : 명사형 요약` — `FEAT` · `FIX` · `REFACTOR` · `TEST` · `DOCS` · `STYLE` · `CHORE` · `BUILD`
- 흐름: 이슈 `[TYPE] 제목` → 작업 브랜치 → PR `TYPE : 제목` (`Closes #n`) **base는 `develop`** → 로컬 테스트·빌드 확인 후 병합
- `develop` → `main` 올림은 오너 허락을 받은 뒤에만. `main`은 자체 러너 CI를 거치고, `friday-cloud`는 CI가 초록이면 베타 서버에 자동 배포됩니다. `develop`에서는 CI가 돌지 않으니 PR 전에 로컬에서 시험합니다.
- 라벨은 종류 + `영역: …`, 일정은 마일스톤으로 관리합니다.
