# Release

## 현재 패키지 상태

| 항목 | 현재 값 |
|---|---|
| name | `zero-shelter` |
| version | `0.0.1` |
| Node | `>=20` |
| binary | `zero-shelter` → `dist/bin.js` |
| package files | `dist`만 포함 |
| publish hook | `prepublishOnly`: build + test |
| npm registry | 2026-08-20 기준 미배포 |

## 배포 전 확인

```bash
npm ci
npm run typecheck
npm test
npm run build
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

## publish 이후 smoke test

```bash
npm publish --access public
npm view zero-shelter version
npx zero-shelter judge --help
echo '{"cwd":"."}' | npx zero-shelter hook
```

> 실제 `npm publish`는 되돌리기 어려운 외부 release 작업이므로 사람이 최종 결정합니다.

## CI 사용 예

1. `npm ci`와 `npm run build`가 통과하는지 확인합니다.
2. `npx zero-shelter judge --format sarif --output zero-shelter.sarif`를 실행합니다.
3. `github/codeql-action/upload-sarif@v3`로 Security 탭에 업로드합니다.
4. judge 결과가 failure이면 새 Finding으로 job을 실패시킵니다.

배포 전에는 README의 `npx` 예시가 실제 registry에서 동작하지 않는다는 점을 문서에 명시해야 합니다.
