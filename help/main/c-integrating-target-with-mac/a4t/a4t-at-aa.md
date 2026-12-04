---
keywords: a4t;A4T;Analytics como origem de relatório do Target;analytics for target
description: Saiba como criar atividades de [!UICONTROL Alocação automática] e [!UICONTROL Direcionamento automático] em [!DNL Target] que usam [!DNL Analytics] como fonte de relatórios (A4T).
title: Suporte do A4T para atividades de [!UICONTROL Alocação automática] e [!UICONTROL Direcionamento automático]
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 3302f26d-c445-4779-8435-be142d5cea8c
TQID: 'https://experienceleague.adobe.com/VVbjMp7jYDyslZ8ubn8ntPufLK8nKGI9k3ZGh1DLWWs'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1372'
ht-degree: 4%
---
# Suporte do A4T para atividades de [!UICONTROL Alocação automática] e [!UICONTROL Direcionamento automático] {#a4t-auto-allocate-auto-target}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como configurar as atividades de **[!UICONTROL Alocação automática]** e **[!UICONTROL Direcionamento automático]** que usam [!DNL Analytics] como fonte de relatórios (A4T), quais métricas de meta são suportadas e quais limitações se aplicam.

>[!ENDSHADEBOX]

A integração [!DNL Adobe Target] para [!DNL Adobe Analytics], conhecida como [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T), oferece suporte às atividades de **[!UICONTROL Alocação automática]** e **[!UICONTROL Direcionamento automático]**. A integração A4T possibilita o seguinte:

* O recurso de bandit com vários braços do [Alocação automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) direciona o tráfego para experiências vencedoras.
* O algoritmo de aprendizado de máquina do conjunto [Direcionamento automático](/help/main/c-activities/auto-target/auto-target-to-optimize.md) escolhe a melhor experiência para cada visitante. O **[!UICONTROL Direcionamento automático]** escolhe a melhor experiência com base no perfil, comportamento e contexto de cada usuário, ao usar uma métrica de meta [!DNL Adobe Analytics] e os recursos de relatório e análise de [!DNL Adobe Analytics].

## Antes de começar {#before-you-begin}

O A4T deve ser [implementado para uso com atividades de Teste A/B e Direcionamento de experiência](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md). Quando `analyticsLogging = client_side` é usado, o valor `sessionId` também deve ser passado para [!DNL Analytics]. Para obter mais informações, consulte [Relatórios do Analytics for Target (A4T)](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html?lang=pt-BR){target=_blank}.

## Configurar a atividade {#set-up-activity}

As etapas a seguir criam uma atividade de **[!UICONTROL Alocação automática]** ou **[!UICONTROL Direcionamento automático]** que usa [!DNL Analytics] como fonte de relatórios.

1. Ao [criar uma atividade de **[!UICONTROL Teste A/B]**](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md), clique no controle **[!UICONTROL Alocação de tráfego]** na página **[!UICONTROL Direcionamento]** e escolha **[!UICONTROL Alocar Automaticamente para a melhor experiência]** ou **[!UICONTROL Direcionamento Automático para experiências personalizadas]** no painel direito.

   ![Configurações do Método de Alocação de Tráfego](/help/main/c-activities/assets/auto-target.png)

   Para obter mais informações sobre os métodos, consulte a [[!UICONTROL visão geral da Alocação automática]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) e a [visão geral do Direcionamento automático](/help/main/c-activities/auto-target/auto-target-to-optimize.md). Para obter instruções passo a passo, consulte [Criar uma atividade de Alocação automática](/help/main/c-activities/automated-traffic-allocation/create-auto-allocate-activity.md) e [Criar uma atividade de Direcionamento automático](/help/main/c-activities/auto-target/create-auto-target.md).

1. Na página **[!UICONTROL Metas e Configurações]**, selecione **[!UICONTROL Adobe Analytics]** para a **[!UICONTROL Source de Relatórios]** e, em seguida, selecione a empresa e o conjunto de relatórios que correspondem à meta de otimização.

   ![Seção de relatório do Source na página Metas e Configurações](/help/main/c-integrating-target-with-mac/a4t/assets/a4t-select.png)

1. Especifique o servidor de rastreamento e a sandbox.

1. Escolha uma métrica **[!UICONTROL Meta primária]**. Para os tipos de métricas, consulte [Métricas de meta compatíveis](#supported).

   * Para usar [!DNL Adobe Target] para especificar a meta de otimização, escolha **[!UICONTROL Conversão]**.
   * Para usar uma métrica [!DNL Analytics] como meta de otimização, escolha **[!UICONTROL Usar uma métrica do Analytics]** e selecione uma métrica de [!DNL Analytics]. Uma métrica de conversão [!DNL Analytics] pronta para uso ou um evento personalizado [!DNL Analytics] podem ser usados.

1. Salve e ative a atividade.

   A **[!UICONTROL Alocação automática]** usa a métrica selecionada para otimizar a atividade, direcionando os visitantes para a experiência que maximiza a métrica de meta. O **[!UICONTROL Direcionamento automático]** usa a métrica selecionada para otimizar a atividade, direcionando os visitantes para uma melhor experiência personalizada.

1. Use a guia **[!UICONTROL Relatórios]** para exibir os relatórios da atividade pelas métricas [!DNL Adobe Analytics] escolhidas. Clique em **[!UICONTROL Exibir no Analytics]** para analisar mais detalhadamente os dados e segmentar os dados do relatório.

## Métricas de meta compatíveis {#supported}

O **[!UICONTROL A4T]** para a **[!UICONTROL Alocação automática]** e o **[!UICONTROL Direcionamento automático]** permite qualquer um dos seguintes tipos de métricas como a métrica de meta principal para otimização:

* [!DNL Adobe Target] métricas de conversão
* [!DNL Adobe Analytics] métricas de conversão
* [!DNL Adobe Analytics] eventos personalizados

>[!NOTE]
>
>Depois que **[!UICONTROL Usar uma métrica do Analytics]** for selecionada, selecione **[!UICONTROL Maximizar taxa de conversão de visitante único]** para exibir as [!DNL Adobe Analytics] métricas de conversão disponíveis e **[!UICONTROL Maximizar valor de métrica por visitante]** para explorar [!DNL Adobe Analytics] eventos personalizados.

[!DNL Target] permite métricas baseadas em eventos binomiais ou em eventos contínuos quando o **[!UICONTROL A4T]** é usado para atividades de **[!UICONTROL Alocação automática]** e **[!UICONTROL Direcionamento automático]**.

| Tipo de métrica | Descrição | Exemplos |
|---|---|---|
| Métricas baseadas em eventos binomiais | Um evento binomial acontece ou não. Estes eventos também são referidos como Bernoulli, eventos binários ou discretos. | Um clique, uma conversão, uma ordem |
| Métricas baseadas em eventos contínuos | Essas métricas também são chamadas de métricas não binomiais ou não-Bernoulli. | Receita, número de produtos solicitados, duração da sessão, número de exibições de página na sessão |

### Métricas não suportadas {#unsupported-metrics}

>[!IMPORTANT]
>
>A partir da versão [!DNL Adobe Target Standard/Premium] 22.15.1 (8 e 9 de março de 2023), o [!DNL Target] continuará a oferecer suporte a atividades existentes com as métricas que agora não são compatíveis (listadas nas tabelas a seguir). Após 9 de setembro de 2023, essas métricas não serão mais suportadas nas atividades existentes e todas as atividades que usam métricas não suportadas serão descontinuadas, para forçar a migração de atividades existentes para o novo comportamento.

+++ Impacto nas atividades de [!UICONTROL Alocação automática]

| Nome da métrica | Não é mais compatível com: |
| --- | --- |
| **[!UICONTROL averagepagedepth]** | Taxa de conversão, maximizar valor da métrica |
| **[!UICONTROL averagetimespentonsite]** | Taxa de conversão, maximizar valor da métrica |
| **[!UICONTROL bouncerate]** | Taxa de conversão, maximizar valor da métrica |
| **[!UICONTROL rejeições]** | Taxa de conversão, maximizar valor da métrica |
| **[!UICONTROL entradas]** | Taxa de conversão, maximizar valor da métrica |
| **[!UICONTROL saídas]** | Taxa de conversão, maximizar valor da métrica |
| **[!UICONTROL visualizações de página]** | Maximizar valor de métrica |
| **[!UICONTROL recarregamentos]** | Maximizar valor de métrica |
| **[!UICONTROL visitantes]** | Taxa de conversão, maximizar valor da métrica |
| **[!UICONTROL visitas]** | Maximizar valor de métrica |

+++

+++ Impacto nas atividades de [!UICONTROL Direcionamento automático]

| Nome da métrica | Não é mais compatível com: |
| --- | --- |
| **[!UICONTROL cartremovals]** | Maximizar valor de métrica |
| **[!UICONTROL visualizações de página]** | Maximizar valor de métrica |
| **[!UICONTROL visitantes]** | Taxa de conversão, maximizar valor da métrica |
| **[!UICONTROL visitas]** | Maximizar valor de métrica |

+++

## Limitações e observações {#limitations}

Algumas limitações e observações se aplicam às atividades de **[!UICONTROL Alocação automática]** e **[!UICONTROL Direcionamento automático]**. Outras limitações e observações se aplicam a um tipo de atividade ou a outro.

### Alocação automática e Direcionamento automático {#both}

* Quando [!DNL Adobe Analytics] é a fonte de relatórios para **[!UICONTROL Alocação automática]** ou **[!UICONTROL Direcionamento automático]**, os relatórios devem ser sempre exibidos em [!DNL Analytics].
* A fonte de relatórios não pode ser alterada de [!DNL Analytics] para [!DNL Target], ou o inverso, após a ativação de uma atividade.
* Métricas calculadas não são suportadas como métricas de meta principal, mas o resultado pretendido geralmente pode ser alcançado selecionando um evento personalizado como a métrica de meta principal. Por exemplo, para otimizar para uma métrica como &quot;conclusões de formulário por visitante&quot;, selecione um evento personalizado que corresponda a &quot;conclusões de formulário&quot; como a métrica de meta principal. O [!DNL Target] normaliza automaticamente as métricas de conversão por visita para levar em conta a distribuição desigual do tráfego, de modo que uma métrica calculada não é necessária para executar a normalização.

### Alocação automática {#aa}

+++ Frequência do treinamento

**[!UICONTROL Alocação automática]** modelos continuam sendo treinados a cada hora, como de costume.

+++

+++ Modelos de atribuição

[!DNL Target] usa o modelo de atribuição padrão [!DNL Adobe Analytics] para atividades de **[!UICONTROL Alocação automática]** que usam o A4T.

+++

+++ Confiança

A fórmula de confiança usada pelas atividades de **[!UICONTROL Alocação Automática]** é diferente da fórmula mostrada por padrão no painel [!DNL Adobe Analytics] **[!UICONTROL A4T]**. [Conforme descrito aqui](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), a **[!UICONTROL Alocação automática]** usa intervalos de confiança mais conservadores do que as atividades **[!UICONTROL Teste A/B]** comuns. Esses níveis de confiança conservadores compensam avaliações repetidas (picos) nos dados. Como resultado, o relatório padrão em [!DNL Adobe Analytics] mostra intervalos de confiança mais estreitos do que os intervalos que o algoritmo **[!UICONTROL Alocação automática]** usa. A experiência que os algoritmos favorecem ainda pode ser determinada a partir da experiência que recebe mais visitantes únicos.

+++

+++ Status do vencedor

Atualmente, os emblemas [&quot;Ainda não há vencedor&quot; e &quot;Vencedor&quot;](/help/main/c-activities/automated-traffic-allocation/determine-winner.md) não estão disponíveis no painel **[!UICONTROL A4T]** em [!DNL Analysis Workspace]. Essas medalhas também não estão disponíveis quando o mesmo relatório é visualizado em [!DNL Target]. Um emblema de &quot;estrela&quot; vencedor mostrado em um relatório [!DNL Target] para uma atividade de **[!UICONTROL Alocação automática]** que usa o A4T deve ser ignorado. Este selo reflete cálculos de confiança regulares, não os cálculos que **[!UICONTROL Alocação automática]** usa.

+++

### Direcionamento automático {#at}

+++ Frequência do treinamento e atraso dos dados

Os modelos de **[!UICONTROL Direcionamento automático]** continuam a ser treinados a cada 24 horas, como de costume. No entanto, os dados do evento de conversão provenientes de [!DNL Analytics] são atrasados em seis a 24 horas adicionais. Como resultado, a distribuição do tráfego por [!DNL Target] rastreia os eventos mais recentes registrados em [!DNL Analytics]. Esse atraso tem o maior efeito nas primeiras 48 horas após uma atividade ser ativada inicialmente. Depois de cinco dias, o desempenho da atividade reflete mais o comportamento de conversão [!DNL Analytics].

Considere usar a **[!UICONTROL Alocação automática]** em vez do **[!UICONTROL Direcionamento automático]** para atividades de curta duração nas quais a maioria do tráfego ocorre nos primeiros cinco dias da atividade.

+++

+++ Duração da sessão

Quando [!DNL Analytics] é a fonte de dados para uma atividade de **[!UICONTROL Direcionamento automático]**, as sessões terminam após seis horas. As conversões que ocorrem após seis horas não são contadas.

Para obter mais informações, consulte [Modelos de atribuição e janelas de pesquisa](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/attribution/models.html?lang=pt-BR).

+++

## Tutoriais {#tutorials}

O [!DNL Adobe Analytics] **[!UICONTROL Analysis Workspace]** fornece recursos de análise abrangentes, mas são necessárias algumas modificações no painel **[!UICONTROL Analytics for Target]** padrão para interpretar corretamente as atividades de **[!UICONTROL Alocação automática]** e **[!UICONTROL Direcionamento automático]**. As modificações são necessárias devido às diferenças entre as atividades de experimentação (A/B manual e **[!UICONTROL Alocação automática]**) e as atividades de personalização (**[!UICONTROL Direcionamento automático]**). Cada um dos seguintes tutoriais aborda as modificações recomendadas para analisar as atividades no [!DNL Analysis Workspace].

| Tipo de atividade | Tutorial |
|---|---|
| **[!UICONTROL Alocação automática]** | [Como configurar relatórios do A4T no Analysis Workspace para atividades de Alocação automática](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-allocate-activities.html?lang=pt-BR){target=_blank} |
| **[!UICONTROL Direcionamento automático]** | [Como configurar relatórios do A4T no Analysis Workspace para atividades de Direcionamento automático](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-target-activities.html?lang=pt-BR){target=_blank} |

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t-at-aa.md}}
