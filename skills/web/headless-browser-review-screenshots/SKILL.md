---
name: headless-browser-review-screenshots
description: Capture trustworthy review screenshots of web pages with headless Edge or Chrome over the DevTools protocol, covering true phone-width emulation, overflow checks, closing the real browser so stale caches are not reused, and full-page captures without stamped sticky headers or blank lazy images
author: PowerData
version: 1.0.0
license: MIT
---

# Headless Browser Review Screenshots

## Purpose

Produce laptop and phone screenshots of a local or preview site that show what a reader would actually see, so layout decisions and regression checks are made on accurate evidence. It drives headless Edge or Chrome over the DevTools protocol (CDP) rather than relying on window sizes or command-line screenshot flags.

## When to use

- An agent needs phone-width screenshots of a page for the owner to review
- Checking a layout change for horizontal overflow at 360 or 390 px
- Full-page captures come out with the header repeated mid-page or images missing
- Screenshots keep showing old scripts or styles after a change

Use it during development and PR review. For a deployed URL whose headers block framing, or for a final check, the owner's own phone screenshot is still the stronger evidence.

## Inputs expected

- The URL to capture (local preview server or PR preview)
- Target widths (e.g. 1440×900 laptop, 390×844 and 360×800 phone)
- Whether a full-page or first-screen (viewport) capture is needed
- The browser available (Edge or Chrome) and whether packages can be installed

## Guiding principles

- **Emulate the device; do not shrink the window.** Headless Edge/Chrome will not lay out below roughly 500 px with `--window-size`, and an iframe wrapper rendered blank. Launch with `--remote-debugging-port` and call `Emulation.setDeviceMetricsOverride` (width 360 or 390, `mobile: true`, a `deviceScaleFactor`).
- **Install the websocket client into a scratch folder.** `pip install --target <scratch>/pylib websocket-client` keeps the project's environment untouched; add that folder to `sys.path` in the capture script.
- **Check overflow numerically.** After emulation, compare `document.documentElement.scrollWidth` with the target width: anything wider is horizontal overflow, even if the screenshot looks fine.
- **Close the real browser with `Browser.close`.** Terminating the `msedge` launcher process leaves the real headless browser running on the debug port, and the next capture silently reuses its stale cache, showing old scripts (87 orphaned processes accumulated). At the end of every run, send `Browser.close` over the websocket from `/json/version`.
- **Make full-page shots load everything first.** `captureBeyondViewport` shots show a sticky header stamped mid-page and lazy images as blank boxes. Scroll the page in steps, wait until every `img` is complete with a non-zero `naturalWidth` (excluding intentionally empty ones such as a lightbox image), then capture.
- **Use viewport-only captures for layout decisions.** What matters is what a reader sees before scrolling; full-page shots are for checking content, not for choosing between layouts.
- **Expect a deployed site to refuse framing.** Production `frame-ancestors` / `X-Frame-Options` headers block iframe tricks; CDP emulation of the page itself is unaffected.

## Process

1. **Start the target** — a local preview server or the PR preview URL.
2. **Launch the browser headless** with `--remote-debugging-port=<port>` and a throwaway `--user-data-dir` in the scratch folder.
3. **Connect** — read the page target from `http://127.0.0.1:<port>/json`, open its websocket.
4. **Emulate** — `Emulation.setDeviceMetricsOverride` for each width, then `Page.navigate` and wait for load.
5. **Check overflow** — evaluate `scrollWidth` against the width and record any page that overflows.
6. **Prepare full-page captures** — scroll in steps, then wait for every non-empty `img` to report `complete` and `naturalWidth > 0`.
7. **Capture** — `Page.captureScreenshot`, viewport-only for layout reviews, `captureBeyondViewport` for content checks.
8. **Close the browser** with `Browser.close` via the `/json/version` websocket, and confirm no headless process remains on the port.

See [`reference.md`](reference.md) for the capture script outline.

## Output format

1. **Capture plan** — URL, widths, viewport or full-page for each shot
2. **Screenshots** — file names by page and width
3. **Overflow report** — `scrollWidth` vs width per page, with any offenders
4. **Load check** — confirmation that lazy images loaded before full-page captures
5. **Clean-up** — confirmation that `Browser.close` ran and no orphaned processes remain

## Quality checklist

- [ ] Phone widths produced by `Emulation.setDeviceMetricsOverride` with `mobile: true`, not `--window-size`
- [ ] `scrollWidth` checked against each width
- [ ] Full-page captures scrolled through and waited on every non-empty image
- [ ] Layout comparisons use viewport-only captures
- [ ] `Browser.close` sent at the end of the run; no headless processes left on the debug port
- [ ] Websocket client installed into a scratch folder, not the project environment

## Avoid

- Shrinking the headless window to get a phone layout, or wrapping the page in an iframe
- Killing the launcher process and assuming the browser has gone
- Trusting a screenshot taken by a browser that may have survived a previous run
- Full-page captures straight after navigation, with lazy images still unloaded
- Choosing between layouts from full-page screenshots
- Installing capture dependencies into the project's own environment

## Example usage

> "Take phone screenshots at 360 and 390 px of the new article page on the local preview, tell me if anything overflows sideways, and give me first-screen captures of the two header options at laptop and phone size."

---

_Source: This skill is sourced from the [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) library. Learn more at the [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills)._
