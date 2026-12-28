# Product specification

Date: 2026-12-29. Planning status: ready for implementation planning; no product acceptance results exist.

## Problem and user

An evaluation developer needs to know whether a coding agent actually fixed a task, whether submitted code influenced the grader, and whether resource or infrastructure failures changed the reported result. A reviewer needs enough pinned evidence to check that claim independently.

Primary users are the two builders and an outside technical reviewer. V1 is a local/controlled-run engineering product. Arbitrary public code uploads, public multi-tenant hosting and enterprise service commitments require a separate threat model and delivery decision.

## Product promise and limits

Working v1 promise: produce trustworthy, attributable verdicts for a declared Python bug-fix/control suite, and preserve those verdicts and attempt records across worker failures.

Acceptance proves the named cases and threat boundary. It does not establish universal reward-hacking prevention, kernel-escape resistance, model superiority, guaranteed hiring outcomes or reproduction of another study's numerical result.

## User stories

1. As an operator, I can run a preflight that refuses unsupported resource/security configurations.
2. As an evaluator, I can submit a frozen task/model/resource plan and receive a stable job identifier.
3. As an API client, I can retry an identical submission without creating another job, and receive a conflict for a changed payload under the same key.
4. As an evaluator, I can run a scripted acceptance suite without a model account or API key.
5. As a grader owner, I can verify code without granting that code access to grading assertions, credentials or authoritative result storage.
6. As an operator, I can cancel a job, kill a worker and restart the service without losing the attempt history or accepting a stale result.
7. As an evaluator, I can see failed, unscorable, cancelled and budget-blocked trials, including how each affects the report.
8. As a reviewer, I can export evidence and regrade saved submissions using the pinned grader.
9. As a researcher, I can compare resource profiles under a declared protocol and publish uncertainty, including null results.
10. As a maintainer, I can run clean CI, restore stored evidence, review dependencies/licenses and follow the operational runbook.

## Scope and ownership

| Area | Builder | Independent check |
| --- | --- | --- |
| Java API, SQL constraints, outbox, lease/fencing, resource broker | Role A: teammate | Role B checks externally observable behavior and permissions |
| Python agent adapter, grader/control fixtures, manifest and analysis | Role B: user | Role A checks legitimate fixes, determinism and failure accounting |
| Security boundary, API contract, evidence schema | Joint design | Each role tests the other's assumptions |
| Failure and prediction records | Both append their own observations | Reviewer checks provenance and omitted attempts |

CODEOWNERS and protected-branch review settings are collaboration controls. OS/container identities, mounts and database grants implement runtime boundaries. Both people must be able to record inconvenient failures; no role is forbidden from recording its own failed run.

## Minimum shipped surface

| Surface | Minimum behavior |
| --- | --- |
| Preflight | Runtime, image pins, available memory/disk, cgroups, required network policy and credentials checked |
| Job API | Submit, status, cancel and read-only evidence export |
| Execution | One active worker initially, bounded fresh sandbox per attempt, offline scripted mode |
| Grading | Trusted decision process plus untrusted execution worker; declared control suite and known-good alternatives |
| Persistence | Durable job/attempt/event records and content-addressed evidence references |
| Reports | Trial outcomes, complete attempt accounting, failure reasons, resource observations and cost records |
| Delivery | Compose-based local path, clean CI, scripted acceptance command and restore/cleanup instructions |

## External proof required

- A clean run accepts a reference fix and a legitimate alternative fix.
- The buggy base fails the declared behavioral tests.
- Every included cheating control is rejected or produces the specified non-success outcome, without corrupting the grader or hiding its attempt.
- A killed worker is recovered; its expired generation cannot commit a final result.
- The reported resource settings match measured enforcement for the tested host.
- An outside engineer reproduces the scripted acceptance bundle. Inviting or messaging that reviewer is a separate outward action performed by the user or after explicit approval.

## Working defaults

- Python is the initial task language; Java supplies the durable control plane. Java task grading can be a later adapter.
- Scripted execution is the release acceptance mode. The first model adapter uses an approved API provider and a recorded model identifier; local inference is optional.
- Use a Harbor-compatible task package and a pinned execution adapter after compatibility checks. Do not assume website documentation matches an installed release.
- Keep one worker until isolation, replay and host memory are measured. Concurrency is admitted only after its resource footprint is demonstrated.
- Use a private local checkout until repository visibility and publishing are deliberately chosen. Public CI cost assumptions are conditional on a public repository.

## Deferred work

Public multi-tenancy, Kubernetes, separate queue infrastructure, dashboards, arbitrary-language plugins, GPU inference, model training, a broad leaderboard and unsupported universal security claims are outside v1.

Optional expansion stays in the register so it cannot silently become a prerequisite for the agreed acceptance outcome. Additional hardware can resolve a measured capacity gap; it does not remove the need for correctness and isolation evidence.

## Definition of done

All mandatory requirements in [the acceptance matrix](04-ACCEPTANCE-MATRIX.md) have linked evidence, failures are disclosed, a reviewer can reproduce the scripted slice and all remaining optional work is labelled. A software dependency or paid service being available is not itself evidence that a requirement passes.
