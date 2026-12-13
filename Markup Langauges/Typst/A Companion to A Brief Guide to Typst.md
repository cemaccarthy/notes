A Companion to "A Brief Guide to the Typset *~Typst~*"

> This document explains the ideas behind the reference tables in ~A Brief Guide to the Typeset *"Typst"*~. Its sections use the same Roman numerals, so you can read the two side by side. The guide shows **what to type**. This companion explains **why it works** and **when to use it**.

---

## Preliminaries

**The key idea in Typst is that ==a file switches between three modes==. Most confusion comes from not knowing which mode you are in.**

-<square> Markup mode is the default. Text is just text, and light syntax such as ``*bold*` or `= Heading` formats it. A `.typ` file starts in this mode.
-<square> Code mode is for logic. It starts with `#`, which tells Typst that the next expression is code. After that one expression ends (a function call, a variable, a field access), Typst goes back to markup. Inside a `{ ... }` block, you stay in code mode for the whole block and do not need any more #.
-<square> Math mode is for equations and lives between `$` signs.

**Two kinds of brackets switch modes in the other direction:**

-<square> `[ ... ]` is a ==**content block**==. It switches into markup from code mode, and the result is a value of type content. This is how you pass formatted text to a function: `#text(red)[warning]`.
-<square> `{ ... }` is a ==**code block**==. It runs statements and joins their results.

> The modes nest freely. Markup can contain `#` code, code can contain `[markup]`, and that markup can contain `$math$`. If something does not render as you expected, find the innermost bracket around it to see which mode applies.

**==Styling== is done with two kinds of rule, explained in Sections IV and V:**

-<square> ==**set rules**== change an element's default parameters;
-<square> ==**show rules**== replace or transform how an element is drawn.

> The design goal is that the content of the document stays clean markup, and all the styling sits at the top or in a template.

---

## I. Markup

Markup syntax is lightweight, and most of it is close to Markdown. The rules below are the ones the table in the guide leaves out.

-<arrow> **Paragraphs and breaks:** Typst ignores single newlines in the source and treats them as spaces. A blank line starts a new paragraph. A backslash at the end of a line forces a line break within a paragraph. Use it sparingly, because it is usually a sign that you need a paragraph, a list, or a layout function.

-<arrow> **Emphasis:** `*bold*` and `_italic_` are shortcuts for `#strong[...]` and `#emph[...]`. They cannot start or end in the middle of a word. For partial-word emphasis, call the function: `un#emph[believ]able`.

-<arrow> **Headings:** The number of `=` signs sets the heading level. The space after them is required. Headings are only numbered if you turn numbering on with `#set heading(numbering: ...)`. You need numbering on before you can reference a heading with `@`.

-<arrow> **Lists:** Lines that start with `-` make bullet lists, lines that start with `+` make numbered lists, and lines that start with `/ Term:` make term lists. To nest a list, indent its items further than the parent item. An item continues for as long as the following lines are indented to match it, so one item can hold several paragraphs. A numbered list counts up automatically. You can start it at a specific number by writing `5.` explicitly.

-<arrow> **Raw text:** Single backticks make inline code. Triple backticks with a language tag make a highlighted code block. Nothing inside raw text is interpreted, so it is also the safe way to show Typst syntax literally.

-<arrow> **Labels and references:** A label in angle brackets, such as `<intro>`, attaches to the element just before it. Writing `@intro` then makes a reference that Typst resolves to "Section 1", "Figure 2", and so on. The text depends on the kind of element. The same `@` syntax produces a citation when the key matches a bibliography entry instead of a label.

-<arrow> **Typography:** Typst converts `--` and `---` to en and em dashes, `...` to an ellipsis, and straight quotes to smart quotes that follow the document language. `~` is a non-breaking space, for example in `Fig.~3` or `Dr.~Smith`.

-<arrow> **Escapes:** Any character that has a meaning in markup (`# * _ $ @ \ < [ ]`) can be written literally by putting a backslash before it. A literal dollar sign in body text has to be escaped, because otherwise it opens math mode.

-<arrow> **Comments work as in C:** `//` comments out the rest of the line, and `/* */` comments out a span. They work in all three modes.

## II. Math

### ==<blue>Inline vs. Display==

Typst decides whether an equation is inline or display from spaces alone. If the content touches both dollar signs (`$x^2$`), the equation is inline. If there is a space or a newline after the opening `$` and before the closing $, it is a display (block) equation, centered on its own line. You do not need a separate environment.

**How math syntax is read?**

Math mode is designed to look like the formula itself, but a few rules matter:

-<chevron> Single letters are variables. Multi-letter words are names. `x` is a variable. `pi`, `alpha`, and `sum` are symbols. A word Typst does not recognize, such as `ab`, is an error, because Typst looks it up as a name and finds nothing. Write `a b`(with a space) to multiply two variables.
-<chevron> Parentheses group. In `x^(2n)` and `(a+b)/c`, the parentheses delimit the argument and are removed when rendered. If you want visible parentheses, nest a second pair: `((a+b))/c`.
-<chevron> `/` makes a fraction. It applies to the nearest operand on each side, so group with parentheses when the operand is more than one symbol.
-<chevron> Functions use call syntax without a `#`: `sqrt(x)`, `vec(1, 2)`, `mat(...)`. Inside math function calls, commas separate arguments and semicolons separate rows (in `mat` and `cases`).
-<chevron> Quoted strings are upright text. Use them for words inside equations: `"if"`, `"otherwise"`, `"max"`. For an operator that should behave like `lim` (limits placed underneath), define it with `op(..., limits: #true)`.
-<chevron> Symbol modifiers use dots. `arrow` is a base symbol, `arrow.r` points right, and `arrow.r.long` is longer. This scheme covers hundreds of symbols, so you rarely need to look up an obscure name.
-<chevron> `#` gets you back to code. Write `#x `to insert the value of a Typst variable, or call any regular function.

**Multi-line equations**

Inside a display equation, `\` ends a line and & marks an alignment point. Alignment points alternate between right-aligned and left-aligned columns. A single `&` placed just before each `=` lines the equals signs up, as in the guide's `f(x)` example.

**Numbering and referencing**

Equations are not numbered by default. Turn numbering on with `#set math.equation(numbering: "(1)")`, attach a label after the closing `$`, and reference it with `@`. A multi-line equation gets one number for the whole block.

---

## III. Scripting

Typst has a full scripting language built in. You do not need it for simple documents, but it is what makes templates, generated tables, and reusable components possible.

### ==<blue>Values & Types==

Every value has a type. Typst is dynamically typed, so you never declare types, but they still matter:

-<chevron> `str` and `content` are different. `"hello"` is a string of characters. `[hello]` is formatted content that can contain emphasis, math, and so on. Many functions accept either. String methods such as `.split()` work only on strings, and you cannot generally turn content back into a string.
-<chevron> Lengths always need units. Absolute units are `pt`, `mm`, `cm`, and `in`. `em` is relative to the current font size. A bare `1` is an integer, not a length, so `width: 1` is an error.
-<chevron> Ratios (`50%`) are relative to the available space. Fractions (`1fr`) share out whatever space is left over after fixed-size items, in proportion: `1fr` and `2fr` split the leftover space one-third and two-thirds.
-<chevron> Arrays and dictionaries both use parentheses. `(1, 2)` is an array, `(a: 1)` is a dictionary, and `(:)` is an empty dictionary. Because `(x)` is just a parenthesized `x`, a one-element array needs a trailing comma: `(x,)`.
-<chevron> `none` means "nothing" and renders as nothing. `auto` means "let Typst decide", and many parameters default to it.

### ==<blue>Variables==

-<chevron> `let` binds a name, and the name is visible until the end of the enclosing block. In markup you write `#let`. Inside a code block you write just `let`. Variables are mutable within their scope (`x += 1`). A function, however, cannot change a variable defined outside it. For document-wide mutable values, use state (Section X).

### ==<blue>Functions==

You define a function with `let name(params) = body`. The body is a single expression, often a content block or a code block.

-<chevron> **Positional parameters come first:** Named parameters have defaults (`greeting: "Hello"`) and are passed by name.
-<chevron> **Trailing content blocks:** when a call is followed directly by `[...]`, that block becomes the last positional argument. This is why `#rect(inset: 4pt)[text]` works. Several blocks in a row each become an argument.
-<chevron> **Anonymous functions use** `x => expr` **or** `(a, b) => expr`**:** They are what you pass to map, filter, and show rules.
-<chevron> Argument sinks (`..args`) collect any number of arguments. `args.pos()` returns the positional ones, and `args.named()` returns the named ones.
-<chevron> `with()` pre-fills arguments and returns a new function. It is mainly used with show rules and templates.

> Functions are **pure**. They cannot change anything outside themselves. They return a value, and that value is usually content to be placed in the document.

### ==<blue>Control flow==

`if/else if/else`, `for`, and `while` work as you would expect. The Typst-specific part is that they are **expressions and they join their results**. A `for` loop whose body produces content yields all of that content placed together, so a loop can generate a list of items or a set of table cells directly. In the same way, a code block yields every value its statements produce, joined together (content is concatenated, and `none` disappears). If a block produces values you did not intend to output, assign them to a variable instead.

`for` can loop over arrays, the characters of a string, or the key–value pairs of a dictionary. You can destructure in the loop header: `for (k, v) in dict`.

## ==<blue>Operators==

Arithmetic, comparison, and logic look as you would expect. Typst uses the words and, or, and not, not && or !. in tests membership in arrays, dictionaries, and strings. + concatenates strings, arrays, and content. * repeats a string or array by an integer.

Destructuring and spreading

A let can unpack an array or a dictionary on its left side. .. in a pattern skips the middle ((first, .., last)) or collects the rest ((first, ..rest)). The same .. used in a function call spreads an array or dictionary into separate arguments. This is how you pass a computed list of cells to table.

Methods and the standard library

Values have methods called with a dot (arr.map(...), str.split(",")). Arrays and strings are immutable. Most methods return a new value, but push, insert, and remove change the variable in place. Maths functions live in the calc module (calc.max, calc.round, and so on). Use type(x) and repr(x) for debugging when a value does not look as you expect.

Embedding code in markup

In markup, # reaches as far as one "simple" expression: a name, a field access, a method call, or a function call with its brackets. Anything containing operators needs parentheses: write #(a + b), not #a + b (the second one inserts a followed by the text "+ b"). If you need a statement to end before ordinary text that follows it, finish it with ;.

Modules

• #import "file.typ": name brings in specific definitions. : * brings in everything. as alias keeps them in a namespace.
• #include "file.typ" evaluates the file and inserts its rendered content at that point. Use it to split chapters into separate files.
• Packages from Typst Universe are imported as @preview/name:version. Typst downloads them on first use and caches them. Always give an exact version, for reproducibility.