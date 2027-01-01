---
title: 2FA
weight: 16
description: "RustDesk Server Pro account login and incoming remote connections use separate two-factor authentication (2FA) settings. Enabling one leaves the other unchanged."
keywords: ["rustdesk 2fa", "rustdesk totp", "rustdesk email verification", "rustdesk authenticator", "rustdesk server pro 2fa"]
---

RustDesk Server Pro account login and incoming remote connections use separate two-factor authentication (2FA) settings. Enabling one leaves the other unchanged.

## Set up 2FA for your account

Use this guide to enable two-factor authentication in RustDesk Server Pro for stronger account security.

When logging in to your account, turning on Two-Factor Authentication (2FA) verification can improve account security.

## Which 2FA method should you choose?

| Method | Best for | Why you would use it |
| --- | --- | --- |
| Email verification | Simpler deployments that already rely on SMTP | Easiest to roll out when users do not already use an authenticator app |
| TOTP | Stronger day-to-day account security | More secure and more standard for long-term admin and operator accounts |

## 2FA quick answers

- RustDesk Server Pro supports email verification and TOTP
- When TOTP is enabled, email login verification is no longer used
- TOTP setup generates 6 backup codes
- Backup codes can only be used once
- Expired 2FA can still work, but re-enabling it refreshes the secret for better security

Our web console currently supports two kinds of 2FA:

1. Email verification
2. TOTP. A third-party authentication app is required to generate the verification code, such as [Authy](https://authy.com), [Microsoft Authenticator](https://www.microsoft.com/en-us/security/mobile-authenticator-app/) and [Google Authenticator](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2) authentication app.

You first need to go to the account settings page.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/1-settings-account.png)

## Email verification

To enable email verification for login, you need:

1. Set email.
2. Enable the `Enable email login verification` option.
3. Click on `Submit`.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/2-2fa-email-1.png)

When we log in next time, RustDesk will send us a verification code email, and the web page will also jump to the verification page.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/2-2fa-email-2.png)

## TOTP

TOTP is a widely used 2FA method, so in the web console of RustDesk Server Pro, 2FA refers to TOTP verification.

### Prepare authentication app

First, you need to prepare an authentication app.
You can choose from these types [Authy](https://authy.com), [Microsoft Authenticator](https://www.microsoft.com/en-us/security/mobile-authenticator-app/) and [Google Authenticator](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2) authentication app.

### Enable 2FA

When the `Enable 2FA` button is displayed on the settings page, it means that 2FA is not currently enabled.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-enable-1.png)

Click the button and a form will pop up to enable 2FA.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-enable-2.png)

Open the authenticator app, add an account by scanning the QR code.

If you are inconvenient to scan the QR code, you can also enter the code here directly.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-enable-3.png)

After adding the account in the authenticator app, enter the verification code in the authenticator app to turn on 2FA.

After 2FA is successfully turned on, RustDesk Server Pro will also be bound to 6 **backup codes**. So that you can use these **backup codes** to pass the verification even if you are unable to use the authenticator app.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-enable-4.png)

{{% notice note %}}
1. These backup codes can only be used once.

2. Please keep the backup codes in a safe place.
{{% /notice %}}

### Login verification

When 2FA is enabled, email login verification is no longer used. We will be using 2FA login verification instead.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-enable-login-5.png)

When logging in, you will be redirected to the verification page.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-enable-login-6.png)

### Modify settings

When 2FA is enabled, modifying account settings requires additional 2FA verification.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-settings-1.png)

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-settings-2.png)

### 2FA state

2FA has a total of 3 states: not enabled, enabled and expired.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-state-not-enabled.png)

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-state-enabled.png)

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-state-expired.png)

{{% notice note %}}
2FA can still be used normally after it expires. It just means that the 2FA settings haven't been changed for a long time (default 180 days). For security reasons, we recommend re-enabling 2FA, so the secret data can been updated.
{{% /notice %}}

## Enforce 2FA for account login

- For existing accounts, open **Users** in the web console, select one or more users, choose **More → Enable 2FA Enforcement** and confirm.
- For new accounts, enable **Settings → Others → Enforce 2FA for new users** and save. This setting only applies to accounts created while it is on. Turning it off leaves existing requirements in place.

Enforcement requires an authenticator app (TOTP). Email verification alone is insufficient. Users who have yet to set up TOTP must sign in to the web console at their next login, scan the QR code and confirm the code before signing in to the client. To make 2FA optional again, choose **More → Disable 2FA Enforcement**. This keeps the user's existing authenticator setup.

## 2FA for remote connections

On the desktop receiving connections, open **Settings → Security → 2FA → Enable two-factor authentication**. Scan the QR code with an authenticator app and enter the six-digit code to finish setup. When the connecting client asks for a code, use the entry for the remote device in your app. The Server Pro account has a separate entry.
