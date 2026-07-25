# AGENTS.md — lean-vibe-engineering website

## Project

Personal website for Alexandre Poitevin — **Lean Vibe Engineering**.
Domain: `lean-vibe-engineering.com` (Cloudflare, DNS managed there).

## Tech stack

- **Astro** static site generator
- **Vanilla CSS** with brand design tokens (no Tailwind)
- **Cloudflare Pages** — auto-deploy on push to `main`

## Brand

Source of truth: `@wareness/strategy/branding/palette.md`

Core palette:
- `--brand-bg-deep: #040e10` — page background
- `--brand-bg-dark: #0c2d32` — cards / panels
- `--brand-purple: #4f117f` — gradient accent
- `--brand-offwhite: #e8faf9` — body text
- `--brand-cyan: #25afd0` — primary highlights, links
- `--brand-red: #e2294d` — CTA, emphasis
- `--brand-amber: #fbb13d` — secondary accent
- `--brand-green: #8bd041` — tertiary accent
- `--brand-magenta: #d015ff` — italic emphasis

## Conventions

- Content lives in `src/content/` as Markdown
- One section = one collection (blog, tutorials, offers, etc.)
- No CMS — plain Markdown files edited by agents or humans
- English only (100% of published content)

## Workflow

```
edit content / components → git commit → git push origin main → Cloudflare builds → live
```
