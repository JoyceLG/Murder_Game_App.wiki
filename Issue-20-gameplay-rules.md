# Issue #20 — Fin à un joueur, score jamais négatif, demande de validation bloquante (scénarios)

Branche `feat/20-gameplay-rules` (empilée sur `feat/14-attacker-ack`). Trois règles relevées en test
manuel :
1. une partie en cours qui n'a plus qu'**un joueur** se termine ;
2. le score ne descend **jamais sous 0** : changer de mission coûte 1 point, sauf **un seul
   changement gratuit** à 0 point ; l'objectif de points doit être d'au moins 1 ;
3. une **demande de validation reçue** est prioritaire : tant qu'elle n'a pas de réponse, on ne
   peut ni revendiquer une élimination ni changer de mission.

## Pré-requis
- `make setup` une fois (voir `TESTING.md`), puis `docker compose up --build` (→ http://localhost:8080)
  **ou** API (`uvicorn`) + front (`npm start`, → http://localhost:4200).
  Après mise à jour d'une base existante : `alembic upgrade head` (migration `0003`), fait
  automatiquement par l'image Docker.
- 2 ou 3 navigateurs (fenêtres privées) : **A** (hôte), **B**, **C**.

## Scénarios

### S1 — Le dernier joueur restant termine la partie
1. A crée, B rejoint, A lance. B clique « Quitter ».
- **Attendu** : A arrive **immédiatement** sur l'écran de fin (classement : A seul).
2. Variante : une partie qui n'avait déjà plus qu'un joueur avant la mise à jour se termine dès
   qu'on l'ouvre.
3. Variante à 3 joueurs : C quitte.
- **Attendu** : la partie **continue** pour A et B.
4. Variante en salon : B rejoint puis quitte **avant** le lancement.
- **Attendu** : A reste dans le salon (un hôte seul peut attendre d'autres joueurs).

### S2 — Un seul changement de mission gratuit à 0 point
1. Lancer une partie. À 0 point, le bouton affiche « Changer de mission · **gratuit · 1 seule fois** ».
2. Cliquer.
- **Attendu** : confirmation « Ce changement est gratuit, mais c'est le seul : ensuite, chaque
  changement coûtera 1 point. », puis bouton « Changer (gratuit) ».
3. Confirmer.
- **Attendu** : nouvelle mission, score toujours **0**. Le bouton est maintenant **désactivé** avec le
  message « Marque un point pour pouvoir changer de mission. ».
4. (API) `POST /games/{code}/swap-mission` à ce moment → **409** `SwapNotAllowed`.

### S3 — Changer de mission coûte 1 point quand on en a
1. Marquer un point (revendication confirmée, puis « Lancer la prochaine mission »).
- **Attendu** : le bouton affiche « −1 pt ». La confirmation indique « Changer de mission te coûte 1
  point. ».
2. Confirmer.
- **Attendu** : score 1 → **0**. Si le changement gratuit n'avait pas encore été utilisé, il redevient
  disponible (bouton « gratuit · 1 seule fois »). Le score n'est **jamais négatif**.

### S4 — L'objectif de points ne peut pas être négatif ni nul
1. Dans le salon, l'hôte essaie de taper `-` dans « Points pour gagner ».
- **Attendu** : le signe est ignoré.
2. Saisir `0` (ou coller un texte comme `abc`) puis quitter le champ.
- **Attendu** : toast « L'objectif doit être d'au moins 1 point. » ; le champ revient à la valeur
  précédente (ou vide = « Aucune limite »). Rien n'est envoyé au serveur.
3. (API) `PATCH /games/{code}/config` avec `"max_score": 0` ou `-2` → **422**.

### S4 bis — Mise à jour d'une partie en cours
- Un joueur à −2 points avant la mise à jour (ancienne règle) se retrouve à **0** après la migration
  `0003`, avec son changement gratuit disponible.

### S5 — Une demande de validation reçue bloque les actions
1. Partie à 2 ou 3 joueurs. A clique « J'ai éliminé ma cible » (sa cible est B).
- **Attendu côté B** : la carte « Tentative d'élimination » s'affiche, avec en dessous « Réponds
  d'abord à la tentative d'élimination. ». Les boutons « J'ai éliminé ma cible » et « Changer de
  mission » **ne sont pas proposés**.
2. (API) Avec les en-têtes de B : `POST …/claims` ou `POST …/swap-mission` → **409**
   `MustAnswerClaimFirst`.
3. B clique **Confirmer** ou **Refuser**.
- **Attendu** : les boutons de B reviennent aussitôt.
4. À 2 joueurs, A et B ne peuvent plus se revendiquer **mutuellement** en même temps : dès que A a
   revendiqué, B doit d'abord répondre.
5. À 3 joueurs, si C revendique A pendant que la revendication de A sur B est en attente, A voit à
   la fois sa carte « En attente de B… » et la tentative de C à laquelle il doit répondre.

### S6 — i18n
- En **EN** : « free · once only », « Score a point to be able to swap your mission. », « Answer the
  elimination attempt first. », « The goal must be at least 1 point. ».

## Tests automatisés (verts avec `make ci`)
- **Domaine** (`test_rules.py`) : changement gratuit une seule fois puis refus, coût d'1 point,
  score jamais négatif ; blocage de la revendication et du changement de mission par une demande
  reçue (et revendications croisées impossibles) ; fin à un joueur en cours de partie, pas en
  salon.
- **Cas d'usage / API** : `free_swap_used` persisté (migration 0003, vérifiée aussi sur PostgreSQL),
  `swap_cost` exposé, `max_score` < 1 refusé (domaine et 422 API), 409 `MustAnswerClaimFirst` et
  `SwapNotAllowed`, départ du dernier adversaire qui termine la partie.
- **Front** (140 specs) : libellés et confirmation selon le coût, bouton verrouillé avec
  explication, actions masquées pendant une demande reçue, objectif < 1 refusé, saisie de signes
  bloquée (et texte collé non numérique refusé) ; bouton verrouillé sans mention « gratuit ».
- **Bout en bout** : la cible ne peut pas revendiquer pendant la demande ; changement gratuit proposé
  à 0 point ; le dernier joueur reçoit la fin par WebSocket.
- Total : 312 tests API (319 sur PostgreSQL, dont la migration `0003` qui ramène les scores à 0),
  couverture 100 %.
