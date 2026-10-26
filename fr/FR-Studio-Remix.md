# Remix dans le Studio

> [English](EN-Studio-Remix) · Procédure · Publiée, relue par une personne · S'applique depuis : 4.1.15

Pour un jeu doté d'un manifeste Remix, l'onglet Remix montre ses dimensions, prévisualise le monde de n'importe quelle
seed, verrouille des dimensions et retire les autres, compare deux mondes, et mesure couverture et biais sur beaucoup
de seeds, avec le compilateur du moteur lui-même : le Studio ne montre jamais un monde que le joueur ne jouerait pas.

<details><summary>Public, contexte, et statuts de ce sur quoi repose la page</summary>

> Public : auteur · Contexte : Studio local
>
> **Le Studio local** · contrat : stable · vérifié par la CI (matrice de support de la 4.4.0, 2026-10-23) : Chromium de bout en bout (les vérifications du Studio) ; Windows : la suite unitaire seulement · vérifications automatiques : jobs `e2e`, `windows` ; plan de CI `e2e`, `windows` ; 2 fichiers de tests · passes humaines : `studio-hero-matrix` pas faite ([#238](https://github.com/Quest-n-Click/quest-n-click/issues/238)) · limites connues : `remix-compiled`
>
> **Speedrun et Remix** · contrat : stable · vérifié par la CI (matrice de support de la 4.4.0, 2026-10-23) : Replays dans quatre environnements d'exécution (cross-runtime) · vérifications automatiques : jobs `cross-runtime`, `e2e` ; plan de CI `e2e` ; 2 fichiers de tests · passes humaines : `runs-real-players` pas faite ([#85](https://github.com/Quest-n-Click/quest-n-click/issues/85)), `run-resume-power-cycle` pas faite ([#84](https://github.com/Quest-n-Click/quest-n-click/issues/84)), `mystery-deployed` pas faite ([#82](https://github.com/Quest-n-Click/quest-n-click/issues/82)), `livesplit-obs` pas faite ([#81](https://github.com/Quest-n-Click/quest-n-click/issues/81)), `code-wheel-human` pas faite ([#78](https://github.com/Quest-n-Click/quest-n-click/issues/78)) · limites connues : `remix-compiled`

</details>

<a name="what-you-get"></a>

## Ce que vous obtenez

Une seed regardée avant les joueurs : la valeur de chaque dimension, l'empreinte du monde, un lien qui le joue, et,
quand quelque chose cloche, un monde figé à exporter pour un rapport de bug.

<a name="context-and-versions"></a>

## Contexte et versions

Le Studio local, dépôt du moteur ou projet créé, depuis la 4.1.15. Ce qu'est Remix et comment s'écrit un manifeste :
[Remix](FR-Creer-Remix).

<a name="prerequisites"></a>

## Prérequis

- Le Studio lancé ([présentation](FR-Studio-Presentation)).
- Un jeu avec un manifeste Remix. Un manifeste qui ne peut pas faire de monde montre à la place les raisons du
  validateur.

<a name="where-to-run"></a>

## Où lancer les commandes

Dans le navigateur, sur l'onglet Remix.

<a name="steps"></a>

## Étapes

<!-- step: dimensions -->
1. **Lisez les dimensions** : chacune avec ses valeurs, la valeur histoire, et les modes que le jeu propose.

<!-- step: preview -->
2. **Preview** d'une seed tapée, ou **New seed** : la valeur de chaque dimension, l'empreinte du monde, un lien qui joue
   ce monde dans le jeu (`?seed=`, `?world=`), et un monde figé à exporter (**Export**).

<!-- step: lock -->
3. **Lock** sur les dimensions à garder, puis **Reroll the others**.

<!-- step: compare -->
4. **Compare** avec une autre seed. Une dimension d'ordre des énigmes dessine son ordre en graphe.

<!-- step: coverage -->
5. **Coverage and bias** tire beaucoup de seeds et compte combien de fois sort chaque valeur.

<!-- step: anchors -->
6. **Anchors** : les ancres des lieux (lieu, ancre, ce sur quoi elle porte, phase, utilisée par). **Add an anchor from
   the scene's selection** écrit `anchors.<entité>` dans le fichier du lieu de l'entité sélectionnée dans l'onglet
   Rooms, par `set_value` (serveur de dev seulement).

<a name="player-side"></a>

### Ce que voit le joueur

L'écran titre gagne **Remix** (après New game et Continue) : l'histoire, un nouveau monde, une seed tapée ou le défi du
jour ; la page repart dans le monde choisi. Le menu pause montre le code à copier, ou « caché jusqu'à la fin » dans un
mode masqué. Les options d'accessibilité ne touchent jamais la seed. Un lien nomme un monde : `?seed=`, `?daily=`,
`?world=`.

> **Limite** · `remix-compiled`
> Chaque monde que montre l'onglet est calculé avec le compilateur du moteur ([`src/studio/remix-model.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/301f199dc2e38aa35a552a22ef87fd1e0f1f50f7/src/studio/remix-model.ts)).
> L'onglet n'écrit rien dans le jeu sauf une ancre que vous ajoutez ; le manifeste lui-même se modifie dans le code.

<a name="expected-result"></a>

## Résultat attendu, et comment le vérifier

Le lien de l'aperçu ouvre le jeu dans ce monde ; **Coverage and bias** ne montre aucune valeur qui ne sort jamais.

<a name="common-errors"></a>

## Erreurs fréquentes

| Symptôme | Cause | Que faire |
|---|---|---|
| Les raisons du validateur à la place d'un monde | Le manifeste ne peut pas faire de monde | Corriger le manifeste ([Remix](FR-Creer-Remix)) |

<a name="files-changed"></a>

## Fichiers ou données modifiés

Une ancre ajoutée depuis la sélection est écrite dans `rooms/<lieu>.ts` (`anchors.<entité>`). Les mondes exportés sont
des téléchargements.

<a name="references"></a>

## Références

- [`src/studio/remix-tab.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/301f199dc2e38aa35a552a22ef87fd1e0f1f50f7/src/studio/remix-tab.ts), [`src/studio/remix-model.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/301f199dc2e38aa35a552a22ef87fd1e0f1f50f7/src/studio/remix-model.ts).
- [Remix](FR-Creer-Remix).

---

[Modifier la source de cette page](https://github.com/Quest-n-Click/quest-n-click/edit/main/wiki/fr/studio.remix.md) · [Signaler une erreur](https://github.com/Quest-n-Click/quest-n-click/issues/new?title=%5Bbug%5D%20docs%3A%20studio.remix%20(fr%2C%204.5.5))
