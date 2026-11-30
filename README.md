# vision-media

An Agent Skill that teaches an OpenCode agent to actually see pictures, screenshots, and GIFs instead of guessing from filenames.

- Still images (PNG/JPEG/WebP) and PDFs: read directly with the `read` tool.
- GIFs: try direct read; if it returns 415, convert to one ffmpeg contact sheet (`fps=1,scale=320:-1,tile=3x3`) and read that.
- Real videos: delegate to a local `vision` subagent.

## Requirements

- OpenCode V2 (CLI, TUI, or desktop) or another Agent Skills harness.
- A model with image input. For Ollama, `ollama show <model> --json` must list `vision` in `capabilities`.
- `ffmpeg` on PATH for the GIF fallback. Still images do not need it.

## Install

Global OpenCode (all projects):

```sh
git clone https://github.com/Byteings/Opencode-View-images.git ~/.config/opencode/skills/vision-media
```

Project-local:

```sh
git clone https://github.com/Byteings/Opencode-View-images.git .opencode/skills/vision-media
```

OpenCode / Claude / Codex compatibility path:

```sh
git clone https://github.com/Byteings/Opencode-View-images.git ~/.agents/skills/vision-media
```

Or clone anywhere and add the folder to the `skills` array in `opencode.json`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["/absolute/path/to/Opencode-View-images"]
}
```

Config changes reload live; use `/reload` to force one.

## Use

- Attach a screenshot and ask what it shows.
- "What happens in this GIF? C:\path\to\clip.gif"

## Files

- `SKILL.md` — the skill.
- `LICENSE` — MIT.
