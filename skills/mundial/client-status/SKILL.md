---
name: client-status
description: Handle Mundial Partners client management — generate client status reports, run the onboarding checklist for a new client, and QA deliverables before they go out. Use for "write a status update for client X", "onboard new client Y", "what's the onboarding checklist", "QA this deliverable", or any recurring client-comms / account-management task. Reads mundial-context.md for templates and voice; pulls project state from Drive/Gmail.
---

# client-status

Consistent, on-time client communication is what makes a firm feel trustworthy. This skill standardizes the three recurring client touchpoints: onboarding, status reporting, and deliverable QA. It **prepares** client-facing material as drafts; David reviews and sends.

## Before anything: load context

**Read `mundial-context.md`** → **Templates** (status report, onboarding checklist paths) and **Voice** (client comms are on-voice). If missing, invoke `mundial-context` to fill those sections first.

## Modes

### Status report
1. Gather current state: read the project's Drive folder / notes (`search_files`, `read_file_content`) and recent client thread (`search_threads`) for what shipped, what's in progress, and blockers.
2. Fill the status-report template. Default structure if none exists:
   - **Since last update** — what was delivered (concrete).
   - **In progress** — what's underway + expected date.
   - **Blocked / needs client** — anything waiting on them, named clearly.
   - **Next** — the immediate next steps.
3. Write it in Mundial voice, honest and specific. Don't hide slips — surface them with a plan.
4. Output as a **draft** (Gmail `create_draft` to the client contact, or a doc) for David to review. Do not send.

### Onboarding a new client
Generate/run `clients/<client>/onboarding.md` from the onboarding template. Default items (tailor to the offer):
- Kickoff scheduled; goals + success criteria captured.
- Access/credentials received and stored securely (reference where — never paste secrets).
- SOW signed; invoice #1 scheduled (hand to `finance-ops`).
- Comms cadence + point of contact agreed.
- Project workspace/folder created in Drive.
Run as a state-check: mark done vs outstanding, name the owner of each open item.

### Deliverable QA
Before a deliverable goes to a client, run a QA pass:
- Matches the SOW scope (no missing items, no unrequested scope creep).
- On-voice and free of typos / placeholder text / internal notes.
- Facts, figures, and client name correct.
- Files open and render; links work.
Report a pass/fail with the specific issues found. Fail loudly rather than waving it through.

## Guardrails
- **Draft-first.** No client email or deliverable is sent without David's explicit approval.
- **Secrets stay secret.** Reference where client credentials live; never paste them into reports or logs.
- **Honesty over polish.** A status report that hides a slip is worse than none — surface problems with a plan.

## Verify
Report what was produced, where it lives, and confirm nothing was sent to the client.

## Test cases
1. "Write this week's status update for client X" → pulls project + thread state, fills template on-voice, drafts (not sends) to the contact.
2. "Onboard new client Y" → produces/updates the onboarding checklist, marks done vs outstanding, hands invoicing to `finance-ops`.
3. "QA this deliverable before I send it" → checks against SOW + voice + correctness, returns pass/fail with specifics.
4. Missing template/voice → invokes `mundial-context` first.
