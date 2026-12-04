---
keywords: relatórios;direcionamento automático;direcionamento automático;relatório;reports;auto-target;auto target;AT;report
description: Saiba como interpretar o relatório de Resumo do direcionamento automático no Adobe Target. Você pode alternar para os relatórios de Segmentos automatizados e Atributos importantes a partir desse relatório.
title: Como faço para usar o relatório de resumo do direcionamento automático?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=pt-BR#premium newtab=true" tooltip="Consulte o que está incluído no Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: 098fcc0e-8e17-4898-ab2f-ec74472562ff
TQID: 'https://experienceleague.adobe.com/de9ST0undYRSL-BMmwEhvbU7PsfHgYieNAWY-qsQ-Z8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '699'
ht-degree: 5%
---
# [!UICONTROL Relatório de Resumo do direcionamento automático] {#auto-target-summary-report}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como exibir e interpretar o relatório **[!UICONTROL Resumo do Direcionamento automático]**, que compara o desempenho de experiências personalizadas e disponibilizadas aleatoriamente.

>[!ENDSHADEBOX]

O relatório **[!UICONTROL Resumo do Direcionamento automático]** mostra como o algoritmo de personalização de uma atividade **[!UICONTROL Direcionamento automático]** é executado em comparação com as experiências disponibilizadas aleatoriamente. Ele ajuda a avaliar os resultados da atividade em [!DNL Adobe Target].

>[!NOTE]
>
>O **[!UICONTROL Direcionamento automático]** está disponível como parte da solução [!DNL Target Premium]. Ela não está incluída no [!DNL Target Standard] sem uma [licença do Target Premium](/help/main/c-intro/intro.md#premium).

## Exibir o relatório

O relatório está disponível na guia **[!UICONTROL Relatórios]** da atividade.

1. Na página **[!UICONTROL Atividades]**, clique na atividade **[!UICONTROL Direcionamento automático]** desejada. Para filtrar uma longa lista de atividades, consulte [Exibir um relatório](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).
1. Clique na guia **[!UICONTROL Relatórios]** e clique no ícone do modo de exibição que você deseja exibir:

   | Ícone | Relatório |
   |--- |--- |
   | **[!UICONTROL Modo de Exibição de Tabela]** ( ![ícone do Modo de Exibição de Tabela](/help/main/assets/icons/Table.svg) ) | O relatório como uma tabela. Consulte [Exibição de tabela](#table-view). |
   | **[!UICONTROL Exibição em gráfico]** ( ![ícone de Exibição em gráfico](/help/main/assets/icons/GraphTrend.svg) ) | O relatório como um gráfico. Consulte [Exibição em gráfico](#graph-view). |
   | **[!UICONTROL Segmentos automatizados]** ( ![relatório de Segmentos automatizados](/help/main/assets/icons/AutomatedSegment.svg) ) | O [**[!UICONTROL relatório de Segmentos automatizados &#x200B;]**](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md). |
   | **[!UICONTROL Atributos importantes]** ( ![ícone de Atributos importantes](/help/main/assets/icons/ViewList.svg) ) | O relatório [**[!UICONTROL Atributos Importantes &#x200B;]**](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md). |

## Exibição em tabela {#table-view}

As seções a seguir fornecem dicas e considerações para interpretar a **[!UICONTROL Exibição de tabela]** de um relatório de **[!UICONTROL Direcionamento automático]**.

### Linhas e colunas da tabela

As linhas da tabela ajudam você a entender o desempenho da atividade:

* As duas primeiras linhas mostram os resultados de um teste A/B entre os visitantes que foram atribuídos ao controle (ou seja, experiências disponibilizadas aleatoriamente) e os visitantes que foram atribuídos ao algoritmo de personalização. Essas informações medem o desempenho do algoritmo de personalização em comparação com o controle disponibilizado aleatoriamente.
* As linhas restantes mostram resultados em nível de experiência. Para cada experiência, eles comparam a resposta média dos visitantes que receberam essa experiência como um controle disponibilizado aleatoriamente com a resposta média dos visitantes que receberam a experiência pelo algoritmo de personalização.

As colunas da tabela mostram o número de visitas, a taxa de conversão, o nível médio de aumento e confiança e a confiança. Para obter mais informações, consulte [Cálculos estatísticos em testes A/B](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

### Ícones de modelo

Um ícone de verificação verde ao lado de uma experiência indica que um modelo personalizado de aprendizado de máquina foi gerado para essa experiência. Um ícone de relógio indica que não foi fornecido tráfego suficiente para construir o modelo.

O modelo é criado por experiência, de modo que algumas experiências podem exibir uma verificação verde e outras um ícone de relógio. Nesse caso, o tráfego adicional é enviado para as experiências com modelos não construídos, para acelerar a criação de modelos para todas as experiências. Pelo menos duas experiências devem ter modelos criados (verificação verde) para que a personalização comece.

### Interpretar o aumento

* Comparar o índice de conversão da experiência A com o da experiência B não é a comparação correta no **[!UICONTROL Direcionamento automático]**. A questão é se a experiência A tem melhor desempenho quando é disponibilizada de forma inteligente do que quando é disponibilizada de forma aleatória (em outras palavras, em vez do controle). Tenha cuidado ao interpretar o aumento de experiências individuais, pois o algoritmo de personalização tenta otimizar a métrica de sucesso em toda a atividade, não em cada experiência individual.
* Experiências com o aumento mais alto podem ser entendidas como tendo a maior diferenciação dentro da população. Ou seja, o algoritmo encontrou um segmento que prefere mais essa experiência específica.

## Exibição em gráfico {#graph-view}

Use as duas listas suspensas do gráfico para escolher as métricas desejadas, a metodologia de contagem e muito mais. Para obter mais informações, consulte [Introdução às configurações de relatório](/help/main/c-reports/c-report-settings/report-settings.md).

## Relatórios de insights de personalização

Os ícones **[!UICONTROL Segmentos automatizados]** e **[!UICONTROL Atributos importantes]** abrem os dois relatórios do **[!UICONTROL Personalization Insights]**. O relatório de **[!UICONTROL Segmentos automatizados]** mostra como os segmentos automatizados definidos pelos modelos de personalização [!DNL Target] responderam às ofertas e experiências na atividade. O relatório de **[!UICONTROL Atributos Importantes]** mostra os atributos principais que influenciaram o modelo e sua importância relativa. Para obter mais informações, consulte [relatórios do Personalization Insights](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md).

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-auto-target-summary-report.md}}
