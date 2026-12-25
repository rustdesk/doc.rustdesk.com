---
title: Control de acceso
weight: 16
description: "Configura cuándo se debe iniciar sesión en RustDesk Server Pro y quién puede acceder a los dispositivos asignados y sin asignar mediante reglas de usuarios y grupos."
keywords: ["control de acceso de RustDesk", "permisos de dispositivos", "acceso por grupos de usuarios", "permisos de RustDesk Server Pro", "asignación de dispositivos"]
---

El control de acceso determina quién puede conectarse a un dispositivo a través de RustDesk Server Pro. El servidor comprueba la **cuenta con sesión iniciada en el cliente de control** y las **asignaciones del dispositivo remoto**. Asignar el dispositivo de control a un usuario en la consola web no inicia la sesión de ese usuario en el cliente. Para configurar acciones durante una sesión, como la transferencia de archivos, consulta [Rol de Control](/docs/es/self-host/rustdesk-server-pro/control-role/).

## Acceso según la asignación del dispositivo

Un dispositivo habilitado puede estar **asignado** o **sin asignar**. Para acceder a un dispositivo asignado, el operador debe iniciar sesión en el cliente de control. Si el dispositivo tiene asignados tanto un usuario como un grupo de dispositivos, basta con que una de las dos asignaciones conceda acceso.

![El acceso a un dispositivo asignado puede proceder del usuario asignado, de una regla dentro de un grupo o entre grupos, o de un permiso del grupo de dispositivos para el operador o su grupo. En los dispositivos sin asignar se aplican los ajustes de inicio de sesión.](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-access-branches-es.svg)

## Exigir el inicio de sesión antes del acceso

1. Inicia sesión en la consola web como administrador y abre **Configuración → Otros**.
2. Activa **El controlador debe iniciar sesión antes de acceder** y pulsa **Enviar**.
3. En el dispositivo **desde el que inicias la conexión**, accede a tu cuenta de RustDesk en el cliente. Si la sesión caduca, vuelve a iniciar sesión antes de establecer otra conexión.

![Inicio de sesión obligatorio en el cliente de control y, debajo, opción independiente que limita el acceso a administradores](/docs/en/self-host/rustdesk-server-pro/permissions/images/require-login.png)

El acceso a un dispositivo asignado a un usuario o a un grupo de dispositivos ya requiere iniciar sesión. Este ajuste extiende el requisito a los **dispositivos sin asignar**, que carecen de usuario y de grupo de dispositivos. Las licencias con un límite de conexiones simultáneas siempre exigen iniciar sesión y mantienen el interruptor bloqueado en la posición activada.

Elige los ajustes según quién deba acceder a los dispositivos sin asignar.

| Quién puede conectarse | Ajustes |
| --- | --- |
| Cualquier persona, incluso sin iniciar sesión | Deja desactivados ambos interruptores. Esta opción está disponible con licencias sin límite de conexiones simultáneas. |
| Cualquier usuario con sesión iniciada | Activa **El controlador debe iniciar sesión antes de acceder** y deja desactivada la opción **Solo el administrador puede acceder a dispositivos no asignados**. |
| Solo administradores con sesión iniciada | Activa **Solo el administrador puede acceder a dispositivos no asignados**. Esta restricción se aplica independientemente del ajuste de inicio de sesión. |

## Permisos de acceso a dispositivos

En **Dispositivos**, pulsa **Editar** junto al dispositivo remoto. Selecciona un **Usuario**, un **Grupo** (grupo de dispositivos) o ambos y pulsa **Aceptar**. En el ejemplo se asigna *Office-PC-01* al usuario *morgan* y al grupo de dispositivos *Office PCs*.

![Formulario de asignación con morgan como usuario y Office PCs como grupo](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-assignment.png)

Un dispositivo puede tener un usuario y un grupo de dispositivos asignados. Para automatizar la asignación, utiliza el comando `--assign` del cliente con `--user_name` o `--device_group_name`. Consulta [Asignar mediante Token desde la Línea de Comandos](/docs/es/self-host/rustdesk-server-pro/console/#asignar-mediante-token-desde-la-línea-de-comandos).

| Asignación del dispositivo remoto | Quién puede conectarse |
| --- | --- |
| Solo usuario | El usuario asignado y las personas autorizadas por las reglas de su grupo de usuarios. |
| Solo grupo de dispositivos | Los usuarios incluidos en las reglas de acceso del grupo de dispositivos y los miembros de los grupos de usuarios que figuran en ellas. |
| Usuario y grupo de dispositivos | Cualquier persona autorizada por al menos una de las dos asignaciones. |
| Ninguna | Se aplican los dos ajustes anteriores para dispositivos sin asignar. |

Un dispositivo deshabilitado rechaza las conexiones. Un usuario deshabilitado no puede iniciar una conexión y los dispositivos asignados a ese usuario también rechazan las conexiones, aunque una regla de grupo permita el acceso.

Estas reglas se aplican al iniciar una conexión. Durante una sesión, **Configuración → Otros → Permitir que el cambio de lados omita el control de acceso** permite intercambiar los papeles aunque las reglas de inicio de sesión o de acceso bloqueen la conexión en sentido inverso. La opción está desactivada por defecto. Un dispositivo deshabilitado sigue rechazando la conexión.

### Conservar el usuario asignado al iniciar y cerrar sesión

Requiere RustDesk Server Pro 1.8.9 o posterior.

De forma predeterminada, cuando un usuario inicia sesión en el cliente de RustDesk o renueva la sesión, el servidor le asigna el dispositivo. Al cerrar sesión, el servidor elimina esa asignación.

Para conservar el usuario asignado, abre **Configuración → Otros** como administrador, activa **Desactivar la asignación automática de dispositivos a usuarios al iniciar sesión y la desasignación al cerrarla** y pulsa **Enviar**.

Con esta opción activada, *Office-PC-01* sigue asignado a *morgan* aunque otro usuario inicie y cierre sesión. Si el dispositivo no tenía un usuario asignado, el campo permanece vacío. Los administradores pueden seguir asignando usuarios manualmente o mediante `preset-user-name` en un cliente personalizado.

## Acceso entre grupos de usuarios

Abre **Grupos → Grupos de usuarios** y pulsa **Editar** junto al grupo. Los tres ajustes se aplican a los dispositivos asignados a usuarios.

- **Permitir conexiones dentro del grupo** permite a los miembros conectarse a dispositivos asignados a otros miembros del mismo grupo. Está activado por defecto. Si lo desactivas, los usuarios conservan el acceso a sus propios dispositivos.
- **Permitir conexiones a otros grupos** indica a qué grupos pertenecen los usuarios cuyos dispositivos pueden utilizar los miembros de este grupo.
- **Permitir conexiones desde otros grupos** indica qué grupos pueden acceder a los dispositivos asignados a usuarios de este grupo.

Para que *Support* acceda a los dispositivos de los usuarios de *Finance*, edita *Support*, añade *Finance* en **Permitir conexiones a otros grupos** y guarda con **Aceptar**. Puedes establecer la misma regla editando *Finance* y añadiendo *Support* en **Permitir conexiones desde otros grupos**. Solo tienes que introducirla una vez. Para permitir el sentido inverso, añade otra regla.

![El grupo Support permite conexiones salientes a Finance sin seleccionar grupos para las conexiones entrantes.](/docs/en/self-host/rustdesk-server-pro/permissions/images/user-group-access.png)

## Acceso a grupos de dispositivos

Un grupo de dispositivos permite conceder acceso a varios equipos a la vez. En este ejemplo, todos los miembros de *Support* y dos usuarios individuales, *alex* y *sam*, necesitan acceder a todos los dispositivos de *Office PCs*.

1. Abre **Grupos → Grupos de dispositivos** y pulsa **Editar** junto a *Office PCs*.
2. Selecciona *Support* en **Permitir conexiones desde grupos de usuarios**. En **Permitir conexiones desde usuarios**, selecciona tanto *alex* como *sam* y pulsa **Aceptar**.
3. En **Dispositivos**, comprueba que el campo **Grupo** de los dispositivos de destino indique *Office PCs*.

![El grupo de dispositivos Office PCs concede acceso al grupo de usuarios Support y a los usuarios alex y sam.](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-group-access.png)

Al añadir un dispositivo a *Office PCs*, pasa a estar asignado aunque el campo **Usuario** esté vacío. Si también tiene un usuario asignado, quitar *Support* de las reglas del grupo de dispositivos conserva el acceso concedido a través del grupo de ese usuario.

{{% notice note %}}
Los grupos de dispositivos requieren el cliente RustDesk 1.3.8 o posterior y RustDesk Server Pro 1.5.0 o posterior.
{{% /notice %}}
