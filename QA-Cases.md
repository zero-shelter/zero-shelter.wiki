# QA Cases

This page is the reusable public case catalogue for the v1 judgment flow. Each case describes a sanitized input condition and its expected behavior. The matching automated test or dated QA report supplies execution evidence.

The repository's detailed QA baseline lives in [`docs/qa/`](https://github.com/zero-shelter/zero-shelter/tree/main/docs/qa). This Wiki catalogue is a reader-facing summary; its grouped IDs are Wiki references, while the repository case IDs remain canonical for implementation and CI evidence.

## Case fields

| Field | Meaning |
| --- | --- |
| ID | Stable identifier used by reports and issues. |
| Category | Base, complex, error, boundary, or consistency. |
| Purpose | Product risk that the case protects against. |
| Expected result | Observable behavior, not an implementation detail. |
| Automation | Whether a regression test should cover the case. |

## Base cases

| ID | Purpose | Expected result | Automation |
| --- | --- | --- | --- |
| BASE-01 | Run with a valid `npm audit` report only. | Findings are parsed, ranked, and reported without requiring another scanner. | Required |
| BASE-02 | Run with matching npm and OSV reports. | Shared aliases become one finding and preserve their source information. | Required |
| BASE-03 | Create and reapply a baseline. | Accepted findings are separated from new findings without changing their identity. | Required |
| BASE-04 | Render a normal result. | Text, JSON, SARIF, HTML, and hook output agree on the underlying judgment. | Required |
| BASE-05 | Disable human text color explicitly. | `--no-color` overrides `FORCE_COLOR` without changing findings, machine output, or exit code. | Required |

## Complex cases

| ID | Purpose | Expected result | Automation |
| --- | --- | --- | --- |
| COMPLEX-01 | Join an alias chain across several reports. | Every finding connected by a shared alias is represented once. | Required |
| COMPLEX-02 | Process a large, valid finding set. | The command completes without changing the result because of input volume. | Required |
| COMPLEX-03 | Compare direct and transitive dependencies with different fix information. | Rank reasons and remediation language remain accurate for each dependency type. | Required |
| COMPLEX-04 | Limit displayed findings with `--top`. | Display is limited without changing total counts, baseline state, or the underlying order. | Required |
| COMPLEX-05 | Open and copy an HTML report from disk. | Contrast remains readable, copy has a browser fallback, and the report stays self-contained. | Required |
| COMPLEX-06 | Check whether a direct upgrade reaches every installed copy. | `clears N` counts only reachable findings; blocked ranges are named and moved to `overrides` guidance. | Required |

## Error cases

| ID | Purpose | Expected result | Automation |
| --- | --- | --- | --- |
| ERROR-01 | `osv-scanner` is unavailable. | npm audit still runs and output states that OSV was skipped. | Required |
| ERROR-02 | A scanner exits unsuccessfully or produces no readable report. | The failure is visible and is not described as a clean scan. | Required |
| ERROR-03 | An input file is invalid JSON or an unrecognised report. | The command explains the input error without producing a judgment. | Required |
| ERROR-04 | The baseline is malformed or incompatible. | The command names the baseline problem and does not silently discard it. | Required |

## Boundary and consistency cases

| ID | Purpose | Expected result | Automation |
| --- | --- | --- | --- |
| BOUNDARY-01 | Two findings have the same score. | Their order is stable and independent of input order. | Required |
| BOUNDARY-02 | A report has no findings. | The result distinguishes an empty successful scan from an unreadable scan. | Required |
| BOUNDARY-03 | Run a read-only command. | `judge` without `--record` or `--update-baseline` does not write to the project. | Required |
| CONSISTENCY-01 | Equivalent reports arrive in a different order. | Fingerprints, merged findings, ordering, and baseline decisions match. | Required |
| CONSISTENCY-02 | A scanner source recorded by a baseline is missing later. | The report qualifies findings that are no longer reported when a contributing scanner is missing; it does not claim a confirmed fix. | Required |
| CONSISTENCY-03 | Documentation claims are checked against the CLI. | README commands, formats, and languages remain accepted by the current CLI. | Required |

## Case lifecycle

1. Add a case when a product risk is identified.
2. Record the execution outcome in a dated page under [[QA-Reports]].
3. If a defect is fixed and automation is feasible, add or update the matching product test.
4. Update this catalogue only when the reusable risk or expected behavior changes; do not add transient incident detail here.
