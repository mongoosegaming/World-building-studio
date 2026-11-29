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

## Cloud collaboration (beta)

This build adds a Collaboration page connected to the configured Supabase project.

- Create an account or sign in with email/password.
- Create a shared workspace. The database trigger adds its creator as owner.
- Upload local records to the selected workspace (owner/editor only).
- Load shared records onto the current device. This replaces the local entry list, so export a backup first.
- Post workspace comments or suggestions. Discussion is stored separately from canon records.
- Owners/editors can update suggestion status; RLS and database policies enforce access server-side.

Important current limitations:
- Email invitations and secure invitation acceptance are not implemented in this beta. Do not manually insert membership rows or expose a Supabase service-role/secret key in this static app.
- Synchronization is manual (Upload / Load / Refresh), not automatic realtime synchronization.
- The member roster currently shows user IDs and roles, not email addresses.
- Record image data is stored inside JSON records and can make uploads large.
- Existing local data remains local until you explicitly upload it. Export a backup before loading shared data onto a device.

The Supabase project URL and publishable key are configured in `index.html`. A publishable key is intended for public clients; database security depends on the RLS policies installed by the setup SQL. Never put a secret/service-role key in this app.

## Image crop and companion appearance update

Creator profile pictures and the custom companion now open a crop editor with zoom and horizontal/vertical positioning controls. PNG transparency is preserved. Companion Studio includes a border visibility toggle, border color picker, and transparent/panel background choice. Existing saved images remain unchanged until reselected and saved.


## Visual relationship tools (updated build)

- **Connections** now includes a draggable relationship web for all entry types (except reference-only image records). Add labeled links between entries; select a node to open its record.
- **Family Tree** is a separate genealogy view for Character entries. Add Parent → Child and Partner / Spouse links. Add each parent separately for two-parent families.
- Relationship links, family links, and web node positions are included in JSON backups. Merging a backup remaps duplicate entry IDs in imported family links.
- The family tree is a visual organizer, not a full genealogy validation system. Avoid creating circular parent-child links.

## Visual connections and companion animation update (v8)
- Companion Studio now has a prominent Chibi Animation Studio entry point.
- Relationship Web supports preset or custom relationship labels, per-connection line colors, and editable existing links.
- Family Tree supports touch/mouse dragging with saved node positions, reset layout, and per-family-link colors.
- Service worker cache version updated to v8 so deployed clients replace older cached files.
