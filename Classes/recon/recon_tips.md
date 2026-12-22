# Web Recon — Tips

128 tips, payloads and methodology notes.

## **ASNs**

An autonomous system number (**ASN**) is a **unique number** assigned to an **autonomous system** (AS) by the **Internet Assigned Numbers Authority (IANA)**.\ An **AS** consists of **blocks** of **IP addresses** which have a distinctly defined policy for accessing external networks and are administered by a single organisation but may be made up of several operators. It's interesting to find if the **company have assigned any ASN** to find its **IP ranges.** It will be interested to perform a **vulnerability test** against all the **hosts** inside the **scope** and **look for domains** inside these IPs.\ You can **search** by company **name**, by **IP** or by **domain** in [**https://bgp.he.net/**](https://bgp.he.net)**,** [**https://bgpview.io/**](https://bgpview.io/) **or** [**https://ipinfo.io/**](https://ipinfo.io/).\ **Depending on the region of the company this links could be useful to gather more data:** [**AFRINIC**](https://www.afrinic.net) **(Africa),** [**Arin**](https://www.arin.net/about/welcome/region/)**(North America),** [**APNIC**](https://www.apnic.net) **(Asia),** [**LACNIC**](https://www.lacnic.net) **(Latin America),** [**RIPE NCC**](https://www.ripe.net) …

> Source: HackTricks

---

## **Acquisitions**

First of all, we need to know which **other companies are owned by the main company**.\ One option is to visit [https://www.crunchbase.com/](https://www.crunchbase.com), **search** for the **main company**, and **click** on "**acquisitions**". There you will see other companies acquired by the main one.\ Other option is to visit the **Wikipedia** page of the main company and search for **acquisitions**.\ For public companies, check **SEC/EDGAR filings**, **investor relations** pages, or local corporate registries (e.g., **Companies House** in the UK).\ For global corporate trees and subsidiaries, try **OpenCorporates** ([https://opencorporates.com/](https://opencorporates.com/)) and the **GLEIF LEI** database ([https://www.gleif.org/](https://www.gleif.org/)). > Ok, at this point you should know all the companies inside the scope. Lets figure out how to find their assets.

> Source: HackTricks

---

## **Looking for vulnerabilities**

At this point we know **all the assets inside the scope**, so if you are allowed you could launch some **vulnerability scanner** (Nessus, OpenVAS, [**Nuclei**](https://github.com/projectdiscovery/nuclei)) over all the hosts.\ Also, you could launch some [**port scans**](../pentesting-network/index.html#discovering-hosts-from-the-outside) **or use services like** Shodan, Censys, or ZoomEye **to find** open ports **and depending on what you find you should** take a look in this book to how to pentest several possible services running.\ **Also, It could be worth it to mention that you can also prepare some** default username **and** passwords **lists and try to** bruteforce services with [https://github.com/x90skysn3k/brutespray](https://github.com/x90skysn3k/brutespray).

> Source: HackTricks

---

## Domains

> We know all the companies inside the scope and their assets, it's time to find the domains inside the scope. _Please, note that in the following purposed techniques you can also find subdomains and that information shouldn't be underrated._ First of all you should look for the **main domain**(s) of each company. For example, for _Tesla Inc._ is going to be _tesla.com_.

> Source: HackTricks

---

## **Copyright / Uniq string**

Search inside the web pages **strings that could be shared across different webs in the same organisation**. The **copyright string** could be a good example. Then search for that string in **google**, in other **browsers** or even in **shodan**: `shodan search http.html:"Copyright string"`

> Source: HackTricks

---

## **Favicon**

Did you know that we can find related domains and subdomains to our target by looking for the same favicon icon hash? This is exactly what [favihash.py](https://github.com/m4ll0k/Bug-Bounty-Toolz/blob/master/favihash.py) tool made by [@m4ll0k2](https://twitter.com/m4ll0k2) does. Here’s how to use it:

```bash
cat my_targets.txt | xargs -I %% bash -c 'echo "http://%%/favicon.ico"' > targets.txt python3 favihash.py -f https://target/favicon.ico -t targets.txt -s
```

Simply said, favihash will allow us to discover domains that have the same favicon icon hash as our target. Use a known favicon hash as a Shodan or FOFA pivot to find other exposed instances of the same technology.

```bash
shodan search org:"Target" http.favicon.hash:116323821 --fields ip_str,port --separator " " | awk '{print $1":"$2}' # FOFA icon_hash="116323821"
```

This is how you can **calculate the favicon hash** of a web (MMH3 over the **base64-encoded** favicon bytes):

```python
import mmh3 import requests import codecs def fav_hash(url): response = requests.get(url, timeout=10) favicon = codecs.encode(response.content, "base64") fhash = mmh3.hash(favicon) print(f"{url} : {fhash}") return fhash
```

You can also …

> Source: HackTricks

---

## **Looking for vulnerabilities**

Check for some [domain takeover](../../pentesting-web/domain-subdomain-takeover.md#domain-takeover). Maybe some company is **using some a domain** but they **lost the ownership**. Just register it (if cheap enough) and let know the company. If you find any **domain with an IP different** from the ones you already found in the assets discovery, you should perform a **basic vulnerability scan** (using Nessus or OpenVAS) and some [**port scan**](../pentesting-network/index.html#discovering-hosts-from-the-outside) with **nmap/masscan/shodan**. Depending on which services are running you can find in **this book some tricks to "attack" them**.\ _Note that sometimes the domain is hosted inside an IP that is not controlled by the client, so it's not in the scope, be careful._

> Source: HackTricks

---

## **Passive Takeover**

An abandoned A record can become reachable when a cloud provider reassigns an IP. The referenced research demonstrates an opportunistic workflow that provisions an instance and correlates its address with passive DNS data; test takeover scenarios only within the authorized scope.

> Source: HackTricks

---

## **Reverse DNS**

As you have found all the IP ranges of the domains you could try to perform **reverse dns lookups** on those **IPs to find more domains inside the scope**. Try to use some dns server of the victim or some well-known dns server (1.1.1.1, 8.8.8.8)

```bash
dnsrecon -r <DNS Range> -n <IP_DNS> #DNS reverse of all of the addresses dnsrecon -d facebook.com -r 157.240.221.35/24 #Using facebooks dns dnsrecon -r 157.240.221.35/24 -n 1.1.1.1 #Using cloudflares dns dnsrecon -r 157.240.221.35/24 -n 8.8.8.8 #Using google dns
```

For this to work, the administrator has to enable manually the PTR.\ You can also use a online tool for this info: [http://ptrarchive.com/](http://ptrarchive.com).\ For large ranges, tools like [**massdns**](https://github.com/blechschmidt/massdns) and [**dnsx**](https://github.com/projectdiscovery/dnsx) are useful to automate reverse lookups and enrichment.

> Source: HackTricks

---

## **Looking for vulnerabilities**

Emails will come handy later to **brute-force web logins and auth services** (such as SSH). Also, they are needed for **phishings**. Moreover, these APIs will give you even more **info about the person** behind the email, which is useful for the phishing campaign.

> Source: HackTricks

---

## IPs

In the initial steps you might have **found some IP ranges, domains and subdomains**.\ It’s time to **recollect all the IPs from those ranges** and for the **domains/subdomains (DNS queries).** Using services from the following **free apis** you can also find **previous IPs used by domains and subdomains**. These IPs might still be owned by the client (and might allow you to find [**CloudFlare bypasses**](../../network-services-pentesting/pentesting-web/uncovering-cloudflare.md)) - [**https://securitytrails.com/**](https://securitytrails.com/) You can also check for domains pointing a specific IP address using the tool [**hakip2host**](https://github.com/hakluke/hakip2host)

> Source: HackTricks

---

## **Looking for vulnerabilities**

**Port scan all the IPs that doesn’t belong to CDNs** (as you highly probably won’t find anything interested in there). In the running services discovered you might be **able to find vulnerabilities**. **Find a** [**guide**](../pentesting-network/index.html) **about how to scan hosts.**

> Source: HackTricks

---

## **Looking for vulnerabilities**

If you find things such as **open buckets or cloud functions exposed** you should **access them** and try to see what they offer you and if you can abuse them.

> Source: HackTricks

---

## Secrets Leaks

Credential leaks are related to hacks of companies where **sensitive information was leaked and sold**. However, companies might be affected for **other leaks** whose info isn't in those databases:

> Source: HackTricks

---

## **Looking for vulnerabilities**

If you find **valid leaked** credentials or API tokens, this is a very easy win.

> Source: HackTricks

---

## Github Leaks

Credentials and APIs might be leaked in the **public repositories** of the **company** or of the **users** working by that github company.\ You can use the **tool** [**Leakos**](https://github.com/carlospolop/Leakos) to **download** all the **public repos** of an **organization** and of its **developers** and run [**gitleaks**](https://github.com/zricethezav/gitleaks) over them automatically. **Leakos** can also be used to run **gitleaks** agains all the **text** provided **URLs passed** to it as sometimes **web pages also contains secrets**.

> Source: HackTricks

---

## Google Dorks

Old but gold google dorks are always useful to find **exposed information that shouldn't be there**. The only problem is that the [**google-hacking-database**](https://www.exploit-db.com/google-hacking-database) contains several **thousands** of possible queries that you cannot run manually. So, you can get your favourite 10 ones or you could use a **tool such as** [**Gorks**](https://github.com/carlospolop/Gorks) **to run them all**. _Note that the tools that expect to run all the database using the regular Google browser will never end as google will block you very very soon._

> Source: HackTricks

---

## Pastes Leaks

Sometimes attackers or just workers will **publish company content in a paste site**. This might or might not contain **sensitive information**, but it's very interesting to search for it.\ You can use the tool [**Pastos**](https://github.com/carlospolop/Pastos) to search in more that 80 paste sites at the same time.

> Source: HackTricks

---

## Subdomains

> We know all the companies inside the scope, all the assets of each company and all the domains related to the companies. It's time to find all the possible subdomains of each found domain. > [!TIP] > Note that some of the tools and techniques to find domains can also help to find subdomains

> Source: HackTricks

---

## **Buckets Brute Force**

While looking for **subdomains** keep an eye to see if it is **pointing** to any type of **bucket**, and in that case [**check the permissions**](../../network-services-pentesting/pentesting-web/buckets/index.html)**.**\ Also, as at this point you will know all the domains inside the scope, try to [**brute force possible bucket names and check the permissions**](../../network-services-pentesting/pentesting-web/buckets/index.html).

> Source: HackTricks

---

## **CORS Brute Force**

Sometimes you will find pages that only return the header _**Access-Control-Allow-Origin**_ when a valid domain/subdomain is set in the _**Origin**_ header. In these scenarios, you can abuse this behaviour to **discover** new **subdomains**.

```bash
ffuf -w subdomains-top1million-5000.txt -u http://10.10.10.208 -H 'Origin: http://FUZZ.crossfit.htb' -mr "Access-Control-Allow-Origin" -ignore-body
```

> Source: HackTricks

---

## **DNS**

Let's try to get **subdomains** from the **DNS** records. We should also try for **Zone Transfer** (If vulnerable, you should report it).

```bash
dnsrecon -a -d tesla.com
```

> Source: HackTricks

---

## **Looking for vulnerabilities**

Check for possible [**subdomain takeovers**](../../pentesting-web/domain-subdomain-takeover.md#subdomain-takeover).\ If the **subdomain** is pointing to some **S3 bucket**, [**check the permissions**](../../network-services-pentesting/pentesting-web/buckets/index.html). If you find any **subdomain with an IP different** from the ones you already found in the assets discovery, you should perform a **basic vulnerability scan** (using Nessus or OpenVAS) and some [**port scan**](../pentesting-network/index.html#discovering-hosts-from-the-outside) with **nmap/masscan/shodan**. Depending on which services are running you can find in **this book some tricks to "attack" them**.\ _Note that sometimes the subdomain is hosted inside an IP that is not controlled by the client, so it's not in the scope, be careful._

> Source: HackTricks

---

## **Subdomain Discovery Workflow**

Trickest workflow examples combine OSINT, DNS brute force, and permutation stages for repeatable subdomain enumeration.

> Source: HackTricks

---

## OSINT

You can find some **VHosts in IPs using** [**HostHunter**](https://github.com/SpiderLabs/HostHunter) **or other APIs**. **Brute Force** If you suspect that some subdomain can be hidden in a web server you could try to brute force it: For name-based vhosts, fuzz the `Host` header and use ffuf's auto-calibration to filter the default response.

```bash
ffuf -u http://10.10.10.10 -H "Host: FUZZ.example.com" \ -w /opt/SecLists/Discovery/DNS/subdomains-top1million-20000.txt -ac
```

```bash
ffuf -c -w /path/to/wordlist -u http://victim.com -H "Host: FUZZ.victim.com" gobuster vhost -u https://mysite.com -t 50 -w subdomains.txt wfuzz -c -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-20000.txt --hc 400,404,403 -H "Host: FUZZ.example.com" -u http://example.com -t 100 #From https://github.com/allyshka/vhostbrute vhostbrute.py --url="example.com" --remoteip="10.1.1.15" --base="www.example.com" --vhosts="vhosts_full.list" #https://github.com/codingo/VHostScan VHostScan -t example.com
```

> [!TIP] > With this technique you may even be able to access internal/hidden endpoints.

> Source: HackTricks

---

## Smart permutations generation

- [**regulator**](https://github.com/cramppet/regulator): Learns regex-like patterns from discovered subdomains and generates candidate names to resolve.

```bash
python3 main.py adobe.com adobe adobe.rules make_brute_list.sh adobe.rules adobe.brute puredns resolve adobe.brute --write adobe.valid
```

- [**subzuf**](https://github.com/elceef/subzuf)**:** _subzuf_ is a subdomain brute-force fuzzer coupled with an immensly simple but effective DNS reponse-guided algorithm. It utilizes a provided set of input data, like a tailored wordlist or historical DNS/TLS records, to accurately synthesize more corresponding domain names and expand them even further in a loop based on information gathered during DNS scan.

```
echo www | subzuf facebook.com
```

> Source: HackTricks

---

## Web servers hunting

> We have found all the companies and their assets and we know IP ranges, domains and subdomains inside the scope. It's time to search for web servers. In the previous steps you have probably already performed some **recon of the IPs and domains discovered**, so you may have **already found all the possible web servers**. However, if you haven't we are now going to see some **fast tricks to search for web servers** inside the scope. Please, note that this will be **oriented for web apps discovery**, so you should **perform the vulnerability** and **port scanning** also (**if allowed** by the scope). A **fast method** to discover **ports open** related to **web** servers using [**masscan** can be found here](../pentesting-network/index.html#http-port-discovery).\ Another friendly tool to look for web servers is [**httprobe**](https://github.com/tomnomnom/httprobe)**,** [**fprobe**](https://github.com/theblackturtle/fprobe) and [**httpx**](https://github.com/projectdiscovery/httpx). You just pass a list of domains and it will try to connect to port 80 (http) and 443 (https). Additionally, you can indicate to try other ports: ```bash cat /tmp/domains.txt | httprobe #Test all domains …
```

> Source: HackTricks

---

## [**Pentesting Web Methodology**](../../network-services-pentesting/pentesting-web/index.html)

The **majority of the vulnerabilities** found by bug hunters resides inside **web applications**, so at this point I would like to talk about a **web application testing methodology**, and you can [**find this information here**](../../network-services-pentesting/pentesting-web/index.html). I also want to do a special mention to the section [**Web Automated Scanners open source tools**](../../network-services-pentesting/pentesting-web/index.html#automatic-scanners), as, if you shouldn't expect them to find you very sensitive vulnerabilities, they come handy to implement them on **workflows to have some initial web information.**

> Source: HackTricks

---

## **Dorks**

```bash ".mlab.com password" "access_key" "access_token" "amazonaws" "api.googlemaps AIza" "api_key" "api_secret" "apidocs" "apikey" "apiSecret" "app_key" "app_secret" "appkey" "appkeysecret" "application_key" "appsecret" "appspot" "auth" "auth_token" "authorizationToken" "aws_access" "aws_access_key_id" "aws_key" "aws_secret" "aws_token" "AWSSecretKey" "bashrc password" "bucket_password" "client_secret" "cloudfront" "codecov_token" "config" "conn.login" "connectionstring" "consumer_key" "credentials" "database_password" "db_password" "db_username" "dbpasswd" "dbpassword" "dbuser" "dot-files" "dotfiles" "encryption_key" "fabricApiSecret" "fb_secret" "firebase" "ftp" "gh_token" "github_key" "github_token" "gitlab" "gmail_password" "gmail_username" "herokuapp" "internal" "irc_pass" "JEKYLL_GITHUB_TOKEN" "key" "keyPassword" "ldap_password" "ldap_username" "login" "mailchimp" "mailgun" "master_key" "mydotfiles" "mysql" "node_env" "npmrc _auth" "oauth_token" "pass" "passwd" "password" "passwords" "pem private" "preprod" "private_key" "prod" "pwd" "pwds" "rds.amazonaws.com password" "redis_password" "root_password" "secret" "secret.password" "secret_access_key" "secret_key" …
```

> Source: HackTricks

---

## Programmatic org-wide scanning

- TruffleHog (GitHub source).

```bash
export GITHUB_TOKEN=<token> trufflehog github --org Target --results=verified \ --include-wikis --issue-comments --pr-comments --gist-comments
```

- Gitleaks over all org repos (clone shallow and scan with `gitleaks dir`).

```bash
gh repo list Target --limit 1000 --json nameWithOwner,url \ | jq -r '.[].url' | while read -r r; do tmp=$(mktemp -d); git clone --depth 1 "$r" "$tmp" && \ gitleaks dir -v "$tmp" || true; rm -rf "$tmp"; done
```

- Nosey Parker over a mono checkout (for existing installations).

```bash
# after cloning many repos beneath ./org noseyparker scan --datastore np.db org/ && noseyparker report --datastore np.db
```

- ggshield quick scans.

```bash
# current working tree ggshield secret scan path -r . # full git history of a repo ggshield secret scan repo <path-or-url>
```

> Tip: For git history, prefer scanners that parse `git log -p --all` to catch removed secrets.

> Source: HackTricks

---

## Wide Source Code Search

The goal of this page is to enumerate **platforms that allow you to search code** (literal, regex, symbol-aware, or path-scoped) across **thousands/millions of repos**. This is useful to: - **Search for leaked information** - **Search for vulnerable patterns** - **Map technologies, internal hosts, CI/CD, and infrastructure-as-code** - **Pivot from a company/org name into repos, branches, and high-signal files** - [**Sourcebot**](https://www.sourcebot.dev/): Open-source/self-hosted code search with regex, symbol, and filtered search across repositories. Configure additional branches/tags and query them with `rev:` when branch coverage matters. - [**Sourcegraph**](https://sourcegraph.com/search): Code search with regex, boolean, symbol, repository/file/language, branch/commit, diff, and commit-message queries. Structural search is optional because current documentation describes it as disabled by default and performance-limited. - [**GitHub Code Search**](https://github.com/search): Supports regex, boolean logic, and qualifiers such as `repo:`, `org:`, `user:`, `path:`, `language:`, `symbol:`, `content:` and `is:`. - [**GitLab Exact Code …

> Source: HackTricks

---

## Common blind spots

- **Default-branch-only indexing** is common. Do not assume code search covers all branches/tags/history. - **Large files, vendored code, generated code, or archives** may be skipped or noisy. - **Comments, issues, PRs, gists, and wikis** are often outside the scope of generic code search and may require platform-specific tooling. - **Codespaces / devcontainer configs can be branch-specific**. They may live in several `.devcontainer/<variant>/devcontainer.json` paths, so a clean default branch does not mean the dev environment is clean everywhere. - **Reusable workflows/actions and devcontainer features may live outside the obvious file**. Search `.github/actions/`, `action.yml`, `action.yaml`, `devcontainer-feature.json`, and `install.sh`, not only the top-level workflow file. - **Search syntax differs per platform**. A dork that works in GitHub Code Search might need small changes for GitLab, Sourcegraph, or Sourcebot.

> Source: HackTricks

---

## Platform-specific gotchas

- **GitHub Code Search** is useful for fast recon, but it searches the **default branch** only. If you need feature branches, deleted secrets, or historical code, clone the repo and search it locally. - **GitLab Exact Code Search** has a **default-branch** limitation and only indexes files smaller than 1 MB with fewer than 20,000 trigrams. **Advanced Search** can still cover comments, commits, and wikis. - **Sourcebot** indexes the **default branch** by default, but it can be configured to index additional branches/tags and then searched with `rev:` filters when you control the index. - **Sourcegraph** supports regex, symbol, diff, and commit queries; use structural search only where enabled and account for its documented performance limits. > [!WARNING] > When you look for leaks in a repo and run something like `git log -p` don't forget there might be **other branches with other commits** containing secrets! For dedicated secret hunting, org-wide GitHub dorks, and tooling such as TruffleHog/Gitleaks, check [the GitHub leaked secrets page](github-leaked-secrets.md).

> Source: HackTricks

---

## High-signal query ideas

These are intentionally broad so you can adapt them to GitHub, GitLab, Sourcegraph, or Sourcebot syntax:

```text
org:target path:.github/workflows ("pull_request_target" OR "workflow_run" OR "ACTIONS_STEP_DEBUG") org:target (path:terraform OR path:helm OR language:HCL OR language:YAML) ("role_arn" OR "assume_role" OR "client_secret" OR "access_key") org:target ("BEGIN PRIVATE KEY" OR "ghp_" OR "github_pat_" OR "AIza" OR "xoxb-") org:target (path:.env OR path:values.yaml OR path:application-prod OR path:credentials) org:target path:.github/workflows ("pull_request_target" OR "workflow_run" OR "workflow_call" OR "secrets: inherit" OR "id-token: write" OR "self-hosted") org:target path:.github/workflows ("uses:" AND NOT /@[0-9a-f]{40}/) org:target (path:.devcontainer OR path:devcontainer.json) ("remoteEnv" OR "containerEnv" OR "initializeCommand" OR "postCreateCommand" OR "mounts") org:target ("devcontainer-feature.json" OR "install.sh") ("curl " OR "wget " OR "docker.sock" OR "sudo ") org:target ("internal" OR "corp" OR "staging") ("https://" OR "ssh://") NOT path:test
```

> Source: HackTricks

---

## Newer high-signal files worth prioritizing

- **`.github/workflows/*.yml`**: Review privileged `pull_request_target` and `workflow_run` triggers and third-party `uses:` lines pinned only to tags/branches instead of full commit SHAs. Also search for `workflow_call`, `secrets: inherit`, `id-token: write`, and `runs-on: self-hosted`. - **`.devcontainer/devcontainer.json`**, **`.devcontainer/<variant>/devcontainer.json`**, and **`.devcontainer.json`**: Search for `remoteEnv`, `containerEnv`, `initializeCommand`, `postCreateCommand`, `mounts`, and referenced Dockerfiles/scripts to discover environment values, bootstrap commands, mounts, and related files. - **Dev Container Features** (`devcontainer-feature.json`, `install.sh`): Inspect both files because a Feature's minimum layout includes metadata and an `install.sh` entrypoint script. - **Other CI/control-plane files**: `.gitlab-ci.yml`, `azure-pipelines.yml`, `cloudbuild.yaml`, `Jenkinsfile`, `buildkite*`, `atlantis.yaml`, `terragrunt.hcl`, `helmfile.yaml`, `skaffold.yaml`, `argocd*`.

> Source: HackTricks

---

## Search history, branches, and diffs explicitly

```bash
REPO_DIR=repos/some-repo git -C "$REPO_DIR" fetch --all --tags --prune git -C "$REPO_DIR" for-each-ref --format='%(refname:short)' refs/remotes/origin refs/tags \ | while read -r ref; do git -C "$REPO_DIR" grep -nI -E 'pull_request_target|workflow_call|id-token: write|secrets: inherit|remoteEnv|containerEnv' "$ref" || true done git -C "$REPO_DIR" log --all -p -G 'gh[pousr]_|github_pat_|BEGIN [A-Z ]+PRIVATE KEY|internal.*https?://' -- .
```

This is especially useful when the interesting string only existed in a **release branch**, **tag**, or **deleted commit**. If your Sourcegraph deployment supports it, `type:diff` and `type:commit` searches are an excellent no-clone pivot for the same problem.

> Source: HackTricks

---

## Useful search capabilities

When auditing an org in a bug bounty/red team context, the most useful capabilities are usually: - **Regex** support to search for token formats, URL schemes, dangerous function names, or multiline fragments. - **Path filters** to jump directly into high-value files such as `.github/workflows/`, `terraform/`, `helm/`, `.env`, `values.yaml`, `secrets.*`, `credentials.*`, `Dockerfile`, `Jenkinsfile`, or `nginx.conf`. - **Language filters** to separate app code from IaC and pipelines. - **Symbol-aware search** to enumerate handlers, auth middleware, webhook consumers, dangerous helper functions, or specific classes/methods. - **Boolean operators** to reduce noise: `NOT path:test`, `NOT is:generated`, `NOT is:vendored`, `foo OR bar`. - **Revision/diff search** when available, so you can recover **deleted strings**, follow **security-relevant changes**, or inspect **non-default branches/tags** without cloning everything first.

> Source: HackTricks

---

## recon pipeline: subdomain_enumeration

{"description": "Full subdomain enumeration pipeline using multiple tools, deduped with anew", "tools": ["chaos", "subfinder", "assetfinder", "findomain", "shuffledns", "gobuster", "sublist3r", "otherSUBS"], "commands": ["export PDCP_API_KEY=<KEY> && chaos -dL wildcards | tee -a subs-chaos", "otherSUBS -l wildcards -o subs-others", "subfinder -dL wildcards -o subs-subfinder -all -recursive", "cat wildcards | assetfinder --subs-only | tee -a subs-assetfinder", "findomain -f wildcards | tee -a subs-findomain", "sublist3r_domains wildcards -o subs-sublist3r", "cat wildcards | xargs -I{} -P 10 sh

---

## recon pipeline: alive_subdomains

{"commands": ["sed -i '/^-/d' subdomains", "cat subdomains | httpx | tee -a httpx", "awk '{gsub(/https?:\\/\\//, \"\"); print}' httpx >> httpx-noproto", "cat subdomains | httpx -sc -cl -td -fr -title -vhost -ip -web-server -o httpx-info", "cat subdomains | httpx -mc 200,201 -o httpx2xx", "cat subdomains | httpx -mc 401,403,404 -o httpx4xx", "cat subdomains | httpx -mc 301,302 -o httpx3xx", "cat subdomains | httpx -mc 502,503,500 -o httpx5xx"]}

---

## recon pipeline: port_scanning

{"tools": ["naabu", "masscan", "nmap"], "commands": ["cat httpx-noproto | naabu -p 21,22,23,25,53,67,68,69,80,110,123,135,137,139,143,161,162,179,389,443,445,465,500,587,873,993,995,1194,1433,1812,1813,2049,3000,3128,3306,3389,4500,5000,5060,5061,5432,5672,5900,5985,5986,6379,8000,8008,8080,8081,8443,8888,9000,9080,9200,9300,10000,11211,27017 -o naabu", "masscan 1.2.3.4/24 -p 1-65535 --exclude 255.255.255.255 --rate 100000 --output-format json --output-filename scan-results.json", "cat scan-results.json | sed -e '/^\\[/d' -e '/^\\]/d' -e 's/,$//' | jq -r '[.ip, .ports[0].port] | @tsv' | sed 's

---

## recon pipeline: dns_enumeration

{"commands": ["cat httpx | dnsx -recon | tee -a dnsx && sed -r 's/\\x1B\\[[0-9;]*m//g' dnsx > cleaned_dnsx && grep -oE '\\b([0-9]{1,3}\\.){3}[0-9]{1,3}\\b' cleaned_dnsx | tee -a dnsx-ips", "cat dnsx-ips >> ips.txt && cat ips.txt | anew >> ips && cat ips.txt | cdnstrip -c 50 | tee -a ips"]}

---

## recon pipeline: directory_fuzzing

{"tools": ["ffuf", "dirsearch", "gobuster"], "commands": ["cat httpx | while read -r url; do echo \"Results for $url\" | tee -a ffuf0; ffuf -u \"$url/FUZZ\" -w ~/wordlists/mywordlist.txt -fs 0 -mc 200 -timeout 5 -ac -recursion | uniffuf | tee -a ffuf0; echo \"------\" | tee -a ffuf0; done", "ffuf -u 'https://example.com/FUZZ' -w ~/wordlists/mywordlist.txt -fs 0 -mc 200 -timeout 5 -ac -recursion -e .php,.asp,.aspx,.js,.json,.txt,.bak,.old,.env,.config,.xml,.yaml,.yml"], "extensions": ".7z,.7zip,.accdb,.backup,.bak,.cache,.class,.cfg,.conf,.config,.css,.crt,.csv,.csr,.db,.db3,.dbf,.doc,.docx,.ea

---

## recon pipeline: url_gathering

{"tools": ["gau", "katana", "hakrawler", "waymore", "uro", "otherURLS"], "commands": ["node ~/dom.js httpx2xx", "otherURLS -i wildcards -o urls-others", "cat httpx | gau --blacklist ico,svg,woff,ttf,list,png,jpg,gif >> urls-gau", "katana -list httpx -o urls-katana -jc -dr -d 4 -em 7z,7zip,accdb,backup,bak,cache,class,cfg,conf,config,css,crt,csv,csr,db,db3,dbf,doc,docx,ear,js,env,gitignore,dmg,gz,ini,jar,java,json,key,log,md,md5,mdb,pdf,pem,pl,plist,pptx,p12,rpm,py,properties,rar,exe,secret,dll,sh,sql,sqlcipher,sqlitedb,sqlite3,action,adr,ascx,asmx,axd,bkf,iso,bkp,asc,pub,msi,bok,achee,cfm,cnf,

---

## recon pipeline: js_analysis

{"description": "Extract secrets, IPs, sinks and sources from JS files", "commands": ["while read -r url; do curl -s \"$url\" | grep -oE '(eyJ|YTo|Tzo|PD[89]|aHR0cHM6L|aHR0cDo|rO0)[%a-zA-Z0-9+/]+={0,2}' | sort -u | cut -c -50 | awk -v u=\"$url\" '{print \"URL: \" u \" \" $0}'; done < extensions/js | sort -u | tee -a js_encoded", "while read -r url; do curl -s \"$url\" | grep -oE '\\b(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\\.(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\\.(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\\.(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\\b' | sort -u | awk -v u=\"$url\" '{print \"URL: \"

---

## recon pipeline: virtual_hosts

{"commands": ["ffuf -u 'https://example.com' -H 'Host: FUZZ.example.com' -w DNS/top-1million-11.txt", "ffuf -u http://TARGET_IP -H \"Host: FUZZ.example.com\" -w DNS/top-1million-11.txt -fs <size>", "for domain in $(cat wildcards); do ffuf -u \"https://$domain\" -H \"Host: FUZZ.$domain\" -w ~/wordlists/best-dns-wordlist.txt -mc 200 | tee -a vhosts; done"], "notes": "If many outputs with same size, use -fs to filter. Add found vhost to /etc/hosts pointing to main domain IP."}

---

## recon pipeline: cors_check

{"command": "cat urls | while read url; do resp=$(curl -s -I -H \"Origin: https://evil.com\" \"$url\"); echo \"$resp\" | grep -q \"Access-Control-Allow-Origin: https://evil.com\" && echo \"$resp\" | grep -q \"Access-Control-Allow-Credentials: true\" && echo \"[CORS Vulnerable] $url\" | tee -a cors.txt; done"}

---

## recon pipeline: aws_s3

{"commands": ["aws s3 ls s3://TARGET-BUCKET/ --no-sign-request", "aws s3api get-object --bucket TARGET-BUCKET --key robots.txt ./output --no-sign-request", "aws s3 cp s3://TARGET-BUCKET/file.txt ./ --no-sign-request", "aws s3 cp randomfile.txt s3://TARGET-BUCKET/robots.txt --no-sign-request", "aws s3api get-bucket-acl --bucket TARGET-BUCKET --no-sign-request", "aws s3api put-bucket-acl --bucket TARGET-BUCKET --grant-full-control emailaddress=ATTACKER --no-sign-request", "aws s3api get-bucket-versioning --bucket TARGET-BUCKET --no-sign-request", "s3scanner dump --bucket TARGET-BUCKET --dump-dir

---

## recon pipeline: request_smuggling

{"command": "cat httpx | python3 ~/tools/smuggler/smuggler.py | tee -a smuggler"}

---

## recon pipeline: iis_shortnames

{"command": "cat httpx-info | grep IIS | tee -a IIS && sed -i 's/ .*//' IIS && for url in $(cat IIS); do shortscan -F $url | tee -a IIS-scanned; done"}

---

## recon pipeline: nuclei_scan

{"commands": ["nuclei -l hosts-alive -tags swagger -rl 50 | tee -a nuclei-hosts-swagger", "nuclei -l hosts-alive -o nuclei-hosts-httpx -s low,medium,high,critical -rl 50"]}

---

## recon pipeline: github_dorking

{"keywords": ["access_token", "amazonaws", "api_key", "API_key", "app_secret", "aws_key", "AWS_SECRET_ACCESS_KEY", "client_secret", "credentials", "aws_access_key_id", "DB_PASSWORD", "DB_USERNAME", "GH_TOKEN", "github_token", "HEROKU_API_KEY", "oauth_token", "id_rsa", "id_dsa", "JDBC", "secret", "secret_key", "security_credentials", "SF_USERNAME", "shodan_api_key", "ssh2_auth_password", "sshd_config", "token", "passwd", "password", "connectionstring", "private", "rds.amazonaws.com", "storage.googleapis.com", "mysql", "language:SQL", "blob.core.windows.net", "digitaloceanspaces", "S3_SECRET_ACC

---

## recon pipeline: google_dorking

{"general": ["site:*.example.com (ext:doc OR ext:docx OR ext:pdf OR ext:txt OR ext:xml OR ext:json OR ext:zip OR ext:bak OR ext:conf OR ext:sql)", "site:example[.]com inurl:api | site:*/rest | site:*/v1 | site:*/v2 | site:*/v3", "site:*.example.com inurl:.aspx", "intext:\"index of /.git\"", "inurl:\"/wp-json/wp/v2/users\"", "ext:php inurl:\"api.php?action=\"", "intitle:\"index of\" api_key OR \"api key\" OR apiKey -pool", "site:*.* AND (ext:backup OR ext:bak OR ext:old)", "inurl:/geoserver/web/ (intext:2.21.4 | intext:2.22.2)", "filetype:ini \"password\" site:org", "filetype:txt \"credentials\

---

## recon pipeline: ssrf_collab_alternatives

["interactsh.com", "ceye.io", "requestcatcher.com", "canarytokens.org", "webhook.site", "ngrok.com", "pingb.in", "swin.es", "requestbin.net", "ssrftest.com", "rbnd.gl0.eu", "dnslog.cn", "beeceptor.com"]

---

## recon pipeline: engagements

[{"target": "n26.com", "date": "2026-10-10", "scope": "*.n26.com (bug bounty)", "type": "fintech/neobank", "subdomains": {"total_found": 80, "high_value": ["app.n26.com", "my.n26.com", "api.n26.com", "pay.n26.com", "3ds-challenge.n26.com", "flags.n26.com", "engagementplatform.n26.com", "staging-n26.com", "spc.n26.com", "sc-collector.n26.com", "big-banking-chat.n26.com", "migration.n26.com", "wolframium.n26.com"]}, "tech_stack": {"frontend": ["React", "React Router", "Webpack", "Apollo GraphQL client", "XState", "Statsig", "OneTrust"], "backend": ["Node.js", "Express", "Envoy proxy", "Amazon Cl

---

## Assets discoveries — **ASNs**

An autonomous system number (**ASN**) is a **unique number** assigned to an **autonomous system** (AS) by the **Internet Assigned Numbers Authority (IANA)**.\
An **AS** consists of **blocks** of **IP addresses** which have a distinctly defined policy for accessing external networks and are administered by a single organisation but may be made up of several operators.

It's interesting to find if the **company have assigned any ASN** to find its **IP ranges.** It will be interested to perform a **vulnerability test** against all the **hosts** inside the **scope** and **look for domains** inside these IPs.\
You can **search** by company **name**, by **IP** or by **domain** in [**https://bgp.he.net/**](https://bgp.he.net)**,** [**https://bgpview.io/**](https://bgpview.io/) **or** [**https://ipinfo.io/**](https://ipinfo.io/).\
**Depending on the region of the company this links could be useful to gather more data:** [**AFRINIC**](https://www.afrinic.net) **(Africa),** [**Arin**](https://www.arin.net/about/welcome/region/)**(North America),** [**APNIC**](https://www.apnic.net) **(Asia),** [**LACNIC**](https://www.lacnic.net) **(Latin America),** [**RIPE NCC**](https://www.ripe.net) **(Europe). Anyway, probably all the** useful information **(IP ranges and Whois)** appears already in the first link.

```bash
#You can try "automate" this with amass, but it's not very recommended
amass intel -org tesla
amass intel -asn 8911,50313,394161
```

Also, [**BBOT**](https://github.com/blacklanternsecurity/bbot)**'s** 
 enumeration automatically aggregates and summarizes ASNs at the end of the scan.

```bash
bbot -t tesla.com -f subdomain-enum
...
[INFO] bbot.modules.asn: +----------+---------------------+--------------+----------------+----------------------------+-----------+
[INFO] bbot.modules.asn: | AS394161 | 8.244.131.0/24      | 5            | TESLA          | Tesla Motors, Inc.         | US        |
[INFO] bbot.modules.asn: +----------+---------------------+--------------+----------------+----------------------------+-----------+
[INFO] bbot.modules.asn: | AS16509  | 54.148.0.0/15       | 4            | AMAZON-02      | Amazon.com, Inc.           | US        |
[INFO] bbot.modules.asn: +----------+---------------------+--------------+----------------+----------------------------+-----------+
[INFO] bbot.modules.asn: | AS394161 | 8.45.124.0/24       | 3            | TESLA          | Tesla Motors, Inc.         | US        |
[INFO] bbot.modules.asn: +----------+---------------------+--------------+----------------+----------------------------+-----------+
[INFO] bbot.modules.asn: | AS3356   | 8.32.0.0/12         | 1            | LEVEL3         | Level 3 Parent, LLC        | US        |
[INFO] bbot.modules.asn: +----------+---------------------+--------------+----------------+----------------------------+-----------+
[INFO] bbot.modules.asn: | AS3356   | 8.0.0.0/9           | 1            | LEVEL3         | Level 3 Parent, LLC        | US        |
[INFO] bbot.modules.asn: +----------+---------------------+--------------+----------------+----------------------------+-----------+

```

You can find the IP ranges of an organisation also using [http://asnlookup.com/](http://asnlookup.com) (it has free API).\
You can find the IP and ASN of a domain using [http://ipv4info.com/](http://ipv4info.com).

---

## Domains — **Reverse Whois (loop)**

Inside a **whois** you can find a lot of interesting **information** like **organisation name**, **address**, **emails**, phone numbers... But which is even more interesting is that you can find **more assets related to the company** if you perform **reverse whois lookups by any of those fields** (for example other whois registries where the same email appears).\
You can use online tools like:

- [https://ip.thc.org/](https://ip.thc.org/) - **Free** (Web and API)
- [https://viewdns.info/reversewhois/](https://viewdns.info/reversewhois/) - **Free**
- [https://domaineye.com/reverse-whois](https://domaineye.com/reverse-whois) - **Free**
- [https://www.reversewhois.io/](https://www.reversewhois.io) - **Free**
- [https://www.whoxy.com/](https://www.whoxy.com) - **Free** web, not free API.
- [http://reversewhois.domaintools.com/](http://reversewhois.domaintools.com) - Not free
- [https://drs.whoisxmlapi.com/reverse-whois-search](https://drs.whoisxmlapi.com/reverse-whois-search) - Not Free (only **100 free** searches)
- [https://www.domainiq.com/](https://www.domainiq.com) - Not Free
- [https://securitytrails.com/](https://securitytrails.com/) - Not free (API)
- [https://whoisfreaks.com/](https://whoisfreaks.com/) - Not free (API)

You can automate this task using [**DomLink** ](https://github.com/vysecurity/DomLink)(requires a whoxy API key).\
You can also perform some automatic reverse whois discovery with [amass](https://github.com/OWASP/Amass): `amass intel -d tesla.com -whois`

**Note that you can use this technique to discover more domain names every time you find a new domain.**

---

## Domains — **Trackers**

If find the **same ID of the same tracker** in 2 different pages you can suppose that **both pages** are **managed by the same team**.\
For example, if you see the same **Google Analytics ID** or the same **Adsense ID** on several pages.

There are some pages and tools that let you search by these trackers and more:

- [**Udon**](https://github.com/dhn/udon)
- [**BuiltWith**](https://builtwith.com)
- [**Sitesleuth**](https://www.sitesleuth.io)
- [**Publicwww**](https://publicwww.com)
- [**SpyOnWeb**](http://spyonweb.com)
- [**Webscout**](https://github.com/straightblast/Sc0ut) (finds related sites by shared analytics/trackers)
- [**StackScan**](https://www.stackscan.com) - **Free tier** (Web and API). Pivot on any served asset, not just tracker IDs: a script path, a self-hosted bundle name, or the host an asset loads from, returning every site carrying it

The API returns the stack for a single domain, which is useful for confirming a candidate asset belongs to the same estate:

```bash
curl -H "Authorization: Bearer $TOKEN" -H "X-Tenant-Id: $WORKSPACE" \
  "https://api.stackscan.com/v1/tech-lookup/domains/lookup?domain=tesla.com"
```

Returns each detected technology with its category. Asset pivoting is currently web only, the API covers per-domain lookup.

---

## Domains — **Favicon**

Did you know that we can find related domains and subdomains to our target by looking for the same favicon icon hash? This is exactly what [favihash.py](https://github.com/m4ll0k/Bug-Bounty-Toolz/blob/master/favihash.py) tool made by [@m4ll0k2]( does. Here’s how to use it:

```bash
cat my_targets.txt | xargs -I %% bash -c 'echo "http://%%/favicon.ico"' > targets.txt
python3 favihash.py -f https://target/favicon.ico -t targets.txt -s
```

![Favihash results used to discover domains sharing a favicon hash](https://www.infosecmatter.com/wp-content/uploads/2020/07/favihash.jpg)

Simply said, favihash will allow us to discover domains that have the same favicon icon hash as our target.

![favihash output used to discover domains with the same favicon hash](https://www.infosecmatter.com/wp-content/uploads/2020/07/favihash.jpg)

Use a known favicon hash as a Shodan or FOFA pivot to find other exposed instances of the same technology.

```bash
shodan search org:"Target" http.favicon.hash:116323821 --fields ip_str,port --separator " " | awk '{print $1":"$2}'
```

---

## Mail DMARC information

You can use a web such as [https://dmarc.live/info/google.com](https://dmarc.live/info/google.com) or a tool such as [https://github.com/Tedixx/dmarc-subdomains](https://github.com/Tedixx/dmarc-subdomains) to find **domains and subdomain sharing the same dmarc information**.\
Other useful tools are [**spoofcheck**](https://github.com/BishopFox/spoofcheck) and [**dmarcian**](https://dmarcian.com/).

---

## **Other ways**

Repeat the applicable discovery pivots whenever you find a new domain: each result can expose additional certificate names, passive-DNS relationships, favicon matches, and organization identifiers that were not visible from the original seed.

**Shodan**

As you already know the name of the organisation owning the IP space. You can search by that data in shodan using: `org:"Tesla, Inc."` Check the found hosts for new unexpected domains in the TLS certificate.

You could access the **TLS certificate** of the main web page, obtain the **Organisation name** and then search for that name inside the **TLS certificates** of all the web pages known by **shodan** with the filter : `ssl:"Tesla Motors"` or use a tool like [**sslsearch**](https://github.com/HarshVaragiya/sslsearch).

**Assetfinder**

[**Assetfinder** ](https://github.com/tomnomnom/assetfinder)is a tool that looks for **domains related** with a main domain and **subdomains** of them, pretty amazing.

**Passive DNS / Historical DNS**

Passive DNS data is great to find **old and forgotten records** that still resolve or that can be taken over. Look at:

- [https://securitytrails.com/](https://securitytrails.com/)
- [https://community.riskiq.com/](https://community.riskiq.com/) (PassiveTotal)
- [https://www.domaintools.com/products/iris/](https://www.domaintools.com/products/iris/)
- [https://www.farsightsecurity.com/solutions/dnsdb/](https://www.farsightsecurity.com/solutions/dnsdb/)

---

## Subdomains — **DNS**

Let's try to get **subdomains** from the **DNS** records. We should also try for **Zone Transfer** (If vulnerable, you should report it).

```bash
dnsrecon -a -d tesla.com
```

---

## Subdomains — **OSINT**

The fastest way to obtain a lot of subdomains is search in external sources. The most used **tools** are the following ones (for better results configure the API keys):

- [**BBOT**](https://github.com/blacklanternsecurity/bbot)

```bash
```

---

## This is the API the crobat tool will use

curl https://sonar.omnisint.io/subdomains/tesla.com | jq -r ".[]"
```

- [**JLDC free API**](https://jldc.me/anubis/subdomains/google.com)

```bash
curl https://jldc.me/anubis/subdomains/tesla.com | jq -r ".[]"
```

- [**RapidDNS**](https://rapiddns.io) free API

```bash

---

## **DNS Brute force**

Let's try to find new **subdomains** brute-forcing DNS servers using possible subdomain names.

For this action you will need some **common subdomains wordlists like**:

- [https://gist.github.com/jhaddix/86a06c5dc309d08580a018c66354a056](https://gist.github.com/jhaddix/86a06c5dc309d08580a018c66354a056)
- [https://wordlists-cdn.assetnote.io/data/manual/best-dns-wordlist.txt](https://wordlists-cdn.assetnote.io/data/manual/best-dns-wordlist.txt)
- [https://localdomain.pw/subdomain-bruteforce-list/all.txt.zip](https://localdomain.pw/subdomain-bruteforce-list/all.txt.zip)
- [https://github.com/pentester-io/commonspeak](https://github.com/pentester-io/commonspeak)
- [https://github.com/danielmiessler/SecLists/tree/master/Discovery/DNS](https://github.com/danielmiessler/SecLists/tree/master/Discovery/DNS)

And also IPs of good DNS resolvers. In order to generate a list of trusted DNS resolvers, you can download the resolvers from [https://www.wirewiki.com/dns-servers/all.txt](https://www.wirewiki.com/dns-servers/all.txt) and use [**dnsvalidator**](https://github.com/vortexau/dnsvalidator) to filter them. Or you could use: [https://raw.githubusercontent.com/trickest/resolvers/main/resolvers-trusted.txt](https://raw.githubusercontent.com/trickest/resolvers/main/resolvers-trusted.txt)

The most recommended tools for DNS brute-force are:

- [**massdns**](https://github.com/blechschmidt/massdns): This was the first tool that performed an effective DNS brute-force. It's very fast however it's prone to false positives.

```bash
sed 's/$/.domain.com/' subdomains.txt > bf-subdomains.txt
./massdns -r resolvers.txt -w /tmp/results.txt bf-subdomains.txt
grep -E "tesla.com. [0-9]+ IN A .+" /tmp/results.txt
```

- [**gobuster**](https://github.com/OJ/gobuster): This one I think just uses 1 resolver

```
gobuster dns -d mysite.com -t 50 -w subdomains.txt
```

- [**shuffledns**](https://github.com/projectdiscovery/shuffledns) is a wrapper around `massdns`, written in go, that allows you to enumerate valid subdomains using active bruteforce, as well as resolve subdomains with wildcard handling and easy input-output support.

```
shuffledns -d example.com -list example-subdomains.txt -r resolvers.txt
```

- [**puredns**](https://github.com/d3mondev/puredns): It also uses `massdns`.

```
puredns bruteforce all.txt domain.com
```

- [**aiodnsbrute**](https://github.com/blark/aiodnsbrute) uses asyncio to brute force domain names asynchronously.

```
aiodnsbrute -r resolvers -w wordlist.txt -vv -t 1024 domain.com
```

---

## Second DNS Brute-Force Round

After having found subdomains using open sources and brute-forcing, you could generate alterations of the subdomains found to try to find even more. Several tools are useful for this purpose:

- [**dnsgen**](https://github.com/ProjectAnte/dnsgen)**:** Given the domains and subdomains generate permutations.

```bash
cat subdomains.txt | dnsgen -
```

- [**goaltdns**](https://github.com/subfinder/goaltdns): Given the domains and subdomains generate permutations.
  - You can get goaltdns permutations **wordlist** in [**here**](https://github.com/subfinder/goaltdns/blob/master/words.txt).

```bash
goaltdns -l subdomains.txt -w /tmp/words-permutations.txt -o /tmp/final-words-s3.txt
```

- [**gotator**](https://github.com/Josue87/gotator)**:** Given the domains and subdomains generate permutations. If not permutations file is indicated gotator will use its own one.

```
gotator -sub subdomains.txt -silent [-perm /tmp/words-permutations.txt]
```

- [**altdns**](https://github.com/infosec-au/altdns): Apart from generating subdomains permutations, it can also try to resolve them (but it's better to use the previous commented tools).
  - You can get altdns permutations **wordlist** in [**here**](https://github.com/infosec-au/altdns/blob/master/words.txt).

```
altdns -i subdomains.txt -w /tmp/words-permutations.txt -o /tmp/asd3
```

- [**dmut**](https://github.com/bp0lr/dmut): Another tool to perform permutations, mutations and alteration of subdomains. This tool will brute force the result (it doesn't support dns wild card).
  - You can get dmut permutations wordlist in [**here**](https://raw.githubusercontent.com/bp0lr/dmut/main/words.txt).

```bash
cat subdomains.txt | dmut -d /tmp/words-permutations.txt -w 100 \
    --dns-errorLimit 10 --use-pb --verbose -s /tmp/resolvers-trusted.txt
```

- [**alterx**](https://github.com/projectdiscovery/alterx)**:** Based on a domain it **generates new potential subdomains names** based on indicated patterns to try to discover more subdomains.

#### Smart permutations generation

- [**regulator**](https://github.com/cramppet/regulator): Learns regex-like patterns from discovered subdomains and generates candidate names to resolve.

```bash
python3 main.py adobe.com adobe adobe.rules
make_brute_list.sh adobe.rules adobe.brute
puredns resolve adobe.brute --write adobe.valid
```

- [**subzuf**](https://github.com/elceef/subzuf)**:** _subzuf_ is a subdomain brute-force fuzzer coupled with an immensly simple but effective DNS reponse-guided algorithm. It utilizes a provided set of input data, like a tailored wordlist or historical DNS/TLS records, to accurately synthesize more corresponding domain names and expand them even further in a loop based on information gathered during DNS scan.

```
echo www | subzuf facebook.com
```

---

## **VHosts / Virtual Hosts**

If you found an IP address containing **one or several web pages** belonging to subdomains, you could try to **find other subdomains with webs in that IP** by looking in **OSINT sources** for domains in an IP or by **brute-forcing VHost domain names in that IP**.

#### OSINT

You can find some **VHosts in IPs using** [**HostHunter**](https://github.com/SpiderLabs/HostHunter) **or other APIs**.

**Brute Force**

If you suspect that some subdomain can be hidden in a web server you could try to brute force it:

For name-based vhosts, fuzz the `Host` header and use ffuf's auto-calibration to filter the default response.

```bash
ffuf -u http://10.10.10.10 -H "Host: FUZZ.example.com" \
  -w /opt/SecLists/Discovery/DNS/subdomains-top1million-20000.txt -ac
```

```bash
ffuf -c -w /path/to/wordlist -u http://victim.com -H "Host: FUZZ.victim.com"

gobuster vhost -u https://mysite.com -t 50 -w subdomains.txt

wfuzz -c -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-20000.txt --hc 400,404,403 -H "Host: FUZZ.example.com" -u http://example.com -t 100

#From https://github.com/allyshka/vhostbrute
vhostbrute.py --url="example.com" --remoteip="10.1.1.15" --base="www.example.com" --vhosts="vhosts_full.list"

#https://github.com/codingo/VHostScan
VHostScan -t example.com
```

> [!TIP]
> With this technique you may even be able to access internal/hidden endpoints.

---

## **Monitorization**

You can **monitor** if **new subdomains** of a domain are created by monitoring the **Certificate Transparency** Logs [**sublert** ](https://github.com/yassineaboukir/sublert/blob/master/sublert.py)does.

---

## IPs — **Looking for vulnerabilities**

**Port scan all the IPs that doesn’t belong to CDNs** (as you highly probably won’t find anything interested in there). In the running services discovered you might be **able to find vulnerabilities**.

**Find a** [**guide**](../pentesting-network/index.html) **about how to scan hosts.**

---

## Web servers hunting — **Screenshots**

Now that you have discovered **all the web servers** present in the scope (among the **IPs** of the company and all the **domains** and **subdomains**) you probably **don't know where to start**. So, let's make it simple and start just taking screenshots of all of them. Just by **taking a look** at the **main page** you can find **weird** endpoints that are more **prone** to be **vulnerable**.

To perform the proposed idea you can use [**EyeWitness**](https://github.com/FortyNorthSecurity/EyeWitness), [**HttpScreenshot**](https://github.com/breenmachine/httpscreenshot), [**Aquatone**](https://github.com/michenriksen/aquatone), [**Shutter**](https://shutter-project.org/downloads/third-party-packages/), [**Gowitness**](https://github.com/sensepost/gowitness) or [**webscreenshot**](https://github.com/maaaaz/webscreenshot)**.**

Moreover, you could then use [**eyeballer**](https://github.com/BishopFox/eyeballer) to run over all the **screenshots** to tell you **what's likely to contain vulnerabilities**, and what isn't.

---

## Public Cloud Assets

In order to find potential cloud assets belonging to a company you should **start with a list of keywords that identify that company**. For example, a crypto for a crypto company you might use words such as: `"crypto", "wallet", "dao", "<domain_name>", <"subdomain_names">`.

You will also need wordlists of **common words used in buckets**:

- [https://raw.githubusercontent.com/cujanovic/goaltdns/master/words.txt](https://raw.githubusercontent.com/cujanovic/goaltdns/master/words.txt)
- [https://raw.githubusercontent.com/infosec-au/altdns/master/words.txt](https://raw.githubusercontent.com/infosec-au/altdns/master/words.txt)
- [https://raw.githubusercontent.com/jordanpotti/AWSBucketDump/master/BucketNames.txt](https://raw.githubusercontent.com/jordanpotti/AWSBucketDump/master/BucketNames.txt)

Then, with those words you should generate **permutations** (check the [**Second Round DNS Brute-Force**](#second-dns-bruteforce-round) for more info).

With the resulting wordlists you could use tools such as [**cloud_enum**](https://github.com/initstring/cloud_enum)**,** [**CloudScraper**](https://github.com/jordanpotti/CloudScraper)**,** [**cloudlist**](https://github.com/projectdiscovery/cloudlist) **or** [**S3Scanner**](https://github.com/sa7mon/S3Scanner)**.**

Remember that when looking for Cloud Assets you should l**ook for more than just buckets in AWS**.

---

## Public Cloud Assets — **Looking for vulnerabilities**

If you find things such as **open buckets or cloud functions exposed** you should **access them** and try to see what they offer you and if you can abuse them.

---

## Emails

With the **domains** and **subdomains** inside the scope you basically have all what you **need to start searching for emails**. These are the **APIs** and **tools** that have worked the best for me to find emails of a company:

- [**theHarvester**](https://github.com/laramies/theHarvester) - with APIs
- API of [**https://hunter.io/**](https://hunter.io/) (free version)
- API of [**https://app.snov.io/**](https://app.snov.io/) (free version)
- API of [**https://minelead.io/**](https://minelead.io/) (free version)

---

## Emails — **Looking for vulnerabilities**

Emails will come handy later to **brute-force web logins and auth services** (such as SSH). Also, they are needed for **phishings**. Moreover, these APIs will give you even more **info about the person** behind the email, which is useful for the phishing campaign.

---

## Credential Leaks

With the **domains,** **subdomains**, and **emails** you can start looking for credentials leaked in the past belonging to those emails:

- [https://leak-lookup.com](https://leak-lookup.com/account/login)
- [https://www.dehashed.com/](https://www.dehashed.com/)

---

## Secrets Leaks — Github Leaks

Credentials and APIs might be leaked in the **public repositories** of the **company** or of the **users** working by that github company.\
You can use the **tool** [**Leakos**](https://github.com/carlospolop/Leakos) to **download** all the **public repos** of an **organization** and of its **developers** and run [**gitleaks**](https://github.com/zricethezav/gitleaks) over them automatically.

**Leakos** can also be used to run **gitleaks** agains all the **text** provided **URLs passed** to it as sometimes **web pages also contains secrets**.

#### Github Dorks

Check the [GitHub dorks and leaks page](github-leaked-secrets.md) for potential **GitHub dorks** to search in the organization.

---

## Secrets Leaks — Pastes Leaks

Sometimes attackers or just workers will **publish company content in a paste site**. This might or might not contain **sensitive information**, but it's very interesting to search for it.\
You can use the tool [**Pastos**](https://github.com/carlospolop/Pastos) to search in more that 80 paste sites at the same time.

---

## Secrets Leaks — **Looking for vulnerabilities**

If you find **valid leaked** credentials or API tokens, this is a very easy win.

---

## Public Code Vulnerabilities

If you found that the company has **open-source code** you can **analyse** it and search for **vulnerabilities** on it.

**Depending on the language** there are different **tools** you can use; see the [source-code review tools](../../network-services-pentesting/pentesting-web/code-review-tools.md) list.

There are also free services that allow you to **scan public repositories**, such as:

- [**Snyk**](https://app.snyk.io/)

---

## **Full Recon Automatic Tools**

There are several tools out there that will perform part of the proposed actions against a given scope.

- [**https://github.com/yogeshojha/rengine**](https://github.com/yogeshojha/rengine)
- [**https://github.com/j3ssie/Osmedeus**](https://github.com/j3ssie/Osmedeus)
- [**https://github.com/six2dez/reconftw**](https://github.com/six2dez/reconftw)
- [**https://github.com/hackerspider1/EchoPwn**](https://github.com/hackerspider1/EchoPwn) - A little old and not updated

---

## Data Breach Search Engines

- [GreyNoise Visualizer](https://viz.greynoise.io/) - Look up IPs and CIDRs, and query scanner activity by tags, CVEs, and metadata.
- [DeHashed](https://www.dehashed.com/) - Search exposed data by usernames, email addresses, IP addresses, and other selectors; monitoring and an API are also available.
- [Have I Been Pwned?](https://haveibeenpwned.com/) - Check whether an email address appears in known data breaches or paste records; notifications and an API are also available.
- [ScamSearch](https://scamsearch.io/) - Search reported scammer records by profile picture, email, username, phone number, crypto address, or website.
- [Intelligence X](https://intelx.io/) - Search selectors such as email addresses, domains, URLs, IPs, and CIDRs across indexed sources.
- [SpyCloud](https://spycloud.com/check-your-exposure/) - Check a business email or domain for exposed credentials, infostealer-infected identities, and stolen session cookies.
- [WeLeakInfo](https://weleakinfo.io/) - Search leaked databases using domains, names, emails, IDs, phones, IPs, URLs, or hashes.
- [BreachDirectory](https://breachdirectory.org/) - Check if your email or username was compromised.
- [LeakCheck](https://leakcheck.io/) - Search for exposed email, username, phone, hash, or domain data and monitor for new entries.
- [Findemail.io](https://findemail.io/) - Find email addresses for a given company.
- [Library of Leaks](https://search.libraryofleaks.org/) - Search public documents, companies, and people, including leak datasets.
- [LeakRadar](https://leakradar.io/) - Search leaked credentials by email, domain, or raw string and monitor for new exposures.
- [InfoStealers](https://infostealers.info/en/info) - Search infostealer logs from infected devices and monitor new data.
- [Leak-Lookup](https://leak-lookup.com/) - Search across data breaches and monitor credential exposure.
- [Scylla.so](https://scylla.so/) - Community-driven database breach search engine.
- [Leaked.domains](https://leaked.domains/) - Search leaked credentials and related records by domain, email, username, password, IP, and other selectors.
- [WhiteIntel](https://whiteintel.io/) - Monitor dark-web activity, credential leaks, infostealer data, and brand mentions.
- [PSBDMP](https://psbdmp.ws/) - Pastebin dump search and monitoring platform.

---

## Tools to enumerate data leaks

- [Leaker](https://github.com/vflame6/leaker) - Passive leak discovery CLI that searches multiple online sources by email, username, domain, keyword, or phone.

---

## Tools to find secrets in git repos and file system

- [TruffleHog](https://github.com/dxa4481/truffleHog)
- [Gitleaks](https://github.com/gitleaks/gitleaks)
- [Nosey Parker](https://github.com/praetorian-inc/noseyparker) (archived; replaced by [Titus](https://github.com/praetorian-inc/titus))
- [ggshield](https://github.com/GitGuardian/ggshield)
- [RExpository](https://github.com/JaimePolop/RExpository)
- [detect-secrets](https://github.com/Yelp/detect-secrets)
- [gitGraber](https://github.com/hisxo/gitGraber)
- [shhgit](https://github.com/eth0izzle/shhgit) (unmaintained)
- [github-dorks](https://github.com/techgaun/github-dorks)
- [gitrob](https://github.com/michenriksen/gitrob) (archived)
- [git-all-secrets](https://github.com/anshumanbh/git-all-secrets) (archived)
- [git-secrets](https://github.com/awslabs/git-secrets)
- [gittyleaks](https://github.com/kootenpv/gittyleaks)
- [GitDorker](https://github.com/obheda12/GitDorker)

> Notes
> - TruffleHog v3 can verify many credentials live and scan GitHub orgs, issues/PRs, gists, and wikis. Example: `trufflehog github --org <ORG> --results=verified`.
> - Gitleaks scans Git repositories, directories, and archives. Use `gitleaks git -v --log-opts="--all" <repo>` for history, `gitleaks dir -v <path>` for directories, and `--max-archive-depth 1` to inspect archives.
> - Nosey Parker is archived and replaced by Titus. Existing installations still support `noseyparker scan --datastore np.db <path|repo>` followed by `noseyparker report --datastore np.db`.
> - ggshield (GitGuardian CLI) scans files, repositories, and Docker images and integrates with local or CI workflows: `ggshield secret scan repo <path-or-url>`.

---

## Where secrets commonly leak in GitHub

- GitHub Code Search indexes the default branch only; inspect non-default branches directly or clone them.
- Full git history and other branches/tags (clone and scan with gitleaks/trufflehog; GitHub search covers only indexed content).
- Issues, pull requests, comments, and descriptions (TruffleHog's GitHub source supports these via flags such as `--issue-comments` and `--pr-comments`).
- Actions workflow logs and artifacts (read access allows them to be viewed or downloaded, and secret redaction is not guaranteed).
- Wikis and release assets.
- Gists (search with tooling or the UI; some tools can include gists).

> Gotchas
> - GitHub's Code Search UI supports regex, while the REST/API path (including `gh search code`) uses the legacy engine and does not expose regex features. Prefer the UI for regex queries.
> - GitHub search excludes files above its documented size limit and is not exhaustive. To be thorough, clone and scan locally with a secrets scanner.

---

## Programmatic org-wide scanning

- TruffleHog (GitHub source).
```bash
export GITHUB_TOKEN=<token>
trufflehog github --org Target --results=verified \
  --include-wikis --issue-comments --pr-comments --gist-comments
```
- Gitleaks over all org repos (clone shallow and scan with `gitleaks dir`).
```bash
gh repo list Target --limit 1000 --json nameWithOwner,url \
| jq -r '.[].url' | while read -r r; do
  tmp=$(mktemp -d); git clone --depth 1 "$r" "$tmp" && \
  gitleaks dir -v "$tmp" || true; rm -rf "$tmp";
done
```
- Nosey Parker over a mono checkout (for existing installations).
```bash
```

---

## Updated dorks for modern tokens

- GitHub tokens: `ghp_` `gho_` `ghu_` `ghs_` `ghr_` `github_pat_`.
- Slack tokens: `xoxb-` `xoxp-` `xoxa-` `xoxs-` `xoxc-` `xoxe-`
- Cloud and general:
  - `AWS_ACCESS_KEY_ID` `AWS_SECRET_ACCESS_KEY` `aws_session_token`
  - `GOOGLE_API_KEY` `AZURE_TENANT_ID` `AZURE_CLIENT_SECRET`
  - `OPENAI_API_KEY` `ANTHROPIC_API_KEY`

---

## **Dorks**

```bash
".mlab.com password"
"access_key"
"access_token"
"amazonaws"
"api.googlemaps AIza"
"api_key"
"api_secret"
"apidocs"
"apikey"
"apiSecret"
"app_key"
"app_secret"
"appkey"
"appkeysecret"
"application_key"
"appsecret"
"appspot"
"auth"
"auth_token"
"authorizationToken"
"aws_access"
"aws_access_key_id"
"aws_key"
"aws_secret"
"aws_token"
"AWSSecretKey"
"bashrc password"
"bucket_password"
"client_secret"
"cloudfront"
"codecov_token"
"config"
"conn.login"
"connectionstring"
"consumer_key"
"credentials"
"database_password"
"db_password"
"db_username"
"dbpasswd"
"dbpassword"
"dbuser"
"dot-files"
"dotfiles"
"encryption_key"
"fabricApiSecret"
"fb_secret"
"firebase"
"ftp"
"gh_token"
"github_key"
"github_token"
"gitlab"
"gmail_password"
"gmail_username"
"herokuapp"
"internal"
"irc_pass"
"JEKYLL_GITHUB_TOKEN"
"key"
"keyPassword"
"ldap_password"
"ldap_username"
"login"
"mailchimp"
"mailgun"
"master_key"
"mydotfiles"
"mysql"
"node_env"
"npmrc _auth"
"oauth_token"
"pass"
"passwd"
"password"
"passwords"
"pem private"
"preprod"
"private_key"
"prod"
"pwd"
"pwds"
"rds.amazonaws.com password"
"redis_password"
"root_password"
"secret"
"secret.password"
"secret_access_key"
"secret_key"
"secret_token"
"secrets"
"secure"
"security_credentials"
"send.keys"
"send_keys"
"sendkeys"
"SF_USERNAME salesforce"
"sf_username"
"site.com" FIREBASE_API_JSON=
"site.com" vim_settings.xml
"slack_api"
"slack_token"
"sql_password"
"ssh"
"ssh2_auth_password"
"sshpass"
"staging"
"stg"
"storePassword"
"stripe"
"swagger"
"testuser"
"token"
"x-api-key"
"xoxb "
"xoxp"
[WFClient] Password= extension:ica
extension:avastlic "support.avast.com"
extension:bat
extension:cfg
extension:env
extension:exs
extension:ini
extension:json api.forecast.io
extension:json googleusercontent client_secret
extension:json mongolab.com
extension:pem
extension:pem private
extension:ppk
extension:ppk private
extension:properties
extension:sh
extension:sls
extension:sql
extension:sql mysql dump
extension:sql mysql dump password
extension:yaml mongolab.com
extension:zsh
filename:.bash_history
filename:.bash_history DOMAIN-NAME
filename:.bash_profile aws
filename:.bashrc mailchimp
filename:.bashrc password
filename:.cshrc
filename:.dockercfg auth
filename:.env DB_USERNAME NOT homestead
filename:.env MAIL_HOST=smtp.gmail.com
filename:.esmtprc password
filename:.ftpconfig
filename:.git-credentials
filename:.history
filename:.htpasswd
filename:.netrc password
filename:.npmrc _auth
filename:.pgpass
filename:.remote-sync.json
filename:.s3cfg
filename:.sh_history
filename:.tugboat NOT _tugboat
filename:_netrc password
filename:apikey
filename:bash
filename:bash_history
filename:bash_profile
filename:bashrc
filename:beanstalkd.yml
filename:CCCam.cfg
filename:composer.json
filename:config
filename:config irc_pass
filename:config.json auths
filename:config.php dbpasswd
filename:configuration.php JConfig password
filename:connections
filename:connections.xml
filename:constants
filename:credentials
filename:credentials aws_access_key_id
filename:cshrc
filename:database
filename:dbeaver-data-sources.xml
filename:deployment-config.json
filename:dhcpd.conf
filename:dockercfg
filename:environment
filename:express.conf
filename:express.conf path:.openshift
filename:filezilla.xml
filename:filezilla.xml Pass
filename:git-credentials
filename:gitconfig
filename:global
filename:history
filename:htpasswd
filename:hub oauth_token
filename:id_dsa
filename:id_rsa
filename:id_rsa or filename:id_dsa
filename:idea14.key
filename:known_hosts
filename:logins.json
filename:makefile
filename:master.key path:config
filename:netrc
filename:npmrc
filename:pass
filename:passwd path:etc
filename:pgpass
filename:prod.exs
filename:prod.exs NOT prod.secret.exs
filename:prod.secret.exs
filename:proftpdpasswd
filename:recentservers.xml
filename:recentservers.xml Pass
filename:robomongo.json
filename:s3cfg
filename:secrets.yml password
filename:server.cfg
filename:server.cfg rcon password
filename:settings
filename:settings.py SECRET_KEY
filename:sftp-config.json
filename:sftp-config.json password
filename:sftp.json path:.vscode
filename:shadow
filename:shadow path:etc
filename:spec
filename:sshd_config
filename:token
filename:tugboat
filename:ventrilo_srv.ini
filename:WebServers.xml
filename:wp-config
filename:wp-config.php
filename:zhrc
HEROKU_API_KEY language:json
HEROKU_API_KEY language:shell
HOMEBREW_GITHUB_API_TOKEN language:shell
jsforce extension:js conn.login
language:yaml -filename:travis
msg nickserv identify filename:config
org:Target "AWS_ACCESS_KEY_ID"
org:Target "list_aws_accounts"
org:Target "aws_access_key"
org:Target "aws_secret_key"
org:Target "bucket_name"
org:Target "S3_ACCESS_KEY_ID"
org:Target "S3_BUCKET"
org:Target "S3_ENDPOINT"
org:Target "S3_SECRET_ACCESS_KEY"
path:sites databases password
private -language:java
PT_TOKEN language:bash
SECRET_KEY_BASE=
shodan_api_key language:python
WORDPRESS_DB_PASSWORD=
xoxp OR xoxb OR xoxa
s3.yml
.exs
beanstalkd.yml
deploy.rake
.sls
AWS_SECRET_ACCESS_KEY
API KEY
API SECRET
API TOKEN
ROOT PASSWORD
ADMIN PASSWORD
GCP SECRET
AWS SECRET
"private" extension:pgp
```

For additional code-search workflows, see [Wide Source Code Search](wide-source-code-search.md).

---

## Practical methodology — Newer high-signal files worth prioritizing

- **`.github/workflows/*.yml`**: Review privileged `pull_request_target` and `workflow_run` triggers and third-party `uses:` lines pinned only to tags/branches instead of full commit SHAs. Also search for `workflow_call`, `secrets: inherit`, `id-token: write`, and `runs-on: self-hosted`.
- **`.devcontainer/devcontainer.json`**, **`.devcontainer/<variant>/devcontainer.json`**, and **`.devcontainer.json`**: Search for `remoteEnv`, `containerEnv`, `initializeCommand`, `postCreateCommand`, `mounts`, and referenced Dockerfiles/scripts to discover environment values, bootstrap commands, mounts, and related files.
- **Dev Container Features** (`devcontainer-feature.json`, `install.sh`): Inspect both files because a Feature's minimum layout includes metadata and an `install.sh` entrypoint script.
- **Other CI/control-plane files**: `.gitlab-ci.yml`, `azure-pipelines.yml`, `cloudbuild.yaml`, `Jenkinsfile`, `buildkite*`, `atlantis.yaml`, `terragrunt.hcl`, `helmfile.yaml`, `skaffold.yaml`, `argocd*`.

---

## Practical methodology — Mass local search when indexed search is not enough

```bash
gh repo list TARGET_ORG --limit 1000 --json nameWithOwner,sshUrl \
| jq -r '.[].sshUrl' \
| while read -r repo; do
    dst="repos/$(basename "$repo" .git)"
    git clone --depth 1 "$repo" "$dst" 2>/dev/null || true
  done

rg -n --pcre2 \
  -g '!{.git,node_modules,vendor,dist,build,coverage}' \
  '(AKIA[0-9A-Z]{16}|gh[pousr]_[A-Za-z0-9_]{20,255}|github_pat_[A-Za-z0-9_]{20,255}|AIza[0-9A-Za-z\-_]{35}|BEGIN (RSA|OPENSSH|EC) PRIVATE KEY)' \
  repos/
```

Use local searching when you need to:

- Search **non-default branches** or **tags**
- Search **git history**
- Run **PCRE2/multiline** queries more aggressively
- Batch triage many repositories without UI limits

---

## Practical methodology — Search history, branches, and diffs explicitly

```bash
REPO_DIR=repos/some-repo
git -C "$REPO_DIR" fetch --all --tags --prune

git -C "$REPO_DIR" for-each-ref --format='%(refname:short)' refs/remotes/origin refs/tags \
| while read -r ref; do
    git -C "$REPO_DIR" grep -nI -E 'pull_request_target|workflow_call|id-token: write|secrets: inherit|remoteEnv|containerEnv' "$ref" || true
  done

git -C "$REPO_DIR" log --all -p -G 'gh[pousr]_|github_pat_|BEGIN [A-Z ]+PRIVATE KEY|internal.*https?://' -- .
```

This is especially useful when the interesting string only existed in a **release branch**, **tag**, or **deleted commit**. If your Sourcegraph deployment supports it, `type:diff` and `type:commit` searches are an excellent no-clone pivot for the same problem.

---

## Common blind spots — Platform-specific gotchas

- **GitHub Code Search** is useful for fast recon, but it searches the **default branch** only. If you need feature branches, deleted secrets, or historical code, clone the repo and search it locally.
- **GitLab Exact Code Search** has a **default-branch** limitation and only indexes files smaller than 1 MB with fewer than 20,000 trigrams. **Advanced Search** can still cover comments, commits, and wikis.
- **Sourcebot** indexes the **default branch** by default, but it can be configured to index additional branches/tags and then searched with `rev:` filters when you control the index.
- **Sourcegraph** supports regex, symbol, diff, and commit queries; use structural search only where enabled and account for its documented performance limits.

> [!WARNING]
> When you look for leaks in a repo and run something like `git log -p` don't forget there might be **other branches with other commits** containing secrets!

For dedicated secret hunting, org-wide GitHub dorks, and tooling such as TruffleHog/Gitleaks, check [the GitHub leaked secrets page](github-leaked-secrets.md).

---

## Monitoring Offline Hosts to Catch Newly Deployed Jira Instances (Path Traversal)

Write a small Bash script that pings a host list every hour and sends a ProjectDiscovery notify message to Telegram when a host comes online, then stops pinging it for 24 hours. Hosts that were down during recon often come back with a freshly deployed Jira/Atlassian instance that may still be unpatched - this is how the author found a high-severity path traversal in a Jira instance (script: PingPong).

> Source: https://mchklt.medium.com/uncovering-path-traversal-vulnerabilities-through-host-monitoring-c8abb65f48f5

---

## Finding Hidden Files Whose Names Are Hashed or Encrypted

Directory brute force misses files whose names are not dictionary words. When a site generates backup/config/export files with hashed or encrypted names, recover the naming scheme instead of guessing: collect every filename the app hands out (download links, JS, API responses), look for constant-length hex/base64 strings, and test whether the name is md5/sha1 of a predictable value (username, email, numeric id, original filename, date). Once the formula is identified, generate the names locally and request them. Also enumerate parameters inside discovered files with Arjun/Param Miner — the hidden file often leads to an endpoint with more parameters. This adds one recon step but widens the reachable surface considerably.

> Source: https://medium.com/@karim.engmohamed/%D8%A7%D9%84%D8%B3%D9%84%D8%A7%D9%85-%D8%B9%D9%84%D9%8A%D9%83%D9%85-e37717c23cfd

---

## Google dorks for accidentally published Gmail inboxes

`"Index of /wp-content/uploads" "gmail.htm"`, `intitle:Gmail - (no subject)`, `inurl:@gmail.com Gmail.htm`, and `"Click to teach Gmail this conversation is not important"` surface pages where someone saved their Gmail view as HTML. The saved page embeds the mailbox JSON in the source, leaking full conversations, personal data and passwords - notify the site owners rather than harvesting.

> Source: https://medium.com/@melderanoniemnl/how-i-found-accidentally-copy-pasted-gmail-inboxes-49fcb8da5b8a

---

## Cloudflare origin discovery with Censys + CloudFlair

Run `nuclei -l subdomains.txt` (or httpx) to flag Cloudflare-fronted hosts, extract them with `grep ':cloudflare' | awk '{print $NF}' | sed -E 's#^\s*.*://##; s#/$##' | sort -u > cloudflare_hosts.txt`, then loop `python3 cloudflair.py $DOMAIN --censys-api-id ... --censys-api-secret ...` over that list. CloudFlair pivots on certificate data in Censys to find IPs serving the same cert outside Cloudflare - test each candidate with the target Host header to confirm a direct origin hit.

> Source: https://medium.com/@calfcrusher/automate-and-finds-the-ip-address-of-a-website-behind-cloudflare-45db99510b4b

---

## Censys certificate query for live subdomains of a target

Search Censys with `services.tls.certificates.leaf_data.names: target.com and services.http.response.status_code="200"` and enable 'Include virtual hosts' in the search settings. This returns hosts whose TLS certificate lists the target domain - including internal/staging vhosts that DNS enumeration misses - and the 200 filter keeps only live HTTP services.

> Source: https://medium.com/the-gray-area/searching-for-subdomain-vulnerabilities-using-censys-d5463e77a1eb

---

## DNSSEC zone walking with NSEC (and why NSEC3 stops it)

If the zone uses NSEC, every name points to its lexicographic successor: `dig +dnssec nsec <name> @ns` returns the next owner name, so starting at the apex and following the chain enumerates the whole zone in O(n) until you loop back. NSEC3 replaces the names with base32hex(SHA1(name+salt)) hashes - walking still works but you must crack the hashes (nsec3walker / hashcat) or exploit opt-out zones; a single NSEC3 record can cover many unsigned delegations, so look for the opt-out flag before assuming the zone is safe.

> Source: https://medium.com/sse-blog/subdomain-enumeration-with-dnssec-9911459ee7b6

---

## Active param hunting: build a target-specific parameter wordlist instead of relying on Arjun/Paramminer defaults

Arjun, ParamMiner and x8 all missed the hidden parameter because it was not in their wordlists. Build the list from the target itself: enable Burp's getAllParams (GAP) extension, crawl the site manually and with the crawler, then right-click the sitemap target -> Extensions -> Get All Params and save every parameter seen. Add parameters from historical URLs (`gau`, `waybackurls`, `katana`) with `cat urls | unfurl format %q | cut -d "=" -f1 | sort -u > params.txt`, merge both lists with `sort -u`, and feed the result to Burp's Param Miner. The resulting custom wordlist finds parameters the public lists miss - in the source write-up this is how the reflecting `error` parameter on the password-reset page was found (it was absent from the login error flow, and adding it manually produced HTML injection via an unbalanced tag).

> Source: https://infosecwriteups.com/param-hunting-to-injections-4365da5447cf

---

## Wayback still holds working JWT invitation links

While running waybackurls over an organization, one archived URL contained a JWT invitation link; opening it in a browser added the account to that organization's project with edit rights. Stale invite links in archives frequently still work because the token is long-lived and the backend never revokes it. Grep the archive dump for `invite`, `token=`, `jwt`, `join`, `accept` and open a bounded number of them from your own account.

> Source: https://medium.com/@tanyago/unauthorized-access-to-the-projects-bug-bounty-31d88f8feb13

---

## Shodan's SSL-cert dork finds the origin behind the WAF; a forgot-password dork finds the old reset pages

A subdomain serving `/path/forgotPassword.jsp` sat behind a WAF that killed time-based payloads, so the tester resolved the origin with `Ssl.cert.subject.cn:"sub.target.com" 200` on Shodan and fired `admin'XOR(if(now()=sysdate(),sleep(10),0))XOR'Z` directly at that IP. Pair it with the discovery dork `site:*.target.com intext:forgotpassword`, which surfaces forgotten reset/login pages that predate the current WAF and still run the old code. Validate the IP's ownership (cert SAN match / A-record) before sending anything.

> Source: https://medium.com/@0xnaeem/how-i-found-a-sql-injection-bug-in-using-my-cellphone-5b5193fdc314

---

## A vhost fuzz hit on a shared IP exposed Apache Guacamole with guacadmin:guacadmin

After DNS/subdomain enumeration on a government pentest, the tester resolved the subdomains' IPs, grouped the shared ones, and fuzzed vhosts on each IP (`ffuf -u http://<ip> -H "Host: FUZZ.<domain>"`). A hit on `admin` opened an Apache Guacamole login that still accepted the factory credentials `guacadmin:guacadmin`; the console then exposed RDP/SSH/VNC connections to the agency's servers - full organisation access. Vhost-fuzz every shared IP, and check product-default credentials on the panels you find (Guacamole: guacadmin/guacadmin, guacadmin/guacadmin123).

> Source: https://infosecwriteups.com/lets-go-for-whole-company-d2e24bcfb5ef

---

## Shodan's ssl:<domain> 200 dork found an unauthenticated Airbyte instance ($1,000)

Querying `ssl:domain.com 200` on Shodan surfaced a self-hosted Airbyte instance for the target with no authentication at all - the tester changed settings, added connectors, updated the instance and redirected notifications for a $1,000 bounty. The same battery works across an estate: `ssl.cert.subject.cn:"target.com"`, `ssl.cert.issuer.cn:"target.com"`, `org:"target"`, `hostname:".target.com"`, `http.title:"Index of /" hostname:".target.com"`, `title:"Login - Adminer" ssl:"target.com"`, `"sign up" ssl.cert.subject.cn:"target.com"`. Treat every self-hosted admin tool (Airbyte, Adminer, Jenkins, Kibana, Grafana, Guacamole) as a missing-auth candidate before hunting a CVE.

> Source: https://medium.com/@aditya043k/shodan-recon-to-1000-bounty-in-2-mins-b168ced3bfb0

---

## Broken-link hijacking surfaced subdomains the program never listed

A Swisscom scope file listed only a few domains, but a broken-link-hijacking pass (a script that follows broken links back to their external referrers and prints the (sub)domains it finds) turned up a Blue TV subdomain that was not in scope at all - a live fan app with signup, teams and chat. Rendering screenshots of each discovered host (imgkit) made the interesting ones obvious at a glance. Treat broken-link hijacking as a subdomain-discovery source: a host found that way is still out of scope until the program adds it, but reporting it gets it added, and every host you touch must be confirmed in scope first.

> Source: https://medium.com/@husein.ayoub/pii-at-your-fingertips-how-i-stumbled-upon-an-easy-to-find-data-leakage-vulnerability-swisscom-b3c0cff47f24

---

## Trufflehog for secrets, enumerate-iam for what they can do

Two tools make short work of the cloud-credential lane. `trufflehog` verifies secrets in git repositories, S3 buckets, and (with the right flags) in web pages and JS files - it prints only the secrets it can actually validate, so the output is already triage-ready. `enumerate-iam` takes a found AWS key pair and enumerates the IAM privileges attached to it (`iam:ListRoles`, `sts:GetCallerIdentity`, and so on), which turns "a key exists" into "this key can do X". Report the privilege set, not just the key - a read-only key on a public bucket and an admin key that can create IAM roles are very different reports.

> Source: https://medium.com/@earth22sky/unmasking-aws-secrets-my-journey-with-trufflehog-and-enumerate-iam-for-bug-bounty-hunters-9e5599df0c5a

---

## Old JavaScript files in the web archive still hold dead endpoints and forgotten API keys

The `wb` tool walks back through the Wayback Machine and pulls the historical versions of a site's JavaScript files, so you can read the code the site used to run instead of the code it runs now. That is where the abandoned endpoints, the old admin paths, the removed feature flags and the API keys of a previous generation still live - and those keys are often still valid, because nobody rotates what they no longer remember. Point it at a domain, grep the results for keys, tokens, internal hostnames and endpoints, then confirm each finding on the live target before reporting.

> Source: https://medium.com/@riza/time-traveling-for-money-discovering-secrets-in-vintage-javascript-files-7deece114b93

---

## waybackurls -> bare IP -> httpx tech-detect -> Grafana with the default admin password

The Grafana instance was not on any enumerated subdomain: `waybackurls` surfaced a URL containing a bare IP, and `httpx -td` (tech detect) on that IP showed Grafana. Logging in with `admin`/`admin` gave full dashboard access to the customer's monitoring data - a P1 for the value of what Grafana holds. The chain generalises: mine the archive for IP-based URLs, run them through httpx with tech detection, and try the factory credentials of whatever product answers - Grafana, Airbyte, Adminer, Jenkins, Guacamole, Kibana.

> Source: https://infosecwriteups.com/unlocking-cash-easy-p1-bug-in-grafana-dashboard-with-default-credentials-fa36ddf271da

---

## Staging subdomain, odd port, third-party admin panel, default credentials

Subdomain enumeration produced eleven live hosts, and the interesting one was `staging.redacted.com`, which answered with a username/password pop-up. The hostname itself did not resolve to the panel, so the tester switched to the IP: a port scan showed a non-standard port, and hitting that port over HTTP landed on an employee management portal - a third-party product (Easy Time Pro) the company used for attendance and inventory. The admin login accepted the factory credentials. Two habits in one chain: staging hosts are worth their own look, and third-party panels on unusual ports are where default logins live - always check the product name and its default credentials once you have it.

> Source: https://infosecwriteups.com/easy-admin-access-rvdp-d1eb2c97cb3e

---

## NASA's S3 PII was one dork away

The NASA program on Bugcrowd only had `nasa.gov` in scope, and the hunter still found PII: the dork `site:s3.amazonaws.com intext:"@nasa.gov"` returns S3 objects whose body mentions a NASA address - contact forms, CSV exports, logs, backups. The same shape works for any organisation that leaks its own domain into a bucket index: `site:s3.amazonaws.com intext:"@target.com"`, `site:storage.googleapis.com intext:"@target.com"`, `site:blob.core.windows.net intext:"@target.com"`. Read the objects in memory, keep only the interesting lines, and remember that the bucket must be in scope for the program to accept it.

> Source: https://medium.com/@bug.hun3r/hacking-nasa-and-got-hall-of-fame-71f9a344d1d0

---

## Dorking the government for injectable id parameters

For Indian government sites the dork `site:*.*.gov.in inurl:?id` (plus `ext:php`/`ext:aspx` variants) lists every page whose URL takes an `id` parameter - and those pages are the ones worth poking for reflected XSS and SQL injection. The hunter then worked through the results changing the id to the most common values. It is a low-effort way to build a queue of testable parameters across a whole class of sites in one query, and the same shape (`site:target.tld inurl:?id`) works on any programme with many small subdomains.

> Source: https://medium.com/@Kalki2121/hacking-indian-government-finding-xss-sql-injection-9f83e5e60c6f

---

## Bucket names hide in the mobile app - and an unclaimed bucket can be yours

The S3 bucket of the programme was found in the Android application: unzip the APK (`apktool d program.apk -o program_apk`) and grep the extracted files for `s3.amazonaws.com` / `s3-<region>.amazonaws.com`; the bucket name and region come out of the strings, along with the endpoints that write to it. Then test the bucket directly: a listing that answers means the bucket is public, and a `PUT` of a harmless object to a non-existent key name either succeeds (the bucket is claimable - take it down or report it) or fails with `AccessDenied` (the name is still in use). The same names come out of public GitHub repos, CI configs and container registries. (Workspace note: we do not fetch target binaries ourselves - this is the method, and the same bucket names are often visible in web assets, DNS records and archived JS.)

> Source: https://medium.com/@adhaamsayed3/s3-bucket-takeover-with-simple-technique-lead-to-0fc0b89eeecb

---

## The demo video was the recon

The tester was doing a normal pentest of a mobile app and its web dashboard and asked for the customer access like a real client would - which produced a YouTube tutorial of the dashboard. In the video the presenter left an e-mail and a three-character demo password on screen, and the dashboard's own URL was visible. The credentials were empty, but the video had shown the shape of the admin panel, and the company had no password policy. The tester then built the username list from public sources (LinkedIn, Facebook, the support desk) and ran a small Burp Intruder over the first names with the simplest passwords: the main dashboard opened with admin rights and 100,000+ user and order records behind it. The lesson: the vendor's own demo material is part of your recon surface - request the training material, watch it carefully, and treat anything left on screen as a lead.

> Source: https://ahmadmansourr.medium.com/how-i-was-able-to-hack-a-company-via-watching-a-youtube-video-without-any-technical-pentesting-4941753a150a

---

## GitDorks - GitHub qualifier grammar for recon

Focus GitHub code search with qualifiers: org:<target> / repo:<owner>/<name> / user:<name> (no wildcards; multiple qualifiers AND by default, OR explicit); language:ruby or bracketed groups like (language:ruby OR language:csharp); path:databases matches any path containing the string, path:/(^|\/)setup\.php$/ regex-matches filenames - combine with secret keywords to surface org-scoped leaks, endpoints and configs.

> Source: https://medium.com/@kieran.w/reconnaissance-how-gitdorks-can-power-up-your-recon-da3c5e412925

---

## Subdomain enumeration quick recipe

subfinder -dL urls.txt -nW --all (-nW = display resolved/active subdomains only, --all = use all sources; add provider API keys to ~/.config/subfinder/provider-config.yaml), cross-check with amass (shrewdeye.app web UI), then filter live hosts: cat subs.txt | httpx -fc 503,502,400 -rl 50 - keep 404/403 hosts as potential takeover candidates and decide your own 503 policy.

> Source: https://medium.com/@petrukhin.s.a/get-allmost-all-subdomains-5694dcc3cb60

---

## Cloudflare WAF detection at scale via host header on any CF-fronted app

To learn whether arbitrary targets sit behind Cloudflare: connect to any host ALREADY known to be on the Cloudflare network and send Host: example.com (a domain definitely NOT on Cloudflare) - a Cloudflare DNS error in the response body proves the CF layer is in front; then resend with Host: <target-domain> - if Cloudflare redirects you to that target domain, the target is in-network (Cloudflare-protected). Runnable at scale with an Intruder payload list to fingerprint WAF coverage of many hosts from one connection.

> Source: https://medium.com/@Device1306/cloudflare-waf-hunting-e878588488c8

---

## Lostsec-style quick-bug recon pipeline

Fast recon for fresh programs (bugs get picked quickly): collect subdomains with subfinder -d domain.com and assetfinder -subs-only plus a crt.sh one-liner (curl -s 'https://crt.sh/?q=domain.com&output=json' | jq -r '.[].name_value' | grep -Po '(\w+\.\w+\.\w+)$'), dedupe/sort, then gau for archived URLs piped through uro for dedup, naabu for ports, httpx-toolkit to probe, nuclei for known templates, and SecretFinder on JS - observe first, spray payloads later.

> Source: https://medium.com/@tom.sh/best-bug-hunting-methodology-for-ez-money-58b7fe928e6f

---

## Smart subdomain fuzzing - pattern-inferred ffuf brute forcing

On well-hunted public programs, brute subdomains with a pattern inferred from the target's own naming instead of generic wordlists: ffuf -u https://FUZZword.redacted.com -w SecLists/raft-large-word-lowercase.txt -c -v -mc all -t 350 where 'word' is a token appearing in most of the target's existing subdomains; also try the reverse (wordFUZZ) and pattern tokens like 1FUZZ, 01-FUZZ, aa-FUZZ, FUZZ-it - derive the pattern from your already-collected subdomain list, use -mc all (dead-looking responses can still matter), and repeat per discovered naming pattern.

> Source: https://medium.com/@gilsgil/smart-fuzzing-finding-bugs-like-no-one-else-by-gilson-oliveira-d6aa0dbc285b

---

## Broken-link hunting with broken-link-checker (BLC)

npm install -g broken-link-checker, then blc <target-url> -ro (recursive, only-broken) to enumerate the site's dead links - a triaged-High class when the dead link points at a claimable resource (broken-link hijacking); review the output for external links to expired domains, deleted repos, or dead S3 buckets that can be re-registered.

> Source: https://medium.com/@jeetpal2007/easiest-way-to-find-broken-links-in-a-website-cccbc1f0b6d2

---

## Blackbox to whitebox via certificate pivoting - Organization-field and SAN expansion across TLDs

Expand a target's asset list through its TLS certificates, not just DNS: search crt.sh for the certificate Organization field value to find company domains under COMPLETELY DIFFERENT TLDs/names (Mercedes-Benz example: benz.fr, media.daimler.com, mercedes-amg.com); read the SAN fields of each cert for more subdomains; and repeat per-TLD - big companies use several certs, and mercedes-benz.be's cert reveals domains absent from mercedes-benz.com's. Layer Amass (multi-source subdomain enum) and Shodan SSL-cert searches (hostname:"<org>" finds assets with NO DNS record at all). Follow with OSINT for third-party accounts and credential harvesting. End state in this case: recon surfaced an exposed filesystem/directory tree containing the backend's source code under /home - the blackbox target turned whitebox, and the code was then audited directly for vulnerabilities and secrets.

> Source: https://medium.com/@red.whisperer/how-a-blackbox-target-turned-to-whitebox-with-recon-e46536672702

---

## Esoteric certificate-extraction tooling - uncover and cero for CT-log and TLS-SAN sweeps

Two-tool certificate extraction lane: (1) projectdiscovery's uncover runs ONE query across many intel engines simultaneously - Shodan, Fofa, Censys, ZoomEye, Hunter, Quake, Netlas, CriminalIP, PublicWWW - e.g. uncover -q 'target.com' -e shodan,censys,fofa,quake,hunter,zoomeye,netlas,criminalip; harvest API keys for as many providers as possible since most return nothing unauthenticated, and omitting -e defaults to Shodan only. (2) glebarez's cero extracts subdomains from TLS certificates by connecting directly to IPs/CIDRs (accepts domains, IPs, IPv6, CIDR ranges and non-HTTP ports) - ideal for scraping SANs off an organization's edge IPs when DNS and CT logs are exhausted. Combine: CT-log/cert-transparency monitoring (crt.sh et al.) for newly issued certs, cero for SANs on known IP space, and uncover to cross-pivot a hostname across every intel engine's cert database at once.

> Source: https://medium.com/@scumdestroy/certifcates-f51eace48a7e

---

## Read the whole main JS file - clientDomains maps leak internal and QA hostnames

Manual full-read of the target's main JS bundle (read it in portions between manual testing sessions until finished) surfaced a clientDomains object: a map of tenant IDs to INTERNAL hostnames - webqa.<target>.com, qc-dashboard.rs.zz.<target>.com, employee-site-testing.<target>.com, localhost dev ports. Only webqa was live: a Web Quality Assurance REPLICA of the production site where new features are tested before release, codebase nearly identical. Such QA replicas often ship features earlier (and less hardened) than prod and expand the attack surface with pre-production functionality. Grep targets for JS object literals mapping IDs to hostname arrays (clientDomains, domains, hosts, tenants, environments), follow every hostname, and check which internal/QA hosts resolve publicly; then diff the QA replica's JS against prod's for not-yet-released features to test.

> Source: https://l0da.medium.com/how-i-hacked-one-of-these-big-companies-js-files-analysis-7cf47372b642

---

## NASA-scale scope triage - bulk URL opener beats screenshot review

For orgs with ENORMOUS subdomain counts (NASA: subdomain.nasa.gov and subdomain.subdomain.nasa.gov depth, thousands of hosts): skip httpx-screenshot/Aquatone triage - screenshots cannot be reviewed one-by-one at that scale. Instead: enumerate with subfinder + Amass + subdomainfinder.c99.nl + Google dorks, merge and dedupe with anew into one file, then open 20-25 hosts at a time in bulk via a Bulk URL Opener browser extension and eyeball the live tabs directly. Fresh subdomains keep appearing (the Hall-of-Fame host was found on day 30 of daily hunting) - re-enumerate on consecutive days rather than trusting one snapshot. Expect most findings to triage P5/duplicate (HTML injection, email flooding, forced browsing N/A); the accepted one was a URL misconfiguration leading to source code disclosure - odd misconfigurations beat classic injection classes on legacy .gov estates.

> Source: https://medium.com/@Ajakcybersecurity/tips-tricks-to-get-hall-of-fame-in-nasa-53819d8221d3

---

## IIS shortnames to full names - search GitHub for filenames matching the partials (GSNW)

Second half of the IIS tilde technique: shortscan recovers only PARTIAL names (e.g. SECRET~1 style short names) and the challenge is guessing the full filename/directory. Instead of blind fuzzing, search GitHub for files that match the partial names - real-world projects on GitHub contain files with the same names, giving high-probability suggestions for the full names. Semi-automate it with the author's GSNW (GitHub Short Name Wordlist) script: feed it the partial names from ShortScan, it queries GitHub and returns full-name candidates to use as a wordlist against the IIS server. Flow: shortscan -F <url> -> GSNW over the partials -> fuzz the IIS server with the suggested full names. (First half already covered: httpx-info | grep IIS -> shortscan.)

> Source: https://retkoussa.medium.com/microsoft-iis-server-shortnames-tilde-magic-64df65d26450

---

## Postman/SwaggerHub public workspaces - org credentials indexed by service URL

Public API-workspace platforms (Postman, SwaggerHub) are a credential-leak goldmine because teams share collections with weak access settings. Technique: (1) build a list of the target org's SERVICE URLs - vendor-published endpoint lists are public (e.g. Microsoft's M365 urls-and-ip-address-ranges page on learn.microsoft.com lists login.microsoftonline.com and every other M365 endpoint); (2) search those service URLs INSIDE Postman's public workspace search and SwaggerHub - collections are indexed by the URLs they call, so an org's internal collection surfaces when you search for the distinctive service URL it targets; (3) open the hit: public collections routinely contain working API tokens, keys and service credentials (the authors found credentials for a Microsoft-owned instance this way, reported and resolved; 80+ organizations affected in their monitoring). Why it works: access management scales badly - when many people need a collection, teams flip it public; and 'not my secret' psychology makes shared API tokens the least-guarded credential class. Check the program's scope stance on third-party-platform leaks before reporting (some count it, some route you to the platform's own bounty).

> Source: https://medium.com/@dzianisskliar29/secrets-in-the-wild-uncovering-hidden-threats-9b26bf180d0c

---

## Authoritative-NS enumeration - query the SLD nameservers directly, 3x the subdomain yield of ISP resolvers

When brute-forcing subdomains, the choice of DNS resolver changes the result count: ISP/router resolvers cache aggressively, may filter, and depend on incomplete third-party chains - querying the domain's AUTHORITATIVE nameservers directly returns the full live record set. Flow: (1) get the authoritative NS for the apex (nslookup -type=ns target.com -> dns1.target.com, dns2...); (2) resolve those nameservers to IPs; (3) run the enumeration with the authoritative servers forced as resolvers: dnscan.py -d sub.target.com -R <ns1-ip>,<ns2-ip>,<ns3-ip> -w wordlist.txt. Demonstrated yield on sn.swisscom.com: 6 subdomains via the router's default resolver vs 18 via the authoritative SLD servers, same wordlist. Also: recursive scans can reveal sub.sub entries missed initially, and scan beyond ports 80/443 for hidden services. Applicable to any resolver-driven tool (massdns/shuffledns -r flag) - swap the public resolver list for the target's own NS IPs.

> Source: https://medium.com/@maakthon/are-you-missing-subdomains-the-resolver-trick-you-need-to-know-71da4abeb39d

---

## Staff email domains in demo videos expose forgotten twin domains - unpatched copies of disclosed bugs

While watching a target's support-panel demo video, the admin's on-screen email was admin@freshdomain.com - NOT the main domain. That forgotten twin domain still resolved to the same server IP, held a valid cert, and served old endpoints. The previously-disclosed SSRF (/api/get/proxy?url=) that was patched on the main domain still lived there unpatched - same code, old deployment - and a redirect-chain bypass (self-hosted 303 -> 169.254.169.254 metadata) yielded AWS IAM credentials ($500, rated medium). Check: (1) every staff/admin email domain visible in demo videos, docs, screenshots and support pages - a non-primary domain with the same IP or cert is a forgotten twin; (2) re-test every bug ALREADY DISCLOSED on the main domain against the twin - deprecated deployments run the pre-patch code; (3) valid-cert + old-endpoints-alive is the confirmation signature; the main domain's patch history is literally a bug roadmap for the twin.

> Source: https://medium.com/@rutxploit/a-forgotten-domain-a-hidden-ssrf-how-i-followed-a-gut-feeling-and-hit-gold-2dc17f743c00

---

## White-label firmware exposure measurement - structural HTML identifiers find the rebranded 5x population that product-name signatures miss

Milesight IP camera research: five CVEs across the MS-C/MS-N/TS/PMC product families (hard-coded cryptographic key CVSS 9.8, hard-coded credentials, heap-based buffer overflow, web-interface OS command injection, authorization bypass via weak key generation). The transferable technique is the exposure measurement: searching an internet-wide scan platform (Modat Magnify) for the BRANDED page title ('Milesight Network Camera') returned 2,912 devices - but the firmware's web interface carries STRUCTURAL identifiers (activeDiv and activeMask - HTML framework strings from the firmware's web UI, present regardless of the outside brand). The structural signature (web.html~'activeDiv' and web.html~'activeMask') returned 14,706 devices across 82 countries - nearly five times more - because OEM/white-label vendors sell the same firmware under other brand names. The white-labeled population will never connect itself to a Milesight advisory: those owners do not know they run Milesight firmware, so the devices stay unpatched. Battery: (1) when measuring exposure of a firmware CVE family, derive the search signature from the FIRMWARE's structural artifacts (HTML framework divs, JS variable names, HTTP header order, favicon hashes) rather than the product or brand string - the brand is the marketing layer, the structure is the firmware; (2) compare the branded-signature count against the structural-signature count: the gap IS the white-label population, and it is usually the majority; (3) harvest structural identifiers from a single device's web UI source - the login page HTML is enough - picking strings that belong to the interface framework, not the branding; (4) frame IoT impact reports with the structural count, not the branded count - the number that includes rebranded units is the honest exposure figure; (5) with no device at hand, a video demo of the device's login page can supply the initial signature.

> Source: https://medium.com/@hacker_might/milesight-ip-camera-vulnerabilities-how-5-critical-cves-left-14-706-surveillance-devices-exposed-ee8eda965ea8

---

## Origin-IP unmasking with a baseline-and-match validation pipeline - Censys identifier queries, Host-header deep-path probing with cookies, and the naked-backend upload that follows

Authorized pentest of a WAF-defended certification portal (anonymized as CertGuard). Cloudflare dropped every scanning payload and rate-limited aggressively. Origin unmasking - Censys query patterns: (1) HISTORICAL SSL certificates (the forgetful-admin vector - servers hosted their own certs before moving behind the WAF): host.services.cert.names: 'target.com', combinable with non-standard port filters (22, 3306, 3389, 8080, 27017) against the same IP or subnet; (2) UNIQUE IDENTIFIERS from the site's source indexed on raw IPs - Google Analytics ID in the HTTP body (host.services.endpoints.http.body: 'UA-...'), favicon MurmurHash3, copyright strings; (3) HTML titles on raw IPs (web.endpoints.http.html_title:). The VALIDATION pipeline is the part most tutorials get wrong - spraying candidate IPs for a 200 OK fails on authenticated, virtual-hosted, or API-routed applications, which answer raw-IP root requests with 401/403 or a default splash page: (1) BASELINE the real public domain first - record the exact status code, Content-Length, Server header, and HTML title, ideally on a deep authenticated path like /account/profile; (2) CONTEXTUAL probing of candidate IPs - inject the original Host header, target that deep path, and pass ACTIVE session cookies (curl --resolve target.com:443:<IP>, or Burp with the domain force-resolved to the IP); (3) MATCH responses against the baseline - exact status + Content-Length = EXACT, similar length = CLOSE - and screenshot the hits (gowitness) for visual confirmation; the ABSENCE of CF-RAY / cf-cache-status headers on a 200 confirms you are talking to the origin. Execution on the naked backend: with Burp resolving the domain straight to the origin, the authenticated avatar upload (POST /api/v1/account/avatar/upload) was intercepted, the filename changed to shell.aspx while the Content-Type header stayed image/png - the backend validated ONLY the declared Content-Type, never the file extension. The .aspx extension was chosen because the origin's response headers leaked Server: Microsoft-IIS/10.0 and X-Powered-By: ASP.NET - always match the webshell extension to the leaked runtime so the server executes rather than serves the file. Through the edge, the WAF had 403'd every upload payload; the developers treated those blocks as security (the WAF illusion - a 403 at the perimeter means the exploit never reached the code, so the backend logic was never hardened). The upload landed in a publicly served /uploads/avatars/ directory and the C# webshell executed with iis apppool privileges. Remediation: Authenticated Origin Pulls (mTLS client certs from the WAF), strict firewall allowlisting of the WAF's published IP ranges (an IP allowlist alone is not origin protection), and backend-side extension whitelisting plus magic-byte validation. The OriginSniper script automates the baseline/probe/match/screenshot pipeline with httpx + gowitness. Battery: (1) when a WAF blocks everything, unmask the origin via historical-cert and body-identifier queries (Analytics ID, favicon hash, copyright string, HTML title) - they index both the pre-WAF era and the raw-IP present; (2) validate candidates with baseline-and-match, never 200-spraying: baseline the authenticated domain on a DEEP path, re-probe candidates with the Host header + that path + live cookies, compare status and Content-Length, and screenshot exact matches; (3) once on the origin, re-run every payload the WAF 403'd - the WAF illusion means backend validation is often the only missing control; (4) read the origin's Server and X-Powered-By headers to pick the webshell extension (.aspx for IIS/ASP.NET, .jsp, .php); (5) preserve the legitimate Content-Type while changing the filename - upload validators that check only the declared type are the standard naked-backend weakness; (6) report-craft: origin exposure makes the entire edge investment worthless - frame it that way, and recommend mTLS origin pulls rather than allowlists alone.

> Source: https://infosecwriteups.com/you-dont-need-a-0-day-for-rce-a-real-world-kill-chain-e7ec690ba9a4

---

## Public Gerrit instances as internal-config leak surfaces - AOSP code-review REST endpoints expose internal production configs, AI-agent prompts, and engineer rosters behind a strippable XSSI prefix

Real, remediated, rejected-by-VRP exposure on Google (published after 'Won't Fix (Infeasible)' and no reward of any kind - rejected findings still count when the technique transfers). THE SURFACE: android-review.googlesource.com - the PUBLIC Gerrit code-review instance for AOSP. An internal Google engineer pushed a commit ('Set up MCP servers for GBL development', change 4035168) whose files carried INTERNAL production configuration: gbl/gemini/settings.json contained the production Buganizer MCP server command (/google/bin/releases/corp-mcp-proxy/server.par), the internal Buganizer production environment (blade:devtools.buganizer.mcpservice-prod), the internal LOAS authentication flag (--use_loas_transact_dat=True), Platform-and-Devices MCP server paths, plus internal AI prompt files (root_gemini.md, gbl-engineering-standards/SKILL.md, gbl-building-testing/SKILL.md - operational instructions for Google's internal Gemini CLI over the bootloader monorepo, including engineering standards and build commands) and the full engineering roster. Buganizer is Google's internal bug tracker (zero-day reports, incident response); LOAS is their internal production IAM. THE ACCESS PATHS (zero authentication): (1) Gerrit REST /changes/{id}/comments returns ALL review comments as JSON behind an anti-XSSI magic prefix )]}' - strip it (text.replace(")]}'", "")) and parse; (2) direct file content: /changes/<project>~<change>/revisions/current/files/<urlencoded-path>/content returns the file base64-encoded - pipe through base64 -d and read; (3) the change-metadata JSON (attention_set, reviewers, reviewer_updates) leaks internal _account_ids, @google.com emails, internal avatar URLs, minute-by-minute activity timelines, internal automated-infrastructure service accounts (presubmit bots, linting systems with @system.gserviceaccount.com identities), and internal workplan IDs. The scraper pattern: a browser-console JS loop over change IDs that fetches /comments, strips the XSSI prefix, and regexes comment bodies for secrets (bin|google|token|key|password|loas|blade). NOTABLE EXTRACTED INTEL: internal engineer comments discussing an UNDOCUMENTED cross-project AI risk ('context pollution' - a project-level GEMINI.md propagating into the gemini-cli context of every monorepo containing the project), and a verbatim workstation path (/usr/local/google/home/<user>/android/...). Google restricted access (the change 404s after remediation) but closed the report Won't Fix, ignoring the researcher's citations of Google's own VRP 'Incidents' precedent ($500 for accidentally shared confidential documents) and Novelty bonus. THE NEW LEAK CLASS: as organizations wire internal AI agents (MCP servers, CLI prompt files, SKILL.md), those configs carry internal endpoints, auth flags, and production paths - and they leak into public repos/Gerrit/CI like any other committed file; treat AI-agent config artifacts as a first-class dorking/enum target. Battery: (1) enumerate the target org's PUBLIC code-review instances (Gerrit, GitLab, Gitea, Phabricator, codel-review) - not just the source repos; (2) on Gerrit, query /changes/ for recent commits by internal corporate accounts and read the DIFFS for internal paths (/google/bin/-style absolute paths), internal service names, and auth flags; (3) pull file contents via /changes/<project>~<change>/revisions/current/files/<path>/content (base64-decoded, no auth on public instances); (4) scrape /changes/{id}/comments for ALL review comments (strip the )]}' XSSI prefix) - internal discussions, secrets, and paths leak in comments that never render in the web UI; (5) parse reviewer metadata (attention_set, reviewer_updates) for internal identity graphs (account IDs, internal emails, team structure); (6) regex batteries for internal-config markers: bin|token|key|password|auth flags|internal service names|workstation paths (/home/, /usr/local/); (7) specifically hunt AI-agent config files in public commits (settings.json for MCP servers, SKILL.md, CLAUDE.md, GEMINI.md, .cursorrules, agent prompt markdown) - the internal-infrastructure leak class of 2026+; (8) expect VRP rejection on 'incident, not vulnerability' grounds - the spear-phishing/lateral-movement value of internal rosters, paths, and service maps is real regardless of program classification.

> Source: https://medium.com/@freinkxhihani/i-found-googles-blind-spot-they-called-it-not-a-vulnerability-i-m-19-d0ff9bca79fa

---

## Platform origin-hostname bypass of a redirect-as-access-control - the edge 301 hiding a non-public WordPress property is keyed to the vanity hostname only, and the WP Engine installation hostname (<install>.wpenginepowered.com, recovered via passive DNS) serves the raw app with unauthenticated REST API user enumeration and a reachable admin login

Real finding on Marriott (hotel-deals.marriott.com, a WP Engine-hosted 'Americas Promotions' promotional-pages property that was INTENTIONALLY non-public). THE CONTROL BEING BYPASSED: the public hostname redirected every request away at the edge - a 301 to www.marriott.com - so the WordPress application appeared properly walled off (e.g. /wp-json/wp/v2/users never reached the app). An edge redirect was functioning as the access-control mechanism for a hidden property. THE DISCOVERY (autonomous harness, but fully manual-replicable): infrastructure mapping beyond the primary hostname - DNS relationships, HISTORICAL hostnames, origin infrastructure, CDN behavior, passive DNS correlations. Historical passive DNS exposed a WP Engine hostname associated with the property; the installation name (americasprod) gave americasprod.wpenginepowered.com, which returned a WordPress application titled 'Americas Promotions - Marriott Promotional Pages' - the title correlation made it a strong origin candidate. THE DIFFERENTIAL TEST (the smoking gun): send the SAME request to both hostnames. Public hostname: HTTP 301 -> www.marriott.com. Origin hostname: HTTP 200, Content-Type application/json - the actual WordPress REST API response. The edge security policy was HOSTNAME-DEPENDENT: it protected hotel-deals.marriott.com but did not protect the WP Engine platform hostname. 'The security control existed at the edge but was not enforced at the origin.' THE EXPOSURE: unauthenticated /wp-json/wp/v2/users?per_page=100 returned 22 CMS user objects (~14.9 KB, no auth): 13 corporate email identities (some directly in user fields, others derivable from author slugs that encode the email identity), 9 additional CMS login usernames; /wp-login.php answered 200 with the login form; the origin served a fully functioning WordPress application, not a dead host. Recon material for targeted social engineering and credential attacks against Marriott employees. NEGATIVE-ESCALATION DISCIPLINE (what made the report credible): the author deliberately tested and DOCUMENTED the paths that did NOT work - REST API writes returned 401, /wp-json/wp/v2/settings required authentication, private/draft content stayed private, xmlrpc.php returned 403, WP Engine authentication routes gave no bypass, self-registration was disabled - plus an explicit did-not-claim list (no admin takeover, no unauthenticated post creation, no credential compromise). THE PRINCIPLE: 'Edge security isn't origin security. Never assume the visible security boundary is the real security boundary.' A CDN/edge rule keyed to the vanity hostname is not a control if the backend answers another name directly; the origin needs its own boundary. POSITIONING vs the origin-unmasking-validation-pipeline anchor already in this file: that lane unmasks origin IPs (Censys historical-cert and body-identifier queries, baseline-and-match validation with Host header + cookies) to slip payloads past a WAF; THIS lane needs no IP hunting at all - it finds the PLATFORM origin hostname (hosted-platform installation names like <install>.wpenginepowered.com) via passive DNS/historical hostnames, and the bypassed control is a REDIRECT-AS-ACL protecting an intentionally hidden property rather than a WAF blocking payloads. Same root principle, different discovery lane and different control being defeated. Battery: (1) when a target property appears intentionally hidden or non-public (edge redirect, 403-everything, challenge wall), ask the question: 'What happens if I reach the backend WITHOUT going through the intended hostname?'; (2) enumerate the hosted-platform origin hostname patterns for the target's stack - WP Engine <install>.wpenginepowered.com is the demonstrated instance; every managed-hosting platform has an equivalent platform-side hostname - via passive DNS, historical DNS, certificate transparency, and installation-name/title correlations with the property; (3) confirm same-application identity before claiming anything (page title, HTML structure, application headers, cookies, API response shapes); (4) run the hostname differential: identical request to public vs platform-origin hostname, compare the security behavior - 301-vs-200 or 403-vs-200 on the same path is the access-control-parity failure; (5) on a confirmed origin, enumerate the hidden application's surfaces (REST API /users, admin login, config endpoints) AND test the escalation paths (writes, settings, private content, xmlrpc, self-registration) - document the negatives to size impact honestly and avoid overstating; (6) report framing: an origin-level access-control bypass that exposes an intentionally non-public application plus unauthenticated internal-identity enumeration - not 'WordPress user enumeration'; (7) remediation shapes to recommend: restrict the origin to the CDN (IP allowlisting, authenticated origin pulls, mTLS), enforce the intended redirect/behavior AT the origin independently of the edge rule, disable unauthenticated user enumeration where not required, strip identity data from public author metadata, and protect administrative endpoints with additional network or auth controls.

> Source: https://medium.com/@redhunter01/my-autonomous-hunt-harness-found-an-origin-hostname-bypass-that-exposed-a-non-public-wordpress-site-10e04d42b8e1
