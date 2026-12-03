# Transposed Module Catalog

This catalog records upstream modules selected under `TRANSPOSITION_PLAN.md`. A copied module is not automatically approved, integrated, or validated.

| Source | Pinned commit | Selected components | State | Validation / blockers |
|---|---|---|---|---|
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | `7413e4142d8e1639f03dd718f654b771cc2b874d` | CLI/runtime (`src`, `bin`), lifecycle and storage implementation, skills, schemas/templates, tests, build/package metadata | `copied` | 587 upstream files copied; SHA-256 source/destination comparison: 0 mismatches. MIT license retained. Upstream tests not run because pnpm is unavailable. Telemetry and network update paths require BPoltosi policy adaptation before activation. See `third_party/openspec/UPSTREAM.md`. |

## State semantics

- `identified`: upstream repository and candidate module located.
- `inspected`: module boundaries, dependencies, license and security surfaces reviewed.
- `approved_for_copy`: review authorizes redistribution.
- `copied`: selected module copied and integrity checked.
- `upstream_validated`: upstream tests and minimum example executed.
- `adapted`: BPoltosi adapter and policy changes implemented.
- `integrated`: connected to the framework.
- `validated`: acceptance tests passed with reproducible evidence.

A state may advance only when its evidence is recorded. `copied` does not imply `integrated` or `validated`.

| [GitHub Spec Kit](https://github.com/github/spec-kit) | `2a559c5e4517902884f021ca1b0d2cbfd6226c09` | Extensions, integrations, presets, workflows/steps, bundles/catalogs, CLI runtime, templates and tests | `copied` | 1,007 files copied; SHA-256 comparison: 0 mismatches. MIT license and template license retained. Tests not run because Python is unavailable in PATH. Subprocess, filesystem and network/authentication surfaces require policy review before activation. See `third_party/spec-kit/UPSTREAM.md`. |

| [Spec Kitty](https://github.com/spec-kitty/spec-kitty) | `fb4e8fa9810d053e31d94e9ccc71259b4946c7db` (3.2.7) | Full runtime packages, mission/work-package lifecycle, execution lanes, Git/worktrees, review/accept/merge, skills, scripts, contracts, docs and complete tests | `copied` | 5,649 files copied; SHA-256 comparison: 0 mismatches. Stable release selected instead of 4.0.0 RC. MIT retained. Tests not run because Python is unavailable in PATH. Two token-shaped strings are dummy test fixtures; Git/filesystem/network/auth surfaces require policy adaptation. See `third_party/spec-kitty/UPSTREAM.md`. |

| [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD) | `d3861524fe06d70d3acfe28e993b6671f50ee022` (`v7.1.0`) | Complete skill/module trees, agent/persona definitions, workflows, Toolsmith/Builder, installer/manifests, validators, docs, tests and evals | `copied` | 932 files copied; SHA-256 comparison: 0 mismatches. MIT retained; trademark restrictions preserved separately. Zero secret-pattern hits in 836 scanned files. Remote module sources and declared scripts require sandbox/policy review. Provider catalog metadata must map to LiteLLM; personas not activated as extra first-level agents. Tests not run because Python is unavailable in PATH. See `third_party/bmad-method/UPSTREAM.md`. |

| [Superpowers](https://github.com/obra/superpowers) | `22f0b463e7a5e579904dd6211a520321035526f7` (`v7.0.2`) | 13 complete engineering skills, OpenCode/Pi adapters, skill references/scripts, selected tests and docs | `copied` | 124 files copied; SHA-256 comparison: 0 mismatches. MIT retained. Five focused Node/OpenCode plugin checks and two syntax checks passed. Brainstorming companion's versioned logo request is opt-out telemetry; BPoltosi must disable it. Two non-core skills excluded (one includes Anthropic-derived docs with unclear separate terms). See `third_party/superpowers/UPSTREAM.md`. |
