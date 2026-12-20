# Contributing to ARA 2700 — Tracker · Birds

Thank you for helping this local-first, trilingual bird tracker keep identifications accurate and logs comparable across seasons.

## Ways to contribute
- **Correct a fact:** cite a reliable field guide or peer-reviewed source and name the tracking-relevant trait that changes (arrival/departure timing, flight style, call, habitat, count behaviour).
- **Add a fact, species or question:** prefer traits observable at a distance without playback, nest approaches or chasing birds. Explain the tracking scenario it improves — a transect, a colony count, a first-of-season record.
- **Improve wording:** clearer identification language, better local bird names, or a correction in EN, PT or ES.
- **Report a bug:** browser, language, search term or quiz step, expected versus actual. Never include precise nest or roost locations.

## Run it locally
Open `index.html` in a modern browser. No build step, dependencies or server.

## Run the tests
```bash
node tests/run.mjs
```
Use Node 20, as CI does. Tests must pass before and after your change; when adding facts, species or questions, update test expectations in the same pull request so counts and language parity remain verified.

## i18n rules: EN/PT/ES parity
- Every user-visible string, field fact and quiz question exists in English, Portuguese and Spanish; no language falls back to another.
- Change all three versions in the same commit, keeping measurements, dates and species meaning identical while adapting local names naturally.
- Update `README.md`, `README.pt-BR.md` and `README.es.md` together when behaviour changes, and mirror `docs/guide.md` across its EN/PT/ES sections.
- Verify search finds each fact from vocabulary in every language.

## Local-first principles
- No accounts, tracking, analytics, network calls or external runtime assets.
- Preferences live only in `localStorage` under the `ara2700:` namespace; never store sensitive wildlife locations.
- The page must work offline from a single `index.html` and degrade gracefully without storage.
- Honesty over completeness: uncertain identifications stay labelled uncertain, in the tool and in example logs.

## Pull requests
One topic per pull request. Describe the tracking scenario improved, state your testing (`node tests/run.mjs` plus manual EN/PT/ES checks), and cite sources for bird facts. Contributions are licensed under the repository's MIT license.
