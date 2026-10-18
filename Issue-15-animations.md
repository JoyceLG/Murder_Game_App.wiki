# Issue #15 — Animations des moments clés (scénarios de validation)

Branche `feat/15-animations`. De courtes animations, sans répétition, soulignent les moments forts
de la partie. Elles sont entièrement en CSS (`src/styles/_motion.scss`) et n'animent que la position,
l'échelle et l'opacité. Elles se coupent toutes quand l'appareil demande de **réduire les
animations**.

| Moment | Où | Animation |
|---|---|---|
| **Attaqué** | côté cible, carte « Tentative d'élimination » | arrivée par le haut avec rebond + éclair rouge |
| **Succès** | côté attaquant, carte « Élimination confirmée » | apparition « pop » + éclair vert ; le **score** du HUD grossit brièvement en vert |
| **Refusé** | côté attaquant, carte « Élimination refusée » | secousse horizontale + éclair rouge |
| **Nouvelle mission** | dossier, après « Lancer la prochaine mission » ou un changement de mission | glissement vers le haut avec fondu |
| **Score qui baisse** | HUD, après un changement de mission payant | petit plongeon en rouge |
| **Fin de partie** | titre de l'écran de fin | effet « tampon » (sans jamais déborder de l'écran d'un téléphone) |

## Pré-requis
- `docker compose up --build` (→ http://localhost:8080) **ou** API + front (`npm start`).
- Deux navigateurs : **A** (hôte) et **B**.
- Pour S6 : le réglage « réduire les animations » de l'OS (Windows : *Paramètres → Accessibilité →
  Effets visuels → Effets d'animation* désactivé ; Android : *Supprimer les animations* ; iOS :
  *Réduire les animations*), ou DevTools → *Rendering* → *Emulate CSS media feature
  prefers-reduced-motion: reduce*.

## Scénarios

### S1 — Attaqué
1. Partie à deux lancée. A clique « J'ai éliminé ma cible ».
- **Attendu côté B** : la carte « Tentative d'élimination » **tombe** depuis le haut avec un léger
  rebond et un bref voile rouge.

### S2 — Succès
1. B clique **Confirmer**.
- **Attendu côté A** : la carte « Élimination confirmée » apparaît en « pop » avec un voile vert. Le
  **score** du HUD passe à 1 en grossissant brièvement (en vert).

### S3 — Nouvelle mission
1. A clique « Lancer la prochaine mission ».
- **Attendu** : le dossier (mission + cible) **glisse** en place avec un fondu, même si la nouvelle
  mission et la cible sont identiques aux précédentes (par exemple à deux joueurs avec une seule
  mission personnalisée).
2. Plus tard, changer de mission (gratuit ou payant).
- **Attendu** : même animation du dossier. Si le changement coûte un point, le score fait un petit
  **plongeon** rouge.

### S4 — Refusé
1. A revendique, B clique **Refuser**.
- **Attendu côté A** : la carte « Élimination refusée » **tremble** brièvement avec un voile rouge.

### S5 — Fin de partie
1. L'hôte termine la partie.
- **Attendu** : le titre (« Tu remportes l'opération. », « … l'emporte. », « Égalité au sommet »…)
  apparaît avec un effet de **tampon**.

### S5 bis — Sur téléphone
1. Rejouer S5 sur un téléphone, ou dans les DevTools en mode appareil (390 px de large).
- **Attendu** : pendant l'effet tampon, la page ne défile **jamais** horizontalement.

### S6 — Animations réduites
1. Activer « réduire les animations » (voir pré-requis), puis rejouer S1 à S5.
- **Attendu** : tout apparaît **directement**, sans mouvement ni voile coloré. Le point « en
  attente » ne clignote plus non plus.

### S7 — Pas d'animation à l'ouverture
1. Recharger la page en pleine partie (F5).
- **Attendu** : le dossier et le score s'affichent **sans** animation. Seuls les **changements**
  animent ces deux éléments. Une demande de validation déjà présente au rechargement joue son
  arrivée, pour attirer l'attention.

## Tests automatisés (verts avec `make ci`)
- **Front** (154 specs) :
  - directive `Replay` : rien au premier rendu, animation à chaque changement, choix du sens
    (hausse ou baisse), aucune animation si la valeur ne change pas ;
  - HUD : hausse et baisse du score, sans animation au premier affichage ;
  - dossier : chaque nouvelle distribution anime (même mission, même cible), un simple changement
    d'affichage non ; compteur de distributions du store (acquittement, changement de mission) ;
  - carte « attaqué », succès et refus ; titre de fin.
- **Bout en bout** (`e2e/test_motion.py`, Chromium) : chaque moment déclenche bien son animation
  (nom de l'animation calculée par le navigateur), y compris le voile `::after`. Avec
  `prefers-reduced-motion: reduce`, tout est à `none`. Ce test a révélé que la règle globale ne
  couvrait pas les pseudo-éléments ; c'est corrigé. Un autre test fige l'effet tampon au début, au
  pic et à la fin, et vérifie qu'il ne provoque aucun défilement horizontal sur 390 px.
