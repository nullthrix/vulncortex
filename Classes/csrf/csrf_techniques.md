# CSRF — Techniques

23 step-by-step write-ups.

## Prerequisites for a CSRF Attack

**Target:** N/A (reference: HACKTRICKS)

To exploit a CSRF vulnerability, several conditions must be met:

1. **Identify a Valuable Action**: The attacker needs to find an action worth exploiting, such as changing the user's password, email, or elevating privileges.
2. **Ambient Credentials**: The request must carry credentials automatically, usually cookies or HTTP Basic/Digest authentication. In modern SPAs, also look for same-origin JavaScript gadgets that automatically attach bearer tokens or custom headers for you (client-side CSRF / CSPT2CSRF).
3. **Absence of Unpredictable Parameters**: The request should not contain unpredictable parameters, as they can prevent the attack.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Bypassing Preflight Requests for JSON Data

**Target:** N/A (reference: HACKTRICKS)

When attempting to send JSON data via a POST request, using the `Content-Type: application/json` in an HTML form is not directly possible. Similarly, utilizing `XMLHttpRequest` to send this content type initiates a preflight request. Nonetheless, there are strategies to potentially bypass this limitation and check if the server processes the JSON data irrespective of the Content-Type:

1. **Use Alternative Content Types**: Employ `Content-Type: text/plain` or `Content-Type: application/x-www-form-urlencoded` by setting `enctype="text/plain"` in the form. This approach tests if the backend utilizes the data regardless of the Content-Type.
2. **Modify Content Type**: To avoid a preflight request while ensuring the server recognizes the content as JSON, you can send the data with `Content-Type: text/plain; application/json`. This doesn't trigger a preflight request but might be processed correctly by the server if it's configured to accept `application/json`.
3. **SWF Flash File Utilization**: A less common but feasible method involves using an SWF flash file to bypass such restrictions. For an in-depth understanding of this technique, refer to [this post](https://anonymousyogi.medium.com/json-csrf-csrf-that-none-talks-about-c2bf9a480937).
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## CSRF token is not tied to the user session

**Target:** N/A (reference: HACKTRICKS)

Applications **not tying CSRF tokens to user sessions** present a significant **security risk**. These systems verify tokens against a **global pool** rather than ensuring each token is bound to the initiating session.

Here's how attackers exploit this:

1. **Authenticate** using their own account.
2. **Obtain a valid CSRF token** from the global pool.
3. **Use this token** in a CSRF attack against a victim.

This vulnerability allows attackers to make unauthorized requests on behalf of the victim, exploiting the application's **inadequate token validation mechanism**.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Csrf

**Target:** N/A (reference: NOTES)

passing CSRF Validations:
To prevent the application from being redirected to a random URL, applications implement CSRF Tokens. Issuing a CSRF token does not mean the application is secure from CSRF:-

1. Check if there is any CSRF token issued at all. If not, it's vulnerable.
2. Check if proper measures are set to verify the tokens & accordingly look for the responses.
4. Try sending a request with a blank CSRF token.
5. Try sending a request with a random CSRF token, follow the pattern implemented by the application to issue a token, . If succeeded, the application improperly verifies the value of the token against a valid token.
6. Check if the application accepts a CSRF token from an expired user session. Log in the application, capture the CSRF token. Logout from application & re-login (make sure to remove locally cached data & cookie values from the browser) and replace the CSRF token with the previous token value. Here, the issue lies with the token’s expiry time.
7. Try sending a modified request with your valid CSRF token against another user.
8. Check if the application is susceptible to verb tampering, replace POST with GET or vice versa, and submit the request. Examine if it is accepted as a valid request.
9. Decode the pattern used by the CSRF token and accordingly generate the next sequence of a valid CSRF token.
Example: If the issued token uses- SHA-256
54adb3bf6a47a24f636213c6bb5b7537c504e997867633756826cee0c4bbbb55
Onto Decoding the above token, we get value — 19800765367890026786
Increment it to 19800765367890026787, 19800765367890026788, 19800765367890026789, etc,.
Encode it back in SHA-256 as —
19800765367890026787:82b676033b162958cc97f4690ad01b5c007772b42763be6fe25693f6983f0219
19800765367890026788:9e9589ba387c8a368ff7a4db21618d7af01288c6b234ce2beb7d162e38336602
19800765367890026789:faa9e8d6270703700bd02ae6f7d1d6bebfe25e2530d7fd5f005b1c1aab896e68
Try using the above tokens as the CSRF tokens.
10. Check if the cookie attributes are used to create CSRF tokens. If the application is vulnerable to header injection. Probably, this could lead to an Anti-CSRF bypass, as an attacker can modify his own cookie.
11. Look closely into CSRF tokens, they might have a static & a dynamic value. Try sending the modified request only with the static value of the CSRF token. Check if all of its content is validated properly.
Root cause: N/A (reference technique, no target context)

---

## Csrf

**Target:** N/A (reference: NOTES)

e same CSRF Value In Different Accounts
• Replace Value CSRF Token with Same Length Characters
• Change Content-Type from application/json to text/plain
• Use Vulnerable-Subdomain To Bypass CSRF Token

Bypassing CSRF Protection:
Delete token and send request with blank parameter
Delete token parameter
Change request from POST to GET
Change Body encoding
Replace token with random value
Delete referee or use this line in CSRF file | <meta name="referrer" content="no-referrer">
Use another user token
Changing one character in token, Content length bypass
- Use a blank CSRF token value
- Remove CSRF token
- Use random CSRF token of the same length
- Use another user's CSRF token
- Try to decode CSRF token
- Change Request method from POST to GET
-- Use any other random but same length token.
-- Use any other random (length-1) or (length+1) token.
-- Use attacker's token in victim's session.
-- Change the method from POST to GET and remove the token.
-- If request is made through PUT or DELETE then try POST /profile/update?_method=PUT HTTP/1.1 or
	POST /profile/update HTTP/1.1
	Host: example.com
	...
	_method=PUT
-- If token is sent through custom header; try to remove the header.
-- Change the Content-Type to application/json, application/x-url-encoded or form-multipart, text/xml, application/xml.
-- If double submit token is there (in cookies and some header) then try CRLF injection.
-- Bypassing referrer check:
i. If the referrer header is checked but only when it exists in the request then add this piece of code in your csrf poc: <meta name="referrer" content="never">
ii. Regex Referral bypass:
https://attacker.com?target.com
https://attacker.com;target.com
https://attacker.com/target.com/../targetPATH
https://target.com.attacker.com
https://attackertarget.com
https://target.com@attacker.com
https://attacker.com#target.com
https://attacker.com\.target.com
https://attacker.com/.target.com
-- CSRF token stealing via xss/htmli/cors.
-- JSON Based:
i. Change the Content-Type to text/plain, application/x-www-form-urlencoded, multipart/form-data and check if it accepts.
ii. Use flash + 307 redirect.
-- Guessable CSRF token.
-- Clickjacking to strong CSRF token bypass.
-- Type Juggling.
-- Set the csrf token to "null" or add null bytes.
-- Check whether csrf token is sent over http or sent to 3rd party, which leads to CSRF protection bypass, mitm.
-- Generate multiple csrf tokens, observe the static part. Keep it as it is and play with the dynamic part.
CSRF on File Upload:
1. Capture the Upload form Request.
2. Create POC with Burp CSRF POC generator.
3. Open that POC html file in different account in different browser
4. And see if File upload is successful in another account.
Root cause: N/A (reference technique, no target context)

---

## Cross-Site Request Forgery (CSRF) Explained — Prerequisites for a CSRF Attack

**Target:** N/A (reference: personal KB)

1. *Identify a Valuable Action**: The attacker needs to find an action worth exploiting, such as changing the user's password, email, or elevating privileges.
2. *Ambient Credentials**: The request must carry credentials automatically, usually cookies or HTTP Basic/Digest authentication. In modern SPAs, also look for same-origin JavaScript gadgets that automatically attach bearer tokens or custom headers for you (client-side CSRF / CSPT2CSRF).
3. *Absence of Unpredictable Parameters**: The request should not contain unpredictable parameters, as they can prevent the attack.

Root cause: N/A (reference technique, no target context)

---

## Defences Bypass — Bypassing Preflight Requests for JSON Data

**Target:** N/A (reference: personal KB)

1. *Use Alternative Content Types**: Employ `Content-Type: text/plain` or `Content-Type: application/x-www-form-urlencoded` by setting `enctype="text/plain"` in the form. This approach tests if the backend utilizes the data regardless of the Content-Type.
2. *Modify Content Type**: To avoid a preflight request while ensuring the server recognizes the content as JSON, you can send the data with `Content-Type: text/plain; application/json`. This doesn't trigger a preflight request but might be processed correctly by the server if it's configured to accept `application/json`.
3. *SWF Flash File Utilization**: A less common but feasible method involves using an SWF flash file to bypass such restrictions. For an in-depth understanding of this technique, refer to [this post](https://anonymousyogi.medium.com/json-csrf-csrf-that-none-talks-about-c2bf9a480937).

Root cause: N/A (reference technique, no target context)

---

## CSRF in GetSimpleCMS Admin Password Change (/admin/profile.php)

**Target:** GetSimpleCMS admin panel

1. Log in to the GetSimpleCMS admin panel and open the profile/password-change form.
2. Capture the POST to `/admin/profile.php` — it carries `nonce`, `user`, `email`, `password` fields.
3. Build an auto-submitting HTML form with those fields (the PoC used a captured `nonce` value) and host it on an attacker page.
4. Send the page to an authenticated admin; the form posts cross-site and changes the password.
5. Log in with the new password to confirm the takeover.
Root cause: The password-change endpoint accepted a CSRF nonce that was not bound to the victim's session, so a forged cross-site form carrying a captured nonce changed the admin password.

> Source: https://zeynalxan.medium.com/getsimplecms-csrf-parol-d%C9%99yi%C5%9Fdirm%C9%99-funksiyas%C4%B1nda-tapd%C4%B1%C4%9F%C4%B1m-csrf-bo%C5%9Flu%C4%9Fu-8786c125453e

---

## CSRF on the Set-New-Password Endpoint Plus OTP Reuse

**Target:** redacted.com (password-reset flow)

1. Trigger a password reset for your own address and capture the OTP.
2. Replay the reset completion call: `PUT /v1/user/set-new-password/` with JSON `{"email":"<address>","otp_code":"<otp>","password":"<new>"}`.
3. Change `email` to a victim's address while keeping the OTP issued for your own address — the server accepts it, so the OTP is not bound to the email.
4. Note that the endpoint accepts a cross-site request with no CSRF token, so it can be fired from a third-party page via `fetch(...)`.
5. Combine both: a malicious page performs the reset for a known address with a reusable OTP, then the attacker logs in with the new password.
Root cause: The reset-completion endpoint validated the OTP without binding it to the target email and had no CSRF protection, so a reusable code plus a cross-site request allowed an attacker to set an arbitrary account's password.

> Source: https://medium.com/@iPsalmy/exploiting-csrf-and-otp-reuse-how-weak-token-management-enables-password-reset-attacks-leading-to-c2f6b914f398

---

## CSRF on the change-email endpoint leads to full account takeover

**Target:** Redacted PVR portal

**Severity/Bounty:** Not stated

1. Register an attacker account, fill the profile, and capture the change-email request.
2. The request has no CSRF token and demands no re-authentication.
3. Build an auto-submitting HTML form that sets the email to the attacker's address and host it.
4. The victim visits the page; their account email becomes the attacker's.
5. Trigger forgot-password for the victim's account - the reset link lands in the attacker's inbox, giving full control.
Root cause: The email-change endpoint lacks CSRF protection and does not require confirmation to the current address, so a cross-site request silently rebinds the account.

> Source: https://medium.com/@whitedevil4276/pvr-account-takeover-via-csrf-9bb63f73859b

---

## Zero-click account deletion via CSRF on the status endpoint

**Target:** Private bug bounty program (redacted)

**Severity/Bounty:** Not stated

1. Capture the request that changes account status: `POST /ru/status` with `Status=yes` - no CSRF token, no Origin check.
2. A `fetch` is blocked by CORS, so deliver the request as a normal form POST (form submissions are not preflighted).
3. Build an auto-submitting HTML form pointing at the endpoint with `Status=yes` and host it.
4. The victim visiting the page has their account status changed (deleted) with no interaction.
Root cause: The state-changing endpoint relies only on the session cookie and accepts a cross-site form POST, so no anti-CSRF token or Origin validation protects it.

> Source: https://medium.com/@bug_vs_me/csrf-attack-0-click-account-delete-1st-write-up-3d67b267b931

---

## Facebook SMS-captcha flow was CSRF-able to any GraphQL endpoint ($18,750)

**Target:** Meta / Facebook (m.facebook.com/sms/captcha)

**Severity/Bounty:** USD 18,750

1. Trigger the SMS captcha by requesting many OTPs during account recovery; the captcha page is `https://m.facebook.com/sms/captcha/?next=/path`.
2. The `next=` value becomes the form's action URL and the page carries a valid `fb_dtsg` CSRF token, so a POST is sent with the token to whatever path you supply.
3. Append any sensitive GraphQL endpoint to `next=` (create/update/delete posts or stories, add or remove email/phone, change settings).
4. Send the crafted captcha URL to a victim; they click Continue and the POST executes with their token - the captcha page acts as a CSRF proxy for arbitrary endpoints.
5. Meta fixed it by adding `next_mac` validation and allowing only the OTP endpoint.
Root cause: The captcha form forwards its CSRF token to an attacker-controlled action URL, so the anti-CSRF mechanism is used to authorise the attacker's request.

> Source: https://lokeshdlk77.medium.com/facebook-sms-captcha-was-vulnerable-to-csrf-attack-8db537b1e980

---

## One-click account takeover via CSRF on an e-commerce profile-update form

**Target:** US e-commerce site (redacted) - /secure/profile

**Severity/Bounty:** Not stated

1. Create two accounts (attacker, victim) and walk the profile page. The update is `POST /secure/profile/profile_form_handler.php` with `application/x-www-form-urlencoded`.
2. The body carries `txtEmail`, `txtFirstName`, `txtLastName`, `txtDayPhone`, `selectedRadialValue`, `nextpage`, `prevpage` - and there is no CSRF token, no Origin check, no re-authentication.
3. Confirm the missing protection: replay the request with a different `Origin`/`Referer` and without cookies for the CSRF token - it still applies.
4. Change `txtEmail` to the attacker's address; the victim's account email is updated without confirmation (no verification mail to the old address).
5. Trigger a password reset on the new address, take the token and set a new password - full account takeover.
6. Build the PoC page: a hidden form auto-submitted to the handler with the attacker's values; note that `X-Requested-With` is not enforced either.
7. Report the CSRF chain (profile email change + no re-auth) as a one-click ATO.
Root cause: The profile-update handler accepts cross-site form posts without a CSRF token and lets the email address be changed without re-authentication or confirmation, so a forged request leads to account takeover.

> Source: https://medium.com/@k_kisanak/how-i-was-able-to-takeover-user-accounts-via-csrf-on-an-e-commerce-website-1e2dcf740c3d

---

## Open redirect plus clickjacked login page plus CSRF on the reset form equals one-click account takeover

**Target:** Redacted bug bounty target (reported as duplicate, rewarded)

**Severity/Bounty:** Not stated (duplicate, rewarded)

1. Start from an open redirect: `https://www.example.com/?option=oauthredirect&redirect_url=https://example.com` redirects to an arbitrary host - reportable alone, but keep going.
2. Look for a state-changing form without anti-CSRF protection. Here the password reset form (`?Target=PasswordResetForm&params=...`) accepted a cross-site POST and needed only the victim's email plus current password.
3. Generate the CSRF PoC from Burp (Engagement tools -> Generate CSRF PoC) and confirm it resets the password when submitted from another origin.
4. The reset needs the victim's *current* password, so harvest it: frame the real login page with clickjacking (`X-Frame-Options` absent) and overlay it on a decoy page (use the clickjacking PoC generator, e.g. shifa123/clickjackingpoc).
5. When the victim types email + password into the framed page, JavaScript reads both fields and feeds them into the hidden CSRF form, which fires the reset with the attacker's new password.
6. Result: "Password Changed Successfully" - the victim's account now has the attacker's password.
7. Report the chain, not just the open redirect: each leg was out of scope or low on its own, and the chained impact is full ATO.
Root cause: Three individually low-severity weaknesses compose into ATO: an open redirect that makes the attack link trustworthy, a clickjackable login page that captures the current password, and a password-reset form with no CSRF token.

> Source: https://infosecwriteups.com/chaining-bugs-to-get-my-first-bug-bounty-7e94afb704e7

---

## Client-side path traversal in a parameter the frontend used to build its own requests turned into CSRF on every POST route

**Target:** Application on a private Intigriti programme

**Severity/Bounty:** High (arbitrary authenticated actions in the victim's session)

1. The application loads resources by UUID from the URL: the page `/example/7ce9f641-...` makes the browser fetch `https://resources.target.tld/resources/7ce9f641-...`.
2. Put `..%2f` into the UUID: the route the frontend requests is then attacker-controlled - the browser performs the request with the victim's cookies, so it is a CSRF primitive, and the same UUID space is an IDOR.
3. The escalation came from the invitation flow: `https://target.tld/accept-invitation?userId=...&name=...&invitationId=e04cd1f5-...` posts to `/invite/<invitationId>/accept`, so `..%2f` in `invitationId` sends the POST to any route on the domain.
4. The victim only has to click the link and press "Accept invitation"; the browser then performs an authenticated POST to whatever route the attacker chose - `/logout`, `/course/<id>/publish`, `/course/<id>/share/<userid>` (sharing a private course with the attacker), `/course/<id>/delete`.
5. The same client-side path traversal also turned a self-XSS into a real XSS in the story/collage editor.
6. Report it as CSRF caused by client-side path construction: the server must never let the client choose the path of the request the browser makes, and the state-changing endpoints need CSRF tokens regardless.
Root cause: The front end built its own request path from a client-supplied identifier without sanitising traversal sequences, so an attacker could make the victim's browser issue authenticated POST requests to any route of the application.

> Source: https://medium.com/@Nightbloodz/the-power-of-client-side-path-traversal-how-i-found-and-escalated-2-bugs-through-670338afc90f

---

## CSRF to account takeover via the token-less registration endpoint (/site/welcome)

**Target:** target.com

**Severity/Bounty:** -> (account takeover)

1. POST /site/account (edit profile / password change) is protected by an anti-CSRF token named passwordguard - direct bypass attempts fail.
2. Register a fresh account and observe POST /site/welcome - it sets email/pass/name for an account with NO anti-CSRF token at all.
3. Strip /site/welcome down to the essentials: email=victim@gmail.com&pass=AttackerPass123 (drop jobtitle/address and other registration fields).
4. Generate a CSRF PoC page for that request and deliver it to a logged-in victim.
5. The request changes the victim's password - log in as the victim (account takeover).

Root cause: Two endpoints perform the same account-mutating operation but only one enforces the anti-CSRF token; the registration-style endpoint accepts an arbitrary email+password pair without verifying the session owns the account.

> Source: https://medium.com/@vflexo/i-discovered-a-new-way-to-bypass-csrf-protection-to-achieve-account-takeover-73d1dff3c67a

---

## CSRF on the edit-profile endpoint defeats mobile-OTP and email verification

**Target:** public program (signup with mobile + email verification)

**Severity/Bounty:** -> (verification bypass, accepted)

1. At signup, verify the mobile number but leave the email unverified; the main authentication factor is a mobile OTP.
2. Intercept the edit-profile traffic: the request carries phone and email parameters with NO CSRF protection.
3. Generate the CSRF PoC (HTML) changing the mobile number and email to attacker-controlled values; 'test in browser' executes it against your own session successfully.
4. The email and mobile verification are bypassed because verification state is bound to the profile fields that the un-protected edit endpoint can rewrite - an account's OTP delivery target can be silently swapped.
5. Chaining potential (not tested by the author): send the CSRF page to a victim to swap their OTP email/number, then use forgot-password/OTP to take over the account.
6. Fix applied: CSRF token added and the input fields encrypted on capture.

Root cause: The profile-edit endpoint lacks CSRF protection and lets the security-critical contact fields (OTP delivery targets) be rewritten by a forged cross-site request, invalidating the verification model.

> Source: https://medium.com/@hillrane24/power-of-csrf-43b736c74280

---

## CSRF gap enumeration - the two endpoints missing the token everyone else has, escalated via employee OSINT

**Target:** Target.com (social platform with hashtag follows)

**Severity/Bounty:** P4 (hall of fame)

1. Map every state-changing request of the app in Burp - note that a CSRF_TOKEN is implemented on every endpoint.
2. Diff the full request inventory: exactly two endpoints lack the token - Follow/Unfollow Hashtags and Delete Notification.
3. Create attacker + victim accounts; capture the unfollow request (GET/POST to tags.php / notification delete) - no CSRF token in either.
4. Build a CSRF PoC HTML (CSRF PoC Generator) for the unfollow action; open it in the victim's logged-in session - 200 OK, the victim is silently unfollowed from the hashtag (same works for notification deletion).
5. Escalate via OSINT: employee profiles are public (name/photo/bio like Instagram); employees use hashtag follows to monitor posts - silently unfollowing an employee from a monitored hashtag makes them miss posts/replies they are expected to watch.
6. Technique: when a program-wide CSRF mechanism exists, hunt the endpoints that were added later and missed the middleware - the gap, not the absence, is the finding.

Root cause: The CSRF middleware was not applied to two later-added endpoints (hashtag follow/unfollow, notification deletion), leaving them forgeable despite platform-wide token coverage.

> Source: https://medium.com/@Ajakcybersecurity/find-this-easy-csrf-in-every-website-a-sweet-p4-372a3198bf47

---

## SameSite=Lax defeated by _method=post - and the pattern repeats on every form

**Target:** target.com (VDP program, undisclosed)

**Severity/Bounty:** -> (CSRF across all forms; security-question takeover)

1. Old methodology (Jhaddix: acquisitions, subdomains, fuzzing, arjun) produced nothing - switch to testing the MAIN domain everyone assumes is hardened.
2. Test SSO/SAML XSW on login - no luck; note that almost all cookies carry samesite=lax.
3. Test the 'get email notifications' toggle: POST form=<random_id>&update=true - discover it still works with form= (empty value).
4. SameSite=Lax blocks cross-site POSTs but allows top-level GET navigations - search for Lax bypasses: send a GET request carrying the parameter _method=post (framework method-override), and the server treats it as a POST while the browser sends it as a Lax-permitted GET.
5. Verify the pattern generalizes: the same empty-form + _method=post bypass works on the SECURITY QUESTION form (and every other form) - a developer pattern repeats across the whole application.
6. Craft the PoC to set a victim's security question and answer via the GET+_method bypass: CSRF on account-recovery settings.
7. Technique: (1) SameSite=Lax falls to ?_method=post / _method=POST overrides on frameworks that honor them (Laravel, Rails, Express); (2) when one form misses a check, immediately re-test every sibling form - implementation patterns replicate.

Root cause: The application's CSRF protection relies on SameSite=Lax cookie semantics rather than tokens, and the framework's _method override converts Lax-permitted GET navigations into state-changing POSTs.

> Source: https://medium.com/@devMRT/first-bug-on-vdp-program-0f9e0baf43c7

---

## Password change without old password or token - one CSRF form away from ATO

**Target:** undisclosed target (/Home/ChangePassword)

**Severity/Bounty:** -> (CSRF -> ATO)

1. Capture the password-change request: POST /Home/ChangePassword with body closenewPassword=NEWPASSWORD&password=NEWPASSWORD.
2. Note what is MISSING: no current/old password field, no CSRF token, Content-Type x-www-form-urlencoded, same-origin CORS-free form post.
3. Because the endpoint changes the password using only the session cookie, a cross-site form can drive it: craft an auto-submitting HTML PoC page hosted anywhere.
4. When a logged-in victim opens the page, their password is changed to the attacker's chosen value - full account takeover.
5. Report as CSRF leading to ATO.
6. Technique: read password-change requests for TWO absences - the old-password check and the anti-CSRF token; either one missing is a finding, both missing is an instant ATO. Also note the odd parameter name closenewPassword (modal-scoped naming) - such endpoints are often left unprotected because they sit behind a modal, not a security review.

Root cause: The password-change endpoint authenticates solely on the session cookie - no current-password re-authentication and no CSRF token - so a cross-site form changes any logged-in user's password.

> Source: https://medium.com/@katmaca2014/csrf-leading-to-account-takeover-abb32bae0ba5

---

## Preflight is not CSRF protection - move the JSON params to the query string

**Target:** example.com (private bug bounty program; every endpoint affected)

**Severity/Bounty:** -> (CSRF bypass on all endpoints)

1. Find a state-changing JSON endpoint: POST /api/rounds/test_round/admin/invite with Content-type: application/json and body {"email": "admin@gmail.com"}.
2. Recognize the defense: no CSRF token exists - the developers rely on the browser's CORS preflight (a cross-origin XHR with Content-Type: application/json is a non-simple request, so the browser sends OPTIONS first, and a correct CORS policy blocks it).
3. Ask the key question: is the JSON content type actually necessary? Remove the request body and put the parameter in the QUERY STRING instead: POST /api/rounds/test_round/admin/invite?email=admin@gmail.com.
4. The request is now a SIMPLE request (no custom content-type, no preflight) - the browser sends it cross-origin with the victim's cookies attached and never asks the server's CORS policy.
5. The server accepts the query-parameter variant - the state change fires from an attacker page with the victim's session (admin invitation issued).
6. The bypass worked on every endpoint of the site.
7. Technique: JSON endpoints with no CSRF token are not protected by CORS - preflight is a browser negotiation step, not an anti-CSRF control. To weaponize: strip the JSON body, move every parameter to the query string, and send the POST as a simple request from an attacker page.

Root cause: The endpoints' only CSRF defense was the CORS preflight triggered by the JSON content type; moving the parameters to the query string converts the request to a preflight-free simple request that executes cross-site with the victim's session.

> Source: https://medium.com/@hack3dby0mar/busting-csrf-the-hidden-dangers-of-json-exploited-fd4aeb4cf47e

---

## JSON CSRF with a text/plain form and an @-path Referer spoof - the full chain when Referer is the only mitigation

**Target:** private program (account.example.com, JSON API)

**Severity/Bounty:** $4,000 (critical 9.0-10.0 for phone-change ATO)

1. All endpoints call .json paths with JSON bodies and no CSRF token or header - initially assumed CSRF-safe because the Same-Origin-Policy prevents a cross-site page from setting Content-Type: application/json.
2. Test the two preconditions: (a) the server does NOT enforce Content-Type application/json - the change-phone request succeeds with text/plain; (b) the JSON body parser is tolerant - adding a useless parameter ("a":"test") still works.
3. Construct the cross-site JSON POST from a plain HTML form with enctype="text/plain": a form input submits as name=value, so put the JSON body in the NAME attribute minus its closing brace and let a dummy parameter absorb the '=' separator: <input type="hidden" name='{"_formName":"change-phone","phone":"01111111118","a":"' value='"}'> - the submitted body is valid JSON.
4. The first PoC failed the Referer check - the application's ONLY CSRF mitigation was validating that the Referer header contains the application domain.
5. Map what the Referer validator actually accepts: evilaccount.example.com, evil.com/account.example.com, account.exampleevil.com, account.example.com@evil.com, evil.com#account.example.com - ALL rejected; but test@example.com (email-shaped) is accepted - the validator only checks what comes AFTER the last '@'.
6. Exploit the @-format check: host the PoC on evil.com and run history.pushState("", "/anything@account.example.com") before submitting - the Referer becomes https://evil.com/anything@account.example.com whose after-@ part matches the application domain. Include <meta name="referrer" content="unsafe-url"> so the full URL is sent as the Referer.
7. The whole application falls: change phone number (ATO, critical 9.0-10.0, $4,000), change username/real name, connect/disconnect platform bindings, create/delete API keys with full account permissions, and MFA enrollment - POST the ATTACKER's MFA secret key plus a valid OTP to enroll MFA on the victim's account, locking the victim out of their own login.
8. Technique: (1) never assume JSON endpoints are CSRF-safe - test Content-Type enforcement and body tolerance first; (2) the name/value form trick with a dummy parameter constructs valid JSON from enctype="text/plain" forms when the body parser is tolerant; (3) when Referer validation is the only mitigation, enumerate WHAT the validator matches - an after-@ check falls to a pushState path containing @target-domain; (4) MFA-enrollment endpoints are CSRF targets too: enrolling the ATTACKER's secret onto the victim is a lockout primitive; (5) one root cause surfaces as many state-changing reports - expect the others to be triaged as duplicates of the highest-impact one.

Root cause: The application relied solely on a Referer header check (matching the domain only after the last '@' in the URL) for CSRF protection while accepting text/plain-submitted JSON bodies, allowing a cross-site form with a pushState-spoofed @-path Referer to perform state-changing actions including a phone-number change leading to account takeover.

> Source: https://infosecwriteups.com/csrf-bypass-using-domain-confusion-leads-to-ato-ac682dd17722

---

## Self-targeted CSRF on the reset endpoint exfiltrates the victim's IP - reset emails embed the requester's IP

**Target:** web application (name redacted; POST /api/rest/v1/sessions/forgot; initial triage "Not Applicable", impact argued)

**Severity/Bounty:** reported, initially NA (privacy-leak impact argued)

1. Note the oracle: the password-reset notification email sent to the account owner includes the IP ADDRESS of whoever triggered the reset request.
2. Check the endpoint's content-type tolerance: POST /api/rest/v1/sessions/forgot expects application/json, but resubmitting as application/x-www-form-urlencoded still works - no CSRF token, no SameSite cookie, no captcha (the JSON-only expectation is the only CSRF barrier and it is not enforced).
3. Build the self-targeted CSRF: an auto-submitting cross-origin HTML form POSTing username_or_email = THE ATTACKER'S OWN email (form-encoded) to the reset endpoint; history.pushState cleans up the form page's URL.
4. Victim visits the page -> their browser submits the reset request for the ATTACKER's account -> the reset email arrives in the ATTACKER's inbox containing the VICTIM's real IP (the requester's IP).
5. Enrich: feed the harvested IP to geolocation services (city, region, ISP, approximate street-level location) - a trusted platform's own email infrastructure becomes the IP-exfiltration channel.
6. Technique: (1) JSON endpoints that silently accept x-www-form-urlencoded or text/plain are form-CSRF-able - always resubmit JSON endpoints with downgraded content types before declaring CSRF impossible; (2) emails that embed the requester's IP (reset notifications, security alerts, login warnings) are IP ORACLES - the CSRF trick is to trigger the flow for YOUR OWN account from the VICTIM's browser so the IP-bearing email lands in your inbox; (3) the impact argument when triage says "attacker could get the IP anyway": the platform's trusted mail infrastructure is being weaponized as the collection channel, and the leak arrives with the platform's own credibility; (4) pair with geolocation to demonstrate real-world impact (street-level).

Root cause: The reset endpoint accepted form-urlencoded content without any CSRF protection (token, SameSite, or captcha), and the reset notification email disclosed the requester's IP address, together allowing a cross-origin page to exfiltrate a visitor's real IP into the attacker's inbox.

> Source: https://hamdiyasin135.medium.com/when-password-reset-turns-into-a-privacy-leak-csrf-ips-a-little-bit-of-wtf-203974ad8007
