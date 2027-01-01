---
title: Mac 
weight: 3
description: "RustDesk のMacに関するドキュメントです。インストール、設定、展開、トラブルシューティングのガイドを参照できます。"
keywords: ["rustdesk mac", "rustdesk macos", "rustdesk mac install", "rustdesk screen recording permission", "rustdesk accessibility permission", "rustdesk mac remote control"]
---

## macOS で RustDesk に必要なものは何ですか？

macOS では、アプリをインストールするだけでは不十分です。別の Mac を正しく遠隔操作するには、通常 RustDesk を `Applications` に移し、実行を許可し、`Accessibility`、`Screen Recording`、場合によっては `Input Monitoring` の権限も付与する必要があります。

## macOS のクイック回答

- `.dmg` から RustDesk を `Applications` にインストールします。
- Gatekeeper にブロックされた場合は、macOS のセキュリティ設定で許可します。
- 遠隔操作のために `Accessibility`（macOS 27.3 以降では「システムとアプリの保護の上書き」）と `Screen Recording`（macOS 15 以降では「画面収録とシステムオーディオ録音」）を付与します。
- キーボードやマウス入力がまだ動かない場合は、`Input Monitoring` も付与します。
- 権限をリセットしても反映されない場合は再起動してください。

## 重要な macOS 権限はどれですか？

| 権限 | 役割 |
| --- | --- |
| Accessibility | RustDesk がキーボードとマウス入力を操作できるようにする。macOS 27.0-27.2 では「デバイスの制御とデータへのアクセス」に名称変更され、macOS 27.3 以降では「システムとアプリの保護の上書き」に置き換えられた |
| Screen Recording | RustDesk がローカル画面を取得できるようにする。macOS 15 以降では「画面収録とシステムオーディオ録音」という名称 |
| Input Monitoring | 新しい macOS でローカル入力取得がまだ失敗する場合に必要 |

## インストール

.dmgファイルを開き、以下のように`RustDesk`を`アプリケーション`にドラッグします。

![](/docs/en/client/mac/images/dmg.png)

実行中のすべてのRustDeskを終了したことを確認してください。また、トレイに表示されているRustDeskサービスも終了してください。

![](/docs/en/client/mac/images/tray.png)

## RustDeskの実行を許可する

| ロックを解除して変更 | `App Storeと確認済みの開発者からのアプリケーションを許可`をクリック |
| --- | --- |
| ![](/docs/en/client/mac/images/allow2.png) | ![](/docs/en/client/mac/images/allow.png) |

## 権限を有効にする

### macOS 27.3 以降

macOS 27.3 では `Accessibility`（アクセシビリティ）が分割され、一般のアプリをそこに追加できなくなりました。代わりに、次の手順で RustDesk に操作の権限を付与してください。

1. システム設定 -> プライバシーとセキュリティ -> システムとアプリの保護の上書き（`System & App Protection Override`）を開きます。
2. 「+」をクリックし、RustDesk を選択します。
3. RustDesk が制御できるアプリを尋ねられたら、「システムの保護を回避」（`Override System Protections`）を選択し、確認画面で許可します。
4. RustDesk の「画面収録とシステムオーディオ録音」を有効にします。
5. RustDesk を終了し、再度起動します。

「入力監視」（`Input Monitoring`）は、キーボードやマウスの操作がまだ動作しない場合にのみ必要です。
### macOS 27.2 以前


同じ設定は、macOS 27.0-27.2 では「デバイスの制御とデータへのアクセス」、macOS 26 以前では以下で説明する `Accessibility`（アクセシビリティ）という名称です。

{{% notice note %}}
macOSのセキュリティポリシーの変更により、ローカル側で入力をキャプチャする私たちのAPIが機能しなくなりました。ローカルMac側で「入力監視」権限を有効にする必要があります。
こちらに従ってください
[https://github.com/rustdesk/rustdesk/issues/974#issuecomment-1185644923](https://github.com/rustdesk/rustdesk/issues/974#issuecomment-1185644923)。

バージョン1.2.4では、ツールバーのキーボードアイコンをクリックすることで表示される`Input source 2`を試すことができます。
{{% /notice %}}

画面をキャプチャするには、RustDeskに**アクセシビリティ**権限と**画面収録**権限を付与する必要があります。RustDeskが設定ウィンドウに案内します。

| RustDeskウィンドウ | 設定ウィンドウ |
| --- | --- |
| ![](/docs/en/client/mac/images/acc.png) | ![](/docs/en/client/mac/images/acc3.png?v2) |

設定ウィンドウで有効にしたにもかかわらず、RustDeskがまだ警告を表示する場合。設定ウィンドウから`-`ボタンで`RustDesk`を削除し、`+`ボタンをクリックして、`アプリケーション`から`RustDesk`を選択してください。

{{% notice note %}}
[https://github.com/rustdesk/rustdesk/issues/3261](https://github.com/rustdesk/rustdesk/issues/3261) <br>
その他の無力な試み： <br>
`tccutil reset ScreenCapture com.carriez.RustDesk` <br>
`tccutil reset Accessibility com.carriez.RustDesk` <br>
それでも再起動が必要です。
{{% /notice %}}

| `-`と`+`ボタン | `RustDesk`を選択 |
| --- | --- |
| ![](/docs/en/client/mac/images/acc2.png) | ![](/docs/en/client/mac/images/add.png?v2) |

**画面収録**権限についても上記の手順を繰り返してください。

![](/docs/en/client/mac/images/screen.png?v2)
