#!/bin/bash

# Nom de la branche principale
BRANCHE="main"

# URL de ton dépôt GitHub (à remplacer par ton propre dépôt)
REMOTE_URL="https://github.com/kt9z78tyzq-design/cartecadeauchop.git"

# 1️⃣ Crée README.md si inexistant
if [ ! -f README.md ]; then
    echo "# YouGift Demo" >> README.md
    echo "README.md créé."
else
    echo "README.md existe déjà."
fi

# 2️⃣ Initialise Git si ce n'est pas déjà un dépôt
if [ ! -d .git ]; then
    git init
    echo "Dépôt Git initialisé."
else
    echo "Dépôt Git déjà initialisé."
fi

# 3️⃣ Ajoute tous les fichiers au suivi Git
git add .

# 4️⃣ Crée le commit seulement si des changements existent
if git diff --cached --quiet; then
    echo "Aucun changement à committer."
else
    git commit -m "Premier commit - ajout du site YouGift Demo"
    echo "Commit créé."
fi

# 5️⃣ Renomme la branche principale
git branch -M $BRANCHE

# 6️⃣ Ajoute ou met à jour le dépôt distant
if git remote get-url origin >/dev/null 2>&1; then
    git remote set-url origin $REMOTE_URL
    echo "URL du dépôt distant mise à jour."
else
    git remote add origin $REMOTE_URL
    echo "Dépôt distant ajouté."
fi

# 7️⃣ Pousse le dépôt sur GitHub
git push -u origin $BRANCHE
