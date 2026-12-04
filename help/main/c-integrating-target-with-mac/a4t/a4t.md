---
keywords: a4t;analytics;analytics for target;fonte de relatórios do analytics;adobe analytics como fonte derelatórios para o target;atjs;at.js;sdk da web da adobe experience platform;sdk da web da plataforma;sdk da plataforma
description: Use o [!DNL Analytics] for [!DNL Target] (A4T) para criar atividades baseadas em [!DNL Analytics] métricas de conversão e segmentos de público-alvo e use os relatórios do [!DNL Analytics] para examinar os resultados.
title: Introdução ao A4T
feature: Analytics for Target (A4T)
role: User, Admin
level: Beginner, Intermediate
exl-id: 5bb80b03-8209-4932-a838-0e11c5865133
TQID: 'https://experienceleague.adobe.com/KZaqBS6BDJwdXJ3x1ltBoRS6eeCr4POuSp9Bkhqt1-8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1113'
ht-degree: 17%
---
# Introdução ao A4T {#get-started-a4t}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba o que é o [!DNL Analytics for Target] (A4T), o que ele traz para o relatório de atividades, quais tipos de atividades oferecem suporte a ele e como os relatórios do A4T são exibidos no [!DNL Target].

>[!ENDSHADEBOX]

O [!DNL Adobe Analytics for Target] (A4T) é uma integração entre soluções que permite que as atividades do [!DNL Target] dependam de [!DNL Analytics] métricas de conversão e segmentos de público-alvo, além de permitir que os resultados sejam examinados nos relatórios do [!DNL Analytics]. Quando [!DNL Analytics] é a fonte de relatórios de uma atividade, os relatórios e a segmentação dessa atividade dependem totalmente da coleção de dados [!DNL Analytics].

## Visão Geral {#section_92B66069210C40DBA937790E8CC596CF}

A integração do [!DNL Analytics for Target] entre o [!DNL Analytics] e o [!DNL Target] fornece ferramentas de análise e economia de tempo para um programa de otimização.

O uso dos dados do [!DNL Analytics] em [!DNL Target] oferece três benefícios principais:

* Os profissionais de marketing podem aplicar [!DNL Analytics] métricas de sucesso ou segmentos de relatórios aos [!DNL Target] relatórios de atividades a qualquer momento, portanto, nem tudo precisa ser especificado antes da execução da atividade.
* Uma única fonte de dados remove a variação que ocorre quando os dados são coletados em dois sistemas separados.
* A implementação existente do [!DNL Analytics] coleta todos os dados necessários, portanto, as mboxes não precisam ser implementadas nas páginas apenas para coletar dados para os relatórios.

Todas as [!DNL Analytics] métricas, inclusive métricas personalizadas e calculadas, estão disponíveis em [!DNL Target] e no relatório **[!UICONTROL Atividades do Target]** em [!DNL Analytics]. A única exceção são as métricas calculadas para **[!UICONTROL Elevação e Confiança]**, que não são suportadas. Qualquer segmento disponível em [!DNL Analytics] também pode ser aplicado em ambas as soluções. Uma métrica ou um público-alvo pode ser aplicado ao relatório em [!DNL Target] após o início da atividade ou mesmo após sua conclusão.

Depois que o período de classificação passar, os dados serão exibidos nesses relatórios, aproximadamente uma hora depois de serem coletados no site. Todas as métricas, segmentos e valores nos relatórios são provenientes do conjunto de relatórios que foi selecionado quando a atividade foi configurada.

A implementação do A4T com a at.js e o [!DNL Adobe Experience Platform Web SDK] está descrita em [Analytics para [!DNL Target] implementação](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md).

## Considerações {#a4t-considerations}

Analise os seguintes pontos antes de usar o A4T como a fonte de relatórios de uma atividade:

* O uso de [!DNL Analytics] como fonte de relatórios para [!DNL Target] requer que o usuário e a empresa tenham acesso a [!DNL Analytics] e [!DNL Target]. Para obter qualquer solução, [contate o representante de conta](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB).
* A fonte de relatórios é definida para cada atividade. O [!DNL Target] continua a coletar dados para relatórios, de modo que os dados do [!DNL Target] permanecem disponíveis quando uma atividade se baseia em dados coletados pelo [!DNL Target].
* Cada atividade usa uma única fonte de relatórios. Não é possível coletar dados para a mesma atividade de ambas as fontes.
* Com o A4T, todas as métricas de sucesso disponíveis para uma atividade são [!DNL Analytics] métricas. No entanto, com a at.js, a métrica de meta pode ser baseada em uma chamada de mbox. Por exemplo, os recursos de rastreamento de cliques predefinidos do [!DNL Target] podem ser usados com o A4T, portanto, nenhum código de rastreamento de cliques do [!DNL Analytics] precisa ser implementado.
* Na interface do usuário do [!DNL Target], os relatórios de uma atividade do A4T exibem dados do [!DNL Analytics]. Por exemplo, a métrica **[!UICONTROL Visitante]** é a métrica [!DNL Analytics] **[!UICONTROL Visitante]**, não a métrica [!DNL Target] **[!UICONTROL Visitantes]**, que agora é chamada de **[!UICONTROL Participantes]**. Esta diferença é mais significativa para as métricas básicas de tráfego (**[!UICONTROL Visitantes]**, **[!UICONTROL Visitas]**, **[!UICONTROL Exibições de página]**) e para as métricas de conversão.
* As atividades [!DNL Target] existentes continuam a usar a coleta de dados [!DNL Target], e a habilitação do A4T não as afeta.
* Uma atividade do pode usar apenas uma métrica baseada em mbox com o A4T.
* Uma chamada de servidor para servidor de [!DNL Target] para [!DNL Analytics] envia as informações de atividade e experiência para [!DNL Analytics]. A integração não adiciona chamadas de servidor para [!DNL Target] ou [!DNL Analytics].

  Em algumas situações, a classificação de [!DNL Target] para [!DNL Analytics] falha, portanto, as atividades não mostram dados em [!DNL Analytics]. Para solução de problemas, consulte [Solução de problemas na integração do Analytics e do Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md). Para obter mais ajuda, [contate o Atendimento ao Cliente](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB).

## Tipos de atividades aceitas {#section_F487896214BF4803AF78C552EF1669AA}

A tabela a seguir lista os tipos de atividades que oferecem suporte ao A4T com o [!DNL Adobe Experience Platform Web SDK] ou o at.js:

| Tipo de atividade | Compatível com A4T | Notas |
|--- |--- |--- |
| [Atividade A/B com divisão manual de tráfego](/help/main/c-activities/t-test-ab/test-ab.md) | Sim |  |
| [Atividade A/B com alocação automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Sim | Consulte [Suporte do A4T para atividades de alocação automática e direcionamento automático](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md). |
| [Atividade A/B com direcionamento automático](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Sim | O suporte do A4T para atividades de Direcionamento automático está disponível para [!DNL Platform Web SDK] e at.js. |
| [Direcionamento de experiência (XT)](/help/main/c-activities/t-experience-target/experience-target.md) | Sim |  |
| [Teste multivariado (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Sim | O relatório **[!UICONTROL Contribuição de elementos]** requer uma métrica de meta baseada em mbox. Atualmente, o relatório **[!UICONTROL Contribuição de elementos]** não aceita métricas [!DNL Analytics]. |
| [Atividade de Automated Personalization (AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | Não |  |
| [Atividade do Recomendações](/help/main/c-recommendations/recommendations.md) | Sim |  |
| [Qualquer atividade usando uma oferta de redirecionamento](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md) | Sim |  |

Nem todos os tipos de atividade ainda oferecem suporte ao A4T, portanto, mantenha ou implemente as mboxes de conversão importantes, como a mbox `orderConfirmPage`.

## Exemplos de relatórios do A4T {#section_F0A43A1CB2F04E8282B909E4D7034361}

Os relatórios do A4T estão disponíveis no [!DNL Target] e também podem ser abertos no [!DNL Analytics].

Para exibir os relatórios do A4T em [!DNL Target], clique em **[!UICONTROL Atividades]**, clique em uma atividade que use [!DNL Analytics] como fonte de geração de relatórios e, em seguida, clique na guia **[!UICONTROL Relatórios]**.

>[!NOTE]
>
>A lista suspensa **[!UICONTROL Source de Relatórios]** na parte superior da página **[!UICONTROL Atividades]** exibe somente as atividades que usam o A4T.

Para alternar entre a **[!UICONTROL Exibição de Tabela]** e a **[!UICONTROL Exibição de Gráfico]** do relatório, clique no ícone correspondente na parte superior direita do relatório.

A ilustração a seguir mostra a **[!UICONTROL Visualização de gráfico]** de um relatório do A4T, com a lista suspensa **[!UICONTROL Métrica de relatório]** exibindo as [!DNL Analytics] métricas de meta disponíveis:

![Exibição em gráfico de um relatório do A4T com a lista suspensa de Métrica de relatório aberta na lista de métricas de meta do Analytics](assets/a4t_report_graph2.png)

A ilustração a seguir mostra a **[!UICONTROL Visualização de tabela]** de um relatório do A4T:

![Exibição em tabela de um relatório do A4T com as colunas Visitantes únicos, Taxa de conversão, Aumento e Confiança para cada experiência](assets/a4t_report_graph1.png)

Para exibir o relatório em [!DNL Analytics] em vez de [!DNL Target], clique em **[!UICONTROL Exibir no Analytics]** na parte superior do relatório.

## Tutorial de práticas recomendadas para análise {#section_3438E6E77A464424B717A4FD333B84B2}

O tutorial [Analytics &amp; Target: práticas recomendadas para análise](https://express.adobe.com/page/Lo3Spm4oBOvwF/), fornecido por [!DNL Adobe Experience League], aborda a análise de dados do A4T.

## Vídeos de treinamento

Os vídeos a seguir contêm mais informações sobre os conceitos desta página.

### Analytics for Adobe Target (A4T) (4:32) ![Selo de visão geral](/help/main/assets/overview.png)

Este vídeo explica como usar o [!DNL Analytics] como fonte de relatórios no [!DNL Target] para orientar a análise do programa de otimização. Abrange:

* O que é o A4T e por que usá-lo
* Como o A4T funciona
* Os pré-requisitos do A4T

>[!VIDEO](https://video.tv.adobe.com/v/17384)

### Integração do Analytics/Adobe Target (A4T) (40:33) ![Selo do tutorial](/help/main/assets/tutorial.png)

Este vídeo é uma gravação de &quot;[No expediente](/help/main/cmp-resources-and-contact-information.md#concept_58EA30379D3B48C4848BA2A8C464A5B7)&quot;, uma iniciativa da equipe de Atendimento ao cliente da Adobe. Abrange:

* Como configurar a integração e validar seu funcionamento
* Como funciona a integração
* Os relatórios ideais para usar no Analytics
* Respostas às perguntas comuns sobre o A4T

[Office Hours da integração do Analytics/Target (A4T)](https://helpx.adobe.com/br/customer-care-office-hours/target/analytics-target-A4T-integration.html)

>[!MORELIKETHIS]
>
>* Implementação do [Analytics for  [!DNL Target] &#x200B;](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md): contém informações de implementação da at.js e do SDK da Web da plataforma.
>* [Ofertas de redirecionamento - Perguntas frequentes sobre o A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)
>* [O que é o SDK da Web da Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=pt-BR): contém informações de visão geral sobre o SDK da Web da plataforma.
>* [Visão geral do Target](https://experienceleague.adobe.com/docs/experience-platform/edge/personalization/adobe-target/target-overview.html?lang=pt-BR): contém informações específicas do [!DNL Target] e [!DNL Platform Web SDK].

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t.md}}
