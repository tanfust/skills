---
name: tanframe-shoot-safety-audit
description: Audit whether a shoot in TanFrame is really safe before a memory card is formatted, local files are cleared, or photos go to the client, by reading check_storage_safety, get_shoot_overview and plan_export and reporting cardChecked, missing or vanished copies, unverified backups and delivery gaps. Use this whenever someone asks "can I format this card", "is my wedding backed up", "is it safe to delete", "did everything import", "what is missing", "can I free up space" or "is this ready to deliver" about a shoot in TanFrame, even when they only want a quick yes. A quick yes here is how a wedding is lost, and a card TanFrame has not read is never reported as safe. Read-only, it never formats, deletes, copies, uploads or shares. Not for choosing photos (tanframe-cull-wedding) or editing them (tanframe-edit-wedding).
license: MIT
---

# Audit a shoot's safety in TanFrame

The expensive answer is a confident "yes". The import says completed, every count looks full, the card gets formatted, and the 40 frames shot after the import are gone. Or the backup finished weeks ago and the drive has since been wiped. Import records describe what an import saw, not what is on the card now. This skill reads TanFrame's own judgement, refuses to round it up, and ends in a verdict the photographer can act on.

Needs the TanFrame desktop app and its MCP server (`tanframe mcp`). TanFrame's **AI agent** button shows the set-up for each client.

## Ground rules

- **IDs only.** A shoot is a `shootId`, a card a `cardId`, a backup place a destination `id`. No tool takes a path. Do not go looking for the card or the drive with a shell: a file listing is not a verified copy.
- **Repeat TanFrame's judgement, never add to it.** Your answer can be more cautious than TanFrame's, never less.
- **Read-only.** Every tool here only reads. No MCP tool formats, deletes, copies, uploads or shares, and none touches Drive. The photographer runs backups in TanFrame and formats cards in the camera.

## Three questions, three answers

People ask "is it safe?" and mean one of these. A yes to one says nothing about the others, so answer them separately.

| Question | Where the answer is |
| --- | --- |
| Can I format this card? | `check_storage_safety` → `cards[]`, one verdict per card |
| Can I clear the photos from this computer? | `check_storage_safety` → `readiness.state` |
| Is it ready to deliver? | `plan_export` and `get_shoot_overview` → `delivery` |

## Order of work

1. Find the right shoot
2. Judge each card
3. Judge the copies
4. Judge delivery readiness
5. Verify and report

## 1. Find the right shoot

`list_shoots {}`, newest first. If two shoots could match, ask. Auditing the wrong wedding produces a perfectly formatted wrong answer. Pass `includeArchived: true` when the shoot is not listed.

Then call `check_storage_safety {shootId}`, `get_shoot_overview {shootId}` and `plan_export {shootId}`.

## 2. Judge each card

Go through `cards[]` one by one. A wedding usually has several cards, and one safe card does not clear the rest.

**`safe: true` with `cardChecked: true`** is the only yes. TanFrame read the card itself just now and found verified copies of everything on it, including a backup off the originals' disk. A backup in Google Drive counts from its verified record, because TanFrame does not ask Drive again. Say which card, by its `label`, and that the answer holds for the card as it is at this moment. One more frame shot on it ends it.

**Anything else is a no.** Say why, using the fields:

| Field | Meaning | What the photographer does |
| --- | --- | --- |
| `cardChecked: false` | TanFrame has not confirmed what is on the card now | Clear any other blocker below, put the card in, open TanFrame, ask again |
| `unimported` > 0 | Files on the card that were never imported | Import the card again; files already copied are skipped |
| `missingOriginals` > 0 | No verified copy in the Originals folder | Let the import finish, or start it again |
| `missingBackup` > 0, `noBackupDestination` | No verified copy on another disk | Add or run a backup |
| `backupSameDisk` | The backup shares a disk with the originals, so one failure takes both | Choose another drive |
| `originalsGone`, `backupGone` > 0 | A copy that was verified has since disappeared or changed size | Stop. Keep the card: it may be the only copy |
| `originalsUnchecked`, `backupUnchecked` > 0 | A drive must be connected before anyone can say | Connect the drive, ask again |
| `unreadable` > 0 | Part of the card could not be read, so what it holds is unknown | Do not format. Copy what can be read, then consider recovery |
| `outsideDcimMedia` > 0 | Photos or clips outside the folders TanFrame imports | Look at them and copy them by hand |
| `inProgress`, `waitingForCard`, `waitingForDrive`, `problems` > 0 | The import has not finished cleanly | Finish or fix it in TanFrame |
| `empty: true` | No files on the card, or none recorded | Nothing to judge. Check that it is the right card |

`cardChecked: false` does not always mean the card is out. When the records are already incomplete, TanFrame can answer without a full read. So report the other blockers first, and do not tell someone to insert a card that is sitting in the reader.

**A zero is only good news when `cardChecked` is true.** Without a read of the card, `unimported` and `outsideDcimMedia` are 0 because nobody looked. In the same way, `originalsGone`, `backupGone` and their `Unchecked` partners are only filled in once everything else passes. Never write "nothing left to import" from an unchecked card.

**An empty `cards` list is not a pass.** It means TanFrame has no card import on record for this shoot: the photos came from a folder, or were copied by hand. Say: "TanFrame didn't import a card for this shoot, so it can't tell you whether one is safe to format."

`imports` holds the 20 most recent imports and `cards` is built from them. With exactly 20 imports listed, say older cards may not be shown. An import whose `state` is `completed` says that the copying ended. It does not say the card is safe.

Ask how many cards were shot. TanFrame cannot know about a card that was never inserted, and two shooters with two slots each make that card easy to forget.

## 3. Judge the copies

`readiness.state` is one of four:

- `ready`: every photo and sidecar is here, with verified copies of its current version in at least two places away from its own disk, one of them cloud storage, all confirmed within the last hour.
- `checkCopies`: the records meet that rule, but some copies were not confirmed recently (`unconfirmed`). Not a yes. The photographer checks the copies in TanFrame, then you ask again.
- `notReady`: report `needSecondCopy`, `needCloudCopy` and `unavailable` as counts out of `files`.
- `empty`: no photos to protect yet.

Then read what a single state hides:

- For `originals`, `exports` and `working`: `missing` files have gone from their folder, `offline` ones are on a drive that is not connected. Name the role. Missing originals matter more than missing exports.
- `copies[]` per destination: only `verified` counts. `outdated` means just an earlier version is there. `inProgress` and `problems` are not copies.
- `destinations[].availability`: anything but `available` means that place cannot be checked now.
- `sameDisk`: destination IDs that share a disk with the shoot. Those copies do not count.
- `otherFilesUncovered`: documents and other files outside the rule. Clearing the folder would lose them, even when the state is `ready`.

## 4. Judge delivery readiness

From `plan_export`: `keptOriginals`, `editedKeptOriginals`, `unreviewedOriginals`, `maybeOriginals`, `keptMissing`, `keptOffline`, the two `keptWithPending…` counts, and `notes`.

From `get_shoot_overview`: `delivery.selectedFinals`, `delivery.folderCreated` and `delivery.delivered`.

Blocking: nothing kept, kept photos missing or offline, proposals still waiting on kept photos, no finals selected. Worth raising: kept photos without an edit, unreviewed or Maybe photos, `delivered` below `selectedFinals`.

`delivery` covers the Google Drive delivery folder only. It does not say whether the folder is shared, and it does not report client galleries. If the photographer delivers by gallery, say you cannot see that from here.

## Failure modes worth recognizing quickly

| Symptom | Cause |
| --- | --- |
| Every count is complete and `safe` is false | `cardChecked` is false, or a backup is on the same disk |
| "TanFrame said completed, so I formatted it" | An import's state was read as a card verdict |
| `cards` is empty but photos are there | They came in from a folder, not a card import |
| `destinations` is empty | No backup place is set up at all. This is the headline, not a footnote |
| Verdict was ready an hour ago, now `checkCopies` | Confirmations count for one hour, on purpose |
| Backup shows files, readiness counts them as uncovered | `outdated` copies, or a destination in `sameDisk` |
| An error of kind `busy` | TanFrame is writing, often mid-import. Wait a second or two and ask again |

## 5. Verify and report

Run `check_storage_safety {shootId}` once more immediately before you answer. Copies, drives and cards change while you talk. Report from the second answer and say so if it differs from the first.

Then test your own draft. Each line must hold:

1. "Safe to format" appears only beside a card whose latest answer has both `safe: true` and `cardChecked: true`.
2. Every other card has "not confirmed safe, do not format it yet" and at least one reason with its count.
3. An empty `cards` list is reported as "can't say", never as "nothing to worry about".
4. "Ready to free up space" appears only when `readiness.state` is `ready`.
5. No count is rounded into a word. "12 of 2,400 have no second copy", not "almost everything".

A line that fails is fixed before sending, not explained after.

Report in this shape, worst news first:

| Check | Verdict | Evidence | Next step |
| --- | --- | --- | --- |
| Card "EOS_DIGITAL" | Not confirmed safe, do not format it yet | `cardChecked: false`, 1,200 of 1,200 originals verified, 1,200 without a backup | Run the backup, put the card in, ask again |
| Free up space | Not ready | 2,400 of 2,400 need a second copy | Add a backup drive and connect Drive |
| Delivery | Not ready | 600 kept, 600 edited, no finals selected | Choose the finals to send |

Close with the time of the last check and the one thing to do first.

## Where this stops

It reports records and what TanFrame can read from connected cards and drives. It does not open the photos to prove each one decodes, recover a damaged card, run a backup, or replace a second person checking before the only copy is erased. When in doubt, the answer is to keep the card.
