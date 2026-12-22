# IDOR — Tips

40 tips, payloads and methodology notes.

## Insecure Direct Object References

> Insecure Direct Object References (IDOR) is a security vulnerability that occurs when an application allows users to directly access or modify objects (such as files, database records, or URLs) based on user-supplied input, without sufficient access controls. This means that if a user changes a parameter value (like an ID) in a URL or API request, they might be able to access or manipulate data that they aren’t authorized to see or modify.

> Source: PayloadAllTheThings

---

## Insecure Direct Object References — Methodology

IDOR stands for Insecure Direct Object Reference. It's a type of security vulnerability that arises when an application provides direct access to objects based on user-supplied input. As a result, attackers can bypass authorization and access resources in the system directly, potentially leading to unauthorized information disclosure, modification, or deletion. **Example of IDOR**: Imagine a web application that allows users to view their profile by clicking a link `https://example.com/profile?user_id=123`:

```php
<?php $user_id = $_GET['user_id']; $user_info = get_user_info($user_id); ...
```

Here, `user_id=123` is a direct reference to a specific user's profile. If the application doesn't properly check that the logged-in user has the right to view the profile associated with `user_id=123`, an attacker could simply change the `user_id` parameter to view other users' profiles:

```ps1
https://example.com/profile?user_id=124
```

> Source: PayloadAllTheThings

---

## Common Identifiers Parameter

Some identifiers can be guessed like names and emails, they might grant you access to customer data. * Name: `john`, `doe`, `john.doe`, ... * Email: `john.doe@mail.com` * Base64 encoded value: `am9obi5kb2VAbWFpbC5jb20=` **Examples**: * [HackerOne - Insecure Direct Object Reference (IDOR) - Delete Campaigns - datph4m](https://hackerone.com/reports/1969141)

> Source: PayloadAllTheThings

---

## Hashed Parameter

Sometimes we see websites using hashed values to generate a random user id or token, like `sha1(username)`, `md5(email)`, ... * MD5: `098f6bcd4621d373cade4e832627b4f6` * SHA1: `a94a8fe5ccb19ba61c4c0873d391e987982fbbd3` * SHA2: `9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08` **Examples**: * [IDOR with Predictable HMAC Generation - DiceCTF 2022 - CryptoCat](https://youtu.be/Og5_5tEg6M0)

> Source: PayloadAllTheThings

---

## IDOR Tips

* Change the HTTP request: `POST → PUT` * Change the content type: `XML → JSON` * Transform numerical values to arrays: `{"id":19} → {"id":[19]}` * Use Parameter Pollution: `user_id=hacker_id&user_id=victim_id`

> Source: PayloadAllTheThings

---

## Weak Pseudo Random Number Generator

* UUID/GUID v1 can be predicted if you know the time they were created: `95f6e264-bb00-11ec-8833-00155d01ef00` * MongoDB Object Ids are generated in a predictable manner: `5ae9b90a2c144b9def01ec37` * a 4-byte value representing the seconds since the Unix epoch * a 3-byte machine identifier * a 2-byte process id * a 3-byte counter, starting with a random value **Examples**: * [HackerOne - IDOR allowing to read another user's token on the Social Media Ads service - a_d_a_m](https://hackerone.com/reports/1464168) * [IDOR through MongoDB Object IDs Prediction](https://techkranti.com/idor-through-mongodb-object-ids-prediction/)

> Source: PayloadAllTheThings

---

## Wildcard Parameter

Send a wildcard (`*`, `%`, `.`, `_`) instead of an ID, some backend might respond with the data of all the users. * `GET /api/users/* HTTP/1.1` * `GET /api/users/% HTTP/1.1` * `GET /api/users/_ HTTP/1.1` * `GET /api/users/. HTTP/1.1`

> Source: PayloadAllTheThings

---

## Methodology

IDOR stands for Insecure Direct Object Reference. It's a type of security vulnerability that arises when an application provides direct access to objects based on user-supplied input. As a result, attackers can bypass authorization and access resources in the system directly, potentially leading to unauthorized information disclosure, modification, or deletion.

**Example of IDOR**:

Imagine a web application that allows users to view their profile by clicking a link `https://example.com/profile?user_id=123`:

```php
<?php
    $user_id = $_GET['user_id'];
    $user_info = get_user_info($user_id);
    ...
```

Here, `user_id=123` is a direct reference to a specific user's profile. If the application doesn't properly check that the logged-in user has the right to view the profile associated with `user_id=123`, an attacker could simply change the `user_id` parameter to view other users' profiles:

```ps1
https://example.com/profile?user_id=124
```

![https://lh5.googleusercontent.com/VmLyyGH7dGxUOl60h97Lr57F7dcnDD8DmUMCZTD28BKivVI51BLPIqL0RmcxMPsmgXgvAqY8WcQ-Jyv5FhRiCBueX9Wj0HSCBhE-_SvrDdA6_wvDmtMSizlRsHNvTJHuy36LG47lstLpTqLK](https://raw.githubusercontent.com/swisskyrepo/PayloadsAllTheThings/master/Insecure%20Direct%20Object%20References/Images/idor.png)

---

## Methodology — Numeric Value Parameter

Increment and decrement these values to access sensitive information.

* Decimal value: `287789`, `287790`, `287791`, ...
* Hexadecimal: `0x4642d`, `0x4642e`, `0x4642f`, ...
* Unix epoch timestamp: `1695574808`, `1695575098`, ...

**Examples**:

* [HackerOne - IDOR to view User Order Information - meals](https://hackerone.com/reports/287789)
* [HackerOne - Delete messages via IDOR - naaash](https://hackerone.com/reports/697412)

---

## Methodology — Common Identifiers Parameter

Some identifiers can be guessed like names and emails, they might grant you access to customer data.

* Name: `john`, `doe`, `john.doe`, ...
* Email: `john.doe@mail.com`
* Base64 encoded value: `am9obi5kb2VAbWFpbC5jb20=`

**Examples**:

* [HackerOne - Insecure Direct Object Reference (IDOR) - Delete Campaigns - datph4m](https://hackerone.com/reports/1969141)

---

## Methodology — Weak Pseudo Random Number Generator

* UUID/GUID v1 can be predicted if you know the time they were created: `95f6e264-bb00-11ec-8833-00155d01ef00`
* MongoDB Object Ids are generated in a predictable manner: `5ae9b90a2c144b9def01ec37`
    * a 4-byte value representing the seconds since the Unix epoch
    * a 3-byte machine identifier
    * a 2-byte process id
    * a 3-byte counter, starting with a random value

**Examples**:

* [HackerOne - IDOR allowing to read another user's token on the Social Media Ads service - a_d_a_m](https://hackerone.com/reports/1464168)
* [IDOR through MongoDB Object IDs Prediction](https://techkranti.com/idor-through-mongodb-object-ids-prediction/)

---

## Methodology — Hashed Parameter

Sometimes we see websites using hashed values to generate a random user id or token, like `sha1(username)`, `md5(email)`, ...

* MD5: `098f6bcd4621d373cade4e832627b4f6`
* SHA1: `a94a8fe5ccb19ba61c4c0873d391e987982fbbd3`
* SHA2: `9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08`

**Examples**:

* [IDOR with Predictable HMAC Generation - DiceCTF 2022 - CryptoCat](https://youtu.be/Og5_5tEg6M0)

---

## Methodology — Wildcard Parameter

Send a wildcard (`*`, `%`, `.`, `_`) instead of an ID, some backend might respond with the data of all the users.

* `GET /api/users/* HTTP/1.1`
* `GET /api/users/% HTTP/1.1`
* `GET /api/users/_ HTTP/1.1`
* `GET /api/users/. HTTP/1.1`

---

## 1. Identifying Potential IDORs

1. Look for **parameters that reference an object**:
   * Path: `/api/user/1234`, `/files/550e8400-e29b-41d4-a716-446655440000`  
   * Query: `?id=42`, `?invoice=2024-00001`  
   * Body / JSON: `{"user_id": 321, "order_id": 987}`  
   * Headers / Cookies: `X-Client-ID: 4711`
2. Prefer endpoints that **read or update** data (`GET`, `PUT`, `PATCH`, `DELETE`).
3. Note when identifiers are **sequential or predictable** – if your ID is `64185742`, then `64185741` probably exists.
4. Explore hidden or alternate flows (e.g. *"Paradox team members"* link in login pages) that might expose extra APIs.
5. Use an **authenticated low-privilege session** and change only the ID **keeping the same token/cookie**. The absence of an authorization error is usually a sign of IDOR.

---

## 1. Identifying Potential IDORs — Quick manual tampering (Burp Repeater)

```
PUT /api/lead/cem-xhr HTTP/1.1
Host: www.example.com
Cookie: auth=eyJhbGciOiJIUzI1NiJ9...
Content-Type: application/json

{"lead_id":64185741}
```

---

## 1. Identifying Potential IDORs — Automated enumeration (Burp Intruder / curl loop)

```bash
for id in $(seq 64185742 64185700); do
  curl -s -X PUT 'https://www.example.com/api/lead/cem-xhr' \
       -H 'Content-Type: application/json' \
       -H "Cookie: auth=$TOKEN" \
       -d '{"lead_id":'"$id"'}' | jq -e '.email' && echo "Hit $id";
done
```

---

## 1. Identifying Potential IDORs — Enumerating predictable download IDs (ffuf)

Authenticated file-hosting panels often store per-user metadata in a single `files` table and expose a download endpoint such as `/download.php?id=<int>`. If the handler only checks whether the ID exists (and not whether it belongs to the authenticated user), you can sweep the integer space with your valid session cookie and steal other tenants' backups/configs:

```bash
ffuf -u http://file.era.htb/download.php?id=FUZZ \
  -H "Cookie: PHPSESSID=<session>" \
  -w <(seq 0 6000) \
  -fr 'File Not Found' \
  -o hits.json
jq -r '.results[].url' hits.json    # fetch surviving IDs such as company backups or signing keys
```

* `-fr` removes 404-style templates so only true hits remain (e.g., IDs 54/150 leaking full site backups and signing material).
* The same FFUF workflow works with Burp Intruder or a curl loop—just ensure you stay authenticated while incrementing IDs.

---

---

## 1. Identifying Potential IDORs — Authenticated combinatorial enumeration (ffuf + jq)

Some IDORs accept **multiple object IDs** (e.g., chat threads between two users). If the app only checks that you're logged in, you can fuzz both IDs while keeping your session cookie:

```bash
ffuf -u 'http://target/chat.php?chat_users[0]=NUM1&chat_users[1]=NUM2' \
  -w <(seq 1 62):NUM1 -w <(seq 1 62):NUM2 \
  -H 'Cookie: PHPSESSID=<session>' \
  -ac -o chats.json -of json
```

Then, post-process the JSON output with `jq` to remove symmetric duplicates (A,B) vs (B,A) and keep only unique pairs:

```bash
jq -r '.results[] | select((.input.NUM1|tonumber) < (.input.NUM2|tonumber)) | .url' chats.json
```

---

---

## 1. Identifying Potential IDORs — Error-response oracle for user/file enumeration

When a download endpoint accepts both a username and a filename (e.g. `/view.php?username=<u>&file=<f>`), subtle differences in error messages often create an oracle:

- Non-existent username → "User not found"
- Bad filename but valid extension → "File does not exist" (sometimes also lists available files)
- Bad extension → validation error

With any authenticated session, you can fuzz the username parameter while holding a benign filename and filter on the "user not found" string to discover valid users:

```bash
ffuf -u 'http://target/view.php?username=FUZZ&file=test.doc' \
  -b 'PHPSESSID=<session-cookie>' \
  -w /opt/SecLists/Usernames/Names/names.txt \
  -fr 'User not found'
```

Once valid usernames are identified, request specific files directly (e.g., `/view.php?username=amanda&file=privacy.odt`). This pattern commonly leads to unauthorized disclosure of other users’ documents and credential leakage.

---

---

## 1. Identifying Potential IDORs — Search-index authorization bypass and blind substring oracle

Search, autocomplete, filtering, and analytics are often backed by a secondary index. If an application removes a restricted field only while rendering or serializing a result, but still lets that field participate in search evaluation, a low-privileged user can infer its contents. Constrain the query to one object the user can access so that the object's presence becomes a membership test for attacker-controlled text in any of its indexed fields.

A practical test is to compare an administrator with a deliberately restricted account, select an object whose hidden field is known from the administrator session, and combine a candidate term with the narrowest available tenant/workspace and object filters. For example, a Lucene-style endpoint might accept a query shaped like this:

```http
GET /api/search?query={candidate}%20AND%20((workspaceId=1%20AND%20ITEM_DETAILS:ITEM_ID=23)) HTTP/2
Cookie: session={low_privilege_session}
```

Calibrate the oracle with known-positive and known-negative terms. A scoped item in a `200` response versus no item in a `204` response is a particularly clean signal, but result counts, body length, errors, or stable timing differences can provide the same Boolean primitive. Keep the object filter fixed: otherwise unrelated documents can produce false positives.

#### Bidirectional extraction

A substring oracle does **not** identify position zero: every character occurring anywhere in the hidden value tests positive. Start from a distinctive matching marker (for example `@` for an email or `://` for a URL), prepend each character from the expected alphabet until no extension matches, then append characters until reaching the other boundary. The core state transition can be represented as follows:

```python
def extend(seed, left):
    while True:
        hits = []
        for char in alphabet:
            trial = char + seed if left else seed + char
            if oracle(trial):
                hits.append(trial)
        if not hits:
            return seed
        if len(hits) > 1:
            return backtrack(hits, left)
        seed = hits[0]

value = extend(extend(seed, left=True), left=False)
```

Do not blindly keep the first successful extension. Multiple hidden fields, repeated substrings, or several values containing the seed can create multiple valid branches; retain them and backtrack or validate candidates using additional contextual markers. Also derive the alphabet from the data type and test how the search analyzer handles case, punctuation, token boundaries, escaping, wildcards, and reserved query characters.

The fix is to apply **object- and field-level authorization before query evaluation**: build permission-aware index documents or restrict the queried fields to those visible to the principal, validate tenant/object filters, and rebuild indexes after removing sensitive fields. For detection, alert on a fixed object filter accompanied by many overlapping one-character query extensions and rate-limit that pattern; normalizing `200`/`204` responses only obscures the signal and does not repair the authorization failure.

---

---

## 2. Real-World Case Study – McHire Chatbot Platform (2025)

During an assessment of the Paradox.ai-powered **McHire** recruitment portal the following IDOR was discovered:

* Endpoint: `PUT /api/lead/cem-xhr`
* Authorization: user session cookie for **any** restaurant test account
* Body parameter: `{"lead_id": N}` – 8-digit, **sequential** numeric identifier

By decreasing `lead_id` the tester retrieved arbitrary applicants’ **full PII** (name, e-mail, phone, address, shift preferences) plus a consumer **JWT** that allowed session hijacking. Enumeration of the range `1 – 64,185,742` exposed roughly **64 million** records.

Proof-of-Concept request:
```bash
curl -X PUT 'https://www.mchire.com/api/lead/cem-xhr' \
     -H 'Content-Type: application/json' \
     -d '{"lead_id":64185741}'
```

Combined with **default admin credentials** (`123456:123456`) that granted access to the test account, the vulnerability resulted in a critical, company-wide data breach.

---

## 3. Impact of IDOR / BOLA

* Horizontal escalation – read/update/delete **other users’** data.
* Vertical escalation – low privileged user gains admin-only functionality.
* Mass-data breach if identifiers are sequential (e.g., applicant IDs, invoices).
* Account takeover by stealing tokens or resetting passwords of other users.

---

---

## 5. Tooling

* **BurpSuite extensions**: Authorize, Auto Repeater, Turbo Intruder.  
* **OWASP ZAP**: Auth Matrix, Forced Browse.  
* **Github projects**: `bwapp-idor-scanner`, `Blindy` (bulk IDOR hunting).

---

## Hunting IDOR and BAC in B2B Apps with Burp's Authorize Extension

B2B apps hide most authorization bugs in role boundaries: create at least three identities (admin, member, outsider) in the same and different tenants. Install Burp's Authorize extension, register each identity's cookies/headers, then replay every captured request as each identity and diff status, length and body. Focus on object identifiers in JSON bodies and paths (userId, orgId, companyId, invoiceId), bulk/export endpoints, and "admin-only" actions reached by direct request. Also run the same request with the identifier changed one field at a time — B2B APIs often validate the tenant on the UI but not on the endpoint.

> Source: https://thexssrat.medium.com/hunting-for-idor-and-bac-vulnerabilities-in-b2b-applications-with-burp-suites-authorize-extension-597877b53d94

---

## IDOR Checklist — Identifiers Beyond the Numeric ID

Test every object reference, not just `id`. (1) Add parameters to endpoints that lack them: `GET /api/v1/getuser` -> `GET /api/v1/getuser?id=1234`. (2) Bypass weak validation by appending whitespace/control chars to the value (`%20`, `%09`, `%0b`, `%0c`, `%1c`-`%1f`) or padding numbers (`350` -> `00000000000000350`). (3) Try negative (`-350`), decimal (`350.0`) and delimited string (`"350,351"`) values — parsers normalise them differently from the validator. (4) Swap identifier TYPE: email, phone, username, uuid, filename, invoice/transaction reference, tenant/org id — developers often protect only the obvious numeric id. (5) Test both directions with two accounts (A on B's object and B on A's) plus anonymous, and compare status, length and body. (6) Cover bulk/export/preview/download/async-job paths and nested objects returned inside a legitimate response (the response often hands you the next identifier to try).

> Source: https://medium.com/@mohanad9837/idor-checklist-2025-443575a389d4

---

## IDOR Is Not Only About the Numeric ID

When a response contains structured identifiers (`"id": "123"`, `"email": "user@example.com"`, `"phone_number": "1234567890"`), each of those is a candidate object reference — try substituting it in the request. Developers routinely protect the obvious numeric id while leaving email, phone, username, filename and transaction reference unvalidated. Also test the same object through different verbs and paths (`GET /example?id=124`, `GET /example?email=victim@example.com`) and compare the returned object with your own baseline.

> Source: https://medium.com/@mshulkhan/idor-is-not-only-on-the-id-8e94b5cc193e

---

## Time-object IDOR: change the timestamp, not just the id

When an object carries a time value, test whether the server re-checks that the object ID belongs to that time window. Typical bug: you may edit items 'in the future', so set the time to tomorrow while keeping another user's object ID - the time check passes and the ID ownership is never compared, letting you modify past items. Fix is server-side: derive the time from the request, never trust a client-supplied timestamp.

> Source: https://medium.com/@nxenon/some-tips-to-finding-idors-more-easily-and-fixing-them-2c9d0c58bb4a

---

## IDOR hunting: route patterns, injected ids, parameter swaps and method/content-type tricks

Start from object scope: public objects (product, review) are fine to read, private ones (`/api/users/<id>/creditcard/details`, `/api/users/<id>/mailingaddress/details`) are where high-impact IDORs live - and test create/update/delete on public objects too (can you PUT a price?). Find patterns in route naming: from `/api/albums/<album_id>/photos/<photo_id>` guess sibling routes (`/api/posts/<id>/comment/`, `/api/users/<id>/details/`) and old/new API versions (`/service/v1/` vs `/v2/` - v2 is often still reachable and unfinished). Add ids to requests that never had them (`/api/MyPictureList` -> `?user_id=<other>`), and supply an id when creating an object to try to assign it. Try replacing parameter names with ones seen elsewhere (`album_id` -> `account_id`), and use Paramalyzer to remember parameters. Supply the same parameter twice for HTTP parameter pollution (`?id=&id=<admin>`). Change the HTTP method (POST->PUT, GET->POST/PUT/DELETE) because access control is often enforced per-method. Change the content type (XML->JSON, `text/xml`, `text/x-json`) because enforcement differs per parser. Watch payment flows that send a stored card id instead of card data (swap the id), chat/invite actions (add yourself by changing a value), all CRUD/copy/move/delete operations, and try changing the requested file extension to bypass the check.

> Source: https://medium.com/@iam310335/finding-more-idors-tips-and-tricks-100-day-b08ff2a389af

---

## Resend-verification endpoint that takes account_id enumerates phone numbers and SMS-bombs other users

On an SMS-based reset flow, the "resend code" request carried `{"account_id":123456,"csrf_token":"..."}` and the response returned `{"success":true,"phone_number":"+62819xxxxxxx8"}`. The UI limits resends to 3, but changing `account_id` sent the SMS to another user and disclosed their phone number in the response. Enumerate `account_id` to harvest every registered number and to burn the target's SMS budget; report the IDOR and the missing per-account authorization on the resend handler.

> Source: https://revan-ar.medium.com/idor-on-resend-sms-verification-73a6075b1762

---

## Dork .aspx endpoints with base64 blobs, decode them, and swap the identifier ($2,000, P0)

The Google dork `site:*.example.com inurl:.aspx` surfaced `https://buy.example.com/protect/landing.aspx?<base64>`. Decoding the blob gave the user's mobile number - the value the page used to identify the account - and swapping in another user's number returned their data. Two habits pay off: (a) dork for legacy extensions (`.aspx`, `.jsp`, `.php`) on in-scope hosts, because old pages often carry raw identifiers in the query; (b) decode every base64-looking parameter, then test whether the decoded value drives an authorization decision. Reported as P0 and paid $2,000.

> Source: https://medium.com/@omdubey170/idor-a-highest-bounty-6dae1bb10b66

---

## Forgotten /opt-out/ page on a legacy subdomain: swapping profile_id opted out any user, including reset emails

Follow the ugly endpoints in the Burp sitemap. A lone `/opt-out/` on the main site redirected to an old subdomain (`link.target.com/manage/optout/`) that asked only for an email address; after submitting, the URL carried `?profile_id=<hex>`. Changing one hex digit displayed another user's email address, and the "Opt Back In / Do Not Email" buttons let the attacker flip that user's mail preferences. Opting a victim out suppresses password-reset and transactional mail - an account-lockout/DoS primitive - and the hex IDs enumerate the user base. Report the IDOR, the email disclosure and the mail-suppression impact.

> Source: https://medium.com/@atomiczsec/one-bug-at-a-time-my-first-paid-bug-1-000-idor-4b89b63b2b4b

---

## Harvest user IDs from the public store API, then hit the unauthenticated getAppCreator endpoint

Two applications shared an identity space. The public store (`store.example.com`) returned the uploader's 24-character hex userID in the app-details API response, so every app listing yielded an ID. The builder backend (`backend.example.com/auth/getAppCreator/{userID}`) then returned username, bcrypt password hash, phone and email - and did so in a private window with no session at all. The pattern: an ID-disclosing public endpoint plus an unauthenticated internal endpoint that trusts the ID. Collect IDs from listings, reviews, share links and public profiles, then replay each internal-looking API with an anonymous client.

> Source: https://sahildari.medium.com/finding-a-unique-kind-of-idor-df22374605f6

---

## Missing versionTag? Read it from the other unauthenticated endpoint before replaying the edit

LinkedIn's unpin-post request took the company ID in the URL plus a `versionTag` body parameter, and sending a wrong tag returned a distinct error rather than an authorization failure. The tag for any company came from a separate readable endpoint: `GET /voyager/api/voyagerOrganizationDashCompanies/<company-id>?decorationId=com.linkedin.voyager.dash.deco.organization.AdminCompany-67`. With company IDs sequential, every company's pinned posts could be unpinned - triaged LOW but valid. When a write endpoint demands an ETag/version/CSRF-like value, hunt for the GET that discloses it for the target object; that value is not an authorization control.

> Source: https://medium.com/@omarahmed_13016/idor-unpin-posts-for-fun-18f628eaef24

---

## The uploaded document was served under its enrolment id - change the id and you get other applicants' Aadhaar, bank and school records

After registering on a government portal, the "view uploaded file" link looked like `https://abc.gov.in/uploads/document/enrolment_id_1234`. Decrementing the number to `enrolment_id_1233` served another applicant's file - Aadhaar card, bank passbook, educational documents, photographs and contact numbers, for a service with roughly 2.8 million registered citizens. The report was validated by the government. The rule: any object stored under a predictable, user-supplied identifier must be authorized on read; and when you register on such a portal, always try the neighbouring identifier - it is the fastest proof of impact you can get.

> Source: https://mrcarlo.medium.com/how-i-saved-2-8-million-pii-of-indian-citizens-from-hackers-ecb571ff83e7

---

## The user id travelled in a custom header, not in the URL

The API did not use cookies and there was no id in the path - only `Authorization: Bearer XXTXXXXOXXXXXKXXXXXEXXXXXXNXX`, which looked like it carried the identity. Removing the header entirely still returned the user's own data, which is what made the tester look at the rest of the request: a custom header (`DomName: ABC-AB012`) held the user id, in a guessable `AAA-AA000` shape. Swapping it for a second account's value returned that account's e-mail, name and UUID. Whenever an endpoint answers without its usual token, the identity is coming from somewhere else - check every header, and treat an identifier in a header exactly like an identifier in the URL.

> Source: https://medium.com/@hbenja47/my-first-idor-hiding-in-the-header-request-8a03dddc23b5

---

## The file-sharing link carried both the item id and the owner id

A file-sharing feature exposed two parameters, `itemid` and `itemownerid`, both long random numbers, which normally makes the endpoint safe to brute force. A second account showed the values differ per user, so the tester swapped the first account's pair for the second account's and the endpoint answered with the other user's private file - and a share link for it. The lesson: two ids are not two barriers when both come from the request. Always cross-check the pair (does the owner id match the session?) and never let the owner id be a request parameter at all.

> Source: https://hamzadzworm.medium.com/idor-that-allowed-me-to-get-access-to-sensitive-users-files-and-share-them-f7da741e9f63

---

## A spreadsheet of every operation and every object is how you find the one endpoint that forgot the check

The application had strong access control everywhere, except in one corner: the scratchpad feature that lets a user keep reusable objects (text blocks, charts, images) for later reuse in reports. The tester kept a spreadsheet listing every request method and the objects each one referenced, and that map is what showed which object was not validated - the "add to scratchpad" call accepted another user's object id. The method is worth copying: for an application with a large API, enumerate operations and their object references in a table, then replay each one with a second account's ids. The odd one out is almost always the feature nobody looks at twice.

> Source: https://medium.com/@duncanochieng682/a-story-of-an-idor-bug-i-found-on-a-saas-application-28fa65907bfd

---

## EXPIRED JWTs in archived reset URLs are identifier oracles - authentication-dead, payload-alive

When escalating a single-object IDOR to mass impact, harvest archived URLs (waybackurls/gau over the target domain) and look for indexed reset-password / confirmation URLs carrying JWT tokens: the tokens are EXPIRED and useless for authentication, but their PAYLOADS still decode (Burp Decoder) to live user identifiers (externalCustomerId, user ids). Feed those harvested ids into the IDOR endpoint (here /credit_cards/v1/ keyed on the external_customer_id exposed in the cam= cookie) to prove org-wide scale - 100s of full card numbers, expiry dates, default-card status. An expired token proves nothing about auth, but everything about identity: treat every archived token as an id list.

> Source: https://medium.com/@XCriminal/how-i-chained-recon-and-idor-to-access-100s-of-credit-cards-0ca50eb82a74

---

## Staging-to-production cross-routing - per-endpoint proxy misroutes map your staging user-ID to a production account

A Fortune-500 finance company's in-scope sister site exposed a staging subdomain. On staging, the profile-settings view displayed SOMEONE ELSE'S (production) email, while password-reset requests correctly stayed in staging - not ATO, but a per-ENDPOINT routing split. Tech stack: Kubernetes + Nginx + Envoy sidecars. Root-cause theory: CI/CD pipelines redeploy staging on every production merge and update the Envoy sidecar routing profiles with simple string replacement - one endpoint's route kept pointing at the PRODUCTION cluster, so a staging user-ID (sequential: 50612, 50613...) resolved to a production user's record: register accounts on staging, scrape the mapped production PII at scale. Supporting morsels: (1) JWT claim analysis - decode the token and determine WHICH claim the server actually keys on: changing the account email left the JWT carrying the stale email while the immutable id claim stayed authoritative (confirmed by registering accounts and watching the sequential ids increment); (2) staging and prod used DIFFERENT JWT signing keys (the classic bad-twin JWT replay failed) - cross-environment bugs can live in routing rather than token reuse; (3) recon: a reverse proxy silently DROPPED User-Agent-less packets, making a subdomain look unreachable in httpx while browsers and dorking reached it fine - always probe with a User-Agent header; (4) dead names in subfinder/cert output (github.<target>.com, github-staging.) reveal self-hosted Git + CI/CD, which explains how staging gets misprovisioned. Battery: on any staging environment in scope, register your own account, then diff EVERY endpoint's data boundary - read profile, trigger reset, list resources - and watch for responses belonging to a DIFFERENT account than the one you acted on; per-endpoint routing splits only surface when each operation's subject is cross-checked. (Note: the article's title mentions verb tampering/XSS, but the published part 1 covers the cross-routing IDOR above.)

> Source: https://medium.com/@alimuhammadsecured/part-1-of-abusing-envoy-kubernetes-staging-servers-verb-tampering-to-achieve-xss-idors-and-8f4620c035b2

---

## The public encrypt endpoint as an access-key factory - encrypt any sequential policy ID into the ciphertext that IS the access token, then the returned PDF leaks the purchase date that logs into the management portal

Insurance policy portal (bxmbn series). THE SETUP: policy documents are gated by an encrypted identifier - GET /api/certificates/policies/{encrypted_string} returns the policy PDF (names, DOB, addresses, coverage dates) - and the plaintext policy IDs are SEQUENTIAL (EUSP2386411060, ...1061, ...). THE ORACLE: the same API exposes /api/claims/encrypt?text=<POLICY_ID> - a PUBLIC encryption endpoint that returns the encrypted form of ANY value you hand it. Encrypt the victim's (guessable, sequential) policy ID, paste the ciphertext into the document endpoint, read their policy: 'locking a safe with a key printed on the outside.' Encryption was the ONLY access control - the ciphertext is a capability token with no binding to any requester. THE ESCALATION: the policy PDF itself leaks the PURCHASE DATE, and the management portal's alternate login option is policy number + purchase date - so the read-only IDOR chains into FULL policy/account takeover on a second system. THE PATTERN (three questions whenever a ciphertext/hashed-ID/nonce gates object access): (1) is there an ENDPOINT that encrypts/hashes arbitrary attacker-supplied values (an oracle - also check password-reset reveal-my-token shapes, export/share link generators, and debug endpoints)? (2) is the PLAINTEXT identifier predictable (sequential, timestamp-derived, enumerable)? (3) is the ciphertext BOUND to the requester (session mix-in, expiry, audience)? It never is in this family - encryption obscures the identifier but the capability is unscoped. Test: encrypt YOUR OWN object's ID first to learn the format, then feed a neighboring ID.

> Source: https://bxmbn.medium.com/lets-talk-about-encryption-and-idors-yes-idor-s-again-bxmbn-911bfb7a2de3
