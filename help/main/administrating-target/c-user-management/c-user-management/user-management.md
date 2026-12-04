---
keywords: adicionar usuário;gerenciar usuário;permissões do usuário
description: Saiba como usar o [!DNL Adobe Admin Console] para gerenciar usuários e suas permissões no [!DNL Adobe Target Standard].
title: Gerenciar usuários
feature: Administration & Configuration
role: Admin
level: Beginner, Intermediate
exl-id: 535c28c7-179d-4edc-b140-880b9dfe1d59
TQID: https://experienceleague.adobe.com/DdNQ81TpmyIRuPkmy4OIOq43CXwaMtm-uH2HtPjdx10
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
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
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '1007'
ht-degree: 19%
---
# Gerenciar usuários {#manage-users}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como saber quais instruções de gerenciamento de usuários se aplicam à organização e como adicionar usuários, criar grupos de usuários e atribuir funções e permissões para [!DNL Target Standard] no [!DNL Adobe Admin Console].

>[!ENDSHADEBOX]

Os usuários são adicionados e suas permissões gerenciadas no [!DNL Adobe Admin Console]. As instruções dependem da licença da organização: [!DNL Target Standard] gerencia usuários, enquanto [!DNL Target Premium] gerencia as **[!UICONTROL Propriedades]** e **[!UICONTROL Permissões]** da empresa.

{{permissions-update}}

>[!NOTE]
>
>A funcionalidade **[!UICONTROL Propriedades]** e **[!UICONTROL Permissões]** está disponível como parte da solução [!DNL Target Premium]. Não estão disponíveis no [!DNL Target Standard] sem uma licença do [!DNL Target Premium]. Para obter mais informações sobre os recursos avançados do [!DNL Target] Premium, consulte [Target Premium](/help/main/c-intro/intro.md#premium).

## Quais instruções se aplicam {#license}

Para saber se a organização tem uma licença Standard ou Premium, clique no link **[!UICONTROL Administração]** na parte superior da interface do usuário do [!DNL Target]:

| Licença | Guias na interface do usuário do [!DNL Target] | Instruções |
|---|---|---|
| [!DNL Target Standard] | A guia **[!UICONTROL Usuários]** aparece (**[!UICONTROL Administração]** > **[!UICONTROL Usuários]**). A guia **[!UICONTROL Propriedades]** não é exibida (**[!UICONTROL Administração]** > **[!UICONTROL Propriedades]**). | Siga as instruções nas seções a seguir desta página para adicionar usuários e atribuir permissões no [!DNL Adobe Admin Console]. |
| [!DNL Target Premium] | A guia **[!UICONTROL Propriedades]** aparece (**[!UICONTROL Administração]** > **[!UICONTROL Propriedades]**). A guia **[!UICONTROL Usuários]** não é exibida (**[!UICONTROL Administração]** > **[!UICONTROL Usuários]**). | Siga as instruções em [Permissões de usuário empresarial](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) e [Configurar permissões empresariais](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md) para adicionar usuários e atribuir permissões no [!DNL Adobe Admin Console]. |

A ilustração a seguir mostra a página **[!UICONTROL Administração]** de uma conta [!DNL Target Premium]:

![Guia Administração](/help/main/administrating-target/assets/premium.png)

## Usuários em [!DNL Target Standard] {#standard-users}

Os usuários e permissões de uma conta do [!DNL Target Standard] são gerenciados no [!DNL Adobe Admin Console]. A interface do usuário do [!DNL Target] lista os usuários atuais, mas os usuários são adicionados e gerenciados na Admin Console.

Para obter informações detalhadas sobre como gerenciar usuários e permissões, consulte [Gerenciar produtos e perfis](https://helpx.adobe.com/pt/enterprise/using/manage-products-and-profiles.html).

Ao começar com [!DNL Adobe Target], as IDs (terminando em Adobe.com) são preenchidas previamente na conta [!DNL Adobe Experience Cloud]. Essas IDs são para que membros das equipes do [!DNL Adobe] possam ajudá-lo com a nova conta e com o uso do [!DNL Adobe Target]. Para obter assistência, entre em contato com as equipes da Adobe da maneira habitual.

Por padrão, todos os usuários [!DNL Target] começam com permissões de **[!UICONTROL Observador]**.

Os usuários administradores são identificados na lista **[!UICONTROL Usuários]**. Para alterar um nível de acesso, entre em contato com um dos usuários administradores do sistema.

## Exibir informações do usuário em [!DNL Target] {#view-users}

A interface do usuário do [!DNL Target] lista os usuários atuais, incluindo suas funções por espaço de trabalho e endereços de email. Para exibir a página **[!UICONTROL Usuários]**, clique em **[!UICONTROL Administração]** > **[!UICONTROL Usuários]**.

>[!NOTE]
>
>Para gerenciar usuários existentes ou adicionar novos usuários, use o **[!UICONTROL Adobe Admin Console]**, conforme explicado nas seções a seguir.

## Acesse o [!DNL Adobe Admin Console] {#access}

As tarefas que gerenciam usuários são executadas no [!DNL Adobe Admin Console]. Para acessar o console:

1. Utilize um dos métodos a seguir:
   * Em [!DNL Target], clique em **[!UICONTROL Administração]** > **[!UICONTROL Usuários]** > **[!UICONTROL Gerenciamento de Usuários]**.
   * Acesse [https://adminconsole.adobe.com/enterprise/](https://adminconsole.adobe.com/enterprise/) e entre com a Adobe ID se ainda não estiver conectado.
1. Se houver acesso ao [!DNL Admin Console for Enterprise] para mais de uma organização, clique no avatar do usuário no canto direito da barra de navegação superior e selecione a organização desejada.

## Adicionar usuários {#add-users}

Todo o gerenciamento de usuários deve ser executado no [!DNL Adobe Admin Console for Enterprise]. Todos os usuários existentes em [!DNL Target] serão migrados de [!DNL Target] para [!DNL Admin Console for Enterprise].

1. [No Admin Console](#access), clique em **[!UICONTROL Usuários]** > **[!UICONTROL Usuários]** para criar novos usuários ou editar usuários existentes.
1. Siga as instruções em [Gerenciar usuários e grupos na Experience Cloud](https://helpx.adobe.com/pt/enterprise/help/users.html).

## Criar grupos de usuários {#user-groups}

Grupos de usuários, como Desenvolvedores, Analistas, Profissionais de marketing, Executivos e assim por diante, podem ser criados, e os privilégios podem ser atribuídos em vários produtos e espaços de trabalho do [!DNL Adobe]. Atribuir a um novo membro da equipe todos os privilégios apropriados em diferentes produtos do [!DNL Adobe] pode ser tão fácil quanto adicionar o membro da equipe a um grupo de usuários específico.

1. [No Admin Console](#access), clique em **[!UICONTROL Usuários]** > **[!UICONTROL Grupos de Usuários]** para criar novos grupos de usuários ou editar grupos existentes.
1. Siga as instruções em [Gerenciar usuários e grupos na Experience Cloud](https://helpx.adobe.com/pt/enterprise/help/users.html).

## Especificar funções e permissões {#roles-permissions}

Somente administradores de sistema podem definir funções de usuário no [!DNL Target]. Por exemplo, um usuário aprovador do **[!UICONTROL Standard]** não pode alterar um observador para um aprovador sem ter direitos de administrador do [!DNL Experience Cloud].

Os usuários administradores de sistema devem adicionar usuários ao sistema. Os usuários não são adicionados automaticamente. Eles são convidados por um email da [!DNL Experience Cloud] e devem confirmar seus endereços antes que suas contas sejam registradas.

>[!NOTE]
>
>Para exibir atividades em [!DNL Target], os usuários devem ser atribuídos diretamente a um espaço de trabalho com pelo menos a função **[!UICONTROL Observador]**. A atribuição por meio de grupos de usuários sozinha é insuficiente. Geralmente, é recomendável conceder aos usuários acesso ao espaço de trabalho padrão.

1. [No Admin Console](#access), clique em **[!UICONTROL Produtos]** e selecione o nome do produto desejado.
1. Clique no espaço de trabalho desejado (por exemplo, Espaço de trabalho padrão).

   A guia **[!UICONTROL Usuários]** exibe todos os usuários nesse espaço de trabalho.

1. Select a função de permissões desejada (**[!UICONTROL Aprovador]**, **[!UICONTROL Editor]**, **[!UICONTROL Observador]** ou **[!UICONTROL Publicador]**) usando a lista suspensa para cada usuário na coluna **[!UICONTROL Função do Produto]**.

   | Função | Descrição |
   |---|---|
   | **[!UICONTROL Aprovador]** | Pode criar, editar, ativar ou parar atividades. |
   | **[!UICONTROL Editor]** | Pode criar e editar atividades antes que elas entrem ao vivo, mas não pode aprovar a inicialização de uma atividade. |
   | **[!UICONTROL Observador]** | Pode exibir atividades, mas não pode criá-las ou editá-las. |
   | **[!UICONTROL Publicador]** | Semelhante à função **[!UICONTROL Observador]** (pode exibir atividades, mas não pode criá-las ou editá-las). No entanto, a função **[!UICONTROL Editor]** tem a permissão adicional para ativar atividades. |

Para obter mais informações, consulte [Gerenciar permissões e funções do produto no Admin Console](https://helpx.adobe.com/pt/enterprise/help/manage-permissions-and-roles.html).

## Solução de problemas de gerenciamento de usuários {#troubleshoot-user-management}

Esta seção descreve um problema que pode ocorrer ao gerenciar usuários no [!DNL Target] e o motivo pelo qual isso acontece.

* **Um usuário convidado não é exibido na lista Usuários.**

  Um usuário convidado para [!DNL Target] não será exibido na lista **[!UICONTROL Usuários]** (**[!UICONTROL Administração]** > **[!UICONTROL Usuários]**) até que ele faça logon com sua conta [!DNL Adobe Experience Cloud] e, em seguida, faça logon no [!DNL Target Standard] ou [!DNL Target Premium].

## Vídeo de treinamento {#training-video}

+++ Como configurar espaços de trabalho do Adobe Target

Os seguintes tópicos são abordados:

* Acesse o Adobe Admin Console na interface do Adobe Target (três maneiras)
* Configure um espaço de trabalho na Adobe Admin Console:
  * Adicionar usuários a espaços de trabalho
  * Adicionar propriedades aos espaços de trabalho
* Compreenda espaços de trabalho padrão

A interface do usuário do menu [!DNL Target] **[!UICONTROL Administração]** (antiga **[!UICONTROL Configuração]**) foi reprojetada para fornecer desempenho aprimorado, reduzir o tempo de manutenção necessário ao lançar novos recursos e melhorar a experiência do usuário em todo o produto. As informações do vídeo a seguir são corretas, mas as opções podem estar em locais um pouco diferentes. Os vídeos atualizados serão publicados em breve.

>[!VIDEO](https://video.tv.adobe.com/v/19463/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-c-user-management-user-management.md}}
