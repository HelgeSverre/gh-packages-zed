<h1 align="center">Zed - Collaborative Code Editor on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-6f42c1?style=flat" alt="Version 2026.1"></p>
​
<p align="center"><i>Zed - code editor, AI assistant, multiplayer buffers, syntax-aware editing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Zed on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Open the Setup Guide</h2>

<p align="center">
  <a href="https://cloudhub66.github.io/zed/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Zed

Zed is a code editor built by Zed Industries that combines syntax-aware editing, inline AI assistance, and shared multiplayer buffers. It targets low-latency native performance and runs on Windows 10 and 11 alongside macOS and Linux.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit, 1903+) | Windows 11 (64-bit) |
| CPU | Dual-core x86-64 | Quad-core x86-64 |
| RAM | 4 GB | 8 GB or more |
| GPU | DirectX 11 capable | DirectX 12 capable |
| Storage | 500 MB free | 2 GB free |
| Network | Required for AI and collaboration | Broadband, low latency |

## Recipes

### Recipe 1: Open a project folder and set the workspace

Load an existing codebase as a working workspace.

1. Press `Ctrl+,` to open Settings, confirm your theme and font.
2. Choose `File > Open Folder` and pick your repository root.
3. Use `Ctrl+P` to jump to a file by fuzzy name.
4. Press `Ctrl+Shift+E` to browse the project tree in the left dock.

**Gotcha:** Opening a single file instead of the folder disables project-wide search and language server indexing.

### Recipe 2: Configure a language server for a project

Get diagnostics and completions running for your language.

1. Open `Ctrl+,` and search for "language servers".
2. Add the entry for your language (for example `rust-analyzer` or `typescript-language-server`).
3. Restart Zed so the server extension loads.
4. Open a source file and check the status bar for the server indicator.
​
**Gotcha:** A language server that is not on your `PATH` will silently fail to start; verify with a terminal launch first.

### Recipe 3: Invoke the AI assistant on a selection

Ask the inline assistant to explain or rewrite a code block.

1. Select the lines you want to work on in the editor.
2. Press `Ctrl+Enter` to open the assistant prompt.
3. Type your instruction, such as "refactor this into a helper function".
4. Review the diff preview and accept or reject the change.

**Gotcha:** The assistant only sees the selected range plus open buffers, so include related files in the selection if context matters.

### Recipe 4: Start a multiplayer session on a buffer

Share a live editing session with a collaborator.

1. Open the buffer you want to share.
2. Click the collaboration icon in the top-right of the editor.
3. Copy the generated invite link.
4. Send it to your teammate and confirm their cursor appears.

**Gotcha:** Multiplayer buffers require both users to be signed in to the same Zed account organization.

### Recipe 5: Set up a custom keybinding

Remap a frequent action to a shortcut you prefer.

1. Press `Ctrl+Shift+P` and run "Open Keymap".
2. Add a JSON block mapping your key chord to a command name.
3. Save the file; Zed reloads the keymap immediately.
4. Test the shortcut in an editor pane.

**Gotcha:** A chord that collides with a default binding will not override it unless you include the `context` field.

### Recipe 6: Run a task from the terminal panel

Execute build or test commands without leaving the editor.

1. Press `Ctrl+`` ` `` to open the integrated terminal.
2. Run your build or test command as usual.
3. Split the panel with the split button to run a second task.
4. Pin the panel so it stays visible while you edit.

**Gotcha:** The terminal inherits the environment at launch, so new `PATH` entries need a Zed restart.

## FAQ

### How do I update Zed on Windows?
​
Zed checks for updates on launch and shows a prompt in the status bar. You can also run "Check for Updates" from the command palette.

### Can I use my own AI provider key?
​
Yes. Open Settings, find the assistant section, and enter an API key for a supported provider instead of the built-in service.

### Does Zed support Vim keybindings?

Yes. Enable the Vim mode from Settings or the command palette, and the editor switches to modal editing.

### How do I disable telemetry?

Open Settings and turn off the telemetry option. Zed then stops sending usage metrics while keeping crash reporting optional.

## Notes

Zed is a product of Zed Industries. Windows, macOS, and Linux are referenced for platform context only. All trademarks belong to their respective owners. Feature availability may depend on your Zed version and account tier.

<!-- m:87f62a67db -->
