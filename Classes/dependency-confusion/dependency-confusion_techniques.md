# Dependency Confusion — Techniques

3 step-by-step write-ups.

## Dependency Confusion Explained: How a Missing NPM Package Becomes Remote Code Execution

**Target:** Frontegg (bug bounty program)

**Severity/Bounty:** Low (validated)

1. Found a reference to the npm package name frontegg-angular-sanity-check in the target's dependency metadata (public package.json/lockfile) while reviewing the project.
2. Ran npm view frontegg-angular-sanity-check against the public registry; it returned a 404 "is not in the npm registry", so the public namespace was unclaimed.
3. Published a package under that exact name at version 0.0.1 with a postinstall script that runs node index.js.
4. Wrote index.js to make a single HTTPS GET to an oastify collaborator URL as the payload, so any install would prove execution without reading or exfiltrating data.
5. Submitted the report; triage validated the finding but rated it Low because the production build did not resolve the name, while a developer npm install or an unscoped CI install would execute the postinstall script.

Root cause: an internal package name referenced in dependency metadata was never published publicly, so the package manager's fallback to the public registry let anyone claim the name and run install-time code.

> Source: https://medium.com/@vigneshkumaroffsec/dependency-confusion-explained-how-a-missing-npm-package-becomes-remote-code-execution-bba0fa514e49

---

## Source-map recovery exposed a private npm package name, and publishing it publicly executed code in CI ($5,000)

**Target:** Private HackerOne program - custom auth portal (redacted)

**Severity/Bounty:** $5,000 (maximum bounty, triaged in 30 minutes)

1. Fetch the production bundle `app.[hash].js` and look for its source map (`app.[hash].js.map` next to it, or a `sourceMappingURL` comment).
2. Reconstruct the original front-end tree with sourcemapper: `sourcemapper -url https://target/static/app.js.map -output src/`.
3. Read the reconstructed import/require statements. One referenced a package name that looked internal and was not published on the public registry.
4. Confirm the collision: `curl https://registry.npmjs.org/<name>` returns 404 (unclaimed) while the app's APK/bundle clearly depends on it.
5. Only where the program permits supply-chain testing: publish a package under that exact name whose `preinstall`/`postinstall` script beacons to Collaborator (`curl https://<collab>/$(hostname)`), with the user approving registration/squatting first.
6. The target's build system resolved the public package on the next CI run and executed the hook - Collaborator hit from build infrastructure, and data pulled from the build environment proved code execution.
7. Report the internal package name, the source-map disclosure and the execution proof; triaged in 30 minutes and paid the max bounty.
Root cause: The production JavaScript bundle shipped a source map that reconstructed the front end's imports, exposing an internal npm package name that was never reserved on the public registry, so an attacker could publish a package with that name and have the build system install and execute it.

> Source: https://chevonphillip.medium.com/rce-due-to-dependency-confusion-5000-bounty-fd1b294d645f

---

## RCE via npm dependency confusion on a private package name

**Target:** private program

**Severity/Bounty:** Critical (as stated)

1. Identify an internal/private dependency the target imports that is NOT published on the public npm registry.
2. Publish a package with the same name to public npm, containing a reverse shell and mimicking the structure of the legitimate private dependency.
3. When the target's build/update flow resolves dependencies, npm installs the public attacker package instead of the intended private one.
4. The package code executes in the target's environment - remote code execution.

Root cause: Package resolution prefers the public registry for a name that only exists privately - no namespace scoping or registry pinning on the target's side.

> Source: https://snip3rgg.medium.com/how-i-discovered-my-first-critical-vulnerability-in-my-bug-bounty-career-cf0e048d14cb
