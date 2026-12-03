---
name: branded-link-qr-service
description: Build a permanent branded short-link and QR code service on a static host — 302 indirection, a source-controlled link registry, generated redirect config with CI drift checks, and validated QR generation
author: PowerData
version: 1.4.0
license: MIT
---

# Branded Link QR Service

## Purpose

Design and operate a branded short-link + QR service where every printed QR encodes a permanent `go.<domain>/<path>` URL that 302-redirects to a changeable destination. The output is a source-controlled link registry, a generated redirect config with a CI drift check, deterministic QR artefacts, and a validation report proving each QR encodes the permanent link — not the destination.

## When to use

Apply **before anything is printed** — business cards, flyers, signage, product labels, event collateral — whenever a QR or short URL will outlive the page it currently points at. Also use when:

- Adding per-person QR codes (employee business cards) that must survive staff and URL changes
- A printed QR already points at a destination that has to move
- Introducing a link registry so redirects stop being hand-edited in hosting config
- Hosting the redirect layer on a static host such as Azure Static Web Apps (`staticwebapp.config.json` routes) — or on Azure Container Apps when SWA domain binding is broken

## Inputs expected

Partial inputs are fine — infer sensible defaults and state them.

- The branded link host (default: a `go.<domain>` subdomain) and the static host it runs on
- The list of links: slug/path → current destination, plus who owns each
- Whether per-person routes are needed (`/card/<person-slug>`) and any existing generic routes to keep as aliases
- QR output formats required (SVG for print, PNG for screens) and any styling constraints
- Where the registry and generator should live in the repo (default: `config/branded-links.json`, `scripts/`)

---

## Guiding principles

- **Indirection is the whole point — never encode the destination in the QR.** The printed QR encodes a permanent `go.<domain>/<path>` URL that 302-redirects to a CHANGEABLE destination. Never use 301 — the destination must stay movable without reprinting; a cached 301 makes the printed link permanent in the worst way. In practice printed artwork has stayed final through three failed hosting attempts and a platform switch because only the 302 target and infrastructure changed.
- **Give the QR path and the human-typed path different routes, and register both.** `/qr/<campaign>` for the code and `/<campaign>` for what people type, redirecting with `?src=qr` and `?src=url` respectively, so scans and typed visits are distinguishable downstream. A campaign registered only as `/<slug>` has no QR route: `/qr/<slug>` silently falls through to the catch-all and 302s to the home page, so an assumed QR path looks like it works. List both paths per campaign in the registry and test the exact path you plan to print.
- **A source-controlled registry is the single source of truth.** Keep `config/branded-links.json` (or equivalent) as the only place a link is defined, generate the deployed redirect config from it with a script, and never hand-edit the generated routes.
- **The generator needs a CI `--check` mode.** `--check` rebuilds the config in memory and compares it semantically (CRLF-safe — parse, don't diff bytes) against the committed file, so the pipeline fails if the generated config drifts from the registry.
- **Printed routes are immutable contracts.** Use a scalable per-person convention `/card/<person-slug>` for employee business-card QRs, and keep any earlier generic `/card` as a permanent 302 compatibility alias — once printed, a route is never deleted or repurposed: change its 302 destination, and when terminology changes add the new path as an alias while keeping the old one live (e.g. `/adviser` added, `/consultant` kept).
- **Generate QR codes deterministically from the command line and commit them.** Python: `segno.make_qr(url, error='m')` — dependency-free and reproducible; its `boost_error` (on by default) raises the error-correction level as high as fits WITHOUT increasing the symbol version. Node: `npx -y qrcode -t svg -e Q -q 4 -d "<RRGGBB>FF" -l "FFFFFFFF" -o <name>.svg <url>` (and `-t png -w 1200` for proofs), producing brand-colour and pure-black colourways of the identical code. SVG is the print master and PNG the proof; keep the quiet zone, print at least about 2 cm, and test-scan a proof before sign-off.
- **Always independently decode the generated QR.** Decode with `pyzbar` or OpenCV and assert it decodes to EXACTLY the branded URL; then assert the redirect destination string appears in neither the SVG nor the PNG — proving the QR encodes the permanent link, not the mutable destination.
- **Encode bare paths.** A static `redirect` route on Azure SWA does not forward the query string, so put any UTM/tracking on the destination side of the registry, never in the printed URL.
- **Only green-light print when a fresh `curl` of the exact encoded URL returns the redirect over a valid certificate** (and `openssl s_client -servername` shows the right CN); until then layout work can proceed on the final artwork but nothing goes to the printer. A phone scan showing an "unsecure"/certificate warning right after adding the CNAME is `ERR_CERT_COMMON_NAME_INVALID`: DNS already reaches the edge but the hostname is not yet bound — expected, not a DNS mistake.
- **Azure Container Apps is a working escape hatch when Static Web Apps domain binding is broken.** It validates domains through its own `asuid.<host>` TXT plus CNAME, issues free managed certificates, offers Australia East, and scales to zero for near-zero cost. Running the official `caddy` image with the Caddyfile injected through a Secret-type volume means no custom image, no registry and no build step; a whole rescue took about 90 minutes. Trade-off vs SWA: Caddyfile routing, real logs and region choice, at the cost of a cold start on the first scan after idle, image-version upkeep, and routing config living outside `staticwebapp.config.json` (mitigate by embedding the Caddyfile in the Bicep so routes stay in source control). See *ACA escape hatch* in [`reference.md`](reference.md).
- **Extend the route convention to profile variants, with the same permanence rule.** Alongside `/card/<person-slug>` for business cards, use `/profile/<person-slug>-<variant>` for alternate profile pages. A QR printed on a PDF carries exactly the same contract as one printed on a card: the go-link never changes, only its registry destination. A variant that carries a QR must be a public (unlisted, `noindex`) page — a 404-blocked private page cannot be a QR destination.
- **Keep `minReplicas: 1` on any redirect host.** With `minReplicas: 0` the container scaled to zero after about five idle minutes and the next visitor waited roughly 10 seconds on a blank screen (system log: replica scheduled, image pulled in 3 s, container started about 10 s after the request), which made a first social-media click look broken. It costs a few dollars a month at idle rates; measure cold starts with `az containerapp logs show --type system`.
- **Caddy `redir /early ...` matches the exact path only.** `/early-adopters`, `/earlybird` and `/qr/early/extra` correctly fall through to the catch-all — but test those near-miss paths whenever a new short path shares a prefix with an existing one. Before editing, confirm the live Caddyfile matches the committed one and that the new path is currently unclaimed (it should hit the catch-all).
- **Roll a redirect-config change through a pinned revision, not in place.** Diff the live secret against the committed Caddyfile, `caddy validate` it and run it locally testing every route, then switch to Multiple revision mode and pin 100% traffic to the current revision before PATCHing in a new one. Secrets are app-level, so an old revision re-reads the new secret on its next cold start — the pre-validation, not the old revision, is what actually protects rollback. See *Zero-downtime ACA rollout* in [`reference.md`](reference.md).
- **After returning to Single revision mode, Container Apps deactivates the old revision itself** within about a minute, so an explicit `revision deactivate` straight after returns `RevisionAlreadyInRequestedState`. That is harmless — check `revision list --all` rather than treating the error as a failure.
- **Decode generated QR artwork independently, with a control.** Decode the PNG with a separate library (`jsqr` plus `pngjs` in Node), assert it equals the exact encoded URL, and decode an existing known-good code alongside it as a control. Then follow the full chain on production from the decoded URL through the 302 to the landing page, rather than trusting the generator's input.
- **A code missing from the registry fails silently, and an installed app can bypass the redirect.** A short code that is not in the redirect registry falls back to the homepage and still returns 200, so printed and social codes look fine while sending people to the wrong place; check every live code with a no-follow request and assert a non-homepage target. On Android with the app installed, any path under a declared app-link prefix opens the app at its default screen and skips the web redirect, so such links need in-app handling or a path outside the prefix.

## Process

1. **Choose the link host** — a `go.<domain>` subdomain, deployed as its own static site (on Azure SWA, a subfolder SWA with its own deploy token; see the `static-website-hosting` skill).
2. **Define the route convention** — `/card/<person-slug>` for people, short nouns for campaigns, `/qr/<x>` (→ `?src=qr`) alongside `/<x>` (→ `?src=url`); list any legacy generic routes (`/card`) to retain as 302 aliases.
3. **Create the registry** — one entry per link: `path`, `destination`, `status: 302`, `owner`, `notes`, and `aliases` where a legacy path must keep working; every campaign lists both `/qr/<x>` and `/<x>`.
4. **Write the generator** — reads the registry, emits the host's redirect config (e.g. `staticwebapp.config.json` `routes` with `redirect` + `statusCode: 302`); supports `--check` for CI.
5. **Wire the CI check** — run the generator in `--check` mode on every push/PR; fail on drift.
6. **Generate QR artefacts** — `segno` or `npx qrcode` per link, saved as SVG (print master) and PNG (proof), brand-colour and black colourways, file-named by slug; commit them.
7. **Validate** — decode each artefact and assert exact-URL match; grep the SVG/PNG for the destination string and assert absence; record results.
8. **Deploy and verify live** — confirm `302` + correct `Location` for every path, including aliases and the exact path you plan to print (a 302 to the home page means it fell through to the catch-all), over a valid certificate (`openssl s_client` CN); test-scan a printed proof.
9. **Operate** — to move a destination, edit the registry, regenerate, deploy. Never touch a printed path.
10. **Roll config changes safely** — validate locally, pin traffic to the current revision, PATCH a new `revisionSuffix`, test it on its own FQDN, shift traffic, test the live domain twice, then return to Single mode.
11. **Verify artwork by decoding it**, with a known-good control, and follow the redirect chain on production before print sign-off.

## Output format

1. **Route convention and registry schema** — path pattern, alias policy, registry fields
2. **Registry file** — the complete `config/branded-links.json`
3. **Generator script** — build + `--check` behaviour, and the CI step that runs it
4. **Generated redirect config** — the emitted routes (302, no 301)
5. **QR artefacts** — per link: filename, format, EC level, symbol version
6. **Validation report** — decode result per artefact, destination-absence check, live 302 check
7. **Operating notes** — how to change a destination; what must never change

## Quality checklist

- [ ] Every printed QR encodes `go.<domain>/<path>`, never a destination
- [ ] All redirects are 302 — no 301 anywhere in the generated config
- [ ] Registry is the only source; generated config is never hand-edited
- [ ] Generator `--check` runs in CI and compares semantically (CRLF-safe)
- [ ] Per-person routes follow `/card/<person-slug>`; legacy generic routes kept as 302 aliases
- [ ] QR generated with `segno` (`error='m'`, `boost_error` left on) — deterministic and reproducible
- [ ] Each artefact decoded independently and asserted equal to the exact branded URL
- [ ] Destination string absent from every SVG and PNG
- [ ] Printed URLs are bare paths (no query strings); every campaign registers both `/qr/<x>` and `/<x>`, carrying `?src=qr` / `?src=url` on the destination side
- [ ] Live `302` + `Location` verified over a valid certificate for every path and alias, and a proof test-scanned, before print sign-off
- [ ] If SWA domain binding is wedged, the host is served from ACA + Caddy with routes embedded in Bicep
- [ ] `minReplicas: 1` on the redirect host; cold-start behaviour checked in system logs
- [ ] Near-miss paths tested for every new short path that shares a prefix
- [ ] Live secret diffed against the committed Caddyfile and `caddy validate`d before any rollout
- [ ] New revision tested on its own FQDN before traffic shifts; live domain tested twice after
- [ ] QR artwork decoded independently against a control and the production chain followed end to end
- [ ] Any QR-carrying profile variant is a public unlisted `noindex` page, not a blocked one
- [ ] Every live code is checked with a no-follow request and resolves to a non-homepage target, and app-link prefixes do not swallow short-link paths

## Avoid

- Encoding the destination URL directly in a QR — it can never be changed once printed
- Using 301 for branded links — browsers and crawlers cache it, freezing the destination
- Hand-editing the deployed redirect config — the registry must generate it, and CI must prove it did
- Byte-diffing generated config in `--check` — CRLF differences cause false failures; parse and compare
- Renaming or removing a route that has been printed — add aliases instead
- Trusting the generator without decoding the artefact — verify with `pyzbar`/OpenCV every time
- Putting UTM/query parameters in the printed URL — a static redirect drops them; attach them to the destination
- Printing before the live redirect returns `302` with the right `Location` over a valid certificate — a post-CNAME `ERR_CERT_COMMON_NAME_INVALID` means the hostname is not yet bound, not that DNS is wrong
- Repurposing a printed route when terminology changes — add the new path as an alias and keep the old one live
- Leaving `minReplicas: 0` on a short-link host — the first click after idle looks broken
- Assuming a prefix collision: `redir` matches exact paths, but test the near misses anyway
- Assuming `/qr/<slug>` exists because `/<slug>` does — the catch-all 302s it to the home page, which looks like success
- Editing the live secret in place without validating and pinning traffic first
- Treating `RevisionAlreadyInRequestedState` after returning to Single mode as a failure
- Pointing a printed QR at a page that is 404-blocked to the public
- Trusting the generator's input instead of decoding the artwork you are about to print

## Example usage

> "We're printing business cards for four staff and a flyer for a product page. I want each QR to go to a permanent `go.example.com` link I can repoint later, hosted on our Azure Static Web App, with the links kept in a JSON file and CI checking the redirect config. Generate the QRs and prove they encode the short link, not the destination."

---

_Source: This skill is sourced from the [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) library. Learn more at the [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills)._
