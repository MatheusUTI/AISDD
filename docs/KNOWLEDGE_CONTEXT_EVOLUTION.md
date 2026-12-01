# AISDD evolution — Knowledge and Context Engines

- Recorded: 2026-12-01
- Status: strategic direction approved by the project owner; implementation deferred.
- Reference: [Graphify](https://github.com/Graphify-Labs/graphify)
- Resume point: P1 — read-only evaluation and baseline in Fluxo.

## Objective

Evolve AISDD from a documentation-driven methodology into a progressively executable framework that provides technical mechanisms for evidence-based project memory, scoped context, impact analysis, safe execution and cross-agent continuity. Preserve the existing lightweight Markdown adoption path and avoid vendor or stack lock-in.

## Target pillars

| Pillar | Responsibility |
|---|---|
| Specification | Approved requirements, business rules and decisions |
| Knowledge | Observed code, dependencies, contracts, tests and provenance |
| Context | Task-specific evidence and mandatory constraints |
| Execution | Controlled task scope and incremental changes |
| Governance | Acceptance, regression, security and performance gates |
| Continuity | Versioned handoff across sessions and agents |

## Design principles

- Approved specification defines intended behavior; source code evidences implemented behavior; inferred relationships are hypotheses. Never silently overwrite one with another.
- Prefer deterministic, local analysis (AST, Tree-sitter, Git) where feasible; reserve AI for semantic tasks, with provenance and review.
- Record source paths, spans, revision, extraction method and confidence for graph relations. Track staleness; never treat an incomplete graph as exhaustive.
- Keep source verification, required documents and acceptance checks; the graph accelerates navigation rather than replacing validation.
- Reuse open-source components where appropriate. Graphify is a candidate, not a mandatory dependency. Audit pinned versions, transitive licenses, attribution, security and data exposure before adoption. Graphify's repository declares Apache-2.0; AISDD is AGPL-3.0-only.
- Preserve security from specification through a Security Gate before publication, and protect performance. Exclude secrets and sensitive operational information from shared indexes; no mandatory paid or external service.
- Keep adoption proportional to project maturity and preserve existing functionality.

## Proposed roadmap (not started)

- [ ] P1: Evaluate Graphify on Fluxo in read-only mode; establish baseline and compare against normal AISDD workflow.
- [ ] P2: Prototype automatic incremental indexing, versioned graph schema and freshness checks.
- [ ] P3: Link requirements, business rules, ADRs, code, contracts and tests with provenance.
- [ ] P4: Generate pre-change impact analysis and identify uncertain or missing relationships.
- [ ] P5: Generate bounded task-specific context, preserving mandatory rules.
- [ ] P6: Detect possible documentation/code drift and missing traceability; require review for semantic claims.
- [ ] P7: Integrate governance, Security Gate, regression and performance checks.
- [ ] P8: Evaluate portable CLI and multi-agent integration.
- [ ] P9: Optional interactive knowledge visualization.

Before implementation, review the entire existing AISDD framework and reconcile this direction with its workflow, adoption layers, anti-hallucination policy and previously approved security/performance principles. Sequence and architecture remain proposals subject to evidence.

## Validation

Use Fluxo as the initial real-world pilot. Compare matched tasks with and without the graph: context size, retrieval accuracy and coverage, false or missed impact links, freshness, indexing latency, regressions, handoff accuracy and cross-agent continuation. Follow the existing dogfooding minimum validation window before changing core rules. Define a proposed Knowledge Maturity Level (KML) complementary to Prompt Maturity Level (PML), but do not claim improvement before measurements. No production changes or tests have been performed as part of this decision record.

## Resume instructions

Start by reading this record, the existing framework workflow, roadmap and dogfooding metrics. Audit the current methodology end-to-end and design P1 as a bounded read-only experiment. Do not start P2 before reviewing P1 evidence. No implementation is authorized by this record alone.
