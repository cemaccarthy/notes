# A Brief Guide to the Typeset *"Typst"*

**==<purple>Christopher MacCarthy== | ==<purple>December 12<sup>th</sup>, 2026==**

> Typst is a markup-based typesetting system (and scripting language) built as a modern, open-source alternative to LaTeX. Written in Rust, it takes plain-text .typ files with markup, math, and built-in scripting and compiles them into formatted documents like PDFs, SVGs, PNGs, and HTML.

---

## Preliminaries

-<circle> A `.typ` file starts in ==markup mode==. 
  -<chevron> `#` switches to code for *one expression*.
-<circle> `[...]` is a ==content block== (markup code inside).
-<circle> `{...}` is a ==code block==. 
-<circle> Everything is stylized with ==set rules== (defults), and show ==rules== (transformations). 
-<circle> Compile with `typst compile main.typ`. Live preview with `typst watch main.typ`.

---

## I. Markup
| ==<blue>Syntax== | ==<blue>Result== |
-------------------
| Blank line | New paragraph |
| `\` at the end of a line | Line break |
| `*bold*` | **Bold** |
| `_emph_` | *italic* |
| ``code`` | Raw inline |
| ````py ... ```` | Code block with highlighting |
| `= H1`, `== H2`, `=== H3` | Headings |
| `- item` | Bullet point |
| `+ item` | Numbered list |
| `/ Term: definition` | Term list |
| `<label>` | Attach label to preceding element |
| `@ label` | Citation / reference |
| `www.website.com` | Autolink |
| `#link("url")[text]` | Link with text |
| `~` | Non-breaking space |
| `--` / `---` | En-dash / em-dash |
| `...` | Elipsis |
| `-?` | Soft hyphen |
| `// line`, / `/* block */` | Comments |
| `\#`, `\*`, `\$`, `\_`, `\@`, `\\` | Escapes |
| `u{1F600}` | Unicode escape |

> ~Lists~ are **nested** by *indentation.*

> ~Quotes~ are **smart** by *defult*. 

---

## II. Math

> ==<green>**Example math syntax:**== 
> ```typst
> Inline: $a^2 + b^2 = c^2$
>Block (spaces inside the dollars):
>$ sum_(i=1)^n i = (n(n+1)) / 2 $
> ```

| ==<blue>Syntax== | ==<blue>Meaning== |
----------------------------------------
| `x^2`, `x_i`, `x_(i j)^(2n)` | Super-/subscript (parens group) |
| `a/b`, `(a+b/c)` | Fraction |
| `sqrt(x)`, `root(3, x)` | Roots |
| `sum`, `prod`, `integral`, `lim` | Big operators |
| `alpha`, `Gamma`, `pi`, `oo`, `nabla`, `partial` | Symbols |
| `->`, `=>`, `<=`, `>=`, `!=`, `approx`, `in`, `subset.eq` | Relations |
| `arrow.r.long` | Symbol variants via `.modifier` |
| `"text"` | Upright text |
| `bold(x)`, `upright(x)`, `italic(x)`, `cal(A)`, `bb(R)`, `frak(g)` | Styles |
| `vec(1, 2, 3)` | Column vector |
| `mat(1, 2; 3, 4)` | Matrix (`;` = new row) |
| `cases(1 "if" x > 0, 0 else)` | Piecewise |
| `abs(x)`, `norm(x)`, `floor(x)`, `ceil(x)` | Delimiters |
| `lr(( ... ))` | Autosized delimiters (usually automatic) |
| `hat(x)`, `tilde(x)`, `dot(x)`, `overline(x)`, `arrow(v)` | Accents |
| `overbrace(x, "label")`, `underbrace(...)` | Braces |
| `&`, `\` | Alignment points and line breaks |
| `#x` | Insert a code value |
| `op("argmax", limits: #true)` | Cutstom operator |

> ~Multi-letter words~ such as ab are read as a **variable/symbol name**. Write a b for a product.
> ```typst
> #set math.equation(numbering: "(1)")
>$ E = m c^2 $ <eq:einstein>
>See @eq:einstein.
>
>$ f(x) &= (x+1)^2 \
>       &= x^2 + 2x + 1 $
> ```

---

## III. Scripting 

### ==<green>Values & Types==
```typst
# let n = 42                  // int
# let f = 3.14                // float
# let s = "hi"                // str
# let b = true                // bool
# let c = [*content*]         // content
# let a = (1, 2, 3)           // array
# let one = (1,)              // 1-element array
# let d = (x: 1, y: 2)        // dictionary
# let empty = (:)             // empty dictionary
# let l = 2cm                 // length: pt mm cm im em
# let r = 50%                 // ratio
# let fr = 1fr                // fraction (remaining space)
# let ang = 45deg             // angle
#let col = rgb("#3366ff")
```

> ~Special values:~ `none`, `auto`.

### ==<green>Functions==
```typst
#let greet(name, greeting: "Hello") = [#greeting, #name!]
#greet("Ana")
#greet("Ana", greeting: "Hi")

#let sq = x => x * x           // anonymous function
#let sum(..nums) = nums.pos().sum()   // variadic

#let box-it(body) = rect(inset: 4pt, body)
#box-it[Trailing content block is the last positional arg]
```

> `f.with(a: 1)` pre-applies arguments

### ==<green>Control Flow==

```typst
#if n > 10 [big] else if n > 5 [mid] else [small]

#for x in (1, 2, 3) [Item #x. ]
#for (k, v) in d [#k = #v; ]

#{
  let i = 0
  while i < 3 { i += 1 }
  i
}
```

> `break`, `continue`, and `return` work as expected. Loops and blocks join their results, so a loop yields concatenated content or values.

### ==<green>Operators==

`+ - * /`, `==  !=  <  <=  >  >=`, `and or not`, `in`, `not in`, `+=`, etc. Concatenate strings, arrays, or content with `+`.

### ==<green>Destructuring % Spread==

```typst
#let (a, b) = (1, 2)
#let (x, .., last) = (1, 2, 3, 4)
#let (name: n) = (name: "Bo")
#f(..args)
```

### ==<green>Common Method==

```typst
arr.len()  arr.first()  arr.last()  arr.at(i)  arr.push(x)
arr.map(x => x * 2)  arr.filter(x => x > 1)  arr.fold(0, (a, x) => a + x)
arr.sorted()  arr.rev()  arr.join(", ")  arr.contains(x)  arr.enumerate()
arr.zip(other)  range(5)  range(1, 10, step: 2)

str.len()  str.split(",")  str.trim()  str.replace("a", "b")
str.starts-with("x")  upper(s)  lower(s)  str(42)  int("7")  float("1.5")

dict.keys()  dict.values()  dict.pairs()  dict.at("k", default: 0)  dict.insert("k", v)

calc.max(1, 2)  calc.min  calc.abs  calc.pow(2, 8)  calc.sqrt  calc.round(x, digits: 2)
calc.floor  calc.ceil  calc.rem(7, 3)  calc.sin(30deg)  calc.pi

type(x)  repr(x)
```

### ==<green>In Markup==
-<square> `#x`, `#f(a)`, `#x.field`, `#x.method()` work directly.
-<square> Use parentheses for anything more complex: `#(1 + 2)`.
-<square> In code mode no `#` is needed.
-<square> Statements in markup can end with `;`.

### ==<green>Modules==

```typst
#import "utils.typ": helper, other
#import "utils.typ": *
#import "utils.typ" as u        // u.helper
#include "chapter1.typ"         // paste rendered content
#import "@preview/cetz:x.y.z"   // package from Typst Universe
```

---

## IV. Set Rules (Defualt)

```typst
#set page(
  paper: "a4",                 // "us-letter", ...
  margin: (x: 2cm, y: 2.5cm),
  numbering: "1",              // "i", "1 / 1"
  number-align: center,
  header: [My Report #h(1fr) Draft],
  columns: 1,
  flipped: false,
)
#set text(font: "New Computer Modern", size: 11pt, lang: "en", fill: black)
#set par(justify: true, leading: 0.65em, first-line-indent: 1.2em, spacing: 1.2em)
#set heading(numbering: "1.1.")
#set list(marker: [–], indent: 1em)
#set enum(numbering: "a)")
#set figure(gap: 1em)
#set image(width: 80%)
#set table(stroke: 0.5pt, inset: 6pt)
#set document(title: "My Doc", author: "Me")
```

> -<square> A set rule applies until the end of its enclosing block: `[ #set text(red); only here ]`.
> -<square> Conditional: `#set text(red) if draft`.

---

## V. Show Rules (Transformations)

```typst
#show heading: set text(navy)                    // set rule scoped to element
#show heading.where(level: 1): it => {           // full control
  pagebreak(weak: true)
  block(text(18pt, it.body))
}
#show link: underline
#show "Typst": name => box(fill: yellow, name)   // string selector
#show regex("\d+"): set text(red)                // regex selector
#show <important>: set text(weight: "bold")      // label selector
#show raw.where(block: true): block.with(fill: luma(240), inset: 8pt, radius: 4pt)
#show figure.caption: emph
#show: rest => columns(2, rest)                  // "everything" show rule
```

> Inside it ``=> ...` you can read element fields such as `it.body`, `it.level`, `it.numbering`, `it.text` (raw), and `it.caption`. Returning it keeps the default rendering.

### ==<green>Template Pattern==

```typst
// template.typ
#let paper(title: none, authors: (), body) = {
  set document(title: title)
  set page(numbering: "1")
  set text(font: "Libertinus Serif", size: 11pt)
  set heading(numbering: "1.")
  align(center)[
    #text(17pt, weight: "bold", title) \
    #authors.join(", ")
  ]
  body
}

// main.typ
#import "template.typ": paper
#show: paper.with(title: [On Things], authors: ("A. B.", "C. D."))
= Introduction
...
```

---

## VI. Text Functions

```typst
#text(14pt, fill: blue, weight: "bold", style: "italic")[styled]
#strong[bold]  #emph[italic]  #underline[u]  #strike[s]  #overline[o]
#highlight[hl]  #smallcaps[Small Caps]  #super[2]  #sub[2]
#upper[abc]  #lower[ABC]  #lorem(40)
#raw("let x = 1", lang: "rust")
#quote(block: true, attribution: [Ada])[Quote text.]
#footnote[A footnote.]
#datetime.today().display("[year]-[month]-[day]")
```

---

## VII. Layout

| ==<blue>Function== | ==<blue>Use== |
--------------------------------------
| `align(centre)[...]` | `left right centre top bottom horizon`, combine with `+` |
| `h1em`, `h1fr` | Horizon space (`1fr` pushes things apart) |
| `v(1em)`, `v(1fr)` | Vertical space |
| `pagebreak()`, `pagebreak(weak: true)` | New page |
| `colbreak()` | New column |
| `box(...)` | Inline container |
| `block(fill:, inset:, radius:, stroke:, width:, breakable:)` | Block container |
| `pad(X: 1em, top: 2pt)[...]` | Padding |
| `stack(dir: ltr, spacing: 1em, a, b)` | `ltr rtl ttb btt` |
| `columns(2, gutter: 1em)[...]` | Multi-column region |
| `grid(columns(1fr, 2fr), gutter: 1em, a, b, c, d)` | Layout grid |
| `place(top + right, dx: -1cm, dy: 1cm)[...]` | Absolute positioning (`float: true` for floats) |
| `move(dx:, dy:)`, `rotate(45deg)`, `scale(x: 50%)` | Transformations |
| `hide[...]` | Takes space |
| `layout(size => ...)` | Access the available |
| `measure(content)` | Size of the content (inside `context`) |

> Column/row sizes: `auto`, a fixed length, `1fr`, or a percentage. An integer `n` means n `auto` columns.

### ==<green>Shapes & Images==

```typst
#rect(width: 2cm, height: 1cm, fill: aqua, stroke: 1pt + red, radius: 3pt)
#circle(radius: 1cm)  #ellipse(width: 3cm, height: 1cm)  #square(size: 1cm)
#line(length: 100%, stroke: 0.5pt)
#polygon((0pt, 0pt), (1cm, 0pt), (0.5cm, 1cm))
#image("photo.jpg", width: 60%, fit: "cover")   // png jpg gif svg pdf* webp*
```

>`*` depends on the Typst version.
>Strokes: 2pt + red, or (paint: blue, thickness: 1pt, dash: "dashed").
>Colors: red, rgb("#ff8800"), rgb(255, 0, 0), luma(128), cmyk(...), oklch(...), c.lighten(30%), c.darken(10%), c.transparentize(50%), gradient.linear(red, blue)

---

## VIII. Tables

```typst
#table(
  columns: (auto, 1fr, 1fr),
  align: (left, center, right),
  stroke: none,
  fill: (x, y) => if y == 0 { luma(220) },
  table.header[*Name*][*Qty*][*Price*],
  table.hline(),
  [Apple], [3], [\$1.20],
  table.cell(colspan: 2)[Merged], [x],
)
```

> You can also use `table.vline()`, `table.footer(...)`, and `table.cell(rowspan:, fill:, align:)`. grid takes the same arguments for borderless layout.

---

## IX. Figures, References, Outline, Bibliography

```typst
#figure(
  image("plot.svg", width: 70%),
  caption: [Results.],
) <fig:results>

#figure(table(columns: 2, [a], [b]), caption: [Data.]) <tab:data>

As shown in @fig:results and @tab:data, see also @sec:intro.

= Introduction <sec:intro>      // needs heading numbering to reference

#outline()                                         // table of contents
#outline(title: [Figures], target: figure.where(kind: image))
#outline(target: figure.where(kind: table))

Citation: @knuth1984 or #cite(<knuth1984>, form: "prose")
#bibliography("refs.bib", style: "ieee")           // .bib or Hayagriva .yml
```

> Built-in styles include `"ieee"`, `"apa"`, `"chicago-author-date"`, `"mla"`, and `"nature"`. A custom `.csl` file also works. Use `#ref(<label>, supplement: [Fig.])` or `#set figure(supplement: [Fig.])` to change the reference text.

---

## X. Context, Counters, State, Queries

> ~Anything~ that depends on d**ocument position** must be *inside context*.

```typst
#context counter(page).get().first()        // current page
#context counter(page).final().first()      // total pages
#set page(footer: context [
  #h(1fr) #counter(page).display("1 / 1", both: true)
])

#counter(heading).step()
#counter(figure.where(kind: image)).update(0)

#let mycount = counter("ex")
#mycount.step()  #context mycount.display()

#let s = state("total", 0)
#s.update(x => x + 5)
#context s.get()           // value here
#context s.final()         // value at end

#context {
  let hs = query(heading.where(level: 1))
  for h in hs [#h.body (p. #h.location().page()) \ ]
}

#context here().position()   // location of this point
#context text.size           // read current set-rule value
```

---

## XI. Data Loading

```typst
#let data = json("data.json")
#let rows = csv("data.csv")          // array of arrays
#let cfg = yaml("cfg.yaml")          // also toml(), xml()
#let txt = read("notes.txt")

#table(columns: rows.first().len(), ..rows.flatten())
```

> Paths are relative to the current file. `/abs` is relative to the project root.

---

## XII. CLI

```typst
typst compile main.typ                 # -> main.pdf
typst compile main.typ out.pdf
typst compile main.typ out-{p}.png --format png --ppi 200   # one PNG per page
typst compile main.typ out.svg --format svg
typst watch main.typ                   # recompile on change
typst compile --root .. main.typ       # set project root
typst compile --font-path ./fonts main.typ
typst compile --input mode=draft main.typ   # read via sys.inputs.mode
typst fonts                            # list available fonts
typst init @preview/<template>         # start from a template
typst query main.typ "<label>"         # extract metadata
```

> HTML export exists behind `--features html` and is experimental.

---

## XIII. Common Shortcommings

-<square> Block math needs a space or newline after the opening $ and before the closing $.
-<square> Lengths need units: use 1em, not 1.
-<square> (x) is just x. A one-element array is (x,).
-<square> [...] makes content, "..." makes a string. Many functions accept either, but string methods only work on strings.
-<square> In markup, #f(x) [y] with a space passes no content argument. Write #f(x)[y].
-<square> Set/show rules are lexically scoped. Wrap a section in [...] or {...} to limit them.
-<square> Position-dependent values (counters, here(), query, current text size) require context.
-<square> To reference a heading or equation, set its numbering first.'
-<square> Typst iterates layout to resolve forward references, so totals and the TOC "just work".
-<square> #show: f applies f to the rest of the document. Put it near the top.

---

## XIV. Minimal Starter

```typst
#set document(title: "Report", author: "Me")
#set page(paper: "a4", margin: 2.5cm, numbering: "1")
#set text(font: "New Computer Modern", size: 11pt)
#set par(justify: true)
#set heading(numbering: "1.1")
#show link: set text(blue)

#align(center, text(20pt, weight: "bold")[Report Title])
#align(center)[Me · #datetime.today().display()]

#outline()

= Introduction <intro>
Some text with math $x^2$ and a citation @key.

$ integral_0^1 x dif x = 1/2 $

#figure(rect(width: 4cm, height: 2cm), caption: [A box.]) <fig:box>

See @fig:box and @intro.

#bibliography("refs.bib")
```