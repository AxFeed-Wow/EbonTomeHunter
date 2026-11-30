# Versions, installation, publication sur GitHub

Dépôt : https://github.com/AxFeed-Wow/EbonTomeHunter (auteur affiché : AxFeed-Wow, licence MIT).
La présentation (README bilingue, CONTRIBUTING, SECURITY, modèles d'issues et de PR, CI) suit celle
d'AxFeed-Wow/EbonholdAddonManager.

## Qui reçoit quoi

- **Ebonhold Addon Manager** (le logiciel de l'utilisateur, AxFeed-Wow/EbonholdAddonManager) installe
  et met à jour l'addon depuis la **branche `main`**, pas depuis les releases :
  - il lit le `## Version` de `EbonTomeHunter/EbonTomeHunter.toc` sur `main` et ne propose une mise à
    jour que si cette version diffère de celle installée ;
  - il télécharge l'archive de la branche (`archive/refs/heads/main.zip`), y trouve
    `EbonTomeHunter/EbonTomeHunter.toc` et copie **tout** le dossier `EbonTomeHunter/` ;
  - `EbonTomeHunter/tests/` est exclu de cette archive par `.gitattributes` (`export-ignore`) ;
  - sa fiche montre comme **description la première ligne de texte du README après le titre**
    (une seule ligne ; markdown retiré ; badges, séparateurs et lignes de moins de 10 caractères
    sautés), l'auteur du `## Author` du `.toc` et la licence trouvée dans le README. La phrase
    d'accroche doit donc rester juste sous `# EbonTomeHunter`, **sur une seule ligne**, avant
    « English | Français », et courte (~150 caractères : la fiche en montre deux lignes).

  Donc **`main` = ce que reçoivent les joueurs**. Un changement poussé sur `main` sans montée de
  version n'est pas proposé en mise à jour, mais arrive dans toute nouvelle installation : on
  travaille sur une branche et on fusionne dans `main` avec la montée de version.
- **Installation à la main** : le zip de la release, construit par `tools/package.py` (dossier
  `EbonTomeHunter/` sans `tests/`, avec `LICENSE.txt`).

## Numéro de version

Versionnage sémantique `MAJEUR.MINEUR.CORRECTIF` :
- **MAJEUR** : changement incompatible (sauvegardes renommées, format réseau ou de partage cassé,
  commandes renommées). Exemple : la 2.0.0, qui renomme l'addon.
- **MINEUR** : nouvelle fonctionnalité.
- **CORRECTIF** : corrections.

La version s'écrit à **deux endroits** : `EbonTomeHunter/Core.lua` (`ns.version = "x.y.z"`) et
`EbonTomeHunter/EbonTomeHunter.toc` (`## Version: x.y.z`). `tools/package.py` refuse s'ils diffèrent.
Chaque version a son entrée en haut de `CHANGELOG.md` : `## x.y.z — AAAA-MM-JJ`, puis les changements
en français. **Notes de la release** : l'utilisateur les veut en anglais ET en français, rédigées
pour les joueurs (pas une liste de commits). Les écrire dans `.github/release-notes/x.y.z.md`
(modèle : `2.1.0.md`) ; sans ce fichier, le workflow reprend l'entrée du CHANGELOG.

## Livrer une version

Toujours sur demande explicite de l'utilisateur (pousser sur `main` = livrer aux joueurs).

1. Sur une branche : les changements, `python tools/check.py` → ALL CHECKS PASSED, la version montée
   aux deux endroits, l'entrée du CHANGELOG.
2. Fusionner dans `main` (pull request, ou push direct pour un petit correctif) et vérifier que le
   workflow `Check` est vert : `gh run list --limit 3`.
3. `git tag vX.Y.Z` puis `git push origin vX.Y.Z`. Le workflow `Release` :
   - relance les contrôles ;
   - vérifie que le tag correspond au `## Version` du `.toc` ;
   - construit `EbonTomeHunter-X.Y.Z.zip` et son `.sha256` ;
   - crée la release avec l'entrée du CHANGELOG comme notes.
4. Vérifier : `gh run watch`, puis `gh release view vX.Y.Z`. Donner le lien à l'utilisateur.

Tag raté : `gh release delete vX.Y.Z --cleanup-tag --yes`, corriger, recommencer.

Sans GitHub (essai local) : `python tools/package.py` → `dist/EbonTomeHunter-x.y.z.zip`, et
`python tools/install.py` chez l'utilisateur. Nouveau fichier dans le `.toc` → **redémarrage complet**
du jeu, sinon un `/reload` suffit.

## Prévenir les joueurs d'une nouvelle version

Depuis la 3.4.0, l'annonce `A` du réseau de l'addon (`Link.lua`) porte la version de son auteur : un
joueur resté sur une version plus ancienne est prévenu une fois dès qu'il entend un utilisateur à
jour (`Net.NewerVersion`). Rien à faire à la publication : il suffit que des joueurs aient la
nouvelle version. De 3.0.0 à 3.3.x, c'était EbonAPI qui annonçait les versions (`api:Version`).
Les réseaux ne se voient pas entre eux : 2.x (canal caché, message `I`), 3.0 à 3.3 (EbonAPI) et
3.4 (canal `ebontomehunternet`) ; la 3.4.0 est donc à annoncer comme une mise à jour importante
(Ebonhold Addon Manager la propose, c'est le `## Version` du `.toc` qui change).

Depuis la 3.5.0, un joueur qui a EbonAPI 3.0 ou plus récent partage par EbonAPI (c'est alors lui
qui annonce les versions, `api:Version`), les autres par le canal de l'addon : deux réseaux qui ne
se voient pas. La 3.5.0 n'ajoute aucun fichier : un `/reload` suffit.

La 3.4.0 ajoute deux fichiers au `.toc` (`Link.lua`, `NetApi.lua`) : redémarrage complet du jeu
nécessaire après la mise à jour, un `/reload` ne suffit pas. À dire dans les notes de release.

EbonAPI n'est jamais inclus dans le zip ni dans le dépôt (licence), et reste facultatif : seul son
adaptateur `NetApi.lua` est publié.

## Intégration continue

- `.github/workflows/check.yml` : `python tools/check.py` sur Ubuntu, à chaque push et pull request.
  Le badge du README en montre l'état.
- `.github/workflows/release.yml` : à chaque tag `v*`, décrit ci-dessus. Il utilise le jeton
  `GITHUB_TOKEN` du workflow : aucun secret à configurer.

## Première publication (2026-09-23)

- Dépôt créé en privé pour relecture par l'utilisateur, puis rendu public ; signalement privé des
  failles activé (SECURITY.md y renvoie).
- Ajout au catalogue d'Ebonhold Addon Manager : issue AxFeed-Wow/EbonholdAddonManager#6 (formulaire
  « Addon submission »), approuvée par l'utilisateur (label `approved`). Entrée du catalogue :
  `ebontomehunter`, dossier `EbonTomeHunter`, dépôt `AxFeed-Wow/EbonTomeHunter`, branche `main`.

## Ce qui ne doit jamais être publié

| Quoi | Pourquoi | Protection |
|---|---|---|
| `_extracted/` (source de ProjectEbonhold) | code du serveur, pas le nôtre | `.gitignore` |
| `WTF` / SavedVariables, noms réels de personnages ou de comptes | données personnelles | ne jamais les copier dans le dépôt |
| données d'EbonholdHub | « All rights reserved » | l'addon les lit en jeu, rien n'est copié |
| `backups/`, `dist/` | fichiers locaux ; les zips vont dans les releases | `.gitignore` |
| `reference/data/custom_spells.json` | 1,8 Mo, régénérable | `.gitignore` |
| `.claude/settings.local.json` | réglages personnels de Claude Code | `.gitignore` |

Avant chaque commit, relire `git status` et le diff. Par exemple : `grep -rn -i "C:/Users" .`.
