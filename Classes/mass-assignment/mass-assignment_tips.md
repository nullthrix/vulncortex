# Mass Assignment — Tips

8 tips, payloads and methodology notes.

## Mass Assignment (CWE-915) – Privilege Escalation via Unsafe Model Binding

Mass assignment (a.k.a. insecure object binding / autobinding / over-posting) happens when an API/controller takes user-supplied JSON and directly binds it to a server-side model/entity without an explicit allow-list of fields. If privileged properties like roles, `isAdmin`, `status`, ownership fields, or backend-only processing options are bindable, any authenticated user can escalate privileges, tamper with protected state, or steer downstream code paths. This is a Broken Access Control issue (OWASP A01:2021). In API-centric applications it now fits neatly into **OWASP API3:2023 Broken Object Property Level Authorization (BOPLA)**, which merged the old API6:2019 Mass Assignment and API3:2019 Excessive Data Exposure categories. It commonly affects frameworks that support automatic binding of request bodies to data models (Rails, Laravel/Eloquent, Django forms/serializers, Spring/Jackson, ASP.NET model binding, Express/Mongoose, Sequelize, Go structs, FastAPI/Pydantic, etc.).

> Source: HackTricks

---

## Exploitation – Role Escalation via Mass Assignment

Once you know the bindable shape, include the privileged property in the same request. Example: set `roles` to `ADMIN` on your own user resource:

```http
PUT /api/users/12934 HTTP/1.1 Host: target.example Content-Type: application/json { "id": 12934, "email": "user@example.com", "firstName": "Sam", "lastName": "Curry", "roles": [ { "id": 1, "description": "ADMIN role", "name": "ADMIN" } ] }
```

If the response persists the role change, re-authenticate or refresh tokens/claims so the app issues an admin-context session and shows privileged UI/endpoints. Notes - Role identifiers and shapes are frequently enumerated from the client JS bundle or API docs. Search for strings like `roles`, `ADMIN`, `STAFF`, or numeric role IDs. - If tokens contain claims (e.g., JWT roles), a logout/login or token refresh is usually required to realize the new privileges. - Test create flows too (`POST /register`, `POST /users`, invite flows, support-ticket creation). Some apps reject `role` changes on edit but still accept them on object creation.

> Source: HackTricks

---

## High-Value Abuse Patterns

**Nested relation / tenant hijack** - Don’t stop at `role=admin`. In real APIs, reassigning `organizationId`, `accountId`, or `ownerId` is often more valuable because it can move your session, cart, invoice, API key, or ticket into another tenant. - Nested payloads are common: `{"profile":{"organizationId":7}}`, `{"order":{"owner":{"id":7}}}`, `{"user":{"team":{"id":1}}}`. **Business-flow tampering** - Checkout and billing APIs often return fields like `credit`, `chosen_discount`, `price`, `coupon`, `refundAmount`, or `approved`. If those properties can be echoed back inside the write request, you may get free purchases, over-refunds, or approval bypasses. - Partial-update routes are worth hammering because developers sometimes protect the main UI form but forget alternate JSON/API handlers. **Downstream exploit chaining** - Some mass-assignment bugs don’t end at privilege escalation. If you can set a backend-only processing option such as transcoding flags, template selectors, or webhook destinations, the impact can become command injection, SSRF, or arbitrary workflow execution. - A classic example is a video object exposing an internal conversion parameter field: modifying that …

> Source: HackTricks

---

## Framework Pitfalls and Secure Patterns

The vulnerability arises when frameworks bind `req.body` directly onto persistent entities. Below are common mistakes and minimal, secure patterns. **Node.js (Express + Mongoose)** Vulnerable: ```js // Any field in req.body (including roles/isAdmin) is persisted app.put('/api/users/:id', async (req, res) => { const user = await User.findByIdAndUpdate(req.params.id, req.body, { new: true }); res.json(user); }); ``` Fix: ```js // Strict allow-list and explicit authZ for role-changing app.put('/api/users/:id', async (req, res) => { const allowed = (({ firstName, lastName, nickName }) => ({ firstName, lastName, nickName }))(req.body); const user = await User.findOneAndUpdate({ _id: req.params.id, owner: req.user.id }, allowed, { new: true }); res.json(user); }); // Implement a separate admin-only endpoint for role updates with server-side RBAC checks. ``` **Ruby on Rails** Vulnerable (no strong parameters): ```rb def update @user.update(params[:user]) # roles/is_admin can be set by client end ``` Fix (strong params + no privileged fields): ```rb def user_params params.require(:user).permit(:first_name, :last_name, :nick_name) end ``` **Laravel (Eloquent)** Vulnerable: ```php protected …
```

> Source: HackTricks

---

## Mass Assignment

> A mass assignment attack is a security vulnerability that occurs when a web application automatically assigns user-supplied input values to properties or variables of a program object. This can become an issue if a user is able to modify attributes they should not have access to, like a user's permissions or an admin flag.

> Source: PayloadAllTheThings

---

## Mass Assignment — Methodology

Mass assignment vulnerabilities are most common in web applications that use Object-Relational Mapping (ORM) techniques or functions to map user input to object properties, where properties can be updated all at once instead of individually. Many popular web development frameworks such as Ruby on Rails, Django, and Laravel (PHP) offer this functionality. For instance, consider a web application that uses an ORM and has a user object with the attributes `username`, `email`, `password`, and `isAdmin`. In a normal scenario, a user might be able to update their own username, email, and password through a form, which the server then assigns to the user object. However, an attacker may attempt to add an `isAdmin` parameter to the incoming data like so:

```json
{ "username": "attacker", "email": "attacker@email.com", "password": "unsafe_password", "isAdmin": true }
```

If the web application is not checking which parameters are allowed to be updated in this way, it might set the `isAdmin` attribute based on the user-supplied input, giving the attacker admin privileges

> Source: PayloadAllTheThings

---

## Two profile endpoints: add email to the one that does not require a password, then collide with the victim's address

Find the split: one endpoint changes the email and demands the current password, another only changes first/last name and does not re-authenticate. Capture the name-only update and add `email` to the body - `{"firstName":"x","lastName":"y","email":"attacker@example.com"}` - and the server binds it, so the email changes without any password check. Escalate by setting the field to an existing victim address: the app accepts the duplicate, and the victim can no longer log in or reset the password (the uniqueness check fails), so their account is inaccessible permanently. Look for the same pattern on phone, username and recovery-email fields, and report both the mass assignment and the missing uniqueness validation.

> Source: https://infosecwriteups.com/mass-assignment-leads-to-the-victims-account-being-inaccessible-forever-52e48c6a8a4d

---

## File impersonation - mass-assign the on-disk name, owner and timestamp to swap a trusted file's content while keeping its metadata

A file-management API's POST /import ignored extra JSON fields, but PATCH /file/{uuid} accepted EVERY field from the response blob - `fileondisk` (the on-disk filename), `uploaded_by`, `creation_time` - because the update handler used the JS rest/spread anti-pattern (updateOne with a spread argument) that maps arbitrary body fields into the DB model. Combined with the missing ownership check on those field updates, an attacker uploads a malicious DOCX, then PATCHes a trusted user's file entry: point fileondisk at the attacker's stored file while leaving uploaded_by/creation_time/title untouched - to every downloader the document is identical trusted content with a malicious payload (in-org malware distribution through a manager's Weekly-Brief.docx). Battery: (1) enumerate the response blob of every file/document API - excessive data exposure doubles as the WRITE-surface map for the update endpoint; (2) when CREATE ignores extra parameters, retry the same fields on PATCH/PUT - create handlers often allow-list while update handlers spread; (3) specifically target the fields that determine WHAT IS SERVED (fileondisk / storage path / content ref) and WHO IT APPEARS TO BE FROM (uploaded_by, timestamps) - that pair enables metadata-preserving substitution, a stronger report than plain overwrite; (4) grep JS/Node backends for the rest/spread update pattern when source is visible; (5) report-craft: file the mass assignment and the ownership/BAC gap as SEPARATE findings - here the vendor refused the BAC half ('read/write permission legitimizes tampering others' files') but had to accept the mass assignment, so the chain's writable-fields core survived triage. Real target: a document-collaboration vendor used by Google/Snapchat/Tripadvisor-class brands; mass assignment accepted, BAC refused.

> Source: https://medium.com/@red.whisperer/injected-1-from-api-bugs-to-file-impersonation-attack-477f2e5a91bf
