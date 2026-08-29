# Zero Shelter

A local security tool that takes the pile of warnings a dependency scanner
produces and picks out the ones worth fixing now. The same verdict can be handed
to a coding agent through the Agent Hook, so a session starts already knowing it.

> The repository docs are the source of truth for behaviour, commands and
> architecture. This wiki keeps the schedule, the PR flow and the decision record.

| Principle | What it means |
|---|---|
| Local-first | Analysis results are not sent anywhere |
| Deterministic | The same input always produces the same output |
| No LLM at runtime | No LLM is used while the tool runs |
| No network calls of our own | We add no network traffic or telemetry of our own. What the scanner does is a separate matter |
| Noise reduction | A long list of warnings becomes a short ordered one |

## Current state

| Area | State |
|---|---|
| `main` | judge, baseline, lockfile-aware remediation, SARIF, HTML, history, agent hook, Claude Code plugin |
| Input | runs npm/pnpm audit, runs `osv-scanner` optionally, reads npm 6 and pnpm advisories formats. yarn v1 goes through the osv-scanner path |
| Tests | 33 files, 311 tests passing |
| CI | tests on Ubuntu/macOS/Windows, package install QA, agent-surface QA, a run against this repository itself, third-party doc freshness check |
| Current commit | `00256f2` on 2026-08-29 |
| Package | `0.0.7` preview published to npm. Shipped via GitHub Release + OIDC workflow |
| benchmark | 4 external repositories captured, 47–54% less reported. No ground-truth labels yet |

## How the pieces came together

```text
scanner output → normalize → merge vulnerabilities → rank → baseline
    ├→ Text / JSON / SARIF / HTML
    ├→ run history (JSONL)
    └→ Agent Hook context
```

| Stage | PRs | What it added | State |
|---|---|---|---|
| Input | #23 | npm audit output converted to a common Finding | in main |
| Judgment core | #26, #33 | merge, ranking, baseline, judge CLI | in main |
| CI coverage | #28 | SARIF, pnpm input, scan tests | in main |
| Structure docs | #27 | layer and execution sequence documents | in main |
| Validation | #30 | external benchmark and labelling protocol | captures landed, labels pending |
| Agent integration | #31 | `zero-shelter hook` context injection | in main |
| Contribution docs | #24 | CONTRIBUTING, English documentation | in main |
| Packaging | #34 | `bin`, `files`, `prepublishOnly` cleanup | published |
| Korean/English docs | #35 | README.ko, corrections to the claims in README | in main |
| Color control | #65~#66 | explicit `--no-color` for human text under `FORCE_COLOR` | in main |
| CLI and install UX | #42~#44 | version, exit 2 when nothing was scanned, Node 20 notice | in main |
| Agent distribution | #45 | Claude Code plugin and 5 skills | in main |
| Output and remediation | #48~#52, #62~#63, #70 | fix commands, SARIF, HTML, history, glossary | in main |
| scanner and CI hardening | #55~#60 | pnpm audit, better merging, install QA, OIDC publish | in main |
| Agent operations and governance | #67~#75, #38 | skills, AGENTS, accessibility, contribution rules | in main |
| Translation, QA and claims | #76, #78~#83 | docs sync, executable QA, claim checks, translation-ready report, 0.0.6 and Windows coverage | in main |
| Reachable remediation / 0.0.7 | Issue #84 → PR #85 | lockfile/range-aware `clears`, blocker names, and safer `overrides` guidance | in main |
| Post-0.0.7 hardening | #95, #101~#115 | frozen contracts, scanner-aware baseline/history, manager-specific actions and agent prompts, benchmark scoring, and bookkeeping/regression fixes | in main |

## What you can use on main today

| Situation | How |
|---|---|
| Developer who cloned the repository | `npm ci && npm run build && npm run judge` |
| npm package user | `npx zero-shelter judge` or `npm i -D zero-shelter` |
| Checking the installed version | `npx zero-shelter --version` or `npx zero-shelter version` |
| Recording and reading run history | `npx zero-shelter judge --record` → `npx zero-shelter history` |
| A report meant for a human | `npx zero-shelter judge --format html --output report.html` |
| Coding agent hook | `npx zero-shelter hook` |
| Human text without ANSI color | `npx zero-shelter judge --no-color` |
| Checking whether an upgrade reaches every copy | `npx zero-shelter judge --explain` |

> For detailed usage and the exit code contract,
> check the repository docs first.

## Detailed pages

- [[Development‐Flow]] — development schedule and the flow of merged PRs
- [[User‐Journey]] — install, first run, baseline, CI, hook
- [[Architecture]] — layers and execution sequence
- [[Agent-Hook]] — coding agent context integration
- [[Benchmark]] — external repository measurements and labelling
- [[Contributing]] — development environment and review rules
- [[Troubleshooting]] — runtime errors and how to resolve them
- [[Release]] — packaging and release checklist
- [[Quality-Gates]] — public quality bar and the release gates
- [[QA-Cases]] — reusable QA check list
- [[QA-Reports]] — public check summaries by date
- [Repository docs](https://github.com/zero-shelter/zero-shelter/tree/main) — canonical behavior, commands and detailed QA
- [Stability contract](https://github.com/zero-shelter/zero-shelter/blob/main/docs/STABILITY.md) — frozen exit codes and JSON shape

## Current v1 scope

| Included | Later |
|---|---|
| npm audit | SAST |
| osv-scanner | Secret detection |
| pnpm/npm 6 advisories input; yarn.lock through optional osv-scanner | Further scanner layers |
| Dependency deduplication | Prompt intent rules |
| Priority judgment | Dev environment checks |
| baseline ratchet | Label-based accuracy measurement |
| text/JSON/SARIF/HTML output | — |
| baseline ratchet and run history | — |
| lockfile-aware remediation and `overrides` guidance | — |
| Agent Hook context | prompt intent detection, prompt rewriting |

> Not every PR adds a user-facing feature directly. Some of them are internal
> groundwork, docs, tests, benchmarks or packaging.

<details>
<summary>한국어</summary>

# Zero Shelter

의존성 스캐너가 쏟아내는 수많은 보안 경고에서
**지금 고칠 항목만 골라주는 로컬 보안 도구**입니다.
코딩 에이전트가 그 판정을 알고 시작하도록 Agent Hook으로 context에 전달할 수 있습니다.

> 제품의 동작·명령어·아키텍처 정본은 저장소 문서이며, 이 Wiki는 일정·PR 흐름·결정 기록을 중심으로 유지합니다.

| 원칙 | 설명 |
|---|---|
| Local-first | 분석 결과를 외부로 보내지 않음 |
| Deterministic | 같은 입력에는 항상 같은 결과 |
| No LLM at runtime | 실행 중 LLM을 사용하지 않음 |
| No network calls of our own | 도구 자체의 network·telemetry는 추가하지 않음. scanner의 동작은 구분함 |
| Noise reduction | 수많은 경고를 우선순위가 있는 목록으로 축소 |

## 현재 상태

| 영역 | 현재 상태 |
|---|---|
| `main` | judge·baseline·lockfile-aware remediation·SARIF·HTML·history·agent hook·Claude Code plugin 포함 |
| 입력 | npm/pnpm audit 실행, `osv-scanner` 선택 실행, npm 6/pnpm advisories 형식 지원. yarn v1은 osv-scanner 경로 사용 |
| 테스트 | 33개 파일, 311개 테스트 통과 |
| 현재 commit | 2026-08-29 기준 `00256f2` |
| CI | Ubuntu·macOS·Windows 테스트, 패키지 설치 QA, agent-surface QA, 저장소 자체 실행, 서드파티 문서 freshness 검사 |
| 패키지 | `0.0.7` preview가 npm에 publish됨. GitHub Release + OIDC workflow로 배포 |
| benchmark | 외부 저장소 4개 캡처, 47~54% 보고량 감소. 정답 라벨은 아직 없음 |

## 기능이 완성되는 과정

```text
스캐너 결과 → 정규화 → 취약점 병합 → 우선순위 계산 → baseline
    ├→ Text / JSON / SARIF / HTML
    ├→ 실행 이력(JSONL)
    └→ Agent Hook context
```

| 단계 | 관련 PR | 추가되는 기능 | 현재 상태 |
|---|---|---|---|
| 입력 | #23 | npm audit 결과를 공통 Finding으로 변환 | main 반영 |
| 판정 코어 | #26, #33 | 병합·랭킹·baseline·judge CLI | main 반영 |
| CI 완성도 | #28 | SARIF·pnpm 입력·scan 테스트 | main 반영 |
| 구조 문서 | #27 | 레이어·실행 시퀀스 문서 | main 반영 |
| 검증 | #30 | 외부 benchmark와 라벨링 프로토콜 | 캡처 반영, 라벨 대기 |
| Agent 연동 | #31 | `zero-shelter hook` context 주입 | main 반영 |
| 기여 문서 | #24 | CONTRIBUTING·영문 문서 | main 반영 |
| 패키징 | #34 | `bin`, `files`, `prepublishOnly` 정리 | publish 완료 |
| 한·영 문서 | #35 | README.ko와 README 주장 정정 | main 반영 |
| 색상 제어 | #65~#66 | `FORCE_COLOR` 환경에서도 사람용 text를 끄는 `--no-color` | main 반영 |
| CLI/설치 UX | #42~#44 | version, no-scan exit 2, Node 20 안내 | main 반영 |
| Agent 배포 | #45 | Claude Code plugin과 5개 skill | main 반영 |
| 출력·조치 안내 | #48~#52, #62~#63, #70 | 조치 명령, SARIF, HTML, history, 용어 설명 | main 반영 |
| scanner·CI 보강 | #55~#60 | pnpm audit, 병합 보강, install QA, OIDC publish | main 반영 |
| Agent 운영·거버넌스 | #67~#75, #38 | skill, AGENTS, 접근성, 기여 규칙 | main 반영 |
| 번역·QA·주장 검증 | #76, #78~#83 | 문서 동기화, 실행 QA, 주장 검사, 번역 가능한 리포트, 0.0.6·Windows 보강 | main 반영 |
| 도달 가능한 조치 / 0.0.7 | Issue #84 → PR #85 | lockfile/range 기반 `clears`, blocker 이름, 안전한 `overrides` 안내 | main 반영 |
| 0.0.7 이후 보강 | #95, #101~#115 | 계약 고정, scanner-aware baseline/history, package manager별 조치·agent prompt, benchmark scoring, bookkeeping·회귀 수정 | main 반영 |

## 현재 main에서 사용할 수 있는 것

| 상황 | 사용 방법 |
|---|---|
| 저장소를 clone한 개발자 | `npm ci && npm run build && npm run judge` |
| npm package 사용자 | `npx zero-shelter judge` 또는 `npm i -D zero-shelter` |
| 설치 버전 확인 | `npx zero-shelter --version` 또는 `npx zero-shelter version` |
| 실행 이력 기록·조회 | `npx zero-shelter judge --record` → `npx zero-shelter history` |
| 사람이 보는 리포트 | `npx zero-shelter judge --format html --output report.html` |
| 코딩 에이전트 hook | `npx zero-shelter hook` |
| 사람용 text 색상 끄기 | `npx zero-shelter judge --no-color` |
| 업그레이드가 모든 copy에 도달하는지 확인 | `npx zero-shelter judge --explain` |

> 상세 사용법과 exit code 계약은 저장소 문서를 먼저 확인하세요.

## 상세 문서

- [[Development‐Flow]] — 개발 일정과 merge된 PR 흐름
- [[User‐Journey]] — 설치·첫 실행·baseline·CI·hook
- [[Architecture]] — 전체 레이어와 실행 시퀀스
- [[Agent-Hook]] — 코딩 에이전트 context 연동
- [[Benchmark]] — 외부 저장소 측정과 라벨링
- [[Contributing]] — 개발 환경과 리뷰 규칙
- [[Troubleshooting]] — 실행 오류와 해결 방법
- [[Release]] — 패키징·배포 체크리스트
- [[Quality-Gates]] — 공개 품질 기준과 출시 게이트
- [[QA-Cases]] — 재사용 가능한 QA 검사 목록
- [[QA-Reports]] — 날짜별 공개 검사 요약
- [저장소 문서](https://github.com/zero-shelter/zero-shelter/tree/main) — 동작·명령·상세 QA 정본
- [Stability contract](https://github.com/zero-shelter/zero-shelter/blob/main/docs/STABILITY.md) — 고정된 exit code와 JSON shape

## 현재 v1 범위

| 포함 | 이후 확장 |
|---|---|
| npm audit | SAST |
| osv-scanner | Secret 탐지 |
| pnpm/npm 6 advisories 입력; yarn.lock은 선택적 osv-scanner 경로 | 추가 scanner 계층 |
| 의존성 중복 제거 | 프롬프트 intent rule |
| 우선순위 판단 | 개발 환경 점검 |
| baseline ratchet | 라벨 기반 정확도 측정 |
| text·JSON·SARIF·HTML 출력 | — |
| baseline ratchet·실행 history | — |
| lockfile-aware remediation·`overrides` 안내 | — |
| Agent Hook context | prompt intent detection·prompt 재작성 |

> 모든 PR이 사용자 기능을 직접 추가하지는 않습니다. 일부는 내부 기반이나 문서, 테스트, benchmark, 패키징 작업입니다.

</details>
