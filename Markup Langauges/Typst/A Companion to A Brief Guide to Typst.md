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

-<arrow> **Labels and references:** A label in angle brackets, such as `<intro>`, attaches to the element just before it. Writing `@intro` then makes a reference that Typst resolves to "Section 1", "Figure 2", and so on. The text depends on the kind of element. The same `@` syntax produces a citation when the key matches a bibliography entry instead of a label. Note that there is no space after `@`. The guide's `@` label entry should read @label.

Typography. Typst converts -- and --- to en and em dashes, ... to an ellipsis, and straight quotes to smart quotes that follow the document language. ~ is a non-breaking space, for example in Fig.~3 or Dr.~Smith.

Escapes. Any character that has a meaning in markup (# * _ $ @ \ < [ ]) can be written literally by putting a backslash before it. A literal dollar sign in body text has to be escaped, because otherwise it opens math mode.

Comments work as in C: // comments out the rest of the line, and /* */ comments out a span. They work in all three modes.