# Troubleshooting

## `npx zero-shelter judge`가 404인 경우

현재 package는 `0.0.1` 배포 준비 상태지만 npm registry에는 아직 없습니다.

소스 저장소에서는 다음을 사용합니다.

```bash
npm ci
npm run build
npm run judge
```

npm publish 이후에만 다음 흐름을 사용합니다.

```bash
npx zero-shelter judge
```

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
| 점수 원인 확인 | `--explain` |

SARIF 업로드 job에는 `security-events: write` permission이 필요합니다.

## Hook이 아무것도 출력하지 않는 경우

baseline에 승인된 Finding만 있거나, 오류를 조용히 삼킨 경우입니다. hook은 prompt를 막지 않고 항상 exit code `0`으로 끝나는 설계입니다. 상세 동작은 [[Agent-Hook]]을 참고합니다.
