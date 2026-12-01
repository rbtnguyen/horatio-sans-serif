<p align="center">
  <img src="documentation/hero.jpg" alt="Nine index cards pinned to cork, lettered in Horatio Sans Serif: DEC 5, DEC 12, DEC 19 / HORATIO, SANS, SERIF / LORNE, IPSUM, DOLOR">
</p>

# Horatio Sans Serif

The handwriting on SNL's corkboard, as a font.

**[See it set →](https://snl.rbtnguyen.com/font/)** · **[Make your own cards →](https://snl.rbtnguyen.com/)**

When SNL announces a host, they [post a photo](https://x.com/nbcsnl/status/2124971266226421901) of index cards pinned to a corkboard: the date, the host and the musical guest, in black marker. I pulled the letters out of those posts and tried to make them into a font as true to the handwriting as I could. Now you can [make your own](https://snl.rbtnguyen.com/).

## Download

|                                                       |                                                              |
| ----------------------------------------------------- | ------------------------------------------------------------ |
| `fonts/HoratioSansSerif-Regular.ttf`, `-Bold.ttf`     | Install these on your computer                               |
| `fonts/HoratioSansSerif-Regular.woff2`, `-Bold.woff2` | For the web                                                  |
| `fonts/HoratioSansSerif-*-kerning.json`               | The kerning as plain data, for setting letters one at a time |

Or grab the zip from the latest [release](../../releases).

## Web

```sh
npm install horatio-sans-serif
```

```js
import "horatio-sans-serif";
```

```css
.card {
  font-family: "Horatio Sans Serif", sans-serif;
  font-synthesis: none;
} /* the Bold is real, don't let the browser fake one */
```

Or self-host from `fonts/`:

```css
@font-face {
  font-family: "Horatio Sans Serif";
  src: url("HoratioSansSerif-Regular.woff2") format("woff2");
  font-weight: 400;
  font-display: swap;
}
@font-face {
  font-family: "Horatio Sans Serif";
  src: url("HoratioSansSerif-Bold.woff2") format("woff2");
  font-weight: 700;
  font-display: swap;
}
```

The Bold is the same letters with a fatter marker. The real cards never use it, but it's there (though it doesn’t look great IMO, maybe that I’ll try to fix that later).

## OpenType features

<p align="center">
  <img src="documentation/three-drawings.png" alt="R, A and E in each of their three drawings, and HARRY GEESE typed normally">
</p>

| Feature | What it does                                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------------------------- |
| `calt`  | Cycles each letter through its three drawings, so HARRY gets two different Rs. Also does the tuck (below). On by default. |
| `ss01`  | Every letter in its second drawing. Turn `calt` off with it.                                                              |
| `ss02`  | Every letter in its third drawing. Turn `calt` off with it.                                                               |
| `liga`  | The tuck again, so it still works with `calt` off.                                                                        |
| `kern`  | About 1,300 kerning pairs, set tight like the cards.                                                                      |

Lowercase keys type the second drawing of each capital, for apps that hide OpenType features (most of them).

```css
.take-2 {
  font-feature-settings:
    "calt" 0,
    "ss01" 1;
}
.take-3 {
  font-feature-settings:
    "calt" 0,
    "ss02" 1;
}
```

### Under the T

<p align="center">
  <img src="documentation/tuck.png" alt="TIMOTHÉE MATT twice: full height on the left, with the letters after each T tucked under its arm on the right">
</p>

Whoever writes the cards tucks the letter after a T under its arm: TH, TT, TY, all of them. So every plain letter has a shorter `.tuck` drawing that slides in after a T, kerned against each T drawing. It chains, so MATT and NAVARRETTE come out right. Accented letters stay full height because the accent needs the room.

## Glyphs

268 of them: A–Z and 0–9 in three drawings each, a `.tuck` drawing of every letter, 44 accented capitals, `$`, `&` and punctuation.

<p align="center">
  <img src="documentation/charset.png" width="420" alt="The character set: A to Z, 0 to 9, punctuation and accented capitals">
</p>

Q, the punctuation and most of the accent marks are drawn to match, since the posts never had them. U, V, W, X and Z only showed up once or twice, so some of their drawings are close cousins.

## How it's made

<p align="center">
  <img src="documentation/journey.png" alt="TIMOTHÉE CHALAMET in four versions of the font: v0.1, v0.2, v0.4 and 1.0">
</p>

I cut about 500 letters out of the posts, picked three drawings of each, traced their outlines, and evened them out to one height and one stroke width. Then came spacing, a Bold, smoothing the edges, and the tuck.

## Name

I wish I could take credit for the name but I actually already saw it mentioned [on Reddit](https://www.reddit.com/r/LiveFromNewYork/comments/bm3es3/anybody_want_to_test_out_this_font_i_made/emusz2k/) and it made me laugh. So that's the name. Until 1.0 it was called Cue Card, which doesn't really make sense since they're note cards so I changed it.

## License

SIL Open Font License 1.1. See [OFL.txt](OFL.txt). Use it for anything, just don't sell the font on its own.

Horatio Sans Serif is an independent fan project. It isn't affiliated with or endorsed by NBC or Saturday Night Live.
