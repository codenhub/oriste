---
status: DRAFT
last_updated: 2026-12-06
scope: How Oriste is named, sounds, and looks, and why each choice was made.
---

# Brand

This guideline records Oriste's brand decisions and how to apply them: the name and the visual identity. The logo files are in `assets/logo/`.

## Name

- **Written** "Oriste" in prose, and `oriste` where a system needs lowercase: the repository, the root package, the npm scope `@oriste`, and domains.
- **Said** "o-ree-STEH", with the stress on the last syllable, as in Greek. An English reader's "o-RIST" is acceptable.
- **Meaning:** Greek "ορίστε" is what someone says when picking up the phone or answering a call at the door: "Yes? How can I help?". It is the first thing a helpdesk says.
- **Checked on 2026-12-06:** oriste.app, useoriste.com, getoriste.com, oriste.help, oriste.support, the npm scope `@oriste`, and the bare npm name `oriste` were free. oriste.com and the GitHub account `oriste` were taken. No trademark search was done; this is not legal clearance.

Rejected names:

| Name                                          | Why it lost                                                                                                |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Rang ("you rang?")                            | Read as a restaurant: a brass desk bell, and "rango" is Brazilian Portuguese slang for food. Poor domains. |
| Noren                                         | Domains taken, and many software products already use it.                                                  |
| Duetbird, Helpwick, Porterbell, and compounds | Fused names sat between a short name that clicks and a single word with a meaning, and did neither well.   |

## Visual identity

The identity comes back to the name's meaning: a helpful answer to someone at the door. The Greek question mark is ";", so the wordmark "oriste;" reads "Yes? How can I help?".

Keep the Greek link to the name and the one blue. Avoid postcard clichés, such as the meander pattern or white-and-blue domes, and food or restaurant cues, such as desk bells.

### Logo

| File                  | Use                                                               |
| --------------------- | ----------------------------------------------------------------- |
| `oriste-on-light.svg` | The wordmark on light backgrounds: ink letters, Aegean-blue ";".  |
| `oriste-on-dark.svg`  | The wordmark on dark backgrounds: paper letters, light-blue ";".  |
| `oriste-icon.svg`     | The app icon and favicon: "o;" in white on an Aegean-blue square. |

- **Construction:** "oriste;" set in Figtree SemiBold (weight 600), tracking −10/1000 em, outlined to paths. The ";" is punctuation inside the word, like the "!" in Yahoo!, not a separate symbol after it.
- **Icon:** the first and last characters of the wordmark, "o;", on a rounded square, so the icon reads as a word and not as a code symbol.
- **Misuse:** do not retype the wordmark in a font, recolor the ";" to match the letters, or show the ";" alone without the name. Alone, a semicolon reads as a developer tool and as the Project Semicolon mental-health symbol.
- **Status:** the files are sketches. Before a release they still need overlapping shapes merged, a heavier cut of the icon for 16 px, a favicon set, one-color versions, and clear-space and minimum-size rules.

Rejected marks: two halves of a speech bubble (generic in the category); the ";" standing in an open doorway, kept as an illustration idea for empty states and onboarding (the ";" becomes a smudge at favicon sizes, and the mark carried two ideas instead of one).

### Color

| Token       | Hex       | Role                                               |
| ----------- | --------- | -------------------------------------------------- |
| Aegean blue | `#0D5EAF` | The accent: the ";", the icon background, actions. |
| Ink         | `#0E1A2B` | Text and the dark background.                      |
| Paper       | `#EEF3FA` | The light background and text on Ink.              |
| Light blue  | `#6FA3E0` | The accent on dark backgrounds.                    |

Approved pairings, with WCAG contrast ratios: Ink on Paper 15.7:1; Aegean blue on Paper 5.8:1 and on white 6.5:1; white on Aegean blue 6.5:1; Light blue on Ink 6.7:1. Each passes AA for body text.

Why: blue reads as calm and trustworthy, which suits support. It is also the category's color, so the deeper Aegean blue, close to the Greek flag's, ties it to the name rather than to the bright SaaS blues of Chatwoot, Crisp, and Help Scout. Rejected: `#2D6BDB`, a brighter blue too close to those products.

### Typography

Figtree, under the SIL Open Font License, draws the wordmark. The interface typeface is not chosen yet.
