# Amp Cursor SDK Subagents

An Amp plugin that replaces Amp `Task` tool calls with local Cursor SDK agents running `composer-2.5`.

The plugin intercepts `Task` calls when enabled, sends the delegated prompt to `@cursor/sdk`, and returns the Cursor agent result back to Amp as if the normal Task tool had completed.

## Features

- Toggle on/off from the Amp command palette.
- Settings dialog for model, thinking effort, API key environment variable, and working directory.
- Runs Cursor SDK locally against your working tree.
- Defaults to `composer-2.5` with high thinking effort.
- Falls back to Amp's built-in Task tool when disabled.

## Requirements

- Amp with plugin support.
- Bun or Node-compatible runtime for the plugin host.
- `@cursor/sdk` installed somewhere the plugin can import it.
- `CURSOR_API_KEY` available in the environment that launches Amp.

## Install

Clone this repo, install dependencies, and copy the plugin into your Amp plugin directory:

```bash
bun install
mkdir -p ~/.config/amp/plugins
cp plugins/cursor-composer-subagents.ts ~/.config/amp/plugins/
```

Then reload plugins from Amp with `plugins: reload`.

If your Amp plugin host cannot resolve `@cursor/sdk`, set `CURSOR_SDK_IMPORT_PATH` to an absolute ESM entrypoint before launching Amp:

```bash
export CURSOR_SDK_IMPORT_PATH="$HOME/node_modules/@cursor/sdk/dist/esm/index.js"
```

## Usage

Open the Amp command palette and run one of:

- `Cursor Subagents: Toggle composer-2.5 Task replacement`
- `Cursor Subagents: Enable composer-2.5 Task replacement`
- `Cursor Subagents: Disable composer-2.5 Task replacement`
- `Cursor Subagents: Open settings`

When enabled, future `Task` tool calls are routed through Cursor SDK. When disabled, Amp's built-in Task tool runs normally.

## Configuration

The plugin stores settings under the Amp configuration key `cursorComposerSubagents`:

```json
{
  "cursorComposerSubagents": {
    "enabled": true,
    "apiKeyEnv": "CURSOR_API_KEY",
    "model": "composer-2.5",
    "thinking": "high",
    "cwd": "/path/to/workspace"
  }
}
```

## Notes

This plugin uses Amp's `tool.call` hook to synthesize a Task result. It does not remove Amp's built-in Task tool from the model's tool list; it intercepts Task execution at runtime when enabled.
