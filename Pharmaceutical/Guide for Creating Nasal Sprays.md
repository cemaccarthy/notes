# Compounded Aqueous Nasal Sprays — Practical Guide

*Calculations, tonicity, preservation, and a per-batch worksheet.*

---

## ==<blue>0. Read first==

- **Educational reference.** Compounding for human use should be done or verified by a pharmacist. This guide covers *non-sterile aqueous nasal solutions only* — not injections, not eye drops, not nebulizer/inhalation liquids.
- **Nasal ≠ oral.** The nasal route bypasses first-pass metabolism and can give much higher bioavailability. A dose that is safe swallowed may be dangerous sprayed. Never port an oral dose to a nasal dose without a source.
- **Water.** Distilled or Sterile Water for Irrigation/Injection only. Tap or well water risks *Naegleria fowleri*, *Pseudomonas*, and other amoebae/bacteria. Boil distilled water 3–5 min and cool covered if you cannot filter-sterilize.
- **Sterility.** Home setups cannot verify sterility or preservative efficacy (USP `<51>` challenge testing). Mitigate: 0.22 µm filtration, sanitized glass, small batches, refrigeration, short beyond-use date (BUD).
- **Accuracy limits.** Do not weigh below your balance's minimum weighable quantity (F20). Use an aliquot (F21) instead of guessing.
- **Not everything is sprayable.** Poor solubility, mucosal irritation, ciliotoxicity, or a required dose > ~20 mg/spray usually rules a drug out. Suspensions clog pumps and dose erratically.
- Compound only for yourself. Label everything. Log everything.

---

## ==<blue>01. Equipment & materials

| Item | Spec / note |
|---|---|
| Balance | 0.001 g readability minimum; 0.0001 g preferred |
| Volumetrics | Graduated cylinder (10/25 mL), syringes 1/5/10/20 mL, volumetric flask if available |
| Mixing | Glass beaker, stir rod or magnetic stirrer |
| Coarse filter | Unbleached coffee filter or qualitative filter paper + funnel |
| Fine filter | 0.22 µm PES syringe filter (low protein/drug binding); 0.45 µm pre-filter helps |
| Bottle | Amber glass nasal pump, 10–30 mL, known spray output |
| pH | Meter preferred; narrow-range strips (±0.3) acceptable |
| Solutes | Distilled water, NaCl USP, preservative, buffer salts, EDTA (optional) |
| Hygiene | 70% IPA, gloves, lint-free wipes, labels |

---

## ==<blue>02. Feasibility checklist (do before weighing anything)

1. Water solubility `S` (mg/mL) at 20 °C **and** at 5 °C (you will refrigerate it).
2. Required concentration `C` ≤ 0.8 × `S` (F24) — headroom prevents crystallizing in the nozzle.
3. Salt or free base? Free bases are often near-insoluble; use the salt form.
4. Target dose fits in one actuation (~0.1 mL)?
5. Known mucosal irritation / ciliotoxicity? pH stability window?
6. Not a modified-release, enteric-coated, or depot product (dose-dumping risk).
7. Not a cytotoxic, hormone, sensitizer (e.g., β-lactam), or high-potency drug requiring containment.

---

## ==<blue>03. Calibrate the pump (do this first — everything depends on it)

1. Fill bottle with distilled water to the intended fill volume. Assemble, prime until a full mist appears.
2. Fire **n = 10** sprays into a tared vessel; weigh.
3. `V_s = m / (ρ × n)` (F6); water ρ ≈ 1.00 g/mL, so 1.00 g ≈ 1.00 mL.
4. Repeat once; use the mean. Typical output **0.05–0.14 mL**, commonly 0.10 mL.
5. Re-verify with the finished solution — viscosity/surfactants change output slightly.
6. Note **dead volume** `V_dead` (liquid the dip tube can never reach): typically 0.2–0.5 mL.

---

## ==<blue>04. Core dose math

```
C     = D / V_s                  (F1)  mg/mL
m_API = C × V_f                  (F2)  mg
N     = (V_f − V_dead) / V_s     (F5)  sprays per bottle
```

- `D` = desired dose per spray (mg)
- `V_s` = calibrated volume per actuation (mL)
- `V_f` = final solution volume (mL) — fill to ~90–95% of bottle nominal volume
- `C` = concentration (mg/mL); `N` = usable sprays

Correct the weighed mass for purity, water content, and salt form (F3, F4).

**Fast example:** 10 mL fill, 0.10 mL/spray, 5 mg/spray → `C = 50 mg/mL`, `m_API = 500 mg`, ~97 usable sprays.

---

## ==<blue>05. How much water to add to the powder

### ==<red>05a. The easy way — QS (use this)

**You do not need to know the powder's volume.** Dissolve the powder in roughly **70–80% of the final volume**, then add vehicle *up to the final volume mark* ("quantity sufficient to", **q.s. ad**). The dissolved drug's own volume is absorbed automatically.

Practical QS options, best → worst:
1. **Volumetric flask** of the exact target volume — most accurate.
2. **Graduated cylinder** — dissolve in a beaker, transfer, rinse beaker into the cylinder, top to the line.
3. **Graduated syringe** — draw the solution to the target mL mark (fine for 10–20 mL).
4. **Gravimetric QS** — tare the empty bottle; add solutes; add water until total mass = `V_f × ρ_solution`. For dilute aqueous solutions ρ ≈ 1.00–1.02 g/mL; measure ρ by weighing 10.00 mL of the finished mix if precision matters.

> Volumes are not perfectly additive (dissolution can contract volume). QS is authoritative; subtraction is an estimate.

### ==<red>5b. The math way — displacement volume

```
V_powder = m / ρ_true            (F7)
V_water  = V_f − Σ (m_i / ρ_i)   (F8)
m_water  = ρ_water × V_water     (F9)   ρ_water ≈ 1.00 g/mL
```

- `ρ_true` = **true crystal density** (g/cm³ = g/mL), *not* bulk or tapped density. Bulk powder density (0.3–0.8 g/mL) includes air and will overestimate volume by 2–4×.
- Most organic drug crystals: **1.2–1.6 g/mL**. NaCl: 2.165. Sugars: ~1.55.
- Example: 500 mg at ρ = 1.4 → 0.36 mL displaced → add ~9.64 mL water for a 10 mL batch.

### 5c. Measure `ρ_true` yourself (2 minutes)

1. Put exactly `V₁` = 5.00 mL water in a small graduated cylinder.
2. Add a weighed mass `m` of the powder (e.g., 1.000 g); stir/swirl until fully dissolved, no bubbles.
3. Read `V₂`.
4. `ρ_true = m / (V₂ − V₁)` (F10). Scale that ratio to your batch.
5. If the drug is water-insoluble, do the same in a liquid it does *not* dissolve in and that wets it (e.g., a light oil) — this gives true displacement without dissolution effects.

---

## ==<blue>06. Extraction from powder + drip filtration

> Terminology: what you want is **gravity (drip) filtration**, not distillation. Distillation separates by boiling point and would destroy or leave behind most drugs.

**Case A — bulk API powder of known identity/purity:** no extraction needed. Dissolve directly (§5a).

**Case B — tablets/capsules or unknown-purity powder:**

1. **Compute the source charge.** `m_powder = m_API × (mean tablet mass / label claim per tablet)` (F23). Weigh ≥ 20 crushed tablets' worth if you need small amounts, so tablet-to-tablet variation averages out. Discard enteric/ER coatings.
2. **Crush** to a fine, uniform powder (mortar or pill crusher). Uniformity matters more than fineness.
3. **Wet & dissolve.** Add water at ~60–70% of `V_f`. Stir 15–30 min. Gentle warming ≤ 40 °C only if the drug is heat-stable; sonication (cleaner bath) speeds it up.
4. **Settle** 10 min; decant the supernatant so the filter doesn't clog immediately.
5. **Drip filter.** Fold a coffee filter/qualitative paper into a funnel, pre-wet with distilled water, discard the first few mL (filter adsorption). Let it drip — do not squeeze (forces fines through).
6. **Rinse the cake** with 2–3 small water aliquots and combine the rinses. The wet cake retains roughly its own volume of *drug-containing* solution; skipping rinses is the #1 cause of low potency. Keep total rinse volume inside your `V_f` budget.
7. **Polish filter** through 0.45 µm then **0.22 µm PES** into a sanitized vessel. Pre-rinse the membrane with a little vehicle to saturate binding sites; discard that rinse.
8. **QS to `V_f`** with vehicle, then tonicity/pH adjust.
9. **Assume loss.** Realistic recovery `R` = 0.85–0.95 without assay. Either accept `C_actual = R × m_theoretical / V_f` (F22) and label it as nominal, or don't do potency-critical compounds this way.

**What passes and what doesn't**

| Insoluble (filtered out) | Soluble (passes — plan for it) |
|---|---|
| Talc, magnesium stearate, titanium dioxide, microcrystalline cellulose, starch, silica | Povidone, HPMC, PEG, lactose, sucrose, dyes, flavors, some sweeteners |

Soluble excipients add tonicity, viscosity, microbial nutrient load, and can gum the pump. Prefer single-ingredient API powder over tablets whenever possible. If solubility is inadequate, **do not** force it with ethanol/propylene glycol/DMSO at home — irritation and unpredictable dosing follow.

---

## ==<blue>07. Tonicity

**What it is:** the effective osmotic pressure of your solution relative to nasal mucus/cells (~**290 mOsm/kg**, equivalent to **0.9% w/v NaCl**).

**Why it matters:**
- **Hypotonic** → water enters mucosal cells → swelling, burning, edema, congestion.
- **Hypertonic** → water pulled out of cells → stinging, dryness, crusting, **ciliary stasis** (impaired mucociliary clearance → infection risk and altered drug absorption).
- Tonicity affects comfort, adherence, absorption consistency, and mucosal integrity. It's the difference between a spray you can use daily and one that damages your nose.

**Targets:**
- Aim **0.9% NaCl-equivalent (≈290 mOsm/kg)**. Comfort window roughly 0.6–1.5% NaCl-equivalent.
- Deliberately hypertonic 2–3% sprays exist as short-term decongestants; they sting and slow cilia. Not a default.

**Two easy routes:**

**Route 1 — NaCl-equivalent (E-value) method.** Each solute has an E-value = grams of NaCl osmotically equivalent to 1 g of that solute.
```
E = 17 × L_iso / MW                        (F13)
m_NaCl,add = 0.009 × V_f − Σ (E_i × m_i)   (F14)
```
If the result is negative, the solution is **already hypertonic** — reduce `C`, increase `V_f`, or accept and document it.

**Route 2 — White–Vincent (even easier, no subtraction).**
```
V_iso = 111.1 × Σ (E_i × m_i)              (F15)
```
Dissolve all solutes in `V_iso` mL of **plain distilled water** (that portion is now isotonic), then **q.s. to `V_f` with 0.9% NaCl** (or isotonic PBS). Result is isotonic by construction. Requires `V_iso ≤ V_f`.

**Verify if you can:** an osmometer (freezing-point depression) is definitive; `ΔT_f = 0.52 °C` is isotonic (F16). Calculated osmolarity (F17) is a good cross-check.

---

## ==<blue>08. pH and buffering

- Nasal mucosa ≈ **pH 5.5–6.5**. Formulate **4.5–6.5**; tolerable ~3–8 with stinging outside the sweet spot.
- pH drives drug ionization (absorption), chemical stability, and preservative efficacy.
- Buffer **weakly**: 5–10 mM citrate or phosphate. High buffer capacity overwhelms the nose's own buffering and irritates.
- Buffers are salts — they add tonicity. Either subtract their NaCl equivalents (F14) or use White–Vincent (F15).
- Adjust with dilute (0.1 M) HCl / NaOH or citric acid / sodium citrate, dropwise, with stirring and a calibrated meter.

---

## ==<blue>09. Preservatives

A multi-dose aqueous nasal bottle is re-inoculated every time you use it. **Preserve it, or make single-dose/refrigerated micro-batches.**

| Preservative | Typical % w/v | pH range | Notes |
|---|---|---|---|
| **Benzalkonium chloride (BAC/BAK)** | 0.005–0.02 (usu. **0.01**) | 3–10 | Industry standard. Cationic — **incompatible with anionic drugs/surfactants**, soaps, salicylates, nitrates. **Ciliotoxic with chronic use.** |
| **Phenylethyl alcohol (2-phenylethanol)** | 0.25–0.5 | 3–8 | Classic pairing: **0.25% + BAC 0.01%**. Weak vs. some Gram-negatives alone; rose odor; volatile. |
| **Chlorobutanol** | 0.5 | **< 5** | Hydrolyzes above pH 5; heat-labile, volatile; weak antifungal; mild local anesthetic. |
| **Potassium sorbate** | 0.1–0.2 | **< 5.5** (best < 5) | Mainly antifungal/yeast; weak antibacterial. Pair with citrate buffer + EDTA. Low irritation. |
| **Sodium benzoate** | 0.1–0.2 | **< 4.5–5** | Only the unionized acid is active (F18). Often paired with sorbate. |
| **Methylparaben + propylparaben** | 0.1–0.2 + 0.02 | 4–8 | Broad spectrum. Poor solubility (methyl ~0.25%, propyl ~0.04% at 25 °C) — dissolve in warm water first. **Inactivated by polysorbates, PEGs, celluloses, proteins.** Nasal ciliotoxicity concerns. |
| **Edetate disodium (EDTA)** | 0.01–0.1 | — | **Not a preservative alone.** Chelator; potentiates BAC/parabens/sorbate, especially vs. *Pseudomonas*. Adds tonicity. |
| Benzyl alcohol | 1–2 | — | **Avoid nasally** — ciliotoxic. |
| Ethanol | ≥ 10 | — | **Avoid** — stings, damages cilia. |
| Thimerosal, silver products | — | — | **Avoid.** |

**Practical selection**
- General, pH 5–6.5, chronic use avoided: **BAC 0.01% + EDTA 0.01%**.
- Anionic drug (BAC incompatible) or cilia-sparing intent: **potassium sorbate 0.15% + sodium benzoate 0.1%, pH 4.5–5.0, EDTA 0.05%**.
- Truly preservative-free: sterile-filter, single-dose ampoule or refrigerate and discard in **≤ 7–14 days**.

**Dosing preservatives accurately — use a stock.** Weighing 1.4 mg is impossible on a 1 mg balance. Make a **1% w/v stock** (100 mg in 10.0 mL water), then:
```
V_stock = (C_target × V_f) / C_stock       (F19)
```
0.01% in 14 mL from a 1% stock → **0.14 mL**. Stocks need their own preservation/dating; refrigerate and remake monthly.

**Reality check:** preservatives suppress ordinary bacterial/fungal contamination. They do **not** reliably kill spores or amoebae, and home use cannot validate efficacy. Clean water + filtration + short BUD are non-negotiable.

---

## ==<blue>010. Assembly SOP

1. Complete the worksheet (§13) and all calculations **before** touching materials.
2. Clean surface, wash hands, gloves, IPA-wipe glass and bottle; air-dry.
3. Calibrate pump (§3).
4. Weigh API (potency/salt-corrected). Record actual mass, not target.
5. Dissolve in ~70% of `V_f` distilled water. Stir until optically clear.
6. Add preservative (from stock), EDTA, buffer. Stir.
7. **Check pH**, adjust to target.
8. Filter: coarse → 0.45 µm → **0.22 µm**, into a sanitized graduate. Rinse the filter into the graduate.
9. **q.s. ad `V_f`** with vehicle (or isotonic saline if using White–Vincent).
10. Add NaCl per F14 if not already isotonic; stir to dissolve; re-check pH.
11. Transfer to bottle, assemble, prime (discard priming sprays — they're not dosed).
12. **QC:** appearance (clear, particle-free), pH, 10-spray weight check vs. §3.
13. Label, log, refrigerate.

---

## ==<blue>011. QC, labeling, BUD, storage

**Label must state:** drug name + salt, **mg/mL**, **mg per spray**, total volume, vehicle/excipients, date made, **BUD**, storage, "NOT FOR INJECTION", preparer initials, batch #.

**BUD:** USP `<795>` (2023) default for water-containing mucosal liquids is **30 days**. Without preservative-efficacy or stability data, be conservative: **≤ 14 days refrigerated**, or freeze single-use aliquots. Never exceed the drug's own chemical stability window.

**Storage:** amber glass, **2–8 °C**, upright, out of light. Warm to room temp before use (cold sprays irritate and output less).

**Discard immediately if:** cloudiness, particulates, crystals in the nozzle, color/odor change, or the spray pattern degrades.

**Cold check:** hold a sample at 5 °C for 48 h. Precipitation there means it will crash out in the fridge.

---

## <blue>012. Worked example

| Input | Value |
|---|---|
| Bottle nominal | 15 mL |
| Fill volume `V_f` | 14.0 mL |
| Dead volume `V_dead` | 0.4 mL |
| Calibrated `V_s` | 0.100 mL |
| Target `D` | 2.0 mg/spray |
| API purity `P` | 99.0% |
| Water content `w` | 0.5% |
| API MW | 250 (nonelectrolyte, `L_iso` = 1.9) |
| API `ρ_true` | 1.35 g/mL |

```
C        = 2.0 / 0.100            = 20.0 mg/mL
m_API    = 20.0 × 14.0            = 280 mg
m_weigh  = 280 / (0.99 × 0.995)   = 284 mg
N        = (14.0 − 0.4) / 0.100   = 136 sprays
V_powder = 0.284 / 1.35           = 0.21 mL   → water ≈ 13.79 mL (or just q.s. ad 14.0)
E_API    = 17 × 1.9 / 250         = 0.129
NaCl eq  = 0.284 g × 0.129        = 0.0366 g
NaCl req = 0.009 × 14.0           = 0.1260 g
NaCl add = 0.1260 − 0.0366        = 0.0894 g  → 89 mg
BAC 0.01% = 0.0001 × 14.0         = 1.4 mg    → 0.14 mL of 1% stock
EDTA 0.01%                        = 1.4 mg
Osm check: 9 g/L NaCl-eq / 58.44 × 2 × 0.93 × 1000 ≈ 287 mOsm/L  ✔
```
**Supply:** 4 sprays/day → 136 / 4 = **34 days** > 30-day BUD. **Make a 10 mL batch instead**, or split into two bottles and freeze one.

---

## <blue>013. Batch worksheet template

> Copy this section per batch. Fill **everything** before weighing.

### A — Identity
```
Batch #: ________   Date made: __________   Preparer: ________
Drug (name + salt/base): ____________________________________
Source / lot / expiry: ______________________________________
MW (salt form): ______ g/mol   Purity/assay P: ______ %
Water content w: ______ %      Salt factor S: ______
Solubility S @20°C: ______ mg/mL   @5°C: ______ mg/mL
Known irritation / incompatibilities: _______________________
```

### B — Device
```
Bottle nominal: ______ mL   Material: ______   Amber? Y/N
Fill volume V_f: ______ mL  Dead volume V_dead: ______ mL
Calibration: n = ____ sprays, mass = ______ g, ρ = ______ g/mL
V_s = mass/(ρ×n) = ______ mL/spray   (repeat run: ______ mL)
```

### C — Dose
```
Desired dose D: ______ mg/spray
C = D / V_s = ______ mg/mL
Solubility check: C ≤ 0.8 × S(5°C)?  ______  (pass/fail)
m_API = C × V_f = ______ mg
m_weigh = m_API / (P × (1−w)) = ______ mg
Salt correction ×S = ______ mg      ACTUAL weighed: ______ mg
Balance readability δ: ______ mg   MWQ = 100δ/ε = ______ mg
Weighed ≥ MWQ?  Y/N   If N → aliquot: stock ______ mg in ______ mL,
                       take ______ mL  (= ______ mg)
N = (V_f − V_dead)/V_s = ______ sprays
Sprays/day: ______   Days supply: ______   ≤ BUD?  Y/N
```

### D — Volume / vehicle
```
Method (circle):  QS-to-volume  |  Displacement math  |  Gravimetric QS
ρ_true of API: ______ g/mL   (source: lit / measured V₂−V₁)
V_powder = m/ρ_true = ______ mL
Other solute displacements Σ(m_i/ρ_i) = ______ mL
V_water = V_f − Σ displacements = ______ mL   → ______ g water
Final volume confirmed at: ______ mL   Method: ____________
```

### E — Excipients
| Name | Function | Target % w/v or mM | Amount (mg or mL) | Stock % | Stock vol (mL) | E-value | NaCl equiv (g) |
|---|---|---|---|---|---|---|---|
| | preservative | | | | | | |
| | chelator | | | | | | |
| | buffer | | | | | | |
| | tonicity (NaCl) | | | | | | |
| API | — | — | | — | — | | |
| **Σ NaCl equivalents** | | | | | | | **______** |

### F — Tonicity & pH
```
Method (circle): NaCl-equivalent (F14) | White–Vincent (F15) | measured
Target: ______ % NaCl-eq   /   ______ mOsm/kg
0.009 × V_f = ______ g NaCl required
Σ E_i·m_i   = ______ g
NaCl to ADD = ______ g  = ______ mg     (negative? → hypertonic, action: ______)
White–Vincent V_iso = 111.1 × Σ E_i·m_i = ______ mL  (≤ V_f? ____)
Calculated osmolarity (F17): ______ mOsm/L    Measured: ______
Target pH: ______   Measured before: ______   Adjuster + vol: ______
Measured after: ______
```

### G — Extraction (skip if using pure API)
```
Source form: tablets / capsules / crude powder
Label claim per unit: ______ mg   Mean unit mass: ______ mg
Units used: ______   m_powder = m_API × (mean mass / claim) = ______ mg
Water for extraction: ______ mL   Stir time: ______ min   Temp: ______ °C
Coarse filter: __________  Pre-wet + discard first ______ mL?  Y/N
Cake rinses: ______ × ______ mL   Combined filtrate: ______ mL
Fine filter: 0.45 µm? Y/N   0.22 µm? Y/N   Membrane: ______
Assumed recovery R: ______   C_actual = R × m_theor / V_f = ______ mg/mL
```

### H — QC & release
```
Appearance: clear / hazy / particulate      Color: __________
pH final: ______   Final volume: ______ mL
10-spray mass check: ______ g → V_s = ______ mL (Δ vs §B: ______ %)
Cold hold 48 h @5°C: no precipitate?  Y/N
Label applied? Y/N   Log entry? Y/N
BUD: ______ days → Discard on: __________   Storage: 2–8 °C / amber
Made for self only, not for injection:  confirmed ____
Notes / deviations: _________________________________________
```

---

## <blue>014. Formula reference

### Dose & concentration

**F1 — Concentration from dose per spray**
`C = D / V_s`
The keystone formula. Converts a *clinical* target into a *chemical* one. Get this wrong and every downstream number is wrong.
- `C` concentration (mg/mL) · `D` desired dose per actuation (mg) · `V_s` calibrated spray volume (mL)

**F2 — Batch API mass**
`m_API = C × V_f`
Total drug needed for the whole bottle. Determines what you weigh.
- `m_API` drug mass (mg) · `C` mg/mL · `V_f` final solution volume (mL). Units must match: mg/mL × mL = mg.

**F5 — Usable spray count**
`N = (V_f − V_dead) / V_s`
How many real doses the bottle yields. Prevents over-promising supply and under-filling.
- `V_dead` unsprayable residual (mL), measured or ~0.2–0.5 mL.

**F6 — Pump calibration**
`V_s = m_delivered / (ρ × n)`
Empirical output per actuation. Never trust the bottle's advertised volume — pumps vary 2–3×.
- `m_delivered` mass of `n` sprays (g) · `ρ` solution density (g/mL, water ≈ 1.00) · `n` number of actuations (use ≥ 10 to average out variance).

**F25 — Days supply**
`days = N / (sprays per day)`
Compare against BUD; if supply > BUD, shrink the batch.

### Mass corrections

**F3 — Potency / moisture correction**
`m_weigh = m_API / (P × (1 − w))`
Real powders aren't 100% drug. Skipping this under-doses by the assay gap plus water.
- `P` fractional assay/purity (99% → 0.99) · `w` fractional water/solvent content. If purity is already reported "on the dried basis", don't double-correct.

**F4 — Salt ↔ base factor**
`S = MW_salt / MW_base` ; `m_salt = m_base × S`
Doses are usually expressed as free base but you weigh a salt (HCl, sulfate, mesylate...). Ignoring `S` under-doses by 10–40%.
- `MW` molecular weights (g/mol). Include waters of hydration in `MW_salt`.

### Volume & displacement

**F7 — Powder displacement volume**
`V_powder = m / ρ_true`
Dissolved drug occupies real volume. Adding `V_f` mL of water *to* the powder overshoots the target and dilutes the dose.
- `ρ_true` **true crystal density** (g/mL), not bulk/tapped density. Organics ≈ 1.2–1.6; NaCl 2.165.

**F8 — Vehicle volume by subtraction**
`V_vehicle = V_f − Σ (m_i / ρ_i)`
Sums displacement of *every* solute (drug, NaCl, buffer, preservative). Use when you can't QS volumetrically.
- `m_i` mass of solute *i* (g) · `ρ_i` its true density (g/mL). Assumes volume additivity — an approximation.

**F9 — Gravimetric vehicle**
`m_water = ρ_water × V_vehicle`
Lets you use a balance instead of a cylinder — often more accurate at 10–20 mL.
- `ρ_water` ≈ 1.00 g/mL at room temp (0.9982 at 20 °C).

**F10 — Empirical true density**
`ρ_true = m / (V₂ − V₁)`
Measures the one number you usually can't look up. `V₁` = starting liquid volume, `V₂` = volume after fully dissolving mass `m`. Use a graduated cylinder narrow enough to read the rise; use a non-solvent if the solid won't dissolve.

**F11 — q.s. ad (the easy method)**
`add vehicle until total volume = V_f`
Dissolve solutes in ~70–80% of `V_f`, then top up **to the mark**. Sidesteps F7–F10 entirely and is immune to non-additive volumes. Preferred default.

**F19 — Stock aliquot / dilution**
`C₁V₁ = C₂V₂` → `V_stock = (C_target × V_f) / C_stock`
How to add milligram-scale excipients without a microbalance. Also used to dilute an over-strength batch.
- `C₁,V₁` stock concentration/volume · `C₂,V₂` final concentration/volume.

### Tonicity

**F13 — Sodium chloride equivalent (E-value)**
`E = 17 × L_iso / MW`
Grams of NaCl osmotically equivalent to 1 g of solute. Lets you compare chemically unrelated solutes on one osmotic scale.
- `L_iso` ≈ **1.9** nonelectrolytes (dextrose, mannitol, most neutral drugs) · **2.0** weak electrolytes · **3.4** uni-univalent salts (NaCl, drug·HCl) · **4.3** uni-divalent (Na₂SO₄, CaCl₂-type). Approximate; tabulated E-values are better if available.
- Sanity check: NaCl → 17×3.4/58.44 = 0.99 ≈ 1.0 ✔

**F14 — NaCl to add for isotonicity**
`m_NaCl,add = (t/100) × V_f − Σ (E_i × m_i)`
The standard isotonicity calculation. `t` = target % w/v NaCl-equivalent (**0.9** for isotonic).
- `m_i` grams of each solute · `E_i` its E-value. **Negative result = already hypertonic**; do not add NaCl. Reduce concentration or increase `V_f`.
- Contributions from ≤ 0.02% additives are usually < 2% of total and can be neglected, but include buffers — they're millimolar, not trace.

**F15 — White–Vincent (isotonic-dilution) method**
`V_iso = 111.1 × Σ (E_i × m_i)`
Dissolve all solutes in exactly `V_iso` mL of **water** → that portion is isotonic. Then q.s. to `V_f` with **0.9% NaCl**. No subtraction, no negative numbers, hard to get wrong.
- `111.1` = mL of isotonic solution made by 1 g NaCl (100/0.9). Requires `V_iso ≤ V_f`.

**F16 — Freezing-point depression method**
`% w/v NaCl to add = (0.52 − ΔT_f,solution) / 0.576`
Physical confirmation of tonicity when you have an osmometer.
- `0.52 °C` = depression of body fluids (isotonic) · `0.576 °C` = depression of a 1% w/v NaCl solution · `ΔT_f` measured depression of your solution.

**F17 — Calculated osmolarity**
`Osm (mOsm/L) = 1000 × Σ (n_i × φ_i × C_i / MW_i)`
Independent cross-check on F14/F15 and the number to compare against ~290 mOsm/kg.
- `C_i` g/L · `MW_i` g/mol · `n_i` particles per formula unit (NaCl = 2, dextrose = 1, CaCl₂ = 3) · `φ_i` osmotic coefficient (NaCl ≈ 0.93; use 1.0 for a rough estimate, which reads ~7% high).

### pH & preservative activity

**F18 — Active (unionized) preservative fraction**
`f_active = 1 / (1 + 10^(pH − pKa))`
Explains *why* sorbate and benzoate "stop working" above pH 5 — only the uncharged acid crosses microbial membranes. Use it to choose a preservative that matches your pH.
- pKa: benzoic acid **4.2**, sorbic acid **4.76**. At pH 5.0, sorbate is only ~37% active; at pH 6.0, ~5%.
- Does **not** apply to BAC or parabens (active in ionized/neutral forms respectively across wide pH).

**F12 — Percent strength to mass**
`m (g) = (% w/v / 100) × V_f (mL)`
Definition of % w/v = g per 100 mL. Used for preservatives, NaCl, buffers.
- 0.01% BAC in 14 mL = 0.0001 × 14 = 0.0014 g = **1.4 mg**.
- For mM buffers: `m (mg) = mM × V_f (mL) × MW / 1000`.

### Weighing accuracy

**F20 — Minimum weighable quantity (MWQ)**
`MWQ = 100 × δ / ε`
The smallest mass your balance can weigh within your allowed error. Weighing below it means your dose is guesswork.
- `δ` balance uncertainty (g) — take ≥ the readability, ideally 2× for tare + gross · `ε` acceptable error (%). Example: δ = 0.001 g, ε = 5% → MWQ = 0.020 g = **20 mg**.

**F21 — Volumetric aliquot**
`V_aliquot = V_stock × (m_needed / m_stock)`
How to legitimately obtain 1–5 mg when MWQ is 20 mg: weigh a larger, legal mass, dissolve to a known volume, take a proportional fraction.
- `m_stock` mass actually weighed (≥ MWQ) · `V_stock` total stock volume · `m_needed` target mass. Mix thoroughly before drawing; the aliquot inherits the stock's relative error, not the balance's absolute error.

### Extraction

**F23 — Tablet/capsule charge**
`m_powder = m_API × (m̄_unit / dose_per_unit)`
Converts a label claim into a mass of crushed powder to weigh.
- `m̄_unit` mean total mass of one tablet/capsule contents (weigh ≥ 10, average) · `dose_per_unit` label claim (mg). Assumes uniform distribution — true for tablets, less so for layered capsules.

**F22 — Recovery-corrected concentration**
`C_actual = R × m_theoretical / V_f`
Honest potency estimate after extraction and filtration losses (cake retention, filter adsorption, transfer).
- `R` fractional recovery, typically **0.85–0.95** unvalidated; `m_theoretical = n_units × dose_per_unit`. Label as *nominal* concentration unless assayed.

**F24 — Solubility headroom**
`C ≤ 0.8 × S`
Safety margin against precipitation during refrigeration, evaporation at the nozzle, or temperature swings.
- `S` = equilibrium solubility (mg/mL) at the **lowest** temperature the product will see (usually 5 °C).

---

## <blue>015. Standards & further reading

- **USP `<795>`** — Pharmaceutical Compounding, Nonsterile Preparations (BUDs, MWQ, documentation).
- **USP `<797>`** — Sterile Compounding (if sterility is required).
- **USP `<51>`** — Antimicrobial Effectiveness Testing (why home preservation is unverifiable).
- **USP `<1231>`** — Water for Pharmaceutical Purposes.
- *Remington: The Science and Practice of Pharmacy* — nasal preparations, tonicity, preservatives.
- Ansel, *Pharmaceutical Calculations* — E-values, White–Vincent, aliquots, MWQ.
- *Handbook of Pharmaceutical Excipients* — preservative use levels, incompatibilities, densities.
- Merck Index / PubChem / DrugBank — MW, solubility, pKa, true density.
- **ISO 8317 / pump manufacturer datasheets** — actuator output tolerances.

---

*Version 1.0 — verify all constants against primary sources before use. Calculations are only as good as the inputs; measure, don't assume.*
