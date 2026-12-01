---
keywords: customer jornada analytics;customer jornada analytics for target;fonte de relatórios do customer jornada analytics;customer jornada analytics como fonte de relatórios para o target;relatórios do target no cja; relatórios do target no Customer Journey Analytics
description: Use os relatórios do [!DNL Target] em [!DNL Adobe Customer Journey Analytics] para criar atividades baseadas em [!DNL Customer Journey Analytics] métricas de conversão e segmentos de público-alvo e use os relatórios do [!DNL Customer Journey Analytics] para examinar os resultados.
title: Relatórios do Target no Adobe Customer Journey Analytics
feature: Integrations
role: User, Admin
level: Intermediate, Experienced
exl-id: 67b20bf6-ffbe-4220-9455-cb3886bb9227
TQID: https://experienceleague.adobe.com/bEwtqdwOsXyDbBUdxZKMl3I3LLTgxdxURvXjrfco-WI
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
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
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 3cce74b6ae449bda324bab63fe06889b44df3417
workflow-type: tm+mt
source-wordcount: '1868'
ht-degree: 10%
---
# [!DNL Target] relatórios em [!DNL Adobe Customer Journey Analytics] {#target-reporting-in-cja}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como usar o [!DNL Customer Journey Analytics] como fonte de relatórios para atividades do [!DNL Target], incluindo os requisitos, os tipos de atividades com suporte, a configuração de conexão e exibição de dados e os relatórios de atividades.

>[!ENDSHADEBOX]

A integração entre o [Adobe Customer Journey Analytics](https://experienceleague.adobe.com/pt-br/docs/customer-journey-analytics){target=_blank} e o [!DNL Target] fornece ferramentas poderosas de análise e economia de tempo para um programa de otimização.

Os principais benefícios de usar o [!DNL Customer Journey Analytics] como fonte de relatórios para o [!DNL Target] são:

* Profissionais de marketing podem aplicar dinamicamente as métricas de sucesso do [!DNL Customer Journey Analytics] nos relatórios de atividades do [!DNL Target] a qualquer momento. Não há necessidade de especificar tudo antes de executar a atividade.
* Os profissionais de marketing podem aproveitar os recursos do [!DNL Customer Journey Analytics], como o [Painel de experimentação](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-workspace/panels/experimentation){target=_blank}, para analisar ainda mais a personalização do site.
* Os profissionais de marketing podem ter uma única fonte de relatórios para [!DNL Adobe Journey Optimizer] e [!DNL Target]. Ambos os produtos de personalização podem ser conectados ao [!DNL Customer Journey Analytics] para obter uma visão mais holística da personalização da Web.

>[!IMPORTANT]
>
>Esta integração não é a mesma que [[!UICONTROL Adobe Analytics for Target]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T). Os tipos de atividade de implementação e compatíveis são diferentes, e a integração não inclui um relatório pré-criado como o A4T. Relatórios de atividade devem ser compilados em [!DNL Customer Journey Analytics]. Leia esta página detalhadamente antes de usar esta integração para atividades do [!DNL Target].

## Antes de começar {#before-you-begin}

Os requisitos a seguir devem ser atendidos antes de [!DNL Customer Journey Analytics] ser usado como a fonte de relatórios para [!DNL Target] atividades.

| Requisito | Detalhes |
|---|---|
| Acesso | O usuário e a empresa devem ter acesso a [!DNL Customer Journey Analytics] e a [!DNL Target]. Para obter acesso a qualquer solução, entre em contato com o administrador da organização ou com o representante de conta. |
| Função de [!DNL Target] | A função de **[!UICONTROL Aprovador]** ou **[!UICONTROL Editor]** em [!DNL Target] é necessária para criar atividades de [!DNL Target] com relatórios [!DNL Customer Journey Analytics]. Para uma conta do [Target Standard](/help/main/c-intro/intro.md#section_ACD5EFF17AAB4E979CBEFA0145CCD905), consulte [Especificar funções e permissões](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions). Para uma conta do [Target Premium](/help/main/c-intro/intro.md#premium), consulte [Funções e permissões](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#roles-permissions). |
| Função de [!DNL Adobe Experience Platform] | O usuário deve fazer parte de uma função em [!DNL Adobe Experience Platform] para configurar uma atividade [!DNL Target] com [!DNL Customer Journey Analytics] como fonte de relatórios. Para obter mais informações, consulte [Adicionar uma Função em [!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/pt-br/docs/platform-learn/getting-started-for-data-architects-and-data-engineers/configure-permissions#add-a-role-in-adobe-experience-platform-requires-a-system-administrator-or-product-admin){target=_blank} |
| Implementação | O método de implementação preferido é ter [[!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/pt-br/docs/experience-platform){target=_blank} e [!DNL Target] implementados através de [[!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/pt-br/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}. |

Se o [!DNL Adobe Experience Platform Web SDK] não estiver implementado no momento, uma [[!DNL Adobe Analytics] conexão de origem](https://experienceleague.adobe.com/pt-br/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics) poderá ser criada para trazer os dados para [!DNL Adobe Experience Platform]. Com esse método, um conjunto de relatórios [!DNL Analytics] deve ser selecionado junto com a sandbox [!DNL Adobe Experience Platform] usada com [!DNL Customer Journey Analytics].

![Opção de sandbox na caixa de diálogo Configurações de Relatório](/help/main/c-integrating-target-with-mac/cja/assets/aep-sandbox.png)

>[!NOTE]
>
>Quando uma conexão de origem [!DNL Adobe Analytics] é usada, os relatórios ficam disponíveis em [!DNL Adobe Analytics] e [!DNL Customer Journey Analytics]. No entanto, como os algoritmos diferem entre as duas soluções, os resultados provavelmente não serão correspondentes.

## Tipos de atividades aceitas {#supported-activities}

Os seguintes tipos de atividades são suportados quando a [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/pt-br/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank} ou a biblioteca JavaScript [at.js](https://experienceleague.adobe.com/pt-br/docs/target-dev/developer/client-side/at-js-implementation/overview){target=_blank} é usada:

| Tipos de atividades | Suportado? | Visualização de dados compatível? |
|--- |--- |--- |
| [Atividade A/B com divisão manual de tráfego](/help/main/c-activities/t-test-ab/test-ab.md) | Sim | Sim |
| [Atividade A/B com alocação automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Sim | Sim |
| [Atividade A/B com direcionamento automático](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Não | Não |
| [Direcionamento de experiência (XT)](/help/main/c-activities/t-experience-target/experience-target.md) | Sim | Não |
| [Teste multivariado (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Sim | Não |
| [Atividade de Automated Personalization (AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | Não | Não |
| [Atividade do Recomendações](/help/main/c-recommendations/recommendations.md) | Sim | Não |

As atividades de **[!UICONTROL Direcionamento automático]** e **[!UICONTROL Automated Personalization]** ainda não oferecem suporte para [!DNL Customer Journey Analytics] como a fonte de relatórios.

## Considerações {#considerations}

Considere as informações a seguir antes de usar a integração [!DNL Customer Journey Analytics] e [!DNL Target]:

* Dependendo das configurações, os relatórios podem ser alterados por atividade ou no nível da organização. Consulte [Solução da Reporting Cloud](/help/main/administrating-target/reporting.md#solution).
* Você deve usar uma fonte de relatórios ou outra. Os dados de uma única atividade não podem ser coletados em várias fontes de relatórios.
* Quando [!DNL Customer Journey Analytics] é definido como fonte de relatórios, um prompt solicita a sandbox para os relatórios. Para atividades A/B com divisão manual de tráfego ou **[!UICONTROL Alocação automática]**, uma visualização de dados e uma métrica [!DNL Customer Journey Analytics] também podem ser selecionadas em [!DNL Target]. Estas opções de seleção não estão disponíveis para atividades de **[!UICONTROL Direcionamento de experiência]**, **[!UICONTROL Teste multivariado]** ou **[!UICONTROL Recommendations]**. Durante a configuração, somente as sandboxes e as visualizações de dados às quais o usuário tem acesso são exibidas.
* Quaisquer atividades existentes do [!DNL Target] continuam a usar a coleta de dados do [!DNL Target] e não são afetadas pela habilitação dessa integração.
* Para perguntas sobre tempo, consulte [Considerações de latência](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-overview/cja-faq#latency){target=_blank}.

## Criar uma atividade que use o [!DNL Customer Journey Analytics] como fonte de relatórios {#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source}

Criar uma atividade do [!DNL Target] que usa o [!DNL Customer Journey Analytics] como fonte de relatórios é semelhante à configurar uma atividade comum do [!DNL Target]. Este fluxo de trabalho se aplica a todos os tipos de atividades com suporte na tabela anterior, incluindo **[!UICONTROL Alocação automática]** testes A/B.

[!DNL Target] também pode ser definido para usar relatórios em [!DNL Customer Journey Analytics] para todas as atividades criadas na conta (**[!UICONTROL Administração]** > **[!UICONTROL Relatórios]** > **[!UICONTROL Solução Reporting Experience Cloud]**). Para obter mais informações, consulte [Configurar relatórios em [!DNL Target]](/help/main/administrating-target/reporting.md#solution).

1. Na lista **[!UICONTROL Atividades]**, clique em **[!UICONTROL Criar atividade]**, selecione o tipo de atividade (de acordo com os [tipos de atividades com suporte](#supported-activities)) e comece a configurar a atividade.

1. Na página **[!UICONTROL Metas e configurações]** do fluxo de trabalho de criação da atividade de três partes, selecione **[!DNL Customer Journey Analytics]** como fonte de relatórios.

   ![Opção do Customer Journey Analytics como fonte de relatórios](/help/main/c-integrating-target-with-mac/cja/assets/cja-as-reporting-source.png)

   >[!NOTE]
   >
   >A fonte de relatórios não pode ser alterada após uma atividade do [!DNL Target] entrar em funcionamento.

1. Selecione a sandbox [!DNL Adobe Experience Platform] que corresponde aos dados usados para os relatórios [!DNL Customer Journey Analytics]. A lista suspensa mostra apenas as sandboxes às quais o usuário tem acesso. Se uma ou mais sandboxes acessíveis estiverem ausentes na lista, verifique o acesso à sandbox. Entre em contato com o [Atendimento ao cliente](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) se o problema continuar.

   ![Opção de selecionar a sandbox](/help/main/c-integrating-target-with-mac/cja/assets/sandbox.png)

1. Para atividades A/B com divisão manual de tráfego ou **[!UICONTROL Alocação automática]**, selecione uma **[!UICONTROL Visualização de dados]**. Uma visualização de dados funciona como um conjunto de relatórios [!DNL Analytics] para relatórios [!DNL Customer Journey Analytics]. Somente as visualizações de dados na sandbox selecionada às quais o usuário tem acesso são exibidas.

   A exibição de dados é necessária para atividades de **[!UICONTROL Alocação automática]**. É opcional para atividades A/B com divisão manual de tráfego.

   Para obter mais informações, consulte [Visualizações de dados](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-dataviews/data-views).

1. Especifique a métrica de meta. Escolha uma das seguintes opções:

   * **[!UICONTROL Conversão]**: escolha a ação que o público-alvo deve realizar para indicar que a meta foi atingida. [Saiba mais sobre métricas de sucesso](/help/main/c-activities/r-success-metrics/success-metrics.md).

   * **[!UICONTROL Usar uma métrica do Customer Journey Analytics]**: disponível somente para atividades A/B com divisão manual de tráfego ou **[!UICONTROL Alocação automática]**. Escolha uma métrica [!DNL Customer Journey Analytics] ou métrica calculada na visualização de dados selecionada. Essa métrica serve como critério de otimização. O modelo é executado em dados [!DNL Customer Journey Analytics] e atualiza os dados de desempenho na mesma cadência usada para os relatórios [!DNL Customer Journey Analytics].

     A métrica é necessária para atividades de **[!UICONTROL Alocação automática]**. É opcional para atividades A/B com divisão manual de tráfego. Quando uma métrica é escolhida, uma visualização de dados também deve ser selecionada.

     ![Opção de usar uma métrica do Customer Journey Analytics em Métrica de meta](/help/main/c-integrating-target-with-mac/cja/assets/goal-metric.png)

1. Clique em **[!UICONTROL Salvar e fechar]**.

## Configurar uma conexão do [!DNL Customer Journey Analytics] {#set-up-connection}

Após a criação da atividade [!DNL Target], [!DNL Customer Journey Analytics] deve ser configurado para obter dados para os relatórios. A instalação segue o fluxo de trabalho de conexão [!DNL Customer Journey Analytics] padrão. Uma conexão existente pode ser usada, nesse caso, pule para [Configurar visualizações de dados](#set-up-data-views).

1. Em [!DNL Customer Journey Analytics], vá para **[!UICONTROL Gerenciamento de Dados]** > **[!UICONTROL Conexões]** e clique em **[!UICONTROL Criar uma nova conexão]**.

   ![Criar novo link de conexão em [!DNL Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/assets/create-connection.png)

1. Defina as [configurações de conexão e dados](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-connections/overview){target=_blank} com as informações corretas, incluindo a mesma sandbox [!DNL Adobe Experience Platform] que foi selecionada para a atividade.

1. Adicione o conjunto de dados do evento que foi usado quando o fluxo de dados foi configurado.

1. Adicione o conjunto de dados de pesquisa **[!UICONTROL Eventos de Classificação da Adobe Target]** e clique em **[!UICONTROL Avançar]**.

   ![Caixa de diálogo Adicionar conjuntos de dados no Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/add-datasets.png)

1. Configurar o conjunto de dados do evento.

   Para obter mais informações, consulte [Adicionar e configurar conjuntos de dados](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-connections/create-connection#add-dataset){target=_blank}.

1. Configure o conjunto de dados de pesquisa com o campo **[!UICONTROL Chave]** como &quot;chave&quot; e o campo de chave **[!UICONTROL Correspondência]** com o seguinte caminho:

   ```
   _experience.decisioning.propositions.scopeDetails.correlationID
   ```

   ![Caixa de diálogo Evento de classificações do Adobe Target no Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/classifications-events.png)

1. Clique em **[!UICONTROL Adicionar conjuntos de dados]** e em **[!UICONTROL Salvar]** na próxima tela para concluir a conexão.

## Configurar visualizações de dados {#set-up-data-views}

Uma exibição de dados em [!DNL Customer Journey Analytics] que aponta para a conexão garante que os dados da conexão possam ser usados corretamente para análise e para o painel **[!UICONTROL Experimentação]**.

1. Configure a visualização de dados e verifique se ela aponta para a conexão criada.

   Para obter mais informações, consulte [Criar ou editar uma visualização de dados](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-dataviews/create-dataview){target=_blank}.

1. Para exibir corretamente os dados de [!DNL Target] em [!DNL Customer Journey Analytics], adicione os seguintes campos do conjunto de dados de pesquisa como dimensões (incluindo **[!UICONTROL Experience ID]** e **[!UICONTROL Activity ID]**):

   * **[!UICONTROL Nome da experiência]**
   * **[!UICONTROL ID da experiência]**
   * **[!UICONTROL Nome da atividade]**
   * **[!UICONTROL ID da atividade]**

     ![Opções de nomes e IDs no Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/names-and-ids.png){width="600" zoomable="yes"}

1. Para garantir que [!DNL Customer Journey Analytics] atribua métricas à experiência [!DNL Target] correta na jornada do visitante, configure a persistência para as dimensões **[!UICONTROL Nome da atividade]** e **[!UICONTROL ID da atividade]**.

   Sem a persistência configurada, o [!DNL Customer Journey Analytics] vincula somente métricas que ocorrem no mesmo evento que a experiência [!DNL Target]. Por exemplo, se um visitante visualizar uma experiência [!DNL Target] na página inicial, a métrica de receita desse visitante a partir de uma compra em uma página posterior não será atribuída à atividade [!DNL Target].

   Para obter mais informações sobre persistência, consulte [Persistência](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-dataviews/component-settings/persistence){target=_blank}.

1. Para usar dimensões [!DNL Target] no painel **[!UICONTROL Experimentação]**, configure os seguintes rótulos de contexto:

   * Para **[!UICONTROL Nome da atividade]**, use &quot;Experimento de experimentação&quot;.
   * Para **[!UICONTROL Nome da experiência]**, use &quot;Variante de experimentação&quot;.

     ![Rótulos de contexto no painel Experimentação](/help/main/c-integrating-target-with-mac/cja/assets/context-labels.png){width="600" zoomable="yes"}

1. Termine de configurar outros campos, em seguida, clique em **[!UICONTROL Salvar e continuar]**.

## Criar e exibir relatórios de atividades em [!DNL Customer Journey Analytics] {#view-reports}

Depois que a atividade estiver ativa e a configuração da conexão e da visualização de dados for concluída, os dados de relatórios ficarão disponíveis em [!DNL Customer Journey Analytics]. Na guia **[!UICONTROL Relatórios]** da atividade em [!DNL Target], use **[!UICONTROL Exibir no Customer Journey Analytics]** para abrir [!DNL Customer Journey Analytics] para análise. Atualmente, esse link redireciona para a página inicial de [!DNL Customer Journey Analytics].

![link para relatórios do CJA](/help/main/c-integrating-target-with-mac/cja/assets/report-link.png)

Quando **[!UICONTROL Usar uma métrica do Customer Journey Analytics]** é selecionada como a métrica de meta da atividade, as métricas de sucesso não precisam ser definidas antecipadamente. A métrica de sucesso é selecionada quando o painel **[!UICONTROL Experimentação]** é configurado, e o aumento e a confiança são calculados a partir da métrica [!DNL Customer Journey Analytics] selecionada.

1. Em [!DNL Customer Journey Analytics], crie um painel Experimentação e selecione a atividade no menu suspenso **[!UICONTROL Experimento]**.

   Para obter mais informações, consulte [Painel de experimentação](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-workspace/panels/experimentation?lang=en#use){target=_blank}.

   ![Painel de experimentação no Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/experimentation-panel.png)

   >[!IMPORTANT]
   >
   >Se a atividade não aparecer na lista suspensa **[!UICONTROL Experimento]**, verifique se a exibição de dados correta está selecionada e se as dimensões [!DNL Target] incluem os rótulos de contexto necessários (consulte a etapa 4 em [Configurar exibições de dados](#set-up-data-views)).

1. Clique em **[!UICONTROL Construir]**.

   O painel **[!UICONTROL Experimentação]** retorna um conjunto avançado de dados e visualizações para ajudar a entender o desempenho dos experimentos. Para obter mais informações, consulte [[!UICONTROL Saída do painel]](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-workspace/panels/experimentation#panel-output){target=_blank}.

   ![Experimentação](/help/main/c-integrating-target-with-mac/cja/assets/experimentation.png)

Se o painel **[!UICONTROL Experimentação]** mostrar 0 para as colunas de métrica de sucesso, **[!UICONTROL Conversão]**, **[!UICONTROL Aumento]** e **[!UICONTROL Confiança]**, a métrica de sucesso poderá não ocorrer no mesmo evento que a atividade [!DNL Target]. Revise se se a [persistência](#set-up-data-views) está habilitada para as [!DNL Target] dimensões e se é apropriada para o caso de uso. Para obter mais informações, consulte [Persistência](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-dataviews/component-settings/persistence){target=_blank}.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-cja-target-reporting-in-cja.md}}
