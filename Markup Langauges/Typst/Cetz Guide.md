# Navigating CeTZ for Typst

## I. Getting Started

**The minimal starting point for any CeTZ document:**

```cetz
#import "@preview/cetz:0.5.3"
#cetz.canvas({
  import cetz.draw: *
  ...
})
```

**Example:**

```cetz
#import "@preview/cetz:0.5.3"
#cetz.canvas({
  import cetz.draw: *
  circle((0, 0))
  line((0, 0), (2, 1))
})
```

```typst
#import "@preview/cetz:0.5.3"
#cetz.canvas({
  import cetz.draw: *
  circle((0, 0))
  line((0, 0), (2, 1))
})
```

---

## II. Basics

### ==<blue>Custom Types==

Many CeTZ functions ~expect data in certain formats~ which we will call ==types==. *Note that these are actually made up of Typst primitives.*

-<square> `coordinate`: a position on the canvas specified by any coordinate system.
-<square> `number`: any of `float`, `int`, `or length`. 
-<square> `style`: represents options passed to draw functions that affect how elements are drawn. They are normally taken in the form of named arguments to the draw functions or sometimes can be a dictionary for a single argument.

### ==<blue>The Canvas==

The `canvas` function is what handles all of the logic and processing in order to produce drawings. It's usually called with a code block `{...}` as argument. The content of the curly braces is the body of the canvas. ==Import all the draw functions you need at the top of the body==:

```cetz
#import "@preview/cetz:0.5.3"
#cetz.canvas({
  import cetz.draw: *
  circle((0, 0))
  line((0, 0), (2, 1))
})
```