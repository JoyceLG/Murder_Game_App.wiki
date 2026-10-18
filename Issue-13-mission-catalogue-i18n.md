# Issue #13 — Catalogue de missions par défaut traduit FR/EN (scénarios de validation)

Branche `feat/13-mission-catalogue-i18n`. Les 30 missions par défaut ne circulent plus sous forme
de texte français, mais sous forme de **clés** (`core.01` … `core.30`). Chaque joueur les lit
**dans sa propre langue**. Les missions **personnalisées** restent affichées telles qu'elles ont
été saisies.

## Pré-requis
- `make setup` une fois (voir `TESTING.md`), puis **au choix** :
  - `docker compose up --build` → http://localhost:8080 ;
  - ou API + front de dev : `cd murder-api && ../.venv/bin/uvicorn src.api.main:app --reload`
    et `cd murder-front && PATH=../.venv/bin:$PATH npm start` → http://localhost:4200.
- Deux navigateurs (ou une fenêtre normale + une fenêtre privée) pour jouer à deux.
- La langue se change dans **Configuration** (accueil → « Configuration » → FR / EN).

## Scénarios

### S1 — Missions par défaut en français
1. Navigateur A en **FR** : créer une partie. Navigateur B : la rejoindre avec le code. L'hôte lance.
- **Attendu** : dans le dossier « Assignation active », chacun voit une mission **en français**,
  par exemple « Prends un selfie avec ta cible. ». Aucune clé brute (`core.07`,
  `missions.core.07`) n'apparaît.

### S2 — Chacun lit les missions dans sa langue
1. Navigateur A en **FR**, navigateur B en **EN** (régler la langue avant de rejoindre).
2. Créer une partie avec A, la rejoindre avec B, lancer.
- **Attendu** : A lit sa mission en français, B lit la sienne en anglais (par exemple
  « Take a selfie with your target. »). La langue d'un joueur n'affecte pas l'autre.

### S3 — Changer de langue en pleine partie
1. Pendant la partie, sur B : saisir l'adresse `/settings` (l'écran de jeu n'a pas de lien vers
   la configuration), passer en **FR**, puis cliquer « Retour » pour revenir en jeu.
- **Attendu** : la mission de B s'affiche désormais en français. Le joueur garde la même mission :
  seule sa traduction change.

### S4 — La carte « Tentative d'élimination » est traduite aussi
1. A clique « J'ai éliminé ma cible ».
- **Attendu** : chez B (la cible), la carte reprend la mission de A entre guillemets, **dans la
  langue de B** : « … » en français, “…” en anglais.

### S5 — Les missions personnalisées restent telles quelles
1. Dans le salon, ajouter au pool la mission « Chante en canon avec ta cible ». En mode
   « Remplacer le catalogue », lancer la partie.
- **Attendu** : la mission s'affiche **exactement** comme saisie, en FR comme en EN, sans
  traduction ni modification.
2. Recommencer avec le texte « core.07 est ma préférée ».
- **Attendu** : accepté et affiché tel quel. Seul un texte qui est **exactement** une clé est réservé.

### S6 — Le format des clés est réservé
1. Dans le salon, tenter d'ajouter au pool la mission `core.07`.
- **Attendu** : toast « Ce texte est réservé aux missions par défaut (format « core.NN ») ». Rien
  n'est ajouté. L'API refuse aussi : `POST /games/{code}/missions` avec `{"text": "core.07"}` → **422**
  `InvalidMission`.
2. Dans **Configuration → Mes missions personnalisées**, tenter d'ajouter ou d'enregistrer `core.07`.
- **Attendu** : même toast ; la bibliothèque n'est pas modifiée et le texte saisi reste dans le
  champ pour être corrigé.

### S7 — Les 30 missions ont leur traduction anglaise
1. Ouvrir `murder-front/public/i18n/en.json`, section `missions.core`.
- **Attendu** : 30 entrées (`01` à `30`), toutes en anglais. C'est aussi vérifié automatiquement
  (voir plus bas).

## Notes de déploiement
- Les parties **déjà en cours** au moment du déploiement gardent leurs missions en texte français
  (affichées telles quelles). Les nouvelles parties utilisent les clés.
- Ajouter une mission au catalogue : augmenter `CATALOGUE_SIZE` dans
  `murder-api/src/domain/missions.py` et ajouter l'entrée dans `fr.json` **et** `en.json`. Le test de
  contrat échoue si l'une des deux manque.

## Tests automatisés (verts avec `make ci`)
- **API** (260 tests sur SQLite, 266 sur PostgreSQL, couverture 100 %) :
  - `tests/domain/test_missions.py` : 30 clés uniques `core.01`…`core.30`, reconnaissance du motif
    réservé (et de ce qui ne l'est pas).
  - `tests/application/test_mission_pool.py` : `core.NN` refusé, un texte qui mentionne une clé est
    accepté.
  - `tests/api/test_rest.py` : une partie lancée distribue des clés ; en mode « remplacer », la
    mission perso est distribuée telle quelle ; `core.03` → 422.
  - `tests/test_catalogue_translations.py` (**contrat API ↔ front**) : chaque clé distribuable a une
    traduction FR et EN, sans entrée en trop, et l'anglais n'est jamais une simple copie du français.
- **Front** (121 specs) : `mission-text.spec.ts` (clé traduite en FR, en EN, au changement de langue ;
  rendu au caractère près, sans espace parasite ; texte perso jamais interprété, `{{ }}` et sosies Unicode compris), `missions.spec.ts`, refus du motif dans la
  bibliothèque, le salon et la configuration.
- **Bout en bout** (`make e2e`) : le serveur distribue des clés `core.NN` ; dans une même partie, un
  joueur en FR et un joueur en EN voient chacun une mission du catalogue de leur langue ; le dossier
  n'affiche jamais de clé brute.
