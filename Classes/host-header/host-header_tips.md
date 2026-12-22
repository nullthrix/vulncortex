# Host Header Attacks — Tips

4 tips, payloads and methodology notes.

## Hhi

-- Change Host to evil.com and observe the response. -- Send multiple Host headers in the request to see how the server handles them. -- Utilize the Host header to inject internal network addresses like 127.0.0.1 to trigger SSRF.. -- Manipulate Host with targeted payloads to poison caches, like cachebusting.com. Lab: Basic password reset poisoning Host: X-Host: X-Forwarded-For: X-Forwarder-Host: X-Forwarder- Server: Forwarded: X-HTTP-Host- Override: X-Forwarded-Proto headers: X-Originating-IP: X-Remote-IP: X-Remote-Addr: X-Client-IP: X-Original-URL:

---

## HTTP Host Header Attacks — Overview

Exploiting trust in the HTTP Host header for SSRF, cache poisoning, password reset poisoning, and authentication bypass.

---

## Login page redirects built from the Host header (Plesk Obsidian CVE-2023-24044)

On Plesk Obsidian through 18.0.49, `/login_up.php` built its redirect from the request Host: sending `Host: evil.com` returned a redirect to `https://evil.com/login_up.php`. That is a phishing and cache-poisoning primitive aimed squarely at admin panels. Test every login/SSO entry point for a `Location` derived from `Host`, `X-Forwarded-Host`, `X-Host`, `X-Forwarded-Server` and `X-Forwarded-Proto`; also try `Host: target.com@evil.com`, `Host: evil.com:443` with the real host in the path, and duplicate `Host` headers where the front end and back end disagree. Impact scales with any shared cache in front of the panel.

> Source: https://infosecwriteups.com/cve-2023-24044-host-header-injection-on-the-login-page-of-plesk-obsidian-cb53661d7db6

---

## Invalid-host error leaks the trusted internal hostname - spoof it in the Host header and get routed to internal services

Real private pentest. Accessing the application by its bare IP (https://10.10.10.10) returned 'The request contained an invalid host header' - a proper-looking Host validation control - but the error body LEAKED an internal hostname: tpg-test-redacted-prod-redacted-server-1:7443. Changing ONLY the Host header to that internal hostname was accepted (no error) and redirected to /nifi/ - an Apache NiFi data-orchestration dashboard meant to sit deep inside the private network, now reachable unauthenticated from the outside. Root cause: the server uses the Host header for access and routing decisions ('if the request looks internal, it IS internal') and the allowlist's valid values are exactly what the error message helpfully discloses. Chain: verbose validation error -> internal hostname disclosure -> one-header Host spoof -> trusted-as-internal routing -> internal service exposure (NiFi: workflow/config visibility, potential credential access, and process execution in permissive setups). Battery: (1) probe hosts by bare IP and by wrong Host values to trigger host-validation errors - READ the error body for internal hostnames, ports, container names and cluster identifiers; (2) every hostname an error discloses is a candidate ALLOWLIST value - replay each one verbatim in the Host header, changing nothing else; (3) watch the redirect target after a successful Host swap: internal paths (/nifi/, /admin, /grafana, /kibana) reveal the internal routing surface behind the edge; (4) never stop at 'information disclosure, low' when the disclosed value is a trust token the server itself accepts - the error is the oracle, the Host header is the key.

> Source: https://cybertamarin.medium.com/from-error-message-to-internal-dashboard-in-one-step-cyber-tamarin-54d0242c7973
