# Correctif Levage : sac posé sur le vide

Bug signalé par Quentin le 03/12. La même PR porte deux retouches du mode
Cordes demandées par Quentin le 03/12 (voir « Retouches Cordes »). Elle part de
main après la fusion du lot 13 (PR #50).

Bug du Levage : Au levage depuis la plateforme de la grue, un
sac amené au-dessus du vide semblait se poser sur rien. Il était même traîné de
côté sur un obstacle invisible qui l'empêchait de descendre.

## Le collisionneur fantôme

Le module Levage lit une seule fois la géométrie de la fondation dans la portée
de la grue. Il en tire une carte des hauteurs sur laquelle une charge se pose,
et des voxels pour les faces raides, qui sont les obstacles. Le fantôme était
dans la carte des hauteurs, pour trois raisons qui s'additionnaient :

1. **Chaque triangle horizontal remplissait tout son rectangle englobant.** Le
   bord ouest de la plateforme de la grue est en biais : ses grands triangles
   étalaient le pont dans le vide le long de ce bord. Il en allait de même
   autour des trous (tour) et des ponts annulaires.
2. **Une face en pente prenait partout la hauteur de son point le plus haut.**
   Est un « sol » toute face inclinée de moins de 53°. Sur le dessus d'un tube
   (entretoises du jacket), le sol flottait jusqu'à plusieurs mètres au-dessus
   de l'acier.
3. **Le filtre des crêtes du lot 10b** sert à ce qu'un sac ne se pose jamais sur
   une main courante. Il redescendait la cellule à la hauteur de ses voisines,
   et non au sol qui se trouve réellement sous elle : un sol apparaissait partout
   où la voisine était plus basse.

L'appui lui-même aggravait l'effet. Il prenait le plus haut sol trouvé dans un
carré de 1,2 m centré sur le crochet. Le coin de ce carré tenait donc le sac
jusqu'à 0,6 m au-delà de ses bords, et le carré ne suivait pas le sac quand la
chaîne penchait.

Sur le vrai modèle, la carte de main comptait 11 555 cellules de sol sur 23 545
sans aucune géométrie visible dessous.

Les autres pistes ont été vérifiées et écartées :
- aucune maille masquée n'est lue (aucune dans la structure) ;
- le garde-corps et les battants de la swing gate sont de vraies collisions,
  inchangées ;
- le « niveau du pont » du lot 10b ne sert qu'à l'affichage de la montée ;
- le pont du CTV n'est testé que là où le CTV est. Sa carte avait le même défaut
  de rectangle englobant, corrigé du même coup.

## Correction (module Levage seulement)

- Une cellule de sol n'est retenue que si le triangle la recouvre vraiment, vu
  de dessus (test par axes séparateurs). La cellule prend la hauteur du triangle
  à cet endroit, et non celle de son sommet le plus haut.
- La grille passe de 25 cm à 10 cm.
- Chaque cellule garde jusqu'à 4 niveaux de sol, l'un au-dessus de l'autre. Une
  crête (main courante, lisse intermédiaire) descend de niveau en niveau
  jusqu'au sol réel qui est dessous, ou à rien.
- L'appui se lit sous la vraie empreinte de la charge : le fond des sacs, tourné
  avec la flèche et centré sur les sacs, même quand la chaîne penche, sondé tous
  les 10 cm. Sans charge, le bout du gréement.
- Coût : l'ouverture du module prend environ 0,55 s dans Node, contre 0,4 à
  0,5 s auparavant ; le temps par image est inchangé. Le module scellé passe de
  88 383 à 92 523 octets.

## Retouches Cordes

- **Pendule en cas de rupture d'une déviation simple** :
  - le seuil d'amplitude de 1,5 m est supprimé, réglage compris ;
  - l'alerte « pendule dangereux » ne dépend plus que du contact de l'arc avec
    la structure ou un obstacle ;
  - l'amplitude reste affichée, dans Calculs et dans le texte de l'alerte ;
  - un scénario enregistré qui porte encore l'ancien réglage se lit sans erreur,
    et le réglage est ignoré.
- **Sangles d'une double déviation** : 0,6 m confirmé, la mention « à
  confirmer » est retirée. Calculs affiche « sangles 0,6 m · confirmé ». La note
  du lot 13 (`docs/3d-cordes-v3/`) est mise à jour en conséquence.
- **Preuves** (suite privée, `tests/pendule.test.mjs`) :
  - sur les chiffres, un pendule sans contact ne déclenche aucune alerte, à 3 m,
    6 m ou 11 m d'amplitude ; avec contact, l'alerte apparaît, avec son
    amplitude ;
  - sur le vrai modèle, avec la scène Cordes dans Node : le même pendule de 3 m,
    à 60 m de la structure, ne touche rien et ne déclenche aucune alerte ;
    au-dessus de la plateforme de la grue, son arc traverse le pont et l'alerte
    apparaît ;
  - dans l'app, l'exemple « cordes v3 » garde son alerte de pendule à l'étape
    de la déviation simple, dont l'arc heurte la structure.

Inchangé : garde-corps, battants fermés, pont de la plateforme, CTV, rupture des
sangles, sac à l'eau, ActSafe, swing gate.

## Preuves

Test sur le vrai modèle, dans la suite privée (`tests/fix-vide.test.mjs`, sans
rendu) :

- **Sols** : chacune des 15 797 cellules de sol dans la portée de la grue repose
  sur de la géométrie visible (rayon vertical double face, et acier à moins de
  15 cm dans la cellule). 0 cellule fantôme ; il y en avait 11 555 sur main.
- **Descentes** : le sac (2 × 240 L) est déplacé hors du bord dans 8 directions
  en pleine mer (rien de visible à moins de 1,2 m), puis dans 8 directions au ras
  du bord (rien sous les sacs à moins de 0,6 m, mais de l'acier à moins de
  1,2 m). Il part de 3 hauteurs au-dessus du pont de la plateforme : 0,3 m, 1 m
  et 2 m. 3 m est hors d'atteinte : sous la poulie, câble au minimum, le fond des
  sacs plafonne vers 2,3 m.
  - 48 descentes à pleine vitesse : jamais posé, jamais un contact sans acier
    visible tout près.
  - En pleine mer : aucun contact, dérive latérale de 23 cm au plus, toutes
    jusqu'à la mer.
  - Au ras du bord : 20 descentes jusqu'à la mer. Les 4 autres, aux caps 271° et
    272°, s'arrêtent vers 2,6 à 2,8 m au-dessus de l'eau contre de l'acier
    visible sous le bord : une vraie collision, qui reste.
  - Sur main, le même test échoue dès le premier cas : au cap 28°, en pleine
    mer, parti à 0,3 m, le sac reste posé sur rien pendant toute la descente.
- **Vrais appuis** :
  - à la butée de départ, le sac descendu se pose sur le pont, là où le pont
    est ;
  - tout le long du cercle du crochet, chaque point au-dessus du pont tient la
    charge, et aucun point au-dessus du vide ne la tient ;
  - sur main, un appui à la hauteur du pont apparaissait au-dessus du vide
    (26°) ;
  - aucun sac ne se pose sur une main courante (test du lot 10b inchangé).
EOF
echo ok
Dans l'app scellée de `/3D/test/` (banc local, rendu logiciel), avec la grue au
treuil, le sac (2 × 240 L) est tourné au cap 28°, au-dessus du vide, puis
descendu 10 s :

| | PC | Téléphone |
|---|---|---|
| main | se pose « sur la plateforme » à la hauteur du pont, au-dessus du vide, et y reste | idem |
| correctif | descend sans s'arrêter : 7,9 m sous le pont en 10 s, « suspendue » | idem : 7,8 m sous le pont |

- Au-dessus du pont du CTV (cap 183°), sur PC, le sac se pose sur le pont du CTV
  (« ctv », 5,85 m) ; à côté du CTV (cap 230°), il descend jusqu'à l'eau, contre
  la coque, sans se poser.
- Le build final refait le cas du vide sur PC avec le même résultat.
- Aucune erreur console.

Captures avant et après sur PC et téléphone : jointes à la PR dans la
conversation, jamais dans le dépôt.

Non-régression :
- code principal du runtime identique octet pour octet à celui de main après
  le lot 13 (`compare-runtime`). Changent seulement :
  - le module Levage ;
  - le module Cordes (228 626 → 228 330 octets) ;
  - le module ART, qui embarque les réglages par défaut des Cordes ;
- coffre inchangé hors entrée `runtime` ;
- socle à instant figé, main contre ce correctif, plancher de bruit 0. Mesuré
  avant la fusion du lot 13 ; le code principal du runtime est le même
  aujourd'hui :
  - 0 pixel d'écart module jamais ouvert, sur PC et téléphone ;
  - après ouverture puis fermeture du module : 0 pixel sur téléphone, 1 pixel
    d'une unité de couleur sur PC (le même qu'aux lots 5 et 10b, déjà produit par
    le module Levage de main) ;
  - HUD identique ;
- suite privée : 277 tests sur 277, dont les 3 du correctif Levage, les 2 du
  pendule, ceux du lot 10b (swing gate, main courante, ActSafe) et ceux du
  lot 13 ;
- lint public : 0 erreur. Lint privé : les 23 erreurs déjà présentes, aucune
  nouvelle ;
- `npm run build` OK, `dist/3D` identique à `public/3D` ;
- archive `source-3d/` rafraîchie et vérifiée par restauration.
