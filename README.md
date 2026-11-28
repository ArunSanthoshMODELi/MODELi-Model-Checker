# MODELi Revit Checker (beta)

A model health check for **Autodesk Revit 2025, 2026 and 2027**. It audits your model and its linked models, scores the result, and takes you straight to each problem in the model.

> **Beta.** Free to try. Please test it on a copy of a model first and tell me what you find.

<!-- Add 2-3 screenshots here (use a sample model such as Snowdon Towers, not a client project):
![Overview](images/overview.png) -->

## What it checks

- **Model health:** unplaced and unenclosed rooms, duplicate room numbers, levels, in-place families, elements far from the origin, purgeable elements
- **Revit warnings:** counts, critical warnings, duplicates and overlaps
- **Information and classification:** parameter completeness, OmniClass, Uniclass, COBie
- **Standards and delivery:** naming rules, sheets, revisions, submission readiness
- **Coordination:** links, shared coordinates, worksets
- **Overlaps and duplicates:** clashes between host and linked models
- **Parameter Validation:** your own "is this filled in?" checks by category, family and type

Click any finding to isolate the element in a 3D view or open its floor plan. Every check is explained in the [user guide](USER-GUIDE.md).

## Download

Go to the **[Releases page](../../releases/latest)** and download `ModeliRevitChecker-0.9.10-beta.zip`.

## Install

1. Unzip the file and **close Revit**.
2. Double-click `ModeliRevitChecker-0.9.10-beta.msi` and follow the steps. No administrator rights are needed.
3. Open Revit. On the **MODELi** tab, click **Model Checker**, then **Run audit**.

To remove it: Windows Settings, Apps, **MODELi Revit Checker (Beta)**, Uninstall.

## Is it safe?

- **No internet access.** The add-in contains no code that connects to the internet. Nothing is sent to me or anyone else.
- **Your model is only read.** The only things it creates are review views and view filters named "MODELi ...", when you use Isolate. You can delete them.
- **Your data stays on your PC** in `%AppData%\MODELi\RevitChecker`.
- **Virus scan:** [VirusTotal result: 0 of 64 vendors flagged it](https://www.virustotal.com/gui/file/70005bd433d51818d325b25d6fe0759163ed38b295c541eab8c0dfd694ed7d2e).
- **Verify the file** before installing. In PowerShell run:
  `Get-FileHash .\ModeliRevitChecker-0.9.10-beta.zip -Algorithm SHA256`
  The result must match this:
  `70005BD433D51818D325B25D6FE0759163ED38B295C541EAB8C0DFD694ED7D2E`

**The installer is not digitally signed yet.** Windows may show "Windows protected your PC": click **More info**, then **Run anyway**. On a PC with **Smart App Control** turned on, Windows can block it completely. Company PCs may need their IT team to approve it. Give them [IT-DEPLOYMENT.md](IT-DEPLOYMENT.md): it lists every file installed and an all-users installer.

## Feedback

I would like to hear what works and what doesn't.

- **Quick feedback form:** PASTE-FEEDBACK-FORM-LINK-HERE
- **Bugs and ideas:** open an [Issue](../../issues) on this page
- **Email:** PASTE-EMAIL-HERE

When you report a problem, please include your Revit version, the add-in version (click the MODELi logo on the ribbon), and a screenshot. **Check the screenshot first** and blur project names, client names and your user name.

## Updates

New versions appear on the [Releases page](../../releases) with release notes. To update, close Revit and run the new installer. It replaces the old one and keeps your settings.

## Terms

Beta software, provided as is, without warranty. Free for testing and evaluation. All rights reserved by MODELi. Please don't redistribute the files. Link to this page instead.
