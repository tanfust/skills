---
name: tanframe-style-match
description: Apply a photographer's own learned editing look in TanFrame to a new shoot, by reading what list_styles says the style really learned, proposing it with propose_style_recipes, and comparing preview telemetry with the photographer's delivered finals before anyone accepts. Use this whenever someone asks to edit "in my style", match my look, make it look like my last wedding, reuse the edits from past galleries, apply my learned style, or asks why a TanFrame style looks off, is untrained or scored badly. Reach for it even when a style already exists and the request sounds like one call, because a style trained on too few finals still answers with a full batch, and blown highlights only show when compared with real finals. It proposes and never trains, saves or accepts. Not for building a look from scratch (tanframe-edit-wedding) or for copying another photographer's look or a purchased preset.
license: MIT
---

# Match the photographer's own look in TanFrame

`propose_style_recipes` always looks as if it worked. It returns one proposal per photo, with a tidy rationale, whether the style learned from 500 finals or 12, and whether tonight's purple dance floor resembles anything it has seen. The failure is quiet: most of the gallery is right, and the brightest frames clip twice as much as anything this photographer has ever delivered. This skill reads the evidence before proposing, and compares the result with real finals after.

Needs the TanFrame desktop app and its MCP server (`tanframe mcp`). TanFrame's **AI agent** button shows the set-up for each client.

## Ground rules

- **IDs only.** Styles, shoots and photos are `styleId`, `shootId` and `fileId`. No tool takes a path. Do not ask for a folder of finals: TanFrame has to know them already.
- **You propose, they decide.** No MCP tool trains, renames or deletes a style, and none accepts, saves, exports or touches Drive. Say "proposed", never "applied".
- **Do not go around the review.** With a shell, never run `tanframe style train`, `style create`, `recipes accept-batch` or `recipes auto`. Give the photographer the step to do in the app.
- **Their own work only.** A style learns from finals this photographer delivered. Do not use it to imitate somebody else.
- **Previews leave the computer.** Each one is sent to the AI provider.

## Order of work

1. Read what the style learned
2. Choose the photos
3. Pick reference finals
4. Propose the style
5. Compare with the references
6. Correct the outliers
7. Verify

## 1. Read what the style learned

`list_styles {}`.

**No styles, or `report: null`.** Stop: there is nothing to apply, and an untrained style is refused. Training is the photographer's, in **Learned styles…** in the account menu. It needs shoots where the finished files are in TanFrame and linked to their originals. You can check whether a past shoot qualifies: `query_photos {shootId, role: "exports", originLinked: true, limit: 1}` and read `total`. Tell them which shoots have linked finals and how many. Offer `tanframe-edit-wedding` for the meantime.

**With a report**, read it before proposing:

| Field | Question it answers |
| --- | --- |
| `trusted` against `pairs` | How many finals it could learn from. Heavy retouching, black and white, or a composite makes a final unusable |
| `styleError` against `autoError` | Mean colour difference (ΔE) from their finals. Lower is closer. The style must be the lower one |
| `beatsAuto` | The share of photos, 0 to 1, where the style came closer than TanFrame's Auto |
| `evaluated`, `shoots`, `heldOut` | How the score was made. `shoot` means whole weddings were held back, which is the harder and more useful test. `photo` means one wedding only, so expect worse on a new one |

- If `styleError` is not below `autoError`, or `beatsAuto` is under 0.5, say that the style is not helping yet, and propose nothing unless the photographer still wants to see it.
- If `trusted` is a few dozen or fewer, or `shoots` is 1, propose a small sample first.
- If the errors are null, there were too few photos to score. Treat it as unproven.

These scores describe past work. Never present them as a promise about this wedding.

A style sets white balance, exposure, tone, colour, the RGB curve and HSL. It does not learn crops, masks, spots, skin, noise reduction, colour grading or black and white. If their look depends on a split tone, say so now.

## 2. Choose the photos

`get_shoot_overview` and check `pendingRecipeProposals`. If a batch is waiting, ask for it to be accepted or rejected first. Proposals add up, they do not replace each other.

`photos: "kept"` covers every kept original, **including those already edited**. Accepting would replace the tone and colour of finished work. Unless the photographer wants that, list the unedited ones and pass IDs:

```json
{ "shootId": 12, "role": "originals", "cullState": "keep", "hasRecipe": false, "limit": 50, "offset": 0 }
```

Page until `total`. Then sort them into lighting situations by `capturedAt` and a look at a few: daylight portraits, window light, ceremony, reception, dance floor.

## 3. Pick reference finals

The target is what was delivered, not what you find attractive.

1. Take the style's own `shootIds`.
2. In each, `query_photos {shootId, role: "exports", originLinked: true}`.
3. For each lighting situation, pick three to five finals in similar light. Skip black and white, collages and heavily cropped frames.
4. Draw each with `render_preview {fileId, target: "base"}` and note `medianLuma`, `meanRgb`, `highlightClipPct` and `shadowClipPct`.

`target: "base"` on a finished JPEG shows it as delivered. That range, lowest to highest, is your yardstick for the situation. If no past final matches the light, record "no reference". The style is guessing there too, so those photos need the closest look.

## 4. Propose the style

Start with a sample of 8 to 12 photos that covers every lighting situation:

```json
{ "styleId": 3, "shootId": 12, "fileIds": [401, 407, 455, 502] }
```

Give `fileIds` or `photos` (`"kept"` or `"all"`), never both. The answer has a `batchId`, each proposal's `id`, `samples` (how many finals it learned from), `scenes`, and `failed` for photos that could not be read. It measures every photo, so a whole wedding takes a while.

A sample has a cost: it becomes a batch that the photographer must resolve before the full run. If the score is strong and the light is familiar, go straight to the full list. Say which you chose.

## 5. Compare with the references

`render_preview {fileId, proposalId}` for at least three photos per situation, always including the brightest and the darkest. Set each beside its reference range:

- **`highlightClipPct`** is where a style fails first. Above the highest reference, look at the dress and the sky. Also compare with the same photo's `target: "base"`. If the style raised it, that is a finding.
- **`medianLuma`** outside the range means brighter or darker than they deliver. A dark composition can explain it. A plain portrait cannot.
- **`meanRgb`**: compare red over green and blue over green, not the raw values, so brightness does not hide a cast. Then check skin in the picture. A green lawn moves these numbers and skin tells the truth.
- **`shadowClipPct`** above the range: suits have closed up.

The numbers cover the whole frame, and a finished crop changes them. Use them to find the photo to look at, then compare the two pictures. A photo passes when both agree, or when you can name the difference in content.

Look for flicker as well. Neighbouring frames in one light should share white balance and contrast.

## 6. Correct the outliers

For a photo the style gets wrong, start from the proposal's own document: `inspect_photo {fileId}`, then `recipe` in the matching entry of `pendingRecipeProposals`. Change only what missed, usually `highlights`, `exposureEv` or `whiteBalance`. Draw it, compare again, and send it with `propose_edit_recipe`, saying in the rationale that it replaces the style's proposal.

Two proposals now wait on that photo. If the style batch is accepted whole, yours goes out of date. So list these photos by name and say: reject the style's proposal on these, accept the correction, then accept the rest.

If more than about a quarter of a situation needs correcting, stop. The style does not know that light. Report it, and edit the scene with `tanframe-edit-wedding`. The lasting fix is the photographer's: add delivered shoots in that light, and train again.

## Failure modes worth recognizing quickly

| Symptom | Cause |
| --- | --- |
| A style is refused as not trained | `report` is null. Only the photographer trains it, in the app |
| `Give photos ("kept" or "all") or fileIds, not both.` | Both were sent, or neither |
| `No photo of this shoot is kept yet.` | Cull first, or pass `fileIds` |
| Finished edits show a waiting proposal | `photos: "kept"` included edited photos |
| `pairs` is far above `trusted` | Finals were retouched heavily, converted, or matched to the wrong frame |
| Good on portraits, wrong on the dance floor | No finals in that light among the `samples` |
| Their split tone is missing | Colour grading is not learned |
| The style's crop does not match the finals | Crops are never learned |
| Error of kind `busy` | TanFrame is writing. Try again after a second or two |

## 7. Verify

1. `count` plus the length of `failed` equals the photos you asked for. Name every failed one.
2. Each lighting situation has at least three proposals compared with references, or is marked "no reference".
3. Every compared photo is inside its reference range, or is explained by content, or has a correction proposed.
4. No proposal sits on a photo that was already edited, unless the photographer asked. `query_photos {shootId, role: "originals", hasRecipe: true, hasPendingProposals: true}` returns `total: 0`. That filter also counts waiting culling proposals, so check `pendingCullProposals` before reading a hit as a failure.
5. `get_shoot_overview` shows `editedPhotos` unchanged. Unchanged is the pass: nothing was saved.

Report as a table of `situation / photos / references / median luma theirs → proposed / highlight clipping theirs → proposed / verdict`. Under it, give the style's name with `trusted`, `styleError` against `autoError` and `beatsAuto`, then the `batchId`, the corrections with what to reject, and the situations without a reference. Say "close to your finals in these scenes", never "identical". End with: "Proposed. Compare and accept in the Develop tab; nothing changes until you do."

## Where this stops

It applies a style the photographer has already trained, and measures how close it lands. It does not train, build a preset, learn from photos outside TanFrame, or copy another photographer's work. Retouching is `tanframe-retouch-portraits`.
