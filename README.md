<h1><img src="images/agent-relay.png" width="36" height="36" alt="" align="middle"> Agent Relay</h1>

**A local Windows companion for Codex: hand off bounded tasks to Gemini (`agy`) in the background, rotate Google accounts by quota automatically, and connect live Codex and Antigravity Desktop chats directly.**

**[Download Agent Relay 0.5.25 for Windows](https://github.com/korzhy/agent-relay-downloads/releases/latest/download/AgentRelaySetup-x64.exe)** · Windows 10/11 x64 · .NET included · Per-user install (no admin rights) · 8 languages

[Русская версия](README.ru.md) · [Quick start guide](docs/guide.md) · [Руководство на русском](docs/guide.ru.md) · [Verify SHA-256](docs/guide.md#verify-the-installer) · [Release notes (`v0.5.25`)](https://github.com/korzhy/agent-relay-downloads/releases/latest)

---

## Why Agent Relay exists

When you work in **Codex** on a complex feature or bug fix, plenty of bounded side-tasks pop up along the way: add validation and unit tests, polish UI styling, refactor a self-contained module, or ask another agent for a quick second pair of eyes.

Doing that manually—switching windows, copying prompts and diffs back and forth, watching Gemini prompt quotas run out, or wondering whether a pasted message ever arrived—breaks focus. **Agent Relay automates the handoff loop on your own PC while keeping you and Codex in charge** of architecture, verification, and final integration.

---

## Visual tour

### 1. Home screen: everything within reach

![Agent Relay 0.5.25 home screen with live quota chip, delegation threshold, Hydrogen effort, and quick actions](images/overview.en.png)

From the first launch, the top bar and home cards show you exactly what is ready and what comes next:
- **Live active account & quota** (`5h` five-hour and `7d` weekly windows) right in the header.
- **Delegation threshold** (**Off**, **Selective**, **Balanced**, **Active**) — how eagerly Codex delegates self-contained, testable work to Gemini.
- **Hydrogen reasoning effort** (**Auto**, **Low**, **Medium**, **High**, **XHigh**) — pin a depth level or pick **Auto** so Codex adapts per task.
- **One-click shortcuts** to connect **Antigravity chat**, manage **Accounts**, check **Diagnostics**, inspect **History**, or tune **Settings**.

---

### 2. Background task delegation (`Codex → Gemini CLI`)

![Agent Relay 0.5.25 showing a background task alongside a completed report ready for Codex review](images/report-ready.en.png)

While you stay in Codex fixing your main issue, Relay launches `agy` in the background (you can leave the Antigravity Desktop window completely closed) and tracks the whole 5-step lifecycle:

1. **Codex decision** → **2. Gemini execution** → **3. Report validation** → **4. Codex review** → **5. Integration**

- **Two clear status cards side by side:** *Codex · Orchestrator* shows what the originating chat is waiting for; *Gemini · Executor* tracks live activity and validates the generated report.
- **One-click return for review:** When the executor finishes with verified checks, click **Open Codex chat** right on the banner to jump back to the exact chat that started the task and inspect the diff before accepting anything.
- **No silent fake passes:** Relay checks report schemas, touched paths, and recorded command results; a timed-out or stopped run retains diagnostics instead of pretending it succeeded.

---

### 3. Direct chat bridge (`Codex ⇄ Antigravity Desktop`)

![Agent Relay 0.5.25 unified Antigravity and Codex chat binding window with confirmed delivery receipt](images/chat.en.png)

When you do not want a full background runner and just want your open **Codex** and **Antigravity Desktop** chats to talk directly:
- **Both chats in one window:** Click **Antigravity chat** in the header (or **Connect Antigravity** on the home screen), bind your Antigravity chat, and optionally bind a Codex chat right below it for reverse messages and replies.
- **Single smart search box:** Find a chat by title, project name, link (`codex://threads/...`, `antigravity://conversations/...`, HTTP URL), or full UUID—no mode toggles needed.
- **Honest delivery receipts:** Under **Last message**, Relay distinguishes *Accepted into Codex queue* (`queued`), *Confirmed delivery* (checked against actual chat history), *Reply delivered*, or *Could not verify chat history yet* (with a manual **Check delivery** button).
- **Verified work requests (`0.5.25`):** When you ask Codex to perform work directly from Antigravity, Relay can verify your original user message separately from the agent's summary (`antigravity codex-send-user-request`).

---

### 4. Multiple Google accounts & automatic quota rotation

![Agent Relay 0.5.25 Accounts window with 5-hour and 7-day quota pills and rotation threshold](images/accounts.en.png)

Heavy coding sessions burn through single-account prompt limits quickly. In **Accounts**:
- Connect multiple Google accounts (`PRO`, `ULTRA`, etc.) via official `agy` browser sign-in—no credential scraping or third-party account imports.
- See remaining `5h` and `7d` capacities at a glance and set a **Rotation threshold %** (default `10%`).
- If an account approaches the threshold or hits rate limits mid-workflow, Relay rotates cleanly to the best eligible backup account and keeps the task moving.

---

### 5. Settings, Paired mode, themes & 8 languages

![Agent Relay 0.5.25 Settings in Light theme with Paired mode, themes, language, Antigravity connection, and updates](images/settings.en.png)

![Display language selector supporting 8 languages plus Windows system language](images/language.en.png)

- **Paired mode (2 parallel executors):** Switch **Execution mode** from **Normal** to **Paired**, connect a second standard Windows account, and let two executors work simultaneously on isolated copies of the repository while Codex integrates results one by one.
- **Themes without restart:** Switch instantly between **System**, **Light**, and **Dark** themes.
- **8 built-in languages:** **English**, **Русский**, **Deutsch**, **Español**, **Français**, **Português (Brasil)**, **简体中文**, and **日本語** in both the app and setup wizard (or follow Windows automatically). Regional date and number formatting still respects your Windows locale.
- **Safe updates:** Built-in updater checks GitHub Releases (`korzhy/agent-relay-downloads`), displays the release, and verifies SHA-256 checksums twice before running a silent update.

---

## Security, privacy & control

- **100% local on your PC:** No cloud backend, no telemetry, no remote sync. Handoffs, local experience lessons, and logs stay under `%LOCALAPPDATA%\AgentRelay`, and Google OAuth tokens stay in **Windows Credential Manager**.
- **Explicit folder trust:** Before editing a workspace for the first time, Relay asks Codex/you for one-time consent on that exact path (optional **Auto-approve** is off by default).
- **Scoped file-tool protection:** Command-free guarded tasks run in isolated file copies and block undeclared edits outside allowed paths.
- **Codex never runs behind your back:** Relay notifies you and prepares the review prompt—it never launches `codex.exe` secretly or forces merges into your branch.

---

## Start in 2 minutes

1. **Install:** Download [`AgentRelaySetup-x64.exe`](https://github.com/korzhy/agent-relay-downloads/releases/latest/download/AgentRelaySetup-x64.exe) (optional: [verify SHA-256](docs/guide.md#verify-the-installer)) and run it as your normal Windows user—`.NET` is bundled and the setup configures Codex instructions automatically.
2. **Sign in:** Open Agent Relay → **Accounts** → **Add account**, give it a label, and sign in with Google via `agy`.
3. **Check readiness:** Click **Diagnostics** in the header if anything is missing (`Codex`, `agy --version`, or models).
4. **Work normally in Codex** (or click **Antigravity chat** to link two open chats right away). Open a fresh Codex chat after installation so it picks up the new Relay tools and guidance.

For the full walkthrough, troubleshooting table, and first practice task, read the **[Quick start guide](docs/guide.md)** (or **[Руководство на русском](docs/guide.ru.md)**).
