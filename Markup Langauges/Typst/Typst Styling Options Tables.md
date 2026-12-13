# Typst Styling & Formatting Options: Complete Tables

Every styling parameter, value, and option, organised by category. Defaults are shown where they matter. "Settable" parameters can be changed with `#set elem(...)`. Parameter lists follow the current Typst documentation (0.14 series). A few entries marked *(0.13+)* or *(0.14+)* don't exist in older versions.

## Contents

1. Fonts
2. Units & Values
3. Text
4. Font Features
5. Inline Text Functions
6. Quotes
7. Paragraphs
8. Page
9. Paper Sizes
10. Headings
11. Lists, Enums, Terms
12. Numbering Patterns
13. Links, References, Citations
14. Bibliography Styles
15. Code (Raw)
16. Math
17. Figures
18. Tables & Grids
19. Blocks & Boxes
20. Layout Functions
21. Alignment & Direction
22. Shapes
23. Strokes
24. Colours
25. Gradients & Tilings
26. Images
27. Footnotes
28. Outline
29. Document Metadata
30. Dates
31. Show-Rule Selectors
32. Language Codes

---

## 1. Fonts

### 1.1 Fonts That Come With Typst (always available)

| Family | Default for | Variants |
|---|---|---|
| Libertinus Serif | Body text (`text`) | Regular, Italic, Semibold, Semibold Italic |
| New Computer Modern | (LaTeX look) | Regular, Italic, Bold, Bold Italic |
| New Computer Modern Math | Math (`math.equation`) | Regular, Book |
| DejaVu Sans Mono | Code (`raw`) | Book, Oblique, Bold, Bold Oblique |

Bold in Libertinus Serif maps to Semibold, because no heavier weight is bundled.

### 1.2 Where Else Fonts Come From

| Source | How to see / add |
|---|---|
| Your system's installed fonts | `typst fonts` (add `--variants` for weights/styles) |
| A project folder | `typst compile --font-path ./fonts main.typ` or `TYPST_FONT_PATHS` |
| Web app | Click the **Ag** button for the list; upload `.ttf`/`.otf` files to the project |
| Exclude sources | `--ignore-system-fonts`, `--ignore-embedded-fonts` |

Typst looks in this order: `--font-path` → system fonts → embedded fonts. Supported formats are TrueType/OpenType (`.ttf`, `.otf`, `.ttc`, `.otc`). Variable fonts work *(0.14+, via `variations`)*.

### 1.3 Commonly Installed System Fonts (typical, not guaranteed)

Check yours with `typst fonts`. This table is a guide to what usually comes with each operating system.

| Style | macOS | Windows | Linux (common packages) |
|---|---|---|---|
| Serif | Times New Roman, Georgia, Palatino, Baskerville, Hoefler Text, Didot, Charter, Iowan Old Style, New York | Times New Roman, Georgia, Cambria, Constantia, Palatino Linotype, Book Antiqua, Sitka | DejaVu Serif, Liberation Serif, Noto Serif, TeX Gyre Termes / Pagella / Schola / Bonum |
| Sans | Helvetica, Helvetica Neue, Arial, SF Pro, Avenir, Avenir Next, Futura, Gill Sans, Optima, Verdana | Arial, Calibri, Segoe UI, Aptos, Verdana, Tahoma, Trebuchet MS, Candara, Corbel | DejaVu Sans, Liberation Sans, Noto Sans, Ubuntu, Cantarell, Open Sans |
| Mono | Menlo, Monaco, SF Mono, Courier New | Consolas, Cascadia Code / Mono, Courier New, Lucida Console | DejaVu Sans Mono, Liberation Mono, Noto Sans Mono, Ubuntu Mono |
| CJK | PingFang SC/TC, Hiragino Sans, Apple SD Gothic Neo | Microsoft YaHei, Yu Gothic, Malgun Gothic, SimSun | Noto Sans CJK SC/TC/JP/KR, Noto Serif CJK |
| Emoji | Apple Color Emoji | Segoe UI Emoji | Noto Color Emoji |

### 1.4 Free Fonts Often Used With Typst

| Category | Fonts |
|---|---|
| Serif (text) | Libertinus Serif, EB Garamond, Crimson Pro, Source Serif 4, Noto Serif, Literata, Spectral, Alegreya, Linux Libertine, STIX Two Text, TeX Gyre Pagella/Termes |
| Sans | Inter, Source Sans 3, Fira Sans, IBM Plex Sans, Noto Sans, Lato, Open Sans, Roboto, Atkinson Hyperlegible, Libertinus Sans |
| Mono | JetBrains Mono, Fira Code, Fira Mono, Source Code Pro, IBM Plex Mono, Iosevka, Cascadia Code, Hack |
| Math (need an OpenType MATH table) | New Computer Modern Math, Latin Modern Math, Libertinus Math, STIX Two Math, Fira Math, TeX Gyre Pagella/Termes/Schola/Bonum/DejaVu Math, Garamond-Math, Asana Math, XITS Math, Noto Sans Math, Lete Sans Math |

### 1.5 Font Selection Syntax

| Form | Example |
|---|---|
| Single family | `font: "Inter"` |
| Priority list (fallback chain) | `font: ("Inter", "Noto Sans CJK JP", "Noto Color Emoji")` |
| Restrict to characters *(0.13+)* | `font: ((name: "Inter", covers: "latin-in-cjk"), "Noto Sans CJK SC")` |
| Restrict with regex | `(name: "Fira Sans", covers: regex("[0-9]"))` |
| Disable fallback | `fallback: false` |
| Per element | `#show raw: set text(font: "Fira Code")` |
| Math font | `#show math.equation: set text(font: "Libertinus Math")` |

---

## 2. Units & Values

| Type | Units / Forms | Notes |
|---|---|---|
| Absolute length | `pt`, `mm`, `cm`, `in` | `1in = 72pt = 2.54cm` |
| Relative length | `em` | Relative to the current font size |
| Ratio | `50%` | Of available space / of a property |
| Relative | `50% + 1cm` | Ratio plus length |
| Fraction | `1fr`, `2fr` | Share of the space that is left over |
| Angle | `deg`, `rad` | `45deg`, `1.57rad` |
| Special | `auto`, `none` | Automatic / nothing |
| Booleans | `true`, `false` | |

---

## 3. Text — `text(...)`

| Parameter | Values | Default |
|---|---|---|
| `font` | str, array, or dictionary (see §1.5) | `"libertinus serif"` |
| `fallback` | `true`, `false` | `true` |
| `style` | `"normal"`, `"italic"`, `"oblique"` | `"normal"` |
| `weight` | `100`–`900`, `"thin"`(100), `"extralight"`(200), `"light"`(300), `"regular"`(400), `"medium"`(500), `"semibold"`(600), `"bold"`(700), `"extrabold"`(800), `"black"`(900) | `"regular"` |
| `stretch` | `50%`–`200%` | `100%` |
| `size` | length | `11pt` |
| `fill` | colour, gradient, tiling | `luma(0%)` (black) |
| `stroke` | none, length, colour, stroke, dictionary | `none` |
| `tracking` | length (letter spacing) | `0pt` |
| `spacing` | relative (word spacing) | `100%` |
| `cjk-latin-spacing` | `auto`, `none` | `auto` |
| `baseline` | length (positive = down) | `0pt` |
| `overhang` | `true`, `false` (hanging punctuation) | `true` |
| `top-edge` | `"ascender"`, `"cap-height"`, `"x-height"`, `"baseline"`, `"bounds"`, length | `"cap-height"` |
| `bottom-edge` | `"baseline"`, `"descender"`, `"bounds"`, length | `"baseline"` |
| `lang` | ISO 639 code (§32) | `"en"` |
| `region` | ISO 3166 code: `"GB"`, `"US"`, `"AT"`, … | `none` |
| `script` | `auto` or ISO 15924 tag: `"latn"`, `"cyrl"`, `"arab"`, … | `auto` |
| `dir` | `auto`, `ltr`, `rtl` | `auto` |
| `hyphenate` | `auto`, `true`, `false` | `auto` (on when justified) |
| `costs` | `(hyphenation:, runt:, widow:, orphan:)` as percentages | all `100%` |
| `kerning` | `true`, `false` | `true` |
| `variations` | Variable-font axes: `(wght: 450, wdth: 90)` *(0.14+)* | `(:)` |
| `features`, `ligatures`, … | see §4 | |

Example: `#set text(font: "Inter", size: 10pt, weight: "medium", tracking: 0.02em, lang: "en", region: "GB")`

---

## 4. Font Features (OpenType)

| Parameter | Values | Default | OpenType tag |
|---|---|---|---|
| `ligatures` | `true`, `false` | `true` | `liga`, `clig` |
| `discretionary-ligatures` | `true`, `false` | `false` | `dlig` |
| `historical-ligatures` | `true`, `false` | `false` | `hlig` |
| `number-type` | `auto`, `"lining"`, `"old-style"` | `auto` | `lnum` / `onum` |
| `number-width` | `auto`, `"proportional"`, `"tabular"` | `auto` | `pnum` / `tnum` |
| `slashed-zero` | `true`, `false` | `false` | `zero` |
| `fractions` | `true`, `false` | `false` | `frac` |
| `alternates` | `true`, `false` | `false` | `salt` |
| `stylistic-set` | `none`, `1`–`20`, array `(1, 3)` | `()` | `ss01`–`ss20` |
| `kerning` | `true`, `false` | `true` | `kern` |
| `features` | array `("smcp", "c2sc")` or dictionary `(calt: 0, cv01: 1)` | `(:)` | any tag |

Common raw tags for `features`: `smcp` (small caps), `c2sc` (caps to small caps), `case` (case-sensitive forms), `calt` (contextual alternates), `swsh` (swashes), `ordn` (ordinals), `sups`/`subs` (superiors/inferiors), `cv01`–`cv99` (character variants), `ss01`–`ss20`, `titl` (titling), `zero`, `tnum`, `onum`.

---

## 5. Inline Text Functions

| Function | Parameters (default) | Markup shortcut |
|---|---|---|
| `strong` | `delta` (`300`): weight added | `*bold*` |
| `emph` | — (toggles italic) | `_italic_` |
| `underline` | `stroke` (auto), `offset` (auto), `extent` (0pt), `evade` (true), `background` (false) | |
| `overline` | same as underline | |
| `strike` | `stroke`, `offset`, `extent`, `background` (false) | |
| `highlight` | `fill` (yellow), `stroke`, `top-edge` ("ascender"), `bottom-edge` ("descender"), `extent` (0pt), `radius` | |
| `smallcaps` | `all` (false): also convert capitals *(0.13+)* | |
| `super` | `typographic` (true), `baseline` (−0.5em), `size` (0.6em) | |
| `sub` | `typographic` (true), `baseline` (0.2em), `size` (0.6em) | |
| `upper`, `lower` | text or content | |
| `lorem` | number of words | |
| `linebreak` | `justify` (false) | `\` |
| `raw` | see §15 | `` `code` `` |

Examples: `#set underline(offset: 2pt, stroke: 0.5pt + gray)` and `#show strong: set text(fill: maroon)`

---

## 6. Quotes

| Element | Parameter | Values | Default |
|---|---|---|---|
| `smartquote` | `enabled` | `true`, `false` | `true` |
| | `double` | `true`, `false` | `true` |
| | `alternative` | `true`, `false` (use the language's alternative style) | `false` |
| | `quotes` | `auto`, string `"«»"`, array, or `(single: ("‹","›"), double: ("«","»"))` | `auto` |
| `quote` | `block` | `true`, `false` | `false` |
| | `quotes` | `auto`, `true`, `false` | `auto` |
| | `attribution` | `none`, content, label (cites it) | `none` |

---

## 7. Paragraphs — `par(...)`

| Parameter | Values | Default |
|---|---|---|
| `leading` | length (space between lines) | `0.65em` |
| `spacing` | length (space between paragraphs) | `1.2em` |
| `justify` | `true`, `false` | `false` |
| `justification-limits` | `(spacing: (min:, max:), tracking: (min:, max:))` *(0.14+)* | spacing 66.67%–150%, tracking 0pt |
| `linebreaks` | `auto`, `"simple"`, `"optimized"` | `auto` |
| `first-line-indent` | length, or `(amount: length, all: bool)` | `(amount: 0pt, all: false)` |
| `hanging-indent` | length | `0pt` |

Text alignment is not a `par` option. Use `#set align(left | center | right | start | end)`.

---

## 8. Page — `page(...)`

| Parameter | Values | Default |
|---|---|---|
| `paper` | name from §9 | `"a4"` |
| `width`, `height` | `auto` or length | 595.28pt × 841.89pt |
| `flipped` | `true`, `false` (landscape) | `false` |
| `margin` | `auto`, length, or dictionary with `top`, `bottom`, `left`, `right`, `inside`, `outside`, `x`, `y`, `rest` | `auto` (≈2.5/21 of the shorter side) |
| `bleed` | length or dictionary (as margin) *(0.14+)* | `(:)` |
| `binding` | `auto`, `left`, `right` | `auto` |
| `columns` | int | `1` |
| `fill` | `none`, `auto`, colour, gradient, tiling | `auto` |
| `numbering` | `none`, pattern (§12), function | `none` |
| `supplement` | `none`, `auto`, content (used in page references) | `auto` |
| `number-align` | alignment | `center + bottom` |
| `header` | `none`, `auto`, content | `auto` |
| `header-ascent` | relative | `30%` |
| `footer` | `none`, `auto`, content | `auto` |
| `footer-descent` | relative | `30%` |
| `background` | `none`, content (behind page) | `none` |
| `foreground` | `none`, content (in front of page) | `none` |

Related: `pagebreak(weak: bool, to: none | "even" | "odd")`. Writing `#page(...)[...]` gives a single page its own settings.

---

## 9. Paper Sizes (`paper:`)

| Group | Names |
|---|---|
| ISO A | `a0` `a1` `a2` `a3` `a4` `a5` `a6` `a7` `a8` `a9` `a10` `a11` |
| ISO B | `iso-b1` `iso-b2` `iso-b3` `iso-b4` `iso-b5` `iso-b6` `iso-b7` `iso-b8` |
| ISO C (envelopes) | `iso-c3` `iso-c4` `iso-c5` `iso-c6` `iso-c7` `iso-c8` |
| DIN D | `din-d3` `din-d4` `din-d5` `din-d6` `din-d7` `din-d8` |
| SIS | `sis-g5` `sis-e5` |
| ANSI | `ansi-a` `ansi-b` `ansi-c` `ansi-d` `ansi-e` |
| Architectural | `arch-a` `arch-b` `arch-c` `arch-d` `arch-e1` `arch-e` |
| JIS B | `jis-b0` … `jis-b11` |
| SAC D (China) | `sac-d0` … `sac-d6` |
| ID cards | `iso-id-1` `iso-id-2` `iso-id-3` |
| Asia / Japan | `asia-f4` `jp-shiroku-ban-4` `jp-shiroku-ban-5` `jp-shiroku-ban-6` `jp-kiku-4` `jp-kiku-5` |
| Business cards | `jp-business-card` `cn-business-card` `eu-business-card` `us-business-card` |
| French | `fr-tellière` `fr-couronne-écriture` `fr-couronne-édition` `fr-raisin` `fr-carré` `fr-jésus` |
| UK | `uk-brief` `uk-draft` `uk-foolscap` `uk-quarto` `uk-crown` `uk-book-a` `uk-book-b` |
| US | `us-letter` `us-legal` `us-tabloid` `us-executive` `us-foolscap-folio` `us-statement` `us-ledger` `us-oficio` `us-gov-letter` `us-gov-legal` `us-digest` `us-trade` |
| Newspaper | `newspaper-compact` `newspaper-berliner` `newspaper-broadsheet` |
| Slides | `presentation-16-9` `presentation-4-3` |

Custom sizes: `#set page(width: 6in, height: 9in)`. For a page that grows with its content: `height: auto`.

---

## 10. Headings — `heading(...)`

| Parameter | Values | Default |
|---|---|---|
| `level` | `auto`, int | `auto` (from `=` count) |
| `depth` | int (relative nesting) | `1` |
| `offset` | int (added to all levels) | `0` |
| `numbering` | `none`, pattern (§12), function | `none` |
| `supplement` | `none`, `auto`, content, function | `auto` ("Section") |
| `outlined` | `true`, `false` | `true` |
| `bookmarked` | `auto`, `true`, `false` (PDF bookmarks) | `auto` |
| `hanging-indent` | `auto`, length | `auto` |

Fields you can read in show rules: `it.body`, `it.level`, `it.numbering`, `it.supplement`, `it.depth`, `it.offset`. Selectors: `heading.where(level: 1)`, `heading.where(outlined: false)`.

---

## 11. Lists, Enums, Terms

### `list` (bullets, `-`)

| Parameter | Values | Default |
|---|---|---|
| `tight` | `true`, `false` | `true` |
| `marker` | content, array (one per level), function `level => …` | `([•], [‣], [–])` |
| `indent` | length | `0pt` |
| `body-indent` | length | `0.5em` |
| `spacing` | `auto`, length | `auto` |

### `enum` (numbered, `+`)

| Parameter | Values | Default |
|---|---|---|
| `tight` | `true`, `false` | `true` |
| `numbering` | pattern (§12), function | `"1."` |
| `start` | `auto`, int | `auto` |
| `full` | `true`, `false` (show parent numbers, e.g. 1.a.) | `false` |
| `reversed` | `true`, `false` | `false` |
| `indent` | length | `0pt` |
| `body-indent` | length | `0.5em` |
| `spacing` | `auto`, length | `auto` |
| `number-align` | alignment | `end` |
| `enum.item(number:)` | int, for one item | `auto` |

### `terms` (`/ Term: description`)

| Parameter | Values | Default |
|---|---|---|
| `tight` | `true`, `false` | `true` |
| `separator` | content | `h(0.6em, weak: true)` |
| `indent` | length | `0pt` |
| `hanging-indent` | length | `2em` |
| `spacing` | `auto`, length | `auto` |

---

## 12. Numbering Patterns

Used by `heading`, `enum`, `page`, `figure`, `math.equation`, `footnote`, `counter.display`, and `numbering()`. The counting characters below are replaced by numbers. Any other character is kept as written.

| Symbol | Output | Symbol | Output |
|---|---|---|---|
| `1` | 1, 2, 3 | `*` | *, †, ‡, §, ¶, ‖ |
| `a` | a, b, c | `A` | A, B, C |
| `i` | i, ii, iii | `I` | I, II, III |
| `α` | α, β, γ | `Α` | Α, Β, Γ |
| `一` | 一, 二, 三 (Chinese simple) | `壹` | 壹, 贰, 叁 (Chinese formal) |
| `あ` / `い` | Hiragana (aiueo / iroha) | `ア` / `イ` | Katakana (aiueo / iroha) |
| `ㄱ` / `가` | Korean jamo / syllables | `א` | Hebrew |
| `١` | Eastern Arabic | `۱` | Persian |
| `१` | Devanagari | `অ` / `ক` | Bengali letters / consonants |
| `①` | Circled ①②③ | `⓵` | Double-circled ⓵⓶⓷ |

Example patterns: `"1."`, `"1.1"`, `"1.a)"`, `"(i)"`, `"I.A.1."`, `"1 / 1"` (page *x* of *total*, with `both: true`), `"[1]"`. A function also works: `(..nums) => …`.

---

## 13. Links, References, Citations

| Element | Parameter | Values | Default |
|---|---|---|---|
| `link` | `dest` | URL string, label, location, dictionary `(page:, x:, y:)` | required |
| `ref` | `target` | label | required |
| | `supplement` | `none`, `auto`, content, function | `auto` |
| | `form` | `"normal"`, `"page"` *(0.13+)* | `"normal"` |
| `cite` | `key` | label | required |
| | `supplement` | `none`, content (e.g. `[p. 7]`) | `none` |
| | `form` | `none`, `"normal"`, `"prose"`, `"full"`, `"author"`, `"year"` | `"normal"` |
| | `style` | `auto`, style name, CSL path | `auto` |

Shortcuts: `@label`, `@label[Fig.]` (custom supplement), `@key[p. 4]`.

---

## 14. Bibliography

| Parameter | Values | Default |
|---|---|---|
| `sources` | `.bib` or Hayagriva `.yml` path(s) | required |
| `title` | `auto`, `none`, content | `auto` |
| `full` | `true`, `false` (include uncited works) | `false` |
| `style` | built-in name (below), `.csl` path | `"ieee"` |
| `target` | `auto`, label, selector, function | `auto` |
| `group` | `auto`, `none`, string | `auto` |

### Built-in Citation Styles

| Area | Style names (aliases in parentheses) |
|---|---|
| General / humanities | `american-psychological-association` (`apa`), `modern-language-association` (`mla`), `modern-language-association-8` (`mla-8`), `chicago-author-date`, `chicago-notes`, `chicago-fullnotes`, `chicago-shortened-notes`, `turabian-author-date`, `turabian-fullnote-8`, `harvard-cite-them-right`, `elsevier-harvard`, `modern-humanities-research-association`, `modern-humanities-research-association-notes`, `alphanumeric` |
| Engineering / CS | `institute-of-electrical-and-electronics-engineers` (`ieee`), `association-for-computing-machinery`, `springer-lecture-notes-in-computer-science`, `the-institution-of-engineering-and-technology`, `spie`, `american-institute-of-aeronautics-and-astronautics`, `american-society-of-civil-engineers`, `american-society-of-mechanical-engineers` |
| Natural sciences | `nature`, `cell`, `trends`, `current-opinion`, `american-chemical-society`, `royal-society-of-chemistry`, `angewandte-chemie`, `american-physics-society`, `american-institute-of-physics`, `institute-of-physics-numeric`, `american-geophysical-union`, `american-meteorological-society`, `copernicus`, `springer-mathphys`, `pensoft` |
| Medicine / life sciences | `vancouver` (= `nlm-citation-sequence`), `vancouver-superscript` (= `nlm-citation-sequence-superscript`), `american-medical-association`, `british-medical-journal` (`bmj`), `the-lancet`, `elsevier-vancouver`, `sage-vancouver`, `springer-vancouver`, `mary-ann-liebert-vancouver`, `biomed-central`, `public-library-of-science` (`plos`), `frontiers`, `karger`, `thieme`, `future-medicine`, `future-science`, `american-physiological-society`, `american-society-for-microbiology`, `taylor-and-francis-national-library-of-medicine`, `springer-fachzeitschriften-medizin-psychologie` |
| Social sciences | `american-sociological-association`, `american-political-science-association`, `american-anthropological-association`, `springer-socpsych-author-date`, `springer-humanities-author-date`, `taylor-and-francis-chicago-author-date`, `annual-reviews`, `annual-reviews-author-date`, `deutsche-gesellschaft-für-psychologie` |
| Science editors | `council-of-science-editors`, `council-of-science-editors-author-date`, `cse-citation-sequence-brackets-8th-edition`, `cse-name-year` |
| Publishers | `elsevier-with-titles`, `springer-basic`, `springer-basic-author-date`, `multidisciplinary-digital-publishing-institute`, `bristol-university-press` |
| National standards | `iso-690-author-date`, `iso-690-numeric`, `gb-7714-2005-numeric`, `gb-7714-2015-author-date`, `gb-7714-2015-note`, `gb-7714-2015-numeric` (China), `gost-r-705-2008-numeric` (Russia), `associacao-brasileira-de-normas-tecnicas` (Brazil), `deutsche-sprache` (German), `sist02` (Japan) |

---

## 15. Code — `raw(...)`

| Parameter | Values | Default |
|---|---|---|
| `block` | `true`, `false` | `false` |
| `lang` | `none` or a language tag: `"py"`, `"rust"`, `"js"`, `"typ"`, `"typc"`, `"bash"`, `"json"`, `"latex"`, … | `none` |
| `align` | alignment (block lines) | `start` |
| `syntaxes` | `.sublime-syntax` path(s) | `()` |
| `theme` | `auto`, `none`, `.tmTheme` path | `auto` |
| `tab-size` | int | `2` |

Selectors: `raw.where(block: true)`, `raw.where(lang: "py")`, `raw.line` (fields: `number`, `count`, `text`, `body`).

---

## 16. Math

### 16.1 Equation — `math.equation(...)`

| Parameter | Values | Default |
|---|---|---|
| `block` | `true`, `false` | `false` |
| `numbering` | `none`, pattern, function | `none` |
| `number-align` | alignment | `end + horizon` |
| `supplement` | `none`, `auto`, content, function | `auto` ("Equation") |
| `alt` | `none`, str (accessibility) *(0.14+)* | `none` |

### 16.2 Letter Styles

| Function | Effect | Function | Effect |
|---|---|---|---|
| `upright(x)` | Roman | `italic(x)` | Italic |
| `bold(x)` | Bold | `serif(x)` | Serif |
| `sans(x)` | Sans-serif | `mono(x)` | Monospace |
| `cal(x)` | Calligraphic | `scr(x)` | Script *(0.13+)* |
| `frak(x)` | Fraktur | `bb(x)` | Blackboard bold |

### 16.3 Sizes

| Function | Use |
|---|---|
| `display(x)` | Display (block) size |
| `inline(x)` | Inline size |
| `script(x)` | Script size |
| `sscript(x)` | Second-level script size |

### 16.4 Structures & Their Options

| Function | Options |
|---|---|
| `frac(a, b)` / `a/b` | `style`: `"vertical"`, `"skewed"`, `"horizontal"` *(0.14+)* |
| `binom(n, k)` | — |
| `vec(...)` | `delim` (`"("`), `align`, `gap` |
| `mat(...)` | `delim`, `align`, `augment`, `gap`, `row-gap`, `column-gap` |
| `cases(...)` | `delim` (`"{"`), `reverse`, `gap` |
| `sqrt(x)`, `root(n, x)` | — |
| `lr(...)`, `mid(…)` | `size` (e.g. `150%`) |
| `abs`, `norm`, `floor`, `ceil`, `round` | `size` |
| `attach(base, t:, b:, tl:, bl:, tr:, br:)` | All script positions |
| `limits(x)`, `scripts(x)` | Force scripts above/below or at the side |
| `op("name", limits: bool)` | Custom operator |
| `cancel(x)` | `length`, `inverted`, `cross`, `angle`, `stroke` |
| `class("relation", x)` | Classes: `"normal"`, `"punctuation"`, `"opening"`, `"closing"`, `"fence"`, `"large"`, `"relation"`, `"unary"`, `"binary"`, `"vary"` |
| `stretch(x, size:)` | Stretch a glyph |
| `primes(n)` | Prime marks |

Delimiter values for `delim`: `"("`, `"["`, `"{"`, `"|"`, `"||"`, `"⟨"`, `none`, or a pair `("[", "]")`.

### 16.5 Over / Under Decorations

| Function | Function |
|---|---|
| `overline(x)` | `underline(x)` |
| `overbrace(x, label)` | `underbrace(x, label)` |
| `overbracket(x, label)` | `underbracket(x, label)` |
| `overparen(x, label)` | `underparen(x, label)` |
| `overshell(x, label)` | `undershell(x, label)` |

### 16.6 Accents — `accent(x, mark)` or the shorthand

| Shorthand | Shorthand | Shorthand |
|---|---|---|
| `grave(x)` | `acute(x)` | `hat(x)` |
| `tilde(x)` | `macron(x)` | `breve(x)` |
| `dot(x)` | `dot.double(x)` / `diaer(x)` | `dot.triple(x)` |
| `dot.quad(x)` | `circle(x)` | `acute.double(x)` |
| `caron(x)` | `arrow(x)` | `arrow.l(x)` |
| `arrow.l.r(x)` | `harpoon(x)` | `harpoon.lt(x)` |

`accent` also takes `size` (e.g. `150%`) and `dotless` (true/false).

### 16.7 Spacing

| Name | Width |
|---|---|
| `thin` | 1/6 em |
| `med` | 2/9 em |
| `thick` | 5/18 em |
| `quad` | 1 em |
| `wide` | 2 em |

---

## 17. Figures

| Element | Parameter | Values | Default |
|---|---|---|---|
| `figure` | `placement` | `none`, `auto`, `top`, `bottom` | `none` |
| | `scope` | `"column"`, `"parent"` | `"column"` |
| | `caption` | `none`, content | `none` |
| | `kind` | `auto`, `image`, `table`, `raw`, a string | `auto` |
| | `supplement` | `none`, `auto`, content, function | `auto` |
| | `numbering` | `none`, pattern, function | `"1"` |
| | `gap` | length | `0.65em` |
| | `outlined` | `true`, `false` | `true` |
| | `alt` | `none`, str | `none` |
| `figure.caption` | `position` | `top`, `bottom` | `bottom` |
| | `separator` | `auto`, content | `auto` (": ") |

Caption fields you can read in show rules: `it.body`, `it.supplement`, `it.separator`, `it.numbering`, `it.counter`, `it.kind`.

---

## 18. Tables & Grids

`grid` takes the same parameters as `table`, except that the default `stroke` is `none` and the default `inset` is `0pt`.

### `table`

| Parameter | Values | Default |
|---|---|---|
| `columns`, `rows` | int, or array of `auto` / length / % / `fr` | `()` |
| `gutter`, `column-gutter`, `row-gutter` | same as columns | `()` |
| `inset` | relative, array, dictionary, function `(x, y) => …` | `5pt` |
| `align` | alignment, array, function | `auto` |
| `fill` | colour, array, function | `none` |
| `stroke` | stroke, array, dictionary (`top`, `bottom`, `left`, `right`, `x`, `y`, `rest`), function | `1pt + black` |

### Table Parts

| Element | Parameters (default) |
|---|---|
| `table.cell` | `x`, `y` (auto), `colspan` (1), `rowspan` (1), `inset`, `align`, `fill`, `stroke`, `breakable` |
| `table.hline` | `y` (auto), `start` (0), `end` (none), `stroke` (1pt + black), `position` (`top`/`bottom`) |
| `table.vline` | `x` (auto), `start` (0), `end` (none), `stroke`, `position` (`start`/`end`) |
| `table.header` | `repeat` (true), `level` (1) |
| `table.footer` | `repeat` (true) |

`grid.cell`, `grid.hline`, `grid.vline`, `grid.header`, and `grid.footer` work the same way.

---

## 19. Blocks & Boxes

| Parameter | `block` | `box` | Values | Default |
|---|---|---|---|---|
| `width` | ✓ | ✓ | `auto`, relative (box also `fr`) | `auto` |
| `height` | ✓ | ✓ | `auto`, relative, `fr` | `auto` |
| `fill` | ✓ | ✓ | colour, gradient, tiling | `none` |
| `stroke` | ✓ | ✓ | stroke or per-side dictionary | none |
| `radius` | ✓ | ✓ | relative or dictionary (`top-left`, `top`, `left`, …, `rest`) | `0pt` |
| `inset` | ✓ | ✓ | relative or dictionary (`x`, `y`, `top`, …, `rest`) | `0pt` |
| `outset` | ✓ | ✓ | as inset | `0pt` |
| `clip` | ✓ | ✓ | `true`, `false` | `false` |
| `baseline` | | ✓ | relative | `0%` |
| `breakable` | ✓ | | `true`, `false` | `true` |
| `spacing` | ✓ | | relative, `fr` (sets above + below) | `1.2em` |
| `above`, `below` | ✓ | | `auto`, relative, `fr` | `auto` |
| `sticky` | ✓ | | `true`, `false` (stay with next block) | `false` |

---

## 20. Layout Functions

| Function | Parameters (default) |
|---|---|
| `align(alignment, body)` | alignment (§21) |
| `h(amount)` / `v(amount)` | `weak` (false) |
| `pad(body)` | `left`, `top`, `right`, `bottom`, `x`, `y`, `rest` |
| `stack(..children)` | `dir` (`ttb`), `spacing` (none) |
| `columns(count, body)` | `count` (2), `gutter` (4%) |
| `colbreak()` | `weak` (false) |
| `pagebreak()` | `weak` (false), `to` (none / "even" / "odd") |
| `place(alignment, body)` | `scope` ("column"/"parent"), `float` (false), `clearance` (1.5em), `dx`, `dy` (0pt) |
| `place.flush()` | Places all pending floats now |
| `move(body)` | `dx`, `dy` |
| `rotate(angle, body)` | `origin` (center + horizon), `reflow` (false) |
| `scale(factor, body)` | `x`, `y` (100%), `origin`, `reflow` (false) |
| `skew(body)` | `ax`, `ay` (0deg), `origin`, `reflow` |
| `hide(body)` | Invisible but keeps its space |
| `repeat(body)` | `gap` (0pt), `justify` (true) |
| `layout(size => …)` | Gives the size of the available space |
| `measure(content)` | `width`, `height` (inside context) |

---

## 21. Alignment & Direction

| Kind | Values |
|---|---|
| Horizontal | `left`, `center`, `right`, `start`, `end` |
| Vertical | `top`, `horizon`, `bottom` |
| Combined | `top + left`, `center + horizon`, `bottom + end`, … |
| Directions | `ltr`, `rtl`, `ttb` (top-to-bottom), `btt` |

`start` and `end` follow the text direction, so they swap in right-to-left languages.

---

## 22. Shapes

| Function | Parameters |
|---|---|
| `rect` | `width`, `height`, `fill`, `stroke`, `radius`, `inset` (5pt), `outset`, body |
| `square` | `size`, `width`, `height`, `fill`, `stroke`, `radius`, `inset`, `outset`, body |
| `ellipse` | `width`, `height`, `fill`, `stroke`, `inset`, `outset`, body |
| `circle` | `radius`, `width`, `height`, `fill`, `stroke`, `inset`, `outset`, body |
| `line` | `start`, `end`, `length`, `angle`, `stroke` |
| `polygon` | `fill`, `fill-rule` ("non-zero"/"even-odd"), `stroke`, `..vertices` |
| `polygon.regular` | `size`, `vertices`, `fill`, `stroke` |
| `curve` *(0.13+)* | `fill`, `fill-rule`, `stroke`, components: `curve.move`, `curve.line`, `curve.quad`, `curve.cubic`, `curve.close` |

---

## 23. Strokes

| Key | Values |
|---|---|
| `paint` | colour, gradient, tiling |
| `thickness` | length |
| `cap` | `"butt"`, `"round"`, `"square"` |
| `join` | `"miter"`, `"round"`, `"bevel"` |
| `dash` | `"solid"`, `"dotted"`, `"densely-dotted"`, `"loosely-dotted"`, `"dashed"`, `"densely-dashed"`, `"loosely-dashed"`, `"dash-dotted"`, `"densely-dash-dotted"`, `"loosely-dash-dotted"`, array `(3pt, 2pt)`, or `(array: …, phase: …)` |
| `miter-limit` | number (default 4.0) |

Shorthands: `1pt`, `red`, `1pt + red`. For a full stroke, use a dictionary with the keys above. Per-side dictionaries take `top`, `bottom`, `left`, `right`, `x`, `y`, `rest`.

---

## 24. Colours

### Named Colours

| | | | | | |
|---|---|---|---|---|---|
| `black` | `gray` | `silver` | `white` | `navy` | `blue` |
| `aqua` | `teal` | `eastern` | `purple` | `fuchsia` | `maroon` |
| `red` | `orange` | `yellow` | `olive` | `green` | `lime` |

### Constructors

| Constructor | Example |
|---|---|
| `rgb` | `rgb("#3366ff")`, `rgb("#36f8")`, `rgb(51, 102, 255)`, `rgb(20%, 40%, 100%, 50%)` |
| `luma` | `luma(128)`, `luma(50%)` |
| `cmyk` | `cmyk(0%, 50%, 100%, 0%)` |
| `oklab` | `oklab(60%, 0.1, -0.1)` |
| `oklch` | `oklch(70%, 0.15, 250deg)` |
| `linear-rgb` | `color.linear-rgb(…)` |
| `hsl` | `color.hsl(200deg, 60%, 50%)` |
| `hsv` | `color.hsv(200deg, 60%, 80%)` |

### Methods

| Method | Use |
|---|---|
| `.lighten(%)`, `.darken(%)` | Lighter / darker |
| `.saturate(%)`, `.desaturate(%)` | Saturation |
| `.transparentize(%)`, `.opacify(%)` | Alpha |
| `.negate()` | Invert |
| `.rotate(angle)` | Hue shift |
| `color.mix(a, b, space:)` | Blend: `color.mix((red, 30%), (blue, 70%))` |
| `.to-hex()`, `.components()`, `.space()` | Inspect |

---

## 25. Gradients & Tilings

### Gradients

| Function | Parameters |
|---|---|
| `gradient.linear(..stops)` | `angle` or `dir`, `space` (oklab), `relative` (auto) |
| `gradient.radial(..stops)` | `center`, `radius`, `focal-center`, `focal-radius`, `space`, `relative` |
| `gradient.conic(..stops)` | `angle`, `center`, `space`, `relative` |
| Methods | `.sharp(n)`, `.repeat(n, mirror: bool)`, `.sample(t)`, `.stops()` |
| Stops | `gradient.linear(red, blue)` or `gradient.linear((red, 0%), (blue, 70%))` |

### Colour Maps — `color.map.*`

`turbo` · `cividis` · `rainbow` · `spectral` · `viridis` · `inferno` · `magma` · `plasma` · `rocket` · `mako` · `coolwarm` · `vlag` · `icefire` · `flare` · `crest`

Use one by spreading it: `gradient.linear(..color.map.viridis)`.

### Tilings (repeating patterns)

| Function | Parameters |
|---|---|
| `tiling(body)` | `size` (auto), `spacing` (0pt), `relative` (auto) |

`tiling` is called `pattern` in versions before 0.13.

---

## 26. Images — `image(...)`

| Parameter | Values | Default |
|---|---|---|
| `source` | path or bytes | required |
| `format` | `auto`, `"png"`, `"jpg"`, `"gif"`, `"svg"`, `"webp"`, `"pdf"` *(0.14+)*, or raw pixel dictionary | `auto` |
| `width`, `height` | `auto`, relative (height also `fr`) | `auto` |
| `alt` | `none`, str | `none` |
| `page` | int (for PDF images) *(0.14+)* | `1` |
| `fit` | `"cover"`, `"contain"`, `"stretch"` | `"cover"` |
| `scaling` | `auto`, `"smooth"`, `"pixelated"` *(0.13+)* | `auto` |
| `icc` | `auto`, ICC profile path | `auto` |

---

## 27. Footnotes

| Element | Parameter | Values | Default |
|---|---|---|---|
| `footnote` | `numbering` | pattern (`"1"`, `"*"`, `"a"`, `"i"`), function | `"1"` |
| `footnote.entry` | `separator` | content | `line(length: 30%, stroke: 0.5pt)` |
| | `clearance` | length (space above separator) | `1em` |
| | `gap` | length (between entries) | `0.5em` |
| | `indent` | length | `1em` |

---

## 28. Outline (Table of Contents)

| Element | Parameter | Values | Default |
|---|---|---|---|
| `outline` | `title` | `auto`, `none`, content | `auto` |
| | `target` | selector: `heading`, `figure.where(kind: image)`, label, function | `heading` |
| | `depth` | `none`, int | `none` |
| | `indent` | `auto`, relative, function | `auto` |
| `outline.entry` | `fill` | `none`, content, e.g. `repeat[.]`, `repeat(gap: 4pt)[.]`, `line(length: 100%)` | `repeat([.], gap: 0.15em)` |

Selector: `outline.entry.where(level: 1)`. Helper methods for show rules: `it.indented(prefix, inner, gap:)`, `it.prefix()`, `it.body()`, `it.page()`, `it.inner()`.

---

## 29. Document Metadata — `document(...)`

| Parameter | Values |
|---|---|
| `title` | `none`, content |
| `author` | str or array of str |
| `description` | `none`, content |
| `keywords` | str or array |
| `date` | `none`, `auto`, datetime |

These are written into the PDF metadata. Nothing is drawn on the page.

---

## 30. Dates — `datetime.display(pattern)`

| Component | Modifiers |
|---|---|
| `[year]` | `repr:full\|last_two`, `padding:zero\|space\|none` |
| `[month]` | `repr:numerical\|long\|short`, `padding:` |
| `[day]` | `padding:` |
| `[weekday]` | `repr:long\|short\|sunday\|monday`, `one_indexed:` |
| `[week_number]` | `repr:ISO\|sunday\|monday` |
| `[hour]` | `repr:24\|12`, `padding:` |
| `[minute]`, `[second]` | `padding:` |
| `[period]` | `case:lower\|upper` (AM/PM) |
| `[ordinal]` | Day of year |

Example: `#datetime.today().display("[month repr:long] [day padding:none], [year]")` gives "December 12, 2026". Month and weekday names are always in English.

---

## 31. Show-Rule Selectors

| Selector | Example |
|---|---|
| Element | `#show heading: …` |
| Element with fields | `#show heading.where(level: 2): …` |
| Text string | `#show "Typst": …` |
| Regex | `#show regex("\d+"): …` |
| Label | `#show <note>: …` |
| Everything after | `#show: …` |
| Combined (or / and) | `#show selector.or(heading, figure): …` |
| Before / after a point | `selector(heading).before(<end>)`, `.after(<start>)` |
| Location | `#show here(): …` (inside context) |

Transformations a show rule can apply: a set rule (`set text(red)`), a function (`underline`, `emph`), `.with(...)` (`block.with(fill: gray)`), a custom function (`it => …`), or plain content.

---

## 32. Language Codes (`lang:`)

Setting the language affects hyphenation, smart quotes, and automatic words such as "Figure", "Table", "Contents", and "Bibliography". Any ISO 639 code is accepted. Translated labels and hyphenation exist for most of the languages below, but coverage differs slightly between versions.

| Code | Language | Code | Language | Code | Language |
|---|---|---|---|---|---|
| `en` | English | `de` | German | `fr` | French |
| `es` | Spanish | `it` | Italian | `pt` | Portuguese |
| `nl` | Dutch | `da` | Danish | `sv` | Swedish |
| `nb` / `nn` | Norwegian | `fi` | Finnish | `is` | Icelandic |
| `pl` | Polish | `cs` | Czech | `sk` | Slovak |
| `sl` | Slovenian | `hr` / `bs` / `sr` | Croatian / Bosnian / Serbian | `hu` | Hungarian |
| `ro` | Romanian | `bg` | Bulgarian | `ru` | Russian |
| `uk` | Ukrainian | `be` | Belarusian | `el` | Greek |
| `tr` | Turkish | `et` | Estonian | `lv` / `lt` | Latvian / Lithuanian |
| `ca` | Catalan | `eu` | Basque | `gl` | Galician |
| `sq` | Albanian | `ga` | Irish | `cy` | Welsh |
| `ar` | Arabic (RTL) | `he` | Hebrew (RTL) | `fa` | Persian (RTL) |
| `ur` | Urdu (RTL) | `hi` | Hindi | `bn` | Bengali |
| `zh` | Chinese | `ja` | Japanese | `ko` | Korean |
| `vi` | Vietnamese | `th` | Thai | `id` | Indonesian |
| `ms` | Malay | `tl` | Tagalog | `la` | Latin |

Use `region` for variants: `lang: "pt", region: "BR"`, `lang: "zh", region: "TW"`, `lang: "de", region: "CH"`.
