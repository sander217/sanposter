# Round 2: brainstorm, then remix

For when round 1 did not land, or when the user asks for a cross such as "brutalism x ink wash" from the start.

## 1. Find out what is wrong

"Ugly" is not a request for another effect. Look at the poster again next to the list "What strong posters do" in `idea.md` and name the layer yourself: idea, composition, scale, image or type. Tell the user in one or two plain sentences. Do not defend the poster.

If only a detail is wrong, such as a date, a colour or a crop, fix it. That is not round 2. If the reply holds both, put the correction into the sketches and go on.

## 2. Brainstorm with the user

Write ten one-line ideas into `notes.md`, fast, and let some of them be odd. Then make three rough sketches from the ones that differ most, with real words and real images, about equal in care. Rough means the edges and spacing, not the content: every fact is already there.

- one keeps the idea of round 1 and changes the composition completely
- one has a new idea in the same style
- one crosses the style with something else

Send them on one contact sheet, with round 1 small beside them, and one sentence each: what happens in the picture, and what it does better than round 1. List the other seven ideas in one line each, because one of them may be what the user was looking for. Say which one you would take. Then ask which way to go, and wait. Going on alone here is how a second poster fails for the same reason as the first. If the user leaves the choice to you, take your own pick. If they like none, ask which of the three is least wrong and why, and sketch again from there.

If the user already asked for a certain cross, all three sketches use it, with three different ideas.

## 3. Remix

**Composition first, material second.** Lay the poster out with flat shapes only. If it is not a good poster yet, no material will save it. A big character in the middle with an effect on it is a font effect, not a remix.

**Two jobs.** One side gives the structure: heavy type, flat colour, hard edges, running off the sheet. The other side gives one real thing. They do not share jobs.

**Real, not simulated.** Ink that a program calculated looks like a filter, and so do painted drips, bevels and glass letters. Use something a hand or a camera made: a museum scan of a brush painting, a photo of paint, glass, cloth or torn paper. Enlarge it until the marks themselves are the picture.

**One plane.** Overprint the two, as if two inks had met on the same paper. Where they overlap, both stay readable. No shadow, no glow, no outline between them.

**One lock.** Find the one place where the two fit into each other, and build everything from that point. For an aquarium, the character 看 (look) contains 目 (eye): the eye of an ink carp sits exactly in the first opening of 目. Without that lock it is a picture behind a word.

| Cross | Look for | How they meet |
|---|---|---|
| x ink wash, 水墨 | one animal, plant or rock from a painting, cropped very close | black ink overprinted on type in one flat colour |
| x oil paint, 油畫 | a detail of a few centimetres, where the strokes are thick | the type is cut out of the painting, or covers all of it except one detail |
| x glass, glassmorphism | a photo of a real thick glass, bottle or tank with something behind it | the glass bends the real letters in the photo, or the thing behind it |
| x hand mark | a real handprint, thumbprint, tyre track, stamp or scribble, scanned or photographed on white | the mark takes the place of one character or one stroke, and the sentence still reads |
| x paper, cloth, thread | a scan or a photo from above, flat light | torn or folded over the type, hiding part of it |

The ink and hand mark rows are tested. The others follow the same rules, so check them harder.

## Finding real material

For marks, tears, glass and cloth, start with a photo library, see `image.md`. For paintings, start with a museum. The Met releases photos of its public domain works as CC0, and its image server allows use on a canvas.

- Search: `https://collectionapi.metmuseum.org/public/collection/v1.1/search?hasImages=true&q=carp%20ink`, then `.../public/collection/v1/objects/<id>`
- Use a work only when `isPublicDomain` is true. Look at `additionalImages` too: close-ups are often sharper than the whole scroll.
- Load it from `images2.metmuseum.org`. The address in the record starts with `images.` and redirects, which a canvas refuses.
- Cleveland Museum of Art images marked CC0 are free too, but do not load into a canvas from another site.

A long scroll that is 4000 px high may hold a fish of 80 px. Check the pixels of the part you will use.

## Code: take the paper away, keep the ink

Put this after `kit.js`. It compares every pixel with the paper around it, so stains and uneven light drop out and only the darkness of the brush stays, as transparency. It works for ink, pencil, charcoal and black prints on light paper.

```js
async function inkOnly(url, W, { k = 2, col = [10, 10, 10], lo = .1, hi = .82, gam = .9, cell = 60 } = {}) {
  const i = await loadImg(url), H = W * i.height / i.width, c = tag(cv(W * k, H * k), W, H, k), x = c.getContext('2d'); x.drawImage(i, 0, 0, c.width, c.height);
  const D = x.getImageData(0, 0, c.width, c.height), p = D.data, w = c.width, h = c.height, L = n => p[n] * .3 + p[n + 1] * .59 + p[n + 2] * .11;
  const q = Math.min(cell, W / 4, H / 4) * k, cw = Math.ceil(w / q), ch = Math.ceil(h / q), P = new Float32Array(cw * ch), cells = Array.from({ length: cw * ch }, () => []);
  for (let Y = 0; Y < h; Y += 3) for (let X = 0; X < w; X += 3) cells[(Y / q | 0) * cw + (X / q | 0)].push(L((Y * w + X) * 4));
  cells.forEach((a, n) => { a.sort((u, v) => u - v); P[n] = a[a.length * .85 | 0] || 0 });   // the paper in this cell
  const all = [...P].sort((a, b) => a - b), top = all[all.length * .8 | 0]; for (let n = 0; n < P.length; n++) P[n] = Math.max(P[n], top * .93);   // cells full of ink borrow the general tone
  const at = (X, Y) => { const u = Math.max(0, Math.min(cw - 1.001, X / q - .5)), v = Math.max(0, Math.min(ch - 1.001, Y / q - .5)), a = u | 0, b = v | 0, f = u - a, g = v - b; return (P[b * cw + a] * (1 - f) + P[b * cw + a + 1] * f) * (1 - g) + (P[(b + 1) * cw + a] * (1 - f) + P[(b + 1) * cw + a + 1] * f) * g };
  for (let Y = 0; Y < h; Y++) for (let X = 0; X < w; X++) { const n = (Y * w + X) * 4, d = 1 - L(n) / at(X, Y); p[n + 3] = 255 * Math.pow(Math.max(0, Math.min(1, (d - lo) / (hi - lo))), gam); p[n] = col[0]; p[n + 1] = col[1]; p[n + 2] = col[2] }
  x.putImageData(D, 0, 0); return c;
}
```

`W` is the width in units you work in. `cell` is the size of the patch in which the paper tone is measured: it must be larger than the widest solid black area, so raise it for a handprint or a stamp. Raise `lo` when paper fibres show, lower `hi` when the black is weak. `col` can be white on a black sheet: the painting turns into a night negative.

Lock it to the type by its own point, not by the corner of the image. Here (472, 630) is the eye in the painting, and (486, 814) the place on the sheet where it has to land:

```js
const s = 1.3; put(await inkOnly(URL, 1334), { x: 486 - 472 * s, y: 814 - 630 * s, s });
```

Draw the flat type first, then the ink, then the facts on top, so that small text never disappears under black ink.

## Drawing a character as blocks

A font character stretched to the sheet has thin and thick bars in the wrong places. For one giant character, draw it: bars of one weight, straight cuts, no curves, outer strokes running off the sheet. The bars are then wide enough to carry the facts inside them. Compare it with the same character in a heavy font, and check that no stroke is missing.

## Check round 2

Put round 1 and round 2 side by side at 120 px. If the new one only has more on it, it is not better. Then cover the material: the flat type and the layout should still hold as a poster.
