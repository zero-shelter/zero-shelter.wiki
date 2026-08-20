# Zero Shelter

AI 개발 중 발생하는 수많은 보안 경고를 분석해
**지금 고쳐야 할 항목만 골라주는 로컬 보안 도구**입니다.

> 아래 내용은 2026-08-20 기준 `main`을 반영합니다.

| 원칙 | 설명 |
|---|---|
| Local-first | 분석 결과를 외부로 보내지 않음 |
| Deterministic | 같은 입력에는 항상 같은 결과 |
| No LLM at runtime | 실행 중 LLM을 사용하지 않음 |
| Noise reduction | 수많은 경고를 우선순위가 있는 목록으로 축소 |

## 현재 상태

| 영역 | 현재 상태 |
|---|---|
| `main` | judge 파이프라인·baseline·SARIF·agent hook·benchmark·패키지 메타데이터 포함 |
| 입력 | `npm audit` 항상 실행, `osv-scanner` 선택 실행, pnpm/npm 6/yarn v1 계열 advisories 형식 지원 |
| 테스트 | 로컬 확인 기준 6개 파일, 97개 테스트 통과 |
| CI | Ubuntu·macOS·Windows 테스트와 서드파티 문서 freshness 검사 |
| 패키지 | `0.0.1` 배포 준비 완료. 2026-08-20 기준 npm registry에는 아직 미배포 |
| benchmark | 외부 저장소 4개 캡처, 47~54% 보고량 감소. 정답 라벨은 아직 없음 |

## 기능이 완성되는 과정

```text
스캐너 결과 → 정규화 → 취약점 병합 → 우선순위 계산 → baseline
    ├→ Text / JSON / SARIF
    └→ Agent Hook context
```

| 단계 | 관련 PR | 추가되는 기능 | 현재 상태 |
|---|---|---|---|
| 입력 | #23 | npm audit 결과를 공통 Finding으로 변환 | main 반영 |
| 판정 코어 | #26, #33 | 병합·랭킹·baseline·judge CLI | main 반영 |
| CI 완성도 | #28 | SARIF·pnpm 입력·scan 테스트 | main 반영 |
| 구조 문서 | #27 | 레이어·실행 시퀀스 문서 | main 반영 |
| 검증 | #30 | 외부 benchmark와 라벨링 프로토콜 | 캡처 반영, 라벨 대기 |
| Agent 연동 | #31 | `zero-shelter hook` context 주입 | main 반영 |
| 기여 문서 | #24 | CONTRIBUTING·영문 문서 | main 반영 |
| 패키징 | #34 | `bin`, `files`, `prepublishOnly` 정리 | 배포 준비 완료 |
| 한·영 문서 | #35 | README.ko와 README 주장 정정 | main 반영 |

## 현재 main에서 사용할 수 있는 것

| 상황 | 사용 방법 |
|---|---|
| 저장소를 clone한 개발자 | `npm ci && npm run build && npm run judge` |
| 이미 빌드된 소스 | `npm run judge` |
| 패키지 배포 이후 사용자 | `npx zero-shelter judge` |
| 코딩 에이전트 hook | `npx zero-shelter hook` |

> `npx zero-shelter judge`는 패키지가 npm에 publish된 이후의 사용자 명령입니다. 현재는 소스 저장소 실행을 기준으로 확인합니다.

## 상세 문서

- [[Development‐Flow]] — 개발 일정과 merge된 PR 흐름
- [[User‐Journey]] — 설치·첫 실행·baseline·CI·hook
- [[Architecture]] — 전체 레이어와 실행 시퀀스
- [[Agent-Hook]] — 코딩 에이전트 context 연동
- [[Benchmark]] — 외부 저장소 측정과 라벨링
- [[Contributing]] — 개발 환경과 리뷰 규칙
- [[Troubleshooting]] — 실행 오류와 해결 방법
- [[Release]] — 패키징·배포 체크리스트

## 현재 v1 범위

| 포함 | 이후 확장 |
|---|---|
| npm audit | SAST |
| osv-scanner | Secret 탐지 |
| pnpm/npm 6/yarn v1 advisories 입력 | 추가 scanner 계층 |
| 의존성 중복 제거 | 프롬프트 intent rule |
| 우선순위 판단 | 개발 환경 점검 |
| baseline ratchet | 라벨 기반 정확도 측정 |
| text·JSON·SARIF 출력 | npm publish와 release |
| Agent Hook context | — |

> 모든 PR이 사용자 기능을 직접 추가하는 것은 아닙니다. 일부 PR은 내부 기반, 문서, 테스트, benchmark, 패키징을 추가합니다.
