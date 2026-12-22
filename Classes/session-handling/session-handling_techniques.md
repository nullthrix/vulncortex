# Session Handling — Techniques

16 step-by-step write-ups.

## Active Sessions Not Invalidated After Password Change (P4)

**Target:** Web application (redacted)

**Severity/Bounty:** P4

1. Log in with valid credentials and keep the session active.
2. Change the account password from account settings.
3. Open the original session in another browser or incognito window.
4. The old session remains fully usable - actions can still be performed after the password change.
Root cause: The application did not revoke or rotate existing session tokens when the password changed.

> Source: https://medium.com/@cybershree/easy-p4-bug-failure-to-invalidate-sessions-post-password-change-56a3aee9e8cc

---

## Session Invalidation Failure — a Downgraded Admin Keeps Admin Privileges

**Target:** SaaS dashboard with team role management

1. Create an account with admin rights in a team workspace.
2. Invite a second user and exercise promote/demote to learn the role-management requests.
3. Downgrade the admin account to a normal user while keeping its existing session alive.
4. Without re-login, replay the admin-only requests (add/remove team member) from the old session.
5. Confirm the actions still succeed even though the dashboard shows a normal user — authorization is not re-checked per request.
Root cause: Role changes did not invalidate existing sessions and the server authorised requests from cached session state instead of re-checking the user's current role.

> Source: https://medium.com/@hawkeye69669/breaking-boundaries-discovering-session-invalidation-failures-in-user-roles-84711777f9f2

---

## Session Cookie Still Valid After Logout (NASA, Rated P5)

**Target:** NASA web application

1. Log in to your account and export the session cookies with a cookie editor.
2. Log out, then log back in so the app issues a fresh session.
3. Load the OLD cookies into a different browser/profile and request an authenticated page.
4. The old session is still accepted — logout did not invalidate the server-side session.
5. Report as session-management failure (NASA accepted, rated P5/informational).
Root cause: Logout only cleared the client-side cookie; the server kept the session valid, so a captured cookie continued to authenticate after the user logged out.

> Source: https://rootxabit.medium.com/part-2-the-next-chapter-in-my-nasa-bug-hunting-journey-1d6338c5f017

---

## CVE-2022-41542: session stays valid after logout (client-side cookie clearing only)

**Target:** Redacted web application

**Severity/Bounty:** Not stated (CVE assigned)

1. Log in and save the session cookie.
2. Log out through the UI.
3. Replay any authenticated request with the saved cookie.
4. The server still accepts it - logout only cleared the cookie in the browser and never invalidated the session server-side.
Root cause: Logout is implemented entirely client-side; the server keeps the session alive, so a stolen or captured cookie remains usable after the user logs out.

> Source: https://medium.com/@sc0p3hacker/cve-2022-41542-session-mis-configuration-in-devhub-application-ca956bb9027a

---

## Sessions are not invalidated after a password change (insufficient session expiration)

**Target:** HackerOne program (redacted)

**Severity/Bounty:** Low severity

1. Register an account and sign in from two browsers (Chrome and Firefox).
2. Change the password in Chrome, then log out of Chrome and log back in.
3. In Firefox - still holding the old session - update profile details and save; the write succeeds.
4. Refresh Chrome and observe the change, proving the old session is still fully authorised.
5. Report insufficient session expiration: a stolen session survives a password reset, so the victim cannot revoke an attacker's access.
Root cause: Password change updates the credential but does not revoke existing session tokens, so any previously issued session remains valid indefinitely.

> Source: https://medium.com/@geethugiri1998/failed-to-invalidate-session-after-password-change-insufficient-session-expiration-a75a12373d33

---

## The legacy signup auto-login token never expired, could be replayed, and survived a password reset

**Target:** Application with SSO and a legacy signup form (bug bounty)

**Severity/Bounty:** High (persistent access to the victim's account)

1. The site authenticates through SSO, but a second registration form on another subdomain creates the account and the session on the main application instead - and hands over an auto-login token so the user is not asked to log in again.
2. Test the token's lifecycle: it does not expire (tested over weeks), it can be used more than once, and it is not invalidated when the account owner uses "I forgot my password" and sets a new password - the old token keeps working.
3. Combine it with the missing e-mail verification: register an account with an address you do not own. When the real owner later registers (or resets) the account, the attacker's password and session survive.
4. Impact: persistent access to the victim's account and its sensitive data (in the author's case financial data), even after the victim recovered the account.
5. Report the four issues separately but note the chain: auto-login tokens must be single-use, short-lived, bound to the session they were issued for, and revoked on any credential change; registration must verify the address before the account can be used.
Root cause: The auto-login token issued at registration had no expiry, no single-use enforcement and no revocation on credential change, so an attacker-held session outlived the victim's password reset.

> Source: https://medium.com/@aa.pietruczuk/account-pre-hijacking-using-auto-login-token-94ad3da7f3d6

---

## A P5 XSS in the reset field plus a hidden sessions page turned into a full account takeover

**Target:** Application rated P5 by Bugcrowd, later re-rated

**Severity/Bounty:** $500 (after the escalation)

1. The password-reset form reflects its input into an HTML attribute: `test"><script>alert(document.cookie)</script>@test.com` fires, so the report was filed as a plain XSS - and triaged P5 (informational, no bounty).
2. Instead of accepting the rating, look for what the XSS can reach. A hidden page `https://target.tld/sessions` lists the sessions with their ids, the user names and - this is the flaw - the passwords.
3. Rebuild the payload so the script steals the victim's session id and sends it out (fetch to your own host with the id in the query string).
4. With the victim's session id in hand, open the sessions page yourself: the row for that session shows the user's credentials.
5. Log in with them: full account takeover, which is what the re-rated report described.
6. The lesson: a P5 XSS is only P5 until you look at what the script can reach. Before filing, enumerate the pages the same session can open and ask which of them holds a secret the attacker could not otherwise get.
Root cause: The sessions administration page exposed session ids together with the users' passwords, so a reflected XSS that stole a session id turned a low-rated issue into a complete account takeover.

> Source: https://hasanka-amarasinghe.medium.com/from-p5-to-payday-escalating-reflected-xss-to-account-takeover-bc25a171a3d5

---

## The Salesforce Aura token sat in localStorage, so an analytics-endpoint XSS became an account takeover

**Target:** Medical application running on Salesforce (bug bounty)

**Severity/Bounty:** Critical (account takeover)

1. waybackurls surfaced an old endpoint that the app no longer links to, and it reflected an analytics parameter without sanitising it: a plain reflected XSS.
2. Host your script on HTTPS (an HTTP script is blocked as mixed content on an HTTPS page) and import it from the payload - now you run arbitrary script in the application's origin.
3. Look at what the application itself sends: all the profile updates go to the Salesforce Lightning endpoint `POST /s/sfsites/aura?r=&aura.ApexAction.execute=1&...` with the parameters `message`, `aura.context`, `aura.pageURI` and `aura.token`.
4. The `aura.token` is not in a cookie - read it from localStorage: `localStorage.getItem('$AuraClientService.token$siteforce:communityApp')`.
5. With that token (and the account ids the aura calls accept) you can read and change records for other accounts - the account id is fetched from an endpoint that only needs the token.
6. Report the chain: reflected XSS on an archived endpoint -> localStorage token theft -> impersonation of other Salesforce accounts. Fix the reflection, keep the Aura token out of localStorage, and never let a token alone authorise data access.
Root cause: An XSS on an archived endpoint could read the Salesforce Aura token out of localStorage and use it to query and modify other accounts' records.

> Source: https://swehtpantz.medium.com/account-takeover-4-and-a-click-please-454c035aa3b6

---

## Microsoft session fixation pair - Mail desktop logout keeps you logged in, SharePoint swaps accounts by URL email

**Target:** Microsoft Mail desktop app + SharePoint (e.g. uber.sharepoint.com)

**Severity/Bounty:** -> (Microsoft-acknowledged; one fixed silently)

1. Mail desktop session fixation: log into the Mail desktop app with account A, then log out and try to log back in - you are logged in WITHOUT a password, bypassing even 2FA.
2. Reproduction requires only that the email address was previously used on that machine: any account previously logged in on the app can be re-entered passwordlessly by knowing the address.
3. SharePoint session fixation: on login, SharePoint embeds your email address in the URL (https://<tenant>.sharepoint.com/_layouts/15/sharepoint.aspx?...&email=...).
4. Instead of invalidating on account switch, changing the email parameter in the URL grants access to a DIFFERENT account - multiple accounts can be open simultaneously in extra tabs.
5. One issue was fixed silently before publication (and the author notes it could still be bypassed); the pattern stands as a class.
6. Technique: (1) after any logout, always attempt a bare re-login with no credentials; (2) wherever an identifier (email/user) rides in the URL, mutate it while keeping the session - session-binding bugs surface as cross-account access.

Root cause: Logout and account-switch flows fail to invalidate server-side sessions: the desktop mail app re-authenticates previously-seen accounts without credentials, and SharePoint honors a URL-embedded email as the account selector.

> Source: https://infosecwriteups.com/my-hunt-discovering-microsoft-bugs-f6a9c790bec0

---

## Old sessions never die - password change leaves every other logged-in session alive

**Target:** www.Redacted.gov (government site)

**Severity/Bounty:** -> (session invalidation flaw)

1. Log in with the SAME account in two browsers simultaneously (Chrome + Firefox) at https://www.Redacted.gov/log-in/.
2. Change the password in Chrome via https://www.Redacted.gov/account/... (the account settings page).
3. Return to Firefox and keep using the application: the session signed in with the OLD password is still fully valid - no re-authentication prompt, no invalidation.
4. Impact: a victim who changes their password to evict an attacker (or after credential compromise) FAILS - the attacker's stolen session survives the password rotation.
5. Report: sessions must be revoked on password change.
6. Technique: the two-browser password-change check belongs in every auth test - log in twice, rotate the password in one, refresh the other; survival of the second session is a session-invalidation flaw and the impact statement writes itself (password rotation does not evict a compromised session).

Root cause: The application does not invalidate existing sessions when the account password changes, so sessions created with the old credential persist after rotation.

> Source: https://medium.com/@saeidmicro/logic-bug-old-session-does-not-expires-after-password-change-cd1fca05c33e

---

## Session fixation chain - a cookie-injection endpoint plants your session in the victim's browser

**Target:** weakauth.main.com / optout.main.com (undisclosed)

**Severity/Bounty:** -> (ATO chain)

1. Primitive 1 - no session rotation: authenticate on the site and observe the session cookie is NOT reissued - the pre-login cookie value survives and is merely upgraded to an authenticated session (session-fixation primitive).
2. Primitive 2 - cookie injection: find the opt-out endpoint on optout.main.com that creates an opt-out cookie: GET /optout?client=<name> sets a cookie named <name>!disableClient - but the client parameter is UNSANITIZED.
3. Inject a semicolon to escape the cookie context: client=myDemoCookie%3dBadBadSession%3B+NotSoDemo - the ; terminates the cookie so everything after becomes an attribute, planting an arbitrary cookie (your session cookie) scoped to the whole main.com domain.
4. Chain: send the victim the injection link that sets YOUR session cookie in their browser.
5. When the victim authenticates on the site, their login upgrades the shared (fixed) session cookie - the attacker's session is upgraded with the victim's privileges; logout on either side also kills the other.
6. Technique: (1) always check whether the session cookie VALUE changes across login (fixation primitive); (2) any endpoint that reflects a parameter into a Set-Cookie name/value is a cookie-injection surface - test ; (attribute escape) and = (value split) to plant arbitrary cookies domain-wide; (3) fixation + cookie injection + no-rotation = full ATO without touching the victim's credentials.

Root cause: The application does not rotate the session identifier at login, and the opt-out endpoint reflects an unsanitized parameter into a Set-Cookie header, allowing an attacker to fixate their own session cookie in a victim's browser.

> Source: https://infosecwriteups.com/session-fixation-cookie-injection-leading-to-ato-write-up-98e29d2851b9

---

## Cookies never rotated on logout - old values re-accepted while a session is live elsewhere

**Target:** Shopify Exchange (HackerOne, disclosed report 1162443)

**Severity/Bounty:** -> ($500)

1. Log in with Google SSO in browser 1; save the session cookies to a notepad.
2. Log out in browser 1 - then log in again with Google SSO, which generates NEW cookies for the active session.
3. In browser 2, load the OLD saved cookies and visit the application - the stale cookies are accepted and you are in the account.
4. Nuance: the old cookies do not work after a plain logout - they work while the user's session is ACTIVE somewhere else (browser 1 logged in). The application re-accepts the pre-logout cookie value because logout never assigns a NEW session cookie value; the identifier space is reused.
5. An attacker holding an old cookie value (XSS exfil, shared machine, proxy logs) can regain access whenever the legitimate user is logged in.
6. Rewarded $500 by Shopify.
7. Technique: test BOTH login methods (password and SSO) - SSO flows are more likely to reuse cookie values across sessions; the sequence is save cookies -> logout -> re-login (new cookies) -> replay old cookies while the new session is live. Also try the same after password-only logout.

Root cause: The application does not assign a new session cookie value on logout, so previously-issued cookie values remain valid whenever the account has an active session elsewhere.

> Source: https://medium.com/@niraj1mahajan/uncovering-the-hidden-vulnerability-how-i-found-an-authentication-bypass-on-shopifys-exchange-cc2729ea31a9

---

## OAuth ghost sessions - revocation and password change never reach the relying party

**Target:** multi-billion-dollar company (Domain A IdP + OAuth-connected Subdomain B)

**Severity/Bounty:** $$$$ (substantial; initially dismissed by other programs)

1. Domain A (the main service) authorizes Subdomain B via OAuth; B holds an active session with account access.
2. On Domain A, revoke Subdomain B's OAuth authorization in the connected-apps settings.
3. Also change the Domain A password - the strongest self-defense action a user can take.
4. Return to Subdomain B: the session is STILL ACTIVE with full account access - neither the revocation nor the password change propagated to B's session.
5. Impact: unauthorized access persists after the user believes they have secured the account. Initially dismissed by several programs; a multi-billion-dollar company validated the chain with a $$$$ bounty.
6. Technique: (1) for every OAuth-connected subdomain/service, test the FULL kill chain - revoke the authorization, change the password, log out of the IdP - then check whether the relying party's EXISTING session (and its refresh tokens) actually dies; (2) the flaw is propagation, not issuance: the RP's session was legitimate when created, but no revocation event ever reaches it; (3) frame impact as persistent post-revocation access (the user's mental model of 'revoke = lock out' is broken) and expect pushback - some programs only accept it once the chain is demonstrated end-to-end.

Root cause: Revoking the OAuth authorization and changing the password on the identity provider did not invalidate or propagate to the relying party's established session, leaving a ghost session with full account access.

> Source: https://anonysm.medium.com/discovering-a-session-persistence-vulnerability-225e4b38e605

---

## Split-token swap - when a session token concatenates USER_ID and session value, test whether the server validates the binding

**Target:** redacted app (Google-login two-step OAuth)

**Severity/Bounty:** full account takeover, zero user interaction

1. Two-step login: POST /auth/login/google-v3 exchanges the Google token for an app session token; POST /oauth2/exchange then trades that session token for the final access_token.
2. The intermediate session token's structure was visibly two-part, e.g. UKP!75ac38...!e3f1f9... - the first part the USER_ID, the second part the unique session value.
3. The exchange endpoint validated ONLY the session value: the USER_ID half was carried along unverified - identity window-dressing.
4. Swap the USER_ID part in the Authorization header for a victim's ID (any user ID observed in the app) and replay POST /oauth2/exchange - the server returns the victim's access_token: the session was authenticated, but the token's authority was never bound to it.
5. Technique: (1) whenever a token, cookie or header visibly concatenates an identity field with a session/random field, treat each part as an independent test variable - swap the identity part while keeping the session part and check whether the response changes ownership; (2) test identity fields carried in the Authorization header, not only in URLs and bodies - header-carried IDs are routinely missed in IDOR passes; (3) the bug class is "session validated, authority not" - a valid session minting tokens for arbitrary user IDs; (4) chain impact immediately: the returned access_token unlocks all app features and personal data of the impersonated user.

Root cause: The /oauth2/exchange endpoint validated only the session-value half of the composite session token and never checked that the USER_ID half belonged to that session, so substituting any user's ID in the Authorization header minted an access token for that user.

> Source: https://medium.com/@ahmedramadan.ar16148/when-a-session-token-isnt-enough-a-full-account-takeover-story-cf99421bb1e3

---

## Exposed /storage/sessions/ directory - session files named <cookie><id> let anyone hijack live sessions

**Target:** employee-facing web app (login-only front page, public bug bounty program)

**Severity/Bounty:** critical (employee account hijack, unauthenticated)

1. Recon the employee-facing domain that shows only a login page: run directory brute-force with dirsearch -u target.com -r (recursive).
2. Note a /storage/ path returning 200 OK; enumerate its subdirectories (framework storage layout: three subdirs, one named sessions).
3. List /storage/sessions/: files follow the pattern <cookie_name><session_id> (e.g. yc_session<FUZZ>).
4. Correlate with the site's own session cookie (yc_session=FUZZ): the file NAME encodes the live session identifier.
5. Pick any exposed session file, take its suffix, and replace your own cookie's value with it.
6. Reload - you are now inside that employee's account without a password (impersonation of arbitrary active sessions, including admins).
7. Technique: (1) add /storage/sessions/ (and framework storage paths generally) to directory wordlists - framework apps keeping session files under a web-served storage path leak the store wholesale; (2) when a session-file listing is exposed, the filename itself is the credential - match it against the site's cookie name prefix; (3) no guessing or brute force is needed, making it a clean unauthenticated ATO on otherwise login-only surfaces.

Root cause: The application stored server-side session files inside a web-accessible directory (/storage/sessions/) with directory listing enabled, and the session file names embedded the live session identifiers, so any unauthenticated visitor could read valid session IDs and impersonate the accounts.

> Source: https://medium.com/@ahmadzuriqi4/critical-session-management-vulnerability-leading-to-account-hijacking-ec71e966265a

---

## Session token echoed in the signup success-redirect URL, never expires, and is Google-indexed - $15,000 PII exposure chain

**Target:** financial services platform (HackerOne 3x campaign; signup flow carries SSN/address/employment data)

**Severity/Bounty:** critical ($15,000)

1. Flank a hardened main app: campaign targets get saturated on core functionality - work the overlooked edges (signup/application flows that handle the most sensitive data).
2. In the multi-step signup, note the Set-Cookie assigning the session token (opaque SHA-1-style hash, path=/) and keep it in mind as you progress.
3. At the final step, the success redirect embeds the session token in the URL: /apply/information/?s=success&token=<redactedSession value>.
4. Confirm the token is the session: replay it as the redactedSession cookie on the application-status page - all submitted PII (SSN, DOB, address, employment) returns with no authentication.
5. Confirm it never expires: opaque hash tokens carry no expiry mechanism (unlike JWT exp claims) - a leaked one is valid indefinitely.
6. Hunt wild exposure: Google dork the signup path (site:example.com /apply/) - indexed signup URLs contain real users' tokens; take a token from a search result, replay it as the cookie, read the victim's PII.
7. Check history: Wayback snapshots of the signup URLs (web.archive.org/web/*/https://example.com/apply/information/*) contain tokens that are STILL valid - months/years old; harvest more URLs with gau (AlienVault, CommonCrawl).
8. Check third-party leakage: search your own token in Burp HTTP history - the signup URLs were transmitted to bat.bing.com and google-analytics.com via tracking scripts.
9. Technique: (1) opaque session tokens have no built-in expiry - always test whether a leaked token dies; (2) the SUCCESS-REDIRECT URL is the classic token-leak vector (URLs are indexed, logged, stored in history, and shipped to analytics); (3) pair the URL leak with the live-Google index (not just archives) for real-user tokens; (4) grep your own Burp history for your token to discover every third party it reaches.

Root cause: The signup flow echoed the persistent, non-expiring session token in the success-redirect URL query parameter, and those URLs were indexed by search engines, archived publicly, and transmitted to third-party analytics, so anyone could harvest real users' tokens and replay them as cookies to retrieve SSNs and other PII without authentication.

> Source: https://medium.com/@moblig/exposing-pii-and-ssns-through-persistent-session-tokens-15-000-bug-bounty-293ab06c1606
