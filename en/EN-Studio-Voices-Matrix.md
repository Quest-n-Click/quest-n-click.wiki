# Voices and the heroes × languages matrix

> [Français](FR-Studio-Matrice-Des-Voix) · How-to · Published, reviewed by a person · Applies from: 4.4.0

The Voices tab holds the voice recording table, per language, and its second view, **Heroes × languages**: every line
that depends on the hero, the text each hero reads in each language and the clip that plays, with what is missing.

<details><summary>Audience, context, and the statuses of what this page rests on</summary>

> Audience: author · Context: local Studio
>
> **The local Studio** · contract: stable · verified by CI (support matrix of 4.4.0, 2026-10-23): Chromium end to end (the Studio's checks); Windows: the unit suite only · automated checks: jobs `e2e`, `windows`; CI plan `e2e`, `windows`; 2 test files · people's passes: `studio-hero-matrix` not run ([#238](https://github.com/Quest-n-Click/quest-n-click/issues/238)) · known limits: `table-dev-server`, `matrix-bounds`
>
> **Voices and music** · contract: stable · verified by CI (support matrix of 4.4.0, 2026-10-23): The music director in Chromium and WebKit · automated checks: jobs `e2e`; CI plan `e2e`; 2 test files · people's passes: `voices-listening` not run ([#87](https://github.com/Quest-n-Click/quest-n-click/issues/87)) · known limits: `table-dev-server`, `matrix-bounds`

</details>

<a name="what-you-get"></a>

## What you get

A recording table the actors can work from (CSV out, CSV back in), and a matrix that shows at a glance which hero
lacks a translation, a clip, or a choice the source language makes.

<a name="context-and-versions"></a>

## Context and versions

The local Studio, engine repository or created project. The matrix is from 4.4.0, read-only, and works on every
backend: the dev server, a hosted Studio and the demo Studio. The recording table needs the dev server. How voices
and hero choice are written in the game: [Voices: per language and per hero](EN-Create-Voices),
[Heroes: several characters and hero choice](EN-Create-Heroes).

<a name="prerequisites"></a>

## Prerequisites

- The Studio running ([overview](EN-Studio-Overview)).
- Lines with stable ids ([Voices](EN-Create-Voices)); the matrix lists only lines with an id that depend on the hero.

<a name="where-to-run"></a>

## Where to run the commands

In the browser, on the Voices tab. `npm run voices` runs in the engine repository.

<a name="steps"></a>

## Steps

<a name="recording-table"></a>

### The recording table

<!-- step: table -->
1. Open the Voices tab, view **Recording table**, and pick the **Language**. Each line with a stable id is a row: who
   says it, its text in that language, its clip, and its status (draft, record, recorded, approved), with the actor
   and a note. A change is saved at once, into `games/<id>/voices.json`, and is undoable. "Find a line…" filters the
   rows; **Status** filters by status.

<!-- step: csv -->
2. **Export CSV** hands the table to the actors. Bring theirs back from the command line:

   ```sh
   # in the engine repository
   npm run voices -- import <file>
   ```

> **Limit** · `table-dev-server`
> The recording table needs the dev server (`npm run studio`): elsewhere the tab says "The voice table needs the dev
> server (npm run studio)." The matrix still works there.

<a name="matrix"></a>

### Heroes × languages

<!-- step: matrix -->
3. Switch the view to **Heroes × languages**. A row per line with an id that depends on the hero (a text switch or
   `{hero}`, in any language). A column per hero, that is per combination of the values the switched flags take,
   headed by the variant's portrait and name, and per language. Each cell: the text that hero reads and the clip that
   plays, or the clip that is missing (the plain id is named when it plays instead).

<!-- step: problems -->
4. **Show** "lines with a problem" keeps the rows that flag one:
   - **untranslated**: a language has no text for the line;
   - **agreement**: a translation drops a choice the source makes (a switch the source has, the translation lacks);
   - **unlisted**: a value of a flag that no switch lists, without a `*=` default;
   - a clip that is missing for a hero.

   **Language** narrows to one language; "Find a line…" searches. The bar counts the lines, those with a problem,
   the heroes and the languages.

> **Limit** · `matrix-bounds`
> The matrix shows 24 hero combinations at most; the bar says how many more were left out. The table shows 200 rows
> at most: "N more: narrow the search."

<a name="expected-result"></a>

## Expected result, and how to check it

With "lines with a problem", an empty matrix: every hero has every line in every language, and a clip where one is
expected. `npm run voices -- check` agrees on the command line.

<a name="common-errors"></a>

## Common errors

| Symptom | Cause | Fix |
|---|---|---|
| "The hero matrix is not available on this backend." | A backend without the route | Use the dev server, a hosted Studio or a recent demo |
| A cell names a plain id | The hero's clip is missing; the plain line's clip plays instead | Record the clip for that hero |
| A row is flagged `agreement` | The translation lost a switch | Put the switch back in the translation |

<a name="files-changed"></a>

## Files or data changed

`games/<id>/voices.json` (the recording table). The matrix writes nothing.

<a name="recovery"></a>

## Recovery or going back

A status, actor or note change is undoable from the header during the session; otherwise git.

<a name="references"></a>

## References

- [`src/studio/voices.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/b061c4ae6fbeb0be47a11ba8a442ba7e23ecb0a1/src/studio/voices.ts), [`src/studio/hero-matrix.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/b061c4ae6fbeb0be47a11ba8a442ba7e23ecb0a1/src/studio/hero-matrix.ts),
  [`src/engine/tools/hero-matrix.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/b061c4ae6fbeb0be47a11ba8a442ba7e23ecb0a1/src/engine/tools/hero-matrix.ts), [`tools/voices.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/b061c4ae6fbeb0be47a11ba8a442ba7e23ecb0a1/tools/voices.ts).
- The routes `GET voices[/:lang]`, `PUT voices/:lang/:id`, `GET voices/:lang/csv` and `GET hero-matrix`
  (`{ langs, flags, columns, rows, truncated? }`): [Studio API](EN-Studio-API).

---

[Edit the source of this page](https://github.com/Quest-n-Click/quest-n-click/edit/main/wiki/en/studio.voices-matrix.md) · [Report an error](https://github.com/Quest-n-Click/quest-n-click/issues/new?title=%5Bbug%5D%20docs%3A%20studio.voices-matrix%20(en%2C%204.5.3))
