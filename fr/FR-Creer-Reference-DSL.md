# Référence du DSL

> [English](EN-Create-DSL-Reference) · Référence · Publiée, relue en partie par une personne · S'applique depuis : 4.4.0

Un jeu est une donnée : des conditions et des commandes dans les salles, les règles, les sujets, les écouteurs et les
scripts, typées par `@quest-n-click/engine/content` ([create.rooms.md](FR-Creer-Salles) montre comment les écrire). Cette page
est la référence de ce vocabulaire. Sa partie [Référence](#reference) est générée depuis les schémas que lisent les
outils eux-mêmes : ce que vous y lisez est ce qu'acceptent le validateur, le solveur et le Studio.

<details><summary>Public, contexte, et statuts de ce sur quoi repose la page</summary>

> Public : auteur · Contexte : dépôt du moteur, projet créé
>
> **Le format du contenu et ses outils** · contrat : stable · vérifié par la CI (matrice de support de la 4.4.0, 2026-10-23) : Node 22 et 24 sous Ubuntu ; Windows (windows-latest) : la suite unitaire moins six fichiers POSIX · vérifications automatiques : jobs `check`, `coverage`, `second-game`, `upgrade` ; plan de CI `node24`, `windows`, `secondGame`, `freshInstall`, `upgrade`, `reference` ; 4 fichiers de tests · passes humaines : `heroes-two-languages` pas faite ([#237](https://github.com/Quest-n-Click/quest-n-click/issues/237)) · limites connues : `generated-dsl`

</details>

<a name="overview"></a>

## D'où elle vient

La référence ci-dessous est générée depuis trois sources du moteur :

- les formulaires du Studio, [`src/studio/schema.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/46dc48a2dcb270616358f001b95ba57975264d77/src/studio/schema.ts) (`COND_KINDS`, `CMD_SPECS`), avec la
  phrase de chaque condition et de chaque commande dans [`tools/dsl-meta.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/46dc48a2dcb270616358f001b95ba57975264d77/tools/dsl-meta.ts) ;
- le schéma de l'IR, [`src/engine/core/ir-schema.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/46dc48a2dcb270616358f001b95ba57975264d77/src/engine/core/ir-schema.ts) (les champs des objectifs) ;
- la table qui dit ce que compte chaque champ d'un jeu et d'une salle,
  [`src/engine/core/ir-fields.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/46dc48a2dcb270616358f001b95ba57975264d77/src/engine/core/ir-fields.ts).

Pour la régénérer, dans un clone du dépôt du moteur, depuis son dossier racine :

```sh
# dans le dépôt du moteur
npm run wiki -- generate create.dsl
```

`npm run wiki -- check` échoue quand cette page est en retard sur les schémas. `npx tsx tools/dsl-doc.ts` la réécrit
(lancé dans le dépôt du moteur ; `--check` sort en 1 quand la page est en retard), comme
`npm run wiki -- generate create.dsl`, et [`tests/dsl-doc.test.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/46dc48a2dcb270616358f001b95ba57975264d77/tests/dsl-doc.test.ts) échoue quand elle est
en retard. Un projet créé lit le même
vocabulaire dans son moteur installé : il n'y a rien à générer de son côté.

<a name="stability"></a>

## Stabilité

Depuis la 4.1.12, les noms et les sens listés ci-dessous sont **stables** (décision D22) : en changer un est une rupture
livrée avec sa migration des jeux fournis et des sauvegardes. Ce qui pouvait encore grandir jusqu'à la 4.1.15, et ce
qui est gelé ensuite pour la 4.2, est écrit dans [`docs/dev/DSL-STABILITY.md`](https://github.com/Quest-n-Click/quest-n-click/blob/46dc48a2dcb270616358f001b95ba57975264d77/docs/dev/DSL-STABILITY.md), avec
les primitives proposées pour cette version et pourquoi chacune a été admise ou refusée. Une nouvelle primitive entre
avec un court enregistrement de décision et atteint le runtime, le validateur, le solveur, le replay, le Studio, MCP et
cette page ([`tests/propagation.test.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/46dc48a2dcb270616358f001b95ba57975264d77/tests/propagation.test.ts) le vérifie). Ce que le produit promet dans
son ensemble est dans [start.stability.md](FR-Demarrer-Stabilite).

<a name="game-as-data"></a>

## Le jeu tel que le voient les outils

`npm run ir` (dans le dépôt du moteur ; `GAME=<id>` choisit le jeu, `--json` imprime l'IR entière) imprime la
représentation intermédiaire du jeu : sa logique en données simples, chaque id avec le fichier et la ligne qui
l'écrivent. L'onglet **Language** du Studio montre la même ([studio.language-objectives.md](FR-Studio-Langue-Et-Objectifs)),
et l'outil MCP `get_ir` la renvoie ([studio.mcp-tools.md#get-ir](FR-Studio-Outils-MCP#get-ir)). L'empreinte du jeu la
hache (`logic`), avec à part les extensions de confiance, la présentation et le moteur ; le menu pause en montre la
forme courte. Voir [`docs/dev/adr/0013-game-ir-and-fingerprint.md`](https://github.com/Quest-n-Click/quest-n-click/blob/46dc48a2dcb270616358f001b95ba57975264d77/docs/dev/adr/0013-game-ir-and-fingerprint.md)
et, pour les fichiers eux-mêmes, [engine.file-formats.md](FR-Moteur-Formats-De-Fichiers).

<a name="reference"></a>

## Référence

> **Limite** · `generated-dsl`
> Les tables ci-dessous sont générées : modifiez les schémas ou `tools/dsl-meta.ts`, jamais cette partie de la page.
> Elles listent les commandes `custom` et `minigame`, pas ce que font les commandes ou mini-jeux propres d'un jeu :
> ceux-là appartiennent au jeu.

<!-- generated:begin -->

<a name="conditions"></a>

### Conditions

Une condition est une donnée : une chaîne pour un drapeau, un objet pour le reste, imbriqués avec `not`, `all`, `any`.

| Écrit | Signifie |
|---|---|
| `'flag'` | Le drapeau est levé (vrai, un nombre autre que 0, un mot). |
| `'!flag'` | Le drapeau est faux ou n'a jamais été levé. |
| `{ has: 'item' }` | Le joueur porte l'objet. |
| `{ flag: 'x', eq?: value, gte?: n, lt?: n }` | La valeur du drapeau égale, atteint ou reste sous un nombre. |
| `{ not: cond }` | La condition n'est pas vraie. |
| `{ all: [cond, …] }` | Toutes les conditions sont vraies. |
| `{ any: [cond, …] }` | Au moins une condition est vraie. |
| `{ visited: 'room' }` | La salle a été visitée au moins une fois. |
| `{ room: 'room' }` | Le joueur est dans cette salle. |
| `{ prop: ['room.prop', 'state'] }` | L'accessoire est dans cet état. |
| `{ unlocked: 'place' }` | Le lieu est débloqué sur la carte. |
| `{ seen: 'key' }` | Le sujet, le choix ou l'écouteur a déjà été vu. |
| `{ actorIn: ['who', 'room'] }` | Le personnage est dans cette salle. |
| `{ player: 'who' }` | Le joueur contrôle ce personnage. |

<a name="commands"></a>

### Commandes

Une commande est une clé de `CMD_KEYS` ; ses champs sont ceux du formulaire du Studio. Une chaîne seule est une réplique du héros.

| Commande | Forme | Fait |
|---|---|---|
| `say` | `{ say: [who, line], id?: id, shout?: true, voice?: id }` | Un personnage dit une réplique (une chaîne seule : le héros). |
| `walk` | `{ walk: target \| [x, y], who?: who }` | Un personnage marche vers une chose ou un point. |
| `face` | `{ face: target, who?: who }` | Un personnage se tourne à gauche, à droite ou vers une chose. |
| `pose` | `{ pose: [who, pose] }` | Un personnage prend une pose jusqu'à nouvel ordre. |
| `anim` | `{ anim: [who, pose], ms?: number, at?: … }` | Un personnage joue une pose une fois, avec des commandes à des images choisies. |
| `place` | `{ place: [who, at], face?: 'left' \| 'right' }` | Un personnage apparaît à un point, sans marcher. |
| `wait` | `{ wait: number }` | Attend ce nombre de millisecondes. |
| `parallel` | `{ parallel: [[cmd, …], …] }` | Joue plusieurs listes en même temps, jusqu'à la fin de toutes. |
| `camera` | `{ camera: … }` | Déplace la caméra d'une salle large : suivre, glisser, ou centrer sur une chose. |
| `play` | `{ play: [prop, animation] }` | Joue l'animation d'un accessoire. |
| `stopAnim` | `{ stopAnim: prop }` | Arrête l'animation en boucle d'un accessoire. |
| `launch` | `{ launch: { target: who, to: target \| [x, y], from?: target \| [x, y], height?: number, ms?: number, rotate?: number } }` | Lance une chose en arc balistique (présentation seulement). |
| `spring` | `{ spring: { target: who, axis?: 'x' \| 'y' \| 'rot', amplitude?: number, frequency?: number, damping?: number, ms?: number } }` | Fait osciller une chose puis la pose (présentation seulement). |
| `path` | `{ path: { target: who, points: [[x, y], …], ms?: number, orient?: true } }` | Déplace une chose le long d’un chemin lissé (présentation seulement). |
| `follow` | `{ follow: { target: who, leader: who, offset?: [x, y], ms: number } }` | Garde une chose près d’une autre un moment (présentation seulement). |
| `prop` | `{ prop: [prop, state] }` | Met un accessoire dans un état. |
| `show` | `{ show: target, fade?: number }` | Montre une chose cachée, avec un fondu possible. |
| `hide` | `{ hide: target, fade?: number }` | Cache une chose, avec un fondu possible. |
| `gain` | `{ gain: item }` | Le joueur reçoit un objet. |
| `lose` | `{ lose: item }` | Le joueur perd un objet. |
| `used` | `{ used: item }` | Marque des objets utilisés : gardés, grisés, proposés seulement à une règle qui les nomme. |
| `set` | `{ set: flag }` | Lève un drapeau (vrai, ou la valeur donnée). |
| `unset` | `{ unset: flag }` | Retire un drapeau. |
| `inc` | `{ inc: flag, by?: number }` | Ajoute à un drapeau compté comme un nombre. |
| `unlock` | `{ unlock: place }` | Débloque un lieu sur la carte. |
| `goto` | `{ goto: room, at?: id \| [x, y] }` | Emmène le joueur dans une salle, à une entrée ou un point. |
| `map` | `{ map: true }` | Ouvre la carte de voyage. |
| `moveActor` | `{ moveActor: [who, room], at?: id \| [x, y] }` | Déplace un personnage dans une autre salle. |
| `emit` | `{ emit: event }` | Déclenche un événement : les écouteurs de la salle, puis ceux du jeu. |
| `waitUntil` | `{ waitUntil: cond }` | Dans un script : attend que la condition soit vraie. |
| `waitEvent` | `{ waitEvent: event }` | Dans un script : attend que l'événement soit déclenché. |
| `switchPlayer` | `{ switchPlayer: char }` | Le joueur prend un autre personnage jouable. |
| `transfer` | `{ transfer: [item, to] }` | Donne un objet à un autre personnage jouable. |
| `custom` | `{ custom: command, args?: … }` | Lance une commande personnalisée : ses effets déclarés, puis son code navigateur. |
| `startScript` | `{ startScript: script }` | Démarre un script à sa première commande. |
| `stopScript` | `{ stopScript: script }` | Arrête un script jusqu'à ce qu'il redémarre. |
| `suspendScript` | `{ suspendScript: script }` | Suspend un script là où il en est : son étape, et pour une route sa position et l'attente restante, gardées pour `resumeScript`. |
| `resumeScript` | `{ resumeScript: script }` | Reprend un script suspendu ; une route seulement quand son personnage est revenu dans la salle de son étape courante. |
| `sfx` | `{ sfx: sfx, caption?: text }` | Joue un bruitage, avec une légende possible. |
| `music` | `{ music: … }` | Change la musique : un morceau, empiler, dépiler, arrêter, une fois, ou un jingle. |
| `toast` | `{ toast: text, id?: id }` | Affiche un court message en haut de l'écran. |
| `shake` | `{ shake: number }` | Secoue l'écran ce nombre de millisecondes. |
| `if` | `{ if: cond, then: [cmd, …], else?: [cmd, …] }` | Joue `then` si la condition est vraie, sinon `else`. |
| `once` | `{ once: [cmd, …], id?: id }` | Joue sa liste la première fois seulement. |
| `nth` | `{ nth: [[cmd, …], …], id?: id }` | Joue la liste suivante à chaque fois, puis la dernière. |
| `cycle` | `{ cycle: [[cmd, …], …], id?: id }` | Joue ses listes tour à tour, en boucle. |
| `random` | `{ random: [[cmd, …], …], id?: id }` | Joue une de ses listes au hasard (enregistré pour les rejeux). |
| `cutscene` | `{ cutscene: [cmd, …] }` | Joue une liste que le joueur peut passer. |
| `choice` | `{ choice: [{ id?: id, text: text, img?: image, if?: cond, once?: true, do: [cmd, …] }, …], screen?: { decor: image, title?: text } }` | Propose des options au joueur, chacune avec ses commandes ; une option avec `img` s'affiche en carte (l'image, son texte dessous), les cartes d'abord. Avec `screen`, le choix occupe tout l'écran sur son propre décor, un titre en haut, les options avec `img` debout dessus. |
| `minigame` | `{ minigame: minigame, params?: …, reads?: [flag, …], writes?: [flag, …], then?: [cmd, …] }` | Lance un mini-jeu, puis joue `then`. |
| `phone` | `{ phone: char, do: [cmd, …] }` | Un appel entrant d'un ou plusieurs personnages. |
| `guide` | `{ guide: { verb: verb, target: target, say: text }, id?: id }` | Une étape du tutoriel : attend ce verbe sur cette cible. |
| `talk` | `{ talk: char }` | Ouvre une conversation avec un personnage. |
| `hint` | `{ hint: true }` | Donne l'indice suivant de la salle. |
| `ending` | `{ ending: true, after?: [cmd, …] }` | La fin scellée : déchiffrée, grattée, fêtée, puis sa carte. |
| `reveal` | `{ reveal: true, after?: [cmd, …] }` | L'ancien nom de `ending` (retiré en 5.0). |
| `end` | `{ end: true, credits?: true, title?: true, keepPlaying?: true }` | Termine le jeu. |

<a name="objectives"></a>

### Objectifs (`GameDef.objectives[id]`)

| Champ | Type | Signifie |
|---|---|---|
| `title` | string | Ce que montre le journal de quêtes (traduit sous `objectives/<id>.title`). |
| `done` | cond | Accompli la première fois que cette condition est vraie après une action ; de préférence une condition qui le reste. |
| `optional` | boolean (facultatif) | Un objectif secondaire : hors du 100 % (`npm run solve -- --goal=100%`). |
| `parent` | string (facultatif) | L'objectif dont celui-ci est une étape : affiché sous lui. |

<a name="placeholders"></a>

### Marqueurs dans les textes

Écrits dans n’importe quel texte ; le reste entre accolades reste tel quel. Un aiguillage compare exactement `String(valeur)` du drapeau ; sans valeur qui corresponde (ou drapeau absent), il prend `*=`, sinon le premier texte. Pas d’imbrication, pas d’échappement : une alternative ne contient ni `{`, ni `}`, ni `|`. Le validateur signale un aiguillage mal formé, un drapeau qu’aucune commande ne pose, une valeur listée qu’aucun `set` n’écrit, et une valeur écrite que l’aiguillage ne liste pas sans `*=`.

| Marqueur | Rempli |
|---|---|
| `{hero}` | à l’affichage : le nom du héros actif (celui de sa variante) ; répliques, choix, regards, indices, toasts, sous-titres, noms d’objets, titres d’objectifs |
| `{<flag>?<value>=<text>\|…\|*=<text>}` | à l’affichage, après la traduction : le texte listé pour la valeur courante du drapeau (`{form?m=him\|f=her}`, `content{form?f=e\|*=}`) |
| `{item} {target} {name}` | dans une réplique par défaut, de genre ou de don : la chose visée, ce sur quoi on l’utilise, la cible |
| `{code:<id>} {hint:<id>}` | au démarrage, par Remix : le code d’une dimension couplée et son indice |

<a name="field-counts"></a>

### Ce que compte chaque champ (IR et empreinte)

Selon `core/ir-fields.ts` : `logic` est dans l’IR et dans le `logic` de l’empreinte ; `presentation` dans son `presentation` ; `both` se partage ; `meta` ne sert qu’aux outils.

Le jeu (`GameDef`) :

- **logic** : `schemaVersion`, `id`, `saveVersion`, `hero`, `players`, `hintItem`, `hintVoice`, `rules`, `scripts`, `events`, `globalTalk`, `start`, `reality`, `checkpoints`, `invariants`, `migrations`, `objectives`, `remix`, `variant`
- **both** : `verbs`, `characters`, `items`, `rooms`, `map`
- **presentation** : `title`, `renderer`, `stacks`, `audio`, `skin`, `ending`, `saves`, `settings`, `input`, `actorGap`, `ui`, `titleScreen`, `creditsScreen`, `credits`
- **meta** : `lang`, `offline`, `lint`, `i18n`, `assetBudgets`, `speedrun`

Une salle (`RoomDef`) :

- **logic** : `id`, `name`, `hotspots`, `look`, `on`, `talk`, `hints`, `onEnter`, `scripts`, `events`, `hero`, `anchors`
- **both** : `props`, `actors`, `exits`, `stage`
- **presentation** : `decor`, `music`, `renderer`
- **meta** : `description`, `furniture`

<!-- generated:end -->

---

[Modifier la source de cette page](https://github.com/Quest-n-Click/quest-n-click/edit/main/wiki/fr/create.dsl.md) · [Signaler une erreur](https://github.com/Quest-n-Click/quest-n-click/issues/new?title=%5Bbug%5D%20docs%3A%20create.dsl%20(fr%2C%204.8.0))
