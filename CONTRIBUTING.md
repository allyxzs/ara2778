# Contributing to ARA 2778 — Fauna Guide · Dogs

Thanks for helping this local-first, trilingual (EN/PT/ES) wildlife agent about dogs, from a Fauna Guide's point of view.

## Ground rules
- **Local-first, always.** No accounts, analytics, trackers, CDNs or network calls. Single self-contained `index.html`; data only in `localStorage` under `ara2778:` keys.
- **i18n parity.** Every string in EN, PT-BR and ES with identical keys, same change; keep the three READMEs in sync.
- **Safe guiding.** Content must teach distance, consent (ask owners), reading stress signals and leaving when a dog needs space. Never encourage surrounding, feeding without permission, or handling unknown dogs.
- **Accessibility.** Semantic HTML, focus, contrast, keyboard use in all languages.

## Development
1. Open `index.html` directly — no build or installs.
2. Align EN/PT/ES dictionaries key-for-key.
3. Run tests:

   ```bash
   node tests/run.mjs
   ```

   CI runs the same command (`.github/workflows/ci.yml`).
4. Verify: switch languages, favorite briefing facts, plan a route, reload and confirm persistence.

## Docs, PRs, issues
Update `docs/guide.md` (3 languages) and `examples/scenarios.md` (PT/ES summaries) together; note changes in `CHANGELOG.md`. One focused PR with test output. Issues: language, browser, steps — never private route or location data.
