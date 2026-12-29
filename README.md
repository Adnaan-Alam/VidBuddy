# VideoSlater

An open-source AI agent skill (`SKILL.md`) and Remotion starter kit that turns any topic into a ~60-second explainer video with crisp motion graphics, AI narration, and word-synced animated captions.

## Features

- **Cross-Agent `SKILL.md`**: Works with Antigravity, Claude Code, Cursor, and Codex.
- **9:16 Vertical & 16:9 Landscape**: Pre-configured presets (`VideoSlater` at `1080×1920`, `VideoSlaterLandscape` at `1920×1080`).
- **Zero-Key Narration + Word Alignment**: `scripts/tts_and_align.py` uses **Edge-TTS** and **Whisper** to generate `public/voiceover.mp3` and word-level `public/captions.json` (with optional ElevenLabs/OpenAI TTS swap).
- **Hybrid Motion Graphics**: Reusable Remotion scene primitives (`HookScene`, `StatCounterScene`, `FlowDiagramScene`, `ComparisonScene`, `CodeCardScene`) plus `CaptionsOverlay` synced to spoken timestamps.

## Quick Start

```bash
# 1. Install Node dependencies
npm install

# 2. Install Python TTS + alignment dependencies
pip install -r scripts/requirements.txt

# 3. Generate narration & word timestamps from your script
python scripts/tts_and_align.py --text "Your 60-second script..." --out-dir public

# 4. Preview in Remotion Studio
npm run dev

# 5. Render final MP4
npm run render
```

## License

MIT
