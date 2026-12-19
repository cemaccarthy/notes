# Nasal Spray Compounding — Formula Reference Sheet
> Educational reference for licensed pharmacy staff. Verify all constants (E-values, pKa, MW, solubility) against CoA/primary literature and a validated MFR before use.

---

## 1. CONCENTRATION & STRENGTH

**F1. Percent weight-in-volume**
`% w/v = (m / V) × 100`
- **Use:** Define/verify solution strength.
- `m` = mass of solute (g); `V` = final solution volume (mL).

**F2. Mass required from target %**
`m_mg = (% w/v ÷ 100) × 1000 × V_mL`  → shortcut: `m_mg = % × 10 × V_mL`
- **Use:** Calculate API/excipient mass for a batch.
- `% w/v` = target strength (g/100 mL); `V_mL` = total batch volume (mL); `m_mg` = mass to weigh (mg).

**F3. % ↔ mg/mL**
`C_mg/mL = % w/v × 10`
- **Use:** Convert label strength to working concentration.
- `C_mg/mL` = concentration (mg/mL).

**F4. Percent volume-in-volume**
`V_i = (% v/v ÷ 100) × V_batch`
- **Use:** Measure liquid excipients (e.g., glycerin, cosolvents).
- `V_i` = volume of liquid ingredient (mL); `V_batch` = final batch volume (mL).

**F5. ppm (dilute aqueous)**
`1 ppm ≈ 1 mg/L ≈ 1 µg/mL`
- **Use:** Express trace preservative/antioxidant levels.
- Valid only when density ≈ 1 g/mL.

---

## 2. DILUTIONS & ALIQUOTS

**F6. Dilution equation**
`C₁V₁ = C₂V₂`  → `V₁ = C₂V₂ / C₁`
- **Use:** Prepare dilute stock/working solutions.
- `C₁`,`C₂` = initial/final concentration (same units); `V₁`,`V₂` = initial/final volume (same units).

**F7. Stock concentration**
`C_s = m_s / V_s`
- **Use:** Prepare a stock for sub-MWQ aliquots.
- `m_s` = mass dissolved (mg); `V_s` = final stock volume (mL); `C_s` = stock strength (mg/mL).

**F8. Liquid aliquot volume**
`V_a = m_need / C_s`
- **Use:** Withdraw exact sub-MWQ dose from stock.
- `V_a` = aliquot volume (mL); `m_need` = required mass (mg); `C_s` = stock concentration (mg/mL).

**F9. Solid trituration aliquot**
`f = m_API / (m_API + m_dil)`  → `m_take = m_need / f`
- **Use:** Deliver sub-MWQ insoluble API via triturate.
- `f` = API mass fraction; `m_API`,`m_dil` = API/diluent masses in triturate (g); `m_take` = triturate mass to take (g); diluent must be formula-compatible and accounted for.

**F10. Aliquot factor**
`F = MWQ / m_need`  → weigh `m_need × F`; take `1/F` of total mix
- **Use:** Scale a trituration so the weigh is ≥ MWQ.
- `F` = multiplication factor (≥1); `MWQ` = minimum weighable quantity (mg); `m_need` = desired final API mass (mg).

---

## 3. WEIGHING LIMITS

**F11. Torsion balance MWQ**
`MWQ = SR / e`  → `6 mg / 0.05 = 120 mg`
- **Use:** Smallest legal weigh on Class A torsion balance.
- `SR` = sensitivity requirement (mg, typically 6); `e` = max acceptable error fraction (0.05 = 5%).

**F12. Electronic balance MWQ (USP <41>)**
`MWQ = 2s / 0.001 = 2000s`  (floor: if `s < 0.41d`, use `s = 0.41d`)
- **Use:** Smallest net weigh on analytical balance; apply safety factor per <1251>.
- `s` = repeatability standard deviation (mg); `d` = scale interval/readability (mg); `0.001` = 0.10% limit.

**F13. Weighing percent error**
`%E = (SR / m) × 100`
- **Use:** Confirm a weigh meets ≤5% error.
- `m` = actual mass weighed (mg); `SR` = sensitivity requirement (mg).

**F14. Minimum batch to avoid aliquot**
`V_min = MWQ / C_mg/mL`
- **Use:** Scale batch up so API weigh ≥ MWQ.
- `V_min` = smallest batch volume (mL); `C_mg/mL` = API concentration (mg/mL).

---

## 4. TONICITY & pH

**F15. E-value (NaCl equivalent) method**
`m_NaCl = 0.009 × V − Σ(wᵢ × Eᵢ)`
- **Use:** Adjust to isotonicity.
- `m_NaCl` = NaCl to add (g); `0.009` = g NaCl/mL for 0.9% isotonicity; `V` = batch volume (mL); `wᵢ` = mass of solute i in batch (g); `Eᵢ` = NaCl equivalent of i (g NaCl per 1 g i; lookup, never guess). Result ≤0 → already hypertonic.

**F16. Freezing-point depression method**
`%NaCl_add = (0.52 − ΔTf_mix) / 0.576`
- **Use:** Alternative tonicity adjustment.
- `0.52` = °C depression of isotonic body fluid; `0.576` = °C depression of 1% w/v NaCl; `ΔTf_mix` = summed depression of all solutes at their % w/v (°C).

**F17. Osmolarity estimate**
`mOsm/L = Σ (cᵢ × nᵢ × 1000 / MWᵢ)`
- **Use:** Predict tonicity; confirm by osmometer (target ~280–320 mOsm/kg).
- `cᵢ` = concentration of solute i (g/L); `nᵢ` = particles per dissociation (e.g., NaCl ≈2); `MWᵢ` = molecular weight (g/mol).

**F18. Henderson–Hasselbalch (buffer design)**
`pH = pKa + log([A⁻]/[HA])`
- **Use:** Set buffer ratio for target pH (~4.5–6.5 intranasal).
- `pKa` = acid dissociation constant of buffer; `[A⁻]`,`[HA]` = conjugate base/acid concentrations (same units). Keep buffer capacity low (~0.01–0.05 M).

---

## 5. VOLUME, OVERAGE & DOSE

**F19. Overage**
`O = (n_p × V_m) + V_d`
- **Use:** Compensate priming + pump dead volume.
- `O` = overage (mL); `n_p` = priming actuations (count); `V_m` = metered volume/actuation (mL); `V_d` = pump/dip-tube dead volume (mL).

**F20. Fill volume**
`V_fill = V_del + O`
- **Use:** Set actual fill so labeled deliverable volume is met.
- `V_fill` = volume to fill (mL); `V_del` = labeled deliverable volume (mL); `O` = overage from F19 (mL).

**F21. Dose per actuation**
`D_µg = C_mg/mL × V_act_mL × 1000`
- **Use:** Verify delivered dose matches prescription.
- `D_µg` = dose/spray (µg); `C_mg/mL` = formulation concentration (mg/mL); `V_act_mL` = metered volume (mL); `1000` = mg→µg.

**F22. Number of doses**
`N = V_del / V_act`
- **Use:** Label doses/bottle; days' supply.
- `N` = actuations available; `V_del` = deliverable volume (mL); `V_act` = metered volume (mL).

**F23. Required concentration from dose**
`C_mg/mL = D_mg / V_act_mL`
- **Use:** Back-calculate strength from prescribed µg/spray.
- `D_mg` = prescribed dose/spray (mg); `V_act_mL` = pump metered volume (mL).

**F24. QS rule (not arithmetic)**
- **Use:** Bring to final volume in a graduate; add vehicle **to the mark**.
- Volumes are non-additive; do **not** compute vehicle as `V_batch − ΣV_i`.

---

## 6. POTENCY / SALT / HYDRATE CORRECTIONS

**F25. Salt-to-base correction**
`m_corr = m_base × (MW_salt / MW_base)`
- **Use:** Weigh salt form to deliver base-equivalent dose.
- `m_base` = required base mass (mg); `MW_salt`,`MW_base` = molecular weights of salt/base (g/mol).

**F26. Purity correction**
`m_corr = m_target / P`
- **Use:** Adjust for CoA assay <100%.
- `P` = purity fraction (e.g., 0.98); `m_target` = theoretical mass (mg).

**F27. Hydrate/water correction**
`m_corr = m_target / (1 − w)`  or  `m_target × (MW_hydrate / MW_anhydrous)`
- **Use:** Adjust for water of hydration or moisture.
- `w` = water mass fraction (CoA); `MW_hydrate`,`MW_anhydrous` = hydrate/anhydrous molecular weights (g/mol).

**F28. Combined correction**
`m_weigh = m_target × (MW_salt / MW_base) / [P × (1 − w)]`
- **Use:** Single working equation when salt, purity, and water all apply. Do not double-correct (hydrate MW and `w` are alternatives).

---

## 7. QC CALCULATIONS

**F29. Gravimetric delivered volume**
`V_act = Δm / (n × ρ)`
- **Use:** Dose-uniformity test (actuate n times, weigh loss).
- `Δm` = mass lost (g); `n` = actuations; `ρ` = density (g/mL; ≈1.00 for dilute aqueous). Acceptance per MFR (e.g., mean ±15% of nominal).

**F30. Fill verification by mass**
`m_fill = V_fill × ρ`
- **Use:** Confirm fill volume gravimetrically.
- `m_fill` = expected fill mass (g); `V_fill` = target fill (mL); `ρ` = density (g/mL).

**F31. Density**
`ρ = m / V`
- **Use:** Convert mass↔volume for QC.
- `m` = mass (g); `V` = volume (mL).

**F32. Percent yield**
`%Y = (V_actual / V_theoretical) × 100`
- **Use:** Batch reconciliation; investigate losses.
- `V_actual` = recovered volume (mL); `V_theoretical` = calculated batch volume (mL).

---

## 8. BEYOND-USE DATE

**F33. BUD assignment rule**
`BUD = min(USP default, earliest ingredient expiry, stability-supported limit)`
- **Use:** Assign conservative discard date.
- USP <795> defaults (verify current text): nonaqueous 180 d; aqueous preserved 35 d (CRT or fridge); aqueous nonpreserved 14 d (refrigerated). <797> products use Category-based BUDs, not these. State caps may be stricter.

---

## QUICK CONSTANTS
| Constant | Value | Meaning |
|---|---|---|
| Isotonic NaCl | 0.9% w/v = 0.009 g/mL | Tonicity baseline |
| Isotonic ΔTf | 0.52 °C | Freezing-point target |
| 1% NaCl ΔTf | 0.576 °C | FPD adjusting factor |
| Torsion MWQ | 120 mg | SR 6 mg, 5% error |
| Aqueous density | ≈1.00 g/mL | Dilute solutions only |
| Nasal pH target | ~4.5–6.5 | Verify per MFR |
| Osmolality target | ~280–320 mOsm/kg | Verify per MFR |
| mg→µg | ×1000 | Dose conversion |
