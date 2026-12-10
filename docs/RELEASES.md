# Releases and checksums / Versions et checksums

## Automated release

The workflow `.github/workflows/release.yml` runs when a tag matching `v*.*.*` is pushed. It builds `WiFiExtractor.exe` on Windows with PyInstaller, includes the source file `WiFiExtractor.py`, creates a ZIP of the tagged source, computes SHA-256 hashes for all three downloadable artifacts (EXE, PY, ZIP), and attaches the four resulting files to a GitHub Release.

Le workflow `.github/workflows/release.yml` se déclenche lorsqu'un tag au format `v*.*.*` est envoyé. Il compile `WiFiExtractor.exe` sous Windows avec PyInstaller, inclut le fichier source `WiFiExtractor.py`, crée un ZIP du code source correspondant au tag, calcule les empreintes SHA-256 des trois artefacts téléchargeables (EXE, PY, ZIP) et joint les quatre fichiers résultants à une Release GitHub.

## First release / Première version

```bash
git add .
git commit -m "Prepare v1.0.0 release"
git push origin main
git tag v1.0.0
git push origin v1.0.0

Wait for the GitHub Actions workflow to finish, then inspect the GitHub Releases page. The release must contain exactly four assets: WiFiExtractor.exe, WiFiExtractor.py, wifi-password-extractor-vX.Y.Z-source.zip, and SHA256SUMS.txt. If any of them is missing, the workflow fails on purpose.

Attends la fin du workflow GitHub Actions, puis vérifie la page Releases du dépôt. La release doit contenir exactement quatre fichiers : WiFiExtractor.exe, WiFiExtractor.py, wifi-password-extractor-vX.Y.Z-source.zip et SHA256SUMS.txt. Si l'un d'eux manque, le workflow échoue volontairement.

Verify a downloaded file / Vérifier un fichier téléchargé
On Windows PowerShell:

powershell
Get-FileHash .\WiFiExtractor.exe -Algorithm SHA256
Get-FileHash .\WiFiExtractor.py  -Algorithm SHA256
Get-FileHash .\wifi-password-extractor-v1.0.0-source.zip -Algorithm SHA256
Compare each displayed hash with the matching line in SHA256SUMS.txt. The checksum confirms file integrity relative to the published checksum file; it does not by itself prove who built or signed the executable. See VERIFY.md for an automated verification script.

Sous Windows PowerShell, compare chaque résultat avec la ligne correspondante dans SHA256SUMS.txt. Le checksum permet de vérifier l'intégrité par rapport au fichier de sommes publié ; il ne prouve pas à lui seul l'identité du compilateur ni la signature de l'exécutable. Voir VERIFY.md pour un script de vérification automatisé.

text

---

## 4. `docs/VERIFY.md` (complet, nouveau fichier)

```markdown
# Verify downloaded files / Vérifier les fichiers téléchargés

## English

Every GitHub Release publishes a `SHA256SUMS.txt` file listing the SHA-256 hash of each downloadable artifact:

- `WiFiExtractor.exe`
- `WiFiExtractor.py`
- `wifi-password-extractor-vX.Y.Z-source.zip`

A checksum lets you confirm that a file you downloaded is byte-for-byte identical to the file the release workflow produced. It does **not** by itself prove who built the file, nor that the file is safe to run. Always test the executable on a machine you own or are authorized to administer.

### PowerShell (Windows 10/11)

Place the three downloaded files and `SHA256SUMS.txt` in the same folder, then run:

```powershell
$manifest = Get-Content .\SHA256SUMS.txt
foreach ($line in $manifest) {
    if ($line -match '^([a-f0-9]{64})\s+(.+)$') {
        $expected = $matches[1]
        $file     = $matches[2]
        if (Test-Path -LiteralPath $file) {
            $actual = (Get-FileHash -Algorithm SHA256 -LiteralPath $file).Hash.ToLower()
            if ($actual -eq $expected) {
                Write-Host "OK       $file" -ForegroundColor Green
            } else {
                Write-Host "MISMATCH $file" -ForegroundColor Red
                Write-Host "  expected: $expected"
                Write-Host "  actual  : $actual"
            }
        } else {
            Write-Host "MISSING  $file" -ForegroundColor Yellow
        }
    }
}
Français
Chaque Release GitHub publie un fichier SHA256SUMS.txt listant l'empreinte SHA-256 de chaque artefact téléchargeable :

WiFiExtractor.exe

WiFiExtractor.py

wifi-password-extractor-vX.Y.Z-source.zip

Un checksum permet de confirmer qu'un fichier téléchargé est identique, octet pour octet, à celui produit par le workflow de release. Il ne prouve pas à lui seul qui a compilé le fichier, ni qu'il est sûr à exécuter. Testez toujours l'exécutable sur une machine qui vous appartient ou que vous êtes autorisé à administrer.

PowerShell (Windows 10/11)
Placez les trois fichiers téléchargés et SHA256SUMS.txt dans le même dossier, puis exécutez :

powershell
$manifest = Get-Content .\SHA256SUMS.txt
foreach ($line in $manifest) {
    if ($line -match '^([a-f0-9]{64})\s+(.+)$') {
        $expected = $matches[1]
        $file     = $matches[2]
        if (Test-Path -LiteralPath $file) {
            $actual = (Get-FileHash -Algorithm SHA256 -LiteralPath $file).Hash.ToLower()
            if ($actual -eq $expected) {
                Write-Host "OK       $file" -ForegroundColor Green
            } else {
                Write-Host "ECHEC    $file" -ForegroundColor Red
                Write-Host "  attendu : $expected"
                Write-Host "  obtenu  : $actual"
            }
        } else {
            Write-Host "MANQUANT $file" -ForegroundColor Yellow
        }
    }
}
text

---

## 5. `docs/REPOSITORY_SETUP.md` (complet)

```markdown
# GitHub repository setup / Configuration du dépôt

## Repository identity / Identité du dépôt

- **Repository name:** `wifi-password-extractor`
- **Short description (About):** `Portable Windows utility to report locally saved Wi-Fi profiles. Python, netsh, PDF/TXT reports.`
- **Website:** leave blank until an official project website exists.
- **Visibility:** Private until the owner explicitly authorizes public publication.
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
8. Do not switch the repository to public until the owner has explicitly approved it.

## Release assets

The release workflow is designed to attach these four files to a GitHub Release:

- `WiFiExtractor.exe` — standalone Windows executable.
- `WiFiExtractor.py` — source script for the tagged version.
- `wifi-password-extractor-vX.Y.Z-source.zip` — source archive for the tagged version.
- `SHA256SUMS.txt` — SHA-256 checksums for the executable, the source script, and the source archive.

The release is not complete until the GitHub Actions workflow succeeds, `fail_on_unmatched_files` has accepted all four artifacts, and the downloaded files have been tested and verified.

## Suggested release title and notes

**Title:** `WiFi Password Extractor v1.0.0`

**Short summary:** `First public release of the portable Windows Wi-Fi profile reporting utility.`

Describe only features that are present and tested in the tagged source. Mention Windows compatibility, PDF/TXT output, the `.BRAVA` output directory, authorized-use requirement, and the SHA-256 verification instructions. Do not claim that the executable has been tested on every Windows version.