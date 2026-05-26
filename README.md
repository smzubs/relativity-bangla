# আপেক্ষিকতা · A Bangla Reader's Companion to Einstein's *Relativity*

A Bangla scholarly resource paired with Albert Einstein's *Relativity: The Special &amp; General Theory* (1916).

## What's inside

- **`index.html`** — landing page with 5 entry points
- **`companion.html`** — পাঠ-সঙ্গী covering all 37 sections (Preface + 32 chapters + 4 appendices). Each section gets ~200 Bangla words of synthesis, a "মূল কথা" highlight, 3 study questions, and equation derivations for the math-heavy chapters
- **`concepts.html`** — ধারণা-মানচিত্র — 29 key concepts indexed with chapter pointers, thread descriptions, and tag filtering
- **`diagrams.html`** — চিত্র-প্রদর্শনী — 3 interactive SVG demonstrations:
  - Train-lightning thought experiment (Ch9, relativity of simultaneity)
  - Light-clock with γ-factor slider (Ch12, time dilation)
  - Geodesics on flat vs spherical surfaces (Ch27, non-Euclidean continuum)
- **`chapters/`** — 4 deep chapter pages (Preface, Ch1 জ্যামিতিক প্রস্তাবনা, Ch2 স্থানাঙ্ক পদ্ধতি, Ch3 ক্লাসিক্যাল বলবিদ্যায় স্থান-কাল)
- **`glossary.html`** + **`glossary.json`** — 63 Bangla–English terms with definitions, etymology, and chapter references
- **`styles.css`** — embedded design system (premium-paper aesthetic, Hind Siliguri / EB Garamond / Inter typography)

## Design

Premium-paper aesthetic — warm cream surface (`#f4ead0`) on tan desk (`#e6d6b3`), ink black (`#1a1612`) text, deep amber and burgundy accents, subtle SVG paper grain, drop caps, running headers, ornamental dividers, and ⁂ end-of-chapter marks. Print-typography sensibility throughout.

## Scope note

This is a companion **resource** — a Bangla scholarly pairing — not a full translation of the book. Four anchor chapters are translated; the rest are covered through original Bangla synthesis, concept indexing, glossary work, and interactive demonstrations. The reader is expected to read the English source alongside.

## Tech

Pure static HTML/CSS/JS — no build step, no framework, no dependencies. Loads two Google Fonts families and embeds inline SVG paper noise. Mobile-responsive with a drawer sidebar.

## License

The original work by Albert Einstein (German, 1916) is in the public domain. Bangla synthesis, design, and code in this repository are the author's original work.
