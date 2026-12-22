# GraphQL — Techniques

12 step-by-step write-ups.

## The Mutation Everyone Tested, and the One Field Nobody Did: GraphQL Field-Level Authorization Bypass

**Target:** Coppergate Learning (online education platform, anonymised)

1. With a student account, confirmed the intended use of the updateEnrollment mutation worked on their own record: mutation { updateEnrollment(enrollmentId: "my-own-id", input: { notificationsEnabled: false }) { id notificationsEnabled } }.
2. Confirmed object-level authorization was enforced by replaying the same mutation against another student's enrollmentId, which returned an authorization error.
3. Ran introspection and pulled the full UpdateEnrollmentInput type instead of only the fields the student UI used, finding notificationsEnabled, displayName, finalGrade, gradeLockedByInstructor and completionStatus.
4. Noted finalGrade and gradeLockedByInstructor had no UI control anywhere in the student interface, indicating instructor-only fields sharing the same mutation.
5. Sent mutation { updateEnrollment(enrollmentId: "my-own-id", input: { finalGrade: 100.0, gradeLockedByInstructor: true }) { id finalGrade } } as the student account, which succeeded.
6. Verified the grade field on the own enrollment actually persisted at the attacker-set value with no instructor-role check applied, then reverted it to the original value.
Root cause: The resolver checks object ownership but applies no role-based field-level authorization, so students can set instructor-only grade fields on their own enrollment.

> Source: https://medium.com/@t4nv1/the-mutation-everyone-tested-and-the-one-field-nobody-did-graphql-field-level-authorization-1dd74c83ddcf

---

## How I Found an Unauthenticated GraphQL API Leaking User Data

**Target:** Undisclosed company (bug bounty — details generalized per program policy)

1. During recon, find an endpoint that responds to {"query":"{__typename}"} with {"data":{"__typename":"Query"}} — confirms live GraphQL.
2. Fingerprint the implementation by sending a deliberately invalid query and analyzing the error message format.
3. Run introspection: {"query":"query{__schema{types{name kind fields{name args{name} type{name kind ofType{name}}}}}}"} — receive full schema map showing all types, queries, fields, and arguments.
4. If introspection is disabled, use field suggestions ("Did you mean email?") and Clairvoyance/GraphQL Cop to reconstruct the schema iteratively.
5. Issue queries for user objects with no authentication headers — API returns PII (emails, names, etc.) at scale; paginate with nextPageToken/cursor to prove full dataset exposure.
Root cause: GraphQL endpoint answered sensitive queries without requiring authentication; resolver-level authorization was never implemented — teams authenticated the endpoint gateway but forgot to enforce object-level authorization at each resolver field.

> Source: https://medium.com/@OmarTamer0/how-i-found-an-unauthenticated-graphql-api-leaking-user-data-eeec3d54fe74

---

## Persisted queries / APQ are **not** a security boundary

**Target:** N/A (reference: HACKTRICKS)

A common blue-team assumption is that **Automatic Persisted Queries (APQ)** prevent arbitrary GraphQL from reaching the server because clients normally send only a SHA-256 hash. In practice, APQ is mostly a **bandwidth/latency optimization**, not a safelist:

1. send only the hash and `extensions.persistedQuery`
2. if the server answers with `PersistedQueryNotFound`, resend the same request **with the full `query` string**
3. many Apollo-style deployments will execute it and cache that operation for later requests

This means that if the target only enabled APQ, you can often still submit **new introspection queries, aliases, deep fragments, or brute-force mutations** on the first request. Real safelisting normally requires a **pre-registered persisted-query list** and rejecting raw operation strings.

```json
{
  "operationName": "probe",
  "variables": null,
  "extensions": {
    "persistedQuery": {
      "version": 1,
      "sha256Hash": "<unknown-hash>"
    }
  }
}
```

If the response contains `PersistedQueryNotFound`, immediately retry adding a full `query` field. Also note that some clients use **GET** for hash-only APQ requests and only fall back to a full query when the hash misses, so WAF or cache rules built around the hash-only path may miss the dangerous request.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## GraphQL Security Testing

**Target:** N/A (reference: personal security KB)

1. Find GraphQL endpoint: /graphql, /api/graphql, /v1/graphql
2. Run introspection query to map full schema
3. Visualize schema at https://graphql-kit.com/graphql-voyager/
4. Import schema to Postman for endpoint analysis
5. Test each query/mutation for IDOR, auth bypass, injection
6. Test SQLi, XSS, SSRF within query arguments
7. Use clairvoyance for blind introspection (when introspection disabled)

Root cause: N/A (reference technique, no target context)

---

## Hidden GraphQL endpoint on a GE Healthcare subdomain exposed sensitive data

**Target:** Redacted-myinstall.cloud.gehealthcare.com (GE Healthcare)

**Severity/Bounty:** Not stated (Hall of Fame)

1. Enumerate subdomains and visit the third-tier hosts; one stands out.
2. Fuzz for GraphQL paths with a wordlist (`/graphql`, `/graphiql`, `/v1/explorer`, `/graphql/console/`, `/graphql.php`) using ffuf.
3. `/graphql` returns 500 to a GET and accepts a POST - introspection is enabled.
4. Query the schema and pull sensitive objects (users, installs, tokens) without authentication.
Root cause: A GraphQL endpoint was deployed without authentication or authorization and with introspection enabled, so the whole schema and its data are queryable.

> Source: https://debprasadbanerjee502.medium.com/the-easiest-bug-to-get-a-hall-of-fame-from-a-billion-dollar-company-8278fd7b3035

---

## Time-based SQL injection through a GraphQL argument

**Target:** Bug bounty target (redacted)

**Severity/Bounty:** Not stated

1. A subdomain returns 403; fuzzing paths surfaces a 500 on `/graphql`.
2. Run the standard introspection query to dump `__schema` (types, fields, arguments) - introspection is open.
3. Pick an argument that reaches the database and inject a time delay (`' OR sleep(10)-- -`) into the query value.
4. Measure response time: the delayed response confirms SQL injection through the GraphQL resolver.
Root cause: The GraphQL resolver passes argument values into a SQL query without parameterisation, and the endpoint exposes introspection and error detail.

> Source: https://0xgad.medium.com/sql-injection-in-graphql-2859c96547a8

---

## Decompiling the fintech Android app found a second domain with unauthenticated GraphQL queries exposing users

**Target:** Fintech bug bounty (redacted) - mobile-only backend on a secondary domain

**Severity/Bounty:** Bounty paid (2x and 1x awards)

1. Back up the installed APK (Lucky Patcher or adb), then `apktool d app.apk` and grep the decompiled tree for the bank's domain names.
2. The app talks to a *secondary* domain, not the base domain - that is why the web-surface hunt missed the mobile backend.
3. Query SecurityTrails for that secondary domain to find dev/test/prod subdomains; the dev and test hosts expose a GraphQL Playground.
4. A Playground is not a finding by itself - prove impact. Introspection is usually on: run the `__schema` introspection query, or reuse the Playground's Documentation tab.
5. If introspection is disabled, capture the request and replay a known-good response through a public Playground to get the visual explorer back.
6. In dev/test a query returned all platform users (developer and business-client PII); in production an unauthenticated query allowed email/phone existence checks. None of it required a token.
7. Report the three issues with the query documents and the unauthenticated requests.
Root cause: The mobile-only backend was deployed on a separate domain with GraphQL introspection and data queries left unauthenticated in non-production and production environments.

> Source: https://0x4kd.medium.com/graphql-exploitation-techniques-fintech-bug-bounty-part-2-b05b9cb7d64b

---

## Facebook GraphQL IDOR: swapping assetOwnerId returned any business account's data sources

**Target:** business.facebook.com (Meta) - /api/graphql/

**Severity/Bounty:** Not stated

1. Learn the endpoint shape: `POST https://business.facebook.com/api/graphql/` with `X-Fb-Friendly-Name` (or `fb_api_req_friendly_name`) selecting the operation, and a `variables` JSON carrying the arguments.
2. While using Pages/Business Manager, capture requests and collect the friendly names - they are readable operation names, which makes the schema easy to map without introspection.
3. Two operations take `{"assetOwnerId": "<id>"}`: `BusinessUnifiedScopingGlobalScopeSelectorSearchSourceQuery` and `AccountQualityHubAssetOwnerViewV2Query`.
4. Change `assetOwnerId` to a business id you do not own and replay; the response returns that owner's connected data sources.
5. Confirm against your own account: A's id returns A's data, B's id returns B's data, and the data is not public.
6. Report as an IDOR inside a GraphQL query - the operation authorizes the session but never checks that the caller owns the requested assetOwnerId.
Root cause: The GraphQL operation trusts the client-supplied assetOwnerId variable and never verifies that the authenticated user owns that business account, so any owner's connected data sources can be read.

> Source: https://medium.com/@mukundbhuva/accessing-the-data-sources-of-any-facebook-business-account-via-idor-in-graphql-1fc963ad3ecd

---

## GraphQL introspection exposed the MFA recovery-code query, which returned the recovery code without the password

**Target:** GraphQL-based application with MFA (bug bounty)

**Severity/Bounty:** $1,000 plus a bonus

1. Enable MFA on your own account: the app shows a recovery code, and the "recovery codes" view asks for the account password before showing it again.
2. Send a standard introspection query to the GraphQL endpoint (`{"query":"query IntrospectionQuery{__schema{...}}"}`) and read the whole schema - dump it into GraphQL Voyager or the InQL Scanner Burp extension to make it readable.
3. In the schema, find the query that returns the recovery codes (its name and arguments make it obvious).
4. Paste that query into Repeater and send it with the session cookie: the response contains the recovery codes and no password was requested.
5. The recovery code is a single-factor bypass - use it as the second factor to log in, so the account is yours.
6. Report it as an authentication flaw (secret returned without re-authentication) plus an information disclosure (introspection enabled on a production API).
Root cause: The GraphQL API exposed its schema through introspection, and the recovery-code query returned the MFA backup codes without re-authenticating, so the second factor could be bypassed entirely.

> Source: https://securitycipher.medium.com/1000-bug-using-simple-graphql-introspection-query-b68da8260877

---

## The role id travelled in the mutation, and brute-forcing it found the super-admin role

**Target:** Training platform with GraphQL API (pentest)

**Severity/Bounty:** Critical (super admin privilege escalation)

1. Map the roles in the UI and in the traffic: the application uses GraphQL for every call, and a Support Administrator is allowed to assign the "Training Manager" role.
2. Intercept the role-update mutation and look at the request body: it carries the role identifiers as plain numbers.
3. Brute-force the role id in the mutation - the reserved super-admin role is not documented anywhere in the UI, but it is just another number, and `1000` turned out to be the "Admin Owner" role.
4. Submit the mutation with your own user id and role id `1000`: the server grants it, although the UI states that only one Admin Owner may exist and that it can never be assigned.
5. Confirm the escalation from the session (the admin dashboard and its menus appear), then report.
6. The general point: role identifiers are not secrets. The server must validate the requested role against the caller's permissions rather than trust a numeric id - and reserved roles must be refused server-side.
Root cause: The GraphQL role-update mutation accepted a role identifier without checking it against the caller's permissions, so brute-forcing the numeric id yielded the reserved super-admin role.

> Source: https://medium.com/@ravindu.lakmina1/how-i-discovered-a-critical-vulnerability-during-a-pentest-idor-to-privilege-escalation-937230b06e62

---

## A GraphQL membership mutation let a low-level user add themselves to the shared Google Drive connection

**Target:** Automation platform with shared app connections (bug bounty)

**Severity/Bounty:** $921 (privilege escalation)

1. The platform connects apps (here Google Drive) and shares them with workspace members. An administrator adds a member to the shared connection; a low-level user may use the shared connection but must not add anyone to it.
2. As the administrator, capture the request that adds the member.
3. As the low-level user, open the connection settings, edit the connection name and intercept the GraphQL call: `POST /api/zap-management/graphql` with `operationName: CreateAuthMembership` and the variables `{"id": "<connection id>", "memberId": "<member to add>"}`.
4. Replace the member id with the one you want to add and send the captured mutation with the low-level user's token - it succeeds.
5. The added user now has access to the shared Google Drive data, i.e. confidential files, and the admin's own membership can be tampered with.
6. Report it as a missing field-level authorization on the mutation: the resolver must check the caller's permission before it creates a membership, not rely on the UI hiding the button.
Root cause: The GraphQL mutation that creates a membership on a shared application connection performed no permission check, so a low-privileged user could add arbitrary members - including themselves - to a shared Google Drive.

> Source: https://infosecwriteups.com/921-privilege-escalation-unauthorized-user-addition-to-shared-app-connections-0780134d6cf1

---

## Strapi users-permissions GraphQL mutations unauthenticated - updateUsersPermissionsUser changes email/role even when the response says 'Operation failed'

**Target:** user management system admin panel (Strapi-style usersPermissions GraphQL at /graphql)

**Severity/Bounty:** 3 criticals (admin ATO, privilege escalation, admin PII disclosure)

1. Visit https://admin-example.com/graphql unauthenticated - the endpoint is live and interactive (mutations enumerable without auth).
2. Discover the mutation updateUsersPermissionsUser (Strapi users-permissions plugin). Craft it against an admin account id, changing email to attacker@example.com, blocked: false, confirmed: true.
3. The server responds 'Operation failed' - but VERIFY the actual state: the admin's email HAS been updated in the database. Never trust the GraphQL error envelope; check the object after every 'failed' mutation.
4. Chain the email control to full ATO: mutation forgotPassword(email: "attacker@example.com") sends the reset token to the attacker's inbox; then resetPassword(password: ..., code: <token>) returns a privileged JWT for the admin account.
5. Privilege escalation variant: the same mutation accepts role: <id> - change your own standard user to the Super Editor role (again a 'failed' response, actual success), and demote other admins.
6. PII disclosure variant: unauthenticated query usersPermissionsUsers returns all users' username, email, failedAttempt, recoveryToken, lastPasswords, confirmed, blocked, role - password recovery tokens and password history included.
7. Technique: (1) Strapi/GraphQL admin surfaces: fingerprint updateUsersPermissionsUser / usersPermissionsUsers / forgotPassword / resetPassword mutation names and test them unauthenticated; (2) the 'Operation failed' response with a committed write is the key trap - state verification (re-query the object, try the login/reset flow) is what turns a dead-looking mutation into an ATO; (3) a mutation that changes email+confirmed+blocked together pre-answers the verification and lockout checks in the follow-on reset chain.

Root cause: The GraphQL endpoint exposed Strapi users-permissions mutations and queries without authentication or per-field authorization, and returned generic error envelopes even when the underlying database write succeeded, so unauthenticated callers could rewrite admin emails and roles (the response lying about failure) and read password recovery tokens.

> Source: https://medium.com/@4bdo/how-i-hacked-a-user-management-system-and-found-3-critical-graphql-vulnerabilities-4362eff1a38f
