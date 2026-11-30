---
name: vision-media
description: Reads and describes pictures, screenshots, photos, images, and GIFs. Use when the user attaches or references an image, asks what is in an image/screenshot/GIF, or gives an image/GIF/video file path. Reads still images directly with the read tool; converts GIFs to a single ffmpeg contact sheet when direct GIF read fails; delegates real videos to the local vision subagent.
---

# Vision Media

Make media visible to the model instead of guessing from filenames.

## Route by file type

| Input | Action |
| --- | --- |
| PNG, JPEG, WebP, PDF | Try the `read` tool on the path. |
| GIF that `read` rejects (415 / image error) | Build an ffmpeg contact sheet, then `read` that PNG. |
| BMP, AVIF, other binary image | Convert to PNG first, then `read`. |
| MP4, MOV, AVI, WebM | Delegate to the local `vision` subagent. |

Never guess what media contains. If you cannot see it, say so.

## Still images and PDFs

Call `read` with the file path. The tool passes the image or document to the model. Describe only what is actually visible — do not infer content from the filename, source, or surrounding text. For large images OpenCode may resize automatically (`media.image` in `opencode.json`).

## GIFs

1. Try `read` on the GIF. Many OpenCode builds pass GIFs straight through; if yours does, skip to step 4.
2. If `read` returns 415 or any image error, make a temp directory:
   - Windows: `%TEMP%\opencode\gif_frames\<id>`
   - macOS/Linux: `$TMPDIR/opencode/gif_frames/<id>` (or `/tmp/opencode/gif_frames/<id>`)
   Use a unique `<id>` (timestamp or GUID).
3. Create one contact sheet:

   ```sh
   ffmpeg -y -i "<gif path>" -vf "fps=1,scale=320:-1,tile=3x3" -frames:v 1 -update 1 "<tmp>\contact.png"
   ```

   `fps=1` samples one frame per second; `tile=3x3` packs up to nine into one image. Keep the sheet inside the model's image limits.
4. `read` the contact PNG and describe the sequence in frame order.
5. Delete the temp directory when done.
6. If one frame needs closer inspection, extract individual frames with `-vf fps=1` into numbered PNGs and read only those.

## Real videos

Delegate to the local `vision` subagent. It samples frames into `vision_frames/<id>` and cleans up. Do not try to `read` a video file directly.

## Model requirements

The selected model must accept image input. OpenCode detects this from Ollama automatically; verify with `ollama show <model> --json` and check that `capabilities` includes `vision`. A text-only model rejects images even when the file is valid.

If a hosted model says "input rejected by content safety screening", that is the provider's image filter, not a broken file. Say so plainly and retry with another free image model. Local Ollama has no provider safety filter.
