# Contributing to Zrzur

Thank you for helping. Keep each change small and focused, with the tests that show it works.

This is the guide for every Zrzur repository. A repository with its own `CONTRIBUTING.md` adds its own steps; follow that file there.

Zrzur is a volunteer project. It is built in free time, alongside work and school, so a review can take a while. Thank you for your patience.

## Where changes go

| Repository | What it is |
| --- | --- |
| [backend](https://github.com/zrzur/backend) | API, real-time events, files and media services (Rust) |
| [web](https://github.com/zrzur/web) | The web app (Solid.js) |
| [native](https://github.com/zrzur/native) | The desktop app and Zrzur Core (Rust, GPUI) |
| [desktop](https://github.com/zrzur/desktop) | The earlier desktop app, up to 26.5.0 (Tauri 2) |
| [mobile](https://github.com/zrzur/mobile) | The phone app (Expo, React Native) |
| [voice](https://github.com/zrzur/voice) | Zrzur Voice, the voice-only app (Rust, Slint) |
| [cafe](https://github.com/zrzur/cafe) | Zrzur Café, for a gaming café's own network (Rust, Slint) |
| [sdk-js](https://github.com/zrzur/sdk-js) | `@zrzur/sdk`, the library for bots and apps |
| [self-hosted](https://github.com/zrzur/self-hosted) | Run your own instance with Docker |
| [hooks](https://github.com/zrzur/hooks) | Zrzur Hooks, the webhook message designer |
| [quran-bot](https://github.com/zrzur/quran-bot) | The Quran bot (Node.js) |
| [website](https://github.com/zrzur/website) | The source of zrzur.com |

- `main` is the released version. `beta` is what comes next. (`voice` has only `main`.)
- Branch from `beta` and open your pull request into `beta`.
- One topic per pull request. Fill in the checklist in the pull request template.

## Before you open a pull request

- Run the build and the tests listed in the repository's README.
- New user-facing text comes in seven languages: English, Arabic (Modern Standard Arabic), German, French, Spanish, Russian and Simplified Chinese.
- Keep every licence file and copyright notice as it is. Code that came from Stoat (formerly Revolt) keeps its notices.
- Never commit passwords, keys, tokens, `.env` files, real configuration, logs, build output or user data.

## The publication guard

Every public Zrzur repository except `voice` checks its files against `PUBLIC_SOURCE_MANIFEST.json`, so nothing private is published by mistake. If CI stops with `source differs from reviewed manifest`:

```bash
python3 scripts/publication_guard.py --write   # writes a candidate manifest
git diff PUBLIC_SOURCE_MANIFEST.json            # check that only your files changed
python3 scripts/publication_guard.py            # must print PASS
```

Commit the manifest with your change. The maintainer reviews it before merging.

## Developer Certificate of Origin

Every commit must be signed off. By signing off you confirm the
[Developer Certificate of Origin 1.1](https://developercertificate.org/): that you wrote the
change, or have the right to submit it under this repository's licence.

```bash
git commit -s -m "Short description of the change"
```

Your contribution is published under the licence in the repository's `LICENSE` file.

## Issues

- **Bugs and ideas:** open an issue in the repository it belongs to and choose a form.
- **Security problems:** do not open an issue. Follow [SECURITY.md](https://github.com/zrzur/.github/blob/main/SECURITY.md).
- **Illegal content on Zrzur:** report it at [zrzur.com/report](https://zrzur.com/report).

Please do not report Zrzur issues to the Stoat team.

## Conduct

This project follows the [Code of Conduct](https://github.com/zrzur/.github/blob/main/CODE_OF_CONDUCT.md).
