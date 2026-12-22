# Rate Limiting — Techniques

12 step-by-step write-ups.

## Rate Limit Bypass — Bypass techniques

**Target:** N/A (reference: personal security KB)

1. Add IP spoof header (try 127.0.0.1, 127.0.0.2, 0.0.0.0)
2. Double X-Forwarded-For header
3. Switch HTTP method: POST → GET (no limits on GET)
4. Change URL case: /Login vs /login
5. Add / at end of URL
6. Append null bytes: %00, %0d%0a, %0d, %0a, %09, %0C, %20
7. Add random parameter: ?fake=1
8. Gmail + and . trick for email variants
9. Change API version: /v2/ → /v1/
10. Change body encoding: form → JSON → XML
11. Change request method: POST → PUT
12. Race condition
13. IP rotation with Burp IP Rotator extension
14. Change User-Agent, cookies
15. Dot-slash variations: /./, /../, %2e/
16. Query string noise: ?cb=xxx, ?random=xyz
17. Remove X-Recaptcha-Token and add X-Disabled-Recaptcha: 0
18. 429 → 403 bypass: change status code

Root cause: N/A (reference technique, no target context)

---

## No rate limit on the login page: a valid brute force worth $1,000

**Target:** improvmx.com

**Severity/Bounty:** USD 1000

1. Start from the program's out-of-scope list: "no rate limit" is not excluded, so it is fair game.
2. Test the sensitive endpoints first - password reset, password change, team invites - all are protected here.
3. Move to the main login form, capture one login request and replay it with a wordlist in Burp Intruder.
4. There is no lockout, CAPTCHA or throttling: every attempt is answered, so a valid credential pair can be brute-forced.
5. Confirm with a bounded run (a handful of accounts at a low rate) - the missing control is the finding, not the recovered password.
6. Report through the program's form and include the attempt count and response timings as evidence.
7. Accepted and paid $1,000 about a month later.
Root cause: The login endpoint applies no rate limiting, lockout or CAPTCHA, so unlimited password guesses are possible against any account.

> Source: https://medium.com/@mehtashobhit98/my-first-un-expected-digit-bounty-for-an-un-expected-vulnerability-b44933d6ebda

---

## Cognito ConfirmForgotPassword brute force: LimitExceededException bypassed with X-Forwarded-Host: 127.0.0.1

**Target:** Tomorrowland account portal (my.tomorrowland.com) via Cognito

**Severity/Bounty:** Not stated

1. The reset flow posts straight to Cognito: `POST /` with `X-Amz-Target: AWSCognitoIdentityProviderService.ConfirmForgotPassword` and body `{"ClientId":..., "Username":..., "ConfirmationCode":"865732", "Password":...}`.
2. Send it to Burp Intruder and brute-force `ConfirmationCode`.
3. After enough attempts Cognito answers `LimitExceededException` - "Attempt limit exceeded, please try after some time."
4. Add `X-Forwarded-Host: 127.0.0.1` and rotate `X-Forwarded-For`/client IP values per request - the limit resets and the brute force continues.
5. A valid code is found, the password is reset and the account is taken over.
6. Report the missing throttling on the app's Cognito proxy and the trust of client-supplied forwarding headers.
Root cause: The reset flow proxies Cognito calls without its own attempt throttling and lets client-supplied forwarding headers (X-Forwarded-Host / X-Forwarded-For) reset Cognito's rate-limit bucket, so the six-digit confirmation code can be brute-forced.

> Source: https://medium.com/@shamimahamed666070/account-takeover-with-rate-limit-bypass-f28c5089a1eb

---

## Account takeover via password-reset rate-limit bypass with duplicate X-Forwarded-For headers

**Target:** private program

**Severity/Bounty:** -> (full account takeover)

1. Password reset verifies a 6-digit numeric code emailed to the user; POST /reset returns 429 Too Many Requests once the per-IP limit is hit.
2. Resend the request with TWO X-Forwarded-For headers: X-Forwarded-For: 1.1.1.1 and X-Forwarded-For: 2.2.2.2.
3. Change the IP value in the second X-Forwarded-For header on every request - the rate limit never triggers.
4. Brute-force the 6-digit code and reset any user's password - account takeover of arbitrary accounts.

Root cause: Rate limiter keys on a spoofable client-IP header (last X-Forwarded-For value) instead of the account/session, allowing unlimited reset-code guesses.

> Source: https://medium.com/@kerstan/account-takeover-through-rate-limit-bypass-bug-bounty-tuesday-01229168dd89

---

## No rate limit - infinite comments on a victim's private post via the IDOR write

**Target:** public sports/exercise program

**Severity/Bounty:** accepted

1. The comment-creation endpoint is reachable for private posts via IDOR - the UI never shows the post, but the intercepted request works.
2. Send the comment request to Intruder: payload type null payload, payload option continue indefinitely.
3. Comments are created without any limit on the victim's private post.

Root cause: The comment-creation endpoint has no rate limiting and (via the IDOR) no privacy check on the target post.

> Source: https://medium.com/@youssifm.raghib/no-rate-limit-in-comments-with-idor-d8904f3db588

---

## Missing rate limit on create-group bypasses the 10-group cap into storage-exhaustion DoS

**Target:** cryptocurrency exchange (private, responsible disclosure)

**Severity/Bounty:** $200

1. Explore the main domain as a regular user; note the create-group-and-invite-friends feature with a limit of 10 groups per user.
2. Intercept the create-group request in Burp, load it into Intruder and fire it 200+ times with null payloads.
3. There is no rate limit: 200+ groups are created, bypassing the 10-group business cap.
4. Demonstrate impact for the report: each group consumes server memory/storage (e.g. 10,000 groups x 10 KB = 1 GB of garbage), leading to application-level DoS / performance degradation.

Root cause: The create-group endpoint enforces the per-user group limit only through UI flow, with neither a rate limit nor a server-side re-check of the group count.

> Source: https://medium.com/@abhishek8602314652/this-cryptocurrency-exchange-paid-me-200-for-reporting-vulnerability-in-their-website-6755b38702a8

---

## No rate limit on email-verification and forgot-password OTP codes - mass mailing

**Target:** public bug bounty program

**Severity/Bounty:** P4

1. Target the email-verification code request and the forgot-password verification code request.
2. Load each request into Burp Intruder with null payloads and fire a burst.
3. No rate limit: the mailbox receives a huge number of verification / password-reset codes in seconds.
4. Report as mass mailing (email bombing) - accepted P4.

Root cause: The OTP/verification issuance endpoints have no per-account or per-IP rate limiting, allowing unlimited mail generation.

> Source: https://medium.com/@p.ra.dee.p_0xx01/bug-no-rate-limiting-on-email-verification-leads-to-huge-mass-mailing-p4-b72c666d6e56

---

## No rate limit on OTP verification - 6-digit codes brute-forced on register and reset flows

**Target:** redacted.com (register + reset password flows)

**Severity/Bounty:** -> (any account takeover)

1. Register an account; the confirmation email link embeds the code and email in the URL: /out/register/codeverify?email=<you>&code=418690 - the code is only 6 digits.
2. The verify step has NO reCAPTCHA and no rate limit: send the request to Burp Intruder and brute-force the 6-digit code - every wrong code returns 401, the correct one returns 200.
3. The same pattern exists on password reset: /out/resetpass/change?email=<victim>&code=<6-digit> - brute-force the code there too.
4. With the reset code found, set a new password: takeover of any account whose email you know.

Root cause: The OTP verification endpoints (registration and password reset) enforce neither rate limiting nor captcha, allowing full brute-force of the 6-digit code space.

> Source: https://medium.com/@jeetpal2007/how-i-approach-account-takeover-due-to-no-rate-limit-on-otp-10a7fe056184

---

## CloudFlare Error 1015 rate-limit bypass - URL case change defeats the rate rule ($100)

**Target:** example.com (IIS/ASP.NET behind CloudFlare)

**Severity/Bounty:** $100

1. Hit the rate-limited endpoint until CloudFlare returns Error 1015 (You Are Being Rate Limited) - the rule now blocks the exact URL.
2. Change the case of one or more characters in the URL path: https://www.example.com/web/Participant/profile/ChangePassword.aspx -> https://www.example.com/web/Participant/profile/changepassword.aspx.
3. The backend web server (IIS) routes URLs case-INSENSITIVELY, so the application serves the same page - but CloudFlare's rate-limit rule matches the URL case-SENSITIVELY, so the new casing is not counted against the limit.
4. The rate limit is fully bypassed: unlimited password-change (or other protected) attempts become possible, enabling account brute-force / email bombing at will.
5. Generalize: whenever an edge/WAF rule keys on the URL, test path case variations, and any other normalization difference between the edge matcher and the origin router (encodings, trailing dots/slashes, double slashes).

Root cause: The CloudFlare rate-limiting rule matches the request URL case-sensitively while the origin server resolves paths case-insensitively, so recasing the path reaches the same application route outside the rule's counter.

> Source: https://medium.com/@mdnafeed3/bypassing-cloudflare-error-1015-you-are-being-rate-limited-f25f4e8f7bb2

---

## IP-rotation login brute-force - TOR/VPN defeats the 5-attempts-per-IP limit on the way to ATO

**Target:** banking/insurance forum program (undisclosed)

**Severity/Bounty:** -> (triaged)

1. Observe the login rate limit: 5 unsuccessful attempts per IP trigger a 15-minute ban (the UI shows the attempt counter).
2. Burn the 5 attempts deliberately to capture the ban response as evidence.
3. Connect through a VPN (e.g. urban VPN extension) - a new IP resets the counter ('You have used 1 out of 5 login attempts').
4. For the PoC, open the TOR browser: every request exits through a different circuit, so every attempt registers as a fresh IP - unlimited password attempts against any username.
5. For real-time impact demonstrations, use the Burp IP-rotator extension backed by AWS (rotating egress IPs per request).
6. Result: unlimited login brute-force -> account takeover; submitted and triaged within a week.

Root cause: The login rate limiter counts attempts per source IP only, so rotating egress IPs (TOR/VPN/proxies) resets the counter and removes the brute-force cap entirely.

> Source: https://medium.com/@Ajakcybersecurity/how-i-bypassed-rate-limiting-to-account-takeover-1df722a527d5

---

## resendWorkspaceInvite has no limiter - the sibling mutation the rate limit forgot

**Target:** SaaS workspace application (GraphQL)

**Severity/Bounty:** -> (unlimited invite emails)

1. Intercept the workspace-invite POST (GraphQL mutation sendWorkspaceInvite) and replay it in Repeater - observe the rate-limiting error.
2. Go back to the BROWSER and perform the flow by hand: after sending an invite, the button changes to 'Resend invite' - click it and watch the request.
3. The resend uses a DIFFERENT mutation: resendWorkspaceInvite - send that one to Repeater instead.
4. Replay resendWorkspaceInvite repeatedly: no rate limit exists on the resend path - the target mailbox receives an unlimited stream of invite emails (email bombing / harassment vector).
5. Technique: wherever a send/create action is rate-limited, enumerate its sibling operations (resend, reinvite, retry, forward) in the UI - the limiter is usually wired to only the primary mutation.

Root cause: Rate limiting was implemented on sendWorkspaceInvite but never on the resendWorkspaceInvite mutation, leaving unlimited email dispatch through the resend path.

> Source: https://medium.com/@duncanochieng682/an-impactful-no-rate-limiting-bug-29eb5158fd14

---

## Plus-prefix phone canonicalization - rate limit keyed on the raw string

**Target:** private Bugcrowd program (example.com)

**Severity/Bounty:** $150 (SMS bombing to a single number)

1. Recon (JavaScript analysis) surfaces POST /api/messaging-external/send-app-download-sms - sends the app download link via SMS; JSON body {"number":"1234567890"}.
2. The first request succeeds; a second request to the SAME number returns 403 - the rate limit keys on the phone number.
3. Changing the number succeeds again (the limiter is per-number, not per-account or per-IP).
4. The bypass: prepend a plus sign - {"number":"+1234567890"} succeeds - the SMS gateway canonicalizes the plus away (same recipient) while the limiter sees a different string.
5. Scale it: {"number":"++1234567890"}, then Intruder incrementing one plus per request - unlimited SMS delivered to the SAME number (SMS bombing).
6. Technique: (1) when a rate limiter keys on a raw identifier string, test every canonicalization variant the downstream gateway normalizes away: plus prefixes on phone numbers, 00 international prefix, spaces and dashes, country-code forms, email case and +tags; (2) the mismatch is between the limiter (exact string match) and the SMS/mail gateway (canonicalization) - each variant is a fresh key for the same recipient; (3) confirm the recipient is truly unchanged (the message still arrives at the original number) before claiming the bombing impact.

Root cause: The SMS endpoint's rate limiter counted requests per exact phone-number string while the SMS gateway canonicalized plus prefixes away, allowing unlimited messages to the same recipient by varying the string representation.

> Source: https://medium.com/@mr_ayyan/rate-limit-bypass-150-d4fecc05d31b
