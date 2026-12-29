# UG (ئۇيغۇر) — Uyghur & Multilingual Themes for Typora

Light Typora themes built for Uyghur (Arabic script, right-to-left) with bundled ALKATIP fonts, careful Arabic-script typography and complete RTL layout.

## Themes

| Theme (Typora menu) | File | Style |
| --- | --- | --- |
| `Ug Night` | `ug-night.css` | GitHub Light: white canvas, thin grey borders, blue accents (the shared base for the original themes) |
| `Ug Day` | `ug-day.css` | Warm paper, saffron and jade accents, espresso-dark sidebar; imports `ug-night.css` |
| `Ug Kitap` | `ug-kitap.css` | Book-style pages, deep teal ink, antique-gold details and a cloth-bound sidebar; imports `ug-night.css` |

## Previews & Sample PDFs

Both PDFs are real exports of the sample document `ئۇيغۇر تىلى ۋە مەدەنىيىتى.md`. Only the first page of each PDF is shown below — click a preview to open the full PDF on GitHub.

| Ug Day — sample PDF (2 pages) | Ug Kitap — sample PDF (3 pages) |
| :---: | :---: |
| [![Ug Day sample document, page 1](preview/ug-day-page1.png)](%D8%A6%DB%87%D9%8A%D8%BA%DB%87%D8%B1%20%D8%AA%D9%89%D9%84%D9%89%20%DB%8B%DB%95%20%D9%85%DB%95%D8%AF%DB%95%D9%86%D9%89%D9%8A%D9%89%D8%AA%D9%89.pdf) | [![Ug Kitap sample document, page 1](preview/ug-kitap-page1.png)](%D8%A6%DB%87%D9%8A%D8%BA%DB%87%D8%B1%20%D8%AA%D9%89%D9%84%D9%89%20%DB%8B%DB%95%20%D9%85%DB%95%D8%AF%DB%95%D9%86%D9%89%D9%8A%D9%89%D8%AA%D9%892.pdf) |
| [Open `ئۇيغۇر تىلى ۋە مەدەنىيىتى.pdf`](%D8%A6%DB%87%D9%8A%D8%BA%DB%87%D8%B1%20%D8%AA%D9%89%D9%84%D9%89%20%DB%8B%DB%95%20%D9%85%DB%95%D8%AF%DB%95%D9%86%D9%89%D9%8A%D9%89%D8%AA%D9%89.pdf) | [Open `ئۇيغۇر تىلى ۋە مەدەنىيىتى2.pdf`](%D8%A6%DB%87%D9%8A%D8%BA%DB%87%D8%B1%20%D8%AA%D9%89%D9%84%D9%89%20%DB%8B%DB%95%20%D9%85%DB%95%D8%AF%DB%95%D9%86%D9%89%D9%8A%D9%89%D8%AA%D9%892.pdf) |

Also available:

- Full-length Ug Day screenshot: [`ئۇيغۇر تىلى ۋە مەدەنىيىتى.png`](%D8%A6%DB%87%D9%8A%D8%BA%DB%87%D8%B1%20%D8%AA%D9%89%D9%84%D9%89%20%DB%8B%DB%95%20%D9%85%DB%95%D8%AF%DB%95%D9%86%D9%89%D9%8A%D9%89%D8%AA%D9%89.png)
- Source of the sample document: [`ئۇيغۇر تىلى ۋە مەدەنىيىتى.md`](%D8%A6%DB%87%D9%8A%D8%BA%DB%87%D8%B1%20%D8%AA%D9%89%D9%84%D9%89%20%DB%8B%DB%95%20%D9%85%DB%95%D8%AF%DB%95%D9%86%D9%89%D9%8A%D9%89%D8%AA%D9%89.md)

## Highlights

- **Real Uyghur typography**: 17px body text, 1.95 line height, `letter-spacing: 0` to keep Arabic joins intact, true bold faces from `ALKATIP Basma` / `ALKATIP Basma Tom`, and coloured emphasis instead of synthetic italics.
- **Bundled fonts**: 32 ALKATIP files (30 families) registered in `ug-night.css`; 28 text-capable families form a fallback chain so missing glyphs resolve automatically.
- **Complete RTL components**: lists, task checkboxes, blockquotes, table column order and dividers, table of contents, footnotes, sidebar file list and outline.
- **Mixed-direction isolation**: inline code, links, inline math, math blocks, Mermaid/diagrams, images, YAML metadata and footnote markers are isolated or kept LTR so URLs, numbers and code do not scramble Uyghur punctuation.
- **Polish in every theme**: consistent Windows unibody / megamenu colours, print/PDF rules, responsive breakpoints, `prefers-reduced-motion` support and light palettes only.

## Installation

1. In Typora, open **Preferences / File → Appearance → Open Theme Folder**.
2. Copy the following into the Typora theme folder:
   - `ug-night.css`, `ug-day.css`, `ug-kitap.css`
   - the `fonts/` subfolder (all ALKATIP fonts)
3. Restart Typora and choose a theme from the **Themes** menu: `Ug Night`, `Ug Day` or `Ug Kitap`.

> Keep the folder name `fonts/` and every font filename (including `.TTF` / `.ttf` case) unchanged — the CSS references them by relative path.

## Fonts & Utility Classes

All 30 ALKATIP families can be applied inline with `ug-font-*` utility classes:

```html
<span class="ug-font-kitab">كىتاب خەت نۇسخىسى</span>
<span class="ug-font-talik">تالىق خەت نۇسخىسى</span>
<span class="ug-font-kufi">كۇفى خەت نۇسخىسى</span>
```

The full font table, design notes and customization guide (change default body font, palettes, print rules) are in [`UG-THEME.md`](UG-THEME.md) (Chinese).

## Repository Layout

```text
ug-night.css            Ug Night (GitHub Light base + RTL layout + all @font-face rules)
ug-day.css              Ug Day (warm paper palette, imports ug-night.css)
ug-kitap.css            Ug Kitap (book-style theme, imports ug-night.css)
fonts/                  32 ALKATIP font files referenced by the themes
preview/                First-page previews used in this README
UG-THEME.md             Full documentation (Chinese)
README.md               This file
```

## Credits

- Theme structure inspired by Riwaq by Mohamed Elashri (MIT).
- ALKATIP fonts are bundled for local theme use only; all rights remain with their respective authors. Please contact the font authors for licensing or redistribution questions.
