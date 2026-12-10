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
4. Select **Keep this code private** only if you want a private repository. For the requested public project, leave it unchecked.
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
```

Pushing the tag triggers `.github/workflows/release.yml`. Open the repository's **Actions** tab and wait for **Build and publish Windows release** to finish successfully.

## 7. Verify the GitHub Release

1. Open **Releases** on GitHub.com.
2. Confirm a release named `WiFi Password Extractor v1.0.0` exists.
3. Confirm these three assets are attached: `WiFiExtractor.exe`, the versioned source ZIP, and `SHA256SUMS.txt`.
4. Download the EXE and test it locally before announcing the release.
5. Verify a downloaded file's hash in PowerShell:

```powershell
Get-FileHash .\WiFiExtractor.exe -Algorithm SHA256
```

Compare the `Hash` value with the line for `WiFiExtractor.exe` in `SHA256SUMS.txt`. The values must match exactly.

## Important

A tag only triggers the automated release; it does not prove the executable is safe, reliable, or compatible with every computer. Inspect the Actions logs and test the release before sharing it. Reports may contain plaintext Wi-Fi credentials: never upload them to GitHub.

---

# Version française

Ce guide décrit le parcours avec GitHub Desktop. Les commandes PowerShell ne sont qu'une solution de secours pour envoyer un tag si ta version de GitHub Desktop ne propose pas cette action.

1. Décompresse l'archive dans un dossier normal, par exemple `Documents\GitHub\wifi-password-extractor`.
2. Dans GitHub Desktop, choisis **File → Add Local Repository…** et sélectionne le dossier qui contient directement `README.md` et `WiFiExtractor.py`.
3. Si GitHub Desktop indique que le dossier n'est pas un dépôt Git, crée le dépôt dans ce même dossier. Ne crée pas un deuxième dossier imbriqué et ne génère pas un autre README, `.gitignore` ou fichier de licence.
4. Dans **Changes**, vérifie les fichiers. Ne valide jamais `.BRAVA`, les rapports PDF/TXT, les mots de passe ou les journaux locaux.
5. Résumé du premier commit : `Prepare repository for v1.0.0`.
6. Description du commit : `Add bilingual documentation, project policies, and automated Windows release workflow.`
7. Clique sur **Commit to main**, puis **Publish repository**. Nom : `wifi-password-extractor`. Pour un dépôt public, laisse décochée l'option **Keep this code private**.
8. Sur GitHub.com, dans **About → roue dentée**, ajoute la description et les 15 topics indiqués à la section 4.
9. Pour publier les modifications suivantes : commit dans GitHub Desktop, puis **Push origin**.
10. Une fois la version testée, crée le tag `v1.0.0` sur le dernier commit prêt à être publié. Utilise **Repository → Create Tag…** si disponible, puis envoie le tag.
11. Vérifie l'exécution du workflow dans **Actions**, puis la présence des trois fichiers dans **Releases**.
12. Télécharge le `.exe`, teste-le, puis vérifie son empreinte SHA-256 avec `Get-FileHash` et compare-la à `SHA256SUMS.txt`.

Ne publie jamais les rapports générés : ils peuvent contenir des mots de passe Wi-Fi en clair.
