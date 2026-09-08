# zero-shelter

zero-shelter combines dependency scanner reports, ranks findings using documented rules, and compares them with accepted risks recorded in a baseline. Read the result in a terminal or HTML report, use it in CI, or pass it to a coding agent.

```sh
npx zero-shelter judge
```

Requires Node.js 20 or later and supported project files or a saved scanner report. A single supported report provides ranking, available upgrade guidance, and baseline comparison. Additional sources can provide matching identifiers or evidence that one scanner did not supply.

See the [installation guide](https://github.com/zero-shelter/zero-shelter#install), [current releases](https://github.com/zero-shelter/zero-shelter/releases), and [source repository](https://github.com/zero-shelter/zero-shelter). The repository documents current behavior; this Wiki provides navigation and dated development records.

## Guides

- [[User‐Journey]]: direct use, CI, and coding agents.
- [[Troubleshooting]]: installation, scanner errors, and result interpretation.
- [[Agent-Hook]]: editor integration and its limits.
- [[Architecture]]: implementation layers and data flow.
- [[Benchmark]]: saved scanner reports and measurement limits.
- [[Contributing]]: development and review requirements.
- [[Release]]: release preparation and verification.

## Development records

- [[Development‐Flow]]: earlier implementation sequence and decisions.
- [[QA-Reports]]: inspections identified by date and commit.
- [[Quality-Gates]] and [[QA-Cases]]: verification criteria.

The existing QA reports describe their named versions and commits. Their test counts and release status are historical, not a statement about today's build.

## Scope

The current tool covers dependency findings. It does not inspect application code, secrets, container images, or infrastructure. It runs without a runtime LLM or network requests of its own; invoked scanners have their own network behavior. Passing a run or accepting a finding does not prove a project is secure.

## 한국어

의존성 스캐너의 결과를 합치고 문서에 명시한 규칙으로 순위를 계산합니다. 수용한 위험을 기록한 baseline과 현재 결과를 비교하며, 터미널·HTML 보고서·CI·코딩 에이전트에서 사용할 수 있습니다.

Node.js 20 이상과 지원하는 프로젝트 파일 또는 저장된 스캐너 보고서가 필요합니다. 스캐너가 하나여도 순위, 가능한 업그레이드 안내, baseline 비교를 제공합니다. 스캐너를 추가하면 다른 식별자나 수정 버전 등의 정보를 얻을 수 있습니다.

[한국어 README](https://github.com/zero-shelter/zero-shelter/blob/main/README.ko.md)에서 설치와 사용 방법을 확인하세요. 최신 동작은 저장소 문서를 따릅니다. Wiki의 QA 보고서와 개발 기록은 해당 날짜·버전의 기록으로 읽어야 합니다.

현재 검사 범위는 의존성입니다. 새 항목이 없거나 위험을 수용했다고 프로젝트 전체가 안전하다는 뜻은 아닙니다.
