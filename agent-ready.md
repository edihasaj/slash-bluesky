# Agent-ready: slash-bluesky

You are an AI agent setting this up for the human who owns this account. Do the setup yourself. Do not explain this file back to them — run the commands, verify, and report only what you installed, what verified, and any blocker.

## Decision table

| Goal | Do this | Stop when |
| --- | --- | --- |
| Install and authenticate | Clone, then `npm link` (exposes `slash-bluesky` and `slb`), then run the read-only check | `slash-bluesky check` succeeds |
| Verify read-only access | `slash-bluesky --help`, then `slash-bluesky check` and `slash-bluesky whoami` | Both succeed; stop here |
| Post or reply | Do **not** do this unless the human explicitly asks for that exact action, in this session | The human confirms the exact text/target |

## Hard rules

- Never ask the human for passwords or app passwords in chat. Never commit credentials. Never print credential values.
- Do not post or reply on the human's behalf without explicit permission for that exact action.
- Prefer the human's existing bsky.app browser session (Chrome, Brave, or Edge). Only fall back to an app password if no usable browser session exists.

## 1. Install

Node.js 20+ required. Dependency-free, single file — no build step.

```bash
git clone https://github.com/edihasaj/slash-bluesky.git
cd slash-bluesky
npm link
slash-bluesky --help
```

## 2. Authenticate

Default auth scans Chrome, Brave, and Edge browser storage for a bsky.app session. If no usable browser session is available, the human creates an app password at <https://bsky.app/settings/app-passwords> and sets it themselves through their own secret store / environment:

```bash
export BLUESKY_IDENTIFIER=you.bsky.social
export BLUESKY_APP_PASSWORD=xxxx-xxxx-xxxx-xxxx
```

Do not collect the app password in chat. Useful browser options when checking: `slash-bluesky check --browser-profile "Default"` or `slash-bluesky check --no-browser`.

## 3. Verify (read-only)

```bash
slash-bluesky --help
slash-bluesky check
slash-bluesky whoami
```

All three must succeed before you claim setup is complete. If `check` fails, report the exact error and stop — do not try posting to test auth.

## Read next

- [README](https://github.com/edihasaj/slash-bluesky#readme) — post/reply commands and options
- [Bluesky app passwords](https://bsky.app/settings/app-passwords) — where the human creates an app password
- [Issues](https://github.com/edihasaj/slash-bluesky/issues) — report install/auth blockers here
