# Bug Report Template & Issue Classification Guide

| Document Metadata | Details |
| --- | --- |
| **Document ID** | `BR-CODE0-001` |
| **Product Under Test (AUT)** | Code0 (CodeZero) VS Code Extension — Frigga Cloud Labs |
| **Reported Bugs Count** | `0` *(No tests executed yet — do **not** add fake bugs)* |

> **Golden Rule:** Only report issues belonging to **Code0** (its UI, extension behavior, accuracy, context handling, reliability, or error handling). **Never** log bugs that exist inside the public GitHub repository you are using as your test environment.

---

## 1. Issue Classification Guide

Before logging any finding, classify it into **one** of these three categories:

| Classification | Plain-English Meaning | Typical Example Pattern (Generic) | Belongs in Bug Count? |
| --- | --- | --- | --- |
| **1. Confirmed Defect (Bug)** | Code0 behaves **incorrectly**, breaks, crashes, fails to meet documented/expected behavior, or gives factually wrong/fabricated information about real code. | Extension crashes on reload; login button fails with valid credentials; Code0 invents a function that does not exist in the repository; clicking a file link opens the wrong file or throws an error. | **Yes** |
| **2. Usability Improvement** | The feature **works correctly**, but the experience is confusing, cluttered, slow to discover, or awkward for a user. | Tiny or low-contrast button text; error message is technically accurate but uses jargon instead of telling the user what to click next; sidebar layout feels cramped on smaller screens. | **No** (separate section) |
| **3. Feature Request** | A **new capability** that Code0 does not currently claim or offer, which would make the product better. | Asking for an export-to-PDF button, custom keyboard shortcut, or voice input when Code0 does not advertise that feature. | **No** (separate section) |

### Quick Classification Checklist

Ask yourself these 4 questions in order:
1. **Is this a bug in the sample GitHub repo's own code?** → If **Yes**, stop! Do **not** report it.
2. **Is an existing/expected Code0 feature broken, crashing, misleading, or factually inaccurate?** → If **Yes**, classify as **Confirmed Defect**.
3. **Does it work correctly, yet feel awkward/confusing to use?** → If **Yes**, classify as **Usability Improvement**.
4. **Is it a brand-new capability Code0 doesn't currently have?** → If **Yes**, classify as **Feature Request**.

---

## 2. Severity & Priority Definitions

### Severity (How bad is the technical impact on the user?)

| Severity | Definition |
| --- | --- |
| **Critical** | Complete crash, data loss, inability to install/launch/authenticate, or total blocker preventing core Code0 usage with no workaround. |
| **High** | Major core feature fails (e.g., severe repository hallucination, broken cross-file tracing, stuck/infinite loading on core queries) with no simple workaround. |
| **Medium** | Feature partially fails, degrades experience, or gives minor inaccuracies, but a reasonable workaround exists. |
| **Low** | Minor cosmetic glitch, typo, slight alignment issue, or rare edge case with minimal impact. |

### Priority (How urgently should the team fix it?)

| Priority | Definition |
| --- | --- |
| **P1 (Immediate)** | Fix immediately — blocks testing or severely impacts all users. |
| **P2 (High)** | Fix in the next patch/release — important feature broken or major UX blocker. |
| **P3 (Normal)** | Schedule in standard backlog — moderate impact or workaround exists. |
| **P4 (Low)** | Nice to fix when convenient — minor polish or low-impact edge case. |

---

## 3. Master Issue Log (Populate After Testing)

*(Leave empty until real issues are observed during manual testing.)*

| ID | Title | Classification | Severity | Priority | Linked TC | Status | Evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| *(None yet)* | — | — | — | — | — | — | — |

---

## 4. Copy-Paste Bug Report Template

Copy the block below for each real finding and assign the next unique ID (`BUG-001`, `BUG-002`, etc. for defects; `UI-001` for usability improvements; `FR-001` for feature requests).

```markdown
### [BUG-XXX] <Short, Specific Title Describing What Happened and Where>

| Field | Details |
| --- | --- |
| **Bug ID** | `BUG-XXX` |
| **Bug Title** | `<Clear one-line summary>` |
| **Description** | `<Brief explanation of the issue, why it matters, and what part of Code0 is affected>` |
| **Environment** | OS: `<e.g., Windows 11>` / VS Code: `<version>` / Code0: `<version>` / Provider & Model: `<name>` / Repo & Commit: `<repo @ SHA>` |
| **Preconditions** | `<Exact state required before starting step 1, e.g., signed in, repo indexed>` |
| **Steps to Reproduce** | 1. `<Step 1>`<br>2. `<Step 2>`<br>3. `<Step 3>`<br>4. `<Exact prompt entered, if applicable>` |
| **Expected Result** | `<What should have happened>` |
| **Actual Result** | `<What actually happened — quote exact error messages or inaccurate output>` |
| **Severity** | `Critical / High / Medium / Low` |
| **Priority** | `P1 / P2 / P3 / P4` |
| **Reproducibility** | `Always (3/3) / Intermittent (X/3) / Once (1/1) / Unable to Reproduce` |
| **Screenshot / Video Evidence** | `<Relative link, e.g., ../05_Evidence/screenshots/BUG-001_TC-XXX_Desc.png>` |
| **Bug Classification** | `Confirmed Defect / Usability Improvement / Feature Request` |
| **Current Status** | `New / Open / Confirmed / Duplicate / Deferred / Fixed / Closed` |

**Additional Notes / Logs (Optional):**
- Related Test Case ID: `TC-XXX`
- VS Code Output / Console Log snippet: `<paste relevant lines only, with secrets redacted>`
```

---

## 5. Recorded Issues

*(Add completed reports below this line only after you actually execute tests and confirm real observations.)*
