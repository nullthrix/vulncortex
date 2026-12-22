# File Read — Techniques

6 step-by-step write-ups.

## CVE-2024-23897 - Jenkins Arbitrary File Read via args4j @ Argument (PoC)

**Target:** Jenkins <=2.441 / LTS <=2.426.2

**Severity/Bounty:** Critical (CVE-2024-23897)

1. Find exposed Jenkins instances (FOFA dork: header="X-Jenkins: 2.426.2").
2. Clone the PoC: git clone https://github.com/verylazytech/CVE-2024-23897.
3. Run python3 CVE-2024-23897.py -u <host:port>.
4. When prompted, enter the target file path (e.g. /etc/passwd) - the CLI abuses args4j @file argument expansion to read file contents.
5. Use the leaked secrets/config (credentials, keys) to escalate, e.g. toward RCE via the Jenkins script console.
Root cause: Jenkins' CLI argument parser (args4j) expanded @<path> arguments as file contents, letting unauthenticated users read arbitrary files from the controller.

> Source: https://medium.com/@verylazytech/cve-2024-23897-jenkins-file-read-vulnerability-poc-6a1dfdbfd6f2

---

## Grafana 8.0.4 unauthenticated LFI via the plugin path (CVE-2021-43798)

**Target:** Grafana 8.0.0-beta1 - 8.3.0 (found with a Shodan dork)

**Severity/Bounty:** Not stated (CVE)

1. Find internet-exposed Grafana with a Shodan dork such as `http.title:grafana hostname:target` (default port 3000).
2. Default credentials fail; read the version from the login page footer - here 8.0.4.
3. Look up the version's CVEs: CVE-2021-43798 is an unauthenticated path-traversal LFI in the plugin asset route.
4. Exploit: `http://target:3000/public/plugins/alertlist/..%2f..%2f..%2f..%2f..%2f..%2f..%2f..%2fetc/passwd/`.
5. Swap `alertlist` for other installed plugins (annolist, bargauge, dashlist, graph, ...) and read config files instead of passwd: `conf/defaults.ini`, `conf/grafana.ini`, `/etc/grafana/grafana.ini` (database credentials, admin settings).
Root cause: The plugin asset handler joins the requested plugin path with the filesystem without normalising encoded `..%2f` sequences, so any file readable by the Grafana process can be fetched without authentication.

> Source: https://varmaanu001.medium.com/from-shodan-dork-to-grafana-local-file-inclusion-e77dc4cfc264

---

## Client-side encryption bypass with a hardcoded AES key led to Windows LFI

**Target:** Private program (redacted) - encrypted login + file path parameter

**Severity/Bounty:** Not stated

1. Capture the login request: username and password are encrypted client-side; the app decrypts the username to show it in the UI.
2. Grep the JavaScript for crypto keywords and find `encryptData()`, which uses CryptoJS with a key, IV, mode and padding.
3. Follow the variables into the decryption routine and find `keyframe` - the hardcoded secret used for both key and IV: `CryptoJS.enc.Utf8.parse("secret_key")` with AES-CBC/Pkcs7.
4. Re-implement the same routine locally with the `crypto-js` npm package and encrypt an arbitrary path: `CryptoJS.AES.encrypt("C://Windows//System32//drivers//etc//hosts", key, {iv: iv1, mode: CBC, padding: Pkcs7})`.
5. Put the ciphertext into the parameter that the server decrypts (a file-path parameter), and the server returns the file content - LFI on the Windows host.
6. Report the hardcoded key (client-side crypto is not protection) and the file read.
Root cause: The encryption key and IV are hardcoded in client-side JavaScript, so the client-side encryption provides no integrity or secrecy and an attacker can encrypt arbitrary paths for the server to decrypt and read.

> Source: https://abhishekmorla.medium.com/bypassing-the-client-side-encryption-to-read-internal-windows-server-files-e832da8b4ac8

---

## An LFI endpoint that honoured the `*` wildcard turned into a directory lister and leaked the database credentials and source code

**Target:** Whitelabel file API (bug bounty, redacted)

**Severity/Bounty:** Critical (source code and database credential disclosure)

1. The endpoint `https://target.tld/api/whitelabel/getFile?file=<name>` looks benign, and plain traversal for `/etc/passwd` returns an empty body.
2. Fuzz the traversal with special characters and unicode and watch what the endpoint accepts: `file=../../../../../../etc/hosts` and `file=../../../../../../var/log/dmesg` start returning content.
3. Push the trick one level: `file=../../../../../../var/www/*` returns the files of the directory - the endpoint appears to expand the wildcard, so it behaves like a directory lister.
4. Use it to pull the application directory, the configuration files and the database credentials (`/var/www/*` produced a config with working credentials) and log into the database to confirm they are live.
5. Read the source code the same way to understand the application before reporting.
6. Extra: the wildcard also matches partial names - `file=/etc/apache2/*SOME-STRING` returns a file whose name contains that string.
7. Report as critical, not high: reading the application's own configuration and source is not "limited impact" - it yields credentials and the full codebase.
Root cause: The file endpoint passed the traversal path to a routine that expanded shell-style wildcards, so any directory on the host could be listed and its files (including configuration and source) read.

> Source: https://medium.com/@snoopy101/weird-lfi-and-escalating-the-impact-from-high-to-critical-3e804f5366e9

---

## Sitecore CVE-2023-36753 - unauthenticated file read via DeviceSimulator Preview / Server.Execute

**Target:** Sitecore CMS instances (CVE-2023-36753 family)

**Severity/Bounty:** CVE (chained to RCE CVE-2023-33653)

1. From the Sitecore security bulletin, the vulnerable component is Sitecore.Mvc.DeviceSimulator.dll; decompile it and find SimulatorController with a Preview action.
2. The Preview action passes the previewPath parameter straight into Server.Execute, which has no controlling parameter and executes/renders any file path.
3. Read the Sitecore license file: https://<host>/api/sitecore/Sitecore.Mvc.DeviceSimulator.Controllers.SimulatorController,Sitecore.Mvc.DeviceSimulator.dll/Preview?previewPath=/App_Data/license.xml
4. Backup files on the server can be downloaded the same way; the author automated identifying vulnerable sites and found many still exposed (including large companies).
5. Mitigation per Sitecore: disable the DeviceSimulator config and remove Sitecore.Mvc.DeviceSimulator.dll, or apply the compatible hotfix.

Root cause: The DeviceSimulator controller's Preview action feeds an attacker-controlled path to Server.Execute without validation, yielding unauthenticated local file read/disclosure.

> Source: https://medium.com/@nilayp799/reverse-engineering-sitecore-vulnerabilities-2-dcf45a501894

---

## IIS short names to hidden open-source webchat - source review finds the dual-mode LFI/SSRF parameter

**Target:** subdomain running IIS with open-source eStreamChat

**Severity/Bounty:** limited LFI / blind SSRF

1. A subdomain returns the bare IIS welcome page - enumerate before fuzzing: run IIS-ShortName-Scanner (irsdl) against it and confirm IIS short (~8.3) filename disclosure.
2. Use ffuf to complete the partially-disclosed names (the short names reveal the first characters plus extension); iterating scanner + ffuf walked from the root to a hidden folder: EVOLUTION - the 10-year-old open-source eStreamChat web chat.
3. Identify the deployed software as OPEN SOURCE and pull its source from GitHub (eStream/eStreamChat) - audit the upstream handlers instead of black-box guessing.
4. Source review finds Thumbnail.ashx with an 'img' parameter interpreted two ways: if the value contains 'UserFiles' the file is read from the SERVER's filesystem (LFI); otherwise the URL is fetched server-side (SSRF).
5. LFI: the UserFiles check is trivially bypassed with path traversal - UserFiles/../<any path> reads arbitrary files (the UserData prefix turned out not to be required at all).
6. SSRF is blind: the fetched response is piped into a ResizeImage function that only returns image-type data - internal images can be exfiltrated and internal URLs probed, but non-image responses are not reflected.
7. Technique: (1) IIS welcome pages still leak short (8.3) names - chain the short-name disclosure with ffuf completion walks to discover unlinked folders; (2) whenever a discovered path or banner identifies the software, check if it is open source and audit the upstream source - old software has unauthenticated handlers (.ashx/.aspx) that black-box enumeration would never find; (3) dual-mode parameters (a substring check choosing between file-read and URL-fetch) give both LFI and SSRF from one handler - test the substring guard for traversal bypass.

Root cause: The deployed open-source eStreamChat exposed Thumbnail.ashx unauthenticated, whose img parameter switched between a server-side file read (guarded only by a 'UserFiles' substring check, bypassable with ../ traversal) and a server-side URL fetch, yielding LFI and blind SSRF.

> Source: https://medium.com/@omarahmed_13016/iis-welcome-page-to-source-code-review-to-lfi-23ec581049f5
