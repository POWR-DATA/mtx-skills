# Technical Article Publishing

Publish illustrated technical articles and article series on a static site that read well on laptops and phones.

## What this skill does

Guides the assembly of approved drafts, diagrams and photography into article pages: a single aligned column, separate phone diagrams, an accessible lightbox and tables that stack into cards on phones. It also covers the hand-offs around the page — stripping editorial notes, keeping supplied images byte-identical, giving the image agent a spec from the real layout, and keeping the series generator in the repo.

## When to use it

- Publishing a long-form technical article or a multi-part series
- Assembling Markdown from an editorial agent and images from an image-generation agent
- Diagrams that are unreadable on phones, or tables that scroll sideways
- Reviewing an article's header layout with the site owner before launch

## Example use cases

- Publish part 1 of a four-part series with coming-soon pages for the rest, generated from one data list
- Write the image spec for heroes, social cards and phone diagrams from the column width and breakpoints
- Prove a supplied branded hero photo is served unchanged by matching SHA-256 hashes
- Compare two header mock-ups as first-screen captures at laptop and phone sizes

## Files in this folder

| File | Description |
|---|---|
| `SKILL.md` | Full skill definition |
| `README.md` | This file |
| `example-input.md` | Example input for this skill |
| `example-output.md` | Example output produced by this skill |
| `reference.md` | Load-on-demand excerpts — responsive diagram markup, dialog lightbox, table-to-cards CSS, image spec table, pre-commit scan |

## How to use

Load `SKILL.md` into your AI tool along with the approved draft, the images or diagrams you have, and the site's stylesheet. Follow up with `website-seo-and-indexing` for article structured data and social cards.

---

## Source and attribution

| Item | Details |
|---|---|
| Source library | [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) |
| Maintained by | [PowerData](https://powrdata.com.au) |
| More context | [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills) |
| Licence | MIT |
