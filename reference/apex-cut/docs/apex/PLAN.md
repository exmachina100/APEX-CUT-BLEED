# Apex Cut — Build plan

Extracted from [PRD.md](PRD.md). Tick items here as phases land.

**Platform priority: Windows first** (decided 2026-12-21); macOS and Linux keep building.


The build runs in six phases in [exmachina100/Apex-Cut](https://github.com/exmachina100/Apex-Cut); each phase ends with a working app and a short demo edit. This PRD is saved in the repo as `docs/apex/PRD.md` and `docs/apex/PLAN.md`, and every phase is checked against it.

### Phase 0 — Repo setup

- [x] Commit `docs/apex/PRD.md`, `docs/apex/PLAN.md` and an `AGENTS.md` that tells coding agents to read them first.
- [x] Copy Witness Craft into reference/witness-craft as the UI reference: design tokens, fonts (Archivo, IBM Plex Mono, Jockey One, Tiny5, Geist), brand marks, app icons, the Kie model catalogue and pricing, and the ArtCraft video-editor port.
- [ ] Cargo workspace with the crate layout above, CI for macOS, Windows, Linux.
    - [x] Manual Windows x64 build workflow (`.github/workflows/windows-build.yml`).
    - [ ] Apex crates (`apex-ai`, `apex-mcp`, `apex-agent`, …) added as their phases start.
- [ ] Import FilmCraft as the base workspace (first commit, with upstream notices); confirm it builds and exports an MP4.
    - [x] Imported at storytold/filmcraft@c4e987c1; `cargo check -p filmcraft` passes on Linux.
    - [ ] Full Windows build run and an MP4 export checked.

### Phase 1 — Editor shell in the Witness look

- [ ] `apex-ui`: Witness tokens in Rust (paper, ink, night, brand #ff4a17, line colours), font loading, mono-label, panel, tab, slider, curve and button widgets.
    - [x] Witness theme (`apex.witness`, light + dark) is the default; vendored `vendor/craft-theme` passes its contrast and state checks.
    - [x] Bundle Witness fonts (OFL): IBM Plex Mono (monospace + mono-label family), Jockey One (wordmark), Tiny5 (mark), Archivo Black (display). Inter stays the body face (Witness's Geist fallback).
    - [x] Rebrand: window and app name, Windows file properties, header lockup (pixel A + APEX CUT), new app icon, own data folder (`%APPDATA%\\Apex Cut`), updates only from exmachina100/Apex-Cut.
    - [x] Rebrand, rest: no FilmCraft or ArtCraft name, link or logo in the interface, in any language. The licence line in About stays.
    - [ ] Internal ids (`ai.storyteller.filmcraft`, crate and binary names, packaging scripts): with the installers in Phase 5.
    - [x] Mono capital labels on panel tabs and headings.
    - [x] Editor as Page 2 has it: bar over the timeline, shape and device chips, one line of monitor controls, outlined clips.
    - [x] Dashboard side panels: libraries, folders, jobs, quick settings, backup.
    - [x] Ultra wide 21:9: New Project shape, preview chip, ultra wide screen frame.
    - [x] Project cards and board on Home; Settings and Export pages; opening and logo animations; generating state (`brand::generating`).
    - [x] Keyboard focus: the Program timecode keeps it after Escape closes its menu.
    - [x] Ninja opening screen with sound (chosen): port `docs/apex/brand/splash/`; skip on click or key; Settings switches for picture and sound; still logo with reduced motion.
    - [x] The approved look (design artifact Page 2, brand Page 3): Witness neutrals, one accent, light and dark.
    - [x] Accent presets (8) and `view.accent.next` command to cycle them.
    - [x] Accent ring in the header.
    - [x] Custom accent colour in Settings.
    - [x] Neutral greys and small corners in the theme.
    - [x] Adjust panel: sliders with ruler ticks, keyframe diamonds, dotted speed-curve graph (`panels/adjust.rs`). All controls opens the full list.
    - [x] Program monitor device frames (auto by aspect ratio).
    - [x] Profile picture (16 original avatars + upload) and 16 themes.
    - [x] One look only: the old Page 1 look, FilmCraft's grey look and the other suite themes are deleted. Dark, light and 17 accents stay.
    - [x] Every button that does something is a hairline box with a small mono label; the main one has the accent.
    - [x] Not another Premiere: one editor screen, short menus, CapCut-style keys, short right-click menus and settings. `crates/ui-egui/src/own.rs` names what shows; the engine keeps every command for the agent, the CLI and MCP.
    - [x] Split cuts the clip and its own sound, not the music (`timeline.split`). A media clip opens over the same five buttons.
    - [x] Magnetic main track (PRD, P0): `timeline.magnet`, key P, `crates/edit/src/magnet.rs`. All edit commands keep to it.
        A sound of 10 s or more, or one marked as music or ambience, stays; text, captions and short sounds go with their clip.
    - [x] Back in the app after the cleanup: slip (Y) and slide (U), the full mixer, saved versions (File, Versions).
    - [x] The full mixer has our look (Audio, Mixer).
    - [x] Align and order for text, shapes and clips: Text, Place (`clip.align`, `clip.order`).
    - [x] The app's own words in Spanish, Hindi, Japanese and Brazilian Portuguese (no native speaker read the last three yet).
    - [ ] The other 13 languages show English for them. About 580 rare messages show English in all languages.
    - [x] UI text to ASD-STE100: the empty screens and the long messages. New text follows the rule (AGENTS.md).
- [ ] Window layout from the mockup: top bar, tool rail, library, program monitor, inspector, timeline, agent bar; dockable and collapsible.
    - [x] Default Editing workspace: library tabs left, Program centre, inspector tabs right, Timeline across the bottom.
    - [ ] Agent bar under the timeline (lands with Phase 3's agent).
    - [x] Fit any screen: breakpoints. Under 1280 px wide, put the inspector tabs with the library tabs; under 900 px, show one side panel at a time with a toggle; on short screens, give the timeline a minimum height and let the monitor shrink. Keep the layout across DPI scales.
- [x] Import media, thumbnails, waveforms; play, scrub, split, trim, ripple, snap; save and reopen a project. Checked in the real app with the mouse and the keys on H.264, H.265 and MP3 files.
- [x] Export H.264 MP4 with platform presets. Checked: 16:9 and 9:16 files from the Export page have the right size, length, picture and sound.
    - [x] Captions are in the picture of an export unless the user turns them off or asks for a caption file.

### Phase 2 — The anime-edit core

- [x] Speed: constant, presets, velocity graph, ramp-to-beat, frame blend.
    - [x] Speed curves: 8 presets + custom points (`clip.speedCurve`), media range kept, playback follows the curve.
    - [x] Curve graph in Adjust: drag, add and remove points; a hit goes to a near beat marker.
    - [x] On beats: slow on every 1, 2 or 4 beats of the music under the clip; the clip keeps its length (`clip.speedCurve` preset `beats`).
    - [x] Slow parts in Adjust: As it is, Blend, Flow (also on a curve that keeps the clip's length).
- [x] Beat detection lane and auto cut to beat.
    - [x] Engine: `clip.beats`, `clip.beats.mark` (beat markers), `sequence.cutToBeats` (every N beats); tests pass.
    - [x] Beat lane on the timeline; snap to beats (beat markers are snap points).
- [x] Keyframes on every parameter with the graph editor.
    - [x] Engine: Overshoot, Elastic and Bounce, also in the keyframe menu.
    - [x] Engine: hits on beats, zoom, shake, flash or RGB (`clip.beatHits`).
    - [x] In the inspector: the way to the next keyframe with its curve (`effects.setWay`), and hits on beats.
- [x] Transitions P0 set + anime originals; effects P0 set (glow, shake, flash, RGB split, speed lines, blur).
    - [x] Apex transitions folder: Slash Cut, Ink Wipe, Manga Panels, Speed Rush, Manga Tear, Smear, Impact Cut, RGB Shift.
    - [x] Apex effects folder: RGB Split, Impact Flash, Speed Lines, Impact Frame, Sparkle, VHS, Beat Hit (glow, shake, blur come from FilmCraft).
- [x] Masks (shapes, feather, keyframed), chroma key, blend modes, adjustment layers.
    - [x] Engine: circle, line, band, heart and star masks (`masks.add`).
    - [x] Engine: background of the frame, a color, the clip out of focus, or a picture (`sequence.background`).
    - [x] In the inspector: mask shapes with a small picture, blend, colors, switches and choices of an effect (the key color of Chroma Key too), and the background when no clip is selected.
    - [x] Adjust Layer card: a layer over the selected clips (`timeline.addAdjustmentLayer`).
- [ ] Text with animation presets; auto captions with local Whisper.
    - [ ] Try captions from real speech: the build computer cannot get the speech model (huggingface.co is blocked there).
    - [x] `clip.animate`: 10 moves in and out (Fade, Pop, Zoom, Slide, Rise, Drop, Spin, Shake, Glitch, Type) as normal keyframes.
    - [x] Captions one word at a time, with the times of the speech (`captions.setStyle` `words`: one, build, mark).
    - [x] Words in the Captions panel: All, One, Build, Mark with a word color.
    - [x] Remove silence: listens to the voice, no transcript needed (`sequence.removeSilence`).

### Phase 2b — Dashboard and recorder

Plan: `docs/apex/SCREENS.md` §1 and §2.

- [ ] Dashboard: quick start, project grid and board, folders, search, in-progress list, quick settings.
- [x] Workflows: 16 editing scenarios with project set-up and a step row in the editor (`docs/apex/workflows.json`; `workflow.list`, `workflow.start`).
    - [x] Save your own workflow; Change steps (with the node editor).
- [x] Recorder engine: `apex-record` (one clock, one file for each source, files stay readable after a crash) and the `record.*` commands.
- [x] Computer sound recording: screen + sound, screen, or sound only; all apps; own track; lower it for the voice.
    - [ ] One app only.
- [x] Record screen: screen, window, area, voice, computer sound; three levels; count; pause; markers; F9; a red mark on every screen.
    - [x] Linux with X11, checked with a real screen and a virtual sound card.
    - [ ] Windows and macOS: the code is there and compiles (`crates/record/src/desktop.rs`), but nobody ran it. Check it on a real computer.
    - [x] Linux with Wayland: the desktop's portal and PipeWire (`crates/platform/src/screen_cast.rs`, `pipewire.rs`). Wayland gives no keys and clicks of other apps, so F8, F10, "Start with the game" and "Show clicks" are not there.
    - [x] Camera, and screen + camera in a corner. Nobody tried it with a real camera yet.
    - [x] A small bar that floats over other apps.
        - [x] Keep the bar out of the picture: Windows and macOS leave it out (nobody ran it there yet); with X11 it goes under or over the area, or to another display. X11 with one full display: it shows in the video, and the page says so.
    - [x] Show clicks (the Click Rings effect, stays in its place in a zoom) and keys (titles on a Keys track). Only shortcuts and keys that write nothing are read; typing is never recorded.
    - [ ] Ask the user before an agent starts a recording (with Phase 3 MCP).
- [x] After-stop edits: captions, filler words. Checked with a test voice; try it with real speech.
    - [x] Silence, zoom on clicks, clean voice, markers, and the part before and after the user's own app is cut.
- [ ] Game replay, phone, tutorial; then macOS and Linux.
- [x] Project pack `.apexpack`: save, open, safety checks. No login: `docs/apex/SHARING.md`.
    - [x] Engine: `share.pack.estimate`, `share.pack.save` (full, light), `share.pack.open` with its checks (`crates/engine/src/pack.rs`).
    - [x] Screen: Export ▸ Project pack, and opening a pack from a file, a drop on the window or File ▸ Open.

### Phase 3 — AI and MCP

- [ ] `apex-commands` covers every edit; `apex-mcp` server over stdio and HTTP; test from Claude Desktop and Claude Code.
    - [x] An MCP server over stdio is in the engine (`crates/automation`, the `mcp` command of the CLI).
    - [x] An agent sees the cost of a run and cannot spend credits, change the limits or change the key: only the user can (`ai_run::agent_refused`).
    - [x] HTTP on this computer, with a token: `filmcraft-cli mcp --http PORT` (`crates/automation/src/http.rs`).
    - [x] A yes in the app for a paid run, a delete, a recording or a file that an outside agent writes over (`agent::outside`). The agent calls again to get the answer.
    - [x] Claude Code connects over stdio and HTTP (its health check; no edit by a model yet).
    - [ ] A real edit from Claude Desktop and Claude Code.
- [ ] BYOK settings with the OS vault, key tests, spend caps.
    - [x] `apex-kie` crate: key in OS keychain or env (`APEX_KIE_KEY`/`KIE_API_KEY`), createTask / recordInfo / credits, error codes in STE.
    - [x] Engine commands `ai.key.status|set|clear`, `ai.credits`, `ai.models`, `ai.generate`, `ai.task.status` (not journaled; results show only the last 4 characters of the key).
    - [x] Limits for one run and for 24 hours in Settings (`ai.limits`); a run over a limit is not sent. The credits used come from Kie.
    - [x] Results come to the project's media and to the Timeline: a take of the clip, a clip after it, a shot at a cut, or a sound (`ai.run`, `ai.take.use`). Checked with a stand-in for Kie; no run with a real key yet.
    - [x] A run that was stopped, or that ran when the app closed, can be got again (`ai.fetch`).
    - [x] Keys for Claude, OpenAI and Gemini in the OS vault, and a model on this computer (`agent.settings`, `agent.key.set`, `agent.test`). The page in Settings waits for the mock.
    - [ ] An ElevenLabs key of its own. Voices go through Kie now.
- [ ] Kie generation for video, image, music, SFX, voice, landing on the timeline.
    - [x] Short model list only (GPT Image 2.6, Nano Banana 3, Muse Video 2, Kling 4.5 Preview) with per-model limits; `ai.generate` sends nothing without `confirm: true`; Put me in needs `personAgreed`.
    - [x] Upload local clips and frames to Kie: the clip as 24 fps in a size the model takes, 4 to 30 s.
    - [ ] AI edits with controls: `docs/apex/AI-EDITS.md`.
        - [x] The AI screen: 13 edits, words, photos, consent, what to keep, change, length, model, cost and a yes before each run; takes with compare.
        - [x] Person and Draw: only a part of the picture changes. The take lies over the clip with a mask that follows the part. The person is found by the face; try it on real footage.
        - [x] Clips over 30 s in parts (`ai_parts.rs`), a voice reference, saved characters (`characters.rs`).
        - [x] Upscale with Topaz on Kie (`topaz/video-upscale`, 8 credits for 1 s at 1x and 2x, 14 at 4x; checked 2026-12-26). 60 fps on this
          computer with optical flow (`sequence.smooth`). Not run with a real key yet.
        - [ ] Try a long clip and a voice with a real key.
    - [x] Music, voice and sound effects from words on the Audio screen.
    - [x] A new video or picture from words only: New video and New picture on the AI screen.
- [x] Generating state: Witness Craft animation with the pixel A, on every AI run: `docs/apex/SCREENS.md`.
- [x] AI models screen with details and cost of a run: `docs/apex/SCREENS.md` §3, data in `docs/apex/kie-models.json`.
- [ ] Node editor for workflows: `docs/apex/SCREENS.md` §4.
    - [x] Steps, links, check points, what to do when a step fails, cost and limits (`flow.*`, `engine/src/flow.rs`). Finished steps are not paid for again. The user's own workflows are `.apexflow` files in `workflows` beside the settings.
    - [x] App: the canvas, the list and the settings of a step, as on Page 2 (`WitnessNodes`). Change steps on Workflows opens it (`panels/nodes.rs`).
    - [ ] A run with a real key.
    - [x] In the engine: voice, speed curve, color and captions (`flow.rs`).
    - [x] The same steps on the page.
- [ ] In-app agent with plan → apply, skills, frame look-back. Preset prompts: `docs/apex/agent-presets.json` (40, 7 groups).
    - [x] Engine: `crates/agent` talks with the model (Kie, Claude, OpenAI, Gemini, this computer); `crates/engine/src/agent.rs` makes the plan and does it (`agent.plan`, `agent.apply`, `agent.stop`, `agent.undo`). It sees the Timeline and small pictures, runs only edit commands, asks before a paid run or a delete, and is one undo step. Checked with a stand-in for the model; no run with a real key yet.
    - [x] App: the agent bar, plan, work, result, permission and Settings ▸ AI ▸ Agent, as on Page 2 (`WitnessAgent`, approved 2026-12-26). `panels/desk/agent.rs`, `panels/look.rs`.
    - [x] Skills: files on this computer, in `skills` beside the settings (`agent.skills`, `agent.skill.save`, `agent.skill.delete`). Four come with the app.
    - [ ] A run with a real key. The model choice of each service in Settings (the engine has it).
- [ ] Decide on the GPUI front end with a one-week spike.

### Phase 3b — Reference and creator loop

Approved by P on 2026-12-26 and built: Page 2, `WitnessNext` (new video, new picture, characters, long clips and voice, safe areas, hook check, cover, all shapes, brand kit, reference board, keep a video and share a style, long video to shorts).

- [ ] Link import from YouTube and Instagram Reels through the external downloader, with Reference mode as default and the rights notice.
    - [x] Reference mode: the app gets the video, reads its style, and deletes it (`reference.get`, `engine/src/reference.rs`). One public video of 10 minutes or less, no sign-in. A file on this computer works too.
    - [x] The app finds yt-dlp and a JavaScript program (Deno, Node or QuickJS) and shows the line that installs them. The app's own code stays Rust.
    - [ ] Try YouTube, Shorts and a public Reel on a real computer. Not tried yet: the build computer cannot reach these sites. Tried there: the real yt-dlp with a local video.
    - [x] Keep the video as media, after the user says that they have the rights.
- [ ] Style decode, on the Templates screen (Page 2, `WitnessTemplates`; `panels/templates.rs`).
    - [x] Shots, the cuts that are not certain, the beats and the sound.
    - [x] Flash, shake, zoom and RGB split, and the speed in each shot as an estimate (`render/src/style.rs`). The colour comes from the pictures of the shots.
    - [x] Corrections of the cuts: right-click a shot (`reference.fixCut`).
    - [x] The `.apexstyle` file to share (`reference.share`, `reference.open`).
    - [x] Transitions (dissolve, through black or white, push, whip), blur and glow, and the place, size, color and time of
          the text (`render/src/style/`). The app does not read the words. A wipe and a text animation are not found.
- [ ] Recreate.
    - [x] Fill the places with own clips, and make an edit with the same cuts and shape (`reference.edit`). Save as a template (`reference.saveTemplate`).
    - [x] Copy the speed curves, the effects and the colour, each with a switch. The Style match score of the open edit (`reference.compare`).
    - [x] Re-time to the user's music, in the engine (`reference.edit` with `music`, `engine/src/retime.rs`): each cut goes to its beat of the song, and a drop comes at a drop.
    - [x] The Music row on the Templates screen: the cuts go to the beats of the user's song (`reference::music`).
- [x] Creator P0/P1 tools: reference board, safe-zone overlay, hook check, multi-format export, cover maker, brand kit; all exposed over MCP.

Page 2, `WitnessShip`, is approved (2026-12-27): agent model, send and get with a code, video link, storage, notes, remove
background, upscale and 60 fps, workflow steps, first start, update, speed check.

### Phase 4 — Parity pass

CapCut and VN rows of the PRD that the app does not have yet (checked 2026-12-24). Each new screen part is mocked first.

- [ ] The engine has it; it needs a place in the app:
    - [x] Text templates: cards in Text (`graphics.template.*`).
    - [x] Shapes and emoji: cards in Text (`graphics.newShape`).
    - [x] Voice effects: cards in Audio (pitch, telephone, robot, echo from the sound effects).
    - [x] Templates: replace the media and keep the edit (`template.use`; Edit, Template). The Templates screen in the top bar: Phase 3b.
    - [x] GIF and ProRes on the Export page.
    - [x] A mask that follows a subject: a Follow button (`masks.track`).
- [ ] New in the engine:
    - [x] Text or a sticker that follows a person or a point (`clip.follow`; Text, Place). A face is found on the user's computer (SeetaFace); with no face, the part that moves.
    - [x] Auto reframe, 16:9 to 9:16, 4:5, 1:1 (`sequence.reframe`; Edit, Frame). Makes a copy.
    - [x] Split-screen layouts (`clip.layout`; Edit, Layouts).
    - [x] Own stickers: PNG, GIF, WebP, Lottie, with loop and speed (`sticker.import`; Text, Shapes). Lottie files with pictures, text or effects in them: not yet.
    - [x] Remove the background on the user's computer (`clip.cutout`; Edit, Adjust, Background). U2-Net small (Apache-2.0, 4.5 MB)
          with the `rten` crate. One picture takes about 1 s on 2 slow cores. The cutout goes with a project pack.
    - [x] Lyrics on the beat, by tap, or from an .lrc file (`lyrics.*`; Text, Lyrics). The app does not hear the words: that needs a speech model that can read songs.
    - [x] An edit as a template: other clips, words and music in a copy (`template.use`; Edit, Template).
    - [x] Long video to shorts (`shorts.rs`), by the words and by the sound.
- [ ] Every P1 row in the feature tables: tracking, stabilisation, optical flow, AI cutout, colour wheels and scopes, audio cleanup, ducking, stems, templates, compound clips, proxies, ProRes and GIF export.

Approved by P on 2026-12-27: Page 2, `WitnessParity`.

- [x] Translate captions: `captions.translate` is built (the agent service, or lines that an agent gives). Screen: Text, Captions.
- [x] Steady: `clip.steady` is built. Screen: Edit, Clip.
- [x] Motion blur: `clip.motionBlur` and the effect `apex_motion_blur` are built. Screen: Edit, Clip.
- [x] Shape from another layer: `clip.shapeFrom` and the effect `apex_shape` are built. Screen: Edit, Clip.
- [x] Split the sound: `clip.splitSound` (on this computer) and `ai.run` with `split_sound` (Kie `ai-music-api/separate-vocals`) are built. Not run with a
      real key. Kie does not have ElevenLabs audio isolation any more. Screen: Audio, Sound.
- [x] Openings: `hook.openings` and `hook.makeOpenings` are built. Screen: Edit, Hook.
- [x] Ideas and shot list: `ideas.*` is built. Screen: Edit, Ideas.
- [x] Less noise: `clip.lessNoise` and the effect `apex_less_noise` are built. Screen: Edit, Clip.
- [x] Game replay: the last 15 s to 2 min stay in memory; F10 saves them (`crates/record/src/replay.rs`). "Start with the game" starts it when an app fills the screen.
- [x] Tutorial with chapters: F8 starts a chapter, and each gets a title on its own track (`record.start` with `tutorial`).
- [x] Record one app only (`apps/filmcraft/src/app_sound.rs`): Linux by a direct PulseAudio stream, Windows by process loopback (type-checked, not run).
    - [ ] One app on macOS (process taps, 14.4 or later).
- [x] Phone by USB cable: Android through `adb` (`crates/record/src/phone.rs`); tested with a simulated phone, not a real one.
    - [ ] The sound of the phone.
- [x] Direct send by code, video link on the user's own storage, notes import: `docs/apex/SHARING.md`. Export ▸ Send, Home ▸ Get,
      Settings ▸ AI ▸ Storage, Edit ▸ Notes (`share.*`, `crates/share`, `engine/src/share.rs`).
    - [ ] Try it between two real computers, and with a real S3 storage. Checked with two apps on one computer and a stand-in storage.
- [x] Check against CapCut and VN on 10 reference edits: `docs/apex/PARITY-CHECK.md`. The two apps did not run here.
    - [ ] Edit by words, and find spoken words in Media. The mock waits for approval: Page 2, `WitnessWords`.

### Phase 5 — Beta

- [ ] Signed installers (macOS notarised, Windows MSIX, Linux AppImage). They need the user's Apple and Windows accounts.
- [x] First start with a sample edit of 12 seconds (`file.openSample`, `engine/src/sample.rs`, `panels/start.rs`).
- [x] New versions: Settings, About (`panels/apex_about.rs`). The app reads the releases of the repository. There is no release yet, and the
      version is still the engine's 0.21.1: give Apex Cut its own number with the first release.
- [x] Crash reports: the app opens a new issue in the browser with the report in it. The user sends it. It works for others when the
      repository is public.
- [x] Speed check, preview size and small copies of big clips: Settings, Look, Speed (`panels/speed.rs`).
- [ ] Performance gate: 60 s 1080p60 anime edit previews at 60 fps on a mid-range laptop GPU. Read it with the speed check on that laptop.

## Risks and open questions

### Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| FilmCraft is alpha; its own README lists speed on large footage and H.264-only software export as gaps | Slow preview, limited export | Proxies from day one; hardware encode paths; fallback media layer on FFmpeg bindings |
| egui may not reach the polish of the mockup | Editor feels less premium than CapCut | Custom-painted timeline, monitor and curves; GPUI spike in Phase 3 |
| Kie model IDs and prices change often | Broken jobs, wrong estimates | Catalogue as a data file updated without a release; test call per model in CI |
| Pure-Rust codecs can’t cover every camera format | Some imports fail | Clear unsupported-file message; optional FFmpeg import helper later |
| Agent edits surprise the user | Lost trust | Plan-first, one undo group per agent run, approval for spend and deletes |
| Scope: CapCut + VN parity is very large | Slipping beta | P0 / P1 / P2 discipline; beta ships on P0 only |

### Open questions

- **Decided — engine:** fork FilmCraft (whole workspace, upstream c4e987c1).
- **Decided — Witness Craft:** copied into `reference/witness-craft` as the UI source of truth; its tokens, fonts, brand marks, layout patterns and Kie catalogue are ported to Rust. Its TypeScript does not run in Apex Cut.
- **Agent LLM default:** which provider should first-run setup suggest?
- **Platform priority:** which OS is tested first (macOS or Windows)?
- **Fonts:** Witness Craft loads Archivo, IBM Plex Mono, Jockey One, Tiny5 and Geist from Google Fonts; Apex needs the OFL font files bundled, with licence files.
