# 1) Initialiser le dépôt local
mkdir mon-projet && cd mon-projet
git init

# 2) Créer le README
printf "# Mon Projet\n\n" > README.md

# 3) Commit initial
git add README.md
git commit -m "chore: add initial README"

# 4) Créer le dépôt sur GitHub (via l’UI) puis lier le remote
git remote add origin https://github.com/<ton-user>/mon-projet.git
git branch -M main
git push -u origin main
