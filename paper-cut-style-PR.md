---
name: paper-cut-style-PR
description: Produce high-impact ("dhamakedar") vertical (9:16) Hindi/Hinglish storytelling Shorts/Reels in the tactile 2D Warm Cinematic Paper-Cutout Diorama style (Preset A default: no white sticker border, smooth 30 fps). Supports lifelike articulated multi-cartoon character rigs (breathing, blinks, gaze tracking, lip-sync, secondary motion), multi-voice character dialogue via ElevenLabs API (with word-level karaoke timestamps), slowed-reverb BGM ducking, cinematic risers/impacts, signature physical transitions, and torn-paper karaoke captions. Use whenever the user provides a script and asks to create a paper-cutout storytelling reel matching this exact style.
---

# paper cut style PR — Production Skill (v2: Multi-Cartoon, Multi-Voice, Dhamakedar)

This skill reproduces the exact audio engineering, pacing, tactile 2D handmade paper-cutout animation, transition language, and torn-paper caption style measured across three reference vertical storytelling videos — upgraded with **lifelike articulated rigs across different cartoon universes**, **multi-voice character dialogue via ElevenLabs API**, and **high-impact ("dhamakedar") cinematic polish**.

Reference benchmarks:
- **Ref V1** (`58.77s`, `720×1280`, 30 fps) — *Warm Indian street diorama, Motu Patlu / Samosawala*
- **Ref V2** (`62.37s`, `720×1280`, 30 fps) — *Dramatic lighting game-world diorama, Subway Surfers / Policewala*
- **Ref V3** (`81.38s`, `716×1274`, 30 fps) — *Sticker-bordered Japanese paper-cut diorama, Ninja Hattori / Kenichi*

### Locked User Defaults
- **Visual Preset**: **Preset A — Warm Cinematic Diorama (V1/V2 style)** — **no white sticker border**, soft directional contact shadows, dramatic lighting cones, smooth **30 fps** animation. *(Preset B sticker-border style is kept optional only if explicitly requested.)*
- **Language**: **Hindi / Hinglish** (Devanagari/Romanized Hindi dialogue + UPPERCASE Hinglish torn-paper captions).
- **Primary Voice Engine**: **ElevenLabs API** (multi-voice narrator + distinct character voices, `/with-timestamps` word alignment). *(Local `edge-tts` is documented only as an offline dry-run preview fallback.)*
- **Tone & Energy**: **Dhamakedar + Emotional** — lively, expressive, alive cartoon acting + tight cinematic contrast (quiet dip → riser/impact → emotional swell).

When the user supplies **only a new script**, keep **all audio, motion, rig-quality, transition, and caption parameters below locked** and customize the cartoon universe, cast rigs, voices, props, color script, and SFX to fit the story.

---

## 1. Forensic Benchmark Table (Measured Targets)

| Parameter | Ref V1 (Samosawala) | Ref V2 (Policewala) | Ref V3 (Hattori) | Skill Target |
|---|---|---|---|---|
| **Resolution / FPS** | `720×1280`, 30 fps | `720×1280`, 30 fps | `716×1274`, 30 fps | **`1080×1920`** (or `720×1280`), **30 fps** |
| **Video Codec** | H.264 High, `yuv420p`, `1659 kbps` | H.264 High, `yuv420p`, `837 kbps` | H.264 High, `yuv420p`, `760 kbps` | H.264 High, `yuv420p`, CRF 18–20 |
| **Audio Codec** | HE-AAC 44.1 kHz stereo, 63 kbps | HE-AAC 44.1 kHz stereo, 64 kbps | HE-AAC 44.1 kHz stereo, 60 kbps | AAC-LC 44.1 kHz stereo, **192 kbps** |
| **Integrated Loudness** | **`-14.0 LUFS`** | **`-14.1 LUFS`** | **`-14.1 LUFS`** | **`-14.0 LUFS` ± 0.3** |
| **Loudness Range (LRA)** | `4.9 LU` | `2.4 LU` | `5.0 LU` | **`3.5–5.5 LU`** (extra contrast for dhamaka) |
| **True Peak** | `-0.7 dBFS` | `-2.2 dBFS` | `-0.8 dBFS` | **`-1.0 dBFS`** (max ceiling) |
| **Narrator Pitch (F0)** | med `142.3 Hz` (p10 `104`, p90 `222`) | med `140.9 Hz` (p10 `99`, p90 `214`) | med `156.4 Hz` (p10 `102`, p90 `242`) | Narrator **`~141 Hz` baritone** + distinct cast F0s |
| **Narrator EQ Balance** | `80–250 Hz: 52%`, `250–1k: 38%`, `1–4k: 7%` | `80–250 Hz: 59%`, `250–1k: 30%`, `1–4k: 7%` | `80–250 Hz: 23%`, `250–1k: 61%`, `1–4k: 12%` | Warm baritone anchor; per-role EQ separation |
| **BGM-to-VO Duck Gap** | **`17.4 dB`** below VO | **`18.4 dB`** below VO | **`16.0 dB`** below VO | **`16–18.5 dB`** below VO (+ pre-drop dip) |
| **Stereo Width (S/M)** | BGM `0.510` / VO+BGM `0.062` | BGM `0.456` / VO+BGM `0.048` | BGM `0.460` / VO+BGM `0.060` | Dry mono VO + wide stereo BGM |
| **Speaking Rate** | ~`150–158 WPM` | ~`155–164 WPM` | ~`155–166 WPM` | Narrator **`150–165 WPM`**; banter faster, climax slower |
| **Scene Cuts (≥0.28)** | ~10 cuts (`5.9s` avg shot) | ~10 cuts (`6.2s` avg shot) | ~8 major cuts | **1 dynamic shot change every 2.5–6 s** |
| **Motion Cadence** | Smooth **30 fps** (`0/59` static) | Smooth **30 fps** (`0/59` static) | Storybook holds (`21/59` static) | **True 30 fps** alive motion (zero dead frames!) |
| **Caption Strip Fill** | `#FFF7E8` / `#FEF8EA` | `#F8F2E8` | `#F4EBDF` | Warm cream off-white **`#F8F2E8`** |
| **Caption Text Ink** | `#2A2221` | `#1D1A16` | Dark charcoal | **`#1D1A16` – `#2A2221`** |
| **Caption Active Red** | `#C3312E` | `#D73620` | `#C32130` | **`#C3312E`** (V1) or **`#D73620`** (V2) |

---

## 2. Script Format & 5-Beat Dhamakedar Story Structure

### 2.1 Multi-Voice Script Tagging Syntax
Accept scripts in plain Hindi/Hinglish OR tagged multi-voice format. If the user provides plain text, automatically tag narrator vs quoted character lines before TTS generation:

```text
[NARRATOR | emotion: hook] Hum sabko lagta tha ki woh sirf samoson ke peeche bhaagta tha...
[VILLAIN | emotion: angry] Oye! Paise kaun dega, kal ke kal?!
[HERO | emotion: playful] Are bhai, aaj khila do... kal poori dukaani kharid lunga!
[FRIEND | emotion: worried] Bhai, tu samajhta kyun nahi?
[CHILD | emotion: innocent] Papa, aaj bhi khana nahi banega kya?
[ELDER | emotion: warm] Beta... kuch karz paison se nahi, duaon se chukte hain.
[NARRATOR | emotion: whisper] Aur jab usne pehla panna palta... [PAUSE: 0.5s]
[NARRATOR | emotion: climax] "Udhaar... mera baaki hai."
```

Supported role tags: `NARRATOR`, `HERO`, `FRIEND`, `CHILD`, `ELDER`, `FEMALE`, `VILLAIN`, `COMEDIC`, `CROWD`.
Supported emotion cues: `hook`, `warm`, `playful`, `angry`, `worried`, `shocked`, `crying`, `innocent`, `whisper`, `climax`.

### 2.2 5-Beat Storytelling Formula (55–85 s Target)
1. **Explosive Hook / Belief-Flip (0–5 s)**: Immediate visual motion + intriguing contrarian line (`0.5 s` atmospheric BGM fade-in + subtle rising whoosh).
2. **Alive Character Banter & Setup (5–22 s)**: Fast-paced 2–4 s shots with multi-voice character dialogue, expressive comic/action reactions, and warm saturated daylight palette.
3. **Dramatic Pivot & Silence Drop (22–40 s)**: Drop BGM briefly (`0.25–0.40 s`), hit a **signature thematic wipe + low sub-impact**, and shift color script from bright day into **deep indigo night / rain / tunnel / glowing embers**.
4. **Emotional Peak / Artifact Reveal (40–55 s)**: Close-up on a physical paper artifact (notebook page flip, scroll, letter, badge, broken toy, trophy) with **diegetic native-script Hindi Devanagari text** on the prop + slow dolly-in.
5. **Dhamakedar Punchline OR Part-2 Cliffhanger (last 5–10 s)**:
   - *Standalone (V1/V2)*: Unforgettable slow contrast line (`10–15%` slower, `0.4–0.6 s` dramatic beat after ellipsis) + BGM bloom + gentle fade-out.
   - *Series (V3)*: Shock mystery reveal + `"Part 2 mein pata chalega... Comment mein batao!"`

---

## 3. Multi-Voice Audio Engine (ElevenLabs API Primary)

> **Security Rule**: Always read credentials from environment variables (`ELEVENLABS_API_KEY`, optional `ELEVENLABS_MODEL_ID`). Never hardcode, log, or commit API keys into project files.

### 3.1 Why Multi-Voice Makes It "Dhamakedar"
Keep **one consistent anchor narrator** (warm Indian male baritone `~141 Hz`, crisp dry mono) and switch into **distinct, unmistakable voices** for every quoted character line so the viewer's brain immediately hears a mini animated movie — NOT a single monotone reader.

### 3.2 Character Casting Matrix (ElevenLabs Settings)

Use `eleven_multilingual_v2` by default (or `ELEVENLABS_MODEL_ID` override) for natural Hindi/Hinglish inflection and emotional range:

| Role Tag | Voice Archetype | Default Voice ID | Stability | Similarity | Style | Speed | Post-EQ Focus |
|---|---|---|---|---|---|---|---|
| `NARRATOR` | Deep warm Indian male baritone (`~141 Hz`) | *(user-set or library baritone)* | `0.50` | `0.80` | `0.30` | `0.94` | `+4.5 dB @ 150 Hz`, `-1.5 dB @ 380 Hz`, `+1.2 dB @ 2.8 kHz` |
| `HERO` | Confident expressive young/mid male | *(user-set)* | `0.40` | `0.78` | `0.48` | `1.00` | Highpass `85 Hz`, `+2 dB @ 220 Hz`, `+2 dB @ 3 kHz` |
| `COMEDIC` / `FRIEND` | Upbeat, witty young Hindi/Desi male (*Bunty - Funny Best Friend*) | **`7b9mYhmnp0y2qSH1FnBL`** | `0.35` | `0.75` | `0.58` | `1.05` | Highpass `100 Hz`, `+2.5 dB @ 1.8 kHz` |
| `CHILD` | Bright youthful boy/girl voice (`240–320 Hz`) | *(user-set)* | `0.38` | `0.75` | `0.50` | `1.02` | Highpass `130 Hz`, `+2 dB @ 3.2 kHz`, soft warm shelf |
| `FEMALE` | Warm expressive Indian female lead/mom | *(user-set)* | `0.46` | `0.80` | `0.38` | `0.96` | Highpass `110 Hz`, `+1.5 dB @ 240 Hz`, `+1.5 dB @ 5 kHz` |
| `ELDER` | Calm, resonant, slightly weathered elder | *(user-set)* | `0.58` | `0.80` | `0.28` | `0.88` | Highpass `75 Hz`, `+3 dB @ 160 Hz`, `-1 dB @ 4 kHz` |
| `VILLAIN` | Dark gravelly authoritative bass/baritone | *(user-set)* | `0.40` | `0.78` | `0.55` | `0.92` | Highpass `65 Hz`, `+5 dB @ 120 Hz`, `+1.5 dB @ 2.5 kHz` |
| `CROWD` | Layered 2–3 slight offset voice takes (subtle stereo pan `L-0.4 / R+0.4`) | *(user-set)* | `0.35` | `0.70` | `0.50` | `1.03` | Band-limit `220 Hz–6 kHz`, tucked `-4 dB` |

*Store resolved `role -> voice_id` mappings in [`voice_cast.json`](./voice_cast.json) (voice IDs only, **NO API key!**) so recurring cartoons keep the exact same recognizable voice across episodes/parts. Currently saved voice:*
- **`COMEDIC` / `FRIEND`** (and optional upbeat narrator override): **`Bunty - Funny Best Friend`** — `7b9mYhmnp0y2qSH1FnBL` (https://elevenlabs.io/voices/7b9mYhmnp0y2qSH1FnBL) — Hindi/Desi young male, witty banter-led storytelling.

### 3.3 Calling ElevenLabs `/with-timestamps` (Word-Level Karaoke Sync)
For each tagged script line, call:
- Endpoint: `POST https://api.elevenlabs.io/v1/text-to-speech/{voice_id}/with-timestamps`
- Header: `xi-api-key: $ELEVENLABS_API_KEY`, `Content-Type: application/json`
- Body:
  ```json
  {
    "text": "<line text with natural Hindi/Hinglish punctuation>",
    "model_id": "eleven_multilingual_v2",
    "output_format": "mp3_44100_128",
    "voice_settings": {
      "stability": 0.45,
      "similarity_boost": 0.78,
      "style": 0.42,
      "use_speaker_boost": true,
      "speed": 0.96
    }
  }
  ```
- Decode `audio_base64` → `lines/line_XX_<role>.mp3`.
- Convert `alignment.characters`, `character_start_times_seconds`, and `character_end_times_seconds` into **word-level objects** `{word, start, end, role, emotion}`, adding the stitched timeline offset to produce `word_timings.json`.
- **Devanagari Tip**: Feeding Hindi **Devanagari** (with natural punctuation `।`, `,`, `...`, `!`, `?`) to `eleven_multilingual_v2` generally gives noticeably cleaner Indian pronunciation than phonetic Romanized Hinglish; keep a parallel Romanized Hinglish string for the torn-paper bottom caption strip!

### 3.4 Conversational Turn-Taking & Per-Speaker Balancing
1. **Normalize every line individually** to `-16 LUFS` (so whispers, child lines, and shouting villains sit seamlessly alongside the baritone narrator).
2. **Apply per-role EQ + gentle compression** (`acompressor=threshold=-20dB:ratio=3.2:attack=8:release=110:makeup=3.5`, `alimiter=limit=0.89`, mono-centered `pan=mono`).
3. **Keep narrator & dialogue voices DRY** — no heavy hall reverb! Optional tiny room glue (`≤5%`) only if a voice sounds sterile.
4. **Stitch lines with realistic acting gaps**:
   - Fast comic banter / interruption: **`0.10–0.20 s`**
   - Standard speaker switch: **`0.22–0.32 s`**
   - Before major twist / emotional pivot: **`0.40–0.65 s`** (also honor explicit `[PAUSE: Xs]` tags!)
   - End-of-video tail breathing hold: **`0.80–1.20 s`**

### 3.5 Offline Dry-Run Preview Fallback (`edge-tts`)
Only when `ELEVENLABS_API_KEY` is unavailable (e.g., rough storyboard timing preview): use `edge-tts` (`hi-IN-MadhurNeural`, `hi-IN-SwaraNeural`, `en-IN-PrabhatNeural`) with per-role `--pitch` / `--rate` offsets and `boundary="WordBoundary"`. Always clearly label such renders as preview-grade until voiced with ElevenLabs API.

---

## 4. Dhamakedar BGM, Reverb & SFX Mixing Architecture

The secret to a blockbuster feel is **dynamic contrast**, NOT constant loud noise:

1. **Slowed + Reverb Emotional BGM Bed**:
   - Wide-stereo (`S/M ≈ 0.46–0.51`) slowed emotional Hindi acoustic/lo-fi vocal or cinematic piano/strings track (`0.88–0.94×` feel, copyright-safe/user-supplied).
   - Duck **`16–18.5 dB` under active speech**.
   - **Pre-Drop Silence Dip**: On the single biggest twist or reveal line, pull BGM smoothly down (`-6 dB` extra or brief mute over `0.25–0.40 s`), then **bloom `+4 dB`** right after the impact!
2. **Tactile + Cinematic SFX Bus** (`-16 to -24 dB` relative to VO peak; aligned frame-accurately to animation events):
   - **Signature Transitions**: Crisp ripped-paper tear (`0.35 s`), heavy hazard-barrier whoosh + rattle (`0.50 s`), wooden sliding door (`0.60 s`), parchment page-flip (`0.35 s`).
   - **Impact / Reveal Punches ("Dhamaka")**: Low **cinematic sub-boom / heartbeat thump (`50–90 Hz`)**, short **reverse-whoosh riser (`0.8–1.2 s`)** leading into dark pivots/twist reveals, crisp **wind/cloth snap** on hero landings or fast gestures.
   - **World Ambience**: Subtle rain bed, distant train rumble, cricket night hum, marketplace murmur, crackling lantern/fire (`-28 to -34 dB` floor).
   - **Character Foley**: Footstep taps matched to stride contact frames, prop grab/drop thuds, coin clink, sword unsheathe, whistle blow, rolling-pin swoosh.
   - **No meme SFX spam** (never vine booms, airhorns, or loud generic cartoon boings).
3. **Final Mix & Two-Pass Loudness Mastering**:
```bash
# Measure first pass with loudnorm=print_format=json, then run second pass targeting:
# I=-14.0 LUFS | TP=-1.0 dBFS | LRA=4.5 LU
ffmpeg -y \
  -i dialogue_master.wav \
  -i bgm_ducked_track.wav \
  -i sfx_bus.wav \
  -filter_complex "\
    [0:a]pan=stereo|c0=c0|c1=c0,asplit=2[vo_mix][vo_sc];\
    [1:a]volume=-17dB,afade=t=in:st=0:d=0.5,afade=t=out:st=END_MINUS_2:d=2.0[bgm_pre];\
    [bgm_pre][vo_sc]sidechaincompress=threshold=0.04:ratio=4.5:attack=30:release=360[bgm_duck];\
    [2:a]volume=-9dB[sfx_lvl];\
    [vo_mix][bgm_duck][sfx_lvl]amix=inputs=3:duration=first:dropout_transition=0:normalize=0,\
    loudnorm=I=-14.0:TP=-1.0:LRA=4.5" \
  -c:a aac -b:a 192k -ar 44100 master_audio.m4a
```

---

## 5. Lifelike ("Jeevant") Multi-Cartoon Rigging & Paper-Cutout Visuals

Every video must feel **alive, hand-crafted, and specific to that cartoon's world** — NEVER flat lifeless clipart or recycled stick figures.

### 5.1 Tactile Diorama Standard (Preset A Default — No White Sticker Border)
- **Paper Texture Everywhere**: Composite tileable fine paper/cardboard fiber grain (`8–14%` soft-light/multiply) across sky, walls, clothing, faces, trees, and props — zero sterile flat digital fills.
- **No White Sticker Border** (Preset A): Characters blend organically into the diorama via **soft directional contact shadows** (`offset +4..+10 px`, blur `8–16 px`, `rgba(22,15,10,0.32–0.45)`) + rim-lighting tint matching the scene's mood (warm sunlit cream rim by day, cool indigo or amber lantern rim by night!).
- **6-Layer Z-Depth Parallax Stack**:
  1. Sky / backdrop wall + moon/sun halo
  2. Distant skyline / hills / silhouettes (`0.25×` camera speed)
  3. Midground buildings / trees / platforms (`0.65×` camera speed)
  4. Interactive props / vehicles / furniture (`1.00×` camera speed)
  5. **Articulated cartoon character rigs** (`1.00×` + grounded dynamic foot shadow)
  6. Foreground blurred frame-elements (poles, hanging wires, leaves, railings at `1.55×` speed) + ambient particles + radial vignette (`alpha 0.25–0.42`).

### 5.2 Articulated "Alive" Character Rig Checklist (Mandatory for Every Hero & Supporting Character)
Build each character from **independent pivoted paper layers**:
- `torso` (layered clothing folds, vest/belt/badge/buttons/collar)
- `head` + `neck` (independent tilt/nod/turn offset)
- `hair` / `cap` / `headgear` / `mustache` / `glasses` (slight delayed bounce / follow-through!)
- `eyes_L` / `eyes_R` (**separate pupils** tracking speaker or prop + upper/lower eyelids + tear-drop layer)
- `brows_L` / `brows_R` (independent height + tilt for angry/sad/shocked/determined/smirk)
- `mouth` (**6–8 expressive visemes**: `neutral`, `smile`, `smirk`, `sad`, `open_ah`, `round_o`, `wide_ee`, `shout` — **auto-lip-synced to that character's audio RMS + syllables during dialogue lines!**)
- `upper_arm` → `forearm` → `hand` (**pose states**: idle, point, wave, grab prop, fist, wipe tear, salute, hand-on-chest)
- `thigh` → `shin` → `foot` (smooth sinusoidal walk/run cycle with **knee bend, torso bob, arm counter-swing, and shrinking shadow when foot lifts!**)
- `secondary_props` (scarf, cape, apron, tail, bag strap, rolling pin, sword, scroll — oscillating with `0.15–0.25 s` phase lag!).

### 5.3 Mandatory "Living" Micro-Animation Loops (No Frozen Puppets!)
Even during calm dialogue shots, run ALL of these simultaneously at **30 fps**:
- **Breathing**: Torso `scale_y ±1.5–2.2%` & shoulder lift (`0.35–0.50 Hz`, **unique phase offset per character** so groups never breathe like robots!).
- **Natural Blinks**: Pseudo-random intervals **`2.2–4.2 s`**, `120–160 ms` closed eyelid, occasional double-blink on emotional realization.
- **Active Gaze Tracking**: Non-speaking characters **turn eyes/head subtly toward the speaking character** or the active prop reveal!
- **Reaction Acting**: On punchlines/twists, listening characters react physically (`eyebrow jump`, `head recoil`, `jaw drop`, `sweat drop`, `shoulder slump`, `tears forming & rolling down cheek`!).
- **Dynamic Ambient Life**: Drifting clouds, glowing flickering lanterns, rising food steam curls, angled rain streaks, floating dust motes inside volumetric headlight/window beams, blinking train/city signal lights, swaying tree canopies.

### 5.4 Universe-Specific Differentiation (Different Cartoons = Different Worlds)
Never reuse the same palette, silhouette, or background layout across two different cartoons. Adapt all 5 dimensions per show:
1. **Proportion & Silhouette** (chubby round comedic lead vs tall lanky sidekick vs boxy heroic soldier vs compact kid vs agile martial artist).
2. **Color Script (Day → Night/Pivot)** tailored to the show's signature vibe.
3. **Architecture & Prop Language** (village tea stall & ledger vs metro arches & barricade vs classroom & shoji house vs stadium floodlights vs jungle temple vs cyberpunk alley).
4. **Lighting Mood** (golden warm dusk, sodium streetlamp amber, cyan moonlight rain, volumetric headlight cones, stage spotlight beam).
5. **Custom Signature Wipe Transition** built from an iconic object of that show!

---

## 6. Dhamakedar Camera Motion & Signature Transitions (30 fps)

### 6.1 Dynamic Camera Rig (Smooth + Punchy)
- **Default Easing**: `easeInOutCubic` / `easeOutCubic` / `easeOutBack` (tiny overshoot `≤4%` only on comedic pop-ins).
- **Continuous Drift**: Subtle `1.00 → 1.06` Ken Burns push or horizontal pan across dialogue beats so the frame breathes cinematically.
- **Reveal Dolly-In Snap**: Fast smooth push (`1.00 → 1.22` over `0.40–0.55 s`) into a character's eyes or artifact right on a twist line!
- **Controlled Impact Shake**: Decaying micro-shake (`±3–6 px` over `0.22–0.28 s`) **strictly on physical impacts** (train horn/rush, door slam, punch, drop thud, sudden shock reveal). Never shake during quiet sad moments.
- **Speed Lines & Rim Flashes**: Brief translucent radial paper speed-lines on chase/sprint shots; subtle `2–3 frame` warm glow or dramatic dark-silhouette backlight flash on blockbuster climax turns!

### 6.2 Physical Transition Toolkit (Pick Story-Native Objects!)
| Transition | Duration (30 fps) | Visual Execution | Best Use |
|---|---|---|---|
| **Jagged Paper-Tear Wipe** | `0.35 s` (~10 fr) | White torn zigzag edge (`#F8F2E8`, shadow on outgoing side) rips across frame | Day → Night flashback / world shift |
| **Thematic Hazard-Barrier / Object Wipe** | `0.50–0.55 s` (~16 fr) | Tilted `4–6°` iconic object (railway barricade, passing train, tree trunk, cricket bat, door, flying cape) sweeps full screen with directional blur | High-energy scene jump |
| **Sliding Screen / Shoji Wipe** | `0.85–0.90 s` (~26 fr) | Grid/wooden/curtain panels glide closed (`0.30 s`), brief pause (`0.15 s`), glide open (`0.45 s`) | Reveal / quiet transition |
| **3D Notebook / Scroll Page-Flip** | `0.45–0.60 s` (~15 fr) | Curled paper page flips right→left with dynamic crease shading | Climax secret-message reveal |
| **Frame-in-Screen Zoom Portal** | `0.35–0.45 s` (~12 fr) | Pull/cut from mobile/TV/photo panel into dark tunnel zooming outward | Game/memory flashback |
| **Whip Pan + Parallax Blur** | `0.28–0.35 s` (~9 fr) | Fast directional eased slide with light horizontal motion blur | Snappy comic banter beat |
| **Clean Hard Cut** | `0 fr` | Cut precisely on audio syllable or short pause | Emotional close-up reaction |

---

## 7. Pixel-Exact Torn-Paper Karaoke Captions

Keep this signature visual anchor **identical across every cartoon**:

- **Safe Zone**: Horizontally centered; vertical center at **`y = 82–85%`** (`y ≈ 1575–1635 px` on `1080×1920`; `y ≈ 1050–1088 px` on `720×1280`).
- **Torn-Paper Label Strip**:
  - Fill: Warm cream paper **`#F8F2E8`** (subtle grain overlay, never sterile `#FFFFFF`).
  - Edges: Procedurally **jagged ripped left & right ends** (irregular `4–8 px` steps) + subtle deckle top/bottom.
  - Tilt: Slight alternating angle **`-1.5° to +1.5°`** per phrase card.
  - Shadow: Soft pasted-paper drop shadow (`dy = 4–6 px`, blur `6–10 px`, `rgba(0,0,0,0.38)`).
- **Typography**:
  - Language: **Concise Romanized Hinglish, ALL UPPERCASE**.
  - Font: Condensed Heavy Display Sans-Serif:
    - Local Termux verified: **`/system/fonts/BarlowSemiCondensed-Black.ttf`** (primary bold condensed punch) or **`/system/fonts/Bebas-Regular.ttf`** (taller poster condensed).
    - Diegetic Hindi prop text: **`/system/fonts/NotoSerifDevanagari-VF.ttf`** or **`/system/fonts/NotoSansDevanagari-VF.ttf`**.
  - Size: **`52–62 px`** on `1080×1920` (`35–42 px` on `720×1280`), auto-fit to max `82%` frame width.
  - Length: **`1–4 words` per card** (max 5 short words); punchy **1–2 word solo cards** for reveals (`"AUR WO..."`, `"UDHAAR!"`).
- **Karaoke Highlight Sync**:
  - Inactive words: Deep ink charcoal **`#1D1A16`**.
  - Active spoken word (exact sync to `word_timings.json`): Crimson/vermilion red **`#C3312E`** or **`#D73620`**.
  - Rock-steady strip within each phrase (zero noisy TikTok bounce); no heavy text outline needed (`>12:1` contrast).
- **Multi-Voice Dialogue Speaker Tag (Optional Subtle Touch)**:
  - For lines spoken by a **character** (not `NARRATOR`), optionally pin a **tiny mini torn-paper tab** (`~22 px` font at 1080p, dark ink on slightly muted tan paper `#EEDFC6`, tucked slightly above left edge of the main caption strip) showing the character name (e.g., `MOTU`, `PATLU`, `POLICE`, `DAD`) — keeping the main strip iconic and clean!

---

## 8. Local Termux Tools Available

Verified installed on this Android/Termux machine:
- `ffmpeg` / `ffprobe` (video/audio encoding, DSP EQ/compression, sidechain ducking, two-pass `loudnorm`, QA contact sheets)
- `python3` with **`PIL` (Pillow)** & **`numpy`** (procedural paper textures, articulated cutout renderer, parallax camera, torn-paper captions, lip-sync/blink engine, wipe transitions)
- `edge-tts` (preview fallback only)
- Fonts: `/system/fonts/BarlowSemiCondensed-Black.ttf`, `/system/fonts/Bebas-Regular.ttf`, `/system/fonts/NotoSansDevanagari-VF.ttf`, `/system/fonts/NotoSerifDevanagari-VF.ttf`, `/system/fonts/NotoSansGujarati-Bold.ttf`, `/system/fonts/NotoSerifGujarati-VF.ttf`
- *(Never install new system packages like `scipy`, `cv2`, or `whisper` without asking user approval first.)*

---

## 9. Mandatory Pre-Delivery QA Checklist

Run every check before delivering a rendered `.mp4`:

1. **Loudness Gate (`ebur128`)**:
   - Integrated Loudness **`-14.3` to `-13.7 LUFS`**
   - True Peak **`<= -0.7 dBFS`**
   - LRA **`3.0–5.5 LU`**
   - Zero clipping or abrupt audio truncation; smooth tail fade-out.
2. **Multi-Voice Balance Check**:
   - Every character voice sounds distinctly different from the narrator and from each other (pitch/timbre/acting energy).
   - Child/whisper/elder lines are clearly audible at equal perceived loudness against the baritone narrator.
   - BGM ducks cleanly `16–18.5 dB` below VO and dips gracefully before the climax twist.
3. **Visual & "Alive" Acting QA (6×4 Contact Sheet + Short Motion Spot-Check)**:
   ```bash
   ffmpeg -y -i final.mp4 -vf "fps=24/$(ffprobe -v error -show_entries format=duration -of csv=p=0 final.mp4),scale=180:320,tile=6x4" -frames:v 1 qa_sheet.jpg
   ```
   Confirm:
   - Tactile paper grain + vignette visible on every scene; **no white sticker border** (Preset A default).
   - Characters **breathe, blink, track gaze, and lip-sync** dialogue lines naturally (no frozen cardboard slide shows!).
   - Grounded contact shadows follow limbs and jumps.
   - Day → Night/Moody lighting pivot hits cleanly on the emotional turn.
   - Torn-paper captions stay inside `y = 82–85%`, never clip or overlap faces/props, and red karaoke highlight tracks the spoken word accurately.
   - Audio & video durations match within `±0.15 s`.

---

## 10. Anti-Patterns (Never Do These)

- **Never** hardcode, print, or store `ELEVENLABS_API_KEY` inside scripts, `voice_cast.json`, or logs.
- **Never** use a single monotone voice when multiple characters speak — always cast distinct role voices!
- **Never** render frozen static character PNGs sliding across the screen — always build pivoted rigs with breathing, blinks, gaze, gestures, and lip-sync.
- **Never** put heavy reverb/echo on speech, drown VO in loud BGM, or spam meme SFX.
- **Never** use flat sterile `#000000`/`#FFFFFF` digital vectors or glowing neon subtitles.
- **Never** recycle the exact same generic background/character template across different cartoons.
- **Never** scrape or embed copyrighted Bollywood tracks without user supply/permission.

---

## 11. Ready-to-Use Input Template (Next Video)

When the user is ready to create a video, ask only for what's missing:
```text
Cartoon / World: <e.g., Motu Patlu, Doraemon, Shinchan, Chhota Bheem, Tom & Jerry, original characters>
Script (Hindi/Hinglish, optional [ROLE] tags): <paste script>
Voice Setup: ElevenLabs API (using ELEVENLABS_API_KEY env var; optional voice_id overrides per character)
Ending Style: Standalone emotional punchline (V1/V2) | Part-2 cliffhanger CTA (V3)
BGM Track: <path to copyright-safe slowed emotional track>
Preset: Preset A (Locked Default — Warm Diorama, no white border, 30 fps)
```
