# EbonTomeHunter — addon World of Warcraft 3.3.5a pour le serveur Project Ebonhold

**Réponds en français à l'utilisateur.** Le code et ses commentaires sont en anglais ; les textes
affichés en jeu existent en anglais et en français (`Locale.lua`).

## En bref

EbonTomeHunter (anciennement *EbonTomePrices*, renommé en 2.0.0) aide à **trouver, acheter et
farmer les tomes d'Echo** de Project Ebonhold (serveur WotLK 3.3.5a « Rogue-Lite ») :
- prix relevés à l'hôtel des ventes (HV), avec achat depuis deux onglets ajoutés à l'HV ;
- wishlist par personnage ;
- tomes déjà appris ;
- lieux de drop sur la carte du monde et téléportation au checkpoint le plus proche des monstres ;
- liens Wowhead (WotLK) des monstres ;
- réseau entre joueurs qui partage les lieux de drop : par **EbonAPI** (addon de Siphelis, 3.0 ou plus
  récent, `NetApi.lua`) chez les joueurs qui l'ont, sinon par un **canal de discussion caché propre à
  l'addon** (`Link.lua`) ; les deux réseaux ne se voient pas ;
- alertes de loot (y compris l'Œil du charognard, *Scavenger's Eye*, Toolbelt) ;
- partage de wishlist ;
- tutoriel en jeu.

Tout le détail visible par le joueur : `docs/FEATURES.md`.

- Client : WotLK **3.3.5a build 12340, Lua 5.1**. L'erreur n°1 est d'écrire du code *retail*
  (`SetColorTexture`, `C_Timer`, `BackdropTemplate`, `IsInGroup`…) : il plante en jeu.
  Voir `docs/WOW-335.md` **avant toute modification**.
- Serveur : Project Ebonhold, avec son addon serveur `ProjectEbonhold` (voir `docs/EBONHOLD.md`).

## Carte du dépôt

```
CLAUDE.md                 ce fichier (lu automatiquement)
README.md                 page GitHub, bilingue anglais / français (présentation, installation, commandes)
CONTRIBUTING.md SECURITY.md  contribuer, signaler une faille (bilingues)
CHANGELOG.md              historique des versions (l'entrée d'une version = notes de sa release)
LICENSE                   MIT, © AxFeed-Wow
.github/                  CI (workflows/check.yml), release sur tag (workflows/release.yml),
                          formulaires d'issues, modèle de pull request
.gitattributes            fins de ligne ; exclut tests/ de l'archive installée par Ebonhold Addon Manager
EbonTomeHunter/           L'ADDON = ce qui est copié dans Interface/AddOns/EbonTomeHunter
  EbonTomeHunter.toc      ordre de chargement des fichiers, SavedVariables, version
  *.lua                   un fichier par module (rôle de chacun : docs/ARCHITECTURE.md)
  TomeData.lua MapData.lua  GÉNÉRÉS depuis le client (tools/extract_ebonhold_data.py) : ne pas éditer
  tests/scenario.lua      scénario de test hors jeu (jamais installé ni publié dans le zip)
tools/                    validation, tests, installation, publication, extraction de données
  dev/                    addon de dev PERSONNEL de l'utilisateur (/ethdev) : ignoré par git, jamais commité
reference/data/           données extraites du client (régénérables) + itemcache_seen.json (à garder)
docs/                     documentation détaillée (index ci-dessous)
```

## Démarrer une session (machine neuve)

1. Python 3.10+ puis `pip install lupa mpyq` (`lupa` : Lua 5.1 du validateur ; `mpyq` : lecture
   des archives MPQ du client, seulement pour l'extraction de données).
2. `python tools/check.py` → doit afficher `ALL CHECKS PASSED`. C'est l'état de référence. Les tests
   réseau font tourner plusieurs joueurs simulés (`Peers`) : sur le canal de l'addon partout (CI
   comprise), et en plus par EbonAPI quand il est trouvé (`EBONAPI_DIR`, sinon `../EbonAPI/EbonAPI` à
   côté du dépôt, sinon le dossier du jeu) : à avoir sous la main avant de toucher au réseau.
3. Dossier du jeu : par défaut `C:/ebonhold` (sinon variable d'environnement `WOW_DIR`, ou
   `--wow <dossier>` des outils). Demander à l'utilisateur s'il est ailleurs sur cette machine.

## Règles d'or (non négociables)

1. **API 3.3.5a uniquement** (`docs/WOW-335.md`). Dans le doute, chercher le nom dans
   `tools/api_globals_335.txt` / `tools/api_events_335.txt`, sinon protéger par `type(X) == "function"`.
2. **ProjectEbonhold en lecture seule** : passer par `ns.PE.Service/Call` (fail-closed), ne jamais
   écrire dans ses tables, ne jamais appeler `ProjectEbonhold.onEventReceived` (il écrase son handler).
   L'addon doit marcher (en mode dégradé) **sans** ProjectEbonhold : le validateur teste les deux cas.
3. **Données d'EbonholdHub** (lieux de drop, « All rights reserved ») (l'atlas d'EbonBuilds, lu jusqu'en
   3.3.0, n'existe plus depuis EbonBuilds 3.x) : lues en jeu à l'exécution, **jamais copiées** dans ce dépôt ni modifiées.
3 bis. **EbonAPI** : licence PolyForm Strict → **jamais copié dans ce
   dépôt, jamais modifié**, même pour un test ou un contournement. Seul son adaptateur (`NetApi.lua`)
   est à nous. Dépendance facultative (`## OptionalDeps`) : le réseau passe par lui quand il est là
   (3.0 ou plus récent), par le canal de l'addon sinon. Un défaut d'EbonAPI se contourne de notre côté ou se signale à son auteur.
4. **Ne jamais commiter ni publier** : la source de ProjectEbonhold (`_extracted/`, locale),
   les SavedVariables / `WTF` de l'utilisateur, des noms de personnages ou de compte réels, les
   données d'EbonholdHub et d'EbonBuilds, le code d'EbonAPI. `.gitignore` couvre les dossiers ; relire les diffs quand même.
5. **Tout texte affiché** passe par `ns.L.Clé`, avec la version anglaise ET française.
6. **Un seul global public** : `EbonTomeHunter` (= `ns`), plus `EbonTomeHunterDB`,
   `EbonTomeHunterCharDB` (SavedVariables) et `SLASH_EBONTOMEHUNTER*`. Tout le reste est `local`.
7. **Pas de bibliothèque embarquée** (Ace3, LibDBIcon…) : `Widgets.lua` fournit le kit d'UI. EbonAPI
   n'est pas embarqué : c'est un addon à part (`## OptionalDeps`).
8. **Actions à conséquences** (acheter, téléporter, envoyer des messages) : une à la fois, avec
   délai, jamais en combat quand c'est protégé, confirmation disponible en option.
9. **Après chaque modification : `python tools/check.py`**. Il faut 0 erreur ET 0 avertissement, en
   anglais et en français, et une locale complète. Toute logique nouvelle ou corrigée doit avoir
   son test dans `EbonTomeHunter/tests/scenario.lua` (voir `docs/DEVELOPMENT.md`).
10. Le faux client est permissif : « OK » ne garantit pas le comportement en jeu. Relire la
    logique (ordre de chargement, `nil` de `GetItemInfo`, combat) et le dire franchement à
    l'utilisateur quand rien n'a été testé en jeu.

## Faire une modification (workflow)

1. Lire les modules concernés (`docs/ARCHITECTURE.md` dit qui fait quoi) et `docs/WOW-335.md`.
2. Coder dans le style existant : modules `ns.X`, bus `ns.On/ns.Fire`, évènements via
   `ns.RegisterEvent`, timers `ns.Timer.After`, UI avec `ns.Widgets`, options dans
   `DB_DEFAULTS.options` (Core.lua) + une case dans `Options.lua`.
3. Ajouter / adapter le scénario de test, puis `python tools/check.py` jusqu'à ALL CHECKS PASSED.
4. Mettre à jour la doc touchée (`docs/FEATURES.md`, `README.md`, `docs/ARCHITECTURE.md`) et une
   entrée dans `CHANGELOG.md` ; monter la version (`Core.lua` `ns.version` ET `.toc` `## Version`)
   quand c'est livré.
5. Installer en jeu si l'utilisateur le veut : `python tools/install.py` (sauvegarde l'ancienne
   version dans `backups/`, vérifie la copie). **Nouveau fichier dans le `.toc` → redémarrage complet
   du jeu** (un `/reload` ne charge pas les fichiers ajoutés ; c'est le cas de la 3.4.0 : `Link.lua`
   et `NetApi.lua`) ; sinon `/reload` suffit.
6. Résumer à l'utilisateur, en français : ce qui change, ce qui a été vérifié, ce qu'il doit
   tester en jeu (`/console scriptErrors 1` affiche les erreurs Lua ; `C:/ebonhold/Logs/FrameXML.log`
   pour les erreurs de chargement).

## GitHub et livraison

Dépôt : **github.com/AxFeed-Wow/EbonTomeHunter** (compte `gh` : AxFeed-Wow). Détail : `docs/RELEASING.md`.
- **`main` = ce que reçoivent les joueurs** : Ebonhold Addon Manager (le logiciel de l'utilisateur)
  installe la branche `main` et propose la mise à jour quand le `## Version` du `.toc` change. Les
  releases ne servent qu'à l'installation à la main.
- Le logiciel affiche comme description la **première ligne de texte du README après le titre** :
  garder la phrase d'accroche juste sous `# EbonTomeHunter`, sur une seule ligne, courte.
- Livrer : branche → `tools/check.py` → version (2 endroits) + CHANGELOG → `main` → tag `vX.Y.Z`
  poussé → le workflow `Release` construit le zip et crée la release.
- **Ne rien pousser (ni branche `main`, ni tag) sans demande explicite de l'utilisateur.**
- Commits avec l'identité git déjà configurée (adresse noreply de GitHub) : ne pas la changer.

## Environnement (pièges vécus)

- Windows + Git Bash : dans un heredoc bash, les `\` peuvent être mangés (`\1` devient un octet 0x01).
  Pour écrire du code ou des scripts contenant des antislashs, utiliser les outils Write/Edit ou un
  fichier de script, pas `python - <<EOF`.
- Le jeu **réécrit les SavedVariables à la fermeture** : ne jamais modifier `WTF/` jeu ouvert
  (voir `tools/migrate_savedvariables.py`).
- `C:/ebonhold/Cache/WDB` est vidé par le client de temps en temps : l'extraction garde les tomes déjà
  vus dans `reference/data/itemcache_seen.json` (ne pas le supprimer).

## Décisions déjà prises avec l'utilisateur

- Nom : EbonTomeHunter, commandes `/eth` et `/tomehunter`. Licence MIT, auteur affiché **AxFeed-Wow**.
- Présentation GitHub calquée sur AxFeed-Wow/EbonholdAddonManager (README bilingue, CONTRIBUTING,
  SECURITY, CI). Les mises à jour automatiques passent par ce logiciel, pas par l'addon.
- **Réseau par EbonAPI** (2026-09-28, 3.0.0 à 3.3.x, à la place du canal caché propre des 2.x) : un
  jeu de données EbonAPI par tome. **Remplacé le 2026-11-22 (3.4.0)** : EbonAPI ne marche plus bien
  depuis la mise à jour v2 du serveur (16/11/2026). Réseau maison par canal caché
  (`ebontomehunternet`, `Link.lua`), empreintes puis seulement les lignes qui manquent ; même jeux
  de données (`T<id>`, `E<id>`) fusionnés pareil sur chaque client. EbonAPI est **gardé de côté**,
  pas supprimé : `NetApi.lua` + `USE_EBONAPI` (false) en tête de `Net.lua` ; à réactiver quand il
  sera corrigé. Incompatible avec les 3.0 à 3.3. Chaque utilisateur garde tous les lieux et les
  transmet : c'est ce qui rend le réseau permanent (plus de relais par les autres addons d'EbonAPI).
- **Retour à EbonAPI le 2026-11-30 (3.5.0)**, après sa mise à jour par son auteur (3.0.0 le 26/11,
  3.1.0 le 29/11) : le réseau passe par EbonAPI **3.0 ou plus récent** chez les joueurs qui l'ont, et
  reste sur le canal de l'addon chez les autres (`USE_EBONAPI = true` en tête de `Net.lua` ; `false` =
  canal de l'addon pour tous). Les deux réseaux ne se voient pas ; un joueur sans EbonAPI est prévenu
  une fois par version (`NetNeedApi`). Un pont entre les deux est écarté pour l'instant : chaque
  client à cheval republierait les mêmes lignes (tempête d'états côté EbonAPI). Vérifié hors jeu
  contre EbonAPI 3.0.1 et 3.1.0, et le repli avec un 2.2.5 ; pas encore entre deux vrais clients.
- Limite des 10 canaux de discussion de WoW (« You can only be in 10 channels at a time. ») : notre
  canal en prend un. Il n'est rejoint qu'une fois les canaux du joueur rendus par le client (liste
  stable, 8 s au moins, 30 s au plus) ; si les 10 sont pris, le joueur est prévenu une fois
  (`NetChannelsFull`) et le canal est rejoint tout seul dès qu'une place se libère. Limite connue
  (README, `docs/FEATURES.md`), non contournée.
- Œil du charognard (Scavenger's Eye, Toolbelt ; ex-Greedy Scavenger) : le monstre se déduit des indices du serveur et du journal de combat, sinon le
  lieu garde des candidats que les drops suivants réduisent ; enquête en jeu avec `/ethdev scav`.
  Écarté : demander au joueur de laisser les tomes au sol.
- Sources périmées : le seuil suit le taux de drop de la source (1 % laissé à la malchance), et un
  seul drop remet la source bonne. Notre ligne partagée dit le compteur de la dernière annonce
  (multiple de 100 cadavres) : le texte ne change pas à chaque cadavre.
- Tome plus récent que l'addon : découvert en jeu dans la liste d'Echos de ProjectEbonhold, ligne
  complète, joueur prévenu une fois (`EbonTomeHunterDB.discovered`).
- Téléportation **directe** au clic (la confirmation reste une option désactivée par défaut).
- Réseau activé par défaut (sinon personne ne partagerait), désactivable dans les options.
- Import des Echoes verrouillés **retiré** (jugé inutile) : ne pas le remettre.
- Liens Wowhead : monstres seulement (les tomes d'Ebonhold n'existent pas sur Wowhead).
- Un tome qui tombe sur plusieurs monstres / lieux : la téléportation vise la source dont le
  checkpoint est le plus proche ; la fenêtre *Sources* permet d'en choisir une autre.

## Index de la documentation

| Fichier | Contenu |
|---|---|
| `docs/FEATURES.md` | chaque fonctionnalité, ce que voit le joueur et comment elle marche exactement |
| `docs/ARCHITECTURE.md` | modules, ordre de chargement, bus de messages, données sauvegardées, protocoles, algorithmes |
| `docs/DEVELOPMENT.md` | outils, validateur et faux client, écrire un test, recettes (option, texte, module…), débogage |
| `docs/WOW-335.md` | règles du client 3.3.5a / Lua 5.1 : ce qui existe, ce qui n'existe pas, pièges |
| `docs/EBONHOLD.md` | ce que l'addon utilise de Project Ebonhold : services, messages serveur, IDs, familier… |
| `docs/DATA.md` | TomeData / MapData, extraction depuis le client, quand régénérer |
| `docs/RELEASING.md` | qui reçoit quoi (logiciel = `main`), versions, releases sur tag, CI, ce qui ne doit jamais être publié |
