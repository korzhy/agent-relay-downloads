# Agent Relay quick start

[Overview](../README.md) · [Руководство на русском](guide.ru.md) · [Latest release](https://github.com/korzhy/agent-relay-downloads/releases/latest)

## Before you install

- **Windows 10 or 11, x64.** The Relay installer bundles .NET and installs per user without administrator rights.
- **Codex on Windows.** Sign in to the OpenAI desktop app and open Codex. Start your first task from a chat in your project. [OpenAI’s Windows setup guide](https://learn.chatgpt.com/docs/windows/windows-app#download-the-chatgpt-desktop-app)
- **Antigravity CLI (`agy`).** Install it under the same Windows user with a Google account that has model access and available quota. For CLI delegation, you can leave the Antigravity Desktop window closed. [Google’s Antigravity CLI setup](https://antigravity.google/docs/getting-started?tab=cli)
- **A practice repository.** Use a disposable Git repository for your first run so you can inspect and discard trial changes safely.

## Verify the installer

Open the [latest release](https://github.com/korzhy/agent-relay-downloads/releases/latest) and download both `AgentRelaySetup-x64.exe` and `AgentRelaySetup-x64.exe.sha256` from the same release (or use the [direct installer download](https://github.com/korzhy/agent-relay-downloads/releases/latest/download/AgentRelaySetup-x64.exe)).

In File Explorer, open the folder containing both files, type `powershell` in the address bar, press Enter, and run:

```powershell
$expected = ((Get-Content -LiteralPath '.\AgentRelaySetup-x64.exe.sha256' -Raw).Trim() -split '\s+')[0]
$actual = (Get-FileHash -LiteralPath '.\AgentRelaySetup-x64.exe' -Algorithm SHA256).Hash
if ($expected -match '\A[0-9a-f]{64}\z' -and $actual -eq $expected) {
    'SHA-256 matches'
} else {
    'SHA-256 mismatch. Do not run the installer.'
}
```

The installer currently has no Windows publisher signature, so Windows or SmartScreen may show an unknown-publisher prompt. A matching SHA-256 confirms the file matches the checksum published on GitHub, though it does not replace a code-signing certificate.

## Set up and try a task

1. **Install and launch Relay.** Run the verified installer under your regular Windows user (the setup wizard supports 8 languages) and open Agent Relay from Start. Open a fresh Codex chat so Codex loads the installed Relay instructions.
2. **Connect your Google account.** Open **Accounts**, enter a local label, and click **Add account**. Finish the official browser sign-in (`agy`) and activate the account in Relay. Open **Diagnostics** in the header anytime to verify Codex, `agy`, and model readiness.
3. **Choose when to delegate.** Keep **Normal** mode (single executor) for your first run, then pick a threshold in the header:
   - **Off** — disables external execution.
   - **Selective** — only straightforward, mechanical edits.
   - **Balanced** — lets Codex delegate larger, self-contained tasks with clear checks.
   - **Active** — encourages Codex to delegate eligible sub-tasks more often.
4. **Open a new Codex chat in your practice repository.** Ask for a small scoped change with a deterministic check. If Codex reports that Relay needs trust for the folder, review the path and approve trust once. Leave workspace Auto-approve unchecked during the trial.
5. **Retrieve and review the result in the same chat.** When a report is ready, click **Open Codex chat** (or follow **How to review**) and ask Codex to pick up the report, inspect the diff, and run the checks. Details distinguish clipboard copy, Codex receipt, and review start.

For a quick trial, commit three shuffled text files in `samples/` (lowercase names, one per line) and ask Codex:

> Assess whether to use Agent Relay to sort each text file in `samples/` alphabetically. Allow edits only to those files. If you delegate, retrieve the report in this chat and independently check that each list is sorted and contains exactly the same entries as before.

*(Codex may still handle trivial tasks directly if delegation overhead outweighs the work.)*

### Choose Hydrogen’s effort

Relay defaults to **High** (`Hydrogen High`). You can pin **Low**, **Medium**, **High**, or **XHigh** in the header bar, or choose **Auto** so Codex selects **Low**, **Medium**, or **High** per task (defaulting to **High** when unspecified; **XHigh** is always manual). Effort applies to new tasks and controls how deeply Hydrogen works, while the delegation threshold controls when Codex considers handing a task off.

## Connect Codex and Antigravity Desktop

Use the built-in chat bridge whenever you want direct two-way communication between open chats in both apps:

1. Open both **Codex** and **Antigravity Desktop**. In Relay’s header, click **Antigravity chat** (or **Connect Antigravity** on the home screen) and enable the integration.
2. Bind your **Antigravity chat** in the unified pair window — the single search box accepts a chat title, project name, thread/conversation link, or full UUID. Optionally bind a **Codex chat** right below it for reverse messages and replies.
3. Ask an agent to pass a report, reply, or explicit work request (`codex-send-user-request`). When you ask Codex to do work from Antigravity, Relay can verify your original user message separately from the agent’s summary.
4. Track delivery under **Last message**. *Accepted into Codex queue* means the queue received the entry; *Confirmed delivery* verifies it appeared in destination history; replies sent back to Antigravity track their own return delivery status, with a **Check delivery** button for manual re-verification.

![The Antigravity and Codex chat selection and last-message receipt in Relay](../images/chat.en.png)

## Language and theme

Open **Settings → Appearance and language**. **System**, **Light**, and **Dark** themes apply immediately. Click **Change language → Save and restart** to follow your Windows display language or choose any of the eight supported languages: English, Russian, German, Spanish, French, Brazilian Portuguese, Simplified Chinese, and Japanese. Date and number formatting continues to follow your Windows regional settings.

![Display language choices in Agent Relay](../images/language.en.png)

## Paired mode and local data

- **Paired** mode is optional (**Settings → Execution mode → Set up second executor**): configure a second existing standard Windows user and click **Verify access** before **Save**. Both profiles must run the same Relay build and have working `agy` access. Relay requires explicit approval before creating derived working copies of trusted workspaces; once a task finishes, its finished report frees the executor slot for the next task while awaiting review.
- **Local storage:** Settings, workspace trust, handoff tickets, reports, and diagnostics remain on your PC under `%LOCALAPPDATA%\AgentRelay`. Google OAuth credentials managed by Relay are stored in Windows Credential Manager. Only the task brief and declared workspace files are shared with the executor during delegation.

## Update Relay

Open **Settings → Updates** to inspect your current build and run **Check for updates** (available even with background checks disabled). When a release appears, click **Update** in Settings or the header to download, verify SHA-256, install, and restart. If an executor task is active, wait for it to finish and click **Update** again.

To update manually, run the verified latest installer under the same Windows user (if using **Paired** mode, update both profiles to the same build). After updating or repairing integration, open a new Codex chat so Codex picks up refreshed instructions.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Relay cannot find Codex or `agy` | Open **Diagnostics → Readiness**, fix missing tools under the same Windows user running Relay, and click **Refresh data**. Confirm `agy --version` works inside a fresh Codex terminal. |
| Codex never considers a handoff | Open a new chat, verify delegation is not **Off**, confirm workspace trust, and give clear scope and verification steps. If integration is missing, click **Repair Codex integration** in **Diagnostics** and open a new chat. |
| Account cannot run a task | In **Accounts**, verify an active eligible account and quota timestamp. Select the row and click **Refresh quota** if stale, and confirm `agy models` lists the selected model. |
| Chat message stays *Accepted into Codex queue* | Open or focus the bound thread in the **Codex** app so Codex consumes its queue, and confirm your Codex CLI supports the chat queue feature. |
| *Could not verify chat history yet* on receipt | Ensure Antigravity Desktop has opened the bound chat under the same Windows user and isn’t locking the history file, then click **Check delivery** in **Antigravity chat**. |
| Report is ready while Codex is idle | Click **Open Codex chat** (or **How to review**) and ask Codex to pick up the report from Agent Relay. |
| Attempt ended without a validated report | Ask Codex to inspect diagnostics and any retained partial changes before retrying. Version-specific notes live on the [releases page](https://github.com/korzhy/agent-relay-downloads/releases). |

The downloads repository has no public issue tracker yet. When sharing a bug report privately, include your Relay and Windows versions, the failing step, and a short redacted error message (keep account details, local paths, repository contents, and full logs private).
