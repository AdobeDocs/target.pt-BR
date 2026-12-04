---
keywords: Direcionamento;relatórios de AP;relatórios de personalização automatizada;relatório de nível de atividade;relatório de nível de oferta;relatório de detalhes da oferta;perguntas frequentes
description: Saiba como interpretar o relatório de resumo do Automated Personalization no Adobe Target. Você pode alternar para os relatórios de Segmentos automatizados e Atributos importantes a partir desse relatório.
title: Como usar os relatórios de resumo do Automated Personalization?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=pt-BR#premium newtab=true" tooltip="Consulte o que está incluído no Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: 2708eba4-72d5-4e6b-b01b-d27de03463b2
TQID: 'https://experienceleague.adobe.com/Gj9Jo0NHnSxGE4BpvFbd0SudYjbkP4yrV3GFHWHNPjw'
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
source-wordcount: '758'
ht-degree: 7%
---
# Relatórios de resumo de Automated Personalization {#ap-summary-reports}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como exibir e interpretar os relatórios resumidos de **[!UICONTROL Nível de Atividade]** e **[!UICONTROL Nível de Oferta]** de uma atividade de **[!UICONTROL Automated Personalization]**.

>[!ENDSHADEBOX]

Relatórios de resumo especializados estão disponíveis para usuários de atividades de **[!UICONTROL Automated Personalization]** em [!DNL Adobe Target]. Eles comparam o desempenho do algoritmo de personalização com o conteúdo disponibilizado aleatoriamente, no nível da atividade e no nível de cada oferta.

>[!NOTE]
>
>O **[!UICONTROL Automated Personalization]** está disponível como parte da solução [!DNL Target Premium]. Ela não está incluída no [!DNL Target Standard] sem uma [licença do Target Premium](/help/main/c-intro/intro.md#premium).

## Exibir os relatórios

Os relatórios estão disponíveis na guia **[!UICONTROL Relatórios]** da atividade.

1. Acesse o menu **[!UICONTROL Atividades]** e selecione a atividade **[!UICONTROL Automated Personalization]** desejada na lista.

1. Acesse o menu **[!UICONTROL Relatórios]**.

1. (Opcional) Clique no ícone **[!UICONTROL Download]** ( ![Ícone de download](/help/main/assets/icons/Download.svg) ) para baixar a exibição de resumo (por exemplo, a comparação de Controle e Tráfego direcionado), detalhado por todas as métricas de sucesso disponíveis.

**[!UICONTROL Personalização automatizada]** fornece os relatórios a seguir:

| Relatório | Detalhes |
|--- |--- |
| **[!UICONTROL Nível de atividade]** | Consulte [Relatório de nível de atividade](#section_6F72FC5C790B4492B3DCECBFFA971337). |
| **[!UICONTROL Nível da oferta]** | Consulte [Relatório de nível de oferta](#section_CAA6409879E349C6906E2BE8156D87A1). |
| **[!UICONTROL Segmentos automatizados]** | Consulte [relatórios do Personalization Insights](#personalization-insights-reports). |
| **[!UICONTROL Atributos importantes]** | Consulte [relatórios do Personalization Insights](#personalization-insights-reports). |

Os ícones que abrem os relatórios estão destacados na seguinte ilustração:

![Relate a barra de ferramentas de uma atividade do Automated Personalization com os ícones de exibição realçados](/help/main/c-reports/assets/summary-report-ap.png)

## Relatório de nível de atividade {#section_6F72FC5C790B4492B3DCECBFFA971337}

O relatório de **[!UICONTROL Nível de Atividade]** compara o desempenho agregado de um algoritmo **[!UICONTROL Automated Personalization]** com o do conteúdo disponibilizado aleatoriamente (controle).

As regras padrão da interpretação de resultados do teste A/B ainda são aplicáveis, incluindo incentivo, confiança, tendência, duração e assim por diante. Para obter mais informações sobre como interpretar resultados, consulte [Cálculos estatísticos em testes A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

## Relatório de nível de oferta {#section_CAA6409879E349C6906E2BE8156D87A1}

O relatório **[!UICONTROL Nível de Oferta]** para a experiência Random Forest compara o desempenho de cada oferta aplicada por algoritmo com a mesma oferta entregue aleatoriamente (Controle). Por esse motivo, não compare as ofertas entre si nessa visualização.

Clique no algoritmo da experiência (Random Forest ou controle) para exibir o relatório **[!UICONTROL Nível de oferta]**. Os ícones a seguir indicam o estado do modelo de algoritmo:

| Ícone | Significado |
|--- |--- |
| Relógio | O modelo de algoritmo ainda está sendo criado. |
| Marca de seleção | O algoritmo de base foi estabelecido. |

As ofertas podem ser exibidas em [grupos de relatórios](/help/main/c-activities/t-automated-personalization/offer-reporting-groups-in-automated-personalization.md), e esses grupos de relatórios podem ser recolhidos e expandidos. Clique em **[!UICONTROL Controle]** ou **[!UICONTROL Direcionado]** na tabela para exibir as informações acumuladas por grupo de relatórios, em vez de por oferta.

## Relatórios de insights de personalização {#personalization-insights-reports}

Os ícones **[!UICONTROL Segmentos automatizados]** e **[!UICONTROL Atributos importantes]** abrem os dois relatórios do **[!UICONTROL Personalization Insights]**. O relatório de **[!UICONTROL Segmentos automatizados]** mostra como os segmentos automatizados definidos pelos modelos de personalização [!DNL Target] responderam às ofertas e experiências na atividade. O relatório de **[!UICONTROL Atributos Importantes]** mostra os atributos principais que influenciaram o modelo e sua importância relativa. Para obter mais informações, consulte o [relatório de Segmentos automatizados](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) e o [relatório de atributos importantes](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md).

## Diferenças entre os dados de Nível de atividade e Nível de oferta

Os dados dos dois relatórios são diferentes, pois cada relatório conta um elemento diferente.

### Relatório de nível de atividade

As visitas registradas no relatório de **[!UICONTROL Nível de atividade]** são o número de visitas à experiência (ou experiências) de controle versus o tráfego &quot;direcionado&quot;. O tráfego direcionado inclui uma combinação de tráfego de exploração e tráfego personalizado.

### Relatório de nível de oferta

As impressões registradas no relatório **[!UICONTROL Nível da oferta]** são o número de impressões de cada oferta. Em uma atividade com mais de um local, o número total de visitas registradas no relatório **[!UICONTROL Nível de oferta]** em todos os grupos de relatórios é, portanto, igual ao número de visitas registradas para tráfego de Controle ou Direcionado no relatório **[!UICONTROL Nível de atividade]**, multiplicado pelo número total de locais na atividade.

As impressões do conteúdo padrão que ocorrem em locais onde o conteúdo padrão era uma opção disponível são registradas no grupo de ofertas &quot;Conteúdo padrão&quot;. As impressões das ofertas que não foram atribuídas a um grupo de relatórios são registradas no grupo de ofertas &quot;Desagrupado&quot;.

>[!NOTE]
>
>O número de impressões registradas no relatório **[!UICONTROL Nível de oferta]** pode não ser um múltiplo inteiro exato do número de visitas registradas no relatório **[!UICONTROL Nível de atividade]**. Isso se deve a pequenas discrepâncias que ocorrem na captura do tráfego de dados de relatórios pela Internet (a taxa de discrepância típica é inferior a 5%). O número de impressões também não é um múltiplo exato quando o número de locais disponíveis na atividade é alterado após a ativação da atividade.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-reports-ap.md}}
