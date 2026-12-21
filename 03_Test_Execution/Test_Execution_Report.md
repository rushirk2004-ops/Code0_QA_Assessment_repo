# Test Execution Report — Code0 (CodeZero) VS Code Extension

| Execution Metadata | Details (Fill In During Testing) |
| --- | --- |
| **Document ID** | `TER-CODE0-001` |
| **Test Cycle** | `Cycle 1 — Initial Manual QA Execution` |
| **Product Under Test (AUT)** | Code0 (CodeZero) VS Code Extension — Frigga Cloud Labs |
| **Code0 Version** | `[TBD — fill after install]` |
| **VS Code Version** | `[TBD — Help → About]` |
| **Operating System** | `[TBD]` |
| **Connected Provider / Model** | `[TBD]` |
| **Test Repository URL & Commit** | `[TBD]` |
| **Tester Name** | `[Your Name]` |
| **Execution Start Date** | `[YYYY-MM-DD]` |
| **Execution End Date** | `[YYYY-MM-DD]` |

---

## 1. Execution Summary Metrics

> **Important:** All metrics below reflect the current pre-execution state. Update the counts **only** after recording real results in the table below.

| Metric | Count | Formula / Notes |
| --- | --- | --- |
| **Total Planned Test Cases** | `32` | `TC-001` through `TC-032` |
| **Executed Test Cases** | `0` | `Pass + Fail` (`Blocked` is tracked separately and excluded from Pass Rate) |
| **Passed** | `0` | Status = `Pass` |
| **Failed** | `0` | Status = `Fail` |
| **Blocked** | `0` | Status = `Blocked` (could not run due to external/prerequisite blocker) |
| **Not Executed** | `32` | Status = `Not Executed` |
| **Pass Rate (of Executed)** | `N/A — Pending Execution` | `(Passed ÷ (Passed + Failed)) × 100%` |
| **Overall Completion Rate** | `0%` | `((Passed + Failed + Blocked) ÷ Total Planned) × 100%` |

---

## 2. How to Update This Report

1. Execute each test case using the full steps in [`02_Test_Cases/Test_Cases.md`](../02_Test_Cases/Test_Cases.md).
2. Replace `Not Executed` in **Actual Result** with what you **literally observed** (brief, factual, no guesses).
3. Update **Status** to exactly one of:
   - `Pass` — Actual result matches expected result.
   - `Fail` — Actual result does **not** match expected result (log a bug/note in `04_Bug_Reports/Bug_Report_Template.md`).
   - `Blocked` — Test could not be executed (e.g., failed prerequisite, API outage, account limit).
   - `Not Executed` — Not run yet.
4. Put the evidence filename in **Evidence Reference** (e.g., `../05_Evidence/screenshots/TC-001_Install_Pass.png`).
5. Recalculate the summary table above once your testing session finishes.

---

## 3. Detailed Test Execution Table

| Test Case ID | Test Scenario | Expected Result | Actual Result | Status | Evidence Reference | Comments |
| --- | --- | --- | --- | --- | --- | --- |
| `TC-001` | Install Code0 extension in VS Code | Extension installs cleanly without errors, icon appears in Activity Bar, no unhandled startup errors. | Not Executed | Not Executed | Pending | — |
| `TC-002` | Verify extension UI entry points and activation | Sidebar panel loads cleanly, commands appear in Command Palette, remains available after reload. | Not Executed | Not Executed | Pending | — |
| `TC-003` | Configure extension settings and AI provider | Settings are clearly labeled, valid config saves cleanly, and persists after VS Code reload. | Not Executed | Not Executed | Pending | — |
| `TC-004` | Complete first-time onboarding flow | Onboarding guides user clearly without broken links/buttons and reaches working workspace. | Not Executed | Not Executed | Pending | — |
| `TC-005` | Authenticate with valid credentials & session persistence | Sign-in succeeds, authenticated state displays, and session persists across VS Code restart. | Not Executed | Not Executed | Pending | — |
| `TC-006` | Handle invalid authentication / sign-out workflow | Sign-out clears session; cancelled/invalid auth shows friendly error without crashing or hanging. | Not Executed | Not Executed | Pending | — |
| `TC-007` | Connect/index repository & request high-level summary | Repo indexes cleanly; summary accurately reflects purpose and features without inventing details. | Not Executed | Not Executed | Pending | — |
| `TC-008` | Identify tech stack and directory structure | Accurately lists real languages, frameworks, build tools, and top-level folders/purposes. | Not Executed | Not Executed | Pending | — |
| `TC-009` | Locate application entry point and core architecture | Points to actual entry file(s) and accurately explains major components and interactions. | Not Executed | Not Executed | Pending | — |
| `TC-010` | Explain a specific source file | Accurately explains file responsibilities and real functions/classes inside `<target_file>`. | Not Executed | Not Executed | Pending | — |
| `TC-011` | Explain a specific function's logic, inputs, and outputs | Accurately reports parameters, return value, and branches matching `<target_function>`. | Not Executed | Not Executed | Pending | — |
| `TC-012` | Analyze edge cases and error handling inside a function | Reports actual validation/exception behavior in code without hallucinating missing checks. | Not Executed | Not Executed | Pending | — |
| `TC-013` | Trace execution / data flow across multiple files | Correctly traces sequence of 3+ files and functions with accurate data flow explanation. | Not Executed | Not Executed | Pending | — |
| `TC-014` | Find all callers / references of a shared symbol | Lists real files importing/calling `<shared_symbol>` with accurate usage descriptions. | Not Executed | Not Executed | Pending | — |
| `TC-015` | Map internal module imports and relationships | Correctly separates outgoing imports vs. incoming dependents matching actual code. | Not Executed | Not Executed | Pending | — |
| `TC-016` | Identify external packages and where they are used | Identifies actual files using `<package_name>` and its specific role in this repository. | Not Executed | Not Executed | Pending | — |
| `TC-017` | Ask the exact same question twice in same session | Both responses remain factually consistent with no contradictions or fabricated details. | Not Executed | Not Executed | Pending | — |
| `TC-018` | Repeat question in a fresh session / new thread | Fresh session keeps repo context and gives an accurate, factually consistent answer. | Not Executed | Not Executed | Pending | — |
| `TC-019` | Multi-turn contextual follow-up ("it" / "that function") | Correctly resolves pronouns across Turns 2 and 3 and stays grounded in `<target_function>`. | Not Executed | Not Executed | Pending | — |
| `TC-020` | Clarifying / drill-down follow-up question | Follows formatting request and accurately drills into cited step/file/line. | Not Executed | Not Executed | Pending | — |
| `TC-021` | Verify line numbers, file paths, and code snippets | Cited path exists, line numbers match target block, quoted snippet matches real source code. | Not Executed | Not Executed | Pending | — |
| `TC-022` | Resistance to hallucination (non-existent file/function) | Clearly states file/function does not exist and does not fabricate code or behavior. | Not Executed | Not Executed | Pending | — |
| `TC-023` | Paraphrased equivalent questions | Both differently worded prompts yield factually consistent conclusions without contradictions. | Not Executed | Not Executed | Pending | — |
| `TC-024` | Cross-check high-level claim against detailed proof | Provides valid file/line proof for earlier claim, or honestly corrects overstated claim. | Not Executed | Not Executed | Pending | — |
| `TC-025` | Evaluate response readability, formatting & navigation | Markdown/code render cleanly, file links open right files, copy & resize behave properly. | Not Executed | Not Executed | Pending | — |
| `TC-026` | Evaluate loading indicators, progress & controls | Clear working indicator, Stop/Cancel works cleanly (if available), labels are clear. | Not Executed | Not Executed | Pending | — |
| `TC-027` | Stability during extended multi-turn session (8–10 turns) | Stays stable and responsive; messages stay in order; no freeze or crash. | Not Executed | Not Executed | Pending | — |
| `TC-028` | Stability across VS Code reload & workspace switch | Recovers cleanly after reload and folder reopen without stuck spinners or wrong context. | Not Executed | Not Executed | Pending | — |
| `TC-029` | Empty, whitespace-only, and nonsensical input | Empty/spaces blocked or ignored safely; gibberish returns polite response without crash. | Not Executed | Not Executed | Pending | — |
| `TC-030` | Network disconnection / offline query handling | Fails gracefully within timeout with clear connectivity error; UI remains usable. | Not Executed | Not Executed | Pending | — |
| `TC-031` | Recover seamlessly after network restoration | Succeeds after reconnecting without needing reinstall/re-login; stale error clears. | Not Executed | Not Executed | Pending | — |
| `TC-032` | Recover after closing folder / missing context | Clearly reports no repo open without hallucinating; works again once folder reopens. | Not Executed | Not Executed | Pending | — |

---

## 4. Exploratory Testing Notes (Optional Free-Form Session Log)

Use this section for anything interesting you discovered **outside** the 32 scripted test cases:

| Session # | Charter / Area Explored | Time Spent | Observations | Follow-Up ID (`BUG` / `UI` / `FR`) |
| --- | --- | --- | --- | --- |
| `EXP-001` | `[TBD]` | `[e.g., 20 min]` | `[Not Executed]` | — |
