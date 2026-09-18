# LinkedInBanner

A 1584x396 personal profile banner that carries the Myridius identity behind an employee's own statement. Dark is the default; light exists for people whose profile photo is dark enough to disappear against `ink-800`.

## What you provide

The statement line, and nothing else. The eyebrow stays `BRINGING GENIUS TOGETHER` and the logo stays where it is — the point of a shared banner is that a row of Myridius profiles reads as one company.

Write the statement in the first person, two lines, under about 28 characters a line so it holds at `banner` size:

> I bring Myridius genius to every client engagement
> We turn AI ambition into real impact
> Enterprise execution, engineered to land

Colour one phrase — `green-400` on the dark variant, `emerald-500` on the light — and only one. Two coloured phrases and neither reads.

## Layout

The canvas is fixed at 1584x396. Content sits at `space-10` from the left and top edges; the logo is 196px wide at the top-left, and the copy block starts at x=470 so it clears the avatar.

## Safe zones

Measured off a live LinkedIn profile at desktop width:

- **The profile photo** covers roughly x 0–390, y 220–396. Nothing but ground goes there. This is why the logo is at the top and the statement is pushed right.
- **The mobile crop** keeps roughly the middle 984px, x 300–1284. The statement must survive inside it; the logo will be cut off on a phone, and that is accepted.

The third preview state draws both. Check any new statement against it before exporting.

## Exporting

Render the canvas at exactly 1584x396 and upload the PNG under LinkedIn's 8MB limit. Do not let LinkedIn scale a smaller image up — at any size below 1584 wide the wordmark goes soft, because the logo files in this system are raster.

## Don't

Do not put a headshot, a phone number or an email address on the banner — LinkedIn already shows all three. Do not add a second logo, a client's mark, or an award badge. Do not restate a job title that is already in the headline field. Do not stretch the canvas to another aspect ratio; for a company page banner, rebuild at that page's dimensions rather than cropping this one.
