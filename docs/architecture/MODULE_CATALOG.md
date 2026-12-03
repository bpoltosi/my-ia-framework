# Transposed Module Catalog

This catalog records the four upstream modules retained after the repository cleanup. A copied module is not automatically approved, adapted, integrated, or validated. All retained modules remain quarantined under `third_party/` until their adapters and security controls are reviewed.

| Source | Pinned ref | Selected components | State | Validation / blockers |
|---|---|---|---|---|
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | `7413e4142d8e1639f03dd718f654b771cc2b874d` (`main` snapshot) | CLI/runtime, lifecycle and storage implementation, skills, schemas/templates, tests, package/build metadata | `copied` | 589 files. SHA-256 manifest retained. Tests not run in this environment. Telemetry, update checks, subprocess and filesystem paths require policy adaptation before activation. Single specification authority. See `third_party/openspec/UPSTREAM.md`. |
| [Spec Kitty](https://github.com/spec-kitty/spec-kitty) | `fb4e8fa9810d053e31d94e9ccc71259b4946c7db` (`v3.2.7`) | Runtime packages, mission/work-package lifecycle, execution lanes, Git/worktrees, review/accept/merge, skills, scripts, contracts, docs and tests | `copied` | 5,651 files. SHA-256 manifest retained. Tests not run. `spec-kitty-events` and `spec-kitty-tracker` remain external dependencies. Git/filesystem/network/auth surfaces require policy review. Candidate execution engine only; not a second requirements authority. See `third_party/spec-kitty/UPSTREAM.md`. |
| [Superpowers](https://github.com/obra/superpowers) | `22f0b463e7a5e579904dd6211a520321035526f7` (`v7.0.2`) | 13 engineering skills, OpenCode/Pi adapters, references/scripts, selected tests and docs | `copied` | 126 files. SHA-256 manifest retained. Focused Node/OpenCode plugin checks and syntax checks were previously reported as passing upstream-copy checks; they are not BPoltosi acceptance. Optional brainstorming logo request must be disabled with `SUPERPOWERS_DISABLE_TELEMETRY=1`. Plugin permissions require review. See `third_party/superpowers/UPSTREAM.md`. |
| [SpecWeave](https://github.com/anton-abyzov/specweave) | `5df2bb93faf918a4e29120a2c8c6472823ce6d55` (`v3.2.7`) | Selected handoff/pickup/verify entry points, session and task evidence, append-only ledger, secret scrubbing, sync resilience/audit, supporting tests and execution docs | `copied` | 74 files. SHA-256 manifest retained. Tests not run. Upstream documents a dependency-install-script supply-chain incident. Remote push/apply, shell execution, checkpoint deletion and provider-specific usage reader require replacement, disablement or explicit sandbox/approval controls. See `third_party/specweave/UPSTREAM.md`. |

## Removed during repository cleanup

| Source | Previous files | Decision | Reason |
|---|---:|---|---|
| GitHub Spec Kit | 1,009 | Removed from `third_party/` | Its specification/workflow authoring lifecycle overlaps the canonical OpenSpec authority; selected template ideas do not justify carrying a complete second CLI, extension, integration and test tree. Reintroduce only specific reviewed patterns if a demonstrated gap remains. |
| BMAD Method | 934 | Removed from `third_party/` | Its large persona/workflow/module system duplicates the five approved first-level agent roles and overlaps retained Superpowers engineering skills. Role/persona expansion is not an approved architecture change. Reconsider only individual methods that solve a demonstrated gap and can be mapped to the five roles. |

Removal means the vendored copies were removed from this branch. Their upstream projects were not modified. Git history preserves the prior repository state.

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

## Current inventory

The cleanup branch contains 6,445 files: 5 framework-owned files and 6,440 retained upstream files. The four retained module trees remain source references/quarantine, not activated framework components. No retained module has been promoted beyond `copied`.
