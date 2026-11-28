# MODELi Revit Checker – information for IT

Add-in for Autodesk Revit 2025, 2026 and 2027 that checks a BIM model and shows the results in a window. Publisher: MODELi.

## What it does and does not do
- Runs only inside Revit, only when the user clicks **Model Checker**.
- **No network access.** The add-in contains no code that connects to the internet or any server. Nothing is uploaded and there is no telemetry or update check.
- Reads the open Revit model and its linked models. It does not change the model.
- No services, scheduled tasks, drivers, startup entries or background processes.
- Does not touch Revit's own files or other add-ins.

## Two installers (use one, not both)
| File | Installs for | Admin rights | Location |
|---|---|---|---|
| `ModeliRevitChecker-<version>.msi` | the current user | no | `%AppData%\Autodesk\Revit\Addins\<year>\` |
| `ModeliRevitChecker-<version>-AllUsers.msi` | every user on the PC | yes | `C:\ProgramData\Autodesk\Revit\Addins\<year>\` |

Installing both would load the add-in twice in Revit. Uninstall one before using the other.

## What is installed (per Revit version found: 2025, 2026, 2027)
- `...\Addins\<year>\ModeliRevitChecker.addin`: tells Revit to load the add-in
- `...\Addins\<year>\ModeliRevitChecker\ModeliRevitChecker.dll` and `.pdb`

A Revit version that is not installed is skipped. Registry: `Software\MODELi\RevitChecker\...` (version marker only; HKCU for the per-user package, HKLM for all-users).

## Files the add-in creates when used
- `%AppData%\MODELi\RevitChecker`: settings, audit rules, local history (JSON), window position. Kept on uninstall.
- Optional report: `<project>_MODELi-Model-Checker-Report.html` next to the saved `.rvt` file (can be switched off on the History & Reports page).
- CSV or HTML exports only where the user chooses.

## Silent install, upgrade, uninstall
```
msiexec /i ModeliRevitChecker-<version>-AllUsers.msi /qn /l*v install.log
msiexec /i ModeliRevitChecker-<version>.msi /qn                 (per-user)
msiexec /x ModeliRevitChecker-<version>-AllUsers.msi /qn
```
Optional properties: `INSTALLALLVERSIONS=1` (install for all three Revit versions even if not detected), `SKIPREVIT2025=1`, `SKIPREVIT2026=1`, `SKIPREVIT2027=1`.
A newer version installs over an older one. Also removable under Windows Settings > Apps.

## Verifying the file
The package is **not code-signed yet**. Check the SHA-256 in `<file>.msi.sha256` against the file:
```
Get-FileHash .\ModeliRevitChecker-<version>-AllUsers.msi -Algorithm SHA256
```
`<version>.build.txt` lists the SHA-256 of each Revit version's DLL. IT can allow-list the file by hash. If Windows Smart App Control blocks the file, it must be allowed by IT policy or turned off on that PC, because it blocks unsigned files by design.

## Contact
MODELi – send any questions or the install log to the person who sent you this package.
