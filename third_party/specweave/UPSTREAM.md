# SpecWeave selected evidence and handoff modules

- Upstream: https://github.com/anton-abyzov/specweave
- Selected ref: stable tag `v3.2.7` on `develop`
- Commit: `5df2bb93faf918a4e29120a2c8c6472823ce6d55`
- Upstream runtime: Node.js `>=20.12.0`
- License: MIT (`LICENSE`, copyright SpecWeave Contributors)
- Captured: 2026-12-03
- BPoltosi destination: `third_party/specweave/`
- State: `copied` (not yet adapted, integrated, or validated)

## Included selected module components

- CLI reference entry points: `src/cli/commands/{handoff,pickup,verify}.ts`.
- Handoff/session implementation: complete selected handoff, pickup, report, index, remote snapshot, secret-scrub, Git-state, nested-repository, checkpoint/worker/retention files under `src/core/session/`.
- Execution evidence: selected task ledger, task-board, task source, acceptance/skip semantics, task IDs, verify runner, shell runner and supporting session/work-session types under `src/core/tasks/`.
- Resilience/audit: complete six-file `src/core/sync/` module (AC gate, cached rate limiter, circuit breaker, retry wrapper, append-only audit logger and retry queue).
- Minimal internal dependencies: the two increment helpers used by handoff (`auto-commit.ts`, `close-pending.ts`), `sync-circuit-breaker.ts`, portable intent context/types/validation, workspace context, increment metadata type, task parser, and four path/worktree utilities.
- Tests/fixtures: selected co-located session/task tests and all five focused sync-resilience tests.
- Execution documentation: cross-tool handoff, handoff document format, portable evidence, portable workspace guidance, and handoff/ledger glossary pages.
- Legal/security controls: upstream `LICENSE`, `SECURITY.md`, and `.npmrc` (`ignore-scripts=true`).

## Excluded upstream repository content

- `.specweave/` and upstream project-specific increment/spec/task data: not reusable engine code.
- `skills/` and SpecWeave-specific `sw-increment`, `sw-review`, `sw-auto`, `sw-sync` workflows: they encode the upstream increment/spec lifecycle, external-provider automation or CLI review path; these would duplicate OpenSpec or bypass BPoltosi's agent/model policy.
- `src/core/llm/`, provider factories/SDK adapters, full `plugins/specweave/` GitHub/Jira/Azure DevOps integrations, `src/core/review/` execution path, and commands `complete`, `task`, `review`, `auto-handoff`: outside the selected evidence/handoff boundary and/or capable of invoking provider-specific CLIs/APIs.
- Dashboard, living-docs, unrelated sync engines, templates, site application, build/release scripts, and unrelated source/tests.
- Root `package.json` and `package-lock.json`: the full CLI manifest includes `@anthropic-ai/sdk` and broad unrelated integrations. The selected runtime closure has no third-party runtime imports; its tests use upstream Vitest 4.0.17. No dependency installation was performed.

## Integrity

`MANIFEST.sha256` records SHA-256 for every copied file from the clean `v3.2.7` working tree. Destination hashes were compared against source files: 72 entries, zero mismatches. The manifest itself and this provenance file are intentionally not self-hashed.

## Security and validation notes

- The root MIT license was retained; no additional LICENSE/NOTICE/COPYING file was found within the selected module.
- Static scan covered all 72 copied files. Sixteen token-shaped matches occur only in `src/core/session/handoff-secret-scrub.test.ts`; they are explicit dummy GitHub/AWS/Slack token strings and private-key markers used to test redaction. No live credential was found. Provider SDK/API scan: zero matches in the selected module.
- The selected runtime source imports Node built-ins and local modules only. The full upstream package manifest (not copied) declares `@anthropic-ai/sdk`; that SDK and the provider implementation tree are deliberately excluded so this module cannot bypass LiteLLM.
- Upstream `SECURITY.md` records a July 2026 dependency-install-script supply-chain incident and requires `ignore-scripts=true`; `.npmrc` is preserved. The version-support table in that same document still lists `0.7.x`/`0.6.x` despite this selected release being `3.2.7`, so that support matrix is stale and must not be treated as evidence of current support.
- High-impact operations remain in the copied source: handoff can commit/push snapshots (including force-pushed handoff refs); pickup can stash/apply remote snapshots; nested-repository discovery may call the authenticated `gh` CLI; verification executes configured commands through `spawn(..., { shell: true })`; checkpoint workers spawn/kill child processes and retention deletes old checkpoint directories. These must be sandboxed, allowlisted, and require explicit approval before activation.
- `usage-guard.ts` reads local Claude Code/Codex usage state; it does not call model APIs, but it is provider-specific and should be replaced with a LiteLLM-based usage adapter or disabled.
- The task ledger and verify runner are coupled to `.specweave/increments`, `tasks.md` and `spec.md`. They are copied only as execution-evidence references. OpenSpec remains the sole requirements/specification authority; map OpenSpec change/AC identifiers into the ledger rather than enabling a second SpecWeave spec lifecycle. An accepted skip remains distinct from verified evidence.
- Upstream tests were not run: the source security policy documents a supply-chain incident, and no disposable test environment was available. No `npm install`, `npm ci`, package script, hook, or upstream command was executed.
- Status therefore remains `copied`; no claim of security approval, integration, or validation is made.
