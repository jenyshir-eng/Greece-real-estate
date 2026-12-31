# Viral Shorts research and Reels scripts

## Request
Find viral videos about real estate in Greece, explain why they took off, write new scripts in the user's style.

## Changes
- `docs/instagram/swipe-2026-12-31.md`: outliers and excluded, probably paid videos.
- `docs/instagram/voice.md`: voice profile from jenyshir.com.
- `docs/instagram/scripts-2026-12-31.md`: five scripts.

## Decisions
- YouTube Shorts used as the source: the cloud session has no Chrome tools, Instagram was not read.
- Videos under 2 likes per 1000 views were treated as probably paid and excluded.

## Limitations
- No transcripts: conclusions rest on titles, descriptions and 3-4 frames per video.
- `beats.py` and `hookscore.py` do not support Cyrillic; timing was computed from word count.
- Project figures in scripts 2 and 5 come from the site and need the owner's check.

## Next action
Repeat on Instagram in a local session with Chrome; refine the voice from three real reels.
