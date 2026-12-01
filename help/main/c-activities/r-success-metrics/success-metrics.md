---
keywords: Direcionamento;sucesso;métrica de conversão;métrica de pontuação da página;métricas de exibições de página;métricas de receita;métrica de tempo no site;valor estimado;configurações avançadas;métricas de sucesso;configurações avançadas;dependência;dependente;Incrementar contagem e manter usuário em atividade;Incrementar contagem, liberar usuário, & permitir reentrada;incrementar contagem, liberar usuário, & impedir de reentrada
description: Saiba mais sobre as métricas de sucesso que ajudam você a determinar o sucesso de uma atividade. As métricas de sucesso incluem Conversão, Receita, Visualizações de página, Pontuação personalizada e Tempo no site.
title: O que são métricas de sucesso?
feature: Success Metrics
role: User
level: Beginner, Intermediate
exl-id: 38d5314d-4950-4106-a058-0d221faf5a24
TQID: 'https://experienceleague.adobe.com/utsuikYtBrKHv0bbdIu1KmlFyjXMgoC-2yaOP3-QJr8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: eb2bfbe8-b0f3-4cc3-ae8d-af79179585eb
    internal-label: Success metrics
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '1507'
ht-degree: 16%
---
# [!UICONTROL Métricas de sucesso] {#success-metrics}

>[!BEGINSHADEBOX]

**Nesta página:** saiba mais sobre as métricas de sucesso disponíveis no [!DNL Adobe Target] (Conversão, Receita e Participação), como criar métricas personalizadas e como as configurações avançadas alteram a maneira como uma métrica é contada.

>[!ENDSHADEBOX]

As métricas de sucesso do [!DNL Adobe Target] são indicadores-chave que ajudam a medir o desempenho de suas atividades. Essas métricas capturam resultados comerciais importantes, como conversões, receita por visitante e envolvimento do cliente, permitindo avaliar o impacto de experiências ou ofertas específicas.

Por exemplo, você pode rastrear se uma nova promoção aumenta a receita por visitante ou leva a mais itens adicionados aos carrinhos de compras. As métricas de sucesso também ajudam a identificar problemas nos fluxos de usuário, como registro, finalização ou processos de compra, enquanto fornecem insights sobre o comportamento geral do visitante.

* [Métricas de sucesso disponíveis](#overview): conversão, receita e envolvimento
* [Métricas de sucesso personalizadas](#custom-metrics)
* [Configurações avançadas](#section_7CE95A2FA8F5438E936C365A6D43BC5B): dependências, o que acontece após uma meta e como a contagem é incrementada

## Métricas de sucesso disponíveis {#overview}

No [!DNL Target], as métricas de sucesso são pré-configuradas com as configurações recomendadas para garantir relatórios precisos e rastreamento eficaz.

Por padrão, os eventos de conversão usam a configuração **[!UICONTROL Aumentar contagem e manter o usuário na atividade].** Essa configuração significa que cada visitante é contado como uma conversão apenas uma vez. Nenhuma conversão repetida é contada. Esses visitantes continuam vendo o conteúdo da atividade durante toda a sessão.

Para métricas de receita que usam a mesma configuração, somente a primeira ordem de um visitante registra detalhes da ordem. Embora pedidos subsequentes aumentem a contagem de conversão, eles não contribuem para métricas baseadas em receita, como **[!UICONTROL Receita por visitante (RPV)]**, **[!UICONTROL Valor médio de pedido (AOV)]** ou [!DNL Total Sales]. Esses pedidos adicionais também são excluídos do relatório **[!UICONTROL Detalhes do pedido]**.

>[!NOTE]
>
>Para atividades que usam o [Analytics como fonte de relatórios](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T), a métrica de meta sempre usa as configurações &quot;**[!UICONTROL Incrementar contagem e manter usuário na atividade]**&quot; e &quot;**[!UICONTROL Em todas as impressões]**&quot;. Estas configurações são *não* configuráveis.

As seguintes métricas de sucesso podem ser configuradas na seção **[!UICONTROL Configurações de relatórios]** da página **[!UICONTROL Configurações da atividade]**, na etapa **[!UICONTROL Metas e configurações]**.

| Métrica de Sucesso | Abordagem de medida | Definição |
|--- |--- |--- |
| **[!UICONTROL Conversão]** | Com base em conversão | A conversão é quando um visitante executa uma ação no site definida por você, como <ul><li>Visualizou uma página</li><li>Visualizou uma mbox</li><li>Clicou em um elemento</li></ul>Uma conversão pode ser contada uma vez por visitante ou cada vez que um visitante conclui uma conversão. |
| **[!UICONTROL Receita]** | Com base em conversão | A receita gerada pela visita. Você pode escolher apenas uma métrica de receita, com base em uma mbox visualizada. A exibição de receita (RPV, AOV, Vendas Totais ou Pedidos) está selecionada na seção **[!UICONTROL Relatórios]**, e não durante a configuração da atividade. Consulte [Alternar entre exibições de relatórios de receita](#revenue-views). |
| **[!UICONTROL Participação]** | Com base no engajamento | Engajamento gerado pela visita. Você pode escolher entre as seguintes métricas de envolvimento:<ul><li>**[!UICONTROL Exibições de página]**: cada visita única é contada como uma conversão.</li><li>**[!UICONTROL Pontuação personalizada]**: pontuação agregada com base no valor atribuído às páginas visitadas no site, a partir do momento em que o visitante exibe a primeira solicitação de [!DNL Target] da atividade. Consulte [Pontuação de captura](/help/main/c-activities/r-success-metrics/capture-score.md).</li><li>**[!DNL Time on Site]**: Tempo gasto na visita (em segundos) a partir do momento em que o visitante visualiza a primeira solicitação [!DNL Target] de exibição da atividade até o carregamento da página final com uma solicitação na sessão.</li></ul> |

Para métricas baseadas em participação (diferente de métricas baseadas em conversão e baseadas em receita), os visitantes devem se requalificar para a atividade em cada visita para incrementar a contagem dessa sessão. A métrica associada começa a incrementar após a requalificação e interrompe no final de cada sessão do visitante. Uma sessão é finalizada depois de 30 minutos de inatividade. Portanto, você não vê os resultados imediatamente durante o teste; no entanto, todos os resultados dessa sessão estão disponíveis dentro de alguns minutos após o término da sessão.

## Métricas de sucesso personalizadas {#custom-metrics}

Também é possível criar métricas de sucesso personalizadas. Depois de selecionar a métrica de sucesso, selecione a ação executada por um visitante para atingir essa meta. Por exemplo, escolha uma métrica de **[!UICONTROL Conversão]**, defina-a para ser contada uma vez por visitante e defina se o sucesso será obtido quando um visitante visualizar determinada página (ou conjunto de páginas), visualizar uma solicitação [!DNL Target] específica ou clicar em um link específico. Para as etapas, consulte [Definir métricas](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-set-metrics.md).

Se estiver habilitado, o campo **[!UICONTROL Valor estimado de uma conversão]** fornece um valor para a meta, mas não para outras métricas:

* O valor permite que [!DNL Target] calcule o aumento estimado da receita.
* O campo é opcional; no entanto, a receita incremental para qualquer métrica que não seja de receita não pode ser calculada sem ele.
* O campo não está disponível para as métricas **[!UICONTROL Pontuação da página]**.
* Para todas as métricas de receita (**[!UICONTROL Receita por visitante]**, **[!UICONTROL Valor médio de pedido]**, **[!UICONTROL Vendas totais]** e **[!UICONTROL Pedidos]**), a estimativa usa **[!UICONTROL Receita por visitante]**. O tipo de dados é a moeda.

Consulte [Aumento estimado na receita](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md) para obter mais informações.

As métricas de sucesso escolhidas para a atividade estão disponíveis nas configurações do relatório quando você exibe um relatório para a atividade. Algumas métricas, como **[!UICONTROL Pontuação personalizada]** e **[!UICONTROL Receita por visitante]**, exigem uma implementação personalizada que transmita informações, como totais de pedidos e IDs de pedidos.

### Alternar entre exibições de relatórios de receita {#revenue-views}

Relatórios de receita são abertos na exibição **[!UICONTROL Receita por visita (RPV)]** por padrão, portanto, nenhuma seleção é necessária durante a configuração da atividade. É possível alternar para uma exibição diferente a qualquer momento enquanto os resultados são revisados.

Para alternar entre exibições de relatórios de receita:

1. Abra sua **[!UICONTROL Atividade]** e navegue até a seção **[!UICONTROL Relatórios]**.

1. Clique em ![](assets/Smock_Gears_18_N.png) e selecione a exibição de métrica necessária:

   * **[!UICONTROL Receita por visitante (RPV)]**
   * **[!UICONTROL Valor Médio de Pedido (AOV)]**
   * **[!UICONTROL Vendas Totais]**
   * **[!UICONTROL Taxa de pedidos]**

   ![](assets/change-view.png)

**[!UICONTROL Receita por visita (RPV)]** permanece como a exibição exibida, a menos que outra opção seja selecionada. Essa seleção afeta apenas a métrica mostrada no relatório e não afeta as métricas de entrega.

## Configurações avançadas {#section_7CE95A2FA8F5438E936C365A6D43BC5B}

Use as configurações avançadas para gerenciar a medição do sucesso. As opções incluem adicionar dependências, escolher se deseja manter o usuário na atividade ou removê-lo e se deseja contar a métrica uma vez por participante ou em cada impressão.

Para acessar as opções de **[!UICONTROL Configurações Avançadas]**, clique no ícone **[!UICONTROL Mais Ações]** ( ![ícone Mais Ações](/help/main/assets/icons/MoreSmallListVert.svg) ) e clique em **[!UICONTROL Configurações Avançadas]**.

![Menu Configurações avançadas](/help/main/c-activities/r-success-metrics/assets/advanced-settings-refresh.png)

>[!NOTE]
>
>Se você usa o [!DNL Adobe Analytics] como a fonte de geração de relatórios, as configurações são gerenciadas pelo servidor do [!DNL Analytics]. A opção **[!UICONTROL Configurações Avançadas]** não está disponível. Para obter mais informações, consulte [Adobe Analytics como origem de relatório do Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md).

Para obter mais informações sobre as opções &quot;**[!UICONTROL O que acontecerá após um usuário encontrar esta meta]**&quot; e &quot;**[!UICONTROL Como a contagem será incrementada]**&quot;, consulte [O que acontecerá após um usuário encontrar esta métrica de meta?](#what-happens).

### Adicionar dependência {#add-dependency}

Você pode usar as configurações avançadas para criar métricas de sucesso dependentes, incrementando apenas uma métrica se um visitante atingir outra métrica primeiro. Por exemplo, uma conversão de teste só pode ser válida se o visitante clica na oferta ou atinge uma página específica antes da conversão.

A funcionalidade de dependência *não* tem suporte para o seguinte:

* **[!UICONTROL Recomendações]** atividades. Esta funcionalidade é compatível com todos os outros tipos de atividade.
* Se você usa o [Analytics como fonte de relatórios](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T).
* O tipo de métrica &quot;Visualizou uma página&quot;.
* O tipo de métrica &quot;Clicou em um elemento&quot; para atividades do Visual Experience Composer (VEC).
* Uma métrica de sucesso cuja opção avançada **[!UICONTROL Como a contagem será incrementada]** está definida como &quot;a cada impressão&quot; ou &quot;a cada impressão (exceto atualizações)&quot;, quando outra métrica depender dela.

  Quando uma métrica de sucesso é definida para incrementar a cada impressão, [!DNL Target] conta o visitante novamente sempre que ele visitar a métrica de sucesso. [!DNL Target] então redefine a métrica de sucesso &quot;associação&quot; para 0 para que ela possa contar novamente na próxima impressão. Portanto, se outra métrica exigir que essa métrica tenha sido visualizada primeiro, [!DNL Target] nunca reconhecerá que o usuário viu a primeira métrica.

As métricas de sucesso dependentes não são convertidas nos seguintes casos:

* Se você criar uma dependência circular na qual a métrica1 é dependente da métrica2 e a métrica2 é dependente da métrica1, nenhuma métrica poderá ser convertida.
* As atividades do **[!UICONTROL Automated Personalization]** liberam os usuários e reiniciam a atividade quando as métricas de conversão são atingidas, portanto, as métricas dependentes da métrica de conversão não são convertidas.

### O que acontece depois que um usuário atinge esta métrica de meta? {#what-happens}

Use as configurações avançadas para determinar o que acontece depois que um usuário atinge a métrica de meta. A tabela a seguir mostra as opções disponíveis:

| Depois que um usuário atinge esta métrica de meta | Opções |
|--- |--- |
| **[!UICONTROL Incrementar contagem e manter usuário na atividade]** | Especifique como a contagem é incrementada:<ul><li>Uma vez por participante (padrão)</li><li>Em todas as impressões, excluindo as atualizações de página</li><li>Em todas as impressões</li></ul> |
| **[!UICONTROL Incrementar contagem, liberar usuário e permitir reentrada]** | Selecione a experiência que o visitante vê ao entrar na atividade novamente:<ul><li>Mesma experiência (padrão)</li><li>Experiência aleatória</li><li>Experiência invisível</li></ul> |
| **[!UICONTROL Incrementar contagem, liberar usuário e impedir a reentrada]** | Determine o que o usuário vê no lugar do conteúdo da atividade:<ul><li>Mesma experiência, sem rastreamento (padrão)</li><li>Conteúdo padrão ou outro conteúdo da atividade</li></ul> |

>[!NOTE]
>
>Se você configurar uma métrica para uma das opções **[!UICONTROL Aumentar contagem]** (mencionadas acima), a contagem da métrica será incrementada corretamente uma vez por participante somente no nível do visitante. A contagem de métricas é incrementada uma vez por visita para cada nova sessão no nível da visita.

### Como a contagem é incrementada? {#count-increment}

Escolha o comportamento desejado:

* Uma vez por participante
* Em todas as impressões (excluindo atualizações de página)
* Em todas as impressões

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-r-success-metrics-success-metrics.md}}
