# Three December field notes added, 2026-12-29

This note adds to the December 26 capture and repair notes and does not replace them. `manifest.csv` and the existing files in `capture/` are unchanged. They remain the record of the December 26 capture.

## Why

Three field notes published on the live site after the December 26 capture were missing from the mirror. The mirror had no pages at their routes, and its Field Notes & Essays index did not list them.

| Live title | Route | Date on the page |
|---|---|---|
| Would somebody please buy the last car? | `/insights/field-notes-essays/predictions-for-2027/` | December 28, 2026 |
| I’d like to see the other six. | `/insights/field-notes-essays/id-like-to-see-the-other-six/` | December 27, 2026 |
| Insurance is not one market | `/insights/field-notes-essays/insurance-is-not-one-market/` | December 27, 2026 |

The first note's public title differs from its address. The address says "predictions for 2027"; the page title is "Would somebody please buy the last car?"

## How

Same method as the December 26 capture: the index and each page were opened signed out in a cloud browser between about 23:02 and 23:06 UTC on December 29, 2026, and its rendered text was transcribed to Markdown. The fetch times in front matter were recorded at the end of each transcription and are accurate to a few minutes.

- **Would somebody please buy the last car?** The list of 51 predictions sits in a collapsed section on the live page. It was expanded in the browser and transcribed. Each prediction keeps its number as written on the page.
- **Insurance is not one market.** The body is in an embedded frame, like the nine frame pages in the December 26 capture. It was read from the frame.
- **I’d like to see the other six.** Ordinary page text.

The text was transcribed once from the browser's text view. It was not compared line by line with the live page a second time.

## What changed

- Three new capture files in `capture/insights/field-notes-essays/` and three new site pages in `insights/field-notes-essays/`.
- `insights/field-notes-essays.md`: three entries added at the top, in the live site's order and wording, each with the Google Sites anchor the live contents list uses (`#h.pqzqjk38w3uz`, `#h.w98ge9lu5ke`, `#h.eiilg5bcbzcv`), and three lines added to the contents list. Nothing else on the page was changed.
- `manifest-delta-2026-12-29.csv`: the four routes touched, with fetch times and SHA-256 of each file. Its capture paths are the repository paths.

## Images

- **Would somebody please buy the last car?** The banner photograph links to the Wikimedia Commons file named in the page's own credit line, through `Special:FilePath`, as in the December 26 image fix. Whether it displays has not been checked on the published mirror.
- **Insurance is not one market.** The figure sits inside the embedded frame and no image address was visible. It stays a labelled placeholder with its description and caption.

## Checked

A local Jekyll build with `baseurl: /ironstone-website` built all three pages, each with one H1. The index page has the three new anchors and links. Links to other sites are kept as the live pages have them.

## Not done

- **Ten minutes on the same cube** (December 20, 2026) is also on the live index and missing from the mirror. It was outside this change.
- The rest of the live index was not compared with the mirror's copy.
- No deployment or domain change. The pages go live on the mirror only when this change is merged to `main`.
