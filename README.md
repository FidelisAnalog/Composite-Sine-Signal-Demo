# Composite Sine Signal Demo

Shows how audio signals add. Three sine sources, each with its own frequency and amplitude, are summed point by point into one composite waveform, drawn live over a 10 ms window. The composite can be played through the browser's sound output.

It runs on myhi.fi at <https://myhi.fi/tools/signal-composition>, where it is titled "Signal Composition".

## What is in this repo

| File | What it is |
|---|---|
| `signal-composition.js` | The demonstration: the waveform drawing, the sound and the interface |
| `signal-composition.css` | Its styles |
| `.github/workflows/publish.yml` | Publishes the files above to the site |
| `LICENSE` | The licence |

There is no build step and nothing to install. The files here are the files the site serves.

## How the tool is loaded

This repo has no page of its own. The site's page loads, in this order:

1. `signal-composition.css`
2. React 18.3.1 and ReactDOM 18.3.1 from cdnjs
3. `signal-composition.js`

The script draws the tool inside the element with the id `signal-demo`. The page also loads the IBM Plex Sans and IBM Plex Mono fonts from Google Fonts.

That page is `tools/signal-composition.md` in `FidelisAnalog/Documentation`. It belongs to the site's repository, not to this one.

## How this repo publishes to myhi.fi

Nothing is copied by hand. Every push to `main` runs `.github/workflows/publish.yml`, which opens a pull request in the site's repository (`FidelisAnalog/Documentation`) containing `signal-composition.js` and `signal-composition.css`, if they differ from what the site has. Merging that pull request puts the change live at `https://myhi.fi/tools/signal-composition`.

The site's copies of these files are generated from this repo. Edit them here, not there.

## History

The tool was written inside the site's repository and moved here on 2026-12-11 with its commit history. It began on 2026-02-04 in the site's `assets/demos/` folder and was later moved beside the other tools.

## Licences

- **This project:** Common Public Attribution License 1.0. Copyright (c) 2026 John P. Jones III. See [LICENSE](LICENSE).
- **React:** loaded by the page from a public CDN and not included in this repo. It is under the MIT licence.
