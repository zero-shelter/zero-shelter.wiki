# Release

Current versions are listed on [GitHub Releases](https://github.com/zero-shelter/zero-shelter/releases) and [npm](https://www.npmjs.com/package/zero-shelter). Earlier version numbers and check counts belong to the dated [[QA-Reports]], not this release checklist.

## Before publishing

Follow the product [governance](https://github.com/zero-shelter/zero-shelter/blob/main/GOVERNANCE.md) and [QA guide](https://github.com/zero-shelter/zero-shelter/blob/main/docs/qa/README.md). Confirm the candidate version, compatibility, release notes, translations, and contributor credits.

```sh
npm ci
npm run typecheck
npm test
npm run build
npm run qa
npm run qa:agent
npm pack --dry-run
```

Check the packaged CLI and hook, relevant failure cases, and package contents. Record the candidate commit and checks actually run. A historical QA report does not approve a new release.

The Owner approves the version and release. The repository's publish workflow uses GitHub Release and OIDC trusted publishing; do not publish from a laptop. This page does not authorize a release.

## After publishing

```sh
npm view zero-shelter version
npx --yes zero-shelter@latest --version
npx --yes zero-shelter@latest judge --help
```

Test the published package on a disposable project or saved synthetic report. Verify CLI exit codes, HTML output, SARIF, and the hook against the release checklist. Do not accept findings in a real project's baseline as part of a smoke test.

## 한국어

최신 버전은 GitHub Releases와 npm에서 확인합니다. 과거 버전과 검사 건수는 날짜가 있는 QA 보고서의 기록으로 유지합니다.

배포 후보의 버전, 호환성, 릴리스 설명, 번역과 기여자 표기를 확인한 뒤 위 검사를 실행합니다. 패키지에 포함된 CLI·hook과 관련 실패 사례도 확인하고, 실제 검사한 커밋과 결과를 기록합니다. 과거 QA 보고서로 새 배포의 검증을 대신하지 않습니다.

버전과 배포는 Owner가 승인합니다. GitHub Release와 OIDC를 사용하는 저장소 배포 절차를 따르며, 노트북에서 직접 발행하지 않습니다. 배포 후에는 임시 프로젝트나 합성 보고서로 설치된 패키지를 확인합니다. 확인을 위해 실제 프로젝트의 위험을 수용하거나 baseline을 변경하지 않습니다.
