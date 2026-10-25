# Journal des modifications

> [English](EN-Reference-Changelog) · Référence · Publiée, relue par une personne · S'applique depuis : 4.5.0

Ce qui a changé dans chaque version de quest-n-click tient dans un seul fichier, [`CHANGELOG.md`](https://github.com/Quest-n-Click/quest-n-click/blob/b061c4ae6fbeb0be47a11ba8a442ba7e23ecb0a1/CHANGELOG.md),
à la racine du dépôt, en anglais. Cette page ne le recopie pas : elle dit où le lire et comment le lire.

<details><summary>Public, contexte, et statuts de ce sur quoi repose la page</summary>

> Public : joueur, administrateur, auteur, contributeur · Contexte : navigateur du joueur, dépôt du moteur, projet créé, Studio hébergé, Reality Bridge

</details>

<a name="where"></a>

## Où le lire

- Dans le dépôt : [`CHANGELOG.md`](https://github.com/Quest-n-Click/quest-n-click/blob/b061c4ae6fbeb0be47a11ba8a442ba7e23ecb0a1/CHANGELOG.md), la version la plus récente en premier, une section
  `## <version> — <date>` par version.
- Sur GitHub : les notes de chaque version, sur <https://github.com/Quest-n-Click/quest-n-click/releases>.
- Pas dans le paquet npm : un moteur installé (`node_modules/quest-n-click/`) ne contient pas `CHANGELOG.md`.

<a name="how-to-read"></a>

## Lire la section d’une version

- Le paragraphe d’ouverture : le nom de la version et ce à quoi elle sert, et si un jeu a quelque chose à changer.
- `### Breaking` : ce qu’un jeu, un hôte ou un script doit changer. Depuis la 4.2.0, une version mineure ajoute et ne
  retire jamais ; un retrait attend la version majeure suivante ([start.stability](FR-Demarrer-Stabilite)).
- `### Fixed` : les bugs corrigés, chacun avec sa version et, quand il y en a un, le numéro de son issue.
- `### Changes` : ce qui a été ajouté ou modifié sans rien casser.
- Comment faire passer un jeu d’une version à la suivante n’est pas dans le journal : voir
  [install.upgrade](FR-Installer-Mise-A-Jour) et les notes de mise à jour de chaque ligne.

<a name="unreleased"></a>

## Ce qui n’est pas encore publié

Dans le dépôt du moteur, une branche qui modifie le code écrit ses lignes du journal dans un fragment,
`changes/<slug>.md` ; elles sont rassemblées sous `Unreleased` dans `CHANGELOG.md` quand la branche arrive sur
`main` (`npm run changes -- --assemble`, [`tools/changes.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/b061c4ae6fbeb0be47a11ba8a442ba7e23ecb0a1/tools/changes.ts)). Jusqu’à une version, ce que
`main` contient au-delà de la dernière version est dans `changes/` et dans ce bloc `Unreleased`. Comment on publie une
version : [contribute.releasing](FR-Contribuer-Publier-Une-Release).

---

[Modifier la source de cette page](https://github.com/Quest-n-Click/quest-n-click/edit/main/wiki/fr/reference.changelog.md) · [Signaler une erreur](https://github.com/Quest-n-Click/quest-n-click/issues/new?title=%5Bbug%5D%20docs%3A%20reference.changelog%20(fr%2C%204.5.3))
