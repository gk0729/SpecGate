# Tree Logic + Contract-Driven Development (Complete Workflow)

Version: v1.0.0  
Status: Process Standard

---

## 1. Objective

This workflow helps non-programmers build software with AI in a stable and low-error way.

Core approach:

1. Build a capability tree from `primitives_normalized.csv` + `programming_primitives.csv` (structure correctness).
2. Lock I/O, errors, and versioning with interface contracts (contract correctness).
3. Start AI coding only after structure + contracts pass checks (implementation correctness).

---

## 2. Three-Layer Method

### 2.1 Structure Layer (Tree Logic)

Inputs:

- `primitives_normalized.csv`
- `programming_primitives.csv`

Outputs:

- `tree.json`
- `dependency_edges.json`
- `unmapped.csv`

Rules:

1. `normalize_key` MUST be the unique primitive ID.
2. Main tree MUST keep parent-child only.
3. `can_be_derived_from` MUST be represented as dependency edges.
4. Unmatched items MUST be listed in `unmapped.csv`.

### 2.2 Contract Layer (Contract-Driven)

Inputs:

- validated tree and dependency graph
- SpecGate interface standards

Outputs:

- `contracts/*.yaml`
- `error-codes.md`
- `compatibility.md`

Rules:

1. Each node MUST define: input, output, preconditions, postconditions, error codes.
2. External interfaces MUST include version and deprecation policy.
3. Coding MUST NOT start before contracts are complete.

### 2.3 Implementation Layer (AI Coding)

Input:

- validated structure + contracts

Output:

- code, tests, docs, change records

Rules:

1. AI MUST implement by contracts and MUST NOT invent public interfaces.
2. Each PR SHOULD deliver one minimal feature unit.
3. Changes MUST NOT be merged if acceptance gates fail.

---

## 3. Standard Workflow (Phase 0-6)

## Phase 0: Task Definition

- Output: `task.md`
- Required fields: goals, scope, non-goals, success criteria.

## Phase 1: Tree Construction

- Output: `tree.json`, `dependency_edges.json`, `unmapped.csv`
- Gate:
  - Coverage SHOULD be ≥ 95%
  - dependency graph MUST be acyclic

## Phase 2: Contract Modeling

- Output: `contracts/*.yaml`, `error-codes.md`
- Gate:
  - all nodes MUST have I/O definitions
  - error codes MUST be unique

## Phase 3: Test-First

- Output: `tests/contract`, `tests/integration`
- Gate:
  - contract tests MUST pass first
  - at least one end-to-end scenario test

## Phase 4: AI Implementation

- Output: module code + docs
- Gate:
  - no unauthorized interface changes
  - each change must map to contract nodes

## Phase 5: Review and Scoring

- Suggested dual-AI setup:
  - AI-A generates
  - AI-B reviews
- Scoring dimensions: contract conformance, logic correctness, test coverage, maintainability.
- Gate: scores below 90 SHOULD be reworked; critical modules may require 100.

## Phase 6: Release

- Output: tag, release notes, migration guide (if breaking changes exist).

---

## 4. Reusable Prompt Templates

## 4.1 Generator AI

Implement strictly according to repository contracts; do not invent public interfaces.  
First output assumptions and acceptance checklist, then write code.  
Always include changed files, test method, risks, and rollback plan.

## 4.2 Reviewer AI

Review in this order:  
1) contract I/O and error code conformance  
2) compatibility impact  
3) test coverage for happy path and failure path  
4) unauthorized interface changes  
Finally output a 0-100 score and required fixes.

---

## 5. Minimal Acceptance Checklist

- [ ] Tree and dependency edges are built and acyclic
- [ ] Unmapped list is reviewed
- [ ] Every node has contract I/O + error codes
- [ ] Contract and integration tests pass
- [ ] PR includes compatibility assessment
- [ ] Version and release notes are updated

---

## 6. Common Failure Modes and Fixes

1. Coding before contracts  
   - Fix: enforce phase gates; block Phase 4 until contracts pass.
2. Tree-contract drift  
   - Fix: require synchronized updates to `tree.json` and `contracts` in PR.
3. Syntax-only validation  
   - Fix: add end-to-end and fault-injection tests.

---

## 7. Suggested Success Metrics

1. Reduced time-to-first-pass (TTFP)
2. Reduced integration defects
3. Reduced rework loops per feature

If all three improve for two consecutive iterations, treat the process as effective.
