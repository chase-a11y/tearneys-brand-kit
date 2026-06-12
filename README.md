# Tearney's Martial Arts® — Brand Kit (static site)

A single-page brand guidelines site for Tearney's Martial Arts (est. 1969, Camillus NY),
ready to deploy to GitHub Pages. Built as plain static HTML/CSS — no build step, no dependencies.

## Contents

```
index.html        — the brand kit page (deploy as-is)
brand-kit-v2.css  — all styles; design tokens are CSS custom properties on :root
assets/logo.png   — the Tearney's seal (only image asset)
```

Fonts (Cormorant Garamond, IBM Plex Sans, IBM Plex Mono) load from Google Fonts via
`<link>` tags in index.html — no font files needed in the repo.

## Deploy to GitHub Pages (instructions for Claude Code)

1. Create a new repo (e.g. `tearneys-brand-kit`) and copy these files to its root.
2. Commit and push to `main`.
3. Enable Pages: `gh api repos/{owner}/{repo}/pages -X POST -f "source[branch]=main" -f "source[path]=/"`
   (or via Settings → Pages → Deploy from branch → main / root).
4. The kit will be live at `https://<owner>.github.io/<repo>/`.

No build step is required. Do NOT run it through a bundler or framework — it's intentionally
plain HTML so the school can host or move it anywhere.

## Notes

- The page supports three visual treatments via `<body data-treatment="classic|bold|paper">`
  (default: classic). Alternate accent palettes (Indigo Dojo, Hinomaru) are documented in the
  Color section; tokens live in `:root` in brand-kit-v2.css if you want to wire a switcher.
- An interactive treatment/palette switcher existed in the design tool but was removed for
  this static export. If desired, re-implement as a small vanilla JS toggle that sets
  `data-treatment` on `<body>` and the `--accent / --accent-deep / --stamp` custom properties.
- Keep the ® usage as written (cover, nav, footer + Trademark section rules).
