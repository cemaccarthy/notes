# Formulae for Compouding Nasal Sprays

### I. Percent Strength

>  Converts between a prescribed strength and the actual mass you weigh out. The backbone of almost every other step.

```typst
#set text(size: 14pt)

$ "%w/v" = (W / V) times 100 $

- $W$: grams of drug _(input or solve)_
- $V$: final volume in mL _(input)_
- $"%w/v"$: strength _(usually the input, since the prescription specifies it)_
```

---

### II. Mass from Strength

> Direct rearrangement of the formula for percent strength; tells you how much active ingredient (API) goes into the batch.

```typst
#set text(size: 14pt)

$ W = ("%w/v" times V) / 100 $

- $W$: grams to weigh _(solve for)_
- $"%w/v"$, $V$: from the prescription _(input)_
```

---

### III. Dilution Equation

> Lets you compound from a commercial stock solution or concentrate instead of raw powder. Units of C<sub>1</sub> and C<sub>2</sub> must match; so must V<sub>1</sub> and V<sub>2</sub>.

```typst
#set text(size: 14pt)

$ C_1V_1 = C_2V_2 $

- $C_1$: concentration of stock solution _(input)_
- $V_1$: volume of stock needed _(solve for)_
- $C_2$: desired final concentration _(input)_
- $V_2$: desired final volume _(input)_
```

---

### IV. Alligation Alternate

> Mixing two different strengths to hit a target in between — e.g. combining a concentrate with a diluent vehicle.

```typst
#set text(size: 14pt)

$ "Parts"_"high" &= abs(C_"low" - C_"desired") \
  "Parts"_"low"  &= abs(C_"high" - C_"desired") $

- $C_"high"$, $C_"low"$: strengths of the two stocks _(input)_
- $C_"desired"$: target strength, must lie between them _(input)_
- $V_"final"$: batch size _(input)_
- $V_"component"$ volume of each stock _(solve for)_
```

---

### V. Dose per Actuation

> The central nasal-spray equation. Rearranged as C = D / v, it tells you what concentration to compound so each actuation delivers the intended dose.

```typst
#set text(size: 14pt)

$ D = C times v $

- $D$: drug delivered per spray, in mcg or mg _(solve for, or input if the prescription specifies "X mcg per spray")_
- $C$: concentration in mg/mL _(input or solve)_
- $v$: metered spray volume in mL, typically 0.05–0.14 mL depending on the pump _(input, from the pump spec)_
```

---

### VI. Required Concentration for a Multi-Spray Dose

> Adjusts concentration when the regimen calls for more than one spray per dose, so you don't accidentally double-dose.

```typst
#set text(size: 14pt)

$ C = D_"total" / (v times n) $

- $D_"total"$: total dose per administration _(input)_
- $v$: volume per actuation _(input)_
- $n$: number of sprays per dose, e.g. 1 per nostril = 2 _(input)_
- $C$: concentration to compound _(solve for)_
```

---

### VII. Doses per Container / Days Supply

> Determines fill volume and labelled number of sprays, and verifies the bottle actually covers the prescribed course.

```typst
#set text(size: 14pt)

$ "Doses" = (V_"fill" − V_"residual") / v \
"Days" = "Doses" / (n × f) $

- $V_"fill"$: volume actually filled into the bottle _(input)_
- $V_"residual"$: unusable dead volume plus priming sprays _(input, from pump data; often 0.5–1 mL)_
- $v$: volume per actuation _(input)_
- $n$: sprays per dose _(input)_
- $f$: doses per day _(input)_
- $"Doses"$, $"Days"$: _solve for_
```

---

### VIII. Overage / Loss Factor

> Compensates for drug lost during filtration or left in equipment, so the final product still assays at label strength.

```typst
#set text(size: 14pt)

$ W_"actual" = W_"theoretical" / (1 − L) $

- $"W_theoretical"$: mass from equation 2 _(input)_
- $"L"$: fractional loss from filtration, container retention, adsorption _(input, estimated or measured; e.g. 0.05 for 5%)_
- $"W_actual"$: mass to actually weigh _(solve for)_
```

---

### IX. Sodium Chloride Equivalent Method (Tonicity)

> Makes the spray isotonic. Hypotonic or hypertonic solutions irritate nasal mucosa and impair ciliary clearance. A negative result means the formula is already hypertonic — reduce excipients rather than adding salt.

```typst
#set text(size: 14pt)

$ W_"NaCl" = (0.009 times V) − (E × W_"drug") $

- $0.009$: grams NaCl per mL for a 0.9% isotonic solution _(constant)_
- $V$: final volume in mL (input)
- $E$ — sodium chloride equivalent of the drug _(input, from tables)_
- $W_"drug"$ — grams of drug and any other solute _(input)_
- $W_"NaCl"$ — grams of NaCl to add _(solve for)_
```

---

### X. E-Value from Liso

> Generates an E-value when the drug isn't in published tables, so equation 9 can still be used.

```typst
#set text(size: 14pt)

E = 17 × (L_iso / M)
```