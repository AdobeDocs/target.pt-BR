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
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '376'
ht-degree: 3%
---
# Excluir valores extremos {#exclude-extreme-values}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como os valores de pedidos extremos são sinalizados nos relatórios [!DNL Adobe Target] e como excluí-los dos dados do relatório.

>[!ENDSHADEBOX]

A exclusão de valores extremos impede que alguns pedidos incomuns afetem os resultados de uma atividade nos relatórios [!DNL Adobe Target]. Um exemplo de uma ordem incomum é um treinador que compra uniformes para uma equipe inteira, ao contrário de compradores individuais que compram uniformes individuais.

>[!NOTE]
>
>O sinalizador **[!UICONTROL Excluir Valores Extremos]** está disponível apenas para atividades com os tipos de métricas **[!UICONTROL Receita]** e **[!UICONTROL Envolvimento]**.

## Como os valores extremos são sinalizados

[!DNL Target] sinaliza valores extremos automaticamente, de acordo com as regras a seguir. Você pode alternar entre a exibição e a exclusão dos valores sinalizados em seus relatórios.

* Os valores extremos de uma atividade são excluídos assim que a atividade é executada por uma hora ou recebe 15 pedidos, o que ocorrer primeiro.
* Um valor é extremo quando é mais de 3 desvios padrão acima ou abaixo do valor médio de pedido. O cálculo usa o último mês dos dados, até a hora em que são feitos.
* O valor do pedido de um pedido sinalizado é substituído pelo valor médio do pedido da experiência do último mês, excluindo os extremos. A ordem também é marcada como extrema no relatório **[!UICONTROL Detalhes do pedido]** e no download do CSV para resultados diários.

## Quando usar o filtro

O filtro é particularmente útil com RPV. O RPV combina a taxa de conversão e o valor médio de pedido, o que geralmente expõe a volatilidade de ambas as métricas. Se você usar o RPV e os pedidos não parecerem ser distribuídos normalmente, a aplicação do filtro de pedido extremo poderá produzir resultados mais normais.

## Excluir valores extremos de seus relatórios

Ative a opção **[!UICONTROL Excluir valores extremos]** nas configurações de relatório da atividade.

1. Abra uma atividade com o tipo de métrica **[!UICONTROL Receita]** ou **[!UICONTROL Envolvimento]** e clique na guia **[!UICONTROL Relatórios]**.
1. Clique no ícone **[!UICONTROL Configurações do Relatório]** ( ![Ícone Configurações do Relatório](/help/main/assets/icons/Setting.svg) ) para abrir a caixa de diálogo **[!UICONTROL Configurações]**.

   ![Caixa de diálogo Configurações com a opção Excluir Valores Extremos](/help/main/c-reports/c-report-settings/assets/exclude_extreme_values.png)

1. Defina a opção **[!UICONTROL Excluir valores extremos]** para Ligado ou Desligado, conforme desejado.
1. Clique em **[!UICONTROL Salvar]**.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-excluding-extreme-orders.md}}
