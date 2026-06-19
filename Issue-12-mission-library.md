# Issue #12 — Bibliothèque locale de missions + onglet de configuration (scénarios)

Branche `feat/12-mission-library`. Frontend uniquement. Un écran **Configuration** (`/settings`),
accessible depuis l'accueil, héberge le sélecteur de langue (déplacé de l'en-tête) et la
**bibliothèque de missions personnalisées**, stockée sur l'appareil (localStorage).

## Pré-requis
- Front lancé (`npm start`, toolchain Node 20) ou `docker compose up`.

## Scénarios

### S1 — Accès à la configuration
1. Sur l'accueil, cliquer **Configuration**.
- **Attendu** : navigation vers `/settings` ; deux cartes : « Langue » et « Mes missions personnalisées ».
2. Bouton **Retour** → revient à l'accueil.

### S2 — Sélecteur de langue (déplacé ici)
1. Dans « Langue », basculer **FR ⇄ EN**.
- **Attendu** : l'UI change de langue à chaud ; le choix persiste après refresh (clé `murder.language`). L'en-tête ne contient plus de sélecteur.

### S3 — Ajouter une mission
1. Saisir « Fais dire « banane » à ta cible. » puis **Ajouter** (ou Entrée).
- **Attendu** : la mission apparaît dans la liste ; le champ se vide. Les espaces superflus sont retirés ; une saisie vide est ignorée.

### S4 — Modifier / supprimer
1. Éditer le texte d'une mission puis **Enregistrer** → le texte est mis à jour.
2. **Supprimer** une mission → elle disparaît de la liste.

### S5 — Persistance sur l'appareil
1. Ajouter 2–3 missions, recharger la page (F5).
- **Attendu** : les missions sont toujours là (DevTools › Application › Local Storage › clé `murder.custom-missions`).
2. Liste vide → message « Aucune mission pour l'instant. ».

### S6 — i18n de l'écran
- Basculer FR/EN : titres, libellés, placeholders, boutons (Ajouter/Enregistrer/Supprimer/Retour) traduits.

## Tests automatisés (verts en CI)
- `mission-library.spec.ts` : démarre vide, ajoute (trim), ignore le vide, modifie, supprime, persiste (réinstanciation), résiste à un stockage corrompu.
- `home.spec.ts` : `provideRouter` ajouté (Home utilise désormais `routerLink`).
- Total front : **23/23** ; `npm run build` OK ; parité i18n 70/70.

## Décisions / notes
- **Stockage local** (pas de comptes) — la bibliothèque est propre à l'appareil.
- Le sélecteur de langue est **déplacé** de l'en-tête vers Settings (comme prévu en #10). L'accès se fait depuis l'accueil ; l'effet de navigation de `App` ignore `/settings` pour ne pas en sortir l'utilisateur.
- Cette bibliothèque **alimentera le pool de partie** dans #13 (« depuis ma biblio »).
- La validation du motif réservé `core.NN` (clés catalogue) sera ajoutée avec #14.
