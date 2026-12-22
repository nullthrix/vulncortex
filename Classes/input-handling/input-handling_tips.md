# Input Handling — Tips

9 tips, payloads and methodology notes.

## input_handling: Fuzz all request parameters

Fuzz all request parameters

---

## input_handling: Identify all reflected data

Identify all reflected data

---

## input_handling: Test HTTP header injection

Test HTTP header injection

---

## input_handling: Test arbitrary redirection

Test arbitrary redirection

---

## input_handling: Test OS command injection

Test OS command injection

---

## input_handling: Test script injection

Test script injection

---

## input_handling: Test XPath injection

Test XPath injection

---

## input_handling: Test SSRF and HTTP Redirects in all redirecting parameters

Test SSRF and HTTP Redirects in all redirecting parameters

---

## Link-sharing filter bypass with the reserved .localhost TLD (Messenger Kids, $500)

In Messenger Kids, a parent's link-sharing switch made the server block messages containing links. URL shorteners, URL-encoding and case changes (`GooGLE.com`) were all still blocked, but `google.com.localhost` was delivered. The filter validated the trailing label/TLD and treated `.localhost` (RFC 6761, resolves to loopback) as harmless. Test reserved and special-use suffixes (`.localhost`, `.test`, `.invalid`, `.example`) and trailing-label variants against any URL-aware content filter. Note the caveat: `*.localhost` resolves to the recipient's own machine, so the reportable impact is the control bypass, not content delivery - Meta accepted it and paid $500.

> Source: https://zerocode-ph.medium.com/bypassing-link-sharing-protection-in-messenger-kids-parents-control-feature-meta-bug-bounty-e53f2d148bd9
