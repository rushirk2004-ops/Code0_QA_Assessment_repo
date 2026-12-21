# Test Plan — Code0 (CodeZero) VS Code Extension

| Document Metadata | Details |
| --- | --- |
| **Document ID** | `TP-CODE0-001` |
| **Version** | `1.0 (Draft — Ready for Execution)` |
| **Product Under Test (AUT)** | Code0 (also listed as **CodeZero** on the VS Code Marketplace), developed by Frigga Cloud Labs |
| **Assessment Type** | Software Test Engineer Intern — Manual QA Assessment |
| **Prepared By** | `[Your Name]` |
| **Date Prepared** | `[YYYY-MM-DD]` |
| **Document Status** | Ready for Test Execution (No tests executed yet) |

---

## 1. Project Overview

This document defines the manual Quality Assurance (QA) test plan for **Code0 (CodeZero)**, a Visual Studio Code extension developed by **Frigga Cloud Labs**. Code0 is an AI-native code intelligence and engineering workspace extension that helps developers explore, understand, and investigate software repositories directly inside VS Code (including repository indexing/code graph context, file and function investigation, cross-file analysis, and AI-assisted Q&A via connected coding agents or chat providers).

For this assessment, **Code0 is the sole Application Under Test (AUT)**. A publicly available GitHub repository will be cloned locally and used strictly as a **testing environment (test bed)** to give Code0 realistic source code to analyze.

> **Important Rule:** Defects, outdated code, missing documentation, or failing tests inside the chosen public GitHub repository are **not** Code0 defects. Only issues in Code0's own behavior, outputs, UI, reliability, accuracy, or error handling qualify as Code0 findings.

---

## 2. Testing Objectives

The primary objectives of this QA assessment are to:

1. Verify that Code0 installs, configures, and authenticates smoothly in a standard VS Code environment.
2. Evaluate how accurately and consistently Code0 understands a real-world GitHub repository across files, functions, modules, and dependencies.
3. Assess Code0's handling of repeated questions, multi-turn follow-up questions, and context retention.
4. Evaluate usability, response clarity, UI responsiveness, and overall developer experience.
5. Verify extension reliability, graceful error handling, and recovery workflows under abnormal conditions (such as invalid input, missing/large context, or interrupted network/service connectivity).
6. Produce clear, reproducible, evidence-backed QA documentation distinguishing **confirmed defects**, **usability improvements**, and **feature requests**.
7. Establish a repeatable regression test suite to re-verify core workflows and any previously failed scenarios after fixes or updates.

---

## 3. Scope of Testing

Testing focuses on **manual, black-box functional, exploratory, usability, reliability, error-handling, and regression testing** of the Code0 VS Code extension from an end-user perspective.

### Key Testing Boundaries

- All testing will be performed manually through the VS Code UI, extension views, chat/query interface, and standard VS Code settings/commands.
- Every factual claim made by Code0 about the test repository will be manually verified against the actual source code in the repository.
- Testing covers a single primary public GitHub repository (with optional secondary checks only if needed for multi-repo or comparison behavior).
- Any environment-specific versions or settings will be recorded **after** setup — no values are assumed in advance.

---

## 4. Features to Be Tested

The following feature areas are **in scope** (corresponding to `TC-001` through `TC-032` in [`02_Test_Cases/Test_Cases.md`](../02_Test_Cases/Test_Cases.md)):

| Category | Focus Area | Test Case IDs |
| --- | --- | --- |
| **Installation & Configuration** | Marketplace/VSIX installation, sidebar/icon visibility, settings & provider configuration | `TC-001` – `TC-003` |
| **Onboarding & Authentication** | First-launch onboarding, valid/invalid sign-in, session persistence/sign-out | `TC-004` – `TC-006` |
| **Repository Understanding** | High-level project summary, tech stack/structure, entry points & architecture | `TC-007` – `TC-009` |
| **File & Function Investigation** | Single-file explanation, specific function behavior, edge cases/parameters | `TC-010` – `TC-012` |
| **Cross-File Investigation** | Tracing execution/data flow across multiple files, locating callers/references | `TC-013` – `TC-014` |
| **Module & Dependency Relationships** | Internal module imports/exports, external library usage & dependency roles | `TC-015` – `TC-016` |
| **Repeated Questions** | Asking the same question verbatim twice, asking after session/context reset | `TC-017` – `TC-018` |
| **Follow-Up Questions** | Multi-turn contextual follow-up, drill-down referencing previous response | `TC-019` – `TC-020` |
| **Response Accuracy** | Grounding against actual source lines/symbols, resisting hallucinated functions/files | `TC-021` – `TC-022` |
| **Response Consistency** | Paraphrased equivalent questions, cross-checking answer vs. prior summary | `TC-023` – `TC-024` |
| **Usability** | Readability & formatting of answers, navigation/links/copy controls & UI clarity | `TC-025` – `TC-026` |
| **Reliability** | Handling long/rapid sessions, stability across VS Code reload/restart | `TC-027` – `TC-028` |
| **Error Handling** | Empty/nonsensical/invalid queries, disconnected network or auth error | `TC-029` – `TC-030` |
| **Recovery Workflows** | Recovery after network restoration, recovery after failed request or reload | `TC-031` – `TC-032` |

---

## 5. Features Not in Scope

The following areas are **out of scope** for this assessment:

- **Bugs inside the public GitHub test repository** (runtime errors, broken builds, poor code quality, or outdated README in the sample repo).
- **Automated testing scripts / CI pipelines** (this is a manual QA assessment unless explicitly requested later).
- **Performance/load/stress benchmarking** at enterprise scale (e.g., testing hundreds of repositories or thousands of concurrent users).
- **Security penetration testing or vulnerability exploitation** of Frigga Cloud backend infrastructure or third-party AI providers.
- **Internal backend/server code review** of Code0 (testing is black-box from the VS Code client).
- **Third-party coding agent defects** (bugs strictly inside VS Code core, GitHub Copilot, Claude Code, Codex, or OpenRouter itself rather than Code0's integration).
- **Billing, licensing, and enterprise admin console testing** (unless explicitly enabled for the assessment account).

---

## 6. Testing Approach

| Testing Type | Purpose | How It Will Be Executed |
| --- | --- | --- |
| **Functional Testing** | Verify each feature behaves according to documented expectations. | Execute all structured test cases (`TC-001` – `TC-032`) step by step. |
| **Exploratory Testing** | Uncover unexpected edge cases not covered by scripted steps. | After scripted runs, freely ask tricky repo questions, test unusual UI interactions, and record charter notes. |
| **Accuracy Verification** | Detect hallucinations, wrong line numbers, or misrepresented logic. | Manually open the referenced files/functions in VS Code and compare every technical claim line by line. |
| **Consistency & Repeatability Testing** | Check whether answers remain stable across retries and rephrased prompts. | Compare side-by-side outputs for repeated and paraphrased questions. |
| **Negative & Error-Handling Testing** | Verify safe failure modes and clear error messages. | Submit empty/invalid prompts, ask about non-existent files/functions, and simulate offline state. |
| **Usability Testing** | Evaluate ease of use for a developer new to the codebase. | Observe onboarding friction, layout clutter, readability, link navigation, and feedback indicators. |
| **Regression Testing** | Confirm core functionality remains intact after retries, updates, or fixes. | Execute scenarios in [`06_Regression_Testing/Regression_Test_Report.md`](../06_Regression_Testing/Regression_Test_Report.md). |

### Test Execution & Grounding Rules

1. Run each test case exactly as written and record **exact** observed behavior (not paraphrased guesses).
2. Capture screenshot/video/log evidence **immediately** upon observing a failure or notable usability issue.
3. Never assume an AI response is right because it "sounds confident" — always verify against the actual repository files.
4. Classify every observation carefully using the taxonomy in [`04_Bug_Reports/Bug_Report_Template.md`](../04_Bug_Reports/Bug_Report_Template.md): **Confirmed Defect**, **Usability Improvement**, or **Feature Request**.

---

## 7. Testing Environment

> **Note:** Fill in the actual details below during setup. Do **not** leave guesses or placeholder values in the final submission.

| Component | Details (Fill In During Setup) |
| --- | --- |
| **Operating System & Version** | `[e.g., Windows 11 Pro 23H2 / macOS / Ubuntu]` |
| **System Hardware (RAM / CPU)** | `[e.g., 16 GB RAM, Intel/AMD/Apple Silicon]` |
| **VS Code Version** | `[Check Help → About in VS Code]` |
| **Code0 / CodeZero Extension Version** | `[Check Extensions panel → CodeZero → Version]` |
| **Extension Install Source** | `[VS Code Marketplace / Local .vsix file]` |
| **Authentication Method** | `[e.g., Frigga Cloud account / SSO / API Key]` |
| **Connected AI Provider / Agent** | `[e.g., Built-in / OpenRouter / Copilot / Claude Code / Codex / None]` |
| **Model Selected (if configurable)** | `[Exact model name shown in Code0]` |
| **Git Version** | `[Run git --version]` |
| **Network Condition** | `[e.g., Standard home broadband / Wi-Fi / Offline simulation]` |
| **Test Repository Name & URL** | `[Public GitHub repo URL]` |
| **Test Repository Commit SHA** | `[Run git rev-parse --short HEAD]` |
| **Primary Language(s) of Test Repo** | `[e.g., JavaScript/TypeScript, Python, Java]` |
| **Approx. Repo Size / File Count** | `[e.g., ~XX files, ~XX MB]` |

---

## 8. Entry Criteria

Testing execution may begin only when **all** of the following conditions are met:

1. A supported version of Visual Studio Code (1.90.0 or newer, per official requirements) is installed and working.
2. Code0 / CodeZero extension is successfully installed (or ready to test installation as `TC-001`).
3. Valid test credentials and/or AI provider configuration are available for onboarding (`TC-004` – `TC-006`).
4. A publicly available GitHub repository has been selected, cloned locally, and opened in VS Code.
5. The selected repository commit SHA and baseline environment details are recorded in Section 7.
6. The tester has reviewed the test cases (`02_Test_Cases/Test_Cases.md`) and prepared evidence capture tools (see `05_Evidence/README.md`).

---

## 9. Exit Criteria

Testing will be considered complete when **all** of the following conditions are met:

1. All planned test cases (`TC-001` – `TC-032`) have been executed and assigned a final status (`Pass`, `Fail`, or `Blocked` with justification).
2. All execution statuses and actual results are accurately updated in [`03_Test_Execution/Test_Execution_Report.md`](../03_Test_Execution/Test_Execution_Report.md).
3. Every failed test case has corresponding evidence saved in `05_Evidence/` and a properly classified entry (Confirmed Defect, Usability Improvement, or Feature Request) documented using [`04_Bug_Reports/Bug_Report_Template.md`](../04_Bug_Reports/Bug_Report_Template.md).
4. Regression test scenarios in [`06_Regression_Testing/Regression_Test_Report.md`](../06_Regression_Testing/Regression_Test_Report.md) have been executed (or explicitly marked `Not Applicable` / `Blocked` with reasons if no build fix is available during the assessment window).
5. No critical test cases are left silently unexecuted or undocumented.
6. All metrics and findings in [`07_Final_Report/Final_QA_Report.md`](../07_Final_Report/Final_QA_Report.md) are calculated strictly from recorded execution data.

---

## 10. Risks and Assumptions

### Risks & Mitigations

| Risk | Impact | Likelihood | Mitigation Strategy |
| --- | --- | --- | --- |
| **Non-deterministic AI outputs** | Responses may vary slightly between runs, making pass/fail judgment subjective. | High | Verify factual correctness against source code rather than expecting identical wording; document exact prompts and full outputs. |
| **Third-party AI provider / API limits or outages** | Tests may become blocked due to rate limits, expired keys, or upstream downtime. | Medium | Mark affected tests as `Blocked` (not `Fail`), document exact error message, and retry after limit resets. |
| **Selecting an overly tiny or overly massive GitHub repo** | Tiny repos won't test cross-file/dependency features; massive repos may time out indexing. | Medium | Choose a medium-sized, well-structured, actively maintained repo (~30–200 source files, multiple folders/modules). |
| **Confusing sample repo bugs with Code0 bugs** | Invalid defect reports undermine assessment credibility. | Medium | Always confirm whether an issue exists in the repo's own code before logging a Code0 bug. |
| **Missing or sensitive evidence** | Hard to prove bugs; risk of leaking API keys/tokens in screenshots. | Low–Medium | Follow `05_Evidence/README.md` naming conventions and mask secrets/tokens before saving screenshots. |

### Assumptions

- The tester has stable internet access required for installing Code0, authenticating, and querying any cloud-backed AI model/provider.
- The selected public GitHub repository uses an open-source license permitting local cloning and inspection.
- Code0's UI labels and command names may vary slightly between extension versions; testers should follow the equivalent control in their installed version and note the exact label used.
- Code0 may operate alongside an external coding agent or provider (e.g., OpenRouter, Copilot, Claude Code, Codex); issues caused strictly by an unauthenticated or misconfigured external agent will be noted as environment/prerequisite issues rather than Code0 defects unless Code0 fails to surface a clear error.
- Because no builds or bug fixes may be delivered during an intern take-home assessment window, regression testing may be performed as a second stability pass on the same version (or against a newer version if Frigga Cloud provides one), and this will be stated transparently in the regression report.
