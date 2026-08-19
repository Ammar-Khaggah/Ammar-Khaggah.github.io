# Portfolio Website — Amar Quddus

A single self-contained page. No build step, no dependencies, no framework, no CDN.

```
portfolio-website/
├── index.html            <- the whole site (378 KB). This is the only file you need to host.
├── assets/badges/        <- source Credly badge PNGs (already embedded in index.html)
└── README.md
```

## Hosting it

`index.html` is a complete HTML document — charset, viewport, favicon and Open Graph tags included.
Everything (CSS, JavaScript, WebGL, tech logos, certification badges) is inlined, so it works from
any static host or even straight off a USB stick.

**Netlify** — drag the `portfolio-website` folder onto https://app.netlify.com/drop

**Vercel** — `npx vercel deploy --prod` from inside this folder

**GitHub Pages** — push the folder to a repo, then Settings → Pages → deploy from branch (root)

**Custom domain** — point an A record or CNAME at whichever host above, then set the domain in
its dashboard. Nothing in the file hardcodes a URL, so it will work from any domain.

To preview locally before deploying:

```bash
python -m http.server 8000
```

Then open http://localhost:8000

## What's on the page

| Section | Contents |
|---|---|
| Hero | Interactive WebGL particle field — 14,000 points, cursor-reactive |
| Profile | 3+ years · 20+ production-grade projects · 12 credentials · 3.70/4.00 CGPA |
| Selected Work | 12 projects, aliased, each with stack logos |
| Experience | TMC (Jan 2024–present) · Enigmatix (Mar 2023–Jan 2024) · BSc |
| Toolkit | 28 technologies with brand logos |
| Credentials | 6 real Credly badges + verify links |
| Contact | Email, phone, LinkedIn, GitHub, Credly |

## Editing it

Everything lives in `index.html`. Open it in a text editor and search for these markers:

- **Projects** — the `const P=[...]` array near the bottom. Each entry is
  `{t: title, sub: subtitle, k: category tag, r: context line, d: description, f: [bullets], s: [tech keys], u: optional GitHub URL}`
- **Credentials** — the `const CERTS=[...]` array
- **Toolkit order** — the `const SK=[...]` array
- **Technology logos** — the `const L={}` block; each is an inline SVG
- **Colours** — the `:root{}` block at the very top (`--hot` is the orange, `--mint` the green)
- **Contact details** — search for `ammarkhaggah@gmail.com`

The tech keys in `s:[...]` must match keys defined in `L` (e.g. `python`, `fastapi`, `react`).

## Notes

- Project names are aliases. Client and employer products are not named directly.
- All text uses HTML entities instead of literal Unicode, so accented characters and dashes
  render correctly regardless of what encoding your host serves the file with.
- The badge PNGs in `assets/badges/` are already base64-embedded inside `index.html`.
  They are kept here only so you can swap or re-export them later.
- Badge art is sourced from https://www.credly.com/users/amar-quddus
