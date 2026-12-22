# API Key Leaks — Techniques

17 step-by-step write-ups.

## Google Maps API key extracted from page source and abused for quota theft

**Target:** newcold.com (Zerocopter, medium)

**Severity/Bounty:** Medium severity

1. Run Wappalyzer/recon, find the Google Maps widget, and search the page source for `api`.
2. Extract the exposed Maps API key and validate it at googlekey.blindf.com.
3. Build a PoC HTML page that loads Maps with the key - the map renders on the attacker's site.
4. The victim pays for the attacker's requests ($5 per 1000), with DoS potential.
Root cause: A billable Google Maps API key is embedded in client-side JavaScript without HTTP-referrer restrictions, so anyone can use it from their own origin.

> Source: https://sharanthehunter.medium.com/g-map-api-key-exploitation-6fdf60fbb263

---

## Stripe live secret key leaked by an OAuth-redirected admin subdomain ($1000)

**Target:** Private program (redacted) - admin.redacted.com

**Severity/Bounty:** USD 1000

1. Enumerate subdomains (subfinder, amass) and probe liveness with httprobe; `admin.redacted.com` redirects to Google OAuth in the browser.
2. Do not trust the redirect: fetch the same host with `curl` - you get the raw body instead of the OAuth jump, and it contains a `sk_live_...` Stripe key.
3. Validate the key against Stripe before reporting, using Keyhacks/Stripe docs:
   `curl https://api.stripe.com/v1/balance -u sk_live_xxx:` (balance), `/v1/customers` (names, emails, IPs), `/v1/charges` (last-4 card data), `/v1/files` (invoices, disputes, bank-account docs).
4. Screenshot the balance/customer output as proof of live access, then report the key location and the verified endpoints.
5. Reported 21 Aug, rewarded and fixed 30 Aug.
Root cause: A build-time secret was shipped into the static assets of an admin subdomain, and the client-side OAuth redirect hid it from browser-based review but not from a direct HTTP fetch.

> Source: https://infosecwriteups.com/stripe-live-key-exposed-bounty-1000-dc670f2c5d9c

---

## GitHub recon found an admin JWT in a crypto exchange's repository and it worked against three admin APIs

**Target:** US crypto exchange (redacted) - api.<exchange>.com

**Severity/Bounty:** Not stated (program closed; no bounty)

1. Run GitHub searches scoped to the target: `<target> token`, `<target> password`, `<target> "Authorization: Bearer"`.
2. A repository contained a hardcoded JWT. Decode it (jwt.io or base64) and read the claims: `"authority": "ADMIN"` and an expiry still in the future.
3. Enumerate admin-style endpoints from the web app's JS and docs, then send the token as `Authorization: Bearer <jwt>`.
4. Three endpoints accepted it: `/transaction/admin/orders/list` (customer PII, KYC status, transaction details), an employee endpoint (staff emails/phones) and a transaction feed.
5. Confirm with curl (`curl -X GET 'https://api.<target>/transaction/admin/orders/list' -H "Authorization: Bearer <jwt>"`), collect a redacted sample, then report the repo URL and the token's claims.
Root cause: A long-lived admin-privileged JWT was committed to a public repository and the API accepted it without binding it to a device, IP or short expiry.

> Source: https://0xmayankgarg.medium.com/pii-data-exfiltration-within-minutes-f06d4587d201

---

## Looker client_id/client_secret committed to GitHub by a Google employee gave full API access to a Cloud BI Hackathon instance

**Target:** Google Cloud BI Hackathon (Looker instance) - credentials in a public repo

**Severity/Bounty:** Not stated (critical)

1. GitHub-recon a program's org and employee repos for config files (`*.properties`, `*.yml`, `.env`, `looker.ini`), searching for `looker`, `client_id`, `client_secret`, `base_url`.
2. A Google employee's public repo contained `base_url=https://<app>.looker.com:19999`, `client_id=...`, `client_secret=...` for the hackathon's Looker instance.
3. The old POC `curl -d "client_id=...&client_secret=..." https://<app>.looker.com:19999/login` may be dead; validate with the API client instead: `gem install gazer` then `gzr user me --host <app>.looker.com --client_id <id> --client_secret <secret>`.
4. A valid response returns the user table (id, email, name) - the credentials are live.
5. Use the Looker API (`gzr` or raw `/api/3.1/...`) to enumerate projects, models, dashboards and the underlying data, then report the credential leak plus the demonstrated API access.
6. Lesson: when a vendor's own staff leak credentials, the blast radius is the vendor's SaaS tenant, not just the repo.
Root cause: A public GitHub repository committed a Looker API client_id/client_secret, and those credentials grant full programmatic access to the Looker instance.

> Source: https://orwaatyat.medium.com/how-i-was-able-to-get-critical-bug-on-google-by-get-full-access-on-google-cloud-bi-hackathon-f779fce29900

---

## 8x8: a hardcoded system-admin token inside chat.js on a bug bounty scope

**Target:** 8x8 Inc (bug bounty scope) - production JavaScript

**Severity/Bounty:** Not stated (accepted, HOF)

1. Enumerate every JS file in scope and fetch them for analysis (in memory; do not write target JS to disk).
2. Filter by size and by the presence of endpoint/secret-looking strings - a large `chat.js` looked like ordinary UI code at first glance.
3. Grep with secret-oriented regexes (emails, phone numbers, card numbers, and token/key patterns) and read the matches in context.
4. `chat.js` contained a hardcoded system-admin token plus other sensitive values used by the chat backend.
5. Validate the token: send one authenticated API request with it and confirm it grants elevated access (do not exercise destructive admin actions).
6. Report immediately - the vendor replied the same weekend.
7. Root lesson: JS bundles are a first-class credential source, and the biggest file is often the one nobody reads.
Root cause: The production JavaScript bundle shipped a hardcoded system-admin token, so any visitor could read it from the bundle and authenticate to the backend with elevated privileges.

> Source: https://memmedrehimzade.medium.com/8x8-inc-bug-bounty-nec%C9%99-kritik-x%C9%99ta-tapd%C4%B1m-e055cb74a808

---

## Algolia admin API key in the JS bundle gave full CRUD over the search index (EUR 500)

**Target:** YesWeHack program (redacted) - Algolia search index

**Severity/Bounty:** EUR 500

1. Read the application's JavaScript bundles and grep for `algolia` / `x-algolia-api-key`.
2. Collect all four values: the API key, the application ID, the index name and the regional host `<appid>-1.algolianet.com`. All of them were in the same JS file.
3. Identify the key's ACL with streaak/keyhacks (Algolia section): a search-only key can only query, an admin key can change settings and records. This one was admin.
4. Read: `GET https://<appid>-1.algolianet.com/1/indexes/<index>/settings` with the `x-algolia-api-key` and `x-algolia-application-id` headers.
5. Write: `POST .../1/indexes/<index>/settings` with `{"highlightPreTag":"This is hacked"}` - the setting persists and is served to users.
6. Record update/delete work the same way (PUT/PATCH/DELETE on `/1/indexes/<index>/<objectID>`); stop at the settings write for proof of impact.
7. Report the exposed admin key and the missing key scoping; paid EUR 500.
Root cause: An Algolia admin API key was embedded in client-side JavaScript together with the application ID and index name, so anyone who read the bundle could read, modify and delete the search index.

> Source: https://shahjerry33.medium.com/api-misconfiguration-algolia-api-key-b3f4a9f04f0d

---

## An API key created with `*` permissions kept full access after the admin downgraded it to read-only

**Target:** Examcat-like mobile app platform (bug bounty, redacted)

**Severity/Bounty:** $250 (privilege escalation through API key permissions)

1. Create an API key as a collaborator - collaborators are allowed to create keys, and the permission list is sent in the request body as `permissions`.
2. Replace the permission entries (`project_configuration`, `projects`) with the wildcard `*` and create the key: it is accepted.
3. Now change the state around it: remove the admin who created the key, then set the key's permissions to read-only or none through the admin UI.
4. Use the key against `project_configuration` and `projects` (e.g. `POST /internal/v1/developers/me/projects/<id>/api_keys` and the project endpoints) - the writes still succeed.
5. The permission change was never applied to the already-issued key, so a removed collaborator keeps a full-access key forever.
6. Report both halves: the wildcard permission must not be accepted from a collaborator, and permission changes must be enforced on existing keys, not only at creation time.
Root cause: The API accepted a wildcard permission set for collaborator-created keys and never re-applied later permission changes to already-issued keys, so a removed collaborator kept full access.

> Source: https://infosecwriteups.com/frontend-fumbles-the-250-curious-case-of-api-key-permissions-f2736d1d541c

---

## An API access token in a JavaScript file unlocked a third-party service that manages the company's users

**Target:** SaaS platform using a 3rd-party user-management API (bug bounty)

**Severity/Bounty:** Critical (validated as critical by the triager)

1. Recon: subdomain enumeration (`subfinder`), liveness filtering (`httpx`), then collect every JS URL with katana (`katana -u Live_Hosts.txt | grep ".js$"`).
2. Hunt the bundles for secrets - Mantra does this well (`cat Js_urls.txt | mantra`), and it flags keys, tokens, passwords and secrets by keyword.
3. One hit is an access token used by the frontend to authenticate against a third-party service that stores the company's user data (users, roles, e-mails, ids).
4. Call it directly: `curl -H "Authorization: apikey token=X" http://host/users` returns the user records.
5. With the same token, go further: add a user, delete a user, reset any user's password - the token is not read-only.
6. Report the token with the exact endpoints it unlocks; treat the third-party account as compromised and rotate the token, and check whether other tenants' data are reachable with it.
Root cause: A long-lived third-party API access token was embedded in the public JavaScript bundle with write privileges over user accounts, so anyone could manage the company's users.

> Source: https://medium.com/@abdelrahmanyousef33/how-i-discovered-an-exposed-api-access-token-in-a-javascript-file-uncovering-sensitive-company-f14524f2123e

---

## A 500 error body printed the application's Auth0 Management API token, which opened the whole tenant

**Target:** Company application using Auth0 (private bug bounty)

**Severity/Bounty:** Critical (full Auth0 tenant access)

1. Crawl the app (Burp scan + crawl, click every button) and watch the traffic. A `PATCH /api/path/data` call carries a language preference in the body.
2. Fuzz it - other methods, invalid JSON, other content types, other Host/Origin - and every variation answers `500 Internal Server Error`.
3. Send an empty JSON object `{}` and the error body changes: it now contains an `Authorization: Bearer eyJxxxx...` header and the address the request went to - `https://application.us.auth0.com/api/v2/users/auth0|652xx`.
4. That is the application's own Auth0 Management API token, and the URL tells you exactly which Auth0 tenant it belongs to.
5. Paste the token into the Auth0 Management API docs' "try it" box to see its scopes, then call it: `GET https://application.us.auth0.com/api/v2/users` lists the users (~300 accounts, mostly corporate e-mails), and the applications, clients and user-update endpoints work too.
6. Report it as a critical credential leak, name the token's scopes, and mention that the error handler is echoing the authorization header - production error pages must not include request headers.
Root cause: The application's error handler echoed the outbound Authorization header, so an Auth0 Management API token with tenant-wide scopes was readable by anyone who could provoke a 500.

> Source: https://infosecwriteups.com/how-i-got-access-to-auth0-management-api-44d32fa6c477

---

## 403 Forbidden bypass via URL encoding exposes a secret API key

**Target:** redacted.com (NDA)

**Severity/Bounty:** ->

1. While hunting path traversal on redacted.com, discover an /API/V2/ endpoint in the site structure.
2. Remove the /v2/ segment from the URL - it redirects to a page with API documentation for a third-party service.
3. The documentation page returns 403 Forbidden.
4. URL-encode the endpoint path (encode special characters) and re-request - the 403 is bypassed and the documentation loads.
5. The Burp response body contains a secret API key that was meant to stay concealed.

Root cause: Access control on the API documentation path matches the literal (decoded) form only, and the page itself embeds the third-party API key in its response.

> Source: https://medium.com/@georgeppmc/403-forbidden-bypass-exposing-api-key-b5c9df9daeb3

---

## Google Maps API key exposure found in page source, validated with gmapapiscanner

**Target:** private program (international company)

**Severity/Bounty:** -> (pending; some programs rule it OOS)

1. When OAuth/state-parameter angles and both client/server sides yield nothing, dive into the application's source code (view-source of rendered pages).
2. Find an exposed Google Maps API key embedded in the page source; confirm it is still valid.
3. Validate impact with gmapapiscanner (Python, GitHub): the scan reports which Maps services the key can invoke without restrictions.
4. Unauthorized usage translates to direct financial loss (billing) for the organization - report with the scanner output as evidence.
5. Note: several programs treat exposed API keys as out of scope - check policy first; others accept them for the financial-loss angle.

Root cause: A valid, unrestricted Google Maps API key is embedded in client-reachable source code, allowing unauthorized billed usage.

> Source: https://medium.com/@iamrizwanvp/google-map-api-key-exposure-a-bug-bounty-journey-6e0bb1560961

---

## Third-party marketing token reuse - the client-side Braze key unlocks the full customer database

**Target:** www.examplex.com (crypto gateway) via Braze marketing service

**Severity/Bounty:** -> (triaged, resolved, bounty)

1. Submit an email to the newsletter/marketing flow and notice a POST request to the third-party service (Braze) carrying an Authorization token issued by the target.
2. Replay that token directly against Braze's REST API - the key is a full API key, not a scoped frontend token.
3. Walk Braze's documented endpoints with the token: POST /users/export/ids returns other users' data (verified with a friend's email); the hard-bounce endpoint (start_date/end_date/limit) leaks bounce records.
4. List segments (segment IDs), then use the users-by-segment export endpoint - Braze packages ALL users' data into a .zip on the company's S3 bucket and returns the URL.
5. The S3 URL shows Access-Forbidden in a BROWSER, but plain curl with --output file.zip downloads it fine (browser vs curl request-shape difference).
6. The archive holds the full customer database: first/last name, email, phone, DOB, addresses. Reported Jan 14, triaged Jan 18, resolved+bounty Jan 19.
7. Technique: every third-party integration token that appears in client traffic is a candidate for direct replay against that vendor's full REST API - enumerate the vendor's documented endpoints, not just the one the site uses.

Root cause: A privileged Braze REST API key is exposed in client-side traffic and grants access to the marketing platform's data-export endpoints, including bulk user exports to a (browser-forbidden but curl-readable) S3 archive.

> Source: https://medium.com/@eslam.zayedw/how-we-prevented-a-mass-breach-on-one-of-the-biggest-cryptocurrency-gateways-on-a-web3-platform-2d8393070b10

---

## Live Stripe key in JS - escalate with balance, customers, files

**Target:** bug bounty target subdomain

**Severity/Bounty:** accepted Medium + bounty

1. Enumerate JS on all subdomains for keys - the FindSomething browser extension (Firefox) surfaces interesting strings from page source and JS files automatically while you browse.
2. Find the leak: a JS file contains stripe:{apiKey:"sk_live_..."} - a LIVE Stripe secret key.
3. Validate and escalate impact using the KeyHacks repo (github.com/streaak/keyhacks) - quick validation commands per vendor key:
4. curl https://api.stripe.com/v1/balance -u 'apiKey' -> returns the account's internal payment/balance details (proves the key is live and sensitive).
5. curl https://api.stripe.com/v1/customers -u 'apiKey' -> lists customer objects: user IDs and EMAILS (PII exposure).
6. curl https://api.stripe.com/v1/files -u 'apiKey' -> lists internal sensitive files.
7. Report the key with the three escalation outputs as impact evidence; accepted Medium, bounty paid.
8. Technique: (1) FindSomething extension is a cheap always-on JS string miner during manual browsing; (2) for sk_live keys the impact ladder is balance -> customers (PII) -> files - run all three, each response is report evidence; (3) KeyHacks is the reference for per-vendor key validation commands.

Root cause: A live Stripe secret key (sk_live) was hardcoded in a client-served JavaScript file, granting read access to the company's payment balance, customer records (IDs, emails) and internal files.

> Source: https://starlox.medium.com/stripe-api-key-disclosure-to-bounty-239d069f2455

---

## "Test"-folder credentials that authenticate against production - beating the test-creds exclusion with a live oauth2/token validation

**Target:** redacted program (credentials committed under /devteamtest/workspace/cloud-compliance/)

**Severity/Bounty:** $650 after reopen (initially closed under the test-credentials exclusion)

1. Found Salesforce credentials (username, password, client_id, client_secret) committed in a repository directory whose path contained "test" (/devteamtest/workspace/cloud-compliance/).
2. The first report was CLOSED under the platform exclusion: "Credentials or API keys that are clearly denoted as being for testing with paths typically containing unit-test or test are excluded. If you can demonstrate impact, please submit a new finding."
3. Five months later the customer asked for a recap - re-investigation showed the path said "test" but the credentials were real. Validate instead of assuming: POST /services/oauth2/token on login.salesforce.com with grant_type=password plus the leaked username/password/client_id/client_secret returned 200 OK with an access_token and instance_url.
4. Prove impact with the token: GET /services/data/ on the instance returned the API versions list; other endpoints returned environment data (some answered expired-credential/no-permission errors, others worked) - the credentials still authenticated long after the repo was taken down.
5. Resubmitted with the working PoC framed as exposed real API credentials plus hardcoded-credential reuse risk (dev credentials connected to production); the program reopened the report and paid $650.
6. Technique: (1) the "test" label lives in the PATH, not in the credential - always validate leaked credentials against the vendor's live authentication endpoint before accepting any test/dev/staging label (Salesforce: login.salesforce.com/services/oauth2/token, grant_type=password needs username+password+client_id+client_secret); (2) platform exclusions for "test credentials" are beaten by demonstrating the credential authenticates against PRODUCTION - that is exactly the impact demonstration they ask for; (3) credential reuse across environments is the norm - a dev-ed instance_url in the token response does not cap impact (dev instances are frequently connected to production data); (4) a closed report is not a dead report: when new evidence appears (credentials still valid months later, repo gone but creds alive), resubmit with heightened impact.

Root cause: Real Salesforce API credentials were committed in a repository path labeled "test" and remained valid against the production Salesforce OAuth token endpoint (login.salesforce.com), so the test-label exclusion did not match the credentials' actual scope.

> Source: https://hasanka-amarasinghe.medium.com/turning-a-closed-bug-report-into-650-the-art-of-demonstrating-impact-730a3df78df8

---

## Azure Application Insights instrumentation key in a public config file - unauthenticated fake-telemetry injection into the target's monitoring

**Target:** public bug bounty program (utility subdomain service.feature.example-corp.com; report marked duplicate)

**Severity/Bounty:** duplicate (monitoring-integrity impact: log pollution, alert fatigue, attack masking)

1. Enumerate subdomains; open the blank utility subdomain and view-source - inspect every linked JS bundle (hashed names like main.123abc456def.js).
2. In the minified code, find references to configuration paths - here /static/config/settings.json.
3. Fetch https://service.feature.example-corp.com/static/config/settings.json - no auth: the file exposes an Azure service URL, AAD tenantId/clientId/OAuth scopes, an internal Slack channel link, and an Application Insights instrumentation key (iKey).
4. Recognize the iKey: it routes telemetry to the target's Application Insights instance, and the ingestion endpoint is PUBLIC - https://dc.services.visualstudio.com/v2/track - with NO additional authentication beyond the iKey.
5. PoC: POST one benign custom event with the iKey in the payload (name "Microsoft.ApplicationInsights.Event", baseType EventData, custom properties) - response {"itemsReceived":1,"itemsAccepted":1} confirms ingestion.
6. Impact: flood the dashboard with fake events (log pollution), spam alert rules (alert fatigue), and mask real attack telemetry during an actual intrusion.
7. Technique: (1) treat exposed observability keys (App Insights iKey, Grafana/Logz.io/Datadog ingest tokens) as WRITE primitives into the target's monitoring, not just info leaks; (2) always test whether a leaked key can INGEST, not only read; (3) the discovery chain blank-subdomain -> view-source -> hashed JS -> config path -> settings.json is repeatable on any SPA; (4) one benign event is a sufficient PoC - do not flood.

Root cause: The application served its configuration file (settings.json) unauthenticated, exposing the Azure Application Insights instrumentation key, and the telemetry ingestion endpoint accepts any request bearing a valid iKey without further authentication, allowing arbitrary fake telemetry injection into the target's monitoring.

> Source: https://medium.com/@iamshafayat/how-i-uncovered-sensitive-data-in-a-public-config-file-and-injected-fake-logs-46496eb18f50

---

## Deleted files in public repos still leak secrets - restore via commit-diff, dangling blobs and pack unpacking

**Target:** public GitHub repositories of bug-bounty companies (~$64,350 aggregate across GCP/AWS/Slack/GitHub and others; individual findings $3k-$15k)

**Severity/Bounty:** ~$64,350 aggregate (GCP/AWS prod keys $5k-$15k each)

1. Map company to GitHub org: enumerate the vendor's orgs INCLUDING secondary accounts (lab, research, test, qa, samples, hq, community), and trace forks back to vendor accounts.
2. Clone each repository fully, then hunt the secret surface TruffleHog cannot see - the deleted and unreachable object store.
3. Deleted-file restoration: run git rev-list --all plus git diff --name-status to find files deleted between parent and child commits; restore each with git show <parent>:<path>; scan the restored tree with TruffleHog --only-verified.
4. Dangling/unreachable objects: git fsck --unreachable --dangling --no-reflogs lists blobs no ref points to; cat them out and scan those too.
5. Pack files: run git unpack-objects on .pack files to expand objects the working tree does not reference.
6. Leading leak causes found: binary artifacts (.pyc, .pdb) committed then deleted, .env files inside zipped archives, and rewrite-history attempts that left .pack references behind.
7. Technique: (1) secret scanners only see the current tree and reachable history - the deleted and unreachable object store is a separate, rarely-audited leak surface; (2) a delete-commit is NOT a remediation: treat any 'we removed the file' response as unfinished until the object store is rewritten AND the packs are repacked; (3) verified-only scanning (TruffleHog --only-verified) keeps report volume credible; (4) secondary orgs (lab/test/qa) carry the prod keys - fork tracing and org-name guessing pays; (5) binary/compiled artifacts and archives are the recurring containers - scan .pyc/.pdb/zip contents, not just source files.

Root cause: Git retains deleted and unreachable objects (parent-commit versions, dangling blobs, packed objects) in public repository history, so secrets removed from the working tree remain recoverable by anyone who clones the repository and restores or unpacks the object store.

> Source: https://medium.com/@sharon.brizinov/how-i-made-64k-from-deleted-files-a-bug-bounty-story-c5bd3a6f5f9b

---

## Public DockerHub images leak secrets in old tags and non-default architectures - scan every tag and arch by digest

**Target:** Mozilla's public DockerHub images (HackerOne reports #2401648 and #2412983, both resolved; AWS keys, database credentials, Sentry token)

**Severity/Bounty:** 2 resolved H1 reports (AWS access key + DB credentials + Sentry token)

1. Enumerate the target's DockerHub namespace (e.g. mozilla/) and collect every repository.
2. For each image, page the DockerHub tags API (hub.docker.com/v2/repositories/<name>/tags?page_size=100&page=N) - each tag lists per-architecture images with their digests.
3. Pull and scan EVERY variant by digest - not by tag name - so old tags and non-default architectures (arm64, ppc64le) are covered: trufflehog docker --image <name>@<digest> --only-verified --no-update.
4. Findings landed in Mozilla's images: an AWS access key plus database credentials (H1 #2401648) and a Sentry token (H1 #2412983) - hidden in older tags and alternative architectures, absent from the Dockerfiles and the latest tag.
5. Technique: (1) secret scanning that checks only the latest tag of one architecture misses the image's real surface - old tags preserve secrets from previous builds and multi-arch variants can carry different or forgotten content; (2) secrets persist in image layers even when 'deleted' in later builds; (3) scanning by DIGEST (not tag) is what makes the sweep exhaustive - the tag-to-digest mapping is the enumeration step; (4) a whole-namespace pipeline (collect repos -> enumerate tags/architectures -> scan each digest) scales the technique to large organizations; verified-only mode keeps the report credible.

Root cause: Public container images retain secrets committed in older tags and non-default architecture builds (layers are immutable and never re-scanned once pushed), so organizations that rotate secrets only in the latest amd64 tag continue to publish them in other variants of the same public image.

> Source: https://medium.com/@Ghaazy/how-i-discovered-critical-secrets-in-docker-images-by-scanning-every-tag-and-architecture-3edbc10db0c1
