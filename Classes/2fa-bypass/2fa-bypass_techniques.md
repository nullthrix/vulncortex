# 2FA Bypass — Techniques

27 step-by-step write-ups.

## 2FA Bypass via OAuth Account Migration

**Target:** external bug bounty program (target.com, anonymised SaaS; OAuth "Sign in with [APP]" migration flow)

**Severity/Bounty:** Duplicate (marked dup, no bounty)

1. Registered an email/password account at target.com/cloud/login and enabled TOTP 2FA on it with an authenticator app.
2. Confirmed every classic 2FA bypass on the normal login flow failed.
3. Clicked "Sign in with [APP]" using the same email as the existing account, reaching the "Account already exists… You can migrate your account to OAuth" prompt.
4. Sent POST /api/OAuth/migration with {"id":"1234","password":"password"}; the server replied 200 "Migration completed successfully!" with a data.token and never asked for the TOTP code.
5. In that session opened Account Settings, clicked "Unlink OAuth account", and set a new password to convert the account back to password authentication.
6. Went to Security Settings and disabled 2FA using the new password; 2FA was stripped without any authenticator confirmation.
Root cause: the OAuth migration endpoint authenticated on password alone and issued a full session without enforcing the account's existing 2FA requirement.

> Source: https://sudohunt.medium.com/2fa-bypass-via-oauth-account-migration-9722cdcc8b10

---

## 2FA bypass by flipping need2FA to false in the login response

**Target:** Bug bounty target (redacted)

**Severity/Bounty:** Not stated

1. Log in with valid credentials on an account that has 2FA enabled and capture the response.
2. The response carries `need2FA: true` and the client then asks for the OTP.
3. Intercept the response and change the flag to `need2FA: false` before forwarding it.
4. The client proceeds as fully authenticated - the 2FA gate lives in the response body the user controls.
Root cause: The server decides 2FA only through a client-read flag and hands out the session before the second factor is verified, so tampering with the flag skips the challenge.

> Source: https://medium.com/@nireshpandian19/my-first-and-second-bugs-are-2fa-bypass-1f6fd823b467

---

## MFA bypass by manipulating the OTP response body or status code

**Target:** Multiple bug bounty targets (P1 class)

**Severity/Bounty:** P1

1. Walk the MFA flow: submit a wrong OTP and capture the verification response, which is typically `{"success":false}` or `{"otp":"..."}`.
2. Response-body manipulation: intercept and change `success:false` to `success:true` (or add `verified:true`) before the client reads it - if the client only checks that field, you are in.
3. Status-code manipulation: change `401 Unauthorized` to `200 OK`; some front-ends treat any 200 as verified.
4. Also try: drop the OTP parameter entirely, send an empty/array value, reuse an old valid OTP, and brute-force because there is no rate limit.
5. Confirm by reaching an authenticated page or API with the tampered response.
Root cause: The server returns the verification verdict to the client and the client decides whether to proceed, so tampering with the response bypasses the factor; the real fix is issuing the session only after server-side verification.

> Source: https://medium.com/the-gray-area/p1-bug-bounties-multi-factor-authentication-bypass-ca040180ab3f

---

## Facebook 2FA bypass: no rate limit on Instagram's contact-point code verification (Meta Accounts Center)

**Target:** Meta - Instagram Accounts Center, linked Facebook account

**Severity/Bounty:** Not stated (BountyCon 2022, highest personal bounty)

1. Open the Meta Accounts Center (Instagram settings -> personal details) where an email/phone can be added to both the Instagram and the linked Facebook account.
2. Intercept the flow: `POST /api/v1/fxcal/get_native_linking_auth_blob/` returns an encrypted authproof token that is required for the next steps.
3. Add the *victim's* already-confirmed Facebook mobile number as a contact point: `POST /api/v1/bloks/apps/com.bloks.www.fx.settings.contact_point.add.async/` - the server sends a 6-digit code to that number.
4. Intercept the verification call `POST /api/v1/bloks/apps/com.bloks.www.fx.settings.contact_point.verify.async/` with the `pin_code` value and send it to Intruder.
5. There is no rate limit or lockout on the verify endpoint. Wrong codes return "Wrong code: That code didn't work..."; the correct code returns a longer response - brute-force all 1,000,000 values (bounded, at the program's allowed rate) and detect the hit by response length.
6. Confirming the phone on the attacker's Instagram account binds the victim's number there; the same contact point is used for Facebook 2FA recovery, so the victim's second factor is now controlled by the attacker - 2FA bypass.
7. Report the missing rate limit with the Intruder evidence.
Root cause: The contact-point verification endpoint has no rate limiting or attempt cap, so a 6-digit SMS/email code can be brute-forced and an attacker can bind a victim's phone/email to their own account, defeating 2FA.

> Source: https://medium.com/pentesternepal/two-factor-authentication-bypass-on-facebook-3f4ac3ea139c

---

## npmjs.com login-verification bypass: the email-revert link logged in without the OTP

**Target:** npmjs.com (GitHub) - profile email change + login verification

**Severity/Bounty:** Not stated (rewarded)

1. Map the auth flow first: every login sends a verification code to the registered email, so the login is effectively email-OTP 2FA.
2. Look at the email-change feature: the profile email can be changed **without re-entering the password**, and mails go to both the old and the new address.
3. The mail to the old address contains a revert link of the form `https://npmjs.com/verify/{token}`; the mail to the new address contains a verify link with the same shape.
4. Change the account email to an address you control, then try to log in: the system says it sent the verification code to the new (still unverified) address and blocks the login.
5. Now click the *revert* link from the old address - it lands on the login page.
6. Enter your credentials there: the app logs you in **without asking for the verification code** and reverts the email change.
7. So the revert path is a login path that skips the OTP - report the missing password confirmation on email change plus the verification bypass on the revert flow.
Root cause: The email-change revert flow authenticates the user and skips the login verification code, so anyone who can trigger an email change can log in without the OTP.

> Source: https://cyberxplore.medium.com/we-hacked-github-for-a-month-8c7da41fb614

---

## Reset code fixed per account plus no attempt limit: brute-forcing a 5-digit code reset any account

**Target:** E-commerce site (redacted)

**Severity/Bounty:** Not stated

1. Register two test accounts and request a password reset on each: the form asks for email and new password, then a 5-digit code mailed to that address.
2. Request the reset twice on the same account - the same code arrives both times (80585, then 80585). A second account returns its own fixed code (81100 twice). The code is static per account, not per request.
3. That makes codes predictable: accounts created in the same batch sit in a narrow numeric range (in the write-up roughly 80100-85000).
4. Start a reset for the victim account, intercept the code-verification request and run Intruder over the estimated range.
5. A 200 response identifies the code; set a new password and log in as the victim - full account takeover, including orders and stored data.
6. Report both defects: the code never rotates per request and there is no attempt throttling.
Root cause: The password-reset code is a static 5-digit value per account and the verification endpoint has no attempt limit, so the code can be brute-forced inside a predictable numeric range.

> Source: https://medium.com/@Diegoeducacao404.../aquisi%C3%A7%C3%A3o-de-conta-por-padroniza%C3%A7%C3%A3o-excessiva-na-redefini%C3%A7%C3%A3o-de-senha-fafe88cbf81e

---

## Brute-forcing the Instagram signup SMS code, linking the account to Facebook, and letting Accounts Center transfer the phone disabled the victim's 2FA ($25,300)

**Target:** Facebook / Instagram (Meta bug bounty)

**Severity/Bounty:** $25,300 (Meta researcher conference, 2023)

1. `POST /api/v1/accounts/send_signup_sms_code/` on `i.instagram.com` with the victim's phone number (signed_body with phone_id, phone_number, guid, device_id, waterfall_id) - the victim receives a signup code.
2. `POST /api/v1/accounts/create_validated/` with the same phone number and `verification_code`: the endpoint has no effective rate limit, so brute-force the code and create an Instagram account bound to the victim's phone number (worth ~$3,000 on its own).
3. Log in as the attacker's Facebook account and open Accounts Center -> add account -> link the newly created Instagram account (both attacker-controlled).
4. Because the phone number was already confirmed on Instagram, Accounts Center transfers it to the Facebook account center without re-verification.
5. Add that phone number to the attacker's Facebook profile: Facebook removes it from the victim's account, which silently disables the victim's SMS-based 2FA.
6. With the victim's password (from a breach/credential stuffing) the login now completes without any second factor - full ATO. Report the missing rate limit plus the cross-product trust in the transferred contact point.
Root cause: The signup-code endpoint lacked rate limiting, and Accounts Center treated a phone number confirmed on a linked Instagram account as verified for Facebook, moving it off the real owner's account and silently disabling their 2FA.

> Source: https://medium.com/@androhub/bypass-two-factor-authentication-of-facebook-accounts-25-300-56a58e350a87

---

## Ten 2FA bypasses on one program: DELETE /2fa/disable, PUT /2fa/enable, a login that issued a token with check=true, a leaked twoFactorAuthCode and no rate limit

**Target:** 0xm5awy.com bug bounty program

**Severity/Bounty:** High (ten separate second-factor bypasses)

1. Map the whole 2FA surface first: `POST /api/user/authenticate` (code submission), `PUT /2fa/check-email`, `PUT /2fa/confirm`, `PUT /2fa/enable`, `DELETE /2fa/disable`, plus the profile payload `GET /api/@me`.
2. No code needed to switch 2FA off: `DELETE /2fa/disable` with only the session cookie returns `204 No Content`, and the account page then shows 2FA as disabled.
3. The UI asks for a code, the API does not: intercept `PUT /2fa/check-email {"provider":"google"}` and re-send it to `/2fa/enable` with the same body - 2FA is cancelled without any verification.
4. Response tampering: the call that should ask for a code answers `401`; in Burp's response interceptor change the status line to `200 OK` and clear the body - the front end continues and fires the disable request.
5. The OTP check itself is optional: `POST /authenticate {"login":...,"password":...,"trustedDevice":"string","ip":"string","check":true}` returns `{"token":"eyJ0eXAi...","refreshToken":"..."}` while the second factor is still pending - use that token directly.
6. `GET /api/@me` returns the `twoFactorAuthCode`; feed it to `/2fa/enable` or `/2fa/confirm` to set up, switch or cancel 2FA at will.
7. No rate limit on the code check: `POST /api/user/authenticate {"authCode":"485200","method":"email","username":"..."}` accepts unlimited guesses - run a small bounded Intruder cluster over 4-6 digit codes until one returns 200.
8. Method binding is loose: after switching the method to email, `PUT /2fa/confirm {"provider":"google","confirmationCode":"376516"}` still accepts the old Google Authenticator method - swap the provider back.
9. Recovery path: changing the account email re-points email-based 2FA at the new address - change the email, request the cancellation code for that address, and cancel 2FA with it.
10. Report each pattern separately (missing server-side code verification on the lifecycle endpoints, missing rate limit on OTP verification, a client-side-only gate) - each one alone disables or replaces the second factor.
Root cause: The 2FA lifecycle endpoints trusted the session alone and never required a valid code, the OTP verification had no rate limit, and the login endpoint issued a token while a second factor was still pending.

> Source: https://0xm5awy.medium.com/10-2fa-bypasses-discovered-on-a-single-program-and-page-422652a14fa

---

## The 2FA enrolment request never bound the phone number to the challenge, so the factor could be pointed at the attacker's own number

**Target:** Gaming company (bug bounty)

**Severity/Bounty:** High (second factor taken over)

1. Enrol 2FA on a test account and walk the requests in Repeater: one request asks the server to send the 6-digit code to the phone number and comes back with a `challenge` value; the next request submits the code together with that `challenge`.
2. The verification block clearly checks the `challenge` and the `code` values - but the `phonenumber` parameter sent in the same request is never validated against the challenge.
3. So: change only the phone number in that request to a number you control, keeping the challenge and the code intact, and send it.
4. The server accepts it and the 2FA factor is now attached to the attacker's phone - the account page shows the new number as the enrolled one.
5. Confirm the binding server-side (the factor still works with the new number), then restore your own account state.
6. Report: enrolment must bind the phone number into the challenge server-side, otherwise the second factor is only as strong as an unvalidated parameter.
Root cause: The 2FA verification checked the challenge and the code but ignored the phone number in the same request, so the second factor could be re-pointed at an attacker-controlled number.

> Source: https://medium.com/@akostak/2fa-simple-bypass-4f0dd5b671dd

---

## The login endpoint mailed the OTP to whatever phone number the request carried, so the code arrived on the attacker's phone

**Target:** OTP login on a web application (bug bounty)

**Severity/Bounty:** Critical (account takeover)

1. The login flow is two-step: the phone number is submitted, an OTP is generated and sent by SMS, then the code is submitted to finish the login.
2. Intercept the code-request call in Burp: `POST /login/generateCode` with `tel_no=<number>&csrf_token=<token>`.
3. Enter the TARGET's phone number in the UI, but replace the value in the request body with YOUR number before sending it.
4. The OTP is generated and delivered to the number in the request, not to the account's registered number - your phone rings.
5. Now submit the login with the target's phone number plus the OTP you received: the server matches the code, and the session belongs to the target account.
6. Report with both requests side by side - the server must look the number up from the session/account, never from the request body.
Root cause: The OTP request trusted the phone number supplied in the request body instead of the number registered to the account, so the second factor was delivered to the attacker.

> Source: https://medium.com/@katmaca2014/account-takeover-via-business-logic-40b45bfa11c4

---

## Dropping `/code` from the password-reset API path set a new password with no OTP at all

**Target:** exam.me password reset flow (bug bounty)

**Severity/Bounty:** $500 (2FA bypass on the reset flow)

1. Start the reset: `https://exam.me/en/passwords/new` sends an OTP to the mailbox, and after entering it the client posts the code to `https://exam.me/en/passwords/<token>/code` and is moved to the 2FA confirmation page.
2. Intercept that confirmation request and note the path: the OTP verification lives in the `/code` segment of the URL.
3. Strip the `/code` segment from the path and put the new credentials in the JSON body instead (`password` and `password_confirmation`).
4. Send it: the server answers success and the new password is now active - no OTP was ever checked, because the request never went through the code-verification action.
5. Log in with the new password (owner-side proof) and report.
6. Takeaway: when a flow is split into URL-segment actions (`/code`, `/confirm`, `/verify`), each action must authorise the token server-side - dropping the segment must not skip the check.
Root cause: The password-reset API derived its behaviour from the URL segment, so removing the `/code` segment routed the request to an unprotected handler that accepted a new password without verifying the OTP.

> Source: https://infosecwriteups.com/bypassing-2fa-for-password-reset-by-request-manipulation-500-bug-3c6ed909322f

---

## The password check before adding a security key was enforced only by the response the frontend read

**Target:** Microsoft bug bounty program (single-page scope)

**Severity/Bounty:** P3 / $750

1. The account page lets you add a hardware security key, and it asks for the current password first. A wrong password answers `401 Unauthorized` with `{"success":false}`.
2. Read the page's JavaScript: the frontend only decides what to show based on that response - status code and body - and no server-set cookie or nonce marks the response as genuine. If the frontend does not get an answer within seven seconds it prints "Incorrect Password".
3. So edit the response in Burp (or with an extension): change the status line to `200 OK` and the body to `{"success":true}`, and return it inside the seven-second window.
4. The frontend now believes the password was confirmed, and the key registration (or removal) request is sent - and the server accepts it: the tester could register or remove 2FA keys on the account without ever knowing the password.
5. Report with the two responses side by side and the timing detail. The fix is a server-side proof of the password (a short-lived nonce or a re-auth token bound to the session) and an authorization check on the key-registration endpoint itself.
Root cause: The password re-check before a second-factor credential could be added or removed was only enforced in the browser through the response it received, so the credential-management request went through with no valid password proof.

> Source: https://infosecwriteups.com/breaking-barriers-unmasking-the-easy-password-validation-bypass-in-security-key-registration-4cb0d8103a93

---

## The 2FA code request carried the mailbox in its body, so a low-privilege request could make the admin's code arrive elsewhere

**Target:** TeamPass 3.0.10 (password manager)

**Severity/Bounty:** High (2FA bypass to an administrator account)

1. Create two accounts: one with limited access and one with administration rights.
2. Log in as the limited user, request the 2FA code, and save that request in Burp.
3. Log in as the administrator and request the 2FA code - but before sending it, replace the request body with the saved one from step 2.
4. The server mails the code to the address in the body, which is now the attacker's own mailbox, while the session being authenticated is the administrator's.
5. Read the code from your inbox, submit it on the administrator's login and you are in as admin: the second factor proved nothing about the account being opened.
6. The root cause is that the identity for the second factor travels in the request instead of being taken from the authenticated session - report it that way, with both requests.
Root cause: The two-factor code request carried the recipient identity in the request body instead of deriving it from the account being authenticated, so the code for a privileged login could be delivered to the attacker.

> Source: https://medium.com/@developer_1991/bypassing-2fa-authentication-in-teampass-system-f3184fe8589d

---

## Racing the MFA challenge produced an API token without the code

**Target:** Integration platform (private programme, $500)

**Severity/Bounty:** $500 (MFA bypass by race condition)

1. On the integrations page, the "Generate Token" button starts an MFA challenge for creating a personal access token: `POST /api/integrations/personal_access_tokens` with a JSON body.
2. Send that request and the server answers with the MFA step; only after the code is verified is the token issued.
3. Fire the same request in parallel (or repeat it while the challenge is still open): the token-creation branch runs before the MFA verification branch, and a token is issued without any code.
4. The tester also noticed a second limit on the same flow - only ten API keys per account - and the race defeated that as well.
5. Verify by using the issued token against the API, then report with the two requests (the one that should trigger MFA and the one that returned the token).
6. The fix: the MFA verification must happen inside the token-creation transaction, not in a separate step that can be raced, and the flow must be idempotent per challenge.
Root cause: The MFA verification for API-token creation was a separate step from the token creation, so the two could be raced and a token issued without the second factor.

> Source: https://medium.com/@a13h1/500-mfa-bypass-by-race-condition-176421462902

---

## The GraphQL API had its own session tokens, and they skipped the MFA step entirely

**Target:** Application with GraphQL and MFA (bug bounty)

**Severity/Bounty:** $600 plus a bonus

1. With MFA enabled, the application's own requests to the GraphQL endpoint carried session tokens that were issued before - or without - the second factor.
2. Confirm it from the client side: log in, let the MFA prompt appear, and use the InQL scanner extension to enumerate the GraphQL queries. One of them answers with the account's data (and one of them accepts writes) without any MFA having been completed.
3. The same session also let the attacker change the e-mail, the username, the mobile number and the payment details - the PII and the money fields were all editable through the GraphQL API.
4. The reason is architectural: the REST endpoints enforced MFA, the GraphQL layer had its own token handling and did not.
5. Report it with the two requests (the REST call that says "unauthorized" and the GraphQL call that answers) and the fields that could be read and written.
6. The lesson to carry: every new API surface of an application has to be checked against the session policy of the old ones - MFA, device binding and token scope all have to be enforced in the shared layer, not per endpoint.
Root cause: The GraphQL API issued and accepted its own session tokens without enforcing the MFA step, so the second factor could be skipped for reading and modifying account and payment data.

> Source: https://securitycipher.com/2024/02/19/simple-mfa-bypass-graphql/

---

## X-Forwarded-For rotation resets the TOTP rate limit - 1,000,000 requests to brute-force 2FA

**Target:** api.secret-cloud.com (dashboard.secret-cloud.com)

**Severity/Bounty:** -> (reported, accepted)

1. Enable 2FA on your own account and capture the verification request: POST /auth/totp/verify with Bearer JWT and body {"code":"000000"}.
2. Send a few wrong codes - the server returns 429 Too Many Requests with Retry-After: 3599 (rate limit active on the endpoint).
3. Add X-Forwarded-For: 127.0.0.1 to the request - the rate limit resets: the response returns to 401 Unauthorized instead of 429 (the limiter keys on the spoofable header).
4. When 429 returns, increment the header value: X-Forwarded-For: 127.0.0.2, then .3, and so on - each new IP frees the limit again.
5. Brute-force the 6-digit TOTP with Burp Intruder using a rotating XFF payload (200,000+ requests in the author's proof) - 2FA fully bypassable for any account.
6. Header battery for the same class: X-Originating-IP, X-Forwarded-For, X-Remote-IP, X-Remote-Addr, X-Client-IP, X-Host, X-Forwarded-Host, and double X-Forwarded-For headers (HackTricks rate-limit-bypass list).

Root cause: The TOTP verification rate limiter keys on the client-supplied X-Forwarded-For header instead of the connection IP, so rotating the header value resets the counter and permits unlimited OTP brute-force.

> Source: https://imwaiting18.medium.com/i-sent-1-000-000-requests-to-a-server-dcb6b41d5d7f

---

## SESSID forged from the request's own PIDM and WEBID - the OTP session cookie you can build yourself

**Target:** web login system of a major organization (confidential)

**Severity/Bounty:** OTP verification bypass (approved)

1. Log in with username/password; the flow stops at the OTP verification page.
2. Inspect the OTP verify POST: the request body carries two parameters - PIDM (a numeric id) and WEBID (a short alphanumeric token).
3. Decode the session cookie the server issues on the login page: SESSID is literally base64(WEBID + PIDM) - e.g. WEBID=BVNXF7 and PIDM=1234724 produce SESSID=QlZOWEY3MTIzNDcyNA==.
4. Both ingredients (PIDM, WEBID) are visible in your own request - the session token is client-derivable, not secret.
5. Submit ANY (invalid) OTP, intercept the response, and inject a Set-Cookie: SESSID=<your crafted base64(WEBID+PIDM)> - or simply set the crafted cookie in your browser before submitting.
6. The server accepts the forged SESSID as an authenticated session: the flow redirects to the dashboard with the OTP never verified.
7. Technique: (1) decode every opaque session/OTP cookie that appears mid-authentication - base64 of concatenated request parameters is a common homebrew construction; (2) the ingredients of the token are usually the IDs already visible in the request (user id, session id, web id) - if you can name the parts, you can forge the whole; (3) OTP bypass is not always about the OTP value - the SESSION the OTP gate issues is often the real (weak) credential; (4) demonstrate by crafting the cookie directly and hitting an authenticated endpoint, not by response-tampering alone.

Root cause: The OTP-gated session cookie was constructed as a base64 concatenation of request-visible parameters (WEBID and PIDM) with no server-side secret or binding to OTP completion, allowing clients to forge an authenticated session and skip verification.

> Source: https://medium.com/@n4if/otp-bypass-through-session-manipulation-d73deceaa42f

---

## OTP channel confusion - the email OTP that satisfies phone verification

**Target:** online banking platform (HackerOne; report from 2022)

**Severity/Bounty:** accepted (CVSS 3.0 AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:N)

1. Map the registration flow: the platform requires BOTH email and phone verification, each via OTP, sequenced - email first, then phone number.
2. Intercept the OTP issuance request for the email step: POST with body {"email":"<your email>","otpChannel":"EMAIL"}.
3. Complete the email verification normally and advance to the phone-number verification step.
4. Re-trigger the EMAIL OTP resend API while sitting on the phone step - it still issues a fresh email OTP even though email verification is already complete (no state lock on completed steps).
5. Enter the freshly received EMAIL OTP at the PHONE number verification step - accepted: the validation checks the code value only.
6. Phone verification is now bypassed - registration completes with an unverified phone number.
7. Technique: (1) OTP validation loops usually verify code correctness WITHOUT binding the code to the channel or purpose it was minted for - replay OTPs from EARLIER steps at LATER steps (email OTP at the phone step, signup OTP at a login-OTP step, verification OTP at a transaction-confirmation step); (2) the enabler is resend APIs for already-completed steps staying live - map which step's OTP you can still mint at any point in the flow; (3) fuzz the channel field itself (otpChannel: EMAIL/SMS/VOICE) - switching the channel of an already-verified step re-issues codes the later steps may accept; (4) on fintech targets this class directly undermines KYC/phone-possession assumptions - frame impact that way.

Root cause: The OTP validation endpoint accepted any valid outstanding code without binding it to the verification channel or purpose it was issued for, and OTP issuance for already-completed verification steps remained enabled, allowing an email-issued OTP to satisfy phone number verification.

> Source: https://medium.com/@rifqihz/bounty-weekend-phone-verification-bypass-with-business-logic-vulnerability-1b2844b93d5a

---

## Legacy notification-email deep links - the login path the new MFA gate forgot

**Target:** Facebook / Meta (reported; closed as intended functionality)

**Severity/Bounty:** rejected as by-design (WhatsApp OTP gate bypassed)

1. Facebook account whose WhatsApp/SMS number is lost: BOTH the direct login (email+password) and the Google OAuth login prompt for an OTP sent to the dead WhatsApp number - the account is unreachable.
2. Check the Gmail inbox tied to the account: old Messenger notification emails (message notifications) carry two links - one to open the messenger conversation, one to Go to profile.
3. Click either deep link from the email: the redirect page prompts for username/password.
4. Enter the same valid Facebook credentials - login completes with NO WhatsApp OTP prompt.
5. Same credentials, different entry door: the MFA gate covers the direct and OAuth login paths but not the email-deep-link path.
6. Reported to Meta as an MFA bypass; closed as intended functionality of the app.
7. Technique: (1) when an MFA/OTP gate blocks the main login doors, enumerate the OTHER session-establishing paths - old notification/magic-link emails, deep links into the app, mobile-app handoffs, SSO callbacks - gates added later often cover only the doors that existed at rollout; (2) keep old notification emails in the test inboxes - their embedded links are pre-authorized entry paths; (3) the report's core is the inconsistency argument (same credentials, no OTP on one path) - document the exact divergence between paths even when the program closes it as by-design.

Root cause: The WhatsApp OTP verification step was enforced on the direct and OAuth login flows but not on the session established through Messenger notification deep links, allowing valid credentials to bypass the MFA gate via the email-link path.

> Source: https://medium.com/@kannnannmk/meta-mfa-bypass-security-bug-was-turned-down-calling-it-a-feature-what-do-you-think-9663e7c5a65e

---

## Homograph emails share a 2FA seed - normalization collision on validation

**Target:** public program website (email+password with TOTP 2FA)

**Severity/Bounty:** CVSS 4.8 Medium (2FA defeated; victim password required)

1. Register two accounts with visually identical emails differing only by a Unicode confusable: user1@gmail.com and user1@gmáil.com (Latin 'a' vs 'á' in the domain). The system stores them as separate accounts WITHOUT normalization.
2. Enable 2FA (TOTP) on both accounts - each gets its own secret key stored against its respective email address.
3. During 2FA VALIDATION the backend normalizes the email (converting 'á' to 'a'), so both accounts resolve to the same normalized email when retrieving the 2FA secret.
4. Log into account 1 (user1@gmail.com); at the 2FA prompt enter the code from the authenticator of account 2 (user1@gmáil.com) - the login succeeds. The reverse direction also works.
5. Attacker perspective: register the look-alike of the victim's email, enable 2FA on it, then log into the VICTIM's account using YOUR 2FA code (the victim's password is still required - CVSS 4.8 Medium).
6. Technique: (1) test every flow that validates against an email-derived key with confusable variants - account storage is often raw while validation normalizes; (2) the collision class extends beyond 2FA: any secret keyed on a normalized email (reset tokens, magic links, API keys) can collide between homograph accounts; (3) the prerequisite is the victim's password, so frame impact as a full 2FA defeat.

Root cause: Account storage kept raw email addresses while 2FA validation normalized them, causing homograph email accounts to resolve to the same normalized key and accept each other's 2FA codes.

> Source: https://shahjerry33.medium.com/2fa-bypass-idn-mischief-157f06cb6904

---

## Backup codes without rate limits - brute-force the fallback when the primary is solid

**Target:** HackerOne private program (authenticator-app 2FA with backup codes)

**Severity/Bounty:** $325 (medium 6.7)

1. The target's primary 2FA is an authenticator app (TOTP, rotating 30-second codes) - rate-limit attacks are ineffective against the rotating codes.
2. After enabling 2FA the platform issues EIGHT backup codes as a fallback, each a simple 6-digit number.
3. The backup-code verification endpoint has NO rate limit (unlike the TOTP path): enter a generic code (111111), intercept the request in Burp, and run Intruder over 6-digit variations.
4. Response oracle: wrong code = 400 Bad Request, correct code = 204 No Content - the status difference identifies the hit.
5. A correct backup code bypasses 2FA entirely. Prerequisite: the victim's password. $325, severity medium 6.7 (the password prerequisite noted by the program); fixed by adding rate limits to the backup-code endpoint.
6. Technique: (1) test EACH 2FA method's rate limiting separately - fallback paths (backup codes, SMS, email OTP) often miss the protections built into the primary TOTP path; (2) backup codes are static and finite - each code is a 6-digit space (10^6 candidates) and any ONE of the typically-8 codes authenticates, so enumerate the code space against the fallback endpoint; (3) use response status/body differences (400 vs 204, response length) as the hit oracle; (4) frame impact with the password prerequisite acknowledged - programs rate this medium, not critical.

Root cause: The 2FA backup-code verification endpoint lacked rate limiting, allowing brute force of the static 6-digit backup codes and bypass of two-factor authentication for any account whose password was known.

> Source: https://anonysm.medium.com/how-i-bypassed-2fa-and-earned-my-first-bounty-3fdc58938347

---

## Cross-account backup-code retrieval without password re-verification in Accounts Center

**Target:** Meta / Instagram (Facebook Accounts Center)

**Severity/Bounty:** $10,000 ($5,000 Meta + $5,000 Instagram)

1. Prerequisite: the attacker holds a compromised FACEBOOK (or Instagram) session for the victim - e.g. from a session-hijack primitive. The victim's Meta and Instagram accounts are linked in Facebook Accounts Center with 2FA enabled.
2. At the Meta Auth (or Instagram) login, when prompted for 2FA, select the 'recovery code' option - this is the fallback path the retrieved codes will satisfy.
3. In another tab, open Facebook Accounts Center > Two-factor authentication Settings > Additional methods > Recovery codes, and intercept the FXAccountsCenterTwoFactorRecoveryCodesDialogQuery GraphQL request in Burp.
4. Modify the intercepted request's variables and doc_id: variables={"account_id":"victim_meta_account_id","account_type":"FRL","interface":"FB_WEB"}&doc_id=6358505927544740 - the flaw is the MISSING Meta account password protection on the retrieval.
5. Send the modified request and extract the recovery code from the response.
6. Use the retrieved backup code as the second factor to log in to the victim's Meta account - full 2FA bypass. The identical chain against Instagram uses account_type "INSTAGRAM" with the victim's Instagram account_id.
7. Timeline: reported June 2023; $5,000 for the Meta 2FA bypass (July 2023) + $5,000 for the Instagram 2FA bypass (July 2023); fix requires verifying login to the Instagram/Meta account before showing its backup codes.
8. Technique: (1) sensitive-credential display dialogs (backup codes, recovery codes, app passwords) are prime targets for MISSING RE-AUTHENTICATION - check whether viewing them demands the account password again; (2) Accounts-Center-style unified identity surfaces are cross-account by design: replay the retrieval GraphQL with a different account_id/account_type pair (FRL / INSTAGRAM) and see whether the server authorizes the caller for the linked account; (3) the vector is GraphQL variable tampering on your own benign captured request (account_id, account_type, doc_id) - the doc_id stays the same, only the target identity changes; (4) the impact frame is 2FA bypass extending an existing session compromise into full account takeover of every linked account.

Root cause: The Facebook Accounts Center backup-code retrieval GraphQL dialog (FXAccountsCenterTwoFactorRecoveryCodesDialogQuery) did not require the target account's password and did not bind the requested account_id/account_type to re-authenticated accounts, allowing a compromised Facebook session to retrieve the linked Meta and Instagram accounts' 2FA backup codes and bypass their two-factor authentication.

> Source: https://medium.com/@scriptshuva/instagram-and-meta-2fa-bypass-by-unprotected-backup-code-retrieval-in-accounts-center-c735ff650f10

---

## One OTP value shared across email and phone - verify a victim-owned channel with the code from your own

**Target:** job portal offering cybersecurity services (no bounty program; reported by email and fixed)

**Severity/Bounty:** no bounty (out-of-program responsible disclosure, fixed)

1. Map the signup flow: registration requires BOTH an email address and a phone number, verified with a single OTP step.
2. Trigger the OTP and observe BOTH delivery channels: the SAME OTP value is sent to the email address AND the phone number (the code is generated once per request, not per channel).
3. Exploit: register with your own email and the VICTIM's phone number - the OTP goes to both your email and the victim's phone; submit the OTP from your own inbox and the registration completes with the victim's phone verified on your account (or the mirror: victim's email + your phone).
4. The account now carries a verified channel you do not own - any later flow that trusts that binding (SMS recovery, invite matching, identity display) inherits the false verification.
5. Technique: (1) whenever a flow verifies multiple channels, diff the OTP values across channels - identical values mean one channel's code can satisfy the other's check; (2) distinct from static-per-account codes (re-request and compare) and from sequenced pre-verification flows - this is a per-request shared secret; (3) impact framing: "verification of a channel the registrant does not own" - chain it to whatever the platform later trusts the phone/email binding for.

Root cause: The registration flow generated a single OTP per verification request and delivered the same value to both the email and SMS channels, so possession of the code on one channel satisfied verification of the other, allowing an account to be registered with a verified phone number or email owned by someone else.

> Source: https://strangerwhite.medium.com/same-otp-for-email-phone-yep-thats-a-bug-f346668bece6

---

## Password-reset REQUEST alone disables the victim's 2FA server-side - no link click, no inbox access

**Target:** partner-portal subdomain (admin-partner.target.com) on a bug bounty program (registration/login/forgot-password/TOTP 2FA; P1 Critical)

**Severity/Bounty:** P1 critical (account takeover with password knowledge)

1. Map the auth surface on the partner subdomain: registration, login, forgot-password and TOTP-based 2FA - note there is no rate limiting on any auth form.
2. Enumerate users first: submit forgot-password for various addresses - the response body differs for existing accounts ("Email has been sent to victim@target.com"), giving valid emails.
3. Enable 2FA on your own account and study the setup flow: the FIRST TOTP code displayed during setup remains VALID even after activation - a static code persists alongside the rotating codes.
4. Trigger a password-reset REQUEST for an account with 2FA enabled - do NOT click the link, do NOT touch the inbox.
5. Log in and inspect the JSON response: before the reset request it returned "isTwoFA": true; after the request it returns "isTwoFA": false - the mere act of requesting the reset disabled 2FA server-side.
6. With password knowledge, login now succeeds with no 2FA prompt; the app invites setting up 2FA again, so the attacker registers their OWN TOTP secret and the original owner is locked out of their 2FA.
7. Technique: (1) after ANY password-reset request on a 2FA-enabled account, re-check the login/2FA status endpoint - reset flows that reset 2FA state on REQUEST (not on completion) remotely disable the victim's second factor; (2) compare the login response fields (isTwoFA and friends) before/after every auth-flow action to catch server-side state flips you never completed; (3) check whether the setup-time first code stays valid after activation (static code mixed into the rotation); (4) chain with user enumeration via the forgot-password response for targeting; (5) the ATO needs password knowledge separately - the reportable core is the unauthenticated 2FA disable plus 2FA re-enrolment by whoever logs in next.

Root cause: The password-reset flow disabled the account's 2FA when the reset was requested rather than when the reset was completed and verified, so any unauthenticated attacker could remove a victim's second factor by triggering a reset email, and the login response disclosed the 2FA state change.

> Source: https://medium.com/@nebty/how-i-took-over-accounts-by-disabling-2fa-without-even-logging-in-p1-critical-a50f109e2ed4

---

## OTP resend request leaks the account's current code as a parameter - plus lockout-threshold brute-force pacing and non-invalidating magic links

**Target:** multiple bug bounty targets (4 real-world cases; full ATO demonstrated on program test accounts)

**Severity/Bounty:** paid bounties incl. full ATO (magic-link case rated 6.5 medium)

1. Interrogate every OTP implementation with a fixed checklist: what actually protects the code (time window, IP restrictions, CAPTCHA, per-account rate limits, lockout) and are the protections layered or is a single one doing all the work?
2. Case 3 - the distinctive one: click "Resend OTP" and intercept the request - it carries the account's CURRENT OTP as a parameter (expireotpxxxx=1234, the code visible in both the name and the value). Drop the resend (so no new code is minted), go back to the input screen and submit that code - accepted, full account takeover. The resend endpoint echoes the live code of whichever account the verification flow was triggered for.
3. Case 1 - time-limit-only protection: a 6-digit OTP with a 2-minute window and nothing else (no IP restriction, CAPTCHA or lockout). Split the 900k space into 10 chunks and brute-force in parallel from multiple VPSs; the code falls within the window.
4. Case 2 - protections that only look real: the 2-minute expiry was enforced CLIENT-side only (the server honoured the code for 10 minutes) and the lockout triggered only on 200 wrong OTPs WITHIN ONE MINUTE. A 4-digit code (9000 space) allows ~2000 safe attempts per 10-minute window (200/min, just under the lockout): script batches of 2000, request a fresh OTP per round, cover a different slice each time - hit within about 4 rounds.
5. Case 4 - "one-time" login links that are not: 6-char magic links valid 24h+, and generating a new link does NOT invalidate the old one (50+ concurrently valid links stacked). Report with the stacking PoC even when full brute force is infeasible - the concurrent-validity proof alone earned a 6.5 medium.
6. Technique: (1) ALWAYS intercept the resend/refresh request, not just the verify request - clients frequently echo the current code back as a parameter (in the name or the value), turning the resend button into a code-disclosure oracle for any account whose flow you can trigger; (2) measure the REAL server-side expiry, not the UI countdown - client-side timers often advertise minutes while the server accepts the code far longer; (3) read the lockout condition precisely (per-minute vs cumulative) and pace brute force just under it - with a 4-digit space even a 200/min cap covers the whole space in a few rounds; (4) parallelize with chunked ranges across VPSs when only a time window protects the code; (5) test token stacking - request new OTPs/login links repeatedly and check whether the older ones still work; concurrent validity multiplies brute-force odds and is itself reportable.

Root cause: OTP implementations that rely on a single weak protection (short window, per-minute-only lockout, client-side expiry) or leak the live code in the resend request's parameters, allowing the code space to be brute-forced or the code read directly for any account whose verification flow the attacker can trigger.

> Source: https://medium.com/@Arioex/breaking-otps-in-the-real-world-how-design-flaws-led-to-full-account-takeover-46a09f95eaba

---

## Third-party QR-generation service in 2FA enrollment - archive-mining the QR domain dumps raw TOTP secrets

**Target:** Web3 platform (private HackerOne program)

**Severity/Bounty:** Critical (triaged same day; mass 2FA rotation; bounty awarded)

1. Inspect the 2FA enrollment flow's frontend: the QR code shown for Google Authenticator enrollment is fetched from an EXTERNAL service - <img src="https://genQrcode.com/{base64}"> - meaning every user's enrollment payload transits a domain the target does not control.
2. Decode the base64 path segment to learn the payload format: Full Name;Email;TOTP-Secret (e.g. 'John Doe;john.doe@example.com;JBSWY3DPEHPK3PXP') - the raw TOTP seed is inside the URL.
3. Pivot recon to the THIRD-PARTY domain: run historical-URL harvesting over genQrcode.com (waymore -i genQrcode.com) - crawlers have indexed hundreds of per-user QR URLs.
4. Decode the base64 from the archived URLs (echo <b64> | base64 -d): each line yields a user's full name, email and raw TOTP secret - 300+ users.
5. Exploit: load any victim's TOTP secret into an authenticator app, generate valid 6-digit codes, and complete 2FA challenges - full account takeover on a Web3 platform (wallets, linked exchanges).
6. Technique: (1) any auth flow that delegates QR generation to a third-party service leaks the secret to that service's URL space - check WHO hosts the enrollment QR before anything else; (2) mine the QR service's domain (not the target's) in archives/URL-history tools - per-user paths get indexed exactly like any other public URL; (3) base64 in a path is encoding, not protection - decode every QR-service URL you see; (4) impact framing: raw TOTP seeds at scale = pre-computed 2FA bypass for the entire affected user base, no brute force needed; remediation was mass 2FA rotation.

Root cause: The 2FA enrollment QR was generated by an external service (genQrcode.com) with the full enrollment payload - name, email and raw TOTP secret - base64-encoded in the URL path, so crawlers and archives indexed per-user secret-bearing URLs on the third-party domain, exposing 300+ users' 2FA seeds to anyone decoding them.

> Source: https://medium.com/@zack0x01_/%EF%B8%8F-how-i-found-300-web3-users-2fa-secrets-using-just-one-recon-command-13fa202393e0

---

## Race the account lockout, then decode the pre-MFA JWT - its claims carry the auth code the OTP step trusts

**Target:** web app login + OTP flow (bug bounty; $2,500 awarded, patched)

**Severity/Bounty:** full login + MFA bypass -> account takeover (bounty paid)

1. Recon the login flow: email+password returns a JWT and then a 6-digit OTP challenge; the account locks after 5-6 wrong passwords for 10 minutes (a lockout EXISTS - do not stop there).
2. Race the lockout: build a batch of 50+ parallel login requests in Burp Repeater (the correct password somewhere in the batch, the rest wrong) and fire them simultaneously - the non-atomic lockout counter loses the race and the server returns a VALID JWT for the correct password.
3. Decode that JWT before touching the OTP step: the payload contains scope, token_type and an authCode claim - the intermediate token issued BEFORE OTP verification leaks the authorization code the OTP check relies on.
4. Submit the OTP step with the valid JWT and any/random code - the OTP validation trusts the JWT's authCode and logs you in; MFA defeated, account compromised.
5. Technique: (1) an EXISTING lockout is not a closed door - when the counter increments after (not during) the attempt check, a parallel burst with the correct password in the batch beats it; test lockout atomicity with a small simultaneous cluster, not sequential attempts; (2) always DECODE the token issued at the password step of an MFA flow - pre-MFA tokens are a leak surface, and their claims (authCode, twoFactorAuthCode, check flags) may contain the very secret the next step asks for; (3) chain framing for the report: lockout race (auth) + JWT claim leak (MFA) = full ATO even on MFA-enabled accounts, no CAPTCHA/throttling in the way.
6. Note: sibling of the ten-bypasses entry (2fa-bypass.txt:91, leaked twoFactorAuthCode via /api/@me with NO lockout) - here the lockout existed and was beaten by racing, and the leak carrier was the JWT claims.

Root cause: The login/lockout logic was not atomic (parallel requests bypassed the lockout), the JWT was issued before OTP verification, and its authCode claim leaked the authorization secret the OTP validation trusted, so any code presented with the token was accepted.

> Source: https://medium.com/@syedshorox27/25000-from-login-bypassed-mfa-using-a-race-condition-jwt-leak-6139fcc22573
