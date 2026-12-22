# WAF Bypass — Techniques

9 step-by-step write-ups.

## TLS, JA3/JA4 and HTTP/2 fingerprint evasion — Verify instead of assuming

**Target:** N/A (reference: personal KB)

1. Record a direct-browser baseline with a fingerprint echo endpoint such as `https://tls.peet.ws/api/all`.
2. Send the same request through Burp with the BApp disabled and save the reported ciphers, extensions, JA3/JA4, ALPN, and HTTP/2 fields.
3. Apply the desired profile or downgrade and repeat the request.
4. For byte-level confirmation, capture Burp's outbound `ClientHello` in Wireshark and diff cipher/extension ordering.
5. Finally, repeat the authentication or session flow that was rejected. A changed hash proves only that the handshake changed; the target flow proves whether bot scoring changed.

Root cause: N/A (reference technique, no target context)

---

## WAF Bypass via Parameter Poisoning on a Bulk-ID API Endpoint

**Target:** Bug bounty API (redacted)

1. Test /api/images/v5/cheered/bulk?id=<playerId>; malformed characters return 403 from the WAF.
2. Probe characters: "+" is stripped (processed) and "#" produces a 400 but is not blocked by the WAF.
3. Confirm the backend supports repeated parameters (id=1&id=2 returns data for the second id).
4. Send /api/images/v5/cheered/bulk?id=#&id=<payload> - the WAF fails on the first invalid parameter and the second one (containing the blocked character) passes through.
Root cause: The WAF only validated the first occurrence of a repeated parameter while the backend used the last one, so a poisoned first value let arbitrary input reach the application.

> Source: https://medium.com/@unrealdenis2020/waf-bypass-parameter-poisoning-21ad6e0db83c

---

## Bypassing a WAF with a Link Shortener Redirect

**Target:** bug bounty target (search box)

1. Find a reflected XSS sink (search box) but the WAF returns 403 for every payload.
2. Host the payload on an external page (or use a link shortener/redirector that serves the content) and point the vulnerable parameter at the shortened URL.
3. The WAF inspects the request to the target but not the shortener's redirect/content, so the payload passes through.
4. The browser follows the redirect and the payload executes in the target's origin context.
5. Report the bypass with the shortener URL and the executing payload.
Root cause: The WAF only inspected the direct request to the target; routing the payload through a link-shortener redirect delivered it past the filter and into the vulnerable parameter.

> Source: https://imooaaz.medium.com/from-frustration-to-exploitation-how-a-link-shortener-helped-me-bypass-waf-03724dca1592

---

## Amazon WAF bypass on a hidden .aspx endpoint found in robots.txt

**Target:** Amazon-hosted WordPress site

**Severity/Bounty:** Not stated

1. Read `robots.txt`; a disallowed `/index.aspx` stands out on a WordPress site.
2. The page looks blank, but the source contains HTML and a reflected parameter.
3. Run `kxss` on the parameter to find unencoded special characters (single quote is reflected).
4. `';alert(document.domain);//` is blocked: the WAF blocks `alert(` (function name plus opening bracket).
5. Obfuscate the call so the WAF pattern misses it (split the function name from the bracket with comments/encoding) and confirm execution.
Root cause: A hidden legacy endpoint sits outside the WAF's tuned coverage, and its regex rule matches the literal `alert(` instead of normalised JavaScript.

> Source: https://infosecwriteups.com/bypassing-amazon-waf-to-pop-an-alert-4646ce35554e

---

## 403 bypass with HTTP/1.0 and no headers (lyncdiscover.microsoft.com)

**Target:** lyncdiscover.microsoft.com (Microsoft)

**Severity/Bounty:** Not stated

1. Fuzz the host and find files that return 403.
2. Clear all request headers one by one; the server starts reacting to `Host`, suggesting an access decision based on header presence.
3. Send the request as HTTP/1.0 with no headers at all - the server inserts the destination address itself and treats the request as local, returning the 403-protected file.
4. Repeat the same shape on other protected paths to confirm it is a general bypass.
Root cause: The access control trusts request metadata (HTTP version/headers) rather than the authenticated identity, so an HTTP/1.0 request without a Host header is classified as a local request.

> Source: https://medium.com/@abbasheybati1/403-bypass-lyncdiscover-microsoft-com-db2778458c33

---

## Semicolon trick on a 403 subdomain exposed testing accounts (easy P1)

**Target:** Bugcrowd private program (wildcard scope)

**Severity/Bounty:** P1

1. Enumerate subdomains; one second-level host returns 403 Forbidden.
2. Append `;` to the path - the response changes to "Page you requested is unavailable", revealing a different routing layer.
3. Request `index` on that host; the index page loads with a "Testing Accounts" module.
4. Follow the module to test credentials and privileged functionality - P1.
Root cause: Path normalisation drops the trailing semicolon before routing but the access-control rule matches the raw path, so `;`-suffixed requests reach the protected application.

> Source: https://medium.com/@Cybervenom/tale-of-easy-p1-bugs-in-wild-1b7f5bf80eef

---

## 403 Forbidden bypass with the TRACE method (Nokia Hall of Fame)

**Target:** Nokia (wildcard scope) - subs.nokia.com

**Severity/Bounty:** Hall of Fame

1. Enumerate Nokia subdomains (amass/subfinder/assetfinder), browse them and note hosts returning 403.
2. Confirm the file exists: request `/.htaccess` - a 403 (not 404) proves the path is real and only access control is blocking it.
3. Try the usual bypasses first: `/`, `/;`, `//`, `/.`, `%2e`, path-case and encoded variants; they failed here.
4. Change the HTTP method: GET to POST still 403, but GET to TRACE returned `200 OK`.
5. Render the TRACE response in the browser (`Show response in browser`) - the `.htaccess`/`.htpasswd` files download; the content was not sensitive but the access-control bypass itself was reported.
Root cause: The edge/server enforces authorisation on GET and POST but not on TRACE, so a method the access-control layer does not inspect reaches the protected static files.

> Source: https://infosecwriteups.com/how-403-forbidden-bypass-got-me-nokia-hall-of-fame-hof-8acbd2c1c2c8

---

## WAF as the weapon - size-limit bypass plants a poisoned cookie the WAF then enforces

**Target:** any WAF-fronted site with cookie-reflected tracking parameters (AWS WAF example)

**Severity/Bounty:** -> (targeted user-DoS, cookie-lifetime 403s)

1. Primitive 1 - WAF request-size-limit bypass (nowafpls class): WAF default configs cap how much of a request BODY they inspect (performance/UX); add a padding parameter whose value is >= the WAF's max inspection size, followed by your payload parameter - the WAF skips analysis entirely and forwards the request (tool: assetnote/nowafpls). Only works on body-carrying requests (POST).
2. Primitive 2 - cookie-reflected parameters: find marketing/A-B-testing parameters whose values the server reflects into a Set-Cookie header (tracking params, utm-style).
3. Verify verb-independence: if the parameter is normally sent via GET, resend it as POST and check the cookie is still set - the parameter is processed regardless of the HTTP verb (not always, but common).
4. Verify no CSRF protection on the request - typical for unauthenticated tracking endpoints.
5. Craft the attack page (CSRF-PoC-style auto-submitting HTML): the POST carries (a) the size-tank parameter and (b) the tracking parameter set to a payload the WAF would normally block, e.g. ' OR SLEEP(10);--
6. Inbound: the WAF skips inspection due to the size limit - the request reaches the server.
7. Outbound: WAFs do not inspect RESPONSES by default (AWS WAF response inspection is off unless explicitly configured) - the server's Set-Cookie response header carrying the malicious value passes back to the client unmolested.
8. Persistence: the victim's browser now stores the malicious cookie; every subsequent request sends the payload in the Cookie header - and THIS time there is no size bypass - so the WAF systematically blocks the victim with 403 for the cookie's lifetime (observed: 1 month).
9. Impact framing: targeted DoS requiring one visit to the attacker page; victim can self-recover by clearing cookies; also chainable via XSS, and useful as a demonstrated impact when nothing else surfaced on a WAF-heavy target.
10. Technique stack: (1) nowafpls size-limit bypass is extremely common (default WAF configs); (2) cookie-reflection surfaces turn a one-shot WAF bypass into a PERSISTENT one - the WAF becomes the attack engine against its own client; (3) remember response inspection is opt-in on most WAFs - anything the server reflects (cookies, headers, bodies) returns uninspected.

Root cause: The WAF's default body-inspection size limit lets the malicious tracking-parameter value through inbound, the uninspected Set-Cookie response persists it in the victim's browser, and the WAF then blocks all of the victim's subsequent requests that carry the poisoned cookie.

> Source: https://zhero-web-sec.github.io/research-and-things/waf-as-a-weapon-and-dos-as-a-bullet

---

## Cloudflare load-balancer health checks as WAF-exempt request carriers - aim your own free-tier LB at a leaked origin

**Target:** websites behind Cloudflare (victim origin IP leaked via email/DNS; Cloudflare HackerOne - marked informative, acknowledged and bounty-awarded, disclosed with permission)

**Severity/Bounty:** informative + bounty (firewall rule, Host check and WAF bypass; blind request carrier)

1. Preconditions on the victim: Cloudflare pull CDN, origin accepts only Cloudflare IPs (public IP list allowlist), a firewall rule blocks a sensitive path (e.g. /wp-cron.php), Host header checks are enforced, and the origin IP is leaked (email services or DNS configuration).
2. Create your OWN Cloudflare account with a dummy domain - load balancers with health checks are available even on the free tier.
3. Create a load balancer whose pool points at the victim's leaked ORIGIN IP (not their hostname).
4. Configure the health check monitor: HTTPS, skip TLS certificate validation, path = the firewall-blocked path, Host header = www.victim-domain.com.
5. Cloudflare's health checker now requests the blocked path from Cloudflare's own IPs with the victim's Host header - the origin accepts the requests, bypassing the firewall rule (the traffic is not external), the Host header checks, and any WAF or rate limiting enforced at the Cloudflare frontend.
6. Impact: trigger blocked endpoints remotely, carry blind attacks (SQLi/DoS) to the origin, read application responses as a side-channel through health-check status codes, and amplify load by lowering the check interval.
7. Technique: (1) a CDN's internal features (health checks, monitors) speak to origins from TRUSTED platform IPs with fully attacker-controlled Host and path when you control any account on the same CDN - they are request carriers that skip the victim's edge security stack entirely; (2) no victim-side compromise is needed - the only prerequisite is knowing the origin IP, so this is the standard follow-up whenever an origin leak is found behind a CDN; (3) health-check status codes give a boolean side-channel for blind vulnerabilities behind the firewall; (4) real defenses are Authenticated Origin Pulls (mTLS) and Argo Tunnel - an IP allowlist alone is not origin protection.

Root cause: Cloudflare's load-balancer health checks sent requests to arbitrary origin IPs with attacker-configured Host headers and paths from Cloudflare's trusted IP pool, so an attacker's own free-tier load balancer could carry requests to a victim's leaked origin that bypassed the victim's firewall rules, Host checks and WAF.

> Source: https://medium.com/@melege/how-i-used-cloudflares-health-checks-to-bypass-their-waf-rules-75a8a55adcc6
