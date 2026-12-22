# API Testing — Tips

43 tips, payloads and methodology notes.

## API Testing — Endpoint Discovery, Mass Assignment, SSPP — Overview

Finding and exploiting API vulnerabilities: exposed docs, unused endpoints, mass assignment, server-side parameter pollution in query strings and REST URLs.

---

## Tools

* **Burp Suite**: Manually modify requests to test duplicate parameters.
* **OWASP ZAP**: Intercept and manipulate HTTP parameters.

---

## Methodology

HTTP Parameter Pollution (HPP) is a web security vulnerability where an attacker injects multiple instances of the same HTTP parameter into a request. The server's behavior when processing duplicate parameters can vary, potentially leading to unexpected or exploitable behavior.

HPP can target two levels:

* Client-Side HPP: Exploits JavaScript code running on the client (browser).
* Server-Side HPP: Exploits how the server processes multiple parameters with the same name.

**Examples**:

```ps1
/app?debug=false&debug=true
/transfer?amount=1&amount=5000
```

---

## Methodology — Parameter Pollution Table

When ?par1=a&par1=b

| Technology                                      | Parsing Result           | outcome (par1=) |
| ----------------------------------------------- | ------------------------ | --------------- |
| ASP.NET/IIS                                     | All occurrences          | a,b             |
| ASP/IIS                                         | All occurrences          | a,b             |
| Golang net/http - `r.URL.Query().Get("param")`  | First occurrence         | a               |
| Golang net/http - `r.URL.Query()["param"]`      | All occurrences in array | ['a','b']       |
| IBM HTTP Server                                 | First occurrence         | a               |
| IBM Lotus Domino                                | First occurrence         | a               |
| JSP,Servlet/Tomcat                              | First occurrence         | a               |
| mod_wsgi (Python)/Apache                        | First occurrence         | a               |
| Nodejs                                          | All occurrences          | a,b             |
| Perl CGI/Apache                                 | First occurrence         | a               |
| Perl CGI/Apache                                 | First occurrence         | a               |
| PHP/Apache                                      | Last occurrence          | b               |
| PHP/Zues                                        | Last occurrence          | b               |
| Python Django                                   | Last occurrence          | b               |
| Python Flask                                    | First occurrence         | a               |
| Python/Zope                                     | All occurrences in array | ['a','b']       |
| Ruby on Rails                                   | Last occurrence          | b               |

---

## Methodology — Parameter Pollution Payloads

* Duplicate Parameters:

    ```ps1
    param=value1&param=value2
    ```

* Array Injection:

    ```ps1
    param[]=value1
    param[]=value1&param[]=value2
    param[]=value1&param=value2
    param=value1&param[]=value2
    ```

* Encoded Injection:

    ```ps1
    param=value1%26other=value2
    ```

* Nested Injection:

    ```ps1
    param[key1]=value1&param[key2]=value2
    ```

* JSON Injection:

    ```ps1
    {
        "test": "user",
        "test": "admin"
    }
    ```

---

## HTTP Parameter Pollution (HPP) Overview

HTTP Parameter Pollution (HPP) is a technique where attackers manipulate HTTP parameters to change the behavior of a web application in unintended ways. This manipulation is done by adding, modifying, or duplicating HTTP parameters. The effect of these manipulations is not directly visible to the user but can significantly alter the application's functionality on the server side, with observable impacts on the client side.

---

## HTTP Parameter Pollution (HPP) Overview — Example of HTTP Parameter Pollution (HPP)

A banking application transaction URL:

- **Original URL:** `https://www.victim.com/send/?from=accountA&to=accountB&amount=10000`

By inserting an additional `from` parameter:

- **Manipulated URL:** `https://www.victim.com/send/?from=accountA&to=accountB&amount=10000&from=accountC`

The transaction may be incorrectly charged to `accountC` instead of `accountA`, showcasing the potential of HPP to manipulate transactions or other functionalities such as password resets, 2FA settings, or API key requests.

#### **Technology-Specific Parameter Parsing**

- The way parameters are parsed and prioritized depends on the underlying web technology, affecting how HPP can be exploited.
- Tools like [Wappalyzer](https://addons.mozilla.org/en-US/firefox/addon/wappalyzer/) help identify these technologies and their parsing behaviors.

---

## HTTP Parameter Pollution (HPP) Overview — PHP and HPP Exploitation

**OTP Manipulation Case:**

- **Context:** A login mechanism requiring a One-Time Password (OTP) was exploited.
- **Method:** By intercepting the OTP request using tools like Burp Suite, attackers duplicated the `email` parameter in the HTTP request.
- **Outcome:** The OTP, meant for the initial email, was instead sent to the second email address specified in the manipulated request. This flaw allowed unauthorized access by circumventing the intended security measure.

This scenario highlights a critical oversight in the application's backend, which processed the first `email` parameter for OTP generation but used the last for delivery.

**API Key Manipulation Case:**

- **Scenario:** An application allows users to update their API key through a profile settings page.
- **Attack Vector:** An attacker discovers that by appending an additional `api_key` parameter to the POST request, they can manipulate the outcome of the API key update function.
- **Technique:** Utilizing a tool like Burp Suite, the attacker crafts a request that includes two `api_key` parameters: one legitimate and one malicious. The server, processing only the last occurrence, updates the API key to the attacker's provided value.
- **Result:** The attacker gains control over the victim's API functionality, potentially accessing or modifying private data unauthorizedly.

This example further underscores the necessity for secure parameter handling, especially in features as critical as API key management.

---

## HTTP Parameter Pollution (HPP) Overview — Parameter Parsing: Flask vs. PHP

The way web technologies handle duplicate HTTP parameters varies, affecting their susceptibility to HPP attacks:

- **Flask:** Adopts the first parameter value encountered, such as `a=1` in a query string `a=1&a=2`, prioritizing the initial instance over subsequent duplicates.
- **PHP (on Apache HTTP Server):** Contrarily, prioritizes the last parameter value, opting for `a=2` in the given example. This behavior can inadvertently facilitate HPP exploits by honoring the attacker's manipulated parameter over the original.

---

## HTTP Parameter Pollution (HPP) Overview — HPP Testing Notes (OWASP WSTG)

- HTTP standards do not define how to interpret multiple parameters with the same name, so behavior varies across stacks and components.
- When testing server-side HPP, duplicate each parameter in query strings or bodies and observe whether the application concatenates values, uses first/last, or errors.
- For client-side HPP, inject a URL-encoded `&` into a reflected parameter value (e.g., `%26HPP_TEST`) and look for decoded occurrences such as `&HPP_TEST` or `&amp;HPP_TEST` inside generated links or form actions.

---

## HTTP Parameter Pollution (HPP) Overview — Server-Side Parameter Pollution (SSPP) in Internal APIs

Some applications embed user input into server-side requests to internal APIs. If that input is not properly encoded, you can inject or override parameters in the internal request. Test any user input, including query parameters, form fields, headers, and URL path parameters.

Common probes:

- Add a new parameter with `%26` (URL-encoded `&`).
- Truncate the downstream query with `%23` (URL-encoded `#`).
- Override an existing parameter by duplicating it.

Example:

```http
GET /userSearch?name=peter%26name=carlos&back=/home
```

Potentially results in a server-side request like:

```http
GET /users/search?name=peter&name=carlos&publicProfile=true
```

---

## Parameter pollution by technology

These results were taken from [HTTP Parameter Pollution in 2024](https://medium.com/@0xAwali/http-parameter-pollution-in-2024-32ec1b810f89).

---

## JSON Injection — Duplicate keys

```ini
obj = {"test": "user", "test": "admin"}
```

The front-end might believe the first ocurrence while the backend uses the second ocurrence of the key.

---

## JSON Injection — Key Collision: Character Truncation and Comments

Certain characters aren't going to be correctly interpreted by the frontend but the backend will interpret them and use those keys, this could be useful to **bypass certain restrictions**:

```json
{"test": 1, "test\[raw \x0d byte]": 2}
{"test": 1, "test\ud800": 2}
{"test": 1, "test"": 2}
{"test": 1, "te\st": 2}
```

Note how in these cases the front end might think that `test == 1` and the backend will think that `test == 2`.

This can also by used to bypass value restrictions like:

```json
{"role": "administrator\[raw \x0d byte]"}
{"role":"administrator\ud800"}
{"role": "administrator""}
{"role": "admini\strator"}
```

---

## JSON Injection — **Using Comment Truncation**

```ini
obj = {"description": "Duplicate with comments", "test": 2, "extra": /*, "test": 1, "extra2": */}
```

Here we will use the serializer from each parser to view its respective output.

Serializer 1 (e.g., GoLang's GoJay library) will produce:

- `description = "Duplicate with comments"`
- `test = 2`
- `extra = ""`

Serializer 2 (e.g., Java's JSON-iterator library) will produce:

- `description = "Duplicate with comments"`
- `extra = "/*"`
- `extra2 = "*/"`
- `test = 1`

Alternatively, straightforward use of comments can also be effective:

```ini
obj = {"description": "Comment support", "test": 1, "extra": "a"/*, "test": 2, "extra2": "b"*/}
```

Java’s GSON library:

```json
{ "description": "Comment support", "test": 1, "extra": "a" }
```

Ruby’s simdjson library:

```json
{ "description": "Comment support", "test": 2, "extra": "a", "extra2": "b" }
```

---

## JSON Injection — **Inconsistent Precedence: Deserialization vs. Serialization**

```ini
obj = {"test": 1, "test": 2}

obj["test"] // 1
obj.toString() // {"test": 2}
```

---

## JSON Injection — Float and Integer

The number

```undefined
999999999999999999999999999999999999999999999999999999999999999999999999999999999999999999999999
```

can be decoded to multiple representations, including:

```undefined
999999999999999999999999999999999999999999999999999999999999999999999999999999999999999999999999
9.999999999999999e95
1E+96
0
9223372036854775807
```

These differing numeric representations can create parser inconsistencies.

---

## 2) Exploitation – Role Escalation via Mass Assignment

Once you know the bindable shape, include the privileged property in the same request.

Example: set `roles` to `ADMIN` on your own user resource:
```http
PUT /api/users/12934 HTTP/1.1
Host: target.example
Content-Type: application/json

{
  "id": 12934,
  "email": "user@example.com",
  "firstName": "Sam",
  "lastName": "Curry",
  "roles": [
    { "id": 1, "description": "ADMIN role", "name": "ADMIN" }
  ]
}
```
If the response persists the role change, re-authenticate or refresh tokens/claims so the app issues an admin-context session and shows privileged UI/endpoints.

Notes
- Role identifiers and shapes are frequently enumerated from the client JS bundle or API docs. Search for strings like `roles`, `ADMIN`, `STAFF`, or numeric role IDs.
- If tokens contain claims (e.g., JWT roles), a logout/login or token refresh is usually required to realize the new privileges.
- Test create flows too (`POST /register`, `POST /users`, invite flows, support-ticket creation). Some apps reject `role` changes on edit but still accept them on object creation.

---

## 3) Hidden-Field Recon Beyond the Obvious

- Inspect minified JS bundles for role strings and model names; source maps may reveal DTO shapes.
- Look for arrays/maps of roles, permissions, feature flags, workflow states, and checkout objects. Build payloads matching the exact property names and nesting.
- Compare **GET** responses with **POST/PUT/PATCH** request bodies. If the response object contains `discount`, `credit`, `role`, `status`, or nested `internal` objects not present in the request, try replaying them in the write request.
- Fetch machine-readable API docs if present (`/swagger.json`, `/v2/api-docs`, `/openapi.json`, GraphQL introspection). Hidden fields often appear in schemas even when the frontend never sends them.
- Use error oracles: sending an unexpected key with the wrong type can reveal whether the server actually tried to bind it.

Handy greps against a downloaded bundle:
```bash
strings app.*.js | grep -iE "role|admin|isAdmin|permission|status|tenant|owner|discount|credit" | sort -u
```

GraphQL introspection is especially useful when a mutation input type exists but the frontend only populates a subset of it:
```graphql
query IntrospectUserInput {
  __type(name: "UpdateUserInput") {
    inputFields {
      name
    }
  }
}
```

If changing `ownerId`, `organizationId`, or similar moves the object into another tenant/account, pivot into [IDOR / BOLA testing](idor.md) immediately because mass assignment often becomes the write-side primitive for a broader authorization break.

---

## 4) High-Value Abuse Patterns

**Nested relation / tenant hijack**
- Don’t stop at `role=admin`. In real APIs, reassigning `organizationId`, `accountId`, or `ownerId` is often more valuable because it can move your session, cart, invoice, API key, or ticket into another tenant.
- Nested payloads are common: `{"profile":{"organizationId":7}}`, `{"order":{"owner":{"id":7}}}`, `{"user":{"team":{"id":1}}}`.

**Business-flow tampering**
- Checkout and billing APIs often return fields like `credit`, `chosen_discount`, `price`, `coupon`, `refundAmount`, or `approved`. If those properties can be echoed back inside the write request, you may get free purchases, over-refunds, or approval bypasses.
- Partial-update routes are worth hammering because developers sometimes protect the main UI form but forget alternate JSON/API handlers.

**Downstream exploit chaining**
- Some mass-assignment bugs don’t end at privilege escalation. If you can set a backend-only processing option such as transcoding flags, template selectors, or webhook destinations, the impact can become command injection, SSRF, or arbitrary workflow execution.
- A classic example is a video object exposing an internal conversion parameter field: modifying that property may later influence a shell command when the media is processed.

---

## 5) Framework Pitfalls and Secure Patterns

The vulnerability arises when frameworks bind `req.body` directly onto persistent entities. Below are common mistakes and minimal, secure patterns.

**Node.js (Express + Mongoose)**

Vulnerable:
```js
// Any field in req.body (including roles/isAdmin) is persisted
app.put('/api/users/:id', async (req, res) => {
  const user = await User.findByIdAndUpdate(req.params.id, req.body, { new: true });
  res.json(user);
});
```
Fix:
```js
// Strict allow-list and explicit authZ for role-changing
app.put('/api/users/:id', async (req, res) => {
  const allowed = (({ firstName, lastName, nickName }) => ({ firstName, lastName, nickName }))(req.body);
  const user = await User.findOneAndUpdate({ _id: req.params.id, owner: req.user.id }, allowed, { new: true });
  res.json(user);
});
// Implement a separate admin-only endpoint for role updates with server-side RBAC checks.
```

**Ruby on Rails**

Vulnerable (no strong parameters):
```rb
def update
  @user.update(params[:user]) # roles/is_admin can be set by client
end
```
Fix (strong params + no privileged fields):
```rb
def user_params
  params.require(:user).permit(:first_name, :last_name, :nick_name)
end
```

**Laravel (Eloquent)**

Vulnerable:
```php
protected $guarded = []; // Everything mass-assignable (bad)
```
Fix:
```php
protected $fillable = ['first_name','last_name','nick_name']; // No roles/is_admin
```

**Django / ModelForms**

Vulnerable pattern:
```py
class UserForm(ModelForm):
    class Meta:
        model = User
        fields = "__all__"  # exposes server-managed fields if reused in self-service flows
```
Fix:
```py
class UserProfileForm(ModelForm):
    class Meta:
        model = User
        fields = ["first_name", "last_name", "nick_name"]
```

**Spring Boot (Jackson)**

Vulnerable pattern:
```java
// Directly binding to entity and persisting it
public User update(@PathVariable Long id, @RequestBody User u) { return repo.save(u); }
```
Fix: Map to a DTO with only allowed fields and enforce authorization:
```java
record UserUpdateDTO(String firstName, String lastName, String nickName) {}
```
Then copy allowed fields from DTO to the entity server-side, and handle role changes only in admin-only handlers after RBAC checks. Use `@JsonIgnore` on privileged fields if necessary and reject unknown properties.

**ASP.NET Core**

Vulnerable pattern:
```csharp
[HttpPost]
public async Task<IActionResult> Edit(int id, User user) {
    _db.Update(user);
    await _db.SaveChangesAsync();
    return Ok(user);
}
```
Fix: bind to a dedicated view model / DTO and map explicitly:
```csharp
public record UserUpdateDto(string FirstName, string LastName, string NickName);
```
Microsoft explicitly treats this as **overposting** and recommends view models over binding entity classes directly, especially on edit paths.

**FastAPI / Pydantic**

Use separate input models for self-service routes and reject extras instead of reusing a broad DB model:
```py
from pydantic import BaseModel

class UserUpdate(BaseModel):
    model_config = {"extra": "forbid"}
    first_name: str | None = None
    last_name: str | None = None
    nick_name: str | None = None
```

**Go (encoding/json)**
- Ensure privileged fields use `json:"-"` and validate with a DTO struct that includes only allowed fields.
- Consider `decoder.DisallowUnknownFields()` and post-bind validation of invariants (`roles` cannot change in self-service routes).

---

## Rate limit bypass techniques — Exploring Similar Endpoints

During an authorized test, compare variations of the protected endpoint, such as `/api/v3/sign-up`, `/Sign-up`, `/SignUp`, `/signup`, `/api/v1/sign-up`, and `/api/sign-up`. A bypass here normally indicates that canonicalization or routing happens after the rate-limit decision.

---

## Rate limit bypass techniques — Incorporating Blank Characters in Code or Parameters

Test whether the limiter and application normalize delimiters differently. Candidates include a NUL (`%00`), CRLF (`%0d%0a`), CR (`%0d`), LF (`%0a`), horizontal tab (`%09`), form feed (`%0c`), and space (`%20`). For example, `code=1234%0a` may produce a different limiter key even if the application later trims the newline. `%0d%0a` is a two-character line break, not a blank byte; malformed control characters can also be rejected by proxies before reaching the application.

---

## Rate limit bypass techniques — Manipulating IP Origin via Headers

Test which signal the application uses as the client IP. Spoofable headers matter only when a trusted proxy or the application accepts them from an untrusted client; a secure edge should overwrite them and trust forwarded values only from known proxy hops. Candidate headers include `X-Originating-IP`, `X-Forwarded-For`, `X-Remote-IP`, `X-Remote-Addr`, `X-Client-IP`, `X-Host`, and `X-Forwarded-Host`, including duplicate `X-Forwarded-For` fields. Loopback values are shown for parser testing but can activate separate trust paths, so use controlled addresses first.

```bash
X-Originating-IP: 127.0.0.1
X-Forwarded-For: 127.0.0.1
X-Remote-IP: 127.0.0.1
X-Remote-Addr: 127.0.0.1
X-Client-IP: 127.0.0.1
X-Host: 127.0.0.1
X-Forwarded-Host: 127.0.0.1
```

---

## Changing Other Headers

Compare other possible limiter keys such as `User-Agent`, device identifiers, and cookies. If rotating one changes the quota while the account and operation remain identical, document that the limiter is keyed to a client-controlled value.

---

## Leveraging API Gateway Behavior

Some API gateways key rate limits on a combination of path and parameters. Varying an ignored parameter, such as `/resetpwd?someparam=1`, can reveal that each syntactically distinct request receives a separate quota.

---

## Logging into Your Account Before Each Attempt

Logging into a controlled account before each attempt, or each small set of attempts, can reveal whether issuing a new session resets the counter. In Burp Intruder, a Pitchfork attack can rotate test credentials or session tokens while following the same redirect flow. Also test whether lockout applies to the account, the source, or both; account lockout must resist distribution across sessions and IP addresses.

---

## Utilizing Proxy Networks

With explicit authorization, controlled egress nodes can establish whether a limiter is only source-IP based. Do not use unknown public/open proxies: they can record credentials and may route test traffic through systems whose owners did not consent.

---

## Splitting the Attack Across Different Accounts or Sessions

If the target system applies rate limits on a per-account or per-session basis, distributing the attack or test across multiple accounts or sessions can help in avoiding detection. This approach requires managing multiple identities or session tokens, but can effectively distribute the load to stay within allowable limits.

---

## Keep Trying

Note that even if a rate limit is in place you should try to see if the response is different when the valid OTP is sent. In [**this post**](https://mokhansec.medium.com/the-2-200-ato-most-bug-hunters-overlooked-by-closing-intruder-too-soon-505f21d56732), the bug hunter discovered that even if a rate limit is triggered after 20 unsuccessful attempts by responding with 401, if the valid one was sent a 200 response was received.

---

---

## Abusing HTTP/2 multiplexing & request pipelining (2023-2025)

A misconfigured limiter may count **TCP connections** rather than the HTTP/2 request streams multiplexed inside each connection. Test whether many streams on one authorized connection consume one quota unit or one unit per request; a correct application-level limiter counts the protected operation independently of transport reuse.

```bash
```

---

## GraphQL aliases & batched operations

GraphQL aliases allow one operation to invoke a field several times under different response names. If throttling counts only HTTP requests rather than sensitive resolver invocations, aliases can bypass login or password-reset limits; properly instrumented resolvers still enforce a limit per attempt.

```graphql
mutation bruteForceOTP {
  a: verify(code:"111111") { token }
  b: verify(code:"222222") { token }
  c: verify(code:"333333") { token }
  # … add up to dozens of aliases …
}
```

Inspect each alias's field or error entry in the single GraphQL response. There is only one HTTP status for the entire response, so an individual alias does not independently “return 200”; the successful field may instead contain a token while other fields contain errors or null values.

PortSwigger's GraphQL testing guidance demonstrates the alias-based rate-limit bypass.

---

## Abuse of *batch* or *bulk* REST endpoints

Some APIs expose helper endpoints such as `/v2/batch` or accept an **array of objects** in the request body. If the limiter is placed in front of the *legacy* endpoints only, wrapping multiple operations inside a single bulk request may completely sidestep the protection.

```json
[
  {"path": "/login", "method": "POST", "body": {"user":"bob","pass":"123"}},
  {"path": "/login", "method": "POST", "body": {"user":"bob","pass":"456"}}
]
```

---

## Timing the sliding-window

A **fixed-window** limiter resets on a boundary (for example, every minute). If that boundary is known from a response such as `X-RateLimit-Reset: 27`, send the maximum authorized test burst just before it and another immediately afterward. Sliding-window, token-bucket, and leaky-bucket algorithms do not all have the same hard reset behavior.

```
|<-- 60 s window ‑->|<-- 60 s window ‑->|
       ######                 ######
```

This boundary burst can approach twice the nominal fixed-window allowance over a short interval.

---

## Upgrading to WebSockets / gRPC streaming after the handshake

Some edge products inspect the initial WebSocket upgrade request but not the messages inside the established connection. Cloudflare documents this limitation for its WAF; an application-level WebSocket limiter may still inspect and throttle every message. gRPC behavior depends on the proxy and application and must be tested separately.

Practical workflow:

```bash
```

---

## Exploiting CDN PoP‑sharded counters

Some CDNs shard rate-limit counters **per data center/PoP instead of globally**. Cloudflare documents that its counters are not shared across data centers, which can allow one quota per PoP for the same key. Validate this only with controlled egress nodes included in the test authorization.

Example layout using a tester-owned proxy list:

```bash
for p in $(cat proxies.txt); do
  HTTPS_PROXY=$p curl -s -X POST https://target/api/login -d @payload.json &
done
wait
```

Make sure the limiter key is not per-account; otherwise also rotate user IDs / session tokens.

---

---

## Harvest a rotating client-side API token from an unauthenticated request with selenium-wire

If an app sends a hard-coded-then-rotating `X-Api-Token` header, check whether an unauthenticated bootstrap request carries it - in this case `GET /server/status` did, even before login. Instead of hard-coding the token, capture it at runtime: with `selenium-wire`, `driver.get('https://target/')`, then walk `driver.requests` for the bootstrap URL and read `request.headers['X-Api-Token']`; feed that value into `requests` for the rest of the API automation. The same trick applies to `Authorization`, `x-csrf-token` and `X-Client-Id`-style headers, and to any pre-login or guest-session endpoint that issues a credential the UI then attaches to every later call.

> Source: https://arnavtripathy98.medium.com/bypassing-api-restrictions-once-again-for-fun-and-profit-f1abba409bbc

---

## Adobe Experience Manager: /crx/de and /crx/explorer stay unauthenticated on unpatched instances

AEM exposes authoring/CRX endpoints that should be admin-only: `/crx/de`, `/crx/de/index.jsp`, `/crx/explorer/browser/index.jsp`, `/crx/explorer/index.jsp`, `/crx/explorer/nodetypes/index.jsp`, `/crx/explorer/ui/search.jsp?Path=&Query=` and `/crx/explorer/ui/namespace_editor.jsp`. Fingerprint AEM from `/content/`, `/etc/`, `/libs/` paths and `wcmmode=disabled`, then fuzz with the AEM-List wordlist (clarkvoss/AEM-List) or the `aem-cms` nuclei template. On the authoring instance in this report `namespace_editor.jsp` answered without authentication; report the reachable CRX console pages together with the ACL that should have blocked them.

> Source: https://realm3ter.medium.com/aem-bug-in-adobe-416763d3ad04

---

## AEM dispatcher bypass: /content/.children.N.json lists the repository

On an Adobe Experience Manager site where `/content/...` returned 403 through the dispatcher, appending `.children.400.json` to a valid path (`/content/.children.400.json`, `/content/<site>/.children.1.json`) returned the child nodes - directory and file lists, then recursively their properties. A bare `.json` on a directory also renders its node data (the CVE-2016-0957 class). Enumerate valid content paths from public pages, the sitemap and JS, then walk the children tree; keep it read-only.

> Source: https://medium.com/@muslimfrompk/how-i-found-my-first-p1-vulnerability-by-bypassing-adobe-dispatcher-and-accessing-all-of-websites-10fe918e1782

---

## The endpoints the web app does not show you are in the mobile client

The mobile app of the target calls a chat service on its own domain (`xxx-lb.api.xxx.com`), and the endpoint that lists the other users of a chat was nowhere in the web application. It surfaced when the Android client was decompiled (save the installed APK, run `jadx -d out app.apk`) and the API class - `ChatApi.java` - was read: it named the full URL, the parameters and the header the SDK expects. Calling it with the chat token returned the user list, and the free-text `query` parameter turned out to be filterable, so 100 users came back per request - a PII leak of the whole user base. The general move: the API surface of a product is always larger than the surface of its web front end, and the client binary is the map. (Under the workspace rules we do not fetch target binaries ourselves - this note is the method, not an instruction to download anything.)

> Source: https://medium.com/@blackarazi/how-i-helped-indonesian-startup-company-to-prevent-millions-of-pii-data-leaks-55ef3edbd35d

---

## Flip the feature flags in the response and see what the server really enforces

A premium-only feature (ad removal, here) was gated by a flag in the JSON response: `{"areAdsDisabled":false}`. Rewriting `false` to `true` in Burp's response gave the feature to a free account - but note what that proves and what it does not: it proves the flag is client-side, and it is only a real finding if the server also honours it. The technique is still valuable as recon: search every JSON response for boolean flags that describe entitlements (`isAdmin`, `hasPremium`, `isVerified`, `canDelete`) and try each one on a low-privilege account. Where the effect is purely visual, it is a hardening note; where the same flag unlocks an API call, it is a report - so always replay the privileged call afterwards with the low-privilege session.

> Source: https://medium.com/@zikola1/response-manipulation-lead-to-premium-feature-by-normal-user-reward-of-500-43381f769ab1

---

## 5 methods to discover hidden APIs beyond the visible UI

The buttons on screen show only a partial API picture (other privilege levels hold more APIs, undocumented endpoints exist without UI, and old APIs outlive their removed UI). Discover them via: (1) public API documentation - Swagger/WSDL/developer docs (e.g. Uber's) revealing endpoints, expected params, required headers, auth levels; hunt exposed /swagger, /openapi.json, WSDL files and load them into Postman; (2) client-side JavaScript analysis for API routes and base URLs; (3) API-path fuzzing with endpoint wordlists on discovered base paths; (4) GraphQL introspection where a /graphql surface exists; (5) JS bundle + source-map archaeology for removed-but-alive endpoints - each discovered endpoint is then tested at every privilege level you hold.

> Source: https://medium.com/@red.whisperer/5-methods-i-use-to-discover-apis-6d646baa3ffb

---

## Sparse-fieldset parameters bypass field allowlists - presets are enforced, individual field names fall through to the raw model

E-learning platform (Udemy-shaped api-2.0 surface), HackerOne High, fully unauthenticated. The public REST API supports a fields[course]= / fields[user]= sparse-fieldset parameter letting clients choose which fields to receive. The presets (@all, @default) enforce an allowlist of public fields - but requesting an INDIVIDUAL field BY NAME bypasses the preset logic entirely: the serializer falls through to the raw model definition and returns any existing model field. Extracted with no login: quality_review_process (internal quality_score + admin_rating - the ranking algorithm's raw inputs), content_collections (enterprise customer names, government contracts, a '[DO NOT USE] - Security Testing Collection', active A/B experiment strategies), and - the pivot - the REVIEWS endpoint accepting fields[user]=surname,created,locale,permissions while the DIRECT /users/ endpoint returns 403: the front door was locked, the back window (user model embedded in reviews) was open. Bonus: is_banned, earnings, marketing flags via @all on other endpoints. Root cause: the field allowlist was designed for presets only, never for arbitrary named-field requests (OWASP API3:2023 Broken Object Property Level Authorization). Battery: (1) on any API with fields[]/include[]/expand[]/sparse-fieldset parameters, request sensitive-sounding INTERNAL field names individually - the preset allowlist frequently does not cover named-field requests; (2) diff the preset response against @all and against individually-named fields to map the enforcement gap precisely; (3) when a direct object endpoint 403s, probe the SAME model's fields through every relation/list endpoint that embeds it (reviews -> user, orders -> customer); (4) harvest candidate field names from error messages, API docs, JS bundles and preset responses, then name them one by one.

> Source: https://medium.com/@krithickcyber/unauthenticated-api-field-bypass-leaking-internal-scores-enterprise-data-user-pii-5b695be10897
