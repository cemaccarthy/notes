# Guide to Creating Compound Nasal Spray Formulations

Compounded nasal sprays are built as a **vehicle** (base) + **active ingredient**, and most of the formulation work is in the vehicle. The standard components:
- **Tonicity agent:** sodium chloride or dextrose, adjusted to roughly 0.9% NaCl equivalent (270–300 mOsm/kg). Hypo- or hypertonic sprays sting and impair ciliary function.
- **Preservative:** benzalkonium chloride 0.01–0.02% is traditional, though it's ciliotoxic with chronic use; sodium benzoate, phenylethyl alcohol, or a preservative-free unit-dose/airless pump are alternatives. EDTA 0.01–0.1% is often added as a chelator/potentiator.
- **Common bases used off the shelf:** sterile water or saline for simple solutions, and proprietary vehicles like MucoLox or Nasal Spray Base (PCCA/Medisca) when mucoadhesion is wanted.

## Mathematical Formulae

1. ==<blue>**Dose per actuation → required concentration (the nasal-spray-specific one)**==

```typst
#set text(size: 14pt)
$ C ("mg"/"mL") = D / V $
```

> -<dash> D = dose delivered by one spray, in mg. 
>   -<disc> ~Watch this:~ if the prescription reads 20 mg twice daily given as one spray in each nostril, D is 10, not 20. Divide the per-dose amount by the number of actuations per dose.
> -<dash> V = the metered volume of the pump, in mL. 
>   -<dash> This is fixed by the hardware, you read it off the pump spec, you don't choose it. Common values are 0.05, 0.1, and 0.14 mL.
> -<dash> C comes out in mg/mL.
> A 20 mg dose from a 0.1 mL pump needs 200 mg/mL. Multiply by total fill volume for the quantity to weigh, plus overage for pump priming and dead volume (typically 10–20%).

2. ==<blue>**Dilution / strength adjustment**==

```typst
#set text(size: 14pt)
$ C_1V_1 = C_2V_2 $
```

> -<dash> C<sub>1</sub> = concentration of the stock you're starting from
> -<dash>  V<sub>1</sub> = volume of that stock to measure out, usually the unknown you're solving for
> -<dash>  C<sub>2</sub> = concentration you want
> -<dash>  V<sub>2</sub> = final volume you want
>
> **==Two rules==**: the units must match across the equation (both C's in mg/mL, or both in %, but not one of each), and C<sub>2</sub> must be lower than C<sub>1</sub>, you can't dilute something up.

3. **==<blue>Percentage and Ratio Strength==**

```typst
#set text(size: 14pt)
$%(w/v) = ("g solute" / "mL solution") × 100$
```

> **%(w/v)** = weight in volume, the answer, a percent strength, calculated
> **g solute** = grams of drug
> **mL** solution = final volume
> **100** = constant, converts a per-mL fraction into a per-100-mL figure

4. ==<blue>**Tonicity**; Sodium Chloride Equivalent Method==

```typst
#set text(size: 14pt)
$g_"NaCl" = (0.009 × V) − (E × W)$
```

> -<dash> 0.009 is 0.9% expressed as g/mL
>   -<disc> 0.009 × V is the grams of NaCl that would make V mL isotonic if nothing else were in the bottle
> -<dash> V = final volume, mL
> -<dash> E = the drug's sodium chloride equivalent
> The grams of NaCl that produce the same osmotic effect as 1 g of that drug. Tabulated in Remington and the USP
> -<dash> W = grams of active in the preparation
>-<dash> E × W is therefore the osmotic work the drug is already doing, expressed in NaCl-equivalent grams
>
> The answer is the shortfall. If it comes out negative, the preparation is already hypertonic,  add no salt, and decide whether to dilute or accept it

```typst
#set text(size: 14pt)
$E = 17 × (L_"iso" / M_W)$
```

> -<dash> L<sub>iso</sub> = the molar freezing-point-depression constant for that class of solute at isotonic concentration
>   -<disc> Roughly 1.9 for nonelectrolytes, 3.4 for uni-univalent electrolytes, 4.3 for di-divalent. You pick by ionisation class, not by looking up the drug
> -<dash> M<sub>W</sub> = molecular weight, g/mol
> -<dash> 17 is a derived constant reconciling the 0.52 °C target with NaCl's own figures
> 
> ==Sanity check it:== for NaCl itself, 17 × 3.4 / 58.44 = 0.99 ≈ 1.0, which is right, since NaCl's E is 1 by definition

5. ==<blue>**Freezing Point Depression Method**==

```typst
#set text(size: 14pt)
$"%NaCl" = (0.52 − Delta T_f) / 0.576$
```

> -<dash> 0.52 °C = the freezing point depression of blood, tears and nasal fluid, the isotonic target.
>   -<disc> This is the isotonic target
> -<dash> ΔT<sub>f</sub> = °C of depression the drug already contributes
>   -<disc> You look up and scale 
>   -<disc> Δ means "change in," T<sub>f</sub> is freezing temperature
> -<dash> 0.576 °C = the FPD of a 1% w/v NaCl solution
>   -<disc> Dividing by it converts "degrees of depression still needed" into "percent NaCl needed." 
> -<dash> Result is in %(w/v)
> 
> ==The structure is:== target minus what you already have, divided by what one unit of the fix provides

==<blue>**Osmolarity**==

```typst
#set text(size: 14pt)
$m_"Osmol"/L = (g/L ÷ M_W) × i × 1000$
```

> g/L = grams per litre (multiply %w/v by 10), you supply
> M<sub>W</sub> — you look up — molecular weight. Dividing gives mol/L.
> i = you determine, particles released per molecule: NaCl = 2, dextrose = 1, CaCl₂ = 3
> -<dash> 1000, constant, converts osmol to milliosmol
> -<dash> Result in mOsmol/L; sum across every species in the formula

==<blue>**Henderson–Hasselbalch**==

```typst
$"pH" = "pKa" + log(["salt"] ÷ ["acid"])$
```
> -<dash> pH = you set as a target, then solve for the ratio
> -<dash> pKa = fixed for each buffer system; polyprotic acids have several and you use the one nearest your target pH, you look up
> -<dash> p (in both pH and pKa) = "negative base-10 logarithm of"
> -<dash> log — base 10, not natural log
> -<dash> [ ] — brackets mean "concentration of"
> -<dash> [salt] — the conjugate base; [acid], the undissociated acid
>
> No numeric constants. But rearranging introduces one: ratio = 10^(pH − pKa) — the 10 is there because you're undoing a base-10 log.
>
> Units cancel in the ratio, so molarity or moles both work. Two consequences worth holding onto: capacity is maximal at pH = pKa, where the ratio is 1:1, and the buffer stops doing useful work outside pKa ± 1. Note also that this equation gives you the ratio but says nothing about capacity — that comes from total buffer concentration, typically 0.01–0.1 M.

==<blue>**Alligation Alternate**==

```typst

```