# CeTZ: A Comprehensive Guide

## I. Getting Started

### ==<blue>Usage==

This is the minimal starting point in a .typ file:

```cetz
#import "@preview/cetz:0.5.3"
#cetz.canvas({
  import cetz.draw: *
  ...
})
```

Note that draw functions are imported inside the scope of the canvas block. This is recommended as some draw functions override Typst’s functions such as `line` .

==<blue>Examples==

```cetz
#import "@preview/cetz:0.5.3"
#cetz.canvas({
  import cetz.draw: *
  // Draw a circle
  circle((0, 0))
  
  // Draw a line
  line((1,-1), (2,1))
})
```

```typst
#import "@preview/cetz:0.5.3"
#cetz.canvas({
  import cetz.draw: *
  circle((0, 0))
  line((1,-1), (2,1))
})
```

### II. Basics

### ==<blue>Custom Types==

Many CeTZ functions expect data in certain formats which we will call types. Note that these are actually made up of Typst primitives.
-<circle> ==`coordinate`==: A position on the canvas specified by any coordinate system.
-<circle> ==`number`==: Any of `float`, `int` or `length`. 
-<circle> ==`style`==: Represents options passed to draw functions that affect how elements are drawn. They are normally taken in the form of named arguments to the draw functions or sometimes can be a dictionary for a single argument.
-<circle> ==`elements`==: One or more elements such as line, rect or group. To pass multiple elements, you can wrap them in curly braces `{}`, like a normal Typst scope.
-<circle> ==`context`==: CeTZ’s internal context object that holds the canvas’ state.

### ==<blue>The Canvas==

The canvas function is what handles all of the logic and processing in order to produce drawings. It’s usually called with a code block `{ ... }` as argument. The content of the curly braces is the body of the canvas. Import all the draw functions you need at the top of the body:

```typst
#cetz.canvas({
import cetz.draw: *
})
```

You can now call the draw functions within the body and they’ll produce some graphics! Typst will evaluate the code block and pass the result to the canvas function for rendering. The canvas does not have typical width and height parameters. Instead its size will grow and shrink to fit the drawn graphic. By default 1 coordinate unit is 1 cm, this can be changed by setting the length: parameter.

### ==<blue>Styling==

You can style draw elements by passing the relevant named arguments to their draw functions. All elements that draw something have stroke and fill styling unless said otherwise.

-<circle> How to fill the draw element
  -<disc> ==**fill**==: `none` or `auto` or `color` or `gradient` or `tiling` (`default: none`)
-<circle> How to stroke the border or the path of the draw element.
  -<disc> ==**stroke**==: `none` or `auto` or `length` or `color` or `dictionary` or `stroke` (`default: black`)

## III. API

### ==<blue>Canvas==

==**make-ctx**==

```cetz
make-ctx(
length: length,
x: number vector,
y: number vector,
z: number vector
) -> context
```

-<circle> Returns an empty context object usable for calling cetz internal functions outsides a canvas.

==**Parameters**==

-<circle> `length` ==<green>`length`==
  -<disc> Used to specify what 1 coordinate unit is.
-<circle> **x** `number` `vector`
  -<disc> Sets up the x vector of the coordinate system to `(x, 0, 0)` or to the given vector.
-<circle> **y** `number` `vector`
  -<disc> Sets up the y vector of the coordinate system to `(0, y, 0)` or to the given vector.
-<circle> **z** `number` `vector`
  -<disc> Sets up the z vector of the coordinate system to `(0, 0, z)` or to the given vector.

==**Canvas**==

```cetz
canvas(
length: length,
x: number vector,
y: number vector,
z: number vector,
baseline: none number coordinate,
debug: bool,
background: none color,
stroke: none stroke,
padding: none number array dictionary,
body none array element
) → content
```

-<circle> Sets up a canvas for drawing on.

