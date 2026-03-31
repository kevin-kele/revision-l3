# 📚 Révision L3 Droit — Guide de déploiement

## ÉTAPE 1 : Préparer le projet

Ouvre ton terminal et exécute ces commandes UNE PAR UNE :

```bash
# Va dans le dossier du projet (après l'avoir téléchargé et dézippé)
cd revision-l3

# Installe les dépendances
npm install

# Teste en local pour vérifier que ça marche
npm run dev
```

→ Ouvre http://localhost:5173 dans ton navigateur. Si l'app s'affiche, c'est bon !
→ Appuie sur Ctrl+C dans le terminal pour arrêter le serveur local.


## ÉTAPE 2 : Créer un compte GitHub + pousser le code

```bash
# Initialise Git dans le dossier
git init

# Ajoute tous les fichiers
git add .

# Premier commit
git commit -m "App revision L3 droit"

# Crée la branche principale
git branch -M main
```

Ensuite va sur https://github.com → crée un NOUVEAU repo appelé "revision-l3" (sans README, sans .gitignore).

GitHub te donne une URL. Copie-la et lance :

```bash
# Relie ton dossier au repo GitHub (remplace TON-USERNAME)
git remote add origin https://github.com/TON-USERNAME/revision-l3.git

# Envoie le code
git push -u origin main
```


## ÉTAPE 3 : Déployer sur Vercel (GRATUIT, 30 secondes)

1. Va sur https://vercel.com
2. Clique "Sign Up" → connecte-toi avec GitHub
3. Clique "Add New..." → "Project"
4. Sélectionne ton repo "revision-l3"
5. Vercel détecte automatiquement que c'est du Vite/React
6. Clique "Deploy"
7. En 30 secondes → tu obtiens un lien du type :
   https://revision-l3.vercel.app

🎉 C'est en ligne ! Partage le lien avec ta promo !


## En cas de problème :

- "node: command not found" → Installe Node.js depuis https://nodejs.org (version LTS)
- "git: command not found" → Installe Git depuis https://git-scm.com
- Erreur npm install → Supprime node_modules et relance : rm -rf node_modules && npm install
# revision-l3
