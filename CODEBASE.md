# Codebase map

- `README.md` is the GitHub profile page.
- `assets/` holds the local header, section, and footer SVGs.
- `assets/preview/` holds project screenshots as WebP files, up to 1200 px wide.
- `.github/workflows/generate-galaga.yml` generates the light and dark contribution graphs. It runs daily, on pushes to `main`, and on manual dispatch. The README loads both SVGs from the root of the `output` branch.

The profile has no local build step. When editing the README, check relative paths and both color schemes, and verify that the raw Galaga URLs serve SVGs.
