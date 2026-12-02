# Example Output

## 1. Consent check

| Item | Result |
|---|---|
| Build tested before | Older store build, no ads SDK, so no consent message was possible |
| Build tested now | Newer build that ships the UMP and ads SDK |
| Outcome | Consent message appeared for a region that requires it |

## 2. Cap definitions

| Cap | Timezone | Day boundary tested |
|---|---|---|
| Failed-load fallback, 3 per day | The market's local timezone | Reset confirmed at local midnight, not mid-afternoon |

## 3. Verification design

1. Build the signed message from the percent-decoded query before `&signature=`, keeping a literal `+` as `+`.
2. Verify the signature first. Missing or bad signature returns 400.
3. A verified request with no grant payload returns 200 with no grant. This is the console's probe.
4. For a real payload, check key, environment and ad unit, then grant.
5. Reject repeated keys, unknown keys and `&`, `=`, `%` or `+` left in decoded custom fields, after the signature has been verified.

## 4. Registration

The bare callback URL was registered with no query string. The console's Verify URL test now passes and the verified URL can be enabled.

## 5. Test evidence

| Check | Result |
|---|---|
| Signed callback with percent-encoded JSON custom data | Accepted and granted |
| Signed callback with a raw `+` inside custom data (signature valid over the literal `+`) | 400, no grant |
| Signature computed over the raw encoded query | Refused |
| Tampered signature | 400, no grant |
| Console probe (signed, no payload) | 200, no grant |
| Repeated key | 400, no grant |
