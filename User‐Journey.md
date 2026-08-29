# User Journey

> The package is published on the npm registry; `npm view zero-shelter version`
> gives the current one.

## The whole flow

```mermaid
flowchart TD
    A[Node.js 20 or later] --> B{how you use it}
    B -->|npm package| C[npx zero-shelter judge]
    B -->|repository| D[git clone · npm ci · build]
    D --> E[npm run judge]
    C --> F[merge and rank findings]
    E --> F
    F --> G{already in the baseline?}
    G -->|new| H[fix it and exit 1]
    G -->|existing| I[drop from the results]
    H --> J[update the baseline or check CI]
    I --> J
    J --> K[extend with record · HTML · hook · CI]
```

## Ways to install and run

| Situation | How | Status |
|---|---|---|
| use the npm package directly | `npx zero-shelter judge` | available now |
| install as a project devDependency | `npm install --save-dev zero-shelter` | available now |
| run straight from the repository | `npm ci && npm run build && npm run judge` | for development and contributions |
| run the built source directly | `node dist/bin.js judge` | after a build |
| check packaging before publishing | `npm pack --dry-run` | release check |

## First run

```bash
npm ci
npm run build
npm run judge
```

| Step | What happens |
|---|---|
| 1 | `npm audit` on an npm project, `pnpm audit` on a pnpm project |
| 2 | `osv-scanner` runs too if it is on PATH; yarn.lock is read through this path |
| 3 | scanner results are converted into common findings |
| 4 | findings are merged on shared advisory aliases |
| 5 | priority is computed with integer scores |
| 6 | output in whichever of `text`, `json`, `sarif`, `html` you chose |
| 7 | exit code `1` if there are new findings |

If there is no lockfile, or no scanner produced a result, you get a
`nothing was scanned` error and exit code `2`. Keeping that separate from the
exit `0` you get when a scan ran and found nothing is the heart of the
first-run experience.

## Input formats and scanner behaviour

| Input | Behaviour |
|---|---|
| current npm audit JSON | always run, as the default input |
| osv-scanner JSON | run only when it is installed |
| pnpm / npm 6 style `advisories` JSON | read and converted with `--input` |
| yarn v1 | when `osv-scanner` is installed it reads `yarn.lock` directly; without it, the reason the project cannot be scanned is shown |
| saved scanner output | pass `--input <file>` as many times as needed |

> A scanner exiting non-zero because it found something is normal. The skipped note appears only when the scanner is missing or its output is empty.

## What the first run looks like

```text
fix these 5 now

critical  minimist   GHSA-XXXX-XXXX-XXXX  → 1.2.3
high      lodash     CVE-2024-XXXXX       → 4.17.21

13 reported → 13 after merge → 5 to fix
first run — record these as accepted with --update-baseline
```

## Accepting existing vulnerabilities with a baseline

```bash
npm run judge -- --update-baseline
# or, when using the npm package
npx zero-shelter judge --update-baseline
```

This records the current result in `.zero-shelter/baseline.json`. From the next run on, only new findings are left to fail on.

| Result | Meaning |
|---|---|
| `✓ nothing new to fix` | no new findings |
| `exit code 0` | CI passes |
| findings printed | a new vulnerability appeared |
| `exit code 1` | CI fails |

The baseline also records which scanner sources contributed, so a source missing
from a later run is reported as uncertainty rather than silently treated as a fix.

## Reachable remediation guidance

The `clears N` number is now checked against an npm `package-lock.json` when a
project has one. The tool reads the installed copies and the ranges declared by
their dependents, so it does not promise that `npm i package@version` clears a
finding that another package will keep on an older version.

When a direct dependency is unreachable in practice, its findings move to the
`overrides` guidance and the report names the blocking dependents. If no usable
npm lockfile is available, the tool falls back to name-level advice rather than
inventing a reachability claim. The range check is conservative: an unparsed
range is treated as not accepting the fix.

The remediation command and forced-version key follow the detected package manager:

| Lockfile | Direct upgrade | Forced version key |
|---|---|---|
| `package-lock.json` | `npm i package@version` | `overrides` |
| `pnpm-lock.yaml` | `pnpm add package@version` | `pnpm.overrides` |
| `yarn.lock` | `yarn add package@version` | `resolutions` |

Only npm `package-lock.json` currently provides the copy-level range reader needed
to promise a `clears N` count. The other dialects keep the command accurate and
explain when the count cannot be verified.

On the uptime-kuma case that motivated `0.0.7`, the old report promised that
`npm i tar@7.5.22` would clear 12 findings even though several dependents kept
`tar@^6`. The current report moves those findings to `overrides`, names the
blockers, and only counts the upgrades that the lockfile supports.

## Main options

| Option | Purpose |
|---|---|
| `--input <file>` | feed scanner output directly, repeatable |
| `--format text\|json\|sarif\|html` | choose the output format |
| `--lang en\|ko` | choose the HTML report language |
| `--stamp <text>` | add a line to the HTML footer |
| `--json` | shorthand for JSON output |
| `--output <file>` | write to a file instead of stdout |
| `--explain` | show the score and the reasoning behind it |
| `--top <n>` | print at most n entries |
| `--record` | record this run in `.zero-shelter/history.jsonl` |
| `--update-baseline` | accept the current findings into the baseline |
| `--baseline <file>` | change the baseline path |
| `--cwd <dir>` | change the project path being judged |
| `--version` | print the installed package version |
| `--no-color` | disable ANSI colors in human-readable text, including when `FORCE_COLOR` is set |

`version`, `history [--json] [--last <n>]` and `hook` are separate commands.

## History and the HTML report

```bash
npx zero-shelter judge --record
npx zero-shelter history --last 5
npx zero-shelter judge --format html --lang ko --output report.html
```

`history` records only the runs you ask it to, as JSONL. The HTML report opens
with no network access and no separate build, and it holds the fix commands,
the agent prompt, the score reasoning and the baseline/history state in one
file.

Since `0.0.6`, the report also says how many older runs, findings, or commands
are not shown, has a copy fallback when the browser blocks the clipboard API,
meets the documented text contrast target, and uses logical layout properties so
another language can change direction without rebuilding the report.

## CI integration

```yaml
permissions:
  contents: read
  security-events: write

- name: Judge
  id: judge
  continue-on-error: true
  run: npx zero-shelter judge --format sarif --output zero-shelter.sarif

- uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: zero-shelter.sarif

- name: Fail if this change introduced something new
  if: steps.judge.outcome == 'failure'
  run: exit 1
```

| Output format | Purpose |
|---|---|
| text | a person reading a terminal |
| JSON | another program or an agent |
| SARIF | upload to GitHub Code Scanning |

## Coding agent integration

```bash
echo '{"cwd":"/path/to/project"}' | npx zero-shelter hook
```

The hook adds the current findings to the context, using the `cwd` payload or
`--cwd`/`--baseline`, and it neither blocks nor rewrites the prompt. A scanner,
baseline or payload error does not interrupt the development session either: it
ends quietly with exit `0`.

- [[Agent-Hook]] — configuration examples and what it covers
- [[Troubleshooting]] — run errors and how to resolve them

<details>
<summary>한국어</summary>

# 사용자 설치와 사용 흐름

> package는 npm registry에 publish되어 있습니다. 현재 버전은
> `npm view zero-shelter version`으로 확인합니다.

## 전체 흐름

```mermaid
flowchart TD
    A[Node.js 20 이상] --> B{사용 방식}
    B -->|npm package| C[npx zero-shelter judge]
    B -->|저장소| D[git clone · npm ci · build]
    D --> E[npm run judge]
    C --> F[Finding 병합·랭킹]
    E --> F
    F --> G{기존 baseline인가?}
    G -->|신규| H[수정하고 exit 1]
    G -->|기존| I[결과에서 제외]
    H --> J[baseline 갱신 또는 CI 확인]
    I --> J
    J --> K[record·HTML·hook·CI로 확장]
```

## 설치·실행 방식

| 상황 | 사용 방법 | 현재 상태 |
|---|---|---|
| npm package 바로 사용 | `npx zero-shelter judge` | 현재 사용 가능 |
| 프로젝트 devDependency 설치 | `npm install --save-dev zero-shelter` | 현재 사용 가능 |
| 저장소에서 바로 사용 | `npm ci && npm run build && npm run judge` | 개발·기여용 |
| 빌드된 소스 직접 실행 | `node dist/bin.js judge` | build 이후 가능 |
| package 배포 전 패키징 확인 | `npm pack --dry-run` | release 점검용 |

## 첫 실행

```bash
npm ci
npm run build
npm run judge
```

| 단계 | 동작 |
|---|---|
| 1 | npm 프로젝트는 `npm audit`, pnpm 프로젝트는 `pnpm audit` 실행 |
| 2 | `osv-scanner`가 PATH에 있으면 추가 실행. yarn.lock은 이 경로로 읽음 |
| 3 | scanner 결과를 공통 Finding으로 변환 |
| 4 | 공유 advisory alias를 기준으로 병합 |
| 5 | 정수 점수로 우선순위 계산 |
| 6 | `text`, `json`, `sarif`, `html` 중 선택한 형식으로 출력 |
| 7 | 신규 Finding이 있으면 exit code `1` |

lockfile이 없거나 어떤 scanner도 결과를 만들지 못하면 `nothing was scanned`
오류와 함께 exit code `2`입니다. 스캔되어 Finding이 없었던 경우의 exit `0`과
구분하는 것이 첫 실행 UX의 핵심입니다.

## 입력 형식과 scanner 동작

| 입력 | 동작 |
|---|---|
| npm audit 최신 JSON | 기본 입력으로 항상 실행 |
| osv-scanner JSON | 설치되어 있을 때만 실행 |
| pnpm/npm 6 계열 `advisories` JSON | `--input`으로 읽고 변환 |
| yarn v1 | `osv-scanner`가 있으면 `yarn.lock`을 직접 읽음. 없으면 스캔 불가 사유 표시 |
| 저장된 scanner 출력 | `--input <file>`을 반복해서 전달 |

> scanner가 Finding을 발견해 non-zero로 종료하는 것은 정상입니다. scanner가 없거나 출력이 비어 있을 때만 skipped note가 표시됩니다.

## 첫 실행 결과

```text
fix these 5 now

critical  minimist   GHSA-XXXX-XXXX-XXXX  → 1.2.3
high      lodash     CVE-2024-XXXXX       → 4.17.21

13 reported → 13 after merge → 5 to fix
first run — record these as accepted with --update-baseline
```

## baseline으로 기존 취약점 승인

```bash
npm run judge -- --update-baseline
# 또는 npm package 사용 시
npx zero-shelter judge --update-baseline
```

현재 결과를 `.zero-shelter/baseline.json`에 기록합니다. 다음 실행부터는 새 Finding만 실패 대상으로 남습니다.

| 결과 | 의미 |
|---|---|
| `✓ nothing new to fix` | 새로운 Finding 없음 |
| `exit code 0` | CI 통과 |
| Finding 출력 | 새 취약점 발생 |
| `exit code 1` | CI 실패 |

baseline에는 어떤 scanner source가 기여했는지도 기록하므로, 다음 실행에서 source가
빠지면 조치 완료로 조용히 처리하지 않고 불확실성으로 표시합니다.

## 도달 가능한 조치 안내

`clears N` 숫자는 프로젝트에 npm `package-lock.json`이 있을 때 실제 lockfile을
기준으로 확인합니다. 설치된 copy와 각 dependent가 선언한 version range를 읽기
때문에, 다른 package가 이전 version을 계속 요구하는데도
`npm i package@version`이 Finding을 해결한다고 약속하지 않습니다.

실제로 도달할 수 없는 direct dependency는 `overrides` 안내로 이동하고, 어떤
dependent가 막고 있는지 표시합니다. 사용할 수 있는 npm lockfile이 없으면
도달 가능성을 추측하지 않고 package 이름 기준 안내로 돌아갑니다. 해석하지
못한 range는 보수적으로 fix를 허용하지 않는 것으로 처리합니다.

조치 명령과 강제 version key는 감지한 package manager의 문법을 따릅니다.

| Lockfile | 직접 업그레이드 | 강제 version key |
|---|---|---|
| `package-lock.json` | `npm i package@version` | `overrides` |
| `pnpm-lock.yaml` | `pnpm add package@version` | `pnpm.overrides` |
| `yarn.lock` | `yarn add package@version` | `resolutions` |

현재 copy 단위 range를 읽어 `clears N`을 약속할 수 있는 것은 npm
`package-lock.json`입니다. 다른 dialect도 명령은 맞게 출력하지만, 확인할 수
없는 count는 표시하지 않고 그 이유를 설명합니다.

`0.0.7`의 기준이 된 uptime-kuma 사례에서는 여러 dependent가 `tar@^6`을
유지하는데도 이전 report가 `npm i tar@7.5.22`로 12개를 해결한다고 약속했습니다.
현재 report는 해당 Finding을 `overrides`로 옮기고 blocker를 표시하며, lockfile이
실제로 지지하는 업그레이드만 `clears`에 포함합니다.

## 주요 옵션

| 옵션 | 용도 |
|---|---|
| `--input <file>` | scanner 출력을 직접 입력, 반복 가능 |
| `--format text\|json\|sarif\|html` | 출력 형식 선택 |
| `--lang en\|ko` | HTML report 언어 선택 |
| `--stamp <text>` | HTML footer에 문구 추가 |
| `--json` | JSON 출력 shorthand |
| `--output <file>` | stdout 대신 파일에 기록 |
| `--explain` | 점수와 판단 근거 표시 |
| `--top <n>` | 최대 n개만 출력 |
| `--record` | 현재 실행을 `.zero-shelter/history.jsonl`에 기록 |
| `--update-baseline` | 현재 Finding을 baseline에 수용 |
| `--baseline <file>` | baseline 경로 변경 |
| `--cwd <dir>` | 검사할 프로젝트 경로 변경 |
| `--version` | 설치된 package version 출력 |
| `--no-color` | `FORCE_COLOR`가 설정되어도 사람이 읽는 text의 ANSI 색상 끄기 |

`version`, `history [--json] [--last <n>]`, `hook`은 별도 command입니다.

## 기록·HTML report

```bash
npx zero-shelter judge --record
npx zero-shelter history --last 5
npx zero-shelter judge --format html --lang ko --output report.html
```

`history`는 요청한 실행만 JSONL로 기록합니다. HTML report는 네트워크나 별도
빌드 없이 열 수 있고, 조치 명령·에이전트 prompt·점수 근거·baseline/history
상태를 한 파일에 담습니다.

`0.0.6`부터는 숨겨진 실행·Finding·command의 개수도 알려주며, 브라우저 clipboard
차단 시 복사 대체 동작을 제공하고, 문서화한 text contrast 기준과 다른 언어의
방향을 지원하는 logical layout을 사용합니다.

## CI 연동

```yaml
permissions:
  contents: read
  security-events: write

- name: Judge
  id: judge
  continue-on-error: true
  run: npx zero-shelter judge --format sarif --output zero-shelter.sarif

- uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: zero-shelter.sarif

- name: Fail if this change introduced something new
  if: steps.judge.outcome == 'failure'
  run: exit 1
```

| 출력 형식 | 목적 |
|---|---|
| text | 사람이 터미널에서 확인 |
| JSON | 다른 프로그램이나 agent에서 처리 |
| SARIF | GitHub Code Scanning 업로드 |

## 코딩 에이전트 연동

```bash
echo '{"cwd":"/path/to/project"}' | npx zero-shelter hook
```

hook은 `cwd` payload 또는 `--cwd`/`--baseline`을 기준으로 현재 Finding을
context에 추가하지만 prompt를 막거나 재작성하지 않습니다. scanner·baseline·payload
오류가 있어도 개발 세션을 중단하지 않고 exit `0`으로 조용히 끝납니다.

- [[Agent-Hook]] — 설정 예시와 동작 범위
- [[Troubleshooting]] — 실행 오류와 해결 방법

</details>
