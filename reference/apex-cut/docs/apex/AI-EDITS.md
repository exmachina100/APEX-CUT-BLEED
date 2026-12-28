# Apex Cut — AI edits with Kie models: scenarios and controls

Goal: the user edits real footage with video models (through Kie, BYOK) and keeps control of
where, when and how much the model changes. Model ids are filled in per scenario from the Kie
catalogue (`reference/witness-craft/` Kie list); the controls below do not depend on one model.
UI text follows ASD-STE100.

## 1. Scenarios

| # | Scenario | Input from the timeline | Output |
|---|---|---|---|
| S1 | Put me in it: put the user into a clip (replace one person) | clip range + person mask + face/body photos of the user | new take of the clip |
| S2 | Restyle: anime, cel shade, film, claymation | clip range + style image or style preset | new take, same motion |
| S3 | 3D to film: make a grey-box or game capture look real | clip range (+ depth/edges) + look reference | new take |
| S4 | Extend: continue a clip before or after its end | last/first frames + prompt + duration | new clip after/before |
| S5 | Re-camera: new camera move on the same scene | clip + camera path (push, orbit, crane, handheld) | new take |
| S6 | Change motion: new action for a character | clip + pose or motion reference clip | new take |
| S7 | Replace or add an object / product | clip + mask (+ product photos) | new take |
| S8 | Remove: erase a person, logo, sub or wire | clip + mask track | new take |
| S9 | Relight / time of day / weather | clip + light preset or reference | new take |
| S10 | Sound: new SFX, music or voice for the clip; lip sync | clip + text or voice reference | audio clip(s) / new take |
| S11 | Character back: same character in a new shot | character references + prompt | new clip |
| S12 | Fill a gap: make a shot between two clips | out frame of A + in frame of B + prompt | new clip in the gap |
| S13 | Upscale, frame interpolation, smooth slow-mo | clip | new take |
| S14 | Photo to motion | still + motion prompt + beat (anime "impact" shot) | new clip |

### Models

Only the best current models. The list is `crates/kie/src/models.rs`. Checked 2026-12-21.

| Model | Used for | Limits |
|---|---|---|
| Muse Video 2 | S1–S3, S4, S5–S9, S11: default for video, edits and references | 4–30 s, 720p, 20 images + 5 videos (30 s total) + 5 sounds |
| Kling 4.5 Preview | S12 fill a gap, S14 photo to motion, 1080p text to video | 3–45 s, 480p or 1080p, first and last frame |
| GPT Image 2.6 | New images, covers, style frames; edit | 16 images, mask, up to 4K |
| Nano Banana 3 | Image edits with a mask or many references | 14 images, mask, up to 8K |

Limits to plan for: no listed video model takes a mask or a seed, so region control must come from
"Keep outside" (our composite), and "same as last take" is not exact. S10 lip sync and S13 upscale need a
separate tool model, not chosen yet.

## 2. Controls (one Generate panel, the same for every scenario)

**Where (space)**
- Region: draw a mask, pick a person/object (AI select) or use the whole frame.
- The mask follows the subject (FilmCraft mask tracking). Feather and grow/shrink.
- Keep outside: everything outside the mask is composited back from the original, so the model
  cannot change it.

**When (time)**
- Range: the clip's In/Out, the In/Out marks, or beats (from `clip.beats`).
- Max length per call comes from the model (for example 4–30 s); longer ranges split into
  overlapping parts and join with a cross-fade at a cut point.
- Handles: extra frames before and after the range for clean joins.

**What stays (structure lock)**
- Keep: motion, depth, edges, pose, camera, timing, audio (each a toggle, where the model allows).
- Change strength: 0–100 % (how far from the source the model may go).
- Seed lock and "same as last take" for small changes.

**References (slots)**
- Character (1–4 photos, or a saved character), Product, Style, Location, Motion clip, Voice, Music.
- Each slot shows which model inputs it fills; a model that cannot use a slot greys it out.
- Saved characters and styles are project assets, used again in S11.

**Camera and look**
- Camera presets with a path you can edit on the frame; lens; shake amount.
- Look: preset or reference; colour match the result to the neighbour clips.

**Output**
- Aspect ratio and resolution: offered only from the values the model supports; reframe or pad
  for others.
- Takes: each run is a new take stacked on the clip (switch, compare, keep).
- Compare: split slider and side by side, original vs take.
- Variations: 1–4 per run.

**Cost and safety**
- Before a run: model, length, parts, price in credits, time. Spend caps from BYOK settings.
- Real people: S1 and S11 ask the user to confirm the photos are of them or of a person who agreed.
  No public figures. The confirmation is saved with the take.
- AI takes carry a label in the project and optional content credentials on export.
- Placeholder rule: if a model cannot do a control, say so in the panel and in MCP results.

## 3. How it works (engine)

1. Prepare: export the range (+ handles) as a proxy, the mask as a matte video, the
   reference images, and a control map (depth/pose/edges) when the model takes one.
2. Map: a per-model adapter turns panel values into the Kie task request; values the model
   cannot take are dropped and listed.
3. Run: Kie `createTask` → poll or webhook → download to the project media folder.
4. Place: import, conform to the sequence rate, align to the range, composite with "keep outside",
   add as a take on the clip. Undo removes it in one step.
5. Agent/MCP: every step is a command (`ai.generate.prepare`, `ai.generate.run`, `ai.take.use`,
   `ai.take.compare`), so the agent and Claude Desktop can do the same as the panel.

## 4. UI

- Generate panel tab in the inspector, with scenario chips at the top (Put me in, Restyle,
  Extend, Re-camera, Remove, Replace, Relight, Sound, Fill gap, Upscale).
- Timeline: takes badge on the clip; the AI range shows as an accent bracket.
- Program monitor: mask and camera path overlays; split compare slider.

## 5. Built (2026-12-25)

- `crates/engine/src/ai_run.rs`: `ai.run` (prepare, send, wait, get, place), `ai.runs`, `ai.stop`, `ai.fetch`, `ai.limits`,
  `ai.defaultModel`, `ai.take.use`, `ai.take.remove`. Takes are in the clip (`crates/project/src/takes.rs`).
- The model gets the clip's own media with no effects: 24 fps, a size of the model (for example 1280 × 720), 4 to 30 s.
  The effects, the speed and the place of the clip work on the take too.
- "Keep" and "Change" go to the model as words: no listed model has a control for them. The clip's own sound always stays.
- S1, S2, S3, S4, S5, S6, S7, S8, S9, S10 (sound effects), S11, S12 and S14 work with the whole frame. S13 and the
  region (Person, Draw, Keep the rest) do not work yet: the screen shows them dim.

## 6. Build order

1. Take stacking + compare slider + "keep outside" composite (no model needed; test with a dummy take).
2. Kie client + adapter for one image-to-video and one video-to-video model; cost preview.
3. Scenarios S2, S4, S13 (fewest controls), then S1/S7/S8 with masks, then S5/S6/S11/S12, then S10.
4. MCP commands and agent presets ("Put me in it", "Anime restyle", "Extend 3 s").
