# Changelog

## 0.0.11

### Feature

- Catalog refreshed from `/ai/models/search` (2026-12-14 snapshot): 22
  chat-capable models, 21 primary-agent eligible.
- `@cf/deepseek-ai/deepseek-v4.1-flash-1214` is the new development default -
  `DEFAULT_MODEL`, `FALLBACK_MODELS[0]` and `plugin_defaults.json`. The live
  catalog lists it as `available` and primary-agent eligible with a
  1,048,576-token context, $0.30/M input and $1.20/M output; chat and tool
  calling are confirmed, and it returns reasoning content on the wire. The
  previous `-1017` build stays bundled, resolvable and offered (as
  `available`), never dropped.
- `MODEL_FAMILIES_BY_ID` maps `-1214` to `deepseek-flash`, and
  `scripts/regenerate-fixtures.py` now carries the new default in
  `DEFAULT_MODEL`, `PRIMARY_AGENT_MODELS`, `CURATED_RANKS` and
  `CURATED_REASONS`, so a regeneration can never silently revert it.
- No `reasoning_effort` ladder is asserted for `-1214`: the live catalog
  reports reasoning as `unknown`, so no effort field is sent and the model
  reasons by default.

### Fix

- `_cloudflare_llm_request_middleware` accepts the core's `request=` call
  shape. Hermes' middleware chain
  (`hermes_cli.middleware.apply_llm_request_middleware`) passes the request as
  a keyword, not as the positional `payload` envelope this hook was written
  against, so every Cloudflare request raised
  `missing 1 required positional argument: 'payload'`. The hook now rebuilds
  the envelope when `payload` is absent; both shapes work.

### Change

- Bumped package version from 0.0.10 to 0.0.11 (crates `auth-cloudflare` and
  `auth-hermes-cloudflare` incl. the path-dep pin, package.json, plugin.yaml,
  BINARY_VERSION, README badges).
- Regenerated `fixtures/plugin_defaults.json`, `workers_ai_catalog.json`,
  the bundled model fixtures and `docs/catalog.generated.{yaml,md}` from the
  fresh snapshot.
- Tests that pinned `-1017` as the default now assert `-1214`: the
  normalisation, picker-fallback and fallback-order cases in `catalog.rs`, and
  the export display-name case in `main.rs`.

## 0.0.10

### Feature

- Catalog refreshed from `/ai/models/search`: the account now lists 20
  chat-capable models. Two of them are new to the bundled catalog:
    - `@cf/thinkingmachines/inkling-2-small` - 1,048,576-token context,
      text+image input, $0.30/M input and $1.00/M output, listed by Cloudflare
      as primary-agent eligible. Added to `PRIMARY_AGENT_MODELS`.
    - `@cf/cloudflare/clairic-flash` - 65,536-token context, $0.10/M input,
      listed as primary-agent eligible.
- New `DEPRECATED_MODELS` const (catalog policy). Deprecation is an upstream
  fact: an id Cloudflare stops listing stays resolvable and still classifies,
  but it is never the default, never primary-agent eligible, and never offered
  by the picker. `ModelPolicy::status_for` checks it before the curated
  entries, so a delisted model that used to be experimental
  (`@cf/zai-org/glm-5.3-flash`) now reports `deprecated`, and
  `@cf/zai-org/glm-5.3` remains the sole experimental model.
- `scripts/regenerate-fixtures.py` is now ADDITIVE. `retained_ids()` keeps every
  id already shipped in `FALLBACK_MODELS` that the fresh snapshot no longer
  lists, marks it deprecated, and rewrites `DEPRECATED_MODELS` from that set -
  so a future refresh can never silently shrink the offline catalog, and a
  model Cloudflare restores drops back out of the deprecated set on its own.
  `plugin_defaults.json` carries the same entries as
  `status: deprecated, primary_agent_eligible: false`, and
  `primary_agent_models` is a union rather than a snapshot intersection.

### Change

- Bundled fallback catalog is 33 models: the 19 live non-hidden models plus 14
  retained deprecated ids (`kimi-k2.7-code`, `deepseek-v4-pro-0813`,
  `deepseek-v4-flash-0731`, `glm-5.3-flash`, `glm-5.2`, `kimi-k2.6`,
  `qwq-32b`, `qwen3-30b-a3b-fp8`, `llama-3.2-1b-instruct`,
  `llama-3.2-3b-instruct`, `llama-3.1-8b-instruct-fp8`,
  `deepseek-r1-distill-qwen-32b`, `nemotron-3-120b-a12b`,
  `granite-4.0-h-micro`).
- Bumped package version from 0.0.9 to 0.0.10 (crates `auth-cloudflare` and
  `auth-hermes-cloudflare` incl. the path-dep pin, package.json, plugin.yaml,
  BINARY_VERSION, README badges, version fixture).
- Kept `ureq` on 2.12 and ignored semver-major `ureq` bumps in
  `.github/dependabot.yml`: 3.x renamed the `tls` feature, so the bot's weekly
  3.4 bump failed every check (`package depends on ureq with feature 'tls' but
ureq does not have that feature`) and had to be reverted by hand each time.

## 0.0.9

### Feature

- Live catalog refreshed from `/ai/models/search` (32 models); the plugin
  defaults and model fixtures were regenerated from the fresh snapshot via
  `scripts/regenerate-fixtures.py`.
- DeepSeek V4 Flash (`@cf/deepseek-ai/deepseek-v4-flash-0731`) is bundled and
  selectable again next to DeepSeek V4.1 Flash
  (`@cf/deepseek-ai/deepseek-v4.1-flash-1017`), which stays the development
  default. Both generations are in `PRIMARY_AGENT_MODELS`, the bundled Rust
  model fixtures, and the plugin's generated defaults; V4 Flash is an
  `available` model, never the default.
- Restored `crates/auth-cloudflare/fixtures/models/deepseek-v4-flash-0731.json`
  with the live rates ($0.44/M input, $1.32/M output, 1,048,576-token
  context).

### Change

- Bumped package version from 0.0.8 to 0.0.9 (crates `auth-cloudflare` and
  `auth-hermes-cloudflare` incl. the path-dep pin, package.json, plugin.yaml,
  BINARY_VERSION, README badges, version fixture).

## 0.0.8

### Feature

- New default model: `@cf/deepseek-ai/deepseek-v4.1-flash-1017` (DeepSeek
  V4.1 Flash) - a 552B-backbone multimodal MoE with 1,048,576-token context,
  function calling, reasoning (`none`/`low`/`high`/`max`, default `high`),
  and native image+text input, at Cloudflare's published rates ($0.30/M
  input, $1.20/M output, $0.006/M cached input). It replaces
  `deepseek-v4-flash-0731` as the development default everywhere: Rust
  `DEFAULT_MODEL` / `FALLBACK_MODELS` ordering, the bundled policy, the
  plugin's generated `plugin_defaults.json`, capability tables
  (tool-capable, reasoning efforts, vision-confirmed, model family), model
  fixtures, docs, and the dev profile. The previous default stays in the
  catalog as an `available` model.
- Live catalog refreshed from `/ai/models/search` (32 models); the curated
  fallback list and the plugin fixtures were regenerated from the fresh
  snapshot via `scripts/regenerate-fixtures.py`; `docs/catalog.generated.*`
  re-exported.

### Change

- Bumped package version from 0.0.7 to 0.0.8 (crates `auth-cloudflare` and
  `auth-hermes-cloudflare` incl. the path-dep pin, package.json, plugin.yaml,
  BINARY_VERSION, README badges, version fixture).
- `REASONING_EFFORTS_BY_MODEL` records the v4.1 default's documented
  `none|low|high|max` enum; the plugin's `CLOUDFLARE_REASONING_EFFORTS`
  wire constant stays on the `low|medium|high` subset valid on every plugin
  model (`medium` maps to `high` on the v4.1 surface, so it never 400s).

## 0.0.7

### Change

- Credential env vars conflated to exactly two: `CLOUDFLARE_ACCOUNT_ID`
  and `CLOUDFLARE_API_TOKEN`. The `AUTH_CLOUDFLARE_*` aliases and the
  legacy `HERMES_CUSTOM_API_CLOUDFLARE_COM_API_KEY` key are removed from
  the Rust core (config precedence, CLI usage, doctor output), the plugin
  (constants, `plugin.yaml` env_vars, error messages), docs and CI
  (fixtures job). `plugin.yaml` env_vars now mirrors the profile
  contract; the account-id pool-seeding guard is unchanged.
- Adopted the Aphrodite parent-side hook set (post-commit / post-merge /
  post-checkout / pre-push auto-bump parent gitlinks; `.gitattributes`
  pins LF for hook files) - the submodule's gitlink can no longer drift.
- Bumped package version from 0.0.6 to 0.0.7 (crates `auth-cloudflare`
  and `auth-hermes-cloudflare` incl. the path-dep pin, package.json,
  plugin.yaml, BINARY_VERSION, README badges, version fixture).

## 0.0.6

### Feature

- New `hermes cloudflare auth` command: registers the configured API token
  into Hermes' auth store (the credential pool, same mechanism as
  `hermes auth add`) under both provider keys, so delegated subagents -
  which are spawned with a fresh environment - resolve the key from disk
  instead of failing with 401. It prunes the junk account-id-as-key entry
  the pool seeded, clears exhaustion, and persists `.env` when missing.
- `api_token()` / `account_id()` now fall back to `~/.hermes/.env` and the
  credential pool after the process env, matching stock Hermes'
  `get_env_value_prefer_dotenv` + pool resolution.

### Fix

- The account id is no longer declared in the profile's `env_vars`: stock
  `_api_key_env_fields()` treats every non-URL env var as an api-key
  credential, so the account id was seeded into the credential pool and
  tried as a key after the real token got rate-limited - the exact 401
  `Authentication error` agents saw. It is read directly (`account_id()`)
  for the derived base URL; the autocompletion is unchanged.

### Change

- Bumped package version from 0.0.5 to 0.0.6 (crates `auth-cloudflare` and
  `auth-hermes-cloudflare` incl. the path-dep pin, package.json, plugin.yaml,
  BINARY_VERSION, README badges, version fixture).
- Test suite: hermetic credential-pool registration tests
  (`tests/test_auth_registration.py`), env/url disk-fallback isolation.
- CI-only parent-side fixes since 0.0.5 (no crate source changes): ureq
  pinned back to 2.12 (3.x renamed the tls feature), plugin pytest jobs
  provision `HERMES_AGENT_SRC`.

## 0.0.5

### Fix

- Compatibility-check error hints now point at the real command:
  `auth-hermes-cloudflare upgrade` (alias of `install`) instead of the
  non-existent `install --upgrade` option.

### Change

- Bumped package version from 0.0.4 to 0.0.5 (crates `auth-cloudflare` and
  `auth-hermes-cloudflare` incl. the path-dep pin, package.json, plugin.yaml,
  BINARY_VERSION, README badges, version fixture).

## 0.0.4

### Change

- Bumped package version from 0.0.3 to 0.0.4 (crates `auth-cloudflare` and
  `auth-hermes-cloudflare` incl. the path-dep pin, package.json, plugin.yaml,
  BINARY_VERSION, README badges, version fixture).
- CI/release machinery only (no crate or plugin source changes):
    - Build.yml Finalize now checks out submodules (in-tree `SHA256SUMS.txt`
      generation previously failed on the missing child tree) and pushes the
      child commit via a Release-environment fine-grained PAT
      (`PLAYFORM_RELEASE_PAT`), failing loudly when the secret is missing.
    - Check.yml fixture validation recognizes the generated
      `plugin_defaults.json` fixture.

## 0.0.3

### Change

- Bumped package version from 0.0.2 to 0.0.3 (crates `auth-cloudflare` and
  `auth-hermes-cloudflare` incl. the path-dep pin, package.json, plugin.yaml,
  BINARY_VERSION, README badges, version fixture).
- Catalog refresh + fixture regeneration tooling:
    - `scripts/regenerate-fixtures.{py,sh}` regenerate the six model fixtures,
      the `catalog.rs` status lists (FALLBACK_MODELS 22 → 26, picking up
      glm-5.2, gemma-4-26b-a4b-it, gemma-sea-lion-v4-27b-it, glm-5.3-flash),
      the plugin fixture, `plugin_defaults.json`, and
      `docs/catalog.generated.{yaml,md}` from a live Workers AI snapshot
      (offline `--snapshot` mode; idempotent; curated fields preserved;
      runs `cargo fmt` + prettier after generation).
    - The catalog docs exporter now emits prettier-clean 2-space YAML.
- Binary shipping trust model (ported from Aphrodite):
    - Build.yml Finalize generates the in-tree
      `plugins/auth-hermes-cloudflare/SHA256SUMS.txt` (BINARY_VERSION header +
      four per-target blocks) and commits it inside the child submodule.
    - Publish.yml: new `Bump-Plugin-Gitlink` job advances the parent gitlink
      to the child tip carrying the fresh checksums.
    - `download.sh` validates release assets against the in-tree
      `SHA256SUMS.txt` first, the per-target release asset second, and warns
      (does not fail) when neither exists; hard-fails on checksum mismatch.
- Plugin (`plugins/auth-hermes-cloudflare` submodule, e760a5a → 80fe1e4):
    - Reasoning-effort vocabulary (`low|medium|high`) + clamping.
    - Lowercase `cloudflare` provider naming consistency.
    - `models sync` + vision model support.
    - Deep Hermes integration (middleware, hooks, error classification).
    - Model defaults now load from generated `fixtures/plugin_defaults.json`
      (defensive fallback; offline-safe; binary-first catalog unchanged).
    - Fixture + catalog refresh; in-tree checksum trust.
- Tooling: `Update.sh` action-version updater; formatting infra
  (`Maintain/Format.sh`, `.prettierignore`, prettier-plugin-sh,
  prettier 3.9.8).
- Chore: removed `.githooks` (recursive submodule self-gitlink commits);
  scrubbed internal references; README/docs cleanup.

## 0.0.2

### Change

- Bumped package version from 0.0.1 to 0.0.2 (crates `auth-cloudflare` and
  `auth-hermes-cloudflare`, package.json, plugin.yaml, BINARY_VERSION,
  README badges, version fixture).
- Plugin (`plugins/auth-hermes-cloudflare` submodule, 4fe36c2 -> e760a5a):
    - Removed the `fixed_base_url` constructor kwarg that crashed plugin
      discovery on stock hermes-agent cores (`TypeError: unexpected keyword
argument`); the legacy flag is now set post-construction only when the
      base class declares it.
    - Declared `CLOUDFLARE_BASE_URL` in the profile `env_vars` (stock
      `*_BASE_URL` -> `ProviderConfig.base_url_env_var` mapping); the setup
      wizard pre-fills the Base URL prompt from the account-derived URL, and
      `inference_base_url()` prefers the env override when set (trailing
      slash normalized).
    - `hermes cloudflare setup` writes the derived URL to `~/.hermes/.env`
      under `CLOUDFLARE_BASE_URL` (merged from the parallel implementation).
    - Fixed README title (`Auth-Auth-Hermes-Cloudflare` -> `Auth-Hermes-Cloudflare`).
- Githooks:
    - `pre-commit` refuses commits on a detached HEAD (branch guard) so
      submodule auto-commits can never dangle.
    - New `post-commit` + `post-checkout` + `lib/bump-submodule-gitlink.sh`:
      the parent's gitlink is auto-bumped to the latest submodule commit, and
      a detached submodule HEAD is re-attached to `Current` automatically.
    - `post-merge` made executable (submodule re-sync).
- Release process: `Publish.yml` converted to crates.io trusted publishing
  (OIDC via `crates-io-auth-action`), `Cloudflare/v0.0.1` -> `v0.0.2` tag
  examples in `skills/cloudflare-release-workflow/SKILL.md`.

## 0.0.1

### Change

- Initial release: `auth-cloudflare` core + JSON CLI, `auth-hermes-cloudflare`
  Hermes adapter crate, `auth-hermes-cloudflare` model-provider plugin, and
  the GitHub release `Cloudflare/v0.0.1` (12 assets, per-target checksums).
