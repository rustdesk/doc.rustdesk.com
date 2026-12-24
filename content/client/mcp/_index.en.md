---
title: MCP server
description: "Let an AI agent such as Claude or Codex control remote computers through RustDesk. Turn on the built-in MCP server, add it to your MCP client, and learn how approval and takeover work."
keywords: ["rustdesk mcp", "rustdesk mcp server", "rustdesk ai agent", "rustdesk claude", "rustdesk codex", "model context protocol remote desktop", "ai remote desktop control"]
weight: 5
---

RustDesk has a built-in [MCP](https://modelcontextprotocol.io) server. With it, an AI agent such as Claude or Codex can see and operate a remote computer through your RustDesk client, after you approve each connection.

{{% notice note %}}
The MCP server is part of the desktop client for Windows, macOS and Linux, from version `1.5.6`. It is off by default. The remote computer needs no setup beyond an ordinary RustDesk client.
{{% /notice %}}

## Set up

### 1. Turn on the server

Open Settings → General and tick **Enable MCP server**. The card shows the entry for your MCP client, with a copy button.

![](/docs/en/client/mcp/images/settings.png)

### 2. Add RustDesk to your MCP client

Use the command shown on the card, because the path depends on where RustDesk is installed.

**Claude Desktop and most other clients** take the JSON entry from the card:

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

### 3. Start RustDesk first

Keep RustDesk running, with the server on, before you start the MCP client. Then ask the agent, for example: *Connect to 123456789 and check whether the backup finished.*

## Approve a connection

RustDesk asks you before an agent opens a connection. The dialog names the ID it wants to connect to and expires after 60 seconds.

![](/docs/en/client/mcp/images/request.png)

If the remote computer asks for a password or a two-factor code, type it in the RustDesk window. The agent never sees it.

An agent can also ask for control of a session you opened yourself. That needs your approval too.

## Take control back

While the agent is in control, your own keyboard and mouse input to that session is held back and a banner is shown. Click **Take over** to stop the agent and use the session yourself.

![](/docs/en/client/mcp/images/banner.png)

Closing the MCP client does not return control. Take over, or turn the server off.

## What the agent can do

| Tool | Purpose |
| --- | --- |
| `connect`, `disconnect` | Open or close a session by RustDesk ID |
| `list_sessions`, `get_session` | See the sessions an agent opened or was given |
| `request_control`, `release_control` | Ask for control, or give it back |
| `screenshot` | See the remote screen (remote RustDesk `1.4.0` or later) |
| `mouse`, `scroll` | Move, click, drag and scroll |
| `type_text`, `paste_text`, `press_key` | Enter text and press keys |
| `remote_action` | Send Ctrl+Alt+Del or lock the screen |

Screenshots and input work only while the agent is in control. The agent does not see your other sessions or your recent and saved peers.

## Security

- No network port is opened. The MCP client starts `rustdesk --mcp`, which talks to your running RustDesk through a local channel of your user account.
- Any program you run can start `rustdesk --mcp`, so read each request before you approve it.
- The agent connects only by RustDesk ID, through a server with a key, so that the remote computer is verified and the connection is end-to-end encrypted. Direct IP connections and self-hosted servers without a key are refused.
- What is on the remote screen reaches the AI service your client uses. Close what it should not see.
- Clipboard sync between the two computers continues while the agent is in control.
- All MCP clients you run talk to the same RustDesk, so they share its sessions and the control you gave.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| "RustDesk is not running, or its MCP server is turned off" | Start RustDesk, turn the server on, then restart the server in your MCP client |
| The session is reported as `unverified` | Use the RustDesk ID instead of an IP address, and set the key of your self-hosted server |
| The agent refuses a computer that has automatic OS login set | Connect to it yourself, then let the agent ask for control |
| The agent cannot type or click | Turn **View mode** off, and allow keyboard and mouse on the remote computer |
| Text does not appear in the remote application | Ask the agent to use `type_text` instead of `paste_text`, or the other way round |
| On Windows, an MCP client running as administrator cannot reach RustDesk | Run the MCP client without administrator rights |
| The agent cannot take a screenshot of another monitor | Select that monitor in the session window |

The portable Windows executable, AppImage and Flatpak cannot be used as the command. Install RustDesk from the `.exe` or `.msi` installer, or from the native Linux package.
