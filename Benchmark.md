# Benchmark

## Saved measurements (2026-08-07)

The following measurements use four external repositories pinned to specific commits. The scanner reports are saved in the source repository.

| Repository | raw reports | after judge | reduction | cross-source joins |
|---|---:|---:|---:|---:|
| juice-shop | 155 | 82 | 47% | 73 |
| NodeGoat | 360 | 173 | 52% | 187 |
| dvna | 106 | 51 | 52% | 55 |
| hackathon-starter | 24 | 11 | 54% | 13 |

| Item | Value |
|---|---|
| capture date | 2026-08-07 |
| npm | 11.4.2 |
| osv-scanner | 2.5.0 |
| measurement scope | fewer reports, not better accuracy |
| ground truth | none yet |

## Reproducing

```bash
npm ci
npm run build
node bench/evaluate.mjs
```

After dependency installation and building, the evaluation command reads saved `bench/captures/` without network access or an installed scanner.

## What these numbers say

- Where two sources report the same advisory under different GHSA, CVE or OSV names, that overlap can be folded together.
- Cutting raw reports by 47–54% means there is less to read before you decide anything.
- It does not mean the findings that survive are more accurate.

These captures measure report consolidation. Ranking accuracy requires independent ground-truth labels. See the [benchmark guide](https://github.com/zero-shelter/zero-shelter/blob/main/bench/README.md) for the current protocol.

## Labelling protocol

1. Two labellers each copy the template and record `real`, `noise`, `dup` independently.
2. Labelling is done against the raw sources, without seeing what judge merged and ranked.
3. Both results get committed, then disagreements are settled in a discussion that stays on the record.
4. The final file is kept together with Cohen's κ.

The ranking code was written before the labels existed. Once labels exist, changing a weight means recording the label that justified the change.

<details>
<summary>한국어</summary>

# Benchmark

## 저장된 측정 결과 (2026-08-07)

외부 저장소 4개의 특정 커밋에서 실행한 스캐너 보고서를 저장했습니다. 아래 수치는 그 자료에서 측정한 결과입니다.

| 저장소 | raw reports | judge 후 | 감소율 | cross-source joins |
|---|---:|---:|---:|---:|
| juice-shop | 155 | 82 | 47% | 73 |
| NodeGoat | 360 | 173 | 52% | 187 |
| dvna | 106 | 51 | 52% | 55 |
| hackathon-starter | 24 | 11 | 54% | 13 |

| 항목 | 값 |
|---|---|
| capture 시점 | 2026-08-07 |
| npm | 11.4.2 |
| osv-scanner | 2.5.0 |
| 현재 주장 | 보고량 감소, 정확도 아님 |
| ground truth | 아직 없음 |

## 재현

```bash
npm ci
npm run build
node bench/evaluate.mjs
```

재현 명령은 저장된 `bench/captures/`를 읽습니다. 의존성 설치와 빌드를 마친 뒤에는 스캐너나 네트워크 없이 비교를 실행할 수 있습니다.

## 이 숫자가 말하는 것

- 두 source가 서로 다른 GHSA·CVE·OSV 이름으로 같은 advisory를 보고하는 양을 합칠 수 있습니다.
- 보고 건수가 47~54% 줄었다는 것은 해당 자료에서 중복 보고를 합친 결과입니다.
- 남은 Finding이 실제로 더 정확하다는 뜻은 아닙니다.

이 자료는 보고서 병합 결과를 측정합니다. 순위의 정확도를 평가하려면 독립적으로 작성한 정답 라벨이 필요합니다. 최신 절차는 저장소의 벤치마크 안내를 따릅니다.

## 라벨링 프로토콜

1. 두 명의 labeller가 각자 template을 복사해 독립적으로 `real`, `noise`, `dup`을 기록합니다.
2. judge의 병합·랭킹 결과를 보지 않고 raw source 기준으로 라벨링합니다.
3. 두 결과를 commit한 뒤 disagreement를 기록된 논의로 해결합니다.
4. 최종 파일과 Cohen's κ를 함께 보관합니다.

랭킹 코드는 라벨보다 먼저 만들어졌습니다. 라벨이 생긴 뒤 weight를 바꿀 때는 근거가 된 라벨을 함께 기록해야 합니다.

</details>
