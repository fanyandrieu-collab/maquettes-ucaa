# Site de l'UCAA (hors Wix)

Site statique : des fichiers HTML et des fichiers de contenu, sans abonnement.
Le bureau de l'UCAA modifie le contenu seul dans l'espace bureau (`/admin`).

## Ce qu'il y a dans le dossier

| Dossier ou fichier | Rôle |
|---|---|
| `index.html` | Version **institutionnelle** (maquette V3 « sage ») |
| `survol/index.html` | Version **survol 3D** (maquette V4 « fun ») |
| `contenu/*.json` | Le contenu : adhérents, événements, actualités, albums, coordonnées. Les deux versions lisent les mêmes fichiers. |
| `admin/` | L'espace bureau (Decap CMS) : `config.yml` décrit les formulaires |
| `images/uploads/` | Les photos et logos envoyés par le bureau |

Une fois la formule choisie par l'UCAA, on garde une seule version :
- formule A (institutionnelle) : supprimer le dossier `survol/` ;
- formule B (survol 3D) : remplacer `index.html` par `survol/index.html`, puis dans ce fichier remplacer `data-base="../"` par `data-base=""`.

## Mise en ligne (gratuite)

1. **GitHub** : créer une organisation GitHub au nom de l'UCAA (gratuit), puis un dépôt `site-ucaa` dedans, et y déposer tout le dossier.
   Le dépôt doit être **public** pour GitHub Pages gratuit. Rien de secret dedans : ce sont les textes et photos du site.
2. **Hébergement**, au choix :
   - **GitHub Pages** : Settings › Pages › Source « Deploy from a branch », branche `main`, dossier `/ (root)`.
   - ou **Netlify** (offre gratuite) : « Add new site » › « Import from GitHub », sans commande de build, dossier publié `/`.
3. **Nom de domaine** : brancher `ucaarzon.fr` (ou autre) dans les réglages Pages ou Netlify. Seul coût : le domaine, environ 10 à 20 € par an.

## Espace bureau (connexion par e-mail)

1. Créer un compte gratuit sur DecapBridge (https://decapbridge.com) : gratuit jusqu'à 3 sites et 10 personnes par site.
2. « Add site » : choisir GitHub, indiquer `organisation/site-ucaa`, un jeton d'accès GitHub au dépôt, et l'adresse `https://<le-site>/admin/index.html`. Choisir « PKCE » pour permettre la connexion Google.
3. Copier le bloc `backend:` du `config.yml` que donne DecapBridge à la place de celui de `admin/config.yml`.
4. Inviter les membres du bureau et l'alternante (onglet « Manage collaborators ») : ils reçoivent un e-mail et choisissent leur mot de passe.

Chaque enregistrement dans l'espace bureau crée une version dans GitHub : le site se met à jour en une à deux minutes, et on peut toujours revenir en arrière.

## Adhésion et cotisation

- Par défaut : texte « cotisation par chèque » (modifiable dans l'espace bureau, rubrique « Coordonnées, adhésion et photos de fond »).
- Option paiement en ligne : l'UCAA crée sa campagne d'adhésion sur HelloAsso (gratuit pour l'association), puis colle le lien dans cette même rubrique. Le bouton « Payer ma cotisation en ligne » apparaît tout seul.

## Formulaire de contact

Le formulaire ouvre la messagerie du visiteur avec le message prêt à partir, vers l'e-mail de l'UCAA. Aucun service tiers.

## Pour Fanny (SAV)

- Aperçu en local : dans ce dossier, `python3 -m http.server`, puis ouvrir http://localhost:8000 (les fichiers ne s'affichent pas en double-cliquant, il faut un petit serveur).
- Les textes fixes (« Qui sommes-nous ? », missions, histoire) sont dans `index.html` : ils se modifient dans le code ou directement sur GitHub (bouton crayon).
- Les contenus d'exemple viennent des anciennes maquettes Wix (aucune donnée réelle n'y avait été saisie).
