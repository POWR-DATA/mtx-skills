# Rewarded Ads

Add rewarded ads to a mobile app with working consent and server-side verification, covering the consent message that only shows in builds shipping the ads SDK, signature checks over the decoded callback query, the console's Verify URL probe, and per-day caps counted in local market time.

## What this skill does

Rewarded ads fail in quiet ways. Consent looks broken because the tested build never shipped the SDK, a signature check passes the console test but rejects every real callback, a handler refuses the console's own probe so the verified URL cannot be enabled, and a daily cap resets in the middle of the day. This skill gives the order of checks and the tests that catch each one.

## When to use it

- Granting an unlock or credit for a rewarded ad and verifying it server-side
- The ad console will not enable the verified callback URL
- Real callbacks fail at the signature check although the console probe passes
- Consent behaves differently between store builds and test builds
- A per-day ad cap resets at the wrong time

## Example use cases

- Fix a verifier that checks the raw encoded query instead of the percent-decoded one
- Let a handler answer the console's signed probe with 200 and no grant
- Move a failed-load fallback cap from UTC days to the market's local day

## Files in this folder

| File | Description |
|---|---|
| `SKILL.md` | Full skill definition |
| `README.md` | This file |
| `example-input.md` | Example input for this skill |
| `example-output.md` | Example output produced by this skill |

## How to use

Copy `SKILL.md` into your AI tool as an instruction or system prompt. Provide where the callback is served, what it grants, the consent setup and the caps in use, then follow the structured output.

---

## Source and attribution

| Item | Details |
|---|---|
| Source library | [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) |
| Maintained by | [PowerData](https://powrdata.com.au) |
| More context | [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills) |
| Licence | MIT |
