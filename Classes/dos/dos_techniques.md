# Denial of Service — Techniques

15 step-by-step write-ups.

## How a 56KB PNG Brought Down a Library with Millions of Downloads (CVE-2026–109398)

**Target:** gumlet/php-image-resize (< 3.0.1)

**Severity/Bounty:** CVSS 8.7 High / CVE-2026–109398

1. Generated a 56 KB PNG image crafted with decompression amplification properties (dimensions declared as 4000x4000 pixels).
2. Uploaded the image to a PHP application utilizing gumlet/php-image-resize to process user avatars/media.
3. When the library initialized the image in memory via imagecreatefrompng(), PHP attempted to allocate memory for 16 million uncompressed pixels.
4. The memory allocation immediately exceeded the PHP memory limit (memory_limit = 128M), causing worker processes to crash and inducing server-wide denial of service when sent concurrently.
Root cause: The library processed uploaded images and decompressed pixel data into memory before validating source dimensions against safe memory thresholds.

> Source: https://medium.com/@shaikikram2005/how-a-56kb-png-brought-down-a-library-with-millions-of-downloads-cve-2026-109398-b7826d4f38a0

---

## One File. Zero Clicks Needed — A Stored DoS Story

**Target:** Undisclosed diagramming/collaboration tool (bug bounty, paid $300)

**Severity/Bounty:** $300

1. Find an SVG file upload feature (custom shape libraries) — SVGs are XML, XML parsers may support entity expansion.
2. Upload an SVG containing a Billion Laughs (XML entity expansion) payload — a few hundred bytes that expands exponentially.
3. Save the diagram — server-side XML parser tries to expand entities indefinitely, exhausting CPU/memory.
4. Page loads forever — not just for the uploader but for any user who opens the same diagram.
5. Test with two accounts: low-privilege collaborator uploads the SVG into a shared diagram; high-privilege owner opens the same diagram — also permanently frozen. Confirms it's stored and affects all users.
Root cause: SVG XML parser did not disable external entity resolution or entity expansion limits; a few hundred bytes of nested XML entity definitions caused unbounded recursive expansion on every render, making the diagram permanently unloadable.

> Source: https://medium.com/@devyanipardesh7010/one-file-zero-clicks-needed-a-stored-dos-story-68725c5703c3

---

## Permanent Instagram Comment-Section DoS via the comment_text Parameter on GIF Upload

**Target:** Instagram (Meta) Android/iOS

**Severity/Bounty:** Critical (Meta bounty)

1. Intercept the comment flow; uploading a GIF sends a GraphQL request that unnecessarily includes a comment_text parameter.
2. Send POST /api/v1/media/<media_id>/comment/ with the GIF parameters and a crafted value in comment_text.
3. The comment session for that post crashes permanently - neither the owner nor any visitor can open the comment thread.
Root cause: The GIF comment path passed an unvalidated comment_text value into a code path that only expected GIF metadata, and the resulting state corrupted the comment thread permanently.

> Source: https://prathapilango.medium.com/i-can-crash-anyones-instagram-post-zero-day-permanent-dos-meta-bugbounty-2024-a2e50ac15caf

---

## SIP OPTIONS Flood Against a Tandberg VoIP Server

**Target:** Tandberg-4145 VoIP server X14.3.4 (port 5061)

1. Scan the host: `nmap -A -sV -sC <ip>` and find port 5061 running an SSL/SIP service (Tandberg-4145 X14.3.4).
2. Look up the release's CVEs and known SIP flaws.
3. Build a sipp OPTIONS scenario XML with `OPTIONS sip:<target> SIP/2.0`, a spoofed Via/From and `CSeq: 1 OPTIONS`.
4. Run `sipp -sf test_Voip_exploit.xml -s <ip>:<port>` to flood the server with OPTIONS requests.
5. Observe the device becoming unresponsive — flood/DoS.
Root cause: The Tandberg VoIP server exposed SIP on 5061 without rate limiting or anti-flood protection, so a flood of OPTIONS requests exhausted the device.

> Source: https://medium.com/@zpx15266/sip-options-abuse-and-flood-vulnerability-exploit-voip-b9bc030909ae

---

## Long-String DoS in the Shop-Password Field (10 MB Value, EUR 50)

**Target:** self-hosted bug bounty program

**Severity/Bounty:** EUR 50

1. Find the "password-protect my shop" feature and capture its save request.
2. Send a 70-80 character password — response is 200, proving there is no server-side length limit.
3. Send a ~10 MB string in the password field.
4. The server processes the value and returns 500; the shop becomes slow/unresponsive for legitimate users (function-level DoS, possible memory corruption).
Root cause: The shop-password field had no server-side length limit, so a ~10 MB value was accepted and processed, exhausting memory and returning 500.

> Source: https://medium.com/h7w/50-bounty-long-string-dos-attack-bug-and-poc-steps-eaa8a5777263

---

## Gitea 1.14.2: one request full of emoji in an issue comment pinned the CPU (fixed in 1.14.3)

**Target:** Gitea (found on a private-program staging host, then reported upstream)

**Severity/Bounty:** Not stated (credited in the 1.14.3 release)

1. Find the software: `staging-dev.target.com` was running Gitea. Check the version (footer/`/api/v1/version`) - 1.14.2.
2. Create an account on the instance (registration was open) and open an issue.
3. Fill the issue body/comment with a very large number of emoji shortcodes - `:smile:`-style tokens are converted server-side into rendered emoji, and each one is processed at render time.
4. Send them all in one API request (ZAP/Burp replay of `POST /api/v1/repos/<owner>/<repo>/issues/<n>/comments`).
5. Observe the instance: response times climb, the host returns 500s, and CPU usage spikes whenever anyone views the issue - the render loop is unbounded.
6. Report to the target's security team (they redirected it upstream with logs and CPU graphs) and to Gitea with a reproduction on `try.gitea.io`.
7. The fix landed in 1.14.3 (PR go-gitea/gitea#16185). Root lesson: text-formatting pipelines are a DoS surface - emoji, mentions, markdown, and @-links all cost CPU per render.
Root cause: The issue-render pipeline processes an unbounded number of emoji shortcodes in a single comment, so one stored request causes CPU exhaustion for every visitor who views the issue.

> Source: https://medium.com/@knassar702/with-a-single-request-you-can-kill-any-gitea-server-1275c5f3b226

---

## Long-password DoS: an unvalidated 255k-character password hangs the login (CVE-2022-1698)

**Target:** Organizr (outdated version), CVE-2022-1698

**Severity/Bounty:** Not stated

1. Understand the primitive: every login hashes the submitted password, and hashing cost grows with input length.
2. Register and log in, then use the reset-password flow.
3. Generate a huge string: `python3 -c "print('marty'*255684)"`.
4. Set it as the new password - the server accepts it after a short delay.
5. Log out and log in with that password: the response now takes about a minute.
6. Replay the login request roughly 20 times with Burp Intruder - the application stops responding.
7. It recovers in 3-5 minutes but stays broken (blank page, dead login button). Report the missing maximum-length check on the password field.
Root cause: The password field has no length limit, so each login hashes an arbitrarily large string and a small number of concurrent requests exhausts the server's CPU/memory.

> Source: https://marty-k.medium.com/denial-of-service-creating-mayhem-was-never-so-easy-3406a9c518d5

---

## The login lockout had no unlock: enough wrong passwords blocked the account for good

**Target:** Web application (bug bounty)

**Severity/Bounty:** Medium/High (permanent denial of service against a user account)

1. Take a valid account e-mail (your own second account) and send wrong passwords to the login form.
2. Repeat the request with Burp Repeater/Intruder to trigger the lockout, and confirm the account is locked.
3. Read how the lockout behaves: the block lasts far beyond any sane window (well over 30 minutes) and there is no self-service unlock, no cooldown escalation and no admin-visible unlock path.
4. Impact: anyone who knows a victim's e-mail can permanently deny them access to their own account - the attacker never needs credentials, only the identifier (which is often guessable or harvested).
5. Report it as an unauthenticated DoS with a concrete rule: a lockout must be temporary and bounded, must be keyed per source (not per account) for the counter, must offer a self-service reset, and the threshold should be generous enough that the account cannot be burned in seconds.
6. Do not lock accounts you do not own beyond the minimum needed to demonstrate the threshold, and never lock a third party's account in production.
Root cause: The failed-login counter locked the account for an unbounded period with no recovery path, so anyone who knew the account identifier could permanently deny the owner access.

> Source: https://medium.com/@kataeriidubstep/how-i-found-a-permanent-denial-of-service-via-account-lockout-ac1bc33c3c0a

---

## Application-level DoS by nulling an encrypted upload's data parameter

**Target:** vault application (private program)

**Severity/Bounty:** ->

1. Owner (A) invites the attacker (B) to a private vault; B opens the Documentation tab and clicks Add Document (title + Add) with Burp intercepting.
2. The upload request carries the file contents encrypted in the data parameter (e.g. "data":"Azc345gokvdg/et4htgb/w==").
3. Replace the data value with the JSON keyword null ("data":null) and send the request; intercept the response.
4. Owner A opens the Documentation tab - it goes into permanent loading (application-level denial of service for vault users).

Root cause: The server accepts null for the encrypted data field and stores it; the documentation rendering path cannot handle a null document and hangs the UI.

> Source: https://shahjerry33.medium.com/application-level-dos-smoking-with-null-again-364ce16dad74

---

## User-level DoS via homoglyph email registration blocking registration and password reset

**Target:** redacted.com (found via new-asset hunting)

**Severity/Bounty:** ->

1. Find a registration/login endpoint (e.g. via ffuf -c -u https://redacted.com/FUZZ -r -ac -ic -w raft-large-wordlist.txt revealing /account/my-account).
2. Register the homoglyph variant of a victim email first: musab+póс@example.com (Cyrillic ó/с replacing o/c; generate with the Irongeek homoglyph attack generator).
3. The victim's original email musab+poс@example.com can then never register - 'email already in use' is triggered by the visually identical homoglyph address.
4. Password reset also breaks: requesting a reset for the original email stops delivering reset links to ANY of the two addresses, locking the legitimate user out of registration and recovery.
5. Reported together with a captcha bypass to demonstrate impact; the attack requires registering before the legitimate user does.

Root cause: The identity/normalization layer treats homoglyph-equal emails as the same account for duplicate checks but as distinct addresses for mail delivery, so an attacker's homoglyph registration suppresses the victim's mail.

> Source: https://medium.com/@imusabkhan/unveiling-homoglyph-silent-culprit-of-user-level-dos-attacks-86a0576bca3a

---

## Broken application logic - staging signup accepts unvalidated random emails, enabling a registration flood DoS

**Target:** staging.REDACTED.com (Auth0-style universal login)

**Severity/Bounty:** ->

1. Run the standard recon pipeline (subdomains, naabu ports, ffuf directories, httpx tech, wafw00f, nuclei) and identify a staging subdomain with its own login/registration.
2. The staging registration (Auth0-style /u/signup state universal-login) accepts ANY random string as an email - no format/DB/validation check and no verification loop.
3. Register an unlimited number of users with garbage emails (each gets a real account).
4. Impact: each junk registration consumes a database row and server resources - flooding the application's user pool degrades performance for real users (denial of service via registration flood).

Root cause: The staging registration path performs no email validation or verification, so unlimited garbage accounts can be minted, exhausting the shared user store/server pool.

> Source: https://medium.com/@saitle74/broken-application-logic-bug-doesnt-validate-email-leading-to-dos-d5ff73e752b4

---

## wp-cron.php DoS - hammering the cron loopback with doser.py until 502

**Target:** [Redacted].[Redacted].com (WordPress, found via recon)

**Severity/Bounty:** -> (application unavailability, 502)

1. Recon the target with Sudomy: sudomy -d example.com -cF -tO -gW --httpx --dnsx -aI webanalyze --slack -sS; open webanalyze.txt for the technology fingerprint.
2. Identify WordPress; run wpscan with an API token for current CVEs: wpscan --url https://target/ --wp-content-dir --wp-plugins-dir -e vp dbe vt --random-user-agent --api-token <token>.
3. Target the wp-cron.php endpoint: every request to /wp-cron.php spawns the cron loopback processing, tying up PHP workers for the full spawn cycle.
4. Run the doser.py tool against it: python3 doser.py -t 999 -g 'https://target.com/wp-cron.php' (~1000 requests).
5. After the burst the site returns 502 - application unavailable, server overloaded.
6. Note: only test DoS where the program's scope explicitly allows it.
7. Technique: on WordPress targets, /wp-cron.php is a force-multiplier for DoS because each hit triggers server-side loopback work (the cron spawns HTTP requests back to itself); disabled/long-running crons amplify. A 502 from ~1000 single-host requests is the impact proof.

Root cause: The WordPress wp-cron.php endpoint performs server-side loopback processing on every request, so a modest request burst exhausts the PHP workers and takes the application down.

> Source: https://medium.com/@saeidmicro/wordpress-application-vulnerable-to-dos-attack-via-wp-cron-php-da521e854fe5

---

## Prototype-method path segment on a share-link renderer - infinite client retry loop rate-limits the victim's own account

**Target:** Discord (discord.new template-share domain)

**Severity/Bounty:** high ($$$$ bounty + Bug Hunter badge, fixed)

1. Map the share-renderer: Discord's template feature uses discord.new/<template-id> which renders the template in the client.
2. Feed it a non-ID path segment that resolves to a JavaScript prototype method (example: discord.new/toLocaleString) - the renderer fails to resolve a template object and retries the render in an infinite loop.
3. A single such link only burns background requests; the impact comes from volume - post hundreds of the links across channels (or get a victim's client to load them).
4. Effect: the victim's client lags under the request flood and Discord rate-limits the ACCOUNT for minutes-to-hours, locking them out of all features.
5. Technique: (1) share/render domains that look up templates by path segment can hit prototype methods or other unexpected lookups - probe non-ID segments (JS method names, array markers, weird types) and watch for retry loops; (2) the DoS impact lands on the VIEWER's account (self-inflicted rate limit), not the sender - frame it as account lockout; (3) verify loop persistence, then report with a minimal single-link PoC plus the volume scenario.

Root cause: The discord.new template renderer did not validate the path segment as a template ID, so a prototype method reference caused an unbounded client-side render-retry loop whose background request flood triggered Discord's own account rate limiting, locking out the viewing account.

> Source: https://mirzebaba.medium.com/how-i-discovered-a-high-severity-vulnerability-on-discord-and-got-rewarded-bb327902fbb9

---

## Replay your own-object DELETE to delete others' comments - then automate the loop to turn a transient glitch into sustained DoS

**Target:** public BBP (images-app.com - social photo-sharing app)

**Severity/Bounty:** P3 triaged, downgraded P4 (initial report closed N/A)

1. In the comment feature, delete your own comment - 200 OK; replay the exact same DELETE request multiple times - still 200 OK each time.
2. Reload the photo: ALL comments are gone (each replay of the own-comment delete removed further comments, not just yours).
3. Expect transience: the deletion is not persistent - comments reappear once another user adds a new comment (the list self-heals), which is why a hasty first report was closed N/A (the triager could not reproduce standing impact).
4. Build the sustained version: capture the delete request to req.txt and run a loop (Python requests) that replays it every ~30 seconds, 5 requests per cycle - every new comment any user posts is deleted along with all existing ones, denying the comment feature platform-wide.
5. Report the sustained-impact version with the script's behaviour documented (the automated replay makes the denial continuous instead of transient).
6. Technique: (1) replay destructive requests that should be idempotent - a DELETE of your own object processed repeatedly often walks further objects (batch/queue semantics); (2) when a bug's impact is transient (state self-heals), do NOT report the one-shot - automate the trigger in a loop and report the sustained denial-of-feature instead; (3) the N/A-reversal pattern: reproduce-on-demand via script beats a one-time screenshot.

Root cause: The comment-deletion endpoint was not idempotent and re-processed replayed delete requests beyond the caller's own comment, and the deletion pipeline self-healed on new activity, so only continuous automated replay exposed the real impact - denial of the comment feature.

> Source: https://hashimamin.medium.com/from-n-a-to-a-simple-python-script-led-to-application-level-dos-83a65f75b7dc

---

## Malformed GIF with aggressive frame parameters OOMs the recipient's chat app

**Target:** Facebook and Messenger Android apps (Meta bug bounty; $500 awarded)

**Severity/Bounty:** app crash (OOM) on rendering the GIF; $500 bounty

1. Start from a known precedent: CVE-2019-3568 (WhatsApp) showed malformed media crashing chat renderers - ask how the current platform handles GIFs with hostile parameters.
2. Craft the GIF by editing the format blocks (Logical Screen Descriptor, Global Color Table, Graphics Control Extension, Image Descriptors): set a 0-second inter-frame delay, an infinite loop count, and an exceptionally large number of frames so the renderer allocates frame buffers far beyond the file's compressed size.
3. Send the crafted GIF to the target account through the platform's normal chat delivery - no user interaction beyond the app rendering the message preview is needed.
4. Observe memory: the app's memory consumption spikes while decoding/queuing frames and culminates in an Out-Of-Memory crash; post-crash analysis shows the renderer never caps total allocation against the declared frame count.
5. Technique: (1) the decompression-bomb class applies to ANIMATED media, not just still images - frame COUNT and loop/delay metadata are the bomb parameters for GIFs, not pixel dimensions alone; (2) impact is client-side DoS of the recipient's app via an ordinary message send - no server-side resource is touched, which keeps the test inside normal chat usage; (3) test each renderer separately (sender preview, recipient notification, full conversation view) since allocation happens per rendering context; (4) report framing: OOM crash from a single received message = availability impact on every user who receives it.

Root cause: The client-side GIF renderer trusted the file's declared frame count, delay and loop metadata without bounding total memory allocation, so a small crafted file could force unbounded buffer allocation and crash the app.

> Source: https://medium.com/@muriarfad/500-bounty-excessive-memory-usage-in-messenger-and-facebook-app-when-rendering-invalid-gifs-b1f1bf15ba18
