# Integration Map — BPoltosi AI Framework

**Status:** target integration architecture derived from `TRANSPOSITION_PLAN.md`. This document records responsibility boundaries and safety gates; it does not authorize activation. All six upstream extracts currently remain in `third_party/` with state `copied`.

## 1. Authority and artifact ownership

| Concern | Canonical owner | Upstream contribution | Boundary |
|---|---|---|---|
| Project knowledge | Obsidian | None of the copied repositories replaces it | Project goals, context, decisions, architecture knowledge and research remain project knowledge, not framework defaults. |
| Code-change requirements | OpenSpec | Spec Kit templates/workflows may inform authoring; Spec Kitty and SpecWeave provide execution mechanisms | OpenSpec is the single source of truth for change specifications and acceptance criteria. Do not activate a second SpecWeave or Spec Kit specification lifecycle. |
| Reusable framework | BPoltosi Git repository | All selected upstream modules | Git stores reusable agents, skills, workflows, policies, templates, scripts and operational documentation; project-specific knowledge stays with the project. |
| Execution evidence | BPoltosi evidence adapter, informed by SpecWeave | Append-only task ledger, verify reports, handoff report, secret scrubber and sync audit/retry | Evidence records execution against OpenSpec IDs; it does not redefine requirements. |

## 2. Five-agent architecture

The five first-level roles remain exactly:

1. **Orchestrator** — selects agents, skills and workflows; delegates and coordinates.
2. **Planner** — maintains broad project context and defines the technical approach.
3. **Task Designer** — decomposes work, creates specifications and acceptance criteria, and prepares minimal execution context.
4. **Developer** — implements the approved specification and supplies test evidence.
5. **Reviewer** — independently checks requirements, acceptance criteria, quality, tests, security, regressions and scope.

BMAD personas and workflows are subordinate capabilities mapped into these five roles; they must not create additional first-level agents. A detailed persona-to-role mapping remains a proposed adapter task, not an approved change to the agent architecture. Superpowers skills are shared engineering practices available to the appropriate existing roles, not new agents.

## 3. Responsibility of each upstream module

### OpenSpec — specification authority

- Own the change/proposal/specification and archive lifecycle for code changes.
- Hold the canonical acceptance criteria consumed by Task Designer, Developer and Reviewer.
- No other copied repository may create a competing requirements tree or independently declare a change complete.

### GitHub Spec Kit — reusable authoring and workflow patterns

- Reuse selected templates, extension patterns, workflow steps and catalog structures where they improve the existing OpenSpec process.
- Do not run a separate `specify` lifecycle for the same change when that would duplicate OpenSpec artifacts or acceptance criteria.
- Keep subprocess, filesystem, extension-script and external integration capabilities disabled until sandboxed and permission-reviewed.

### Spec Kitty — execution lanes and work packages

- Use the selected runtime as a candidate for parallel work packages, execution lanes, worktrees, review/accept/merge orchestration and lifecycle automation.
- Map each Spec Kitty mission/work-package identifier to an OpenSpec change identifier and its task/acceptance-criteria identifiers.
- Spec Kitty mission files must not become a second requirements authority. Its review/accept stage must preserve the independent BPoltosi Reviewer role and human approval rules.
- Git worktrees isolate branches and working directories; they are not a security sandbox.
- Its declared `spec-kitty-events` and `spec-kitty-tracker` dependencies are external and have not been installed or validated.

### BMAD Method — role-specific skills and Builder/Toolsmith

- Use the copied skills, workflows, persona definitions and Builder/Toolsmith as a source of reusable methods and authoring/validation patterns.
- Map each persona to Orchestrator, Planner, Task Designer, Developer or Reviewer; do not increase the number of first-level agents.
- Review imported prompts and remote module manifests for instruction conflicts and prompt-injection risk. Do not run remote module installers or declared scripts without explicit approval and sandboxed review.
- Preserve the upstream trademark notice; MIT does not grant BMAD/BMad trademark rights or permission to imply endorsement.

### Superpowers — shared engineering practices

- Make the selected brainstorming, planning, plan-execution, TDD, debugging, verification, code-review, branch-finalization, worktree and subagent skills available to the existing agents as appropriate.
- Keep the OpenCode/Pi plugin adapters as integration references until host-level configuration and permissions are validated.
- Before activation, disable the optional brainstorming logo request with `SUPERPOWERS_DISABLE_TELEMETRY=1`; keep the visual companion bound to loopback and do not enable custom remote binding or open commands without review.

### SpecWeave — evidence, traceability and handoff reference

- Reuse the selected append-only task ledger, handoff report/index, Git-state capture, secret scrubber, session checkpoint, verification runner and sync audit/retry mechanisms through a BPoltosi adapter.
- Map OpenSpec change IDs and acceptance-criteria IDs into execution ledger events and verification reports.
- Treat the upstream task board, `tasks.md`, `spec.md` and increment helpers as compatibility dependencies only. Do not activate `.specweave` increments as a second specification system.
- Preserve the semantic distinction between **verified** and **accepted skip**; an accepted skip is not a successful verification.
- Adapt the provider-specific local usage reader to LiteLLM usage data or disable it.

## 4. Model routing invariant

The only permitted model path is:

`Orca/OpenCode agents → LiteLLM → 9Router → providers/models`

- No copied skill, CLI, plugin, extension or helper may call a provider SDK/API or invoke a provider-specific model CLI as an alternate route.
- BMAD model-catalog labels are metadata only and must resolve to approved LiteLLM aliases/Combos.
- The SpecWeave provider implementation tree and review execution path were excluded from the selected extract.
- Any future module that introduces a direct provider path must be adapted or excluded before activation.

## 5. Execution, permissions and evidence gates

- Use AI Jail or another explicitly approved isolated environment for untrusted code, extension scripts, verification commands and module installation. Windows/WSL2/Docker/AI Jail compatibility still requires validation on the target host.
- Require an allowlist for verification commands. Execute them inside the sandbox and record command identity, exit code, timestamp, relevant output/log references and artifact hashes.
- SpecWeave's verification runner uses shell execution for configured commands; it must not receive unrestricted host-shell authority.
- Handoff operations that commit, push or force-push remote snapshots must be local-only by default. Remote publication requires explicit human approval.
- Pickup/apply operations that stash or modify a working tree must default to dry-run/no-apply; applying a remote snapshot requires explicit approval and a clean, recoverable worktree.
- GitHub CLI access, remote integrations, Spec Kitty merges and other authenticated operations require least-privilege credentials and explicit permission.
- Checkpoint cleanup, filesystem mutation, remote module installation and changes to framework policies require the applicable human approval.
- Telemetry and self-update paths must be disabled or explicitly governed before activation. In particular, review OpenSpec's anonymous telemetry/update paths and keep Superpowers' optional logo request disabled.
- The preserved SpecWeave `.npmrc` sets `ignore-scripts=true`. Do not run package installation or upstream scripts outside a disposable, reviewed environment; its upstream security notice records a dependency-install-script supply-chain incident.

## 6. Integration sequence and acceptance gates

1. **Adapter contracts:** define stable BPoltosi interfaces for OpenSpec change/AC IDs, Spec Kitty work-package/lane IDs and SpecWeave evidence/handoff IDs.
2. **Agent mapping:** map BMAD personas and Superpowers skills to the five approved roles without creating new first-level agents.
3. **Permission model:** define command allowlists, Git/network/filesystem permissions, approval points and AI Jail execution boundaries.
4. **Model gateway:** map all model selections to LiteLLM aliases/9Router Combos and verify that no direct provider path remains.
5. **Telemetry and supply chain:** disable optional telemetry/update behavior, review remote module sources and dependency scripts, and pin all runtime dependencies.
6. **Sandboxed validation:** run upstream and adapter tests in a disposable environment; include minimum examples, handoff round-trips, ledger/evidence checks, verification-command allowlist tests and failure/recovery scenarios.
7. **Activation:** only after the above evidence is reviewed may a module move from `copied` to `adapted`, `integrated` or `validated` in `MODULE_CATALOG.md`.

## 7. Current status

- All six source repositories are full, non-shallow clones at the commits/tags recorded in `MODULE_CATALOG.md`; their source working trees are clean.
- Selected files were copied with SHA-256 manifests and zero source/destination mismatches.
- No upstream module has been activated in OpenCode/Orca; no host configuration, symlink or service setting was changed.
- Only focused Superpowers OpenCode plugin unit checks and syntax checks were executed. Other test suites remain unrun; the reasons and security blockers are recorded in each `third_party/*/UPSTREAM.md`.
- The current project state is therefore **copied, not integrated or validated**.
