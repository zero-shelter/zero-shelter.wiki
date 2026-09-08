# Architecture

The repository's [architecture guide](https://github.com/zero-shelter/zero-shelter/blob/main/docs/architecture.md) describes the current implementation and extension points. This page summarizes the data flow.

```mermaid
flowchart LR
    CLI[CLI: arguments and files] --> Input[Scanner execution or saved reports]
    Input --> Parse[Parse and normalize findings]
    Parse --> Merge[Merge matching advisories]
    Merge --> Rank[Apply ranking weights]
    Rank --> Baseline[Compare with baseline]
    Baseline --> Output[Text, JSON, SARIF, HTML, hook]
    Lockfile[Installed versions and package manager] --> Output
    Baseline --> History[Optional recorded history]
```

## Responsibilities

| Area | Files | Responsibility |
|---|---|---|
| Entry | `bin.ts`, `cli.ts` | Parse options, coordinate files and scanner execution, select output and exit code. |
| Collection | `scan.ts` | Run supported audit commands and optional osv-scanner; record findings, sources, and skipped-scanner notes. |
| Ingest | `ingest/npm-audit.ts`, `ingest/osv.ts` | Parse supported report formats into `ScaFinding`. |
| Identity | `finding.ts`, `normalize.ts`, `fingerprint.ts` | Define findings, normalize identifiers, and calculate fingerprints. |
| Judgement | `merge.ts`, `triage.ts`, `baseline.ts`, `judge.ts` | Merge matching advisories, calculate integer scores, and apply baseline decisions. |
| Upgrade context | `lockfile.ts`, `version-range.ts`, `package-manager.ts` | Describe installed versions and dependent ranges; select manager-specific commands and forced-version syntax. |
| Presentation | `report.ts`, `sarif.ts`, `html.ts`, `actions.ts`, `messages.ts` | Produce reports and remediation guidance from the judgement. |
| History | `history.ts`, `cli.ts` | Serialize and compare requested runs in `.zero-shelter/history.jsonl`. |
| Agent integration | `hook.ts` | Format findings as editor context. Errors and empty context exit quietly with code `0`. |
| Distribution | `package.json`, `skills/`, `.claude-plugin/` | Describe the CLI package and agent plugin. |

## Data and compatibility

Parsed `ScaFinding` entries become `MergedFinding` and then `RankedFinding` entries. `JudgeResult` carries the report data; `InstalledVersions` supplies lockfile context and `Change` describes recorded-run comparisons.

All formats use the same judgement. Presentation must not change ranking, fingerprints, merge decisions, or baseline semantics. Equivalent inputs must preserve deterministic ordering. Inspect the [stability contract](https://github.com/zero-shelter/zero-shelter/blob/main/docs/STABILITY.md) before changing public formats or commands.

Saved reports use repeatable `--input`. Human output supports `--no-color`; HTML supports the languages listed by `--help`. `judge --record` enables history, and `history --json` provides machine-readable history.

Upgrade syntax follows the detected package manager: npm uses `npm i` and `overrides`, pnpm uses `pnpm add` and `pnpm.overrides`, and yarn uses `yarn add` and `resolutions`. Copy-level verification depends on supported npm lockfile data. A proposed upgrade is not proof that the vulnerable path is reachable or that a rerun will report no findings.

## 한국어

최신 구현과 확장 방법은 저장소의 아키텍처 안내를 따릅니다. CLI가 옵션·파일·스캐너 실행을 조정하고, 파서가 보고서를 공통 형식으로 변환합니다. 식별자가 일치하는 결과를 합친 뒤 정수 가중치로 순위를 계산하고 baseline의 위험 수용 결정과 비교합니다.

터미널·JSON·SARIF·HTML·hook은 같은 판정 결과를 사용합니다. 출력 과정에서 순위, 지문, 병합 판단이나 baseline 의미를 바꾸지 않습니다. 공개 형식이나 명령을 변경하기 전에는 안정성 문서를 확인합니다.

저장된 보고서는 `--input`, 실행 기록은 `judge --record`와 `history`를 사용합니다. 업그레이드 명령과 강제 버전 설정은 패키지 관리자에 맞춥니다. 설치된 복사본의 버전 검증은 지원하는 npm lockfile 정보에 의존하며, 취약한 코드의 실행 가능성을 판정하지는 않습니다.
