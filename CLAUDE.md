# Boatlandingometer — règles du projet 3D (à lire d'abord)

Cette section vaut pour tout travail sur la 3D. La suite du fichier (en
anglais) décrit le site principal 2D.

## Architecture en bref

- **Site principal** : app statique Vite + React à la racine du domaine
  (voir plus bas). Publiée par `.github/workflows/deploy.yml` à chaque push
  sur `main`.
- **`/3D/`** : la 3D en production. **`/3D/test/`** : le banc d'essai, où
  arrive toute nouveauté. Tous deux sont des fichiers statiques dans
  `public/3D/` et `public/3D/test/`, copiés tels quels dans `dist/`.
- **`/3d/` et `/3d/test/`** (minuscules) : simples redirections vers
  `/3D/` et `/3D/test/`.
- **Build statique chiffré** : une page d'accès publique demande le mot de
  passe ; `protected/vault.json` décrit le coffre (identifiant, sel, contrôle,
  itérations PBKDF2) et pointe vers le runtime chiffré ; le runtime porte le
  code et la liste des ressources chiffrées (modèles, images, textures,
  audio). AES-256-GCM, PBKDF2-SHA-256.
- **Le code source de l'app 3D n'est dans ce dépôt que chiffré** :
  `source-3d/archive.bin`, avec `archive.json` (son coffre propre : même mot de
  passe et mêmes itérations que le site, identifiant, sel et IV propres) et
  `restore.mjs`. Ce dossier n'est pas publié : seul `dist/` l'est.

## Règles intangibles

1. Travailler sur `/3D/test/` uniquement, sauf demande explicite de
   promotion test → prod.
2. Une tâche = une branche partant de `main` à jour = une PR.
3. Ne jamais fusionner : c'est Quentin ou son superviseur qui fusionne.
4. Ne jamais toucher au site principal, au workflow ni aux redirections
   `/3d/` sans demande explicite.
5. Rien en clair dans le dépôt : ni modèle, ni image, ni texture, ni audio,
   ni source 3D. Tout passe par le coffre.
6. Même coffre (identifiant, sel, contrôle) et même mot de passe d'une
   version à l'autre, sauf rotation demandée (voir « Changer le mot de
   passe »).
7. Le mot de passe n'est jamais écrit dans le dépôt, les commits, les logs,
   les docs ni les réponses. Il est gardé dans un fichier privé temporaire
   (hors dépôt, droits 600) pour toute une série de tâches, passé aux outils
   par fichier ou descripteur, puis détruit (`shred`) à la fin de la série.
8. Les références privées (plans, photos, captures fournies) ne sont jamais
   commitées, ni les noms, numéros, coordonnées ou logos qu'elles contiennent.
   Ce dépôt est public : aucun nom réel de parc, de fondation ou de navire,
   aucune coordonnée, aucun nom de fichier chiffré dans les docs.
9. Chaque PR qui modifie la source privée rafraîchit `source-3d/` (même coffre
   d'archive, IV neuf), depuis la racine de la source :
   `BLO_SECRET_FILE=/proc/self/fd/3 node scripts/source-archive.mjs pack <dépôt>/source-3d 3<fichier`.
   L'archive ne contient ni `node_modules`, ni les ressources déjà chiffrées
   (`public/protected/`), ni aucune référence privée.

## Definition of done d'une PR

- Diff limité aux chemins autorisés (`public/3D/test/**`, `docs/<tâche>/` et
  `source-3d/`, plus `public/3D/**` pour une promotion).
- Tests et lint au vert (`npm run lint` : 0 erreur ; `npm run build` OK et
  `dist/3D` identique à `public/3D`).
- Build scellé vérifié : coffre inchangé hors entrée `runtime`, aucun
  fichier en clair, connexion par mot de passe OK, aucune erreur console.
- Build conforme à la source, dans chaque PR qui touche `/3D/test/` ou
  `source-3d/` : restaurer l'archive de la branche dans un dossier neuf,
  reconstruire, et comparer le contenu déchiffré à celui de `/3D/test/`
  (`bench/compare-runtime.mjs` : modules, styles, entrée et ressources
  identiques). C'est ce qui prouve que le site publié est bien celui de la
  source archivée ; au lot 18a, le build publié n'avait pas le bouton
  « Hélico » que la source avait.
- Non-régression proportionnée au risque : une capture pour une petite
  retouche ; pour tout changement de rendu, comparaison au pixel près
  (avec plancher de bruit `main` contre `main`) et perfs avant/après.
- Note dans `docs/<tâche>/README.md`, en texte seul, sans « à compléter ».
- Résumé final court en français, avec le lien de la PR.

## Promotion test → prod

Le build scellé ne dépend pas de son dossier : chemins relatifs, et étiquette
TEST décidée à l'exécution par l'adresse (dossier `test/`). Une promotion est
donc une **copie**, sans mot de passe ni rechiffrement.

1. Partir de `main` à jour, contenant la version TEST validée.
2. Remplacer `public/3D/` par une copie de `public/3D/test/`, en gardant le
   dossier `test/` lui-même :
   `cd public/3D && find . -mindepth 1 -maxdepth 1 ! -name test -exec rm -rf {} + && cp -r test/. .`
3. Vérifier que `public/3D/` est identique octet pour octet à `public/3D/test/`
   (`diff -rq --exclude=test public/3D public/3D/test`).
4. Mot de passe accepté sur `/3D/` ; étiquette TEST absente sur `/3D/`,
   présente sur `/3D/test/` ; rendu à instant figé identique au pixel entre les
   deux, hors étiquette (PC et mobile).
5. Parcours fonctionnel sur `/3D/` si la version touche à l'interaction.
6. `npm run build` OK, redirections inchangées ; courte note de promotion dans
   la `docs/` de la tâche ; PR « À fusionner par Quentin ».

La première promotion qui suit cette règle doit partir d'un `/3D/test/`
construit en chemins relatifs. Les builds plus anciens (base `/3D/test/` en dur)
demandaient une reconstruction pour `/3D/`.

## Restaurer la source 3D

Si la source privée n'est plus dans le conteneur, depuis un clone à jour de
`main` et avec le seul mot de passe (jamais affiché) :

1. `BLO_SECRET_FILE=/proc/self/fd/3 node source-3d/restore.mjs <dossier neuf> 3< <(printf %s "$BLM3D_PASSWORD")`
   : écrit la source, puis reprend dans `public/protected/` les ressources
   chiffrées de `/3D/test/`. Un mauvais mot de passe est refusé sans rien
   écrire.
2. Dans ce dossier : `git init` et un premier commit, puis
   `corepack pnpm install --frozen-lockfile` (le projet utilise pnpm ; c'est
   son équivalent de `npm ci`).
3. Build scellé : `BLO_TEST_SECRET_FILE=/proc/self/fd/3 node scripts/build-static.mjs --test 3<fichier`
   ; le contenu déchiffré doit être celui de `/3D/test/`
   (`bench/compare-runtime.mjs`).

## Changer le mot de passe

Toujours une **rotation complète**, jamais un simple ré-emballage : les
anciens coffres restent lisibles dans l'historique public, donc rien de
l'ancien ne doit resservir. Nouveau coffre (identifiant, sel, contrôle), clé
dérivée du nouveau mot de passe, runtime et toutes les ressources rechiffrés
avec des IV et des noms de fichiers neufs ; même nombre d'itérations PBKDF2.
`/3D/` et `/3D/test/` passent ensemble sur le même nouveau coffre, et chacun
garde son contenu : une rotation n'est pas une promotion. L'archive
`source-3d/` passe dans la même opération sur son propre nouveau coffre
(identifiant, sel, contrôle, IV neufs).

Variables de l'environnement « boatlandingometer », jamais affichées :
`BLM3D_PASSWORD` (actuel) et `BLM3D_PASSWORD_NEW` (nouveau, au moins 14
caractères).

1. Vérifier sans rien afficher que les deux sont visibles, différentes, et
   que la nouvelle compte au moins 14 caractères après normalisation NFC.
2. Les écrire dans deux fichiers privés hors dépôt, droits 600, sans retour
   à la ligne (`printf %s "$BLM3D_PASSWORD" > fichier`).
3. Branche depuis `main` à jour ; garder une copie de `public/3D` d'avant.
4. Lancer l'outil de rotation de la source privée (`scripts/rotate-vault.mjs`)
   **en une seule commande** sur `public/3D/test` et `public/3D`, mots de passe
   par descripteurs :
   `BLO_OLD_SECRET_FILE=/proc/self/fd/3 BLO_NEW_SECRET_FILE=/proc/self/fd/4 node scripts/rotate-vault.mjs public/3D/test public/3D --archive source-3d 3<ancien 4<nouveau`.
   Il refuse un mauvais mot de passe actuel, déchiffre en mémoire seulement,
   puis rouvre tout avec le nouveau et vérifie que l'ancien est refusé.
5. Si la page d'accès (`unlock.js`) change, la recopier depuis le gabarit
   privé dans les deux dossiers.

Le mot de passe vaut **les octets UTF-8 de sa forme NFC, sans rien retirer**
(ni espace, ni autre caractère), dans l'outil de scellement comme dans
`unlock.js`. C'est ce qui fait qu'un `£` ou un `é` tapé sur n'importe quel
clavier, composé ou non, donne la même clé. Ne jamais changer l'un sans
l'autre.

Vérifications :

- Coffre : identifiant, sel et contrôle neufs, identiques entre `/3D/` et
  `/3D/test/` ; itérations inchangées ; aucun nom de fichier ni IV repris de
  l'ancien.
- Contenu déchiffré identique octet pour octet à celui d'avant (code du
  runtime et ressources), contrôlé par un script indépendant de l'outil.
- Dans un navigateur, sur `/3D/` et `/3D/test/`, PC et téléphone (frappe et
  saisie par clavier virtuel) : nouveau mot de passe accepté, ancien refusé
  avec le message d'erreur, sans erreur console.
- « Se souvenir sur cet appareil » : un jeton mémorisé avec l'ancien coffre
  ramène à l'écran d'accès sans erreur et il est purgé ; mémoriser avec le
  nouveau fonctionne.
- Rendu à instant figé identique au pixel avant/après (plancher `main`
  contre `main`), PC et téléphone.
- Archive : `restore.mjs` l'ouvre avec le nouveau mot de passe à l'identique
  et refuse l'ancien.
- Rien en clair ; aucun des deux mots de passe dans le dépôt (compter les
  occurrences avec `grep -rcF -f fichier`, sans les afficher) ; `npm run lint`
  et `npm run build` OK, `dist/3D` identique à `public/3D`.

Après fusion, Quentin remplace `BLM3D_PASSWORD` par la nouvelle valeur et
supprime `BLM3D_PASSWORD_NEW` ; les fichiers privés sont détruits (`shred`).

### Depuis GitHub, sans Claude Code (procédure pour Quentin)

Le workflow `.github/workflows/rotate-3d-password.yml` fait la même rotation
complète, archive `source-3d/` comprise, à partir des fichiers chiffrés du
dépôt. Il ne pousse jamais sur
`main` : il prépare une branche, et c'est toi qui fusionnes.

1. **Créer les deux secrets.** Sur GitHub, dans le dépôt : **Settings →
   Secrets and variables → Actions → New repository secret**. Crée
   `BLM3D_PASSWORD_OLD` (le mot de passe actuel) et `BLM3D_PASSWORD_NEW` (le
   nouveau, au moins 14 caractères). Les accents et le `£` sont acceptés ; un
   espace compte comme un caractère, y compris à la fin.
2. **Lancer.** Onglet **Actions → « Changer le mot de passe 3D » → Run
   workflow**, branche `main`, puis le bouton vert **Run workflow**. Une
   seule fois : attends la fin avant de relancer.
3. **Attendre la coche verte** (quelques minutes), puis ouvrir le run. Son
   résumé contient un lien **« Ouvrir la PR »** : clique dessus, puis
   **Create pull request**.
4. **Fusionner cette PR.** Avant, vérifie dans l'onglet « Files changed »
   que seuls `public/3D/protected/`, `public/3D/test/protected/` et
   `source-3d/archive.*` changent.
   Fusionne ensuite : le site se republie tout seul.
5. **Tester** sur `/3D/` et `/3D/test/`, sur PC et téléphone : le nouveau
   mot de passe ouvre, l'ancien est refusé. Les appareils qui avaient coché
   « Se souvenir » redemandent le mot de passe une fois.
6. **Mettre à jour Claude Code** : dans les environnements « boatlandingometer »
   et « Default », remplacer la valeur de `BLM3D_PASSWORD` par le nouveau mot
   de passe (et supprimer `BLM3D_PASSWORD_NEW` s'il y est encore).
7. **Supprimer les deux secrets GitHub** `BLM3D_PASSWORD_OLD` et
   `BLM3D_PASSWORD_NEW` (Settings → Secrets and variables → Actions → icône
   corbeille).

**Si ça échoue**, rien n'a été poussé et le site n'a pas changé. Le run est
rouge, avec un seul message, qui ne montre jamais les mots de passe :

- « Secret manquant » : créer le secret indiqué (étape 1), puis relancer.
- « Les deux secrets sont identiques » ou « trop court » : corriger
  `BLM3D_PASSWORD_NEW`, puis relancer.
- « BLM3D_PASSWORD_OLD est refusé » : ce n'est pas le mot de passe en
  service (faute de frappe, ou secrets inversés) ; corriger, puis relancer.
- « ouvre le site mais pas l'archive source-3d » : ne pas insister, prévenir
  Claude.
- « Échec inattendu » ou tout autre message : relancer une fois, puis
  prévenir Claude.

Si la PR est déjà fusionnée et que le nouveau mot de passe n'ouvre pas, ouvre
cette PR sur GitHub et clique sur **Revert**, puis fusionne la PR créée : l'ancien
mot de passe redevient valable. Si plusieurs branches `rotation-3d-…`
existent, ne fusionne que la plus récente et supprime les autres.

## Économie

- Plan court avant tout gros chantier ; poser les questions bloquantes tôt.
- Après une interruption ou un compactage, ne pas refaire une preuve déjà
  obtenue : reprendre là où elle s'est arrêtée.
- Mesures de perf : un seul tour final, sauf écart douteux à confirmer.
- Pendant un lot, attendre ses tâches en arrière-plan (builds, bancs, tests)
  sans s'arrêter ni rendre la main ; ne s'arrêter qu'une fois la PR ouverte.
- Le banc local (rendu logiciel, sans GPU) peut dépasser le délai de 3 s du
  premier rendu et retomber en 2D, `main` compris : allonger ce délai dans le
  banc seulement, jamais dans l'app.

---

# Boatlandingometer

Tide graph for Dieppe, drawn against the jacket structure and boat landing of an
offshore wind turbine, so a crew can read at a glance whether a transfer is
feasible at a given time.

## Stack

Static single-page app — plain Vite 7 + React 19 + TanStack Router (client
only), Tailwind 4, shadcn/ui. **There is no server and no build step that needs
one.** `npm run build` emits a `dist/` folder of static files.

The project used to be a Lovable-generated TanStack Start app deployed to
Cloudflare Workers. That is gone: no `@tanstack/react-start`, no Nitro, no
`@lovable.dev/*`, no server functions. Don't reintroduce them — SSR would break
the GitHub Pages deployment.

## Commands

```bash
npm run dev       # dev server -> http://localhost:5173/
npm run build     # tsc --noEmit && vite build -> dist/
npm run preview   # serve the built dist/
npm run lint      # eslint (6 pre-existing shadcn fast-refresh warnings are expected)
npm run format    # prettier --write .
npm run stations  # regenerate src/lib/stations.json
npm run schema    # re-cut src/assets/{fou,bl}.png from assets/*-source.png
npm run icons     # regenerate public/ icons from assets/icon-source.png
```

`npm run lint` must report **0 errors**; CI fails otherwise.

## Tide data — the important part

Predictions run in the browser from harmonic constituents baked into
`src/lib/stations.json` (~12 KB, two stations: Dieppe for the site, Brest for
the French tidal coefficient reference).

That file is generated by `scripts/extract-stations.mjs` from
`@neaps/tide-database`, which is a **devDependency only**. The full database is
~24 MB; shipping it would make a static client-side build unusable. At runtime
we depend on `@neaps/tide-predictor` alone (~95 KB).

The extraction was verified bit-identical to the old server-side path across
9,217 extremes spanning 12 years — 0.000 m level difference, 0 ms time
difference. If you change how stations are extracted or predicted, re-verify
against `@neaps/tide-database`'s `nearest()` before trusting the output.

`src/lib/tides.ts` is pure synchronous computation. It is not a hook, has no
loading state, and must stay free of network calls.

`@neaps/tide-database` is pinned to an **exact** version because it is a
generator input: a floating range meant `npm run stations` produced a diff on a
fresh install, which is noise you would have to judge every time. When you do
bump it, re-run `npm run stations` and compare predictions before and after
rather than trusting the diff — upstream refines the datums, which shifts
heights. The last bump moved them by at most 4 mm with the harmonic constituents
untouched and timings identical.

## Domain and base path

The app is served from the apex of its own domain,
`https://boatlandingometer.info/`, so `vite.config.ts` sets `base: "/"` and
`src/router.tsx` passes `basepath: import.meta.env.BASE_URL` — the router reads
the base rather than hardcoding it, so the two can't drift apart. Building for a
host that serves the app from a sub-path: set `VITE_BASE=/sub/`.

**The domain is a repository setting, not a file in this repo.** It lives in
Settings → Pages → Custom domain, and that setting alone is what makes Pages
answer on it.

`public/CNAME` does **not** do that job here, and it is worth knowing why: when
the Pages source is GitHub Actions, a `CNAME` file inside the published artifact
is ignored. Confirmed the hard way on the migration commit — `dist/CNAME` was
present and correct, the deploy went green, and `actions/deploy-pages` still
reported `Evaluated environment url: https://rthque.github.io/boatlandingometer/`
because the setting had not been filled in. The file is kept only as insurance
for a future branch-based source, where it _would_ be read; treat it as inert
today and never as the thing holding the domain up.

So the coupling to actually watch is between that **setting** and `base`. They
have to agree: with `base: "/"`, removing the custom domain drops the site back
to `rthque.github.io/boatlandingometer/`, where every asset is requested from `/`
and 404s. Change one and you must change the other.

The DNS lives at OVH: four `A` records on the apex to GitHub's
185.199.10{8,9,10,11}.153, four `AAAA` to `2606:50c0:800{0,1,2,3}::153`, and
`www` as a `CNAME` to `rthque.github.io.` so it redirects to the apex. The old
`rthque.github.io/boatlandingometer/` URL redirects to the domain too — that's
GitHub Pages doing its job, not a regression.

GitHub Pages has no SPA rewrite, so `vite.config.ts` copies `index.html` to
`404.html` at build time. Keep that plugin if you add routes.

## Day / night theme and the scene

The plot sits in a drawn world — sky above, sea below — rather than on a white
background. Two things anchor it, and both are physical, not decorative:

- **`waterY = yOfH(0)`** — chart datum, where the sea meets the structure.
  Everything the schema draws below it is always underwater, so the immersed
  legs are true rather than staged.
- **`horizonY = yOfH(4)`** — the far edge of the sea, at roughly the eye level
  of someone on a CTV deck. Without it the sea would be the thin sliver below
  datum and the view would read as a diagram. Expressing it as a height (not a
  screen fraction) keeps it right when a view zooms in.

`SeaScene.tsx` draws `SkyLayer` behind the structure — the drawn sky, stars and
sea by day, a photograph by night (see below) — and `WaterVeil` (water in front
of the immersed part, plus the surface line) after it. `SceneDefs` holds the
gradients and the colour-grade filters.

The scene is **off for the IRL view** — that photo brings its own sky and sea,
and the drawn one fights it. It only gets a colour grade.

### Night backdrop photo

At night the sky and sea are a photograph — `src/assets/night-sea.webp`
(1344x768, 59 KB) — not the drawn scene. `src/lib/views.ts` picks it up through
`import.meta.glob`, which yields an empty object when nothing matches, so
deleting the file falls back to the drawn sky rather than breaking the build.
Any `night-sea.{jpg,jpeg,png,webp}` is picked up the same way.

The photo is scaled to cover the plot **and** to land its own horizon on
`horizonY`. Matching the physical 4 m horizon is the whole point — it is what
keeps the structure standing in the world instead of pasted onto a backdrop, and
it is why the BL view (which spans 0–10 m rather than 0–25 m) still puts the
horizon in the right place instead of stretching the picture.

Its aspect ratio is read at runtime (`useImageRatio`), so swapping the artwork
needs no re-derived pixel geometry. The one hand-measured number is
`NIGHT_SEA_HORIZON_FRAC`. Measure it, don't eyeball it: mean row luminance
climbs steadily from the zenith, peaks where the haze gathers at the horizon,
then falls away into the sea — on the current photo that peak is y=378 of 768,
hence `0.492`.

`WaterVeil` and the tide band still draw on top, so the immersed legs stay
underwater. Both were re-tuned for this photo, whose water is much darker than
the drawn sea it replaced: the veil was crushing the (already `submergedGrade`-
darkened) legs to black, and the tide band read as a lit slab sitting _on_ the
picture. If you swap in a lighter or darker photo, `--veil-*` and
`--tide-fill-*` in `.dark` are the tokens to nudge.

### Photographic day scene (provisional)

By day, if `src/assets/day-sea.*` exists, the drawn sky and sea are replaced by
a photographic **over-under** plate and the scene changes shape: the sea surface
is no longer chart datum, it is **the red height line**. Drag the line and the
water really does climb the legs, and the plate's own horizon slides up and down
behind the structure with it.

**The plate currently in the repo is a placeholder, and the live site ships
it.** It is procedural — generated to have the right geometry and the right
colour ramp — and it is not the artwork. Everything around it is finished: the
horizon tracking, the immersion, the light on the steel and the performance
work were all built and measured against this plate precisely so the real
photograph could arrive as one file. Replace `src/assets/day-sea.webp` and
nothing else needs to change, unless its horizon is not centred, in which case
measure it and set `DAY_SEA_HORIZON_FRAC` (see below).

Delete the file and the day view is exactly what it was before this existed —
drawn sky, fixed 4 m horizon, waterline on datum. That is the whole rollback
story, and it is why every branch this scene takes is gated on `dayPhotoScene`
rather than replacing the old code.

#### The plate's framing is derived, not chosen

`DAY_SEA_HORIZON_FRAC` is 0.5 because the horizon has to be able to sit anywhere
the red line can, which is 0–10 m. Worked out from the calibrations in
`views.ts`, the binding case is the BL view, which must be able to show **93.4%
of the plot in sky** (line at 0 m) and **92.1% in water** (line at 10 m). With
the horizon centred the plate is drawn at 1.868 x the plot height and neither
half is the constraint; at 0.45 or 0.55 it needs 2.05–2.08 x, which is more
upscaling for nothing. If you swap in a plate framed differently, measure its
horizon the way the night one was measured and set the constant — don't
re-frame the app around it.

`dayPlateHeight()` sizes the plate **once for the whole travel**, not per frame.
Sizing it to the current line position makes the picture breathe in and out as
the tide is dragged, which is instantly visible and completely wrong: the sea
does not zoom when the tide comes in.

#### The water is not a gas

The first version drew caustics as their own layer over the water: a
full-width rect of `feTurbulence`, masked with a depth fade. It read as pale
clouds floating in the sea, and it was the single most expensive thing in the
scene. Both problems had the same cause — light through waves is something you
see landing **on a surface**, not hanging in a volume.

So the caustics live inside `daySubmergedRefract` now, composited against the
structure image's own alpha and screened over it. They can only ever appear on
the steel. Nothing paints light into open water, and there is no second
full-screen filtered layer to pay for. Don't put one back.

Three numbers in that filter were measured rather than chosen, and each was
wrong the obvious way first:

- **`fractalNoise`, not `turbulence`.** `turbulence` sums absolute values, so
  its output crowds the bottom of the range; a curve steep enough to pick out
  crests discarded nearly everything. Measured, the luminance ripple along
  submerged steel was 1.4 against dry steel's own 3.7 — the light was not
  reaching it at all, while the code looked correct.
- **The dimming slope.** Swept against a flat swatch of the structure's yellow:
  at 0.58 the lit crests came out at 205 where dry steel is 201, which reads as
  bleached rather than lit. It is the ceiling that matters, not the mean.
- **Band frequency.** Wide horizontal bands read as a venetian blind laid over
  the whole view. High frequency with some irregularity in x reads as light on
  each leg.

#### The surface has a thickness

The waterline is not a stroke. Four passes share **one** wave path — a shadow
under it, a soft glow straddling it, the meniscus, a highlight on the crests —
and the water column beneath is a closed path with that same wavy top, not a
rect. A rect was the tell: tinted water beginning on a ruled edge under an
undulating highlight reads as two unrelated things rather than one surface with
a body under it.

`daySeaSkin` is the first few centimetres, where light still gets in and back
out. It is most of what makes the surface something you look _through_ rather
than a colour change.

#### Grading the immersed structure: keep it light

The immersed legs are graded much more gently than the night ones, and that is
measured rather than taste. In the reference composite a leg just under the
surface is still `(206,158,47)` — near enough the dry yellow — and only loses
its colour further down. So the depth fade belongs to the **veil**, whose alpha
climbs with depth, and `daySubmergedRefract` only does the refraction plus
enough cool cast to say "other side of a surface". Grading hard here instead
produced a grey ghost at every depth, which is the one thing the reference is
not.

`VEIL_DEPTH_M` is a depth in metres, not a fraction of what is left on screen.
With the surface at 1 m the water below it is a few centimetres and must read as
shallow turquoise, not as a compressed copy of the full ocean gradient.

The tide band is pulled back to 18% opacity in this scene. It is drawn over real
water, and two translucent blues stacked on each other turned the lower half
milky and swallowed the legs. The curve keeps a pale casing under it so it stays
legible through the water — it is the measured thing, and readability wins.

#### Performance: what costs, and why

Every SVG filter in this scene is re-evaluated on every frame the waterline
moves — and here it moves on every frame of a time-lapse. Measured at 4 days/s
on a 1400x900 desktop viewport, the scene started at **18 fps**. The fixes, in
the order they paid:

- **No free-floating caustics layer at all.** Folding them into the submerged
  structure's own filter removed a full-screen `feTurbulence` rect that had
  measured ~27 ms a frame at full size — the single biggest cost in the scene,
  and the reason the desktop fast end sat at 45 fps. It now sits at 60.
- **Simplify while playing.** Refraction and the light on the steel are
  close-inspection details; nobody reads them at four days a second and
  everybody sees a stutter. `simplify` (= `animActive`) drops both. The flat
  grade it falls back to is deliberately the _same_ grade as the refracting
  one, because a different one made the legs change colour the instant you
  pressed play.
- **The dry pass is drawn whole, unclipped** — day scene only. Clipping the
  structure into two halves means both filtered images re-rasterise every
  frame. Note the two are NOT pixel-identical: drawn whole, the dry pass shows
  through wherever the overlay is not fully opaque, which along the artwork's
  antialiased edges is a few hundred pixels. **Night and IRL keep the clipped
  path** for exactly that reason.
- **A CSS filter instead of `dayGrade`** for the dry pass. dayGrade is nearly a
  no-op and measured ~11 ms a frame as an SVG filter; the CSS equivalent is
  composited.
- **`will-change: transform`** on the water group, worth about 4 fps.
- **One WC59 sprite while playing** instead of a split hull, worth about 6 fps.

Result: **60 fps everywhere measured** — phone and desktop, idle, dragging,
12 s/day and 4 days/s, with and without the WC59 overlay. Those numbers come
from a container rendering through **SwiftShader with no GPU at all**, so they
are floors rather than what a real device does.

If more is ever needed, the remaining lever is the submerged overlay: its clip
moves every frame over a filtered image. Pre-baking the graded structure into a
canvas once at load would make that clip cheap. There is no call for it while
everything measures 60 fps.

#### Night and IRL must not move

Both are required to be pixel-identical to the pre-photo build, and there is a
test for it. Two things about that test are worth keeping:

- It **freezes the clock**. Without that, the two builds load a second or two
  apart, the "now" marker lands on a different column, and the diff measures
  the wall clock.
- It compares against the renderer's own **noise floor**, measured by diffing
  the baseline against itself, rather than demanding exactly zero. This
  container's rasteriser is not bit-deterministic: the card's rounded corners
  land 3–5 units apart between runs, and a run of the baseline against itself
  showed more differing pixels than the baseline against the new build.

An explicit `opacity="1"` was enough to break the identity once, by opening a
transparency group and shifting antialiasing. Prefer leaving the attribute off.

**Compare the markup, not only the pixels.** A pixel count on this renderer
cannot separate a real regression from jitter, so it has to be judged against a
noise floor — which means a difference the same size as the floor is invisible
to it. Dumping the rendered DOM of both builds and diffing it tag by tag is the
check that has actual resolution, and it found two things the pixel test had
been reporting intermittently or not at all:

- The clip had migrated from the `<image>` onto a wrapping `<g>` during a
  refactor. Filter-then-clip either way, equivalent on paper, and it measured
  11 px off the baseline on one run in five.
- Arriving at night **by toggling** left an empty `style=""` on the structure,
  because React had reconciled one `<image>` across the day branch's inline
  filter and cleared it. Loading straight into night never produced it. Keys on
  the two branches remount instead.

What the night DOM is now allowed to differ by, against `16b94a2`, is exactly
two things: the day scene's five `<defs>`, referenced nowhere — the harness
asserts the set of `url(#…)` actually referenced is identical — and the flex
wrapper that holds `BuildTag`, whose geometry is measured button by button.

### The sun and the moon

`SkyTrack.tsx` draws each body's path across the day and the body itself at the
current hour, with the moon in its true phase. It exists to put the **cause** of
the tide next to its effect, and it works because the chart's x axis is already
the hour of the day: the gap between where the two tracks peak _is_ the sun–moon
separation. Measured from the same ephemeris — culmination gaps of 0.5 h at new
moon, 6.4 h and 6.3 h at the quarters, 11.8 h at full. That gap opening and
closing is spring and neap, which the coefficient chips are already counting.

Things that were wrong the obvious way first:

- **This build of `suncalc` returns degrees, azimuth clockwise from north** —
  not the radians-from-south most references describe. Checked against geometry
  that cannot be argued with: solar-noon altitude at 50.18°N must be
  90 − lat ± 23.44 at the solstices, and it comes back 63.3° and 16.4° against
  a predicted 63.3° and 16.4°. If a bump ever flattens the arcs to a line, this
  is the first thing to re-check.
- **x is time, not direction, so occlusion means nothing.** The first version
  drew everything behind the structure "because that is the honest order", and
  hid the sun for most of the morning: 09:00 simply maps to an x the drawing
  occupies. So the two parts are layered for legibility instead — `SkyTracks`
  behind the structure (thin, long, context; in front they would be lines
  across the subject), `SkyBodies` in front (the thing you watch move).
- **Dots do not read as a path.** A dot every half hour read as dust against
  the sky gradient and the lattice. Each track is now one stroked path, faded at
  both ends so it asserts no horizon.
- **The casing is dark by day.** A pale one was tried first, by analogy with the
  tide curve's, and only fogged the amber — the sky and the steel are both pale.

The band runs from 10% to 44% of the plot (or to the horizon, if that is
higher). Not from the top, because both upper corners are HTML panels drawn
above the SVG; not to the horizon in FOU, where it sits at 4 m of 25 and would
sweep the sun across five sixths of the chart. Altitude 65° fills it: nothing
here gets near the zenith, and scaling to 90° flattened every arc.

The moon's lit shape is a semicircle plus a semi-ellipse of semi-axis
`r·cos(2π·phase)`, so its lit area is exactly `(1 − cos 2π·phase)/2` — which
matches suncalc's own `fraction` to 3×10⁻¹⁶ across a full lunation. The shape
is not approximately right, it is the illuminated fraction.

It uses `DIEPPE`, not `FORECAST_SITE`, so the sun's track starts and ends
exactly on the existing sunrise/sunset chips; the 29 km between them is under a
minute of sunrise. It is off for IRL, which brings its own sky.

**Hidden by default**, shown by the sun-and-moon button beside WC59. It is
an explanation rather than part of the reading, and someone opening the app to
check a window should see only what they came for. The About panel's wording
assumes this — it tells you the button _draws_ them — so change both together.

**Performance.** Each body's `<g>` carries `will-change: transform`. Without it
the sky cost 4.8 fps at the hardest setting (clock mode, 4 days/s, desktop:
53.9 against 58.7 off); with it, 0.6 — inside the noise. The bodies move every
frame over a structure drawn through SVG filters, and promoting them stops each
move re-rasterising what is under them. Same fix, same mechanism, as the water
group.

### Grading the structure

The night grade uses `feColorMatrix type="saturate"` plus a per-channel
`feComponentTransfer`, deliberately **not** a hand-mixed colour matrix. Mixing
channels rotates hues, which turned the red `23m` / `10m` / `0m` calibration
marks printed on the render olive — and those marks are the point of the
drawing. Desaturate and darken instead: red stays red, yellow goes khaki.

### Tokens

Scene colours live as plain CSS custom properties in `styles.css` (`:root` =
day, `.dark` = night). They are **not** registered with `@property`: an earlier
version did that to transition them so the toggle read as dusk falling, but the
transition froze at its start value going night→day and left the sky stuck on
night. Reliability beat the flourish.

The **day** sky and sea are deliberately low-chroma. The structure is the
subject and it is a high-chroma yellow; blue is that yellow's complement, so a
vivid sea and sky fight it for the eye instead of holding it. The separation
comes from the difference in saturation, not from the background shouting back —
so if the scene ever looks flat, lift its _lightness_ before reaching for
chroma. The tide band keeps slightly more colour than the sea it floats on,
because it is data rather than scenery.

`useTheme` persists the choice under `blo-theme` and follows the OS until the
user picks one. The inline script in `index.html` resolves the class before
first paint — keep the two in sync if you change the storage key or the rule.

Following `prefers-color-scheme` is **deliberate**: the app should open looking
like the machine it runs on, and the toggle is there for anyone who disagrees.
This has already been "fixed" once by mistake — most systems flip themselves to
dark in the evening, so from the outside the app looks like it is choosing a
theme by the hour, and that was read as a bug. It isn't. If it ever comes up
again, the thing to check is whether `blo-theme` is already set in that
browser: a stored choice wins over the OS, so the app can look stuck on a theme
when it is only obeying an earlier click.

Note the tide-curve fill closes on chart datum, not the bottom of the plot:
below datum the scene's sea already has it covered, and filling to the bottom
painted a second, lighter water over the deep water and washed the legs out.

## Icons

Every icon in `public/` is generated from `assets/icon-source.png` (500x500
RGBA). **Don't hand-edit the outputs** — change the source artwork and re-run:

```bash
npm run icons
```

A one-off: the generated files are committed and nothing in the build or CI
calls it. It shares `scripts/lib/png.mjs` with `npm run schema`, so both use the
same premultiplied area resampler.

It produces `favicon.ico` (16/32/48 embedded PNGs), `favicon-16x16.png`,
`favicon-32x32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` and
`og-image.png` (1200x630). `apple-touch-icon.png` is flattened onto white on
purpose — iOS composites home-screen icons on an opaque tile and renders
transparency badly. The rest keep their alpha channel.

`index.html` links them and `public/site.webmanifest` declares the 192/512 pair
for Android home screens. `og:image` must stay an **absolute** URL; social
crawlers don't resolve relative ones.

### The manifest decides how a tapped link opens

Two fields in `site.webmanifest` have nothing to do with icons and change what
happens when someone taps the link in WhatsApp:

- **`display`** is `browser`. With `standalone`, an Android phone that has ever
  added the site to its home screen installs a WebAPK, and that WebAPK then
  **captures every link to the domain** — so a tap in a chat opens a chromeless
  app window instead of a browser tab. `browser` keeps it a tab.
- **`orientation`** is `portrait`. It was `landscape`, which is the direct
  reason the app opened sideways and made people rotate the phone to read it.

The two interact in a way worth knowing: `orientation` is only honoured in
`standalone`/`fullscreen`, so with `display: browser` it does nothing and the
phone's own rotation setting wins — which is the behaviour we want. It stays set
purely for installs that already exist.

**A manifest change does not reach an installed WebAPK immediately.** Chrome
re-reads the manifest on its own schedule (roughly daily) and rebuilds the
WebAPK after that; until it does, the installed icon keeps the old display mode
and keeps capturing links. Removing the home-screen icon is the instant fix on a
given phone. If this ever looks like "the deploy didn't work", that is why.

## Control stack

`Controls.tsx` is the top-right column, in three groups, top to bottom, each a
step further from the reading itself — and a wider gap (8 px against 4) between
groups is what makes them read as three things rather than one column:

```
        [<]  [Oct 22, 2026]  [>]      WHEN   — the moment you are looking at
     [TEST] [Today] [▶ Time-lapse]           (playing: [Today] [⏸ Pause] [⏹ Stop]
                                              and the speed panel right under)

        [2.2m tether clamp works]      WHAT   — what is drawn on the chart
                   [WC59] [☀☾]

            [EN|FR]  [☾]  [ⓘ]         APP    — set once and left alone
```

It replaced a stack ordered by when each button was added — date, then
"Jump to today" beside the language switch, the preset, then WC59, day/night,
sun-and-moon and ⓘ in one row, the time-lapse at the foot. Things that were
wrong with that, and are the reasons for this order:

- **Today and the time-lapse were far apart, though both move you through
  time.** They now share the row under the date. It is also the one row with
  width to spare on a phone — below the view switcher (which ends at y 34) and
  above the tide column (which starts at y 96), it meets neither — so the TEST
  tag rides there too, and Pause / Stop take Time-lapse's place in it.
- **The speed panel opened at the foot of the stack**, away from the button
  that opened it. It now opens right under the transport; the two groups below
  make way. A control that appears somewhere other than where you pressed is a
  control you have to look for.
- **Two moon icons sat side by side doing different things** — day/night and
  the sun-and-moon layer. Day/night is an app setting and lives with the
  language and ⓘ; the layer lives with WC59, the other thing that adds to the
  drawing, and like it fills when it is on.
- **"Jump to today" is now "Today"**, the word every calendar uses for it.

The stack is no taller than it was: five rows idle, five plus the speed panel
playing, as before.

### Nothing may sit on anything

The widest row below y 96 is the 2.2 m preset (158 px); WC59 with the sky
button is about 100. On a phone the speed panel is the tightest: it now opens
beside the tide rows, so it is 176 px below 380 px of viewport (192 above),
with 4 px to spare around "10.0 days/s" beside Hours | Days.

The tide rows used to stretch to the forecast panel, which on a 🛑 day is
~198 px wide, and that is what ran them into the stack. They still stretch on
an ordinary day, so the two line up as they always did, but on a 🛑 day, and
on phones narrower than 370 px, they keep their own width (`flagged` in
`index.tsx`).

Measured, in both languages, idle, playing, paused and at the fast end of
Days, on a calm, a breezy (as wide as the panel gets without a 🛑) and a 🛑
day, at 1440x756, 390x844, 375x667 and 360x740, with and without the TEST
tag: **no control touches the view switcher, a tide row or the forecast
panel**, and no readout is truncated. `main` before this had up to 33 such
overlaps on a 🛑 day at 360 px, and 6 even on a calm one.

## Touch gestures (phones)

On a phone — `useTouchUI()`: `(hover: none) and (pointer: coarse)`, so not a
laptop with a touchscreen — a finger on the chart's empty ground does three
things, and a mouse does none of them:

- **left / right**: the next / previous day, as a carousel (below);
- **down**: the calendar, as a sheet from the top edge;
- **up**: the About panel, as a sheet from the bottom edge.

Each sheet goes back the way it came: drag it back towards its edge, tap the
dimmed chart behind it, or press the phone's **Back**. The date button and ⓘ
open the same sheets on a phone, so there is one calendar and one info page
however they are reached. On a mouse the popover and the centred dialog are
exactly as they were — the whole page's markup is identical to `main` once the
touch layer is set aside, at desktop size and at phone size alike.

### Built for control

`use-swipe.ts`. The rules, each there to stop something happening that the
user did not mean:

- **Nothing on touch-down.** A touch becomes a swipe only past 12 px, and only
  once one axis leads the other by 1.3× (a finger still diagonal at 36 px takes
  the larger). A mostly-vertical swipe never turns the day.
- **A hint says what letting go will do**, before it happens. Sideways, the
  incoming day carries its own name — "Wed, Nov 25 ›" on a chip just inside its
  midnight edge; down and up, a chip slides in from the edge the sheet will
  come from — "Calendar" from the top, "Info" from the bottom. Each fills in
  once the swipe has gone far enough (72 px across, 80 down or up). Slide back
  before letting go and it empties again and nothing happens. A short Android
  vibration marks the moment it fills; iOS has no vibration API, the chip is
  the signal there.
- **A flick commits early**, as on every phone: fast at the end, or fast
  throughout a gesture under 250 ms, over at least 36 px. The second rule is
  there because a browser that coalesces a quick swipe into two or three events
  leaves too few samples for the velocity to settle.
- **At the ends of the date range** there is no day to bring in: the chart
  barely gives (14 px) and no chip appears — "no further".
- **Never where a touch already does something**: buttons, the switches, the
  sliders, the EN|FR group, the video, any open dialog — and the red line's drag
  band and the speed panel, which carry `data-no-swipe`. The listeners are
  native, on the root, so they see the event before React and before any
  `stopPropagation`; that is why the exclusions are explicit rather than relying
  on handlers to stop it. A second finger cancels: a pinch is never a swipe.

It writes the transforms and the chips' style **directly**, not through React
state, which would re-render the whole chart on every pixel the finger moves.
React hears about a gesture twice: on touch-down, to draw the neighbouring days,
and when it lands.

### The day carousel

Sideways, the day under the finger moves with it **one for one**, and the next
(or previous) day is drawn beside it and comes in behind. Let go past the
commit point and the slide finishes (140–300 ms, by distance) and lands on that
day; short of it, it slides back. A first version only nudged the chart 24 px
and snapped it back, and on a phone that read as "nothing happened" even
though the date had turned — the day has to be seen arriving.

**What slides is the day, not the picture.** The structure, the sky and sea,
the metre grid, the red line with its grip and height chip, and WC59 stay put:
they are the same every day. What slides is everything drawn against the hour
— the night bands, the tide curve and its fill, the wave band, the extremes'
dots, the crossing times and duration chips, the hour labels, the sunrise /
sunset chips, the "now" marker, and with the sky on, the sun and moon. So the
night band runs straight across midnight from one day into the next, and the
curve joins at "24h | 0h" because the tide is continuous. A dashed line marks
midnight.

How, because the chart is layered and those things are not one group: the
night bands sit on the steel under the water veil, the curve over the grid, the
crossing chips inside the red line's group. Each of those layers is drawn
through `DaySlide`, which on a phone wraps it in a `data-day-slide` group
holding one page per day, offset by a plot width; `useSwipe` moves every such
group together. On a mouse `DaySlide` draws the layer for the selected day with
no wrapper at all, which is why the desktop markup is identical to before.

`useDayModel` computes one day's curve, sun times, forecast slice and
crossings. The selected day always has one; the neighbours get one only while a
finger is on the chart (`peek`, set on touch-down so they are drawn before the
finger has moved 12 px), and cost nothing otherwise. At rest the phone chart is
the selected day alone.

**Landing without a jump** is the part to keep. Pages are keyed by date, so
the page that slid in is the same DOM element that stays. When the slide ends,
`flushSync` commits the new date (and drops the neighbours), and only then are
the transforms cleared — all in one task, so the browser paints once: the new
day is current and at rest, in the same frame. Clearing the transform before
React had committed showed the old day for a frame: the snap-back again.
Measured frame by frame: the incoming page's left edge only ever moves left,
from where the finger left it to the plot's edge, and the date turns in the
frame it arrives, never before.

A swipe that starts while the last one is still sliding lands that one first,
so quick flicks chain day after day. The incoming day's chip sits above the
sunrise / sunset row (it covered the sunrise chip at mid-height in FOU).
Neighbour sky tracks get suffixed gradient ids — two pages with one id paint
with the first one's gradient.

Measured on the production build through SwiftShader, at 390x844, 375x667 and
360x740, day and night, FOU / BL / IRL, waves and sky on: 60 fps dragging and
landing, also with the time-lapse playing in Hours and in Days.

`usePlotSize` puts `touch-action: none` on the body. That is what keeps the
browser's own panning and Chrome's pull-to-refresh out of the way of the
downward swipe — keep it.

### The sheets

`Sheet.tsx`, on vaul directly: `ui/drawer` is bottom-only with its handle
hard-wired at the top, and `ui/*` is not edited by hand. vaul's body styling is
off, because the page already locks its own scroll. The calendar's day cells
are 44 px in the sheet (a fingertip) against 32 in the popover. The About text
scrolls inside its sheet, and dragging down only closes it once the text is
back at its top — vaul's rule — so reading never fights dismissing. The clip
carries `data-vaul-no-drag` so scrubbing it cannot drag the sheet away.

**Back.** Opening a sheet pushes a history entry with the same URL; Back pops it
and the pop closes the sheet (`useBackCloses`). Closed any other way, the entry
is popped for it, so history is back where it was and the next Back leaves the
page as it always did. Without this, Back from a sheet opened off a WhatsApp
link went straight back to the chat. The router sees the same location and
does nothing; the app's state — date, WC59, everything — survives it.

Two things that look like bugs and are not:

- **vaul ignores drags for 500 ms after a sheet opens**, so the opening swipe
  cannot carry on into closing it. A drag in that half-second does nothing;
  tapping outside or Back still work.
- **A test that freezes `Date` breaks the sheets' drag.** vaul times that lock
  with `new Date()`; frozen, the lock never ends. The harness clock starts at a
  fixed time and runs from there.

The About panel says how the gestures work, in both languages, but only on a
touch screen.

Verified with real touch sequences sent through CDP, on the production build
at 390x844 (and the TEST build): swipe left / right, the hint's label and armed
state mid-swipe, cancel by coming back, short-slow does nothing, a flick
commits, no swipe from the red line, a button, two fingers or the speed panel,
a tide row does work (nothing to tap there), every way of closing each sheet
including Back with the state kept and no reload, picking a day, the last day of
the range, French labels.

## About panel

`AboutDialog.tsx` is the ⓘ in the control stack: a short statement of what
the app is for, in English or French (see **Language**), plus the incident clip
that explains why the window matters. On a phone it opens as a sheet from the
bottom edge, the one the upward swipe pulls in (see **Touch gestures**). It closes the app row, after the
language switch and the day/night toggle (see **Control stack** above).

The clip is `src/assets/splash-zone-incident.mp4` (368x640, 33 s, 2.8 MB —
lighter than `fou.png`), imported directly and played by a plain `<video>`. It
is **not** declared with an aspect ratio: the file carries its own and the
browser uses it, so swapping the clip needs no numbers re-derived. The only
constraint is `max-h-[60dvh]`, which stops a portrait clip filling the panel.
`playsInline` is load-bearing — without it iOS hijacks the tap into its own
fullscreen player.

It was briefly embedded from Google Drive instead, and that is worth not
repeating:

- Drive's player folds its controls into a stacked column **in the middle of
  the picture** once the frame is narrow, and a phone dialog is only ~340px
  wide, so there is no width to give it. The iframe is cross-origin, so none of
  it can be styled from here.
- Before that it sat in an `aspect-video` box, where Drive letterboxed the
  portrait frame down to about a quarter of the width between two black bars.
- **A cross-origin iframe also swallows the Escape key.** Radix focuses the
  first tabbable child on open; with an iframe there, focus sat in Google's
  document, the keydown never reached our handler, and the dialog could not be
  closed from the keyboard at all. `onOpenAutoFocus` is still overridden to put
  focus on the panel — now mostly so the player does not take a focus ring, but
  keep it if a frame ever comes back.

Serving the file ourselves means the About panel costs no third-party request,
which was this repo's posture everywhere until the forecast arrived (below) —
that one is now the single outbound call the page makes.

### Terms of use

The panel ends with a disclaimer, and it is last on purpose: it is what should
still be in view when the panel is closed. It states that the app is a personal
project shared as-is, that the tide figures are **computed predictions and not
official data** (pointing at the SHOM for anything acted on), that the wave and
wind figures are a forecast rather than an observation, that the operational
decision belongs to the vessel's master and the crew, and that the tool carries
no warranty and its author no liability.

Keep the SHOM sentence and the "decision remains yours" sentence if the text is
ever shortened: a free, safety-adjacent tool's real protection is that nobody
could reasonably have taken it for an official source, and those two sentences
are what carry that. Note also what a disclaimer cannot do — it is not a
contract, and under French law liability for personal injury caused by one's own
fault cannot be signed away by a notice. The text reduces reliance; it does not
replace legal advice.

## Language

The `EN|FR` switch turns every word the app writes into French and back. All of
it lives in `src/lib/i18n.ts` — one object per language, `fr` typed as
`typeof en`, so a string added to one and forgotten in the other is a compile
error rather than a half-translated screen. Components read it through
`useT()`; `useLangState()` in `index.tsx` holds the choice and provides it.

Decisions worth keeping:

- **English is the app as it always was, element for element.** Checked by
  diffing the rendered DOM of the whole page and of the About panel against
  `main` with the switch taken out: identical. If you touch a string, keep the
  English side byte-for-byte unless you mean to change the English.
- **English until someone picks French, then French on that device.** Stored
  under `blo-lang` and read synchronously, so a French choice paints French on
  the first frame. It does **not** follow the browser's language the way the
  theme follows the OS: the app has always opened in English, and a screen
  changing language by itself is a surprise nobody asked for. If that is ever
  wanted, it is a one-line change in `useLangState`'s initialiser.
- **The way back is labelled in English.** Each button names its own
  language, so someone who cannot read French still finds the way out.
- **French numbers take a decimal comma** — heights, Hs, wind, speeds. The 🛑
  test still runs on `shown()`, before the comma, so it cannot drift.
- **French tide tables' words:** PM / BM for pleine mer / basse mer, the
  compass with O for ouest, "raf." for rafale, a non-breaking space before
  every colon and before %.
- **The About panel is two JSX bodies**, not dictionary strings: its sentences
  are wrapped around `<strong>`s, and a sentence cut at its emphasis stops being
  translatable as a sentence. Keep the two in step. The terms of use are a
  faithful translation, not an adaptation — the SHOM sentence and "toute
  décision opérationnelle vous appartient" carry the weight the **Terms of use**
  section describes, in both.
- **Field words stay English in French** — jacket, boat landing, splash zone,
  tether line, CTV — because that is what is said on site.
- **Three fittings were measured, not guessed.** shadcn's Calendar words its
  month dropdown in the _browser's_ language, not the locale it is given, so
  French passes its own formatter; English keeps shadcn's. "Arrêt", not
  "Arrêter": on a 375 px phone the longer word pushed Pause onto the tide
  column. "j/s", not "jours/s": "10,0 jours/s" overflowed the speed readout at
  the fast end of Days.

Not translated, on purpose: times and durations ("03h35", "2h59") and axis
labels ("5m", "10h") already read the same in French; FOU / BL / IRL and WC59
are names; the `23m`, `10m` and "Tether line clamp" marks are printed in the
drawings themselves; and the page's static `<meta>` description stays English,
because crawlers read it before any script runs.

Verified in a browser on the production build, in both languages, at 1440x756,
390x844 and 375x667, idle, playing, paused and at the fast end of Days, with and
without the TEST tag: no English word left on any French surface (main screen,
hover, sun and moon titles, calendar, time-lapse, About), and no control the
French layout puts on anything the English one does not.

## Forecast panel

`ForecastPanel.tsx` shows wave and wind for the selected day, under the tide
extremes in the top-left column. Three lines, because it sits over the drawing
and the drawing is what is being read; the detail lives in `title` attributes.

**This is the only network call the app makes.** Everything else — tides, sun
times, the whole scene — is computed locally or served from our own origin, and
should stay that way. `src/lib/tides.ts` in particular must remain free of
network calls. A forecast cannot be computed offline, so it is the exception,
and it is written to fail quietly: react-query caches it for 30 minutes, retries
once, and the panel renders "Forecast unavailable" rather than taking the page
down.

Source is Open-Meteo — free, no API key, CORS-enabled, which is the combination
that makes it usable from a static site with no server and no secret to hide.
Two endpoints, both asked in `Europe/Paris`: the marine API for `wave_height`
and `wave_period`, the forecast API for `wind_speed_10m`, `wind_gusts_10m` and
`wind_direction_10m` with `wind_speed_unit=ms`.

### Everything here is the 08:00–18:00 peak

This is the part to understand before touching the module. Every figure the
panel shows is the worst hour between `WORK_START_H` and `WORK_END_H`
**inclusive**, and nothing outside it.

It used to read Open-Meteo's `daily=` aggregates, and those cover 24 h. A swell
that peaked at 03:00 and had died by breakfast still set the number a crew read
at 08:00 and planned around, so the panel ran consistently rougher than the sea
anyone met — the worst way for a safety-adjacent number to be wrong, because it
cries wolf until it is ignored. **Don't go back to `daily=`.** Hourly series
plus an explicit window is the only way to answer "what will it be like while we
are out there".

Two consequences worth keeping:

- The timezone is load-bearing in a way it was not before. Asked in UTC, "08:00"
  would be 09:00 or 10:00 local depending on the season. The hourly timestamps
  come back as naive local strings (`2026-09-23T14:00`) and `parseHours` splits
  them **textually** on purpose — parsing them into `Date` would re-interpret
  them in the viewer's zone and shift the window for anyone outside France.
- The period and the wind direction are read at the hour of their own peak
  rather than averaged, so they describe one real moment instead of a blend of
  eleven. `peakByDay` returns the hour alongside the value for exactly that.

The window is on screen ("Peak 08:00–18:00"), not only in a tooltip: a number
whose span you have to guess is worse than no number.

Two numbers deserve care:

- **Hs** is the _significant_ wave height of the roughest hour in the window,
  straight from the model.
- **Hmax** is **derived, not forecast**: `1.86 × Hs`. Hs is the mean of the
  highest third, not a ceiling, and the wave that reaches someone on the ladder
  is the big one. For Rayleigh-distributed heights over N waves the ratio is
  `0.5·√(2·ln N)`, and N ≈ 1000 waves in a three-hour sea state gives 1.86. The
  UI shows it as `max ~x.x m` and says so in its tooltip. Don't present it as a
  modelled value.

Wind is in **m/s**, not knots.

### The 🛑 marks

A row leads with a 🛑 when the window's peak reaches its threshold:
`HS_ALERT_M` (1.5 m) for waves, `WIND_ALERT_MS` (12 m/s) for wind. Both live in
`forecast.ts` beside the window they are read over, because they describe the
same thing — what the working day looks like, not what the calendar day does.

Two decisions worth keeping:

- **The test is on the printed number, not the raw one.** Both go through
  `shown()`, the single `toFixed(1)` in the module, so they cannot drift apart.
  Testing the raw value instead would let an Hs of 1.46 print "1.5 m" with no
  mark beside it, which reads as a bug at a glance; and of the two ways to be
  wrong about a safety-adjacent number, flagging the hair-under is the right
  one.
- **Gusts do not raise the wind mark.** The threshold is on sustained wind, the
  figure the row leads with. The gust sits next to it and is routinely a few
  m/s higher, so a day at 10.1 m/s gusting 12.5 is **not** marked. If that is
  ever wrong it is a product decision rather than a bug — change `windIsHigh`,
  not the panel.

It is an emoji and not a lucide icon on purpose. Every icon on this panel is the
same muted grey as the text it sits in, which is right for a label and wrong for
a warning; colour is the only thing that carries at arm's length on a wet deck
at 13 px. It is also why the mark goes _before_ the icon rather than after the
number — it has to be the first thing in the row, not a footnote to it.

The mark flags a forecast. It does not make the call: that belongs to the crew
and to the vessel's own limits, which this app does not know.

### The wave band

It is **on by default**, and the **Waves on chart** switch at the foot of the
forecast panel turns it off. Unlike the sky, which explains the tide, the waves
change the answer — how long the water really stays below a height — so they
are part of the reading, not an aside; the About text assumes this, so change
both together. With no forecast for the day (past the week, or the service
down) there is nothing to draw and the chart is the tide's alone.

On, the chart gets a band around the tide curve from `tide − crest` to
`tide + crest`, hour by hour, with its upper edge stroked: the highest the
water is estimated to reach.
`crestAbove(hs) = hs × 1.86 × 0.5`, i.e. **half** of Hmax.

**Half, not the whole wave — this is the part to get right.** A wave's height is
trough to crest, and the trough sits below the tide level, not on it. So the
surface climbs to the tide plus half the wave and drops to the tide minus half.
Adding the full Hmax to the tide is the intuitive reading, it was the first
suggestion for this feature, and it doubles the answer. `CREST_OVER_H` is 0.5,
linear wave theory, and the comment on it says what it is not: real crests stand
somewhat higher than troughs fall, and run-up and spray on the legs reach higher
still. It is applied to the three-hour Hmax, which leans the other way, so the
two approximations partly offset — but the line is an estimate of the free
surface, not a ceiling, and the About panel says so.

It is a band rather than one line above the curve because a single line invites
reading it as where the water _sits_. Drawn in two layers like the sky: the fill
under the tide curve, so the measured tide stays on top, and the crest over it.

Details worth keeping:

- **It needs the hourly series.** The panel only ever needed the window's peak,
  so `DayForecast` now also carries `waveHsByHour` — 24 values, the whole day,
  because the chart shows all 24 hours. `hsAtHour` interpolates linearly and
  returns null if either neighbouring hour is missing; the band then breaks
  rather than bridging, because a gap saying "no forecast here" is true and a
  bridge would draw a sea state the model never gave.
- **The switch lives in the forecast panel, not the control stack.** That is
  where the numbers it draws are, it costs the stack nothing, and it cannot
  exist without them: no forecast for the day (past the week, or the service
  down) means no wave row and so no switch — exactly when there is no band. The
  choice is kept, so scanning back into the forecast window brings the band
  back.
- **It is a switch with words, because an icon was not enough.** It started
  as the wave row's own icon, made clickable — and nobody could tell, because
  every icon on that panel is a label. A track-and-thumb with "Waves on chart"
  beside it says both that it can be pressed and what pressing it does, in
  either state, without a tooltip, which a phone does not have. It sits under
  a rule so it reads as a control rather than a fourth figure; it costs the
  panel one row and no width (163 px at every viewport measured). The wave
  row's icon turns the crest colour while the band is on, so the row reads as
  its legend. An `after:` inset grows the target to 26 px.
- **The number at a given hour** comes from the hover tooltip on desktop
  ("waves ≈ x m") and, where there is no hover, from a second chip on the now
  marker above the tide chip — which also rides the time-lapse clock.
- `index.tsx` calls `useForecast` itself for the series. Same react-query key as
  the panel, so it is a cache read, not a second request.

Verified with a mocked sea building to Hs 1.4 m at 14:00: crest − tide = 0.93 ×
Hs to the centimetre at 09:00, 14:00 and 20:00, and at the peak hour the band's
full height (2.60 m) is the panel's own "max ~2.6 m". Two missing hours split
the band into two runs. 60 fps at 4 days/s with it on.

**With the band on, the red line is read against the crest.** Its crossing
times, its daytime durations and the stretches it underlines are computed
against `tide + crest` (`levelAt` in `index.tsx`), not the tide — so they say
when the biggest waves clear the height, which is shorter, and the true answer
for wave-sensitive work. This was asked for: it changes what a number crews
already read means, so the duration chips that are crest-based say so — a
small wave inside the chip and a ring in `--wave-crest`. A chip without them is
the tide's.

Two rules hold it together:

- **Only on a fully covered day.** `waveAdjusted` needs all 24 hourly values. A
  level that is the crest in some hours and the bare tide in others jumps where
  the forecast stops, and the jump reads as a crossing nobody could meet. With
  a gap the band still draws (broken), but the line falls back to the tide and
  its chips lose the mark.
- **The line itself still follows the tide** in the clock time-lapse.
  `targetHeight` is the height being tested, not the water; only what it is
  compared against changes.

Verified with mocked forecasts: at every crossing the hover reads the crest at
exactly the line's height; every crest-based stretch lies inside a tide one;
turning the band off restores the tide's chips text for text; a day with two
missing hours keeps the tide's chips unmarked. With the band off, the chart's
SVG markup is identical to the build before this existed.

`FORECAST_SITE` in `lib/forecast.ts` is **not** the tide reference, and the gap
between them is the whole point. Tides stay on Dieppe because that is the
harmonic station; the structure is at 50°10'46.9"N 1°10'21.1"E — **29 km NNE of
Dieppe port**, in open Channel. Significant height in a sheltered harbour and
significant height 29 km offshore are different numbers, and it is the second
that decides whether anyone goes down.

That distance is not academic. The panel first shipped against an approximate
offshore point which turned out to be 17 km from the real one, and wore an
"approx. position" chip for exactly that reason. `FORECAST_SITE.exact` drives
that chip: if the coordinates are ever replaced by a guess again, set it back to
`false` rather than letting the panel imply a precision it does not have.

The app's date range runs to 2028 but the model only runs about a week, so the
panel says "Forecast covers 7 days" for anything beyond it. `outOfRange` is
deliberately false while loading: claiming a date is past the window before
anything has come back would be a lie that then corrects itself on screen.

Response parsing trusts nothing. Open-Meteo returns parallel arrays, and a
missing or short one yields nulls for that field rather than throwing, so an
endpoint changing shape degrades the panel instead of blanking the app. A day
that comes back only partly covered is counted (`hoursCovered`) and the tooltips
say so, because a window filled by four hours must not read like one filled by
eleven.

There is **no test runner in this repo** — no vitest, no `npm test`. The
malformed-response path, the window arithmetic and its inclusive edges are
checked by driving the production build in a real browser with Playwright and
`page.route()` mocks. That is also the only way they _can_ be checked here: the
sandbox these sessions run in denies every weather host at the egress proxy, so
the live response has never been seen from inside one. If you change a field
name, you are changing something no automated check in the repo covers — load
the real site and look.

## Time-lapse

`use-time-lapse.ts` is a clock, not an animation: it accumulates real elapsed
time into `animT` (hours since local midnight) and rolls the selected date over
at 24. `animT` drives the dashed marker and the red height line; the tide curve
itself is just redrawn for whatever day is selected.

### Two modes, one clock

`animMode` picks what the time-lapse moves:

- **`clock`** ("Hours") runs the hours of a day. The water climbs and falls and
  the red line follows it. This is the original time-lapse, unchanged.
- **`days`** ("Days") runs the calendar and **holds the water where you left
  it**. The line does not move; the curve under it is redrawn for each new day,
  and so are its crossings. That answers the other question a crew has — not
  "what does the water do today" but "which days give me this height, and
  when" — so freezing the level is the feature, not a simplification.

The arithmetic is deliberately the _same clock_ in both: day mode still
accumulates simulated hours and still rolls the date on the same `while` loop.
Only two things differ, and keeping it to two is what stops this becoming a
second animation engine to maintain:

- the speed range (`SPEED_RANGE`): 12 s/day to 0.25 s/day for clock, 1 s/day to
  0.1 s/day for days;
- whether the UI reads `animT` at all. `clockDriven` (= active **and** clock
  mode) gates the height effect and the marker in `index.tsx`; day mode leaves
  both alone.

Two details that are load-bearing:

- **Day mode does not publish `animT` to React.** Nothing on screen reads it
  there, so calling `setAnimT` every frame would re-render the whole plot sixty
  times a second to draw the same picture. The date change is the render. This
  is why day mode measures _faster_ than clock mode rather than slower.
- **The mode is read from a ref inside the loop**, like the speed, so switching
  mid-run picks up on the next frame instead of restarting. That is worth
  having on its own: run the water to the height you care about, then switch to
  Days, and it freezes there and scans the calendar from it.

`MAX_FRAME_S` no longer guarantees one midnight per frame in day mode — at
10 days/s a clamped frame is a full 24 h and can cross two. The rollover was
already a loop rather than a subtraction, so this costs nothing; the old comment
claiming one midnight was simply corrected.

Measured on the production build, desktop and phone width: **60 fps in both
modes at both ends of the slider**, with and without the WC59 overlay.

Speed is adjustable from **12 s per simulated day** (the rate it always ran at,
and still the default) to **0.25 s** — four days a second. The fast end is not
the slow end with the patience removed, it answers a different question: at four
days a second a single day is a blur but the _envelope_ is not, and you watch
the range swell and collapse across springs and neaps. That is the thing a
column of coefficients states and no single day's graph ever shows.

Three things in there are load-bearing:

- **The slider is logarithmic.** Linear over a 48× range puts the whole legible
  half of the scale in the last few percent of the travel. `posToSecPerDay` is
  geometric, so equal distances are equal _ratios_.
- **The loop reads the rate from a ref**, never from the effect's dependency
  array. Taking `secPerDay` as a dependency would tear down and rebuild the rAF
  loop on every pixel the thumb moves. Through a ref the running clock picks up
  the new rate on its next frame, so dragging never interrupts playback.
- **`MAX_FRAME_S` clamps `dt`.** requestAnimationFrame stops in a hidden tab, so
  the first frame back carries the whole absence with it — at four days a second
  half a minute in another tab is four months of tide in one step. Clamped, the
  time-lapse resumes where you left it. The clamp also keeps any single frame
  under one day at top speed, and the rollover is a `while` loop rather than one
  subtraction so a stutter that does span a day cannot leave the clock past
  midnight with the marker off the right-hand edge.

Measured on the production build in Chromium: 60 fps at every speed, with and
without the WC59 overlay. `crossings` re-runs 2880 tide evaluations on each
frame while the line tracks the water and that is still not the bottleneck, so
don't optimise it on suspicion — measure first.

## Deployment

Push to `main` → `.github/workflows/deploy.yml` runs lint + build and publishes
`dist/` to GitHub Pages. Nothing else to do; there is no deploy token or
third-party account involved.

### The offline switch

**While `hors-ligne.html` exists at the repo root, the site is offline.** The
deploy still lints and builds everything, then its last build step replaces
the whole artifact with that one page — as `index.html` and `404.html`, so the
root, `/test/`, `/3D/`, `/3D/test/` and any other address all show it. Delete
the file on `main` and the next deploy publishes the full site again; nothing
else was changed to take it down.

The page is **entirely blank**, and white even in dark mode (`color-scheme:
light`, `#fff` on `html` and `body`): no text, no image, no script, an empty
title and no tab icon. All it keeps is the invisible part — doctype, charset,
viewport, noindex — and the HTML comments that explain the switch. The step
checks this before publishing and fails the deploy if the page would show
anything: a non-empty body or title once comments are stripped, or any
`script`, `img`, `svg`, `link` and the like. It publishes `CNAME` beside the
page and nothing else.

It is a file in the repo rather than turning Pages off in Settings because
that would also drop the custom domain, which then has to be re-entered and
its HTTPS certificate re-issued. If a pushed change seems not to reach the
site, check for this file first.

### The /test/ sub-site

`https://boatlandingometer.info/test/` is a second copy of the app, built from
a work branch, for trying something out without touching what the crews use.

The two are published **together, by the same run on `main`**, and that is
forced rather than chosen. With Actions as the Pages source the whole site is
one artifact and each deployment replaces the previous one wholesale — there is
no publishing a sub-directory on its own without wiping everything else — and
the `github-pages` environment only accepts deployments from `main`. So the
workflow checks out the branch named by `TEST_REF`, builds it with
`VITE_BASE=/test/` and `VITE_BUILD_LABEL=TEST`, and folds the result into
`dist/test/`.

**Pushing to the test branch does not update `/test/`.** Re-run the workflow
(Actions → Deploy to GitHub Pages → Run workflow) to pick up its new head; the
input lets you point at a different branch, or type `none` to publish the root
alone.

Two guard rails, both because the root is what people rely on:

- Every `/test/` step is `continue-on-error`. A broken test branch logs a
  warning and the root is published as usual. The cost is that `/test/`
  disappears from that deployment rather than keeping its old content — it
  cannot keep it, because the artifact is all-or-nothing.
- The workflow fingerprints `dist/` before folding `/test/` in and **fails the
  deploy** if any root file's hash moved. Adding a sub-directory cannot change
  a root file, which is exactly why the assertion is cheap and worth having.

`VITE_BUILD_LABEL` is what marks a build as not-the-live-site: the Vite plugin
adds `<meta name="robots" content="noindex, nofollow">` and prefixes the title,
`BuildBadge` draws an amber ring round the viewport, and `BuildTag` puts the
word itself in the control stack next to "Today". Unset — which the
root build always leaves it — none of that exists in the output.

The tag is **in the flow, not over it**, and that is the second attempt. The
first pinned vertical tabs to the viewport edges at 30% height, which was
checked at one viewport and turned out to cover the forecast panel at
1440x756, the fourth tide row at 375x667, and the right-hand end of the
time-lapse speed slider — its readout with it. There is no fixed offset that
is free at every viewport in both the idle and the playing layouts, because
every edge of this UI already has a control pinned to it. Taking space in a
row that has some is the only arrangement that cannot cover anything; the ring
is what carries the signal.

noindex is in the HTML rather than a `robots.txt` on purpose. robots.txt only
works at the site root, so it would mean editing the root build to describe a
sub-site; and `Disallow` only stops crawling, not indexing — a disallowed URL
can still be listed from a link elsewhere. The meta tag is the thing that
actually keeps a page out of the index.

## Working on this repo from anywhere

Everything needed lives in the repo: `npm ci && npm run dev` on a cold clone is
the whole setup, and every generator (`stations`, `schema`, `icons`) is plain
Node. Nothing depends on a particular machine or OS — an earlier icon script was
PowerShell-only and was ported for exactly that reason. Keep it that way: if you
add tooling, make it Node, or make the build not need it.

There is no local state to carry around either. The deploy runs in GitHub
Actions, so pushing to `main` is the whole release; a session in a browser can
do everything a session on a laptop can.

## Layout notes

- `src/routes/index.tsx` is the whole UI (one route). It is large by design.
- `src/assets/fou.png` and `bl.png` are **cut out** (transparent background) so
  the sky shows through the lattice. They are generated from the white-matted
  originals in `assets/*-source.png` by `npm run schema` — edit the sources, not
  the outputs. `irl.png` is a real photo and is left alone.
- **The sign on the FOU platform reads `FOU`** — repainted in
  `assets/fou-source.png`; the render came with `A04` (it is in git history
  before the repaint). The letters were matched to A04 rather than chosen: the
  same flat grey `(67,68,66)` on brown `(172,115,73)`, the same 1 px black
  contour, cap height (rows 2–148), baseline and stroke weight (stems 11–12 px,
  bars 16–18 px), in FreeSans, the best of three sans fits to A04. F, O and U
  are wider letters than A, 0 and 4 — at A04's proportions FOU is 229 px on a
  219 px sign — so it is condensed to fit and its stems grown back to A04's
  weight. The rail that crosses the sign is drawn over the letters, as before.
  Only pixels inside the sign changed, in the source and in `fou.png`.
- `src/lib/views.ts` defines the FOU / BL / IRL background schemas and the WC59
  vessel overlay, with the pixel geometry that maps water height to screen
  position. Changing an image means re-deriving those numbers.
- `src/components/ui/*` is untouched shadcn — don't hand-edit, regenerate.
- Line endings are forced to LF by `.gitattributes`; without it, a Windows
  checkout with `core.autocrlf=true` makes Prettier flag every line.
