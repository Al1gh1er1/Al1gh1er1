# Al1gh1er1

Security tooling and LLM agent infrastructure. Everything here is built around one idea:
**an agent must be able to prove what it did, and a long audit must survive being interrupted.**

## Projects

### [SiteCheck](https://github.com/Al1gh1er1/sitecheck-audit-tool) - open-source website audit tool
Fast technical audit of a site: speed and SEO issues scored 0-100, ready to send as a report.
One file, zero dependencies, JSON or text output, English/Russian, npm CLI.
`node audit-site.mjs example.com`

### [pentest-agent](https://github.com/Al1gh1er1/pentest-agent) - autonomous pentest agent
The LLM plans the vector, Docker tool images execute it on an isolated network, SQLite keeps the run
state so an audit can be paused and resumed. Scope is locked to `targets.allow`.
Six bash tools: start / status / pause / continue / skip / report. ~4400 unit tests, CI on every push.

### [blackbox-harness](https://github.com/Al1gh1er1/bbh-pentest-harness) - hardened blackbox harness
The evidence layer for blackbox access testing: typed journal with an explicit UNKNOWN state, control
calibration, state matrix, stop rules, blocker escalation, scope guard, deterministic run order.
173 tests.

### [llm-shim](https://github.com/Al1gh1er1/llm-shim) - reliability shim for LLM agents
Maps opaque upstream failures into actionable signals (413 vs 502, 429 stays retryable), scales timeouts
with payload size, bounds retries, and measures cross-domain transfer with a refusal classifier.

## Principles

- **Evidence over output.** A finding is recorded only when the tool output supports it; exploration is
  not proof. UNKNOWN is a first-class state.
- **Interruptible by design.** Long runs are resumable, not restartable.
- **Bounded scope.** The planner cannot leave the allowlist.
- **Portable.** No hardcoded paths, no machine-specific assumptions, CI green on any clone.

## Stack

Python, Node.js, Docker, SQLite, GitHub Actions, pytest, node:test.

## Authorized use

The security projects are for systems you own or have explicit written permission to test.
