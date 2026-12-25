---
title: 進階設定
weight: 49
description: "RustDesk 的進階設定文檔，提供安裝、設定、部署與疑難排解指南。"
keywords: ["rustdesk advanced settings", "rustdesk custom client settings", "rustdesk privilege levels", "rustdesk override settings", "rustdesk default settings"]
---

<!-- GEO-LOCALIZED-INTRO:START -->

## 快速回答

RustDesk 自訂客戶端中的進階設定允許管理員在發佈前預先定義、建議或鎖定選項。它適合用來讓受管裝置上的安全策略與介面行為保持一致。

## 關鍵重點

- 較高優先順序的設定會覆蓋較低優先順序的值
- 強制設定會阻止終端使用者修改關鍵選項
- 在大規模推送相同設定前，先用一台範例客戶端測試

<!-- GEO-LOCALIZED-INTRO:END -->

所有自訂用戶端中的進階設定都在這裡涵蓋。

## 設定的權限層級

有四種類型的設定：

1. 覆蓋設定，在`Web控制台` → `自訂用戶端`中
2. 預設設定，在`Web控制台` → `自訂用戶端`中
3. 使用者設定，在RustDesk用戶端中
4. 策略設定，在`Web控制台` → `策略`中

這些設定的權限層次結構如下：`覆蓋 > 策略 > 使用者 > 預設`。

## 安全設定

### access-mode

設定傳入連接的存取模式（權限）。

**位置**：

1. **桌面** 設定 → 安全 → 權限
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | custom, full, view | custom | `access-mode=custom` |

### enable-keyboard

啟用傳入連接的鍵盤/滑鼠輸入。

**位置**：

1. **桌面** 設定 → 安全 → 權限 → 啟用鍵盤
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | Y | `enable-keyboard=Y` |

### enable-clipboard

啟用傳入連接的複製和貼上。

**位置**：

1. **桌面** 設定 → 安全 → 權限 → 啟用剪貼簿
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | Y | `enable-clipboard=Y` |

### enable-file-transfer

啟用傳入連接的檔案複製貼上或檔案傳輸（會話）。

**位置**：

1. **桌面** 設定 → 安全 → 權限 → 啟用檔案傳輸
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | Y | `enable-file-transfer=Y` |


### enable-camera

啟用傳入連接的攝影機。

**位置**：

1. **桌面** 設定 → 安全 → 權限 → 啟用攝影機
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | Y | `enable-camera=Y` |

### enable-terminal

為傳入連線啟用終端。

**位置**:

**桌面端** 設定 → 安全 → 權限 → 啟用終端

| 是否需要安裝 | 可選值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | Y | `enable-terminal=Y` |

### enable-remote-printer

為傳入連線啟用遠端印表機。

**位置**：

1. **Windows** 設定 → 安全 → 權限 → 啟用遠端印表機

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | Y | `enable-remote-printer=Y` |

### enable-audio

啟用音訊記錄並傳輸到對等端。

**位置**：

1. **桌面** 設定 → 安全 → 權限 → 啟用音訊
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | Y | `enable-audio=Y` |

### enable-tunnel

啟用TCP通道。

**位置**：

1. **桌面** 設定 → 安全 → 權限 → 啟用TCP通道
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | Y | `enable-tunnel=Y` |

### enable-remote-restart

啟用控制端重啟。

**位置**：

1. **桌面** 設定 → 安全 → 權限 → 啟用遠端重啟
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | Y | `enable-remote-restart=Y` |

### enable-record-session

啟用會話錄製。

**位置**：

1. **桌面** 設定 → 安全 → 權限 → 啟用錄製會話
2. **行動裝置** 設定 → 螢幕分享 → 啟用錄製會話

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | Y | `enable-record-session=Y` |

### enable-block-input

啟用控制端阻擋其他使用者的輸入。

**位置**：

1. **桌面** 設定 → 安全 → 權限 → 啟用阻擋使用者輸入（僅Windows）
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | Y | `enable-block-input=Y` |

### enable-privacy-mode

控制受控端是否允許控制端使用隱私模式。

這不同於 [`privacy-mode`](#privacy-mode)：後者會為每個對等端設定首次連接後的預設隱私模式行為，而 `enable-privacy-mode` 控制是否允許使用隱私模式。

**位置**：

1. **桌面** 設定 → 安全 → 權限 → 啟用隱私模式

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | Y | `enable-privacy-mode=Y` |

### allow-remote-config-modification

允許控制端更改受控RustDesk UI中的設定。

**位置**：

1. **桌面** 設定 → 安全 → 權限 → 啟用遠端組態修改
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `allow-remote-config-modification=Y` |

### enable-lan-discovery

允許區域網路對等端發現我。

啟用區域網路發現後，如果本地支援，[WOL](https://en.wikipedia.org/wiki/Wake-on-LAN)可以工作。

**位置**：

1. **桌面** 設定 → 安全 → 安全 → 拒絕區域網路發現
2. **行動裝置** 設定 → 螢幕分享 → 拒絕區域網路發現

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 是 | Y, N | Y | `enable-lan-discovery=Y` |

### direct-server

啟用直接IP存取。

**位置**：

1. **桌面** 設定 → 安全 → 安全 → 啟用直接IP存取
2. **行動裝置** 設定 → 螢幕分享 → 直接IP存取

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `direct-server=Y` |

### direct-access-port

直接IP存取連接埠。

**位置**：

1. **桌面** 設定 → 安全 → 安全 → 直接IP存取連接埠（勾選「啟用直接IP存取」時顯示）
2. **行動裝置** 設定 → 螢幕分享 → 直接IP存取

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 |  | 21118 | `direct-access-port=21118` |

### ip-blacklist

如果來源 IP 在黑名單中，即使白名單（`whitelist`）也包含該位址，受控端仍會拒絕連線。

透過 Server Pro 策略設定 `ip-blacklist` 時，受控端必須包含 [PR #17759](https://github.com/rustdesk/rustdesk/pull/17759) 的變更。舊版用戶端會忽略此規則，且不會顯示警告。

**位置**

1. **桌面** 設定 → 安全 → 安全 → 封鎖黑名單上的 IP 連線
2. **行動裝置** 設定 → 螢幕分享 → 封鎖黑名單上的 IP 連線

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | IPv4、IPv6 位址或 CIDR 網段，以半形逗號分隔 | 留空或填入 `,`（停用） | `ip-blacklist=192.0.2.7,203.0.113.0/24,2001:db8::/64` |

### whitelist

使用IP白名單。

**位置**：

1. **桌面** 設定 → 安全 → 安全 → 使用IP白名單
2. **行動裝置** 設定 → 螢幕分享 → 使用IP白名單

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | `,` 或 `<ip1>,<ip2>,<ip3>` | `,` 表示無過濾 | `whitelist=,` |

支援 CIDR 寫法，例如 `whitelist=192.168.1.0/24,10.0.0.5`。

### id-whitelist

使用 ID 白名單。只有清單中的 ID 才能連線到本裝置。

支援萬用字元：`*` 符合任意數量的字元，`?` 符合單一字元。比對不區分大小寫。

**注意**：ID 由對端用戶端回報，因此它不是驗證機制。白名單用於減少暴露面，不能取代密碼或 2FA。

**位置**：

1. **桌面** 設定 → 安全 → 安全 → 只允許白名單上的 ID 進行連線
2. **行動裝置** 設定 → 螢幕分享 → 只允許白名單上的 ID 進行連線

| 安裝需要 | 值 | 預設值 | 範例 | 版本 |
| :------: | :------: | :------: | :------: | :------: |
| 否 | `,` 或 `<id1>,<id2>,<id3>` | `,` 表示無過濾 | `id-whitelist=123456789,98765432?,abc*` | >= 1.5.0 |

### allow-auto-disconnect & auto-disconnect-timeout

在使用者無活動一段時間後自動關閉傳入會話。

**位置**：

1. **桌面** 設定 → 安全 → 安全 → 使用者無活動時自動關閉傳入會話
2. **行動裝置** 設定 → 螢幕分享 → 使用者無活動時自動關閉傳入會話

| 選項 | 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: | :------: |
| allow-auto-disconnect | 否 | Y, N | N | `allow-auto-disconnect=Y` |
| auto-disconnect-timeout | 否 | 逾時分鐘數 | 10 | `auto-disconnect-timeout=10` |

### allow-only-conn-window-open

僅在RustDesk視窗開啟時允許連接。

**位置**：

1. **桌面** 設定 → 安全 → 安全 → 僅在RustDesk視窗開啟時允許連接
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 是 | Y, N | N | `allow-only-conn-window-open=N` |

### approve-mode

透過密碼或手動點擊接受傳入連接。

**位置**：

1. **桌面** 設定 → 安全 → 密碼 → 下拉框
2. **行動裝置** 螢幕分享 → 右上角下拉選單

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | password, click, password-click | password-click | `approve-mode=password-click` |

### verification-method

可以使用什麼類型的密碼，`臨時密碼`是指一次性隨機密碼。

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | use-temporary-password, use-permanent-password, use-both-passwords | use-both-passwords | `verification-method=use-permanent-password` |

### temporary-password-length

1. **桌面端** 設定 → 安全 → 密碼 → 一次性密碼長度
2. **行動端** 分享畫面 → 右上角下拉選單 → 一次性密碼長度

臨時密碼的長度。

| 是否需要安裝 | 可選值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | 6, 8, 10 | 6 | `temporary-password-length=6` |

### proxy-url

代理 URL。

目前支援`http`和`socks5`。

**位置**：

1. **桌面** 設定 → 網路 → 代理 → Socks5/Http(s)代理
2. **行動裝置**

範例：

1. **http** `proxy-url=http://192.168.0.2:12345`
2. **https** `proxy-url=https://192.168.0.2:12345`
3. **socks5** `proxy-url=socks5://192.168.0.2:1080`

### proxy-username & proxy-password

代理使用者名稱和密碼。

**位置**：

1. **桌面** 設定 → 網路 → 代理 → Socks5/Http(s)代理
2. **行動裝置**

| 選項 | 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: | :------: |
| proxy-username | 否 | | | `proxy-username=user` |
| proxy-password | 否 | | | `proxy-password=pass` |

## 一般設定

### theme

控制RustDesk用戶端的UI主題。

**位置**：

1. **桌面** 設定 → 一般 → 主題
2. **行動裝置** 設定 → 設定 → 主題

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | dark, light, system | system | `theme=system` |

### lang

控制RustDesk用戶端的語言。

**位置**：

1. **桌面** 設定 → 一般 → 語言
2. **行動裝置** 設定 → 設定 → 語言

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | default, ar, bg, ... | default | `lang=default` |

目前可用的語言有：

ar, bg, ca, cs, da, de, el, en, eo, es, et, fa, fr, he, hr, hu, id, it, ja, ko, kz, lt, lv, nb, nl, pl, pt, ro, ru, sk, sl, sq, sr, sv, th, tr, uk, vn, zh-cn, zh-tw

您可以查看代碼中的[LANGS](https://github.com/rustdesk/rustdesk/blob/master/src/lang.rs#L45)獲取最新的語言清單。

### allow-auto-record-incoming

自動錄製傳入會話。

**位置**：

1. **桌面** 設定 → 一般 → 錄製 → 自動錄製傳入會話
2. **行動裝置** 設定 → 錄製 → 自動錄製傳入會話

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `allow-auto-record-incoming=Y` |

### allow-auto-record-outgoing

自動錄製傳出會話。

**位置**：

1. **桌面** 設定 → 一般 → 錄製 → 自動錄製傳出會話
2. **行動裝置** 設定 → 錄製 → 自動錄製傳出會話

| 安裝需要 | 值 | 預設值 | 範例 | 版本 |
| :------: | :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `allow-auto-record-outgoing=Y` | >= 1.3.2 |

### hide-recording-button

在控制端的遠端會話中隱藏錄製按鈕。這不會停用錄製。如果已啟用自動錄製傳出會話，會話仍會被錄製，但使用者無法從會話工具列停止錄製。

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `hide-recording-button=Y` |

### video-save-directory

儲存錄製影片的目錄。

對於已安裝的 Windows 服務在被控端進行的錄影，請使用 [`windows-service-video-save-directory`](#windows-service-video-save-directory)。

**位置**：

1. **桌面** 設定 → 一般 → 錄製 → 影片儲存目錄
2. **行動裝置** 設定 → 錄製

預設值：

1. **macOS** ~/Movies/**app_name**
2. **Linux** ~/Videos/**app_name**
3. **Windows** %USERPROFILE%\Videos\\**app_name**
4. **Android** /Storage/emulated/0/**app_name**/ScreenRecord

**注意**：替換**app_name**表示目前應用程式名稱。

### windows-service-video-save-directory

已安裝的 Windows 用戶端作為服務執行時，用於儲存錄影的目錄。路徑必須是絕對路徑。空白或相對路徑將被忽略，RustDesk 會改用預設目錄。

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 是 | Windows 絕對路徑 | `<系統磁碟>\ProgramData\<app_name>\recording` | `windows-service-video-save-directory=D:\RustDesk\recordings` |

### allow-auto-update

允許自動更新。啟用後，當有新版本發布時，用戶端會自動從 GitHub 官方發布頁面下載並安裝最新版本。

此設定僅在 Windows 下，且連線類型設為雙向 (Bidirectional) 或入站 (Incoming) 時生效，對出站 (Outgoing) 不生效。

**位置**：

1. **Windows** 設定 → 一般 → 其他 → 自動更新

| 安裝需要 | 值 | 預設值 | 範例 | 版本 |
| :------: | :------: | :------: | :------: | :------: |
| 是 | Y, N | N | `allow-auto-update=Y` | >= 1.4.6 |

### enable-confirm-closing-tabs

控制是否在關閉所有遠端標籤之前顯示確認對話框。

**位置**：

1. **桌面** 設定 → 一般 → 其他 → 關閉多個標籤前確認
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | Y | `enable-confirm-closing-tabs=Y` |

### allow-close-other-connections-on-remote-desktop-window-close

在控制端的原生 Flutter 用戶端將此本機選項設為 `Y`。手動關閉某台裝置的最後一個遠端桌面分頁或視窗時，用戶端也會關閉與該裝置之間的檔案傳輸、相機工作階段、終端機、TCP 通道和 RDP 連線。其他裝置的連線不受影響。

若同一裝置仍有其他桌面檢視開啟，或桌面連線只是暫時中斷，則不會觸發此選項。 [PR #17447](https://github.com/rustdesk/rustdesk/pull/17447)

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `allow-close-other-connections-on-remote-desktop-window-close=Y` |

### enable-abr

啟用自適應位元率。

**位置**：

1. **桌面** 設定 → 一般 → 其他 → 自適應位元率
2. **行動裝置** 設定 → 螢幕分享 → 自適應位元率（測試版）

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | Y | `enable-abr=Y` |

### allow-remove-wallpaper

在傳入會話期間移除桌布。

**位置**：

1. **桌面** 設定 → 一般 → 其他 → 傳入會話期間移除桌布
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `allow-remove-wallpaper=N` |

### enable-open-new-connections-in-tabs

控制是否使用新標籤或新視窗開啟新連接。

**位置**：

1. **桌面** 設定 → 一般 → 其他 → 在新標籤中開啟連接
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | Y | `enable-open-new-connections-in-tabs=Y` |

### allow-always-software-render

始終使用軟體渲染。

**位置**：

1. **桌面** 設定 → 一般 → 其他 → 始終使用軟體渲染
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `allow-always-software-render=N` |

### enable-hwcodec

啟用硬體編碼以使畫面更流暢。

**位置**：

1. **桌面**
2. **行動裝置** 設定 → 硬體編解碼器

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | Y | `enable-hwcodec=Y` |

### peer-card-ui-type

控制對等端卡片的檢視，包括「大磚塊」、「小磚塊」和「清單」。

**位置**：

1. **桌面** 首頁 → 對等端面板 → 右上角網格圖示
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | 0, 1, 2 | 0 | `peer-card-ui-type=0` |

**0** 大磚塊  
**1** 小磚塊  
**2** 清單

### peer-sorting

控制對等端卡片的排序。

**位置**：

1. **桌面** 首頁 → 對等端面板 → 右上角排序圖示
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Remote ID, Remote Host, Username | Remote ID | `peer-sorting=Remote ID` |

### sync-ab-with-recent-sessions

控制是否將通訊錄與最近會話同步。

**位置**：

1. **桌面** 首頁 → 對等端面板 → 通訊錄 → 標籤 → 下拉選單 → 與最近會話同步
2. **行動裝置** 首頁 → 對等端面板 → 通訊錄 → 標籤 → 下拉選單 → 與最近會話同步

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `sync-ab-with-recent-sessions=N` |

### sync-ab-tags

控制是否對通訊錄標籤進行排序。

**位置**：

1. **桌面** 首頁 → 對等端面板 → 通訊錄 → 標籤 → 下拉選單 → 標籤排序
2. **行動裝置** 首頁 → 對等端面板 → 通訊錄 → 標籤 → 下拉選單 → 標籤排序

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `sync-ab-tags=N` |

### filter-ab-by-intersection

按標籤交集過濾通訊錄。

**預覽**：[PR #5985](https://github.com/rustdesk/rustdesk/pull/5985)

**位置**：

1. **桌面** 首頁 → 對等端面板 → 通訊錄 → 標籤 → 下拉選單 → 按交集過濾
2. **行動裝置** 首頁 → 對等端面板 → 通訊錄 → 標籤 → 下拉選單 → 按交集過濾

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `filter-ab-by-intersection=N` |

### use-texture-render

**位置**:

**桌面端** 設定 → 通用 → 其他 → 使用紋理渲染

使用紋理渲染可以使畫面更流暢。如果遇到渲染問題，可以嘗試禁用此選項。僅在桌面端可用。

| 可選值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | linux:Y, macOS:N, win7:N, win10+:Y | `use-texture-render=Y` |

### enable-tcp-punch

啟用 TCP 打洞。使用自架伺服器或公共伺服器時均預設啟用。

**位置**:

1. **桌面端** 設定 → 通用 → 其他 → 啟用 TCP 打洞
2. **行動端** 設定 → 啟用 TCP 打洞

自 RustDesk 1.5.0 起可用

| 可選值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | Y | `enable-tcp-punch=N` |

### enable-udp-punch

**位置**:

**桌面端** 設定 → 通用 → 其他 → 啟用 UDP 打洞
**行動端** 設定 → 啟用 UDP 打洞

自 RustDesk 1.4.1, RustDesk Server Pro 1.6.2 起可用

| 可選值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | selfhost:N, 其他:Y | `enable-udp-punch=N` |

### enable-ipv6-punch

**位置**:

**桌面端** 設定 → 通用 → 其他 → 啟用 IPv6 P2P 連線
**行動端** 設定 → 通用 → 其他 → 啟用 IPv6 P2P 連線

自 RustDesk 1.4.1, RustDesk Server Pro 1.6.2 起可用

| 可選值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | selfhost:N, 其他:Y | `enable-ipv6-punch=N` |

### enable-webrtc

啟用 WebRTC P2P 連線。與 UDP 打洞和 IPv6 P2P 連線一樣，使用自架伺服器時預設停用。設定 `enable-webrtc=Y` 可明確啟用。

**位置**:

1. **桌面端** 設定 → 通用 → 其他 → 啟用 WebRTC P2P 連線
2. **行動端** 設定 → 啟用 WebRTC P2P 連線

自 RustDesk 1.5.0, RustDesk Server Pro 1.8.7 起可用

| 可選值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | selfhost:N, 其他:Y | `enable-webrtc=Y` |

### relay-fallback-delay

指定已建立的中繼連線在被使用前等待 WebRTC 直連的時間，單位為秒。調大此值可給較慢的直連更多時間；調小則可在無法建立直連時更快使用中繼。

僅在啟用 WebRTC（`enable-webrtc`）時生效。停用 WebRTC 時，桌面用戶端會隱藏此輸入框。留空使用預設值 2.5 秒。無效值、零或負數也會使用預設值。

**位置**:

**桌面端** 設定 → 通用 → 其他 → 啟用 WebRTC P2P 連線 → 回退到中繼前的等待時間（秒）

自 RustDesk 1.5.0 起可用

| 可選值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| 正數（秒），或留空 | 2.5 | `relay-fallback-delay=2.5` |

### api-idle-heartbeat-interval-seconds

設定用戶端在沒有進行中的工作階段時，向 API 伺服器傳送心跳訊號的間隔。延長間隔可減少計量付費連線的流量。工作階段進行期間，用戶端每 3 秒傳送一次心跳訊號。此設定適用於桌面版和 Android 用戶端。

自 RustDesk 1.5.4 起可用

| 可選值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| 15 至 300 秒（整數） | 15 | `api-idle-heartbeat-interval-seconds=60` |

## 顯示設定

### view-only

此選項將為每個對等端在首次連接後設定「僅檢視」選項。

然後每個對等端設定中的「僅檢視」選項將控制連接是否為僅檢視模式。

**位置**：

1. **桌面** 設定 → 顯示 → 其他預設選項 → 檢視模式
2. **行動裝置** 設定 → 顯示設定 → 其他預設選項 → 檢視模式

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `view-only=Y` |

### show-monitors-toolbar

控制是否在工具列中顯示監視器。

![show-monitors-toolbar](/docs/en/self-host/client-configuration/advanced-settings/images/show-monitors-toolbar.png)

**位置**：

1. **桌面** 設定 → 顯示 → 其他預設選項 → 顯示監視器工具列
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `show-monitors-toolbar=Y` |

### collapse-toolbar

控制連接後遠端工具列是否摺疊。

**位置**：

1. **桌面** 設定 → 顯示 → 其他預設選項 → 摺疊工具列
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `collapse-toolbar=Y` |

### show-remote-cursor

此選項將為每個對等端在首次連接後設定「顯示遠端游標」選項。

然後每個對等端設定中的「顯示遠端游標」選項將控制是否在遠端控制頁面中顯示遠端游標。

**位置**：

1. **桌面** 設定 → 顯示 → 其他預設選項 → 顯示遠端游標
2. **行動裝置** 設定 → 顯示設定 → 其他預設選項 → 顯示遠端游標

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `show-remote-cursor=N` |

### follow-remote-cursor

此選項將為每個對等端在首次連接後設定「跟隨遠端游標」選項。

然後每個對等端設定中的「跟隨遠端游標」選項將控制是否跟隨遠端游標。

**預覽**：[PR 7717](https://github.com/rustdesk/rustdesk/pull/7717)

**位置**：

1. **桌面** 設定 → 顯示 → 其他預設選項 → 跟隨遠端游標
2. **行動裝置** 設定 → 顯示設定 → 其他預設選項 → 跟隨遠端游標

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `follow-remote-cursor=Y` |

### follow-remote-window

此選項將為每個對等端在首次連接後設定「跟隨遠端視窗」選項。

然後每個對等端設定中的「跟隨遠端視窗」選項將控制是否跟隨遠端視窗。

**預覽**：[PR 7717](https://github.com/rustdesk/rustdesk/pull/7717)

**位置**：

1. **桌面** 設定 → 顯示 → 其他預設選項 → 跟隨遠端視窗焦點
2. **行動裝置** 設定 → 顯示設定 → 其他預設選項 → 跟隨遠端視窗焦點

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `follow-remote-window=Y` |

### zoom-cursor

此選項將為每個對等端在首次連接後設定「縮放游標」選項。

每個對等端設定中的「縮放游標」選項將控制游標是否根據目前影像縮放進行縮放。

**位置**：

1. **桌面** 設定 → 顯示 → 其他預設選項 → 縮放游標
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `zoom-cursor=Y` |

### show-quality-monitor

此選項將為每個對等端在首次連接後設定「顯示品質監視器」選項。

每個對等端設定中的「顯示品質監視器」選項將控制是否顯示品質監視器。

**位置**：

1. **桌面** 設定 → 顯示 → 其他預設選項 → 顯示品質監視器
2. **行動裝置** 設定 → 顯示設定 → 其他預設選項 → 顯示品質監視器

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `show-quality-monitor=Y` |

### disable-audio

此選項將為每個對等端在首次連接後設定「禁用音訊」選項。

每個對等端設定中的「禁用音訊」選項將控制是否播放聲音。

**位置**：

1. **桌面** 設定 → 顯示 → 其他預設選項 → 靜音
2. **行動裝置** 設定 → 顯示設定 → 其他預設選項 → 靜音

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `disable-audio=Y` |

### enable-file-copy-paste

此選項將為每個對等端在首次連接後設定「啟用檔案複製貼上」選項。

每個對等端設定中的「啟用檔案複製貼上」選項將控制是否在連接中啟用檔案複製貼上。

**位置**：

1. **桌面** 設定 → 顯示 → 其他預設選項 → 啟用檔案複製貼上（僅Windows）
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `enable-file-copy-paste=Y` |

### disable-clipboard

此選項將為每個對等端在首次連接後設定「禁用剪貼簿」選項。

每個對等端設定中的「禁用剪貼簿」選項將控制是否啟用文字複製貼上。

**位置**：

1. **桌面** 設定 → 顯示 → 其他預設選項 → 禁用剪貼簿
2. **行動裝置** 設定 → 顯示設定 → 其他預設選項 → 禁用剪貼簿

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `disable-clipboard=Y` |

### lock-after-session-end

此選項將為每個對等端在首次連接後設定「會話結束後鎖定」選項。

每個對等端設定中的「會話結束後鎖定」選項將控制會話結束後是否鎖定對等機器。

**位置**：

1. **桌面** 設定 → 顯示 → 其他預設選項 → 會話結束後鎖定
2. **行動裝置** 設定 → 顯示設定 → 其他預設選項 → 會話結束後鎖定

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `lock-after-session-end=Y` |

### privacy-mode

此選項將為每個對等端在首次連接後設定「隱私模式」選項。

每個對等端設定中的「隱私模式」選項將控制連接後是否使用隱私模式。

**位置**：

1. **桌面** 設定 → 顯示 → 其他預設選項 → 隱私模式
2. **行動裝置** 設定 → 顯示設定 → 其他預設選項 → 隱私模式

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `privacy-mode=Y` |

### i444

此選項將為每個對等端在首次連接後設定「i444」選項。

每個對等端設定中的「i444」選項將控制是否使用真彩色。

**位置**：

1. **桌面** 設定 → 顯示 → 其他預設選項 → 真彩色（4:4:4）
2. **行動裝置** 設定 → 顯示設定 → 其他預設選項 → 真彩色（4:4:4）

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `i444=Y` |

### reverse-mouse-wheel

此選項將為每個對等端在首次連接後設定「反轉滑鼠滾輪」選項。

每個對等端設定中的「反轉滑鼠滾輪」選項將控制是否反轉滑鼠滾輪。

**位置**：

1. **桌面** 設定 → 顯示 → 其他預設選項 → 反轉滑鼠滾輪
2. **行動裝置** 設定 → 顯示設定 → 其他預設選項 → 反轉滑鼠滾輪

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `reverse-mouse-wheel=Y` |

### swap-left-right-mouse

此選項將為每個對等端在首次連接後設定「交換左右滑鼠按鈕」選項。

每個對等端設定中的「交換左右滑鼠按鈕」選項將控制是否交換左右滑鼠按鈕。

**位置**：

1. **桌面** 設定 → 顯示 → 其他預設選項 → 交換左右滑鼠按鈕
2. **行動裝置** 設定 → 顯示設定 → 其他預設選項 → 交換左右滑鼠按鈕

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `swap-left-right-mouse=Y` |

### displays-as-individual-windows

此選項將為每個對等端在首次連接後設定「顯示為個別視窗」選項。

每個對等端設定中的「顯示為個別視窗」選項將控制是否將顯示器顯示為個別的視窗。

**預覽**：[PR 5945](https://github.com/rustdesk/rustdesk/pull/5945)

**位置**：

1. **桌面** 設定 → 顯示 → 其他預設選項 → 將顯示器顯示為個別視窗
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `displays-as-individual-windows=Y` |

### use-all-my-displays-for-the-remote-session

此選項將為每個對等端在首次連接後設定「使用所有的螢幕用於遠端連線」選項。

每個對等端設定中的「使用所有的螢幕用於遠端連線」選項將控制是否為遠端連線使用我的所有螢幕。

**預覽**：[PR 6064](https://github.com/rustdesk/rustdesk/pull/6064)

**位置**:

1. **桌面端** 設定 → 顯示 → 其他預設選項 → 使用所有的螢幕用於遠端連線
2. **行動端** 設定 → 顯示設定 → 其他預設選項 → 使用所有的螢幕用於遠端連線

| 是否需要安裝 | 可選值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `use-all-my-displays-for-the-remote-session=Y` |

### keyboard-mode

為尚未儲存鍵盤模式的遠端裝置設定預設鍵盤模式。

**桌面版和網頁版** 設定 → 顯示 → 鍵盤模式

自 RustDesk 1.5.4 起可用

| 需要安裝 | 可選值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | `map`, `translate`, `legacy` | `map` | `keyboard-mode=translate` |

### view-style

此選項將為每個對等端在首次連接後設定「檢視樣式」選項。

每個對等端設定中的「檢視樣式」選項將控制檢視樣式。

**位置**：

1. **桌面** 設定 → 顯示 → 預設檢視樣式
2. **行動裝置** 設定 → 顯示設定 → 預設檢視樣式

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | original, adaptive | original | `view-style=original` |

### scroll-style

此選項將為每個對等端在首次連接後設定「滾動樣式」選項。

每個對等端設定中的「滾動樣式」選項將控制滾動樣式。

**位置**：

1. **桌面** 設定 → 顯示 → 預設滾動樣式
2. **行動裝置**

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | scrollauto, scrollbar, scrolledge | scrollauto | `scroll-style=scrollauto` |

**注意**：`scrolledge` 選項從 RustDesk 1.4.4 開始可用。

### edge-scroll-edge-thickness

此選項控制當 `scroll-style` 設定為 `scrolledge` 時的邊緣厚度。邊緣厚度決定了螢幕邊緣可滾動區域的大小。

此選項僅在 `scroll-style=scrolledge` 時有效。

**位置**：

1. **桌面** 設定 → 顯示 → 邊緣滾動邊緣厚度

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | 20-150 | 100 | `edge-scroll-edge-thickness=100` |

**注意**：此選項從 RustDesk 1.4.4 開始可用。

### image-quality

此選項將為每個對等端在首次連接後設定「影像品質」選項。

每個對等端設定中的「影像品質」選項將控制影像品質。

**位置**：

1. **桌面** 設定 → 顯示 → 預設影像品質
2. **行動裝置** 設定 → 顯示設定 → 預設影像品質

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | best, balanced, low, custom | balanced | `image-quality=balanced` |

### custom-image-quality

此選項將為每個對等端在首次連接後設定「自訂影像品質」選項。

如果「影像品質」設定為自訂，每個對等端設定中的「自訂影像品質」選項將控制影像品質。

**位置**：

1. **桌面** 設定 → 顯示 → 預設影像品質 → 自訂
2. **行動裝置** 設定 → 顯示設定 → 預設影像品質 → 自訂

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | [10.0, 2000.0] | 50.0 | `custom-image-quality=50` |

### custom-fps

此選項將為每個對等端在首次連接後設定「自訂幀率」選項。

如果「影像品質」設定為自訂，每個對等端設定中的「自訂幀率」選項將控制幀率。

**位置**：

1. **桌面** 設定 → 顯示 → 預設影像品質 → 自訂
2. **行動裝置** 設定 → 顯示設定 → 預設影像品質 → 自訂

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | [5, 120] | 30 | `custom-fps=30` |

### codec-preference

此選項將為每個對等端在首次連接後設定「編解碼器偏好」選項。

每個對等端設定中的「編解碼器偏好」選項將控制影像的編解碼器。

**位置**：

1. **桌面** 設定 → 顯示 → 預設編解碼器
2. **行動裝置** 設定 → 顯示設定 → 預設編解碼器

| 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | auto, vp8, vp9, av1, h264, h265 | auto | `codec-preference=auto` |

**注意**：除了「vp8」和「vp9」之外的選項可能無法工作。這取決於您的機器支援什麼。

### terminal-persistent

此選項將在首次連線後為每个裝置設定「terminal-persistent」選項。

然後，每个裝置設定中的「terminal-persistent」選項將控制斷線時是否保留終端工作階段。

**位置**:

1. **桌面端** 設定 → 顯示 → 其他預設選項 → 斷線時保留終端工作階段
2. **行動端** 設定 → 顯示設定 → 其他預設選項 → 斷線時保留終端工作階段

| 是否需要安裝 | 可選值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | Y, N | N | `terminal-persistent=Y` |

### trackpad-speed

此選項將在首次連線後为每個裝置設定「trackpad-speed」選項。

然後，每個裝置設定中的「trackpad-speed」選項將控制「trackpad-speed」設定为自訂時的 fps。

**位置**:

1. **桌面端** 設定 → 顯示 → 預設觸控板速度
2. **行動端** 設定 → 顯示設定 → 預設觸控板速度

| 是否需要安裝 | 可選值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| 否 | [10, 1000] | 100 | `trackpad-speed=100` |

## 其他

### preset-address-book-name & preset-address-book-tag & preset-address-book-alias & preset-address-book-note

預設通訊錄名稱、設備標籤、設備別名、設備備註，https://github.com/rustdesk/rustdesk-server-pro/issues/257。
如果不想設定標籤，可以僅設定preset-address-book-name。
請在Web控制台的通訊錄頁面上使用有效的通訊錄名稱和標籤。

| 選項 | 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: | :------: |
| preset-address-book-name | 否 | | | `preset-address-book-name=<通訊錄名稱>` |
| preset-address-book-tag | 否 | | | `preset-address-book-tag=<通訊錄標籤名稱>` |
| preset-address-book-alias | 否 | | | `preset-address-book-alias=<設備別名>` |
| preset-address-book-note | 否 | | | `preset-address-book-note=<設備備註>` |

preset-address-book-alias、preset-address-book-note在RustDesk用戶端>=1.4.3、pro >= 1.6.6中可用。

### disable-group-panel

在RustDesk用戶端上禁用群組面板（在通訊錄面板旁邊，自1.3.8版本起命名為「可存取設備」），https://github.com/rustdesk/rustdesk-server-pro/issues/250。

| 選項 | 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: | :------: |
| disable-group-panel | 否 | Y, N | N | `disable-group-panel=Y` |

### pre-elevate-service

Windows便攜版執行時自動提升權限，https://github.com/rustdesk/rustdesk-server-pro/issues/252。

| 選項 | 安裝需要 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: | :------: |
| pre-elevate-service | 否 | Y, N | N | `pre-elevate-service=Y` |

### disable-floating-window

當Android服務啟動時，它會顯示一個浮動視窗，這有助於防止系統終止RustDesk服務。

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `disable-floating-window=Y` |

### floating-window-size

當Android服務啟動時，它會顯示一個浮動視窗，這有助於防止系統終止RustDesk服務。當大小小於120時，浮動視窗將難以被點擊。非常小的尺寸可能無法在某些設備上保持背景服務。

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| [32, 320] | 120 | `floating-window-size=120` |

### floating-window-untouchable

預設情況下，點擊浮動視窗會彈出選單。設定為「不可觸控」後，點擊或滑動將穿過浮動視窗並傳輸到底層視窗。設定為「不可觸控」後，浮動視窗的位置無法更改，系統可能會自動將浮動視窗設定為半透明。但是，此功能可能在少數應用程式中不起作用，例如GitHub應用程式。

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `floating-window-untouchable=Y` |

### floating-window-transparency

Android浮動視窗具有可調節的透明度。如果要啟用但隱藏浮動視窗，可以將透明度設定為0，浮動視窗將自動設定為「不可觸控」以穿透點擊事件。

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| [0, 10] | 10 | `floating-window-transparency=5` |

### floating-window-svg

如果沒有為Android浮動視窗設定圖示，它將預設顯示RustDesk圖示。
設定時，請將SVG的文字內容寫成一行，並注意[SVG支援限制](https://bigbadaboom.github.io/androidsvg/index.html)。

| 預設值 | 範例 |
| :------: | :------: |
| RustDesk圖示 | `floating-window-svg=<?xml version="1.0" standalone="no"?><!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd"><svg t="1717559129252" class="icon" viewBox="0 0 1024 1024" version="1.1" xmlns="http://www.w3.org/2000/svg" p-id="4248" xmlns:xlink="http://www.w3.org/1999/xlink" width="32" height="32"><path d="M950.857143 512c0 242.285714-196.571429 438.857143-438.857143 438.857143S73.142857 754.285714 73.142857 512 269.714286 73.142857 512 73.142857s438.857143 196.571429 438.857143 438.857143z" fill="#1296db" p-id="4249"></path></svg>` |

### keep-screen-on

這是針對Android受控端的。請注意，保持螢幕開啟依賴於浮動視窗。

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| never, during-controlled, service-on | during-controlled | `keep-screen-on=never` |

### keep-awake-during-incoming-sessions

在傳入的遠端桌面工作階段期間保持螢幕常亮。這有助於防止裝置在主動使用應用程式進行遠端連線時進入休眠。

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | Y | `keep-awake-during-incoming-sessions=N` |

### keep-awake-during-outgoing-sessions

在傳出的遠端桌面工作階段期間保持螢幕常亮。這有助於防止裝置在主動使用應用程式進行遠端連線時進入休眠。

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | Y | `keep-awake-during-outgoing-sessions=N` |

### enable-directx-capture

這是針對Windows受控端的。如果沒有遇到任何問題，建議使用預設設定，優先使用DirectX進行截圖而不是直接使用GDI。

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | Y | `enable-directx-capture=N` |

### enable-android-software-encoding-half-scale

這是針對Android受控端的。預設情況下，當解析度大於1200時，硬體編碼使用原始解析度，而軟體編碼使用一半解析度，因為軟體編碼較慢。此選項用於設定軟體編碼是否應縮放到一半解析度。

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | Y | `enable-android-software-encoding-half-scale=N` |

### allow-remote-cm-modification

控制是否允許控制端點擊接受視窗（連線管理視窗）來接受連線、更改權限等。

https://github.com/rustdesk/rustdesk/issues/7425

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `allow-remote-cm-modification=Y` |

### enable-perm-change-in-accept-window

控制使用者在接受傳入會話前，是否可以在接受視窗（連線管理視窗）中更改權限。

在桌面端，此選項會影響接受視窗（連線管理視窗）中的所有權限。在 Android 上，此選項只影響以下權限：傳輸檔案、音訊錄製和啟用剪貼簿；不影響畫面錄製和輸入控制。

**預覽**： https://github.com/rustdesk/rustdesk/pull/14875

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | Y | `enable-perm-change-in-accept-window=Y` |

### remove-preset-password-warning

控制當自訂用戶端中有預設密碼時是否移除GUI上的安全警告。

https://github.com/rustdesk/rustdesk-server-pro/discussions/286

https://github.com/rustdesk/rustdesk/discussions/7956

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | Y | `remove-preset-password-warning=Y` |

### hide-general-settings

控制是否隱藏設定頁面的`一般`分頁。與其他 `hide-*-settings` 選項不同，即使`禁用設定`已開啟，此選項仍會生效，因為`禁用設定`不會隱藏`一般`分頁。

https://github.com/rustdesk/rustdesk-server-pro/issues/1001

自 RustDesk 1.5.0 起可用

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `hide-general-settings=Y` |

### hide-security-settings / hide-network-settings / hide-server-settings / hide-proxy-settings / hide-websocket-settings / hide-remote-printer-settings

控制是否隱藏某些設定。請確保`禁用設定`已關閉，否則這些不會生效。

https://github.com/rustdesk/rustdesk-server-pro/issues/263

https://github.com/rustdesk/rustdesk-server-pro/issues/276

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `hide-security-settings=Y` |

### hide-account-password-login

設為 `Y` 可隱藏用戶端帳號登入視窗中的使用者名稱和密碼表單。使用者仍可透過任何已設定的 OpenID Connect（OIDC）提供者登入。如果沒有可用的提供者，視窗會顯示提示，使用者無法從此視窗登入。

此選項僅控制使用 Flutter 介面的自訂用戶端登入視窗。是否允許密碼登入或強制使用 OIDC，由伺服器設定決定。 [PR #17092](https://github.com/rustdesk/rustdesk/pull/17092)

自 RustDesk 1.5.4 起可用

| 可選值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `hide-account-password-login=Y` |

### 連出連線選單的可見性

在控制端將任一選項設為 `Y`，即可在裝置卡片選單、遠端 ID 欄位旁的選單、請求核准子選單及工作階段工具列中隱藏對應項目。預設值為 `N`，沿用原有的選單和工具列設定。

| 選項 | 設為 `Y` 時隱藏的選單項目 |
| --- | --- |
| `hide-view-camera-menu` | 檢視相機 |
| `hide-terminal-menu` | 終端機、終端機（以系統管理員身分執行） |
| `hide-tcp-tunneling-menu` | TCP 通道和 RDP |

仍可透過命令列或 `rustdesk://` 連結發起連線，受控端的權限要求維持不變。 [PR #17442](https://github.com/rustdesk/rustdesk/pull/17442)

### 工作階段工具列的顯示選項

在控制端將任一選項設為 `Y`，即可隱藏工作階段工具列的對應項目。各選項預設為 `N`。例如，僅設定 `hide-toolbar-terminal=Y` 會隱藏工具列上的終端機。在支援終端機的環境中，仍可從主畫面或裝置卡片開啟終端機。

自 RustDesk 1.5.4 起可用

| 選項 | 設為 `Y` 時隱藏的工具列項目 |
| --- | --- |
| `hide-toolbar-os-password` | 作業系統密碼。原生用戶端也會略過自動輸入已儲存的作業系統密碼。 |
| `hide-toolbar-send-clipboard-keystrokes` | 傳送剪貼簿按鍵（將本機剪貼簿中的文字以按鍵方式輸入至遠端裝置）。 |
| `hide-toolbar-view-camera` | 檢視相機 |
| `hide-toolbar-terminal` | 終端機 |
| `hide-toolbar-tcp-tunneling` | TCP 通道 |
| `hide-toolbar-switch-sides` | 反轉存取方向 |
| `hide-toolbar-screenshot` | 擷取畫面 |
| `hide-toolbar-voice-call` | 語音通話。仍可使用文字聊天。 |
| `hide-toolbar-display-settings` | 顯示設定。在行動裝置上，此選單中的鍵盤選項也會一併隱藏。 |
| `hide-toolbar-keyboard-settings` | 鍵盤設定 |

隱藏某項操作後，也無法透過工作階段的快速鍵執行該操作。隱藏顯示設定或鍵盤設定選單會停用對應群組的快速鍵。

### hide-username-on-card

控制是否在設備清單中顯示使用者名稱。因為有時使用者名稱太長，會隱藏其他資訊。

https://github.com/rustdesk/rustdesk-server-pro/issues/284#issuecomment-2216521407

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `hide-username-on-card=Y` |

### hide-help-cards

控制是否在GUI上顯示UAC/權限警告。

https://github.com/rustdesk/rustdesk/issues/8687

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `hide-help-cards=Y` |

### display-name

更改將在連接到遠端設備時彈出視窗中顯示的顯示名稱。預設情況下，它首先顯示登入使用者的名稱，否則顯示您的作業系統使用者名稱。

https://github.com/rustdesk/rustdesk-server-pro/issues/277

### disable-udp

控制是否僅使用TCP。它將不再使用UDP 21116，而是使用TCP 21116。

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `disable-udp=Y` |

### preset-user-name / preset-strategy-name / preset-device-group-name / preset-device-username / preset-device-name / preset-note

將使用者/策略/設備群組/設備使用者名稱/設備名稱(主機名)/備註分配給設備。您也可以透過[命令列](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/console/#assign-device-usersgroupsstrategies-to-devices)執行此操作。

https://github.com/rustdesk/rustdesk-server-pro/discussions/304

設備群組在RustDesk用戶端>=1.3.8、pro >= 1.5.0中可用

preset-device-username、preset-device-name、preset-note在RustDesk用戶端>=1.4.3、pro >= 1.6.6中可用。

### default-connect-password

您使用`預設連接密碼`來建立到遠端設備的連接。此密碼在控制端設定，不應與受控（僅傳入）用戶端上找到的任何[預設密碼](https://github.com/rustdesk/rustdesk/wiki/FAQ#how-can-we-set-up-a-client-with-a-fixed-password-for-unattended-remote-access)混淆。

例如 `default-connect-password=abcd1234`

### enable-trusted-devices

允許受信任的設備跳過2FA驗證。

https://github.com/rustdesk/rustdesk/discussions/8513#discussioncomment-10234494

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | Y | `enable-trusted-devices=N` |

### hide-tray

禁用系統匣中的匣圖示。

https://github.com/rustdesk/rustdesk-server-pro/issues/332

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `hide-tray=Y` |

### hide-stop-service

在服務執行時隱藏停止/切換服務的控制項。這主要用於自訂用戶端，防止使用者從介面停止服務（桌面設定、系統匣選單、Android 伺服器頁面和 Android 懸浮視窗選單）。

當服務已停止時，啟動/啟用項目仍然可見。

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `hide-stop-service=Y` |

### one-way-clipboard-redirection

禁用從受控端到控制端的剪貼簿同步，在RustDesk用戶端>=1.3.1（受控端）中可用

https://github.com/rustdesk/rustdesk/discussions/7837

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `one-way-clipboard-redirection=Y` |

### one-way-file-transfer

禁用從受控端到控制端的檔案傳輸，在RustDesk用戶端>=1.3.1（受控端）中可用

https://github.com/rustdesk/rustdesk/discussions/7837

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `one-way-file-transfer=Y` |


### sync-init-clipboard

建立連接時是否同步初始剪貼簿（僅從控制端到受控端），在RustDesk用戶端>=1.3.1（控制端）中可用

https://github.com/rustdesk/rustdesk/discussions/9010

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `sync-init-clipboard=Y` |

### allow-logon-screen-password

在使用[僅點擊批准模式](https://rustdesk.com/docs/en/self-host/client-configuration/advanced-settings/#approve-mode)時是否允許在登入畫面上輸入密碼，在RustDesk用戶端>=1.3.1（受控端）中可用

啟用後，當目前的工作階段處於登入畫面或鎖定畫面狀態時，也允許使用固定密碼。這適用於 Click、Password 和 Both 批准模式。在RustDesk用戶端>=1.4.7（受控端）中可用

https://github.com/rustdesk/rustdesk/discussions/9269

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `allow-logon-screen-password=Y` |

### allow-https-21114

通常，HTTPS使用連接埠443。當API伺服器的連接埠錯誤地設定為21114時，RustDesk用戶端預設會移除21114連接埠設定。將選項設定為Y允許使用21114作為HTTPS連接埠。在RustDesk用戶端>=1.3.9中可用。

https://github.com/rustdesk/rustdesk-server-pro/discussions/570

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `allow-https-21114=Y` |

### allow-d3d-render

D3D渲染可以獲得高幀率並減少CPU使用率，但在某些設備上遠端控制螢幕可能會變黑。在RustDesk用戶端>=1.3.9中可用，僅Windows。

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `allow-d3d-render=Y` |

### allow-hostname-as-id

[使用主機名作為ID](https://github.com/rustdesk/rustdesk-server-pro/discussions/483)，主機名中的空格會被替換為'-'。這不是100%保證的，只在第一次執行RustDesk用戶端時發生（即在新安裝的用戶端上）；如果發生衝突，將分配一個隨機ID。

在RustDesk用戶端版本1.4.0及更高版本中可用。

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `allow-hostname-as-id=Y` |

### allow-websocket

使用WebSocket協定連接伺服器和用戶端。僅在RustDesk用戶端>=1.4.0和Pro伺服器>= 1.5.7中可用。請注意，WebSocket僅支援中繼連接。

要使WebSocket工作，您需要正確設定反向代理， https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/faq/#8-add-websocket-secure-wss-support-for-the-id-server-and-relay-server-to-enable-secure-communication-for-all-platforms

**位置**：

1. **桌面** 設定 → 網路 → 使用 WebSocket
2. **行動** 設定 → 使用 WebSocket

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `allow-websocket=Y` |

### allow-numeric-one-time-password

此選項啟用或禁用僅數字一次性密碼的使用。
僅在RustDesk用戶端>=1.4.1和Pro伺服器>= 1.5.9中可用。

**討論**： https://github.com/rustdesk/rustdesk-server-pro/discussions/685

**預覽**： https://github.com/rustdesk/rustdesk/pull/11846

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `allow-numeric-one-time-password=Y` |

### register-device

不註冊設備，您不會在Web控制台的設備頁面中看到它。

**僅在Pro伺服器>= 1.6.0中可用，需要[custom2許可證](https://rustdesk.com/pricing#custom2)且並行連接數>= 2。**

如果`register-device=N`，以下功能對此設備不起作用。
- 登入
- `--assign`命令
- `preset-address-book-name`, `preset-address-book-tag`, `preset-address-book-alias`, `preset-address-book-note` `preset-user-name`, `preset-strategy-name`, `preset-device-group-name`, `preset-device-username`, `preset-device-name`, `preset-note`
- 稽核日誌
- 策略

**討論**： https://github.com/rustdesk/rustdesk-server-pro/discussions/672 和 https://github.com/rustdesk/rustdesk-server-pro/discussions/182

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | Y | `register-device=N` |

### main-window-always-on-top

始終將主視窗保持在最上層。

**討論**: https://github.com/rustdesk/rustdesk-server-pro/issues/761

僅在 RustDesk 客戶端 1.4.2 中可用。

| 需要安裝 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `main-window-always-on-top=N` |

### relay-server

https://github.com/rustdesk/rustdesk-server-pro/issues/776#issuecomment-3306524913

### disable-discovery-panel

在 RustDesk 客戶端上停用「已發現」面板（在「我的最愛」面板旁邊）。

| 選項 | 需要安裝 | 值 | 預設值 | 範例 |
| :------: | :------: | :------: | :------: |
| disable-discovery-panel | N | Y, N | N | `disable-discovery-panel=Y` |

### touch-mode

控制在遠端控制會話期間使用觸控模式或滑鼠模式。

#### 不同版本的行為差異

##### RustDesk（控制端） < 1.4.3

在首次連線後，該選項會為每個裝置（peer）設定 "touch-mode"。此後，每個裝置的個別設定將決定是否使用觸控模式或滑鼠模式。

**位置**：

1. **桌面**
2. **行動** 設定 → 顯示 → 其他預設選項 → 觸控模式

##### RustDesk（控制端） >= 1.4.3

此選項會統一控制所有裝置是否使用觸控模式或滑鼠模式，並覆寫個別裝置設定。

| 值 | 預設 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `touch-mode=Y` |

### show-virtual-mouse

https://github.com/rustdesk/rustdesk/pull/12911

控制在 行動 → 桌面 模式下虛擬滑鼠的顯示。

**位置**：

1. **桌面**
2. **行動** 遠端連線 → 底部導覽列 → 手勢輔助

自 RustDesk 1.4.3 起可用

| 值 | 預設 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `show-virtual-mouse=Y` |

**注意**：此選項應在 **Default settings** 中配置，而非 **Override settings**。

### show-virtual-joystick

https://github.com/rustdesk/rustdesk/pull/12911

控制在 行動 → 桌面 模式下虛擬搖桿的顯示。

此選項需要先啟用 **show-virtual-mouse**。

**位置**：

1. **桌面**
2. **行動** 遠端連線 → 底部導覽列 → 手勢輔助

自 RustDesk 1.4.3 起可用

| 值 | 預設 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `show-virtual-joystick=Y` |

**注意**：此選項應在 **Default settings** 中配置，而非 **Override settings**。

### allow-insecure-tls-fallback

預設情況下，RustDesk 會驗證使用 TLS 協定的伺服器憑證。

啟用此選項後，如果驗證失敗，RustDesk 將回退到跳過驗證步驟並繼續進行。

**位置**:

**桌面** 設定 → 網路 → 允許回退到不安全的 TLS 連接
**行動裝置** 設定 → 允許回退到不安全的 TLS 連接

自 RustDesk 1.4.4 起可用

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `allow-insecure-tls-fallback=Y` |

### allow-ask-for-note

在連接結束時，要求控制端填寫備註。

如果你在客戶端介面中啟用此選項但尚未登入，RustDesk 會先要求你登入。

**位置**:

1. **桌面** 設定 → 其他 → 在連接結束時請求備註
2. **行動裝置** 設定 → 在連接結束時請求備註

自 RustDesk 1.4.4 起可用。

**討論**: https://github.com/rustdesk/rustdesk/discussions/14606

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `allow-ask-for-note=Y` |

### disable-change-permanent-password

禁止更改永久密碼。啟用後，使用者無法透過介面或命令列設定或修改永久密碼。

自 RustDesk 1.4.5 起可用

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `disable-change-permanent-password=Y` |

### disable-change-id

禁止更改裝置 ID。啟用後，使用者無法透過介面或命令列更改 ID。

自 RustDesk 1.4.5 起可用

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `disable-change-id=Y` |

### disable-unlock-pin

禁止使用 PIN 解鎖設定。啟用後，即使已設定 PIN，使用者也必須使用系統管理員權限來解鎖設定。

自 RustDesk 1.4.5 起可用

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `disable-unlock-pin=Y` |

### allow-command-line-settings-when-settings-disabled

當自訂客戶端中啟用了「禁用設定」時，允許透過命令列參數進行配置。設定為 Y 後，僅禁用 UI 設定介面，但仍可使用命令列參數配置客戶端。

自 RustDesk 1.4.7 起可用

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| Y, N | N | `allow-command-line-settings-when-settings-disabled=Y` |

### quit-button-text

自訂僅允許傳入連線的桌面客戶端主視窗中的「退出」按鈕文字。

如果未設定此選項、值為空或僅包含空白字元，則使用原有的本地化「退出」文字。自訂文字不經翻譯，直接顯示。

| 值 | 預設值 | 範例 |
| :------: | :------: | :------: |
| 文字 | 空（本地化的「退出」文字） | `quit-button-text=關閉` |
