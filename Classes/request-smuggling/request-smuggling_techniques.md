# HTTP Request Smuggling — Techniques

14 step-by-step write-ups.

## Exploitation scenario

**Target:** N/A (reference: HACKTRICKS)

1. The attacker controls `evil.com`, which terminates on the same shared edge as `internal.company`.
2. The victim opens `https://evil.com/` and the browser establishes an HTTP/2 or HTTP/3 connection.
3. The attacker causes the victim to request `https://internal.company/...` (for example via an `<img>`, `fetch()`, or redirect chain).
4. The browser reuses the **existing** connection because the endpoint looks authoritative for both origins.
5. If the edge only validated the **first** request, the later request to `internal.company` is routed or authorized using stale connection state.

> [!NOTE]
> A hardened deployment may respond with **`421 Misdirected Request`** when a reused connection is not valid for the new authority. Seeing `421` is usually a good sign: the server noticed the connection was coalesced but refused to trust it.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## HTTP/2 workflow

**Target:** N/A (reference: HACKTRICKS)

1. In **Burp Repeater**, enable **Allow HTTP/2 ALPN override** so you can test **hidden HTTP/2** support even when the server does not advertise it.
2. Send an initial request to an allowed host / authority.
3. Reuse the **same Repeater tab / same connection** and change only `:authority` (or the target path) for the next request or stream.
4. Repeat the exact same second request from a **fresh connection** as a control.
5. A genuine issue normally shows a routing / authorization difference that exists **only** on the reused connection.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Using HTTP request smuggling to exploit reflected XSS

**Target:** N/A (reference: HACKTRICKS)

HTTP Request Smuggling can be leveraged to exploit web pages vulnerable to **Reflected XSS**, offering significant advantages:

- Interaction with the target users is **not required**.
- Allows the exploitation of XSS in parts of the request that are **normally unattainable**, like HTTP request headers.

In scenarios where a website is susceptible to Reflected XSS through the User-Agent header, the following payload demonstrates how to exploit this vulnerability:

```
POST / HTTP/1.1
Host: ac311fa41f0aa1e880b0594d008d009e.web-security-academy.net
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:75.0) Gecko/20100101 Firefox/75.0
Cookie: session=ac311fa41f0aa1e880b0594d008d009e
Transfer-Encoding: chunked
Connection: keep-alive
Content-Length: 213
Content-Type: application/x-www-form-urlencoded

0

GET /post?postId=2 HTTP/1.1
Host: ac311fa41f0aa1e880b0594d008d009e.web-security-academy.net
User-Agent: "><script>alert(1)</script>
Content-Length: 10
Content-Type: application/x-www-form-urlencoded

A=
```

This payload is structured to exploit the vulnerability by:

1. Initiating a `POST` request, seemingly typical, with a `Transfer-Encoding: chunked` header to indicate the start of smuggling.
2. Following with a `0`, marking the end of the chunked message body.
3. Then, a smuggled `GET` request is introduced, where the `User-Agent` header is injected with a script, `<script>alert(1)</script>`, triggering the XSS when the server processes this subsequent request.

By manipulating the `User-Agent` through smuggling, the payload bypasses normal request constraints, thus exploiting the Reflected XSS vulnerability in a non-standard but effective manner.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## `Transfer-Encoding` normalization bugs + HTTP/1.0 close-delimited fallback

**Target:** N/A (reference: HACKTRICKS)

Another useful pattern is:

1. The proxy sees that `Transfer-Encoding` is present, so it strips `Content-Length`.
2. The proxy **fails to normalize TE correctly**.
3. The proxy now has **no recognized framing** and falls back to **close-delimited request bodies** for HTTP/1.0.
4. The backend correctly understands TE and treats bytes after `0\r\n\r\n` as a new request.

Common ways to trigger this:

- **Comma-separated TE list not parsed**:

```http
GET / HTTP/1.0
Host: target.com
Connection: keep-alive
Transfer-Encoding: identity, chunked
Content-Length: 29

0

GET /admin HTTP/1.1
X:
```

- **Duplicate TE headers not merged**:

```http
POST /legit HTTP/1.0
Host: target.com
Connection: keep-alive
Transfer-Encoding: identity
Transfer-Encoding: chunked

0

GET /admin HTTP/1.1
Host: target.com
X:
```

The important audit checks are:

- Does the front-end parse the **last** TE token, as required when `chunked` is last?
- Does it use **all** `Transfer-Encoding` headers instead of just the first one?
- Can you force **HTTP/1.0** to trigger a read-until-close body mode?
- Does the proxy ever allow **close-delimited request bodies**? That is a high-value desync smell by itself.

This class often looks like CL.TE from the outside, but the real primitive is: **TE present --> CL stripped --> no valid framing recognized --> request body forwarded until close**.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Defensive measures

**Target:** N/A (reference: HACKTRICKS)

1. **Use upstream HTTP/2 end-to-end whenever possible** – removing the H2→H1 translation step is the cleanest fix.
2. **Enforce RFC 9113 on ingress** – reject HTTP/2 requests carrying connection-specific headers; only allow `te: trailers`; reject mismatched `content-length` values.
3. **Strip and regenerate body-length metadata on downgrade** – never forward attacker-supplied `Content-Length` / `Transfer-Encoding` into the downgraded request.
4. **Normalize before mapping to HTTP/1.1** – reject or canonicalize CR, LF, colon, obs-fold, and non-ASCII bytes in header names, header values, and pseudo-headers *before* routing / rewrite logic.
5. **Reduce or isolate upstream connection reuse** – if you are stuck on upstream HTTP/1.1, limiting shared back-end connections sharply reduces queue-poisoning impact.
6. **Strip `Upgrade` unless it is explicitly required for WebSocket** – prevents `h2c` tunnelling.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Exploitation workflow (H2.TE example)

**Target:** N/A (reference: HACKTRICKS)

```http
:method: POST
:path: /login
:scheme: https
:authority: example.com
content-length: 13      # ignored by the edge
transfer-encoding: chunked

5;ext=1\r\nHELLO\r\n
0\r\n\r\nGET /admin HTTP/1.1\r\nHost: internal\r\nX: X
```
1. The **front-end** reads exactly 13 bytes (`HELLO\r\n0\r\n\r\nGE`), thinks the request is finished and forwards that much to the origin.
2. The **back-end** trusts the TE header, keeps reading until it sees the *second* `0\r\n\r\n`, thereby consuming the prefix of the attacker’s second request (`GET /admin …`).
3. The remainder (`GET /admin …`) is treated as a *new* request queued behind the victim’s.

Replace the smuggled request with:
* `POST /api/logout` to force session fixation
* `GET /users/1234` to steal a victim-specific resource

If you can only poison requests on your **own** client-mapped upstream connection, the bug can still be useful for cache poisoning, internal-header leaks, or front-end control bypass. For those reuse-locked cases, pivot to [HTTP Connection Request Smuggling](../http-connection-request-smuggling.md).
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Identifying a downgrade chain

**Target:** N/A (reference: HACKTRICKS)

1. Use **ALPN** in a TLS handshake (`openssl s_client -alpn h2 -connect host:443`) or **curl**:
   ```bash
   curl -v --http2 https://target
   ```
   If `* Using HTTP2` appears, the edge speaks H2.
2. If the site *looks* HTTP/1.1-only, probe for **hidden HTTP/2** anyway:
   ```bash
   curl --http2-prior-knowledge https://target
   ```
   Some stacks support H2 but forget to advertise it via ALPN, which means you would otherwise miss downgrade-only bugs.
3. Send a deliberately malformed CL/TE request *over* HTTP/2 (Burp Repeater can force HTTP/2). If the response is an HTTP/1.1-style error such as `400 Bad chunk` or a back-end-specific parse failure, you have strong evidence that the edge converted the traffic for an HTTP/1 parser downstream.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Why downgrades happen

**Target:** N/A (reference: HACKTRICKS)

1. Browsers already speak HTTP/2, but much legacy origin infrastructure still only understands HTTP/1.1.
2. Reverse-proxies (CDNs, WAFs, load-balancers) therefore terminate TLS + HTTP/2 at the edge and **rewrite every request as HTTP/1.1** for the origin.
3. That translation layer has to emit a single, valid HTTP/1.1 body delimiter for the origin.
4. RFC 9113 is stricter than many downgrade implementations:
   * connection-specific headers such as `transfer-encoding`, `upgrade`, `keep-alive`, or `proxy-connection` make the HTTP/2 message malformed;
   * `te` is only valid as `te: trailers`;
   * if `content-length` is present, it must match the sum of the DATA frame payload lengths.

Whenever the front-end trusts the HTTP/2 frame length **but** the back-end trusts CL or TE, an attacker can force them to disagree.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## TRACE as a reflection gadget

**Target:** N/A (reference: HACKTRICKS)

A very practical update is to use a **smuggled `TRACE` request** as the response-body generator when the target has no obvious reflection endpoint. `TRACE` reflects the request received by the backend, often including proxy-added headers (`X-Forwarded-For`, downgraded `HTTP/1.1` start-lines, etc.), so it can be combined with a smuggled `HEAD` to turn a queue desync into **attacker-controlled reflected bytes** in the victim response.

Typical pattern:

1. Smuggle a `HEAD` so the proxy expects a response body length but the backend only sends headers.
2. Immediately smuggle `TRACE /...` with attacker-controlled headers and enough padding.
3. The `TRACE` response becomes the missing body of the `HEAD` response.
4. Reuse it for **content confusion**, **response splitting**, **cache poisoning**, or simply to learn how the proxy rewrites requests before they reach the backend.

```http
GET / HTTP/1.1
Host: target
Content-Length: 150

HEAD / HTTP/1.1
Host: target

TRACE / HTTP/1.1
Host: target
X-Pad: ...padding...
X: <script>alert(1)</script>
```

Even if the edge blocks `TRACE`, smuggling can hide it from the front-end/WAF and deliver it directly to the backend. This is especially interesting in HTTP/2→HTTP/1 downgrade scenarios where the downgraded request line and injected proxy headers are reflected back in the `TRACE` body.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## HTTP Request Smuggling

**Target:** N/A (reference: personal security KB)

1. Identify front-end/back-end architecture (load balancer, CDN, reverse proxy)
2. Test CL.TE: Content-Length + Transfer-Encoding: chunked — if back-end uses TE, leftover after chunk-0 poisons buffer
3. Test TE.CL: TE chunked + Content-Length — if back-end uses CL, sends less than TE body, timeout = confirmed
4. Confirm via differential responses: smuggle GET /404, follow-up gets 404
5. Exploit: capture other users' requests, bypass front-end security, reflected XSS via error pages
6. ALWAYS force HTTP/1.1 — HTTP/2 front-ends strip Transfer-Encoding header

Root cause: N/A (reference technique, no target context)

---

## HTTP Request Smuggling (CL.TE and TE.CL) on the Same Host ($500)

**Target:** HackerOne private program (clapmyarticle.com)

**Severity/Bounty:** $500

1. Intercept a normal `GET /` request and send it to Repeater.
2. Test CL.TE: send `Content-Length` and `Transfer-Encoding: chunked` together with a smuggled prefix in the body and observe the desync (delayed/duplicated response).
3. Test TE.CL: reverse the precedence (TE processed by the front end, CL by the back end) and send the smuggled request.
4. Confirm both variants on the same host by poisoning the next request/response.
5. Report the CL.TE and TE.CL smuggling with the raw request pairs.
Root cause: The front-end and back-end disagreed on `Content-Length` vs `Transfer-Encoding: chunked`, so crafted requests were split differently at each hop, enabling request smuggling.

> Source: https://medium.com/@bugbounty_learners/today-how-to-get-500-bounty-on-hackerone-p3-345fa44f76a3

---

## Worldwide Akamai edge response-queue poisoning via hop-by-hop Content-Length ($50K+)

**Target:** Akamai CDN (private Whitejar program)

**Severity/Bounty:** $50,000+

1. The target sits behind Akamai and the WAF blocks common payloads; start mixing esoteric header combinations.
2. Specify `Connection: Content-Length`: the first Akamai proxy treats Content-Length as hop-by-hop and strips it, turning the body into a second request.
3. The second proxy resolves both requests but only one response is expected, so the extra response is queued.
4. The queued response is then served to other users - response-queue poisoning that scaled across Akamai edge nodes (reported as cache poisoning).
Root cause: Akamai's proxy chain honours attacker-declared hop-by-hop headers, so Content-Length is removed between hops and the request body is re-parsed as a second request, desynchronising the response queue.

> Source: https://medium.com/@jacopotediosi/worldwide-server-side-cache-poisoning-on-all-akamai-edge-nodes-50k-bounty-earned-f97d80f3922b

---

## CL.0 desync over an HTTP/2-to-HTTP/1.1 downgrade reached /admin that 404s directly ($150)

**Target:** Public bug bounty program - abc.example.com (ports 80 and 443)

**Severity/Bounty:** $150

1. Note that both ports are open (80 and 443). On port 80 the edge downgraded HTTP/2 to HTTP/1.1 - the prerequisite for a client-side desync (CSD).
2. In Burp Repeater, turn OFF the automatic Content-Length update, and change the Connection header from `close` to `keep-alive`.
3. Build the CL.0 pair: a POST whose declared Content-Length does not match the bytes actually forwarded, followed by the request you want the back end to serve on the same connection.
4. Send both with Repeater's group tab ("send group in sequence (single connection)") and inspect the response stream - receiving the second response confirms the front-end/back-end framing disagreement.
5. `GET /admin` directly returns 404, but the same path sent as the smuggled second request returns the admin dashboard - a path the edge hides.
6. Report the desync with the port-80 downgrade, the exact framing and the smuggled `/admin` response as proof; paid $150.
Root cause: The front end and back end disagreed about the framing of the POST body on the HTTP/1.1 downgrade path, so bytes the edge treated as a body were parsed by the back end as a new request - letting a smuggled `GET /admin` reach a route the edge returns 404 for.

> Source: https://bpandasec.medium.com/client-side-desync-attack-cl-0-request-smuggling-bounty-of-150-327d3aeaeea6

---

## Smuggling through the security appliance's own rewrite rule: `\x0d\0aTransfer-Encoding: chunked` in a header value

**Target:** Application behind an F5/ASM-style ruleset engine (bug bounty)

**Severity/Bounty:** $3,000 (request smuggling)

1. The edge device (a ruleset-engine based security product) supports hexadecimal escape sequences in its string functions, including `concat()` in header rewrite rules.
2. Write a dynamic header rewrite rule with the value `concat("-", "\\x0d\\0aTransfer-Encoding: chunked")`: the escape sequence is decoded into a real CRLF inside the header value.
3. The rule injects that CRLF into the outgoing request, so the header block ends early and a second header (`Transfer-Encoding: chunked`) appears - the front end and the origin now disagree about the request length.
4. Pair it with a crafted POST body (`0\\r\\n\\r\\nGET / HTTP/1.1\\r\\nHost: internal.example.com\\r\\n\\r\\n`) so the smuggled request is prefixed by a zero-length chunk.
5. The result is a classic CL/TE desync: the edge sees one request, the origin sees two, and the smuggled one is executed against an internal host.
6. Report it as a security-appliance misconfiguration, not just an application bug: the rewrite rules of the edge product must not be able to inject newlines into request headers.
Root cause: The security appliance decoded hex escape sequences inside a header rewrite rule and emitted the resulting CRLF into the request, which let an attacker forge headers and desynchronise the front end from the origin.

> Source: https://medium.com/@avbhijitdutta99/bonus-my-3000-request-smuggling-report-292b5aee1bf8
