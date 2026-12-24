# Headless Browser Review Screenshots

Capture trustworthy laptop and phone screenshots of web pages with headless Edge or Chrome over the DevTools protocol.

## What this skill does

Guides an agent to produce review screenshots that match what a reader sees: true phone-width emulation via `Emulation.setDeviceMetricsOverride`, numeric overflow checks, and full-page captures with lazy images loaded and no sticky header stamped mid-page. It also closes the real headless browser at the end of each run, so the next capture does not reuse a stale cache.

## When to use it

- An agent needs phone-width screenshots of a local or preview page
- Checking a layout change for horizontal overflow at 360 or 390 px
- Full-page screenshots show blank image boxes or a repeated header
- Screenshots keep showing old scripts or styles after a change

## Example use cases

- Capture a new article page at 360, 390 and 1440 px and report any page wider than its viewport
- Compare two header mock-ups with first-screen captures at laptop and phone size
- Diagnose why every screenshot still shows yesterday's footer script (an orphaned headless browser)
- Produce a full-page content check of a long page with lazy-loaded figures

## Files in this folder

| File | Description |
|---|---|
| `SKILL.md` | Full skill definition |
| `README.md` | This file |
| `example-input.md` | Example input for this skill |
| `example-output.md` | Example output produced by this skill |
| `reference.md` | Load-on-demand excerpts — browser launch flags, CDP capture script outline, `Browser.close` clean-up |

## How to use

Load `SKILL.md` into your AI tool with the URL to capture, the widths you need, and whether you want first-screen or full-page shots. Pair it with `technical-article-publishing` or `static-website-config-and-csp` when reviewing layout changes.

---

## Source and attribution

| Item | Details |
|---|---|
| Source library | [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) |
| Maintained by | [PowerData](https://powrdata.com.au) |
| More context | [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills) |
| Licence | MIT |
