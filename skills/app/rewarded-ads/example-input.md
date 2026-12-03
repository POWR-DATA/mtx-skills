# Example Input

## Context

A cross-platform mobile app lets people watch a rewarded ad to unlock a cosmetic theme. The reward is verified by a serverless function that the ad network calls after the ad completes. The app serves one country and counts a fallback cap of three unlocks per day when ads fail to load.

## Input provided

**Callback:** serverless function; checks the custom data payload and ad unit first, then the signature over the raw query string

**Console behaviour:** the verified callback URL cannot be enabled; the console's Verify URL test reports HTTP 400

**Observed in testing:**

- Every real reward callback is refused at the signature check
- The consent message never appears on the store build being tested
- The fallback cap resets in the middle of the afternoon for users

**Constraint:** the product is live in one country; no changes to the ad network account plan.

**Ask:** make verification, consent testing and the cap behave correctly.

## Notes

The app ships the ads SDK only in a newer build than the one currently in the store.
