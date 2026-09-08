# Quality Gates

This page defines the public quality criteria for the `zero-shelter` v1 judgment flow. It defines what must be true before a release decision; it does not claim that every gate currently passes.

## Scope

The gates apply to dependency findings collected from `npm audit`, `pnpm audit`,
stored scanner reports, and, when it is available, `osv-scanner`.

They cover the path from scanner input through normalization, alias merging,
ranking, baseline application, and text, JSON, SARIF, HTML, and hook output.

The repository's detailed baseline is [`docs/qa/README.md`](https://github.com/zero-shelter/zero-shelter/blob/main/docs/qa/README.md); this Wiki page summarizes those requirements.

They do not measure SAST, secret scanning, prompt-intent rules, or model accuracy. Ranking is rule-based. A claim about ranking accuracy requires the independent ground-truth labeling process described in [[Benchmark]].

## Required gates

| Gate | Requirement | Evidence |
| --- | --- | --- |
| Determinism | Equivalent inputs always produce the same fingerprints, merged findings, ordering, and baseline decision. | Automated tests and a dated QA report. |
| Safe merging | Findings are merged only when their package, ecosystem, and advisory aliases justify it. A suspected duplicate must not hide a finding. | Merge cases, including alias chains and non-matches. |
| Scan clarity | A missing, unreadable, or failed scanner run is not presented as a clean result. | Error and partial-scan cases. |
| Baseline integrity | A damaged or incompatible baseline fails clearly; an omitted scanner source cannot be described as a resolved finding. | Baseline and source-coverage cases. |
| Output consistency | Text, JSON, SARIF, HTML, and hook output describe the same judgment without silently changing counts, rank, or action. | Cross-format cases. |
| Actionability | A finding shown as `fix now` explains its rank and does not promise an unsafe or unreachable remediation. `clears N` reflects the npm lockfile when available, and blocked ranges receive `overrides` guidance. | Direct, transitive, workspace, and lockfile reachability cases. |
| Human presentation control | `--no-color` overrides `FORCE_COLOR` for human text without changing JSON, SARIF, file output, findings, or exit codes. | `test/no-color.test.ts` and the CLI case catalogue. |
| Regression protection | Every fixed defect that can be automated has a regression test. | Linked test or fixture. |

## Release decision

A release candidate may pass this quality gate only when:

- all planned P0 and P1 cases have been executed and re-verified after a fix;
- no unresolved P0 or P1 finding remains;
- deferred P2 or P3 work has an owner, rationale, and follow-up location;
- known limitations and untested scope are stated in the latest QA report; and
- the release checks in [[Release]] pass.

## Case and report records

[[QA-Cases]] lists the reusable public cases. [[QA-Reports]] records the scope and outcome of each dated inspection.

The public records use synthetic or sanitized inputs. They must not contain secrets, private repositories, undisclosed vulnerabilities, raw scanner output, or personal data.
