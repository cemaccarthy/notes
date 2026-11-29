# Nomnoml Syntax Guide

## 1. The 6 Basic Rules of Nomnoml Syntax

>1. ==<blue>**A box is text in square brackets:**==
>  - [Order] is a box. Its first line is its name, and the name is also how other lines refer to it.

>2. '`|`' ==<blue>**splits a box into compartments:**==
>  - usually name, fields, methods: [Order|id;total|place()].

>3. ==<blue>**; or a new line starts the next line inside a compartment**==

>4. ==<blue>**A link is box, arrow, box, with optional labels on both sides:**==
>  - [Order] 1 +- 0..* [Line].

>5. ==<blue>**A shape type goes right after the bracket:**==
>  - [<actor>Shopper], [<database>orders].

>6. ==<blue>**A directive is a line that starts with # in the first column:**==
>  - #direction: right.

---

## 2. All 25 Shapes

> The shape type goes between < and >, straight after the opening bracket. 
> Most of the shapes come from UML class, activity, component, and use case diagrams. 

1. `[name]` **= box with a bold title**
  - *used for:*
    - classes
    - components
    - anything
2. `[<abstract>]` **= italicized text**
  - *used for:*
    - abstract classes
3. `[<instance>]` **= underlined text**
  - *used for:*
    - objects in an object diagram
4. `[<reference>]` **= dashed boarder**
  - *used for:*
    - a class defined elsewhere
5. `[<note>]` **= folded corner**
  - *used for:*
    - comments, linked with --
6. `[<package>]` **= tab on top**
  - *used for:*
    - packages, modules; can hold a diagram
7. `[<frame>]` = **name in the corner**
 - *used for:*
   - a bounded context or system; holds a diagram
8. `[<database>]` **= a cylinder**
  - *used for:* 
    - databases, stores
9. `[<pipe>]` = **a horizontal cylinder**
  - *used for:*
    - queues, streams
10. `[<start>]` **= a filled circle**
  - *used for:*
    - start of a flow
11. `[<end>]` **= a dot in a ring**
  - *used for:*
    - end of a flow
12. `[<state>]` **= a rounded box**
  - *used for:*
    - states, activities
13. `[<choice>]` = **a diamond**
  - *used for:*
    - a decision
14. `[<sync>]` **= a thick bar**
  - *used for:*
    - fork and join
15. `[<input>]` **= a parallelogram**
  - *used for:*
    - input and output in flow charts
16. `[<sender>]` **= a pointed box**
  - *used for:*
    - send signal
17. `[<reciever>]` **= a notched box**
  - *used for:*
    - receive signal
18. `[<transciever>]` **= a pointed and notched box**
  - *used for:*
    - send and receive singal
19. `[<actor>]` **= a stick figure**
  - *used for:*
    - people and external systems
20. `[<usecase>]` **= an elipse**
  - *used for:*
    - use cases
21. `[<lolipop>]` **= a ball**
  - *used for:*
    - a provided interface
22. `[<socket>]` **= a cup**
  - *used for:*
    - a required interface
23. `[<table>]` **= a grid**
  - *used for:*
    - small tables
  -  inside it, `|` separates cells and `||` ends a row, so `[<table>t|a|5||b|7]` draws a title "t" above two rows, "a", "5", then "b", and "7".
24. `[<label>]` **= text only**
  - *used for:*
    - captions in the diagram 
25. `[<hidden>]` **= invisible (draws nothing)**
  - *used for:*
    - an invisible anchor for layout

---

## All 18 Arrows

>==<blue>**An arrow has three parts:**==
>> 1. an optional start
>> 2. a line
>> 3. an optional end

1. `-` **= a plain line**
  - *UML meaning:*
    - association
2. `->` **= a line with an open arrowhead**
  - *UML meaning:*
    - directed association
3. `<->` **= arrowheads at both ends**
  - *UML meaning:*
    - two-way association
4. `-->` **= a dashed line with an arrowhead**
  - *UML meaning:*
    - dependency
5. `<-->` **= dashed, arrowheads at both ends**
  - *UML meaning:*
    - two-way dependency
6. `-:>` **= a hollow triangle at the parent**
  - *UML meaning:*
    - generalization (inherits from)
7. `<:-` **= a hollow triangle at the parent, pointing to the left**
  - *UML meaning:*
    - generalization, written parent first
8. `--:>` **= a dashed line, hollow triangle**
  - *UML meaning:*
    - implementation (realizes)
9. `<:--` **= a dashed line, hollow triangle, pointing to the left**
  - *UML meaning:*
    - implementation, parent first
10. `+-` **= a filled diamond at the owner**
  - *UML meaning:*
    - composition (owns, lifetime bound)
11. `+->` **= a filled diamond and an arrowhead**
  - *UML meaning:*
    - composition with direction
12. `o-` **= a hollow diamond at the owner**
  - *UML meaning:*
    - aggregation (has, can outlive)
13. `o->` **= a hollow diamond and an arrowhead**
  - *UML meaning:*
    - aggregation with direction
14. `-o)` **= a ball and a cup at the target end**
  - *UML meaning:*
    - ball and socket
15. `o<-` **= a ball and cup, the other way round**
  - *UML meaning:*
    - ball and socket, reversed
16. `->o` **= an arrowhead ending in a ball**
  - *UML meaning:*
    - provided interface
17. `--` **= a dashed line, no heads**
  - *UML meaning:*
    - note link
18. `-/-` **nothing: the boxes are placed as if linked**
  - *UML meaning:*
    - hidden link
 
> `<-` works too, because it is just a start and a line, although the lists do not mention it.

>The hidden link is more useful than it looks: it pulls two boxes into the same column or row without drawing anything.

--- 

## Text Inside a Box: Compartments, Lines and Escapes

**Inside the brackets, three characters have a job:**
- `|` starts the next compartment
- `;` or a line break starts the next line

**These two are the same box:**
```example
[Order|id: string;total: Money|place();cancel()]
```

```example
[Order|
  id: string
  total: Money|
  place()
  cancel()
]
```

