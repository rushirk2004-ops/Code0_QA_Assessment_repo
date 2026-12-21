# Regression Test Report — Code0 (CodeZero) VS Code Extension

| Document Metadata | Details (Fill In Before Regression Run) |
| --- | --- |
| **Document ID** | `REG-CODE0-001` |
| **Regression Cycle** | `Cycle 2 — Regression / Re-Verification Pass` |
| **Baseline Build / Version (Cycle 1)** | `[TBD — e.g., vX.Y.Z]` |
| **Regression Build / Version (Cycle 2)** | `[TBD — same build for stability check, or updated build after fix]` |
| **Test Repository URL & Commit** | `[TBD — use the same commit SHA for fair comparison]` |
| **Execution Date** | `[YYYY-MM-DD]` |
| **Executed By** | `[Your Name]` |
| **Overall Regression Status** | Not Executed |

---

## 1. Purpose of Regression Testing

Regression testing verifies that:
1. **Previously failed test cases** (if any fixes or updates are provided) are truly resolved.
2. **Core Code0 workflows** continue to work properly without introducing new breakage (regressions) after bug fixes, extension updates, configuration changes, or repeated usage.

> **Note for Intern Assessment:** If no updated build is provided during your assessment window, you can run this regression checklist as a **second-pass verification** on the same version to confirm reproducibility and stability — and clearly state that in the metadata above.

---

## 2. Regression Summary Metrics

| Metric | Count | Notes |
| --- | --- | --- |
| **Total Core Regression Scenarios** | `14` | `REG-001` through `REG-014` |
| **Previously Failed Scenarios Added** | `0` | Populate Section 3.1 after Cycle 1 execution |
| **Passed** | `0` | Status = `Pass` |
| **Failed** | `0` | Status = `Fail` |
| **Blocked** | `0` | Status = `Blocked` |
| **Not Executed** | `14` | Pending execution |
| **Regression Pass Rate** | `N/A — Pending Execution` | `(Passed ÷ (Passed + Failed)) × 100%` |

---

## 3. Regression Test Scenarios

### 3.1 Previously Failed Test Cases (Populate After Cycle 1)

Copy every test case marked `Fail` in [`03_Test_Execution/Test_Execution_Report.md`](../03_Test_Execution/Test_Execution_Report.md) into this table before running regression testing.

| Regression ID | Original TC ID | Linked Bug ID | Scenario / Issue Summary | Expected Result | Actual Result | Status | Evidence / Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `REG-F01` | `[TBD]` | `[TBD]` | `[Add each Cycle 1 failed TC here]` | `[Expected fixed behavior]` | Not Executed | Not Executed | Pending |

*(If Cycle 1 has zero failed test cases, write `"No failed test cases from Cycle 1"` here.)*

---

### 3.2 Core Functional Regression Checklist

| Regression ID | Area | Linked TC ID | Test Scenario | Expected Result | Actual Result | Status | Evidence / Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `REG-001` | **Authentication & Onboarding** | `TC-004`, `TC-005` | Launch Code0, verify authenticated session persists after VS Code reload, and verify clean sign-out/sign-in cycle. | Onboarding/login succeeds cleanly, signed-in state persists after reload, and no auth error appears. | Not Executed | Not Executed | Pending |
| `REG-002` | **Authentication & Onboarding** | `TC-006` | Cancel/fail sign-in once, then re-authenticate with valid credentials. | Friendly error on cancelled/failed login; normal recovery on valid sign-in without stuck spinner. | Not Executed | Not Executed | Pending |
| `REG-003` | **Repository Exploration** | `TC-007` | Open/reload the test repository and re-request a high-level repository overview. | Repository loads/indexes cleanly; summary accurately reflects purpose and main features. | Not Executed | Not Executed | Pending |
| `REG-004` | **Repository Exploration** | `TC-008`, `TC-009` | Verify tech stack, top-level folder structure, and entry point identification. | Languages, folders, and entry point(s) match actual repository files accurately. | Not Executed | Not Executed | Pending |
| `REG-005` | **File Investigation** | `TC-010` | Re-ask Code0 to explain `<target_file>` (same file as Cycle 1). | Accurately explains file purpose, real functions/classes, and responsibilities without omissions. | Not Executed | Not Executed | Pending |
| `REG-006` | **File Investigation** | `TC-021` | Check exact file path, line numbers, and code snippet citation for a known file block. | Cited path exists, line numbers are accurate, and snippet matches actual source code. | Not Executed | Not Executed | Pending |
| `REG-007` | **Function Investigation** | `TC-011` | Re-test explanation of `<target_function>` (parameters, return value, branches). | Accurately describes inputs, outputs, and real conditional/loop logic. | Not Executed | Not Executed | Pending |
| `REG-008` | **Function Investigation** | `TC-012` | Ask about invalid/edge-case input handling inside `<target_function>`. | Accurately reflects what the code actually handles without hallucinating nonexistent checks. | Not Executed | Not Executed | Pending |
| `REG-009` | **Cross-File Investigation** | `TC-013` | Re-trace the 3+ file execution/data flow from Cycle 1. | Identifies the correct sequence of files and functions across the full call chain. | Not Executed | Not Executed | Pending |
| `REG-010` | **Cross-File Investigation** | `TC-014` | Re-verify all callers/references of `<shared_symbol>` against VS Code Search. | Lists real importing/calling files with accurate usage notes and no fabricated references. | Not Executed | Not Executed | Pending |
| `REG-011` | **Dependency Investigation** | `TC-015` | Verify internal module outgoing imports vs. incoming dependents for `<target_module>`. | Correctly distinguishes imports from importers, matching actual code/graph. | Not Executed | Not Executed | Pending |
| `REG-012` | **Dependency Investigation** | `TC-016` | Verify external package usage (`<package_name>`) across the repository. | Correctly reports real files using `<package_name>` and its actual role in the repo. | Not Executed | Not Executed | Pending |
| `REG-013` | **Repeated Questions** | `TC-017` | Ask the exact same factual question twice back to back in the same session. | Both answers stay factually consistent with no contradictions or invented symbols. | Not Executed | Not Executed | Pending |
| `REG-014` | **Repeated Questions** | `TC-018` | Start a new chat/thread and re-ask the same factual question. | Fresh session keeps repository grounding and produces consistent, accurate facts. | Not Executed | Not Executed | Pending |

---

## 4. Regression Comparison & Observations

*(Complete after executing Cycle 2.)*

- **Defects Verified Fixed:** `[None / List Bug IDs]`
- **Defects Still Reproducible:** `[None / List Bug IDs]`
- **New Regressions Found:** `[None / List Bug IDs]`
- **Recommendation:** `[Pass / Pass with Minor Issues / Fail — Needs Re-test]`
