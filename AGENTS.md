# AGENTS.md — orientation for agents working in this repo

LofiCode Hugo Theme: a cozy lo-fi blog theme with ambient sounds, live
search, dark/light mode, SPA-style navigation, and coffee-cup reading time.
Published theme — the README is the product page; the live demo is the
`exampleSite` build.

## Build / test / deploy

- Hugo Extended **0.163.0** (pinned in `.github/workflows/hugo.yml`).
- Local preview: `cd exampleSite && hugo server --themesDir ../..`
- Deploy: push to `main` → Actions builds `exampleSite/` with
  `--minify --cleanDestinationDir --printI18nWarnings --printPathWarnings
  --printUnusedTemplates --panicOnWarning` and deploys to GitHub Pages at
  `madebydia.com/loficode-hugo-theme/` (subpath of the user domain).
- `--panicOnWarning` means ANY Hugo warning fails the build; partials count
  as used only when reached from the base template.

## Directory map

- `layouts/` — theme templates: `baseof.html`, `single.html`, `list.html`,
  `partials/head.html`, `partials/demo-banner.html`, `static/`-mounted assets.
- `static/audio/` — ambient sound files (rain, fireplace, cafe).
- `static/css/` — theme CSS (do not replace with partial content — a past
  commit once wiped the stylesheet; re-read files before appending).
- `exampleSite/` — demo content + `exampleSite/hugo.toml` (demo config with
  `demoBanner = true` in its own `[params]` table).
- `hugo.toml` (root) — module/hugo version floor. `theme.toml` — gallery
  metadata. `memory-bank/`, `mock/` — development notes/mockups.

## Conventions and gotchas (these caused real bugs before — keep them)

- **Subpath safety**: the demo serves under `/loficode-hugo-theme/` and
  `relLangURL`/`relURL` do NOT prepend that subpath. `main.js` must get all
  paths from templates (data attributes / injected base URL) — hardcoded
  `/`-rooted fetch and audio paths once killed search, Load More, and all
  ambient sounds on the demo.
- **TOML tables**: demo-only params go in their own `[params]` table in
  `exampleSite/hugo.toml`; nested under `[pagination]` they silently no-op.
  Parse TOML after edits.
- `head.html` must keep og:image/twitter:image output (screenshot default) —
  the theme once declared `summary_large_image` without ever emitting an image.
- No placeholder social links in the exampleSite config (`twitter.com/example`
  shipped to the live demo once). No real personal handles either.
- SPA/search/sounds depend on the JSON + pages output formats configured in
  `exampleSite/hugo.toml` — don't remove `[outputs]` entries.
