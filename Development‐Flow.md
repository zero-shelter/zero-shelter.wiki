# 개발 일정과 PR 흐름

> 2026-08-20 기준 관련 PR은 모두 merge되어 `main`에 반영되어 있습니다.

## 개발 흐름

```mermaid
flowchart LR
    A[기반 main] --> B[#23<br/>입력 계층]
    B --> C[#26·#33<br/>judge 파이프라인]
    C --> D[#28<br/>SARIF·pnpm·scan 테스트]
    D --> E[#30<br/>외부 benchmark]
    C --> F[#31<br/>agent hook]
    C --> G[#34<br/>배포 가능한 패키지]
    A --> H[#24·#27·#35<br/>문서와 기여 안내]
```

| 단계 | 관련 PR | 주요 결과 | 현재 상태 |
|---|---|---|---|
| 입력 | #23 | npm audit 결과를 공통 Finding으로 변환 | merge 완료 |
| 판정 | #26, #33 | 인입→병합→랭킹→baseline→출력 | merge 완료 |
| CI 완성도 | #28 | SARIF·pnpm 입력·scan 테스트 | merge 완료 |
| 아키텍처 | #27 | 레이어·시퀀스 다이어그램 | merge 완료 |
| 검증 | #30 | 외부 저장소 4개 캡처와 측정 | merge 완료 |
| Agent 연동 | #31 | judge 결과를 agent context로 전달 | merge 완료 |
| 기여 문서 | #24 | CONTRIBUTING·영문 문서 | merge 완료 |
| 패키징 | #34 | `0.0.1` 배포 가능한 package 구조 | merge 완료 |
| 한·영 문서 | #35 | README.ko와 README 주장 정정 | merge 완료 |

## PR 목록

| PR | 성격 | 사용자에게 주는 의미 |
|---:|---|---|
| #23 | npm audit 인입 | scanner 결과를 제품 형식으로 변환 |
| #26 | judge 파이프라인 | 실제 취약점 판정 가능 |
| #33 | v1 파이프라인 main 승격 | 핵심 기능을 main에서 사용 가능 |
| #27 | 아키텍처 문서 | 레이어와 확장 위치 확인 |
| #28 | 완성도 보강 | SARIF·pnpm 입력·scan 테스트 |
| #30 | benchmark | 외부 저장소에서 감소율 측정 |
| #31 | agent hook | 코딩 에이전트에 미해결 Finding 전달 |
| #24 | 기여 문서 | 개발·리뷰 규칙 확인 |
| #34 | 패키징 | npm publish 전 검증 가능한 구조 |
| #35 | 한·영 문서 | README와 한국어 안내 최신화 |

## 현재 main의 실행 기준

```bash
npm ci
npm run build
npm test
npm run typecheck
npm run judge
```

| 확인 항목 | 최신 확인 결과 |
|---|---|
| 테스트 | 97개 통과 |
| typecheck | 통과 |
| build | 통과 |
| npm registry | `zero-shelter` 미배포 |

## 출품 일정

| 일정 | 목표 | 상태 판단 기준 |
|---|---|---|
| 8/20 | 판정 코어와 시연 흐름 확정 | 현재 main에 judge·hook 포함 |
| 8/26 | 결과보고서 작성 및 제출 준비 | benchmark 수치와 한계 명시 |
| 8/27 | 결과보고서 마감 | 라벨링 계획과 release 상태 구분 |
| 8/27 ~ 9/3 | 저장소와 제품 기능 보강 | scan edge case·라벨·npm publish 검토 |
| 10/12 ~ 10/28 | 기능 테스트 | OS별 CI와 사용자 흐름 확인 |
| 11/4 | 발표 | 감소량과 정확도 주장을 분리 |
| 12/4 | 시상식 | — |

## 아직 남은 제품 작업

| 작업 | 이유 |
|---|---|
| benchmark ground truth 라벨링 | 감소량과 정확도를 구분하려면 필요 |
| `scan.ts` edge case 테스트 | scanner 미설치·non-zero·Windows 경로 보강 |
| npm publish | 현재 package는 배포 준비 상태지만 registry에는 없음 |
| release smoke test | publish 후 `npx zero-shelter judge` 검증 필요 |
