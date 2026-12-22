# Broken Link Hijacking — Techniques

5 step-by-step write-ups.

## Broken link hijacking: expired social-media handles on Dropbox/HelloSign pages paid $500

**Target:** Dropbox + HelloSign (bug bounty)

**Severity/Bounty:** USD 500 total (300 + 200)

1. On the target's site (Dropbox had just absorbed HelloSign), scroll to the footer and click every social-media icon.
2. One icon points to a Twitter account for the acquired brand that no longer exists - the handle is unregistered.
3. Register that exact handle with your own account and post a PoC. The target's own page now links to attacker-controlled content under the target's brand.
4. Report it; Dropbox paid $300 and fixed the link.
5. Repeat across subdomains: the same check found an unclaimed Facebook page on another Dropbox property - another $200.
6. Automate at scale with `socialhunter` (github.com/utkusen/socialhunter), which crawls a host list and flags social links that resolve to 404/non-existent accounts.
Root cause: The site links to social-media accounts it no longer owns, so an attacker can register the abandoned handle and control content reached from the trusted domain (phishing, brand abuse).

> Source: https://medium.com/@coffeeaddict_exe/500-in-5-minutes-45977e89a337

---

## Deleted business URLs stayed claimable: enumerating old slugs let anyone take over a brand's handle ($300)

**Target:** Private bug bounty program (redacted) - business URL/handle feature

**Severity/Bounty:** USD 300

1. Find the "edit business URL" feature, change your business URL two or three times and record every value.
2. Register a second account and try to claim one of your own old/deleted URLs - it is claimable immediately.
3. Escalate: enumerate the program's subdomains (~500), open them and note the paths that expose previously used business slugs (404/403 pages still leak the slug).
4. Claim those old slugs from the second account - all succeed, including brands that deleted their URL long ago.
5. There is no cooldown and no verification email holding a handle, so a released URL can be re-registered by anyone, enabling impersonation and phishing on a trusted domain.
6. Report it as broken-link hijacking / handle takeover with the list of claimable slugs as evidence.
Root cause: Business URLs are released the moment they are changed, with no cooldown, reservation or verification step, so old slugs remain claimable by anyone and can be used to impersonate the previous owner.

> Source: https://medium.com/@thelinuxboy/bugging-out-my-experience-of-earning-300-for-reporting-an-unexpected-bug-ec9f9b0054bc

---

## Broken link hijacking via the footer Twitter icon - abandoned handle re-registered for impersonation ($350)

**Target:** XYZ.io (undisclosed company site)

**Severity/Bounty:** $350

1. Visit the target site and scroll to the footer; inventory EVERY outbound link (social icons, partner links, docs).
2. Click the Twitter/X icon - it points at a handle that has been renamed/abandoned (the account no longer exists at that handle).
3. Register (or demonstrate registrability of) the abandoned handle - the company's footer now sends its users to an attacker-controlled profile.
4. Impact: phishing/impersonation under the company's own branding - users clicking the official site's icon land on the attacker; reputational damage and indirect financial loss.
5. Awarded $350.
6. Technique: crawl the footer/privacy/terms pages of every target for outbound links to dead or renamed third-party accounts (Twitter, GitHub orgs, Medium, Discord invites) - abandoned-handle takeover is a paid class in many programs.

Root cause: The site's footer links to a third-party social handle that the company no longer controls, allowing an attacker to claim the handle and impersonate the business to its visitors.

> Source: https://medium.com/@chouhanhimanshu532/broken-link-hijacking-a-hidden-threat-350-bounty-bb5978177b1d

---

## Unclaimed referral domain - the platform's own referral links distribute an unregistered lookalike domain

**Target:** Bugcrowd program (referral-link feature on a lookalike domain)

**Severity/Bounty:** P3, $750

1. Walk the platform's features looking for OFF-DOMAIN links: the referral-share feature generates referral URLs on a different, similar-sounding domain (not a subdomain of the main site).
2. Visit the referral URL - it resolves to a PARKED domain page (registrar/third-party placeholder).
3. Confirm availability: check the domain on a registrar (namecheap.com) - it is available for purchase, i.e. the company never owned/registered it (or let it lapse) while its own referral feature actively distributes links to it.
4. Prove distribution impact: the platform's Twitter/Facebook share buttons post the referral URL with company-branded text ("Come join our companyXyz") - search Twitter for the URL and screenshot the hundreds of users who have already posted it.
5. Report with the impact scenario: an attacker claims the domain and serves malicious content impersonating the company (fake subscription/payment page); already-posted referral links cannot be recalled - the company can only change NEWLY generated URLs.
6. Technique: (1) enumerate every link the platform itself GENERATES and DISTRIBUTES (referral URLs, share buttons, email footers, badges) and check the domains are actually registered and owned - lookalike referral domains are sometimes left unclaimed; (2) a parked page plus a registrar availability check is the proof; (3) when you cannot buy the domain to demo, prove distribution (social posts, archived links) as impact evidence; (4) frame as full-domain hijacking (P3-class), the parent of subdomain takeover.

Root cause: The referral feature generated and distributed links on a lookalike domain that was never registered by the company, so anyone could claim the domain at a registrar and serve impersonating content to every user following the distributed referral links.

> Source: https://1-day.medium.com/750-domain-hijacking-vulnerability-f6e4b4445711

---

## Deleted GCS bucket names are re-claimable - reclaim a forgotten binary-distribution bucket referenced by thousands of install scripts

**Target:** kubernetes-helm.storage.googleapis.com (former Helm binary distribution bucket; multiple H1 bounties across affected companies; author still owns the bucket)

**Severity/Bounty:** control of a URL embedded in 100s of OSS install scripts (curl | bash), Dockerfiles, CI/CD guides - fake-binary supply chain; multiple bounties

1. Scan GitHub repos for broken URLs (the standard BLH lane) and triage the 404s by WHAT the URL was: this one, https://kubernetes-helm.storage.googleapis.com, was the former Helm binary distribution source.
2. Recognize the claimable-resource shape: GCS bucket names live in a GLOBAL namespace - a deleted bucket's name can be re-registered by anyone in their own GCP project. Check the bucket URL (404 on the storage API) then simply create a bucket with that exact name.
3. Verify control: host a harmless takeover.html in the reclaimed bucket and confirm it serves at the old URL.
4. Measure the blast radius with GitHub-wide search: hundreds of open-source projects still reference the exact bucket URL in shell scripts (curl | bash installers), Dockerfiles, CI/CD setup guides, and blog tutorials - plus dozens of bounty-eligible companies using or forking those projects.
5. Report to the affected companies (not the CDN): frame the impact as SUPPLY CHAIN, not a broken link - a binary distribution source inside install paths means a malicious claimant serves fake Helm binaries and injects code into every CI that runs the old scripts. Some paid high/critical; several silently patched but forked references remain.
6. Technique: (1) extend BLH scanning beyond domains to CLOUD-STORAGE URLs - storage.googleapis.com/<name>, s3.amazonaws.com/<name> - because a 404 there can mean a DELETED, re-claimable global name rather than a dead link; (2) prioritize URLs that appear in EXECUTED contexts (install scripts, Dockerfiles, CI YAML) over documentation links - execution context converts a link takeover into code execution; (3) one reclaimed resource maps to MANY programs: report per affected company whose repos/scripts reference it, with the GitHub search results as the exposure proof; (4) keep the reclaimed bucket after reporting - residual traffic from old CI setups and archived guides demonstrates ongoing impact for follow-ups.

Root cause: The Helm project deleted its GCS distribution bucket without cleaning up references, and GCS's global bucket namespace allowed any party to re-register the exact name, putting a supply-chain-scale URL under attacker control while thousands of install scripts and Dockerfiles still pointed at it.

> Source: https://infosecwriteups.com/how-i-took-over-a-forgotten-google-storage-bucket-used-to-distribute-helm-binaries-374ae959179f
