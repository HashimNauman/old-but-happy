# Spotify Playlist Creation

Yes, Old.But.Happy can create a real Spotify playlist from the generated tape, but not with a secret token inside GitHub Pages.

## Safe Architecture

Use Spotify Authorization Code with PKCE.

That means:

- each visitor logs in with their own Spotify account
- they grant permission to create a playlist
- the playlist is created in their Spotify account
- no OpenAI, Anthropic, or AI tokens are used
- no Spotify client secret is exposed

## What You Need

1. Create a Spotify Developer app.
2. Add your GitHub Pages URL as a redirect URI.
3. Put the public Spotify Client ID in the frontend.
4. Request scopes:

```text
playlist-modify-public playlist-modify-private
```

5. After the user logs in, search Spotify for each tape track, collect track URIs, create a playlist, and add the tracks.

## Important Caveat

This is not wired into the current public demo because it needs your real Spotify Client ID and final GitHub Pages redirect URL.

The current demo is deliberately zero-token and zero-secret. It provides Spotify search links instead, which work without login.
