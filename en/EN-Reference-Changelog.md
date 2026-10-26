# Changelog

> [Français](FR-Reference-Journal-Des-Modifications) · Reference · Published, reviewed by a person · Applies from: 4.5.0

What changed in each release of quest-n-click is in one file, [`CHANGELOG.md`](https://github.com/Quest-n-Click/quest-n-click/blob/301f199dc2e38aa35a552a22ef87fd1e0f1f50f7/CHANGELOG.md), at the root of
the repository. This page does not copy it: it says where to read it and how to read it.

<details><summary>Audience, context, and the statuses of what this page rests on</summary>

> Audience: player, admin, author, contributor · Context: player's browser, engine repository, created project, hosted Studio, Reality Bridge

</details>

<a name="where"></a>

## Where to read it

- In the repository: [`CHANGELOG.md`](https://github.com/Quest-n-Click/quest-n-click/blob/301f199dc2e38aa35a552a22ef87fd1e0f1f50f7/CHANGELOG.md), newest release first, one `## <version> — <date>` section
  per release.
- On GitHub: each release's notes, at <https://github.com/Quest-n-Click/quest-n-click/releases>.
- Not in the npm package: an installed engine (`node_modules/quest-n-click/`) does not carry `CHANGELOG.md`.

<a name="how-to-read"></a>

## How to read a release's section

- The opening paragraph: the release's name and what it is for, and whether a game has anything to change.
- `### Breaking`: what a game, a host or a script must change. Since 4.2.0 a minor version adds and never removes;
  a removal waits for the next major ([start.stability](EN-Start-Stability)).
- `### Fixed`: the bugs fixed, each with the version and, when there is one, its issue number.
- `### Changes`: what was added or changed without breaking.
- How to move a game from one version to the next is not in the changelog: see [install.upgrade](EN-Install-Upgrade)
  and the upgrade notes of each line.

<a name="unreleased"></a>

## What is not released yet

In the engine repository, a branch that changes the code writes its changelog lines as a fragment,
`changes/<slug>.md`; they are gathered under `Unreleased` in `CHANGELOG.md` when the branch reaches `main`
(`npm run changes -- --assemble`, [`tools/changes.ts`](https://github.com/Quest-n-Click/quest-n-click/blob/301f199dc2e38aa35a552a22ef87fd1e0f1f50f7/tools/changes.ts)). Until a release, what `main` holds
beyond the last version is in `changes/` and that `Unreleased` block. How a release is cut: [contribute.releasing](EN-Contribute-Releasing).

---

[Edit the source of this page](https://github.com/Quest-n-Click/quest-n-click/edit/main/wiki/en/reference.changelog.md) · [Report an error](https://github.com/Quest-n-Click/quest-n-click/issues/new?title=%5Bbug%5D%20docs%3A%20reference.changelog%20(en%2C%204.5.5))
