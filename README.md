<p align="center">
  <img src="images/agent-relay.png" alt="Agent Relay" width="76">
</p>

<h1 align="center">Agent Relay</h1>

<p align="center">
  <strong>Delegate bounded tasks to Gemini in the background and link live Codex ⇄ Antigravity chats on Windows.</strong><br>
  <sub>English | <a href="README.ru.md">Русский</a></sub>
</p>

<p align="center">
  <a href="https://korzhy.github.io/agent-relay-downloads/"><strong>Open Visual Showcase (GitHub Pages)</strong></a> ·
  <a href="https://github.com/korzhy/agent-relay-downloads/releases/download/v0.5.27/AgentRelaySetup-x64.exe"><strong>Download v0.5.27 (.exe)</strong></a> ·
  <a href="docs/guide.md"><strong>Quick Start &amp; SHA-256</strong></a> ·
  <a href="https://github.com/korzhy/agent-relay-downloads/releases/tag/v0.5.27">v0.5.27 Release</a>
</p>

---

Agent Relay is a local Windows 10/11 x64 companion for Codex. It gives you two workflows on one clean **Home** screen while keeping Codex and your codebase in charge:

![Agent Relay 0.5.27 Home screen (synthetic sample profile)](images/overview.en.png)
*`v0.5.27` Home screen with inline **Chat bridge**, **Delegation**, and the 3-item header with active-work dot and review-queue counter (synthetic sample profile — zero real accounts or emails).*

## Two workflows

1. **Background delegation (`Codex -> agy`)** — Hand off self-contained sub-tasks to `agy` while you work in Codex (Antigravity Desktop does not need to stay open; requires an eligible **PRO or ULTRA** plan). Relay tracks each attempt through five stages, refreshes active-account `5h` / `7d` quota data before launch (checking eligible backups if needed), and leaves the report ready for independent verification of diffs and tests in Codex. → [Set up & try a practice task](docs/guide.md#set-up-and-try-a-task)
2. **Direct chat bridge (`Codex <-> Antigravity Desktop`)** — Bind an Antigravity chat for `Codex -> Antigravity`, and also bind Codex for `Antigravity -> Codex` and replies. Powered locally by `codex app-server` (without a separate console window) and Relay’s component inside Antigravity Desktop, Relay verifies delivery against target chat history and saves oversized Codex replies to local Markdown, delivering the file path that opens on the same PC (`0.5.26+`). → [Connect Codex and Antigravity Desktop](docs/guide.md#connect-codex-and-antigravity-desktop)

## What’s new in 0.5.27

- **3-item header & calmer Home:** Three permanent nav buttons sit up top (**Tasks & reports**, **Diagnostics**, **Settings**, plus an update action when available). On **Tasks & reports**, the dot shows confirmed active Hydrogen work and the counter shows how many reports await review.
- **Inline adaptive chat bridge:** Configure and search Antigravity and Codex chats by title, project, link, or UUID directly on Home.
- **Browser-first account sign-in:** **Add account** launches browser sign-in through `agy` when supported by your installed CLI; **Add with code** remains a separate option.
- **Persistent UI zoom & localization:** Adjust scale across all Relay windows with `Ctrl +`, `Ctrl -`, and `Ctrl 0`; switch System/Light/Dark themes and 8 languages across app and installer.

## Requirements, control & data boundaries

- **System & install:** Windows 10/11 x64, per-user installer (`AgentRelaySetup-x64.exe`, `.NET 8` bundled, no administrator rights required).
- **Explicit trust:** Folder trust is required before running `agy` (or may already be granted via Auto-approve); Codex inspects code changes and decides whether to integrate them.
- **Local storage vs. model providers:** Relay has no cloud backend or telemetry server: local diagnostics and settings live in `%LOCALAPPDATA%\AgentRelay`, project task files in `.agent-relay`, and Google OAuth tokens in Windows Credential Manager. Prompts, files read by `agy`, and messages from linked chats may be processed by model providers as used.
- **Verification:** The installer is currently unsigned (Windows SmartScreen may prompt). Every release includes a `.sha256` checksum matching the published installer, and built-in updates verify SHA-256 twice. → [Full setup, SHA-256 verification & screenshots](docs/guide.md#verify-the-installer)
