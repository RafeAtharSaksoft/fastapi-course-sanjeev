# Phase 6: Modernization Roadmap Generation

## Objective

Transform the classified risk register into an ordered, phased execution plan that a
development team can follow. Each phase groups related changes, respects dependency
ordering, and includes enough detail for a developer to act on each item.

## Roadmap Structure

The roadmap consists of sequential phases. Each phase should be independently deployable
and testable — the codebase should be in a working state at the end of every phase.

### Standard Phase Ordering

The recommended sequence, adjusted based on what the risk register contains:

```
Phase 0: Prerequisites (only if needed)
  → Establish test baseline, generate lock files, fix critical blockers

Phase 1: Runtime/SDK Upgrade
  → The foundation everything else depends on

Phase 2: Core Framework Upgrade
  → The main framework the application is built on

Phase 3: Critical Dependency Remediation
  → Replace abandoned dependencies, patch critical CVEs

Phase 4: Remaining Dependency Upgrades
  → Bump all other dependencies to target versions

Phase 5: Build Tooling & CI/CD Modernization
  → Update build tools, linters, CI/CD configs, container images

Phase 6: Codebase Hygiene (optional)
  → Adopt new language idioms, remove deprecated patterns, cleanup
```

Not every project needs all phases. Omit phases that have no corresponding items in the
risk register. If the runtime is already current, skip Phase 1.

### Phase 0: Prerequisites

This phase exists only when the risk register contains Critical items that block other work.
Common Phase 0 items:

- **No test suite → Write characterization tests** for critical paths before touching anything
- **No lock file → Generate and commit one** to pin the current working state
- **Build is already broken → Fix it** before attempting upgrades
- **Multiple unresolved merge conflicts → Resolve** to establish a clean baseline

Phase 0 must be completed and verified before proceeding.

## Roadmap Item Format

Each item in a roadmap phase should include:

```
### [Item Title]

**Risk Tier:** Critical | High | Medium | Low
**Component:** [package/runtime name]
**Change:** [current version] → [target version] or [description of change]
**Affected Files:**
  - `path/to/file1.ext` (lines X–Y)
  - `path/to/file2.ext` (lines A–B)

**What to Do:**
[Specific, actionable instructions. Not "update the code" but "replace calls to
`oldApi()` with `newApi(options)` — the new API requires an options object where
the old one accepted positional arguments."]

**Complexity:** Trivial | Moderate | Complex
**Estimated Effort:** [rough T-shirt size: S/M/L/XL]
**Automatable:** Yes (find-and-replace) | Partially (template + manual review) | No

**Ordering Constraints:**
  - Depends on: [item X] (must be done first because...)
  - Unblocks: [item Y] (doing this enables...)

**Verification:**
  - [ ] Compiles without errors
  - [ ] Existing tests pass
  - [ ] [specific test or check for this item]
```

## Sequencing Rules

When ordering items within and across phases, follow these rules:

1. **Runtime before framework before dependencies.** The runtime is the foundation;
   framework depends on the runtime; other dependencies depend on both.

2. **Blocking items before blocked items.** If upgrading library A requires library B
   to be upgraded first (peer dependency), B goes first.

3. **High-occurrence items before low-occurrence items within the same phase.**
   Fixing a pattern that appears 50 times before one that appears 2 times gives
   faster feedback on whether the approach is correct.

4. **Automatable items before manual items within the same complexity tier.**
   Quick wins build momentum and reduce the surface area of remaining changes.

5. **Security fixes before feature-driven upgrades at the same risk tier.**
   CVE remediation takes priority over modernization-for-modernization's-sake.

## Incremental vs. Big-Bang Decision

For major version jumps, explicitly state whether an incremental or big-bang approach
is recommended:

**Incremental stepping** (e.g., React 16 → 17 → 18):
- Recommended when each intermediate version has a migration path
- When the codebase is large and changes are pervasive
- When the team needs to maintain a deployable main branch throughout

**Big-bang jump** (e.g., directly to the latest):
- Acceptable when the codebase is small
- When intermediate versions are EOL and provide no value as stepping stones
- When the team can dedicate a sprint to the upgrade with a feature freeze

State the recommendation and the reasoning. The user decides.

## Decision Points

Throughout the roadmap, there will be points where the user must choose between options.
Collect these into the Decision Log (Appendix B of the final plan):

- Which replacement library to adopt for an abandoned dependency
- Whether to take the incremental or big-bang path
- Whether to target LTS or latest stable
- Whether to invest in writing tests before upgrading (Phase 0) or accept the risk
- Whether to defer Low-priority items to a future cycle

For each decision, present the options, the tradeoffs, and a recommendation with reasoning.
Mark which roadmap items are blocked by the decision.

## Effort Summary

At the end of the roadmap, include a summary table:

```
| Phase   | Title                        | Items | Complexity | Est. Effort | Risk Addressed |
|---------|------------------------------|-------|------------|-------------|----------------|
| Phase 0 | Prerequisites                | 2     | Moderate   | M           | Critical       |
| Phase 1 | Runtime Upgrade              | 1     | Complex    | L           | Critical       |
| Phase 2 | Framework Upgrade            | 3     | Complex    | XL          | High           |
| Phase 3 | Critical Dep Remediation     | 4     | Moderate   | L           | Critical/High  |
| Phase 4 | Dependency Upgrades          | 12    | Trivial–Mod| M           | Medium         |
| Phase 5 | Build & CI/CD                | 3     | Trivial    | S           | Medium         |
| Phase 6 | Codebase Hygiene             | 6     | Trivial    | S           | Low            |
|         | **Total**                    | **31**|            |             |                |
```

This gives the user a bird's-eye view of the upgrade scope before diving into details.
