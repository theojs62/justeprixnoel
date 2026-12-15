# Le Juste Prix de Noël — version GitHub Pages

Jeu en direct façon Kahoot, 100 % gratuit, sans serveur à faire tourner :
- **le site** est hébergé par GitHub Pages ;
- **le direct** (joueurs, réponses, manches) passe par Firebase, le service gratuit de Google.

Les invités ouvrent le site sur leur téléphone (QR code), tapent leur prénom puis leur prix pour chaque objet. Les réponses sont **secrètes** : un téléphone ne peut lire que sa propre réponse, c'est bloqué par les règles de sécurité Firebase, pas seulement caché à l'écran. Seuls les organisateurs (avec le code) voient tout.

| Fichier | Rôle |
|---|---|
| `index.html` | page des joueurs (téléphone) |
| `host.html` | écran organisateur : Préparer, Écran du jeu, Coulisses |
| `config.js` | **à remplir** avec la config de ton projet Firebase |
| `database.rules.json` | règles de sécurité à coller dans Firebase |

---

## 1. Créer Firebase (10 minutes, une seule fois)

1. Va sur https://console.firebase.google.com → **Ajouter un projet** (nom au choix, Google Analytics inutile).
2. Menu **Créer → Authentication → Commencer**, onglet **Méthode de connexion** → **Anonyme** → Activer → Enregistrer.
3. Menu **Créer → Realtime Database → Créer une base de données** → emplacement **Belgique (europe-west1)** → **Démarrer en mode verrouillé**.
4. Toujours dans Realtime Database, onglet **Règles** : efface tout, colle le contenu de `database.rules.json` → **Publier**.
5. Roue dentée → **Paramètres du projet** → en bas « Vos applications » → icône **`</>`** (Web) → donne un nom → **Enregistrer l'application**.
   Firebase affiche un bloc `const firebaseConfig = { ... }` : recopie ces valeurs dans `config.js`.
   Vérifie que la ligne `databaseURL` est là (sinon, copie l'adresse affichée en haut de la page Realtime Database, du type `https://xxx-default-rtdb.europe-west1.firebasedatabase.app`).

> Ces clés ne sont pas des mots de passe : elles peuvent être publiques sur GitHub. La sécurité vient des règles de l'étape 4.

## 2. Mettre le site sur GitHub Pages (5 minutes)

1. Sur GitHub : **New repository** → nom par ex. `juste-prix-noel` → **Public** → Create.
2. **Add file → Upload files** → glisse **tous les fichiers du dossier** (y compris `config.js` rempli) → Commit.
3. **Settings → Pages** → Source : *Deploy from a branch* → Branch : `main` / `(root)` → Save.
4. Après 1 à 2 minutes, le site est en ligne :
   - joueurs : `https://TON-PSEUDO.github.io/juste-prix-noel/`
   - organisateurs : `https://TON-PSEUDO.github.io/juste-prix-noel/host.html`

## 3. Première ouverture : choisir le code organisateur

Ouvre **`host.html` en premier**, avant de diffuser le lien : le premier code tapé devient le code organisateur (4 caractères minimum). Ensuite, chaque organisateur (toi, Julie…) ouvre `host.html` et tape ce même code. Un mauvais code est refusé par Firebase.

Code oublié ? Dans Firebase → Realtime Database → Données : supprime les nœuds `secret` et `hosts`, puis recommence.

## 4. Pendant la soirée

1. **Préparer** : objets, photos (clic sur la case, ou clic puis Ctrl+V d'une image copiée sur le net), vrai prix, règle (*le plus proche* ou *sans dépasser*), chrono facultatif. Tout s'enregistre seul. Les 4 objets de départ sont des exemples.
2. **Écran du jeu** (à projeter, bouton Plein écran) : QR code + liste des inscrits en direct.
3. **Lancer la manche 1** : les téléphones affichent l'objet, chacun tape son prix (modifiable tant que c'est ouvert). L'écran affiche « 23 / 35 ont répondu ». *Objet suivant* ferme la manche.
4. Après la dernière manche : « Rendez-vous après la bûche ».
5. **Révéler les résultats** : pour chaque manche *Révéler le prix* (3-2-1), puis *Annoncer le gagnant*. Chaque téléphone voit le vrai prix et son propre écart, jamais les réponses des autres.
6. **Classement final** → *Annoncer le podium* (au nombre de manches gagnées, départagé par l'écart total).

Raccourci clavier : flèche droite ou espace = bouton principal.
**Coulisses** (ne pas projeter) : toutes les réponses, classement complet, bouton pour retirer un pseudo farfelu.

## Bon à savoir
- Formule gratuite Firebase : jusqu'à 100 téléphones connectés en même temps, largement assez.
- Fais un essai la veille avec 2 ou 3 téléphones, puis **Préparer → Effacer joueurs et réponses**.
- Un invité qui ferme la page retrouve sa place en la rouvrant sur le même téléphone.
- Le chrono est géré par l'écran organisateur : garde `host.html` ouvert pendant les manches.
# justeprixnoel
