# Plan: first-class per-profile main model selection

## Goal

Make it possible to set and inspect a different **main model** for each Hermes profile, without changing the global/default profile unintentionally.

The intended UX should be explicit and profile-scoped, e.g.:

- `hermes profile set-model <profile> --provider <provider> --model <model>` for non-interactive/scriptable use.
- `hermes profile model <profile>` or `hermes --profile <profile> model` for interactive picker use.
- `hermes profile list` / dashboard profile list should clearly show each profile's configured main model/provider.

## Current context / assumptions

From inspecting the codebase:

- Profiles are already isolated by `HERMES_HOME`.
  - `hermes_cli/main.py::_apply_profile_override()` pre-parses `--profile/-p` before other Hermes imports and points `HERMES_HOME` at `~/.hermes/profiles/<name>`.
  - Each profile has its own `config.yaml`, `.env`, sessions, memory, skills, logs, cron, gateway, etc.
- The main model is stored in `config.yaml` under `model`.
  - Current supported shapes include a bare string and a dict.
  - The model picker/dashboard now commonly write the dict shape:
    ```yaml
    model:
      provider: openrouter
      default: openai/gpt-4.1
      base_url: ""
      context_length: 0
    ```
- `hermes_cli/profiles.py::_read_config_model()` already reads a model/provider from any profile's `config.yaml` for display.
- Profile cloning already copies `config.yaml` for `--clone`, so cloned profiles currently inherit the source model unless changed afterward.

Important implication: **there is no deep architectural conflict with per-profile models because profile-specific config already exists.** The feature is mostly about making the behavior first-class, explicit, non-interactive where needed, documented, tested, and available in profile management surfaces.

## Potential conflicts / interactions

### 1. Existing per-invocation model overrides

Hermes has one-turn/session override mechanisms such as:

- `hermes chat --model/-m ...`
- `hermes chat --provider ...`
- Slash/runtime model switching in active sessions
- Cron job model/provider overrides
- Delegation-specific `delegation.model` / `delegation.provider`

These should **not** be replaced by per-profile defaults. Precedence should remain:

1. Explicit invocation/session/job override.
2. Active profile's `config.yaml` main model.
3. Environment/provider auto-detection fallback.

### 2. Environment variables

`HERMES_INFERENCE_PROVIDER`, provider API keys, and `.env` may still influence routing. The plan should not silently ignore env overrides. Documentation and tests should clarify that a profile default model is a default, not an unconditional lock.

### 3. Running gateway processes

A profile's gateway may already be running with the old model loaded. Changing that profile's `config.yaml` should require a restart/new session for predictable behavior. This is consistent with existing model/config changes.

### 4. Profile cloning

`hermes profile create <name> --clone` copies the source `config.yaml`, so it will also copy that profile's main model. This is probably desirable, but the new UX should provide a way to override during creation or immediately afterward.

Open design option:

- Add `hermes profile create NAME --model MODEL --provider PROVIDER` as a convenience, or defer this and document `hermes profile set-model NAME ...`.

### 5. Dashboard/web config flattening

`hermes_cli/web_server.py` normalizes `model` to a flat string for general config editing and has `/api/model/set` for main model changes. If the dashboard lets users edit a profile other than the currently active profile, it must write that target profile's `config.yaml`, not the currently active `HERMES_HOME` config.

### 6. Custom providers and direct endpoints

Do not store API keys in `config.yaml` if the existing provider flow expects `.env` or provider entries. For custom providers, preserve existing behavior:

- `model.provider`
- `model.default`
- optional `model.base_url`
- existing `providers` / `custom_providers` entries
- env-ref templates in config must be preserved where current code does so.

## Proposed approach

### Storage model

Use the existing profile-local `config.yaml` as the source of truth. Do **not** introduce a new global `profiles.models` map and do **not** put model defaults in `profile.yaml`.

Rationale:

- This matches existing profile isolation.
- It avoids duplicate sources of truth.
- It preserves backup/export/import/clone behavior.
- It keeps `get_hermes_home()` / `HERMES_HOME` semantics intact.

### New helper functions

Add profile-safe helpers in `hermes_cli/profiles.py`:

- `read_profile_model(profile_name_or_dir) -> tuple[str | None, str | None]`
- `set_profile_model(profile_name_or_dir, *, provider: str, model: str, base_url: str = "", context_length: int | None = None) -> None`

Implementation details:

- Resolve profile names with existing `resolve_profile_env()` / profile path helpers.
- Read and write `<profile_dir>/config.yaml` directly.
- Preserve unrelated config keys.
- If `model` is currently a string, upgrade to dict form.
- Clear stale `base_url` and `context_length` when switching provider/model unless explicitly supplied, mirroring `/api/model/set` behavior.
- Reuse existing atomic YAML writing utilities if available in `hermes_cli.config` rather than manual writes.

### CLI UX

Add one scriptable profile command and one optional interactive alias.

Recommended minimum:

```bash
hermes profile set-model <profile> --provider <provider> --model <model>
```

Optional follow-up:

```bash
hermes profile model <profile>
```

This interactive version can temporarily resolve the profile, set `HERMES_HOME`, and call the existing `select_provider_and_model()` flow. However, because `main.py::_apply_profile_override()` runs very early, a non-interactive `set-model` helper is safer and easier to test first.

Expected behavior:

- `hermes profile set-model default --provider openrouter --model anthropic/claude-sonnet-4.6`
- `hermes profile set-model coder --provider openai-codex --model gpt-5.5-codex`
- `hermes profile show coder` displays the newly configured provider/model.
- `hermes -p coder chat` uses the coder profile's model unless `--model` or another runtime override is supplied.

### Dashboard/API UX

If the web dashboard already has profile-management endpoints, extend them rather than adding a new config source.

Likely API additions in `hermes_cli/web_server.py`:

- `GET /api/profiles` should continue returning model/provider per profile.
- Add or extend an endpoint like:
  - `POST /api/profiles/{name}/model`
  - body: `{ "provider": "...", "model": "...", "base_url": "" }`
- Internally call the same helper from `hermes_cli.profiles`.

If profile-specific dashboard editing does not exist yet, document this as a follow-up and implement CLI first.

## Step-by-step implementation plan

### 1. Confirm exact current behavior with tests

Add or update tests proving the baseline:

- A named profile's `config.yaml` can contain a different `model.provider` and `model.default` from the default profile.
- `hermes_cli/profiles.py::_read_config_model()` correctly reports both string and dict model shapes.

Likely file:

- `tests/hermes_cli/test_profiles.py`

### 2. Add profile model read/write helpers

Modify:

- `hermes_cli/profiles.py`

Add helper functions that:

- Resolve `default` to the default Hermes home.
- Resolve named profiles to `profiles/<name>`.
- Load YAML safely.
- Preserve unrelated config keys.
- Normalize model config to dict form.
- Write via atomic YAML utility if available.

Edge cases to cover:

- Missing profile -> `FileNotFoundError` / clear CLI error.
- Existing bare string `model: foo` -> converted to dict with `default: new-model`.
- Existing `model.base_url` and `model.context_length` -> cleared on provider/model switch unless explicitly supplied.
- Existing `providers`, `auxiliary`, `delegation`, `toolsets` keys preserved.

### 3. Add CLI command

Modify:

- `hermes_cli/main.py`
- Possibly `hermes_cli/commands.py` only if slash/help command registry is relevant for profile subcommands; otherwise argparse setup in `main.py` may be enough.

Add:

```bash
hermes profile set-model PROFILE --provider PROVIDER --model MODEL [--base-url URL] [--context-length N]
```

Expected CLI output:

```text
✓ Set main model for profile 'coder'
  Provider: openai-codex
  Model:    gpt-5.5-codex
  Restart any running gateway/session for this profile to pick up the change.
```

Validation:

- Require non-empty provider and model.
- Reuse provider validation if there is a light-weight resolver that does not require interactive auth.
- Do not require credentials at set time; missing credentials should still be reported by `hermes doctor` / runtime, because model selection and auth setup are separable in current Hermes.

### 4. Make profile display clearer

Modify:

- `hermes_cli/profiles.py`
- Any profile list/show rendering code in `hermes_cli/main.py` or profile command handlers.
- `hermes_cli/web_server.py` if dashboard list is exposed through API.

Ensure:

- `hermes profile list` shows model/provider per row when available.
- `hermes profile show NAME` includes model/provider and config path.
- Empty/unconfigured model is displayed as `(not set)` rather than blank.

### 5. Optional: interactive profile model picker

If the UX needs an interactive picker per profile, add:

```bash
hermes profile model PROFILE
```

Implementation options:

- Safer option: spawn a subprocess:
  ```bash
  hermes --profile PROFILE model
  ```
  This naturally triggers `_apply_profile_override()` before imports.
- In-process option: temporarily set `HERMES_HOME` and call `select_provider_and_model()`, but this is riskier because many modules cache profile paths at import time.

Recommendation: use subprocess for interactive picker if implemented, and keep `set-model` as the deterministic/testable path.

### 6. Update docs

Modify likely docs:

- `website/docs/user-guide/profiles.md`
- `website/docs/reference/profile-commands.md`
- Possibly `website/docs/user-guide/configuration.md`

Document:

- Each profile can have its own `config.yaml` and main model.
- How to set it non-interactively.
- How `--model`, `--provider`, cron overrides, and delegation overrides take precedence over profile defaults.
- Gateway restart/new session requirement.

### 7. Add tests

Likely test files:

- `tests/hermes_cli/test_profiles.py`
- `tests/hermes_cli/test_apply_profile_override.py`
- `tests/hermes_cli/test_model_provider_persistence.py`
- If dashboard endpoint added: a new or existing `tests/hermes_cli/test_web_server*.py`

Test cases:

1. `set_profile_model()` writes only the target profile's config.
2. Setting model on `default` does not alter a named profile.
3. Setting model on a named profile does not alter default.
4. Bare string model config is upgraded to dict form.
5. Existing unrelated config keys are preserved.
6. Stale `base_url` / `context_length` are cleared unless explicitly provided.
7. `profile list` / `profile show` reads and displays the correct per-profile model.
8. `hermes -p coder` still resolves `HERMES_HOME` before config load.
9. Runtime `--model` override continues to win over profile default.
10. Cron job model override continues to win over profile default if the scheduler has a job-level model configured.

### 8. Validation commands

Run focused tests first:

```bash
python -m pytest tests/hermes_cli/test_profiles.py -q -o 'addopts='
python -m pytest tests/hermes_cli/test_apply_profile_override.py -q -o 'addopts='
python -m pytest tests/hermes_cli/test_model_provider_persistence.py -q -o 'addopts='
```

If web dashboard endpoint is touched:

```bash
python -m pytest tests/hermes_cli -q -o 'addopts=' -k 'profile or model or web_server'
```

Before PR:

```bash
python -m pytest tests/ -q -o 'addopts='
```

## Files likely to change

- `hermes_cli/profiles.py`
  - Add profile model read/write helpers.
  - Possibly improve display formatting helpers.
- `hermes_cli/main.py`
  - Add argparse subcommand and handler for `hermes profile set-model`.
  - Optional interactive `hermes profile model` wrapper.
- `hermes_cli/web_server.py`
  - Only if adding dashboard/API support for setting another profile's model.
- `website/docs/user-guide/profiles.md`
- `website/docs/reference/profile-commands.md`
- `website/docs/user-guide/configuration.md`
- `tests/hermes_cli/test_profiles.py`
- `tests/hermes_cli/test_apply_profile_override.py`
- `tests/hermes_cli/test_model_provider_persistence.py`
- Optional dashboard tests if API changes are included.

## Risks and tradeoffs

- **Risk: duplicate source of truth.** Avoided by using profile-local `config.yaml` only.
- **Risk: in-process profile switching is unsafe.** Many modules cache `HERMES_HOME`; use subprocess for interactive `hermes profile model PROFILE` if needed.
- **Risk: custom provider metadata is lost.** Preserve existing model dict keys unless intentionally clearing stale model-specific keys.
- **Risk: users expect live sessions/gateway to switch immediately.** Document restart/new-session requirement and print a note after CLI changes.
- **Risk: current behavior already technically supports this.** The PR should frame the change as making per-profile models first-class/scriptable/discoverable rather than inventing a new config layer.

## Open questions

1. Should `hermes profile create NAME` accept `--model` and `--provider` at creation time, or is `profile set-model` enough?
2. Should `hermes profile model NAME` be interactive via subprocess, or should users just run `hermes -p NAME model`?
3. Should setting a profile model validate credentials immediately, or merely persist the requested default and let `doctor`/runtime report missing credentials?
4. Should dashboard support profile-scoped model changes in the first PR, or should the first PR focus on CLI + docs + tests?

## Recommended first PR scope

Implement the small, safe core first:

1. `set_profile_model()` helper in `hermes_cli/profiles.py`.
2. `hermes profile set-model PROFILE --provider PROVIDER --model MODEL`.
3. Clear profile list/show display updates if needed.
4. Focused tests.
5. Docs.

Then consider dashboard and creation-time convenience flags as follow-up PRs.
