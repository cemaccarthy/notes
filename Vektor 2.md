# Vektor — Advanced Feature Spec — DSM-5-TR Diagnostic Learning Game

## 0. Data model (build this first)

- **DiagnosisTemplate**: id, dsm_version, code, label, criteria[] (id, text_summary, required, duration_rule, exclusion_refs[]), specifiers[], severity_rule, onset_rule, course_rule, min_evidence, common_differentials[], must_not_miss, cultural_notes, reviewer_id, last_reviewed.
- **EvidenceAtom**: id, diagnosis_id, criterion_id, valence (supports/against/neutral), lay_phrasings[], clinical_phrasings[], askable_via (question_tag), base_rate, salience, contradiction_tags[].
- **QuestionTag** taxonomy: history, mse, risk, substance, medical, family, social, functioning, timeline, culture, collateral.
- **PatientProfile** (non-clinical): demographics, occupation, household, culture/identity, language, insurance/setting, health literacy, temperament, baseline functioning.
- **ClinicalProfile**: diagnosis set, criteria satisfaction map, course, severity, specifiers, comorbidity, mimics, red herrings.
- **Case = PatientProfile × ClinicalProfile + seed**. Keep these separable so you can recombine without regenerating truth.
- Store all of the above as versioned JSON/YAML in git; nothing hardcoded in code.

## 1. Generating tens of thousands of unique cases

- **Combinatorial product, not hand-authoring.** Rough yield: 120 diagnoses × ~8 evidence variants per criterion × 6–12 phrasings × 40 patient profiles × 5 severity × 6 settings × 4 course patterns × 3 comorbidity options ⇒ 10^6+ raw combinations. Constraint filtering and dedup bring this to a large, high-quality set.
- **Template grammar for vignettes.** Sentence slots: `[onset_clause] [symptom_clause_1..n] [duration_clause] [impairment_clause] [context_clause] [protective_or_risk_clause]`. Each slot pulls from weighted pools, then a post-processor enforces narrative flow.
- **Three generation modes:**
  1. **Sampled** — random draw under constraints (breadth).
  2. **Targeted** — request a specific criterion pattern, e.g. "MDD, 4/9 symptoms, mixed features, 3 weeks" (curriculum coverage).
  3. **Adversarial** — near-miss pairs auto-generated from `common_differentials` (e.g. PTSD vs adjustment disorder with only 2 discriminating atoms flipped).
- **Seeded RNG + stored seed** for every case; regenerating the seed must reproduce the exact case.
- **Layered randomization order**: diagnosis set → criteria truth → course/timeline → comorbidity → red herrings → patient profile → phrasing → question-gating → difficulty. Randomize in this order so constraints stay checkable.
- **Profile pools must be large and boring.** 60+ occupations, 40+ household structures, 25+ cultural identities with non-pathologizing notes, 20+ settings (ED, primary care, telepsych, inpatient, school, court-referred). Boring variety is what kills shortcut learning.
- **Anti-repetition at session level.** Track recently seen diagnoses, demographics, and phrasing variants; resample if a session would repeat a template signature or a demographic combination.

## 2. Constraint engine

- Hard constraints (reject case): required criteria unsatisfiable, contradictory atoms, duration < DSM minimum, exclusion criteria triggered, onset impossible for age, specifier incompatible with criteria, substance/medical mimic not ruled out when template demands it, missing required risk assessment.
- Soft constraints (penalize/resample): demographic–diagnosis stereotype correlation above threshold, all criteria obvious in the first paragraph, zero red herrings, differentials indistinguishable, phrasing repeats within case.
- Implement as a rule list with declarative predicates, not scattered `if`s: `{id, severity: hard|soft, predicate: (case) => bool, message}`. Makes audit and clinician review tractable.
- **Satisfiability check** = run a small solver/backtracker: can the criteria map be satisfied by drawing one atom per required criterion without contradiction? If no, discard before rendering.
- **Difficulty is a computed property**, not a template field: number of discriminating atoms, number of plausible differentials, presence of red herrings, lay-language obfuscation, number of required questions, comorbidity count, absence of pathognomonic cues.
- **Gold-standard answer object** generated alongside the case: criteria met/not met/insufficient, evidence links, differential ranking, required questions, red flags. The scorer reads only this.

## 3. Lay-language symptom grammar (anti-cue-matching)

- For each EvidenceAtom store `clinical_phrasing` (never shown) and 3–8 `lay_phrasing` variants.
- Apply transformations: negation, minimization ("it's fine, I'm just tired"), external attribution ("work is just stressful"), somatic framing ("my chest feels tight"), third-person collateral ("my sister says I've changed"), metaphor ("like I'm underwater").
- **Cue-leakage linter** on rendered text: ban DSM noun/verbatim criterion stems, ban diagnostic labels, ban "patient reports anhedonia"-style constructions, flag high-salience keyword collisions with the diagnosis name.
- Require the learner to *map* lay language → criterion. That mapping is the scored skill.
- Add **ambivalence and inconsistency**: a symptom denied initially but confirmed on collateral or re-ask. Teaches persistence and cross-source verification.

## 4. Timeline and course generator

- Generate a **dated event timeline** (onset, episodes, stressors, treatment trials, substance use, hospitalizations, remissions) and render the presentation from it.
- Course patterns: single episode, recurrent, chronic, episodic with residual, prodromal, rapid-cycling, seasonal, postpartum onset, bereavement-adjacent onset.
- **Chronology questions become scored interactions**: "When did this start?", "Was there ever a period of elevated mood?" — the answer exists in the timeline but only if asked.
- Onset/duration arithmetic enforced by the constraint engine; render approximate patient language ("since around Thanksgiving") and require the learner to compute duration.

## 5. Comorbidity and differential-distractor engine

- **Comorbidity sampler**: weighted by published prevalence, filtered by mutual-exclusion and hierarchy rules (e.g. no schizophrenia + MDD-with-psychotic-features unless template allows).
- **Distractor selection**: draw 2–4 differentials from `common_differentials`, then *deliberately generate shared-surface-feature atoms* so they are genuinely plausible, and ensure exactly one discriminating atom separates each distractor from truth.
- **Near-miss library** (pre-authored pairs, auto-expanded): MDD↔bipolar, PTSD↔ASD↔adjustment, OCD↔GAD, autism↔social anxiety, schizophrenia↔bipolar-with-psychosis, delirium↔dementia↔depression, substance-induced↔primary, grief↔MDD, ADHD↔bipolar, panic↔cardiac.
- **Must-not-miss overlay**: for every case, optionally inject a safety-relevant element (suicidality, withdrawal risk, catatonia, delirium, child-safety, elder-abuse) that must be asked about regardless of the primary diagnosis.
- **Hierarchy and rule-out step** must be scored explicitly: malingering/factitious → substance → medical → primary → cultural formulation.

## 6. Red herrings and non-discriminating detail

- Inject 2–5 **neutral facts** (hobbies, siblings' jobs, favorite TV show, commute) that correlate with nothing. This is a specific defense against spurious pattern learning.
- Inject **1–2 plausible-but-wrong atoms** that resolve on further questioning (e.g. "drinks most nights" → on quantification, 2 beers/week).
- **Balanced demographics**: enforce a maximum correlation between any demographic variable and any diagnosis across the whole dataset, and report it in the build. Rebalance pools automatically when correlation exceeds threshold.
- **Anti-stereotype audit** as a build step, not a one-time review.

## 7. Difficulty scaling and adaptive sequencing

- Compute difficulty score per case (0–100) from the factors in §2.
- **Adaptive item selection** using Elo or a 2-parameter IRT model per *skill unit* (diagnosis family, criterion type, differential pair, question-tag), not per case. Update ability after each case.
- **Scaffolding ladder** (remove supports as mastery rises): full criteria checklist → criteria names only → no checklist; hint button → no hint; closed differential list → open differential entry; full vignette → progressive reveal.
- **Interleaving scheduler**: rotate diagnosis families; never serve the same family twice in a row after mastery threshold; force periodic review of previously missed differential pairs.
- **Spaced retrieval**: queue missed criteria, missed differentials, and near-miss pairs for 1d / 3d / 7d / 21d review using SM-2-style scheduling.
- **Mastery gates**: unlock comorbidity cases, uncertain-information cases, and must-not-miss cases only after criterion-level accuracy thresholds.

## 8. Validation pipeline

- Run every generated case through an ordered pipeline; log pass/fail per rule:
  1. Schema validation
  2. Criteria satisfiability (solver)
  3. Exclusion/hierarchy rules
  4. Duration and onset arithmetic
  5. Cue-leakage linter
  6. Plausibility/realism heuristics (would a clinician find this presentation coherent?)
  7. Differential distinguishability (each distractor has exactly one discriminator)
  8. Stereotype/demographic correlation audit
  9. Red-flag coverage check
  10. Dedup signature check
- **Clinician sampling queue**: route 1–5% of generated cases plus 100% of new templates, new phrasings, and any case that fails a soft constraint to a psychiatrist/psychologist reviewer with a one-click approve/edit/reject UI. Track approval rate per template to auto-flag low-quality generators.
- **Regression suite**: a fixed set of ~200 golden cases with known answers; run on every template or code change and diff.

## 9. Case signature and dedup

- Signature = hash of (diagnosis set, criteria satisfaction vector, discriminating atom set, comorbidity set, red-herring set, difficulty band). Excludes demographics and phrasing.
- Enforce **minimum structural diversity** per diagnosis family; cap near-duplicate signatures.
- Track a coverage matrix: diagnosis × criterion × question-tag × difficulty band × comorbidity, so you can *target* generation at gaps instead of generating blind.

## 10. Reproducibility and versioning

- Every case stores: generator version, template versions, DSM version, RNG seed, constraint-rule set version.
- **DSM-5-TR change log** as a first-class table; when criteria change, mark affected templates stale and require re-review before they can be served.
- Content-addressed case IDs so the same case is identical across devices and analytics.

## 11. Interview engine and AI patient (if used)

- **Strict separation**: patient-facing LLM receives only the narrative + PatientProfile + a "never reveal diagnosis/criteria" guardrail. Hidden truth, criteria map, and scorer live server-side in structured JSON.
- **Evaluator** emits structured output: `{criterion_id, status: met|not_met|insufficient, evidence_turn_id, confidence}` — every judgment must cite a turn ID, or it is rejected.
- **Deterministic fallback**: a non-LLM, question-tag-keyed response bank serves as the primary experience and the LLM as an optional "natural language mode." Guarantees the game works and is cheap at scale.
- **Question recognition**: map free-text questions to QuestionTags via embeddings + rules, with a "did you mean" clarification. Score the tag, not the phrasing.
- **No hallucinated facts**: patient may only answer from atoms present in the case or say "I don't know" / "I'd have to ask my wife."
- **Red-flag detector**: if the learner never asks a risk question, the patient does not volunteer it — but the debrief marks it as a critical omission.

## 12. Scoring and rubric

- Dimensions: final diagnosis accuracy; criterion-level accuracy (met/not met/insufficient); evidence linkage quality; differential breadth and ranking; discriminating features used; questions asked; red flags identified; rule-out sequence followed; confidence calibration; efficiency.
- **Weighted rubric with partial credit** for a correct diagnosis reached by invalid reasoning (must not score full marks).
- **Calibration score** = Brier score or reliability curve across confidence ratings; surfaced as its own progression track.
- **Error-pattern tagging** in debrief: anchoring, premature closure, confirmation bias, diagnostic momentum, omission of rule-out, over-reliance on one cue, base-rate neglect, failure to re-ask.
- **"What would change your mind?"** step is scored separately — the learner must name the discriminating atom.

## 13. Learning-science features

- **Commit-then-reveal**: leading diagnosis + 2 supporting arguments + 2 alternatives + confidence before any feedback.
- **Self-explanation prompts** (typed, keyword-scored) before reveal.
- **Elaborated process feedback** (never label-only), with an expert-reasoning comparison panel.
- **Transfer probes**: periodic far-transfer cases that share the diagnosis but change setting, demographic, comorbidity, and phrasing entirely; measure separately from near-transfer.
- **Mastery dashboards** per learner, per cohort, per skill unit.
- **Optional, non-punitive gamification**: streaks for consistency, badges for mastery and calibration, *no* speed-based leaderboards (evidence suggests they inflate volume without improving skill). Rank by accuracy and calibration if ranking at all.

## 14. Analytics and instructor tooling

- **Learner**: ability per skill unit, calibration curve, error-pattern frequency, coverage heatmap, spaced-review queue.
- **Instructor**: cohort gaps by diagnosis and criterion, most-missed differential pairs, most-skipped question tags, template approval rates, flag for "this case confused N% of learners" → auto-route to clinician review as a *bad question* candidate.
- **Item quality stats** per case family: discrimination index, difficulty, distractor performance — prune or repair bad items automatically.
- **Classroom mode**: small-group shared clues, timed differential debate, commit-to-answer locking, post-round expert debrief.

## 15. Authoring tooling

- Template editor with live preview, criteria-mapping UI, phrasing-variant manager, and an inline "generate 20 samples" button.
- **Constraint-rule editor** (declarative predicates with unit tests).
- **Bulk import** from spreadsheets for evidence atoms.
- **Diff view** against DSM version changes.
- **One-click case export** as a static JSON for offline/mobile use.
- **Phrasing review queue** with readability scores and cue-leakage flags pre-computed.

## 16. Compliance, safety, and content governance

- In-app disclaimer: learning tool only; not a diagnostic instrument; not medical advice.
- All cases synthetic; no real PHI; document the generation method in a methods note.
- **Copyright**: do not reproduce DSM-5-TR criteria verbatim without permission; store original non-verbatim summaries and diagnostic labels, with attribution to DSM-5-TR as the classification source.
- Clinical advisory board with named reviewers and a review log per template.
- Person-first, non-stigmatizing language linter on all rendered text.
- Cultural formulation fields required on every case; block publication if absent.
- Safety escalation content reviewed separately (suicide, self-harm, child safety, elder abuse) with age-appropriate framing.

## 17. Suggested build order

1. Data model + one diagnosis family end-to-end.
2. Constraint engine + validator + golden regression suite.
3. Lay-language grammar + cue-leakage linter.
4. Scoring rubric + debrief.
5. Generator at scale + coverage matrix + dedup.
6. Adaptive sequencing + spaced retrieval.
7. Comorbidity, near-miss, must-not-miss overlays.
8. Authoring tools + clinician review queue.
9. LLM patient mode (optional layer over the deterministic engine).
10. Analytics, instructor dashboards, classroom mode.