# AETRON Code Desktop 0.1.2

Changes since [0.1.1](https://github.com/aetronai/aetron-code-desktop/releases/tag/v0.1.1).

You can now open files and review changes beside the chat, test a page in the built-in browser and give longer tasks a way to check their own results.

## Before you update

- **macOS** now ships for **Apple Silicon only**. Intel Mac users should stay on the [0.1.1 universal build](https://github.com/aetronai/aetron-code-desktop/releases/tag/v0.1.1).
- **Windows x64** uses a per-user installer. The EXE is unsigned.
- **Web search** is independent of the chat model. If search was enabled, it now uses DuckDuckGo. If it was off, it stays off. You can switch to your own SearXNG server in Settings.

## Projects and code review

- Open a file from a reply to edit code, preview Markdown or inspect changes alongside the conversation.
- Search chats and project files with **⌘K** or **Ctrl+K**. Drop attachments anywhere in the window.
- Review a branch, GitHub pull request or GitLab merge request by line. Use a separate Git worktree to keep changes apart.
- Open the built-in browser to inspect a page, select elements and test interactions. Desktop tools can also work with other applications when you grant access.

## Chats and longer tasks

- Queue and edit follow-up messages while the agent works. Stop returns waiting messages to the composer.
- Fork a conversation, bookmark a turn or export a chat with its attachments. Forks share the project folder.
- Set goals with limits and acceptance checks, schedule repeated work and split tasks among agents. Project memory retains useful context across chats.
- Use `/compact` to summarize older messages and inspect the summary in the conversation.
- Switch access modes during a task. **Approve for me** handles routine edits and commands in the working folder and asks about protected paths or access beyond the project.

## Reliability

- Interrupted requests and temporary provider errors can retry even after a response has started. An exhausted quota stops retries.
- File links resolve in the active project after switching folders. Failed file searches now show the reason.
- Copy buttons report success only after writing to the clipboard. On macOS, the first click in an inactive window now takes effect.

To update on Apple Silicon or Windows x64, open **Settings → Updates → Check for updates** or [download the installer](https://github.com/aetronai/aetron-code-desktop/releases/tag/v0.1.2).
