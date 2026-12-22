# IDOR — Techniques

105 step-by-step write-ups.

## How Peloton Confused Authentication with Authorization

**Target:** Peloton (api.onepeloton.co.uk / api.onepeloton.com); original find by Jan Masters, Pen Test Partners

1. Sent an unauthenticated request to https://api.onepeloton.co.uk/stats/workouts/details with no cookie or token; the server returned full workout statistics, user ID and personal details.
2. Hit the user search endpoint api.onepeloton.com/api/user/search/ unauthenticated with an arbitrary query string; it returned profile data for any user, including users who had set their profile to private.
3. Found a third unauthenticated GraphQL endpoint returning the same user objects through a different query path.
4. Reported in January 2021 with a 90-day window; Peloton's first fix only added a requirement to be logged in, leaving the object-level check absent.
5. Re-tested the same endpoints from a free self-registered Peloton account: any customer could still request another customer's record (age, city, weight, workout history) by the same object identifier.
6. Escalated through a TechCrunch journalist after the 90-day window expired; Peloton shipped the real authorization fix within a day.
Root cause: the API checked that a request carried a valid identity but never checked whether that identity was allowed to read the requested user object.

> Source: https://medium.com/@l4zz3rj0d/how-peloton-confused-authentication-with-authorization-714b8b70116e

---

## How One AI Feature Exposed Data from Multiple Restricted Functions

**Target:** RandomService.com (anonymised e-commerce services SaaS; Support Agent role)

1. Logged in as a Support Agent, a role restricted from Marketing campaigns, the Flows section and the internal AI Agent features including Artifacts.
2. Sent GET api/artifacts and received the list of artifacts with their IDs, including artifacts created by the admin.
3. Took an ID from that response and sent GET api/artifacts/ID, which returned the full artifact contents (financial activity summaries, marketing campaign summaries) the role was not entitled to.
4. Mapped the feature dependencies and confirmed the artifact body aggregated data pulled from the restricted Marketing and Flows functions, so the read reached data from all three blocked features.
Root cause: the artifacts list and detail endpoints returned data to the restricted role without checking the caller's entitlement to the feature.

> Source: https://medium.com/@hs942422/how-one-ai-feature-exposed-data-from-multiple-restricted-functions-e2d13dd0e4cd

---

## The Shipment You Shouldn't Be Able to Touch

**Target:** Solidus (open-source e-commerce platform, GHSA-m8v9-2qv9-xrpj)

**Severity/Bounty:** Moderate, CVSS 5.1

1. Reviewed the Solidus API shipment controllers and spotted that transfer_to_shipment called authorize! on the source shipment but loaded the target with a plain Spree::Shipment.find_by!(number: params[:target_shipment_number]).
2. As a user restricted with can :manage, Spree::Shipment, stock_location_id: user.stock_locations.pluck(:id) (East warehouse only), sent PUT /api/shipments/WEST-B and got 401 Unauthorized, confirming the baseline control.
3. Sent POST /transfer_to_shipment with source EAST-A (manageable) and target WEST-B (not manageable) and received 202 Success.
4. Confirmed the state change: order A's line item was moved into order B's shipment with no matching line item on order B, mixing two different orders' records.
5. Reported it privately to the Solidus maintainers, who patched by scoping the lookup to @original_shipment.order.shipments.find_by! and adding authorize! :update on the target (4.6.5, 4.7.3, 4.8.1).

Root cause: the endpoint authorized only the first shipment ID it received and looked up the second one without any permission or same-order check.

> Source: https://medium.com/@ohyunwoods663/the-shipment-you-shouldnt-be-able-to-touch-525fbc4b7277

---

## GraphQL IDOR: How a Missing Org Check Let Me Edit Another Tenant’s Permissions

**Target:** Unnamed multi-tenant SaaS application (GraphQL API)

**Severity/Bounty:** HIGH, $$$

1. Mapped the multi-tenant permission mutation revokeScope(input: ScopeChangeInput!), which takes a userId and a scopeName and carries no org identifier in the request.
2. Control test on the caller's own account: revokeScope(userId: <own id>, scopeName: "organization:automation:ui:write") returned {"errors":[{"message":"not authorized"}]}, showing a check exists somewhere.
3. Created a second throwaway free-tier account in a completely different org and recorded its userId.
4. Sent revokeScope(userId: <other org's user id>, scopeName: "organization:users:read") with the attacker idToken; the API returned HTTP 200 and the live record with the scope removed.
5. Looped revokeScope and grantScope over organization:users:read, organization:users:write and organization:reports:read against the victim userId via POST /graphql with 2s spacing; every call returned HTTP 200.
6. Confirmed persistence with a follow-up read: the revoked scope was echoed back and a second removal stacked on top, while sibling grantRole/revokeRole mutations were correctly denied in both directions.
Root cause: The revokeScope resolver only ran its org-ownership check when the target user belonged to the caller's own organization, leaving cross-tenant writes unguarded.

> Source: https://medium.com/@Mohamed3adel/graphql-idor-how-a-missing-org-check-let-me-edit-another-tenants-permissions-55c8488a232f

---

## My Bug Bounty Comeback: Two Findings, Two Lessons Learned

**Target:** Undisclosed E-Commerce Store (Bugcrowd VDP)

**Severity/Bounty:** P4 (Duplicate)

1. Created two test accounts (User 1 and User 2) and added items to each user's shopping basket to capture the unique basket identifiers.
2. While authenticated as User 2, replaced User 2's basket ID with User 1's basket ID in item addition, update, and deletion requests.
3. Sent the modified requests and received 200 OK responses from the server.
4. Logged back into User 1's account and verified that items were added, modified, and deleted from User 1's basket by User 2 without authorization.
Root cause: The e-commerce basket API endpoints performed actions using client-supplied basket identifiers without validating that the authenticated session owned the target basket.

> Source: https://doordiefordream.medium.com/my-bug-bounty-comeback-two-findings-two-lessons-learned-bcf4f7f6ae39

---

## Broken Access Control in a Study Platform’s Class Materials API

**Target:** Online Study Platform (The Platform)

1. Enrolled two test accounts (Teacher and Student) into the same virtual classroom where member set management was enabled.
2. As the Teacher, uploaded class study sets and captured the unique material ID.
3. As the Student, sent a DELETE request targeting the teacher's material ID: DELETE /api/classes/{classId}/materials/{materialId}.
4. Received HTTP 200 OK and confirmed that the teacher-curated study material was deleted from the classroom by the student account.
Root cause: The material deletion API endpoint verified that the caller was a member of the class but failed to verify object ownership or teacher role permissions for the specific material ID.

> Source: https://medium.com/@yasser0hamoda1/broken-access-control-in-a-study-platforms-class-materials-api-when-delete-my-own-stuff-became-d-89160bd2c583

---

## IDOR + RBAC Vulnerability: Finding the Attack Scenario That Earned Me

**Target:** Undisclosed Web Platform (HackerOne)

**Severity/Bounty:** Medium /

1. Authenticated as a user with the read-only 'Viewer' role and sent a GET request to enumerate object identifiers: GET /example/v1/Example/ID.
2. Identified an administrative deletion endpoint: DELETE /example/v1/example/example/{example_id}.
3. Sent the DELETE request with target object IDs using the Viewer session token, successfully deleting administrative resources.
Root cause: Missing role-based authorization checks on administrative DELETE API endpoints combined with unauthenticated or low-privilege ID enumeration.

> Source: https://medium.com/@Muhammad_Wageh/idor-rbac-vulnerability-finding-the-attack-scenario-that-earned-me-100-b4bcb20c3223

---

## Insecure Direct Object Reference (IDOR) — Unauthorized Product Price Modification

**Target:** Global Buy-and-Sell Marketplace

1. Browsed the public marketplace and collected the target product ID from the product details response.
2. Intercepted a legitimate product update request using an older mitmproxy instance to bypass anti-proxy controls.
3. Replaced the product id parameter with the victim seller's product ID and modified the price field.
4. Sent the request; the server processed the modification with HTTP 200 OK and updated the victim's listing price on the live marketplace.
Root cause: The product update endpoint accepted user-supplied product identifiers without verifying that the authenticated session owned the listing.

> Source: https://medium.com/@mo.muwafak2001/insecure-direct-object-reference-idor-unauthorized-product-price-modification-4a4b3da74aad

---

## IDOR in a Third-Party AI Chat Widget: Sensitive Data Exposure

**Target:** Third-Party AI Chat Widget (Embedded on Web Platform)

1. Intercepted the backend API request triggered by the AI chat widget during profile updates: POST /backend/widget/contact/upsert.
2. Stripped extraneous fields from the request body and replaced the email field with a victim user's email address.
3. Sent the upsert request to the chat widget backend.
4. The API returned the victim's contact record containing full name, phone number, role, userToken, and organizationToken without authentication.
Root cause: The AI chat widget's contact endpoint keyed object retrieval solely on the supplied email string without enforcing session ownership or access tokens.

> Source: https://infosecwriteups.com/idor-in-a-third-party-ai-chat-widget-sensitive-data-exposure-49bd64c01f3c

---

## Critical BAC: IDOR + Weak Appointment Code Enables Unauthorized Appointment Cancellation

**Target:** Public-facing pre-complaint system (police/government portal, undisclosed)

**Severity/Bounty:** Critical (CVSS 9.8) — marked duplicate

1. Identify appointment-management API: GET/DELETE /api/.../appointments/{code}
2. Observe that only a 6-character appointment code (prefix "CG" + 4 variable alphanumeric chars = 1,679,616 combinations) gates all actions — no session or ownership check.
3. With any valid code, retrieve full PII (name, phone, email, address, DoB) of the appointment owner.
4. Use the same code to cancel or modify the victim's appointment without any authentication.
5. Enumerate codes via brute-force (no rate limiting present); "CG" prefix reduces keyspace significantly.
Root cause: Appointment code used as sole authorization mechanism with no server-side ownership binding, predictable prefix reducing entropy, and no rate limiting enabling enumeration.

> Source: https://kjulius.medium.com/critical-bac-idor-weak-appointment-code-enables-unauthorized-appointment-cancellation-5e145ced50ca

---

## How a Simple IDOR Earned $5,000 on Reddit

**Target:** Reddit (HackerOne report #1661113, researcher: criptex)

**Severity/Bounty:** $5,000

1. Identify the custom profile links feature where users can add social media links to their profiles.
2. When editing a custom link, intercept the GraphQL request — it contains the link's own ID.
3. Use the GET profile endpoint to retrieve another user's link IDs by supplying their username.
4. Replace the link ID in the edit request with a victim's link ID — server does not verify ownership.
5. Victim's profile link is now changed to attacker-controlled URL with zero victim interaction required.
Root cause: Server accepted link IDs from client-controlled input without verifying the link belonged to the authenticated user; IDs were also leaked via the public profile lookup endpoint.

> Source: https://meetcyber.net/how-a-simple-idor-earned-5-000-on-reddit-8d1b15857b2b

---

## It Returned 404… But the Data Was Still There

**Target:** Undisclosed website (responsible disclosure, no bug bounty program)

1. During recon, collect endpoints with waybackurl and katana — filter results for "admin" in the URL.
2. Load an admin-related page — it returns 404 visually, but notice a table flickers for less than a second.
3. Open Burp Suite, intercept the background requests — the API call /api/get-users returns all employee data in the response body despite the 404 status on the page.
4. The application checks authorization and returns 404 as the HTTP status, but still sends the full data payload in the body.
Root cause: Authorization check returned a 404 HTTP status code on failure, but the response body still contained the protected employee data; the server confused "not found" with "not authorized" and didn't strip the data from the error response.

> Source: https://medium.com/@hamdyosama2995/it-returned-404-but-the-data-was-still-there-c151d5c0ce58

---

## Unauthenticated IDOR in Marketing Consent Management — From Enumerable IDs to Unauthorized Preference Changes

**Target:** Undisclosed company (bug bounty)

1. Identify GET /preferences/get and POST /preferences/update endpoints that accept listId + recipientId — both operate without authentication (legitimate for unsubscribe links).
2. Issue a GET request: curl 'https://example.com/preferences/get?listId=100&recipientId=123456' — confirm it returns subscription state without any session or token.
3. Test whether recipientId is predictable: enumerate sequential values or increment the ID — confirm different recipients' states are returned.
4. Issue a POST to /preferences/update with a different user's listId + recipientId — modify their marketing consent status.
5. The authorization mechanism is purely "knowledge of the ID" — no HMAC, no signed token, no capability URL.
Root cause: Unauthenticated unsubscribe endpoints used the combination of listId + recipientId as authorization; since those IDs were enumerable/predictable, any party who knows them could read or modify any recipient's marketing preferences without possession of an unguessable token.

> Source: https://medium.com/@redhunter01/unauthenticated-idor-in-marketing-consent-management-from-enumerable-ids-to-unauthorized-f1ef66dda8ce

---

## How I Found an IDOR Bug That Exposed Other Users' Account Information

**Target:** Undisclosed application (authorized bug bounty context)

1. Create an account and navigate to the profile functionality — intercept traffic in Burp Suite.
2. Identify the endpoint: GET /api/user_info/{user_id} with a numeric user_id in the URL path.
3. Capture the request for your own account; note the numeric user_id in the response.
4. Modify the user_id to another numeric value — server returns HTTP/2 200 OK with account information for the other user.
5. Iterate through other IDs to confirm broader exposure of account information.
Root cause: Server returned account data based solely on the client-supplied numeric user_id without verifying that the authenticated session was authorized to access that specific object; no ownership check between the session identity and the requested user_id.

> Source: https://samadhanshimple.medium.com/how-i-found-an-idor-bug-that-exposed-other-users-account-information-by-samadhan-shimple-dbea18d00ccd

---

## IDOR Trick Leads to Damage Across the Entire Business

**Target:** Undisclosed books/reviews platform (bug bounty)

1. Target's web frontend shows reviews but has no "write review" feature — reviews are mobile-only.
2. Download the mobile app, write a review, intercept the outgoing request — response contains the review_id.
3. The web API has a separate delete-review endpoint that accepts a review_id; normal web usage never sees other users' review_ids.
4. Log into the web as a different user (User A), send DELETE with User B's review_id to the web endpoint — HTTP/2 204 No Content confirms deletion.
5. The booking record confirms the review was actually deleted — not just a cosmetic response.
Root cause: Two separate endpoints for review deletion: one correctly validated ownership, the other (on the web API) only checked that the caller was authenticated, not that the review_id belonged to them; mobile app exposed the review_id that the web frontend never surfaced, creating a cross-client IDOR exploit path.

> Source: https://medium.com/@mahmoudfarag.rm4/idor-trick-leads-to-damage-across-the-entire-business-3ef86b1507aa

---

## How Changing One customer_id Exposed Other Users' Pet Recommendations and Earned a $1,000 Bounty

**Target:** Undisclosed online retailer (bug bounty — $1,000)

**Severity/Bounty:** $1,000

1. Sign in and capture the recommendation API request in Burp Suite: GET /[REDACTED]?category_id=X&user_id=Y&customer_id=<MY_ID>
2. Send to Repeater, change customer_id to a nearby value — server returns HTTP 200 with a different customer's pet-product recommendations.
3. Inspect the response for a tracking_id field — the format suggests Base64 encoding.
4. Base64-decode the tracking_id: reveals internal SQL query templates including table names and column names used by the recommendation engine.
5. Report both: the IDOR (cross-customer recommendation exposure) and the SQL query/schema disclosure in the tracking_id.
Root cause: Server trusted the customer_id from the URL without verifying it matched the authenticated session; the tracking_id field serialized internal SQL filter objects encoded in Base64 (not encrypted), leaking database schema information to any authenticated user.

> Source: https://medium.com/@papjm/how-changing-one-customer-id-exposed-other-users-pet-recommendations-and-earned-me-a-1-000-bounty-82c0179e62aa

---

## The Bug Bounty Report That Got Closed as Informative — And How I Fixed It

**Target:** Fleet management SaaS (in-scope bug bounty)

**Severity/Bounty:** Informative → reopened after methodology fix

1. Identify /api/v2/vehicle/{id} endpoint — your own vehicle is ID 1021; fuzz 1022.
2. GET /api/v2/vehicle/1022 with your token returns: {"id":1022,"vin":"...","owner_email":"b@test.local","last_known_location":{"lat":...,"lng":...},"fuel_level":0.82} — another user's car with live GPS location.
3. [Common mistake: report immediately] — triager closed as "informative" because: test data not ruled out, two-account proof missing.
4. [Fix] Create two clean accounts A (attacker) and B (victim) in separate browser profiles; use each to create a vehicle object (POST /api/v2/vehicle) — record returned IDs.
5. As A, access B's vehicle ID: GET /api/v2/vehicle/<B_ID> — show differential in owner_email, vin, location proving cross-account exposure.
Root cause: /api/v2/vehicle/{id} endpoint checked the caller was authenticated but not that the vehicle belonged to the caller; numeric IDs were sequential and easily guessable; live GPS + PII (email, VIN) exposed.

> Source: https://medium.com/@neonmaxima/the-bug-bounty-report-that-got-closed-as-informative-and-how-i-fixed-it-769654ef6d0c

---

## BOLA in the Wild — Reading Another User's Full Profile by Changing One UUID

**Target:** Undisclosed application (bug bounty — CVSS 6.5 Medium)

**Severity/Bounty:** Medium (CVSS 6.5)

1. Create two separate test accounts (Account A and Account B) in different browser sessions.
2. As Account A, navigate to your own profile — intercept the API request: GET /api/users/<USER_A_UUID>/profile → returns Account A's full profile including role field.
3. Replace USER_A_UUID with USER_B_UUID in the request using Account A's session token.
4. Server returns HTTP 200 with Account B's full profile data including role, personal details, and other fields.
5. The role field specifically escalates severity — knowing another user's role enables targeted privilege escalation attempts.
Root cause: Profile endpoint checked that the caller was authenticated but not that the UUID in the path belonged to the authenticated user; UUIDs are not secret — they appear in referral links, shareable profiles, and other non-sensitive contexts.

> Source: https://medium.com/@neel.chauhan09/bola-in-the-wild-reading-another-users-full-profile-by-changing-one-uuid-e05ee078aa0e

---

## Insecure Direct Object Reference

**Target:** N/A (reference: personal security KB)

1. Map all endpoints that reference object IDs (numeric, GUID, hash)
2. Create two accounts and compare requests — use Burp Comparer
3. Try changing ID of account A to ID of account B
4. Try POST/PATCH/DELETE methods — not just GET
5. Try parameter pollution: id=1&id=2
6. Try wrapping ID in array: {id: [1, 2]} or JSON object
7. Try older API versions: /v3/ → /v1/
8. Try adding .json, .xml extension to ID
9. Try changing HTTP method: POST → GET
10. If 403/401 — still try, sometimes action is performed anyway
11. Look for blind IDORs: export files, emails, notifications
12. Chain IDOR with XSS for Account Takeover

Root cause: N/A (reference technique, no target context)

---

## Insecure Direct Object Reference — Bypass 403

**Target:** N/A (reference: personal security KB)

1. Add %20, %09, %0b, %0c, %1c, %1d, %1e, / to path
2. Try X-Original-URL header
3. Try 50-100 different IDs with Intruder
4. Check Referer header bypass
5. Try GUID enumeration via Google Dorks, Wayback, Burp history

Root cause: N/A (reference technique, no target context)

---

## Methodology — IDOR Tips

**Target:** N/A (reference: personal KB)

1. Change the HTTP request: `POST → PUT`
2. Change the content type: `XML → JSON`
3. Transform numerical values to arrays: `{"id":19} → {"id":[19]}`
4. Use Parameter Pollution: `user_id=hacker_id&user_id=victim_id`

Root cause: N/A (reference technique, no target context)

---

## 4. Mitigations & Best Practices

**Target:** N/A (reference: personal KB)

1. *Enforce object-level authorization** on every request (`user_id == session.user`).
2. Prefer **indirect, unguessable identifiers** (UUIDv4, ULID) instead of auto-increment IDs.
3. Perform authorization **server-side**, never rely on hidden form fields or UI controls.
4. Implement **RBAC / ABAC** checks in a central middleware.
5. Add **rate-limiting & logging** to detect enumeration of IDs.
6. Security test every new endpoint (unit, integration, and DAST).

Root cause: N/A (reference technique, no target context)

---

## IDOR in a Public VDP API Exposing 100,000 Users' Personal Data

**Target:** Public VDP (redacted)

1. Register and request your own user data through the API; inspect the response and the request.
2. Note the user ID in the API call.
3. Change the ID to another value and resend.
4. The API returns the other user's details (username, email, phone); iterating IDs exposes ~100,000 users.
Root cause: The API authenticated requests but never checked that the requested user ID belonged to the caller.

> Source: https://medium.com/@360Security/exposing-100-000-user-data-massive-api-bug-exposing-037b56cfe98d

---

## IDOR on User-Uploaded Photos in the Account Section

**Target:** multiple bug bounty programs

**Severity/Bounty:** Medium (as classified by programs)

1. Register and log in, then upload a photo in the account section.
2. Copy the URL of the uploaded image from the page/response.
3. Open that URL in a private window (no session) or as a second account.
4. If the image loads, the object is served without an authorization check; iterate predictable IDs/filenames to reach other users' photos.
5. Report the privacy impact (private user photos reachable by URL manipulation).
Root cause: Uploaded photos were served from predictable, unauthenticated URLs with no ownership check, so anyone with or guessing the URL could view other users' private images.

> Source: https://medium.com/@tinu7494/my-first-100-bounty-exploiting-idor-vulnerability-in-account-section-fc81d28dbed9

---

## IDOR on Facebook Liked Reels — One Request Returns Any User's Private Likes

**Target:** Facebook / Meta (bug bounty)

1. Open your own profile's "Liked Reels" view with Burp running and capture the fetch request.
2. Identify the user identifier in the request (the request that returns the liked-reels list).
3. Replace it with another user's identifier and send the request.
4. Observe that the full list of reels the victim liked is returned, although Facebook states "Liked reels are only visible to You".
5. Note the impact: behavioural/preference data for any user (election-influence scenario in the report).
Root cause: The liked-reels API accepted an arbitrary user identifier without checking that the requester owned the profile, exposing every user's private liked-reels list in a single request.

> Source: https://medium.com/@bazzounbassem/could-a-simple-idor-vulnerability-in-facebook-affects-the-outcome-of-us-elections-c17bc5e12e30

---

## IDOR in Shopping Baskets — Read, Add and Delete Items in Any User's Basket

**Target:** Bugcrowd private program (web store)

1. Add a product to your basket and capture the add/delete requests in Burp.
2. Note the `basketId` and `itemId` parameters.
3. Replace your `[basketId, itemId]` with the victim's values (harvested from a leaked/shareable basket link or by iterating IDs).
4. Confirm you can delete, add and disclose items in the victim's basket.
5. Automate the iteration to demonstrate the full impact across users.
Root cause: Basket operations keyed only on client-supplied basketId/itemId with no ownership check, so an attacker could read, add to, or delete items in any user's basket.

> Source: https://0xmatrix.medium.com/idor-exploit-gaining-unauthorized-control-over-users-shopping-baskets-122650091cf5

---

## IDOR on /deletePerson and /updatePerson — Delete Any User from an Admin Account

**Target:** administration panel (bug bounty)

1. Create users in the admin panel and inspect the user-management requests.
2. Find `POST /updatePerson` and `POST /deletePerson`, both JSON with a `user id` field.
3. Capture a delete request for a user you created, then replace the `id` with another user's id.
4. Confirm the arbitrary user is deleted (and repeat on `/updatePerson` to modify other users).
5. Note that the id in the request came from the attacker's admin account but was never checked against the target user.
Root cause: The `/deletePerson` and `/updatePerson` endpoints accepted any `user id` in the JSON body with no check that it belonged to the caller's tenant, letting an admin account delete or update arbitrary users.

> Source: https://anas0x1.medium.com/idor-vulnerability-allowed-the-deletion-of-any-user-from-an-administrator-account-da64e79ce1b0

---

## IDOR on Signed Agreement PDFs — Month/Year Pattern Brute Force Exposes PII

**Target:** private bug bounty program (tenant agreement portal)

1. In the app, download your own signed agreement; the URL is `https://useragreements.example.com/tenant/signedpdfs/020456760124` and works without authentication.
2. Note the trailing number: it decomposes into a sequential part plus `MMYY` (0124 = January 2024).
3. Brute-force the sequential part while keeping the month/year fixed: `ffuf -w wordlist -u https://useragreements.example.com/tenant/signedpdfs/FUZZ0224`.
4. Repeat across months (`FUZZ0324`, `FUZZ0424`, ...) — this returns other tenants' agreements containing SSNs, addresses, names and dates of birth.
5. Report the unauthenticated object store plus the predictable naming pattern.
Root cause: Signed agreement PDFs were served from a public object host with no authentication and a predictable `<sequence><MMYY>` filename, so the sequential part could be brute-forced to enumerate other tenants' PII.

> Source: https://infosecwriteups.com/how-a-unique-combination-opened-the-door-to-an-idor-f44a3efe51e8

---

## IDOR in a Local News App — /api/users/{id} Returns Any User's Profile

**Target:** local news mobile app

1. Proxy the app/website traffic through Burp.
2. Open a user profile and capture `GET https://example.com/api/users/12345`.
3. Change `12345` to another user id (e.g. `67890`) and send.
4. The response returns the other user's profile details — no authorization check.
5. Enumerate ids to demonstrate the scale of the exposure.
Root cause: The `/api/users/{id}` endpoint returned the profile for any id without verifying that the requester was authorized to view that user.

> Source: https://medium.com/@sulmanfarooq531/how-i-found-an-idor-vulnerability-in-a-local-news-app-and-what-you-can-learn-from-it-0b02a2ab91d5

---

## IDOR in International Shipping Tracking — 70M+ PII Records via AWB Enumeration

**Target:** billion-dollar international shipping company

1. Open the public shipment-tracking page and capture the request for an AWB (air waybill) number.
2. No authentication is required; AWB numbers are short and sequential, so brute-force/iterate the range and keep the valid hits.
3. Each hit returns the shipment's tracking details (names, addresses, phone numbers).
4. Inspect the HTML: it also embeds an MD5 hash of the customer's phone number.
5. Crack the unsalted MD5 against a phone-number keyspace/rainbow table to recover the phone number, completing the PII set (70M+ records reachable).
Root cause: The shipment-tracking endpoint required no authentication and used enumerable AWB identifiers, and the page exposed unsalted MD5 phone hashes that could be reversed offline.

> Source: https://medium.com/@susapr/unpacking-an-idor-based-exploit-in-international-shipping-70-million-pii-data-breach-8c29cf33347d

---

## Customer-Export fileID Increment Exposes Every Customer's PII ($4,000)

**Target:** HackerOne public program (app.com)

**Severity/Bounty:** $4,000

1. Enumerate subdomains (subfinder, findomain, assetfinder, merge with anew) and map the app.
2. Explore the admin functionality — find the "EXPORT YOUR CUSTOMERS" button.
3. Intercept the export request: `POST /FileGenerator/user/<userGuid>` with `{"UserID":"<guid>"}`; the response returns a `fileID`.
4. Fetch the export with `GET ...?fileID=<id>`; increment the fileID to read other tenants' exports.
5. The exports contain full name, email, zip code, phone number and address for every customer — report the IDOR.
Root cause: The export generator returned a sequential `fileID` and the download endpoint never verified that the file belonged to the requesting account, so incrementing the id exposed other customers' PII exports.

> Source: https://medium.com/@zack0x01_/how-i-found-a-critical-vulnerability-and-earned-4-000-in-bug-bounty-hunting-2ce4a1227fdc

---

## Million-dollar IDOR on a GraphQL gift-card API (PAN/CVV exposure and double redeem)

**Target:** Gift-card company (redacted)

**Severity/Bounty:** Not stated ('million dollar' impact)

1. Log in and inspect the GraphQL calls; `getUserStipends { myStipends { id ... } }` returns the user's gift cards with `id`, card number, CVV and expiry.
2. Run introspection (`{ __schema { queryType { fields { name } } } }` and the mutationType equivalent) - it is enabled and reveals the full schema.
3. Card `id`s are sequential; replay the query with neighbouring `id` values to pull other users' cards.
4. Bonus: replay the redemption mutation on the same card - it can be redeemed more than once.
Root cause: The GraphQL resolver authorizes on 'logged in' but not on object ownership, and the redemption mutation lacks idempotency and uniqueness enforcement.

> Source: https://monish-basaniwal.medium.com/the-million-dollar-hack-8163892bfe2f

---

## IDOR on the unsubscribe endpoint lets anyone unsubscribe any user

**Target:** Redacted media site

**Severity/Bounty:** Not stated (low)

1. Take the unsubscribe link from a received email: `https://target/unsubscribe?u=<uuid>&id=<userId>`.
2. `u` is a per-user token, but `id` is the numeric user ID and is the value actually used.
3. Obtain a victim's user ID from an API that leaks it on their public profile.
4. Change `id` to the victim's ID and send - the victim is unsubscribed from all notification email.
Root cause: The unsubscribe action keys on a user-supplied identifier without binding it to the signed token, so the token check is decorative.

> Source: https://sagarsajeev.medium.com/unsubscribe-any-users-e-mail-notifications-via-idor-2c2e05b79dac

---

## Sequential registration ID in a certificate download link exposed other users' certificates

**Target:** NCIIPC India government website

**Severity/Bounty:** Not stated (acknowledged)

1. Complete the membership registration form; the response returns a registration id and a certificate download hyperlink.
2. Copy the certificate link and open it in a new tab instead of clicking: `.../certificate?id=57494`.
3. Change the id to a neighbouring value (57494 -> 57943).
4. The server returns another member's certificate - the object is keyed only by a sequential id with no ownership check.
Root cause: The certificate download endpoint authorizes on a guessable sequential registration id without verifying that the object belongs to the requesting session.

> Source: https://medium.com/@gautamnangia/an-accidental-idor-story-that-got-me-1st-acknowledgment-from-nciipc-9aa97788b741

---

## PII leakage via sequential user IDs in the profile API

**Target:** Bug bounty program (redacted)

**Severity/Bounty:** Not stated

1. Register and open the User Profile section; capture the request that loads the profile - it takes the user `id`.
2. Send it to Repeater and replace the id with neighbouring values (13, 14, ...) since IDs are sequential.
3. The response returns the other users' profile details (email, phone, name) - every account on the platform is readable.
4. Confirm scope: try a few IDs and check whether the response differs from your own.
Root cause: The profile endpoint fetches records by auto-incrementing id and never checks that the record belongs to the authenticated user.

> Source: https://medium.com/@988mayank/pii-leakage-via-idor-19408a0d0844

---

## Two IDORs on a multi-tenant CMS: delete any customer's CMS (P3) then all users (P1)

**Target:** French bug bounty program (SaaS CMS)

**Severity/Bounty:** P3 then P1

1. Log in, capture every request, and note that the application identifies users with a numeric id in API calls.
2. Map the backend: the site lets customers create and manage a CMS, so replay the CMS-management requests with other customers' ids.
3. Deleting another customer's CMS succeeds (accepted as P3).
4. Apply the same id swap to the user-management endpoints: delete any user and read their PII (email, phone, name) from the responses - escalated to P1.
Root cause: Every API endpoint trusts the numeric id in the request body/path instead of deriving the tenant and user from the session, so cross-tenant delete and read are possible.

> Source: https://medium.com/@jedus0r/idor-insecure-direct-object-references-my-first-p1-in-bugbounty-fb01f50e25df

---

## Admission-number IDOR in a college fee portal leaked every student's records

**Target:** College student portal (third-party vendor)

**Severity/Bounty:** Not stated (severe)

1. Fuzz directories and walk every functionality; the fee-dues checker sends `Method`, `Admission number` and `br_id`.
2. Change the admission number from your own to a neighbouring one; the other student's fee-status page loads.
3. Send the same request to Repeater and change the admission number again - the JSON response leaks email, phone, address, and 10th/12th marks.
4. Enumerate the admission-number space to dump the whole student body.
Root cause: The fee-status API keys on a guessable admission number supplied by the client and never checks that the record belongs to the authenticated student.

> Source: https://infosecwriteups.com/how-i-hacked-my-colleges-student-portal-f51775d75a3d

---

## IDOR on the subscription-management page exposed customers' phone numbers (sid)

**Target:** French retail brand (redacted)

**Severity/Bounty:** Not stated

1. From a marketing email, open the manage-subscriptions link: `/fr-fr/news-desabonnement/?mail=client40gmail.com&sid=0254100216_82_&cid=...`.
2. Change only `sid` to another value (`0254100216_78_`); the page loads another customer's subscription details.
3. The page leaks the phone number and other personal data of that customer.
4. Script the `sid` range in bash to extract the data at scale.
Root cause: The subscription page authorizes on the `sid` parameter alone and does not bind it to the authenticated customer or to the emailed token.

> Source: https://medium.com/@m4rkus.p1/d%C3%A9couverte-dune-faille-idor-et-extraction-de-donn%C3%A9es-t%C3%A9l%C3%A9phoniques-29657cfe65ff

---

## IDOR in a GraphQL query leaked private photos of a million-dollar app

**Target:** Private bug bounty program (photo app)

**Severity/Bounty:** Not stated

1. Proxy the app; GraphQL requests are POSTs whose body holds the query, so install InQL or GraphQL Raider to make them readable.
2. Identify the query that returns a user's photos and note its arguments (`userId` / `id`).
3. Change the argument to another user's id - private photos come back.
4. Enumerate the id space and check what else the same resolver exposes (albums, profile data).
Root cause: The GraphQL resolver authorizes on a valid token but never checks that the requested object belongs to the caller.

> Source: https://rashahacks.medium.com/idor-in-graphql-query-leaking-private-photos-of-a-million-app-2c12c7e9dea7

---

## IDOR and broken access control in a student portal (diploma data)

**Target:** University student portal (Brazil, redacted)

**Severity/Bounty:** Not stated

1. Log in as a student and inspect the login/profile requests; the portal identifies the student with a numeric parameter.
2. Change the parameter to another student's value - their profile and digital diploma data load.
3. Walk the other student-only functions with the swapped identifier (grades, documents, registration data).
4. Enumerate the numeric range to gauge exposure.
Root cause: Endpoints key on a client-supplied student identifier and never verify that it matches the authenticated session.

> Source: https://medium.com/@Diegoeducacao404.../idor-controle-de-acesso-quebrado-94143e3ab8e2

---

## CVE-2022-33077: nopCommerce address IDOR via HTTP parameter pollution

**Target:** nopCommerce (customers' address book)

**Severity/Bounty:** Not stated (CVE assigned)

1. Register two customers (C1, C2) and add one address each (A1, A2); note both address ids.
2. Log in as C1 and capture the address-edit POST to `/customer/addressedit`.
3. Send `Address.Id=<A2_ID>` followed by `Address.Id=<A1_ID>` - the validation step checks the first (own) value while the update applies the second (victim) value, or vice versa.
4. The response confirms the victim's address was modified - cross-customer write.
Root cause: Duplicate `Address.Id` parameters are bound inconsistently: the ownership check and the persistence layer read different occurrences of the same parameter.

> Source: https://medium.com/@rohan_pagey/cve-2022-33077-idor-to-change-address-of-any-customer-via-parameter-pollution-in-nopcommerce-4-5-2fa4bc763cc6

---

## IDOR in the Tathva '22 fest API allowed editing any user's profile

**Target:** Tathva '22 (NIT Calicut) - api.tathva.org

**Severity/Bounty:** Not stated

1. Register for the fest and open the profile editor at `https://www.tathva.org/register?editprofile=true`.
2. Intercept the save: `OPTIONS/POST /api/users/15862` - the numeric id is yours.
3. Change the id to another participant's value and send the update - their profile is modified.
4. Enumerate ids to show the scale, and check GET on the same path for data disclosure.
Root cause: The API uses the user id from the URL as the object key and authenticates only the session, never checking that the id matches the caller.

> Source: https://infosecwriteups.com/hacked-tathva-22-biggest-techno-management-fest-in-south-india-6a95435c82e7

---

## Blind IDOR in Instagram leads let an attacker export other users' submissions

**Target:** Instagram (Meta)

**Severity/Bounty:** Not stated

1. Instagram business accounts can collect 'leads' through a form; each submission has a numeric id and can be exported to CSV via the mail icon.
2. The export request takes the submission id; note that real ids are 6+ digits.
3. Generate a list of candidate ids and replay the export for each - the CSV is emailed to you even when the id is not yours (blind IDOR: no data in the response, the leak happens out-of-band).
4. Collect the CSVs and read other accounts' lead data (names, emails, phone numbers).
Root cause: The export endpoint fetches the submission by client-supplied id without an ownership check, and delivers the result out-of-band so the leak is invisible in the response.

> Source: https://backup-nobugescapes.medium.com/blind-insecure-direct-object-reference-idor-leads-to-export-other-users-data-on-instagram-7df7efd963b7

---

## ETA portal: 12-digit document numbers brute-forced through an IDOR to download millions of files

**Target:** Indian government ETA portal

**Severity/Bounty:** Not stated (critical, acknowledged)

1. Submit the ETA status form (POST `/applicationStatusAction`) with a valid ETA number, passport number and captcha; it redirects to a second request that fetches the PDF.
2. The final request only needs `?fileno=<ETA number>` - the passport number and captcha are enforced only on the first hop.
3. The ETA number is a 12-digit numeric value, so it is guessable; brute-force `fileno` to enumerate other applicants' documents.
4. Roughly 200 PDFs downloaded before stopping; each contains passport/application data.
5. Report the direct-object reference; the fix must enforce authorisation on the download endpoint, not just the form.
Root cause: Authorisation is enforced on the form-submission step only, while the actual document fetch trusts a client-supplied sequential file number, making every applicant's PDF enumerable.

> Source: https://medium.com/@raghuram.4.5.0.2/how-i-fetched-millions-of-confidential-files-from-the-server-without-the-permission-of-concerned-2b383b303f3b

---

## IDOR in an unsubscribe link: base64 user id swapped to unsubscribe anyone ($200)

**Target:** Retail price-alert emails (emails.target.com)

**Severity/Bounty:** USD 200

1. Open a price-alert email and look at the unsubscribe URL: `https://emails.target.com/unsubscribe?data=eyJ1c2VyX2lkIjoi...In0%3D--<40-hex token>`.
2. Base64-decode the part before `--`; it is JSON: `{"user_id":"some user id","preference":"price_alerts","source":"email.retail.price_alert"}`.
3. Change `user_id` to another user's id, re-encode the JSON to base64url and rebuild the URL with the same trailing token.
4. Visit it - the victim is unsubscribed from their alerts; the token does not bind the payload to your account.
5. Report the IDOR ($200); the fix is to sign the whole payload (or use an opaque, server-side token).
Root cause: The unsubscribe payload is base64-encoded JSON with a detached signature that covers only the message, so the `user_id` inside is attacker-editable and the server trusts it.

> Source: https://medium.com/@shellyshubh/idor-on-unsubscribe-emails-to-200-bounty-ae16fb783b01

---

## AppSheet template endpoint IDOR wrote documents into other users' Google Drive (Google VRP)

**Target:** Google AppSheet (appsheet.com)

**Severity/Bounty:** Google VRP (amount not stated)

1. Create two accounts: attacker (B) and victim (C); both can use the template feature that sends a generated document to the user's Google Docs/Drive.
2. Capture the send request from B and from C and compare - the only difference is the account/document ID parameter.
3. Send B's request to Intruder and replace its ID with C's ID.
4. The response is a success, and the document appears in C's Drive - content is written into another user's account.
5. Enumerate the ID space to show scale (spam/abuse of any user's Drive), then report the missing ownership check.
Root cause: The document-generation endpoint takes the target account ID from the request and never verifies that it belongs to the caller, so any user's Drive can be written to.

> Source: https://caesarevan23.medium.com/google-vrp-acquisitions-insecure-direct-object-reference-2nd-2ece9b185ade

---

## Blank-field IDOR in a bank profile save exposed other customers' data (and card data)

**Target:** Bank website (redacted)

**Severity/Bounty:** Not stated (no reply)

1. Register an account (after bypassing the OTP flow) and open the profile editor with Burp intercepting.
2. Clear the last-name field, save, and intercept: the request carries `_id=<your id>` plus the profile fields.
3. Change `_id` to a neighbouring value and forward - the response/profile form is repopulated with the other customer's data.
4. Repeat with all fields blank so the response contains only the fetched record, making enumeration easy.
5. Other endpoints in the same area leaked additional data including card details; report the IDOR and the data classes exposed.
Root cause: The profile update endpoint looks the record up by the client-supplied `_id` and returns the stored values without verifying that the id belongs to the caller.

> Source: https://medium.com/@hf6452/a-story-of-a-strange-stored-idor-b6f2769bb6cb

---

## IDOR on a travel portal: 4-digit user ids brute-forced to dump pending trips

**Target:** Travel booking portal (app.target.com)

**Severity/Bounty:** Not stated

1. Book a trip and capture the status request: `POST` with a JSON body `{"user_id":"1654","status":"pending","TARGETAUTHKEY":8342}`.
2. Note the two weak points: `user_id` is a short sequential number and `TARGETAUTHKEY` is a small static value that does not change per user.
3. Send to Repeater, then Intruder with a numeric payload from 0000-9999 (step 1) on `user_id` only.
4. Sort results by response length: many ids return other users' pending trip data - user id, pickup and drop-off location, trip id and estimated total.
5. Report the IDOR plus the predictable auth key; the fix needs per-user authorisation, not a shared static key.
Root cause: The endpoint authorises with a shared static key and trusts a client-supplied sequential user id, so every user's trip records are enumerable.

> Source: https://medium.com/@anmolvishwakarma7466/idor-disclose-user-pending-trip-information-part-01-5e92202318c9

---

## HackerResume: three chained IDORs from a public resume link to the victim's ATS board

**Target:** HackerResume (hackerresume.io)

**Severity/Bounty:** Not stated (fixed in production within an hour)

1. The public resume URL is `https://<username>.hackerresume.io/<uuid>`; treat that uuid as a resume id.
2. Use your own account to call `PUT /api/user/<your_id>/resumes/<victim_uuid>` - the response leaks the victim's `uid` even though the write is rejected/ignored.
3. With the victim `uid`, call `POST /api/token` with body `{"uid":"<victim_uid>"}` to mint an Authorization header for the victim.
4. Use that token on the ATS board endpoints and brute-force the board number to read the victim's applications, statuses and signup email.
5. Chain all three (public uuid -> uid leak -> token mint -> board read) in one report; the fix was a two-line ownership check on resume id vs user id.
Root cause: Each endpoint trusts its own client-supplied identifier - the resume id on update, the uid on token minting, and the board number on read - with no check that they belong to the authenticated user.

> Source: https://medium.com/@swapmaurya20/3-step-idor-in-hackerresume-a365f2632996

---

## Predictable order ids leaked full customer PII from an order-editor URL (P2)

**Target:** Private program (redacted.com) - /order-editor/<domain>/<order_id>

**Severity/Bounty:** P2 severity (bounty not stated)

1. Use the store as a normal customer: place an order and open "my orders" -> "view order".
2. Read the URL: `https://redacted.com/order-editor/redacted.com/123456789#/` - the order id is a plain sequential number.
3. Place orders from a second account, compare ids and confirm the increment pattern.
4. Swap the id for another account's: `/order-editor/redacted.com/987654321#/` - the page renders their order summary.
5. Click "view order status" on that page: the request returns the victim's full PII (name, address, contact, order contents).
6. Automate the enumeration with Intruder: Sniper attack on the id with a Numbers payload, then open every 200-length response in the browser to confirm the leak.
Root cause: The order-editor route resolves the order purely from the client-supplied numeric id, with no check that the order belongs to the authenticated account, and the status sub-request repeats the same mistake.

> Source: https://sheshasai.medium.com/idor-pii-leakage-3ad0a4ef4638

---

## IDOR on the profile-update endpoint: change another user's password/email and take over the account

**Target:** Travel portal (app.redacted.com) - /index.php/UserPortal/Profile/userProfile

**Severity/Bounty:** Not stated

1. Create an account, capture every profile call, and find `POST /target-dev/index.php/UserPortal/Profile/userProfile` with body `{"first_name":"...","user_id":"418","TARGETAUTHKEY":8012}`.
2. The user id is a short sequential number and the auth key is a small static value shared across accounts (found by enumerating ids in the companion finding).
3. Change `user_id` to another user's id, keep your own session and the same static key, and send the request.
4. The update is applied to the other account - set a new `first_name`/email and, via the same object, the password, giving full account takeover.
5. Verify by logging in as the victim with the new credentials, then report the missing ownership check on `user_id` plus the static auth key.
Root cause: The profile-update endpoint trusts the `user_id` in the request body and authenticates it with a shared static key instead of binding the update to the session's own account.

> Source: https://medium.com/@anmolvishwakarma7466/idor-allows-updating-user-profiles-leading-to-full-account-takeover-part-02-aaa57bb33d88

---

## Facebook page-admin disclosure by hijacking the Instant Games session ids in Messenger

**Target:** Meta / Facebook - Messenger Instant Games + Creator Studio

**Severity/Bounty:** Not stated (medium impact privacy bug)

1. Understand the target surface: Facebook Messenger lets a user send a \"Play a Game\" message to a friend, which creates a game thread (`thread_id`) tied to the two participants.
2. Send a game invite to a second account of yours, intercept the request that starts the game (`POST` with `doc_id=...`, `contextSourceID`, `context_source_id`, `thread_id`).
3. Replace `contextSourceID`, `context_source_id` and `thread_id` with the **page id** of the target page and forward the request.
4. The page's admin uses the Creator Studio app to answer the page inbox; when they open the game message and play one round, a game session is created between the attacker and the *page*.
5. The round's score is delivered to the attacker's account, and the response carries the admin's personal account id - the page-to-admin binding is disclosed.
6. Report the id swap: the server accepted a page id in a field that should only accept a user conversation id, exposing the private admin identity behind the page.
Root cause: The Instant Games session endpoints accept a page id in the thread/context fields without checking that the caller is allowed to start a session with that page, and the resulting session leaks the admin's personal account id.

> Source: https://medium.com/@sudipshah_66336/disclosing-facebook-page-admins-by-playing-a-game-2b0f4ed082e4

---

## Chat IDOR plus a fixed-byte increment in messageId exposed every user's private chats ($900)

**Target:** Redacted SaaS - chat/messages API

**Severity/Bounty:** USD 900 (P1)

1. Read requests, not just responses: a `POST /get-messages` call carried `chatId` (a long unique value) and an `X-Csrf-Token` header.
2. Register a second account, grab its `chatId`, and replay the request with the victim's `chatId` - the response returns the other conversation (IDOR confirmed).
3. The problem is enumeration: `chatId` looked random. Hunt for a second identifier in the same app - here a `messageId` parameter, plus an endpoint that leaked `messageId` values for many users.
4. Compare the leaked ids with your own `chatId`: the relationship is a fixed-byte increment, so `chatId` is predictable from any known `messageId`.
5. Walk the increment across the leaked id range and collect the corresponding chats - full private-message disclosure for all affected users.
6. Report the IDOR plus the broken identifier scheme (never use sequential/derived ids as an authorization boundary).
Root cause: The message-fetch endpoint authorises on nothing but the caller-supplied chatId, and chatId is derived from a sequential messageId, so the whole chat space is enumerable.

> Source: https://medium.com/@abhisekr/discovered-a-critical-idor-and-earned-900-for-my-first-p1-vulnerability-57c1e72f42c1

---

## IDOR hidden in sessionStorage: editing the stored user_id gave access to another user's wallet

**Target:** Private program - wallet/balance UI

**Severity/Bounty:** Not stated (duplicate)

1. The UI keeps the account identity client-side: DevTools -> Application -> Session Storage -> `https://target.com` -> `user_id`.
2. Change `user_id` to the victim's value and reload the page.
3. The front end sends the sessionStorage value to the API, and the API performs no ownership check on it - the page renders the victim's balance and transaction controls.
4. Use the victim's account functions (here, manipulating available funds) and confirm the effect server-side with the victim's own login.
5. Note the severity nuance: sessionStorage IDORs often revert when the browser session ends, so the attacker must keep the tab alive - but the access and the state changes are real.
6. Report the missing server-side ownership check; the client-side store is only a transport, never an authorization source.
Root cause: The API trusts the user_id supplied by the client (kept in sessionStorage) instead of deriving the subject from the session, so swapping the value gives horizontal privilege escalation.

> Source: https://shahjerry33.medium.com/idor-inside-the-session-storage-88af485fc899

---

## IDOR in the user_id cookie let an attacker change any account's email, then take it over by reset

**Target:** Redacted bug bounty target - email-change endpoint

**Severity/Bounty:** Not stated

1. Register two accounts. The session cookie carried a 6-digit numeric `user_id`; guessing other values directly failed, so the object reference was not the cookie itself.
2. Intercept the "change email" request - the email must be new and not already registered on the server (use `check@xx.burpcolab.net` as the new address).
3. Change the `user_id` cookie to your second account's value and forward: the response confirms success, i.e. the endpoint authorises on the cookie value only (IDOR).
4. Now target a victim: send the same request with the victim's `user_id` and the collaborator address as the new email - the victim's account email becomes yours.
5. Trigger "forgot password" for that collaborator address, receive the reset link, and set a new password - victim account taken over.
6. Enumerate the cookie space (it is a small numeric value) and note the mass-impact variant: changing every user's email locks the whole user base out, even without knowing whose account is whose.
7. Report both the IDOR and the missing re-authentication on the email change.
Root cause: The email-change endpoint takes the account identifier from the client cookie instead of the session, so changing the cookie value modifies any other user's email and enables reset-based takeover.

> Source: https://yaseenzubair.medium.com/idor-leads-to-mass-account-takeover-7548a03f5672

---

## An endpoint found only in the APK source: loginToken was a numeric user id, so every customer's data was enumerable

**Target:** Redacted bug bounty target - Android app + web API

**Severity/Bounty:** Not stated (reported)

1. Decompile the APK: `apktool d app.apk` (or `apkleaks -f app.apk`) and grep the smali/resources for URLs, keys and endpoints.
2. Find an API path the web app never calls: `https://example.com/getCustomerInfo?loginToken=`.
3. Send a random `loginToken` value - the server answers 500, so the parameter is parsed and the handler is real.
4. Get a valid value: search the proxy history for `loginToken`, and inspect the `/user/get-finance-user` response - it returns an `id` field whose numeric value is accepted as `loginToken`.
5. Send your own `id` as `loginToken` - the response returns your account data, confirming the token is just the user id.
6. Enumerate with Burp Intruder over the numeric range and collect other customers' data (stop at proof; do not dump the dataset).
7. Report the IDOR plus the token design: a sequential user id must never be the bearer credential.
Root cause: The mobile-only endpoint treats a numeric user id as the `loginToken` and never checks ownership, so sequential enumeration returns any customer's information.

> Source: https://vengeance.medium.com/found-an-url-in-the-android-application-source-code-which-lead-to-an-idor-1b8768708756

---

## Password reset IDOR: changing `id=2` to `id=1` in the reset request reset the admin password

**Target:** Private program (redacted) - portal/index.php

**Severity/Bounty:** Not stated

1. Enumerate the target's subdomains (few here), then work through the app in Burp and note every request with an object identifier.
2. One request reflects a parameter unencoded: `POST /status_check.php` with `serverip=..&serverport=80` - `serverport` comes back unfiltered (a separate XSS finding).
3. Register a normal account and walk the password-reset flow. The save request is `POST /portal/index.php` with `view=user_pwd&task=save&id=2&reset=1&csrf_token=..&new_password=..&conf_new_password=..`.
4. The `id` is the account being modified. Change it from your own id (2) to the admin's (1), keep your valid CSRF token and session, and submit.
5. The server resets the admin password with no ownership check and no interaction from the admin.
6. Log in as admin to confirm, then report both findings (the IDOR is the high-severity one).
7. Root lesson: numeric `id` in a state-changing form must be validated against the session, and the CSRF token does not substitute for authorization.
Root cause: The password-save handler accepts a client-supplied `id` identifying which account to update and performs no ownership check, so a low-privileged user can reset the administrator's password.

> Source: https://medium.com/@cdead35/my-first-finding-xss-idor-44eba550b027

---

## First IDOR: /profile/edit/1 returned the superadmin's profile

**Target:** Singapore government subdomain (HackerOne, found via Shodan)

**Severity/Bounty:** Not stated

1. Use Shodan to find an IP owned by the government, pivot to its domain, enumerate subdomains and open them all at once in tabs.
2. On one subdomain's sign-up page create an account and open the dashboard.
3. Click "My profile" - the URL is `/profile/edit/1` and the page renders the superadmin's email, address, phone and location.
4. Change the numeric ID: your own profile sits at `/profile/edit/52`, so the object is a plain sequential ID with no ownership check.
5. The edit action itself was rejected for the superadmin's record, so the impact is read-only PII disclosure - report it as exactly that.
6. Submit through the main domain's "Report vulnerability" HackerOne link; it was accepted.
Root cause: The profile page is addressed by a sequential numeric ID and the server returns any profile without verifying that the ID belongs to the authenticated user.

> Source: https://interc3pt3r.medium.com/my-first-idor-on-hackerone-df37caa2d438

---

## Order-tracking IDOR: brute-forcing intOrderID and userID returned every customer's order, address and payment data

**Target:** E-commerce site (redacted) - /myaccount/myorders/getShipmentAndItemData

**Severity/Bounty:** Bounty paid (not disclosed)

1. Log in, open My Account -> Orders and capture the request that loads an order.
2. The endpoint `/myaccount/myorders/getShipmentAndItemData` takes `intOrderID` (plus a user id) with no ownership binding.
3. Send it to Burp Intruder and walk `intOrderID` over a numeric range: each response contains another customer's order.
4. Pivot to the `userID` parameter and walk it too - full payment details and personal information come back.
5. Bound the run (a small range, single-threaded) and keep only redacted samples as evidence.
6. Report both parameters; the fix landed within a day.
Root cause: The shipment/order API looks objects up by client-supplied sequential IDs without checking that the order belongs to the authenticated customer.

> Source: https://medium.com/@yashsancheti24/idor-vulnerability-at-myaccount-myorders-getshipmentanditemdata-lets-attacker-view-other-users-33223f5e497b

---

## Transaction-ID IDOR: viewing and cancelling other customers' orders on an online shop

**Target:** Indonesian online shop (redacted) - /bayarkeranjang/vapayment/{ID}/ and /status/{ID}/email/

**Severity/Bounty:** Not stated

1. Register, log in and place an order; the payment page is `https://redacted.com/bayarkeranjang/vapayment/{ID_TRANSAKSI}/CENA`.
2. Click "check order status" - the detail page URL is `https://redacted.com/status/{ID_TRANSAKSI}/emailuser@example.com`.
3. Change the transaction ID on the detail page: most values return 404, so go back to the payment-page URL and change the ID there.
4. A different customer's payment page loads; pressing "check order status" opens their transaction detail - recipient name, phone, email and shipping address.
5. Register a fresh account and request `https://redacted.com/status/{ID}/victim@example.com/cancel` - the victim's order is cancelled.
6. Report both the read and the state-changing IDOR; keep the enumeration to a handful of IDs.
Root cause: Transaction pages and the cancel endpoint look orders up by a client-supplied sequential ID with no ownership check, so any customer can read and cancel another customer's order.

> Source: https://revan-ar.medium.com/idor-on-data-transaction-d7b9d44de275

---

## Master ID 0 with an empty UUID let one request rewrite any account's data ($2,500, P1)

**Target:** Private bounty program API (redacted)

**Severity/Bounty:** P1 - $2,500

1. Map the data-update call: `POST /...` with a body of `id=<n>&uuid=<uuid>&email=<email>&Parameter1=<data1>&...` - three identity fields pointing at the same account.
2. Baseline the object-level controls with two accounts: swap `id` only (blocked), swap `uuid`+`email`+target id inside your own session (blocked - the values are tied to the session), drop `id`/`uuid` and leave only `email` (rejected), POST->GET (not accepted).
3. Send `id=0`, empty `uuid`, the victim's `email`, and the data parameters. The server treats 0 as a master id and applies the update to the account named in `email`.
4. Verify the change from the victim account (owner-side), and repeat against a second account you control to be sure it is not a response-only artifact.
5. Report the sentinel value as the authorization bypass: object lookups that accept 0 (or -1, null, empty) often skip the ownership join. Test 0, -1, 1, null and empty in every id field, and blank the paired UUID/token fields.
Root cause: The update endpoint resolved the target by `email` while treating `id=0` as a master/sentinel identifier, so the ownership check never constrained the account that was modified.

> Source: https://infosecwriteups.com/the-unexpected-0-master-id-for-account-data-manipulation-1cb69112de38

---

## Image upload fetched the stored media object by ID: changing it to 1 handed over the user-import CSV with plaintext passwords

**Target:** Charging-zone platform (redacted)

**Severity/Bounty:** Critical (mass account takeover)

1. Register and walk the image-upload flow: the upload POST stores the file and immediately fetches it back, and the request/response carries the numeric media ID (`media[images][0]` -> id 12).
2. Every extension/magic-byte bypass fails, so shift from upload to object access: replay the fetch with the ID changed from 12 to 1.
3. The response is not an image: object 1 is the user-import CSV, containing full names, emails and plaintext passwords for the customer base.
4. Enumerate a small bounded set of IDs to show the pattern - low IDs are the platform's own import/report artifacts.
5. Verify one account from the CSV by logging in (owner-side proof), then report the mass credential disclosure and the missing object-level authorization on the media fetch.
6. Takeaway: after any upload, note the returned object ID and try neighbouring/low IDs on the read endpoint; internal artifacts (import files, invoices, exports) often share the same object store as user uploads.
Root cause: The media fetch endpoint returned any stored object by numeric ID without checking ownership or type, and internal CSV imports containing plaintext credentials sat in the same object store.

> Source: https://medium.com/@mares.viktor/leaking-plaintext-credentials-by-uploading-an-image-ec11d64fbd63

---

## The unguessable tenant id was disclosed by an endpoint that keyed on the Host header, which unlocked every organisation's data

**Target:** Multi-tenant corporate platform (bug bounty)

**Severity/Bounty:** Critical (highest bounty the company paid)

1. Map the application: every tenant gets its own domain (`newcompany.target.com`), and all API calls carry two long, unguessable values, `CorpID` and `SiteID`.
2. Create a second corporate account, copy its `CorpID`/`SiteID`, and replay your own calls with them: the response returns the other company's details - a classic IDOR, but rated low because the ids are not guessable.
3. Instead of guessing, hunt for where the ids live: use Burp's search across all captured responses for the `SiteID` value - it shows up in the response of `/reply/GetfirstCorp?CorpID=`.
4. That call needs a `CorpID`; search the corpus again for the `CorpID` value and you find `/reply/stylebydomain`, which returns it - and its request has no parameter to change, only the `Host` header.
5. Set `Host: victimcompany.target.com` on that request (the tenant domains come from dorking/wayback) and the victim's `CorpID` comes back.
6. Feed that `CorpID` into `/reply/GetfirstCorp?CorpID=` for the tenant's data (API key, billing information), then take the returned `SiteID` and pull the rest of the tenant's data.
7. Report the full chain: the tenant identifier is a secret only by obscurity, and the Host header is a legitimate, attacker-controlled routing key.
Root cause: A tenant identifier that was treated as unguessable was returned by an endpoint keyed on the attacker-controlled Host header, so every organisation's data could be read by iterating tenants.

> Source: https://infosecwriteups.com/reverse-search-idor-approach-to-exposure-of-all-organizational-sensitive-information-954220b96a59

---

## Approving a timesheet took an `employeeId` and a `timesheetId`, and both could be swapped across companies

**Target:** ExamFit time-tracking API (private program)

**Severity/Bounty:** $1,200

1. Create a work-time-tracking project as an ordinary employee and note the `employeeId` and `timesheetId` values that come back.
2. Log in as the company's admin account, capture the `Authorization: Bearer` and `X-Examfit-Id` headers of a legitimate call.
3. The approval endpoint is `POST /time/v1/tracking/validation/approve` on `api.examfit.com` - replay it with the ids swapped for another company's employee/timesheet values.
4. The server approves the record without checking that the ids belong to the account in the bearer token: another company's time is approved, and the financial data behind it (payroll) is exposed.
5. Prove it with three accounts (your employee account, your own admin account, the victim company's admin account) so the cross-tenant nature is unambiguous, and report the chain.
Root cause: The timesheet approval endpoint accepted the employee and timesheet identifiers without verifying that they belonged to the authenticated organisation, so approvals crossed tenant boundaries.

> Source: https://medium.com/@a13h1/1200-idor-flaw-allow-attacker-to-approve-project-time-tracking-a9f64c06732a

---

## Google Ads: the customer id and budget id travelled inside `f.req=`, so swapping them read and deleted another advertiser's data

**Target:** Google Ads API (Google VRP)

**Severity/Bounty:** High (victim data read and deleted)

1. The Google Ads front-end sends its state as one big parameter: `f.req=` holds a nested array whose second element carries the advertiser's `cid-` (customer id) and `bid-` (budget id).
2. Get a victim's identifiers from the archive: `https://web.archive.org/cdx/search/cdx?url=https://example.com/*&output=text&fl=original&collapse=urlkey` and read the stored `f.req` values.
3. Re-encode the `f.req` array with the victim's `cid-Victim`/`bid-Victim` substituted for yours and send it to the endpoint.
4. The response now carries the victim's campaigns, metrics and configuration - the ids in the request are what select the data, and nothing checks that they belong to the session.
5. The same substitution also works on the write paths: the victim's ads/campaigns are deleted by an authenticated request that only differs in those two ids.
6. Report it as an object-authorization failure inside a serialized request blob: the server must derive the customer id from the authenticated account, never from the request body.
Root cause: The API selected the advertiser account from client-supplied identifiers embedded in the serialized `f.req` parameter instead of from the authenticated session, so any account could be read or modified.

> Source: https://medium.com/@ggilang1135/google-vrp-idor-deleted-victim-data-leaked-0b3cba8e3f7a

---

## The bank's offer URL carried an encrypted id, but the API also served it in clear text

**Target:** Major bank (private programme, $5,000 bounty)

**Severity/Bounty:** High (PII of other customers)

1. The offer link you receive by e-mail carries a token: `https://apply.bank.tld/?ridNumber=U2fsdGXkX1%2FD2t6FFmuvS7zVam%2Bvp9avVFbxQYrTM1Sa6e7y876LHulztDoJvxue` - it looks encrypted (an OpenSSL "Salted__" blob).
2. Read the API response behind that page: the same field comes back in clear text as a number, `ridNumber=0075514045460235`.
3. Try the clear-text value directly in the URL - the server accepts it, so the encryption is only on the way out.
4. Change the last digits and you are in another customer's offer: `0075514045460243` and `0075514045460241` both returned PII belonging to different people.
5. Stop after a handful of records, report the mechanism and the impact, and let the bank decide on the notification.
6. Lesson: whenever a URL carries a "protected" identifier, look for the same value in the JSON/XML responses - if the client ever sees the raw id, the encryption is theatre and the id is enumerable.
Root cause: The identifier protecting the customer offer was also served to the client in clear text, so the numeric id could be altered to reach other customers' personal data.

> Source: https://bxmbn.medium.com/i-received-a-bank-offer-in-my-mailbox-and-discovered-an-idor-vulnerability-5-000-bounty-bxmbn-5209cab1fba8

---

## No authentication at all on the filing download, and the ids were a simple counter

**Target:** Government filing portal (redact.gov)

**Severity/Bounty:** Critical (mass download of public filings with personal data)

1. Walk the portal the way a user does: on `https://redact.gov/cart/receipt.aspx` the link "Report for Corporation #1337" redirects to `https://redact.gov/Display/RetrieveSOSFinalPDF?Id=1337`.
2. Change the resource in the path - `https://redact.gov/Display/RetrievePDF?Id=` - and the server answers without any session, without any token and without any check that you are allowed to see that filing.
3. The ids are sequential, so this is a mass-download problem, not a single-object problem.
4. Prove the scale with a small script rather than by hand: a bash loop over the id range, `curl -o filing-$i.pdf "https://redact.gov/Display/RetrievePDF?Id=$i"`, downloading only a handful of files as evidence and stopping.
5. Report the missing authentication and the enumerable id, and let the programme decide on the notification scope.
6. The reminder: an endpoint that serves a document by number must authenticate the requester and authorize the specific document - "the file is public" is a decision the code has to make explicitly.
Root cause: The document retrieval endpoint served filings by sequential id with no authentication and no authorization, so the whole archive could be downloaded programmatically.

> Source: https://bishal0x01.medium.com/idor-to-massive-government-data-leak-e8ad510d7e5

---

## The document id was reflected in the response, and swapping it opened 1.4 million health records

**Target:** Health-checklist SaaS on HackerOne (private programme)

**Severity/Bounty:** Critical (1.4M PII records)

1. While testing the checklist upload flow, notice that the response page echoes the uploaded document's URL in a `fileSrc` parameter, and that the numeric document id appears next to it.
2. Change the `DocID` parameter and watch `fileSrc`: the response now points at a different document.
3. Follow the `fileSrc` URL and you get somebody else's document - here a Cardiovascular Health report belonging to another user.
4. The id space is small and sequential, so the exposure is not one record but the whole corpus: roughly 1.4 million documents were reachable.
5. Prove it with a handful of ids (a few records, no bulk download), then stop and report the scale and the mechanism.
6. The rule: an identifier that is echoed back to the client must never be enough to fetch another user's object - the server has to check the session against the record's owner.
Root cause: The document id was echoed back in the response and could be changed to fetch another user's record, and the sequential id space exposed the entire corpus of 1.4 million documents.

> Source: https://medium.com/@tusharaj98355/1-4m-pii-data-leakage-idor-aee596aef4d9

---

## Kubernetes /kubelet 403 but /metrics open - endpoint leak to IDOR PII dump

**Target:** VAPT engagement client

**Severity/Bounty:** ->

1. Fuzzing found /kubelet returning 403, but /metrics on the same host returned 200 with logs.
2. Reading the metrics logs revealed an internal endpoint /api/v1/profile/{username}.
3. A bash script extracted every username referenced in the metrics output.
4. A curl loop over /api/v1/profile/<username> returned each user's account data (PII) with no authorization check.

Root cause: Exposed kubelet /metrics leaking internal routes, combined with a profile endpoint that performs no ownership check on the username parameter.

> Source: https://nityanandjha18.medium.com/fuzzing-to-kubernetes-to-idor-to-pii-leak-dae0dda70090

---

## $1000 IDOR - PII of other users via Liferay JSONWS invoke on a mobile app

**Target:** redacted.com (external program, Android app)

**Severity/Bounty:** $1000 (triaged, resolved)

1. Open the Android app with Burp proxying; edit profile data and capture the API request.
2. The app calls POST /api/jsonws/invoke with Basic auth and a JSON array body (User-Agent okhttp).
3. Swap in another user's identifiers: [{"\/***.***\/get-profile-***-by-user-id-v2":{"groupId":20143,"userId":13936494}}] with the victim's userId.
4. The response returns the other user's highly sensitive profile data - confirmed IDOR.

Root cause: The Liferay JSONWS batch-invoke endpoint performs no ownership check on the userId/groupId values supplied in the request body.

> Source: https://aryasec.medium.com/i-earned-1000-with-idors-vulnerability-to-pii-leaks-outside-the-platform-65b1cbcfa26e

---

## IDOR to read all users' private route comments via parent_story_id

**Target:** public sports/exercise program

**Severity/Bounty:** accepted

1. The app has public/private/friends-only posts; create a route post and add more than five comments so the 'read all comments' function appears.
2. Intercept the 'read all comments' request - it carries a parent_story_id parameter.
3. Replace parent_story_id with the victim's private post ID.
4. The response returns all comments on the private post plus information about who wrote them.

Root cause: The comments-fetch endpoint performs no authorization check on parent_story_id - privacy is only enforced in the listing UI.

> Source: https://medium.com/@youssifm.raghib/idor-to-read-all-users-private-route-comments-e97120d43262

---

## IDOR on /api/v4/user/<id> bypassed twice via method override and body-ID swap

**Target:** redacted webapp (project/idea-sharing forum)

**Severity/Bounty:** $$$$ (as titled)

1. The profile page calls GET /api/v4/user/22652 (own numeric ID) and returns only own-account data; changing the ID, API version, adding .json, or dropping the ID all fail (404/error) - GET is properly authorization-checked.
2. Play with request methods: POST returns 404, PATCH returns 500, but PUT with body _method=PATCH reaches the update handler - and intermittently returns 200 with another user's record (isMe:false).
3. First report filed; next day the triager could not reproduce (401) - partial fix deployed.
4. Bypass again: send PUT /api/v4/user/1 with NO body plus ?include=firstname%2Clastname%2CdisplayName%2Cemail%2Cimage%2CisMe - consistent 200 with the target user's data (the include parameter selects the PII fields).
5. Final shape after further hardening: PUT /api/v4/user/<own-ID>?include=... with the VICTIM's id in the request body (id=<victim>) - the server authorizes the path ID but operates on the body ID, returning the victim's firstname, lastname, displayName and email.

Root cause: Authorization checked only on the GET handler; method overrides (PUT + _method=PATCH) and body-supplied IDs reach the update/read path without an ownership check on the effective target user.

> Source: https://medium.com/@bxrowski0x/bypassing-an-idor-a-couple-of-times-4d67555a1545

---

## Multiple IDORs on basket/wishlist operations via enumerable unique IDs

**Target:** private bug bounty program

**Severity/Bounty:** ->

1. On the shopping flow, intercept the delete-basket request - it carries the basket's unique ID and has no CSRF token.
2. Create a second (victim) account, add items to its basket, and copy the victim's basket unique ID.
3. Replace your basket ID with the victim's in the delete request - the victim's items are deleted.
4. The same missing-ownership pattern repeats on add-item, create-wishlist and delete-wishlist operations - all exploitable the same way.
5. IDs are sequential/short: an attacker can enumerate from 00000000 to 99999999 (dictionary attack on the unique ID parameter) and delete/modify every user's basket items.

Root cause: Basket and wishlist operations authorize by object ID only, with no ownership check, and the IDs are enumerable.

> Source: https://medium.com/@hillrane24/how-i-found-multiple-idor-ab52815b375a

---

## clinic_id IDOR + email-to-clinic_id leak chain to full organization takeover

**Target:** pentest.com (client engagement, BugSwagger LLC)

**Severity/Bounty:** -> (organization takeover)

1. Log in with valid credentials and open the user settings page https://pentest.com/settings/users.
2. Intercept the edit-user-details request and change the clinic_id parameter to the target organization's clinic_id, adjusting the request headers/body to an administrative role - the server applies the edit and grants admin/supervisor access inside that organization.
3. clinic_id is a UUID, so find a leak: the endpoint https://pentest.com/clinician?email=<victim email> discloses personal data including the victim's clinic_id.
4. Chain: victim email -> clinic_id via the leak -> IDOR edit -> administrative + supervisor roles -> take over any account in the organization.

Root cause: The edit-user endpoint authorizes by the client-supplied clinic_id without verifying membership, and a separate clinician lookup endpoint leaks clinic_ids by email.

> Source: https://medium.com/@elcapitano7x/escalation-of-admin-and-supervisor-privileges-enables-organization-takeover-and-access-to-any-6d1eb82bbe08

---

## UUID-based app IDOR via a numeric account_id parameter on the API-token feature

**Target:** web application using UUID identifiers

**Severity/Bounty:** ->

1. Explore the app: object IDs are UUIDs (non-guessable) - direct IDOR looks dead.
2. Find the create-API-token functionality: its URL carries ?account_id=<numeric ID>.
3. Replace account_id with the admin's numeric ID (observed from a second/admin account) - the admin's widget data becomes visible in the response.
4. Send to Intruder to mass-exploit across numeric account_id values.

Root cause: One endpoint falls back to sequential numeric account identifiers, bypassing the UUID-based object reference protection of the rest of the application.

> Source: https://medium.com/@cybersolution2172/uuids-unmasked-exploiting-idor-for-user-data-access-b199e3b08563

---

## IDOR without an ID - server-side patient context set by an early request defeats the privacy-restriction chain

**Target:** healthcare application (domain.tld)

**Severity/Bounty:** ->

1. Map roles: User A (admin) sets privacy restrictions on patients; User B (normal) is subject to them. Capture the admin's full patient-review request chain.
2. The chain (14 requests) runs: POST /api/PrivacyOverrideApi/CheckIsRestrictedUser {patientId, userId} -> POST /api/selectpatientapi/setpatientinfo "patientId" (sets the server-side patient context) -> /api/PatientMedRecApi/GetMedReconciliationInfo -> /api/contentload/retrieverefreshpayload "ReviewHistory" -> GET /LogRxDisplay.aspx?page=reviewhistory -> /api/PatientHeaderAPI/GetPatientHeaderData -> /api/ReviewHistoryApi/AuditAccessAndGetStartupParameters -> ... -> GetMedReconciliationInfo again.
3. As the ATTACKER (User B), replay the captured chain with only 4 values swapped: Cookie, patientId, userId, RxID.
4. Even after the admin explicitly blocks the attacker's access to the patient, the chain still returns the patient's history and record data - the later requests carry NO ID at all (Content-Length 0 bodies); the patient context established by setpatientinfo persists server-side and the CheckIsRestrictedUser result is never enforced on the data endpoints.
5. Impact: restricted-patient data access persists after revocation, plus state changes (marking medicine reviews).

Root cause: Authorization is checked once by a standalone endpoint whose verdict is ignored by the data APIs, and the selected-patient state is set globally per session, so replaying the chain with swapped identifiers accesses restricted records even with no ID in the final requests.

> Source: https://m7arm4n.medium.com/story-of-a-strange-idor-without-id-6735fd3dcd27

---

## Support-ticket attachment IDOR - incrementing attachmentid serves other users' documents

**Target:** www.target.tld (support-ticket system)

**Severity/Bounty:** ->

1. Create a support ticket with an attached image/document and click 'preview ticket'.
2. Right-click the attachment -> 'copy image address': https://www.target.tld/attachment.php?attachmentid=423&id=1713291982.
3. Changing the id (user id) parameter does nothing; changing attachmentid (e.g. 423 -> 424) returns ANOTHER user's attachment - bank details and address photos in the proof.
4. Capture request/response in Burp as evidence (GET /attachment.php?attachmentid=<n>&id=<own id> returns 200 with the other user's file despite all security headers present).

Root cause: The attachment-serving endpoint authorizes only on the user id parameter and fetches the file by the unchecked sequential attachmentid, leaking every user's uploaded documents and pictures.

> Source: https://medium.com/@Ajakcybersecurity/i-found-an-idor-flaw-where-users-attached-pictures-and-documents-were-leaked-961d564ce72f

---

## Hidden OPTIONS endpoint - method swap to GET exposes any player's match history (P3)

**Target:** online gaming platform

**Severity/Bounty:** P3

1. Visit /profile and review Burp HTTP history for hidden requests - an OPTIONS-method request exists carrying player_id_or_name (user ID or name) and event (game name) parameters.
2. Send it to Repeater and change the HTTP method from OPTIONS to GET.
3. The GET returns the full list of games played by that player; change player_id_or_name from your own to another user's name/ID - their data returns too.
4. Leaked per player: private player ID, match times, win/lose results, in-game handle, game name. Accepted as P3.

Root cause: An undocumented API endpoint reachable via an unenforced HTTP method (OPTIONS -> GET) returns player data with no ownership check on the player identifier.

> Source: https://melguerdawi.medium.com/idor-lead-to-data-leak-c5107094f9ca

---

## Applicant-details IDOR - swapping the id parameter rewrites the victim's email, then forgot-password completes the takeover

**Target:** example.com (undisclosed program)

**Severity/Bounty:** -> (bounty awarded)

1. Create two accounts (attacker and victim) to have a controlled ID pair.
2. Log in as the attacker and reach the 'update existing applicant details' screen; intercept the update request with Burp and send it to Repeater.
3. Note the id parameter carrying the attacker's own id (e.g. 4567); replace it with the victim's id (e.g. 3456) and edit the payload fields (email etc.) before sending.
4. The server applies the update to the VICTIM's record - the attacker successfully changes the victim's email address and other details.
5. Trigger forgot-password for the (now attacker-controlled) email and set a new password - complete account takeover; the victim can never regain access.
6. Reported and rewarded within days.

Root cause: The applicant-update endpoint performs no server-side ownership check on the id parameter, allowing any authenticated user to modify another user's record including the login email.

> Source: https://cyb3rmind.medium.com/1-bug-bounty-poc-idor-leads-to-account-takeover-e500701a8004

---

## Activation-link IDOR with the key removed - dropping the validation parameter logs you into any account

**Target:** app.secret.com (undisclosed SaaS)

**Severity/Bounty:** -> (full account access)

1. Register on app.secret.com and receive the activation email: https://app.secret.com/?func=register.activate&key=<64-hex>&obj=1000005358 - the numeric obj is the user ID, and opening the link auto-logs the user in.
2. Change obj to another user (1000005357) with the key intact - the server errors, but NOT with 401/403: the function is reachable and only the key check fails.
3. REMOVE the entire key parameter: https://app.secret.com/?func=register.activate&obj=1000005357 - you are now logged in as that user with full dashboard access.
4. From the victim dashboard you can invite yourself as admin, remove SSL certificates and WAF protections, and more.
5. Technique: when tampering with a validation parameter fails, test the parameter's ABSENCE - servers frequently skip the whole validation branch when the parameter is missing.

Root cause: The activation endpoint validates the key only when the key parameter is present, so omitting it skips authentication entirely while the obj parameter still selects the account.

> Source: https://imwaiting18.medium.com/2-00-am-idor-leads-to-some-adrenaline-rush-996f710bd55a

---

## Timestamp-window-only token validation - swapping user_id inside the 60-second window takes over any account

**Target:** target.com (HackerOne program)

**Severity/Bounty:** critical (bounty $$$$)

1. Create two accounts; capture the profile request shape: GET /api/v1/user/profile?user_id=<id>&auth_token=<jwt>&timestamp=<counter> - the IDs are sequential (273948261 / 273948262).
2. Swap user_id to the victim's while keeping your own auth_token - 'bad request': the token appears to be validated.
3. Analyze the validation logic: the app does NOT validate the token itself, only its FRESHNESS - the timestamp counter increments by 1 every 10 seconds and any request inside the 60-second validity window is accepted, whatever the token contains.
4. Craft the request with the victim's user_id, any token, and a timestamp inside the current validity window (bump it a couple of ticks above the captured one) - the request goes through: full access to the victim's account.
5. Repeat for arbitrary user_ids: account takeover of every user on the platform; acknowledged critical and paid.
6. Technique: when a request carries token + timestamp pairs, test which of the two the server actually validates - replay with a WRONG token but a FRESH timestamp to isolate the check.

Root cause: The API's authentication check reduces to timestamp freshness inside a 60-second window rather than cryptographic validation of the auth_token, so any user_id can be substituted with a merely recent timestamp.

> Source: https://medium.com/@xnum.1/idor-leads-to-account-takeover-of-all-users-ato-27af312c8481

---

## Voice-communications company - /metrics and swagger.json recon into a cross-tier IDOR battery

**Target:** api.target.io + sibling subdomains (voice communications company)

**Severity/Bounty:** -> (5 info-disclosure + 5 BAC + 5 IDOR reports)

1. Re-route the auth endpoint: change /api/users/login to /api/users and craft the request per the parameter errors - a 204 No Content creates an account although the site has no signup.
2. Fuzz behind https://api.target.io: /swagger.json exposes the complete API surface (import to Postman, proxy through Burp) and /metrics leaks the live request log.
3. /metrics reveals every user's UUIDs and the endpoint/method matrix (/api/users/<uuid>/, /status, /profile...).
4. Replay those endpoints with the leaked UUIDs: emails, usernames, group_ids - and the live GEOLOCATION coordinates of online users.
5. The same pattern (same endpoints, same leaks) repeats on sibling subdomains for admin, developer, and company tiers - each tier's UUIDs enumerate the same way.
6. Final report set: 5 information disclosures, 5 broken access controls, 5 IDORs across user/admin/developer/company roles.
7. Technique: check /metrics, /swagger.json (and /health, /debug variants) on every API host - metrics endpoints built for ops leak the request matrix and identifiers that turn a blackbox API into an enumeration exercise.

Root cause: Operational endpoints (/metrics, /swagger.json) are exposed unauthenticated on the API host, leaking all users' UUIDs and route maps which the per-object endpoints then serve without ownership checks.

> Source: https://medium.com/@eslam.zayedw/how-we-hacked-voice-communication-solutions-company-and-found-bac-info-disclosure-idor-d-6884037064f0

---

## Pagination inflation plus portfolioId swap - one endpoint dumps every user's email and mobile

**Target:** api/v1/portfolio.php (undisclosed target)

**Severity/Bounty:** -> (mass PII extraction)

1. Find the profile endpoint api/v1/portfolio.php - your own account information is exposed in the response.
2. Inflate the pagination: change feedPerPage to 10000 - the response grows to 5186 user entries in one call.
3. Swap the portfolioId parameter to another user's ID - the returned information changes to that user's data.
4. Automate: iterate an ids.csv of portfolio IDs with a Python requests script, writing USERID/USERNAME/FIRSTNAME/EMAIL/MOBILE_NUMBER/city/country/photo URL per row into all_user_profiles.csv (parameters: ex, xtoken, list=supporters, paginationType=pointer, pointer=0, feedPerPage=10000, versionCode).
5. Result: full user-base extraction - emails, mobile numbers, cities, countries.

Root cause: The portfolio endpoint neither enforces pagination limits nor validates that the requested portfolioId belongs to the caller, allowing bulk enumeration of all users' PII.

> Source: https://medium.com/@dr4040x00/exposing-information-of-all-users-email-mobile-number-etc-697c328e0584

---

## Trailing-space profile trick - removing an auto-added space unlocks hidden endpoints, then the e-wallet ID falls ($250)

**Target:** Bugcrowd program (e-wallet platform)

**Severity/Bounty:** $250 (P4 after triage)

1. Explore the profile editor: the application automatically appends an extra trailing SPACE to the profile name on every change.
2. Edit the profile name and REMOVE the extra space before saving - two new UI options appear (Download Account Statement, Download Proof of Account) that are otherwise hidden.
3. Capture the two download requests in Burp: both POST bodies carry your e-wallet id.
4. Replace the e-wallet id with another user's (obtained earlier from the platform's search results) and send - 200 OK, the files download.
5. The downloaded templates did not contain the victim's balances (empty template), so triage downgraded P3 -> P4, but the server-side 200 on another user's wallet id still earned the bounty.
6. Technique: (1) watch for applications that silently normalize your input (added spaces/case) - replaying the de-normalized value can unlock hidden UI states; (2) even a 200-for-someone-else's-ID with empty content is a valid authorization bug worth reporting.

Root cause: The statement/proof download endpoints authorize on a client-supplied e-wallet id without ownership validation, and the hidden UI gating depends on a trivially reversible profile-name normalization.

> Source: https://medium.com/@aryamanav.028/how-i-got-250-for-idor-via-business-logic-error-f3ba502baa5e

---

## Browser-only paid-content bypass - the direct media URL in the page source needs no session

**Target:** subscription content platform (client anonymized)

**Severity/Bounty:** ~$300 value (1-year subscription reward)

1. Open the paid content page as a subscriber and inspect it with the browser's devtools selector tool - no proxy needed; zero in on the element rendering the content.
2. Read the surrounding source for the underlying media/content URL (the player or <source> references the direct file/CDN link).
3. Copy the direct content URL and open it in an incognito window (unauthenticated context) - the content loads without any session.
4. Impact: any subscriber can extract and freely share or resell the direct link, defrauding the content creators; the entire paid catalog is reachable.
5. Reported to the admin by email; fixed within hours and rewarded with a free 1-year subscription (~$300 retail).
6. Technique: before reaching for Burp, inspect the authenticated page source for the raw content URL - paywalls frequently gate the PAGE, not the underlying ASSET, and the direct URL skips authorization entirely.

Root cause: Authorization is enforced on the page route only; the underlying content URL (exposed in the page source) is served without any authentication or entitlement check.

> Source: https://medium.com/@enigma_/idor-and-missing-authorization-leads-to-free-content-b12037a887a0

---

## Demo-mode cookie downgrade - test=0 strips the authorization layer and exposes 130,000 cars' live locations

**Target:** GPS/IoT car-tracking application (130,000+ users)

**Severity/Bounty:** -> (real-time location of any car)

1. As a regular user, the history URL (APP/home#/history?card=NUMBER&machineType=NUMBER&user=NUMBER) errors out - live tracking is not permitted.
2. Notice the app's 'Demo' section and enter it - ALWAYS test demo accounts/cards/buttons: they can change your permissions or the app's behavior.
3. Re-enter the same history URL inside the Demo section - it now renders a car's real-time location (today/yesterday/this week/last week).
4. Analyze the HTTP traffic: entering Demo sets the cookie test=0; setting it back to 1 revokes access. The demo (test=0) account tier LACKS the authorization enforcement rather than having less data.
5. Change the card/user IDs - other users' cars appear: with 130,000+ users on the platform, every car's live location is enumerable.
6. Technique: when an app has a demo/guest/test mode, diff the cookies and permissions it sets - downgraded tiers are often deployed WITHOUT the authorization middleware, turning demo mode into a universal bypass.

Root cause: The demo-mode (test=0 cookie) code path omits the per-user authorization checks that the production tier enforces, exposing all cars' locations to any demo session.

> Source: https://ahmadmansourr.medium.com/hacking-more-than-130-000-car-worldwide-in-5-minutes-766e76003c67

---

## Mozilla Monitor email-ID swap - the /user/settings POST carries another user's email identity

**Target:** Mozilla Monitor (monitor.mozilla.org)

**Severity/Bounty:** -> (reported to Mozilla)

1. Understand the data model: each monitored email address gets an internal 'id'; the account's owner team has a 'subscriber_id'; requests to /user/settings (POST, JSON body) carry id, subscriber_id, sha1, email, verification_token.
2. With account A (attacker), delete a monitored email and observe the request in Burp to learn the shape.
3. With account B (victim), enable Intercept, perform the same deletion, send to Repeater, then DROP the request - the victim's email 'id' value is now known without actually deleting anything.
4. Replay account A's request with the victim's email id swapped in - the operation targets the victim's monitored email address without authorization.
5. Two attacker accounts with different emails confirm the cross-account effect; report to Mozilla.
6. Technique: (1) the intercept-send-to-Repeater-then-Drop pattern reads request parameter values without executing the action; (2) monitoring/settings endpoints that address emails by internal id instead of ownership-scoped queries are IDOR candidates.

Root cause: The monitored-email management endpoint authorizes by session only and addresses target emails by their internal numeric id, so any authenticated user can act on another user's monitored addresses.

> Source: https://medium.com/@abnid312/how-i-found-a-idor-at-monitor-mozilla-313fc6c52f25

---

## Legacy transcode API - auto-increment job IDs expose every clip plus a hardcoded API key

**Target:** legacy video-transcode API (undisclosed)

**Severity/Bounty:** -> (all users' transcoding jobs + credential leak)

1. Locate the legacy API version used by the video transcode flow (old /v1-style endpoints kept alive alongside the current API).
2. The transcode-job endpoints address jobs by numeric auto-increment identifiers.
3. Enumerate job IDs: every clip's and video's transcoding information is returned, including internal staff users' jobs.
4. Inspect the API surface further: a hardcoded transcode API key is leaked in the client-visible configuration.
5. Technique: legacy API versions routinely miss the authorization layer retrofitted onto the current API - enumerate /v1, /old, /legacy, /api-old routes and replay the current app's operations against them.

Root cause: The legacy transcode API performs no per-user authorization on job lookups (auto-increment IDs) and ships its API key in client-reachable code.

> Source: https://medium.com/@blackarazi/broken-access-control-idor-credential-leak-at-legacy-api-video-transcode-9b5d729fb2d6

---

## Swiggy inbounds endpoint - re-login into the incomplete restaurant application, then brute the numeric ID

**Target:** Swiggy BBP (restaurant registration flow)

**Severity/Bounty:** critical (fixed in ~5 days)

1. Register as a restaurant partner; fill a random restaurant name; the FSSAI number field blocks progress (needs a valid registration number).
2. Capture the FSSAI submission request in Repeater and probe it - no luck; log out, frustrated.
3. Re-login with the same mobile number and open the left-INCOMPLETE application - a NEW endpoint appears: /external/swiggy/form/inbounds/1234566.
4. Send the request to Intruder: the identifier is purely numeric - brute-force the digits.
5. Responses return ALL registered restaurants' details (registration data, documents) - critical IDOR on every merchant application.
6. Reported; fixed in ~5 days.
7. Technique: abandon an application mid-flow, then log back in and re-open the incomplete submission - the resume path often surfaces internal/inbounds endpoints that the happy path never shows; numeric IDs there are Intruder food.

Root cause: The inbounds endpoint serves restaurant application records by sequential numeric identifier with no ownership or role check, exposing every merchant's registration data.

> Source: https://medium.com/@bajajkrrish11/how-i-got-critical-idor-in-one-of-indias-best-known-food-delivery-website-5349c521e44b

---

## Half-static dynamic IDs - the session ID regenerates per login but its prefix never changes

**Target:** undisclosed bug bounty program

**Severity/Bounty:** high (EUR 500)

1. Capture your own profile request (endpoint of the form /ftags?_=<id>) - the response includes your own PII.
2. Create a second (victim) account, capture its request in Repeater, and swap the attacker's ID for the victim's - the response returns the victim's email, address, city, name, telephone.
3. Note the ID design flaw: the ID is dynamic (a new one is generated at every login) BUT half of it is a static default value - so the ID space is brute-forceable, meaning every logged-in user is reachable.
4. Reported; EUR 500 bounty.
5. Technique: when an object ID looks dynamic and scary, diff it across logins - separate the static part from the random part; if a meaningful prefix/suffix is constant, the effective entropy is only the variable half and enumeration stays practical.

Root cause: The profile endpoint authorizes on a client-supplied ID whose static half makes the space enumerable, exposing any user's PII.

> Source: https://medium.com/@ivoaabreu/how-i-got-an-high-idor-pii-in-few-minutes-bounty-500-88833b6e1807

---

## JS-surfaced admin endpoint + guest cookies + p_usr_id enumeration - 100K users of PII

**Target:** example2.example.com employee login (private BBP, HackerOne)

**Severity/Bounty:** -> (mass PII disclosure)

1. Active recon for subdomains passive tools miss; find example2.example.com - an EMPLOYEE LOGIN portal.
2. Find an easy HTML injection for a foothold, then review the page source and analyze the JS files for hidden endpoints.
3. Surface the juicy endpoint: /user_management.edit_user_new?p_inst_id=316569953&p_usr_id=-1 (a user-management editor).
4. Opening it errors with 'necessary cookies' required - grab the DEFAULT cookies the login page/redirect itself sets (unauthenticated guest cookies) and replay the endpoint with them.
5. Change p_usr_id=-1 to positive values (p_usr_id=1, 2, 3 ...) - each value returns a different user's PII.
6. Enumerate: employees AND customers, more than 100K users exposed without authentication.
7. Technique: (1) hidden admin endpoints live in the login page's JS - mine it before anything else; (2) when an endpoint demands 'necessary cookies', the guest/redirect cookies already in your jar often satisfy it - the check is presence, not validity; (3) p_usr_id=-1 erroring but positive IDs returning data is the enumeration signature.

Root cause: The user-management endpoint authorizes on the mere presence of guest cookies and an enumerable p_usr_id, exposing every employee and customer record without authentication.

> Source: https://amrkadry7.medium.com/unauthenticated-idor-in-employee-login-exposes-pii-to-more-than-100k-users-830fa8121b33

---

## The login page leaks PII - intercept the validation call the auth flow itself makes

**Target:** uat-example-panorama.example.com (UAT subdomain, login-only)

**Severity/Bounty:** -> (PII disclosure)

1. Enumerate subdomains (subfinder + subdomainfinder.c99.nl); probe with httpx; find uat-example-panorama.example.com - a LOGIN-ONLY page with no registration.
2. Failed logins just redirect back to the login page - so mine the page's JS: use Burp extensions (JSMiner, JSLinker) to extract all endpoints from the JS files.
3. Direct calls to the discovered endpoints (users/api/users/GetUserDetails/id) fail - no session.
4. Intercept the LOGIN request itself and inspect it: the backend validates the submitted user by calling users/api/users/GetUserDetails/ internally.
5. Read the RESPONSE to the login request - it contains the user's info: name, userid, phone number and more, returned before authentication completes.
6. The login flow's own validation response is the PII leak (no valid credentials needed to capture it).
7. Technique: (1) UAT/staging subdomains (uat-*) are login-only but run the full API; (2) intercept the login request and read its RESPONSE - the auth flow often calls a user-lookup endpoint whose output is passed back to the client pre-authentication, leaking the very PII the login is supposed to protect.

Root cause: The authentication flow fetches the user's record via an IDOR-able GetUserDetails call and exposes its response to the unauthenticated client during login validation.

> Source: https://medium.com/@shari7a0x/how-i-got-idor-lead-to-pii-in-login-page-12135f661c77

---

## Phone-only IDOR hunt - classKey enumeration plus a jq loop to fish every JSON API

**Target:** target.com (undisclosed; mobile-only testing)

**Severity/Bounty:** -> ($1,500, PII incl. SSN)

1. Start from an OAuth/email-verification bypass foothold (add a victim's email without verification; disable email permission sharing to the app).
2. Work phone-only: SSH to a VPS from Termux/JuiceSSH and harvest endpoints: waymore, gauplus, waybackurls, katana over the subdomain list.
3. Dedupe and probe: cat ends* | sort | uniq | httpx | tee Aends.txt - active endpoints only.
4. Spot the API pattern: https://target.com/api/settings/settings?classKey=231 returns another user's data (name, phone, billing) with NO authentication.
5. Enumerate classKey values - each ID returns a different user's record.
6. Scale the discovery with a bash loop that keeps only JSON-responding URLs: for each URL in apis.txt (grep '/api' from Aends.txt), curl it and validate with jq (is_valid_json: echo "$1" | jq . >/dev/null 2>&1) - collect every endpoint returning valid JSON.
7. The JSON filter surfaces more leaks: full addresses, zip codes, SSNs, settings configuration - two IDORs total, $1,500.
8. Technique: (1) the ?classKey=/settings?classKey= unauthenticated API pattern is prime IDOR surface; (2) a curl+jq valid-JSON filter over harvested /api paths quickly separates data-returning endpoints from 404s and static text - run it on every engagement's endpoint list; (3) none of this needs a PC - VPS over Termux suffices.

Root cause: Unauthenticated API endpoints key user data on an enumerable classKey parameter, and the JSON-response filter over harvested paths reveals multiple such endpoints leaking PII including SSNs.

> Source: https://medium.com/@zack0x01_/how-i-found-2-idors-on-my-phone-and-made-1-500-8b088f5b28db

---

## SOC subcontractor tenant - avatar IDOR, SID-walking document enumeration, DLL-string Azure creds

**Target:** REDACTED French SOC provider (single tenant shared by ~100k customers/partners/subcontractors)

**Severity/Bounty:** multiple findings, responsible disclosure (fixed after follow-ups)

1. Context: customer accounts are synced into the subcontractor's tenant (no B2B/SSO - separate passwords), so every customer account can reach the subcontractor's internal apps; a limited-but-huge user base (~100k accounts) can exploit everything below.
2. Finding 1 - incident platform (JIRA-based): profile pictures are fetchable by ID - https://incidentplatform.redacted.com/secure/useravatar?ownerId=JIRAUSER12345 - basic IDOR over all tenants' users (faces of other customers' staff = GDPR breach).
3. Finding 2 - Integrify workflow instance: a people-search/directory feature and a second API endpoint enumerate users (94k + 50k users - employees, partners, subcontractors, customers).
4. Attachment mechanism: comment API returns JSON with attachment SIDs but no URL; a documented API endpoint redirects to the download: /rest-service/files/stream/?owner_sid=<instance>&owner_type=instance&object_sid=<file>&object_type=comment (an undocumented second endpoint behaves the same - two entry points).
5. Instance enumeration: the API exposes all instances where the current user has monitor permissions - 112k instances total; write a short script iterating instances, collecting comment attachments (subject/date/name/SID to CSV) and downloading each file via the stream endpoint.
6. Result on only 30 instances: ~50 documents (PDF/XLSX/MSG/DOCX) containing other customers' and partners' business data; non-attachment instance files are downloadable via another documented endpoint - even more files.
7. Finding 3 - a subdomain with a directory listing: identity-related folders (SSO/SAML); a compiled C# project exposed under obj/Release/*.dll and obj/Debug/*.dll; run strings over the DLL - a VALID Azure AD (Entra ID) Service Principal credential set appears (tenant ID, client ID, secret).
8. Validate with az login --service-principal -u <clientID> -p <secret> --tenant <tenantID> --allow-no-subscriptions; impact was limited here (related web app unreachable, no subscriptions/directory permissions) but the credentials were live.
9. Technique: (1) subcontractor/shared-tenant platforms make cross-customer IDOR the default threat model - test every object reference against another customer; (2) when APIs return opaque SIDs instead of URLs, find the SID-to-URL resolver endpoint and walk it in bulk; (3) exposed compiled binaries (obj/Debug DLLs in directory listings) are credential mines - always run strings on them; (4) disclosure hygiene: report to security@ if it exists, else hunt for a contact while continuing to test what you already found.

Root cause: A single shared tenant with per-customer accounts lacked object-level authorization between customers: avatar IDs, user directories, instance/attachment SIDs and exposed build artifacts were all readable cross-tenant, ultimately leaking business documents and valid Azure service-principal credentials.

> Source: https://theclemvp.medium.com/bug-bounty-cybersecurity-subcontractor-exposes-business-data-to-other-customers-d8e1a011ff4b

---

## Prefix-validated xmlpath - your own ID, then ../ into the victim's design

**Target:** design-and-print e-commerce platform (HackerOne)

**Severity/Bounty:** accepted (broken access control)

1. The platform lets users create personalized product designs and purchase the printed items.
2. Load one of YOUR designs and observe the request: GET /ucd/ucd.php?action=load&xmlpath=/files/cart_items/<category_id>/<design_id>/UCD.xml
3. Swap <design_id> for another user's design ID directly - the server responds 403: an authorization check exists.
4. Bypass it with the owned-prefix + traversal shape: xmlpath=/files/cart_items/<category_id>/<YOUR_design_id>/../<VICTIM_design_id>/UCD.xml - keep your own design ID (the part the check validates) and walk out of your directory with ../ into the victim's.
5. The server returns the victim's UCD.xml design - arbitrary read of any user's design.
6. Report with the victim-account proof (second test account you own); accepted as broken access control.
7. Technique: (1) when a direct ID swap gets 403, the check often validates only a PREFIX or the leading path segment - append /../ after your own valid ID and re-request; (2) file-loading endpoints with xmlpath/filepath parameters are the classic home of this pattern (check-on-string, not check-on-canonical-path); (3) always run the pair test (your ID, victim ID, your-ID+traversal) before concluding an endpoint is protected.

Root cause: The authorization check validated only the user-owned design ID prefix of the xmlpath string without canonicalizing the path, allowing ../ traversal after the validated prefix to read other users' design files.

> Source: https://medium.com/@rifqihz/bounty-weekend-view-any-user-design-with-simple-path-traversal-idor-5fe0f59f56a6

---

## Token-oracle chain - predictable numeric ID maps to the order-code that unlocks PII

**Target:** F&B e-commerce platform serving 10,000+ restaurants (no bug bounty program; reported to CTO)

**Severity/Bounty:** critical - hundreds of thousands of customer PII records (rewarded)

1. While ordering food online, notice the restaurant runs on a third-party e-commerce platform that manages online ordering and payouts for 10,000+ restaurants.
2. Find the site's main.js and run it through LinkFinder (github.com/GerbenJavado/LinkFinder) to extract API endpoints and parameters from the JavaScript.
3. Spot an UNAUTHENTICATED API: /api/order/ordercode/<order_code> - it returns order PII, but the order code is an unpredictable string (e.g. ac40fDA462xJ6), so it cannot be enumerated directly.
4. Keep mining the LinkFinder output: a SECOND endpoint accepts a plain NUMERIC id (e.g. 3852340) and returns the corresponding order_code.
5. Chain them: iterate numeric IDs -> obtain order_code -> call the order-code endpoint -> full customer PII: name, phone number, house address, delivery rider's name and phone, email ID, bill data, and IP address.
6. Demonstrate scale: hundreds of thousands of customer records reachable with no authentication.
7. No bug bounty program existed - report directly to the CTO; fixed quickly and rewarded.
8. Technique: (1) when the object identifier is an unpredictable token, hunt for a sibling endpoint that TRANSLATES a predictable identifier into that token (numeric order id -> order code, user id -> public token) - the translation endpoint is the oracle that makes the token endpoint enumerable; (2) LinkFinder on the main bundle is the fastest way to surface both halves of such chains; (3) platforms serving thousands of tenant businesses amplify every access-control flaw by tenant count - state that multiplier in the report; (4) no program does not mean no reward: reporting to the CTO directly still paid.

Root cause: Two unauthenticated API endpoints together allowed enumeration of sequential numeric order IDs to obtain unpredictable order codes, which then disclosed arbitrary customers' full PII - access control was missing on both endpoints.

> Source: https://renganathanofficial.medium.com/securing-10-000-restaurants-customer-pii-data-60013c9b44dc

---

## Embedded submission form UUID swap - private program data from HackerOne's own GraphQL

**Target:** hackerone.com (embedded submission form feature; limited-disclosure private program affected)

**Severity/Bounty:** Low (3.7) upgraded to Medium (4.4); $2,500

1. Context: HackerOne programs can embed the platform's submission form on their own sites; each embedded form is identified by a UUID.
2. The form page calls POST /graphql?embedded_submission_form_uuid=<UUID> on hackerone.com with operationName EmbeddedSubmissionPage (variables: uuid, product_area, product_feature) - the query returns the embedded_submission_form object including the team block: handle, name, abuse flag, offers_bounties, report_submission_form_intro, customized_report_template and more.
3. The IDOR: replace the UUID in the query with ANOTHER program's embedded-form UUID - the response returns that program's data with no relationship check between the caller and the program.
4. Leaked per the report: the private program's intro text, response efficiency percentage, and structured scopes.
5. Reported to HackerOne as improper access control (IDOR); severity graded Low 3.7 then Medium 4.4; bounty $2,500.
6. Technique: (1) platform features that expose program metadata by UUID (embedded forms, widgets, report embeds) frequently authorize on UUID knowledge alone - UUID-swap every one of them, including on the bug-bounty PLATFORM itself (platforms are programs too, and they pay); (2) find the GraphQL operation in the embedded page's network traffic - operation names mirror the feature (EmbeddedSubmissionPage); (3) 'private program metadata' (scope, response efficiency, templates) is a paid severity class on the platform because it leaks what programs deliberately keep unpublished.

Root cause: The EmbeddedSubmissionPage GraphQL query authorized access on knowledge of the embedded-form UUID alone, without verifying the requester's relationship to the owning program, allowing cross-program retrieval of private program configuration data.

> Source: https://medium.com/pinoywhitehat/idor-on-hackerone-embedded-submission-form-9e59c6f044b3

---

## Google Ads batchexecute f.req - CID/BID swap in the RPC payload views and deletes victim data

**Target:** ads.google.com (Google VRP; Indonesian write-up)

**Severity/Bounty:** P3 upgraded to P2-S2; bounty awarded; fixed

1. Map the target: Google Ads manages advertisers' campaigns; sensitive worker/employee data is attached to each customer account (cid) and sub-account (bid).
2. Capture the data-viewing RPC in Burp: POST https://ads.google.com/_/GhsUi/data/batchexecute with content-type application/x-www-form-urlencoded and the body parameter f.req= containing a nested JSON-RPC structure: f.req=[[['gBU0of','[[cid,bid,9999999999],[...payload...]]',null,'generic']]] - the RPC identifier here is gBU0of.
3. The IDOR (view): replace cid and bid in the f.req payload with the VICTIM's values - the batchexecute response returns the victim's worker/employee data with no authorization check on the caller.
4. Victim identifier discovery: harvest victim cid/bid values from archived URLs - query the Wayback CDX API for the target's pages (web.archive.org/cdx/search/cdx?url=<target>/*&output=text&fl=original&collapse=urlkey) - archived URLs carry the identifiers.
5. The IDOR (delete): in the same f.req structure, the employee record carries a 6-digit employee-id - iterate it (the author enumerated several, e.g. 637395, 115696) and null out the surrounding fields in the payload; sending the modified RPC DELETES the victim's worker/employee data remotely.
6. Both PoCs reproduce as plain curl requests to the batchexecute endpoint with the crafted f.req body (URL-encoded).
7. Reported to Google VRP: triaged, accepted P3-S3, upgraded to P2-S2 with the added deletion PoC, bounty awarded, fixed.
8. Technique: (1) Google's internal RPC format (batchexecute with f.req= nested JSON) puts the authorization-relevant identifiers INSIDE a serialized payload where they are easy to miss - decode f.req, swap every identifier, re-encode; (2) write-oriented RPCs (delete, update) are as testable as reads - enumerate the internal record ids (employee-id) in the payload and null the neighbors; (3) when object identifiers are not guessable, archived copies of the target's pages (Wayback CDX) routinely leak them - victim-id discovery is a separate step from the IDOR itself; (4) severity upgrades come from adding the destructive PoC to an existing accepted report.

Root cause: The Google Ads batchexecute RPC authorized data operations on the cid/bid identifiers embedded in the f.req payload without verifying the caller's relationship to those accounts, allowing arbitrary viewing and deletion of other advertisers' worker and employee records.

> Source: https://medium.com/@anvilleofficial/vrp-idor-menghapus-dan-melihat-data-korban-a9e1f8978798

---

## The QR code is the ID - physically public identifiers as object references

**Target:** digital-payments company (Android merchant app)

**Severity/Bounty:** critical; exceptional bounty from a no-bounty company

1. Bypass the Android app's SSL verification to capture its API traffic; explore the merchant app and log every GET/POST carrying data.
2. The QR-details call stands out: GET https://<api>/api/.../ABCQR123/details - the merchant's QR code string is the object identifier.
3. Change the QR identifier to another value (ABCQR123 -> ABCQR456): the response returns another merchant's registered phone number, email, residence address and other confidential details - no ownership check.
4. Verify with ground truth: visit a nearby supermarket using the same QR payment system, photograph the checkout QR code, note the merchant QR numbers form an ascending sequence, and replay the photographed code through the API - the store owner's data comes back.
5. Report with the PoC; the company fixed it in ~20 days and paid an exceptional bounty despite having no bounty program.
6. Technique: (1) QR codes are PRINTED PUBLIC identifiers - any API that uses the QR string (or its decoded merchant ID) as the object reference has no secret in the reference at all; (2) merchant/table/room/booking codes that are physically displayed everywhere are enumerable by design - fuzz their format from one captured sample; (3) physical-world verification (photograph a real code, confirm the leaked data belongs to that store) turns a guess into owner-side proof; (4) mobile payment apps hide their APIs behind SSL pinning - the pinning bypass is the entry ticket to this class.

Root cause: The QR-details API used the merchant's QR code identifier as the object reference with no authorization check, exposing any merchant's PII to anyone who could guess or photograph a QR string - identifiers that are public by design cannot serve as access controls.

> Source: https://medium.com/@cy3erbeast/the-looming-threat-how-an-idor-vulnerability-could-have-exposed-millions-of-merchants-details-f488725489a0

---

## AI-summary artifacts at predictable paths + quota-exhaustion error leaking filenames - chaining three weak IDORs into full document exfiltration

**Target:** private bug bounty program (target.tld / api-*.target.tld; AI resume analysis, RBAC, collaborative docs)

**Severity/Bounty:** bounty awarded (full document exfiltration chain)

1. Bug 1 - IDOR on AI summary artifacts: "Summarize with AI" writes a PDF copy of any uploaded doc to /storage/uploads/summaries/<fixed-prefix><userId>/<original-filename>.pdf - fixed prefix, incremental user ID, and the ORIGINAL filename preserved with .pdf forced. An attacker (id 1235) can curl a victim's (id 1234) summary - if the filename is known (direct fuzzing is blocked by rate limits).
2. Bug 2 - BAC on settings: POST /api/user/settings/auto-summarize takes userId in the body - flip it to the VICTIM's id and enable auto-summarize on their account: every doc they upload gets a summary written to the predictable path, no victim interaction needed.
3. Bug 3 - filename disclosure through quota exhaustion: the summarize request consumes AI tokens and carries a changeable userId; when a user's tokens are exhausted the error response LISTS ALL THEIR FILENAMES ("Cannot continue using AI for following files: [project_proposal.pdf, financial_report.docx, ...]"). Burn the victim's tokens through the BAC'd summarize request and harvest the filename list from the error.
4. Bootstrap problem: burning tokens requires one known filename - solved by an onboarding quirk: users who click "Skip" on the tutorial are assigned userguide.pdf, a universally-known filename; only "Skip" users are vulnerable.
5. Full chain: enable auto-summarize for the victim (Bug 2) -> summarize their userguide.pdf to start burning tokens (BAC on the summarize action) -> the token-exhaustion error leaks every filename (Bug 3) -> substitute each filename into the summary IDOR URL (Bug 1) -> download all the victim's document summaries.
6. Technique: (1) AI features create NEW artifacts derived from user files - the derivative artifact (summary, thumbnail, export) often lands at a DIFFERENT, more predictable path than the UUID-named original and reuses the original filename: map every generated artifact's naming scheme; (2) quota/resource-exhaustion errors are enumeration oracles - when a limit is hit, the error frequently NAMES every remaining or affected resource; burn the quota (through a BAC'd action if needed) and read the list; (3) check whether quota-consuming actions and settings toggles validate the userId they act on - each is individually minor but they are the levers of the chain; (4) known-filename bootstraps: onboarding/tutorial artifacts (userguide.pdf, welcome.docx) provide the initial known filename that starts a guessing-free chain; (5) when fuzzing is rate-limit-blocked, do not report the bare IDOR - hunt for a disclosure oracle that yields the names instead.

Root cause: AI-generated summary files were stored at predictable paths (fixed prefix + incremental user ID + original filename) with no access check, while the settings toggle and the summarize action both accepted arbitrary userIds without ownership validation, and the token-exhaustion error message disclosed the full list of a user's document filenames - together turning three low-severity flaws into full document exfiltration.

> Source: https://medium.com/@remmy9/my-therapist-said-tiny-problems-dont-matter-these-vulnerability-chains-proved-me-wrong-6a963c77217d

---

## Error-named missing parameter probed as a custom HEADER - User-Id header enumeration leaks PII and live session tokens

**Target:** private + public HackerOne programs sharing one CMS (retail chain with PH/TH/HK branches)

**Severity/Bounty:** $15,000 total ($5,000 + $10,000 after cross-program appeal; CMS full control)

1. Follow error messages to hidden parameters: an endpoint errored "GET_USER_INFO: Error code (17) - User id is missing" but no User-Id parameter existed anywhere in the request - probe the value as a custom HEADER (User-Id: null); a DIFFERENT error ("User Id format is incorrect") proves the server reads that header.
2. Enumerate the header (Intruder, User-Id: 1-1000): valid IDs return full PII (emails, phones, names, addresses) - sequential user IDs, unauthenticated.
3. Bypass the Akamai rate-block (403 "too many requests") with Burp's IP Rotate extension (SOCKS egress rotation) to continue the enumeration.
4. Re-read the harvested responses for more than PII: they contained accessToken and refreshToken values - live session material for the enumerated users.
5. Chain to login: submit random credentials at the login page, then swap the "Invalid credentials" response with a harvested response containing the tokens - the server proceeds to the OTP form.
6. Flip the OTP gate: the OTP form is guarded by a response parameter "needOTP": true - modify the response to "needOTP": false and land directly on the CMS dashboard with full content control (prices, products, deletions) across all branches.
7. Escalate across programs: the same CMS powered a second, public program's domain - demonstrate impact there (fake products, price changes, stored XSS), submit a VIDEO PoC when the triager cannot reproduce, and appeal for the cross-program tier.
8. Technique: (1) when an error names a missing parameter that does not exist in the request, probe it as a custom HEADER - header-based object references (User-Id, X-User-Id, Account-Id) enumerate exactly like ID params but escape parameter-focused testing; (2) the null-probe (User-Id: null) elicits a format error that confirms the header is actually read; (3) enumeration responses sometimes carry live session tokens alongside PII - always re-read harvests for auth material before reporting them as PII-only; (4) response-swapping with a harvested token-bearing body is the login bridge when the client trusts response state; (5) when a triager cannot reproduce, record a video PoC - it unblocks triage; (6) shared CMS/backends across programs: demonstrated impact on the higher-bounty program's assets justifies appealing the tier.

Root cause: The user-info endpoint trusted a client-supplied User-Id header for object selection with no authentication or authorization, returned live access/refresh tokens alongside PII, and the login flow trusted client-side response state (token-bearing body swap, needOTP flag) instead of server-side verification.

> Source: https://stevenfloresca.medium.com/global-cms-chaos-how-i-scored-a-15-000-bounty-across-two-programs-b535d1f0b888

---

## CRUD clean, share-link creation broken - swap the object ID in the create-share request

**Target:** Facebook Business Manager - Campaign Planner (Meta bug bounty; $5,375 awarded; PoC video in source)

**Severity/Bounty:** share links minted for other users' private campaign plans; $5,375 bounty

1. Map the service tree first: from the main application, enumerate every node and sub-node - Facebook Business Manager contains a Campaign Planner sub-application.
2. Test the main CRUD battery on the object type (campaign plans) with two accounts: create, read, update, delete were all properly authorization-checked - do NOT stop here.
3. Enumerate the SUB-SERVICES of the same object type: the Campaign Planner has a separate sharing service that CREATES share links for a plan.
4. Capture the share-link-creation request from account A's own plan, swap the campaign plan ID for account B's plan ID, and send: the endpoint returns a valid share link pointing at B's private plan.
5. Technique: (1) when CRUD on an object is clean, the sibling MUTATIONS (share/export/duplicate/copy/preview/print) often were built by a different team or later sprint and miss the ownership check - walk every operation that TAKES the object ID, not just the canonical four; (2) the share-link creation is the high-value sibling because the OUTPUT is a bearer capability: a link that renders the object's contents to whoever holds it, so the IDOR converts into read access for anyone you send the link to; (3) impact framing for triage: unauthorized disclosure of business planning data (budgets, strategies) of any Business Manager entity whose plan ID you can obtain - IDs are exposed in responses, exports, or are sequential/guessable; (4) PoC hygiene: record the two-account demo (own ID -> 200 with link, victim ID -> 200 with link to victim plan) as a video for the report.

Root cause: The share-link-creation sub-service accepted any campaign plan ID without verifying that the requesting session owned (or had access to) the referenced plan, while the main CRUD endpoints on the same object type enforced ownership correctly.

> Source: https://medium.com/@muriarfad/5375-bounty-idor-creating-a-share-link-for-any-campaign-planner-in-facebook-business-03f0994d4d16

---

## Pending-invitation scope capture: invite a foreign user, then modify their account BEFORE they accept

**Target:** three interconnected web apps (project management / team collaboration / time tracking) sharing one account system; HackerOne program; rewarded, fixed

**Severity/Bounty:** modification of ANY user's account across all three applications knowing only their email; no victim interaction

1. Start from the locked-field bypass: the profile editor UI only allows editing bio/public fields, but the captured PUT /users/me body carries the locked fields too (name, email, title, phone...) - resending with modified locked values is accepted, because the restriction is UI-only (the central account-management system is supposed to own those fields).
2. Swap the path to the ID form: PUT /users/{my_account_id} also works for self.
3. Map the tenant scoping: PUT/PATCH /users/{other_id} returns FORBIDDEN cross-tenant, but WORKS for other users inside your own company when you hold admin/owner role (internal privilege escalation from low-privilege is blocked; admin/owner can edit anyone in-tenant including other admins and the owner).
4. Capture the pending-invitation window: send an INVITATION to a victim's email (a user belonging to ANOTHER company) - the invitation API response returns their user ID immediately, and while the invitation is PENDING (not accepted), the tenant-scoped modification endpoints treat their account as within YOUR reach: PATCH /users/{victim_id} succeeds.
5. Confirm cross-application propagation: because all three apps share the account system, the modified fields reflect instantly across every application.
6. Technique: (1) the invitation is the scope transfer - a pending invitee's account enters the inviter's tenant authorization scope BEFORE any acceptance, so invite-then-modify beats waiting; (2) the victim's ID arrives in the invitation API response itself (no interaction, no enumeration needed); (3) escalation ladder discipline: a self-only locked-field bypass looked P5 - walking it through the ID-form, the in-tenant role rules, and the pending-invite window turned it into cross-company account modification; (4) the author later found the same pattern in multiple other programs - check every multi-app platform with a shared account system and per-tenant admin scoping.

Root cause: Tenant authorization was evaluated against the inviter's company for any account with a pending invitation to it, and the profile-update endpoints accepted UI-locked fields directly, so inviting a victim transferred their account into the attacker's modifiable scope without their consent.

> Source: https://medium.com/@Alharbe0/from-simple-restriction-bypass-to-internal-privilege-escalation-to-high-impact-idor-e7b8366ac70d

---

## Race the victim to a one-time registration endpoint: enumerate invite UUIDs via a role-mismatched GraphQL query, then claim the signup step first

**Target:** organization management platform (roles: Owner/Admin/Developer/Team Member; invite-by-email signup flow); initially NA, escalated to a real attack vector

**Severity/Bounty:** attacker blocks invited victims from ever completing signup (persistent denial of access) and controls their profile data before first login

1. Find the one-time endpoint: after an invited user clicks the email link, profile completion goes to POST /users/{uuid}/register - the ONLY non-GraphQL request in the flow. Substituting another user's uuid WORKS, but the endpoint is one-time (only fresh registrations) - on its own this graded NA (uuid unguessable, registration window tiny).
2. Hunt the ID source with a role-mismatch probe: a specific GraphQL query returns each member's email, role, and UUID - it is surfaced to Owner accounts, but replaying it with a LOW-PRIVILEGE member's JWT still succeeds (the query's authorization was UI-level, not server-enforced). Any member can enumerate every UUID including newly invited ones.
3. Build the race: poll the GraphQL member list on an interval (a simple Python script every 5 minutes, diffing the response for new UUIDs) to detect a new invite the moment it appears.
4. Claim the registration first: when a new invited UUID appears, immediately send the forged POST /users/{new_uuid}/register - before the victim clicks their link. The one-time flag is consumed by the attacker's request.
5. Observe the two impacts: the victim's own registration now fails ('uuid already used') = persistent denial of signup; and because the PASSWORD is set in a later step, the attacker's registration request controls the victim's profile fields before they ever log in.
6. Technique: (1) an unguessable-ID IDOR is not dead - the missing piece is usually an ID-disclosure channel elsewhere in the app (here a GraphQL query whose authz was enforced only in the UI); (2) one-time/tokenized endpoints are RACEABLE - whoever arrives first consumes the claim, converting a timing nuisance into a denial-of-service on the signup flow; (3) the order of the registration steps matters: fields set BEFORE the password step are attacker-controllable in a claim race; (4) the NA-to-valid escalation came entirely from demonstrating the realistic attack chain - keep pushing impact before reporting.

Root cause: The registration endpoint consumed the one-time uuid without verifying the requester was the invited recipient, and the GraphQL member query disclosed all member UUIDs to any low-privilege token - together allowing an attacker to claim any invited user's registration step first.

> Source: https://medium.com/@mhmodgm54/idor-in-invitation-flow-leads-to-denial-of-signup-and-account-manipulation-98c51e0dd942

---

## Cross-breed link templates: substitute a reset token into the registration-verification path grammar and walk the ../ segments to a victim's numeric ID

**Target:** European Union official website (<redacted>.europa.eu subdomain); acknowledged by CERT-EU responsible vulnerability disclosure program

**Severity/Bounty:** leaks the victim's email local-part and confirms account existence for any 6-digit numeric ID; chained with the unverified email change, enables targeted pre-claiming of victim emails (denial of signup) and multiple-accounts-per-email

1. Collect the platform's link grammars: register an account (verification link: <host>/registration/../<numeric_id>/../<verification_token>), then trigger a password reset (link: <host>/.../<reset_token>). Note the app's routing uses ../ as a SEGMENT SEPARATOR inside its own link structure (not filesystem traversal).
2. Cross-breed the templates: take the registration-verification URL and substitute the password-reset's <reset_token> for the <verification_token>, while logged in to your own account - the server accepts a token from a DIFFERENT flow in the verification path.
3. Walk the ID: modify the <numeric_id> (6-digit, brute-forceable) to the victim's - the crafted URL <host>/registration/../<victim_id>/../<reset_token> returns the victim account's personal information (email local-part = the portion before @, plus account existence confirmation).
4. Chain into the email-update flaw: the account-settings page (<host>/login-details) allows changing the registered email to ANY arbitrary address with NO verification link - associate a victim's email with the attacker account.
5. Exploit the pre-claim: victims who later try to register with their legitimate email are blocked (email already linked) = denial of signup / preemptive account claim on unregistered addresses.
6. Test the uniqueness restriction: register MULTIPLE attacker accounts and link them all to the SAME victim email - the one-email-one-account restriction is bypassable, so several attacker accounts can hold the victim's identity.
7. Technique: (1) link templates are mix-and-match - collect EVERY emailed/internal URL grammar the platform produces (verification, reset, invite, unsubscribe, share) and cross-substitute their tokens; a token validated against one flow's table may be accepted by another's handler; (2) ../ segments in an app's OWN link grammar are ID walkways - each ../<id>/ position is a candidate for swapping in other users' numeric IDs; (3) short numeric IDs (5-6 digits) make the walk brute-forceable; (4) the PII yielded (email local-part) is exactly the input needed for targeted email-pre-claim attacks; (5) when reporting to CERT-EU-style programs, the chain (PII leak + unverified email change + uniqueness bypass) reads as one targeted-attack narrative.

Root cause: The verification-link handler resolved accounts by the numeric ID embedded in the URL without checking that the supplied token belonged to that account or flow, and the email-update function changed the registered address without sending a verification link or enforcing per-email uniqueness.

> Source: https://medium.com/@vashuvats/the-art-of-crafting-malicious-urls-idor-meets-email-verification-bypass-9104fce05a1e
