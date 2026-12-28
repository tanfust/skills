---
name: tanframe-cull-wedding
description: Cull a wedding in TanFrame moment by moment through its MCP server, looking closely at close calls, treating closed-eye and blur flags as hints, hitting a target count without emptying part of the day, and sending one propose_cull batch the photographer reviews. Use this whenever someone asks to cull, pick keepers, narrow down, choose the best shots, do a first pass, sort bursts, find blinks or blurry frames, or get a wedding down to a number such as 600 photos, and the photos are in TanFrame or the tools query_photos and propose_cull are available. Reach for it even for "just pick the best ones", because a wrong reject looks exactly like a right one until the couple asks for the missing photo. It proposes Keep, Maybe and Reject only and never decides. Not for editing (tanframe-edit-wedding), or for checking backups and memory cards (tanframe-shoot-safety-audit).
license: MIT
---

# Cull a wedding in TanFrame

A bad cull does not throw. The only frame of a grandmother goes to Reject because a downward glance scored as a blink. Two family formals taken from the same spot land in one group and the second family disappears. A target of 500 is met by dropping the last hour of the dance floor. Nobody notices until the couple does. This skill is the order of work that prevents those three, and a coverage check that shows it.

Needs the TanFrame desktop app, opened at least once, and its MCP server (`tanframe mcp`). TanFrame's **AI agent** button shows the set-up for each client.

## Ground rules

- **IDs only.** Shoots, photos and groups are addressed by `shootId`, `fileId` and `group.id`. No tool takes a folder path, so never ask the photographer for one.
- **You propose, they decide.** `propose_cull` records suggestions. The photographer accepts or rejects them in the Choose tab. No MCP tool accepts, sets a decision, exports, deletes or touches Drive. Say "proposed", never "culled" or "done".
- **Do not go around the review.** If you also have a shell, never run `tanframe cull accept`, `accept-batch` or `to-count`. They write decisions directly and are the photographer's own commands.
- **Previews leave the computer.** Each preview you ask for is sent to the AI provider. Look where looking changes the answer, not at every frame.

## Order of work

1. Check the shoot is ready to cull
2. List the photos and rebuild the moments
3. Triage: which moments need eyes
4. Look at the close calls
5. Fit the target count, if there is one
6. Propose once
7. Verify coverage

## 1. Check the shoot is ready to cull

`list_shoots`, then `get_shoot_overview {shootId}`. Read three things before anything else:

- `culling.analyzed` against `culling.photos`. If fewer are analysed, groups, picks and hints are incomplete. Ask the photographer to run **Analyze photos** in TanFrame and stop, or say plainly which part of the shoot you are working without hints on.
- `culling.counts`. Existing decisions belong to the photographer. Work on `unreviewed` unless they ask for a second opinion.
- `pendingCullProposals`. Above 0, an earlier batch is still waiting. Batches stack rather than replace each other, and accepting one puts the others out of date. Ask for that batch to be accepted or rejected first.

Write down `culling.counts` and `pendingCullProposals`. Step 7 compares against them.

## 2. List the photos and rebuild the moments

```json
{ "shootId": 12, "role": "originals", "cullState": "unreviewed", "limit": 50, "offset": 0 }
```

Page `query_photos` with `offset` until you reach `total`. Stay at 50 a page: some clients cut longer answers short, and a truncated page is a silent gap. A `skipped` above 0 means that many rows could not be read; report it.

A RAW and its camera JPEG are one photo, listed by the RAW's ID. Photos sharing a `group.id` are one moment: a burst or one held pose.

The filter hides siblings that already have a decision. When a group's `size` is larger than the number of its photos you received, fetch the whole group with `query_photos {shootId, groupId}` before judging it. If the photographer already kept a shot there, the moment is covered.

## 3. Triage

Start from TanFrame's pick, `group.suggested`, and its `group.reasons`. Spend previews only on these:

| Look when | Why |
| --- | --- |
| `group.closeCall` is true | The best two are too close for the numbers |
| The suggested shot has `eyesMayBeClosed` or `looksBlurry` | The pick itself is in doubt |
| No shot in the group is suggested | Every candidate has a problem, or a shot is not analysed yet |
| A formal or group photo with `faceCount` of 3 or more | Different families in the same spot can share one group |
| A large group, 8 shots or more | It may hold several poses worth keeping |
| A lone shot (`size` 1) you are about to reject | Nothing else covers that moment |

A lone shot can come back `suggested` with the reason "The only shot of this moment". Nothing was compared, so that is not a judgement of quality.

Compare `subjectDetail` inside one group only. Across scenes it measures the scene, not the focus.

## 4. Look at the close calls

`inspect_photo {fileId, includePreview: true, maxPixelSize: 1024}` on the two or three real candidates.

**Blinks.** `eyesMayBeClosed` fires when both eyes of a face score high, so a bride reading her vows or looking at her bouquet reads as a blink. `culling.hints.faces[]` tells you which face was flagged and where. Look at it. Looking down on purpose is a keep. A true blink with an open-eyed sibling goes to Reject. A true blink with no sibling goes to Maybe. Faces that are small in the frame are not measured, so in a big group photo a missing flag is not proof that every eye is open: say so.

**Blur.** `looksBlurry` means little fine detail, or far less than the sharpest shot of the group. Motion blur on a dance floor or a slow-shutter exit can be the point. Shake on a formal is not.

**Formals.** Before rejecting a sibling in a group photo, check that the same people are in both frames. If one person changed, they are two moments.

A sideways preview is a photo stored on its side. It is not a fault and not a reason to reject.

Never write that eyes are closed, only that they may be. Never claim someone looks happy or moved: TanFrame does not measure it, and the photographer will read your rationale as fact.

**State.** Keep the best one, or two when they show different poses. Maybe for real doubt. Reject only a shot that a kept or proposed-keep sibling clearly beats, or a frame with nothing usable in it.

## 5. Fit the target count

Skip this without a number. With one, agree whether it means keeps in total. Then:

```
to propose = target - already kept
moments    = distinct group.id with no keep yet
```

- **Target above the moments.** Every moment gets its best shot first. Spend the rest on different poses in the larger groups, not on near-duplicates.
- **Target below the moments.** Some moments cannot have a keep. Split the uncovered moments along `capturedAt` into as many even runs as you have picks and take the strongest from each run, so no hour is emptied. Protect the ceremony, formals, first dance and any lone frame of a person.
- **What the number pushed out goes to Maybe, not Reject.** It lost on arithmetic, not on quality, and the photographer needs to see which is which.

If the number cannot be met without dropping whole moments, say how many. Do not quietly miss the target or quietly empty the reception.

## 6. Propose once

One call for the whole pass, up to 2,000 photos:

```json
{
  "shootId": 12,
  "proposals": [
    { "fileId": 401, "proposedState": "keep", "rationale": "Sharpest of 4, both faces towards the camera." },
    { "fileId": 407, "proposedState": "maybe", "rationale": "Only shot of this moment; her eyes may be closed." }
  ]
}
```

Give each photo a rationale that names what you compared, in at most 500 characters. The batch is all or nothing. An error of kind `busy` is safe to retry after a second or two. Anything else needs a change first. There is no tool to withdraw a batch, so finish the checks in step 7 that read your own list before you send it.

## Failure modes worth recognizing quickly

| Symptom | Cause |
| --- | --- |
| `File N is part of photo M. Propose the decision for photo M.` | You used the camera JPEG's ID. Use the RAW's, from `query_photos` |
| `This batch proposes more than one decision for photo N.` | A photo appears twice, usually from overlapping pages |
| `Only originals are culled.` | An export or working file is in the list. Query with `role: "originals"` |
| The photographer sees two suggestions for one photo | A second batch was sent while the first was pending. Name the batch to reject |
| Accepting says the decision changed since | The photographer decided that photo after you proposed. Theirs stands |
| A family is missing from the keeps | Two formals shared a group and only one pick was kept |
| Every photo has `group.closeCall` false and `analysis` null | The shoot was never analysed |

## 7. Verify coverage

**Before sending**, from your own list:

1. No `fileId` appears twice, and every one came from step 2.
2. Every moment you touched has at least one Keep or Maybe, counting shots already kept or marked Maybe. List any that do not, with the reason. An unexplained one is a failure.
3. Every Reject has a kept, proposed-keep or Maybe sibling in its group, or a rationale saying why the frame is unusable.
4. With a target: already kept plus proposed keeps equals the number, or the report says why not.
5. No rationale states closed eyes or an emotion as fact.

**After sending**, against TanFrame:

- `propose_cull` answers with `count` and `byState`. They match your list.
- `get_shoot_overview` shows `pendingCullProposals` up by exactly `count`, and `culling.counts` unchanged from step 1. Unchanged is the pass: it shows that you proposed and nothing was decided. If the counts moved, the photographer was working at the same time; say so.

Report the `batchId`, then `keep / maybe / reject` counts, moments covered out of moments touched, how many photos you actually looked at, and a list of the close calls worth a second look. End with: "Proposed. Review it in the Choose tab; nothing changes until you accept."

## Where this stops

It chooses between photos. It does not edit them, build albums, judge which relatives matter, or set star ratings. Ask the photographer who must be in the final set: no analysis knows.
