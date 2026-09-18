# LinkedInBanner

A 1584x396 personal profile banner that carries the Myridius identity behind an employee's own statement. Three variants: **statement object** is the default, **plain dark** drops the right panel when the words should stand alone, and **light** exists for people whose profile photo is dark enough to disappear against `ink-800`.

## What you provide

The statement line, and nothing else. The eyebrow stays `BRINGING GENIUS TOGETHER` and the logo stays where it is — the point of a shared banner is that a row of Myridius profiles reads as one company.

Write the statement in the first person, two lines, under about 28 characters a line so it holds at `banner` size:

> I bring Myridius genius to every client engagement
> We turn AI ambition into real impact
> Enterprise execution, engineered to land

Colour one phrase — `green-400` on the dark variant, `emerald-500` on the light — and only one. Two coloured phrases and neither reads.

## The statement object

The right 396px is a `surface-050` panel holding the same statement a second time — lettered into an arrow instead of set as a line. Saying it twice, once as language and once as a shape, is the whole idea: the line becomes an object you can recognise before you have read it.

The arrow is the right shape for Myridius because `→` is the brand's only glyph — it opens every ValueCard line and closes every large button — and pointing it up makes it mean what the copy means. It is drawn as a thin `emerald-500` outline at 45% and filled with the statement in `label`-weight capitals, `ink-600` throughout except the phrase already coloured in the headline, which is `emerald-500` in both places.

Each line is stretched or condensed to exactly the width the silhouette allows at that height, which is why `GENIUS` is wide and `ENGAGE` / `MENT` are narrow. Words break mid-word where the shape demands it; that is the hand-lettered convention, not a mistake. A 1px `emerald-500` frame at 32% sits inset in the panel and holds the object like a plate.

To re-letter it for a new statement, keep three rules: no line may be wider than the silhouette at its own cap line, the widest line lands at the arrowhead's base, and the shaft lines all share one width.

Note that the panel sits outside LinkedIn's mobile crop, so on a phone the object is gone and only the headline survives. That is the accepted trade — the same one the reference banner makes.

## Layout

The canvas is fixed at 1584x396. Content sits at `space-10` from the left and top edges; the logo is 196px wide at the top-left. In the object variant the copy block starts at x=430 and runs 700px wide so it clears both the avatar and the panel; in the other two it starts at x=470 and the headline goes up a step to `banner` size.

The eyebrow runs at 18px with a 44px rule rather than the `label` style's 14px and `space-6`. A banner is viewed at a distance and scaled down in LinkedIn's own layout, so the eyebrow is sized up to survive both. Keep `label`'s weight, tracking and capitals — only the size changes, and only here.

## Safe zones

Measured off a live LinkedIn profile at desktop width:

- **The profile photo** covers roughly x 0–390, y 220–396. Nothing but ground goes there. This is why the logo is at the top and the statement is pushed right.
- **The mobile crop** keeps roughly the middle 984px, x 300–1284. The statement must survive inside it; the logo will be cut off on a phone, and that is accepted.

The third preview state draws both. Check any new statement against it before exporting.

## Exporting

Render the canvas at exactly 1584x396 and upload the PNG under LinkedIn's 8MB limit. Do not let LinkedIn scale a smaller image up — at any size below 1584 wide the wordmark goes soft, because the logo files in this system are raster.

## Don't

Do not put a headshot, a phone number or an email address on the banner — LinkedIn already shows all three. Do not add a second logo, a client's mark, or an award badge. Do not restate a job title that is already in the headline field. Do not stretch the canvas to another aspect ratio; for a company page banner, rebuild at that page's dimensions rather than cropping this one.
