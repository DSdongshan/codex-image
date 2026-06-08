# codex-image

OpenAI-compatible image generation skill for Codex.

This repository provides a Codex skill package and one-click installers for Linux and macOS. The skill does not include a hardcoded API URL or API key. Users must provide their own OpenAI-compatible image API endpoint and key.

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

The skill requires users to specify an output folder for generated images. It discovers available models from `/v1/models` on first use, then caches the model list per API URL and API key.

## Notes

- No API URL is hardcoded.
- No API key is bundled.
- Metadata writes `api_key: redacted`.
- The skill saves generated files only to the user-provided output folder.
