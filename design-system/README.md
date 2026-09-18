Myridius is a light brand with dark punctuation. Build on `surface-000`, set headings in `ink-600` and prose in `ink-400`, and spend the dark `ink-900` bands two or three times a page — for the section that has to land. The greens are accents, never grounds.

## Voice

Write the way the site writes: plain declarative sentences, no exclamation, no emoji anywhere.

Say **we** for Myridius and **you** for the reader. Never name a competitor. Never promise a percentage the client hasn't agreed to — the site's proof is in named outcomes, not invented statistics.

Headings are **sentence case**, one thought, no terminal period unless the line is a full sentence:

> Bringing genius together to turn ambition into impact
> Built for Business, People and Systems Impact
> Let's turn bold ambitions into measurable impact.

Eyebrow labels are the only capitals: `WHERE WE DRIVE IMPACT`, `WHAT GUIDES US`, `LET'S TALK`. Set them in the `label` style, three or four words, no period.

The load-bearing words are **ambition**, **impact**, **execution**, **genius**, **AI-native**. "Bringing Genius Together" is the tagline — capitalise all three words when quoting it as the tagline, lowercase it when it runs into a sentence. **Evoq** is the execution runtime and always takes a capital E and nothing else.

Buttons are first-person invitations, not commands: `Start a Conversation`, `Contact Us`. Never "Submit", "Learn More" or "Click Here".

## Colour

One theme, `brand`. Two greens that are not interchangeable:

- `emerald-500` is the light-ground accent — the second line of a hero, an eyebrow rule on white. It clears 3:1 but not 4.5:1 on `surface-000`, so it is legal for display text at 24px and over, and for rules, borders and icons. Anything smaller on a light ground takes `emerald-700`.
- `green-400` is the dark-ground accent and the logo's ink. It sings on `ink-900` at 9.7:1 and disappears on white at 1.7:1. Never set it on a light ground.

Grounds run `surface-000` → `surface-050` → `ink-700` → `ink-900`. Alternate white and `surface-050` to separate sections without drawing a rule; use `line-100` only under the navigation bar.

Text pairings, all of which hold:

| Text | Ground | Ratio |
| --- | --- | --- |
| `ink-600` | `surface-000` | 11.0:1 |
| `ink-400` | `surface-000`, `surface-050` | 5.9:1 |
| `ink-500` | `surface-000` | 4.9:1 |
| `emerald-700` | `surface-000` | 4.9:1 |
| `emerald-500` | `surface-000` | 3.0:1 — 24px and over only |
| `on-dark` | `ink-900` | 16.5:1 |
| `ink-300` | `ink-900` | 8.7:1 |
| `green-400` | `ink-900` | 9.7:1 |

Gradients appear once, on a dark hero band: `linear-gradient(115deg, var(--ink-800), var(--ink-700))`. Do not invent others, and never gradient a button — primary buttons are flat `ink-600`.

## Type

Everything is one geometric sans, `--font-sans`. There is no second family and no serif.

Set heroes in `display-1`, section headings in `display-2`, card titles in `heading-lg` or `heading-sm`, the one paragraph under a hero in `lead`, and everything else in `body`. `lead` is tightly leaded — hold it to about 60 characters a line or it collapses.

A two-tone display heading is the brand's signature: first line `ink-600`, second line `emerald-500` (loud) or `ink-500` (quiet). Never colour more than one line, and never colour a single word inside a line on a light ground.

The type scale was measured from screenshots of myridius.com, which was unreachable from the build environment, so sizes carry roughly ±2px and the exact licensed webfont could not be read off the stylesheet. The face is a geometric sans with a single-storey `a` and an open-tailed `g`; this system ships **Poppins** — the Latin subset, weights 400/500/600, under the Open Font License — as the closest freely available match, in `fonts/`. Before anything goes to print, confirm the licensed family with marketing; it is one change, to `--font-sans`.

## Space and shape

Space is a 4px scale, `space-1` to `space-16`. Page gutters are `space-10`; a section's content block gets `space-12` above and below, `space-16` when it sits on a dark ground.

Corners: `radius-lg` on every card, `radius-pill` on every button. Myridius has no square buttons and no sharp-cornered cards.

**There are no shadows in this system.** Separation comes from ground colour and from `line-100` hairlines. If a surface needs to lift off the page, change its ground rather than reaching for a shadow.

## Imagery

Photography is people at work — meetings, screens, whiteboards, data floors — never stock handshakes or abstract 3D renders. Every photograph is desaturated toward grey and then covered with `overlay-duotone`, so it reads as part of the teal palette rather than a picture dropped into it. Crop to `radius-lg` and set the title over the bottom-left of the image in `heading-lg` / `on-dark`.

Abstract art, where a section needs it instead of a photograph, is a fine network mesh — points and hairlines in `green-400` at low opacity on an `ink-900` ground. Keep it behind the type, never over it.

## Logo

Three files under `assets/Logos`. The mark is three rising wave strokes in `green-400`; the wordmark is lowercase `myridius` in `ink-600` with a superscript ™.

Use `myridius-lockup` on `surface-000` and `surface-050`. Use `myridius-lockup-knockout` — the same artwork with the wordmark in `on-dark` — on `ink-900`, `ink-700` and photographs. Use `myridius-mark` alone only where the name is already set nearby, as an avatar, or as a watermark.

Give the lockup clear space of at least the mark's own height on every side, and never set it below 120px wide. Do not recolour the mark, stretch the lockup, put it on a busy part of a photograph, or rebuild the wordmark in live type.

These three files were separated from a screenshot of the site header, so they are raster at roughly 450px wide and carry the resolution of their source. **Replace them with the official SVG from the brand team before any print or large-format use.** They are good enough for a 1584px social banner and nothing larger.

## Iconography

The site's icon set could not be read, so this system ships no icons. The one glyph it does define is the arrow: a plain `→` in `green-400` on dark or `emerald-700` on light, set at the copy's own size and separated by `space-1`. It opens each line of a ValueCard and closes a large button. Until the real set is in hand, use `→` and text rather than substituting an icon library.

## Components

There is no JavaScript bundle — each component is a small piece of markup that reads the tokens. Copy the preview, keep the token names, change the words.
