# ABC Notation: A Reference Guide

## I. Document Structure

### ==<blue>The Minimal Tune==

```abc
X:1
T:Simple Scale
M:4/4
K:C
CDEF GABc | cbAG FEDC |]
```

**A tune has two parts:**

1. ==Header:== this is where infromation field are enter, one per line. It **must** start with `X:` and it **must** end in `K:`.
2. ==Body:== this is where the music is written. It starts one line after `K:`

### ==<blue>Header Order Rules==

-<circle> `X:` (the *reference number*) comes first.
-<circle> `T:` (the *title*) should come second.
-<circle> `K:` (the *key*) comes last. Everything after it is the music. 
-<circle> Any other infromation fields can go between `T:` and `K:`, in any order. 

### ==<blue>Tunebooks== 

A tunebook is simple a `.acb` file that contains within it more than one tune. 

-<circle> Tunes are seperated with ==one blank line==. A blank line ends a tune.
-<circle> Give each tune it's own `X:` (reference) number. 
-<circle> Anything before the first `X:` is the ==file header==. Its fields and directives apply to every tune in the file. 

```abc
X:1
T:First Tune
K:G
GABc d2b2 |]

X:2
T:Second Tune
K:D
DEFT A2E2 |]
```

