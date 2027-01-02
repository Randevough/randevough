# Codebase map

- `README.md` is the GitHub profile page.
- `assets/hero*.svg` and `assets/footer*.svg` hold the light and dark cover and footer art.
- `assets/section-0*.svg` holds the five full-width section banners in light and dark variants.
- `assets/scribbles/` holds the light and dark Build, Design, and Lead icons.
- `assets/badges/` holds the Portfolio and CV badges reused in both contact rows.
- `assets/preview/` holds project screenshots as WebP files, up to 1200 px wide.
- `.github/workflows/generate-galaga.yml` generates the light and dark contribution graphs. It runs daily, on pushes to `main`, and on manual dispatch. The README loads both SVGs from the root of the `output` branch.

The profile has no local build step. When editing the README, check relative paths and both color schemes, and verify that the raw Galaga URLs serve SVGs.
