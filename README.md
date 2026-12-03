<h1><img src="images/agent-relay.png" width="36" height="36" alt="" align="middle"> Agent Relay</h1>

**Keep working in Codex while Gemini handles a separate task — or connect your open Codex and Antigravity Desktop chats directly.** Agent Relay coordinates local execution on Windows 10/11 x64, verifies reports and message delivery, and lets Codex review every change before it enters your repository.

**[Download Agent Relay for Windows](https://github.com/korzhy/agent-relay-downloads/releases/latest/download/AgentRelaySetup-x64.exe)** · Windows 10/11 x64 · .NET included · 8 languages

[Русская версия](README.ru.md) · [English guide](docs/guide.md) · [Руководство на русском](docs/guide.ru.md) · [What’s new (0.5.25)](https://github.com/korzhy/agent-relay-downloads/releases/latest)

## Two ways Agent Relay fits your workflow

1. **Background task delegation (`Codex → Gemini CLI` via `agy`)**
   - **Hand off a complete, checkable piece of work.** While Codex stays on your primary task, Hydrogen can handle an independent piece (for example, adding CSV validation and backward-compatibility checks). Set the threshold to **Balanced** or **Active** so Codex delegates tasks it can verify cleanly.
   - **Pick Hydrogen’s effort.** Relay starts with **High** and lets you pin **Low**, **Medium**, **High**, **XHigh**, or **Auto** per task.
   - **Run two tasks in parallel.** Optional **Paired** mode uses a second Windows user with an isolated working copy so two executors can work simultaneously while Codex reviews each diff before integration. You can leave the Antigravity Desktop window closed during CLI runs.
2. **Direct chat bridge (`Codex ⇄ Antigravity Desktop`)**
   - **Connect a live pair of chats.** Open **Antigravity chat** in the header (or **Connect Antigravity** on the home screen), pick your Antigravity and Codex chats by name, thread/conversation link, or ID, and exchange messages, reports, or requested replies directly.
   - **Follow real delivery status.** Relay separates *queued*, *confirmed delivery* in chat history, and *reply delivery* back to Antigravity instead of relying on clipboard guesswork.

- **Eight languages built in:** English, Russian, German, Spanish, French, Brazilian Portuguese, Simplified Chinese, and Japanese in both the app and installer (**Settings → Appearance and language**).

![Agent Relay 0.5.25 home screen with chat bridge shortcut, accounts, settings, and history](images/overview.en.png)

*Agent Relay 0.5.25 home screen: quick actions for Antigravity chat binding, Gemini accounts, delegation threshold, and history.*

## Updates and help

- **Setup & verification:** [Set up Relay and try a task](docs/guide.md#set-up-and-try-a-task) · [Connect Codex and Antigravity](docs/guide.md#connect-codex-and-antigravity-desktop) · [Verify the installer SHA-256](docs/guide.md#verify-the-installer)
- **Verified updates:** Open **Settings → Updates** for the current build and manual checks. When a release is available, click **Update** to download, verify, and install it cleanly. [Updating Relay](docs/guide.md#update-relay)
- **Built-in Diagnostics:** Open **Diagnostics** in the header to check Codex integration, Antigravity CLI (`agy`), and model readiness. [Troubleshooting](docs/guide.md#troubleshooting)
