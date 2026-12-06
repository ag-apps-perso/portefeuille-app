# Mon portefeuille — application

Application web installable (PWA) pour suivre le portefeuille : synthèse, trajectoire 2034, liberté financière, intérêts composés, allocation 1 an / 5 ans, DCA ajusté, baisses et réserve d'opportunité, test de choc, rendement net et réel, journal, répartition, lignes et réglages.

Ce dépôt est **public** et ne contient **que le code**. Les données sont dans un second dépôt **privé** (`portefeuille-data`) que l'application lit et écrit avec un jeton personnel enregistré uniquement sur ton téléphone.

## Mise en place (une seule fois, environ 15 minutes)

### 0. Organisation (pour ne pas utiliser ton compte personnel)
Bouton **+** en haut à droite → **New organization** → plan **Free** → nom de l'organisation (il apparaîtra dans l'adresse de l'appli) → « My personal account ». Crée ensuite les deux dépôts ci-dessous en choisissant cette organisation comme **Owner**.

### 1. Dépôt privé des données
1. Sur GitHub : **New repository** → nom `portefeuille-data` → **Private** → Create.
2. **Add file → Upload files** : dépose `data.json` et le dossier `scripts`.
3. Le workflow est dans un dossier caché (`.github`) que l'upload par glisser-déposer ignore souvent. Crée-le à la main :
   **Add file → Create new file**, nom `.github/workflows/cours.yml`, colle le contenu du fichier `cours.yml` fourni, puis **Commit**.
4. Onglet **Actions** → « Cours et relevé mensuel » → **Run workflow**. Au premier passage, le script remplit 12 mois d'historique de cours. Ouvre le journal de l'exécution : si une ligne affiche une erreur (symbole introuvable ou cotation hors euros), corrige son « Symbole Yahoo » dans l'appli.

### 2. Dépôt public de l'application
1. **New repository** → nom `portefeuille-app` → **Public** → Create.
2. **Add file → Upload files** : dépose tous les fichiers de ce dossier (`index.html`, `manifest.webmanifest`, `sw.js`, les icônes, ce README).
3. **Settings → Pages** → Source : *Deploy from a branch* → branche `main`, dossier `/ (root)` → Save.
4. Après une minute, l'appli est en ligne sur `https://ag-apps-perso.github.io/portefeuille-app/`.

### 3. Jeton d'accès (limité au seul dépôt des données)
**Photo de profil → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**
- Expiration : la plus longue proposée (note la date pour le renouveler).
- **Resource owner** : ton organisation (pas ton compte).
- Repository access : **Only select repositories** → `portefeuille-data`.
- Permissions du dépôt :
  - **Contents : Read and write** (lire et enregistrer `data.json`)
  - **Actions : Read and write** (bouton « Actualiser les cours »)
- Generate → copie le jeton (`github_pat_…`).
- Si l'organisation demande une approbation : organisation → **Settings → Personal access tokens → Pending requests** → approuve ton jeton.

### 4. Sur le téléphone
1. Ouvre `https://ag-apps-perso.github.io/portefeuille-app/` dans **Safari** (iPhone) ou **Chrome** (Android).
2. iPhone : **Partager → Sur l'écran d'accueil**. Android : **⋮ → Installer l'application** (ou le bouton « Installer l'application » en haut de la page).
3. Ouvre l'appli depuis son icône → écran « Connexion à tes données » : nom de l'organisation, `portefeuille-data`, `main`, le jeton.

### 5. Notifications du DCA mensuel
Le 1er du mois, le workflow ouvre un ticket « DCA de … » avec le montant à verser par ligne. Pour être notifié : installe l'application **GitHub** sur le téléphone et, sur le dépôt `portefeuille-data`, mets **Watch → All activity**.

## Ce qui tourne automatiquement
| Quand | Quoi |
|---|---|
| Chaque soir (~19 h 40) | Cours de clôture des lignes avec un symbole Yahoo, historique quotidien, plus haut 6 mois |
| Le 1er du mois (~7 h 10) | Relevé mensuel + ticket « DCA du mois » ; ticket d'alerte si un cours n'a pas pu être récupéré |
| Bouton « Actualiser les cours » | Le même script, tout de suite |

## Sécurité
- Le dépôt public ne contient aucune donnée personnelle.
- Le jeton ne donne accès qu'au dépôt `portefeuille-data`, reste sur l'appareil (stockage local du navigateur) et se retire avec « Se déconnecter de cet appareil ». Verrouille ton téléphone.
- En cas de perte du téléphone : GitHub → Settings → Developer settings → supprime le jeton.

## Mettre à jour l'application
Remplace `index.html` dans `portefeuille-app` (Upload files). Si l'ancienne version reste affichée, ferme et rouvre l'appli : elle recharge la nouvelle version quand le réseau est disponible.
