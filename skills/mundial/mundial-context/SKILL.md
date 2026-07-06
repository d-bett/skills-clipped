---
name: mundial-context
description: Create and maintain mundial-context.md — the single source of truth about Mundial Partners (what the firm sells, ideal-client profile, brand voice, tool stack, template locations, locked facts) that every other mundial/* skill reads before acting. Use when setting up the Mundial skill layer, when a mundial skill reports the context file is missing, or when firm facts change (new offer, new ICP, voice change, new tool).
---

# mundial-context

Every `mundial/*` skill (bizdev-outreach, content-repurpose, finance-ops, client-status) depends on firm-specific facts it must never guess. This skill produces and maintains the one file that holds them: **`mundial-context.md`**.

## Where the file lives

Look for it, in order, and use the first that exists:
1. `mundial-context.md` in the current working directory / repo root
2. `~/.mundial/context.md`

If neither exists, create option 1 in the current directory (or `~/.mundial/context.md` if the cwd is not a Mundial workspace). Tell the user the path.

## Build it by interview — never invent content

This is an **interview-and-patch** skill (same discipline as `interview-style-doc-building`): ask one focused question, wait, patch the file with David's answer in his words, ask the next. Do **not** draft firm facts from assumptions — a wrong ICP or off-brand voice quietly poisons every downstream skill.

Order of sections to fill (skip any David says is not relevant yet):

1. **Firm** — what Mundial Partners is, in one line. What it actually sells (offers/services), and the price/engagement shape of each.
2. **ICP (ideal client profile)** — who you sell to: industry, company size, title of the buyer, region, and the trigger that makes them a fit. Be concrete (this drives all lead search).
3. **Voice** — how Mundial writes. Tone, formality, do/don't words, formatting rules, email sign-off. (This replaces the David-Ondrej `copywriting` voice, which is a different person's brand.)
4. **Stack** — which tools back each domain: CRM/lead source (e.g. Apollo), email (e.g. Gmail), docs/storage (e.g. Google Drive), accounting, calendar. Note which are available as agent tools vs manual.
5. **Templates** — links/paths to canonical templates in Drive: proposal, SOW, invoice, status report, onboarding checklist. A skill should reuse these, not reinvent them.
6. **Locked facts** — dated decisions that must not be re-litigated (positioning, pricing floors, "we do not take X clients").

## File format

```markdown
# Mundial Partners — Context

_Single source of truth for the mundial/* skills. Keep tight. Interview to change, never auto-fill._

## Firm
- What we are: ...
- What we sell: ...

## ICP
- Industry / size / buyer title / region: ...
- Fit trigger: ...
- Disqualifiers: ...

## Voice
- Tone: ...
- Do: ...  Don't: ...
- Email sign-off: ...

## Stack
- Leads/CRM: ...  | Email: ...  | Docs: ...  | Accounting: ...  | Calendar: ...

## Templates (Drive links/paths)
- Proposal: ...  | SOW: ...  | Invoice: ...  | Status report: ...  | Onboarding: ...

## Locked facts (dated)
- YYYY-MM-DD — ...
```

## Rules

- **One question at a time.** Patch the file after each answer, before asking the next.
- **His words, not yours.** Preserve David's phrasing for voice and positioning especially.
- **Keep it short.** If it runs past ~1.5 screens it has become a plan, not a compass — tighten.
- **State-check for downstream skills:** when another `mundial/*` skill runs and the file is missing or a needed section is blank, it should invoke this skill to fill just that gap, then continue.
- **Never commit firm secrets.** Reference where credentials live; do not paste keys, client PII, or contract figures beyond what the file legitimately needs.

## Verify

After building or updating, re-read the file and confirm in one line: which sections are complete and which are still blank (blank sections are the next things to fill).
