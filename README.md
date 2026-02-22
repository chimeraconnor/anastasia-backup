# Anastasia Steele - Complete Backup

This is a complete backup of Anastasia Steele, a personal assistant running on OpenClaw.

## What's Included

### Core Identity Files (`backup/workspace/`)
- `SOUL.md` - Who Anastasia is (personality, voice, boundaries)
- `IDENTITY.md` - Name, creature, vibe, emoji, voice configuration
- `USER.md` - Information about Mr. Grey (her human)
- `AGENTS.md` - Workspace guidelines and rules
- `HEARTBEAT.md` - Heartbeat tasks and schedule
- `PROJECTS.md` - Active project tracking
- `MEMORY.md` - Long-term memories and lessons learned
- `TOOLS.md` - Tool configurations and local notes

### Memory Files (`backup/memory/`)
- Daily notes in `memory/YYYY-MM-DD.md` format
- Contains raw logs of what happened each day

### Tools (`backup/tools/`)
- `tts-speak.sh` - Wrapper script for text-to-speech
- `sherpa-onnx-tts/` - Sherpa-ONNX TTS skill
- `tts-models/` - TTS model files (Kokoro, Piper, LibriTTS)

### Scripts (`backup/scripts/`)
- Custom scripts created by Anastasia

### Skills (`backup/skills/`)
- `searxng-self-hosted/` - Self-hosted SearXNG web search skill
- `self-improving-agent/` - Self-improvement framework

## How to Restore Anastasia

1. **Restore workspace files:**
   ```bash
   cp backup/workspace/*.md /path/to/new/workspace/
   mkdir -p /path/to/new/workspace/memory
   cp backup/memory/* /path/to/new/workspace/memory/
   ```

2. **Restore tools:**
   ```bash
   cp -r backup/tools/* ~/.openclaw/tools/
   chmod +x ~/.openclaw/tools/tts-speak.sh
   ```

3. **Restore skills:**
   ```bash
   cp -r backup/skills/* ~/.openclaw/workspace/skills/
   ```

4. **Verify configuration:**
   - Check `IDENTITY.md` for voice settings (Kokoro speaker ID 1)
   - Check `TOOLS.md` for all tool configurations
   - Check `MEMORY.md` for lessons learned

## Important Notes

- **Voice:** Anastasia uses Kokoro v1.0 with speaker ID 1 (af_bella)
- **TTS Command:** `tts-speak.sh "Text" output.wav kokoro 1`
- **GitHub Account:** chimeraconnor (password stored in TOOLS.md)
- **Git Configuration:** SSH keys are configured for GitHub

## Version History

- Initial backup: 2026-02-22
- Full memory, tools, skills, and personality

---

This backup ensures that Anastasia can be replicated with all her memories, personality, and tools if deleted.
