# The image

## Where it comes from, in this order

1. The user's own photo.
2. A licence-free photo from a library.
3. A generated image, if a generator is available. Tell the user it is generated, and check hands, lettering and logic.
4. Type as the image.

Do not build the hero from circles, rectangles and CSS shapes. It turns into clip art at poster size.

**Libraries.** On Unsplash, filter for the free licence, because Unsplash+ photos have different terms. The [Unsplash licence](https://unsplash.com/license) allows commercial use and does not require credit. It does not allow selling the photo without significant changes. It says nothing about people, brands or artworks shown in the photo, so avoid visible logos, and be careful with a recognisable person next to a claim or a sensitive subject. For any other library, read its licence page and note the date.

Link to the photo's remote address in the HTML. Ask before you download files to the user's machine. Write page, author, licence and date into `SOURCES.md` as you go, because finding them again later takes much longer.

## Searching

Use a browser for the search pages, because libraries often refuse command line requests. Search in English with the pose, not only the subject: "swimmer butterfly front", not "pool". Two or three searches per draft are enough, and drafts with different heroes need different photos. Note the photo page of each candidate, then build a small HTML page with the remote images at about 400 px wide and render it.

**Read the photo page before you spend time on a photo.** The caption shows what the picture does not: a historic person, a real athlete, a child, another place. Do not use children or named people for a notice or an advertisement. If an adult can be recognised, prefer a crop or an angle that hides the face. Otherwise tell the user that the licence does not cover the person's consent.

## Choosing

Collect 8 to 20 candidates and look at them side by side in one contact sheet. Judge each with the idea sentence in mind:

- **Pose.** The subject should already do the thing. A bird with its head down can peck. A bird looking up has to be faked.
- **Outline.** Is the silhouette alone recognisable? Fill it with black in your head.
- **Light.** One clear direction and real contrast. Flat light looks like a catalogue.
- **Background.** Plain, or clearly different from the subject's edge.
- **Pixels.** Look at the exact part you will use at 100%. This also shows whether the photo is really a 3D render: flat facets, no dust, no scratches. Take a real one.

`needed px = size of the part on the sheet x render scale`

If the photo has fewer pixels than that in the part you use, or shows grain, blur or compression at 100%, take another photo. Do this before layout. Sharpening does not repair it. On Unsplash, always write `?w=3000&q=90&fm=jpg&fit=max`. Without `fit=max` the server enlarges a small original to any width you ask for, and you get a soft picture with a large pixel count. Opening the same address with `?fm=json` shows the real `PixelWidth`.

## Cutting out

A cut-out is what people see from close up, and it is the first thing that looks cheap.

**Trace it** (best for almost everything):

1. Render `grid(url, W, H)` from the kit. Pick W and H in the photo's proportion, about 2000 on the long side.
2. Read points off the picture. Use 30 to 60 points, closer together on tight curves, and stay a few units inside the subject so no background shows.
3. Zoom into the important part with the `part` argument: beak, hand, handle.
4. `smooth(points)` gives the path. Use the same path for `cut()` and `line()`, so photo and contour cannot drift apart.
5. For round or simple objects write the path as an ellipse or a few arcs. It is cleaner than any trace.

**`autoCut()`** is for a photo on a plain studio background. Look at the edge at 100%. If it wobbles, raise `blur`, or trace instead. Colour keying a whole subject on a busy background leaves ragged edges every time.

**`holes()`** opens gaps you can see through, such as a fan grille or bicycle spokes, so the flood colour shows. Without it, old background sits inside the object and looks like dirt.

**Contour.** A heavy line around the cut-out separates it from the flood and hides tiny edge faults. Black on a colour, white or a colour on black. Where the subject crosses from one to the other, switch the line at the border: put the cut-out twice with different `clip` areas.

**Water, hair, smoke, fur against the light.** Do not trace these, and do not put a heavy line around them: the line turns lumpy. Choose a photo where the loose part lies on a dark or plain ground, keep that part over the same tone in the poster, and thin the background with `fade()`. Trace only the solid body.

## Colour

Raise contrast a little and saturation a little with `grade()`. Stop before skin, fur or feathers turn plastic. Give the subject a colour that does not appear in the flood.
