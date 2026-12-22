# 2FA Bypass — Tips

9 tips, payloads and methodology notes.

## 2FA verify endpoint that fails open after a few hundred wrong codes (MathWorks)

Test the OTP verification endpoint for fail-open behaviour, not just for a missing rate limit: on MathWorks' login, choosing email 2FA and then submitting random 6-digit codes through Intruder logged the user in after roughly 200+ attempts, with no correct code involved. Fire a bounded burst (200-500) of random codes and watch for a session or redirect instead of a 401. Also probe whether the counter resets when you re-enter the password step, change `sessionId`, or rotate `X-Forwarded-For`.

> Source: https://medium.com/@mehtashobhit98/bypassing-the-2fa-mfa-an-easy-win-9b059bf0ac75

---

## The OTP request response can contain the OTP itself - check mislabeled fields

On this platform, `POST /api/user/auth/get-otp` - called right after submitting an OTP request - returned the one-time code inside a field labelled `date`, along with the password-recovery flow state. Anyone who knew the victim's registered phone number could read the code from the response and set a new password, with no access to the device. Always dump the full JSON of the OTP-generation response, not just the status code: look for extra fields, mislabeled keys, debug objects and values that match the code length. The same flow also allowed unlimited `get-otp` regeneration for a single number - the second half of the bug.

> Source: https://medium.com/@mmaulanaabdullah/how-improper-otp-implementation-could-lead-to-account-take-over-part-2-f23ae12d36bd

---

## If the final reset request does not carry the OTP, the earlier verification was decoration

The reset flow was `POST /api/reset/request-otp {email}` -> OTP emailed -> `POST /api/reset/verify-otp {otp}` -> reset page, but the final `POST /api/reset/password {email, password}` contained no OTP and no token tying it to the verified step. Calling it directly with any registered email - including a victim's - changed that account's password without any OTP. Read the last request of every multi-step flow and check whether it independently proves the earlier steps; when the verified state lives only in the client, the whole gate is bypassable.

> Source: https://medium.com/@mmaulanaabdullah/how-improper-otp-implementation-could-lead-to-account-take-over-part-3-dcd4e85f46a2

---

## The OAuth token endpoint did not care about the OTP: phone plus PIN was enough

The mobile login was phone -> SMS OTP -> PIN -> `POST /mapi/v3/oauth/token {grant_type:"password", gsm, pin, client_id, client_secret}`. The OTP call (`/mapi/v3/check_otp_pass`) only decided whether the app showed the PIN screen; the token request carried no OTP or OTP-derived value, so calling it straight with the phone number and PIN returned a valid `access_token` with the OTP skipped. Find the request that actually issues the session/token and check whether it independently verifies every earlier factor - when the OTP only gates a UI redirect, the 2FA is decorative.

> Source: https://medium.com/@yagizkocer/a-trivial-otp-bypass-based-on-business-logic-abuse-1513872716b0

---

## The remember-me cookie was issued before the OTP was checked

With 2FA enabled, the login POST returned `Set-Cookie: PHPSESSID=...` and then the app asked for the OTP. Refreshing the OTP page returned a second cookie, `REMEMBER_ME=<long random value>`, because the server created the authenticated session/remember-me token as soon as the password matched - before verifying the OTP. Taking that cookie to an already-captured authenticated request (profile update) returned `{"status":true}`, so the account was fully usable without the OTP. Watch the cookies at every step of a 2FA login: if a new session/remember token appears before the code is submitted, replay it against a post-login action.

> Source: https://srahulceh.medium.com/behind-the-scenes-of-a-security-bug-the-perils-of-2fa-cookie-generation-496d9519771b

---

## A four-digit OTP with no lockout on the verification endpoint

The mail OTP was time-limited (about five minutes) but only four digits long, and the endpoint that confirms it had no rate limiting and no lockout - a basic Burp Intruder configuration (4-digit numeric payload, one position) returned the valid code in under five minutes, and the login went through. When an OTP is short, the second factor is only as strong as the throttle in front of it: always check for a lockout counter, a per-account delay, a CAPTCHA or a session-bound challenge, and remember that a 5-minute expiry does not help when 10,000 guesses cost nothing.

> Source: https://cristivlad.medium.com/account-takeover-via-weak-otp-514fc8cee725

---

## The registration OTP could be skipped by editing the response

Registration asks for a phone number and then for the OTP that was sent there. The OTP check is enforced on the client: the server's answer to the verification call is what the front end trusts, and the registration itself goes through without a valid code when that answer is edited. The tester captured the verification response, replaced it with the successful variant, and the account was created without the SMS ever arriving. The check to run on every OTP step: does the server refuse to issue a session when no valid code was presented, or does it only report the outcome? If the second, the whole second factor is decorative - and the same test applies to the login, the change-phone and the change-e-mail steps.

> Source: https://noorhomaid.medium.com/bug-bounty-writeup-2f-otp-bypass-on-registeration-via-response-manipulation-2e53573ffa4c

---

## Email-verification confirmation link mints a session that skips the 2FA checkpoint

The email-VERIFICATION link is a session-minting flow most 2FA batteries never list. Steps: (1) register and receive the confirmation link but do NOT click it yet; (2) enable 2FA BEFORE verifying the email (platforms that gate 2FA on verification will stop you - that negative is the discriminator); (3) log out, then log in - the login flow correctly demands the 2FA code; (4) instead, click the confirmation link from the email: it logs you straight into an authenticated session WITHOUT any 2FA prompt. The verification handler validates the token and mints a session, but the 2FA checkpoint lives only on the login path - the confirmation link bypasses it entirely. Add the unclicked verification email to the session-minting-flow battery (login, OAuth callback, reset, email-change confirm, invite acceptance, 2FA disable - and EMAIL VERIFICATION): after enabling 2FA on any target, walk every link-based entry point you still hold and see which one skips the checkpoint.

> Source: https://medium.com/write-a-catalyst/how-i-bypass-2fa-through-confirmation-link-5bfdd773057a

---

## Archived API responses carrying enrollment QRs - mine the target's OWN domain for base64 image blobs that decode to TOTP seeds

Browsing a public web-archive of a trading platform's login domain (app.target.com wildcard), searching the archived URL list for the keyword 'reset' surfaced an archived API response - a login_reset path with a request_id parameter - not a page but a raw JSON response frozen by the archive. Inside it: a data:image/png;base64 blob. Pasting the base64 into the browser rendered a QR code; decoding it yielded an otpauth://totp/ServiceName:USER?...&secret=... URI - the account's TOTP seed. Because users almost never rotate 2FA setups, an archived enrollment/reset response is a LIVE skeleton key: load the seed into an authenticator, generate valid codes every 30 seconds, and the second factor collapses once the password is known. $1,122 bounty. Complements the third-party-QR-service archive-mining entry in the steps tier of this class (there the secrets sat in an external QR service's indexed URLs): here the TARGET'S OWN API responses were archived because the TOTP-setup/reset endpoints lacked no-cache headers and robots rules - the archive itself became the secret store. Battery: (1) pull the archive's URL inventory for the target's auth/login domains and grep it for reset/login/qr/totp/2fa/setup/enroll keywords; (2) open archived API responses (not just pages) and grep their bodies for data:image and base64 image blobs; (3) render and decode every QR found - check for otpauth:// URIs with secrets; (4) the same pass applies to any cached/indexed copy (Google cache, CDN caches, proxies), not only web archives; (5) remediation framing: TOTP-bootstrap endpoints must send no-store/no-index headers, and historical snapshots must be purged via the archive service's removal request.

> Source: https://bunny0417.medium.com/qr-codes-from-the-past-how-an-archive-broke-two-factor-auth-e6e64bca466e
