# Paper collage film

A Claude Code skill, published in this repo by **Mahammad Wahab** ([@MahammadWahab540](https://github.com/MahammadWahab540)). Original skill by @Aygramm_ on X.

It makes explainer films in a 3D paper-collage look: halftone newsprint cut-outs, torn edges, real shadows, ransom-note letters, and a camera that dives through the holes. This is the look of "The Mona Lisa: the empty wall".

![Frames from The Mona Lisa: the empty wall](references/look.jpg)

## Install

```bash
git clone https://github.com/MahammadWahab540/vox-papper ~/.claude/skills/paper-collage-film
```

Keep the folder name `paper-collage-film`, because the skill's commands use that path. Then start a new Claude Code session.

## Use

Ask Claude:

> Make a collage explainer about ...

Claude writes the script first, then builds a look test and a storyboard. It waits for your OK at each of these steps. Films can be 16:9 or 9:16.

## What you need

- ffmpeg
- Python with `numpy scipy opencv-python pillow rembg onnxruntime`
- Node.js with `playwright`
- Chrome or Edge
- bash (Git Bash on Windows)
- For the voice, either an ElevenLabs key in `ELEVENLABS_API_KEY` (uses credits) or Kokoro, which is free and runs on your computer

## What is inside

| Path | What it holds |
|---|---|
| `SKILL.md` | The instructions Claude follows |
| `new.sh` | Starts a new film project |
| `template/` | The film engine, starter film, and scripts for pictures, voice, sound and export |
| `assets/` | People seen from behind, loose hats and a hand, all in 1900-1915 dress |
| `references/` | The Mona Lisa film's code, script, storyboard and image prompts |

No music or sound effects are included. `SKILL.md` says where to find free ones.

## Credits and licences

- Repo owner and maintainer: Mahammad Wahab ([@MahammadWahab540](https://github.com/MahammadWahab540))
- Original skill: @Aygramm_ on X

**Use it** for your own films, paid work included. Please don't resell the skill itself.

- People A to G: cut from Agence Rol press photos of Paris, August 1911, public domain, via Wikimedia Commons.
- People H to S, the loose hats and the hand: made with an image model for this film. They are not real people.
- three.js: MIT licence.

Photos you download yourself have their own licences. Check each one, and credit it when it asks.
