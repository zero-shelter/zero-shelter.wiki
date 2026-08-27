# Troubleshooting

## `npx zero-shelter judge` returns 404

`zero-shelter` is published to the npm registry. If you get a 404, check the
package name, your registry configuration and network access first.

From a source checkout:

```bash
npm ci
npm run build
npm run judge
```

To check the published package:

```bash
npx --yes zero-shelter@latest judge
npx --yes zero-shelter@latest --version
```

## `cannot judge …: no scanner produced a report`

There was no lockfile, or no scanner produced any result at all. That is not a
clean result, so the exit code is `2`.

```bash
npm i --package-lock-only
npx zero-shelter judge
```

Only a run that actually scanned and found no findings prints
`nothing new to fix` and exits `0`.

## `zero-shelter needs Node 20 or later`

The package currently requires Node.js 20 or newer.

```bash
node --version
```

Upgrade Node and run it again. This check runs before any scanner starts, and
it ends with exit code `2`.

## `osv-scanner skipped`

`osv-scanner` is an optional scanner. If it is not on PATH, the run continues
with the npm audit results alone.

| Situation | What it means |
|---|---|
| `not on PATH` | osv-scanner is not installed |
| npm audit produced results | the npm source is judged normally |
| duplicates across the two sources need removing | installing osv-scanner is worth it |

## npm audit exits non-zero

npm audit exits non-zero when it finds vulnerabilities. zero-shelter reads that
stdout and converts it into findings, so it does not treat the scanner itself
as failed just because vulnerabilities exist.

## `clears N` is missing or moves to `overrides`

The report checks an npm `package-lock.json` when one is available. If another
dependent keeps an older range, or the tree contains another vulnerable copy,
the upgrade command is not promised as a direct fix. The report names the
blocking dependent and shows the `package.json` `overrides` path instead.

This is conservative by design. An npm lockfile is needed for copy-level
reachability; without one, the report falls back to name-level advice. An
unparsed dependency range is treated as not accepting the proposed fix.

## What `nothing new to fix` means

Every current finding is already accepted in `.zero-shelter/baseline.json`, so
there is nothing new to fix.

```bash
npm run judge -- --update-baseline
npm run judge
```

The baseline is not a way to clear the existing backlog. It is a ratchet that
leaves only the regressions arriving after it.

## baseline errors

- A missing file is treated as a first run.
- Corrupt JSON is reported as an error rather than hidden.
- Use `--baseline <file>` to change the baseline path.

## Output format problems

| Goal | Option |
|---|---|
| terminal | default text |
| programs and agents | `--format json` or `--json` |
| GitHub Security tab | `--format sarif --output zero-shelter.sarif` |
| browser report | `--format html --lang ko --output report.html` |
| finding out why a score is what it is | `--explain` |

The job that uploads SARIF needs the `security-events: write` permission.

## `FORCE_COLOR` makes captured text hard to read

Use the explicit human-output opt-out:

```bash
FORCE_COLOR=1 npx zero-shelter judge --no-color
```

`--no-color` affects human-readable text only. JSON, SARIF, file output,
findings, scores, and exit codes remain unchanged. `NO_COLOR` remains the
environment-level opt-out.

## The hook prints nothing

Either the only findings are ones already accepted in the baseline, or an error
was swallowed quietly. The hook is designed never to block a prompt and to
always exit `0`. [[Agent-Hook]] covers the behaviour in detail.

If you need the change between runs, run `judge --record` first and then use
`zero-shelter history`. History is not recorded automatically.

<details>
<summary>한국어</summary>

# Troubleshooting

## `npx zero-shelter judge`가 404인 경우

`zero-shelter`는 npm registry에 publish되어 있습니다. 404가 발생하면
package 이름·registry 설정·네트워크를 먼저 확인합니다.

소스 저장소에서는 다음을 사용합니다.

```bash
npm ci
npm run build
npm run judge
```

npm package 쪽을 확인할 때는 이렇게 실행합니다.

```bash
npx --yes zero-shelter@latest judge
npx --yes zero-shelter@latest --version
```

## `cannot judge …: no scanner produced a report`가 표시되는 경우

lockfile이 없거나 scanner가 하나도 결과를 만들지 못했다는 뜻입니다. 이것은
깨끗한 결과가 아니므로 exit code `2`입니다.

```bash
npm i --package-lock-only
npx zero-shelter judge
```

스캔되어 Finding이 없었던 경우만 `nothing new to fix`, exit code `0`입니다.

## `zero-shelter needs Node 20 or later`가 표시되는 경우

현재 package는 Node.js 20 이상을 요구합니다.

```bash
node --version
```

Node를 업그레이드한 뒤 다시 실행합니다. 이 오류는 scanner를 실행하기 전에
검사되며 exit code `2`로 끝납니다.

## `osv-scanner skipped`가 표시되는 경우

`osv-scanner`는 선택 scanner입니다. PATH에 없으면 npm audit 결과만으로 계속 실행합니다.

| 상황 | 의미 |
|---|---|
| `not on PATH` | osv-scanner 미설치 |
| npm audit 결과 있음 | 정상적으로 npm source 판정 진행 |
| 두 source 중복 제거 필요 | osv-scanner 설치 권장 |

## npm audit가 non-zero로 끝나는 경우

npm audit는 취약점을 발견하면 non-zero로 종료합니다. zero-shelter는 그 stdout을 읽어 Finding으로 변환하므로, 취약점이 있다는 이유만으로 scanner 자체를 실패로 처리하지 않습니다.

## `clears N`이 사라지거나 `overrides`로 이동하는 경우

사용 가능한 npm `package-lock.json`이 있으면 report가 실제 설치 copy와 dependent의
range를 확인합니다. 다른 dependent가 이전 range를 유지하거나 취약한 copy가 더
남는다면 직접 해결하는 것처럼 업그레이드 명령을 약속하지 않습니다. 대신 blocker
dependent와 `package.json`의 `overrides` 경로를 표시합니다.

이는 보수적인 동작입니다. copy 단위 도달성 확인에는 npm lockfile이 필요하며,
없으면 package 이름 수준의 안내로 돌아갑니다. 해석하지 못한 dependency range는
제안한 fix를 허용하지 않는 것으로 처리합니다.

## `nothing new to fix`가 의미하는 것

현재 Finding이 `.zero-shelter/baseline.json`에 승인되어 새로 수정할 항목이 없다는 뜻입니다.

```bash
npm run judge -- --update-baseline
npm run judge
```

baseline은 현재 backlog를 없애는 것이 아니라, 이후 새로 들어오는 regression만 드러내는 ratchet입니다.

## baseline 오류

- 파일이 없으면 첫 실행으로 간주합니다.
- JSON이 손상되면 숨기지 않고 오류로 처리합니다.
- baseline 경로를 바꾸려면 `--baseline <file>`을 사용합니다.

## 출력 형식 문제

| 목적 | 옵션 |
|---|---|
| 터미널 | 기본 text |
| 프로그램·agent | `--format json` 또는 `--json` |
| GitHub Security 탭 | `--format sarif --output zero-shelter.sarif` |
| 브라우저 리포트 | `--format html --lang ko --output report.html` |
| 점수 원인 확인 | `--explain` |

SARIF 업로드 job에는 `security-events: write` permission이 필요합니다.

## `FORCE_COLOR` 때문에 저장된 text가 읽기 어려운 경우

사람이 읽는 출력만 끄는 명시적 옵션을 사용합니다.

```bash
FORCE_COLOR=1 npx zero-shelter judge --no-color
```

`--no-color`는 human-readable text에만 적용됩니다. JSON·SARIF·file output,
Finding·점수·exit code는 바뀌지 않습니다. 환경 수준 opt-out은 `NO_COLOR`입니다.

## Hook이 아무것도 출력하지 않는 경우

baseline에 승인된 Finding만 있거나 오류를 조용히 삼킨 경우입니다. hook은 prompt를 막지 않고 항상 exit code `0`으로 끝나는 설계입니다. 상세 동작은 [[Agent-Hook]]을 참고합니다.

실행 사이의 변화가 필요하면 `judge --record`를 먼저 실행한 뒤
`zero-shelter history`를 사용합니다. history는 자동으로 기록되지 않습니다.

</details>
