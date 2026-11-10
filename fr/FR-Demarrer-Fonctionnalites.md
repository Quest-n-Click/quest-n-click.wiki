# Fonctionnalités

> [English](EN-Start-Features) · Référence · Publiée, relue en partie par une personne · S'applique depuis : 4.4.0

Ce que fait quest'n'click, à la 4.4.0, rangé selon ce que vous voulez faire, chaque point avec la page qui en dit plus.
Ce que chaque fonction promet, et jusqu’où c’est prouvé : [Stabilité et support](FR-Demarrer-Stabilite#surfaces). Ce
qu’il ne fait pas : [Ce que quest'n'click ne fait pas](FR-Index-Non-Pris-En-Charge).

<details><summary>Public, contexte, et statuts de ce sur quoi repose la page</summary>

> Public : joueur, auteur, contributeur · Contexte : navigateur du joueur, dépôt du moteur, projet créé

</details>

<a name="playing"></a>

## Pour les joueurs

- **Une interface de point-and-click classique** : des verbes, un sac, une ligne de phrase ; un double tap agit avec le
  verbe que vous voulez dire ; une touche par verbe quand le jeu en donne une ([Commandes](FR-Jouer-Commandes)).
- **Téléphone et ordinateur** : en paysage sur un téléphone, debout aussi dans un jeu qui le permet (4.6.0), la mise
  en page classique à la souris ; le jeu entier au clavier ([Accessibilité](FR-Jouer-Accessibilite)).
- **S’installe et se joue hors ligne** : une PWA qui met le jeu entier en cache après la première visite et dit quand
  c’est complet ([Installer le jeu comme une application](FR-Jouer-Installer-Application)).
- **Sauvegarde automatique et emplacements**, avec export et import en fichier ([Sauvegardes](FR-Jouer-Sauvegardes)).
- **Réglages** : vitesse et taille du texte, animations réduites, police lisible, sous-titres des sons, volumes, langue
  ([Réglages](FR-Jouer-Reglages), [Langues](FR-Jouer-Langues)).
- **Speedruns** : catégories, horloge de jeu, temps intermédiaires, fantôme, preuve scellée, OBS et LiveSplit
  ([Speedrun pour les joueurs](FR-Jouer-Speedrun)).

<a name="further"></a>

## Dans un jeu

- **Plusieurs personnages jouables**, et depuis la 4.3.0 le héros choisi à la Nouvelle partie parmi autant qu’on veut,
  avec des portraits, un nom par héros et des répliques qui suivent le héros ([Héros](FR-Creer-Heros)).
- **Une carte du monde**, ses lieux débloqués par l’histoire ; depuis la 4.4.0, une épingle peut porter plusieurs lieux
  ([Carte du monde](FR-Creer-Carte-Du-Monde)).
- **Des mini-jeux** au toucher ou au clavier (pick, hide, pipes, runner, stroke, scratch, cables, la roue à code), et
  les vôtres ([Mini-jeux fournis](FR-Creer-Mini-Jeux)).
- **Des cinématiques et des coups de téléphone**, des scripts et des événements qui font agir le monde sans un tap, des
  personnages qui marchent et patrouillent ([Scripts et événements](FR-Creer-Scripts-Evenements),
  [Déplacer les personnages](FR-Creer-Deplacer-Personnages)).
- **La mise en scène** : salles larges et caméra, animations avec événements d’image, calques, masques, lumières,
  particules, zones de marche et passages ([Mise en scène](FR-Creer-Mise-En-Scene), [La scène](FR-Creer-Scene)).
- **Une musique en pistes séparées** qui suit l’état du jeu, des bruitages tirés d’une même palette, des voix
  enregistrées par langue et par héros ([Musique en pistes](FR-Creer-Musique), [Voix](FR-Creer-Voix)).
- **Remix** : des mondes générés depuis une graine, chacun validé et résolu avant d’être livré ; un défi du jour et des
  mondes mystère avec un Bridge ([Remix](FR-Creer-Remix)).
- **Speedrun** : des runs enregistrés, scellés et vérifiés par un rejeu ; des classements sur le Bridge
  ([Speedrun pour les auteurs](FR-Creer-Speedrun)).
- **Reality** : un jeu réagit à un fait du monde (un email reçu, une commande de terminal, un badge) par un signal signé
  venu d’un Bridge, sans que son contenu touche au réseau ([Le Bridge Reality](FR-Bridge-Presentation)).

<a name="making"></a>

## Pour les auteurs

- **Le contenu en données**, des objets TypeScript sans code ; les commandes sur mesure comme du code de confiance
  nommé dans le jeu ([Principes du contenu](FR-Creer-Principes), [Code sur mesure](FR-Creer-Code-Sur-Mesure)).
- **Vérifié avant que quiconque joue** : le validateur trouve les références cassées, les salles inatteignables et les
  répliques non traduites ; le solveur fait tourner le vrai moteur pour trouver un chemin gagnant (`npm run verify`) ou
  prouver que chaque état atteignable peut finir (`solve --prove`) ([Vérifier son jeu](FR-Creer-Verifier-Son-Jeu),
  [Ce que prouve le solveur](FR-Creer-Ce-Que-Prouve-Le-Solveur)).
- **Rejoué** : une session reproduit exactement la partie d’un testeur ([Parties de test](FR-Creer-Playtests)).
- **Images, son et langues** : un prompt pour chaque planche de sprites, des planches découpées en sprites, une musique
  chiptune arrangée depuis un MIDI, chaque réplique traduisible ([Images](FR-Creer-Images),
  [Traductions](FR-Creer-Traductions)).
- **Livré** : un site statique avec un budget de téléchargement et chaque fichier compté avec sa licence
  ([Construire et publier](FR-Creer-Construire-Et-Publier), [Provenance des assets](FR-Creer-Provenance-Des-Assets)).
- **Le Studio local** : le vrai moteur avec un éditeur par-dessus, le storyboard, les assets, les vérifications après
  chaque enregistrement, un onglet de jeu qui explique une règle et rejoue une session, la matrice héros × langue, un
  assistant avec votre propre clé ([Le Studio local](FR-Studio-Presentation)).
- **Travailler avec une IA** : chaque opération est une commande et un outil MCP
  ([Travailler avec une IA](FR-Creer-Travailler-Avec-Une-IA)).

<a name="teams"></a>

## Pour les équipes et les opérateurs

- **Le Studio d’équipe hébergé** (expérimental) : un jeu, plusieurs personnes derrière OpenID Connect, des pans et des
  baux, des prévisualisations par révision, des commentaires, un diff sémantique, Git, un MCP distant pour les agents,
  des sauvegardes et des restaurations ; documenté pour Clever Cloud ([Ce qui tourne où](FR-Equipe-Ce-Qui-Tourne-Ou),
  [Clever Cloud : vue d’ensemble](FR-Clever-Vue-D-Ensemble)).
- **Le Bridge Reality** : sur SQLite (stable) ou Postgres (expérimental), plusieurs locataires, des sauvegardes, des
  classements ; quatre connecteurs (expérimentaux) ([Installer et faire tourner le Bridge](FR-Bridge-Installer-Et-Lancer)).

<a name="in-numbers"></a>

## En chiffres

Mesuré sur le commit de la release par les vérifications automatiques (`npm run quality:baseline` les écrit dans les
README) :

> **Mesure** · `in-numbers`
> 2945 déclarations de tests unitaires, lancées sous Node 22 et 24, avec des planchers de couverture et des tests de
> mutation bloquants ; le jeu de référence prouvé en 288 états ; la première visite du joueur à 136 Ko de JavaScript
> compressé.
> - date: 2026-10-22
> - version: 4.4.0
> - volume: la suite unitaire du dépôt du moteur ; le jeu de référence (`games/reference`) ; la première visite construite du jeu d’exemple
> - conditions: `npm run quality:baseline` sur le commit de la release, chiffres écrits dans le README
> - source: [README.md, « In numbers »](https://github.com/Quest-n-Click/quest-n-click/blob/c00b44fcffe56ffa99f9d2228297414ebe3145ac/README.md)

> **Mesure** · `hosted-preview-time`
> Sur le Studio hébergé, de l’écriture à la prévisualisation prête : médiane 17,8 s avant les changements de la 4.4.0,
> 5,6 s après ; maximum 26,0 s, puis 11,7 s. Dix révisions par série : un ordre de grandeur, pas une distribution.
> - date: 2026-10-22
> - version: 4.4.0
> - volume: dix révisions par série (révisions 436 à 445, puis 446 à 455), une note toutes les 40 s
> - conditions: le déploiement de référence sur l’organisation de test de Clever Cloud, les plus petits plans
> - source: [QUALIF-4.2.3-REFERENCE.md §6](https://github.com/Quest-n-Click/quest-n-click/blob/c00b44fcffe56ffa99f9d2228297414ebe3145ac/docs/dev/QUALIF-4.2.3-REFERENCE.md)

Chaque release est construite depuis le commit que son candidat a testé. Le candidat produit les quatre archives de
packages, l’image du Bridge, les SBOM, les parties enregistrées et la baseline, et la release publie ces fichiers
mêmes ; la release ne produit elle-même que le jeu construit, son manifeste d’assets, les catalogues Remix prouvés, le
speedrun de référence et les sommes, depuis le même commit. Chaque fichier est publié avec sa somme SHA-256 et une
attestation de provenance ([la liste](https://github.com/Quest-n-Click/quest-n-click/blob/ad7ba55173d78b64eca2c416bf4ec3a0b48e71be/tools/release/artifacts.mjs), [Publier une release](FR-Contribuer-Publier-Une-Release)).

<a name="references"></a>

## Références

- [Galerie](FR-Demarrer-Galerie) : des captures du jeu et du Studio.
- [Ce qu’est quest'n'click](FR-Demarrer-Presentation), [Feuille de route](FR-Demarrer-Feuille-De-Route).

---

[Modifier la source de cette page](https://github.com/Quest-n-Click/quest-n-click/edit/main/wiki/fr/start.features.md) · [Signaler une erreur](https://github.com/Quest-n-Click/quest-n-click/issues/new?title=%5Bbug%5D%20docs%3A%20start.features%20(fr%2C%204.7.3))
