# Spec Kitty upstream provenance

- Upstream: https://github.com/spec-kitty/spec-kitty
- Selected ref: stable tag `v3.2.7` (not the newer 4.0.0 release-candidate line)
- Commit: `fb4e8fa9810d053e31d94e9ccc71259b4946c7db`
- Package version: `3.2.7`
- Runtime: Python `>=3.11`
- License: MIT (`LICENSE`, copyright Spec Kitty Contributors)
- Additional LICENSE/NOTICE files: none found in the selected source tree at this tag
- Captured: 2026-12-03
- BPoltosi destination: `third_party/spec-kitty/`
- State: `copied` (not yet adapted, integrated, or validated)

## Included complete module components

- `src/`: all six upstream packages (`kernel`, `mission_runtime`, `runtime`, `specify_cli`, `charter`, `glossary`) and their internal dependencies, templates, skills and resources.
- `tests/`: complete upstream test tree and fixtures (all test categories, including mission, work-package, lane, Git/worktree, review, accept/merge, integration, contract and architectural coverage).
- `scripts/`: complete upstream script set, including Git hooks, validators and test/release support scripts.
- `contracts/`: upstream contract fixtures.
- `docs/`: selected operational/architectural material: ADRs, API, architecture, guides, context, configuration, security, contracts, changelog, integrations, development/testing and linked assets.
- Root package/runtime metadata: `pyproject.toml`, `uv.lock`, `pytest.ini`, `ruff.toml`, `Makefile`, `run_tests.sh`, `.python-version`, `README.md`, `CHANGELOG.md`, `SECURITY-POSITION.md`, `LICENSE`.

## Excluded upstream repository content

- `.kittify/`, `kitty-specs/`, `kitty-ops/`: upstream repository's own project configuration, missions/specifications and operational records; not reusable engine modules.
- `plans/`, `research/`, `research-outputs/`: upstream project-specific planning and research corpus.
- `site/`, `.github/`, contributor/maintenance-only root files and unrelated website/release assets.
- `packages/`, `acceptance-jvm/`, `pins/` and `packs/` are not present in the selected `v3.2.7` tree; no files were fabricated or copied from `main` to fill those gaps.

## Integrity

`MANIFEST.sha256` records SHA-256 for every copied file from the clean `v3.2.7` working tree. Destination hashes were compared against source files: 5,649 entries, zero mismatches. The manifest itself and this provenance file are intentionally not self-hashed.

## Security and validation notes

- Root MIT license was retained; no additional nested LICENSE/NOTICE/COPYING files were found at this tag.
- Static scan covered 5,136 files under `src/`, `tests/` and `scripts/`. Two token-shaped strings were found in `tests/migration/test_mission_state_repair.py`; both are explicit dummy test fixtures (`xoxb-1234-...` and an all-`C` fake GitHub token), not live credentials.
- Provider scan found no OpenAI/Anthropic SDK imports or provider API endpoints in the scanned source/test/script files. Matches were only documentation and tests that explicitly forbid such imports. This supports, but does not replace, BPoltosi's LiteLLM adapter validation.
- The module uses Git subprocesses and filesystem mutation for worktree/lifecycle operations, plus HTTPX/Requests/WebSockets, file locking and cryptography for external integration/authentication/sync surfaces. These operations must be constrained by BPoltosi permissions and sandbox policy before activation.
- Upstream `SECURITY-POSITION.md` describes the core as a deterministic workflow CLI, says it does not force unrestricted external-agent modes, and treats autonomous orchestration as optional/external. The BPoltosi integration must preserve those boundaries and must not let a worktree substitute for a security sandbox.
- Declared external Python dependencies include `spec-kitty-events>=6.0.0,<7.0.0` and `spec-kitty-tracker>=0.4,<0.5`; they are not vendored here. Exact dependency resolution is preserved in `uv.lock`.
- Upstream tests were not run: no Python executable was available in PATH. Dependencies were not installed and no upstream scripts were executed.
- Status therefore remains `copied`; no claim of security approval, integration, or validation is made.
