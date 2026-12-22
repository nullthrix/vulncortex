# HTTP Parameter Pollution — Tips

4 tips, payloads and methodology notes.

## HTTP Parameter Pollution

> HTTP Parameter Pollution (HPP) is a Web attack evasion technique that allows an attacker to craft a HTTP request in order to manipulate web logics or retrieve hidden information. This evasion technique is based on splitting an attack vector between multiple instances of a parameter with the same name (?param1=value&param1=value). As there is no formal way of parsing HTTP parameters, individual web technologies have their own unique way of parsing and reading URL parameters with the same name. Some taking the first occurrence, some taking the last occurrence, and some reading it as an array. This behavior is abused by the attacker in order to bypass pattern-based security mechanisms.

> Source: PayloadAllTheThings

---

## HTTP Parameter Pollution — Methodology

HTTP Parameter Pollution (HPP) is a web security vulnerability where an attacker injects multiple instances of the same HTTP parameter into a request. The server's behavior when processing duplicate parameters can vary, potentially leading to unexpected or exploitable behavior. HPP can target two levels: * Client-Side HPP: Exploits JavaScript code running on the client (browser). * Server-Side HPP: Exploits how the server processes multiple parameters with the same name. **Examples**:

```ps1
/app?debug=false&debug=true /transfer?amount=1&amount=5000
```

> Source: PayloadAllTheThings

---

## Parameter Pollution Payloads

* Duplicate Parameters:

```ps1
param=value1&param=value2
```

* Array Injection:

```ps1
param[]=value1 param[]=value1&param[]=value2 param[]=value1&param=value2 param=value1&param[]=value2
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
{ "test": "user", "test": "admin" }
```

> Source: PayloadAllTheThings

---

## HTTP Parameter Pollution — Tools

* **Burp Suite**: Manually modify requests to test duplicate parameters. * **OWASP ZAP**: Intercept and manipulate HTTP parameters.

> Source: PayloadAllTheThings
