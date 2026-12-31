Here is a complete, ready-to-paste specification prompt you can hand straight to Qwen 4 Max. It packages every decision we made—data schemas, GitHub sync, core features, and specific CSS implementation guidelines so the UI actually looks like Apple's Liquid Glass rather than generic blurry cards.
Project Specification: Literary, Academic & Archaic Vocabulary Builder
1. Overview & Architecture
Build a static, single-repo, local-first web app (plain HTML, CSS, and modular JavaScript—no build step, hosted on GitHub Pages) for tracking literary English, academic jargon, and archaic words.
 * No backend server: Use a GitHub repository as the database via the GitHub REST API (PUT /repos/{owner}/{repo}/contents/{path}) authenticated with a user-supplied Fine-Grained Personal Access Token stored only in localStorage.
 * File structure:
   * index.html, style.css, app.js
   * data/words.json (master dictionary entries)
   * data/srs.json (spaced repetition progress, separated so dictionary edits never overwrite review history)
 * Offline & fallback: Cache both JSON files in localStorage for instant loads, and provide a one-click Export JSON / Import JSON fallback.
2. Data Schemas
data/words.json
[
  {
    "id": "ephemeral-01",
    "word": "ephemeral",
    "register": "literary",
    "pos": "adjective",
    "pronunciation": "/ɪˈfɛm.ər.əl/",
    "definition": "Lasting for a very short time; transitory.",
    "example": "The beauty of the cherry blossoms is famously ephemeral.",
    "synonyms": ["fleeting", "transient", "evanescent"],
    "etymology": "From Greek ephēmeros ('lasting only a day'), from epi- ('on') + hēmera ('day').",
    "tags": ["time", "aesthetics"]
  }
]

(Valid register values: "literary", "academic", "archaic".)
data/srs.json
{
  "ephemeral-01": {
    "interval": 6,
    "ease": 2.5,
    "reps": 2,
    "due": "2027-01-06"
  }
}

3. Visual Design: Native Apple "Liquid Glass" Aesthetic
Style the interface to look and feel like a native iOS 26 / macOS Tahoe application using Apple's Liquid Glass design language:
 * Typography & System Feel: Use the system font stack (-apple-system, BlinkMacSystemFont, "SF Pro Text", "SF Pro Display", sans-serif), generous padding, fluid capsule-shaped controls (border-radius: 9999px), and crisp vector SVG icons. Support both Light and Dark mode via prefers-color-scheme.
 * Layering Discipline (Crucial): Do not stack glass on glass. Reserve Liquid Glass for floating navigation bars, toolbars, modals, and interactive controls, while keeping the reading/content layer clean and stabilized so long definitions and etymologies stay crisp and high-contrast.
 * CSS Recipe for the Glass Material:
   * Subtle ambient mesh/gradient background behind the app so backdrop-filter has color and luminance to blur.
   * backdrop-filter: blur(24px) saturate(180%) (with -webkit-backdrop-filter for Safari).
   * Translucent rgba() fill tuned for legibility (no washed-out text).
   * Specular edge highlight: A crisp 1px translucent border plus an inset top-edge box shadow (inset 0 1px 0 rgba(255, 255, 255, 0.75) in light mode, softer in dark mode) to give panels believable optical thickness and a single consistent light direction.
   * Quiet outer drop shadow for floating elevation.
   * Respect @media (prefers-reduced-transparency: reduce) and @media (prefers-reduced-motion: reduce) by falling back to solid, high-contrast surfaces.
 * Layout: 4 clean top-level tabs inside a floating capsule tab bar:
   * Dictionary
   * Review (with due-count badge)
   * Quiz
   * Sync / Settings
4. Functional Requirements
 * Searchable Reference Dictionary
   * Live search across word, definition, etymology, synonyms, and tags.
   * Filter chips for register (Literary, Academic, Archaic) and pos (part of speech).
   * Expandable detail cards showing all 7 fields (word, definition, example, synonyms, part of speech, IPA pronunciation, etymology). Clicking a synonym navigates to that word if it exists in the dictionary.
   * Quick-Add / Edit / Delete modal supporting all fields.
 * Spaced Repetition Engine (SM-2)
   * Daily review queue of words where due <= today (plus a configurable new-words-per-day cap).
   * Flip flashcard: front shows word + pronunciation + optional part of speech; back reveals definition, example, synonyms, and etymology.
   * 4 rating buttons: Again (reset), Hard, Good, Easy — calculates updated interval, ease, reps, and due using the standard SM-2 algorithm and saves to srs.json.
 * Fill-in-the-Blank Quizzes
   * Automatically converts each word's example sentence into a cloze prompt (______) using a case-insensitive regex that also handles common inflections (-s, -ed, -ing, -ly).
   * Two modes:
     * Multiple Choice: Target word + 3 distractors pulled from words.json matching the same part of speech.
     * Type-the-Word: Exact spelling input with optional progressive hint buttons (first letter, register, or etymology).
   * Immediate inline feedback showing the completed sentence, synonyms, and etymology.
 * GitHub Sync & Settings
   * Inputs for repository (owner/repo), branch (default main), and Fine-Grained PAT (masked, saved only in localStorage).
   * Pull from GitHub and Push / Commit to GitHub actions (handling the required file sha from the GitHub API properly so updates never fail with 409 conflicts).
   * Status indicator showing last sync timestamp, plus manual Export JSON / Import JSON.
 * Quality-of-Life Polish
   * Keyboard shortcuts: Space to flip cards, 1–4 to rate SM-2, / to focus search, n for new word.
   * Seed the initial words.json with 6–9 sample entries spanning literary, academic, and archaic registers so the app is immediately testable.
Please provide the complete code for index.html, style.css, app.js, data/words.json, and data/srs.json, along with brief setup instructions for creating the Fine-Grained GitHub PAT and enabling GitHub Pages.
One quick tip when you paste this into Qwen 4 Max: ask it to output one file at a time (or index.html + style.css first, then app.js) if you want it to avoid truncating any of the CSS specular highlights or GitHub API conflict handling.
