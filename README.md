# vulncortex
<img width="1671" height="941" alt="image" src="https://github.com/user-attachments/assets/881f2866-8ded-4585-9e4e-101073a50334" />


> the knowledge cortex for web bug bounty hunting.

**89 vulnerability classes · 7,014 entries · 145 files · pure markdown, zero dependencies.**

distilled from real-world bug bounty write-ups, public disclosures, HackTricks and
PayloadAllTheThings — collapsed into one uniform, grep-friendly, machine-readable format.

## layout

every class ships as two files:

| file | payload |
|---|---|
| `classes/<class>/<class>_tips.md` | one-liners, payloads, checklists, methodology |
| `classes/<class>/<class>_techniques.md` | step-by-step write-ups: repro steps → root cause → bounty |

## run it

**as a checklist** — match the class to your target's surface, work the tips top to bottom.

**from the terminal**

```bash
grep -ril "password reset" .                      # every class touching a technique
rg "Root cause" classes/idor/idor_techniques.md   # mine root causes for a pattern
```

**as an AI agent feed** — the uniform format is intentional. point your agent at a
class (or the whole repo) as hunting context:

```text
you are a web bug bounty hunter.
load classes/idor/idor_tips.md as your technique checklist and
classes/idor/idor_techniques.md as your reference patterns. hunt.
```

no build. no install. no tracking. clone it, grep it, feed it.

<details>
<summary><b>class index</b> — 89 classes</summary>

<br>

| class | tips | techniques |
|---|---|---|
| [`2fa-bypass`](classes/2fa-bypass/2fa-bypass_tips.md) | [9](classes/2fa-bypass/2fa-bypass_tips.md) | [27](classes/2fa-bypass/2fa-bypass_techniques.md) |
| [`403`](classes/403/403_tips.md) | [5](classes/403/403_tips.md) | 0 |
| [`access-control`](classes/access-control/access-control_tips.md) | [42](classes/access-control/access-control_tips.md) | [96](classes/access-control/access-control_techniques.md) |
| [`account-takeover`](classes/account-takeover/account-takeover_tips.md) | [41](classes/account-takeover/account-takeover_tips.md) | [112](classes/account-takeover/account-takeover_techniques.md) |
| [`ai-llm`](classes/ai-llm/ai-llm_tips.md) | [326](classes/ai-llm/ai-llm_tips.md) | [19](classes/ai-llm/ai-llm_techniques.md) |
| [`api-key-leaks`](classes/api-key-leaks/api-key-leaks_tips.md) | [30](classes/api-key-leaks/api-key-leaks_tips.md) | [17](classes/api-key-leaks/api-key-leaks_techniques.md) |
| [`api-misconfig`](classes/api-misconfig/api-misconfig_techniques.md) | 0 | [13](classes/api-misconfig/api-misconfig_techniques.md) |
| [`api-testing`](classes/api-testing/api-testing_tips.md) | [43](classes/api-testing/api-testing_tips.md) | [10](classes/api-testing/api-testing_techniques.md) |
| [`app-recon`](classes/app-recon/app-recon_tips.md) | [9](classes/app-recon/app-recon_tips.md) | 0 |
| [`authentication`](classes/authentication/authentication_tips.md) | [278](classes/authentication/authentication_tips.md) | [72](classes/authentication/authentication_techniques.md) |
| [`broken-link-hijacking`](classes/broken-link-hijacking/broken-link-hijacking_techniques.md) | 0 | [5](classes/broken-link-hijacking/broken-link-hijacking_techniques.md) |
| [`business-logic`](classes/business-logic/business-logic_tips.md) | [42](classes/business-logic/business-logic_tips.md) | [92](classes/business-logic/business-logic_techniques.md) |
| [`cache-poisoning`](classes/cache-poisoning/cache-poisoning_tips.md) | [72](classes/cache-poisoning/cache-poisoning_tips.md) | [22](classes/cache-poisoning/cache-poisoning_techniques.md) |
| [`captcha-bypass`](classes/captcha-bypass/captcha-bypass_techniques.md) | 0 | [1](classes/captcha-bypass/captcha-bypass_techniques.md) |
| [`clickjacking`](classes/clickjacking/clickjacking_tips.md) | [66](classes/clickjacking/clickjacking_tips.md) | [2](classes/clickjacking/clickjacking_techniques.md) |
| [`command-injection`](classes/command-injection/command-injection_tips.md) | [139](classes/command-injection/command-injection_tips.md) | [21](classes/command-injection/command-injection_techniques.md) |
| [`cors`](classes/cors/cors_tips.md) | [67](classes/cors/cors_tips.md) | [17](classes/cors/cors_techniques.md) |
| [`crlf`](classes/crlf/crlf_tips.md) | [24](classes/crlf/crlf_tips.md) | [8](classes/crlf/crlf_techniques.md) |
| [`csp-bypass`](classes/csp-bypass/csp-bypass_tips.md) | [41](classes/csp-bypass/csp-bypass_tips.md) | 0 |
| [`csrf`](classes/csrf/csrf_tips.md) | [85](classes/csrf/csrf_tips.md) | [23](classes/csrf/csrf_techniques.md) |
| [`css-injection`](classes/css-injection/css-injection_tips.md) | [7](classes/css-injection/css-injection_tips.md) | [3](classes/css-injection/css-injection_techniques.md) |
| [`csv-injection`](classes/csv-injection/csv-injection_tips.md) | [2](classes/csv-injection/csv-injection_tips.md) | 0 |
| [`cve-exploits`](classes/cve-exploits/cve-exploits_tips.md) | [37](classes/cve-exploits/cve-exploits_tips.md) | 0 |
| [`dependency-confusion`](classes/dependency-confusion/dependency-confusion_tips.md) | [3](classes/dependency-confusion/dependency-confusion_tips.md) | [3](classes/dependency-confusion/dependency-confusion_techniques.md) |
| [`deserialization`](classes/deserialization/deserialization_tips.md) | [355](classes/deserialization/deserialization_tips.md) | [31](classes/deserialization/deserialization_techniques.md) |
| [`dns-rebinding`](classes/dns-rebinding/dns-rebinding_tips.md) | [8](classes/dns-rebinding/dns-rebinding_tips.md) | [1](classes/dns-rebinding/dns-rebinding_techniques.md) |
| [`dom-clobbering`](classes/dom-clobbering/dom-clobbering_tips.md) | [5](classes/dom-clobbering/dom-clobbering_tips.md) | 0 |
| [`dos`](classes/dos/dos_tips.md) | [13](classes/dos/dos_tips.md) | [15](classes/dos/dos_techniques.md) |
| [`encoding-transformations`](classes/encoding-transformations/encoding-transformations_tips.md) | [5](classes/encoding-transformations/encoding-transformations_tips.md) | 0 |
| [`external-variable-modification`](classes/external-variable-modification/external-variable-modification_tips.md) | [5](classes/external-variable-modification/external-variable-modification_tips.md) | 0 |
| [`file-inclusion`](classes/file-inclusion/file-inclusion_tips.md) | [173](classes/file-inclusion/file-inclusion_tips.md) | [15](classes/file-inclusion/file-inclusion_techniques.md) |
| [`file-read`](classes/file-read/file-read_tips.md) | [1](classes/file-read/file-read_tips.md) | [6](classes/file-read/file-read_techniques.md) |
| [`file-upload`](classes/file-upload/file-upload_tips.md) | [92](classes/file-upload/file-upload_tips.md) | [20](classes/file-upload/file-upload_techniques.md) |
| [`firebase`](classes/firebase/firebase_techniques.md) | 0 | [3](classes/firebase/firebase_techniques.md) |
| [`graphql`](classes/graphql/graphql_tips.md) | [69](classes/graphql/graphql_tips.md) | [12](classes/graphql/graphql_techniques.md) |
| [`gwt`](classes/gwt/gwt_tips.md) | [1](classes/gwt/gwt_tips.md) | [1](classes/gwt/gwt_techniques.md) |
| [`headless-browser`](classes/headless-browser/headless-browser_tips.md) | [6](classes/headless-browser/headless-browser_tips.md) | [1](classes/headless-browser/headless-browser_techniques.md) |
| [`hidden-parameters`](classes/hidden-parameters/hidden-parameters_tips.md) | [1](classes/hidden-parameters/hidden-parameters_tips.md) | 0 |
| [`host-header`](classes/host-header/host-header_tips.md) | [4](classes/host-header/host-header_tips.md) | [5](classes/host-header/host-header_techniques.md) |
| [`hosting`](classes/hosting/hosting_tips.md) | [7](classes/hosting/hosting_tips.md) | 0 |
| [`hpp`](classes/hpp/hpp_tips.md) | [4](classes/hpp/hpp_tips.md) | [1](classes/hpp/hpp_techniques.md) |
| [`html-injection`](classes/html-injection/html-injection_tips.md) | [2](classes/html-injection/html-injection_tips.md) | [6](classes/html-injection/html-injection_techniques.md) |
| [`idor`](classes/idor/idor_tips.md) | [40](classes/idor/idor_tips.md) | [105](classes/idor/idor_techniques.md) |
| [`info-disclosure`](classes/info-disclosure/info-disclosure_tips.md) | [30](classes/info-disclosure/info-disclosure_tips.md) | [80](classes/info-disclosure/info-disclosure_techniques.md) |
| [`input-handling`](classes/input-handling/input-handling_tips.md) | [9](classes/input-handling/input-handling_tips.md) | [2](classes/input-handling/input-handling_techniques.md) |
| [`insecure-management-interface`](classes/insecure-management-interface/insecure-management-interface_tips.md) | [2](classes/insecure-management-interface/insecure-management-interface_tips.md) | 0 |
| [`insecure-randomness`](classes/insecure-randomness/insecure-randomness_tips.md) | [11](classes/insecure-randomness/insecure-randomness_tips.md) | 0 |
| [`insecure-scm`](classes/insecure-scm/insecure-scm_tips.md) | [15](classes/insecure-scm/insecure-scm_tips.md) | [8](classes/insecure-scm/insecure-scm_techniques.md) |
| [`jwt`](classes/jwt/jwt_tips.md) | [50](classes/jwt/jwt_tips.md) | [9](classes/jwt/jwt_techniques.md) |
| [`latex-injection`](classes/latex-injection/latex-injection_tips.md) | [4](classes/latex-injection/latex-injection_tips.md) | 0 |
| [`lua-injection`](classes/lua-injection/lua-injection_tips.md) | [2](classes/lua-injection/lua-injection_tips.md) | 0 |
| [`mass-assignment`](classes/mass-assignment/mass-assignment_tips.md) | [8](classes/mass-assignment/mass-assignment_tips.md) | [10](classes/mass-assignment/mass-assignment_techniques.md) |
| [`misc`](classes/misc/misc_tips.md) | [9](classes/misc/misc_tips.md) | [1](classes/misc/misc_techniques.md) |
| [`nosql`](classes/nosql/nosql_tips.md) | [37](classes/nosql/nosql_tips.md) | [5](classes/nosql/nosql_techniques.md) |
| [`oauth`](classes/oauth/oauth_tips.md) | [37](classes/oauth/oauth_tips.md) | [39](classes/oauth/oauth_techniques.md) |
| [`open-redirect`](classes/open-redirect/open-redirect_tips.md) | [33](classes/open-redirect/open-redirect_tips.md) | [9](classes/open-redirect/open-redirect_techniques.md) |
| [`orm-leak`](classes/orm-leak/orm-leak_tips.md) | [9](classes/orm-leak/orm-leak_tips.md) | 0 |
| [`path-traversal`](classes/path-traversal/path-traversal_tips.md) | [62](classes/path-traversal/path-traversal_tips.md) | [14](classes/path-traversal/path-traversal_techniques.md) |
| [`payloads`](classes/payloads/payloads_tips.md) | [11](classes/payloads/payloads_tips.md) | 0 |
| [`phishing-injection`](classes/phishing-injection/phishing-injection_techniques.md) | 0 | [12](classes/phishing-injection/phishing-injection_techniques.md) |
| [`postmessage`](classes/postmessage/postmessage_tips.md) | [30](classes/postmessage/postmessage_tips.md) | 0 |
| [`prototype-pollution`](classes/prototype-pollution/prototype-pollution_tips.md) | [62](classes/prototype-pollution/prototype-pollution_tips.md) | [7](classes/prototype-pollution/prototype-pollution_techniques.md) |
| [`race-condition`](classes/race-condition/race-condition_tips.md) | [66](classes/race-condition/race-condition_tips.md) | [30](classes/race-condition/race-condition_techniques.md) |
| [`rate-limit`](classes/rate-limit/rate-limit_tips.md) | [5](classes/rate-limit/rate-limit_tips.md) | [12](classes/rate-limit/rate-limit_techniques.md) |
| [`rce`](classes/rce/rce_techniques.md) | 0 | [15](classes/rce/rce_techniques.md) |
| [`recon`](classes/recon/recon_tips.md) | [128](classes/recon/recon_tips.md) | [11](classes/recon/recon_techniques.md) |
| [`regex`](classes/regex/regex_tips.md) | [3](classes/regex/regex_tips.md) | 0 |
| [`request-smuggling`](classes/request-smuggling/request-smuggling_tips.md) | [124](classes/request-smuggling/request-smuggling_tips.md) | [14](classes/request-smuggling/request-smuggling_techniques.md) |
| [`reverse-proxy-misconfig`](classes/reverse-proxy-misconfig/reverse-proxy-misconfig_tips.md) | [8](classes/reverse-proxy-misconfig/reverse-proxy-misconfig_tips.md) | 0 |
| [`saml-injection`](classes/saml-injection/saml-injection_tips.md) | [7](classes/saml-injection/saml-injection_tips.md) | 0 |
| [`session-handling`](classes/session-handling/session-handling_tips.md) | [8](classes/session-handling/session-handling_tips.md) | [16](classes/session-handling/session-handling_techniques.md) |
| [`sqli`](classes/sqli/sqli_tips.md) | [398](classes/sqli/sqli_tips.md) | [51](classes/sqli/sqli_techniques.md) |
| [`ssi`](classes/ssi/ssi_tips.md) | [2](classes/ssi/ssi_tips.md) | 0 |
| [`ssrf`](classes/ssrf/ssrf_tips.md) | [105](classes/ssrf/ssrf_tips.md) | [48](classes/ssrf/ssrf_techniques.md) |
| [`ssti`](classes/ssti/ssti_tips.md) | [187](classes/ssti/ssti_tips.md) | [9](classes/ssti/ssti_techniques.md) |
| [`subdomain-takeover`](classes/subdomain-takeover/subdomain-takeover_tips.md) | [1](classes/subdomain-takeover/subdomain-takeover_tips.md) | [5](classes/subdomain-takeover/subdomain-takeover_techniques.md) |
| [`tabnabbing`](classes/tabnabbing/tabnabbing_tips.md) | [3](classes/tabnabbing/tabnabbing_tips.md) | [1](classes/tabnabbing/tabnabbing_techniques.md) |
| [`type-juggling`](classes/type-juggling/type-juggling_tips.md) | [3](classes/type-juggling/type-juggling_tips.md) | 0 |
| [`virtual-hosts`](classes/virtual-hosts/virtual-hosts_tips.md) | [3](classes/virtual-hosts/virtual-hosts_tips.md) | 0 |
| [`waf-bypass`](classes/waf-bypass/waf-bypass_tips.md) | [30](classes/waf-bypass/waf-bypass_tips.md) | [9](classes/waf-bypass/waf-bypass_techniques.md) |
| [`web`](classes/web/web_tips.md) | [1290](classes/web/web_tips.md) | [165](classes/web/web_techniques.md) |
| [`websockets`](classes/websockets/websockets_tips.md) | [64](classes/websockets/websockets_tips.md) | [4](classes/websockets/websockets_techniques.md) |
| [`wordpress`](classes/wordpress/wordpress_tips.md) | [4](classes/wordpress/wordpress_tips.md) | 0 |
| [`xpath-injection`](classes/xpath-injection/xpath-injection_tips.md) | [19](classes/xpath-injection/xpath-injection_tips.md) | [1](classes/xpath-injection/xpath-injection_techniques.md) |
| [`xs-leak`](classes/xs-leak/xs-leak_tips.md) | [5](classes/xs-leak/xs-leak_tips.md) | 0 |
| [`xslt`](classes/xslt/xslt_tips.md) | [60](classes/xslt/xslt_tips.md) | 0 |
| [`xss`](classes/xss/xss_tips.md) | [294](classes/xss/xss_tips.md) | [157](classes/xss/xss_techniques.md) |
| [`xxe`](classes/xxe/xxe_tips.md) | [74](classes/xxe/xxe_tips.md) | [12](classes/xxe/xxe_techniques.md) |
| [`zip-slip`](classes/zip-slip/zip-slip_tips.md) | [2](classes/zip-slip/zip-slip_tips.md) | 0 |

</details>

## notes

- near-duplicate classes were merged (`access-controls` → `access-control`,
  `web-sockets` → `websockets`, `logic-testing` → `business-logic`, `hhi` → `host-header`).
- entries keep `> Source:` lines to the original public write-ups; private material
  was stripped and unpublished target-specific entries excluded before publishing.

for education and authorized security testing only.
