# Rate Limiting — Tips

5 tips, payloads and methodology notes.

## Rate Limit Bypass — Ip spoof headers

- X-Forwarded-For
- X-Forwarded-Host
- X-Originating-IP
- X-Fowarded-For
- X-Remote-IP
- X-Remote-Addr
- X-Client-IP
- X-Host
- X-Forwarded
- Forwarded-For
- Forwarded
- True-Client-IP
- Client-IP
- X-Real-IP
- Ali-CDN-Real-IP
- Cdn-Src-Ip
- Cdn-Real-Ip
- CF-Connecting-IP
- X-Cluster-Client-IP
- WL-Proxy-Client-IP
- Proxy-Client-IP
- Fastly-Client-Ip

---

## Bypass IP Rate Limits with X-Forwarded-For

When a WAF or login endpoint rate-limits by source IP, the limit is often keyed on the client IP the edge derives from forwarding headers. After ~10 requests the WAF blocked the real IP; adding `X-Forwarded-For: <random-ip>` to each request restored access. Try the full set — `X-Forwarded-For`, `X-Real-IP`, `X-Original-IP`, `X-Forwarded-Host` — one at a time, and rotate a different value per request (e.g. `X-Forwarded-For: 10.0.0.<n>`). Only X-Forwarded-For worked on the tested target, which tells you the edge trusts that header. This is a rate-limit bypass, not an auth bypass: confirm the underlying action still needs valid credentials.

> Source: https://medium.com/@null.x.b1ty/bypass-rate-limit-via-x-forwarded-for-ea26c7a25a90

---

## No throttle on the forgot-password endpoint: unlimited reset mails to one inbox

The forgot-password form accepted name, e-mail and phone with no rate limit, so the same victim address could be flooded with reset notifications - the "bombing" variant of a missing throttle. The impact is real: the victim's mailbox fills with mail (storage and deliverability hit the service, and the sender pays per message through an email API), the user is flooded with noise, and the reset-mail noise can be used to hide a genuine attack. Check every state-changing endpoint for a 429 or a per-identity counter, and cap the number of messages per e-mail/phone/IP per time window.

> Source: https://allenlopes23.medium.com/yet-another-rate-limit-71257e7b33a2

---

## Bypassing the throttle on an authentication endpoint

Five techniques that beat most login/OTP throttles. Header magic: the limiter often keys on a header it trusts but that you control - `X-Forwarded-For`, `X-Real-IP`, `True-Client-IP`, `Forwarded`, `X-Client-IP`, `CF-Connecting-IP` - so rotating the value per request makes every request look like a new client. CAPTCHA trick: the challenge is often validated separately from the action, so replay the code-validation call and then reuse the token with the real request. Character play: null bytes, trailing dots, case variations, doubled slashes and unicode look-alikes in the identifier often bypass a rate-limit key that is compared as a string. Endpoint exploration: the limiter is usually implemented on the "known" route - try the same action through a versioned path (`/api/v1/login`, `/api/v2/login`), a different method, a trailing slash, a semicolon path parameter or an alternate host. Route modification: rewriting the path (`/api//login`, `/api/./login`, `/api/login/`) often lands on a handler that shares the code but not the limiter.

> Source: https://medium.com/@a13h1/bypass-rate-limits-on-authentication-endpoints-like-a-pro-2054460a43c0

---

## When the rate limiter tracks a client token, mutate the token's mutable fields to mint fresh limiter identities

An OTP/verification-mail endpoint allowed only 5 sends; the usual bypasses (Intruder spam, X-Forwarded-For/X-Original-Host spoofing, %00 null bytes) all failed because the limiter tracked the TOKEN, not the IP. Each request carried `_token=` and an `XSRF-TOKEN` cookie; the XSRF-TOKEN was base64(JSON) containing the request's MAC value. Decoding it, mutating two bytes of the MAC value, re-encoding and resending produced a different response token - the server treated each mutated token as a NEW identity and the 5-request limit reset. Automation: mark the two MAC bytes as Intruder payload positions with a small byte-value list. Battery: (1) when IP/header rotation fails, ask WHAT the limiter keys on - session, CSRF/XSRF token, device ID, or a custom token; (2) decode every base64/JSON cookie or parameter (JWT, XSRF-TOKEN, _token) and look for MUTABLE fields (MAC values, counters, non-signature-protected claims) - if the server does not cryptographically reject the mutation, each variant is a fresh limiter identity; (3) the same lane applies to CSRF bypass where the XSRF token doubles as the request identifier; (4) general rule: any client-supplied value the limiter trusts is a rotation primitive. Distinct from session rotation (rotating the OTP session, see the authentication OTP tip): no new session is needed - the tracked token itself is rewritten in place.

> Source: https://medium.com/@test123cybertest/how-i-got-for-token-based-rate-limit-bypass-4841bbb3051c
