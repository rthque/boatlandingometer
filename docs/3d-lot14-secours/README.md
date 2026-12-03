# Lot 14 : secours depuis chaque étape, jusqu'à l'hélitreuillage

Demandes de Quentin du 02/12. La frise des Cordes gagne une deuxième dimension :
sous chaque étape d'une intervention, une branche de secours. Celle-ci enchaîne
sur le secours ART vers le CTV, puis sur l'hélitreuillage depuis le CTV.
Livré sur `/3D/test/` seulement.

## Branches de secours

- **Tirer la boule vers le bas** sous une étape (plus de 28 px) ouvre la branche
  de secours de cette étape. Le bouton ✚ de la frise et Alt+↓ au clavier font de
  même.
  - La branche part **exactement de l'état de l'étape** : techniciens, cordes,
    ancrages, matériel. C'en est une copie.
  - Elle s'affiche sur une deuxième ligne sous l'étape d'origine, reliée par un
    pointillé ; le libellé indique « Secours k/N · étape i ».
- **Remonter la boule** revient à l'intervention, sur l'étape d'origine. Le
  bouton ↥, Alt+↑ ou un appui sur la ligne principale font de même.
- Plusieurs étapes peuvent avoir chacune leur branche. Elles sont listées dans
  l'onglet Placer, d'où on rouvre chacune.
- Dans la branche, tout le module Cordes sert comme sur la ligne principale :
  - ajouter, supprimer et rédiger des étapes ;
  - ActSafe sur la corde de sécurité (lot 13), mouflages, brancard,
    accompagnateur, déviations ;
  - alertes et Calculs.
- **Enregistrement** : les branches font partie du scénario. Elles sont
  chiffrées avec lui sur l'appareil et dans un fichier exporté. Un scénario
  enregistré avant ce lot, sans branche, s'ouvre tel quel.

## Continuité : MEP → ART → hélitreuillage

- **Victime dans le brancard sur la MEP** : la branche propose d'enchaîner sur le
  secours ART vers le CTV, par la méthode du lot 5. Quatre étapes s'ajoutent :
  1. Le brancard est amené sous la pivot bar **jaune**. Le MILAN est au pied de
     la grue (position à confirmer), sa corde renvoyée par l'œil de la pivot
     bar. La tag line orange est tenue sur la MEP, la bleue est lancée au CTV.
  2. Le volant du MILAN HUB (à confirmer) hisse le brancard au-dessus du
     garde-corps, et la grue tourne vers le CTV.
  3. Descente passive au-dessus du pont du CTV, sans accompagnateur ; l'orange
     est lâchée.
  4. Le brancard est posé sur le pont, et la corde du MILAN décrochée.
  Les ancrages de la branche restent en place. Le CTV est affiché
  automatiquement.
- **Brancard posé sur le pont du CTV** : la branche propose l'hélitreuillage.

## Hélitreuillage depuis le CTV (procédure générique, à valider par Quentin)

Dix étapes, chacune avec son texte, son cadrage (pris automatiquement à
l'arrivée sur l'étape) et son animation (lecture de la frise) :

1. Le CTV largue la fondation et recule ; le centre de secours a engagé
   l'hélicoptère.
2. Il s'écarte à **500 m de la fondation, distance proposée « à confirmer »**,
   et vient cap face au vent.
3. Il fait route face au vent à **vitesse constante, 5 nœuds proposés « à
   confirmer »**. L'hélicoptère arrive par l'arrière et se présente au-dessus
   du pont avant, côté treuil au-dessus du brancard.
4. Stationnaire : la **hi-line est descendue en premier**, avec son sac lesté.
5. Un matelot prend la hi-line et la garde **en main, jamais frappée sur le
   navire**.
6. **Décharge électrostatique** : le crochet touche le pont avant tout contact.
7. Le **treuilliste descend** au câble, guidé par la hi-line.
8. Il élingue le brancard (élingue quatre brins).
9. **Hissage** de la victime dans le brancard, à l'horizontale, avec le
   treuilliste ; le matelot freine la hi-line.
10. Brancard à bord ; la hi-line est lâchée et l'hélicoptère s'écarte.

Points qui comptent :

- **Le vent est celui de la scène** (réglages météo). Sans vent connu, le cap
  est pris pour un vent de 240° par défaut, signalé comme tel dans Calculs.
- **La route ne ramène jamais le CTV vers la fondation**, quel que soit le vent :
  - il recule d'abord de 150 m dans l'axe ;
  - il gagne ensuite le côté au vent de la fondation, ou le travers quand le
    vent vient de derrière elle ;
  - puis il remonte au vent.
- **Le CTV flotte sur la mer de la scène** à sa position écartée, avec les mêmes
  mouvements que le reste de la scène, d'après la météo.
- **Le souffle du rotor** ride la mer sous l'hélicoptère, avec des embruns
  (absents du mode allégé). Il s'estompe avec la hauteur.
- **Calculs** affiche la distance actuelle à la fondation et la distance
  proposée, la route et la vitesse proposées, le vent utilisé, la hauteur du
  treuil, le câble déroulé et l'état de la hi-line.
- **Rôles anonymes** : sauveteurs T1 à T3, matelots, treuilliste, centre de
  secours. Aucun nom propre.

### L'hélicoptère

Un Dauphin générique, d'après les deux photos fournies par Quentin. Les photos
ne sont pas dans le dépôt.

- Livrée gris anthracite uniforme.
- Rotor quatre pales, qui tourne, et fenestron, dont le ventilateur tourne.
- Train tricycle sorti pour le treuillage.
- Grande porte coulissante droite ouverte, le treuil et son bras au-dessus.
- Antennes.
- **Sans cocarde, sans inscription, sans numéro** (« sans logo officiel »). Un
  test vérifie que ses couleurs se limitent à sa palette de gris, de vitrage et
  de métal.

Il est construit dans un **module à part, chargé à la demande** : il n'est
déchiffré qu'au premier enchaînement vers l'hélitreuillage. Ouvrir le module
Cordes ne le charge pas.

## Architecture

- Une branche est une liste d'étapes portée par l'étape d'origine.
  - Validation : au plus 200 étapes, aucune branche dans une branche.
  - Les états du CTV et de l'hélicoptère sont validés champ par champ.
- Le module hélicoptère est scellé à part, comme les autres modules à la
  demande.
- Le module Cordes ne fait aucun import : c'est l'hôte qui exécute le module
  hélicoptère, dans la page pour générer les étapes et dans la scène pour le
  dessin.
- L'hôte de la scène gagne quatre fonctions, utilisées seulement par
  l'hélitreuillage :
  - le vent de la scène ;
  - le déplacement du CTV hors de son poste ;
  - le suivi de la caméra quand le CTV fait route ;
  - le chargement du module.
  Fermer le module remet le CTV à son poste.

## Corrections faites en cours de route

- **Recadrage** : déplacer le CTV relançait le cadrage par défaut de la vue, ce
  qui annulait tout cadrage du module. Le déplacement ne recadre plus. Le
  cadrage de chaque étape d'hélitreuillage est pris une fois le CTV arrivé à sa
  nouvelle place, et le sujet est remonté au-dessus de la frise.
- **Œil de la pivot bar** : le renvoi de la corde du MILAN par l'œil de la grue
  était traité comme une déviation de cordiste. Il déclenchait à tort l'alerte
  d'angle (107° de la verticale) et celle du pendule. Il en est exclu, et son
  étiquette devient « Renvoi pivot bar · angle · effort », sans couleur
  d'alerte. Les déviations des cordistes ne changent pas.
- **Exemple de secours** : T2 était longé par un seul grillon trop court, d'où
  quatre alertes propres à l'exemple (un seul ancrage, grillon court, chute sur
  grillon, maillon faible). Il travaille désormais debout derrière le
  garde-corps de la plateforme, sans grillon. Il pose aussi un protège-corde à
  chaque arête des deux cordes de T1 avant la remontée.
  - À l'étape 1, l'état de départ garde les alertes de l'étape d'origine de
    l'exemple v3 : arêtes et déviation simple. C'est voulu : la branche part de
    cet état exact.
  - Pendant la remontée, deux alertes restent, comme dans le secours de
    l'exemple v3 sur main : la marge de l'ancrage et la force de choc sous une
    charge de deux personnes.
- **Bulle de texte de l'étape** : elle était placée à une hauteur fixe. La ligne
  de branche, qui rehausse la frise, la faisait mordre sur les boutons. Elle
  se place maintenant juste au-dessus du haut réel de la frise, que celle-ci
  soit pliée ou dépliée, avec ou sans branche.

## Preuves

Suite privée : **285 tests sur 285**, dont les 8 du lot 14
(`tests/lot14.test.mjs`) :

- **Validation** :
  - un ancien scénario sans branche reste valide ;
  - des branches sous deux étapes sont valides ;
  - une branche commence par l'état exact de son étape ;
  - une branche imbriquée, une branche vide, un état d'hélicoptère ou de CTV
    malformé sont refusés.
- **Export puis import** d'un scénario avec branches, chiffré : identique
  (égalité profonde et même JSON), rien en clair.
- **ART** : 4 étapes, pivot bar jaune (œil de 1 t), MILAN au pied de la grue,
  tag line orange puis bleue, descente passive, pose sur le pont du CTV. Les
  ancrages de la branche restent. Aucune alerte de déviation ni de pendule.
- **Hélitreuillage** : 10 étapes valides. Ordre vérifié :
  - hi-line descendue, puis prise en main ;
  - décharge électrostatique ;
  - treuilliste descendu, puis brancard hissé.
  Autres contrôles :
  - aucun ancrage posé sur le CTV ;
  - les chiffres proposés sont marqués « à confirmer » ;
  - aucun nom propre dans les textes.
- **Route du CTV** : échantillonnée tous les 1/20 d'étape, pour 24 directions de
  vent. La distance à la fondation ne diminue jamais. Elle atteint 500 m, et le
  cap est face au vent.
- **Hélicoptère** :
  - longueur et diamètre du rotor conformes ;
  - couleurs limitées à sa palette ;
  - scène dans Node : le CTV est déplacé puis remis à son poste ;
  - au plus 14 maillages ;
  - embruns absents en mode allégé ;
  - tout est libéré à la fermeture.
- **Modules à la demande** : quatre modules scellés.

| Module | Taille | Plafond | Remarque |
|---|---|---|---|
| Hélicoptère | 37 Ko | 60 Ko | nouveau |
| Cordes | 254 Ko (228 Ko sur main) | 260 Ko | |
| ART | 109 Ko (105 Ko) | | embarque le modèle des Cordes |
| Levage | inchangé | | |

Le code principal du runtime gagne environ 0,5 Ko, pour les quatre fonctions de
l'hôte.

Socle à instant figé, main contre ce lot, sur PC (1024 × 640) et téléphone
(Pixel 7), avec un plancher de bruit (main contre main) de 0 :

- **0 pixel d'écart** module jamais ouvert ;
- **0 pixel** après ouverture puis fermeture du module Cordes ;
- HUD identique.

Ouvrir les Cordes ne déchiffre que le module Cordes, pas l'hélicoptère.

Budget, dans le moteur réel (banc local, rendu logiciel sans GPU, donc des
planchers) :

| | PC | Téléphone (allégé) |
|---|---|---|
| Module fermé, vue de la plateforme | 76 appels | 72 appels |
| Hélitreuillage, hissage | 140 appels, 0,49 M triangles | 136 appels, 0,44 M triangles |
| Dont la scène hélicoptère | 52 appels, 81 000 triangles | 48 appels, 38 000 triangles |

Parcours dans l'app scellée, sur PC (1280 × 800), téléphone (Pixel 7) et
téléphone en mode allégé. Aucune erreur console dans aucun des trois.

- **Ancien scénario** : l'exemple v3 enregistré et exporté depuis le build de
  main se rouvre à l'identique, depuis l'appareil comme depuis le fichier.
- **Boule tirée vers le bas** :
  - à l'étape 2, la branche « Secours 1/1 · étape 2 » s'ouvre ; on y ajoute une
    étape (« Secours 2/2 ») ;
  - remonter la boule ramène à l'étape 2 sur 7 ;
  - même chose à l'étape 4 ;
  - l'onglet Placer liste « Étape 2 · 2 étape(s) » et « Étape 4 · 1 étape(s) ».
- **Exemple de secours** : 19 étapes. On y passe des cordes au brancard sur la
  MEP, puis à l'ART (pivot bar jaune, au-dessus du CTV, pose sur le pont), puis
  à l'hélitreuillage (CTV écarté, approche, hi-line, décharge, treuilliste,
  hissage, départ).
  - Calculs affiche les chiffres du treuillage avec leurs mentions « à
    confirmer ».
  - De l'étape 4 à la fin, plus aucune alerte rouge. Seul un avertissement
    reste aux étapes 7 et 8 : descente au MILAN sur une seule corde, à
    confirmer par le plan de sauvetage.
- **Export puis import** du scénario avec branches : mêmes textes d'étape, même
  nombre d'étapes, même liste de branches.
- **Bulle de texte** : son bas est 6 px au-dessus du haut de la frise, sur PC
  comme sur téléphone frise dépliée.

Les captures ont été transmises à Quentin dans la conversation. Elles ne sont
pas dans le dépôt.

Site public : `npm run lint` donne 0 erreur (les 6 avertissements habituels),
`npm run build` passe, et `dist/3D` est identique à `public/3D`. Le coffre ne
change que pour son entrée `runtime`. L'archive `source-3d/` garde le même
coffre avec un IV neuf, et sa restauration redonne la source à l'identique.

