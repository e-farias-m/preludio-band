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

### Saxophone fingering chart panels (`images/reference/sax-*.jpg`)

- Source: Wikimedia Commons, `File:Saxophone Fingering Chart.jpg` by Wes Gray — https://commons.wikimedia.org/wiki/File:Saxophone_Fingering_Chart.jpg
- Original licence: Creative Commons Attribution-ShareAlike 4.0 (https://creativecommons.org/licenses/by-sa/4.0/) or GNU Free Documentation License 1.2+; the author offered both. The source chart was published in 2008.
- Changes: the source sheet was cropped into five instrument panels (`sax-A.jpg`, `sax-D.jpg`, `sax-E.jpg`, `sax-F.jpg`, `sax-G.jpg`), and the original red key markers are covered and redrawn by the app in the instrument's accent colour. The remaining notes use the app's own generated SVG diagram.
- Attribution: "Saxophone Fingering Chart" by Wes Gray, via Wikimedia Commons, licensed CC BY-SA 4.0 / GFDL. The adapted panels are distributed under the same licences.

### Logo and app icons (`logo.svg`, `logo-dark.svg`, `icon.svg`, `favicon*`, `icon-*.png`)

- Created for Preludio Band. No third-party licence applies.

## 3. Software libraries

None. All JavaScript in `js/` is first-party. No third-party scripts are loaded from a CDN, and no npm dependencies are bundled into the application.

## 4. Audio

None. `audio/` is empty and all lesson `audioUrl` values are `null`. Microphone recordings are created locally in the browser and are never uploaded.
