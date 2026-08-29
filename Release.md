# Release

## Package state

| Field | Value |
|---|---|
| name | `zero-shelter` |
| version | `0.0.7` |
| Node | `>=20` |
| binary | `zero-shelter` → `dist/bin.js` |
| package files | `dist` only |
| publish hook | `prepublishOnly`: build + test |
| npm registry | published; `npm view zero-shelter version` gives the current one |
| publish path | GitHub Release → Actions OIDC trusted publishing |
| npm token | not used (no `NPM_TOKEN`) |
| remediation | lockfile/range-aware `clears`; blocked upgrades move to `overrides` guidance |

## Before publishing

```bash
npm ci
npm run typecheck
npm test
npm run build
npm run qa
npm run qa:agent
npm pack --dry-run
```

| Check | Passes when |
|---|---|
| tests | the whole suite passes |
| typecheck | no errors |
| build | `dist/` is produced |
| package contents | only the `dist/` needed to run is included |
| CLI | `node dist/bin.js --help` works |
| hook | it reads JSON on stdin and exits 0 even on error |
| package QA | all 14 install/first-run checks pass against the installed tarball |
| agent QA | all 18 hook, skill, prompt, and plugin checks pass |

## Smoke test after publishing

```bash
npm view zero-shelter version
npx --yes zero-shelter@latest --version
npx --yes zero-shelter@latest judge --help
echo '{"cwd":"."}' | npx --yes zero-shelter@latest hook
npx --yes zero-shelter@latest judge --format html --output report.html
npx --yes zero-shelter@latest judge --no-color
```

The Owner signs off on the version bump and on creating the GitHub Release. Once a
Release is published, `.github/workflows/publish.yml` ships the package over OIDC.
Nobody runs `npm publish` from a laptop.

## Using it in CI

1. Check that `npm ci` and `npm run build` pass.
2. Run `npx zero-shelter judge --format sarif --output zero-shelter.sarif`.
3. Upload it to the Security tab with `github/codeql-action/upload-sarif@v3`.
4. If judge comes back as failure, fail the job on the new Findings.

The `npx` examples in the README assume a package that already works from the
registry. After each release, check the `npx --yes zero-shelter@latest` smoke test
result and update only the version and release state on the Wiki.

<details>
<summary>한국어</summary>

# Release

## 현재 패키지 상태

| 항목 | 현재 값 |
|---|---|
| name | `zero-shelter` |
| version | `0.0.7` |
| Node | `>=20` |
| binary | `zero-shelter` → `dist/bin.js` |
| package files | `dist`만 포함 |
| publish hook | `prepublishOnly`: build + test |
| npm registry | publish 완료. 현재 버전은 `npm view zero-shelter version` |
| publish 방식 | GitHub Release → Actions OIDC trusted publishing |
| npm token | 사용하지 않음 (`NPM_TOKEN` 없음) |
| 조치 판별 | lockfile/range 기반 `clears`; 도달할 수 없는 업그레이드는 `overrides` 안내 |

## 배포 전 확인

```bash
npm ci
npm run typecheck
npm test
npm run build
npm run qa
npm run qa:agent
npm pack --dry-run
```

| 확인 | 통과 기준 |
|---|---|
| 테스트 | 전체 test 통과 |
| typecheck | 오류 없음 |
| build | `dist/` 생성 |
| package contents | 실행에 필요한 `dist/`만 포함 |
| CLI | `node dist/bin.js --help` 동작 |
| hook | JSON stdin을 받고 오류 시 exit 0 |
| package QA | tarball 설치 후 14개 install/first-run check 통과 |
| agent QA | hook·skill·prompt·plugin 검사 18개 통과 |

## publish 이후 smoke test

```bash
npm view zero-shelter version
npx --yes zero-shelter@latest --version
npx --yes zero-shelter@latest judge --help
echo '{"cwd":"."}' | npx --yes zero-shelter@latest hook
npx --yes zero-shelter@latest judge --format html --output report.html
npx --yes zero-shelter@latest judge --no-color
```

버전 변경과 GitHub Release 생성은 Owner가 최종 확인합니다. Release가 publish되면
`.github/workflows/publish.yml`이 OIDC로 package를 배포합니다. 개발자 노트북에서
`npm publish`를 직접 실행하지 않습니다.

## CI 사용 예

1. `npm ci`와 `npm run build`가 통과하는지 확인합니다.
2. `npx zero-shelter judge --format sarif --output zero-shelter.sarif`를 실행합니다.
3. `github/codeql-action/upload-sarif@v3`로 Security 탭에 업로드합니다.
4. judge 결과가 failure이면 새 Finding으로 job을 실패시킵니다.

현재 README의 `npx` 예시는 registry에서 동작하는 package를 기준으로 합니다. 각
release 후에는 `npx --yes zero-shelter@latest` smoke test 결과를 확인하고, Wiki의
버전·release 상태만 갱신합니다.

</details>
