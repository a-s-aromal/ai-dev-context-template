# PROJECT BRIEF
# Paste this at the START of every new AI chat session.
# Keep this under 300 lines. Move old details to HANDOFF.md.
# If anything conflicts between files: RULES.md wins, then STATE.md, then older HANDOFF notes.

---

## Project
- Name:
- Type:              # web app / API / CLI / library / script
- Status:            # e.g. 40% done, building auth module
- Scale:             # small (<10 files) / medium (10–50) / large (50+)

## Stack
- Language:          # TypeScript / Python / etc.
- Framework:         # Next.js / Express / FastAPI / etc.
- Database:          # PostgreSQL / MongoDB / SQLite / none
- Auth:              # JWT / sessions / OAuth / none
- Styling:           # Tailwind / CSS Modules / none
- State:             # Zustand / Redux / React Query / none
- Hosting:           # Vercel / VPS / Railway / local only
- Package manager:   # npm / yarn / pip

## File structure
```
# Paste output of this command (run from project root):
# find . -not -path '*/node_modules/*' -not -path '*/.git/*' -not -path '*/dist/*' -not -path '*/.next/*' | sort | head -60
```

## Hard constraints
# Things the AI must NEVER do or suggest — no exceptions
- No Redux                    # use Zustand
- No Prisma                   # remove if you use Prisma
- No class components         # remove if not React
- No client-side secrets      # all sensitive values server-side only
- Must support mobile         # remove if desktop-only
# Add your own:
-

## Sensitive / dangerous areas
# AI must ask before touching these — changes here break things silently
- Auth middleware              # security-critical
- Payment flow                # if applicable
- Database migrations         # data-loss risk
- Docker / deployment config  # infrastructure
# Add your own:
-

## Ignore these paths
# AI should never read, suggest changes to, or reference these
- node_modules/
- dist/ , .next/ , build/
- coverage/ , .nyc_output/
- *.log , logs/
- .env , .env.local

## Key decisions already made
-   # e.g. JWT tokens not sessions — mobile clients need stateless auth
-   # e.g. Zod for all input validation, not manual checks
-   # e.g. No ORM — raw SQL with pg driver for performance

## Authentication flow
# Describe briefly or leave blank if no auth

## API structure
# List main routes or leave blank
# e.g.
# POST /auth/login
# GET  /users/:id
# POST /posts

## Database tables
# List main tables + key columns, or leave blank
# e.g.
# users: id, email, password_hash, created_at
# posts: id, title, body, user_id, created_at

## Environment variables needed
# List names only — never paste actual values here (this file is in git)
# DATABASE_URL
# JWT_SECRET
# NEXT_PUBLIC_API_URL

## What we are working on RIGHT NOW
# One paragraph. Be specific. The AI reads this first.

## Where the last session ended
# Describe exactly. "I was getting a type error on line 42 of src/auth/login.ts"
# is better than "I was working on login"
