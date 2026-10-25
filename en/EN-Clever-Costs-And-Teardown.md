# Costs and teardown

> [Français](FR-Clever-Couts-Et-Demontage) · How-to · Published, reviewed by a person · Applies from: 4.2.3

What a hosted Studio is made of on your Clever Cloud bill, and how to delete all of it once the game is safe elsewhere.

<details><summary>Audience, context, and the statuses of what this page rests on</summary>

> Audience: admin · Context: hosted Studio
>
> **The Studio Server (hosted team Studio)** · contract: experimental · verified by CI (support matrix of 4.4.0, 2026-10-23): Postgres, S3 and Keycloak in CI; Chromium and Firefox (job studio-hosted); WebKit on macOS, by hand only · automated checks: jobs `studio-hosted`, `studio-install-smoke`; CI plan `studioHosted`; 3 test files · people's passes: `studio-hosted` not run ([#149](https://github.com/Quest-n-Click/quest-n-click/issues/149)), `studio-collab` not run ([#150](https://github.com/Quest-n-Click/quest-n-click/issues/150)), `studio-preview` not run ([#166](https://github.com/Quest-n-Click/quest-n-click/issues/166)), `studio-assets-hosted` not run ([#167](https://github.com/Quest-n-Click/quest-n-click/issues/167)), `studio-mcp-remote` not run ([#196](https://github.com/Quest-n-Click/quest-n-click/issues/196)), `studio-oidc-generic` not run ([#197](https://github.com/Quest-n-Click/quest-n-click/issues/197)) · known limits: none listed on this page

</details>

<a name="what-you-get"></a>

## What you get

An organisation with nothing left of the Studio: no app, no add-on, no bucket, no DNS record pointing at Clever Cloud,
and no secret of it left on your machine; with the game kept outside, beforehand.

<a name="context-and-versions"></a>

## Context and versions

- A hosted Studio on Clever Cloud, from 4.2.3.
- **Verified on: not verified on a live installation.** The spike's and the reference deployment's resources were
  kept for later passes (D44), not deleted; this teardown has not been exercised.

<a name="costs"></a>

### What you pay for

No price was measured by this project (no invoice, no dated price list in the repository). What a deployment holds,
to price on Clever Cloud's pricing page on the day:

| Resource | The reference deployment's size |
|---|---|
| The `studio` app | Node.js XS, 1 instance (2 during each redeploy, for a few minutes) |
| The `studio-worker` app | Node.js XS, 1 instance (2 during each redeploy) |
| PostgreSQL | plan DEV, too small for a team ([Apps and add-ons](EN-Clever-Apps-And-Addons#postgresql-sizing)) |
| Cellar | plan S; the bucket grows for good with previews and the journal ([Retention](EN-Clever-Retention)) |
| Keycloak | managed, plan BASE |
| A drill's PostgreSQL add-on | for the time of a drill, if you delete it after |

<a name="prerequisites"></a>

## Prerequisites

- **The game out first**: [Exporting the game and leaving the installation](EN-Clever-Export-And-Leave), with a copy of the
  bucket kept elsewhere. Everything below is irreversible.
- Tell the members: their sessions, tokens and invitations stop working.

<a name="where-to-run"></a>

## Where to run the commands

On your machine, in the engine repository where the apps are linked (`clever …`); the bucket with an S3 tool; the DNS
records at your DNS provider.

<a name="steps"></a>

## Steps

<!-- step: stop-cron -->
1. Stop the daily backup, so nothing writes to the bucket while you empty it:

   ```sh
   # on your machine, in the engine repository
   clever env rm STUDIO_BACKUP_CRON --alias my-game-studio
   clever stop --alias my-game-studio
   clever stop --alias my-game-worker
   ```

<!-- step: empty-bucket -->
2. With an S3 tool and the Cellar credentials, empty the bucket (`sha256/`, `journal/`, `backups/`, `staging/`), then
   delete it. Check your copy elsewhere opens before you do.

<!-- step: delete-addons -->
3. Delete the add-ons (a drill's too, if one is left):

   ```sh
   # on your machine, in the engine repository
   clever addon delete my-game-pg
   clever addon delete my-game-cellar
   clever addon delete my-game-pg-drill
   ```

   The managed Keycloak is an add-on too: delete it the same way if it serves nothing else, or only its `web-scumm`
   realm in its admin console.

<!-- step: delete-apps -->
4. Delete both applications:

   ```sh
   # on your machine, in the engine repository
   clever delete --alias my-game-studio
   clever delete --alias my-game-worker
   ```

<!-- step: dns-and-secrets -->
5. Remove the DNS records of `studio.`, `play.` and `worker.` at your DNS provider; delete `.clever.json` from the
   repository folder and `~/secrets/my-game/` (the job keys, the session key, the tokens, the realm file); remove the
   CLI's entry for the server from `~/.config/web-scumm/studio-tokens.json`; at your Git host, remove the Studio's
   deploy key.

<a name="expected-result"></a>

## Expected result, and how to check it

`clever applications list` and `clever addon` no longer list them; Clever Cloud's console shows no resource of the
Studio; `https://studio.example.fr` no longer resolves to Clever Cloud.

<a name="common-errors"></a>

## Common errors

| Symptom | Cause | Fix |
|---|---|---|
| The bucket cannot be deleted | It still holds objects | Empty it first (step 2) |
| `clever delete` asks which app | No alias given | `--alias` |
| A backup appears after you emptied the bucket | The cron ran on an instance still up | Step 1 first, then empty again |

<a name="files-changed"></a>

## Files or data changed

Everything of the installation is deleted: apps, database, bucket, Keycloak realm or add-on, domains, secrets. Only the
export and the copies you made remain.

<a name="recovery"></a>

## Recovery or going back

None from Clever Cloud once deleted. With the backup and the bucket copy you kept, a new installation of the same
version can be restored ([restore drill](EN-Clever-Restore-Drill)); with the exported folder, a new one can import the
game, as a new history.

<a name="references"></a>

## References

- [Overview](EN-Clever-Overview), [Retention](EN-Clever-Retention), [Exporting the game](EN-Clever-Export-And-Leave).
- The resources measured: [`docs/dev/QUALIF-4.2.3-REFERENCE.md`](https://github.com/Quest-n-Click/quest-n-click/blob/47dccf1b4b157d628605f87d7a89ba0270ad4283/docs/dev/QUALIF-4.2.3-REFERENCE.md) §1;
  [`docs/dev/SPIKE-4.2.1-CLEVER.md`](https://github.com/Quest-n-Click/quest-n-click/blob/47dccf1b4b157d628605f87d7a89ba0270ad4283/docs/dev/SPIKE-4.2.1-CLEVER.md).

---

[Edit the source of this page](https://github.com/Quest-n-Click/quest-n-click/edit/main/wiki/en/clever.costs-teardown.md) · [Report an error](https://github.com/Quest-n-Click/quest-n-click/issues/new?title=%5Bbug%5D%20docs%3A%20clever.costs-teardown%20(en%2C%204.5.4))
