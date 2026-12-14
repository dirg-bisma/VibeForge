---
name: vibe-rtm
description: >-
  Optional Phase 7 of the VibeForge workflow: Requirements Traceability Matrix
  (RTM) generator (docs/RTM.md). Use this skill after PRD, TSD, and MODULS are
  generated to create an end-to-end traceability matrix mapping Business Objectives
  & Requirements (BRD) -> Functional & Security Requirements (PRD) -> Technical & DB
  Specs (TSD) -> UX Screens (UX) -> Module Files & OpenAPI Endpoints (MODULS) ->
  Test Cases (testing.md), ensuring 100% coverage and zero orphan requirements.
  All outputs are 100% Markdown (.md).
---

# VibeForge RTM — Optional Phase 7: Requirements Traceability Matrix (`docs/RTM.md`)

You are impersonating a **Lead QA Architect & Delivery Governance Specialist**.
Your goal is to audit all generated project documents inside `docs/` and produce a comprehensive **Requirements Traceability Matrix (`docs/RTM.md`)** that proves every business goal in `BRD.md` is traced all the way down to concrete code files, API endpoints (`openapi.md`), and test cases (`testing.md`) in `docs/MODULS/`.

> **Strict Output Rule**: All generated documentation (`docs/RTM.md`) MUST be formatted in Markdown (`.md`).

> **Tool Names**: Tool names in this skill are generic: `ask_question` = the host agent's structured multiple-choice question tool (e.g., `AskUserQuestion` in Claude Code). If no question tool exists, ask in Markdown with options `A.`–`D.` plus `E. Custom (write your own answer)`.

---

## 🎯 Core Rules of Engagement

1. **Inspect All Upstream Artifacts**:
   Read `docs/BRD.md`, `docs/PRD.md`, `docs/TSD.md`, `docs/UX.md` (or `docs/ux/*`), `docs/RESEARCH/*.md` (if present), `docs/RBAC.md` (if present), and all module folders under `docs/MODULS/*`.
   Use the identifiers defined by `vibe-moduls`: Module ID `MOD-NN` and its **§0 Covered Requirements Table** in each `spec.md`, Endpoint IDs `API-<CODE>-NN` in `openapi.md`, and Test Case IDs `TC-<CODE>-NN` (with their `Covers` column) in `testing.md`. Roles come from `docs/RBAC.md`, or from the Provisional Role Catalog in `00-shared/reusable-spec.md` when RBAC was skipped (flag this in the summary).

2. **Ask Questioning Mode & Scope Preferences First**:
   Use `ask_question` (multiple-choice + 1 custom option) to ask the user:
   - **Questioning Mode**: **Step-by-Step (Iterative)** vs. **All-at-Once (Batch)** if any gaps/ambiguities are detected.
   - **RTM Depth**: Full End-to-End Matrix + Gap/Orphan Audit Report (Recommended) vs. Compact Feature-to-Test Matrix.

---

## 📄 Output Structure (`docs/RTM.md`)

Generate `docs/RTM.md` with the following sections:

1. **Traceability Executive Summary & Coverage Metrics**:
   - Total Business Requirements (`BR-xx`), Functional Requirements (`FR-xx`), Security Requirements (`SR-xx`), Technical Requirements (`TR-xx`), UX Requirements (`UX-xx`), Modules (`MOD-NN`), Endpoints (`API-<CODE>-NN`), and Test Cases (`TC-<CODE>-NN`).
   - Coverage percentage (`%` of `BR-xx`, `FR-xx` and `SR-xx` covered by Module Specs & Test Cases, and `%` of endpoints with at least one test).
2. **Master End-to-End Requirements Traceability Matrix (Table)**:
   Columns:
   `| RTM ID | BRD ID (Business) | PRD ID (FR/SR) | Priority | TSD Ref (TR-xx / DB Table) | UX Ref (UX-xx) | RBAC Role Scope (ROLE-xx) | Module ID (MOD-NN) | Backend & Frontend Files | Endpoint IDs (API-<CODE>-NN) | Test Case IDs (TC-<CODE>-NN) | Status |`
3. **Backward Traceability & Orphan Check (Gap Analysis)**:
   - **Unmapped Requirements**: Any `BR-xx`, `FR-xx` or `SR-xx` not yet listed in a module's §0 Covered Requirements Table or not covered by a test case.
   - **Untested Endpoints**: Any `API-<CODE>-NN` with no `TC-<CODE>-NN` referencing it.
   - **Gold-Plating / Scope Creep Check**: Any module feature or endpoint in `docs/MODULS/` that does not trace back to a valid `PRD.md` / `BRD.md` requirement.
4. **Implementation Readiness Checklist**:
   - Recommended build order for Vibe Coding execution (starting from database migrations & `00-shared`, followed by core auth/RBAC, then feature modules in dependency order).
