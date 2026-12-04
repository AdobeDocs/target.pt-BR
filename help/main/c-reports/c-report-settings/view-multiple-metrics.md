---
keywords: Destino;relatórios;configurações de relatório;várias métricas;métricas;métricas mostradas;métricas ocultas;Target;reports;report settings;multiple metrics;metrics;displayed metrics;hidden metrics
description: Saiba como selecionar várias métricas para visualizar em um relatório usando o Adobe Target.
title: Como exibir várias métricas em um relatório?
feature: Reports
role: User
level: Beginner
exl-id: 8d8aedd8-4583-4131-8ae0-df14e071940a
TQID: 'https://experienceleague.adobe.com/mXLlrS1wwfISfxWxq2c-sMDJP1vqxQjbqM-DsLJK9bY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '488'
ht-degree: 17%
---
# Exibir várias métricas em um relatório {#view-multiple-metrics}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como selecionar várias métricas para exibir em um relatório e como exibi-las nas exibições de tabela e gráfico.

>[!ENDSHADEBOX]

Você pode selecionar várias métricas para exibir em um relatório [!DNL Adobe Target]. As métricas selecionadas são exibidas na **[!UICONTROL Exibição de tabela]** e na **[!UICONTROL Exibição de gráfico]** do relatório.

## Considerações

Esteja ciente das seguintes informações ao trabalhar com várias métricas nos relatórios:

* A capacidade de exibir várias métricas está disponível somente para atividades de [Teste A/B](/help/main/c-activities/t-test-ab/test-ab.md), [Alocação automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), [Direcionamento automático](/help/main/c-activities/auto-target/auto-target-to-optimize.md) e [Direcionamento de experiência](/help/main/c-activities/t-experience-target/experience-target.md) (XT).
* Você não pode adicionar mais de 20 métricas a um relatório para uma atividade que usa o [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T). Para atividades que *não* usam o A4T, você pode adicionar aos relatórios quantas métricas tiver em sua atividade.
* Você não pode usar a [opção de Download](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md) para baixar relatórios em CSV se tiver selecionado várias métricas. Você deve selecionar uma única métrica para habilitar a opção **[!UICONTROL Download]**.
* Não é possível exibir várias métricas para atividades criadas antes da versão [!DNL Target] de julho de 2015 (30 de julho de 2015).

## Select as métricas {#select-multiple-metrics}

As métricas a serem exibidas são selecionadas na lista suspensa **[!UICONTROL Métrica de relatório]** do relatório.

1. Para exibir um relatório, clique em **[!UICONTROL Atividades]**, clique na atividade desejada da lista e na guia **[!UICONTROL Relatórios]**.
1. Clique na lista suspensa **[!UICONTROL Métrica de relatório]** para exibir as listas **[!UICONTROL Métricas exibidas]** e **[!UICONTROL Métricas ocultas]**.

   Você pode usar a caixa **[!UICONTROL Pesquisa]** para localizar rapidamente as métricas disponíveis para adicionar à lista **[!UICONTROL Métricas exibidas]**. Você pode selecionar várias métricas na **[!UICONTROL Exibição de tabela]** e na **[!UICONTROL Exibição de gráfico]** do relatório.

   ![Lista suspensa de Métrica de Relatório com as listas Métricas Exibidas e Métricas Ocultas](/help/main/c-reports/c-report-settings/assets/multiple_metrics.png)

1. Mova as métricas desejadas da lista **[!UICONTROL Métricas ocultas]** para as **[!UICONTROL Métricas exibidas]**.

1. (Opcional) Arraste e solte as métricas da lista **[!UICONTROL Métricas exibidas]** na ordem desejada. A ordem selecionada é refletida na **[!UICONTROL Exibição de Tabela]** e na **[!UICONTROL Exibição de Gráfico]**. Para remover uma métrica da lista **[!UICONTROL Métricas exibidas]**, passe o ponteiro do mouse sobre a métrica e clique no ícone **X**.

1. Clique em **[!UICONTROL Salvar]** ao concluir.

## Exibir as métricas {#view-the-metrics}

Depois de salvar a seleção, o relatório exibe as métricas selecionadas. A maneira como você trabalha com eles depende da exibição.

### Exibição em tabela

Ao visualizar o relatório na **[!UICONTROL Exibição de tabela]**, passe o mouse sobre o cabeçalho da coluna de qualquer métrica para exibir uma seta azul. Clique na seta para expandir a tabela e exibir o **[!UICONTROL Lift]** e a **[!UICONTROL Confidence]** dessa métrica. É possível expandir apenas uma métrica (coluna) por vez.

### Exibição em gráfico

Ao visualizar o relatório na **[!UICONTROL Exibição em gráfico]**, você pode selecionar as métricas individuais a serem exibidas na lista suspensa.

![Exibição em gráfico com a lista suspensa de métricas](/help/main/c-reports/c-report-settings/assets/multiple_metrics_graph.png)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-view-multiple-metrics.md}}
