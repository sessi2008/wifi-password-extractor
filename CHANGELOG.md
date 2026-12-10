# Changelog / Historique des versions

All notable project changes will be documented here. / Toutes les modifications notables seront documentées ici.

The original application script is preserved as supplied. The initial repository publication packages the script with project documentation and GitHub community files.

Le script original de l'application est conservé tel qu'il a été fourni. La première publication du dépôt accompagne le script de documentation et de fichiers communautaires GitHub.

## [Unreleased] / À venir

- No pending changes. / Aucune modification en attente.

## [1.0.0] - 2026-12-10

### Added / Ajouté

- Initial public repository publication.
- Bilingual French/English documentation (`README.md`).
- Project policies: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `DISCLAIMER.md`, `SECURITY.md`.
- GitHub issue and pull request templates.
- `validate.yml` workflow performing a Python syntax check on every push and pull request to `main`.
- `release.yml` workflow triggered by `v*.*.*` tags: builds `WiFiExtractor.exe` with PyInstaller on Windows, includes `WiFiExtractor.py`, creates a versioned source archive, computes SHA-256 checksums for all three artifacts, and publishes all four files to a GitHub Release.
- Documentation set under `docs/`: installation, usage, releases and checksums, GitHub Desktop guide, repository setup, SHA-256 verification.

- Première publication publique du dépôt.
- Documentation bilingue français/anglais (`README.md`).
- Politiques du projet : `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `DISCLAIMER.md`, `SECURITY.md`.
- Modèles d'issue et de pull request GitHub.
- Workflow `validate.yml` effectuant une vérification syntaxique Python à chaque push et pull request vers `main`.
- Workflow `release.yml` déclenché par les tags `v*.*.*` : compile `WiFiExtractor.exe` avec PyInstaller sous Windows, inclut `WiFiExtractor.py`, crée une archive source versionnée, calcule les empreintes SHA-256 des trois artefacts et publie les quatre fichiers dans une Release GitHub.
- Ensemble documentaire sous `docs/` : installation, utilisation, versions et checksums, guide GitHub Desktop, configuration du dépôt, vérification SHA-256.

### Notes / Remarques

- The application script `WiFiExtractor.py` is preserved exactly as supplied in this version.
- Le script applicatif `WiFiExtractor.py` est conservé tel qu'il a été fourni dans cette version.
- The release workflow fails on purpose if any of the four required artifacts is missing (`fail_on_unmatched_files: true`).
- Le workflow de release échoue volontairement si l'un des quatre artefacts requis est manquant (`fail_on_unmatched_files: true`).