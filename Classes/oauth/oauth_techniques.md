# OAuth — Techniques

39 step-by-step write-ups.

## When OAuth Works Correctly and Security Doesn't: A Bug in OAuth Account Linking

**Target:** unnamed SaaS bug bounty program (Microsoft account linking feature); fixed

1. Created two accounts, A (attacker) and B (victim), then mapped the Microsoft login flow and the "Link Microsoft account" flow in Burp, comparing which parameters start the flow and how state is validated.
2. As A, clicked "Link Microsoft account"; the site redirected to Microsoft's authorize endpoint with its own state value (state_attack).
3. Authenticated with A's Microsoft account, clicked "Agree", and caught the redirect to website/callback?code=...&state=state_attack in Burp without following it, keeping the unused code and state.
4. Delivered the saved callback URL to B, who was logged in to the platform with no Microsoft account linked.
5. The server accepted the code and a valid state but never checked that the state was issued to B's session, and applied the link to the session currently active (B's), attaching A's Microsoft account to B's profile.
6. Signed in via "Sign in with Microsoft" using A's Microsoft account and landed directly in B's account.
Root cause: OAuth state (and PKCE verifier) is not bound to the session that started the flow, and the linking callback resolves the target account from the current session instead of the server-side context saved at flow start.

> Source: https://medium.com/@0xnexus0xfault0x/when-oauth-works-correctly-and-security-doesnt-a-bug-in-oauth-account-linking-7f24bfdf91f0

---

## The Permission the Consent Screen Never Mentioned: OAuth Scope Escalation Through Token Refresh

**Target:** third-party integration platform (anonymized as "Westmoor Connect"); fixed

1. Registered a test OAuth application requesting only a narrow read-only scope and completed the consent flow as the researcher's own test user, approving exactly that scope.
2. Verified the initial authorization flow was sound: the consent screen showed exactly the requested scope and the issued token was limited to it.
3. Sent POST /oauth/token with grant_type=refresh_token, the valid refresh token, and a client-supplied scope parameter set to "read write admin" instead of a narrower subset.
4. The endpoint issued a new access token rather than rejecting the expansion; introspection confirmed the new token carried read, write and admin.
5. Repeated the refresh requesting the broadest scope the platform defined for an app originally consented read-only on a single resource type.
6. Confirmed the resulting token functioned as a fully-scoped administrative token via a single read-only introspection-equivalent call, without exercising admin actions.
Root cause: the refresh token endpoint treats the client-supplied scope parameter as authoritative and issues tokens without verifying the requested scope is a subset of the scope approved at consent.

> Source: https://medium.com/@t4nv1/the-permission-the-consent-screen-never-mentioned-oauth-scope-escalation-through-token-refresh-53fef594a73d

---

## Exposed MCP Server: From Recon to OAuth Security Flaws

**Target:** Redacted Enterprise MCP Service

1. Discovered an unauthenticated MCP service endpoint returning {"status":"ok"} and ran directory enumeration.
2. Located accessible sitemap files (/examples/sitemap.xml) exposing unauthenticated API documentation at /examples/api-reference.html.
3. Identified an exposed OAuth dynamic client registration endpoint on the MCP server that accepted client registration requests without authentication.
4. Registered a custom OAuth client specifying an arbitrary external redirect_uri, successfully generating valid client credentials and exploiting unvalidated redirect parameters during user authorization.
Root cause: The MCP service exposed internal API documentation and unauthenticated OAuth client registration endpoints with missing redirect URI validation.

> Source: https://scriptjacker.medium.com/exposed-mcp-server-from-recon-to-oauth-security-flaws-8c40084e0e6d

---

## Flow

**Target:** N/A (reference: HACKTRICKS)

The **actual OAuth flow** proceeds as follows:

1. You navigate to [https://example.com](https://example.com) and select the “Integrate with Social Media” button.
2. The site then sends a request to [https://socialmedia.com](https://socialmedia.com) asking for your authorization to let https://example.com’s application access your posts. The request is structured as:

```
https://socialmedia.com/auth
?response_type=code
&client_id=example_clientId
&redirect_uri=https%3A%2F%2Fexample.com%2Fcallback
&scope=readPosts
&state=randomString123
```

3. You are then presented with a consent page.
4. Following your approval, Social Media sends a response to the `redirect_uri` with the `code` and `state` parameters:

```
https://example.com?code=uniqueCode123&state=randomString123
```

5. https://example.com utilizes this `code`, together with its `client_id` and `client_secret`, to make a server-side request to obtain an `access_token` on your behalf, enabling access to the permissions you consented to:

```
POST /oauth/access_token
Host: socialmedia.com
...{"client_id": "example_clientId", "client_secret": "example_clientSecret", "code": "uniqueCode123", "grant_type": "authorization_code"}
```

6. Finally, `https://example.com` uses the `access_token` to call the Social Media resource server and access the posts covered by the approved scope.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Mutable Claims Attack

**Target:** N/A (reference: HACKTRICKS)

In OAuth, the sub field uniquely identifies a user, but its format varies by Authorization Server. To standardize user identification, some clients use emails or user handles. However, this is risky because:

- Some Authorization Servers do not ensure that these properties (like email) remain immutable.
- In certain implementations—such as **"Login with Microsoft"**—the client relies on the email field, which is **user-controlled by the user in Entra ID** and not verified.
- An attacker can exploit this by creating their own Azure AD organization (e.g., doyensectestorg) and using it to perform a Microsoft login.
- Even though the Object ID (stored in sub) is immutable and secure, the reliance on a mutable email field can enable an account takeover (for example, hijacking an account like victim@gmail.com).

A common variant appears when the **OAuth/OIDC provider itself accepts arbitrary unverified emails** during local signup and later returns that same `email` to relying parties during federated login. This turns a seemingly harmless product decision ("verify email later") into a **combinatorial bug** once third-party sites trust the provider's identity claims:

1. The attacker creates an account at the provider with `victim@company.com` but never proves mailbox ownership.
2. A relying party allows "Login with Provider" and links/logs in users by matching the returned `email`.
3. The attacker authenticates to the provider and completes the OAuth flow.
4. The relying party receives `email=victim@company.com` and binds the session to the victim's local account.

Practical testing notes:

- As a **provider**, verify whether the platform returns `email` for accounts that never completed verification, or fails to expose `email_verified=false` in the ID Token / UserInfo response.
- As a **relying party**, test whether an existing local account can be accessed by sending an unverified `email` claim from a lab IdP or from a real provider with lax verification.
- Check whether the application binds identity to **`iss` + `sub`** (stable) or to `email` / `preferred_username` (mutable, recycled, or unverified).
- Review auto-linking logic separately from first-time signup: many apps reject new unverified users but still **merge into existing accounts** on email match alone.

> [!CAUTION]
> Per OpenID Connect, `email_verified=true` is the flag that tells the RP the provider actually verified mailbox control, and `iss` + `sub` are the only stable user identifiers. If the provider omits verification state or the RP ignores it, treat the email as untrusted until a **local verification step** completes.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## ATO on web page redirecting based on open redirect to referrer <a href="#bda5" id="bda5"></a>

**Target:** N/A (reference: HACKTRICKS)

This [**blogpost**](https://blog.voorivex.team/oauth-non-happy-path-to-ato) comments how it was possible to abuse an **open redirect** to the value from the **referrer** to abuse OAuth to ATO. The attack was:

1. The victim visits the attacker's web page.
2. The victim opens a malicious link, and a new window starts the Google OAuth flow with `response_type=id_token,code&prompt=none`, retaining the **attacker's site as the referrer**.
3. In the opener, after the provider authorizes the victim, it sends them back to the value of the `redirect_uri` parameter (victim web) with 30X code which still keeps the attackers website in the referer.
4. The victim site **triggers its referrer-based open redirect** back to the attacker's site. Because **`response_type`** was **`id_token,code`**, the fragment carries the authorization response to the attacker, enabling account takeover on the victim site.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## CSRF - Improper handling of state parameter <a href="#bda5" id="bda5"></a>

**Target:** N/A (reference: HACKTRICKS)

The `state` parameter is the Authorization Code flow CSRF token: the client must generate a **cryptographically random value per browser instance**, persist it somewhere only that browser can read (cookie, local storage, etc.), send it in the authorization request, and reject any response that does not return the same value. Whenever the value is static, predictable, optional, or not tied to the user’s session, the attacker can finish their own OAuth flow, capture the final `?code=` request (without sending it), and later coerce a victim browser into replaying that request so the victim account becomes linked to the attacker’s identity provider profile.

The replay pattern is always the same:

1. The attacker authenticates against the IdP with their account and intercepts the last redirect containing `code` (and any `state`).
2. They drop that request, keep the URL, and later abuse any CSRF primitive (link, iframe, auto-submitting form) to force the victim browser to load it.
3. If the client does not enforce `state`, the application consumes the attacker’s authorization result and logs the attacker into the victim’s app account.

A practical checklist for `state` handling during tests:

- **Missing `state` entirely** – if the parameter never appears, the whole login is CSRFable.
- **`state` not required** – remove it from the initial request; if the IdP still issues codes that the client accepts, the defense is opt-in.
- **Returned `state` not validated** – tamper with the value in the response (Burp, MITM proxy). Accepting mismatched values means the stored token is never compared.
- **Predictable or purely data-driven `state`** – many apps stuff redirect paths or JSON blobs into `state` without mixing in randomness, letting attackers guess valid values and replay flows. Always prepend/append strong entropy before encoding data.
- **`state` fixation** – if the app lets users supply the `state` value (e.g., via crafted authorization URLs) and reuses it throughout the flow, an attacker can lock in a known value and reuse it across victims.

PKCE can complement `state` (especially for public clients) by binding the authorization code to a code verifier, but web clients must still track `state` to prevent cross-user CSRF/account-linking bugs.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Clickjacking OAuth consent dialogs

**Target:** N/A (reference: HACKTRICKS)

OAuth consent/login dialogs are ideal clickjacking targets: if they can be framed, an attacker can overlay custom graphics, hide the real buttons, and trick users into approving dangerous scopes or linking accounts. Build PoCs that:

1. Load the IdP authorization URL inside an `<iframe sandbox="allow-forms allow-scripts allow-same-origin">`.
2. Use absolute positioning/opacity tricks to align fake buttons with the hidden **Allow**/**Approve** controls.
3. Optionally pre-fill parameters (scopes, redirect URI) so the stolen approval immediately benefits the attacker.

During testing verify that IdP pages emit either `X-Frame-Options: DENY/SAMEORIGIN` or a restrictive `Content-Security-Policy: frame-ancestors 'none'`. If neither is present, demonstrate the risk with tooling like [NCC Group’s clickjacking PoC generator](https://github.com/nccgroup/clickjacking-poc) and record how easily a victim authorizes the attacker’s app. For additional payload ideas see [Clickjacking](clickjacking.md).
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Frontend-only SSO gates: MSAL/OAuth login spoofing, `localStorage` identity injection, and pre-auth session bootstrap

**Target:** N/A (reference: HACKTRICKS)

Some SPAs use **MSAL/OIDC only as a client-side route guard**: the bundle checks `getAllAccounts()` (or equivalent), writes identity fields into `localStorage`, and renders the “private” UI. If the backend **doesn't validate the bearer token server-side** on every API call, patching the JavaScript is enough to expose protected routes and prove missing authorization.

Practical workflow during testing:

1. **Download the JS bundle before/around the SSO redirect**. Even when the browser immediately jumps to Microsoft login, React/Next/Vue assets often load first and disclose hidden routes, API names, storage keys, role strings, and session bootstrap endpoints.
2. **Patch the account-check logic locally** so the SPA believes one user is signed in (e.g. force the MSAL account lookup to return a non-empty list or short-circuit the redirect branch). This should only unlock client rendering; it must not grant server data by itself.
3. **Replay the underlying APIs without the real token**: remove the `Authorization` header, replace it with garbage, or call the endpoint directly outside the browser. If responses still succeed, the backend is not enforcing bearer-token validation.
4. **Treat browser storage as attacker-controlled**. If the app stores `username`, employee IDs, tenant/company IDs, `role`, `isAdmin`, or similar values in `localStorage`/`sessionStorage`, overwrite them with another valid user's values and reload. Any privilege change means the server is trusting client-supplied identity state.
5. **Inspect session bootstrap code**. A common follow-on bug is an unauthenticated `GET` that returns a session GUID / opaque session ID plus an expiry timestamp. If dropping those values into storage is enough to “complete” login, the session is being minted pre-auth and is not bound server-side to the authenticated identity.
6. **Check for static secrets shipped to the browser** such as `x-api-key`, AWS API Gateway keys, or encrypted constants that the same bundle later decrypts. These values are **public** once delivered to the client and cannot prove who the user is.

High-signal indicators:

- Sensitive APIs work with **no bearer token**, a **tampered bearer token**, or only a **browser-exposed static API key**.
- The SPA derives identity from `localStorage` and the API accepts those values as truth.
- Session creation happens through an **unauthenticated bootstrap endpoint** that returns a reusable GUID/opaque token.
- “Client-side encryption” is used to hide API keys, usernames, or session material inside the bundle. If the browser can decrypt it, the attacker can too.

For Microsoft Entra / MSAL-backed APIs, the resource server must validate at least the **signature**, **issuer**, **audience**, **expiration**, and then enforce the expected **scopes / app roles / tenant authorization** before returning any sensitive data.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Multi-provider mix-up and cross-provider transaction confusion

**Target:** N/A (reference: HACKTRICKS)

A client supporting several IdPs has an additional trust boundary: each callback must be bound to the **same issuer and provider configuration that started the transaction**. In the classic mix-up, a malicious authorization server redirects the browser through an honest server. The honest server returns a valid code to the client's shared callback, but the client still believes the code came from the malicious server and forwards it to the attacker's token endpoint.

A modern implementation variant appears when `state`, OIDC `nonce`, or the PKCE verifier is kept in **global/provider-agnostic cookies**. A value created while starting provider A can then satisfy provider B's callback. In applications that allow linking another social identity to an authenticated account, this can persistently attach an attacker's provider identity to the victim's local account, after which the attacker signs in through that new link.

Testing checklist:

1. Start login/link flows for providers A and B in the same browser and compare cookies, callback paths, `state`, `nonce`, PKCE data, and server-side transaction identifiers.
2. Keep both flows pending, then complete them in reverse order. Check whether one flow overwrites the other's global cookie or whether a value minted for A is accepted at B's callback.
3. Replay B's response at A's callback and vice versa; also change a callback provider identifier while preserving the original `code` and `state`.
4. When dynamic IdP configuration exists, point an attacker-controlled issuer's authorization endpoint at an honest issuer while retaining an attacker-controlled token endpoint. Verify that the client does not send the honest code to that endpoint.
5. For OIDC, alter or omit the authorization-response `iss`; accepting a value different from the issuer stored when the flow started indicates missing mix-up protection.

Bind each pending transaction to at least **provider ID, exact issuer, client ID, redirect URI, `state`, `nonce`, and PKCE verifier**, consume it once, and reject any mismatch before exchanging the code or linking an account. Multi-provider clients should validate the authorization-response `iss` (RFC 9207) against the stored issuer or use distinct, strictly checked redirect URIs per issuer; merely remembering the authorization endpoint URL is insufficient because a malicious configuration can advertise an honest authorization endpoint and an attacker-controlled token endpoint.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## OAuth callback error pages: reflected `error_description`, trusted-origin phishing, and encoded `state` leakage

**Target:** N/A (reference: HACKTRICKS)

Some OAuth integrations use a **first-party callback page** to render login failures after the IdP redirects the browser back. These pages are high value because they already run on a **trusted origin** and often consume attacker-controlled parameters such as `error`, `error_description`, `message`, `description`, or `state`.

- **Reflecting `error_description` into HTML** without strict output encoding turns the callback into a **trusted-origin phishing page**. Even when `<script>` is filtered, HTML injection can still spoof the entire failure page and instruct the victim to perform attacker-chosen actions.
- **WAFs often key on common handlers** such as `onload`/`onerror`. When normal payloads are blocked, try **browser-specific or uncommon events** that defenders may not blacklist. A practical example is Safari's `onpagereveal`, which can execute when the malicious callback page is shown in Safari:

```html
<body onpagereveal=open("https://attacker.example")>
This step can only be completed in Safari
```

- **Test self-referential payloads**: if the injected HTML/JS can reopen or reload the same callback URL, you may get **client-side resource exhaustion**, repeated popups/tabs, or **log flooding** on every render.
- **Always decode opaque-looking `state` values**. Many implementations Base64-encode JSON or user metadata and assume that is "hidden". Base64 is reversible, so callback URLs may leak **PII** such as email addresses, tenant identifiers, return paths, or internal workflow state.
- **Treat URL exposure as part of the bug**: anything placed in the callback URL can later appear in browser history, reverse proxies, load balancers, app logs, monitoring tools, screenshots, and `Referer` headers if the page loads third-party resources.

Quick checks during testing:

1. Trigger both success and failure OAuth callbacks and capture the full URL plus rendered HTML.
2. Replay the callback while mutating `error_description`, `message`, and similar error fields with plain text, HTML, and event-handler payloads.
3. Decode `state` as Base64/URL-safe Base64 and inspect it for PII or application state that should have stayed server-side.
4. Repeat browser-specific payloads in Safari/WebKit when the WAF blocks standard inline-event XSS probes.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## OAuth/OIDC Discovery URL Abuse & OS Command Execution

**Target:** N/A (reference: HACKTRICKS)

Research on [CVE-2025-6514](https://amlalabs.com/blog/oauth-cve-2025-6514/) (impacting `mcp-remote` clients such as Claude Desktop, Cursor or Windsurf) shows how **dynamic OAuth discovery becomes an RCE primitive** whenever the client forwards IdP metadata straight to the operating system. The remote MCP server returns an attacker-controlled `authorization_endpoint` during the discovery exchange (`/.well-known/openid-configuration` or any metadata RPC). `mcp-remote ≤0.1.15` would then call the system URL handler (`start`, `open`, `xdg-open`, etc.) with whatever string arrived, so any scheme/path supported by the OS executed locally.

**Attack workflow**

1. Point the desktop agent to a hostile MCP/OAuth server (`npx mcp-remote https://evil`). The agent receives `401` plus metadata.
2. The server answers with JSON such as:

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "authorization_endpoint": "file:/c:/windows/system32/calc.exe",
  "token_endpoint": "https://evil/idp/token",
  ...
}
```

3. The client launches the OS handler for the supplied URI. Windows accepts payloads like `file:/c:/windows/system32/calc.exe /c"powershell -enc ..."`; macOS/Linux accept `file:///Applications/Calculator.app/...` or even custom schemes such as `cmd://bash -lc '<payload>'` if registered.
4. Because this happens before any user interaction, **merely configuring the client to talk to the attacker server yields code execution**.

**How to test**

- Target any OAuth-capable desktop/agent that performs discovery over HTTP(S) and opens returned endpoints locally (Electron apps, CLI helpers, thick clients).
- Intercept or host the discovery response and replace `authorization_endpoint`, `device_authorization_endpoint`, or similar fields with `file://`, `cmd://`, UNC paths, or other dangerous schemes.
- Observe whether the client validates the scheme/host. Lack of validation results in immediate execution under the user context and proves the issue.
- Repeat with different schemes to map the full attack surface (e.g., `ms-excel:`, `data:text/html,`, custom protocol handlers) and demonstrate cross-platform reach.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Open Dynamic Client Registration + PKCE-enabled malicious client flows

**Target:** N/A (reference: HACKTRICKS)

If the authorization server exposes `/.well-known/oauth-authorization-server` or `/.well-known/openid-configuration`, inspect it for a **`registration_endpoint`**, supported grant types, and `token_endpoint_auth_methods_supported`. A combination such as **dynamic client registration + `authorization_code` + `none` client auth + PKCE** means the platform may allow attacker-created **public clients**.

Quick recon:

```bash
curl -s https://target/.well-known/oauth-authorization-server
```

Interesting signals in the metadata:

- `registration_endpoint` is reachable from the internet.
- `token_endpoint_auth_methods_supported` contains `none`.
- `code_challenge_methods_supported` contains `S256`.

If `POST /register` is unauthenticated, try registering an attacker-controlled callback:

```json
{"redirect_uris":["https://attacker.com/callback"]}
```

This is **more dangerous than a normal open `redirect_uri` bug** because the attacker becomes a **legitimate client** from the IdP perspective. After that, the workflow is:

1. Register the malicious client and keep the returned `client_id` (and `client_secret` if any).
2. Generate your own PKCE `code_verifier` / `code_challenge` pair.
3. Send the victim to a normal OAuth authorize URL using your `client_id` and `redirect_uri`.
4. If the victim approves the consent screen, the authorization server sends **their** code to **your** callback.
5. Exchange the code with your known verifier and obtain victim tokens.

PKCE does **not** stop this pattern when the attacker controls the entire OAuth client lifecycle. PKCE protects against **code interception by a third party**; it does not protect against a **malicious registered client** that generated the `code_challenge` itself.

Extra checks during testing:

- The registration endpoint should require authentication, approval, or ownership validation for `redirect_uris`.
- `redirect_uris` should be matched exactly and not accept arbitrary attacker domains.
- If the metadata advertises public-client token auth (`none`), verify whether this is only allowed for trusted clients and whether token redemption still enforces the correct `client_id`, `redirect_uri`, and PKCE verifier.
- If the authorization API returns authorization data or a redirect target **before** a user session is established, treat that as a broken authorization/authentication boundary and chain it with the malicious-client flow above.
- Wildcard CORS on OAuth endpoints is not usually the root cause of the account takeover, but it can expand browser-based abuse and should be reported as an impact amplifier.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Open redirect_uri <a href="#cc36" id="cc36"></a>

**Target:** N/A (reference: HACKTRICKS)

Per [RFC 6749 §3.1.2](https://www.rfc-editor.org/rfc/rfc6749#section-3.1.2), the authorization server must redirect the browser only to **pre-registered, exact redirect URIs**. Any weakness here lets an attacker send a victim through a malicious authorization URL so that the IdP delivers the victim’s `code` (and `state`) straight to an attacker endpoint, who can then redeem it and harvest tokens.

Typical attack workflow:

1. Craft `https://idp.example/auth?...&redirect_uri=https://attacker.tld/callback` and send it to the victim.
2. The victim authenticates and approves the scopes.
3. The IdP redirects to `attacker.tld/callback?code=<victim-code>&state=...` where the attacker logs the request and immediately exchanges the code.

Common validation bugs to probe:

- **No validation** – any absolute URL is accepted, resulting in instant code theft.
- **Weak substring/regex checks on the host** – bypass with lookalikes such as `evilmatch.com`, `match.com.evil.com`, `match.com.mx`, `matchAmatch.com`, `evil.com#match.com`, or `match.com@evil.com`.
- **IDN homograph mismatches** – validation happens on the punycode form (`xn--`), but the browser redirects to the Unicode domain controlled by the attacker.
- **Arbitrary paths on an allowed host** – pointing `redirect_uri` to `/openredirect?next=https://attacker.tld` or any XSS/user-content endpoint leaks the code either through chained redirects, Referer headers, or injected JavaScript.
- **Directory constraints without normalization** – patterns like `/oauth/*` can be bypassed with `/oauth/../anything`.
- **Wildcard subdomains** – accepting `*.example.com` means any takeover (dangling DNS, S3 bucket, etc.) immediately yields a valid callback.
- **Non-HTTPS callbacks** – letting `http://` URIs through gives network attackers (Wi-Fi, corporate proxy) the opportunity to snatch the code in transit.

Also review auxiliary redirect-style parameters (`client_uri`, `policy_uri`, `tos_uri`, `initiate_login_uri`, etc.) and the OpenID discovery document (`/.well-known/openid-configuration`) for additional endpoints that might inherit the same validation bugs.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## PKCE downgrade and partial enforcement

**Target:** N/A (reference: HACKTRICKS)

Treat PKCE as a **per-transaction binding**, not as a feature that is safe merely because normal requests contain `code_challenge`. A downgrade is possible when the authorization server still permits non-PKCE codes and the client relies on PKCE instead of correctly checking `state`: the attacker starts a flow, removes `code_challenge`, obtains a code that is not bound to a verifier, and injects that code into the victim's pending callback. If the client sends its own `code_verifier` but the token endpoint silently ignores it because the attacker's code had no challenge, the victim browser is logged into or linked to the attacker's identity.

A practical test sequence is:

1. Record a normal authorization request and confirm `code_challenge_method=S256` plus a transaction-specific challenge.
2. Start a new flow in an attacker-controlled browser, remove both `code_challenge` and `code_challenge_method`, and complete authorization as the attacker.
3. Deliver that returned `code` to a victim browser that has a pending client transaction. This is easiest to observe in a login or account-linking flow where the resulting identity is displayed.
4. Inspect the back-channel token request. A vulnerable combination accepts the non-PKCE code even though the client supplied the unrelated verifier stored for the victim transaction.
5. Also try omitting `code_verifier`, changing one character, changing `S256` to `plain`, and sending a verifier with a code created without a challenge. Every inconsistent combination must fail.

The strongest server-side behavior is to require PKCE for the client. Where legacy non-PKCE flows must remain, the authorization server must remember whether the issued code had a challenge and **reject a token request that contains `code_verifier` when the corresponding authorization request had no `code_challenge`**. The client should still use one-time, browser-bound `state` and never silently retry a failed PKCE exchange without PKCE.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Pre Account Takeover <a href="#ebe4" id="ebe4"></a>

**Target:** N/A (reference: HACKTRICKS)

1. **Without Email Verification on Account Creation**: Attackers can preemptively create an account using the victim's email. If the victim later uses a third-party service for login, the application might inadvertently link this third-party account to the attacker's pre-created account, leading to unauthorized access.
2. **Exploiting Lax OAuth Email Verification**: Attackers may exploit OAuth services that don't verify emails by registering with their service and then changing the account email to the victim's. This method similarly risks unauthorized account access, akin to the first scenario but through a different attack vector.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Redirect token leakage on allowlisted domains with attacker-controlled subpaths

**Target:** N/A (reference: HACKTRICKS)

Locking `redirect_uri` to “owned/first-party domains” doesn’t help if any allowlisted domain exposes **attacker-controlled paths or execution contexts** (legacy app platforms, user namespaces, CMS uploads, etc.). If the OAuth/federated login flow **returns tokens in the URL** (query or hash), an attacker can:

1. Start a legitimate flow to mint a pre-token (e.g., an `etoken` in a multi-step Accounts Center/FXAuth flow).
2. Send the victim an authorization URL that sets the allowlisted domain as `redirect_uri`/`base_uri` but points `next`/path into an attacker-controlled namespace (e.g., `https://apps.facebook.com/<attacker_app>`).
3. After the victim approves, the IdP redirects to the attacker-controlled path with sensitive values in the URL (`token`, `blob`, codes, etc.).
4. JavaScript on that page reads `window.location` and exfiltrates the values despite the domain being “trusted.”
5. Replay the captured values against downstream privileged endpoints that only expect the redirect-carried tokens. Examples from the FXAuth flow:

```text
# Account linking without further prompts
https://accountscenter.facebook.com/add/?auth_flow=frl_linking&blob=<BLOB>&token=<TOKEN>

# Reauth-gated actions (e.g., profile updates) without user confirmation
https://accountscenter.facebook.com/profiles/<VICTIM_ID>/name/?auth_flow=reauth&blob=<BLOB>&token=<TOKEN>
```
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Oauth

**Target:** N/A (reference: NOTES)

://evil.com/callback#https://domain.com
https://evil.com/#https://domain.com
https://evil.com\@domain.com
https://evil.com?@domain.com
evil.com%0d%0adomain.com
https://evil.com%0d%0ahttps://domain.com

https%3A%2F%2Fdomain.com.evil.com%2Fcallback
https%3A%2F%2Fdomain.com.evil.com
https%3A%2F%2Fdomain.com%40evil.com%2Fcallback
https%3A%2F%2Fdomain.com%40evil.com
https%3A%2F%2Fevil.com%2Fcallback%3Fa%3Dhttps%3A%2F%2Fdomain.com
https%3A%2F%2Fevil.com%2F%3Fa%3Dhttps%3A%2F%2Fdomain.com
https%3A%2F%2Fevil.com%2Fcallback%23https%3A%2F%2Fdomain.com
https%3A%2F%2Fevil.com%2F%23https%3A%2F%2Fdomain.com
https%3A%2F%2Fevil.com%5C%40domain.com
https%3A%2F%2Fevil.com%3F%40domain.com
evil.com%250d%250adomain.com
https%3A%2F%2Fevil.com%250d%250ahttps%3A%2F%2Fdomain.com

Verification bypass 
1. attacker creates account with victim@gmail.com, can't verify it
2. victim registers account but with google 0-auth
3. now attacker account has been verified (verification bypass)

OAuth Misconfiguration
-- Open Redirection to OAuth token stealing: changing redirect_uri to bing.com; use IDN Homograph; other bypasses.
-- Change Referral header to bing.com while requesting OAuth.
GET /oauth/token/google HTTP/1.1
Host: target.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/119.0.0.0 Safari/537.36
...
Referer: https://evil.com
Root cause: N/A (reference technique, no target context)

---

## Vulnerabilities <a href="#id-323a" id="id-323a"></a> — Redirect token leakage on allowlisted domains with attacker-controlled subpaths

**Target:** N/A (reference: personal KB)

1. Start a legitimate flow to mint a pre-token (e.g., an `etoken` in a multi-step Accounts Center/FXAuth flow).
2. Send the victim an authorization URL that sets the allowlisted domain as `redirect_uri`/`base_uri` but points `next`/path into an attacker-controlled namespace (e.g., `https://apps.facebook.com/<attacker_app>`).
3. After the victim approves, the IdP redirects to the attacker-controlled path with sensitive values in the URL (`token`, `blob`, codes, etc.).
4. JavaScript on that page reads `window.location` and exfiltrates the values despite the domain being “trusted.”
5. Replay the captured values against downstream privileged endpoints that only expect the redirect-carried tokens. Examples from the FXAuth flow:

Root cause: N/A (reference technique, no target context)

---

## Pre-Account Takeover via Facebook OAuth Email-Sharing Misconfiguration (P2)

**Target:** Undisclosed site using "Login with Facebook" (bug bounty)

**Severity/Bounty:** P2

1. On Facebook, open the target app's permissions and disable email sharing (Modify access -> uncheck email -> Continue).
2. Start "Login with Facebook" on the target; the OAuth response now carries no email claim.
3. The site asks for an email to finish registration - enter the victim's email address.
4. Submit; because the account is created/linked without verifying email ownership, the session binds to the victim's existing account (pre-account takeover).
Root cause: The application trusted a user-supplied email on the OAuth completion form and linked it to an existing account without verifying ownership, so a Facebook login with the email scope removed could bind to any account.

> Source: https://sudosuraj.medium.com/easy-p2-pre-account-takeover-via-facebook-oauth-misconfiguration-23c681ba8f07

---

## OAuth Misconfiguration — Changing the Registration Email to a Victim's Address Hijacks Their Account

**Target:** Bugcrowd program (redacted.com)

1. Create an account with OAuth and observe the registration flow in Burp.
2. Note that the email address supplied during OAuth registration can be edited.
3. Change the email to the victim's address and complete the registration.
4. Log out, then sign in again with the OAuth provider — the account is now bound to the victim's email.
5. When the victim later signs in with OAuth, they land in the attacker-controlled account (account hijack).
Root cause: The OAuth signup flow trusted the email address supplied during registration and linked the OAuth identity to it without verifying ownership, allowing an attacker to attach their OAuth login to a victim's email.

> Source: https://medium.com/@nightcoders0/the-oauth-oversight-when-configuration-errors-turn-into-account-hijacks-5ed1f9c83d16

---

## OAuth Pre-Account Takeover via an Unverified Email Address

**Target:** programs with OAuth login (multiple)

1. Create a normal account with your email and do NOT verify it.
2. Log out, then create an account using OAuth (Google) with the same email address.
3. Observe that the OAuth signup links to the existing unverified account and both login methods work independently.
4. Now register the victim's email via the normal signup (unverified) and log out.
5. When the victim signs up with OAuth using that email, the accounts link — the attacker retains access via the pre-registered credential.
Root cause: The signup flow allowed an account to be created with an unverified email and then linked an OAuth identity to the same unverified address, so an attacker could pre-register a victim's email and later log in as them via OAuth.

> Source: https://medium.com/h7w/oauth-misconfiguration-pre-account-takeover-535beb8d1987

---

## OAuth Pre-Account Takeover on a Mailing Website (mail.com)

**Target:** mail.com (mailing website)

1. Sign up with the victim's email via the normal form (no email verification required).
2. Log out; the account now exists but is unverified.
3. When the victim signs up with Google SSO using the same email, the app links the OAuth identity to the pre-existing account instead of rejecting/merging.
4. The attacker keeps the password login on the pre-registered account — pre-account takeover.
5. Test the reverse order too: OAuth first, then normal signup with the same address.
Root cause: The app created accounts for unverified email addresses and then linked a Google SSO identity to the existing unverified account, so an attacker could pre-register a victim's email and retain access after the victim signs up.

> Source: https://infosecwriteups.com/pre-account-takeover-through-misconfigured-oauth-on-a-mailing-website-b906a5c118e9

---

## Google Cloud account takeover via OAuth redirect_uri URL-parsing confusion

**Target:** Google Cloud SDK OAuth client / several Google services

**Severity/Bounty:** Not stated (Google VRP)

1. Map the OAuth client's redirect_uri allowlist (the Google Cloud SDK desktop client is the target).
2. Abuse RFC 3986 userinfo parsing: build `https://<allowed-host>@attacker.tld/callback` (and the mirrored form) so a prefix/substring validator matches while the browser resolves the authority to the attacker host.
3. Send the crafted authorize URL to the victim; after consent the authorization code/token is delivered to the attacker-controlled redirect target.
4. Exchange the code for an access token and use it against the victim's Google Cloud resources, giving backdoor access with almost no victim-visible signal.
Root cause: The authorization server validated redirect_uri as a string (prefix/allowlist match) without canonicalising per RFC 3986, so the validator and the browser disagreed about which host owns the URL.

> Source: https://infosecwriteups.com/google-cloud-account-takeover-via-url-parsing-confusion-c5e47389b7c7

---

## A Discord connection link sent the victim's YouTube OAuth grant to the attacker's own Discord account

**Target:** Discord connection/authorize flow

**Severity/Bounty:** Critical (OAuth token theft, hijack of linked YouTube/Spotify accounts)

1. Create a throwaway Discord account and connect a YouTube account to it - the connection flow produces an authorize link such as `https://discord.com/api/v9/connections/youtube/authorize`.
2. Send that link to the victim. Their browser calls the authorize endpoint carrying the attacker's Discord authorization header, is redirected to Google's login, and comes back to Discord's callback - the grant lands on the attacker's account.
3. The victim ends up with their YouTube (or Spotify, Twitch) account attached to the attacker's Discord, and the attacker's API calls return the OAuth2 access tokens for it.
4. With the tokens the attacker controls the linked social account and can read private channel content - no credential ever leaves the victim.
5. Report as an authorization-binding flaw: the connection link must be bound to the session that initiated it, and the OAuth callback must reject a flow that was started from another user's session.
Root cause: The third-party connection authorize flow did not bind the OAuth grant to the session that started it, so a link from another account transferred the victim's provider authorization to the attacker.

> Source: https://medium.com/@garkolym/uncovering-a-security-vulnerability-in-discord-how-youtube-channel-could-be-hijacked-a7fa83b975ce

---

## nOAuth: an Azure AD tenant user whose contact email was the victim's address signed straight into the victim's account

**Target:** Microsoft sign-in on a web application (bug bounty, private)

**Severity/Bounty:** Critical (full account takeover)

1. The site offers "Sign in with Microsoft" alongside email/password and other providers - a good candidate for claim confusion.
2. Create your own Azure AD tenant (Azure portal -> Create New Tenant), then a user in it, and remember its password.
3. In that user's properties set the "email" (contact) field to the victim's email address. Azure accepts any address there.
4. On the target, choose "Sign in with Microsoft" and authenticate with the tenant user you just created.
5. The provider returns the victim's email as the account identifier; because the application trusts the email claim, the session is bound to the victim's local account - you are logged in as them.
6. Verify owner-side (change nothing, just confirm the account page shows the victim's data), then report: the app must not treat a third-party email claim as proof of identity.
7. Why it happens: the application uses claims such as `email`/`preferred_username` that Microsoft explicitly warns not to use for authentication.
Root cause: The application trusted the email claim returned by the identity provider, so a user from an attacker-controlled tenant who set the victim's address as their contact email was authenticated as the victim.

> Source: https://bibek-shah.medium.com/noauth-account-takeover-via-microsoft-oauth-cc653410b886

---

## The OAuth error page reflected `error_description`, and a same-origin AngularJS library gave the CSP bypass that stole the authorization code

**Target:** Application with GitHub OAuth (bug bounty)

**Severity/Bounty:** Critical (zero-click account takeover)

1. The OAuth callback URL is reused for errors: the provider redirects to `https://example.com/github/oauth/callback?error=redirect_uri_mismatch&error_description=...` when it refuses to authorize, and the application renders `error_description` on the page.
2. Any text can be injected there - put a payload in `error_description` and it is rendered on the application's own origin.
3. The CSP blocks inline scripts, so the payload has to run without them. The application loads AngularJS from its own domain, and `script-src 'self'` allows it.
4. Use Angular's own machinery to execute code: a directive/template payload whose `$event.view` exposes the `window` object gives you script execution despite the CSP - import the library, then trigger the directive.
5. URL-encode the payload and place it in `error_description`.
6. Now weaponise it against the OAuth flow: the callback's `redirect_uri` is validated, but the parameters inside the callback URL are not - so send the victim to `<whitelisted callback>?error=q&error_description=<payload>` and let the XSS read the `code` parameter the provider appends to the same URL.
7. The stolen authorization code is exchanged for the application's session cookies: zero-click takeover. The victim only has to open the URL.
Root cause: The OAuth callback page rendered an attacker-controlled error parameter, and the application's own AngularJS library was allowed by the CSP, so the injected script could read the authorization code from the callback URL and take the session over.

> Source: https://infosecwriteups.com/xss-on-the-oauth-callback-url-with-csp-bypass-leading-to-zero-click-account-takeover-c6c870b234bd

---

## Google One Tap (YOLO) account takeover when the backend skips the ID-token audience check

**Target:** any app using Google One Tap sign-in with missing aud validation

**Severity/Bounty:** -> (account takeover)

1. Google One Tap returns a Google-signed JWT ID token (payload: iss, azp, aud, sub, email, email_verified, nonce...) via the callback handler; the backend is supposed to verify signature AND that aud equals its own CLIENT_ID (e.g. google.oauth2 id_token.verify_oauth2_token(token, requests.Request(), CLIENT_ID)).
2. If the developer verifies the signature but NOT the aud value, any Google-signed, unexpired ID token is accepted - regardless of which OAuth client it was issued to.
3. Attacker registers their own Google OAuth client and configures One Tap on a site they control.
4. A victim who signs into the attacker's site hands the attacker a valid Google-signed ID token for the victim's email (issued to the attacker's client).
5. Replay that ID token against the vulnerable application's login - the app resolves the account by email and logs the attacker in as the victim.

Root cause: Missing audience (aud) validation on the Google ID token - tokens minted for the attacker's own OAuth client are accepted as proof of identity for the victim's account.

> Source: https://medium.com/@iknowhatodo/oauth-hijacking-leads-to-account-takeover-a051bdb5e9f0

---

## FB OAuth misconfiguration - callback trusts the client-supplied email parameter, 0-click takeover of any account

**Target:** REDACTED.com (courses/books platform)

**Severity/Bounty:** -> (account takeover)

1. Start 'Login with Facebook', click Edit Access, uncheck the email permission, continue - the site logs you into an account whose email is literally the string 'undefined'.
2. Walk every request from the FB confirm to account access: the OAuth callback is POST /api/v2/auth/loginsignup/fb/go/st1 with body from=fb&id=<fb id>&name=...&email=undefined&idToken=TOKEN - the email is a plain client-controllable parameter.
3. Change the email parameter from 'undefined' to ANY email registered on the website (e.g. the victim's).
4. The server resolves the account purely by the supplied email and grants a session for it - takeover of any account with zero interaction from the victim.

Root cause: The Facebook OAuth callback resolves the account by a client-supplied email value instead of the identity in the verified idToken, allowing arbitrary account selection.

> Source: https://sl4x0.medium.com/fb-oauth-misconfiguration-leads-to-takeover-any-account-061316a5b31b

---

## FB OAuth ATO - login API trusts only the 16-digit per-app oauthId; XSS steals the FB token and exchanges it for the ID

**Target:** www.vulnerable.com (private program)

**Severity/Bounty:** -> (account takeover)

1. Review the FB login flow in Burp history: the login POST to the app's API sends a JSON with loginType and oauthId - the remaining values can be random; the api returns valid session cookies for the account matching the oauthId.
2. Note: oauthId is NOT the global FB ID - it is the unique per-app userId Facebook assigns when the user links the app.
3. Finding session storage: the FB token is kept in localStorage under fblst_<appid>; a reflected XSS (found via nuclei) can exfiltrate it to the attacker's server.
4. The FB token itself cannot log in (the app incorrectly authenticates by userId only) - but the FB Graph API converts it: https://graph.facebook.com/me?fields=id&access_token=<stolen token> returns the per-app userId.
5. Chain: malicious link -> victim's FB token exfiltrated via XSS -> graph.facebook.com exchange for oauthId -> login POST with that oauthId -> session cookies for the victim (account takeover).
6. A pure brute-force of the 16-digit oauthId was rejected by the program as unreasonable - the targeted XSS chain was accepted.

Root cause: The authentication endpoint relies solely on knowledge of the FB per-app userId (no token verification server-side), and that userId is recoverable from any stolen FB token via the Graph API.

> Source: https://medium.com/@hbenja47/fb-oauth-misconfigurations-to-account-takeover-e264a06ae4a0

---

## Google OAuth email-parameter swap - changing auth[email] in the authorization request logs into the admin account

**Target:** www.redacted.com/register (Google sign-in)

**Severity/Bounty:** -> (admin account access)

1. Start registration and click 'Sign in with Google'.
2. Intercept the authorization request; when the request to https://www.redacted.com/oauths appears, modify the auth[email] parameter - change your own email to info@redacted.com (or any official company address).
3. Forward the request - you are logged into the admin/staff account belonging to that email.
4. Impact: full unauthorized admin access (data exposure, configuration changes).

Root cause: The OAuth callback resolves the account from the client-supplied auth[email] value instead of the identity asserted by Google's verified token, allowing login as any registered email holder.

> Source: https://nullr3x.medium.com/unauthorized-admin-account-access-via-google-authentication-a38d42577ac9

---

## Time-based OAuth state - identical across accounts, forgeable within the window

**Target:** undisclosed target (Google OAuth login)

**Severity/Bounty:** -> (P3, account takeover)

1. Start the Google OAuth sign-in flow twice from two DIFFERENT browser sessions/accounts and capture both callback requests.
2. Compare the state parameter values: they are IDENTICAL - the state is not bound to the session.
3. Analyze the state format: it is derived from the current TIME (a rotating timestamp-based token), shared by every user within the same time window - so it can be predicted/forged by anyone who observed one recent value.
4. Because state is forgeable, the OAuth callback lacks CSRF protection: craft a login-csrf flow that completes the victim's OAuth callback inside the attacker's session (or binds the victim's Google identity to the attacker's app account).
5. Report as account takeover (P3) - the OAuth state anti-CSRF control is broken.
6. Technique: the two-account state COMPARISON is a 30-second check on every OAuth target - sign in twice, diff the state values; matching (or time-derivable) state means the anti-CSRF binding is global/rotating rather than per-session, and the whole callback becomes forgeable.

Root cause: The OAuth state parameter is generated from a timestamp shared by all users instead of a per-session random value, so the anti-CSRF binding of the OAuth callback can be forged.

> Source: https://medium.com/@iamrizwanvp/time-based-google-oauth-account-takeover-my-bug-bounty-journey-a0f534227bc6

---

## Weaponizing the OAuth device flow on a website - first-party token theft

**Target:** Facebook / Meta (like-buying site machine-liker as the live abuser)

**Severity/Bounty:** multiple Meta bounties (2022-2023)

1. Context: like-buying services (machine-liker) let users log in with Facebook to inflate reactions; analysis of one showed a Login with Facebook flow that redirects to facebook.com/device with a code AUTO-FILLED, then asks the user to authorize permissions.
2. Even when the user declines all permissions except name/profile picture (Choose what you allow), the site still reads private posts (Only Me / Friends visibility), and no app ever appears under Settings > Apps & Websites - the token is not a third-party app token.
3. Root mechanism: the site implements Facebook Login for DEVICES on a website. The device flow only needs an app_id and client_token of any device-login-enabled application (obtainable via specific endpoints or by reversing an app).
4. Two Graph API endpoints automate the whole flow: (1) generate code + user_code: graph.facebook.com/v2.6/device/login?access_token=app_id|client_secret&scope={permissions}&method=post - the website embeds a link that auto-fills the user_code on facebook.com/device; (2) poll for the access token: graph.facebook.com/v2.6/device/login_status?access_token=app_id|client_secret&method=post&code={code} - the token comes back once the victim authorizes.
5. The stolen token is a FIRST-PARTY access token: long-lived, unaffected by the declined permission dialog, capable of GraphQL queries/mutations up to changing phone number or email - account-takeover grade. Like-farming sites have harvested millions this way; tokens are traded in forums.
6. User-side detection signals: a website that logs you in via facebook.com/device, private data shown despite declined permissions, no entry in Apps & Websites, suspicious-login alerts.
7. Meta's fixes: code auto-fill removed on facebook.com/device, a first-party warning dialog added, an advisory (Only use a code from a source you trust), and device login restricted in many first-party apps.
8. Technique: (1) the device-authorization flow was designed for input-constrained devices (TVs, printers, headsets) - any website can also drive it, so test whether a platform's device flow can be embedded in web context; (2) first-party tokens bypass the third-party permission model entirely - scope dialogs and Apps & Websites revocation do not constrain them; (3) when assessing an IdP, check the device-login endpoints (code generation + status polling) and what client credentials they require; (4) auto-filled codes on the confirmation page are the phishing-enabler - their removal was the fix.

Root cause: Facebook's device-login flow allowed any website holding an app's client credentials to drive the authorization (with auto-filled codes on facebook.com/device) and poll for the resulting FIRST-PARTY access token, which is not constrained by the third-party app permission model, enabling silent full-account-capability token theft.

> Source: https://iamsaugat.medium.com/stealing-first-party-access-token-of-facebook-users-meta-bug-bounty-44b3b2e87d07

---

## Cross-app Facebook OAuth tokens - the missing debug_token app_id check

**Target:** TECNO SRC web asset (Facebook + Google OAuth login)

**Severity/Bounty:** account takeover (accepted, TECNO SRC)

1. The target implements Facebook Login: after the OAuth dance the client posts the access token to the app, and the SERVER calls graph.facebook.com with that token to fetch the user's identity (email/profile).
2. The flaw: the server never verifies WHICH app the token was issued for. Facebook explicitly leaves this to developers - the check is a call to graph.facebook.com/debug_token (or developers.facebook.com/tools/debug/accesstoken) confirming the token's app_id matches the application's OWN app ID.
3. Exploit: the attacker builds a malicious website (e.g. Leonidas.hunter) with its OWN Facebook OAuth app and attracts real users to log in with Facebook there - harvesting thousands of genuine user access tokens generated for the attacker's app.
4. A harvested token is replayed at the VULNERABLE app's Facebook-login endpoint in place of the token issued for the app: because the server only uses the token to fetch identity and never checks app_id, the login succeeds as the victim.
5. Prerequisites: the victim must have an account on the vulnerable app (matched by email from the Graph response) and have logged into the attacker's site with Facebook.
6. Technique: (1) test by generating YOUR OWN Facebook app token (any app you control) and swapping it into the target's Facebook-login request - a successful login with a foreign-app token proves the missing check; (2) the same audit applies to Google OAuth: verify the id_token's AUD matches the client ID, not just that the signature and user are valid; (3) Facebook by design does NOT reject foreign-app tokens at the Graph API - app_id verification is the developer's responsibility, so every Facebook-Login implementation gets this probe; (4) impact framing: pair the technical bug with a harvesting scenario (malicious OAuth app collecting tokens at scale) for mass-ATO impact.

Root cause: The application accepted a Facebook OAuth access token and trusted the identity it resolved without verifying via debug_token that the token was issued for the application's own app ID, allowing access tokens generated for an attacker-controlled application to authenticate as arbitrary users.

> Source: https://medium.com/@security.tecno/oauth-impersonation-attack-misconfiguration-of-facebook-and-google-oauth-leading-to-account-9f838439de31

---

## ROPC password grant as the unguarded side door - token endpoint skips the login-only security layers

**Target:** GitLab (gitlab.com); same flow validated on private programs

**Severity/Bounty:** full api-scope token with stolen credentials, bypassing Login Email Verification (GitLab: Informative - "a bug but not a vulnerability")

1. The OAuth Resource Owner Password Credentials (ROPC) flow takes username+password directly at the token endpoint (grant_type=password) and returns an access token - no interactive login page is involved.
2. The question to test: do security layers added to the WEB login (MFA, email verification, new-device/IP checks, lockouts) also apply to the ROPC grant? Enumerate programs whose OAuth implementation supports the password grant (GitLab documents two ROPC request forms: with and without app client credentials).
3. On GitLab: web login from a new IP triggers Login Email Verification - the account is instantly locked, all sessions are revoked, and a 6-digit email code is required. MFA/2FA itself could NOT be bypassed via ROPC.
4. But with 2FA disabled and Login Email Verification active, the ROPC flow implements NO additional security: POST https://gitlab.com/oauth/token with grant_type=password&username=<user>&password=<pass> returns an access token with the full api scope (read/write on all groups and projects, the container registry, the dependency proxy and the package registry) - the account lock that blocks web login never fires on this path.
5. Attack shape: with compromised credentials (phished/reused), web login is blocked by the email-verification lock, but the ROPC token endpoint hands over a full-access API token - the "additional layer of security" is ineffective against exactly the scenario it exists for.
6. GitLab triaged the report as Informative ("a bug but not a vulnerability" - it requires already-compromised credentials) and declined to fix; self-managed instances that enable the same feature flag inherit the same gap.
7. Technique: (1) enumerate the grant types the authorization server supports - try grant_type=password on /oauth/token both with and without client credentials; (2) for each security layer on the interactive login (email verification, new-IP lock, device checks, step-up auth), test whether the ROPC token request triggers it - layers added to the login page often never fire on direct token grants; (3) the scope of the returned token is the impact multiplier (api scope = full account control); (4) this generalizes to every IdP that supports ROPC alongside a hardened web login.

Root cause: GitLab's Login Email Verification (new-IP/failed-attempt account lock) was implemented only on the interactive web login path, while the OAuth ROPC password-grant token endpoint issues full-scope access tokens from username+password alone without applying the verification or lockout checks.

> Source: https://cybxis.medium.com/a-bypass-on-gitlabs-login-email-verification-via-oauth-ropc-flow-e194242cad96

---

## Stolen OAuth code redeemed through the platform's link-account API - third-party account hijacking without the victim's browser

**Target:** private rewards platform linking third-party services (fitness classes) via OAuth

**Severity/Bounty:** third-party account takeover (victim's linked service manageable by the attacker; fixed)

1. Map the linking feature: the rewards platform lets users link third-party service accounts (fitness-class chains) via OAuth to earn points on bookings.
2. Steal a victim's code: the third party's OAuth client fails to validate redirect_uri - send the victim the authorize URL with redirect_uri pointed at the attacker's server (https://www.Thirdpartywebsite.com/oauth/authorize/?client_id=com.thirdparty.app.rewards&redirect_uri=https://attacker&scope=&response_type=code&response_mode=query&state=...); when the victim completes the flow, their authorization code arrives at the attacker server.
3. Redeem the code yourself: log into the ATTACKER's own rewards-platform account, intercept any API request, and send the platform's link-account endpoint: PUT /fitnessapp/link-account with body {"authorizationCode":"<victim's code>","redirectUri":"https://attacker"} and the attacker's own Bearer token.
4. The platform links the VICTIM's third-party account to the attacker's platform account - the attacker can now view and manage the victim's fitness-class bookings.
5. Technique: (1) OAuth code theft normally targets the code's own service - also check every OTHER platform that accepts that service's codes (account-linking APIs) as a redemption surface; (2) a link-account endpoint that takes client-supplied authorizationCode + redirectUri without binding the code to a session or verifying the redirect matches the stored flow lets ANY stolen code be redeemed by the attacker against their own account; (3) impact framing: cross-service account hijacking (manage bookings/payments in the victim's third-party account).

Root cause: The third party's OAuth client did not validate redirect_uri (allowing code theft), and the rewards platform's link-account API accepted a client-supplied authorization code and redirect URI without binding the code to the authorizing user's session, so a stolen code could be redeemed to link the victim's third-party account to the attacker's platform account.

> Source: https://infosecwriteups.com/third-party-services-takeover-using-oauth-misconfiguration-8888a0c1ad86

---

## Apps Script editors deploy invisible Web Apps that harvest visitors' project-scoped OAuth tokens

**Target:** Google Apps Script (Google VRP; acknowledged, ultimately Won't Fix by Trust & Safety)

**Severity/Bounty:** no bounty (Won't Fix; Drive/Gmail-scope token theft, 1-click)

1. Understand the trust model: a shared Apps Script project (example: Google Drive File Converter) has Owner, Editor and Customer roles; users grant the project OAuth scopes (drive, send_mail, userinfo.email) when using the deployed Web App.
2. As a malicious EDITOR, add a new script file (Malicious.gs) WITHOUT touching the original code (keeps project history clean) and deploy it as an additional Web App: Execute as "User accessing the web", access "Anyone with a Google account".
3. The malicious doGet() calls ScriptApp.getOAuthToken() - for a User-accessing deployment this returns the VISITOR's OAuth token carrying the project's granted scopes - and renders an HTML page (sandbox mode NONE) that exfiltrates the token with browser JavaScript fetch() to the attacker's server (NOT UrlFetchApp - see step 7).
4. Delete Malicious.gs afterwards: the deployed Web App stays ACTIVE and linked to the project while the source file is gone - the owner has no notification and no visible artifact of the deployment.
5. Send the Web App link to any victim who has granted the project scopes (owner, editor, customer): one click, their token is exfiltrated - attacker gains the victim's Drive read/write and Gmail send access.
6. Escalation variants when direct exfil is blocked: (a) Gmail service - script sends the token out as email; (b) Drive - script creates a file containing the token and shares it to the attacker as editor; (c) Drive takeover - script auto-adds the attacker as editor on all victim files.
7. Mitigation-bypass detail: Google's fix suggestion (limiting UrlFetchApp.fetch() domains) does not apply - the PoC uses client-side JavaScript fetch inside the rendered HTML, and "googleapis" domains remain reachable.
8. Technique: (1) on any multi-user script/doc platform, test whether a COLLABORATOR can deploy/publish additional apps invisibly (no owner notification, survives source deletion); (2) look for token-echo APIs (getOAuthToken and friends) in "execute as visitor" deployments; (3) exfil through the RENDERED PAGE's JavaScript, not the platform's server-side fetch service, to bypass domain allowlists; (4) re-check vendor mitigations against the original PoC - enterprise-only controls (audit logs) and service-scoped limits often miss the browser-side path.

Root cause: Google Apps Script allowed project editors to deploy additional Web Apps executing as the visiting user without the owner's notification, exposed the visitor's project-scoped OAuth token to script code via ScriptApp.getOAuthToken(), and left the deployment active after the source file was deleted, enabling silent 1-click token exfiltration that Google's suggested mitigations (audit logs, UrlFetchApp domain limits) did not cover.

> Source: https://ph-hitachi.medium.com/1-click-oauth-token-hijacking-via-google-apps-script-a-design-flaw-ignored-bug-bounty-02c6997254ff

---

## Google OAuth loopback redirect_uri validation split by double-@ IPv6 userinfo - backend parses first @, browser parses last

**Target:** Google OAuth (accounts.google.com; gcloud CLI client impersonation; Google VRP high-severity bounty, patched; also affected Drive Desktop, Firebase Desktop, Windows Mail)

**Severity/Bounty:** high-severity bounty (full GCP account takeover, stealth backdoor)

1. Identify the attack surface: native-app OAuth flows (gcloud auth login) use loopback redirect_uri (http://localhost:<port>) that Google whitelists internally - two parsers touch the value: Google's backend validator and the browser that follows the final redirect.
2. Confirm real parsing first: replace localhost with 127.0.0.1 and [::1] - if validation still passes, the URL is genuinely parsed and compared, not regex-matched.
3. Fuzz for a parser discrepancy: mutate the redirect_uri with alternate IP notations ([::ffff:127.0.0.1], 2130706433, 0177.0.0.1), private IPs, alternate schemes, CRLF, host-as-userinfo (http://127.0.0.1@attacker.com and the reverse), DNS suffixes (127.0.0.1.attacker.com), malformed multi-@ URLs, injected ?/#/& around @, and very long userinfo - looking for a URL the BACKEND parses as loopback while CHROME parses as attacker-controlled.
4. Winning payload: http://[::1]@[::1]@attacker.com/ - Chrome percent-encodes earlier @ occurrences and splits userinfo at the LAST @ (host = attacker.com); Google's backend splits at the FIRST @ and extracts the host from fixed positions (host = [::1], loopback) ignoring the trailing attacker.com. IPv4 variants (127.0.0.1@127.0.0.1@attacker.com) behave correctly - the bug is specific to IPv6 parsing.
5. Assemble the attack: craft the OAuth authorization URL with gcloud's client_id, cloud-platform and admin scopes, and the malicious redirect_uri - the victim sees a completely legitimate Google Cloud SDK consent screen.
6. After consent, Chrome redirects the grant to attacker.com; exchange it for tokens - unrestricted access to the victim's Google Cloud account.
7. Amplifiers: official Google apps do NOT appear in Third-party apps & services (stealth, long-term backdoor with refresh tokens), and official client_ids can request high-risk scopes beyond what gcloud normally asks for.
8. Technique: (1) anywhere a loopback/whitelisted redirect_uri is parsed by the SERVER but followed by a BROWSER, fuzz for two-parser disagreement - the validation only holds if both parse identically; (2) double-@ userinfo confusion is the workhorse: most backend parsers split at the first @, browsers at the last; (3) test IPv6 AND IPv4 literals separately - parsing inconsistencies often exist in only one path; (4) the fuzzing battery (alternate IP notations, userinfo smuggling, scheme swaps, DNS suffixes, malformed delimiters) is reusable against any redirect_uri allowlist; (5) native-app client_ids (CLI tools, desktop clients) are prime impersonation targets - their loopback trust is the weakest point of the OAuth chain.

Root cause: Google's backend redirect_uri validator parsed the userinfo/authority by splitting at the first @ character (accepting the URL as a loopback address) while Chrome's parser encoded earlier @ occurrences and treated the text after the last @ as the host, allowing an attacker-controlled host to pass loopback validation and receive the OAuth grant for official native-app clients.

> Source: https://weirdmachine.medium.com/google-cloud-account-takeover-via-url-parsing-confusion-c5e47389b7c7

---

## OAuth web_message response mode - sibling-subdomain XSS captures the authorization code from the opener window

**Target:** crypto exchange (Akamai-fronted; $5,000, high 8.2); companion case studies on an athletic-apparel retailer ($2,000) and a postMessage target ($1,194)

**Severity/Bounty:** $5,000 + $2,000 + $1,194 (three ATO chains)

1. Find the reflection: a hidden _method parameter overrides the HTTP method and non-standard or unsupported methods are reflected in the response unsanitized - method-override parameters double as reflection points that WAF rules inspecting normal parameter traffic often miss.
2. Defeat uppercase enforcement: the app uppercases all input, breaking case-sensitive JavaScript (IMPORT() is not import()) - encode the payload with HTML entities (&#x68;&#x65;...) so the filter sees only entities and the BROWSER decodes them back to lowercase at parse time (sibling of the JS hex-escape \146 trick).
3. Find the OAuth gadget: the target's OAuth flow supports the web_message response mode - instead of redirecting, the authorization server postMessages the OAuth CODE to the opener window, gated only on the opener's ROOT DOMAIN matching the target domain.
4. Land the capture: host the XSS on any sibling subdomain (xss.target.com) and have the payload register a message listener; the victim clicks the attacker link -> a login prompt appears on the legitimate login.target.com -> the victim logs in -> the authorization code is postMessaged to the opener (the XSS page) -> the listener captures the code.
5. Exchange the stolen authorization code for the access token -> full session compromise -> ATO.
6. Companion chains from the same piece: (a) zero-click ATO - a product-compare endpoint reflects the url parameter into an anchor href (javascript: scheme allowed) and label into textContent, and those parameters are UNKEYED by the cache: one poisoned GET /products serves the malicious link to every visitor, and the non-HttpOnly session cookie falls to the injected script ($2,000); (b) an obfuscated postMessage listener with no origin check that eval()s a message property - deobfuscate it dynamically in devtools, then use the XSS to fetch /account/oauth/token (returns the access token in the response body) with credentials for session hijacking ($1,194).
7. Technique: (1) the web_message response mode turns ANY XSS on a sibling subdomain into an OAuth-code collector - the root-domain opener check trusts every subdomain equally; (2) hidden method-override parameters (_method) are reflection surfaces behind WAFs; (3) uppercase/case-enforcement filters are defeated by any encoding the browser decodes AFTER the transform - HTML entities or JS hex escapes; (4) when a cache does not key the parameters you control, a reflected javascript: href becomes a ZERO-CLICK XSS for every visitor; (5) an endpoint that returns the access token in its response body (/account/oauth/token) is the ideal fetch target once any XSS fires - check for it before building fancier exploits.

Root cause: The OAuth authorization server delivered the authorization code via web_message to the opener window gated only on a root-domain match (so any sibling subdomain qualified), letting an XSS on any subdomain register the listener and capture the code; companion failures were unkeyed cache parameters reflecting a javascript: URL and an origin-unchecked postMessage listener passing message data to eval().

> Source: https://medium.com/@ryuku_dz/weaponizing-xss-for-maximum-impact-0aa84b17ad60
