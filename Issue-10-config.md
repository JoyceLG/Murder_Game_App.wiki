# Issue #10 — Config de partie : max points & max joueurs (scénarios de validation)

Branche `feat/11-game-config`. L'hôte configure, dans le salon, le **nombre de points pour gagner**
(optionnel) et le **nombre max de joueurs** (2–12). La partie se termine si un joueur atteint le score.

## Pré-requis
- `docker compose up` **ou** front (`npm start`, toolchain Node 20) + API (`uvicorn`).
- 2+ navigateurs/onglets pour simuler plusieurs joueurs.

## Scénarios

### S1 — L'hôte règle les paramètres (live)
1. Créer une partie (hôte), un 2e joueur rejoint.
2. Côté hôte, dans « Paramètres », mettre **Joueurs max = 4** et **Points pour gagner = 3**.
- **Attendu** : sous les cartes, le bloc « règles » affiche « Joueurs max : 4 » et « Objectif : 3 points » — **visible aussi côté joueur non-hôte** (via le push WebSocket).

### S2 — Cap de joueurs respecté
1. Régler **Joueurs max = 2** (avec déjà 2 joueurs présents).
2. Tenter de rejoindre avec un 3e joueur (même code).
- **Attendu** : refus, message « Aucune partie pour ce code » côté UI **ou** 409 `TooManyPlayers` (API). Le 3e joueur n'entre pas.

### S3 — Cap impossible sous l'effectif courant
1. Avec 3 joueurs présents, l'hôte tente **Joueurs max = 2**.
- **Attendu** : toast « Configuration refusée » (l'API renvoie 409 `InvalidGameConfig`) ; la valeur n'est pas appliquée.

### S4 — Fin de partie sur score atteint
1. Régler **Points pour gagner = 1**, lancer la partie (2 joueurs).
2. L'attaquant clique « J'ai éliminé ma cible », la cible **confirme**.
- **Attendu** : score attaquant = 1 → la partie passe **immédiatement à l'écran de fin** (statut `ended`) sans attendre la fin du temps. Classement final affiché.

### S5 — Objectif « durée » (pas de cap de score)
1. Laisser **Points pour gagner** vide (placeholder « Aucune limite »), lancer.
- **Attendu** : bloc règles affiche « Objectif : durée écoulée » ; la partie ne se termine qu'à expiration du temps (comportement historique préservé).

### S6 — i18n des nouveaux libellés
- Basculer FR/EN : « Joueurs max / Max players », « Points pour gagner / Points to win », règles et toast traduits.

## Tests automatisés (verts en CI)
- **Back** : `murder-api/.venv/bin/pytest` → **123 passed, 100%** ; `ruff check`/`format` OK.
  - `test_update_config.py` (host-only, lobby-only, cap < effectif → `InvalidGameConfig`)
  - `test_create_join.py::test_join_when_lobby_full_raises_too_many_players`
  - `test_claim_confirm.py::test_confirm_claim_reaching_score_cap_ends_the_game`
  - `test_swap_leave_end_get.py::test_get_game_marks_ended_when_score_cap_reached`
  - `test_rest.py` : PATCH config (200 / 403), join > cap (409), fin sur score (ended)
  - `test_sql_repository.py` : round-trip des caps + valeurs par défaut (12 / null)
- **Front** : `npm test` → 17/17 ; `npm run build` OK.

## Décisions / notes
- La **durée** reste choisie au lancement (payload `start`), pas via l'endpoint config — choix de
  périmètre pour ne pas toucher au flux `start`. `max_players`/`max_score` passent par
  `PATCH /games/{code}/config` (hôte, salon uniquement) car ils doivent être connus avant le start
  (cap au join) et visibles de tous.
- `max_score = null` ⇒ aucun cap (fin au temps). Fin sur score = lazy (évaluée dans `settle_end`),
  re-settle après résolution d'un claim pour terminer dans la même réponse.
- `mission_mode` (toggle augmenter/remplacer) **non inclus ici** → ajouté avec le pool de missions (#12).
