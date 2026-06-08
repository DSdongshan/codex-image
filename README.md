# codex-image

`codex-image` is a Codex skill for generating images through a user-provided OpenAI-compatible image API.

It is designed for people who want Codex to handle the full image-generation workflow: remind the user to configure their API URL and key, discover the available image model, optimize the prompt safely, call the image endpoint, and save the generated image to a specified local folder.

The skill does not include a hardcoded API URL or API key. Users must provide their own OpenAI-compatible image API endpoint and key.

## Features

- Works with configurable OpenAI-compatible image APIs.
- Requires the user to provide their own API URL and API key.
- Discovers available models from `/v1/models` on first use.
- Supports `image2` as a friendly alias for `gpt-image-2` when that model exists.
- Caches discovered models per API URL and API key.
- Requires an explicit output folder for generated files.
- Saves metadata next to the image with the API key redacted.
- Lightly optimizes prompts by default.
- Keeps safety adjustments active even when raw prompt mode is used.
- Blocks unsafe output filenames such as absolute paths or `../`.

## Files

- `codex-image.zip` - skill package that can be given directly to Codex.
- `codex-image.sh` - Linux installer.
- `codex-image.command` - macOS installer.

## Install

Linux:

```bash
chmod +x ./codex-image.sh
./codex-image.sh
```

macOS:

```bash
chmod +x ./codex-image.command
./codex-image.command
```

Or use `codex-image.zip` directly as the skill package.

## Configure

Set your own API URL and API key before use:

```bash
export IMAGE2_BASE_URL="https://your-api.example.com"
export IMAGE2_API_KEY="your-api-key"
```

Optional variables:

```bash
export IMAGE2_ENDPOINT_URL="https://your-api.example.com/v1/images/generations"
export IMAGE2_MODELS_URL="https://your-api.example.com/v1/models"
```

Use `IMAGE2_MODELS_URL` when your provider uses a nonstandard models endpoint.

## Example

After installation and configuration:

```bash
~/.codex/skills/compatible-image2/scripts/generate_image2.py \
  --prompt "a small orange cat sitting on a desk" \
  --out-dir ./images
```

The script writes the generated image and a sidecar JSON metadata file to the output folder.

## Skill Behavior

When Codex uses this skill, it should:

1. Remind the user to provide API URL, API key, prompt, and output folder.
2. Avoid asking users to paste API keys directly into chat.
3. Fetch `/v1/models` before generation.
4. Select an image model automatically unless the user specifies one.
5. Save output only inside the requested output folder.
6. Report the saved path, selected model, cache status, and prompt mode.

## Notes

- No API URL is hardcoded.
- No API key is bundled.
- Metadata writes `api_key: redacted`.
- The skill saves generated files only to the user-provided output folder.
