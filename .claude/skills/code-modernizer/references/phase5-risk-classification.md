# Phase 5: Risk Classification

## Objective

Take every finding from Phases 2, 3, and 4 and classify it into a consistent risk tier.
This classification drives the prioritization and sequencing in the Phase 6 roadmap.

## Risk Tier Definitions

### Critical — Must Fix Before Any Other Upgrade Work

Items that pose an immediate security, compliance, or stability threat, or that block
all other upgrade work.

Qualifies as Critical if ANY of these are true:
- Known CVE with severity Critical or High AND actively exploited or publicly disclosed exploit
- Runtime or framework is past end-of-life AND no longer receiving security patches
- Dependency is abandoned AND has no maintained replacement AND is used in a security-sensitive path (auth, crypto, input validation)
- No test suite exists (blocks safe validation of all other changes)
- Breaking change that prevents the application from compiling or starting

### High — Fix in the First Upgrade Phase

Items that will cause failures or significant behavioral changes but don't block the
upgrade from starting.

Qualifies as High if ANY of these are true:
- Major version jump in a core dependency (framework, ORM, HTTP client)
- Runtime behavioral change affecting a frequently-used code path
- Known CVE with severity High (not yet exploited but patch available)
- Abandoned dependency with a known replacement but requires refactoring
- Transitive dependency conflict that prevents clean dependency resolution
- Serialization or data format change that could corrupt stored/transmitted data

### Medium — Fix in a Follow-Up Phase

Items that should be addressed but won't cause immediate failures.

Qualifies as Medium if ANY of these are true:
- Deprecated API still functional in the target version but flagged for future removal
- Configuration schema change (old format still works with warnings)
- Dev dependency major version jump (affects build/test, not production)
- Test framework upgrade needed to support the new runtime
- License change from permissive to a different permissive license (e.g., MIT → Apache 2.0)
- Minor version bumps in dependencies with known behavioral changes

### Low — Nice to Have / Cleanup

Items that improve codebase hygiene but carry minimal risk if deferred.

Qualifies as Low if ANY of these are true:
- Adopting new language features available in the target version (optional, not required)
- Replacing deprecated-but-functional patterns with modern equivalents for readability
- Linter/formatter rule updates for the new version's style conventions
- Updating CI/CD actions to latest versions (when current versions still work)
- Documentation updates to reflect new version patterns

## Classification Procedure

### Step 1: Enumerate All Findings

Collect every item from:
- Phase 2: Each row in the version gap matrix that is not "Current"
- Phase 3: Each breaking change, deprecation, and behavioral change finding
- Phase 4: Each dependency health issue (CVE, abandoned, license change, conflict)

Some items will appear in multiple phases (e.g., an abandoned dependency shows up in
Phase 2 as "Abandoned" and in Phase 4 with CVE details). Merge these into a single
entry with combined information.

### Step 2: Apply the Rubric

For each finding, walk through the tier definitions above. Assign the highest applicable tier.
If a finding could qualify for multiple tiers, always classify at the higher risk level.

### Step 3: Add Contextual Notes

For each classified item, add:
- **Why this tier:** One sentence explaining which criterion was met
- **Impact if deferred:** What happens if this item is not addressed in this upgrade cycle
- **Dependency chain:** Does this item block or unblock other items?

### Step 4: Produce the Risk Register

Output a table sorted by risk tier (Critical first), then by component:

```
| # | Risk Tier | Component       | Finding                              | Type              | Affected Files | Blocks/Unblocks      |
|---|-----------|-----------------|--------------------------------------|-------------------|----------------|----------------------|
| 1 | Critical  | —               | No test suite present                | Test gap          | —              | Blocks all phases    |
| 2 | Critical  | Node.js 16      | Runtime EOL, no security patches     | EOL               | Dockerfile, CI | Blocks dep upgrades  |
| 3 | High      | React 17→18     | useEffect cleanup timing changed     | Behavioral change | 14 files       | —                    |
| 4 | High      | request@2.88    | Abandoned, 2 High CVEs               | Dependency health | 6 files        | —                    |
| 5 | Medium    | webpack 4→5     | Module federation config schema      | Config change     | webpack.config  | —                    |
| 6 | Low       | —               | Adopt optional chaining syntax       | Modernization     | ~40 files      | —                    |
```

This register is the primary input for the Phase 6 roadmap. The roadmap phases should
roughly follow the risk tiers: Critical items first, then High, then Medium, then Low.
