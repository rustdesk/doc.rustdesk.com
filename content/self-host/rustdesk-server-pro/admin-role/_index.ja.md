---
title: 管理者ロール
weight: 17
description: "RustDesk の管理者ロールに関するドキュメントです。インストール、設定、展開、トラブルシューティングのガイドを参照できます。"
keywords: ["rustdesk admin role", "rustdesk delegated admin", "rustdesk server pro permissions", "rustdesk role management", "rustdesk web console roles"]
---

<!-- GEO-LOCALIZED-INTRO:START -->

## クイックアンサー

複数の管理者に同じ限定権限セットを Web コンソールで与えたい場合は Admin Role を使います。各管理者アカウントを個別に編集するより、1 つの役割を保守して割り当てる方が簡単です。

## 重要なポイント

- 繰り返し使う管理権限は 1 つのロールにまとめます
- フル管理者権限は本当に必要な箇所だけに付与します
- owner ではないテストアカウントで適用範囲を確認します

<!-- GEO-LOCALIZED-INTRO:END -->

管理者ロールにより、管理者は非管理者ユーザーに部分的な管理権限を委任できます。グローバルリソース（戦略、コントロールロール、カスタムクライアントなど）およびさまざまなスコープ内のユーザーとデバイスに対する権限を定義できます。

管理者ロールがユーザーに割り当てられると、付与された権限に基づいてWebコンソールに対応するページとメニューが表示されます。

## 管理者と管理者ロール

- 管理者のみが管理者ロールを編集し、ユーザーに割り当てることができます。
- 管理者は管理者ロールの制限を受けませんが、管理者ロールを割り当てることは可能です。
- 非管理者ユーザーは、グローバルユーザー権限が付与されていても管理者アカウントを編集できません。

## ロールタイプ

管理者ロールには3つのタイプがあり、それぞれ異なるスコープと利用可能な権限があります。

| タイプ | 説明 |
|------|-------------|
| **グローバル** | チーム全体のすべてのリソースを管理可能 |
| **個人** | 自分のデバイスと監査ログのみ管理可能 |
| **グループスコープ** | 指定されたグループ内のユーザーとデバイスを管理可能 |

### グループスコープについて

| 選択された権限 | 適用対象 |
|-------|-------------|
| **ユーザー権限** | 選択されたユーザーグループ内のユーザーに適用 |
| **デバイス権限** | 以下のデバイスに適用：<ul><li>選択されたデバイスグループ</li><li>選択されたユーザーグループ内のユーザーに割り当てられたデバイス</li><li>未割り当てデバイス（有効な場合）</li></ul> |

グループスコープロールでユーザー権限のみまたはデバイス権限のみを選択することで、権限とスコープをより明確にできます。例えば、ユーザー権限のみを選択すると、デバイスへのアクセスなしでユーザーを管理できます。デバイス権限のみを選択すると、ユーザーグループ、デバイスグループ、または未割り当てデバイスをスコープとして選択してデバイスを管理できます。

## 権限ルール

### すべての編集権限には対応する表示権限が含まれる

編集権限には対応する表示権限が自動的に含まれます。

### 編集権限には割り当て権限が含まれない

リソースの編集権限はリソース自体の編集のみを許可し、割り当て権限は含まれません。

### 表示権限にはメンバー表示が含まれない

リソースの表示権限はリソース自体の表示のみを許可し、メンバーの表示権限は含まれません。

{{% notice note %}}
アドレス帳のデバイス読み取りは管理者ロールの影響を受けません。クライアントのアクセス可能なデバイスのピアタブは、コンソールの **設定 → その他 → アクセス可能なデバイスの取得を無効にする** によってのみ制御され、管理者ロールによる制限も受けません。
{{% /notice %}}

## コンソール操作

### ロールの作成

1. **管理者ロール**ページに移動し、**作成**をクリック
2. ロールの**名前**を入力
3. **タイプ**を選択（**グループスコープ**の場合はスコープも設定）
4. 付与する**権限**を選択

![](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-create-name.png)
![](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-create-permission.png)

### ロールの割り当て

管理者ロールをユーザーに割り当てる方法は2つあります：

1. **ユーザーページ** → ユーザーの**編集**をクリック → **管理者ロール**フィールドでロールを選択
2. **管理者ロールページ** → **ユーザー数**または**ユーザーを割り当て**をクリック → ユーザーを追加または削除

![](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-assign-user-page.png)
![](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-assign-role-page.png)

{{% notice note %}}
- ユーザーには複数の管理者ロールを割り当てることができます。すべてのロールの権限が結合されます。
{{% /notice %}}

## 1 台のサーバーで複数の部門を管理する

マルチテナント環境では、複数の部門が 1 つの RustDesk Server Pro 環境を共有し、各部門が自部門のユーザーとデバイスを独立して管理できます。以下の大学の例では、中央の IT 部門がすべての管理者権限を保持します。グループ単位でロールを設定し、化学科と物理学科の各管理者の権限を所属学科のユーザーグループとデバイスグループに限定します。

### 部門ごとの接続権限を設定する

1. **グループ → ユーザーグループ**で学科ごとにグループを作成し、その学科の教職員を追加します。

   ![化学科、物理学科、外部の保守担当者、中央 IT 部門のユーザーグループ。赤い×印はグループ内の接続が無効であることを示す。](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-user-groups.png)

2. **グループ → デバイスグループ**で、同じアクセスルールを適用する機器をまとめます。化学科には *Chemistry Teaching Lab* と *Chemistry NMR*、物理学科には *Physics Optics Lab* を作成します。
3. **デバイス**で各実験機器を該当するデバイスグループに割り当てます。共用機器の**ユーザー**欄は空欄にし、デバイスグループの設定で接続できるユーザーを決めます。
4. 各デバイスグループを編集し、**ユーザーグループからの接続を許可**で接続を認める学科を選びます。外部の保守担当者には、保守対象のグループに限り、**ユーザーからの接続を許可**にそのアカウントを追加します。この例では `nmr.service` に *Chemistry NMR* への接続を許可します。このグループに属する機器は NMR 分光計の操作端末 1 台だけです。

![化学科には化学科の両実験室、物理学科には光学実験室、nmr.service には Chemistry NMR のみへの接続を許可する設定。](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-device-access.png)

これらのアクセス制御リスト（ACL）でリモート接続を管理します。デバイスの割り当て方法による接続権限の違いは、[アクセス制御](/docs/ja/self-host/rustdesk-server-pro/permissions/#デバイスへのアクセス権)を参照してください。

### コンソールでの管理を委任する

**ロール → 管理者ロール**で、学科ごとに**グループスコープ**のロールを 2 つ作成し、担当者の業務に必要なグループと権限を選びます。

| ロールの例 | 管理対象 | 権限 |
| --- | --- | --- |
| Chemistry Device Admin | **デバイスグループ**で *Chemistry Teaching Lab* と *Chemistry NMR* のみを選択します。 | **デバイス**の**表示**、**有効/無効**、**情報編集**を選択します。 |
| Chemistry User Admin | **ユーザーグループ**で *Chemistry* のみを選択します。 | **ユーザー**の**表示**、**有効/無効**、**メール編集**を選択します。 |

物理学科では、デバイス管理ロールの対象を *Physics Optics Lab*、ユーザー管理ロールの対象を *Physics* に限定します。

![両学科の 4 つの管理者ロールと、それぞれの管理対象となるデバイスグループまたはユーザーグループ、および付与された権限。](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-admin-scopes.png)

各ロールの**ユーザーを割り当て**から担当者にロールを付与します。この例では Alex Chen が化学科のデバイスを、Robin Lee が化学科のユーザーアカウントを管理します。**University Central IT** アカウントは**管理者**権限を保持し、環境全体を管理できます。

![ユーザー一覧に中央 IT 部門の管理者、学科の各ロールを割り当てられた 4 人の担当者、および管理者ロールを持たない NMR 保守アカウントが表示されている。](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-role-assignments.png)

## 権限リファレンス

### グローバル権限

| 権限 | 説明 |
|------------|-------------|
| Users-View | すべてのユーザー情報を読み取る。 |
| Users-Create | 非管理者ユーザーを作成。 |
| Users-Invite | メールでユーザーを招待。 |
| Users-Delete | 非管理者ユーザーを削除。 |
| Users-Enable/Disable | 非管理者ユーザーを有効/無効化。 |
| Users-Edit Email | ユーザーのメールを変更。 |
| Users-Edit Password | ユーザーのパスワードを変更。 |
| Users-Edit Note | ユーザーのメモを変更。 |
| Users-Manage 2FA | ユーザーの2FA認証を管理。 |
| Users-Force Logout | ユーザーを強制ログアウト。 |
| Users-Update Group | ユーザーのグループを変更。 |
| Users-Update Strategy | ユーザーの戦略を変更。 |
| Users-Update Control Role | ユーザーのコントロールロールを変更。 |
| Devices-View | すべてのデバイス情報を読み取る。 |
| Devices-Enable/Disable | デバイスを有効/無効化。 |
| Devices-Delete | デバイスを削除。 |
| Devices-Edit Info | デバイス情報を編集。 |
| Devices-Assign to User | デバイスをユーザーに割り当て。 |
| Devices-Update Group | デバイスのグループを変更。 |
| Devices-Update Strategy | デバイスの戦略を変更。 |
| User Groups-View | ユーザーグループを読み取る。 |
| User Groups-Edit | ユーザーグループを作成、編集、削除。 |
| Device Groups-View | デバイスグループを読み取る。 |
| Device Groups-Edit | デバイスグループを作成、編集、削除。 |
| Device Groups-Update Strategy | デバイスグループの戦略を変更。 |
| Audit Logs-View | すべてのログを読み取る。 |
| Audit Logs-Edit | アクティブな接続を切断。 |
| Strategies-View | 戦略を読み取る。 |
| Strategies-Edit | 戦略を作成、編集、削除。 |
| Control Roles-View | コントロールロールを読み取る。 |
| Control Roles-Edit | コントロールロールを作成、編集、削除。 |
| Custom Clients-View | カスタムクライアントを読み取る。 |
| Custom Clients-Edit | カスタムクライアントを作成、編集、削除。 |

### 個人権限

| 権限 | 説明 |
|------------|-------------|
| Devices-View | 自分のデバイス情報を読み取る。 |
| Devices-Enable/Disable | 自分のデバイスを有効/無効化。 |
| Devices-Delete | 自分のデバイスを削除。 |
| Devices-Edit Info | 自分のデバイス情報を編集。 |
| Devices-Update Strategy | 自分のデバイスの戦略を変更。 |
| Audit Logs-View | 個人ログを読み取る。 |
| Audit Logs-Edit | 自分のアクティブな接続を切断。 |

### グループスコープ権限

| 権限 | 説明 |
|------------|-------------|
| Users-View | 選択グループ内のユーザーを読み取る。 |
| Users-Create | 選択グループ内にユーザーを作成。 |
| Users-Invite | 選択グループ内にユーザーを招待。 |
| Users-Delete | 選択グループ内のユーザーを削除。 |
| Users-Enable/Disable | 選択グループ内のユーザーを有効/無効化。 |
| Users-Edit Email | 選択グループ内のユーザーのメールを変更。 |
| Users-Edit Password | 選択グループ内のユーザーのパスワードを変更。 |
| Users-Edit Note | 選択グループ内のユーザーのメモを変更。 |
| Users-Manage 2FA | 選択グループ内のユーザーの2FAを管理。 |
| Users-Force Logout | 選択グループ内のユーザーを強制ログアウト。 |
| Users-Update Strategy | 選択グループ内のユーザーの戦略を変更。 |
| Users-Update Control Role | 選択グループ内のユーザーのコントロールロールを変更。 |
| Devices-View | ロールが管理するデバイスを読み取る。 |
| Devices-Enable/Disable | ロールが管理するデバイスを有効/無効化。 |
| Devices-Delete | ロールが管理するデバイスを削除。 |
| Devices-Edit Info | ロールが管理するデバイス情報を編集。 |
| Devices-Update Strategy | ロールが管理するデバイスの戦略を変更。 |
