# AvatarVerse

A client-side avatar creator featuring six original renderers: Studio, Clay, Ink, Chibi, Comic and Pixel. Customize faces, skin tones, hairstyles, expressions, eye colors, outfits and accessories with live previews.

## Run locally

Serve the repository with any static HTTP server. For example:

```sh
python3 -m http.server 8000
```

Visit http://localhost:8000. No dependencies, API keys or database are needed.

## Features

- 91 discrete visual variations, plus palettes and custom colors.
- Portrait zoom, backgrounds and randomized characters.
- Undo/redo and per-section reset.
- A local collection, stored only in the browser.
- PNG export at 512, 1024 and 2048 pixels, optional transparent background.
- JSON export/import through **My avatars**.
- Responsive interface and Apple home-screen icon.

The renderers are original, layered Canvas artwork (Clay is shaded 2D rather than a 3D model). The project is a static site suitable for Vercel's Other framework preset without a build step.
