# MoodyMe

MoodyMe is a mood-based music discovery app that turns a selected feeling into a mixed-genre playlist.

**Live demo:** https://moodyme-pink.vercel.app

## Features

- Choose from six mood-based playlists
- Filter tracks by genre
- Optional fresh-drops feed with 30-day release expiry
- Open song searches directly in YouTube Music
- Responsive layout with light and dark themes
- Remember the selected mood in browser `localStorage`

## Tech stack

- Semantic HTML
- CSS with responsive layouts and theme variables
- Vanilla JavaScript
- YouTube Music search links

The entire app is contained in `index.html`; no framework, package install, API key, or build step is required.

## Run locally

Open `index.html` in a browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy

Upload `index.html` to any static host. On Vercel, use the repository root with no build command and the root directory as the output.

## Data and external services

Only the selected mood is stored locally. Play buttons open YouTube Music searches in a new tab; playback and music availability are handled by YouTube Music. The static demo uses its built-in playlist library; the optional fresh-drops feed requires a compatible releases data source and is not connected in this deployment.
