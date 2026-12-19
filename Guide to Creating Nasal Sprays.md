# STANDARD OPERATING PROCEDURE (SOP)
## Compounding of Nonsterile and Sterile Nasal Spray Preparations

| Document Control | |
|---|---|
| **SOP Number:** | CMP-NS-001 |
| **Version:** | 2.0 (Educational Template) |
| **Effective Date:** | [Date] |
| **Review Cycle:** | Annual, or upon USP/FDA/state board revision |
| **Prepared By:** | [Compounding Pharmacist] |
| **Approved By:** | [Pharmacist-in-Charge / PIC] |
| **Applies To:** | All pharmacists and technicians authorized to compound |

---

> ## ⚠️ CRITICAL DISCLAIMER
> This document is an **educational template for licensed pharmacy professionals**. It is NOT a validated Master Formulation Record (MFR) and must NOT be used to compound any preparation without:
> 1. Verification against a **validated, stability-supported formulation** from a recognized source (e.g., PCCA, peer-reviewed *International Journal of Pharmaceutical Compounding* (IJPC), Trissel's, or an in-house stability study).
> 2. A **legally valid, patient-specific prescription**.
> 3. Compliance with the **current official texts** of USP <795>, <797>, <800> (as applicable), FDA policy, and your state/provincial board of pharmacy regulations.
> 4. Review and approval by the **Pharmacist-in-Charge**.
>
> Illustrative formulas and calculations below are for **teaching purposes only**. Numerical values (E-values, solubilities, pH ranges, BUDs) must be independently verified against primary references before use.

---

## TABLE OF CONTENTS
1. Purpose, Scope & Responsibilities
2. Regulatory & Standards Framework
3. Nasal Physiology & Biopharmaceutic Design Targets
4. Formulation Science & Preformulation
5. Facilities, Equipment & Personnel Competency
6. Documentation System
7. Master Compounding Procedure (Step-by-Step)
8. Worked Examples with Full Calculations
9. Quality Control & Batch Release
10. Packaging, Labeling & Beyond-Use Dating
11. Patient Counseling & Administration Technique
12. Cleaning, Waste & Cross-Contamination Control
13. Complaints, Out-of-Specification Results & Recalls
14. Troubleshooting Guide
15. Appendices (Calculation Reference, Templates, Checklists, References)

---

## 1. PURPOSE, SCOPE & RESPONSIBILITIES

### 1.1 Purpose
To define a standardized, reproducible, and compliant process for compounding intranasal spray preparations (solutions and suspensions) that ensures identity, strength, quality, purity, and uniformity of the finished preparation.

### 1.2 Scope
Covers aqueous nasal sprays prepared in metered-dose pump bottles. Related but distinct dosage forms are addressed only where they intersect:
- **Nasal irrigations/rinses** (high-volume, e.g., 240 mL sinus rinses) — different deposition, different sterility expectations (see §3.4).
- **Nasal drops, gels, ointments, powders** — out of scope.
- **Nebulized/aerosolized nasal products** — out of scope (different droplet-size requirements).

### 1.3 Responsibilities
| Role | Responsibility |
|---|---|
| Pharmacist-in-Charge (PIC) | SOP approval, MFR validation, BUD assignment authority, QA program, recall authority |
| Compounding Pharmacist | Prescription review, calculation verification, in-process and final QC, final release, counseling |
| Compounding Technician | Weighing/measuring, compounding per MFR, documentation, cleaning (only after documented competency) |
| QA Designee | Environmental monitoring review, equipment calibration logs, complaint/OOS investigation, annual SOP review |

**Rule of two:** Every critical step (ingredient identity, calculations, weights, final volume, label) is performed by one person and **independently verified by a second qualified person**, with both initials recorded.

---

## 2. REGULATORY & STANDARDS FRAMEWORK

### 2.1 Applicable USP Chapters
| Chapter | Subject | Relevance |
|---|---|---|
| **<795>** | Nonsterile Compounding | Default framework for most nasal sprays for intact mucosa; garb, facilities, MFR/CR, BUDs |
| **<797>** | Sterile Compounding | Applies when sterility is required (e.g., post-surgical use, compromised mucosa, preservative-free products intended for such use, or per prescriber/jurisdiction) |
| **<800>** | Hazardous Drugs | Applies if any API is on the NIOSH hazardous drug list (containment, dedicated equipment, deactivation/decontamination) |
| **<51>** | Antimicrobial Effectiveness Testing | Justifies preservative systems in multidose aqueous products |
| **<61>/<62>/<1111>** | Microbial Enumeration / Specified Microorganisms / Acceptance Criteria | Microbial quality limits for nonsterile nasal products |
| **<1163>** | Quality Assurance in Pharmaceutical Compounding | Overall QA program design |
| **<41>/<1251>** | Balances / Weighing on an Analytical Balance | Minimum weighable quantity (MWQ), calibration |
| **<791>** | pH | pH measurement method |
| **<785>** | Osmolality and Osmolarity | Tonicity verification |

### 2.2 Federal Framework (United States)
- **FD&C Act §503A (traditional compounding):** Requires patient-specific prescriptions; restricts compounding of drugs **withdrawn/removed for safety reasons** and those FDA has identified as **difficult to compound**; bulk API must (a) have a USP/NF monograph, (b) be a component of an FDA-approved drug if no monograph exists, or (c) appear on the **503A Bulks List**.
- **"Essentially a copy" restriction:** You may not regularly or inordinately compound a preparation essentially identical to a commercially available approved product. **Document the patient-specific clinical rationale** (e.g., preservative-free requirement, allergy to a commercial excipient, unavailable strength, combination product, discontinued commercial product).
- **§503B (outsourcing facilities):** cGMP, different rules; out of scope for a typical community/hospital compounding pharmacy but relevant if supplying offices without patient-specific Rx.
- **DEA:** If a controlled substance is involved (e.g., certain specialty nasal formulations), ensure DEA registration, security, biennial inventory, and recordkeeping compliance.
- **State Board of Pharmacy:** May impose stricter rules (e.g., mandatory sterility for certain nasal uses, specific BUD caps, reporting). **State law that is stricter than federal/USP prevails.**

### 2.3 Classification Decision: <795> vs <797>
```
Is the product intended for:
  • Post-surgical nasal/sinus cavities (e.g., post-FESS)?
  • Compromised/injured mucosa?
  • A preservative-free multidose format where sterility is the only microbial control?
  • Any use where the prescriber or jurisdiction requires sterility?
        │
        ├── YES → Compound under USP <797> (sterile; Category-based BUDs)
        └── NO  → Compound under USP <795> (nonsterile; preserved or
                   refrigerated nonpreserved with short BUD)
```
> **Note:** USP <795> (2023 revision) explicitly excludes certain routes that must be sterile. Confirm current chapter text and any board interpretations for nasal products in your jurisdiction.

---

## 3. NASAL PHYSIOLOGY & BIOPHARMACEUTIC DESIGN TARGETS

### 3.1 Relevant Anatomy & Physiology
- **Surface area:** ~150 cm²; highly vascularized respiratory epithelium (ciliated pseudostratified columnar) plus a small olfactory region.
- **Mucociliary clearance:** Mucus blanket moves posteriorly at ~5 mm/min; **functional residence time of a simple solution is only ~15–20 minutes** — a primary constraint on bioavailability.
- **Nasal secretion pH:** Commonly cited ~5.5–6.5 (may range wider with disease).
- **Enzymatic activity:** Present (peptidases, CYPs) but less than GI/hepatic; avoids hepatic first-pass metabolism.
- **Volume tolerance:** Each nostril comfortably retains roughly **0.1–0.2 mL** per administration; excess runs off anteriorly (drip) or posteriorly (swallowed → GI absorption, taste complaints).

### 3.2 Formulation Design Targets
| Parameter | Typical Target | Rationale / Caution |
|---|---|---|
| **pH** | ~4.5–6.5 when API stability permits | Deviation causes stinging, sneezing, ciliary disruption; some marketed products deviate for solubility/stability — justify per MFR |
| **Tonicity** | Isotonic, ~280–320 mOsm/kg | Hypo/hypertonicity irritates and alters ciliary beat; **exception:** deliberately hypertonic saline (2–3%) for decongestion |
| **Droplet size** | Predominantly >10 µm (sprays typically ~20–200 µm) | Droplets <10 µm risk pulmonary deposition — nasal pumps are designed to minimize the fine fraction; never substitute nebulizer-type actuators |
| **Metered volume** | Commonly 50, 70, 100, or 140 µL/actuation | Match pump to prescribed dose; verify gravimetrically (§9) |
| **Viscosity** | Low enough to spray; optional mucoadhesive polymers | ↑ residence time vs. ↓ sprayability and possible ciliary effects — validate |
| **Preservation** | Adequate for multidose aqueous product, or preservative-free with short BUD/refrigeration or sterile processing | Benzalkonium chloride (BAC) is ciliotoxic at higher concentrations and associated with irritation — use minimum effective concentration per validated formula |
| **Clarity/Particle size (suspensions)** | Micronized API; no gritty aggregates; readily redispersible | Prevents irritation, nozzle clogging, dose nonuniformity |

### 3.3 Absorption Considerations
- Small, lipophilic, unionized molecules absorb best; polar/large molecules poorly (may need permeation enhancers — **rarely appropriate in routine compounding** due to mucosal toxicity risk).
- Suspensions must dissolve in the mucus layer before absorption — dissolution can be rate-limiting.
- Onset and duration differ from oral/IV; **never extrapolate doses between routes** without prescriber expertise.

### 3.4 Sprays vs. Irrigations — A Critical Safety Distinction
- **Sprays:** Low volume, anterior/middle meatus deposition.
- **Irrigations (e.g., budesonide sinus rinses):** High volume (typically 240 mL), reach sinuses especially post-surgery. **Post-surgical irrigation preparations should be sterile**, and patients must be counseled to use **only sterile, distilled, or previously boiled-and-cooled water** for any rinse — never untreated tap water (risk of *Naegleria fowleri* and *Acanthamoeba* infections, which have been fatal).

---

## 4. FORMULATION SCIENCE & PREFORMULATION

### 4.1 Preformulation Checklist (Complete Before Writing the MFR)
- [ ] API identity, salt form, and **potency correction** (anhydrous vs. hydrate; % purity per Certificate of Analysis)
- [ ] Aqueous solubility at target pH (determines solution vs. suspension)
- [ ] pKa, log P, and pH–solubility profile
- [ ] pH–stability profile (hydrolysis, oxidation, photolysis); identify optimal stability pH window and reconcile with physiologic tolerance
- [ ] Particle size specification (suspensions: micronized, typically low single-digit to ~25 µm)
- [ ] Excipient compatibility (e.g., **BAC is inactivated by anionic species and bound by nonionic micelles** such as polysorbates — preservative efficacy must be validated for the *final* matrix)
- [ ] Container-closure compatibility (sorption of API/preservative to plastics/rubber; extractables/leachables; light protection)
- [ ] Literature stability data for the **exact formulation, concentration, vehicle, pH, preservative, and container** (IJPC, Trissel's, PCCA studies) — this drives the BUD (§10.3)

### 4.2 Solution vs. Suspension Decision
| Condition | Approach |
|---|---|
| API solubility ≥ required concentration at tolerable pH | **Solution** (preferred: dose uniformity, no clogging, no shaking dependence) |
| API practically insoluble (e.g., most corticosteroids) | **Suspension** (micronized API + wetting agent + structured vehicle) — or solubilization strategy below |
| Solubilization needed | Cosolvents (propylene glycol, PEG 400 — limit due to irritation), cyclodextrins (e.g., HP-β-CD), surfactants (e.g., polysorbate 80 at low %), pH/salt adjustment. **Every solubilizer must be justified for intranasal tolerability and preservative compatibility.** |

### 4.3 Common Excipients (Illustrative Ranges — Verify Per MFR)
| Function | Examples | Typical Intranasal Range | Key Cautions |
|---|---|---|---|
| Vehicle | Purified Water USP; Sterile Water for Irrigation/Injection (if sterile); 0.9% NaCl | q.s. | Water quality is the #1 microbial risk; use freshly produced/qualified water |
| Preservative | Benzalkonium chloride | 0.005–0.02% w/v | Ciliotoxicity; anionic incompatibility; micellar binding; adsorption to some plastics/rubber |
| Preservative alternative | Phenylethyl alcohol (~0.25–0.5%) | Per validated formula | Weaker against some Gram-negatives; often combined with BAC |
| Chelator | Disodium EDTA | 0.01–0.1% | Boosts preservation (esp. *Pseudomonas*); adds tonicity |
| Buffer | Citrate, phosphate, acetate | Low buffer capacity (≈0.01–0.05 M) | Low capacity lets nasal pH recover; buffer salts contribute tonicity |
| Tonicity agent | NaCl, dextrose, glycerin | q.s. to ~290 mOsm/kg | Calculate via E-values (§4.5); verify by osmometer |
| Wetting agent | Polysorbate 80 | 0.01–0.1% | Can reduce free BAC; verify <51> support |
| Suspending/structured vehicle | MCC–CMC-Na (Avicel RC/CL types), HPMC, xanthan gum | ~0.5–2% | Thixotropy aids redispersion + sprayability; requires proper hydration/dispersion technique |
| Antioxidant | Sodium metabisulfite, ascorbic acid | Per MFR | **Sulfites: hypersensitivity risk, especially in asthmatics — avoid unless essential; label** |
| Humectant | Glycerin, propylene glycol | 1–5% | Also contributes tonicity; high % irritates |

### 4.4 Preservation Strategy (Deep Dive)
1. **Multidose aqueous nasal sprays require an effective preservative system** unless prepared sterile and packaged to maintain sterility, or assigned a very short refrigerated BUD as a nonpreserved aqueous preparation.
2. **USP <51> Antimicrobial Effectiveness Testing** is the gold standard. Most 503A pharmacies cannot run <51> per batch — therefore **use only formulas with documented preservative efficacy for the same matrix**, or send representative batches to a contract lab during formula validation.
3. **BAC pitfalls:** inactivated by anionic drugs/surfactants; partitioned into polysorbate micelles (↓ free, active fraction); adsorbs to some rubber closures and plastics; ciliotoxic and associated with irritation/paradoxical congestion at higher concentrations. **Trend toward preservative-free formats** (unit-dose, or sterile multidose devices) where feasible.
4. **Nonpreserved aqueous products:** short BUD + refrigeration (see §10.3); consider sterile processing if clinical use demands it.
5. **Water control:** Use Purified Water USP (or better) produced/qualified per policy; monitor water system microbial counts; never use tap, bottled "drinking," or store-bought "distilled" water of unverified quality for compounding.

### 4.5 Tonicity Calculation — Sodium Chloride Equivalent (E-Value) Method
**Definition:** E = grams of NaCl osmotically equivalent to 1 g of the substance.

```
NaCl required (g) = (0.009 × V_mL) − Σ (w_i × E_i)

where:
  V_mL  = total batch volume
  0.009 = g NaCl per mL for isotonicity (0.9%)
  w_i   = grams of each solute i (API, buffer salts, preservative, EDTA…)
  E_i   = sodium chloride equivalent of solute i (look up; do NOT guess)
```
- If the result is ≤ 0, the solution is already hypertonic — reconsider formula.
- Alternative: freezing-point depression method, or direct **osmolality measurement** (preferred verification, USP <785>).
- **Always verify measured osmolality** (~280–320 mOsm/kg target unless intentionally hypertonic).

### 4.6 pH Adjustment
- Calibrate pH meter with ≥2 (preferably 3) fresh buffers bracketing the target (USP <791>).
- Adjust with **dilute** acid/base (e.g., 0.1 N HCl / 0.1 N NaOH) or buffer components, dropwise, with stirring; record volumes used.
- Re-check pH **after QS to final volume** and again at release.
- Suspensions: pH drift is common as API equilibrates — allow equilibration time per MFR before final reading.

### 4.7 Stability Considerations
| Type | Examples | Mitigation |
|---|---|---|
| Chemical | Hydrolysis (esters), oxidation, photolysis | Optimal pH, antioxidants/chelators, amber bottles, refrigeration |
| Physical | Precipitation on refrigeration, crystal growth (Ostwald ripening), caking, pH drift, preservative sorption | Structured vehicles, controlled flocculation, compatible closures, shake-well labeling |
| Microbiological | Preservative failure, water contamination | Validated preservation, qualified water, clean technique, short BUDs |

---

## 5. FACILITIES, EQUIPMENT & PERSONNEL COMPETENCY

### 5.1 Facility Requirements
| Framework | Minimum Facility |
|---|---|
| **USP <795>** | Designated, uncluttered, cleanable compounding area separate from high-traffic/dispensing zones; potable water, hand-washing sink, adequate lighting; surfaces non-porous and cleanable; controlled access |
| **USP <797>** | ISO Class 5 PEC (LAFW/CAI/CACI) in ISO 7 buffer room with ISO 8 (or better) ante-room; OR a Containment Segregated Compounding Area (CCSC) for Category 1 only; certification ≥ every 6 months; pressure differentials; environmental monitoring per chapter |
| **USP <800>** | Containment PEC (negative pressure), negative-pressure room, dedicated tools, deactivation/decontamination/cleaning procedures for HDs |

### 5.2 Equipment & Calibration
| Equipment | Requirement |
|---|---|
| Analytical balance | Calibrated/verified daily with certified weights; determine **Minimum Weighable Quantity (MWQ)** per USP <41>/<1251> (see §5.3); level, draft-shielded, vibration-free bench |
| pH meter | 2–3 point calibration each use day; electrode maintenance log |
| Osmometer | Calibration with standards each use day (freezing-point type preferred) |
| Graduates/syringes | Select smallest device that holds the volume (measure ≥20% of capacity where possible); Class A glassware where accuracy critical |
| Homogenizer/high-shear mixer | For structured vehicles (e.g., MCC–CMC-Na dispersion); cleaning validated |
| Nasal pump bottles | Qualified supplier; metered volume certificate; lot traceability; compatibility data |
| Thermometer/hygrometer | Logged daily (storage and compounding area) |

### 5.3 Minimum Weighable Quantity (MWQ) — Do the Math, Every Balance
**Torsion/Class A balance (sensitivity requirement SR = 6 mg, ≤5% error):**
```
MWQ = SR / acceptable error = 6 mg / 0.05 = 120 mg
```
**Electronic analytical balance (USP <41>):**
```
Repeatability: 2 × SD / smallest net weight ≤ 0.10%
→ MWQ = (2 × SD) / 0.001 = 2000 × SD
(If measured SD < 0.41d, substitute SD = 0.41d, where d = scale interval)
Apply an additional safety factor per USP <1251> and local policy.
```
**If the required API mass < MWQ → you MUST use an aliquot (§8.2) or scale the batch up. Never weigh below MWQ.**

### 5.4 Personnel Training & Competency (Documented, Before Independent Work)
- Hand hygiene and garbing (per applicable chapter)
- Calculation competency (annual; include MWQ, aliquots, E-values, % strength, dilutions)
- Equipment use and calibration (balance, pH meter, osmometer)
- Aseptic technique + media-fill + gloved fingertip sampling (**if <797>**; initially and at least every 6 months for Category 1/2 personnel per chapter)
- Cleaning and disinfection technique
- MFR/CR documentation and labeling accuracy
- Allergen/hazardous drug awareness (<800> if applicable)
- **Annual requalification** and retraining after any OOS/complaint attributable to technique

---

## 6. DOCUMENTATION SYSTEM

### 6.1 Ingredient Qualification
- Source APIs from **FDA-registered suppliers**; obtain and file **Certificate of Analysis (CoA)** (identity, assay/potency, water content, impurities, lot, expiry) and **SDS** for every lot.
- Verify USP/NF grade where a monograph exists; apply **potency corrections** (salt/hydrate/purity) in calculations.
- Assign internal lot numbers; maintain ingredient logs with opening dates and storage conditions.
- Quarantine until released by the pharmacist; first-in-first-out; never use expired ingredients.

### 6.2 Master Formulation Record (MFR) — Required Contents
1. Name, strength, dosage form, route
2. Complete ingredient list with grades, quantities per unit/batch, and functions
3. Calculations (including MWQ/aliquot strategy, overage, potency corrections)
4. Equipment and container-closure specifications
5. Detailed step-by-step method with in-process checks and mixing times/speeds
6. Quality control expectations (appearance, pH range, osmolality range, dose uniformity, etc.)
7. Packaging, storage, labeling (including auxiliary labels)
8. **BUD and its justification** (stability reference or USP default)
9. References cited
10. Preparer/approver signatures and dates; version control

### 6.3 Compounding Record (CR) — Required Contents (Per Batch)
- MFR reference/version; batch/Rx number; date(s) of compounding
- Identity and **lot numbers, sources, expiry** of every ingredient and component
- Actual weights/volumes; aliquot calculations; potency corrections applied
- Equipment IDs; in-process and final QC results (pH, osmolality, appearance, dose checks)
- Yield, overage reconciliation, BUD assigned, storage condition
- Names/initials of compounder **and verifying pharmacist** at each critical step
- Final release signature of pharmacist; label copy attached
- Retention per state law (commonly ≥3 years; verify)

---

## 7. MASTER COMPOUNDING PROCEDURE (STEP-BY-STEP)

> Perform under <795> unless §2.3 directs <797>; if <797>, all open-manipulation steps occur in ISO 5 with full aseptic garb and technique.

### STEP 0 — Prescription & Clinical Review (Pharmacist)
- Verify legality, patient identity, allergies (including **excipient allergies**, e.g., BAC), diagnosis/indication, dose, frequency, duration.
- Check drug interactions, duplication, pregnancy/pediatric considerations.
- Confirm clinical rationale vs. commercial products ("essentially a copy" check, §2.2).
- Confirm route-appropriate dose; **contact prescriber** for any ambiguity. Document.

### STEP 1 — Formula & BUD Verification (Pharmacist)
- Retrieve approved MFR; confirm version.
- Confirm stability/preservation support and BUD basis (§10.3).
- Confirm classification (<795>/<797>/<800>).

### STEP 2 — Calculations & Independent Verification
- Compute batch size = prescribed deliverable volume + **priming/dead-volume overage** (§8.4).
- Apply potency/salt corrections; compute each ingredient; check every mass against MWQ; design aliquots if needed.
- Compute tonicity (§4.5) and buffer amounts.
- **Second qualified person independently recalculates everything.** Both initial the worksheet.

### STEP 3 — Area & Equipment Preparation
- Clean compounding surface and equipment with germicidal detergent, then 70% IPA (sterile area: per <797> cleaning/sporicidal schedule).
- Verify balance daily check, pH meter calibration, osmometer calibration — log all.
- Stage only the ingredients/equipment for this batch (line clearance to prevent mix-ups).

### STEP 4 — Garbing & Hand Hygiene
- Remove hand/wrist jewelry; perform hand hygiene per chapter; don garb (gown, hair cover, mask, gloves as required by classification and risk assessment).
- <797>: full aseptic garb sequence in ante-room; sanitize gloves with sterile 70% IPA frequently.

### STEP 5 — Ingredient Verification at the Bench
- Second person confirms **each container's identity, grade, lot, expiry** against the CR; initials recorded.
- Inspect ingredients for abnormal appearance/odor/clumping.

### STEP 6 — Weighing & Measuring
- Weigh solids on verified balance using tared boats; record actual mass to balance precision.
- **Aliquot technique** where mass < MWQ (§8.2): prepare stock solution (preferred for soluble APIs) or solid trituration; record stock concentration, aliquot volume/mass, and discard remainder per policy.
- Measure liquids in correctly sized graduates/syringes; read meniscus at eye level.

### STEP 7 — Preparation of the Structured Vehicle (Suspensions Only)
- Disperse suspending agent (e.g., MCC–CMC-Na) in a portion of purified water using **high-shear mixing** per supplier technique; allow full hydration (time per MFR, often ≥30 min).
- Incomplete hydration → poor redispersion and dose nonuniformity. Do not shortcut.

### STEP 8 — API Incorporation
**Solutions:**
1. Dissolve API in a portion of vehicle (or aliquot stock) with stirring; gentle heat only if MFR permits and stability allows.
2. Add buffer, chelator, tonicity agents, preservative — each fully dissolved before the next.

**Suspensions:**
1. **Levigate** micronized API with wetting agent/humectant (e.g., glycerin ± polysorbate) to a smooth, lump-free paste (geometric addition).
2. Incorporate structured vehicle by geometric dilution with thorough mixing.
3. Avoid excessive shear that could fracture particles or entrain air.

### STEP 9 — QS to Final Volume
- Transfer quantitatively to a tared/graduated vessel; rinse the compounding vessel with small vehicle portions and add rinses (quantitative transfer).
- QS to the calculated batch volume; mix to homogeneity.

### STEP 10 — In-Process pH & Osmolality
- Measure pH (calibrated meter); adjust per §4.6; re-check after equilibration.
- Measure osmolality; adjust tonicity if outside MFR range; re-mix and re-check.
- Record actual values, adjustments, and volumes used.

### STEP 11 — Filtration (Solutions Only — If MFR Specifies)
- Clarifying filtration (e.g., 0.22 µm) reduces particulates and bioburden.
- **Filtration through 0.22 µm does NOT confer sterility** unless performed aseptically into a sterile, closed system under <797>.
- **NEVER fine-filter a suspension** — you will remove the API.

### STEP 12 — Filling & Assembly
- Fill qualified nasal bottles to target fill volume (deliverable + overage); verify fill gravimetrically on a sample basis.
- Insert dip tube, crimp/screw metered pump per manufacturer torque/spec.
- **Prime** per pump instructions (typically 3–7 actuations into a tissue until a uniform plume); re-prime rules go on the label.
- Inspect plume visually; reject malformed sprays.

### STEP 13 — Final QC & Pharmacist Release (§9)
- Appearance, pH, osmolality (per MFR), fill weight, dose-uniformity check, redispersibility (suspensions), leak check, label accuracy.
- Pharmacist signs release; assign BUD; file CR.

### STEP 14 — Counseling, Dispensing & Follow-Up (§11)
- Counsel technique, storage, BUD, expectations, adverse effects; document.
- Schedule follow-up for efficacy/tolerability (especially steroids: delayed onset).

---

## 8. WORKED EXAMPLES WITH FULL CALCULATIONS
> **ILLUSTRATIVE ONLY.** Verify every constant (E-values, solubilities, pH targets) and use a validated MFR before any actual compounding.

### 8.1 Example A — Ipratropium Bromide 0.03% Nasal Spray (Solution), 30 mL Deliverable

**Target:** 0.3 mg/mL; pH ~4.5–6.0 (per validated MFR); isotonic; preserved.

**Batch size with overage (§8.4):** 30 mL + 1 mL overage = **31 mL**

| Ingredient | Function | Calculation | Amount |
|---|---|---|---|
| Ipratropium bromide | API | 0.3 mg/mL × 31 mL | **9.3 mg** (< MWQ 120 mg → stock aliquot) |
| Benzalkonium chloride | Preservative | 0.01% × 31 mL = 3.1 mg | **0.31 mL of 1% w/v stock** |
| Disodium EDTA | Chelator | 0.01% × 31 mL = 3.1 mg | **0.31 mL of 1% w/v stock** |
| Sodium chloride | Tonicity | See below | **≈0.278 g** |
| Buffer (e.g., citrate) | pH | Per MFR; account tonicity | q.s. |
| Purified Water USP | Vehicle | q.s. | to 31 mL |

**API stock aliquot (soluble API):**
```
Weigh 120.0 mg ipratropium bromide (≥ MWQ) → QS to 12.0 mL with vehicle
Stock = 10 mg/mL
Aliquot needed = 9.3 mg ÷ 10 mg/mL = 0.93 mL  (1 mL syringe, 0.01 mL graduations)
Discard unused stock per policy (no reuse without validated stock stability).
```
*Apply CoA potency/hydrate correction to the 120 mg weigh if applicable.*

**Tonicity (E-value method; E_ipratropium ≈ 0.13 — VERIFY):**
```
NaCl = (0.009 × 31) − (0.0093 g × 0.13) − (contributions of BAC, EDTA, buffer)
     = 0.279 − 0.0012 − (small; compute per MFR)
     ≈ 0.278 g
Verify final osmolality 280–320 mOsm/kg; adjust if needed.
```

**Process:** Dissolve buffer/EDTA/NaCl in ~20 mL vehicle → add API aliquot → add BAC stock → QS 31 mL → pH check/adjust → osmolality check → optional 0.22 µm clarifying filtration → fill, prime, QC.

**Dose sanity check:** 0.3 mg/mL × 0.07 mL (70 µL pump) = **21 µg/actuation** — consistent with the labeled commercial strength; confirm pump metered volume gravimetrically.

---

### 8.2 Example B — Budesonide 0.05% Nasal Spray (Suspension), 250 mL Batch
**Why suspension?** Budesonide aqueous solubility is on the order of ~30 µg/mL — far below 500 µg/mL (0.05%). A solution is not feasible without aggressive solubilization; use a micronized suspension.

**Why 250 mL?** 0.5 mg/mL × 250 mL = **125 mg API ≥ MWQ (120 mg)** — scaling the batch avoids an aliquot. (Alternatively, use a validated solid-trituration aliquot.)

| Ingredient | Function | Amount (250 mL) | Notes |
|---|---|---|---|
| Budesonide, micronized | API | 125 mg | Verify particle size spec |
| MCC–CMC-Na (Avicel RC/CL type) | Structured vehicle | 3.75 g (1.5%) | High-shear dispersion + hydration ≥30 min |
| Polysorbate 80 | Wetting | 50 mg → **0.5 mL of 10% stock** | < MWQ → aliquot; verify BAC efficacy with surfactant present |
| Glycerin | Humectant/tonicity | q.s. (~2%) | Verify osmolality; contributes tonicity |
| Benzalkonium chloride | Preservative | 25 mg → **2.5 mL of 1% stock** | Or preservative-free sterile format with short BUD |
| Disodium EDTA | Chelator | 25 mg → **2.5 mL of 1% stock** | |
| Purified Water USP | Vehicle | q.s. 250 mL | |

**Process highlights:**
1. Disperse Avicel in ~150 mL water with high shear; hydrate fully.
2. Levigate budesonide with glycerin + polysorbate stock → smooth paste.
3. Geometric dilution into structured vehicle.
4. Add BAC/EDTA stocks; QS 250 mL; mix thoroughly (avoid air entrainment).
5. pH per validated MFR (commonly mildly acidic); allow equilibration before final reading.
6. Fill with continuous gentle agitation to maintain uniformity; **verify dose uniformity across the fill run** (beginning/middle/end bottles).

**Label:** "SHAKE WELL before each use." Counsel that full anti-inflammatory effect may take days–weeks.

---

### 8.3 Aliquot Methods — General Rules
| Method | When | Key Rule |
|---|---|---|
| **Solution aliquot (stock)** | Water-soluble API/excipient | Stock concentration chosen so aliquot volume is accurately measurable; account for stock vehicle in QS; discard remainder unless validated |
| **Solid trituration aliquot** | Insoluble API for suspensions | Diluent must be formula-compatible and **accounted for** (tonicity, % solids); geometric dilution; content uniformity of triturate assumed only with proper technique |
| **Batch scale-up** | Preferred when practical | Scale so every weigh ≥ MWQ |

### 8.4 Overage & Priming Calculation
```
Overage = (priming actuations × metered volume) + pump/dip-tube dead volume
Fill volume = deliverable volume + overage

Example: 100 µL pump, 5 priming sprays, ~0.2 mL dead volume
Overage = (5 × 0.10 mL) + 0.2 mL = 0.7 mL
Fill for 30 mL deliverable = 30.7 mL (round per MFR/policy)
```
Label must reflect **deliverable** volume/doses; document reconciliation.

---

## 9. QUALITY CONTROL & BATCH RELEASE

### 9.1 Release Specifications (Set Per MFR)
| Test | Method | Illustrative Acceptance |
|---|---|---|
| Appearance | Visual against light/dark background | Solution: clear, particle-free; Suspension: uniform, no caking/aggregates |
| pH | USP <791>, calibrated meter | Within MFR range (e.g., 4.5–6.5) |
| Osmolality | USP <785>, freezing-point osmometer | ~280–320 mOsm/kg (unless intentionally hypertonic) |
| Fill volume/weight | Gravimetric (density ≈1 g/mL for dilute aqueous) | Target ± MFR tolerance |
| **Delivered-dose uniformity** | Actuate n=10 after priming; weigh bottle before/after; mass/actuation ÷ density = volume | Mean within ±15% of nominal metered volume; low variability (set limits per MFR) |
| Redispersibility (suspensions) | Invert/shake per label; inspect | Complete redispersion within specified shakes; no cake |
| Spray plume | Visual | Full, symmetric mist; no streaming/dribble |
| Leak/assembly | Invert, gentle pressure | No leakage; pump secure |
| Label accuracy | 100% check vs. Rx and CR | Zero defects |

### 9.2 Microbial Quality
- **USP <1111> acceptance criteria for nasal route (nonsterile):**
  - Total aerobic microbial count (TAMC): ≤ 10² CFU/mL
  - Total combined yeasts/molds (TYMC): ≤ 10¹ CFU/mL
  - **Absence of *Staphylococcus aureus* and *Pseudomonas aeruginosa*** in 1 mL
- Routine per-batch microbial testing is not generally required under <795>, but is prudent for: nonpreserved products, high-risk patients, water-system excursions, or per policy. Use <61>/<62> methods via qualified lab.
- **Sterile products (<797>):** sterility testing per chapter for Category 2/3 as applicable; endotoxin testing where indicated; bacterial endotoxins limits per route/patient.

### 9.3 When to Outsource Testing
- Assay/content uniformity (HPLC), <51> preservative efficacy, sterility/endotoxin → contract analytical lab during **formula validation**, not typically per 503A batch.
- Document lab qualifications and results in the MFR file.

### 9.4 Release Authority
Only the **pharmacist** may release a batch. Any failed specification → quarantine + OOS procedure (§13). Never "test into compliance."

---

## 10. PACKAGING, LABELING & BEYOND-USE DATING

### 10.1 Container-Closure Selection
- Metered-dose nasal pump with documented metered volume and priming instructions; supplier CoA/lot traceability.
- Material compatibility: glass (amber for photolabile APIs) vs. HDPE/PET — verify API/preservative sorption and extractables.
- Avoid rubber/components known to bind BAC unless validated.
- Tamper-evident features where available; child-resistant where required.

### 10.2 Labeling (Beyond Standard Dispensing Requirements)
**Required/strongly recommended auxiliary labels:**
- "For intranasal use only"
- "SHAKE WELL before each use" (suspensions)
- "Prime before first use; re-prime if not used for [X] days" (per pump spec)
- "Discard after [BUD]"
- Storage: "Refrigerate" or "Store at controlled room temperature; protect from light" as applicable
- "Do not share this bottle" (infection control)
- Sulfite warning if applicable; preservative-free statement if applicable

### 10.3 Beyond-Use Date (BUD) Assignment
**BUD ≠ expiration date.** BUD is assigned from the date of compounding and capped by the earliest expiry of any ingredient.

**USP <795> (2023 revision) default maximum BUDs — verify current official text:**
| Formulation Type | Maximum BUD | Storage |
|---|---|---|
| Nonaqueous | 180 days | Per chapter |
| **Aqueous, preserved** | **35 days** | Controlled room temp or refrigerated |
| **Aqueous, nonpreserved** | **14 days** | **Refrigerated** |
| Solid dosage forms | 180 days | Per chapter |

- **Longer BUDs** require formulation-specific stability information meeting chapter provisions (appropriate stability data for the exact formulation/container/storage); document the reference and rationale in the MFR.
- **If <797> applies:** use Category-based BUDs (e.g., Category 1: ≤12 h room temp / ≤24 h refrigerated; Category 2/3 per chapter and testing). Do not apply <795> defaults to sterile products.
- State law may cap BUDs further. **Most restrictive applicable limit wins.**

---

## 11. PATIENT COUNSELING & ADMINISTRATION TECHNIQUE

### 11.1 Counseling Points
1. **Indication & expected onset** (e.g., intranasal steroids: days to 1–2 weeks for full effect; do not stop early).
2. **Priming:** shake (if suspension), remove cap, actuate into air away from face until fine mist appears (per label count); re-prime after non-use period.
3. **Technique:**
   - Gently blow nose first.
   - Head slightly **forward**, not tilted back.
   - Close opposite nostril; insert tip just inside nostril, **aim away from the septum** (toward the outer wall/ear) to reduce epistaxis and septal injury.
   - Actuate while sniffing **gently** (hard sniffing pulls drug past the mucosa into the throat).
   - Repeat other side; avoid blowing nose for ~15 minutes.
   - Wipe actuator clean; recap. Do not share.
4. **Storage & BUD:** refrigerate if labeled; discard at BUD even if product remains.
5. **Adverse effects:** transient stinging/sneezing, dryness, epistaxis; report persistent bleeding, pain, whistling sound (septal perforation — rare), or signs of infection.
6. **Decongestant sprays** (if ever compounded/dispensed): **limit to ≤3 days** — rhinitis medicamentosa (rebound congestion).
7. **Irrigation users:** sterile/distilled/boiled-cooled water only; clean device per manufacturer; air-d
