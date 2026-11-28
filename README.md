# kinzhal.space — one website for every Kinzhal game (Netlify)

Each game gets `/slug/`, `/slug/privacy/`, `/slug/terms/`, `/slug/support/` (English + Arabic).
The root serves the studio home page and the one shared `app-ads.txt` that AdMob reads for all games.

- `games.json` — the list of games and apps (add one here; edit it right on GitHub). Apps have `"kind": "app"` and show under “Learning apps”.
- `apps/<slug>/{privacy,terms,support}.html` — optional own legal text for one app or game (page body only, English + Arabic cards). Used instead of the shared game text. Hanzi Path and Cipher Path use this.
- `icons/<slug>.png` — optional real icon.
- `site.json` — company, contact email and the **app-ads.txt lines**.
- `assets.mjs` — logo, icons and share image (built into the site; an optional `static/` folder can override them).
- `build.mjs` — builds `public/` (not stored on GitHub). Netlify runs it on every push (`netlify.toml`).
- `check.mjs` — `node check.mjs` checks every URL on the live domain.
- `GAME_PROMPTS.md` — one prompt per game project to switch its links to kinzhal.space.
- `public/urls.txt` — every game's four URLs for App Store Connect.

## Publish on Netlify
1. Put this folder in a GitHub repository (e.g. `KinzhalLTD/kinzhal-site`).
2. Netlify → Add new site → Import an existing project → GitHub → pick the repo. Build settings come from `netlify.toml`.
3. Domain management → Add a domain → `kinzhal.space` (Netlify adds `www` too).
4. DNS at your registrar: `@` → ALIAS/ANAME `apex-loadbalancer.netlify.com` (or A `75.2.60.5`), and `www` → CNAME `<your-site>.netlify.app`. Or switch the domain's nameservers to Netlify DNS.
5. HTTPS is issued automatically once DNS resolves.
