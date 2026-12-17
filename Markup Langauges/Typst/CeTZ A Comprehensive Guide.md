# CeTZ: A Comprehensive Guide

## I. Getting Started

### ==<blue>Usage==

This is the minimal starting point in a .typ file:

```
#import "@preview/cetz:0.5.3"
#cetz.canvas({
import cetz.draw: *
...
})
```

Note that draw functions are imported inside the scope of the canvas block. This is recommended as some draw functions override Typst’s functions such as `line` .

