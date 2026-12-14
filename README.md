# Claude Deck

**Remote control for Claude Code from your phone, tablet or browser.** Your Claude Code sessions run on your Mac (Windows is experimental), and Claude Deck lets you reach them from anywhere: start them, talk to Claude, approve tools, review code changes and get notified when something needs you.

This repository holds the **installation packages** and this guide. Downloads: [Releases](https://github.com/oonnddrraass/claude-deck-releases/releases).

> **Status: beta.** On the Mac, Deck is in daily use. **Windows is experimental** – it is being tested on real computers now; feedback is welcome in [Issues](https://github.com/oonnddrraass/claude-deck-releases/issues).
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
- **Sign in to Claude from Deck** – if Claude Code on the computer is not signed in, Deck says so and lets you sign in from the app, even from your phone.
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
| **Claude Code** | installed and **signed in to your subscription** on the command line (`claude auth login`; the Claude desktop app's sign-in does not count) – or sign in later from Deck |
| **Tailscale** (optional) | only to use Deck from your phone or tablet – on the computer and on the phone, same account – [tailscale.com](https://tailscale.com/download). Without it you use Deck in a browser on the computer. |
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

A specific version: `curl -fsSL …/install.sh | sh -s -- 1.0.0-beta.6`. Running the script again repairs or updates the installation.

Then open `http://127.0.0.1:4317` in a browser on the Mac, enter the code (the pairing screen also shows the command for a new code) and continue with [access from your phone](#access-from-your-phone-with-tailscale).

Deck keeps the Mac awake while a session is working. With the lid closed on battery power the Mac will still sleep.

## Install on Windows (beta)

> Windows support is new and still being verified on real computers. Please report anything that does not work for you.

### Requirements

- **Windows 11** (Windows 10 should work) on x64, a normal user account – no administrator rights needed (only to install for all users of the computer).
- **Node.js 22 or newer, x64** – `winget install OpenJS.NodeJS.LTS`
- **Git for Windows** – `winget install Git.Git`
- **Claude Code, signed in on the command line with your Claude subscription.** Install it, then run `claude auth login` in a terminal and check with `claude auth status` (it must say `"loggedIn": true`). Signing in to the Claude desktop app is separate and does not count, and neither does an API key (`ANTHROPIC_API_KEY`): Deck runs Claude Code with your subscription login only.
- **Optional: Tailscale**, only if you want to use Deck from your phone – https://tailscale.com/download/windows. Without it you use Deck in a browser on this PC; you can add phone access later in Deck's **Settings › Devices › Phone access**.

### Install

1. Download **`ClaudeDeck-Setup-1.0.0-beta.6.exe`** from the [latest release](https://github.com/oonnddrraass/claude-deck-releases/releases/latest) and run it.
2. The installer is not signed yet, so Windows SmartScreen may say *“Windows protected your PC”*: click **More info** › **Run anyway**. (You can check the file against `SHA256SUMS` in the release: `Get-FileHash .\ClaudeDeck-Setup-1.0.0-beta.6.exe`.)
3. The wizard:
   - **Prerequisites** – checks Node.js, Git and Claude Code (including whether it is signed in), with download links and a **Sign in to Claude Code** button that opens `claude auth login`. **Check again** after installing something. **Phone access (optional)** shows whether Tailscale is installed; **Enable access from my phone** is on when it is.
   - **Project folders** – the folders Deck may start sessions in. Choose the folder that holds your projects (for example `C:\Users\you\source\repos`), not each project on its own. Under the list the wizard says how many git repositories the selected folder contains. If you pick a single project, it offers the folder above it; it asks before adding a whole drive, your user folder, Windows or Program Files; a folder inside one already listed is not added twice. You can change the folders later in Deck's Settings.
   - Optionally **Start Claude Deck when I sign in to Windows** (on by default) and a desktop shortcut.
   - **Finish** – Deck starts and the wizard shows a **pairing code**. Open Deck in a browser on this PC (http://127.0.0.1:4317) and click **Pair this browser** (you confirm it in a window on the PC), or enter the code – on your phone (through Tailscale) too.
   - If a step fails, Setup offers **Retry** and shows the whole error on its last page, with the command to finish the step by hand. Logs: `%LOCALAPPDATA%\Claude Deck\Logs\setup.log` and Setup's own log in `%TEMP%` (`Setup Log <date> #<n>.txt`) – please attach both to a bug report.

At the start Setup asks **Install for me only** (the default) or **Install for all users**:

| | For me only | For all users |
|---|---|---|
| App | `%LOCALAPPDATA%\Claude Deck\app` | `C:\Program Files\Claude Deck` |
| Administrator rights | not needed | needed to install and uninstall |
| Data, settings, paired devices, logs | `%LOCALAPPDATA%\Claude Deck` | the same – separate for every user |
| Updates from **Settings › About** (also from the phone) | yes, no prompt | yes, no prompt – a Windows system task installs them |

Choose *all users* when your company only allows programs from `Program Files` (AppLocker and similar), or for one installation on a shared computer. With an install for all users, every other user who wants Deck starts **Claude Deck** from the Start menu once: Deck sets itself up for them (their own background task, data and port) and starts. When Deck is updated, other signed-in users get the new version the next time their Deck starts.

How updates for all users stay safe: the system task takes no input from users – it only installs the newest release of the official releases repository, only a version newer than the installed one, after checking it against the release's `SHA256SUMS`, and it can only roll back its own update within minutes. Users can start the task but not change it.

### Using Deck on Windows

- A **Claude Deck icon in the notification area** (next to the clock) shows whether Deck is running: orange = running, grey = stopped, a yellow badge = Claude Code is not signed in (sessions will fail until you sign in; the menu has **Sign in to Claude Code**).
- Right-click the icon for: **Open Claude Deck**, **New pairing code** (the code and a QR code your phone camera opens Deck with), **Restart**, **Stop Claude Deck** / **Start Claude Deck**, **Start at logon**, **Open log folder**, **Settings**.
- **Claude Deck** in the Start menu starts Deck if it is not running and opens it in your browser.
- Logs: `%LOCALAPPDATA%\Claude Deck\Logs\server.log` (the server) and `setup.log` (the installer).
- **Settings › Devices › Phone access** turns phone access on or off; when on it shows whether Tailscale is installed and connected, links the download, and lets you allow only your own Tailscale account (set it from your phone, through Tailscale).

### Uninstall

**Settings › Apps › Installed apps › Claude Deck › Uninstall.** It stops Deck completely (the tray icon, the background task and the server, including one left over from an earlier installation), removes the background task, the tray icon and the app folder, and asks whether to keep your data (sessions, paired devices, settings) for a later installation. If a process cannot be stopped, it says which one, and the uninstall log in `%LOCALAPPDATA%\Claude Deck\Logs\setup.log` lists each step. An installation for all users is uninstalled by an administrator; it stops Deck for every user and removes it for everyone, but deletes the data of the uninstalling account only (if asked to).

### Silent install (IT / scripts)

```powershell
.\ClaudeDeck-Setup-1.0.0-beta.6.exe /VERYSILENT /SUPPRESSMSGBOXES /ROOTS="C:\src;D:\work" /AUTOSTART=1
# Uninstall, keeping the data (add /DELETEDATA to delete it):
& "$env:LOCALAPPDATA\Claude Deck\app\setup\unins000.exe" /VERYSILENT /SUPPRESSMSGBOXES

# For all users (run elevated); the project folders, task and pairing code are set up for the signed-in user:
.\ClaudeDeck-Setup-1.0.0-beta.6.exe /ALLUSERS /VERYSILENT /SUPPRESSMSGBOXES
& "$env:ProgramFiles\Claude Deck\setup\unins000.exe" /VERYSILENT /SUPPRESSMSGBOXES
```

### Alternative: PowerShell script

The script installs the same app and background task for your user only (never for all users), but not yet the tray icon, the Start menu shortcut or an entry in Settings › Apps; prefer the installer (some company policies also block `irm | iex`):

```powershell
irm https://github.com/oonnddrraass/claude-deck-releases/releases/latest/download/install.ps1 | iex
```

## Access from your phone with Tailscale

Optional – needed only to use Deck from your phone or tablet. Turn it on in **Settings › Devices › Phone access** (the Windows installer asks too); while it is off, Deck shows no Tailscale warnings.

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

Every device (phone, tablet, another browser) is paired once. The easiest ways:

- **A browser on the Deck computer:** open `http://127.0.0.1:4317` and click **Pair this browser**. A window on the computer asks you to **Allow** it (it shows the same four-character check code as the browser), so no web page can pair itself.
- **A phone:** in an already paired browser go to **Settings › Devices › Pair a phone** (on Windows also the tray icon › **New pairing code**) and scan the **QR code** with the phone camera – Deck opens with the code filled in.

Otherwise use a six-digit code valid for 5 minutes. Codes can be created **only on the computer**:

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

On Windows, installed with the installer: **Settings › Apps › Installed apps › Claude Deck › Uninstall** (see [Install on Windows](#install-on-windows-beta)). Installed with `install.ps1`:

```powershell
powershell -ExecutionPolicy Bypass -File "$env:LOCALAPPDATA\Claude Deck\app\current\scripts\service-windows\uninstall.ps1"
```

To remove everything including data, then delete the data folder from the table above (on the Mac also `~/Library/Logs/Claude Deck`) and the serve rules with `tailscale serve --https=443 off` and `tailscale serve --https=8443 off`.

## Troubleshooting

| Symptom | What to try |
|---|---|
| The app says the Mac is unreachable | Is the computer awake? Is Tailscale running on both devices? Does `tailscale serve status` show the 443 rule? Check the log. |
| Sessions report a sign-in error | Use **Sign in to Claude** in Deck, or run `claude auth login` in a terminal. |
| Every request ends with 401 | `tailscaleLogin` does not match your login, or you open Deck outside `https://….ts.net`. |
| "Too many wrong attempts" when pairing | Wait 15 minutes and create a new code. |
| No notifications | On iPhone only in the home-screen app; check **Settings › Notifications** and send a test notification. |
| Terminal does not open (Mac) | `tmux` is missing: `brew install tmux`. |
| Preview does not load on the phone | The `tailscale serve --bg --https=8443 http://127.0.0.1:4318` rule is missing. |
| An update failed | **Settings › About** shows the reason; running the install command again repairs the installation. |
| Tailscale does not work alongside a corporate VPN | A VPN that routes all traffic through itself cuts Tailscale off – it needs an exception for Tailscale. |

Something not working? Open an [Issue](https://github.com/oonnddrraass/claude-deck-releases/issues) with the version (**Settings › About**), your system and the end of the log.
