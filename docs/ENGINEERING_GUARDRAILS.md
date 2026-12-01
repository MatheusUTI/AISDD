# Engineering Guardrails for AI-Assisted Software

AISDD exists because generating code is no longer the hard part of many software projects.

The hard part is keeping the project understandable, testable, secure, traceable, and maintainable after many AI-assisted changes.

This document defines engineering guardrails for projects where AI can produce large amounts of code quickly.

## Core principle

```txt
Code generation is not software engineering.
```

AI can accelerate implementation, but it does not remove the need for:

- architecture;
- automated and manual validation;
- regression control;
- security review;
- data protection;
- operational responsibility;
- long-term maintainability.

A change that works in a demo can still be unsafe, unmaintainable, slow, legally risky, or impossible to operate.

## What AISDD rejects

AISDD rejects unmanaged "vibe coding" for long-running projects.

In this context, unmanaged vibe coding means:

- asking the AI to implement features without project rules;
- accepting code only because it appears to work once;
- skipping tests and regression checks;
- allowing the AI to rewrite broad areas without boundaries;
- ignoring architecture and file responsibilities;
- deploying code without security and data review;
- treating AI output as someone else's responsibility.

AISDD does not reject experimentation.

AISDD rejects shipping unreviewed, untraceable, and unvalidated code as if it were production-grade engineering.

## Human responsibility rule

The person or team that places AI-generated code into use is responsible for that code.

```txt
The AI may generate the code.
The human owns the decision to accept, run, publish, or deploy it.
```

Do not treat hallucination, tool output, generated code, or copied examples as an excuse for broken behavior, data loss, security issues, privacy violations, or operational damage.

## Technical debt created by AI

AI-assisted technical debt often appears when code is generated faster than the project can validate it.

Common symptoms:

- features work only in the happy path;
- no automated tests cover the new behavior;
- manual testing becomes the only validation strategy;
- new changes repeatedly break previous features;
- files grow without clear responsibility;
- business rules are duplicated in multiple places;
- performance problems are hidden by small local datasets;
- security assumptions remain undocumented.

A feature is not complete only because it runs once.

A feature becomes acceptable when its expected behavior, risks, tests, and handoff are clear.

## Regression control

Every AI-assisted change should answer:

1. What existing behavior could this break?
2. What acceptance checks prove it still works?
3. What tests or manual checklist were run?
4. What was not tested?
5. What should the next session know?

For AISDD projects, connect this to:

- `docs/05_ACCEPTANCE_CHECKS.md`;
- `docs/10_TEST_CHECKLIST.md`;
- `docs/11_TEST_STRATEGY.md`;
- `docs/07_HANDOFF.md`;
- the universal AI response format.

If the project has no automated tests yet, the AI must not pretend it is fully validated.

It should explicitly say what was manually checked and what still requires future automated coverage.

## Architecture guardrails

Before accepting broad AI-generated code, verify:

- which module owns the behavior;
- whether the change respects existing file responsibilities;
- whether public contracts changed;
- whether data schemas changed;
- whether the implementation duplicates existing logic;
- whether the solution is simple enough for future maintenance;
- whether the change should be split into smaller tasks.

Prefer small, reviewable changes.

AISDD should make the AI operate inside project boundaries, not discover architecture by accident.

## Performance and scale guardrails

AI often writes code that works on small examples but fails at real scale.

Review for:

- repeated database queries inside loops;
- unnecessary linear scans over large datasets;
- unbounded memory growth;
- slow imports or exports;
- blocking calls in UI or request flows;
- missing indexes;
- missing pagination;
- hidden assumptions about small data volume.

If performance matters, record expected data volume and constraints in:

- `docs/01_PRODUCT_SPEC.md`;
- `docs/02_ARCHITECTURE.md`;
- `docs/05_ACCEPTANCE_CHECKS.md`.

## Concurrency and data consistency

AI-generated logic is often linear.

Real systems are not always linear.

Review for:

- race conditions;
- duplicate submissions;
- non-atomic updates;
- conflicting writes;
- missing transactions;
- stale state;
- inconsistent cache behavior.

If the system handles money, stock, reservations, scheduling, logistics status, or any shared resource, concurrency must be treated as a first-class risk.

## Security by design and Security Gate

Security is a cross-cutting AISDD requirement, not a final hardening phase or an optional maturity layer.

**Every implementation cycle must assess security impact before changes and record a Security Gate before acceptance/publication.** The depth is proportional to risk, exposure and the consequences of failure, not the size of the codebase or the adoption kit. A documentation-only or isolated cosmetic change may record a brief scope assessment and justified non-applicability of technical controls. A small application handling sensitive data may require substantial verification. No additional document, paid tool, second AI subscription or technology stack is universally required.

### Security in the specification

Before implementation, establish the affected assets and data sensitivity, trust boundaries, actors and permitted actions, credible abuse cases, deployment environments, failure behavior and security acceptance criteria. Consider the actual user journey and relevant latency, usability, reliability and cost constraints. Do not silently weaken security or existing contracts to meet performance goals; measure alternatives. If a critical security requirement or authorization is missing, apply MISSING INFO to the affected unsafe action. Safe investigation and unrelated authorized work may continue, but release remains blocked until the applicable requirement is satisfied.

### Risk and minimum scope

| Risk | Typical scope (examples, not automatic classification) | Minimum evidence |
|---|---|---|
| Low | Isolated presentation or documentation change, no changed trust boundary or sensitive data flow | Confirm scope, review relevant diff/configuration and applicable checks; justify exclusions. |
| Elevated | New external input, dependency, integration, data flow or exposed functionality | Identify threats and required controls; run relevant positive and negative checks in controlled environment; verify affected existing contracts. |
| High | Authentication or authorization, sensitive data, administrative operations, destructive changes, public exposure of privileged services, high-impact deployment or migration | Explicit trust/permission matrix and abuse cases; verify effective backend and data controls, negative tests, environment separation and failure behavior; obtain qualified independent review and human release authorization. |

Risk may be raised after implementation or review; reevaluate the gate. Unknown critical exposure cannot be categorized as low risk. Independent review can be performed by a qualified human or another AI with appropriate evidence and human accountability; it is not proof on its own.

### Applicable control families

Select controls based on scope and threats. Use existing project acceptance and test artifacts.

| ID | Control family | Examples of required evidence when applicable |
|---|---|---|
| SG-01 | Identity, authentication, sessions and authorization | Verify backend enforcement for each affected action, role and resource. Test anonymous, invalid, expired/revoked and insufficient-permission cases. UI visibility is not authorization. |
| SG-02 | Data isolation and privacy | Verify tenant/user/environment scope, least privilege, storage access, collection/retention and backup exposure; test cross-boundary denial. |
| SG-03 | Secrets and supply chain | Inspect changed files/configuration and relevant history/artifacts for secrets; verify scoped credentials, dependency provenance and appropriate vulnerability checks. Never put secret values in evidence; handle detected exposure as an incident. |
| SG-04 | Input, output, integration and file boundaries | Validate format, size and domain rules; use safe queries and context-appropriate output encoding; restrict uploads, outbound destinations and unsafe execution. Test invalid input and abuse cases. |
| SG-05 | Configuration, release and failure behavior | Check target environment and access boundaries, secure defaults, failure handling, concurrency/replay/rate constraints where relevant; do not invoke state-changing live operations merely to test them. |
| SG-06 | Security logging, integrity and recovery | Verify sensitive-data redaction, accountable events, relevant alerting, integrity checks and recoverability; avoid restoring known-vulnerable releases. |
| SG-07 | AI-specific boundaries | When applicable, treat model output and external content as untrusted, test prompt injection and unauthorized tool actions; restrict privileges and validate outputs. |

Use [OWASP Top 10:2025](https://top10.owasp.org/2025/) as an awareness reference and [OWASP ASVS 5.0.0](https://asvs.owasp.org/) as a web application verification reference. Choose domain-specific standards for mobile, desktop, embedded, infrastructure or other systems where appropriate. AISDD does not claim certification or full ASVS compliance from this checklist. Pin any selected standard/version and applicable requirements in the project.

### Gate decisions

Record each applicable check's ID, requirement, required/advisory classification, outcome, evidence reference (revision or change identity, environment, method and result), and limitation. No raw credentials, private datasets or sensitive logs in public artifacts. An assertion that a check was done is not evidence; use actual review findings, test output or another suitable verifiable record.

| Outcome | Meaning |
|---|---|
| PASS | The defined control was verified for the stated scope. |
| FAIL | Evidence shows that the control is not satisfied. |
| NOT RUN | A defined check has not been executed. |
| BLOCKED | Necessary access, environment, evidence or decision is unavailable. |
| NOT APPLICABLE | A particular control does not apply; provide the scope-based reason. |

The overall Security Gate is mandatory, even if all technical checks are genuinely NOT APPLICABLE. Overall PASS requires documented scope and evidence for required applicable controls; the overall gate itself cannot be waived as NOT APPLICABLE. Required FAIL, NOT RUN or BLOCKED prevents acceptance as release-ready and publication. A known critical exposure or unverified critical control cannot be waived. A noncritical residual risk may be accepted only if the control is genuinely advisory, with explicit human owner/approval, rationale, compensating measures, expiry or review date and remediation task. Never reclassify a required control merely to obtain PASS. Keep the actual outcome visible; risk acceptance is not a passing test.

The gate applies before distribution, deployment or enabling access to sensitive systems, including exposed previews; a restricted review artifact or isolated synthetic test is not a production release. If review branches themselves expose real data or run privileged code, protect them before creation. Verify the identity of the candidate and target. After deployment, verify the published revision separately; pre-release tests do not establish operational acceptance.

### Urgent containment

Confirmed serious exposure can be fast-tracked as its own authorized, bounded task. Do not wait for the entire audit. Define minimum safety checks and blast radius, use safe evidence, verify the containment, and choose a secure forward-fix or recovery path. If deployment is blocked, record the blocker and consider independently authorized reversible containment. Never silently disable required checks, run destructive probes in production, disclose secrets, or restore a known vulnerable release. Human authorization remains necessary for release or sensitive operational changes.

### Compact record (Core-compatible)

```text
Security scope: <changed behavior, assets and boundaries>
Risk: <low / elevated / high, rationale>
Required checks: <ID, expected result, actual outcome, evidence>
Excluded controls: <reason>
Residual risk: <none or owner/approval/expiry and action>
Security Gate: PASS / FAIL / NOT RUN / BLOCKED
Release: permitted by security gate only / blocked; separate human decision
```

Keep this in the active task, acceptance record and short handoff using references rather than duplicate text. Add a dedicated security document only if useful. Existing quality and regression requirements still apply; the Security Gate never substitutes for them.

## Security guardrails

Use these practical checks when applicable to the Security Gate:

- no secrets, passwords, API keys, or tokens are hardcoded;
- secrets are stored in environment variables or a proper secret manager;
- `.env` files are not committed;
- authentication and authorization are explicit;
- user input is validated and sanitized;
- database queries use safe parameterization;
- file uploads are restricted and validated;
- logs do not expose sensitive data;
- infrastructure is not copied from insecure local defaults;
- destructive scripts are not run outside isolated environments.

For risky execution, prefer containers, disposable environments, or other isolation mechanisms.

Never run unknown AI-generated scripts with elevated permissions unless the contents and consequences are understood.

## AI-specific security guardrails

If the application uses an LLM as part of its runtime behavior, also review:

- prompt injection;
- prompt leaking;
- unsafe tool calling;
- user-controlled text passed directly into system instructions;
- model outputs treated as trusted data;
- hidden instructions inside documents, emails, comments, or uploaded files;
- lack of separation between user content and system/developer instructions.

User input should be treated as untrusted.

AI output should also be treated as untrusted until validated.

## Privacy and compliance guardrails

Privacy is not a final polish step.

Projects that store personal or operational data should define early:

- what personal data is collected;
- why it is collected;
- where it is stored;
- how it can be exported;
- how it can be deleted;
- what is logged;
- what backups contain;
- who can access the data;
- how incidents would be investigated.

For LGPD-like requirements, the project should avoid spreading personal data across uncontrolled tables, logs, caches, and external services without traceability.

AISDD does not replace legal review, but it should make privacy assumptions visible.

## Multi-model review

For important changes, especially security-sensitive or production-facing changes, use more than one review pass.

Example:

1. One AI implements under AISDD constraints.
2. A second AI reviews for architecture, security, tests, and hidden assumptions.
3. The human accepts, rejects, or narrows the change.
4. Findings are recorded in `docs/07_HANDOFF.md`, `docs/08_KNOWN_ISSUES.md`, or `docs/06_DECISIONS_LOG.md`.

Multi-model review is not a substitute for expertise.

It is a way to reduce blind spots.

## Minimum checklist before production use

Before treating an AI-assisted change as production-ready, confirm:

- [ ] Scope was limited to one task.
- [ ] Changed files match documented responsibilities.
- [ ] Acceptance checks were defined and executed.
- [ ] Automated tests were added or the lack of tests was documented.
- [ ] Manual regression checklist was run when needed.
- [ ] Security Gate passed for the exact candidate and intended exposure; required checks have evidence and exclusions have reasons.
- [ ] User input and AI input boundaries were reviewed.
- [ ] Performance assumptions were reviewed against realistic data volume.
- [ ] Data/privacy implications were documented.
- [ ] Handoff was updated.
- [ ] Known risks were recorded.

## AISDD interpretation

AISDD does not aim to make AI coding slower for its own sake.

AISDD aims to prevent AI from making unsafe speed look like progress.

```txt
Fast code is useful.
Traceable, tested, secure, and maintainable software is the goal.
```
