# What Chords Do: A Beginner's Guide to Harmonic Function

Have you ever noticed that some chords make a song feel *finished*, while others make you lean forward, waiting for what comes next? That feeling is called **harmonic function**. It is the job a chord does in a piece of music.

This guide explains the idea from scratch. You don't need to read music. Along the way, you'll find **🛠 Diagram Practice** boxes that describe a nomnoml diagram to build for each section. They tell you *what* to draw, not *how* to code it. Writing the code is your job.

---

## 1. First, a Few Words You'll Need

- **Note:** a single sound, like C or G.
- **Chord:** three or more notes played together.
- **Key:** the "home base" of a song. In the key of C major, the note C feels like home.
- **Scale:** the seven notes that belong to a key. In C major they are C, D, E, F, G, A, B (all the white keys on a piano).

If you build a chord on each note of the scale, using only notes from that scale, you get seven chords. Musicians number them with **Roman numerals**. Uppercase means a *major* chord (bright). Lowercase means a *minor* chord (darker). The small circle (°) means *diminished* (tense and unstable).

| Numeral | Chord in C major | Sound |
|---|---|---|
| I | C major | bright, stable |
| ii | D minor | soft, darker |
| iii | E minor | darker |
| IV | F major | bright, open |
| V | G major | bright, restless |
| vi | A minor | sad, gentle |
| vii° | B diminished | tense, unstable |

The numerals matter because they work in **any key**. "I–IV–V" means the same thing in C major as it does in G major. Only the actual notes change.

> ### 🛠 Diagram Practice 1: The Seven Chords
> Build a simple diagram with **seven boxes in one horizontal row**, one for each chord.
> - Inside each box, put the Roman numeral as the box's title, and the chord name (for example "C major") on a second line beneath it.
> - Connect each box to the next with a plain arrow, so they read left to right like a scale: I → ii → iii → … → vii°.
> - Use nomnoml's **direction directive** to make the diagram flow left-to-right instead of the default top-to-bottom.
> - **Stretch goal:** give the major, minor and diminished chords three different fill colours. Look up how to define your own **custom style** with a directive, then apply it to the boxes.

---

## 2. The Big Idea: Home, Away, and Tension

Think of a song as a short trip:

1. You start **at home**.
2. You **leave** and go somewhere new.
3. Something builds **tension**, so you feel pulled back.
4. You **return home**, and the tension is released.

Each chord plays one of three roles in that trip. These roles are the three **harmonic functions**.

| Function | Feeling | Main chord | Also does the job |
|---|---|---|---|
| **Tonic (T)** | Home, rest, stable | I | vi (and sometimes iii) |
| **Predominant (PD)** (also called *subdominant*) | Moving away, getting ready | IV | ii |
| **Dominant (D)** | Tension, wants to go home | V | vii° |

Notice that each function has a "main" chord and one or two "helper" chords. The helpers can stand in because they share notes with the main chord. For example, vi (A–C–E) shares two notes with I (C–E–G), so it sounds similar but a little softer.

> ### 🛠 Diagram Practice 2: Grouping Chords by Function
> Make **three large containers**, one for each function: Tonic, Predominant and Dominant.
> - Look up nomnoml's **package** or **frame** classifiers. Either one draws a labelled box that can hold other boxes inside it.
> - Put the right chords inside each container: I, vi, iii in Tonic; IV, ii in Predominant; V, vii° in Dominant.
> - Practise **nesting**: the chords should be boxes *inside* the containers, not connected to them with arrows.
> - **Stretch goal:** make the "main" chord of each group stand out. Try a different classifier for it, or a bold custom style.

---

## 3. Tonic: Home Base

The **tonic** chord (I) is where the music feels settled. Most songs begin here, and almost all of them end here. If a song stopped on a different chord, you'd probably feel like something was missing.

- **I** is the strongest home chord.
- **vi** is "home, but a bit sad." It is useful when you want a softer or moodier resting point.
- **iii** sometimes acts as a weak tonic, but beginners can mostly ignore it at first.

**Try it:** play C major, then stop. Notice how complete it feels on its own.

> ### 🛠 Diagram Practice 3: The Home Chord
> Draw a **single central node** for I. Give it a shape or classifier that marks it as the start. Look up nomnoml's **start** or **state** classifiers.
> - Add two smaller boxes for vi and iii, each linked to I with a **dashed line** (look up nomnoml's dashed association). This shows they are "relatives" of home, not separate stops.
> - Add a short note to the diagram reading "stable / restful." Look up the **note** classifier, which draws a box with a folded corner.

---

## 4. Predominant: Leaving Home

The **predominant** chords (IV and ii) move the music away from home. They don't feel unstable, but they don't feel finished either. Their usual job is to *lead into* the dominant.

- **IV** sounds open and hopeful. It appears in a huge number of pop, folk and rock songs.
- **ii** sounds a little gentler and is very common in jazz and older styles.

**Try it:** play C major, then F major. You've left home, but nothing urgent is happening yet.

> ### 🛠 Diagram Practice 4: The Journey Outward
> Draw the I box on the left. Draw IV and ii to its right, **stacked vertically**.
> - Connect I to each of them with a regular arrow.
> - Label each arrow with a short word such as "leave home." Find out how nomnoml lets you put **text on a relationship line**.
> - **Stretch goal:** add a third box to the far right, labelled "→ Dominant," with a dashed arrow from both IV and ii. This hints at where the music goes next.

---

## 5. Dominant: Tension That Wants to Resolve

The **dominant** chords (V and vii°) create tension. They contain a note (B in C major) that sits just one step below home (C). Your ear really wants that B to rise to C. That is why V pulls so strongly back to I.

- **V** is the strongest tension chord in most music.
- **vii°** is even more unstable and is often used as a substitute for V.
- **V7** (G7 in C major) adds one more note, which makes the pull home even stronger.

**Try it:** play G major (or G7), then stop. It feels like a question. Now play C major. That's the answer.

> ### 🛠 Diagram Practice 5: The Pull Home
> Draw V and vii° on the right and I on the left.
> - Use a **thick or emphasised arrow** from V back to I, labelled "resolves." Look up how to style edges, or use a different arrow type to show a strong connection.
> - Use a dashed arrow from vii° to I to show a weaker but similar pull.
> - Add a **note** next to V that says "contains the leading tone (B → C)."

---

## 6. Putting It Together: The Basic Cycle

Most chord progressions follow this general path:

**Tonic → Predominant → Dominant → Tonic**

In C major, one example is: **C → F → G → C** (I – IV – V – I).

You can swap in the helper chords to change the colour without changing the function:

- **I – vi – IV – V** (C – Am – F – G): the famous "50s progression."
- **I – ii – V – I** (C – Dm – G – C): the backbone of jazz.
- **I – V – vi – IV** (C – G – Am – F): one of the most common pop progressions ever. Here vi acts as a "fake" home right after the dominant, which leads into the next idea.

Rules are loose. Music often skips the predominant (I – V – I) or moves backward (V – IV – I in rock). Function describes tendencies, not laws.

> ### 🛠 Diagram Practice 6: The Function Cycle
> This is the most important diagram. Build a **loop** with three nodes: Tonic, Predominant, Dominant.
> - Arrows go Tonic → Predominant → Dominant → Tonic, forming a circle.
> - Add one extra arrow straight from Tonic to Dominant to show the "shortcut" (I – V).
> - Use the **state** classifier so the nodes look rounded, like a state machine.
> - **Stretch goal:** give each function its own colour with custom styles, and reuse those same colours in Diagrams 2–5 so all your diagrams match.

---

## 7. Cadences: How Phrases End

A **cadence** is the chord move at the end of a musical phrase, like punctuation in a sentence.

| Cadence | Chords | Feels like |
|---|---|---|
| **Authentic** | V → I | A full stop. Finished. |
| **Plagal** | IV → I | A soft ending (the "Amen" at the end of hymns). |
| **Half** | anything → V | A comma or question mark. Waiting. |
| **Deceptive** | V → vi | A surprise. You expected home and got its sad cousin. |

> ### 🛠 Diagram Practice 7: Four Endings
> Make **four small, separate diagrams side by side**, one per cadence, each inside its own **frame** titled with the cadence name.
> - Inside each frame, draw just the two chords and one arrow between them.
> - For the half cadence, end on V and add an **end** classifier (or a choice/diamond shape) to show the phrase stops on an open question.
> - For the deceptive cadence, draw a **dashed** arrow from V to I (the expected path) and a **solid** arrow from V to vi (what actually happens).

---

## 8. Your Turn: Analyse a Real Song

Pick any simple song you know (many pop songs use only four chords). Write down its chords, convert them into Roman numerals for its key, then label each one T, PD or D. You'll start to hear the home–away–tension–home pattern everywhere.

> ### 🛠 Diagram Practice 8: Map a Song
> Choose a song and draw its chord progression as a **left-to-right chain** of boxes.
> - Each box shows the chord name and Roman numeral.
> - Colour each box by its function, using the custom styles from Diagram 6.
> - Draw a final arrow from the last chord back to the first to show the progression repeating.
> - **Stretch goal:** group the boxes into frames labelled "Verse" and "Chorus."

---

## Quick Recap

- Chords in a key are numbered I to vii°.
- Every chord has a **function**: **Tonic** (home), **Predominant** (moving away) or **Dominant** (tension).
- Music usually flows **T → PD → D → T**.
- **Cadences** are the chord moves that end phrases, and each has its own feeling.
- Once you can hear function, you can understand, and write, almost any progression.

Happy listening, and happy diagramming!
