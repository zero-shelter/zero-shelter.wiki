# 기여 가이드

## 개발 환경

| 항목 | 기준 |
|---|---|
| Node.js | 20 이상 |
| 추가 서비스 | 없음 |
| API key | 필요 없음 |
| 외부 scanner | `osv-scanner`는 선택 |

```bash
git clone https://github.com/zero-shelter/zero-shelter.git
cd zero-shelter
npm ci
npm test
```

## 로컬 검증 명령

| 명령 | 목적 |
|---|---|
| `npm test` | Vitest 테스트 실행 |
| `npm run typecheck` | TypeScript 타입 검사 |
| `npm run build` | `dist/` 빌드 |
| `npm run judge` | 빌드된 CLI로 현재 프로젝트 검사 |
| `npm run third-party` | 서드파티 문서 생성 |
| `npm pack --dry-run` | npm package 포함 파일 확인 |

현재 `main`에서 로컬 확인된 결과는 테스트 97개, typecheck, build 모두 통과입니다.

## 리뷰 기준

> 변경을 깨뜨리는 입력을 말하지 못한 리뷰어는 승인하지 않습니다.

리뷰에서는 단순히 코드 줄 수나 코멘트 수보다, 변경을 깨뜨릴 입력을 직접 구성했는지를 확인합니다.

| 불변식 | 리뷰에서 볼 점 |
|---|---|
| 실행 중 LLM 없음 | 결과가 입력과 규칙만으로 결정되는가 |
| 자체 네트워크 호출 없음 | 도구가 scanner 외부에 임의 요청을 추가하지 않는가 |
| 정수 점수 | OS별 반올림 차이가 없는가 |
| 단일 정규화 경로 | fingerprint 대상이 `normalize.ts`를 통과하는가 |
| deterministic output | 입력 순서가 바뀌어도 결과가 같은가 |

## CI

CI는 Ubuntu·macOS·Windows matrix에서 typecheck와 test를 실행합니다. 별도 job은 `THIRD_PARTY.md`와 `THIRD_PARTY.ko.md`가 package.json과 어긋나지 않는지 확인합니다.

## 언어와 커밋

- 코드·주석·기본 문서·issue·PR은 영어를 기준으로 합니다.
- 한국어 README와 번역 문서는 영어 주장과 함께 갱신합니다.
- 커밋 메시지는 무엇을 했는지보다 왜 했는지를 설명합니다.

보안 취약점은 공개 issue가 아니라 [조직 SECURITY 정책](https://github.com/zero-shelter/.github/blob/main/SECURITY.md)을 따릅니다.
