# Contributing to NEXORA AI

Thanks for helping! Please read the [Code of Conduct](CODE_OF_CONDUCT.md) first.

## Workflow
1. Fork and branch: `git checkout -b feat/short-description`.
2. `scripts/setup.sh`, then make your change.
3. `scripts/test.sh` must pass (ruff, pytest, ESLint, TypeScript, Vitest).
4. Open a PR describing what changed, why, and how you tested it. Keep PRs focused.

## Project rules
- **No simulated functionality.** Don't add buttons or endpoints that pretend to work. If a feature needs an external service, detect it and show a clear "not configured" message.
- **No fabricated data.** Never hard-code AI answers, sources, citations, metrics or screenshots.
- **Safety in code, not prompts.** New agent tools must declare a `Risk`; anything that sends data out of NEXORA is `EXTERNAL` (approval required), anything that deletes is `DESTRUCTIVE`. Mark third-party text `untrusted=True`.
- **User isolation.** Every new table gets `user_id`; every query filters by it; add a cross-user test.
- **Memory consent.** Never write to long-term memory without an explicit request or approval; run new memory paths through `backend/memory/policy.assess`.
- **Secrets.** Never commit `.env`, keys, tokens, databases or user files. Never send secrets to the frontend.
- **Providers.** Don't hard-code a specific model; read it from configuration or the provider's model list.

## Adding things
- *A provider:* implement `ai_engine/providers/base.Provider`, register it in `registry.build_providers`, add payload tests.
- *An agent tool:* add it to `backend/tools/agent_tools.py` and to the relevant agent types in `backend/agents/registry.py`.
- *A workflow action:* add an `ActionSpec` in `backend/workers/automation_runner.py`.
- *A document format:* extend `document_processing/extract.py` / `generate.py` and the round-trip test.
