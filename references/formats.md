# Size, distance, safe areas, print

## Common sheets

| Use | Pixels | Notes |
|---|---|---|
| Vertical digital player, story | 1080 x 1920 | the platform or the player may cover parts, see below |
| Social feed, portrait | 1080 x 1350 | also seen at about 120 px wide in a grid |
| Square | 1080 x 1080 | |
| A4 at 300 ppi | 2480 x 3508 | lay out at 1240 x 1754 and render at scale 2 |
| A3 at 300 ppi | 3508 x 4961 | lay out at 1754 x 2481 and render at scale 2; one px too tall, which does no harm |
| A2 at 200 ppi | 3307 x 4677 | enough for a sheet seen from more than a metre |

For a player, ask the operator for exact pixels, orientation, file type, and whether anything is drawn on top. Screens turned on their side often still expect a landscape file.

## Type size from distance

Work from the real distance, not from how it looks on your monitor.

- **Lower limit for Latin.** Road sign practice counts on 30 feet of distance per inch of letter height ([FHWA](https://www.fhwa.dot.gov/publications/research/safety/15027/004.cfm)). That is a capital height of distance / 360.
- **Chinese needs about double.** Its strokes are much denser, so we count on distance / 180 for the character height. This is a working rule, not a standard. If the place has its own sign rules, follow those.
- **These are limits for reading at all.** Set the facts at about twice the limit, and the headline as large as the idea allows.

Convert to pixels:

`px = (distance in mm / 180) / (sheet width in mm / sheet width in px)`

Example: a 55 inch vertical screen is about 685 mm wide, so 1 px is 0.63 mm at 1080 px wide. Seen from 4 m, the Chinese limit is 22 mm, or 35 px. Set the facts at about 70 px.

On a phone at 1080 px wide, keep facts at 56 px or more and nothing under 36 px. This is a working rule from finished posters, not a standard.

## Safe areas

Colour and image fill the whole sheet. Only the headline, facts and logo have to stay inside.

- **Stories.** Meta asks image ads in Instagram Stories to keep about 14% at the top, 35% at the bottom and 6% at each side free of text and logos ([ads guide](https://www.facebook.com/business/ads-guide/update/image/instagram-story)). On 1080 x 1920 the free area is x 65 to 1015, y 269 to 1248. For a story that is not an ad, a secondary line may sit lower, but nothing that must be read.
- **Reels, TikTok and others.** Their overlays change and we could not confirm numbers from an official page. Look up the platform's current template, or use the Stories numbers.
- **Digital players.** Keep 5% on each side free of text, because frames and overscan hide edges.
- **Feed posts.** The profile grid may crop the picture. Keep the headline and the date at least 5% of the width away from the left and right edges.

Draw the safe area as a rectangle over the final render once, look, then remove it.

## Print: what HTML cannot do

The browser makes RGB files. State this to the user before they send anything to a printer.

- **No CMYK, no spot colour.** Every colour in a PDF from Chromium is RGB ([Vivliostyle](https://docs.vivliostyle.org/en/cookbook/cmyk/)). Hot orange and pink will print duller. The printer or a designer has to convert the file and make a proof.
- **No overprint, no control of black.** Large black areas may need a rich black, which is set in print software.
- **No trim or bleed boxes, no crop marks.** You can add bleed by hand: make the sheet 3 mm larger on every side, let colour and image run to the edge, keep text 5 mm inside the final edge, and tell the printer the final size. Ask the printer for their own numbers first.
- **PNG has no live type.** Small text is a picture, so render at 300 ppi for anything read up close.

What it is good for: screens, office and home printing, and a precise layout that a designer can rebuild for press.
