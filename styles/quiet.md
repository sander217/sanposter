# TASTE: Quiet

## Mood

Almost nothing on the sheet, and all of it exact. The viewer comes closer.

**Fits** exhibitions, books, tea, theatre, mourning, health, winter, anything that should feel calm. **Does not fit** a sale, a crowded street, reading from more than a few metres.

## Colour

- One muted ground colour over the whole sheet, taken from the photo: fog, stone, paper, dusk. One type colour, light or dark.
- At most one small spot is brighter than everything else, and it is the subject.
- Quiet does not mean pale. Facts keep a contrast of 4.5 to 1 against the ground.

## Type

- Either very thin and very large, or small and well spaced. Nothing in between.
- Large: one character, for example Noto Sans TC 100. Small: a serif, for example Noto Serif TC 500, one size for the headline and one for all facts.
- Do not go below 22 px for facts on a 1080 sheet. Small type is a choice here, unreadable type is a mistake.

## Image

- Small. The subject takes less than a tenth of the sheet, sharp and complete, with real ground under it.
- The ground is a photo too: sand, grass, water, a wall. Its texture keeps the empty area alive.
- The image does one small thing to the word, for example a person stands where a drop of 雨 should be.

## Line

Only the strokes of the character.

## Leave out

A second image, a decorative seal, a thin frame, brush strokes, beige by habit, the headline said twice at the same size. If the poster feels empty, make the idea stronger. Do not add things.

## Code

Ground from a photo that is too small or has dark corners. Put this after `kit.js`.

```js
// Even out light and shade over a photo of ground and tint it. rgb = the ground colour, soft = how much texture stays.
function even(c, rgb, soft = .42) {
  const x = c.getContext('2d'), a = cv(16, 11), b = cv(c.width, c.height), y = b.getContext('2d'); a.getContext('2d').drawImage(c, 0, 0, 16, 11);
  y.imageSmoothingQuality = 'high'; y.filter = 'blur(60px)'; y.drawImage(a, -40, -40, c.width + 80, c.height + 80);
  const D = x.getImageData(0, 0, c.width, c.height), p = D.data, q = y.getImageData(0, 0, c.width, c.height).data;
  for (let i = 0; i < p.length; i += 4) { const r = Math.pow((p[i] + 4) / (q[i] + 4), soft); for (let j = 0; j < 3; j++) p[i + j] = rgb[j] * r } x.putImageData(D, 0, 0); return c;
}
```

- Before `even()`, cover the subject with a piece of ground from beside it, and keep the subject as its own cut-out.
- To fill a taller sheet, draw the ground a second time, flipped left to right and moved, and fade it in over about 100 px. A mirrored edge shows as a stripe.
- Give the subject a small soft shadow at the feet. Without it, it floats.
