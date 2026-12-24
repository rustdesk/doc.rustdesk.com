---
title: MCP サーバー
description: "Claude や Codex などの AI エージェントが RustDesk 経由でリモートコンピューターを操作できるようにします。内蔵 MCP サーバーの有効化、MCP クライアントへの追加、承認と引き継ぎの仕組みを説明します。"
keywords: ["rustdesk mcp", "rustdesk mcp server", "rustdesk ai agent", "rustdesk claude", "rustdesk codex", "model context protocol remote desktop", "ai remote desktop control"]
weight: 5
---

RustDesk には [MCP](https://modelcontextprotocol.io) サーバーが内蔵されています。有効にすると、Claude や Codex などの AI エージェントが、お使いの RustDesk クライアントを通じてリモートコンピューターの画面を見て操作できます。接続のたびに、あなたの承認が必要です。

{{% notice note %}}
MCP サーバーは Windows、macOS、Linux のデスクトップクライアントに含まれ、バージョン `1.5.6` から利用できます。既定では無効です。リモートコンピューター側は通常の RustDesk クライアントだけでよく、追加の設定は不要です。
{{% /notice %}}

## 設定

### 1. サーバーを有効にする

設定 → 一般 を開き、**Enable MCP server** にチェックを入れます。カードに MCP クライアント用の設定とコピーボタンが表示されます。

![](/docs/en/client/mcp/images/settings.png)

### 2. MCP クライアントに RustDesk を追加する

パスは RustDesk のインストール先によって異なるため、カードに表示されたコマンドを使ってください。

**Claude Desktop と多くのクライアント**では、カードの JSON をそのまま使います：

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

### 3. 先に RustDesk を起動する

MCP クライアントを起動する前に、サーバーを有効にした状態で RustDesk を起動しておいてください。その後、エージェントに依頼します。例：*123456789 に接続して、バックアップが終わったか確認して。*

## 接続を承認する

エージェントが接続を開く前に、RustDesk が確認を求めます。ダイアログには接続先の ID が表示され、60 秒で期限切れになります。

![](/docs/en/client/mcp/images/request.png)

リモートコンピューターがパスワードや二要素認証コードを求めた場合は、RustDesk のウィンドウに入力してください。エージェントには見えません。

エージェントは、あなた自身が開いたセッションの操作を求めることもできます。この場合も承認が必要です。

## 操作を取り戻す

エージェントが操作している間、そのセッションへのあなたのキーボードとマウスの入力は止められ、バナーが表示されます。**Take over** をクリックすると、エージェントが止まり、自分で操作できます。

![](/docs/en/client/mcp/images/banner.png)

MCP クライアントを閉じても操作権は戻りません。Take over をクリックするか、サーバーを無効にしてください。

## エージェントができること

| ツール | 用途 |
| --- | --- |
| `connect`, `disconnect` | RustDesk ID を指定してセッションを開く、閉じる |
| `list_sessions`, `get_session` | エージェントが開いた、または操作を任されたセッションを確認する |
| `request_control`, `release_control` | 操作権を求める、返す |
| `screenshot` | リモート画面を見る（リモート側は RustDesk `1.4.0` 以降） |
| `mouse`, `scroll` | 移動、クリック、ドラッグ、スクロール |
| `type_text`, `paste_text`, `press_key` | テキストの入力とキー操作 |
| `remote_action` | Ctrl+Alt+Del の送信、または画面のロック |

スクリーンショットと入力は、エージェントが操作している間だけ使えます。ほかのセッションや、最近使った接続先、保存した接続先はエージェントには見えません。

## セキュリティ

- ネットワークポートは開きません。MCP クライアントが起動する `rustdesk --mcp` は、あなたのユーザーアカウント内のローカル通信で、実行中の RustDesk とやり取りします。
- あなたが実行するどのプログラムも `rustdesk --mcp` を起動できます。承認する前に、要求の内容を必ず確認してください。
- エージェントは、鍵が設定されたサーバーを経由し、RustDesk ID でのみ接続します。これにより接続先が検証され、通信はエンドツーエンドで暗号化されます。IP 直接接続と、鍵のないセルフホストサーバーは拒否されます。
- リモート画面の内容は、クライアントが使う AI サービスに送られます。見せたくないものは閉じておいてください。
- エージェントが操作している間も、2 台のコンピューター間のクリップボード同期は続きます。
- 実行しているすべての MCP クライアントは同じ RustDesk に接続するため、セッションと、あなたが渡した操作権を共有します。

## トラブルシューティング

| 問題 | 対処 |
| --- | --- |
| "RustDesk is not running, or its MCP server is turned off" | RustDesk を起動してサーバーを有効にし、MCP クライアント側でサーバーを再起動する |
| セッションが `unverified` と表示される | IP アドレスではなく RustDesk ID を使い、セルフホストサーバーの鍵を設定する |
| OS への自動ログインを設定したコンピューターをエージェントが拒否する | 自分で接続してから、エージェントに操作権を求めさせる |
| エージェントが入力やクリックをできない | **表示モード**をオフにし、リモートコンピューターでキーボードとマウスを許可する |
| リモートのアプリにテキストが表示されない | `paste_text` の代わりに `type_text`、またはその逆を使うようエージェントに頼む |
| Windows で、管理者として実行した MCP クライアントが RustDesk に接続できない | MCP クライアントを管理者権限なしで実行する |
| エージェントが別のモニターのスクリーンショットを取得できない | セッションウィンドウでそのモニターを選択する |

Windows のポータブル版、AppImage、Flatpak はコマンドとして使えません。`.exe` または `.msi` インストーラー、もしくは Linux のネイティブパッケージで RustDesk をインストールしてください。
