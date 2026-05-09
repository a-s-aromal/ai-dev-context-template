# AI-Ready Project Template — Complete Guide

> **The system in one line:** Paste `BRIEF.md + RULES.md` at the start of every AI chat instead of uploading a zip. Update `STATE.md` and `HANDOFF.md` at the end. That's it.

---

## What's in the .ai/ folder

| File | What it is | When to paste it | Update when |
|---|---|---|---|
| `BRIEF.md` | Project identity — stack, structure, constraints | Every session, first message | Focus or stack changes |
| `RULES.md` | How the AI must behave — TS rules, code discipline | Every session, with BRIEF | You change frameworks |
| `STATE.md` | Current status — done, pending, bugs, blockers | When AI needs project status | End of every session |
| `HANDOFF.md` | Session log + prompt templates | When switching AI models | End of every session |

---

## One-time setup (new project)

### Step 1 — Drop the folder
Unzip the template and place the `.ai/` folder in your project root alongside `src/`, `package.json`, etc.

```
my-project/
├── .ai/
│   ├── BRIEF.md
│   ├── RULES.md
│   ├── STATE.md
│   └── HANDOFF.md
├── src/
└── package.json
```

### Step 2 — Fill BRIEF.md
Open `.ai/BRIEF.md` and fill the top sections. You don't need to fill everything on day one — start with Project, Stack, and Hard constraints.

Get your file tree with this command and paste it into the File structure section:
```bash
find . -not -path '*/node_modules/*' -not -path '*/.git/*' -not -path '*/dist/*' | sort | head -60
```

> ⚠️ Never put actual .env values in BRIEF.md. List variable names only (DATABASE_URL, JWT_SECRET). This file lives in git.

### Step 3 — Edit RULES.md for your project
Only two things to change:
- Remove the **Frontend rules** section if this is backend-only
- Remove the **API rules** section if this is frontend-only
- Everything else stays the same across all projects

### Step 4 — Commit it
```bash
git add .ai/
git commit -m "add AI context files"
```

The `.ai/` folder is intentionally **not** in `.gitignore`. It travels with the repo so anyone who clones it gets full context too.

---

## Starting a session

### Step 1 — Update two lines in BRIEF.md first
Before opening any AI chat, update these two fields:

```
## What we are working on RIGHT NOW
[one paragraph — be specific about the current task]

## Where the last session ended
[exact description — file name and line number if possible]
```

Example:
```
## What we are working on RIGHT NOW
Building the password reset flow. User enters email, gets a link,
clicks it, sets a new password. Currently stuck on JWT expiry logic.

## Where the last session ended
Email sending works with Resend API. The /auth/reset-confirm endpoint
throws a 500 when the token is expired — not fixed yet.
```

### Step 2 — Paste BRIEF.md + RULES.md as your first message
```
[paste full contents of BRIEF.md]

---

[paste full contents of RULES.md]

---

Task: [describe what you want to do]
```

> ✅ This costs ~600–800 tokens. A zip upload of the same project costs 15,000–50,000 tokens. Same result, 20–60× cheaper.

### Step 3 — Only add STATE.md when needed
Add STATE.md only if the AI's answer depends on knowing what's done vs pending — like planning a new feature or generating a report. For specific bugs or code tasks, skip it.

---

## Ending a session

### Step 1 — Ask the AI to write your handoff
Paste this at the end of every session:
```
Write a handoff summary for .ai/HANDOFF.md covering:
- What we built this session (bullet list, max 5 points)
- Any architecture decisions made and why
- The exact current problem or error (with file and line if known)
- Next 3 steps in order
- Which files were changed and what changed
Keep it under 40 lines total.
```

### Step 2 — Paste the output at the top of HANDOFF.md
Add a date header above it. Most recent session always goes at the top. Keep the last 3 sessions, delete older ones.

### Step 3 — Update STATE.md
- Move finished items from "in progress" to "completed"
- Add any new bugs that appeared
- Run `npm run typecheck` and note how many errors remain

### Step 4 — Commit everything
```bash
git add .
git commit -m "feat: [what you built this session]"
```

> 💡 Your git log becomes a free changelog. Run `git log --oneline -15` and paste it when generating reports.

---

## Switching AI models

### Step 1 — Do the session end ritual first
Ask the current AI to write a HANDOFF summary before you switch. Takes 30 seconds and saves re-explaining everything to the next model.

### Step 2 — Paste this to the new model
```
[paste BRIEF.md]

---

[paste RULES.md]

---

[paste the latest session block from HANDOFF.md — most recent one only]

---

Continue from where we left off. Current problem:
[2–3 sentences describing the exact issue]
```

### Step 3 — Which model to switch to

| Situation | Switch to |
|---|---|
| Claude quota ran out | Deepseek (heavy code) or Gemini Flash (large files) |
| ChatGPT quota ran out | Claude (reasoning) or Deepseek (more code) |
| Need to read the whole codebase | Gemini Flash — 1M token context, free |
| Generating lots of boilerplate | Deepseek — very generous free quota |
| Writing reports or docs | Claude — best prose quality |

---

## Fixing a bug

### Step 1 — Run typecheck before describing anything
```bash
npm run typecheck 2>&1 | head -40
```
This finds errors you didn't know existed and gives you exact file + line numbers.

### Step 2 — Paste errors, not the whole file
```
[paste BRIEF.md]
[paste RULES.md]

---

Bug: [describe it in one sentence]

Error from npm run typecheck:
[paste the full tsc output]

Runtime error (from logs):
[paste exact error message + stack trace excerpt]

Relevant code (just the function, not the whole file):
[paste only the 10–20 lines around the error]

What I already tried: [what you attempted]
```

> ✅ This uses ~400 tokens instead of ~4,000 from pasting the whole file. The AI gets everything it needs.

### Step 3 — Verify before closing
```bash
npm run typecheck   # must show 0 errors
npm run lint        # fix any new warnings too
```

> ⚠️ Always run typecheck after accepting AI-generated code. AI fixes often introduce new type errors elsewhere in the file.

---

## Generating a project report

### Step 1 — Gather your data (3 commands)
```bash
npm run typecheck 2>&1 | tail -5
git log --oneline --since="7 days ago"
find . -not -path '*/node_modules/*' -not -path '*/.git/*' -not -path '*/dist/*' | sort | head -60
```

### Step 2 — Use the report prompt from HANDOFF.md
The "Generate project report" template is already at the bottom of HANDOFF.md. Copy it, fill in the four pasted sections, send it.

Template:
```
[paste BRIEF.md]
[paste STATE.md]

---

File structure:
[paste output of the find command above]

TypeScript status:
[paste typecheck output — or write "No errors"]

Changes this week:
[paste git log output]

Write a project report with:
1. Executive summary (3 sentences)
2. Current status and % completion estimate
3. Tech stack overview
4. What was built this week
5. Known issues / TypeScript errors
6. Next milestone and blockers
Keep under 600 words.
```

### Step 3 — Split if quota is tight
Ask for sections 1–3 first, then continue with 4–6 in the same chat. Same total tokens, won't hit the limit mid-response.

> 💡 Use Claude for reports — it writes better prose. If Claude quota is out, Gemini Flash is the next best option.

---

## Quick reference — what to paste

| Situation | Paste this |
|---|---|
| Starting a new session | BRIEF + RULES |
| Switching models mid-task | BRIEF + RULES + latest HANDOFF block |
| Generating a report | BRIEF + STATE + git log + typecheck output |
| Fixing a specific bug | BRIEF + RULES + error output only |
| Planning next feature | BRIEF + RULES + STATE |
| Refactoring a file | BRIEF + RULES + that file's contents only |
| Uploading the whole zip | ❌ Never — paste text instead |

---

## npm scripts to add to every project

Add these to `package.json` once and never think about them again:

```json
"scripts": {
  "typecheck": "tsc --noEmit",
  "typecheck:watch": "tsc --noEmit --watch",
  "lint": "eslint src --ext .ts,.tsx",
  "lint:fix": "eslint src --ext .ts,.tsx --fix",
  "check": "npm run typecheck && npm run lint",
  "report:tree": "find . -not -path '*/node_modules/*' -not -path '*/.git/*' -not -path '*/dist/*' -not -path '*/.next/*' | sort | head -60",
  "report:errors": "tsc --noEmit 2>&1 | tail -10",
  "report:changes": "git log --oneline --since='7 days ago'"
}
```

Run `npm run check` before every AI session and before switching models.

---

## tsconfig.json — strict settings that matter

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "forceConsistentCasingInFileNames": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "**/*.test.ts"]
}
```

| Flag | What it catches |
|---|---|
| `strict: true` | Enables 8 checks at once — null safety, no implicit any, etc. |
| `noUncheckedIndexedAccess` | `array[0]` is `T \| undefined`, not `T` — forces handling missing items |
| `noImplicitReturns` | Every code path in a function must return a value |
| `sourceMap: true` | Stack traces point to `.ts` files, not compiled `.js` |

---

## Folder structure for any project

```
my-project/
├── .ai/                    ← AI context files
│   ├── BRIEF.md
│   ├── RULES.md
│   ├── STATE.md
│   └── HANDOFF.md
├── src/
│   ├── components/         ← UI components (frontend)
│   ├── lib/                ← shared utilities
│   ├── types/              ← TypeScript type definitions
│   ├── api/                ← API routes / handlers
│   └── index.ts
├── tests/
├── scripts/
├── .env.example            ← variable names, no values
├── .gitignore
├── tsconfig.json
├── package.json
└── README.md
```

---

## .gitignore for TypeScript / Node

```
# Build
dist/
build/
.next/
*.js.map

# Dependencies
node_modules/

# Environment — NEVER commit these
.env
.env.local
.env.production
*.key
*.pem

# Editor
.vscode/settings.json
.idea/
*.swp

# OS
.DS_Store
Thumbs.db

# Logs
*.log
npm-debug.log*
logs/

# Test output
coverage/
.nyc_output/

# .ai/ is intentionally NOT here — it travels with the repo
```

---

## The three rules that matter most

1. **Never upload a zip.** Paste BRIEF.md as text. It's 600 tokens vs 20,000+. Same outcome.

2. **Run `npm run typecheck` before and after every AI session.** Paste errors to the AI, not files.

3. **End every session with a HANDOFF summary.** Ask the AI to write it. It costs 5 tokens and saves 500 next time.