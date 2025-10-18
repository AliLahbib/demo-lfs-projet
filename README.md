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

"""
#!/bin/bash

MAX_SIZE=10485760
MAX_SIZE_MB="10MB"

STAGED_FILES=$(git diff --cached --name-only --diff-filter=ACMR)

if [ -z "$STAGED_FILES" ]; then
  exit 0
fi

HAS_LARGE_FILE=false

echo "--- [Hook Pre-Commit] Vérification des fichiers volumineux..."

for FILE in $STAGED_FILES; do
  if [ ! -f "$FILE" ]; then
    continue
  fi

  FILE_SIZE=$(wc -c < "$FILE")

  if [ $FILE_SIZE -gt $MAX_SIZE ]; then
    IS_LFS=$(git check-attr --all -- "$FILE" | grep 'filter: lfs' | cut -d ' ' -f 3)

    if [ "$IS_LFS" != "lfs" ]; then
      echo "ERREUR: Le fichier '$FILE' est volumineux ($(($FILE_SIZE / 1024 / 1024))MB) et n'est pas géré par Git LFS."
      echo "  Veuillez suivre ce fichier avec Git LFS en utilisant :"
      echo "  git lfs track \"$FILE\""
      echo "  Puis ré-ajoutez vos fichiers (git add .)"
      echo "  Limite de taille pour les fichiers non-LFS : $MAX_SIZE_MB"
      HAS_LARGE_FILE=true
    else
      echo "  - OK: '$FILE' (volumineux) est bien géré par LFS."
    fi
  fi
done

echo "--- [Hook Pre-Commit] Vérification terminée. ---"

if $HAS_LARGE_FILE; then
  exit 1
else
  exit 0
fi

"""

chmod +x .git/hooks/pre-commit