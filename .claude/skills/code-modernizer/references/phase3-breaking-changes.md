# Phase 3: Breaking Change & Deprecation Audit

## Objective

For each version gap identified in Phase 2 that crosses a minor or major boundary, catalog
the specific breaking changes, deprecated APIs, removed features, and behavioral changes
that affect this codebase. Ground every finding in actual code patterns found in the repo.

## Procedure

### Step 1: Prioritize What to Audit

Not every version gap needs a deep audit. Focus effort where it matters:

- **Major version jumps in runtime/framework** → Full audit (these have the most breakage)
- **Major version jumps in heavily-used dependencies** → Full audit
- **Minor version jumps** → Scan for deprecation warnings and known behavioral changes
- **Patch-only gaps** → Skip (patches are backward-compatible by semver convention)
- **Dev dependencies** → Lighter audit (only matters for build/test, not production)

### Step 2: Gather Migration Guides & Changelogs

For each component requiring audit, locate:

1. **Official migration guide** (e.g., React 17→18 migration guide, Django 3.2→4.0 release notes)
2. **CHANGELOG or release notes** for every version between current and target
3. **Deprecation lists** published by the maintainers

If web search is available, search for `[component] [current_version] to [target_version] migration guide`
and `[component] [target_version] breaking changes`.

If web search is unavailable, note which migration guides the user should consult and proceed
with what can be determined from the codebase alone (e.g., scanning for known deprecated patterns).

### Step 3: Scan the Codebase for Affected Patterns

For each breaking change or deprecation from the migration guide, search the repo for usage:

```
Approach:
1. Identify the deprecated/removed API, pattern, or configuration key
2. Search the codebase using grep, ripgrep, or AST-aware search for occurrences
3. Record: file path, line number(s), how many occurrences, and the specific usage pattern
4. If zero occurrences found, the breaking change does not affect this repo — skip it
```

Only include findings that have actual matches in the codebase. A modernization plan filled
with theoretical breaking changes that don't apply is noise.

### Step 4: Classify Each Finding

For each confirmed finding, record:

| Field               | Description                                                    |
|---------------------|----------------------------------------------------------------|
| **Component**       | Which dependency/runtime this affects                          |
| **Change Type**     | `removed_api` / `deprecated_api` / `behavioral_change` / `config_change` / `default_change` / `security_change` |
| **Description**     | What changed, in one sentence                                  |
| **Affected Files**  | List of files and line numbers where this pattern is used      |
| **Occurrence Count**| How many times this pattern appears in the codebase            |
| **Severity**        | `compile_error` (won't build), `runtime_error` (will crash), `silent_behavior_change` (works but differently), `warning` (deprecated but functional) |
| **Fix Complexity**  | `trivial` (find-and-replace), `moderate` (requires understanding context), `complex` (architectural change needed) |
| **Automatable**     | Yes / Partially / No                                           |

### Step 5: Identify Behavioral Changes (The Subtle Ones)

These are the most dangerous because they don't cause errors — the code runs but does
something different. Common categories:

- **Serialization format changes** (e.g., date format, null handling, property naming)
- **Default value changes** (e.g., timeouts, buffer sizes, encoding)
- **Error handling changes** (e.g., what throws vs returns null, error message format)
- **Sorting/ordering changes** (e.g., stable vs unstable sort, iteration order)
- **Security default changes** (e.g., stricter CORS, TLS version floor, cookie settings)
- **Concurrency/async behavior changes** (e.g., task scheduling, promise resolution order)

For each behavioral change, note what test would catch it. If no existing test covers
the affected code path, flag this for the validation strategy in Phase 7.

### Step 6: Produce the Breaking Changes Report

Organize findings by component, sorted by severity:

```
### [Component Name]: [Current Version] → [Target Version]

#### Compile-Breaking Changes
1. **[API/pattern name]** — [description]
   - Files: `src/auth/handler.js:42`, `src/auth/handler.js:87`
   - Occurrences: 2
   - Fix: [what to do]
   - Complexity: trivial | moderate | complex
   - Automatable: yes | partially | no

#### Runtime-Breaking Changes
...

#### Silent Behavioral Changes
...

#### Deprecation Warnings (functional but flagged)
...
```

If a component has zero findings, state explicitly: "[Component]: No breaking changes affect this codebase."
This is useful information — it tells the user that dependency can be bumped with confidence.
