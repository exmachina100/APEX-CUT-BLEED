# Dashboard, recorder, AI models and workflows

Plan for four new areas. Mock: design artifact, Page 2 (dashboard, board, models, record, recording, workflow).
Status: see `PLAN.md`, Phase 2b.

## 1. Dashboard

The app opens here. One click starts each job.

| Part | What it does | Phase |
| --- | --- | --- |
| Quick start | New project, Record, From a link, Make with AI, Cut to a song, Add captions, Workflow, Import | 2b |
| Projects | Grid or board. Status: Idea, Edit, Review, Done. Date, notes, folder, shape, length | 2b |
| Files | Recordings, AI takes, Templates, Trash (30 days), folders, storage by type | 2b |
| In progress | Exports, AI runs, captions. Stop or show | 2b |
| Quick settings | Accent, light or dark, new project shape, autosave, proxies, ask before each AI run | 2b |
| Credits | Kie balance and 7-day use | 3 |
| Backup | Copy projects to a folder on each save | 4 |

- Data: one local index file. Each entry has project path, status, date, notes, folder, tags and thumbnail.
- Projects stay normal files. The index can be made again from the files.
- Commands: `home.project.setStatus`, `home.project.move`, `home.folder.add`, `home.search`, `home.index.rebuild`.

## 2. Recorder

### Levels

| Level | Shows | For |
| --- | --- | --- |
| Simple | Source, microphone, Record | A fast clip |
| Standard | Camera, computer sound, size, frame rate, clicks, keys, zoom on click | Lessons, demos |
| Pro | Separate tracks, codec, bit rate, more than one display, replay, script on screen, scenes | Long or live work |

### Scenarios

| Scenario | Set by default |
| --- | --- |
| Screen | Full display, computer sound |
| Window | One app, follows the window |
| Area | Box on the screen, project shape |
| Screen + camera | Camera in a corner, circle or box |
| Camera | Script on screen, clean voice |
| Voice | Microphone only, level meter |
| Computer sound | Sound that plays on the computer: all apps or one app. No picture |
| Game | 60 fps or more, replay of the last 30 s |
| Phone | Phone by USB cable |
| Tutorial | Clicks, keys, zoom, markers, chapters |

### Computer sound

The app can record the sound that plays on the computer, as it records the microphone.

- Capture switch on the Record screen: **Screen + sound**, **Screen**, **Sound only**.
- Source: all apps, or one app. The app never records its own sound.
- Microphone and computer sound are separate tracks. "Lower it when I talk" is a normal volume edit, so the user can change it.
- Sound only: WAV, 48 kHz, stereo. Option: stop when it goes quiet. The file goes to Media, ready for "Mark beats".
- With a microphone and loudspeakers, the microphone also hears the sound. Tell the user to use headphones.
- Some apps and protected media give silence. Say so. Do not try to avoid it.
- The user is responsible for the rights to the sound. Show this one time.
- Windows: WASAPI loopback for all apps, process loopback for one app. Check the minimum Windows version before build;
  on older versions, show only "All apps". macOS: ScreenCaptureKit. Linux: PipeWire monitor.
- Commands: `record.sound.source`, `record.capture.mode`.

### During and after

- During: pause, marker, draw, mute, camera on or off, script. Hotkeys. Countdown 3 s.
- Each source is its own file and its own track. Pointer, clicks and keys are data, not pixels. You can change them later.
- After stop: remove silence, zoom on clicks, captions, clean voice, cut filler words, chapters. Each is a normal edit with undo.
- A crash must not lose the recording: write in short parts.
- Recordings stay on this computer. A red mark always shows while recording.

### Build order

1. New crate `apex-record`, no UI dependency. Traits: `VideoSource`, `AudioSource`, `Recorder`.
2. Windows: microphone and computer sound first (sound only works alone), then display and window capture. Check crates and licences first.
3. Camera, pointer and key data, markers, pause.
4. Record screen, floating bar, area picker.
5. After-stop edits on the existing silence, caption and keyframe commands.
6. Game replay, phone, scenes. Then macOS and Linux.

Protected video shows black in a recording. The app says so and does not try to avoid it.

## 3. AI models

List: `docs/apex/kie-models.json`, 36 Kie models. 33 come from Witness Craft
(`reference/witness-craft/src/lib/pricing.ts`). 3 newer models come from kie.ai/pricing (2026-12-21).

- Filters: Video, Image, Edit, Music, Voice. Tags: Best, Fast, Pro, Max.
- Details: lengths, sizes, shapes, references, first and last frame, seed, sound, price at each size.
- Cost of a run: length × takes, in credits and dollars, before the run. No markup: the user brings the key.
- Kie prices change. The app keeps the list as data with a date, and shows the date.
- The short list of best models stays the default in AI tools. This screen shows all.
- MuAPI models in Witness Craft (Veo 3.1, Imagen 4, Lyria 3, Tripo and more) are not in this list. They need a second key.

## 4. Workflows

A workflow is an editing scenario. The user picks what they edit. The app sets up the project and shows the steps.

| Group | Workflows |
| --- | --- |
| Anime | Anime music video, Velocity edit, Fight scene, Character edit |
| Social | Reel or Short, Copy a style, Photo to video |
| Story | Vlog or travel, Event recap, Trailer |
| Talk | Talking video, Podcast clips |
| Screen | Tutorial, Game highlights |
| Business | Product ad, Before and after |

Data: `docs/apex/workflows.json` (16 workflows).

- Start sets the shape, the tracks and the first panel. It changes no clips.
- The editor shows the steps in one row above the timeline. Click a step to open its tool. Close the row at any time.
- Each step opens a normal tool. The user can do steps in any order or skip them.
- AI steps are extra. They show the cost and ask first.
- Users can save their own workflow.
- Commands: `workflow.list`, `workflow.start`, `workflow.goto`, `workflow.close`, `workflow.save`.

### Node editor

For users who want more control. "Change steps" on a workflow opens it.

- Steps: AI run, local edit, sound, check point, put on timeline. Links set the order and the inputs.
- Each step shows its cost. The total shows before the run. Spend caps apply.
- Check point: the run stops and waits before the next paid step.
- If a step fails: try again, ask, or stop. Finished steps are kept and not paid for again.
- File: `.apexflow` (JSON). Steps are registered commands, so MCP agents can make and run them.
- Commands: `flow.run`, `flow.stop`, `flow.approve`, `flow.estimate`.

## Look

- A theme changes the accent only. Backgrounds stay neutral, in light and dark.
- Types keep their own colour: video blue, text sand, sound effects amber, music teal, effects rose.

### Brand mark and generating state

- Brand: `docs/apex/brand`.
- The generating state is the Witness Craft one (`reference/witness-craft/src/components/generation-state.tsx`) with the pixel gate, in white. No circle, no sword.
- The gate is one solid shape, so it has no gaps. It fills from left to right, holds, then clears. One pass is 2.8 s.
- Behind it: the source frame, blurred, with a dark layer. Text: "Generating…".
- Use it for each AI run: preview, take, node, dashboard, media card. With animations off, show the full gate.
