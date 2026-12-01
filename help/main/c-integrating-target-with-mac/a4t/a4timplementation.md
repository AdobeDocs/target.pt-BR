---
keywords: A4T;Adobe Analytics;Atividade baseada no Analytics;Conjunto de relatórios do Analytics;conjunto de relatórios;Integração do Analytics Target;configurar conjunto de relatórios;at.js;atjs;adobe experience platform web sdk;aep web sdk;platform web sdk
description: Saiba mais sobre as etapas necessárias para implementar o Analytics for [!DNL Target] (A4T) no Adobe [!DNL Target] e no Adobe Analytics.
title: Implementação do Analytics para [!DNL Target]
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: b5269b9e-01ef-449a-bb03-3dcc2cd68af7
TQID: 'https://experienceleague.adobe.com/1e51ngQ1R8qogTPpEQ-mNo601s7zq2DGgKi62VhnfYA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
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
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '1048'
ht-degree: 4%
---
# Implementação do Analytics para [!DNL Target] {#a4t-implementation}

>[!BEGINSHADEBOX]

**Nesta página:** saiba mais sobre as etapas para implementar o [!DNL Analytics for Target] (A4T) com o [!DNL Adobe Experience Platform Web SDK] ou com o at.js.

>[!ENDSHADEBOX]

A implementação de [!DNL Adobe Analytics] como fonte de relatórios para [!DNL Adobe Target] (A4T) requer várias etapas. As etapas dependem se o A4T é implementado com o [[!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=pt-BR) ou com a at.js.

## ![Selo do Adobe Experience Platform Web SDK](/help/main/assets/platform.png) Etapas de implementação do Adobe Experience Platform Web SDK {#platform}

As etapas a seguir implantam a integração em um site que usa o Platform Web SDK.

1. Solicitar provisionamento para [!DNL Analytics] e [!DNL Target]. A conta deve ser provisionada antes da implementação do A4T. [Use este formulário para solicitar o provisionamento](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}.

1. Configurar as permissões do usuário. Os requisitos da conta de usuário devem ser atendidos antes que uma atividade baseada em [!DNL Analytics] possa ser criada em [!DNL Target]. Consulte [Requisitos de permissão do usuário](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md).

1. Crie uma configuração do Edge em [!DNL Adobe Experience Platform] usando a ferramenta de configuração de borda. Para a configuração, consulte [Criar e configurar sequências de dados](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=pt-BR).

1. [Instalar](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/installing-the-sdk.html?lang=pt-BR) e [configurar](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/configuring-the-sdk.html?lang=pt-BR) o Platform Web SDK nas páginas do site. O SDK fornece [!DNL Target] experiências e aplica [!DNL Analytics] para fins de rastreamento e análise.

1. Ative as opções de relatório. Na interface do usuário do [!DNL Target], clique em **[!UICONTROL Administração]** > **[!UICONTROL Relatórios]** e escolha **[!UICONTROL Selecionar por atividade]** ou **[!UICONTROL Adobe Analytics]**.

   * **[!UICONTROL Selecionar por atividade]** permite uma escolha entre [!DNL Target] e [!DNL Analytics] quando cada atividade é criada.
   * O **[!UICONTROL Adobe Analytics]** define [!DNL Analytics] como a fonte de relatórios para todas as atividades criadas.

## ![selo da at.js](/help/main/assets/atjs.png) Etapas de implementação da at.js {#section_73961BAD5BB4430A95E073DE5C026277}

As etapas a seguir implantam a integração em um site que usa at.js. As versões de biblioteca necessárias estão listadas em [Requisitos de implementação](/help/main/c-integrating-target-with-mac/a4t/before-implement.md#section_A0D2EF18033D4C3997B08A6EBB34C17A).

1. Solicitar provisionamento para [!DNL Analytics] e [!DNL Target]. Depois que [!DNL Analytics] for implementado como a fonte de relatórios para [!DNL Target], a conta deverá ser provisionada. [Use este formulário para solicitar o provisionamento](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}.

1. Configurar as permissões do usuário. Os requisitos da conta de usuário devem ser atendidos antes que uma atividade baseada em [!DNL Analytics] possa ser criada em [!DNL Target]. Consulte [Requisitos de permissão do usuário](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md).

1. Implemente o Serviço de ID de visitante da Experience Cloud, que identifica usuários nas soluções do [!DNL Adobe Experience Cloud]. Implemente ou migre para a versão exigida da ID de visitante da Experience Cloud.

   Para obter instruções de configuração, consulte [Implementar o Serviço de ID da Experience Cloud para Target](https://experienceleague.adobe.com/docs/id-service/using/implementation/setup-target.html?lang=pt-BR) na documentação do *Serviço de ID de visitante da Experience Cloud*.

1. Atualize o AppMeasurement para JavaScript ou s_code. Implemente ou migre para a versão exigida do appMeasurement.js.

   Para obter uma nova implementação, consulte [visão geral da implementação do JavaScript](https://experienceleague.adobe.com/docs/analytics/implementation/js/overview.html?lang=pt-BR) no *Guia de Implementação do Analytics*. Para migração, consulte [Migração para o AppMeasurement para JavaScript](https://experienceleague.adobe.com/docs/analytics/implementation/js/migrate-from-hcode.html?lang=pt-BR) no mesmo guia.

1. Baixe e atualize o at.js. Implemente ou migre para a versão exigida da at.js usando a conta de produção. Não são necessárias modificações no código.

1. Hospede at.js. Se o at.js foi implantado anteriormente, substitua o arquivo existente pela versão atualizada. Caso contrário, hospede o arquivo junto com o serviço de ID de visitante e os arquivos do AppMeasurement for JavaScript. Esses arquivos devem ser hospedados em um servidor da Web acessível a todas as páginas do site. O caminho para esses arquivos é necessário na próxima etapa.

1. Consulte a at.js em todas as páginas do site. Inclua at.js abaixo de VisitorAPI.js adicionando a seguinte linha de código na tag de cada página:

   ```javascript
   <script language="JavaScript" type="text/javascript"
   src="http://INSERT-DOMAIN-AND-PATH-TO-CODE-HERE/at.js"></script>
   ```

   VisitorAPI.js deve ser carregado antes da at.js. Quando um arquivo at.js existente for atualizado, verifique a ordem do carregamento.

   Por padrão, a SDID transmitida pela página une as solicitações de [!DNL Target] e [!DNL Analytics] automaticamente no back-end. Como e quando os dados de análise relacionados a [!DNL Target] são enviados a [!DNL Analytics] para relatório também podem ser controlados. Para recusar a compilação padrão, use uma das seguintes abordagens. As versões da at.js anteriores a 2.1 não são compatíveis.

   +++ Enviar o conteúdo de cada solicitação (configuração global)

   Defina **analyticsLogging = client_side** via **window.targetGlobalSettings**.

   Por exemplo:

   ```javascript
   window.targetGlobalSettings = {
     analyticsLogging: "client_side"
   };
   ```

   Esta configuração tem um efeito global: cada chamada feita pela at.js envia **analyticsLogging: &quot;client_side&quot;** nas solicitações [!DNL Target], e uma carga de análise é retornada para cada solicitação. A carga retornada tem o seguinte formato:

   ```javascript
   "analytics": {
     "payload": {
         "pe": "tnt",
         "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
     }
   }
   ```

   A carga pode ser encaminhada para [!DNL Analytics] por meio da [API de Inserção de Dados](https://helpx.adobe.com/br/analytics/kb/data-insertion-api-post-method-adobe-analytics.html). Para atividades de Alocação automática e Direcionamento automático, a sessionId também deve ser encaminhada. Para obter mais informações, consulte [Relatórios do Analytics for Target (A4T)](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html?lang=pt-BR){target=_blank} no *guia dos SDKs do Adobe Target*.

   +++

   +++ Enviar a carga para uma única chamada (sob demanda)

   Se uma configuração global não for desejada e uma abordagem mais sob demanda for preferível, use a função da at.js [getOffers()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffers-atjs-2.html){target=_blank} e passe **analyticsLogging: &quot;client_side&quot;**. A carga de análise é retornada somente para esta chamada, e o back-end do [!DNL Target] não encaminha a carga para [!DNL Analytics]. Com essa abordagem, a carga é retornada somente quando especificada, em vez do padrão para cada solicitação da at.js [!DNL Target].

   Por exemplo:

   ```javascript
   adobe.target.getOffers({
     request: {
       experienceCloud: {
         analytics: {
           logging: "client_side"
         }
       },
       prefetch: {
         mboxes: [{
           index: 0,
           name: "a1-serverside-xt"
         }]
       }
     }
   })
   .then(console.log)
   ```

   Essa chamada chama uma resposta da qual a carga de análise pode ser extraída. A resposta é semelhante à seguinte:

   ```javascript
   {
     "prefetch": {
       "mboxes": [{
         "index": 0,
         "name": "a1-serverside-xt",
         "options": [{
           "content": "<img src=\"http://s7d2.scene7.com/is/image/TargetAdobeTargetMobile/L4242-xt-usa?tm=1490025518668&fit=constrain&hei=491&wid=980&fmt=png-alpha\"/>",
           "type": "html",
           "eventToken": "n/K05qdH0MxsiyH4gX05/2qipfsIHvVzTQxHolz2IpSCnQ9Y9OaLL2gsdrWQTvE54PwSz67rmXWmSnkXpSSS2Q==",
           "responseTokens": {
             "profile.memberlevel": "0",
             "geo.city": "bucharest",
             "activity.id": "167169",
             "experience.name": "USA Experience",
             "geo.country": "romania"
           }
         }],
         "analytics": {
           "payload": {
             "pe": "tnt",
             "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
           }
         }
       }]
     }
   }
   ```

   A carga pode ser encaminhada para [!DNL Analytics] por meio da [API de Inserção de Dados](https://helpx.adobe.com/br/analytics/kb/data-insertion-api-post-method-adobe-analytics.html).

   +++

1. Valide a implementação. Depois que as bibliotecas JavaScript forem atualizadas, carregue as páginas para confirmar se os valores de parâmetro `mboxMCSDID` nas chamadas [!DNL Target] correspondem ao valor do parâmetro `sdid` na chamada de exibição de página [!DNL Analytics]. A confirmação da correspondência é especialmente importante em Aplicativos de página única (SPAs), em que a ordem das chamadas nem sempre é previsível.

   >[!NOTE]
   >
   >A correspondência desses valores é necessária para que o A4T funcione corretamente.

1. (Opcional) Remova o código de integração anterior. A Adobe recomenda remover a integração anterior para simplificar a implementação e eliminar a necessidade de classificar as discrepâncias entre os sistemas. Qualquer código implantado para um SC anterior à integração T&amp;T pode ser removido, incluindo `mboxLoadSCPlugin`.

1. Ative as opções de relatório. Na interface do usuário do [!DNL Target], clique em **[!UICONTROL Administração]** > **[!UICONTROL Relatórios]** e escolha **[!UICONTROL Selecionar por atividade]** ou **[!UICONTROL Adobe Analytics]**.

   * **[!UICONTROL Selecionar por atividade]** permite uma escolha entre [!DNL Target] e [!DNL Analytics] quando cada atividade é criada.
   * O **[!UICONTROL Adobe Analytics]** define [!DNL Analytics] como a fonte de relatórios para todas as atividades criadas.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4timplementation.md}}
