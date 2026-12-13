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

