# Jarvis

Jarvis is Shiny's personal tracker for projects, research, to-dos and purchases. It is a home-screen web app (PWA) used mostly on an iPhone, with no accounts, no server and no AI. All data stays on the phone.

- **Live site:** https://shinyfirefly24.github.io/jarvis/
- **GitHub repo:** `shinyfirefly24/jarvis`. It's public, served by GitHub Pages from the repo root. Shiny uploads files by hand (Add file → Upload files → Commit changes).
- **Master folder on Shiny's PC:** `C:\Users\shiny\Downloads\Jarvis-Master`. This is the only current copy. The `Jarvis`, `Jarvis2` … `Jarvis28` folders in Downloads are old and not used.
- **Current version:** 1.12.1

## How Shiny wants updates delivered

1. Edit the files in the master folder in place. Don't send zips or downloads, and don't make new copies or new folders.
2. **Bump `VERSION` in both `index.html` and `sw.js`** on every update. Use the same string in both, and use semver: patch for fixes, minor for features. Phones only pick up an update when `sw.js` changes.
3. After each update, tell Shiny:
   - which folder changed, with a quick way to open it (Show in Folder, or the path)
   - **exactly which files to replace on GitHub**. Usually `index.html` + `sw.js`, plus `README.md` if it changed.
   - to tap **Settings → Force update** on the phone if the new version doesn't show.
4. Keep `README.md` up to date. It's the user guide, written for Shiny, not for developers.
5. Test changes at a phone size (390×844) before saying they're done.

## Files

| File | What it is |
|---|---|
| `index.html` | The entire app: HTML, CSS and vanilla JS in one file, with no build step and no libraries. Around 1,900 lines. |
| `sw.js` | Service worker. It caches the app for offline use and fetches a new version when one is online. Its `VERSION` must match `index.html`. |
| `manifest.json` | PWA manifest: name, icons, dark theme color `#0a0d12`, standalone, portrait. |
| `README.md` | User guide shown in the repo. |
| `icons/` | `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-1024.png`. The app icon is a DM Mono "J" with circuit lines and a medium glow. |
| `fonts/dm-mono-500.woff2` | Self-hosted DM Mono, used for the JARVIS wordmark, dates and numbers. |

## Must not change (or data is lost)

- **localStorage key `jarvis.v1`.** It holds the whole state object `S`.
- **IndexedDB database `jarvis-media`, version 1, object store `photos`.** It holds photo Blobs keyed by the media id. Photos are never stored in localStorage.
- **`HOME_ID = '__home'`.** This is the virtual Home project. Home to-dos have `projectId: '__home'`.
- **Backup file format:** `{app:'jarvis', version, exported, data: S, photos: {id: dataURL}}`, named `jarvis-backup-YYYY-MM-DD.json`. Restore must keep reading old backups.
- **Existing ids and field names** in `S`. To add a field, give it a default in `defaults()` and in the load/fix-up code (`fixOrphans`). Never rename or drop fields without a migration. Existing migrations, such as research Library media moving into notes and loose research items moving into an "Unsorted" category, must keep working.
- **Service worker strategy:** network-first for navigation with a 3.5-second timeout, installs with `cache:'reload'`, `skipWaiting`, and the Force update button. This was added because phones got stuck on v1.1.1. Don't switch to cache-first.

### State shape (`S`)

- `projects[]`: `{id, name, nicknames[], color, categoryId, archived, created, order, kind}`. `kind: 'research'` means it's a research topic. No kind means a normal project.
- `categories[]`: `{id, name, collapsed, kind}`. Research categories have `kind: 'research'`.
- `items[]`: tasks, purchases and reminders. `{id, type: 'task'|'purchase'|'reminder', title, projectId, due, time, flag, done, doneAt, notes, price, store, link, status: 'needed'|'ordered'|'arrived', orderedAt, created, order}`. `projectId` null means Unsorted.
- `notes[]`: research note blocks. `{id, projectId (topic) | null, categoryId (when there's no topic), title, text, order, created}`. `draft` is temporary and is never saved long-term.
- `media[]`: photos and links. `{id, type: 'photo'|'link', projectId, noteId?, itemId?, url, name, note, caption, order, lorder?, created}`. A photo's Blob lives in IndexedDB under its `id`. `lorder` is the order in the Library view only. `save()` keeps `media.projectId` in sync with its note or item.
- `settings`: `theme, title (sir/ma'am), remCal ('phone'|'google'), remLead, remAuto, lastBackup, dirty, firstUse`.

## What the app does

- **Tabs:** Home, Projects, the robot button (center), To Buy, Research. An **inbox icon** in the top header (left of download and settings) opens Unsorted and has a red count badge.
- **Home:** greeting "Good morning/afternoon/evening, sir" (or "ma'am", chosen in Settings), with **no period**. Below it is a quick checklist of Home to-dos. Home has **no add bar**. Tap a to-do to edit it, tap the bell to set a date or reminder, and use Show finished with per-item delete.
- **Projects:** collapsible categories, long-press drag to reorder, a ··· menu per category, and a pinned sticky title row with **+ Project** and **+ Category**. Inside a project the tabs are **Tasks / Purchases / Done / Library**. Done items can be deleted one by one. There is no "clear all".
- **To Buy:** all purchases, with Ordered and Arrived states. Price is optional.
- **Research** works like folders:
  - **Categories** are the top level. There's no Unsorted in Research.
  - The **+** on a category header adds a **topic** (a subfolder). There is no top "+ Topic" button and no topic count on the header.
  - Notes can be in a topic or loose in a category. Loose notes appear as rows under the category's topics, plus a "+ Note" link.
  - A topic page has **Notes | Library**. Notes are draggable blocks, each with an optional title, text (typed URLs become links), and its own photos and links. Photos and links can be added from the New note sheet itself.
  - The note sheet has a **Topic** picker for moving notes.
- **Library** (projects and research topics): every photo and link. Photos come from the camera or library and are shrunk to 1600 px JPEG at quality 0.82. Links keep the exact URL, with an optional name and note. Attached items show a source chip or badge, and **Go to note / Go to task** jumps back to where they came from.
- **Tasks and purchases can have their own photos and links**, added from the edit sheet.
- **Robot button:** no auto-sort. It opens a sheet with the text (from keyboard dictation), Type (Task/Purchase/Reminder), Save to, date and time, price and store for purchases, flag, and an optional calendar reminder. The defaults depend on the current page. In Research it makes a note, with a Save to topic/category picker. What's said is saved word for word as the title. Each capture makes **one** item.
- **Quick add bars** (top of project and To Buy pages) save straight away with no review step. They still use the keyword parser (project names and nicknames, prices, dates, times, urgent). Tapping an item afterwards opens the full edit sheet.
- **Reminders:** Settings → Reminders (phone calendar .ics download or a Google Calendar link), how early to alert, and the auto "Remind me" default.
- **Export:** PDF or PNG drawn on a canvas by a custom minimal PDF writer. It can be to-dos, purchases, or both, for a project or a category. "Both" includes links and research notes.
- **Backup/Restore:** one JSON file that includes the photos. On iPhone it opens the Share sheet.

## Design choices (keep these)

- Minimal, modern, dark by default (`#0a0d12`), with an accent glow. Light mode is also supported.
- A vintage tin-toy robot ("A") in an orange halftone circle as the center capture button.
- **Long-press (420 ms) to drag and reorder everywhere.** There is **no swiping** anywhere.
- **No "Saved" or "Added" popups.** The only toast is **Deleted, with Undo**. Finishing an item has no undo.
- Voice comes from the **iPhone keyboard's dictation key**. Browser speech recognition is an optional "Listen" button that hides itself if it doesn't work.
- Each capture makes exactly one item, never several.
- Capitalized labels such as "To Buy". Generic example text, nothing personal.
- Mobile-first, sized for a 390 px wide iPhone, with safe-area padding.

## Unfinished or known issues

- **Adding .ics reminders from the iPhone home-screen app often fails.** That's an iOS limitation. Alternatives offered but not built: an Apple Reminders Shortcut, or using Google Calendar.
- **Quick add bars still auto-sort** while the robot no longer does. It was offered to make them match. Not decided.
- PDF export shows research photos only as a count ("N photos (in the app)"), and loose research notes (no topic) aren't in the export.
- No sync between devices. Moving data means Backup and Restore.

## Testing notes

- Serve the folder locally (e.g. `python -m http.server`) and open it at 390×844 with touch emulation.
- Check long-press drag, the robot sheet on each tab, the research folders, Library Go to note/task, and Backup/Restore with photos.
- Check the browser console for errors before calling a change done.
