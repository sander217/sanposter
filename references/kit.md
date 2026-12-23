# Kit

Tested browser code for the parts that go wrong most often: ink-exact type, missing characters, clean cut-outs, contours, gaps, bent type. Save the first block as `kit.js` in the working folder. Nothing to install. It needs Chrome or another Chromium browser, because it uses canvas filters.

Everything is a function you can change. Do not let the kit choose the layout.

## Sheet

```html
<!doctype html><html lang="zh-Hant"><meta charset="utf-8"><title>Poster</title>
<style>
@import url("https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@700;900&family=Archivo:wdth,wght@62..125,500..900&display=block");
*{margin:0;box-sizing:border-box}
#p{position:relative;overflow:hidden;width:1080px;height:1350px;background:#FF8FD0}
</style>
<div id="p"></div><script src="kit.js"></script>
<script>(async()=>{
const N='900 200px "Noto Sans TC"', A='900 80px Archivo';
await fonts([[N,'標題月日'],[A,'3 20 10:00']]);            // every character that will be set
const img=await loadImg('https://images.unsplash.com/photo-...?w=3000&q=90&fm=jpg&fit=max');
const W=2000,H=1500, path=[smooth([[120,300],[180,220],[260,180,1]])];
const at={x:-100,y:80,s:.8};
put(line(path,W,H,20,'#0A0A0A'),at);                       // contour first
put(grade(cut(img,path,W,H),{con:1.06,sat:1.2}),at);       // then the subject, same position
draw(fit('標題',60,860,960,340,{font:N})+row('3 月 20 日 10:00',60,1240,{font:N,latin:A,size:64}));
})()</script></html>
```

- Font strings need this form: weight, size, family. The size only sets the precision; `fit()` decides the real size.
- `fit()` is for the headline and single words, `row()` for facts.
- `draw()` takes any SVG, so bars, cracks, tapes and clip paths are normal SVG around `fit()`.
- Later calls lie on top of earlier ones.
- A pink FIX banner on the render means a missing character, a photo that did not load, or an error.

## Recipes

**Trace.** In a separate page without `#p`: `grid(url, 2000, 1500)`, then `grid(url, 2000, 1500, 50, [100, 500, 400, 400], 2)` for a detail. Render, look, write down the points.

**In front of one thing, behind another.** Put the subject, draw the wall over it, then put the subject again with `clip:[x, y, w, h]` for the part that crosses. Overlap the clip by 2 px so no seam shows.

**An object replaces a stroke.** Draw the character with `fit()` inside an SVG `clipPath` that leaves the stroke out, then put the object where the stroke was. Zoom in: a clip exactly on the edge of the stroke leaves a hairline, so move it a few px into the gap. The rest of the character must still be readable without the object, and the object should follow the direction and length of the stroke it replaces.

**Spray, hair, smoke** on a dark photo, over a black area of the poster:
`fade(c,(r,g,b)=>ease(.12,.34,Math.min(r,g,b)/255))`.

**Gaps in an object.** Find what the background has that the object does not, for example light and warm:
`holes(c,(r,g,b,x,y)=>ease(.3,.44,(r*.3+g*.59+b*.11)/255)*ease(-.09,-.02,(r-b)/255),{rim:[30,58,70]})`. Return 0 for x and y outside the area with gaps.

**Bend type under a round object** with centre cx, cy and radius r:
`put(warp((x,w,h)=>{for(let i=0;i<4;i++)ink(x,'酸到底',36,90+i*285,w-72,267,D)},press(cx,cy,r+26,70,1210)))`. Write your own map for waves, bulges or folds: for each point of the sheet, return the point of the flat type that belongs there.

**Crack through everything.** Make one SVG string for the whole picture, draw it twice, each time inside a clip path for one side of the crack, with a different `translate`. A canvas enters SVG as `<image href="${canvas.toDataURL()}">`.

## kit.js

```js
// sanposter kit. Plain browser code for Chrome, no dependencies.
// Units: a cut-out keeps the coordinate space you traced it in (W x H units).
// put(c, {x, y, s}) places that space on the sheet, s = sheet px per unit, so a cut-out and its line always line up.
const sheet = () => document.getElementById('p');
const cv = (w, h) => { const c = document.createElement('canvas'); c.width = Math.round(w); c.height = Math.round(h); return c };
const tag = (c, W, H, k, pad = 0) => Object.assign(c, { W, H, k, pad });
const loadImg = u => new Promise((ok, no) => { const i = new Image(); i.crossOrigin = 'anonymous'; i.onload = () => ok(i); i.onerror = () => no(new Error('photo did not load: ' + u)); i.src = u });
const ease = (a, b, v) => { v = Math.max(0, Math.min(1, (v - a) / (b - a))); return v * v * (3 - 2 * v) };
addEventListener('unhandledrejection', e => flag(String(e.reason && e.reason.message || e.reason)));
addEventListener('error', e => flag(e.message));
function flag(t) { const d = document.createElement('div'); d.textContent = 'FIX: ' + t; d.style = 'position:absolute;z-index:99;left:0;top:0;padding:16px;background:#f0f;color:#fff;font:700 28px monospace'; (sheet() || document.body).append(d) }

// ---------- type ----------
// Load fonts, then test every character. A character the font lacks is drawn by the browser in a thin system face without a warning.
async function fonts(list) {
  await Promise.all(list.map(([f, t]) => document.fonts.load(f, t))); await document.fonts.ready;
  const ink = (f, c) => { const a = cv(90, 90), x = a.getContext('2d'); x.font = f; x.fillText(c, 5, 72); return x.getImageData(0, 0, 90, 90).data.join() };
  for (const [f, t] of list) {
    const m = f.match(/^(\S+) \S+ (.*)$/), at = fam => `${m[1]} 64px ${fam}`, name = m[2].split(',')[0].replace(/"/g, '').trim();
    const have = [...new Set([...document.fonts].filter(a => a.family.replace(/"/g, '') === name).map(a => a.weight))];
    if (have.length && !have.some(v => { const [a, b = a] = v.split(' ').map(Number); return +m[1] >= a && +m[1] <= b })) flag(`${name} has weight ${have.join(', ')}, not ${m[1]}: the browser would fake it`);
    const bad = [...new Set(t.replace(/\s/g, ''))].filter(c => { const a = ink(at(m[2]), c); return ['zz', 'sans-serif', 'serif', 'system-ui'].some(g => ink(at(g), c) === a) });
    if (bad.length) flag(`${m[2]} has no ${bad.join(' ')}`);
  }
}
const _m = cv(1, 1).getContext('2d');
// Fit the INK of a string to an exact box. Leave h out to keep the natural proportions. Returns SVG for draw().
function fit(t, x, y, w, h, { font, fill = '#0A0A0A', ls = 0, rot = 0 } = {}) {
  _m.font = font; _m.letterSpacing = ls + 'px'; const m = _m.measureText(t), L = m.actualBoundingBoxLeft, A = m.actualBoundingBoxAscent;
  const iw = L + m.actualBoundingBoxRight, ih = A + m.actualBoundingBoxDescent, sx = w / iw, sy = h ? h / ih : sx;
  const g = `<text transform="translate(${x + L * sx} ${y + A * sy}) scale(${sx} ${sy})" style="font:${font.replace(/"/g, "'")};letter-spacing:${ls}px" fill="${fill}">${t}</text>`;
  return rot ? `<g transform="rotate(${rot} ${x + w / 2} ${y + ih * sy / 2})">${g}</g>` : g;
}
// One line of mixed Chinese and Latin at one size. x, y = top left of the Chinese ink. Give size (height of the Chinese ink) or w (total width).
// Latin and digits use their own font, sized and centred so that capitals match the characters; the gap between the two is set for you.
function row(t, x, y, { font, latin, size, w, fill = '#0A0A0A', gap = .14 } = {}) {
  const at = f => f.replace(/\d+px/, '100px'), box = (f, c) => { _m.font = at(f); _m.letterSpacing = '0px'; const m = _m.measureText(c); return [m.actualBoundingBoxAscent, m.actualBoundingBoxDescent, m.width, m.actualBoundingBoxLeft, m.actualBoundingBoxRight] };
  const [ca, cd] = box(font, '國'), [la, ld] = box(latin, 'H'), k = (ca + cd) / (la + ld) * .94, mid = (cd - ca) / 2; let X = 0, out = '', first = 0, last = 0;
  const segs = t.split(/([\x21-\x7e](?:[\x20-\x7e]*[\x21-\x7e])?)/).map(v => v.trim()).filter(Boolean);
  segs.forEach((v, i) => { const L = /^[\x21-\x7e]/.test(v), f = L ? latin : font, z = L ? k : 1, b = box(f, v); if (i) X += gap * 100; else first = -b[3] * z; out += `<text transform="translate(${X} ${L ? mid + (la - ld) / 2 * k : 0}) scale(${z})" style="font:${at(f).replace(/"/g, "'")}">${v}</text>`; last = X + b[4] * z; X += b[2] * z });
  const s = w ? w / (last - first) : size / (ca + cd); return `<g transform="translate(${x - first * s} ${y + ca * s}) scale(${s})" fill="${fill}">${out}</g>`;
}
// Draw SVG over the whole sheet. Call order is stacking order.
function draw(inner) { const W = sheet().clientWidth, H = sheet().clientHeight, d = document.createElement('div'); d.style = 'position:absolute;inset:0'; d.innerHTML = `<svg xmlns="http://www.w3.org/2000/svg" width="${W}" height="${H}" viewBox="0 0 ${W} ${H}" style="display:block">${inner}</svg>`; sheet().append(d) }

// ---------- cut-outs ----------
// Numbered grid over a photo: render it, read the outline off it, type the points. part = [x, y, w, h] zooms into an area.
async function grid(url, W, H, step = 100, part = [0, 0, W, H], z = 1) {
  const i = await loadImg(url), [a, b, c, d] = part, g = cv(c * z, d * z), x = g.getContext('2d'), f = i.width / W;
  x.filter = 'brightness(1.3)'; x.drawImage(i, a * f, b * f, c * f, d * f, 0, 0, c * z, d * z); x.filter = 'none'; x.font = 'bold 17px sans-serif';
  const put = (t, X, Y) => { x.strokeStyle = '#000'; x.lineWidth = 4; x.strokeText(t, X, Y); x.fillStyle = '#ff0'; x.fillText(t, X, Y) };
  for (let X = Math.ceil(a / step) * step; X < a + c; X += step) { x.fillStyle = 'rgba(255,255,0,.6)'; x.fillRect((X - a) * z, 0, 1, d * z); for (let k = 18; k < d * z; k += 450) put(X, (X - a) * z + 3, k) }
  for (let Y = Math.ceil(b / step) * step; Y < b + d; Y += step) { x.fillStyle = 'rgba(255,255,0,.6)'; x.fillRect(0, (Y - b) * z, c * z, 1); for (let k = 2; k < c * z; k += 450) put(Y, k, (Y - b) * z - 3) }
  g.style = 'display:block'; document.body.style.margin = 0; document.body.append(g);
}
// Closed smooth path through points. [x, y] bends, [x, y, 1] is a hard corner.
function smooth(pts) {
  const n = pts.length, P = i => pts[(i + n) % n]; let d = `M${P(0)[0]} ${P(0)[1]}`;
  for (let i = 0; i < n; i++) { const a = P(i - 1), b = P(i), c = P(i + 1), e = P(i + 2), c1 = b[2] ? b : [b[0] + (c[0] - a[0]) / 6, b[1] + (c[1] - a[1]) / 6], c2 = c[2] ? c : [c[0] - (e[0] - b[0]) / 6, c[1] - (e[1] - b[1]) / 6]; d += `C${c1[0]} ${c1[1]} ${c2[0]} ${c2[1]} ${c[0]} ${c[1]}` }
  return d + 'Z';
}
// Cut the photo along traced paths. k = canvas px per unit; use photo width / W, so no pixel of the photo is lost.
function cut(img, paths, W, H, k = img.width / W) { const c = tag(cv(W * k, H * k), W, H, k), x = c.getContext('2d'), P = new Path2D(); x.scale(k, k); paths.forEach(p => P.addPath(new Path2D(p))); x.clip(P); x.drawImage(img, 0, 0, W, H); return c }
// The heavy line, r units wide, from the same paths. put() it before the cut-out.
function line(paths, W, H, r, col, k = 2) { const pad = r + 2, c = tag(cv((W + pad * 2) * k, (H + pad * 2) * k), W, H, k, pad), x = c.getContext('2d'); x.scale(k, k); x.translate(pad, pad); x.fillStyle = x.strokeStyle = col; x.lineWidth = r * 2; x.lineJoin = 'round'; paths.forEach(p => { p = new Path2D(p); x.fill(p); x.stroke(p) }); return c }
// Photo on a plain studio background: cut without tracing. The mask is blurred and cut again, which smooths the edge.
// isBg(r, g, b) decides what is background; by default anything within tol of the top left pixel. only = [x, y, w, h] keeps one object of several.
function autoCut(img, W, { tol = 40, blur = img.width / 400, inset = 1, isBg, only } = {}) {
  const k = img.width / W, w = img.width, h = img.height, c = tag(cv(w, h), W, h / k, k), x = c.getContext('2d'); x.drawImage(img, 0, 0);
  const D = x.getImageData(0, 0, w, h), p = D.data, m = new Uint8Array(w * h), q = [], c0 = [p[0], p[1], p[2]];
  isBg = isBg || ((r, g, b) => Math.hypot(r - c0[0], g - c0[1], b - c0[2]) < tol);
  const go = i => { if (!m[i] && isBg(p[i * 4], p[i * 4 + 1], p[i * 4 + 2])) { m[i] = 1; q.push(i) } };
  for (let i = 0; i < w; i++) { go(i); go((h - 1) * w + i) } for (let j = 0; j < h; j++) { go(j * w); go(j * w + w - 1) }
  while (q.length) { const i = q.pop(), X = i % w; if (X) go(i - 1); if (X < w - 1) go(i + 1); if (i >= w) go(i - w); if (i < w * (h - 1)) go(i + w) }
  const a = cv(w, h), y = a.getContext('2d'), M = y.createImageData(w, h); for (let i = 0; i < w * h; i++) M.data[i * 4 + 3] = m[i] ? 0 : 255; y.putImageData(M, 0, 0);
  const b = cv(w, h), z = b.getContext('2d'); z.filter = `blur(${blur}px)`; z.drawImage(a, 0, 0); const B = z.getImageData(0, 0, w, h).data, t = .5 + inset * .16;
  const [l, u, e, f] = (only || [0, 0, W, h / k]).map(v => v * k);
  for (let i = 0; i < w * h; i++) { const X = i % w, Y = (i / w) | 0; p[i * 4 + 3] = X < l || Y < u || X > l + e || Y > u + f ? 0 : 255 * ease(t - .14, t + .14, B[i * 4 + 3] / 255) } x.putImageData(D, 0, 0); return c;
}
// The heavy line for an autoCut, r units wide.
function contour(src, r, col) {
  const k = src.k, R = r * k, pad = r + 2, s = cv(src.width, src.height), y = s.getContext('2d'); y.drawImage(src, 0, 0); y.globalCompositeOperation = 'source-in'; y.fillStyle = col; y.fillRect(0, 0, s.width, s.height);
  const c = tag(cv((src.W + pad * 2) * k, (src.H + pad * 2) * k), src.W, src.H, k, pad), x = c.getContext('2d'); for (let q = R; q > 0; q -= Math.max(3, R / 4)) for (let a = 0; a < 72; a++) x.drawImage(s, pad * k + Math.cos(a / 36 * Math.PI) * q, pad * k + Math.sin(a / 36 * Math.PI) * q); return c;
}
// See-through gaps inside a cut-out (grille, spokes, handle). isHole(r, g, b, x, y) returns 0 to 1, x and y in units.
// Specks and thin highlights under about 2 * min px are kept solid; each hole then grows past its pale rim. rim = colour for the last edge pixels.
function holes(c, isHole, { min = 4, grow = 6, rim = [30, 30, 30] } = {}) {
  const w = c.width, N = w * c.height, x = c.getContext('2d'), D = x.getImageData(0, 0, w, c.height), p = D.data, G = new Uint8Array(N);
  for (let n = 0; n < N; n++) if (p[n * 4 + 3]) G[n] = 255 * isHole(p[n * 4], p[n * 4 + 1], p[n * 4 + 2], (n % w) / c.k, ((n / w) | 0) / c.k);
  const pass = (A, r, f) => { for (const o of [1, w]) { const T = new Uint8Array(N); for (let n = r * w; n < N - r * w; n++) { let m = A[n]; for (let j = -r; j <= r; j++) m = f(m, A[n + j * o]); T[n] = m } A = T } return A };
  const O = pass(pass(G, min, Math.min), grow, Math.max);
  for (let n = 0, q = 0; n < N; n++, q += 4) { const g = O[n] / 255; if (!g) continue; const m = Math.min(1, g * 2); for (let z = 0; z < 3; z++) p[q + z] += (rim[z] - p[q + z]) * m; p[q + 3] *= 1 - g }
  x.putImageData(D, 0, 0); return c;
}
// Soft or loose edges (spray, hair, smoke): keep(r, g, b) returns 0 to 1 and thins the pixel. Works when the poster behind has the photo's own background tone.
function fade(c, keep) { const x = c.getContext('2d'), D = x.getImageData(0, 0, c.width, c.height), p = D.data; for (let i = 0; i < p.length; i += 4) if (p[i + 3]) p[i + 3] *= keep(p[i], p[i + 1], p[i + 2]); x.putImageData(D, 0, 0); return c }
function grade(src, { sat = 1, con = 1, bri = 1, gray = 0, hue = 0 } = {}) { const c = tag(cv(src.width, src.height), src.W, src.H, src.k, src.pad), x = c.getContext('2d'); x.filter = `grayscale(${gray}) brightness(${bri}) saturate(${sat}) contrast(${con}) hue-rotate(${hue}deg)`; x.drawImage(src, 0, 0); return c }
// Take r units off a cut-out along its path. Removes the thin rim where the old background still shows.
function shave(c, paths, r) {
  const x = c.getContext('2d'); x.save(); x.setTransform(c.k, 0, 0, c.k, 0, 0); x.globalCompositeOperation = 'destination-out'; x.lineJoin = 'round'; for (const w of [r * 2, r]) { x.lineWidth = w; paths.forEach(p => x.stroke(new Path2D(p))) } x.restore();   // twice: one stroke can leave a hairline in the middle
  const D = x.getImageData(0, 0, c.width, c.height), p = D.data; for (let i = 3; i < p.length; i += 4) if (p[i] < 40) p[i] = 0; x.putImageData(D, 0, 0); return c;
}
// Photo in two colours: dark and light are [r, g, b]. gam under 1 opens the shadows, gain lifts everything.
function duo(c, dark, light, { gam = 1, gain = 1 } = {}) {
  const x = c.getContext('2d'), D = x.getImageData(0, 0, c.width, c.height), p = D.data;
  for (let i = 0; i < p.length; i += 4) if (p[i + 3]) { const l = Math.min(1, Math.pow((p[i] * .3 + p[i + 1] * .59 + p[i + 2] * .11) / 255, gam) * gain); for (let j = 0; j < 3; j++) p[i + j] = dark[j] + (light[j] - dark[j]) * l }
  x.putImageData(D, 0, 0); return c;
}
// Place a canvas. clip = [x, y, w, h] on the sheet shows only that part: put the same cut-out twice to pass behind one thing and in front of another.
function put(c, { x = 0, y = 0, s = 1, rot = 0, flip = false, clip = [0, 0, sheet().clientWidth, sheet().clientHeight] } = {}) {
  const o = document.createElement('div'), d = document.createElement('div'), p = c.pad || 0, k = c.k || 1, n = cv(c.width, c.height); n.getContext('2d').drawImage(c, 0, 0); n.style = 'display:block;width:100%';
  o.style = `position:absolute;overflow:hidden;left:${clip[0]}px;top:${clip[1]}px;width:${clip[2]}px;height:${clip[3]}px`;
  d.style = `position:absolute;left:${x - p * s - clip[0]}px;top:${y - p * s - clip[1]}px;width:${c.width / k * s}px;transform:rotate(${rot}deg) scaleX(${flip ? -1 : 1})`; d.append(n); o.append(d); sheet().append(o);
}

// ---------- bending type ----------
// paint(ctx, w, h) draws flat one-colour type; map(x, y) says which flat point shows at sheet point x, y (null = nothing).
function warp(paint, map, col = '#0A0A0A', w = sheet().clientWidth, h = sheet().clientHeight, k = 3) {
  const s = cv(w * k, h * k), a = s.getContext('2d'); a.scale(k, k); paint(a, w, h); const S = a.getImageData(0, 0, s.width, s.height).data, c = tag(cv(w * k, h * k), w, h, k), x = c.getContext('2d'), D = x.createImageData(c.width, c.height), W = c.width, H = c.height;
  const at = (X, Y) => X < 0 || Y < 0 || X >= W || Y >= H ? 0 : S[(Y * W + X) * 4 + 3];
  for (let Y = 0; Y < H; Y++) for (let X = 0; X < W; X++) { const m = map((X + .5) / k, (Y + .5) / k); if (!m) continue; const u = m[0] * k - .5, v = m[1] * k - .5, i = Math.floor(u), j = Math.floor(v), f = u - i, g = v - j; D.data[(Y * W + X) * 4 + 3] = (at(i, j) * (1 - f) + at(i + 1, j) * f) * (1 - g) + (at(i, j + 1) * (1 - f) + at(i + 1, j + 1) * f) * g }
  x.putImageData(D, 0, 0); x.globalCompositeOperation = 'source-in'; x.fillStyle = col; x.fillRect(0, 0, W, H); return c;
}
// Map for warp: a ball at (cx, cy) with radius r presses into a block of type that fills top..bottom. Pass r a little larger than the ball.
function press(cx, cy, r, top, bottom) {
  const u = .88, q0 = u * r, y0 = cy + r * Math.sqrt(1 - u * u), sl = u / Math.sqrt(1 - u * u);
  return (x, y) => { const q = Math.abs(x - cx), t0 = q < q0 ? Math.max(top, cy + Math.sqrt(r * r - q * q)) : top + Math.max(0, y0 - top) * Math.exp(-(q - q0) * sl / Math.max(1, y0 - top)); if (y < t0 || y > bottom) return null; const t = (y - t0) / (bottom - t0), a = Math.min(.8, (t0 - top) / (bottom - top)); return [x, top + (bottom - top) * t * (1 + a * (1 - t))] };
}
// Type for paint(): ink fitted to a box on a canvas.
function ink(x, t, X, Y, w, h, font) { x.save(); x.font = font; const m = x.measureText(t), L = m.actualBoundingBoxLeft, A = m.actualBoundingBoxAscent; x.translate(X, Y); x.scale(w / (L + m.actualBoundingBoxRight), h / (A + m.actualBoundingBoxDescent)); x.fillText(t, L, A); x.restore() }
```
