---
title: Servidor MCP
description: "Permite que un agente de IA como Claude o Codex controle equipos remotos con RustDesk: activa el servidor MCP integrado, añádelo a tu cliente MCP y conoce la aprobación y la toma de control."
keywords: ["rustdesk mcp", "rustdesk mcp server", "rustdesk ai agent", "rustdesk claude", "rustdesk codex", "model context protocol remote desktop", "ai remote desktop control"]
weight: 5
---

RustDesk incluye un servidor [MCP](https://modelcontextprotocol.io). Con él, un agente de IA como Claude o Codex puede ver y manejar un equipo remoto a través de tu cliente RustDesk, después de que apruebes cada conexión.

{{% notice note %}}
El servidor MCP forma parte del cliente de escritorio para Windows, macOS y Linux desde la versión `1.5.6`. Está desactivado de forma predeterminada. El equipo remoto solo necesita un cliente RustDesk normal, sin configuración adicional.
{{% /notice %}}

## Configuración

### 1. Activar el servidor

Abre Ajustes → General y marca **Enable MCP server**. La tarjeta muestra la entrada para tu cliente MCP, con un botón para copiarla.

![](/docs/en/client/mcp/images/settings.png)

### 2. Añadir RustDesk a tu cliente MCP

Usa el comando que aparece en la tarjeta, ya que la ruta depende de dónde esté instalado RustDesk.

**Claude Desktop y la mayoría de los demás clientes** usan la entrada JSON de la tarjeta:

```json
{
  "mcpServers": {
    "rustdesk": {
      "command": "/Applications/RustDesk.app/Contents/MacOS/RustDesk",
      "args": ["--mcp"]
    }
  }
}
```

**Claude Code:**

```sh
claude mcp add rustdesk -- /Applications/RustDesk.app/Contents/MacOS/RustDesk --mcp
```

**Codex:**

```sh
codex mcp add rustdesk -- /Applications/RustDesk.app/Contents/MacOS/RustDesk --mcp
```

### 3. Iniciar RustDesk primero

Ten RustDesk en ejecución, con el servidor activado, antes de iniciar el cliente MCP. Después pide algo al agente, por ejemplo: *Conéctate a 123456789 y comprueba si terminó la copia de seguridad.*

## Aprobar una conexión

RustDesk te pregunta antes de que un agente abra una conexión. El cuadro de diálogo indica el ID al que quiere conectarse y caduca a los 60 segundos.

![](/docs/en/client/mcp/images/request.png)

Si el equipo remoto pide una contraseña o un código de dos factores, escríbelo en la ventana de RustDesk. El agente nunca lo ve.

Un agente también puede pedir el control de una sesión que hayas abierto tú. Eso también requiere tu aprobación.

## Recuperar el control

Mientras el agente tiene el control, tus propias entradas de teclado y ratón en esa sesión se retienen y se muestra un aviso. Haz clic en **Take over** para detener al agente y usar la sesión tú mismo.

![](/docs/en/client/mcp/images/banner.png)

Cerrar el cliente MCP no devuelve el control. Haz clic en Take over o desactiva el servidor.

## Qué puede hacer el agente

| Herramienta | Uso |
| --- | --- |
| `connect`, `disconnect` | Abrir o cerrar una sesión por ID de RustDesk |
| `list_sessions`, `get_session` | Ver las sesiones que un agente abrió o que se le cedieron |
| `request_control`, `release_control` | Pedir el control o devolverlo |
| `screenshot` | Ver la pantalla remota (RustDesk remoto `1.4.0` o posterior) |
| `mouse`, `scroll` | Mover, hacer clic, arrastrar y desplazar |
| `type_text`, `paste_text`, `press_key` | Introducir texto y pulsar teclas |
| `remote_action` | Enviar Ctrl+Alt+Supr o bloquear la pantalla |

Las capturas y las entradas solo funcionan mientras el agente tiene el control. El agente no ve tus otras sesiones ni tus equipos recientes o guardados.

## Seguridad

- No se abre ningún puerto de red. El cliente MCP inicia `rustdesk --mcp`, que se comunica con tu RustDesk en ejecución por un canal local de tu cuenta de usuario.
- Cualquier programa que ejecutes puede iniciar `rustdesk --mcp`, así que lee cada solicitud antes de aprobarla.
- El agente solo se conecta por ID de RustDesk, a través de un servidor con clave, para que el equipo remoto quede verificado y la conexión esté cifrada de extremo a extremo. Se rechazan las conexiones directas por IP y los servidores propios sin clave.
- Lo que aparece en la pantalla remota llega al servicio de IA que usa tu cliente. Cierra lo que no deba ver.
- La sincronización del portapapeles entre los dos equipos continúa mientras el agente tiene el control.
- Todos los clientes MCP que ejecutas se comunican con el mismo RustDesk, por lo que comparten sus sesiones y el control que hayas cedido.

## Solución de problemas

| Problema | Qué hacer |
| --- | --- |
| "RustDesk is not running, or its MCP server is turned off" | Inicia RustDesk, activa el servidor y reinicia el servidor en tu cliente MCP |
| La sesión aparece como `unverified` | Usa el ID de RustDesk en lugar de una dirección IP y configura la clave de tu servidor propio |
| El agente rechaza un equipo con inicio de sesión automático en el sistema operativo | Conéctate tú y deja que el agente pida el control |
| El agente no puede escribir ni hacer clic | Desactiva **Modo Vista** y permite el teclado y el ratón en el equipo remoto |
| El texto no aparece en la aplicación remota | Pide al agente que use `type_text` en lugar de `paste_text`, o al revés |
| En Windows, un cliente MCP ejecutado como administrador no puede conectar con RustDesk | Ejecuta el cliente MCP sin derechos de administrador |
| El agente no puede capturar otro monitor | Selecciona ese monitor en la ventana de la sesión |

El ejecutable portátil de Windows, AppImage y Flatpak no se pueden usar como comando. Instala RustDesk con el instalador `.exe` o `.msi`, o con el paquete nativo de Linux.
