# Talvyr build documents

Updated: 2026-12-29. Status: planning baseline; application implementation and acceptance tests have not started.

Outcome: an outside engineer can reproduce a correct patch passing, a declared cheating patch failing, and recovery from a worker crash, with inspectable evidence.

## Read in this order

| Document | Decision it supports |
| --- | --- |
| [Product specification](01-PRODUCT-SPEC.md) | What we are building, for whom, and what completion means |
| [Architecture and contracts](02-ARCHITECTURE.md) | Interfaces, identities, persisted state, retries and scoring |
| [Security and grading](03-SECURITY-GRADING.md) | Threat boundary, correct grading and adversarial controls |
| [Acceptance matrix](04-ACCEPTANCE-MATRIX.md) | Every P0/P1/P2 requirement, its owner and pass/fail evidence |
| [Experiments and budget](05-EXPERIMENTS-BUDGET.md) | Task selection, experimental claims, API and infrastructure limits |
| [Delivery and operations](06-DELIVERY-OPERATIONS.md) | Work sequence, deployment, CI, backup, cleanup and release gates |
| [Sources and decisions](07-SOURCES-DECISIONS.md) | Primary evidence, working defaults and unresolved execution gates |
| [Requirements register](requirements.json) | Machine-readable priorities and evidence status |
| [Pilot task candidates](pilot-tasks.json) | Exact upstream base/fix revisions and admission checks |

## Confirmed constraints

| Item | Confirmed value |
| --- | --- |
| Purpose | Reviewer-ready hiring portfolio demonstrating both roles |
| Team | Two people; user owns Python evaluation, teammate owns Java/backend infrastructure |
| Time | 10-12 weeks, 10 focused hours/person/week, including learning and cross-review |
| Team effort | 200-240 hours total |
| Languages | Java and Python |
| Hardware | No GPU requirement |
| First live API experiment | Maximum $25 total, including its retries |
| Infrastructure | Maximum $25/month, separately from the API experiment |
| Reuse | Existing products/components may be used; no purchases or public deployments have been performed |

## Priority summary

| Priority | Must address | Release rule |
| --- | --- | --- |
| P0 | Runtime preflight, job correctness, trusted grading, access boundaries, negative controls, scoring and cost limits | All P0 evidence must pass |
| P1 | CI, reproducibility, operations, backup/restore, dependency/license review, scoped research and usable reports | Core P1 release gates must pass; optional live research may be deferred explicitly |
| P2 | Independent reproduction and a concise technical report; optional expansion | Independent reproduction is required for the agreed portfolio outcome; optional expansion is deferred |

All priority areas are specified here. This does not mean they are implemented or tested. `PLANNED` is not a passing result. Completion requires an artifact, a recorded command/result and independent review where stated.

## Working design

Use verdict integrity and crash recovery as the primary v1 scope, with resource sensitivity as a secondary pilot. Keep a Java control plane and Python evaluation/agent adapter. Reuse the Harbor task format and evaluate its execution components before writing equivalents. This is a documented working default derived from the review, not a claim that the user separately approved each implementation detail.

## Current machine observation

Docker Desktop is installed and its engine responded during the latest read-only probe: Linux Engine 29.1.3, cgroups v2, 8 reported CPUs and approximately 3.74 GiB engine RAM. Host RAM is approximately 7.8 GiB. A previous daemon connection failure was followed by this successful check.

No container was started for this review. Actual CPU/RAM/PID/network enforcement is untested. The engine's reported CPU count is not a guarantee of exclusive CPU access. A 4 GiB sandbox profile needs a larger engine/host allocation, plus room for the control plane, database and runtime overhead.

## First implementation gate

Admit one task from [the candidate register](pilot-tasks.json), prove buggy-base failure and reference-fix success in a bounded Linux run, then send that result through the Java job API and persistent evidence path. Stop and correct the fixture if either result is wrong. Only expand after this slice works.

No code, infrastructure provisioning, external publication or paid model call is authorized merely by a document saying it is planned.

## Documentation verification

Checked 2026-12-29: both JSON registers parse; all 21 requirement IDs, titles, owners and acceptance conditions match the matrix; all 16 local Markdown links resolve; three candidate base/fix pairs have full revision identifiers. Required product gates remain `NOT_RUN`. Character checks found no em dashes or replacement characters.

An independent read-only documentation review identified recovery and prerequisite ambiguities. The amended contracts were rechecked with no remaining material finding in those sections. This review did not execute product code or establish runtime/security correctness.
