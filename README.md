# jc8108.github.io

Personal site built with [Hugo](https://gohugo.io) and a small custom theme (no third-party theme, no JavaScript, no external fonts).

## Publish it

1. Create a new public repo on GitHub named `jc8108.github.io`.
2. Push this folder to it:
   ```bash
   git init -b main
   git add .
   git commit -m "Initial site"
   git remote add origin https://github.com/jc8108/jc8108.github.io.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages** and set **Source** to **GitHub Actions**.
4. The **Actions** tab shows the deploy; in about a minute the site is live at https://jc8108.github.io

## Edit it

- **Resume content:** `data/resume.yaml` (fill in the `TODO` lines first).
- **Longer About text:** `content/_index.md` (Markdown).
- **Colors / fonts:** the variables at the top of `assets/css/main.css`.
- **Preview locally (optional):** install Hugo, run `hugo server`, open http://localhost:1313

## Custom domain (later)

1. **Settings → Pages → Custom domain**, enter the domain, add the DNS records GitHub shows.
2. Change `baseURL` in `hugo.toml` to the new domain.
3. Verify the domain in your **account** settings (**Settings → Pages → Verified domains**) to prevent takeover.

## Upkeep

- Dependabot opens a PR monthly if a GitHub Action in the workflow is outdated — merge it.
- To update Hugo, change `HUGO_VERSION` in `.github/workflows/hugo.yml`.
- Printing the homepage (Ctrl/Cmd+P) gives a clean black-on-white resume.
