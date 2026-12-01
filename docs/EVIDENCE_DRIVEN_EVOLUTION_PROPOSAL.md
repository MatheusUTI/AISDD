# AISDD evolution proposal — evidence-driven engineering
Date: 2026-12-01 | Status: direction approved for documentation; normative changes and pilot pending.
This is a generalized, sanitized dogfooding proposal. It does not publish private project data, vulnerabilities, or incident details.

## 1. Motivation
Long-running AI-assisted projects can satisfy the visible documentation workflow while accumulating architectural complexity, divergent rules, weak security boundaries and tests that no longer represent the effective application. A repository can contain durable memory without containing accurate memory. The task is to strengthen AISDD's feedback loop, not abandon its core promise.

Existing AISDD already addresses these themes in [Engineering Guardrails](ENGINEERING_GUARDRAILS.md), [Documentation Maintenance](DOCUMENTATION_MAINTENANCE.md), [Roadmap](ROADMAP.md), and Recovery Mode. The gap is between recommendation, executable evidence and enforcement. A source audit can indicate problems; it cannot alone establish runtime exposure or demonstrate causation by AISDD. Do not represent this proposal as a completed methodology revision.

## 2. Preserve
Vendor and stack independence; problem-first onboarding; progressive adoption; minimum relevant context; explicit facts, assumptions, unknowns and risks; one coherent, bounded work package at a time; human ownership; incremental changes and existing contracts. No mandatory heavyweight framework, paid tooling, model provider or blanket rewrite. Security must not unnecessarily sacrifice usability, performance or accessibility. Choose controls proportional to exposure and consequence.

## 3. Proposed principles
| ID | Principle | Evidence / acceptance |
|---|---|---|
| E01 | Repository memory must be verifiable, not merely persistent. | Current-state snapshots identify scope and verified revision; distinguish deployed, implemented, planned, hidden and deprecated; validate against actual code/runtime where applicable. |
| E02 | Separate current truth from history. | NEXT_TASK contains one executable package, HANDOFF is concise, FILE_INDEX maps active owners; append-only incidents and decisions remain separately archived and linked. Check semantic drift as well as timestamps. |
| E03 | Trace specification to implementation to evidence. | Stable requirement/task IDs, code ownership, contract impact, acceptance tests and release evidence; no claim of validation without actual results. |
| E04 | Security by specification and an explicit Security Gate for every implementation cycle before publication. | Identify assets, trust boundaries, permissions, threats, abuse cases and privacy risks early. Apply relevant checks; N/A needs rationale; no known critical exposure or unverified critical control may pass a production gate. |
| E05 | Quality Gate verifies effective behavior. | Test actual runtime entrypoints and existing contracts, not just isolated helpers; report failed/skipped/blocked checks, forbid silently absorbing regressions into baseline; retire obsolete tests only with documented coverage replacement or justified removal. |
| E06 | Architecture is a constraint, not an accidental result of patch accumulation. | Explicit module ownership/dependencies, inspect active definitions, prevent duplicate rules and implicit overrides; review debt and complexity trends; prefer incremental extraction with parity tests. |
| E07 | Independent review is evidence, not authority. | Read-only source audit at risk-based milestones; reviewer cites revision/file/line and separates observed, tested and hypothesized. Second model or independent human review; human decides after verification. Protect confidential source and data. |
| E08 | Release and recovery are engineering tasks. | Reproducible release identifier, environment/config checks, staged rollout where feasible, documented rollback/forward fix and validation. Never knowingly restore an exposed release without compensating controls. |
| E09 | Debt is managed, not hidden. | Stable findings with severity, owner, evidence, dependency, status and acceptance; critical risk preempts discretionary features. No automatic deletion of historical data or code. |
| E10 | Operational truth and non-functional behavior matter. | Specify realistic workload, latency/availability/cost budgets, concurrency, stale/unknown states, safe degradation, accessibility and human workflow. Measure before/after; no invented gains. |

## 4. Proposed cycle
1. Discover the problem and desired outcomes; classify change and exposure risk.
2. Read minimum relevant context and verify actual current state; resolve critical unknowns.
3. Specify behavior, invariants, boundaries, misuse cases, non-functional limits and acceptance criteria.
4. Plan one coherent work package: dependencies, impacted contracts, tests, migration/recovery and scope exclusions.
5. Implement incrementally on an appropriate isolated branch/environment.
6. Execute Quality Gate and Security Gate; include actual results, failures, limitations and residual risk. Independent review for high-risk releases and periodic whole-project audits.
7. Human acceptance and controlled release; verify deployed revision and health with authorized safe checks.
8. Reconcile current-state snapshots and handoff, archive evidence and update debt register; choose next package.
No external destructive action, data retention change or irreversible migration is implied by a task's approval.

### Gate policy
Use PASS / FAIL / NOT RUN / BLOCKED / NOT APPLICABLE (with reason); record command/check, environment, revision, result and evidence reference. Required failures, missing critical evidence and unresolved critical risks block release. Exceptions for noncritical residual risk require explicit human acceptance, rationale, owner, expiry and compensating controls; never use exceptions to bypass critical security or data integrity.
Security baseline: server-side authentication/authorization and isolation where relevant; secrets and Git history; inputs, outputs, uploads and injection; dependency review; privacy, logging, backup and data retention; safe external integrations; session lifecycle; rate limits/abuse; relevant OWASP guidance. Quality baseline: build/lint, acceptance, regression, integration/contract tests, error paths, concurrency and performance checks as applicable. Not every check is relevant to every stack or every change.

## 5. Documentation and automation
Propose changes to existing canonical framework, templates, and tooling rather than adding a parallel mandatory documentation tree. Review START_HERE, rules, architecture, state, next task, acceptance, decisions, handoff, known issues, file index, test strategy, guardrails, universal response format, maintenance, adoption packages, prompts and scripts. Machine-readable evidence may be lightweight JSON/YAML or existing CI output; no tooling lock-in. Scripts detect signals, not truth. Keep project-specific evidence restricted and redact sensitive information.

## 6. Implementation roadmap (not yet executed)
| Package | Deliverable | Exit condition |
|---|---|---|
| M0 | Full framework compatibility review, map every proposal to existing rules/templates/scripts; record conflicts and gaps. | Preserve current entrypoints, adoption levels, anti-hallucination policy; no duplicate requirements. |
| M1 | Security by specification + mandatory risk-proportionate Security Gate and release blocking rules. | Example low/high-risk cases and evidence schema; human approval. |
| M2 | Quality Gate, traceability, effective-runtime testing, debt register and safe regression baseline. | Examples demonstrate failing required check blocks release; no weakened legacy acceptance. |
| M3 | Verifiable snapshots, archival rules, handoff, automated drift signals. | A deliberately stale/contradictory example is detected; concise starter path remains. |
| M4 | Architectural boundaries, risk-based independent audit, release and rollback protocols. | Review checklist and validated migration examples; no vendor or stack lock-in. |
| M5 | Private real-project pilot and sanitized dogfooding report; reconcile measured trade-offs. | Compare baseline and after metrics; document limitations, corrections and adoption costs. |
| M6 | Update canonical English docs, Portuguese entrypoints, templates, examples, scripts and changelog as appropriate. | Consistency checks pass, migration guide and human-approved release version; no version announced prematurely. |

## 7. Dogfooding measures
Record baseline and after values: documentation mismatch rate on sampled assertions; task-to-test traceability; required gate coverage and execution; escaped defects/regressions; unresolved critical debt and aging; duplicate ownership/override hotspots; release recovery evidence; latency and cost where relevant; prompt maturity (PML); time spent per cycle and onboarding friction. Record denominators, source, revision, workload and sampling method. Do not infer causality from a single audit or promise improvements before measuring. A small project can use a compact gate; a mature production project needs automated evidence and risk-based independent review.

## 8. Open decisions
Exact canonical wording and gate severity policy, adoption-tier mapping, evidence format, automation scope, audit cadence, version and migration strategy are pending M0 and human review. The principle of security from specification and gate before publication is an approved direction; detailed implementation remains pending. No private audit content is published here.
