# brandon cui — personal website

Minimal static personal site inspired by [laurachen.me](https://www.laurachen.me/).
No build step. Single `index.html` using Tailwind via CDN, Inter + JetBrains Mono via Google Fonts.

## run locally

Just open `index.html` in a browser, or:

```bash
python3 -m http.server 5173
```

Then visit http://localhost:5173

## edit content

Open `index.html` and replace the placeholder text/links in these sections:

- header (name + tagline)
- `#about` (short intro paragraph)
- `#experience` (list of roles)
- `#projects` (list of projects)
- `links` (email, github, linkedin, etc.)

Drop your resume PDF at `./resume.pdf` so the resume link works.

## deploy

Works on any static host (Netlify, Vercel, GitHub Pages, Cloudflare Pages). Just upload the folder.
