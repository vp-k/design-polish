# Changelog

design-polish의 릴리스 기록이다. 최신 버전이 위에 온다.
새 릴리스는 이 파일 맨 위에 절을 하나 추가한다.

2026-11-29까지의 기록은 devncat 루트 CLAUDE.md의 플러그인 설명에서 문장 그대로 옮겼다.
날짜는 plugin.json에 그 버전이 처음 적힌 커밋의 날짜다.
날짜가 없는 버전은 다음 버전과 한 커밋에 묶여 plugin.json에 따로 적힌 적이 없다.

## 2.8.4 — 2026-11-29

plugin.json 설명을 하는 일만 남긴 요약으로 줄였다.
설명에 버전별 요약이 쌓여 1,495자까지 늘어 있었다.
각 버전의 자세한 기록은 이 파일의 해당 절에 있다.
동작은 바뀌지 않았다.

줄이기 전 설명은 아래에 그대로 남긴다.

> Design reference-based polishing with WCAG accessibility checks. Measurement engine (real styleFit/performance), mobile a11y + touch targets, close-the-loop verification (renewal auto-captures pre-apply baseline), route auto-discovery. v2.5.0: design contract (DESIGN.md + design-decisions.json) with ratcheted token-drift lint, Korean typography rules, component state contract, numbered rule IDs. v2.6.0: keyboard-measured focus audit, contract-hashed token baseline, split penalty caps, 4-level severity, script-computed stagnation/severity rollup, shared fail-closed backup procedure, Unicode-aware BM25 search. v2.7.0: Pivot keys off blockingNewViolations (baseline-frozen debt no longer forces a renewal), per-element :focus-visible matching with unreadable-stylesheet honesty, all-timeout probes are not SERVER_DOWN, TIMEOUT-derived probe timeout, probe-skipped routes no longer fail the run (documented exit codes), stagnation.runs/window disambiguated, exported pure decision functions with 150 unit tests. v2.8.0: readability lint (DP-R001..008) and slop-pattern lint (DP-P001..004), report-only so Health Score and Pivot are unchanged; contract ruleWaivers with declared decision + reason; model-judged craft floor (DP-F: render checks, refuse list, cognitive load, surface modes) with fixed default severities. v2.8.2: craft floor rewritten in the project's own words, so the whole plugin is MIT; THIRD_PARTY_NOTICES.md carries the ui-ux-pro-max-skill MIT notice for the design data.

## 2.8.3 — 2026-11-29

릴리스 기록을 이 파일로 옮겼다.
전에는 devncat 루트 CLAUDE.md의 플러그인 설명에 쌓여 있었다.
설치본에도 이 파일이 들어가도록 버전을 올렸다.
동작은 바뀌지 않았다.

## 2.8.2 — 2026-11-27

v2.8.2에서 `knowledge/craft-floor.md`를 자체 문장으로 새로 써 플러그인 전체를 MIT로 맞췄다 — 규칙 ID·기본 심각도·절 번호·모드 이름·드리프트 분류 이름은 스킬이 인용하므로 유지하고, 각 행을 렌더에서 확인할 실패 조건으로 다시 썼다. `THIRD_PARTY_NOTICES.md`는 Apache 절을 지우고 `data/` 4개 파일의 출처인 ui-ux-pro-max-skill의 MIT 전문과, 아이디어·임계값 참고 및 v2.8.0 번역본에서 다시 썼다는 감사 문장만 둔다. README·failure-rules·craft-lint 주석·SKILL.md의 원문 출처 문장을 정리하고 plugin.json author를 vp-k로 맞췄다. 동작 무변경, 단위테스트 223/223(60+72+73+18, Idle·1코어).

## 2.8.1 — 2026-11-27

v2.8.1에서 MIT `LICENSE` 파일을 추가했다 — 이전에는 plugin.json·package.json·README가 MIT라고 적기만 하고 라이선스 전문이 없었다. plugin.json에 `license` 키 추가, 동작 무변경.

## 2.8.0 — 2026-11-26

v2.8.0에서 **가독성·상투 패턴 린트와 장인 기준선** — pbakaus/impeccable의 아이디어와 임계값을 참고했고 린트 코드는 새로 썼다. 이 버전의 craft-floor.md는 원본 문서의 번역이라 Apache-2.0이었으나 v2.8.2에서 새로 써 MIT로 바뀌었다. **가독성 린트 DP-R001~R008**(줄 길이 85자 초과·좁은 행간·좁은 단 양쪽 정렬·긴 대문자·넓은 자간·12px 미만 본문·제목 단계 건너뜀·평탄한 타입 스케일 1.25배 미만)과 **상투 패턴 린트 DP-P001~P004**(그라디언트 텍스트·둥근 박스 한쪽 줄무늬·카드 속 카드·바운스 이징)를 추가 — 계측은 capture.cjs `collectCraftMetrics`(요소 상한 `CRAFT_CAPS`, 도달 시 `measurement: incomplete`), 판정은 순수 함수 `scripts/craft-lint.cjs`. 전부 MEDIUM/LOW **보고 전용**이라 Health Score·Pivot(`blockingNewViolations`)에 들어가지 않는다. **규칙 면제** `ruleWaivers: [{rule, decision, reason}]`를 design-decisions.json 최상위(tokens 밖 → 계약 해시 불변, baseline 재동결 없음)에 신설 — DP-R/P만 면제 가능, 선언된 `DD-NNN`·이유 10자 이상 필수, 무효 항목은 조용히 버리지 않고 `ruleWaivers.invalid`로 보고. `knowledge/craft-floor.md`(모델 판단 `DP-F###`, 행마다 기본 심각도 고정 — 거부 목록은 계측 형제 DP-P와 같은 LOW): 표면 모드(Operate/Persuade/Experience) 판정, 렌더 점검 DP-F101~109(브라우저 기본 표면 `::selection`·`caret-color` 등 포함), 거부 목록 DP-F201~215(금지가 아닌 기본값 — 계약이 고르면 허용), 폴리시=다듬기(숨은 재설계 금지 → Pivot 권고), 고치기 전 드리프트 원인 4분류, 수정 순서, 인지 부하 체크 DP-F301~308, 리포트에 "반복 패턴"·"잘 되고 있는 것" 절 추가. 휴리스틱별 0–4 점수는 **채택하지 않음**(Health Score와 이중 점수가 되고 모델 주관 점수가 회차마다 흔들려 회귀 이력을 오염) — Nielsen 10은 렌즈로만. health-score.json에 `readability`·`slopPatterns`·`ruleWaivers` 필드 **추가만**(auto-complete-loop `design.sh`가 읽는 필드 무변경). 업그레이드 시 기존 문제가 새 MEDIUM/LOW로 드러날 수 있음(점수는 불변). 단위테스트 223종(60+72+73+18).

## 2.7.0 — 2026-09-07

v2.7.0에서 fresh-context 전수 감사 14건 반영 — **정직한 실패 신호**: 서버 프로브를 순수 함수 `classifyProbes`로 분리해 전부 TIMEOUT인 느린 서버를 `down`으로 단정하지 않고 캡처를 시도(`attempt[]`, 상태 `reachable|down|unreachable(timeout)|unreachable|unknown`), 4xx/5xx·ECONNREFUSED만 `skipped`, 프로브 타임아웃은 `TIMEOUT` 설정에서 파생(상한 15s); `summarizeCaptureResults`가 skipped 라우트를 실패로 세지 않아 404 하나가 정상 캡처 실행을 exit 1로 만들던 버그 수정(시도 0건은 실패), JSON 결과에 `resultSummary`, 종료 코드 계약 0/1/2(README "Exit codes"). **포커스 요소별 계측**: 페이지 전역 `:focus-visible` 규칙 하나로 전 요소를 INFO 강등하던 fail-open을 요소별 매칭(`focusRuleMeasured`·`focusVisibleSelectorCount`·교차 출처 스타일시트 unreadable 계수)으로 교체, 강등 순서 = 키보드 계측 실패 → 스타일시트 unreadable → 해당 요소 매칭 규칙 → (구 계측에 한해) 전역 규칙 하위호환. **래칫 정합 Pivot**: `summarizeSeverity`에 `actionable`/`blockingNewViolations` 신설(래칫 규칙 DP-T*는 `newCount`만 조치 대상) — Pivot 임계는 `blockingNewViolations >= 5`로 바꿔 baseline 동결 부채만으로 Pivot을 권고하던 브라운필드 오판 차단(`blockingViolations`는 총량 보고용 유지). `classifyStagnation`이 `runs`(실제 회차)·`window`·`required`·`tolerance` 반환, backup-procedure 백업 브랜치 판정을 `git for-each-ref` 출력 유무로, SKILL/커맨드/README의 데이터 건수·임계 하드코딩을 `search.cjs --help` 단일 출처로 정리, Pre-delivery 체크리스트 heuristic/contract 분리. `health-score.json` 계약 무변경. 단위테스트 150종(60+72+18).

## 2.6.0 — 2026-09-07

v2.6.0에서 전수 감사 20건 반영 — **계약 해시 baseline 결속**(`token-baseline.json`에 `contractHash`·`routes` 기록, 허용 토큰이 바뀌면 옛 동결을 자동 무효화·재동결: `baseline.status` fresh/reused/refrozen; v2.5 무해시 파일은 재동결이 아니라 **채택**해 동결값을 보존한 채 해시만 기록 — 업그레이드 시점의 신규 부채가 baseline에 흡수되는 구멍 차단), **감점 분리 상한**(신규 위반 -12 / baseline 잔여 -3, `scoreTokenDriftPenalty` 순수 함수 — 기존 부채만으로 styleFit이 0이 되어 래칫이 무의미해지던 문제 해소), **키보드 Tab 순회 포커스 계측**(`collectFocusVisibility` 30개/5000ms, 프로그램 focus()가 아닌 실제 키보드 이동 — `:focus-visible` 규칙이 있거나 계측 불가면 DP-S002를 INFO로 강등해 거짓 CRITICAL 차단), 모델이 손으로 하던 산술을 스크립트로 이관(`stagnation` = `classifyStagnation` 최근 3회·폭 3 → `insufficient|stagnant|none`, `ruleFailureSummary.blockingViolations`; SKILL 1.9 Pivot 규칙은 `stagnant AND score < 80` — 고득점 정체는 수렴), 라우트별 서버 프로브(전부 ECONNREFUSED일 때만 `down`, 첫 거부 시 즉시 단락, 404는 `skipped`), health-history `viewports` 태그(뷰포트 세트 교차 비교 차단), severity 4단계(CRITICAL/HIGH/MEDIUM/LOW), `tokenDrift.measurement complete|incomplete`(샘플 상한 도달 시 정직 표기), 공용 `knowledge/backup-procedure.md`(stash create+store·백업 브랜치·untracked 파일 복사·**fail-closed**)를 renewal·polish·screenshot 3스킬이 공유, design-from-screenshot 계약 편입, `search.cjs` 유니코드 토크나이저(한글 질의 0건 버그 수정). auto-complete-loop `design.sh`가 읽는 `health-score.json` 필드(score/styleMode/regression/tokenDrift)는 이름·의미 유지. 직접 리뷰 3건(프로브 단락·구 baseline 채택·Pivot 가드) 반영. 단위테스트 120종(42+60+18).

## 2.5.0 — 2026-08-24

v2.5.0에서 **디자인 계약(design contract) 도입** — 매 실행마다 디자인 시스템을 새로 유도하고 버리던 구조를 끊고 `.design-polish/DESIGN.md`(왜) + `design-decisions.json`(기계 검사 가능한 허용 토큰 집합)로 **영속화**, design-renewal이 계약 저장을 필수 절차(5-7단계)로 수행. 렌더 DOM에서 계약 위반을 계측하는 **토큰 드리프트 린트**(색/간격/모서리/폰트/그림자 — 표기 정규화 후 대조)와 **래칫**(`token-baseline.json`: 첫 실행 시 기존 위반을 동결, 이후 **신규** 위반만 CRITICAL로 승격 → 브라운필드 도입이 교착되지 않음), 히스토리 `styleMode` 태깅(heuristic↔contract 점수 체계 교차 비교로 인한 거짓 회귀 차단), 한국어 타이포(serif fallback·keep-all·자간)와 컴포넌트 상태(disabled·focus·cursor) 자동 감사, 그리고 **번호가 붙은 실패 규칙**(`knowledge/failure-rules.md` — DP-T/K/S/A/U/C 네임스페이스, append-only)로 "서술형 지적" 대신 규칙 ID 인용을 강제. 단위테스트 68종(28+40).

## 2.4.0 — 2026-08-07

v2.4.0에서 v2.2.0 코드 리뷰 반영 — 콘솔 에러가 반응형 다중 뷰포트·모바일 재방문에 걸쳐 **중복 카운트되어 점수를 왜곡하던 버그 수정**(스코어링 직전 신원 기준 dedupe), 회귀 판정에 **dead-band(±3)** 도입(perf 계측 지터로 인한 거짓 regression→불필요 롤백 방지, `classifyRegression` 순수 함수·결정론적), `Number.isFinite` NaN 가드, design-renewal 백업 하드닝(`git stash create`는 untracked 미포함·GC 대상임을 명시→`git stash store` 고정+untracked는 파일 복사 백업 강제, baseline은 동일 cwd 요건 추가). 순수 스코어러 단위테스트 26종.

## 2.3.0 — 2026-08-07

v2.3.0에서 design-renewal이 전면 적용 前에 **동일 플래그 baseline 캡처를 필수 절차로 강제** — close-the-loop가 mode/route 일치 baseline과 before/after를 비교할 수 있게 보장(baseline 누락 시 `regression=null`로 떨어져 회귀 판정 불가였던 공백 차단), baseline 실패 시 백업 기반 수동 롤백으로 명시적 폴백.

## 2.2.0 — 2026-08-07

v2.2.0에서 측정 엔진 확장 — Health Score의 styleFit·performance가 고정 상수에서 **실측값**으로 전환(렌더 DOM 일관성 계측 + navigation/paint/resource timing), 계측(`page.evaluate`)과 순수 스코어러(`scoreConsistency`/`scorePerformance`) 분리로 결정적·단위테스트 가능(`npm test`), 모바일 axe 패스 + 터치 타겟(44px) 자동 감사, `--apply` 후 **close-the-loop 검증**(재캡처→before/after diff→회귀 시 롤백, renewal은 `design-renewal-backup` 브랜치 선생성), append-only `health-history.jsonl`(회귀·정체 감지), 라우트 자동 발견.

## 옮기기 전 설명 첫머리

CLAUDE.md의 같은 줄에서 첫 릴리스 기록 앞에 있던 문장이다.

Design polishing with WCAG accessibility checks. Has a built-in BM25 search engine over design knowledge (66 styles, 96 palettes, 57 typography pairings). Requires `npm install` for puppeteer + axe-core.
