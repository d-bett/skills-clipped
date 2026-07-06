# Skills System Audit

**Auditor:** AI systems architect / skill-design review
**Date:** 2026-07-06
**Scope:** All 27 skills under `skills/` (5 categories), plus reference files.

---

## 1. Executive Summary

This repository is **David Ondrej's personal agent-skill stack** (`davidondrej-skills`). It is a genuinely high-craft collection — the authoring guidance (`effective-agent-skills`) is best-in-class, and several process skills (`handoff`, `research-prompt`, `teach`, `interview-style-doc-building`) are portable, elegant, and reusable by anyone.

**But there is one finding that dominates all others:** this skill set is hardwired to *one specific person's machine and toolchain* — cmux (macOS-only app), Pi Agent, Codex CLI, Hermes, a private DeepAPI product, a named Hostinger VPS fleet, API keys in `~/.zshrc`, and paths like `~/Documents/code/workspace/`. **21 of 27 skills hardcode the name "David"** and **13 hardcode absolute home paths.**

For the owner of this fork — running **Mundial Partners** (business development, content, finance, operations, creative, personal workflows) — that produces two problems:

1. **Portability:** Most skills silently break or no-op without cmux/Pi/Hermes/DeepAPI installed. They assume an environment you do not have.
2. **Coverage:** Your actual domains have **near-zero representation.** There is no CRM/lead skill, no client-management skill, no content-calendar skill, no finance/bookkeeping skill, no proposal/SOW skill, no meeting-notes skill, no personal-ops skill. The set is a *developer-and-AI-orchestration* toolkit, not a *business operating system*.

**So the honest answer to your question #6 — "does this work as a coherent operating system for my real-world work?" — is: not yet.** It is an excellent toolkit for the wrong operator. The highest-leverage move is not polishing 27 individual files; it is deciding whether to (A) genericize this set into a portable toolkit, or (B) keep the ~8 portable gems and build a new Mundial-Partners-specific layer on top. That decision is yours and is posed at the end.

**What was already fixed in this pass** (direction-independent, objectively correct):

| Fix | Why it mattered |
|---|---|
| `browser-harness/SKILL.md` was a **3-byte `...` placeholder with no frontmatter** — rewrote it into a real skill | The skill could not load or be discovered at all; it was dead |
| `read-all-adrs` contained a **slur + a leftover `TODO` placeholder** — rewrote professionally | Unprofessional, and it violated this repo's own authoring guide |
| `interview-style-doc-building` referenced 3 **nonexistent skills** (`day-plan`, `organize-tasks`, `memory-management`) — repointed to `brain-to-docs` | Dangling references mislead the routing agent |
| `folder-specific-claude-and-agents-md` referenced a **nonexistent `library/…` file** — softened to a safe pointer | Dangling reference |
| Trimmed **time-sensitive dates** in `anti-sleep` and `deep-research` | Violated the guide's "no time-sensitive info" rule |

**Overall system readiness: 6/10** as a portable toolkit for a general operator; **3/10** as an operating system for Mundial Partners specifically. Individual craft is high; targeting and portability are the gaps.

---

## 2. Skill-by-Skill Audit

Scores are **readiness for reliable execution by an AI agent** (1–10), weighted for *this* owner's context.

### agent-orchestration/

#### agent-self-scheduling — 8/10
- **Purpose:** Decide how to run an agent on a schedule/loop — external clock (Camp A) vs Hermes' built-in scheduler (Camp B).
- **Does well:** The Camp A/Camp B split is a clean decision frame. Cron floor, permission-hang gotcha, and "verify it fires" section are exactly the failure modes that bite in practice. Strong.
- **Fragile/missing:** Camp B is 100% Hermes-specific; if you don't run Hermes, half the skill is inert. No mention of the harness-native schedulers you *do* have here (this Claude Code environment has `send_later`/triggers).
- **Edge cases:** Handled well (amnesiac runs, sub-minute loops, silent-when-idle heartbeats).
- **Breadth:** Just right.
- **Agent-executable:** Yes.
- **Improvements:** Add a "Camp C — your harness has a native scheduler" branch. Generalize "David" → "the user."
- **Tests:** (1) "run X every 10 min" → produces a cron line + a verify step. (2) Sub-minute request → refuses cron, offers a loop. (3) Idle heartbeat stays silent.

#### cmux — 7/10
- **Purpose:** Complete control reference for the cmux macOS terminal app (panes, surfaces, browser automation, notifications).
- **Does well:** Extraordinarily thorough and battle-tested — the "ref syntax or fail silently," "never `2>/dev/null`," and move-surface-blank-render lessons are hard-won and correct. This is Pattern-A capability documentation done right.
- **Fragile/missing:** **macOS-only, cmux-only.** Enormous (300+ lines) — near the top of what belongs in one SKILL.md; some of it (socket API, full keyboard map) should be in `references/`. If you don't run cmux, this is dead weight that still consumes discovery tokens.
- **Edge cases:** Exceptionally well covered.
- **Breadth:** Too broad for one file — split.
- **Agent-executable:** Yes, *if* cmux is installed.
- **Improvements:** Move the socket API, keyboard shortcuts, and browser-automation block to `references/`. Keep SKILL.md to detection + core topology + the critical rules.
- **Tests:** (1) Not-in-cmux shell → skill bails cleanly. (2) Read another pane → resolves surface first. (3) Markdown open reuses the right pane.

#### codex-goal-loop — 8/10
- **Purpose:** Explain and author OpenAI Codex `/goal` (persistent plan→act→test→review loop) prompts.
- **Does well:** The 5-part contract, reward-hacking prohibition, meta-prompting trick, and troubleshooting table are excellent. This is a model process skill.
- **Fragile/missing:** Hard version/date gating ("v0.128.0+ (April 30, 2026)"); the date will rot. Requires ChatGPT auth + Codex — inert without them.
- **Edge cases:** Drift, budget-limited, resume-across-sessions all covered.
- **Breadth:** Just right.
- **Agent-executable:** Yes (the deliverable — a goal contract — is producible anywhere).
- **Improvements:** Drop the calendar date, keep the version. Generalize "David."
- **Tests:** (1) "write me a goal to migrate Pydantic" → emits contract, no `/goal` prefix. (2) Vague intent → asks to tighten. (3) Offensive/no-stop-condition task → declines the pattern.

#### delegating-to-agents — 6/10
- **Purpose:** Pick the right sub-agent and drive TUI agents (Pi/Codex/Claude/Hermes).
- **Does well:** The one-line-no-newlines and never-escaped-quotes rules are real, sharp gotchas. Good agent-selection heuristic.
- **Fragile/missing:** Entirely premised on David's exact fleet ("all Pi agents run opus-4.8-fast via OpenRouter at xhigh"). Overlaps heavily with `cmux` on send-syntax. The model claims are time-sensitive.
- **Breadth:** Slightly too narrow-to-one-setup.
- **Agent-executable:** Only in that exact setup.
- **Improvements:** Separate the *portable* TUI-driving rules (newlines, quoting) from the *personal* fleet config. Cross-reference `cmux` instead of restating send syntax.
- **Tests:** (1) "delegate this refactor" → picks Codex, sends one line. (2) Prompt with apostrophes → rephrased, not escaped.

#### fable-safe-prompt — 5/10
- **Purpose:** Minimally rewrite a prompt to reduce false-positive triggers of Claude Fable 5 safety classifiers.
- **Does well:** Honest about limits ("you can't reliably stop guardrails"), surgical-edit discipline, clear swap table.
- **Fragile/missing:** Premise is dual-use and brittle — it's essentially guardrail-evasion guidance, which will itself age poorly as classifiers change. `pbcopy` is macOS-only with no fallback. Niche.
- **Edge cases:** Handles the "purely offensive, no safe rewrite" case correctly (refuses).
- **Agent-executable:** Yes.
- **Improvements:** Add a non-macOS clipboard fallback (or just print). Consider whether this belongs in a *business* skill set at all.
- **Tests:** (1) Benign auth-review prompt → light edits + clipboard confirm. (2) Purely offensive prompt → refuses, recommends fallback.

#### handoff — 9/10
- **Purpose:** Compress a session into a copy-pasteable handoff for a fresh agent.
- **Does well:** Nearly perfect. "State, not instructions," "reference don't duplicate," "capture the why," redact-secrets — this is exemplary process design and fully portable.
- **Fragile/missing:** Almost nothing. Minor: `$TMPDIR` assumption; fine.
- **Breadth:** Just right.
- **Agent-executable:** Yes, anywhere.
- **Improvements:** None material. This is a template for how the others should read.
- **Tests:** (1) Mid-task invoke → produces filled template + file path, phrased as state. (2) Secrets in context → redacted.

#### markdown-rendering — 4/10
- **Purpose:** Open a markdown file in a cmux right pane without blank-render.
- **Does well:** The core lesson (never `move-surface` a viewer) is correct.
- **Fragile/missing/redundant:** **This is a near-verbatim duplicate of a subsection already inside the `cmux` skill.** As a standalone skill it is redundant and macOS/cmux-only. Classic over-modularization.
- **Agent-executable:** Only in cmux.
- **Improvements:** **Delete this skill; it lives inside `cmux` already.** If kept, `cmux` should not also contain the full copy — pick one home.
- **Tests:** N/A (recommend removal).

#### run-deep-swe — 6/10
- **Purpose:** Score any model on the DeepSWE coding benchmark via OpenRouter.
- **Does well:** State-check-first, smoke-test-before-full-run, failure-mode table — solid Pattern-A rigor.
- **Fragile/missing:** Very niche (you benchmark models rarely if ever). Depends on David's dedicated OpenRouter key and Docker. Leaderboard email is a placeholder.
- **Agent-executable:** Yes, with the key + Docker.
- **Improvements:** Fine as-is for its niche. Low priority for a business operator.
- **Tests:** (1) Missing key → stops, asks. (2) Single-task smoke test passes before corpus.

### ops-and-setup/

#### anti-sleep — 7/10
- **Purpose:** Keep a Mac awake via `caffeinate`.
- **Does well:** Correct flags, the "looks stuck but isn't" gotcha, verify-with-`pgrep`. Clean.
- **Fragile/missing:** macOS-only; "David's MacBook" framing. No Linux/Windows equivalent (`systemd-inhibit`, `caffeine`, `presentationsettings`).
- **Agent-executable:** Yes, on macOS.
- **Improvements:** Add a one-line cross-platform note. Generalize the name.
- **Tests:** (1) "keep my mac awake 2h" → correct `-d -i -t 7200` + PID/expiry report.

#### cyber-audit — 7/10
- **Purpose:** Read-only exposure audit for a CVE/breach, writing a structured report.
- **Does well:** The read-only / no-sudo / one-report discipline is excellent and safety-forward. The check menu is a genuinely useful capability library.
- **Fragile/missing:** Hardcoded `~/Documents/` output path (violates the guide's "no absolute paths"). macOS-centric checks. "Match the existing reports" assumes files that don't ship with the skill.
- **Edge cases:** Handles "would require state change → skip and note."
- **Agent-executable:** Yes.
- **Improvements:** Parameterize the output dir. Ship one example report as an asset so "match the format" is self-contained.
- **Tests:** (1) npm supply-chain advisory → greps manifests, writes report, never installs. (2) "Affected" verdict → remediation in Follow-ups, does not run it.

#### pi-custom-model — 6/10
- **Purpose:** Register a custom/variant model slug in Pi so it stops silently falling back.
- **Does well:** Deep, correct root-cause explanation (exact-match registry, silent fallback tell). Real expertise.
- **Fragile/missing:** 100% Pi-specific. Dead weight without Pi.
- **Agent-executable:** Yes, with Pi.
- **Improvements:** Keep only if you run Pi. Otherwise archive.
- **Tests:** (1) Set a `:nitro` default → registers in `models.json`, verifies with `--list-models`.

#### setup-help — 8/10
- **Purpose:** Walk the user through any setup one atomic step at a time, always showing remaining steps.
- **Does well:** Genuinely portable, well-specified format discipline (one step + ≤8 remaining), the "audit against canonical checklist each turn" rule. A reusable gem.
- **Fragile/missing:** Little. "David" framing only.
- **Agent-executable:** Yes, anywhere.
- **Improvements:** Generalize the name; otherwise ship it.
- **Tests:** (1) "help me set up Stripe" → one step + numbered remainder ≤8. (2) New prerequisite discovered mid-flow → inserted in order.

#### vps-server-management — 4/10
- **Purpose:** Operate David's 3 named Hostinger VPS boxes and the agents on them.
- **Does well:** The access-levels ladder (app/SSH/hPanel) is a good security frame.
- **Fragile/missing:** **This is a personal runbook, not a skill** — it hardcodes specific hostnames, IPs, expiry dates, and a Hermes/Dokploy/n8n topology that is entirely David's. Zero value to another operator; actively misleading if run.
- **Agent-executable:** Only against David's infra.
- **Improvements:** For this owner: **remove or replace** with a generic "operate a remote host + on-box agent" skill that reads *your* `infrastructure.md`.
- **Tests:** N/A for this owner (recommend replacement).

### research-and-web/

#### browser-harness — 6/10 (post-fix)
- **Purpose:** Drive a real logged-in Chrome via a CDP daemon.
- **Does well:** `references/install.md` is exemplary — the connection reference (Way 1 vs Way 2 vs cloud, the Chrome 136/144 footguns) is careful and verifiable.
- **Was broken:** SKILL.md was a 3-byte `...` — **fixed this pass** (rewritten with real frontmatter + core loop + honest "full API via `--help`"). Verify the reconstructed API names against the actual tool before relying on it.
- **Agent-executable:** Yes, post-fix.
- **Improvements:** Confirm the Python API surface (`page_info()`, `goto()`, `switch_tab()`) matches the installed harness; correct if drift.
- **Tests:** (1) `browser-harness -c 'print(page_info())'` connects or routes to install.md. (2) Update banner → self-updates.

#### deep-research — 6/10
- **Purpose:** Full research workflow via DeepAPI (prompt → run → cited report file).
- **Does well:** Idempotency-key discipline, cost caps, multi-call synthesis for big topics, clean failure modes.
- **Fragile/missing:** Bound to DeepAPI (David's own product) + his key. The "don't `source ~/.zshrc`, exit 126" workaround is a smell that should be fixed at the shell, not papered over per-skill.
- **Agent-executable:** Yes, with the key.
- **Improvements:** Abstract the key lookup into one shared reference so 4 skills don't each reimplement it. Offer a non-DeepAPI research path.
- **Tests:** (1) Missing key → stops. (2) 402 → tells user to top up, retries same idempotency key.

#### deepapi — 6/10
- **Purpose:** Reference for the DeepAPI scraping/email/research/image/search endpoints.
- **Does well:** Comprehensive endpoint table, per-endpoint safety rules, email-stays-draft default. Thorough.
- **Fragile/missing:** **Self-updating skill** — it fetches `deepapi.co/.../SKILL.md` and overwrites itself. That's a live remote-code-into-your-agent channel and a trust concern the repo's own security checklist warns about. `version:` frontmatter is non-standard. Very long; much is repeated boilerplate.
- **Agent-executable:** Yes.
- **Improvements:** Make self-update opt-in and reviewed, not automatic. Collapse the repeated "Safety:" block into one shared section.
- **Tests:** (1) Scrape with cost cap → sets `maxCostUsd`, polls, reports debit. (2) Email → stays `send:false` unless approved.

#### pi-web-search — 5/10
- **Purpose:** How Pi accesses the web (`pi-web-access`), with a DeepAPI fallback.
- **Does well:** The hard-minimum query counts per "web search / extensive / deep" are a nice forcing function. Clear `workflow:"none"` rule.
- **Fragile/missing:** Description literally says "ONLY for Pi Agents — all other agents have their own web tools." So for *this* Claude-based operator it is **inert by design.**
- **Agent-executable:** Only in Pi.
- **Improvements:** Keep only if you run Pi.
- **Tests:** N/A outside Pi.

#### research-prompt — 9/10
- **Purpose:** Turn a vague need into one self-contained deep-research paragraph.
- **Does well:** Outstanding and fully portable. Source hierarchy, contradiction handling, completion bar, gap round, per-finding output format — this is the best-designed process skill after `effective-agent-skills` and `handoff`.
- **Fragile/missing:** Only the last-line coupling to DeepAPI execution.
- **Agent-executable:** Yes, anywhere.
- **Improvements:** None material. Reuse this as a template.
- **Tests:** (1) Vague topic → one paragraph, numbered sub-questions, constraints, output format. (2) Two unrelated questions → refuses to cram.

#### youtube-transcript — 8/10
- **Purpose:** Fetch a YouTube transcript, DeepAPI primary + yt-dlp fallback.
- **Does well:** Real resilience (server-side primary avoids IP-flagging; local fallback with the json3-not-VTT lesson and the don't-retry-on-bot-flag rule). Good.
- **Fragile/missing:** DeepAPI key coupling; the shared `~/.zshrc` key-read pattern again.
- **Agent-executable:** Yes.
- **Improvements:** Share the key-lookup helper. Otherwise strong.
- **Tests:** (1) Normal video → saves `Channel_Title.txt`, reports cost. (2) No captions → reports empty, no retry loop. (3) 429 → stops.

### skill-authoring/

#### distribute-skill-to-all-agents — 5/10
- **Purpose:** Propagate a skill across the 4 agent skill folders.
- **Does well:** The symlink-trap documentation and byte-count verification are careful.
- **Fragile/missing/conflict:** Declares canonical = `~/.agents/skills/`, but `delegating-to-agents` says Codex skills live in `~/.codex/skills/` and `effective-agent-skills`/`browser-harness install` reference `~/.claude/skills/` and `$CODEX_HOME/skills/`. **Internal instruction conflict about where the canonical skill folder is.** 100% tied to David's exact symlink layout.
- **Agent-executable:** Only in that layout.
- **Improvements:** Reconcile the canonical-path story across all skills into one documented layout, or make it discover the layout at runtime.
- **Tests:** (1) Distribute a skill → all 4 locations show equal byte counts. (2) `.claude` is a real dir not symlink → stops and asks.

#### effective-agent-skills — 10/10
- **Purpose:** The complete guide to writing effective skills.
- **Does well:** Everything. Progressive disclosure, description-as-routing-contract, degrees-of-freedom, validation loops, anti-patterns, security, ship checklist. This is the crown jewel and the standard the rest of the repo should be held to.
- **Fragile/missing:** Nothing. Ironically, **most other skills in this repo violate its rules** (absolute paths, time-sensitive info, hardcoded names, monolithic length). The guide is right; the corpus hasn't caught up.
- **Agent-executable:** Yes.
- **Improvements:** None. Use it as the audit rubric (it essentially is).
- **Tests:** (1) "create a skill for X" → produces frontmatter + lean body + tests, description with what/when/differentiator.

#### folder-specific-claude-and-agents-md — 7/10
- **Purpose:** Generate a folder-scoped CLAUDE.md (+ AGENTS.md symlink).
- **Does well:** The Constraints-vs-Conventions split, "never invent content," maintenance loop, and no-file-trees rules are excellent and portable in spirit.
- **Fragile/missing:** Hardcoded `~/Documents/code/workspace/` path; had a dangling `library/…` reference (**fixed this pass**). `Day N:` commit convention is personal.
- **Agent-executable:** Yes.
- **Improvements:** Parameterize the base path. Generalize the commit convention.
- **Tests:** (1) Point at a real folder → reads it fully, proposes sections, writes file + symlink. (2) Static-reference folder → declines to create one.

### thinking-and-docs/

#### brain-to-docs — 7/10
- **Purpose:** Extract vision/decisions into README + ADRs via Q&A.
- **Does well:** Tight loop, "check docs first," high-variety questions, update-after-every-answer. Portable.
- **Fragile/missing:** Overlaps conceptually with `interview-style-doc-building` (both are Q&A→doc loops). The differentiator (AI proposes vs user authors) is real but under-signposted.
- **Agent-executable:** Yes.
- **Improvements:** Add an explicit "vs interview-style-doc-building" differentiator line (now mirrored on that skill).
- **Tests:** (1) "document this project" → reads existing ADRs, asks 5 varied questions, updates after each.

#### copywriting — 5/10 (for this owner)
- **Purpose:** Write copy in *David Ondrej's* voice (authentic = all lowercase, high-perceived-value, mysterious).
- **Does well:** Crisp voice rules; the authentic/standard split is a good pattern.
- **Fragile/missing:** **The voice is another person's brand.** For Mundial Partners this is the wrong voice entirely — all-lowercase "a bit of mystery" is a personal-creator style, likely off-brand for a partners firm. The *pattern* (a documented voice skill) is great; the *content* must be replaced with your voice.
- **Agent-executable:** Yes (produces the documented voice).
- **Improvements:** Fork into `mundial-voice` with your actual brand voice, tone, and formatting rules.
- **Tests:** (1) "write a tweet" → matches the documented voice. (After retargeting: matches *your* voice.)

#### grill-me — 8/10
- **Purpose:** Relentlessly interview the user to stress-test a plan, one question at a time.
- **Does well:** Small, sharp, portable. "Explore the codebase instead of asking" is a smart rule.
- **Fragile/missing:** Overlaps with `interview-style-doc-building` and `brain-to-docs` on the interview mechanic — but the intent (stress-test vs author-doc) is distinct enough to justify keeping.
- **Agent-executable:** Yes.
- **Improvements:** None material.
- **Tests:** (1) "grill me on this plan" → one question at a time, with a recommended answer each.

#### interview-style-doc-building — 8/10
- **Purpose:** Build a strategic doc where the *user* authors every word; agent only asks + patches.
- **Does well:** Excellent discipline — one question at a time, patch-don't-overwrite, "lists are unordered sets," ask-dynamics-not-names. Real, earned rules.
- **Fragile/missing:** Had dangling refs to `day-plan`/`organize-tasks`/`memory-management` (**fixed this pass**). Overlaps with `brain-to-docs`/`grill-me` on interview mechanics.
- **Agent-executable:** Yes.
- **Improvements:** Done (differentiator vs brain-to-docs now explicit).
- **Tests:** (1) Build a priorities doc → one Q at a time, patches after each, never infers rank from list order.

#### read-all-adrs — 7/10 (post-fix)
- **Purpose:** Force a full read of every ADR before acting.
- **Was broken:** Contained a slur + `TODO` placeholder — **rewritten professionally this pass** with a real procedure (numeric order, supersession handling).
- **Agent-executable:** Yes.
- **Improvements:** Done.
- **Tests:** (1) Repo with 8 ADRs → reads all, reports count + supersessions. (2) No `docs/adr/` → says so and stops.

#### short — 7/10
- **Purpose:** Compress the previous answer.
- **Does well:** Trivial, effective, portable. Correctly `disable-model-invocation`.
- **Fragile/missing:** Overlaps with `copywriting` in spirit; the description already differentiates. Fine.
- **Agent-executable:** Yes.
- **Tests:** (1) "short" → rewrites last reply shorter, does nothing else.

#### teach — 8/10
- **Purpose:** A full multi-session teaching system (MISSION / RESOURCES / lessons / learning-records / glossary).
- **Does well:** Ambitious and genuinely well-designed — fluency-vs-storage-strength, zone-of-proximal-development, desirable difficulty, primary-source citations, the four format files. Portable and impressive.
- **Fragile/missing:** Minor internal inconsistency: SKILL.md lists reference docs as `./reference/*.html` while the format files describe markdown `GLOSSARY.md`/`RESOURCES.md` at root. Large surface for one skill.
- **Agent-executable:** Yes.
- **Improvements:** Reconcile the reference-doc location/format story (html vs md, `reference/` vs root).
- **Tests:** (1) "teach me X" with empty workspace → interviews for MISSION first. (2) Produces a beautiful self-contained lesson HTML tied to the mission. (3) Demonstrated understanding → writes a learning record.

---

## 3. System-Level Audit

### Overlapping responsibilities
- **Interview/Q&A trio:** `brain-to-docs`, `interview-style-doc-building`, `grill-me` all run a one-question-at-a-time loop. Distinct enough to keep, but they should cross-reference each other with crisp differentiators (partially fixed).
- **cmux vs markdown-rendering:** `markdown-rendering` is a verbatim slice of `cmux`. **Redundant — collapse.**
- **cmux vs delegating-to-agents:** both document `cmux send` syntax. De-dupe.
- **Web/research stack:** `pi-web-search`, `deepapi` (web search), `deep-research`, `research-prompt` overlap on "search the web." The layering (prompt-authoring → execution → raw API) is defensible but under-documented as a stack.

### Missing skills (the big gap for Mundial Partners)
None of your actual operating domains are covered. High-value candidates:
- **Business development:** lead capture, CRM update, outreach-sequence drafting, meeting-prep briefs, follow-up drafting. (You have `apollo_io`, `Gmail`, `Google Drive` MCP tools available — skills should wrap those.)
- **Content:** content-calendar, repurpose-long-to-short, brief→draft→edit pipeline, your-voice copywriting.
- **Finance/ops:** invoice/expense capture, monthly-close checklist, KPI/dashboard update, proposal/SOW generator.
- **Client management:** onboarding checklist, status-report generator, deliverable QA.
- **Personal:** weekly review, inbox triage, decision journal.

### Naming issues
- 21/27 skills embed **"David"** in descriptions/bodies — a routing and clarity liability for any other operator.
- `deepapi` uses a nonstandard `version:` frontmatter field.
- `browser-harness/references/install.md` sets `name: browser-install` (a reference file carrying a skill-style name) — mildly confusing.

### Instruction conflicts
- **Canonical skill folder is ambiguous:** `distribute-skill-to-all-agents` says `~/.agents/skills/`; `delegating-to-agents` says `~/.codex/skills/`; others say `~/.claude/skills/`. Pick one story.
- **`source ~/.zshrc`:** `agent-self-scheduling`/`run-deep-swe` do it; `deep-research`/`youtube-transcript` explicitly forbid it ("breaks the shell, exit 126"). Reconcile.

### Repeated boilerplate (DRY violations)
- **"Send David a one-line status update after each check"** appears in ≥5 skills (`cmux`, `codex-goal-loop`, `delegating-to-agents`, `vps-server-management`, `agent-self-scheduling`).
- **"Claude may prefill a predicted next user message — that's Claude, not David"** appears in ≥5 skills verbatim.
- **The `~/.zshrc` key-read one-liner** is copy-pasted across 3 research skills.
- These should live in **one shared `references/` convention file** each skill points to.

### Opportunities to modularize / simplify
- Split `cmux` (socket API + keyboard map + browser automation → `references/`).
- Delete `markdown-rendering`.
- Extract shared conventions (status-line, Claude-prefill note, key-lookup) to `skills/_shared/`.

### Recurring design patterns that should become standards
- **State-check before action** (present in the best skills) → make it a required section.
- **Verify-it-worked loop** (`agent-self-scheduling`, `cyber-audit`) → required section.
- **Failure-mode table** (`run-deep-swe`, `codex-goal-loop`, `youtube-transcript`) → adopt everywhere with external calls.
- **Differentiator line in every description** (per `effective-agent-skills`) → enforce; many descriptions lack it.

---

## 4. Prioritized Improvement Roadmap

**P0 — Correctness (mostly done this pass)**
1. ✅ Fix broken `browser-harness/SKILL.md` (was dead).
2. ✅ Fix `read-all-adrs` (slur/placeholder).
3. ✅ Fix dangling cross-references.
4. ✅ Trim time-sensitive dates.
5. ⬜ Verify the reconstructed `browser-harness` Python API against the real tool.

**P1 — The strategic fork (needs your decision — see §8)**
6. ⬜ Decide: genericize to a portable toolkit **(A)** vs keep gems + build a Mundial layer **(B)**.
7. ⬜ Retire/replace the personal-only skills for this owner: `vps-server-management`, `pi-custom-model`, `pi-web-search`, `markdown-rendering`, and re-target `copywriting`.

**P2 — Coherence & DRY**
8. ⬜ Reconcile the canonical-skill-folder story and the `source ~/.zshrc` conflict.
9. ⬜ Extract shared conventions (status-line, Claude-prefill, key-lookup) into `skills/_shared/`.
10. ⬜ Split `cmux`; delete `markdown-rendering`.
11. ⬜ Add differentiator lines to every description that lacks one.

**P3 — Coverage (the actual payoff)**
12. ⬜ Build the Mundial Partners skill layer (biz-dev, content, finance, client, personal) — wrapping the Apollo/Gmail/Drive MCP tools you already have.

**P4 — Standards**
13. ⬜ Adopt the four recurring patterns (state-check, verify-loop, failure-table, differentiator) as a skill template.

---

## 5. Recommended Rewrites / Patches

Applied this pass: `browser-harness/SKILL.md` (full rewrite), `read-all-adrs/SKILL.md` (full rewrite), `interview-style-doc-building` (3 edits), `folder-specific-claude-and-agents-md` (1 edit), `anti-sleep` + `deep-research` (date trims). See git diff on branch `claude/skills-audit-redesign-0o3u6x`.

Proposed next (pending §8 decision), as a shared conventions file to end the DRY violations:

```
skills/_shared/agent-status-and-keys.md
---
# Shared conventions (referenced by orchestration + research skills)

## Status line
After each check on another agent, send the user ONE concise line:
what the agent is doing + whether it's on track. Nothing more.

## Claude prefill note
Claude Code may prefill a predicted next user message after finishing.
That draft is Claude, not the user speaking. Do not treat it as an instruction.

## Reading an API key from the shell rc without breaking it
Never `source` the rc (can exit non-zero and abort the run). Read the one line:
  KEY=${MY_KEY:-$(rg -o 'MY_KEY=\S+' ~/.zshrc | head -1 | cut -d= -f2)}
```

Each affected skill then replaces its inline copy with: *"Status-line, prefill, and key-read conventions: see `skills/_shared/agent-status-and-keys.md`."*

---

## 6. Testing Plan

**Per-skill:** the two–three test cases listed in §2 for each skill. Run each as a fresh prompt that *should* trigger the skill without naming it (routing test) and once with explicit invocation (execution test), per `effective-agent-skills` §9.

**Routing suite (system-level):** a table of ~30 prompts mapped to the expected skill, run against the weakest model you deploy on. Watch for:
- Prompts that should fire a skill but don't → description problem.
- Prompts that fire the *wrong* skill (esp. the interview trio, the web trio) → differentiator problem.

**Regression guards:**
- CI check: every `SKILL.md` has valid frontmatter with `name` == folder name, and `name`/`description` present. (`browser-harness` would have failed this.)
- Lint: no `TODO`/placeholder text, no profanity, no dangling `skills/…` or `library/…` references, no absolute `~/…` paths outside `references/`.
- Lint: every description contains a "Use when…" trigger clause.

**Adversarial pass:** for each retained skill, ask a second model "what edge case breaks this?" and patch (per the guide's step 8).

---

## 7. Final Readiness Assessment

| Dimension | Score | Note |
|---|---|---|
| Individual skill craft | 8/10 | Several are exemplary; the authoring guide is a 10 |
| Correctness (no broken/dead skills) | 8/10 | Was 5/10; fixed the dead + unprofessional ones this pass |
| Portability (runs without David's exact machine) | 4/10 | 21/27 hardcode "David"; heavy cmux/Pi/Hermes/DeepAPI coupling |
| Internal coherence (no conflicts/dupes) | 5/10 | Canonical-path + `source` conflicts; cmux/markdown dupe; DRY violations |
| Coverage of *your* real work | 2/10 | Near-zero biz-dev/content/finance/client/personal skills |
| **Overall, as a system for Mundial Partners** | **3/10** | Excellent toolkit, wrong operator + missing your domains |
| **Overall, as a portable general toolkit** | **6/10** | With P1–P2 done, an 8 is reachable |

**"Ready for your use" verdict:** Not yet. The gems (`effective-agent-skills`, `handoff`, `research-prompt`, `setup-help`, `teach`, `interview-style-doc-building`, `grill-me`, `youtube-transcript`) are ready today. The rest is either machine-specific to someone else or absent for your domains.

---

## 8. What You Should Do Next

The single decision that unblocks everything (posed as a question in chat):

- **Path A — Genericize into a portable toolkit.** Strip "David"/machine-specifics, extract shared conventions, keep the dev-and-research orientation. Result: a clean, reusable agent toolkit — but still *not* aimed at running Mundial Partners.
- **Path B — Keep the ~8 gems, build a Mundial layer.** Retire the personal-only skills, retarget `copywriting` to your voice, and add the business skills (biz-dev, content, finance, client, personal) that wrap the Apollo/Gmail/Drive tools you already have. Result: a system that actually maps to how you operate.
- **Path C — Both, sequenced.** Do A's cleanup first (low risk, done mostly), then B's coverage build.

My recommendation: **Path C.** The P0 cleanup is already mostly applied; the real payoff is the Mundial layer in P3. Tell me which and I'll continue the improvement loop in that direction.
