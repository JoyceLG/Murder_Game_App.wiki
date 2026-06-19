# Issue #10 — i18n FR/EN (scénarios de validation)

Feature : multilingue à chaud (Transloco), choix persisté sur l'appareil. Branche `feat/10-i18n-infra`.

## Pré-requis
- Front lancé : `cd murder-front && export PATH="$HOME/tools/node20/bin:$PATH" && npm start` (→ http://localhost:4200, l'API tourne sur :8000) **ou** `docker compose up`.
- Vider `localStorage` (`murder.language`) avant le 1er scénario pour tester le défaut.

## Scénarios

### S1 — Sélecteur de langue à chaud
1. Ouvrir l'accueil. Un sélecteur **FR / EN** est visible dans l'en-tête (à droite).
2. Cliquer **EN**.
- **Attendu** : tous les textes de l'écran passent en anglais **sans rechargement** (titre, sous-titre, libellés, boutons « Create a game » / « Join »). Le bouton **EN** est mis en évidence.
3. Cliquer **FR**.
- **Attendu** : retour au français immédiat.

### S2 — Persistance du choix (refresh)
1. Choisir **EN**, puis recharger la page (F5).
- **Attendu** : l'app revient en **EN** (choix lu depuis `localStorage` clé `murder.language`).
2. DevTools › Application › Local Storage : la clé `murder.language` vaut `en`.

### S3 — Langue par défaut selon l'appareil
1. Supprimer `murder.language` du localStorage, mettre la langue du navigateur sur l'anglais, recharger.
- **Attendu** : l'app démarre en **EN** (locale appareil). Avec une locale non supportée (ex. `es`), démarrage en **FR** (défaut).

### S4 — Couverture des écrans (FR ⇄ EN)
Parcourir chaque écran et vérifier qu'aucun texte ne reste figé dans l'autre langue ni n'affiche une clé brute (`home.title`…) :
- **Accueil** : eyebrow, titre (3 lignes), lead, libellés des champs, placeholder du nom, « ou », boutons.
- **Salon** : « Salle d'attente / Waiting room », « Agents recrutés — N », « Paramètres / Settings », « Durée / Duration », bouton lancer, « Au moins 2 agents requis », vue non-hôte (« En attente », « L'hôte n'a pas encore lancé… »), « Quitter / Leave », bloc sceau (« Code d'accès », partage).
- **En jeu** : HUD (Temps/Score/Rang → Time/Score/Rank), dossier (« Assignation active », « Cible : »), boutons « J'ai éliminé… », « Changer de mission −1 pt », « Classement ».
- **Confirmation d'élimination** (côté cible) : « Tentative d'élimination », « <nom> prétend t'avoir éliminé. », boutons Refuser/Confirmer.
- **Attente** (après avoir réclamé) : « En attente de <cible>… » (et « ta cible » si pas de nom).
- **Fin** : « Opération terminée », titre vainqueur (« Tu remportes… » / « <nom> l'emporte. » / « Fin de partie »), « Score final : N élimination(s). », « Classement final », « Retour à l'accueil ».
- **Partie disparue** (`/gone`) : « Hors ligne », « La partie n'existe plus. », « Accueil ».

### S5 — Toasts traduits
1. Sur l'accueil, cliquer **Créer** sans saisir de nom.
- **Attendu** : toast « Indique ton nom » (FR) / « Enter your name » (EN selon la langue active).
2. Saisir un nom, un code à 2 caractères, cliquer **Rejoindre**.
- **Attendu** : toast « Code à 4 caractères » / « Code must be 4 characters ».

### S6 — Interpolations
- Salon : « Agents recrutés — 3 » reflète le nombre réel de joueurs dans les deux langues.
- Fin : « Score final : 2 élimination(s). » / « Final score: 2 elimination(s). ».

## Tests automatisés (déjà verts en CI)
- `cd murder-front && npm test -- --watch=false --browsers=ChromeHeadless` → **17/17**.
- `npm run build` → OK (bundle initial ~307 kB < budget 500 kB).
- Spécifs mises à jour : `home.spec` / `hud.spec` fournissent le module de test Transloco ; `home.spec` asserte sur les **clés** (`home.error.name`, `home.error.code`).

## Hors périmètre (issues suivantes)
- Les **missions par défaut** restent en FR (traduction = issue #14).
- Le sélecteur de langue sera déplacé dans l'**onglet de configuration** (issue #12) ; il est pour l'instant dans l'en-tête.
