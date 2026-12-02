---
title: Strategi
weight: 200
description: "Gunakan Strategi di RustDesk Server Pro untuk menerapkan kebijakan keamanan dan setelan client secara serentak ke perangkat, user, dan grup perangkat."
keywords: ["rustdesk strategy", "manajemen kebijakan rustdesk", "setelan massal rustdesk", "strategi perangkat rustdesk", "rustdesk server pro strategy"]
---

Gunakan **Strategi (*Strategy*)** untuk menyebarkan konfigurasi dan kebijakan keamanan ke banyak komputer client RustDesk sekaligus secara terpusat dari web console.

Strategi adalah sarana bagi administrator RustDesk untuk memperbarui opsi keamanan pada halaman pengaturan client secara massal. Administrator dapat membuat berbagai profil strategi berbeda dan menerapkannya ke perangkat target.

## Apa itu Strategi di RustDesk Server Pro?

Strategi adalah lapisan kebijakan massal untuk setelan client pada RustDesk Server Pro. Gunakan fitur ini saat Anda ingin menstandardisasi setelan keamanan atau perilaku antarmuka di banyak perangkat atau pengguna tanpa perlu mengubahnya satu per satu di setiap komputer.

## Ringkasan cepat strategi

- Strategi dirancang untuk manajemen konfigurasi client massal
- Satu perangkat hanya dapat dikendalikan oleh satu strategi aktif dalam satu waktu
- Strategi Perangkat memiliki prioritas tertinggi
- Strategi Pengguna menimpa Strategi Grup Perangkat
- Jika suatu strategi dinonaktifkan, perangkat yang terdaftar di dalamnya tidak lagi dikelola oleh strategi tersebut

## Tingkat prioritas penugasan strategi

| Tipe Strategi | Prioritas |
| --- | --- |
| Strategi Perangkat (*Device Strategy*) | Tertinggi |
| Strategi Pengguna (*User Strategy*) | Sedang |
| Strategi Grup Perangkat (*Device Group Strategy*) | Terendah |

## Membuat Strategi (Create Strategies)

Anda dapat membuat strategi baru dengan mengklik tombol `+` dan melakukan berbagai tindakan dengan mengarahkan kursor ke kartu strategi lalu mengklik menu opsi.

Pada menu pop-up, Anda dapat memilih untuk mengaktifkan (**Enable**) atau menonaktifkan (**Disable**) strategi, mengubah nama (**Rename**), menduplikasi (**Duplicate**), atau menghapusnya (**Delete**). Selain itu, Anda dapat mengklik **Edit Devices** untuk mengubah perangkat yang terikat ke strategi tersebut, atau mengklik **Edit Users** untuk mengubah pengguna yang terikat ke strategi tersebut.

Di sisi kanan menu strategi, Anda dapat melihat jumlah perangkat yang secara nyata menerapkan strategi tersebut dengan memperhitungkan aturan prioritasnya.

![](/docs/en/self-host/rustdesk-server-pro/strategy/images/strategy_menu.png)

## Strategi Perangkat, Strategi Pengguna, dan Strategi Grup Perangkat

Strategi diterapkan mengikuti urutan prioritas berikut:
1. Strategi Perangkat (Prioritas tertinggi)
2. Strategi Pengguna
3. Strategi Grup Perangkat (Prioritas terendah)

Setiap perangkat hanya dapat dikelola oleh satu strategi pada satu waktu:
- Strategi Perangkat mengalahkan Strategi Pengguna maupun Strategi Grup Perangkat.
- Strategi Pengguna mengalahkan Strategi Grup Perangkat.
- Strategi Grup Perangkat berlaku untuk semua perangkat di dalam grup tersebut yang belum memiliki penugasan Strategi Perangkat atau Strategi Pengguna.

## Mengatur Perangkat (Edit Devices)

Saat Anda mengklik menu **Edit Devices**, kotak dialog berisi seluruh daftar perangkat akan terbuka. Anda dapat mencentang atau menghapus centang pada kotak pilihan, lalu mengklik tombol **Save** untuk menerapkan perubahan perangkat pada halaman saat ini. Jika Anda perlu mengubah perangkat di halaman lain, silakan navigasikan ke halaman tersebut. Anda juga dapat menggunakan menu dropdown di sudut kanan atas untuk memfilter perangkat.

Format kolom Strategi: strategi perangkat / strategi pengguna / strategi grup perangkat, atau tanda "-" untuk strategi default.

Berikut adalah contoh kotak dialog yang muncul saat Anda mengklik `Edit Devices` pada menu strategi "demo1". Pada contoh ini, perangkat "1981241962" menerapkan strategi "demo3"; perangkat "1279471875" menerapkan strategi "demo2"; perangkat "a123456" menerapkan strategi "demo1"; sedangkan perangkat "1227624460" menerapkan strategi default.

![](/docs/en/self-host/rustdesk-server-pro/strategy/images/edit_devices.png)

## Mengatur Pengguna (Edit Users)

Saat Anda mengklik menu **Edit Users**, kotak dialog berisi seluruh daftar pengguna akan terbuka. Anda dapat mengubah centang pada kotak pilihan lalu mengklik tombol **Save** untuk menyimpan perubahan pengguna di halaman saat ini. Gunakan menu dropdown di sudut kanan atas untuk memfilter pengguna.

Berikut adalah contoh kotak dialog saat Anda mengklik `Edit Users` pada menu strategi "demo2". Pada contoh ini, user "admin" menerapkan strategi "default"; user "user1" menerapkan strategi "demo2"; dan user "user2" menerapkan strategi "demo3".

![](/docs/en/self-host/rustdesk-server-pro/strategy/images/edit_users.png)

## Mengatur Grup Perangkat (Edit Device Groups)

Saat Anda mengklik menu **Edit Device Group**, kotak dialog berisi seluruh grup perangkat akan terbuka. Anda dapat mencentang grup yang diinginkan lalu mengklik tombol **Save** untuk menerapkan perubahan.

Berikut adalah contoh kotak dialog saat mengklik `Edit Device Group` pada menu strategi "demo1". Pada contoh ini, grup "device_group1" menerapkan strategi "demo1"; grup "group2" menerapkan strategi "demo2"; dan grup "group3" menerapkan strategi "default".

![](/docs/en/self-host/rustdesk-server-pro/strategy/images/edit_device_groups.png)

## Sinkronisasi Strategi (Strategy Synchronization)

Setiap perangkat hanya dapat dikelola oleh satu strategi. Jika strategi tersebut dinonaktifkan, perangkat tidak lagi dikelola oleh strategi mana pun. Saat menyinkronkan strategi, RustDesk mencatat stempel waktu (*timestamp*) strategi lokal dan server untuk menentukan kapan sinkronisasi perlu dilakukan:

* Jika pengguna lokal mengubah opsi yang tidak dikunci, client akan tetap menggunakan opsi pengguna tersebut.
* Jika administrator mengubah isi dari kebijakan strategi, opsi pada client akan otomatis disinkronkan.
* Jika administrator memindahkan perangkat ke strategi baru, opsi pada client akan otomatis disinkronkan.

## Mengubah Kebijakan Strategi (Edit Strategies)

Di bagian bawah kartu strategi, klik **Edit**, lakukan perubahan konfigurasi yang diinginkan, lalu klik **Submit**. Kebijakan strategi akan otomatis disinkronkan ke seluruh perangkat target dalam waktu maksimal 30 detik.
