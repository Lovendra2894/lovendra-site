# lovendra.dev

Personal site. Static HTML, no build step, no dependencies.

- `index.html` — the whole site (styles and scripts inline, fonts from Google Fonts)
- `angular-upgrades.html`, `payouts.html` — case studies, sharing `case.css`
- `coin/` — frames of the coin drop on the payouts tile
- `vercel.json` — serves pages without `.html`
- `portrait.webp` — portrait photo
- `pear.webp`, `oranges.webp`, `plums.webp`, `coins.webp` — 3D renders made for this site
- `og.jpg` — link preview image
- `Lovendra_Gupta_Resume.pdf` — linked from the footer

## Deploy

Hosted on Vercel. Every push to `main` deploys automatically.

## Local preview

    python3 -m http.server 8000

Then open http://localhost:8000
