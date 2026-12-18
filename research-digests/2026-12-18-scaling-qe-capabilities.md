---
title: "Scaling Quality Engineering Capabilities: Lessons from Uber's Agentic Skill Evaluation Platform"
date: 2026-12-18
summary: "Applying tiered capability governance, executable compatibility contracts, regression ablation and quality observability to a federated QE operating model"
topics: ["Delivery assurance", "Test architecture", "AI-assisted engineering", "Quality observability"]
---

# Scaling Quality Engineering Capabilities: Lessons from Uber's Agentic Skill Evaluation Platform

> **Recommendation:** centralise capability standards and quality observability, decentralise implementation and execution, and continuously evaluate the effectiveness of the capabilities themselves.

*Research date: 18 December 2026. This digest transfers mechanisms from an agent engineering case study to conventional QE. The proposed operating model and pilot criteria are recommendations, not demonstrated results from Uber's QE organisation.*

## Evidence and relevance

[Uber Engineering (23 November 2026)](https://www.uber.com/au/en/blog/optimizing-ubers-agent-skills/) describes an internal skills ecosystem that grew to over 5,000 reusable workflows and recorded more than one million invocations in a month. The platform uses tiered ownership, specification-driven evaluation, usage telemetry, controlled removal experiments and structured friction reports. Its warehouse-query experiment found that removing the skill increased tool errors sixfold and duration by 31%. [ByteByteGo (16 December 2026)](https://blog.bytebytego.com/p/how-uber-evaluates-a-million-agentic) provides a secondary explanation of the same case, not independent replication.

The transferable problem is maintaining useful, reliable shared engineering capabilities across autonomous teams. Agent skills and deterministic regression tests are different artefacts; the case does not establish that reducing regression scope is safe or that a particular QE governance arrangement is optimal.

## 1. Tiered capability governance

Distributed delivery teams need autonomy without creating unsupported framework forks. Central review of every test would recreate a delivery queue; unrestricted local modification risks incompatible implementations and orphaned dependencies.

| Tier | Examples | Governance |
| --- | --- | --- |
| Domain | Product fixtures, business scenarios, local adapters | Delivery team owns code, peer review and CI; declares supported interfaces |
| Core | Shared Playwright utilities, authentication, test data, reporting | Named maintainer, versioned package, compatibility checks and controlled changes |
| Mandatory | Result schema, security controls, minimum evidence requirements | Central QE defines policy and conformance; delivery teams implement; exceptions are recorded |

This is an adaptation of Uber's tiers, not a claim that its default skills are mandatory controls. Promote a domain capability only when demonstrated reuse, a stable interface, funding and a maintenance owner justify it. Prefer upstream contributions and extension points to copying an entire framework. Reuse existing Git repositories and package registries rather than building a marketplace.

For vendor delivery, require a receiving owner, supported dependencies, CI access, conformance evidence and a maintenance capacity agreement before acceptance. A handover document does not create capacity. If no owner exists, escalate the unresolved lifecycle risk to the service owner.

## 2. Make governance executable

Separate the capability's contract from its implementation. Teams can use distinct test architectures while producing compatible evidence.

A minimum compatibility contract should define:

- Result schema and stable test identifiers, including team, service, environment and deployed version.
- Exit status for failed tests, invalid configuration and infrastructure failures.
- Selection, timeout, retry and skipped-test semantics; missing evidence must not appear as success.
- Sanitisation of secrets and sensitive test data, and supported package/runtime versions.

Publish a versioned conformance suite with reference fixtures and negative cases. Run it in framework CI and consumer repositories on relevant changes. Verify behaviour in a clean runner: deliberately fail a test, simulate missing configuration, check retry reporting and validate emitted metadata. Use ordinary unit/integration tests for the library itself. A conformance pass proves interface compliance, not product coverage.

Central QE owns the contract and reference suite; framework maintainers own implementation fixes; delivery teams own their product assertions. Roll out breaking changes with a migration window and explicitly approved, expiring exceptions.

## 3. Evaluate regression value through ablation

Borrow the experimental design, not the stochastic agent scoring rules. Multi-site products with common components may execute substantial duplicated coverage, but tenant configuration, integration and content differences can invalidate apparent equivalence.

Use a shadow comparison before retiring tests:

1. Define the current full suite as baseline and a candidate suite with representative-site shared-component tests and retained site-specific checks.
2. Run both against equivalent builds, environment and data, or derive candidate results from a full run only where execution independence is established.
3. Compare detection of distinct confirmed defects, missed critical scenarios, execution cost and diagnosis time. Replay historical defects against appropriate faulty versions and use controlled fault injection to address sparse failure history.
4. Stratify sites by configuration, integrations, feature flags and risk. Retain critical security, payment, permission and service-journey checks unless equivalent coverage is demonstrated.
5. Agree risk-based acceptance criteria with service owners before the trial. Keep periodic broad runs and a rollback mechanism after any reduction.

Illustrative example: 60 sites with 100 checks each produce 6,000 executions. If 80 checks genuinely verify equivalent shared behaviour and run on 10 representative sites, while 20 site-specific checks remain on all 60, the candidate produces 2,000 executions (67% fewer). This is arithmetic, not a measured runtime saving or evidence of equivalent detection.

Track unique detection contribution alongside severity and cost. Absence of historical failures is not proof of redundancy. Do not import Uber's probabilistic evaluation pass-rate guidance into deterministic CI assertions.

## 4. Centralised observability, decentralised execution

Use existing CI reporters and a shared observability platform such as Datadog to monitor the health of the QE ecosystem, not merely individual pipeline outcomes.

| Signal | Engineering decision |
| --- | --- |
| Shared capability adoption and version distribution | Identify unsupported versions and migration needs |
| Conformance results and exceptions | Detect contract drift and missing evidence |
| Confirmed defect detection and unique contribution | Prioritise regression review |
| First-attempt failures and retry recovery | Identify flaky or unreliable signals |
| Failure category and time to diagnosis | Target environment, data and framework bottlenecks |
| Execution cost and maintenance effort | Compare alternative coverage strategies |
| Ownership coverage | Escalate unsupported suites and shared journeys |

Start with stable identifiers and bounded tags; keep high-cardinality run details in appropriate logs or artefacts. Link failures to build, deployment and confirmed defect records. Define denominators and classification rules before comparing teams. Distinguish failed executions from unique product defects, and do not use raw test counts or pass rates as team performance rankings.

A central dashboard provides visibility, not ownership of every failure. Cross-system journeys still require a named service-level owner. See [Sustaining Cross-System Regression](./2026-11-01-cross-system-regression) and [Testing Distributed Systems Across Delivery Teams](./2026-10-30).

## 5. Close the quality feedback loop

Translate Uber's structured friction reporting into a lightweight capability-improvement workflow.

Capture expected versus actual behaviour, failure fingerprint, affected version, environment category and evidence link. Aggregate recurring failures and route them to the accountable owner. For example, a shared authentication fault affecting dozens of sites should become a single infrastructure investigation with linked affected runs, rather than dozens of independent product defect tickets.

Triage, establish root cause, fix, add a preventive regression or conformance check where appropriate, release and verify the recurrence signal. Preserve human review for ambiguous classifications; do not suppress failures solely because an automated classifier labels them infrastructure-related.

## 6. Optional extension: QE agent skills

Once approved AI tooling is available, publish reusable workflows for risk analysis, test design, Playwright authoring, failure triage and release-evidence synthesis. Evaluate both output correctness and whether required evidence sources and permitted tools were used. Maintain representative prompts, human-reviewed examples, adversarial cases and version-specific regression evaluations.

Keep deterministic operations in code: assertions, schema validation, metric calculations, test execution and mandatory release checks. Use language models for interpretation and recommendations, not as the sole authority for business-critical pass/fail or release decisions.

In regulated environments, establish approved model and data boundaries, least-privilege tool access, secret redaction, prompt-injection safeguards and human approval for material actions. Do not send raw production or citizen data into unapproved models. These controls are prerequisites, not optional improvements.

## 7. Practical rollout

| Stage | Deliverable | Evidence to proceed |
| --- | --- | --- |
| Foundation | Inventory frameworks, packages and suites; assign owners and classify tiers | Named maintainers and explicit unresolved ownership gaps |
| Pilot | One shared reporting contract, conformance suite and dashboard across two implementations | Correct failure semantics and comparable telemetry |
| Optimisation | Shadow regression experiment on one shared-component suite | Risk-owner acceptance of detection evidence and rollback plan |
| Improvement | Failure fingerprinting and owner-routed backlog | Repeated issues can be traced to fixes and verified outcomes |
| AI extension | One approved, read-only QE skill | Human-reviewed evaluation and security approval |

Avoid creating a central approval bottleneck or an unfunded platform team. Protect maintenance capacity, keep the first contract narrow, and expand only when teams demonstrate adoption and reduced friction. The sequencing is a proposed starting point, not an industry benchmark.

## Key takeaways

- Share capabilities rather than centralising routine test execution.
- Govern through executable contracts, clear ownership and proportionate controls.
- Evaluate the effectiveness of tests and tooling, not just product behaviour.
- Make distributed quality signals comparable without turning metrics into targets.
- Treat agent skills as an optional extension of an already sound engineering platform.

## References

1. [Uber Engineering — How Uber Evals 1 Million Agent Skill Invocations a Month (23 November 2026)](https://www.uber.com/au/en/blog/optimizing-ubers-agent-skills/) — primary case study.
2. [ByteByteGo — How Uber Evaluates A Million Agentic Skill Calls Every Month (16 December 2026)](https://blog.bytebytego.com/p/how-uber-evaluates-a-million-agentic) — secondary explanation.
