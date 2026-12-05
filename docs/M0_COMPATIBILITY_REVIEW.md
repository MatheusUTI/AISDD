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

## M0.2 — Templates, prompts and adoption compatibility (2026-12-01)
E1: all 23 template files reviewed at canonical main 76051bef32bdec88b8ec765918dad5c69120a09f (README + 13 docs + 9 prompts). Adoption/entrypoint and Portuguese guides inspected, with longer guide review focused on relevant sections. M0.2 mapping complete; residual full editorial review of longer guides remains for M0.4/M6. No framework rules changed.

| Artifact(s) | Preserve | Proposed adaptation |
|---|---|---|
| START_HERE + 00_PROJECT_RULES | Minimal entrypoint, invariants and boundaries | Refer to one canonical response/workflow contract; compact gate requirement and risk escalation, never require all advanced files for simple adoption. |
| 01_PRODUCT_SPEC + 02_ARCHITECTURE | Domain rules, modules, contracts and boundaries | Stable requirement IDs, non-functional constraints, trust boundaries, data sensitivity, ownership and dependencies when applicable. |
| 03_CURRENT_STATE + 07_HANDOFF | Real state and brief continuation | Pinned revision, verified evidence, implemented/tested/deployed/accepted distinctions, current vs historical separation. 20-line recommendation remains guidance, not a universal enforcement threshold. |
| 04_NEXT_TASK + 05_ACCEPTANCE_CHECKS | One executable task and explicit criteria | Coherent bounded package, risk, impacted contracts, tests/evidence and release boundaries; criteria must have an outcome beyond checkbox presence. |
| 06_DECISIONS_LOG + 08_KNOWN_ISSUES | Chronological ADRs and issue register | Add evidence, decision owner and supersession; severity, status, dependency and mitigation for debt; link external tracker instead of duplication. |
| 09_FILE_INDEX | Operational map | Active ownership, source vs generated artifacts, relevant entrypoints; automate drift signals selectively rather than enumerating every trivial file. |
| 10_TEST_CHECKLIST + 11_TEST_STRATEGY | Smoke, feature, regression and honest validation | Effective behavior, negative tests, environment and fixtures; explicit gate outcomes, failure and N/A rules, representative workload. |
| UNIVERSAL_AI_START + TASK_EXECUTION + STARTER_ADOPTION | Scope, minimal context, preservation | One canonical behavior contract. Short prompts reference it instead of reproducing rules; apply minimum security/quality gate even in Core, scaled by risk; MISSING INFO blocks affected unsafe work only. |
| HANDOFF | Compact continuity | Snapshot revision/status, evidence refs, open risk and next package. |
| AUDIT | Independent compliance review | Audit semantic claims against code/tests, not merely file existence; pin snapshot, record evidence levels, scope and limitations; add optional CMAR protocol for high-risk review. |
| RECOVERY_MODE | Read-only factual first snapshot | Support recovery for projects already using AISDD as well; distinguish read methods from side effects, urgent containment path with approval, baseline metrics and verified states. |
| REFACTOR | Safe extraction, avoid unneeded rewrites | Require effective contract/parity evidence and recovery plan; file-size warnings not forced splits. |
| PROBLEM_FIRST + PROJECT_DEFINITION_WIZARD | Adaptive interviewing, user reality, no premature coding | Discover exposure, sensitive data, forbidden outcomes, performance and verification naturally; no premature technical jargon. Wizard currently asks five initial questions despite Interview Mode's max three for experienced users; reconcile and avoid redundant questionnaire. |
| templates/README | Template navigation | Point explicitly to Core vs Starter vs Recovery; avoid mandatory copy-all and sync canonical prompt references. |

### Adoption and documentation reconciliation
- Core Kit = START_HERE plus four populated artifacts. Starter copies full templates but populates Core first. Safety and Engineering layers currently read as optional when project grows; distinguish minimum applicable gates (all implementation cycles) from additional documents and automation (risk/maturity). Keep checks in existing task/acceptance/handoff when sufficient.
- Standard and Mature Kits: add evidence and controls by risk/exposure, not line count or number of sessions; advanced automation, independent review, telemetry and retention policies where justified. A tiny project handling sensitive data may still need strong security.
- Recovery guidance currently says projects not started with AISDD; generalize trigger to loss of verified continuity even in existing AISDD projects. Recovery snapshot is read-only; urgent fixes are separately authorized packages.
- Quick Start, Getting Started, How to Adopt, Problem-First, Interview Mode, Project Definition, docs/README, Documentation Guide and Working with Multiple AIs: preserve roles and navigation, align terminology and canonical links; add independent review vs parallel implementation distinction. Do not force CMAR for simple tasks.
- Portuguese README currently uses Definition/Starter/Standard/Mature terms while Portuguese adoption packages and canonical English packages include Core and Recovery. Align entrypoints in M6 without requiring full translation.
- Canonical docs mention 12_ENGINEERING_GUARDRAILS in root README structure while templates/docs and Standard Kit list 00–11 only; decide in M0.4 whether existing guide reference suffices, avoid mandatory duplicate file.
- Keep workflow simple: one bounded package, minimum relevant evidence, next safe task. Stronger controls should replace duplicated instructions and reduce ambiguity, not expand token overhead unconditionally.

### Status
M0.1 and M0.2 mapping recorded. M0.3 scripts/examples/tutorials/governance and M0.4 consolidated gap matrix remain pending. No normative AISDD changes or release; tests not run for this documentation-only review. M0.2 did not establish full semantic consistency of all longer guides, examples or translations. No private project data included.

## M0.3 — Tooling, examples, metrics and governance (2026-12-01)
E1 at pinned main 76051bef32bdec88b8ec765918dad5c69120a09f. Inspected all 3 scripts, CONTRIBUTING, CHANGELOG, ATTRIBUTION, all 5 tutorials, examples README and handoff example; reviewed key sections of Casa em Dia reports, playbooks and metrics, and sampled four placeholder example trees. Full tree inventory was available; the 52 skeleton example files were not individually content-audited. No script executed in this pass; findings are static, not reproduced failures. License unchanged.

| Artifact | Observed gap | Proposed action |
|---|---|---|
| check-aisdd-docs.py | Hardcoded all 13 files; existence-only validation, so a legitimate Core/Recovery adoption can fail and empty docs can pass | Keep simple checks, add explicit profile selection and actionable diagnostics, distinguish presence/format checks from semantic verification; test minimal and mature fixtures. |
| check-aisdd-staleness.py | Uses timestamp-based git log --since; includes same-boundary commit, misses uncommitted edits and nonlisted extensions; .git detection and missing history assumptions; may treat ordinary file content edits as structural changes | Use revision/ancestry and diff semantics, distinguish worktree/staged/history; configurable project sources without extension lock-in; classify unavailable history as UNKNOWN/BLOCKED; test same-commit doc updates, shallow clones, worktrees, deletion/rename and custom source types; warnings are signals, not proof. |
| init-aisdd-project.py | Copies all templates; refuses existing docs directory (good safety default) | Preserve non-overwrite; add optional Core/Starter/Recovery profiles, dry run and explicit conflict reporting; no silent migration of existing projects. |
| CONTRIBUTING | Core rule evidence policy allows one of several evidence types and maintainer judgment | Preserve human ownership, evidence thresholds and early-stage exceptions; clarify severity-proportional proof, independent review, release blocking, incident exception and public/private evidence boundaries. |
| CHANGELOG | Only initial v0.1.0 skeleton recorded; current release policy not formalized | Keep history, record approved changes and migration instructions; do not assign new version before validation. |
| Tutorials 01–04 + README | Good short examples but gate evidence, verified revision, release vs implementation and safe recovery absent from cycle examples | Add concise evidence-based checks and safe next task; align with canonical workflow, preserve low friction. |
| Example folders | Four example trees each have 13 very small files; sampled entrypoints and next tasks are placeholders, conflicting with examples README's quality rule | Mark skeletons as such or replace with filled end-to-end examples after approval; do not claim dogfooding based on placeholders. |
| HANDOFF_EXAMPLE | Good current state and unknowns; lacks revision, evidence and publication status | Add minimal revision and evidence pointer, keep history separate. |
| Casa em Dia reports | Conversation-informed baseline and document-only audit explicitly lack source inspection; document consistency score not source-code snapshot accuracy | Preserve provenance; separate document consistency, source snapshot accuracy and operational acceptance metrics; never relabel prior observations as runtime evidence. |
| DOGFOODING_METRICS and PML | Existing handoff, context, cross-AI, missing-info and Recovery metrics are valuable | Retain; add gate execution coverage, escaped defects, critical debt aging, verification/rework time, operational performance, cost and adoption friction; distinguish short prompt from safe execution; define denominator, scope, baseline and sampling. |
| REAL_PROJECT_PLAYBOOKS | Good real-project adoption paths | Add measured pilot only after validated and sanitized evidence; preserve existing case limitations. |

### Proposed tooling scope (not implementation)
No new mandatory dependency, agent framework or paid provider. A minimal Core project may store risk, applicable acceptance evidence and gate status in existing task/handoff files. Mature projects may automate checks and machine-readable evidence, with the same semantics. Local scripts must never treat absence of Git history, hidden files or unrun tests as PASS. Add test fixtures for intentionally stale docs, same-commit doc updates, invalid/empty task, missing critical gate, valid N/A and Core vs Standard profiles. Measure false positives and time cost. Do not attempt to prove semantic truth by regex or timestamp alone.

### M0.3 status
Static gap mapping complete for scripts, tutorial/governance files and sampled example content. NOT RUN for tool behavior and metrics; exact fixture execution and full editorial/sample expansion remain validation tasks. M0.4 will consolidate preserve/update/new/retire decisions and acceptance, including all proposed principles, evidence levels and CMAR. No normative edits or release yet.

## M0.4 — Consolidated compatibility decisions (2026-12-01)
The earlier example sample was expanded: all 52 skeleton files have 13 distinct blob SHAs (each repeated in four example folders); all 13 unique contents were read. This confirms four identical generic skeletons, not four validated software examples. Longer adoption guides and FAQ were inspected by relevant sections. M0 is a completed static compatibility mapping, not proof of implementation correctness, full editorial reconciliation or empirical validation. License and attribution unchanged.

| Proposal | Decision | Canonical owner and implementation | Acceptance evidence |
|---|---|---|---|
| E01 verified repository memory | UPDATE | Manifesto, principles, current-state and evidence references (M3) | Current/deployed/accepted states distinguished; conflicting source/doc claims reported, not silently reconciled. |
| E02 current truth vs history | UPDATE | NEXT_TASK, HANDOFF, maintenance and index (M3) | One bounded active package, historical decisions and evidence linked separately; no arbitrary mandatory line limit. |
| E03 traceability | UPDATE | Task/acceptance/product spec, response format (M2/M3) | Requirement, impacted code/contracts, relevant checks and evidence linked; optional detail scales with risk. |
| E04 security gate | NEW enforceable rule using existing guidance | Workflow, guardrails, task/acceptance, response format (M1) | Low/high-risk examples; server-side authorization/secret/privacy checks when relevant; missing critical evidence blocks release. Emergency containment cannot silently bypass mandatory minimum safeguards. |
| E05 quality gate | NEW enforceable rule using existing checks | Workflow, test strategy, acceptance, response format (M2) | Failed required test blocks; existing failing tests remain visible, preserved or explicitly replaced with equivalent behavior coverage; effective integration checks as applicable. |
| E06 architecture | UPDATE | File growth, architecture, refactor and ownership (M4) | Demonstrate detection of ambiguous ownership/overrides; safe extraction and contract parity; no universal line counts or stack commands. |
| E07 independent review | UPDATE | Multi-AI guidance, audit/recovery and CMAR (M4) | Same snapshot, initially independent findings, bounded counterarguments, evidence and unresolved decisions; independent human allowed. |
| E08 release/recovery | NEW workflow capability | Workflow and engineering guardrails (M4) | Separate pre-release gates, release identity, post-release checks and incident-safe recovery; no automatic rollback to known exposure. |
| E09 debt | UPDATE | Known issues, ADRs and governance (M4) | Stable findings, severity, owner/status, risk acceptance and traceability; no automatic deletion. |
| E10 operational and nonfunctional behavior | UPDATE | Product/architecture/guardrails/metrics (M1/M2/M5) | Relevant workload, latency, correctness, cost and user experience measured; no invented gains. |
| E0–E5 | NEW classification | Anti-hallucination and response format (M2) | Evidence level per claim with source/revision/environment, method, limits; no automatic confidence score. |
| Five pillars | ORGANIZE, not rewrite | Manifesto/navigation (M6) | Map existing P1–P10 without silently renumbering or weakening; concise onboarding preserved. |
| CMAR | NEW named protocol, provisional | Independent review and governance (M4) | Default one reply round, stop conditions; no model lock-in, no forced consensus, confidentiality. |
| Redundant prompts and skeleton examples | MERGE or RELABEL, no deletion yet | Templates, examples, adoption and translation (M6) | Existing entrypoints remain functional; no placeholder claimed as tested case; no duplicate authoritative rule. |
| Scripts | UPDATE incrementally | Profile-aware checks, safe init, drift detection (M3/M6) | Synthetic fixtures and reproducible tests; no overwrites or falsely green checks; no mandatory dependency. |

### Decision order and dependency
M1 security-by-specification plus proportionate Security Gate first. M2 Quality Gate, traceability and evidence classification. M3 verified memory and lightweight checks. M4 architecture, CMAR, debt, release and recovery governance. M5 measured pilot across multiple task types; M6 reconcile canonical documentation, templates, scripts, translations and changelog, then propose version and migration for human approval. Each is a bounded work package with explicit acceptance, no parallel normative rules. For urgent confirmed exposure in a private project, execute scoped containment independently rather than wait for this roadmap.

### M0 exit and next task
PASS E1: inventory, core, templates, relevant guides, all unique skeleton docs, tooling and governance mapped; E0/E1 only for proposed effectiveness. NOT RUN: script behavior, end-to-end examples, cross-AI continuation and pilot measurements. M0 static mapping completed; M1 next. Full editorial/link reconciliation and validation remain M6/M5 responsibilities. No new version, no normative changes yet. Preserve current license, human governance, minimum context, progressive adoption, vendor/stack independence and existing valid contracts. Do not publicize private pilot evidence.
