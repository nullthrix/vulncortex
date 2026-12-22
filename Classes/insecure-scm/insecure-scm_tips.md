# Insecure SCM — Tips

15 tips, payloads and methodology notes.

## Bazaar

> Bazaar (also known as bzr ) is a free, distributed version control system (DVCS) that helps you track project history over time and collaborate seamlessly with others. Developed by Canonical, Bazaar emphasizes ease of use, a flexible workflow, and rich features to cater to both individual developers and large teams.

> Source: PayloadAllTheThings

---

## bzr_dumper

* [SeahunOh/bzr_dumper](https://github.com/SeahunOh/bzr_dumper)

```powershell
python3 dumper.py -u "http://127.0.0.1:5000/" -o source Created a standalone tree (format: 2a) [!] Target : http://127.0.0.1:5000/ [+] Start. [+] GET repository/pack-names [+] GET README [+] GET checkout/dirstate [+] GET checkout/views [+] GET branch/branch.conf [+] GET branch/format [+] GET branch/last-revision [+] GET branch/tag [+] GET b'154411f0f33adc3ff8cfb3d34209cbd1' [*] Finish
```

```powershell
bzr revert N application.py N database.py N static/
```

> Source: PayloadAllTheThings

---

## Git — Methodology

The following examples will create either a copy of the .git or a copy of the current commit. Check for the following files, if they exist you can extract the .git folder. * `.git/config` * `.git/HEAD` * `.git/logs/HEAD`

> Source: PayloadAllTheThings

---

## Recovering file contents from .git/index

Use the git index file parser <https://pypi.python.org/pypi/gin> (python3).

```powershell
pip3 install gin gin ~/git-repo/.git/index
```

Recover name and sha1 hash of every file listed in the index, and use the same process above to recover the file.

```powershell
$ gin .git/index | egrep -e "name|sha1" name = AWS Amazon Bucket S3/README.md sha1 = 862a3e58d138d6809405aa062249487bee074b98 name = CRLF injection/README.md sha1 = d7ef4d77741c38b6d3806e0c6a57bf1090eec141
```

> Source: PayloadAllTheThings

---

## diggit.py

* [bl4de/security-tools/diggit](https://github.com/bl4de/security-tools/)

```powershell
./diggit.py -u remote_git_repo -t temp_folder -o object_hash [-r=True] ./diggit.py -u http://web.site -t /path/to/temp/folder/ -o d60fbeed6db32865a1f01bb9e485755f085f51c1
```

`-u` is remote path, where .git folder exists `-t` is path to local folder with dummy Git repository and where blob content (files) are saved with their real names (`cd /path/to/temp/folder && git init`) `-o` is a hash of particular Git object to download

> Source: PayloadAllTheThings

---

## Gitrob

> Gitrob is a tool to help find potentially sensitive files pushed to public repositories on Github. Gitrob will clone repositories belonging to a user or organization down to a configurable depth and iterate through the commit history and flag files that match signatures for potentially sensitive files.

```powershell
go get github.com/michenriksen/gitrob # https://github.com/michenriksen/gitrob export GITROB_ACCESS_TOKEN=deadbeefdeadbeefdeadbeefdeadbeefdeadbeef gitrob [options] target [target2] ... [targetN]
```

> Source: PayloadAllTheThings

---

## Yar

> Searches through users/organizations git repositories for secrets either by regex, entropy or both. Inspired by the infamous truffleHog.

```powershell
go get github.com/nielsing/yar # https://github.com/nielsing/yar yar -o orgname --both
```

> Source: PayloadAllTheThings

---

## noseyparker

> [praetorian-inc/noseyparker](https://github.com/praetorian-inc/noseyparker) - Nosey Parker is a command-line tool that finds secrets and sensitive information in textual data and Git history.

```ps1
git clone https://github.com/trufflesecurity/test_keys docker run -v "$PWD":/scan ghcr.io/praetorian-inc/noseyparker:latest scan --datastore datastore.np ./test_keys/ docker run -v "$PWD":/scan ghcr.io/praetorian-inc/noseyparker:latest report --color always noseyparker scan --datastore np.noseyparker --git-url https://github.com/praetorian-inc/noseyparker noseyparker scan --datastore np.noseyparker --github-user octocat
```

> Source: PayloadAllTheThings

---

## trufflehog

> Searches through git repositories for high entropy strings and secrets, digging deep into commit history.

```powershell
pip install truffleHog truffleHog --regex --entropy=False https://github.com/trufflesecurity/trufflehog.git
```

> Source: PayloadAllTheThings

---

## Mercurial

> Mercurial (also known as hg from the chemical symbol for mercury) is a distributed version control system (DVCS) designed for efficiency and scalability. Developed by Matt Mackall and first released in 2005, Mercurial is known for its speed, simplicity, and ability to handle large codebases.

> Source: PayloadAllTheThings

---

## rip-hg.pl

* [kost/dvcs-ripper/master/rip-hg.pl](https://raw.githubusercontent.com/kost/dvcs-ripper/master/rip-hg.pl) - Rip web accessible (distributed) version control systems: SVN/GIT/HG...

```powershell
docker run --rm -it -v /path/to/host/work:/work:rw k0st/alpine-dvcs-ripper rip-hg.pl -v -u
```

> Source: PayloadAllTheThings

---

## Insecure Source Code Management

> Insecure Source Code Management (SCM) can lead to several critical vulnerabilities in web applications and services. Developers often rely on SCM systems like Git and Subversion (SVN) to manage their source code versions. However, poor security practices, such as leaving .git and .svn folders in production environments exposed to the internet, can pose significant risks.

> Source: PayloadAllTheThings

---

## Insecure Source Code Management — Methodology

Exposing the version control system folders on a web server can lead to severe security risks, including: * **Source Code Leaks** : Attackers can download the entire source code repository, gaining access to the application's logic. * **Sensitive Information Exposure** : Embedded secrets, configuration files, and credentials might be present within the codebase. * **Commit History Exposure** : Attackers can view past changes, revealing sensitive information that might have been previously exposed and later mitigated. The first step is to gather information about the target application. This can be done using various web reconnaissance tools and techniques. * **Manual Inspection** : Check URLs manually by navigating to common SCM paths. * Git: `http://target.com/.git/` * SVN: `http://target.com/.svn/` * **Automated Tools** : Refer to the page related to the specific technology. Once a potential SCM folder is identified, check the HTTP response codes and contents. You might need to bypass `.htaccess` or Reverse Proxy rules. The NGINX rule below returns a `403 (Forbidden)` response instead of `404 (Not Found)` when hitting the `/.git` endpoint.

```ps1
location /.git { deny all; }
```

…

> Source: PayloadAllTheThings

---

## Subversion

> Subversion (often abbreviated as SVN) is a centralized version control system (VCS) that has been widely used in the software development industry. Originally developed by CollabNet Inc. in 2000, Subversion was designed to be an improved version of CVS (Concurrent Versions System) and has since gained significant traction for its robustness and reliability.

> Source: PayloadAllTheThings

---

## Subversion — Tools

* [anantshri/svn-extractor](https://github.com/anantshri/svn-extractor) - Simple script to extract all web resources by means of .SVN folder exposed over network.

```powershell
python svn-extractor.py --url "url with .svn available"
```

> Source: PayloadAllTheThings
