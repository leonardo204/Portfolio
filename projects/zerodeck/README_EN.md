# zerodeck

🌐 **Language**: [한국어](./README.md) | [English](./README_EN.md)

> Turn your iPad into a button panel for controlling your Mac (iPad app + macOS menu bar agent)

![Platform](https://img.shields.io/badge/platform-iPadOS_17%2B_|_macOS_15%2B-000000)
![Swift](https://img.shields.io/badge/Swift-F05138?logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-F05138?logo=swift&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Claude_Code-7C3AED)
![License](https://img.shields.io/badge/license-MIT-green)

---

## Overview

**zerodeck** lets you use an iPad (iPad, iPad Pro, iPad mini) like a physical Stream Deck. Tapping a button on the iPad runs shortcuts, launches apps, controls media, and runs Shortcuts or scripts on the Mac. The app opens on the "Current App" tab, which fills with shortcuts tailored to the app you are using on the Mac and quick links to frequently used apps. It works over an encrypted connection (TLS 1.3) on the same Wi-Fi, with no external server. It also provides 28 MCP tools so you can edit buttons and pages by asking Claude Code on the Mac.

---

## Key Features

### Current App Tab
- Switches instantly to buttons for whichever app is in front on the Mac
- Dedicated buttons for browsers, dev tools, office and messaging apps, plus menu shortcuts for 15 apps including Finder, Notes, and iTerm
- Other apps get 12 common shortcuts such as New, Open, Save, and Find

### Mac Status and Culprit App
- Shows 8 metrics: CPU, memory, disk, battery, uptime, load, download, upload
- Warns in orange (caution) or red (critical) when thresholds are exceeded
- When the Mac slows down, finds the culprit app per process and highlights it in red (terminal-launched programs are grouped under the launching app)

### Live Buttons
- Runs commands or Shortcuts at set intervals and shows the result on the button
- Shows Claude Code and naby session status (awaiting confirmation, working, idle) with confirmation alerts
- Shows mic mute, camera in use, and Wi-Fi state

### 14 Button Actions
- Shortcuts, text input (Korean, emoji), open and quit apps, URLs, files and folders, media, volume
- Shortcuts app, AppleScript, shell commands, system actions, sequences (up to 20 steps), page navigation
- App-targeted shortcuts are not sent unless the target app comes to the front, preventing misdirected input

### Claude Code Integration (MCP)
- Say "Add a Zoom button to the meeting page" and buttons, pages, and profiles update on the iPad immediately
- 28 tools: run actions, query Mac info, back up and undo, bulk edit, connection diagnostics, and more
- Accepts requests only on this Mac (`127.0.0.1`), with a new access token on each launch

### Personalization and Editing
- Orders buttons by how often apps are used on the Mac (usage data stays on the Mac)
- Edit buttons, icons, colors, pages, folders, and sequences on the iPad, with test runs before saving
- 7 themes, layout based on actual window size (Split View, Stage Manager, rotation)

### Connection and Distribution
- QR code pairing with certificate fingerprint verification
- Reconnects automatically on the same network even when the Mac's address changes
- Notarized Mac agent distributed via Homebrew Cask, with auto-update

---

## Tech Stack

| Category | Technology |
|----------|------------|
| **iPad App** | SwiftUI, iPadOS 17+ |
| **Mac Agent** | Swift menu bar app, macOS 15+, Accessibility API, AppleScript |
| **Shared Package** | ZeroDeckKit (Swift Package: data models, message protocol, networking, action execution, grid layout, MCP tools) |
| **Networking** | TLS 1.3 local network connection, Bonjour discovery, QR pairing |
| **AI Integration** | MCP server (Claude Code), local API |
| **Distribution** | App Store, Homebrew Cask, Developer ID signing and Apple notarization |
| **Landing** | Cloudflare Workers (`deck.zerolive.co.kr`) |
| **Build Tools** | XcodeGen, xcodebuild, Swift Package Manager |

---

## Architecture

```mermaid
graph LR
    subgraph iPad["iPad App (SwiftUI)"]
        Panel["Button panel · Editing<br/>Mac status"]
    end

    subgraph Mac["Mac Agent (menu bar)"]
        Server["TLS server<br/>(pairing · sync)"]
        Exec["Action execution<br/>(shortcuts · apps · scripts)"]
        Stat["Status collection<br/>(Mac status · culprit app · AI tasks)"]
        Config[("Config source<br/>config.json")]
        MCP["28 MCP tools<br/>(127.0.0.1)"]
    end

    Claude["Claude Code"]
    Kit["ZeroDeckKit<br/>(shared package)"]

    Panel <-->|"Same Wi-Fi · TLS 1.3"| Server
    Server --> Exec
    Stat --> Server
    Server --> Config
    Claude -->|"Natural language edits"| MCP
    MCP --> Config
    Kit --> Panel
    Kit --> Server
```

---

## Challenges & Solutions

### 1. Secure Connection Without an External Server
**Challenge**: Another device on the same network could impersonate the Mac or eavesdrop on the connection.

**Solution**: The Mac generates its own certificate, and the pairing QR code carries the address, port, code, and certificate fingerprint. The iPad connects over TLS 1.3 only to a Mac with the matching fingerprint, and rediscovers the same Mac via Bonjour when its address changes.

### 2. Filling In the Right Buttons for Each App Automatically
**Challenge**: Users needed to be productive without building buttons for every app by hand.

**Solution**: The agent detects the frontmost app and switches the "Current App" tab; for 15 major apps, only shortcuts that exist in each app's menus are included as defaults. Usage history orders buttons by frequency, and button sizes are computed so everything fits on one screen.

### 3. Finding Why the Mac Is Slow
**Challenge**: Programs launched from the terminal, such as node or python, don't show up under an app name, making the cause hard to spot.

**Solution**: Usage is measured per process, then traced through parent processes to the launching app and shown as "node · CPU". System processes are excluded, and the culprit is shown only after the caution state lasts more than 4 seconds to avoid flicker.

### 4. Editing Buttons by Talking
**Challenge**: Editing many buttons one by one on the iPad became tedious.

**Solution**: An MCP server in the Mac agent lets Claude Code manage buttons, pages, profiles, and settings directly. Bulk edits are all-or-nothing, every save records change history for undo, and risky actions such as screen lock, shell, and key input require confirmation.

---

## Role & Contributions

- Designed and built the iPad app, Mac agent, and shared Swift package
- Implemented TLS local networking, QR pairing, and auto-reconnect
- Built Mac status collection, culprit app detection, and live buttons
- Designed and implemented 28 MCP tools for Claude Code (including naby task status)
- Set up notarization, Homebrew Cask distribution, and auto-update for the Mac agent
- Built the landing page and released on the App Store

---

## Links

- **GitHub**: [leonardo204/zerodeck](https://github.com/leonardo204/zerodeck)
- **App Store**: [zerodeck](https://apps.apple.com/us/app/zerodeck/id6843932557)
- **Landing Page**: [deck.zerolive.co.kr](https://deck.zerolive.co.kr)
- **Contact**: zerolive7@gmail.com

---

*zerodeck helps you run your Mac's everyday actions with a single tap on your iPad.*
