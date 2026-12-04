---
keywords: perguntas frequentes; perguntas frequentes; analytics for target; a4T; configuração de atividades
description: Encontre respostas para perguntas sobre a configuração de atividades ao usar o Analytics for [!DNL Target] (A4T). O A4T habilita os relatórios do Analytics para [!DNL Target] atividades.
title: Configurações de atividade - Perguntas frequentes sobre o A4T
feature: Analytics for Target (A4T)
role: User, Admin
level: Intermediate
exl-id: 8a8cdbb9-89f6-4e4a-a53e-8f33adab4d61
TQID: 'https://experienceleague.adobe.com/y4pSMxqYoXPMyrkG7ZW9XuJP-R2iVaH2OqhcXn02Vs8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '641'
ht-degree: 9%
---
# Configurações de atividade - Perguntas frequentes sobre o A4T {#a4t-faq-activity-setup}

>[!BEGINSHADEBOX]

**Nesta página:** saiba mais sobre as respostas às perguntas frequentes sobre a configuração da atividade, a fonte de relatórios e as métricas de meta quando [!DNL Analytics] é usado como fonte de relatórios para [!DNL Target] (A4T).

>[!ENDSHADEBOX]

Esta página responde perguntas frequentes sobre a configuração da atividade e sobre o uso do [!DNL Adobe Analytics] como fonte de relatórios do [!DNL Adobe Target] (A4T).

## Tipos de atividade, nomes e metas

+++ Tipos de atividade que oferecem suporte ao Analytics como fonte de relatórios (A4T)

Para obter uma lista completa, consulte &quot;Tipos de atividade suportados&quot; no [Adobe Analytics como a Fonte de relatórios do Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md#get-started-a4t).

+++

+++ Mesmo nome de atividade para duas atividades de espaços de trabalho separados

Não use o mesmo nome de atividade para duas atividades de [espaços de trabalho](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) separados que estejam usando o relatório A4T.

Embora haja suporte para isso quando [!DNL Target] for a fonte de relatórios, não há suporte para o uso do mesmo nome de atividade para duas atividades quando **[!UICONTROL Analytics for Target]** for a fonte de relatórios.

+++

+++ Configurações avançadas não acessíveis para métricas de meta

Para atividades que usam [!DNL Analytics] como fonte de relatórios (A4T), a métrica de meta usa as configurações **[!UICONTROL Incrementar contagem e manter usuário na atividade]** e **[!UICONTROL Em todas as impressões]**. Estas configurações são *não* configuráveis.

Para obter mais informações, consulte &quot;Configurações avançadas não acessíveis para métricas de meta&quot; em [Definições de métrica - Perguntas frequentes sobre o A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md).

+++

## Fonte de geração de relatórios e dados

+++ O Analytics não pode ser selecionado como fonte de relatórios quando uma atividade é criada

As opções de **[!UICONTROL Configurações de Relatórios]** podem ser alteradas em **[!UICONTROL Administração]**.

1. Em [!DNL Target], clique em **[!UICONTROL Administração]**.

1. Na solução **[!UICONTROL Experience Cloud usada para a lista suspensa de]** relatórios, clique em **[!UICONTROL Selecionar por atividade]**.

   ![imagem select-per-activity](assets/select-per-activity.png)

A lista suspensa **[!UICONTROL Source de Relatórios]** é então habilitada na tela **[!UICONTROL Metas e Configurações]** para criar e editar atividades.

Para sempre usar [!DNL Analytics] como fonte de relatórios, selecione **[!UICONTROL Adobe Analytics]** na lista suspensa em **[!UICONTROL Administração]**.

+++

+++ Não há dados entrando para uma atividade que acabou de ser criada

Quando uma atividade é criada, [!DNL Target] envia um arquivo de classificação para [!DNL Analytics]. Embora [!DNL Analytics] esteja capturando e processando os dados, ele não mostra isso nos relatórios até que o arquivo de classificação tenha sido atualizado. Esse processo pode levar de 24 a 72 horas para ser concluído. Se os dados ainda não aparecerem após 72 horas, [contate o Atendimento ao Cliente](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

Quando a data de lançamento de uma atividade é conhecida, ela pode ser criada com alguns dias de antecedência e as classificações são enviadas quando a atividade é salva. Dessa forma, os dados aparecem nos relatórios logo no início. Observe que leva de 45 a 90 minutos para que os dados sejam processados no [!DNL Analytics].

+++

## Direcionamento automático e alocação automática

+++ Visitantes que alternam entre experiências direcionadas e de controle em uma atividade de Direcionamento automático que usa o A4T

O seguinte é verdadeiro supondo que visitorId não seja alterado para um visitante entre visitas.

Se a porcentagem de alocação de tráfego for ajustada no meio da atividade, é possível que um visitante se mova entre experiências direcionadas e de controle.

Se as porcentagens não forem ajustadas no meio da atividade, um visitante que vê inicialmente o controle é sempre enviado para o controle. Um visitante que é enviado para experiências direcionadas é sempre enviado para experiências direcionadas.

* Depois de estar no &quot;intervalo&quot; de tráfego direcionado, o visitante pode ser enviado para uma experiência diferente de visita para visita se os modelos de aprendizado de máquina determinarem que uma experiência diferente é relevante para a nova visita.
* Depois de ser atribuído ao &quot;bucket&quot; de controle de tráfego, um visitante sempre vê a mesma experiência, pois a atribuição de experiência se baseia em um hash pseudo-aleatório determinístico do visitorId do visitante.

+++

+++ Métrica Binomial do Analytics com um segmento como meta de otimização em uma atividade de Alocação automática

Uma métrica [!DNL Analytics] com um segmento aplicado não pode ser usada como meta de otimização em uma atividade de **[!UICONTROL Alocação automática]**. Como solução alternativa, defina um Evento personalizado que atinja o mesmo objetivo e use-o como a métrica de meta de otimização.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-activity-setup.md}}
