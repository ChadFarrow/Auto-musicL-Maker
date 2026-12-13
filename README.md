Auto musicL Maker

A comprehensive tool for generating musicL playlist XML files from Podcasting 2.0 music feeds, featuring both a web interface and automated playlist generation scripts.

## 📋 Templates & Examples

### Blank Template
Use `docs/blank-playlist-template.xml` as a starting point for manual playlist creation. The template includes:
- Numbered placeholders for easy reference (e.g., `[1-AUTHOR_NAME]`, `[2-PLAYLIST_NAME]`)
- Step-by-step instructions in XML comments
- Complete XML structure with all required fields
- Direct link to example playlist for reference

### Example Playlist
See `docs/doerfelverse-playlist-example.xml` for a complete example of a generated musicL playlist with 126 tracks from the Into The Doerfel-Verse podcast. This example demonstrates the proper XML structure, source feed attribution, and musicL formatting.

## 🛠️ Web Interface

Live: https://auto-music-l-maker.vercel.app/playlist/maker

### Getting Started
- npm install
- npm run dev
- Open http://127.0.0.1:3007/playlist/maker

### How to Use
1. Paste an XML feed URL into the box
2. Click Load or press Enter
3. Fill in all playlist details:
   - Author, Title, Description
   - Website URL (link)
   - Language Code (defaults to 'en')
   - Playlist Date and Last Build Date (use "Now" buttons)
   - Image URL (optional)
   - Playlist feed URL: where you will host the playlist. Its `podcast:guid` is the UUIDv5 of this URL, so it is the same on every build. If the playlist already has a guid, paste it in the GUID field instead.
   - Publisher feedGuid / feedUrl (optional): your `medium="publisher"` feed, written as a `<podcast:publisher>` back-link
4. Click Generate XML
5. The generated XML appears in the Output section
6. Click Download XML to save the playlist

## 🔧 Automated Playlist Generation

### Available Scripts
- `node scripts/create-playlist-template.js` - Template for creating new playlist generation scripts
- `node scripts/create-doerfelverse-playlist.js` - Example script for generating Into The Doerfel-Verse playlist

### Features
- **Complete Field Control**: Input fields for all playlist metadata (author, title, description, website URL, language, dates, image, GUID)
- **Automatic Extraction**: Takes the songs a show plays: `podcast:remoteItem` elements inside `podcast:valueTimeSplit` whose `medium` is absent or `music`
- **Stable identity**: The playlist's `podcast:guid` is its own (UUIDv5 of its feed URL), never the source show's, and never a new one per build
- **One writer**: The web maker and the scripts share `docs/playlist-core.js`; `npm test` covers it
- **Source Attribution**: Includes `<podcast:txt purpose="source-feed">` tags for proper attribution
- **Standards Compliant**: Follows Podcasting 2.0 musicL specifications
- **Valid XML**: Every value is escaped; characters XML forbids are dropped
- **Consistent Structure**: Same XML structure across web interface, templates, and scripts

## 🔍 How It Works

Auto-musicL-Maker creates musicL playlists by extracting music tracks from Podcasting 2.0 RSS feeds:

1. **Feed Loading**: Fetches the source RSS feed (via web interface or Node.js script)
2. **Track Extraction**: Automatically finds all `<podcast:remoteItem>` elements in the feed
   - These elements represent music tracks embedded in podcast episodes
   - Each `<podcast:remoteItem>` contains `feedGuid` and `itemGuid` attributes
3. **Playlist Generation**: Creates a new musicL RSS feed with:
   - User-provided metadata (author, title, description, website, language, dates, image)
   - Source feed attribution via `<podcast:txt purpose="source-feed">` tag
   - All extracted `<podcast:remoteItem>` entries as the playlist tracks
   - Unique UUID for the playlist GUID
   - `podcast:medium` set to `musicL` to identify it as a music playlist
4. **Output**: Generates clean RSS 2.0 XML without XML declaration, ready for hosting

The tool doesn't download or host the actual audio files - it creates a playlist feed that references the original tracks using their GUIDs, allowing musicL-compatible apps to stream the tracks from their original sources.

## 📝 Technical Notes
- The app preserves the original channel `<link>` from the source feed (or uses user-provided website URL)
- The generator sets `podcast:medium` to `musicL` and extracts all `<podcast:remoteItem>` entries found in the source feed
- A local dev proxy exists at `/api/proxy` to avoid CORS; production uses a Vercel serverless function at `api/proxy.js`
- Vercel builds only `main` (`vercel.json` `git.deploymentEnabled`, since 2026-12-13): a PR gets no preview, and `.github/workflows/test.yml` runs `npm test` on it. For one branch's preview, add `"<branch>": true` on that branch only. Undo: delete the `git` block.
- All playlists follow the same XML structure for consistency