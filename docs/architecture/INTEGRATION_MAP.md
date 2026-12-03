# Integration Map — BPoltosi AI Framework

**Status:** target integration architecture after repository cleanup. This document records responsibility boundaries and safety gates; it does not authorize activation. Four upstream extracts remain in `third_party/` with state `copied`.

## 1. Authority and artifact ownership

| Concern | Canonical owner | Upstream contribution | Boundary |
|---|---|---|---|
| Project knowledge | Obsidian | None of the copied repositories replaces it | Project goals, context, decisions, architecture knowledge and research remain project knowledge, not framework defaults. |
| Code-change requirements | OpenSpec | OpenSpec owns specification/change lifecycle; Spec Kitty provides execution mechanisms | OpenSpec is the single source of truth for change specifications and acceptance criteria. No second requirements lifecycle may be activated. |
| Reusable framework | BPoltosi Git repository | Retained upstream modules, selectively adapted | Git stores reusable agents, skills, workflows, policies, templates, scripts and operational documentation; project-specific knowledge stays with the project. |
| Execution evidence | BPoltosi evidence adapter, informed by selected SpecWeave mechanisms | Append-only task ledger, verify reports, handoff report, secret scrubber and sync audit/retry | Evidence records execution against OpenSpec IDs; it does not redefine requirements. |

## 2. Five-agent architecture

The five first-level roles remain exactly:

1. **Orchestrator** — selects agents, skills and workflows; delegates and coordinates.
2. **Planner** — maintains broad project context and defines the technical approach.
3. **Task Designer** — decomposes work, creates specifications and acceptance criteria, and prepares minimal execution context.
4. **Developer** — implements the approved specification and supplies test evidence.
5. **Reviewer** — independently checks requirements, acceptance criteria, quality, tests, security, regressions and scope.

Superpowers skills are shared engineering practices available to the appropriate existing roles, not new agents. Spec Kitty execution roles and SpecWeave helper functions must not create additional first-level agents.

## 3. Responsibility of each retained upstream module

### OpenSpec — specification authority

- Own the change/proposal/specification and archive lifecycle for code changes.
- Hold the canonical acceptance criteria consumed by Task Designer, Developer and Reviewer.
- No other copied repository may create a competing requirements tree or independently declare a change complete.
- Adapt telemetry, update checks, installation, subprocess and filesystem behavior to BPoltosi policy before activation.

### Spec Kitty — candidate execution lanes and work packages

- Evaluate the selected runtime for parallel work packages, execution lanes, worktrees, review/accept/merge orchestration and lifecycle automation.
- Map each Spec Kitty mission/work-package identifier to an OpenSpec change identifier and its task/acceptance-criteria identifiers.
- Spec Kitty mission files must not become a second requirements authority. Its review/accept stage must preserve the independent BPoltosi Reviewer role and human approval rules.
- Git worktrees isolate branches and working directories; they are not a security sandbox.
- Its declared `spec-kitty-events` and `spec-kitty-tracker` dependencies are external and have not been installed or validated.
- Treat the 5,651-file retained tree as quarantined source material; select the minimum runtime closure only after tests and dependency review.

### Superpowers — shared engineering practices

- Evaluate the selected brainstorming, planning, plan-execution, TDD, debugging, verification, code-review, branch-finalization, worktree and subagent skills for mapping to existing agents.
- Keep OpenCode/Pi plugin adapters as integration references until host-level configuration and permissions are validated.
- Before activation, disable the optional brainstorming logo request with `SUPERPOWERS_DISABLE_TELEMETRY=1`; keep the visual companion bound to loopback and do not enable custom remote binding or open commands without review.
- Do not enable skills that duplicate or conflict with BPoltosi agent authority, approval rules or LiteLLM routing.

### SpecWeave — evidence, traceability and handoff reference

- Evaluate the selected append-only task ledger, handoff report/index, Git-state capture, secret scrubber, session checkpoint and sync audit/retry mechanisms through a BPoltosi adapter.
- Map OpenSpec change IDs and acceptance-criteria IDs into execution ledger events and verification reports.
- Do not activate `.specweave` increments as a second specification system.
- Preserve the semantic distinction between **verified** and **accepted skip**; an accepted skip is not a successful verification.
- Replace or disable the provider-specific local usage reader in favor of LiteLLM usage data.
- Do not activate shell verification, remote push/force-push, remote pickup/apply or checkpoint deletion until replaced by constrained adapters and approved permission gates.

## 4. Model routing invariant

The only permitted model path is:

`Orca/OpenCode agents → LiteLLM → 9Router → providers/models`

- No retained skill, CLI, plugin, extension or helper may call a provider SDK/API or invoke a provider-specific model CLI as an alternate route.
- Any future module that introduces a direct provider path must be adapted or excluded before activation.
- Model selection and usage reporting must use approved LiteLLM aliases/telemetry rather than local provider-specific state.

## 5. Execution, permissions and evidence gates

- Use AI Jail or another explicitly approved isolated environment for untrusted code, extension scripts, verification commands and module installation. Windows/WSL2/Docker/AI Jail compatibility still requires validation on the target host.
- Require an allowlist for verification commands. Execute them inside the sandbox and record command identity, exit code, timestamp, relevant output/log references and artifact hashes.
- SpecWeave's verification runner uses shell execution for configured commands; it must not receive unrestricted host-shell authority.
- Handoff operations that commit, push or force-push remote snapshots must be local-only by default. Remote publication requires explicit human approval.
- Pickup/apply operations that stash or modify a working tree must default to dry-run/no-apply; applying a remote snapshot requires explicit approval and a clean, recoverable worktree.
- Checkpoint cleanup, filesystem mutation, remote module installation and changes to framework policies require the applicable human approval.
- Telemetry and self-update paths must be disabled or explicitly governed before activation.
- Preserve SpecWeave's `.npmrc` setting `ignore-scripts=true`; do not run package installation or upstream scripts outside a disposable, reviewed environment.

## 6. Integration sequence and acceptance gates

1. **Adapter contracts:** define stable BPoltosi interfaces for OpenSpec change/AC IDs, Spec Kitty work-package/lane IDs and SpecWeave evidence/handoff IDs.
2. **Agent mapping:** map retained Superpowers skills to the five approved roles without creating new first-level agents.
3. **Permission model:** define command allowlists, Git/network/filesystem permissions, approval points and AI Jail execution boundaries.
4. **Model gateway:** map all model selections to LiteLLM aliases/9Router Combos and verify that no direct provider path remains.
5. **Telemetry and supply chain:** disable optional telemetry/update behavior, review dependency scripts, and pin all runtime dependencies.
6. **Sandboxed validation:** run upstream and adapter tests in a disposable environment; include minimum examples, handoff round-trips, ledger/evidence checks, verification-command allowlist tests and failure/recovery scenarios.
7. **Activation:** only after the above evidence is reviewed may a module move from `copied` to `adapted`, `integrated` or `validated` in `MODULE_CATALOG.md`.

## 7. Current status

- Four source extracts remain: OpenSpec, Spec Kitty, Superpowers and selected SpecWeave evidence/handoff code.
- GitHub Spec Kit and BMAD Method were removed from this branch because their complete vendored trees were redundant with the retained architecture and their maintenance/attack surface was not justified.
- No retained upstream module has been activated in OpenCode/Orca; no host configuration, symlink or service setting was changed.
- Prior focused Superpowers checks are upstream-copy evidence only, not BPoltosi integration validation.
- The current project state is therefore **copied, not integrated or validated**.
