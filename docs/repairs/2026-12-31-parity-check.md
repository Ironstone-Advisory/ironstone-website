# Parity check against the live site, 2026-12-31

This note adds to [2026-12-29-december-field-notes.md](2026-12-29-december-field-notes.md) and does not replace it. The December 26 and December 29 files are unchanged except where this note says so.

## What was checked

On December 31, 2026, between about 14:30 and 14:45 UTC, the live Site Index, home page, Weekly Signal, Insights and NeoLibrary pages were opened signed out and compared with the mirror. The agent log's record of changes published to the live site since the December 26 capture was read as a list of places to look.

## Added or updated

- **Ten minutes on the same cube** (December 20, 2026): new page and capture file. It is listed on the live Site Index and Field Notes & Essays index. Its body is an embedded frame, read from the frame. The Field Notes & Essays index gets its entry and contents line, with the live anchor `#h.a4hll04txyif`, in the live order.
- **Home page:** the top of the page changed after the December 26 capture. It now opens with "Make and sell software to insurance and financial firms." and a new "From idea to repeatable business." section, the go-to-market section has its own heading, and "Systems we are building" names NeoMarketing. `index.md` was edited to match. A new capture of the page is in `capture/2026-12-31/home.md`; `capture/home.md` stays as the December 26 record.
- **Site Index:** four field note links and the neomarketing repository link were added on the live page. `insights/site-index.md` was edited to match, with a new capture in `capture/2026-12-31/insights/site-index.md`.
- `manifest-delta-2026-12-31.csv` lists these routes with SHA-256 of each file.

Weekly Signal, Insights and NeoLibrary matched the mirror on the passages compared.

## Not added

Three things on the live site are left out of the mirror pending a decision:

- **The Creation Model: A Theory of Collective Intelligence in Motion** (`/collective-intelligence-in-motion`). It is public and not on the Site Index; the agent log records it as published unlisted.
- **Prompt Library** (`/insights/prompt-library`). It is public but not linked from the Site Index or the Insights page. Its content is a large interactive embed with prompts and downloads.
- **Old addresses** that the agent log reports as showing only a short "this page has moved" message, such as `/library`. These were not opened for this check.

## Limits

The other pages were not re-read for this check, so a change to one of them since December 26 would not be caught. A full re-capture of every page would settle that.
