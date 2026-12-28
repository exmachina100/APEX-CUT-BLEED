# Sharing

How a user shares a project or a video. Status: planned.

## Decision

- No login. The app works alone, with the user's own keys.
- Three ways to share. Each works without an Apex Cut server.
- Add an account only when we host something (see "When we need a login").

## Scenarios

| I want to | Way | Friend needs | Both online |
| --- | --- | --- | --- |
| Let a friend edit my project | Project pack | Apex Cut | No |
| Send a big project now | Direct send | Apex Cut | Yes |
| Show a cut and get notes | Video link | A browser | No |
| Give my style, not my clips | Template pack | Apex Cut | No |
| Work on it on my other computer | Pack in a synced folder | Apex Cut | No |
| Edit together at the same time | Not planned | - | - |

## 1. Project pack (native, first)

One file: `Name.apexpack`. The friend opens it and edits.

- Holds: project, used media, LUTs, templates, notes, app version, a list of files with checksums.
- Size choice: **Full** (original files), **Used parts** (only the parts on the timeline, with handles), **Light** (proxies only).
  The app shows the size of each before the user saves.
- Light packs link to the full files later, by checksum.
- The user sends it with any app, or saves it in Drive, Dropbox or OneDrive and shares that link.
- Never in a pack: API keys, full local paths, credit history. The app checks this before it saves.
- Ask before adding: AI prompts, face and voice references, other people's music.
- Fonts: list the names. Add the file only if its licence permits it.
- Return: the friend sends back a small pack with changes only (no media). The app shows it as a new version. It does not overwrite.

Safety when the app opens a pack from another person:

- Read data only. Never run code or commands from a pack.
- Block paths that leave the project folder. Limit the unpacked size and file count.
- An agent treats text in a pack as data, not as instructions.

## 2. Direct send (native, second)

Computer to computer. The sender clicks Send and gets a code. The friend pastes the code.

- Based on `iroh` and `iroh-blobs` (Rust). They connect the two computers, use a relay if they cannot, check the data, and resume.
- The connection is encrypted. No copy stays on a server.
- Both apps must stay open until it is done. The app says so.
- Anyone with the code can get the file. The code stops when the sender stops it, or after 24 hours.
- Check before build: relay limits and cost, licence, firewall behaviour. Offer a setting for the user's own relay.

## 3. Video link (external)

A link needs a file on a computer that is always on. We use the user's own storage, as with the Kie key.

- **My storage**: any S3-type storage (for example Cloudflare R2). Key in the OS keychain.
- The app uploads the MP4 and a small player page. It copies the link.
- Link life: 1 day, 3 days or 7 days. Signed links have a 7-day limit. "Remove" deletes the file.
- **Other**: upload to YouTube as unlisted needs Google sign-in in the browser. That is the user's YouTube account, not ours.
- Notes without a server: the player page makes a notes file or text with times. The user pastes it, and notes show as markers.
- Do not use the Kie upload service for sharing. It is only for AI inputs.

## When we need a login

| Feature | Login |
| --- | --- |
| Packs, direct send, link on own storage | No |
| Paid app | No. A licence key is enough |
| Links on our domain, we pay for storage | Yes |
| Live comments that arrive in the app | Yes, or a project secret |
| Teams, sync between computers, live editing | Yes |

If we add an account later, it stays optional. Editing never needs it.

## Commands

`share.pack.estimate`, `share.pack.save`, `share.pack.open`, `share.send.start`, `share.send.stop`, `share.receive`,
`share.link.create`, `share.link.remove`, `share.notes.import`. Sending and link creation ask the user first, also for agents.

## Build order

1. Pack: Full and Light, open, safety checks. (Phase 2b)
2. Used parts, template pack, changes-only return. (Phase 3b)
3. Direct send. (Phase 4)
4. Video link on own storage, notes import. (Phase 4)
