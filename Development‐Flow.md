# Development flow

> Historical record through 2026-08-29 (`00256f2`, version 0.0.7). The checks and open work below describe that point in time. See [releases](https://github.com/zero-shelter/zero-shelter/releases) and [open issues](https://github.com/zero-shelter/zero-shelter/issues) for current status.

## How the work landed

```mermaid
flowchart LR
    A[base main] --> B[#23<br/>input layer]
    B --> C[#26·#33<br/>judge pipeline]
    C --> D[#28<br/>SARIF, pnpm, scan tests]
    D --> E[#30<br/>external benchmark]
    C --> F[#31<br/>agent hook]
    C --> G[#34<br/>publishable package]
    A --> H[#24·#27·#35<br/>docs and contribution guide]
```

| Stage | PRs | What landed | State |
|---|---|---|---|
| Input | #23 | npm audit output turned into a common Finding | merged |
| Judging | #26, #33 | ingest → merge → rank → baseline → output | merged |
| CI coverage | #28 | SARIF, pnpm input, scan tests | merged |
| Architecture | #27 | layer and sequence diagrams | merged |
| Measurement | #30 | four external repositories captured and measured | merged |
| Agent integration | #31 | judge results handed to the agent as context | merged |
| Contribution docs | #24 | CONTRIBUTING and the English docs | merged |
| Packaging | #34 | package layout that `npm publish` accepts | merged |
| KO/EN docs | #35 | README.ko, and the claims in README corrected | merged |
| Color control | #65~#66 | explicit `--no-color` for human text under `FORCE_COLOR` | merged |
| Install UX | #42~#44 | `version`, exit 2 when nothing was scanned, Node 20 error text | merged |
| Agent distribution | #45 | Claude Code plugin and five skills | merged |
| Fixes and output | #48~#52, #62~#63, #70 | fix commands, SARIF, HTML, history, glossary | merged |
| scanner and release | #55~#60 | pnpm audit, sturdier merging, install QA, OIDC publish | merged |
| Agent and operations | #67~#71 | fix/ci/baseline skills, AGENTS, workspace prompt | merged |
| Quality and accessibility | #72~#75 | Korean copy, 0.0.5 release, contrast, truncation | merged |
| Translation, QA and claims | #76, #78~#83 | product docs synced with the CLI, executable QA, claim checks, logical CSS, 0.0.6 release, Windows coverage | merged |
| Reachable remediation / 0.0.7 | Issue #84 → PR #85 | lockfile/range-aware `clears`, blocker names, safer `overrides` guidance | merged |
| Contribution governance | #38 | contributor/Owner rules, issue and PR templates | merged |
| Post-0.0.7 hardening | #95, #101~#115 | frozen contracts, scanner-aware baseline/history, manager-specific actions and agent prompts, benchmark scoring, and bookkeeping/regression fixes | merged |

## PRs

| PR | Area | What it means for a user |
|---:|---|---|
| #23 | npm audit ingest | scanner output converted into the product's own shape |
| #26 | judge pipeline | real vulnerabilities get judged |
| #33 | v1 pipeline promoted to main | the core is usable from main |
| #27 | architecture doc | where the layers are and where to extend |
| #28 | coverage | SARIF, pnpm input, scan tests |
| #30 | benchmark | reduction measured on external repositories |
| #31 | agent hook | unresolved Findings handed to a coding agent |
| #24 | contribution docs | development and review rules |
| #34 | packaging | package layout that `npm publish` accepts |
| #35 | KO/EN docs | README and the Korean guide brought up to date |
| #65~#66 | color control | explicit `--no-color` under `FORCE_COLOR` |
| #42~#44 | install UX | `version`, exit 2 when nothing was scanned, Node 20 support notice |
| #45 | agent distribution | Claude Code plugin install path and five skills |
| #48~#52 | fixes and output | commands to run, SARIF fixes, the `--top` contract |
| #55~#60 | scanner and release | pnpm audit, install QA, OIDC publish |
| #62~#63 | user-facing report | HTML report and run history |
| #67~#71 | agent and operations | fix/ci/baseline skills, AGENTS, workspace prompt |
| #72~#75 | quality and accessibility | Korean copy, 0.0.5, contrast, truncation |
| #76, #78~#83 | translation, QA and claims | docs match the CLI, executable quality gates, claim checks, 0.0.6 and Windows coverage |
| #85 (Issue #84) | reachable remediation | `clears` only counts reachable upgrades; blockers move to `overrides` guidance in 0.0.7 |
| #38 | contribution governance | contributor/Owner rules and issue/PR templates |
| #95 | stability contract | frozen exit codes and top-level JSON shape |
| #101~#106 | judgment and history | scanner-source facts, baseline rematching/bookkeeping, and agent skill corrections |
| #107~#112 | remediation and agent surface | package-manager dialects, public-age context, prompt dialect, and hook parity |
| #113~#115 | benchmark and reliability | decision sheets, regression fixes, and run bookkeeping hardening |

## Validation recorded on 2026-08-29

```bash
npm ci
npm run build
npm test
npm run typecheck
npm run judge
npm run qa
npm run qa:agent
```

| Check | Last result |
|---|---|
| tests | 33 files, 311 passing |
| typecheck | pass |
| build | pass |
| package QA | 14/14 tarball install checks on Linux and Windows |
| agent QA | 18/18 hook, skills, prompt, and plugin checks |
| package artifact | 79 files, 110.7 kB packed after build |
| npm registry | `zero-shelter@0.0.7` latest on the registry |
| release | GitHub Release plus npm OIDC publish |

## Work remaining at that time

| Work | Why |
|---|---|
| Label benchmark ground truth | Needed to tell reduction and accuracy apart |
| Repeat the registry smoke test | `npx --yes zero-shelter@latest` after every release |
| Node version matrix | CI is built around an OS matrix today, so the difference between Node 20 and 22 is untested |

<details>
<summary>한국어</summary>

# 개발 진행과 PR 흐름

> 2026-08-29의 `00256f2`·0.0.7까지의 기록입니다. 아래 검사 결과와 남은 작업은 당시 기준이며, 최신 상태는 릴리스와 열린 이슈에서 확인합니다.

## 개발 흐름

```mermaid
flowchart LR
    A[기반 main] --> B[#23<br/>입력 계층]
    B --> C[#26·#33<br/>judge 파이프라인]
    C --> D[#28<br/>SARIF·pnpm·scan 테스트]
    D --> E[#30<br/>외부 benchmark]
    C --> F[#31<br/>agent hook]
    C --> G[#34<br/>배포 가능한 패키지]
    A --> H[#24·#27·#35<br/>문서와 기여 안내]
```

| 단계 | 관련 PR | 주요 결과 | 현재 상태 |
|---|---|---|---|
| 입력 | #23 | npm audit 결과를 공통 Finding으로 변환 | merge 완료 |
| 판정 | #26, #33 | 인입→병합→랭킹→baseline→출력 | merge 완료 |
| CI 완성도 | #28 | SARIF·pnpm 입력·scan 테스트 | merge 완료 |
| 아키텍처 | #27 | 레이어·시퀀스 다이어그램 | merge 완료 |
| 검증 | #30 | 외부 저장소 4개 캡처와 측정 | merge 완료 |
| Agent 연동 | #31 | judge 결과를 agent context로 전달 | merge 완료 |
| 기여 문서 | #24 | CONTRIBUTING·영문 문서 | merge 완료 |
| 패키징 | #34 | npm publish 가능한 package 구조 | merge 완료 |
| 한·영 문서 | #35 | README.ko와 README 주장 정정 | merge 완료 |
| 색상 제어 | #65~#66 | `FORCE_COLOR` 환경의 사람용 text `--no-color` | merge 완료 |
| 설치 UX | #42~#44 | version, no-scan exit 2, Node 20 오류 안내 | merge 완료 |
| Agent 배포 | #45 | Claude Code plugin과 5개 skill | merge 완료 |
| 조치·출력 | #48~#52, #62~#63, #70 | 조치 명령, SARIF, HTML, history, 용어 설명 | merge 완료 |
| scanner·release | #55~#60 | pnpm audit, 병합 보강, install QA, OIDC publish | merge 완료 |
| Agent·운영 | #67~#71 | fix/ci/baseline skill, AGENTS, workspace prompt | merge 완료 |
| 품질·접근성 | #72~#75 | 한국어 문장, release 0.0.5, contrast, truncation | merge 완료 |
| 번역·QA·주장 검증 | #76, #78~#83 | 문서와 CLI 동기화, 실행 QA, 주장 검사, 논리 CSS, 0.0.6·Windows 보강 | merge 완료 |
| 도달 가능한 조치 / 0.0.7 | Issue #84 → PR #85 | lockfile/range 기반 `clears`, blocker 이름, 안전한 `overrides` 안내 | merge 완료 |
| 기여 거버넌스 | #38 | contributor/Owner 규칙, Issue·PR template | merge 완료 |

## PR 목록

0.0.7 이후에는 #95, #101~#115에서 exit code·JSON 계약 고정, scanner-aware baseline/history, package manager별 조치와 agent prompt, benchmark scoring, bookkeeping·회귀 보강이 이어졌습니다.

| PR | 성격 | 사용자에게 주는 의미 |
|---:|---|---|
| #23 | npm audit 인입 | scanner 결과를 제품 형식으로 변환 |
| #26 | judge 파이프라인 | 실제 취약점 판정 가능 |
| #33 | v1 파이프라인 main 승격 | 핵심 기능을 main에서 사용 가능 |
| #27 | 아키텍처 문서 | 레이어와 확장 위치 확인 |
| #28 | 완성도 보강 | SARIF·pnpm 입력·scan 테스트 |
| #30 | benchmark | 외부 저장소에서 감소율 측정 |
| #31 | agent hook | 코딩 에이전트에 미해결 Finding 전달 |
| #24 | 기여 문서 | 개발·리뷰 규칙 확인 |
| #34 | 패키징 | npm publish 가능한 package 구조 |
| #35 | 한·영 문서 | README와 한국어 안내 최신화 |
| #65~#66 | 색상 제어 | `FORCE_COLOR` 환경의 사람용 text `--no-color` |
| #42~#44 | 설치 UX | version, no-scan exit 2, Node 20 지원 안내 |
| #45 | Agent 배포 | Claude Code plugin 설치 경로와 5개 skill |
| #48~#52 | 조치·출력 | 실행 명령, SARIF 조치, `--top` 계약 |
| #55~#60 | scanner·release | pnpm audit, install QA, OIDC publish |
| #62~#63 | 사용자 리포트 | HTML report와 실행 history |
| #67~#71 | Agent·운영 | fix/ci/baseline skill, AGENTS, workspace prompt |
| #72~#75 | 품질·접근성 | 한국어 문장, 0.0.5, contrast, truncation |
| #76, #78~#83 | 번역·QA·주장 검증 | 문서와 CLI 일치, 실행 QA, 주장 검사, 0.0.6·Windows 보강 |
| #85 (Issue #84) | 도달 가능한 조치 판별 | `clears`가 실제 도달 가능한 업그레이드만 세고 나머지는 `overrides`로 안내 |
| #38 | 기여 거버넌스 | contributor/Owner 규칙과 Issue·PR template |

## 2026-08-29에 기록한 검증

```bash
npm ci
npm run build
npm test
npm run typecheck
npm run judge
npm run qa
```

| 확인 항목 | 당시 확인 결과 |
|---|---|
| 테스트 | 33개 파일, 311개 통과 |
| typecheck | 통과 |
| build | 통과 |
| package QA | Linux·Windows tarball 설치 QA 14/14 |
| agent QA | hook·skill·prompt·plugin 검사 18/18 |
| package artifact | build 후 79개 파일, 110.7 kB packed |
| npm registry | `zero-shelter@0.0.7` publish 완료, registry의 latest |
| release | GitHub Release + npm OIDC publish |

## 당시 남아 있던 작업

| 작업 | 이유 |
|---|---|
| benchmark ground truth 라벨링 | 감소량과 정확도를 구분하려면 필요 |
| registry smoke test 반복 | 각 release 후 `npx --yes zero-shelter@latest` 검증 |
| Node version matrix | 현재 CI는 OS matrix 중심이므로 Node 20/22 차이 확인 필요 |

</details>
