# Coolify Setup Notes

Static GitHub Pages documentation for setting up Coolify projects.

## Publish To GitHub Pages

1. Create a GitHub repository.
2. Push this folder to the repository.
3. In GitHub, open `Settings`, `Pages`.
4. Set the source to `GitHub Actions`.
5. Push to `main`.

The included `.github/workflows/pages.yml` workflow publishes `index.html`.

## Included

- `index.html`: the documentation page.
- `examples/coolify-deploy.yml`: example workflow for app repos that deploy through Coolify.
- `.github/workflows/pages.yml`: workflow for publishing this documentation to GitHub Pages.
