# AvatarVerse

A client-side avatar creator featuring seven original renderers: Studio, Clay, Ink, Line art, Chibi, Comic and Pixel. Customize faces, skin tones, hairstyles, expressions, clothing, poses and accessories with live previews.

## Run locally

Serve the repository with any static HTTP server. For example:

```sh
python3 -m http.server 8000
```

Visit http://localhost:8000. No dependencies, API keys or database are needed.

## Features

- 140 discrete visual variations, plus palettes and custom colors.
- Full-body and portrait framing.
- Eight articulated body poses; selectable tops, bottoms and footwear.
- Fourteen Marvel and DC fan-art costume sets with independently selectable body suits and headgear.
- Portrait zoom, backgrounds and randomized characters.
- Undo/redo and per-section reset.
- A local collection, stored only in the browser.
- PNG export at 512, 1024 and 2048 pixels, optional transparent background.
- JSON export/import through **My avatars**.
- Responsive interface and Apple home-screen icon.

The renderers are original, layered Canvas artwork (Clay is shaded 2D rather than a 3D model). Line art uses primarily monochrome outlines, with a separately customizable background. The project is a static site suitable for Vercel's Other framework preset without a build step.
