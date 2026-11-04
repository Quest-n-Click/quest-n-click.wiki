# Le Reality Bridge : ce que c’est

> [English](EN-Bridge-What-It-Is) · Explication · Publiée, relue en partie par une personne · S'applique depuis : 4.2.5

Un jeu quest'n'click peut réagir à un fait du monde extérieur : un e-mail qui répond, un webhook appelé, un badge
présenté, une commande tapée dans un terminal. Le jeu, lui, ne touche jamais au réseau. Un service à part, le
**Reality Bridge**, transforme le fait en un court **signal** signé, et le jeu l’applique comme une entrée du joueur :
une fois, sauvegardé, rejouable hors ligne. Cette page dit quelles sont les pièces et pourquoi elles sont découpées
ainsi. Pour l’essayer : [Démarrage rapide](FR-Bridge-Demarrage-Rapide) ; pour en faire tourner un :
[Installer et lancer le Bridge](FR-Bridge-Installer-Et-Lancer).

<details><summary>Public, contexte, et statuts de ce sur quoi repose la page</summary>

> Public : auteur, administrateur · Contexte : Reality Bridge
>
> **Le Reality Bridge, profil `local` (SQLite)** · contrat : stable · vérifié par la CI (matrice de support de la 4.4.0, 2026-10-23) : Node 22.13+ avec node:sqlite, sous Ubuntu ; Chromium et WebKit de bout en bout · vérifications automatiques : jobs `reality`, `reality-xcheck` ; plan de CI `reality` ; 2 fichiers de tests · passes humaines : aucune · limites connues : `bridge-not-a-game-server`, `bridge-experimental-parts`
>
> **Le Reality Bridge, profil `distributed` (Postgres)** · contrat : expérimental · vérifié par la CI (matrice de support de la 4.4.0, 2026-10-23) : Postgres 16 en CI ; Le profil de qualification : HTTPS, trois instances (ops/qualify/) · vérifications automatiques : jobs `bridge-postgres`, `deployment-smoke` ; plan de CI `reality` ; 1 fichier de tests · passes humaines : `bridge-postgres-https` pas faite ([#77](https://github.com/Quest-n-Click/quest-n-click/issues/77)) · limites connues : `bridge-not-a-game-server`, `bridge-experimental-parts`
>
> **Les connecteurs (email, Telnet, SSH, Open Badges)** · contrat : expérimental · vérifié par la CI (matrice de support de la 4.4.0, 2026-10-23) : Node 22 sous Ubuntu (Telnet et SSH pas sous Windows) · vérifications automatiques : jobs `connectors`, `connector-archive-e2e` ; plan de CI `reality` ; 3 fichiers de tests · passes humaines : `connectors-real-security` pas faite ([#79](https://github.com/Quest-n-Click/quest-n-click/issues/79)) · limites connues : `bridge-not-a-game-server`, `bridge-experimental-parts`

</details>

<a name="overview"></a>

## Ce que c’est

Trois mains portent un fait jusqu’au joueur, chacune vérifiant la précédente :

| Pièce | Tourne où | Fait | Détient |
|---|---|---|---|
| Un **connecteur** (e-mail, Telnet, SSH, Open Badges, ou le webhook de démonstration du Bridge) | son propre processus, à côté du Bridge | lit l’entrée extérieure comme hostile, la rattache à un joueur, propose un signal déclaré avec une clé de déduplication | son propre jeton Biscuit, ses propres secrets (un mot de passe de boîte mail, une clé d’hôte) |
| Le **Bridge** (`bridge/src/`, le paquet `@quest-n-click/bridge`) | un petit service Node | autorise le connecteur (Biscuit), vérifie le signal contre le manifeste du jeu, déduplique, le numérote par joueur, le signe (Ed25519), le garde jusqu’à l’accusé de réception du joueur | la clé qui signe les événements, les empreintes des capacités des joueurs, les signaux |
| Le **joueur** (le jeu dans le navigateur) | l’appareil du joueur | vérifie la signature avant de lire quoi que ce soit, applique le signal comme un événement, sauvegarde, puis accuse réception | une capacité qui lit et acquitte ses propres signaux, rien d’autre |

Un signal n’est qu’un identifiant pris dans une liste finie que le jeu déclare (`mail.answer.correct`) : aucun texte,
aucune adresse, aucune charge venue de l’extérieur n’atteint le jeu. Il arrive comme l’événement du jeu du même nom.
Le moteur l’applique au plus une fois, comme une entrée de la session, sauvegardée avant l’accusé de réception
(`src/engine/reality/protocol.ts` vérifie, `WorldSignalPort` est le transport, et un jeu sans `reality` ne charge rien
de ce code).

Le Bridge existe depuis la 4.1.1, les quatre connecteurs depuis la 4.1.9, plusieurs instances et plusieurs tenants sur
un même stockage depuis la 4.1.10. Son profil `local` (SQLite) est **stable** ; son profil `distributed` (Postgres,
plusieurs instances) et les connecteurs sont **expérimentaux** ([Stabilité et support](FR-Demarrer-Stabilite)).

<a name="why"></a>

## Pourquoi

- **Le jeu reste un jeu.** Un jeu est une page statique et une PWA : pas de socket, pas de secret, rien qui exécute ce
  qui vient de l’extérieur. Tout ce qui parle à des inconnus vit dans des processus que le jeu ne charge jamais ; le
  build du jeu ne contient rien de `connectors/` (vérifié par `tools/dist.ts`).
- **Une preuve qui n’a pas besoin du monde.** Comme un signal est un identifiant fini appliqué comme une entrée, le
  solveur peut prouver un jeu dans un monde qui ne répond jamais, dans les mondes que l’auteur scénarise, et dans un
  monde hostile, sans contacter aucun service ([Garanties](FR-Bridge-Garanties#proof)).
- **Une question, un mécanisme.** Biscuit répond à « qui peut proposer quoi » sur le Bridge ; une signature répond à
  « qu’est-ce que le Bridge a accepté » entre les mains du joueur. Un jeton volé à une étape n’ouvre pas la suivante
  ([Sécurité : Biscuit et signatures](FR-Bridge-Securite)).
- **Les vrais réseaux répètent et perdent.** La livraison se fait au moins une fois, appliquée une fois : chaque étape
  peut réessayer avec la même clé, et la sauvegarde se souvient de ce qui a été appliqué
  ([Garanties](FR-Bridge-Garanties#duplicates)).

<a name="alternatives"></a>

## Les options écartées

- **Le jeu qui appelle lui-même les services.** Écarté : cela mettrait des sockets, des secrets et du texte non fiable
  dans le joueur, et ferait dépendre une preuve du réseau.
- **COSE au lieu d’un JWS compact** pour le signal signé : il faudrait un décodeur CBOR dans le joueur, pour rien
  qu’un JWS n’offre déjà ici. Il reste la solution de repli si un navigateur pris en charge abandonne Ed25519 (D15,
  `docs/dev/reality-spike.md`).
- **Biscuit dans le joueur.** Le joueur ne voit jamais de Biscuit : il détient une capacité étroite, lire et acquitter
  (D16).
- **Une livraison « exactement une fois ».** Promise nulle part : la livraison est au moins une fois, appliquée de
  façon idempotente, un effet logique par clé (ADR 0008).
- **Des clés par tenant dérivées par construction**, qui rendraient implicite le tenant d’un signal. Écarté : le
  joueur ne peut pas vérifier une dérivation dont il ne détient pas la racine. Un signal nomme plutôt son contexte
  (ADR 0010).

<a name="trade-offs"></a>

## Les compromis

- Deux formats à maintenir (Biscuit et le JWS), une vérification croisée de Biscuit en Rust dans la CI
  (`npm run reality:xcheck`), des clés à faire tourner.
- Un auteur déclare chaque signal, et un signal `required` nomme une solution de repli que le joueur peut utiliser à
  la place : plus à écrire, et le jeu doit pouvoir se finir sans aucun extérieur.
- Un opérateur fait tourner un service de plus (et un processus par connecteur), avec son stockage, ses clés et ses
  sauvegardes.

> **Limite** · `bridge-not-a-game-server`
> Le Bridge porte des signaux déclarés de l’extérieur vers le jeu d’un joueur. Il n’exécute aucune logique de jeu, ne
> détient aucune sauvegarde, et ne partage pas l’état d’un jeu entre joueurs.

> **Limite** · `bridge-experimental-parts`
> Les connecteurs et le profil `distributed` sont expérimentaux : chaque test de contrat et d’abus tourne en CI, mais
> personne n’a encore fait tourner un connecteur contre un vrai fournisseur d’e-mail, un vrai badge ou un terminal
> exposé sur un réseau, ni le profil `distributed` derrière un vrai domaine pendant 24 à 48 heures.

<a name="decisions"></a>

## Décisions et ADR

- [ADR 0007](https://github.com/Quest-n-Click/quest-n-click/blob/95341b04ba5991ace3b1a885e31250bc080fdb21/docs/dev/adr/0007-biscuit-and-signed-events.md) : Biscuit autorise un connecteur ; une signature
  atteste un événement.
- [ADR 0008](https://github.com/Quest-n-Click/quest-n-click/blob/95341b04ba5991ace3b1a885e31250bc080fdb21/docs/dev/adr/0008-connector-sdk.md) : un connecteur est un processus à part, derrière un petit SDK.
- [ADR 0009](https://github.com/Quest-n-Click/quest-n-click/blob/95341b04ba5991ace3b1a885e31250bc080fdb21/docs/dev/adr/0009-reality-store.md) : le Bridge garde son état derrière un stockage asynchrone.
- [ADR 0010](https://github.com/Quest-n-Click/quest-n-click/blob/95341b04ba5991ace3b1a885e31250bc080fdb21/docs/dev/adr/0010-signal-v2.md) : un signal signé nomme le contexte pour lequel il a été signé.
- Les mesures du spike derrière D15 et D16 : [`docs/dev/reality-spike.md`](https://github.com/Quest-n-Click/quest-n-click/blob/95341b04ba5991ace3b1a885e31250bc080fdb21/docs/dev/reality-spike.md) ; les
  modèles de menace : [`docs/dev/THREAT-MODEL.md`](https://github.com/Quest-n-Click/quest-n-click/blob/95341b04ba5991ace3b1a885e31250bc080fdb21/docs/dev/THREAT-MODEL.md) et
  [`docs/dev/threat-models/`](https://github.com/Quest-n-Click/quest-n-click/blob/95341b04ba5991ace3b1a885e31250bc080fdb21/docs/dev/threat-models/README.md).

---

[Modifier la source de cette page](https://github.com/Quest-n-Click/quest-n-click/edit/main/wiki/fr/bridge.what-it-is.md) · [Signaler une erreur](https://github.com/Quest-n-Click/quest-n-click/issues/new?title=%5Bbug%5D%20docs%3A%20bridge.what-it-is%20(fr%2C%204.6.0))
