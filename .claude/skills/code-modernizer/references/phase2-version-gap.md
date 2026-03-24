# Phase 2: Version Gap Analysis

## Objective

For every versioned component detected in Phase 1, determine how far behind the current version
is from the latest stable release. Produce a version gap matrix that makes the scope of the
upgrade immediately visible.

## Procedure

### Step 1: Catalog All Versioned Components

From the Phase 1 repo profile, build a list of every component that has a version:

- **Runtime/SDK** (e.g., Node.js 16, Python 3.8, .NET 6, Go 1.19, Ruby 3.1)
- **Core framework** (e.g., React 17, Django 3.2, Rails 6.1, Spring Boot 2.7)
- **Direct dependencies** (everything in the manifest file — `package.json`, `requirements.txt`, `Cargo.toml`, etc.)
- **Dev dependencies** (test runners, linters, build tools — listed separately)
- **Container base image version** (if Dockerized)
- **CI/CD tool versions** (e.g., actions/setup-node@v3)

### Step 2: Determine Latest Stable Versions

For each component, identify the **latest stable/LTS release**. Stable means:

- Not a release candidate (`-rc`), alpha (`-alpha`), beta (`-beta`), or nightly
- Not a pre-release (semver with pre-release identifiers)
- For runtimes with LTS tracks (Node.js, .NET, Java), prefer the latest LTS unless the
  user explicitly wants the latest current/STS release

Sources for version lookup (use whichever is appropriate for the ecosystem):

- Package registry APIs (npm registry, PyPI, crates.io, NuGet, Maven Central, RubyGems)
- Official release pages and changelogs
- Runtime download pages (nodejs.org, python.org, dotnet.microsoft.com)
- `npm outdated`, `pip list --outdated`, `composer outdated`, `cargo outdated` (if runnable)

If web search or registry access is not available, state clearly that the latest versions
need to be verified by the user and mark the column as "needs verification."

### Step 3: Classify the Version Distance

For each component, classify the gap:

| Classification     | Meaning                                                    |
|--------------------|------------------------------------------------------------|
| **Current**        | Already on latest stable                                   |
| **Patch behind**   | Same major.minor, behind on patch (e.g., 3.2.1 → 3.2.5)  |
| **Minor behind**   | Same major, behind on minor (e.g., 3.2 → 3.4)             |
| **Major behind**   | Behind by one or more major versions (e.g., 3.x → 4.x)    |
| **EOL**            | Current version is end-of-life or end-of-support           |
| **Abandoned**      | No release in 24+ months, appears unmaintained             |

### Step 4: Flag Special Conditions

For each component, note:

- **EOL date** — if the current version has a known EOL date, state it
- **Major version boundary** — crossing a major version almost always means breaking changes
- **Multiple major jumps** — if 2+ major versions behind, note whether incremental stepping
  is recommended (e.g., React 16 → 17 → 18, not 16 → 18 directly)
- **Pinned version** — if the manifest pins an exact version (no range), this was likely
  intentional — flag for the user to investigate why
- **Version conflicts** — if two dependencies require incompatible versions of a shared
  transitive dependency in the target version, flag this

### Step 5: Produce the Version Gap Matrix

Output a table with columns:

```
| Component          | Type       | Current Version | Latest Stable | Gap Class    | EOL?  | Notes                          |
|--------------------|------------|-----------------|---------------|--------------|-------|--------------------------------|
| Node.js            | Runtime    | 16.20.2         | 22.x LTS      | Major behind | Yes   | Node 16 EOL Sep 2023           |
| React              | Framework  | 17.0.2          | 19.x          | Major behind | No    | Incremental 17→18→19 advised   |
| express            | Dependency | 4.18.2          | 4.21.0        | Minor behind | No    |                                |
| lodash             | Dependency | 4.17.21         | 4.17.21       | Current      | No    |                                |
| webpack            | Dev dep    | 4.46.0          | 5.x           | Major behind | No    | Plugin compatibility check req |
| jest               | Dev dep    | 27.5.1          | 30.x          | Major behind | No    |                                |
```

Sort the table: EOL items first, then by gap class (Major → Minor → Patch → Current).

This matrix is the primary input for Phase 3 (breaking changes) and Phase 5 (risk classification).
