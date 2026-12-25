---
title: 存取控制
weight: 16
description: "設定 RustDesk Server Pro 的控制端登入要求，並透過使用者與裝置群組規則管理已指派及未指派裝置的存取權限。"
keywords: ["RustDesk 存取控制", "裝置存取權限", "使用者群組存取設定", "RustDesk Server Pro 權限", "裝置指派"]
---

存取控制決定誰可以透過 RustDesk Server Pro 連線到裝置。伺服器會依**控制端目前登入的帳號**與**遠端裝置的指派狀態**判斷是否允許連線。在網頁主控台將控制端裝置指派給某位使用者，並不會讓操作者自動登入該帳號。若要設定連線期間的檔案傳輸等操作權限，請參閱[控制角色](/docs/zh-tw/self-host/rustdesk-server-pro/control-role/)。

## 依裝置指派狀態決定存取權

已啟用的裝置分為**已指派**與**未指派**。若要存取已指派的裝置，操作者須先在控制端登入。如果裝置同時指派給使用者與裝置群組，只要其中一方授權即可存取。

![已指派裝置的存取權可來自裝置所屬使用者、群組內或跨使用者群組規則，或裝置群組對操作者本人或其群組的授權。未指派裝置可允許免登入、要求登入，或僅允許已登入的管理員存取。](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-access-branches-zh-tw.svg)

## 要求控制端登入後才能存取

1. 以管理員身分登入網頁主控台，開啟**設定 → 其他**。
2. 啟用**控制端必須登入才能連線**（Login is required on the control end before access），再按**提交**。
3. 在**發起連線的裝置**上開啟 RustDesk 用戶端，登入你的 RustDesk 帳號。如果工作階段已過期，請重新登入後再建立連線。

![已啟用控制端登入要求，下方另有僅允許管理員存取未指派裝置的開關](/docs/en/self-host/rustdesk-server-pro/permissions/images/require-login.png)

存取已指派給使用者或裝置群組的裝置，本來就需要登入。開啟登入要求後，**未指派裝置**（沒有使用者也沒有裝置群組）同樣需要登入才能存取。有同時連線數限制的授權一律要求登入，開關會鎖定為開啟。

依需要存取未指派裝置的人員選擇設定。

| 誰可以連線 | 設定 |
| --- | --- |
| 任何人，包括未登入的操作者 | 關閉兩個開關。此選項僅適用於沒有同時連線數限制的授權。 |
| 任何已登入的使用者 | 啟用**控制端必須登入才能連線**，並關閉**僅允許管理員存取未指派裝置**（Only admin can access unassigned devices）。 |
| 僅限已登入的管理員 | 啟用**僅允許管理員存取未指派裝置**。無論登入開關如何設定，這項限制都會生效。 |

## 裝置存取權限

在**裝置** 中按一下遠端裝置旁的**編輯**。選取**使用者**、**群組**（裝置群組）或兩者，再按**確定**。圖中將 *Office-PC-01* 同時指派給使用者 *morgan* 及裝置群組 *Office PCs*。

![裝置編輯視窗中，使用者為 morgan，裝置群組為 Office PCs](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-assignment.png)

一台裝置最多可指派給一位使用者及一個裝置群組。若要透過指令碼指派，請使用用戶端的 `--assign` 指令搭配 `--user_name` 或 `--device_group_name`。請參閱[透過命令列使用Token分配](/docs/zh-tw/self-host/rustdesk-server-pro/console/#透過命令列使用token分配)。

| 遠端裝置的指派狀態 | 誰可以連線 |
| --- | --- |
| 僅指派給使用者 | 該使用者，以及其使用者群組規則允許的操作者。 |
| 僅指派給裝置群組 | 裝置群組存取規則中列出的使用者，以及其中列出的使用者群組成員。 |
| 同時指派給使用者與裝置群組 | 透過任一指派關係獲得授權的操作者。 |
| 未指派 | 依上方兩項未指派裝置的存取設定決定。 |

已停用的裝置會拒絕連線。已停用的使用者無法發起連線，指派給該使用者的裝置也會拒絕連線，即使群組規則原本允許存取。

上述規則適用於建立新連線時。在既有的工作階段中，若啟用**設定 → 其他 → 允許互換控制端時略過存取控制**，即使登入要求或存取規則原本會封鎖反向連線，雙方仍可互換控制端。此選項預設關閉。已停用的裝置仍會拒絕連線。

### 登入和登出時保留裝置的使用者指派

需要 RustDesk Server Pro 1.8.9 或更新版本。

依預設，使用者在 RustDesk 用戶端登入或更新工作階段時，伺服器會將裝置指派給目前登入的使用者。登出時，伺服器會取消指派。

若要保留原本的指派，管理員可在網頁主控台的**設定 → 其他**中啟用**停用登入時自動將裝置指派給使用者及登出時自動解除指派**（Disable automatic device assignment to users on login and unassignment on logout），再按**提交**。

啟用後，即使其他使用者在 *Office-PC-01* 上登入、更新工作階段或登出，裝置仍指派給 *morgan*。原本未指派使用者的裝置也會維持原狀。管理員仍可手動指派使用者，或透過自訂用戶端的 `preset-user-name` 預先指派。

## 使用者群組存取設定

開啟**群組 → 使用者群組**，按一下目標群組旁的**編輯**。下列三項設定適用於指派給使用者的裝置。

- **允許群組內連線**（Allow connections within group） 允許成員連線到指派給同一群組其他成員的裝置。預設開啟，關閉後使用者仍可存取指派給自己的裝置。
- **允許連線到其他群組**（Allow connections to other groups） 指定本群組的成員可存取哪些其他群組成員的裝置。
- **允許來自其他群組的連線**（Allow connections from other groups） 指定哪些其他群組的成員可存取本群組成員的裝置。

例如，若要讓 *Support* 存取指派給 *Finance* 成員的裝置，請編輯 *Support*，在**允許連線到其他群組** 中加入 *Finance*，並按**確定** 儲存。你也可以編輯 *Finance*，在**允許來自其他群組的連線** 中加入 *Support*。同一條規則只需設定一次。若要允許反向存取，請再新增一條反方向的規則。

![Support 使用者群組允許連線到 Finance，允許來自其他群組的連線欄位為空白](/docs/en/self-host/rustdesk-server-pro/permissions/images/user-group-access.png)

## 裝置群組存取設定

透過裝置群組，可以一次授予多台裝置的存取權。本例中，*Support* 使用者群組的所有成員，以及個別指定的 *alex* 與 *sam*，都需要存取 *Office PCs* 中的所有裝置。

1. 開啟**群組 → 裝置群組**，按一下 *Office PCs* 旁的**編輯**。
2. 在**允許來自使用者群組的連線**（Allow connections from user groups） 中選取 *Support*，在**允許來自使用者的連線**（Allow connections from users） 中選取 *alex* 與 *sam*，再按**確定**。
3. 在**裝置** 中確認目標裝置的**群組** 欄位為 *Office PCs*。

![Office PCs 裝置群組允許 Support 使用者群組及個別使用者 alex 和 sam 連線](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-group-access.png)

將裝置加入 *Office PCs* 後，即使**使用者** 欄位空白，也屬於已指派裝置。若裝置同時指派給某位使用者，從裝置群組規則中移除 *Support* 後，透過該使用者所屬群組取得的授權仍然有效。

{{% notice note %}}
裝置群組功能需要 RustDesk 用戶端 1.3.8 以上版本，以及 RustDesk Server Pro 1.5.0 以上版本。
{{% /notice %}}
