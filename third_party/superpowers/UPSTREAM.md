# Superpowers upstream provenance

- Upstream: https://github.com/obra/superpowers
- Selected ref: stable tag `v7.0.2`
- Commit: `22f0b463e7a5e579904dd6211a520321035526f7`
- Package version: `7.0.2`
- Runtime: Node.js (plugin uses Node built-ins; no runtime dependencies declared in `package.json`)
- License: MIT (`LICENSE`, copyright Jesse Vincent, 2025)
- Additional LICENSE/NOTICE files: none found in the upstream repository
- Captured: 2026-12-03
- BPoltosi destination: `third_party/superpowers/`
- State: `copied` (not yet adapted, integrated, or validated)

## Included complete module components

- `skills/`: 13 complete engineering skills with every reference, prompt, helper script and asset used by each: brainstorming, parallel-agent dispatch, plan execution, branch finalization, code-review request/receipt, subagent-driven development, systematic debugging, TDD, Git worktrees, bootstrap, verification and plan writing.
- `.opencode/` and `index.js`: complete OpenCode plugin entry point, bootstrap injection, skill registration and host-version mappings.
- `.pi/`: Pi package extension referenced by the upstream `package.json`.
- `tests/`: complete selected test groups for OpenCode, brainstorming server, subagent helper paths, systematic debugging, skill layout and skill size.
- `docs/`, `README.md`, `RELEASE-NOTES.md`, `package.json`, `LICENSE`, `CODE_OF_CONDUCT.md`.

## Excluded upstream repository content

- `skills/diagnosing-superpowers/`: diagnostics specific to the upstream Superpowers project, not a reusable engineering practice for BPoltosi.
- `skills/writing-skills/`: skill-authoring content includes a substantial Anthropic documentation-derived reference (`anthropic-best-practices.md`) whose separate redistribution terms are not stated in this repository. Excluded rather than assume the root MIT license covers third-party text.
- `.claude-plugin/`, `.codex-plugin/`, `.cursor-plugin/`, `.antigravity-plugin/`, `.devin-plugin/`, `.hermes-plugin/`, `.kimi-plugin/`, `.muse-plugin/`, `.agents/`, hooks for other hosts, release/sync scripts and brand assets not required by the selected OpenCode skill module.

## Integrity

`MANIFEST.sha256` records SHA-256 for every copied file from the clean `v7.0.2` working tree. Destination hashes were compared against source files: 124 entries, zero mismatches. The manifest itself and this provenance file are intentionally not self-hashed.

## Security and validation notes

- Static scan covered 171 selected source, test and plugin files: zero private-key or common API-token-pattern matches.
- The optional brainstorming visual companion loads a versioned Prime Radiant logo from `primeradiant.com`; upstream documents that the request contains the Superpowers version only, not project prompts/content or click data. Disable this request in BPoltosi by setting `SUPERPOWERS_DISABLE_TELEMETRY=1` (also recognized upstream: `DISABLE_TELEMETRY` and `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`).
- The brainstorming server defaults to loopback and uses a per-session token. It also supports configurable non-loopback binding; `BRAINSTORM_OPEN=1` can launch a browser and `BRAINSTORM_OPEN_CMD` can supply a command. Do not enable remote binding or custom open commands without explicit policy and sandbox review.
- The OpenCode plugin uses the host client and filesystem to register skills/inject bootstrap context; no direct LLM provider SDK or provider API calls were found in the inspected plugin path. All model requests remain the host/LiteLLM responsibility.
- Pure Node checks passed on the copied module: syntax checks for the OpenCode plugin and brainstorming server; bootstrap caching (skill present and absent), OpenCode hook registration, session bootstrap/classification/recovery, and skill registration (13 selected skills). Host-level OpenCode integration tests and the local brainstorming server test suite were not run.
- The selected module is not yet active in OpenCode; no host configuration or symlinks were changed.
- Status remains `copied`; these focused unit checks do not constitute full upstream or BPoltosi acceptance validation.
