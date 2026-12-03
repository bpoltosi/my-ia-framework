# Repository cleanup and adaptation backlog

- Date: 2026-12-03
- Repository: `bpoltosi/my-ia-framework`
- Base: `main` at `92c441e1436ce6408377ca3d3f62ca18280b62fa`
- Working branch: `cleanup/repository-prune-2026-12-03`
- Cleanup commit: `0f1b0afb01fdcd3c21853ae622befa540cd9990a`
- Scope: repository structure and upstream inventory; no runtime module was activated.

## 1. Cleanup performed

Removed two complete vendored source trees from this branch:

| Removed tree | Files | Approx. source size | Reason |
|---|---:|---:|---|
| `third_party/spec-kit/` | 1,009 | 14.5 MB | Duplicates the specification authoring/workflow layer already owned by OpenSpec; adds a second CLI, extension, integration and lifecycle surface. Keep no parallel spec authority. |
| `third_party/bmad-method/` | 934 | 8.7 MB | Adds a broad persona/module/workflow system that overlaps the five approved agent roles and retained Superpowers engineering practices. Persona expansion is not approved. |

Total removed from the working tree: **1,943 files, approximately 23.2 MB**.

The upstream repositories were not modified. Git history on the cleanup branch retains the prior state. The removal does not erase the upstream projects from their own repositories.

## 2. Retained modules

| Module | Files | Decision |
|---|---:|---|
| `third_party/openspec/` | 589 | Retain as the single specification/change authority; adapt before use. |
| `third_party/spec-kitty/` | 5,651 | Retain as a candidate execution/work-package engine; do not activate until its large runtime closure, external dependencies and permission model are reduced and validated. |
| `third_party/superpowers/` | 126 | Retain selected engineering skills as subordinate capabilities of the five agents; do not automatically activate the OpenCode plugin. |
| `third_party/specweave/` | 74 | Retain only as an evidence/handoff reference. Do not activate risky shell, remote Git or checkpoint mutation paths without replacement and approval. |

Current tree after cleanup: **6,445 files** — 5 framework-owned files and 6,440 files across the four retained upstream extracts. Retained code remains quarantined; no module has been promoted beyond `copied`.

## 3. Files and components that must be adapted

This is the first adaptation backlog, not a claim that every listed file is already safe or that all files in each upstream tree should ship in the final runtime. Preserve upstream provenance and licenses when adapting.

### 3.1 OpenSpec — specification authority and security defaults

**First files to review/adapt:**

- `third_party/openspec/package.json` — runtime scripts, dependencies, package surface and install behavior.
- `third_party/openspec/src/telemetry/index.ts`
- `third_party/openspec/src/telemetry/config.ts`
- `third_party/openspec/src/telemetry/opt-out.ts` — change default behavior to no telemetry unless explicitly enabled by policy.
- `third_party/openspec/src/core/version-check.ts` — disable unsolicited update checks by default.
- `third_party/openspec/src/commands/install-standalone.ts` — review installation writes, network access and execution boundaries.
- `third_party/openspec/src/core/skill-installer.ts`
- `third_party/openspec/src/core/shared/allowed-tools.ts`
- `third_party/openspec/src/core/available-tools.ts` — restrict tool declarations to the host permission policy.
- `third_party/openspec/skills/openspec/SKILL.md`
- `third_party/openspec/skills/openspec-new-change/SKILL.md`
- `third_party/openspec/skills/openspec-continue-change/SKILL.md`
- `third_party/openspec/skills/openspec-apply-change/SKILL.md`
- `third_party/openspec/skills/openspec-verify-change/SKILL.md`
- `third_party/openspec/skills/openspec-archive-change/SKILL.md`

**Required outcome:** OpenSpec owns requirements, change specs and acceptance criteria. Disable telemetry/update traffic by default; validate filesystem writes and any command execution; map skills to the five BPoltosi agents.

### 3.2 Spec Kitty — execution engine candidate

**First files/components to review/adapt:**

- `third_party/spec-kitty/pyproject.toml` and `third_party/spec-kitty/uv.lock` — dependency allowlist, pinned resolution, install hooks and SBOM.
- `third_party/spec-kitty/src/specify_cli/__main__.py`
- `third_party/spec-kitty/src/specify_cli/cli/__init__.py`
- `third_party/spec-kitty/src/specify_cli/cli/commands/agent/mission.py`
- `third_party/spec-kitty/src/specify_cli/cli/commands/agent/mission_create.py`
- `third_party/spec-kitty/src/specify_cli/cli/commands/agent/mission_accept_merge.py`
- `third_party/spec-kitty/src/specify_cli/cli/commands/agent/tasks.py`
- `third_party/spec-kitty/src/specify_cli/cli/commands/agent/workflow_executor.py`
- `third_party/spec-kitty/src/kernel/paths.py`
- `third_party/spec-kitty/src/kernel/git_topology.py`
- `third_party/spec-kitty/src/kernel/vcs_lock.py`
- `third_party/spec-kitty/src/mission_runtime/context.py`
- `third_party/spec-kitty/src/mission_runtime/resolution.py`
- `third_party/spec-kitty/src/runtime/next/runtime_bridge.py`
- `third_party/spec-kitty/src/runtime/next/runtime_bridge_composition.py`
- `third_party/spec-kitty/src/runtime/next/_internal_runtime/engine.py`
- `third_party/spec-kitty/src/runtime/next/_internal_runtime/lifecycle.py`
- `third_party/spec-kitty/src/runtime/next/_internal_runtime/planner.py`
- `third_party/spec-kitty/src/charter/offering/skills/spec-kitty-mission-system/SKILL.md`
- `third_party/spec-kitty/src/charter/offering/skills/spec-kitty-implement-review/SKILL.md`
- `third_party/spec-kitty/src/charter/offering/skills/spk-gate-accept/SKILL.md`
- `third_party/spec-kitty/src/charter/offering/skills/spk-gate-merge/SKILL.md`

**Required outcome:** select the minimum execution runtime closure; map every mission/work package to an OpenSpec change and acceptance criteria; preserve independent Reviewer and human approval; sandbox Git/filesystem/network operations. Evaluate or remove the external `spec-kitty-events` and `spec-kitty-tracker` dependencies before adoption. A Git worktree is not a security sandbox.

### 3.3 Superpowers — subordinate engineering skills

**First files/components to review/adapt:**

- `third_party/superpowers/index.js`
- `third_party/superpowers/.opencode/plugins/superpowers.js`
- `third_party/superpowers/package.json`
- `third_party/superpowers/skills/using-superpowers/SKILL.md`
- `third_party/superpowers/skills/brainstorming/SKILL.md`
- `third_party/superpowers/skills/writing-plans/SKILL.md`
- `third_party/superpowers/skills/executing-plans/SKILL.md`
- `third_party/superpowers/skills/test-driven-development/SKILL.md`
- `third_party/superpowers/skills/systematic-debugging/SKILL.md`
- `third_party/superpowers/skills/verification-before-completion/SKILL.md`
- `third_party/superpowers/skills/requesting-code-review/SKILL.md`
- `third_party/superpowers/skills/receiving-code-review/SKILL.md`
- `third_party/superpowers/skills/subagent-driven-development/SKILL.md`
- `third_party/superpowers/skills/dispatching-parallel-agents/SKILL.md`
- `third_party/superpowers/skills/using-git-worktrees/SKILL.md`
- `third_party/superpowers/skills/finishing-a-development-branch/SKILL.md`

**Required outcome:** map practices to the existing five agents; remove host-specific assumptions that do not apply to Orca/OpenCode; check instructions for privilege escalation, agent-role conflicts and unsafe tool use. Disable optional telemetry with `SUPERPOWERS_DISABLE_TELEMETRY=1`. Plugin remains off until host permissions and compatibility are tested.

### 3.4 SpecWeave — evidence adapter only

**First files/components to review/adapt:**

- `third_party/specweave/.npmrc` — preserve `ignore-scripts=true`.
- `third_party/specweave/src/core/tasks/ledger.ts`
- `third_party/specweave/src/core/tasks/task-id.ts`
- `third_party/specweave/src/core/tasks/tasks-source.ts`
- `third_party/specweave/src/core/tasks/accepted-skip.ts`
- `third_party/specweave/src/core/tasks/verify-runner.ts`
- `third_party/specweave/src/core/tasks/run-shell.ts` — do not use as-is; replace with a BPoltosi sandbox/allowlist executor or exclude.
- `third_party/specweave/src/core/session/handoff-remote.ts` — do not activate remote push/force-push path without an approval-gated replacement.
- `third_party/specweave/src/core/session/pickup.ts`
- `third_party/specweave/src/core/session/checkpoint-worker.ts`
- `third_party/specweave/src/core/session/checkpoint-retention.ts` — deletion/retention requires explicit scope and approval.
- `third_party/specweave/src/core/session/handoff-secret-scrub.ts`
- `third_party/specweave/src/core/session/handoff-report.ts`
- `third_party/specweave/src/core/session/usage-guard.ts` — provider-specific local usage reader; replace with LiteLLM usage adapter or exclude.
- `third_party/specweave/src/core/sync/ac-gate.ts`
- `third_party/specweave/src/core/sync/retry-wrapper.ts`
- `third_party/specweave/src/core/sync/sync-resilience-audit-logger.ts`
- `third_party/specweave/src/core/sync/sync-retry-queue.ts`

**Required outcome:** keep evidence append-only and keyed to OpenSpec IDs; distinguish verified from accepted skip; no arbitrary shell, no automatic remote Git mutation, no provider-specific usage tracking, and no second specification lifecycle.

## 4. Framework-owned files that must be created

The current repository still has no executable BPoltosi core. After adaptation design is approved, create these framework-owned areas:

- `agents/` — exactly five first-level role definitions.
- `policies/` — permissions, risk tiers, approval gates, network/filesystem/command policies.
- `adapters/` — OpenSpec, Spec Kitty, Superpowers and evidence adapter contracts.
- `skills/` — only reviewed, BPoltosi-owned skills or adapted upstream skills.
- `workflows/` — governed lifecycle from planning to independent review.
- `tests/` — unit, contract, integration, security and negative/bypass tests.
- `.github/workflows/` — CI checks for lint, tests, manifests, secrets, dependency and policy regressions.
- `infra/` — only after the LiteLLM/9Router and AI Jail/Docker/Windows 10/WSL2 topology is verified.

These are proposed paths, not existing files or already approved implementation details. Preserve human approval for changes to fundamental rules.

## 5. Components to exclude from any future runtime unless justified

- Spec Kit's independent `specify` CLI/spec lifecycle and full extension/integration catalog.
- BMAD's additional top-level personas, remote module installer and module manifests/scripts.
- OpenSpec telemetry and automatic update checks unless explicitly enabled.
- Superpowers' optional logo network request and unreviewed plugin tool injection.
- SpecWeave shell execution, remote force-push, automatic pickup/apply, provider-specific usage reader and unapproved checkpoint deletion.
- Any direct model-provider SDK/API/CLI path that bypasses LiteLLM.
- Any upstream feature whose role is not mapped to an approved BPoltosi agent, policy, adapter or workflow.

## 6. Validation status and limitations

- This cleanup was performed through Git tree operations and verified against the resulting recursive repository tree.
- No upstream code was executed, no dependencies installed, no plugins activated and no runtime tests run during this cleanup.
- The cleanup branch is not merged into `main`.
- The prior transposition plan is retained as historical planning material and is superseded where it conflicts with this cleanup record, the current module catalog or integration map.
- This is repository pruning, not a security certification. The remaining upstream trees are still untrusted until adapted and validated.
