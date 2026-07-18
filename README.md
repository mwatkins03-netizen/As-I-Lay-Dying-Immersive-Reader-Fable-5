# As I Lay Dying — An Immersive Reading Experience

The complete text of William Faulkner's *As I Lay Dying* (1930, U.S. public domain as of January 1, 2026) presented as an immersive, annotatable reading experience for literature classrooms — with an integrated literary tracker adapted from the [Reading Friction Tracker](https://github.com/mwatkins03-netizen/Reading-Friction-Tracker).

## What students can do

- **Read** all 59 sections in Faulkner's original structure, one narrator at a time, with a table of contents filterable by narrator (Darl ×19, Vardaman ×10, Tull ×6, Cash ×5, …).
- **Tag** any passage — by selecting text, or via the keyboard-accessible ¶ button beside every paragraph — with one of eight literary lenses:
  Stream of Consciousness · Voice & Dialect · Symbol & Motif · Narrator & Perspective · Repetition & Refrain · Dark Humor & Irony · Imagery & the Land · Lost in the Current (an honest "this confused me" tag).
- **Reflect** with a lens-specific prompt for each annotation — in writing, or by **recording an audio reflection** (up to 2 minutes, stored locally). Optional live transcription (via the browser's Web Speech API) produces an editable transcript as the student speaks; transcripts can also be typed by hand.
- **Edit the lenses** (students or teachers): the **Lenses** button opens an editor to rename any lens, rewrite its description or reflection prompt, change its color, add new lenses, or remove ones — saved locally and applied everywhere, including exports. A Restore Defaults button brings back the original eight.
- **Export** a visual report — annotation counts, lens-distribution bars, narrator coverage, and every entry identified by **section number, narrator, paragraph number, and approximate page**. Options include **per-annotation timestamps**, **page snapshots** (a facsimile of each annotated page with the tagged passage highlighted in its lens color), and **embedded audio reflections** — playable directly inside the report's digital version, with transcripts always included as the text alternative (print shows a note in place of the player). Export either as a printable page (Print → Save as PDF) or as a **downloadable HTML file** to email or upload to an LMS.

Everything is local-first: annotations — including audio — live in the browser's localStorage; nothing is transmitted. The one opt-in exception is live transcription, which uses the browser's built-in speech service (audio goes to the browser vendor during transcription only; the checkbox says so, and recording works fully offline with it off). The site is three static files and works offline once loaded.

## Accessibility

- Full keyboard operation (Tab to any paragraph's tag button; ←/→ arrows move between sections; native `<dialog>` focus management).
- Text-size controls, reflowing layout, visible focus indicators, WCAG-conscious contrast.
- `prefers-reduced-motion` disables smooth scrolling and background parallax.
- Screen-reader announcements (aria-live) for section changes and saved annotations; descriptive alt text on all artwork.

## Files

- `index.html` — the entire application (no build step, no dependencies).
- `sections.js` — the novel parsed into 59 sections with narrator, paragraph, and approximate-page data.
- `assets/` — cover, backdrop, style guide, character studies, and prototype graphic-novel pages.

Deploy by pushing this folder to GitHub Pages (or any static host).

## The graphic-novel companion (future project)

These assets come from a graphic-novel adaptation of the novel in development, built to the same style guide (see the **Graphic Novel** panel in the app). Because both projects share the 59-section numbering, a future edition can offer a **side-by-side reading mode** — prose on one page, panels on the facing page — where existing annotations line up with the adaptation and "adaptation choice" becomes a ninth lens. The data model already keys every annotation to `{section, paragraph}`, so companion panels only need the same keys.

## Citation (CC0 1.0)

> Watkins, Marc. *As I Lay Dying: An Immersive Reading Experience with Literary Tracker*. 2026. Released under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) — to the extent possible under law, the author has waived all copyright and related rights to this work. Novel text: William Faulkner, *As I Lay Dying* (1930), public domain in the United States.

## AI disclosure

This project was made by Marc Watkins in collaboration with AI tools, disclosed in the spirit of the transparency it asks of students:

- **Concept, pedagogy, and editorial direction** — Marc Watkins: the tracker framework, the literary lenses, the classroom workflow, and review of all output.
- **Illustrations** — generated with OpenAI's image tools (ChatGPT) from Marc's art direction (cover, style guide, character studies, environments, prototype pages).
- **Code and interface** — built with Anthropic's Claude (Claude Code), which wrote the HTML/CSS/JavaScript, parsed the 59-section structure, and adapted the Reading Friction Tracker's design to this literary context under Marc's direction.
- **The novel text** — entirely Faulkner's. No AI rewriting, summarizing, or alteration.
