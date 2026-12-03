# GitHub Spec Kit upstream provenance

- Upstream: https://github.com/github/spec-kit
- Branch: `main`
- Commit: `2a559c5e4517902884f021ca1b0d2cbfd6226c09`
- Package version: `1.4.8.dev0` (from `pyproject.toml`)
- License: MIT (`LICENSE`, copyright GitHub, Inc.)
- Additional nested license: `extensions/template/LICENSE` (upstream template placeholder; preserved verbatim)
- Captured: 2026-12-03
- BPoltosi destination: `third_party/spec-kit/`
- State: `copied` (not yet adapted, integrated, or validated)

## Included complete module components

- `extensions/`, `integrations/`, `presets/`, `workflows/`, `bundles/`: full selected catalog modules, manifests, scripts, commands, catalog snapshots and workflow-step assets.
- `src/specify_cli/`: complete CLI/runtime implementation, catalogs, bundler, integration runtime, workflow and step execution, policy and file-handling components.
- `templates/` and `scripts/`: templates and scripts referenced by the runtime and extension assets.
- `tests/`: upstream test suite and fixtures.
- `docs/`: operational documentation for extensions, integrations, presets, bundles, workflows and workflow steps.
- `pyproject.toml`, `LICENSE`, `SECURITY.md`, `README.md`, `CHANGELOG.md`, `spec-driven.md`, `DEVELOPMENT.md`, `CITATION.cff`.

## Excluded upstream repository content

- `.specify/`: repository-specific configuration/state, not the reusable runtime module.
- `.github/`, `.devcontainer/`, newsletter/media assets, translated README copies, and repository-maintenance files not required by the selected module.

## Integrity

`MANIFEST.sha256` records SHA-256 for every copied file, calculated from the clean upstream working tree at the pinned commit. Destination hashes were compared against source files during copying: 1,007 entries, zero mismatches. The manifest itself and this provenance file are intentionally not self-hashed.

## Security and validation notes

- Root MIT license and the nested extension-template license were retained.
- Static inspection of 444 files found subprocess execution and Git helpers, filesystem operations, HTTP/authentication integrations (including Azure DevOps and GitHub/Bitbucket-related modules), and credential-handling configuration. The extension template contains placeholder API-key fields; these are examples, not credentials.
- These capabilities remain upstream behavior. Before activation, BPoltosi must constrain subprocess/file/network permissions, route any model calls through LiteLLM, and review which integrations are enabled. Extension scripts must not be run in the main environment before sandboxed validation.
- Upstream tests were not run: `uv` is present but no `python` executable is available in PATH; dependencies were not installed and no upstream scripts were executed.
- Status therefore remains `copied`; no claim of security approval, integration, or validation is made.
