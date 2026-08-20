# 사용자 설치와 사용 흐름

> 2026-08-20 기준: package `0.0.1`은 배포 준비 상태지만 npm registry에는 아직 없습니다.

## 전체 흐름

```mermaid
flowchart TD
    A[Node.js 20 이상] --> B[저장소 clone]
    B --> C[npm ci]
    C --> D[npm run build]
    D --> E[npm run judge]
    E --> F[Finding 병합·랭킹]
    F --> G{기존 baseline인가?}
    G -->|신규| H[수정하고 exit 1]
    G -->|기존| I[결과에서 제외]
    H --> J[baseline 갱신 또는 CI 확인]
    I --> J
    J --> K[package publish 후 npx 사용]
```

## 설치·실행 방식

| 상황 | 사용 방법 | 현재 상태 |
|---|---|---|
| 저장소에서 바로 사용 | `npm ci && npm run build && npm run judge` | 현재 권장 |
| 빌드된 소스 직접 실행 | `node dist/bin.js judge` | build 이후 가능 |
| package 배포 전 패키징 확인 | `npm pack --dry-run` | release 점검용 |
| npm 배포 이후 사용자 | `npx zero-shelter judge` | publish 이후 |
| 프로젝트 devDependency 설치 | `npm install --save-dev zero-shelter` | publish 이후 |

## 첫 실행

```bash
npm ci
npm run build
npm run judge
```

| 단계 | 동작 |
|---|---|
| 1 | `npm audit --json`은 항상 실행 |
| 2 | `osv-scanner`가 PATH에 있으면 추가 실행 |
| 3 | scanner 결과를 공통 Finding으로 변환 |
| 4 | 공유 advisory alias를 기준으로 병합 |
| 5 | 정수 점수로 우선순위 계산 |
| 6 | `text`, `json`, `sarif` 중 선택한 형식으로 출력 |
| 7 | 신규 Finding이 있으면 exit code `1` |

## 입력 형식과 scanner 동작

| 입력 | 동작 |
|---|---|
| npm audit 최신 JSON | 기본 입력으로 항상 실행 |
| osv-scanner JSON | 설치되어 있을 때만 실행 |
| pnpm/npm 6/yarn v1 계열 `advisories` JSON | `--input`으로 읽고 변환 |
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
# 또는 package publish 이후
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
| `--format text\|json\|sarif` | 출력 형식 선택 |
| `--json` | JSON 출력 shorthand |
| `--output <file>` | stdout 대신 파일에 기록 |
| `--explain` | 점수와 판단 근거 표시 |
| `--top <n>` | 최대 n개만 출력 |
| `--baseline <file>` | baseline 경로 변경 |
| `--cwd <dir>` | 검사할 프로젝트 경로 변경 |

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
echo '{"cwd":"/path/to/project"}' | node dist/bin.js hook
```

package publish 이후에는 `npx zero-shelter hook`을 사용할 수 있습니다. hook은 현재 Finding을 context로 추가하지만 prompt를 막거나 실패시키지 않습니다.

- [[Agent-Hook]] — 설정 예시와 동작 범위
- [[Troubleshooting]] — 실행 오류와 해결 방법
