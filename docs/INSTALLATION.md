# Installation / Installation

## English

### Run from source

1. Install Python 3.x on Windows.
2. Open PowerShell in the repository folder.
3. Install ReportLab: `py -m pip install reportlab`.
4. Run: `py WiFiExtractor.py`.

### Build an executable

1. Install dependencies: `py -m pip install pyinstaller reportlab`.
2. Run: `py -m PyInstaller --onefile --noconsole --name WiFiExtractor --hidden-import reportlab WiFiExtractor.py`.
3. Find the executable in `dist/`.

## Français

### Exécuter depuis les sources

1. Installez Python 3.x sous Windows.
2. Ouvrez PowerShell dans le dossier du dépôt.
3. Installez ReportLab : `py -m pip install reportlab`.
4. Lancez : `py WiFiExtractor.py`.

### Créer un exécutable

1. Installez les dépendances : `py -m pip install pyinstaller reportlab`.
2. Exécutez : `py -m PyInstaller --onefile --noconsole --name WiFiExtractor --hidden-import reportlab WiFiExtractor.py`.
3. Retrouvez l'exécutable dans `dist/`.

Use the application only on systems and profiles you are authorized to administer. / Utilisez l'application uniquement sur les systèmes et profils que vous êtes autorisé à administrer.
