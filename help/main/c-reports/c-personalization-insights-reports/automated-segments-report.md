---
keywords: Direcionamento, relatórios de AP, relatórios de personalização automatizada, direcionamento automático, direcionamento automático, relatório de direcionamento automático, relatório de direcionamento automático, personalização, insights, segmentos automatizados, perguntas frequentes, perguntas frequentes
description: Saiba como diferentes segmentos definidos pelos modelos de personalização do Adobe [!DNL Target] respondem às ofertas/experiências na atividade ao exibir o relatório de Segmentos automatizados.
title: O que é o relatório de Segmentos automatizados?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=pt-BR#premium newtab=true" tooltip="Consulte o que está incluído no Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: d21517b7-770b-4618-9899-7ac4948c2a8b
TQID: 'https://experienceleague.adobe.com/ZC68Nd--YErTUrEfPs3GOVUsG03-QiTjos81TPRr2Yg'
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
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '1223'
ht-degree: 30%
---

# Relatório de [!UICONTROL Segmentos automatizados] {#automated-segments-report}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como acessar e interpretar o relatório de **[!UICONTROL Segmentos automatizados]**, que mostra como visitantes diferentes respondem às ofertas e experiências de uma atividade de AP ou AT.

>[!ENDSHADEBOX]

O relatório de **[!UICONTROL Segmentos automatizados]** é um dos dois relatórios do **[!UICONTROL Personalization Insights]** disponíveis para usuários das atividades de **[!UICONTROL Automated Personalization]** (AP) e **[!UICONTROL Direcionamento automático]** (AT). Visitantes diferentes respondem de forma diferente às ofertas e experiências na atividade de AP ou AT, e este relatório mostra como diferentes segmentos automatizados, definidos pelos modelos de personalização [!DNL Target], responderam a eles.

Para os requisitos que uma atividade deve atender para exibir o relatório, consulte [Considerações](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations).

## Acessar o relatório {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

Para acessar o relatório, siga as etapas em [Acessar os relatórios](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports) e clique no ícone **[!UICONTROL Segmentos automatizados]** ( ![Relatório de segmentos automatizados](/help/main/assets/icons/AutomatedSegment.svg) ). O relatório não estará disponível até pelo menos 15 dias após você ter ativado a atividade.

Os intervalos de datas disponíveis são 15 dias, 30 dias e 60 dias. Ao baixar o relatório no formato CSV, o download inclui segmentos automatizados adicionais, além dos principais segmentos incluídos na interface do, juntamente com a forma como esses segmentos são executados em relação às ofertas ou experiências.

## Interpretar o relatório

A tabela a seguir explica como interpretar o relatório e descreve seus elementos:

| Elemento | Detalhes |
|--- |--- |
| Painel lateral esquerdo | O painel lateral esquerdo lista até 100 dos maiores segmentos automatizados identificados pelos modelos de personalização [!DNL Target] para esta atividade. Um segmento automatizado se parece com um público-alvo, mas é definido pelos modelos de personalização [!DNL Target] e não pelo profissional de marketing. Cada segmento automatizado é composto de valores específicos (ou intervalos de valores), de atributos específicos.<br>Segmentos automatizados podem sobrepor. Os segmentos automatizados podem ser definidos por um, dois, três ou quatro atributos. Consulte os exemplos abaixo para obter mais detalhes.<br>Para saber mais sobre os modelos de personalização [!DNL Target], consulte [Algoritmo Random Forest](/help/main/c-activities/t-automated-personalization/algo-random-forest.md). Para saber mais sobre os atributos que os modelos usam para criar segmentos automatizados, consulte [Coleta de dados para os algoritmos de Personalization do Target](/help/main/c-activities/t-automated-personalization/ap-data.md). |
| Gráfico central | Os gráficos centrais mostram como o conteúdo da atividade foi executado para o segmento automatizado destacado. Ao clicar em segmentos diferentes no painel esquerdo, os gráficos centrais são atualizados. |
| Gráficos de pizza | Os gráficos de pizza na parte superior do painel central mostram o tamanho do segmento automatizado, bem como o número total de visitas personalizadas na atividade. As visitas personalizadas incluem apenas o tráfego para o qual o modelo de personalização [!DNL Target] selecionou a oferta ou experiência. Eles excluem o tráfego de controle, o tráfego distribuído pelo modelo vencedor global e o tráfego aleatório usado para continuar treinando os modelos. O tamanho do segmento se baseia somente em visitas personalizadas.<br>![Gráfico de pizza](/help/main/c-reports/assets/pie.png) |
| Gráfico de barras de dois eixos | O gráfico de barras de dois eixos inclui informações de visita e conversão por meio da oferta ou experiência para esse segmento automatizado específico. |
| Barra rosa | A barra rosa representa a taxa de conversão e usa o eixo inferior do gráfico. Você pode passar o mouse sobre a barra para obter mais informações. |
| Barra azul | A barra azul representa o número de visitas e usa o eixo superior do gráfico. Você pode passar o mouse sobre a barra para obter mais informações. |
| Linha pontilhada cinza | A linha pontilhada cinza representa a taxa de conversão para todas as visitas personalizadas na atividade, em todas as ofertas ou experiências e segmentos automatizados. |

### Exemplo 1 de segmento automatizado

Este segmento automatizado é definido com base em apenas um atributo. Os visitantes incluídos neste segmento automatizado viram esta atividade de AP em um dia de semana fora do horário normal de trabalho ou em um final de semana.

![Exemplo de relatório de Segmentos automatizados 1](/help/main/c-reports/assets/automated_segment_example_1.png)

### Exemplo 2 de segmento automatizado

Este segmento automatizado é definido com base em dois atributos. Os visitantes incluídos neste segmento automatizado que viram esta atividade de AP tinham menos de três visualizações de página em sua visita atual e estavam geograficamente localizados na Latitude 42,57 e 47,29 (aproximadamente entre New Hampshire/Oregon e Washington/Maine para uma empresa com sede nos EUA).

![Exemplo de relatório de Segmentos automatizados 2](/help/main/c-reports/assets/automated_segment_example_2.png)

## Perguntas frequentes

As seguintes perguntas se aplicam ao relatório de **[!UICONTROL Segmentos automatizados]**. Para perguntas que se aplicam a ambos os relatórios do **[!UICONTROL Personalization Insights]**, consulte [Perguntas frequentes](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions).

+++ O que é um segmento automatizado?

Um segmento automatizado se parece com um público-alvo, mas é definido pelos modelos de personalização [!DNL Target] e não pelo profissional de marketing.

Um segmento automatizado é composto de valores específicos (ou intervalos de valores), de atributos específicos. Veja os exemplos em [Interpretar o relatório](#interpret-the-report). Os segmentos automatizados não são mutuamente exclusivos: há sobreposição entre eles.

Para saber mais sobre o algoritmo de personalização Random Forest, que é a base para os modelos de personalização [!DNL Target], consulte [Algoritmo Random Forest](/help/main/c-activities/t-automated-personalization/algo-random-forest.md).

+++

+++ O que decide a ordem dos segmentos automatizados?

Uma pontuação é calculada para cada segmento, com base no seu tamanho e desempenho diferenciado no conteúdo da sua atividade. A combinação dessas entradas determina a ordem dos segmentos automatizados, para que segmentos maiores com diferenças maiores em como responderam ao conteúdo diferente apareçam mais perto do topo da lista de segmentos.

A ordem dos atributos em um cartão de segmento não se baseia em nenhuma lógica. A ordem dos cartões é baseada apenas na classificação descrita acima.

+++

+++ Por que todas as placas em uma experiência de AP multiplaca mostram a mesma taxa de conversão ao usar &quot;Qualquer placa clicada&quot;?

No **[!UICONTROL Automated Personalization]**, a otimização e os relatórios são avaliados no nível da experiência, não no nível de cartão ou componente individual. A métrica de sucesso **[!UICONTROL Qualquer cartão clicado]** registra uma conversão quando um visitante clica em pelo menos um cartão na experiência.

Como o clique é atribuído à experiência como um todo, todos os cartões nessa experiência podem exibir as mesmas contagens e taxas de conversão nos relatórios, incluindo **[!UICONTROL Segmentos automatizados]**. Este comportamento é esperado e reflete como o **[!UICONTROL Automated Personalization]** otimiza combinações de conteúdo em vez de cartões individuais.

+++

+++ Por que apenas algumas de minhas ofertas ou experiências são exibidas no relatório de Segmentos automatizados?

As atividades de AP e de AT criam um modelo por oferta (no caso de AP) e um modelo por experiência (no caso de AT). Essas atividades começam distribuindo o tráfego personalizado e criam seus **[!UICONTROL Insights de personalização]** com apenas dois modelos elaborados. Se você não vir todas as suas ofertas ou experiências no **[!UICONTROL Personalization Insights]**, é provável que os modelos não sejam criados para essas ofertas ou experiências específicas. Para verificar, exiba o relatório de **[!UICONTROL Resumo]** da sua atividade. Um ícone de relógio ao lado de uma oferta ou experiência indica que seu modelo ainda não foi criado.

+++

+++ Por que o tráfego total de visitantes no relatório de Segmentos automatizados não corresponde ao meu relatório de resumo de AP ou AT?

Os relatórios **[!UICONTROL Personalization Insights]** incluem apenas visitantes que viram uma parte do conteúdo selecionado pelos modelos de personalização [!DNL Target]. Eles não consideram o tráfego de controle ou o tráfego distribuído pelo modelo vencedor global. Esse tipo de tráfego é chamado de tráfego personalizado.

O relatório de resumo de desempenho em AP e AT inclui controle versus tráfego direcionado. O tráfego direcionado inclui o tráfego personalizado, bem como o distribuído usando o modelo vencedor global e algum tráfego distribuído aleatoriamente para continuar o aprendizado.

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-automated-segments-report.md}}
