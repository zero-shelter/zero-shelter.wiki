# Architecture

## Overall structure

```mermaid
flowchart LR
    U[User or CI] --> E[Entry<br/>bin.ts · cli.ts]
    E --> A[Acquisition<br/>scan.ts]
    E --> L[Reachability<br/>lockfile.ts · version-range.ts]
    A --> I[Ingest<br/>npm audit · osv-scanner]
    I --> V[Vocabulary<br/>finding · normalize · fingerprint]
    V --> J[Judgment<br/>merge · triage · baseline]
    L --> J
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

## What each layer does

| Layer | Main files | Role | External I/O |
|---|---|---|---|
| Entry | `bin.ts`, `cli.ts` | command, argv, exit code, file reads and writes | yes |
| Acquisition | `scan.ts` | runs npm/pnpm audit and osv-scanner as subprocesses | yes |
| Ingest | `ingest/npm-audit.ts`, `ingest/osv.ts` | turns each scanner's JSON into `ScaFinding` | no |
| Vocabulary | `finding.ts`, `normalize.ts`, `fingerprint.ts` | the shared contract for aliases, normalization and identity | no |
| Judgment | `merge.ts`, `triage.ts`, `baseline.ts`, `judge.ts` | merge, score, apply the baseline | no |
| Reachability | `lockfile.ts`, `version-range.ts` | checks whether a published fix reaches every copy in an npm lockfile | lockfile read by Entry |
| Package manager | `package-manager.ts` | selects the detected manager's install command, override key, and clears-count promise | lockfile read |
| Presentation | `report.ts`, `sarif.ts`, `html.ts`, `actions.ts`, `messages.ts` | text, JSON, explain, SARIF, HTML, action prompts | no |
| Run history | `history.ts`, `cli.ts` | records and compares only the runs you ask for, in `.zero-shelter/history.jsonl` | the file itself is Entry's job |
| Agent integration | `hook.ts` | turns the verdict and its action commands into `UserPromptSubmit` context | no |
| Package/plugin | `package.json`, `skills/`, `.claude-plugin/` | publishing the CLI and the agent presentation skill | release workflow |

## Run sequence

```mermaid
sequenceDiagram
    autonumber
    actor U as User or agent
    participant C as cli.ts
    participant B as baseline.ts
    participant L as lockfile.ts / version-range.ts
    participant S as scan.ts
    participant I as ingest/*
    participant J as judge.ts
    participant M as merge.ts
    participant T as triage.ts
    participant R as report/sarif/html/hook

    U->>C: run judge or hook
    C->>B: read baseline
    Note over B: missing is a normal first run<br/>a corrupt file is an error
    C->>L: read package-lock.json when available
    L-->>C: installed copies and dependent ranges
    C->>S: collect({ cwd })
    S->>S: npm/pnpm audit --json
    S->>S: osv-scanner (when on PATH)
    S->>I: hand over scanner JSON
    I-->>S: ScaFinding[]
    S-->>C: findings + skipped notes
    C->>J: judge(findings, baseline, installed)
    J->>M: merge on alias
    M-->>J: MergedFinding[]
    J->>T: integer scoring
    T-->>J: RankedFinding[]
    J->>B: apply baseline
    B-->>J: separate new from accepted
    J-->>C: JudgeResult
    alt judge
        C->>R: render text/JSON/SARIF/HTML
        opt --record
            C->>C: write history JSONL
        end
        R-->>U: output, exit 1 if anything is new
    else hook
        C->>R: render agent context
        R-->>U: JSON context, or a quiet exit 0
    end
```

## How the data changes shape

| Type | Created in | What it is |
|---|---|---|
| raw JSON string | `scan.ts` | the text the scanner printed |
| `ScaFinding` | `ingest/*` | one advisory plus where it came from |
| `MergedFinding` | `merge.ts` | findings that share an alias, folded together |
| `RankedFinding` | `triage.ts` | a finding carrying its score and the reasoning behind it |
| `JudgeResult` | `judge.ts` | everything a report needs |
| `Change` | `history.ts` | what moved between two recorded runs |
| `InstalledVersions` | `lockfile.ts` | installed copies and dependent requirements used for action reachability |

## Supported input and output

| Area | What is supported |
|---|---|
| Live scans | npm/pnpm audit, osv-scanner optional |
| Saved input | `--input`, repeatable; the format is detected from the contents |
| Lockfile context | npm `package-lock.json` when present; otherwise action advice falls back to name-level certainty |
| Remediation dialect | npm `npm i` / `overrides`, pnpm `pnpm add` / `pnpm.overrides`, yarn `yarn add` / `resolutions` |
| Older audit formats | pnpm/npm 6 `advisories`; yarn v1 goes through the osv-scanner path |
| Output | text, JSON, `--explain`, SARIF, HTML; human text supports `--no-color` |
| History | `judge --record`, `history [--json] [--last <n>]` |
| Agent | `UserPromptSubmit` context inside `hookSpecificOutput` |

## Design principles

| Principle | What it means |
|---|---|
| One-way data flow | a result never travels back to an earlier layer |
| Judgment is a pure function | no clock, no randomness, no network |
| Integer scores only | the ranking cannot differ between operating systems |
| Every identity is normalized | one vulnerability does not split into several fingerprints |
| Input separate from judgment | adding a scanner barely touches the judgment code |
| Output formats separate | one `JudgeResult` becomes text, JSON, SARIF, HTML or hook context |
| Reachability before promises | `clears N` is shown only when the npm lockfile supports the upgrade; otherwise `overrides` explains the blocker |
| The hook neither blocks nor fails | a dev session should not stop because of security output |

## Where v1 currently stops

```text
npm audit + osv-scanner
    ↓
ScaFinding → alias merge → integer ranking
    ↓
baseline ratchet → lockfile range check for remediation
    ├→ text / JSON / SARIF / HTML
    ├→ history JSONL
    └→ agent context hook
```

| Later extension | Why |
|---|---|
| Secret detection | gitleaks and trufflehog look at the same ground, so their output is worth merging |
| SAST SARIF input | the goal is one sorted list, not more duplicate merging |
| prompt intent rule | a separate judgment that sits outside what the hook does today |
| Accuracy labelling | ground truth for the benchmark, and a check on false merges |

<details>
<summary>한국어</summary>

# 전체 아키텍처

## 전체 구조

```mermaid
flowchart LR
    U[사용자 또는 CI] --> E[Entry<br/>bin.ts · cli.ts]
    E --> A[Acquisition<br/>scan.ts]
    E --> L[Reachability<br/>lockfile.ts · version-range.ts]
    A --> I[Ingest<br/>npm audit · osv-scanner]
    I --> V[Vocabulary<br/>finding · normalize · fingerprint]
    V --> J[Judgment<br/>merge · triage · baseline]
    L --> J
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
| Acquisition | `scan.ts` | npm/pnpm audit·osv-scanner subprocess 실행 | 있음 |
| Ingest | `ingest/npm-audit.ts`, `ingest/osv.ts` | scanner별 JSON을 `ScaFinding`으로 변환 | 없음 |
| Vocabulary | `finding.ts`, `normalize.ts`, `fingerprint.ts` | alias·정규화·identity 공통 계약 | 없음 |
| Judgment | `merge.ts`, `triage.ts`, `baseline.ts`, `judge.ts` | 병합·점수·baseline 적용 | 없음 |
| Reachability | `lockfile.ts`, `version-range.ts` | npm lockfile에서 published fix가 모든 copy에 도달하는지 확인 | Entry가 lockfile 읽음 |
| Package manager | `package-manager.ts` | 감지한 manager의 설치 명령·override key·clears count 약속 선택 | lockfile 읽음 |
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
    participant L as lockfile.ts / version-range.ts
    participant S as scan.ts
    participant I as ingest/*
    participant J as judge.ts
    participant M as merge.ts
    participant T as triage.ts
    participant R as report/sarif/html/hook

    U->>C: judge 또는 hook 실행
    C->>B: baseline 읽기
    Note over B: 없음은 정상적인 첫 실행<br/>손상된 파일은 오류
    C->>L: package-lock.json이 있으면 읽기
    L-->>C: 설치된 copy와 dependent range
    C->>S: collect({ cwd })
    S->>S: npm/pnpm audit --json
    S->>S: osv-scanner (PATH에 있을 때)
    S->>I: scanner JSON 전달
    I-->>S: ScaFinding[]
    S-->>C: findings + skipped notes
    C->>J: judge(findings, baseline, installed)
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
| `InstalledVersions` | `lockfile.ts` | 조치 도달성 확인에 쓰는 설치 copy·dependent 요구사항 |

## 지원 입력과 출력

| 구분 | 지원 내용 |
|---|---|
| 입력 실행 | npm/pnpm audit, osv-scanner 선택 |
| 저장된 입력 | `--input` 반복, 내용으로 형식 감지 |
| Lockfile context | npm `package-lock.json`이 있으면 사용. 없으면 조치 안내는 이름 수준의 확실성으로 돌아감 |
| Remediation dialect | npm `npm i` / `overrides`, pnpm `pnpm add` / `pnpm.overrides`, yarn `yarn add` / `resolutions` |
| 오래된 audit 형식 | pnpm/npm 6 `advisories`; yarn v1은 osv-scanner 경로 |
| 출력 | text·JSON·`--explain`·SARIF·HTML; human text는 `--no-color` 지원 |
| 기록 | `judge --record`, `history [--json] [--last <n>]` |
| Agent | `hookSpecificOutput`의 `UserPromptSubmit` context |

## 설계 원칙

| 원칙 | 의미 |
|---|---|
| 단방향 데이터 흐름 | 결과가 이전 레이어로 되돌아가지 않음 |
| Judgment는 순수 함수 | 시간·랜덤·네트워크에 의존하지 않음 |
| 정수 점수만 사용 | OS별 순위 차이를 방지 |
| 모든 identity는 정규화 | 같은 취약점이 여러 지문으로 갈라지지 않음 |
| 입력과 판정 분리 | scanner를 추가해도 판정 로직은 거의 손대지 않음 |
| 출력 형식 분리 | 같은 `JudgeResult`를 text·JSON·SARIF·HTML·hook으로 표현 |
| 약속 전 도달성 확인 | npm lockfile이 업그레이드를 지지할 때만 `clears N`을 표시하고, 아니면 blocker와 `overrides`를 안내 |
| hook은 비차단·비실패 | 개발 세션을 보안 출력 때문에 중단하지 않음 |

## 현재 v1 경계

```text
npm audit + osv-scanner
    ↓
ScaFinding → alias merge → integer ranking
    ↓
baseline ratchet → remediation을 위한 lockfile range 확인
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

</details>
