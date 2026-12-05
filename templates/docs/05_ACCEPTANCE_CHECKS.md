# 05 — Acceptance Checks

Use this checklist before accepting any change.

## General

- [ ] Only one task was executed.
- [ ] No unrelated files were changed.
- [ ] Existing functionality was preserved.
- [ ] No contracts were invented.
- [ ] Documentation was updated if needed.
- [ ] Handoff was updated.

## Build

- [ ] Project builds successfully, if applicable.
- [ ] No obvious syntax errors were introduced.

## Tests

- [ ] Relevant tests were run, if available.
- [ ] Manual checks were performed, if needed.
- [ ] Known limitations were documented.

## Security Gate (mandatory, risk-proportionate)

- [ ] Security scope and risk were assessed before implementation.
- [ ] Applicable required controls, including negative tests where relevant, were verified for the candidate.
- [ ] Each check has a result and evidence reference; NOT APPLICABLE controls have reasons.
- [ ] Known critical exposures and required FAIL / NOT RUN / BLOCKED checks prevent release.
- [ ] Residual advisory risk has explicit human approval, owner, mitigation and expiry/review date when relevant.
- [ ] Overall Security Gate status and separate release decision are recorded; no credentials or sensitive data are exposed.

Record actual results in the active task or linked evidence. A checked box alone does not prove the control.

## AI discipline

- [ ] FACTS were separated from ASSUMPTIONS.
- [ ] UNKNOWNS were listed.
- [ ] RISKS were listed.
