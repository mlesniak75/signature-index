# Signature Index landing page

Static GitHub Pages landing page for Signature Index.

This version adds links to the public v1.0 technical report and reference artifact, plus a HEP-style validation section summarizing the repeated selection/query results from the published report.

## Public links

- Landing page: `https://mlesniak75.github.io/signature-index/`
- Zenodo report / DOI: `https://zenodo.org/records/20584373`
- DOI: `10.5281/zenodo.20584373`
- GitHub reference artifact: `https://github.com/mlesniak75/signature-index-artifact`

## Files

- `index.html` — landing page content
- `style.css` — styling
- `assets/` — public PDF materials
- `.nojekyll` — prevents GitHub Pages from running Jekyll processing

## Deploy on GitHub Pages

1. Open the `signature-index` repository.
2. Upload/replace the files in the repository root:
   - `index.html`
   - `style.css`
   - `assets/`
   - `.nojekyll` if visible
3. Go to `Settings → Pages` if GitHub Pages is not already enabled.
4. Set source to `Deploy from a branch`, branch `main`, folder `/root`.
5. Save and wait for GitHub Pages to publish.

The public page is available at:

`https://mlesniak75.github.io/signature-index/`


## Analytics

This version includes Google Analytics 4 tracking via Google tag (`G-50BJHKE7DF`) in `index.html`. It also sends a lightweight `si_link_click` event for key links such as Zenodo, the GitHub artifact, internal section anchors, and PDF material downloads.
