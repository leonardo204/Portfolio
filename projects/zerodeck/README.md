# zerodeck

🌐 **Language**: [한국어](./README.md) | [English](./README_EN.md)

> 아이패드를 맥 제어용 버튼 패널로 쓰는 앱 (iPad 앱 + macOS 메뉴 막대 에이전트)

![Platform](https://img.shields.io/badge/platform-iPadOS_17%2B_|_macOS_15%2B-000000)
![Swift](https://img.shields.io/badge/Swift-F05138?logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-F05138?logo=swift&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Claude_Code-7C3AED)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 개요

**zerodeck**은 아이패드(iPad, iPad Pro, iPad mini)를 실물 스트림덱처럼 쓰는 앱입니다. 아이패드 화면의 버튼을 누르면 맥에서 단축키, 앱 실행, 미디어 제어, 단축어, 스크립트를 실행합니다. 앱을 열면 "현재 앱" 탭에서 시작하고, 맥에서 지금 쓰는 앱에 맞춘 단축키와 자주 쓰는 앱 바로가기가 화면을 채웁니다. 같은 와이파이에서 암호화 연결(TLS 1.3)로 동작하며 외부 서버를 쓰지 않습니다. 맥의 Claude Code에 말로 요청해 버튼과 페이지를 편집할 수 있도록 MCP 도구 28개를 제공합니다.

---

## 주요 기능

### 현재 앱 탭
- 맥에서 앞에 있는 앱이 바뀌면 그 앱에 맞춘 버튼으로 바로 전환
- 브라우저, 개발 도구, 오피스, 메신저 전용 버튼과 Finder, 메모, iTerm 등 15개 앱의 메뉴 단축키 기본 제공
- 그 밖의 앱은 새로 만들기, 열기, 저장, 찾기 등 기본 단축키 12개 표시

### 맥 상태와 원인 앱 표시
- CPU, 메모리, 디스크, 배터리, 켜진 시간, 부하, 받기, 보내기 8개 항목 표시
- 기준을 넘으면 주황색(주의), 빨간색(위험)으로 경고
- 맥이 느려지면 원인 앱을 프로세스 단위로 찾아 빨간 테두리로 표시 (터미널에서 실행한 프로그램은 실행한 앱에 묶음)

### 실시간 표시 버튼
- 명령, 단축어 결과를 정한 간격으로 실행해 버튼에 표시
- Claude Code, naby 세션의 작업 상태(확인 대기, 작업 중, 쉬는 중) 표시와 확인 대기 알림
- 마이크 음소거, 카메라 사용, 와이파이 켜짐 상태 표시

### 버튼 동작 14종
- 단축키, 글자 입력(한글, 이모지), 앱 열기와 종료, 웹 주소, 파일과 폴더, 미디어, 볼륨
- 단축어, AppleScript, 셸 명령, 시스템 동작, 연속 동작(최대 20단계), 페이지 이동
- 대상 앱을 지정한 단축키는 그 앱이 앞으로 오지 않으면 보내지 않아 잘못된 입력 방지

### Claude Code 연동 (MCP)
- "회의 페이지에 Zoom 버튼 추가해 줘"처럼 말하면 버튼, 페이지, 프로필이 바뀌고 아이패드에 바로 반영
- 바로 실행, 맥 정보 조회, 백업과 되돌리기, 일괄 편집, 연결 진단 등 도구 28개
- 이 맥 안(`127.0.0.1`)에서만 받고, 접근 토큰은 실행할 때마다 새로 생성

### 개인화와 편집
- 맥에서 앱을 쓴 기록으로 버튼을 자주 쓰는 순서로 정렬 (기록은 맥 안에만 보관)
- 아이패드에서 버튼, 아이콘, 색, 페이지, 폴더, 연속 동작을 편집하고 저장 전 시험 실행
- 테마 7종, 실제 창 크기 기준 버튼 배치(분할 화면, 스테이지 매니저, 회전 대응)

### 연결과 배포
- QR 코드 페어링, 인증서 지문 확인으로 같은 맥에만 연결
- 맥 주소가 바뀌어도 같은 네트워크에서 다시 찾아 자동 연결
- 맥 에이전트는 애플 공증 후 Homebrew Cask로 배포, 자동 업데이트 지원

---

## 기술 스택

| 분류 | 기술 |
|------|------|
| **iPad 앱** | SwiftUI, iPadOS 17+ |
| **맥 에이전트** | Swift 메뉴 막대 앱, macOS 15+, 손쉬운 사용 API, AppleScript |
| **공용 패키지** | ZeroDeckKit (Swift Package: 데이터 모델, 메시지 규격, 통신, 동작 실행, 격자 계산, MCP 도구) |
| **통신** | TLS 1.3 로컬 네트워크 연결, Bonjour 검색, QR 페어링 |
| **AI 연동** | MCP 서버 (Claude Code), 로컬 API |
| **배포** | App Store, Homebrew Cask, Developer ID 서명과 애플 공증 |
| **Landing** | Cloudflare Workers (`deck.zerolive.co.kr`) |
| **Build Tools** | XcodeGen, xcodebuild, Swift Package Manager |

---

## 아키텍처

```mermaid
graph LR
    subgraph iPad["iPad 앱 (SwiftUI)"]
        Panel["버튼 패널 · 편집<br/>맥 상태 표시"]
    end

    subgraph Mac["맥 에이전트 (메뉴 막대)"]
        Server["TLS 서버<br/>(페어링 · 동기화)"]
        Exec["동작 실행<br/>(단축키 · 앱 · 스크립트)"]
        Stat["상태 수집<br/>(맥 상태 · 원인 앱 · AI 작업)"]
        Config[("설정 원본<br/>config.json")]
        MCP["MCP 도구 28개<br/>(127.0.0.1)"]
    end

    Claude["Claude Code"]
    Kit["ZeroDeckKit<br/>(공용 패키지)"]

    Panel <-->|"같은 와이파이 · TLS 1.3"| Server
    Server --> Exec
    Stat --> Server
    Server --> Config
    Claude -->|"말로 편집 요청"| MCP
    MCP --> Config
    Kit --> Panel
    Kit --> Server
```

---

## 개발 과정에서의 도전과 해결

### 1. 외부 서버 없는 안전한 연결
**도전**: 같은 네트워크 안의 다른 기기가 맥으로 위장하거나 연결을 엿볼 수 있었습니다.

**해결**: 맥이 자체 인증서를 만들고, 페어링 QR 코드에 주소, 포트, 번호, 인증서 지문을 함께 담았습니다. 아이패드는 지문이 같은 맥에만 TLS 1.3으로 연결하고, 주소가 바뀌면 Bonjour로 같은 맥을 다시 찾아 연결합니다.

### 2. 앱마다 맞는 버튼을 자동으로 채우기
**도전**: 사용자가 앱마다 버튼을 직접 만들지 않아도 바로 쓸 수 있어야 했습니다.

**해결**: 맥에서 앞에 있는 앱을 감지해 "현재 앱" 탭을 바꾸고, 주요 15개 앱은 각 앱 메뉴에 있는 단축키만 골라 기본 묶음으로 넣었습니다. 사용 기록으로 버튼을 자주 쓰는 순서로 정렬하고, 버튼 수에 맞춰 한 화면에 모두 보이도록 크기를 계산합니다.

### 3. 맥이 느려질 때 원인 찾기
**도전**: node, python처럼 터미널에서 실행한 프로그램은 앱 이름으로 드러나지 않아 원인을 알기 어려웠습니다.

**해결**: 사용량을 프로세스 단위로 본 뒤 부모 프로세스를 따라 실행한 앱에 묶어 "node · CPU"처럼 표시했습니다. 시스템 프로세스는 제외하고, 주의 단계가 4초 넘게 이어질 때만 표시해 깜빡임을 막았습니다.

### 4. 말로 하는 버튼 편집
**도전**: 버튼이 많아지면 아이패드에서 하나씩 편집하기 번거로웠습니다.

**해결**: 맥 에이전트에 MCP 서버를 두어 Claude Code가 버튼, 페이지, 프로필, 설정을 직접 다루게 했습니다. 일괄 편집은 하나라도 실패하면 저장하지 않고, 저장할 때마다 변경 이력을 남겨 되돌릴 수 있게 했습니다. 화면 잠금, 셸, 키 입력처럼 위험한 동작은 확인을 거쳐야 실행합니다.

---

## 역할 및 기여

- iPad 앱, 맥 에이전트, 공용 Swift 패키지 설계와 구현
- TLS 로컬 통신, QR 페어링, 자동 재연결 구현
- 맥 상태 수집, 원인 앱 판별, 실시간 표시 버튼 개발
- Claude Code용 MCP 도구 28개 설계와 구현 (naby 작업 상태 연동 포함)
- 맥 에이전트 공증, Homebrew Cask 배포, 자동 업데이트 구축
- 랜딩 페이지 제작, App Store 출시

---

## 관련 링크

- **GitHub**: [leonardo204/zerodeck](https://github.com/leonardo204/zerodeck)
- **App Store**: [zerodeck](https://apps.apple.com/us/app/zerodeck/id6843932557)
- **소개 페이지**: [deck.zerolive.co.kr](https://deck.zerolive.co.kr)
- **Contact**: zerolive7@gmail.com

---

*zerodeck은 아이패드 한 대로 맥의 자주 쓰는 동작을 버튼 하나로 실행하도록 돕는 앱입니다.*
