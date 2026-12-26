# Bullshit Compass gate 01: ironstone-website mirror

**Date:** December 26, 2026 (UTC). **Prompt:** Bullshit Compass master review prompt v1.2 (Ironstone-Advisory/bullshit-compass-v2, `prompts/bullshit-compass-master-prompt.txt`). **Depth:** Standard. **External verification:** Off. **Reviewer:** Claude (Duet), self-review before first publication.

## A. Verdict

The repo's own text (README, capture notes, licence files, footer note) says plainly what the mirror is, how it was made and what it leaves out. The most consequential weakness in the first draft was a fidelity claim stronger than its checks ("word for word" for all pages when three were compared); it is repaired. Overall concern: Low. Confidence: Medium. This assesses language and argument; it does not establish truth or author intent.

## B. Scope and context

- D1 `README.md`, D2 `CAPTURE-NOTES.md`, D3 `LICENSE`, D4 `LICENSE-NOTICE.md`, D5 `CITATION.cff`, D6 footer mirror note in `_layouts/default.html`.
- Source fidelity: the 84 site pages are copies of text already public on ironstoneadvisory.com. They were checked for fidelity, not re-reviewed as arguments. Three pages were compared with the live site and matched word for word; all 84 passed mechanical checks (title and address match, no duplicate bodies, every internal link resolves).
- Genre: repository documentation for readers who browse GitHub. Brief: Rob Tyrie's requests of December 26, 2026 (backup of every public page, GitHub Pages mirror, branded, public, copyright Ironstone Advisory unless a page says otherwise).
- Not assessed: whether each live page had its own Compass run before it was published on the Google Site.

## C. Compass profile

| Indicator | Concern | Confidence | Reason code | Explanation |
|---|---|---|---|---|
| TCR | None observed | High | - | No circular support. |
| ISI | None observed | High | - | No hidden contestable premise. |
| SDS | None observed | High | - | Terms (route, capture, mirror) used consistently. |
| AAR | Low | High | - | Draft named an internal agent and a private log entry that public readers cannot interpret (F2). Repaired. |
| BLI | None observed | Medium | - | "Accessibility tree" and "canonical" are explained or standard for the audience. |
| PRM | None observed | High | - | No scientific claims. |
| EPF | None observed | High | - | No emotional appeals. |
| OOI | None observed | High | - | Plain language. |
| DPO | None observed | High | - | Counts (84 pages, 85 routes, 65 image placeholders, 3 pages compared) are consistent across files. |
| EA | Low | High | - | Draft said the transcription was word for word without stating how far that was checked (F1). Repaired. |
| DC | Low | Medium | - | Images are missing from the first publication; disclosed in D2 and D4 (F3). |
| RR | Low | High | - | All requests met except images (F3). |

## D. Findings

- **F1 (EA, certainty inflation).** D2 Method, draft: "transcribed to Markdown, word for word". Only three pages were compared with the live site. Repair applied: "aiming at word for word", plus a Checks paragraph stating what was compared and that 81 pages were not compared line by line.
- **F2 (AAR).** D1 and D2, draft: "Robot(Dot) edits it" and "agent log entry 20261226-DOT-047". Public readers cannot identify the agent or open the private log. Repair applied: removed; the coverage claim now rests on the repo's own link check.
- **F3 (DC/RR).** Images are not in this snapshot (65 placeholders). A reader may take the mirror as complete. Disclosed in D2 Known gaps and D4. Open: image pass.

## E. Substance worth keeping

What the mirror is, the date and method of capture, coverage, checks, gaps, copyright, and how to build it.

## F. Questions

1. Should the image files be added before or after the first public push?

## H. Limits

Self-review by the same session that wrote the text. Fidelity of the 81 pages not compared line by line rests on mechanical checks and the capture method. A full line-by-line comparison, or an independent reviewer, would change confidence.
