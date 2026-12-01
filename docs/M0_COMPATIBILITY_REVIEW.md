# M0 — Framework compatibility review (initial pass)
Date 2026-12-01. Pinned canonical main revision: 76051bef32bdec88b8ec765918dad5c69120a09f. Status: M0.1 core review completed; M0 overall in progress. This is a planning/review artifact, not a normative framework release. No private pilot findings or operational data are published.
 
## Scope and evidence
E1: inspected all seven files in framework/ at the pinned revision, plus previously inspected README, Engineering Guardrails, Documentation Maintenance and Roadmap. Recursive Git tree returned without truncation: framework 7, docs 22, templates 23, scripts 3, examples 57, tutorials 5, .github 0 files. Counts are inventory, not evidence of content review of all files. No scripts executed; no framework changes outside this review. Current proposal: EVIDENCE_DRIVEN_EVOLUTION_PROPOSAL.md on the same review branch.
 
## Core mapping
| Existing source | Keep | Gap and proposed direction | Phase |
|---|---|---|---|
| AISDD_MANIFESTO | Durable repository memory, vendor independence, no silent guesses | Repository is the authoritative record of decisions, not proof that code/docs are accurate. Add verified state and evidence; preserve lightweight adoption. | M3/M6 |
| AISDD_PRINCIPLES P1–P10 | All ten conceptual principles | P2 says exactly one task per interaction: clarify one coherent bounded package, with related subtasks and explicit dependency/risk boundary. P1/P5/P6/P10 require verifiable, revision-linked memory; P7 evidence classification; P8/P9 evidence for contract and regression checks. Add security/governance as transversal concerns rather than duplicate principles blindly. | M1–M4 |
| AISDD_WORKFLOW | Short controlled cycle, selective reading, scope limits | Validation exists but no explicit gate outcomes, release decision or post-release verification. Simple-task reading list omits current task and acceptance checks; require scope and acceptance known from an authoritative task record without forcing full template load. Introduce risk triage, spec/security, checks, decision, release (when relevant), reconciliation. | M1–M3 |
| AISDD_ANTI_HALLUCINATION | FACTS/ASSUMPTIONS/UNKNOWNS/RISKS; critical vs assumable vs cosmetic; never invent results | Evidence hierarchy currently prefers repository files over user instruction: distinguish observed implementation from approved desired behavior; conflicts must be explicit, not silently resolved. Add per-claim E0–E5 and allow safe independent read-only work while critical unknown blocks only affected implementation/release. MISSING INFO remains for genuinely blocking questions. | M2/M3 |
| AISDD_AI_RESPONSE_FORMAT | Objective, changed files, impact, facts/assumptions/unknowns/risks, acceptance, handoff | Add revision/environment, evidence reference, applicable gate outcome, deployment status, rollback/forward-fix where relevant. Avoid compulsory verbosity for low-risk tasks. Distinguish NOT RUN/BLOCKED/N/A from PASS. | M1/M2 |
| AISDD_FILE_GROWTH_CONTROL | Warnings and incremental extraction | Suggested line counts are heuristic only, not pass/fail metrics; consider ownership, coupling, duplicated rules, effective overrides, complexity, testability. Warn rather than blindly split. | M4 |
| framework/README | Canonical reading order | Reconcile references after normative revisions; avoid new mandatory redundant docs. | M6 |
 
## Candidate five-pillar fit
Specification = P1/P6/P7 and acceptance; Execution = P2/P3/P4/P8; Verification = P7/P9 plus gates/evidence; Continuity = P1/P5/P10; Governance = guardrails, risk, human authority, debt, release/recovery. Cross-cutting overlap is expected. Pillars are proposed organizing categories, not a mandate to renumber existing principles.
 
## Existing advanced guidance — avoid duplicating
Engineering Guardrails already recommends security, privacy, concurrency, performance, architecture and multi-model review; strengthen enforceability and risk-based gates instead of replacing substance. Documentation Maintenance already defines triggers and warns that scripts detect signals rather than truth; add semantic consistency and pinned snapshots. Roadmap already lists security checklist, non-functional requirements and release/version policy; reconcile backlog when M0 completes.
 
## M0.2–M0.4 remaining packages
- M0.2: inspect actual templates/docs, prompts, adoption modes, entrypoint hierarchy and translation strategy. Map canonical rule to each affected template, detect conflicting language, preserve minimal starter.
- M0.3: inspect three scripts, examples/tutorials and governance/release/contribution policy; identify automation constraints, obsolete examples and validation gaps. Execute only reviewed local checks in an isolated environment; report actual results.
- M0.4: consolidate compatibility matrix covering each proposed E01–E10, five pillars, E0–E5, CMAR and gates; classify preserve/update/merge/retire/new, sequence dependencies, define acceptance and migration. No normative changes until package approved and scoped.
 
## Acceptance and risks
PASS E1 for core source inspection and initial inventory; NOT RUN for scripts/tests; remaining M0 coverage incomplete. Key risks: documentation multiplication, rigid tooling lock-in, conflating implementation evidence with desired behavior, forcing extensive evidence on harmless changes, and unverified claims of methodological causation. Do not force paid tools or universal stack-specific commands. Pilot measurements must record baseline, denominator and adoption cost. Urgent security containment in private projects must not wait for M0.
