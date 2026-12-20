# The Art of Cookery

A personal illustrated collection of recipes, culinary science and gastronomic observations.

## Deployment
In GitHub Settings → Pages, choose Deploy from a branch, main, /(root), then Save. Expected address: https://xeloraa.github.io/The-Art-of-Cookery/ (not verified live).

## Maintenance
Recipe entries are in `recipes/library.js`; artwork is in `illustrations/`. The initial HTML recipe is a fallback. Keep both in sync for the first recipe. Update the service worker cache version and core asset list when adding files. Personal notes are stored in browser local storage, not GitHub.

## Printing
See [PRINTING.md](PRINTING.md).

## Checkpoint C09
Static audit: 12 source files retrieved, no duplicate HTML IDs, no missing local HTML references or precache paths, manifest and recipe catalogue parsed successfully. Browser interaction, installation, visual rendering, print pagination and deployment remain unverified. External fonts require network access.
