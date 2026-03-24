---
name: code-modernizer
description: >
  Analyze any codebase and produce a comprehensive, actionable code modernization plan — covering
  runtime/framework upgrades, dependency updates, deprecated API replacement, security remediation,
  and codebase hygiene. Use this skill whenever the user mentions upgrading, updating, or modernizing
  a codebase; asks about version upgrades for any language, framework, or runtime; wants to know what
  it takes to move from an older version to a newer stable version of the same technology; asks to
  audit or assess technical debt related to outdated dependencies or deprecated patterns; or mentions
  terms like "upgrade path", "version bump", "dependency audit", "EOL migration", "modernization plan",
  "tech debt assessment", or "codebase health check". This skill is language-agnostic — it works for
  any programming language, framework, or runtime. It does NOT handle cross-language conversions
  (e.g., PHP to Python or Delphi to C#); it focuses on modernizing a codebase within its existing
  technology stack.
---

# Code Modernizer

A language-agnostic skill for producing comprehensive code modernization plans. Given a repository,
this skill guides Claude through a systematic discovery-to-roadmap process that results in a
structured, risk-classified, phased modernization plan the user can act on.

## Core Principles

1. **Scan before assuming.** Never guess the language, framework, or version. Always detect from the repo.
2. **Latest stable, not bleeding edge.** Recommend the latest stable/LTS release, not release candidates or nightly builds.
3. **Flag uncertainty.** If the impact of a breaking change is unclear, say so explicitly rather than guessing.
4. **Plan first, change never.** This skill produces a plan. It does not auto-apply code changes.
5. **Tests are the safety net.** The existing test suite is the primary mechanism for validating the upgrade. If coverage is low, the plan must address that first.
6. **Human decides.** When multiple upgrade paths or replacement libraries exist, present options with tradeoffs — do not make the choice.

---

## Workflow

Follow these seven phases in order. Complete each phase before moving to the next. After all phases,
compile the final modernization plan document.

For each phase, read the corresponding reference file from `references/` for detailed instructions:

- **Phase 1** → `references/phase1-discovery.md`
- **Phase 2** → `references/phase2-version-gap.md`
- **Phase 3** → `references/phase3-breaking-changes.md`
- **Phase 4** → `references/phase4-dependency-health.md`
- **Phase 5** → `references/phase5-risk-classification.md`
- **Phase 6** → `references/phase6-roadmap.md`
- **Phase 7** → `references/phase7-validation.md`

### Phase 1: Repository Discovery & Profiling

Scan the repository to build a complete profile of the technology stack. Identify languages,
frameworks, runtimes, package managers, build systems, test frameworks, and CI/CD configuration.
The output of this phase is a **Repo Profile** that every subsequent phase depends on.

Read `references/phase1-discovery.md` for the full detection procedure.

### Phase 2: Version Gap Analysis

For every component identified in Phase 1 — runtime, framework, and each direct dependency —
determine the current version and the latest stable version. Calculate the version distance
and flag anything that is end-of-life or end-of-support.

Read `references/phase2-version-gap.md` for the version comparison procedure.

### Phase 3: Breaking Change & Deprecation Audit

For each version gap identified in Phase 2, catalog the specific breaking changes, deprecated APIs,
removed features, and behavioral changes that affect the codebase. This is not a generic list —
it should reference actual files and patterns found in the repo.

Read `references/phase3-breaking-changes.md` for the audit procedure.

### Phase 4: Dependency Health Assessment

Evaluate the health of every direct dependency: maintenance status, known vulnerabilities,
license changes, and whether a replacement is needed. Also check for transitive dependency
conflicts the upgrade would introduce.

Read `references/phase4-dependency-health.md` for the assessment procedure.

### Phase 5: Risk Classification

Classify every finding from Phases 2–4 into risk tiers (Critical / High / Medium / Low)
using a consistent rubric. This classification drives the prioritization in the roadmap.

Read `references/phase5-risk-classification.md` for the classification rubric.

### Phase 6: Modernization Roadmap Generation

Produce an ordered, phased execution plan. Each phase groups related changes, respects
dependency ordering, and includes per-item metadata (complexity, automatability, file references).

Read `references/phase6-roadmap.md` for the roadmap structure.

### Phase 7: Validation Strategy

For each roadmap phase, define the verification criteria: what tests to run, what benchmarks
to compare, what to smoke-test, and what "done and safe" looks like.

Read `references/phase7-validation.md` for the validation procedure.

---

## Final Output

After completing all seven phases, compile the results into a single markdown document with
this structure:

```
# Code Modernization Plan: [Repository Name]

## 1. Repository Profile
   (from Phase 1)

## 2. Version Gap Matrix
   (table from Phase 2)

## 3. Breaking Changes & Deprecations
   (findings from Phase 3, organized by component)

## 4. Dependency Health Report
   (findings from Phase 4, organized by risk)

## 5. Risk Register
   (classified findings from Phase 5, table format)

## 6. Modernization Roadmap
   (phased plan from Phase 6)

## 7. Validation Checklist
   (per-phase verification from Phase 7)

## Appendix A: Detected File Inventory
   (key files referenced throughout the plan)

## Appendix B: Decision Log
   (choices the user needs to make, with options and tradeoffs)
```

Save this document as `modernization-plan.md` in the repository root or a user-specified location.

---

## Edge Cases

- **Monorepo with multiple languages/frameworks:** Run Phases 1–7 per sub-project. Produce one unified plan with clearly labeled sections per sub-project, plus a cross-cutting section for shared dependencies.
- **No lock file present:** Flag this as a risk — without pinned versions, the current dependency state is non-deterministic. Recommend generating a lock file as a prerequisite step.
- **No test suite:** Flag this as a Critical risk. The roadmap should include a "Phase 0" for writing characterization tests before any upgrade work begins.
- **Multiple viable target versions (e.g., LTS vs latest stable):** Present both options with tradeoffs in the Decision Log. Do not choose for the user.
- **Vendored or forked dependencies:** Identify these separately — they cannot be upgraded via the package manager and need manual assessment.
