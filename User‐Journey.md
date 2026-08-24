# 사용자 설치와 사용 흐름

> 2026-08-24 기준: package `0.0.5` preview가 npm registry에 publish되어 있습니다.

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
| npm package 바로 사용 | `npx zero-shelter judge` | 현재 사용 가능 (`0.0.5`) |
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
| `--baseline <file>` | baseline 경로 변경 |
| `--cwd <dir>` | 검사할 프로젝트 경로 변경 |

별도 command로는 `version`, `history [--json] [--last <n>]`, `hook`을 제공합니다.

## 기록·HTML report

```bash
npx zero-shelter judge --record
npx zero-shelter history --last 5
npx zero-shelter judge --format html --lang ko --output report.html
```

`history`는 요청한 실행만 JSONL로 기록합니다. HTML report는 네트워크나 별도
빌드 없이 열 수 있고, 조치 명령·에이전트 prompt·점수 근거·baseline/history
상태를 한 파일에 담습니다.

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
