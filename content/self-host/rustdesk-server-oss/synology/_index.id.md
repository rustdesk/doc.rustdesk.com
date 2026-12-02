---
title: Synology
weight: 22
description: "Self-host RustDesk Server OSS pada Synology NAS. Pilih panduan yang sesuai untuk DSM 6 atau DSM 7.2 Container Manager dan pasang dengan Docker pada model Synology yang didukung."
keywords: ["rustdesk synology", "rustdesk nas", "rustdesk synology docker", "rustdesk dsm 7.2", "rustdesk synology container manager"]
---

Gunakan panduan Synology ini untuk memasang RustDesk Server OSS pada perangkat Synology NAS, baik yang menggunakan DSM 6 maupun DSM 7.2+ dengan Container Manager.

Sistem operasi Synology memiliki dua antarmuka Docker: paket "Docker" lama (pada DSM 6 dan versi awal DSM 7) serta "Container Manager" (pada DSM 7.2 ke atas). Silakan pilih panduan yang sesuai dengan versi DSM perangkat NAS Anda.

## Panduan Synology mana yang sebaiknya dipilih?

| Versi DSM | Panduan yang tepat |
| --- | --- |
| DSM 7.2 dan versi lebih baru | [Synology DSM 7.2](/docs/id/self-host/rustdesk-server-oss/synology/dsm-7/) |
| DSM 6 atau DSM lama yang menggunakan paket "Docker" | [Synology DSM 6](/docs/id/self-host/rustdesk-server-oss/synology/dsm-6/) |

## Daftar periksa deployment Synology

1. Periksa versi sistem operasi DSM NAS Anda melalui Control Panel → Info Center.
2. Pasang paket Docker atau Container Manager melalui Synology Package Center.
3. Ikuti panduan instalasi RustDesk yang cocok dengan paket tersebut.
4. Buka port firewall yang diperlukan di router/NAS dan pastikan folder data persistent telah dibuat.

Jika Anda lebih terbiasa mengelola container di Synology menggunakan Portainer, silakan pelajari [tutorial lengkap dari Marius Hosting](https://mariushosting.com/how-to-install-rustdesk-on-your-synology-nas/).

{{% children depth="3" showhidden="true" %}}
