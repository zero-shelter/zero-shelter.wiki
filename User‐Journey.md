# Using zero-shelter

## First run

With Node.js 20 or later, run in a supported project:

```sh
npx zero-shelter judge
```

You can also install it as a development dependency with the project's package manager. For a source checkout, follow [[Contributing]]. Saved scanner reports can be supplied with repeatable `--input <file>` options.

The tool collects supported reports, merges findings with matching package, ecosystem, and advisory identifiers, ranks them, and compares them with the baseline. Read scanner warnings before interpreting the result.

| Exit code | Meaning |
|---|---|
| `0` | No new findings; accepted risks may remain. |
| `1` | New findings to review. A published fix may not be available for every finding. |
| `2` | Could not judge. Check the input and scanner notes. |

## Direct use and coding agents

Inspect available upgrade commands and their constraints. Apply an appropriate change, review it, and run `judge` again. Commands follow the detected package manager. Forced versions for indirect dependencies require a compatibility decision; do not apply them just to reduce the count.

Alternatively, use the plugin skills or [[Agent-Hook]] to pass findings to a coding agent. The hook does not block or rewrite prompts, and an agent's changes still need review and a new `judge` run.

```sh
npx zero-shelter judge --explain
npx zero-shelter judge --format html --lang ko --output report.html
```

The HTML file contains findings, available actions, agent prompts, and supporting details. It can be opened offline. Use JSON for programmatic access and SARIF for GitHub Code Scanning.

## Baseline decisions

If you have reviewed the risks and choose to accept the current findings:

```sh
npx zero-shelter judge --update-baseline
```

This records accepted findings in `.zero-shelter/baseline.json`; it does not fix them. Review reasons, owners, and expiry dates as appropriate. Later runs compare against the recorded decisions. New findings can also result from changed advisories or scanner sources, not only a code change.

Re-recording a baseline can accept newly discovered findings as well as remove old entries. Review the full change before doing it. Missing scanner sources qualify findings that are no longer reported; absence alone does not prove remediation.

## History and CI

```sh
npx zero-shelter judge --record
npx zero-shelter history --last 5
npx zero-shelter judge --format sarif --output zero-shelter.sarif
```

History records only the runs requested with `--record`. Use the CLI exit code in CI and upload SARIF with the required GitHub permissions. Follow the complete [CI example](https://github.com/zero-shelter/zero-shelter/blob/main/examples/github-action.yml) rather than copying an incomplete workflow fragment.

Use `--help` for all options, `--version` for the installed version, and `--no-color` for human text without ANSI color. See [[Troubleshooting]] for errors and [[Release]] for package verification.

## 한국어

Node.js 20 이상에서 지원하는 프로젝트로 이동한 뒤 `npx zero-shelter judge`를 실행합니다. 저장된 스캐너 보고서는 `--input <file>`로 지정하며 여러 번 사용할 수 있습니다.

종료 코드 `0`은 새 항목 없음, `1`은 검토할 새 항목 있음, `2`는 판정 불가입니다. 수용한 위험이 남아 있어도 `0`일 수 있고, 새 항목에 수정 버전이 없을 수도 있습니다. 결과를 해석하기 전에 스캐너 경고를 확인합니다.

직접 업그레이드 안내를 검토해 적용하거나 플러그인·hook으로 코딩 에이전트에 전달할 수 있습니다. 어느 방법이든 변경을 검토하고 `judge`를 다시 실행합니다. 간접 의존성의 버전을 강제하는 설정은 상위 패키지와의 호환성을 확인한 뒤 적용합니다.

baseline은 위험을 수용하기로 결정한 경우에만 기록합니다. `--update-baseline`은 취약점을 수정하지 않으며, 기존 기록을 정리할 때도 새 항목을 함께 수용할 수 있으므로 전체 변경을 검토해야 합니다. 필요한 사유·담당자·만료일도 확인합니다.

`--record`로 실행을 기록하고 `history`에서 비교합니다. HTML은 로컬에서 열어 보거나 공유할 수 있으며, CI는 종료 코드와 SARIF를 사용합니다. 자세한 옵션은 `--help`, 한국어 사용법은 [README](https://github.com/zero-shelter/zero-shelter/blob/main/README.ko.md)를 참고하세요.
