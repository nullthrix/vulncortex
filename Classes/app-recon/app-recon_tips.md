# Application Recon — Tips

9 tips, payloads and methodology notes.

## app_recon: Discover hidden & default content

Discover hidden & default content

---

## app_recon: Test for debug parameters

Test for debug parameters

---

## app_recon: Identify data entry points

Identify data entry points

---

## app_recon: Identify technologies used

Identify technologies used

---

## app_recon: Research existing vulnerabilities in technology

Research existing vulnerabilities in technology

---

## app_recon: Gather wordlists for specific technology (Assetnote)

Gather wordlists for specific technology (Assetnote)

---

## app_recon: Map attack surface — Spider/Crawler

Map attack surface — Spider/Crawler

---

## What to hunt in target JavaScript

In target JS look for: new endpoints and parameters, secrets (API keys, tokens, leaked credentials, AWS/OAuth), hidden/disabled features the app is not currently using, and internal portals/subdomains. Collect manually via View-Source <script> tags, or passively: browse every feature with Burp proxying, filter the HTTP history for .js responses, and copy all JS links into a link.txt for batch analysis.

> Source: https://vivek-ghinaiya.medium.com/hunting-javascript-file-for-bug-hunters-e8b278a1306a

---

## JavaScript string-array deobfuscation the easy way

For obfuscated JS with a big string array G and a decoder function (e.g. a3q(b){ b = b - 0x77; return G[b]; }) plus a shuffle IIFE rotating the array N times: call the decoder in console with the offset (a3q(0x77)) to learn the FIRST value of the rotated array ('dev'), then find that value's index in the ORIGINAL array (python: myArray.index('dev')) to derive the shift count; then run a Python pass that rotates a copy of the array N times, defines findArrayNumber(index) = myarray[index - 0x77], and regex-replaces every decoder call like a3q(0x2e5) in the source with the resolved string (re.compile(r'(([a-zA-Z0-9]+)\((0x[0-9a-z]+)\))')).

> Source: https://medium.com/@jad2121/javascript-deobfuscation-the-easy-way-637d7e9b2952
