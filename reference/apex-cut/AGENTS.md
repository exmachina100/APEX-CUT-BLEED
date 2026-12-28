# Apex Cut — rules for agents

Apex Cut is a native desktop video editor written in Rust, for anime edits and effect-heavy general edits,
with an MCP-native AI agent and Kie generation (BYOK).

## Read first, every task

1. `docs/apex/PRD.md` — what we are building and why. `docs/apex/PLAN.md` — phases and checklists.
   Work on the current phase; tick items in PLAN.md in the same change that lands them.
2. The approved UI: the Apex Cut design artifact, Page 2 (screens) and Page 3 (brand); plan in `docs/apex/SCREENS.md`,
   brand in `docs/apex/brand/`. Build that UI exactly, not a variation.
3. `reference/witness-craft/` — the UI source of truth (tokens, fonts, brand, layout patterns, Kie catalogue).
   It is TypeScript reference only: port it to Rust, never build or ship it. Its own AGENTS.md is about
   Lovable and does not apply here.

## Not another Premiere

FilmCraft copies a workstation editor. Apex Cut does not. The references are CapCut, VN, OpenCut and Instagram Edits for how
it works, and Witness Craft with the approved mock (Page 2) for how it looks.

- Keep the engine and all of its commands: the agent, the CLI and MCP use them.
- What the user sees of the engine is in `crates/ui-egui/src/own.rs`: menus, keys, panels, settings. A new command shows
  only when it has a row there, in our own short words. Do not say bin, nest, source monitor, workspace or razor.
- One editor screen. No workspaces, no floating panels, no two-picture trim view.
- `FilmcraftApp::workbench()` is the engine's old interface. Only tests use it.

## Mock first

Before you build a new feature with a UI, add it to the mock in the same look and get P's approval. Then build it to match.
Keep one look: Witness neutrals, one accent, thin line icons, hairlines, mono labels. A theme changes the accent only.

## What this repository is

- A fork of FilmCraft (storytold/filmcraft@c4e987c1, MIT OR Apache-2.0). FilmCraft's crates (`crates/*`),
  apps (`apps/*`) and `xtask/` are the engine and current front end. Keep `LICENSE-*`, `NOTICE` and
  `ATTRIBUTION.md`; record provenance for every new asset in `ATTRIBUTION.md`.
- Upstream's own agent rules, README and CI live in `docs/filmcraft-upstream/`. Their engineering rules below
  still apply; their process rules (craft-contrib RFCs, claims, craft-libs placement, i18n repo) do not.

## Engineering rules (kept from upstream)

- Rust only: no JavaScript, TypeScript, Tauri, Electron or webview in the app.
- Layering: nothing below the UI layer depends on egui, eframe, winit, rfd or cpal (`docs/architecture.md` §1,
  `cargo xtask layers`).
- Panels change engine state only through registered commands, so the CLI, automation interface and MCP agent
  can do everything a panel does.
- Colours, sizes and fonts come from theme tokens. The Witness theme is a theme, not hard-coded colours.
- Never present placeholder behaviour as working; say so in the UI and in automation results.
- Secrets (Kie, LLM keys) live only in the OS keychain or env vars; never in code, projects, logs, fixtures or
  MCP resources.
- Do not copy code, assets or wording from proprietary editors. Name features in our own words in the UI.
- Fix lints rather than silencing them; non-test code does not panic.

## UI text: ASD-STE100 (Simplified Technical English)

All user-facing text (labels, tooltips, messages, errors, onboarding, agent replies, docs for users) follows
ASD-STE100. Keep it to the minimum.

- Show only the necessary text. Labels: 1–3 words. No decorative copy.
- Instructions: imperative, active voice, one action per sentence, max 20 words a sentence.
- Descriptions: max 25 words a sentence. Use one word for one meaning; use the same term everywhere.
- Use STE approved words where possible (for example "do", "start", "stop", "make", "show"). No idioms, no slang.
- Give more instructions only when needed: put them in a tooltip, a help panel or an "i" button, not on the main surface.
- Errors: say what is wrong, then what to do. Example: "Kie key is not valid. Enter a new key in Settings."

## Checks

`cargo fmt --check`; `cargo clippy -p <crate> --all-targets -- -D warnings`; `cargo test -p <crate>`;
`cargo xtask layers` for dependency changes; `cargo xtask assets` for asset changes. Say what ran and what did not.
Do not use Rust 1.97.0: it makes wrong code (rust-lang/rust#159035), and `nest_editing_tests` fails with it. Use 1.97.1 or later.
Run the app with `cargo run -p filmcraft -- --control 9886` (renamed to `apex-cut` in Phase 1).
