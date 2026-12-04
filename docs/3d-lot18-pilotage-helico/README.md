# Lot 18a : piloter l'hélicoptère jusqu'au-dessus du CTV

Demande de Quentin du 03/12, première des deux PR du lot 18. Livré sur
`/3D/test/` seulement. Cette PR couvre le vol : modèle de vol, vent, CTV en
route, guidage par le treuilliste, alertes, caméras, bilan. Le treuillage
lui-même (câble, crochet, pendule, procédure du lot 14, chocs au pont) est la
PR 18b, après avis sur le ressenti du vol.

## Ce que fait le mode

### Entrées

- Bouton « Hélico » (icône d'hélicoptère), après ART, dans la barre d'actions
  du bas et dans la barre d'outils du HUD. Il montre le CTV et l'éolienne, arrête la lecture du temps et la
  rotation automatique de la caméra. À la fermeture, un capot d'éolienne
  choisi avant est remis.
- Module Cordes, scénario d'hélitreuillage du lot 14 : bouton « Piloter
  l'hélicoptère → » dans la branche treuillage. Il ouvre le vol avec le point
  du pont de ce scénario (l'endroit où est le brancard). Le scénario du lot 14
  reste jouable tel quel.

### Réglages avant le décollage

- Distance du CTV à l'éolienne : 200 à 1 500 m, 500 m par défaut (valeur du
  lot 14, à confirmer).
- Allure du CTV : route lente face au vent (défaut, 5 nœuds, lot 14), vent à
  30° tribord avant (règle ICS, voir les sources), ou en dérive (travers au
  vent, dérive de 3 % du vent plus le courant, estimé).
- Vitesse du CTV : 3 à 8 nœuds.
- Vent : celui de la scène, ou réglé ici (force et direction).
- Rafales et turbulence : faibles (5 %), modérées (10 %), fortes (18 %), ou,
  quand la prévision est là, d'après ses rafales (intensité tirée du rapport
  rafale / vent moyen).

### Le vol

- Départ 150 m sur l'arrière du point, 35 m au-dessus du pont, au cap et à la
  vitesse du CTV, collectif de stationnaire.
- But : la tête du bras de treuil 18 m au-dessus du point du pont, à ±3 m
  (hauteur du lot 14, à confirmer). Un cercle jaune marque le point sur le
  pont ; il suit le CTV dans la houle.
- L'éolienne est arrêtée pendant le vol (rotor immobile).
- Un disque de souffle rotor apparaît sur l'eau sous 36 m de hauteur.

### Le treuilliste

Il guide par messages, en haut de l'écran, comme à la radio de bord :

- loin du point : « Approche : point à 90 m » ;
- près du point : « avance 3 », « recule 1 », « droite 2 », « gauche 1 »,
  « monte 2 », « descends 1 », combinés (« avance 1, droite 2 ») ; mètres
  arrondis, plafonnés à 10 ; hauteur annoncée hors de la bande de ±3 m ;
- « Doucement, stabilise » si l'hélicoptère est sur le point mais bouge ;
- « Stable » sous 1,5 m et 0,5 m/s par rapport au pont ;
- « Stable, en position » après 3 s stables.

Un message nouveau part tout de suite (pas plus d'un toutes les 0,8 s), le
même est répété toutes les 3 s. La bulle devient verte quand c'est stable.

### Alertes

- « Trop près de l'éolienne ou de la fondation » : disque rotor, moyeu, queue
  ou bras de treuil à moins de 30 m de l'une ou de l'autre (à confirmer).
- « Hauteur minimale » : le point le plus bas de l'hélicoptère (roues, queue)
  à moins de 5 m de ce qui est dessous, mer ou CTV (à confirmer).
- Choc : contact avec la mer, le CTV, le rotor contre le CTV, l'éolienne ou la
  fondation. Le vol s'arrête et le bilan dit quoi et à quelle vitesse.

### Caméras

- Vue extérieure : derrière l'hélicoptère, cap suivi avec un retard de 1,2 s ;
  près du point, le cadrage descend vers le pont (pas en portrait, où l'écran
  est assez haut). Glisser pour tourner autour, molette pour la distance.
- Vue pilote : siège droit, regard 10° vers le bas.
- Vue treuilliste : depuis la porte, sous le bras de treuil, vers le bas ; le
  haut de l'image est l'avant de l'hélicoptère.

### Bilan

Durée, temps stable au-dessus du point, écart moyen et écart maximal de la
tête du bras de treuil au point (à l'horizontale, comptés depuis la première
entrée dans la zone dégagée de 5 m de diamètre), alertes (nombre et durée),
chocs. Boutons « Recommencer » et « Fermer ».

## Commandes

### Clavier (PC)

Les touches sont lues par leur place sur le clavier : ZQSD sur un clavier
AZERTY, WASD sur un QWERTY.

| Commande  | Touches            | Comportement                                         |
| --------- | ------------------ | ---------------------------------------------------- |
| Manche    | Z S Q D ou flèches | progressif tant que tenu, revient au trim au relâché |
| Collectif | R monte, F descend | progressif, reste où on le laisse                    |
| Collectif | Espace             | retour au collectif de stationnaire                  |
| Palonnier | A gauche, E droite | progressif tant que tenu, revient au neutre          |
| Précision | Maj tenue          | manche et palonnier au tiers, plus lents             |
| Trim      | T                  | la position du manche devient son repos              |
| Caméra    | V                  | extérieure, pilote, treuilliste                      |
| Pause     | P                  |                                                      |
| Fin       | Échap              | fin du vol et bilan                                  |

### Tactile (téléphone)

- Manche à droite : on le tient et on le déplace ; il revient au trim au
  relâché.
- Collectif à gauche : levier ; il reste où on le laisse ; double appui :
  collectif de stationnaire (comme Espace).
- Palonnier sous le collectif : deux pédales, qui s'enfoncent
  progressivement tant qu'on appuie (un appui bref est une petite
  correction).
- Trim, caméra, pause, fin : boutons. Ils réagissent au doigt même quand
  l'autre main tient le manche ou le levier.

## Modèle de vol

Simplifié mais physique, calculé 120 fois par seconde :

- Le manche commande une assiette (tangage, roulis), atteinte avec un temps
  de réponse : c'est le comportement d'un hélicoptère avec pilote automatique
  de tenue d'assiette, comme le Dauphin. L'assiette incline la poussée, qui
  fait avancer, reculer ou glisser.
- Le collectif règle la poussée, avec un temps de réponse ; le vario est
  amorti.
- Le palonnier commande une vitesse de lacet. L'effet girouette ramène le nez
  dans le vent relatif ; une variation de collectif donne un petit coup de
  lacet (couple du rotor).
- Traînée du fuselage (avant, côté, dessus) dans le vent relatif, traînée du
  rotor en translation.
- Effet de sol au-dessus de l'eau (Cheeseman et Bennett) : borne haute, la mer
  qui bouge en donne moins.
- Vent : moyen, croissant avec la hauteur ; rafales et turbulence cohérentes
  (modèle de Dryden du premier ordre), mêmes rafales à chaque essai pour une
  même configuration, ce qui permet de comparer deux vols.
- Le CTV suit son allure ; le pont monte et descend avec la houle (mouvements
  existants du CTV), et le point visé suit.

Ordres de grandeur obtenus, vérifiés par les tests : montée à plein collectif
7,6 m/s ; assiette atteinte à 63 % en 0,45 à 0,75 s ; lacet 30°/s ; dans
10 m/s de vent, stationnaire avec 1,5 à 4° d'assiette face au vent, 2,5 à 6°
dans 15 m/s.

## Sources et statut des valeurs

Les sites de la CAA (CAP 437), de l'ICS, de HeliOffshore et des guides G+ ne
sont pas accessibles depuis le conteneur de travail. Les règles ci-dessous
viennent d'extraits cités par des documents qui les reprennent. Ce qui n'a pas
été trouvé est marqué « à confirmer ».

| Valeur                                                                                                                                                            | Statut            | Origine                                                                                                                                                                            |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Masse max au décollage 4 300 kg, rotor de 11,94 m                                                                                                                 | sourcée           | données constructeur de l'AS365 N3, reprises par plusieurs fiches publiques                                                                                                        |
| Masse de vol 3 900 kg                                                                                                                                             | estimée           | équipage, carburant et treuil à bord                                                                                                                                               |
| Assiette max 20°, réponse 0,6 s                                                                                                                                   | estimées          | pilote automatique de tenue d'assiette                                                                                                                                             |
| Collectif de stationnaire 55 %, poussée max 1,35 fois le poids, réponse 0,35 s                                                                                    | estimées          | montée de 1 500 ft/min environ                                                                                                                                                     |
| Lacet 30°/s, réponse 0,5 s, girouette, couple                                                                                                                     | estimés           |                                                                                                                                                                                    |
| Surfaces de traînée                                                                                                                                               | estimées          |                                                                                                                                                                                    |
| Effet de sol                                                                                                                                                      | sourcé            | Cheeseman et Bennett, 1955                                                                                                                                                         |
| Vitesse induite                                                                                                                                                   | sourcée           | théorie de la quantité de mouvement                                                                                                                                                |
| Turbulence : spectre, échelles                                                                                                                                    | sourcées          | modèle de Dryden, échelles basse altitude de la MIL-F-8785C                                                                                                                        |
| Rapports des écarts-types 1 : 0,8 : 0,5, cisaillement 0,11                                                                                                        | sourcés           | IEC 61400-1 (Kaimal) ; exposant déjà utilisé par l'éolienne du projet                                                                                                              |
| Intensités 5 / 10 / 18 %, facteur de pointe des rafales 3                                                                                                         | estimés           |                                                                                                                                                                                    |
| Allure ICS : vent relatif à 30° sur l'avant, tribord avant si la zone de treuillage est à l'avant, bâbord avant si elle est à l'arrière, cap et vitesse constants | sourcée en second | manuel de formation SOLAS citant l'ICS « Guide to Helicopter/Ship Operations » ; à confirmer contre le guide lui-même                                                              |
| Zone dégagée de treuillage d'au moins 5 m de diamètre                                                                                                             | sourcée en second | ICS, repris par le manuel des hélistations de l'OACI et la CAP 437 ; obstacles limités autour (3 m puis 6 m), non modélisés ici                                                    |
| Éolienne arrêtée, pales immobilisées pendant un treuillage                                                                                                        | sourcée en second | recommandations HeliOffshore sur le treuillage aux éoliennes, et anciennes recommandations britanniques (pales en « Y ») ; ici le rotor est arrêté, sans position de pales imposée |
| Distance CTV–éolienne 500 m, route 5 nœuds face au vent                                                                                                           | à confirmer       | proposées au lot 14                                                                                                                                                                |
| Hauteur de treuillage 18 m, bande de ±3 m                                                                                                                         | à confirmer       | lot 14 pour 18 m                                                                                                                                                                   |
| « Stable » : 1,5 m, 0,5 m/s, 3 s                                                                                                                                  | à confirmer       |                                                                                                                                                                                    |
| Distance au rotor de l'éolienne et à la fondation : 30 m                                                                                                          | à confirmer       | aucun chiffre trouvé                                                                                                                                                               |
| Hauteur minimale du point bas : 5 m                                                                                                                               | à confirmer       | aucun chiffre trouvé                                                                                                                                                               |
| Angle de câble maximal                                                                                                                                            | à confirmer       | aucun chiffre trouvé ; utile à la 18b                                                                                                                                              |

Les guides G+ (sections A et B, 2021) existent mais leur contenu n'a pas pu
être lu.

## Taille

Nouveau module chiffré à la demande : 51 517 octets pour un plafond de
100 000. Rien n'est chargé tant que le bouton n'est pas pressé : une seule
ressource chiffrée est demandée au clic.

## Barre d'actions sur téléphone

Elle passe de six à sept boutons. Sur téléphone, « HUD · H » devient « HUD » :
la touche H n'y sert à rien, et sans elle le libellé tient sur une ligne. De
360 à 412 px de large, en français et en anglais, aucun bouton ne chevauche
un autre et aucun libellé n'est coupé. « Take the helm » passe sur trois
lignes à ces largeurs, le bouton grandit vers le haut. Sur PC, la barre est
la même avec « Hélico » en plus.

## Preuves

Banc local en rendu logiciel, sans GPU. Les captures sont transmises dans la
conversation de la tâche, pas dans le dépôt.

### Tests et build

- Tests de la source privée : 321/321, dont 10 pour ce lot, plus le module
  vol ajouté au test des modules à la demande (scellé à part, chargé à la
  demande, sans import, plafond de 100 000 octets).
  - Stationnaire stable sans commande ; réponses à la montée, à l'assiette, au
    lacet et au coup de couple.
  - Vent : dérive et assiette de stationnaire à 10 et 15 m/s, effet
    girouette ; effet de sol.
  - Turbulence : écarts-types à 15 % près, rapports 1 : 0,8 : 0,5,
    reproductible, corrélée à 1 s, décorrélée à 60 s.
  - Pilotabilité : un pilote d'essai simple tient le point à moins de 0,3 m
    par calme, 1,5 m dans 10 m/s modérés, 3 m dans 18 m/s forts.
  - CTV en route selon les trois allures, messages du treuilliste, bilan,
    réglages mal formés ramenés aux valeurs du lot 14, commandes clavier.
- `npm run lint` : 0 erreur. `npm run build` OK, `dist/3D` identique à
  `public/3D`.
- Coffre : seule l'entrée `runtime` change. Archive `source-3d` : même coffre,
  seuls l'IV et la taille changent.
- Aucun fichier en clair, mot de passe absent du dépôt.

### Scène de base

Rendu à instant figé, interface masquée, build scellé de `main` contre celui
de ce lot. Le plancher `main` contre `main` vaut 0 pixel.

| Écran     | Module jamais ouvert | Module ouvert puis fermé |
| --------- | -------------------- | ------------------------ |
| PC        | 0 pixel              | 0 pixel                  |
| Téléphone | 0 pixel              | 0 pixel                  |

Interface : seule la bande de la barre d'actions change (le bouton ajouté).

### Vols

Moteur réel, CTV en route lente face au vent à 500 m, point sur le pont
avant. Un pilote d'essai (dans la page, à partir de la télémétrie du module)
vole l'approche et le stationnaire.

- Houle moyenne (Hs 1,5 m, 7 s, vent 8 m/s) sur PC : messages « Approche :
  point à 150 m » puis « avance 10 » à « avance 1 », « Stable », « Stable, en
  position » à 86 s. Bilan sur 2 min 25 : 44 s stable, écart moyen 0,5 m,
  maximal 2,5 m, aucune alerte, aucun choc. Contrôle indépendant dans le
  repère du CTV : la tête du bras de treuil est à 0,24 m du point, 18 m
  au-dessus.
- Vent fort (Hs 2,5 m, 8 s, vent 18 m/s, rafales jusqu'à 28 m/s) sur PC :
  plus de corrections (« avance 10, gauche 1 », « Doucement, stabilise »),
  « Stable, en position » à 125 s. Bilan : 12 s stable, écart moyen 0,8 m,
  maximal 2,5 m, aucune alerte.
- Téléphone, commandes tactiles seules (vrais touchers à plusieurs doigts) :
  un doigt tenu et déplacé sur le manche, appuis sur le levier de collectif
  (et un double appui), appuis brefs sur les pédales, caméras changées au
  doigt pendant que l'autre tient le manche, fin par le bouton. « Stable, en
  position » à 91 s, cap tenu à ±2°. Bilan sur 2 min 48 : 60 s stable, écart
  moyen 0,4 m, maximal 2,5 m, une alerte de hauteur de 0,2 s (la queue passe
  au-dessus du mât du CTV quand le bras de treuil est au-dessus du pont
  avant : il reste 5 à 6 m, le seuil est 5 m), aucun choc.
- Ce passage sur téléphone a trouvé deux défauts, corrigés : les boutons ne
  répondaient pas à un appui fait pendant que l'autre doigt tient le manche
  (pas de clic du navigateur dans ce cas) ; les pédales passaient d'un coup à
  fond, trop pour une petite correction.

### Parcours dans l'app scellée (PC)

Connexion par mot de passe, bouton « Hélico », réglages, décollage. Z tenu :
assiette 9° ; relâché : retour à 4°. R puis Espace : collectif de 70 % à
66 % (stationnaire). V puis clic souris sur le bouton caméra : vue pilote,
puis treuilliste. P : « Reprendre », puis « Pause ». Échap : bilan. Fermeture
sans reste. Puis module Cordes : exemple de secours du lot 14 rejoué sur ses
19 étapes, bouton « Piloter l'hélicoptère → », le vol s'ouvre et les cordes
se ferment. Aucune erreur console.

### Perfs

Banc logiciel : les millisecondes ne valent que pour comparer entre elles.
Appels de dessin et triangles au plus haut sur quatre images, temps moyen
sur 40 images, deux passages alternés pour la scène de base.

| Écran     | Mesure                      | Appels | Triangles | ms / image |
| --------- | --------------------------- | ------ | --------- | ---------- |
| PC        | `main`, scène de base       | 142    | 1 506 096 | 509 / 517  |
| PC        | ce lot, scène de base       | 142    | 1 506 096 | 503 / 517  |
| PC        | module ouvert, réglages     | 142    | 1 506 096 | 508        |
| PC        | module ouvert, stationnaire | 104    | 414 496   | 313        |
| Téléphone | `main`, scène de base       | 148    | 1 513 632 | 267 / 262  |
| Téléphone | ce lot, scène de base       | 148    | 1 513 632 | 275 / 266  |
| Téléphone | module ouvert, réglages     | 148    | 1 513 632 | 281        |
| Téléphone | module ouvert, stationnaire | 92     | 394 848   | 125        |

Au stationnaire, la caméra regarde surtout la mer et le CTV : moins de
fondation à l'écran, d'où une image moins chère que la vue de base.

## Limites connues

- L'effet de sol est une borne haute ; le souffle du rotor ne pousse ni la mer
  ni le CTV (seul le disque sur l'eau le montre).
- Pas de treuil, de câble ni de crochet : c'est la PR 18b.
- Le comportement de l'hélicoptère est celui d'un modèle simplifié, réglé sur
  des ordres de grandeur ; le ressenti est à juger par Quentin avant la 18b.
