---
title: RustDesk Server OSS
description: "Jalankan server RustDesk OSS sendiri dengan backend open-source gratis. Pelajari fitur yang disertakan, kapan memilih versi OSS, dan cara menginstal layanan ID dan relay RustDesk."
keywords: ["rustdesk server oss", "server rustdesk open source", "server rustdesk self-hosted", "rustdesk hbbs", "rustdesk hbbr", "rustdesk docker", "instalasi server rustdesk", "server relay rustdesk", "server id rustdesk", "self-hosting komunitas rustdesk"]
weight: 100
pre: "<b>2.1. </b>"
---

RustDesk Server OSS adalah backend *self-hosted* gratis dan *open-source* untuk RustDesk. Versi ini memungkinkan Anda menjalankan layanan server ID dan *relay* sendiri, menjaga jalur transmisi remote desktop tetap berada di bawah infrastruktur yang Anda kelola, serta memasangnya di cloud (VPS) maupun server lokal (*on-premises*).

Gunakan RustDesk Server OSS jika Anda memerlukan fungsionalitas dasar remote desktop mandiri dan terbiasa mengelola instalasi, konfigurasi jaringan, serta pembaruan server secara manual. Jika organisasi Anda memerlukan web console, akses API, integrasi OIDC/LDAP, 2FA, manajemen perangkat terpusat, atau fitur multi-relay, pertimbangkan untuk menggunakan [RustDesk Server Pro](/docs/id/self-host/rustdesk-server-pro/).

{{% notice note %}}
Bacaan pendukung: [mengapa melakukan self-host software remote desktop](https://rustdesk.com/blog/why-self-host-remote-desktop-software).
{{% /notice %}}

## Apa saja yang disertakan dalam RustDesk Server OSS?

- `hbbs`: Layanan server untuk penentuan ID perangkat, sinyal (*rendezvous*), dan pemicu koneksi langsung (*NAT hole punching*).
- `hbbr`: Layanan server *relay* untuk meneruskan lalu lintas data jika koneksi langsung *peer-to-peer* terhalang oleh firewall atau NAT ketat.
- Dukungan komunitas serta dokumentasi lengkap melalui forum dan [Discord](https://discord.com/invite/nDceKgxnkV).

## Memulai dengan RustDesk Server OSS

- Mulai dari panduan [Instalasi](/docs/id/self-host/rustdesk-server-oss/install/) untuk metode instalasi langsung di server Linux.
- Gunakan panduan [Docker](/docs/id/self-host/rustdesk-server-oss/docker/) jika Anda lebih menyukai arsitektur container Docker Compose.
- Gunakan panduan [Windows & PM2 / NSSM](/docs/id/self-host/rustdesk-server-oss/windows/) untuk deployment di sistem operasi Windows.
- Gunakan panduan [Synology](/docs/id/self-host/rustdesk-server-oss/synology/) untuk instalasi pada perangkat Synology NAS.

{{% notice note %}}
Jika Anda memasang server sendiri di jaringan rumah atau kantor dan gagal terhubung melalui IP publik atau domain, silakan pelajari [panduan masalah NAT Loopback](/docs/id/self-host/nat-loopback-issues/).
{{% /notice %}}

{{% children depth="3" showhidden="true" %}}
