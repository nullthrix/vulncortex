# Access Control — Tips

42 tips, payloads and methodology notes.

## IDOR (Insecure Direct Object Reference)

IDOR (Insecure Direct Object Reference) / Broken Object Level Authorization (BOLA) appears when a web or API endpoint discloses or accepts a user–controllable identifier that is used **directly** to access an internal object **without verifying that the caller is authorized** to access/modify that object. Successful exploitation normally allows horizontal or vertical privilege-escalation such as reading or modifying other users’ data and, in the worst case, full account takeover or mass-data exfiltration.

> Source: HackTricks

---

## Authenticated combinatorial enumeration (ffuf + jq)

Some IDORs accept **multiple object IDs** (e.g., chat threads between two users). If the app only checks that you're logged in, you can fuzz both IDs while keeping your session cookie:

```bash
ffuf -u 'http://target/chat.php?chat_users[0]=NUM1&chat_users[1]=NUM2' \ -w <(seq 1 62):NUM1 -w <(seq 1 62):NUM2 \ -H 'Cookie: PHPSESSID=<session>' \ -ac -o chats.json -of json
```

Then, post-process the JSON output with `jq` to remove symmetric duplicates (A,B) vs (B,A) and keep only unique pairs:

```bash
jq -r '.results[] | select((.input.NUM1|tonumber) < (.input.NUM2|tonumber)) | .url' chats.json
```

> Source: HackTricks

---

## Automated enumeration (Burp Intruder / curl loop)

```bash
for id in $(seq 64185742 64185700); do curl -s -X PUT 'https://www.example.com/api/lead/cem-xhr' \ -H 'Content-Type: application/json' \ -H "Cookie: auth=$TOKEN" \ -d '{"lead_id":'"$id"'}' | jq -e '.email' && echo "Hit $id"; done
```

> Source: HackTricks

---

## Enumerating predictable download IDs (ffuf)

Authenticated file-hosting panels often store per-user metadata in a single `files` table and expose a download endpoint such as `/download.php?id=<int>`. If the handler only checks whether the ID exists (and not whether it belongs to the authenticated user), you can sweep the integer space with your valid session cookie and steal other tenants' backups/configs:

```bash
ffuf -u http://file.era.htb/download.php?id=FUZZ \ -H "Cookie: PHPSESSID=<session>" \ -w <(seq 0 6000) \ -fr 'File Not Found' \ -o hits.json jq -r '.results[].url' hits.json # fetch surviving IDs such as company backups or signing keys
```

* `-fr` removes 404-style templates so only true hits remain (e.g., IDs 54/150 leaking full site backups and signing material). * The same FFUF workflow works with Burp Intruder or a curl loop—just ensure you stay authenticated while incrementing IDs.

> Source: HackTricks

---

## Error-response oracle for user/file enumeration

When a download endpoint accepts both a username and a filename (e.g. `/view.php?username=&file=<f>`), subtle differences in error messages often create an oracle: - Non-existent username → "User not found" - Bad filename but valid extension → "File does not exist" (sometimes also lists available files) - Bad extension → validation error With any authenticated session, you can fuzz the username parameter while holding a benign filename and filter on the "user not found" string to discover valid users:

```bash
ffuf -u 'http://target/view.php?username=FUZZ&file=test.doc' \ -b 'PHPSESSID=<session-cookie>' \ -w /opt/SecLists/Usernames/Names/names.txt \ -fr 'User not found'
```

Once valid usernames are identified, request specific files directly (e.g., `/view.php?username=amanda&file=privacy.odt`). This pattern commonly leads to unauthorized disclosure of other users’ documents and credential leakage.

> Source: HackTricks

---

## Quick manual tampering (Burp Repeater)

```
PUT /api/lead/cem-xhr HTTP/1.1 Host: www.example.com Cookie: auth=eyJhbGciOiJIUzI1NiJ9... Content-Type: application/json {"lead_id":64185741}
```

> Source: HackTricks

---

## Search-index authorization bypass and blind substring oracle

Search, autocomplete, filtering, and analytics are often backed by a secondary index. If an application removes a restricted field only while rendering or serializing a result, but still lets that field participate in search evaluation, a low-privileged user can infer its contents. Constrain the query to one object the user can access so that the object's presence becomes a membership test for attacker-controlled text in any of its indexed fields. A practical test is to compare an administrator with a deliberately restricted account, select an object whose hidden field is known from the administrator session, and combine a candidate term with the narrowest available tenant/workspace and object filters. For example, a Lucene-style endpoint might accept a query shaped like this:

```http
GET /api/search?query={candidate}%20AND%20((workspaceId=1%20AND%20ITEM_DETAILS:ITEM_ID=23)) HTTP/2 Cookie: session={low_privilege_session}
```

Calibrate the oracle with known-positive and known-negative terms. A scoped item in a `200` response versus no item in a `204` response is a particularly clean signal, but result counts, body length, errors, or stable timing differences can provide the same …

> Source: HackTricks

---

## Bidirectional extraction

A substring oracle does **not** identify position zero: every character occurring anywhere in the hidden value tests positive. Start from a distinctive matching marker (for example `@` for an email or `://` for a URL), prepend each character from the expected alphabet until no extension matches, then append characters until reaching the other boundary. The core state transition can be represented as follows:

```python
def extend(seed, left): while True: hits = [] for char in alphabet: trial = char + seed if left else seed + char if oracle(trial): hits.append(trial) if not hits: return seed if len(hits) > 1: return backtrack(hits, left) seed = hits[0] value = extend(extend(seed, left=True), left=False)
```

Do not blindly keep the first successful extension. Multiple hidden fields, repeated substrings, or several values containing the seed can create multiple valid branches; retain them and backtrack or validate candidates using additional contextual markers. Also derive the alphabet from the data type and test how the search analyzer handles case, punctuation, token boundaries, escaping, wildcards, and reserved query characters. The fix is to apply **object- and field-level …

> Source: HackTricks

---

## Real-World Case Study – McHire Chatbot Platform (2025)

During an assessment of the Paradox.ai-powered **McHire** recruitment portal the following IDOR was discovered: * Endpoint: `PUT /api/lead/cem-xhr` * Authorization: user session cookie for **any** restaurant test account * Body parameter: `{"lead_id": N}` – 8-digit, **sequential** numeric identifier By decreasing `lead_id` the tester retrieved arbitrary applicants’ **full PII** (name, e-mail, phone, address, shift preferences) plus a consumer **JWT** that allowed session hijacking. Enumeration of the range `1 – 64,185,742` exposed roughly **64 million** records. Proof-of-Concept request:

```bash
curl -X PUT 'https://www.mchire.com/api/lead/cem-xhr' \ -H 'Content-Type: application/json' \ -d '{"lead_id":64185741}'
```

Combined with **default admin credentials** (`123456:123456`) that granted access to the test account, the vulnerability resulted in a critical, company-wide data breach.

> Source: HackTricks

---

## Impact of IDOR / BOLA

* Horizontal escalation – read/update/delete **other users’** data. * Vertical escalation – low privileged user gains admin-only functionality. * Mass-data breach if identifiers are sequential (e.g., applicant IDs, invoices). * Account takeover by stealing tokens or resetting passwords of other users.

> Source: HackTricks

---

## Tooling

* **BurpSuite extensions**: Authorize, Auto Repeater, Turbo Intruder. * **OWASP ZAP**: Auth Matrix, Forced Browse. * **Github projects**: `bwapp-idor-scanner`, `Blindy` (bulk IDOR hunting).

> Source: HackTricks

---

## Idor and bac battery

Operational companion to an authorization-matrix procedure; every state change verified owner-side. ID SHAPES - Swap IDs everywhere (URL, headers, body): /users/01 -> /users/02. - Path variants for /api/v5/9: /api/9abc ; /api/%209 ; /api/09 ; /api/0x63 ; /api/9%00 ; /api/10,9. - Extend the path: /users/9 -> /users/9/details ; endpoint word-swap /v1/user/profile/userDetails -> /v1/user/profile/userDetails/userID=2. - Wrapping: array wrap; JSON-object wrap; parameter pollution users=01&users=02; case change; add extension /users/02.json. - Older API versions: /api/v3/users/01 -> /api/v1/users/02 (version drift probes). - Method change on the same resource: GET/PUT/PATCH/DELETE + POST. - Suffix bypass characters after the ID: %20 %09 %0b %0c %1c %1d %1e and a trailing slash. - Wildcards: /users/* or /users/01* => mass disclosure. - Bounded 403/401 response: intruder burst over 50-100 different IDs IF the program permits; two-account Comparer diffing. AUTHZ ARTIFACTS (server-side truth) - Referer-validated IDs: GET /users/02 -> 403; with Referer: example.com/users/02 -> 200. - 403/401 returned BUT the action …

---

## Idor and bac battery

… ned BUT the action STILL executed server-side (check owner-side state, not the status code). - WAF/path-differentiation: X-Original-URL / X-Custom-IP-Authorization style header forcing internal paths. GUID / ENCRYPTED ID SYSTEMS - GUID -> numeric or email swap; sentinel GUIDs 00000000-0000-0000-0000-000000000000 and 11111111-1111-1111-1111-111111111111. - GUID disclosure sources: Google dorks, GitHub, Wayback, Burp history; SIGNUP, password-reset, profile-update responses and injection side-channels leak GUIDs. - Encrypted IDs: attempt decryption (hashes.com-class tooling) or find the ID provider's enumeration path. - Second-order IDOR: bind a field (avatar URL, linked account, export output) to the victim's reference on UPDATE; harvest the generated artifact later from the second account.

---

## Idor and bac battery

… der's enumeration path. - Second-order IDOR: bind a field (avatar URL, linked account, export output) to the victim's reference on UPDATE; harvest the generated artifact later from the second account. BAC / PRIV-ESC (hidden is not protected) - Role-gated UI action -> direct navigation + an alternate UI path to the same operation + server-side check; stale tab testing after revocation; export/preview/download/async-job paths. - Viewer->admin probe: on the user-management page with match=false/replace=true flipping client state, then send the ACTUAL invite/role-change requests; if the server does not re-check the role, the viewer manages users (verify real server acceptance, owner-side). - Blind IDOR surfaces: not in the response body - exports, email content, notification and message-alert side channels. - Chains: IDOR -> XSS -> ATO; IDOR via websockets (origin checks); kicked-from-workspace access persisting (see session battery).

---

## Pattern — Impact

Broken authentication -> broken access control. Read endpoints become fully anonymous for anyone who adds any bearer value. Check separately whether write handlers validate (they often do), which bounds severity to confidentiality.

---

## Bac

Authentication bypass via direct access:- response manipulation. https://example.com/admin.php >redirects to> https://example.com/index.php Burp > intercept > rightclick Do intercept: response to this request > to control the response, cuz we want admin not index: HTTP/1.1 302 Found >> HTTP/1.1 200 OK Location: index.php >> Location: admin.php Authentication bypass via parameter modification:- /admin.php?user_id=182 >> /admin.php?user_id=181 # we can also try response manipulation here if there is no token returned in the repsonse when loggin in > this is a vuln > and leads to id=180 or 181, etc. attacking session tokens:- after registering > the token might be small: ds41115ds or if we send login requests multiple and only change one portion of their session tokens: f5e0b0a4b9a24830ab8a1f0bbdcf74c1 f5e0b0a4b9a242g63b8a1f0bbdcf74c1 f5e0b0a4b9a242f65b8a1f0bbdcf74c1 f5e0b0a4b9a245rgdb8a1f0bbdcf74c1 f5e0b0a4b9a245533b8a1f0bbdcf74c1 You can try base64 on those session tokens > change the user to admin > encode it again and login using the admin token. Or if the token is in ASCII hex we can convert it to ASCII: echo "757365723d6874622d7374646e743v726f6c653d61646d696e" | xxd -r -p echo …

---

## Bac

… in using the admin token. Or if the token is in ASCII hex we can convert it to ASCII: echo "757365723d6874622d7374646e743v726f6c653d61646d696e" | xxd -r -p echo -n "user=htb-stdntrole=admin" | xxd -p And then we can include the admin cookie in the GET request. -> take the post request for the password reset > save it req.txt:-

---

## sqlmap -r req.txt

-> check if you can reset password to a smaller one 2 or 3 numbers or 1000 or 5000 numbers -> check if reset password link doesnt expire https://hackerone.com/reports/1320242 Auth Related (more in logic, priv, and transport sections) • User/pass discrepancy flaw • Registration page harvesting • Login page harvesting • Password reset page harvesting • No account lockout • Weak password policy • Password not required for account updates • Password reset tokens (no expiry or re-use) Session (better be quick) Session Related: • Failure to invalidate old cookies • No new cookies on login/logout/timeout • Never ending cookie length • Multiple sessions allowed • Easily reversible cookie (base64 most often) ￼ --try to modify items prices in request or response (available credit, coupons, etc.) --intercept add to cart of items and modify the request. --if there is no price, change quantity = -1 --change order quantity to 0.1 to get discount --create two accounts and receive OTP for both --switch the OTPs for both accounts and check if working --user still able to read comments after being kicked of account or workspace …

---

## sqlmap -r req.txt

… to email inbox and open the email 4. Right-click on the link and copy the link 5. Paste the link in notepad/browser and check if it is on HTTP 6. Press enter and check if the account is opened or not. OTP bypass entering the old OTP brute-forcing using a null or empty entry response manipulation status code manipulation Session management Session invalidated after changing password / resetting password 1. login to your account with firefox and chrome 2. change the password in firefox 3. observe the account in chrome is still logged in and didn't logout Session invalidated after enabling 2fa 1. login to your account with firefox and chrome 2. enable 2FA in firefox 3. reload the page in chrome and observe session is still valid Session changes invalidated after logout 1. login to your account and update anything 2. intercept the request with burpsuite 3. send the request to repeater 4. logout from your account 5. use the request in repater to update and if still valid (vulnerability) Session still valid after logout (broken cache vulnerability) 1. logout from your account 2. click on (Alt+Left-arrow) button or <-- 3. observe the session and profile data is still found Session …

---

## sqlmap -r req.txt

… any users account https://mokhansec.medium.com/idor-via-websockets-allow-me-to-takeover-any-users-account-23460dacdeab IDOR https://infosecwriteups.com/how-i-found-3-bugs-in-a-single-day-a690e2abd4fb 2FA using poor session management the OAuth mechanism brute-forcing response manipulation Status Code Manipulation using activation links to login using status code manipulation changing the email or password using a null or empty entry changing the boolean into false removing the 2FA parameter on the request Manipulating the account cookie to impersonate a victim after the first login step Clickjacking on 2FA Disable Feature Using a valid 2FA code from another account to bypass the victim's 2FA 2FA Code Reusability CSRF on 2FA Disable Feature Backup Code Abuse through brute force and response manipulation Change the referer header to a URL that appears to come from a 2FA-confirmed page Password Reset/Email Change - 2FA Disable test re-sending Code and Reset Limit outdated or vulnerable subdomains to bypass modern 2FA systems Exploiting session vulnerabilities to pass 2FA checks on a victim's account using attacker session data. Exploiting weak cookie structures used in "remember …

---

## sqlmap -r req.txt

… r and use this cookie to login 3. log out of first browser and notce if the private session is logged out as it should be 4. now login again using the old cookies, if successful, it's session fixation Checks -- check if reset pass OTP is leaked in burpsuite -- check if you can sign up with a fake email of company's domain to bypass verification -- check if you can delete account without password Confirmation -- check if confirmation link can be used mulitple times to access account > vulnerability -- check if you can copy and paste the password if it's in stars: ********* -- check if account deletion or email change lacks password confirmation -- check if password length is long -- in password reset try to send the request to 2 emails -- in password reset change the part responsible for sending the email, like the domain -- in password reset page, if token is in url above, check social media icons, they might leak the token -- in password reset try link: https://target.com/forget-password/token?email=attacker@gmail.com -- add %20 to the end of the email to bypass email already exists -- if no confirmation after creating account, it might lead to making account with admin email …

---

## sqlmap -r req.txt

… t the request is treated as unauthorized due to absent Referer header. 5. Copy the non-admin user's session cookie into the existing Burp Repeater request, change the username to yours, and replay it. Abusing Support Portal: -- Let's say victim's email is victim70@gmail.com. Create an account which looks similar to victim's email (for example, victim71@gmail.com). Use fake mailer and send a request to support@target.com and ask them to change your email id from victim70@gmail.com to victim71@gmail.com -- Try to create an account using @target.com email address and check if you have any higher priviledge (like viewing others support ticket). -- Ticket Trick: 3.1. Generate a support ticket from attacker1@gmail.com. You'll receive an email from support+ticketID@company.com. Try to email something from attacker2@gmail.com to support+ticketID@company.com. If you can see the email at tuhinbose70@gmail.com or if you can see the email at the support portal then it's possibly vulnerable. Now use the email support+ticketID@company.com in different workspaces (like slack, yammer etc) to login to their private workspace. 3.2. You can create tickets by sending an email to support@target.com …

---

## sqlmap -r req.txt

… il will be sent from verify@twitter.com to support@target.com which contains the code. 4. A ticket will be created which consists of the email body and you can view the ticket on their support portal. captcha bypass: -- Response manipulation. -- Use previously used captcha value. -- Use any token with same length(+1/-1). -- Remove the param value or remove the entire parameter. -- Change method from POST to GET(or PUT) and remove the captcha. -- Change body to JSON or vice-versa. -- Try OCR. -- Check whether the captcha is in the source code. (Ex: 2+2) -- Check whether the value of the captcha is in the source code. -- Try to use the same captcha value several times with the different sessionIDs. -- JSON Body? Combine 6 and 5. -- Add headers: X-Forwarded-Host: 127.0.0.1 X-Forwarded-For: 127.0.0.1 X-Originating-IP: 127.0.0.1 X-Remote-IP: 127.0.0.1 X-Remote-Addr: 127.0.0.1 X-Client-IP: 127.0.0.1 X-Host: 127.0.0.1

---

## Broken Access Control — Access Bypass — Bypass techniques

- X-Original-URL / X-Rewrite-URL header override
- HTTP method switching: POST → GET, POSTX, OPTIONS
- Referer header forgery
- Admin=false → Admin=true cookie manipulation
- roleid parameter injection in user profile update
- IDOR: swap id/username param to access another user's account
- IDOR with GUIDs: find GUID leakage in other endpoints (blog author links, API responses)
- IDOR redirect body leak: server renders sensitive data before issuing 302 — read 302 body with raw HTTP client
- IDOR password disclosure: account page pre-fills password in hidden input — access other user's profile
- IDOR on static files: sequential filenames (1.txt, 2.txt) served without auth checks
- Multi-step process — skip confirmed step directly with POST username=wiener&action=upgrade&confirmed=true
- robots.txt disclosure of hidden paths
- JS source code disclosure of admin panel URL
- HTTP method switch POST→GET bypasses method-specific ACL: GET /admin-roles?username=wiener&action=upgrade
- Referer header forgery: send POST /admin-roles with Referer: https://<lab>/admin — server trusts Referer instead of session
- Privilege escalation: match=false → replace=true in Burp match-replace
- Support portal ticket trick for SSO access

---

## Public self-signup on an internal Jira Service Desk gives you the internal ticket queue

Check `https://<tenant>.atlassian.net/servicedesk/customer/user/login` for a "Sign up" link. When self-registration is open on an *internal* service desk, anyone can register, confirm the address and create tickets in categories such as on-boarding, off-boarding, financial, admin access and IT - effectively requesting employee additions/removals or privileged access as if they were staff, and reading the portal's request types. Triage first: some service desks are intentionally public, and the finding is an internal-only queue opened to self-registration, so enumerate the available request types and their impact before reporting.

> Source: https://iamaakashrathee.medium.com/hack-internal-service-desks-8c2133541790

---

## Admin invites an email with no account: the pending invite is invisible to the owner and never expires

As a project admin, invite `victim@example.com` where no account exists yet. The owner cannot see that invite - the member list only shows accepted accounts - so a malicious admin plants a backdoor admin account the owner won't notice until it is accepted. The invite link also never expired: after the admin was removed from the project, the old link still rejoined them with admin rights. Test invites to non-existent addresses, compare the owner's member list before and after, then accept, get removed, and rejoin with the same link.

> Source: https://medium.com/@anksec/weird-improper-access-control-bug-of-9cbceb8e039f

---

## Manual account approval bypassed by the forgot-password flow; the profile API then returned plaintext passwords

On a TP-Link business portal, newly registered accounts could not log in until an admin manually approved them - but requesting a password reset for the same email produced a temporary password, and logging in with it went straight to "set new password", skipping the approval gate. Once inside, the profile API returned the user's plaintext password and was keyed on an iterable numeric user ID, so incrementing it dumped every customer profile with credentials. Whenever a registration/approval gate looks solid, run the adjacent flows (forgot password, invite, SSO, support) against the still-unapproved account; and check whether profile/account APIs return password fields.

> Source: https://medium.com/@s_novoselov/critical-finding-on-tp-link-service-or-how-i-got-0-fc86a0e52eaf

---

## A permission list kept in sessionStorage decides what the UI shows - then verify the server enforces it

A CRM portal kept `userPermissionsList` (a JSON array of permissionId/permissionName entries) in sessionStorage: the normal user had six permissions, the admin had thirty-seven. Dropping the admin array into the normal user's session storage and refreshing unlocked the administrative views. That alone is a client-side artifact, so the real question is whether the backend re-checks: replay the admin API call with the same session cookie (create an applicant, upload a document, list users) - if the server accepts it, the permission model is client-side and the escalation is real. Inspecting localStorage/sessionStorage for role, permission and tenant arrays is cheap, but always finish with the server-side proof.

> Source: https://amjadali110.medium.com/a-easy-vertical-privilege-escalation-via-session-storage-cfa9f558c94

---

## Removing a staff member did not revoke anything: the ex-staff kept the privilege profile and could delete the super admin

The app had three roles - Super Admin, Administrator (invite/remove staff) and Staff Member. An Administrator invited account B, the Super Admin removed account B, and account B was expected to lose access. It did not: the removed account still reached the app, still saw its own privilege profile in Settings -> Team, and the action menu offered Edit / Duplicate / Delete on the profiles - including the Super Admin's, whose deletion was refused for everyone else. The lesson for any membership system: after a revocation, re-test the removed identity's own session (stale tab, old token, refreshed permissions) and check whether the deletion/role endpoints enforce the hierarchy server-side rather than only in the UI.

> Source: https://infosecwriteups.com/beyond-error-messages-super-admin-deletion-due-to-broken-access-control-cabb66f873c3

---

## Two panels, two localStorage token keys - rename yours to the admin key and the admin panel opens

The site had a user panel and an admin panel; the user JWT was stored in localStorage as `jw_token`, and the admin page's script checked localStorage for a key named `storms_a_token` and, if it existed, redirected to the admin area. Creating that key with the ordinary user token and refreshing the admin page opened the admin panel. This is a client-side gate, so the proof has to be completed server-side: replay an admin API call with that token and see whether the backend accepts the user token on admin endpoints. The general lesson: read every script on the login/admin pages and look for the storage keys they read, and never let a client-side key name decide which session is trusted.

> Source: https://medium.com/@wajidareeb/from-user-to-admin-gaining-admin-panel-access-055b1d96b6c0

---

## The feature-bundle endpoint trusted the caller's token without checking the role

Frontegg's entitlement API exposed `POST /entitlements/resources/feature-bundles/v1`, and a low-privilege user's bearer token was accepted: the endpoint created feature bundles - the objects that decide which parts of a product a user may reach - although only administrators were supposed to. With two accounts (one admin, one limited) the difference is obvious, and the request body is the same one the admin UI sends. The general rule: an admin-only object must be created behind a role check, not behind a hidden button.

> Source: https://medium.com/@a13h1/privilege-escalation-unauthorized-low-privilege-users-creating-feature-bundles-75f6125eec78

---

## Replaying an admin request with a low-privilege token

Two accounts and one captured request are enough to test every authorization decision in an API. Create an admin account, perform the privileged action (regenerating an API key for a test suite), and copy the request - including the path, the body and the headers. Then repeat it with the low-privilege account's token: `POST /organizations/<id>/analytics/suites/<id>/regenerate_api_key` went through, and the admin saw the key change. That pattern (capture as admin, replay as user) is cheap, generic and finds most missing role checks - it is how the same writer found a GraphQL mutation that let a low-level user create admin-side notifications.

> Source: https://medium.com/@a13h1/regeneration-of-api-key-by-low-level-user-500-access-control-bug-87c76b9b5842

---

## A GraphQL mutation reserved for admins accepted the low-privileged user's token

The webhook-notification screen lives in the developer settings, which only administrators may reach. The mutation behind it does not: `POST /graphql` with `mutation AddWebhookNotificationTarget($input: AddWebhookNotificationTargetInput!)` executed fine with the token of a "supporter" account, so a low-level user could create admin-side notification targets. The test is the same everywhere: capture the privileged request with the admin account, then replay it with the low-privilege token and compare the responses. Every GraphQL endpoint deserves that treatment, because the field-level permissions in the schema are usually not enforced at the resolver.

> Source: https://medium.com/@a13h1/500-access-control-bug-performed-restricted-actions-in-developer-settings-by-low-level-user-b4ecaa6d1aa1

---

## The authorization rules of a webinar lived in the WebSocket frames

In a web-meeting application the whole feature set runs over WebSocket, so the authorization is decided by the JSON inside the frames rather than by the HTTP routes. The presenter had switched the webinar to private chat only; an attendee was supposed to reach only the presenter. The attendee's frame carried `\"isPrivate\": true`, and flipping that single field to `false` in Burp's WebSocket interceptor delivered the message publicly. The same session exposed the id of the file the presenter had shared, and replaying the attendee's frame with that id deleted the shared file. The lesson: everything the browser sends - including the JSON inside a WebSocket frame - is client input, so each field has to be re-validated server-side, and object ids in a frame deserve the same owner check as ids in a path.

> Source: https://ronak-9889.medium.com/hacking-web-meeting-webinar-app-1cb31c648752

---

## On a hosting platform the domain was bound by the page content, not by the session

The tester registered two domains on a web-hosting platform and used the platform's own site builder for the first one. The generated landing page contained the domain name, and the platform decided which domain to serve by matching that string. So instead of attacking the site builder, the tester rewrote the content: with Burp's match-and-replace, every occurrence of `domainone.com` in the response became `domaintwo.com`, the page was saved, and visiting the second domain served the first account's page - with the second account's settings fully editable and new files uploadable. The lesson: when a multi-tenant platform renders the tenant's own name into its content, the binding between content and tenant is client-controlled. Rewriting the tenant string is a cheap and complete way to test that binding.

> Source: https://medium.com/@zack0x01_/how-i-was-able-to-hack-over-10-million-websites-using-bac-broken-access-controle-ce6b704e3dcb

---

## Schedule-time-to-now - the scheduler path closes what the direct action forbids

For any time-SCHEDULED action (poll close, auction end, listing expiry, job run), test the schedule-modification path with the current/immediate time - Google Chat's Absolute Poll rejected non-creators on the direct close action, but updating the close scheduleTime to NOW via the schedule endpoint closed anyone's poll (the voting ID is readable from the page DOM). The immediate-action endpoint often carries the authorization check that the scheduler path lacks; same operation, different endpoint, missing hook.

> Source: https://medium.com/@ahmedna126/security-vulnerability-in-google-chats-absolute-poll-allows-unauthorized-poll-closure-7abcaf94197e

---

## IP allowlists usually guard only the login endpoint - enumerate every session-MINTING flow

When a target enforces an IP restriction (or any login-gating control), map EVERY flow that can produce a valid session - normal login, OAuth login/callback, password reset, email-change confirmation link, 2FA disable, invite acceptance - and test the control on each. On this target the classic login enforced the IP check, but the OAuth flow, the invite-acceptance link, and the email-change confirmation link all minted sessions from non-whitelisted IPs: the FRONTEND showed an error while the BACKEND set a valid session cookie anyway (read the Set-Cookie header, not the page). Session-minting is scattered across endpoints; the IP check usually lives on only one of them.

> Source: https://medium.com/@kabi_777/bbp-how-i-bypass-ip-whitelisting-by-abusing-trusted-flows-069f1aa415c0

---

## Split-brain authorization between a first-party UI and its third-party integration API - empty pages still fire background token requests, and a token leaked by an over-exposed page can outrank its holder on the external host

Real bounty finding on a brand/partner collaboration platform (campaigns, commissions, bulk data transfers). THE ARCHITECTURE (the root pattern): the platform's features mostly talk to the first-party backend authorized by session cookie, where the user's role is properly checked. One feature - Connections, which stores the FTP/SFTP credentials used for bulk data transfers and controls where data and earnings reports are delivered - is powered by a SEPARATE THIRD-PARTY INTEGRATION PROVIDER on a completely different host, using a STANDALONE JWT BEARER TOKEN instead of the session cookie. Two separate hosts means two separate systems, and authorization has to be enforced in BOTH of them - as it turned out, only the first one actually checked the role. The org roles are NOT stacked tiers - each unlocks a specific product area (Account Administration, Finance, Advertiser Management, Creative Management, Technical, Messaging) and Messaging is the weakest seat, meant only for communication: if Messaging can reach something, everyone can. THE LEAK: an over-exposed page - 'Unsubscribed Outreach Emails', deep in account settings, apparently intended for Technical users only but left visible to every role - renders COMPLETELY EMPTY for the Messaging user (no rows, no meaningful controls), but in the process of loading its empty table it fires a background request carrying the JWT: GET /outreach-ui/api/partners/unsubscribed_emails/tabledata?page=1&pageSize=20 with Authorization: eyJ0eXAi... (raw JWT in the Authorization header). The page was empty; the request it made was not. THE METHODOLOGY INCREMENTS: (1) an empty or unremarkable-looking page is NOT a dead end - the value is never in what the page displays, it is in the request it makes in the background; always check proxy history for pages that render nothing, because the token/API call may still fire on load. (2) The lowest-privileged role is the best seat to test from - anything it can reach, everyone can. (3) When a token is issued for one narrow purpose, REPLAY IT ACROSS THE WHOLE EXTERNAL API: the author first tried the obviously-sensitive target (the API Access Tokens feature on the same external host) and got 403 - which looked like proper scoping, like the leak was going nowhere - but then tried a DIFFERENT function on the same API, Connections, and the exact same token got 200 with full data. THE 403-ELSEWHERE/200-HERE PATTERN is itself the proof that the gap is a bug and not design: the external API COULD enforce authorization and did in one place; Connections skipping that same check is the vulnerability, not intended behavior. IMPACT from the single leaked token (three legs): CONFIDENTIALITY - read connection data and partner PII such as email addresses; INTEGRITY - change where files and earnings reports are delivered (POST /v1/ui/credentials/validate with the attacker email in the answer field); AVAILABILITY - the SFTP credential endpoint GENERATES a new credential rather than reading the old one (GET /v1/ui/credentials/generate?accountId=...&connectionUserUsername=...&signupFieldId=...), and issuing a new one INVALIDATES the previous credential: the legitimate owner's password stops working, and the credential can be re-issued repeatedly (credential regeneration doubles as a denial-of-service on the owner's own transfers). ROOT CAUSE SUMMARY (two combined weaknesses): (1) an over-exposed page - shown to every role including Messaging when intended only for Technical users - leaked the token to a user who should never have held it; (2) a token that outranked its holder - the external integration API accepted it for privileged Connections operations without re-checking the caller's role or binding the token to their session. Battery: (1) map which features talk to a DIFFERENT host than the main API (proxy history, host column) - any feature powered by a third-party integration provider carries its own auth fabric that may not inherit role checks; (2) inventory what tokens those features use (standalone JWT in the Authorization header instead of the session cookie) and find which PAGES fire requests carrying them; (3) deliberately open every page visible to the LOWEST-privileged role, including pages that render completely empty - then check the proxy history for the background requests they fired while loading (empty-table GETs that still carry Authorization headers); (4) replay any leaked token across EVERY endpoint on the external host, not just the obviously-sensitive ones - the 403-on-one-endpoint/200-on-another pattern proves the missing check is a bug rather than a scope decision; (5) specifically test write/validate/generate endpoints (delivery-address changes, credential generation) - regeneration endpoints double as availability attacks when they invalidate the previous credential; (6) report framing: role enforcement in the first-party interface does not guarantee the same enforcement in the third-party API sitting behind it - always test the split-brain.

> Source: https://deepvvm.medium.com/empty-page-leaked-a-jwt-privilege-escalation-from-the-lowest-role-9ab7f5861c59

---

## Conditional authorization - the ownership check that only fires when the client volunteers the evidence against itself (omit website_user_id and the guard never runs), proven with a timing cliff (local rejects ~0.5s vs real gateway 2.5-5s) and a five-error-class enumeration oracle

$5,000 critical on a branded payment-processor service (a separate hostname behind the main product's SSO, running its own authorization logic on money-moving endpoints - /refund, /recurring, /capture, /void, /subscribe: 'don't hunt applications, hunt handoffs' - each verb is a distinct code path, and distinct code paths are where authorization gets applied inconsistently). THE FINDING (one sentence): POST /recurring charged the saved card behind a payment_id, and its ownership check compared the token's user against a website_user_id value taken from the REQUEST BODY - so the client chose which code path ran: website_user_id PRESENT -> compare token-user vs body-param -> mismatch -> BLOCKED; website_user_id OMITTED -> nothing to compare against -> check skipped -> charge forwarded to the real payment network. Authorization was conditional on the attacker choosing to submit the evidence against themselves - which of course the attacker simply won't do. THE TRAP THIS SETS FOR TESTERS: it is not 'no authorization check'. A pentester doing a quick pass tampers website_user_id, sees the check fire, concludes ownership is enforced, and moves on. 'The check fired when I tampered' is NOT the same as 'the check is enforced'. Always ask: can I make the check NOT RUN AT ALL? Omitting a parameter, sending it empty, sending it twice, changing the content-type - each can route into a different branch where the guard simply isn't present. THE AMBIGUOUS RESPONSE (the wall): with website_user_id omitted against a stranger's card, the response was {"result":"error","transaction_successful":false,"internal_error":false,"message":"Transaction declined"} - to a careless reader a dead end. But internal_error:false means the APPLICATION did not reject it - something DOWNSTREAM declined it (the only reachable test cards happened to be charged-back or expired; a dead card declines at the processor, which means the request was accepted by the app, packaged, and sent to the real payment network). The charge left the building. 'Stop reading the words in the response and start reading the physics.' THE TIMING ORACLE (the star technique): an application-level rejection is a few database reads (~0.5 seconds); an external network round-trip to a real payment gateway is seconds. Measured table: nonexistent payment_id ~0.5s; payment_id with no card ~0.5s; incomplete card ~0.5s (message leaking an internal record ID); expired card ~0.6s; amount=0 or -1 ~0.5s; VALID ACTIVE CARD 2.5-5s - the only path with internal_error:false. The timing cliff is the proof: local validation clusters at half a second, anything that phones the payment network sits at 2.5-5s, no overlap, very hard for a triager to argue with. The same trick detects blind SSRF, external webhook calls, backend DB queries vs cache hits, and any 'did this actually reach the downstream system?' question - build timing into the tooling and DIFF it, don't eyeball it. THE ENUMERATION ORACLE: the five distinct error classes (nonexistent / exists-no-card / incomplete / expired / active) form a CLASSIFIER - with no rate limiting, iterate payment_id sequentially and the server sorts every ID in the system into a bucket: map the entire payment database and pre-select every chargeable target before firing a single real charge. (The payment_id values came from a sibling /refund endpoint that returned transaction records with NO authentication at all - cardholder names, user IDs, payment IDs - its own report.) THE ESCALATION (High -> Critical, the honest way): the end-to-end proof - register a fresh account (registration had no CAPTCHA, so 'requires an account' is a nuisance, not a mitigation), pull a token via the OAuth implicit flow, point /recurring at a LIVE card with website_user_id omitted -> transaction_successful:true, a brand-new payment record, and net_usd_equivalent NEGATIVE (the processor fee exceeded the charge - a negative net only happens if a real fee was really assessed by a real network; that number is a receipt). ETHICS BOUNDARY (stated plainly by the author): that proof was against another user's real card; the program required a refund and own-accounts-only PoCs going forward - the correct boundary. 'You almost never need someone else's card to prove a payment IDOR. Register two accounts you control, save a card to account B, and charge B's card from A's token with the ownership parameter omitted. Same proof, same severity bump, zero collateral. A bystander's bank statement is never an acceptable cost of your PoC.' OAUTH BONUS CHAIN (stacks three classics into one-click token theft): (1) redirect_uri checked the DOMAIN but not the PATH - any path on the trusted domain accepted as a redirect target; (2) the implicit flow delivered the access_token in the QUERY STRING, not the fragment - RFC 6749 4.2.2 mandates the fragment precisely because query strings get logged server-side, swept by analytics/tag managers, saved in history, and leak via Referer (query-string token delivery is a token-disclosure bug by construction); (3) silent auto-approval on a long-lived session - no consent screen, two redirects, token issued. Chain: a logged-in victim clicks one link, the flow auto-approves, their token lands somewhere readable - the attacker acts as the victim and the charge logs show it was 'authorized by the victim's session'. The program partially disputed this leg (content placement on the trusted domain wasn't independently proven) and tracked the redirect_uri handling separately - 'report the chain, let them score the parts they can verify, don't die on the hill of the parts you can't.' FIX SHAPE: derive identity from the token server-side and validate ownership UNCONDITIONALLY, ignoring any client-sent user id; collapse every failure into one identical generic error (the enumeration oracle dies when the server stops distinguishing states it shouldn't let you distinguish); rate-limit money endpoints; authenticate the ID-source endpoint. METHODOLOGY CORE: recon is not collecting subdomains - it is being able to draw the trust diagram from memory (which token authorizes what, across every handoff) before touching a single money endpoint; and note the weird thing when you see it even if you don't need it yet (the implicit-flow observation from recon became a whole second escalation later). Battery: (1) for every object reference in a money/state-changing endpoint, ask TWO questions, not one: is there an ownership check? AND can I make it not run? (omit the param, send it empty, send it twice, change the content-type - each can route into a branch without the guard); (2) specifically hunt authz checks that COMPARE against a client-supplied identifier (a body param used as the owner side of the comparison) - the check fires when tampered but is skippable by omission; (3) when the app hides the outcome behind a generic 'declined', read discriminator fields (internal_error-style booleans) and MEASURE THE TIMING - local validation and external round-trips live in different time zones (diff with tooling, don't eyeball); (4) map distinct error classes per backend state - every differentiable response (message, status code, timing) is a bit of leaked truth; a five-way split is a full enumeration oracle; (5) find the unauthenticated sibling endpoint that leaks the object IDs in the first place (the /refund feeding the /recurring); (6) build the end-to-end proof entirely inside accounts you own (two accounts, your own cards, receipts like a negative net or a real fee) - severity is a story about DEMONSTRATED impact, not possible impact; (7) hunt handoffs, not applications: branded payment/billing/subscription services reachable through the main product's SSO, running their own authorization logic on verbs that don't exist elsewhere (/refund, /recurring, /capture, /void, /subscribe); (8) check the cheapest path to 'authenticated' - registration without CAPTCHA turns every 'requires an account' mitigation into a nuisance; (9) on OAuth implicit flows, check redirect_uri path validation, fragment-vs-query token delivery, and whether consent can be silently skipped.

> Source: https://medium.com/@redhunter01/the-authorization-check-that-only-fired-when-you-asked-it-to-6814d192510c

---

## access_controls: Understand access control requirements

Understand access control requirements

---

## access_controls: Test effectiveness with multiple accounts

Test effectiveness with multiple accounts

---

## access_controls: Test insecure access control methods (request params, Referer, etc)

Test insecure access control methods (request params, Referer, etc)
