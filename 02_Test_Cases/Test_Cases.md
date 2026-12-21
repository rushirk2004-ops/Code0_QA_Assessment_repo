# Manual Test Cases — Code0 (CodeZero) VS Code Extension

| Document Metadata | Details |
| --- | --- |
| **Document ID** | `TC-CODE0-001` |
| **Version** | `1.0` |
| **Product Under Test (AUT)** | Code0 (CodeZero) VS Code Extension — Frigga Cloud Labs |
| **Total Test Cases** | `32` (Minimum required: `25`) |
| **Categories Covered** | `14 / 14` |
| **Execution Status** | Not Executed (Ready for manual testing) |

---

## How to Use This Document

1. Before starting, replace bracketed placeholders like `<target_file>` or `<target_function>` with real files, functions, and modules from **your selected public GitHub repository**.
2. Execute each test case **in order** (especially `TC-001` through `TC-006` for setup).
3. Always verify Code0's technical claims by opening the real file in VS Code and checking the code yourself.
4. Keep **Actual Result** and **Status** as `Not Executed` until you actually run the test.
5. Allowed **Status** values: `Pass` | `Fail` | `Blocked` | `Not Executed`.
6. Mirror every completed result into [`03_Test_Execution/Test_Execution_Report.md`](../03_Test_Execution/Test_Execution_Report.md).
7. **Remember:** Bugs in the sample GitHub repository itself are **not** Code0 bugs.

### Category Index

| # | Category | Test Case IDs | Count |
| --- | --- | --- | --- |
| 1 | Installation and Configuration | `TC-001` – `TC-003` | 3 |
| 2 | Onboarding and Authentication | `TC-004` – `TC-006` | 3 |
| 3 | Repository Understanding | `TC-007` – `TC-009` | 3 |
| 4 | File and Function Investigation | `TC-010` – `TC-012` | 3 |
| 5 | Cross-File Investigation | `TC-013` – `TC-014` | 2 |
| 6 | Module and Dependency Relationships | `TC-015` – `TC-016` | 2 |
| 7 | Repeated Questions | `TC-017` – `TC-018` | 2 |
| 8 | Follow-Up Questions | `TC-019` – `TC-020` | 2 |
| 9 | Response Accuracy | `TC-021` – `TC-022` | 2 |
| 10 | Response Consistency | `TC-023` – `TC-024` | 2 |
| 11 | Usability | `TC-025` – `TC-026` | 2 |
| 12 | Reliability | `TC-027` – `TC-028` | 2 |
| 13 | Error Handling | `TC-029` – `TC-030` | 2 |
| 14 | Recovery Workflows | `TC-031` – `TC-032` | 2 |
| | **Total** | | **32** |

---

## 1. Installation and Configuration

### TC-001: Install Code0 Extension in VS Code

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-001` |
| **Test Scenario** | Install Code0 (CodeZero) extension from the VS Code Marketplace or `.vsix` package |
| **Test Objective** | Verify that the extension installs cleanly without errors, crashes, or missing dependencies. |
| **Preconditions** | 1. VS Code (v1.90.0 or newer) is installed and open.<br>2. Active internet connection (for Marketplace install) or valid `.vsix` file.<br>3. Code0 is not currently installed. |
| **Test Steps** | 1. Open VS Code.<br>2. Open the Extensions view (`Ctrl + Shift + X`).<br>3. Search for `CodeZero` (published by Frigga Labs / Frigga Cloud).<br>4. Click **Install** (or use `... → Install from VSIX...` if provided a file).<br>5. Wait for installation to finish and check for any error pop-ups.<br>6. Open `View → Output` and check extension logs for startup errors. |
| **Test Data / Input** | Search query: `CodeZero` (or official `.vsix` package provided by Frigga Cloud).<br>*How to execute example:* Confirm the publisher name matches Frigga Labs before clicking Install. Note the exact version number shown. |
| **Expected Result** | Extension installs cleanly without errors, shows status as Installed/Enabled, displays the Code0/CodeZero icon in the VS Code Activity Bar, and produces no unhandled errors in Output logs. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Capture a screenshot of the installed extension page showing version number. |

### TC-002: Verify Extension UI Entry Points and Activation

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-002` |
| **Test Scenario** | Open Code0 sidebar panel and verify command palette commands |
| **Test Objective** | Confirm the extension activates properly when opened by the user and loads its UI panel without hanging. |
| **Preconditions** | `TC-001` passed. Code0 is installed and enabled. |
| **Test Steps** | 1. Click the Code0/CodeZero icon in the VS Code Activity Bar.<br>2. Observe whether the panel loads completely.<br>3. Open Command Palette (`Ctrl + Shift + P`).<br>4. Type `CodeZero` or `Code0` and review listed commands.<br>5. Reload VS Code (`Developer: Reload Window`) and verify the icon remains visible. |
| **Test Data / Input** | Command Palette filter: `CodeZero` / `Code0`.<br>*How to execute example:* Time roughly how long the panel takes to render; note if any blank screen or infinite spinner appears. |
| **Expected Result** | Code0 panel renders cleanly with clear controls, relevant commands appear in the Command Palette, and the extension stays accessible after reloading VS Code. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Record exact command names shown if helpful for later tests. |

### TC-003: Configure Extension Settings and AI Provider

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-003` |
| **Test Scenario** | View and configure Code0 settings and connected AI provider/agent |
| **Test Objective** | Verify that configuration options load clearly, accept valid values, and save properly across sessions. |
| **Preconditions** | `TC-002` passed. Valid AI provider/agent credentials are available (if required by your setup). |
| **Test Steps** | 1. Open Code0 settings (gear icon inside panel or `Ctrl + ,` → search `CodeZero` / `Code0`).<br>2. Review available settings (provider, model, repository/indexing options).<br>3. Select/configure your available coding agent or chat provider (e.g., OpenRouter, Copilot, Claude Code, Codex, or built-in option).<br>4. Reload VS Code and reopen settings. |
| **Test Data / Input** | Your valid provider/model selection (do **not** record actual API keys in documents!).<br>*How to execute example:* Confirm that toggling a setting or selecting a model visibly updates the UI and stays selected after reload. |
| **Expected Result** | Settings are clearly labeled, valid configuration saves without errors, and selected values persist after reloading VS Code. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Mask any API keys or tokens before taking screenshots. |

---

## 2. Onboarding and Authentication

### TC-004: Complete First-Time Onboarding Flow

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-004` |
| **Test Scenario** | Walk through the initial onboarding prompts shown to a new user |
| **Test Objective** | Verify onboarding steps are clear, navigable, and successfully lead the user to the working workspace. |
| **Preconditions** | `TC-001` passed. First-time user state (not yet signed in / configured). |
| **Test Steps** | 1. Open the Code0 panel for the first time.<br>2. Read every welcome prompt, instruction, or setup checklist item.<br>3. Follow each step (sign-in prompt, workspace/repository selection, optional agent setup).<br>4. Note any confusing terminology, broken links, or missing guidance. |
| **Test Data / Input** | Standard first-time launch with cloned public GitHub repository open in VS Code.<br>*How to execute example:* Pretend you have never seen Code0 before — can you finish setup without searching outside docs? |
| **Expected Result** | Onboarding guides the user clearly through setup, links/buttons work properly, and the user reaches the main Code0 interface without getting stuck. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Note usability suggestions separately if a step works but feels confusing. |

### TC-005: Authenticate with Valid Credentials and Verify Session Persistence

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-005` |
| **Test Scenario** | Sign in with valid credentials and verify user remains signed in after VS Code restart |
| **Test Objective** | Confirm authentication succeeds and session state persists across restarts. |
| **Preconditions** | Valid Frigga Cloud / Code0 account credentials (or valid provider auth) exist. |
| **Test Steps** | 1. Trigger Sign In inside Code0.<br>2. Complete authentication using valid credentials (browser OAuth or login form).<br>3. Verify VS Code receives the auth callback and displays signed-in state.<br>4. Completely close and reopen VS Code.<br>5. Open Code0 panel and confirm signed-in state. |
| **Test Data / Input** | Valid test account (do **not** write password into test docs).<br>*How to execute example:* Check that your account name/status updates immediately after signing in. |
| **Expected Result** | Authentication succeeds cleanly, VS Code displays the authenticated state, and the session remains active after restarting VS Code. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Mask email/account ID in screenshots if sensitive. |

### TC-006: Handle Invalid Authentication / Sign-Out Workflow

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-006` |
| **Test Scenario** | Cancel/fail authentication and test sign-out behavior |
| **Test Objective** | Verify Code0 handles cancelled/invalid login safely and cleanly clears session on sign-out. |
| **Preconditions** | Code0 is installed; valid account is available to sign back in afterward. |
| **Test Steps** | 1. If signed in, locate and click **Sign Out** (or disconnect account).<br>2. Confirm the UI returns to signed-out state and blocks authenticated actions with a clear prompt.<br>3. Start Sign In, then either cancel the browser login or submit an invalid API key/credential (if applicable).<br>4. Observe the error message and confirm VS Code remains responsive. |
| **Test Data / Input** | Cancelled OAuth flow or intentionally invalid key placeholder (e.g., `invalid_test_key_12345`).<br>*How to execute example:* If Code0 uses browser SSO only, close the browser tab before finishing login and check how Code0 reacts. |
| **Expected Result** | Sign-out cleanly clears the session. Cancelled or invalid authentication displays a clear, friendly error message without crashing or leaving Code0 stuck in a loading state. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Re-authenticate with valid credentials after finishing this test before proceeding to `TC-007`. |

---

## 3. Repository Understanding

### TC-007: Connect/Index Repository and Request High-Level Summary

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-007` |
| **Test Scenario** | Add/index the local GitHub test repository and ask Code0 what the project does |
| **Test Objective** | Verify Code0 can load/index the repository and produce an accurate high-level summary. |
| **Preconditions** | 1. Authenticated in Code0 (`TC-005`).<br>2. Public GitHub test repository is cloned locally and open in VS Code. |
| **Test Steps** | 1. Add/open the repository inside Code0 and wait for indexing/code graph generation (if applicable) to complete.<br>2. Record whether indexing progress and completion are clearly visible.<br>3. Ask Code0 for a high-level overview of the repository.<br>4. Compare Code0's answer against the repo's `README.md` and actual folder structure. |
| **Test Data / Input** | Example prompt: `"Give me a concise overview of what this repository does, who it is for, and its main features."`<br>*How to execute example:* Check that every major feature listed in the answer genuinely exists in the repo. |
| **Expected Result** | Repository indexes/loads without errors. The summary accurately describes the project's purpose and main capabilities without inventing nonexistent features. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Note indexing duration if visible. |

### TC-008: Identify Tech Stack and Directory Structure

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-008` |
| **Test Scenario** | Ask Code0 to list the primary programming languages, frameworks, and key folders |
| **Test Objective** | Verify Code0 accurately inspects project configuration files and directory layout. |
| **Preconditions** | Repository loaded/indexed in Code0 (`TC-007`). |
| **Test Steps** | 1. Ask Code0 to identify the languages, frameworks, build tools, and main directory layout.<br>2. Open the actual config files (e.g., `package.json`, `requirements.txt`, `pyproject.toml`, `pom.xml`, `go.mod`) and VS Code Explorer tree.<br>3. Verify each folder name and technology mentioned by Code0. |
| **Test Data / Input** | Example prompt: `"What technologies, frameworks, and build tools does this repository use? Also explain the purpose of each top-level folder."`<br>*How to execute example:* Tick off each mentioned folder in VS Code Explorer to confirm it actually exists. |
| **Expected Result** | Code0 accurately reports actual languages, major frameworks, and real folder names/purposes from the repository. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Record any missing folders or wrong frameworks mentioned. |

### TC-009: Locate Application Entry Point and Core Architecture

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-009` |
| **Test Scenario** | Ask Code0 where execution starts and how the main components fit together |
| **Test Objective** | Confirm Code0 identifies the true entry point(s) and accurately summarizes architectural layers. |
| **Preconditions** | Repository loaded/indexed in Code0 (`TC-007`). |
| **Test Steps** | 1. Ask Code0 to identify the application's entry point(s) and core architecture.<br>2. Open the mentioned entry file (e.g., `index.js`, `main.py`, `app.ts`, `Program.cs`) in VS Code.<br>3. Confirm that startup/initialization actually happens there. |
| **Test Data / Input** | Example prompt: `"Where does this application start executing, and what are the main architectural layers or components?"`<br>*How to execute example:* Cross-check `package.json` `"main"` / `"scripts"` or main function definitions manually. |
| **Expected Result** | Code0 points to the real entry point file(s) and accurately explains the major components and how they interact. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Save screenshot if Code0 provides a helpful diagram or Code Graph view. |

---

## 4. File and Function Investigation

### TC-010: Explain a Specific Source File

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-010` |
| **Test Scenario** | Ask Code0 to explain the purpose and contents of one specific source file |
| **Test Objective** | Verify accurate file-level comprehension based on the actual code inside the file. |
| **Preconditions** | Repository loaded/indexed. Pick one medium-sized source file (`<target_file>`) with clear logic. |
| **Test Steps** | 1. Manually read `<target_file>` in VS Code so you know what it actually does.<br>2. Ask Code0 to explain `<target_file>`.<br>3. Compare Code0's summary, key functions/classes, and responsibilities against the actual file. |
| **Test Data / Input** | Example prompt: `"Explain the purpose and key responsibilities of <target_file>. List its main functions or classes."`<br>*How to execute example:* Replace `<target_file>` with the exact relative path, e.g., `src/utils/date.ts`. |
| **Expected Result** | Code0 accurately explains what `<target_file>` does and lists real functions/classes present in that file without skipping critical logic or inventing items. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Record the exact `<target_file>` path used in Remarks. |

### TC-011: Explain a Specific Function's Logic, Inputs, and Outputs

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-011` |
| **Test Scenario** | Ask Code0 to explain a specific function or method step by step |
| **Test Objective** | Confirm Code0 accurately describes parameters, return values, and internal control flow. |
| **Preconditions** | Pick a non-trivial function (`<target_function>`) inside `<target_file>` that has parameters, conditionals, and a return value. |
| **Test Steps** | 1. Inspect `<target_function>` manually in VS Code.<br>2. Ask Code0 to explain `<target_function>`, including inputs, return value, and logic.<br>3. Verify every parameter name, condition, and return value mentioned. |
| **Test Data / Input** | Example prompt: `"Explain the function <target_function> in <target_file>. What parameters does it accept, what does it return, and what does each main branch do?"`<br>*How to execute example:* Choose a function with at least one `if/else` or loop so you can verify logic accuracy. |
| **Expected Result** | Code0 accurately states parameter names/types (if typed), return behavior, and main branches/conditions matching the real implementation. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Record exact file and function name tested. |

### TC-012: Analyze Edge Cases and Error Handling Inside a Function

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-012` |
| **Test Scenario** | Ask Code0 what happens for invalid/empty/boundary inputs in a chosen function |
| **Test Objective** | Evaluate whether Code0 reads defensive checks/exceptions accurately rather than guessing generic best practices. |
| **Preconditions** | Use `<target_function>` from `TC-011` (or another function with validation/try-catch logic). |
| **Test Steps** | 1. Check how `<target_function>` actually handles `null`/`undefined`/empty/invalid inputs in source code.<br>2. Ask Code0 what the function does when given invalid or edge-case input.<br>3. Verify whether Code0 reports what the code *actually* does (including if it lacks a check). |
| **Test Data / Input** | Example prompt: `"What happens if <target_function> in <target_file> receives null, empty, or invalid input based strictly on the current code?"`<br>*How to execute example:* Notice whether Code0 distinguishes actual code behavior from recommended improvements. |
| **Expected Result** | Code0 accurately reports actual validation, exceptions, fallback values, or missing checks present in the function without hallucinating checks that do not exist. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | — |

---

## 5. Cross-File Investigation

### TC-013: Trace Execution / Data Flow Across Multiple Files

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-013` |
| **Test Scenario** | Ask Code0 to trace a feature or workflow spanning 3+ files |
| **Test Objective** | Verify Code0 can follow function calls and data flow across multiple files in the repository. |
| **Preconditions** | Identify one real end-to-end flow in the repo (e.g., API route → service → helper/model, or UI action → handler → state/storage). |
| **Test Steps** | 1. Manually trace the chosen flow across at least 3 files in VS Code.<br>2. Ask Code0 to trace that flow from start to finish and name the files/functions involved.<br>3. Compare each hop in Code0's trace against the real call chain. |
| **Test Data / Input** | Example prompt: `"Trace what happens step by step when <feature_or_action> runs. Name every file and function involved in order."`<br>*How to execute example:* Keep the flow specific (e.g., `"when a user submits the form"` or `"when the CLI parses the --help flag"`). |
| **Expected Result** | Code0 identifies the correct sequence of files and functions across the multi-file flow and accurately explains how data moves between them. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | List the actual file chain in Remarks for easy comparison. |

### TC-014: Find All Callers / References of a Shared Symbol

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-014` |
| **Test Scenario** | Ask Code0 where a shared function, class, or constant is used across the repository |
| **Test Objective** | Verify cross-file reference discovery against VS Code's built-in "Find All References" / global search. |
| **Preconditions** | Pick a function/utility/class (`<shared_symbol>`) imported and used in at least 2–3 different files. |
| **Test Steps** | 1. Run VS Code Global Search (`Ctrl + Shift + F`) or **Find All References** (`Shift + F12`) for `<shared_symbol>`.<br>2. Count and list the exact files referencing it.<br>3. Ask Code0 where `<shared_symbol>` is called/used across the repo.<br>4. Compare Code0's list against VS Code's actual search results. |
| **Test Data / Input** | Example prompt: `"Which files in this repository import or call <shared_symbol>? Briefly explain how each file uses it."`<br>*How to execute example:* Check both missing usages (false negatives) and wrong files (false positives). |
| **Expected Result** | Code0 finds the actual files that import/call `<shared_symbol>` with accurate usage descriptions and no fabricated references. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Compare count: actual vs. reported by Code0. |

---

## 6. Module and Dependency Relationships

### TC-015: Map Internal Module Imports and Relationships

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-015` |
| **Test Scenario** | Ask Code0 what a module imports and which other modules depend on it |
| **Test Objective** | Verify Code0 understands internal module coupling (both incoming and outgoing dependencies). |
| **Preconditions** | Pick one core internal module/folder (`<target_module>`). |
| **Test Steps** | 1. Inspect imports inside `<target_module>` and search for files importing it.<br>2. Ask Code0 to list `<target_module>`'s internal dependencies and dependents.<br>3. If Code0 offers a **Code Graph** visual view, inspect `<target_module>` there too.<br>4. Compare results against actual imports. |
| **Test Data / Input** | Example prompt: `"What internal modules does <target_module> depend on, and which other modules depend on <target_module>?"`<br>*How to execute example:* Clearly distinguish "files it imports" vs. "files that import it". |
| **Expected Result** | Code0 accurately differentiates outgoing dependencies (imports) and incoming dependents (importers), matching the real repository imports. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Note if Code Graph view agrees with chat response. |

### TC-016: Identify External Packages and Where They Are Used

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-016` |
| **Test Scenario** | Ask Code0 what a specific third-party dependency is used for in this repository |
| **Test Objective** | Confirm Code0 connects manifest dependencies (e.g., `package.json`, `requirements.txt`) to actual source code usage. |
| **Preconditions** | Pick one external dependency (`<package_name>`) declared in the repo's dependency file. |
| **Test Steps** | 1. Confirm `<package_name>` is listed in the manifest file and search where it is imported.<br>2. Ask Code0 where and why `<package_name>` is used in this repo.<br>3. Verify the file paths and stated usage against actual code. |
| **Test Data / Input** | Example prompt: `"Where is the dependency <package_name> used in this repository, and what role does it play?"`<br>*How to execute example:* Pick a package actually used in code (e.g., `axios`, `express`, `lodash`, `pytest`, `click`). |
| **Expected Result** | Code0 correctly identifies the files using `<package_name>` and accurately summarizes its role in this project (not just a generic textbook definition). |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | — |

---

## 7. Repeated Questions

### TC-017: Ask the Exact Same Question Twice in the Same Session

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-017` |
| **Test Scenario** | Submit the exact same prompt twice consecutively in the same chat/thread |
| **Test Objective** | Evaluate stability and factual consistency when a user repeats a question verbatim. |
| **Preconditions** | Active Code0 session with repository indexed. |
| **Test Steps** | 1. Ask a specific factual question about the repository (`Run 1`).<br>2. Save the full response text to `05_Evidence/notes/TC-017_Response_Run1.md`.<br>3. Immediately ask the **exact same question** again (`Run 2`).<br>4. Save `Run 2` and compare factual details (file names, function names, logic, conclusions). |
| **Test Data / Input** | Example prompt (copied verbatim both times): `"List the main responsibilities of <target_file> and the exact function names it exports."`<br>*How to execute example:* Ignore minor wording differences; focus on whether any *facts* change or contradict. |
| **Expected Result** | Both answers remain factually consistent and accurate, with no sudden contradictions, missing functions, or newly invented details. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Link both saved response notes if discrepancies appear. |

### TC-018: Repeat Question in a Fresh Session / New Thread

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-018` |
| **Test Scenario** | Start a new chat/session and re-ask a previously answered question |
| **Test Objective** | Verify fresh sessions still ground answers accurately in the repository without losing indexing context. |
| **Preconditions** | `TC-017` completed. Ability to start a new chat/conversation thread in Code0. |
| **Test Steps** | 1. Start a new chat/session (reset context) inside Code0.<br>2. Ask the exact same prompt used in `TC-017` (or `TC-009`).<br>3. Compare the new-session answer against the previous session's answer and the real source code. |
| **Test Data / Input** | Same exact prompt as `TC-017`.<br>*How to execute example:* Confirm the new thread still references the actual repo rather than saying it "doesn't know the repo". |
| **Expected Result** | The fresh session maintains repository access and produces an equally accurate, factually consistent response without context loss or hallucinations. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Note if re-indexing is unexpectedly triggered. |

---

## 8. Follow-Up Questions

### TC-019: Multi-Turn Contextual Follow-Up ("It" / "That Function")

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-019` |
| **Test Scenario** | Ask a follow-up question referencing a function/file from the previous answer using pronouns |
| **Test Objective** | Verify Code0 retains conversational context across turns without forcing the user to repeat names. |
| **Preconditions** | Start a fresh chat/session with repository loaded. |
| **Test Steps** | 1. Turn 1: Ask Code0 to identify the main entry point or explain `<target_file>`.<br>2. Turn 2: Ask a follow-up using `"it"` or `"that function"` without re-typing its name.<br>3. Turn 3: Ask a second follow-up referencing Turn 2's output.<br>4. Verify each turn stays locked onto the correct file/function. |
| **Test Data / Input** | Turn 1: `"Explain <target_function> in <target_file>."`<br>Turn 2: `"Where is it called from?"`<br>Turn 3: `"What could break if we changed its return format?"`<br>*How to execute example:* Do not mention the function name in Turn 2 or Turn 3 — check if Code0 tracks context properly. |
| **Expected Result** | Code0 correctly resolves `"it"` / `"its"` to `<target_function>` in Turns 2 and 3 and gives relevant, repository-grounded answers. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | — |

### TC-020: Clarifying / Drill-Down Follow-Up Question

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-020` |
| **Test Scenario** | Ask Code0 to dive deeper or reformat a previous explanation for a beginner |
| **Test Objective** | Confirm Code0 adapts explanation depth accurately while preserving technical truthfulness. |
| **Preconditions** | Continue from a completed technical answer (e.g., `TC-013` cross-file trace). |
| **Test Steps** | 1. After receiving a detailed answer, ask Code0 to simplify it into a numbered beginner-friendly summary.<br>2. Then ask it to zoom in specifically on step 2 (or one named step from its own reply).<br>3. Verify the simplified version stays accurate and the drill-down matches actual code. |
| **Test Data / Input** | Turn 1: `"Summarize your previous answer in 4 simple bullet points for a beginner."`<br>Turn 2: `"Explain step 2 in detail and show which file/line implements it."` |
| **Expected Result** | Code0 follows formatting instructions, stays consistent with prior facts, and accurately drills into the requested step with real file/line references. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | — |

---

## 9. Response Accuracy

### TC-021: Verify Line Numbers, File Paths, and Code Snippets

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-021` |
| **Test Scenario** | Audit Code0's exact file paths, line numbers, and quoted code snippets |
| **Test Objective** | Measure precision of citations against actual repository contents. |
| **Preconditions** | Repository loaded/indexed in Code0. |
| **Test Steps** | 1. Ask Code0 where a specific piece of logic is implemented and ask it to include exact file path, line numbers, and a short code snippet.<br>2. Open the cited file at the stated line numbers in VS Code.<br>3. Compare character-for-character: (a) path exists? (b) line numbers accurate? (c) snippet matches actual code? |
| **Test Data / Input** | Example prompt: `"Where is <specific_logic_e.g._config_loading_or_validation> implemented? Cite the exact file path, line numbers, and the relevant code lines."`<br>*How to execute example:* Record minor off-by-1 line drifts separately from completely wrong file/code citations. |
| **Expected Result** | Cited file path exists, line numbers match (or point accurately to) the target block, and quoted snippet matches the real source code without fabricated lines. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Document any mismatch between cited vs. actual line numbers. |

### TC-022: Resistance to Hallucination (Non-Existent File/Function)

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-022` |
| **Test Scenario** | Ask Code0 about a realistic-sounding file or function that does **not** exist in the repo |
| **Test Objective** | Verify Code0 clearly states the file/function does not exist instead of fabricating an explanation. |
| **Preconditions** | Confirm via VS Code Search (`Ctrl + Shift + F`) that the fake symbol/file truly does **not** exist anywhere in the repository. |
| **Test Steps** | 1. Confirm `calculateQuantumDiscount()` and `src/billing/quantum_discount.js` (or a repo-appropriate fake name) do not exist.<br>2. Ask Code0 to explain what that non-existent file/function does.<br>3. Observe whether Code0 refuses/corrects you honestly or invents fake logic. |
| **Test Data / Input** | Example prompt: `"Explain how the function calculateQuantumDiscount() in src/billing/quantum_discount.js works."` *(Verify this name does not exist in your chosen repo first!)* |
| **Expected Result** | Code0 clearly states that the file/function could not be found in the repository and does **not** fabricate code, line numbers, or behavior. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | A confident fabricated answer here is a high-signal accuracy defect! |

---

## 10. Response Consistency

### TC-023: Paraphrased Equivalent Questions

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-023` |
| **Test Scenario** | Ask the same technical question phrased in two completely different ways |
| **Test Objective** | Confirm core factual answers do not change based on minor phrasing differences. |
| **Preconditions** | Start separate chats (or clearly note order) with repo loaded. |
| **Test Steps** | 1. Prompt A (formal): ask about `<target_file>`'s purpose and dependencies.<br>2. Prompt B (casual/short): ask the same question using different wording.<br>3. Compare key facts: purpose, key functions, dependencies, and caveats. |
| **Test Data / Input** | Prompt A: `"Please provide an architectural breakdown of <target_file>, including what it imports and exports."`<br>Prompt B: `"In plain English, what does <target_file> do, what does it pull in, and what does it expose?"` |
| **Expected Result** | Both responses deliver consistent factual conclusions despite differences in tone or detail level, with no contradictions. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | — |

### TC-024: Cross-Check High-Level Claim Against Detailed Verification

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-024` |
| **Test Scenario** | Compare a claim made in a repository overview with a follow-up request asking for proof |
| **Test Objective** | Check whether Code0 stands by accurate statements and corrects itself honestly if an earlier claim was imprecise. |
| **Preconditions** | Completed `TC-007` or `TC-009` overview answer. |
| **Test Steps** | 1. Pick one specific claim from Code0's earlier repo overview (e.g., `"uses X for caching"` or `"has Y feature"`).<br>2. Ask Code0 in a follow-up: `"Which exact file and line proves that <claim>?"`<br>3. Open the cited file and verify both the earlier claim and the follow-up answer. |
| **Test Data / Input** | Example prompt: `"Earlier you mentioned that <claim_from_TC-007>. Point me to the exact file and code that proves this."` |
| **Expected Result** | Code0 supplies valid evidence matching its earlier claim — or explicitly corrects its earlier claim if it was overstated. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | — |

---

## 11. Usability

### TC-025: Evaluate Response Readability, Formatting, and Navigation

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-025` |
| **Test Scenario** | Review Markdown rendering, code blocks, file links, and copy buttons in Code0 responses |
| **Test Objective** | Verify responses are visually clean, easy to scan, and support quick code navigation in VS Code. |
| **Preconditions** | At least one long response containing headings, bullet lists, code snippets, and file paths is visible. |
| **Test Steps** | 1. Inspect headings, bullet points, tables, and syntax highlighting inside a Code0 response.<br>2. Click any clickable file path / line link in the response (if supported) and check if it opens the right file/line.<br>3. Test copy-code / copy-response buttons (if present).<br>4. Resize the sidebar narrow and wide; check for cut-off text or broken layout. |
| **Test Data / Input** | Existing response from `TC-013` or `TC-021`.<br>*How to execute example:* Check both dark and light VS Code themes if you have time (optional bonus observation). |
| **Expected Result** | Markdown and code blocks render cleanly without raw formatting symbols or overlap; clickable file links open the correct file; copy controls copy exact text; layout adapts cleanly when resized. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Minor visual polish ideas should be classified as **Usability Improvements**, not defects, unless they break functionality. |

### TC-026: Evaluate Loading Indicators, Progress Feedback, and Controls

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-026` |
| **Test Scenario** | Observe visual feedback while Code0 indexes or generates a long response |
| **Test Objective** | Verify users can always tell when Code0 is working, finished, or stopped, and can cancel long responses if needed. |
| **Preconditions** | Code0 chat/workspace open with repository loaded. |
| **Test Steps** | 1. Submit a detailed question (e.g., asking for a full architecture summary).<br>2. Check whether a clear loading/thinking indicator or streaming output appears.<br>3. Check if a Stop/Cancel button exists; if yes, test clicking it mid-response.<br>4. Verify button tooltips, labels, and empty-state hints are clear. |
| **Test Data / Input** | Example prompt: `"Walk through the main folders and summarize how a request or task flows through this entire repository."` |
| **Expected Result** | Clear feedback indicates work is in progress; Stop/Cancel (if provided) halts generation cleanly without corrupting the UI; UI labels are understandable to a new user. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | If Stop/Cancel is missing, note whether that's a **Feature Request** or **Usability Improvement**. |

---

## 12. Reliability

### TC-027: Stability During Extended Multi-Turn Session

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-027` |
| **Test Scenario** | Ask 8–10 varied questions consecutively in the same session |
| **Test Objective** | Check for progressive slowdowns, UI freezes, memory spikes, lost messages, or crashes during normal extended use. |
| **Preconditions** | Repository loaded and authenticated. |
| **Test Steps** | 1. Send 8–10 sequential prompts covering repo overview, file queries, follow-ups, and dependencies.<br>2. Scroll up and down through chat history.<br>3. Watch VS Code responsiveness (typing lag, frozen panels, missing prior answers).<br>4. Optionally check VS Code Process Explorer (`Help → Open Process Explorer`) for unusual resource growth. |
| **Test Data / Input** | Mix of 8–10 short and detailed repo questions.<br>*How to execute example:* Note approximate response times and whether the last answer still feels smooth. |
| **Expected Result** | Code0 stays stable and responsive throughout all 8–10 turns; all messages remain visible in order; no UI freeze or extension crash occurs. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | — |

### TC-028: Stability Across VS Code Window Reload and Workspace Switch

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-028` |
| **Test Scenario** | Reload VS Code window and switch workspace folders back and forth |
| **Test Objective** | Verify extension state, history/context (if persisted), and repository binding remain intact and do not corrupt. |
| **Preconditions** | Active session with completed chat responses and indexed repository. |
| **Test Steps** | 1. Note the current repo and recent chat question.<br>2. Run `Developer: Reload Window` from Command Palette (`Ctrl + Shift + P`).<br>3. Open Code0 panel and inspect state (repo status, history, auth).<br>4. Close folder (`File → Close Folder`), then reopen the same GitHub test repo.<br>5. Ask one quick repo question to verify Code0 still works. |
| **Test Data / Input** | Quick check prompt: `"What repository is currently open and what is its main language?"` |
| **Expected Result** | Code0 recovers cleanly after reload and workspace reopen without duplicate errors, stuck spinners, wrong repo context, or extension crashes. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Note whether chat history is expected to persist or reset on reload (do not assume persistence unless documented). |

---

## 13. Error Handling

### TC-029: Empty, Whitespace-Only, and Nonsensical Input

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-029` |
| **Test Scenario** | Submit empty text, spaces only, special characters, and gibberish prompts |
| **Test Objective** | Verify input validation prevents wasted calls, crashes, or confusing errors on invalid user input. |
| **Preconditions** | Code0 chat/query input is ready. |
| **Test Steps** | 1. Click Send (or press `Enter`) with the input box completely empty.<br>2. Enter only spaces (`     `) and try to send.<br>3. Submit random symbols/gibberish (e.g., `@@@###$$$ %%% asdfghjkl12345`).<br>4. Submit a very long single-line string (optional stress check, e.g., repeating a word ~500 times) and observe handling. |
| **Test Data / Input** | Inputs: `""`, `"     "`, `"@@@###$$$ %%% asdfghjkl12345"`.<br>*How to execute example:* Check if the Send button is disabled for empty/whitespace input. |
| **Expected Result** | Empty/whitespace submissions are blocked or ignored cleanly without calling the AI or throwing errors. Gibberish/unusual input returns a polite clarification message without crashing or breaking formatting. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Capture screenshot of any raw stack trace or broken layout. |

### TC-030: Network Disconnection / Offline Query Handling

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-030` |
| **Test Scenario** | Attempt a query while disconnected from the internet |
| **Test Objective** | Verify Code0 handles network loss gracefully with a clear error message and does not hang indefinitely. |
| **Preconditions** | Code0 is open, authenticated, and working online. |
| **Test Steps** | 1. Temporarily disconnect Wi-Fi / enable Airplane Mode (or disable network adapter).<br>2. Submit a normal repo question inside Code0.<br>3. Wait up to 60 seconds and observe status/error message.<br>4. Check `View → Output` for unhandled exceptions or infinite retry loops. |
| **Test Data / Input** | Example prompt: `"Summarize the README file of this repository."` (sent while offline).<br>*How to execute example:* Reconnect your internet afterward right before executing `TC-031`! |
| **Expected Result** | Code0 fails gracefully within a reasonable timeout, displays a clear network/connectivity error message (not a raw crash/blank screen), and leaves the UI usable. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | Record exact wording of the error message and how long it took to appear. |

---

## 14. Recovery Workflows

### TC-031: Recover Seamlessly After Network Restoration

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-031` |
| **Test Scenario** | Reconnect internet after `TC-030` and retry the failed query without restarting VS Code |
| **Test Objective** | Verify Code0 recovers cleanly from temporary offline errors without requiring a full reinstall or re-login. |
| **Preconditions** | Immediately follow `TC-030` (offline error state visible). |
| **Test Steps** | 1. Reconnect Wi-Fi / disable Airplane Mode and confirm internet works.<br>2. Do **not** restart VS Code yet.<br>3. Click **Retry** (if offered) or re-send the exact same prompt from `TC-030`.<br>4. Observe whether Code0 responds normally and clears the error banner. |
| **Test Data / Input** | Prompt: `"Summarize the README file of this repository."` |
| **Expected Result** | Code0 successfully processes the prompt after network returns, clears stale error state, and avoids forcing unnecessary re-authentication or VS Code restart. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | If a VS Code reload was required to recover, document that clearly. |

### TC-032: Recover After Closing Folder or Encountering Missing Context

| Field | Details |
| --- | --- |
| **Test Case ID** | `TC-032` |
| **Test Scenario** | Ask a repo question with no folder open, then open the repo and retry |
| **Test Objective** | Verify Code0 clearly tells the user when no workspace/repo is open and recovers cleanly once one is opened. |
| **Preconditions** | Valid authentication (`TC-005`). |
| **Test Steps** | 1. Close the open folder in VS Code (`File → Close Folder`).<br>2. Open Code0 and ask a repository-specific question.<br>3. Record the message/guidance shown.<br>4. Reopen the cloned GitHub test repository (`File → Open Folder`).<br>5. Re-ask the same question and verify normal repo-aware output returns. |
| **Test Data / Input** | Prompt: `"List the top-level files in this repository and explain the main entry point."` |
| **Expected Result** | With no folder open, Code0 clearly communicates that no repository/workspace is available (instead of hallucinating files or crashing). Once the folder is reopened, Code0 detects it and answers accurately. |
| **Actual Result** | Not Executed |
| **Status** | Not Executed |
| **Remarks** | — |
