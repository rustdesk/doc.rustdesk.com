---
title: MCP 服务器
description: "让 Claude、Codex 等 AI Agent 通过 RustDesk 控制远程电脑。了解如何开启内置的 MCP 服务器、添加到 MCP 客户端，以及批准和接管的方式。"
keywords: ["rustdesk mcp", "rustdesk mcp server", "rustdesk ai agent", "rustdesk claude", "rustdesk codex", "model context protocol remote desktop", "ai remote desktop control"]
weight: 5
---

RustDesk 内置了 [MCP](https://modelcontextprotocol.io) 服务器。开启后，Claude、Codex 等 AI Agent 可以通过你的 RustDesk 客户端查看并操作远程电脑，每次连接都要先经过你批准。

{{% notice note %}}
MCP 服务器包含在 Windows、macOS 和 Linux 桌面客户端中，从 `1.5.6` 版本开始提供，默认关闭。远程电脑只需安装普通的 RustDesk 客户端，无需额外设置。
{{% /notice %}}

## 设置

### 1. 开启服务器

打开设置 → 常规，勾选**启用 MCP 服务器**。卡片上会显示 MCP 客户端需要的配置，旁边有复制按钮。

![](/docs/en/client/mcp/images/settings.png)

### 2. 把 RustDesk 添加到 MCP 客户端

请使用卡片上显示的命令，因为路径取决于 RustDesk 的安装位置。

**Claude Desktop 和大多数其他客户端**使用卡片上的 JSON 配置：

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

### 3. 先启动 RustDesk

启动 MCP 客户端之前，先运行 RustDesk 并开启服务器。然后向 Agent 提出要求，例如：*连接 123456789，看看备份有没有完成。*

## 批准连接

Agent 建立连接之前，RustDesk 会先询问你。对话框会写明要连接的 ID，60 秒后过期。

![](/docs/en/client/mcp/images/request.png)

如果远程电脑要求输入密码或双重验证码，请在 RustDesk 窗口中输入。Agent 看不到这些内容。

Agent 也可以请求控制你自己打开的会话，同样需要你批准。

## 收回控制权

Agent 控制期间，你对该会话的键盘和鼠标输入会被拦下，窗口中会显示横幅。点击**接管**即可停止 Agent，由你自己操作。

![](/docs/en/client/mcp/images/banner.png)

关闭 MCP 客户端不会交还控制权。请点击接管，或关闭 MCP 服务器。

## Agent 能做什么

| 工具 | 用途 |
| --- | --- |
| `connect`, `disconnect` | 按 RustDesk ID 打开或关闭会话 |
| `list_sessions`, `get_session` | 查看由 Agent 打开或交给它控制的会话 |
| `request_control`, `release_control` | 请求控制权，或交还控制权 |
| `screenshot` | 查看远程屏幕（远程端 RustDesk 需为 `1.4.0` 或更高版本） |
| `mouse`, `scroll` | 移动、点击、拖动和滚动 |
| `type_text`, `paste_text`, `press_key` | 输入文字和按键 |
| `remote_action` | 发送 Ctrl+Alt+Del 或锁定屏幕 |

只有在 Agent 控制期间才能截图和输入。Agent 看不到你的其他会话，也看不到最近连接过的和已保存的设备。

## 安全

- 不开放任何网络端口。MCP 客户端启动 `rustdesk --mcp`，它通过你用户账户下的本地通道与正在运行的 RustDesk 通信。
- 你运行的任何程序都可以启动 `rustdesk --mcp`，所以批准之前请看清每个请求。
- Agent 只能通过 RustDesk ID 连接，并且服务器必须配置密钥，这样才能验证远程电脑的身份，并保证连接端到端加密。IP 直连和没有密钥的自建服务器会被拒绝。
- 远程屏幕上的内容会发送到你的客户端所使用的 AI 服务。请先关掉不该让它看到的内容。
- Agent 控制期间，两台电脑之间的剪贴板同步仍会继续。
- 你运行的所有 MCP 客户端连接的是同一个 RustDesk，因此它们共用其中的会话和你交出的控制权。

## 故障排查

| 问题 | 解决办法 |
| --- | --- |
| "RustDesk is not running, or its MCP server is turned off" | 启动 RustDesk 并开启服务器，然后在 MCP 客户端中重新启动该服务器 |
| 会话状态显示为 `unverified` | 使用 RustDesk ID 而不是 IP 地址，并填写自建服务器的密钥 |
| Agent 拒绝连接设置了自动登录操作系统的电脑 | 先自己连接，再让 Agent 请求控制权 |
| Agent 无法打字或点击 | 关闭**浏览模式**，并在远程电脑上允许键盘和鼠标 |
| 文字没有出现在远程应用中 | 让 Agent 用 `type_text` 代替 `paste_text`，或者反过来 |
| 在 Windows 上，以管理员身份运行的 MCP 客户端连不上 RustDesk | 不要以管理员身份运行 MCP 客户端 |
| Agent 无法截取另一台显示器的画面 | 在会话窗口中切换到该显示器 |

Windows 便携版程序、AppImage 和 Flatpak 不能用作该命令。请使用 `.exe` 或 `.msi` 安装程序，或 Linux 原生软件包安装 RustDesk。
