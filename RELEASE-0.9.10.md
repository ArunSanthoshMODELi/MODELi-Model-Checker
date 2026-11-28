**Release title:** MODELi Revit Checker 0.9.10-beta
**Tag:** v0.9.10-beta  (tick "Set as a pre-release")
**Files to attach:** `ModeliRevitChecker-0.9.10-beta.zip` (that one file is enough)

---

Beta for Autodesk Revit 2025, 2026 and 2027.

### Install
1. Unzip and close Revit.
2. Double-click `ModeliRevitChecker-0.9.10-beta.msi`.
3. Open Revit, then MODELi tab, then **Model Checker**.

The zip also holds: an all-users installer for company PCs, the user guide, the tester guide, the IT deployment note and the release notes.

### What's in this version
- Model health, warnings, information and classification, naming, coordination, performance and delivery checks, with a score and a submission-readiness verdict
- Overlaps and duplicates between host and linked models, with isolate in 3D or floor plan
- Parameter Validation by category, family and type
- Purge data on Model Health
- Privacy fix: the files no longer contain the build computer's folder names or user name

### Known limits
- Linked elements can only be isolated down to category and type, not as single elements.
- The installer is **not code-signed**. Windows may warn or, with Smart App Control on, block it.
- Overlaps and Parameter Validation have been tested on a small number of models so far.

### Verify
- SHA-256 of the zip: `70005BD433D51818D325B25D6FE0759163ED38B295C541EAB8C0DFD694ED7D2E`
- VirusTotal: https://www.virustotal.com/gui/file/70005bd433d51818d325b25d6fe0759163ed38b295c541eab8c0dfd694ed7d2e (0 of 64 vendors flagged it)

### Feedback
Open an Issue on this page: click **Issues**, then **New issue**.
