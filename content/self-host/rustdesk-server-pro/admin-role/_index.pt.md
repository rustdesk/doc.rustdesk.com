---
title: Função de Administrador
weight: 17
description: "Documentação do RustDesk sobre Função de Administrador. Consulte guias de instalação, configuração, implantação e solução de problemas."
keywords: ["rustdesk admin role", "rustdesk delegated admin", "rustdesk server pro permissions", "rustdesk role management", "rustdesk web console roles"]
---

<!-- GEO-LOCALIZED-INTRO:START -->

## Resposta rápida

Use uma função de administrador quando vários administradores precisarem do mesmo conjunto limitado de permissões no console web. Manter e atribuir uma única função é mais simples do que editar cada conta separadamente.

## Pontos principais

- Agrupe permissões administrativas repetidas em uma única função
- Conceda acesso total de administrador apenas onde isso for realmente necessário
- Valide o escopo da função com uma conta de teste que não seja owner

<!-- GEO-LOCALIZED-INTRO:END -->

A Função de Administrador permite que administradores deleguem permissões de gestão parcial a usuários não administradores. Você pode definir permissões para recursos globais (como estratégias, funções de controle e clientes personalizados) bem como para usuários e dispositivos em diferentes escopos.

Uma vez atribuída uma Função de Administrador a um usuário, ele verá as páginas e menus correspondentes no console web com base nas permissões concedidas.

## Administradores vs Funções de Administrador

- Apenas administradores podem editar Funções de Administrador e atribuí-las a usuários.
- Administradores não são restringidos por Funções de Administrador, embora possam ser atribuídas a eles.
- Usuários não admin não podem editar contas de administrador, mesmo com permissões globais de usuário.

## Tipos de Função

As Funções de Administrador vêm em três tipos, cada um com escopo e permissões diferentes.

| Tipo | Descrição |
|------|-------------|
| **Global** | Pode gerenciar todos os recursos de toda a equipe |
| **Individual** | Pode gerenciar apenas seus próprios dispositivos e logs de auditoria |
| **Escopo de Grupo** | Pode gerenciar usuários e dispositivos em grupos especificados |

### Sobre o Escopo de Grupo

| Permissões selecionadas | Aplicado a |
|-------|-------------|
| **Permissões de Usuário** | Aplicam-se a usuários nos grupos selecionados |
| **Permissões de Dispositivo** | Aplicam-se a dispositivos de: <ul><li>Grupos de dispositivos selecionados</li><li>Dispositivos atribuídos a usuários nos grupos selecionados</li><li>Dispositivos não atribuídos (se habilitado)</li></ul> |

Você pode selecionar apenas Permissões de Usuário ou apenas Permissões de Dispositivo em uma função de Escopo de Grupo para tornar as permissões e o escopo mais claros. Por exemplo, selecionar apenas Permissões de Usuário permite gerenciar usuários sem acesso a dispositivos, enquanto selecionar apenas Permissões de Dispositivo permite gerenciar dispositivos selecionando grupos de usuários, grupos de dispositivos ou dispositivos não atribuídos como escopo.

## Regras de Permissões

### Qualquer Permissão de Edição Inclui a Permissão de Visualização Correspondente

Qualquer permissão de edição inclui automaticamente a permissão de visualização correspondente.

### Permissão de Edição Não Inclui Atribuição

Permissões de edição para recursos permitem apenas editar os recursos, não atribuí-los.

### Permissão de Visualização Não Inclui Membros

Permissões de visualização permitem apenas ver os recursos, não os membros dentro deles.

{{% notice note %}}
A leitura de dispositivos para catálogos de endereços não é afetada por Funções de Administrador. A aba de dispositivos acessíveis no cliente é controlada apenas por **Configurações → Outros → Desabilitar recuperação de dispositivos acessíveis** no console, e também não é restrita por Funções de Administrador.
{{% /notice %}}

## Operações do Console

### Criando uma Função

1. Navegue até a página **Funções de Administrador** e clique em **Criar**
2. Digite um **Nome** para a função
3. Selecione um **Tipo** (para **Escopo de Grupo**, configure também o escopo)
4. Selecione as **Permissões** a conceder

![](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-create-name.png)
![](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-create-permission.png)

### Atribuição de Funções

Há duas formas de atribuir Funções de Administrador a usuários:

1. **Página Usuários** → Clique em **Editar** em um usuário → Selecione funções no campo **Funções de Administrador**
2. **Página Funções de Administrador** → Clique na **contagem de usuários** ou **Atribuir Usuários** → Adicionar ou remover usuários

![](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-assign-user-page.png)
![](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-assign-role-page.png)

{{% notice note %}}
- Um usuário pode ter múltiplas Funções de Administrador. As permissões de todas as funções são combinadas.
{{% /notice %}}

## Gerenciar vários departamentos em um único servidor

Em um ambiente multilocatário, vários departamentos compartilham uma instalação do RustDesk Server Pro e cada um gerencia seus próprios usuários e dispositivos de forma independente. Neste exemplo de uma universidade, a equipe central de TI mantém todos os privilégios de administrador e usa funções com escopo de grupo para limitar as permissões dos administradores de química e física aos grupos de usuários e dispositivos dos respectivos departamentos.

### Configurar o acesso de cada departamento

1. Em **Grupos → Grupos de usuários**, crie um grupo para cada departamento e adicione a ele os membros da equipe.

   ![Grupos de usuários da química, da física, dos prestadores de serviços e da TI central. As marcas de X em vermelho indicam que as conexões dentro de cada grupo estão desativadas.](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-user-groups.png)

2. Em **Grupos → Grupos de dispositivos**, reúna os dispositivos que precisam das mesmas regras de acesso. A química tem dois grupos, *Chemistry Teaching Lab* e *Chemistry NMR*. A física tem um, *Physics Optics Lab*.
3. Em **Dispositivos**, atribua cada equipamento de laboratório ao respectivo grupo. Deixe o campo **Usuário** em branco nesses equipamentos compartilhados para que o grupo determine quem pode se conectar.
4. Edite cada grupo de dispositivos e selecione o departamento autorizado em **Permitir conexões de grupos de usuários**. Para um prestador de serviços externo, adicione a conta do técnico em **Permitir conexões de usuários** apenas no grupo pelo qual ele é responsável. Neste exemplo, `nmr.service` tem acesso a *Chemistry NMR*, que contém apenas o console do espectrômetro de RMN.

![As regras permitem à equipe de química acessar os dois laboratórios de química, à equipe de física acessar o laboratório de óptica e à conta nmr.service acessar apenas Chemistry NMR.](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-device-access.png)

Essas listas de controle de acesso (ACLs) regem as conexões remotas. Para saber como outras formas de atribuir dispositivos afetam o acesso, consulte [Controle de acesso](/docs/pt/self-host/rustdesk-server-pro/permissions/#permissões-de-acesso-a-dispositivos).

### Delegar a administração do console

Em **Funções → Funções de administrador**, crie duas funções do tipo **Escopo de grupo** para cada departamento. Selecione os grupos e as permissões de que cada responsável precisa.

| Exemplo de função | Escopo | Permissões |
| --- | --- | --- |
| Chemistry Device Admin | Em **Grupos de dispositivos**, selecione apenas *Chemistry Teaching Lab* e *Chemistry NMR*. | Em **Dispositivos**, selecione **Visualizar**, **Ativar/Desativar** e **Editar Informações**. |
| Chemistry User Admin | Em **Grupos de usuários**, selecione apenas *Chemistry*. | Em **Usuários**, selecione **Visualizar**, **Ativar/Desativar** e **Editar Email**. |

Na física, limite a função de gestão de dispositivos a *Physics Optics Lab* e a de gestão de usuários a *Physics*.

![Quatro funções de administrador com escopo de grupo mostram os grupos de dispositivos ou usuários e as permissões de cada departamento.](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-admin-scopes.png)

Em cada função, use **Atribuir usuários** para concedê-la à pessoa responsável. No exemplo, Alex Chen gerencia os dispositivos da química e Robin Lee gerencia as contas dos usuários da química. A conta **University Central IT** mantém a designação de **Administrador** e pode gerenciar toda a instalação.

![A página Usuários mostra a conta de administrador da TI central, as quatro atribuições de funções departamentais e a conta de manutenção de RMN sem função de administrador.](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-role-assignments.png)

## Referência de Permissões

### Permissões Globais

| Permissão | Descrição |
|------------|-------------|
| Users-View | Ler informações de usuários. |
| Users-Create | Criar usuários. |
| Users-Invite | Convidar usuários. |
| Users-Delete | Excluir usuários. |
| Users-Enable/Disable | Ativar/desativar usuários. |
| Users-Edit Email | Alterar email de usuários. |
| Users-Edit Password | Alterar senha de usuários. |
| Users-Edit Note | Alterar notas de usuários. |
| Users-Manage 2FA | Gerenciar 2FA de usuários. |
| Users-Force Logout | Forçar logout de usuários. |
| Users-Update Group | Alterar grupo de usuários. |
| Users-Update Strategy | Alterar estratégia de usuários. |
| Users-Update Control Role | Alterar função de controle de usuários. |
| Devices-View | Ler informações de dispositivos. |
| Devices-Enable/Disable | Ativar/desativar dispositivos. |
| Devices-Delete | Excluir dispositivos. |
| Devices-Edit Info | Editar informações de dispositivos. |
| Devices-Assign to User | Atribuir dispositivos a usuários. |
| Devices-Update Group | Alterar grupo de dispositivos. |
| Devices-Update Strategy | Alterar estratégia de dispositivos. |
| User Groups-View | Ler grupos de usuários. |
| User Groups-Edit | Criar, editar e excluir grupos de usuários. |
| Device Groups-View | Ler grupos de dispositivos. |
| Device Groups-Edit | Criar, editar e excluir grupos de dispositivos. |
| Device Groups-Update Strategy | Alterar estratégia de grupos de dispositivos. |
| Audit Logs-View | Ler logs. |
| Audit Logs-Edit | Desconectar conexões ativas. |
| Strategies-View | Ler estratégias. |
| Strategies-Edit | Criar, editar e excluir estratégias. |
| Control Roles-View | Ler funções de controle. |
| Control Roles-Edit | Criar, editar e excluir funções de controle. |
| Custom Clients-View | Ler clientes personalizados. |
| Custom Clients-Edit | Criar, editar e excluir clientes personalizados. |

### Permissões Individuais

| Permissão | Descrição |
|------------|-------------|
| Devices-View | Ler próprios dispositivos. |
| Devices-Enable/Disable | Ativar/desativar próprios dispositivos. |
| Devices-Delete | Excluir próprios dispositivos. |
| Devices-Edit Info | Editar informações de próprios dispositivos. |
| Devices-Update Strategy | Alterar estratégia de próprios dispositivos. |
| Audit Logs-View | Ler próprios logs. |
| Audit Logs-Edit | Desconectar próprias conexões. |

### Permissões de Escopo de Grupo

| Permissão | Descrição |
|------------|-------------|
| Users-View | Ler usuários nos grupos selecionados. |
| Users-Create | Criar usuários nos grupos selecionados. |
| Users-Invite | Convidar usuários nos grupos selecionados. |
| Users-Delete | Excluir usuários nos grupos selecionados. |
| Users-Enable/Disable | Ativar/desativar usuários nos grupos selecionados. |
| Users-Edit Email | Alterar email de usuários nos grupos selecionados. |
| Users-Edit Password | Alterar senha de usuários nos grupos selecionados. |
| Users-Edit Note | Alterar notas de usuários nos grupos selecionados. |
| Users-Manage 2FA | Gerenciar 2FA de usuários nos grupos selecionados. |
| Users-Force Logout | Forçar logout de usuários nos grupos selecionados. |
| Users-Update Strategy | Alterar estratégia de usuários nos grupos selecionados. |
| Users-Update Control Role | Alterar função de controle de usuários nos grupos selecionados. |
| Devices-View | Ler dispositivos gerenciados pela função. |
| Devices-Enable/Disable | Ativar/desativar dispositivos gerenciados pela função. |
| Devices-Delete | Excluir dispositivos gerenciados pela função. |
| Devices-Edit Info | Editar informações de dispositivos gerenciados pela função. |
| Devices-Update Strategy | Alterar estratégia de dispositivos gerenciados pela função. |
