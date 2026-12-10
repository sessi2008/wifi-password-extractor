# Releases and checksums / Versions et checksums

## Automated release

The workflow `.github/workflows/release.yml` runs when a tag matching `v*.*.*` is pushed. It builds `WiFiExtractor.exe` on Windows with PyInstaller, creates a ZIP of the tagged source, calculates SHA-256 hashes, and attaches all three files to a GitHub Release.

Le workflow `.github/workflows/release.yml` se déclenche lorsqu'un tag au format `v*.*.*` est envoyé. Il compile `WiFiExtractor.exe` sous Windows avec PyInstaller, crée un ZIP du code source correspondant au tag, calcule les empreintes SHA-256 et joint les trois fichiers à une Release GitHub.

## First release / Première version

```bash
git add .
git commit -m "Prepare v1.0.0 release"
git push origin main
git tag v1.0.0
git push origin v1.0.0
```

Wait for the GitHub Actions workflow to finish, then inspect the GitHub **Releases** page.

Attends la fin du workflow GitHub Actions, puis vérifie la page **Releases** du dépôt.

## Verify a downloaded file / Vérifier un fichier téléchargé

On Windows PowerShell:

```powershell
Get-FileHash .\WiFiExtractor.exe -Algorithm SHA256
```

Compare the displayed hash with the matching line in `SHA256SUMS.txt`. The checksum confirms file integrity relative to the published checksum file; it does not by itself prove who built or signed the executable.

Sous Windows PowerShell, compare le résultat de la commande avec la ligne correspondante dans `SHA256SUMS.txt`. Le checksum permet de vérifier l'intégrité par rapport au fichier de sommes publié ; il ne prouve pas à lui seul l'identité du compilateur ni la signature de l'exécutable.
