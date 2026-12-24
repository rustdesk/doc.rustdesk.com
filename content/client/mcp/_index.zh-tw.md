---
title: MCP 伺服器
description: "讓 Claude、Codex 等 AI Agent 透過 RustDesk 控制遠端電腦。了解如何啟用內建的 MCP 伺服器、加入 MCP 用戶端，以及核准與接管的方式。"
keywords: ["rustdesk mcp", "rustdesk mcp server", "rustdesk ai agent", "rustdesk claude", "rustdesk codex", "model context protocol remote desktop", "ai remote desktop control"]
weight: 5
---

RustDesk 內建 [MCP](https://modelcontextprotocol.io) 伺服器。啟用後，Claude、Codex 等 AI Agent 可以透過您的 RustDesk 用戶端檢視並操作遠端電腦，每次連線都須先經您核准。

{{% notice note %}}
MCP 伺服器包含在 Windows、macOS 和 Linux 桌面用戶端中，自 `1.5.6` 版起提供，預設為關閉。遠端電腦只需安裝一般的 RustDesk 用戶端，不必額外設定。
{{% /notice %}}

## 設定

### 1. 啟用伺服器

開啟設定 → 一般，勾選**啟用 MCP 伺服器**。卡片上會顯示 MCP 用戶端所需的設定，旁邊有複製按鈕。

![](/docs/en/client/mcp/images/settings.png)

### 2. 將 RustDesk 加入 MCP 用戶端

請使用卡片上顯示的命令，因為路徑取決於 RustDesk 的安裝位置。

**Claude Desktop 和大多數其他用戶端**使用卡片上的 JSON 設定：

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

**Claude Code：**

```sh
claude mcp add rustdesk -- /Applications/RustDesk.app/Contents/MacOS/RustDesk --mcp
```

**Codex：**

```sh
codex mcp add rustdesk -- /Applications/RustDesk.app/Contents/MacOS/RustDesk --mcp
```

### 3. 先啟動 RustDesk

啟動 MCP 用戶端之前，請先執行 RustDesk 並啟用伺服器。接著向 Agent 提出要求，例如：*連線到 123456789，看看備份是否完成。*

## 核准連線

Agent 建立連線之前，RustDesk 會先詢問您。對話框會寫明要連線的 ID，60 秒後逾時。

![](/docs/en/client/mcp/images/request.png)

如果遠端電腦要求輸入密碼或雙重驗證碼，請在 RustDesk 視窗中輸入。Agent 看不到這些內容。

Agent 也可以要求控制您自己開啟的工作階段，同樣需要您核准。

## 取回控制權

Agent 控制期間，您對該工作階段的鍵盤和滑鼠輸入會被擋下，視窗中會顯示橫幅。按一下**接管**即可停止 Agent，由您自行操作。

![](/docs/en/client/mcp/images/banner.png)

關閉 MCP 用戶端不會交還控制權。請按接管，或關閉 MCP 伺服器。

## Agent 能做什麼

| 工具 | 用途 |
| --- | --- |
| `connect`, `disconnect` | 以 RustDesk ID 開啟或關閉工作階段 |
| `list_sessions`, `get_session` | 檢視由 Agent 開啟或交由它控制的工作階段 |
| `request_control`, `release_control` | 要求控制權，或交還控制權 |
| `screenshot` | 檢視遠端螢幕（遠端 RustDesk 須為 `1.4.0` 或更新版本） |
| `mouse`, `scroll` | 移動、點按、拖曳和捲動 |
| `type_text`, `paste_text`, `press_key` | 輸入文字和按鍵 |
| `remote_action` | 傳送 Ctrl+Alt+Del 或鎖定螢幕 |

只有在 Agent 控制期間才能擷取畫面和輸入。Agent 看不到您的其他工作階段，也看不到最近連線過的和已儲存的裝置。

## 安全性

- 不會開啟任何網路連接埠。MCP 用戶端會啟動 `rustdesk --mcp`，它透過您使用者帳戶下的本機通道與執行中的 RustDesk 通訊。
- 您執行的任何程式都可以啟動 `rustdesk --mcp`，因此核准之前請看清楚每個要求。
- Agent 只能透過 RustDesk ID 連線，而且伺服器必須設定金鑰，如此才能驗證遠端電腦的身分，並確保連線為端對端加密。IP 直接連線和沒有金鑰的自架伺服器會被拒絕。
- 遠端螢幕上的內容會傳送到您的用戶端所使用的 AI 服務。請先關閉不該讓它看到的內容。
- Agent 控制期間，兩台電腦之間的剪貼簿同步仍會繼續。
- 您執行的所有 MCP 用戶端連線的是同一個 RustDesk，因此它們共用其中的工作階段和您交出的控制權。

## 疑難排解

| 問題 | 解決方法 |
| --- | --- |
| "RustDesk is not running, or its MCP server is turned off" | 啟動 RustDesk 並啟用伺服器，然後在 MCP 用戶端中重新啟動該伺服器 |
| 工作階段狀態顯示為 `unverified` | 使用 RustDesk ID 而非 IP 位址，並填入自架伺服器的金鑰 |
| Agent 拒絕連線到已設定自動登入作業系統的電腦 | 先自行連線，再讓 Agent 要求控制權 |
| Agent 無法打字或點按 | 關閉**瀏覽模式**，並在遠端電腦上允許鍵盤和滑鼠 |
| 文字沒有出現在遠端應用程式中 | 請 Agent 改用 `type_text` 代替 `paste_text`，或反過來 |
| 在 Windows 上，以系統管理員身分執行的 MCP 用戶端無法連上 RustDesk | 不要以系統管理員身分執行 MCP 用戶端 |
| Agent 無法擷取另一台顯示器的畫面 | 在工作階段視窗中切換到該顯示器 |

Windows 可攜版程式、AppImage 和 Flatpak 不能作為該命令使用。請使用 `.exe` 或 `.msi` 安裝程式，或 Linux 原生套件安裝 RustDesk。
