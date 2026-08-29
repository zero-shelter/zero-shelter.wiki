# Contributing

Product behaviour, the CLI contract and the architecture are defined in the repository:
[`CONTRIBUTING.md`](https://github.com/zero-shelter/zero-shelter/blob/main/CONTRIBUTING.md),
[`AGENTS.md`](https://github.com/zero-shelter/zero-shelter/blob/main/AGENTS.md),
the docs and the specs. This wiki supplements them with what is in flight and how decisions were reached.

## Development environment

| Item | Requirement |
|---|---|
| Node.js | 20 or newer |
| Extra services | none |
| API key | not needed |
| External scanner | `osv-scanner` is optional |

```bash
git clone https://github.com/zero-shelter/zero-shelter.git
cd zero-shelter
npm ci
npm test
npm run typecheck
npm run build
npm run qa
npm run qa:agent
```

## Local checks

| Command | Purpose |
|---|---|
| `npm test` | run the Vitest suite |
| `npm run typecheck` | TypeScript type checking |
| `npm run build` | build `dist/` |
| `npm run judge` | run the built CLI against this project |
| `npm run third-party` | generate the third-party docs |
| `npm run qa` | install the packed package and run first-run QA |
| `npm pack --dry-run` | see which files go into the npm package |
| `npm run qa:agent` | exercise the hook, five skills, HTML prompts, and plugin manifest |

`main` currently has 33 test files and 311 passing tests, with the
Ubuntu/macOS/Windows test matrix and the Linux and Windows package install QA
green. These numbers get re-checked on the next CI run.

## Review bar

> A reviewer who cannot name an input that breaks the change does not approve it.

Review looks past line counts and comment counts to one thing: did you build the input that would break this change?

| Invariant | What review looks at |
|---|---|
| No LLM at runtime | is the result decided by the input and the rules alone |
| No network calls of our own | does the tool add any request beyond what the scanners make |
| Integer scores | is there a per-OS rounding difference anywhere |
| Single normalization path | does everything that gets fingerprinted pass through `normalize.ts` |
| Deterministic output | does a different input order still give the same result |

## CI

CI runs typecheck and test on an Ubuntu/macOS/Windows matrix. A separate
install-experience job installs the packed package on Linux and Windows and
checks the first run. It also runs `npm run qa:agent` for the hook, five skills,
HTML prompts, and plugin manifest. A self job runs the repository itself through
both scanners and the SARIF path. One more job checks that `THIRD_PARTY.md` and
`THIRD_PARTY.ko.md` have not drifted from package.json.

## Language and commits

- Code, comments, the default docs, issues and PRs are written in English.
- The Korean README and the translated docs are updated alongside the English claims.
- A commit message explains why, more than what.

Security vulnerabilities go through the [organization SECURITY policy](https://github.com/zero-shelter/.github/blob/main/SECURITY.md) rather than a public issue.

<details>
<summary>한국어</summary>

# 기여 가이드

제품 동작·CLI contract·architecture의 정본은 저장소의
[`CONTRIBUTING.md`](https://github.com/zero-shelter/zero-shelter/blob/main/CONTRIBUTING.md),
[`AGENTS.md`](https://github.com/zero-shelter/zero-shelter/blob/main/AGENTS.md),
문서와 spec입니다. 이 Wiki는 현재 진행 흐름과 결정 기록을 보완합니다.

## 개발 환경

| 항목 | 기준 |
|---|---|
| Node.js | 20 이상 |
| 추가 서비스 | 없음 |
| API key | 필요 없음 |
| 외부 scanner | `osv-scanner`는 선택 |

```bash
git clone https://github.com/zero-shelter/zero-shelter.git
cd zero-shelter
npm ci
npm test
npm run typecheck
npm run build
npm run qa
npm run qa:agent
```

## 로컬 검증 명령

| 명령 | 목적 |
|---|---|
| `npm test` | Vitest 테스트 실행 |
| `npm run typecheck` | TypeScript 타입 검사 |
| `npm run build` | `dist/` 빌드 |
| `npm run judge` | 빌드된 CLI로 현재 프로젝트 검사 |
| `npm run third-party` | 서드파티 문서 생성 |
| `npm run qa` | packed package 설치·first-run QA |
| `npm pack --dry-run` | npm package 포함 파일 확인 |
| `npm run qa:agent` | hook·5개 skill·HTML prompt·plugin manifest 검증 |

현재 `main`은 33개 테스트 파일, 311개 테스트가 통과했고
Ubuntu·macOS·Windows test matrix와 Linux·Windows package install QA도
함께 통과했습니다. 수치는 다음 CI 실행에서 다시 확인합니다.

## 리뷰 기준

> 변경을 깨뜨리는 입력을 말하지 못한 리뷰어는 승인하지 않습니다.

리뷰에서는 코드 줄 수나 코멘트 수보다 변경을 깨뜨릴 입력을 직접 구성했는지를 봅니다.

| 불변식 | 리뷰에서 볼 점 |
|---|---|
| 실행 중 LLM 없음 | 결과가 입력과 규칙만으로 결정되는가 |
| 자체 네트워크 호출 없음 | 도구가 scanner 외부에 임의 요청을 추가하지 않는가 |
| 정수 점수 | OS별 반올림 차이가 없는가 |
| 단일 정규화 경로 | fingerprint 대상이 `normalize.ts`를 통과하는가 |
| deterministic output | 입력 순서가 바뀌어도 결과가 같은가 |

## CI

CI는 Ubuntu·macOS·Windows matrix에서 typecheck와 test를 실행합니다. 별도
install-experience job은 packed package를 Linux·Windows에 설치해 first-run을
확인하고 `npm run qa:agent`로 hook·5개 skill·HTML prompt·plugin manifest도
검증합니다. self job은 저장소 자체를 두 scanner와 SARIF 경로까지 실행하고,
또 다른 job은 `THIRD_PARTY.md`와 `THIRD_PARTY.ko.md`가 package.json과
어긋나지 않는지 확인합니다.

## 언어와 커밋

- 코드·주석·기본 문서·issue·PR은 영어를 기준으로 합니다.
- 한국어 README와 번역 문서는 영어 주장과 함께 갱신합니다.
- 커밋 메시지는 무엇을 했는지보다 왜 했는지를 설명합니다.

보안 취약점은 공개 issue가 아니라 [조직 SECURITY 정책](https://github.com/zero-shelter/.github/blob/main/SECURITY.md)을 따릅니다.

</details>
