# Claude Deck

**Remote control for Claude Code from your phone, tablet or browser.** Your Claude Code sessions run on your Mac (Windows is experimental), and Claude Deck lets you reach them from anywhere: start them, talk to Claude, approve tools, review code changes and get notified when something needs you.

This repository holds the **installation packages** and this guide. Downloads: [Releases](https://github.com/oonnddrraass/claude-deck-releases/releases).

> **Status: beta.** On the Mac, Deck is in daily use. **Windows is experimental** – installation and day-to-day use have not been verified on a real machine yet; feedback is welcome in [Issues](https://github.com/oonnddrraass/claude-deck-releases/issues).
>
> **Language:** the app is available in **English** and **Czech** – switch in **Settings › Appearance › Language**. A fresh install follows your system language (Czech → Czech, otherwise English).

## Contents

- [What Claude Deck does](#what-claude-deck-does)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Install on macOS](#install-on-macos)
- [Install on Windows (beta)](#install-on-windows-beta)
- [Access from your phone with Tailscale](#access-from-your-phone-with-tailscale)
- [Pairing devices](#pairing-devices)
- [Updates](#updates)
- [Security and privacy](#security-and-privacy)
- [Where the data lives](#where-the-data-lives)
- [Uninstall](#uninstall)
- [Troubleshooting](#troubleshooting)

## What Claude Deck does

- **Sessions from anywhere** – start Claude Code sessions in your projects, chat with Claude, send photos, files and videos, and pick up older conversations. Each session can run in its own git worktree, so several can work in parallel.
- **Approvals** – tool permission requests, questions and plans are answered with one tap; a `git push` always needs your confirmation.
- **Notifications** – push notifications on iPhone, iPad and in the browser when Claude finishes or waits for you, plus a dot and a sound in the open app.
- **Code at a glance** – Changes (diff), Files, Terminal and a Preview of the session's dev server; pull request and CI status, review comments, automatic fixes for failing CI.
- **Organisation** – groups, colours, child sessions, full-text search across conversations, templates, scheduled and recurring tasks.
- **Claude Code settings** – MCP servers (sign-in, disabling), permission rules, CLAUDE.md and memory, hooks, model choice.
- **Usage** – token usage per session, a `/context`-style breakdown of the context window, the estimated session cost and the subscription's 5-hour window.
- **Big screens** – on a computer, sessions side by side in columns and panes, keyboard shortcuts, a ⌘K palette.
- **Simulator** – a live, controllable preview of the iOS Simulator (Mac), Android emulators and real Android phones (over `adb`, Mac and Windows) right in the session that uses it.

The full manual is inside the app under **Info**.

## How it works

```
 iPhone / iPad / browser                      your Mac (or PC)
 ┌──────────────────────┐   Tailscale    ┌──────────────────────────────────────┐
 │  Claude Deck (PWA)   │ ─────────────▶ │  tailscale serve  →  127.0.0.1:4317   │
 └──────────────────────┘   (HTTPS,      │  Claude Deck server                    │
                            your own     │   └─ Claude Agent SDK → Claude Code    │
                            tailnet)     │        (your Claude subscription)      │
                                         └──────────────────────────────────────┘
```

- The **Claude Deck server** runs on your computer as a background service (launchd on the Mac, a scheduled task on Windows). It runs sessions through the **Claude Agent SDK** – the same Claude Code you use in the terminal, with the same settings, MCP servers and CLAUDE.md.
- Claude works through your **Claude subscription** (Pro or Max) and your Claude Code sign-in, **never through an API key**. Deck deliberately ignores API keys in the environment, so nothing is billed per token.
- The server listens **only on `127.0.0.1`**. Your phone reaches it through **Tailscale** (a private network between your devices), never from the public internet.
- The app is a **PWA** – a web app you add to your iPhone's home screen. Nothing to install from the App Store.
- Each device is **paired** once with a six-digit code that can only be created on the computer itself.

## Requirements

| | |
|---|---|
| **Computer** | macOS (Apple Silicon or Intel), or Windows 10/11 x64 (beta) |
| **Node.js 22+** | Mac: [nodejs.org](https://nodejs.org) or `brew install node`; Windows: `winget install OpenJS.NodeJS.LTS` (the **x64** build) |
| **Claude Code** | installed and **signed in to your subscription** – run `claude` once and sign in |
| **Tailscale** | on the computer and on your phone, same account – [tailscale.com](https://tailscale.com/download) |
| **Git** | for working with repositories (Windows: `winget install Git.Git`) |

Optional tools (Deck runs without them; only the related feature is missing):

| Tool | Used for |
|---|---|
| `tmux` (Mac: `brew install tmux`) | the **Terminal** tab on the Mac |
| `ffmpeg` (`brew install ffmpeg`, `winget install Gyan.FFmpeg`) | key frames from attached videos |
| `gh` / `glab` / `az` (signed in) | PR / MR status, CI and comments (GitHub / GitLab / Azure DevOps) |
| Xcode | iOS Simulator (Mac only) |
| Android SDK (`adb`, emulator – e.g. from Android Studio) | Android emulators and phones in the Simulator |

## Install on macOS

In Terminal:

```sh
curl -fsSL https://github.com/oonnddrraass/claude-deck-releases/releases/latest/download/install.sh | sh
```

The script:

1. checks macOS and Node.js 22+,
2. downloads the latest version for your Mac and verifies its checksum (`SHA256SUMS`),
3. installs it into `~/Library/Application Support/Claude Deck/app`,
4. starts Claude Deck as a service (it starts at login and restarts after a crash),
5. prints a **pairing code**.

A specific version: `curl -fsSL …/install.sh | sh -s -- 1.0.0-beta.3`. Running the script again repairs or updates the installation.

Then open `http://127.0.0.1:4317` in a browser on the Mac, enter the code and continue with [access from your phone](#access-from-your-phone-with-tailscale).

Deck keeps the Mac awake while a session is working. With the lid closed on battery power the Mac will still sleep.

## Install on Windows (beta)

In PowerShell (**not** as administrator):

```powershell
irm https://github.com/oonnddrraass/claude-deck-releases/releases/latest/download/install.ps1 | iex
```

The script checks Node.js 22+ (x64), downloads the latest Windows version, verifies its checksum, installs it into `%LOCALAPPDATA%\Claude Deck\app`, registers a scheduled task **"Claude Deck"** (starts at login, runs hidden) and prints a pairing code.

- A specific version: `& ([scriptblock]::Create((irm …/install.ps1))) -Version 1.0.0-beta.3`
- On Windows on ARM (e.g. Parallels on an Apple Silicon Mac) install the **x64** Node.js – the package is x64 only and runs under emulation.
- Optionally PowerShell 7 (`winget install Microsoft.PowerShell`) – the Terminal tab then uses it instead of Windows PowerShell 5.1.

Then open `http://127.0.0.1:4317`, enter the code and continue with access from your phone (below, same as on the Mac).

## Access from your phone with Tailscale

Once, in the [Tailscale admin console](https://login.tailscale.com/admin/dns) → **DNS**, turn on **MagicDNS** and **HTTPS Certificates**. Then on the computer:

```sh
tailscale serve --bg --https=443  http://127.0.0.1:4317   # Claude Deck
tailscale serve --bg --https=8443 http://127.0.0.1:4318   # Preview tab (optional)
```

`tailscale serve status` shows Deck's address – it looks like `https://<computer-name>.<tailnet>.ts.net`. The rules survive restarts.

**On iPhone / iPad:**

1. Open the address in Safari.
2. **Share → Add to Home Screen** and open the app from the home screen (push notifications only work there).
3. Pair it with a code (see below) and allow notifications.

**Recommended – lock Deck to your identity.** Add your Tailscale login to `config.json` in the data folder (see [Where the data lives](#where-the-data-lives)):

```json
{ "tailscaleLogin": "your-login@example.com" }
```

`tailscale status --json` shows your login (the `LoginName` field). Deck then accepts only requests from you that come through `tailscale serve` – so on the computer itself open it at `https://….ts.net` too. Restart Deck after changing `config.json`.

> **Never use `tailscale funnel`.** Claude Deck has a terminal and access to your files – it must not be on the public internet.

## Pairing devices

Every device (phone, tablet, another browser) is paired with a six-digit code valid for 5 minutes. Codes can be created **only on the computer**:

```sh
# Mac
node "$HOME/Library/Application Support/Claude Deck/app/current/server/dist/pair.js"
```

```powershell
# Windows
node "$env:LOCALAPPDATA\Claude Deck\app\current\server\dist\pair.js"
```

An app added to the iPhone home screen has its own storage – enter the code there, not in Safari. After 5 wrong codes in a row, pairing is blocked for 15 minutes. Paired devices are managed in **Settings › Devices**.

## Updates

Deck checks for new versions on its own (at start and then every 6 hours) and shows them in **Settings › About** and as a news item. **Update** downloads the new version, verifies its checksum and installs it as soon as no session is working. It backs up the database first; if the new version fails to start, Deck rolls back to the previous one by itself.

You can also repair or update the installation at any time by running the install command again.

## Security and privacy

- **No Claude Deck cloud.** Everything runs on your computer; your data stays on your devices, apart from Claude Code talking to Anthropic (just as in the terminal) and push notifications, which travel encrypted through the Apple / Google / Mozilla push services.
- **Your network only.** The server listens on `127.0.0.1`; from outside only through Tailscale. With `tailscaleLogin`, only for your identity.
- **Local pairing.** Pairing codes are created only on the computer; each device gets its own token, which you can revoke in Settings at any time.
- **You approve pushes** – Claude in Deck cannot `git push` without your confirmation.
- **Verified packages.** The installer and the updater check each package's SHA-256 against the release's `SHA256SUMS`.
- Claude has the same permissions on your computer as in the terminal – manage them with Claude Code's permission rules (in Deck: **Settings › Allowed rules** and session ⋯ › **Project rules**).

## Where the data lives

| | Mac | Windows |
|---|---|---|
| Data (database, settings, attachments) | `~/Library/Application Support/Claude Deck/` | `%LOCALAPPDATA%\Claude Deck\` |
| Application | `…/Claude Deck/app/current` | `%LOCALAPPDATA%\Claude Deck\app\current` |
| Server settings | `…/Claude Deck/config.json` | `%LOCALAPPDATA%\Claude Deck\config.json` |
| Log | `~/Library/Logs/Claude Deck/server.log` | `%LOCALAPPDATA%\Claude Deck\Logs\server.log` |

The conversations themselves are stored by Claude Code as usual in `~/.claude/projects/`. Size and clean-up of attachments: **Settings › Mac** (on Windows **Computer**) **› Claude Deck data**.

The most important `config.json` keys (restart Deck after a change):

| Key | Default | Meaning |
|---|---|---|
| `port` | `4317` | server port (always `127.0.0.1` only) |
| `roots` | `["~/Projects"]` | folders where sessions can be started and files browsed |
| `tailscaleLogin` | `null` | your Tailscale login – locks access to your identity |
| `idleMinutes` | `30` | idle time after which a session's process sleeps (the conversation stays) |
| `attachmentMaxMb` | `500` | maximum size of one attachment |

## Uninstall

Removes the service; data and settings stay:

```sh
# Mac
"$HOME/Library/Application Support/Claude Deck/app/current/scripts/service/uninstall.sh"
```

```powershell
# Windows
powershell -ExecutionPolicy Bypass -File "$env:LOCALAPPDATA\Claude Deck\app\current\scripts\service-windows\uninstall.ps1"
```

To remove everything including data, then delete the data folder from the table above (on the Mac also `~/Library/Logs/Claude Deck`) and the serve rules with `tailscale serve --https=443 off` and `tailscale serve --https=8443 off`.

## Troubleshooting

| Symptom | What to try |
|---|---|
| The app says the Mac is unreachable | Is the computer awake? Is Tailscale running on both devices? Does `tailscale serve status` show the 443 rule? Check the log. |
| Sessions report a sign-in error | Run `claude` in a terminal and sign in to your subscription again. |
| Every request ends with 401 | `tailscaleLogin` does not match your login, or you open Deck outside `https://….ts.net`. |
| "Too many wrong attempts" when pairing | Wait 15 minutes and create a new code. |
| No notifications | On iPhone only in the home-screen app; check **Settings › Notifications** and send a test notification. |
| Terminal does not open (Mac) | `tmux` is missing: `brew install tmux`. |
| Preview does not load on the phone | The `tailscale serve --bg --https=8443 http://127.0.0.1:4318` rule is missing. |
| An update failed | **Settings › About** shows the reason; running the install command again repairs the installation. |
| Tailscale does not work alongside a corporate VPN | A VPN that routes all traffic through itself cuts Tailscale off – it needs an exception for Tailscale. |

Something not working? Open an [Issue](https://github.com/oonnddrraass/claude-deck-releases/issues) with the version (**Settings › About**), your system and the end of the log.
