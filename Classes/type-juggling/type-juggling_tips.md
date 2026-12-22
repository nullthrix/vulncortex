# Type Juggling — Tips

3 tips, payloads and methodology notes.

## Type Juggling

> PHP is a loosely typed language, which means it tries to predict the programmer's intent and automatically converts variables to different types whenever it seems necessary. For example, a string containing only numbers can be treated as an integer or a float. However, this automatic conversion (or type juggling) can lead to unexpected results, especially when comparing variables using the '==' operator, which only checks for value equality (loose comparison), not type and value equality (strict comparison).

> Source: PayloadAllTheThings

---

## Loose Comparison

> PHP type juggling vulnerabilities arise when loose comparison (== or !=) is employed instead of strict comparison (=== or !==) in an area where the attacker can control one of the variables being compared. This vulnerability can result in the application returning an unintended answer to the true or false statement, and can lead to severe authorization and/or authentication bugs. * **Loose** comparison: using `== or !=` : both variables have "the same value". * **Strict** comparison: using `=== or !==` : both variables have "the same type and the same value".

> Source: PayloadAllTheThings

---

## Type Juggling — Methodology

The vulnerability in the following code lies in the use of a loose comparison (!=) to validate the $cookie['hmac'] against the calculated `$hash`.

```php
function validate_cookie($cookie,$key){ $hash = hash_hmac('md5', $cookie['username'] . '|' . $cookie['expiration'], $key); if($cookie['hmac'] != $hash){ // loose comparison return false; } else{ echo "Well done"; } }
```

In this case, if an attacker can control the $cookie['hmac'] value and set it to a string like "0", and somehow manipulate the hash_hmac function to return a hash that starts with "0e" followed only by numbers (which is interpreted as zero), the condition $cookie['hmac'] != $hash would evaluate to false, effectively bypassing the HMAC check. We have control over 3 elements in the cookie: * `$username` - username you are targeting, probably "admin" * `$expiration` - a UNIX timestamp, must be in the future * `$hmac` - the provided hash, "0" The exploitation phase is the following: * Prepare a malicious cookie: The attacker prepares a cookie with $username set to the user they wish to impersonate (for example, "admin"), `$expiration` set to a future UNIX timestamp, and $hmac set to "0". * Brute force the …

> Source: PayloadAllTheThings
