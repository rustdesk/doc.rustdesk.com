---
title: MCP 서버
description: "Claude나 Codex 같은 AI 에이전트가 RustDesk를 통해 원격 컴퓨터를 제어하도록 하세요. 내장 MCP 서버를 켜고 MCP 클라이언트에 추가하는 방법, 승인과 제어권 회수 방식을 설명합니다."
keywords: ["rustdesk mcp", "rustdesk mcp server", "rustdesk ai agent", "rustdesk claude", "rustdesk codex", "model context protocol remote desktop", "ai remote desktop control"]
weight: 5
---

RustDesk에는 [MCP](https://modelcontextprotocol.io) 서버가 내장되어 있습니다. 이를 켜면 Claude나 Codex 같은 AI 에이전트가 사용자의 RustDesk 클라이언트를 통해 원격 컴퓨터를 보고 조작할 수 있으며, 연결할 때마다 사용자의 승인을 받아야 합니다.

{{% notice note %}}
MCP 서버는 Windows, macOS, Linux 데스크톱 클라이언트에 포함되어 있으며 `1.5.6` 버전부터 사용할 수 있습니다. 기본값은 꺼짐입니다. 원격 컴퓨터에는 일반 RustDesk 클라이언트만 있으면 되고 추가 설정은 필요 없습니다.
{{% /notice %}}

## 설정

### 1. 서버 켜기

설정 → 일반을 열고 **Enable MCP server**를 선택하세요. 카드에 MCP 클라이언트용 설정과 복사 버튼이 표시됩니다.

![](/docs/en/client/mcp/images/settings.png)

### 2. MCP 클라이언트에 RustDesk 추가

경로는 RustDesk가 설치된 위치에 따라 다르므로 카드에 표시된 명령을 사용하세요.

**Claude Desktop과 대부분의 다른 클라이언트**는 카드의 JSON 항목을 사용합니다:

```json
{
  "mcpServers": {
    "rustdesk": {
      "command": "/Applications/RustDesk.app/Contents/MacOS/RustDesk",
      "args": ["--mcp"]
    }
  }
}
```

**Claude Code:**

```sh
claude mcp add rustdesk -- /Applications/RustDesk.app/Contents/MacOS/RustDesk --mcp
```

**Codex:**

```sh
codex mcp add rustdesk -- /Applications/RustDesk.app/Contents/MacOS/RustDesk --mcp
```

### 3. RustDesk를 먼저 실행

MCP 클라이언트를 시작하기 전에 서버를 켠 상태로 RustDesk를 실행해 두세요. 그런 다음 에이전트에게 요청합니다. 예: *123456789에 연결해서 백업이 끝났는지 확인해 줘.*

## 연결 승인

에이전트가 연결을 열기 전에 RustDesk가 사용자에게 묻습니다. 대화 상자에는 연결할 ID가 표시되며 60초 후 만료됩니다.

![](/docs/en/client/mcp/images/request.png)

원격 컴퓨터가 비밀번호나 2단계 인증 코드를 요구하면 RustDesk 창에 직접 입력하세요. 에이전트는 이를 볼 수 없습니다.

에이전트는 사용자가 직접 연 세션의 제어권을 요청할 수도 있습니다. 이때도 승인이 필요합니다.

## 제어권 되찾기

에이전트가 제어하는 동안 해당 세션에 대한 사용자의 키보드와 마우스 입력은 차단되고 배너가 표시됩니다. **Take over**를 클릭하면 에이전트가 멈추고 직접 세션을 사용할 수 있습니다.

![](/docs/en/client/mcp/images/banner.png)

MCP 클라이언트를 닫아도 제어권은 돌아오지 않습니다. Take over를 클릭하거나 서버를 끄세요.

## 에이전트가 할 수 있는 일

| 도구 | 용도 |
| --- | --- |
| `connect`, `disconnect` | RustDesk ID로 세션을 열거나 닫기 |
| `list_sessions`, `get_session` | 에이전트가 열었거나 제어를 맡은 세션 확인 |
| `request_control`, `release_control` | 제어권 요청 또는 반환 |
| `screenshot` | 원격 화면 보기(원격 RustDesk `1.4.0` 이상) |
| `mouse`, `scroll` | 이동, 클릭, 드래그, 스크롤 |
| `type_text`, `paste_text`, `press_key` | 텍스트 입력과 키 누르기 |
| `remote_action` | Ctrl+Alt+Del 보내기 또는 화면 잠금 |

스크린샷과 입력은 에이전트가 제어하는 동안에만 작동합니다. 에이전트는 사용자의 다른 세션이나 최근 및 저장된 장치를 볼 수 없습니다.

## 보안

- 네트워크 포트를 열지 않습니다. MCP 클라이언트가 실행하는 `rustdesk --mcp`는 사용자 계정의 로컬 채널을 통해 실행 중인 RustDesk와 통신합니다.
- 사용자가 실행하는 모든 프로그램이 `rustdesk --mcp`를 시작할 수 있으므로 승인하기 전에 각 요청을 확인하세요.
- 에이전트는 키가 설정된 서버를 통해 RustDesk ID로만 연결합니다. 이렇게 해야 원격 컴퓨터가 검증되고 연결이 종단 간 암호화됩니다. 직접 IP 연결과 키가 없는 자체 호스팅 서버는 거부됩니다.
- 원격 화면의 내용은 클라이언트가 사용하는 AI 서비스로 전달됩니다. 보여서는 안 되는 것은 닫아 두세요.
- 에이전트가 제어하는 동안에도 두 컴퓨터 간 클립보드 동기화는 계속됩니다.
- 실행 중인 모든 MCP 클라이언트는 같은 RustDesk에 연결되므로 세션과 사용자가 넘겨준 제어권을 함께 사용합니다.

## 문제 해결

| 문제 | 해결 방법 |
| --- | --- |
| "RustDesk is not running, or its MCP server is turned off" | RustDesk를 실행하고 서버를 켠 다음 MCP 클라이언트에서 서버를 다시 시작하세요 |
| 세션이 `unverified`로 표시됨 | IP 주소 대신 RustDesk ID를 사용하고 자체 호스팅 서버의 키를 설정하세요 |
| 운영 체제 자동 로그인이 설정된 컴퓨터를 에이전트가 거부함 | 직접 연결한 다음 에이전트가 제어권을 요청하게 하세요 |
| 에이전트가 입력하거나 클릭할 수 없음 | **보기 모드**를 끄고 원격 컴퓨터에서 키보드와 마우스를 허용하세요 |
| 원격 앱에 텍스트가 나타나지 않음 | 에이전트에게 `paste_text` 대신 `type_text`를, 또는 그 반대로 사용하도록 요청하세요 |
| Windows에서 관리자 권한으로 실행한 MCP 클라이언트가 RustDesk에 연결하지 못함 | MCP 클라이언트를 관리자 권한 없이 실행하세요 |
| 에이전트가 다른 모니터의 스크린샷을 찍지 못함 | 세션 창에서 해당 모니터를 선택하세요 |

Windows 휴대용 실행 파일, AppImage, Flatpak은 명령으로 사용할 수 없습니다. `.exe` 또는 `.msi` 설치 프로그램이나 Linux 기본 패키지로 RustDesk를 설치하세요.
