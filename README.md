# Spotify Search for RYM

A Tampermonkey userscript that adds a "Copy Spotify URLs" button to [RateYourMusic](https://rateyourmusic.com) chart pages. It walks the chart, pulls the Spotify track ID already embedded in the page for each song, and for any song missing one, falls back to searching the Spotify API by title + artist. All resolved track URLs are collected and copied to your clipboard, with a small on-page progress panel showing current status and any songs it couldn't match.

## How it works

- Runs on `https://rateyourmusic.com/charts/*`
- For each chart entry (`.page_charts_section_charts_item`):
  1. Tries to read a Spotify track ID directly from the page's embedded `data-links` attribute.
  2. If none is found, sanitizes the song title/artist (letters and spaces only) and queries the Spotify Search API for a match.
- Shows a live progress bar (bottom-left) with the current song being processed and a list of songs that couldn't be matched.
- Adds a "Copy Spotify URLs" button (bottom-right) that copies the collected, de-duplicated list of Spotify track URLs to the clipboard.
- Uses `GM_setValue`/`GM_getValue` to cache the Spotify API access token until it expires, and a `MutationObserver` to re-add the button when RYM's client-side navigation changes the page.

## Files

- `main.js` — the entire userscript (Tampermonkey/Greasemonkey header + logic).

## Setup

1. Install the [Tampermonkey](https://www.tampermonkey.net/) browser extension.
2. Create a new userscript and paste in the contents of `main.js`.
3. Register a Spotify application in the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) to get a Client ID and Client Secret (Client Credentials flow — no user login required).
4. Replace the placeholder values near the top of the script:
   ```js
   const clientId = 'CLIENT ID';
   const clientSecret = 'YOUR SECRET KEY';
   ```
5. Save the script and visit any RYM chart page, e.g. `https://rateyourmusic.com/charts/top/album/2024/`.

## Usage

Once installed and configured, open a chart page on RYM. A progress panel appears and updates as the script scans the list. When it finishes, click "Copy Spotify URLs" to copy the found track links to your clipboard (e.g. to paste into a Spotify playlist importer).

## Limitations

- **Client Secret is hardcoded in the script.** Since this runs client-side in your browser via Tampermonkey, the credentials live in your local userscript only — but be careful not to share your configured copy of `main.js` with your keys filled in.
- The Spotify Client Credentials flow used here is rate-limited and does not support user-specific data (e.g. it can't create playlists directly).
- Fallback search sanitizes queries down to letters and spaces, so titles/artists with numbers or non-Latin characters may search poorly or fail to match.
- No error handling/UI for invalid or expired credentials beyond a console error.
- Tested against RYM's current chart page markup; if RYM changes its DOM structure or class names, the selectors in `extractTrackIDs` will need updating.
