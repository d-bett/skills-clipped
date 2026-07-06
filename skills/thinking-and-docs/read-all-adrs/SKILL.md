---
name: read-all-adrs
description: Read every ADR markdown file in the project's docs/adr/ folder, in full, so you have complete context on past decisions before acting. Use only when explicitly invoked (e.g. "/read-all-adrs").
disable-model-invocation: true
---

# read-all-adrs

Read **every** ADR `.md` file in this project's `docs/adr/` folder, start to finish, before doing anything else.

This is not optional and not a skim. ADRs record decisions that must not be re-litigated or contradicted. Missing one leads to work that quietly conflicts with a settled decision.

## Procedure

1. List the folder: `ls docs/adr/` (if it does not exist, say so and stop — there is nothing to read).
2. Read each `.md` file **in full** — not the first lines, not a summary, the whole file.
3. Read them in numeric order so supersessions are applied in sequence (a later ADR can override an earlier one).
4. When done, confirm in one line how many ADRs you read, and flag any that supersede or contradict earlier ones.

## Rules

- Read **every** file. Do not sample, do not stop early, do not rely on filenames to guess content.
- If an ADR is marked superseded, note which ADR replaces it and treat the replacement as current.
- Do not summarize back the full contents unless asked — the point is that *you* now hold the context, not to reprint it.
