# Session Handling — Tips

8 tips, payloads and methodology notes.

## session_handling: Test tokens for meaning (decode base64/hex)

Test tokens for meaning (decode base64/hex)

---

## session_handling: Test tokens for predictability

Test tokens for predictability

---

## session_handling: Check for insecure transmission of tokens

Check for insecure transmission of tokens

---

## session_handling: Check for disclosure of tokens in logs

Check for disclosure of tokens in logs

---

## session_handling: Check mapping of tokens to sessions

Check mapping of tokens to sessions

---

## session_handling: Check session termination

Check session termination

---

## session_handling: Check for session fixation

Check for session fixation

---

## Session Management Flaws — Checks

- Session not invalidated after password change
- Session not invalidated after enabling 2FA
- Session still valid after logout (cached)
- Session still valid after logout — Alt+Left (browser back)
- Multiple active sessions allowed
- Session fixation: copy cookies, private browser, logout, reuse old cookies
- No new session token issued on login/logout
- Never-ending session cookie
- Easily reversible cookie (base64 — decode, modify role, re-encode)
- Cookie scope too broad
- Missing Secure, HttpOnly, SameSite flags
