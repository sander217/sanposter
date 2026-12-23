# TASTE: Riso two-colour print

## Mood

Two inks on uncoated paper, printed one after the other. Warm, handmade, a little out of register.

**Fits** markets, music, zines, workshops, small cinemas, food, children. **Does not fit** luxury, medicine, anything that must look exact.

## Colour

- Paper plus two inks. The third colour is the overlap, and it is the best colour on the sheet, so plan where it falls.
- Choose one light warm ink and one dark cool ink. If both are light, no type is readable.
- Pairs that work on paper `#F4F0E6`: `#FF7477` with `#2848A4`, `#FFB511` with `#00838A`, `#FF48B0` with `#0078BF`.
- No black. The dark ink does its work.

## Type

- Round or slightly clumsy heavy faces, for example Chiron GoRound TC 900. Set in the dark ink, solid, never in dots.
- Small facts in one ink only. Two inks out of register make small type unreadable.

## Image

- A real photo in the light ink as dots. Its lines, ribs and contours come back in the dark ink as solid.
- Drawn shapes are welcome here when they turn the photo into something else, for example round holes that make an umbrella a film reel.
- Pick a photo with folds or shade. A flat surface gives an even field of dots without life.

## Line

- Lines are the dark ink and share one thickness. The shift between the two inks stays at 2 to 4 px on a 1080 sheet, in one direction for the whole poster.

## Leave out

A third ink, gradients that are not made of dots, paper texture that is louder than the picture, a fake torn edge, dots on top of a finished colour photo.

## Code

Paint two plates on normal canvases, `plate(k)` each. Alpha is the amount of ink: 1 is solid, .3 is a light tone. Then print. Put this after `kit.js`.

```js
const plate = (k = 2) => { const c = cv(sheet().clientWidth * k, sheet().clientHeight * k); c.getContext('2d').scale(k, k); return c };
// Photo to plate: f(luma 0..1) gives the amount of ink 0..1. Use it on the plate right after drawing the photo, before anything else.
function tone(c, f) { const x = c.getContext('2d'), D = x.getImageData(0, 0, c.width, c.height), p = D.data; for (let i = 0; i < p.length; i += 4) if (p[i + 3]) p[i + 3] *= Math.max(0, Math.min(1, f((p[i] * .3 + p[i + 1] * .59 + p[i + 2] * .11) / 255))); x.putImageData(D, 0, 0); return c }
// inks: [{ plate, rgb: [r, g, b], dots: true or false, angle, pitch, shift: [x, y] }], pitch and shift in sheet px.
function riso(inks, { paper = [244, 240, 230], k = 2 } = {}) {
  const W = sheet().clientWidth * k, H = sheet().clientHeight * k, out = cv(W, H), ox = out.getContext('2d'), I = ox.createImageData(W, H), D = I.data;
  let seed = 7; const rnd = () => (seed = seed * 16807 % 2147483647) / 2147483647;
  const a = cv(W / 12, H / 12), ax = a.getContext('2d'), N = ax.createImageData(a.width, a.height); for (let i = 0; i < N.data.length; i += 4) { N.data[i] = rnd() * 255; N.data[i + 3] = 255 } ax.putImageData(N, 0, 0);
  const b = cv(W, H), bx = b.getContext('2d'); bx.filter = 'blur(6px)'; bx.drawImage(a, 0, 0, W, H); const blot = bx.getImageData(0, 0, W, H).data;
  const L = inks.map(q => { const t = q.angle ?? .26, w = 2 * Math.PI / ((q.pitch ?? 7.5) * k); return { ...q, P: q.plate.getContext('2d').getImageData(0, 0, W, H).data, c: Math.cos(t) * w, s: Math.sin(t) * w, dx: Math.round((q.shift?.[0] ?? 0) * k), dy: Math.round((q.shift?.[1] ?? 0) * k) } });
  for (let y = 0; y < H; y++) for (let x = 0; x < W; x++) {
    const i = (y * W + x) * 4; let r = paper[0], g = paper[1], bl = paper[2]; const grain = rnd() * 5;
    for (const q of L) {
      const X = x - q.dx, Y = y - q.dy; if (X < 0 || Y < 0 || X >= W || Y >= H) continue; let d = q.P[(Y * W + X) * 4 + 3] / 255; if (d < .02) continue;
      if (q.dots) d = ease(-.12, .12, d - ((Math.cos(x * q.c + y * q.s) + Math.cos(y * q.c - x * q.s)) / 4 + .5) * .96);
      d = Math.min(1, d * (.88 + .14 * blot[i] / 255)) * (rnd() < .012 ? .35 : 1);
      r *= 1 + (q.rgb[0] / 255 - 1) * d; g *= 1 + (q.rgb[1] / 255 - 1) * d; bl *= 1 + (q.rgb[2] / 255 - 1) * d;
    }
    D[i] = r - grain; D[i + 1] = g - grain; D[i + 2] = bl - grain; D[i + 3] = 255;
  }
  ox.putImageData(I, 0, 0); return tag(out, W / k, H / k, k);
}
```

```js
const light = plate(), dark = plate();              // draw the photo into light, then tone(light, l => .62 + (.85 - l) * 4)
put(riso([{ plate: light, rgb: [255, 116, 119], dots: true }, { plate: dark, rgb: [40, 72, 164], shift: [3, -2] }]));
```

The strength in `tone()` depends on the photo. Aim for .3 in the lights and .95 in the shadows, and look at the dots at 100%.
