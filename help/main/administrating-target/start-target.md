---
keywords: Administração; função de aprovador; aprovador
description: Execute as primeiras tarefas que os administradores do Adobe Target devem realizar após receber o convite enviado por email para a Adobe Experience Cloud.
title: Primeiros passos do administrador
feature: Administration & Configuration
role: Admin
level: Beginner
exl-id: b60236da-20ae-4bab-b261-6a33d2f70e23
TQID: 'https://experienceleague.adobe.com/GfadY-knTwzXCB-n1AZ9u3PtoAyJokn1OXu3elRhgXk'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '421'
ht-degree: 4%
---
# Primeiros passos do administrador {#start-target}

>[!BEGINSHADEBOX]

**Nesta página:** Conheça as primeiras tarefas que um administrador do [!DNL Target] conclui depois de receber o convite para o [!DNL Adobe Experience Cloud].

>[!ENDSHADEBOX]

As primeiras tarefas são ser convidado, aceitar o convite e vincular a conta [!DNL Target] e atribuir a função **[!UICONTROL Aprovador]**. Após essas tarefas, configure os usuários para [!DNL Target Standard] ou [!DNL Target Premium] conforme descrito em [Gerenciar usuários](/help/main/administrating-target/c-user-management/c-user-management/user-management.md).

Quando estiver pronto para configurar os padrões de conta, consulte [Introdução à administração do Target](/help/main/administrating-target/administrating-target.md). Para obter ajuda para encontrar a **[!UICONTROL Administração]** na interface, consulte [Compreender a [!DNL Target] interface](/help/main/c-intro/understand-the-target-ui.md).

## Seja convidado para [!DNL Target] {#get-invited}

Um administrador do sistema no [!DNL Adobe Admin Console] deve adicionar o administrador como um usuário no [!DNL Target], convidando-o para ingressar. O administrador do sistema também deve adicioná-los a um ou mais perfis de produto com função específica (grupos de usuários). Ambas as tarefas foram concluídas no [Adobe Admin Console](https://adminconsole.adobe.com).

Para obter uma orientação passo a passo, consulte [Saiba como gerenciar usuários e perfis de produto](https://helpx.adobe.com/br/enterprise/using/users.html) na documentação do Adobe Enterprise.

Depois que o administrador do sistema concluir essas etapas, um email de convite será enviado.

## Aceite o convite {#accept-invitation}

Depois que o convite para entrar no [!DNL Adobe Experience Cloud] chegar, aceite-o, entre e aceite o **[!UICONTROL Contrato de Licença de Usuário Final]** (EULA).

Use as etapas a seguir para aceitar o convite e vincular [!DNL Target] à conta [!DNL Experience Cloud]:

1. Aceite o convite para o [!DNL Adobe Experience Cloud].
1. Quando solicitado, crie uma Adobe ID, se uma ainda não existir, ou faça logon com a Adobe ID existente.
1. Aceite os **[!UICONTROL Termos de Uso]**.
1. Revise o resumo das etapas concluídas até o momento e clique em **[!UICONTROL Continuar para a Experience Cloud]**.
1. Entre no [!DNL Adobe Experience Cloud] e clique em **[!UICONTROL Vincular Conta]**.

   >[!NOTE]
   >
   >Se a conta não estiver vinculada, [!DNL Target] não poderá ser acessado.

   Todos os produtos da **[!UICONTROL Experience Cloud]** aparecem na página de vinculação. Clique em **[!UICONTROL Vincular Destino]** e digite o nome de usuário e a senha de [!DNL Target].
1. Clique em **[!UICONTROL Continuar para a Experience Cloud]**.

   Nesse ponto, talvez ainda não haja perfis de produto com direitos para vincular. O administrador do sistema pode atribuí-los no [!DNL Adobe Admin Console].
1. Opcionalmente, assista ao vídeo que apresenta o [!DNL Adobe Experience Cloud].
1. Para atualizar os privilégios e abrir o produto, saia da [!DNL Adobe Experience Cloud] e entre novamente.

A próxima tarefa é [atribuir a função de Aprovador](#assign-approver).

## Atribuir a função de aprovador {#assign-approver}

Depois de aceitar o convite e entrar, confirme se [!DNL Target] aparece na conta [!DNL Experience Cloud] e atribua a função de **[!UICONTROL Aprovador]** a [!DNL Target].

As orientações dependem da licença da organização:

* Para obter uma licença do [Target Standard](/help/main/c-intro/intro.md#section_ACD5EFF17AAB4E979CBEFA0145CCD905), consulte [Saiba como especificar funções e permissões](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions).
* Para obter uma licença do [Target Premium](/help/main/c-intro/intro.md#premium), consulte [Etapa 6: especificar funções e permissões](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#specify-roles).



{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-start-target.md}}
