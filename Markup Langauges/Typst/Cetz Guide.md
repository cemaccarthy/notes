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

})
```

> You can now call the draw functions within the body and they'll produce graphics. Typst will evaluate the code block and pass the result to the `canvas` function for rendering.

The canvas does not have typical `width` and `height` parameters. Instead its size will grow and shrink to fit the drawn graphic. ==By default 1 coordinate unit is 1cm==, this can be changed by setting the length parameter.

### ==<blue>Styling==

You can style draw elements by passing the relevant named arguments to their draw functions. All elements that draw something have **~stroke~** and **~fill~** styling unless said otherwise.

1. **How to Fill the Drawn Element**
  -<chevron> `fill: color` or `fill: none`
  -<chevron> default = `none`
2. **How to Stroke the Border or The Path of the Draw Element:**
  -<chevron> `stroke` *with* `none`, *or* `auto`, or `length`, *or* `colour`, *or* `dictionary`, *or* `stroke`
  -<chevron> default = `none`
3. **How to Fill Self-Intersecting Paths. Can be "non-zero" or "even-odd":**
  -<chevron> `fill-rule` *with* `string`
  -<chevron> default = `non-zero`

```cetz
#import "@preview/cetz:0.5.3"
#cetz.canvas({
  import cetz.draw: *
  // Draws a red circle with a blue border
  circle((0, 0), fill: red, stroke: blue)

  // Draws a green line
  line((0, 0), (1, 1), stroke: green)
})
```

```typst
#import "@preview/cetz:0.5.3"
#cetz.canvas({
  import cetz.draw: *
  circle((0, 0), fill: red, stroke: blue)
  line((0, 0), (1, 1), stroke: green)
})
```

Instead of having to specify the same styling for each time you want to draw an element, you can use the `set-style` function to change the style for all elements after it, like a Typst `set` rule. You can still pass styling to a draw function to override what has been set with `set-style`. You can also use the `fill` and `stroke` functions as a shorthand to set the fill and stroke respectively.

```cetz
#import "@preview/cetz:0.5.3"
#cetz.canvas({
  import cetz.draw: *
  // Draws an empty square with a black border
  rect((-1, -1), (1, 1))

  // Sets the global style to have a fill of red and a stroke of blue
  set-style(stroke: blue, fill: red)
  circle((0,0))

  // Draws a green line despite the global stroke being blue
  line((), (1,1), stroke: green)
})
```

```typst
#import "@preview/cetz:0.5.3"
#cetz.canvas({
  import cetz.draw: *
  rect((-1, -1), (1, 1))
  set-style(stroke: blue, fill: red)
  circle((0,0))
  line((), (1,1), stroke: green)
})
```

When using a dictionary for a style, it is important to note that they update each other instead of overriding the entire option like a non-dictionary value would. For example, if the stroke is set to `(paint: red, thickness: 5pt)` and you pass `(paint: blue)`, the stroke would become `(paint: blue, thickness: 5pt)`.

```cetz
#import "@preview/cetz:0.5.3"
#cetz.canvas({
  import cetz.draw: *
  // Sets the stroke to red with a thickness of 5pt
  set-style(stroke: (paint: red, thickness: 5pt))

  // Draws a line with the global stroke
  line((0,0), (1,0))

  // Draws a blue line with a thickness of 5pt because dictionaries update the style
  line((0,0), (1,1), stroke: (paint: blue))

  // Draws a yellow line with a thickness of 1pt because other values override the style
  line((0,0), (0,1), stroke: yellow)
})
```

```typst
#import "@preview/cetz:0.5.3"
#cetz.canvas({
  import cetz.draw: *
  set-style(stroke: (paint: red, thickness: 5pt))

  line((0,0), (1,0))

  line((0,0), (1,1), stroke: (paint: blue))

  line((0,0), (0,1), stroke: yellow)
})
```

You can also specify styling for each type of element. ==Note that dictionary values will still update with its global value==, the full hierarchy is `function > element type > global`. When the value of a style is `auto`, it will become exactly its parent style.

```cetz
#import "@preview/cetz:0.5.3"
#cetz.canvas({
  import cetz.draw: *
    set-style(
    // Global fill and stroke
    fill: green,
    stroke: (thickness: 5pt),
    // Stroke and fill for only rectangles
    rect: (stroke: (dash: "dashed"), fill: blue),
  )
  rect((0,0), (1,1))
  circle((2.5, 0.5))
  rect((4, 0), (5, 1), stroke: (thickness: 1pt))
})
```

```typst
#import "@preview/cetz:0.5.3"
#cetz.canvas({
  import cetz.draw: *
    set-style(
    // Global fill and stroke
    fill: green,
    stroke: (thickness: 5pt),
    // Stroke and fill for only rectangles
    rect: (stroke: (dash: "dashed"), fill: blue),
  )
  rect((0,0), (1,1))
  circle((2.5, 0.5))
  rect((4, 0), (5, 1), stroke: (thickness: 1pt))
})
```

### ==<blue>Coördinate Systems==

A `coordinate` is a position on the canvas on which the picture is drawn. They take the form of dictionaries and the following subsections define the key-value pairs for each system. Some systems have a more implicit form as an array of values and CeTZ attempts to infer the system based on the element types.

==By default 1 coordinate unit is `1cm`==, this can be changed by setting the length parameter of canvas.

**XYZ:** defines a point `x` units right, `y` units upward and `z` units away.

1. `x: number`: the number of units in the `x` direction.
2. `y: number`: the number of units in the `y` direction.
3. `z: number`: The number of units in the `z` direction.

The implicit form can be given as an array of two or three numbers, as in `(x, y)` or `(x, y, z)`.

```cetz
#import "@preview/cetz:0.5.3"
#cetz.canvas({
  import cetz.draw: *
  line((0,0), (x: 1))
  line((0,0), (y: 1))
  line((0,0), (z: 1))

  // Implicit form
  line((2, 0), (3, 0))
  line((2, 0), (2, 1, 0))
  line((2, 0), (2, 0, 1))
})
```

```typst
#import "@preview/cetz:0.5.3"
#cetz.canvas({
  import cetz.draw: *
  line((0,0), (x: 1))
  line((0,0), (y: 1))
  line((0,0), (z: 1))

  // Implicit form
  line((2, 0), (3, 0))
  line((2, 0), (2, 1, 0))
  line((2, 0), (2, 0, 1))
})
```