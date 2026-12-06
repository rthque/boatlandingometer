# Promotion test → prod : 6 décembre 2026

Feu vert de Quentin le 06/12. La promotion part de main à `188cd73`, après la
fusion du lot 18a (PR #55). La version TEST est copiée vers `/3D/` selon la
procédure « copie » de CLAUDE.md, sans mot de passe et sans rechiffrement.

## Ce qui part en prod

Tout ce qui a été livré sur `/3D/test/` depuis la promotion du 03/12 (PR #49) :

- **Lot 14, secours (PR #52)** : sous chaque étape des Cordes, une branche de
  secours. Elle enchaîne sur le secours ART vers le CTV, puis sur
  l'hélitreuillage depuis le CTV (procédure générique à valider, en 19 étapes
  dans l'exemple).
- **Lot 16, caméra, frise et interface (PR #53)** :
  - la barre de vues du haut est retirée ;
  - le cadrage est gardé en plein écran et au redimensionnement ;
  - la caméra suit le cordiste ;
  - la frise a une position intermédiaire entre deux étapes ;
  - on peut revenir en arrière dans les Cordes.
- **Lot 17, réalisme des cordes et du levage (PR #54)** :
  - le Y suit la traction ;
  - la corde en sac est sous le technicien ;
  - ancrages sur le toit de nacelle et la plateforme d'hélitreuillage ;
  - la charge du Levage ne se balance plus exagérément.
- **Lot 18a, pilotage de l'hélicoptère (PR #55)** :
  - on pilote le Dauphin jusqu'au-dessus du CTV ;
  - le treuilliste guide le pilote ;
  - alertes, trois caméras et bilan ;
  - clavier sur PC, commandes tactiles sur téléphone.

### Écart trouvé avant la copie : le bouton « Hélico » de la barre d'actions

Le build scellé de `/3D/test/` fusionné avec la PR #55 a été construit avant les
dernières retouches de la source du lot 18a. Pour le vérifier, la source du
lot 18a a été reconstruite à part, puis comparée au build de `main` après
déchiffrement :

- **Identiques octet pour octet** : le moteur de scène et les 16 ressources
  chiffrées, module de vol compris.
- **Différents** : le bundle de la page (357 octets) et sa feuille de style.

Ce qui manque donc à `/3D/test/`, et part ainsi en prod :

- **Le bouton « Hélico » de la barre d'actions**, en bas à droite quand le HUD
  est replié. Le mode Hélico reste accessible de deux façons :
  - le bouton hélicoptère de la barre du HUD (bouton « HUD · H », puis l'icône
    hélicoptère) ;
  - « Piloter l'hélicoptère → » à la fin de l'hélitreuillage du lot 14, dans les
    Cordes.
- **Le libellé « HUD » raccourci sur téléphone.** Il ne sert qu'avec le
  septième bouton. Sans lui, la barre garde ses six boutons sur une ligne, comme
  avant.

La promotion reste une copie de ce que Quentin a jugé sur `/3D/test/`. La
note du lot 18a décrivait ce bouton comme livré ; il ne l'était pas. Le
lot 18b reconstruit `/3D/test/` depuis la source complète, bouton compris. Il
arrivera en prod à la promotion suivante.

## Revenir en arrière

Deux voies, au choix :

1. **Annuler la fusion** : sur GitHub, ouvrir la PR de cette promotion une fois
   fusionnée, cliquer sur **Revert**, puis fusionner la PR créée. `/3D/` revient
   à la version d'avant, et `/3D/test/` ne change pas.
2. **Branche de sauvegarde** : `claude/prod-avant-promotion-2026-12-06` pointe
   sur `188cd73`, l'état de main juste avant cette promotion.
   - Restaurer `public/3D/` (hors `test/`) depuis cette branche :
     `git checkout claude/prod-avant-promotion-2026-12-06 -- public/3D`, sur une
     branche partie de `main`.
   - Remettre `public/3D/test/` tel qu'il est sur `main`.
   - Supprimer les fichiers qui n'existaient pas dans cette version :
     `git status` les montre.
   - Ouvrir une PR.

   La prod sauvegardée est celle de la promotion du 03/12 : entre `9521e5f` et
   `188cd73`, aucun fichier de `public/3D/` hors `test/` ne diffère.

## Vérifications (06/12, depuis `188cd73`)

- **Copie** : `public/3D/` est identique octet pour octet à `public/3D/test/`
  (`diff -rq --exclude=test public/3D public/3D/test` : aucune différence).
  `public/3D/test/` n'est pas modifié.
- **Coffre** : inchangé hors entrée `runtime`. Identifiant, sel, contrôle et
  itérations sont identiques à la prod d'avant.
- **Lint et build** :
  - `npm run lint` : 0 erreur (6 avertissements attendus) ;
  - `npm run build` OK, `dist/3D` identique à `public/3D` ;
  - les redirections `/3d/` et `/3d/test/`, le site principal et le workflow ne
    sont pas touchés.
- **Mot de passe** : le build est servi en local depuis `dist/`. Le mot de passe
  est accepté sur `/3D/` et sur `/3D/test/`, sans erreur console.
- **Étiquette TEST** (bandeau du haut, HUD affiché) : absente sur `/3D/`,
  présente sur `/3D/test/`.
  - Sur PC, elle est visible.
  - Sur téléphone, la mise en page masque ce bandeau, comme avant. L'étiquette
    est dans la page de `/3D/test/` et absente de celle de `/3D/`.
- **Rendu à instant figé**, `/3D/` contre `/3D/test/`, scène seule et page
  entière : 0 pixel d'écart sur PC (1024 × 640) et sur téléphone (Pixel 7). Le
  plancher de bruit (`/3D/` contre `/3D/`) est aussi de 0 pixel.
- **Parcours fonctionnel sur `/3D/`**, PC (1280 × 800) et téléphone (Pixel 7),
  sans erreur console :
  - **barre de temps** : la tête de lecture suit le clic ;
  - **Levage** :
    - ActSafe sur la pivot bar : étape de descente, contrôle de hauteur du sac,
      bouton de la swing gate ;
    - sac au-dessus du vide : flèche tournée hors de la plateforme (30° sur PC,
      29° sur téléphone) ; le sac descend sans se poser, jusqu'à 7,9 m (PC) et
      8,0 m (téléphone) sous le pont en 10 s ;
  - **Cordes v3** : l'exemple « cordes v3 », ses 7 étapes, jusqu'à la remontée
    à l'ActSafe, avec ses alertes ;
  - **ART** : drill A jusqu'à l'étape 5 sur 17 ;
  - **Hélico (lot 18a)**, ouvert par le bouton hélicoptère du HUD (absent de la
    barre d'actions, voir plus haut) :
    - carte de réglages, décollage ;
    - quelques secondes de vol : au clavier sur PC (manche, Espace), sans
      commande sur téléphone ;
    - fin du vol (Échap sur PC, bouton « Fin » au doigt sur téléphone), bilan,
      fermeture ;
  - **Secours du lot 14** : l'exemple de secours joue ses 19 étapes jusqu'à
    « Brancard à bord ». « Piloter l'hélicoptère → » passe ensuite la main au
    mode Hélico : les Cordes se ferment, la carte de réglages s'ouvre ;
  - fermeture de chaque fonction.

Captures : jointes à la PR dans la conversation, jamais dans le dépôt.
