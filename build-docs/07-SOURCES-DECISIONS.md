# Sources and decisions

Checked: 2026-12-29. Source inspection supports this plan; it does not establish runtime behavior. Product acceptance results remain `NOT_RUN`.

## Decision register

| Decision | Status | Next action and owner |
| --- | --- | --- |
| Two builders, 200-240 team hours, Java/Python, no GPU dependency | Confirmed constraint | A+B use the delivery gates to control scope |
| Verdict integrity and recovery are primary; resource sensitivity is secondary | Working default | A+B confirm scope before freezing implementation contracts |
| Reuse Harbor task format; evaluate its backend before building equivalents | Proposed component choice | A+B pin a revision and pass P0-02; inspect actual verifier boundaries |
| Three more-itertools patches form the initial task shortlist | Source-reviewed candidates only | B runs base/fix/alternative/regression admission; no task is admitted yet |
| Model/provider and exact dependency versions | Not selected | B records current price, model revision and request limits before any paid call; A+B lock dependencies before CI acceptance |
| Local/private workspace first | Working default | A binds the API to loopback by default; remote access requires authenticated transport and verified caller identity. Owner fields are not authentication |
| $25 first API experiment; $25/month infrastructure | Confirmed caps | A+B configure reservations and usage accounting; no purchase or provisioning performed |
| Docker Linux engine responds | Observed machine state | A proves actual isolation and resource enforcement under P0-01 |
| ASVS is a scoped application checklist | Proposed assurance method | A+B map applicable controls and record exclusions; no certification claim |
| Outside reproduction establishes portfolio completion | Required outcome | A+B prepare instructions; a person outside the builders records the run |

Repository publication, account purchases and external report publication remain separate actions. A public CI option does not imply permission to publish the project.

## Primary evidence

| Source | Decision supported | Limit |
| --- | --- | --- |
| [Anthropic: infrastructure noise](https://www.anthropic.com/research/infrastructure-noise), 2026-02-05 | Control resource settings and classify infrastructure failures | Reported improvements are workload-specific; no predicted Talvyr improvement follows |
| [Anthropic: agent evaluations](https://www.anthropic.com/research/demystifying-evals-for-ai-agents), 2026-01-09 | Test grader false accepts/rejects and inspect outcomes | Guidance does not validate our grader |
| Harbor [task format](https://docs.harborframework.com/tasks/overview), [separate verifier](https://docs.harborframework.com/tasks/separate-verifier), [resources](https://docs.harborframework.com/tasks/resources), [network policies](https://docs.harborframework.com/tasks/network-policies) | Reuse existing execution abstractions; verify phase-specific boundaries | Current documentation may precede a released package; provider support differs |
| Harbor [error classification](https://docs.harborframework.com/jobs/error-classification) and [results](https://docs.harborframework.com/results/view-job-results) | Explicit invalid-result accounting and evidence | Talvyr retains every planned trial even when a backend omits an invalid reward |
| Harbor [issue 1779](https://github.com/harbor-framework/harbor/issues/1779) | Contributor-reported submitted-code/verifier tampering warrants negative controls | Report not reproduced here; no blanket claim about all current versions |
| Harbor [PR 5013](https://github.com/harbor-framework/harbor/pull/5013) and [changelog](https://github.com/harbor-framework/harbor/blob/main/CHANGELOG.md) | Inspect verifier mitigations and worker isolation before adopting them | PR was open when read; Worker-related changes appeared under Unreleased. Neither is proof that a stable release resolves issue 1779 |
| Harbor [issue 4930](https://github.com/harbor-framework/harbor/issues/4930) | Preserve denominator and timeout/error evidence | Report concerns Harbor 0.28.0/shared verification; not reproduced here |
| [SWE-bench grading API](https://www.swebench.com/SWE-bench/api/harness/#swebench.harness.grading.get_eval_tests_report) | Separate fail-to-pass from pass-to-pass checks | Public reference fixes require independent task qualification |
| Docker [resource limits](https://docs.docker.com/engine/containers/resource_constraints/) and [security](https://docs.docker.com/engine/security/) | Quotas, daemon access and mounts need explicit controls | CPU quotas are ceilings, not reserved CPUs; containers do not prove protection against host/kernel compromise |
| PostgreSQL [privileges](https://www.postgresql.org/docs/current/ddl-priv.html) | Separate runtime roles and administrative ownership | Grants must be tested in the selected version |
| GitHub [CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) | Review ownership and branch protection | Review rules are not runtime access controls |
| [OWASP ASVS](https://asvs.owasp.org/), 5.0.0 | Versioned application verification checklist | Not a complete sandbox/evaluation standard or certification |
| [Spring Boot](https://docs.spring.io/spring-boot/index.html) and [Testcontainers Java](https://java.testcontainers.org/) | Existing health/configuration and real-dependency test support | Product correctness and pinned-version compatibility still require tests |
| GitHub [hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners) | Standard Linux VM CI is an option | Public/private quotas differ; hosted VM CPU is not a controlled performance reference; ubuntu-slim is unsuitable for this Docker-in-Docker path |
| DigitalOcean [Droplet prices](https://www.digitalocean.com/pricing/droplets) and [billing details](https://docs.digitalocean.com/products/droplets/details/pricing/) | Optional bounded reference VM: Basic Regular 4 vCPU/8 GiB, $0.07143/hour | Shared CPU; 200 allocated hours is about $14.29 compute. Continuous use is $48/month. Taxes, storage and retained resources are extra; powering off does not stop billing |

Harbor source revision proposed for compatibility inspection: `f507d64c702b793ce48b08ce11ab7c95d37b5fc3` (2026-12-28). This is an evaluation pin, not an approved or tested dependency. Recheck sources and prices before implementation or provisioning.

## Task provenance and rejected candidates

The [candidate register](pilot-tasks.json) pins source-only fixes and upstream regression locations. We read upstream changes; we did not execute them. The upstream repository reports an MIT license; retain its license and notices when material is reused.

| Candidate | Source finding | Decision |
| --- | --- | --- |
| `fbd55137fe47b44f55190c3714c75f1b21bf834d` | chunked_even size validation | Qualify base/fix behavior and iterator consumption |
| `af341af7fd98bd77246930eed7260ee64f83201e` | replace leaks padding on an empty iterable | Qualify observable output and predicate calls |
| `e6ce1b0f65a57c459fc5004ad84158447b65b0ac` | peekable negative slicing consumes too much input | Test bounded observable consumption; avoid making a private cache layout the oracle |
| `9cb9bf106364ece6ec66890398dc82a723c850de` | seek-after-end change was subsequently reverted | Exclude from initial pilot |
| `50c9b147c9e69f3b27b6ab43306f3639da6a681e` | random_product change removes earlier behavior/tests | Exclude pending a separate oracle assessment |

Public commits may have appeared in model training. These tasks can test infrastructure and grading; they cannot establish contamination-free coding capability. Never mount this register, reference history or the full planning checkout inside agent execution.

## What shows the plan is right

Raw inputs are pinned source diffs, task executions, failure events, resource observations and billed usage. Methods are controlled base/fix tests, adversarial controls, fault injection, paired resource trials, real PostgreSQL integration tests and independent reproduction. A plausible narrative, a source citation or agreement between builders does not replace the acceptance evidence in [the matrix](04-ACCEPTANCE-MATRIX.md).
