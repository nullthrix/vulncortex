# Denial of Service — Tips

13 tips, payloads and methodology notes.

## Denial of Service

> A Denial of Service (DoS) attack aims to make a service unavailable by overwhelming it with a flood of illegitimate requests or exploiting vulnerabilities in the target's software to crash or degrade performance. In a Distributed Denial of Service (DDoS), attackers use multiple sources (often compromised machines) to perform the attack simultaneously.

> Source: PayloadAllTheThings

---

## Denial of Service — Methodology

Here are some examples of Denial of Service (DoS) attacks. These examples should serve as a reference for understanding the concept, but any DoS testing should be conducted cautiously, as it can disrupt the target environment and potentially result in loss of access or exposure of sensitive data.

> Source: PayloadAllTheThings

---

## Locking Customer Accounts

Example of Denial of Service that can occur when testing customer accounts. Be very careful as this is most likely **out-of-scope** and can have a high impact on the business. * Multiple attempts on the login page when the account is temporary/indefinitely banned after X bad attempts.

```ps1
for i in {1..100}; do curl -X POST -d "username=user&password=wrong" <target_login_url>; done
```

> Source: PayloadAllTheThings

---

## Memory Exhaustion - Technology Related

Depending on the technology used by the website, an attacker may have the ability to trigger specific functions or paradigm that will consume a huge chunk of memory. * **XML External Entity**: Billion laughs attack/XML bomb ```xml <?xml version="1.0"?> <!DOCTYPE lolz [ <!ENTITY lol "lol"> <!ELEMENT lolz (#PCDATA)> <!ENTITY lol1 "&lol;&lol;&lol;&lol;&lol;&lol;&lol;&lol;&lol;&lol;"> <!ENTITY lol2 "&lol1;&lol1;&lol1;&lol1;&lol1;&lol1;&lol1;&lol1;&lol1;&lol1;"> <!ENTITY lol3 "&lol2;&lol2;&lol2;&lol2;&lol2;&lol2;&lol2;&lol2;&lol2;&lol2;"> <!ENTITY lol4 "&lol3;&lol3;&lol3;&lol3;&lol3;&lol3;&lol3;&lol3;&lol3;&lol3;"> <!ENTITY lol5 "&lol4;&lol4;&lol4;&lol4;&lol4;&lol4;&lol4;&lol4;&lol4;&lol4;"> <!ENTITY lol6 "&lol5;&lol5;&lol5;&lol5;&lol5;&lol5;&lol5;&lol5;&lol5;&lol5;"> <!ENTITY lol7 "&lol6;&lol6;&lol6;&lol6;&lol6;&lol6;&lol6;&lol6;&lol6;&lol6;"> <!ENTITY lol8 "&lol7;&lol7;&lol7;&lol7;&lol7;&lol7;&lol7;&lol7;&lol7;&lol7;"> <!ENTITY lol9 "&lol8;&lol8;&lol8;&lol8;&lol8;&lol8;&lol8;&lol8;&lol8;&lol8;"> ]> <lolz>&lol9;</lolz> ``` * **GraphQL**: Deeply-nested GraphQL queries. ```ps1 query { repository(owner:"rails", name:"rails") { assignableUsers (first: 100) { nodes { repositories (first: …
```

> Source: PayloadAllTheThings

---

## SQL wildcard DoS: a filename packed with LIKE wildcards crashed the listing query

Applications that feed user strings into SQL `LIKE` can be crashed without a single injection character. Treat `%`, `_` and the bracket character classes `[...]` / `[^...]` as wildcards and make the pattern expensive: a file uploaded as `%n[^n]y[^j]l[^k]d[^l]h[^z]t[^k]b[^q]t[^q][^n]!%.txt` was stored in the database and, when the upload path was rendered, the database spent so long matching the pattern that the application crashed. The same payload works in search boxes, comments, image names and message subjects. Keep it single-shot and non-destructive, capture response-time growth (or the 500/crash) as evidence, and report it as a denial-of-service rather than SQL injection.

> Source: https://shahjerry33.medium.com/sql-wildcard-dos-hang-till-death-adbae66d1f7b

---

## Seat-lock replay: hold inventory in a booking flow by re-sending the lock request

A travel booking flow locks selected seats for a short period per request. Re-sending the same seat-lock request every lock period kept the seats reserved for as long as the loop ran - eventually whole buses/trains showed as sold out to other customers. RedBus and MakeMyTrip paid (roughly INR 10k / 13.5k vouchers); Cleartrip classified the same report as intended behaviour, so expect that answer. Test the lock/hold endpoints of flights, trains, hotels, event tickets and appointment slots: measure the TTL, replay inside it, and check whether the lock is tied to a real booking that can be cancelled.

> Source: https://infosecwriteups.com/redbus-makemytrip-bug-bounty-requests-tampering-aba8ea61da00

---

## A very long password turns the login form into a hashing DoS

Passwords are stored hashed, and modern hashes are deliberately expensive - so a login request with a multi-megabyte password makes the server spend seconds of CPU on one request. A handful of those in parallel starves the login endpoint for everyone else, which on an e-commerce site means customers cannot log in or check out. The check is trivial: send a POST to the login endpoint with a 5-10 MB password value and watch the response time and the CPU. The fix is to cap the input length before hashing (reject anything over a few hundred characters), and to rate-limit by source as well as by account - a DoS needs no credentials at all.

> Source: https://infosecwriteups.com/login-dos-that-requires-simply-sending-a-lot-of-specially-crafted-requests-2ca927c628dd

---

## Unthrottled e-mail sending to addresses that cannot exist can get the sender's SES account suspended

The platform sent its transactional e-mail through Amazon SES, and the endpoint that triggers a mail had no rate limit. Sending to addresses that violate the RFC (or simply do not exist) produces hard bounces, and AWS SES suspends an account whose hard-bounce rate passes 10% - so an unthrottled endpoint is a denial-of-service against the sender's own mail account, not only against the inbox of the victim. The impact grows with the queue: the mail provider's reputation, the deliverability of legitimate mail and the sender's daily quota all degrade. Test the sending endpoint for a throttle (and check the provider's bounce rules) - and report it as a business-impact DoS, since the attacker never needs credentials.

> Source: https://shubham-srt.medium.com/increasing-impact-of-no-rate-limit-on-email-endpoints-d66cf08dafaf

---

## Unbounded work inside a global mutex - shared-reference graphs stall the whole execution layer, not just one request

A DAG smart-contract platform (Autonomous Agents) serialized agent-trigger execution behind ONE global mutex ('aa_triggers') to keep state changes deterministic. Crafting a transaction whose Response Unit state object expanded exponentially - nested triggers arranged in a self-referential pattern where the SAME sub-object is referenced from many places - made the node's objectHash.getBase64Hash(message.payload) and the JSON.stringify() debug logging traverse the reference graph without memoization: the CPU hung on exponential re-traversal of shared nodes while still holding the global lock, so ALL agent transactions across the network stalled (payments and consensus unaffected; measured SLA violations). Byte size stays tiny - the complexity lives in the reference TOPOLOGY, not the payload length. Fix was architectural: WeakMap memoization of sub-object hashes (shared reference -> return the cached hash) plus WeakSet cycle detection, turning traversal O(N). $1,000, Medium severity, fixed in under 24h. Battery: (1) grep node/daemon code for mutex acquisitions (mutex.lock(), KeyedMutex, synchronized blocks) - ANY unbounded operation on user-controlled data inside a lock is a whole-layer DoS candidate, because one slow request blocks every other request queued on the same lock; (2) build payloads whose OBJECT GRAPH reuses shared references (the same nested object embedded at many depths) rather than deep nesting alone - naive recursive serializers/hashers (JSON.stringify, object-hash, gob.Encode) re-traverse shared subtrees exponentially; (3) remember log.debug(complexObject) still executes the serialization in production even when the log line is dropped - logging of user-controlled complex objects is a classic hidden complexity sink; (4) check whether a transaction can reference itself - flattening a graph into a tree for hashing/storage blows up CPU or RAM; (5) report framing: an execution-layer stall with SLA measurements beats a theoretical 'slow endpoint'. Side-morsel: Immunefi's ZKPassport KYC wall was bypassed by DMing the founder on Telegram, who accepted the report as Immunefi-equivalent - when the disclosure front door is KYC-locked, a direct founder DM with a ready report + working PoC is the legitimate path. Distinct from XML entity expansion / GraphQL deep nesting (covered elsewhere in this class): there the payload TEXT grows exponentially; here the payload stays small and the reference topology does the damage.

> Source: https://medium.com/@sumitshahorg/freezing-the-autonomous-agent-layer-how-i-found-a-critical-dos-in-a-major-dag-platform-b166bc238b69

---

## Stored DoS via missing parameter - empty values are validated, parameter absence is not

Product-review platform, real target, bounty rewarded. Review submission POST carries note_global (rating: 20 = dislike, 100 = like) plus review text fields. Testing ladder: (1) note_global as an EMPTY value -> {error: All the fields must be filled} - the backend DOES validate empty; (2) note_global REMOVED entirely from the request -> 200 {success: true} - the review is stored with the missing/invalid state; (3) refresh the product page: it is completely broken - for ALL users, across incognito and other accounts, persistently until manual intervention. The rendering logic fails permanently on the poisoned stored record. Impact: any user can break any product page - persistent stored denial of service, no privileges, automatable for mass disruption (sales loss per page). Battery: (1) the empty-vs-absent split: for every required parameter, test the value as empty AND the parameter fully removed - validation frequently covers empty strings but not absent keys, and the code path differs; (2) when a write succeeds with malformed state, immediately view the object from the READER side (fresh session, other account, incognito) - the bug is not in the write response but in what the rendering path does with the stored record; (3) stored-DoS framing: one cheap write breaks a public page for everyone until manual cleanup - report business impact per poisoned page, not per request.

> Source: https://medium.com/@mostafaabogoda8/stored-dos-via-missing-parameter-4e0394f211d4

---

## Orphaning objects via unvalidated foreign-key assignment - assignee_id accepts non-existent, cross-tenant, and no-access users, and the card vanishes for everyone

SaaS workflow platform, $1,000 bounty plus $150 retest bonus. The UI only offers valid assignees (same organization, workflow access) - but the backend PATCH /api/people/v2/workflows/{workflow_id}/cards/{card_id} never validates the assignee_id. Three distinct behaviors by ID class: (1) NON-EXISTENT user ID - the assignment succeeds, the UI shows 'Assigned to: Loading...', and the card disappears from normal views; the card still exists in the database and workflow counts still include it, but no one can access or resolve it - a permanent orphan; (2) a user from ANOTHER ORGANIZATION - assignment accepted, card invisible to anyone in the current org: a silent cross-tenant reference injection; (3) a valid same-org user WITHOUT workflow access - that user cannot see the card and other users lose visibility. The impact argument that got it paid (the analyst initially asked 'isn't this just deletion?'): deletion is VISIBLE, logged, recoverable, and easy to detect; orphaning is SILENT, hard to trace, breaks workflow counts and reporting, and the state is effectively unrecoverable - a logic-level denial of service plus a cross-tenant reference injected outside the feature boundary. Fixed by returning 422 validation errors. This is the sibling of the stored-missing-parameter entry in this file: there a parameter's ABSENCE broke the record; here an INVALID VALUE in a foreign-key field orphans the object - test both axes on every write endpoint. Battery: (1) every ID-valued assignment or ownership parameter (assignee_id, owner_id, user_id, reviewer_id, parent_id) gets three probes: a non-existent ID, a cross-tenant ID, and a valid-but-unauthorized ID - watch not just for 403s but for ACCEPTED assignments that break resolution; (2) after the assignment, reload every view that CONSUMES the object (lists, counts, dashboards, reports) - the orphan shows up as Loading... placeholders, phantom counts, and vanished cards, not as error messages; (3) argue severity with the orphaning-vs-deletion contrast (silent, untraceable, unrecoverable) plus the cross-tenant reference injection - that framing converts a 'UI bug' into a paid logic-level DoS.

> Source: https://medium.com/@a13h1/1-150-logic-bug-orphaning-workflow-cards-via-invalid-user-assignment-8feae18b44eb

---

## RRULE recurrence bombs on calendar auto-import - BYHOUR x BYMINUTE x BYSECOND expands to 86,400 instances/day at render time, the dense-rule sanitizer only guards the .ics import path (not email-opened invites), and the poisoned event persists server-side for a reinstall-proof cross-platform DoS

Real bounty on a privacy-first encrypted calendar platform (paid; the author's test accounts were left in an irrecoverable state and had to be recovered server-side by the vendor team - which is itself the impact proof). THE PAYLOAD (embarrassingly simple - the SMS-bomb/zip-bomb energy alive in 2026): calendar events use RRULE to define recurrence (FREQ=DAILY for a daily standup). RRULE also supports selectors - repeat daily but specifically at these hours, these minutes, these seconds. Specify every hour (0 through 23), every minute (0 through 59), and every second (0 through 59): 24 x 60 x 60 = 86,400 instances PER DAY, with no end date (forever). THE RENDER-TIME EXPLOSION: when the victim opens their calendar to that month, the rendering engine expands the recurrence rule into drawable events, allocating memory for each instance across the visible range - the heap fills, garbage collection kicks in and cannot keep up, and the client dies with OutOfMemoryError: Failed to allocate (<1% of heap free after GC), process dies. The app crashes, is reopened, re-syncs the same event, tries to render, crashes again. THE PERSISTENCE (what makes it report-grade): the event lives SERVER-SIDE - reinstalling the app does not help, logging out and back in does not help; the poison is in the account. The recurrence has no end date, so every future view is affected too: the victim cannot access their calendar on mobile, desktop, OR web - cross-platform denial of service from a single email, permanent until server-side intervention. THE DELIVERY (near-zero-click): most calendar apps auto-import invites by default - the event exists before the victim opens the email, before they accept, before any interaction. Attack = send a crafted invite from any email address (Gmail works fine); victim opens their calendar like a normal person; boom. No phishing, no click-here, no social engineering - just existing as a calendar user. THE SANITIZER GAP (the root cause): the platform DID have validation for dense recurrence rules - it checks BYHOUR/BYMINUTE/BYSECOND and rejects them - but only on certain code paths. Direct .ics file import: validated. An invite arriving via email and opened from within the mail app: SKIPPED. Classic 'we secured the front door but left the garage open' - the same data reaches the renderer through two doors and only one has a lock. The rendering engine also had no upper bound on occurrence generation - it keeps expanding until the end of the visible date range or the end of memory, whichever comes first. THE POETIC LESSON: end-to-end encryption, zero-knowledge architecture, hardened clients, security audits - and it all falls over to 'repeat every second of every day forever'. The oldest tricks (pager-flooding, faxing a black page on loop, SYN floods) still work against the newest platforms because density-based resource exhaustion lives in the DATA FORMAT, not the transport. Distinct from the covered XML entity-expansion / GraphQL-nesting / reference-topology families: those grow the payload text or object graph exponentially at parse time; here the payload is a few dozen bytes of standard RRULE and the damage happens at RENDER time in the client, gated only by which import path delivered it. Battery: (1) on any calendar or scheduling feature (SaaS calendars, mail suites, booking apps, mobile clients): craft an RRULE with dense selectors - FREQ=DAILY with BYHOUR=0..23, BYMINUTE=0..59, BYSECOND=0..59 and no UNTIL - and send it as an invite to a test account; watch the client's render path, not the import path; (2) test EVERY import path separately: direct .ics file import, email-delivered invite opened in-app, web-attachment accept, shared-calendar subscribe, sync from another client - validation that exists on one path is routinely missing on another (path-dependent sanitizers are a class, not an accident: enumerate the doors before concluding the room is guarded); (3) verify persistence semantics: does the poisoned event survive app reinstall, logout/login, and client-side clears? A server-side-persisted crash-on-render is a PERMANENT DoS of the account, not a client glitch - that is the severity argument; (4) confirm auto-import behavior (does the event materialize before acceptance?) - that determines whether delivery is zero-click; (5) check the renderer's expansion bounds - no cap on generated occurrences means visible-range x density is the memory bill; (6) frame the report on cross-platform permanent account lockout (OOM stack trace + server-side-recovery requirement + the un-openable calendar), not on 'app crashed'; (7) generalize: any data format with EXPANSION semantics (RRULE, cron-like schedules, timezone/DST rule sets, recurring-invoice templates, report schedulers) is a density-DoS carrier - find the format's 'every second forever' equivalent and every unguarded path that delivers it.

> Source: https://medium.com/@thesecguy/when-a-calendar-invite-becomes-a-weapon-crashing-apps-like-its-1999-439ca411cda3

---

## Query-language parser backtracking under a process-global lock - unauthenticated ?q= search with nested parentheses hits exponential pyparsing backtracking (~4x cost per nesting level; a 33-byte query burns 52 seconds of CPU) while holding the module-level parser lock, stalling every search, browse, translate and zen page in the worker

HackerOne HIGH, resolved, on Weblate (widely deployed OSS translation platform). THE BUG: Weblate's search-query grammar (weblate/utils/search.py) is built with pyparsing.infix_notation over a term rule that is AMBIGUOUS AT EVERY POSITION, and packrat memoization is never enabled. Parsing a query with nested parentheses therefore BACKTRACKS EXPONENTIALLY: cost grows ~4x per nesting level, so a 33-byte query string consumes 52 seconds of CPU. THE AMPLIFIER: the parse runs inside parse_string() while holding the module-level PARSER_LOCK, so a single request stalls EVERY other search, browse, translate and zen page served by the same worker process - per-request CPU burn becomes a whole-worker stall. THE GUARD GAP (the recurring sibling-view shape): the browse, translate and zen views parse ?q= during form validation with NO authentication decorator and NO rate limiting - the check_rate_limit('search', ...) guard exists only in the separate search view, so the complexity surface is reachable unauthenticated at unlimited rate through the sibling endpoints that parse the same parameter. POSITIONING vs the existing lock-amplification anchor in this file (the DAG-platform global-mutex entry): that entry and this one share the primitive - ANY unbounded operation on user-controlled data inside a global lock is a whole-layer DoS - but the CARRIER here is new: a QUERY LANGUAGE GRAMMAR, not an object graph. Also distinct from XML entity expansion / GraphQL deep nesting (covered elsewhere in this class): there the payload TEXT grows exponentially; here the payload stays tiny (33 bytes) and the GRAMMAR AMBIGUITY does the damage - backtracking without memoization. Fix shapes shipped: packrat memoization / grammar disambiguation, and the rate limit applied to every view that parses the query. Battery: (1) enumerate every input that accepts a query/search/filter SYNTAX (search boxes, advanced query builders, saved-search strings, API q= parameters, JQL/GraphQL-ish filter languages); (2) send deeply NESTED PARENTHESES and mixed operators - measure response-time growth per added nesting level (doubling or quadrupling per level = exponential backtracking, not linear slowness); (3) identify the parser stack (pyparsing without packrat, hand-rolled recursive descent, regex alternation with overlapping branches - all classic backtracking sources); (4) check authentication and rate limiting on EVERY endpoint that parses the string, not just the primary search view - sibling views (browse, export, preview, feed) frequently parse the same parameter during form validation with no guard at all; (5) check whether the parse happens under a shared/global lock (module-level lock, parser singleton, cache mutex, connection pool) - under a lock, CPU burn on one request blocks every other request queued on the same lock, which is the severity upgrade from 'slow endpoint' to 'worker-wide DoS'; (6) frame impact with concurrency measurements: bytes-in vs CPU-seconds, and N concurrent requests stalled per single malicious query; (7) remember the size-to-cost ratio as the headline (33 bytes -> 52 s CPU) - tiny inputs with outsized parse cost are the report hook.

> Source: https://hackerone.com/reports/3898281
