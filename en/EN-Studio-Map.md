# Map

> [Français](FR-Studio-Carte) · How-to · Published, reviewed by a person · Applies from: 4.2.3

The Map tab groups what the game already names into the scenario's chapters, puzzles and characters, shows where
each piece is written, and lists what no grouping names yet. It only refers to the content: it never changes it.

<details><summary>Audience, context, and the statuses of what this page rests on</summary>

> Audience: author · Context: local Studio
>
> **The local Studio** · contract: stable · verified by CI (support matrix of 4.4.0, 2026-10-23): Chromium end to end (the Studio's checks); Windows: the unit suite only · automated checks: jobs `e2e`, `windows`; CI plan `e2e`, `windows`; 2 test files · people's passes: `studio-hero-matrix` not run ([#238](https://github.com/Quest-n-Click/quest-n-click/issues/238)) · known limits: `not-declared`

</details>

<a name="what-you-get"></a>

## What you get

A `games/<id>/groupings.json` that sorts rooms, rules, topics, items, characters, objectives and checkpoints into
chapters, puzzles and characters, and a map that says, for each reference, the `file:line` that writes it.

<a name="context-and-versions"></a>

## Context and versions

The local Studio and a hosted Studio (where a reviewer reads it without editing), from 4.2.3; not the demo Studio,
which says "The scenario map needs the dev server or a hosted Studio." On a team Studio the map and the semantic diff
work together: [Map and semantic diff](EN-Team-Map-And-Diff).

<a name="prerequisites"></a>

## Prerequisites

- The Studio running ([overview](EN-Studio-Overview)).

<a name="where-to-run"></a>

## Where to run the commands

In the browser, on the Map tab.

<a name="steps"></a>

## Steps

<!-- step: new -->
1. **New grouping**: a **Title** and a **Kind**, chapter, puzzle or character.

<!-- step: refs -->
2. Add its references, each something the game already names:

   | Reference | Names |
   |---|---|
   | `<room id>` | A room |
   | `<rule or topic id>` | A rule or a talk topic |
   | `item:<id>` | An item |
   | `char:<id>` | A character |
   | `objective:<id>` | An objective |
   | `checkpoint:<id>` | A checkpoint |

<!-- step: save -->
3. **Save**. Each reference is then shown with the `file:line` that writes it, or "not declared" when the game does
   not know it. **Edit** changes a grouping, **Delete the grouping** removes it.

<!-- step: ungrouped -->
4. Read **Not in any grouping**: the rooms, characters, items, objectives and checkpoints no grouping names yet
   ("Everything is in a grouping." when none is left).

> **Guarantee** · `groupings-only` · referenced · executed on `85346d670dff` · scope reviewed
> A grouping only refers: saving it writes `groupings.json` alone, never the content. Adding then deleting a grouping
> leaves every content file as it was.

> **Limit** · `not-declared`
> The map is derived at each read from the IR's provenance and the groupings, never stored. Ids written by code, and
> the ids of lines or steps, are not in the IR's provenance: they show as "not declared" even when the game uses them.

<a name="checks"></a>

### What a groupings file must be

Saving refuses a file that breaks one of these, and says each problem:

- `groupings` is a list of at most 500 groupings, and nothing else is in the file;
- a grouping's `id` is lowercase letters, digits and `-` (64 characters at most), unique;
- `kind` is `chapter`, `puzzle` or `character`;
- `title` is a text of 1 to 200 characters, without control characters;
- `refs` is a list of at most 500 references, each without spaces (200 characters at most), none named twice;
- no other field.

A `groupings.json` edited by hand is read as far as it can be: the readable groupings are mapped, the others are said.

<a name="expected-result"></a>

## Expected result, and how to check it

Each reference shows a `file:line`; `git diff` shows `games/<id>/groupings.json` changed and nothing else.

<a name="common-errors"></a>

## Common errors

| Symptom | Cause | Fix |
|---|---|---|
| `groupings[n].id must be lowercase letters, digits and -` | A capital, a space or another sign in the id | Rename it |
| `groupings[n].refs[k] must be a reference without spaces` | A space in a reference | Use the id as the game writes it |
| A reference shows "not declared" | The game does not know it, or it is written by code | Check the id; a code-made id stays "not declared" |

<a name="files-changed"></a>

## Files or data changed

`games/<id>/groupings.json` only (on a hosted Studio, a span of its own).

<a name="recovery"></a>

## Recovery or going back

The header's Undo does not cover the groupings: use git (`git checkout -- games/<id>/groupings.json`) or delete the
grouping.

<a name="references"></a>

## References

- [`tools/studio/scenario-map.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/85346d670dff4b6c686e507f78533ff95a07f28b/tools/studio/scenario-map.ts), [`src/studio/map-tab.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/85346d670dff4b6c686e507f78533ff95a07f28b/src/studio/map-tab.ts).
- The routes `GET/PUT groupings` and `GET map`: [Studio API](EN-Studio-API). The world map of exits is a different
  thing: [World map](EN-Create-World-Map).

---

[Edit the source of this page](https://github.com/Quest-n-Click/quest-n-click/edit/main/wiki/en/studio.map.md) · [Report an error](https://github.com/Quest-n-Click/quest-n-click/issues/new?title=%5Bbug%5D%20docs%3A%20studio.map%20(en%2C%204.7.1))
