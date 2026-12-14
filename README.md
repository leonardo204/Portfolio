# Portfolio

🌐 [한국어](./README.md) | [English](./README_EN.md)

---

## About Me

**소프트웨어 엔지니어** | Embedded · Cross-Platform · AI Services

임베디드 시스템부터 AI 서비스까지, 다양한 플랫폼에서 10년 이상의 개발 경험을 보유하고 있습니다.

#### 경력 흐름

- **임베디드/네이티브 개발** (~2021)
  - C/C++ 기반 셋톱박스 클라이언트 및 미들웨어 개발
  - Android NDK, JNI를 활용한 네이티브 라이브러리 구현
  - 네트워크 프로토콜(NAT-PMP, WebSocket) 및 암호화(AES) 모듈 개발

- **크로스플랫폼 미디어 앱** (2018-2022)
  - Samsung Tizen, Apple TV, iOS 등 다양한 플랫폼용 비디오 플레이어 개발
  - 클라우드 기반 UI 스트리밍 서비스 클라이언트 구현
  - FFmpeg, AVFoundation 등 미디어 프레임워크 활용

- **AI/음성 서비스** (2023-현재)
  - STT/TTS 기반 음성 인식 서비스 개발
  - LLM 기반 AI 에이전트 및 멀티 에이전트 시스템 구축
  - Electron 기반 데스크톱 도구 및 테스트 자동화

> *"복잡한 기술을 단순하게, 단순한 인터페이스로"*

---

## Work Projects

업무에서 진행한 프로젝트입니다.

### AI & Voice (2023-2026)

| 프로젝트 | 설명 | 기술 |
|:--------|:-----|:-----|
| [RMS AI](./projects/rms-ai/) | STB 원격관리 제품 AI 기능 개발 리딩 — Agentic 챗봇 · 이상탐지 (IBC 2026 출품) *(회사 프로젝트)* | `LangGraph` `FastAPI` `React` `Gemini` |
| [MyTammi](./projects/mytammi/) | 베트남 TV 미디어 AI 멀티 에이전트 어시스턴트 *(회사 프로젝트)* | `NestJS` `Vue 3` `Gemini` `LangGraph` |
| [Figma to Markdown](./projects/figma-to-markdown/) | AI 기반 Figma → Markdown 변환 플러그인 | `TypeScript` `React` `Figma API` |
| [FlipMD](./projects/flipbook-maker/) | Figma · Axshare 플립북 → Confluence 한국어 마크다운 변환 macOS 앱 | `Tauri 2` `React 19` `Playwright` `Claude CLI` |
| [liveTranscript](./projects/live-transcript/) | 시스템 오디오 실시간 번역 자막 macOS 메뉴바 앱 | `Swift` `Core Audio` `Gemini Live` |
| [VTT Media AI Agent Chat](./projects/vtt-assistant-chat/) | AI 에이전트 플랫폼 연동 테스트 채팅 앱 | `Electron` `Node.js` `Express` |
| [A2A Multi-Agent System](./projects/a2a-sample/) | A2A 프로토콜 기반 멀티 에이전트 오케스트레이션 | `Python` `FastAPI` `Azure OpenAI` |
| [SUMMA v2 (Tauri)](./projects/summa2-tauri/) | 실시간 스트리밍 전사 및 회의록 생성 (v2) | `Tauri` `Rust` `SimulWhisper` |
| [SUMMA Electron](./projects/summa-electron/) | AI 기반 실시간 회의록 자동 생성 | `Electron` `React` `Whisper MLX` |
| [KT Kiosk Agent](./projects/kt-kiosk-agent/) | KT STT 기반 Windows 키오스크 음성 에이전트 | `C#` `.NET 6` `gRPC` |
| [Google Cloud STT Test](./projects/google-cloud-stt/) | Google Cloud STT 실시간 스트리밍 테스트 | `Node.js` `WebSocket` `Docker` |
| [Intent Classifier Chat](./projects/intent-classifier/) | sLLM 기반 Intent 분류 테스트 도구 | `Electron` `Express` `vLLM` |
| [Speech Tester](./projects/speech-tester/) | TTS 및 음성 테스트 자동화 도구 | `Python` `Flask` `Google TTS` |
| [Trace Tool](./projects/trace-tool/) | AI Agent 성능 모니터링 및 시각화 | `Electron` `Chart.js` `ADB` |
| [dotclaude](./projects/dotclaude/) | Claude Code 기반 에이전트 하네스 | `TypeScript` `Node.js` `SQLite` |
| [naby](./projects/naby/) | 신뢰 학습형 로컬 퍼스트 개인 AI 에이전트 데스크톱 앱 (멀티 에이전트, 음성 입력, 원격 접속) | `Electron` `TypeScript` `Claude Agent SDK` |

### STB Middleware (2012-2022)

| 분류 | | 프로젝트 | 설명 | 기술 |
|:-----|:--|:--------|:-----|:-----|
| **M/W** | | [STB M/W 정합/개발](./projects/stb-middleware/) | STB 미들웨어 개발 · 단말 정합 (30여 건) | `C` `C++` `Java` |
| | Cloud UI | [RClient ICS](./projects/rclient-ics/) | STB 클라우드 이미지 스트리밍 클라이언트 | `C` `AES` `libpng` |
| | 　 | [ImageCloudFramework](./projects/image-cloud-framework/) | iOS 클라우드 이미지 프레임워크 | `Swift` `WebSocket` |
| | 　 | [Cloud Client Web](./projects/cloud-client-web/) | 클라우드 이미지 스트리밍 웹 클라이언트 | `JS` `WebSocket` `Canvas` |
| | Player | [Tizen Sample Player](./projects/tizen-sample-player/) | Samsung Tizen TV 비디오 플레이어 | `C#` `.NET` `FFmpeg` |
| | 　 | [tvOS Player Sample](./projects/tvos-player-sample/) | Apple TV 비디오 플레이어 | `Swift` `AVFoundation` |
| | Tools | [MakeReleaseNote](./projects/make-release-note/) | 릴리즈 노트 PDF 자동 생성 | `Java` `Swing` `iText` |
| | 　 | [Android NAT-PMP](./projects/android-natpmp/) | Android NAT-PMP 프로토콜 | `Java` `Android` `UDP` |
| | 　 | [JSON Native](./projects/json-native/) | 경량 C JSON 파서 (JNI) | `C` `JNI` `Android NDK` |

---

## Side Projects

개인적으로 진행한 앱 및 웹 서비스 프로젝트입니다.

| 프로젝트 | 설명 | 기술 | 연도 | Live Link |
|:--------|:-----|:-----|:----:|:----:|
| [zerodeck](./projects/zerodeck/) | 아이패드를 맥 제어용 버튼 패널로 쓰는 앱 (Claude Code 연동) | `Swift` `SwiftUI` `MCP` | 2026 | <a href="https://apps.apple.com/us/app/zerodeck/id6843932557"><img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" height="20"></a> |
| [햄찌 타로타로](./projects/hamzzi-tarot/) | 타로 마스터 햄찌가 카드를 뽑고 길게 읽어 주는 타로 앱 | `Swift` `SwiftUI` `Metal` `Cloudflare Workers` | 2026 | <a href="https://apps.apple.com/app/id6825188179"><img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" height="20"></a> |
| [햄찌 다이어트](./projects/hamzzi-diet/) | 체중계·음식 사진을 찍으면 AI가 기록하는 다이어트 앱 | `Swift` `SwiftUI` `SwiftData` `HealthKit` | 2026 | <a href="https://apps.apple.com/app/id6806743562"><img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" height="20"></a> |
| [RoundOn](./projects/round-on/) | 탭 한 번으로 기록하는 미니멀 골프 스코어 카운터 (iPhone + Apple Watch) | `Swift` `SwiftUI` `Cloudflare Workers` | 2026 | <a href="https://apps.apple.com/us/app/roundon/id6776994717"><img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" height="20"></a> |
| [PortfolioLive](./projects/portfolio-live/) | AI 대화형 포트폴리오 사이트 | `Next.js` `FastAPI` `LangGraph` | 2026 | [🔗](https://me.zerolive.co.kr) |
| [zerolive-vpn](./projects/zerolive-vpn/) | WireGuard 기반 한국 IP/IPTV VPN 게이트웨이 | `WireGuard` `Docker` `udpxy` | 2026 | [🔗](https://vpn.zerolive.co.kr) |
| [Wandery](./projects/wander/) | AI 여행 타임라인 & 스토리 생성 앱 | `Swift` `SwiftUI` `SwiftData` | 2026 | <a href="https://apps.apple.com/kr/app/wandery/id6759185541"><img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" height="20"></a> |
| [News Origin](./projects/news-origin/) | 뉴스 기원 추적 및 전파 경로 시각화 | `Python` `React` `BERT` `Azure` | 2026 | - |
| [LnHud](./projects/lnhud/) | macOS 입력 소스 전환 HUD 오버레이 | `Swift` `SwiftUI` `AppKit` | 2026 | <a href="https://apps.apple.com/kr/app/lnhud/id6762333462?mt=12"><img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" height="20"></a> |
| [BatteryAgent](./projects/battery-agent/) | macOS 메뉴바 배터리 충전 제한 관리 | `Swift` `SwiftUI` `SMC` | 2026 | - |
| [MiniCalendar](./projects/mini-calendar/) | macOS 메뉴바 캘린더 (공휴일 지원) | `Swift` `SwiftUI` `AppKit` | 2025 | <a href="https://apps.apple.com/kr/app/calendarminibar/id6756901223?mt=12"><img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" height="20"></a> |
| [MarkdownEditor](./projects/markdown-editor/) | 실시간 프리뷰 마크다운 에디터 | `Swift` `SwiftUI` `Mermaid` | 2025 | <a href="https://apps.apple.com/kr/app/markcharteditor/id6756916654?mt=12"><img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" height="20"></a> |
| [SimpleSecretRotto](./projects/simple-secret-rotto/) | AI 기반 로또 번호 분석 앱 | `Swift` `SwiftUI` `REST API` | 2025 | <a href="https://apps.apple.com/kr/app/simplesecretrotto/id6740446215"><img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" height="20"></a> |
| [zeroPlayer](./projects/zero-player/) | YouTube 플레이리스트 음악 플레이어 | `Swift` `UIKit` `YoutubeKit` | 2022 | <a href="https://apps.apple.com/kr/app/zeroplayer/id1610259595"><img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" height="20"></a> |
| [blackRadio](./projects/black-radio/) | watchOS 한국 라디오 스트리밍 | `Swift` `SwiftUI` `AVFoundation` | 2022 | - |

---

## Tech Stack

#### Languages
![Swift](https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)

#### Frameworks
![SwiftUI](https://img.shields.io/badge/SwiftUI-F05138?style=for-the-badge&logo=swift&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-24C8D8?style=for-the-badge&logo=tauri&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

#### AI & Cloud
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=for-the-badge&logo=cloudflareworkers&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-4285F4?style=for-the-badge&logo=google&logoColor=white)

#### Tools
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

---

## Contact

📧 zerolive7@gmail.com

---

<sub>Last updated: 2026</sub>
