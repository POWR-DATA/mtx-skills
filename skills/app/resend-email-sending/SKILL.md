---
name: resend-email-sending
description: Operate Resend as an application's email provider — API key and domain scoping, marketing vs transactional stream separation, and Svix-signed delivery webhooks with automatic suppression
author: PowerData
version: 1.4.0
license: MIT
---

# Resend Email Sending

## Purpose

Set up Resend for application email sending without the account-structure and verification traps: API keys scoped so they can actually send, domains consolidated where DKIM allows them to live, marketing separated from transactional mail so one stream cannot sink the other, delivery webhooks verified and acted on so the list stays clean, and send paths guarded against double-sends and bulk abuse.

## When to use

When wiring Resend into an app for the first time, when a send returns a 403 authorisation error, when planning dev/prod or marketing/transactional domain structure, when adding bounce/complaint handling, or when adding a one-off or caller-addressed send path. For Resend as Supabase auth SMTP specifically (confirm/reset emails), use `supabase-auth-email`; for campaign content and warm-up, use `marketing-email-campaign`.

## Inputs expected

Partial inputs are fine.

- The sending domain(s) and which mail is transactional vs marketing
- The Resend team/account layout (or the intent — one team vs split dev/prod)
- Where webhooks will land (e.g. a Supabase edge function) and where the suppression list lives

---

## Guiding principles

- **An API key sends only from domains verified in ITS OWN team.** A key scoped to a specific domain 403s with "This API key is not authorized to send emails from `<other-domain>`" — create an "All domains" key (or one covering every sending domain) for services that send from more than one.
- **A sending domain can be verified in only ONE Resend account at a time.** The `resend._domainkey` DKIM value is single-valued, so consolidate all sending into one team rather than splitting dev/prod across separate accounts — the second account can never verify the same domain.
- **Send from subdomains, never the root.** Transactional/auth mail goes from a sending subdomain such as `mail.<domain>`, and marketing from its own (e.g. `marketing.<domain>`), so a cold-list reputation hit can't sink password-reset or confirmation deliverability — standard stream separation (Mailgun/SendGrid/Postmark all recommend it). The org-level DMARC record at `_dmarc.example.com` automatically covers subdomains via DMARC's org-domain fallback — no per-subdomain DMARC record is needed.
- **A `mail.<domain>` sending subdomain needs four records at the parent zone:** one DKIM TXT at `resend._domainkey.mail`, two CNAMEs at `send.mail` and `rsend.mail` (return path and tracking, values from the Resend dashboard), and a DMARC TXT at `_dmarc` with `v=DMARC1; p=none` to start monitoring before tightening. A registrar TTL of 3600 is fine. Confirm the records resolve on a public resolver (e.g. Google DNS) before pressing verify.
- **Resend delivery webhooks are Svix-signed — verify them properly.** Compute HMAC-SHA256 over `${svix-id}.${svix-timestamp}.${rawBody}` using the base64-decoded secret (strip the `whsec_` prefix), base64-compare against each `v1,<sig>` entry in the `svix-signature` header, and reject events older than ~5 minutes.
- **Deploy the webhook function with `verify_jwt = false`** — Resend sends no JWT, so a Supabase edge function behind the JWT gateway never receives the event; the Svix signature is the authentication.
- **Auto-suppress on `email.bounced` and `email.complained`.** Write the address to the suppression list the moment the event verifies, and enforce the list at send time — a clean list is the cheapest deliverability asset.
- **Make one-off transactional sends idempotent.** For a send that must happen once per recipient (e.g. a first-action thank-you), pass a deterministic `Idempotency-Key` per recipient (e.g. `thankyou-<user-id>`) and claim the send row atomically before calling Resend, so retries and catch-up runs cannot double-send. Run catch-ups through the normal send function path, one attempt per recipient.
- **Validate a caller-supplied recipient as exactly one address.** Arrays or comma lists passed straight through to Resend let one request email about 50 people. Claim per-resource and per-sender send caps atomically in the database, and only after validation passes, so a refused send does not use up an attempt.
- **Send test emails to Resend's test inbox, never to a real person's address.** Address them to `delivered+<tag>@resend.dev`: it exercises the full send path, the tag tells test runs apart, and it protects the domain's reputation and the owner's inbox.
- **Reference the logo as a hosted HTTPS image, not an inline cid attachment.** A logo attached inline by cid can show as broken alt text in a phone mail app, especially in dark mode. Give the hosted image explicit width and height, and a white background so it stays readable in dark mode.
- **Pick the region deliberately, and do not name a single country for overseas processing.** Resend offers only N. Virginia, Ireland, Sao Paulo and Tokyo (no Sydney), so for Australian senders choose Tokyo as the nearest. Even so, Resend delivered an Australian project's mail through Amazon SES in `ap-northeast-1` (Tokyo), not the US — visible in the reverse DNS of every sending IP in the DMARC reports. Word a privacy policy's overseas-processing line as "the United States and other countries" rather than naming one, and read the reverse DNS if you need to know where mail actually egresses.

## Process

1. **Plan the account layout** — one Resend team for all sending; list every domain/subdomain and which stream (transactional vs marketing) it carries.
2. **Choose the region and verify domains** — Tokyo for Australian senders; `mail.<domain>` (transactional/auth) and `marketing.<domain>`, each with its DKIM TXT, `send`/`rsend` CNAMEs, and DMARC starting at `p=none`; confirm org-level DMARC covers the subdomain via fallback (no new `_dmarc` record).
3. **Create keys deliberately** — an "All domains" key for multi-domain senders; note which service holds which key and what it may send from.
4. **Stand up the webhook** — endpoint (e.g. edge function) with `verify_jwt = false`; implement Svix verification exactly (id.timestamp.rawBody, decoded secret, v1 comparison, 5-minute window).
5. **Wire suppression** — on verified `email.bounced`/`email.complained`, insert into the suppression list; enforce it in every send path.
6. **Guard each send path** — validate any caller-supplied recipient as a single address, then claim send caps atomically; give one-off sends a deterministic `Idempotency-Key` and an atomically claimed send row.
7. **Test end to end** — addressed to `delivered+<tag>@resend.dev`, never a real person: a send from each domain with each key (expect the 403 on any mis-scoped key), a webhook event verified and suppressed, a suppressed address refused at send time, a multi-recipient request rejected, a retried one-off send delivered once, and the logo checked in a phone mail app in dark mode.
8. **Confirm the real egress region** from reverse DNS on the sending IPs in DMARC aggregate reports before writing any data-residency claim.

## Output format

1. **Account/domain map** — team, domains, streams, DMARC coverage note
2. **Key register** — each key's scope, holder service, and permitted domains
3. **Webhook implementation** — verification steps, `verify_jwt` setting, event handling
4. **Suppression flow and send guards** — table, insert triggers, send-time enforcement; recipient validation, send caps, idempotency keys
5. **Test results** — per-domain send, 403 scoping check, verified event, suppression round-trip, guard checks

## Quality checklist

- [ ] All sending consolidated in one Resend team; no domain split across accounts
- [ ] Region chosen deliberately (Tokyo for Australian senders; there is no Sydney region)
- [ ] Transactional/auth on `mail.<domain>`, marketing on its own subdomain; DKIM TXT, `send`/`rsend` CNAMEs and DMARC records resolve publicly; DMARC fallback confirmed
- [ ] Keys scoped to cover every domain their holder sends from ("All domains" where needed)
- [ ] Webhook verifies the Svix signature over `id.timestamp.rawBody` with the decoded secret and rejects stale events
- [ ] Webhook function deployed with `verify_jwt = false`
- [ ] Bounces and complaints auto-suppress; suppression enforced at send time
- [ ] One-off sends carry a deterministic per-recipient `Idempotency-Key` and claim the send row atomically before calling Resend
- [ ] Caller-supplied recipients validated as exactly one address; per-resource and per-sender caps claimed atomically after validation
- [ ] Test sends go to `delivered+<tag>@resend.dev`, never a real person's address
- [ ] Logo is a hosted HTTPS image with explicit width, height and a white background, not an inline cid attachment
- [ ] Privacy-policy wording for overseas processing is provider-accurate ("the United States and other countries"), not a guessed single country

## Avoid

- A domain-scoped key for a service that sends from two domains — it 403s on the second
- Splitting dev/prod into separate Resend accounts sharing a domain — DKIM is single-valued; the second account cannot verify it
- Accepting the default region without checking, or looking for a Sydney region that does not exist
- Sending cold marketing from the domain that carries password resets — one complaint wave hits both
- Adding a per-subdomain DMARC record "to be safe" — the org-domain fallback already covers it
- Trusting webhook payloads without Svix verification, or verifying with the raw `whsec_` string undecoded
- Leaving the webhook behind the JWT gateway — Resend sends no JWT and every event bounces at the gate
- Retrying or backfilling a one-off send without an idempotency key and a claimed send row — recipients get it twice
- Passing a caller-supplied `to` straight through — an array or comma list turns one request into a bulk send
- Charging a send cap before validation — a refused send uses up the caller's attempt
- Sending tests to a real person's inbox, which risks the domain's reputation and the owner's inbox; use the `resend.dev` test inbox
- Attaching the logo inline by cid, which phone mail apps can show as broken alt text, especially in dark mode
- Assuming a US-headquartered email provider sends from the US — check the sending IPs' reverse DNS before making a data-residency claim

## Example usage

> "Our app sends confirmations from `example.com` via Resend and we're adding a marketing stream. Sends from the new subdomain are failing with a 403, and we want bounce handling into our Supabase suppression table. Set up the domains, keys and webhook properly."

---

_Source: This skill is sourced from the [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) library. Learn more at the [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills)._
