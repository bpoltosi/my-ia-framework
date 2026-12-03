# OpenSpec upstream provenance

- Upstream: https://github.com/Fission-AI/OpenSpec
- Branch: `main`
- Commit: `7413e4142d8e1639f03dd718f654b771cc2b874d`
- Package version: `2.3.0`
- License: MIT (`LICENSE`, copyright FISSION AI INC, 2025)
- Captured: 2026-12-03
- BPoltosi destination: `third_party/openspec/`
- State: `copied` (not yet adapted, integrated, or validated)

## Included complete module components

- `src/`: full CLI, commands, core lifecycle/store/schema/validation/template implementation, adapters, telemetry, utilities and UI.
- `bin/`: CLI entry point.
- `skills/`: complete upstream OpenSpec skills, including referenced files.
- `schemas/`: schema definitions and all bundled templates.
- `test/`: upstream test suite and fixtures associated with the selected implementation.
- `scripts/`: package scripts and supporting binary installer assets.
- Runtime/build metadata: `package.json`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`, `tsconfig.json`, Vitest configuration/setup, `build.js`, ESLint configuration.
- Upstream usage, security and release context: `README.md`, `install.md`, `SECURITY.md`, `CHANGELOG.md`.
- `LICENSE`: preserved MIT license and copyright notice.

## Excluded upstream repository content

- `openspec/`: upstream repository's own project specs, proposals, archives, work items and project-specific `config.yaml`; these are project data, not the reusable engine. The copied implementation contains the lifecycle and storage mechanisms that create and manage these structures.
- `.agents/`: contributor/release/documentation skills for maintaining the upstream repository, not the end-user OpenSpec skills selected by the plan.
- `docs/`, `docs-lab/`, `website/`, `assets/`, `.github/`, `.changeset/`, and development-container files: not required to operate the selected CLI/skills/schema module.

## Integrity

`MANIFEST.sha256` records SHA-256 for every copied file, calculated from the clean upstream working tree at the pinned commit. Destination hashes were compared against the source working tree during the copy. The manifest itself and this provenance file are intentionally not self-hashed.

## Security and validation notes

- Root license reviewed: MIT; no additional LICENSE/NOTICE/COPYING files were found in the cloned repository.
- Static inspection identified outbound anonymous PostHog telemetry (`src/telemetry/`), an npm registry update check and an opt-in self-update path (`src/core/version-check.ts`), plus subprocess and filesystem operations used by CLI features. These have not been disabled or adapted in the upstream snapshot.
- Do not activate this copy in the BPoltosi runtime until telemetry is disabled by default, outbound update behavior is governed, command/filesystem permissions are mapped to BPoltosi policy, and model access is verified to remain behind LiteLLM.
- Upstream tests were not run: `pnpm` is not installed on the inspection machine. Node.js `v26.7.0` is present and satisfies the declared `>=22.20.0` engine, but this alone does not establish compatibility.
- Status therefore remains `copied`; no claim of security approval, integration, or validation is made.
