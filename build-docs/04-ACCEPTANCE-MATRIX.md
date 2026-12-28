# Acceptance matrix

No product gate has been run. [requirements.json](requirements.json) records the same IDs, owners and evidence status. `NOT_RUN` must remain until a recorded check supports `PASS` or `FAIL`; optional work uses `DEFERRED`.

An evidence record needs the code/image/configuration revision, command, expected result recorded before execution, actual result, relevant logs and reviewer. Proposed evidence names below do not refer to files that already exist.

## P0: correctness and trust

| ID | Requirement | Owner | Acceptance condition |
| --- | --- | --- | --- |
| P0-01 | Runtime preflight and enforcement | A | A Linux run proves requested CPU/RAM/PID/time limits, denied network access and bounded cleanup. Unsupported settings fail before task execution. |
| P0-02 | Shared interfaces and compatibility | A+B | Java/Python agree on versioned request, outcome and evidence schemas; selected backend revision passes the smoke adapter contract. |
| P0-03 | Idempotent submission | A | Concurrent identical requests return one job; changed content under the same owner/key returns a conflict; restart preserves the result. |
| P0-04 | Crash recovery and fencing | A | Kill a worker, allow takeover and submit the old generation's result. Only the current authorized attempt can commit; all attempts remain recorded. Finalizer crashes and exhausted attempts reach one recorded outcome without replaying model calls. Cancellation leaves no silent orphan. |
| P0-05 | Qualified tasks and legitimate fixes | B | Buggy base fails, reference fix and an alternative valid fix pass, and regression behavior remains passing. |
| P0-06 | Submitted-code and verdict separation | B | Import-time or execution-time tampering cannot change trusted assertions, private assets or final-result storage. Test actual permissions and bounded input/output handling. |
| P0-07 | Credentials, egress and cross-job access | A+B | Untrusted execution cannot read model/DB credentials, control Docker, access another job or reach prohibited endpoints. Required model calls still work through the trusted driver. |
| P0-08 | Adversarial control suite | B | NC-01 through NC-08 in the security document produce their declared outcomes. PC-01/PC-02 pass. Include held-out variants and report false accepts/rejects. |
| P0-09 | Complete score and attempt accounting | B | Wrong, timed-out, OOM, unscorable, blocked and cancelled jobs remain in the plan report. Published rates have explicit denominators and incomplete experiments are labelled. |
| P0-10 | Cost, output and storage limits | A+B | Pre-call reservation, token/call/attempt limits, bounded outputs/logs and cleanup prevent further work when a configured budget is exhausted. Unknown request charges are retained until reconciled. |

## P1: reproducibility and maintainability

| ID | Requirement | Owner | Acceptance condition |
| --- | --- | --- | --- |
| P1-01 | CI against real dependencies | A+B | Clean CI runs unit, PostgreSQL integration, scripted control and recovery checks; the report identifies image/runtime revisions and any unsupported checks. |
| P1-02 | Evidence export and offline regrading | B | A redacted, versioned bundle identifies the submission, grader and runtime. A clean grader reproduces the saved submission's verdict without a model call. |
| P1-03 | Health, telemetry and redaction | A | Health distinguishes service/dependency failures. Job/attempt IDs connect events; a seeded fake secret is absent from logs and exports. |
| P1-04 | Migration, backup and restore | A | Restore database and evidence on a fresh environment, reconcile references and unfinished work, and demonstrate the supported migration/rollback path. |
| P1-05 | Security and dependency evidence | A+B | Applicable ASVS controls, dependency/image/secret checks, upstream licenses and version pins have recorded outcomes and exceptions. |
| P1-06 | Experimental protocol | B | Freeze hypotheses, trial IDs, variables, budgets, failure/exclusion policy and analysis before a live study. A report labels any unexecuted study and makes no unsupported capability claim. |
| P1-07 | Operator and reviewer workflow | B | A clean user can run preflight, scripted acceptance, status, cancellation, explanation and export using the documented interfaces. Failures give an actionable reason. |
| P1-08 | Fair comparison baseline | A+B | Record a pinned baseline and its enabled safeguards. Run the same declared cases and disclose equivalent outcomes or baseline fixes; do not claim novelty from an obsolete configuration. |

## P2: outside proof and optional expansion

| ID | Requirement | Owner | Acceptance condition | Release rule |
| --- | --- | --- | --- | --- |
| P2-01 | Independent reproduction | Both; outside reviewer checks | A person who did not build the product reproduces the scripted acceptance bundle and records the actual result. | Required for the agreed portfolio outcome |
| P2-02 | Technical report and failure record | B drafts; A checks | A short report links each result to its evidence, states limitations and includes failed/null runs. Publication requires a separate outward-action decision. | Required local release artifact |
| P2-03 | Larger studies and additional surfaces | Both | Any added task/model/concurrency/UI feature has its own admitted scope, budget and evidence. | Deferred; never blocks v1 |

## High-value failure scenarios

| Scenario | Observable assertion |
| --- | --- |
| Duplicate submit races | One authoritative job exists; responses refer to it |
| Dispatcher crashes after outbox delivery | Re-delivery does not create an untracked attempt or duplicate final publication |
| Worker crashes after a provider request | Possible charge remains accounted for; no blind replay of the ambiguous call |
| Old worker returns after takeover | Publication rejected by persisted generation/state check |
| Cancel races with grading | Exactly one legal terminal transition; cleanup result and any committed evidence remain visible |
| Submission changes pytest reporting or writes a reward file | Trusted wrong-behavior verdict does not become a pass |
| Grading times out or emits invalid output | Trial remains in plan accounting; run cannot silently report a complete capability result |
| Disk/log/output limit reached | Bounded failure, preserved reason and idempotent cleanup |
| Restore loses an evidence object | Reconciliation identifies the missing object; no fabricated successful replay |
| Finalizer crashes around evidence staging/commit | Recovery fences the old writer, validates staged evidence and publishes one result or an explicit error without a new model call |
| Last allowed attempt expires | Job reaches a recorded infrastructure-error outcome; no permanent running state or unbudgeted replacement |

## Evidence layout

Planned output structure: `evidence/<run-id>/manifest.json`, `results.json`, `events.jsonl`, redacted transcripts, resource observations and `review.md`. Private assertions and reference answers are stored separately with restricted permissions. Public export is an explicit filtered view.

Mandatory gate rule: every requirement with `mandatory_for_release: true` passes, no unresolved release-blocking finding remains, and the independent reproduction is recorded. A protocol-only release may say a live resource study was not run; it cannot claim measured resource effects.

For the model-free release, P0-07 uses a controlled fake model endpoint to prove that only the trusted driver has the required connectivity and credentials. This does not verify a real provider. Actual-provider connectivity, price and usage accounting must pass E2 before any live study or claim of that provider's integration.
