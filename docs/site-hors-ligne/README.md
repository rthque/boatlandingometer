# Site hors ligne

Demande de décembre 2026 : mettre tout le site hors ligne pour le moment. Sont
concernés le site des marées à la racine, `/3D/`, `/3D/test/`, les
redirections `/3d/` et `/test/`.

## Ce qui change

- Le workflow `deploy.yml` construit et contrôle le site comme avant (lint,
  build, `/test/`, empreinte de la racine). Juste avant la publication, une
  étape remplace `dist/` par la page `offline/` seule. Cette étape ne tourne
  que si la variable `SITE_OFFLINE` vaut `"true"`.
- `offline/index.html` et `offline/404.html` sont la même page : « Le site est
  hors ligne pour le moment », en français et en anglais, avec `noindex`.
  GitHub Pages sert le `404.html` pour toute autre adresse, donc chaque
  ancienne adresse tombe sur cette page.
- Rien d'autre ne change :
  - le réglage Pages et son domaine personnalisé ;
  - le DNS ;
  - les fichiers du site, le coffre 3D et l'archive `source-3d/` ;
  - le workflow de rotation du mot de passe.

## Ce que ça ne fait pas

- Le dépôt reste public. Son contenu reste lisible sur GitHub, comme avant : le
  code du site des marées en clair, la 3D chiffrée. Pour le cacher aussi, il
  faut passer le dépôt en privé dans les réglages GitHub. Avec un compte
  gratuit, GitHub Pages ne publie plus rien depuis un dépôt privé.
- Les navigateurs et le cache de GitHub Pages peuvent encore montrer
  l'ancienne version quelques minutes après la publication.

## Remettre en ligne

Au choix :

- passer `SITE_OFFLINE` à `"false"` dans `.github/workflows/deploy.yml` ;
- ou annuler cette PR avec **Revert** sur GitHub.

Puis fusionner sur `main`. Le workflow republie alors le site complet, tel qu'il
est sur `main`.
