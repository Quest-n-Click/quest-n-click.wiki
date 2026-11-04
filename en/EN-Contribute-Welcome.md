# Welcome

> [Français](FR-Contribuer-Bienvenue) · Explanation · Published, reviewed by a person · Applies from: 4.4.0

quest'n'click is a small project with one maintainer, @wanoo. A contribution is welcome when it is small, tested and
explained: a bug fix with its regression test, a missing case of the validator, a clearer page. This page says why the
project works the way it does; the pages it links say how.

<details><summary>Audience, context, and the statuses of what this page rests on</summary>

> Audience: contributor · Context: engine repository

</details>

<a name="why"></a>

## Why the project works this way

**A game is data, never code.** The engine in `src/engine/` reads a game folder `games/<id>/` and knows nothing else
about it. That is what lets the validator, the solver, the replay, the Studio and an AI assistant all read and check the
same content. A change to the engine keeps that promise: gameplay stays declarative in `games/<id>/`, and geometry
stays in `layout/*.json` (see [Architecture](EN-Contribute-Architecture)).

**Most mechanics already exist.** Before asking for a new command or field, read the classic mechanics of the genre
([Classic mechanics](EN-Create-Classic-Mechanics), the old `docs/en/CLASSICS.md`): insult fights, melting items, patrols,
haggling and cross-character puzzles are combinations of rules, flags, scripts and events the engine already has. A
request for something new starts from the feature issue template, after that page.

**Every claim has a check.** The project prefers a gate that fails to a promise that drifts. Coverage floors only rise
([The coverage ratchet](EN-Contribute-Coverage-Ratchet)), the engine's behaviour is frozen in a baseline
([The quality baseline](EN-Contribute-Quality-Baseline)), and every surviving mutant is named with its reason
([Mutation testing](EN-Contribute-Mutation-Testing)). What only people and real devices can check is a field pass,
reported in each release ([Field passes](EN-Contribute-Field-Passes)).

**What is public is a promise; the rest may move.** The public DSL, the save envelope and the plugin contracts follow
semantic versioning from v3 on, except on the 4.1.8–4.1.15 incubation line, where a break was documented with a
migration ([Stability and support](EN-Start-Stability)). Internal modules are not compatibility promises unless a
page says otherwise ([Import boundaries](EN-Contribute-Import-Boundaries#public-and-internal)).

<a name="how-to-help"></a>

## How a contribution goes

1. Prepare the machine once: [Developer setup](EN-Contribute-Developer-Setup).
2. Read the code with [Architecture](EN-Contribute-Architecture), then walk the [Code tour](EN-Contribute-Code-Tour)
   (half an hour).
3. Change one thing, with the loop of [The dev loop](EN-Contribute-Dev-Loop). Keep it small; a bug fix comes with the
   test that would have caught it.
4. Name the branch, the pull request and the fragment of the CHANGELOG as [Conventions](EN-Contribute-Conventions)
   says.
5. Run the checks of [Before a pull request](EN-Contribute-Before-A-Pull-Request), open the pull request from the template, and
   read what CI says ([CI explained](EN-Contribute-CI)).

Working with an AI assistant is expected and has its own rules: [Contributing with AI agents](EN-Contribute-AI-Agents).

> **Limit** · `private-assets`
> Never add private source assets, or material whose commercial rights are unclear. Every asset of the sample game is
> CC BY 4.0 ([Licences and credits](EN-Contribute-Licences-And-Credits)).

<a name="conduct"></a>

## Conduct and security

Everyone here follows the [Code of conduct](EN-Contribute-Code-Of-Conduct). A vulnerability is reported privately,
never in a public issue: [Security policy](EN-Contribute-Security-Policy). How decisions are made, and who makes them,
is in [Governance](EN-Contribute-Governance) and [Decisions and ADRs](EN-Contribute-Decisions).

<a name="decisions"></a>

## Decisions and ADRs

- The public development documentation lives in `docs/dev/`, in English; disagreements are arbitrated by the maintainer and the exchange is committed there ([D3](https://github.com/Quest-n-Click/quest-n-click/blob/95341b04ba5991ace3b1a885e31250bc080fdb21/docs/dev/DECISIONS.md)).
- [ADR 0030](https://github.com/Quest-n-Click/quest-n-click/blob/95341b04ba5991ace3b1a885e31250bc080fdb21/docs/dev/adr/0030-documentation-from-wiki-sources.md): the documentation is generated from
  `wiki/`; this page is one of its sources.

---

[Edit the source of this page](https://github.com/Quest-n-Click/quest-n-click/edit/main/wiki/en/contribute.welcome.md) · [Report an error](https://github.com/Quest-n-Click/quest-n-click/issues/new?title=%5Bbug%5D%20docs%3A%20contribute.welcome%20(en%2C%204.6.0))
