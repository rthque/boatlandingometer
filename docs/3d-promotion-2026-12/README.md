# Promotion test → prod : décembre 2026

Feu vert de Quentin le 02/12 : tout ce qui est livré sur `/3D/test/` part en
production. La promotion est refaite le 03/12 depuis main à `e7ab088`, après la
fusion du lot 13 (PR #50) et du correctif Levage (PR #51). La version TEST est
copiée vers `/3D/` selon la procédure « copie » de CLAUDE.md, sans mot de passe
et sans rechiffrement.

## Ce qui part en prod

Tout ce qui a été livré sur `/3D/test/` depuis la dernière promotion du 01/11
(éolienne affichée par défaut). La rotation du mot de passe du 10/11 était déjà
appliquée aux deux dossiers.

- Levage (lots 4, 4b, 10 et 10b) : grue de transfert, pose sur le CTV, ActSafe
  sur la charge et sur la pivot bar, swing gate à deux battants, œil de la pivot
  bar à 2,08 m du pont, contrôle de la hauteur du sac.
- Correctif Levage (PR #51) : un sac amené au-dessus du vide ne se pose plus sur
  rien ; il descend jusqu'à la mer, et ne se pose que sur de l'acier réel.
- Accès sur cordes (lots 6, 6b, 6c, 12) : cordes, ancrages, déviateurs,
  fractionnements, Jag System, grillons de 2 et 5 m, chaîne d'assurage et force
  de choc, nacelle et trappe, techniciens réalistes, brancard et évacuation.
- Cordes v3 (lot 13) : corde de sécurité avec ActSafe, déviation simple et
  double, pendule en cas de rupture, exemple « cordes v3 » en 7 étapes.
- Retouches Cordes (PR #51) : alerte de pendule sur contact seulement, sangles
  de double déviation à 0,6 m confirmées.
- ART (lot 5) : drills de secours rejoués, descente par la grue.
- CTV (lots 7, 7b) : avant du navire, nom repeint, sangles, wingrips, son de
  collision.
- SRL et échelles (lots 8 et 11) : SRL de 15 m et de 25 m, clamp à 3,50 m.
- Barre de temps et météo (lots 1a, 1b, 1c) : barre sur 14 jours,
  boatlandingometer comme fonction, réglages météo, barre rangée en haut à
  droite au pilotage.
- Mer (lot 9) : une seule mer jusqu'à l'horizon, courant prévu, eau portée par
  le courant, CTV qui le subit.
- Page d'accès : la clé des scénarios enregistrés est mémorisée à part (un
  jeton « Se souvenir » déjà mémorisé reste valable, le coffre étant le même).

## Revenir en arrière

Deux voies, au choix :

1. **Annuler la fusion** : sur GitHub, ouvrir la PR de cette promotion une fois
   fusionnée, cliquer sur **Revert**, puis fusionner la PR créée. `/3D/` revient
   à la version d'avant, et `/3D/test/` ne change pas.
2. **Branche de sauvegarde** : `claude/prod-avant-promotion-2026-12-02` pointe
   sur `71fb265`. Elle reste valable pour cette promotion refaite : entre
   `71fb265` et `e7ab088`, aucun fichier de `public/3D/` hors `test/` ne diffère
   (`git diff --name-only 71fb265 e7ab088 -- public/3D ':!public/3D/test'` : 0
   fichier). Les PR #50 et #51 n'ont touché que `/3D/test/`. La prod sauvegardée
   est donc exactement celle que cette promotion remplace. Pour revenir en
   arrière, restaurer `public/3D/` (hors `test/`) depuis cette branche :
   `git checkout claude/prod-avant-promotion-2026-12-02 -- public/3D` sur une
   branche partie de `main`, remettre `public/3D/test/` tel qu'il est sur
   `main`, supprimer les fichiers qui n'existaient pas dans cette version
   (`git status` les montre), et ouvrir une PR.

## Vérifications (03/12, depuis `e7ab088`)

- `public/3D/` est identique octet pour octet à `public/3D/test/`
  (`diff -rq --exclude=test public/3D public/3D/test` : aucune différence).
- Coffre inchangé hors entrée `runtime` : identifiant, sel, contrôle et
  itérations identiques à la prod d'avant.
- `npm run lint` : 0 erreur (6 avertissements attendus). `npm run build` OK,
  `dist/3D` identique à `public/3D`. Les redirections `/3d/` et `/3d/test/`, le
  site principal, le workflow et `/3D/test/` ne sont pas touchés.
- Build servi en local depuis `dist/` : le mot de passe est accepté sur `/3D/` et
  sur `/3D/test/`, sans erreur console.
- Étiquette TEST, à côté du nom dans le bandeau du haut (HUD affiché, touche H) :
  absente sur `/3D/`, présente sur `/3D/test/`. Sur PC, l'étiquette est visible.
  Sur téléphone, la mise en page masque ce bandeau, comme avant cette promotion ;
  l'étiquette est présente dans la page de `/3D/test/` et absente de celle de
  `/3D/`.
- Rendu à instant figé, `/3D/` contre `/3D/test/`, scène seule et page
  entière : 0 pixel d'écart sur PC (1024 × 640) et sur téléphone (Pixel 7).
  Le plancher de bruit (`/3D/` contre `/3D/`) est lui aussi de 0 pixel.
  Ces captures sont prises HUD replié, comme à l'ouverture : l'étiquette n'y
  figure pas. Elle est contrôlée à part, au point précédent.
- Parcours fonctionnel sur `/3D/`, PC et téléphone, sans erreur console :
  - barre de temps : la tête de lecture suit le clic ;
  - Levage : ActSafe sur la pivot bar, étape de descente, contrôle de hauteur
    du sac, bouton de la swing gate ;
  - Levage, sac au-dessus du vide : flèche tournée hors de la plateforme (31°
    sur PC, 28° sur téléphone), le sac descend sans jamais se poser, jusqu'à
    7,9 m (PC) et 8,3 m (téléphone) sous le pont en 10 s ;
  - Cordes v3 : l'exemple « cordes v3 », ses 7 étapes, jusqu'à la remontée à
    l'ActSafe, avec ses alertes ;
  - ART : drill A jusqu'à l'étape 5 sur 17 ;
  - fermeture de chaque fonction.

Captures : jointes à la PR dans la conversation, jamais dans le dépôt.
