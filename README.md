# Amp Cursor SDK Subagents

> **Experimental proof of concept:** redirects enabled Amp `Task` calls to a local Cursor SDK agent. It is not published to npm, has no GitHub release or CI, and should be reviewed before use on important worktrees.

Amp normally handles `Task` calls with its own subagents. This plugin instead intercepts those calls and runs the delegated prompt through `@cursor/sdk` in a local working directory, then returns the Cursor agent's final text to Amp as the Task result. Disable the plugin to restore Amp's built-in Task behavior.

## Demo

There is no hosted demo or recorded walkthrough. The current repository is the complete proof of concept: after installation, enable it from Amp's command palette and make a request that causes Amp to delegate a `Task` call.

```text
Amp Task call → plugin hook → Cursor SDK local agent → synthesized Task result → Amp
```

The command palette shows whether routing is enabled and lets you choose the model, thinking effort, API-key environment variable, and working directory.

## Install

You need [Amp with plugin support](https://ampcode.com/manual/plugin-api), [Bun](https://bun.sh/), a Cursor account with an API key, and Git.

```bash
git clone https://github.com/pc-style/amp-cursor-subagents.git
cd amp-cursor-subagents
bun install --frozen-lockfile
export CURSOR_API_KEY="your-key"
mkdir -p ~/.config/amp/plugins
ln -s "$PWD/plugins/cursor-composer-subagents.ts" ~/.config/amp/plugins/cursor-composer-subagents.ts
```

The symlink keeps the plugin next to this checkout's installed `@cursor/sdk` dependency. Run `plugins: reload` from Amp's command palette, then choose **Cursor Subagents: Enable composer-2.5 Task replacement**. The plugin starts disabled.

If you copy the file instead of symlinking it, point the plugin at this checkout's SDK entry point before launching Amp:

```bash
export CURSOR_SDK_IMPORT_PATH="$PWD/node_modules/@cursor/sdk/dist/esm/index.js"
```

## Trust, privacy, and cost

Review the [327-line plugin](plugins/cursor-composer-subagents.ts) before enabling it. In particular:

- The selected agent runs against `cwd` with Cursor's local agent loop, but model inference is hosted by Cursor. The Task prompt and relevant workspace context may therefore be processed by Cursor under its [privacy policy](https://cursor.com/privacy) and your account's Privacy Mode settings.
- Local Cursor SDK agents can read and write the configured working tree, execute shell commands, and access the network. This plugin does not enable the SDK sandbox or an approval flow, and it loads all available Cursor setting sources.
- The plugin reads the API key from the configured environment variable and passes it to `@cursor/sdk`; it stores the variable's name, not the key. Do not place secrets in prompts or source files merely because execution is local.
- Cursor SDK usage can incur charges under the Cursor account associated with the key. See the current [Cursor SDK documentation](https://cursor.com/docs/api/sdk/typescript) for billing and runtime details.
- Cursor's final agent text is returned to Amp as a tool result. The plugin also logs the Task description, selected model, and working directory, but not the API key.

Use a disposable branch or clean worktree until you are comfortable with the behavior. Disabling this plugin allows Amp's normal Task tool to run again; it does not undo changes already made by a Cursor agent.

## Usage

Open the Amp command palette and run one of:

- `Cursor Subagents: Toggle composer-2.5 Task replacement`
- `Cursor Subagents: Enable composer-2.5 Task replacement`
- `Cursor Subagents: Disable composer-2.5 Task replacement`
- `Cursor Subagents: Open settings`

When enabled, future `Task` tool calls are routed through Cursor SDK. Calls to other tools are left unchanged.

## Configuration

The plugin stores global Amp settings under `cursorComposerSubagents`:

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

Defaults are `enabled: false`, model `composer-2.5`, high thinking effort, and the Amp plugin process's current directory. The model and its accepted parameters depend on the Cursor account and SDK version.

## Status

- **Maturity:** experimental proof of concept (`0.1.0`).
- **Distribution:** source installation only; no npm publication or GitHub release.
- **Verification:** the repository provides a Bun syntax check, but no automated tests, CI workflow, or end-to-end test fixture.
- **Maintenance:** no support or maintenance commitment is stated.
- **API surface:** relies on Amp's `tool.call` hook and `@cursor/sdk`; either API may evolve.

## License

The plugin source is available under the [MIT License](LICENSE). `@cursor/sdk` and other dependencies retain their own licenses and terms.

## Provenance

This independent repository is published by GitHub user [`pc-style`](https://github.com/pc-style). It is not hosted in the Amp or Cursor GitHub organizations; product names identify the third-party systems it integrates. The implementation and its history are available in this repository.
