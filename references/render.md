# Render and check

## Render

Use Chrome's headless mode. The browser pane of an agent shows a scaled view and does not give exact pixels.

```sh
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"   # Linux: google-chrome or chromium
W=1080; H=1350; SCALE=1
"$CHROME" --headless=new --hide-scrollbars --no-first-run --disable-gpu \
  --user-data-dir="$PWD/.chrome" --window-size=$W,$((H+200)) \
  --force-device-scale-factor=$SCALE --virtual-time-budget=15000 \
  --screenshot="$PWD/raw.png" "file://$PWD/poster.html"
python3 crop.py raw.png poster.png $((H*SCALE))
```

- The window is 200 px taller on purpose. Current headless Chrome paints less than the window size and leaves the bottom blank.
- Give each render its own `--user-data-dir` if you run several at once. Delete the folder afterwards.
- Photos from the user's disk need the extra flag `--allow-file-access-from-files`, or the kit cannot read their pixels. Use it only for that render, and refer to the photo by a relative path.
- If the photo or font is missing in the picture, raise the time budget first.

`crop.py` keeps the top rows of the PNG and needs only Python:

```python
import sys, struct, zlib
src, out, keep = sys.argv[1], sys.argv[2], int(sys.argv[3])
b = open(src, 'rb').read(); i = 8; parts = []; data = b''
while i < len(b):
    n, = struct.unpack('>I', b[i:i+4]); t = b[i+4:i+8]; d = b[i+8:i+8+n]; i += 12 + n
    if t == b'IDAT': data += d
    else: parts.append((t, d))
w, h, depth, kind = struct.unpack('>IIBB', parts[0][1][:10])
row = 1 + w * {0: 1, 2: 3, 4: 2, 6: 4}[kind] * depth // 8
assert keep <= h, 'render is shorter than the poster'
parts[0] = (b'IHDR', struct.pack('>II', w, keep) + parts[0][1][8:])
parts.insert(-1, (b'IDAT', zlib.compress(zlib.decompress(data)[:row * keep], 9)))
with open(out, 'wb') as f:
    f.write(b[:8])
    for t, d in parts: f.write(struct.pack('>I', len(d)) + t + d + struct.pack('>I', zlib.crc32(t + d)))
print(w, 'x', keep)
```

## Contact sheet

Compare drafts, and check the final, on one page. Render it the same way. Three vertical drafts at 1000 px high need a window of about 2100 x 1040; three portrait drafts about 2800 x 1040.

```html
<body style="margin:20px;background:#777;display:flex;gap:20px;align-items:flex-start">
<img src="a.png" height="1000"><img src="b.png" height="1000"><img src="c.png" height="1000">
<div><img src="a.png" width="120"><br><br><img src="b.png" width="120"><br><br><img src="c.png" width="120"></div>
<div style="filter:grayscale(1)"><img src="a.png" width="120"><br><br><img src="b.png" width="120"><br><br><img src="c.png" width="120"></div>
```

For the 100% check, show parts of the PNG at full size with `width:600px;height:600px;background:url(poster.png) -400px -900px`.

## Checklist

Open the PNG for every line. Reading the HTML does not count.

1. **120 px wide:** the idea and the headline still come across.
2. **Greyscale:** image and headline separate from the background by lightness, not only by hue.
3. **100% edges:** contour smooth, no pale rim, no leftover background, no specks in the gaps, no steps in bent type. Look at the whole outline, not at one spot.
4. **The contact point:** image and word clearly touch, overlap or press. Almost touching looks like a mistake.
5. **Characters:** read the poster aloud against the brief, one character at a time. No FIX banner, no thin stranger among the heavy ones, commas in the middle.
6. **Facts:** date matches the weekday, time, place, price and contact are complete, nothing invented.
7. **Distance:** the smallest needed text reaches the size from `formats.md`.
8. **Safe areas:** draw them once, look, remove them.
9. **Edges of the sheet:** full bleed on all four sides, no blank strip at the bottom, exact pixel size.
10. **Take one thing away:** find the weakest element and hide it. If nothing is lost, leave it out.
11. **Sources:** every photo and font is in `SOURCES.md`. A recognisable person is named to the user as an open point.

If the user calls the result rough, start at line 3. If they call it boring or ugly, go back to the sentence in `idea.md`.
