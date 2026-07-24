# josh-camire-portfolio (GitHub Pages)

Static portfolio hosted on GitHub Pages. Migrated from Heroku 2026-07-24 to comply with the Salesforce Heroku Common Runtime deprecation.

## Deploy

GitHub Pages serves this repo automatically from the `main` branch, root directory. No build step. No server. To update the site, edit `index.html` and push to `main`.

## Structure

- `index.html` — the whole site (embedded CSS + JS, base64 favicon)
- `avatar.jpg` — headshot
- `docs/index.html` — linked from the "writing" section

## Local preview

```bash
python3 -m http.server 8080
# open http://localhost:8080
```
