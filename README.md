<p align="center"><img src="icon.png" width="88" alt=""></p>
<h1 align="center">AETRON Code Desktop</h1>
<p align="center">Explore a codebase, make changes and review the diff in a single desktop workspace.</p>
<p align="center"><a href="https://github.com/aetronai/aetron-code-desktop/releases/latest"><strong>Download</strong></a> · <a href="CHANGELOG.md">What’s new</a></p>

## Install 0.1.2

| Platform | Download | Installation |
| --- | --- | --- |
| macOS · Apple Silicon | [Download DMG](https://github.com/aetronai/aetron-code-desktop/releases/download/v0.1.2/aetron-code-desktop-0.1.2-arm64.dmg) | Open the disk image and drag **AETRON Code** into Applications. |
| Windows · x64 | [Download EXE](https://github.com/aetronai/aetron-code-desktop/releases/download/v0.1.2/AETRON-Code-Setup-0.1.2.exe) | Run the installer for your Windows account. This build is unsigned. |

**Intel Mac?** Use the [0.1.1 universal build](https://github.com/aetronai/aetron-code-desktop/releases/tag/v0.1.1). Version 0.1.2 requires Apple Silicon on macOS.

Already installed on a supported device? Open **Settings → Updates → Check for updates**. The app checks for new versions automatically. You choose when to download and restart.

## Your first project

1. Open **Settings → Providers**. Connect AETRON Router or use your own OpenAI, Anthropic or DeepSeek API key. Choose a model.
2. Press **⌘O** on Mac or **Ctrl+O** on Windows and select a project folder. **Local** starts in your home folder.
3. Start in **Read only** and ask a question about the project.

> Trace a request from the first route handler to the database. Link to the relevant files and show me one test that covers this path.

Open a file link beside the chat. When you're ready to make changes, switch to **Ask for approval** and request a small patch. Review the proposed commands and the resulting diff.

## Working with the agent

| Task | How to do it |
| --- | --- |
| Find a file or an earlier conversation | Press **⌘K** or **Ctrl+K**. Search by chat title, file name or file contents. |
| Try two approaches | Fork a chat to keep the conversation. Both chats share files. Use a separate Git worktree to isolate edits. |
| Check a UI change | Open the built-in browser beside the chat and ask the agent to reproduce the issue. |
| Run a longer task | Define a goal, a round limit and a check for success. Keep the app open while the task runs. |
| Reuse a workflow | Save instructions as a skill or connect an MCP server in Settings. |

## Access and data

The selected model provider receives your prompts and any project context included in the request. Web search sends queries to DuckDuckGo or your configured SearXNG server. You can turn search off in Settings.

On Windows, shell commands run with your account's permissions. Review commands before approving them. Inspect exported chats before sharing them, since the ZIP can contain files, screenshots and tool output.

## Downloads and support

This repository hosts desktop installers and update files. Choose the DMG or EXE above for a fresh install. The [release page](https://github.com/aetronai/aetron-code-desktop/releases/tag/v0.1.2) also includes SHA-256 checksums.

[Report a problem](https://github.com/aetronai/aetron-code-desktop/issues/new) with your OS, app version and steps to reproduce. Remove keys and private project details from logs.
