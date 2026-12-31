# Capture notes

**Date:** December 26, 2026, 21:07 to 21:27 UTC.

**Method:** each page was opened signed out in a cloud browser and its rendered text (the accessibility tree) was transcribed to Markdown, aiming at word for word: headings, paragraphs, lists, tables, link text and link targets. Typos on the live site are kept as they are. This is a text copy of what a reader sees, not a byte copy of the HTML.

**Checks:** every file's title and address match the page it came from, and no two files share the same text. Three pages (Contact, RAG Beyond the Demo and the December 19 Weekly Signal) were compared with the live site and matched word for word. The other 81 were not compared line by line.

**Coverage:** 84 pages plus the root address, 85 routes. All internal links found on captured pages resolve to captured pages.

**Known gaps**

- **Images:** the capture records each image's description (alt text) and its photo credit, but not the image file. The mirror shows a labelled placeholder in its place (65 placeholders). The image files need a second pass from the site's asset URLs.
- **Bold and italics:** the browser's text view does not mark emphasis, so bold lead-ins read as plain text.
- **Embedded frames:** nine pages (The Work of Thinking in the Age of Agents, its seven reading guides, and the Creation Model put to work on itself) keep their text in an embedded frame. That text was read from the frame and transcribed; the front matter of those capture files says so.
- **Banners:** each Google Sites page has its own banner image. The mirror uses one drawn banner in the site's colours.
- **Redirect links:** a few buttons on the live site link through `google.com/url` redirects. They are kept as the site has them.

The live site keeps changing. This snapshot is dated; a later capture should be added as a new commit, not written over this one.

## Repair, 2026-12-26

This section adds to the notes above and does not replace them. The repair is described in [docs/repairs/2026-12-26-repair-notes.md](docs/repairs/2026-12-26-repair-notes.md).

- **Images:** 62 of the 65 placeholders now link to an image at its public source: the Google Sites image host the live page uses (45), or the Wikimedia Commons file named in the page's own credit line (17). The image files are not copied into this repository. Whether each one displays is checked on the live mirror after merge. Three placeholders stay: two covers whose live page showed no image address, and one figure inside an embedded frame.
- **In-page links:** in the local build, each of the 112 Google Sites links of the form `#h.…` now has a matching anchor before its heading: 108 matched by heading text and 4 by a live scroll check, one of those on weaker evidence.
- **Titles:** the ten pages that showed their title twice now have one H1.
- **`/home`:** in the local build, the old Google Sites home address leads to the mirror's home page.

## Correction, 2026-12-26 (later)

The image line in the repair section above overstated the result. After merge, most Google-hosted image addresses returned errors. The correction in [docs/repairs/2026-12-26-image-fix.md](docs/repairs/2026-12-26-image-fix.md) leaves 37 images linked (34 on Wikimedia Commons, 3 on Google's host, each tested) and 28 placeholders.

## Addition, 2026-12-29

This section adds to the notes above and does not replace them. Three field notes published after the December 26 capture were captured on December 29, 2026, 23:02 to 23:06 UTC, by the same method, and added with their index entries: Would somebody please buy the last car?, I’d like to see the other six. and Insurance is not one market. Details are in [docs/repairs/2026-12-29-december-field-notes.md](docs/repairs/2026-12-29-december-field-notes.md) and [manifest-delta-2026-12-29.csv](manifest-delta-2026-12-29.csv). The coverage counts above describe the December 26 capture only.

## Parity check, 2026-12-31

This section adds to the notes above and does not replace them. One more field note and two changed pages (home and Site Index) were captured on December 31, 2026, about 14:30 to 14:45 UTC, by the same method. New captures of changed pages go in `capture/2026-12-31/`, so the December 26 captures stay as they were. Details are in [docs/repairs/2026-12-31-parity-check.md](docs/repairs/2026-12-31-parity-check.md) and [manifest-delta-2026-12-31.csv](manifest-delta-2026-12-31.csv).
