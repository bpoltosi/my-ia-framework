# Transposed Module Catalog

This catalog records the upstream modules selected under `TRANSPOSITION_PLAN.md`. A copied module is not automatically approved, adapted, integrated, or validated. All extracted modules remain quarantined under `third_party/` until their adapters and security controls are reviewed.

| Source | Pinned ref | Selected components | State | Validation / blockers |
|---|---|---|---|---|
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | `7413e4142d8e1639f03dd718f654b771cc2b874d` (`main` snapshot) | CLI/runtime, lifecycle and storage implementation, skills, schemas/templates, tests, package/build metadata | `copied` | 587 files; SHA-256 comparison: 0 mismatches. MIT retained. Tests not run (`pnpm` unavailable). Anonymous telemetry, update checks, subprocess and filesystem paths require policy adaptation before activation. See `third_party/openspec/UPSTREAM.md`. |
| [GitHub Spec Kit](https://github.com/github/spec-kit) | `2a559c5e4517902884f021ca1b0d2cbfd6226c09` (`main` snapshot) | Extensions, integrations, presets, workflows/steps, bundles/catalogs, CLI runtime, templates and tests | `copied` | 1,007 files; SHA-256 comparison: 0 mismatches. MIT and nested template license retained. Tests not run (Python unavailable). Subprocess, filesystem, network/auth and extension-script surfaces require sandbox/policy review. See `third_party/spec-kit/UPSTREAM.md`. |
| [Spec Kitty](https://github.com/spec-kitty/spec-kitty) | `fb4e8fa9810d053e31d94e9ccc71259b4946c7db` (`v3.2.7`) | Runtime packages, mission/work-package lifecycle, execution lanes, Git/worktrees, review/accept/merge, skills, scripts, contracts, docs and tests | `copied` | 5,649 files; SHA-256 comparison: 0 mismatches. Stable release selected instead of 4.0.0 RC; MIT retained. Tests not run (Python unavailable); `spec-kitty-events` and `spec-kitty-tracker` remain external dependencies. Git/filesystem/network/auth surfaces require policy review. See `third_party/spec-kitty/UPSTREAM.md`. |
| [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD) | `d3861524fe06d70d3acfe28e993b6671f50ee022` (`v7.1.0`) | Complete skill/module trees, persona/agent definitions, workflows, Toolsmith/Builder, installer/manifests, validators, docs, tests and evals | `copied` | 932 files; SHA-256 comparison: 0 mismatches. MIT and trademark restrictions preserved. Zero secret-pattern hits in 836 scanned files. Remote module sources and declared scripts require sandbox/policy review. Provider catalog labels must map to LiteLLM; personas are not additional first-level agents. Tests not run (Python unavailable). See `third_party/bmad-method/UPSTREAM.md`. |
| [Superpowers](https://github.com/obra/superpowers) | `22f0b463e7a5e579904dd6211a520321035526f7` (`v7.0.2`) | 13 engineering skills, OpenCode/Pi adapters, references/scripts, selected tests and docs | `copied` | 124 files; SHA-256 comparison: 0 mismatches. MIT retained. Five focused Node/OpenCode plugin checks and two syntax checks passed. Optional brainstorming logo request is opt-out telemetry; set `SUPERPOWERS_DISABLE_TELEMETRY=1` before activation. Two non-core skills excluded, including one with Anthropic-derived reference text of unclear separate terms. See `third_party/superpowers/UPSTREAM.md`. |
| [SpecWeave](https://github.com/anton-abyzov/specweave) | `5df2bb93faf918a4e29120a2c8c6472823ce6d55` (`v3.2.7`) | Selected handoff/pickup/verify entry points, session and task evidence, append-only ledger, secret scrubbing, sync resilience/audit, supporting tests and execution docs | `copied` | 72 files; SHA-256 comparison: 0 mismatches. MIT, security notice and `ignore-scripts=true` preserved. Sixteen token-shaped matches are dummy redaction fixtures only; provider SDK/API scan returned zero. Tests not run: upstream documents a supply-chain incident and no disposable environment was available. Remote push/apply and shell execution require explicit approval and sandboxing. See `third_party/specweave/UPSTREAM.md`. |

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

## Clone and integrity status

All six upstream repositories were cloned without `--depth`; `git rev-parse --is-shallow-repository` returned `false` for each. Their pinned working trees are clean. Each copied module has a `MANIFEST.sha256` and an `UPSTREAM.md` provenance/security record. The only focused runtime tests executed were the Superpowers OpenCode plugin unit checks; all other test suites remain unrun and are explicitly recorded above.
