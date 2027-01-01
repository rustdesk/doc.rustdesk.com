---
title: 网页控制台
weight: 10
description: "RustDesk 的网页控制台文档，提供安装、配置、部署和故障排查指南。"
keywords: ["rustdesk web console", "rustdesk server pro console", "rustdesk port 21114", "rustdesk device management", "rustdesk admin console"]
---

<!-- GEO-LOCALIZED-INTRO:START -->

## 快速回答

RustDesk Server Pro Web 控制台是管理用户、设备、分组、授权、配置、Relay、日志和 API Token 的核心位置。新管理员应先处理登录、授权、邮件和访问设置，再做更大范围的变更。

## 关键要点

- 先确认登录和授权正常
- 然后检查用户、设备、分组和策略
- 只有在基础访问正常后，再配置邮件、Relay 和 API Token

<!-- GEO-LOCALIZED-INTRO:END -->

网页控制台集成在 RustDesk 服务器专业版中，由 `21114` 端口提供服务。

功能：

- 浏览设备
- 新增/修改用户和用户组
- 修改设备访问权限
- 浏览设备连接日志和其他日志
- 更新设置
- 管理客户端设置同步策略
- 管理共享通讯录
- 生成自定义客户端

## 登录

网页控制台的默认端口是 21114。在浏览器中输入 `http://<服务器 ip>:21114` 进入控制台页面，如下图所示。默认管理员用户名/密码是 `admin`/`test1234`：

![](/docs/en/self-host/rustdesk-server-pro/console/images/console-login.png)

如果您需要 HTTPS 支持，请安装如 `Nginx` 的网页服务器，或在 Windows 上使用 `IIS`。

{{% notice warning %}}
设置好反向代理后，请关闭 TCP 端口 `21114`、`21118` 和 `21119`，不要对互联网开放。只有反向代理需要访问它们。请按照[这些步骤](/docs/zh-cn/self-host/rustdesk-server-pro/faq/#close-ports)操作，因为需要先修改客户端设置。
{{% /notice %}}

登录后请务必更改密码，在右上角的账户菜单中选择 `设置` 进入密码修改页面，如下图所示。您也可以创建另一个管理员账户并删除这个。建议启用邮箱登录验证。

<a name=console-home></a>
![](/docs/en/self-host/rustdesk-server-pro/console/images/console-home.png?v2)

非管理员用户也可以登录查看他们的设备和日志，更改他们的用户设置。

## 自动配置
点击 `Windows EXE` 您将能够获得您自己的 RustDesk 服务器专业版的配置，这将帮助配置您的客户端。

对于 Windows 客户端，您可以省略自定义服务器配置，将配置信息放在 `rustdesk.exe` 文件名中。如上所示，请进入控制台欢迎页面并点击 `Windows EXE`。**需要客户端 ≥ 1.1.9。**

您可以结合[客户端配置](https://rustdesk.com/docs/zh-cn/self-host/client-configuration/)和[部署脚本](https://rustdesk.com/docs/zh-cn/self-host/client-deployment/)来设置您的客户端。

## 用户、设备和群组

### 用户列表

![用户列表显示示例账号、角色和用户组，右上方有创建和邀请按钮](/docs/en/self-host/rustdesk-server-pro/console/images/user-list.png)

### 设备列表

![设备列表中的 Office-PC-01 已分配给用户 morgan 和设备组 Office PCs，可在操作列点击编辑](/docs/en/self-host/rustdesk-server-pro/console/images/device-list.png)

### 用户组列表

点击用户组名称，查看组内的用户。

![用户组列表显示 Support 成员可以连接分配给 Design、Finance 和 Operations 组中用户的设备](/docs/en/self-host/rustdesk-server-pro/console/images/user-groups.png)

### 设备组列表

点击设备组名称，查看组内的设备。

![设备组列表显示 Support 用户组以及用户 alex 和 sam 可以访问 Office PCs 组中的设备](/docs/en/self-host/rustdesk-server-pro/console/images/device-groups.png)

## 创建除默认 `admin` 用户之外的新用户

{{% notice note %}}
`个人版` 计划没有此功能。
{{% /notice %}}

1. 点击左侧菜单的 `用户`。
2. 创建另一个启用了 `管理员` 权限的账户。
3. 使用新的管理员账户登录。
4. 在 `用户` 页面删除 `admin`。

## 创建新用户
1. 点击左侧菜单的 `用户`。
2. 创建新用户。
3. 选择他们应该所属的组（如果需要添加新组，请继续阅读）。

## 添加新组
1. 点击左侧菜单的 `组`。
2. 创建新组。
3. 创建后，您可以允许组之间相互访问，点击 `编辑`。
4. 选择您想要访问的相关组（它会自动将它们添加到相应的组中）。

## 设置多个中继服务器
1. 进入左侧菜单的 `设置`。
2. 点击子菜单的 `中继`。
3. 点击 `中继服务器` 旁边的 `+`。
4. 在现在显示的框中输入中继服务器 DNS 地址或 IP 地址，然后按 <kbd>Enter</kbd>。
5. 如果您有多个中继服务器，可以继续点击 `+` 并根据需要调整地理位置设置（记住并将您的密钥复制到其他服务器）。

## 设置或更改许可证
1. 进入左侧菜单的 `设置`。
2. 点击子菜单的 `许可证`。
3. 点击 `编辑` 并粘贴您的许可证代码。
4. 点击 `确定`。

## 查看日志
点击左侧的 `日志`。

## 设置邮箱
以 Gmail 为例

1. 进入左侧菜单的 `设置`。
2. 点击子菜单的 `SMTP`。
3. 输入 SMTP 地址 `smtp.gmail.com`。
4. 在 `SMTP 端口` 中输入端口 587。
5. 在 `邮箱账户` 中输入 Gmail 账户，例如 `myrustdeskserver@gmail.com`。
6. 输入您的密码（您可能需要应用专用密码）。
7. 在 `发件人` 中输入您的 Gmail 账户，例如 `myrustdeskserver@gmail.com`。
8. 点击 `检查` 保存。

## 通过 Web Console 分配设备用户 / 策略 / 设备组

**用户 (User)** 指的是在设备上登录的 RustDesk 用户，或在 **设备列表** 中点击设备旁边的 **Edit（编辑）**，然后在 **User（用户）** 框中下拉选择要分配的用户。  
你也可以在 **用户列表 (User List)** 中点击 **More → Assign Devices** 来批量分配设备给某个用户。

要将设备添加到某个设备组，可以在 **设备列表 (Device List)** 中点击设备旁的 **Edit（编辑）** 并更改 **Group（组）**，  
或者进入 **设备组列表 (Device Groups)**，点击某个设备组名称，在该组中调整包含的设备。

要为设备分配策略，可以将鼠标悬停在 **策略列表 (Strategy List)** 的右侧，点击菜单中的 **Edit Devices（编辑设备）**、**Edit Users（编辑用户）** 或 **Edit Device Groups（编辑设备组）**，  
以添加对应的设备、用户设备或设备组设备到所选策略中。

---

## API 令牌（Token）

首先，请前往 **Settings → Tokens → Create** 创建一个具有所需权限的令牌，所需权限包括：  
**Device, Audit Log, User, Group, Strategy, Address Book, Admin Role, Control Role**。

创建完成后，可以通过 **命令行 (Command Line)** 或 **Python CLI** 使用这些令牌执行相应权限的操作。

### 使用命令行令牌分配

你也可以使用 RustDesk 可执行文件并带上 `--assign` 参数来执行分配操作。  
这可以让你在命令行中直接将用户、策略、地址簿或设备组分配给设备。

**示例：**

    "C:\Program Files\RustDesk\rustdesk.exe" --assign --token <generatedtoken> --user_name <username>

**支持的参数：**

| 参数名 | 说明 | RustDesk Server Pro | RustDesk Client |
| ------- | ---- | ------------------- | ---------------- |
| `--user_name <username>` | 为设备分配用户 |  |  |
| `--strategy_name <strategyname>` | 为设备分配策略 |  |  |
| `--address_book_name <addressbookname>` | 将设备分配到地址簿 |  |  |
| `--address_book_tag <addressbooktag>` | 按标签分配地址簿 |  |  |
| `--address_book_alias <alias>` | 设置地址簿别名 | 1.5.8 | 1.4.1 |
| `--address_book_password <password>` | 为地址簿条目设置密码 | 1.6.6 | 1.4.3 |
| `--address_book_note <note>` | 为地址簿条目添加备注 | 1.6.6 | 1.4.3 |
| `--device_group_name <devicegroupname>` | 将设备分配到设备组 |  |  |
| `--note <note>` | 为设备添加备注 | 1.6.6 | 1.4.3 |
| `--device_username <device_username>` | 设置设备用户名 | 1.6.6 | 1.4.3 |
| `--device_name <device_name>` | 设置设备名称 | 1.6.6 | 1.4.3 |
| [`--deploy`](/docs/en/self-host/client-deployment/#explicit-deployment-for-new-devices) | 启用 **新设备必须部署后注册** 时注册新设备。需要具有 **设备** **读写** 权限的 API token。 | 1.8.3 | 1.4.7 |

Windows 命令行默认无输出，如需查看输出，可使用如下方式运行：

    "C:\Program Files\RustDesk\rustdesk.exe" <arg1> <arg2> ... | more

或

    "C:\Program Files\RustDesk\rustdesk.exe" <arg1> <arg2> ... | Out-String

详情参考：RustDesk 讨论区相关评论链接（原文处有链接）。

---

### Python CLI 管理工具

#### 用户管理 (`users.py`)

**查看帮助：**  
`./users.py -h`

**查看用户：**  
`./users.py --url <url> --token <token> view [--name <username>] [--group_name <group_name>]`

**过滤条件：**
- `--name`：用户名（模糊搜索）
- `--group_name`：用户组名（精确匹配）

**示例：**  
`./users.py --url https://example.com --token <token> view --group_name Default`

**基本操作：**

- **禁用用户：**  
  `./users.py --url <url> --token <token> disable --name testuser`

- **启用用户：**  
  `./users.py --url <url> --token <token> enable --name testuser`

- **删除用户：**  
  `./users.py --url <url> --token <token> delete --name testuser`

**用户创建和邀请：**

- **创建新用户：**  
  `./users.py --url <url> --token <token> new --name username --password 'password123' --group_name Default [--email user@example.com] [--note "备注"]`
  
  必需参数：`--name`、`--password`、`--group_name`  
  可选参数：`--email`、`--note`

- **通过邮箱邀请用户：**  
  `./users.py --url <url> --token <token> invite --email user@example.com --name username --group_name Default [--note "备注"]`
  
  必需参数：`--email`、`--name`、`--group_name`  
  可选参数：`--note`

**2FA 和安全操作：**

- **启用 2FA 强制要求：**  
  `./users.py --url <url> --token <token> enable-2fa-enforce --name username --web-console-url <console_url>`
  
  必需参数：`--web-console-url`

- **禁用 2FA 强制要求：**  
  `./users.py --url <url> --token <token> disable-2fa-enforce --name username [--web-console-url <console_url>]`
  
  可选参数：`--web-console-url`

- **重置 2FA：**  
  `./users.py --url <url> --token <token> reset-2fa --name username`

- **禁用邮箱验证：**  
  `./users.py --url <url> --token <token> disable-email-verification --name username`

- **强制登出：**  
  `./users.py --url <url> --token <token> force-logout --name username`

**注意事项：**
- 当操作多个用户时（通过过滤器匹配），系统会提示确认
- 如果没有匹配的用户，将显示 "Found 0 users"

---

#### 用户组管理 (`user-groups.py`)

**查看帮助：**  
`./user-groups.py -h`

**查看用户组：**  
`./user-groups.py --url <url> --token <token> view [--name <group_name>]`

**示例：**  
`./user-groups.py --url https://example.com --token <token> view --name "销售团队"`

**组操作：**

- **创建用户组：**  
  `./user-groups.py --url <url> --token <token> add --name "组名" [--note "描述"] [--accessed-from '<json>'] [--access-to '<json>']`
  
  带访问控制的示例：  
  `./user-groups.py --url <url> --token <token> add --name "工程部" --accessed-from '[{"type":0,"name":"管理层"}]' --access-to '[{"type":1,"name":"开发服务器"}]'`

- **更新用户组：**  
  `./user-groups.py --url <url> --token <token> update --name "组名" [--new-name "新名称"] [--note "新备注"] [--accessed-from '<json>'] [--access-to '<json>']`

- **删除用户组：**  
  `./user-groups.py --url <url> --token <token> delete --name "组名"`
  
  支持逗号分隔的多个组名：`--name "组1,组2,组3"`

**组内用户管理：**

- **查看组内用户：**  
  `./user-groups.py --url <url> --token <token> view-users [--name <group_name>] [--user-name <username>]`
  
  过滤条件：
  - `--name`：组名（精确匹配，可选）
  - `--user-name`：用户名（模糊搜索，可选）
  
  示例：  
  `./user-groups.py --url <url> --token <token> view-users --name Default --user-name john`

- **添加用户到组：**  
  `./user-groups.py --url <url> --token <token> add-users --name "组名" --users "user1,user2,user3"`

**访问控制参数：**

- `--accessed-from`：定义谁可以访问此用户组的 JSON 数组
  - Type 0 = 用户组（例如：`[{"type":0,"name":"管理员"}]`）
  - Type 2 = 用户（例如：`[{"type":2,"name":"john"}]`）

- `--access-to`：定义此用户组可以访问什么的 JSON 数组
  - Type 0 = 用户组（例如：`[{"type":0,"name":"支持"}]`）
  - Type 1 = 设备组（例如：`[{"type":1,"name":"服务器"}]`）

**注意：** 使用单引号包围 JSON 数组以避免 shell 解析问题。

**权限要求：**
- `view/add/update/delete/add-users` 命令需要 **用户组权限**
- `view-users` 命令需要 **用户权限**

---

#### 管理员角色管理 (`admin-roles.py`)

令牌必须属于完整管理员，并具有 **Admin Role** 读取或读写权限。解析用户名或列出角色成员的命令还需要 **User** 读取权限。

**查看角色：**

```bash
./admin-roles.py --url <url> --token <token> view [--name <角色名称>] [--type global|individual|group]
./admin-roles.py --url <url> --token <token> view --guid <角色GUID>
```

**创建角色：**

```bash
./admin-roles.py --url <url> --token <token> add \
  --name "Support Admin" --type global \
  --permissions "users.view,devices.view,audits.view" --note "只读支持"

./admin-roles.py --url <url> --token <token> add \
  --name "Support Scope" --type group \
  --permissions "users.view,devices.view,devices.enable_disable" \
  --user-groups "Support" --device-groups "Servers" --unassigned
```

角色创建后不能更改类型。`--permissions` 接受逗号分隔的权限名称、十进制 ID 或以 `0x` 开头的 ID，也可以混用。例如，`users.view,513,0x0203` 等同于 `257,513,515`。服务器会拒绝不适用于所选角色类型的权限。

`view` 会把已知权限 ID 转换回下表中的名称。脚本不认识的 ID 会保留为数字，以免隐藏较新服务器增加的权限。

| 区域 | 权限 | 有效角色类型 |
| --- | --- | --- |
| 用户 | `users.view` (`257`); `users.create` (`259`); `users.invite` (`260`); `users.delete` (`261`); `users.enable_disable` (`262`); `users.edit_email` (`263`); `users.edit_password` (`264`); `users.edit_note` (`265`); `users.manage_2fa` (`266`); `users.force_logout` (`267`); `users.change_strategy` (`269`); `users.change_control_role` (`270`); `users.edit_display_name` (`271`) | `global`, `group` |
| 用户 | `users.change_group` (`268`) | `global` |
| 设备 | `devices.view` (`513`) | `global`, `group` |
| 设备 | `devices.enable_disable` (`515`); `devices.delete` (`516`); `devices.edit_info` (`517`); `devices.change_strategy` (`520`) | `global`, `individual`, `group` |
| 设备 | `devices.assign_to_user` (`518`); `devices.change_group` (`519`) | `global` |
| 用户组 | `user_groups.view` (`769`); `user_groups.edit` (`770`) | `global` |
| 设备组 | `device_groups.view` (`1025`); `device_groups.edit` (`1026`); `device_groups.change_strategy` (`1027`) | `global` |
| 审计日志 | `audits.view` (`1281`); `audits.edit` (`1282`) | `global`, `individual` |
| 策略 | `strategies.view` (`1537`); `strategies.edit` (`1538`) | `global` |
| 自定义客户端 | `custom_clients.view` (`1793`); `custom_clients.edit` (`1794`) | `global` |
| 控制角色 | `control_roles.view` (`2049`); `control_roles.edit` (`2050`) | `global` |

**更新或删除角色：**

```bash
./admin-roles.py --url <url> --token <token> update --name "Support Admin" \
  [--new-name "Helpdesk Admin"] [--note "新备注"] [--permissions "users.view,devices.view"] \
  [--user-groups "Support"] [--device-groups "Servers"] [--unassigned|--no-unassigned]

./admin-roles.py --url <url> --token <token> delete --name "Support Admin"
```

为 `--note`、`--permissions`、`--user-groups` 或 `--device-groups` 传入空值可清除该字段，例如 `--permissions ""`。

**管理角色成员：**

```bash
./admin-roles.py --url <url> --token <token> view-users --name "Support Admin"
./admin-roles.py --url <url> --token <token> add-users --name "Support Admin" --users "user1,user2"
./admin-roles.py --url <url> --token <token> remove-users --name "Support Admin" --users "user1,user2"
```

角色目标和用户也可以使用 GUID。`--users` 中可以混用用户名和 GUID。

---

#### 控制角色管理 (`control-roles.py`)

令牌需要 **Control Role** 读取或读写权限。解析用户名或列出角色成员的命令还需要 **User** 读取权限。

**查看角色：**

```bash
./control-roles.py --url <url> --token <token> view [--name <角色名称>] [--status enabled|disabled]
./control-roles.py --url <url> --token <token> view --guid <角色GUID>
```

**创建、更新、删除、启用或禁用角色：**

```bash
./control-roles.py --url <url> --token <token> add --name "Contractors" [--note "受限访问"]
./control-roles.py --url <url> --token <token> update --name "Contractors" [--new-name "Vendors"] [--note "新备注"]
./control-roles.py --url <url> --token <token> delete --name "Contractors"
./control-roles.py --url <url> --token <token> enable --name "Contractors"
./control-roles.py --url <url> --token <token> disable --name "Contractors"
```

此脚本创建的新角色不包含控制权限。请先在 Web 控制台中配置，再分配用户。此脚本不管理或显示控制权限定义。

**管理角色成员：**

```bash
./control-roles.py --url <url> --token <token> view-users --name "Contractors"
./control-roles.py --url <url> --token <token> assign-users --name "Contractors" --users "user1,user2"
./control-roles.py --url <url> --token <token> remove-users --users "user1,user2"
```

角色目标和用户也可以使用 GUID。`remove-users` 会清除每个用户当前的控制角色，因此不接受 `--name` 或 `--guid`。对于保留的 `Default` 角色，`view-users` 只列出显式分配；未分配控制角色的用户也会继承 `Default`。`Not Logged` 角色不能分配给用户，保留角色不能重命名、添加备注或删除。

---

#### 设备组管理 (`device-groups.py`)

**查看帮助：**  
`./device-groups.py -h`

**查看设备组：**  
`./device-groups.py --url <url> --token <token> view [--name <group_name>]`

**示例：**  
`./device-groups.py --url https://example.com --token <token> view`

**组操作：**

- **创建设备组：**  
  `./device-groups.py --url <url> --token <token> add --name "组名" [--note "描述"] [--accessed-from '<json>']`
  
  示例：  
  `./device-groups.py --url <url> --token <token> add --name "生产环境" --accessed-from '[{"type":0,"name":"管理员"}]'`

- **更新设备组：**  
  `./device-groups.py --url <url> --token <token> update --name "组名" [--new-name "新名称"] [--note "新备注"] [--accessed-from '<json>']`

- **删除设备组：**  
  `./device-groups.py --url <url> --token <token> delete --name "组名"`
  
  支持逗号分隔的多个组名：`--name "组1,组2,组3"`

**组内设备管理：**

- **查看组内设备：**  
  `./device-groups.py --url <url> --token <token> view-devices [过滤条件]`
  
  可用的过滤条件：
  - `--name`：设备组名（精确匹配）
  - `--id`：设备 ID（模糊搜索）
  - `--device-name`：设备名称（模糊搜索）
  - `--user-name`：用户名/所有者（模糊搜索）
  - `--device-username`：设备上登录的用户名（模糊搜索）
  
  示例：  
  ```bash
  # 查看组内所有设备
  ./device-groups.py --url <url> --token <token> view-devices --name 生产环境
  
  # 按设备名搜索
  ./device-groups.py --url <url> --token <token> view-devices --device-name server
  
  # 组合过滤条件
  ./device-groups.py --url <url> --token <token> view-devices --name 生产环境 --user-name john
  ```


- **添加设备到组：**  
  `./device-groups.py --url <url> --token <token> add-devices --name "组名" --ids "deviceid1,deviceid2"`

- **从组中移除设备：**  
  `./device-groups.py --url <url> --token <token> remove-devices --name "组名" --ids "deviceid1,deviceid2"`

**访问控制参数：**

- `--accessed-from`：定义谁可以访问此设备组的 JSON 数组
  - Type 0 = 用户组（例如：`[{"type":0,"name":"工程师"}]`）
  - Type 2 = 用户（例如：`[{"type":2,"name":"admin"}]`）

**权限要求：**
- `view/add/update/delete/add-devices/remove-devices` 命令需要 **设备组权限**
- `view-devices` 命令需要 **设备权限**

---

#### 设备管理 (`devices.py`)

**查看帮助：**

    ./devices.py -h

**查看设备：**

    ./devices.py --url <url> --token <token> view [--id <device_id>] [--device_name <device_name>] [--user_name <user_name>] [--group_name <group_name>] [--device_group_name <device_group_name>] [--offline_days <days>]

**过滤条件：**  
`--id`：设备 ID  
`--device_name`：设备名称  
`--user_name`：分配的用户  
`--group_name`：用户组  
`--device_group_name`：设备组  
`--offline_days`：离线天数

**示例：**

    ./devices.py --url https://example.com --token <token> view --user_name mike

**操作命令：**  
`view` 可替换为 `enable`（启用）、`disable`（禁用）、`delete`（删除）或 `assign`（分配）。

**示例（分配设备）：**

    ./devices.py --url https://example.com --token <token> assign --device_name PC01 --assign_to user_name=mike

---

#### 地址簿管理 （ab.py）

**查看帮助：**

    ./ab.py -h

**查看共享地址簿：**

    ./ab.py --url <url> --token <token> view-ab [--ab-name <address_book_name>]

**获取个人地址簿 GUID：**

    ./ab.py --url <url> --token <token> get-personal-ab

**添加共享地址簿：**

    ./ab.py --url <url> --token <token> add-ab --ab-name <name> [--note <note>] [--password <password>]

**更新或删除共享地址簿：**

    ./ab.py --url <url> --token <token> update-ab --ab-guid <guid> [--ab-update-name <new_name>] [--note <note>]
    ./ab.py --url <url> --token <token> delete-ab --ab-guid <guid>

**查看地址簿中的设备（peer）：**

    ./ab.py --url <url> --token <token> view-peer --ab-guid <guid> [--peer-id <peer_id>] [--alias <alias>]

**添加、更新或删除设备（peer）：**

    ./ab.py --url <url> --token <token> add-peer --ab-guid <guid> --peer-id <peer_id> [--alias <alias>] [--note <note>] [--tags tag1,tag2]
    ./ab.py --url <url> --token <token> update-peer --ab-guid <guid> --peer-id <peer_id> [--alias <alias>] [--note <note>] [--tags tag1,tag2]
    ./ab.py --url <url> --token <token> delete-peer --ab-guid <guid> --peer-id <peer_id>

**标签管理：**

    ./ab.py --url <url> --token <token> view-tag --ab-guid <guid>
    ./ab.py --url <url> --token <token> add-tag --ab-guid <guid> --tag-name <name> [--tag-color 0xFF00FF00]
    ./ab.py --url <url> --token <token> update-tag --ab-guid <guid> --tag-name <name> --tag-color 0xFFFF0000
    ./ab.py --url <url> --token <token> delete-tag --ab-guid <guid> --tag-name <name>

**访问规则管理：**

    ./ab.py --url <url> --token <token> view-rule --ab-guid <guid>
    ./ab.py --url <url> --token <token> add-rule --ab-guid <guid> [--rule-type user|group|everyone] [--rule-user <user>] [--rule-group <group>] --rule-permission ro|rw|full
    ./ab.py --url <url> --token <token> update-rule --rule-guid <rule_guid> --rule-permission rw
    ./ab.py --url <url> --token <token> delete-rule --rule-guid <rule_guid>

**示例（为用户 mike 添加只读权限）：**

    ./ab.py --url https://example.com --token <token> add-rule --ab-guid <guid> --rule-user mike --rule-permission ro

---

#### 策略管理 (`strategies.py`)

**查看帮助：**  
`./strategies.py -h`

**列出所有策略：**  
`./strategies.py --url <url> --token <token> list`

**查看指定策略：**  
```bash
# 通过名称
./strategies.py --url <url> --token <token> view --name "Default"

# 通过 GUID
./strategies.py --url <url> --token <token> view --guid "01983006-fcca-7c12-9a91-b1df483c6073"
```

**启用或禁用策略：**  
```bash
./strategies.py --url <url> --token <token> enable --name "策略名称"
./strategies.py --url <url> --token <token> disable --name "策略名称"
```

**分配策略到设备、用户或设备组：**  
```bash
# 分配到设备（使用设备 ID）
./strategies.py --url <url> --token <token> assign --name "Default" --peers "1849118658,1337348840"

# 分配到用户（使用用户名）
./strategies.py --url <url> --token <token> assign --name "Default" --users "admin,user1"

# 分配到设备组（使用组名）
./strategies.py --url <url> --token <token> assign --name "Default" --device-groups "device_group1,Production"

# 混合分配
./strategies.py --url <url> --token <token> assign \
  --name "Default" \
  --peers "1849118658" \
  --users "admin" \
  --device-groups "device_group1"
```

**取消分配策略：**  
```bash
# 取消设备的策略
./strategies.py --url <url> --token <token> unassign --peers "1849118658,1337348840"

# 取消用户的策略
./strategies.py --url <url> --token <token> unassign --users "admin"

# 取消设备组的策略
./strategies.py --url <url> --token <token> unassign --device-groups "device_group1"
```

**注意事项：**
- 脚本支持用户和设备组的名称或 GUID
- 设备 ID 会自动转换为 GUID
- 所有 assign/unassign 操作都支持同时操作多个目标

**权限要求：**
- `list/view/enable/disable/assign/unassign` 命令需要 **策略权限**
- `--peers` 需要 **设备权限:r**（用于 ID 到 GUID 的查找）
- `--users` 需要 **用户权限:r**（用于用户名到 GUID 的查找）
- `--device-groups` 需要 **设备组权限:r**（用于组名到 GUID 的查找）

---

#### 审计日志 （audits.py）

**查看帮助：**

    ./audits.py -h

**查看连接审计：**

    ./audits.py --url <url> --token <token> view-conn [--remote <peer_id>] [--conn-type <type>] [--page-size <n>] [--current <n>] [--created-at <"YYYY-MM-DD HH:MM:SS">] [--days-ago <n>]

**查看文件审计：**

    ./audits.py --url <url> --token <token> view-file [--remote <peer_id>] [--page-size <n>] [--current <n>] [--created-at <"YYYY-MM-DD HH:MM:SS">] [--days-ago <n>]

**查看告警审计：**

    ./audits.py --url <url> --token <token> view-alarm [--device <device_id>] [--page-size <n>] [--current <n>] [--created-at <"YYYY-MM-DD HH:MM:SS">] [--days-ago <n>]

**查看控制台操作审计：**

    ./audits.py --url <url> --token <token> view-console [--operator <username>] [--page-size <n>] [--current <n>] [--created-at <"YYYY-MM-DD HH:MM:SS">] [--days-ago <n>]

**过滤条件：**  
`--remote`：对端 ID（用于连接或文件审计）  
`--conn-type`：连接类型（0=远程桌面，1=文件传输，2=端口转发，3=查看摄像头，4=终端）  
`--device`：设备 ID（用于告警审计）  
`--operator`：操作员用户名（用于控制台审计）  
`--created-at`：本地时间过滤，如 `"2025-09-16 14:15:57"`  
`--days-ago`：筛选指定天数内的记录  
`--page-size` / `--current`：分页参数

**示例：**

    ./audits.py --url https://example.com --token <token> view-conn --remote 123456789 --days-ago 7

##### 断开活动连接

`POST /api/audits/disconnect` 接口需要 RustDesk Server Pro 1.8.9 或更高版本。请确认 `./audits.py -h` 的输出中有 `disconnect` 命令。管理员创建 API 令牌时，需将**审计日志权限**设为 **Read and write**（读写，`audits: rw`）。

在 `view-conn` 的输出中找到要断开的连接，确认记录中有 `"running": true`。将这条记录的 `guid` 传给 `--audit-guid`（别名 `--guid`）。

    ./audits.py --url <url> --token <token> disconnect --audit-guid <guid>

脚本发送的请求体为 `{"audit_guid": "<guid>"}`。只有服务器返回 `{"succ": true}` 时，脚本才会报告成功。

## 搜索设备
1. 进入设备页面。
2. 在设备名称搜索字段中输入名称并点击 `查询` 或按 <kbd>Enter</kbd>。
3. 要使用通配符，请在搜索词的开头、结尾或两端添加 `%`。
