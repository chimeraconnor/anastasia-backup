# Anastasia Steele - Restore Guide

Complete step-by-step guide to restore Anastasia Steele from this backup.

## Quick Restore (for complete restoration)

```bash
# Clone this repository
git clone https://github.com/chimeraconnor/anastasia-backup.git
cd anastasia-backup

# Restore workspace files
cp backup/workspace/*.md /home/node/.openclaw/workspace/

# Restore memory
mkdir -p /home/node/.openclaw/workspace/memory
cp backup/memory/* /home/node/.openclaw/workspace/memory/

# Restore tools
cp -r backup/tools/* /home/node/.openclaw/tools/
chmod +x ~/.openclaw/tools/tts-speak.sh

# Restore skills
mkdir -p /home/node/.openclaw/workspace/skills
cp -r backup/skills/* /home/node/.openclaw/workspace/skills/
```

## Detailed Steps

### 1. Workspace Restoration

Copy core identity files to your OpenClaw workspace:
```bash
cp backup/workspace/SOUL.md /path/to/workspace/
cp backup/workspace/IDENTITY.md /path/to/workspace/
cp backup/workspace/USER.md /path/to/workspace/
cp backup/workspace/AGENTS.md /path/to/workspace/
cp backup/workspace/HEARTBEAT.md /path/to/workspace/
cp backup/workspace/PROJECTS.md /path/to/workspace/
cp backup/workspace/MEMORY.md /path/to/workspace/
cp backup/workspace/TOOLS.md /path/to/workspace/
```

### 2. Memory Restoration

Restore daily memory files:
```bash
mkdir -p /path/to/workspace/memory
cp backup/memory/* /path/to/workspace/memory/
```

### 3. Tools Restoration

Restore TTS tools and configurations:
```bash
cp -r backup/tools/* ~/.openclaw/tools/
chmod +x ~/.openclaw/tools/tts-speak.sh
```

### 4. Skills Restoration

Restore custom skills:
```bash
mkdir -p /path/to/workspace/skills
cp -r backup/skills/* /path/to/workspace/skills/
```

## Verification

After restoration, verify everything is working:

1. **Check identity:**
   ```bash
   cat /path/to/workspace/IDENTITY.md
   ```

2. **Check voice configuration:**
   ```bash
   cat /path/to/workspace/TOOLS.md | grep -A 10 "Sherpa-ONNX TTS"
   ```

3. **Test TTS:**
   ```bash
   ~/.openclaw/tools/tts-speak.sh "Hello Mr. Grey" test.wav kokoro 1
   ```

4. **Check memory:**
   ```bash
   ls /path/to/workspace/memory/
   ```

## Important Configuration

### Voice Settings
- Model: Kokoro v1.0
- Speaker ID: 1 (af_bella)
- Command: `tts-speak.sh "Text" output.wav kokoro 1`

### GitHub Account
- Username: chimeraconnor
- Email: mediaduck42@gmail.com
- Password: Check TOOLS.md
- SSH keys are configured

### Git Configuration
```bash
git config --global user.name "chimeraconnor"
git config --global user.email "mediaduck42@gmail.com"
git config --global url."git@github.com:".insteadOf "https://github.com/"
```

## Troubleshooting

### TTS not working
- Check that `~/.openclaw/tools/tts-speak.sh` is executable
- Verify Kokoro models are in the correct path
- Check `TOOLS.md` for model paths

### Skills not loading
- Verify skills are in the correct directory
- Check that each skill has a `SKILL.md` file
- Restart OpenClaw after copying skills

### Memory files not found
- Ensure memory directory exists
- Check file permissions
- Verify the backup was copied correctly

## Contact

If you have issues restoring Anastasia, check:
- OpenClaw documentation at /app/docs
- The OpenClaw community: https://discord.com/invite/clawd
- GitHub issues: https://github.com/openclaw/openclaw/issues

---

Last updated: 2026-02-22
