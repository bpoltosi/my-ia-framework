# BMAD Method upstream provenance

- Upstream: https://github.com/bmad-code-org/BMAD-METHOD
- Selected ref: stable tag `v7.1.0`
- Commit: `d3861524fe06d70d3acfe28e993b6671f50ee022`
- Package metadata version: `0` in `pyproject.toml`; release identity is the immutable `v7.1.0` tag
- Runtime: Python `>=3.11`; `pyproject.toml` declares no runtime dependencies
- License: MIT (`LICENSE`, copyright BMad Code, LLC, 2025)
- Trademark restrictions: `TRADEMARK.md` preserved; BMAD/BMad names and logos are not licensed by MIT and must not be used as BPoltosi product branding or imply endorsement
- Captured: 2026-12-03
- BPoltosi destination: `third_party/bmad-method/`
- State: `copied` (not yet adapted, integrated, or validated)

## Included complete module components

- `skills/`: all upstream module families and complete skill trees: core-tools, method (agents/personas, workflows and PM/PO/architect/developer roles), creative, founder, toolsmith/Builder, shared modules, bmod manifests, references, assets and scripts.
- `tools/`: skill authoring/validation, CSV and file-reference validators, quality/dogfood/freshness tooling, release guidance and tool tests/fixtures.
- `tests/` and `evals/`: complete upstream tests and evaluation fixtures.
- `docs/`: complete operational/user documentation accompanying the selected skills and module system.
- Root metadata and attribution: `pyproject.toml`, `uv.lock`, `.python-version`, `.pre-commit-config.yaml`, `.yamllint.yaml`, `action.yml`, `README.md`, `CHANGELOG.md`, `SECURITY.md`, `LICENSE`, `TRADEMARK.md`, `CONTRIBUTORS.md`, `CONTRIBUTING.md`, `banner-bmad-method.png`, `Wordmark.png`.

## Excluded upstream repository content

- `docs-site/`: documentation website build/application, not needed by the skill/module runtime.
- `.github/`, `AGENTS.md`, `.npmrc`, `CNAME` and other repository/CI/website maintenance files not required by the selected module.
- Root brand assets are preserved only as part of upstream README fidelity; they are not approved for BPoltosi branding or marketing.

## Integrity

`MANIFEST.sha256` records SHA-256 for every copied file from the clean `v7.1.0` working tree. Destination hashes were compared against source files: 932 entries, zero mismatches. The manifest itself and this provenance file are intentionally not self-hashed.

## Security and validation notes

- MIT license and trademark notice are both preserved. The MIT grant does not license the BMAD/BMad trademarks or logos.
- Static scan covered 836 files under `skills/`, `tools/`, `tests/` and `evals/`: zero private-key or common API-token-pattern matches.
- The BMAD installer/module system accepts module update sources including `github:`, `https://`, `file:` and `plugin:`; bmod manifests may declare scripts. Installing a third-party module is treated by upstream security guidance as executing its code. Review module sources and script permissions before enabling any remote module or declared script.
- `skills/core-tools/bmad/assets/model-catalog.toml` contains provider labels (Anthropic, OpenAI, Google, etc.) for optional tier suggestions. These are catalog metadata, not evidence of direct provider API calls; the root `pyproject.toml` declares no runtime provider SDK dependencies. BPoltosi must map any model selection to LiteLLM aliases and retain LiteLLM as the only model gateway.
- BMAD includes distinct personas/roles beyond the five BPoltosi agents. They remain upstream definitions only; map them to the existing five roles as skills/specializations rather than activating additional first-level agents.
- Upstream `SECURITY.md` defines the framework as agent instructions read from Markdown and says untrusted installed modules can alter agent behavior; keep this copy quarantined until policy and prompt-injection boundaries are adapted.
- Upstream tests were not run: no Python executable was available in PATH. Dependencies were not installed and no setup/install scripts were executed.
- Status therefore remains `copied`; no claim of security approval, integration, or validation is made.
