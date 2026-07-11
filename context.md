# Context — Who this portfolio is for and every decision made so far

> This file captures the discovery interview (2026-07-11). Nothing here was assumed —
> every decision below was explicitly chosen by the owner.

## The owner

- **Career stage:** Early-career professional pursuing AI and Data Science
- **Actual day-to-day work:**
  - Dashboards (data analysis / BI)
  - Data engineering
  - A **chatbot product with CRM** (in progress)
  - Automation workflows
- **Positioning insight:** not just a "model person" — builds end-to-end data *products*
- **Raw material available:** professional work only (no personal projects, competitions, or published writing yet)

## Portfolio goals (priority order)

1. **Personal brand / presence** — the core of the site, expressive
2. **Freelance / clients** — gets its own dedicated page, conversion-focused
3. **Landing a job** — supported by case studies and proof of skill

## Brand position

**Precise & engineered meets creative & playful** — "an engineered playground."
Serious craft you can touch and poke. Impression to leave: *this person builds
things that work, and makes tech fun.*

## Theme (owner chose a blend of all four)

1. **Dark + monospace base** — terminal-inspired visual foundation
2. **Typeable terminal** — real command line with easter eggs (global overlay)
3. **Annotated schematics** — projects as labeled, dimensioned engineering drawings (glowing blueprint-on-dark style)
4. **3D particles / graph** — reactive 3D particle hero

Rule to avoid overload: **each element owns one zone.** Particles = hero,
schematics = project pages, terminal = navigation + easter eggs.

## Signature element (the "one thing with my flavor")

**The AI guide** — a chatbot the owner built, living inside the site's terminal,
answering questions about the owner and their work. Chosen because the owner
builds chatbot products professionally → the portfolio becomes a live demo of
their actual skill.

- **Brain:** hybrid — **intent matching first** (client-side, free, instant),
  **real LLM fallback** (Claude API) for everything else
- Rate-limited, token-capped; degrades gracefully to scripted-only when no API key

## Other decisions

| Decision | Choice |
|---|---|
| Web experience | "Don't care, just build it" — stack chosen on merit |
| Stack | Next.js (App Router) + TypeScript + Tailwind + React Three Fiber + Framer Motion |
| Hosting | Vercel free tier; git repo from the start |
| Content | **Placeholders first** — all copy in one typed content file (`content/site.ts`), marked `// TODO: replace`; owner fills real details after the build |
| LLM model for guide | claude-haiku (cost-efficient) |

## Design system agreed

- Dark near-black blue-charcoal base (~`#0A0E12`), light text
- **JetBrains Mono** (headings/terminal/labels) + **Inter** (body)
- Accents: terminal green (`#5DCAA5` family), amber (`#FAC775`), blueprint cyan for schematic strokes
- Motifs: grid-paper lines, annotation callouts ("FIG 1.2 —"), measurement ticks, blinking cursor
- Accessibility: `prefers-reduced-motion` respected; static fallbacks when WebGL unavailable
