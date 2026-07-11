# Plan — "The Engineered Playground" portfolio

> Read `context.md` first (who/why/decisions), then `handoff.md` (current state).

## Site structure

```
/                 Home: 3D particle hero → intro → featured project cards → terminal hint
/projects         Index of case studies
/projects/[slug]  Case study as an annotated schematic (problem → architecture → impact)
/services         Freelance/clients page: offerings, process, engagement CTA
/about            Story, skills matrix, timeline
Terminal          Global overlay (floating button + backtick shortcut), not a route
```

## Key components

### 1. 3D particle hero — `components/three/ParticleHero.tsx`
- ~2–4k GPU points via React Three Fiber; particles morph between shapes:
  owner's name/initials → neural-network graph → scatter/bar chart forms
  (references their dashboards + AI work)
- Cursor repulsion interactivity; auto-cycles shapes on a timer
- Lazy-loaded (`next/dynamic`, `ssr: false`); static SVG fallback for
  no-WebGL / reduced-motion; capped DPR on mobile

### 2. Terminal — `components/terminal/`
- Overlay via floating button or backtick key; short boot sequence on first open
- Command registry pattern: `help`, `whoami`, `projects`, `open <slug>`,
  `skills`, `contact`, `hire`, `clear` + easter eggs (`sudo`, `coffee`, tiny game)
- Unknown input routes to the AI guide

### 3. AI guide (signature element)
- **Layer 1 — intent matcher** (client-side, free): keyword/intent matching over
  the content file for common questions (who are you, projects, how to hire)
- **Layer 2 — LLM fallback:** `app/api/guide/route.ts` → Claude API
  (`claude-haiku-4-5-20251001`), system prompt assembled from `content/site.ts`,
  streaming responses into the terminal
- Per-IP rate limiting + max-token cap (target: a few $/month)
- No `ANTHROPIC_API_KEY` → graceful scripted-only mode with a friendly notice
- Persona: precise, playful, speaks in first person about the owner

### 4. Schematic case studies — `components/schematic/`
- Projects rendered as technical drawings: SVG architecture diagrams with
  annotation lines, part labels, dimension ticks; scroll-triggered animation
- Reusable pieces: `SchematicFrame`, `AnnotationLabel`, `DataFlow` (animated dashed path)
- 3 placeholder case studies mirroring real work:
  **BI dashboard platform**, **chatbot + CRM product**, **automation workflows**

### 5. Content file — `content/site.ts`
- Single typed file with ALL copy: name, role, bio, projects, services, contact,
  terminal responses, AI-guide knowledge base
- Every placeholder marked `// TODO: replace` — the ONLY file the owner must edit

## Implementation phases

- [ ] **Phase 1 — Scaffold:** `create-next-app` (TS, Tailwind, App Router), `git init`,
      fonts (JetBrains Mono + Inter via `next/font`), design tokens, base layout
      + nav/footer, `content/site.ts` with placeholders
- [ ] **Phase 2 — Home + hero:** particle hero with morphing shapes + fallbacks;
      intro and featured-projects sections
- [ ] **Phase 3 — Terminal:** overlay, command registry, input history, easter eggs
- [ ] **Phase 4 — AI guide:** intent matcher, API route (rate limit + streaming),
      terminal integration, no-key degradation
- [ ] **Phase 5 — Projects:** schematic component kit + 3 placeholder case studies
- [ ] **Phase 6 — Services + About:** freelance page (offerings, process, CTA), about page
- [ ] **Phase 7 — Polish + ship:** Framer Motion transitions, SEO/OG metadata,
      Lighthouse pass, mobile QA, deploy to Vercel

## Verification

- `npm run dev` + browser: hero interactivity, every terminal command, AI guide
  (intent hits AND LLM fallback), all routes, 375px mobile viewport,
  reduced-motion emulation
- `npm run build` passes clean
- Lighthouse performance ≥ 90 on home (3D must stay lazy-loaded)
- Unset API key → guide still works in scripted mode
- Vercel preview deploy, click through externally

## Out of scope (deliberate)

- Real content (owner fills placeholders after build)
- Blog/CMS, analytics, custom domain — later follow-ups
