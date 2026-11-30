# Opencode View Images

Make **any** OpenCode model able to use pictures, screenshots, GIFs, and PDFs — including text-only models.

Two pieces:

1. **`vision-media` skill** — teaches the agent how to route media and use the tool.
2. **`vision-media-universal` plugin** — calls a local Ollama vision model and turns attached media into text descriptions before the request reaches the selected model. It also registers a `describe_media` tool for files referenced by path.

## How it works

By default (`VISION_MEDIA_MODE=replace`), attached image/GIF media parts are swapped for a text description in the outgoing model call. The selected model never receives raw image bytes, so text-only models work too. Set `VISION_MEDIA_MODE=add` to keep the original media and append the description instead — use this only with image-capable models.

GIFs are sampled into a single ffmpeg contact sheet (`fps=1,scale=320:-1,tile=3x3`) before description. Descriptions are cached by content hash.

## Requirements

- OpenCode V2.
- Ollama running with a vision model. Default: `byte` (`ollama pull byte`).
- `ffmpeg` on PATH for GIFs. Still images do not need it.

## Install

Clone the repo and install both parts:

```sh
git clone https://github.com/Byteings/Opencode-View-images.git
cd Opencode-View-images
```

### 1. Skill

Global (all projects):

```sh
mkdir -p ~/.config/opencode/skills/vision-media
cp SKILL.md ~/.config/opencode/skills/vision-media/
```

Compatibility path (`~/.agents/skills`) works too. Project-local: copy into `.opencode/skills/vision-media/`.

### 2. Plugin

Global discovery: copy the plugin directory into `~/.config/opencode/plugins/`:

```sh
mkdir -p ~/.config/opencode/plugins
cp -r plugin ~/.config/opencode/plugins/vision-media
```

Or add an explicit entry to `~/.config/opencode/opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["C:/path/to/Opencode-View-images/plugin"]
}
```

Reload happens live; use `/reload` to force it. Verify the tool is registered by checking that `describe_media` appears in your tool catalog.

## Configuration

Set these environment variables before starting OpenCode:

| Variable | Default | Purpose |
| --- | --- | --- |
| `OLLAMA_URL` | `http://127.0.0.1:11434` | Ollama endpoint |
| `VISION_MODEL` | `byte` | Local vision model used for descriptions |
| `FFMPEG_PATH` | `ffmpeg` | ffmpeg binary for GIF contact sheets |
| `VISION_MEDIA_MODE` | `replace` | `replace` = text only (any model); `add` = keep media + text (vision models) |

## Use

- Attach a screenshot and ask what it shows.
- "What happens in this GIF? C:\path\to\clip.gif" — the agent calls `describe_media`.
- Point at a PDF path and ask for a summary.

## Files

- `SKILL.md` — the Agent Skill.
- `plugin/index.js` — the context hook and `describe_media` tool.
- `LICENSE` — MIT.
