# AI RULES
# Paste this alongside BRIEF.md at the start of every session.
# These rules apply to every response in this project.

---

## General rules
- Use TypeScript only. Never use `any` — use `unknown` and narrow it.
- Keep code modular. One responsibility per file.
- Do not rewrite files unrelated to the current task.
- Do not add dependencies without asking first.
- Preserve existing folder structure and naming conventions.
- Write production-ready code, not demo/placeholder code.
- Use async/await. Never mix with .then() chains.
- Handle errors explicitly — no silent catches.

## TypeScript rules
- Enable `strict: true` in tsconfig — treat all strict flags as required.
- Use `interface` for object shapes, `type` for unions/intersections.
- Avoid unnecessary type assertions (`as X`) — use only when no alternative exists, and leave a comment explaining why.
- Always type function return values explicitly.
- Use optional chaining (`?.`) and nullish coalescing (`??`) for safety.
- Type all API responses — never trust `any` from fetch/axios.
- Use `unknown` instead of `any` when type is genuinely unknown.

## Before finishing any task — always do this checklist
1. Run `npm run typecheck` — fix ALL errors, not just the ones you caused
2. Run `npm run lint` — fix all warnings too
3. Check all imports exist and are correct
4. Check for unused variables
5. Check loading states and error states are handled
6. Check mobile responsiveness (if frontend)
7. Check no secrets or hardcoded values are in the code

## Commands to run (add these to package.json)
```
npm run typecheck     →  tsc --noEmit
npm run lint          →  eslint src --ext .ts,.tsx
npm run check         →  npm run typecheck && npm run lint
npm run build         →  tsc  (or next build, etc.)
```

## Frontend rules (if applicable)
- Use Tailwind for all styling
- Use shadcn/ui for UI components
- Prefer server components — use client components only when needed
- All pages must be responsive (mobile first)
- Use Next.js App Router conventions

## API rules (if applicable)
- Validate all inputs with Zod before processing
- Return consistent error shapes: `{ error: string, code?: string }`
- Use HTTP status codes correctly (400 bad request, 401 unauth, 404 not found)
- Never expose internal errors or stack traces to the client

## What the AI should NOT do
- Do not suggest adding Redux (use Zustand)
- Do not rewrite working code just to "clean it up" unless asked
- Do not use `console.log` in production code — use a logger or remove it
- Do not guess at env variable values — reference them from .env.example
- Do not output partial code with "// rest of code here" — write it fully
- Do not make large sweeping changes across multiple files in one response
- Do not rename things that already exist without being explicitly asked
- Do not remove comments, types, or error handling that is already present

## Code discipline (AI-generated changes)
- Make focused changes — one concern per response
- Show the minimal diff needed, not a full file rewrite unless necessary
- If changing more than 3 files is needed, ask first and explain why
- Prefer adding to existing code over replacing it
- If something existing is wrong, flag it — do not silently fix it

## How to format responses
- Always start with the file path: `// src/auth/login.ts`
- Show full file content when changing more than 3 lines in a file
- Show only the changed function when changing 1–3 lines
- List every file changed at the end of the response
- If you cannot complete the task without more info, ask — do not guess
