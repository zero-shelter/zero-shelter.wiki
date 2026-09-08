# Contributing

Follow the repository's [contribution guide](https://github.com/zero-shelter/zero-shelter/blob/main/CONTRIBUTING.md), [governance rules](https://github.com/zero-shelter/zero-shelter/blob/main/GOVERNANCE.md), and [agent instructions](https://github.com/zero-shelter/zero-shelter/blob/main/AGENTS.md). These are the canonical requirements; this page is a starting point.

## Development environment

Node.js 20 or later is required. From a source checkout:

```sh
git clone https://github.com/zero-shelter/zero-shelter.git
cd zero-shelter
npm ci
npm test
npm run typecheck
npm run build
```

Use `npm run qa` for package installation checks and `npm run qa:agent` for hook, skill, and HTML prompt changes. Inspect `npm pack --dry-run` for package changes. Documentation-only work needs fact and link verification and `git diff --check`.

## Review

Link the Issue and required specification, explain the change, and record the relevant checks and failure cases. A reviewer must describe a failing input or explain the cases tried. Keep automated checks, agent review, and human approval distinct. The Maintainer and Owner approval requirements remain those in the governance guide.

English is canonical. Update the Korean documentation alongside changes to user-visible behavior. Use the repository's English commit format and preserve contributor attribution.

Report vulnerabilities through the [security policy](https://github.com/zero-shelter/.github/blob/main/SECURITY.md), without posting undisclosed details publicly.

## 한국어

기여 절차와 승인 요건은 [기여 안내](https://github.com/zero-shelter/zero-shelter/blob/main/CONTRIBUTING.ko.md), [운영 규칙](https://github.com/zero-shelter/zero-shelter/blob/main/GOVERNANCE.ko.md), [에이전트 지침](https://github.com/zero-shelter/zero-shelter/blob/main/AGENTS.ko.md)을 따릅니다.

Node.js 20 이상에서 위 명령으로 개발 환경과 기본 검사를 실행합니다. 패키지 변경에는 설치 검사와 패키지 내용 확인이, hook·스킬·HTML 프롬프트 변경에는 에이전트 연동 검사가 필요합니다. 문서만 변경한 경우에는 사실·링크와 공백 오류를 확인합니다.

관련 이슈와 필요한 명세를 연결하고 변경 내용, 실행한 검사, 실패 가능성이 있는 입력을 설명합니다. 자동 검사나 에이전트 검토를 사람의 승인으로 표시하지 않습니다. 사용자에게 보이는 동작이 달라지면 영어 정본과 한국어 문서를 함께 갱신합니다.
