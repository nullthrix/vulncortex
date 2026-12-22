# Subdomain Takeover — Techniques

5 step-by-step write-ups.

## WordPress subdomain takeover on a Bugcrowd private program

**Target:** Bugcrowd private program (event subdomain)

**Severity/Bounty:** Not stated

1. Enumerate the program's subdomains and resolve each one; look for CNAMEs pointing at hosting that no longer exists.
2. An old event site was removed but its DNS record still points at the WordPress host - the target returns the host's 'not found' page.
3. Claim that name on the hosting provider (create the same site/subdomain there) so the dangling DNS now resolves to your content.
4. Serve proof content on the in-scope subdomain and report the takeover.
Root cause: The DNS record was left pointing at a deprovisioned third-party hosting resource, so anyone who re-registers that resource controls the subdomain.

> Source: https://sapt.medium.com/wordpress-subdomain-takeover-on-bugcrowd-private-program-f59b5a0d74a7

---

## What 217 subdomain-takeover reports actually look like: target the forgotten, not the internal

**Target:** Analysis of 217 HackerOne SDTO reports + 74 write-ups

**Severity/Bounty:** Not stated

1. Don't assume takeover targets are hidden internal hosts: in the dataset only 27.1% of vulnerable subdomains were internal-style (`stage`, `dev`, `test`, `-admin`), while 57% were once public - failed products and campaigns whose CNAME was never removed.
2. The most common vulnerable name was `blog` (5 instances), followed by other content/CMS hosts; check every marketing/event/blog subdomain first.
3. Permutate known subdomains (AltDNS) to surface `photo-test`, `dev-admin`, `api.techprep`-style names that pure enumeration misses.
4. Use `can-i-take-over-xyz` as a reference for provider fingerprints, but verify each candidate by hand - the fingerprint page alone is not proof.
5. Impact scales with what the host can reach: cookie scope on the parent domain, OAuth redirect URIs, CORS origins, and email/SPF records turn a takeover into account takeover or phishing at scale.
Root cause: Takeovers persist because DNS records outlive the third-party service they point at, and the highest-value names are abandoned public-facing subdomains rather than internal ones.

> Source: https://medium.com/@nynan/what-i-learnt-from-reading-217-subdomain-takeover-bug-reports-c0b94eda4366

---

## Fastly subdomain takeover through a double CNAME ($2,000)

**Target:** Private program (redacted) - next.redacted.com

**Severity/Bounty:** USD 2,000

1. Enumerate with Google dorks (`site:*.redacted.com -www -www1 -blog`), `amass enum -passive`, and `gobuster dns -show-cname`; merge with `anew`.
2. Resolve CNAMEs for every host (`httpx -cname cnames.txt` or a `dig` loop) and look for chains.
3. `dig next.redacted.com CNAME` returns two records: webflow.io first, then `redacted.fastly.net` - the first CNAME redirects to the second.
4. httpx shows `https://next.redacted.com [500] [Fastly error: unknown domain next.redacted.com]` - the Fastly fingerprint for an unclaimed service.
5. This fingerprint alone is usually not exploitable; it becomes a takeover only when the domain has not already been claimed by another Fastly customer - try claiming it in Fastly and serve your content.
6. Report the takeover with the CNAME chain and the claimed content ($2,000).
Root cause: The subdomain's CNAME chain ends at a Fastly service name that no customer has claimed, so anyone who registers that service name controls the subdomain.

> Source: https://medium.com/@valluvarsploit/fastly-subdomain-takeover-2000-217bb180730f

---

## HatenaBlog custom-domain takeover - no domain verification on the PRO feature

**Target:** hatenablog.com platform (real disclosure on a Japanese bug bounty program, 2024-07-18)

**Severity/Bounty:** real-world takeover disclosed

1. HatenaBlog (Japanese blogging platform) PRO (paid) supports custom domains: point an A record at 13.230.115.161 / 13.115.18.61 or a CNAME at hatenablog.com, then set the custom domain in the Hatena configuration.
2. There is NO domain-ownership verification: any Hatena PRO account can claim any domain whose DNS already points at HatenaBlog.
3. Takeover scenarios: (a) DNS record set but the custom domain was never configured in Hatena; (b) blog deleted but the DNS record left in place; (c) expired HatenaBlog PRO subscription (unconfirmed).
4. Detection: enumerate subdomains, flag any pointing at hatenablog.com or the two A-record IPs; the takeover signal is the Hatena error page served on the subdomain.
5. PoC: register a Hatena ID, create a blog, purchase PRO (required for custom domains), configure the victim subdomain as the custom domain at blog.hatena.ne.jp/my/config/detail - the subdomain now serves your content.
6. Technique: (1) fingerprint: CNAME hatenablog.com or A 13.230.115.161 / 13.115.18.61 plus the platform error page = claimable; (2) the PoC requires a paid PRO subscription - factor that into program rules before claiming; (3) general rule: custom-domain features WITHOUT domain verification are takeover primitives - dangling DNS plus no verification equals claimable.

Root cause: HatenaBlog's custom-domain feature performed no domain-ownership verification, so any PRO subscriber could claim a domain whose DNS records pointed at the platform but whose owner had not configured (or no longer maintained) the custom-domain setting.

> Source: https://medium.com/@daichiharada/subdomain-takeover-hatenablog-2cb3576bf881

---

## Broken link hijacking on social media - register the dead handle a trusted site's footer links to

**Target:** company web property (day-job pentest; footer Instagram logo)

**Severity/Bounty:** brand impersonation / phishing from trusted link (internal pentest finding)

1. Enumerate the target's subdomains and pages; when the core attack surface is hardened, browse pages casually and inspect every EXTERNAL link (footers, contact pages, press kits).
2. Notice the footer Instagram logo; the href wraps https://www.instagram.com/abc.com/ (often via a Google redirector: google.com/url?q=<instagram URL>).
3. Click it - the Instagram profile is a broken/dead link (account deleted, renamed, or never created), showing the platform's page-not-found.
4. Register a NEW Instagram account with exactly that username (abc.com).
5. Revisit the target's page and click the logo again - it now leads to the attacker-controlled Instagram account: the trusted site vouches for the impersonation profile (phishing/brand abuse from the company's own page).
6. Technique: (1) broken link hijacking is the subdomain-takeover sibling for NON-DNS references - any dead external handle (Instagram, Twitter/X, TikTok, GitHub, YouTube, LinkedIn company page) linked from a trusted site can be re-registered; (2) sweep footer/contact/press links for 404 social profiles (deleted, renamed, or typo'd handles); (3) the Google /url?q= redirector wrapper is a common pattern for embedded social links - unwrap it to see the real target; (4) impact framing: the company's own page directs users to the attacker's profile - ideal for targeted phishing.

Root cause: The site embedded a link to an Instagram profile that no longer existed, and Instagram allows re-registration of freed usernames, so an attacker could claim the handle and have the trusted site's link resolve to an account they control.

> Source: https://medium.com/@josekuttykunnelthazhebinu/how-i-took-over-an-instagram-account-using-broken-link-hijacking-found-open-redirections-on-c03b0c62add6
