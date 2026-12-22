# API Testing — Techniques

10 step-by-step write-ups.

## Parameter pollution by technology — PHP 8.3.11 AND Apache 2.4.62 <a href="#id-9523" id="id-9523"></a>

**Target:** N/A (reference: personal KB)

1. Ignore anything after %00 in the parameter name .
2. Handle name\[] as array .
3. \_GET not meaning GET Method .
4. Prefer the last parameter .

Root cause: N/A (reference technique, no target context)

---

## Parameter pollution by technology — Ruby 3.3.5 and WEBrick 1.8.2

**Target:** N/A (reference: personal KB)

1. Uses the & and ; delimiters to split parameters .
2. Not Recognized name\[] .
3. Prefer the first parameter .

Root cause: N/A (reference technique, no target context)

---

## Parameter pollution by technology — Spring MVC 6.0.23 AND Apache Tomcat 10.1.30 <a href="#dd68" id="dd68"></a>

**Target:** N/A (reference: personal KB)

1. POST RequestMapping == PostMapping & GET RequestMapping == GetMapping .
2. POST RequestMapping & PostMapping Recognized name\[] .
3. Prefer name if name AND name\[] existing .
4. Concatenate parameters e.g. first,last .
5. POST RequestMapping & PostMapping Recognized query parameter with Content-Type .

Root cause: N/A (reference technique, no target context)

---

## Parameter pollution by technology — **NodeJS** 20.17.0 **AND** Express 4.21.0 <a href="#id-6d72" id="id-6d72"></a>

**Target:** N/A (reference: personal KB)

1. Recognized name\[] .
2. Concatenate parameters e.g. first,last .

Root cause: N/A (reference technique, no target context)

---

## Parameter pollution by technology — GO 1.22.7 <a href="#id-63dc" id="id-63dc"></a>

**Target:** N/A (reference: personal KB)

1. NOT Recognized name\[] .
2. Prefer the first parameter .

Root cause: N/A (reference technique, no target context)

---

## Parameter pollution by technology — Python 3.12.6 AND Werkzeug 3.0.4 AND Flask 3.0.3 <a href="#b853" id="b853"></a>

**Target:** N/A (reference: personal KB)

1. NOT Recognized name\[] .
2. Prefer the first parameter .

Root cause: N/A (reference technique, no target context)

---

## Parameter pollution by technology — Python 3.12.6 AND Django 4.2.15 <a href="#id-8079" id="id-8079"></a>

**Target:** N/A (reference: personal KB)

1. NOT Recognized name\[] .
2. Prefer the last parameter .

Root cause: N/A (reference technique, no target context)

---

## Parameter pollution by technology — Python 3.12.6 AND Tornado 6.4.1 <a href="#id-2ad8" id="id-2ad8"></a>

**Target:** N/A (reference: personal KB)

1. NOT Recognized name\[] .
2. Prefer the last parameter .

Root cause: N/A (reference technique, no target context)

---

## GetAll method guessing on page-source API endpoints - the 401/200 split exposes the unguarded table

**Target:** undisclosed website (jobs/students/employers portal)

**Severity/Bounty:** -> (critical, unauthenticated data access)

1. Inspect the page source of public pages that display counts (registered students, jobs, employers) - the numbers come from AJAX queries revealing the API structure: /api/... paths.
2. Test the discovered API roots directly: /api, /api/Admin/Jobs, /api/Admin/Employers - all 404 (wrong path depth).
3. Guess METHOD names on the endpoint pattern: try common RPC-style verbs until /api/Admin/Jobs/GetAll and /api/Admin/Employers/GetAll return 401 Unauthorized - 401 (not 404) proves the methods EXIST and are auth-protected.
4. Continue across every table-shaped endpoint: /api/Admin/Students/GetAll returns 200 with the FULL Students table - no 401 - every field of every student record exposed unauthenticated.
5. Report: critical-severity unauthenticated access to admin data endpoints.
6. Technique: (1) page-source AJAX calls reveal API path shapes for free - mine them before any fuzzing; (2) when endpoints 404, append guessed method names (GetAll, GetById, List, Search) - the 401-vs-404-vs-200 ladder tells you which methods exist and which forgot the auth check; (3) the auth check is per-endpoint, not per-API - walk EVERY table/controller because one of them (Students here) will be missing the filter the others have.

Root cause: The admin API enforces authentication per-controller rather than centrally, so the Students/GetAll method was deployed without the authorization filter its sibling endpoints carry.

> Source: https://medium.com/@HuseyinAdgzl/how-i-found-my-first-bug-in-bug-bounty-journey-49a318874ed8

---

## Generic search endpoint with a resource-type parameter - enumerate accepted values and swap to restricted object types

**Target:** SaaS platform with role-restricted data (low-level members barred from templates and team-member info)

**Severity/Bounty:** restricted-data disclosure to low-privilege members (two findings, reported)

1. Define the authorization boundary first: low-level members cannot see template info or the members dashboard - those are admin-facing surfaces.
2. Mine the background traffic: with the proxy on, operate the UI as a low-level member - a flood of background API requests fires even where the UI shows nothing; one of them retrieves the template info the UI hides (hidden-API BOLA).
3. Find the search endpoint: the search function returns customers but nothing for team members; in the background traffic locate the search request: GET /search?limit=25&offset=0&query=<q>&resource=customers.
4. The resource parameter is an object-type selector: enumerate its accepted values by navigating/fuzzing - it accepts only four, one of which is 'users' (the team members).
5. Search for the platform's mail domain with resource=users - the response discloses team members' info that the low-level role can never see through the UI.
6. Technique: (1) on generic/shared endpoints (search, export, list), treat type-selector parameters (resource, type, object, entity) as authorization boundaries - enumerate ALL accepted values and try each against data your role cannot reach; (2) always review every background API request the SPA fires - the UI's restrictions frequently do not extend to the requests it silently makes.

Root cause: The shared search endpoint authorized the search operation but not the object TYPE named in the resource parameter, so a low-privilege member could redirect a legitimate search at the restricted users resource; background APIs likewise served role-restricted template data without re-checking the caller's role.

> Source: https://medium.com/@momen_besher/apis-are-so-easy-to-exploit-80bf65941e28
