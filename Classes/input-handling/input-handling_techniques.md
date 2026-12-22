# Input Handling — Techniques

2 step-by-step write-ups.

## Reflected Error Parameter Injection via error_description ($150)

**Target:** HackerOne program (example.com)

**Severity/Bounty:** $150

1. On the login page, trigger an error by changing a parameter; the error text is reflected in the URL as error_description=something+is+not+working+right+Please+try+again+later.
2. Edit error_description in the URL and reload.
3. The page renders the attacker-controlled error message - reflected parameter injection.
Root cause: The error_description URL parameter was reflected into the page without validation or encoding.

> Source: https://medium.com/@janmaciejewski07/how-i-earned-150-for-reporting-a-simple-parameter-bug-90734441dcd5

---

## URL allowlist bypass with a double-at (`@@`) host in a profile picture URL

**Target:** Private program (redacted) - profilePicture parameter

**Severity/Bounty:** Bounty paid (amount not stated)

1. Send `profilePicture=https://mydomain.com/1.jpg` - rejected as invalid; `https://img.redacted.com/random.jpg` - accepted. So the backend allowlists the `img.redacted.com` host.
2. Try URI-normalisation payloads: `https://img.redacted.com｡mydomain.com/1.jpg` (ideographic full stop) and `https://img.redacted.com.ⓜⓨⓓⓞⓜⓐⓘⓝ.ⓒⓞⓜ/1.jpg` (circled letters) - both fail.
3. The classic `https://img.redacted.com@mydomain.com` userinfo trick also fails (the validator parses userinfo correctly).
4. Use a double at: `https://img.redacted.com@@mydomain.com/1.jpg` - accepted, and the stored picture points at the attacker host.
5. Report the allowlist bypass; the same `@@` shape is worth trying on any URL validator (webhooks, image proxies, redirect params).
Root cause: The URL validator splits on the first `@` to extract the host while the HTTP client resolves the authority differently, so a second `@` shifts the real host to the attacker's domain.

> Source: https://marxchryz.medium.com/url-validation-bypass-using-browser-uri-normalization-cf545d33d13f
