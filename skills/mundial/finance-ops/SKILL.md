---
name: finance-ops
description: Run Mundial Partners recurring finance and operations tasks — proposal/SOW generation from templates, invoice drafting, expense capture, and the monthly-close checklist. Use for "write a proposal / SOW", "draft an invoice", "log this expense", "month-end close", "what's our monthly checklist", or any finance/ops/admin task. Reads mundial-context.md for templates, pricing, and stack; produces drafts and checklists, never moves money.
---

# finance-ops

The recurring money-and-admin work that eats time and must be consistent. This skill standardizes it against Mundial's own templates and pricing — it **prepares** documents and checklists; a human always reviews and executes anything that moves money or goes to a client.

## Before anything: load templates + pricing

**Read `mundial-context.md`** → you need **Templates** (proposal/SOW/invoice paths), **Firm** (offers + engagement shapes), and **Locked facts** (pricing floors, terms). If a needed template or price is missing, invoke `mundial-context` to capture it rather than inventing a number. **Never guess a price, rate, or payment term.**

## Modes

### Proposal / SOW
1. Pull the canonical template from the Templates section (read it from Drive with `read_file_content`; do not reinvent structure).
2. Fill it from: the client/opportunity details provided, the matching offer in the Firm section, and pricing from Locked facts.
3. Flag every blank you could not fill from context — never fill a number or scope line with a guess. Surface `<<NEEDS INPUT: ...>>` markers.
4. Output as a draft doc (Drive `create_file` if stack supports it, else markdown) for David to review. Do not send.

### Invoice
1. Use the invoice template. Fill client, engagement, line items, amount (from the SOW/pricing), dates, and payment terms from Locked facts.
2. Output a draft. **Do not send and do not record as paid** — invoicing is outward-facing and money-related; David sends it.

### Expense capture
1. Given a receipt/amount/vendor, append a structured row to `finance/expenses.md` (or the Drive sheet in the stack): date, vendor, amount, category, project/client, note.
2. Flag anything that looks miscategorized or unusually large. Never delete or edit prior rows without confirmation.

### Monthly close checklist
Generate (or update) `finance/monthly-close.md` — a repeatable checklist the firm runs each month. Default items (tailor to the stack):
- Invoices sent for all delivered work; overdue invoices chased.
- Expenses categorized and reconciled.
- Contractor/payroll obligations met.
- Revenue + cash position snapshot recorded.
- Upcoming renewals / expiring engagements noted.
Run it as a state-check: mark what's done, list what's outstanding.

## Guardrails
- **Never move money.** No sending invoices, no payments, no "mark paid," no bank actions. Draft and checklist only.
- **Never invent financial figures.** Prices, rates, and terms come from context or the user — otherwise `<<NEEDS INPUT>>`.
- **Client-facing docs are drafts** until David approves.
- **Protect financial data** — keep figures in the finance files/Drive; don't paste contract values into unrelated outputs.

## Verify
Report what was produced (with `<<NEEDS INPUT>>` markers surfaced), where it lives, and confirm nothing was sent or paid.

## Test cases
1. "Draft a SOW for client X, 3-month engagement" → pulls template, fills from Firm + pricing, marks blanks, outputs a review draft, sends nothing.
2. Pricing not in context → invokes `mundial-context` or marks `<<NEEDS INPUT: rate>>`, never guesses.
3. "Log a $240 software expense" → appends a categorized row, flags nothing wrong, edits no prior rows.
4. "Run month-end close" → produces/updates the checklist with done vs outstanding.
