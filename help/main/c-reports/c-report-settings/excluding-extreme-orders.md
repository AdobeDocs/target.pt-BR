---
keywords: Target, relatórios, configurações de relatório, pedidos extremos, valores extremos
description: Saiba como excluir valores extremos de afetar relatórios no Adobe [!DNL Target] para que algumas ordens incomuns não afetem os resultados da atividade.
title: Como excluir valores extremos em relatórios?
feature: Reports
role: User
level: Intermediate
exl-id: fd2d0c18-62c0-41e0-800c-b2ae123f0e74
TQID: 'https://experienceleague.adobe.com/yQtG4u-sLVJ66PezWW9ZgmY8ZuK177m-hLdQq-zlmfI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '336'
ht-degree: 53%
---
# Excluir valores extremos

Você pode excluir valores extremos para que não afetem os relatórios em [!DNL Adobe Target], de modo que algumas ordens incomuns não afetem os resultados da atividade. Um exemplo de um pedido incomum pode ser um técnico comprando uniformes para um time inteiro em vez de compradores individuais comprando uniformes individuais.

>[!NOTE]
>
>O sinalizador [!UICONTROL Excluir Valores Extremos] se aplica somente a atividades com [!UICONTROL Receita] e [!UICONTROL Envolvimento] tipos de métricas.

Os valores extremos são automaticamente sinalizados com um indicador com base nas regras a seguir. Você pode alternar entre ver e excluir os valores extremos dos seus relatórios. Uma atividade terá seus valores extremos excluídos após a atividade ter sido executada por uma hora ou 15 pedidos, o que ocorrer primeiro.

Um valor é considerado extremo se ele tiver +/- 3 desvios-padrão do valor médio de pedido usando dados do último mês (até o ponto no tempo em que o cálculo foi feito).

Por exemplo, o filtro de valor extremo geralmente é útil ao usar a RPV. A RPV combina a taxa de conversão e o valor médio de pedido, e costuma exibir a volatilidade dessas métricas. Se você usar o RPV e determinar que os pedidos não parecem ser distribuídos normalmente, poderá ver resultados mais normais se aplicar o filtro de pedidos extremos.

Quando um valor é marcado como extremo, seu valor de pedido é substituído com o valor médio de pedido da experiência pelo último mês, excluindo extremos. A ordem também é marcada como extrema no relatório [!UICONTROL Detalhes do pedido] e no download do CSV para resultados diários.

**Para excluir os valores extremos dos seus relatórios:**

1. Abra uma atividade que inclua métricas do tipo [!UICONTROL Receita] ou [!UICONTROL Envolvimento] e clique na guia **[!UICONTROL Relatórios]**.
1. Clique no ícone Configurações de Relatório ( ![ícone Configurações de Relatório](/help/main/assets/icons/Setting.svg) ) para exibir a caixa de diálogo **[!UICONTROL Configurações]**.

1. Deslize o botão **[!UICONTROL Excluir valores extremos]** para a posição &quot;ligado&quot; ou &quot;desligado&quot;, conforme desejado.
1. Clique em **[!UICONTROL Salvar]**.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-excluding-extreme-orders.md}}
