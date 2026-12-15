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

## II. Basics

### ==<blue>Custom Types==

