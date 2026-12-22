# Miscellaneous — Tips

9 tips, payloads and methodology notes.

## misc: Check for frame injection / clickjacking

Check for frame injection / clickjacking

---

## misc: Check persistent cookies

Check persistent cookies

---

## misc: Check caching / sensitive data in URL params

Check caching / sensitive data in URL params

---

## misc: Check forms with autocomplete enabled

Check forms with autocomplete enabled

---

## misc: Follow up any information leakage

Follow up any information leakage

---

## misc: Check IIS short filename via shortscan

Check IIS short filename via shortscan

---

## Cronjob-Driven Bugs in Web Applications

Cronjobs are the automated workers behind subscriptions, invoices, exports, backups and notifications — and they trust the data they consume. Hunt them where a user action queues asynchronous work: submit data designed to break the worker (oversized fields, special characters, duplicate records) and watch for DoS, corrupted state, or data poisoning of other users' jobs. Because the worker often runs with elevated privileges and shells out to system commands, trace where user-controlled values reach the command line (filenames, report names, export paths) and test for command injection there. Also test whether cron-triggered endpoints are reachable/unauthenticated, and whether jobs re-check authorization at execution time rather than trusting the enqueuing request.

> Source: https://medium.com/@bag0zathev2/cronjobs-for-hackers-bugbounty-article-7d51588d0fd5

---

## Unicode lookalikes walk straight through string-based domain blocklists

An admin had blocked `@gmail.com` invites, but `@gmaĨl.com` (Latin capital I with tilde) was accepted - the blocklist compared raw strings while the rest of the stack normalised the address to gmail. The same trick applies to blocked words, usernames and tenant domains: swap ASCII characters for homoglyphs from another script (`0xacb.com/normalization_table` is a ready table), then check whether registration, invitation or mail delivery treats it as the original. Confirm the bypass lands on the real service (mail delivered, account usable) before reporting.

> Source: https://medium.com/@bag0zathev2/title-7c4cb8b49b23

---

## Five classes that are easy to walk past

A grab-bag worth re-testing on every target because they are rarely in the checklist. XSSI (Cross Site Script Inclusion): a JSON endpoint that can be loaded with a `<script>` tag and whose array response leaks with a leading `)]}',` prefix missing - inject `[]` or a callback to turn it into a readable leak. Cross-user defacement: a profile or shared-document field that one user can write into another user's view, so the second user sees the first one's content. Delimiter injection: fields that end up in a CSV/JSON/text export without escaping - a value containing the delimiter or a formula (`=cmd|...`) is carried into the exported file. SMTP header injection: a field that ends up in an e-mail header (From, To, Subject) lets you add headers, recipients or attachments. Overly restrictive account lockout: a lockout policy so strict that anyone can lock a victim out permanently with a handful of wrong passwords.

> Source: https://medium.com/@vflexo/hunting-for-vulnerabilities-that-are-ignored-by-most-of-the-bug-bounty-hunters-part-1-187b35508e56
