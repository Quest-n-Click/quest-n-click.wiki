# Notes

> [Français](FR-Studio-Notes) · How-to · Published, reviewed by a person · Applies from: 4.2.1

The Notes tab is the shared log of the game, `games/<id>/notes.json`: you, your teammates and any AI leave notes
there about a panel, a room, an entity or anything, and answer each other.

<details><summary>Audience, context, and the statuses of what this page rests on</summary>

> Audience: author · Context: local Studio
>
> **The local Studio** · contract: stable · verified by CI (support matrix of 4.4.0, 2026-10-23): Chromium end to end (the Studio's checks); Windows: the unit suite only · automated checks: jobs `e2e`, `windows`; CI plan `e2e`, `windows`; 2 test files · people's passes: `studio-hero-matrix` not run ([#238](https://github.com/Quest-n-Click/quest-n-click/issues/238)) · known limits: none listed on this page

</details>

<a name="what-you-get"></a>

## What you get

A note the AI reads with `get_notes` (or by reading `notes.json`), its answer shown live in the Studio, and the whole
conversation kept with the game, in git.

<a name="context-and-versions"></a>

## Context and versions

The local Studio, engine repository or created project; the demo Studio keeps its notes in the browser (and its
patch). True from 4.2.1. A hosted Studio adds comments to the same tab ([Comments](EN-Team-Comments)).

<a name="prerequisites"></a>

## Prerequisites

- The Studio running ([overview](EN-Studio-Overview)).

<a name="where-to-run"></a>

## Where to run the commands

In the browser, on the Notes tab (and at the bottom of a room in the Rooms tab, under a panel in the Storyboard tab).

<a name="steps"></a>

## Steps

<!-- step: write -->
1. **Write a note** in the composer: **about** (a panel id, a room id, `room.entity`, or empty for a general note),
   **author** (defaults to `you`, and is remembered), the text. Ctrl/Cmd+Enter adds it. The note gets an id and the
   time (`at`, an ISO date); `notes.json` is created on the first note.

<!-- step: read -->
2. **Read the log.** The whole log, newest first, grouped by `about`: a room, a panel or an entity is tagged, with
   "Open in Rooms" or "Open in Storyboard". Filters: free text, about (rooms with their entities, panels, others),
   author. Each note shows its author and time.

<!-- step: answer -->
3. **Reply** pre-fills `about` with the note's; **Edit** changes a note in place (its text trimmed, `edited` set to
   now; its time, author and place in the log unchanged); **Delete** removes it.

<!-- step: elsewhere -->
4. **Notes where you work.** Notes about a room or one of its entities also appear at the bottom of that room's
   section in the Rooms tab ("Notes (n)", with a box to add one); notes about a panel appear under the panel in the
   Storyboard tab.

<a name="with-an-ai"></a>

### Working with an AI through notes

- An agent connected through MCP writes notes with `add_note`; its author is the MCP client's name, else `ai`. It reads
  them with `get_notes` ([Local MCP: setting up each client](EN-Studio-MCP-Setup)).
- An AI without MCP edits the files; the Studio reloads (it watches the files), you see the result and answer in Notes
  or in the Storyboard, and the AI reads `notes.json` back. Git carries the history.
- Without an API key, the Assistant's **Send as a task to the AI agent** writes a note with `task: true`; the Notes tab
  tags it "task" ([The Assistant](EN-Studio-Assistant#no-key-tasks)).

The log follows changes on disk: a note an AI writes shows up without a reload.

<a name="expected-result"></a>

## Expected result, and how to check it

The note shows at the top of the log, and `games/<id>/notes.json` holds it: `{ id, about, author, text, at, edited? }`.

<a name="common-errors"></a>

## Common errors

| Symptom | Cause | Fix |
|---|---|---|
| `` `text` is required `` (400) | An empty note | Write something |
| `no such note: "<id>"` (404) | The note was deleted meanwhile (by you, a teammate, an AI) | Reload the log |

<a name="files-changed"></a>

## Files or data changed

`games/<id>/notes.json` only.

<a name="recovery"></a>

## Recovery or going back

The header's Undo does not cover notes; a deleted note comes back with git (`git checkout -- games/<id>/notes.json`).

<a name="references"></a>

## References

- [`src/studio/notes.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/39dbd36027e6d11e4d1f338c0c3620d1028ee166/src/studio/notes.ts); the operations `getNotes`, `addNote`, `editNote`, `deleteNote` of
  [`studio-server/src/ops/core.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/39dbd36027e6d11e4d1f338c0c3620d1028ee166/studio-server/src/ops/core.ts).
- The routes `GET/POST notes`, `PUT/DELETE notes/:id`: [Studio API](EN-Studio-API). Working with an AI in general:
  [Working with an AI](EN-Create-Working-With-An-AI).

---

[Edit the source of this page](https://github.com/Quest-n-Click/quest-n-click/edit/main/wiki/en/studio.notes.md) · [Report an error](https://github.com/Quest-n-Click/quest-n-click/issues/new?title=%5Bbug%5D%20docs%3A%20studio.notes%20(en%2C%204.7.2))
