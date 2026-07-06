---
name: bizdev-outreach
description: Run a Mundial Partners outreach cycle end to end — find and enrich fit leads, draft personalized first-touch and follow-up emails in Mundial's voice, and log them for tracking. Use for "find leads", "who should we reach out to", "draft outreach to X", "write a follow-up to Y", "build a prospect list", or any business-development / cold-outreach / lead-gen task. Wraps Apollo (leads) + Gmail (drafts) and reads mundial-context.md for ICP and voice.
---

# bizdev-outreach

Turn "we need more pipeline" into a concrete, personalized, logged outreach cycle. This skill is a **capability wrapper** over the lead + email tools plus Mundial's own ICP and voice.

## Before anything: load context and check tools

1. **Read `mundial-context.md`** (see the `mundial-context` skill for its location). You need the **ICP** section to search leads and the **Voice** section to write. If the file or those sections are missing, invoke `mundial-context` to fill just those, then continue.
2. **State-check tools.** Confirm the lead and email tools are actually available this session before promising a full cycle:
   - Leads: Apollo tools (e.g. `apollo_mixed_people_search`, `apollo_contacts_search`, `apollo_people_match`, `apollo_organizations_enrich`).
   - Email: Gmail tools (e.g. `create_draft`, `search_threads`).
   If a tool is missing, say so and fall back (Apollo missing → ask for a lead list or use the LinkedIn/scrape path; Gmail missing → output drafts as text for manual paste).

## The cycle

### 1. Find + enrich leads (Apollo)
- Translate the ICP into a search: titles, company size, industry, geography, the fit trigger.
- Search with `apollo_mixed_people_search` (people) / `apollo_mixed_companies_search` (accounts). Start with a **small batch (5–10)** and confirm the shape is right before pulling more.
- Enrich the promising ones (`apollo_people_match` / `apollo_organizations_enrich`) to get the buyer's role, company signals, and a personalization hook.
- Drop anyone hitting an ICP **disqualifier**. Quality over volume — a tight 8 beats a loose 50.

### 2. Draft outreach in Mundial's voice (Gmail)
For each lead, draft — never send without approval — a **first-touch email**:
- Uses the **Voice** section rules (tone, do/don't words, sign-off) from context.
- Opens with a *specific* hook tied to that lead (a company signal, role, or trigger) — no "I came across your profile."
- One clear ask, short. States the relevant Mundial offer in one line, mapped to their likely need.
- Create it with `create_draft` (draft only). Keep bodies plain, no tracking pixels, no attachments unless asked.

Also draft a **2-step follow-up** per lead (send +3 business days, +7): shorter, adds one new angle, easy out. Label them clearly so they're queued, not sent.

### 3. Log it
- Append each lead to a tracking record: name, company, title, hook used, draft link/id, planned follow-up dates, status = `drafted`.
- Preferred location: a `bizdev/outreach-log.md` (or a Drive sheet if the stack lists one). This is the persistent artifact future cycles read to avoid double-touching the same person.

## Guardrails

- **Draft-first, always.** Never send an email without David's explicit per-batch approval. This is outward-facing and hard to reverse.
- **No mass blasting.** Personalize each. If asked for volume beyond what can be personalized, push back.
- **Respect disqualifiers and prior contacts.** Check the outreach log before drafting to avoid re-hitting someone.
- **Protect PII.** Lead data stays in the log/CRM; do not paste it into unrelated outputs or external services.

## Verify before reporting done

Report: how many leads found vs kept (and why dropped), how many drafts created (with a sample), where they live, and the follow-up schedule. Confirm nothing was sent.

## Test cases
1. "Find 10 leads matching our ICP and draft intros" → reads ICP, pulls ≤10, enriches, creates Gmail drafts in Mundial voice, logs them, sends nothing.
2. Missing `mundial-context.md` → invokes `mundial-context` for ICP + Voice first.
3. Apollo tool unavailable → says so, asks for a list or offers the scrape path instead of failing silently.
4. A lead already in the outreach log → skipped or flagged, not re-drafted.
