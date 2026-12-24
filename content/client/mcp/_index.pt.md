---
title: Servidor MCP
description: "Deixe um agente de IA como o Claude ou o Codex controlar computadores remotos pelo RustDesk: ative o servidor MCP integrado, adicione-o ao seu cliente MCP e entenda a aprovação e a retomada."
keywords: ["rustdesk mcp", "rustdesk mcp server", "rustdesk ai agent", "rustdesk claude", "rustdesk codex", "model context protocol remote desktop", "ai remote desktop control"]
weight: 5
---

O RustDesk inclui um servidor [MCP](https://modelcontextprotocol.io). Com ele, um agente de IA como o Claude ou o Codex pode ver e operar um computador remoto pelo seu cliente RustDesk, depois que você aprovar cada conexão.

{{% notice note %}}
O servidor MCP faz parte do cliente de desktop para Windows, macOS e Linux a partir da versão `1.5.6`. Ele vem desativado por padrão. O computador remoto precisa apenas de um cliente RustDesk comum, sem configuração adicional.
{{% /notice %}}

## Configuração

### 1. Ativar o servidor

Abra Configurações → Geral e marque **Enable MCP server**. O cartão mostra a entrada para o seu cliente MCP, com um botão para copiar.

![](/docs/en/client/mcp/images/settings.png)

### 2. Adicionar o RustDesk ao seu cliente MCP

Use o comando mostrado no cartão, pois o caminho depende de onde o RustDesk está instalado.

**O Claude Desktop e a maioria dos outros clientes** usam a entrada JSON do cartão:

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

### 3. Iniciar o RustDesk primeiro

Mantenha o RustDesk em execução, com o servidor ativado, antes de iniciar o cliente MCP. Depois peça ao agente, por exemplo: *Conecte-se a 123456789 e verifique se o backup terminou.*

## Aprovar uma conexão

O RustDesk pergunta a você antes que um agente abra uma conexão. A caixa de diálogo mostra o ID ao qual ele quer se conectar e expira após 60 segundos.

![](/docs/en/client/mcp/images/request.png)

Se o computador remoto pedir uma senha ou um código de dois fatores, digite-o na janela do RustDesk. O agente nunca o vê.

Um agente também pode pedir o controle de uma sessão que você mesmo abriu. Isso também precisa da sua aprovação.

## Retomar o controle

Enquanto o agente está no controle, suas próprias entradas de teclado e mouse nessa sessão são retidas e uma faixa é exibida. Clique em **Take over** para parar o agente e usar a sessão você mesmo.

![](/docs/en/client/mcp/images/banner.png)

Fechar o cliente MCP não devolve o controle. Clique em Take over ou desative o servidor.

## O que o agente pode fazer

| Ferramenta | Finalidade |
| --- | --- |
| `connect`, `disconnect` | Abrir ou fechar uma sessão pelo ID do RustDesk |
| `list_sessions`, `get_session` | Ver as sessões que um agente abriu ou recebeu |
| `request_control`, `release_control` | Pedir o controle ou devolvê-lo |
| `screenshot` | Ver a tela remota (RustDesk remoto `1.4.0` ou posterior) |
| `mouse`, `scroll` | Mover, clicar, arrastar e rolar |
| `type_text`, `paste_text`, `press_key` | Inserir texto e pressionar teclas |
| `remote_action` | Enviar Ctrl+Alt+Del ou bloquear a tela |

Capturas de tela e entradas só funcionam enquanto o agente está no controle. Ele não vê suas outras sessões nem seus dispositivos recentes ou salvos.

## Segurança

- Nenhuma porta de rede é aberta. O cliente MCP inicia `rustdesk --mcp`, que se comunica com o RustDesk em execução por um canal local da sua conta de usuário.
- Qualquer programa que você executa pode iniciar `rustdesk --mcp`, portanto leia cada solicitação antes de aprová-la.
- O agente se conecta somente pelo ID do RustDesk, por meio de um servidor com chave, para que o computador remoto seja verificado e a conexão tenha criptografia de ponta a ponta. Conexões diretas por IP e servidores auto-hospedados sem chave são recusados.
- O que aparece na tela remota chega ao serviço de IA usado pelo seu cliente. Feche o que ele não deve ver.
- A sincronização da área de transferência entre os dois computadores continua enquanto o agente está no controle.
- Todos os clientes MCP que você executa se comunicam com o mesmo RustDesk, portanto compartilham as sessões dele e o controle que você concedeu.

## Solução de problemas

| Problema | O que fazer |
| --- | --- |
| "RustDesk is not running, or its MCP server is turned off" | Inicie o RustDesk, ative o servidor e reinicie o servidor no seu cliente MCP |
| A sessão aparece como `unverified` | Use o ID do RustDesk em vez de um endereço IP e defina a chave do seu servidor auto-hospedado |
| O agente recusa um computador com login automático no sistema operacional | Conecte-se você mesmo e deixe o agente pedir o controle |
| O agente não consegue digitar nem clicar | Desative o **Modo de visualização** e permita teclado e mouse no computador remoto |
| O texto não aparece no aplicativo remoto | Peça ao agente para usar `type_text` em vez de `paste_text`, ou o contrário |
| No Windows, um cliente MCP executado como administrador não consegue acessar o RustDesk | Execute o cliente MCP sem direitos de administrador |
| O agente não consegue capturar outro monitor | Selecione esse monitor na janela da sessão |

O executável portátil do Windows, o AppImage e o Flatpak não podem ser usados como comando. Instale o RustDesk com o instalador `.exe` ou `.msi`, ou com o pacote nativo do Linux.
