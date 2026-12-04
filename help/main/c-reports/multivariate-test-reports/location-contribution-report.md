---
keywords: mvt, teste multivariado, relatório de contribuição da localização
description: Saiba como usar o relatório de Contribuição de localização para atividades de [!UICONTROL Direcionamento de experiência] do Adobe [!DNL Target] que mostram o desempenho de cada elemento e cada oferta.
title: Como faço para usar o relatório de [!UICONTROL Contribuição de localização] para atividades de [!UICONTROL Teste multivariado]?
feature: Reports
role: User
level: Intermediate
exl-id: 2fb7d2b3-d981-44fd-9bb2-021903605a09
TQID: 'https://experienceleague.adobe.com/oS9GtjO8wG2bcAWQWj3IWtwAgtfGHnHMYwPd-8u0zjc'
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
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '370'
ht-degree: 10%
---
# Relatório de [!UICONTROL Contribuição de localização] (MVT) {#location-contribution-report}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como ler o relatório de **[!UICONTROL Contribuição de localização]** de um teste multivariado, incluindo sua tabela de elementos e sua tabela de ofertas.

>[!ENDSHADEBOX]

O relatório **[!UICONTROL Contribuição de localização]** mostra o desempenho de cada elemento e cada oferta de uma atividade de teste multivariado (MVT). A parte superior do relatório mostra a métrica, as datas de início e término e o público-alvo usado no relatório. Você pode alterar qualquer um desses fatores.

Para exibir o relatório, clique no ícone de **[!UICONTROL Contribuição de localização]** ( ![Contribuição de localização](/help/main/assets/icons/LocationContribution.svg) ) na guia **[!UICONTROL Relatórios]** da atividade. Para os outros modos de exibição e relatórios, consulte [Exibir um relatório](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).

## Considerações

Lembre-se das seguintes informações ao trabalhar com o relatório de **[!UICONTROL Contribuição de localização]**:

* O público-alvo e o seletor de métrica estarão disponíveis somente se [!DNL Analytics] for usado como fonte de relatórios (A4T).
* Os dados do relatório são obtidos do back-end do [!DNL Target], mesmo que a atividade esteja configurada para usar o **[!UICONTROL Analytics como a fonte de relatórios]** (A4T).
* Os dados do relatório são obtidos para o ambiente de &quot;Produção&quot;, mesmo se um ambiente padrão diferente for definido no nível de conta [!DNL Target].

## Tabelas de relatório

O relatório de **[!UICONTROL Contribuição de localização]** inclui duas tabelas.

### Tabela de elementos

A primeira tabela mostra a influência relativa de cada elemento. Ele mostra quais dos elementos em que você adicionou ofertas resultam no maior número de conversões.

![Relatório de contribuição de localização com o gráfico de influência e a tabela de elementos](/help/main/c-reports/assets/locationcontributiontop.png)

### Tabela de ofertas

A segunda tabela fornece um relatório de nível de oferta. Ele mostra a taxa de conversão, o aumento e a confiança de cada oferta em cada elemento. Essa tabela ajuda a determinar quais ofertas são as mais bem-sucedidas. A segunda coluna mostra os valores da métrica selecionada (métricas de taxa de conversão, RPV, AOV, pedidos ou envolvimento) para a oferta e uma padronização.

![Relatório de contribuição de localização com a tabela de ofertas](/help/main/c-reports/assets/locationcontributionbottom.png)

## Vídeo de treinamento: Criar um teste MVT

Este vídeo demonstra como criar um teste multivariado usando o fluxo de trabalho guiado de três etapas do [!DNL Target]. O relatório de **[!UICONTROL Contribuição de localização]** é descrito a partir de 8:45.

>[!VIDEO](https://video.tv.adobe.com/v/30985?captions=por_br)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-multivariate-test-reports-location-contribution-report.md}}
