# A Brief Guide to the Typeset "Typst"

> Typst is a markup-based typesetting system (and scripting language) built as a modern, open-source alternative to LaTeX. Written in Rust, it takes plain-text .typ files with markup, math, and built-in scripting and compiles them into formatted documents like PDFs, SVGs, PNGs, and HTML.

---

## Preliminaries

- A `.typ` file starts in ==markup mode==. 
  - `#` switches to code for *one expression*.
- `[...]` is a ==content block== (markup code inside).
- `{...}` is a ==code block==. 
- Everything is stylized with ==set rules== (defults), and show ==rules== (transformations). 
- 