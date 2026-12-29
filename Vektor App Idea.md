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