# Editability Autopilot — Interactive Dashboard

Static site for exploring per-sample SVG structural metrics across models and
tiers (simple / medium / complex).

## Live site

Once this repo is pushed and GitHub Pages is enabled, the dashboard lives at
`https://<github-username>.github.io/<repo-name>/`.

## Viewing locally

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

## Asset hosting

The HTML in this repo links to ~80k image assets (~530 MB) hosted on Google
Cloud Storage at:

```
https://storage.googleapis.com/lica-ml/editability-dashboard/
```

Keeping the assets outside git makes this repo small (~92 MB, HTML only) and
clones fast. To rebuild or re-upload, sync `simple_assets/`, `medium_assets/`,
and `complex_assets/` from the source dashboard into the bucket, preserving
paths.

## Enabling GitHub Pages

1. Push this repo to GitHub.
2. Repo **Settings → Pages**.
3. **Source**: Deploy from a branch → `main` / root (`/`).
4. Save. First build takes ~1 minute.

The `.nojekyll` file disables Jekyll processing (needed so underscore-prefixed
paths are served verbatim).

## Structure

```
index.html                   # main dashboard
detail/<tier>/<model>/*.html # per-sample detail pages
```
