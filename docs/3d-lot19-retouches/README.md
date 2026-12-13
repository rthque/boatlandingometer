# Lot 19 : deux retouches

Sur `/3D/test/` seulement. Deux retouches :

1. le placement par défaut du CTV dans le pilotage de l'hélicoptère ;
2. deux règles ajoutées au `CLAUDE.md`.

## 1. Placement par défaut du CTV

### Le problème

Jusqu'ici, le CTV partait à 500 m au vent de l'éolienne, en route lente face au
vent (valeurs du lot 14). Or la houle dessinée par la scène s'éteint entre 200
et 400 m de l'éolienne, selon la grille de mer affichée. Le pont restait donc
immobile pendant tout le treuillage. Le banc ci-dessous le confirme : à 500 m,
la hauteur du pont ne varie pas du tout entre « Stable, en position » et
« À bord ».

Rapprocher simplement le CTV au vent ne suffit pas. En dérive, il avance vers
l'éolienne à 3 % du vent, plus le courant. L'hélicoptère, qui part 150 m
derrière le CTV, peut alors avoir l'éolienne sur sa route. Et un treuillage
plus lent que prévu finit trop près.

### Le choix

Nouveau réglage « Placement du CTV », avec deux options.

- **Passe par le travers de l'éolienne** (par défaut) :
  - le CTV dérive, travers au vent (3 % du vent plus le courant) ;
  - sa route passe à côté de l'éolienne, et la distance réglée est sa plus
    courte distance à elle ; par défaut 100 m ;
  - il est au plus près vers le milieu du treuillage : 180 s après le
    décollage, une estimation. Le pilote d'essai est à mi-treuillage entre
    145 et 200 s selon le vent, un pilote humain un peu plus tard ;
  - l'étrave est tournée vers l'éolienne. L'hélicoptère, qui part 150 m
    derrière le CTV, arrive donc du côté opposé.
  - La distance du CTV à l'éolienne ne descend jamais sous 100 m, quel que soit
    le temps passé : c'est la géométrie de la route qui le garantit, pas la
    durée.
- **Au vent de l'éolienne (lot 14)** : le placement d'avant, inchangé.

Les autres choix restent dans la carte de réglages : allure (route lente face
au vent, vent 30° tribord avant, dérive), vitesse, et distance de 100 à 1 500 m.
Changer de placement remet la distance et l'allure propres à ce placement
(100 m en dérive, ou 500 m face au vent) ; on peut les modifier ensuite.

**Anciens réglages.** Un réglage d'avant le lot 19 n'indique pas de placement
mais donne une distance ou une allure valide. Il est gardé tel quel : au vent
de l'éolienne, et ce qui lui manque reprend les valeurs du lot 14 (500 m, face
au vent). Le passage depuis Cordes ne transmet que le point du pont. Il reçoit
donc le nouveau défaut.

### Preuves : le moteur en Node, sans rendu

Banc `bench/lot19-hoist-node.mts`, dans la source privée et donc dans
l'archive. Il fait tourner le vrai code de la scène de vol (`scene.ts`) face à
un hôte de remplacement :

- la vraie mer de la scène : spectre, et portée de chaque vague selon la
  grille ;
- le vrai flottement du CTV ;
- le CTV réduit à des boîtes aux cotes publiées du Windcat : pont, bastingage,
  cabine, passerelle, mât ;
- la distance à l'éolienne calculée comme dans le moteur (mât, rotor en disque
  épais), avec la nacelle essayée tous les 30° pour garder le cas le pire ;
- la fondation représentée par une boîte large de 32 m.

Le pilote d'essai des lots 18 vole du décollage jusqu'à « À bord ».

Ce qui est mesuré pendant tout le treuillage, de « Stable, en position »
jusqu'à « À bord » :

- la hauteur du pont au point de treuillage (écart-type et amplitude) ;
- la vitesse verticale du pont ;
- la part de la houle encore présente à l'endroit du CTV (1 près de
  l'éolienne) ;
- sur tout le vol, la plus petite distance entre l'hélicoptère (bout des pales,
  moyeu, queue, tête du treuil) et l'éolienne ou la fondation ;
- le temps passé sous l'alerte des 30 m.

Conditions : mer de 1 m à 6 s pour 6 m/s de vent, 2 m à 7 s pour 12 m/s, 3 m à
8 s pour 18 m/s. Vent venant de 240°, 0°, 90°, 135° et 315°. Marée haute (9 m),
le cas le plus proche du rotor. Trois grilles : PC proche, PC lointain (celle
qu'on a dès que la caméra s'éloigne de plus de 110 m) et téléphone. Cela fait
45 vols. Chaque ligne du tableau regroupe les 5 directions.

| Grille      | Vent   | « À bord » (s) | Pont : écart-type (m) | Pont : amplitude min. (m) | Part de houle min. | Vitesse du pont max. (m/s) | Min. éolienne (m) | Min. fondation (m) | Alerte 30 m | CTV · éolienne max. (m) |
| ----------- | ------ | -------------- | --------------------- | ------------------------- | ------------------ | -------------------------- | ----------------- | ------------------ | ----------- | ----------------------- |
| PC proche   | 6 m/s  | 216            | 0,23 à 0,25           | 0,86                      | 0,88               | 0,52                       | 51,9              | 75,2               | 0 s         | 105                     |
| PC proche   | 12 m/s | 206 à 207      | 0,52 à 0,54           | 2,59                      | 0,93               | 1,25                       | 50,6              | 74,8               | 0 s         | 119                     |
| PC proche   | 18 m/s | 218 à 247      | 0,81 à 0,86           | 3,85                      | 0,96               | 1,55                       | 49,7              | 74,8               | 0 s         | 139                     |
| PC lointain | 6 m/s  | 216            | 0,24 à 0,25           | 0,90                      | 0,90               | 0,46                       | 51,9              | 75,2               | 0 s         | 105                     |
| PC lointain | 12 m/s | 206 à 207      | 0,53 à 0,54           | 2,65                      | 0,95               | 1,22                       | 50,6              | 74,8               | 0 s         | 119                     |
| PC lointain | 18 m/s | 218 à 229      | 0,84 à 0,86           | 3,89                      | 0,97               | 1,50                       | 49,7              | 74,8               | 0 s         | 139                     |
| Téléphone   | 6 m/s  | 214            | 0,27 à 0,29           | 1,10                      | 0,80               | 0,54                       | 51,9              | 75,1               | 0 s         | 105                     |
| Téléphone   | 12 m/s | 203 à 206      | 0,52 à 0,55           | 2,39                      | 0,89               | 1,10                       | 50,8              | 74,8               | 0 s         | 119                     |
| Téléphone   | 18 m/s | 217 à 245      | 0,71 à 0,77           | 3,00                      | 0,93               | 1,22                       | 50,1              | 74,8               | 0 s         | 139                     |

Le pont bouge avec la houle pendant tout le treuillage, dans les 45 vols. La
part de houle ne descend jamais sous 0,80. L'hélicoptère ne passe jamais à
moins de 49,7 m de l'éolienne (le disque du rotor, à marée haute) ni à moins de
74,8 m de la fondation, et l'alerte des 30 m ne se déclenche jamais. Aucun choc.

Mesures complémentaires, sur la grille du téléphone :

- **Courant de 1 m/s**, dans quatre directions, avec 6 puis 18 m/s de vent. Le
  courant n'est pas un critère demandé, mais la scène en a un quand la
  prévision le donne. Résultats :
  - les huit vols vont jusqu'à « À bord » ;
  - écart-type du pont de 0,16 à 0,84 m, part de houle d'au moins 0,72 ;
  - au moins 48,9 m de l'éolienne et 72,5 m de la fondation ;
  - aucune alerte des 30 m.

  Le CTV part plus loin (jusqu'à 287 m), parce que la dérive est plus rapide,
  mais sa route passe toujours à 100 m.

- **Ancien réglage** (500 m, face au vent) :
  - il garde son placement au vent ;
  - le pont reste immobile, comme avant (écart-type 0).

Tests ajoutés (`tests/lot19.test.mjs`), 339 sur 339 au vert :

- le défaut, les anciens réglages, et le passage depuis Cordes ;
- le placement au vent identique à celui du lot 18a ;
- en placement par le travers :
  - le CTV n'est jamais à moins de la distance réglée, de 0 à 2 000 s, quels
    que soient le vent, la direction, le courant et l'allure ;
  - il est à cette distance exactement au milieu du treuillage ;
  - l'étrave est tournée vers l'éolienne ;
- deux vols complets dans le moteur en Node, à 6 et 18 m/s.

Les deux attentes du lot 18 sur le réglage par défaut sont mises à jour.

Le module de vol pèse 86 742 octets, sous le plafond de 100 000. Les autres
modules sont inchangés à l'octet près.

## 2. Deux règles dans le `CLAUDE.md`

- Dans la « Definition of done » : chaque PR qui touche `/3D/test/` ou
  `source-3d/` prouve que le build scellé correspond à la source de l'archive.
  On restaure l'archive dans un dossier neuf, on reconstruit, et on compare le
  contenu déchiffré à celui de `/3D/test/`. C'est ce qui a manqué au lot 18a :
  le build publié n'avait pas le bouton « Hélico » de la source.
- Dans « Économie » : pendant un lot, on attend ses tâches en arrière-plan sans
  s'arrêter, et on ne s'arrête qu'une fois la PR ouverte.

Le `CLAUDE.md` est hors des chemins habituels d'une PR 3D. Il est modifié ici à
la demande explicite de Quentin.

## Vérifications

- Tests de la source : 339 sur 339.
- Dépôt :
  - `npm run lint` : 0 erreur, et les 6 avertissements habituels ;
  - `npm run build` OK, `dist/3D` identique à `public/3D`.
- Coffre : seule l'entrée `runtime` change. Le build renomme, comme à chaque
  fois, les ressources chiffrées du runtime.
- Archive `source-3d` : même coffre d'archive, IV neuf ; seuls `iv` et `size`
  changent ; 402 fichiers.
- Build conforme à la source :
  - l'archive de la branche est restaurée dans un dossier neuf (402 fichiers,
    11 ressources chiffrées reprises), installée, puis reconstruite ;
  - comparé à `/3D/test/`, le contenu déchiffré est identique : modules,
    styles, entrée et les 16 ressources.
- Mot de passe : présent nulle part dans le dépôt (0 occurrence).
- Scène de base et carte de réglages : voir la section suivante.

## Scène de base et carte de réglages

Banc des pixels habituel, sur les builds scellés de `main` et de cette branche,
à instant figé, au PC (1024 × 640) et au téléphone (Pixel 7). Scène de base
identique au pixel près :

- plancher `main` contre `main` : 0 pixel d'écart ;
- `main` contre ce lot : 0 ;
- après ouverture puis fermeture du module de vol : 0 ;
- barre de boutons : 0.

Aucune erreur console. La carte de réglages s'ouvre et se referme sans rien
laisser. La capture de la carte, gardée hors du dépôt, montre :

- le nouveau choix « Placement du CTV », sur « Passe par le travers de
  l'éolienne » ;
- « Distance de passage à l'éolienne : 100 m (par défaut) » ;
- l'allure « En dérive » ;
- la note qui explique ce placement.
