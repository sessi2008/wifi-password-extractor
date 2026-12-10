# GitHub repository setup / Configuration du dépôt

## Repository identity / Identité du dépôt

- **Repository name:** `wifi-password-extractor`
- **Short description (About):** `Portable Windows utility to report locally saved Wi-Fi profiles. Python, netsh, PDF/TXT reports.`
- **Website:** leave blank until an official project website exists.
- **Visibility:** Public (as requested).
- **Suggested social preview:** 1280 × 640 px. Use the project name, a short subtitle (`Windows Wi-Fi profile reports`), and a simple Windows/Python visual. Do not show real Wi-Fi names, passwords, personal data, or fake download counts.

## GitHub Topics / Mots-clés du dépôt

Add these topics in the repository's **About → Topics** area. They are intentionally relevant rather than repetitive:

`python` · `wifi` · `windows` · `networking` · `netsh` · `pyinstaller` · `reportlab` · `wifi-profiles` · `network-administration` · `system-administration` · `pdf-report` · `windows-utility` · `portable-app` · `python-application` · `sha256`

Avoid misleading topics such as `wifi-hacking`, `password-cracking`, `pentesting`, `malware`, or `wireless-exploit`: they do not accurately describe the intended authorized local reporting use of this project.

## About settings

1. Open the repository on GitHub.com.
2. In the right-hand **About** area, click the gear icon.
3. Paste the short description above.
4. Add the topics listed above one by one.
5. Leave Website blank unless you have a real project page.
6. Save the changes.

## Before the first public push

1. Confirm the GitHub account that will own the repository.
2. Review the script and documentation for personal information.
3. Confirm no `.BRAVA` folder, PDF/TXT report, real credential, or local log is staged.
4. Keep the current `LICENSE` choice deliberate: public visibility alone does not grant reuse rights. Do not claim an open-source license unless you replace it with a license you have chosen.
5. Add the repository topics and About description.
6. Enable Issues only if you intend to review and respond to reports.
7. Publish `v1.0.0` only after testing the executable on an authorized Windows computer.

## Release assets

The release workflow is designed to attach these files to a GitHub Release:

- `WiFiExtractor.exe` — standalone Windows executable.
- `wifi-password-extractor-vX.Y.Z-source.zip` — source archive for the tagged version.
- `SHA256SUMS.txt` — SHA-256 checksums for the executable and source archive.

The release is not complete until the GitHub Actions workflow succeeds and the downloaded files have been tested and verified.

## Suggested release title and notes

**Title:** `WiFi Password Extractor v1.0.0`

**Short summary:** `First public release of the portable Windows Wi-Fi profile reporting utility.`

Describe only features that are present and tested in the tagged source. Mention Windows compatibility, PDF/TXT output, the `.BRAVA` output directory, authorized-use requirement, and the SHA-256 verification instructions. Do not claim that the executable has been tested on every Windows version.
