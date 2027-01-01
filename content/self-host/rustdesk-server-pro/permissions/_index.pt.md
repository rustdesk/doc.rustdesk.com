---
title: Controle de acesso
weight: 16
description: "Configure quando o RustDesk Server Pro exige login e quem pode acessar dispositivos atribuídos ou não atribuídos por meio de regras de usuários e grupos."
keywords: ["controle de acesso do RustDesk", "permissões de dispositivos", "acesso por grupos de usuários", "permissões do RustDesk Server Pro", "atribuição de dispositivos"]
---

O controle de acesso determina quem pode se conectar a um dispositivo pelo RustDesk Server Pro. O servidor verifica a **conta conectada no cliente controlador** e as **atribuições do dispositivo remoto**. Atribuir o dispositivo controlador a um usuário no console web não inicia a sessão desse usuário no cliente. Para configurar ações durante a sessão, como a transferência de arquivos, consulte [Função de Controle](/docs/pt/self-host/rustdesk-server-pro/control-role/).

## Acesso por atribuição de dispositivo

Um dispositivo habilitado pode estar **atribuído** ou **não atribuído**. Para acessar um dispositivo atribuído, o operador precisa fazer login no cliente controlador. Se o dispositivo estiver atribuído tanto a um usuário quanto a um grupo de dispositivos, basta que uma das atribuições conceda acesso.

![O acesso a um dispositivo atribuído pode vir do usuário atribuído, de uma regra dentro do grupo ou entre grupos de usuários, ou da permissão que o grupo de dispositivos concede ao operador ou ao grupo dele. Para dispositivos não atribuídos, valem as configurações de login.](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-access-branches-pt.svg)

## Exigir login antes do acesso

1. Entre no console web como administrador e abra **Configurações → Outros**.
2. Ative **O controlador precisa fazer login antes de acessar** e clique em **Enviar**.
3. No dispositivo **de onde você inicia a conexão**, entre na sua conta RustDesk pelo cliente. Se a sessão expirar, faça login novamente antes de iniciar outra conexão.

![Login obrigatório no cliente controlador e, logo abaixo, a opção separada de acesso exclusivo para administradores](/docs/en/self-host/rustdesk-server-pro/permissions/images/require-login.png)

O acesso a um dispositivo atribuído a um usuário ou grupo de dispositivos já exige login. A opção estende essa exigência aos **dispositivos não atribuídos**, que não têm usuário nem grupo de dispositivos. Licenças com limite de conexões simultâneas sempre exigem login e mantêm a opção ativada e bloqueada para edição.

Escolha as configurações de acordo com quem precisa acessar os dispositivos não atribuídos.

| Quem pode se conectar | Configurações |
| --- | --- |
| Qualquer pessoa, mesmo sem login | Deixe as duas opções desativadas. Essa escolha está disponível em licenças sem limite de conexões simultâneas. |
| Qualquer usuário autenticado | Ative **O controlador precisa fazer login antes de acessar** e deixe **Apenas administrador pode acessar dispositivos não atribuídos** desativada. |
| Somente administradores autenticados | Ative **Apenas administrador pode acessar dispositivos não atribuídos**. Essa restrição vale independentemente da opção de login. |

## Permissões de acesso a dispositivos

Em **Dispositivos**, clique em **Editar** ao lado do dispositivo remoto. Selecione um **Usuário**, um **Grupo** (grupo de dispositivos) ou ambos e clique em **OK**. No exemplo, *Office-PC-01* está atribuído ao usuário *morgan* e ao grupo de dispositivos *Office PCs*.

![Formulário de atribuição com morgan como usuário e Office PCs como grupo](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-assignment.png)

Um dispositivo pode ter um usuário e um grupo de dispositivos atribuídos. Para fazer a atribuição por script, use o comando `--assign` do cliente com `--user_name` ou `--device_group_name`. Consulte [Atribuição via Token pelo Linha de Comando](/docs/pt/self-host/rustdesk-server-pro/console/#atribuição-via-token-pelo-linha-de-comando).

| Atribuição do dispositivo remoto | Quem pode se conectar |
| --- | --- |
| Somente usuário | O usuário atribuído e as pessoas autorizadas pelas regras do grupo desse usuário. |
| Somente grupo de dispositivos | Os usuários listados nas regras de acesso do grupo de dispositivos e os membros dos grupos de usuários listados nessas regras. |
| Usuário e grupo de dispositivos | Qualquer pessoa autorizada por pelo menos uma das atribuições. |
| Nenhuma | Aplicam-se as duas configurações acima para dispositivos não atribuídos. |

Um dispositivo desativado rejeita conexões. Um usuário desativado não pode iniciar uma conexão, e os dispositivos atribuídos a ele também rejeitam conexões, mesmo que uma regra de grupo permita o acesso.

Essas regras se aplicam ao iniciar uma conexão. Durante uma sessão, **Configurações → Outros → Permitir que a troca de lados ignore o controle de acesso** permite inverter os papéis mesmo quando as regras de login ou de acesso bloqueariam a conexão no sentido inverso. A opção vem desativada por padrão. Um dispositivo desativado continua rejeitando a conexão.

### Manter o usuário atribuído ao entrar e sair da conta

Requer RustDesk Server Pro 1.8.9 ou posterior.

Por padrão, quando um usuário entra na conta no cliente RustDesk ou a sessão é renovada, o servidor atribui o dispositivo a esse usuário. O servidor remove a atribuição quando o usuário sai da conta.

Para manter o usuário atribuído, abra **Configurações → Outros** como administrador, ative **Desativar a atribuição automática de dispositivos aos usuários ao entrar e a remoção da atribuição ao sair** e clique em **Enviar**.

Com essa opção ativada, *Office-PC-01* continua atribuído a *morgan* mesmo que outro usuário entre e saia da conta. Se o dispositivo não tinha usuário atribuído, o campo permanece vazio. Os administradores ainda podem atribuir usuários manualmente ou por meio de `preset-user-name` em um cliente personalizado.

## Acesso entre grupos de usuários

Abra **Grupos → Grupos de usuários** e clique em **Editar** ao lado do grupo. As três opções se aplicam aos dispositivos atribuídos a usuários.

- **Permitir conexões dentro do grupo** permite que os membros se conectem a dispositivos atribuídos a outros membros do mesmo grupo. A opção vem ativada por padrão. Se você a desativar, os usuários continuam com acesso aos próprios dispositivos.
- **Permitir conexões com outros grupos** define os grupos cujos dispositivos os membros deste grupo podem acessar.
- **Permitir conexões de outros grupos** define quais outros grupos podem acessar os dispositivos atribuídos aos usuários deste grupo.

Para permitir que *Support* acesse os dispositivos dos usuários de *Finance*, edite *Support*, adicione *Finance* em **Permitir conexões com outros grupos** e salve com **OK**. Também é possível definir a mesma regra editando *Finance* e adicionando *Support* em **Permitir conexões de outros grupos**. Basta cadastrá-la uma vez. Para permitir o acesso no sentido inverso, adicione outra regra.

![O grupo Support permite conexões de saída para Finance, sem grupos selecionados para conexões de entrada.](/docs/en/self-host/rustdesk-server-pro/permissions/images/user-group-access.png)

## Acesso a grupos de dispositivos

Use um grupo de dispositivos para conceder acesso a vários equipamentos de uma só vez. Neste exemplo, todos os membros do grupo *Support* e dois usuários individuais, *alex* e *sam*, precisam acessar todos os dispositivos de *Office PCs*.

1. Abra **Grupos → Grupos de dispositivos** e clique em **Editar** ao lado de *Office PCs*.
2. Em **Permitir conexões de grupos de usuários**, selecione *Support*. Em **Permitir conexões de usuários**, selecione *alex* e *sam* e clique em **OK**.
3. Em **Dispositivos**, confirme que o campo **Grupo** dos dispositivos de destino contém *Office PCs*.

![O grupo de dispositivos Office PCs concede acesso ao grupo de usuários Support e aos usuários alex e sam.](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-group-access.png)

Quando você adiciona um dispositivo a *Office PCs*, ele passa a ser atribuído mesmo que o campo **Usuário** esteja vazio. Se também houver um usuário atribuído, remover *Support* das regras do grupo de dispositivos mantém as permissões concedidas pelo grupo desse usuário.

{{% notice note %}}
Os grupos de dispositivos exigem o cliente RustDesk 1.3.8 ou posterior e o RustDesk Server Pro 1.5.0 ou posterior.
{{% /notice %}}
