# messaging/v1 amendment A2: WhatsApp through the Twilio Sandbox (29 Nov 2026)

**Basis:** CHAT-57 (Meta locked the new WhatsApp Business Account, error 131031, until business verification; the demo sends through the Twilio WhatsApp Sandbox), CHAT-53 (real sends only to friends who agreed, on fictional farmers), L5_MESSAGING_CONTRACT_v1 §4–§5 and amendment A1. Everything A1 fixes stays unless this amendment says otherwise.

## A2.1 One provider at a time
- `KN_WA_PROVIDER` chooses the provider behind the `WHATSAPP` channel: `meta` (default, amendment A1) or `twilio` (this amendment).
- With `twilio`, the Meta settings are not used for sending. If the Twilio settings are missing or malformed, the channel is **unavailable** (422 `CHANNEL_NOT_AVAILABLE`); it never falls back to Meta.
- Attempts keep `channel = WHATSAPP`. The provider's message ID (Twilio `SM…`) is stored in `provider_message_id`, so statuses, replies and the effective status work as in A1.

**Server settings** (environment only, never git or chat):
- `KN_TWILIO_ACCOUNT_SID`: `AC` followed by 32 hex characters;
- `KN_TWILIO_AUTH_TOKEN`: secret, put on the server by the owner;
- `KN_TWILIO_FROM`: the sandbox sender, `whatsapp:+<digits>`;
- `KN_TWILIO_WEBHOOK_URL`: the public URL of the webhook below, exactly as Twilio calls it (it is part of Twilio's signature).

## A2.2 Sending
`POST /instructions/{id}/send` with `channel: WHATSAPP` and provider `twilio`, in order:
1. Channel not configured: 422 `CHANNEL_NOT_AVAILABLE`.
2. The existing checks: `INSTRUCTION_BLOCKED`, `ALREADY_SENT`, idempotency; `OUTCOME_UNKNOWN` (never resend after an unknown outcome).
3. Template not `REVIEWED`: 409 `TEMPLATE_UNREVIEWED`.
4. **Exact text:** the variant's fingerprint must still equal the one stored at preparation, and the prepared text must be 1 to 1600 characters (Twilio's limit); else 409 `TEMPLATE_MISMATCH`. The text sent is the prepared text itself, character for character; there is no provider template, so line breaks are allowed and a reviewed version 1 text can be sent.
5. The send-time eligibility re-check (consent, contact, language, commitment). A blocker gives a `BLOCKED` attempt and no call.
6. One call `POST https://api.twilio.com/2010-04-01/Accounts/<SID>/Messages.json` (HTTP Basic with SID and token; form fields `From`, `To = whatsapp:<E.164>`, `Body`, `StatusCallback = KN_TWILIO_WEBHOOK_URL`; 10 s timeout):
   - 2xx with a `sid`: attempt `QUEUED` with that ID;
   - 4xx: `FAILED`, `PROVIDER_REFUSED`, with Twilio's numeric `code` only (no provider text); a new attempt is allowed;
   - anything else (5xx, timeout, no connection, no `sid`, unreadable answer): `FAILED`, `PROVIDER_OUTCOME_UNKNOWN`; a resend is refused.
- The number goes only to Twilio and is never logged.

## A2.3 Webhook `POST /api/v1/webhooks/twilio`
- Accepted only with a valid `X-Twilio-Signature`: base64 HMAC-SHA1, keyed with the auth token, of `KN_TWILIO_WEBHOOK_URL` followed by every form parameter as name and value, sorted by name; compared in constant time. Otherwise 401 and nothing is stored. Without the settings: 503 `CHANNEL_NOT_AVAILABLE`.
- The answer is an empty TwiML document (`<Response/>`, `text/xml`), so Twilio replies nothing to anyone.
- **Status callback** (has `MessageStatus`): `sent`, `delivered`, `read` become events `SENT`, `DELIVERED`, `READ`; `failed` and `undelivered` become `FAILED` with Twilio's `ErrorCode`; `queued`, `accepted`, `sending` give the outcome `INTERIM_IGNORED` and store nothing; anything else is `UNRECOGNISED_STATUS`. The event time is the time of receipt (Twilio sends none). Matching, FPO isolation, duplicates and the never-backwards rule are A1.1's.
- **Inbound message** (has `Body` and no `MessageStatus`): handled by A1.3's rules, with `From = whatsapp:+<digits>` as the sender, `MessageSid` as the provider message ID and `OriginalRepliedMessageSid` as the reply context. Unknown numbers are only counted (D3).
- The website proxy forwards `X-Twilio-Signature` unchanged (the BUG-013 lesson).

## Exclusions
Twilio Content templates and a production WhatsApp sender on Twilio (needs Meta business verification as well), media, more than one sender, opt-out keywords. The sandbox's 24-hour session is a provider limit, reported to the user by the provider's error code, not modelled.
