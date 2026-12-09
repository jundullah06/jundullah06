# Guide d'installation — profil GitHub de Mohammed Dramé

Ton dépôt de profil existe déjà : `https://github.com/jundullah06/jundullah06`. Aucun nouveau dépôt à créer.

## 1. Remplacer l'ancienne présentation (avec Git)

1. Décompresse `github-profile-jundullah06.zip`. Tu obtiens un dossier contenant `README.md`, `profile-banner.svg`, `assets/` et `.github/`.
2. Ouvre un terminal (ou le terminal de VS Code) et clone ton dépôt :
   ```bash
   git clone https://github.com/jundullah06/jundullah06.git
   cd jundullah06
   ```
3. Supprime l'ancien contenu (sauf le dossier `.git`). Sous Windows (PowerShell) :
   ```powershell
   Get-ChildItem -Force | Where-Object { $_.Name -ne ".git" } | Remove-Item -Recurse -Force
   ```
4. Copie dans ce dossier **tout le contenu** du dossier décompressé, y compris le dossier caché `.github`. Le `README.md` doit se trouver à la racine, à côté de `profile-banner.svg`.
5. Envoie le tout :
   ```bash
   git add -A
   git commit -m "Refonte du profil : bannière animée, projets, BUUR CODE, serpent"
   git push origin main
   ```
   Si ta branche s'appelle `master`, remplace `main` par `master`, et change aussi `branches: [main]` dans `.github/workflows/snake.yml`.

## 1 bis. Sans terminal (depuis le site GitHub)

1. Ouvre ton dépôt, clique sur **Add file → Upload files**.
2. Glisse `README.md`, `profile-banner.svg` et le dossier `assets`. Valide avec **Commit changes**.
3. Le dossier `.github` est caché sur certains systèmes : crée le workflow à la main avec **Add file → Create new file**, tape le chemin `.github/workflows/snake.yml`, colle le contenu du fichier, puis valide.
4. Supprime les anciens fichiers inutiles un par un (ouvre le fichier, icône « ⋯ », **Delete file**).

## 2. Activer le serpent (GitHub Actions)

1. Dans ton dépôt : **Settings → Actions → General**.
2. Dans **Workflow permissions**, choisis **Read and write permissions**, puis **Save**.
3. Va dans l'onglet **Actions**. Si GitHub propose d'activer les workflows, clique sur le bouton vert.
4. Ouvre **Generate Snake** dans la liste de gauche, puis **Run workflow → Run workflow**.
5. Attends la coche verte (environ une minute). Le workflow crée une branche `output` contenant `github-contribution-grid-snake.svg` et `github-contribution-grid-snake-dark.svg`.
6. Recharge ton profil : le serpent s'affiche. Ensuite il se met à jour tout seul toutes les 12 heures.

Tant que cette première exécution n'a pas eu lieu, l'image du serpent apparaît cassée : c'est normal.

## 3. Statistiques

Les cartes viennent de services publics (`github-readme-stats.vercel.app`, `streak-stats.demolab.com`, `github-readme-activity-graph.vercel.app`). Les chiffres sont ceux de ton compte `jundullah06`. Pour que les contributions privées comptent, active **Profile → Contribution settings → Private contributions** sur GitHub.

Remarque : j'ai utilisé `streak-stats.demolab.com` à la place de l'adresse Heroku, car celle-ci n'est plus fiable. Si une carte reste vide ou en erreur (service saturé), recharge la page quelques minutes plus tard. Pour une fiabilité maximale, tu peux héberger ta propre copie de `github-readme-stats` sur Vercel et remplacer le domaine dans le README.

## 4. Vérifications à faire

- Va sur `https://github.com/jundullah06` en navigation privée et regarde le résultat sur ordinateur et sur téléphone.
- Les liens vers `DRAME-TV` et `test-github-L3-IAGE` : je n'ai pas pu ouvrir ces dépôts. Leurs cartes ont donc une description neutre, sans technologie. Dis-moi ce qu'ils contiennent et je complète. Les autres descriptions viennent de ton portfolio.
- Les dépôts doivent être **publics** pour que les liens fonctionnent.
- Le survol des cartes n'est pas possible dans un README GitHub (pas de CSS). Les illustrations et les icônes bougent doucement à la place.
- LinkedIn : ton portfolio contient encore un lien d'exemple (`linkedin.com/in/ton-profil`). Je ne l'ai donc pas mis dans le README.

## 5. Personnaliser plus tard

- Texte : modifie `README.md`.
- Bannière : modifie les textes dans `profile-banner.svg`.
- Projets : remplace l'illustration dans `assets/project-illustrations/` par une capture d'écran (PNG ou JPG, moins de 500 Ko) et garde le même nom de fichier.
