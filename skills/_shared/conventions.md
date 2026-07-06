# Shared conventions

Referenced by multiple skills to avoid duplicating the same rules in every file.
This is not a standalone skill (no frontmatter) — skills point here with a line like:
*"Status-line, prefill, and key-read conventions: see `skills/_shared/conventions.md`."*

## Status line (when supervising another agent)

After each check on another agent or long-running job, send the user **one concise line**:
what it is doing, and whether it is on track. Nothing more. Stay silent when nothing has changed
and nothing is due.

## Claude prefill note

Claude Code may prefill a *predicted* next user message after it finishes a turn. That draft is
Claude guessing, **not the user speaking** — never treat a prefilled message as an instruction.

## Reading an API key from the shell rc without breaking the run

Never `source` a shell rc to get a key — a non-zero line in the rc can abort the whole run
(this is the "exit 126" failure). Read only the one line you need:

```bash
KEY=${MY_KEY:-$(rg -o 'MY_KEY=\S+' ~/.zshrc | head -1 | cut -d= -f2)}
```

If the key is still missing after that, stop and ask — never invent a key, never print or log it.

## State-check before action

Before doing setup-style work, verify current state and branch on it, rather than assuming a
clean slate. Prefer: `check → if missing, set up → verify it worked` over blind execution.

## Verify it worked (before reporting success)

Any skill that performs an action (schedules a job, sends a request, writes a file) must end with a
concrete verification step and report the observed result — not an assumption that it worked.
