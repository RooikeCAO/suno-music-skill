---
name: suno-music-production
description: |
  Suno AI music production skill for Claude Code. Covers the full workflow: lyrics writing, style prompt engineering,
  segmented generation, extend, concat, replace, stems separation, and export.
  Trigger: user wants to create music, generate songs, write lyrics for Suno, or do any music production task.
  Keywords: music, song, Suno, lyrics, generate music, extend, stems, 音乐, 歌曲, 歌词, 作曲
---

# Suno AI Music Production Skill

Complete workflow for producing music with Suno AI via Claude Code + MCP / API.

---

## Prerequisites

- Suno MCP server connected (provides `suno_*` tools)
- AceData API key (set in environment variable `SUNO_API_KEY`)
- Get your API key: https://share.acedata.cloud/r/1uN6kcPEzk

---

## API Call Rules (Critical)

### Generation vs Query

| Type | Method | Reason |
|------|--------|--------|
| **Generation** (generate, extend, replace, cover, remaster, all_stems) | `curl --max-time 180` | MCP HTTP transport times out on long operations (~60s) |
| **Query** (get_task, list_models, list_actions, get_timing) | MCP tools | Instant response, MCP works fine |
| **Export** (get_wav, get_mp4, get_midi) | MCP tools | Usually fast enough |

### curl Template for Generation

```bash
curl -s -X POST "https://api.acedata.cloud/suno/audios" \
  -H "accept: application/json" \
  -H "authorization: Bearer $SUNO_API_KEY" \
  -H "content-type: application/json" \
  -d '<JSON_PAYLOAD>' \
  --max-time 180
```

### Credit Protection

1. **NEVER use `suno_optimize_style`** - wastes credits, write style prompts manually
2. **Always query after generation** - use `suno_get_task(task_id)` immediately after generating
3. **Never blindly retry** - check task status first before retrying
4. **Confirm before generating** - show lyrics + style prompt to user, get approval first (~0.55 credits per generation, produces 2 versions)
5. **Confirm before replace_section** - explain: which segment, time range, new lyrics content

### Cost Reference

| Operation | Credits | Output |
|-----------|---------|--------|
| `generate_music` / `generate_custom_music` | ~0.55 | 2 versions |
| `extend_music` | ~0.55 | 2 versions |
| `replace_section` | ~0.80 | 2 clips (need concat) |
| `concat` | ~0.05 | 1 complete version |
| `remaster_music` | ~0.55 | 2 versions |
| `cover_music` | ~0.55 | 2 versions |
| `all_stems` (12-track) | TBD | 24 tracks (2 sets of 12) |
| `stems_music` (vocal split) | TBD | 2 tracks |
| Query operations | Free | - |

---

## Workflow

```
1. User describes idea
2. Claude writes style prompt + lyrics (GMIV formula)
3. [MUST] Show lyrics + style to user for confirmation
4. Generate first half via curl (get task_id)
5. Query result via MCP get_task -> return audio link
6. User picks version -> extend remaining sections (via curl)
7. [MUST] Let user listen to extend before deciding to concat
8. User confirms -> concat to full song
9. User listens -> refine via replace_section if needed
10. Export: WAV + 12-track stems + MIDI
```

### Key Workflow Rules

- **Extend first, listen second, concat third** - never auto-concat after extend
- **Always use absolute paths for downloads** - scripts/tools may reset working directory
- **Default export: WAV + all_stems + MIDI** - no MP4 unless explicitly requested
- **One song = one directory** - e.g. `造浪/`, with README.md tracking all versions

---

## Style Prompt Engineering

### GMIV Formula

```
G = Genre      -> 1-3 genre tags
M = Mood       -> atmosphere/emotion descriptors
I = Instruments -> specific instruments and playing style
V = Vocals     -> gender, technique, expressiveness
```

### Construction Rule

```
[Genre 1], [Genre 2], [Tempo], [Mood 1], [Mood 2], [Mood 3],
[Instrument 1], [Instrument 2], [Vocal description], [Production quality]
```

Best: 4-10 descriptors. Emotion over music theory ("Haunting" not "C minor"). No artist names.

### Style Templates by Genre

**Dance/Viral:**
```
Synth-pop, EDM, Allegretto, Catchy, Energetic, Danceable,
Pulsing synth bass, 808 drums, Bright male/female vocals,
Bold production, Anthemic chorus
```

**Emotional/Healing:**
```
Mandarin Pop Ballad, Andante, Haunting, Introspective, Ethereal,
Piano, Warm strings, Tender male vocals, Intimate production,
Cinematic build, Reverb-rich
```

**Chinese Traditional Fusion:**
```
Chinese Pop Electronic Fusion, Moderato, Cinematic, Ethereal,
Guzheng, Pipa, Modern synth bass, Pentatonic melody,
Male vocals with traditional inflection, Lush orchestral layers
```

**Hip-hop/Rap:**
```
Mandarin Hip-hop, Trap, Andante, Aggressive, Atmospheric,
808 bass, Hi-hat rolls, Confident male rapper,
Dark pads, Glitchy electronics, Lo-fi textures
```

### Style Descriptor Quick Reference

| Category | Keywords |
|----------|----------|
| **Texture** | Airy, Analog, Crystalline, Gritty, Lush, Bioluminescent |
| **Atmosphere** | Atmospheric, Cinematic, Dreamy, Ethereal, Haunting, Introspective |
| **Dynamics** | Aggressive, Explosive, Hypnotic, Pulsing, Uplifting, Anthemic |
| **Emotion** | Melancholic, Nostalgic, Euphoric, Somber, Triumphant, Vulnerable |

### Fade-Out / Cinematic Outro Keywords

Add to style prompt for ending sections:
```
ambient, ethereal, fade out, ritardando, atmospheric, lingering, cavernous, deep space pads
```

---

## Lyrics Writing

### Core Principles

- **Metaphor over literal** - use imagery, never cliche
- **Rap must rhyme** - consistent rhyme scheme per section
- **Strong chorus hook** - 10-15 second earworm, singable after one listen
- **Max 8 lines per section** - longer sections get ignored by Suno
- **No punctuation at line ends** - better for singing flow
- **Parentheses = background vocals/ad-libs** - `(yeah)` `(oh~)` `(Oooh...)`

### Song Structure Template

```
[Intro]          - 4-8 bars, set the mood
[Verse 1]        - 4-8 lines, establish scene/story
[Pre-Chorus]     - 2-4 lines, emotional transition
[Chorus]         - 4-8 lines, core hook, most memorable
[Verse 2]        - 4-8 lines, deepen/twist
[Pre-Chorus 2]   - same or slight variation
[Chorus]         - repeat
[Bridge]         - 2-6 lines, contrast/vulnerability
[Final Chorus]   - biggest energy version
[Outro]          - wind down
```

### Metatag Reference

**Structure:**
```
[Intro] [Verse] [Pre-chorus] [Chorus] [Bridge] [Breakdown] [Outro] [End]
```

**Production:**
```
[Bass drop] [Guitar solo] [Drum fill] [Atmospheric shift]
[Climactic crescendo] [Fade out] [Instrumental] [Instrumental break]
```

**Vocals:**
```
[Vocoder vocals] [A cappella] [Backing vocals] [Whispered lyrics]
[Adlibs] [Spoken word] [Scream] [Rap verse] [Harmonies]
(Ad-libs in parentheses)
```

**Dynamics:**
```
[Build-up dynamics] [Unresolved tension] [Zeroing resolution] [Lush layers]
```

**Emotion modifiers (inside brackets):**
```
[Emotional Verse] [Happy Chorus] [Energetic Bridge]
[Bridge: stripped back, intimate]
[Outro: ethereal, fade out, ritardando]
```

### Fade-Out Outro Technique (Cinematic Ending)

For a "walking into infinity" ending effect:
1. **Lyrics get shorter** - sentences progressively shorten to simulate fading consciousness
2. **Use `(Oooh...)` ad-libs** - Suno renders these as fading background vocals
3. **Tags**: `[Outro: ethereal, fade out, ritardando]`
4. **In style prompt**: add `ambient ethereal outro, fade out, ritardando, atmospheric`

---

## Segmented Creation (Critical Technique)

**NEVER generate the full song in one shot.** Use segmented creation:

### Round 1: Generate Intro + Verse 1 + Pre-Chorus

Only put the first half in the lyrics field. Generate 2+ times, pick the best melody.

### Round 2: Extend to add Chorus

Select the best version -> Extend from the end point -> Write chorus lyrics. **This is the make-or-break moment** - if the chorus isn't catchy, start over.

### Round 3: Extend to complete (Verse 2 + Bridge + Outro)

Continue extending with remaining sections. Target total length: 3-4 minutes.

### Round 4: Concat

After user confirms the extend sounds good, concat to get the full song.

---

## replace_section Usage

`replace_section` returns only the replacement clip, must concat back:

```
1. replace_section(audio_id, start, end, lyric) -> get clip audio_id
2. concat(clip_audio_id) -> get complete song
```

**Important:**
- Replacement lyrics must contain ALL lyrics in the time range - nothing is preserved
- Don't assume original lyrics remain - replace completely overwrites
- Before submitting: verify lyrics fully cover the entire time range
- Use `suno_get_timing(audio_id)` to find exact timestamps for sections

---

## Remaster (Warning: NOT Traditional Mastering)

- **It re-generates the song with a newer model**, not EQ/compression/loudness
- Melody, lyrics, arrangement MAY change depending on Variation strength (Subtle/Normal/High)
- **Credits same as regular generation** (~0.55), produces 2 versions
- **Use when**: upgrading old model (v3/v3.5) songs, Subtle mode only
- **Don't use when**: v5 songs already sound good (marginal benefit, may lose emotional expression)
- **Better alternative**: Cover function + high Audio Influence (80%+)
- Never stack multiple remasters - diminishing returns

---

## Stems & Export

### 12-Track Full Separation (all_stems)

Use curl with `action: "all_stems"`:

```bash
curl -s -X POST "https://api.acedata.cloud/suno/audios" \
  -H "accept: application/json" \
  -H "authorization: Bearer $SUNO_API_KEY" \
  -H "content-type: application/json" \
  -d '{"action": "all_stems", "audio_id": "<AUDIO_ID>"}' \
  --max-time 180
```

Produces 12 tracks (x2 versions = 24 total):
Vocals, Backing Vocals, Drums, Bass, Guitar, Keyboard, Percussion, Strings, Synth, FX, Brass, Woodwinds

### 2-Track Vocal Separation

Use MCP tools `suno_stems_music` or `suno_extract_vocals` - only produces Vocals + Instrumental.
**Default to all_stems (12-track)** unless user explicitly asks for vocal-only separation.

### MIDI Export

MIDI API uses a separate endpoint and requires stem audio IDs (from all_stems result):

```bash
curl -s -X POST "https://api.acedata.cloud/suno/midi" \
  -H "accept: application/json" \
  -H "authorization: Bearer $SUNO_API_KEY" \
  -H "content-type: application/json" \
  -d '{"audio_id": "<STEM_AUDIO_ID>"}' \
  --max-time 120
```

Returns JSON with instrument name, pitch, start, end, velocity for each note.

### Default Export Checklist

When user says "export", deliver all of these:

| Format | Method | Notes |
|--------|--------|-------|
| WAV | `suno_get_wav` | Lossless audio |
| 12-track stems | curl `all_stems` | Full instrument separation |
| MIDI | curl `/suno/midi` per stem | Note data for DAW editing |
| Lyrics | Save as .txt | Pure lyrics without metatags |
| **Full Prompt** | Save as .md | **Style prompt + lyrics with metatags + parameters + section timeline + generation path** |
| Clips | ffmpeg cut | Key segments: Pre-Chorus+Chorus, 15s Hook, Bridge+Outro, etc. |

No MP4 by default (only on explicit request).

### Full Prompt Archive (Must-Do Final Step)

Every completed song MUST save a `完整Prompt.md` containing:
1. **Style Prompt** - exact text used
2. **Lyrics Prompt** - with all metatags intact
3. **Parameters** - model, vocal_gender, title, audio_id
4. **Section Timeline** - start/end times from `get_timing`
5. **Generation Path** - step-by-step how the final version was built (generate -> replace -> extend -> concat)

---

## Model Selection

| Model | Max Duration | Best For |
|-------|-------------|----------|
| `chirp-v5` | 8 min | **Default. Highest quality** |
| `chirp-v4-5` | 4 min | Gender control, good quality |
| `chirp-v4-5-plus` | 8 min | Long songs + high quality |

Default: `chirp-v5` unless user requests otherwise.

---

## Pitfalls & Lessons Learned

### MCP Timeout Issue
Claude Code's MCP HTTP transport cannot configure timeouts. Generation calls (~60s) will timeout and lose the response. **Always use curl for generation operations.**

### Download Path Issue
External scripts (NotebookLM, etc.) may reset the working directory. **Always use absolute paths** when downloading files with curl.

### replace_section Gotchas
- Replacement lyrics must be COMPLETE for the time range
- The original lyrics in that range are fully overwritten
- Short replacements may produce unclear vocals
- Always use `get_timing` first to find exact section boundaries

### Remaster Misconception
Remaster is NOT audio post-processing. It re-generates the song. Don't use it on v5 songs that already sound good.

### Extend Then Listen
Never auto-concat after extend. Always let the user listen to the extend segment first, then decide whether to concat or re-generate.

### Suno Dual Vocals / Layered Vocals
- Suno has NO native dual-track simultaneous vocal feature
- `/` separator does NOT trigger dual vocals
- Parentheses `()` for background vocals are probabilistic, not guaranteed
- Best dual-vocal approach: separate generation + DAW mixing
- Section tag descriptions (e.g., `[Outro: layered vocals, counterpoint]`) have SOME influence but unreliable

### Chinese Pronunciation
If AI mispronounces a character, replace it with a homophone to guide correct pronunciation. Then use `replace_section` to re-generate that part.

---

## File Organization

```
project/
├── CLAUDE.md           # Project-wide rules (no song-specific data)
├── 歌名1/
│   ├── README.md       # Lyrics, style, generation history, version tracking
│   └── 导出/
│       ├── 歌名_完整版.wav
│       ├── stems/
│       │   ├── 01_Vocals.mp3
│       │   ├── 02_Backing_Vocals.mp3
│       │   ├── ...
│       │   └── 12_Woodwinds.mp3
│       └── midi/
│           ├── 01_Vocals.json
│           └── ...
└── 歌名2/
    └── ...
```

---

## Quick Command Reference

| User Says | Claude Does |
|-----------|------------|
| "Make a song" / "Create XXX style" | Full workflow from Step 1 |
| "I wrote lyrics, generate it" | Skip to generation (Step 4) |
| "This version is good, continue" | Extend (Step 6) |
| "XX sec to XX sec, redo that part" | `replace_section` |
| "Split the tracks" | `all_stems` (12-track) |
| "Export" | WAV + all_stems + MIDI |
| "Check progress" | `get_task` |
| "Merge into full version" | `concat_music` |
