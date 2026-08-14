# My-SLOPkit v0.4.0

GitHub Pages-ready SLOPkit web UI.

## Structure

- `index.html` — SLOPkit interface
- `catalog/releases.json` — hosted release catalog
- `catalog/health.json` — simple health endpoint
- `assets/` — optional future static assets

## GitHub Pages

Enable GitHub Pages for the repository and publish from the branch/folder containing these files.

The UI uses the relative catalog endpoint:

`./catalog/releases.json`

so it works under a project Pages URL such as:

`https://YOUR-USER.github.io/SLOPkit/`

## Notes

The catalog shipped here is an empty schema placeholder. Populate it only with release metadata and files you are authorized to distribute.

The web UI remains validation/selection oriented and does not implement arbitrary payload execution.
