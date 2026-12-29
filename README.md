# ironstone-website

A mirror of [ironstoneadvisory.com](https://www.ironstoneadvisory.com/), the public website of Ironstone Advisory (IA Prime), kept in Markdown so it can be read on GitHub, built with GitHub Pages, and kept as a second home for what the site holds.

The live Google Site is the original and is edited separately. This repo copies what is public there and nothing else: no drafts, no Drive files, no private material.

## What's here

| Path | What it is |
|---|---|
| `index.md` and the folders beside it | The site as Jekyll pages, at the same routes as the live site (for example `/what-we-do/agentic-systems/`). |
| `capture/` | The raw capture: one Markdown file per public page, with front matter giving the title, source URL and UTC fetch time. Not built into the site. |
| `manifest.csv` | Every route, its live URL, title, fetch time, and SHA-256 of both the capture file and the site file. |
| `manifest-delta-*.csv` | Routes added or changed after the first capture, with the same fields. The first manifest is kept as it was. |
| `_layouts/`, `_data/nav.yml`, `assets/` | A small theme that follows the live site's colours, typeface (Raleway), header, banner and footer. |
| `CAPTURE-NOTES.md` | How the capture was made and what it leaves out. |
| `LICENSE`, `LICENSE-NOTICE.md` | Copyright and credits. |

## Snapshot

Captured December 26, 2026, between 21:07 and 21:27 UTC: 84 pages, plus the root address `/`, which shows the same page as `/home`. That is 85 routes. Every internal link on every captured page points to a captured page, so nothing linked from the site was missed.

## Building it

GitHub Pages builds this repo with Jekyll as it stands, from the `main` branch. `_config.yml` sets `baseurl: "/ironstone-website"` for the project site at `https://ironstone-advisory.github.io/ironstone-website/`. For a custom domain, set it to `""`. Each page names its live original as its canonical address. Locally:

```
bundle install
bundle exec jekyll serve
```

Links between pages are relative, so the site works under any base path.

## Copyright

© 2020-2026 Ironstone Advisory. All rights reserved, unless a page specifically notes otherwise. Third-party photographs and material keep their own credits and licences. See `LICENSE` and `LICENSE-NOTICE.md`.

## Credit

Rob Tyrie, Ironstone Advisory. See `CITATION.cff`.
