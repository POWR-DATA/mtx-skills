# Example output

## 1. Capture plan

| Shot | Size | Type |
|---|---|---|
| `sensor-ingestion-1440.png` | 1440×900 | Viewport (first screen) |
| `sensor-ingestion-390.png` | 390×844, mobile | Viewport (first screen) |
| `sensor-ingestion-360-full.png` | 360 wide, mobile | Full page (content check) |

The phone widths use `Emulation.setDeviceMetricsOverride` with `mobile: true` over the DevTools protocol, because `--window-size` cannot lay out below about 500 px. That limit is why the earlier "phone" shots came out at desktop width.

## 2. Screenshots

Saved to the scratch folder: `sensor-ingestion-1440.png`, `sensor-ingestion-390.png`, `sensor-ingestion-360-full.png`. The websocket client was installed with `pip install --target <scratch>\pylib`, leaving the project's virtual environment untouched.

## 3. Overflow report

| Width | `scrollWidth` | Result |
|---|---|---|
| 390 | 390 | OK |
| 360 | 412 | **Overflow**: the comparison table is 412 px wide and needs the stacked-card layout below 640 px |

## 4. Load check

Before the full-page capture, the script scrolled the page in 844 px steps and then waited until all 7 non-empty images reported `complete` with `naturalWidth > 0`. The empty lightbox `<img>` was excluded. The diagrams are present and the sticky header appears only at the top.

## 5. Clean-up

The stale footer came from orphaned headless Edge processes still holding the debug port from earlier runs. Killing the launcher had not stopped them. I closed them, and this run ended with `Browser.close` sent over the `/json/version` websocket; no `msedge` process remains on port 9222. The footer in the new captures is the fixed version.
