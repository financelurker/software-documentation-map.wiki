- **Status:** accepted (2026-12-13)
- **Decided by:** financelurker
- **Implemented in:** https://github.com/financelurker/software-documentation-map/pull/1

## Context

SDM has three license areas: core, CLI and built-in plugins under AGPL-3.0-only (plus a commercial license), the plugin SDK under Apache-2.0, and the specification under Apache-2.0 (schemas, code) and CC-BY-4.0 (text). Each area must be releasable on its own with its own changelog. In Phase 1, spec, SDK and core change together, and spec changes must land with schema, docs, tests and changelog in one pull request.

## Options

1. **One monorepo with separate Mix projects** (`spec/`, `sdk/`, `core/`, `cli/`, `plugins/<name>/`, each with its own `mix.exs`, lockfile, license and changelog).
2. **Umbrella project.** Shares lockfile and config, which blurs license and release boundaries; `in_umbrella` dependencies cannot be published to Hex.
3. **Several repositories from the start** (core, SDK, spec). Hard license boundaries, but every spec change needs coordinated PRs across repositories, and CI, CLA and determinism tests exist three times.
4. **Hybrid:** spec in its own repository, the rest as in option 1. Pays off only once other implementations use the spec.

## Decision

Option 1.

## Consequences

- License boundaries are folder boundaries, enforced in CI: SPDX headers per folder, dependency direction `spec <- sdk <- core <- cli` (plugins depend only on `spec` and `sdk`; Apache-2.0 projects never depend on AGPL projects), and a dependency license allowlist.
- Hex packages cannot depend on paths: siblings are path dependencies during development and resolve from Hex with `SDM_HEX=1` when publishing.
- One CI, one CLA setup, one determinism test across the whole chain.
- Releases are tagged per package (for example `sdk-v0.1.0`).
- Spec and SDK can later be split out with history (`git subtree split`) once external plugin authors or other implementations need them. The decision is easy to reverse.
