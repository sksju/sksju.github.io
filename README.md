# Academic homepage

This repository serves the personal website at <https://sksju.github.io/>.
It currently uses plain HTML and CSS so a professor homepage template can
replace it later without needing to remove a framework or build system.

## Local preview

Open `index.html` in a browser, or serve this directory with any static file
server.

## Update the site

Edit `index.html` and `styles.css` or replace them with files from the chosen
template. Keep the published site files in the repository root, or update the
`path` in `.github/workflows/pages.yml` if the template uses a different output
directory.

## Deployment

Every push to `main` deploys the repository root to GitHub Pages. The workflow
can also be run manually from the repository's Actions tab. The first deployment
may take a few minutes to appear at <https://sksju.github.io/>.
