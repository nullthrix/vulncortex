# Encoding Transformations — Tips

5 tips, payloads and methodology notes.

## Encoding and Transformations

> Encoding and Transformations are techniques that change how data is represented or transferred without altering its core meaning. Common examples include URL encoding, Base64, HTML entity encoding, and Unicode transformations. Attackers use these methods as gadgets to bypass input filters, evade web application firewalls, or break out of sanitization routines.

> Source: PayloadAllTheThings

---

## Base64

Base64 encoding is a method for converting binary data (like images or files) or text with special characters into a readable string that uses only ASCII characters (A-Z, a-z, 0-9, +, and /). Every 3 bytes of input are divided into 4 groups of 6 bits and mapped to 4 Base64 characters. If the input isn't a multiple of 3 bytes, the output is padded with `=` characters.

```ps1
echo -n admin | base64 YWRtaW4= echo -n YWRtaW4= | base64 -d admin
```

> Source: PayloadAllTheThings

---

## Unicode

Unicode is a universal character encoding standard used to represent text from virtually every writing system in the world. Each character (letters, numbers, symbols, emojis) is assigned a unique code point (for example, U+0041 for "A"). Unicode encoding formats like UTF-8 and UTF-16 specify how these code points are stored as bytes.

> Source: PayloadAllTheThings

---

## Punycode

Punycode is a way to represent Unicode characters (including non-ASCII letters, symbols, and scripts) using only the limited set of ASCII characters (letters, digits, and hyphens). It's mainly used in the Domain Name System (DNS), which traditionally supports only ASCII. Punycode allows internationalized domain names (IDNs), so that domain names can include characters from many languages by converting them into a safe ASCII form. | Visible in Browser (IDN support) | Actual ASCII (Punycode) | | -------------------------------- | ----------------------- | | раypal.com | xn--ypal-43d9g.com | | paypal.com | paypal.com | In MySQL, similar character are treated as equal. This behavior can be abused in Password Reset, Forgot Password, and OAuth Provider sections.

```sql
SELECT 'a' = 'ᵃ'; +-------------+ | 'a' = 'ᵃ' | +-------------+ | 1 | +-------------+
```

This trick works the SQL query uses `COLLATE utf8mb4_0900_as_cs`.

```sql
SELECT 'a' = 'ᵃ' COLLATE utf8mb4_0900_as_cs; +----------------------------------------+ | 'a' = 'ᵃ' COLLATE utf8mb4_0900_as_cs | +----------------------------------------+ | 0 | +----------------------------------------+
```

> Source: PayloadAllTheThings

---

## Testing apps with asymmetric client-side encryption: Chrome local overrides plus PyCript re-encryption

When the client encrypts requests with a public key (RSA / node-forge), Burp cannot decrypt them without the private key, and PyCript alone fails. For web apps: (1) find the encrypt function in the JS (`encrypt`, `publicKey`, `PEM`, `forge`); (2) set a breakpoint to confirm it handles the plaintext; (3) use DevTools -> Sources -> Overrides to replace that JS file with a local copy whose encrypt function returns the plaintext; (4) the app now sends cleartext, visible in Burp; (5) configure PyCript with the same public key/algorithm so it re-encrypts each request on the way out - the server still receives valid ciphertext while Repeater/Intruder work on plaintext. For mobile, the equivalent is Frida hooking the encrypt routine and logging the plaintext.

> Source: https://infosecwriteups.com/bypassing-asymmetric-client-side-encryption-without-private-key-822ed0d8aeb6
