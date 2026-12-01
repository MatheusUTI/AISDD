# M1 — Security by design and Security Gate: implementation evidence

Date: 2026-12-01. Review branch docs/evidence-driven-evolution-2026-12, PR #25. M0 baseline 343e8764f4d25081d7435a083b22885d276ccb05; M1 initial implementation 3bf7912114b40c30e54e08f552002c259c6a3073. Status: candidate methodology implemented, static verification only, awaiting independent and empirical review; not a new released version.

## Scope and authority

M1 implements approved security-by-specification and a mandatory risk-proportionate Security Gate. It uses the existing Engineering Guardrails as the canonical detailed rule, referenced by principles, workflow, response format, project rules, task, acceptance, product/architecture templates, prompts and adoption guides. Existing project copies do not automatically inherit changed templates. For migration, merge the compact security rules and relevant task fields, preserve project-specific rules and historical evidence, and test a bounded cycle before adopting further automation. No mandatory new project files, paid tools, vendor or stack. Project rules remain usable offline. M2 Quality Gate and E0–E5 evidence classification, M3 tooling and continuity, M4 full CMAR/recovery, M5 empirical pilot, M6 release/translation reconciliation remain separate.

## Actual static checks

Re-read all 16 changed files from GitHub at the exact initial M1 commit, not from a proposed diff. 12/12 programmatic content assertions passed:
1. Exact draft PR head.
2. All seven control-family identifiers in canonical guardrails.
3. All five control outcomes defined.
4. Overall gate cannot be waived.
5. Critical blockers preserved in canonical and local rules.
6. Pre-release and post-release validation distinguished.
7. Core rule, entrypoint and task record present.
8. All three implementation prompts reference local project rules.
9. New task defaults to NOT RUN, not PASS.
10. Product and architecture security inputs present.
11. English/Portuguese adoption references use the canonical guardrails anchor.
12. Core uses existing task/handoff, no new mandatory artifact.

These are static presence/consistency assertions, not tests of AI adherence, actual security controls or certification. Follow-up alignment removes the conflict between a critical blocker and safe authorized independent investigation; no unsafe action may continue. Full prompt/editorial reconciliation remains planned.

## Synthetic policy walkthrough (manual specification review, no software executed)

| Scenario | Evidence and required result under candidate policy |
|---|---|
| Isolated cosmetic change | Review affected diff and scope, document justified non-applicability of technical controls; gate PASS only with scope evidence, not by default. |
| Public API with role checks | High risk: effective authorization and negative tests required; a missing or failed test blocks publication. |
| Required secret not configured | BLOCKED; no publication, no exposure of secret values. Safe preparation may continue. |
| Preview with real sensitive data | Treat as exposure; verify actual environment and credential/data isolation before enabling access. Unknown critical isolation blocks. |
| Advisory noncritical finding | Keep actual outcome visible; only explicit owner/approval, rationale, mitigation and review date allow residual risk acceptance. Required controls cannot be reclassified to evade gate. |
| Confirmed critical exposure | Bounded authorized urgent containment; minimum applicable safeguards, verify effect; no restoration of a known vulnerable release. |
| Existing project with no extra security document | Core task/rules/handoff sufficient if evidence meets risk; high-risk controls cannot be omitted because project is small. |
| Tests passed in isolation but live candidate unverified | Separate release authorization and target check; never report operational acceptance based on isolated tests. |

Walkthrough checks rule interpretation, not empirical outcomes. No live project data, private pilot findings, secrets or proprietary code included. OWASP sources checked 2026-12-01: https://top10.owasp.org/2025/ (awareness), https://asvs.owasp.org/ (ASVS 5.0.0, verification reference); no claim of universal compliance.

## Acceptance and handoff
PASS for initial static content assertions; follow-up consistency verification recorded separately if executed. NOT RUN for cross-model continuation, empirical adoption, automated policy enforcement, runtime security and release acceptance. Independent review and measured pilot still required for normative release. Security requirements are in the draft framework; no merge, tag or release created. Next bounded package: M2 — Quality Gate, traceability and evidence levels; preserve distinct security decisions and no critical bypass. Later M3/M6 add profile-aware tooling and reconcile all older entrypoints. Existing project remediation may continue separately.

## Continuation checkpoint — 2026-12-01
Follow-up commit c2653268869410f6fc5720d550d06665fd1d7995 re-read from GitHub: 6/6 static checks passed (draft head; critical-unknown policy; response/entrypoint; prompt alignment; EN/PT migration guidance; evidence record). Together with the 12 initial assertions, 18/18 static content checks passed across the two revisions; eight manual policy scenarios reviewed. No empirical adherence, runtime or independent review performed. M0 static mapping and M1 candidate implementation complete; M2 (Quality Gate, requirement-to-test traceability and E0–E5 classification) is the exact next methodology package. Preserve M3–M6, PR #25 draft, no merge or release. Development is paused here at the owner's request while a separate project capability is specified. Resume by reading this record and M0_COMPATIBILITY_REVIEW.md, verifying current branch/main and approval boundaries. No private project detail is included here.
