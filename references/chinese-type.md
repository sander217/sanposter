# Traditional Chinese display type

## Fonts

All on Google Fonts, tested on 2026-12-23. Check the licence on each font page.

| Font | Character | Watch out |
|---|---|---|
| Noto Sans TC 900 | neutral, very heavy, complete | the safe choice; plain on its own |
| Chiron Hei HK 900 | close to Noto, Hong Kong forms | some characters differ from Taiwan forms |
| Chiron GoRound TC 900 | rounded, friendly, still heavy | can turn cute |
| Dela Gothic One, weight 400 | extremely heavy and wide | only has weight 400, and at 900 the browser smears it into a blob. A Japanese font: characters such as 餵 are missing and some forms follow Japan |
| Noto Serif TC 900 | sharp contrast, formal | thin strokes vanish at a distance |
| WDXL Lubrifont TC | narrow, angular | one weight, lighter than the others |

Latin to go with them: Archivo at weight 900 (its width axis runs from 62 to 125), or any plain grotesque of the same darkness.

**Test every character.** When a font lacks one, the browser draws it in a thin system face and says nothing. `fonts()` in the kit compares each character with the system faces and puts a pink FIX banner on the sheet. It also reports a weight the font does not have. Give it the full text, punctuation included. If one character of the headline is missing, change the font for the whole headline, never for that one character.

**Check the forms.** Set `lang="zh-Hant"`. Fonts made for Japan or mainland China draw some characters differently, and local readers notice.

## Weight and size

- From a distance only the heaviest weights hold: 900 for the headline, 700 to 900 for facts.
- Dense characters fill in first. Judge the size on the densest character in the text (壞, 轉, 餵), not on 一 or 不.
- Set the headline by its ink, not by its font size. `fit()` puts the visible strokes exactly into a box, so edges line up with the rest.
- Stretching: heavy faces take being made up to about half again as tall or as wide. Beyond that, horizontal and vertical strokes differ too much, unless the distortion is the idea.
- Tighten a headline until the characters nearly touch. Leave facts at normal spacing.

## Lines

- Break by meaning. Keep names, dates, numbers with units, and words such as 免費 or 報名 together: 帶一件壞掉的 / 東西來 is wrong, 帶一件 / 壞掉的東西來 is right.
- No single character alone on the last line.
- A line never starts with ，。、：；！？」』） and never ends with 「『（.
- No full stop after a headline. In running sentences, use full-width punctuation.

## Punctuation

- In Taiwan and Hong Kong the comma and full stop sit in the middle of the character space, not at the lower left ([W3C, Chinese layout, a draft note](https://www.w3.org/TR/clreq/)). Check the render: a low-left comma means that a mainland or Japanese font is in use.
- Full-width punctuation leaves a hole in a large headline. Leave it out, or replace it with a line break.
- Quotes are 「」, inside them 『』. A dash (U+2E3A) and an ellipsis (……) each take two character spaces and may not be split across two lines.
- Do not put half-width , . ! into Chinese text. Times, prices and Latin phrases keep theirs.

## Chinese with Latin and numbers

- Leave a small gap between Chinese and Latin or digits, up to a quarter of a character. `row()` in the kit does this, and sets Latin in its own font.
- Latin looks smaller beside Chinese, so its capitals should reach about the height of the characters. `row()` does this too.
- Give all lines of facts one or two sizes. With `fit()` alone every line gets its own size from its length, and the block looks random. Use `row()` with the same `size`.
- Numbers are often the strongest shapes: 3.20 or NT$45 can be large.

## Vertical setting

- Columns run from right to left.
- For a short headline, place the characters one by one with `fit()` in equal boxes. It is the most exact way.
- For longer text, use CSS: `writing-mode: vertical-rl; text-orientation: mixed`.
- Two-digit and three-digit numbers stand upright in one character space: `text-combine-upright: all` on a span. Single letters and short acronyms stand upright too. Longer Latin turns 90 degrees.
- Punctuation changes shape and position in vertical text, and 「」 turns. Use the CSS method when there is punctuation, not `fit()`.
