# AISDD AI Response Format

Every AI response that changes a project should use the following structure.

## Objective

State the task objective in one or two sentences.

## Files changed

List changed files and why each file changed.

## Contract impact

State whether the change affects public contracts, APIs, schemas, rules, file formats, routes, or user-facing behavior.

## FACTS

List information directly observed in the repository.

## ASSUMPTIONS

List assumptions adopted during the task.

## UNKNOWNS

List missing information.

If critical information is missing, stop the affected unsafe action and record the blocker. Identify it with:

```txt
MISSING INFO
```

## RISKS

List possible regressions or impacts.

## Acceptance status

State whether acceptance checks passed, failed, or were not run.

For every implementation cycle, report Security Gate status (PASS / FAIL / NOT RUN / BLOCKED), the risk and scope, applicable check results and evidence references, reasons for NOT APPLICABLE controls, and any release blocker. Distinguish implemented, validated and published states. Required failed or unverified security controls block publication. Keep low-risk reports concise and never disclose secrets. See [Engineering Guardrails](../docs/ENGINEERING_GUARDRAILS.md#security-by-design-and-security-gate).

## Updated handoff

Provide a short continuation summary suitable for `docs/07_HANDOFF.md`.
