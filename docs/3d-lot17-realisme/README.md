# Lot 17 : réalisme des cordes et du levage

Demandes de Quentin du 03/12. Livré sur `/3D/test/` seulement.

## 1. Le Y suit la traction

Avant, le sommet du Y était placé sous le milieu des deux ancrages, du côté du
cordiste, et les deux branches prenaient toujours le même effort. Quand la
corde partait de côté, le sommet restait suspendu sous les ancrages, la corde
repartait à angle vif, et l'effort affiché était faux.

### Méthode

Les branches ont une longueur fixe. Le sommet est donc sur le cercle où se
coupent les deux sphères (centre l'ancrage, rayon la longueur de branche).

- **La traction** est la direction de la corde qui part du sommet vers le
  point suivant : une déviation, une arête si la corde porte dessus, sinon le
  harnais.
- **L'équilibre** : on place le sommet le plus loin possible dans le sens de
  la traction, puis on résout T1·u1 + T2·u2 = −F·d au sommet (u1 et u2 vers
  les ancrages, d vers le point suivant).
- **Itération** : la traction dépend du sommet, et l'arête trouvée par la
  scène dépend de la corde. Le calcul est donc refait jusqu'à ce que le sommet
  ne bouge plus (moins de 0,1 µm).
- **Traction trop de côté** : si l'une des deux tensions devient négative, sa
  branche se détend. Le sommet pend alors à une longueur de branche de l'autre
  ancrage, aligné avec la corde, et cette branche prend tout l'effort.

C'est toujours la branche **opposée** au cordiste qui reste chargée. La
branche du côté du cordiste devrait s'allonger pour le retenir, ce qui est
impossible.

### Ce qui change à l'écran

- Une branche molle est dessinée en courbe (flèche d'un câble lâche) et
  l'étiquette devient « Y · 1 brin · x kN ».
- Nouvelle alerte : « une seule branche du Y en charge ». Elle remplace le
  contrôle d'angle, qui ne veut plus rien dire avec une seule branche.
- Calculs : effort de chaque branche (« 0,62 / 0,41 kN »), ou « molle ».
- Les seuils de 90° et 120° ne changent pas.
- La chaîne d'efforts (maillon le plus faible) reçoit l'effort réel de
  chaque ancrage.
- Le sommet suit en continu pendant l'animation et en position intermédiaire
  de la frise : il est recalculé pour chaque position affichée.
- Même règle pour le Y d'une déviation double. Sa traction est la bissectrice
  des deux brins de corde qui passent dans l'anneau, et l'alerte dit « une
  seule sangle en charge ».

Le cas symétrique ne bouge pas : corde dans l'axe, les deux branches prennent
F / (2·cos(θ/2)) comme avant.

## 2. Corde en sac sous le technicien

### Sac

Par défaut, la corde qui reste sous le cordiste est rangée dans un sac
accroché sous lui. Le sac est dessiné sous le harnais, au bout d'une longe de
1 m, avec la corde enroulée dedans dans sa couleur. La hauteur du rouleau suit
la longueur qui reste.

| Sac             | Volume | Dimensions      | Capacité en 11 mm | Source              |
| --------------- | ------ | --------------- | ----------------- | ------------------- |
| Petzl BUCKET 30 | 30 L   | 42 cm × Ø 30 cm | 115 m             | fiche produit Petzl |
| Petzl BUCKET 45 | 45 L   | Ø 30 cm         | 190 m             | fiche produit Petzl |

Le 30 L sert jusqu'à 115 m de corde, le 45 L au-delà. Une corde de 200 m
dépasse un peu les 190 m annoncés en 11 mm : le rouleau est alors dessiné
plein.

- Longueur restant dans le sac = longueur de la corde − longueur jusqu'au
  harnais (le tracé réel, arêtes et brins du Y compris).
- Deux cordes, deux sacs côte à côte, avec une seule étiquette sous le
  cordiste (« sacs 46 · 47 m »).
- Au-dessus d'un plancher ou d'une poutre, le sac se pose dessus et sa longe
  se détend. Il ne traverse pas l'acier.
- Le sac n'apparaît que quand le cordiste est sur corde. Longé sur la
  plateforme, il n'en a pas.

### Longueur de corde

Chaque corde de technicien a maintenant un réglage de longueur : « auto », 50,
100 ou 200 m.

- **Auto** : la longueur du commerce juste au-dessus de la « longueur jusqu'en
  bas ». Pour une corde de 40 m jusqu'en bas, c'est 50 m.
- **Corde trop courte pour la descente** : alerte, avec la longueur jusqu'en
  bas.
- **Corde qui n'atteint même pas le harnais** : alerte.
- **« Corde jetée jusqu'en bas »**, par corde : rendu d'avant, corde déjà
  installée jusqu'au sol (cas de l'ART). Pas de sac.

La longueur jusqu'en bas reste dans Calculs. C'est la corde de l'ancrage au
dernier point qui la tient, puis à la verticale jusqu'au premier pont ou à la
mer, avec les boucles de fractionnement et les brins du Y.

## 3. Ancrages sur le toit de nacelle et la plateforme d'hélitreuillage

- **Pose au toucher** sur le toit de la nacelle et sur la plateforme
  d'hélitreuillage (plancher, garde-corps rouge, coin avant), outil
  « Ancrage », comme sur la structure. Le flanc du carter est refusé.
- **Œils** : le modèle n'en montre aucun à l'extérieur. Six points proposés
  sont donc affichés quand un outil est actif, et marqués « à confirmer » :
  quatre aux coins de la plateforme (P1 à P4) et deux sur le toit, devant
  elle (R1, R2). Un toucher près de l'un d'eux s'y aimante. Leur hauteur est
  celle du modèle à cet endroit.
- **Repère** : ces ancrages restent dans le repère de la nacelle et tournent
  avec son lacet.
- **Listes** : « A3 · plateforme d'hélitreuillage P1 (à confirmer) », « toit de
  nacelle » ou « plateforme d'hélitreuillage ».
- **Techniciens** posables debout sur le toit et sur la plateforme. Ils
  comptent comme hors de la nacelle.
- **Cordes** : le bord du plancher et le carter sont des arêtes, avec les
  règles du lot 13 (protège-corde ou déviation). La corde ne traverse pas la
  coque, et ses longueurs apparaissent dans Calculs.

**Accès au toit** : le modèle ne montre ni échelle, ni trappe de toit
ouvrante, ni ligne de vie. Le caisson sombre du coin de la plateforme a la
forme d'un logement de trappe, mais aucune ouverture n'y est dessinée. Rien
de tout cela n'a été inventé : on pose les ancrages et les techniciens
dehors, sans dire comment ils y sont arrivés.

## 4. Levage : la charge se balançait beaucoup trop

### Mesure et cause

Physique du module en Node, grue (rayon 8,08 m, corde 10 m) et ActSafe
(rayon 5,5 m, corde 6 m), deux sortes de charge, vent nul, 10 et 15 m/s.
Pour la grue : 10 s de rotation à plein levier, puis arrêt.

La cause est la grue, pas le vent.

- **La rotation démarrait et s'arrêtait d'un coup** : 6°/s² dès que le
  levier bougeait. C'est un échelon d'accélération, sans aucun temps de
  réponse.
- **Le pendule n'était presque pas amorti** : 0,015 /s. Un balancement
  lancé mettait plus de 13 oscillations à passer sous 1°.
- **Le vent** donnait déjà une inclinaison juste (1,9° à 10 m/s, 4,3° à
  15 m/s). Il ne change pas.

### Correction

| Paramètre                | Avant            | Après                             |
| ------------------------ | ---------------- | --------------------------------- |
| Rampe de rotation        | 6°/s², immédiate | 3°/s² (9°/s atteint en 3 s)       |
| Réponse du levier        | aucune           | 1 s (premier ordre)               |
| Amortissement du pendule | 0,015 /s         | 0,1 /s (≈ 5 % du critique à 10 m) |
| Traînée des sacs         | Cd 1,1           | inchangée                         |

Sources et statut :

- **Réponse du levier** : une pompe hydraulique à plateau met jusqu'à 2,5 s
  à répondre (Control Design, sur le temps de réponse des pompes à
  cylindrée variable). 1 s est dans cette plage. À confirmer pour cette
  grue.
- **Arrêt doux** : les commandes de grue arrondissent l'arrêt en réglant la
  décélération sur la période de balancement (brevet US 5 823 369). La rampe
  de 3°/s² et la réponse de 1 s vont dans ce sens. À confirmer.
- **Amortissement** : réglé pour la cible de Quentin, « le balancement
  s'éteint en quelques oscillations une fois la grue arrêtée ». Il représente
  le frottement de la corde, du réa et de la flèche. La traînée du vent
  reste calculée à part. À confirmer.

Les petites oscillations dues aux rafales et la rotation lente de la charge
sur elle-même (lot 10) sont gardées.

### Avant / après

Amplitude du balancement, en degrés. Mesurée après 10 s de rotation, puis
arrêt. Les colonnes donnent l'amplitude crête dans chaque fenêtre de temps
après l'arrêt.

| Cas                | Pendant la rotation | 0–10 s    | 30–60 s   | 60–90 s   | Oscillations jusqu'à < 1° |
| ------------------ | ------------------- | --------- | --------- | --------- | ------------------------- |
| Grue, sans vent    | 6,7 → 5,2           | 7,4 → 4,7 | 5,1 → 1,0 | 3,5 → 0,2 | 13,3 → 4,3                |
| Grue, 10 m/s       | 7,1 → 5,7           | 6,1 → 3,8 | 2,2 → 0,8 | 0,9 → 0,7 | 7,7 → 4,4                 |
| Grue, 15 m/s       | 7,8 → 7,3           | 5,8 → 3,0 | 2,0 → 1,7 | 1,6 → 1,5 | rafales : ± 1,5° gardés   |
| ActSafe, sans vent | 5,5 → 3,6           | 5,4 → 3,2 | 3,4 → 0,6 | 2,2 → 0,1 | 16,7 → 3,8                |
| ActSafe, 10 m/s    | 5,7 → 3,8           | 4,9 → 2,5 | 1,9 → 0,7 | 0,7 → 0,6 | 9,9 → 5,2                 |
| ActSafe, 15 m/s    | 6,4 → 5,6           | 5,1 → 2,6 | 1,7 → 1,5 | 1,3 → 1,4 | rafales : ± 1,5° gardés   |

Charge de 2 × 240 kg. La charge de 1 × 580 kg donne les mêmes chiffres à
0,3° près.

Inclinaison sous le vent, inchangée : 1,9° à 10 m/s et 4,3° à 15 m/s
(2 × 240 kg). À 15 m/s, les rafales entretiennent environ ± 1,5° autour,
c'est la cible « quelques degrés autour ». C'est pourquoi le balancement ne
passe jamais sous 1° avec ce vent.

Le levier relâché revient à zéro en environ 7 s, puis il est mis à zéro net.
Sans cela, la grue continuait de glisser d'un centième de degré par seconde.

## Correctifs trouvés en route

- **La coque de la nacelle a trois niveaux de détail.** Le tracé des cordes
  extérieures prenait celui qui était affiché à ce moment-là. Il dépendait
  donc de la distance de la caméra, et la corde pouvait traverser le niveau
  affiché ensuite. La collision prend maintenant les trois niveaux,
  c'est-à-dire l'enveloppe extérieure, affichée ou non. Cela ne concerne que
  les cordes qui partent d'un ancrage extérieur.
- **À l'arrêt sur une étape**, l'état affiché porte déjà la pose de l'étape
  suivante, avec un mélange nul. Le test « sur corde » la prenait en compte :
  un cordiste encore longé sur la plateforme recevait le bout de corde sous
  le harnais, et il aurait reçu un sac. Le test tient compte du mélange.
- **Test de la déviation double** (lot 13) : il supposait un partage égal
  entre les deux sangles. Il vérifie maintenant l'équilibre des forces.
- **Test du portillon** (lot 10) : avec la réponse du levier, la grue va un
  peu plus loin après le relâchement. Le test relâche donc plus tôt, d'après
  la cinématique réelle du levier.

## Plafond du module Cordes

Le module passe de 259 787 à 275 187 octets. Le plafond est monté de 260 000
à 300 000 octets, comme celui de l'ART, ce que Quentin avait autorisé.

Avant de le monter, on a cherché à gagner de la place. Le module est déjà
minifié, et le seul code inutilisé trouvé pèse quelques dizaines d'octets. Les
15 Ko de plus viennent du sac (dessin, réglage de longueur, alertes), des
ancrages extérieurs (points proposés, collision avec la coque, listes) et de
l'équilibre du Y, avec leurs textes en français et en anglais.

Les autres plafonds ne bougent pas : Levage 92 681 octets, ART 111 048,
hélitreuillage 37 354.

## Preuves

Banc local en rendu logiciel, sans GPU, horloge figée. Les captures sont
transmises dans la conversation de la tâche, pas dans le dépôt.

### Tests et build

- Tests de la source privée : 311/311, dont 14 pour ce lot.
  - Y : traction dans l'axe, traction de côté (équilibre vectoriel à 10⁻⁶),
    branche molle et alerte, continuité du sommet le long d'une traction
    qui tourne et entre deux étapes de la frise, arête trouvée par la scène,
    déviation double.
  - Sac : longueur du commerce, longueur restant dans le sac, corde trop
    courte, corde qui n'atteint pas le harnais, longueur jusqu'en bas, taille
    et place des sacs.
  - Nacelle : toit, plateforme et flanc ; drapeaux « dedans / dehors » ;
    repère de la nacelle ; corde sans passage par la trappe.
  - Levage : rampe sans échelon, balancement éteint en moins de 6 oscillations
    sans vent, inclinaison et oscillation autour à 15 m/s, rotation lente
    gardée.
  - Anciens projets : un projet sans les nouveaux champs reste valide ; les
    nouveaux champs mal formés sont refusés.
- `npm run lint` : 0 erreur. `npm run build` OK, `dist/3D` identique à
  `public/3D`.
- Coffre : seule l'entrée `runtime` change. Archive `source-3d` : même coffre,
  seuls l'IV et la taille changent.
- Aucun fichier en clair, mot de passe absent du dépôt.

### Scène de base

Rendu à instant figé, interface masquée, `main` contre ce lot, PC et
téléphone. Le plancher `main` contre `main` vaut 0 pixel.

| Écran     | Module jamais ouvert | Module ouvert puis fermé | Interface |
| --------- | -------------------- | ------------------------ | --------- |
| PC        | 0 pixel              | 0 pixel                  | 0 pixel   |
| Téléphone | 0 pixel              | 0 pixel                  | 0 pixel   |

### Y : le cas de la capture, avant / après

Moteur réel. Deux ancrages posés sur une paroi verticale du modèle, à 1,2 m
l'un de l'autre, Y à branches de 1 m, cordiste 5 m plus bas et 4 m sur le
côté. Même scénario ouvert avec le module de `main` puis avec celui de ce lot.

- `main` : le sommet pend au milieu, sous les ancrages ; « Y 74° · 0,61 kN »
  par brin ; la corde repart à angle vif vers le cordiste.
- Ce lot : le sommet est sur la ligne entre l'ancrage opposé et le cordiste.
  La branche du côté du cordiste est molle (dessinée en courbe), d'où
  « Y · 1 brin · 0,98 kN » et l'alerte « une seule branche du Y en charge ».
  Avec des branches à 37° de la verticale, une traction à 39° sort de leur
  cône : c'est le résultat attendu.

Sur l'exemple de descente, cordiste déplacé de 4 m sur le côté : la corde de
travail passe sur le bord de la plateforme. La traction vers cette arête
détend une branche, 0,57 kN par brin devient 0,98 kN sur un seul.

### Descente avec le sac

Exemple de descente, étape par étape : aucun sac tant que T1 est longé sur la
plateforme (étapes 1 et 2), puis « sacs 46 · 47 m » au passage du bord et
« sacs 43 · 45 m » en bas, où les deux sacs se posent sur la poutre. Calculs :
« 50 m · auto · sac BUCKET 30 43,2 m » pour la corde de travail.

### Plateforme d'hélitreuillage

- **Pose au toucher**, outil Ancrage puis outil Technicien, dans le moteur
  réel, éolienne affichée :
  - un toucher près de P1 crée « A1 · plateforme d'hélitreuillage P1 (à
    confirmer) » ;
  - un toucher près de R1 crée « A2 · toit de nacelle R1 (à confirmer) » ;
  - un toucher au milieu du plancher pose T1 debout.
- **Cordes** : ancrages en P4 et P2, T1 sur cordes le long du carter. Chaque
  corde passe sur le bord du plancher, avec un renvoi de 46° (travail) et de
  56° (secours) et l'alerte protège-corde. On a vérifié par lancer de rayon
  que chaque segment est libre contre les trois niveaux de détail de la
  coque. La longueur jusqu'en bas apparaît dans Calculs. Avec des cordes de
  200 m, il reste 194 et 193 m dans les sacs.

### Levage

Tableau avant/après plus haut. Dans l'app scellée, le Levage s'ouvre et se
ferme sans erreur.

### Coût

Moteur réel, module ouvert, exemple de descente à l'étape 4 (sacs dessinés),
réglage PC complet, deux passes par version.

| Mesure                         | `main`    | Ce lot    |
| ------------------------------ | --------- | --------- |
| Appels de dessin               | 90        | 94        |
| Triangles                      | 1 587 418 | 1 601 282 |
| ms par image, étape 4          | 820 · 811 | 856 · 891 |
| ms par image, frise en lecture | 936 · 966 | 891 · 920 |

Le rendu logiciel de ce banc met près d'une seconde par image. Les écarts de
temps changent de signe d'un cas à l'autre et restent dans son bruit. Le seul
coût certain est celui des deux sacs : 4 appels de dessin et 0,9 % de
triangles.

### Anciens projets et exports

App scellée, PC. L'exemple v3 est enregistré sur l'appareil puis exporté par
`main`. Ce lot rouvre l'enregistrement (liste identique) et le fichier, puis
parcourt les sept étapes : Y, sacs, arêtes et déviations se lisent, sans
erreur console. L'évacuation depuis la plateforme du boat landing s'ouvre
aussi (6 étapes).
