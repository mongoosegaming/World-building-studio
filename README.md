# Worldbuilding Studio — standalone PWA

This folder contains a standalone Progressive Web App (PWA).

## Run locally
A service worker requires HTTP/HTTPS (it will not install from a `file://` URL).
You can preview `index.html` directly for basic UI testing, but PWA installation/offline caching requires hosting.

## Publish with GitHub Pages
1. Create a GitHub repository.
2. Upload the contents of this folder to the repository root (not the ZIP itself).
3. In repository Settings → Pages, select Deploy from a branch, choose `main` and `/ (root)`.
4. Wait for the Pages deployment and open the resulting HTTPS URL in Chrome on Android.
5. In Chrome, use ⋮ → Install app or Add to Home screen.

Any hosting provider that serves static files over HTTPS can host this app.

## Data and backups
- Entries, creator profiles, settings, favorites and embedded images are stored in IndexedDB on the current browser/device.
- Use Backup & Import → Download JSON backup regularly.
- Import supports merge and replace. Duplicate entry IDs are remapped during merge; conflicts are recorded.
- Local storage is not cloud synchronization. Two devices do not share edits automatically.
- This version does not include a hosted collaboration backend, user authentication, or real-time sync.

## Feature coverage
- Entry types: characters, species, locations, factions, lore, magic systems, materials, equipment, events, stories, chapters, scenes, quests, campaigns, ideas and references.
- Specialized editable fields, canon status, ownership, tags, creator attribution and edit history.
- Bidirectional entry relationships and universal search/filtering.
- Creator profiles with uploaded avatars and identifying colors.
- Companion image, visibility, position and reactions.
- Theme colors and preset palettes.
- Creation prompt workspace and randomized name generator with favorites.
- Reference images embedded in records.
- JSON backup, validation, merge and replace.

## Important limitations
This is a first standalone build. It is a local-first app, not a cloud service. Installability, offline caching and browser file-download behavior depend on the hosting/browser environment. The current build has not been tested on your Android device. Test image upload and backup/restore before putting important lore into it.
