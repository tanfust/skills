---
name: tanframe-retouch-portraits
description: Finish wedding portraits in TanFrame so people still look like themselves, with light skin, eye, teeth and shine settings and Smart Masks (subject, background, people, hair, clothes, sky), checked by zooming into each face with a trial crop in render_preview before proposing. Use this whenever someone asks to retouch, smooth skin, remove blemishes or redness, whiten teeth, brighten eyes, reduce shine or under-eye shadows, lift the couple from the background, or give portraits a final polish in TanFrame, or when a recipe touches skin, portrait, retouch or masks. Reach for it even for "just a little smoothing", because at normal preview size plastic skin and halos are invisible, and whole-frame telemetry barely moves. It proposes and never saves. Not for exposure, white balance or matching a scene (do tanframe-edit-wedding first), and not for reshaping faces or bodies, which TanFrame does not do.
license: MIT
---

# Retouch wedding portraits in TanFrame

Over-retouching passes every quick check. In a 768-pixel preview of a couple on a lawn the face is 50 pixels wide, so smoothing at 80 looks like good light. The numbers do not help either: skin work can leave the whole-frame median luma unchanged. The photographer finds the wax face at full size, or the bride does in the album. This skill keeps the settings light, keeps one person the same across the gallery, and checks at a size where the mistake shows.

Needs the TanFrame desktop app and its MCP server (`tanframe mcp`). TanFrame's **AI agent** button shows the set-up for each client.

## Ground rules

- **IDs only.** Photos are `fileId`s. No tool takes a path, and the original file is never changed.
- **You propose, they decide.** No MCP tool accepts, saves, exports, deletes or touches Drive. Say "proposed", never "retouched" or "done".
- **Do not go around the review.** With a shell, never run `tanframe recipes accept` or `accept-batch`.
- **Close-ups of faces leave the computer.** Every preview is sent to the AI provider, and this skill asks for faces. If the photographer has not already agreed to that for this client, ask first.
- **Remove what is temporary, keep what is theirs.** Spots, shine and redness from the day may go. Moles, freckles, scars, wrinkles and birthmarks stay unless the photographer names them.

## Order of work

1. Start from a finished base edit
2. Find the faces worth retouching
3. Set skin and portrait
4. Add Smart Masks only where they earn it
5. Zoom in and check
6. Propose
7. Verify at face size

## 1. Start from a finished base edit

Retouching sits on top of exposure and colour. Changing those later changes how skin reads, and redness is often a white balance problem. If the scene is not settled, do `tanframe-edit-wedding` first.

`inspect_photo {fileId}`. When `recipe` is not null, copy the inner document, `recipe.recipe`, and add to it. The recipe you send replaces the whole edit, so anything left out is reset. When it is null, start from `{"recipeVersion": 1}` and leave out `profile` and `tone.model`.

If `pendingRecipeProposals` holds an edit that has not been accepted, your proposal would replace that edit rather than build on it. Ask the photographer to accept or reject it first.

## 2. Find the faces worth retouching

`culling.hints.faces[]` gives each face a `box` with `x`, `y`, `width` and `height` as shares of the stored photo.

Work out the face's real width in pixels:

- `culling.analysis.uprightTurns` is 0: `box.width × metadata.width`
- `uprightTurns` is 1 or 3, a photo stored on its side: `box.height × metadata.height`

Under 160 pixels, TanFrame leaves the eyes and teeth alone. Between 160 and 240 the effect fades in. Closed eyes and shut mouths are left alone too. A slider that does nothing on such a face is working as designed, so do not turn it up.

If `faces` is empty or `hints` is null, the shoot may not be analysed, or the face is in profile. Look at the preview before deciding there is nobody there.

## 3. Set skin and portrait

```json
{
  "skin": { "smoothing": 25, "blemishes": 25, "evenTone": 15 },
  "portrait": { "eyes": 15, "catchlights": 10, "underEye": 20, "teeth": 12, "shine": 15 }
}
```

| Setting | Start | Stop and look past | What goes wrong |
| --- | --- | --- | --- |
| `skin.smoothing` | 20 to 30 | 50 | Pores vanish, the cheek turns to wax |
| `skin.blemishes` | 20 to 30 | 50 | Freckles and beauty marks fade |
| `skin.evenTone` | 10 to 20 | 40 | Blush and warmth drain, the face goes flat |
| `portrait.eyes` | 10 to 20 | 35 | Glowing eyes |
| `portrait.catchlights` | 10 to 15 | 35 | Hard white dots. It never adds a light that is not there |
| `portrait.underEye` | 15 to 25 | 35 | A pale patch under the eye |
| `portrait.teeth` | 10 to 15 | 35 | Blue-white teeth beside an ivory dress |
| `portrait.shine` | 10 to 20 | 35 | Matte skin in glowing light |

- **One setting covers everybody in the frame.** TanFrame finds the skin and faces itself, and you cannot aim these sections at one person. In a photo of three generations, set them for the person who needs least. Children rarely need any.
- **One person, one setting.** Give every portrait of the same person the same values, or their skin changes from page to page. Settle them on the closest, best lit frame, then carry them to the rest.
- **Subtle is measured against the person, not against zero.** If you cannot see a difference in the zoom of step 5, a setting that does nothing can come out.

For one clear, temporary spot the sliders miss, use `retouch` with `mode: "heal"`, a small `circle`, and an `offset` two to four radii away on the same kind of skin. Never take the source from across the jaw, the hairline or an eyebrow, because it smears that edge in. `tanframe://guide` has the details.

## 4. Smart Masks

These shapes find their area on each photo, so one mask works across a set: `subject`, `background`, `people`, `hair`, `clothes`, `sky`.

```json
{
  "masks": [
    { "name": "Lift the couple", "shape": { "kind": "subject" }, "adjust": { "exposureEv": 0.2, "shadows": 10 } },
    { "name": "Quiet background", "shape": { "kind": "background" }, "adjust": { "exposureEv": -0.15, "saturation": -8 } }
  ]
}
```

- Use one when you can say what it fixes. Light that already falls on the couple needs no mask.
- Stay near ±0.3 `exposureEv`. Past that the outline of hair and veil starts to show as a halo.
- `subject` is whoever stands out. `people` is everyone, guests included. Choose on purpose.
- `sky` selects nothing when the sky is not clear. If the preview did not change, use a `linear` mask.
- To open the faces only, let `subject` `intersect` a `luminosityRange` through `components`, so a white dress is not lifted with them.
- Keep the photo's existing `masks` and add to the list. It replaces the old list as a whole.
- Mask `clarity` or `sharpness` below 0 on a face is smoothing by another name. Do not stack it on `skin`.

## 5. Zoom in and check

A preview is at most 1,024 pixels on its long edge, and there is no zoom option. Make one with a trial crop. Take the whole recipe you mean to propose, replace only its `crop` with a box around the face, and draw it:

```
crop.x      = max(0, box.x − box.width / 2)
crop.y      = max(0, box.y − box.height / 2)
crop.width  = min(1 − crop.x, box.width × 2)
crop.height = min(1 − crop.y, box.height × 2)
```

Keep `rotationQuarterTurns` as it was, or use `uprightTurns`. The face box and the crop share the same axes, so no conversion is needed on a sideways photo. When the recipe has a `transform` or `lens` correction, or a `straightenDeg`, the box is only approximate, so widen the crop.

Call `render_preview {fileId, recipe, maxPixelSize: 1024}` twice with the same trial crop: once with the original look, once with your retouch. Then look, at both, for:

1. Pores still there on the cheek and forehead
2. The edge of the face, hair and veil, with no pale or dark line
3. Eyes with natural whites, and teeth no whiter than the dress
4. Moles, freckles and lines still where they were
5. Face and neck in the same tone

A vignette follows the crop, so ignore a brightness change at the corners of a zoom.

**The trial crop never goes in a proposal.** Keep it in a separate copy. Proposing it would crop the couple to one face.

If one check fails, bring that setting down by a third and draw again. Do not balance one excess with another.

## 6. Propose

Use `propose_edit_recipe {fileId, recipe, label, rationale}` for one photo and `batch_propose_recipes {proposals}` for a set of the same people. Each photo's `recipe` is its own full document with its own crop. Never copy `retouch` spots, `patches` or brush strokes between photos.

Write the rationale so the photographer knows what was touched: "Light skin 25, under-eye 20. Left the freckles and the scar on his chin." Name features, never judge them.

## Failure modes worth recognizing quickly

| Symptom | Cause |
| --- | --- |
| Exposure and colour reset after accepting | The recipe held only the retouch. Start from `recipe.recipe` |
| Eyes or teeth do not change | The face is under 160 pixels, the eyes are closed or the mouth is shut |
| Telemetry identical before and after | Expected. It covers the whole frame. Judge the zoom |
| Skin looks fine in the preview, waxy in the export | It was judged without a zoom |
| A bright outline around hair or veil | The subject mask is too strong. Lower `exposureEv` or the mask's `amount` |
| The bride looks different in two photos | Different settings, or a different base white balance |
| A child or guest looks airbrushed | Settings chosen for the couple also apply to everyone else |
| The proposal shows a tight crop of a face | The trial crop was sent |

## 7. Verify at face size

Check what was recorded, through the proposal.

1. `propose_edit_recipe` answers with no `warnings`. For a batch, no entry has one.
2. `inspect_photo {fileId}` and find your entry in `pendingRecipeProposals`. Its `recipe.crop` equals the photo's own crop from step 1, or is absent if there was none. A mismatch means the trial crop got through. Everything outside `skin`, `portrait`, `masks` and `retouch` is unchanged.
3. `render_preview {fileId, proposalId, maxPixelSize: 1024}`. The full frame reads as the same photo, with no halo.
4. Take the recorded `recipe`, put the trial crop back in a copy, and draw each main face once more. All five checks of step 5 hold.
5. Across a set, `skin` and `portrait` are the same numbers for the same person.

Any failure is a finding, not a footnote. There is no tool to withdraw a proposal, so if you send a corrected one, name the first for the photographer to reject.

Report as a table of `photo / faces checked / skin / portrait / masks / result`, then what you deliberately left alone, and any face too small to retouch. End with: "Proposed. Compare at 100 % in the Develop tab before you accept."

## Where this stops

It finishes light, natural portraits. It does not reshape faces or bodies, remove people or objects, open closed eyes, or change skin colour. Cloud repairs are started only by the photographer in TanFrame. Flash glare or a stray hair across an eye may need a pixel editor: say so instead of pushing a slider.
