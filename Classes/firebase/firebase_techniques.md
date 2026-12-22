# Firebase — Techniques

3 step-by-step write-ups.

## A Database With the Front Door Left Open: Misconfigured Firebase Security Rules

**Target:** Hollow Pine Apps mobile fitness-tracking app (name changed per program terms)

1. Decompiled the target's Android APK and extracted the embedded Firebase project config, including the Realtime Database URL.
2. Sent an unauthenticated GET https://hollow-pine-app.firebaseio.com/.json with no token or credential, which returned the database's root JSON structure instead of an error.
3. Queried GET https://hollow-pine-app.firebaseio.com/healthMetrics.json unauthenticated, retrieving weight entries, heart-rate logs and workout details organised by user ID for the whole user base.
4. Enumerated the top-level nodes users, workoutLogs and healthMetrics directly, confirming the exposure ran through the entire tree rather than a public summary node.
5. Sent an unauthenticated PATCH to https://hollow-pine-app.firebaseio.com/healthMetrics/test-verification-node.json with body {"testMarker":"research-confirmation-only"}, which succeeded and proved write access.
6. Deleted the test node immediately after confirming the write, then reported; the vendor locked down the rules to require authentication and per-user scoping within hours.
Root cause: Firebase Realtime Database security rules required no authentication for read or write at the root level, with the database URL trivially recoverable from the publicly distributed APK.

> Source: https://medium.com/@t4nv1/a-database-with-the-front-door-left-open-misconfigured-firebase-security-rules-82313f39f571

---

## The Firebase config came from an archived JS file, the rules allowed writes, and a guessed `.json` path held the PII

**Target:** Bug bounty program (Firebase-backed web app)

**Severity/Bounty:** Critical (database read/write)

1. Recon with subfinder plus the archive (waybackurls/gau) - the archive is what pays here: among thousands of indexed URLs, a few eye-catching JS files belonged to the app.
2. Read those archived bundles in memory and pull the Firebase configuration out of them: apiKey, authDomain, databaseURL, projectId, storageBucket, appId. (Never write the target JS to disk - keep only the extracted URLs and hits.)
3. Test the database directly with the config: the classic Firebase mistake is `"rules": {".read": true, ".write": true}` on the root, which lets anyone read and write the whole database.
4. Prove write access by writing a test document (the open-source `Insecure-Firebase-Exploit` script does it in one line), then delete what you wrote.
5. Even with `read: false, write: true` you can still learn a lot: write a probe file and brute-force the `.json` paths (half an hour of guessing was enough here) until one returns data.
6. That path held `contactForm.json` - the submissions with names, numbers and messages.
7. Report with the rule set, the paths and the write proof; the fix is a proper rules tree (per-path rules, authenticated writes, validation) and rotating the exposed config.
Root cause: The client-side Firebase configuration was published in archived JavaScript and the database rules allowed anonymous read and write, so the whole database - and the files it stores - was open to anyone.

> Source: https://medium.com/@facu.tha/critical-misconfiguration-in-firebase-e682ec4239d6

---

## Anonymous PUT upload - when the Firebase exploit fails, the web host itself may accept the write

**Target:** crypto exchange web asset (bug bounty)

**Severity/Bounty:** critical-rated finding (unauthenticated arbitrary file write)

1. Detect Firebase in use: Wappalyzer on all subdomain links, the JS Miner Burp extension (surfaces public API key, environment, database link - most helpful), or a nuclei technologies scan; firebaseEnum exists but found nothing here.
2. Try a standard insecure-Firebase exploit (POST/PUT of malicious.json): it returns 'No Firebase database was found' - because the tool auto-concatenates <host> + '.firebaseio.com' and no such database exists.
3. Read the exploit's code; REMOVE the .firebaseio.com concatenation so the PUT goes directly to the web host itself.
4. Re-run: 'Exploited Successfully' - the file uploads. Verify in Burp: a raw PUT request with file data to the web host succeeds without any authentication.
5. Root weakness: the ANONYMOUS PUT method is enabled on the web server - any unauthenticated user can upload arbitrary files; craft the PUT directly, no exploit tool needed.
6. Impact framing: data integrity and confidentiality (inject content served to users, phish, serve malware), unauthenticated arbitrary write.
7. Fallback recon on any Firebase-looking endpoint: request /.json and /users.json directly for unauthenticated database reads.
8. Technique: (1) always test whether PUT (and other verbs) are enabled for uploads on a web root - a misconfigured anonymous PUT is a critical on its own; (2) when a public exploit 'fails', read its source - hardcoded assumptions (like the firebaseio.com suffix) may be hiding the real, simpler vulnerability; (3) Firebase detection trio: Wappalyzer, JS Miner, nuclei.

Root cause: The web server had the anonymous PUT method enabled, allowing unauthenticated arbitrary file uploads to the web root.

> Source: https://scr1pty.medium.com/insecure-firebase-unauthorized-write-access-on-crypto-exchange-bug-bounty-9e9187b627b1
