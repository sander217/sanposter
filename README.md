# sanposter

A skill that makes an AI agent design posters instead of web pages at poster size. One idea, one strong image, type that does something to it. The default style is Neo-brutalism. Four other styles are included, and you can write your own.

<p>
<img src="docs/pigeon.jpg" width="32.8%" alt="Public notice: a pigeon leans over a black wall and pecks the character for feed">
<img src="docs/repair.jpg" width="26.1%" alt="Repair day: a cracked poster with a cracked fan, held together by yellow tape">
<img src="docs/lemon.jpg" width="37.1%" alt="Lemon soda: a lemon slice sinks into four rows of type">
</p>

*Made with this method. The subjects, places, dates and prices are invented.*

## What you get

- a finished poster as PNG at exact size, plus the HTML behind it
- three compositions compared before one is finished
- a second round with new directions when the first one does not land
- proper Traditional Chinese display type: fonts tested character by character, line breaks, vertical setting, punctuation
- safe areas for stories and vertical screens, type sizes worked out from reading distance
- a list of every photo and font with its licence

## Install

Clone or copy this repository, as a folder named `sanposter`, into your agent's skills folder. For Claude Code that is `~/.claude/skills/sanposter`. Then ask:

> 幫我做一張海報：社區二手書市集，5 月 9 日週日下午 2 點到 6 點，中正公園，免費入場，IG 直式

The agent needs to run a Chromium browser from the command line and to open image files. Python 3 is used once, to crop the picture.

## Change the style

Name a style in your request, for example "in the Riso style" or 「用留白風格」. The same invented event in all four:

<img src="docs/styles.jpg" width="96%" alt="Four posters for a rainy day cinema: Swiss grid, Riso two-colour print, quiet, night street">

| Style | Good for |
|---|---|
| Neo-brutalism, the default: [TASTE.md](TASTE.md) | notices, sales, events that want attention |
| [Swiss grid](styles/swiss.md) | design, architecture, lectures, institutions |
| [Riso two-colour print](styles/riso.md) | markets, music, zines, workshops |
| [Quiet](styles/quiet.md) | exhibitions, books, theatre, calm occasions |
| [Night street](styles/night.md) | film, concerts, bars, late events |

For your own style, put a `TASTE.md` in your working folder, with the same headings as [TASTE.md](TASTE.md). A style you name in the request still comes first. The method stays, the look changes.

## Two rounds

The first round is one finished poster in one style. If it does not land, say so: the second round starts with a brainstorm, shows you three sketches, and waits for your choice. Only then are styles crossed, with real material instead of effects. You can also ask for a cross directly, for example 「brutalism x 水墨」. How it works: [remix.md](references/remix.md).

<img src="docs/rounds.jpg" width="96%" alt="Two posters for the same invented aquarium night. Round 1: a wall of staring goldfish, one is missing, and the gap says you. Round 2: a real ink painting of a carp printed over a giant red character for look, with its eye in the opening of the character">

*Left: round 1, Neo-brutalism. Right: round 2, Neo-brutalism x ink wash.*

## Limits

- Files are RGB. For offset printing, a printer or designer has to convert and proof them. See [formats.md](references/formats.md).
- Fonts and photos load from the internet while rendering.
- Photo licences do not cover people or trademarks shown in a photo. Check before you publish.
- Results depend on the model and on the photos available. Look at the poster before you use it.

## 繁體中文

這個技能讓 AI agent 真的做海報，而不是把網頁放大。每張海報只講一個點子，用一張有力的圖，讓字和圖互相作用。預設風格是 Neo-brutalism，另外有 Swiss 網格、Riso 雙色、留白、夜景四種，說出名字就能換。第一輪先交一張完成的海報，不滿意再進第二輪：先一起發想三個方向，你選了之後才做風格混搭，例如「brutalism x 水墨」。也可以在工作資料夾放一份自己的 `TASTE.md`。

會拿到：精確尺寸的 PNG、可以再修改的 HTML、三種構圖的比較，以及照片和字型的授權清單。檔案是 RGB，要送印刷廠的話，需要由印刷廠或設計師轉檔打樣。

## Photo credits

Altered photos from Unsplash, under the [Unsplash licence](https://unsplash.com/license): [pigeon](https://unsplash.com/photos/white-and-purple-bird-in-close-up-photography-axdNdE_5Ztc) by @sneha_snaps, [fan](https://unsplash.com/photos/a-round-black-object-with-a-round-top-RNQA0_f1ASI) by @arianzesan, [lemon](https://unsplash.com/photos/sliced-orange-fruit-on-white-background-G693X4i3F2I) by @mockupgraphics.

Style samples: [man with umbrella](https://unsplash.com/photos/person-holding-black-umbrella-V0cxpREVeG0) by @krrishabh, [umbrella from below](https://unsplash.com/photos/yellow-umbrella-RnLqehREQr8) by @katherine1690, [white umbrella](https://unsplash.com/photos/a-lone-white-umbrella-standing-in-the-middle-of-a-field-uz3qvT9KeHo) by @freys, [night street](https://unsplash.com/photos/man-crossing-road-with-umbrella-tbS9zHMvyus) by @leronep.

Two rounds: [goldfish](https://unsplash.com/photos/gold-fish-7K3VasWk47Q) by @kyawthutun, altered. Attributed to Nagasawa Rosetsu, [Carp](https://www.metmuseum.org/art/collection/search/55385), The Metropolitan Museum of Art, public domain, altered.

## Licence

[MIT](LICENSE) for the skill files. The example pictures in `docs/` contain altered Unsplash photos, so the Unsplash licence also applies to them.
