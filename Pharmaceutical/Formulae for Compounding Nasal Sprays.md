# Formulae for Compouding Nasal Sprays

## I. Percent Strength

>  Converts between a prescribed strength and the actual mass you weigh out. The backbone of almost every other step.

```typst
#set text(size: 14pt)

$ "%w/v" = (W / V) times 100 $

- $W$: grams of drug (input or solve)
- $V$: final volume in mL (input)
- $"%w/v"$: strength (usually the input, since the prescription specifies it)
```

---

## II. Mass from Strength

> Direct rearrangement of the formula for percent strength; tells you how much active ingredient (API) goes into the batch.

```typst
#set text(size: 14pt)

$ W = ("%w/v" times V) / 100 $

- $W$: grams to weigh (solve for)
- $"%w/v"$, $V$: from the prescription (input)
```

---

## III. Dilution Equation

> 

```typst
#set text(size: 14pt)

$ C_1V_1 = C_2V_2 $

- $C_1$: concentration of stock solution (input)
- $V_1$: volume of stock needed (solve for)
- $C_2$: desired final concentration (input)
- $V_2$: desired final volume (input)
```