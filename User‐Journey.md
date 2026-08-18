# 사용자 설치와 사용 흐름

## 전체 흐름

```mermaid
flowchart TD
    A[Node.js 20 이상 준비] --> B[Zero Shelter 설치]
    B --> C[첫 번째 judge 실행]
    C --> D[스캐너 결과 수집]
    D --> E[취약점 병합·우선순위 계산]
    E --> F[결과 확인]
    F --> G{기존 취약점인가?}
    G -->|처음 발견| H[수정하거나 baseline에 기록]
    G -->|이미 승인됨| I[결과에서 제외]
    H --> J[다음 실행]
    I --> J
    J --> K[새 취약점만 CI에서 검사]
```

## 설치 방식

| 상황 | 사용 방법 |
|---|---|
| 배포된 패키지 사용 | `npx zero-shelter judge` |
| 프로젝트에 개발 의존성으로 설치 | `npm install --save-dev zero-shelter` |
| 소스 저장소에서 개발 | `npm ci && npm run build && npm run judge` |

> `npx zero-shelter judge`는 npm 배포와 패키징 검증이 완료된 이후의 사용자 흐름입니다.

## 첫 실행

```bash
npx zero-shelter judge
```

| 단계 | 동작 |
|---|---|
| 1 | `npm audit --json` 실행 |
| 2 | `osv-scanner`가 설치되어 있으면 추가 실행 |
| 3 | 결과를 공통 Finding 형식으로 변환 |
| 4 | 같은 취약점의 alias를 병합 |
| 5 | 심각도와 수정 가능 여부로 순위 계산 |
| 6 | 우선적으로 수정할 항목 출력 |
| 7 | 새 취약점이 있으면 exit code `1` 반환 |

## 첫 실행 결과 예시

```text
fix these 5 now

critical  minimist   GHSA-XXXX-XXXX-XXXX  → 1.2.3
high      lodash     CVE-2024-XXXXX       → 4.17.21

13 reported → 13 after merge → 5 to fix
```

## 기존 취약점 승인

```bash
npx zero-shelter judge --update-baseline
```

현재 취약점을 `.zero-shelter/baseline.json`에 기록합니다.

## 두 번째 실행

```bash
npx zero-shelter judge
```

| 결과 | 의미 |
|---|---|
| `nothing new to fix` | 새로운 취약점 없음 |
| exit code `0` | CI 통과 |
| 새로운 Finding 출력 | 새 취약점 발생 |
| exit code `1` | CI 실패 |

## CI 연동

```yaml
- run: npx zero-shelter judge --format sarif --output zero-shelter.sarif

- uses: github/codeql-action/upload-sarif@...
  with:
    sarif_file: zero-shelter.sarif
```

| 출력 형식 | 목적 |
|---|---|
| text | 사람이 터미널에서 확인 |
| JSON | 다른 프로그램이나 AI Agent에서 처리 |
| SARIF | GitHub Code Scanning 업로드 |