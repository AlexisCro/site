# site

Contenu et déploiement de mon site photo, construit avec le squelette [blog-theme](https://github.com/AlexisCro/blog-theme).

Site publié : https://alexiscro.github.io/site/

## Organisation

| Chemin | Contenu |
|---|---|
| `hugo.yaml` | Configuration Hugo (URL publique, langue, thème). |
| `data/site.yaml` | Titre, description, code GoatCounter. |
| `data/theme.yaml` | Couleurs et polices. |
| `.pages.yml` | Configuration de l'espace administrateur (Pages CMS). |
| `assets/images/` | Photos envoyées depuis le CMS (exports web uniquement, jamais les originaux). |
| `content/` | Pages et contenu des modules. |
| `themes/blog-theme/` | Le squelette, en sous-module git figé sur une version. |
| `.github/workflows/deploy.yml` | Build, vérification et déploiement sur GitHub Pages. |

## Travailler en local

Prérequis : `brew install hugo htmltest` (Hugo 0.170.1 ou plus récent).

```sh
git clone --recurse-submodules git@github.com:AlexisCro/site.git
cd site
hugo server
```

Le site est servi sur http://localhost:1313/site/.

Vérification complète, comme la CI :

```sh
hugo --gc --minify --panicOnWarning --baseURL / --destination public-check
htmltest -c .htmltest.yml
hugo --gc --minify --panicOnWarning
```

## Publier

Tout commit sur `main` (depuis git ou depuis Pages CMS) construit et déploie le site en 1 à 2 minutes. Les pull requests sont construites et vérifiées sans être déployées.

## Espace administrateur (Pages CMS)

1. Aller sur https://app.pagescms.org et se connecter avec GitHub.
2. Installer l'application GitHub Pages CMS sur le dépôt `site` quand c'est demandé, puis ouvrir le projet.
3. Le menu reprend `.pages.yml` : **Réglages du site**, **Apparence**, **Prestations** (réglages du module et liste des prestations).
4. Chaque enregistrement crée un commit sur `main` : le site est à jour 1 à 2 minutes plus tard.

Inviter quelqu'un sans compte GitHub : dans le projet, **Collaborators → Invite collaborator**, saisir son adresse email. La personne se connecte ensuite avec cette adresse.

Activer un module : dans ses réglages, **État du module : Actif**. Il apparaît dans la navbar dès qu'il contient au moins une page qui n'est pas en brouillon.

`.pages.yml` est copié depuis `exampleSite/.pages.yml` du squelette : le réaligner à chaque montée de version du squelette.

## Mettre à jour le squelette

Dependabot propose une pull request quand le squelette évolue. À la main :

```sh
git -C themes/blog-theme fetch --tags
git -C themes/blog-theme checkout v0.2.0   # la version voulue
git add themes/blog-theme
git commit -m "Squelette v0.2.0"
```

## Mise en place (une seule fois)

À faire par le propriétaire du dépôt (droits admin) :

1. **Settings → Pages → Build and deployment → Source : « GitHub Actions »**.
2. Relancer le workflow « Déploiement » (onglet Actions → Run workflow) si le premier push a eu lieu avant ce réglage.

## Brancher un nom de domaine

Quand le domaine est acheté (exemple : `monsite.fr`) :

1. **Vérifier le domaine** dans GitHub (protège contre la prise de contrôle du domaine) : avatar → Settings → Pages → Add a domain, puis ajouter chez le registrar l'enregistrement TXT indiqué (`_github-pages-challenge-alexiscro.monsite.fr`).
2. **DNS** chez le registrar :
   - domaine nu `monsite.fr` : 4 enregistrements `A` vers `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (et `AAAA` vers `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`) ;
   - `www.monsite.fr` : `CNAME` vers `alexiscro.github.io`.
3. **Settings → Pages → Custom domain** : `monsite.fr`, puis cocher **Enforce HTTPS** une fois le certificat émis.
4. Dans `hugo.yaml`, remplacer `baseURL` par `https://monsite.fr/` et commiter.
