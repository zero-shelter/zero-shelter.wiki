# Troubleshooting

## `npx zero-shelter judge`가 404인 경우

현재 `zero-shelter@0.0.5`는 npm registry에 publish되어 있습니다. 404가 발생하면
package 이름·registry 설정·네트워크를 먼저 확인합니다.

소스 저장소에서는 다음을 사용합니다.

```bash
npm ci
npm run build
npm run judge
```

npm package를 확인하려면 다음을 사용합니다.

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

## Hook이 아무것도 출력하지 않는 경우

baseline에 승인된 Finding만 있거나, 오류를 조용히 삼킨 경우입니다. hook은 prompt를 막지 않고 항상 exit code `0`으로 끝나는 설계입니다. 상세 동작은 [[Agent-Hook]]을 참고합니다.

실행 사이의 변화가 필요하면 `judge --record`를 먼저 실행한 뒤
`zero-shelter history`를 사용합니다. history는 자동으로 기록되지 않습니다.
