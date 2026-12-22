![Portfolio banner](assets/BANNER.png)

# xdfkenny.github.io — Soft Cryo portfolio

Personal portfolio for **xdfkenny** — shipped as a zero-build static site for GitHub Pages
(`index.html` + `styles.css` + `script.js` + `assets/`, no bundler, no dependencies).

## What's on the page

| Section | What it shows |
|---|---|
| **Hero** | Intro, social links, Chongyun illustration with snow/aurora/popsicle easter eggs |
| **Stats** | Public repos, total stars, followers, following — from the bundled snapshot, refreshed live |
| **Live Sites** | Sora Modules, CICMUN Delegate Portal, Astra kiosk, EchooShop preview cards |
| **Selected Work** | 9 curated GitHub projects (featured order + most-starred / freshest), each with language, category tag, star count when > 0, source link and live-site button; status line reports whether data is the bundled snapshot or live from GitHub |
| **Cryo Archive** | Chongyun fan-corner gallery (official art, stickers, fanart) |
| **About** | Bio, orgs (`@MixGeekers`, `@AdAstraORG`), toolbox, `profile.txt` card |
| **Contact** | Email + GitHub links |

Other details: click-to-play background music (never autoplays), back-to-top chibi,
mobile navigation, scroll reveals, card spotlight hover, reduced-motion support.

## Project data: instant snapshot, then live refresh

- [`assets/projects-data.js`](assets/projects-data.js) is a snapshot of the public
  GitHub data (`PORTFOLIO_DATA`), captured **2026-12-23** — repo list, user stats,
  featured order and per-project tags.
- On load, `script.js` renders the curated grid and stats from the snapshot
  immediately, so the section works offline, from `file://`, and when the
  unauthenticated GitHub API is rate-limited (60 req/h per IP).
- It then asks `api.github.com` for fresh data (6 s timeout). If that succeeds,
  the grid/stats update and the status line switches to `Live from GitHub`.
  If it fails, the snapshot stays and the status line says why.

To refresh the snapshot later, re-capture the repo list and replace
`assets/projects-data.js` (fields: `name`, `html_url`, `description`, `language`,
`homepage`, `stargazers_count`, `forks_count`, `updated_at`, `pushed_at`, `fork`,
`archived`; plus `featured`, `tags`, `user`, `fetchedAt`).

## Assets & fonts

- **Self-hosted fonts**: Inter Variable and JetBrains Mono (`assets/fonts/`) —
  no Google Fonts request, so nothing render-blocking on slow/blocked networks.
- Icons are inline SVG; images live under `assets/` (exact case matters on Pages).

## Preview locally

```bash
python3 -m http.server 8000     # then open http://localhost:8000/
```

No build step, lint or test runner is included in the repo. Changes to the root
HTML/CSS/JS are the deployed deliverable.

## Contact

- GitHub: [@xdfkenny](https://github.com/xdfkenny)
- Email: [xdfkenny@gmail.com](mailto:xdfkenny@gmail.com)
- Orgs: [MixGeekers](https://github.com/MixGeekers) · [AdAstraORG](https://github.com/AdAstraORG)
