---
keywords: Direcionamento, relatórios de AP, relatórios de personalização automatizada, direcionamento automático, direcionamento automático, relatório do direcionamento automático, relatório de direcionamento automático, personalização, insights, segmentos automatizados, perguntas frequentes, perguntas frequentes, atributos importantes
description: Saiba como usar os relatórios especializados para atividades de Automated Personalization (AP) e Direcionamento automático (AT) - Segmentos automatizados e atributos importantes.
title: Como usar os relatórios do Personalization Insights?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=pt-BR#premium newtab=true" tooltip="Consulte o que está incluído no Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: 89295d95-f179-4277-ae63-453350e1bba8
TQID: 'https://experienceleague.adobe.com/qDaIhyfV-m3oHJArqg8TKMAe-k5QwjEUjGzhZrPSTEI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
subfeature_v2:
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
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
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '2045'
ht-degree: 19%
---

# Introdução aos relatórios do [!UICONTROL Personalization Insights] {#get-started-personalization-insights}

>[!BEGINSHADEBOX]

**Nesta página:** saiba o que os **[!UICONTROL Personalization Insights]** relatórios mostram, quando estão disponíveis, como acessá-los e como interpretar os atributos exibidos.

>[!ENDSHADEBOX]

Dois relatórios especializados estão disponíveis para usuários de atividades de **[!UICONTROL Automated Personalization]** (AP) e **[!UICONTROL Direcionamento automático]** (AT): o relatório [**[!UICONTROL Segmentos automatizados &#x200B;]**](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) e o relatório [**[!UICONTROL Atributos importantes]**](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md). Juntos, eles fornecem mais informações sobre como os modelos de personalização do [!DNL Target] por trás de suas atividades de AP e AT personalizam o tráfego de visitantes. O [algoritmo Random Forest](/help/main/c-activities/t-automated-personalization/algo-random-forest.md) é a base para esses modelos.

Dois relatórios do **[!UICONTROL Personalization Insights]** estão disponíveis:

| Relatório | Detalhes |
|--- |--- |
| **[!UICONTROL Segmentos automatizados]** | Visitantes diferentes respondem de forma distinta às ofertas e experiências na atividade de AP ou AT. Este relatório mostra como diferentes segmentos automatizados, definidos pelos modelos de personalização [!DNL Target], responderam às ofertas e experiências na atividade. |
| **[!UICONTROL Atributos importantes]** | Em atividades diferentes, atributos distintos são mais ou menos importantes para a forma como o modelo decide personalizar. Este relatório mostra os principais atributos que influenciaram o modelo e sua importância relativa. |

Os relatórios explicam como os modelos de personalização [!DNL Target] decidiram enviar qual visitante para qual parte do conteúdo. Por isso, elas refletem apenas um subsegmento de todo o tráfego distribuído pela atividade de AP ou AT: o tráfego que usou o modelo de personalização. Os relatórios não consideram o tráfego de controle ou o tráfego distribuído pelo modelo vencedor global.

## Considerações

Considere o seguinte ao usar os **[!UICONTROL relatórios do Personalization Insights]**:

* As atividades de AP e AT estão disponíveis como parte da [[!DNL Target Premium] solução](/help/main/c-intro/intro.md#premium). Não estão incluídos com o [!DNL Target Standard] sem uma licença do [!DNL Target Premium].

* Os relatórios do **[!UICONTROL Personalization Insights]** estão disponíveis apenas para atividades de AP e AT configuradas da seguinte forma:

  * [!DNL Target] relatórios > **[!UICONTROL Conversão]**

    Por exemplo:

    ![Relatórios de público alvo > Conversão](/help/main/c-reports/assets/conversion.png)

  * [!DNL Analytics] relatórios > [!DNL Conversion]

    Por exemplo:

    ![Relatórios Analíticos > Conversão](/help/main/c-reports/assets/analytics-reporting-conversion.png)

  * [!DNL Analytics] relatórios > **[!UICONTROL Usar uma métrica do Analytics]** > **[!UICONTROL Maximizar o Índice de Conversão de Visitas]**

    Por exemplo:

    ![Usar uma métrica do Analytics > Maximizar taxa de conversão de visitas](/help/main/c-reports/assets/maximize-visit-conversion-rate.png)

* As atividades em que a meta de otimização foi alterada para a conversão da receita após a atividade já estar ativa também não são compatíveis.

* Os relatórios do **[!UICONTROL Personalization Insights]** só estarão disponíveis se a **[!UICONTROL Meta primária]** for selecionada na lista suspensa **[!UICONTROL Métrica de relatório]**.

* Há suporte para os relatórios do **[!UICONTROL Personalization Insights]** somente no [ambiente padrão](/help/main/administrating-target/hosts.md).

* Os relatórios do **[!UICONTROL Personalization Insights]** são gerados apenas para atividades que estão no status **[!UICONTROL Live]** e foram ativadas e receberam tráfego por pelo menos 15 dias.

## Acessar os relatórios {#access-the-reports}

Ambos os relatórios estão disponíveis na guia **[!UICONTROL Relatórios]** da atividade, 15 dias após a ativação.

1. Clique em **[!UICONTROL Atividades]** e clique na atividade desejada do [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview) ou do [Direcionamento automático](/help/main/c-activities/auto-target/auto-target-to-optimize.md) da lista.

   Para filtrar uma longa lista de atividades, consulte [Exibir um relatório](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).

1. Clique em **[!UICONTROL Relatórios]**.

   ![Relatórios de público alvo > Conversão](/help/main/c-reports/assets/personalize_report.png)

1. O relatório do [Resumo do Automated Personalization](/help/main/c-reports/personalization-reports/reports-ap.md) ou do [Resumo do Direcionamento automático](/help/main/c-reports/personalization-reports/auto-target-summary-report.md) é exibido e fornece informações sobre o desempenho de suas atividades, representado pelo primeiro ícone da tela. Os dois ícones adicionais representam os dois relatórios do **[!UICONTROL Personalization Insights]**: **[!UICONTROL Segmentos automatizados]** ( ![relatório de Segmentos automatizados](/help/main/assets/icons/AutomatedSegment.svg) ) e **[!UICONTROL Atributos importantes]** ( ![ícone de Atributos importantes](/help/main/assets/icons/ViewList.svg) ). **[!UICONTROL Direcionamento automático]** tem um ícone de gráfico adicional para a exibição gráfica do relatório de **[!UICONTROL Resumo]**.

   >[!IMPORTANT]
   >
   >Os relatórios do **[!UICONTROL Personalization Insights]** não estarão disponíveis até pelo menos 15 dias após você ter ativado a sua atividade. Durante esse período inicial, não é possível acessar os relatórios ou clicar em seus ícones. Após 15 dias, os relatórios ficam disponíveis, supondo que haja tráfego personalizado suficiente na atividade.

   ![Relatórios de público alvo > Conversão](/help/main/c-reports/assets/personalize_report_2.png)

1. Após 15 dias da ativação da atividade, clique no ícone do relatório que deseja exibir.

1. Selecione o intervalo de datas desejado.

   Ao contrário do relatório de **[!UICONTROL Resumo]** (relatórios de desempenho), o **[!UICONTROL Personalization Insights]** está disponível apenas para intervalos de datas fixos, que você pode acessar na lista suspensa **[!UICONTROL Intervalo de datas predefinido]**. Esses intervalos de datas fixos permitem que os **[!UICONTROL Insights de personalização]** usem um intervalo de dados grande o suficiente para reduzir a probabilidade de obter insights de um padrão de curta duração na atividade.

   Você pode escolher duas configurações para o seu intervalo de datas: a **Data final** e a **Duração**. A data de **Início** está esmaecida porque ela é alterada automaticamente com base nas suas seleções de data final e duração.

1. Revise os dados do relatório.

1. (Opcional) Clique no ícone **[!UICONTROL Baixar]** ( ![Ícone Baixar](/help/main/assets/icons/Download.svg) ) para [baixar o relatório no formato CSV](/help/main/c-reports/c-report-settings/report-settings.md#report-toolbar) para análise no Excel e em outras ferramentas.

   O relatório na interface do usuário contém informações selecionadas, enquanto o download do CSV contém detalhes adicionais. Os detalhes de cada relatório são descritos em sua própria página.

## Interpretar atributos em [!UICONTROL Personalization Insights] {#section_B5C45E723EC941BDA2A7A642EEB30E4D}

Há dois tipos de atributos representados nos relatórios do **[!UICONTROL Personalization Insights]** que são usados nos seus modelos de AP ou AT:

* **Atributos coletados automaticamente pelo Target:** [!DNL Target] usa um conjunto de dados básico para criar seus algoritmos de personalização em atividades de AP e AT que são refletidas no **[!UICONTROL Personalization Insights]**. Consulte [Coleta de dados para algoritmos Personalization do Target](/help/main/c-activities/t-automated-personalization/ap-data.md) para obter os tipos de dados, atributos de exemplo e sua convenção de nomenclatura do **[!UICONTROL Personalization Insights]**. Embora esses atributos sejam considerados, os modelos de uma atividade individual podem não usar todos eles no modelo final.
* **Atributos passados para o Destino:** Consulte [Carregando Dados para os Algoritmos Personalization de Destino](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md).

O [!DNL Target] fornece várias maneiras de enviar dados adicionais para enriquecer o conjunto de dados base usado para criar seus algoritmos de personalização em atividades de AP e AT:

| Tipo de dados | Descrição | Convenção de nomenclatura do tipo de dados |
|--- |--- |--- |
| Atributos de perfil, incluindo scripts de perfil, API de atualização do perfil e atributos de perfil na página | Qualquer informação que você decidiu incluir no perfil de usuário [!DNL Target].<br>Essas informações podem vir de scripts de perfil, de informações carregadas usando a API de atualização de perfil ou de parâmetros de perfil na mbox contendo o prefixo &quot;perfil&quot;. | `Custom - Profile - [parameter name]` |
| Parâmetros da página (também chamados de &quot;parâmetros de mbox&quot;) | Pares de nomes/valores passados diretamente pelo código de página, que não são armazenados no perfil do visitante para uso futuro. | `Custom - Mbox Parameter - [parameter name]` |
| Atributos do cliente | Os atributos do cliente permitem que você carregue os dados de perfil do visitante via FTP à Experience Cloud. Após carregado, você pode usar os dados em [!DNL Adobe Analytics] e [!DNL Adobe Target]. | `Custom - Customer Attributes - [parameter name]` |
| Públicos-alvo compartilhados ([!DNL Adobe Audience Manager] ou [!DNL Adobe Analytics]) | Públicos criados por meio de [!DNL Adobe Audience Manager] ou [!DNL Adobe Analytics] e compartilhados com [!DNL Target]. | `Custom - Experience Cloud Segment - [segment name]` |
| Públicos compartilhados ([!DNL Adobe Experience Platform]/[!DNL Real-time CDP]) | Públicos criados por meio de [!DNL Adobe Experience Platform]/[!DNL Real-time CDP] e compartilhados com [!DNL Target] via Destinos. | `Custom - Adobe Experience Platform Segment - [segment name]` |
| Atributos Compartilhados ([!DNL Adobe Experience Platform]/[!DNL Real-time CDP]) | Atributos criados por meio de [!DNL Adobe Experience Platform]/[!DNL Real-time CDP] e compartilhados com [!DNL Target] via Destinos. Este recurso atualmente está no Beta. | `Custom - Adobe Experience Platform Attribute - [attribute name]` |
| Públicos-alvo/segmentos do relatório na atividade | Públicos definidos na atividade de AP ou AT durante a configuração em &quot;Metas e métricas&quot;. | `Custom - Reporting Segment - [segment name]` |

## Perguntas frequentes

As perguntas a seguir se aplicam aos dois relatórios do **[!UICONTROL Personalization Insights]**.

+++ Por que os relatórios do Personalization Insights ainda não estão disponíveis para a minha atividade?

Há vários motivos pelos quais os **[!UICONTROL Personalization Insights]** relatórios podem ainda não estar disponíveis para a sua atividade:

* Menos de 15 dias se passaram desde que você ativou a atividade.
* Sua atividade não teve tráfego suficiente durante o intervalo de tempo especificado. Após 15 dias, os relatórios estarão disponíveis se houver [tráfego personalizado suficiente](/help/main/c-activities/auto-target/auto-target-to-optimize.md#section_BA4D83BE40F14A96BE7CBC7C7CF2A8FB) na atividade para criar os modelos de personalização.
* Sua atividade tem uma meta de otimização de receita. No momento, os **[!UICONTROL Insights de personalização]** estão disponíveis apenas para atividades com meta de otimização de conversão. A Adobe adicionará suporte para atividades com meta de otimização de receita em uma versão futura.

+++

+++ O que é um atributo?

Um atributo é a informação sobre um visitante ou sua visita específica que os algoritmos de personalização usam para saber como personalizar o tráfego. Por exemplo, um atributo pode ser o tipo de navegador, o local ou a hora da visita.

Para obter mais informações sobre quais atributos o [!DNL Target] usa em seus modelos de personalização, consulte [Coleta de dados para os algoritmos de personalização do Target](/help/main/c-activities/t-automated-personalization/ap-data.md). Para obter mais informações sobre como carregar novos atributos no [!DNL Target] para usar em seus modelos de personalização, consulte [Métodos para obter dados no Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=pt-BR){target=_blank}.

+++

+++ As informações nos relatórios são as mesmas que no download do CSV?

Não, o relatório da interface do usuário contém informações selecionadas. O download do CSV contém detalhes adicionais. O download do relatório de **[!UICONTROL Segmentos automatizados]** inclui segmentos automatizados adicionais, além dos principais segmentos incluídos na interface do usuário, juntamente com a forma como esses segmentos são executados em relação às ofertas ou experiências. O download do relatório de **[!UICONTROL Atributos importantes]** inclui os 100 principais atributos de visitante e sua importância relativa, enquanto a interface do usuário inclui apenas os 10 principais atributos de visitante.

+++

+++ Posso ver o Personalization Insights para um intervalo de datas personalizado?

Não. Os relatórios do **[!UICONTROL Personalization Insights]** (os **[!UICONTROL Segmentos automatizados]** e os **[!UICONTROL Atributos importantes]**) estão disponíveis apenas para intervalos de datas fixos. Esses intervalos de datas fixos permitem que os **[!UICONTROL Insights de personalização]** usem um intervalo de dados grande o suficiente para reduzir a probabilidade de obter insights de um padrão de curta duração na atividade. É possível selecionar essas durações para qualquer data final, em que há dados suficientes na atividade para atender à duração.

+++

+++ Como o Personalization Insights é criado?

**[!UICONTROL Os Insights de personalização são criados usando uma técnica de patente pendente da Adobe chamada MAGIX (Model Agnostic Globally Interpretable Explanations).]** Você pode saber mais sobre o MAGIX no paper publicado pela equipe de pesquisa da Adobe no [site do arXiv.org](https://arxiv.org/abs/1706.07160).

+++

+++ Por que as ofertas ou experiências com uma taxa de conversão mais baixa recebem mais tráfego para um determinado segmento automatizado?

Há vários motivos possíveis pelos quais você pode ver mais visitas para uma oferta ou experiência de conversão mais baixa em um segmento automatizado:

* Um pequeno número de visualizações para algumas ou todas as ofertas ou experiências de um determinado segmento automatizado.
* Atividades de volume inferior nas quais determinadas ofertas ou experiências não têm modelos criados.
* Atividades de volume inferior nas quais foram criados modelos para algumas ofertas ou experiências antes do que para outras. Por exemplo, suponha que um modelo adicional tenha sido criado no dia 22 e você esteja analisando os dados dos dias 10 a 24.
* Regras de direcionamento em uma oferta específica que limitam quais visitantes podem ver quais ofertas ou experiências.
* Não há intervalos de confiança no relatório de insight. No entanto, se os índices de conversão estiverem próximos o suficiente, o modelo poderá fornecer tráfego para que seja maior no valor do ponto, mas não serão números estatisticamente diferentes.

Cada indivíduo é distribuído com base em seu perfil total. No entanto, os relatórios do **[!UICONTROL Personalization Insights]** generalizam esse comportamento para torná-lo mais interpretável por um humano. Como resultado, os segmentos não são mutuamente exclusivos, o que pode fazer com que segmentos individuais exibam esse tipo de comportamento, pois uma mesma pessoa pode aparecer em vários segmentos.

+++

+++ Como posso usar as informações no Personalization Insights?

* Descubra novos públicos-alvo para o target: se você vir um segmento automatizado específico com bom desempenho, poderá considerar a criação de um público-alvo para reutilizar esse segmento em outros relatórios.
* Teste a hipótese do tipo de visitante que responde a cada uma de suas experiências.
* Derive o insight sobre qual conteúdo funcionou para qual tipo de visitante: quais ofertas foram responsáveis por um aumento em quais visitantes.
* Identifique o conteúdo com baixo desempenho.
* Entenda quais atributos foram mais importantes para a forma como o modelo aprendeu.
* Veja quais atributos são usados nos modelos de personalização e qual a importância deles.
* Identifique oportunidades para pontos de dados adicionais que você pode passar para o [!DNL Target] para informar ainda mais sua personalização.

+++

+++ Por quanto tempo os dados para modelos de Automated Personalization (AP) e Direcionamento automático persistem?

Os modelos **[!UICONTROL Automated Personalization]** (AP) e **[!UICONTROL Direcionamento automático]** são treinados nos últimos 45 dias de comportamento do usuário (perfis de usuário, eventos de impressão e eventos de conversão) para a atividade.

Os modelos de AP e AT mantêm o comportamento do usuário, registros de treinamento e dados de decisão do modelo por 90 dias para produzir relatórios de **[!UICONTROL Insights]**. Após 90 dias, os registros de treinamento e as decisões do modelo são descartados. Os modelos de AP e AT também mantêm experiência agregada e dados de impressão e conversão no nível da oferta para fins de relatório por dois anos. Esses dados são somente dados de nível agregado e não contêm dados de perfil de nível individual.

+++

## Vídeo de treinamento: usar os relatórios do Personalization Insights ![Selo do tutorial](/help/main/assets/tutorial.png)

>[!VIDEO](https://video.tv.adobe.com/v/30851?captions=por_br)

Para obter mais informações, consulte [Uso dos Relatórios do Personalization Insights no Adobe Target](https://helpx.adobe.com/target/kt/using/personalization-insights-report-feature-video-use.html).

## Blogs do Adobe

* Parte 1: [Tirando o mistério da mágica do Personalization movido por IA](https://theblog.adobe.com/taking-mystery-magic-ai-driven-personalization-part-1/)
* Parte 2: [Uma prévia da cortina de IA para o Personalization no Adobe Target](https://theblog.adobe.com/a-peek-behind-the-curtain-of-ai-for-personalization-in-adobe-target/)
* Parte 3: [MAGIX — a solução para o problema da caixa preta do Personalization orientado por IA](https://theblog.adobe.com/magix-the-solution-to-the-black-box-issue-of-ai-driven-personalization/)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-personalization-insights-reports.md}}
