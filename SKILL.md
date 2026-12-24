---
name: sanposter
description: Design finished posters as HTML rendered to exact-size PNG, built on one strong idea, one strong image and type that interacts with it, Neo-brutalist by default, with Swiss grid, Riso two-colour, quiet and night street as other styles, or the user's own TASTE.md. When the first round does not land, or for a cross such as brutalism x ink wash, it brainstorms new directions with the user and remixes styles. Use whenever someone wants a poster, event or product poster, public notice, flyer, key visual, vertical digital signage, story or social image, including 海報, 活動海報, 公告, 傳單, 直式看板, 限時動態 and 主視覺, even if they only describe the event and never say poster. Not for websites, app screens, slide decks, logos or multi-page print.
---

# sanposter

A poster is seen before it is read, often from across a street and for two seconds. It is not a web page: there are no sections, cards or buttons to arrange. What works is one idea that people get at a glance, carried by one image, with the words doing something to that image or the image doing something to the words.

The usual failure is a web page at poster size: flat colour blocks, a big heading, a picture built from circles and rectangles, facts in boxes. If a draft looks like that, the idea is missing. More styling will not help.

## Before starting

1. **Style.** Take the first of these that applies:
   - The user names or describes a style from the table below: read that one file.
   - Their working folder has a `TASTE.md` written for posters, with the headings Mood, Colour, Type, Image, Line and Leave out: read it. A `TASTE.md` with other headings, for example about layout, components or gradients, is for websites or apps. Do not use it and do not change it.
   - Otherwise read the `TASTE.md` next to this file, which is Neo-brutalism.

   The style decides colour, type, line and mood. The method below stays the same for any style.

   | Style | Also called | File |
   |---|---|---|
   | Swiss grid | 瑞士、國際主義、網格、極簡黑白紅 | `styles/swiss.md` |
   | Riso two-colour print | 孔版印刷、雙色、網點、復古印刷 | `styles/riso.md` |
   | Quiet | 留白、日系、安靜、極簡 | `styles/quiet.md` |
   | Night street | 電影感、夜景、霓虹、滿版照片 | `styles/night.md` |

   One style to a sheet in round 1. If the default clearly works against the occasion, for example a memorial, say so in one sentence and name the style that fits.
2. **Brief.** Settle these from what the user already said:
   - who sees it, where, from how far, for how long
   - the one thing they should feel or do
   - facts that must be on it (name, date, place, price, contact)
   - size and file, and whether it is for a screen or for print
   - photos, logo or colours the user already has

   Ask only when a missing answer would make you invent a fact or pick the wrong size, and ask everything in one message. Otherwise choose, say what you assumed, and go on. Never make up a date, price, address, sponsor or quote for a real event.

   Check now that the facts agree with each other, above all date and weekday. If they do not, say it at the top of your message and make the poster with the version that fits most of the facts.

Work in `sanposter-output/<short-name>/` in the user's folder, unless they name another place.

## Two rounds

**Round 1** is one finished poster in one style, Neo-brutalism unless the user named another. Once the brief is settled, work through the method below without stopping to ask, then hand over. Do not mix styles here to look more creative: a clear poster gives the user something real to react to.

**Round 2** starts only when the user is not satisfied with round 1 as a whole ("ugly", "boring", "not it"). Read `references/remix.md`: name what is wrong, brainstorm, show three sketches, and wait for the user's choice before finishing anything. Crossing styles belongs here. A small correction is not round 2, just make it.

A user who asks for a cross in the first message, such as 「brutalism x 水墨」, starts in round 2.

## Method

### 1. Write the idea in one sentence

Read `references/idea.md`. Fill in: **[image] [does something to] [word]**. For example: a pigeon leans over a wall and pecks the word 餵. If the verb is "sits next to" or "is behind", there is no idea yet. Write at least five sentences into `notes.md` in the working folder, then keep the three that differ most.

### 2. Find the one image

Read `references/image.md`. Look at real candidates before drawing any layout, because the photo's pose and light decide the composition. Compare the pixels of the part you will use with the size it fills on the sheet. A soft photo or a ragged edge ruins a poster that is otherwise good.

A poster made only of type is a fair choice when the word itself can become the picture.

### 3. Draft three compositions

Different means a different structure: another hero, another crop, another direction of reading, another event between image and type. The same layout in three colours counts as one draft. Keep them rough, with real words and the real photo, and about equal in care.

With Chinese text, read `references/chinese-type.md` before the first draft. `references/kit.md` has tested code for ink-exact type, missing-character warnings, cut-outs, contours and bent type. `references/render.md` has the render command and the contact sheet. Put the three next to each other at normal size and at 120 px wide, look, and choose. Say in one or two sentences why the winner won.

Choose yourself and go on, unless the user asked to pick. Show the other drafts at the end.

### 4. Finish the best one

- **Colour structure.** Before polishing, try four to six ways to divide the chosen draft into flood colour, black and photo, next to each other at small size. This is cheap, and it often improves a poster more than anything after it. A border between two colours can become part of the idea: a wall, a waterline, a horizon.
- **Size and distance.** Read `references/formats.md` for reading distance, safe areas on vertical screens and stories, and what this method cannot do for print.
- Remove anything that carries neither the idea nor a needed fact.
- Then spend the time on edges, spacing and the exact point where image and type touch. That point is where people look.

### 5. Check the render, not the code

Render at final size and go through the checklist in `references/render.md`: thumbnail, 100% edges, every character against the brief, safe areas, greyscale. Look at the picture with your own eyes each time. Fix and render again until nothing on the list is open.

## Hand over

- the PNG at exact size, and the HTML with its `kit.js`
- a contact sheet: the finished poster first, then all three drafts
- `SOURCES.md`: page, author and licence for every photo and font
- in the message: the idea in one sentence, what was assumed, and what is not verified. For print, say plainly that the file is RGB and has to be converted by the printer or a designer.
- one question: does it hold, or shall we brainstorm a second round?

Feedback on a poster is often short, such as "ugly" or "rough". Find which layer it is about before changing things: idea, composition, image quality or type. Rough usually means image edges or a soft photo. Ugly usually means the idea or the composition, and new colours will not fix that.

## Files

| File | Read it when |
|---|---|
| `TASTE.md` | the user named no style and has no poster `TASTE.md` of their own |
| `styles/*.md` | the user chose that style: read only that one. Some bring extra code to put after `kit.js` |
| `references/remix.md` | round 2: the user is not satisfied, or asked for two styles crossed. Has code to lift real ink off a scan |
| `references/idea.md` | step 1 and step 3 |
| `references/image.md` | step 2 |
| `references/kit.md` | step 3, before writing HTML |
| `references/chinese-type.md` | step 3, when the poster has Chinese on it |
| `references/formats.md` | step 4, or earlier when the size is not given |
| `references/render.md` | step 3 and step 5 |
