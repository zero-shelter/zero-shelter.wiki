# Troubleshooting

## Installation

The package is published on npm. For a 404 error, check the package name, registry configuration, and network access. To inspect the installed version:

```sh
node --version
npx --yes zero-shelter@latest --version
```

Node.js 20 or later is required. An unsupported Node version exits with code `2` before a scanner starts.

## No scanner produced a report

Exit code `2` means the tool could not judge. Read the scanner notes to distinguish unsupported or missing project files, unreadable input, and scanner failures. Follow the project's package-manager setup; do not create an npm lockfile in a pnpm or yarn project to silence the error. Saved reports can be supplied with `--input`.

An unavailable optional osv-scanner does not prevent a judgement if another supported source produced a usable report. Scanner commands may return a nonzero exit code when vulnerabilities exist; that alone does not mean collection failed.

## No new findings

Exit code `0` means no new findings were reported. The scan may have found nothing, or its findings may already be accepted in the baseline. Read the accepted count and missing-source notes before interpreting the result.

`--update-baseline` records findings as accepted risks. It is not a repair command or an installation step. Use it only after reviewing that decision.

## Upgrade counts and indirect dependencies

Verified `clears N` counts depend on supported lockfile data. Commands and forced-version syntax follow the detected package manager. An indirect dependency or a parent version constraint can prevent a direct upgrade from reaching a vulnerable copy. Review the parent constraint and compatibility risk before applying an override or resolution.

After changing dependencies, run `judge` again. A finding that is no longer reported is not necessarily fixed: its source scanner may be missing.

## Baseline and output

- A missing baseline is a first run. Malformed or incompatible baseline data must not be treated as a clean result.
- `--baseline <file>` selects a different baseline.
- `--format json` provides machine-readable results; `--format sarif` supports GitHub Code Scanning.
- `--format html --lang ko --output report.html` writes a Korean HTML report.
- `--explain` shows score calculation. `--no-color` disables ANSI color in human text.
- `judge --record` records a run for `zero-shelter history`; history is not recorded automatically.

A hook that prints nothing may have no outstanding findings or may have encountered an error. It always exits `0`, so use `judge` to investigate. See [[Agent-Hook]].

## 한국어

설치 오류는 패키지 이름, npm 저장소 설정, 네트워크를 확인합니다. Node.js 20 이상이 필요하며 위 명령으로 버전을 확인할 수 있습니다.

종료 코드 `2`는 판정하지 못했다는 뜻입니다. 스캐너 안내에서 프로젝트 파일, 저장된 입력, 실행 오류 중 무엇이 원인인지 확인합니다. pnpm·yarn 프로젝트의 오류를 없애려고 npm lockfile을 만들지 않습니다. 저장된 보고서는 `--input`으로 읽을 수 있습니다.

종료 코드 `0`은 새 항목이 없다는 뜻입니다. 검사 결과가 없거나 이미 수용한 항목만 있을 수 있으므로 수용 건수와 누락된 스캐너도 확인합니다. `--update-baseline`은 위험을 수용했다고 기록하는 명령이며 취약점을 수정하지 않습니다.

업그레이드 안내와 강제 버전 설정은 감지한 패키지 관리자에 맞춥니다. 간접 의존성이나 상위 패키지의 버전 제약 때문에 취약한 복사본이 남을 수 있습니다. override·resolution은 호환성 위험을 검토한 뒤 적용하고, 변경 후 `judge`를 다시 실행합니다.

hook은 새로 전달할 항목이 없거나 오류가 발생하면 출력 없이 종료합니다. 항상 종료 코드 `0`을 사용하므로 문제를 조사할 때는 `judge`를 실행합니다.
