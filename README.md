# Paper Collage Film

**Turn a true story into a short film made of torn paper.**

This Claude Code skill builds explainer videos in real 3D paper: newsprint cut-outs, ripped edges, soft shadows and ransom-note letters. A hand tears the hero off the wall, and the camera dives through the hole it leaves behind.

![Frames from The Mona Lisa: the empty wall](references/look.jpg)

*Frames from "The Mona Lisa: the empty wall", the 50-second film that set the style.*

Published and maintained by **Mahammad Wahab** ([@MahammadWahab540](https://github.com/MahammadWahab540)).

## Quick start

**1. Install the skill**

```bash
git clone https://github.com/MahammadWahab540/vox-papper ~/.claude/skills/paper-collage-film
```

Keep the folder name `paper-collage-film`. The skill's commands depend on it.

**2. Start a new Claude Code session**

**3. Ask for a film**

> Make a collage explainer about the man who sold the Eiffel Tower.

It works best with true stories that have a twist: history, crime, inventions, or how a company began.

## How a film gets made

1. **Script.** Claude writes and fact-checks a 40-55 second story. *You approve it.*
2. **Look test.** Claude builds the main shot, so you can judge the style early. *You approve it.*
3. **Storyboard.** You see every shot, plus the cost of any pictures or voice. *You approve it before any credits are spent.*
4. **Voice, build and sound.** Every shot is timed to the spoken words.
5. **Final video.** You get a 1080p file at 60 fps, in 16:9 or 9:16.

## Requirements

| Tool | Notes |
|---|---|
| ffmpeg | Makes the video and audio files |
| Python | With `numpy scipy opencv-python pillow rembg onnxruntime` |
| Node.js | With `playwright` |
| Chrome or Edge | Draws the 3D scenes |
| bash | On Windows, use Git Bash |

Claude checks for these the first time and tells you before installing anything that is missing.

**Choose a voice:**
- **ElevenLabs:** uses your credits. Set your key in `ELEVENLABS_API_KEY`.
- **Kokoro:** free, and runs on your own computer.

## What's inside

| Path | What it holds |
|---|---|
| `SKILL.md` | The instructions Claude follows |
| `new.sh` | Starts a new film project |
| `template/` | The film engine, a starter film, and scripts for pictures, voice, sound and export |
| `assets/` | 19 people seen from behind, loose hats and a hand, dressed for 1900-1915 |
| `references/` | The Mona Lisa film's code, script, storyboard and image prompts |

Music and sound effects are not included. `SKILL.md` says where to find free ones.

## Licences and image sources

Use the skill for your own films, including paid work. Please don't resell the skill itself.

- **People A to G:** cut from Agence Rol press photos of Paris, August 1911. Public domain, via Wikimedia Commons.
- **People H to S, the hats and the hand:** made with an image model. They are not real people.
- **three.js:** MIT licence.

Photos you download yourself have their own licences. Check each one, and give credit when it asks for it.
