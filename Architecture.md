# 전체 아키텍처

## 전체 구조

```mermaid
flowchart LR
    U[사용자 또는 CI] --> E[Entry<br/>bin.ts · cli.ts]
    E --> S[Acquisition<br/>scan.ts]
    S --> I[Ingest<br/>npm audit · osv-scanner]
    I --> V[공통 Finding<br/>normalize · fingerprint]
    V --> J[Judgment<br/>merge · rank · baseline]
    J --> P[Presentation<br/>text · JSON · SARIF]
    P --> U
```

## 레이어별 역할

| 레이어 | 주요 파일 | 역할 | 외부 I/O |
|---|---|---|---|
| Entry | `bin.ts`, `cli.ts` | 명령어·옵션·exit code 처리 | 있음 |
| Acquisition | `scan.ts` | 외부 scanner 실행 | 있음 |
| Ingest | `ingest/*.ts` | scanner JSON을 해석 | 없음 |
| Vocabulary | `finding.ts`, `normalize.ts`, `fingerprint.ts` | 공통 형식·identity 생성 | 없음 |
| Judgment | `merge.ts`, `triage.ts`, `baseline.ts`, `judge.ts` | 병합·랭킹·기존 결과 제외 | 없음 |
| Presentation | `report.ts`, `sarif.ts` | text·JSON·SARIF 출력 | 없음 |

## 실행 시퀀스

```mermaid
sequenceDiagram
    actor U as 사용자
    participant C as CLI
    participant N as npm audit
    participant O as osv-scanner
    participant J as Judgment
    participant B as Baseline
    participant R as Report

    U->>C: zero-shelter judge
    C->>N: npm audit --json
    N-->>C: audit 결과
    opt osv-scanner 설치 시
        C->>O: scanner 실행
        O-->>C: OSV 결과
    end
    C->>J: Finding 목록 전달
    J->>J: alias 병합·우선순위 계산
    J->>B: baseline 확인
    B-->>J: 신규·기존 구분
    J->>R: 최종 결과 전달
    R-->>U: 수정 항목과 exit code
```

## 핵심 설계 원칙

| 원칙 | 의미 |
|---|---|
| 단방향 데이터 흐름 | 결과가 이전 레이어로 되돌아가지 않음 |
| Judgment는 순수 함수 | 시간·랜덤·네트워크에 의존하지 않음 |
| 모든 identity는 정규화 | 같은 취약점의 지문 분산 방지 |
| 입력과 판정 분리 | scanner 추가 시 판정 로직 변경 최소화 |
| 출력 형식 분리 | text·JSON·SARIF가 같은 결과를 표현 |

## 현재 v1 범위

```text
npm audit + osv-scanner
    ↓
Finding 변환 → 중복 병합 → 우선순위 계산
    ↓
baseline → Text / JSON / SARIF
```

## v1 이후 예정

| 후속 영역 | 추가될 위치 |
|---|---|
| Secret 탐지 | 새로운 Ingest 계층 |
| SAST | SARIF Ingest 계층 |
| 프롬프트 훅 | Entry 또는 Hook 계층 |
| 한국어 위험 요청 탐지 | Intent Rule 계층 |
| 개발 환경 점검 | Environment Scanner 계층 |