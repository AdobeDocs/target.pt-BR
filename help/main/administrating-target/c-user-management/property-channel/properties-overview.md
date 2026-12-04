---
keywords: adicionar usuário; projeto; grupo de usuários; propriedades; espaço de trabalho; gerenciar propriedade; propriedade; at_ property; funções; permissões
description: Saiba como adicionar usuários ao Adobe Target, criar espaços de trabalho, grupos de usuários e propriedades, atualizar a implementação e especificar funções e permissões.
title: Configuração de permissões empresariais
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=pt-BR#premium newtab=true" tooltip="Consulte o que está incluído no Target Premium."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 6494fc86-d2d3-4382-9d2e-63be435ba935
TQID: https://experienceleague.adobe.com/hMnPeT5NMMeNPLRdTtgcikwXWxcEjuMtycy1RNBi0Q4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: cd7b6938-5837-4ee0-9790-5840997133d9
    internal-label: User management
  - id: cf6b8469-14d0-4c0e-90ee-fb54066a035e
    internal-label: Roles and permissions
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1396'
ht-degree: 21%
---
# Configuração de permissões empresariais {#configure-enterprise-permissions}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como adicionar usuários, criar espaços de trabalho, grupos de usuários e propriedades, atualizar a implementação com o parâmetro `at_property` e especificar funções e permissões para [!DNL Target Premium].

>[!ENDSHADEBOX]

A criação de propriedades e a atribuição de funções e permissões de usuário envolve tarefas no [!DNL Adobe Admin Console for Enterprise] e na interface do usuário [!DNL Target]. A tabela a seguir lista essas tarefas na ordem em que são executadas. As seções a seguir descrevem cada tarefa.

>[!NOTE]
>
>A funcionalidade Propriedades e permissões está disponível como parte da solução do [Target Premium](/help/main/c-intro/intro.md#premium). Não estão disponíveis no [!DNL Target Standard] sem uma licença do [!DNL Target Premium].

| Tarefa | Executado em |
|---|---|
| [Etapa 1: adicionar usuários (opcional)](#add-users) | [!DNL Adobe Admin Console for Enterprise] |
| [Etapa 2: Criar um espaço de trabalho (perfil de produto)](#create-workspace) | [!DNL Adobe Admin Console for Enterprise] |
| [Etapa 3: criar grupos de usuários (opcional)](#create-user-groups) | [!DNL Adobe Admin Console for Enterprise] |
| [Etapa 4: Criar propriedades](#create-properties) | Interface do [!DNL Target] |
| [Etapa 5: atualizar a implementação para incluir o parâmetro `at_property`](#update-implementation) | Interface do usuário do [!DNL Target], funções do at.js ou tags no [!DNL Adobe Experience Platform] |
| [Etapa 6: especificar funções e permissões](#specify-roles) | [!DNL Adobe Admin Console for Enterprise] |

## Acessar o Admin Console {#access-console}

As tarefas executadas no [!DNL Adobe Admin Console for Enterprise] exigem acesso ao console:

1. Utilize um dos métodos a seguir:
   * Em [!DNL Adobe Target], clique em **[!UICONTROL Administração]** > **[!UICONTROL Propriedades]** > **[!UICONTROL Atribuir Propriedades a Espaços de Trabalho]**.
   * Acesse [https://adminconsole.adobe.com/enterprise](https://adminconsole.adobe.com/enterprise/) e entre com a Adobe ID se ainda não estiver conectado.
1. Se houver acesso ao [!DNL Admin Console for Enterprise] para mais de uma organização, clique no avatar do usuário no canto direito da barra de navegação superior e selecione a organização desejada.

## Etapa 1: adicionar usuários (opcional) {#add-users}

Quando a nova funcionalidade **[!UICONTROL Propriedades]** é usada, todo o gerenciamento de usuários deve ser executado no [!DNL Adobe Admin Console for Enterprise]. Todos os usuários existentes em [!DNL Target] serão migrados de [!DNL Target] para [!DNL Admin Console for Enterprise].

1. [No Admin Console](#access-console), clique na guia **[!UICONTROL Usuários]** na parte superior da página > **[!UICONTROL Adicionar Usuários]** para criar novos usuários ou editar usuários existentes.
1. Siga as instruções em [Gerenciar usuários e grupos na Experience Cloud](https://helpx.adobe.com/pt/enterprise/help/users.html).

## Etapa 2: criar um espaço de trabalho (perfil do produto) {#create-workspace}

Um espaço de trabalho (perfil de produto) permite que uma organização atribua um conjunto específico de usuários a um conjunto específico de propriedades. De muitas formas, um espaço de trabalho é semelhante a um conjunto de relatórios no [!DNL Analytics].

As organizações podem começar a aproveitar a funcionalidade de permissões empresariais criando novos espaços de trabalho dentro do [!DNL Admin Console], atribuindo propriedades de [!DNL Target] a esses espaços de trabalho e movendo usuários da configuração &quot;Workspace padrão&quot; para esses novos espaços de trabalho de acesso limitado. Os clientes podem usar esses espaços de trabalho para separar o acesso de diferentes equipes por região, por unidade de negócios, por seção do site ou por qualquer outro método que escolherem. Os usuários podem fazer parte de vários espaços de trabalho e podem até ter diferentes funções dentro de cada um deles.

1. No [!DNL Admin Console], clique em **[!UICONTROL Produtos]** e selecione o nome do produto desejado.

   ![espaço de trabalho](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. Crie o espaço de trabalho desejado (Perfil do produto):

   * **Acesso padrão:** Todas as atividades existentes serão combinadas em um único projeto chamado &quot;Acesso padrão&quot;. Isso não terá nenhum impacto sobre os clientes. Todas as funcionalidades e funções de usuário continuarão exatamente iguais, pois são anteriores a essa alteração.

     Todas as atividades criadas por meio do [!DNL Adobe Experience Manager] (AEM), do [!DNL Adobe Mobile Services] e do [!DNL Target Classic] também farão parte do espaço de trabalho &quot;Acesso padrão&quot;. Os projetos não podem ser movidos do &quot;Acesso padrão&quot; para outro projeto.

   * **Novos espaços de trabalho (Perfis de Produto):** Para começar a usar a nova funcionalidade de permissões, crie novos espaços de trabalho no [!DNL Admin Console for Enterprise] e atribua propriedades [!DNL Target] aos espaços de trabalho.

1. Siga as instruções em [Criar e gerenciar configurações do produto](https://helpx.adobe.com/br/enterprise/help/manage-products-and-configurations.html).

>[!NOTE]
>
>Consulte os vídeos de treinamento no final deste artigo para obter mais informações sobre como configurar espaços de trabalho.

### Obter a ID do espaço de trabalho {#workspace-id}

A ID do espaço de trabalho deve ser passada para usar as Permissões Empresariais nas [APIs do Target](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html?lang=pt-BR){target=_blank}.

1. No [Adobe Admin Console](https://adminconsole.adobe.com), clique na guia **[!UICONTROL Produtos]** e clique no produto no menu esquerdo para exibir a lista da PLC (espaço de trabalho).
1. Clique na PLC (espaço de trabalho) desejada e localize a ID de &quot;perfis&quot; no URL, como mostrado abaixo.

   ![workspaceID](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-id-newest.png)

## Etapa 3: Criar grupos de usuários (opcional) {#create-user-groups}

Grupos de usuários, como Desenvolvedores, Analistas, Profissionais de marketing, Executivos etc., podem ser criados e os privilégios podem ser atribuídos a vários produtos e espaços de trabalho da Adobe. Atribuir a um novo membro da equipe todos os privilégios apropriados em diferentes produtos da Adobe pode ser tão fácil quanto adicionar o membro da equipe a um grupo de usuários específico.

1. Na Admin Console, clique na guia **[!UICONTROL Usuários]** na parte superior da página > **[!UICONTROL Grupos de Usuários]** para criar novos grupos de usuários ou editar grupos existentes.
1. Siga as instruções em [Gerenciar usuários e grupos de uma configuração de produto](https://helpx.adobe.com/br/enterprise/help/manage-products-and-configurations.html).

## Etapa 4: criar propriedades {#create-properties}

As propriedades são habilitadas adicionando um par nome/valor específico como parâmetro com qualquer chamada ([!DNL Target] chamada, chamada de API e assim por diante) para [!DNL Target]. As propriedades pertencem a canais específicos (Web, dispositivos móveis, email e API/Outros).

1. Em [!DNL Target], clique em **[!UICONTROL Administração]** > **[!UICONTROL Propriedades]** para exibir a lista **[!UICONTROL Propriedades]**.
1. Clique em **Criar propriedade** e preencha os campos:

   * **Nome da Propriedade (Obrigatório):** Especifique um nome descritivo para a propriedade.
   * **Descrição:** especifique uma descrição opcional para a propriedade.
   * **Canal:** Selecione o canal desejado para a propriedade: Web, Aplicativo móvel, E-mail, ou Outro/API (por exemplo, um conversor ou um console PlayStation).

1. Clique em **[!UICONTROL Copiar]** para copiar o código para a área de transferência. O código é usado em [Etapa 5: atualize a implementação para incluir o parâmetro at_property](#update-implementation).
1. Clique em **[!UICONTROL Salvar]** ao concluir.

>[!NOTE]
>
>Consulte os vídeos de treinamento no final deste artigo para obter mais informações sobre a criação de propriedades.

## Etapa 5: atualize a implementação para incluir o parâmetro at_property {#update-implementation}

Para usar a funcionalidade de permissões de usuário [!DNL Target], o parâmetro `at_property` deve ser adicionado a qualquer chamada que esteja acessando [!DNL Target] ([!DNL Target] chamada, chamada de API e assim por diante).

Para obter o código do parâmetro `at_property`:

1. Use o código de implementação que foi copiado para a área de transferência em [Etapa 4: Criar propriedades](#create-properties). Se esse código não estiver disponível, obtenha-o novamente:

   1. Em [!DNL Target], clique em **[!UICONTROL Administração]** > **[!UICONTROL Propriedades]** para exibir a lista **[!UICONTROL Propriedades]**.
   1. Passe o ponteiro do mouse sobre a coluna **[!UICONTROL Última atualização]** para que a propriedade desejada seja exibida e clique no ícone **[!UICONTROL Código]** ( ![ícone de Código](/help/main/assets/icons/Code.svg) ).

      ![Código de focalização da propriedade](/help/main/administrating-target/c-user-management/property-channel/assets/code_property_new.png)

   1. Clique com o botão direito no código de implementação destacado para copiá-lo para a área de transferência.

1. Atualize a implementação [!DNL Target] com o código de implementação obtido na etapa anterior. Há várias maneiras de atualizar a implementação [!DNL Target]. Por exemplo, é possível usar os métodos a seguir em páginas da Web:

   * **Por meio de um &quot;Parâmetro Personalizado&quot; nas marcas em [!DNL Adobe Experience Platform]:** Para obter mais informações, consulte [Adicionar Parâmetros de Mbox](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/target/overview.html?lang=pt-BR#add-mbox-params).
   * **Pela função targetPageParamsAll():** coloque o seguinte código nas marcas `<head>`, acima da referência a at.js.

     ```javascript
     <script>
      function targetPageParamsAll() {
       return {
        "at_property": "5f8bd98b-1456-a84c-2a96-11s9b8e2b112"
       };
      }
     </script>
     ```

     Para obter mais informações sobre como fazer isso com o at.js, consulte [targetPageParamsAll](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparamsall.html?lang=en){target=_blank}.

## Etapa 6: especificar funções e permissões {#specify-roles}

1. Na Admin Console, clique em **[!UICONTROL Produtos]** e selecione o nome do produto desejado.

   ![Workspace](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. Clique no nome do perfil desejado (por exemplo, Workspace padrão).

   ![Espaço de trabalho padrão](/help/main/administrating-target/c-user-management/c-user-management/assets/default-workspace-new.png)

1. Clique em **[!UICONTROL Usuários]**. A guia **[!UICONTROL Usuários]** exibe todos os usuários nesse espaço de trabalho.

   ![usuários de configuração](/help/main/administrating-target/c-user-management/c-user-management/assets/configuration_users-new-publisher.png)

1. Selecione a função de permissões desejada (Aprovador, Editor, Observador ou Publicador) usando a lista suspensa para cada usuário na coluna **[!UICONTROL Função do produto]**. Para obter a descrição de cada função, consulte [Termos e definições](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms).

Para obter mais informações, consulte [Gerenciar permissões e funções do produto no Admin Console](https://helpx.adobe.com/pt/enterprise/help/manage-permissions-and-roles.html).

## Vídeos de treinamento {#training-videos}

Os vídeos a seguir contêm mais informações sobre os conceitos discutidos neste artigo.

>[!NOTE]
>
>A interface do usuário do menu [!DNL Target] **[!UICONTROL Administração]** (antiga **[!UICONTROL Configuração]**) foi reprojetada para fornecer desempenho aprimorado, reduzir o tempo de manutenção necessário ao lançar novos recursos e melhorar a experiência do usuário em todo o produto. As informações nos vídeos a seguir geralmente estão corretas, mas as opções podem estar em locais um pouco diferentes. Os vídeos atualizados serão publicados em breve.

+++ Como configurar espaços de trabalho do Adobe Target (6:55)

Este vídeo explica como criar espaços de trabalho:

* Acessar o Adobe Admin Console a partir da interface do Adobe Target (3 maneiras)
* Configure um espaço de trabalho na Adobe Admin Console:
  * Adicionar usuários a espaços de trabalho
  * Adicionar propriedades aos espaços de trabalho
* Compreenda espaços de trabalho padrão

>[!VIDEO](https://video.tv.adobe.com/v/19463/)

+++

+++ Como criar propriedades no Adobe Target (3:05)

Este vídeo aborda os seguintes tópicos:

* Como criar uma propriedade na interface do [!DNL Adobe Target]
* Como gerar um token de propriedade para incluir na implementação da propriedade
* Os três métodos de implementação:
  * Web
  * Aplicativo móvel
  * Email, definir caixa superior ou chamadas da API

>[!VIDEO](https://video.tv.adobe.com/v/18990/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-properties-overview.md}}
