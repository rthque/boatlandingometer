# Lot 13 : cordes v3

Demandes de Quentin du 02/12 pour le mode Cordes, d'après le référentiel IRATA :
une corde ne traverse plus l'acier, un technicien peut avoir jusqu'à 4 cordes,
les déviations se posent sur une corde, simples ou doubles, et l'ActSafe
remonte un technicien lors d'un secours. Tout est sur `/3D/test/`, dans le
module Cordes, chargé à la demande.

## Ce qui change

### Arêtes : une corde ne traverse jamais la structure

- Chaque corde est tracée contre la géométrie : la structure, la tour, et le
  plancher et la trappe de la nacelle quand ils sont affichés.
- Là où le segment droit entrerait dans l'acier, la corde passe sur l'arête de
  contact et repart de là.
- Une corde tendue prend le chemin le plus court. Le point de contact est donc
  celui qui rend le détour le plus court parmi ceux d'où les deux moitiés sont
  libres. Il est cherché autour du tronçon bloqué, dans toutes les directions,
  puis affiné. Sur chaque moitié, la recherche recommence, jusqu'à trois
  arêtes de suite.
- Longueurs, angles et efforts suivent ce tracé.
- Les maillages de la structure sont testés sur leurs deux faces, avec les
  arbres de volumes englobants déjà construits par l'hôte.
- Ne sont jamais testés :
  - la grue dessinée par le module, car une corde pend de sa pivot bar ;
  - le capot de la nacelle, dont le modèle n'a pas le trou de la trappe ;
  - le CTV, qui bouge.
- Un tracé déjà calculé n'est pas recalculé.
- Entre deux étapes, le calcul a un budget de temps par image. Une fois la
  barre de temps immobile, la recherche complète se refait.
- Chaque arête touchée affiche l'alerte « Corde sur arête : protection de
  corde », avec l'angle de renvoi de la corde.
- Un point rouge marque l'arête dans la scène, et une étiquette donne l'angle.
- Dans Matériel, chaque arête a son bouton « ＋ protège-corde ». Le protège-corde
  est un manchon rose visible sur la corde, et l'alerte tombe.
- Calculs donne l'effort sur l'arête : 2·T·sin(δ/2).

### Jusqu'à 4 cordes par technicien

- Un jeu de 2 cordes à l'aplomb (travail et secours), et un jeu latéral de 2
  cordes pour se déplacer de côté, chacun sur ses propres ancrages.
- Dans Matériel : « ＋ Jeu latéral » prend les deux ancrages les plus proches que
  le premier jeu n'utilise pas.
- Le technicien est pendu aux deux jeux. Il se place au point le plus bas que
  les deux longueurs permettent : le bas du cercle où les deux sphères se
  rejoignent, ou l'aplomb d'un seul point si l'autre jeu est mou.
- On règle les deux longueurs, et la position en découle.
- Efforts par jeu, en statique, pour un technicien de 100 kg :
  TA·uA + TB·uB = poids. Un jeu qui pousserait est mou.
- L'angle entre les deux jeux donne un avertissement à partir de 90° et une
  alerte à partir de 120°, comme pour un Y.
- Les alertes « une seule corde » et « un seul point d'ancrage »
  s'appliquent à chaque jeu dès qu'il y en a deux.
- La chaîne d'assurage compte les quatre cordes, chacune sous l'effort de son
  jeu.

### Déviations posées sur une corde

- Outil « Déviation » dans Placer :
  1. toucher une corde, à n'importe quel point de son tracé ;
  2. toucher la structure pour l'ancrage, ou deux fois pour une double.
- La déviation s'insère dans la corde à cet endroit. Par défaut, elle va aussi
  sur l'autre corde du jeu ; une case la limite à la seule corde touchée.
- Dans Matériel, toute déviation peut aussi devenir double (« double avec »).
- Déviation simple (un ancrage, petit angle, pour le confort au travail) :
  - angle de la corde au-dessus d'elle par rapport à la verticale ;
  - avertissement au-delà de 15° (Quentin) ;
  - alerte au-delà de 20° ou d'un écart horizontal de 1,5 m (guide IRATA :
    angle vertical au plus 20°, écart sous 1,5 m, une déviation de 1 m d'écart
    pas à moins de 3 m sous l'ancrage), avec la suggestion « double déviation
    ou réancrage ».
- Effort sur l'ancrage : 2·T·sin(δ/2), δ étant l'angle de déviation.
- Pendule si une simple rompt :
  - le technicien tombe jusqu'à ce que la corde soit tendue, puis balance sous
    le point haut ;
  - affichés : amplitude (écart horizontal a), chute, hauteur balancée
    L·(1 − cos θ0) avec sin θ0 = a/L, et vitesse en bas √(2·g·(chute +
    balancement)) ;
  - l'arc est dessiné en fin trait ;
  - alerte « pendule dangereux » si l'arc heurte la structure ou un obstacle
    (testé par la scène, l'arc passe alors au rouge), quelle que soit son
    amplitude, qui reste affichée (Quentin, 03/12 : plus de seuil d'amplitude).
- Double déviation : reprise sur deux ancrages par deux sangles de 0,6 m
  (confirmé par Quentin le 03/12), la
  corde passant par leur point de réunion, pour que la rupture d'un élément
  soit couverte.
  - Effort 2·T·sin(δ/2), soit F / (2·cos(θ/2)) sur chaque ancrage.
  - Pas de pendule, pas d'alerte d'angle.

### ActSafe sur la corde de secours

- Dans Matériel, une corde de secours (ou d'assurance) peut porter « En tête :
  ActSafe ACX · remontée ». L'appareil est dessiné à l'ancrage haut, la corde
  passe dedans.
- Valeurs du lot 10 : 200 kg ou 2 personnes, de 0 à 24 m/min (réglage),
  alerte au-delà de 200 kg.
- La charge est la victime, plus un sauveteur si l'étape est marquée « secours
  à 2 personnes ».
- Remontée jusqu'à 1 m sous l'appareil : durée = hauteur ÷ vitesse, dans
  Calculs et sur l'étiquette.
- « ＋ Étapes type : remontée à l'ActSafe » ajoute deux étapes à la timeline :
  l'installation, puis la remontée.

### Exemple « cordes v3 »

Bouton dans Placer. Il est construit à partir de points que la scène relève
sur le modèle, sur la plateforme du boat landing :
1. corde de travail amarrée au pont, qui passe sur l'arête du bord ;
2. la même avec son protège-corde ;
3. technicien sur 4 cordes ;
4. déviation simple sur la seule corde de travail ;
5. double déviation sur les deux cordes ;
6. ActSafe installé ;
7. remontée.

## Compatibilité

- Tous les nouveaux champs sont facultatifs : les scénarios déjà enregistrés se
  lisent sans erreur, et les nouveaux réglages y prennent leur valeur par
  défaut.
- Un scénario ancien peut afficher de nouvelles alertes « corde sur arête » :
  c'est le but, ses cordes passaient dans l'acier.

## Calculs à la main

Charge de calcul : 100 kg × 9,81 = 0,981 kN.

- **4 cordes, deux jeux symétriques**, chaque jeu prend W / (2·cos(θ/2)) :
  - à 90° : 0,981 / (2 × 0,7071) = **0,694 kN** par jeu ;
  - à 120° : 0,981 / (2 × 0,5) = **0,981 kN** par jeu (chaque jeu porte tout le
    poids ; c'est le seuil d'alerte).
- **Déviation** : 2·T·sin(δ/2) avec T = 0,981 kN :
  - à 15° : 2 × 0,981 × 0,1305 = **0,256 kN** ;
  - à 30° : 2 × 0,981 × 0,2588 = **0,508 kN**.
- **Pendule d'une déviation simple** : point haut à 10 m, déviation 1 m de côté
  et 3 m plus bas, technicien 5 m sous la déviation.
  - Angle de la verticale : atan(1/3) = **18,4°**, donc avertissement (au-delà
    de 15°, en deçà de 20°).
  - L = √(1² + 3²) + 5 = 8,162 m et a = 1 m.
  - Corde tendue à 10 − √(8,162² − 1) = 1,899 m, d'où une chute de
    **0,10 m**.
  - θ0 = asin(1 / 8,162) = 7,0°, d'où un balancement de 8,162 × (1 − cos 7,0°)
    = **0,06 m**.
  - Vitesse en bas : √(2 × 9,81 × 0,162) = **1,78 m/s**.
  - Amplitude 1 m, sous les 1,5 m du seuil.
  - Avec 2 m d'écart à 3 m sous l'ancrage, on passe à 33,7° : alerte « double
    déviation ou réancrage », et pendule de 2 m.
- **Remontée à l'ActSafe** : 17 m (de 2 m à 1 m sous un appareil à 20 m) à
  24 m/min, soit 17 / 0,4 = **42,5 s** (85 s à 12 m/min).
  - Deux personnes de 100 kg font 200 kg : pas d'alerte.
  - Deux personnes de 110 kg font 220 kg : alerte.

Chacun de ces cas est un test de la suite privée (`tests/lot13.test.mjs`).

## Preuves

Banc local en rendu logiciel (sans GPU), sur le build scellé de `/3D/test/`
et dans le vrai moteur.

- **Aucune corde ne traverse l'acier, sur 20 tracés tirés au hasard** sur le
  vrai modèle. Chaque tracé part d'un ancrage sur l'acier et va vers un harnais
  en l'air, et sa ligne droite traverse la structure.
  - 20 tracés sur 20 sont libres : 0 bloqué, 0 segment dans l'acier.
  - La vérification est indépendante de la recherche : elle utilise le
    raycaster de three.js de l'hôte, dans les deux sens, sur chaque segment.
  - Arêtes par tracé : 1 pour 17 tracés, 2 pour 1, 4 pour 2.
  - Recherche complète : de 40 à 262 ms par tracé.
  - Le même contrôle, contre des boîtes et par échantillonnage tous les 2 mm,
    est dans la suite privée (20 tracés).
- **Exemple « cordes v3 »**, 7 étapes, identiques sur PC, sur téléphone et en
  mode allégé (`?safe=1`), sans erreur console :
  1. arête de la corde de travail à 23° et de la corde de secours à 67°,
     deux alertes ;
  2. protège-cordes posés : aucune alerte, angles toujours affichés ;
  3. 4 cordes : jeux à 0,94 et 0,08 kN, angle de 63° entre eux ;
  4. déviation simple à 12° de la verticale, 0,13 kN, avec l'alerte « pendule
     dangereux en cas de rupture, il heurte la structure : double déviation
     ou réancrage » ;
  5. double déviation : 0,27 et 0,37 kN, plus d'alerte de pendule ;
  6. et 7. ActSafe à 200 kg, 2 personnes, remontée en 9 s sur 3,7 m.
- **Outil de déviation au toucher** (moteur) : un toucher sur la corde de
  secours, puis sur la structure. La déviation est posée sur les deux cordes du
  jeu, et ses angles et efforts s'affichent.
- **Anciens scénarios** : les exemples déjà enregistrés (descente au boat
  landing, évacuation par la grue, évacuation par la trappe) se rouvrent et se
  rejouent sans erreur.
- **Socle identique au pixel**, module fermé, à instant figé, scène seule et
  HUD, main contre ce lot :
  - 0 pixel d'écart sur PC et sur téléphone, que le module n'ait jamais été
    ouvert ou qu'il ait été ouvert puis fermé ;
  - plancher de bruit (main contre main) : 0 ;
  - code principal du runtime identique octet pour octet à celui de main
    (`compare-runtime`) : seuls les modules Cordes et ART changent (ART
    embarque les réglages par défaut des Cordes) ;
  - coffre inchangé hors entrée `runtime`.
- **Budget**, à caméra fixe sur la plateforme du boat landing :
  - module fermé, puis ouvert sur l'exemple de descente : mêmes appels de dessin
    et mêmes triangles qu'avec le module de main, sur PC (68 puis 72 appels) comme
    sur téléphone (66 puis 70) ;
  - exemple v3, 4 cordes ou double déviation : 74 appels sur PC, 72 sur
    téléphone, soit 2 de plus (le technicien suspendu) ;
  - arêtes, protège-cordes, ActSafe et arcs de pendule sont fusionnés dans le
    maillage unique du matériel : ils n'ajoutent aucun appel de dessin ;
  - temps par image dans le bruit du rendu logiciel.
- **Taille du module Cordes** : 228 626 octets scellés (181 546 avant). Le
  plafond du test passe de 200 000 à 260 000 octets. La raison : la recherche
  des arêtes, les deux jeux, les déviations, l'ActSafe, l'exemple v3 et leurs
  textes en deux langues. Le module ne se charge qu'à l'ouverture des Cordes ; le
  runtime chargé à la connexion ne change pas.
- Suite privée : 272 tests sur 272, dont les 11 du lot 13. Lint public : 0
  erreur. Lint privé : les 23 erreurs déjà présentes, aucune nouvelle.
  `npm run build` OK, `dist/3D` identique à `public/3D`. Archive `source-3d/`
  rafraîchie (même coffre, IV neuf) et vérifiée par restauration.

## Questions pour Quentin

- Pendule dangereux et sangles d'une double déviation : réponses de Quentin du
  03/12. L'alerte ne dépend plus que du contact de l'arc, et les sangles de
  0,6 m sont confirmées (retouches livrées avec le correctif Levage,
  `docs/3d-fix-levage-vide/`).
- **Arêtes** : la corde est tendue en ligne droite d'un point d'appui à
  l'autre. Une corde posée à plat sur un pont est tracée 10 cm au-dessus,
  depuis l'œil de son ancrage.
- **Position avec deux jeux** : les longueurs sont prises en ligne droite depuis
  le dernier point fixe de chaque jeu, sans tenir compte des arêtes en chemin.
