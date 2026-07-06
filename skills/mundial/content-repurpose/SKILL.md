---
name: content-repurpose
description: Turn one long Mundial Partners asset (a talk, blog post, call recording, memo, or transcript) into a multi-platform content set written in Mundial's voice, plus a calendar entry. Use for "repurpose this", "turn this into posts", "make content from this", "cut this into a thread / LinkedIn post / newsletter", "content calendar", or any content-production task. Reads mundial-context.md for voice; pairs with youtube-transcript for video sources.
---

# content-repurpose

One good asset should become a week of content. This skill takes a single source and produces a coherent, on-voice content set — not generic AI filler.

## Before anything: load voice + know the source

1. **Read `mundial-context.md`** → the **Voice** section is mandatory (this is Mundial's voice, not a generic tone, and not David Ondrej's personal `copywriting` voice). If missing, invoke `mundial-context` to fill Voice first.
2. **Get the source text.** If it is a YouTube/video URL, use the `youtube-transcript` skill to pull the transcript first. If it's a Drive doc, read it (`read_file_content`). If it's pasted text, use that.
3. **Find the spine.** Read the source fully and extract the 3–6 genuinely non-obvious ideas worth publishing. Discard the rest. If nothing is non-obvious, say so — don't manufacture insight.

## Produce the set

Default set (adjust to the channels the user actually uses — ask if unclear):

- **1 anchor post** (LinkedIn or blog) — the strongest single idea, developed properly, in Mundial voice, with one concrete takeaway and a clear CTA.
- **2–3 short posts** — one idea each, standalone, each able to stand without the others.
- **1 thread / carousel outline** — the argument broken into ordered beats (hook → points → payoff).
- **1 newsletter blurb** — if a newsletter is in the stack.

Rules for every piece:
- **On-voice.** Apply the context Voice rules exactly (tone, do/don't words, formatting, casing).
- **One idea per piece.** No kitchen-sink posts.
- **Specific, not generic.** Keep the source's concrete examples and numbers; cut platitudes.
- **Real hooks.** The first line earns the second. No "In today's fast-paced world."
- **Attribute honestly.** Don't invent stats or quotes that weren't in the source.

## Calendar it

Append each piece to a `content/calendar.md` (or the Drive calendar if the stack lists one): date/slot, channel, title, status = `draft`, and the source it came from. This persistent artifact prevents re-repurposing the same source and shows what's queued.

## Output

- The full content set, each piece clearly labeled by channel and ready to paste.
- A one-line note of which source ideas you used and which you dropped (and why).
- The calendar entries added.

## Guardrails
- **Draft, not publish.** This skill produces drafts; it does not post to any platform unless the user explicitly wires that and approves.
- **Voice fidelity beats volume.** Better 3 on-voice pieces than 8 generic ones.

## Test cases
1. "Repurpose this blog post into LinkedIn content" → reads Voice, extracts the spine, produces anchor + shorts + thread outline on-voice, calendars them.
2. Source is a YouTube link → pulls transcript via `youtube-transcript` first.
3. Missing Voice section → invokes `mundial-context` before writing.
4. Source has no non-obvious ideas → says so instead of padding.
