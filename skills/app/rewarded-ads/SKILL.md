---
name: rewarded-ads
description: Add rewarded ads to a mobile app with working consent and server-side verification, covering the consent message that only shows in builds shipping the ads SDK, signature checks over the decoded callback query, the console's Verify URL probe, and per-day caps counted in local market time
author: PowerData
version: 1.0.0
license: MIT
---

# Rewarded Ads

## Purpose

Wire up rewarded ads so that consent is actually shown, rewards are granted only after a verified server-side callback, and daily caps behave the way users expect. The traps sit around the ad call itself: a consent message that never appears on the build being tested, a signature check that passes the console's test and fails on every real callback, a handler that rejects the console's own probe, and a daily cap that resets at the wrong hour.

## When to use

When an app grants something (an unlock, a credit, a theme) for watching a rewarded ad and verifies the reward on a server through server-side verification (SSV). Also when the ad network console refuses to enable the verified callback URL, when real callbacks all fail with HTTP 400 although the console probe passes, or when consent behaves differently between store builds and test builds.

## Inputs expected

Partial inputs are fine.

- The ad network and platforms (Android, iOS) and how the app is built and distributed
- Where the callback is served (edge function, serverless route) and what it grants
- The consent setup in use (the Google UMP SDK and the network's Privacy and messaging settings)
- Any per-day caps or fallbacks, and the timezone of the market the app serves

---

## Guiding principles

- **Test consent on a build that ships the ads SDK.** A published European (GDPR) consent message in the ad network's Privacy and messaging settings only appears in app builds that actually include the UMP and ads SDK. Older store builds without it never show the message, so a "no message" result from such a build proves nothing.
- **Count per-day caps in the app's local market timezone, not UTC.** A cap such as a failed-ad-load fallback limit that is counted in UTC resets mid-day for users. Test the reset at the market's local midnight.
- **Verify the signature over the percent-decoded query.** Google signs everything before `&signature=` after percent-decoding, with a literal `+` kept as `+`. Verifying the raw encoded query fails on real callbacks whose custom data is URL-encoded JSON, while the console's Verify URL probe has nothing to encode, so it still passes and hides the bug.
- **Validate the decoded fields after the signature passes.** Reject repeated keys, keys outside the network's documented set, and any `&`, `=`, `%` or `+` left inside decoded custom fields (custom data and user id), so a re-encoded payload cannot smuggle a second value past the check. The signature check keeps `+` literal; this later field check is what refuses it inside custom fields.
- **Check the signature before the payload, and answer the Verify URL probe with 200.** The console's probe is a genuinely signed callback with no grant payload. A handler that checks the payload or ad unit first returns 400 and the console will not enable the verified URL, so return 200 with no grant for a verified request that lacks a payload, and keep 400 for a missing or bad signature.
- **Register the callback URL without a query string.** The network appends its own parameters, so a query string on the registered URL corrupts the signed message.

## Process

1. **Confirm consent**: install a build that ships the ads SDK and check the consent message appears for a region that requires it.
2. **Define caps**: decide each per-day cap and compute its day boundary in the market's local timezone.
3. **Implement verification**: read the key id and signature from the query, build the signed message from the decoded query before `&signature=`, and verify the signature with the network's published public key.
4. **Order the checks**: signature first, then key, environment and ad unit checks, then the grant. A verified request with no grant payload returns 200 and grants nothing.
5. **Register the URL**: add the bare callback URL in the console and use its Verify URL test.
6. **Test with real shapes**: sign a test callback whose custom data is encoded JSON and confirm it is accepted. Then confirm that a tampered signature, a repeated key, a signature over the raw query, and a raw `+` inside a custom field (correctly signed over the literal `+`) are all refused.

## Output format

1. **Consent check**: build tested, whether it shipped the SDK, and what appeared
2. **Cap definitions**: each cap, its timezone and the day boundary tested
3. **Verification design**: message construction, check order and probe behaviour
4. **Registration**: the URL registered and the console's verification result
5. **Test evidence**: encoded callback, tampered signature, probe and cap reset results

## Quality checklist

- [ ] Consent was tested on a build that ships the ads SDK
- [ ] Per-day caps use the market's local timezone and the reset was tested
- [ ] The signature is verified over the percent-decoded query, with `+` kept literal
- [ ] Repeated keys, unknown keys and special characters in decoded custom fields are refused
- [ ] A signed callback with no grant payload returns 200 and grants nothing
- [ ] The registered callback URL has no query string

## Avoid

- Concluding that consent is broken from a build that does not contain the ads SDK
- Counting daily caps in UTC when the audience lives in one local timezone
- Verifying the raw encoded query because the console probe passed
- Checking the payload or ad unit before the signature, so the console's probe returns 400
- Registering a callback URL that already carries a query string

## Example usage

> "Our rewarded ad unlocks a theme. The console will not enable the verified callback URL and says it returned 400, and in testing every real reward callback is rejected at the signature check. Consent also never shows on the store build we are testing. Fix the verification and tell us how to test consent properly."

---

_Source: This skill is sourced from the [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) library. Learn more at the [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills)._
