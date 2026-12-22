# Information Disclosure — Tips

30 tips, payloads and methodology notes.

## Information Disclosure — Payloads

- {'type': 'sentry_dsn_write', 'description': 'If Sentry DSN is found in exposed config, test if it is writable', 'payload': 'curl -X POST \'https://<sentry_host>/api/<project_id>/store/\' -H \'Content-Type: application/json\' -H \'X-Sentry-Auth: Sentry sentry_version=7, sentry_key=<dsn_key>\' -d \'{"event_id":"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa1","timestamp":"2026-01-01T00:00:00","message":"test","level":"error","platform":"python"}\'', 'success_indicator': '200 {"id":"..."}', 'vuln_class': 'Information Disclosure + Integrity', 'note': 'DSN key is the hex token before @ in the Sentry DSN URL'}

---

## What to Look For

| Vector | What it leaks |
|---|---|
| Verbose error messages | Framework/library version, stack traces, DB connection strings |
| Debug pages (`/phpinfo.php`, `/console`, `/debug`) | ENV vars, secret keys, server config |
| Backup files (`.bak`, `.old`, `~`, `.save`) | Source code, hardcoded credentials |
| HTTP TRACE method | Internal proxy headers, custom auth headers |
| Exposed `.git` directory | Source code, commit history, deleted secrets |
| `robots.txt` | Hidden paths (`/backup`, `/admin`, `/internal`) |
| HTTP response headers (`Server:`, `X-Powered-By:`) | Software versions |
| HTML comments | Dev notes, credentials, internal paths |

---

---

## Techniques — 1. Verbose Error Messages

Trigger type mismatches or invalid input to force unhandled exceptions:
```
GET /product?productId=abc       # NumberFormatException reveals Java framework
GET /item?id=1'                  # SQL error reveals DB engine + version
GET /page?file=../../../../etc   # Path error reveals OS + server path
```

---

## Techniques — 2. Debug Pages

Common locations:
```
/cgi-bin/phpinfo.php
/phpinfo.php
/info.php
/console         (Spring Boot Actuator, H2 console)
/actuator        (Spring Boot — exposes env, health, mappings)
/actuator/env
/debug
/.env
```

---

## Techniques — 3. Backup File Discovery

Append backup extensions to known filenames:
```
index.php~       (Emacs/vim backup)
index.php.bak
index.php.old
index.php.save
index.php.swp    (vim swap)
Config.java.bak
web.xml.bak
```
Always check `robots.txt` and directory listings first.

---

## Remediation

- Disable TRACE/TRACK HTTP methods
- Never expose `.git/` directories in web roots
- Remove debug pages and phpinfo from production
- Never store secrets in source code; use environment variables
- Configure custom error pages that don't reveal stack traces
- Audit `robots.txt` — it advertises hidden paths to attackers

---

## Confluence Cloud anonymous spaces: /wiki/spaces lists everything a tenant made public

Every Confluence Cloud tenant exposes `https://<company>.atlassian.net/wiki/spaces`, and any space whose anonymous permission is view (or edit) shows up there with no authentication. Enumerate tenants with the dork `site:"*.atlassian.net" inurl:"/wiki"` and check each landing page, then triage: intentionally public support/documentation spaces are noise, but passwords and live tokens, project schedules, employee PII, onboarding/hiring docs, incident reports, security procedures and links to Miro/Figma boards are not. Hundreds of organisations - including long-standing public bounty programs - had this misconfiguration; on one instance anonymous users could even create and edit spaces. Report per tenant through their disclosure program, not to Atlassian.

> Source: https://mopasha17.medium.com/hundreds-of-companies-internal-data-exposed-the-confluence-cloud-misconfiguration-63cbc143caea

---

## Modoboa CVE-2023-2227 - unauthenticated /api/v2/parameters/core/ returns LDAP bind credentials

On Modoboa 2.0.5, `GET /api/v2/parameters/core/` answers without authentication and returns the entire core configuration: `ldap_bind_dn` and `ldap_bind_password`, `ldap_sync_bind_dn`/`ldap_sync_bind_password`, `sms_ovh_application_key`/`sms_ovh_application_secret`/`sms_ovh_consumer_key`, `default_password`, `password_scheme` with hashing rounds, and the password-recovery settings. The LDAP bind credentials usually unlock the directory itself, and the SMS provider keys can be abused for premium-rate billing. Identify Modoboa instances (`/api/v2/` plus the mail-admin UI) and request the endpoint directly; the same `/api/v2/parameters/*` family deserves a check on other Django/REST mail platforms.

> Source: https://infosecwriteups.com/breaking-down-barriers-cve-2023-2227-9ef64c4f4182

---

## Shared iCloud Notes links disclose the owner's name, email and phone behind the verify button

Dork `site:icloud.com/notes/*` to enumerate publicly shared note links. Opening a link and clicking "verify" returned the note owner's Apple ID email; other notes returned the owner's phone number, and a private window rendered the owner's name. Apple accepted the owner-detail exposure and patched crawling of the links. Generalise: public share links (notes, docs, photo albums, calendars, boards) often leak the owner's identity on the verification/share interstitial even when the shared content itself is protected - enumerate them with dorks and inspect the metadata the page fetches after the check.

> Source: https://infosecwriteups.com/exposing-icloud-users-name-phone-numbers-and-email-addresses-d1f4a3786092

---

## IBM Lotus Domino: webadmin.nsf and friends answer unauthenticated

A Lotus Domino server exposed its web admin and data views without authentication: `/webadmin.nsf` (server configuration and database management), plus `/names.nsf` (address book, employee PII), `/catalog.nsf`, `/log.nsf`, `/admin4.nsf`, `/mail/*.nsf`, `/domcfg.nsf` and `/webcal.nsf`. Fingerprint Domino from the `Server: Lotus-Domino` header and `.nsf` URLs, then request the `*.nsf` paths directly; on this target `webadmin.nsf` let the tester modify database and configuration values while the address book leaked AD details, ACLs and employee PII. Never modify configuration during testing - document read access only.

> Source: https://medium.com/@ar_hawk/how-a-misconfigured-lotus-domino-server-can-lead-to-disclosure-of-pii-data-of-employees-badad691dad

---

## Django DEBUG=True: a random path dumps settings, admin emails and the database host

Shodan `ssl:"target.com" 200` found a Django host belonging to a large company; requesting a dummy path returned the yellow Django technical 500 page. With `DEBUG=True` that page exposes settings (SECRET_KEY, database host/user, ADMINS email addresses), URL patterns and environment variables; changing the method to POST on `/admin` produced an even richer traceback. Confirm the page is live rather than a cached error, and report the debug flag plus the leaked secrets - they often enable session forgery or direct DB access. Never use a leaked SECRET_KEY to forge sessions beyond a proof on your own account.

> Source: https://medium.com/@yassinemostaids/from-shodan-to-interesting-django-misconfiguration-54051427660a

---

## The check-my-waitlist-position endpoint returned the whole user row

A waitlist site's "Track my position" feature displayed only a queue number, but the request was `POST /api/waitlist/us {"email":"..."}` and the JSON response contained the matched user's full record - mobile number, address and other PII - with no authentication and no rate limit. Whenever a public status/lookup feature takes an identifier (email, phone, order number), intercept it and read the whole response: the UI may show one field while the API returns the row. Bound the test to your own and a second controlled account, then report the PII exposure.

> Source: https://medium.com/@regan_temudo/leak-of-sensitive-information-an-attacker-can-recover-every-users-mobile-numbers-3ca36433882c

---

## Redaction flags that only hide text in the viewer leave it in the PDF

HackerOne's report export offered `?redact_usernames=true&pdf_type=reporter`, and the PDF still contained every username in its text layer - selecting/copying the text or running `pdftotext file.pdf -` revealed reporter and analyst handles. Test redaction features by extracting text (`pdftotext`), checking metadata and looking for hidden layers/annotations; a black box drawn over a string is not redaction. The team removed the feature after the report was rewarded.

> Source: https://medium.com/pinoywhitehat/redacted-usernames-disclosure-in-export-as-pdf-feature-d00ce3f3e2fc

---

## /error_log was 403-protected; after a bypass it listed IIS logs containing every user's credentials

`dirb` surfaced `https://target/error_log`, which returned 403; `403bypasser` produced a 200 and the directory listed IIS log files. Grepping them for `password`, `username` and `token` found login attempts logged with the submitted credentials - a credential dump for the site's users. Keep legacy log directories on the checklist (`/error_log`, `/logs/`, `/logfiles/`, `/iislog/`, `/access.log`) and run the 403 bypass battery instead of accepting the status; extract only the hit lines and never store full log content.

> Source: https://noorhomaid.medium.com/sensitive-information-leak-via-log-file-65e4a348429f

---

## Listing endpoints return the full user row while the profile endpoint nulls it

In a football-prediction app the chat dialog's player search called `api/users/listing?limit=20&page=1` and returned every user's first name, last name and email, while fetching a profile directly returned null for the same fields - the protection was applied to the read-by-id path only. Whenever a UI shows a search or autocomplete picker, read the listing response in full: it often carries the fields the detail view hides. Bound the test to your own and one controlled account, and check whether the listing endpoint also answers unauthenticated.

> Source: https://medium.com/@husein.ayoub/pii-at-your-fingertips-how-i-stumbled-upon-an-easy-to-find-data-leakage-vulnerability-swisscom-b3c0cff47f24

---

## The correct answer was in the request body, not the response

An IBM CLMS quiz leaked its answer key through the request the browser sent when you submit: the payload repeated the question and its options and added a `correctResponsesPattern` attribute holding the id of the correct answer, which you can map back to the option list. The response looked clean - the disclosure was on the way out. Always read the request bodies as well as the responses of scoring/submit endpoints, and look for authoritative values (the right answer, the expected price, the validation verdict) that the client never needed.

> Source: https://medium.com/@alb-soul/information-disclosure-exposes-the-correct-answers-through-debug-in-quiz-scoring-ed69742e37a

---

## A forgotten .DS_Store file exposed the directory tree and a deployment script with the WAF API key

While enumerating a site, a `.DS_Store` file showed up - the macOS metadata file that Finder leaves behind. `strings` on it is unreadable, but a dedicated parser (`github.com/gehaxelt/Python-dsstore`, or `dsstore` tools) extracts the directory and file names it remembers. The listing showed the site's structure, and one entry - `gitpull.bash` - turned out to contain the Sucuri WAF API key, the SSH session names with their internal IP addresses, and absolute deployment paths. Add `/.DS_Store` to the checklist for every host (also `.git/`, `.svn/`, `.env`, `.vscode/`, `backup/`) and remember that the value is in the file names and in the scripts they point to.

> Source: https://rolandhack6.medium.com/sensitive-information-leak-via-forgotten-ds-store-file-on-redacted-com-b9756f3b1142

---

## The masked phone number in the UI was returned in clear text by the API

The booking summary endpoint `POST /api/v2/help-recovery/gethelp/getHelpFlow` (body: `request_id`, `user_type`, `flow_type`, `group_key`, `mode`) returned the assigned service provider's contact number in a field called `masked_number` - unmasked. The request id was not guessable and the endpoint did enforce authorization, so the impact was limited to the provider's details of the bookings you can see - but the point stands: the UI masking is not the API's job, and a client that fetches the raw JSON gets the real value. To prove impact without spending anything, book a slot for the next day, wait until the provider is assigned (about 30 minutes), read the number, then cancel the booking inside the free-cancellation window. Always read the API response, not the rendered page.

> Source: https://vijetareigns.medium.com/pii-disclosure-worth-750-758b72e7e8ca

---

## The PHP Debug Bar was left enabled and it prints the internals

PHP Debug Bar (and its relatives: whoops, laravel-debugbar, the Symfony profiler) is a developer toolbar that renders at the bottom of every page and dumps the request, the SQL queries, the environment and the configuration - including the framework key, the database DSN and the mail credentials when the app is misconfigured. When you see a styled strip of debug output under the page, read it: it is usually an unauthenticated information disclosure, and on frameworks with a debug mode it can be the first step to much more. Check for it on every PHP host and report the exposed values, not just the presence of the bar.

> Source: https://samshadow.medium.com/unveiling-vulnerabilities-php-debug-bar-exposes-sensitive-information-ca341267fe33

---

## Soft-deleted records stay readable through the API

On the community forum the comments are fetched with `GET /ajax/ugc/frontend/comment/getComment?id=<comment id>&tid=<thread id>`. Delete a comment in the UI and it disappears from the page - but the same endpoint still returns it in JSON, because the record was only flagged as deleted and never removed. The same pattern shows up in drafts, in moderation queues, in order notes and in "archive" views. Whenever a UI offers a delete, re-request the object afterwards (by id, and with a filter that includes deleted items) - and remember that moderation data can be the most damaging kind, because it contains the content someone tried to remove.

> Source: https://vijetareigns.medium.com/accessing-deleted-comment-for-a-bug-bounty-writeup-95d56662d209

---

## Exposed /metrics endpoints are accepted P4s despite the Prometheus security model

From a working triager: the /metrics endpoint (Prometheus-scraped service metrics) is a reportable, PAID P4 on several H1 programs and VDPs - the author made $5k+ from it - even though it looks like garbage strings. nuclei tags it automatically. Yes, the Prometheus security model explicitly EXPECTS untrusted users to access metrics data (prometheus.io/docs/operating/security) and the CNCF/Cure53 audit (PRM-01-002: clients leak metrics data through unprotected endpoints) noted and accepted this - so expect program-dependent acceptance, but do not self-reject: report it, cite what the metrics expose (internal state, versions, endpoints, user counts), and let the program decide. Check whether the program's policy excludes 'disclosure of software version info' first.

> Source: https://medium.com/@anonymoustriager/another-easy-p4-ceaa67ef7e52

---

## IIS 8.3 shortname (tilde) enumeration - 404-body differential, shortscan, GitHub path correlation, artifact decompilation

On IIS targets, probe shortname aliases: request /ASPNET~1 and similar <prefix>~1 paths and compare the 404 response BODY/structure against a known-nonexistent file - a different 404 means short-name processing is live (the enumeration oracle). Run shortscan (recursive) or the Burp IIS ShortName Scanner to brute partial names (admin~1, config~1, backup~1) of files that exist but never appear in wordlists. Then: (1) search GitHub with path:/<known-short-path> to recover full paths and source references; (2) download exposed artifacts (CAB cabinet files, DLLs) and extract with cabextract; (3) decompile .NET DLLs with dotPeek/dnSpy - custom assemblies can hold hardcoded internal IPs and API keys (the impact landing). Note: tilde enumeration ALONE is informative-rejected in most programs - the report needs the sensitive artifact or creds at the end of the chain.

> Source: https://infosecwriteups.com/tilde-games-exploiting-8-3-shortnames-on-iis-servers-6f232071e01f

---

## Google Sheets Publish-to-Web links are WORKBOOK-scoped despite the sheet-level UI

Google Sheets "Publish to Web" shows sheet-level selection in the UI but enforces permissions at the WORKBOOK level (Google VRP S3, $500, rated "documentation issue", unfixed as of May 2025): an old published link for Sheet1 can be tweaked (URL parameters) to fetch unshared or restricted sibling sheets (Sheet2+) in the same workbook, unauthenticated. Check every stale publish-to-web link against sheets added or restricted AFTER publication; the same workbook-scope trap applies when auditing orgs that "publish only one tab" of sensitive workbooks.

> Source: https://medium.com/@lawson.avenue/google-sheets-permission-flaw-unshared-sheet-access-via-url-manipulation-ab2f954fb92c

---

## VirusTotal as an archived-URL source - credential-shaped path segments in historical URLs

Beyond wayback/gau, query the VirusTotal API for historical/archived URLs of the target domain (VT stores URLs from scanned files, links and submissions wayback never saw). Manually review the archived set for credential-shaped segments: URLs carrying literal user:pass in the path (e.g. https://tnreginet.gov.in/portal/webHP:(usr:passd), /j_spring_security_check:(usr:passd), index.jsp:(usr:passd)) - these leak from logs, bookmarks and docs that got archived. Validate the credentials against the portal's login endpoints (they outlive the pages that leaked them; Tamil Nadu Registration Dept creds were still active, CERT-In ref CERTIn-13461225). No MFA on internal portals means a single stale URL-credential is full unauthorized access.

> Source: https://medium.com/@dhxrxx/responsible-disclosure-exposed-credentials-in-goverment-site-61245f1c29f4

---

## Canva Anyone-with-the-link defaults to CAN EDIT - dorkable editable company designs

Canva's Share -> Anyone with the link defaults to 'Can edit' (not view-only), and design links get Google-indexed and Wayback-archived. Dork `site:canva.com/design/ + inurl:edit` surfaces dozens of publicly EDITABLE designs; append a company name (`+ "CompanyName"`) to target a specific program's org - pitch decks, internal training slides, brand assets. Impact beyond reading: defacement, silent modification of designs later downloaded/printed, and injecting content into trusted materials for social engineering. Sibling of the Sheets Publish-to-Web tip (r136): SaaS default-share permissions + search-engine indexing = a per-company exposure oracle that needs no exploit. Check the share-default on every SaaS artifact host a target uses; 'view' vs 'edit' defaults decide whether this is information disclosure or content integrity.

> Source: https://medium.com/@alan.brian/many-canva-designs-exposed-with-edit-access-on-google-ec45e5291c46

---

## Request /.mailmap on repo-generated sites - contributor email map in plain text

.mailmap is a Git file that normalizes contributor identities (mapping commit aliases to real names/emails). When a website is generated from or exports a repo, the file can land on the production root: curl.se/.mailmap was publicly accessible, no auth, exposing contributor emails in plain text (disclosed by the curl team; report by haithamzakaria). Check /.mailmap (plus other repo-root artifacts - .gitattributes, .gitignore, CHANGELOG) on every doc/project/download site tied to a codebase; the map yields real names + primary emails of maintainers for phishing pretexts and credential-stuffing wordlists. Low severity alone - treat it as an OSINT feed for a bigger chain, not a standalone report.

> Source: https://medium.com/@regan_temudo/information-disclosure-on-curl-se-email-addresses-exposed-via-mailmap-640a52455b61

---

## Invite-based private groups/leaderboards can reveal members' hidden profile fields (emails) to the inviter

On platforms with invite-based private groups (here WakaTime private leaderboards, reported by ctrl_cipher), joining a group can override the member's privacy settings: the user's profile is set to HIDE their email, but once they accept an invite to a private leaderboard (invites go out by username or profile URL), their private email is revealed to the leaderboard creator - and possibly to other members. Compact check for any platform with group/leaderboard/org features: (1) victim account with email hidden from profile; (2) attacker creates a private group/leaderboard and invites the victim by username/profile URL; (3) victim joins; (4) inspect the creator's/member's view of the roster - any hidden profile field that becomes visible (email, real name, stats) is a feature-privacy override. The disclosure channel is the ROSTER VIEW, not the profile page - privacy settings that filter the public profile often don't apply to membership listings. (Member-only source; the mechanism and report were fully visible, remaining steps are the trivial invite+join flow.)

> Source: https://medium.com/@regan_temudo/unauthorized-disclosure-of-private-emails-via-wakatime-private-leaderboards-197361b80476

---

## Compound failures leak secrets - two validation layers failing at once reaches the unhandled exception nobody wrote code for

Mobile app backend, real assessment. PUT /api/v1/user/profile/avatar has two input surfaces: the Bearer token (auth middleware) and the multipart image binary (upload validation). Each failure in isolation was handled cleanly: fake image data (plain text with Content-Type: image/jpeg) + valid token -> 422 {error: Invalid image format, code: VALIDATION_ERROR} (magic-byte validation, not content-type trust); expired token + valid JPEG -> 401 {error: Token expired, code: AUTH_EXPIRED}. COMBINED - expired token AND fake image in the same request - the response was a 500 with a full Laravel/Lumen Whoops debug page. The stack trace showed: ValidToken middleware passed the expired token through -> ProfileController->uploadAvatar() line 619 -> BackendApiController->validateSession() line 220 made an outbound GuzzleHttp POST to the internal auth API (https://[redacted]/internal/v1/auth/validate) -> the auth service returned 400 SessionExpired -> the UNHANDLED ClientException propagated to the global handler, which was in debug mode and rendered the full trace. The trace's argument lists leaked in plaintext: the Admin API Secret Key (the X-SecretKey header value used for privileged server-to-server calls - full backend control: user data read/write, account state changes, entitlement grants), the full session token, deployment paths, the middleware chain, framework version, and the entire authentication architecture. Root cause: no try/catch around the Guzzle call + Whoops debug mode in production; the compound condition was needed because the order of operations (middleware pass-through, controller processing, deferred session validation) only reaches the unhandled path when BOTH layers are broken. Battery: (1) test COMPOUND failures - build a failure matrix across every input surface of an endpoint and fire the combinations; each layer handles its own error, but simultaneous failures reach states nobody wrote exception handling for; (2) on any verbose/debug error page, read the stack-trace ARGUMENTS, not just the file paths - outbound HTTP calls leak their headers, and server-to-server calls carry admin keys; (3) auth flows that validate sessions via a backend service are the highest-value crash targets - the validation call itself carries the privileged credential.

> Source: https://medium.com/@abdullah44040/how-a-fake-image-and-an-expired-token-made-a-server-confess-everything-ad1f169b1f70

---

## Exposed dev environment with a self-issued debug token - the page writes local-dev-token into localStorage, the API accepts it, and the dev host has no WAF

Upgrader.pro (CS2 skin platform), responsible disclosure, fixed within 4 hours (bounty refused - vendor dodged after fixing). Recon: an internet-wide scan (Censys) surfaced a host that turned out to be the platform's DEV environment, with a frontend identical to production. Chain: (1) on page load the dev frontend AUTO-WRITES a token (local-dev-token) into localStorage and attaches it as Authorization: Bearer to every API request - the server accepts it, so ANY visitor is authenticated (CWE-489 active debug code); (2) GET /api/users/me with the token returns 200 plus account data, cheaply confirming validity; (3) an authenticated /dev web panel exposes the full ADMIN TOOLING LOGIC - management of test drop events, unlimited in-game currency, developer-only features. The panel is isolated from production drops, but it hands over the platform's administrative play-book; (4) the dev server has NO WAF (production sits behind Cloudflare) - every vector the production WAF filters (SQL injection, command injection, path traversal) is directly attemptable against the dev host; (5) separate finding, same company: another ORIGIN server exposes open ports that serve the platform's subdomains WITHOUT the edge WAF - direct-to-origin access that bypasses the WAF entirely (documented, not exploited). Battery: (1) when a scan-fingerprinted host mirrors a production frontend, open DevTools and read localStorage/sessionStorage BEFORE anything else - dev builds frequently self-issue their debug auth tokens, so the page hands you the credential with zero exploitation; (2) enumerate the dev host's API with the self-issued token - a profile endpoint (/api/users/me) confirms validity at minimal risk; (3) treat a WAF-free dev mirror as the retry lane for every vector the production WAF blocks; (4) check whether the company's origin servers expose subdomains on non-edge ports - open ports answering for production hostnames bypass the edge protection stack; (5) report-craft: dev-environment exposures get fixed fast but are often ruled out-of-scope for bounty - document the admin-logic disclosure and the WAF-bypass lanes explicitly to give the impact its full weight.

> Source: https://medium.com/@diamorphine/how-i-gained-admin-access-to-a-cs2-skin-platforms-dev-environment-and-why-they-refused-to-pay-320bf64639d0

---

## Chinese-cloud object storage auth failures - Volcengine TOS anti-leek (fangdaolian) Referer allowlist misused as access control, unauthenticated presigned-post signers, and ETag-based overwrite proof

$6,000 HackerOne bounty. Target: a major insurer's China operation - the bucket backs the WeChat customer-service chatbot's file-upload flow and held 10+ GB of customer chat attachments (ID-card photos, hospital certificates, policy screens). The bucket lives on Volcengine (ByteDance's public cloud); its object storage TOS is S3-compatible in the way that matters (same API verbs, virtual-hosted URLs, XML error bodies, its own HMAC-SHA256 signing scheme - TOS4-HMAC-SHA256) so every S3 instinct transfers. What does NOT transfer is the console: anti-leech/hotlink protection sits in bucket settings a few rows under CORS, presented as a normal thing to turn on (on AWS you would have to write a bucket policy conditioned on aws:Referer; here it is a checkbox) - and that difference is most of the reason this bug existed. TWO INDEPENDENT AUTH FAILURES ON THE SAME WORKFLOW: (1) ANONYMOUS READ BYPASS: the bucket allowed unauthenticated listing of object keys (ListBucket is governed SEPARATELY from GetObject - one unauthenticated ?max-keys=1 request across the estate finds every bucket that got this wrong), and object reads were protected ONLY by the anti-leech Referer allowlist - a forgeable client-written header pointing at the app's own domain. The whole bypass: same object, same URL, only the Referer changes - no Referer or an evil Referer gets 403 AccessDenied; Referer: https://<target-domain> gets 200 with the full object. Anti-leech is a BILLING control (stops third-party sites embedding your images and running up bandwidth) - its threat model assumes an honest visitor browser generates the Referer from the serving page; against curl the requester simply writes the header themselves. A bandwidth-protection feature was being asked to provide a security guarantee it was never designed to make. (2) ANONYMOUS WRITE/OVERWRITE: the upload signer at /api/tos/presigned-post is UNAUTHENTICATED and signs attacker-supplied bucket/key values with the company's TOS credential. Found in the JS bundle: a fetch to the app's own Express backend whose headers object had exactly one key (Content-Type - no Authorization, no token, nothing to strip, because nothing was ever there) with both bucket and key coming from the browser. The signer returned a complete signed upload credential to an anonymous caller over Access-Control-Allow-Origin: * (any website on the internet could mint one from a visitor's browser). Base64-decoding the returned policy shows the real problem: NO size cap, NO content-type restriction, NO ACL, and NO key prefix - just the exact key the attacker asked for (a session-bound starts-with prefix is what stops you writing into someone else's folder; an exact self-chosen key is a round trip that ends where it started). OVERWRITE PROOF WITHOUT DELETING: storage returns the same 204 whether the key was empty or occupied, so a 204 cannot distinguish creation from replacement - but the ETAG can (it is a content hash): same key, different content, different ETag = the second write destroyed the first. Remediation shape: disable anonymous ListBucket and audit it separately from GetObject; serve objects through short-lived signed URLs rather than direct anonymous access (anti-leech can stay on - it just cannot be the only thing standing there); authenticate the signer and derive identity from the session, never the request body; never take bucket from the client (it belongs in server config); constrain the policy (starts-with session-bound key prefix, content-length-range, content-type restriction, short expiry) - every condition you leave out is a permission you granted. Route to the bucket: hours of JS-bundle deobfuscation following one small clue after another (URL -> new function -> another endpoint -> the bucket URL itself). Battery: (1) on Chinese-cloud targets (Volcengine TOS, Alibaba OSS, Tencent COS), enumerate buckets from JS bundles and treat anti-leech/hotlink Referer allowlists as ZERO access control - test object reads by simply setting Referer to an allowed domain in curl; (2) check ListBucket separately from GetObject with a single unauthenticated ?max-keys=1 request per bucket; (3) hunt for presigned-URL/post signer endpoints (the app's own backend routes that mint cloud-storage credentials) and test them UNAUTHENTICATED - decode the returned policy and check what it omits (key prefix, size cap, content type, ACL, expiry); (4) if both bucket and key are client-supplied in the signer request body, the signer is a storage-write oracle for the whole bucket; (5) prove overwrite (not just upload) via the ETag-changes-with-content method - no deletion needed, report-grade clean; (6) note the CORS on the signer (Access-Control-Allow-Origin: *) - it makes credential minting possible from any website via a visitor's browser (drive-by variant); (7) remember the S3 skill transfer works in reverse too: Chinese clouds hide controls (anti-leech) in ordinary settings that look like security but are billing features - map the console settings to their actual threat model.

> Source: https://infosecwriteups.com/one-header-away-from-10-gb-of-customer-documents-pii-6k-bounty-0c0ac8c335f2
