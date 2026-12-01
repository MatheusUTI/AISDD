# AISDD Workflow

AISDD uses short, controlled execution cycles.

## Universal cycle

1. Read `docs/START_HERE.md`.
2. Load only the required documents.
3. Define the task scope, security impact, risk and applicable security acceptance criteria before implementation.
4. Execute one task within the agreed boundaries.
5. Validate acceptance checks and record the mandatory risk-proportionate Security Gate (see [Engineering Guardrails](../docs/ENGINEERING_GUARDRAILS.md#security-by-design-and-security-gate)).
6. Do not publish a candidate with a failed, unexecuted or blocked required security check. Keep implementation, validation and release status distinct.
7. Update affected documentation and `docs/07_HANDOFF.md` with evidence and remaining blockers.
8. Release only when authorized and all applicable required gates pass; verify the published state separately if released. End the cycle.

## Reading hierarchy

### Simple task

Read:

- `00_PROJECT_RULES.md`
- `04_NEXT_TASK.md`
- `07_HANDOFF.md`
- `09_FILE_INDEX.md`

Use the task itself for compact security criteria and evidence in Core; load additional security context only when risk requires it.

### New feature

Read:

- `01_PRODUCT_SPEC.md`
- `02_ARCHITECTURE.md`
- `04_NEXT_TASK.md`
- `05_ACCEPTANCE_CHECKS.md`

### Critical change

Read:

- `00_PROJECT_RULES.md`
- `02_ARCHITECTURE.md`
- `03_CURRENT_STATE.md`
- `05_ACCEPTANCE_CHECKS.md`
- `06_DECISIONS_LOG.md`

### Testing task

Read:

- `10_TEST_CHECKLIST.md`
- `11_TEST_STRATEGY.md`

## Cycle constraints

- One task per cycle.
- No unnecessary rewrites.
- No invented contracts.
- No silent architecture changes.
- No undocumented behavior changes.
- No unrelated cleanup.
