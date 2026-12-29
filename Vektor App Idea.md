# Vektor: A Learning App for the DSM-V-TR

**Core Idea:** The user is presented with a presenting patient, and using their reasoning skills must conlcude what the most likely DSM-V-TR diagnosis would be. 

---

## Fundamentals of Design

### The Aesthetic

The app should be designed in a Bauhaus style aesthetic all throughout the app. The app should also rely upon using sound effects from real-life objects, and from nature. The design should take form over function. The app should utilize the bauhaus primary colours, and white and black as shades. 

The app should feature a light and dark mode. The app should be set up with it automatically changing the theme based on the device settings, but this should be able to be changed within the settings. 

### The Core Loop

The app will use the structure of the following loop to present each patient: 

> case reveal → learner questions → evidence log → broad differential → criteria mapping → diagnosis + justification → debrief

1. **Progressive Case Reveal** 
  -<disc> Start with a brief presentation and let learners request history, mental status exam, risk assessment, substance use, medical history, family/social history, and functional impairment. A “clue-at-a-time” structure works well: Diagnosis Dash, for example, reveals one cue at a time and allows guesses before showing criteria guides and differential breakdowns.

2. **Evidence-to-Criteria Linking**
  -<disc> When a learner marks a DSM-5-TR criterion as met, require them to attach the specific vignette evidence that supports it. This prevents pure pattern recognition and makes the reasoning inspectable.

3. **“Met / Not Met / Insufficient Information”**
  -<disc> Do not force a binary checklist. Some cases should require the learner to say “I need more information” or “I cannot yet rule this out.”

4. **Commit Before Reveal**
  -<disc> Ask the learner to enter: the most likely diagnosis, two supporting arguments, and two plausible alternatives. This mirrors self-explanation, which has been used in case-based diagnostic training and improves diagnostic accuracy on near-transfer cases when combined with feedback.

5. **Confidence Rating**
  -<disc> Have learners rate confidence before the answer is revealed, then show calibration: “correct but overconfident” or “uncertain and appropriately cautious.”

### 2. Make the DSM-5-TR content genuinely criteria-level

Many diagnosis games stop at the label. Do not let learners stop there. 

-<circle> **Criterion-Level Checklist**
  -<disc> Include criterion A, criterion B, duration, onset, impairment/distress, and exclusion criteria. Score the learner on criteria accuracy, not just final diagnosis.

-<circle> **Specifiers and Severity**
  -<disc> Require the learner to select relevant specifiers and severity. DSM-5-TR explicitly uses specifiers to define more homogeneous subgroups and convey clinically relevant information, such as “major depressive disorder, with mixed features”. For depression, severity depends on degree of pain/disability and duration, and psychosis/catatonia indicate severe depression.

-<circle> **Course and Status**
  -<disc> Include first episode vs recurrent, current episode, in partial remission/full remission, and current severity where applicable.

-<circle> **Comorbidity and Multiple Diagnoses**
  -<disc> Do not design every case as “one patient, one diagnosis.” Include cases where two disorders are present, or where one is primary and another is substance-induced/secondary.

-<circle> **Culture and Context**
  -<disc> Include cultural identity, cultural concepts of distress, family/community context, and the clinician–patient relationship. DSM-5-TR differential diagnosis explicitly includes ruling out malingering/factitious disorder, substance etiology, and medical conditions, and it expects cultural formulation—not just symptom counting.

-<circle> **DSM-5-TR Version Control** 
  -<disc> Track criteria/specifier updates. DSM-5-TR has had text and criteria updates, so build a content-review date and change log rather than treating the criteria as timeless.

### 3. Build an Explicit Differential-Diagnosis Engine

**This is probably the highest-yield feature for a DSM-5-TR game.**

-<circle> **Six-Step Rule-Out Structure**
  -<disc> Teach and score the DSM-5-TR differential process: rule out malingering/factitious disorder, rule out a substance etiology, rule out an etiological medical condition, then determine the specific primary disorder(s) and differentiate cultural significance/concepts of distress.

-<circle> **Require a Broad Differential Before Narrowing**
  -<disc> Learners should generate 3–5 candidates early, then refine them as data arrive. Clinical Clu-Dr, for example, gives learners a patient, potential diagnoses, and mixed-format clues so they must construct and confirm a differential rather than guess from a short list.

-<circle> **Near-Miss Cases**
  -<disc> Deliberately include pairs that look similar on the surface:
    -<dash> MDD vs bipolar disorder
    -<dash> PTSD vs acute stress disorder vs adjustment disorder
    -<dash> OCD vs generalized anxiety disorder
    -<dash> autism vs social anxiety disorder
    -<dash> schizophrenia vs bipolar disorder with psychotic features
    -<dash> delirium vs dementia
    -<dash> substance/medication-induced symptoms vs primary psychiatric disorder

-<circle> **“What Would Change Your Mind?”**
  -<disc> After the answer, show the discriminating feature that would have moved the learner toward the correct diagnosis or away from the chosen one.

-<circle> **Medical and Substance Mimics**
  -<disc> Include cases where a medical condition, medication, or substance is the better explanation. This is central to DSM-5-TR differential diagnosis and prevents “psychiatric overshadowing.”

### 4. Make feedback process-focused, not just corrective

**A simple “correct/incorrect” is not enough.**

-<circle> **Immediate Case Debrief**
  -<disc> Show which criteria were missed, which questions were not asked, which differentials were never considered, and which red flags were ignored. DxR-style feedback compares the learner’s workup with expert reasoning, including missed findings, inappropriate tests, and premature closure.

-<circle> **Process Deedback Over Label Feedback** 
  -<disc> Feedback that only gives the correct diagnosis tends to help with similar cases but not necessarily far transfer; elaborated feedback about the reasoning process is more likely to support transfer.

-<circle> **Expert-Reasoning Comparison** 
  -<disc> Show a model differential, model criteria mapping, and “how an expert would distinguish X from Y.”

-<circle> **Error-Pattern Debrief**
  -<disc> Name the reasoning pattern without turning the game into a bias lecture: anchoring, premature closure, confirmation bias, diagnostic momentum. Then show the exact point in the case where the learner locked in too early.

-<circle> **Self-Explanation Prompts**
  -<disc> Before revealing the answer, ask: “Why is your leading diagnosis more likely than the main alternative?” and “What evidence would you need to rule out the alternative?”

-<circle> **Confidence Calibration**
  -<disc> Track whether learners are right-and-certain, right-and-uncertain, wrong-and-certain, or wrong-and-uncertain.

### 5. Use learning-science mechanics deliberately

-<circle> **Interleave Diagnoses**
  -<disc> Do not let learners complete all mood-disorder cases and then all anxiety-disorder cases. Mixing examples from different diagnostic categories helps learners compare and contrast distinguishing features.

-<circle> **Spaced Retrieval**
  -<disc> Bring back missed criteria, missed differentials, and near-miss comparisons days or weeks later. 

-<circle> **Distributed Practice Improves Long-Term Retention**
  -<disc> Mastery-based progression. Unlock harder cases or fewer cues only after the learner demonstrates criterion-level accuracy. Adaptive tutoring mapped to competency is already used in simulation platforms.

-<circle> **Caution with Leaderboards**
  -<disc> A dermatology gamification trial found that leaderboards substantially increased training volume but did not improve diagnostic skill, possibly because learners focused on leaderboard placement rather than internalizing content. If you use leaderboards, rank mastery/accuracy/calibration rather than speed alone, or make them optional.

-<circle> **Gamification Overall Is Promising but Uneven**
  -<disc> A meta-analysis found improved clinical reasoning with gamified learning but substantial heterogeneity and low certainty of evidence, so the game should be designed around feedback and retrieval practice, not points alone.

### 6. Make cases realistic, varied, and resistant to memorization

-<circle> Use Lay Language and Avoid Diagnostic Cue Words
  -<circle> Real patients rarely say “I have anhedonia”; they say “I don’t enjoy anything anymore.” Vignettes that use lay language can help learners translate salient features rather than cue-match.

-<circle> **Include Non-Discriminating Details**
  -<circle> Age, occupation, family structure, and setting should vary without always being diagnostically relevant. This prevents learners from learning “young woman + mood = borderline” type shortcuts.

-<circle> Generate Many Cases from Templates Vary demographics, severity, context, comorbidity, and presenting complaint. A card-based resource generated thousands of unique vignettes by varying discriminating and non-discriminating variables.
Include rare but must-know presentations. Common disorders should not crowd out must-not-miss diagnoses, such as delirium, catatonia, substance intoxication/withdrawal, suicidality, and psychosis.
Risk and safety. Include suicide risk, self-harm, violence risk, withdrawal, and medical red flags. A DSM-5-TR game should train learners to ask about harm to self or others and about previous attempts.
Diagnostic uncertainty. Some cases should remain “provisional” or “needs more information.” That is more realistic than forcing a definitive label.
7. If you use AI patients, separate “acting” from “truth”

Keep the hidden diagnosis, criteria, and case truth in a structured backend, not in the AI patient’s prompt. The AI should role-play the patient; a separate evaluator should score the learner against structured criteria.
PSICOCO is a useful model: the clinical truth lives in JSON, the AI patient receives only the criteria for that case, and the evaluator uses structured output with traceability to the interview turn that evidenced each criterion.
Add a guardrail that the AI patient never reveals the diagnosis and that the evaluator cannot hallucinate criteria.
Real-time scoring can cover assessment, rapport, and symptom recognition, not just completion.
8. Score and analyze the right things

Build a multi-dimensional rubric rather than a single accuracy score:

Final diagnosis accuracy
Criterion-level accuracy
Evidence quality and linkage
Breadth and ranking of the initial differential
Discriminating features considered
Questions asked / information gathered
Red flags identified
Confidence calibration
Efficiency/time, if relevant
A mood-disorder training tool, for example, uses structured assessment forms, DSM-5-TR criteria application, automated rubric grading, and detailed supervisor-style feedback. Give learners a dashboard by disorder, criterion, and error pattern; give instructors a dashboard for curriculum gaps.

9. Handle legal, ethical, and content-quality issues explicitly

Disclaimer: “Learning tool only; not a clinical diagnostic instrument; not medical advice.”
Fictional cases: No real patient data.
Copyright: Do not copy DSM-5-TR criteria text verbatim unless you have permission. Use diagnostic labels, broad categories, and original non-verbatim educational summaries, as some existing tools explicitly do.
Clinical review: Have a psychiatrist/psychologist review every case and rubric for diagnostic accuracy.
Non-stigmatizing language: Use person-first language and avoid stereotypes.
Cultural review: Ensure cultural concepts and contexts are not treated as pathology.
10. High-value “nice to haves”

Team/classroom mode: small groups share clues, debate differentials, and commit to a diagnosis.
Case-authoring tool: instructors create templates with variables and criteria mapping.
Near-transfer and far-transfer test sets: measure whether learning generalizes beyond the exact cases played.
Voice/avatar/video: for symptom recognition and interview practice, but do not let production value substitute for diagnostic rigor.
Optional management stage: after diagnosis, ask “what is the next best step?” and “what would you document?” This broadens the game beyond labeling.
The single most important feature is a debrief that shows the learner exactly which evidence, criteria, and differential comparisons they missed—and the second most important is requiring them to justify the diagnosis with criteria and alternatives before the answer is revealed.