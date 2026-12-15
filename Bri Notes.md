# Harmonizing Non-Chord Tones

> **Non-harmonic tones** are essential for ~good melodic design~, and for ~maintaining balance between consonance & dissonance~. 

---

## Structure of This Document

I. ~Types of Non-Harmonic Tones~

---

## Types of Non-Harmonic Tones

The majority of non-harmonic tones are found in music containing scalar passages or other step-wise movement. The non-harmonic tones may be diatonic, chromatic, or some combination of the two.

Non-harmonic tones can be divided into two groups: *passing tones*, and *neighbour tones*. 

==<blue>~**Passing Tones**~==

-<circle> A passing tone connects two different chord tones through step-wise movement, in one direction. 
  -<square> These two chord tones may belong to the same chord or to different chords. 
-<circle> A passing tone is usually accented, and typically falls on a weak beat, or an up-beat. 

```typst
#import "@preview/typed-scores:0.7.0": *

#let ring(x, y, r: 0.18cm) = place(top + left,
  dx: x - r, dy: y - r,
  circle(radius: r, stroke: 0.8pt + red))

#box[
  #score(
    scale: 0.6,
    time: "4/4",
    bars: (
      (notes: "a4:e - b4 - c5 - d5 e5 - d5 - c5 - b4"
       lyrics: "Walk -- ing down the road _ _ _"),
      (notes: "a4:q. g4:e f4 - g4 - a4 - f4"),
      (notes: "g4:e - d4 r:q r:h"),
    ),
  )
  #place(top + left, dx: 1.25cm, dy: -0.27cm,
    text(11pt, weight: "bold")[Am])
  #place(top + left, dx: 5.9cm, dy: -0.27cm,
    text(11pt, weight: "bold")[D7])
  #place(top + left, dx: 9.75cm, dy: -0.27cm,
    text(11pt, weight: "bold")[G])

  #ring(2.085cm, 0.605cm)
]
```