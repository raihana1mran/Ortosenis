# ORTOSENIS — Smart Orthodontics

Single-page orthodontics website. Plain HTML, CSS and JavaScript with GSAP + ScrollTrigger (loaded from cdnjs). No build step.

## Files
- `index.html` — the whole site (images are embedded)
- `.nojekyll` — tells GitHub Pages to serve files as-is
- `.github/workflows/pages.yml` — deploys to GitHub Pages on every push to `main`

## Deploy
1. Create a new GitHub repository and push these files to the `main` branch.
2. In the repository go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Push to `main`. The site goes live at `https://<username>.github.io/<repository>/`.

Alternative without Actions: Settings → Pages → Deploy from a branch → `main` / root.

## Local preview
Open `index.html` in a browser, or run `python3 -m http.server` in this folder.
