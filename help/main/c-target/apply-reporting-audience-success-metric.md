---
keywords: Direcionamento, público-alvo, geração de relatórios, métrica de sucesso
description: Saiba como escolher uma métrica de sucesso no [!DNL Adobe Target] que qualifique o usuário para o público-alvo do relatório.
title: Posso aplicar um relatório de público-alvo a uma métrica de sucesso?
feature: Success Metrics
role: User
level: Intermediate
exl-id: 6b2f6669-6178-4da4-850d-8b1ce796a50d
TQID: 'https://experienceleague.adobe.com/n3iyCzlY5oDOrCEqvo6nO51PvknlySPCMasQZ0JfIEM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: eb2bfbe8-b0f3-4cc3-ae8d-af79179585eb
    internal-label: Success metrics
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '415'
ht-degree: 6%
---
# Aplicar um relatório de público-alvo a uma métrica de sucesso {#apply-reporting-audience}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como aplicar um público-alvo a uma métrica de sucesso, para que os relatórios mostrem dados desse público-alvo a partir do ponto escolhido da atividade.

>[!ENDSHADEBOX]

Para todas as atividades, a lista suspensa **[!UICONTROL Aplicado em]** aplica um público-alvo a uma métrica de sucesso, de modo que os números dos relatórios possam ser exibidos depois que a métrica for atingida e para ações subsequentes. Por exemplo, uma atividade é direcionada a todos os visitantes que entram pela página inicial e chegam à página de conversão. Para detalhar os visitantes que adicionaram mais de US$ 50 ao carrinho antes da conversão, aplique o público-alvo à métrica de sucesso alcançada nesse ponto.

![imagem de métrica_de_sucesso](assets/success_metric.png)

## Escolha onde o público-alvo se aplica {#applied-at}

A lista suspensa **[!UICONTROL Aplicado em]** possivelmente fornece três categorias. Cada categoria corresponde a uma mbox que o visitante deve ter alcançado.

| Categoria | O visitante deve ter alcançado |
| --- | --- |
| Quaisquer visitantes da atividade | Uma mbox na página de entrada da atividade |
| Somente visitantes que atingem uma determinada etapa na atividade | Uma mbox que define um ponto no meio da atividade |
| Somente visitantes que alcançam a conversão | A mbox de conversão no final da atividade |

>[!NOTE]
>
>[Métricas de sucesso](/help/main/c-activities/r-success-metrics/success-metrics.md#overview) só estarão disponíveis se estiverem configuradas para a atividade. Se nenhuma métrica de sucesso for definida, a lista suspensa mostrará apenas duas opções: **[!UICONTROL Entrada da campanha]** e **[!UICONTROL Conversão]**.

## Como o público filtra os dados {#how-it-filters}

As métricas são consideradas em sua ordem na definição da atividade, com a **[!UICONTROL Meta principal]** sendo a última. Somente as métricas de sucesso começando daquela à qual o público-alvo é aplicado mostram dados de relatórios segmentados pelo público-alvo. As métricas de sucesso que o precedem não são segmentadas pelo público-alvo e mostram todos os dados do visitante.

Por exemplo, considere uma atividade que tenha Métrica de sucesso1, Métrica de sucesso2, Métrica de sucesso3 e a Meta primária. Relatório de Público-alvo 1 está definido como &quot;Entrada&quot; e relatório de Público-alvo 2 está definido como Métrica de sucesso 2. Os públicos-alvo filtram os dados de relatório da seguinte maneira:

|  | Visitantes | Métrica de sucesso1 | Métrica de sucesso2 | Métrica de sucesso3 | Meta primária |
|---|---|---|---|---|---|
| Público1 | Aplicado | Aplicado | Aplicado | Aplicado | Aplicado |
| Público2 | Não aplicado | Não aplicado | Aplicado | Aplicado | Aplicado |

## Exibir segmentação em relatórios {#view-segmentation}

Para exibir a segmentação nos relatórios, selecione o público desejado na lista suspensa **[!UICONTROL Público]** no relatório de atividade.

![imagem de report_audience_dropdown](assets/reporting_audience_dropdown.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-apply-reporting-audience-success-metric.md}}
