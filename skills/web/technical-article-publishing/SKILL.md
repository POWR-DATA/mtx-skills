---
name: technical-article-publishing
description: Publish illustrated technical articles and article series on a static site, covering a single column that aligns text and figures, separate phone diagrams, an accessible dialog lightbox, tables that become cards on phones, editorial clean-up before commit, byte-identical branded images, an image spec for the image agent, first-screen layout reviews, and a generator kept in the repo
author: PowerData
version: 1.0.0
license: MIT
---

# Technical Article Publishing

## Purpose

Turn approved article drafts, diagrams and photography into published pages on a static site that read well on a laptop and a phone, keep supplied images intact, and leak nothing from the editorial process. It covers one-off articles and multi-part series produced from a generator.

## When to use

- Publishing a long-form technical article or a multi-part series with diagrams, comparison tables and a hero image
- Receiving Markdown from an editorial agent and images from an image-generation agent, and assembling them into pages
- Reviewing an article layout with the site owner before launch
- Diagrams that are unreadable on phones, or tables that scroll sideways at 360 px

Apply it after the article wording is approved and before the SEO pass (structured data, sitemap, social cards — see `website-seo-and-indexing`). For the site's routing, CSP and CSS gotchas, see `static-website-config-and-csp`.

## Inputs expected

- Approved article Markdown (and any editorial notes on what may change)
- Diagrams (SVG preferred), hero and social images, and any brand guidelines for photography
- The site's existing stylesheet and page template
- For a series: the list of parts, their titles and which are live

Partial inputs are fine: without diagrams, produce the image spec first.

## Guiding principles

- **One column wide enough for text and figures to align.** Publish in a single column (e.g. 960 px) so paragraphs, tables and diagrams share one edge. Serve each diagram as an SVG `<img>` with `width` and `height` set, so space is reserved before it loads.
- **Never shrink a desktop diagram onto a phone.** Swap to a separately composed phone diagram via `<picture>` at the breakpoint where the desktop diagram's smallest label would drop below about 11 px (scale = column width ÷ canvas width).
- **Lightbox as progressive enhancement.** Each figure is a link to the full-size SVG, so it works without JavaScript. The script opens a native `<dialog>` with `showModal()`, focuses Close, closes on Esc or a backdrop click, and returns focus to the trigger. Test it with the keyboard, not just the mouse.
- **Tables become stacked labelled cards on phones.** Put a `data-label` on each `td`, render it with `td::before { content: attr(data-label) }`, hide the `thead` accessibly, and make the row header the card title. Horizontally scrolling tables are unreadable at 360 px.
- **Strip the editorial process before committing.** Draft Markdown from an editorial agent carries private HTML comments (review logs, unconfirmed dates, internal notes). Strip them, then scan every generated page for words such as "private", "handover", "draft" and the provisional year.
- **Keep approved wording verbatim.** List every editorial change you make (added figure numbers, new links, your own copy) for the owner's sign-off rather than silently improving the text.
- **Serve supplied branded photography byte-identical.** Copy, do not re-encode, so copyright metadata and invisible watermarks survive, and prove it by comparing the SHA-256 of the live URL with the source file. Keep internal verification notes out of the repo's public paths.
- **Show heroes whole when the logo is baked in.** Use `height: auto`, never `object-fit: cover`, which crops the logo at some widths.
- **Give the image agent a spec derived from the real layout, not guesses.** State the column width, the desktop and phone diagram canvases (e.g. 960 and 384 wide) with minimum font sizes, a 1600×900 hero (logo at least 64 px from the edges, subject in the central 80%), a 1200×630 social image (content in the central 1080×560), file formats and size caps. Ask for a distinct image per part so a series does not repeat itself.
- **Review layouts on the first screen.** Compare header layouts with first-screen captures (1440×900 laptop, 390×844 phone) rather than full-page screenshots, because the decision is what a reader sees before scrolling. Build two or three real mock-ups in the site's own CSS and let the owner iterate on the chosen one.
- **Keep the generator in the repo.** If series pages are produced by a script, commit it (e.g. under `tools/`): one left in a temporary scratchpad means later edits are made by hand and the pages drift. Generate shared pieces (series cards, previous/next links, breadcrumbs, metadata) from one data list.

## Process

1. **Fix the layout numbers** — column width, phone breakpoint, and the diagram swap point from the 11 px label rule.
2. **Write the image spec** from those numbers and hand it to the image agent (see *Image spec* in [`reference.md`](reference.md)).
3. **Set up the generator** in `tools/` with one data list for the series: titles, slugs, status (live or coming soon), images.
4. **Clean the drafts** — strip HTML comments, keep approved wording verbatim, and log each editorial change.
5. **Generate the pages** — single column, `<picture>` diagrams, lightbox links, `data-label` tables, series cards and previous/next from the data list.
6. **Copy the images in byte-identical** and record their SHA-256 hashes outside the public paths.
7. **Review with the owner** — two or three header mock-ups, compared as first-screen captures at laptop and phone sizes.
8. **Scan before committing** — search every generated page for "private", "handover", "draft" and the provisional year.
9. **Verify live** — SHA-256 of each image URL matches the source, the lightbox works from the keyboard, tables stack at 360 px, and diagrams swap at the breakpoint.

## Output format

1. **Layout decisions** — column width, breakpoints, diagram swap point with the scale calculation
2. **Image spec table** — every image with dimensions, safe area, minimum font size, format and size cap
3. **Page structure** — figure, lightbox and table markup patterns used
4. **Editorial change log** — every change to approved wording, for sign-off
5. **Pre-commit scan result** — words searched and pages checked
6. **Verification** — image hashes, keyboard test of the lightbox, phone checks of tables and diagrams

## Quality checklist

- [ ] Text, tables and figures share one column edge; every diagram `<img>` has `width` and `height`
- [ ] Phone diagrams are separately composed and swapped via `<picture>` at the 11 px label threshold
- [ ] Each figure links to the full-size SVG; the dialog lightbox opens, focuses Close, closes on Esc and backdrop, and returns focus
- [ ] Comparison tables render as labelled cards at 360 px, with the `thead` hidden accessibly
- [ ] No HTML comments, "private", "handover", "draft" or provisional year in any generated page
- [ ] Approved wording unchanged except for logged, signed-off edits
- [ ] Supplied images served byte-identical (SHA-256 matched on the live URL); heroes use `height: auto`
- [ ] The image spec came from the real layout, and each part of a series has its own images
- [ ] The generator is committed in the repo and drives shared series pieces from one data list

## Avoid

- Scaling a desktop diagram down onto a phone screen
- A lightbox that only works with JavaScript or only with a mouse
- Horizontally scrolling tables on phones
- Committing draft Markdown with its editorial HTML comments, or rewording approved copy without listing the change
- Re-encoding, resizing or `object-fit: cover`-cropping supplied branded photography
- Guessing image dimensions for the image agent, or reusing one hero across every part of a series
- Judging a header layout from full-page screenshots
- Leaving the page generator in a scratchpad, or hand-editing generated series pieces

## Example usage

> "Part 1 of our four-part data platform series is approved. Here's the Markdown from the editor, three SVG diagrams and a branded hero photo. Publish it with coming-soon pages for parts 2–4, make the diagrams readable on phones, and tell the image agent what to make for the other parts."

---

_Source: This skill is sourced from the [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) library. Learn more at the [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills)._
