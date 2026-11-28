# Third-Party Notices — Preludio Band

This file lists third-party materials used by Preludio Band. The application itself is licensed under the Preludio Proprietary Software Licence (PPSL) — see `LICENSE`. Third-party materials remain subject to their own licences.

Audit date: 2026-11-28.

## 1. Fonts

None. The app uses the device's system font stack; no web fonts are loaded or bundled.

## 2. Images

### Instrument illustrations (`icons/*.png`)

- Twelve instrument illustrations (flute, clarinet, alto saxophone, oboe, bassoon, trumpet, trombone, French horn, euphonium, tuba, glockenspiel, snare drum).
- Generated as original artwork for Preludio Band with an AI image-generation tool and refined for use at icon size; introduced in commits `5e71575` and `f961663`.
- No third-party image licence applies. No attribution is required.
- Note: the copyright status of purely AI-generated imagery varies by jurisdiction; these files are provided as-is and are not represented as third-party licensed material.

### Logo and app icons (`logo.svg`, `logo-dark.svg`, `icon.svg`, `favicon*`, `icon-*.png`)

- Created for Preludio Band. No third-party licence applies.

## 3. Software libraries

None. All JavaScript in `js/` is first-party. No third-party scripts are loaded from a CDN, and no npm dependencies are bundled into the application.

## 4. Audio

None. `audio/` is empty and all lesson `audioUrl` values are `null`. Microphone recordings are created locally in the browser and are never uploaded.
