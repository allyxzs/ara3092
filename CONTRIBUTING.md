# Contributing to ARA 3092 — Imaginary Cartographer · Magic Mirrors

Thanks for helping chart worlds that exist only in reflection. This is a local-first, trilingual (EN/PT/ES), single-file agent: `index.html` holds the whole experience; everything else documents, tests or publishes it.

## Ground rules
- **Local-first, always.** No network calls, analytics, external fonts or CDNs. User text never leaves the device.
- **i18n parity.** Every user-visible string exists in English, Portuguese and Spanish with equal care. Change a fact, item, term or quiz question in one language and you change it in all three, same commit — and mirror meaningful changes in the three READMEs and `docs/guide.md`. Place names especially: a cape with three names is a feature, not an inconsistency, but each name must be deliberate.
- **One file, no build.** Keep `index.html` self-contained and openable from disk; plain HTML, CSS and JavaScript only.
- **Honest blanks.** Maps here mark the unknown instead of inventing filler; keep that ethic in content and docs.
- **Accessibility.** Keep viewport, labels, focus states and keyboard flow working; test at a narrow mobile width.

## Before you commit
Run the tests (Node 20, nothing to install):

```sh
node tests/run.mjs
```

They check the viewport, tool hook, localStorage, EN/PT/ES presence, absence of network APIs, required files, and embedded content shape (6 facts, 6 items, 4 terms, 3 quiz questions, all trilingual). CI runs the same command on push and pull request; GitHub Pages publishes `main` automatically.

## Making changes
1. Branch from `main` descriptively (`feat/…`, `fix/…`, `docs/…`, `i18n/…`).
2. One logical change per commit, imperative message ("Add Portuguese mirror coastlines").
3. Touching content data? Re-check counts and translations, then re-run `node tests/run.mjs`.
4. Note user-visible changes in `CHANGELOG.md` under Unreleased.
5. Open a pull request saying what changed, in which languages, and how you tested; EN/PT/ES screenshots welcome for UI changes.

## Style
Compact but readable, no frameworks. Cartography here is evocative and rule-bound: every map breaks exactly one law of geography and obeys the rest. Contributions are accepted under the repository LICENSE.
