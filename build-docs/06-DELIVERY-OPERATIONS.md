# Delivery and operations

Plan for 200 team hours over ten weeks. Use the optional final two weeks as a 40-hour buffer for defects, independent reproduction and an admitted research pilot. Testing and cross-review are included in these hours.

## Delivery sequence

| Weeks | Team hours | Deliverable | Exit gate |
| --- | --- | --- | --- |
| 1-2 | 40 | Runtime preflight, admitted first task, versioned schemas, one scripted job through Java/Python | Base fails, reference fix passes, result and provenance persist |
| 3-4 | 40 | Transactional job intake/outbox, lease generations, attempts, cancellation | Duplicate-submit and stale-worker/crash checks pass against PostgreSQL |
| 5-6 | 40 | Grader worker boundary, permissions, egress and control suite | Positive and negative cases pass their declared expectations; failures cannot alter the plan |
| 7-8 | 40 | Evidence export/regrading, CI, health, restore/cleanup and dependency checks | Clean scripted acceptance and restore exercise pass |
| 9-10 | 40 | Independent handoff, fixes, fair baseline report, final runbook; cost pilot only if gates/time permit | Required P0/P1 and P2 release artifacts have evidence; unrun research is labelled |
| 11-12, if available | 40 | Resolve remaining defects and execute the frozen resource pilot if admitted | Update evidence; do not add unrelated product scope |

Role A leads Java/state/runtime work; Role B leads Python/task/grader/evidence work. Both review contracts and run a check capable of disproving the other's change. If the first two-week slice cannot pass, revise the task/adapter or schedule before expanding the suite.

## Planned command interface

These are interface requirements, not commands that currently run:

| Planned command | Required behavior |
| --- | --- |
| `talvyr doctor` | Report supported runtime/policies and refuse unsupported profiles |
| `talvyr verify --suite smoke --mode scripted` | Run the model-free acceptance suite and export a run ID/result |
| `talvyr status <job-id>` | Show state, attempts, public outcome and reason |
| `talvyr cancel <job-id>` | Request cancellation and report cleanup completion/failure |
| `talvyr explain <job-id>` | Explain the verdict using public evidence without revealing private assertions |
| `talvyr export <run-id>` | Produce a redacted, versioned reviewer bundle |
| `talvyr regrade <bundle>` | Recompute a saved submission's verdict with the pinned grader, without a model call |
| `talvyr compare <frozen-plan>` | Run/report a pre-registered comparison only after budget/admission gates |

Document actual implemented commands in the product README when they exist. Do not ship the planned examples as a working quickstart.

Offline regrading requires both the public bundle and authorized access to the pinned trusted grader image/protected assertions. Supply that material through a separate restricted channel to the independent reviewer, record its digest and keep it outside agent mounts. A public export alone supports inspection, not a claim that hidden checks can be rerun without their grader. Missing protected material must produce an explicit prerequisite error.

## CI and release checks

- Unit tests for policy decisions and validation, plus integration tests against real PostgreSQL for idempotency, transactions and fencing.
- Linux-container tests for resource/network permissions, grader boundaries, positive/negative cases, cancellation and restart cleanup.
- Schema/contract checks between Java and Python; version incompatibilities fail explicitly.
- Dependency/image and secret scanning, upstream license inventory, dependency pins and a documented update/requalification process.
- Run security controls with fake seeded secrets. Do not expose real credentials to untrusted pull-request code or test artifacts.
- A clean scripted acceptance job is the release gate. Paid model calls are an explicit separate workflow with budget admission, not an automatic requirement on every pull request.

## Operations runbooks to implement and exercise

| Event | Required operator action and evidence |
| --- | --- |
| Preflight fails | Show the unsupported control/profile and next action; do not weaken enforcement silently |
| Worker dies | Preserve attempt, reconcile owned resources, fence old generation, apply retry policy and retain cost reservation |
| Model request status is unknown | Stop unsafe replay, retain reservation, record provider request metadata and reconcile before further spend |
| Job is cancelled | Persist request, stop owned process/container groups, record cleanup and prevent a late commit |
| Disk/log/evidence cap reached | Stop the affected work, preserve a bounded diagnostic record, perform policy-driven cleanup |
| Service/database restarts | Recover unfinished events/leases, identify missing/staged evidence and orphan resources, publish no fabricated terminal result |
| Backup restored | Restore compatible database and evidence snapshots; verify their references/digests, permissions and interrupted-job handling |
| Dependency changes | Pin the update, rerun affected contracts/control cases and record any changed verdict or performance |
| Rollback needed | Use a rehearsed migration/restore path; stop jobs if old code cannot interpret the current schema |
| Cloud experiment ends | Export evidence, remove disposable compute and inventory any separately billed retained resources |

Liveness and readiness must be distinguishable. Metrics include queued/running jobs, abandoned attempts, cleanup failures, outcome counts, API reservation/actual cost, resource exhaustion and evidence-export errors. Logs carry experiment/job/attempt IDs and exclude credentials/private assertions.

Retention and backup intervals are configurable. Select values after measuring artifact sizes and the recovery objective; before release, record the chosen values and prove cleanup never removes evidence still referenced by a retained run. No retention interval or recovery-time target is a measured promise yet.

## Independent handoff

Provide prerequisites, pinned revision/images, the actual one-command scripted acceptance path, expected case outcomes, public evidence layout, known limits and a cleanup command. The reviewer records their machine/runtime and actual result, including failures. The user arranges contact; no automated outward message is authorized by this plan.

## Release decision

Release locally only when every mandatory requirement in [the register](requirements.json) passes and the outside reproduction is recorded. Keep publication, public hosting, procurement and discretionary additional spend as explicit actions. The release report lists unrun studies and deferred expansion; it does not present planned numbers as results.
