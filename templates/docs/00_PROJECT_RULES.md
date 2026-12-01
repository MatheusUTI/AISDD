# 00 — Project Rules

This file contains permanent rules for the project.

## Invariants

- Do not remove existing functionality.
- Do not change the stack without explicit approval.
- Do not rewrite entire files unless necessary.
- Change only files required for the task.
- Preserve existing contracts.
- Keep the project buildable.
- Never invent entities, tables, routes, endpoints, or contracts.
- Prefer safe extraction over large refactors.
- Separate responsibilities.
- Execute one task per cycle.

## Security by design and Security Gate

- Before implementation, identify risk, affected data/trust boundaries, authorization rules and applicable security checks. Block unsafe actions on critical unknowns.
- Every implementation cycle must record a Security Gate before acceptance/publication, even for low-risk changes. In Core, use the task and handoff; no extra file is required.
- Review applicable backend authorization and isolation, secrets/dependencies, input/output/integrations, configuration, failure behavior, logging/recovery and AI boundaries. Use safe fixtures, negative tests and independent review for high-risk changes.
- Record risk, scope, check outcomes (PASS / FAIL / NOT RUN / BLOCKED / NOT APPLICABLE with reason), revision/environment and evidence references. Never expose secret values or private data in evidence.
- Required failed or unverified controls and known critical exposures block release; no critical bypass. Noncritical advisory residual risks require explicit human approval, owner, mitigation and expiry/review date. Never relabel failure as PASS.
- Overall Security Gate is PASS / FAIL / NOT RUN / BLOCKED; it cannot be waived. Publish only when authorized and required checks pass. Verify the published revision separately.
- Use risk-proportionate controls and preserve usability, performance and existing safe contracts. Reference the AISDD Engineering Guardrails for fuller guidance; adapt controls to this project's stack and actual risks.

## Documentation rules

Update documentation when changing:

- behavior;
- architecture;
- public contracts;
- file structure;
- business rules;
- testing strategy;
- known issues.

## AI response rules

Every response must include:

- Objective
- Files changed
- Contract impact
- FACTS
- ASSUMPTIONS
- UNKNOWNS
- RISKS
- Acceptance status
- Updated handoff
