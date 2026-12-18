# PinRepo logo kit

Mark: R5·3, "card + steps". A solid embed card with stepped brackets and a slash cut out, standing on a plinth (cap, block, foot).
Wordmark: "PinRepo" in Schibsted Grotesk Bold, tracking -4.5%, with "Repo" in the accent. Letters are converted to outlines, so no font is needed.

## Colours
| Name | Hex | Use |
|---|---|---|
| Ink | #16171A | Main mark and text on light |
| Verdigris | #1F7A63 | Accent on light |
| Verdigris on dark | #4FC3A1 | Accent on dark |
| Paper | #F4F1EA | Light background |

## Folders
- `mark/`: the symbol alone, transparent background. Colour, dark-background, black and white versions. SVG + PNG 64-1024 px.
- `lockup-horizontal/`: symbol + wordmark, the primary logo. SVG + PNG 400-3200 px wide.
- `lockup-stacked/`: symbol above the wordmark.
- `wordmark/`: the name alone.
- `app-icon/`: verdigris, ink and paper tiles, rounded (iOS-style corner) and square. PNG 180, 192, 512, 1024.
- `favicon/`: favicon.ico (16/32/48), favicon.svg, PNGs, apple-touch-icon (180), android-chrome 192/512.
- `social/`: Open Graph images 1200x630 (light, dark, plus 2x), GitHub social preview 1280x640, X header 1500x500, GitHub avatar 500, LinkedIn avatar 400.
- `badge/`: "Powered by PinRepo" for the footer of embedded cards, light, dark and verdigris. SVG + PNG at 2x and 3x.

## Rules
- Use `-color` on light backgrounds and `-dark` on dark ones. Use mono versions for one-colour print, embossing or when the background colour is busy.
- Keep clear space around the mark equal to the height of its plinth.
- Below 24 px use the favicon tile, not the bare mark.
- No purple, no gradients, no shadows, no outlines added to the logo.

Snippet for a site head:
```html
<link rel="icon" href="/favicon.ico" sizes="any">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<meta property="og:image" content="/og-image-light-1200.png">
```
