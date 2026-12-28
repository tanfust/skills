---
name: tanframe-edit-wedding
description: Edit wedding RAW photos in TanFrame scene by scene so a gallery does not flicker, by settling one anchor frame with render_preview, copying each photo's existing recipe before changing it, staying on the photo's own tone model (3 on new shoots), and sending one batch_propose_recipes the photographer reviews. Use this whenever someone asks to edit, colour correct, fix exposure or white balance, match a ceremony, reception or portrait scene, straighten or turn sideways photos, or batch edit photos in TanFrame, or when the work touches propose_edit_recipe, batch_propose_recipes, Edit Recipe JSON, tone.model, or a warning that a recipe "resets" settings. Reach for it even for one photo, because a partial recipe silently erases the crop and look already there. It proposes and never saves or exports. Not for skin, eyes and teeth (tanframe-retouch-portraits) or the photographer's own learned look (tanframe-style-match).
license: MIT
---

# Edit a wedding in TanFrame

Three mistakes here look like success. A recipe with only `shadows` in it is accepted, and the photographer's crop and warmth are gone, because a recipe is the whole edit and not a change to it. Slider values copied from a photo on another tone model draw a different picture. Twenty frames are each edited well on their own, and the ceremony flickers from warm to cool in the gallery. This skill is the sequence that avoids all three: one anchor, one look per scene, measured before it is proposed.

Needs the TanFrame desktop app and its MCP server (`tanframe mcp`). TanFrame's **AI agent** button shows the set-up for each client.

## Ground rules

- **IDs only.** Everything is a `shootId`, `fileId` or `proposalId`. No tool takes a path, and nothing you do changes the photographer's files.
- **You propose, they decide.** Proposals wait in the Develop tab. No MCP tool accepts, saves, exports, deletes or touches Drive. Say "proposed", never "edited" or "done".
- **Do not go around the review.** With a shell, never run `tanframe recipes accept`, `accept-batch` or `auto`, or `tanframe export run`. They are the photographer's own commands.
- **Previews leave the computer.** Each one is sent to the AI provider.

## Order of work

1. Pick the scene
2. Read every photo's state
3. Settle the anchor frame
4. Carry the look across the scene
5. Preview and measure
6. Propose one batch
7. Verify the proposals

## 1. Pick the scene

A scene is one light, one camera, one stretch of time.

```json
{ "shootId": 12, "role": "originals", "cullState": "keep", "camera": "R5", "capturedAfter": 1780330200000, "capturedBefore": 1780331400000 }
```

- `capturedAfter` and `capturedBefore` are the camera's wall-clock time written as if it were UTC, in milliseconds. For 16:10 on the camera, convert 16:10 UTC. Applying the local time zone finds the wrong hour and returns a plausible scene.
- One `camera` at a time. Two bodies see the same light differently, so a second shooter's frames get their own anchor.
- Split when the light changes, not when the clock does. Window light, tungsten and flash in one room are three scenes.
- Work on kept photos unless asked otherwise. If nothing is kept yet, say so.
- Pages are 50. Continue with `offset` until `total`.

## 2. Read every photo's state

`inspect_photo {fileId}` for each photo in the scene. Take four things:

**The current edit.** `recipe` is null when unedited. Otherwise it is a record, `{revision, source, updatedAt, recipe}`, and the document you copy is the inner one: `recipe.recipe`. Sending the outer record is refused with `A recipe needs "recipeVersion": 1.`

**The starting look.** `startingRecipe` is the document itself. Its `tone.model` and `profile` are what an unedited photo is drawn with. RAWs of new shoots start on tone model 3 with the `standard` profile. Older shoots and finished JPEGs do not. Check, never assume.

**The way up.** `culling.analysis.uprightTurns` of 1 or 3 is the `crop.rotationQuarterTurns` that stands a sideways photo upright. Skip it when the current recipe already turns the photo.

**What is waiting.** `pendingRecipeProposals` above none means an earlier suggestion is still open. A new one is added beside it, not in its place. Ask for the old one to be accepted or rejected first.

Sort the scene into sets that share tone model, profile and camera. One set of tone values belongs to one set of photos. Never send values tuned on model 3 to a photo on 1 or 2, or the other way round.

A photo whose recipe `source` is `import:lrcat` carries an approximate Lightroom import. Compare before building on it. If photos were edited by the photographer, ask whether to match them or replace them. Matching is usually right: their edit is the anchor.

## 3. Settle the anchor frame

Choose a typical frame: people in it, average exposure, nothing blown on purpose. Draw it with `render_preview {fileId, target: "base"}` for as shot, or `target: "current"` when it has an edit. Then try recipes with `render_preview {fileId, recipe}`. Nothing is saved by trying.

For an unedited RAW on model 3, start small and leave `profile` and `tone.model` out, so the photo keeps its own:

```json
{
  "recipeVersion": 1,
  "whiteBalance": { "mode": "temperature", "kelvin": 5200, "tint": 6 },
  "tone": { "exposureEv": 0.25, "highlights": -40, "shadows": 18, "whites": -10, "blacks": 5, "contrast": 6 },
  "color": { "vibrance": 8 }
}
```

Set them in this order. The ranges are what holds up on wedding frames on model 3, well inside the ±100 limits:

| Order | Slider | Usual | Judge it on |
| --- | --- | --- | --- |
| 1 | `exposureEv` | −0.5 to 1 | Skin, not the frame's average. A candlelit room should stay dim |
| 2 | `whiteBalance` | As shot, or a small move | Skin first, then the dress. Keep some warmth in warm light |
| 3 | `highlights` | −20 to −60 | Dress texture, sky, lit foreheads |
| 4 | `shadows` | 0 to 35 | Dark suits and backlit faces |
| 5 | `whites` | −45 to 0 | Soft whites that still read as white |
| 6 | `blacks` | −12 to 50 | Below 0 deepens, above 0 fades |
| 7 | `contrast` | −35 to 40 | Last, once the ends are set |

A backlit couple wants `shadows` up and `highlights` down, not a brighter photo. On model 3 both are local and keep texture, so reach for them before `exposureEv` when only part of the frame is wrong.

Prefer `temperature` over `multipliers`. Multipliers mean different things on a RAW and on a JPEG.

For any other section (`hsl`, `toneCurve`, `colorGrading`, `masks`, `aiDenoise`), read `tanframe://recipes/schema` and `tanframe://guide` first. If `aiDenoise` answers `unavailable`, its model is not on this computer: pass the message on and leave the section out.

## 4. Carry the look across the scene

Build each photo's document from its own state, never from a shared template:

1. Start from its own `recipe.recipe`, or `{"recipeVersion": 1}` when unedited.
2. Write the anchor's shared values: `whiteBalance`, `contrast`, `whites`, `blacks`, `color`, and any curve or colour section.
3. Adjust only `exposureEv`, `highlights` and `shadows` to suit this frame.
4. Set `crop` for this frame only. Include the upright turn. `x`, `y`, `width` and `height` are always required; the full frame is `0, 0, 1, 1`.

Never copy `crop`, `transform`, `retouch`, `patches` or brush strokes from one photo to another. They belong to one frame. Keep a photo's own `patches` list exactly as it is: it holds repairs the photographer paid for.

## 5. Preview and measure

Draw every photo of a small scene. For a large one, draw at least the first, the last, the darkest, the brightest and any with a crop. Read the picture and the telemetry together:

- **`warnings` first.** "The photo's current edit also sets …" means your document drops something: go back to `recipe.recipe`. "This moves the photo from tone model …" means take `tone.model` out. Neither goes in a proposal unless the photographer asked for it.
- **`highlightClipPct`** against the same photo's `base`. If it rose, bring `highlights` or `exposureEv` down. White dresses go first.
- **`shadowClipPct`** likewise. If it rose, ease `blacks` or `contrast`.
- **`medianLuma`** across the scene. A frame that sits apart needs a reason you can see, such as a darker composition, or an `exposureEv` change.
- **`meanRgb`** across the scene. Compare the balance between channels, not the brightness. A drift with no change of light or background is a white balance mismatch.

The numbers cover the whole frame. A white wall or a green lawn moves them, so they find the frame to look at and your eyes decide.

Previews are TanFrame's own rendering, not the camera's JPEG. A flatter look than the thumbnail is not a fault to correct. If an answer has `developed: false`, this computer cannot draw edits: stop, and propose nothing you could not look at.

## 6. Propose one batch

```json
{
  "proposals": [
    {
      "fileId": 401,
      "recipe": { "recipeVersion": 1, "tone": { "exposureEv": 0.25, "highlights": -40, "shadows": 18 } },
      "label": "Ceremony, natural",
      "rationale": "Matched to frame 401. Opened the suits, held the dress."
    }
  ]
}
```

`batch_propose_recipes` takes one scene, all or nothing, so it can be reviewed and accepted as one. Photos in a different set (tone model, profile or camera) go in another batch. Use `propose_edit_recipe` for a single photo. `label` is one line of at most 120 characters, `rationale` at most 500.

There is no tool to withdraw a proposal. A corrected batch sits beside the wrong one, so finish step 5 first. If you do need to replace one, name the `batchId` to reject.

## Failure modes worth recognizing quickly

| Symptom | Cause |
| --- | --- |
| `A recipe needs "recipeVersion": 1.` | The outer `recipe` record was sent, or the field is missing |
| Crop or colour gone after accepting | The document was partial. Start from `recipe.recipe` |
| The same numbers look harsher on some frames | Those photos are on another tone model |
| `unknown field` in the message | A slider name from another program. Read `tanframe://recipes/schema` |
| The whole batch was refused | One recipe in it is invalid. The message names the photo |
| The scene search returns the wrong hour | A time zone was applied to `capturedAfter` |
| Portraits lie on their side | `uprightTurns` was not carried into the crop |
| A proposal is marked `stale` | The photographer edited the photo after you proposed. Theirs is newer: inspect again |
| Error of kind `busy` | TanFrame is writing. Try the same call again after a second or two |

## 7. Verify the proposals

Check what was recorded, not what you meant to send.

1. The answer's `count` equals the photos in the scene, and no proposal has `warnings`. Each warning left is a finding, and needs the photographer's own request beside it.
2. `render_preview {fileId, proposalId}` for the anchor, the darkest, the brightest and one turned or cropped photo. Each is upright, matches the anchor, and has `highlightClipPct` no higher than its `base` unless you can say why.
3. For a photo that already had an edit, compare the proposal's `recipe` with the old one, section by section. Only what you meant to change differs.
4. `get_shoot_overview` shows `editedPhotos` unchanged. Unchanged is the pass: you proposed and nothing was saved.

Report the `batchId`, then a table of `photo / exposure / highlights / shadows / medianLuma before → after / clipping before → after`, the shared look in one line, and any frame that does not fit. End with: "Proposed. Compare and accept in the Develop tab; nothing changes until you do."

## Where this stops

It covers light, colour and framing for a scene. Skin, eyes and teeth are `tanframe-retouch-portraits`. Applying what TanFrame learned from delivered work is `tanframe-style-match`. Choosing the photos is `tanframe-cull-wedding`. It does not export.
