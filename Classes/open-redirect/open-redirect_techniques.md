# Open Redirect — Techniques

9 step-by-step write-ups.

## CVE-2022-35406: meta-refresh javascript: redirect honoured on a non-HTML attachment

**Target:** Redacted product (file upload)

**Severity/Bounty:** Not stated (CVE assigned)

1. During file-upload testing, upload a `.txt` file full of XSS payloads; it is served with `Content-Disposition: attachment`, so the browser downloads it.
2. In Burp Repeater the response still redirects - find the culprit: `<META HTTP-EQUIV="refresh" CONTENT="0; url=javascript:alert('xss3');">`.
3. Change the URL to `https://google.com`; Repeater follows it regardless of Content-Type (`image/png`, `text/plain`), while the browser does not, because meta refresh is only honoured for `text/html`.
4. That divergence is the bug (CVE-2022-35406): an HTTP client/intermediary processing meta refresh without checking Content-Type, so `javascript:` URLs in an attachment execute or redirect in tooling.
Root cause: The meta-refresh directive is processed without validating the response Content-Type, so a `javascript:` URL inside a non-HTML attachment is followed by the HTTP client.

> Source: https://medium.com/@mr.vrushabh/discovery-of-cve-2022-35406-303f4bca2742

---

## HTML injection in a team-discussion feature turned into an open redirect

**Target:** Medium-hosted team/discussion feature (via a public write-up)

**Severity/Bounty:** Not stated (marked duplicate)

1. Create a team and open the discussion feature, which renders member-submitted HTML in a sandboxed view.
2. Inject an anchor: `<a href="http://evil.com">submit your report here</a> - the link renders and clicking it redirects to the attacker site.
3. Test the context breakers: `sandbox="allow-same-origin"` was already applied, so script execution is blocked but navigation is not.
4. Chain the redirect with a convincing message (e.g. a fake submission link) for phishing; the program knew the HTMLi existed and closed it as a duplicate.
5. Note the lesson: HTML injection is a redirect/phishing primitive even when the sandbox blocks XSS.
Root cause: The discussion renderer allows raw HTML but sandboxes scripts; anchors are still live, so injected markup provides an open redirect from a trusted origin.

> Source: https://medium.com/@milanjain7906/html-injection-leads-to-open-redirect-1c68cd76b417

---

## Apple open redirect by prefixing the path with a dot (subdomain-of-attacker trick)

**Target:** redacted.apple.com - ?path= redirect parameter

**Severity/Bounty:** Not stated (Apple Hall of Fame)

1. On an Apple community subdomain, the login flow redirects to `?path=<next page>` after choosing a nickname and avatar.
2. Try the usual payloads first: `https://evil.com` is rejected; `//evil.com` is normalised - the response becomes `/evil.com` (one slash stripped).
3. Plain `evil.com` is treated as a relative path and lands on `redacted.apple.com/evil.com`.
4. Use a leading dot instead: `?path=.evil.com`. The app concatenates the host and the value without a separating slash, producing `redacted.apple.com.evil.com` - a subdomain of the attacker's domain.
5. Register `apple.com.evil.com` (or `redacted.apple.com.evil.com`), serve a lookalike page and the redirect lands the victim on attacker content that starts with the trusted hostname.
6. Report the redirect; Apple fixed it and credited the researcher.
Root cause: The redirect handler concatenates the host and the client-supplied path without inserting a slash, so a value beginning with a dot turns the trusted hostname into a subdomain label of the attacker's domain.

> Source: https://infosecwriteups.com/bypass-apples-redirection-process-with-the-dot-character-c47d40537202

---

## Wayback + qsreplace recon found an OAuth redirect_uri open redirect that leaked authorization codes

**Target:** Redacted OAuth provider - /oauth2/authorize

**Severity/Bounty:** Not stated (triaged)

1. Recon: enumerate subdomains (sublist3r/amass), then run `waybackurls` over the collected hosts.
2. `grep '=' ` the wayback output to keep only URLs with parameters and save it to equal.txt.
3. Replace every parameter value with a Burp Collaborator (or interactsh) URL: `cat equal.txt | qsreplace 'http://<collab>' > final.txt`.
4. `cat final.txt | httpx -status-code -title` and watch Collaborator - each callback marks a parameter whose value was fetched or reflected.
5. Filter the callbacks: one hit is `https://.../oauth2/authorize?agent_provider=...&redirect_uri=http%3A%2F%2Fexample.com&...` - `redirect_uri` accepts an arbitrary external value.
6. Impact: the attacker-supplied `redirect_uri` receives the OAuth authorization code, which is exchanged for a token - account access without the victim's password.
7. Report the missing exact-match allowlist on redirect_uri; triaged the next day.
Root cause: The authorization endpoint accepts any external redirect_uri instead of an exact-match allowlist, so the OAuth authorization code is delivered to an attacker-controlled domain.

> Source: https://medium.com/@adhaamsayed3/recon-result-lead-to-open-redirect-through-redirect-uri-parameter-d924ef19baee

---

## The magic link's destination was a request parameter, so the link pointed at the attacker's host

**Target:** hosting platform (BugSwagger engagement)

**Severity/Bounty:** Critical (1-click account takeover)

1. Sign-up offered two paths: a normal registration, and "I will be joining an existing account" - which sends a magic link that logs the user in without a password.
2. The request that sends the magic link is `POST /account/v2/auth/magiclink/email/` with the body `{"email":"...","referral_code":null,"email_link_uri":"https://host.io","require_ad_spend":false,"account_type":"Standard"}`.
3. `email_link_uri` is where the magic link will send the user - and it is a client-supplied parameter.
4. Set it to a host you control while keeping the victim's domain in front of it (`https://host.io.<collaborator>`): the link that lands in the victim's inbox now points at your server.
5. The victim clicks it, the login token travels to your server, and you replay it against the application (`https://host.io/?login_token=<token>&account_type=Standard&require_ad_spend=False`) to take the account over.
6. Report it with both requests. The fix: the magic link destination must be a server-side allow-list (or a relative path), and the token must be bound to the account that requested it and to a single use.
Root cause: The magic-link request let the client choose the link's destination, so the passwordless login token was delivered to an attacker-controlled host and the account could be taken over with one click.

> Source: https://sl4x0.medium.com/magic-links-as-gateways-account-takeovers-e9c911ceb6f9

---

## Open redirect in the SAP portal logout of an Indian government site (redirecturl parameter)

**Target:** redact.redact.gov.in (Indian government, via NCIIPC)

**Severity/Bounty:** -> (hall of fame)

1. Collect the target's URLs into list_of_urls.txt and run OpenRedireX: cat list_of_urls.txt | openredirex -p open_redirect.txt -k "FUZZ" -c 50
2. The SAP logout endpoint is flagged: https://redact.redact.gov.in/sap/public/bc/icf/logoff?redirecturl=<attacker domain> - the redirecturl parameter accepts arbitrary destinations.
3. Craft the logout link with redirecturl pointing to an attacker/phishing domain - users clicking logout are silently redirected.
4. Disclose responsibly via nciipc.gov.in.

Root cause: The SAP ICF logoff handler honors an unvalidated redirecturl parameter, allowing post-logout redirection to arbitrary hosts.

> Source: https://medium.com/@nilkhant30/unmasking-an-open-redirect-on-the-indias-government-website-3f808b10bff9

---

## HPP on the next parameter - the validator reads the first value, PHP redirects to the last

**Target:** redacted.com (PHP application)

**Severity/Bounty:** -> (open redirect bypass)

1. Find the login redirect: https://redacted.com/login.php?next=https://redacted.com/account.php - an absolute URL is passed in next.
2. Try the direct change next=http://evil.com - rejected (the redirect target is validated as same-origin).
3. Test HTTP Parameter Pollution: repeat the parameter - https://redacted.com/login.php?next=https://redacted.com/account.php&next=http://evil.com.
4. On PHP, the LAST occurrence of a repeated parameter takes precedence at the redirect site, while the validation logic examined the first (same-origin) value.
5. Log in - the browser is redirected to http://evil.com.
6. Technique: when a redirect parameter is allowlisted, ALWAYS duplicate it - the classic split is validator-reads-first / app-uses-last (PHP, ?a=1&a=2 => a=2); frameworks differ (ASP.NET concatenates, JSP takes first) so the pollution shape is part of the test.

Root cause: The redirect validation and the redirect execution read different occurrences of the duplicated next parameter, so the same-origin check passes while the open redirect fires.

> Source: https://medium.com/@davidkarpinski1/open-redirect-through-http-parameter-pollution-ce5a3be7c78e

---

## SAML relayState redirect + Loginurl injected into the reset email - both chained to a hosted credential harvester

**Target:** store.target.com (VDP program)

**Severity/Bounty:** -> (two open redirects -> credential harvesting)

1. Bug 1 - SAML relayState: while testing XSW on the SAML login, note that /mospsaml/actions/sendAuthnRequest?relayState= reflects as a redirect target; validate with relayState=https://googl.com/LoginSeagate.html?store.target.com/customer/account/ (note the target-looking suffix that makes the URL appear legit) - a Google 404 proves the off-site redirect.
2. Escalate: host a copy of the target's login page with its form submitting to a webhook.site instance, then a client-side redirect back to store.target.com; the SAML link https://store.target.com/mospsaml/actions/sendAuthnRequest?relayState=https://my.hosted.com/Login.html?store.target.com/account/ bounces already-logged-in users to the fake login - victims submit credentials (trust anchor: the URL starts with the real target domain).
3. Bug 2 - reset-email Loginurl: analyze the password-reset email's URL - it carries Loginurl, username and confirmation_token parameters.
4. Open the reset initiation page with an INVALID confirmation token (confirmation_token=blabla) and Loginurl=https://my.hosted.com/Login.html - the page still renders a Send button.
5. Click Send: the reset email that arrives contains the ATTACKER's Loginurl - the emailed link itself routes victims to the credential harvester.
6. Technique: (1) SAML endpoints are redirect surfaces - the relayState parameter frequently escapes validation; (2) email template parameters (Loginurl and friends) are injectable via the request that TRIGGERS the mail, even when the rest of the flow (token validation) is broken/rejected - the mail template still picks up your parameter; (3) append ?target-domain/... to hosted phishing URLs so the tail looks like the real site.

Root cause: The SAML relayState and the password-reset email's Loginurl parameter both accept attacker-controlled URLs without validation, enabling redirect-based credential harvesting.

> Source: https://medium.com/@devMRT/second-bug-on-vdp-program-f1c4e67a3e42

---

## Substring allowlist matching in a client-side redirector - partial-match regex bypasses

**Target:** SaaS program (private invite; good P3/P4 payouts)

**Severity/Bounty:** $1,000

1. Find the static redirector: domain.com/abc/xyz/zyc/html/redirect.html accepts a url= parameter in base64-encoded form.
2. Read the page code: it base64-decodes the url parameter and checks it against an allowlist of domains (google.com, abc.com, ...) using a substring/contains-style regex match; on match it waits 3 seconds and redirects.
3. The fault: substring matching accepts the allowlisted domain name ANYWHERE in the URL, and only the bare name is checked - no TLD, no exact-origin comparison.
4. Payload family: https://evil.com#foobar (a fragment suffix carries the URL past the check), target.evil.com (allowlisted name as subdomain of evil), evil.com?param=target (name in a query parameter), evil.com/target (name in a path segment).
5. Deliver: base64-encode the payload into the url parameter - domain.com/.../redirect.html?url=aHR0cHM6Ly9ldmlsLmNvbSNmb29iYXI= - the timer fires and the victim lands on evil.com with the legitimate domain and valid SSL visible in the original link.
6. Technique: (1) client-side redirectors with ENCODED url parameters (base64 etc.) slip past automated scanners - decode and read the JS; (2) allowlist checks using contains/match instead of exact-origin comparison fall to four shapes: fragment suffix, subdomain prefix, query parameter, path segment; (3) static .html redirector files deep in folder trees are often legacy leftovers with their own weaker validation - enumerate them; (4) open redirects still pay where the program's P4 band includes them - pick the program, not just the bug.

Root cause: The redirector page validated the decoded target URL with a substring-based allowlist match instead of an exact-origin comparison, so any URL merely containing an allowlisted domain name anywhere (fragment, subdomain, query, path) passed and redirected the user to an attacker-controlled site.

> Source: https://infosecwriteups.com/story-of-a-1000-open-redirect-1405fb8a0e7a
