# Rocket Effect Agency

Static site — no build step. Open `index.html` or serve the folder:

    python -m http.server 5190

- `assets/blobfont.js` — the bubbly "Rocket Effect" lettering, drawn as SVG dots.
- `assets/style.css` — layout, marquee, work grid.
- `content.json` — all site content: texts, links, hero words, folder tabs, project cards (position, image, detail text) and the about copy.
- `admin/` — admin panel (open `/admin/`). Edits content.json, uploads images to `assets/work/` and publishes them with one commit through the GitHub API. Signing in takes a password, checked by a Cloudflare Worker (`rocket-effect-admin`) that holds the GitHub token (fine-grained, Contents read/write on this repo) and the password as its secrets `GITHUB_TOKEN` and `ADMIN_PASSWORD`. A GitHub token typed instead of the password works too.

Hosted on GitHub Pages. The custom domain lives in `CNAME`.
