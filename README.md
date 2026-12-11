# OpenCode Config

My personal OpenCode V2 configuration, including Google **Antigravity OAuth** access via [`opencode-antigravity-auth`](https://github.com/NoeFabris/opencode-antigravity-auth).

## Files

| File | Purpose |
| :--- | :--- |
| `opencode.json` | Main OpenCode config: plugin entry, default model, agents |
| `package.json` | Plugin dependency (`opencode-antigravity-auth`) |
| `antigravity.json` | Antigravity plugin settings |
| `cli.json` | TUI-only settings (theme, diffs, sidebar) |

Ignored (never committed): `node_modules/`, `antigravity-accounts.json` (OAuth credentials), `antigravity-logs/`, `service.json`.

---

## Setup on a New Machine

Requires **OpenCode 2.1.2+** and **Node.js 20+**.

```bash
git clone https://github.com/Ov3rCl0ckd/opencode-config.git ~/.config/opencode
cd ~/.config/opencode
npm install                  # also applies patches/opencode-antigravity-auth+2.1.2.patch
opencode auth login google   # choose "Google OAuth (Antigravity)"
```

Then verify:

```bash
opencode models
opencode run --model=google/antigravity-gemini-4-carbon-high "Reply exactly WORKING"
```

OpenCode reads global config from `~/.config/opencode/` on **all platforms**, including Windows (`C:\Users\<You>\.config\opencode\`). Do not use `%APPDATA%`.

---

## How the Plugin Is Loaded

`opencode.json` points at the locally installed package with a **relative path**:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["./node_modules/opencode-antigravity-auth"],
  "model": "google/antigravity-gemini-4-carbon-medium",
  "agents": {
    "build": { "mode": "primary" },
    "plan": { "mode": "primary" }
  }
}
```

- `plugins` (plural) is the OpenCode V2 key; `plugin` is deprecated.
- The relative path is portable across Windows/macOS/Linux, so no home-directory path needs editing.
- If you prefer the npm registry instead of `npm install` in this folder, swap it for `"opencode-antigravity-auth@latest"`.
- `providers.google.models` overrides are kept for reference. They are **not** required — the plugin discovers every model your signed-in Google accounts can use and caches the catalog for one hour, and any entry not in that catalog is disabled automatically.

### Included patch (needed on OpenCode 2.2+)

`patches/opencode-antigravity-auth+2.1.2.patch` is applied automatically by `npm install` through the `postinstall` script. It fixes problems in the published 2.1.2 build:

- **`Antigravity plugin has been disposed`** (upstream [#610](https://github.com/NoeFabris/opencode-antigravity-auth/issues/610)) — OpenCode creates one plugin instance per location, but the provider/SDK registrations are global. When an idle location is evicted or the config reloads, that instance's cleanup disposes the registration that running sessions still hold. The patch keeps a reload-stable registry of instances and forwards stale requests to the instance that replaced them in the same workspace (based on upstream PR [#613](https://github.com/NoeFabris/opencode-antigravity-auth/pull/613)).
- **Google `429` masked as `403 Forbidden`** (upstream [#622](https://github.com/NoeFabris/opencode-antigravity-auth/issues/622), PR [#623](https://github.com/NoeFabris/opencode-antigravity-auth/pull/623)) — neutralizes the `tools.opencode.session_move` string that Google's filter rejects, and stops treating a bare `429` as a reason to fall back to the gemini-cli quota path.
- Treats `resource has been exhausted` as a capacity error instead of quota exhaustion.

The patch is tied to plugin version **2.1.2**. If you upgrade the plugin, delete `patches/`, reinstall, and check whether upstream shipped the fixes. On an already-running OpenCode, `Antigravity plugin has been disposed` can still appear for sessions created before the patched module loaded — restart with `opencode service restart` (or fully quit and reopen OpenCode).

---

## Models Currently Available

Availability depends on your own Google account. On mine the plugin exposes 20 Antigravity models:

**Gemini 4** — 1M context / 262k output
- `antigravity-gemini-4-carbon-{low,medium,high}`
- `antigravity-gemini-4-neon-{low,medium,high,xhigh}`
- `antigravity-gemini-4-hydrogen-{low,medium,high,xhigh,tiered-high,tiered-xhigh}`

**Claude 5.5** — 1M context / 128k output
- `antigravity-claude-opus-5-5-{low,medium,high}`
- `antigravity-claude-sonnet-5-5-{low,medium,high}`

**Other**
- `antigravity-gemini-3.5-flash-lite`

Model IDs use `provider/model` form, so e.g. `google/antigravity-gemini-4-neon-high`. The trailing `-low`/`-medium`/`-high` is part of the real model ID, not a variant selector.

Refresh the catalog any time with `/antigravity` → **Refresh available models**, or wait for the hourly cache to expire.

---

## Accounts & Quotas

Run `/antigravity` (alias `/ag`) inside OpenCode to:

- See saved Google accounts and the active one
- Check remaining quota and reset times for Claude, Gemini Pro, and Gemini Flash
- Add, verify, enable/disable, re-authenticate, or delete accounts
- Refresh the model list

Add a second account by running `opencode auth login google` again — existing accounts are kept and requests rotate between them.

Accounts live in `~/.config/opencode/antigravity-accounts.json`. **Back it up but never commit it** — it contains OAuth refresh tokens.

---

## Plugin Settings (`antigravity.json`)

Pick based on how many Google accounts you have:

```jsonc
// 1 account — keeps prompt cache
{ "$schema": "https://raw.githubusercontent.com/NoeFabris/opencode-antigravity-auth/main/assets/antigravity.schema.json", "account_selection_strategy": "sticky" }

// 2-3 accounts — smart rotation (default)
{ "account_selection_strategy": "hybrid" }

// 4+ accounts or parallel subagents — max throughput
{ "account_selection_strategy": "round-robin", "pid_offset_enabled": true }
```

Other useful keys: `keep_thinking` (default `false`), `session_recovery` (`true`), `quiet_mode` (`false`), `debug` (`false`), `auto_update` (`true`).

---

## Troubleshooting

- **`API key not valid`** — you selected a native Google model. Use a `google/antigravity-*` ID; Antigravity OAuth hides the API-key catalog.
- **Port 51121 in use during login**
  - Windows: `netstat -ano | findstr :51121` then `taskkill /PID <PID> /F`
  - macOS/Linux: `lsof -i :51121` then `kill -9 <PID>`
- **`invalid_grant`** — token revoked. Re-authenticate from `/antigravity`, or delete `antigravity-accounts.json` and run `opencode auth login google`.
- **Safari login fails on macOS** — Safari HTTPS-Only blocks `http://localhost:51121`. Use Chrome/Firefox.
- **Gemini CLI models return a permission error** — enable `cloudaicompanion.googleapis.com` in a Google Cloud project and add `"projectId"` to that account entry.
- **Config changes not applied** — run `/reload`, or `opencode service restart`.

> Unofficial plugin. Using third-party OAuth clients with Google services can trigger rate limits or account restrictions. Use at your own risk.
