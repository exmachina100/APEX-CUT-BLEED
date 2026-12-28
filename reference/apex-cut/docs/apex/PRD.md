# Apex Cut — PRD and build plan

Living copy: https://claude.ai/artifact/Vi33cviGRZtUuR6kpp6ptF · snapshot 2026-12-22

## Summary

Apex Cut is a native desktop video editor, written in Rust, for anime edits (AMVs) and fast, effect-heavy general edits. It pairs a CapCut/VN-level toolset (speed ramps, masking, transitions, effects, captions, beat sync) with an AI agent that can drive the timeline through MCP, and with Kie-powered generation of video, music, sound effects and voice.

**Vision:** the editor an anime editor opens when CapCut feels like a toy and After Effects feels like a chore. Every cool move (velocity ramp, shake on the beat, flash cut, glow, RGB split) is one gesture or one prompt away, and always lands as editable keyframes on a real timeline.

**Look and feel:** the Witness Craft design system (paper and red-orange palette, IBM Plex Mono labels, Archivo display type, Jockey One and Tiny5 lockup), in a dark-first editing workspace.

### Who it is for

| User | What they make | What they need most |
| --- | --- | --- |
| Anime / AMV editor | 15–90 s edits synced to a song | Velocity ramps, beat markers, flash and shake presets, glow, masking, smooth 60 fps preview |
| Short-form creator | Reels, Shorts, TikToks | Auto captions, templates, 9:16 reframe, music and SFX library, fast export |
| General editor | YouTube videos, vlogs, promos | Multi-track editing, ripple tools, audio mixing, color, titles |
| AI-first creator | Videos built from generated shots | Generate clips, music and voice inside the timeline; let an agent do the rough cut |

### Goals for v1.0

- A 60 s, 1080p60 anime edit with 40+ cuts, ramps and effects previews in real time on a mid-range laptop GPU.
- Every editing action is a command that the UI, keyboard, CLI and MCP agent all call the same way.
- Kie generation (video, image, music, SFX, voice) drops results straight onto the timeline as clips.
- Exports H.264/HEVC MP4 up to 4K, with platform presets.

### Not in v1.0

Mobile apps, real-time multi-user collaboration, a template marketplace, and plugin formats (OpenFX, VST3).

## Platform and architecture

Apex Cut is a native desktop app for macOS, Windows and Linux, written in Rust end to end: UI, timeline engine, GPU compositor, audio engine, AI agent and MCP server. There is no web view and no JavaScript.

### Recommended starting point: build on FilmCraft’s engine

[FilmCraft](https://github.com/storytold/filmcraft) is a pure-Rust, MIT/Apache-2.0 non-linear editor from the ArtCraft team, the same lineage Witness Craft was ported from. Its README states it ships its own Rust codecs and containers with no FFmpeg inside, a wgpu compositor, hardware decode and encode, 90+ effects, about 30 transitions, Bezier keyframes, captions, and 650+ commands exposed over CLI, JSON and MCP. Its front end is egui and is separate from the editing core. It is still alpha.

Decision (Dec 21): Apex Cut is a fork of the whole FilmCraft workspace at upstream commit c4e987c1, imported as the repo’s first commit. Its UI is restyled to the Witness Craft look through FilmCraft’s theme tokens, then reshaped into the Apex layout; Apex-specific crates are added beside FilmCraft’s. Fallback if the vendored engine proves too slow or unstable: the same crate layout on `ff-decode`/`avio` (FFmpeg bindings) or GStreamer for media I/O.

### Stack

| Layer | Choice | Why |
| --- | --- | --- |
| UI | egui + custom painters (FilmCraft’s front end, restyled); GPUI evaluated in Phase 3 | Fastest path to a working editor; the timeline, ramp curve and monitor are custom-painted either way |
| GPU | wgpu (Metal, DX12, Vulkan) with WGSL shaders | One renderer for preview and export |
| Media I/O | FilmCraft codecs; hardware decode/encode via VideoToolbox, Media Foundation, VA-API, NVDEC/NVENC | Real-time 1080p60 scrubbing |
| Audio | FilmCraft audio DSP; `symphonia` for audio decode; `cpal` for output | Mixer, ducking, loudness |
| Transitions | `gl-transitions` GLSL catalogue ported to WGSL, plus Apex originals | 120+ transitions on day one |
| Speech | `whisper-rs` (local whisper.cpp) | Offline auto captions |
| AI agent / MCP | `rmcp` (official Rust MCP SDK): server over stdio and streamable HTTP, plus client | Claude Desktop, Claude Code and in-app agent all drive the same commands |
| Generation | `reqwest` client for Kie (`createTask` → poll or webhook → download) | Video, image, music, SFX, voice |
| Keys | `keyring` crate (macOS Keychain, Windows Credential Manager, Secret Service) | BYOK stored in the OS vault, never in project files |
| Project store | SQLite (`rusqlite`) + portable `.apex` JSON export, OpenTimelineIO interchange | Autosave, versions, round-trip with other NLEs |

### Crate layout

```
apex-cut/
  crates/
    apex-core        time, rational frame math, ids, project model
    apex-timeline    tracks, clips, ripple/roll/slip/slide, compound clips
    apex-commands    command registry, undo/redo, macros (every edit is a command)
    apex-render      wgpu compositor, effects, transitions, masks, blend modes
    apex-fx          effect + transition library (WGSL), presets
    apex-motion      keyframes, Bezier graphs, speed ramps, optical-flow retime, tracking
    apex-audio       mixer, waveforms, beat detection, ducking, loudness
    apex-text        titles, captions, text animation, SRT/VTT
    apex-media       decode/encode, proxies, thumbnails (vendored FilmCraft codecs)
    apex-ai          Kie client, job queue, BYOK key vault, model catalogue
    apex-agent       in-app agent loop, plans, tool-calls into apex-commands
    apex-mcp         MCP server + client (rmcp)
    apex-ui          Witness-styled design system: tokens, fonts, widgets
  apps/
    apex-desktop     the editor
    apex-cli         headless render, batch export, scripting
  (FilmCraft crates)  forked in place: codecs, edit, engine, render, gpu, audio-dsp, captions, text, ui-egui…
```

Rule: nothing below `apex-ui` depends on a UI toolkit, so the agent, CLI and any future front end share one engine.

## Feature set: CapCut and VN parity, plus Apex extras

Apex Cut covers every editing feature CapCut and VN offer, then adds the anime-edit tools neither does well. P0 ships in the first public beta, P1 by v1.0, P2 after. The CapCut and VN columns are from product knowledge, not a fresh audit; recheck them against both apps before the beta.

### Timeline and core editing

| Feature | CapCut | VN | Apex | Priority |
| --- | --- | --- | --- | --- |
| Unlimited video, audio, text, FX and sticker tracks | Yes | Yes | Yes, plus lockable and collapsible track groups | P0 |
| Split, trim, delete, duplicate, replace clip | Yes | Yes | Yes | P0 |
| Ripple, roll, slip, slide edits | Partial | Partial | Full set with keyboard modifiers | P0 |
| Magnetic main track and snapping | Yes | Yes | Yes, snap to beats, markers and keyframes | P0 |
| Frame-precise trim and zoomable timeline | Yes | Yes | Yes, down to one frame per 40 px | P0 |
| Freeze frame, reverse, extract audio | Yes | Yes | Yes | P0 |
| Picture-in-picture overlays | Yes | Yes | Yes | P0 |
| Compound / nested clips | Yes | Yes | Yes, editable in place | P1 |
| Markers with notes and colours | Yes | Yes | Yes, plus beat markers as their own lane | P0 |
| Multi-select, group, link audio/video | Yes | Yes | Yes | P0 |
| Undo history panel | Limited | Limited | Full history with named steps (agent steps grouped) | P0 |
| Proxy media for 4K | Yes | Yes | Yes, background generation | P1 |
| Canvas formats 9:16, 16:9, 1:1, 4:5, 21:9, custom | Yes | Yes | Yes | P0 |
| Canvas background: colour, blur, image | Yes | Yes | Yes | P0 |
| Auto reframe 16:9 → 9:16 with subject tracking | Yes | No | Yes | P1 |

### Speed and time

| Feature | CapCut | VN | Apex | Priority |
| --- | --- | --- | --- | --- |
| Constant speed 0.1×–100× with pitch keep | Yes | Yes | Yes | P0 |
| Speed curves with presets (Montage, Hero, Bullet, Jump cut, Flash in/out) | Yes | Yes | Yes, plus anime presets (Impact, Snap-zoom, Slow-hit) | P0 |
| Custom velocity graph with Bezier handles | Yes | Yes | Yes, graph editor shared with keyframes | P0 |
| Smooth slow motion (optical flow frame interpolation) | Yes | No | Yes: frame blend, optical flow, AI interpolation | P1 |
| Ramp to beat: speed curve snaps its peaks to beat markers | No | No | Yes | P0 |
| Time remap by keyframes, hold frames | Partial | No | Yes | P1 |

### Keyframes and motion

| Feature | CapCut | VN | Apex | Priority |
| --- | --- | --- | --- | --- |
| Keyframes on position, scale, rotation, opacity, effect params | Yes | Yes | Yes, every numeric parameter | P0 |
| Easing curves and graph editor | Yes | Yes | Yes: linear, Bezier, hold, elastic, bounce, custom | P0 |
| Motion tracking (attach text or sticker to a subject) | Yes | No | Yes, point and planar | P1 |
| Camera shake, zoom punch, wiggle | Via effects | No | Native motion behaviours with beat sync | P0 |
| Motion blur on keyframed movement | Yes | No | Yes, shutter angle control | P1 |
| Stabilisation | Yes | No | Yes | P1 |
| 3D layer transform (tilt, perspective) | Limited | No | Yes | P2 |

### Masking, keying and compositing

| Feature | CapCut | VN | Apex | Priority |
| --- | --- | --- | --- | --- |
| Shape masks: linear, mirror, circle, rectangle, heart, star | Yes | Yes | Yes | P0 |
| Feather, invert, expand, keyframed masks | Yes | Yes | Yes | P0 |
| Bezier pen masks with per-point feather | No | No | Yes | P1 |
| Track mask to subject | Limited | No | Yes | P1 |
| Chroma key with spill suppression | Yes | Yes | Yes | P0 |
| Remove background / AI cutout (rotoscope) | Yes | No | Yes, local segmentation model, Kie fallback | P1 |
| Blend modes | Yes | Yes | 26 modes | P0 |
| Track matte (alpha, luma) | No | No | Yes | P1 |
| Split screen layouts | Yes | No | Yes | P1 |

### Transitions

| Feature | CapCut | VN | Apex | Priority |
| --- | --- | --- | --- | --- |
| Basic: cross dissolve, fade to black/white, wipe, slide, push | Yes | Yes | Yes | P0 |
| Camera-move: zoom in/out, spin, whip pan, shake, pull in | Yes | Some | Yes, with motion blur | P0 |
| Glitch, RGB split, flash, light leak, burn, blur | Yes | Some | Yes | P0 |
| Anime set: speed lines, impact frame, smear, ink wipe, panel cut, manga tear | No | No | Yes, Apex originals | P0 |
| Shader catalogue (gl-transitions, 120+) | No | No | Yes | P1 |
| Adjustable duration, direction, easing; drag between clips | Yes | Yes | Yes | P0 |
| Custom transition builder (masks + keyframes saved as preset) | No | No | Yes | P2 |

### Effects, filters and colour

| Feature | CapCut | VN | Apex | Priority |
| --- | --- | --- | --- | --- |
| Video effects library (glow, blur, shake, VHS, grain, retro, distortion) | Yes | Yes | Yes, 100+ | P0 |
| Anime FX: speed lines, sparkle, outline/edge glow, bloom, CC flash, deep glow | Partial | No | Yes | P0 |
| Body and face effects (AI) | Yes | No | P2, Kie or local models | P2 |
| Filters / looks with intensity | Yes | Yes | Yes | P0 |
| Adjust: exposure, contrast, saturation, temperature, tint, sharpen, vignette | Yes | Yes | Yes | P0 |
| HSL, curves, colour wheels | Yes | Curves | Yes, plus scopes (waveform, vectorscope, histogram) | P1 |
| LUT import (.cube) | Yes | Yes | Yes | P0 |
| Adjustment layers | Yes | No | Yes | P0 |
| Effect stack per clip, reorder, keyframe any param | Partial | Partial | Yes | P0 |
| AI upscale, relight, denoise | Yes | No | Yes, Kie (Topaz and others) | P1 |

### Text, titles and captions

| Feature | CapCut | VN | Apex | Priority |
| --- | --- | --- | --- | --- |
| Text with fonts, stroke, shadow, background, gradient | Yes | Yes | Yes | P0 |
| Text animation in, out, loop; per-character | Yes | Yes | Yes, plus kinetic typography presets | P0 |
| Text templates | Yes | Yes | Yes, Witness-styled pack | P1 |
| Auto captions with word highlight styles | Yes | Yes | Yes, local Whisper, 90+ languages | P0 |
| Caption editing, translate, burn-in or SRT/VTT export | Yes | Partial | Yes | P0 |
| Text to speech voices | Yes | No | Yes, Kie (ElevenLabs) | P1 |
| Lyrics auto-sync to music | Yes | No | Yes | P1 |
| Stickers, emoji, shapes, GIFs | Yes | Yes | Yes, plus import of Lottie and PNG sequences | P1 |

### Audio

| Feature | CapCut | VN | Apex | Priority |
| --- | --- | --- | --- | --- |
| Music and sound effects library | Yes | Yes | Yes, plus Kie generation | P0 |
| Record voiceover | Yes | Yes | Yes | P0 |
| Volume keyframes, fade in/out | Yes | Yes | Yes | P0 |
| Beat detection and auto beat markers | Yes | Manual | Yes, onset + tempo detection, editable | P0 |
| Auto cut to beat (place clips on beats) | Yes | No | Yes | P0 |
| Noise reduction, voice enhance | Yes | No | Yes | P1 |
| Voice changer / effects | Yes | Some | Yes | P1 |
| Auto ducking under voice | Yes | No | Yes | P1 |
| Stem separation (vocals, drums, bass) | No | No | Yes, Kie or local | P1 |
| Mixer with buses and loudness meter (LUFS) | No | No | Yes | P1 |

### AI editing (beyond generation)

| Feature | CapCut | VN | Apex | Priority |
| --- | --- | --- | --- | --- |
| Long video to shorts (auto highlights) | Yes | No | Yes, via agent | P1 |
| Script to video | Yes | No | Yes, Kie video + voice + agent assembly | P2 |
| Scene / shot detection on import | Partial | No | Yes | P0 |
| Remove silences and filler words | Yes | No | Yes | P1 |
| Natural-language edit commands | Limited | No | Yes, every command, via agent and MCP | P0 |

### Project, templates and export

| Feature | CapCut | VN | Apex | Priority |
| --- | --- | --- | --- | --- |
| Templates (replace media, keep edit) | Yes | Yes | Yes, any project can be saved as a template | P1 |
| Project autosave and versions | Yes | Yes | Yes, local SQLite plus named snapshots | P0 |
| Export resolution up to 4K, 24–120 fps, bitrate control | Yes | Yes | Yes | P0 |
| Codecs: H.264, HEVC, ProRes, GIF, PNG sequence, audio-only | Partial | Partial | Yes | P0 / P1 |
| HDR export | Yes | No | P2 | P2 |
| Platform presets (TikTok, Reels, Shorts, YouTube) | Yes | Yes | Yes | P0 |
| Project sharing / import file | Cloud | .vnp | `.apex` package with media | P1 |
| Interchange: OTIO, FCPXML, EDL | No | No | Yes, from the FilmCraft engine | P2 |

## AI: MCP-native agent, AI editing and Kie generation

Every edit in Apex Cut is a typed command in `apex-commands`. The keyboard, the UI, the in-app agent, the CLI and outside agents over MCP all call the same commands, so anything a person can do, an agent can do, and every agent edit lands as normal undoable timeline state.

### MCP server (Apex exposes itself)

- Transports: stdio (for Claude Desktop and Claude Code) and streamable HTTP on localhost, built with `rmcp`.
- Tools grouped by domain: `timeline.*` (add, split, move, ripple, trim), `speed.*` (set\_ramp, ramp\_to\_beats), `fx.*`, `transition.*`, `mask.*`, `keyframe.*`, `text.*`, `caption.*`, `audio.*` (detect\_beats, duck, normalize), `generate.*`, `export.*`, `project.*`.
- Resources: the project as JSON, the timeline at a time range, the beat map, the clip list, the transcript, and a rendered frame as PNG so the agent can look at its work.
- Safety: destructive tools (delete, overwrite export, spend credits) ask for approval in the app; every agent session is one named undo group.

### MCP client (Apex uses other tools)

Users can connect outside MCP servers (for example their Witness AI account, a stock library, a file host) from Settings; their tools show up to the in-app agent.

### In-app agent

- Agent bar under the timeline plus an Agent tab in the inspector.
- The agent answers with a plan of steps first (“detect beats, cut V1 on each drop, ramp 0.3×→3× into hits, flash + shake on chorus”); Apply runs it, Step runs one at a time.
- Model: BYOK, any of Anthropic, OpenAI, Gemini, or an LLM through Kie; local models via an OpenAI-compatible endpoint (Ollama, LM Studio).
- Skills: saved agent recipes (“AMV starter”, “Podcast to Shorts”, “Caption + punch-in”) stored as files in the project or user library.

### Generation through Kie

Kie provides one key and one `createTask` flow for many models. Witness Craft already wires a Kie model catalogue (Kling 3.0, Seedance 2.5, Veo 3.1, Wan, Hailuo, PixVerse V6, GPT Image 2, Seedream 5.5, Flux 2, Suno, Lyria 3, ElevenLabs TTS, Suno sounds, Topaz upscale); Apex ports that catalogue and its request contracts to Rust (`apex-ai`).

| Generate | Where it appears | Lands on timeline as |
| --- | --- | --- |
| Video (text to video, image to video, first/last frame, extend) | Library → Generate card; right-click a gap | Video clip filling the gap, with prompt stored on the clip |
| Image (stills, backgrounds, stickers) | Library → Generate | Image clip or sticker |
| Music (Suno, Lyria): from prompt, extend, cover, stems | Audio tab → Generate | Music clip with beat map pre-computed |
| Sound effects (whoosh, impact, riser…) | Audio tab, or agent “add SFX on every cut” | SFX clips snapped to cuts |
| Voice (TTS, voice change) | Text / caption context menu | Voice clip aligned to caption |
| Edit existing footage (video-to-video, upscale, relight, background removal) | Clip context menu | New clip version, original kept |

Jobs run in a background queue with progress chips on the clip placeholder; results are cached in the project’s media folder with prompt, model, seed and cost metadata.

### BYOK: bring your own keys

Apex Cut ships without a backend. Users paste their own keys and pay providers directly.

- **Settings → Keys** lists providers: Kie (required for generation), Anthropic, OpenAI, Gemini (agent LLM), ElevenLabs (optional direct voice). Each row: paste field, Test button, status, remove.
- Keys live in the OS vault through the `keyring` crate (macOS Keychain, Windows Credential Manager, Linux Secret Service); never in project files, logs or MCP resources. Environment variables (`KIE_API_KEY` etc.) override for CI and the CLI.
- Test calls a free endpoint (account or credit balance) and shows remaining Kie credits in the top bar.
- Before every paid call Apex shows the model’s price estimate from the catalogue; a per-session spend cap and a monthly cap stop jobs past the limit. Agent-initiated spending always asks first.
- Failed Kie tasks are not charged by Kie; Apex marks them failed and offers retry.
- Optional later: a “Witness credits” mode that routes calls through the existing Witness Craft metered endpoint instead of a personal key.

## Reference import and style templates

Paste a YouTube or Instagram Reels link, and Apex Cut decodes how the edit was made (cuts, beat sync, speed ramps, effects, transitions, text, colour) into a reusable **Style Recipe** that it can rebuild with your own clips and music.

### Link import (YouTube, Instagram Reels)

- **Paste a link** in Library → Import → From link, or tell the agent “use this reel as the reference”. Single videos, Shorts and public Reels; playlists later.
- **Two modes.** *Reference* (default): download, analyse, keep only the Style Recipe plus low-res thumbnails, then delete the media. *Import as media*: keep the file in the project, only after the user confirms they own it or have permission.
- **Downloader.** Video sites change their formats often, so Apex calls an external downloader the user installs once (yt-dlp, public domain licence) through a small Rust wrapper with progress and a format picker. This keeps the app itself Rust-only and lets the downloader update on its own. Instagram private or login-only posts are not supported; Apex never asks for Instagram or Google passwords.
- **Rights and terms.** YouTube’s and Instagram’s terms restrict downloading content you don’t own. Apex shows that notice on first use, defaults to Reference mode, never re-uploads reference footage, and labels a project that still contains imported third-party media.
- **Local files too.** A reference can also be any video file on disk or a screen recording.

### Style decode: what the analyser extracts

| Signal | How | Becomes in the recipe |
| --- | --- | --- |
| Cuts and shot lengths | Frame-difference and histogram shot detection | Slot list with durations |
| Music structure | Onset, tempo and drop detection on the audio | Beat grid, sections (intro, build, drop) |
| Cut-to-beat sync | Compare cut times to the beat grid | Which slots snap to beats, offbeats or drops |
| Speed ramps, slow motion, freezes | Optical-flow magnitude over time vs the source’s natural motion | Speed curve per slot |
| Flash, shake, zoom punch, blur, RGB split, glow | Luma spikes, global-motion jitter, scale change, channel offset, bloom detection | Effect events at times, with strength |
| Transitions | Classifier on frame strips around each cut (cut, dissolve, whip, zoom, flash, glitch, mask wipe) with a vision LLM to confirm | Transition per cut |
| Colour look | Histogram and tone-curve match | A generated LUT plus adjust values |
| Text and captions | OCR plus position, size and timing; nearest font from the bundled set | Text slots with animation timing |
| Framing | Aspect ratio, crop, letterbox, safe zones | Canvas settings |

The recipe is a plain JSON file (`.apexstyle`) with a timeline preview; each detected item shows its confidence and can be corrected before saving.

### Recreate with your own media

1. Pick a Style Recipe, then drop in your clips and a song (or keep a generated one).
2. Apex re-times the recipe to your song’s beats, so slot lengths follow your music, not the reference’s.
3. The agent fills each slot with the best moment from your clips, matching motion energy, shot type and faces to what the slot needs.
4. Speed curves, effects, transitions, text styles and the colour look are applied as normal, editable timeline items.
5. Missing shots can be generated with Kie from a prompt the agent writes for that slot.
6. A **Style match** score compares your result with the reference (cut rhythm, sync, effect density, colour) and lists what differs.

Recipes can be saved as templates, shared as files, and applied to an existing edit (“make my edit cut like this reel”).

## Creator features and MCP tools (short-form, Instagram-style)

Instagram’s Edits app pairs editing with inspiration sourcing, idea planning and analytics. Apex Cut should cover that creator loop on desktop. Each feature is also an MCP tool so an agent can run it.

| Feature | What it does | MCP tool | Priority |
| --- | --- | --- | --- |
| Reference board | Save links, reels and Style Recipes in one board per project, with notes | `reference.save`, `reference.list` | P0 |
| Link import + style decode | As above | `reference.import_url`, `reference.analyze`, `style.recipe_from_reference` | P0 |
| Apply style / template | Rebuild a recipe with the user’s media and music | `style.apply`, `template.apply` | P0 |
| Style match score | Compare an edit with its reference | `style.compare` | P1 |
| Idea notes | Sticky notes for hooks, shot lists and scripts, linked to the timeline | `ideas.add`, `ideas.to_shotlist` | P1 |
| Hook check | Scores the first 3 seconds (motion, text, face, sound) and suggests stronger openings | `hook.analyze`, `hook.variants` | P1 |
| Hook A/B variants | Export several openings of the same edit to test | `export.variants` | P1 |
| Reels safe-zone overlay | Shows where the app’s buttons and caption cover the frame | `canvas.safe_zones` | P0 |
| Green screen and cutout | Remove background, place subject over any clip | `fx.cutout`, `fx.chroma_key` | P0 |
| Animate a still | Turn a photo into motion (Kie image-to-video) | `generate.animate_image` | P1 |
| Restyle a clip | Prompt-based restyle of footage (Kie video-to-video) | `generate.restyle` | P1 |
| Voice tools | Enhance, isolate, change voice; voiceover with teleprompter | `audio.enhance`, `audio.voice_change`, `record.voiceover` | P1 |
| Captions and auto text | Styled word-by-word captions, translation | `caption.auto`, `caption.style` | P0 |
| Cover / thumbnail maker | Pick a frame, add title, export cover | `export.cover` | P1 |
| Multi-format export | One edit exported 9:16, 1:1, 4:5 and 16:9 with auto-reframe | `export.multi` | P1 |
| Post copy writer | Caption, hashtags and title drafts from the edit’s content | `social.write_caption` | P2 |
| Publish | Upload to Instagram (Graph API, Business or Creator accounts), YouTube (Data API) and TikTok (Content Posting API) with the user’s own sign-in | `social.publish`, `social.schedule` | P2 |
| Insights | Pull views, retention and reach for posts made from Apex and link them to the project | `social.insights` | P2 |
| Trend watch | Collect references by niche from links the user saves; no scraping of private data | `reference.trends` | P2 |
| Brand kit | Fonts, colours, logo, intro/outro reused across projects | `brand.apply` | P1 |

Publishing and insights use each platform’s official API and OAuth sign-in in the system browser; tokens go in the OS vault with the other BYOK keys.

## Interface mockup

The editor is one dark workspace in four zones: library on the left, program monitor in the centre, inspector on the right, and a full-width timeline below with the agent bar at its foot.

The approved screens are in the design artifact, Page 2 and Page 3. Plan: `SCREENS.md`.

| Zone | What lives there |
| --- | --- |
| Top bar | Project name, format and frame rate, workspace tabs (Edit, Color, Audio, Generate), Kie key status, Export |
| Tool rail | Media, Audio, Text, Effects, Transitions, Stickers, Filters, Templates, AI |
| Library panel | Imported media, stock, and generated assets; a Kie generate card for video, image, music, SFX and voice |
| Program monitor | Preview with safe guides, on-canvas transform and mask handles, timecode and transport |
| Inspector | Context panels for the selected clip: speed ramp curve, transform, mask, effect stack, keyframes; an Agent tab |
| Timeline toolbar | Split, ripple, ramp, beat sync, mask, freeze, reverse, snap, zoom |
| Timeline | Beat marker lane, FX, text, video and audio tracks, waveform, orange playhead |
| Agent bar | Plain-language commands; the agent shows its plan as steps, and Apply writes them as normal, undoable edits |

The layout reflows to a 9:16 canvas for Shorts or a 16:9 canvas for YouTube; panels collapse to the rail on small screens.

## Reference repos

FilmCraft is the engine to build on; the rest are references for features, UX or a single subsystem.

| Repo | Language | Use for Apex Cut | License |
| --- | --- | --- | --- |
| [storytold/filmcraft](https://github.com/storytold/filmcraft) | Rust (egui, wgpu, own codecs) | Engine base: codecs, compositor, keyframes, audio, captions, 650+ commands, MCP | MIT / Apache-2.0 |
| [gausian-AI/Gausian\_native\_editor](https://gitee.com/mirrors_trending/Gausian_native_editor) | Rust (egui, wgpu, GStreamer) | GPU preview with YUV shaders, proxies, ComfyUI-style AI import flow | MPL-2.0 core (README) |
| [exmachina100/witness-craft](https://github.com/exmachina100/witness-craft) (Lovable copy `witness-craft-a1524923`) | TypeScript | Design tokens, fonts, brand marks, Kie model catalogue, pricing and request contracts, ArtCraft video-editor port | Yours (+ ArtCraft MIT notices) |
| [OpenCut-app/OpenCut](https://github.com/OpenCut-app/OpenCut) | TypeScript, Rust core in rewrite | CapCut-style UX, editor API and MCP design | MIT |
| [walterlow/freecut](https://github.com/walterlow/freecut) | TypeScript (WebGPU, WebCodecs) | Masks, captions, keyframe editor, scene browser UX | MIT |
| [Augani/openreel-video](https://github.com/Augani/openreel-video) | TypeScript (WebGPU) | Effects and transitions UX | Open source |
| [omni-media/omniclip](https://github.com/omni-media/omniclip) | TypeScript (WebCodecs) | Timeline interactions | Open source |
| [MartinDelophy/ai-video-editor](https://github.com/MartinDelophy/ai-video-editor) | TypeScript (WebGPU, ONNX) | Agent and human editing the same timeline | Open source |
| [gl-transitions/gl-transitions](https://github.com/gl-transitions/gl-transitions) | GLSL | 120+ transitions to port to WGSL | Per-transition (mostly MIT) |
| [modelcontextprotocol/rust-sdk](https://github.com/modelcontextprotocol/rust-sdk) (`rmcp`) | Rust | MCP server and client | MIT / Apache-2.0 |
| `ff-decode` / `avio` crates | Rust over FFmpeg | Fallback media I/O and editing model reference | MIT / Apache-2.0 |
| `whisper-rs`, `symphonia`, `cpal`, `keyring` | Rust | Captions, audio decode, audio out, BYOK vault | Various permissive |
| Zed’s [GPUI](https://zed.dev/blog/gpui-own-repository) | Rust | Candidate UI framework for a Phase 3 front end | Apache-2.0 |

Licence note: check each upstream’s notices before vendoring; keep a `PROVENANCE.md` per vendored tree.

## Build plan

The build runs in six phases in [exmachina100/Apex-Cut](https://github.com/exmachina100/Apex-Cut); each phase ends with a working app and a short demo edit. This PRD is saved in the repo as `docs/PRD.md` and `docs/PLAN.md`, and every phase is checked against it.

### Phase 0 — Repo setup

- [ ] Commit `docs/PRD.md`, `docs/PLAN.md` and an `AGENTS.md` that tells coding agents to read them first.
- [ ] Copy Witness Craft into reference/witness-craft as the UI reference: design tokens, fonts (Archivo, IBM Plex Mono, Jockey One, Tiny5, Geist), brand marks, app icons, the Kie model catalogue and pricing, and the ArtCraft video-editor port.
- [ ] Cargo workspace with the crate layout above, CI for macOS, Windows, Linux.
- [ ] Import FilmCraft as the base workspace (first commit, with upstream notices); confirm it builds and exports an MP4.

### Phase 1 — Editor shell in the Witness look

- [ ] `apex-ui`: Witness tokens in Rust (paper, ink, night, brand #ff4a17, line colours), font loading, mono-label, panel, tab, slider, curve and button widgets.
- [ ] Window layout from the mockup: top bar, tool rail, library, program monitor, inspector, timeline, agent bar; dockable and collapsible.
- [ ] Import media, thumbnails, waveforms; play, scrub, split, trim, ripple, snap; save and reopen a project.
- [ ] Export H.264 MP4 with platform presets.

### Phase 2 — The anime-edit core

- [ ] Speed: constant, presets, velocity graph, ramp-to-beat, frame blend.
- [ ] Beat detection lane and auto cut to beat.
- [ ] Keyframes on every parameter with the graph editor.
- [ ] Transitions P0 set + anime originals; effects P0 set (glow, shake, flash, RGB split, speed lines, blur).
- [ ] Masks (shapes, feather, keyframed), chroma key, blend modes, adjustment layers.
- [ ] Text with animation presets; auto captions with local Whisper.

### Phase 3 — AI and MCP

- [ ] `apex-commands` covers every edit; `apex-mcp` server over stdio and HTTP; test from Claude Desktop and Claude Code.
- [ ] BYOK settings with the OS vault, key tests, spend caps.
- [ ] Kie generation for video, image, music, SFX, voice, landing on the timeline.
- [ ] In-app agent with plan → apply, skills, frame look-back.
- [ ] Decide on the GPUI front end with a one-week spike.

### Phase 3b — Reference and creator loop

- [ ] Link import from YouTube and Instagram Reels through the external downloader, with Reference mode as default and the rights notice.
- [ ] Style decode: shots, beat grid, cut-to-beat sync, speed curves, effect events, transitions, colour, text → `.apexstyle` recipe with confidence and corrections.
- [ ] Recreate: re-time to the user’s music, fill slots from their clips, apply effects, Style match score.
- [ ] Creator P0/P1 tools: reference board, safe-zone overlay, hook check, multi-format export, cover maker, brand kit; all exposed over MCP.

### Phase 4 — Parity pass

- [ ] Every P1 row in the feature tables: tracking, stabilisation, optical flow, AI cutout, colour wheels and scopes, audio cleanup, ducking, stems, templates, compound clips, proxies, ProRes and GIF export.
- [ ] Side-by-side check against CapCut and VN on 10 reference edits.

### Phase 5 — Beta

- [ ] Signed installers (macOS notarised, Windows MSIX, Linux AppImage), auto-update, crash reporting, onboarding with a sample AMV project.
- [ ] Performance gate: 60 s 1080p60 anime edit previews at 60 fps on a mid-range laptop GPU.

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
