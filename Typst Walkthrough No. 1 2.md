# Typst Walkthrough: No. 1

> A friendly, step-by-step tour that builds a real document from a blank page and explains every choice along the way.

---

## Before Commencing to the Rest of the Guide

### A: ==<green>What is Typst==

Typst is a ==**typesetting system**==: you write *plain text* with a little *light markup*, and Typst turns it into a ~beautifully laid-out PDF~. If that sounds like LaTeX, you're not wrong. The two tools share a goal, but Typst goes about it in a very different way.

Where LaTeX can feel like **negotiating with an ancient bureaucracy**, Typst feels more like **chatting with a helpful colleague**. Its error messages point at the actual problem. It compiles so fast that the preview updates while you type. And its syntax has one consistent idea at its core, so once you understand that idea, everything else falls into place. We'll get to that idea shortly. It's mostly about a single character: `#`.

What Typst isn't is *a word processor*. There's no ribbon of buttons and no dragging images around with your mouse. You **describe what your document is** (a heading here, a figure there, this is emphasized), and you **describe separately how those things should look**. That split between content and style is the secret to documents that stay consistent no matter how long they grow.

### B: ==<green>Getting Set-Up==

You have **~two good options~**, and you can't really go wrong with either. 

1. ==<blue>**The Web App:**==
  -<chevron> The quickest way to start is the official web editor at `typst.app`. Make a free account, create a new project, and you'll get an editor on the left with a live preview on the right. Nothing to install, fonts are already there, and you can share projects with collaborators.
2. ==<blue>**The Command Line:**==
  -<chevron> If you prefer your own text editor, install the Typst CLI. It's a single small program, available through most package managers or from the project's GitHub releases. Once it's installed, two commands are all you need for now:

> ```typst
> typst compile report.typ    # produces report.pdf
> typst watch report.typ      # recompiles every time you save
> ```

-<square> A good suggestion is to run typst watch in a terminal, open the PDF in a viewer that reloads automatically, and put your editor beside it. Many editors also have Typst extensions that add syntax highlighting and an inline preview, and they're well worth a minute to set up.

3. ==<blue>**What Will Be Built and Demonstrated Within This Article**==
  -<chevron> Learning a tool in the abstract is boring, so this article makes something. Over the course of this guide, there will be built a short report called ~"The Care and Feeding of a Sourdough Starter."~ It's a small, cheerful document, but it will have everything a real one needs: 
    1. *A title*
    2. *numbered sections*
    3. *lists*
    4. *a figure*
    4. *a table*
    5. *a couple of equations*
    6. *cross-references*
    7. *a footnote*
    8. *a table of contents*
    9. *and a bibliography.*
  -<chevron> Create a file called `report.typ` before begining.

--- 

## I. Basic Document Structure

### A: ==<green>A Minimal Document:==
-<chevron> Type this into your file:
  -<arrow> `A sourdough starter is a living culture of wild yeast and bacteria.`
-<chevron> Save it, and there it is: a page with your sentence on it. No preamble, no `\documentclass`, no `\begin{document}`. Typst assumes that if you wrote words, you probably want them on a page. It picks sensible defaults (an A4 page, a pleasant serif font, reasonable margins) so you can start writing immediately and worry about appearance later.
  -<arrow> That's an important part of Typst's philosophy. You never *have to configure anything*, but **you can configure everything**. 

### B: ==<green>Paragraphs & Line Breaks:==
-<chevron> Now add a bit more:

```typst
A sourdough starter is a living culture of wild yeast and bacteria.
It lives happily in a jar on your counter,
and with a little care it will outlive most houseplants.

Keeping one is less about precision and more about rhythm.
```

-<chevron> Notice that the first three lines end up as one flowing paragraph. Typst ~treats a single line break~ in your source **like a space**. That's deliberate, because it lets you break lines wherever is comfortable in your editor (some people like one sentence per line, which makes version control diffs lovely) without affecting the output.
-<chevron> To start a new paragraph, leave a blank line, as in the example above before the last sentence.
-<chevron> If you really do want a line break inside a paragraph, say in an address or a poem, end the line with a backslash:

```typst
The Starter Society \
42 Fermentation Lane \
Rising Hills
```

  -<chevron> You'll rarely need it, but it's good to know it's there.

---

## II. Text Markup

### A: ==<green>Emphasis and Strong Emphasis==
-<chevron> Typst's markup will feel familiar if you've ever written Markdown, though with a couple of twists:

```typst
A starter is *alive*, which means it can also be _neglected_.
```

-<chevron> Asterisks make text **strong** (bold by default), and underscores make it *emphasized* (italic by default). Note the words "by default." These marks describe meaning, not appearance. You're saying "this word matters" or "this word is stressed," and later you'll be free to decide that strong text should be dark red instead of bold. Section 6 shows exactly how.
-<chevron> For inline code or other literal text, use backticks, just as in Markdown: `flour:water`. Triple backticks give you a code block, complete with syntax highlighting if you name a language.

### B: ==<green>Headings== 

-<chevron> Headings use ~equals signs~, *one per level*:

```typst
= Introduction
A sourdough starter is a living culture of wild yeast and bacteria.

= Daily Care
== Feeding
== Storage
```

-<chevron> One = gives a top-level section, two give a subsection, and so on. Why equals signs instead of Markdown's #? Because in Typst, ~# has a much more important job~, which Section 4 explains. It's a small adjustment, and after an hour you won't even notice it.

### C. ==<green>Lists==

-<chevron> Lists come in three flavours, and each has its own little marker.
  1. ==<blue>~Use a hyphen for an unordered list:~==

```typst
You will need:
- a glass jar
- flour (whole wheat or rye gets things going fastest)
- water
- patience
```
      
    -<arrow> Indent an item to nest it under the one above. Typst works out the structure from your indentation, so there's no special syntax to remember.

  1. ==<blue>~Ordered Lists~==
    -<arrow> Use a plus sign when the order matters:

```typst
+ Discard all but a spoonful of the starter.
+ Add equal weights of flour and water.
+ Stir, cover loosely, and wait.
```

-<chevron> You might wonder why it's `+` and not `1`. as in Markdown. Typst numbers the items for you, so you can reorder steps freely without renumbering anything by hand. (If you really want explicit numbers, `1.` works too.)

  1. ==<blue>~Term Lists~==
    -<arrow> Finally, there's a list for definitions, which is perfect for a glossary:

```typst
/ Levain: A portion of starter built up specifically for one bake.
/ Hooch: The greyish liquid that collects on a hungry starter.
```

-<chevron> The slash, a term, a colon, and a description. Simple, and much nicer than wrestling a table into acting like a glossary.

---

## III. Code Mode

> Here's the one big idea mentioned in Section 1. Once it clicks, Typst stops being a collection of syntax rules and becomes a single coherent system.

### A: ==<green>****Markup Mode & Code Mode****==

-<chevron> Everything you've written so far has been in markup mode: you type text, and it appears on the page. But Typst also has a code mode, a small and friendly programming language that lives inside your document. The `#` character is the doorway between the two.
-<chevron> When Typst sees `#` in your text, it reads the next thing as code, evaluates it, and drops the result into your document. Then it slips straight back into markup. Try this:

```typst
Two plus two is #(2 + 2).
```

-<chevron> You'll see "Two plus two is 4." That's the whole trick. Everything in Typst, from images to tables to the page layout itself, is reached through this one doorway.
-<chevron> There's also a doorway in the other direction. Inside code, square brackets `[...]` take you back into markup, giving you a piece of content. You'll see this constantly, as in the very next section.

### B: ==<green>Function Calls==

-<chevron> Most of what you do in code mode is call ==**functions**==. Typst comes with lots of them, and they look the way you'd expect:

```typst
#text(fill: green)[This sentence is a healthy shade of green.]

#lorem(30)
```

-<chevron> The first line calls the `text` function with a named argument, `fill: green`, followed by a content block in square brackets. That trailing block is a lovely piece of design: whenever a function's ~last argument is content~, you can **write it in brackets right after the parentheses instead of cramming it inside**. It reads almost like markup, because it nearly is.
-<chevron> The second line calls `lorem`, which produces placeholder text. It's handy while you're working on layout and haven't written the words yet.

> **A quick note on named versus positional arguments:** ~positional arguments~ are matched *by order*, and ~named arguments~ are *matched by name*. Named arguments make *code self-documenting*. `text(fill: green)` tells you exactly what's going on, while a mystery `text(green)` would make you guess. (It happens to work too, because Typst is clever about types, but being explicit is kind to your future self.)

### C: ==<green>Variables & User-Defined Functions==

-<chevron> You can store values for later with let:

```typst
#let jar = [the Jar of Destiny]

Every morning, I lift the lid on #jar and check for bubbles.
```

-<chevron> Variables can hold anything: numbers, strings, content, colours, lengths, even functions. Speaking of which, you can define your own functions just as easily:

```typst
#let tip(body) = text(fill: rgb("#2e7d32"), [*Tip:* #body])

#tip[A rubber band around the jar marks how high it started.]
```

-<chevron> Now `tip` is a reusable little component. If you ever decide tips should be blue, you change it in one place and every tip updates. This is the content-versus-style split in action, and the next sections take it much further.

---

## IV. Set Rules

So far the report has used Typst's defaults. They're good, but every document deserves its own design decisions. The tool for this is the set rule.

A set rule says, *"from here on, whenever you use this function, use these arguments by default."* It's written as `#set` followed by what looks exactly like a function call. Set rules usually live at the top of your file, where they act like your document's settings panel.

### A: ==<green>Page Configuration==

1. ==<blue>~Paper Size & Margins~==

```typst
#set page(
  paper: "us-letter",
  margin: (x: 2.5cm, y: 3cm),
)
```

  -<arrow> This example uses US Letter, but use `"a4"` if you're anywhere other than North America. That's the default anyway, so you could leave it out entirely. The margins use a dictionary with `x` and `y` keys to set horizontal and vertical margins separately. You could also write a single value like `margin: 2.5cm` for all four sides, or spell out `top`, `bottom`, `left`, and `right` individually.
  -<arrow> Why bother with slightly larger top and bottom margins? Because a page number is about to go at the bottom, and a little extra breathing room keeps it from crowding the text. Also notice that Typst wants explicit units, such as `cm`, `mm`, `in`, or `pt`. A bare `2.5` would be an error, and honestly that's a kindness, since it prevents a whole class of "why is this margin microscopic?" mysteries.

2. ==<blue>~Page Numbering~==
  -<arrow> Add one more argument to the same rule:

```typst
#set page(
  paper: "us-letter",
  margin: (x: 2.5cm, y: 3cm),
  numbering: "1",
)
```

  -<arrow> The numbering argument takes a pattern. `"1"` means plain Arabic numerals, `"i"` gives lowercase Roman numerals (lovely for front matter), and `"1 of 1"` gives you `"3 of 7"` style numbering automatically. Typst knows the total page count even though it hasn't finished laying out the document. It quietly runs layout a few times until everything settles.

### C: ==<green>Text Configuration==

1. ==<blue>~Font Selection~==

```typst
#set text(font: "New Computer Modern")
```

  -<arrow> Font choice sets the whole mood of a document, so it's worth a moment's thought. New Computer Modern gives the classic academic look that LaTeX users will recognize instantly. Typst's own default, Libertinus Serif, is a bit warmer and more bookish. Both come bundled with Typst, so they'll work everywhere without any extra setup.
  -<arrow> For a friendly report about bread, something warmer still would also suit. If you have other fonts installed (or you're on the web app, which offers a large library), try swapping in a few and watching the preview. That instant feedback is one of the real joys of Typst. To see what's available from the command line, run `typst fonts`.

2. ==<blue>~Font Size & Language~==

```typst
#set text(
  font: "New Computer Modern",
  size: 11pt,
  lang: "en",
)
```

  -<arrow> Eleven points is a comfortable reading size for a printed page. Typst defaults to 11pt as well, but writing it explicitly documents your intent. The `lang` setting matters more than it looks: it tells Typst which hyphenation rules to use, which quotation marks are "smart" for your language, and what to call things like "Figure" and "Table" automatically. Write in French, set `lang: "fr"``, and your figures become Figure with French typographic spacing, all for free.

### D: ==<green>Paragraph Configuration==

```typst
#set par(
  justify: true,
  first-line-indent: 1.2em,
)
```

-<chevron> Justified text gives that clean, book-like column with straight edges on both sides. Typst's line-breaking algorithm is smart enough to make it look good rather than full of awkward gaps. Some people prefer ragged-right text for readability on screen, and that's a perfectly valid choice too. Just leave out `justify`.
-<chevron> The first-line indent is a classic typographic convention: paragraphs are marked by an indent rather than a blank gap. Notice the unit, `em`, which is relative to the current font size. So if you ever bump the text up to 12pt, the indent scales with it. Relative units like `em` are your friend for anything that should feel proportional to the text.

### E: ==<green>Heading Numbering==

```typst
#set heading(numbering: "1.1")
```

-<chevron> Remember numbering patterns from the page numbers? Same idea here. Now your sections read "1 Introduction," "2 Daily Care," "2.1 Feeding," and so on. Try `"I.a"` for a more old-fashioned outline feel, or `"1.1."` if you like a trailing dot.
-<chevron> Numbering isn't only cosmetic. As Section 8 shows, you need numbered headings if you want to write "see Section 2" and have Typst fill in the number for you.

---

## V. Show Rules

-<chevron> ~Set rules~ *adjust the arguments of elements*. But sometimes you want to change how something looks in a way no argument covers. You might want a line under every top-level heading, or a particular word always highlighted. **That's what show rules are for**, and they're where Typst really starts to feel like magic.

### A. ==<green>Show-Set Rules==

-<chevron> The simplest show rule pairs a selector with a set rule:

```typst
#show heading: set text(fill: rgb("#6d4c41"))
#show link: set text(fill: blue)
```

-<chevron> Read the first line as "for headings, set the text colour to a warm brown." Text elsewhere is unaffected, because the set rule only applies inside headings. The second line makes links blue, which helps readers spot them, especially in a PDF they'll read on screen.
-<chevron> Why brown? The report is about bread, and a crusty-loaf brown ties the visual style to the subject. Small touches like this make a document feel designed rather than defaulted.
-<chevron> You can narrow the selector, too. `heading.where(level: 1)` targets only top-level headings, leaving subsections alone.

### B. ==<green>Function-Based Show Rules==

-<chevron> The more powerful form gives Typst a function that receives the element and returns whatever you like in its place:

```typst
#show heading.where(level: 1): it => block(
  width: 100%,
  inset: (bottom: 0.3em),
  stroke: (bottom: 0.5pt + luma(150)),
  below: 1em,
  it,
)
```

-<chevron> It's worth unpacking slowly, because this pattern unlocks almost everything.
-<chevron> The `it => ...` part is an anonymous function, and `it` is the heading being shown. The rule wraps that heading in a `block` that spans the full width, gives it a little padding at the bottom, and draws a thin grey line along its bottom edge. The `0.5pt + luma(150)` is a stroke: a thickness plus a colour, where `luma(150)` is a medium grey. Then `below: 1em` adds space between the heading and the text that follows.
-<chevron> Notice that it itself, not just its text, goes into the block. That keeps the section number and the brown colour from the earlier rule. Writing `it.body` instead would give only the heading's words, without the number. Sometimes that's exactly what you want, but not here.
-<chevron> There's one more show rule worth knowing about, the "everything" rule:

```typst
#show: rest => columns(2, rest)
```

-<chevron> With no selector, the function receives the entire rest of the document. This example would set everything that follows in two columns. The report doesn't use it, but keep it in mind. It's the foundation of how templates work, and Section 10 returns to it.

### C: ==<green>Title Block Design==

-<chevron> Typst doesn't impose a particular title page on you, which means you get to design one. Here's something simple and elegant:

```typst
#align(center)[
  #text(size: 22pt, weight: "bold")[The Care and Feeding of a Sourdough Starter]

  #v(0.5em)
  A Practical Guide for the Patient Baker

  #v(0.3em)
  #text(size: 10pt, fill: luma(100))[
    Jordan Baker · #datetime.today().display("[month repr:long] [day], [year]")
  ]
]

#v(1.5em)
```

-<chevron> he align function centres everything inside its content block. The `text` function appears again for a large bold title, `v` (for vertical space) to add breathing room, and a smaller grey line for the byline. The date comes from `datetime.today()`, so it updates whenever you compile. The `display` pattern spells the month out in full, giving something like "December 12, 2026."
-<chevron> It's also good practice to set the document's metadata near the top of the file:

```typst
#set document(title: "The Care and Feeding of a Sourdough Starter", author: "Jordan Baker")
```

-<chevron> This doesn't change anything you can see on the page, but it fills in the PDF's properties. Your title shows up in the reader's window bar instead of "report.pdf," and search tools can find it.