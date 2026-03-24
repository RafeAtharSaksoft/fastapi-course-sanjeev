# Phase 4: Dependency Health Assessment

## Objective

Evaluate the health of every direct dependency beyond just version numbers. A dependency
can be on the latest version and still be a risk if it's unmaintained, has known
vulnerabilities, or has changed its license.

## Procedure

### Step 1: Build the Dependency Inventory

From the Phase 1 repo profile, list every direct dependency (production and dev) with:

- Package name
- Current version (from manifest)
- Resolved version (from lock file, if available)
- Whether it's a production or dev dependency

### Step 2: Assess Maintenance Status

For each dependency, determine its maintenance health. Signals to look for:

| Signal                         | Healthy                | Concerning             | Abandoned             |
|--------------------------------|------------------------|------------------------|-----------------------|
| Last release date              | Within 12 months       | 12–24 months ago       | 24+ months ago        |
| Open issues / PRs              | Actively triaged       | Piling up, no response | Hundreds, no activity |
| Maintainer count               | Multiple active        | Single maintainer      | None active           |
| Deprecation notice             | None                   | Soft deprecation       | Hard deprecated       |
| Archived repository            | No                     | —                      | Yes                   |

If web search is available, check the package's repository page and registry page for these signals.

If web search is unavailable, flag dependencies for the user to verify and proceed with
what can be inferred from the codebase (e.g., if a dependency has a deprecation notice in
its README that's bundled in `node_modules/` or similar).

Classification:
- **Actively maintained** — regular releases, responsive maintainers
- **Maintenance mode** — stable but no new features, only critical fixes
- **At risk** — single maintainer, infrequent releases, growing issue backlog
- **Abandoned** — no activity for 24+ months, archived, or formally deprecated
- **Forked** — the repo uses a fork, not the upstream package

### Step 3: Check for Known Vulnerabilities

Scan for known CVEs and security advisories:

- Use ecosystem-native audit tools if available:
  - `npm audit` / `yarn audit` / `pnpm audit`
  - `pip-audit` / `safety check`
  - `composer audit`
  - `cargo audit`
  - `bundler-audit`
  - `dotnet list package --vulnerable`
- Check advisory databases: GitHub Advisory Database, NVD, Snyk DB
- If tooling is not runnable, search for `[package-name] CVE` or `[package-name] vulnerability`

For each vulnerability found, record:
- CVE ID (if assigned)
- Severity (Critical / High / Medium / Low from CVSS or advisory)
- Affected version range
- Whether the target upgrade version resolves it
- Whether a patch is available without a major version bump

### Step 4: Check for License Changes

Compare the license of the current version against the target version. License changes
between versions are rare but can have significant legal implications:

- Look at the `LICENSE` file, `package.json` `license` field, or equivalent in the registry
- Flag any change from permissive → copyleft (e.g., MIT → GPL)
- Flag any change from open source → commercial/proprietary
- Flag any addition of usage restrictions or CLA requirements
- If no change, note "License unchanged" — this is useful confirmation

### Step 5: Identify Replacement Candidates for Unhealthy Dependencies

For any dependency classified as "Abandoned" or "At risk," identify potential replacements:

- Is there an official successor? (e.g., `request` → `got` or `node-fetch` in Node.js)
- Is there a maintained fork?
- Is there an alternative with equivalent functionality?

For each replacement candidate, note:
- Package name and current stable version
- How widely adopted it is (weekly downloads, GitHub stars — rough signals, not definitive)
- API compatibility with the current dependency (drop-in vs. requires refactoring)
- Any functionality gaps compared to the current dependency

Present options — do not choose. The user decides which replacement to adopt.

### Step 6: Check for Transitive Dependency Conflicts

When upgrading direct dependencies, their transitive dependencies may conflict:

- Two direct dependencies may require incompatible versions of a shared transitive dep
- The target version of a dependency may pull in a transitive dep with a known vulnerability
- Peer dependency requirements may not be satisfiable with the target versions

Check for these by:
- Examining peer dependency declarations in the target versions
- Running `npm ls` / `pip check` / equivalent if possible
- Reviewing the lock file for version resolution conflicts

### Step 7: Produce the Dependency Health Report

For each dependency, output a row:

```
| Package         | Current | Target  | Status           | CVEs   | License Change | Action Needed          |
|-----------------|---------|---------|------------------|--------|----------------|------------------------|
| express         | 4.18.2  | 4.21.0  | Active           | 0      | None           | Bump version           |
| lodash          | 4.17.21 | 4.17.21 | Maintenance mode | 0      | None           | None (current)         |
| request         | 2.88.2  | —       | Abandoned        | 2 High | N/A            | Replace (see options)  |
| left-pad        | 1.3.0   | 1.3.0   | Abandoned        | 0      | None           | Inline or replace      |
| passport-oauth2 | 1.6.1   | 1.8.0   | Active           | 1 Med  | None           | Bump version (fixes CVE)|
```

Follow the table with a detailed section for each dependency that requires action (replacement
candidates, conflict details, vulnerability specifics).

Separate production dependencies from dev dependencies — production carries higher risk.
