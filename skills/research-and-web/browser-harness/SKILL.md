---
name: browser-harness
description: Drive a real Chrome/Chromium browser from an agent via browser-harness — navigate, read the page, click, fill, and script the DOM through a persistent CDP daemon. Use when a task needs a live logged-in browser (not a headless scrape) — filling forms on a real site, acting inside an authenticated session, multi-step web flows, or verifying a page renders. For install/connection setup and troubleshooting, read references/install.md first.
---

# browser-harness

`browser-harness` connects an agent to a real Chrome/Chromium browser (your everyday profile, an isolated profile, or a Browser Use cloud browser) over the Chrome DevTools Protocol. A background daemon holds the connection so calls are fast and the session persists across commands.

Use it when a headless scrape is not enough: you need the user's logged-in session, a page that requires interaction, or visual confirmation that something works. For static public pages, prefer a scrape tool.

## First: is it connected?

Run one probe before anything else. If it prints page info, you are connected — skip setup.

```bash
browser-harness -c 'print(page_info())'
```

If that fails, **read `references/install.md`** and follow the connection flow (`browser-harness --doctor`, then match the failing line). Do not guess at setup — the reference file is the source of truth for Way 1 (real profile) vs Way 2 (isolated profile) vs cloud.

## Core loop

Every browser task follows: **navigate → wait → read → act → re-read**. Never act on a page you have not read the current state of.

```bash
# Inspect current state
browser-harness -c 'print(page_info())'          # url, title, basic state

# Run a script against the page (the -c body is Python in the harness runtime)
browser-harness -c '
  goto("https://example.com")
  # read before acting
  print(page_info())
'
```

- Anchor every action to a state you have just observed. Between an action and the next, re-read — the DOM changes.
- Prefer explicit waits over sleeps: wait for the element/URL you expect, then act.

## Keep the harness current

On each run the harness prints `[browser-harness] update available: X -> Y` (once per day) when a newer release exists. When you see it, update yourself — do not ask:

```bash
browser-harness --update -y
```

`--update` refuses on an editable clone with uncommitted changes; if that happens, tell the user and let them resolve the dirty worktree.

## Diagnostics

```bash
browser-harness --doctor    # version, install mode, daemon + Chrome state, pending update
```

If a call hangs or returns stale results, the daemon is likely wedged — restart it:

```bash
browser-harness -c 'restart_daemon()'
```

## Reference

- **Setup, connection methods, and troubleshooting:** `references/install.md` (canonical — read before touching connection state).
- **Full command/API surface:** `browser-harness --help`. Treat `--help` as authoritative for anything not covered here.

## Notes

- The harness targets the user's **real browser session** by default (Way 1). Never take destructive or account-changing actions in a logged-in session without explicit user confirmation.
- You generally cannot screenshot-verify inside every surface; when unsure a step worked, read the page state (`page_info()`, page text) rather than assuming.
