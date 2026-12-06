---
status: IMPLEMENTED
last_updated: 2026-12-06
scope: The brand artwork and the brand font under root `assets/`, and how to choose, place, and rebuild each file.
---

# Assets

This document catalogs the files under `assets/` and explains how to choose and use them. [Brand](guidelines/brand.md) records why they look the way they do. Paths are relative to the repository root.

## Image naming

The names follow the other Coden projects. `light` and `dark` describe the artwork, not the application theme:

- `*-light.svg` is bright artwork. Place it on a dark background.
- `*-dark.svg` is dark artwork. Place it on a bright background.

Choose an image by the background actually behind it, not by a theme name or the user's color-scheme preference.

## Logos

Logo files are transparent SVG artwork made of filled paths only, with a `viewBox` and no `width` or `height`, so set a size where they are placed and keep the aspect ratio. Oriste has no mark separate from the wordmark: where the wordmark does not fit, use the [app icon](#app-icon-and-favicon).

| File                              | Artwork                       | Proportions (w × h) | Use                                                  |
| --------------------------------- | ----------------------------- | ------------------- | ---------------------------------------------------- |
| `assets/logo/logo-dark.svg`       | Ink letters, Aegean-blue ";"  | 280 × 92            | The logo on bright backgrounds.                      |
| `assets/logo/logo-light.svg`      | Paper letters, light-blue ";" | 280 × 92            | The logo on dark backgrounds.                        |
| `assets/logo/logo-mono-dark.svg`  | Letters and ";" in Ink        | 280 × 92            | One-ink use on bright backgrounds, such as a fax.    |
| `assets/logo/logo-mono-light.svg` | Letters and ";" in Paper      | 280 × 92            | One-ink use on dark backgrounds, and on Aegean blue. |

```html
<img src="/assets/logo/logo-dark.svg" alt="Oriste" width="146" height="48" />
```

The URL assumes the consumer serves the file at that path; where it goes is the consumer's choice. The README switches between `logo-dark.svg` and `logo-light.svg` with a `<picture>` element, because GitHub shows it on both themes.

## App icon and favicon

| File                             | Content                                                             | Use                                      |
| -------------------------------- | ------------------------------------------------------------------- | ---------------------------------------- |
| `assets/icon/app-icon.svg`       | "o;" from the wordmark, in white on the Aegean-blue plate           | The app icon above 24 px.                |
| `assets/icon/app-icon-small.svg` | The [small icon](guidelines/brand.md#app-icon-and-favicon), heavier | The app icon at 24 px and below.         |
| `assets/favicon/favicon.svg`     | Same artwork as `app-icon-small.svg`                                | The favicon, for browsers that take SVG. |

Raster icons, such as a `favicon.ico`, a web app manifest's PNGs, and an Apple touch icon, are made when the application that serves them exists: render each size from the SVG meant for it, the small icon at 32 px and below, rather than scaling one large image down.

## Fonts

| Path                    | Family  | License     | Use                                           |
| ----------------------- | ------- | ----------- | --------------------------------------------- |
| `assets/fonts/figtree/` | Figtree | SIL OFL 1.1 | The source of the wordmark and icon outlines. |

`Figtree-Variable.ttf` is the variable font from [google/fonts](https://github.com/google/fonts/tree/main/ofl/figtree), with its weight axis from 300 to 900; `OFL.txt` is its license, which must travel with the font file. The logo files never load it: their letters are outlines.

## Rebuilding the files

The files are drawn from the font, not by hand. To change one, outline the text again from `assets/fonts/figtree/Figtree-Variable.ttf` with a tool that applies the font's kerning, then set the colors from [Brand](guidelines/brand.md#color):

| Files                                            | Text      | Weight | Tracking    | Placement                                                                      |
| ------------------------------------------------ | --------- | ------ | ----------- | ------------------------------------------------------------------------------ |
| `logo/*.svg`                                     | `oriste;` | 600    | −10/1000 em | Font size 100, baseline at y = 0, `viewBox="0 -76 280 92"`.                    |
| `icon/app-icon.svg`                              | `o`, `;`  | 600    | as the logo | The wordmark's "o" and ";" at scale 0.44 on a 48-unit plate, corner radius 11. |
| `icon/app-icon-small.svg`, `favicon/favicon.svg` | `o;`      | 800    | −10/1000 em | Scaled to 72% of the plate's width and centered on it.                         |

The letters and the ";" are separate paths in the logo files, so the ";" can take its own color. After rebuilding, look at every file on a bright and a dark background, and the icons at 16, 24, and 32 px.
