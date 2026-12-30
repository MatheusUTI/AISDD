# Optional AI tooling pilot — context efficiency

Status: proposed advanced adoption pattern (2026-12-30). Not a Core AISDD requirement or a production dependency. Follow [engineering guardrails](ENGINEERING_GUARDRAILS.md), the project's rules, task, handoff and acceptance checks first. Any agent must work without these third-party tools.

| Tool | Role | Safe initial scope |
|---|---|---|
| [Graphify](https://github.com/Graphify-Labs/graphify) | Structural graph for focused context retrieval | Local code-only graph; inspect actual source and tests before changing behavior. |
| [RTK](https://github.com/rtk-ai/rtk) | Compact routine terminal output | Explicit CLI for read-only inspection; raw output and real exit status for failures, tests and evidence. |
| [Ponytail](https://github.com/DietrichGebert/ponytail) | Minimal implementation discipline | Reuse existing code, choose smallest complete change; never skip requirements, security, accessibility, regression or documentation. |

## Adoption

1. Baseline revision, task and tests without tools.
2. Review upstream version, license and dependencies. Pin reviewed versions in an isolated user-tool environment outside production dependencies.
3. Add concise project-level guidance in AGENTS.md or existing agent entrypoint. Preserve rules and file map; ignore local graph outputs in Git.
4. Prefer source-oriented Graphify CLI (`graphify extract . --code-only`, `graphify cluster-only . --no-label`, scoped `graphify query ... --budget 1200 --depth 2` on a version supporting these options). Audit scope and `.graphifyignore`; exclude secrets, operational/personal data, generated code and irrelevant roots. No external semantic extraction, cloud graph storage or API keys by default. Treat unsupported languages, dynamic wiring and stale graphs as unknowns.
5. Prefer explicit RTK CLI for routine read-only commands; inspect raw outputs for failures or safety-critical evidence. Do not repeat side-effectful commands to recover output. Avoid daemon/proxy, automatic rewriting and unreviewed hooks.
6. Apply Ponytail as an optional implementation/review heuristic subordinate to specifications; review any official plugin/hook separately.
7. Fall back to ordinary shell/search if a tool is missing, stale, inaccurate or in conflict. Expand adoption only when the pilot shows net benefit.

## Evaluation

Compare equivalent tasks (localization, diagnosis and implementation) on the same model, revision, scope and acceptance criteria in fresh sessions. Track wall time, peak memory, visible token usage, tool-estimated savings separately, repeated commands, diff size and actual acceptance/regression results. Short responses or RTK estimates do not demonstrate lower provider quota use. Avoid services, deep semantic extraction and parallel agents on constrained machines.

Record tested versions, limitations, failures, scope and next steps in the project handoff. No tool result overrides specifications or source. Remove optional guidance/config and stop using the tools to roll back without affecting the product.

This is an unbenchmarked pilot, not a measured gain. Promote beyond an optional pattern only after framework validation and maintainer review.
