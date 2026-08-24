# 개발 일정과 PR 흐름

> 2026-08-24 기준 관련 PR은 모두 merge되어 `main`에 반영되어 있습니다.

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
| 패키징 | #34 | npm publish 가능한 package 구조 | merge 완료 |
| 한·영 문서 | #35 | README.ko와 README 주장 정정 | merge 완료 |
| 설치 UX | #42~#44 | version, no-scan exit 2, Node 20 오류 안내 | merge 완료 |
| Agent 배포 | #45 | Claude Code plugin과 5개 skill | merge 완료 |
| 조치·출력 | #48~#52, #62~#63, #70 | 조치 명령, SARIF, HTML, history, 용어 설명 | merge 완료 |
| scanner·release | #55~#60 | pnpm audit, 병합 보강, install QA, OIDC publish | merge 완료 |
| Agent·운영 | #67~#71 | fix/ci/baseline skill, AGENTS, workspace prompt | merge 완료 |
| 품질·접근성 | #72~#75 | 한국어 문장, release 0.0.5, contrast, truncation | merge 완료 |
| 기여 거버넌스 | #38 | contributor/Owner 규칙, Issue·PR template | merge 완료 |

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
| #34 | 패키징 | npm publish 가능한 package 구조 |
| #35 | 한·영 문서 | README와 한국어 안내 최신화 |
| #42~#44 | 설치 UX | version, no-scan exit 2, Node 20 지원 안내 |
| #45 | Agent 배포 | Claude Code plugin 설치 경로와 5개 skill |
| #48~#52 | 조치·출력 | 실행 명령, SARIF 조치, `--top` 계약 |
| #55~#60 | scanner·release | pnpm audit, install QA, OIDC publish |
| #62~#63 | 사용자 리포트 | HTML report와 실행 history |
| #67~#71 | Agent·운영 | fix/ci/baseline skill, AGENTS, workspace prompt |
| #72~#75 | 품질·접근성 | 한국어 문장, 0.0.5, contrast, truncation |
| #38 | 기여 거버넌스 | contributor/Owner 규칙과 Issue·PR template |

## 현재 main의 실행 기준

```bash
npm ci
npm run build
npm test
npm run typecheck
npm run judge
npm run qa
```

| 확인 항목 | 최신 확인 결과 |
|---|---|
| 테스트 | 21개 파일, 197개 통과 |
| typecheck | 통과 |
| build | 통과 |
| package QA | Linux·Windows tarball 설치 QA 14/14 |
| npm registry | `zero-shelter@0.0.5` latest |
| release | GitHub Release + npm OIDC publish |

## 출품 일정

| 일정 | 목표 | 상태 판단 기준 |
|---|---|---|
| 8/20 | 판정 코어와 시연 흐름 확정 | 현재 main에 judge·hook 포함 |
| 8/26 | 결과보고서 작성 및 제출 준비 | benchmark 수치와 한계 명시 |
| 8/27 | 결과보고서 마감 | 라벨링 계획과 release 상태 구분 |
| 8/27 ~ 9/3 | 저장소와 제품 기능 보강 | 라벨·registry smoke test·문서 최신화 |
| 9/18 ~ 10/9 | 1차 합격팀 멘토링 | 멘토링 및 제품 보강 |
| 10/12 ~ 10/28 | 기능 테스트 | OS별 CI와 사용자 흐름 확인 |
| 11/4 | 발표 | 감소량과 정확도 주장을 분리 |
| 12/4 | 시상식 | — |

## 아직 남은 제품 작업

| 작업 | 이유 |
|---|---|
| benchmark ground truth 라벨링 | 감소량과 정확도를 구분하려면 필요 |
| registry smoke test 반복 | 각 release 후 `npx --yes zero-shelter@latest` 검증 |
| Node version matrix | 현재 CI는 OS matrix 중심이므로 Node 20/22 차이 확인 필요 |
