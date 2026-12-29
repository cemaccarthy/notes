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
  -<dash> Start with a brief presentation and let learners request history, mental status exam, risk assessment, substance use, medical history, family/social history, and functional impairment. A “clue-at-a-time” structure works well: Diagnosis Dash, for example, reveals one cue at a time and allows guesses before showing criteria guides and differential breakdowns.

2. **Evidence-to-Criteria Linking**
  -<dash> When a learner marks a DSM-5-TR criterion as met, require them to attach the specific vignette evidence that supports it. This prevents pure pattern recognition and makes the reasoning inspectable.

3. **“Met / Not Met / Insufficient Information”**
  -<dash> Do not force a binary checklist. Some cases should require the learner to say “I need more information” or “I cannot yet rule this out.”

4. **Commit Before Reveal**
  -<dash> Ask the learner to enter: the most likely diagnosis, two supporting arguments, and two plausible alternatives. This mirrors self-explanation, which has been used in case-based diagnostic training and improves diagnostic accuracy on near-transfer cases when combined with feedback.

5. **Confidence Rating**
  -<dash> Have learners rate confidence before the answer is revealed, then show calibration: “correct but overconfident” or “uncertain and appropriately cautious.”

### 