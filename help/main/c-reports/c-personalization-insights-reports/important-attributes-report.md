---
keywords: Direcionamento, relatórios de AP, relatórios de personalização automatizada, direcionamento automático, direcionamento automático, relatório do direcionamento automático, relatório de direcionamento automático, personalização, insights, perguntas frequentes, perguntas frequentes, atributos importantes
description: Saiba como usar o relatório de [!UICONTROL Atributos importantes] que mostra os atributos principais que influenciam o modelo de personalização e sua importância relativa.
title: O que é o Relatório de atributos importantes?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=pt-BR#premium newtab=true" tooltip="Consulte o que está incluído no Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: c1069ca7-e221-4865-a82e-6cff5b4c0055
TQID: 'https://experienceleague.adobe.com/4G8mYap2O5RW5wr9YvXEaHm2k-oNQVVCHyKv4ltaNHo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '659'
ht-degree: 7%
---
# Relatório de [!UICONTROL Atributos importantes] {#important-attributes-report}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como acessar e interpretar o relatório de **[!UICONTROL Atributos Importantes]**, que mostra os atributos que mais influenciaram o modelo de personalização de uma atividade de AP ou AT.

>[!ENDSHADEBOX]

O relatório de **[!UICONTROL Atributos Importantes]** é um dos dois relatórios do **[!UICONTROL Personalization Insights]** disponíveis para usuários das atividades de **[!UICONTROL Automated Personalization]** (AP) e **[!UICONTROL Direcionamento Automático]** (AT). Em atividades diferentes, atributos distintos são mais ou menos importantes para a forma como o modelo decide personalizar, e esse relatório mostra os atributos principais que influenciam o modelo e sua importância relativa.

Para os requisitos que uma atividade deve atender para exibir o relatório, consulte [Considerações](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations).

## Acessar o relatório {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

Para acessar o relatório, siga as etapas em [Acessar os relatórios](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports) e clique no ícone **[!UICONTROL Atributos Importantes]** ( ![Ícone de Atributos Importantes](/help/main/assets/icons/ViewList.svg) ). O relatório não estará disponível até pelo menos 15 dias após você ter ativado a atividade.

![Ícone de atributos importantes](../assets/attributes_report.png)

Os intervalos de datas disponíveis são 15 dias, 30 dias e 60 dias. Ao baixar o relatório no formato CSV, o download inclui a lista completa dos 100 principais atributos, enquanto o relatório na interface do inclui apenas os 10 principais. Se um atributo que você está procurando não estiver no relatório, isso não significa que o atributo não influenciou a atividade. Isso significa apenas que o atributo não fez a lista dos 100 principais atributos.

## Interpretar o relatório

A tabela a seguir explica como interpretar o relatório e descreve seus elementos:

| Elemento | Detalhes |
|--- |--- |
| Gráfico de barras | O gráfico de barras multicolorido na parte superior da tela permite visualizar as pontuações de importância relativa. Cada cor mapeia para o ponto ao lado do respectivo atributo na tabela. Você também pode passar o mouse sobre uma cor específica no gráfico de barras para ver o atributo que ela representa. As pontuações de importância nos 100 principais atributos somam até 100%. Para obter mais informações sobre como adicionar atributos que podem ser usados pelos modelos de personalização do [!DNL Target], consulte [Carregando Dados para os Algoritmos do Personalization de Destino](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md). |
| Gráfico de Classificação de atributo do modelo | O gráfico **Classificação de atributo de modelo** inclui os 10 principais atributos que foram mais importantes para a forma como o modelo de personalização [!DNL Target] decidiu qual conteúdo mostrar a cada visitante. A pontuação de importância mostra a importância de um atributo específico para os modelos de personalização nessa atividade, em relação aos 100 atributos principais. |

## Perguntas frequentes {#section_740910A52FA646B4AC9452F98C2F5719}

As seguintes perguntas se aplicam ao relatório de **[!UICONTROL Atributos importantes]**. Para perguntas que se aplicam a ambos os relatórios do **[!UICONTROL Personalization Insights]**, consulte [Perguntas frequentes](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions).

+++ Qual é a pontuação de importância do atributo no relatório de Atributos importantes?

A pontuação de importância na parte do relatório **Classificação de importância do atributo** mostra quais variáveis o algoritmo considerou mais importantes ao determinar como dividir todos os visitantes nos segmentos identificados. Uma pontuação percentual é atribuída a cada um dos 100 principais atributos usados pelo modelo.

+++

+++ Posso remover um atributo que não quero que o modelo use para treinamento?

Sim. A **[!UICONTROL API de Modelos]**, também chamada de API de Inclui na lista de bloqueios, permite que os usuários visualizem e gerenciem a lista de atributos (também chamados de recursos) usados em modelos de aprendizado de máquina de atividades de **[!UICONTROL Automated Personalization]** (AP) e **[!UICONTROL Direcionamento automático]** (AT). Para excluir um ou mais atributos de serem usados pelos modelos, use a API de modelos para adicionar esses atributos ao arquivo.

Para obter informações detalhadas, consulte [Visão geral da API de modelos](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api.html?lang=pt-BR){target=_blank}. Para usar a API para bloquear atributos, consulte [API de modelos](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api-overview.html?lang=pt-BR){target=_blank}.

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-important-attributes-report.md}}
