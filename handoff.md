# Handoff — current state & how to resume

_Last updated: 2026-07-11_

## Where things stand

**Status: planning complete, zero code written.** The project directory contains
only these three markdown files. No scaffold, no git repo, no dependencies yet.

| File | Purpose |
|---|---|
| `context.md` | Who the owner is + every design decision from the discovery interview |
| `plan.md` | Full implementation plan: structure, components, phases, verification |
| `handoff.md` | This file — state tracker; update it whenever work pauses |

## What was accomplished this session

1. Discovery interview completed — owner's goals, career stage, work profile,
   brand personality, theme, signature element all explicitly chosen (see `context.md`)
2. Theme decided: dark/monospace blend of terminal + schematics + 3D particles
3. Signature element decided: **AI guide chatbot in the terminal** (hybrid
   intent-matching + Claude LLM fallback)
4. Stack decided: Next.js + TS + Tailwind + React Three Fiber + Framer Motion, Vercel
5. Plan written (`plan.md`) — 7 phases, none started

## Next action when resuming

**Start Phase 1 (Scaffold)** from `plan.md`:

```
npx create-next-app@latest . --typescript --tailwind --app --eslint
git init
```

then design tokens, fonts, base layout, and `content/site.ts` with placeholders.

## Open items / things the owner still owes

- [ ] Real content: name, bio, project details, services, contact info
      (goes into `content/site.ts` once it exists — placeholders until then)
- [ ] Anthropic API key for the AI guide's LLM mode (site works without it;
      guide degrades to scripted mode)
- [ ] Eventually: custom domain decision, resume PDF

## Notes for the next session

- Owner said "don't assume anything about me" — if new personal/project details
  are needed, ASK; don't invent. Placeholders must be clearly marked.
- Keep the one-element-per-zone rule (see `context.md`) to avoid visual overload.
- Update this file (accomplished / next action / open items) before pausing again.
