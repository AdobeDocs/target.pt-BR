---
keywords: Direcionamento;filtro de público-alvo;públicos-alvo;filtro
description: Saiba como usar os filtros de público-alvo no [!DNL Adobe Target] para exibir dados de visitantes que compartilham características.
title: Filtros de público-alvo para relatórios
feature: Audiences
role: User
level: Intermediate
exl-id: af8dae97-4b10-4edb-a0e6-0d8daf2f0d22
TQID: https://experienceleague.adobe.com/7h16ay64Y1IVu2CbkEJny-rnGms80q8X7G6gOM1P900
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '503'
ht-degree: 15%
---
# Filtros de público-alvo para relatórios {#audience-filters}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como usar filtros de público-alvo para comparar o desempenho de experiências de grupos de visitantes específicos e quais diretrizes seguir ao configurá-los.

>[!ENDSHADEBOX]

Os filtros de público-alvo (ou públicos-alvo) em [!DNL Adobe Target] são grupos de visitantes que compartilham uma característica ou um conjunto de características específicas. Eles especificam os públicos-alvo usados para os relatórios, de modo que o desempenho de um público-alvo possa ser comparado ao tráfego geral. Por exemplo, eles mostram se os vencedores foram diferentes para as várias fontes de tráfego em comparação ao tráfego geral. Os filtros de público-alvo ajudam a descobrir públicos-alvo que possivelmente devem ser direcionados com conteúdo diferente, pois, em muitos casos, um vencedor não serve para todo o tráfego.

Por exemplo, os visitantes que chegam a uma página de um determinado mecanismo de pesquisa podem ser um público-alvo. Outros públicos-alvo podem ser baseados em gênero, idade, local, status de registro, histórico de compras ou praticamente qualquer outro detalhe que possa ser coletado sobre os visitantes. Os filtros de público-alvo dividem o tráfego do visitante e comparam o desempenho da experiência para cada segmento de tráfego.

## Diretrizes {#guidelines}

Ao planejar o uso de filtros de público-alvo para uma atividade, considere as seguintes diretrizes:

* **Os visitantes podem estar em vários públicos.** Se houver dois públicos-alvo configurados (por exemplo, &quot;novos visitantes&quot; e &quot;visitantes do Google&quot;) e uma pessoa atender a ambos os critérios, esse visitante será contado e rastreado em ambos os públicos-alvo. Como resultado, a soma dos visitantes nos públicos-alvo não corresponde ao número de visitantes em uma campanha.
* **Configure os públicos-alvo antes de iniciar a atividade.** Os dados de público-alvo não podem ser recuperados retroativamente. Quando os filtros de público-alvo não são configurados antes do início da atividade e são usados depois que a atividade é executada por algum tempo, os dados do tempo que já passou não são coletados.
* **Comece com dois a quatro públicos-alvo.** Concentre-se nas informações básicas como fonte de tráfego.
* **Renomeie os públicos-alvo conforme necessário.** Um público-alvo pode ser renomeado sem afetar os dados, para tornar o nome do público-alvo mais significativo para os resultados coletados, mesmo que a atividade esteja ativa.
* **Insira valores precisos.** Os valores de filtro de público-alvo diferenciam maiúsculas de minúsculas. Por exemplo, para um público-alvo que filtre por cidades, use uma condição &quot;OU&quot; para incluir possíveis variações de digitação e maiúsculas de minúsculas, como &quot;Vienna,&quot; &quot;vienna,&quot; &quot;viena&quot; e &quot;Viena&quot;.
* **Os públicos-alvo criados na lista [!UICONTROL Públicos-alvo] são reutilizáveis.** Os públicos-alvo criados como parte de uma atividade não podem ser reutilizados.

## Configurar e relatar públicos-alvo {#set-up-audiences}

A tabela a seguir lista as tarefas para configurar e relatar públicos-alvo, com as páginas que os descrevem:

| Tarefa | Tópico |
|--- |--- |
| Crie uma atividade ou teste apropriado. | [Atividades e testes](/help/main/c-intro/target-key-concepts.md) |
| Crie públicos-alvo, se necessário. | [Criar um público-alvo](/help/main/c-target/c-audiences/create-audience.md) |
| Combine vários públicos-alvo, se necessário. | [Combinar vários públicos-alvos](/help/main/c-target/combining-multiple-audiences.md) |
| Aplique os públicos-alvo na página Metas e configurações da atividade. | Teste A/B, Direcionamento de Experiência e Teste Multivariado: [Metas e Configurações](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#ab-goals-and-settings)<br>Automated Personalization: [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>Recommendations: [Configurações de atividade do Recommendations](/help/main/c-recommendations/t-create-recs-activity/recs-activity-settings.md)<br>Configurações da atividade: [Configurações da atividade](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_DCBDC354261F420EBD4B43EA34947BAC) |
| Visualize relatórios com informações sobre os filtros de público. | [Configurações do relatório](/help/main/c-reports/c-report-settings/report-settings.md) |

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-managing-audience-filters.md}}
