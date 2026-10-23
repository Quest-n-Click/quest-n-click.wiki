# Glossaire bilingue

> [English](EN-Index-Glossary) · Type : index · Public : joueur, administrateur, auteur, contributeur · Contexte : navigateur du joueur, dépôt du moteur, projet créé, Studio local, Studio hébergé, Reality Bridge · Statut : générée

- **aperçu** (aussi : preview, aperçu partagé ; anglais : preview). Sur un Studio d'équipe, un build d'une révision que les membres peuvent jouer sans serveur de développement.
- **bail** (aussi : verrou, bail exclusif, lease ; anglais : lease). Sur un Studio d'équipe, le droit d'écrire un pan pendant un court moment, tenu par un seul membre. Un autre membre qui écrit le même pan est refusé avec une 423 jusqu'à la fin du bail. → [Écriture refusée sur le Studio hébergé : pan verrouillé (423)](FR-Equipe-Ecriture-Refusee-423)
- **bloquant** (aussi : gated ; anglais : gated). Se dit d'une vérification dont l'échec bloque une fusion ou une release, par opposition à celle qui est seulement rapportée (un ensemble de mutation bloquant, par exemple).
- **build** (aussi : construction, build publié ; anglais : build). Le jeu statique produit depuis les sources (npm run build), prêt à héberger ; sur un Studio d'équipe, un build peut être publié depuis une révision.
- **candidat** (aussi : candidate, exécution candidate ; anglais : candidate). Une exécution du workflow candidate sur un commit : les vérifications qu'une release demande, dont la release publie ensuite les artefacts sans les changer.
- **cliquet** (aussi : ratchet, plancher ; anglais : ratchet). Un plancher qui ne fait que monter : les planchers de couverture et la référence de qualité. Un nouveau test le relève ; passer en dessous échoue.
- **GameIR** (aussi : représentation intermédiaire, npm run ir ; anglais : GameIR). La représentation intermédiaire du jeu : ses salles, règles, sujets, scripts et objectifs, chacun avec le fichier et la ligne qui l'ont écrit (ADR 0013).
- **pan** (aussi : span ; anglais : span). Sur un Studio d'équipe, la partie du jeu qu'une écriture touche (une salle, un fichier). Les baux se prennent pan par pan.
- **passe** (aussi : passe de terrain, pass ; anglais : pass). Un test fait à la main par une personne sur un candidat (un vrai téléphone, un vrai hébergeur), rapporté comme non lancé, bloqué, échoué ou réussi.
- **preuve** (aussi : proof, preuve exhaustive ; anglais : proof). Une exploration par le solveur de chaque état atteignable depuis une nouvelle partie, à la recherche de blocages. Son résultat vaut dans les limites qu'il énonce.
- **report** (aussi : carry, passe reportée ; anglais : carry). Une passe reportée sur un nouveau candidat quand aucun fichier de sa surface n'a changé, sous forme d'attestation en attente que le mainteneur approuve.
- **révision** (aussi : revision ; anglais : revision). Sur un Studio d'équipe, un état du jeu dans le journal du serveur. Une écriture nomme la révision dont elle part ; si les fichiers ont changé depuis, elle est refusée avec une 409. → [Écriture refusée sur le Studio hébergé : révision de base périmée (409)](FR-Equipe-Ecriture-Refusee-409)
- **session** (aussi : .wsrun, session enregistrée ; anglais : session). Une partie enregistrée qu'on peut rejouer (un playtest, le fichier .wsrun d'un speedrun).
- **surface** (aussi : surface de passe ; anglais : surface). Les fichiers dont une passe dépend (docs/dev/surfaces.json) : quand l'un d'eux change, la passe est à refaire.
- **témoin** (aussi : witness, recherche de témoin, chemin gagnant ; anglais : witness). Un chemin d'une nouvelle partie jusqu'à une fin, trouvé par le solveur. Il montre que le jeu peut être fini ; il ne montre pas qu'il ne peut pas se bloquer.
- **transaction** (anglais : transaction). Sur un Studio d'équipe, un ensemble de changements écrits ensemble en une seule révision, ou pas du tout.

## Autres noms

- bail → [Écriture refusée sur le Studio hébergé : pan verrouillé (423)](FR-Equipe-Ecriture-Refusee-423)
- conflit → [Écriture refusée sur le Studio hébergé : révision de base périmée (409)](FR-Equipe-Ecriture-Refusee-409)
- conflit de verrou → [Écriture refusée sur le Studio hébergé : pan verrouillé (423)](FR-Equipe-Ecriture-Refusee-423)
- environnement → [Variables d'environnement](FR-Reference-Variables-D-Environnement)
- erreurs du Reality Bridge → [Dépannage du Bridge et des connecteurs](FR-Bridge-Depannage)
- exercice de restauration → [Exercice de restauration sur une installation vierge](FR-Clever-Exercice-De-Restauration)
- pan verrouillé → [Écriture refusée sur le Studio hébergé : pan verrouillé (423)](FR-Equipe-Ecriture-Refusee-423)
- reprise après sinistre → [Exercice de restauration sur une installation vierge](FR-Clever-Exercice-De-Restauration)
- révision périmée → [Écriture refusée sur le Studio hébergé : révision de base périmée (409)](FR-Equipe-Ecriture-Refusee-409)
- RPO → [Exercice de restauration sur une installation vierge](FR-Clever-Exercice-De-Restauration)
- variables d'env → [Variables d'environnement](FR-Reference-Variables-D-Environnement)
- x-studio-base → [Écriture refusée sur le Studio hébergé : révision de base périmée (409)](FR-Equipe-Ecriture-Refusee-409)
