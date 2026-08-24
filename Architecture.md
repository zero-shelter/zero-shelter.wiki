# 전체 아키텍처

## 전체 구조

```mermaid
flowchart LR
    U[사용자 또는 CI] --> E[Entry<br/>bin.ts · cli.ts]
    E --> A[Acquisition<br/>scan.ts]
    A --> I[Ingest<br/>npm audit · osv-scanner]
    I --> V[Vocabulary<br/>finding · normalize · fingerprint]
    V --> J[Judgment<br/>merge · triage · baseline]
    J --> R[Report<br/>text · JSON · explain]
    J --> S[SARIF<br/>sarif.ts]
    J --> Ht[HTML<br/>html.ts · en/ko]
    J --> Hs[History<br/>history.ts · JSONL]
    J --> H[Agent Context<br/>hook.ts]
    R --> U
    S --> U
    Ht --> U
    Hs --> U
    H --> U
```

## 레이어별 역할

| 레이어 | 주요 파일 | 역할 | 외부 I/O |
|---|---|---|---|
| Entry | `bin.ts`, `cli.ts` | command·argv·exit code·파일 입출력 조정 | 있음 |
| Acquisition | `scan.ts` | npm audit·osv-scanner subprocess 실행 | 있음 |
| Ingest | `ingest/npm-audit.ts`, `ingest/osv.ts` | scanner별 JSON을 `ScaFinding`으로 변환 | 없음 |
| Vocabulary | `finding.ts`, `normalize.ts`, `fingerprint.ts` | alias·정규화·identity 공통 계약 | 없음 |
| Judgment | `merge.ts`, `triage.ts`, `baseline.ts`, `judge.ts` | 병합·점수·baseline 적용 | 없음 |
| Presentation | `report.ts`, `sarif.ts`, `html.ts`, `actions.ts`, `messages.ts` | text·JSON·explain·SARIF·HTML·조치 prompt 출력 | 없음 |
| Run history | `history.ts`, `cli.ts` | 요청한 실행만 `.zero-shelter/history.jsonl`에 기록·비교 | 파일은 Entry가 담당 |
| Agent integration | `hook.ts` | 판단 결과와 조치 명령을 `UserPromptSubmit` context로 변환 | 없음 |
| Package/plugin | `package.json`, `skills/`, `.claude-plugin/` | CLI publish와 Agent presentation skill 배포 | release workflow |

## 실행 시퀀스

```mermaid
sequenceDiagram
    autonumber
    actor U as 사용자 또는 Agent
    participant C as cli.ts
    participant B as baseline.ts
    participant S as scan.ts
    participant I as ingest/*
    participant J as judge.ts
    participant M as merge.ts
    participant T as triage.ts
    participant R as report/sarif/html/hook

    U->>C: judge 또는 hook 실행
    C->>B: baseline 읽기
    Note over B: 없음은 정상적인 첫 실행<br/>손상된 파일은 오류
    C->>S: collect({ cwd })
    S->>S: npm/pnpm audit --json
    S->>S: osv-scanner (PATH에 있을 때)
    S->>I: scanner JSON 전달
    I-->>S: ScaFinding[]
    S-->>C: findings + skipped notes
    C->>J: judge(findings, baseline)
    J->>M: alias 기준 병합
    M-->>J: MergedFinding[]
    J->>T: 정수 점수 계산
    T-->>J: RankedFinding[]
    J->>B: baseline 적용
    B-->>J: 신규·승인 결과 구분
    J-->>C: JudgeResult
    alt judge
        C->>R: text·JSON·SARIF·HTML 렌더링
        opt --record
            C->>C: history JSONL 기록
        end
        R-->>U: 출력 + 신규 시 exit 1
    else hook
        C->>R: agent context 렌더링
        R-->>U: JSON context 또는 조용한 exit 0
    end
```

## 데이터가 변하는 모양

| 타입 | 생성 위치 | 의미 |
|---|---|---|
| raw JSON string | `scan.ts` | scanner가 출력한 원본 텍스트 |
| `ScaFinding` | `ingest/*` | 하나의 advisory와 source 정보 |
| `MergedFinding` | `merge.ts` | 공유 alias를 합친 결과 |
| `RankedFinding` | `triage.ts` | 점수와 판단 근거가 붙은 결과 |
| `JudgeResult` | `judge.ts` | report가 필요한 최종 데이터 |
| `Change` | `history.ts` | 기록된 실행 사이의 변화 |

## 지원 입력과 출력

| 구분 | 지원 내용 |
|---|---|
| 입력 실행 | npm/pnpm audit, osv-scanner 선택 |
| 저장된 입력 | `--input` 반복, 내용으로 형식 감지 |
| 오래된 audit 형식 | pnpm/npm 6 `advisories`; yarn v1은 osv-scanner 경로 |
| 출력 | text·JSON·`--explain`·SARIF·HTML |
| 기록 | `judge --record`, `history [--json] [--last <n>]` |
| Agent | `hookSpecificOutput`의 `UserPromptSubmit` context |

## 핵심 설계 원칙

| 원칙 | 의미 |
|---|---|
| 단방향 데이터 흐름 | 결과가 이전 레이어로 되돌아가지 않음 |
| Judgment는 순수 함수 | 시간·랜덤·네트워크에 의존하지 않음 |
| 정수 점수만 사용 | OS별 순위 차이를 방지 |
| 모든 identity는 정규화 | 같은 취약점의 지문 분산 방지 |
| 입력과 판정 분리 | scanner 추가 시 판정 로직 변경 최소화 |
| 출력 형식 분리 | 같은 `JudgeResult`를 text·JSON·SARIF·HTML·hook으로 표현 |
| hook은 비차단·비실패 | 개발 세션을 보안 출력 때문에 중단하지 않음 |

## 현재 v1 경계

```text
npm audit + osv-scanner
    ↓
ScaFinding → alias merge → integer ranking
    ↓
baseline ratchet
    ├→ text / JSON / SARIF / HTML
    ├→ history JSONL
    └→ agent context hook
```

| 이후 확장 | 이유 |
|---|---|
| Secret 탐지 | gitleaks·trufflehog처럼 같은 영역을 보는 source 병합 |
| SAST SARIF 입력 | 중복 병합보다 하나의 정렬된 목록으로 확장 |
| prompt intent rule | 현재 hook 범위를 넘는 별도 판단 |
| 정확도 라벨링 | benchmark의 정답과 false merge 검증 |
