# Ebrahim Turner (@ebrahim) — Instagram Content X-Ray

A single-page, self-contained report breaking down **why @ebrahim's Instagram content works** — the comment-to-DM lead funnel, the engagement data that proves it, his six content formats, and a 7-step replication playbook.

Built by Solvetech Solutions. Static site — no build step, no dependencies (Chart.js loads from CDN).

## Preview locally

Just open the file:

```bash
open index.html      # macOS
# or
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Deploy

This repo works as-is on any static host. Pick one:

### GitHub Pages (zero config)
1. Push this repo to GitHub.
2. **Settings → Pages → Build and deployment → Source: GitHub Actions.**
3. The included workflow (`.github/workflows/deploy.yml`) publishes on every push to `main`.
   Your site goes live at `https://<username>.github.io/<repo>/`.

### Vercel
1. Import the repo at [vercel.com/new](https://vercel.com/new).
2. Framework preset: **Other**. Output dir: `.` (root). Deploy.
   `vercel.json` is already configured (clean URLs + security headers).

### Netlify
1. New site from Git → pick this repo.
2. Build command: *(leave blank)*. Publish directory: `.`
   `netlify.toml` handles the rest.

## Structure

```
.
├── index.html                  # the report (self-contained)
├── vercel.json                 # Vercel config
├── netlify.toml                # Netlify config
├── .github/workflows/deploy.yml# GitHub Pages auto-deploy
├── .gitignore
└── README.md
```

## Notes

- Engagement figures are public like/comment counts read live in June 2026 and may shift over time.
- Income / lifestyle claims referenced in the report are the creator's own unverified marketing and are flagged as such in the report.
- Content and analysis © Solvetech Solutions. Report styling is original.
