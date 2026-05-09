# .ai/ — AI context system

4 files. That's the whole system.

| File | When to paste it | Update frequency |
|---|---|---|
| `BRIEF.md` | Every session, first message | When stack/focus changes |
| `RULES.md` | Every session, with BRIEF | Rarely — only when conventions change |
| `STATE.md` | When AI needs project status | End of every session |
| `HANDOFF.md` | When switching AI models | End of every session |

## Session start (30 seconds)
1. Update `BRIEF.md` → "What we are working on RIGHT NOW" + "Where the last session ended"
2. Paste `BRIEF.md` + `RULES.md` as your first message
3. Ask your question

## Session end (ask the AI to do this for you)
> "Write a handoff summary for HANDOFF.md covering what we built,
>  decisions made, current problem, and next 3 steps. Max 40 lines."

Paste the output into `HANDOFF.md` and update `STATE.md`.

## Switching AI models
Paste: `BRIEF.md` + `RULES.md` + latest block from `HANDOFF.md`
Do NOT upload the zip. Paste the text. It's ~600 tokens vs ~20,000.
