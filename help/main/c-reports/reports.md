---
keywords: relatórios;bloquear endereço ip;bloquear visitante do endereço ip;baixar relatórios;relatórios;reports;block ip address;block visitor from ip address;download reports;csv;reporting
description: Otimize suas atividades dominando os recursos de relatórios do [!DNL Adobe Target] para aprimorar a tomada de decisões e aumentar o ROI.
title: Como visualizar relatórios?
feature: Reports
role: User, Admin
level: Beginner
exl-id: c5710eb3-0c72-47f8-870d-df50453ecf08
TQID: 'https://experienceleague.adobe.com/aRp-t-Z-Hfu5O01RqfxnKyHHL2suM2ahkteDQJShGQI'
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '951'
ht-degree: 24%
---
# Introdução a relatórios

Os relatórios fornecem informações sobre o progresso e os resultados das atividades do [!DNL Adobe Target] que ajudam a tomar decisões baseadas em dados. Os dados dos relatórios podem ajudá-lo a decidir quando finalizar uma atividade, mostrar a experiência ou a oferta vencedora e fornecer os insights ou os aprendizados necessários para determinar as próximas ações.

## Exibir um relatório {#section_C4591A32F6D04C95A1AD5A377C27C28B}

1. Clique em **[!UICONTROL Atividades]** e depois clique na atividade desejada na lista.

   Se você tiver muitas atividades, clique no ícone Filtrar ( ![Ícone Filtrar](/help/main/assets/icons/Filter.svg) ) para filtrar a lista selecionando opções nas listas [!UICONTROL Tipo], [!UICONTROL Status], [!UICONTROL Source de Relatórios], [!UICONTROL Experience Composer], [!UICONTROL Tipo de Métricas], [!UICONTROL Método de Decisão] e [!UICONTROL Activity Source].

   Por exemplo, você poderia selecionar [!UICONTROL Teste A/B] e [!UICONTROL Direcionamento de experiência] da lista suspensa [!UICONTROL Tipo] e [!UICONTROL Em tempo real] da lista suspensa [!UICONTROL Status] para exibir apenas as atividades de [!UICONTROL Teste A/B] e [!UICONTROL Direcionamento de experiência] que estão em estado ativo.

   A ilustração a seguir mostra a lista suspensa [!UICONTROL Tipo] com dois tipos selecionados: [!UICONTROL Teste A/B] e [!UICONTROL Direcionamento de experiência]. Observe que os três tipos de testes A/B (Manual, [Alocação automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)e [Direcionamento automático](/help/main/c-activities/auto-target/auto-target-to-optimize.md)) são selecionados por padrão. Você pode desmarcar um ou mais tipos conforme necessário.

   ![Filtrar relatórios por tipo](/help/main/c-reports/assets/report-filters-refresh.png)

1. Clique na atividade desejada da lista para exibir sua página [!UICONTROL Visão geral].

1. Clique na guia **[!UICONTROL Relatórios]** no painel esquerdo.

   ![Relatório A/B](/help/main/c-reports/assets/reports-refresh.png)

   Cada relatório inclui uma legenda para ajudá-lo a entender o relatório.

   A legenda exibe as seguintes informações:

   * O status da atividade, incluindo o intervalo de datas quando a atividade for executada.
   * A [experiência vencedora projetada](/help/main/c-activities/automated-traffic-allocation/determine-winner.md) (se disponível).

   >[!NOTE]
   >
   >Os resultados da experiência são exibidos depois de, ao menos, um participante ter visto a experiência.

1. (Opcional) [Configure o relatório](/help/main/c-reports/c-report-settings/report-settings.md#concept_4BB6A7FDAB6F4806A632F9CD989B8BFA) clicando no ícone Configurações de Relatório ( ![ícone Configurações de Relatório](/help/main/assets/icons/Setting.svg) ).
1. (Opcional) Clique no ícone Baixar relatórios ( ![ícone Baixar relatórios](/help/main/assets/icons/Download.svg) ) para [baixar o relatório no formato CSV](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md) para análise no Excel e em outras ferramentas.

   As opções disponíveis são as seguintes:

   * [!UICONTROL Exportar relatório para CSV]
   * [!UICONTROL Exportar detalhes do pedido para CSV]

1. (Opcional) Clique nos ícones de **[!UICONTROL Exibição em Tabela]** ( ![Ícone de Exibição em Tabela](/help/main/assets/icons/Table.svg) ) e **[!UICONTROL Exibição em Gráfico]** ( ![Ícone de Exibição em Gráfico](/help/main/assets/icons/GraphTrend.svg) ) para alternar entre os formatos de relatório.

   Dependendo do tipo de relatório selecionado, outras exibições e relatórios podem estar disponíveis:

   | Tipo de relatório | Exibir |
   | --- | --- |
   | [[!UICONTROL Direcionamento automático]](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Clique nos ícones de **[!UICONTROL Segmentos automatizados]** ( ![Relatório de segmentos automatizados](/help/main/assets/icons/AutomatedSegment.svg) ) ou **[!UICONTROL Atributos importantes]** ( ![Ícone de Atributos importantes](/help/main/assets/icons/ViewList.svg) ).<ul><li>O relatório de [[!UICONTROL Segmentos automatizados]](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) mostra como visitantes diferentes respondem de forma diferente às ofertas e experiências na sua atividade do [!UICONTROL Automated Personalization] ou do [!UICONTROL Direcionamento automático]. Este relatório mostra como diferentes segmentos automatizados, definidos pelos modelos de personalização [!DNL Target], responderam às ofertas e experiências na atividade.</li><li>O relatório [[!UICONTROL Atributos Importantes]](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md) mostra como, em atividades diferentes, atributos distintos são mais (ou menos) importantes para a forma como o modelo decide personalizar. Este relatório mostra os principais atributos que influenciaram o modelo e sua importância relativa.</li></ul> |
   | [[!UICONTROL Automated Personalization]](/help/main/c-activities/t-automated-personalization/automated-personalization.md) (AP) | Além dos [[!UICONTROL relatórios de Resumo do Automated Personalization]](/help/main/c-reports/personalization-reports/reports-ap.md), você pode clicar nos ícones de **[!UICONTROL Segmentos automatizados]** ( ![relatório de Segmentos automatizados](/help/main/assets/icons/AutomatedSegment.svg) ) ou **[!UICONTROL Atributos importantes]** ( ![ícone de Atributos importantes](/help/main/assets/icons/ViewList.svg) ).<ul><li>O relatório de [[!UICONTROL Segmentos automatizados]](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) mostra como visitantes diferentes respondem de forma diferente às ofertas e experiências na sua atividade do [!UICONTROL Automated Personalization] ou do [!UICONTROL Direcionamento automático]. Este relatório mostra como diferentes segmentos automatizados, definidos pelos modelos de personalização [!DNL Target], responderam às ofertas e experiências na atividade.</li><li>O relatório [[!UICONTROL Atributos Importantes]](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md) mostra como, em atividades diferentes, atributos distintos são mais (ou menos) importantes para a forma como o modelo decide personalizar. Este relatório mostra os principais atributos que influenciaram o modelo e sua importância relativa.</li></ul> |
   | [[!UICONTROL Teste multivariado]](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) (MVT) | Além do relatório de [[!UICONTROL Desempenho da experiência]](/help/main/c-reports/multivariate-test-reports/experience-performance-report.md), você pode clicar no ícone de [[!UICONTROL Contribuição de localização]](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md) ( ![Contribuição de localização](/help/main/assets/icons/LocationContribution.svg) ) para que o relatório mostre a contribuição por localização. |

## Informações adicionais sobre relatórios para tipos de atividades específicas {#section_DFE037B9E1C345D3B3BDFCB3AC0359CA}

Além das informações gerais de relatórios neste tópico e seus subtópicos, informações adicionais específicas para os tipos de atividades individuais em outro tópico nesse guia:

| Tipo de atividade | Detalhes |
|--- |--- |
| [[!UICONTROL Teste A/B]](/help/main/c-activities/t-test-ab/test-ab.md) | Para compreender os aumentos e a confiança e as abordagens estatísticas usadas no [!DNL Target], consulte [Planejar um teste A/B](/help/main/c-activities/t-test-ab/sample-size-determination.md). |
| [Interpretar [!UICONTROL Alocação automática] relatórios](/help/main/c-activities/automated-traffic-allocation/determine-winner.md) | Interprete os resultados de uma atividade A/B de [!UICONTROL Alocação automática] examinando indicadores importantes, incluindo aumento e confiança, na interface do usuário [!DNL Target]. |
| [[!UICONTROL Direcionamento automático]](/help/main/c-activities/auto-target/auto-target-to-optimize.md) (AT) | Informações sobre o relatório de [!UICONTROL Resumo] das atividades de AT. Para obter mais informações, consulte [[!UICONTROL Relatório de Resumo do Direcionamento automático]](/help/main/c-reports/personalization-reports/auto-target-summary-report.md).<br>Informações sobre os dois relatórios do [!UICONTROL Personalization Insights] para atividades de AT e AP: [!UICONTROL Relatório de Segmentos automatizados] e relatório de [!UICONTROL Atributos importantes]. Para obter mais informações, consulte [Relatórios de insights de personalização](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md). |
| [[!UICONTROL Automated Personalization]](/help/main/c-activities/t-automated-personalization/automated-personalization.md) (AP) | Informações sobre os dois relatórios de [!UICONTROL Resumo do Automated Personalization] para atividades de AP: relatório de [!UICONTROL Nível de atividade] e relatório de [!UICONTROL Nível de oferta]. Para obter mais informações, consulte [Relatórios de Resumo do Automated Personalization](/help/main/c-reports/personalization-reports/reports-ap.md).<br>Informações sobre os dois relatórios [!UICONTROL Personalization Insights] para atividades de AT e AP: relatório de [!UICONTROL Segmentos automatizados] e relatório de [!UICONTROL Atributos importantes]. Para obter mais informações, consulte [Relatórios de insights de personalização](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md). |
| [[!UICONTROL Teste multivariado]](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) (MVT) | Informações sobre os dois relatórios para atividades do MVT: relatório de [!UICONTROL Desempenho da experiência] e relatório de [!UICONTROL Contribuição de localização]. Para obter mais informações, consulte [Relatório de desempenho da experiência](/help/main/c-reports/multivariate-test-reports/experience-performance-report.md) (MVT) e [Relatório de contribuição da localização](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md) (MVT). |
| [[!DNL Adobe Analytics] como Source de relatórios para Adobe Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) | Informações sobre o uso de [!DNL Adobe Analytics] como fonte de relatórios para [!DNL Target] (A4T). O A4T fornece acesso aos relatórios do [!DNL Analytics] para as atividades do [!DNL Target]. Para obter mais informações, consulte [Relatórios do Analytics para Target (A4T)](/help/main/c-reports/analytics-for-target-a4t-reporting.md). |
| [[!DNL Target] relatórios em [!DNL Adobe Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md) | Informações sobre a integração entre o [Adobe Customer Journey Analytics](https://experienceleague.adobe.com/pt-br/docs/customer-journey-analytics){target=_blank} e o [!DNL Target] que fornece ferramentas poderosas de análise e economia de tempo para o seu programa de otimização. |

## Bloquear dados de relatório de endereços IP especificados

Você pode bloquear a contagem de visitantes de endereços IP específicos nos relatórios. Essa opção é útil, por exemplo, para bloquear dados de relatórios de seus visitantes internos.

[Contate o Atendimento ao Cliente](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) para configurar filtros IP. Esta filtragem não se aplica ao usar o [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md#concept_7540C8C04259434AB6EE33B09F47A1DE) (A4T) como sua fonte de geração de relatórios.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-reports.md}}
