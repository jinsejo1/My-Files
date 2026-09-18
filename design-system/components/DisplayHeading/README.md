# DisplayHeading

The two-tone hero heading — first line in ink, second line in an accent. It is how a Myridius page announces itself, and it appears once per page.

## What you provide

Two lines, and where they break. Break at the thought, not at the container edge, so put the `<br>` in yourself rather than letting the line wrap. The second line carries the payoff: *into Real Impact*, *turn ambition into impact*, *into measurable impact*.

## Colour

| Ground | Line one | Line two |
| --- | --- | --- |
| `surface-000`, `surface-050` — the page hero | `ink-600` | `emerald-500` |
| `surface-000`, `surface-050` — a quieter page | `ink-600` | `ink-500` |
| `ink-900`, `ink-700` | `on-dark` | `green-400` |

`emerald-500` only clears 3:1, which is why this is the one place it is allowed as text: `display-1` is 64px, well past the 24px threshold. Never carry the same colour down into a `lead` or `body` line.

## Size

`display-1` for a page hero, `display-2` for a section heading. A `lead` paragraph may follow at `space-5` below; keep it to about 60 characters a line.

## Don't

Do not colour a single word mid-line on a light ground — the accent marks a whole line. Do not go to three lines. Do not add a third colour. Do not set a display heading without an EyebrowLabel above it, except in the page hero, where the heading comes first.
