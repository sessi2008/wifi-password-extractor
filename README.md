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
├── assets/
├── docs/
├── WiFiExtractor.py
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── DISCLAIMER.md
├── SECURITY.md
└── .gitignore
```

### Requirements

- Windows 10 or Windows 11.
- Python 3.x to run from source.
- `reportlab` to generate PDF reports.
- Windows WLAN service and `netsh` WLAN commands.

### Run from source

```powershell
py -m pip install reportlab
py WiFiExtractor.py
```

### Build a portable executable

Install PyInstaller:

```powershell
py -m pip install pyinstaller reportlab
```

Build the executable:

```powershell
py -m PyInstaller --onefile --noconsole --name WiFiExtractor --hidden-import reportlab WiFiExtractor.py
```

The executable is created in `dist/`. Test it on a machine you own or are explicitly authorized to administer before distributing it.

### Output

The script writes its output to `.BRAVA` beside the script or executable:

```text
.BRAVA/
├── wifi_passwords.pdf
├── wifi_passwords.txt
├── info.txt
└── error.log
```

Only the files relevant to the execution outcome will be created. The folder's hidden/system attributes are not encryption or access control.

### Security and responsible use

This program handles sensitive network authentication data. Use it only on computers and Wi-Fi profiles you own or are explicitly authorized to administer. Do not collect, retain, or share credentials without the network owner's informed permission.

Generated reports may contain plaintext passwords. Store them securely, restrict access, and delete them when no longer needed. Never commit real reports, credentials, or machine-specific output to this repository.

See [DISCLAIMER.md](DISCLAIMER.md) and [SECURITY.md](SECURITY.md).

### Limitations

- Windows-specific; it is not a cross-platform Wi-Fi utility.
- Results depend on the profiles stored on the computer and the permissions available to the executing account.
- It does not discover passwords for networks that have never been saved on the computer.
- The `.BRAVA` folder is hidden using Windows attributes; it is not encrypted.

### Contributing

Bug reports and improvements are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

### Author

**Sessi K.Krak**

---

<a id="français"></a>
## Français

### Présentation

**WiFi Password Extractor** est un petit utilitaire Python destiné à Windows. Il répertorie les profils Wi-Fi enregistrés localement et génère un rapport contenant les noms des profils ainsi que les identifiants que Windows rend accessibles au compte qui exécute le programme.

Le script fourni est conçu pour Windows et peut être empaqueté en exécutable autonome pour une utilisation portable autorisée.

### Fonctionnalités

- Détecte les profils Wi-Fi enregistrés à l'aide de `netsh`.
- Tente de lire les identifiants stockés localement et accessibles au contexte d'exécution.
- Génère un rapport PDF mis en forme.
- Produit un rapport TXT si la génération PDF échoue.
- Crée un dossier de sortie `.BRAVA` à côté du script ou de l'exécutable.
- Ajoute aux rapports des informations de base sur l'ordinateur, le compte et la date.

### Prérequis

- Windows 10 ou Windows 11.
- Python 3.x pour exécuter le script source.
- `reportlab` pour générer les rapports PDF.
- Service WLAN de Windows et commandes WLAN de `netsh`.

### Exécution depuis les sources

```powershell
py -m pip install reportlab
py WiFiExtractor.py
```

### Création d'un exécutable portable

Installer PyInstaller :

```powershell
py -m pip install pyinstaller reportlab
```

Créer l'exécutable :

```powershell
py -m PyInstaller --onefile --noconsole --name WiFiExtractor --hidden-import reportlab WiFiExtractor.py
```

L'exécutable est créé dans `dist/`. Testez-le sur une machine qui vous appartient ou que vous êtes explicitement autorisé à administrer avant toute distribution.

### Fichiers générés

Le script crée le dossier `.BRAVA` à côté du script ou de l'exécutable :

```text
.BRAVA/
├── wifi_passwords.pdf
├── wifi_passwords.txt
├── info.txt
└── error.log
```

Seuls les fichiers correspondant au résultat de l'exécution sont créés. Les attributs caché/système du dossier ne constituent ni un chiffrement ni un contrôle d'accès.

### Sécurité et utilisation responsable

Ce programme manipule des données d'authentification réseau sensibles. Utilisez-le uniquement sur des ordinateurs et des profils Wi-Fi qui vous appartiennent ou que vous êtes explicitement autorisé à administrer. Ne collectez, ne conservez et ne partagez aucun identifiant sans l'accord éclairé du propriétaire du réseau.

Les rapports générés peuvent contenir des mots de passe en clair. Protégez-les, limitez leur accès et supprimez-les lorsqu'ils ne sont plus nécessaires. Ne publiez jamais de rapports réels, d'identifiants ou de données propres à une machine dans ce dépôt.

Consultez [DISCLAIMER.md](DISCLAIMER.md) et [SECURITY.md](SECURITY.md).

### Limites

- Fonctionne uniquement sous Windows.
- Les résultats dépendent des profils présents sur l'ordinateur et des autorisations du compte qui exécute le programme.
- Ne retrouve pas les mots de passe des réseaux qui n'ont jamais été enregistrés sur l'ordinateur.
- Le dossier `.BRAVA` est masqué à l'aide des attributs Windows ; il n'est pas chiffré.

### Contributions

Les rapports de bugs et les améliorations sont les bienvenus. Consultez [CONTRIBUTING.md](CONTRIBUTING.md) avant d'ouvrir une issue ou une pull request.

### Auteur

**Sessi K.Krak**

## Automated Windows builds and releases / Compilation et publications automatiques

A GitHub Actions workflow builds the standalone Windows executable with PyInstaller when a version tag matching `v*.*.*` is pushed. It also creates a ZIP archive of the tagged source and a `SHA256SUMS.txt` file containing SHA-256 checksums for both downloadable files. The workflow publishes these assets in a GitHub Release automatically.

Le workflow GitHub Actions compile l'exécutable Windows autonome avec PyInstaller lorsqu'un tag de version au format `v*.*.*` est envoyé. Il prépare également une archive ZIP du code source correspondant au tag et un fichier `SHA256SUMS.txt` contenant les empreintes SHA-256 des deux téléchargements. Ces fichiers sont ensuite joints automatiquement à une Release GitHub.

### Publish the first version / Publier la première version

1. Commit and push the repository to GitHub.
2. Create and push the version tag: `git tag v1.0.0` then `git push origin v1.0.0`.
3. Open the **Actions** tab and wait for **Build and publish Windows release** to complete.
4. Open **Releases** and verify that `WiFiExtractor.exe`, the source ZIP, and `SHA256SUMS.txt` are attached.

The executable is built on a GitHub-hosted Windows runner. It has not been locally tested on every Windows version; test it on a Windows machine before distributing it.

### Première publication

1. Valide et envoie le dépôt sur GitHub.
2. Crée et envoie le tag de version : `git tag v1.0.0` puis `git push origin v1.0.0`.
3. Ouvre l'onglet **Actions** et attends la fin du workflow **Build and publish Windows release**.
4. Ouvre **Releases** et vérifie la présence de `WiFiExtractor.exe`, du ZIP source et de `SHA256SUMS.txt`.

L'exécutable est compilé sur une machine Windows hébergée par GitHub. Il n'a pas été testé localement sur toutes les versions de Windows : effectue un test sur une machine Windows avant toute distribution.



## Repository metadata / Métadonnées GitHub

For GitHub discovery, the recommended repository topics are: `python`, `wifi`, `windows`, `networking`, `netsh`, `pyinstaller`, `reportlab`, `wifi-profiles`, `network-administration`, `system-administration`, `pdf-report`, `windows-utility`, `portable-app`, `python-application`, and `sha256`. These describe the actual platform, implementation, report format, and administration context without implying password cracking or unauthorized access.

Pour le référencement GitHub, les sujets recommandés sont : `python`, `wifi`, `windows`, `networking`, `netsh`, `pyinstaller`, `reportlab`, `wifi-profiles`, `network-administration`, `system-administration`, `pdf-report`, `windows-utility`, `portable-app`, `python-application` et `sha256`. Ils décrivent les technologies et les usages réels du projet, sans suggérer du piratage ou un accès non autorisé.

See [the GitHub Desktop publishing guide](docs/GITHUB_DESKTOP_GUIDE.md) and [repository setup](docs/REPOSITORY_SETUP.md) for the exact metadata and release procedure.
