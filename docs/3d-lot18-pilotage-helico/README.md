# Lot 18a : piloter l'hélicoptère jusqu'au-dessus du CTV

Demande de Quentin du 03/12, première des deux PR du lot 18. Livré sur
`/3D/test/` seulement. Cette PR couvre le vol : modèle de vol, vent, CTV en
route, guidage par le treuilliste, alertes, caméras, bilan. Le treuillage
lui-même (câble, crochet, pendule, procédure du lot 14, chocs au pont) est la
PR 18b, après avis sur le ressenti du vol. Elle est décrite à la fin de ce
document (« Lot 18b : le treuillage »).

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
- Treuil, câble et crochet : voir la 18b, plus bas.
- Le comportement de l'hélicoptère est celui d'un modèle simplifié, réglé sur
  des ordres de grandeur ; le ressenti est à juger par Quentin avant la 18b.

# Lot 18b : le treuillage

Suite du plan validé le 04/12, demandée le 06/12. Livré sur `/3D/test/`
seulement. Le vol de la 18a ne change pas. Le treuilliste à la porte manœuvre
maintenant le treuil, et la victime monte jusqu'à bord.

## Ce qui se passe une fois « Stable, en position »

Le treuilliste reste à la porte et manœuvre le treuil. Un sauveteur descend
au câble. Le lot 14 appelait « treuilliste » l'homme au câble ; la Marine
distingue les deux rôles, et le mode aussi.

1. **Crochet seul vers le pont.** « Je descends le crochet », avec la hauteur
   qui reste.
2. **Décharge électrostatique** au premier contact du crochet avec le pont :
   étincelle, puis « Crochet au pont, décharge ». Le câble est laissé mou
   pendant 2 s.
3. **Remontée du crochet** à la porte, puis « Sauveteur au crochet » (6 s).
4. **Descente du sauveteur**, puis « Sauveteur au pont ».
5. **Élingage du brancard** : 25 s, simplifié. Le câble est gardé mou et suit
   le pont qui monte et descend.
6. **Hissage** : « Brancard accroché, on hisse ».
   - Le mou est repris lentement, puis le brancard quitte le pont.
   - Le treuil monte au plus à 0,76 m/s en charge, lentement près de la porte.
7. **« Brancard à la porte »**, puis **« À bord »**. Le vol se termine 3 s plus
   tard sur le bilan.

Le treuil va vite en pleine course et lentement (0,3 m/s) à moins de 3 m du
pont ou de la porte.

### Les limites du treuilliste

Elles valent pendant tout ce qui pend hors de la porte ou repose sur le pont.

- **Écart de plus de 2,5 m** au point, ou **câble à plus de 15°** : « Stop
  treuil ». Le treuil s'arrête. Il repart 2 s après le retour dans les limites.
  - Pendant l'élingage, on lit « On attend », et le chrono de l'élingage
    s'arrête.
- **Écart de plus de 5 m**, ou **câble à plus de 25°** : « On remonte ».
  - Le crochet remonte à la porte ; le sauveteur ou le brancard remontent à
    5 m au-dessus du pont.
  - Pendant le hissage, celui-ci continue.
  - On ne reprend qu'après 3 s dans les limites et un nouveau « Stable, en
    position ».
- À portée de la porte (moins de 2 m de câble en plus de sa longueur rangée),
  la charge est rentrée quel que soit l'angle : un câble court penche vite, et
  il n'y a plus rien à arrêter. Aucun « Stop treuil » après « Brancard à la
  porte ».
- Ses appels passent devant ceux du pilote pendant 2,5 s. Ensuite, le guidage
  (« droite 1 ») reprend. Pendant un arrêt, les deux s'affichent ensemble :
  « Stop treuil · droite 2 ».

## Le câble et le crochet

Le crochet est une masse au bout d'un câble de longueur variable, accroché à
la tête du bras de treuil. Le câble ne s'allonge jamais au-delà de ce qui est
déroulé. Il peut se détendre, quand la charge repose sur quelque chose.

- **Ce qui pend** :

  | Charge                | Masse  | Prise au vent (travers / dessus) |
  | --------------------- | ------ | -------------------------------- |
  | Crochet seul          | 12 kg  | 0,03 / 0,03 m²                   |
  | Sauveteur             | 100 kg | 0,6 / 0,35 m²                    |
  | Sauveteur et brancard | 210 kg | 1,1 / 1,6 m²                     |

  La prise au vent est une surface multipliée par son coefficient de traînée.
  Toutes ces valeurs sont estimées, sauf la masse du brancard (9,1 kg, lot 12).

- **Le vent** à la hauteur de la charge, rafales comprises.
- **Le souffle du rotor** :
  - il descend à deux fois la vitesse induite sous le disque (environ 23 m/s) ;
  - il s'efface au-delà du rayon et est emporté sous le vent en descendant ;
  - près du pont ou de la mer, il s'étale à l'horizontale ;
  - ses remous poussent la charge de côté.
- **Les mouvements de l'hélico** : le haut du câble suit la tête du bras.
- **La charge tire sur l'hélico** tant qu'elle pend, câble tendu. Il s'enfonce
  quand le brancard quitte le pont : il faut un peu plus de collectif.
  Espace (et le double appui) en tient compte.

Contrôles faits par les tests :

- en air calme, la période est 2π√(L/g) ;
- dans un vent régulier, le câble penche de la traînée sur le poids ;
- l'oscillation s'amortit lentement.

## Contacts et chocs

Chaque contact est signalé avec sa vitesse, c'est-à-dire la vitesse à laquelle
la charge et ce qu'elle touche se rapprochent.

- **Ce qui touche** : le crochet, le sauveteur ou le brancard.
- **Contre quoi** :
  - le pont ;
  - le bastingage et ce qui dépasse du pont de plus de 35 cm ;
  - la mer ;
  - l'hélicoptère : le flanc de la cabine, près de la porte.
- **Choc** au-delà de 1 m/s (estimé).
- **Le pont qui monte sous le crochet** : avec la houle, le pont rattrape le
  crochet. La vitesse du contact est alors celle du pont, plus celle du
  crochet qui descend. Le câble se détend. Quand le pont redescend, le câble
  se retend d'un coup : c'est un « à-coup », compté dans le bilan s'il a été
  mou au moins 0,2 s et se retend à plus de 0,5 m/s. Le crochet rangé sous le
  bras, qui bat contre la cabine en vol, n'est pas compté.
- Sur le pont, la charge suit le pont et ne le quitte que s'il redescend plus
  vite qu'elle ne tombe. Frottement sec : elle tient tant que la poussée du
  vent et du souffle reste sous 0,5 g (bottes ou brancard sur pont mouillé,
  estimé), et glisse au-delà ; un câble tendu peut encore la traîner. Un
  sauveteur tient ainsi dans 22 m/s de vent et glisse dans 45 m/s. Avant
  cela, le frottement était une simple traînée vers la vitesse du pont : par
  vent fort, le sauveteur dérivait lentement jusqu'au bastingage.
- La charge repose sur la hauteur moyenne de ce qui est sous son empreinte :
  un brancard à cheval sur le bastingage penche au lieu de rester à plat à sa
  hauteur. Elle touche le bastingage dès qu'un point de l'empreinte est
  dessus.
- Une charge passée sous le niveau du pont n'est plus portée par une surface
  qui la dépasse de plus de 60 cm : elle a glissé hors du bord et pend le long
  de la coque, sans être remise d'un coup sur le bastingage. Le vent fort l'a
  montré : sans cette règle, un brancard passé de l'autre côté remontait de
  3,8 m d'une image à l'autre, compté comme un choc à 3,9 m/s. Sur le pont, le
  bastingage arrête toujours la charge : un premier essai qui appliquait la
  règle partout laissait le sauveteur, poussé par le câble, traverser le
  bastingage et tomber à la mer.
- Un nouveau contact demande que la charge ait quitté son appui au moins
  0,25 s. Posée sur un bord inégal, elle ne compte pas un contact à chaque
  secousse.

## Alerte d'angle du câble

« Angle du câble : plus de 15° (à confirmer) ». Le seuil est le même que
l'arrêt du treuil. Le panneau affiche l'angle en continu, avec une barre qui
passe au rouge au-delà de 15°.

## Ce que montre le panneau

Sous les instruments, une bande « Treuil » :

- l'étape en cours, et s'il est arrêté ou en remontée ;
- le câble déroulé et le sens du treuil ;
- l'angle du câble ;
- la hauteur de la charge au-dessus du pont ;
- le dernier contact, pendant 4 s.

## Bilan

À la fin, le bilan du vol de la 18a, plus une partie « Treuillage » :

- la durée, du premier tour de treuil à « À bord », ou « non terminé » ;
- l'angle maximal du câble ;
- les contacts du crochet, du sauveteur et du brancard : nombre et vitesse
  maximale, chaque choc détaillé ;
- les arrêts du treuil, les remontées et les à-coups du câble.

Quand le brancard est à bord, le titre devient « Brancard à bord · bilan ».

## La houle sous le pont : à moins de 300 m de l'éolienne

La mer physique de la scène (lot 9) ne porte la houle qu'autour de la
fondation : chaque vague s'efface au-delà d'une portée liée à la finesse de la
grille de mer. Mesuré sur le spectre d'une mer de Hs 3 m, la hauteur
significative équivalente vaut 3,0 m à la fondation, 2,8 m à 100 m, 1,8 m à
200 m, 0,55 m à 300 m, et zéro au-delà de 400 m.

Le CTV de la 18a part à 500 m par défaut, et en route lente il s'éloigne
encore : son pont ne bouge plus quand le treuillage commence. Le vent, les
rafales et la turbulence restent, pas la houle.

Pour treuiller sur un pont qui bouge, la carte de réglages propose maintenant
100 et 150 m, et le dit : « La houle de la scène s'éteint vers 300 m de
l'éolienne : pour un pont qui bouge, CTV à 100–200 m, en dérive. » En dérive,
le CTV part au vent de l'éolienne et dérive vers elle (placement de la 18a) :
par vent fort, partir de 300 m.

Étendre la houle physique au large toucherait la scène de base ; ce n'est pas
fait ici.

## Vue treuilliste

La caméra de la porte regarde le câble, le crochet, le sauveteur et le
brancard d'en haut, avec le pont en dessous. Le brancard est dessiné sur le
pont dès le décollage, au point visé.

## Sources et statut des valeurs du treuil

| Valeur                                                                                          | Statut            | Origine                                                                                                                                                  |
| ----------------------------------------------------------------------------------------------- | ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Câble de 88 m                                                                                   | sourcée en second | catalogue d'un treuil de sauvetage électrique monté sur la famille Dauphin, consulté par une copie en ligne, à confirmer contre la fiche du constructeur |
| Déroulement 1,4 m/s, enroulement 1,4 m/s à vide et 0,76 m/s à 272 kg                            | sourcée en second | même catalogue ; un autre constructeur annonce des ordres de grandeur voisins (0,8 m/s à 272 kg, 1,27 m/s à 136 kg)                                      |
| Accélération du treuil 0,8 m/s², 0,3 m/s à moins de 3 m du pont ou de la porte                  | estimée           | ralenti d'approche usuel, sans chiffre trouvé                                                                                                            |
| Arrêt du treuil au-delà de 2,5 m d'écart ou de 15° de câble ; remontée au-delà de 5 m ou de 25° | à confirmer       | l'écart reprend la bande de stationnaire de la 18a ; aucun angle limite chiffré trouvé (les constructeurs parlent seulement d'angle de câble excessif)   |
| Masses et prises au vent du crochet, du sauveteur, du brancard chargé                           | estimées          | sauf le brancard vide, 9,1 kg (lot 12)                                                                                                                   |
| Décharge au premier contact, 2 s de câble mou ; sauveteur au crochet 6 s ; élingage 25 s        | estimées          | procédure du lot 14, durées simplifiées                                                                                                                  |
| Choc au-delà de 1 m/s ; à-coup : câble mou au moins 0,2 s puis retendu à plus de 0,5 m/s        | estimés           |                                                                                                                                                          |
| Souffle du rotor : deux fois la vitesse induite sous le disque, étalement près de la surface    | estimé            | théorie de la quantité de mouvement, vitesse induite de la 18a                                                                                           |

## Taille

Module vol chiffré à la demande : 85 131 octets pour un plafond de 100 000
(51 517 en 18a). Les autres modules et plafonds ne bougent pas, et rien de plus
n'est chargé avant le clic sur « Hélico ».

## Le bouton « Hélico » arrive avec ce lot

Le build de la 18a publié sur `/3D/test/` (celui de `main` au départ de cette
branche) n'avait pas le bouton « Hélico » dans la barre d'actions, alors que la
note de la 18a le décrit : son runtime avait été scellé avant l'ajout du bouton.
Le bouton y est dans ce build, à côté de « ART ». C'est la seule différence de
l'interface au repos (voir « Scène de base » plus bas).

## Preuves

Banc local en rendu logiciel, sans GPU. Les captures sont transmises dans la
conversation de la tâche, pas dans le dépôt. Tous les hélitreuillages sont
volés par le pilote d'essai de la 18a, dans le moteur réel, avec le module de
ce lot ; le treuilliste est celui du module, sans aide.

### Tests et build

- Tests de la source privée : 335/335, dont 14 pour ce lot.
  - Pendule : période en air calme, inclinaison sous un vent régulier,
    amortissement lent, câble jamais plus long que ce qui est déroulé.
  - Descente au rythme du treuil, sans mou ni à-coup, avec ou sans
    balancement.
  - Le pont qui monte sous le crochet : contact à la vitesse de rencontre,
    câble mou, puis à-coup quand le pont redescend.
  - Souffle du rotor : environ deux fois la vitesse induite sous le disque,
    rien loin du disque, emporté sous le vent, étalé près de la surface.
  - Procédure complète, arrêts et remontées, reprise après « Stable, en
    position », rentrée près de la porte sans arrêt.
  - Contacts sur un bord inégal comptés une fois ; charge passée hors du bord
    laissée le long de la coque ; frottement sec sur le pont.
  - Bilan, contacts contre la cabine, câble déroulé, traction sur l'hélico et
    collectif de stationnaire qui la porte.
- Anciens projets : les tests du lot 14 (projets enregistrés à l'ancien
  format, rouverts et rejoués) et de la 18a (réglages anciens ou mal formés
  ramenés aux valeurs du lot 14) sont inchangés et au vert. Le treuillage
  n'ajoute rien à ce qui est enregistré.
- `npm run lint` : 0 erreur. `npm run build` OK, `dist/3D` identique à
  `public/3D`.
- Coffre : seule l'entrée `runtime` change. Archive `source-3d` : même coffre,
  seuls l'IV et la taille changent. Restaurée puis reconstruite, elle redonne
  le contenu déchiffré de ce `/3D/test/` à l'identique (code et ressources).
- Aucun fichier en clair, mot de passe absent du dépôt.

### Scène de base

Rendu à instant figé, interface masquée, build scellé de `main` contre celui
de ce lot. Le plancher `main` contre `main` vaut 0 pixel.

| Écran     | Module jamais ouvert | Module ouvert puis fermé |
| --------- | -------------------- | ------------------------ |
| PC        | 0 pixel              | 0 pixel                  |
| Téléphone | 0 pixel              | 0 pixel                  |

Interface : seule la bande de la barre d'actions change, par le bouton
« Hélico ».

### Hélitreuillages de bout en bout

CTV en dérive, point sur le pont avant, cap de 240°. Chaque vol va du
décollage au bilan « Brancard à bord ».

| Cas           | Mer et vent                                | Départ du CTV | Houle du pont | À bord | Treuillage | Angle maximal |
| ------------- | ------------------------------------------ | ------------- | ------------- | ------ | ---------- | ------------- |
| Houle moyenne | Hs 1,5 m, 7 s, vent 8 m/s                  | 150 m         | ±0,77 m/s     | 220 s  | 2 min 03   | 5°            |
| Forte houle   | Hs 3 m, 7 s, vent 6 m/s                    | 100 m         | ±1,6 m/s      | 204 s  | 1 min 56   | 10°           |
| Vent fort     | Hs 2,5 m, 8 s, vent 18 m/s, rafales fortes | 300 m         | ±0,97 m/s     | 222 s  | 2 min 07   | 17°           |

- **Houle moyenne** : crochet au pont à 1,0 m/s (le pont montait à 0,76 m/s),
  sauveteur au pont à 0,3 m/s, brancard hissé sans toucher le bastingage ;
  aucun arrêt, un à-coup.
- **Forte houle, le pont qui monte sous le crochet** : à 101,5 s, le treuil
  ralentit à 0,3 m/s à l'approche du pont, et le pont monte à 0,93 m/s. Le
  contact se fait à 1,48 m/s, signalé « Crochet contre le pont : 1,5 m/s
  (choc) », avec la décharge. Le sauveteur touche ensuite à 1,2 m/s (pont
  montant à 0,76 m/s), le brancard frôle le bastingage à 0,6 m/s en quittant
  le pont. Aucun arrêt, deux à-coups.
- **Vent fort** : un « Stop treuil » pendant la descente du sauveteur, deux
  alertes d'angle du câble (1,2 s en tout), le sauveteur pose contre le
  bastingage à 0,9 m/s ; crochet au pont à 1,1 m/s. Aucun à-coup.
- Aucune erreur console sur les trois vols. La vue treuilliste montre le
  câble, le crochet, le sauveteur et le brancard pendant les descentes et le
  hissage.

Ce passage a trouvé trois défauts, corrigés avant ces mesures :

- un brancard passé hors du bord était remis d'un coup sur le bastingage
  (choc fictif à 3,9 m/s) ;
- le premier correctif laissait le sauveteur traverser le bastingage depuis le
  pont ;
- la vraie cause : sur le pont, le frottement était une traînée, et la charge
  dérivait lentement sous le vent et le souffle jusqu'au bastingage.

### Téléphone, au tactile

Vrais touchers à plusieurs doigts, réglages par défaut (houle moyenne, CTV à
500 m) : 583 gestes sur le manche, 233 sur le levier de collectif (dont un
double appui), 82 sur les pédales. Le treuilliste enchaîne toute la
procédure ; « Brancard à bord » à 4 min 08, treuillage 2 min 17, angle
maximal 13°, aucun arrêt, aucune erreur console. La vue treuilliste au
téléphone montre le brancard hissé, câble et sauveteur compris, avec les
commandes tactiles en place.

### Parcours dans l'app scellée (PC)

Connexion par mot de passe, bouton « Hélico » de la barre, réglages (100 et
150 m proposés, avec la note sur la houle), décollage, commandes clavier et
caméras, bilan, fermeture sans reste. Puis module Cordes : l'exemple de
secours du lot 14 est rejoué sur ses 19 étapes, et le bouton « Piloter
l'hélicoptère → » ouvre le vol. Aucune erreur console.

### Perfs

Banc logiciel : les millisecondes ne valent que pour comparer entre elles. Le
moteur ne change pas dans ce lot. Mesure dans le moteur, avec le module de ce
lot ouvert, CTV en dérive à 150 m, houle moyenne. Appels de dessin et
triangles au plus haut sur quatre images, temps moyen sur 40 images, un seul
passage.

| Écran     | Mesure                            | Appels | Triangles | ms / image |
| --------- | --------------------------------- | ------ | --------- | ---------- |
| PC        | scène de base                     | 172    | 1 514 508 | 873        |
| PC        | module ouvert, réglages           | 168    | 1 510 764 | 853        |
| PC        | module ouvert, stationnaire       | 138    | 434 252   | 566        |
| PC        | treuillage, sauveteur en descente | 142    | 442 436   | 593        |
| PC        | treuillage, brancard en montée    | 70     | 348 966   | 759        |
| Téléphone | scène de base                     | 172    | 1 516 428 | 336        |
| Téléphone | module ouvert, réglages           | 174    | 1 518 300 | 350        |
| Téléphone | module ouvert, stationnaire       | 126    | 410 724   | 160        |
| Téléphone | treuillage, sauveteur en descente | 130    | 419 132   | 164        |
| Téléphone | treuillage, brancard en montée    | 132    | 421 088   | 164        |

- Le câble, le crochet, le sauveteur et le brancard coûtent 4 à 6 appels de
  dessin et environ 8 000 à 10 000 triangles. Au téléphone, cela fait 4 ms de
  plus, dans le bruit.
- Le treuillage reste moins cher que la scène de base.
- Sur PC, la mesure de la montée tombe sur un cadrage où la coque du CTV
  remplit un tiers de l'écran : moins d'appels, mais plus de pixels à
  peindre, ce qui pèse probablement en rendu logiciel. Au téléphone, le même
  moment ne coûte rien de plus que le stationnaire.
- Les chiffres de la scène de base diffèrent de ceux de la 18a parce que les
  réglages du banc diffèrent (houle, taille d'écran). Le moteur est inchangé.

## Limites connues

- La houle de la scène s'éteint à 300–400 m de l'éolienne : au-delà, le pont
  ne bouge plus et le treuillage se fait sur un pont immobile. Pour un pont
  qui bouge, CTV à 100–200 m, en dérive.
- En dérive, le CTV avance vers l'éolienne : par vent fort, partir de 300 m,
  sinon l'hélicoptère finit trop près de la fondation pendant le treuillage.
- Le choc d'une charge contre la coque, sur le côté, n'est pas modélisé : une
  charge passée hors du bord pend le long de la coque sans la toucher.
- L'élingage du brancard est une attente de 25 s, sans geste détaillé du
  sauveteur ; la décharge est une étincelle et 2 s de câble mou.
- Les angles limites du câble (15° et 25°), le seuil de choc (1 m/s) et
  l'adhérence sur le pont (0,5 g) sont à confirmer ; le treuilliste ne fait
  que des gestes simples (arrêt, reprise, remontée), pas de guidage fin de la
  charge à la main.
- Le comportement du câble et du treuilliste est à juger par Quentin.
