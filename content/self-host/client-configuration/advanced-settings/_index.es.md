---
title: Configuración Avanzada
weight: 49
description: "Documentación de RustDesk sobre Configuración Avanzada. Consulta guías de instalación, configuración, despliegue y solución de problemas."
keywords: ["rustdesk advanced settings", "rustdesk custom client settings", "rustdesk privilege levels", "rustdesk override settings", "rustdesk default settings"]
---

<!-- GEO-LOCALIZED-INTRO:START -->

## Respuesta rápida

La configuración avanzada en los clientes personalizados de RustDesk permite a los administradores predefinir, recomendar o bloquear opciones antes del despliegue. Úsela para mantener un comportamiento de seguridad y de interfaz coherente en todos los dispositivos gestionados.

## Puntos clave

- Los valores con mayor prioridad sobrescriben los ajustes con menor prioridad
- Los ajustes forzados impiden que el usuario final cambie opciones críticas
- Pruebe primero en un cliente de ejemplo antes de aplicar el mismo perfil a gran escala

<!-- GEO-LOCALIZED-INTRO:END -->

Todas las configuraciones avanzadas en clientes personalizados están cubiertas aquí.

## Niveles de Privilegio para Configuraciones

Hay cuatro tipos de configuraciones:

1. Configuraciones de anulación, en `Consola Web` → `Clientes Personalizados`
2. Configuraciones predeterminadas, en `Consola Web` → `Clientes Personalizados`
3. Configuraciones de usuario, en el cliente RustDesk
4. Configuraciones de estrategia, en `Consola Web` → `Estrategias`

La jerarquía de privilegios para estas configuraciones es la siguiente: `Anulación > Estrategia > Usuario > Predeterminado`.

## Configuración de Seguridad

### access-mode

Establece el modo de acceso (permisos) para conexiones entrantes.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Permisos
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | custom, full, view | custom | `access-mode=custom` |

### enable-keyboard

Habilita entrada de teclado/ratón para conexiones entrantes.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Permisos → Habilitar teclado
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-keyboard=Y` |

### enable-clipboard

Habilita copiar y pegar para conexiones entrantes.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Permisos → Habilitar portapapeles
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-clipboard=Y` |

### enable-file-transfer

Habilita copia y pegado de archivos o transferencia de archivos (sesión) para conexiones entrantes.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Permisos → Habilitar transferencia de archivos
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-file-transfer=Y` |

### enable-camera

Habilita cámara para conexiones entrantes.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Permisos → Habilitar cámara
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-camera=Y` |

### enable-terminal

Habilitar terminal para conexiones entrantes.

**Ubicación**:

**Escritorio** Ajustes → Seguridad → Permisos → Habilitar terminal

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-terminal=Y` |

### enable-remote-printer

Habilita impresora remota para conexiones entrantes.

**Ubicación**:

1. **Windows** Configuración → Seguridad → Permisos → Habilitar impresora remota

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-remote-printer=Y` |

### enable-audio

Habilita grabación de audio y transferencia al par.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Permisos → Habilitar Audio
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-audio=Y` |

### enable-tunnel

Habilita túnel TCP.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Permisos → Habilitar túnel TCP
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-tunnel=Y` |

### enable-remote-restart

Habilita reinicio por el lado de control.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Permisos → Habilitar reinicio remoto
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-remote-restart=Y` |

### enable-record-session

Habilita grabación de sesiones.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Permisos → Habilitar grabación de sesión
2. **Móvil** Configuración → Compartir pantalla → Habilitar grabación de sesión

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-record-session=Y` |

### enable-block-input

Habilita el lado de control para bloquear entrada de otros usuarios.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Permisos → Habilitar bloqueo de entrada de usuario (solo Windows)
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-block-input=Y` |

### enable-privacy-mode

Controla si el lado controlado permite que el lado de control use el modo privado.

Esto es diferente de [`privacy-mode`](#privacy-mode): esa configuración establece el comportamiento predeterminado del modo privado para cada par después de la primera conexión, mientras que `enable-privacy-mode` controla si el modo privado está permitido.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Permisos → Habilitar modo privado

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-privacy-mode=Y` |

### allow-remote-config-modification

Permite al lado de control cambiar configuraciones en la UI de RustDesk controlada.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Permisos → Habilitar modificación de configuración remota
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-remote-config-modification=Y` |

### enable-lan-discovery

Permite a pares LAN descubrirme.

Después del descubrimiento LAN, [WOL](https://en.wikipedia.org/wiki/Wake-on-LAN) puede funcionar si se soporta localmente.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Seguridad → Denegar descubrimiento LAN
2. **Móvil** Configuración → Compartir pantalla → Denegar descubrimiento LAN

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| Y | Y, N | Y | `enable-lan-discovery=Y` |

### direct-server

Habilita acceso directo por IP.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Seguridad → Habilitar acceso directo por IP
2. **Móvil** Configuración → Compartir pantalla → Acceso directo por IP

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `direct-server=Y` |

### direct-access-port

Puerto de acceso directo por IP.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Seguridad → Puerto de acceso directo por IP (Mostrar si "Habilitar acceso directo por IP" está marcado)
2. **Móvil** Configuración → Compartir pantalla → Acceso directo por IP

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N |  | 21118 | `direct-access-port=21118` |

### ip-blacklist

El cliente controlado bloquea las conexiones entrantes cuya IP de origen coincide con una entrada, aunque `whitelist` también la permita.

Para aplicar `ip-blacklist` mediante una estrategia de Server Pro, el cliente controlado debe incluir los cambios de [PR #17759](https://github.com/rustdesk/rustdesk/pull/17759). Los clientes anteriores ignoran la regla sin avisar.

**Ubicación**

1. **Escritorio** Ajustes → Seguridad → Seguridad → Usar la lista de bloqueo de IP
2. **Móvil** Ajustes → Compartir pantalla → Usar la lista de bloqueo de IP

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Direcciones IPv4/IPv6 o rangos CIDR separados por comas | Vacío o `,` (desactivado) | `ip-blacklist=192.0.2.7,203.0.113.0/24,2001:db8::/64` |

### whitelist

Usar lista blanca de IP.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Seguridad → Usar lista blanca de IP
2. **Móvil** Configuración → Compartir pantalla → Usar lista blanca de IP

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | `,` o `<ip1>,<ip2>,<ip3>` | `,` significa sin filtro | `whitelist=,` |

Se admite la notación CIDR, por ejemplo `whitelist=192.168.1.0/24,10.0.0.5`.

### id-whitelist

Usar lista blanca de ID. Solo los ID de la lista pueden conectarse a este dispositivo.

Se admiten comodines: `*` coincide con cualquier número de caracteres, `?` con exactamente un carácter. No se distingue entre mayúsculas y minúsculas.

**Nota**: El ID lo comunica el cliente que se conecta, por lo que no es un mecanismo de autenticación. Esta lista blanca reduce la exposición, no sustituye a la contraseña ni al 2FA.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Seguridad → Permitir solo IDs de la lista blanca
2. **Móvil** Configuración → Compartir pantalla → Permitir solo IDs de la lista blanca

| Instalación requerida | Valores | Predeterminado | Ejemplo | Versión |
| :------: | :------: | :------: | :------: | :------: |
| N | `,` o `<id1>,<id2>,<id3>` | `,` significa sin filtro | `id-whitelist=123456789,98765432?,abc*` | >= 1.5.0 |

### allow-auto-disconnect & auto-disconnect-timeout

Cierra automáticamente sesiones entrantes después de un período de inactividad del usuario.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Seguridad → Cerrar automáticamente sesiones entrantes en inactividad del usuario
2. **Móvil** Configuración → Compartir pantalla → Cerrar automáticamente sesiones entrantes en inactividad del usuario

| Opción | Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: | :------: |
| allow-auto-disconnect | N | Y, N | N | `allow-auto-disconnect=Y` |
| auto-disconnect-timeout | N | Tiempo de espera en minutos | 10 | `auto-disconnect-timeout=10` |

### allow-only-conn-window-open

Solo permite conexión si la ventana de RustDesk está abierta.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Seguridad → Solo permitir conexión si la ventana de RustDesk está abierta
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| Y | Y, N | N | `allow-only-conn-window-open=N` |

### approve-mode

Acepta conexiones entrantes vía contraseña o clic manual.

**Ubicación**:

1. **Escritorio** Configuración → Seguridad → Contraseña → Cuadro desplegable
2. **Móvil** Compartir pantalla → Menú desplegable arriba-derecha

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | password, click, password-click | password-click | `approve-mode=password-click` |

### verification-method

Qué tipo de contraseña se puede usar, `contraseña temporal` se refiere a la contraseña aleatoria de un solo uso.

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | use-temporary-password, use-permanent-password, use-both-passwords | use-both-passwords | `verification-method=use-permanent-password` |

### temporary-password-length

1. **Escritorio** Ajustes → Seguridad → Contraseña → Longitud de la contraseña de un solo uso
2. **Móvil** Compartir pantalla → Menú desplegable en la esquina superior derecha → Longitud de la contraseña de un solo uso

La longitud de la contraseña temporal.

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | 6, 8, 10 | 6 | `temporary-password-length=6` |

### proxy-url

La URL del proxy.

Actualmente soporta `http` y `socks5`.

**Ubicación**:

1. **Escritorio** Configuración → Red → Proxy → Proxy Socks5/Http(s)
2. **Móvil**

Ejemplos:

1. **http** `proxy-url=http://192.168.0.2:12345`
2. **https** `proxy-url=https://192.168.0.2:12345`
3. **socks5** `proxy-url=socks5://192.168.0.2:1080`

### proxy-username & proxy-password

Nombre de usuario y contraseña del proxy.

**Ubicación**:

1. **Escritorio** Configuración → Red → Proxy → Proxy Socks5/Http(s)
2. **Móvil**

| Opción | Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: | :------: |
| proxy-username | N | | | `proxy-username=user` |
| proxy-password | N | | | `proxy-password=pass` |

## Configuración General

### theme

Controla el tema de la UI del cliente RustDesk.

**Ubicación**:

1. **Escritorio** Configuración → General → Tema
2. **Móvil** Configuración → Configuración → Tema

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | dark, light, system | system | `theme=system` |

### lang

Controla el idioma del cliente RustDesk.

**Ubicación**:

1. **Escritorio** Configuración → General → Idioma
2. **Móvil** Configuración → Configuración → Idioma

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | default, ar, bg, ... | default | `lang=default` |

Los idiomas actualmente disponibles son:

ar, bg, ca, cs, da, de, el, en, eo, es, et, fa, fr, he, hr, hu, id, it, ja, ko, kz, lt, lv, nb, nl, pl, pt, ro, ru, sk, sl, sq, sr, sv, th, tr, uk, vn, zh-cn, zh-tw

Puedes revisar [LANGS](https://github.com/rustdesk/rustdesk/blob/master/src/lang.rs#L45) en el código para la lista de idiomas más reciente.

### allow-auto-record-incoming

Graba automáticamente sesiones entrantes.

**Ubicación**:

1. **Escritorio** Configuración → General → Grabación → Grabar automáticamente sesiones entrantes
2. **Móvil** Configuración → Grabación → Grabar automáticamente sesiones entrantes

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-auto-record-incoming=Y` |

### allow-auto-record-outgoing

Graba automáticamente sesiones salientes.

**Ubicación**:

1. **Escritorio** Configuración → General → Grabación → Grabar automáticamente sesiones salientes
2. **Móvil** Configuración → Grabación → Grabar automáticamente sesiones salientes

| Instalación requerida | Valores | Predeterminado | Ejemplo | Versión |
| :------: | :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-auto-record-outgoing=Y` | >= 1.3.2 |

### hide-recording-button

Oculta el botón de grabación en las sesiones remotas del lado controlador. Esto no deshabilita la grabación. Si la grabación automática de sesiones salientes está habilitada, las sesiones se siguen grabando, pero los usuarios no pueden detener la grabación desde la barra de herramientas de la sesión.

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `hide-recording-button=Y` |

### video-save-directory

El directorio para guardar videos grabados.

Para las grabaciones que realiza el servicio de Windows instalado en el lado controlado, usa [`windows-service-video-save-directory`](#windows-service-video-save-directory).

**Ubicación**:

1. **Escritorio** Configuración → General → Grabación → Directorio de guardado de video
2. **Móvil** Configuración → Grabación

Valores predeterminados:

1. **macOS** ~/Movies/**app_name**
2. **Linux** ~/Videos/**app_name**
3. **Windows** %USERPROFILE%\Videos\\**app_name**
4. **Android** /Storage/emulated/0/**app_name**/ScreenRecord

**Nota**: Reemplaza **app_name** con el nombre actual de la aplicación.

### windows-service-video-save-directory

El directorio donde un cliente de Windows instalado guarda las grabaciones cuando se ejecuta como servicio. La ruta debe ser absoluta. Las rutas vacías o relativas se ignoran y RustDesk usa el directorio predeterminado en su lugar.

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| Y | Ruta absoluta de Windows | `<unidad del sistema>\ProgramData\<app_name>\recording` | `windows-service-video-save-directory=D:\RustDesk\recordings` |

### allow-auto-update

Permitir actualizaciones automáticas. Cuando está habilitado, el cliente descargará e instalará automáticamente la última versión de las versiones oficiales de GitHub cuando haya una nueva versión disponible.

Esta configuración solo se aplica en Windows cuando Tipo de conexión está establecido en Bidireccional o Entrante. No se aplica a Saliente.

**Ubicación**:

1. **Windows** Configuración → General → Otro → Actualización automática

| Instalación requerida | Valores | Predeterminado | Ejemplo | Versión |
| :------: | :------: | :------: | :------: | :------: |
| Y | Y, N | N | `allow-auto-update=Y` | >= 1.4.6 |

### enable-confirm-closing-tabs

Controla si mostrar un diálogo de confirmación antes de cerrar todas las pestañas remotas.

**Ubicación**:

1. **Escritorio** Configuración → General → Otro → Confirmar antes de cerrar múltiples pestañas
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-confirm-closing-tabs=Y` |

### allow-close-other-connections-on-remote-desktop-window-close

Establezca esta opción local en `Y` en el cliente Flutter nativo del dispositivo de control. Al cerrar manualmente la última pestaña o ventana de escritorio remoto de un equipo, el cliente también cierra las transferencias de archivos, sesiones de cámara, terminales, túneles TCP y conexiones RDP con ese equipo. Las conexiones con otros equipos siguen abiertas.

La opción no se activa si queda abierta otra vista del escritorio del mismo equipo o si la conexión se interrumpe temporalmente. [PR #17447](https://github.com/rustdesk/rustdesk/pull/17447)

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-close-other-connections-on-remote-desktop-window-close=Y` |

### enable-abr

Habilita bitrate adaptativo.

**Ubicación**:

1. **Escritorio** Configuración → General → Otro → Bitrate adaptativo
2. **Móvil** Configuración → Compartir pantalla → Bitrate adaptativo (beta)

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-abr=Y` |

### allow-remove-wallpaper

Remover fondo de pantalla durante sesiones entrantes.

**Ubicación**:

1. **Escritorio** Configuración → General → Otro → Remover fondo de pantalla durante sesiones entrantes
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-remove-wallpaper=N` |

### enable-open-new-connections-in-tabs

Controla si usar una nueva pestaña o una nueva ventana para abrir una nueva conexión.

**Ubicación**:

1. **Escritorio** Configuración → General → Otro → Abrir conexión en nueva pestaña
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-open-new-connections-in-tabs=Y` |

### allow-always-software-render

Siempre usar renderizado por software.

**Ubicación**:

1. **Escritorio** Configuración → General → Otro → Siempre usar renderizado por software
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-always-software-render=N` |

### enable-hwcodec

Habilita codificación por hardware para hacer la imagen más fluida.

**Ubicación**:

1. **Escritorio**
2. **Móvil** Configuración → Codec de hardware

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-hwcodec=Y` |

### peer-card-ui-type

Controla la vista de tarjetas de pares, incluye "Mosaicos grandes", "Mosaicos pequeños" y "Lista".

**Ubicación**:

1. **Escritorio** Inicio → Panel de pares → Icono de cuadrícula arriba-derecha
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | 0, 1, 2 | 0 | `peer-card-ui-type=0` |

**0** Mosaicos grandes  
**1** Mosaicos pequeños  
**2** Lista

### peer-sorting

Controla el orden de las tarjetas de pares.

**Ubicación**:

1. **Escritorio** Inicio → Panel de pares → Icono de ordenar arriba-derecha
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Remote ID, Remote Host, Username | Remote ID | `peer-sorting=Remote ID` |

### sync-ab-with-recent-sessions

Controla si sincronizar la libreta de direcciones con sesiones recientes.

**Ubicación**:

1. **Escritorio** Inicio → Panel de pares → Libreta de direcciones → Etiquetas → Menú desplegable → Sincronizar con sesiones recientes
2. **Móvil** Inicio → Panel de pares → Libreta de direcciones → Etiquetas → Menú desplegable → Sincronizar con sesiones recientes

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `sync-ab-with-recent-sessions=N` |

### sync-ab-tags

Controla si ordenar las etiquetas de la libreta de direcciones.

**Ubicación**:

1. **Escritorio** Inicio → Panel de pares → Libreta de direcciones → Etiquetas → Menú desplegable → Ordenar etiquetas
2. **Móvil** Inicio → Panel de pares → Libreta de direcciones → Etiquetas → Menú desplegable → Ordenar etiquetas

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `sync-ab-tags=N` |

### filter-ab-by-intersection

Filtrar libreta de direcciones por intersección de etiquetas.

**Vista previa**: [PR #5985](https://github.com/rustdesk/rustdesk/pull/5985)

**Ubicación**:

1. **Escritorio** Inicio → Panel de pares → Libreta de direcciones → Etiquetas → Menú desplegable → Filtrar por intersección
2. **Móvil** Inicio → Panel de pares → Libreta de direcciones → Etiquetas → Menú desplegable → Filtrar por intersección

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `filter-ab-by-intersection=N` |

### use-texture-render

**Ubicación**:

**Escritorio** Ajustes → General → Otros → Usar renderizado de texturas

Use el renderizado de texturas para que las imágenes sean más suaves. Puede intentar deshabilitar esta opción si encuentra problemas de renderizado. Solo disponible en escritorio.

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | linux:Y, macOS:N, win7:N, win10+:Y | `use-texture-render=Y` |

### enable-tcp-punch

Habilita la perforación de agujero TCP. Está habilitada de forma predeterminada tanto para servidores autoalojados como para servidores públicos.

**Ubicación**:

1. **Escritorio** Ajustes → General → Otros → Habilitar perforación de agujero TCP
2. **Móvil** Ajustes → Habilitar perforación de agujero TCP

Disponible desde RustDesk 1.5.0

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | Y | `enable-tcp-punch=N` |

### enable-udp-punch

**Ubicación**:

**Escritorio** Ajustes → General → Otros → Habilitar perforación de UDP
**Móvil** Ajustes → Habilitar perforación de UDP

Disponible desde RustDesk 1.4.1, RustDesk Server Pro 1.6.2

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | selfhost:N, de lo contrario:Y | `enable-udp-punch=N` |

### enable-ipv6-punch

**Ubicación**:

**Escritorio** Ajustes → General → Otros → Habilitar conexión P2P IPv6
**Móvil** Ajustes → General → Otros → Habilitar conexión P2P IPv6

Disponible desde RustDesk 1.4.1, RustDesk Server Pro 1.6.2

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | selfhost:N, de lo contrario:Y | `enable-ipv6-punch=N` |

### enable-webrtc

Habilita las conexiones P2P mediante WebRTC. Al igual que la perforación de UDP y las conexiones P2P IPv6, esta opción está deshabilitada de forma predeterminada para los servidores autoalojados. Establezca `enable-webrtc=Y` para habilitarla explícitamente.

**Ubicación**:

1. **Escritorio** Ajustes → General → Otros → Habilitar conexión WebRTC P2P
2. **Móvil** Ajustes → Habilitar conexión WebRTC P2P

Disponible desde RustDesk 1.5.0, RustDesk Server Pro 1.8.7

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | selfhost:N, de lo contrario:Y | `enable-webrtc=Y` |

### relay-fallback-delay

Tiempo, en segundos, que una conexión de relé ya establecida espera a una conexión directa WebRTC antes de utilizar el relé. Aumente el valor para dar más tiempo a una conexión directa lenta; redúzcalo para utilizar el relé antes cuando no sea posible establecer una conexión directa.

Solo se aplica cuando WebRTC está habilitado (`enable-webrtc`). El campo del cliente de escritorio se oculta cuando WebRTC está deshabilitado. Déjelo vacío para utilizar el valor predeterminado de 2.5 segundos. Los valores no válidos, cero o negativos también utilizan el valor predeterminado.

**Ubicación**:

**Escritorio** Ajustes → General → Otros → Habilitar conexión WebRTC P2P → Retardo antes de usar el relé en segundos

Disponible desde RustDesk 1.5.0

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Número positivo de segundos, o vacío | 2.5 | `relay-fallback-delay=2.5` |

### api-idle-heartbeat-interval-seconds

Define con qué frecuencia el cliente envía una señal de actividad al servidor API cuando no hay sesiones activas. Un intervalo mayor reduce el tráfico en conexiones de uso medido. Durante una sesión activa, el cliente envía la señal cada 3 segundos. Esta opción se aplica a los clientes de escritorio y Android.

Disponible desde RustDesk 1.5.4

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| De 15 a 300 segundos enteros | 15 | `api-idle-heartbeat-interval-seconds=60` |

## Ajustes de pantalla

### view-only

Esta opción establecerá la opción "solo vista" para cada par después de la primera conexión.

Luego la opción "solo vista" en las configuraciones de cada par controlará si la conexión es de solo vista.

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Otras opciones predeterminadas → Modo de vista
2. **Móvil** Configuración → Configuración de pantalla → Otras opciones predeterminadas → Modo de vista

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `view-only=Y` |

### show-monitors-toolbar

Controla si mostrar monitores en la barra de herramientas.

![show-monitors-toolbar](/docs/en/self-host/client-configuration/advanced-settings/images/show-monitors-toolbar.png)

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Otras opciones predeterminadas → Mostrar barra de herramientas de monitores
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `show-monitors-toolbar=Y` |

### collapse-toolbar

Controla si la barra de herramientas remota se colapsa después de conectar.

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Otras opciones predeterminadas → Colapsar barra de herramientas
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `collapse-toolbar=Y` |

### show-remote-cursor

Esta opción establecerá la opción "mostrar cursor remoto" para cada par después de la primera conexión.

Luego la opción "mostrar cursor remoto" en las configuraciones de cada par controlará si el cursor remoto se muestra en la página de control remoto.

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Otras opciones predeterminadas → Mostrar cursor remoto
2. **Móvil** Configuración → Configuración de pantalla → Otras opciones predeterminadas → Mostrar cursor remoto

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `show-remote-cursor=N` |

### follow-remote-cursor

Esta opción establecerá la opción "seguir cursor remoto" para cada par después de la primera conexión.

Luego la opción "seguir cursor remoto" en las configuraciones de cada par controlará si seguir el cursor remoto.

**Vista previa**: [PR 7717](https://github.com/rustdesk/rustdesk/pull/7717)

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Otras opciones predeterminadas → Seguir cursor remoto
2. **Móvil** Configuración → Configuración de pantalla → Otras opciones predeterminadas → Seguir cursor remoto

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `follow-remote-cursor=Y` |

### follow-remote-window

Esta opción establecerá la opción "seguir ventana remota" para cada par después de la primera conexión.

Luego la opción "seguir ventana remota" en las configuraciones de cada par controlará si seguir la ventana remota.

**Vista previa**: [PR 7717](https://github.com/rustdesk/rustdesk/pull/7717)

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Otras opciones predeterminadas → Seguir foco de ventana remota
2. **Móvil** Configuración → Configuración de pantalla → Otras opciones predeterminadas → Seguir foco de ventana remota

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `follow-remote-window=Y` |

### zoom-cursor

Esta opción establecerá la opción "zoom cursor" para cada par después de la primera conexión.

La opción "zoom cursor" en las configuraciones de cada par controlará luego si el cursor se escala basado en la escala de imagen actual.

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Otras opciones predeterminadas → Zoom cursor
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `zoom-cursor=Y` |

### show-quality-monitor

Esta opción establecerá la opción "mostrar monitor de calidad" para cada par después de la primera conexión.

La opción "mostrar monitor de calidad" en las configuraciones de cada par controlará luego si mostrar el monitor de calidad.

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Otras opciones predeterminadas → Mostrar monitor de calidad
2. **Móvil** Configuración → Configuración de pantalla → Otras opciones predeterminadas → Mostrar monitor de calidad

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `show-quality-monitor=Y` |

### disable-audio

Esta opción establecerá la opción "deshabilitar audio" para cada par después de la primera conexión.

La opción "deshabilitar audio" en las configuraciones de cada par controlará luego si reproducir sonido.

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Otras opciones predeterminadas → Silenciar
2. **Móvil** Configuración → Configuración de pantalla → Otras opciones predeterminadas → Silenciar

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `disable-audio=Y` |

### enable-file-copy-paste

Esta opción establecerá la opción "habilitar copiar y pegar archivos" para cada par después de la primera conexión.

La opción "habilitar copiar y pegar archivos" en las configuraciones de cada par controlará luego si habilitar copiar y pegar archivos en la conexión.

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Otras opciones predeterminadas → Habilitar copiar y pegar archivos (solo Windows)
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `enable-file-copy-paste=Y` |

### disable-clipboard

Esta opción establecerá la opción "deshabilitar portapapeles" para cada par después de la primera conexión.

La opción "deshabilitar portapapeles" en las configuraciones de cada par controlará luego si habilitar copiar y pegar texto.

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Otras opciones predeterminadas → Deshabilitar portapapeles
2. **Móvil** Configuración → Configuración de pantalla → Otras opciones predeterminadas → Deshabilitar portapapeles

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `disable-clipboard=Y` |

### lock-after-session-end

Esta opción establecerá la opción "bloquear después del fin de sesión" para cada par después de la primera conexión.

La opción "bloquear después del fin de sesión" en las configuraciones de cada par controlará luego si bloquear la máquina par después de que termine la sesión.

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Otras opciones predeterminadas → Bloquear después del fin de sesión
2. **Móvil** Configuración → Configuración de pantalla → Otras opciones predeterminadas → Bloquear después del fin de sesión

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `lock-after-session-end=Y` |

### privacy-mode

Esta opción establecerá la opción "modo privado" para cada par después de la primera conexión.

La opción "modo privado" en las configuraciones de cada par controlará luego si usar modo privado después de conectar.

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Otras opciones predeterminadas → Modo privado
2. **Móvil** Configuración → Configuración de pantalla → Otras opciones predeterminadas → Modo privado

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `privacy-mode=Y` |

### i444

Esta opción establecerá la opción "i444" para cada par después de la primera conexión.

La opción "i444" en las configuraciones de cada par controlará luego si usar color verdadero.

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Otras opciones predeterminadas → Color verdadero (4:4:4)
2. **Móvil** Configuración → Configuración de pantalla → Otras opciones predeterminadas → Color verdadero (4:4:4)

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `i444=Y` |

### reverse-mouse-wheel

Esta opción establecerá la opción "invertir rueda del ratón" para cada par después de la primera conexión.

La opción "invertir rueda del ratón" en las configuraciones de cada par controlará luego si invertir la rueda del ratón.

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Otras opciones predeterminadas → Invertir rueda del ratón
2. **Móvil** Configuración → Configuración de pantalla → Otras opciones predeterminadas → Invertir rueda del ratón

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `reverse-mouse-wheel=Y` |

### swap-left-right-mouse

Esta opción establecerá la opción "intercambiar botón izquierdo-derecho del ratón" para cada par después de la primera conexión.

La opción "intercambiar botón izquierdo-derecho del ratón" en las configuraciones de cada par controlará luego si intercambiar el botón izquierdo-derecho del ratón.

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Otras opciones predeterminadas → Intercambiar botón izquierdo-derecho del ratón
2. **Móvil** Configuración → Configuración de pantalla → Otras opciones predeterminadas → Intercambiar botón izquierdo-derecho del ratón

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `swap-left-right-mouse=Y` |

### displays-as-individual-windows

Esta opción establecerá la opción "pantallas como ventanas individuales" para cada par después de la primera conexión.

La opción "pantallas como ventanas individuales" en las configuraciones de cada par controlará luego si mostrar pantallas como ventanas individuales.

**Vista previa**: [PR 5945](https://github.com/rustdesk/rustdesk/pull/5945)

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Otras opciones predeterminadas → Mostrar pantallas como ventanas individuales
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `displays-as-individual-windows=Y` |

### use-all-my-displays-for-the-remote-session

Esta opción establecerá la opción "use-all-my-displays-for-the-remote-session" para cada par después de la primera conexión.

La opción "use-all-my-displays-for-the-remote-session" en la configuración de cada par controlará si se usarán todas mis pantallas para la sesión remota.

**Ubicación**:

1. **Escritorio** Ajustes → Pantalla → Otras opciones predeterminadas → Usar todas mis pantallas para la sesión remota
2. **Móvil** Ajustes → Ajustes de pantalla → Otras opciones predeterminadas → Usar todas mis pantallas para la sesión remota

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `use-all-my-displays-for-the-remote-session=Y` |

### keyboard-mode

Define el modo de teclado predeterminado para los equipos remotos que aún no tienen un modo guardado.

**Escritorio y web** Ajustes → Pantalla → Modo de teclado

Disponible desde RustDesk 1.5.4

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | `map`, `translate`, `legacy` | `map` | `keyboard-mode=translate` |

### view-style

Esta opción establecerá la opción "view-style" para cada par después de la primera conexión.

La opción "view-style" en las configuraciones de cada par controlará luego el estilo de vista.

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Estilo de vista predeterminado
2. **Móvil** Configuración → Configuración de pantalla → Estilo de vista predeterminado

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | original, adaptive | original | `view-style=original` |

### scroll-style

Esta opción establecerá la opción "estilo de scroll" para cada par después de la primera conexión.

La opción "estilo de scroll" en las configuraciones de cada par controlará luego el estilo de scroll.

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Estilo de scroll predeterminado
2. **Móvil**

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | scrollauto, scrollbar, scrolledge | scrollauto | `scroll-style=scrollauto` |

**Nota**: La opción `scrolledge` está disponible a partir de RustDesk 1.4.4.

### edge-scroll-edge-thickness

Esta opción controla el grosor del borde cuando `scroll-style` está configurado en `scrolledge`. El grosor del borde determina el tamaño del área desplazable en los bordes de la pantalla.

Esta opción solo es efectiva cuando `scroll-style=scrolledge`.

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Grosor del borde de scroll

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | 20-150 | 100 | `edge-scroll-edge-thickness=100` |

**Nota**: Esta opción está disponible a partir de RustDesk 1.4.4.

### image-quality

Esta opción establecerá la opción "calidad de imagen" para cada par después de la primera conexión.

La opción "calidad de imagen" en las configuraciones de cada par controlará luego la calidad de imagen.

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Calidad de imagen predeterminada
2. **Móvil** Configuración → Configuración de pantalla → Calidad de imagen predeterminada

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | best, balanced, low, custom | balanced | `image-quality=balanced` |

### custom-image-quality

Esta opción establecerá la opción "calidad de imagen personalizada" para cada par después de la primera conexión.

La opción "calidad de imagen personalizada" en las configuraciones de cada par controlará luego la calidad de imagen si "calidad de imagen" está establecida en personalizada.

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Calidad de imagen predeterminada → Personalizada
2. **Móvil** Configuración → Configuración de pantalla → Calidad de imagen predeterminada → Personalizada

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | [10.0, 2000.0] | 50.0 | `custom-image-quality=50` |

### custom-fps

Esta opción establecerá la opción "fps personalizado" para cada par después de la primera conexión.

La opción "fps personalizado" en las configuraciones de cada par controlará luego los fps si "calidad de imagen" está establecida en personalizada.

**Ubicación**:

1. **Escritorio** Configuración → Pantalla → Calidad de imagen predeterminada → Personalizada
2. **Móvil** Configuración → Configuración de pantalla → Calidad de imagen predeterminada → Personalizada

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | [5, 120] | 30 | `custom-fps=30` |

### codec-preference

Esta opción establecerá la opción "codec-preference" para cada par después de la primera conexión.

La opción "codec-preference" en la configuración de cada par controlará el códec para la imagen.

**Precaución**: Las opciones que no sean "vp8" y "vp9" pueden no funcionar. Esto depende de lo que admita su máquina.

### terminal-persistent

Esta opción establecerá la opción "terminal-persistent" para cada par después de la primera conexión.

La opción "terminal-persistent" en la configuración de cada par controlará si se mantienen las sesiones de terminal al desconectar.

**Ubicación**:

1. **Escritorio** Ajustes → Pantalla → Otras opciones predeterminadas → Mantener sesiones de terminal al desconectar
2. **Móvil** Ajustes → Ajustes de pantalla → Otras opciones predeterminadas → Mantener sesiones de terminal al desconectar

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `terminal-persistent=Y` |

### trackpad-speed

Esta opción establecerá la opción "trackpad-speed" para cada par después de la primera conexión.

La opción "trackpad-speed" en la configuración de cada par controlará los fps si "trackpad-speed" se establece en personalizado.

**Ubicación**:

1. **Escritorio** Ajustes → Pantalla → Velocidad predeterminada del trackpad
2. **Móvil** Ajustes → Ajustes de pantalla → Velocidad predeterminada del trackpad

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | [10, 1000] | 100 | `trackpad-speed=100` |

## Otros

### preset-address-book-name & preset-address-book-tag & preset-address-book-alias & preset-address-book-note

Nombre de libreta de direcciones, etiqueta de dispositivo, alias de dispositivo, nota de dispositivo preestablecidos, https://github.com/rustdesk/rustdesk-server-pro/issues/257.
Puedes establecer preset-address-book-name solamente si no quieres establecer etiqueta.
Por favor usa un nombre y etiqueta de libreta de direcciones válidos en tu página de libreta de direcciones de consola web.

| Opción | Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: | :------: |
| preset-address-book-name | N | | | `preset-address-book-name=<nombre de libreta de direcciones>` |
| preset-address-book-tag | N | | | `preset-address-book-tag=<nombre de etiqueta de libreta de direcciones>` |
| preset-address-book-alias | N | | | `preset-address-book-alias=<alias de dispositivo>` |
| preset-address-book-note | N | | | `preset-address-book-note=<nota de dispositivo>` |

preset-address-book-alias, preset-address-book-note están disponibles en cliente RustDesk >=1.4.3, pro >= 1.6.6.

### disable-group-panel

Deshabilita panel de grupo (junto al panel de libreta de direcciones, se llama "Dispositivos accesibles" desde 1.3.8) en cliente RustDesk, https://github.com/rustdesk/rustdesk-server-pro/issues/250.

| Opción | Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: | :------: |
| disable-group-panel | N | Y, N | N | `disable-group-panel=Y` |

### pre-elevate-service

Elevación automática al ejecutar para Windows portable, https://github.com/rustdesk/rustdesk-server-pro/issues/252.

| Opción | Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: | :------: |
| pre-elevate-service | N | Y, N | N | `pre-elevate-service=Y` |

### disable-floating-window

Cuando el servicio Android inicia, mostrará una ventana flotante, lo cual ayuda a prevenir que el sistema mate el servicio RustDesk.

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `disable-floating-window=Y` |

### floating-window-size

Cuando el servicio Android inicia, mostrará una ventana flotante, lo cual ayuda a prevenir que el sistema mate el servicio RustDesk. Cuando el tamaño es menor a 120, la ventana flotante será difícil de hacer clic. Un tamaño muy pequeño puede no ser capaz de mantener el servicio en segundo plano en algunos dispositivos.

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| [32, 320] | 120 | `floating-window-size=120` |

### floating-window-untouchable

Por defecto, hacer clic en la ventana flotante hará aparecer un menú. Después de establecerla como 'intocable', hacer clic o deslizar pasará a través de la ventana flotante y se transmitirá a la ventana subyacente. Después de ser establecida como 'intocable', la posición de la ventana flotante no puede cambiarse, y el sistema puede establecer automáticamente la ventana flotante como semi-transparente. Sin embargo, esta característica puede no funcionar en un pequeño número de aplicaciones, como la app GitHub.

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `floating-window-untouchable=Y` |

### floating-window-transparency

Las ventanas flotantes Android tienen transparencia ajustable. Si quieres habilitar pero ocultar la ventana flotante, puedes establecer la transparencia en 0, la ventana flotante se establecerá automáticamente como 'intocable' para pasar eventos de clic.

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| [0, 10] | 10 | `floating-window-transparency=5` |

### floating-window-svg

Si no se establece un icono para la ventana flotante Android, mostrará por defecto el icono RustDesk.
Al establecer, por favor escribe el contenido de texto SVG en una línea, y presta atención a las [limitaciones de soporte SVG](https://bigbadaboom.github.io/androidsvg/index.html).

| Predeterminado | Ejemplo |
| :------: | :------: |
| Icono RustDesk | `floating-window-svg=<?xml version="1.0" standalone="no"?><!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd"><svg t="1717559129252" class="icon" viewBox="0 0 1024 1024" version="1.1" xmlns="http://www.w3.org/2000/svg" p-id="4248" xmlns:xlink="http://www.w3.org/1999/xlink" width="32" height="32"><path d="M950.857143 512c0 242.285714-196.571429 438.857143-438.857143 438.857143S73.142857 754.285714 73.142857 512 269.714286 73.142857 512 73.142857s438.857143 196.571429 438.857143 438.857143z" fill="#1296db" p-id="4249"></path></svg>` |

### keep-screen-on

Esto es para el lado controlado Android. Nota que mantener la pantalla encendida depende de la ventana flotante.

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| never, during-controlled, service-on | during-controlled | `keep-screen-on=never` |

### keep-awake-during-incoming-sessions

Mantiene la pantalla activa durante las sesiones entrantes de escritorio remoto. Esto ayuda a evitar que el dispositivo entre en suspensión mientras la aplicación se usa activamente para conexiones remotas.

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | Y | `keep-awake-during-incoming-sessions=N` |

### keep-awake-during-outgoing-sessions

Mantiene la pantalla activa durante las sesiones salientes de escritorio remoto. Esto ayuda a evitar que el dispositivo entre en suspensión mientras la aplicación se usa activamente para conexiones remotas.

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | Y | `keep-awake-during-outgoing-sessions=N` |

### enable-directx-capture

Esto es para el lado controlado Windows. Si no encuentras ningún problema, se recomienda usar la configuración predeterminada, que prioriza usar DirectX para capturas de pantalla en lugar de usar GDI directamente.

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | Y | `enable-directx-capture=N` |

### enable-android-software-encoding-half-scale

Esto es para el lado controlado Android. Por defecto, cuando la resolución es mayor a 1200, la codificación por hardware usa la resolución original, mientras que la codificación por software usa la mitad de la resolución, ya que la codificación por software es más lenta. Esta opción se usa para establecer si la codificación por software debe escalarse a la mitad de la resolución.

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | Y | `enable-android-software-encoding-half-scale=N` |

### allow-remote-cm-modification

Controla si permitir al lado de control hacer clic en la ventana de aceptación (ventana de gestión de conexión) para aceptar conexiones, cambiar permisos, etc.

https://github.com/rustdesk/rustdesk/issues/7425

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `allow-remote-cm-modification=Y` |

### enable-perm-change-in-accept-window

Controla si los usuarios pueden cambiar permisos en la ventana de aceptación (ventana de gestión de conexión) antes de aceptar una sesión entrante.

En escritorio, esto afecta a todos los permisos en la ventana de aceptación (ventana de gestión de conexión). En Android, afecta a los siguientes permisos: Transferir archivo, Captura de audio y Habilitar portapapeles. Captura de pantalla y Control de entrada no se ven afectados.

**Vista previa**: https://github.com/rustdesk/rustdesk/pull/14875

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | Y | `enable-perm-change-in-accept-window=Y` |

### remove-preset-password-warning

Controla si remover la advertencia de seguridad en GUI cuando hay contraseña preestablecida en cliente personalizado.

https://github.com/rustdesk/rustdesk-server-pro/discussions/286

https://github.com/rustdesk/rustdesk/discussions/7956

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | Y | `remove-preset-password-warning=Y` |

### hide-general-settings

Controla si se oculta la pestaña `General` de la página de configuración. A diferencia de las otras opciones `hide-*-settings`, esta también funciona cuando `Deshabilitar configuraciones` está activado, porque `Deshabilitar configuraciones` no oculta la pestaña `General`.

https://github.com/rustdesk/rustdesk-server-pro/issues/1001

Disponible desde RustDesk 1.5.0

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `hide-general-settings=Y` |

### hide-security-settings / hide-network-settings / hide-server-settings / hide-proxy-settings / hide-websocket-settings / hide-remote-printer-settings

Controla si ocultar algunas configuraciones. Por favor asegúrate de que `Deshabilitar configuraciones` esté desactivado, de lo contrario estas no funcionarán.

https://github.com/rustdesk/rustdesk-server-pro/issues/263

https://github.com/rustdesk/rustdesk-server-pro/issues/276

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `hide-security-settings=Y` |

### hide-account-password-login

Con `Y` se oculta el formulario de usuario y contraseña en el diálogo de inicio de sesión del cliente. Los usuarios pueden acceder a su cuenta con cualquiera de los proveedores de OpenID Connect (OIDC) configurados. Si no hay ninguno disponible, el diálogo muestra un aviso y no permite iniciar sesión.

Esta opción solo controla el diálogo de inicio de sesión de los clientes personalizados que usan Flutter. La configuración del servidor determina si se permite el acceso con contraseña o si es obligatorio usar OIDC. [PR #17092](https://github.com/rustdesk/rustdesk/pull/17092)

Disponible desde RustDesk 1.5.4

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `hide-account-password-login=Y` |

### Visibilidad del menú de conexiones salientes

En el cliente de control, establezca una opción en `Y` para ocultar la acción correspondiente en el menú de la tarjeta del equipo, el menú junto al ID remoto, los submenús de solicitud de aprobación y la barra de herramientas de la sesión. El valor predeterminado `N` conserva los ajustes habituales de los menús y la barra.

| Opción | Entradas ocultas con `Y` |
| --- | --- |
| `hide-view-camera-menu` | Ver cámara |
| `hide-terminal-menu` | Terminal y Terminal (Ejecutar como administrador) |
| `hide-tcp-tunneling-menu` | Túnel TCP y RDP |

Puede seguir iniciando conexiones desde la línea de comandos o con enlaces `rustdesk://`. Se mantienen los permisos del equipo remoto. [PR #17442](https://github.com/rustdesk/rustdesk/pull/17442)

### Visibilidad de la barra de herramientas de la sesión

Establezca una opción en `Y` en el cliente que controla la sesión para ocultar la entrada correspondiente en la barra de herramientas. El valor predeterminado es `N`. Por ejemplo, si solo establece `hide-toolbar-terminal=Y`, Terminal se oculta en la barra y sigue disponible en la pantalla de inicio y en la tarjeta del equipo cuando sea compatible.

Disponible desde RustDesk 1.5.4

| Opción | Entrada que se oculta con `Y` |
| --- | --- |
| `hide-toolbar-os-password` | Contraseña del sistema operativo. Los clientes nativos también omiten la introducción automática de la contraseña del sistema operativo guardada. |
| `hide-toolbar-send-clipboard-keystrokes` | Enviar pulsaciones de teclas (escribe el texto del portapapeles local en el dispositivo remoto). |
| `hide-toolbar-view-camera` | Ver cámara |
| `hide-toolbar-terminal` | Terminal |
| `hide-toolbar-tcp-tunneling` | Túnel TCP |
| `hide-toolbar-switch-sides` | Intercambiar lados |
| `hide-toolbar-screenshot` | Tomar captura de pantalla |
| `hide-toolbar-voice-call` | Llamada de voz. El chat de texto sigue disponible. |
| `hide-toolbar-display-settings` | Configuración de pantalla, incluidos los controles de teclado de ese menú en dispositivos móviles. |
| `hide-toolbar-keyboard-settings` | Ajustes de teclado |

Al ocultar una acción, su atajo de teclado tampoco permite iniciarla durante la sesión. Si se oculta el menú de pantalla o el de teclado, se desactivan los atajos del grupo correspondiente.

### hide-username-on-card

Controla si mostrar nombre de usuario en la lista de dispositivos. Porque a veces, el nombre de usuario es demasiado largo, ocultará la otra información.

https://github.com/rustdesk/rustdesk-server-pro/issues/284#issuecomment-2216521407

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `hide-username-on-card=Y` |

### hide-help-cards

Controla si mostrar advertencias UAC / permisos en GUI.

https://github.com/rustdesk/rustdesk/issues/8687

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `hide-help-cards=Y` |

### display-name

Cambia tu nombre de pantalla que se mostrará en el popup cuando te conectes a dispositivo remoto. Por defecto muestra primero el nombre del usuario logueado, de lo contrario muestra tu nombre de usuario del SO.

https://github.com/rustdesk/rustdesk-server-pro/issues/277

### disable-udp

Controla si usar solo TCP. No usará más UDP 21116, TCP 21116 se usará en su lugar.

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `disable-udp=Y` |

### preset-user-name / preset-strategy-name / preset-device-group-name / preset-device-username / preset-device-name / preset-note

Asigna usuario / estrategia / grupo de dispositivo / nombre de usuario de dispositivo / nombre de dispositivo(hostname) / nota a dispositivo. También puedes hacer esto vía [línea de comandos](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/console/#assign-device-usersgroupsstrategies-to-devices).

https://github.com/rustdesk/rustdesk-server-pro/discussions/304

grupo de dispositivo está disponible en cliente RustDesk >=1.3.8, pro >= 1.5.0

preset-device-username, preset-device-name, preset-note están disponibles en cliente RustDesk >=1.4.3, pro >= 1.6.6.

### default-connect-password

Usas la `contraseña de conexión predeterminada` para establecer conexiones a dispositivos remotos. Esta contraseña se configura en el lado de control y no debe confundirse con ninguna [contraseña preestablecida](https://github.com/rustdesk/rustdesk/wiki/FAQ#how-can-we-set-up-a-client-with-a-fixed-password-for-unattended-remote-access) encontrada en el cliente controlado (solo entrante).

ej. `default-connect-password=abcd1234`

### enable-trusted-devices

Permite a dispositivos de confianza omitir verificación 2FA.

https://github.com/rustdesk/rustdesk/discussions/8513#discussioncomment-10234494

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | Y | `enable-trusted-devices=N` |

### hide-tray

Deshabilita el icono de bandeja en la bandeja del sistema.

https://github.com/rustdesk/rustdesk-server-pro/issues/332

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `hide-tray=Y` |

### hide-stop-service

Oculta los controles para detener/cambiar el servicio mientras el servicio está en ejecución. Esto está pensado principalmente para clientes personalizados para evitar que los usuarios detengan el servicio desde la interfaz (configuración de escritorio, menú de bandeja, página del servidor de Android y menú de la ventana flotante de Android).

Cuando el servicio está detenido, la opción para iniciar/habilitar sigue visible.

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `hide-stop-service=Y` |

### one-way-clipboard-redirection

Deshabilita sincronización de portapapeles del lado controlado al lado de control, disponible en cliente RustDesk >=1.3.1 (lado controlado)

https://github.com/rustdesk/rustdesk/discussions/7837

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `one-way-clipboard-redirection=Y` |

### one-way-file-transfer

Deshabilita transferencia de archivos del lado controlado al lado de control, disponible en cliente RustDesk >=1.3.1 (lado controlado)

https://github.com/rustdesk/rustdesk/discussions/7837

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `one-way-file-transfer=Y` |

### sync-init-clipboard

Si sincronizar portapapeles inicial al establecer conexión (solo del lado de control al lado controlado), disponible en cliente RustDesk >=1.3.1 (lado de control)

https://github.com/rustdesk/rustdesk/discussions/9010

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `sync-init-clipboard=Y` |

### allow-logon-screen-password

Si permitir entrada de contraseña en pantalla de inicio de sesión cuando se usa [modo de aprobación solo clic](https://rustdesk.com/docs/en/self-host/client-configuration/advanced-settings/#approve-mode), disponible en cliente RustDesk >=1.3.1 (lado controlado)

Cuando está habilitado, también se permite la contraseña permanente cuando la sesión actual está en un estado de inicio de sesión o de pantalla bloqueada. Esto se aplica a los modos de aprobación Click, Password y Both. Disponible en cliente RustDesk >=1.4.7 (lado controlado)

https://github.com/rustdesk/rustdesk/discussions/9269

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `allow-logon-screen-password=Y` |

### allow-https-21114

Típicamente, HTTPS usa puerto 443. Cuando el puerto del servidor API está incorrectamente establecido en 21114, el cliente RustDesk removerá por defecto la configuración de puerto 21114. Establecer la opción en Y permite el uso de 21114 como puerto HTTPS. Disponible en cliente RustDesk >=1.3.9.

https://github.com/rustdesk/rustdesk-server-pro/discussions/570

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `allow-https-21114=Y` |

### allow-d3d-render

El renderizado D3D puede obtener FPS alto y reducir el uso de cpu, pero la pantalla de control remoto puede estar negra en algunos dispositivos. Disponible en cliente RustDesk >=1.3.9, solo windows.

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `allow-d3d-render=Y` |

### allow-hostname-as-id

[Usar hostname como id](https://github.com/rustdesk/rustdesk-server-pro/discussions/483), espacios en el hostname se reemplazan con '-'. Esto no está 100% garantizado y solo ocurre la primera vez que se ejecuta el cliente RustDesk (es decir, en un cliente recién instalado); si ocurre un conflicto, se asignará un ID aleatorio.

Disponible en cliente RustDesk versión 1.4.0 y posterior.

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `allow-hostname-as-id=Y` |

### allow-websocket

Usar protocolo WebSocket para conectar servidor y cliente. Solo disponible en cliente RustDesk >=1.4.0 y servidor Pro >= 1.5.7. Nota que WebSocket solo soporta conexión relay.

Para hacer funcionar WebSocket, necesitas configurar tu proxy reverso correctamente, https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/faq/#8-add-websocket-secure-wss-support-for-the-id-server-and-relay-server-to-enable-secure-communication-for-all-platforms

**Ubicación**:

**Escritorio** Configuración → Red → Usar Websocket
**Móvil** Configuración → Usar Websocket

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `allow-websocket=Y` |

### allow-numeric-one-time-password

Esta opción habilita o deshabilita el uso de contraseñas de un solo uso solo numéricas.
Solo disponible en cliente RustDesk >=1.4.1 y servidor Pro >= 1.5.9.

**Discusión**: https://github.com/rustdesk/rustdesk-server-pro/discussions/685

**Vista previa**: https://github.com/rustdesk/rustdesk/pull/11846

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `allow-numeric-one-time-password=Y` |

### register-device

No registrar el dispositivo, no lo verás en la página de dispositivos en consola web.

**Solo disponible en servidor Pro >= 1.6.0 y requiere [licencia custom2](https://rustdesk.com/pricing#custom2) y número de conexiones concurrentes >= 2.**

Si `register-device=N`, lo siguiente no funcionará para este dispositivo.
- Iniciar sesión
- Comando `--assign`
- `preset-address-book-name`, `preset-address-book-tag`, `preset-address-book-alias`, `preset-address-book-note` `preset-user-name`, `preset-strategy-name`, `preset-device-group-name`, `preset-device-username`, `preset-device-name`, `preset-note`
- Registros de auditoría
- Estrategia

**Discusión**: https://github.com/rustdesk/rustdesk-server-pro/discussions/672 y https://github.com/rustdesk/rustdesk-server-pro/discussions/182

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | Y | `register-device=N` |

### main-window-always-on-top

Mantener siempre la ventana principal en la parte superior.

**Discusión**: https://github.com/rustdesk/rustdesk-server-pro/issues/761

Solo disponible en el cliente RustDesk 1.4.2.

| Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `main-window-always-on-top=N` |

### relay-server

https://github.com/rustdesk/rustdesk-server-pro/issues/776#issuecomment-3306524913

### disable-discovery-panel

Desactivar el panel "Descubierto" (junto al panel "Favoritos") en el cliente RustDesk.

| Opción | Instalación requerida | Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: | :------: | :------: |
| disable-discovery-panel | N | Y, N | N | `disable-discovery-panel=Y` |

### touch-mode

Controla si se debe usar el modo táctil o el modo ratón durante las sesiones de control remoto.

#### Diferencias de comportamiento según la versión

##### RustDesk (lado controlador) < 1.4.3

Tras la primera conexión, esta opción establece la configuración "touch-mode" para cada peer. A partir de entonces, las configuraciones individuales de cada peer determinan si se usa el modo táctil o el modo ratón.

**Ubicación**:

1. **Escritorio**
2. **Móvil** Configuración → Pantalla → Otras opciones predeterminadas → Modo táctil

##### RustDesk (lado controlador) >= 1.4.3

Esta opción controla de forma uniforme si todos los dispositivos peer usan el modo táctil o el modo ratón, sobrescribiendo las configuraciones individuales de cada dispositivo.

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `touch-mode=Y` |

### show-virtual-mouse

https://github.com/rustdesk/rustdesk/pull/12911

Controla la visualización del ratón virtual cuando móvil → escritorio.

**Ubicación**:

1. **Escritorio**
2. **Móvil** Sesión remota → barra de navegación inferior → ayuda de gestos

Disponible desde RustDesk 1.4.3

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `show-virtual-mouse=Y` |

**Nota**: Esta opción debe configurarse en **Default settings** en lugar de en **Override settings**.

### show-virtual-joystick

https://github.com/rustdesk/rustdesk/pull/12911

Controla la visualización del joystick virtual cuando móvil → escritorio.

Esta opción requiere que **show-virtual-mouse** esté habilitado.

**Ubicación**:

1. **Escritorio**
2. **Móvil** Sesión remota → barra de navegación inferior → ayuda de gestos

Disponible desde RustDesk 1.4.3

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `show-virtual-joystick=Y` |

**Nota**: Esta opción debe configurarse en **Default settings** en lugar de en **Override settings**.

### allow-insecure-tls-fallback

Por defecto, RustDesk verifica el certificado del servidor para protocolos que usan TLS.

Con esta opción habilitada, RustDesk recurrirá a omitir el paso de verificación y continuar en caso de fallo de verificación.

**Ubicación**:

**Escritorio** Configuración → Red → Permitir respaldo TLS inseguro
**Móvil** Configuración → Permitir respaldo TLS inseguro

Disponible desde RustDesk 1.4.4

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `allow-insecure-tls-fallback=Y` |

### allow-ask-for-note

Solicita al lado controlador que introduzca una nota al finalizar la conexión.

Si habilita esta opción desde la interfaz del cliente y aún no ha iniciado sesión, RustDesk le pedirá primero que inicie sesión.

**Ubicación**:

1. **Escritorio** Configuración → Otros → Solicitar una nota al final de la conexión
2. **Móvil** Configuración → Solicitar una nota al final de la conexión

Disponible desde RustDesk 1.4.4.

**Discusión**: https://github.com/rustdesk/rustdesk/discussions/14606

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `allow-ask-for-note=Y` |

### disable-change-permanent-password

Deshabilita la capacidad de cambiar la contraseña permanente. Cuando está habilitado, los usuarios no pueden establecer ni modificar la contraseña permanente a través de la interfaz de usuario o la línea de comandos.

Disponible desde RustDesk 1.4.5

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `disable-change-permanent-password=Y` |

### disable-change-id

Deshabilita la capacidad de cambiar el ID del dispositivo. Cuando está habilitado, los usuarios no pueden cambiar el ID a través de la interfaz de usuario o la línea de comandos.

Disponible desde RustDesk 1.4.5

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `disable-change-id=Y` |

### disable-unlock-pin

Deshabilita el uso del PIN para desbloquear la configuración. Cuando está habilitado, los usuarios deben usar privilegios de administrador del sistema para desbloquear la configuración, incluso si se ha establecido un PIN.

Disponible desde RustDesk 1.4.5

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `disable-unlock-pin=Y` |

### allow-command-line-settings-when-settings-disabled

Permite la configuración a través de ajustes de línea de comandos cuando `Deshabilitar configuración` está habilitado en el cliente personalizado. Cuando se establece en Y, solo se deshabilitan los ajustes de la interfaz de usuario, pero los ajustes de línea de comandos aún se pueden usar para configurar el cliente.

Disponible desde RustDesk 1.4.7

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Y, N | N | `allow-command-line-settings-when-settings-disabled=Y` |

### quit-button-text

Personaliza el texto del botón Salir en la ventana principal de los clientes de escritorio que solo permiten conexiones entrantes.

Si la opción no está configurada, está vacía o contiene solo espacios en blanco, se utiliza la etiqueta localizada existente del botón Salir. El texto personalizado se muestra sin traducción.

| Valores | Predeterminado | Ejemplo |
| :------: | :------: | :------: |
| Texto | Vacío (etiqueta localizada del botón Salir) | `quit-button-text=Cerrar` |
