# Security

If you find a security problem in MODELi Revit Checker, please report it privately: open the **Security** tab of this repository and click **Report a vulnerability**. Please don't post it as a public Issue. I will reply as soon as I can and fix confirmed problems in the next release.

**What the add-in does and doesn't do**
- It makes no network connections and sends no data anywhere.
- It runs only inside Revit, only when you click **Model Checker**.
- It reads the open model and its links. It doesn't modify model elements.
- It has no services, scheduled tasks or startup entries.
- It stores settings and history only in `%AppData%\MODELi\RevitChecker`.

**Verify a download:** compare the SHA-256 of the file with the value on the release page.
