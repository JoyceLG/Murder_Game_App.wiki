# Issue #14 — Accusé de réception de l'attaquant (scénarios de validation)

Branche `feat/14-attacker-ack`. Quand la cible **confirme** ou **refuse** une élimination,
l'attaquant voit d'abord le résultat, puis **déclenche lui-même** sa prochaine mission. Avant, la
nouvelle cible et la nouvelle mission arrivaient sans prévenir.

Cycle d'une revendication : `pending` (en attente de la cible) → `ok` (confirmée, +1 point
**tout de suite**) ou `no` (refusée) → l'attaquant acquitte → nouvelle cible et nouvelle mission
(si `ok`) ou nouvelle mission seulement (si `no`).

## Pré-requis
- `make setup` une fois (voir `TESTING.md`), puis `docker compose up --build` (→ http://localhost:8080)
  **ou** API (`uvicorn`) + front (`npm start`, → http://localhost:4200).
- Deux navigateurs (ou fenêtre normale + fenêtre privée) : **A** l'attaquant, **B** sa cible.
  À deux joueurs, chacun est la cible de l'autre.

## Scénarios

### S1 — Confirmation : succès affiché, puis mission suivante à la demande
1. A crée la partie, B la rejoint, A lance. A clique « J'ai éliminé ma cible ».
2. B voit « Tentative d'élimination » et clique **Confirmer**.
- **Attendu côté A** : le score passe à **1** immédiatement. Une carte « **Élimination confirmée** »
  (tampon vert) annonce « Mission accomplie : +1 point. ». Le dossier n'a **pas** changé (même
  mission, même cible, même numéro « N° CODE-1 »). Les boutons « J'ai éliminé ma cible » et « Changer de mission » sont
  masqués.
3. A clique « **Lancer la prochaine mission** ».
- **Attendu** : la carte disparaît, le dossier affiche une **nouvelle mission**, les boutons
  reviennent. À 3 joueurs ou plus, la cible change aussi.

### S2 — Refus : nouvelle mission seulement
1. A revendique, B clique **Refuser**.
- **Attendu côté A** : carte « **Élimination refusée** » : « Ta cible conteste : pas de point cette
  fois. ». Le score ne bouge pas.
2. A clique « **Nouvelle mission** ».
- **Attendu** : nouvelle mission, **même cible**, score inchangé.

### S3 — Rien d'autre tant que le résultat n'est pas acquitté
1. Après une confirmation ou un refus, avant d'acquitter, rafraîchir la page de A (F5).
- **Attendu** : la carte de résultat est toujours là, car l'état vient du serveur.
2. (API) Tenter `POST /games/{code}/claims` ou `POST /games/{code}/swap-mission` en tant que A.
- **Attendu** : **409** `ClaimAwaitingAck`. Aucune pénalité n'est appliquée au score.

### S3 bis — Acquitter après la fin du temps
1. Laisser une carte de résultat affichée jusqu'à la fin du chrono, puis cliquer le bouton.
- **Attendu** : passage à l'écran de fin, **sans** message d'erreur.

### S4 — Seul l'attaquant peut acquitter
1. (API) Avec les en-têtes de B, `POST /games/{code}/claims/{id de A}/ack`.
- **Attendu** : **403** `NotTheClaimAttacker`. La revendication de A reste en attente d'acquittement.
2. Acquitter une revendication encore en attente de la cible → **409** `ClaimNotResolved`.
   Répondre deux fois à la même revendication → **409** `ClaimAlreadyResolved`.

### S5 — Fin de partie : acquittement automatique
1. Régler « Points pour gagner = 1 », lancer, A revendique, B confirme.
- **Attendu** : la partie se termine **immédiatement** (le point compte dès la confirmation) et
  tout le monde passe à l'écran de fin, sans carte de résultat bloquante.
2. Variante : l'hôte clique « Terminer la partie » alors qu'un résultat attend l'acquittement.
- **Attendu** : écran de fin pour tous. Le point déjà gagné est conservé dans le classement.

### S6 — La cible quitte avant l'acquittement
1. A revendique, B confirme, puis B clique « Quitter » (partie à 3 joueurs pour qu'elle continue).
- **Attendu** : A garde sa carte « Élimination confirmée ». Sa cible passe tout de suite à celle
  qu'avait B. Quand A lance sa prochaine mission, il **garde cette nouvelle cible** (il ne l'a pas
  éliminée, elle ne lui est donc pas retirée) et reçoit une nouvelle mission.

### S7 — i18n
- Basculer en **EN** : « Elimination confirmed / Mission accomplished: +1 point. / Start the next
  mission », « Elimination refused / Your target disputes it: no point this time. / New mission ».

## Tests automatisés (verts avec `make ci`)
- **Domaine** (`test_rules.py`) : `mark_resolved` (score immédiat, rien d'autre ne change, une seule
  réponse possible), `advance_after_resolution` (ok → cible via l'anneau + mission ; no → mission
  seulement ; refusé si la revendication est encore en attente), `close_claims`.
- **Cas d'usage** (`test_claim_confirm.py`) : confirmation et refus conservés jusqu'à
  l'acquittement, plafond de score qui termine la partie, acquittement par l'attaquant seulement,
  blocage de la revendication et du changement de mission (409), fin de partie qui solde tout ; la
  revendication résolue est conservée si sa cible quitte la partie.
- **API** : cycle REST complet (403/409 compris) et push WebSocket du statut `ok` à l'attaquant.
- **Front** (130 specs) : cartes de résultat, boutons masqués, `GameStore.acknowledge`,
  `GameApi.acknowledge`.
- **Bout en bout** : parcours API à 3 joueurs (rien n'est distribué avant l'acquittement, 403 pour
  un autre joueur) ; partie dans Chromium où l'hôte voit « Élimination confirmée » puis lance sa
  prochaine mission.
- Cas limites relevés en revue : la victime quitte avant l'acquittement (la nouvelle cible est
  conservée) ; un joueur lent à acquitter ne casse pas l'anneau ; vérification de l'acquittement
  avant celle de l'absence de cible ; acquittement devenu sans objet traité sans erreur.
- Total : 296 tests API (302 sur PostgreSQL), couverture 100 %.
