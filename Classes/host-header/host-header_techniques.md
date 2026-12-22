# Host Header Attacks — Techniques

5 step-by-step write-ups.

## Hhi

**Target:** N/A (reference: NOTES)

X-Host:
X-Forwarded-For:
X-Forwarder-Host:
X-Forwarder- Server:
Forwarded:
X-HTTP-Host- Override:
X-Forwarded-Proto headers:
X-Originating-IP:
X-Remote-IP:
X-Remote-Addr:
X-Client-IP:
X-Original-URL:

Reports:-
password reset link manipulation
1. Access the password reset page of the target application.
2. Intercept the HTTP request using Burp Suite or similar tools.
3. Modify the Host header to a malicious domain (e.g., evil.com).
4. Submit the request and wait for the password reset email.
5. Check the email for the reset link, which should now point to evil.com.
Cache Poisoning via Host Header Injection
1. Identify a web application that caches responses based on the Host header.
2. Intercept a request and modify the Host header to a different domain (e.g., poison.com).
3. Observe that the response is stored in the cache under the poisoned host.
4. Access the application with the poisoned Host to confirm that cached content is served.
SSRF through Host Header Injection
1. Intercept a request and modify the Host header to an internal IP address (e.g., 127.0.0.1).
2. Send the request and monitor the server's response.
3. If successful, the response should contain information from the internal service.
Header injection in the referer
Referer: https://r1otnetsec.herokuapp.com/
then check the inbox
Root cause: N/A (reference technique, no target context)

---

## Password reset poisoning via X-Forwarded-Host on a video-streaming VDP (HOF)

**Target:** Video streaming platform (VDP, redacted)

**Severity/Bounty:** Hall of Fame

1. Go to \"forgot password\", submit your own address and intercept the request in Burp.
2. First try replacing `Host:` with `evil.com` - the app errored, so the Host header itself is validated.
3. Keep `Host: target.com` and add `X-Forwarded-Host: evil.com`; the request returns the usual 200.
4. Check your inbox: the reset mail now contains `https://evil.com/account/change-password/token=...` - the link is built from the forwarded host.
5. Also try a duplicate `Host: target.com` + `Host: evil.com` pair and `X-Forwarded-Proto`/`X-Forwarded-Server`/`X-Host` variants; one of them usually survives the front-end filter.
6. Exploit: request a reset for the victim with the poisoned header; when they click the mailed link, the token lands on your server and you set their password.
7. Report the trusted proxy header; the app must build links from a configured base URL, never from request headers.
Root cause: The password-reset link is built from the client-supplied X-Forwarded-Host header, so an attacker can point the victim's reset token at their own host and complete account takeover.

> Source: https://infosecwriteups.com/password-reset-poisoning-with-host-header-injection-345b902a9ca5

---

## X-Forwarded-Host confused the load balancer into sending the session cookie to the attacker, and an XSS made the browser deliver it

**Target:** Drupal site behind a cookie-checking load balancer (pentest, NDA)

**Severity/Bounty:** Not stated (critical, cookie theft past HttpOnly)

1. Map the auth flow: the load balancer reads the session cookie, asks the authz server whether it is valid, then proxies. Invalid cookies get a 403 or a redirect to the IdP.
2. Send a request with `X-Forwarded-Host: <collab>`: the load balancer uses that header when building the authz request, so the cookie (including HttpOnly/Secure ones the browser never exposes to JS) arrives at the Collaborator.
3. Confirm the behaviour with a plain request first, then find an XSS on the same origin (a Drupal CKEditor field here, lightly obfuscated to pass the filters).
4. Payload: an XHR to the application root that sets `X-Forwarded-Host: https://<collab>` - the browser attaches the cookies automatically because the request is same-origin, and the load balancer forwards them to the attacker host.
5. Replay the stolen cookies in your own session to confirm account access; report the LB behaviour and the chain (XSS is the delivery, header confusion is the exfiltration primitive).
6. Test the other hop headers the same way: `X-Forwarded-Proto`, `X-Forwarded-For`, `X-Original-URL`, `X-Rewrite-URL`, `Forwarded` - note which ones the edge trusts for URL construction.
Root cause: The load balancer built its authorization request from the client-supplied X-Forwarded-Host header, so a same-origin XHR could redirect the session cookie to an attacker host regardless of HttpOnly/Secure.

> Source: https://infosecwriteups.com/exploiting-incorrectly-configured-load-balancer-with-xss-to-steal-cookies-99d7cb6129d7

---

## X-Forwarded-Host injection poisoning the post-password-change redirect ($300, AT&T)

**Target:** sso-test.att.com (AT&T, HackerOne)

**Severity/Bounty:** $300

1. Test the registration/password-reset surface on sso-test.att.com for Host header injection: send POST /password-reset with Host: hacker.com - the emailed reset link still uses the legitimate host (classic poisoning blocked).
2. With Burp's Collaborator Everywhere extension active in the background, a collaborator URL appears during the reset flow - the culprit is the injected X-Forwarded-Host header.
3. Send POST /password-reset with Host: sso-test.att.com and X-Forwarded-Host: mysite.com; the emailed token link is legitimate (https://sso-test.att.com/password/reset?token=...).
4. Open the reset link and change the password - the REDIRECT after the password change goes to mysite.com: the post-reset redirect honors the X-Forwarded-Host captured at reset-request time.
5. An attacker can steal the flow (token/phishing surface) and impersonate sso-test.att.com; initially closed informative, reopened after review and triaged ($300).

Root cause: The password-reset flow builds the post-change redirect from the request's X-Forwarded-Host header instead of a trusted configured origin.

> Source: https://medium.com/@imusabkhan/a-journey-into-unusual-header-injection-693cc0ddecc6

---

## Reset-link poisoning when the Host validator only checks the suffix - the colon makes attacker.com:target.com pass

**Target:** private program (Keycloak SSO, login.redacted.com)

**Severity/Bounty:** account takeover (bountyed, fixed within a week)

1. Keycloak reset-credentials flow: POST /auth/realms/<realm>/login-actions/reset-credentials?... with the victim username in the body - intercept it and look at how the emailed reset link is built.
2. Classic attempts fail: Host: login.redacted.com.burpcollaborator.com (the suffix is now the collaborator domain), plus X-Forwarded-Host and the usual spoof-header set - all rejected.
3. Map what the validator actually matches: the server accepts Host values only when they END with login.redacted.com.
4. Host: burpcollaborator.com.login.redacted.com satisfies the suffix check and the reset link reflects the collaborator subdomain - BUT the mail-builder mangles it: the link becomes abc.burpcollaborator.login.redacted.com (the .com after burpcollaborator is stripped and the company domain appended) - an unresolvable host, no pingback, no token.
5. The colon trick: Host: abcd.burpcollaborator.com:login.redacted.com - an HTTP Host header value is syntactically host:port, so the string still ENDS with login.redacted.com (the suffix check passes) while the host PORTION is abcd.burpcollaborator.com. The link builder uses the host portion: the emailed reset link arrives as https://abcd.burpcollaborator.com/auth/realms/.../login-actions/action-token?key=ey...
6. The victim clicks the link - the action-token key hits the Collaborator with a full HTTP pingback; replay the token on the real host to set the victim's password - account takeover.
7. Reported with a request for the internal explanation of why the colon worked; fixed within a week and a bounty awarded.
8. Technique: (1) when Host header injection looks blocked, determine WHAT the validator matches - a suffix/endsWith check is satisfied by appending :target.com after your own domain, because Host is host:port and the raw string still ends with the legitimate domain; (2) if the reflected link gets mangled by domain-appending logic, the colon form usually makes the builder take the pre-colon host as the link host; (3) Keycloak's login-actions reset-credentials endpoint builds the action-token link from the request Host - test it on every Keycloak SSO login page.

Root cause: The password-reset mail builder on the Keycloak host derived the reset link from the request Host header while validation only checked that the header value ends with the legitimate domain, so a Host of attacker.com:login.redacted.com passed the suffix check and delivered the action-token link to the attacker's domain.

> Source: https://medium.com/@deepanshudev369/interesting-story-of-an-account-takeover-vulnerability-140a45a058a3
