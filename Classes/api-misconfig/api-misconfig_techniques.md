# API Misconfiguration — Techniques

13 step-by-step write-ups.

## Unauthenticated DaData Relay: Leaking FNS Registry Records and Burning a Paid API Quota

**Target:** Unnamed company's DaData relay service (dadata-client-**.**.ru), Standoff365 report #37253

**Severity/Bounty:** Medium (self-rated, CWE-306), closed as duplicate of #37076

1. Sent an anonymous POST to https://dadata-client-**.**.ru/suggestions/party with body {"query":"Sberbank","count":3} and no token, cookie or API key; got 200 OK with full FNS registry records (legal name, INN, OGRN, KPP, OKPO, director, addresses, FIAS id, GPS coordinates, metro).
2. Probed the count parameter: count=50 returned 400 "Count must be between 1 and 20"; count=20 returned 200 with exactly 20 distinct records.
3. Found no per-client rate limit; stopped short of volume tests to stay within safe testing.
4. Control check: the company's own backend GET https://**-sellplus-backend.**.ru/api/Suggestion/fio/?query=test returned 401 Unauthorized with WWW-Authenticate: Bearer, proving the open relay is a single-instance misconfiguration.
5. Checked findById-style routes, which returned 404, confirming no customer data was exposed.
Root cause: The backend proxy fronting the paid DaData API had no authentication and no network restriction, unlike the company's equivalent protected lookup endpoint.

> Source: https://medium.com/@abdoalkaser53/unauthenticated-dadata-relay-leaking-fns-registry-records-and-burning-a-paid-api-quota-122cef28e8a4

---

## Plaintext Bearer API Key Plus a Forgotten 'Zombie' API Compromises an Organisation

**Target:** digital-marketing/lead-generation SaaS

1. Enumerate the organisation's hosts and inspect API traffic; the API uses Bearer-token authorization.
2. In one request's Authorization tab, find an API key left in plaintext by the developer.
3. Use the key to call the documented API for free.
4. Search-engine dork for the vendor's older API hosts — find a "zombie" API that still accepts the key.
5. Query the zombie API's endpoints for sensitive data (users, leads, internal records) to complete the compromise.
Root cause: A live Bearer API key was left in plaintext in client requests, and an old forgotten API host still accepted it with broad data access.

> Source: https://medium.com/@s1renhead/keyed-in-compromising-an-entire-organization-through-their-api-2ed6cb54eec5

---

## Swagger UI leaked the bearer token from localStorage and allowed enumerating every employee

**Target:** Private program (redacted) - Swagger UI + service API

**Severity/Bounty:** Not stated

1. Find the Swagger UI endpoint during recon and request it - the API answers `Unauthorized, Full authentication is required to access`, but note the `WWW-Authenticate: Bearer` header: a bearer token is expected.
2. Look for the token where SPAs keep it: DevTools -> Application -> Local Storage / Session Storage, and cookies. The app stored the authorization token in localStorage.
3. Replay the Swagger request in Repeater with `Authorization: Bearer <token>`.
4. Enumerate the documented endpoint parameters: `{serviceIdentifier}` is a small integer. Change it to `1` and the endpoint returns the user list - first name, last name, employee id, email, department and phone number.
5. Walk the remaining Swagger paths with the same token and increment identifiers to see how much of the directory is exposed.
6. Report the exposed Swagger + long-lived token in localStorage + missing per-service authorisation.
Root cause: The API documentation is reachable without auth, the SPA keeps a long-lived bearer token in localStorage, and the service endpoints authorise only on the token without checking that the caller may read the requested service id.

> Source: https://shahjerry33.medium.com/api-misconfiguration-no-swag-of-swaggerui-9b43135346be

---

## Unauthenticated Swagger UI exposed the admin API of a World Cup site

**Target:** Coca-Cola World Cup 2022 blog (redacted subdomain)

**Severity/Bounty:** Not stated

1. Keep continuous recon on the program's domains, review hosts added in the last month and mass-fuzz the new ones: `ffuf -w wordlist.txt:FUZZ -w subdomain.txt:URL -u URLFUZZ -ac -of csv -o result.txt`.
2. A new subdomain serves a World Cup blog: an `/admin` login, no user registration.
3. Directory/file fuzzing, SQL/LDAP bypass and register-endpoint hunting all fail; the admin panel itself is properly protected.
4. The fuzz output also contains a Swagger endpoint - open it.
5. The Swagger UI lists the admin API operations and none of them require authentication; they can be called straight from the UI or with curl.
6. Demonstrate one read and one benign write to prove impact, then stop.
7. Report the unauthenticated admin API exposure (Swagger auth left undefined) rather than the login page.
Root cause: The Swagger/OpenAPI deployment of the admin API was exposed publicly with authentication left undefined, so every admin operation is callable without credentials.

> Source: https://m7arm4n.medium.com/unauthorized-access-to-admin-panel-via-swagger-c242e8341045

---

## The `.env` was 403 on the custom domain but served in full on the Azure CNAME origin

**Target:** Self-driving-car-as-a-service platform (bug bounty)

**Severity/Bounty:** High (database and SMTP credentials)

1. Content discovery on the Laravel backend subdomain turns up `/.env` - the request comes back 403.
2. Do not accept the 403 as a wall: find the hosting origin. `dig example.com` shows `example.com IN CNAME exampleapp.azurewebsites.net` plus an A record, i.e. the vanity domain points at Azure App Service.
3. Request the same path on the origin hostname `https://exampleapp.azurewebsites.net/.env` - it serves the file, because the blocking rule only covered the custom domain.
4. The file carries the Laravel `APP_KEY`, the database credentials and the SMTP mail credentials (host, port, user, password).
5. Check impact without abusing it: the SMTP account can be used to confirm whether the app's mail domain passes SPF/DKIM alignment - do not send mail to third parties.
6. Report the edge-rule gap (protection applied to the vanity domain but not to the origin) plus the credential disclosure, and list the `.env` variants to block: `/.env`, `/.env.backup`, `/.env.local`, `/config/.env`, `/.git/config`.
Root cause: The rule blocking `.env` was scoped to the custom hostname only, so the same file was served from the underlying Azure origin, and the file itself held live database and mail credentials.

> Source: https://medium.com/@nithissh/leaked-database-and-smtp-credentials-through-env-file-d003df418313

---

## A public API response leaked the internal API URL and its credentials, which led to an admin takeover on the hidden legacy app

**Target:** Tax/accounting portal API (bug bounty)

**Severity/Bounty:** Critical (admin account takeover)

1. Enumerate the API with Postman and Burp and read the responses instead of only the requests: one endpoint returns `DeviceInfo` with `ApiUrl` (an internal IP, not the public domain), `ApiUserName` and `ApiPassword` (base64).
2. Decode the credentials and try them against the advertised `ApiUrl`; if that fails, the IP alone is the gift.
3. Content-discover the internal host (`gobuster dir -u IPADDR -w seclists/discovery/web-content/big.txt`): a path `/trs` answers with an older web application.
4. The legacy panel has an `admin` account - find the password with a small, bounded Burp Intruder list of common admin passwords.
5. Logged in as admin on the internal system, which was the goal; capture the session and a harmless admin action as proof.
6. Report the whole chain: the API response must not carry internal hosts or service credentials, and the legacy app on the internal network needs its own authentication hygiene.
Root cause: The public API response disclosed the internal service address and its credentials, and the internal host still hosted a legacy admin panel protected only by a guessable password.

> Source: https://medium.com/@katmaca2014/api-information-disclosure-leading-to-admin-account-takeover-840acc31e562

---

## A leftover debug endpoint leaked the MySQL credentials, and the same host exposed Adminer to log in with them

**Target:** Web application on a HackerOne program

**Severity/Bounty:** Critical (full database access)

1. Recon the subdomains and pick a live one that presents a login panel.
2. Fuzz it with ffuf; one endpoint stands out by its size - `/debug`, which returns logs, absolute paths and configuration.
3. Grep that debug output for `password`: the MySQL credentials for the application are in it.
4. Re-check the ffuf output for the database tooling - `/adminer` (Adminer is a web DBMS) is served on the same host.
5. Open `/adminer` and log in with the leaked MySQL credentials: full read/write access to the production database.
6. Do not dump or modify anything beyond what proves the access (a table list plus one harmless row count); report with the debug output and the Adminer login.
7. Takeaway: `debug`, `logs`, `trace`, `.env` style endpoints are worth a dedicated ffuf pass on every host, and the credentials inside them are usually valid for the app's own tooling.
Root cause: A debug endpoint exposed the application's database credentials and the same host exposed a web-based database console that accepted them, so the debug output led to full database access.

> Source: https://uchihamrx.medium.com/how-i-gained-access-to-adminer-dbms-via-leaked-credentials-6831f4e12fff

---

## A public `/info` page listed the user UIDs, and the admin API found in the JS accepted those UIDs with no authorization

**Target:** External penetration test (anonymised, example.com)

**Severity/Bounty:** Critical (full PII disclosure)

1. Start with dirsearch on the interesting subdomain; it surfaces `/info` (an `info.php` that does not show phpinfo but the real user names with their UIDs).
2. Let Burp crawl the site with JS Miner and JS Link Finder enabled - between them they collect API endpoints, dependencies, secrets, subdomains and cloud URLs.
3. The mining turns up an admin endpoint: `https://get.example.com/admin/api/v1/check?uid=<uid>`.
4. Call it with a UID taken from the `/info` page - it answers with the full user record and no Authorization header is required. A `/admin/` API that trusts a bare user id is a serious find.
5. Enumerate the UID space (or reuse the names/UIDs from `/info`) and pull every record: names, e-mails, addresses, whatever the endpoint returns.
6. Report the chain, not just the two bugs: the enumeration page publishes the identifiers, and the admin API uses them without checking the caller. The fix is authorization on the admin endpoint plus removing the user identifiers from the public info page.
Root cause: An admin API endpoint accepted a user identifier as its only parameter with no authorization check, and a public info page handed out those identifiers.

> Source: https://medium.com/@mares.viktor/crazy-pii-leak-via-api-misconfiguration-d2c7da553a88

---

## Django left in debug mode handed out the settings, the URLs and the way to an internal dashboard

**Target:** Cloud platform subdomain (bug bounty)

**Severity/Bounty:** High (internal dashboard access)

1. Fingerprint the stack: Wappalyzer/BuiltWith on each live subdomain tells you which ones are Django.
2. Detect debug mode without guessing: request a random path on the root (`https://sub.target/RANDOMTEXT`). Django with `DEBUG=True` answers with its technical 404 page (URL patterns, Django version, installed apps); with `DEBUG=False` you get the plain 404.
3. The technical page is the jackpot: it lists the URL patterns, the settings module, the database configuration, the installed apps and often the local variables of the failing view.
4. Use that map: the URL patterns point at the internal dashboard and the settings show how the request is authenticated (an internal service, a fixed header, an IP allowlist).
5. Reaching the internal dashboard from there - the cloud cost scheduler in this write-up - is the impact; no data had to be guessed.
6. Report the debug mode as the root cause and list everything it exposed. `DEBUG=False` plus `ALLOWED_HOSTS` and no `SECRET_KEY` in the dump is the minimum bar for production.
Root cause: The application was deployed with Django's debug mode enabled, so error pages disclosed the settings, the URL map and the internal structure, which led to an internal administrative dashboard.

> Source: https://rokkamvamsi18.medium.com/exploiting-django-debug-mode-for-unrestricted-access-to-the-internal-dashboard-b725783714ae

---

## The Symfony profiler was still reachable in production and dumped the environment

**Target:** Symfony application (bug bounty)

**Severity/Bounty:** High (environment disclosure, and the profiler is a known RCE pivot)

1. Probe the classic profiler path on every host: `https://example.com/_profiler/364d74?panel=time` - a live profiler answers with the request/response inspector instead of a 404.
2. The panels expose the environment: settings values, the framework and PHP versions, the environment variables (database URL, cache DSN, mailer credentials, API keys), the internal IP and the request context.
3. The profiler also accepts arbitrary parameters and is a known gadget for RCE (it evaluates request parameters in the Twig templating context), so treat it as more than an info leak: any parameter the application passes into a template can be abused here.
4. Report with the exact URL, the list of exposed values and the profiler version; the fix is to disable the profiler in production (`framework.profiler.enabled: false` / `web_profiler: false`) and to block `/_profiler/` at the edge.
5. Do not try to execute code through it unless the rules of the programme allow it - the disclosure alone is the finding.
Root cause: The Symfony profiler was left enabled in production, so an unauthenticated request could read the full application environment, including credentials and internal addresses.

> Source: https://samshadow.medium.com/mitigating-risks-securing-symfony-profiler-from-unwanted-exposure-14e90a53dd65

---

## Swagger UI attack vectors - valid default credentials in examples, unauthenticated signup, DOM-XSS in Swagger < 3.38.0

**Target:** various bug bounty scopes (Swagger UI instances)

**Severity/Bounty:** $$$ (as titled)

1. Find Swagger UI surfaces in scope with nuclei templates, then review the interface manually.
2. Vector 1 (full API access): in one Swagger UI every endpoint required an api-key except user/sign-in; opening that endpoint revealed its DEFAULT example value was VALID - signing in with it returned a valid api-key granting access to all the other APIs.
3. Vector 2 (improper access control): a signup endpoint in another scope required no authorization at all - unlimited user creation.
4. Vector 3 (DOM-XSS): Swagger UI versions 3.14.1 <= v < 3.38.0 ship an outdated DomPurify; bypass with the mtext/mglyph mutation-XSS payload: <form><math><mtext></form><form><mglyph><svg><mtext><textarea><path id="</textarea><img onerror=alert('textarea') src=1>"></form>...

Root cause: Swagger UI deployments leak working default credentials in examples, expose unauthenticated write endpoints, and old versions bundle a DomPurify vulnerable to mutation XSS.

> Source: https://memmedrehimzade.medium.com/swaggerd%C9%99-qar%C5%9F%C4%B1la%C5%9Fd%C4%B1%C4%9F%C4%B1m-h%C3%BCcum-vektorlar%C4%B1-f3659eeccac5

---

## PostgREST/Supabase table CRUD without row-level security - PATCH your own points to the top

**Target:** web3 points/campaigns platform (Supabase backend)

**Severity/Bounty:** points ledger manipulation (rank #1); admin JWT against the whole API; no reward

1. Web3 points platform (campaigns earn coins redeemable for tokens); inspect the rewards page network traffic - the backend is Supabase (sub.supabase.co), which serves the whole database through PostgREST.
2. Learn the API grammar: https://<project>.supabase.co/rest/v1/<table>?select=*&<column>=eq.<value> is the REST equivalent of select * from <table> where <column> = <value>; the table name sits at the end of the path (here /rest/v1/points_accounts - the points ledger).
3. Read your own row: GET /rest/v1/points_accounts?select=*&wallet_address=eq.<your wallet> - returns the full record (id, user_id, points, staked_points, group).
4. Update it: PATCH the same URL with the full record JSON, changing one key (points: 666666666) - the request succeeds; reload the site and the account is rank #1.
5. The missing authorization is table-wide: the same CRUD works on other tables (e.g. deals) - enumerate every table name visible in traffic and JS.
6. Escalate through the source: grep the JS for supabase variables - TWO JWTs surface: one with role anon, and one with role ADMIN for the platform's own API host (which also exposes its swagger documentation); the admin JWT validates against every endpoint in the docs.
7. Bonus observation: the Intercom support widget exposes all users' support tickets.
8. Technique: (1) supabase.co in network traffic means the entire database is a REST API - learn the PostgREST grammar (table in path, select=/eq. filters, PATCH/POST/DELETE for writes) and test CRUD on EVERY table; (2) the protection is per-table row-level security - when it is missing, PATCH on your own row changes server-side values (points, balances, entitlements) that the UI treats as trusted; (3) grep the JS for JWTs: Supabase projects ship anon AND service-role tokens - the service/admin token validates against the whole API; (4) check for swagger on the platform's own API host; (5) points/balance ledgers on web3 reward platforms are the money table - the first place to test writes.

Root cause: The Supabase/PostGREST REST API exposed database tables (points_accounts, deals) without row-level security or write restrictions, and the client JavaScript shipped both anon and admin-role JWTs, allowing arbitrary CRUD against the database and full admin API access.

> Source: https://aminudin.medium.com/exploiting-idor-vulnerability-in-postgrest-ba0e980032b7

---

## Exposed WireMock mock server - /mappings leaks recorded PII and accepts new mappings (arbitrary content on the company domain)

**Target:** engagement target (empty-landing-page domain running an exposed WireMock instance)

**Severity/Bounty:** full chain - PII leak + arbitrary trusted-domain content + unauth shutdown/reset

1. On a domain with no landing page (blank root), run directory brute-forcing - /mappings surfaced as a recognizable endpoint name.
2. GET /mappings returns the server's complete configuration: every mocked route, request matchers and response bodies - recorded mock responses contained real PII (usernames, passwords, financial records).
3. Craft requests from the mappings (the map doubles as an endpoint inventory) and harvest the data each route returns.
4. POST new mappings to /mappings - the server accepts attacker-defined routes: create arbitrary pages served on the company's own domain (PoCs: /exec cookie-stealer page sending session cookies to a reverse proxy; /login credential-harvesting page mirroring the real login, pulling resources from an unprotected staging server for authenticity; /vapt page with an image field for content injection and an SSRF field making the server issue outbound requests).
5. Continue brute-forcing with a larger wordlist: /__admin/swagger-ui exposes the full API documentation including undocumented sensitive endpoints.
6. POST /__admin/shutdown (no authentication) - the server shuts down completely (unauthenticated DoS).
7. POST /__admin/reset wipes all mappings and clears the request journal (configuration loss + log tampering to cover tracks).
8. Technique: (1) an empty/blank domain is not a dead domain - it often hosts a service (mock servers, APIs) reachable only by path; (2) know the fingerprints of mock-service frameworks (WireMock: /mappings, /__admin/*, request journal) and test their admin APIs for both read (recorded data) and write (new mappings) exposure; (3) writable mappings = attacker-controlled content on the trusted domain - the strongest phishing primitive (a /login page on the real domain that mirrors the real login); (4) mock servers record traffic - their journals and stubs can hold production-shaped PII copied from real systems.

Root cause: A WireMock mock server was deployed on a public domain with its admin API (/mappings, /__admin/swagger-ui, /__admin/shutdown, /__admin/reset) unauthenticated, exposing recorded PII, allowing arbitrary mapping creation (content on the trusted domain), and permitting unauthenticated shutdown and reset.

> Source: https://medium.com/@tusharpuri6/peering-into-the-shadows-how-an-empty-domain-led-to-a-full-blown-exploitation-chain-b06219d92d0e
