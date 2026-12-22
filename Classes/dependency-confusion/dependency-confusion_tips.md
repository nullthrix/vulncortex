# Dependency Confusion — Tips

3 tips, payloads and methodology notes.

## Dependency Confusion

> A dependency confusion attack or supply chain substitution attack occurs when a software installer script is tricked into pulling a malicious code file from a public repository instead of the intended file of the same name from an internal repository.

> Source: PayloadAllTheThings

---

## Dependency Confusion — Methodology

Look for `npm`, `pip`, `gem` packages, the methodology is the same : you register a public package with the same name of private one used by the company and then you wait for it to be used. * **DockerHub**: Dockerfile image * **JavaScript** (npm): package.json * **MVN** (maven): pom.xml * **PHP** (composer): composer.json * **Python** (pypi): requirements.txt

> Source: PayloadAllTheThings

---

## GraphQL introspection as the internal-package-name discovery source for dependency confusion - schema fields (packages, module lists, serverVersion metadata) leak scoped internal names, then the public-registry collision check decides claimability

Live dependency confusion on a GraphQL-based web app (target redacted, Bugcrowd; OAST beacon confirmed the internal build executed the planted package - RCE in CI/CD). THE INCREMENT - the DISCOVERY lane: the prerequisite for dependency confusion is learning the victim's INTERNAL package names, and the usual sources (JS bundles, package.json, lockfiles, .npmrc) miss server-side-only packages. GraphQL INTROSPESSION exposes them: internal query types carrying packages / dependencies / module fields (and metadata like serverVersion, build info) enumerate the scoped internal package names the backend resolves (@company/target-module-* shapes). THE CHAIN: (1) run introspection, harvest every package-shaped field value; (2) collision check per name against the public registry (npm view / registry.npmjs.org/<name> - 404 = unclaimed, claimable); (3) publish a higher-versioned package with the same scoped name carrying a postinstall OAST beacon (interactsh/oast.fun class); (4) beacon fires = the internal build resolved and executed attacker code. Passive-only rule for OUR testing: the collision check is a read-only GET; NEVER register/squat a name without explicit user sign-off (standing workspace rule). Battery addition: on any GraphQL target with introspection enabled, sweep schema fields for package/module/dependency/serverVersion metadata BEFORE concluding there are no internal names to confuse.

> Source: https://sanaullahamankorai.medium.com/how-i-discovered-a-live-dependency-confusion-vulnerability-in-a-graphql-based-web-application-13cc3382e671
