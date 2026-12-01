---
keywords: Analytics como fonte de geração de relatórios;a4t;A4T;requisitos
description: Saiba como configurar os requisitos da conta de usuário necessários para criar uma atividade baseada em Adobe Analytics no Adobe [!DNL Target] usando o Analytics for [!DNL Target] (A4T).
title: Exigências de permissão do usuário
feature: Analytics for Target (A4T)
role: Admin
level: Intermediate
solution: Target,Analytics
exl-id: f56fc525-92da-4814-86c1-18b3a2765f37
TQID: 'https://experienceleague.adobe.com/SGNIoARqe3yN4WvKF4JPIp0t0JCMiSgj--zrjt-ZXJQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '375'
ht-degree: 6%
---
# Exigências de permissão do usuário {#a4t-permissions}

>[!BEGINSHADEBOX]

**Nesta página:** saiba mais sobre os requisitos da conta de usuário para criar uma atividade baseada em [!DNL Adobe Analytics] no [!DNL Adobe Target] (A4T).

>[!ENDSHADEBOX]

A criação de uma atividade baseada em [!DNL Analytics] em [!DNL Target] requer uma conta de usuário [!DNL Analytics] e uma conta de usuário [!DNL Target]. Ambas as contas devem ser configuradas para que um conjunto de relatórios possa ser selecionado quando uma atividade [!DNL Analytics] for definida. A tabela a seguir resume os requisitos e as seções após ela descrevem como atendê-los.

| Produto | Requisito |
|---|---|
| [!DNL Adobe Experience Cloud] | As contas de usuário do [!DNL Analytics] e do [!DNL Target] estão vinculadas à Adobe ID, e o usuário é membro de um ou mais grupos do [!DNL Experience Cloud] com acesso ao [!DNL Analytics] e ao [!DNL Target]. |
| [!DNL Adobe Analytics] | O usuário tem acesso ao conjunto de relatórios e o acesso é concedido ao grupo [!DNL Web Services Access]. |
| [!DNL Adobe Target] | Nenhum privilégio adicional é necessário. |

## Adobe Experience Cloud {#section_3931A2FAD38F4A4FA92CC77B92AF3F0D}

As tarefas a seguir vinculam as contas de usuário e configuram a associação de grupo. Conclua-os no [!DNL Adobe Experience Cloud] [Admin Console](https://adminconsole.adobe.com).

### Vincular contas da solução à Adobe ID

As contas de usuário [!DNL Analytics] e [!DNL Target] devem estar vinculadas à Adobe ID.

Para obter mais informações, consulte [Organizações e vinculação de contas](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=pt-BR).

### Configurar a associação do grupo da Experience Cloud

O usuário deve ser membro de um ou mais grupos [!DNL Experience Cloud] com acesso a [!DNL Analytics] e [!DNL Target].

Para obter mais informações, consulte [Gerenciar usuários e produtos da Experience Cloud](https://experienceleague.adobe.com/docs/core-services/interface/manage-users-and-products/admin-getting-started.html?lang=pt-BR).

## Adobe Analytics {#section_8F404FDE9A634534AB0AA4CB3075582B}

Para usar o A4T em um conjunto de relatórios específico, o usuário deve ter acesso a esse conjunto de relatórios e acesso deve ser concedido ao grupo [!DNL Web Services Access]. As etapas a seguir verificam o acesso ao conjunto de relatórios e configuram o acesso do grupo.

1. No **[!UICONTROL Admin Console]**, clique em um perfil de produto **[!DNL Analytics]** e na guia **[!UICONTROL Permissões]**. A guia lista os conjuntos de relatórios aos quais o perfil tem acesso.

1. Verifique se o conjunto de relatórios a ser usado em [!DNL Target] é um dos conjuntos de relatórios listados no perfil de produto do usuário.

   A ilustração a seguir mostra um perfil de produto com acesso a todos os conjuntos de relatórios:

   ![Guia de Permissão do Admin Console](/help/main/c-integrating-target-with-mac/a4t/assets/permissions-tab.png)

1. Configure o acesso ao grupo **[!UICONTROL Acesso aos Serviços da Web]**. Esse acesso é necessário para usar [!DNL Analytics] como fonte de relatórios para [!DNL Target].

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-account-reqs.md}}
