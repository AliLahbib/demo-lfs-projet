# Politique de taille des fichiers pour le microservices transactions

Ce projet utilise Git LFS (Large File Storage) pour gérer des fichiers volumineux, notamment dans les dossiers `/public/upload/images` et `/private/transactions/logs`.

## ⚠️ Prérequis Indispensable : Git LFS

Avant de cloner ou de travailler sur ce dépôt, vous **devez** installer Git LFS sur votre machine.

### Installation

1.  **Installer Git LFS** (une seule fois par machine) :
    * Sur macOS (avec Homebrew) : `brew install git-lfs`
    * Sur Windows (avec Chocolatey) : `choco install git-lfs`
    * Sur Linux (Debian/Ubuntu) : `sudo apt-get install git-lfs`

2.  **Activer Git LFS** pour votre utilisateur :
    ```bash
    git lfs install
    ```

## 3. Fichier `.git/hooks/pre-commit`

Ce script de hook s'exécutera avant chaque commit. Il vérifiera si vous essayez d'ajouter un fichier de plus de 10Mo qui **n'est pas** géré par Git LFS, et bloquera le commit si c'est le cas.

**Fichier :** `.git/hooks/pre-commit` (à placer dans le dossier `.git/hooks` de votre projet)

chmod +x .git/hooks/pre-commit