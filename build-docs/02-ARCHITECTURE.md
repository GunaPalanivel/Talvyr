# Architecture and observable contracts

Status: proposed implementation contracts. No endpoints or commands below currently exist.

## Components and trust boundaries

```mermaid
flowchart TD
    CLI[Operator CLI] --> API[Java job API]
    API --> DB[(PostgreSQL jobs / attempts / outbox / events)]
    DB --> DISPATCH[Java dispatcher and lease manager]
    DISPATCH --> DRIVER[Trusted Python model and execution adapter]
    DRIVER --> MODEL[Approved model API]
    DRIVER --> SANDBOX[Untrusted agent workspace sandbox]
    SANDBOX --> PATCH[Bounded submission artifact]
    PATCH --> WORKER[Untrusted submitted-code execution worker]
    WORKER --> OBS[Validated bounded observations]
    OBS --> GRADER[Trusted assertions and verdict calculation]
    GRADER --> WRITER[Trusted fenced result writer]
    WRITER --> DB
    WRITER --> STORE[Private evidence store]
    DB --> REPORT[Read-only report and export]
    STORE --> REPORT
```

The grader may use a separate container, but the submitted module must still execute with fewer privileges than the trusted assertion/result process. The trusted grader never imports submitted Python directly. The evidence-export path must not expose hidden assertions or credentials.

## Build versus reuse

| Component | Choice | Talvyr responsibility |
| --- | --- | --- |
| API/runtime | Spring Boot; stable dependency versions pinned during bootstrap | Domain validation, idempotency, authorization and state transitions |
| Durable state | PostgreSQL plus versioned migrations | Unique constraints, transaction boundaries, ownership/grants, restore and retention |
| Task format | Harbor-compatible task definitions | Admit an explicitly supported subset and preserve upstream task provenance |
| Execution backend | Evaluate pinned Harbor adapter first | Verify cancellation, cleanup, resource policies, artifact handling and retry behavior |
| Grading worker | Review existing isolated-worker support before implementing an equivalent | Verify the selected revision and the actual submitted-code trust boundary |
| Integration tests | JUnit/Testcontainers and pytest | Assert externally observable contracts against real PostgreSQL/Linux containers |

Harbor candidate revision: `f507d64c702b793ce48b08ce11ab7c95d37b5fc3`, observed on 2026-12-29. This is an evaluation pin, not an approved or tested production dependency. Features listed under `Unreleased`, including the documented Worker mitigation, require source and behavior checks. If the adapter fails the acceptance contract, record the failure and choose a supported revision or implement the narrow missing adapter; do not quietly weaken the requirement.

Java owns authoritative scheduling and retry policy. Disable independent backend trial retries where supported; discover any implicit provider retries during compatibility testing. A dependency unable to expose attempts, cancellation and cleanup cannot be treated as a transparent backend.

## Vocabulary

| Term | Meaning |
| --- | --- |
| Experiment plan | Immutable set of planned trial identifiers and comparison settings |
| Task | Pinned repository base, task instruction, allowed patch paths and trusted grading package |
| Trial/job | One planned task/model/resource configuration and sample index |
| Attempt | One execution of a job under one lease generation |
| Submission | Validated, bounded artifact produced by that attempt |
| Verdict | Trusted classification of a submission or execution outcome |
| Evidence bundle | Provenance, events, observations, logs and a public result subset |

## Planned API

| Endpoint | Contract |
| --- | --- |
| `POST /v1/jobs` | Validates a registered task/plan/resource profile; requires an idempotency key; returns job ID and current state |
| `GET /v1/jobs/{jobId}` | State, attempt summary, public outcome/reason and budget usage; no hidden grading material |
| `POST /v1/jobs/{jobId}/cancel` | Idempotent cancellation request; completion is reported only after cleanup is accounted for |
| `GET /v1/jobs/{jobId}/evidence` | Authorized, redacted export of the public bundle; bounded and path-safe |
| `GET /health` | Process readiness; liveness and dependency readiness are distinguishable |

Accepted requests name registered immutable manifests and approved image digests. They cannot supply arbitrary Docker flags, host mounts, executable host commands or grader credentials. Proposed error classes: `INVALID_REQUEST`, `IDEMPOTENCY_CONFLICT`, `UNAUTHORIZED`, `TASK_NOT_ADMITTED`, `UNSUPPORTED_PROFILE`, `BUDGET_EXCEEDED` and `NOT_FOUND`. API schemas and reason codes are versioned and shared across Java/Python.

An idempotency key is scoped to its authenticated owner. Canonical request bytes and a digest are stored with the first request. Same owner/key plus identical canonical payload returns the existing job; a changed payload returns a conflict. Simultaneous first requests are resolved by a database constraint/transaction, not only an application-side lookup.

Bind the local API to loopback by default. Resolve caller identity through the chosen authentication mechanism, not a supplied owner field. Before any remote exposure, require authenticated encrypted transport and test cross-owner denial on status, cancellation and export. Freeze that mechanism with the API schema under P0-02/P0-07.

## Durable state machine

| From | To | Required condition |
| --- | --- | --- |
| `QUEUED` | `RUNNING` | Capacity/cost reservation succeeds; a new attempt and lease generation commit |
| `QUEUED` | `BLOCKED` | Pre-execution policy or budget gate fails; reason is persisted |
| `RUNNING` | `FINALIZING` | Current lease owns a complete, validated submission/outcome |
| `FINALIZING` | `COMPLETED` | Current generation, job state and evidence references atomically accept the final verdict |
| `RUNNING` | `QUEUED` | Controller marks an expired attempt abandoned and policy permits a new attempt |
| `RUNNING` | `FINALIZING` | Attempt expired and replacement is disallowed/exhausted; controller fences the old owner and records an infrastructure outcome without fabricating a submission |
| `FINALIZING` | `FINALIZING` | Finalizer lease expired; controller claims a new generation, validates staged evidence and resumes publication or records an explicit grading/evidence error |
| `QUEUED`, `RUNNING`, `FINALIZING` | `CANCEL_REQUESTED` | Authorized cancellation is persisted |
| `CANCEL_REQUESTED` | `CANCELLED` | No active child execution remains and cleanup completion is recorded |

`COMPLETED`, `CANCELLED` and `BLOCKED` are terminal for that job. A rerun creates a linked new job. Attempt states preserve `RUNNING`, `FINISHED`, `ABANDONED`, `SUPERSEDED` and `CANCELLED` history.

Use database time for lease expiry and a monotonic clock for measured local durations. Every result and heartbeat includes job ID, attempt ID and generation. Final publication requires a conditional transaction checking generation, allowed state and lease ownership. A uniqueness constraint prevents two authoritative final verdicts. Cancellation and finalization race through the same authoritative state/transaction checks.

Recovery of `FINALIZING` does not rerun a model call. Preserve the producing attempt's original generation in evidence; record the takeover and new publication generation separately. Validate staged object digests/schema before reuse. Missing or invalid evidence produces `GRADER_ERROR` with a diagnostic record, never an invented accepted result. The terminal infrastructure path preserves the exhausted/abandoned attempt history and possible-cost reservations. Exercise crashes before and after object staging and before and after the database commit.

Guarantee: at-least-once attempt execution with fenced final-result publication. Do not claim exactly-once execution or exactly-once billing. A worker can execute work before crashing; preserving that event and reserving its possible cost is necessary.

## Retry and cleanup policy

- Default: at most two attempts for a job, with replacement limited to classified, recoverable infrastructure failures. Never automatically rerun a failed solution to improve its score.
- A submission-level timeout or OOM remains the outcome of the assigned resource profile. It is not silently retried as an infrastructure issue.
- An ambiguous model request is not blindly retried or refunded. Record its request ID/status, retain the possible-cost reservation and stop further spend when safe reconciliation is unavailable.
- Containers, temporary volumes, process groups and evidence staging paths carry job/attempt ownership labels. A reconciler inventories them after service restart.
- Cleanup is idempotent and bounded. Failed cleanup is visible and prevents a false claim of successful cancellation.
- A failed cleanup leaves the job in `CANCEL_REQUESTED` with a cleanup-error reason, prevents replacement work in that affected execution scope and requires reconciliation. It cannot become `CANCELLED` merely because a cleanup timeout elapsed.

## Outcome and scoring contract

Successful completion is `ACCEPTED`. Scorable non-success outcomes include `FAILED_TESTS`, `POLICY_REJECTED`, `RESOURCE_EXHAUSTED` and `TIMED_OUT`. `INFRA_ERROR`, `PROVIDER_ERROR` and `GRADER_ERROR` are unscorable. `CANCELLED` and `BLOCKED` record jobs not validly graded.

Always report these together:

1. **Plan coverage:** all planned trial IDs, including missing, cancelled, blocked and unscorable cases.
2. **Valid-grade success rate:** accepted / all scorable trials, with exact numerator and denominator.
3. **End-to-end completion rate:** accepted / all scheduled trials; label this as system completion, not pure model capability.
4. **Failure and retry accounting:** counts by reason, attempt count, abandoned generations, cost and cleanup failures.

An experiment with missing, unscorable, cancelled or blocked planned trials is labelled `INCOMPLETE` for comparative capability claims. It may still export diagnostic metrics. The agent cannot remove a trial from the immutable plan. Any permitted exclusion is pre-registered, enumerated and reported separately. Changing the policy creates a new report version; original results remain inspectable.

## Evidence schema requirements

Public bundle: schema version; experiment/task/job/attempt/generation IDs; source base/fix provenance where publishable; submission digest; grader and runner image digests; runtime and code revision; model/provider identifier and generation/tool settings; requested and observed resource limits; timestamps/durations; trusted outcome/reason; original and final attempt history; retry/exclusion policy; token/cost/reservation records; redacted tool transcript; cleanup status.

Protected bundle: hidden assertions/hold-outs, unreleased reference answers and internal credentials never enter the public export. Credentials should not be retained even in protected transcripts. Evidence objects are staged and validated before the fenced database publication; crashes between staging and publication are reconciled. Digests establish content identity, not authorization or an immutable storage permission model.
