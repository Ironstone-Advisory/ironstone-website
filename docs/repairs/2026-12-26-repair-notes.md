# Mirror repair, 2026-12-26

Repair of the GitHub Pages mirror of ironstoneadvisory.com after an independent live check. The Google Site stays the definitive version; nothing on it was changed.

## Baseline

- Starting commit: `acf8f4c4a47fc809671300664fb6540dc40e7954` (first mirror push, 2026-12-26).
- Routes: 84 pages from `manifest.csv`, plus the root alias, as captured 2026-12-26 21:07 to 21:26 UTC from https://www.ironstoneadvisory.com/.
- `capture/` and `manifest.csv` are unchanged by this repair. They remain the record of what was captured.

Measured on a local Jekyll build of the starting commit with `baseurl: /ironstone-website`:

| Check | Before | After |
|---|---|---|
| Pages built | 84 | 84, plus the `/home/` alias |
| Internal links checked | 3,733 | 3,733 |
| Broken internal links | 0 | 0 |
| `#h.…` link occurrences with no matching ID on the target page | 112 | 0 |
| Duplicate IDs on a page | 0 | 0 |
| Pages with more than one H1 | 10 | 0 |
| Image placeholders | 65 | 3 |
| `/home/` | not found | leads to the home page |

`/home/` is a redirect page with no H1, by design, so the H1 count covers the 84 content pages.

The independent live check counted 3,649 same-site link occurrences; this local check counts every internal `href` in the built HTML, so the two numbers measure slightly different things.

## What changed

1. **`/home` alias.** `home.html` builds to `/home/`. It sends the browser to the mirror's home page and keeps any `#h.…` part of the address. Without script it uses a meta refresh, and it shows a plain link as a fallback. It points search engines at the live site's home page and asks them not to index it. GitHub Pages adds the trailing slash, so `/home` reaches the same page.
2. **Legacy anchors.** For each of the 112 Google Sites fragment IDs, an empty `<div id="h.…" class="legacy-anchor">` sits directly before the heading the link points to. Old deep links such as `/#h.w9elztd6poj5` keep working. The full map is in [2026-12-26-anchors.json](2026-12-26-anchors.json):
   - 108 were matched because the link's text is exactly the heading's text on the target page. One live spot check (Ironstone Methods, "The Bullshit Compass") landed where the text match said.
   - 4 had link text that differs from the heading ("Work", "About Rob", "Try the Market Map", one Weekly Signal story). Each was opened on the live Google Site and the heading it scrolled to was recorded. Three landed clearly on a heading. The fourth (`/work/#h.gbmcn1ta9lmf`, "Selected engagements") rests on the scroll position matching the same pattern as the other three, which is weaker evidence.
   - Unresolved: 0.
3. **One H1 per page.** Ten pages carry their own `# Title` heading in the body: Insights, The Work of Thinking in the Age of Agents and its seven reading guides, and The Creation Model Put to Work on Itself. On those pages (`body_h1: true` in front matter) the banner title is now a styled paragraph, so the page's own heading is the only H1. Body text is unchanged.
4. **Images.** Rob's decision on 2026-12-26 was to point to images where they already live, on Google or Wikimedia, whichever was faster. The manifest is [2026-12-26-images.csv](2026-12-26-images.csv), one row per placeholder with route, file, alt text, source address, method and status.
   - 45 link to the Google Sites image host (`lh7-us.googleusercontent.com`). The address was read from the live page on 2026-12-26 and the alt text matched the placeholder exactly.
   - 17 link to Wikimedia Commons through `Special:FilePath`, using the file named in the page's own credit line. 16 are on eleven Weekly Signal archive issues and 1 is on the field note "How do you compete against unlimited tokens?". The live copies of those twelve pages were not read for this repair.
   - 3 stay as placeholders: the covers on "You got better at AI. Did the company?" and "The co-founder question runs both ways", where the live page's HTML showed no image address, and Figure 1 on "The Creation Model Put to Work on Itself", which sits inside an embedded frame.
   - Captions, credits and alt text are kept as they were.

## Limits

- **Hotlinks can break.** Google Sites image addresses can change when a page is republished. Commons files can be renamed or deleted. Either would bring back a broken image. Copying the files into this repository would remove that risk; that was not the decision this time.
- **The image links were not loaded from here.** The build machine cannot reach either image host, so no image was fetched or decoded. Each Google address was copied from the live page's HTML. The check that each image actually shows comes after merge, on the live mirror.
- **No live check yet.** These results come from a local build. The repair is proven on the public site only after it is merged and GitHub Pages rebuilds.
- **Not done:** a pixel comparison with the Google Site, a phone and desktop screenshot set, a keyboard-focus pass, and checks of external links and PDFs.

## Reproduce

```
JEKYLL_NO_BUNDLER_REQUIRE=true jekyll build -s . -d _site --baseurl /ironstone-website
```

Then parse every page in `_site` and, for each internal link with a fragment, resolve it against the page's own address and check that the target page has that ID. Count H1 elements inside `<main>` and duplicate IDs per page.
