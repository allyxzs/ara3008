# Contributing to ARA 3008 — Myth Chronicler · Dragons

Local-first, trilingual (EN/PT/ES) dreams-and-fantasy agent, dragon-themed. Welcome: era/genealogy motifs, chronicle index fields, translation fixes, accessibility.

## Ground rules
- **Local-first:** `index.html` stays one static file; no account, tracking, remote fonts or third-party scripts.
- **i18n parity:** prompts, era names and chronicle vocabulary must match in EN, PT (pt-BR) and ES.
- **Fiction stays fiction:** invented myth is never real history or sacred tradition; treat real mythologies with respect and credit.
- Invent examples; never commit personal data.

## Development
Open `index.html` in a browser (no build), change all three locales, then run from the root:

```sh
node tests/run.mjs
```

Tests check structure and EN/PT/ES parity; CI runs the same on push and pull request. Update `docs/guide.md` / `examples/scenarios.md` when behavior changes. Plain HTML/CSS/JS; check contrast, focus and screen-reader labels in all languages; imperative commit messages.

## Pull requests
Describe change, why and verification, including `node tests/run.mjs` output and explicit i18n parity confirmation.

## Português (resumo)
Local-first, paridade EN/PT/ES, ficção claramente ficção. Rode `node tests/run.mjs` antes do pull request.

## Español (resumen)
Local-first, paridad EN/PT/ES, ficción claramente como ficción. Ejecuta `node tests/run.mjs` antes del pull request.
