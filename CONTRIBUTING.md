# Contributing to ARA 2671 — Meteorologist · Clouds

Thank you for improving this local-first, trilingual (EN/PT/ES) earth and climate agent for meteorologists classifying clouds.

## Principles
- **Local-first:** `index.html` must work offline with no account, server, tracking, or required network calls. Observations stay on the device.
- **i18n parity:** every user-facing string exists in English, Português (pt-BR), and Español with the same meaning and placeholders. Update `README.md`, `README.pt-BR.md`, and `README.es.md` together when behaviour changes.
- **Scientific care:** use standard cloud genera, species, and oktas; never present the page as an official observation or forecast.
- **No build step:** plain HTML/CSS/JS only; do not add dependencies or a bundler.

## Before you commit
1. Open `index.html` locally and switch through EN, PT, and ES, checking for untranslated or overflowing strings.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

   All checks must pass; add a check when you add a file, language string, or workflow.
3. Confirm `docs/banner.svg` still matches the ARA number, role, and Clouds theme.
4. Keep commits small and specific, with messages such as `Add detailed usage guide`.

## Content changes
- Guides live in `docs/guide.md`; worked examples live in `examples/scenarios.md` (three scenarios, EN in full with PT/ES summaries).
- Prefer specific cloud detail — frontal sequences, castellanus, stratocumulus decks, halos, virga — over generic weather advice.
- Record changes in `CHANGELOG.md`.

## Pull requests
Describe what changed, how you tested it (`node tests/run.mjs` output), and any i18n strings added or altered. CI (`.github/workflows/ci.yml`) runs the same command on push and pull request; GitHub Pages deploys from `main` via `.github/workflows/pages.yml`.
