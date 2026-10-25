# Content principles and the identity contract

> [Français](FR-Creer-Principes) · Explanation · Published, reviewed by a person · Applies from: 4.3.0

Why a quest'n'click game is written as data, why its geometry lives in a separate file, and why everything a save
remembers carries a stable id.

<details><summary>Audience, context, and the statuses of what this page rests on</summary>

> Audience: author · Context: engine repository, created project

</details>

<a name="overview"></a>

## Writing the game content

This page and the other "Create a game" pages are for whoever writes the story: the rooms, the lines, the puzzles.
They describe the format the engine reads. You never need to touch the engine (`src/engine/`): the whole game lives in
one folder, `games/<id>/` in the engine repository, `game/` in a project made with `quest-n-click create`
([layout of both](EN-Create-Project-Layout)).

The full types, with their comments, are in [`src/engine/core/types.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/47dccf1b4b157d628605f87d7a89ba0270ad4283/src/engine/core/types.ts), which
re-exports the files of `src/engine/core/types/` (split by subject in 4.1.0). Your editor offers them as autocomplete.
The generated [DSL reference](EN-Create-DSL-Reference) lists every command and condition.

These pages replace the old `docs/en/CONTENT_GUIDE.md`, split by question. Since the 4.5 switch-over, that old file is
a transition page: it keeps every old anchor, each old heading links to its new destinations here, and a fallback link
to `blob/v4.4.0/docs/en/CONTENT_GUIDE.md` always works.

<a name="principles"></a>

## The principles

1. **Content, not code.** The content is made of data: objects, lists, texts. No functions. That is what lets the
   engine check the game on its own (`npm run validate`) and prove it can be finished (`npm run solve`).
2. **Logic on one side, geometry on the other.** You write *what happens* in `rooms/<room>.ts`. *Where things are*
   (clickable rectangles, character positions, the walkable area) lives in `layout/<room>.json`, placed with the mouse
   in the placement editor (`npm run dev`, then `?edit=<room>`) or in the Studio. You never type coordinates by hand,
   except for a one-off scripted move ([geometry](EN-Create-Geometry)).
3. **Nothing is a dead end.** Every action gets a response. With no written reaction, the engine answers with the
   game's fallback responses ([reactions](EN-Create-Reactions#fallbacks)).
4. **Logical coordinates.** A backdrop measures 640 × 400, origin top-left. A character is placed by its feet.

> **Limit** · `custom-code-is-code`
> "No functions" holds for the content. What a game really needs beyond the DSL, a custom command or a minigame, is
> TypeScript of its own beside the content, named in the game and declaring its effects
> ([custom code](EN-Create-Custom-Code)).

<a name="identity-contract"></a>

## The v3 identity contract

New games set `schemaVersion: 3` in `game.ts` (the template does). Anything whose execution position survives in a
save has an explicit, unique id: every `Rule`, `TalkTopic`, `Choice`, `EventRule`, and every `once`, `nth`, `cycle` or
`random` block. A `ScriptDef` already has an id and adds one `stepIds` entry per top-level command. The validator
rejects a v3 game with a missing or duplicate id (`… requires a stable "id" in schema v3`,
`duplicate stable id "…"`, `schema v3 script needs one stable step id per command`). Reordering content or
translating a text therefore does not change the meaning of a save.

```ts
schemaVersion: 3,
// …
{ id: 'open.pantry', verb: 'open', a: 'pantry', do: […] }
{ id: 'ask.key', topic: 'Where is the key?', do: […] }
{ once: […], id: 'arrival.first' }
{ id: 'clock', stepIds: ['wait', 'chime'], do: [{ wait: 1000 }, { sfx: 'chime' }] }
```

Lines can carry ids too (`{ say: [...], id }`, `{ id, text }` in a list): translations and voice clips then follow the
id, not the line's position (`npm run ids -- --lines`).

`npm run ids -- --write --map` writes those ids into an existing game, with the migration step its saves need; how
to rename an id later without breaking saves is on [state and saves](EN-Create-State-And-Saves#renaming-an-id).
`compileGame(source)` ([`src/engine/core/define.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/47dccf1b4b157d628605f87d7a89ba0270ad4283/src/engine/core/define.ts)) clones and normalises the
authoring source once; a v3 result is frozen, so a tool that tries to change it fails at once. The engine, the
validator, the solver, the replay and the puzzle tools all consume that same compiled representation. Read the
[v2 → v3 upgrade notes](EN-Install-Upgrade-Notes-V2-To-V3) before converting an existing game.

> **Limit** · `ids-not-renames`
> Stable ids protect a save against reordering and translation. They do not protect it against a rename: changing an
> id is a change of meaning, which needs a migration step (`migrations` in `game.ts`).

<a name="why"></a>

## Why

A game has to be checked, saved, translated, compared between two revisions, edited by the Studio and an assistant,
and proved finishable by a machine. A function inside the content can do none of that: no tool can read what it
does without running it. Data can be read by all of them. The solver even runs the real engine on that data, so what
it proves, a player can do ([what the solver proves](EN-Create-What-The-Solver-Proves)).

Geometry is apart because it is edited differently (with the mouse, against the picture) and changes for different
reasons (a new backdrop moves every rectangle, not a single rule).

<a name="alternatives"></a>

## Alternatives set aside

- **Scripts in a general-purpose language** (callbacks in the content): flexible, but the validator, the solver, the
  Studio and the translation tools would lose sight of the game.
- **Ids by position** (the schema 2 rule: a topic is `<room>.<actor>.<index>`): no work for the author, but inserting
  a topic or translating a text shifted what an old save meant. Schema 3 made the ids explicit.

<a name="trade-offs"></a>

## Trade-offs

Some ideas take a custom command instead of three lines of code, and the DSL grows slowly, one primitive per real
need. Writing ids is extra work; `npm run ids -- --write` does most of it.

<a name="decisions"></a>

## Decisions and ADRs

- [ADR 0002, content is data; the code a game needs is trusted and named](https://github.com/Quest-n-Click/quest-n-click/blob/47dccf1b4b157d628605f87d7a89ba0270ad4283/docs/dev/adr/0002-declarative-content.md)
- [ADR 0003, the solver runs the real engine](https://github.com/Quest-n-Click/quest-n-click/blob/47dccf1b4b157d628605f87d7a89ba0270ad4283/docs/dev/adr/0003-solver-runs-the-engine.md)
- [ADR 0026, saves across revisions](https://github.com/Quest-n-Click/quest-n-click/blob/47dccf1b4b157d628605f87d7a89ba0270ad4283/docs/dev/adr/0026-saves-across-revisions.md)
- Source: [`src/engine/core/content-ids.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/47dccf1b4b157d628605f87d7a89ba0270ad4283/src/engine/core/content-ids.ts) (the stable ids),
  [`src/engine/core/define.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/47dccf1b4b157d628605f87d7a89ba0270ad4283/src/engine/core/define.ts) (`compileGame`).

---

[Edit the source of this page](https://github.com/Quest-n-Click/quest-n-click/edit/main/wiki/en/create.principles.md) · [Report an error](https://github.com/Quest-n-Click/quest-n-click/issues/new?title=%5Bbug%5D%20docs%3A%20create.principles%20(en%2C%204.5.4))
