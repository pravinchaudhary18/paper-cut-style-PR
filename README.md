# paper cut style PR

A production skill specification ([`paper-cut-style-PR.md`](./paper-cut-style-PR.md)) for creating high-impact vertical (**9:16**) Hindi/Hinglish storytelling Shorts and Reels in a tactile **2D Warm Cinematic Paper-Cutout Diorama** style.

## What's Inside

- **Main Skill File:** [`paper-cut-style-PR.md`](./paper-cut-style-PR.md)
- **Measured Reference Targets:** Resolution, frame rate, loudness (`-14.0 LUFS`), voice pitch/EQ profiles, BGM ducking (`16–18.5 dB`), stereo width, and caption color specs.
- **Lifelike Articulated Character Rigs:** Layered pivoted paper cutouts with breathing loops, randomized blinks, gaze tracking, lip-sync visemes, walk/run cycles, and dynamic contact shadows across distinct cartoon worlds.
- **Multi-Voice Audio Pipeline:** Role-tagged Hindi/Hinglish dialogue (`NARRATOR`, `HERO`, `FRIEND`, `CHILD`, `ELDER`, `FEMALE`, `VILLAIN`, `COMEDIC`, `CROWD`) via **ElevenLabs API** (`eleven_multilingual_v2` `/with-timestamps`), with `edge-tts` noted as an offline dry-run preview fallback.
- **Dhamakedar Audio & Camera Craft:** Pre-twist BGM dip, cinematic risers/impacts, restrained tactile SFX, 6-layer 2.5D parallax, reveal dolly-in, controlled impact shake, and story-native physical wipe transitions.
- **Torn-Paper Karaoke Captions:** Warm cream torn strip (`#F8F2E8`), ink charcoal text (`#1D1A16`), active spoken word highlight in crimson/vermilion red (`#C3312E` / `#D73620`), synced word-by-word at `y = 82–85%`.

## Locked Defaults

| Setting | Default |
|---|---|
| Visual Preset | **Preset A — Warm Cinematic Diorama** (no white sticker border, soft contact shadows, 30 fps) |
| Format | `1080×1920` (or `720×1280`), 30 fps, H.264 High `yuv420p` |
| Language | Hindi / Hinglish (Devanagari for TTS, UPPERCASE Hinglish for captions) |
| Voice Engine | ElevenLabs API via `ELEVENLABS_API_KEY` env var |
| Loudness Master | `-14.0 LUFS`, True Peak `≤ -1.0 dBFS`, LRA `3.5–5.5 LU` |

## Quick Start

1. Load or attach [`paper-cut-style-PR.md`](./paper-cut-style-PR.md) in your AI workflow.
2. Export your API key in the environment (**never** hardcode keys in scripts or git):
   ```bash
   export ELEVENLABS_API_KEY="your_api_key_here"
   ```
3. Provide your story details using the template:
   ```text
   Cartoon / World: <show name or original characters>
   Script (Hindi/Hinglish, optional [ROLE] tags): <paste script>
   Voice Setup: ElevenLabs API (optional voice_id overrides per character)
   Ending Style: Standalone emotional punchline | Part-2 cliffhanger CTA
   BGM Track: <path to copyright-safe slowed emotional track>
   Preset: Preset A (Locked Default — Warm Diorama, no white border, 30 fps)
   ```

## Security & Assets Note

- Never commit API keys, tokens, or `voice_cast.json` files containing secrets.
- Use only copyright-safe or licensed background music tracks supplied by the creator.
