# BPoltosi AI Framework

Reusable, non-commercial, software-development framework for agent roles, skills, workflows, policies, templates and supporting infrastructure.

## Current state

- Architecture and integration are under definition.
- OpenSpec is the single requirements/specification authority.
- Five first-level agent roles: Orchestrator, Planner, Task Designer, Developer and Reviewer.
- All model access must pass through LiteLLM; intended topology: LiteLLM → 9Router → providers.
- Upstream modules are quarantined source references, not approved runtime dependencies.

## Repository map

- `PROJECT_CONTEXT.md` — project vision, confirmed decisions, constraints and open questions.
- `docs/architecture/` — module catalog, integration boundaries and transposition history.
- `docs/cleanup/` — cleanup decisions and the next files/components to adapt.
- `third_party/` — retained upstream source extracts with provenance, licenses and integrity manifests.

## Safety status

Nothing under `third_party/` is automatically trusted or activated. Review `docs/architecture/INTEGRATION_MAP.md` and `docs/cleanup/REPOSITORY_CLEANUP_2026-12-03.md` before integrating any module.
