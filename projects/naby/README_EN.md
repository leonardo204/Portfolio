# naby

🌐 **Language**: [한국어](./README.md) | [English](./README_EN.md)

> A local-first personal AI agent desktop app whose delegation scope grows as it learns you

![Platform](https://img.shields.io/badge/platform-macOS%20·%20Windows%20·%20Linux-000000)
![Electron](https://img.shields.io/badge/Electron-43-47848F?logo=electron&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)
![Claude Agent SDK](https://img.shields.io/badge/Claude%20Agent%20SDK-D97757?logo=anthropic&logoColor=white)
![Release](https://img.shields.io/github/v/release/leonardo204/naby?label=release)

---

## Overview

- **Role**: Solo developer. Design, desktop app, learning engine, in-house rollout and training
- **Highlight**: Adopted as an official tool of the company's AX program (AI client for non-developers), public releases on GitHub

**naby** is a desktop app in which the built-in agent **Naby** learns the user's decision criteria through conversation, measures how trustworthy that learning is, and expands its permissions only to that extent. Trust is computed solely from accuracy records, not conversation count. Before important decisions, Naby records its own recommendation and asks first; whether the user's choice matched becomes its score. Everything learned (memories, skills, commands, agents) stays on the user's computer and is not tied to any AI vendor. It started as a personal project and is now the official AI client for non-developers in KT Altimedia's AX (AI transformation) program.

Naby doesn't work alone. It brings user-defined **participant** agents into the conversation to share the work, and Naby handles the final wrap-up. With voice input, Tailscale remote access, and a phone UI, the naby on your office PC is usable from anywhere.

---

## In-house Adoption

naby began as a personal project and, through the company-wide AX-TF (AI transformation task force), became an official tool of KT Altimedia's AX program.

| Period | What happened |
|------|------|
| 2026.08 | - Started as a personal project<br>- First used inside the Business Innovation team |
| 2026.10 | - Introduced at an AX-TF session as the "common harness and non-developer tool", with a hands-on install<br>- Each team installed naby and piloted it on one ongoing task |
| 2026.11 | - Added participants, browser (Aside) integration and remote access based on field requests |
| 2026.12 | - Listed as the non-developer client among the AX program's four official tools (Claude Code with common MCP, Skill Hub with plugins, naby) |

### Link to the development AX support system
- Ships with the company's common harness (altimedia-harness: document policy, task-type skills and hooks) by default.
- Developers run it as a Claude Code plugin; non-developers who are not comfortable with a terminal run **the same skills and the same hooks** through naby, so the whole organization shares one document policy and one set of development know-how.
- Automatically installs the organization harness published on the in-house Skill Hub, and connects Confluence and Jira with a single sign-in.
- naby usage counts toward the company's harness adoption metrics.

### Field use cases
- Business Strategy team: summarizing overseas partner status boards and weekly reports; everyday Confluence research and uploads for proposals and design work
- Delivery team: piloted for spec reviews, Confluence space cleanup and building work skills
- Corporate Planning: writing the intellectual-property management reference document
- Business divisions: drafting outsourcing contracts from the standard template, about 3-5 minutes once documents are ready

---

## Key Features

### Trust-Stage Autonomy

| Stage | Scope | Auto-steps |
|-------|-------|------------|
| Egg | Read, research, draft | 1 step |
| Caterpillar | Same as Egg (more learning) | 1 step |
| Chrysalis | Reversible changes (file write, edit) | 3 steps |
| Butterfly | Everything incl. irreversible work, multi-step delegation | User-configured |

- Promotion requires accuracy unlikely to be chance; mismatched judgments cause demotion with reasons
- Out-of-scope requests get the reason, alternatives, and the remaining figures to the next stage, computed from real records
- **Fast-growth session**: a dedicated conversation that validates recommendations with questions and practice items (practice counts at half weight)

### Learning and Memory
- **In-conversation memory**: remembers facts immediately with "Remembered · Undo", used from the next turn after background review
- **Memory tiers**: recent → memory → pinned; recent memories that don't recur fade
- **Memory documents**: organized into user, working-style, per-project, and per-topic docs readable like a small wiki, with full history and undo
- **Session retrospectives**: finds work done without asking that the user later corrected, and reflects it in the score
- **Style learning**: per-task preferences such as endings, document format, conclusion-first (global tone changes need approval)
- **Standing instructions**: instructions in settings (language, tone, reporting) apply to every project and session

### Response Rewriting
- When the model answers in a language or tone the user doesn't use, rewrites language and tone only before output, keeping meaning
- Preserves code, commands, paths, numbers, identifiers; discards failed rewrites and shows the original
- Repeated deviations trigger pre-instructions to reduce rewrite calls

### Conversation Participants (Multi-Agent)
- Multiple agents in one conversation; Naby acts as manager and routes work, or address directly with `@name`
- Per-participant identity, instructions, knowledge, guardrails, MCP servers, skills, and model (Naby drafts them on request)
- Participants split independent work across subagents in parallel (up to 6 per reply)
- Recommends a participant when the same specialized task repeats three or more times
- **Antigravity CLI (agy) participant**: uses the user's installed and logged-in agy as a runner; file writes and commands go through Naby's approval rules
- **Aside browser participant**: delegates web UI work to a browser that uses the user's own logins (including SSO)

### Voice Input
- Real-time transcription **on this computer** via the composer mic (NVIDIA Nemotron ASR Streaming 0.6B; audio never leaves the machine)
- On send, Haiku fixes recognition errors only and shows the changes and original under the bubble
- Works from remote browsers and phones too (transcription runs on the PC hosting naby)

### Background Jobs
- naby owns child processes, receives exit events, and opens a report turn in the session
- Delivery: session message and unread badge (default), OS notification, Telegram
- **Review-fix loops** run in the background to check and fix multiple documents against a standard (reviewers read only; fixers edit only assigned files)

### Remote Use
- **Tailscale remote access**: the server listens only on `127.0.0.1` and is reachable only via the Tailscale private network (`tailscale serve`, HTTPS); other accounts are rejected
- Device pairing with QR and a one-time 8-digit code, per-device revocation, auto-expiry after 30 days unused
- Phone UI: session list, chat, tool approval and rejection
- Device handoff: composer drafts saved per session to continue on another device
- Telegram bot: messages become session turns, approvals answered with buttons

### Multiple Engines

| Engine | Method |
|--------|--------|
| Claude (subscription) | Local Claude Code login, multi-account register and switch, plan usage limits |
| Anthropic · OpenAI · Google Gemini · Azure OpenAI · Amazon Bedrock | API key |
| ChatGPT (subscription) | OAuth (personal development) |

- **Auto model selection**: picks Haiku, Sonnet, Opus, or Fable based on the request
- Long conversations reuse the same Claude session and send only new messages to save tokens

### Harness and Connections
- Skills, commands, and subagents (harness) stored in `~/.naby`; external assets copied as naby-owned copies
- **Org harness**: downloads and verifies org harness packages from Skill Hub and loads skills on demand
- **MCP connections**: Notion, Linear, Asana, Sentry, Atlassian connect via browser login (OAuth) without keys

### Other Features
- Message queue, file and folder attachments, project groups
- Read-only reference to other projects' files and git history; delegate to other tabs and receive answers (by sidebar number)
- Session continuation (summary and environment carried over), context clear, scheduled jobs (time, interval, cron)
- On failure, shows the provider's raw error and the setting to change
- Agent export (trust level is not transferred; recomputed from records)

---

## Tech Stack

| Category | Technology |
|----------|------------|
| **Platform** | Electron 43 (macOS · Windows · Linux) |
| **Language** | TypeScript 5.9 (ES Modules) |
| **Agent Core** | Anthropic Claude Agent SDK |
| **AI SDK** | Vercel AI SDK (Anthropic · OpenAI · Google · Azure · Bedrock · MCP) |
| **External Agents** | Antigravity CLI (ACP), Aside browser |
| **Speech** | transcribe-cpp, NVIDIA Nemotron ASR Streaming (on-device) |
| **Remote** | Tailscale (`tailscale serve`), QR device pairing, Telegram Bot |
| **Validation** | zod |
| **Build** | esbuild · tsx · electron-builder · electron-updater |

---

## Architecture

```mermaid
graph TD
    User([User]) --> UI[Electron UI]
    Remote[Remote browser · Phone<br/>Tailscale] --> Core
    Tele[Telegram Bot] --> Core
    Mic[Voice input<br/>on-device ASR] --> UI

    subgraph Core[Naby Agent Core]
        Agent[Naby agent<br/>Claude Agent SDK]
        Trust[Trust engine<br/>accuracy records]
        Rewrite[Response rewriting]
        Router[Auto model selection]
        Agent --> Trust
        Agent --> Rewrite
        Agent --> Router
    end

    UI --> Core

    subgraph Parts[Participants]
        P1[User-defined participants]
        P2[Antigravity CLI]
        P3[Aside browser]
    end

    Agent -->|"@name delegation"| Parts

    subgraph Local[Local storage ~/.naby]
        Mem[(Memories · memory docs)]
        Harness[Skills · Commands · Subagents]
    end

    Core --> Local

    subgraph Engines[Multiple engines]
        Claude[Claude subscription]
        API[Anthropic · OpenAI · Gemini<br/>Azure · Bedrock · ChatGPT]
    end

    Core --> Engines

    Agent -.->|Background jobs| Jobs[Child processes · review loops]
    Jobs -.->|Exit event report| Core
```

---

## Challenges & Solutions

### 1. Balancing Autonomy and Control
**Challenge**: A personal agent that is too passive is useless; too aggressive is dangerous. A clear rule was needed for how far it may act automatically.

**Solution**: Designed a four-stage trust model (Egg, Caterpillar, Chrysalis, Butterfly). The agent records its recommendation first and compares it with the user's actual choice, promoting only at statistically significant accuracy and demoting with reasons when it diverges.

### 2. Data Ownership and Vendor Independence
**Challenge**: Sensitive data such as personal judgment patterns and memories should not be entrusted to one AI vendor, while engines must remain freely swappable.

**Solution**: All learning data is stored on the user's computer (`~/.naby`), and Vercel AI SDK abstracts Anthropic, OpenAI, Gemini, Azure, and Bedrock. The harness is copied as naby-owned copies, cutting links to vendor directories. Memories, harness, and Naby behave the same regardless of engine.

### 3. Multi-Agent Collaboration and Accountability
**Challenge**: With several agents in one conversation, ownership of work blurs, and external tools (agy, browser) could perform risky actions without approval.

**Solution**: Naby acts as manager, reading user messages first, routing to the right participant, and handling the wrap-up. File writes and commands from external runners all pass through Naby's approval rules, and each speaker reuses its own session so usage stays flat in long conversations.

### 4. Remote Use Without Data Leaving the PC
**Challenge**: Users wanted to use the office PC's naby from home or a phone without uploading data to an external server or exposing ports to the internet.

**Solution**: The server listens only on `127.0.0.1` and is reachable only through the Tailscale private network. Only the same account is allowed, devices pair via one-time code and QR, and each can be revoked. Voice transcription also runs on the PC hosting naby, so audio never leaves it.

### 5. Mismatch with the User's Writing Style
**Challenge**: Responses using expressions or tone the user never uses erode delegation trust.

**Solution**: Responses are rewritten before output, changing only language and tone while keeping meaning. Code, paths, numbers, and identifiers are preserved, and repeated deviations are handled by pre-instruction injection to reduce rewrite calls.

---

## Role & Contributions

- Introduced naby and the common harness at the AX-TF, ran install sessions and supported team pilots
- Designed and implemented autonomous delegation based on a four-stage trust model
- Built local-first memory storage, memory tiers and documents, and session-retrospective learning
- Integrated conversation participants (multi-agent), Antigravity CLI, and Aside browser
- Implemented on-device voice input with recognition-error correction
- Implemented Tailscale remote access, phone UI, and Telegram remote operation
- Multi-engine abstraction with Vercel AI SDK and auto model selection
- Integrated org harness (Skill Hub) and OAuth MCP connections
- Cross-platform Electron packaging (macOS, Windows, Linux) and auto-update

---

## Links

- **GitHub**: [leonardo204/naby](https://github.com/leonardo204/naby)
- **Download**: [Latest release](https://github.com/leonardo204/naby/releases/latest)
- **Contact**: zerolive7@gmail.com

---

*naby is a local-first personal AI agent that proves trust through records, aiming for an environment where users fully own their memories and delegation.*
