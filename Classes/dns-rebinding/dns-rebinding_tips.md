# DNS Rebinding — Tips

8 tips, payloads and methodology notes.

## Mcp streamable http transport missing origin host validation

Context: local/embedded MCP servers (Streamable HTTP, POST /mcp on 127.0.0.1:3000) that wire the MCP SDK's createMcpHandler + toNodeHandler without the SDK's opt-in guards. Root cause: the SDK entry is 'deliberately validation-free'; the host must put hostHeaderValidationResponse(request, localhostAllowedHostnames()) ?? originValidationResponse(request, localhostAllowedOrigins()) in front (server pkg), or hostHeaderValidation/localhostHostValidation/originValidation/localhostOriginValidation middleware (node pkg). If the app never calls them and httpHeaders auth is empty, there is no access control. Detect (bypass check): POST /mcp with Content-Type application/json, Accept application/json+text/event-stream, body = initialize; set Host: evil.com:<port> and Origin: http://evil.com. If the response is HTTP 200 with an mcp-session-id + InitializeResult (not 403), validation is absent. Then send notifications/initialized with the session-id, then tools/list (enumerate) and tools/call (e.g. list-connections reveals the configured connection; find/aggregate read it; drop-database deletes it).

---

## Mcp streamable http transport missing origin host validation

… d notifications/initialized with the session-id, then tools/list (enumerate) and tools/call (e.g. list-connections reveals the configured connection; find/aggregate read it; drop-database deletes it). Why not plain CSRF: application/json triggers a CORS preflight and servers emit no Access-Control-Allow-* headers, so cross-origin reads are blocked; text/plain is rejected (invalid request) and tools need a session id you cannot read cross-origin. DNS rebinding removes the CORS boundary by making the attacker page same-origin (serve from http://rebind.tld:<port>, flip A record to 127.0.0.1). Standard: MCP spec 2025-06-18 Transports 'Security Warning' makes Origin validation a MUST and explicitly names DNS rebinding; binding localhost is SHOULD #2; auth is SHOULD #3. Fix: apply the SDK guards before the handler; require auth or loopback+Origin/Host validation before starting the HTTP transport.

---

## DNS Rebinding

> DNS rebinding changes the IP address of an attacker controlled machine name to the IP address of a target application, bypassing the [same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) and thus allowing the browser to make arbitrary requests to the target application and read their responses.

> Source: PayloadAllTheThings

---

## Protection Bypasses

> Most DNS protections are implemented in the form of blocking DNS responses containing unwanted IP addresses at the perimeter, when DNS responses enter the internal network. The most common form of protection is to block private IP addresses as defined in RFC 1918 (i.e. 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16). Some tools allow to additionally block localhost (127.0.0.0/8), local (internal) networks, or 0.0.0.0/0 network ranges. In the case where DNS protection are enabled (generally disabled by default), NCC Group has documented multiple [DNS protection bypasses](https://github.com/nccgroup/singularity/wiki/Protection-Bypasses) that can be used.

> Source: PayloadAllTheThings

---

## 0.0.0.0

We can use the IP address 0.0.0.0 to access the localhost (127.0.0.1) to bypass filters blocking DNS responses containing 127.0.0.1 or 127.0.0.0/8.

> Source: PayloadAllTheThings

---

## CNAME

We can use DNS CNAME records to bypass a DNS protection solution that blocks all internal IP addresses. Since our response will only return a CNAME of an internal server, the rule filtering internal IP addresses will not be applied. Then, the local, internal DNS server will resolve the CNAME.

```bash
$ dig cname.example.com +noall +answer ; <<>> DiG 9.11.3-1ubuntu1.15-Ubuntu <<>> example.com +noall +answer ;; global options: +cmd cname.example.com. 381 IN CNAME target.local.
```

> Source: PayloadAllTheThings

---

## localhost

We can use "localhost" as a DNS CNAME record to bypass filters blocking DNS responses containing 127.0.0.1.

```bash
$ dig www.example.com +noall +answer ; <<>> DiG 9.11.3-1ubuntu1.15-Ubuntu <<>> example.com +noall +answer ;; global options: +cmd localhost.example.com. 381 IN CNAME localhost.
```

> Source: PayloadAllTheThings

---

## MCP Streamable HTTP transport: missing Origin/Host validation -> DNS rebinding

Context: local/embedded MCP servers (Streamable HTTP, POST /mcp on 127.0.0.1:3000) that wire the MCP SDK's createMcpHandler + toNodeHandler without the SDK's opt-in guards. Root cause: the SDK entry is 'deliberately validation-free'; the host must put hostHeaderValidationResponse(request, localhostAllowedHostnames()) ?? originValidationResponse(request, localhostAllowedOrigins()) in front (server pkg), or hostHeaderValidation/localhostHostValidation/originValidation/localhostOriginValidation middleware (node pkg). If the app never calls them and httpHeaders auth is empty, there is no access control. Detect (bypass check): POST /mcp with Content-Type application/json, Accept application/json+text/event-stream, body = initialize; set Host: evil.com:<port> and Origin: http://evil.com. If the response is HTTP 200 with an mcp-session-id + InitializeResult (not 403), validation is absent. Then send notifications/initialized with the session-id, then tools/list (enumerate) and tools/call (e.g. list-connections reveals the configured connection; find/aggregate read it; drop-database deletes it). Why not plain CSRF: application/json triggers a CORS preflight and servers emit no …
