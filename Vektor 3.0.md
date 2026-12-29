# Prescribing Simulator for a DSM-5-TR Learning Game
## A complete technical design and implementation guide for HTML/JavaScript

> **Educational-use warning.** This document describes how to build a *simulation* for teaching psychopharmacology. It is not a clinical decision-support system, not a prescribing tool, and not medical advice. Never use it to guide care of a real patient. Use synthetic patients only. Have a psychiatrist and a pharmacist review all medication content, interaction rules, and scoring rubrics before release.

---

## 0. What “every psychiatric medication” should mean in practice

A literal “every medication ever used psychiatrically” list is unbounded: it changes monthly, varies by country, includes off-label uses, salts, combination products, discontinued drugs, and long-acting injectable formulations. A buildable definition is:

**Register every FDA-approved psychotropic medication and every common off-label psychotropic, at the level of the active ingredient, plus the major product variants (oral, long-acting injectable, transdermal, liquid, ODT, combination products).**

Use **three coverage tiers** so that “complete coverage” is honest:

| Tier | Meaning | Approx. count | Simulation fidelity |
|---|---|---|---|
| **A — Mechanistic** | Core drugs learners must prescribe repeatedly | 60–80 | Full PK/PD, dose–response, adverse effects, interactions, monitoring, PGx, special populations |
| **B — Class-level** | Most remaining psychotropics | 80–120 | Class effect plus drug-specific overrides for dose, interactions, contraindications, adverse effects, monitoring |
| **C — Registry placeholder** | Long-tail, rare, discontinued, or non-US drugs | all remaining RxNorm psychotropic ingredients | Dose range, contraindications, major interactions, monitoring flags; simulator explicitly labels “reduced fidelity” |

This gives you **complete registry coverage** without pretending that every drug has a fully mechanistic model.

### 0.1 Sources for the registry

Use these as the data pipeline rather than typing drug lists by hand:

- **RxNorm / RxClass API** for ingredient-level identity, class membership, and product variants.
- **openFDA drug label API** and **DailyMed** for indications, contraindications, warnings, adverse reactions, monitoring, pregnancy/lactation text, and interaction language.
- **WHO ATC** classes as a sanity taxonomy: `N05A` antipsychotics, `N05B` anxiolytics, `N05C` hypnotics/sedatives, `N06A` antidepressants, `N06B` psychostimulants/ADHD agents, `N06D` anti-dementia drugs, `N07B` drugs used in addictive disorders.
- **Published formularies and prescribing guides** for curated dosing, titration, and monitoring summaries.
- **Pharmacist-curated interaction table** built from labels and a licensed interaction database if available. Do not scrape proprietary databases without a license.

A published RxNorm-based supplement gives a useful seed list of psychotropic ingredients, including antidepressants, antipsychotics, substance-use treatments, anxiolytics/sedatives/hypnotics, mood stabilizers, and stimulants[reference:0]. Use it as a starting seed, then expand with newer agents and formulations.

---

## 1. Architecture overview

### 1.1 Single-page HTML application

The app should be a static HTML/JS application with no backend required for the core simulation. This makes it easy to host on GitHub Pages, a school LMS, or a USB stick.

```
/prescribing-sim
  index.html
  styles.css
  /js
    main.js
    registry.js
    generator.js
    constraints.js
    simulator.js
    pkpd.js
    interactions.js
    monitoring.js
    scoring.js
    ui.js
    worker.js
  /data
    medications.json
    interaction-rules.json
    monitoring-rules.json
    question-pools.json
    case-index.json
  /tests
    golden-cases.json
    property-tests.js
```

### 1.2 Minimal HTML shell

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Prescribing Simulator — Educational Use Only</title>
  <link rel="stylesheet" href="./styles.css">
</head>
<body>
  <header class="app-header">
    <h1>Prescribing Simulator</h1>
    <p class="disclaimer">
      Educational simulation only. Not for clinical use. Synthetic patients.
    </p>
  </header>

  <main id="app"></main>
  <div id="modal-root"></div>

  <script type="module">
    import { boot } from './js/main.js';
    boot();
  </script>
</body>
</html>
```

### 1.3 Boot sequence

`main.js` should do the following, in order:

1. Load the medication registry from `data/medications.json`.
2. Load interaction rules, monitoring rules, and case index.
3. Open IndexedDB for saved cases and learner progress.
4. Start a Web Worker for simulation.
5. Render the “choose a case” screen.
6. When a case is selected, either load its seed from the index or generate it deterministically from the seed.
7. Render the patient chart and prescribing workspace.

```js
// js/main.js — simplified
import { loadRegistry } from './registry.js';
import { generateCase } from './generator.js';
import { createSimWorker } from './worker.js';
import { renderApp } from './ui.js';

export async function boot() {
  const registry = await loadRegistry('./data/medications.json');
  const worker = createSimWorker();

  const app = {
    registry,
    worker,
    caseIndex: await fetch('./data/case-index.json').then(r => r.json()),
    currentCase: null,
    simulationState: null,
    orders: [],
    day: 0
  };

  window.__app = app;
  renderApp(app);
}
```

### 1.4 Why a Web Worker matters

Simulating 30–90 days of pharmacokinetics, symptom trajectories, adverse events, labs, and interactions for multiple medications should not block the UI. Put the simulation loop in `worker.js`.

```js
// js/worker.js
import { advanceDays } from './simulator.js';

self.onmessage = (event) => {
  const { type, state, days } = event.data;

  if (type === 'advance') {
    const result = advanceDays(state, days);
    self.postMessage({ type: 'advanced', result });
  }

  if (type === 'counterfactual') {
    // Run an alternative regimen in parallel for debrief
    const result = advanceDays(event.data.altState, days);
    self.postMessage({ type: 'counterfactualResult', result });
  }
};
```

---

## 2. The medication registry

### 2.1 Registry schema

Every medication record should answer: *What is it, who should not take it, how is it dosed, what does it do, what goes wrong, and what must be monitored?*

```json
{
  "id": "sertraline",
  "rxnormIngredient": "36437",
  "atc": ["N06AB06"],
  "classes": ["ssri", "antidepressant"],
  "status": "fda_approved",
  "fidelityTier": "A",
  "indications": [
    {"id": "mdd", "evidence": "fda", "notes": "First-line for major depressive disorder"},
    {"id": "ptsd", "evidence": "fda"},
    {"id": "ocd", "evidence": "fda"},
    {"id": "panic", "evidence": "fda"},
    {"id": "social_anxiety", "evidence": "fda"}
  ],
  "formulations": [
    {"id": "sertraline_oral_tablet", "route": "oral", "release": "immediate", "strengthsMg": [25, 50, 100], "unit": "mg"},
    {"id": "sertraline_oral_liquid", "route": "oral", "release": "immediate", "strengthsMgPerMl": 20, "unit": "mg/mL"}
  ],
  "dosing": {
    "adult": {
      "startMg": 25,
      "targetMg": [50, 200],
      "maxMg": 200,
      "frequency": ["qd"],
      "titration": [
        {"week": 0, "doseMg": 25, "note": "Start"},
        {"week": 1, "doseMg": 50, "note": "Increase if tolerated"},
        {"week": 4, "doseMg": 100, "note": "Increase if inadequate response"}
      ]
    },
    "geriatric": {"startMg": 25, "maxMg": 200, "note": "Lower starting dose; monitor hyponatremia and falls"},
    "pediatric": {
      "ocd": {"ageMin": 6, "startMg": 25, "maxMg": 200},
      "mdd": {"ageMin": 12, "startMg": 25, "maxMg": 200}
    }
  },
  "pk": {
    "halfLifeHours": 26,
    "timeToSteadyStateDays": 5,
    "bioavailability": 0.44,
    "proteinBinding": 0.98,
    "vdLPerKg": 20,
    "metabolism": {
      "primary": ["CYP2B6", "CYP2C19", "CYP2D6", "CYP3A4"],
      "activeMetabolites": ["desmethylsertraline"]
    },
    "renalAdjustment": "no_usual_adjustment",
    "hepaticAdjustment": "consider_dose_reduction_in_severe"
  },
  "pd": {
    "primaryMechanism": "SERT inhibition",
    "receptorProfile": {"SERT": 0.9, "DAT": 0.1, "NET": 0.1},
    "clinicalOnsetDays": [14, 42],
    "responseEmax": 0.65,
    "ec50NgMl": 20
  },
  "adverseEffects": [
    {"id": "nausea", "class": "gi", "common": true, "typicalOnsetDays": [1, 14], "doseRelated": true},
    {"id": "sexual_dysfunction", "class": "sexual", "common": true, "typicalOnsetDays": [7, 42]},
    {"id": "hyponatremia", "class": "electrolyte", "serious": true, "riskFactors": ["older_age", "female", "diuretics"]},
    {"id": "qt_prolongation", "class": "cardiac", "serious": true, "doseRelated": true, "riskFactors": ["cardiac_disease", "electrolyte_abnormalities"]},
    {"id": "bleeding", "class": "hematologic", "serious": true, "riskFactors": ["nsaid", "anticoagulant"]}
  ],
  "monitoring": [
    {"item": "suicidality", "baseline": true, "followUpDays": [7, 14, 28], "note": "Especially early in treatment and in youth"},
    {"item": "sodium", "baseline": false, "followUpDays": [14, 30], "riskFactors": ["older_age", "diuretics"]},
    {"item": "blood_pressure", "baseline": true, "followUpDays": [30]}
  ],
  "contraindications": [
    {"condition": "maoi_use_within_14_days", "severity": "absolute"},
    {"condition": "known_ssri_hypersensitivity", "severity": "absolute"},
    {"condition": "pimozide_concurrent", "severity": "absolute"}
  ],
  "interactions": [
    {"with": "maoi", "severity": "contraindicated", "mechanism": "serotonergic", "management": "Do not combine"},
    {"with": "tramadol", "severity": "major", "mechanism": "serotonergic", "management": "Avoid or monitor closely"},
    {"with": "nsaid", "severity": "moderate", "mechanism": "platelet inhibition", "management": "Monitor for bleeding"}
  ],
  "pregnancy": {
    "riskSummary": "Use if benefits outweigh risks; monitor for postpartum hemorrhage and neonatal adaptation syndrome.",
    "lactation": "Low relative infant dose; monitor infant for irritability and feeding changes."
  },
  "pgx": {
    "CYP2C19": {"poorMetabolizer": "consider lower starting dose and slower titration"},
    "CYP2D6": {"poorMetabolizer": "modest exposure increase"}
  },
  "pearls": [
    "Do not stop abruptly; taper to avoid discontinuation syndrome.",
    "Sexual adverse effects are common and should be asked about directly."
  ],
  "sourceRefs": ["openFDA label", "RxNorm", "DailyMed"]
}
```

### 2.2 The full seed catalog to register

Register at least the following **active ingredients**. Add newer agents, combination products, and country-specific drugs through the same schema. This list is intentionally broad; the registry should be generated and audited, not typed into the UI by hand.

#### Antidepressants

**SSRIs**
- citalopram
- escitalopram
- fluoxetine
- fluvoxamine
- paroxetine
- sertraline

**SNRIs**
- desvenlafaxine
- duloxetine
- levomilnacipran
- venlafaxine

**Atypical / other antidepressants**
- bupropion
- mirtazapine
- nefazodone
- trazodone
- vilazodone
- vortioxetine
- dextromethorphan/bupropion combination

**Tricyclics and tetracyclics**
- amitriptyline
- amoxapine
- clomipramine
- desipramine
- doxepin
- imipramine
- maprotiline
- nortriptyline
- protriptyline
- trimipramine

**MAOIs**
- isocarboxazid
- phenelzine
- selegiline transdermal
- tranylcypromine

**NMDA / rapid-acting**
- esketamine intranasal
- ketamine IV (off-label; mark as off-label and require monitored setting)

#### Antipsychotics

**First-generation**
- chlorpromazine
- fluphenazine
- haloperidol
- loxapine
- perphenazine
- pimozide
- thioridazine
- thiothixene
- trifluoperazine
- molindone (where available)

**Second-generation**
- asenapine
- aripiprazole
- brexpiprazole
- cariprazine
- clozapine
- iloperidone
- lumateperone
- lurasidone
- olanzapine
- paliperidone
- quetiapine
- risperidone
- ziprasidone
- pimavanserin (parkinson’s-psychosis indication)
- xanomeline/trospium (muscarinic agonist; new mechanism)

**Long-acting injectables as product variants**
- aripiprazole monohydrate
- aripiprazole lauroxil
- fluphenazine decanoate
- haloperidol decanoate
- olanzapine pamoate
- paliperidone palmitate
- risperidone long-acting injection
- olanzapine/samidorphan combination

#### Mood stabilizers and related

- carbamazepine
- divalproex sodium / valproate
- lamotrigine
- lithium carbonate / lithium citrate
- oxcarbazepine (off-label mood)
- topiramate (off-label mood)
- gabapentin (off-label mood/anxiety)
- pregabalin (off-label mood/anxiety)

#### Anxiolytics, sedatives, and hypnotics

**Benzodiazepines**
- alprazolam
- chlordiazepoxide
- clonazepam
- clorazepate
- diazepam
- estazolam
- flurazepam
- lorazepam
- midazolam
- oxazepam
- quazepam
- temazepam
- triazolam

**Non-benzodiazepine anxiolytics**
- buspirone
- hydroxyzine
- pregabalin
- gabapentin

**Z-drugs and other hypnotics**
- eszopiclone
- zaleplon
- zolpidem
- pentobarbital
- butalbital-containing products (flag as not first-line)

**Orexin antagonists**
- daridorexant
- lemborexant
- suvorexant

**Melatonin agonists**
- ramelteon
- tasimelteon

#### Stimulants and ADHD nonstimulants

- amphetamine mixed salts
- dextroamphetamine
- lisdexamfetamine
- methamphetamine
- methylphenidate immediate release
- methylphenidate extended release
- dexmethylphenidate
- serdexmethylphenidate/dexmethylphenidate combination
- atomoxetine
- viloxazine
- guanfacine
- clonidine
- bupropion (off-label ADHD)

#### Substance-use disorder medications

- acamprosate
- disulfiram
- naltrexone oral
- naltrexone long-acting injection
- buprenorphine
- buprenorphine/naloxone
- methadone
- varenicline
- nicotine replacement formulations
- bupropion (smoking cessation)

#### Dementia and cognitive medications

- donepezil
- rivastigmine transdermal and oral
- galantamine
- memantine
- memantine/donepezil combination

#### Movement-disorder and tardive-dyskinesia medications

- valbenazine
- deutetrabenazine
- tetrabenazine
- benztropine
- trihexyphenidyl
- amantadine

#### Other psychotropics and psychiatric-adjacent medications

- propranolol (performance anxiety, off-label)
- clonidine (PTSD, sleep, off-label)
- prazosin (PTSD nightmares, off-label)
- modafinil / armodafinil (off-label psychiatric uses)
- sodium oxybate (narcolepsy; not primary psychiatric)
- zuranolone (postpartum depression)
- brexanolone IV (postpartum depression)
- naltrexone/bupropion combination (not primary psychiatric, but relevant)
- buprenorphine/samidorphan? (depression, if available in your jurisdiction)

> **Do not include** unapproved psychedelics as routine options unless your curriculum explicitly covers investigational or regulated use. If you include them, label them “investigational/not FDA-approved” and gate them behind a separate curriculum module.

### 2.3 Product variants

For each ingredient, generate product variants:

```json
{
  "productId": "paliperidone_palmitate_3mo_im",
  "ingredientId": "paliperidone",
  "route": "intramuscular",
  "release": "long_acting",
  "doseUnit": "mg",
  "strengths": [273, 410, 546, 819],
  "dosingIntervalDays": [90],
  "notes": "Three-month formulation; do not substitute mg-for-mg with oral or monthly formulations."
}
```

This matters because learners must distinguish **oral vs LAI**, **mg vs mg-equivalent**, and **dosing interval**.

### 2.4 Ingestion pipeline

Do not hand-enter the entire registry. Build a Node script that:

1. Queries RxClass for class members.
2. Resolves ingredients through RxNorm.
3. Pulls label sections from openFDA or DailyMed.
4. Extracts indications, contraindications, warnings, adverse reactions, and monitoring language.
5. Maps free text to structured fields using rules plus a small LLM-assisted extraction step.
6. Flags missing fields for human review.
7. Writes `medications.json` and a `coverage-report.json`.

```js
// scripts/build-registry.mjs — conceptual
const classes = [
  'N05A', 'N05B', 'N05C', 'N06A', 'N06B', 'N06D', 'N07B'
];

const ingredients = new Map();

for (const atc of classes) {
  const members = await rxclass.getClassMembers(atc);
  for (const member of members) {
    const ingredient = await rxnorm.getIngredient(member.rxcui);
    ingredients.set(ingredient.rxcui, ingredient);
  }
}

const records = [];

for (const ingredient of ingredients.values()) {
  const label = await openfda.getLabelByRxcui(ingredient.rxcui);
  const record = {
    id: slug(ingredient.name),
    rxnormIngredient: ingredient.rxcui,
    classes: mapAtcToClasses(ingredient.atcCodes),
    indications: extractIndications(label),
    contraindications: extractContraindications(label),
    adverseEffects: extractAdverseReactions(label),
    monitoring: extractMonitoring(label),
    interactions: [], // curated separately
    pk: estimatePk(ingredient, label),
    dosing: extractDosing(label),
    fidelityTier: decideTier(ingredient),
    sourceRefs: ['RxNorm', 'openFDA']
  };

  records.push(record);
}

writeJson('data/medications.json', records);
```

### 2.5 Tiering and “reduced fidelity” messaging

When a learner selects a Tier C medication, show a small badge:

> **Reduced-fidelity simulation.** This medication has registry-level dosing, contraindications, and major interactions, but its symptom-response and adverse-effect timelines are class-level estimates. Use it to learn the drug’s role, not precise titration kinetics.

This is much better than silently pretending all drugs are equally modeled.

---

## 3. Generating tens of thousands of unique patients

### 3.1 Separate “who the patient is” from “what is clinically true”

Generate two objects and combine them at the end:

```js
const patientProfile = {
  age: 34,
  sex: 'female',
  weightKg: 72,
  heightCm: 165,
  raceEthnicity: 'Black/African American',
  culture: '…',
  language: 'English',
  occupation: 'school bus driver',
  household: 'lives with partner and two children',
  insurance: 'Medicaid',
  healthLiteracy: 'moderate',
  substanceUse: 'none',
  renalStage: 'normal',
  hepaticStage: 'normal',
  pregnancy: false,
  pgx: { CYP2D6: 'normal', CYP2C19: 'intermediate', CYP3A4: 'normal', HLA_B_15_02: 'negative' },
  preferences: ['prefers fewer pills', 'worries about weight gain']
};

const clinicalProfile = {
  diagnoses: [
    { id: 'mdd', severity: 'moderate', specifiers: ['anxious_distress'] }
  ],
  symptoms: { phq9: 16, gad7: 12, sleep: 6, anhedonia: 8 },
  course: 'recurrent',
  currentEpisodeWeeks: 9,
  priorTrials: [
    { drug: 'sertraline', doseMg: 100, durationWeeks: 8, response: 'partial', adverseEffects: ['nausea'] }
  ],
  comorbidities: ['gad'],
  medical: ['hypothyroidism'],
  labs: { sodium: 139, creatinine: 0.9, a1c: 5.6, lipids: 'normal' },
  risk: { si: 'passive', plan: false, historyAttempts: 0 },
  treatmentPreferences: ['avoid weight gain', 'prefers generic']
};
```

This separation lets you recombine a patient identity with different clinical truths without regenerating everything.

### 3.2 The combinatorial yield

A rough generative product:

```
N = diagnoses × severity levels × course patterns × comorbidity sets ×
    demographic profiles × PGx profiles × adherence profiles ×
    prior-treatment patterns × care settings × formulation/dose variants
```

Example:

```
80 diagnoses
× 6 severity levels
× 5 course patterns
× 15 comorbidity sets
× 60 demographic/cultural profiles
× 5 PGx profiles
× 4 adherence profiles
× 8 prior-treatment patterns
× 6 settings
≈ 1.7 billion raw combinations
```

Constraint filtering, deduplication, and coverage balancing reduce this to a high-quality set of tens of thousands of **distinct structural cases**.

### 3.3 Deterministic seeds

Never store every case as full text. Store a **seed** and regenerate the case deterministically.

```js
// js/generator.js
export function mulberry32(seed) {
  let a = seed >>> 0;
  return function random() {
    a |= 0;
    a = (a + 0x6D2B79F5) | 0;
    let t = Math.imul(a ^ (a >>> 15), 1 | a);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}

export function hashString(s) {
  let h = 2166136261;
  for (let i = 0; i < s.length; i++) {
    h ^= s.charCodeAt(i);
    h = Math.imul(h, 16777619);
  }
  return h >>> 0;
}

export function sample(array, rng) {
  return array[Math.floor(rng() * array.length)];
}

export function weightedSample(items, rng) {
  const total = items.reduce((sum, item) => sum + item.weight, 0);
  let r = rng() * total;
  for (const item of items) {
    r -= item.weight;
    if (r <= 0) return item.value;
  }
  return items[items.length - 1].value;
}
```

### 3.4 Case generator skeleton

```js
// js/generator.js
export function generateCase(seed) {
  const rng = mulberry32(seed);

  const patient = generatePatientProfile(rng);
  const clinical = generateClinicalProfile(rng, patient);
  const treatment = generateTreatmentOptions(rng, patient, clinical);
  const caseObj = {
    id: `case_${seed}`,
    seed,
    patient,
    clinical,
    treatment,
    signature: signature(patient, clinical),
    difficulty: computeDifficulty(patient, clinical, treatment)
  };

  return caseObj;
}

function generatePatientProfile(rng) {
  return {
    age: 18 + Math.floor(rng() * 70),
    sex: sample(['female', 'male', 'nonbinary'], rng),
    weightKg: 45 + Math.floor(rng() * 70),
    heightCm: 150 + Math.floor(rng() * 45),
    raceEthnicity: sample(RACE_POOL, rng),
    culture: sample(CULTURE_POOL, rng),
    occupation: sample(OCCUPATION_POOL, rng),
    household: sample(HOUSEHOLD_POOL, rng),
    insurance: sample(INSURANCE_POOL, rng),
    healthLiteracy: sample(['low', 'moderate', 'high'], rng),
    renalStage: weightedSample(RENAL_POOL, rng),
    hepaticStage: weightedSample(HEPATIC_POOL, rng),
    pregnancy: rng() < 0.08 ? true : false,
    pgx: generatePgx(rng),
    preferences: samplePreferences(rng)
  };
}

function generateClinicalProfile(rng, patient) {
  const diagnosisSet = chooseDiagnosisSet(rng, patient);
  const severity = weightedSample(SEVERITY_POOL, rng);
  const course = sample(COURSE_POOL, rng);

  return {
    diagnoses: diagnosisSet,
    severity,
    course,
    symptoms: generateSymptoms(rng, diagnosisSet, severity),
    comorbidities: chooseComorbidities(rng, diagnosisSet, patient),
    priorTrials: generatePriorTrials(rng, diagnosisSet),
    risk: generateRisk(rng, diagnosisSet, patient),
    labs: generateLabs(rng, patient),
    treatmentPreferences: patient.preferences
  };
}
```

### 3.5 Constraint engine

Constraints prevent impossible or low-quality cases.

```js
// js/constraints.js
export const HARD_CONSTRAINTS = [
  {
    id: 'no_pregnancy_teratogen_without_flag',
    severity: 'hard',
    predicate: (c) => {
      if (!c.patient.pregnancy) return true;
      const teratogens = ['valproate', 'carbamazepine', 'lamotrigine', 'lithium'];
      return !c.clinical.diagnoses.some(d =>
        c.treatment.correctMeds.some(m => teratogens.includes(m) && !m.pregnancyFlag)
      );
    },
    message: 'Pregnancy case must explicitly address teratogenic risk.'
  },
  {
    id: 'duration_rule',
    severity: 'hard',
    predicate: (c) => {
      const mdd = c.clinical.diagnoses.find(d => d.id === 'mdd');
      if (!mdd) return true;
      return c.clinical.currentEpisodeWeeks >= 2;
    },
    message: 'MDD diagnosis requires at least 2 weeks of symptoms.'
  },
  {
    id: 'no_absolute_contraindication_in_correct_answer',
    severity: 'hard',
    predicate: (c) => c.treatment.correctMeds.every(m => !m.absoluteContraindication),
    message: 'Correct treatment must not be absolutely contraindicated.'
  }
];

export function passesHardConstraints(caseObj) {
  return HARD_CONSTRAINTS.every(rule => rule.predicate(caseObj));
}
```

Soft constraints should trigger resampling or a penalty:

- No demographic–diagnosis correlation above a threshold.
- At least two plausible treatment options.
- At least one suboptimal but reasonable option.
- At least one red herring that resolves on questioning.
- Not all DSM criteria visible in the first paragraph.
- No pathognomonic cue word in the narrative.
- Required monitoring is achievable within the simulation window.

### 3.6 Deduplication signature

Do not deduplicate on narrative text. Deduplicate on **structural signature**.

```js
export function signature(patient, clinical) {
  const payload = {
    diagnoses: clinical.diagnoses.map(d => d.id).sort(),
    severity: clinical.severity,
    course: clinical.course,
    comorbidities: clinical.comorbidities.map(c => c.id).sort(),
    pgx: patient.pgx,
    renalStage: patient.renalStage,
    hepaticStage: patient.hepaticStage,
    pregnancy: patient.pregnancy,
    ageBand: Math.floor(patient.age / 10),
    setting: clinical.setting
  };

  return hashString(JSON.stringify(payload)).toString(16);
}
```

Keep a `Set<signature>` during batch generation. If the signature exists, resample. Cap duplicates per diagnosis family.

### 3.7 Coverage matrix

A generator without coverage tracking produces thousands of the same case. Maintain a matrix keyed by:

```
medication class × diagnosis × severity × comorbidity × age band ×
pregnancy × renal/hepatic stage × PGx profile × difficulty band
```

Use it to target generation at gaps.

```js
const coverage = new Map();

function coverageKey(c) {
  return [
    c.clinical.diagnoses[0].id,
    c.clinical.severity,
    c.clinical.comorbidities.map(x => x.id).sort().join('+') || 'none',
    c.patient.age < 18 ? 'child' : c.patient.age < 65 ? 'adult' : 'geriatric',
    c.patient.pregnancy ? 'pregnant' : 'not_pregnant',
    c.patient.renalStage,
    c.patient.hepaticStage,
    c.difficultyBand
  ].join('|');
}

function recordCoverage(c) {
  const key = coverageKey(c);
  coverage.set(key, (coverage.get(key) || 0) + 1);
}
```

### 3.8 Batch generation at build time

Generate a case index at build time, store only seeds and signatures, and hydrate at runtime.

```js
// scripts/generate-cases.mjs
import { generateCase } from '../js/generator.js';
import { passesHardConstraints } from '../js/constraints.js';

const seen = new Set();
const cases = [];

for (let i = 0; i < 200000; i++) {
  const seed = crypto.randomUUID();
  const c = generateCase(hashString(seed));

  if (!passesHardConstraints(c)) continue;
  if (seen.has(c.signature)) continue;

  seen.add(c.signature);
  cases.push({
    id: c.id,
    seed: c.seed,
    signature: c.signature,
    difficulty: c.difficulty,
    primaryDiagnosis: c.clinical.diagnoses[0].id,
    class: c.clinical.diagnoses[0].class
  });
}

writeJson('data/case-index.json', cases);
```

At runtime:

```js
const indexEntry = app.caseIndex[Math.floor(Math.random() * app.caseIndex.length)];
const caseObj = generateCase(indexEntry.seed);
```

This gives you **tens of thousands of unique structural cases** without shipping tens of thousands of full text files.

### 3.9 Quality gates before a case is served

Every generated case must pass:

1. **Schema validation** — all required fields present.
2. **Diagnosis validity** — criteria are satisfiable; duration and onset rules pass.
3. **Treatment validity** — at least one correct option, at least one plausible alternative, no absolute contraindication in the correct answer.
4. **Interaction sanity** — not every regimen is impossible; at least one manageable regimen exists.
5. **Monitoring feasibility** — required labs can be ordered within the simulated time window.
6. **Cue-leakage lint** — no diagnostic label or verbatim criterion stem in patient-facing text.
7. **Demographic audit** — no strong correlation between a demographic variable and diagnosis across the batch.
8. **Dedup** — signature not already present.
9. **Clinician sample review** — 1–5% random sample plus all new templates.

### 3.10 Clinician review queue

Build a simple review UI:

- Approve case
- Edit text
- Reject case and tag reason
- Flag medication data as outdated
- Flag interaction as wrong
- Flag scoring as too harsh or too lenient

Track approval rates per template. If a template’s approval rate falls below threshold, stop serving it and route it for revision.

---

## 4. The clinical simulation engine

### 4.1 Simulation state

```js
const simulationState = {
  day: 0,
  patient: caseObj.patient,
  clinical: caseObj.clinical,
  medications: [
    {
      drugId: 'sertraline',
      productId: 'sertraline_oral_tablet',
      doseMg: 50,
      frequency: 'qd',
      intervalDays: 1,
      startDay: 0,
      endDay: null,
      adherence: 0.85,
      concentration: 0,
      active: true
    }
  ],
  symptoms: { phq9: 16, gad7: 12, sleep: 6, anhedonia: 8 },
  vitals: { weightKg: 72, bmi: 26.5, bp: '128/82', hr: 78 },
  labs: { sodium: 139, creatinine: 0.9, a1c: 5.6, lipids: 'normal', prolactin: null, lithium: null, valproate: null },
  adverseEffects: [],
  risk: { si: 'passive', plan: false, attempts: 0 },
  interactions: [],
  events: [],
  monitoringDue: []
};
```

### 4.2 Pharmacokinetics: a simple one-compartment model

For educational simulation, a one-compartment model with first-order elimination is enough for most oral drugs. Use exact superposition if you want smoother oral absorption.

```js
// js/pkpd.js
export function keFromHalfLife(halfLifeHours) {
  return Math.LN2 / (halfLifeHours / 24); // per day
}

export function steadyStateConcentration(med, drug) {
  const ke = keFromHalfLife(drug.pk.halfLifeHours);
  const dose = med.doseMg * (med.adherence ? 1 : 0);
  const F = drug.pk.bioavailability ?? 0.7;
  const Vd = (drug.pk.vdLPerKg ?? 1) * med.patientWeightKg;
  return (F * dose) / (Vd * ke * med.intervalDays);
}

export function updateConcentration(med, drug, dtDays) {
  const ke = keFromHalfLife(drug.pk.halfLifeHours);
  const css = steadyStateConcentration(med, drug);
  const fraction = 1 - Math.exp(-ke * dtDays);
  med.concentration = med.concentration + (css - med.concentration) * fraction;
  return med.concentration;
}
```

For drugs with active metabolites, either model the metabolite as a second compartment or use an “effective concentration” multiplier.

### 4.3 Pharmacodynamics: concentration to effect

```js
export function effectFromConcentration(conc, emax, ec50) {
  if (conc <= 0) return 0;
  return (emax * conc) / (ec50 + conc);
}
```

For symptom improvement:

```js
export function updateSymptoms(state, med, drug, dtDays) {
  const effect = effectFromConcentration(
    med.concentration,
    drug.pd.responseEmax,
    drug.pd.ec50NgMl
  );

  const onset = drug.pd.clinicalOnsetDays;
  const day = state.day;

  // Delay clinical onset
  const onsetFactor = day < onset[0] ? 0.1 : day < onset[1] ? 0.6 : 1.0;
  const improvement = effect * onsetFactor * dtDays * 0.15;

  state.symptoms.phq9 = clamp(state.symptoms.phq9 - improvement * 10 + noise(), 0, 27);
  state.symptoms.gad7 = clamp(state.symptoms.gad7 - improvement * 8 + noise(), 0, 21);
}
```

This is intentionally coarse. It teaches **time course and dose–response**, not exact psychiatry.

### 4.4 Adverse-effect model

Use a hazard model with drug-specific rates and risk factors.

```js
export function updateAdverseEffects(state, med, drug, dtDays) {
  for (const ae of drug.adverseEffects) {
    if (!ae.common && !ae.serious) continue;

    let hazard = ae.baseHazardPerDay ?? 0.01;
    if (ae.doseRelated) hazard *= med.doseMg / drug.dosing.adult.targetMg[0];
    if (ae.riskFactors?.includes('older_age') && state.patient.age >= 65) hazard *= 2;
    if (ae.riskFactors?.includes('renal_impairment') && state.patient.renalStage !== 'normal') hazard *= 1.5;

    const probability = 1 - Math.exp(-hazard * dtDays);
    if (Math.random() < probability) {
      state.adverseEffects.push({
        id: ae.id,
        drugId: drug.id,
        day: state.day,
        severity: ae.serious ? 'serious' : 'common'
      });
    }
  }
}
```

### 4.5 Interaction engine

Interactions should do three things:

1. **Alert** the learner before the order is signed.
2. **Alter the simulation** if the learner overrides.
3. **Require a management plan** for major interactions.

```js
// js/interactions.js
export const INTERACTION_RULES = [
  {
    id: 'ssri_maoi',
    a: { class: 'ssri' },
    b: { class: 'maoi' },
    severity: 'contraindicated',
    mechanism: 'serotonergic',
    effect: 'serotonin syndrome',
    management: 'Do not combine. Separate by at least 14 days, longer for fluoxetine.'
  },
  {
    id: 'ssri_nsaid',
    a: { class: 'ssri' },
    b: { class: 'nsaid' },
    severity: 'moderate',
    mechanism: 'platelet serotonin depletion plus COX inhibition',
    effect: 'bleeding risk',
    management: 'Use lowest effective NSAID dose; monitor for bleeding; consider gastroprotection.'
  },
  {
    id: 'lithium_nsaid',
    a: { id: 'lithium' },
    b: { class: 'nsaid' },
    severity: 'major',
    mechanism: 'reduced renal lithium clearance',
    effect: 'lithium toxicity',
    management: 'Avoid NSAIDs if possible; if used, reduce lithium dose and monitor level within 5–7 days.'
  },
  {
    id: 'clozapine_strong_cyp1a2_inhibitor',
    a: { id: 'clozapine' },
    b: { class: 'cyp1a2_inhibitor' },
    severity: 'major',
    mechanism: 'CYP1A2 inhibition',
    effect: 'clozapine toxicity, seizure, agranulocytosis risk',
    management: 'Reduce clozapine dose; monitor level and ANC.'
  }
];

export function checkInteractions(meds, registry) {
  const alerts = [];

  for (let i = 0; i < meds.length; i++) {
    for (let j = i + 1; j < meds.length; j++) {
      const a = registry[meds[i].drugId];
      const b = registry[meds[j].drugId];

      for (const rule of INTERACTION_RULES) {
        if (matches(rule.a, a) && matches(rule.b, b)) {
          alerts.push({
            ruleId: rule.id,
            severity: rule.severity,
            drugs: [a.id, b.id],
            mechanism: rule.mechanism,
            effect: rule.effect,
            management: rule.management
          });
        }
      }
    }
  }

  return alerts;
}

function matches(pattern, drug) {
  if (pattern.id) return drug.id === pattern.id;
  if (pattern.class) return drug.classes.includes(pattern.class);
  return false;
}
```

### 4.6 Applying interactions to the simulation

If the learner overrides a major interaction, increase concentration or hazard.

```js
export function applyInteractionEffects(state, alerts, registry) {
  for (const alert of alerts) {
    if (alert.severity !== 'major' && alert.severity !== 'contraindicated') continue;

    const victim = state.medications.find(m => alert.drugs.includes(m.drugId));
    if (!victim) continue;

    if (alert.mechanism.includes('CYP') && alert.effect.includes('toxicity')) {
      victim.concentration *= 1.8;
      state.events.push({
        day: state.day,
        type: 'interaction_toxicity_risk',
        message: `${alert.drugs.join(' + ')} may raise ${victim.drugId} exposure.`
      });
    }

    if (alert.effect.includes('serotonin syndrome')) {
      state.risk.serotoninSyndrome = true;
    }
  }
}
```

### 4.7 Labs, vitals, and monitoring

Monitoring is not cosmetic. It should drive safety and scoring.

```js
// js/monitoring.js
export const MONITORING_RULES = [
  {
    id: 'lithium_level',
    drugId: 'lithium',
    item: 'lithium_level',
    baselineDays: 0,
    followUpDays: [5, 30, 90],
    targetRange: [0.6, 1.2],
    note: 'Check 5–7 days after initiation or dose change, then every 3–6 months.'
  },
  {
    id: 'clozapine_anc',
    drugId: 'clozapine',
    item: 'anc',
    baselineDays: 0,
    followUpDays: [7, 14, 28, 60, 90],
    note: 'REMS-like monitoring; do not refill without ANC.'
  },
  {
    id: 'metabolic_panel',
    drugClass: 'second_generation_antipsychotic',
    item: 'weight_bmi_glucose_lipids',
    baselineDays: 0,
    followUpDays: [30, 90, 180],
    note: 'Baseline and periodic metabolic monitoring.'
  }
];

export function dueMonitoring(state, day) {
  const due = [];

  for (const med of state.medications) {
    const drug = registry[med.drugId];
    for (const rule of MONITORING_RULES) {
      if (rule.drugId && rule.drugId !== drug.id) continue;
      if (rule.drugClass && !drug.classes.includes(rule.drugClass)) continue;

      if (rule.followUpDays.some(d => day >= med.startDay + d)) {
        if (!state.monitoringDone?.[`${rule.id}_${med.drugId}`]) {
          due.push(rule);
        }
      }
    }
  }

  return due;
}
```

### 4.8 Adherence model

Adherence should be a latent Markov process influenced by side effects, cost, health literacy, and regimen complexity.

```js
export function updateAdherence(med, patient, sideEffects) {
  let pAdherent = 0.9;

  if (sideEffects.length > 2) pAdherent -= 0.1;
  if (patient.insurance === 'none') pAdherent -= 0.15;
  if (patient.healthLiteracy === 'low') pAdherent -= 0.05;
  if (med.frequency === 'bid' || med.frequency === 'tid') pAdherent -= 0.05;

  med.adherence = Math.random() < pAdherent;
}
```

### 4.9 Risk engine

Every case should include suicide risk, self-harm risk, and relevant safety checks.

```js
export function updateRisk(state) {
  const earlyTreatment = state.day < 28 && state.medications.some(m =>
    registry[m.drugId].classes.includes('antidepressant')
  );

  if (earlyTreatment && state.patient.age < 25) {
    state.risk.siWorsening = Math.random() < 0.05;
  }

  if (state.risk.si === 'active' && state.risk.plan) {
    state.events.push({
      day: state.day,
      type: 'safety_alert',
      message: 'Active suicidal ideation with plan requires immediate safety planning.'
    });
  }
}
```

### 4.10 The day-advance loop

```js
// js/simulator.js
export function advanceDays(state, days) {
  const events = [];

  for (let i = 0; i < days; i++) {
    state.day += 1;

    for (const med of state.medications) {
      const drug = registry[med.drugId];
      if (!med.active) continue;

      updateConcentration(med, drug, 1);
      updateSymptoms(state, med, drug, 1);
      updateAdverseEffects(state, med, drug, 1);
    }

    const alerts = checkInteractions(state.medications, registry);
    applyInteractionEffects(state, alerts, registry);
    updateRisk(state);
    updateLabs(state);

    const due = dueMonitoring(state, state.day);
    if (due.length) events.push({ day: state.day, type: 'monitoring_due', items: due });

    events.push(...state.events.filter(e => e.day === state.day));
  }

  return { state, events };
}
```

---

## 5. The prescribing interface in HTML

### 5.1 Workflow

The learner should follow a realistic but compressed workflow:

1. **Review the chart** — history, MSE, risk, labs, prior trials.
2. **Form a diagnosis** — optional, but scored if included.
3. **Open “New medication order.”**
4. **Search the registry** by generic name, class, or indication.
5. **Choose formulation, dose, frequency, and titration.**
6. **Enter a rationale** — indication, target symptom, expected timeline.
7. **Run interaction and contraindication checks.**
8. **Select monitoring** — labs, vitals, rating scales, follow-up interval.
9. **Sign the order** — educational simulation only.
10. **Advance time to follow-up.**
11. **Review response, adverse effects, labs, and adherence.**
12. **Adjust, continue, switch, or deprescribe.**

### 5.2 Prescribe modal HTML

```html
<section id="prescribe-panel" class="panel">
  <h2>New medication order</h2>

  <label for="med-search">Medication</label>
  <input id="med-search" list="med-list" placeholder="Generic name or class" autocomplete="off">
  <datalist id="med-list"></datalist>

  <label for="formulation">Formulation</label>
  <select id="formulation"></select>

  <label for="dose">Dose</label>
  <input id="dose" type="number" min="0" step="0.5">
  <span id="dose-unit">mg</span>

  <label for="frequency">Frequency</label>
  <select id="frequency">
    <option value="qd">once daily</option>
    <option value="bid">twice daily</option>
    <option value="tid">three times daily</option>
    <option value="qhs">at bedtime</option>
    <option value="weekly">weekly</option>
    <option value="monthly">monthly</option>
    <option value="quarterly">every 3 months</option>
  </select>

  <label for="titration">Titration plan</label>
  <textarea id="titration" rows="3" placeholder="e.g., start 25 mg × 7 days, then 50 mg"></textarea>

  <label for="rationale">Rationale</label>
  <textarea id="rationale" rows="3" placeholder="Indication, target symptom, expected timeline"></textarea>

  <label for="monitoring">Monitoring plan</label>
  <textarea id="monitoring" rows="3" placeholder="Labs, vitals, rating scales, follow-up interval"></textarea>

  <button id="check-order" type="button">Check interactions and contraindications</button>
  <div id="interaction-results" aria-live="polite"></div>

  <button id="sign-order" type="button" disabled>Sign order (simulation)</button>
</section>
```

### 5.3 Binding the registry to the form

```js
// js/ui.js — simplified
function populateMedList(registry, datalist) {
  const options = Object.values(registry).map(drug => {
    const option = document.createElement('option');
    option.value = drug.id;
    option.label = `${drug.id} — ${drug.classes.join(', ')}`;
    return option;
  });
  datalist.replaceChildren(...options);
}

function onMedSelected(drugId, registry, formulationSelect, doseInput, doseUnit) {
  const drug = registry[drugId];
  formulationSelect.replaceChildren(
    ...drug.formulations.map(f => {
      const opt = document.createElement('option');
      opt.value = f.id;
      opt.textContent = `${f.route} ${f.release} — ${f.strengthsMg?.join('/') ?? f.strengthsMgPerMl} ${f.unit}`;
      return opt;
    })
  );

  doseInput.min = Math.min(...drug.formulations[0].strengthsMg || [0]);
  doseInput.max = drug.dosing.adult.maxMg;
  doseUnit.textContent = drug.formulations[0].unit;
}
```

### 5.4 Order validation

```js
function validateOrder(order, patient, registry) {
  const errors = [];
  const drug = registry[order.drugId];

  if (order.doseMg > drug.dosing.adult.maxMg) {
    errors.push(`Dose exceeds maximum for ${drug.id}.`);
  }

  if (order.doseMg < drug.dosing.adult.startMg && order.isNewStart) {
    errors.push(`Dose is below recommended starting dose for ${drug.id}.`);
  }

  if (patient.pregnancy && drug.pregnancy?.avoidInPregnancy) {
    errors.push(`Pregnancy: ${drug.id} requires explicit risk-benefit documentation.`);
  }

  return errors;
}
```

### 5.5 Interaction alert UI

```js
function renderInteractionAlerts(alerts) {
  const container = document.getElementById('interaction-results');
  container.replaceChildren();

  for (const alert of alerts) {
    const div = document.createElement('div');
    div.className = `alert alert-${alert.severity}`;
    div.innerHTML = `
      <strong>${alert.severity.toUpperCase()}: ${alert.drugs.join(' + ')}</strong>
      <p>${alert.effect}</p>
      <p><em>Management:</em> ${alert.management}</p>
    `;
    container.appendChild(div);
  }

  const signButton = document.getElementById('sign-order');
  signButton.disabled = alerts.some(a => a.severity === 'contraindicated');
}
```

For major but not contraindicated interactions, allow override only if the learner enters a management plan.

### 5.6 Follow-up screen

After signing an order:

```html
<section id="follow-up-panel">
  <h2>Day <span id="sim-day">0</span></h2>
  <div id="symptom-summary"></div>
  <div id="adverse-effects"></div>
  <div id="lab-summary"></div>
  <div id="adherence-summary"></div>

  <button id="advance-7">Advance 7 days</button>
  <button id="advance-14">Advance 14 days</button>
  <button id="advance-30">Advance 30 days</button>
  <button id="order-labs">Order labs / vitals</button>
  <button id="adjust-med">Adjust medication</button>
  <button id="deprescribe">Deprescribe / taper</button>
</section>
```

### 5.7 Patient education checklist

Before signing, require the learner to check or document:

- Purpose and expected time to benefit
- Common adverse effects
- Serious warning signs
- Adherence and what to do about missed doses
- Interaction precautions
- Pregnancy/lactation considerations
- Driving/sedation precautions
- Discontinuation symptoms and taper
- Cost and access

This can be a simple checklist scored in the debrief.

---

## 6. Scoring and debrief

### 6.1 Rubric

| Dimension | Weight | What is scored |
|---|---:|---|
| Medication choice | 20% | Correct diagnosis, first-line vs acceptable alternative, avoidance of contraindicated drugs |
| Dose and titration | 15% | Starting dose, target dose, titration speed, max dose, formulation |
| Monitoring | 15% | Baseline and follow-up labs, vitals, rating scales, safety checks |
| Interaction management | 10% | Alerts identified, management plan documented, dangerous combos avoided |
| Safety | 15% | Suicide risk, falls, pregnancy, renal/hepatic, older adults, substance use |
| Adherence and education | 10% | Patient education, cost, regimen simplification, adherence support |
| Follow-up and adjustment | 10% | Appropriate follow-up interval, response assessment, side-effect management |
| Deprescribing | 5% | Taper when stopping; avoid abrupt discontinuation |

### 6.2 Process feedback, not just label feedback

The debrief should show:

- What the learner prescribed.
- What was correct.
- What was omitted.
- Which criteria or medication facts were missed.
- What a model regimen would have looked like.
- What would have changed the answer.
- Which error pattern was displayed.

```js
const debrief = {
  medicationChoice: 'Appropriate first-line SSRI.',
  dose: 'Starting dose was appropriate; titration was slower than recommended.',
  monitoring: 'Missed baseline sodium and 2-week follow-up for an older adult.',
  interactions: 'No major interactions detected.',
  safety: 'Suicide risk reassessment was not documented.',
  errorPatterns: ['omission_of_monitoring', 'premature_closure'],
  modelAnswer: {
    drug: 'sertraline',
    startMg: 25,
    targetMg: 50,
    monitoring: ['suicidality at week 1 and 2', 'sodium at week 2 if risk factors'],
    followUpDays: 14
  }
};
```

### 6.3 Counterfactual debrief

This is a high-value feature. Run the alternative regimen in a worker and show:

> If you had chosen escitalopram 10 mg instead, the simulated PHQ-9 at day 28 would have been 9 instead of 13, with less nausea but similar sexual adverse effects.

This teaches **relative trade-offs**, not just “right/wrong.”

---

## 7. Content pipeline and authoring tools

### 7.1 Registry editor

Build a small internal editor with:

- Search by drug, class, indication
- Edit dosing, titration, contraindications, monitoring
- Add interaction rules
- Preview generated cases
- “Run 20 sample patients” button
- “Mark as reviewed” with reviewer name and date

### 7.2 Interaction rule authoring

Use a declarative rule format so pharmacists can review it without reading code.

```json
{
  "id": "ssri_tramadol",
  "a": {"class": "ssri"},
  "b": {"id": "tramadol"},
  "severity": "major",
  "mechanism": "serotonergic",
  "effect": "serotonin syndrome",
  "management": "Avoid if possible; if used, monitor for agitation, tremor, clonus, hyperthermia.",
  "source": "FDA label + pharmacist review"
}
```

### 7.3 Monitoring rule authoring

```json
{
  "id": "lithium_monitoring",
  "drugId": "lithium",
  "baseline": ["renal_function", "thyroid_function", "pregnancy_test", "ecg_if_risk"],
  "followUp": [
    {"day": 5, "items": ["lithium_level", "renal_function"]},
    {"day": 30, "items": ["lithium_level", "thyroid_function"]},
    {"day": 90, "items": ["lithium_level", "renal_function", "thyroid_function"]}
  ],
  "toxicitySymptoms": ["coarse_tremor", "vomiting", "diarrhea", "confusion", "ataxia"]
}
```

### 7.4 Text generation that avoids cue leakage

Patient-facing narratives should use lay language. Keep clinical phrasing in hidden truth objects.

```js
const layPhrasings = {
  anhedonia: [
    'I don’t enjoy the things I used to enjoy.',
    'Everything feels flat.',
    'I can’t be bothered to do anything, even things I liked.'
  ],
  psychomotor_retardation: [
    'My family says I’ve slowed down.',
    'It takes me forever to do simple things.',
    'I feel like I’m moving through mud.'
  ],
  suicidal_ideation: [
    'Sometimes I think it would be easier not to wake up.',
    'I’ve had thoughts that I shouldn’t be here.',
    'I don’t want to die, but I wouldn’t mind if something happened.'
  ]
};
```

### 7.5 Lint patient-facing text

Before serving a case, run a linter that flags:

- Diagnostic labels
- Verbatim DSM criterion stems
- “Patient reports anhedonia” style constructions
- High-salience keyword collisions with the diagnosis name
- Stereotyped demographic–diagnosis pairings

---

## 8. Validation and QA

### 8.1 Golden cases

Maintain ~200 hand-reviewed cases with known correct answers. Run them on every code or registry change.

### 8.2 Property-based tests

Test invariants:

- If the patient has a seizure disorder, bupropion must be flagged.
- If MAOI and SSRI are combined, the interaction must be contraindicated.
- If lithium and an NSAID are combined, a major interaction must appear.
- If clozapine is prescribed, ANC monitoring must be due.
- If carbamazepine is started in a patient from a high-risk HLA-B*15:02 population, the PGx flag must appear.
- If the patient is pregnant and valproate is selected, a teratogenicity warning must appear.

### 8.3 Batch audit

After generating a batch:

- Report demographic–diagnosis correlations.
- Report medication–diagnosis coverage.
- Report difficulty distribution.
- Report duplicate signature rate.
- Report missing monitoring rules.
- Report medications with zero generated cases.

### 8.4 Clinician review

No medication template should go live without review by a psychiatrist and a pharmacist. Review:

- Dosing ranges
- Titration
- Contraindications
- Interactions
- Monitoring
- Pregnancy/lactation
- Pediatric and geriatric use
- Scoring rubric

---

## 9. Privacy, legal, and ethical requirements

1. **Educational disclaimer in the UI and every debrief.**
2. **Synthetic patients only.** Do not allow real patient data entry. If a learner enters real data, do not store it.
3. **No PHI in logs or analytics.**
4. **No real prescribing.** The “Sign order” button must say “simulation only.”
5. **Copyright.** Do not reproduce DSM-5-TR criteria verbatim without permission. Use original summaries and attribute the classification.
6. **Medication data freshness.** Store `lastReviewed` and `sourceRefs`; show a warning if a medication record is older than a configured interval.
7. **Non-stigmatizing language.** Person-first language; no diagnostic labels as insults; cultural formulation required.
8. **Safety content review.** Suicide, self-harm, pregnancy, child safety, and elder abuse content require separate review.
9. **Accessibility.** Keyboard navigation, screen-reader labels, color-blind-safe alerts, no time pressure by default.

---

## 10. Suggested build order

1. **Registry schema + 30 core medications.**
2. **One diagnosis family end-to-end** — e.g., MDD with SSRI/SNRI/bupropion/mirtazapine.
3. **PK/PD simulator + day-advance loop.**
4. **Prescribing UI + interaction alerts.**
5. **Monitoring rules + follow-up screen.**
6. **Scoring rubric + debrief.**
7. **Generator + constraint engine + signature dedup.**
8. **Batch generation of 10,000 cases + coverage report.**
9. **Expand registry to all classes and Tier B/C.**
10. **PGx, pregnancy, renal/hepatic, older-adult modules.**
11. **Counterfactual debrief + adaptive sequencing.**
12. **Clinician review queue + authoring tools.**
13. **Classroom mode + analytics dashboards.**
14. **Accessibility and security audit.**

---

## Appendix A — Minimal medication registry for a first playable

If you want a first playable quickly, implement these 25 well:

**Antidepressants:** sertraline, escitalopram, fluoxetine, venlafaxine, duloxetine, bupropion, mirtazapine, trazodone.
**Antipsychotics:** risperidone, olanzapine, quetiapine, aripiprazole, haloperidol, clozapine.
**Mood stabilizers:** lithium, valproate, lamotrigine, carbamazepine.
**Anxiolytics/hypnotics:** lorazepam, alprazolam, buspirone, zolpidem.
**Stimulants/ADHD:** methylphenidate, lisdexamfetamine, atomoxetine.
**SUD:** buprenorphine/naloxone, naltrexone, acamprosate.
**Other:** donepezil, memantine, valbenazine.

Then expand outward by class.

## Appendix B — Core JSON schemas

### B.1 Medication record

```json
{
  "id": "string",
  "rxnormIngredient": "string",
  "classes": ["string"],
  "fidelityTier": "A|B|C",
  "indications": [{"id": "string", "evidence": "fda|off_label"}],
  "formulations": [{"id": "string", "route": "string", "release": "string", "strengths": [0]}],
  "dosing": {"adult": {}, "geriatric": {}, "pediatric": {}},
  "pk": {"halfLifeHours": 0, "bioavailability": 0, "vdLPerKg": 0, "metabolism": {}},
  "pd": {"primaryMechanism": "string", "responseEmax": 0, "ec50NgMl": 0, "clinicalOnsetDays": [0, 0]},
  "adverseEffects": [{"id": "string", "serious": false, "riskFactors": ["string"]}],
  "monitoring": [{"item": "string", "baseline": true, "followUpDays": [0]}],
  "contraindications": [{"condition": "string", "severity": "absolute|relative"}],
  "interactions": [{"with": "string", "severity": "string", "management": "string"}],
  "pregnancy": {"riskSummary": "string"},
  "pgx": {},
  "sourceRefs": ["string"]
}
```

### B.2 Simulation state

```json
{
  "day": 0,
  "patient": {},
  "clinical": {},
  "medications": [{"drugId": "string", "doseMg": 0, "frequency": "string", "adherence": 0, "concentration": 0}],
  "symptoms": {},
  "vitals": {},
  "labs": {},
  "adverseEffects": [],
  "risk": {},
  "interactions": [],
  "events": []
}
```

## Appendix C — Reference links and data sources

- RxNorm: https://www.nlm.nih.gov/research/umls/rxnorm/
- RxClass: https://rxnav.nlm.nih.gov/RxClassAPIs.html
- openFDA drug label API: https://open.fda.gov/apis/drug/label/
- DailyMed: https://dailymed.nlm.nih.gov/dailymed/
- WHO ATC: https://www.whocc.no/atc_ddd_index/
- FDA REMS information: https://www.fda.gov/drugs/drug-safety-and-availability/risk-evaluation-and-mitigation-strategies-rems
- APA Practice Guidelines: https://www.psychiatry.org/psychiatrists/practice/clinical-practice-guidelines
- NICE guidance: https://www.nice.org.uk/guidance
- Maudsley Prescribing Guidelines and Stahl’s Prescriber’s Guide are useful curated references, but verify editions and licensing.

---

## Final implementation note

The most important design decision is **not** to build “a medication database with a quiz on top.” Build a **stateful simulation** where:

- The patient has a hidden clinical truth.
- The learner’s orders change that truth over simulated time.
- Adverse effects, labs, adherence, interactions, and risk are consequences, not decorative feedback.
- The debrief explains **why** the regimen was appropriate or not, and what would have changed the outcome.

And the most important content decision is **not** to model every drug at the same fidelity. Use Tier A for the drugs learners must master, Tier B for broad class coverage, and Tier C for registry completeness with explicit “reduced fidelity” labels. That is how you get **complete medication coverage** without building an unmaintainable clinical simulator.