# Musique

> [English](EN-Studio-Music) · Procédure · Publiée, relue par une personne · S'applique depuis : 4.2.1

L'onglet Music joue les partitions du jeu par le directeur musical du jeu lui-même : on entend le mix de chaque état
comme le joueur l'entendra, et on coupe ou isole des stems, sans rien écrire.

<details><summary>Public, contexte, et statuts de ce sur quoi repose la page</summary>

> Public : auteur · Contexte : Studio local
>
> **Le Studio local** · contrat : stable · vérifié par la CI (matrice de support de la 4.4.0, 2026-10-23) : Chromium de bout en bout (les vérifications du Studio) ; Windows : la suite unitaire seulement · vérifications automatiques : jobs `e2e`, `windows` ; plan de CI `e2e`, `windows` ; 2 fichiers de tests · passes humaines : `studio-hero-matrix` pas faite ([#238](https://github.com/Quest-n-Click/quest-n-click/issues/238)) · limites connues : `music-read-only`
>
> **Voix et musique** · contrat : stable · vérifié par la CI (matrice de support de la 4.4.0, 2026-10-23) : Le directeur musical dans Chromium et WebKit · vérifications automatiques : jobs `e2e` ; plan de CI `e2e` ; 2 fichiers de tests · passes humaines : `voices-listening` pas faite ([#87](https://github.com/Quest-n-Click/quest-n-click/issues/87)) · limites connues : `music-read-only`

</details>

<a name="what-you-get"></a>

## Ce que vous obtenez

Une partition écoutée état par état, à la mesure où le jeu en changerait, avec la mesure et le temps affichés pendant
la lecture ; et la liste des musiques et des sons que déclare le jeu, avec ceux qui manquent encore.

<a name="context-and-versions"></a>

## Contexte et versions

Le Studio local (dépôt du moteur ou projet créé) et le Studio de démo. Vrai depuis la 4.2.1. Comment s'écrivent
partitions, états et stems : [La musique en stems](FR-Creer-Musique).

<a name="prerequisites"></a>

## Prérequis

- Le Studio lancé ([présentation](FR-Studio-Presentation)).
- Un jeu avec des partitions (`audio.scores` dans `game.ts`) et leurs fichiers préparés (`npm run assets`).

<a name="where-to-run"></a>

## Où lancer les commandes

Dans le navigateur, sur l'onglet Music.

<a name="steps"></a>

## Étapes

<!-- step: pick -->
1. Choisissez une partition et jouez-la.

<!-- step: states -->
2. Choisissez un état : son mix s'entend à la mesure suivante, comme dans le jeu.

<!-- step: stems -->
3. Coupez ou isolez un stem à la main pour entendre ce que chacun apporte. La mesure et le temps montrent où en est la
   musique.

> **Limite** · `music-read-only`
> Rien n'est écrit : les états d'une partition sont du contenu dans `game.ts` (`audio.scores`), modifié avec le reste
> du jeu.

<a name="audio-tools"></a>

### Musiques et sons dans le Studio et les outils

L'onglet Assets liste les ids de musique et de son que déclare le jeu et, pour chacun, si un fichier existe, avec un
lecteur par fichier ([Assets et découpe](FR-Studio-Assets)) ; `npm run assets` livre ce qui est là et signale ce qui
manque. L'outil MCP `read_doc` sert la page de la chaîne audio sous le nom `AUDIO` ([Outils MCP](FR-Studio-Outils-MCP)).

<a name="expected-result"></a>

## Résultat attendu, et comment le vérifier

Changer d'état change le mix à la mesure suivante ; les stems coupés se taisent.

<a name="common-errors"></a>

## Erreurs fréquentes

| Symptôme | Cause | Que faire |
|---|---|---|
| Une partition reste muette | Ses fichiers ne sont pas préparés | `npm run assets`, puis recharger |
| Un id de son n'a pas de fichier dans l'onglet Assets | Il est déclaré mais pas encore fait | L'ajouter ([Effets sonores](FR-Creer-Bruitages)) |

<a name="files-changed"></a>

## Fichiers ou données modifiés

Aucun.

<a name="references"></a>

## Références

- [`src/studio/music.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/e8fa47dbbba4c82524857edcad642f21f54f84f1/src/studio/music.ts) (par le directeur du jeu, `src/engine/dom/director.ts`).
- [La musique en stems](FR-Creer-Musique#tools), [Chaîne d'outils audio](FR-Installer-Outils-Audio).

---

[Modifier la source de cette page](https://github.com/Quest-n-Click/quest-n-click/edit/main/wiki/fr/studio.music.md) · [Signaler une erreur](https://github.com/Quest-n-Click/quest-n-click/issues/new?title=%5Bbug%5D%20docs%3A%20studio.music%20(fr%2C%204.7.0))
