# Captcha Bypass — Techniques

1 step-by-step write-ups.

## Captcha answer in the page source - grep ghcaptcha.ashx and replay it session-bound

**Target:** panel.site.com/MyAccount/Login.aspx (ASP.NET login)

**Severity/Bounty:** -> (automated credential brute-force)

1. Try the standard captcha bypasses first on the ASP.NET login: remove the captcha parameter, reuse old tokens, spoof X-Originating-IP / X-Forwarded-For / X-Remote-IP / X-Remote-Addr - all fail.
2. Inspect the page source: the captcha key/answer is embedded in the HTML next to the ghcaptcha.ashx reference.
3. Constraint discovered: each captcha value is single-use AND bound to the ASP.NET_SessionId cookie - replaying the value under a different session returns 'You entered wrong code'.
4. Automate the pair: curl -s https://panel.site.com/MyAccount/Login.aspx | grep -i 'ghcaptcha.ashx' | grep -o '[0-9]+' extracts the current value; capture the Set-Cookie ASP.NET_SessionId from the same response headers (curl -D -).
5. POST the login (ASP.NET WebForms field set: __EVENTTARGET, ctl00$MainContent$ucLogin$LoginUser$UserName / Password / txtCode=$ghcaptcha, __ASYNCPOST=true...) with the matched cookie - the captcha validates every time.
6. Wrap in a loop for credential brute-force at full speed; the captcha provides no protection.
7. Technique: for image captchas, always check whether the answer (or its seed/key) is present in the page source or a sibling endpoint response before attacking the challenge itself.

Root cause: The captcha implementation embeds the expected answer in the login page's HTML source, bound only to the session cookie, so a scripted fetch-grep-replay loop defeats it entirely.

> Source: https://medium.com/@mohanad.hussam23/exposed-key-in-page-source-led-to-bypass-captcha-add64f8d133b
