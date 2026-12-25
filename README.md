# Diary

A single-file, offline, encrypted diary that runs entirely in your browser.

Open [`diary.html`](diary.html) in Chrome, Edge, Firefox, or Safari — no install, no build step, no server.

## Features

- **Encrypted vault** — entries are locked with a passcode you choose. The passcode is stretched with PBKDF2-SHA256 (250,000 iterations) and encrypts the diary with AES-256-GCM using the browser's Web Crypto API. Only encrypted data is stored, and the passcode itself is never saved.
- **Works offline** — one HTML file with zero dependencies. A Content Security Policy blocks all network connections, external scripts, fonts, and images.
- **Locked by default** — the diary opens locked every time and auto-locks after inactivity (1, 5, 15, or 30 minutes).
- **Autosaving drafts** — what you type is encrypted and saved as a draft shortly after you pause, and restored if you close the page before pressing Save.
- **Entries** — browse all saved entries, search by text or date, pick any date, and delete with confirmation.
- **Export** — save one entry or the whole diary as plain text (`.txt`) or a Word document (`.doc`).
- **Encrypted backups** — export all entries as a passcode-locked `.json` backup and import it on any device.
- **Writing comfort** — Paper, Sepia, and Night themes; adjustable text size and line spacing; focus mode; word count; no spellcheck underlines, autocorrect, or autocomplete in the editor.
- **Keyboard sounds** — six synthesized sounds (Soft laptop, Mechanical blue, Mechanical brown, Typewriter, Wooden thock, Bubble pop) with three volume levels. They are generated live with the Web Audio API, so there are no audio files or downloads.

## Getting started

1. Download or clone this repository.
2. Open `diary.html` in a modern browser (double-click it, or use `run_diary.bat` on Windows).
3. Create a passcode when prompted. **Remember it** — there is no account and no recovery key. If you forget the passcode, your entries cannot be decrypted, so keep an encrypted backup somewhere safe.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+S` (or `Cmd+S`) | Save the current entry |
| `Ctrl+E` (or `Cmd+E`) | Open the export dialog |
| `Esc` | Close a dialog, the menu, focus mode, or the About view |

## How your data is stored

Entries live in this browser's `localStorage` on your device as one encrypted blob (`diary_vault_v2`). UI preferences (theme, text size, auto-lock time, keyboard sound and volume) are stored unencrypted in `diary_prefs_v2`.

- Nothing is uploaded or synced.
- Clearing your browser data removes the diary, so export a backup if it matters to you.
- Storage is limited to roughly 5 MB of text, which is plenty for diary entries.
- Opening the file in a different browser, device, or browser profile starts an empty diary — use the encrypted backup export/import to move entries.

## Legacy entries

If an older version of this diary left plaintext entries in the browser under `diary_YYYY-MM-DD`, first-time setup encrypts them into the vault and removes the plaintext copies.

## Browser support

Requires the Web Crypto API and works best in a recent version of Chrome, Edge, Firefox, or Safari.
