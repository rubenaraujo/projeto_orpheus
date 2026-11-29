# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Amateur guitarists, starting with the author, learning songs from YouTube lessons at home. They sit with a guitar, on a laptop or phone, and need to repeat one hard passage many times without fighting the player.

## Product Purpose
Orpheus turns a YouTube lesson into a practice session: split the video into sections, loop the part you are stuck on, slow it down and mark what is mastered. Success is playing a section cleanly, not browsing videos.

## Positioning
A practice tool built around sections and loops (author chapters, description timestamps or audio analysis), with progress per section saved locally and synced to the user's own server.

## Constraints
- Plain scripts and CSS, no build step; EN/PT interface (default EN); installable PWA.
- Data lives in `localStorage`, synced to `data.json` when the server runs.
- Public deployment at `rbn-orpheus.duckdns.org` with no authentication.
- Accessibility: text contrast at least 4.5:1, status never conveyed by colour alone, touch targets at least 40 px on coarse pointers.
