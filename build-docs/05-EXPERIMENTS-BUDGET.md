# Experiments, task admission and budget

Run the scripted acceptance slice before spending on model trials. Paid infrastructure can supply capacity; it does not establish evaluation validity.

## Pilot tasks

Working task source: [more-itertools/more-itertools](https://github.com/more-itertools/more-itertools), reported MIT license. [pilot-tasks.json](pilot-tasks.json) lists three source-reviewed candidates with full base/fix revisions. None has been run or admitted yet.

| Candidate | Behavior to qualify | Source review status |
| --- | --- | --- |
| TAL-PY-001 | `chunked_even` validates zero/negative chunk sizes without unintended source consumption | Upstream source and regression-test change read; runtime qualification pending |
| TAL-PY-002 | `replace` on empty input does not emit padding or call its predicate | Upstream source and regression-test change read; runtime qualification pending |
| TAL-PY-003 | A bounded backward slice of `peekable` does not consume an entire/infinite source | Upstream source and regression-test change read; runtime qualification pending |

These are engineering fixtures, not a representative benchmark or evidence of contamination-free reasoning. Public upstream fixes can be memorized. Derive held-out variants for the control suite and make only claims supported by the measured task population.

Admission process:

1. Build the pinned base from a source archive without reference-fix Git history.
2. Construct the trusted grading package from reviewed requirements and regression cases; allow only the task's registered source edits.
3. Run base, reference source-only patch and alternative valid patch in bounded environments. Record expected outcomes before the run.
4. Confirm stable outcomes, preserved regressions, dependency licenses and measured execution cost.
5. Freeze task/grader/image digests. A changed assertion, patch policy or environment creates a new task version.

Never mount this document, the candidate register, reference-fix history or the full Talvyr checkout into the agent workspace. They contain answer provenance intended for builders/reviewers.

## Experiment sequence

| Step | Purpose | Gate |
| --- | --- | --- |
| E0: scripted vertical slice | One task through job API, runner, grading and evidence | Known base/fix outcomes correct; no model cost |
| E1: integrity controls | Declared positive/negative cases and stale-worker recovery | Mandatory correctness and trust gates pass |
| E2: small live cost pilot | Verify the approved model adapter and actual token/cost records | Stop within a planned $2 pilot reservation; no unresolved charge ambiguity |
| E3: paired resource pilot | Measure sensitivity under the frozen protocol | Conditional on admitted tasks, E2 cost fit, hardware capacity and a frozen plan |
| E4: larger or second-model study | Test generalization beyond the pilot | P2-03, deferred |

E2 uses part of the first $25 API experiment allowance. It is not an extra allowance. Unused funds remain available to that experiment.

## Resource comparison

Initial configuration candidates, requiring qualification:

| Profile pair | CPU quota | Memory ceiling | Wall timeout | Interpretation |
| --- | --- | --- | --- | --- |
| CPU-low / CPU-high | 0.5 / 1.0 CPU | Same admitted value | Same admitted value | CPU-quota sensitivity on the observed host |
| RAM-low / RAM-high | Same admitted value | For example 512 / 1024 MiB | Same admitted value | Memory-ceiling sensitivity; swap policy must match |

These values are starting candidates, not measured capacity or guaranteed valid task budgets. Choose one comparison after preflight; do not change CPU, RAM and time together and attribute the result to one resource. A multi-variable comparison must be labelled a budget-profile comparison.

Distinguish limits, requests and guaranteed capacity. Local CPU quota caps use; it does not reserve exclusive CPU time. Record actual cgroup settings, consumption, throttling/OOM events, process limits, swap policy, wall durations, host load and runner/VM identity. Keep grading resources fixed while varying the execution resource under study, unless the grading budget is explicitly the independent variable.

## Pre-registered protocol

Before E3, freeze: question/hypothesis; predicted direction and rough magnitude; task IDs and sample count; source and image pins; model identifier and supported sampling settings; prompt/tool definitions; comparison variable; interleaved/randomized run order; timeout/retry/exclusion rules; scoring denominators; cost ceiling; analysis and stopping conditions.

A proposed small pilot is three admitted tasks, two resource settings and two samples: 12 planned trials. It is a sensitivity/feasibility pilot. It is not automatically powered to detect a small population effect. Repeated runs of one task are not new independent tasks.

Report paired outcomes and missing pairs, task-level differences, uncertainty where supportable and every failure class. Do not silently pick the best seed or retry only failures. Do not require statistical significance or a particular effect size for success. If sample size is inadequate, report descriptive results and the limitation.

Anthropic's February 2026 report concerns its own Terminal-Bench 2.0/GKE setup. Its reported six-percentage-point strict-to-uncapped difference is a research lead, not a target for these different tasks/model/host. Describe E3 as a scoped resource-sensitivity study, unless the original conditions and data are actually replicated.

Saved-submission regrading can be deterministic under a qualified grader. Fresh agent/model reruns may vary even with recorded seeds/settings. Keep these two meanings of reproducibility separate.

## First API experiment: $25 total

- Use only an approved provider/model whose current price and maximum request cost can be recorded before execution. Do not infer API credit from a Codex or Claude subscription login.
- Reserve estimated maximum input/output/tool-call cost before each call; enforce token/call/attempt limits and a cancellation deadline. Keep a planned $5 experiment buffer inside the $25 total.
- E2 has a maximum $2 reservation inside that allowance. Recalculate the remaining E3 allocation from the actual ledger before launch.
- Count all billed attempts and any grading-model calls; default grading is code-based. Unknown-priced requests are blocked. Retain reservations for requests with unresolved billing status.
- A model costing more than the remaining budget is a failed admission condition, not a reason to exceed the cap. Change the declared pilot before running, or obtain a new budget decision.

## Infrastructure: $25/month

Local development uses existing Docker Desktop. Its latest observed engine budget is approximately 3.74 GiB. Start with one worker and a profile that leaves space for Java, PostgreSQL, grading and overhead; measure that footprint.

Optional reference host: DigitalOcean bundled Basic Regular, 4 vCPUs/8 GiB, quoted at $0.07143/hour and $48/month for continuous allocation on 2026-12-29. A proposed 200 allocated hours costs approximately $14.29 for compute. The selected VM class is shared CPU and does not establish noise-free benchmarking.

| Envelope | Maximum planned allocation |
| --- | --- |
| Compute | $15/month; initially no more than 200 allocated hours at the cited rate |
| Tax, storage, retained resources and contingency | Remaining $10/month combined |
| Infrastructure total | $25/month |

Verify region, class, current price, tax and retained-resource charges before provisioning. Reduce hours or decline the plan if the full forecast exceeds the allowance. Provider alerts are notifications; do not treat them as a hard cap. Disposable bundled compute must be destroyed to stop allocation billing; power-off continues billing. Export needed evidence first, then account for separately retained disks/snapshots.

Public standard GitHub-hosted Ubuntu VM runners are documented as 4 CPUs/16 GB with free standard public-repository usage. Private repositories consume account allowances and then paid minutes; check the actual plan before scheduling. Public visibility and external publication remain separate decisions. CI is for acceptance reproduction; do not infer dedicated performance from the runner specifications.

No infrastructure has been provisioned and no paid API experiment has run.
