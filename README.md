# Coolify Project Setup Guide

This is a static GitHub Pages-ready guide for setting up new Coolify projects.

## Deploy To GitHub Pages

1. Create a GitHub repository.
2. Push this folder to the repository.
3. In GitHub, open `Settings`, `Pages`.
4. Set the source to `GitHub Actions`.
5. Push to `main`.

The included `.github/workflows/pages.yml` workflow publishes `index.html`.

## Included

- `index.html`: the guide site.
- `examples/coolify-deploy.yml`: a copy-ready workflow for app repos that deploy through Coolify.
- `.github/workflows/pages.yml`: a workflow for publishing this guide to GitHub Pages.
