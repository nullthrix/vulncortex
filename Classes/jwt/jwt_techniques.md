# JWT — Techniques

9 step-by-step write-ups.

## Passive triage for RS256→HS256 confusion in PAN-OS / GlobalProtect CAS (CVE-2026-0265)

**Target:** N/A (reference: HACKTRICKS)

A practical real-world pattern is a verifier that normally expects **RS256** tokens from an external identity service, but still honors attacker-controlled `alg=HS256` and treats the fetched **RSA public key bytes** as the HMAC secret. In that situation, anyone who can recover the public key can mint valid HS256 tokens.

For **Palo Alto PAN-OS / GlobalProtect** with **Cloud Authentication Service (CAS)** attached to the authentication profile, the exposed GlobalProtect prelogin flow gives enough unauthenticated data to do a **safe passive triage** without forging a token.

1. Request the anonymous prelogin endpoint:

```http
GET /global-protect/prelogin.esp HTTP/1.1
Host: <target>
```

2. Parse the XML response:
- `<cas-auth>yes</cas-auth>` means the vulnerable CAS-backed verification path is reachable.
- If `cas-auth` is `no`, empty, or absent, treat the result as **not vulnerable or inconclusive** rather than guessing. Missing fields commonly mean mTLS, client-version/User-Agent gating, or that the host is not really a GlobalProtect portal.

3. Recover the PAN-OS build from the embedded JWT inside `<saml-request>`:
- Base64-decode `<saml-request>` to recover the auto-submit HTML form.
- Extract the hidden `Token` value (`HEADER.PAYLOAD.SIGNATURE`).
- Base64url-decode `PAYLOAD` and read the `PanOSversion` claim.
- Treat a trailing `.saas` suffix as **cloud-managed / not affected** for this case.

Minimal extraction flow:

```bash
curl -sk 'https://<target>/global-protect/prelogin.esp' > prelogin.xml
python3 - <<'EOF'
import base64, html, json, re
xml = open('prelogin.xml', 'r', encoding='utf-8', errors='ignore').read()
cas = re.search(r'<cas-auth>(.*?)</cas-auth>', xml, re.S)
print('cas-auth =', cas.group(1).strip() if cas else 'missing')
enc = re.search(r'<saml-request>(.*?)</saml-request>', xml, re.S)
if enc:
    form = base64.b64decode(html.unescape(enc.group(1))).decode('utf-8', 'ignore')
    token = re.search(r'name="Token"\s+value="([^"]+)"', form)
    if token:
        payload = token.group(1).split('.')[1]
        payload += '=' * (-len(payload) % 4)
        claims = json.loads(base64.urlsafe_b64decode(payload))
        print('PanOSversion =', claims.get('PanOSversion'))
        print('SN =', claims.get('SN'))
        print('TID =', claims.get('TID'))
EOF
```

4. Compare the extracted version against the vendor hotfix matrix instead of relying on banners or TLS metadata. Examples from the PAN-OS advisory:
- `11.1.6-h32` → fixed for base `11.1.6`
- `11.1.6-h23` → vulnerable
- `11.2.7-h9` → vulnerable because the fixed hotfix is `h13`
- `11.1.15` → fixed base release

Other assessment notes:
- The same external SSO path, `/SAML20/SP/ACS`, can terminate in **different privileged backends** depending on the listener. On GlobalProtect it leads to the VPN login flow; on the management interface it leads to administrator authentication. Always map shared SSO paths to every backend they can reach.
- The decoded prelogin JWT may also leak useful posture data such as the appliance serial number (`SN`), tenant identifier (`TID`), callback URL, and CAS region endpoint.
- The official mitigation is to **pin the expected algorithm server-side** and reject HMAC verification when the supplied key material is an asymmetric public key / PEM blob.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Derive JWT secrets from leaked config + DB data

**Target:** N/A (reference: HACKTRICKS)

If an arbitrary file read (or backup leak) exposes both **application encryption material** and **user records**, you can sometimes recreate the JWT signing secret and forge session cookies without knowing any plaintext passwords. Example pattern observed in workflow automation stacks:

1. Leak the app key (e.g., `encryptionKey`) from a config file.
2. Leak the user table to obtain `email`, `password_hash`, and `user_id`.
3. Derive the signing secret from the key, then derive the per-user hash expected in the JWT payload:

```python
jwt_secret = sha256(encryption_key[::2]).hexdigest()              # signing key
jwt_hash = b64encode(sha256(f"{email}:{password_hash}")).decode()[:10]
token = jwt.encode({"id": user_id, "hash": jwt_hash}, jwt_secret, "HS256")
```

4. Drop the signed token into the session cookie (e.g., `n8n-auth`) to impersonate the user/admin account even if the password hash is salted.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## JWT Signature Not Recalculated on Cookie Payload Change Leading to Admin Panel Access

**Target:** Very well-known site (bug bounty, redacted)

1. Browse the site anonymously and note the atlasCode JWT embedded in a script (tracking, not auth).
2. Register an account and capture the Set-Cookie: MDH=!<base64 payload>.<hmac>.
3. Decode the payload (Burp JWT editor) - fields include isLogged, u_id, nick, email.
4. Change nick and u_id while leaving the signature untouched; the server still accepts the token.
5. Perform an administrative action with the modified token - it succeeds, proving the JWT is trusted without signature verification.
Root cause: The application decoded the JWT cookie and trusted its claims without verifying the HMAC signature, so any claim (including user id and role) could be edited client-side.

> Source: https://infosecwriteups.com/jwt-authentication-bypass-leads-to-admin-control-panel-dfa6efcdcbf5

---

## Weak JWT HMAC Key (1234) Allows Token Forgery and Account Takeover

**Target:** gold-investment app (50k+ users)

1. Log in normally with your phone number and capture `GET /api/profile/v1/profile`.
2. Extract the `Authorization: Bearer <JWT>` token and send it to Repeater.
3. Crack the HMAC secret offline with jwt_tool and a common-password wordlist — the key was `1234`.
4. Forge a new token with the victim's phone number in the `sub` claim, re-signed with the cracked key (Burp JWT extension or jwt_tool).
5. Call the profile API with the forged token to read the victim's personal and financial data.
Root cause: The API signed JWTs with a weak HMAC secret (`1234`), so anyone could crack the key offline, forge a token carrying a victim's phone number, and authenticate as them.

> Source: https://medium.com/@hasirhamdan77/how-one-accidental-find-led-to-full-app-security-testing-ea1c317174cb

---

## JWT role claim edited from user to admin gave a full data breach through /api/v1/users

**Target:** Redacted web app - Bearer JWT

**Severity/Bounty:** Not stated (data breach)

1. Read the profile page's request: `GET /api/v1/users/me` returns `{\"id\":1337,\"role\":\"user\",...}` and sends `Authorization: Bearer <jwt>`.
2. Change the path to `GET /api/v1/users?id=123` - the server answers `403 \"anda tidak memiliki hak akses administrator\"`, so a role check exists.
3. Base64-decode the JWT payload: it contains the same `{\"id\":1337,\"role\":\"user\"}` object, and the token is not signed/verified (`alg` ignored).
4. Change `role` to `admin`, re-encode the payload, keep the same signature segment and replay the request.
5. The 403 disappears and the endpoint returns other users' records - vertical privilege escalation to admin, then dump the dataset for the report.
6. Report the missing signature verification plus the authorization decision being taken from the token body.
Root cause: The server trusts the role claim inside an unverified JWT, so editing the base64 payload from user to admin grants administrator access to the user-listing API.

> Source: https://medium.com/@ibnu1337/privilege-escalation-lead-to-data-breach-1e4975c3edaa

---

## A default JWT signing secret cracked with john gave an IDOR on user_id, and the account was taken over through the PIN reset

**Target:** Mobile-number + PIN application (bug bounty)

**Severity/Bounty:** Critical (account takeover)

1. The JWT sits in a cookie and its payload contains a `user_id`; the profile endpoint answers with the user record when the token is valid.
2. Paste the token into jwt.io: the payload decodes, the signature does not verify, and the `user_id` is right there to change.
3. Crack the secret with john the ripper (`john --format=HMAC-SHA256 --wordlist=rockyou.txt jwt.txt` or the JWT-specific format) - the application used a default/weak secret, so it falls quickly.
4. Re-sign the token with the recovered secret and a neighbouring `user_id` (1368129 -> 1368128); the signature now validates and the API returns the other user's profile - a textbook IDOR on a signed-but-shared secret.
5. The login only accepts mobile number + PIN, and the IDOR gives you the victim's phone number, so the password is not even needed.
6. For the PIN, inspect the "forgot PIN" flow: the server answers with a POST request whose body carries a parameter that should not be client-visible - changing it (or reading the code from that response) yields the PIN reset and completes the takeover.
7. Report the chain: weak JWT secret -> IDOR -> PII disclosure -> account takeover, and note that the PIN-reset parameter must not travel in the response.
Root cause: The application signed its JWTs with a weak, guessable secret and trusted the `user_id` claim inside the token, so a forged token exposed other users' records and led to their account takeover.

> Source: https://aryasec.medium.com/idor-leads-to-account-takeover-with-jwt-week-screet-3a6395973b27

---

## The JWT signing key sat in a JavaScript file - forge any token you like

**Target:** Node/Express application (private target, P1)

**Severity/Bounty:** P1 (authentication bypass)

1. A colleague found a misconfigured Express application whose JavaScript bundle contained the private key used to sign and verify the JWT cookie.
2. The key alone is not enough - you also need the payload structure. Take a sample token, decode it, and note the claims: here `{"partnerId":"target","types":["tickets"],"permissions":"1"}`.
3. Re-sign the same payload with the leaked key (HS256, so the key is the HMAC secret) and the token validates - the server never checks anything else.
4. What you can do next depends on the claims: the `partnerId` selects the tenant, `types` and `permissions` select what the session may do. Changing `partnerId` to another customer and `permissions` to a higher value gives you their data and their write access.
5. Find the application that uses this API: the tester used a tool that searches for reachable backend `.js` source files across the subdomains to find an app with the matching cookie structure, and then hit an endpoint that requires authentication.
6. Report with the public file, the key, a forged token and the endpoint it unlocks - and note that rotating the key is useless while the old bundle is cached, so the bundle has to be purged as well.
Root cause: The HMAC signing key for the session cookies was published in a JavaScript bundle, so anybody could mint a valid token with arbitrary tenant and permission claims.

> Source: https://sonnguy3n.medium.com/leak-jwt-private-key-leads-to-bypass-authentication-e0bd984f55ad

---

## Staging JWT valid on production - shared signing secret plus sequential IDs turns a staging account into random main-site takeovers

**Target:** stg-redacted.com -> redacted.com (plus mobile app)

**Severity/Bounty:** -> (random mass takeover)

1. Register an account on the staging environment; note the sequential user ID structure (e.g. ID 1000987).
2. Extract the Authorization token (JWT) for the staging account from devtools or the API response.
3. On the MAIN site, replace the existing Authorization token with the staging JWT and access any authenticated functionality.
4. The main site accepts the token and logs you in as the production user with the SAME sequential ID (1000987) - a random account takeover (you cannot choose the victim ID, but every staging registration maps to a real production account; the same JWT works on web and mobile).
5. Remediation: separate JWT signing secrets per environment.

Root cause: Staging and production sign JWTs with the same secret and share the user-ID value space, so a freely-registered staging token authenticates as the production account with the matching sequential ID.

> Source: https://medium.com/@Berserker1337/random-account-takeover-via-misconfigured-oauth-5dc2cbbbe905

---

## Arbitrary user-token forgery - the change-account API mints JWTs for any userId

**Target:** program with WeChat-style login (bounty platform)

**Severity/Bounty:** -> (submitted)

1. Note the relationship between two APIs: API 1 = GET /api/account/change/54279 (account switch) and API 2 = GET /api/wxUser/getMyself (returns your profile incl. userId).
2. Call API 2 normally - the response carries your userId (e.g. 53552).
3. In API 1, change the numeric path segment (54279 -> 101): the endpoint returns a JWT token for THAT userId - no ownership check on the switch target.
4. Decode the forged token (eyJ... header.payload.signature) - jti and username belong to the target account.
5. Swap the forged token into API 2's Authorization header - the returned userId/profile is now the target's: arbitrary account impersonation via token forgery.
6. Technique: when two APIs share an auth context, test whether the token-MINTING one (change/switch/login) validates the target identifier before issuing a token for it.

Root cause: The account-switch endpoint issues a signed JWT for any client-supplied userId without verifying the target account belongs to the caller, enabling impersonation of arbitrary users.

> Source: https://medium.com/@xiaodongsec/unexpected-gain-arbitrary-forgery-of-user-tokens-cb0dc1c4bd9f
