# Old.But.Happy

Old.But.Happy is a public, tokenless static demo: three dials in, one five-track Side A out.

It uses a 291-track local crate covering grunge, metal, alt-rock, hard rock, prog, industrial, and guitar-hero music from the 80s, 90s, and 2000s.

## No AI Tokens

This public demo does not call Claude, OpenAI, Anthropic, or any paid model API. There are no secrets, API keys, or backend calls in this version.

The playlist is generated locally in the browser by scoring tracks against:

- time of day
- mood
- vibe
- energy
- genre
- artist variety
- a little tape-deck randomness

## Publish on GitHub Pages

1. Create a public GitHub repo, for example `old-but-happy`.
2. Upload `index.html` and this `README.md`.
3. Go to `Settings -> Pages`.
4. Choose `Deploy from a branch`.
5. Select `main` and `/root`.
6. Your app will be public at something like:

```text
https://YOUR_USERNAME.github.io/old-but-happy/
```

## Spotify Playlist Creation

The app currently gives each track a Spotify search link and can copy all Spotify links from the generated tape.

Creating a real Spotify playlist is possible, but it requires Spotify login through the Spotify Web API. See `SPOTIFY_PLAYLISTS.md` for the safe version.
