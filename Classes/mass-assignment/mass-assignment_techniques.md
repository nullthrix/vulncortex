# Mass Assignment — Techniques

10 step-by-step write-ups.

## Finding Mass Assignment

**Target:** N/A (reference: HACKTRICKS)

Look for self-service endpoints that create or update objects:
- `PUT/PATCH /api/users/{id}`
- `PATCH /me`, `PUT /profile`
- `PUT /api/orders/{id}`
- `POST /api/checkout`
- GraphQL mutations such as `updateProfile`, `editUser`, `saveCart`, `completeCheckout`

Heuristics indicating mass assignment:
- The response echoes server-managed fields (e.g., `roles`, `status`, `isAdmin`, `permissions`, `ownerId`, `tenantId`) even when you didn’t send them.
- Client bundles contain role names/IDs or other privileged attribute names used throughout the app (`admin`, `staff`, `moderator`, `internal flags`), hinting bindable schema.
- Backend serializers accept unknown fields without rejecting them.
- Validation errors reveal hidden property names or expected types after you submit additional JSON keys.
- The same object is returned by both a read route and an update route, but the update UI only edits a small subset of fields.

Quick test flow:
1) Perform a normal update with only safe fields and observe the full JSON response structure (this leaks the schema).
2) Repeat the update including a crafted privileged field in the body. If the response persists the change, you likely have mass assignment.
3) If the app rejects the key, try the same idea with nested objects, arrays, alternate casing, or partial-update verbs (`PATCH`, JSON Merge Patch, GraphQL mutations).

Example baseline update revealing schema:
```http
PUT /api/users/12934 HTTP/1.1
Host: target.example
Content-Type: application/json

{
  "id": 12934,
  "email": "user@example.com",
  "firstName": "Sam",
  "lastName": "Curry"
}
```
Response hints at privileged fields:
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 12934,
  "email": "user@example.com",
  "firstName": "Sam",
  "lastName": "Curry",
  "roles": null,
  "status": "ACTIVATED",
  "filters": []
}
```

Useful high-impact property classes to test:
- **Privilege / trust flags**: `role`, `roles`, `isAdmin`, `permissions`, `verified`, `emailVerified`, `kycStatus`
- **Ownership / tenant pivots**: `ownerId`, `organizationId`, `tenantId`, `accountId`, `userId`
- **Business logic knobs**: `price`, `discount`, `credit`, `balance`, `limit`, `refundAmount`, `status`
- **Backend processing fields**: `templateId`, `conversionParams`, `exportFormat`, `webhookUrl`, `filePath`

Quick response-schema diffing from the CLI:
```bash
curl -s https://target.example/api/users/12934 -H "Authorization: Bearer $TOKEN" | jq -r 'paths(scalars) | map(tostring) | join(".")' | sort -u
```
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Hidden-Field Recon Beyond the Obvious

**Target:** N/A (reference: HACKTRICKS)

1. Inspect minified JS bundles for role strings and model names; source maps may reveal DTO shapes.
2. Look for arrays/maps of roles, permissions, feature flags, workflow states, and checkout objects. Build payloads matching the exact property names and nesting.
3. Compare **GET** responses with **POST/PUT/PATCH** request bodies. If the response object contains `discount`, `credit`, `role`, `status`, or nested `internal` objects not present in the request, try replaying them in the write request.
4. Fetch machine-readable API docs if present (`/swagger.json`, `/v2/api-docs`, `/openapi.json`, GraphQL introspection). Hidden fields often appear in schemas even when the frontend never sends them.
5. Use error oracles: sending an unexpected key with the wrong type can reveal whether the server actually tried to bind it.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Mass Assignment — Adding userType=admin to the Profile Update Grants Admin

**Target:** eyeglasses e-commerce site

1. Register, log in, and capture the edit-profile request in Burp.
2. Notice the profile response contains a `userType` field.
3. Add `"userType":"admin"` to the JSON profile-update body and forward the request.
4. Confirm the response reflects the new role, then locate the admin panel (the author found it on the `admin.` subdomain).
5. If `admin` is rejected, try other role strings (`owner`, `superadmin`); unknown values were silently blanked, revealing server-side role validation.
Root cause: The profile-update handler bound every JSON field to the user model (mass assignment), so a client-supplied userType was persisted and escalated the account's role.

> Source: https://medium.com/@khode4li/eyeglass-adventures-from-typos-to-admin-access-a-hackers-tale-0a3149acd6e9

---

## Mass assignment on the profile endpoint leading to pre-account takeover

**Target:** Private bug bounty program (API, under development)

**Severity/Bounty:** Not stated (pre-ATO)

1. The profile update endpoint only exposes Name; Email edit and Profile Photo are restricted in the UI.
2. Send the update request with extra JSON fields appended (`is_Admin`, `email`, `new_password`, `is_verified`).
3. The response/next login shows the extra fields were applied.
4. Set the email to a victim's address (or set a password) to pre-take over the account.
Root cause: The API binds the whole request body to the user model without an allowlist, so fields the UI hides are still writable by the client.

> Source: https://medium.com/@cyberali/mass-assignment-leading-to-pre-account-takeover-13041280a0d9

---

## Adding role=admin to the registration request of an NFT marketplace's admin subdomain

**Target:** corgistudio.io (Cronos NFT marketplace)

**Severity/Bounty:** USD 200

1. Inspect the marketplace front end for hardcoded credentials, then probe objects for IDOR - both are clean here.
2. Run subdomain enumeration; an `admin.` subdomain turns up and serves a user-registration form.
3. Register an account on the admin subdomain and try to log in - it fails with "forbidden resource".
4. Register again with the browser network tab open: the request body contains a `role` field.
5. Copy the request as cURL, change/add the role value to an admin role, and replay it from Postman.
6. Log in with the new account - the admin panel opens. From there you can edit NFTs/collections and redirect rewards to your own address.
7. Report the mass assignment on the registration endpoint; fixed in three days.
Root cause: The registration endpoint binds client-supplied fields straight onto the user record, so sending a role in the request body creates an administrator account.

> Source: https://aminudin.medium.com/role-modification-registering-user-as-an-admin-10140b985382

---

## Adding email_verified:true to the signup request bypassed the email-verification gate

**Target:** Private program - dashboard.target.com /endpoints/users/register

**Severity/Bounty:** Low (reported Medium, downgraded)

1. Capture the registration request: `POST /endpoints/users/register` with `{"email_address":..., "password":..., "is_trial":true, "ga_client_id":..., "grecaptcha_token":...}`.
2. The response echoes the created user object - read every field it returns, including verification flags.
3. Add `"email_verified": true` to the request body and send it.
4. The server binds the field onto the user record: the account is confirmed without ever clicking the activation link.
5. The dashboard opens immediately with every feature - no "please verify" gate.
6. Report the mass assignment; accepted (downgraded to Low) and paid a small bounty.
Root cause: The registration endpoint binds the whole client-supplied JSON onto the user record, so a verification flag sent by the client is trusted and the email-verification step is skipped.

> Source: https://medium.com/@bag0zathev2/easy-via-api-params-manipulation-leading-to-bypassing-the-email-verification-block-a45dad2db60c

---

## A Marketer's own profile update accepted `role_id=1`, and the refresh showed the Super Admin dashboard

**Target:** Client web app with role-based invitations

**Severity/Bounty:** Critical privilege escalation (bounty not stated)

1. Create an Administrator account and invite a second account with the lowest role (Marketer); accept the invite in a separate browser profile.
2. In the low-privileged session open profile edit and capture `POST /user-management/update/<own id>`: the body carries the profile fields plus `role_id`.
3. Set `role_id` to `1` (try the other small integers/observed role IDs) and send the request unchanged otherwise.
4. Refresh the low-privileged session: the dashboard becomes the Super Admin dashboard, proving the server applied the role from the request body.
5. Verify with an admin-only action (create/delete a user), then restore the role and report the client-controlled `role_id`.
6. Repeat on the invite/create endpoints and against another user's id to see whether the same body also escalates other accounts.
Root cause: The profile-update endpoint bound every field from the request body, including `role_id`, without filtering it against the caller's privileges.

> Source: https://infosecwriteups.com/privilege-escalation-to-super-admin-22cb6a09c1d9

---

## Registration accepted `kyc_verified`, `phone_verified` and `email_verified` straight from the request body

**Target:** Currency trading platform (private program)

**Severity/Bounty:** High (KYC verification bypass)

1. Register a user and watch the traffic: right after the signup a request fetches `/userinfo`, whose response shows the flags `email_verified: false`, `phone_verified: false`, `kyc_verified: false`.
2. The platform is a currency exchange: buying and selling is only allowed after identity verification, so those flags are the gate.
3. Register again, this time adding the flags to the registration JSON yourself: `{"name":"hacker","phone_no":"1234","passwd":"...","confirm_passwd":"...","email_verified":"true","phone_verified":"true","kyc_verified":"true"}` - the server accepts the extra fields and answers 200.
4. The new account is created already verified: the KYC step is skipped entirely, so the trader can use the platform without any identity check.
5. Report with the two registration requests side by side. The fix is an allow-list of bindable fields on the registration DTO - verification flags are server-set, never client-set.
Root cause: The registration handler bound every field from the request body, so a client could set the e-mail, phone and KYC verification flags itself and skip the identity-verification step.

> Source: https://larebsec.medium.com/verification-bypass-via-mass-assignment-25707e210a42

---

## ARMember CVE-2023-51356: a `role` key in the profile update was written straight into the user meta

**Target:** WordPress ARMember membership plugin <= 4.0.10

**Severity/Bounty:** CVE-2023-51356 - authenticated privilege escalation

1. Log in as an ordinary member and open the edit-profile form; submit it and capture the request.
2. The handler in `wp-content/plugins/armember-membership/core/classes/class.arm_member_forms.php` takes the posted data, builds `$update_data` for `wp_update_user()` and then runs `do_action('arm_member_update_meta', $user_ID, $posted_data)`.
3. In that action the code looks for a `role` key in the submitted data and, if present, adds it to the key list that is written with `update_user_meta($user_ID, $key, $val)`.
4. Add `"role": "administrator"` to the profile-update body and send it: the server stores your own role as user meta, and the account is promoted.
5. Verify owner-side (reload the dashboard: the admin menu is there), then restore your own role and report.
6. The general rule: a profile-update endpoint must bind an allow-list of fields - never a key named `role`, `capabilities`, `user_level` or `prefix`, and never a key that the client can invent.
Root cause: The plugin's profile-update handler wrote every submitted key to user meta, including a `role` key, so a member could set their own role to administrator.

> Source: https://revan-ar.medium.com/cve-2023-51356-armember-4-0-10-authenticated-privilege-escalation-7e0c7fbe5a79

---

## Hidden type parameter in the signup - viewer account becomes super-admin

**Target:** mktgadt.example.com (marketing/ad subdomain, Bugcrowd)

**Severity/Bounty:** P1-triaged (fixed prior; P4 gesture bounty)

1. Enumerate subdomains (subfinder with API keys); a subdomain returns 404 with content - fuzz it anyway with FFUF for endpoints.
2. FFUF uncovers /_/audience/login - an admin login page that also offers CREATE ACCOUNT.
3. Register: the new account is a normal user with type=viewer and no privileges.
4. Inspect the signup request in Burp: a 'type' parameter is present in the request body.
5. Change the type value to admin (and super-admin) - the account is created with full admin privileges and the admin interface becomes visible.
6. Role ladder observed: super-admin (edit/delete/change privileges), admin (delete), editor (edit activity), viewer (view only). As super-admin you can edit any account's privilege.
7. Reported as P1, triaged in 5 minutes; the team had fixed it just prior but paid a P4 gesture bounty for the report quality.
8. Technique: registration endpoints that carry a role/type field in the request (even hidden or defaulted) are mass-assignment candidates - enumerate every role name the app's UI mentions.

Root cause: The signup endpoint binds the client-supplied 'type' parameter directly to the account's role without restricting which roles self-registration may assign.

> Source: https://0xebn-taimia.medium.com/broken-access-control-leads-to-take-admin-role-920e46d496b9
