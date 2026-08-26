# Benchmark

## What is measured today

We pinned four repositories we did not write ourselves to specific commits and froze the scanner captures.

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
| claim as of today | fewer reports, not better accuracy |
| ground truth | none yet |

## Reproducing

```bash
npm ci
npm run build
node bench/evaluate.mjs
```

This only reads the frozen `bench/captures/`, so reproducing it needs neither network access nor an installed scanner.

## What these numbers say

- Where two sources report the same advisory under different GHSA, CVE or OSV names, that overlap can be folded together.
- Cutting raw reports by 47–54% means there is less to read before you decide anything.
- It does not mean the findings that survive are more accurate.

> The honest claim we can make in public stops at **shows you less**. Claiming **shows you the right things** would take independent ground-truth labels.

## Labelling protocol

1. Two labellers each copy the template and record `real`, `noise`, `dup` independently.
2. Labelling is done against the raw sources, without seeing what judge merged and ranked.
3. Both results get committed, then disagreements are settled in a discussion that stays on the record.
4. The final file is kept together with Cohen's κ.

The ranking code was written before the labels existed. Once labels exist, changing a weight means recording the label that justified the change.

<details>
<summary>한국어</summary>

# Benchmark

## 현재 측정값

도구가 직접 작성하지 않은 외부 저장소 4개를 특정 commit에 고정하고 scanner capture를 동결했습니다.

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

동결된 `bench/captures/`만 읽으므로 재현 명령에는 네트워크와 scanner 설치가 필요하지 않습니다.

## 이 숫자가 말하는 것

- 두 source가 서로 다른 GHSA·CVE·OSV 이름으로 같은 advisory를 보고하는 양을 합칠 수 있습니다.
- raw report를 47~54% 줄였다는 것은 확인할 항목의 부피가 줄었다는 뜻입니다.
- 남은 Finding이 실제로 더 정확하다는 뜻은 아닙니다.

> 현재 공개 가능한 정직한 주장은 **적게 보여준다**까지입니다. **맞게 보여준다**를 주장하려면 독립적인 정답 라벨이 필요합니다.

## 라벨링 프로토콜

1. 두 명의 labeller가 각자 template을 복사해 독립적으로 `real`, `noise`, `dup`을 기록합니다.
2. judge의 병합·랭킹 결과를 보지 않고 raw source 기준으로 라벨링합니다.
3. 두 결과를 commit한 뒤 disagreement를 기록된 논의로 해결합니다.
4. 최종 파일과 Cohen's κ를 함께 보관합니다.

랭킹 코드는 라벨보다 먼저 만들어졌습니다. 라벨이 생긴 뒤 weight를 바꿀 때는 근거가 된 라벨을 함께 기록해야 합니다.

</details>
