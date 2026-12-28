---
name: tanframe-video-prep
description: Prepare a wedding's video clips in TanFrame before the edit through its MCP server, choosing clips, tagging them, proposing the best part of each and a first order, all as proposals the photographer reviews before exporting a timeline to Final Cut Pro, Premiere Pro or DaVinci Resolve themselves. Use this whenever someone asks to cull footage, pick selects, sort or tag clips, find B-roll, trim clips, set in and out points, build a rough cut, a stringout or an assembly, or get a wedding film ready for the editor, and the clips are in TanFrame or the tools query_clips and propose_assembly are available. Reach for it even for "just put the good clips in order", because a kept clip missing from the order drops out of the timeline without an error. It proposes only and never cuts, accepts or exports. Not for photos (tanframe-cull-wedding), or for transitions, titles, music or grading, which belong in the video editor.
license: MIT
---

# Prepare a wedding's clips in TanFrame

Bad video prep does not throw. The vows go to Reject because the frames looked dull and nobody said the sound was the point. A trim given in seconds, or in the timeline's frame rate, cuts a slow-motion clip in the wrong place. An order that leaves out six kept clips is accepted, and the film reaches the editor without them. This skill is the order of work that prevents those three, and a check that shows it.

Needs the TanFrame desktop app, opened at least once, and its MCP server (`tanframe mcp`). TanFrame's **AI agent** button shows the set-up for each client. The clip tools are not in TanFrame 1.4.0. If `query_clips` is missing from your tools, ask the photographer to update TanFrame, and stop.

## Ground rules

- **IDs only.** Shoots, clips and recordings are addressed by `shootId` and `clipId`. No tool takes a file or folder path, so never ask the photographer for one.
- **You propose, they decide.** The four `propose_` tools here record suggestions. The photographer reviews decisions, tags and best parts in **Choose → Clips** and the order in **Develop → Clips**. No tool accepts, syncs sound, draws the preview film or exports. Say "proposed", never "cut", "trimmed" or "done".
- **The files are never cut.** A best part is a pair of frame numbers in TanFrame's records.
- **You see stills and hear nothing.** Never say what is spoken, that audio is clean, or that a clip is steady or in focus between two frames.
- **Frames leave the computer.** Each `includeFrames` picture is sent to the AI provider. Ask for one where looking changes the answer.

## Order of work

1. Check the shoot is ready
2. List every clip
3. Look at the clips that need eyes
4. Propose decisions
5. Propose tags
6. Propose best parts
7. Read the assembly and propose an order
8. Verify the proposals

## 1. Check the shoot is ready

`list_shoots`, then `get_shoot_overview {shootId}`. Write down `clips` (`total`, `keep`, `maybe`, `reject`, `unreviewed`, `recordings`) and `pendingClipProposals`. Then call `get_assembly {shootId}` and write down `custom`, `clipIds`, `leftOutClipIds` and `playsUs`. Step 8 compares against all of them.

- `clips.total` of 0: there is nothing to prepare. Stop.
- `pendingClipProposals` above 0: earlier suggestions are waiting. Your own are replaced clip by clip as you propose again. Another agent's are not, and the photographer would see two for one clip. Ask for those to be reviewed first.
- `custom: true`: the photographer already arranged the film. Step 7 starts from their order.

Ask one question before you start: which moments must be in the film, and roughly how long should it run? No measurement knows either.

## 2. List every clip

```json
{ "shootId": 12, "limit": 50, "offset": 0 }
```

Page `query_clips` with `offset` until you reach `total`. Stay at 50 a page: some clients cut longer answers short, and a truncated page is a silent gap. The list is in the order the clips were filmed, so it is also the day's timeline.

Read these before judging anything:

| Field | What it means for you |
| --- | --- |
| `read: false` | Length and frame rate are unknown, so no best part can be proposed. Ask the photographer to open the shoot's Clips in TanFrame, then list again |
| `measured: false` | `hint` and `suggestedPart` are missing because nobody looked, not because the clip is fine |
| `status` other than `present` | The file is not reachable now. Do not reject a clip for that |
| `kind: "audio"` | A sound recorder's file. It can be kept or tagged, never trimmed or ordered |
| `cullState`, `tags`, `bestPart` | The photographer's own work. Leave it alone unless they ask for a second opinion |

Leave sound recordings undecided unless asked. Rejecting one puts the camera's own sound back under every clip heard with it (`heardWithClipIds` from `inspect_clip`).

## 3. Look at the clips that need eyes

`inspect_clip {clipId, includeFrames: true}` returns one picture of up to 16 frames, left to right then down. `frames.frames[]` gives each one's `timeUs` and `frame`. If `previewError` comes back instead, say that you could not see that clip and do not judge its picture.

Look when:

- `hint` is `dark`, `blurry`, `shaky` or `short`. It is a measurement, not a verdict. Handheld dancing can be shaky and right.
- Several clips were filmed within a minute or two of each other. They are often takes of one moment, and only a comparison tells which to keep.
- You are about to propose Reject, or a best part with no `suggestedPart` behind it.
- You need to see what a clip shows before tagging it. A file name says nothing.

## 4. Propose decisions

One `propose_clip_cull` for the whole pass, up to 2,000 clips:

```json
{
  "shootId": 12,
  "proposals": [
    { "clipId": 881, "proposedState": "keep", "rationale": "Widest of 3 takes of the entrance; the couple stays in frame in every still." },
    { "clipId": 884, "proposedState": "maybe", "rationale": "Speech. Chosen by ear, and I can't hear it." }
  ]
}
```

- **Speeches, vows and readings are chosen by ear.** Propose Maybe when in doubt, and never Reject one for a plain picture.
- **Keep** the best take of a moment, and cutaways that cover a join.
- **Reject** only what a kept or proposed-keep clip clearly beats, or a clip with nothing usable in any still. Name the better clip or the reason in the rationale.
- Leave every moment with at least one Keep or Maybe.

A rationale holds at most 500 characters.

## 5. Propose tags

`propose_clip_tags` takes `selects`, `b-roll`, `ceremony`, `speeches`, `dancing` and `drone`. Nothing else is accepted. TanFrame shows `b-roll` as **Details**. The tags travel with the timeline, so the editor sorts by them.

**The list replaces what the clip has.** To add `ceremony` to a clip tagged `selects`, send `["selects", "ceremony"]`. Sending `["ceremony"]` proposes to drop the photographer's own tag, and `[]` clears them all. Copy the clip's current `tags` first.

Leave a clip untagged when the stills do not settle it. A wrong tag files the clip where the editor will not look.

## 6. Propose best parts

Only for video clips you proposed to keep or that are already kept.

```json
{ "shootId": 12, "proposals": [ { "clipId": 881, "inFrame": 75, "outFrame": 325, "rationale": "Leaves out the camera settling and the swing away at the end." } ] }
```

- **Frames are the clip's own, from 0.** One shoot can mix 50 and 100 frames a second. Convert a time with that clip's `frameRate`: `frame = seconds × num / den`. Never reuse a frame number on another clip.
- `outFrame` is the first frame after the part, at most `durationFrames`.
- Start from `suggestedPart` when there is one. Its `before` and `after` say what it leaves out (`moving`, `dark` or `blurry`).
- **Trim only what is wrong at the ends.** Stills are far apart, so leave a margin of a second or so around anything you judged from them.
- **Do not trim into speech.** You cannot hear where a sentence starts. For speeches and vows, propose no best part, or only `suggestedPart`, and say it needs a listen.
- Do not send 0 to `durationFrames`. It changes nothing and still gives the photographer a proposal to review.

A clip has one best part. Two good stretches with a bad middle need the video editor: say so in your report.

## 7. Read the assembly and propose an order

Call `get_assembly {shootId}` again. It shows what plays now. Your pending proposals are not in it, so `playsUs` is not the length of the film you are proposing. Work that out from your own list: `(outFrame - inFrame) × den / num` seconds for each clip with a best part, and `durationUs` for the others.

`propose_assembly {shootId, clipIds, rationale}` takes every clip that is to play, in order.

- **Whatever you leave out does not play.** Include every clip in `clipIds` and `leftOutClipIds` from step 1, plus your proposed keeps, or name the ones you dropped and why.
- **An accepted order is a fixed list.** Until there is one, each clip the photographer keeps joins the film by itself. Afterwards, later keeps wait under "left out". So if the order you would propose is only the filmed order, propose none, and say that TanFrame already plays it that way.
- **`custom: true`:** keep the photographer's sequence and insert new clips where they belong. Do not rearrange it unasked.
- **Otherwise** follow the day. Good reasons to leave filmed order are a short opening of details or drone shots, and cutaways placed beside the moment they cover. **Develop → Clips** already has a plain "Story order, by tag", so do not rebuild it by hand.
- **Maybe clips stay out.** Mention them beside the order instead.

The answer lists `notKeptClipIds`: clips in your order that are not kept yet, your own proposed keeps among them. They play only once the photographer accepts the Keep. Each of them must have a Keep proposal waiting. Tell the photographer to review Choose first, then Develop.

## Changing your mind

Proposing again for the same clip and the same kind of change replaces your earlier proposal, and `replacedProposals` counts it. To withdraw a tag or best-part proposal, propose the value the clip has now: it answers with `count: 0` and the clip in `unchangedClipIds`. A Keep, Maybe or Reject on an unreviewed clip cannot be withdrawn this way, so ask the photographer to reject it.

Every call is all or nothing: one bad clip and nothing is recorded. An error of kind `busy` is safe to retry after a second or two. Anything else needs a change first.

## Failure modes worth recognizing quickly

| Symptom | Cause |
| --- | --- |
| `There's no tool "query_clips".` | This TanFrame is too old for clips. It needs an update |
| `Clip N: TanFrame hasn't read this clip's frame rate yet.` | `read` is false. Ask for the shoot's Clips to be opened in TanFrame |
| `Clip N: This range ends after the clip does.` | A frame number from another clip, or a time converted at the wrong rate |
| `This batch proposes more than one thing for clip N.` | A clip appears twice in one call, usually from overlapping pages |
| `Clip N is in it twice. A clip can be in the assembly only once.` | Use it once. Repeating a shot is for the video editor |
| `File N is a sound recording. Only clips with a picture are assembled.` | Filter with `kind: "video"` before building the order |
| `unknown variant ..., expected one of ...` | A tag outside the six |
| A kept clip is missing from the timeline | It was left out of an accepted order. It is in `leftOutClipIds` |
| Accepting asks the photographer first | They changed that clip after you proposed. Theirs stands unless they choose yours |

## 8. Verify the proposals

**Before sending**, from your own lists:

1. No `clipId` appears twice in a call, and every one came from step 2.
2. Every Reject has a better clip named or a reason the footage is unusable, and none is a speech or vow judged by picture alone.
3. Every tag list contains the tags the clip already had, or the rationale says why one goes.
4. Every best part has `0 <= inFrame < outFrame <= durationFrames`, using that clip's own numbers.
5. The order holds every kept and proposed-keep video clip. List any that are missing. An unexplained one is a failure.
6. No rationale claims anything about sound, or about frames you did not see.

**After sending**, ask TanFrame again:

- `get_shoot_overview`: `pendingClipProposals` equals step 1's number, plus every `count`, minus every `replacedProposals`. `clips` is unchanged.
- `get_assembly`: `custom`, `clipIds` and `playsUs` are unchanged. If you proposed an order, `proposals` holds yours, its `value` is exactly the list you sent, and `stale` is false.
- `query_clips {shootId, hasPendingProposals: true}`: its clips are the ones you proposed for, plus any already waiting in step 1. Page through all of them.
- Every ID in `notKeptClipIds` is in your list of proposed keeps.
- `inspect_clip` on three clips, including one with a best part: `proposals` shows the value you meant, and `cullState`, `tags` and `bestPart` are as they were in step 2.

Unchanged is the pass: it shows that you proposed and nothing was decided. If a decision, tag, best part or the assembly moved, the photographer was working at the same time. Say so, and read the clip again before you propose more.

Report the `batchId` of each call, then `keep / maybe / reject` counts, clips tagged, best parts, clips in the order and its expected length, and how many clips you looked at out of the total. List every mismatch from the checks above, the clips that need a listen, and the kept clips left out. End with: "Proposed. Review decisions, tags and best parts in Choose → Clips, then the order in Develop → Clips. Nothing changes until you accept. Then send the timeline to Final Cut Pro, Premiere Pro or DaVinci Resolve yourself with Send to editor."

## Where this stops

It prepares clips for an edit. It does not hear sound, sync a recorder, choose music, pace a cut, add transitions or titles, grade, or export. Syncing sound (**Sync audio**), the preview film and the timeline are the photographer's, in TanFrame. A first order is a starting point for the editor, not a finished film.
