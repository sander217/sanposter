# TASTE: Night street

## Mood

One photograph fills the sheet and the word stands inside it as a real light. It looks like a frame from a film.

**Fits** film, concerts, night markets, bars, late events, city stories. **Does not fit** a notice with many facts, a day event, anything read in bright sun.

## Colour

- The photo brings the colours. Add one light colour, and take it from a light that is already in the photo.
- Dark covers at least half of the sheet. Without dark there is no light.
- Light is allowed to glow here: a tight glow around the word and a wide haze in the air. Both have the colour of the word.

## Type

- One character or one short word as the lit object, very large. A face with thick and thin strokes, such as Noto Serif TC 900, looks better as light than a plain one.
- Everything else is small, white or nearly white, and sits on a dark part. Few lines, like the credits of a film.
- The lit word needs a second, readable version of the full headline somewhere on the sheet.

## Image

- Full bleed. A low horizon, a clear dark area for the word, wet ground or glass that can mirror it.
- The word obeys the place: it stands on the ground line, things in front of it cover it, and the ground repeats it.
- A person walking past gives the scale. Seen from behind or in shadow, so nobody is recognised.
- Take real shop signs and logos out, above all the lit ones.

## Line

None. Edges come from light against dark.

## Leave out

Flat type laid over the photo, a black gradient across the whole sheet, neon tubes drawn as outlines, purple and turquoise by habit, lens flares, light on every word.

## Code

Order: photo, reflection, haze, word, then the people and cars in front of it. Put this after `kit.js`.

```js
// Mirror image of a lit word on wet ground. word and photo are canvases of the same size, k px per sheet px. ground = y of the ground line on the sheet.
function mirror(word, photo, ground, { squash = .92, shake = 26, k = 2 } = {}) {
  const W = word.width, H = word.height, g = ground * k, a = cv(W, H), x = a.getContext('2d'), b = cv(W, H), y = b.getContext('2d');
  x.translate(0, g * (1 + squash)); x.scale(1, -squash); x.filter = 'blur(5px)'; x.drawImage(word, 0, 0);
  let seed = 11, off = 0; const rnd = () => (seed = seed * 16807 % 2147483647) / 2147483647;
  for (let r = g; r < H; r += 3) { const t = (r - g) / (H - g); off = off * .72 + (rnd() - .5) * shake * (.25 + t); y.globalAlpha = (1 - t * .55) * (.62 + .38 * rnd()); y.drawImage(a, 0, r, W, 3, off, r, W, 3) }
  y.globalAlpha = 1; const L = photo.getContext('2d').getImageData(0, 0, W, H).data, D = y.getImageData(0, 0, W, H), p = D.data;   // brighter where the ground is already bright
  for (let i = 0; i < p.length; i += 4) p[i + 3] *= Math.min(1, .42 + (L[i] * .3 + L[i + 1] * .59 + L[i + 2] * .11) / 255 * 1.9);
  y.putImageData(D, 0, 0); return b;
}
// Light it: reflection and haze on the photo, then the word itself.
function lit(photo, word, refl) {
  const x = photo.getContext('2d'), a = (c, blur, alpha) => { x.filter = blur ? `blur(${blur}px)` : 'none'; x.globalAlpha = alpha; x.drawImage(c, 0, 0) };
  x.save(); x.setTransform(1, 0, 0, 1, 0, 0); x.globalCompositeOperation = 'screen'; a(refl, 0, 1); a(refl, 14, .5); a(word, 90, .75); a(word, 26, .8); x.globalCompositeOperation = 'source-over'; a(word, 0, 1); x.restore(); return photo;
}
```

- `word`: a canvas in which `ink()` has set the character in the light colour.
- Cars and people that stand on the ground in front of the word: erase their shape from the reflection with `destination-out` before `lit()`.
- The person in front: `cut()` the same photo along a traced path, soften the mask by a few px if the person is out of focus, and draw it last.
- A sign that has to go: copy a dark strip from beside it over it, with soft edges.
