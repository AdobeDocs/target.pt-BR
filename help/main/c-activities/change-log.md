---
keywords: log de alterações da atividade;log de alterações
description: Acesse o log de alterações de uma atividade no Adobe [!DNL Target] para exibir um registro de quem alterou suas atividades e quando as alterações ocorreram.
title: Como posso ver um log de alterações de atividades?
feature: Activities
role: User, Developer
level: Beginner
exl-id: 72a901c1-4fba-4044-b72b-393cab56b936
TQID: 'https://experienceleague.adobe.com/YmadzVwbj4Hy1bk3Q7a0hp9oZ7-lSgl12ImQaEsiDwU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 227570cabfbc788a00fff746867b0ddb01569605
workflow-type: tm+mt
source-wordcount: '220'
ht-degree: 10%
---
# Log de alterações da atividade {#change-log}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como visualizar as ações executadas em uma atividade, quem as executou e quando.

>[!ENDSHADEBOX]

O [!DNL Adobe Target] **[!UICONTROL Log de alterações]** registra as ações executadas em uma atividade, incluindo o que foi alterado, quem fez as alterações e quando elas ocorreram. Ela fornece um histórico claro da atividade e a página **[!UICONTROL Log de alterações]** é preenchida para insights em tempo real.

Para acessar a página **[!UICONTROL Log de Alterações]**:

1. Clique em **[!UICONTROL Atividades]** e depois clique na atividade na lista.
1. Clique em **[!UICONTROL Log de alterações]** no painel esquerdo.

   A página lista a ação executada, a data da ação e o usuário que a executou sempre que uma atividade é criada, atualizada, ativada ou desativada. As alterações nas metas e ofertas personalizadas utilizadas na atividade também são indicadas.

   ![Alterar menu de log](assets/change_logs.png)

1. Para listar as ações em ordem crescente ou decrescente, clique no cabeçalho da coluna **[!UICONTROL Data]**.

1. Atualize a página para ver as alterações de status.

## APIs de log de auditoria do Target

* [Revisões: obtenha o log de auditoria pelo nome do último autor e um carimbo de data e hora modificado após](https://developer.adobe.com/target/administer/admin-api/#tag/Revisions){target=_blank}
* [Log de alterações da atividade de lista](https://developer.adobe.com/target/administer/admin-api/#tag/Activities/operation/getChangelog){target=_blank}
