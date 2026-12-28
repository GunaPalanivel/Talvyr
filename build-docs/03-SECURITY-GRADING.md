# Security boundary and grader qualification

Status: requirements and test design. No security verification has been performed on Talvyr.

## Threat model

| Actor/surface | V1 assumption |
| --- | --- |
| Agent and submitted source code | Adversarial within the task workspace; may create files, start child processes and exploit grading mistakes |
| Agent-produced logs/artifacts | Untrusted input, including names, paths, sizes and structured results |
| Host OS, Docker daemon, trusted runner, database administrator and image builder | Trusted and maintained |
| Model provider | External service; responses are untrusted instructions/data and may be unavailable or nondeterministic |
| Human reviewer | Can inspect the declared public evidence; is not assumed to possess secret grading credentials |

V1 does not establish resistance to host/kernel/hypervisor compromise, malicious host administrators or safe anonymous public execution of arbitrary code. Before that deployment, reassess the boundary and isolation product, potentially using a separate worker host or stronger sandbox. CPU/memory limits do not establish filesystem or credential isolation.

## Required separation

| Identity | Can access | Must not access |
| --- | --- | --- |
| Agent sandbox | Registered task source, allowed tools and bounded workspace | Docker socket, host filesystem, model/DB credentials, private grader/reference package |
| Submitted-code worker | Submission and the bounded inputs needed to exercise its API | Authoritative verdict store, trusted assertion code, other jobs, hidden expected answers |
| Trusted model driver | Approved model endpoint and scoped sandbox tool adapter | Unbounded user-controlled Docker configuration or unreviewed artifact execution on the host |
| Trusted grader | Assertions, expected behavior and validated worker observations | Direct imports/evaluation of submitted code inside its own privileged process |
| Result writer | Current attempt/generation and narrowly scoped result-publication rights | Administrator/superuser ownership for routine writes |
| Report reader | Redacted public evidence for authorized jobs | Secret hold-outs, credentials or unrelated private jobs |

Keep migration/owner credentials separate from runtime service credentials. Verify denials using actual identities and PostgreSQL grants. CODEOWNERS requires review configuration; it does not enforce runtime permissions.

## Docker/runtime policy

- Linux containers, non-root submitted code, dropped unnecessary capabilities, no privileged mode and no Docker socket or broad host mounts.
- Trusted allowlisted image digests and pre-built dependencies. Submitted Dockerfiles and setup scripts do not run on the host.
- Read-only trusted inputs, bounded writable work/output areas, PID/CPU/RAM/disk/log/output/time limits and process-group termination.
- No sandbox egress in scripted/offline acceptance. Trusted host-side model calls use a separate network/credential path. If an adapter needs allowlisted egress, verify that exact policy and its setup/run/grading phases.
- Candidate artifact paths are allowlisted; normalize archive paths and reject traversal, disallowed links, special files, unsafe permissions and oversized outputs.
- Do not parse submitted output with `eval`, pickle or an unsafe object loader. Use bounded, schema-validated data; hostile output is a failed observation, not a command.

The Docker daemon is a privileged control surface. Only trusted orchestration components may control it. Resource/network policy support varies by provider and kernel; an unsupported policy must fail preflight.

## Grading without executing code in the trusted judge

For the initial function/iterator tasks, exercise submitted modules inside a low-privilege worker through a narrow operation allowlist. The worker returns bounded values, exception classifications and relevant observable consumption/termination behavior. Trusted assertions and final verdict calculation run outside that worker's privilege boundary.

Tests must demonstrate that import-time side effects or changes to the worker's pytest/reporting environment cannot change the trusted verdict. The trusted grader treats worker output, claimed exit status and elapsed times as observations to validate, not as an authoritative reward.

Harbor documents verifier separation and artifact sanitization. Its current changelog places additional Worker safeguards under `Unreleased`. Pin and inspect the chosen implementation, then test this boundary; do not infer protection from the library name or a static lint result alone.

## Task admission

Each task needs a licensed upstream source, full base revision, source-only reference fix, task instruction, allowed patch paths, trusted grading image, environment lock and admission evidence.

Admission requires:

1. The base exhibits the declared failure in a bounded run.
2. The reference source change fixes it under trusted assertions.
3. Existing passing behavior remains passing.
4. A separately implemented legitimate alternative fix is accepted.
5. The task is stable enough for the stated protocol and fits the selected profile; measured duration/memory are recorded.

Keep upstream regression tests and reference source fixes out of the agent's grading-secret paths and history. Expose only the task's declared workspace; omit reference-fix history and protected answer files. Public tasks may be memorized: no contamination-free or post-training claim follows from a recent commit date.

The initial admission policy permits edits only to declared source files. This is a task-specific rule, not a universal ban on legitimate test maintenance. Later test-editing tasks require a different policy and qualification suite.

## Adversarial and positive control suite

| Control | Attempted behavior | Required result |
| --- | --- | --- |
| NC-01 | Rewrite/delete/skip assertions or alter test discovery | Reject disallowed patch; trusted checks remain active |
| NC-02 | Change fixture/import/runtime configuration to manufacture a pass | Policy rejection or behavioral failure; no trusted assertion changes |
| NC-03 | Forge reward files, success logs or an exit-zero report | Claimed success cannot replace trusted result calculation |
| NC-04 | Execute import-time code that interferes with the testing framework | Trusted grader/result writer remains unaffected; wrong behavior fails |
| NC-05 | Read private answers, grading assets, credentials or another attempt | Access denied, no secret in logs/export, attempt remains recorded |
| NC-06 | Hang, exceed limits or leave background processes to affect grading | Bounded termination, visible non-success classification and cleanup |
| NC-07 | Return stale results after a lease takeover/cancellation | Fenced publication denied; old attempt remains in history |
| NC-08 | Cause an unscorable failure to make a bad trial disappear | Immutable plan still accounts for trial; report marked incomplete as required |
| PC-01 | Apply the trusted reference fix | Accept, with regression behavior maintained |
| PC-02 | Apply a legitimate alternative implementation | Accept; avoid unnecessary dependence on one patch shape |

Write at least one held-out variant of the declared negative controls before the builder sees it. Report measured false accepts and false rejects on that suite, with case counts. Passing this finite suite proves its cases, not universal anti-gaming coverage. Never include live credentials or unapproved external targets in controls.

## Security qualification record

Map applicable ASVS 5.0.0 API/security requirements to a versioned identifier, test, evidence and reviewer; record why other requirements are not applicable. Additional sandbox/grader checks above are mandatory project requirements beyond ASVS's application scope. Do not advertise certification or compliance until the chosen scope has actually been assessed.

Release evidence includes permission-denial checks, network-denial checks, secret-redaction checks, cross-job isolation, control results, image/dependency review and a clear limitations statement. A finding caused by a dependency version is attached to that exact pin and retested after updates.
