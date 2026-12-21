# Evidence Folder Guide

This folder stores all **real** screenshots, screen recordings, exported logs, and raw notes captured during your manual testing of **Code0 (CodeZero)**.

> **Important:** Do **not** place fake, mocked, or placeholder screenshots here. Every file stored here must correspond to an actual test run performed by you.

---

## 1. Recommended Folder Structure

Create these subfolders as you start executing tests:

```text
05_Evidence/
├── README.md                  # This guide & master evidence index
├── screenshots/               # PNG/JPG captures of UI states, answers, and bugs
├── videos/                    # MP4/GIF recordings of workflows or reproduction steps
├── logs/                      # TXT/LOG exports from VS Code Output / Developer Tools
└── notes/                     # Raw copied AI responses or exploratory testing notes
```

---

## 2. File Naming Convention

Use consistent, searchable filenames that tie every artifact back to its Test Case ID, Bug ID, or Regression ID:

| Evidence Type | Naming Format | Format Example (Template Only) |
| --- | --- | --- |
| **Test Case Screenshot** | `<TC-ID>_<ShortDesc>_<Status>.png` | `TC-007_RepoSummary_Pass.png` |
| **Bug Screenshot** | `<BUG-ID>_<TC-ID>_<ShortDesc>.png` | `BUG-001_TC-013_CrossFileError.png` |
| **Regression Screenshot** | `<REG-ID>_<ShortDesc>_<Status>.png` | `REG-001_LoginFlow_Pass.png` |
| **Video Recording** | `<ID>_<ShortDesc>.mp4` | `BUG-002_TC-028_ReloadFreeze.mp4` |
| **Log File** | `<ID>_<Source>_<YYYYMMDD>.txt` | `TC-030_VSCodeOutput_20261221.txt` |
| **Raw Response Text** | `<TC-ID>_Response_Run<N>.md` | `TC-017_Response_Run1.md` |

Rules:
- Use underscores (`_`) instead of spaces.
- Keep descriptions short and clear.
- Always reference the exact filename in `03_Test_Execution/Test_Execution_Report.md` and `04_Bug_Reports/Bug_Report_Template.md`.

---

## 3. How to Capture Evidence on Windows

1. **Quick Screenshot (Preferred for static screens):**
   - Press `Win + Shift + S` → drag to select the VS Code window or Code0 panel → paste into Paint or save directly from Snipping Tool as `.png`.
   - Tip: Capture enough context so a reviewer can see the **prompt you asked**, **Code0's response**, and (when verifying accuracy) the **actual repo file** side by side if possible.
2. **Screen Recording (Preferred for freezes, crashes, or multi-step bugs):**
   - Press `Win + Shift + R` (Windows 11 Snipping Tool screen recorder) or `Win + Alt + R` (Xbox Game Bar) or use OBS Studio.
   - Keep bug videos short (10–45 seconds) showing the issue cleanly from start to finish.
3. **VS Code Logs (Helpful for errors, auth issues, and crashes):**
   - Open `View → Output` (`Ctrl + Shift + U`), select the **CodeZero / Code0** channel (if listed) or **Log (Extension Host)** from the dropdown, copy relevant errors into a `.txt` file.
   - For UI errors, open `Help → Toggle Developer Tools` → **Console** tab and capture any red error messages related to Code0.

---

## 4. Privacy & Security Checklist (Before Submission)

Before sharing this folder with Frigga Cloud, verify that **none** of your screenshots, videos, or logs expose:

- [ ] API keys, access tokens, or `.env` secrets
- [ ] Passwords or session cookies
- [ ] Personal email addresses (unless intended) or unrelated browser tabs
- [ ] Private/confidential repositories belonging to another employer or client

Blur, crop, or redact sensitive values before saving the final file.

---

## 5. Evidence Index

Update this table **only after** you capture real evidence files.

| Evidence ID | File Path (relative to `05_Evidence/`) | Related ID (`TC` / `BUG` / `REG`) | Capture Type | Date Captured | Brief Description |
| --- | --- | --- | --- | --- | --- |
| `EV-001` | `[Pending]` | `[e.g., TC-001]` | `[Screenshot / Video / Log / Note]` | `[YYYY-MM-DD]` | `[What this file shows]` |

*(Add new rows as you collect evidence. Remove the example placeholder row once real entries are added.)*
