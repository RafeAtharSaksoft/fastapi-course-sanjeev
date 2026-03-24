# Phase 7: Validation Strategy

## Objective

For each phase in the modernization roadmap, define exactly what "done and safe" looks like.
Without a validation strategy, upgrades are guesswork — you change code and hope nothing broke.
This phase turns hope into evidence.

## Validation Layers

Every roadmap phase should be validated across five layers. Not all layers apply to every
phase — use what's relevant.

### Layer 1: Compilation / Build Verification

**What:** The codebase compiles, transpiles, or interprets without errors or new warnings.

**How:**
- Run the full build command (`npm run build`, `dotnet build`, `cargo build`, `make`, etc.)
- Compare compiler/build warnings before and after — new warnings are signals
- For interpreted languages (Python, Ruby, PHP), run syntax checking or import verification
- Check that all build artifacts are produced (bundles, binaries, containers)

**Pass Criteria:**
- Zero new compilation errors
- New warnings documented and triaged (some may be acceptable, none should be ignored)
- Build artifacts match expected output structure

### Layer 2: Automated Test Suite

**What:** The existing test suite passes at the same rate as before the upgrade.

**How:**
- Run the full test suite: unit, integration, and end-to-end
- Compare results against the pre-upgrade baseline captured before Phase 0
- Any test that passed before and fails now is a regression — investigate, don't skip
- Any test that was skipped/disabled before is not a new regression (but note it)

**Pass Criteria:**
- Test pass rate ≥ pre-upgrade baseline
- Zero new test failures that aren't explained by intentional behavioral changes
- Any intentionally changed behavior has its test updated (not just disabled)

**If no test suite exists:**
- This should have been flagged as Critical in Phase 5 and addressed in Phase 0
- At minimum, run smoke tests (see Layer 4) for each phase

### Layer 3: Performance Baseline Comparison

**What:** The application performs at least as well as before the upgrade under load.

**How:**
- Run the same performance/load tests used before the upgrade
- Compare key metrics: response time (p50, p95, p99), throughput, memory usage, CPU usage
- For batch processes: compare execution time and resource consumption
- For frontends: compare bundle size, Lighthouse scores, time-to-interactive

**Pass Criteria:**
- No metric degrades by more than 10% without a documented explanation
- Memory leaks or growing resource consumption identified and flagged
- If performance improves, document it — this is a selling point for the upgrade

**When to apply:**
- Always for Phase 1 (runtime upgrade) and Phase 2 (framework upgrade)
- For other phases, apply if the changed component is in a hot path
- Can be skipped for Phase 5 (build tooling) and Phase 6 (hygiene) unless build time matters

### Layer 4: Smoke Testing Critical Paths

**What:** The application's most important user-facing flows work correctly end-to-end.

**How:**
Define a smoke test checklist covering the application's critical paths. These are flows that,
if broken, would constitute a production incident:

- User authentication (login, logout, token refresh)
- Primary data read path (the main thing users look at)
- Primary data write path (the main thing users create/update)
- Payment or transaction flow (if applicable)
- API health/readiness endpoints
- Background job execution (if applicable)
- File upload/download (if applicable)

For each critical path:
1. Execute the flow manually or via automation
2. Verify the outcome matches expected behavior
3. Check logs for errors, warnings, or unexpected stack traces
4. Verify data integrity (what was written can be read back correctly)

**Pass Criteria:**
- All critical paths complete successfully
- No new errors or warnings in logs during execution
- Data integrity confirmed

### Layer 5: Security Scan

**What:** The upgraded codebase has no new security vulnerabilities introduced by the upgrade.

**How:**
- Run dependency audit: `npm audit`, `pip-audit`, `cargo audit`, etc.
- Run SAST (Static Application Security Testing) if available
- Verify TLS/crypto configuration hasn't regressed
- Check that auth middleware, CORS, CSP, and security headers are intact
- Verify secrets/credentials handling is unchanged

**Pass Criteria:**
- No new vulnerabilities introduced (pre-existing ones are separate concerns)
- Security configuration verified against pre-upgrade state
- Audit tool output reviewed and documented

## Per-Phase Validation Matrix

Map which validation layers apply to each roadmap phase:

```
| Roadmap Phase              | Build | Tests | Perf  | Smoke | Security |
|----------------------------|-------|-------|-------|-------|----------|
| Phase 0: Prerequisites     | ✓     | ✓*    | —     | —     | —        |
| Phase 1: Runtime Upgrade   | ✓     | ✓     | ✓     | ✓     | ✓        |
| Phase 2: Framework Upgrade | ✓     | ✓     | ✓     | ✓     | ✓        |
| Phase 3: Critical Dep Fix  | ✓     | ✓     | △     | ✓     | ✓        |
| Phase 4: Dep Upgrades      | ✓     | ✓     | △     | △     | ✓        |
| Phase 5: Build & CI/CD     | ✓     | ✓     | —     | —     | △        |
| Phase 6: Hygiene           | ✓     | ✓     | —     | —     | —        |

✓ = Required   △ = If relevant   — = Not needed   * = Establishing baseline
```

## Rollback Plan

For each phase, define the rollback procedure:

1. **What to revert:** Git branch/commit to roll back to
2. **Database state:** Whether any migrations were run that need reversal
3. **Infrastructure:** Whether any infra changes (container images, CI config) need reversal
4. **Data compatibility:** Whether the upgraded version wrote data in a format the old version can't read (this is the hardest rollback problem — flag it early)
5. **Time to rollback:** Estimated time to execute the rollback procedure

The rollback plan should be tested before the upgrade begins — not discovered during an incident.

## Validation Checklist Template

For each roadmap phase, produce a checklist:

```
### Phase [N] Validation Checklist

**Pre-upgrade baseline captured:** [ ] Yes / [ ] No
**Date baseline captured:** ___

#### Build Verification
- [ ] Full build completes without errors
- [ ] No new compiler/build warnings (or new warnings triaged)
- [ ] Build artifacts produced correctly

#### Test Suite
- [ ] Full test suite executed
- [ ] Pass rate: ___% (baseline: ___%)
- [ ] New failures investigated: [list or "none"]
- [ ] Failed tests fixed or documented: [ ] Yes / [ ] N/A

#### Performance (if applicable)
- [ ] Load test executed
- [ ] p50 latency: ___ ms (baseline: ___ ms)
- [ ] p95 latency: ___ ms (baseline: ___ ms)
- [ ] Memory usage: ___ MB (baseline: ___ MB)
- [ ] Degradation > 10%: [ ] No / [ ] Yes — documented

#### Smoke Tests
- [ ] Auth flow verified
- [ ] Primary read path verified
- [ ] Primary write path verified
- [ ] [other critical paths as applicable]

#### Security
- [ ] Dependency audit clean (no new vulnerabilities)
- [ ] Security config verified against baseline
- [ ] SAST scan clean (if available)

#### Rollback
- [ ] Rollback procedure documented
- [ ] Rollback tested
- [ ] Data compatibility confirmed

**Phase [N] Sign-off:** _______ Date: _______
```
