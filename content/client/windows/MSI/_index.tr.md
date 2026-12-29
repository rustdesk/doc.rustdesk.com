---
title: "MSI"
weight: 49
description: "MSI paketi ve sessiz dağıtım için komut satırı parametreleriyle RustDesk'i Windows'a kurun. msiexec ile kurulum klasörünü, kısayolları, yazıcı desteğini ve yükseltme seçeneklerini ayarlamayı öğrenin."
keywords: ["RustDesk", "MSI", "sessiz kurulum", "Windows"]
---

`msiexec` ve kurulum parametreleriyle sessiz Windows dağıtımı yapmanız gerektiğinde RustDesk MSI paketini kullanın.

MSI paketi, sessiz kurulum için komut satırı parametrelerini destekler.

## MSI paketini ne zaman kullanmalısınız?

`msiexec`, yönetilen paketleme araçları veya sessiz kurulum iş akışları aracılığıyla standart Windows yazılım dağıtımı yapmanız gerektiğinde MSI paketini kullanın. Halihazırda MSI tabanlı dağıtım ve yükseltme süreçlerini kullanan kurumsal ortamlar için en uygun seçenektir.

## MSI hakkında kısa bilgiler

- MSI, sessiz Windows dağıtımı için en iyisidir
- Kurulum yolunu, kısayol davranışını ve yazıcı kurulumunu parametrelerle ayarlayabilirsiniz
- Yükseltmeler önceki kurulum ayarlarını yeniden kullanabilir
- `2024-08-05` öncesindeki sürümlerde sessiz kurulum ve onarma sorunları olabilir
- Ayrıntılı bir kurulum günlüğüne ihtiyacınız olduğunda `/l*v install.log` seçeneğini kullanın

## Parametreler

## INSTALLFOLDER

Kurulum klasörü.

**Varsayılan**: `[ProgramFiles6432Folder]\[app name]`, genellikle `C:\Program Files\[app name]`.


## CREATESTARTMENUSHORTCUTS

Başlat menüsü kısayolu oluşturulsun mu.

**Varsayılan**:
1. Kurulum. Varsayılan `1`.
2. Yükseltme. Varsayılan olarak son kurulum seçenekleri kullanılır.

| Hayır | Değer | Açıklama |
| :---: | :---: | :---: |
| 1 | `1` | Evet |
| 2 | `0` | Hayır |
| 3 | `Y` | Evet, `1` ile aynı |
| 4 | `N` | Hayır, `0` ile aynı |

## CREATEDESKTOPSHORTCUTS

Masaüstü kısayolu oluşturulsun mu.

**Varsayılan**:
1. Kurulum. Varsayılan `1`.
2. Yükseltme. Varsayılan olarak son kurulum seçenekleri kullanılır.

| Hayır | Değer | Açıklama |
| :---: | :---: | :---: |
| 1 | `1` | Evet |
| 2 | `0` | Hayır |
| 3 | `Y` | Evet, `1` ile aynı |
| 4 | `N` | Hayır, `0` ile aynı |

## INSTALLPRINTER

Yazıcı kurulsun mu. Yazıcı, kontrol edilen taraftaki yazdırma işlerini yerel olarak yürütmek için kullanılır.

`1.3.9` sürümünden itibaren.

**Varsayılan**:
1. Kurulum. Varsayılan `1`.
2. Yükseltme. Varsayılan olarak son kurulum seçenekleri kullanılır.

| Hayır | Değer | Açıklama |
| :---: | :---: | :---: |
| 1 | `1` | Evet |
| 2 | `0` | Hayır |
| 3 | `Y` | Evet, `1` ile aynı |
| 4 | `N` | Hayır, `0` ile aynı |

# Örnekler

**Dikkat**: `2024-08-05` öncesindeki sürümlerde sessiz kurulum ve sessiz onarma ile ilgili sorunlar vardır. Lütfen önce kaldırın, ardından kurun.

## Kurulum parametreleriyle kurulum

Sessiz kurulum, kurulum yolunu ayarlama, masaüstü kısayolu oluşturmama, başlat menüsü kısayolu oluşturma.

```
msiexec /i RustDesk-1.msi /qn INSTALLFOLDER="D:\Program Files\RustDesk" CREATESTARTMENUSHORTCUTS="Y" CREATEDESKTOPSHORTCUTS="N" INSTALLPRINTER="N" /l*v install.log
```

**Not**: `/l*v install.log`, yürütme günlüğünü `install.log` dosyasına yazdırmak anlamına gelir.

## Yükseltme, parametresiz

Önceki kurulum yolu ve kurulum seçenekleriyle yükseltme.

```
msiexec /i RustDesk-2.msi /qn /l*v install.log
```

## Yükseltme, kurulum seçeneklerini değiştirme

```
msiexec /i RustDesk-2.msi /qn INSTALLFOLDER="C:\Program Files\RustDesk" CREATESTARTMENUSHORTCUTS="N" CREATEDESKTOPSHORTCUTS="N" INSTALLPRINTER="N" /l*v install.log
```
