# Path Traversal — Techniques

14 step-by-step write-ups.

## Giving an AI Agent a File Reader Without a Fence: Arbitrary File Read in an AWS Open-Source Tool

**Target:** AWS open-source project awslabs/aidlc-workflows (aidlc-traceability CLI)

1. Reviewed the AI-mode agent tool read_source_code_file(file_path, max_lines) in aidlc-traceability, which does Path(file_path).read_text() with no containment check.
2. Noted the tool is registered directly on the agent via Agent(model=model, tools=[read_source_code_file]), so the LLM chooses the path.
3. Proved the sink without AWS credentials by calling read_source_code_file("/etc/passwd") directly and printing the returned first 200 chars.
4. Repeated the PoC with a temporary file holding a fake secret outside the project directory; the tool returned it unchanged.
5. Mapped the steering vector: project docs such as requirements.md and stories files are read by the agent, so attacker-controlled markdown can instruct the model to read a chosen path and echo the contents to Bedrock.
6. Compared against the repo's sibling evaluator package, whose _resolve_safe() helper blocked traversal, confirming the boundary existed but was not applied here.
7. Reported to AWS Security on July 1, 2026 with the PoC script; AWS merged PR #481 adding read-boundary enforcement plus traversal/absolute-path/symlink regression tests.
Root cause: An agent-callable file-read tool resolved arbitrary user/model-supplied paths with no project-root confinement, so any file readable by the process could be read and sent to the model backend.

> Source: https://medium.com/@vigneshkumaroffsec/giving-an-ai-agent-a-file-reader-without-a-fence-arbitrary-file-read-in-an-aws-open-source-tool-5d9d0525443c

---

## I Wrote a File on a NASA Server With a 132-Byte Zip

**Target:** NASA Earthdata / Common Metadata Repository (CMR) (cmr.earthdata.nasa.gov)

**Severity/Bounty:** High

1. Created a malicious 132-byte ZIP archive containing a relative directory traversal path entry ../poc.txt.
2. Sent an unauthenticated POST request to the shapefile search endpoint https://cmr.earthdata.nasa.gov/search/collections.json uploading the crafted zip file.
3. The server unpacked the ZIP entries to disk before completing file validation, writing /tmp/poc.txt outside the intended temporary extraction folder.
Root cause: The Clojure backend unzip-file function extracted archive entries by concatenating the unvalidated entry name directly to the target directory path without verifying that canonical paths remained within the destination folder.

> Source: https://obaskly.medium.com/i-wrote-a-file-on-a-nasa-server-with-a-132-byte-zip-41615320b5a5

---

## Remote Function Invocation (RFI) with ptrace

**Target:** N/A (reference: HACKTRICKS)

FreeBSD lacks Windows-style VirtualAllocEx/CreateRemoteThread. Instead, drive the target to call functions on itself under ptrace control:

1. Attach to the target and select a thread; PTRACE_ATTACH or PS5-specific mdbg flows may apply.
2. Save thread context: registers, PC, SP, flags.
3. Write argument registers per the ABI (x86_64 SysV or arm64 AAPCS64), set PC to the target function, and optionally place additional args/stack as needed.
4. Single-step or continue until a controlled stop (e.g., software breakpoint or signal), then read back return values from regs.
5. Restore original context and continue.

Use cases:
- Call into an in-process ELF loader (e.g., elfldr_load) with a pointer to your ELF image in target memory.
- Invoke helper routines to fetch returned entrypoints and payload-args pointers.

Example of driving the ELF loader:

```c
intptr_t entry = elfldr_load(target_pid, (uint8_t*)elf_in_target);
intptr_t args  = elfldr_payload_args(target_pid);
printf("[+] ELF entrypoint: %#02lx\n[+] Payload Args: %#02lx\n", entry, args);
```

The loader maps segments, resolves imports, applies relocations and returns the entry (often a CRT bootstrap) plus an opaque payload_args pointer that your stager passes to the payload’s main().
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Mitigation & Hardening

**Target:** N/A (reference: HACKTRICKS)

1. **Update the extractor** – WinRAR 7.13+, 7-Zip 25.00+, and Node `tar` 7.5.8+ contain fixes for the cited path/symlink/link-target issues.
2. Extract archives with “**Do not extract paths**” / “**Ignore paths**” when possible. For untrusted input, reject symbolic links, hardlinks, devices and FIFOs unless the application explicitly needs them.
3. Extract into a **new empty directory**. Do not merge untrusted members into a tree containing attacker-replaceable paths, and do not reuse a directory planted by an earlier archive.
4. On Unix, drop privileges and isolate the destination in a **chroot/mount namespace**; on Windows, use **AppContainer** or a sandbox. A post-extraction scan alone is insufficient because an escaped write occurs before the scan.
5. In custom code, apply the target OS's separator/case/Unicode rules and validate both the member and link target. Resolve and open the destination without following links; do not separate a containment check from a later create/replace operation. The validator must use the exact same base and link-emulation semantics as the write path.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Root Cause

**Target:** N/A (reference: HACKTRICKS)

1. Attacker creates an archive where one or more file headers contain:
   * Relative traversal sequences (`..\..\..\Users\\victim\\AppData\\Roaming\\Microsoft\\Windows\\Start Menu\\Programs\\Startup\\payload.exe`)
   * Absolute paths (`C:\\ProgramData\\Microsoft\\Windows\\Start Menu\\Programs\\StartUp\\payload.exe`)
   * Or crafted **symlinks** that resolve outside the target dir (common in ZIP/TAR on *nix*). 
2. Victim extracts the archive with a vulnerable tool that trusts the embedded path (or follows symlinks) instead of sanitising it or forcing extraction beneath the chosen directory.
3. The file is written in the attacker-controlled location and executed/loaded next time the system or user triggers that path.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## CSPT-assisted web cache poisoning/deception

**Target:** N/A (reference: HACKTRICKS)

CSPT can be chained with extension-based CDN caching to exfiltrate sensitive JSON leaked by authenticated API calls:

- A frontend concatenates user-controlled input into an API path and attaches authentication headers in fetch/XHR.
- By injecting dot-segments (../) you can retarget the authenticated request to a different endpoint on the same origin.
- If that endpoint (or a path variant with a static-looking suffix like .css) is cached by the CDN without varying on auth headers, the victim’s authenticated response can be stored under a public cache key and retrieved by anyone.

Quick recipe:

1) Find SPA code building API URLs from path parameters while sending auth headers.
2) Identify sensitive endpoints and test static suffixes (.css, .js, .jpg, .json) to see if the CDN flips to Cache-Control: public/max-age and X-Cache: Hit while returning JSON.
3) Lure the victim to a URL that injects traversal into the SPA parameter so the authenticated fetch hits the cacheable path variant (for example, ../../../v1/token.css).
4) Read back the same URL anonymously to obtain the cached secret (token → ATO).

See details and mitigations in the Cache Deception page: [Cache Poisoning and Cache Deception](cache-deception/README.md).
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Path Traversal — File Read via filename parameter

**Target:** N/A (reference: personal security KB)

1. Identify filename/path parameter in HTTP requests (commonly in image/file serving endpoints: /image?filename=, /file?name=, /download?path=)
2. Send baseline request to confirm normal behavior
3. Try simple traversal: ../../../etc/passwd
4. If blocked, try filter bypass variants: ....// (non-recursive strip), /var/www/images/../../../etc/passwd (start-of-path validation bypass), ..%252f..%252f..%252f (double URL-encode for superfluous decode bypass), %2e%2e/ (single URL-encode of dots)
5. Confirm read by looking for root: in response
6. On Windows, traverse to: ../../../../windows/win.ini or ../../../../windows/system32/drivers/etc/hosts

Root cause: N/A (reference technique, no target context)

---

## CVE-2022-37700: directory traversal in ZenTao Easysoft ALM 16.5

**Target:** ZenTao Easysoft ALM v16.5 (demo15.zentao.pm)

**Severity/Bounty:** Not stated (CVE assigned)

1. Crawl the ZenTao instance and find `https://host/zentao/index.php?mode=getconfig`.
2. The endpoint returns a config JSON (`version`, `requestType`, `sessionName`, `sessionID`, `random`, `serverTime`) - it is executing a sensitive config file.
3. Manipulate the path/parameters with traversal sequences so the endpoint reads arbitrary files outside the intended directory.
4. Confirm by reading a known file and the config values, then report; assigned CVE-2022-37700.
Root cause: The getconfig endpoint concatenates user-controlled path input into a filesystem read without normalising or confining it to the application directory.

> Source: https://medium.com/@sc0p3hacker/cve-2022-37700-directory-transversal-in-zentao-easy-soft-alm-2573c1f0fc21

---

## CVE-2019-6238: Apple XAR directory traversal via a symlinked folder in a .pkg archive

**Target:** Apple macOS XAR / .pkg (CVE-2019-6238)

**Severity/Bounty:** Not stated (CVE, fixed by Apple)

1. XAR does not check whether the directory it extracts from is a symlink, so a package can write outside the intended destination.
2. Compile a payload binary: `clang Hello.c -o Hello`, move it to a privileged path such as `/usr/local/bin/Hello`.
3. Create a symlink to that directory and add both the symlink and a file path under it to the archive:
   `ln -s /usr/local/bin folder` then `xar -c -v -f poc.xar folder folder/Hello`.
4. When the archive is extracted, the symlink is followed and `folder/Hello` is written into `/usr/local/bin`, i.e. arbitrary file write.
5. Ship the archive inside a signed `.pkg` so installation extracts it as root - the attacker-controlled binary lands in a PATH directory and executes with the installer's privileges.
6. Report the symlink-following extraction; Apple fixed it in the 2019 security update.
Root cause: The XAR extractor follows symlinked directory entries inside the archive, so an archive can escape the extraction root and write files to arbitrary absolute paths.

> Source: https://yilmazcanyigit.medium.com/cve-2019-6238-apple-xar-directory-traversal-vulnerability-9a32ba8b3b7d

---

## CVE-2022-45415: Firefox Save-As used the page title as filename, letting a site save itself as .hta and execute

**Target:** Mozilla Firefox - Save Page As (CVE-2022-45415)

**Severity/Bounty:** Not stated (bounty xxxx)

1. Start from the known Safari bug: the saved filename comes from the `<title>` tag, and `../` in the title wrote outside the Downloads directory. Test other browsers for the same primitive.
2. Chrome/Edge/Safari canonicalise the path, so traversal is fixed - but Firefox still used the title for the filename while sanitising `../`, so the *extension* remained attacker-controlled.
3. Host a page with `<title>malicious.exe</title>`. A user who saves the page gets `malicious.exe` containing HTML - harmless, because Windows won't execute an HTML body as a PE.
4. Find an extension that is HTML *and* executable: `.hta` (Microsoft HTML Application, run by `mshta.exe`). Put VBScript/JScript in the page body.
5. Final page: `<title>mal.hta</title>` plus `<script language="VBScript">` that downloads and runs a payload. Save Page As produces `mal.hta`; the victim double-clicks it and code executes.
6. Report to Mozilla with the PoC video; CVE-2022-45415 was assigned, fixed in three weeks and a bounty paid.
Root cause: The Save Page As filename (and therefore its extension) is derived from the attacker-controlled page title, and `.hta` combines HTML content with executable behaviour, turning a saved page into code execution.

> Source: https://infosecwriteups.com/how-browsers-save-as-feature-might-lead-to-code-execution-cve-2022-45415-ebaa8711692

---

## Directory traversal in the media fp parameter exposed a database-dump folder and the admin SHA1 hash ($400)

**Target:** Private VDP (redacted) - /media?fp= and /html?fp=

**Severity/Bounty:** USD 400 (NRs 50,000)

1. Browse the app before firing payloads: an image/media endpoint takes `fp=../content/` - a filesystem path in a parameter.
2. Send `?fp=../../../../../` - the server returns a directory listing.
3. A listing alone is low impact, so hunt for file reads. The handler at `/media` refuses file output, but the same parameter on `/html?fp=../../../../../` returns file contents.
4. Walk the tree from the listing and find a directory named `database-dump`.
5. Download the dump: it contains user rows plus the admin account's SHA1 password hash.
6. Crack the SHA1 hash and log in as the admin - full takeover of the web application.
7. Report traversal + the exposed backup directory + weak password hashing; paid about $400.
Root cause: The fp parameter is concatenated into a filesystem path with no canonicalisation or allowlist, and a backup database-dump directory sits under the web root holding unsalted SHA1 password hashes.

> Source: https://medium.com/@hritkmjth/directory-traversal-and-lfi-worth-400-c4422785d3bd

---

## Openfire CVE-2023-32315: unicode traversal into the admin console, then user-create.jsp and a plugin upload give RCE

**Target:** Openfire 3.10.0-4.7.4 XMPP server - CVE-2023-32315 / GHSA-gw42-f939-fhvm

**Severity/Bounty:** Not stated (CVE, unauthenticated admin bypass)

1. Fingerprint Openfire from the admin console on 9090 (`/login.jsp`, Jetty server header, version in the page footer).
2. Confirm the traversal: `curl -i 'http://host:9090/setup/setup-s/%u002e%u002e/%u002e%u002e/log.jsp'`. A vulnerable build renders the log page; a patched one redirects to `login.jsp`.
3. The bypass works because Jetty's `AuthCheckFilter` checks the servlet path before the non-standard `%u002e` sequences are decoded, so the file servlet resolves `../../` against the admin webapp root while the filter still sees `/setup/setup-s/`.
4. Enumerate the admin JSPs from the webapp's `web.xml` (129 endpoints in the article) and target `user-create.jsp`; pull the `JSESSIONID` and CSRF token out of the responses of the traversed pages.
5. POST to the traversed `user-create.jsp` with the CSRF token to create a new user in the admin group - the resulting session is a backdoor administrator.
6. Log in normally with the new account and use Plugins -> upload a `.jar` plugin to execute code. Metasploit's `openfire_auth_bypass` automates the same path; the DWR plugin-install endpoint (with the `DWRSESSIONID` from the setup session) is the fallback when the upload page is CSRF-hardened.
7. Report the traversal, the privileged JSP reachable through it, and the admin-creation + plugin-upload chain as one critical finding.
Root cause: Jetty's AuthCheckFilter matched the undecoded servlet path, so a `%u002e` traversal under `/setup/setup-s/` reached the admin webapp's JSPs without authentication, and the admin user-creation and plugin-upload features then supplied full code execution.

> Source: https://learningsomecti.medium.com/path-traversal-to-rce-openfire-cve-2023-32315-6a8bf0285fcc

---

## Mitel MiCollab AWV CVE-2020-11798: the file-access CGI walked out of the web root

**Target:** Mitel MiCollab Advanced Workgroup 8.1.2.4 / 9.1.3

**Severity/Bounty:** CVE-2020-11798 - critical directory traversal

1. The vulnerable endpoint is `https://example.com/awcuser/cgi-bin/vcs_access_file.cgi?file=<path>`.
2. It does not filter the traversal: `file=..%2f..%2f..%2f..%2f..%2f..%2f..%2f..%2f..%2f..%2f..%2f..%2f..%2f..%2fetc/passwd` returns the host's `/etc/passwd` - the path is resolved outside the web root.
3. From there the whole filesystem is readable: configuration files, certificates and the appliance's own data. Report with `/etc/passwd` plus one configuration file, and do not pull anything that would be inappropriate to store.
4. The fix is in Mitel's PFA for CVE-2020-11798 - the CGI must canonicalise the path and refuse anything that escapes the intended directory.
5. General lesson for VoIP appliances: their CGI endpoints are rarely in the web app's scope, so port 443 alone is not the attack surface - look for the appliance's own paths once the product is fingerprinted.
Root cause: The appliance's file-access CGI resolved the user-supplied path without canonicalising it, so a traversal sequence read any file on the host.

> Source: https://samshadow.medium.com/mitel-micollab-awv-directory-traversal-vulnerability-cve-2020-11798-ec1408cd35b9

---

## Azure APIM secondary-context path traversal - encoded ../ on a gateway route reaches the Azure Functions backend app

**Target:** guest.microsoft.com (front) / dwp.azure-api.net (Azure API Management gateway over Azure Functions); MSRC case 99381, fixed 2025-07-10 (no bounty awarded)

**Severity/Bounty:** worldwide building access codes, GPS, parking; employee full names/phones/employee IDs; guest vehicle registrations, visit QR codes, badge numbers, visit reasons; presenter lists (fixed; $0)

1. Land on an unauth-friendly surface: guest.microsoft.com showed 'Log out' even when logged out; after a buggy phone-auth login, Burp revealed POST /api/v1/config/ (Host: dwp.azure-api.net, Bearer token, X-Region) with body {"buildingIds":[]}.
2. Enumerate the unauth endpoint: buildingIds:[1] returned full building records - access codes, QR info, GPS lat/lon, address, parking, country, lobby/security aliases (which resolve to Microsoft employee emails). Iterate 1-5000 and 100000-105000 for worldwide coverage.
3. Mine the JS for sibling endpoints: /api/v1/host/:EMAIL with an employee email from the aliases leaks full name, phone, office building, delegates, employee ID.
4. Pivot to guest data: GET /api/v1/guest/:EMAIL returns empty fields for arbitrary emails, but POST /api/v1/guest with {"guest":{"firstName":123,"lastName":123,"emailId":"victim@example.com"}} returns 200 and dumps the victim's full profile - name, phone, company, vehicle info (incl. registration ID), and the visit list (QR code, building, badge number, group, schedule, host name/email, reason for visit).
5. Attempt secondary-context path traversal: /api/v1/guest/..%2f..%2f..%2f (%2f decoded by the proxy) escapes the route prefix and renders the Azure Functions home page - the gateway's backend app is now reachable as a second context.
6. Enumerate the backend app's routes under /api/: brute-force /api/???/guest/ shapes; the original endpoint structure (/api/v1/guest/) implies /api/visits exists - test /api/v1/guest/..%2f..%2f..%2fapi%2fvisits%2fvisit%2ftest and observe HTTP 500 on a garbage ID (an existence oracle), then replay with a real visitId from step 4 to pull invite ID, group ID, batch ID, conference room and per-visit guest data - including OLDER visits the /guest endpoint no longer returns.
7. Follow the IDs: /api/visits/batch/<batchId> returned [] and /invite/ did not exist, but /api/visits/group/<groupId> exposed presenters (names/emails), guest counts, related guest and host data.
8. Technique: (1) any *.azure-api.net gateway route is a traversal candidate - ../ sequences URL-encoded (%2f) and decoded server-side can escape the operation path into the backend Function App's own route space (the zlz/Sam Curry secondary-context class); (2) a 500 on a synthetic ID ('test') vs [] on wrong IDs is an endpoint-existence oracle when brute-forcing the backend's routes; (3) mirror the frontend's route grammar (/api/v1/guest/ -> guess /api/visits/visit/) instead of dictionary-blind fuzzing; (4) chain framing: building config (physical access data) + host lookup (employee PII) + guest POST leak (visitor PII) + traversal (hidden visit/group data) = a single MSRC report of mass PII + physical-security exposure.

Root cause: The Azure API Management gateway decoded %2f-encoded ../ sequences in the path and forwarded them to the underlying Azure Functions app (secondary context exposure), while the guest/config/host APIs performed no authorization - relying on obscurity of their routes and trusting client-supplied identifiers.

> Source: https://medium.com/@faav/break-into-any-microsoft-building-leaking-pii-in-microsoft-guest-check-in-6f3dbd72d385
