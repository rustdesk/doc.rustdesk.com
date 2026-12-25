---
title: Access Control
weight: 16
description: "Require login for remote connections in RustDesk Server Pro and control access to assigned and unassigned devices through user and device group rules."
keywords: ["rustdesk access control", "rustdesk device permissions", "rustdesk user group access", "rustdesk server pro permissions", "rustdesk device assignment"]
---

Access Control determines who can connect to a device through RustDesk Server Pro. The server checks the account signed in on the **controlling client** against the **remote device's assignments**. Assigning the controlling device to a user in the web console does not sign the operator in. To configure actions such as file transfer during a session, see [Control Role](/docs/en/self-host/rustdesk-server-pro/control-role/).

## Access by device assignment

An enabled device can be **assigned** or **unassigned**. For an assigned device, the operator signs in on the controlling client. If the device has both a user and a device group, either assignment can grant access.

![Access to an assigned device can come from the assigned user, a rule within or between user groups, or a device-group grant to the operator or their group. For unassigned devices, the server can allow access without login, require login, or require an administrator login.](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-access-branches.svg)

## Require login before access

1. Sign in to the web console as an administrator and open **Settings → Others**.
2. Turn on **Login is required on the control end before access** and click **Submit**.
3. On the device you connect **from**, sign in to your RustDesk account in the client. If your session expires, sign in again before starting a new connection.

![Login is required on the control end before access enabled, with the separate admin-only switch below it](/docs/en/self-host/rustdesk-server-pro/permissions/images/require-login.png)

A device assigned to a user or a device group already requires the operator to sign in. The login switch extends this requirement to **unassigned devices**, which have neither a user nor a device group. Licenses with a concurrent connection limit always require login and show the switch locked on.

For unassigned devices, use the following settings to choose who can connect.

| Who should be able to connect? | Settings |
| --- | --- |
| Anyone, including signed-out operators | Leave both switches off. This option is available on licenses without a concurrent connection limit. |
| Any signed-in user | Enable **Login is required on the control end before access** and leave **Only admin can access unassigned devices** off. |
| Signed-in administrators only | Enable **Only admin can access unassigned devices**. This restriction applies regardless of the login switch. |

## Device access permissions

In **Devices**, click **Edit** next to the remote device. Select a **User**, a **Group** (device group), or both, then click **OK**. The example assigns *Office-PC-01* to the user *morgan* and the device group *Office PCs*.

![Device assignment form with morgan in User and Office PCs in Group](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-assignment.png)

A device can have one assigned user and one device group. For scripted assignment, use the client’s `--assign` command with `--user_name` or `--device_group_name`. See [Assign via Token from Command Line](/docs/en/self-host/rustdesk-server-pro/console/#assign-via-token-from-command-line).

| Remote device assignment | Who can connect |
| --- | --- |
| User only | The assigned user and anyone allowed by that user's group rules. |
| Device group only | Users listed in the device group's access rules and members of the user groups listed there. |
| Both a user and a device group | Anyone allowed through either assignment. |
| Neither | Access follows the two settings for unassigned devices above. |

A disabled device rejects connections. A disabled user cannot initiate a connection, and devices assigned to a disabled user also reject connections, even when a group rule would otherwise grant access.

These rules apply when starting a connection. During an existing session, **Settings → Others → Allow switch sides to bypass access control** lets the participants switch sides even if login or access rules would normally block the reverse connection. This option is off by default. A disabled device still rejects the connection.

### Keep the assigned user when signing in and out

Requires RustDesk Server Pro 1.8.9 or later.

By default, when a user signs in to the RustDesk client or refreshes the session, the server assigns the device to that user. Signing out clears the assignment.

To keep the assigned user unchanged, open **Settings → Others** as an administrator, select **Disable automatic device assignment to users on login and unassignment on logout**, and click **Submit**.

With this option enabled, *Office-PC-01* stays assigned to *morgan* even if another user signs in, refreshes the session, or signs out. If the **User** field was empty, it stays empty. Administrators can still assign users manually or through `preset-user-name` in a custom client.

## User Group Access Settings

Open **Groups → User Groups** and click **Edit** next to the group. The three controls apply to devices assigned to users.

- **Allow connections within group** lets members connect to devices assigned to other members of the same group. It is on by default. Turning it off still lets users reach their own devices.
- **Allow connections to other groups** selects the groups whose devices members of this group can reach.
- **Allow connections from other groups** selects the groups whose members can reach devices assigned to users in this group.

For example, to let *Support* reach devices assigned to *Finance* users, edit *Support*, add *Finance* under **Allow connections to other groups**, and click **OK** to save. You can set the same rule by editing *Finance* and adding *Support* under **Allow connections from other groups**. You only need to enter it once. To grant access in the reverse direction, add a second rule.

![Support user group allowing outgoing connections to Finance, with no incoming group selected](/docs/en/self-host/rustdesk-server-pro/permissions/images/user-group-access.png)

## Device Group Access Settings

Use a device group to grant access to a set of devices. In this example, everyone in the *Support* user group and two individual users, *alex* and *sam*, need access to every device in *Office PCs*.

1. Open **Groups → Device Groups** and click **Edit** next to *Office PCs*.
2. Under **Allow connections from user groups**, select *Support*. Under **Allow connections from users**, select both *alex* and *sam*. Click **OK**.
3. In **Devices**, check that the target devices have *Office PCs* in the **Group** field.

![Office PCs device group granting access to the Support user group and the individual users alex and sam](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-group-access.png)

Adding a device to *Office PCs* makes it an assigned device even if its **User** field is empty. If it also has an assigned user, removing *Support* from the device group's rules still leaves any access granted through that user's group.

{{% notice note %}}
Device groups require RustDesk client 1.3.8 or later and RustDesk Server Pro 1.5.0 or later.
{{% /notice %}}
