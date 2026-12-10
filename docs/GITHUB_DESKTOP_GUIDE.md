# Publish with GitHub Desktop / Publier avec GitHub Desktop

This guide uses GitHub Desktop for normal Git operations. The only optional terminal step is creating and pushing a version tag if your installed GitHub Desktop version does not expose tag creation in its menus.

## 1. Add the prepared project

1. Extract the project ZIP to a normal folder, for example `Documents\GitHub\wifi-password-extractor`.
2. Open GitHub Desktop.
3. Choose **File → Add Local Repository…**.
4. Browse to the extracted `wifi-password-extractor` folder (the folder that directly contains `README.md` and `WiFiExtractor.py`).
5. Click **Add Repository**.
6. If GitHub Desktop says the folder is not a Git repository, do not create a nested repository inside it. Choose **Create a repository** only for this same folder, with the project files already in it, and do not initialize another README, .gitignore, or license.

## 2. First commit

1. Open the **Changes** tab.
2. Review the file list. Make sure `.BRAVA`, `*.pdf`, real reports, credentials, and local logs are not included.
3. In **Summary**, enter: `Prepare repository for v1.0.0`.
4. In **Description**, enter: `Add bilingual documentation, project policies, and automated Windows release workflow.`
5. Click **Commit to main**.

## 3. Publish the repository

1. Click **Publish repository** in the top bar.
2. Repository name: `wifi-password-extractor`.
3. Description: `Portable Windows utility to report locally saved Wi-Fi profiles. Python, netsh, PDF/TXT reports.`
4. Select **Keep this code private**. The repository must remain private until the owner explicitly authorizes public publication.
5. Click **Publish Repository**.

## 4. Add GitHub Topics

Topics are managed on GitHub.com, not in the local commit screen:

1. Open the repository page in your browser.
2. In the right-hand **About** panel, click the gear icon.
3. Enter the description above.
4. Add these topics: `python`, `wifi`, `windows`, `networking`, `netsh`, `pyinstaller`, `reportlab`, `wifi-profiles`, `network-administration`, `system-administration`, `pdf-report`, `windows-utility`, `portable-app`, `python-application`, `sha256`.
5. Save.

## 5. Push later commits

After editing files, return to GitHub Desktop, review the Changes tab, write a meaningful summary, click **Commit to main**, then click **Push origin**.

## 6. Create the first version tag

Only create `v1.0.0` after the code and the packaged executable have been tested on a Windows computer you own or are authorized to administer.

If your GitHub Desktop version provides **Repository → Create Tag…**:

1. Make sure the latest `main` commit is pushed (**Fetch origin**, then **Push origin** if needed).
2. Choose **Repository → Create Tag…**.
3. Tag name: `v1.0.0`.
4. Create the tag on the latest release-ready commit.
5. Push the tag if GitHub Desktop prompts you. If it does not offer tag pushing, use the optional commands below.

Optional PowerShell fallback, run from the repository folder:

```powershell
git tag v1.0.0
git push origin v1.0.0

Pushing the tag triggers .github/workflows/release.yml. Open the repository's Actions tab and wait for Build and publish Windows release to finish successfully.

7. Verify the GitHub Release
Open Releases on GitHub.com.

Confirm a release named WiFi Password Extractor v1.0.0 exists.

Confirm these four files are attached:

WiFiExtractor.exe

WiFiExtractor.py

wifi-password-extractor-v1.0.0-source.zip

SHA256SUMS.txt

Download the EXE and test it locally before announcing the release.

Verify each downloaded file's hash in PowerShell:

powershell
Get-FileHash .\WiFiExtractor.exe -Algorithm SHA256
Get-FileHash .\WiFiExtractor.py  -Algorithm SHA256
Get-FileHash .\wifi-password-extractor-v1.0.0-source.zip -Algorithm SHA256
Compare each Hash value with the matching line in SHA256SUMS.txt. The values must match exactly.

Important
A tag only triggers the automated release; it does not prove the executable is safe, reliable, or compatible with every computer. Inspect the Actions logs and test the release before sharing it. Reports may contain plaintext Wi-Fi credentials: never upload them to GitHub.

Version française
Ce guide décrit le parcours avec GitHub Desktop. Les commandes PowerShell ne sont qu'une solution de secours pour envoyer un tag si ta version de GitHub Desktop ne propose pas cette action.

Décompresse l'archive dans un dossier normal, par exemple Documents\GitHub\wifi-password-extractor.

Dans GitHub Desktop, choisis File → Add Local Repository… et sélectionne le dossier qui contient directement README.md et WiFiExtractor.py.

Si GitHub Desktop indique que le dossier n'est pas un dépôt Git, crée le dépôt dans ce même dossier. Ne crée pas un deuxième dossier imbriqué et ne génère pas un autre README, .gitignore ou fichier de licence.

Dans Changes, vérifie les fichiers. Ne valide jamais .BRAVA, les rapports PDF/TXT, les mots de passe ou les journaux locaux.

Résumé du premier commit : Prepare repository for v1.0.0.

Description du commit : Add bilingual documentation, project policies, and automated Windows release workflow.

Clique sur Commit to main, puis Publish repository. Nom : wifi-password-extractor. Coche Keep this code private : le dépôt doit rester privé jusqu'à autorisation explicite du propriétaire.

Sur GitHub.com, dans About → roue dentée, ajoute la description et les 15 topics indiqués à la section 4.

Pour publier les modifications suivantes : commit dans GitHub Desktop, puis Push origin.

Une fois la version testée, crée le tag v1.0.0 sur le dernier commit prêt à être publié. Utilise Repository → Create Tag… si disponible, puis envoie le tag.

Vérifie l'exécution du workflow dans Actions, puis la présence des quatre fichiers dans Releases : WiFiExtractor.exe, WiFiExtractor.py, wifi-password-extractor-v1.0.0-source.zip et SHA256SUMS.txt.

Télécharge le .exe, teste-le, puis vérifie les empreintes SHA-256 avec Get-FileHash et compare-les à SHA256SUMS.txt.

Ne publie jamais les rapports générés : ils peuvent contenir des mots de passe Wi-Fi en clair.

text

---

## 7. `README.md` (complet)

```markdown
<p align="center">
  <h1 align="center">WiFi Password Extractor</h1>
  <p align="center"><strong>A portable Windows utility for locally stored Wi-Fi profile reporting.</strong></p>
  <p align="center">
    <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" alt="Python"></a>
    <img src="https://img.shields.io/badge/Platform-Windows-0078D6?logo=windows&logoColor=white" alt="Windows">
    <img src="https://img.shields.io/badge/Output-PDF%20%7C%20TXT-informational" alt="PDF and TXT">
    <img src="https://img.shields.io/badge/Use-Authorized%20only-orange" alt="Authorized use only">
    <img src="https://img.shields.io/badge/Documentation-EN%20%7C%20FR-blueviolet" alt="Bilingual documentation">
  </p>
</p>

<p align="center">
  <a href="#english">English</a> · <a href="#français">Français</a>
</p>

---

<a id="english"></a>
## English

### Overview

**WiFi Password Extractor** is a small Python utility for Windows. It lists locally saved wireless profiles and creates a local report containing profile names and credentials that Windows makes available to the running account.

The supplied script is intended to be run on a Windows computer and can be packaged as a standalone executable for authorized portable use.

### Features

- Detects saved Wi-Fi profiles through Windows `netsh`.
- Attempts to read locally stored credentials available to the current execution context.
- Generates a formatted PDF report.
- Falls back to a TXT report if PDF generation fails.
- Creates a `.BRAVA` output directory next to the script or packaged executable.
- Includes basic computer, account and timestamp information in reports.

### Project structure

```text
wifi-password-extractor/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── workflows/
│   └── PULL_REQUEST_TEMPLATE.md
├── docs/
├── WiFiExtractor.py
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── DISCLAIMER.md
├── SECURITY.md
└── .gitignore
Requirements
Windows 10 or Windows 11.

Python 3.x to run from source.

reportlab to generate PDF reports.

Windows WLAN service and netsh WLAN commands.

Run from source
powershell
py -m pip install reportlab
py WiFiExtractor.py
Build a portable executable
Install PyInstaller:

powershell
py -m pip install pyinstaller reportlab
Build the executable:

powershell
py -m PyInstaller --onefile --noconsole --name WiFiExtractor --hidden-import reportlab WiFiExtractor.py
The executable is created in dist/. Test it on a machine you own or are explicitly authorized to administer before distributing it.

Output
The script writes its output to .BRAVA beside the script or executable:

text
.BRAVA/
├── wifi_passwords.pdf
├── wifi_passwords.txt
├── info.txt
└── error.log
Only the files relevant to the execution outcome will be created. The folder's hidden/system attributes are not encryption or access control.

Security and responsible use
This program handles sensitive network authentication data. Use it only on computers and Wi-Fi profiles you own or are explicitly authorized to administer. Do not collect, retain, or share credentials without the network owner's informed permission.

Generated reports may contain plaintext passwords. Store them securely, restrict access, and delete them when no longer needed. Never commit real reports, credentials, or machine-specific output to this repository.

See DISCLAIMER.md and SECURITY.md.

Limitations
Windows-specific; it is not a cross-platform Wi-Fi utility.

Results depend on the profiles stored on the computer and the permissions available to the executing account.

It does not discover passwords for networks that have never been saved on the computer.

The .BRAVA folder is hidden using Windows attributes; it is not encrypted.

Contributing
Bug reports and improvements are welcome. Read CONTRIBUTING.md before opening an issue or pull request.

Author
Sessi K.Krak

<a id="français"></a>

Français
Présentation
WiFi Password Extractor est un petit utilitaire Python destiné à Windows. Il répertorie les profils Wi-Fi enregistrés localement et génère un rapport contenant les noms des profils ainsi que les identifiants que Windows rend accessibles au compte qui exécute le programme.

Le script fourni est conçu pour Windows et peut être empaqueté en exécutable autonome pour une utilisation portable autorisée.

Fonctionnalités
Détecte les profils Wi-Fi enregistrés à l'aide de netsh.

Tente de lire les identifiants stockés localement et accessibles au contexte d'exécution.

Génère un rapport PDF mis en forme.

Produit un rapport TXT si la génération PDF échoue.

Crée un dossier de sortie .BRAVA à côté du script ou de l'exécutable.

Ajoute aux rapports des informations de base sur l'ordinateur, le compte et la date.

Prérequis
Windows 10 ou Windows 11.

Python 3.x pour exécuter le script source.

reportlab pour générer les rapports PDF.

Service WLAN de Windows et commandes WLAN de netsh.

Exécution depuis les sources
powershell
py -m pip install reportlab
py WiFiExtractor.py
Création d'un exécutable portable
Installer PyInstaller :

powershell
py -m pip install pyinstaller reportlab
Créer l'exécutable :

powershell
py -m PyInstaller --onefile --noconsole --name WiFiExtractor --hidden-import reportlab WiFiExtractor.py
L'exécutable est créé dans dist/. Testez-le sur une machine qui vous appartient ou que vous êtes explicitement autorisé à administrer avant toute distribution.

Fichiers générés
Le script crée le dossier .BRAVA à côté du script ou de l'exécutable :

text
.BRAVA/
├── wifi_passwords.pdf
├── wifi_passwords.txt
├── info.txt
└── error.log
Seuls les fichiers correspondant au résultat de l'exécution sont créés. Les attributs caché/système du dossier ne constituent ni un chiffrement ni un contrôle d'accès.

Sécurité et utilisation responsable
Ce programme manipule des données d'authentification réseau sensibles. Utilisez-le uniquement sur des ordinateurs et des profils Wi-Fi qui vous appartiennent ou que vous êtes explicitement autorisé à administrer. Ne collectez, ne conservez et ne partagez aucun identifiant sans l'accord éclairé du propriétaire du réseau.

Les rapports générés peuvent contenir des mots de passe en clair. Protégez-les, limitez leur accès et supprimez-les lorsqu'ils ne sont plus nécessaires. Ne publiez jamais de rapports réels, d'identifiants ou de données propres à une machine dans ce dépôt.

Consultez DISCLAIMER.md et SECURITY.md.

Limites
Fonctionne uniquement sous Windows.

Les résultats dépendent des profils présents sur l'ordinateur et des autorisations du compte qui exécute le programme.

Ne retrouve pas les mots de passe des réseaux qui n'ont jamais été enregistrés sur l'ordinateur.

Le dossier .BRAVA est masqué à l'aide des attributs Windows ; il n'est pas chiffré.

Contributions
Les rapports de bugs et les améliorations sont les bienvenus. Consultez CONTRIBUTING.md avant d'ouvrir une issue ou une pull request.

Auteur
Sessi K.Krak

Automated Windows builds and releases / Compilation et publications automatiques
A GitHub Actions workflow builds the standalone Windows executable with PyInstaller when a version tag matching v*.*.* is pushed. It also includes the source script WiFiExtractor.py, creates a ZIP archive of the tagged source, and generates a SHA256SUMS.txt file containing SHA-256 checksums for all three downloadable artifacts (EXE, PY, ZIP). The workflow publishes these files in a GitHub Release automatically, and it fails if any required artifact is missing.

Le workflow GitHub Actions compile l'exécutable Windows autonome avec PyInstaller lorsqu'un tag de version au format v*.*.* est envoyé. Il inclut également le script source WiFiExtractor.py, prépare une archive ZIP du code source correspondant au tag et un fichier SHA256SUMS.txt contenant les empreintes SHA-256 des trois artefacts téléchargeables (EXE, PY, ZIP). Ces fichiers sont joints automatiquement à une Release GitHub, et le workflow échoue si un artefact requis est manquant.

Publish the first version / Publier la première version
Commit and push the repository to GitHub.

Create and push the version tag: git tag v1.0.0 then git push origin v1.0.0.

Open the Actions tab and wait for Build and publish Windows release to complete successfully.

Open Releases and verify that all four files are attached: WiFiExtractor.exe, WiFiExtractor.py, wifi-password-extractor-v1.0.0-source.zip, and SHA256SUMS.txt.

The executable is built on a GitHub-hosted Windows runner. It has not been locally tested on every Windows version; test it on a Windows machine before distributing it.