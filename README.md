<!-- i18n: the language bar, made by ps2-pillars tools/readme-i18n -->
<p align="center">
  <b>English</b> |
  <a href="README.es.md">Español</a> |
  <a href="README.pt-BR.md">Português (Brasil)</a> |
  <a href="README.pt.md">Português</a> |
  <a href="README.fr.md">Français</a> |
  <a href="README.de.md">Deutsch</a> |
  <a href="README.it.md">Italiano</a> |
  <a href="README.nl.md">Nederlands</a> |
  <a href="README.da.md">Dansk</a> |
  <a href="README.sv.md">Svenska</a> |
  <a href="README.pl.md">Polski</a> |
  <a href="README.cs.md">Čeština</a> |
  <a href="README.hr.md">Hrvatski</a> |
  <a href="README.sr.md">Srpski</a> |
  <a href="README.bg.md">Български</a> |
  <a href="README.ru.md">Русский</a> |
  <a href="README.el.md">Ελληνικά</a> |
  <a href="README.hu.md">Magyar</a> |
  <a href="README.ro.md">Română</a> |
  <a href="README.gl.md">Galego</a> |
  <a href="README.sq.md">Shqip</a> |
  <a href="README.tr.md">Türkçe</a> |
  <a href="README.ar.md">العربية</a> |
  <a href="README.fa.md">فارسی</a> |
  <a href="README.ja.md">日本語</a> |
  <a href="README.ko.md">한국어</a> |
  <a href="README.zh-CN.md">简体中文</a> |
  <a href="README.zh-TW.md">繁體中文</a> |
  <a href="README.vi.md">Tiếng Việt</a> |
  <a href="README.lo.md">ລາວ</a> |
  <a href="README.id.md">Bahasa Indonesia</a> |
  <a href="README.fil.md">Filipino</a> |
  <a href="README.ceb.md">Cebuano</a>
</p>
<!-- /i18n -->

<p align="center"><sub><b>RIPPS2</b> <a href="https://akilluminati47.github.io/RIPPS2/">site</a> &middot; <a href="https://github.com/akilluminati47/RIPPS2">repo</a> &middot; <a href="https://github.com/akilluminati47/RIPPS2/releases/latest/download/RIPPS2.elf">download</a> &middot; <a href="https://www.psx-place.com/threads/ripps2-a-ps2-front-end-in-one-elf-launch-disc-storage-memory-files.51316/">psx-place</a><br><b>BIBLE</b> <a href="https://akilluminati47.github.io/BIBLE/">site</a> &middot; <a href="https://github.com/akilluminati47/BIBLE">repo</a> &middot; <a href="https://github.com/akilluminati47/BIBLE/releases/latest">download</a> &middot; <a href="https://www.psx-place.com/threads/bible.51524/">psx-place</a><br><b>RIPPCSX2</b> <a href="https://akilluminati47.github.io/RIPPCSX2/">site</a> &middot; <a href="https://github.com/akilluminati47/RIPPCSX2">repo</a> &middot; <a href="https://github.com/akilluminati47/RIPPCSX2/releases/latest">download</a> &middot; <a href="https://www.psx-place.com/threads/rippcsx2.51549/">psx-place</a><br><a href="https://github.com/akilluminati47/RIPPS2-themes">Themes</a> &middot; <a href="https://github.com/akilluminati47/RIPPS2-fonts">Fonts</a> &middot; <a href="https://discord.gg/Z7m9u5kby">Discord</a> &middot; <a href="https://github.com/akilluminati47/RIPPS2/tree/main/tools/media-studio">Media</a></sub></p>

![RIPPS2 Sleek](docs/logo.png)

# RIPPS2 Sleek

[![License OFL](https://img.shields.io/badge/license-OFL--1.1-orange?style=flat-square)](LICENSE-OFL)
[![License MIT](https://img.shields.io/badge/tools-MIT-green?style=flat-square)](LICENSE-MIT)
[![Releases](https://img.shields.io/github/v/release/akilluminati47/RIPPS2-fonts?style=flat-square)](https://github.com/akilluminati47/RIPPS2-fonts/releases)
[![RIPPS2](https://img.shields.io/badge/made_for-RIPPS2-3c6ef0?style=flat-square)](https://github.com/akilluminati47/RIPPS2)

The typeface drawn for [RIPPS2](https://github.com/akilluminati47/RIPPS2), the PS2 front end: its menus, button
hints, settings, the view word that names each list, and every theme that wants to look like it belongs.

The letters take the PS2 logo's lettering as their model: one thin, even stroke, square corners, letters built
from horizontal and vertical bars on a grid, and the logo's own open forms (the P with no stem above its bowl,
the zigzag 2). They are narrow, so a full row of button hints fits a 640-pixel screen.

| Cut | Weight | Case | In RIPPS2 |
|---|---|---|---|
| **Regular** | thin stroke | capitals (lowercase draws as capitals) | hints, menus, settings, the source name |
| **Bold** | heavy stroke | capitals | labels beside big glyphs, the view word, the release line |
| **Bold Case** | heavy stroke | a true lowercase | typed text, the on-screen keyboard, descriptions |

## Preview

### Regular

![Regular](docs/preview-regular.png)

### Bold

![Bold](docs/preview-bold.png)

### Bold Case

![Bold Case](docs/preview-boldcase.png)

## Character set

Basic Latin, Latin-1 and Latin Extended-A/B: 337 code points in every cut. Accented letters draw as their
base letter for now. The full list: [docs/charset.md](docs/charset.md).

## Download

From [Releases](https://github.com/akilluminati47/RIPPS2-fonts/releases), or straight from this repo:

| Format | Files |
|---|---|
| TTF | [fonts/ttf](fonts/ttf): `RIPPS2Sleek-Regular.ttf`, `RIPPS2Sleek-Bold.ttf`, `RIPPS2Sleek-BoldCase.ttf` |
| WOFF2 (web) | [fonts/woff2](fonts/woff2): the same three |

## Use

**In a RIPPS2 theme** the fonts are already inside `RIPPS2.elf`; name them and ship nothing:

```
default_font=builtin:ripps2sleek       # Regular
font3=builtin:ripps2sleekbold          # Bold
font1=builtin:ripps2sleekcase          # Bold Case
```

[RIPgrid](https://github.com/akilluminati47/RIPPS2-themes) is set entirely in them. Any other OPL-family
theme can use the TTFs from its own folder like any font.

**On the web:**

```css
@font-face { font-family: "RIPPS2 Sleek"; font-weight: 400; src: url("RIPPS2Sleek-Regular.woff2") format("woff2"); }
@font-face { font-family: "RIPPS2 Sleek"; font-weight: 700; src: url("RIPPS2Sleek-Bold.woff2") format("woff2"); }
@font-face { font-family: "RIPPS2 Sleek Case"; font-weight: 700; src: url("RIPPS2Sleek-BoldCase.woff2") format("woff2"); }
```

**On a PC:** install the TTFs as usual. Regular and Bold are one family, *RIPPS2 Sleek*; Bold Case is its own
family, *RIPPS2 Sleek Case* (Bold), so the two never collide.

## Build

Every glyph is a set of polylines on a grid six units tall (the cap height); each one is stroked and the
strokes unioned into a single clean outline. The drawing lives in [tools/make_sleek_font.py](tools/make_sleek_font.py)
(the same file RIPPS2 builds its copies from); [tools/build.py](tools/build.py) makes everything here from it,
and gives the fonts the names and weights desktop apps and browsers read (RIPPS2 itself reads only the outlines).

```
pip install -r requirements.txt
python tools/build.py
```

## Istok Web, for the RiptOPL themes

RIPPS2-themes ships RiptOPL's built-in looks (IncebtIon, Korium, PSBBN Flow, Coverflow, Grid) as theme folders. RiptOPL
draws them in a commercial face that cannot be shared, so those folders carry **Istok Web** instead: a free humanist sans
with Latin, Greek and Cyrillic, close in shape and spacing and easy to read at the PS2's 17 px menu size.

| File | Use |
|---|---|
| [fonts/istok-web/IstokWeb-Regular.ttf](fonts/istok-web/IstokWeb-Regular.ttf) | `default_font` in those themes (17 px) |
| [fonts/istok-web/IstokWeb-Bold.ttf](fonts/istok-web/IstokWeb-Bold.ttf) | a bold slot, for a theme that wants one |

Istok Web is Andrey V. Panov's, under the SIL Open Font License 1.1 ([fonts/istok-web/OFL.txt](fonts/istok-web/OFL.txt));
its Reserved Font Name is Istok. It is shipped unchanged.

## Licence

- The fonts: [SIL Open Font License 1.1](LICENSE-OFL). Use them, bundle them, change them; a changed font
  takes a new name.
- The tools: [MIT](LICENSE-MIT).

Not here: Planet N Compact, RIPPS2's main text face, is [Iconian Fonts'](https://www.iconian.com) and stays
theirs; RIPPS2 One, a one-glyph patch for its 1, belongs with it.

<p align="center"><sub><b>RIPPS2</b> <a href="https://akilluminati47.github.io/RIPPS2/">site</a> &middot; <a href="https://github.com/akilluminati47/RIPPS2">repo</a> &middot; <a href="https://github.com/akilluminati47/RIPPS2/releases/latest/download/RIPPS2.elf">download</a> &middot; <a href="https://www.psx-place.com/threads/ripps2-a-ps2-front-end-in-one-elf-launch-disc-storage-memory-files.51316/">psx-place</a><br><b>BIBLE</b> <a href="https://akilluminati47.github.io/BIBLE/">site</a> &middot; <a href="https://github.com/akilluminati47/BIBLE">repo</a> &middot; <a href="https://github.com/akilluminati47/BIBLE/releases/latest">download</a> &middot; <a href="https://www.psx-place.com/threads/bible.51524/">psx-place</a><br><b>RIPPCSX2</b> <a href="https://akilluminati47.github.io/RIPPCSX2/">site</a> &middot; <a href="https://github.com/akilluminati47/RIPPCSX2">repo</a> &middot; <a href="https://github.com/akilluminati47/RIPPCSX2/releases/latest">download</a> &middot; <a href="https://www.psx-place.com/threads/rippcsx2.51549/">psx-place</a><br><a href="https://github.com/akilluminati47/RIPPS2-themes">Themes</a> &middot; <a href="https://github.com/akilluminati47/RIPPS2-fonts">Fonts</a> &middot; <a href="https://discord.gg/Z7m9u5kby">Discord</a> &middot; <a href="https://github.com/akilluminati47/RIPPS2/tree/main/tools/media-studio">Media</a></sub></p>
