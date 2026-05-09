# HANDOFF
# Two purposes:
# 1. Session log — fill this at the END of each session
# 2. Prompt templates — copy-paste these to start common tasks
# Paste the latest session block when switching AI models mid-task.

---

## HOW TO USE
# End of session → ask the AI:
#   "Write a handoff summary for HANDOFF.md. Include what we built,
#    decisions made, current error/problem, and next 3 steps. Max 40 lines."
# Then paste the output here under a new session block.

---

## Session log
# Most recent at the TOP

### [Date] — [AI used: Claude / ChatGPT / Deepseek]
**Built this session:**
-

**Decisions made:**
-

**Current problem / where we stopped:**


**Next steps:**
1.
2.
3.

**Key code written (snippets only — not full files):**
```ts

```

---

## Prompt templates
# Copy these and fill in the blanks — saves tokens on common tasks

### Start a new session
```
[paste BRIEF.md]
[paste RULES.md]
---
Task: [describe what you want to do]
```

### Fix a bug
```
[paste BRIEF.md]
[paste RULES.md]
---
Bug: [describe it]
Error message: [paste exact error]
File: [filename and line number]
What I tried: [what you already attempted]
Fix this without changing unrelated code.
```

### TypeScript errors
```
[paste BRIEF.md]
[paste RULES.md]
---
TypeScript errors from npm run typecheck:
[paste the full tsc output]
Fix all these errors. Show each fix with the file path.
```

### Generate project report
```
[paste BRIEF.md]
[paste STATE.md]
---
File structure:
[paste: find . -not -path '*/node_modules/*' | sort | head -60]

TypeScript status:
[paste: npm run typecheck output or "No errors"]

Changes this week:
[paste: git log --oneline --since='7 days ago']

Write a project report with:
1. Executive summary (3 sentences)
2. Current status and % completion estimate
3. Tech stack overview
4. What was built this week
5. Known issues / errors
6. Next milestone and blockers
Keep under 600 words.
```

### Refactor a file
```
[paste BRIEF.md]
[paste RULES.md]
---
Refactor this file:
[paste file contents]

Goals: [e.g. extract validation logic, reduce duplication]
Do NOT change the public API or function signatures.
Run typecheck and lint mentally before finalising.
```

### Switch AI mid-session
```
[paste BRIEF.md]
[paste RULES.md]
[paste latest session block from HANDOFF.md]
---
Continue from where we left off. The current problem is:
[describe it]
```
