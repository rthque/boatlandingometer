# Lot 16 : caméra, frise et interface

Demandes de Quentin du 03/12, regroupées parce qu'elles touchent la caméra, la
frise et l'interface. Livré sur `/3D/test/` seulement.

## 1. Barre de vues supprimée

La barre « FOU · BL · ⚓ Tether · IRL », en haut au centre, est retirée sur PC
et sur téléphone. L'en-tête ne garde que la date.

- Sur PC, la date reste à sa place, à droite.
- Sur téléphone, l'en-tête n'a plus qu'une ligne.
- Sur téléphone tourné, l'en-tête se réduit à la colonne de la date, qui garde
  sa largeur.

Ce qui en dépendait, et ce qui est gardé :

- **La vue courante reste dans l'état de l'app**, FOU par défaut.
  - Le bouton « Recentrer » ramène toujours à son cadrage.
  - Les cadrages FOU, BL et Tether restent dans le code. Les tests de caméras
    et les bancs les utilisent.
- **L'outil de page `configure_tide_view`** (WebMCP, pour un agent) règle encore
  la vue, IRL comprise. C'est désormais le seul moyen d'atteindre BL, Tether ou
  IRL.
- **L'outil de mesure** disait « Passez en vue 3D FOU, BL ou Tether » quand la
  3D n'est pas affichée. Il dit maintenant « Passez en vue 3D ».
- Aucun raccourci clavier ni aucun cadrage d'étape ne dépendait de la barre.
  Le cadrage d'étape (Cordes, ART, hélitreuillage) passe par ses propres
  points.

## 2. Plein écran et redimensionnement : le cadrage est gardé

Avant, chaque changement de taille relançait le cadrage par défaut. Entrer ou
sortir du plein écran, agrandir la fenêtre ou tourner le téléphone ramenait
donc la vue du chargement.

Désormais, seul le tout premier dimensionnement cadre la vue. Les suivants ne
changent que le rapport largeur/hauteur : la position, la cible et le zoom de
la caméra sont gardés. C'est valable dans tous les modes, car la règle est
dans le moteur de la scène, commun à la scène, au pilotage CTV, au Levage, aux
Cordes et à l'hélitreuillage.

Le bouton « Recentrer » reste le moyen de revenir au cadrage par défaut.

## 3. Cordes : la caméra suit le cordiste

Pendant la lecture d'une étape, la caméra accompagne les techniciens qui
bougent, de leur point de départ à leur point d'arrivée. Le brancard compte
aussi quand il bouge.

- **Seule la cible suit.** La caméra est déplacée avec elle, donc l'angle et la
  distance choisis par l'utilisateur ne changent pas.
- **Ni saut ni tremblement.** La cible rejoint le groupe par une approche
  exponentielle (constante de temps 0,45 s). Quand le groupe qui bouge change,
  d'une étape à la suivante, la caméra glisse au lieu de sauter.
- **À la fin de l'étape**, la caméra se pose sur l'arrivée puis s'arrête.
- **Plusieurs techniciens** : elle cadre le centre du groupe.
- **Vue trop serrée** : elle recule juste assez pour que le groupe tienne dans
  le champ, avec 1,5 m de marge. Elle ne s'avance jamais.
- **L'utilisateur bouge la caméra pendant la lecture** : son point de vue est
  gardé (rotation, zoom, déplacement), et le suivi continue à partir de là.
- **Bouton 🎥 « Suivre le cordiste »** dans la frise, activé par défaut. Il
  coupe ou rétablit le suivi, et le choix est retenu sur l'appareil.
- **Rien ne bouge, la caméra ne bouge pas** : le suivi n'agit que pendant la
  lecture, et seulement si quelqu'un se déplace dans l'étape en cours.
- **L'hélitreuillage** garde son propre cadrage, pris à chaque étape, et n'est
  pas suivi.

## 4. Frise : position intermédiaire entre deux étapes

- **Pendant le glissement**, la scène montre exactement l'état intermédiaire.
  C'est l'interpolation de la lecture elle-même (la même fonction, avec son
  adoucissement).
- **Lâchée**, la boule reste où elle est, et la scène garde cet état. Le
  compteur indique par exemple « Étape 4→5/7 ».
- **Lâchée près d'une étape**, elle rejoint l'étape : à moins de 12 px à
  l'écran ou de 5 % de l'intervalle, le plus grand des deux.
- **Lecture** : depuis une position intermédiaire, elle repart de là.
- **Modifications** : entre deux étapes, les outils sont grisés (frise et
  panneau). Le message « Revenir sur une étape pour modifier » s'affiche, avec
  un bouton « Aller à l'étape N » vers l'étape la plus proche. Une touche sur
  la scène avec un outil actif ne modifie rien non plus. On ne crée donc jamais
  d'état ambigu.
- **Souris et doigt** se comportent de la même façon : ce sont les mêmes
  événements de pointeur.
- **La frise de l'ART** n'est pas concernée : elle garde son comportement,
  puisque le mode libre est une option que seules les Cordes activent.

## 5. Revenir en arrière dans les Cordes

### Annuler / Rétablir

- **Boutons ↶ et ↷** dans la rangée d'édition de la frise, ainsi que Ctrl+Z,
  Ctrl+Maj+Z et Ctrl+Y (Cmd sur Mac).
- **Toutes les modifications sont couvertes**, parce que l'historique est
  branché à l'endroit où chacune est enregistrée :
  - ancrage, corde, déviation, technicien ;
  - étape ajoutée, supprimée ou déplacée ;
  - texte d'étape, réglage, branche de secours.
- **Principe** : à chaque modification enregistrée, l'état d'avant du scénario
  est gardé sous forme de texte (JSON).
  - Annuler le restaure **sur place**, dans le même objet. L'historique reste
    donc celui du projet, et la restauration s'enregistre, chiffrée, comme une
    modification normale.
  - La frappe dans le texte d'une étape compte pour une seule action tant
    qu'elle continue.
- **100 actions par projet.** L'historique est vidé au chargement d'un projet :
  ouverture, import, exemple ou nouveau scénario.
- **Pas d'annulation entre deux étapes ni pendant la lecture**, pour la même
  raison que les autres outils.
- **L'outil de mesure garde son annulation.** Quand il est ouvert, Ctrl+Z ne
  touche pas aux Cordes. Dans un champ de saisie, Ctrl+Z reste l'annulation de
  la frappe du navigateur.
- **Les anciens scénarios et fichiers exportés** s'ouvrent sans changement :
  le format d'enregistrement ne change pas.

### Étape précédente / suivante

Les boutons ⏮ et ⏭, à côté de la lecture, existaient déjà. Ils vont d'étape en
étape. Depuis une position intermédiaire, ils vont à l'étape d'avant ou
d'après.

## Correctif trouvé en route

La première image d'une lecture pouvait recevoir un pas de temps négatif.
L'horodatage d'image du navigateur peut précéder l'instant du clic sur
Lecture, et la position passait alors un instant sous l'étape de départ.
C'était sans effet visible jusqu'ici. Avec le suivi, cela levait une erreur
console au lancement de la lecture depuis la première étape. Le pas de temps
est désormais borné à zéro (frise des Cordes et de l'ART), et le suivi ne lit
que des étapes qui existent. Un test couvre le cas.

## Preuves

Banc local en rendu logiciel, sans GPU, horloge figée. Les captures sont
transmises dans la conversation de la tâche, pas dans le dépôt.

### Tests et build

- Tests de la source privée : 297/297, dont 12 pour ce lot
  (redimensionnement, frise, historique, suivi, barre).
- Cordes : 259 787 octets pour un plafond de 260 000. Les autres plafonds ne
  bougent pas.
- `npm run lint` : 0 erreur. `npm run build` OK, `dist/3D` identique à
  `public/3D`.
- Coffre : seule l'entrée `runtime` change. Archive `source-3d` : même coffre,
  seuls l'IV et la taille changent. La restauration redonne la source à
  l'identique (392 fichiers).
- Aucun fichier en clair, mot de passe absent du dépôt.

### Barre de vues, avant / après

Interface affichée (HUD), instant figé, `main` contre ce lot, PC, téléphone
et téléphone tourné. Le plancher `main` contre `main` vaut 0 pixel partout.

| Écran            | Pixels qui changent | Où                  |
| ---------------- | ------------------- | ------------------- |
| PC               | 4 065               | dans l'en-tête seul |
| Téléphone        | 3 809               | dans l'en-tête seul |
| Téléphone tourné | 5 968               | dans l'en-tête seul |

Sur PC, la barre mesurait 46 px de haut contre 44 pour la date. L'en-tête
perd donc 2 px, et le nom et la date remontent d'un pixel. Sur téléphone,
l'en-tête passe de deux lignes à une (83 → 44 px de bas). Sur téléphone
tourné, il s'arrête à la colonne de la date (807 → 408 px de large).

La scène 3D, elle, ne bouge pas : 0 pixel d'écart avec `main`, en mode
immersif comme après ouverture et fermeture d'un module, sur les trois
écrans.

### Plein écran, fenêtre et téléphone tourné

Dans le moteur réel (banc), une vue réglée à la main, puis la taille du
plein écran (1920×1080), un téléphone, un téléphone tourné et le retour. On
mesure de combien la caméra et sa cible ont bougé.

| Mode           | `main` : caméra / cible | Ce lot : caméra / cible |
| -------------- | ----------------------- | ----------------------- |
| Scène          | 243 m / 13,1 m          | 0 / 0                   |
| Cordes         | 243 m / 13,1 m          | 0 / 0                   |
| Levage         | 243 m / 13,1 m          | 0 / 0                   |
| Hélitreuillage | 243 m / 13,1 m          | 0 / 0                   |
| Pilotage CTV   | 0 / 0                   | 0 / 0                   |

Seul le rapport largeur/hauteur change (1,78, puis 0,46, 2,16 et 1,6). En
pilotage, la caméra suit le bateau dans les deux versions.

Dans l'app scellée, vue réglée au doigt ou à la souris puis laissée se poser :
PC 1280×800 → 1920×1080 → 1280×800. Au retour, ce lot retrouve la vue réglée
à 4 pixels près ; `main` revient à la vue du chargement (893 000 pixels
d'écart). Téléphone 412×839 → tourné 839×412 → 412×839 : ce lot
retrouve la vue à 2 pixels près, `main` non (280 299 pixels).

### Suivi du cordiste

Moteur réel, exemple Cordes v3, étape 6 → 7 (remontée de T1 à l'ActSafe), vue
rapprochée.

- Suivi activé : la cible monte en douceur de 19,66 à 23,38 m, sans saut,
  et se pose sur l'arrivée. L'écart caméra-cible reste exactement le même du
  début à la fin, donc l'angle et la distance sont gardés.
- Suivi coupé : la cible ne bouge pas, et T1 sort du champ par le haut.
- Étapes où personne ne bouge : rien n'est envoyé, la caméra ne bouge pas.
- Aucune erreur console.

### Frise

App scellée, PC à la souris et téléphone au doigt, mêmes résultats :

- boule lâchée à mi-chemin : « Étape 4→5/7 », message « Revenir sur une étape
  pour modifier » et bouton « Aller à l'étape 5 », 19 contrôles du panneau
  grisés, ajout d'étape grisé ;
- lâchée près d'une étape : « Étape 5/7 », rien de grisé ;
- lecture depuis une position intermédiaire : elle repart de là ;
- bouton « Aller à l'étape » : retour sur l'étape la plus proche.

### Annuler / rétablir sur trois actions

App scellée, PC. Trois actions : une étape ajoutée (7 → 8 étapes), une étape
déplacée, un réglage modifié (100 → 101).

- Annuler (bouton) : le réglage revient à 100.
- Ctrl+Z : le déplacement est annulé.
- Annuler (bouton) : l'étape ajoutée disparaît (8 → 7).
- Ctrl+Y : l'étape revient.
- Ctrl+Maj+Z : le déplacement revient.
- Rétablir (bouton) : le réglage revient à 101.
- Ensuite : « Enregistré sur cet appareil, chiffré ».

Outil de mesure ouvert : Ctrl+Z ne touche pas aux Cordes (le nombre d'étapes
ne change pas). Outil fermé, Ctrl+Z annule de nouveau dans les Cordes.

### Anciens projets et exports

Un scénario enregistré sur l'appareil par `main`, et un fichier exporté par
`main`, s'ouvrent sur ce lot sans erreur, sur PC et sur téléphone.
