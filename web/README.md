# DemandCast — demo site

A single, self-contained static page (`index.html`) for hosting a resume demo on
Vercel. No build step, no dependencies, no framework — just HTML/CSS/JS in one file.

## Deploy to Vercel

**Option A — dashboard (easiest):**
1. Push this repo to GitHub.
2. In Vercel → *Add New Project* → import the repo.
3. Set **Root Directory** to `web`.
4. **Framework Preset:** `Other`. Leave build/output commands empty.
5. Deploy. Vercel serves `index.html` directly.

**Option B — CLI:**
```bash
npm i -g vercel
cd web
vercel        # follow prompts; accept defaults
vercel --prod # promote to production
```

## Before you ship — edit these placeholders

Search `index.html` for and replace:
- `REPLACE_WITH_GITHUB_URL` — your repo link (appears in nav, hero, footer)
- `REPLACE_WITH_YOUR_URL` — your portfolio / LinkedIn

## Honesty note (so you can defend it in an interview)

- The chart uses **clearly-labeled illustrative sample data** — it demonstrates the
  interface, not model output. The caption says so on the page.
- Every metric slot (WMAPE / RMSE / coverage, and the model table) renders a `—`
  placeholder until a real backtest produces numbers. Nothing on the page is
  fabricated. Wire these to your real `backtest` results table once it exists.

## Light / dark

The page follows the visitor's OS theme (`prefers-color-scheme`). Both themes use a
CVD-validated color pair for the actual/forecast series; anomalies carry an icon +
label so identity never depends on color alone.
