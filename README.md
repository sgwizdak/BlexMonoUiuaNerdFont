# BlexMono Uiua Nerd Font

I'm a fan of Uiua and BlexMono Nerd Font. I didn't want to change the font in my terminal away from BlexMono. 
So I used Claude Opus 5.6 to generate this package. The glyphs are based on what's available in the 0.19.1
Uiua release. 

[BlexMono Nerd Font](https://www.nerdfonts.com/font-downloads) (IBM Plex Mono with Nerd Font icons), extended
with the full glyph set of the [Uiua](https://www.uiua.org) array programming language.

```
Avg ← ÷⊃⧻/+        ⊜□⊸≠@    ⍥⟜⊂    ⍜⊙⋅∘    ⊞⍉⍣
```

All 120 Uiua primitives, plus APL, math operators, arrows, geometric shapes, Greek and double-struck letters,
drawn to match IBM Plex Mono's size, stroke weight and italic angle in every style. Plex's own characters
and all Nerd Font icons are unchanged.

## Fonts

| Folder | Family name | Use |
|---|---|---|
| `fonts/mono/` | **BlexMono Uiua Nerd Font Mono** | Strictly monospaced. Best for terminals and editors. |
| `fonts/nerd-font/` | **BlexMono Uiua Nerd Font** | Nerd Font icons may be wider than one cell. |

Each family has 16 styles: Thin, ExtraLight, Light, Regular, Text, Medium, SemiBold and Bold, each with an
italic. The family names differ from BlexMono Nerd Font, so both can be installed side by side.

## Install

* **macOS:** open the `.ttf` files and click *Install*, or copy them to `~/Library/Fonts/`.
* **Windows:** select the `.ttf` files, right-click and choose *Install*.
* **Linux:** copy them to `~/.local/share/fonts/` and run `fc-cache -f`.

Then set your editor or terminal font to `BlexMono Uiua Nerd Font Mono`, for example in VS Code:

```json
"editor.fontFamily": "'BlexMono Uiua Nerd Font Mono'"
```

## Demo

`index.html` shows every primitive by name, checks that each one renders from this font, and shows
all 16 styles. It works offline. Open it directly in Chrome, or, if
your browser blocks fonts on `file://` pages (Firefox and Safari may), serve the repository locally:

```sh
python3 -m http.server 8000
# then open http://localhost:8000/
```

## License

The fonts are licensed under the **SIL Open Font License 1.1**. See [`LICENSE`](LICENSE) and the
[`licenses/`](licenses) folder:

* IBM Plex Mono © 2017 IBM Corp.: SIL OFL 1.1, Reserved Font Name "Plex"
* Uiua386 © 2023 Giftpflanze: MIT License, via the [Uiua repository](https://github.com/uiua-lang/uiua)
* APL386 by Adám Brudzewsky: Unlicense
* Nerd Fonts icons: their respective licenses, as listed by the Nerd Fonts project

IBM Plex® is a trademark of IBM Corp. This project is not affiliated with IBM or the Uiua project.
