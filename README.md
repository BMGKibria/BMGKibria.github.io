# B. M. Golam Kibria — Academic Portfolio

A responsive, static portfolio for research, selected papers, books, and academic projects. The site is served from this repository with GitHub Pages.

## Local preview

Open `index.html` in a browser, or start a local server from the repository root:

```powershell
py -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publishing

The GitHub Actions workflow in `.github/workflows/pages.yml` deploys the repository root to GitHub Pages whenever changes are pushed to `main`, or when the workflow is run manually. The repository’s Pages source must be set to **GitHub Actions** in **Settings → Pages**.

## Updating content

- Edit the biography, projects, publications, and books in `index.html`.
- Adjust layout, colors, and responsive styles in `styles.css`.
- Replace `assets/golam-kibria.png` only with an authorized profile image.
- Keep personal mailing addresses and phone/fax numbers out of this public site.
