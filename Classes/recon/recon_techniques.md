# Web Recon — Techniques

11 step-by-step write-ups.

## Assets discoveries

**Target:** N/A (reference: HACKTRICKS)

> So you were said that everything belonging to some company is inside the scope, and you want to figure out what this company actually owns.

The goal of this phase is to obtain all the **companies owned by the main company** and then all the **assets** of these companies. To do so, we are going to:

1. Find the acquisitions of the main company, this will give us the companies inside the scope.
2. Find the ASN (if any) of each company, this will give us the IP ranges owned by each company
3. Use reverse whois lookups to search for other entries (organisation names, domains...) related to the first one (this can be done recursively)
4. Use other techniques like shodan `org`and `ssl`filters to search for other assets (the `ssl` trick can be done recursively).
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Recapitulation

**Target:** N/A (reference: HACKTRICKS)

> Congratulations! At this point you have already perform **all the basic enumeration**. Yes, it's basic because a lot more enumeration can be done (will see more tricks later).

So you have already:

1. Found all the **companies** inside the scope
2. Found all the **assets** belonging to the companies (and perform some vuln scan if in scope)
3. Found all the **domains** belonging to the companies
4. Found all the **subdomains** of the domains (any subdomain takeover?)
5. Found all the **IPs** (from and **not from CDNs**) inside the scope.
6. Found all the **web servers** and took a **screenshot** of them (anything weird worth a deeper look?)
7. Found all the **potential public cloud assets** belonging to the company.
8. **Emails**, **credentials leaks**, and **secret leaks** that could give you a **big win very easily**.
9. **Pentesting all the webs you found**
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Practical methodology

**Target:** N/A (reference: HACKTRICKS)

1. **Start with the indexed platforms** to quickly identify repos, owners, paths, and code families.
2. **Pivot into high-signal locations** instead of searching only for generic `password`/`secret` strings.
3. **Search for attack surface, not only credentials**:
   - CI/CD workflows, reusable workflows, composite actions, and deployment scripts
   - Dev Containers / Codespaces bootstrap files and custom features
   - Terraform/Helm/Kubernetes manifests
   - SSO/OIDC/SAML integrations
   - Internal URLs, staging hosts, admin panels, message brokers, and callback endpoints
   - Dangerous code paths (`exec`, template rendering, SSRF fetchers, deserializers, ZIP extraction, YAML loaders, etc.)
4. **Clone and search locally** when you need non-default branches, full history, better regex support, or bulk automation.
5. **Escalate to dedicated scanners** when the goal is secrets triage or verification (for example, see the dedicated page below).
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Mass local search when indexed search is not enough

**Target:** N/A (reference: HACKTRICKS)

1. Search **non-default branches** or **tags**
2. Search **git history**
3. Run **PCRE2/multiline** queries more aggressively
4. Batch triage many repositories without UI limits
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Internet-Scanner Dorking to an Exposed Admin Panel

**Target:** large company (example dork: `Domain: .uber.`)

1. Use an internet-scanning engine (Netlas) with a domain dork (`Domain: .uber.`) to enumerate subdomains across TLDs.
2. Filter results for admin/login/panel titles and non-standard ports.
3. Fetch the candidates and fingerprint the administrative panel.
4. Test the panel for default/weak credentials or auth bypass (the report's exploitation chain).
Root cause: An administrative panel was internet-exposed on a non-obvious host/port that standard recon missed, leaving it reachable without the intended network restrictions.

> Source: https://ro0od.medium.com/smart-recon-to-pwn-the-panel-a23b0b9466bb

---

## A single spreadsheet dork surfaced government spreadsheets full of biometric and financial PII

**Target:** Indian government domains (*.gov.in) - NCIIPC programme

**Severity/Bounty:** High (mass PII disclosure, acknowledged by NCIIPC)

1. Hunt for spreadsheets on the in-scope government domains with one dork: `site:*.gov.in ext:xlsx`.
2. The results are publicly reachable Excel files - no auth, no index needed, and the domains are in scope.
3. Open them: they contain names, ages, the father's name, contact numbers, addresses, biometric data, family details and financial information - a full identity profile per record.
4. Some files also reference the platform they were exported from, and that host turned out to carry further vulnerabilities of its own (report those separately, scoped correctly).
5. Report to the NCIIPC responsible-disclosure programme; they acknowledged it and it was fixed the next day.
6. Takeaway: `ext:` dorks are cheap, high-yield PII hunting on any domain where spreadsheets live in a public bucket - always fetch the file and check the columns before judging the impact.
Root cause: Publicly reachable spreadsheet exports on government domains contained identity, biometric and financial PII, and nothing in the storage layer prevented anonymous download.

> Source: https://medium.com/@rudrakshaagadekar2003/discovering-pii-with-google-dorking-my-journey-of-finding-vulnerabilities-in-government-website-74a045c776ed

---

## A 404 subdomain hid static pages with the company's AWS keys

**Target:** Wildcard programme (*.target.tld)

**Severity/Bounty:** High (cloud credentials exposed)

1. During subdomain enumeration a host answered `404 Not Found` at the root - the kind of host most hunters skip, because it looks empty. It is not empty.
2. Run content discovery on it anyway (`dirsearch` with your own wordlist) - a 404 at the root says nothing about the paths below it, and the result was a handful of static pages.
3. Open the static pages and read their source: one of them (a JS or a config file) contained an AWS access key id and the secret access key.
4. Validate the pair before you report it - `enumerate-iam` shows the permissions attached to the key, and a `aws sts get-caller-identity` / `aws s3 ls` confirms that it works. A key that is in a public file but revoked is a note, not a finding; a key with `s3:*` on the production bucket is a report.
5. Report the pair with the exact file and URL it came from, and state the permissions you could demonstrate - not more.
6. The habit to keep: "404 at the root" is a filter, not a verdict. Run the content discovery anyway, and read the source of every static file you find - keys, internal hostnames and debug endpoints hide in them.
Root cause: Static files served from a bare 404 subdomain contained AWS credentials in clear text, giving access to the organisation's cloud storage.

> Source: https://medium.com/@mares.viktor/always-test-404-not-found-in-bug-bounties-2be47801b4c0

---

## Mass recon + custom nuclei scoping finds exposed database credentials (GCash VDP)

**Target:** gcash.com (VDP -> private YesWeHack invite)

**Severity/Bounty:** -> (acknowledged, private program invite)

1. Gather subdomains with multiple methods: subfinder -d gcash.com (passive+active), assetfinder --subs-only (CT logs), echo gcash.com | alterx -enrich | dnsx (dynamic permutations), alterx -pp 'word=subdomains-top1million-50000.txt' | dnsx (wordlist permutations), asnmap -d gcash.com | dnsx -silent -resp-only -ptr (ASN mapping), and vhost brute: cat subdomains-top1million-50000.txt | ffuf -u http://gcash.com/ -H 'Host: FUZZ.gcash.com' -ac.
2. Pipe the live set through httpx for scoping (~/recon/targets/gcash.com/subdomains/httpx.txt).
3. Run nuclei with a CUSTOM config (~/nuclei-templates/config/custom.yml) built for recon scoping: detect secret keys, tokens and credentials in configurations and compiled assets (JavaScript), TCP checks (docker misconfig) plus targeted fuzzing - also usable for wappalyzer-style tech detection.
4. The custom scoping surfaces exposed database credentials due to misconfiguration.
5. Validate before reporting: an open port alone is not exploitability (e.g. DB port bound only inside the docker network is NOT exploitable from outside - test it).
6. Multiple findings reported -> acknowledged and invited to the private YesWeHack program.

Root cause: Sensitive credentials sit in misconfigured, internet-reachable assets; a custom nuclei scoping config over the full live subdomain set finds them at scale.

> Source: https://ph-hitachi.medium.com/how-i-find-database-credentials-via-mass-recon-recon-scoping-on-gcash-f43a0dae3ec1

---

## CNAME values as internal-infrastructure leads - probe the takeover-dead targets for unprotected internal hosts

**Target:** Tesla (bottle.tesla.com -> prod-1-us-E23.vol.tesla.com)

**Severity/Bounty:** critical (exposed docker-compose.yml on an internal prod host; successfully reported)

1. While running subdomain-takeover automation: take a subdomain list, resolve CNAME records, and split them into potentially-takeover-vulnerable (trafficmanager.net, fastly.com style targets) vs not vulnerable (Cloudflare CNAMEs etc.) - the NOT-vulnerable pile is normally discarded.
2. The pivot: a live subdomain's CNAME VALUE is often an internal production hostname (bottle.tesla.com -> prod-1-us-E23.vol.tesla.com) - the CNAME record itself leaks internal naming, and that internal host may be EXTERNALLY REACHABLE.
3. Probe the CNAME targets directly: cat cnames.txt | httpx -sc -ip -server -title -wc. The takeover hunt looks for 404s (dead resources), but read the 200s too: an internal/deprecated endpoint answering 200 has often kept none of the edge protection its public siblings have.
4. Fuzz the 200-answering internal host (ffuf with recursion, status-code filtering, browser-like UA and Accept headers): /docker-compose.yml was live on the internal Tesla prod host - service topology, images and environment variables - critical information disclosure.
5. Technique: (1) never discard the non-takeover CNAME pile - the CNAME value is free internal-hostname intelligence; (2) run httpx over the CNAME VALUES as their own host list - a 200 from an internal-looking name means the "internal" host is publicly served; (3) fuzz such hosts for config files (docker-compose.yml, .env, *.json) - internal endpoints frequently skip the WAF/edge protections applied to public hostnames; (4) the lane is cheap: CNAME enum + one httpx pass + one targeted fuzz pass.

Root cause: Internal production hostnames were exposed through the public CNAME records of live subdomains, and the internal host (prod-1-us-E23.vol.tesla.com) was externally reachable without edge protection, serving a docker-compose.yml file that disclosed the service topology and configuration.

> Source: https://offsec01.medium.com/critical-information-disclosure-vulnerability-via-cname-automated-scan-be0f6597ac5e

---

## Out-of-scope endpoint paths as a fuzzing wordlist for in-scope domains

**Target:** bug bounty program (in-scope domain serving OOS-origin .zip archives of internal documents)

**Severity/Bounty:** exposed internal documents (configs, internal endpoints, emails, files dating back to 2001)

1. Collect the program's OUT-OF-SCOPE root domains alongside the in-scope ones; harvest their endpoint paths (archived URLs, leaked-path lists from GitHub, sensitive-path wordlists).
2. Rationale: endpoints that belong to out-of-scope infrastructure frequently also exist on in-scope domains (shared codebases, mirrors, forgotten copies) - the OOS paths are a high-signal custom dictionary.
3. Build a combined wordlist (OOS endpoint paths + GitHub leaked/sensitive path lists) and fuzz the IN-SCOPE domains with it - rotate lists when a target yields nothing for months.
4. Triage massive/anomalous responses: .zip archives surfaced on the in-scope domain (the same archive names that were out-of-scope on other hosts).
5. Contents: internal testing documents, device updates, deals with other companies, configurations, architecture files, confidential documents, numbers/emails/internal endpoints, dating back to 2001.
6. Technique: (1) treat out-of-scope domains as DICTIONARY SOURCES, never as targets - their paths fuzzed against in-scope hosts stay inside scope; (2) merge them with GitHub leaked-path lists for sensitive-file hunting; (3) when a fuzzing campaign stalls for months, changing the wordlist (not the target) is what produced this find.

Root cause: Internal document archives (.zip) were stored on an in-scope web server (copied from out-of-scope infrastructure) and reachable by direct path request, exposing years of confidential internal documents without authentication.

> Source: https://medium.com/@nagashygaballah/hacking-scope-exposure-for-tons-of-secret-documents-5ba5c3906600

---

## Query stealer-log / breach datasets for the target's INFRASTRUCTURE IPs - leaked SSH creds from old infections still grant root

**Target:** hosting provider running Pterodactyl game-server panel (responsible disclosure; no exploit needed at any step)

**Severity/Bounty:** root on a backend node; /var/lib/pterodactyl yielded per-app .env files, internal API tokens, hundreds of Discord bot tokens, cross-node SSH keys, and a full platform SQL dump

1. Recon the infra pattern: subdomain enumeration surfaced node1.target.com, node2.target.com, node3.target.com - each on its own IP. Recognize naming patterns as internal-node maps and collect the FULL IP list, not just the hostnames.
2. Pivot to breach data keyed on IPs (not emails/domains): run every node IP through a breach/stealer-log search engine (intelx.io). One node IP matched an old stealer-log archive containing an ssh.txt with multiple username+password combos from an infected admin machine.
3. Test the leaked combos one by one against SSH on the matched node (ssh root@nodeX.target.com) - within the disclosed authorization scope. The last combo granted root; the credentials were never rotated after the original infection.
4. Enumerate post-exploitation read-only: /var/lib/pterodactyl (Pterodactyl's data directory) held per-hosted-app .env files, internal API tokens, Discord bot tokens by the hundreds, SSH keys reaching the other nodes, and a SQL dump of the platform database.
5. Confirm lateral potential without exercising it: the cross-node SSH keys plus no MFA/no IP restrictions on root logins meant every node was reachable from the first.
6. Technique: (1) stealer logs and breach datasets are usually queried for victim EMAILS - indexing them by the target's INFRASTRUCTURE IPs catches creds machines (not people) leaked: SSH combos, panel logins, FTP; (2) the subdomain nodeN pattern is the map: pattern-derived IP lists are exactly what admins reuse credentials across; (3) credentials in old stealer logs are rarely rotated - age of the log is not evidence the cred is dead; (4) reporting lane: this is infrastructure compromise evidence, not a web bug - document read-only, screenshot without tampering, and disclose directly to the provider; (5) Pterodactyl hosting stacks concentrate secrets in /var/lib/pterodactyl - one root shell equals the whole fleet's tokens and DB.

Root cause: An administrator device had been infected by infostealer malware months earlier, the harvested SSH credentials were never rotated or revoked, and root SSH on the backend nodes had neither MFA nor IP restrictions - so stale breach-data credentials granted full infrastructure access with no vulnerability to patch.

> Source: https://kkonann.medium.com/i-got-root-access-to-a-hosting-provider-without-a-single-exploit-c6af4185dc54
