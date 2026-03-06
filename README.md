# Suno Music Production Skill for Claude Code

A comprehensive Claude Code skill for producing music with [Suno AI](https://suno.com) — from lyrics writing to final export, all within the terminal.

## What This Skill Does

This skill teaches Claude Code the complete Suno music production workflow:

- **Style Prompt Engineering** — GMIV formula (Genre, Mood, Instruments, Vocals)
- **Lyrics Writing** — metaphor-driven, structure-aware, Chinese pronunciation handling
- **Segmented Generation** — never generate full songs in one shot, use extend + concat
- **Section Replacement** — fix specific parts without regenerating the whole song
- **12-Track Stem Separation** — Vocals, Drums, Bass, Guitar, Keyboard, Synth, etc.
- **MIDI Export** — extract note data for DAW editing
- **Credit Protection** — rules to avoid wasting API credits

## Prerequisites

- [Claude Code](https://claude.com/claude-code) installed
- [Suno MCP Server](https://github.com/acedata-io/mcp-servers-suno) connected
- AceData API key (see below)

## Get Your API Key

Visit the link below to register and get your AceData API key:

**https://share.acedata.cloud/r/1uN6kcPEzk**

Then set it as an environment variable:

```bash
export SUNO_API_KEY="your_api_key_here"
```

## Installation

### Option 1: Copy to Claude Code skills directory

```bash
git clone https://github.com/RooikeCAO/suno-music-skill.git
cp -r suno-music-skill ~/.claude/skills/suno-music-production
```

### Option 2: Symlink

```bash
git clone https://github.com/RooikeCAO/suno-music-skill.git ~/suno-music-skill
ln -s ~/suno-music-skill ~/.claude/skills/suno-music-production
```

After installation, Claude Code will automatically detect and use the skill when you ask about music production.

## Usage

Just talk to Claude Code naturally:

| You Say | Claude Does |
|---------|------------|
| "Make me a hip-hop song about chasing dreams" | Full workflow: lyrics + style + generate + extend + export |
| "I wrote lyrics, help me generate" | Skip to generation step |
| "This version is good, continue writing" | Extend the song |
| "Fix the part from 30s to 45s" | Replace section |
| "Export everything" | WAV + 12-track stems + MIDI |
| "Split the tracks" | 12-track stem separation |

## Key Concepts

### Why curl Instead of MCP for Generation?

Suno generation takes ~60 seconds. Claude Code's MCP HTTP transport times out before the response comes back. Using `curl --max-time 180` directly calls the API and reliably returns the `task_id`.

Query operations (get_task, list_models, etc.) are instant and work fine via MCP.

### Segmented Creation

Never generate a full 3-4 minute song in one call. Instead:

1. Generate Intro + Verse 1 + Pre-Chorus (~80s)
2. Pick the best version
3. Extend to add Chorus + Verse 2 + Bridge + Outro
4. Listen to the extension first
5. Concat to get the complete song

### Credit Protection

Each generation costs ~0.55 credits and produces 2 versions. The skill enforces:
- Showing lyrics + style prompt for user approval before generating
- Checking task status before retrying
- Never using `suno_optimize_style` (wastes credits, Claude writes better prompts)

## Lessons Learned (Pitfalls)

These are real issues discovered during production:

| Pitfall | Solution |
|---------|----------|
| MCP times out on generation calls | Use curl with `--max-time 180` |
| Files downloaded to wrong directory | Always use absolute paths |
| `replace_section` loses original lyrics | Replacement must contain ALL lyrics for the time range |
| Remaster changes the song | It re-generates, not just EQ/compression. Don't use on v5 songs |
| Auto-concat after extend | Always let user listen first |
| Dual vocals don't work reliably | Parentheses `()` are probabilistic; use DAW for real layering |
| MIDI export fails via MCP tool | Use `/suno/midi` API endpoint with stem audio IDs |

## Skill Contents

```
suno-music-skill/
├── SKILL.md    # The skill file (Claude Code reads this)
├── README.md   # This file (for humans)
└── LICENSE      # MIT License
```

## License

MIT

## Credits

Built with [Claude Code](https://claude.com/claude-code) + [Suno MCP Server](https://github.com/acedata-io/mcp-servers-suno) + [AceData API](https://acedata.cloud).
