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
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '285'
ht-degree: 35%
---
# Relatório de [!UICONTROL Contribuição de localização] (MVT)

O relatório de [!UICONTROL Contribuição de localização] mostra o desempenho de cada elemento e cada oferta.

A parte superior do relatório mostra a métrica, as datas inicial e final e o público-alvo usado no relatório. Você pode alterar qualquer um desses fatores.

>[!NOTE]
>
>Lembre-se das seguintes informações ao trabalhar com o relatório de [!UICONTROL Contribuição de localização]:
>
>* O público-alvo e o seletor de métrica estarão disponíveis somente se [!DNL Analytics] for usado como fonte de relatórios (A4T).
>
>* Os dados do relatório de [!UICONTROL Contribuição de localização] são obtidos do back-end do [!DNL Target] mesmo se a atividade estiver configurada para usar o [!UICONTROL Analytics como a fonte de relatórios] (A4T).
>
>* Os dados do relatório [!UICONTROL Contribuição de localização] são obtidos para o ambiente &quot;Produção&quot; mesmo se um ambiente padrão diferente for definido no nível de conta [!DNL Target].

O relatório de [!UICONTROL Contribuição de localização] inclui duas tabelas.

A primeira tabela mostra a influência relativa de cada elemento. Esta tabela mostra qual dos elementos em que você adicionou ofertas está resultando no maior número de conversões.

A segunda tabela fornece um relatório de nível de oferta. Ela mostra o índice de conversão, levantamento e confiança para cada oferta em cada elemento. Essa tabela ajuda a determinar quais ofertas são as mais bem-sucedidas. A segunda coluna mostra os valores para a métrica selecionada (índice de conversão, RPV, AOV, pedidos ou métricas de envolvimento) da oferta e uma padronização.

## Vídeo de treinamento: Criar um teste MVT

Este vídeo demonstra como criar um teste multivariado usando o fluxo de trabalho guiado de três etapas do [!DNL Target]. O relatório de Contribuição da localização é descrito no começo às 08:45.

>[!VIDEO](https://video.tv.adobe.com/v/30985?captions=por_br)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-multivariate-test-reports-location-contribution-report.md}}
