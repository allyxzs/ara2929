# Contributing to ARA 2929 · Home Guardian · Lighting

Thank you for helping improve this local-first, trilingual (EN/PT/ES) home agent. Code, translations, documentation and safety-minded lighting ideas are welcome.

## Principles

- **Local-first:** features must work offline in the browser, with no account and no required network calls. Safety notes reveal how a home works, so they stay on the device unless the user explicitly exports them.
- **Trilingual parity:** every user-facing string exists in English, Português (pt-BR) and Español. Add or change all three languages in the same change; never leave one behind.
- **Small and readable:** a single-page agent (`index.html`) plus docs and tests. Prefer clear, dependency-free code over frameworks.
- **Safety first:** never suggest improvised wiring, unattended candles, or defeating protective devices. Wiring work belongs to qualified electricians; say so plainly.

## Running the tests

```sh
node tests/run.mjs
```

The script checks page structure, the three language blocks and required files. It must pass before a pull request; CI runs the same command on every push and pull request.

## Making a change

1. Fork and branch from `main`.
2. One focused change per commit, with a clear message such as `Add storm-season guardian check`.
3. Verify EN/PT/ES parity; update `README.md`, `README.pt-BR.md` and `README.es.md` together when described there.
4. Run `node tests/run.mjs` and open `index.html` locally in all three languages.
5. Open a pull request describing what changed, why, and how you tested it.

## Documentation

Guidance lives in `docs/guide.md` (trilingual) and examples in `examples/scenarios.md`. New scenarios include English plus Portuguese and Spanish summaries, specific to the Home Guardian role and the Lighting theme.

## Reporting problems

Open an issue with browser, language and steps to reproduce. Do not include details of your home's security arrangements — this agent is designed so they never have to leave your home.
