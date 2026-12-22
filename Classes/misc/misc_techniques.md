# Miscellaneous — Techniques

1 step-by-step write-ups.

## A year of findings: referrer CSRF bypass, blind XSS through a password-change request, reset-link poisoning, GraphQL IDOR and a staging Grafana

**Target:** Private program (redirect.com) - 11 separate findings

**Severity/Bounty:** Not stated (one access-control finding worth $2000)

1. Referrer-based CSRF bypass: the app validates `Referer` against the string `target.net`. Host the attack page on `https://target.net.ourdomain.com/` - the referrer contains `target.net`, the regex passes, and the forged request goes through. Always check whether the referrer check is a substring/regex rather than an origin comparison.
2. Blind XSS past a "name can be set once" rule: the limit is enforced in the profile UI, but the registration completion request also accepts `lastName`. Intercept `POST /en-gb/register/savePassword`, set `lastName="><input onfocus=eval(atob(this.id)) id=<b64 payload> autofocus>` and the payload lands in the admin panel on the next view.
3. Password-reset link poisoning: the reset request takes `{"loginId": "<victim>", "baseURL": "https://attacker", ...}`; the mail is sent to the victim but the reset link is built on the attacker's `baseURL`, so `createPasswordKey` is delivered to the attacker when the victim clicks.
4. GraphQL IDOR: the catalog endpoint returns 10M records of PII when the tenant/owner id in the query variables is swapped - test every id-bearing variable, not just REST paths.
5. Staging Grafana at `grafana.stg.<domain>` still had the default `admin:admin` login - a foothold plus dashboards with internal data.
6. In-scope AWS bucket takeover: a bucket referenced by the app was deleted/unclaimed, so it could be re-registered and served from the app's origin.
7. Two-admin IDOR: an access-control bug between admins of different tenants ($2000) that every other tester missed - always test peer-role (admin -> admin of another org) not just user -> admin.
Root cause: A chain of weak input-trust decisions: substring referrer checks, UI-only enforcement of one-time fields, client-controlled reset base URLs, unvalidated GraphQL owner ids, default staging credentials and unclaimed storage names.

> Source: https://dhakalbibek.medium.com/2022-a-year-of-fascinating-discoveries-d3277dfb006f
