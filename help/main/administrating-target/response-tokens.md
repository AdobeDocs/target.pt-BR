---
keywords: tokens de resposta;tokens;plugins;plug-ins;at.js;response;platform web sdk;google analytics
description: Saiba como usar tokens de resposta no Adobe [!DNL Target] para gerar informações específicas de depuração e integração com ferramentas de terceiros.
title: Tokens de resposta
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: d0c1e914-3172-466d-9721-fe0690abd30b
TQID: https://experienceleague.adobe.com/Fm2VW0HmAPjf0ZCDawI-s1nPl3c-wjU-evhq-tSAKqA
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1693'
ht-degree: 9%
---
# Tokens de resposta {#response-tokens}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como os tokens de resposta geram informações [!DNL Target] para a página, como ativá-los e ler seus valores, como enviar os dados para o Google Analytics e como depurá-los.

>[!ENDSHADEBOX]

Os tokens de resposta exibem automaticamente informações específicas de [!DNL Adobe Target] para a página da Web de uma marca. Essas informações podem incluir detalhes sobre atividade, oferta, experiência, perfil do usuário, informações geográficas e muito mais. Esses detalhes fornecem dados de resposta adicionais para compartilhar com ferramentas internas ou de terceiros ou usar para depuração.

Os tokens de resposta permitem escolher quais variáveis (em pares de valores chave) enviar como parte de uma resposta [!DNL Target]. Uma variável está habilitada com um comutador e é enviada com [!DNL Target] respostas, onde pode ser validada em chamadas de rede. Os tokens de resposta também funcionam no modo **[!UICONTROL Visualização]**.

Uma diferença importante entre plug-ins e tokens de resposta é que os plug-ins fornecem o JavaScript para a página que é executada na entrega, enquanto os tokens de resposta fornecem um objeto que pode ser lido e aplicado por meio de ouvintes de eventos. A abordagem do token de resposta é mais segura e permite um desenvolvimento e manutenção mais fáceis de integrações de terceiros.

{{permissions-update}}

## Requisitos {#requirements}

Os tokens de resposta estão disponíveis com o [!DNL Platform Web SDK] versão 2.6.0 ou posterior e com a at.js versão 1.1 ou posterior.

| SDK do Target | Ações sugeridas |
|---|---|
| [SDK da Web da Adobe Experience Platform](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=pt-BR){target=_blank} | Use a versão 2.6.0 ou posterior do [!DNL Platform Web SDK]. Para obter informações sobre como baixar a versão mais recente, consulte [Instalar o SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/installing-the-sdk.html?lang=pt-BR){target=_blank}. Para obter informações sobre a nova funcionalidade em cada versão, consulte as [Notas de versão](https://experienceleague.adobe.com/docs/experience-platform/edge/release-notes.html?lang=pt-BR). |
| [at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=pt-BR){target=_blank} | Use a at.js versão 1.1 ou posterior. Para obter informações sobre como baixar a versão mais recente, consulte [Baixar a at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-without-a-tag-manager.html?lang=en){target=_blank}. Para obter informações sobre a nova funcionalidade em cada versão, consulte [Detalhes da versão da at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=pt-BR){target=_blank}.<br>Os clientes que usam a at.js são incentivados a usar tokens de resposta e a se afastar dos plug-ins. Alguns plug-ins do que dependem de métodos internos existentes na mbox.js (descontinuada), mas não na at.js, são entregues, mas apresentam falha. |

## Usar tokens de resposta {#using-response-tokens}

Um token de resposta é enviado com as respostas [!DNL Target] somente após ser ativado, para que seu valor possa ser validado em chamadas de rede e usado por ferramentas internas ou de terceiros.

1. Verifique se os requisitos foram atendidos: [!DNL Platform Web SDK] versão 2.6.0 (ou posterior) ou at.js versão 1.1 (ou posterior).

1. Em [!DNL Target], clique em **[!UICONTROL Administração]** > **[!UICONTROL Tokens de Resposta]**.

   s![seção Configurações Gerais](assets/response_token_create.png)

1. Ative os tokens de resposta desejados, como `activity.id` e `offer.id`.

   Os seguintes parâmetros estão disponíveis por padrão:

   <table>
   <thead><tr><th>Tipo</th><th>Parâmetro</th><th>Notas</th></tr></thead>
   <tbody>
   <tr><td rowspan="9">Perfis integrados</td><td><code>profile.activeActivities</code></td><td>Retorna uma matriz do <code>activityIds</code> para o qual o visitante está qualificado. Ele é incrementado à medida que os usuários são qualificados. Por exemplo, em uma página com duas solicitações [!DNL Target] que fornecem duas atividades diferentes, a segunda solicitação inclui ambas as atividades.</td></tr>
   <tr><td><code>profile.isFirstSession</code></td><td>Retorna "true" ou "false."</td></tr>
   <tr><td><code>profile.isNewSession</code></td><td>Retorna "true" ou "false."</td></tr>
   <tr><td><code>profile.daysSinceLastVisit</code></td><td>Retorna o número de dias desde a última visita do visitante.</td></tr>
   <tr><td><code>profile.tntId</code></td><td>Retorna tntID do visitante.</td></tr>
   <tr><td><code>profile.marketingCloudVisitorId</code></td><td>Retorna a ID do visitante da Experience Cloud.</td></tr>
   <tr><td><code>profile.thirdPartyId</code></td><td>Retorna a ID de terceiros do visitante.</td></tr>
   <tr><td><code>profile.categoryAffinity</code></td><td>Retorna a categoria favorita do visitante.</td></tr>
   <tr><td><code>profile.categoryAffinities</code></td><td>Retorna uma matriz das 5 principais categorias do visitante como cadeias de caracteres.</td></tr>
   <tr><td>Atividade</td><td><code>activity.name</code><br><code>activity.id</code><br><code>experience.name</code><br><code>experience.id</code><br><code>offer.name</code><br><code>offer.id</code></td><td>Detalhes da atividade atual.<br>Observe que os valores dos parâmetros de oferta são avaliados no nível de experiência.</td></tr>
   <tr><td>Geografia</td><td><code>geo.country</code><br><code>geo.countryCode</code><br><code>geo.state</code><br><code>geo.city</code><br><code>geo.zip</code><br><code>geo.dma</code><br><code>geo.domainName</code><br><code>geo.ispName</code><br><code>geo.connectionSpeed</code><br><code>geo.mobileCarrier</code></td><td>Consulte <a href="/help/main/c-target/c-audiences/c-target-rules/geo.md">Geo</a> para obter mais informações sobre como usar o direcionamento geográfico nas atividades.</td></tr>
   <tr><td rowspan="2">Método de Alocação de Tráfego <br>(Aplica-se somente às atividades <b>[!UICONTROL Direcionamento Automático]</b> e <b>[!UICONTROL Automated Personalization]</b>.)</td><td><code>experience.trafficAllocationId</code></td><td>Retorna 0 se um visitante recebeu uma experiência por estar no tráfego de "controle" e 1 se um visitante recebeu uma experiência pela distribuição de tráfego "direcionada".</td></tr>
   <tr><td><code>experience.trafficAllocationType</code></td><td>Retorna "controle" ou "direcionado".</td></tr>
   </tbody>
   </table>

   Os atributos do perfil do usuário e dos Atributos do cliente também são exibidos na lista.

   >[!NOTE]
   >
   >Os parâmetros com caracteres especiais não são exibidos na lista. Somente caracteres alfanuméricos e sublinhados são suportados.

1. Se necessário, adicione um parâmetro de perfil que não foi transmitido por uma solicitação [!DNL Target] e que, portanto, não foi carregado na interface do usuário [!DNL Target] para usá-lo como token de resposta. Clique em **[!UICONTROL Adicionar token de resposta]**, forneça o nome do token e clique em **[!UICONTROL Ativar]**.
1. Crie uma atividade.

## Ouvir respostas e ler tokens de resposta {#listen}

O processo de escuta das respostas [!DNL Target] e leitura dos tokens de resposta é diferente, dependendo se a implementação usa [!DNL Platform Web SDK] ou at.js.

### ![Selo do Adobe Experience Platform Web SDK](/help/main/assets/platform.png) [!DNL Platform Web SDK] usando a classe de objeto Handle {#platform-web-sdk}

Use a classe de objeto Handle, que tem um objeto de metadados e um objeto de dados, para ouvir respostas [!DNL Target] e ler os tokens de resposta.

O exemplo de resposta a seguir adiciona um manipulador de evento personalizado [!DNL Platform Web SDK] diretamente à página do HTML. A tabela explica os objetos usados no código.

| Objeto | Informações |
|---|---|
| Tipo - Personalization.decision | Se a decisão foi tomada pelo [!DNL Target] ou pelo provedor do Offer Decisioning. |
| Provedor de decisão - TGT | TGT-[!DNL Target]. [!DNL Target] fornece os valores e metadados do token de resposta à página. |
| Meta | Metadados passados para a página. |
| Dados | Valores dos metadados passados para a página. |

```html
<html>

<head>
 ...
 <script src="alloy.js"></script>
 <script>
  {
   "requestId": "4d0a7cfd-952c-408c-b3b8-438edc38250a",
   "handle": [{
    "type": "personalization:decisions",
    "payload": [{
     "id": "....",
     "scope": "__view__",
     "scopeDetails": {
      "decisionProvider": "TGT",
      "activity": {
       "id": "..."
      },
      "experience": {
       "id": "...."
      }
     },
     "items": [{
      "id": "123",
      "schema": "https://ns.adobe.com/personalization/dom-action",
      "meta": {
       "activity.id": "...",
       "activity.name": "...",
       "profile.foo": "...",
       "profile.bar": "..."
      },
      "data": {
       "id": "123",
       "type": "setHtml",
       "selector": "#foo",
       "prehidingSelector": "#foo",
       "content": "<div>Hello world</div>"
      }
     }]
    }]
   }]
  }
  });
 </script>
</head>

<body>
 ...
</body>

</html>
```

### ![selo da at.js](/help/main/assets/atjs.png) da at.js usando eventos personalizados {#atjs-custom-events}

Use os [eventos personalizados da at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/atjs-custom-events.html?lang=en){target=_blank} para ouvir a resposta do [!DNL Target] e ler os tokens de resposta.

O código de amostra a seguir adiciona um manipulador de evento personalizado da [!DNL at.js] diretamente na página HTML:

```html
<html> 
  <head> 
    .... 
    <script src="at.js"></script> 
    <script> 
      document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function(e) { 
        console.log("Request succeeded", e.detail); 
      }); 
    </script> 
  <head> 
  <body> 
  ... 
  </body> 
</html>
```

## Perguntas frequentes sobre token de resposta {#response-token-faqs}

+++ Qual função é necessária para ativar ou desativar tokens de resposta?

Os tokens de resposta só podem ser ativados ou desativados por usuários com a função de [!DNL Target] **[!UICONTROL Administrador]**.

+++

+++ O que acontece se eu estiver executando o [!DNL Platform Web SDK] 2.6.0 (ou anterior)?

Não há acesso a tokens de resposta.

+++

+++ O que acontece se eu estiver executando a at.js 1.0 (ou anterior)?

Os tokens de resposta estão visíveis, mas a at.js não pode usá-los.

+++

+++ Posso ter [!DNL Target Classic] plug-ins e tokens de resposta ativos ao mesmo tempo?

Os plug-ins e os tokens de resposta estão disponíveis em paralelo. No entanto, os plug-ins do serão descontinuados no futuro.

+++

+++ Os tokens de resposta são entregues por todas as [!DNL Target] respostas ou somente por [!DNL Target] respostas que fornecem uma atividade?

Os tokens de resposta são entregues somente por meio de [!DNL Target] respostas que fornecem uma atividade.

+++

+++ Meu plug-in [!DNL Target Classic] incluiu o JavaScript. Como replicar sua funcionalidade usando tokens de resposta?

Ao migrar para tokens de resposta, esse tipo de JavaScript deve ser mantido na solução de base de código ou de gerenciamento de tags. O código pode ser acionado com [!DNL Platform Web SDK] ou [!DNL at.js] eventos personalizados, transmitindo os valores do token de resposta às funções do JavaScript.

+++

+++ Por que meu perfil ou parâmetro de Atributos do cliente não é exibido na lista de tokens de resposta?

O [!DNL Target] normalmente atualiza parâmetros a cada 15 minutos. A atualização depende da ação do usuário e os dados são atualizados somente quando a página de tokens de resposta é exibida. Quando os parâmetros não são exibidos na lista de tokens de resposta, [!DNL Target] ainda não atualizou os dados.

Um parâmetro também não aparece na lista quando contém caracteres diferentes de caracteres alfanuméricos e sublinhados. Atualmente, somente caracteres alfanuméricos e sublinhados são aceitos.

+++

+++ O token de resposta ainda fornecerá conteúdo se usar um script de perfil excluído ou um parâmetro de perfil?

Os tokens de resposta extraem as informações dos perfis de usuário e, em seguida, as entregam. A exclusão de um script ou parâmetro de perfil não remove as informações dos perfis do usuário, que ainda têm os dados correspondentes ao script de perfil. O token de resposta continua a fornecer o conteúdo. Para usuários que não têm essas informações salvas em seus perfis ou para novos visitantes, o token não é entregue porque os dados não estão presentes em seus perfis.

[!DNL Target] não desliga o token automaticamente. Quando um script de perfil é excluído e o token não deve mais ser entregue, desative o token.

+++

+++ Renomeei meu script de perfil. Por que o token que usa esse script ainda está ativo com o nome antigo?

Conforme explicado na resposta anterior, os tokens de resposta funcionam nas informações de perfil salvas para os usuários. Mesmo quando um script de perfil é renomeado, os usuários que visitaram o site têm o valor do script de perfil antigo salvo em seus perfis, e o token continua a coletar esse valor antigo. Para fornecer conteúdo sobre o novo nome, desative o token anterior e ative o novo token.

+++

+++ Quando os atributos que foram alterados são removidos da lista?

O [!DNL Target] atualiza os atributos em intervalos regulares, e qualquer atributo que não esteja ativado será removido durante a próxima atualização. No entanto, um atributo que foi ativado e removido permanece na lista de atributos até ser desativado. Por exemplo, um script de perfil que foi usado como um token e removido permanece na lista até que o token seja desativado. [!DNL Target] remove da lista apenas os atributos desativados quando eles são excluídos ou renomeados.

+++

## Enviar dados para o Google Analytics {#google-analytics}

As seções a seguir descrevem como enviar dados do [!DNL Target] para o Google Analytics 4. Os dados enviados por tokens de resposta também podem ser enviados para outras integrações de terceiros.

### ![Selo da AEP](/help/main/assets/platform.png) Envio de dados para a Google Analytics via Platform Web SDK {#ga-platform-web-sdk}

Os dados podem ser enviados para o Google Analytics via [!DNL Platform Web SDK] versão 2.6.0 (ou posterior) adicionando o seguinte código à página do HTML.

>[!NOTE]
>
>Verifique se o par chave-valor do token de resposta está sob o objeto `alloy("sendEvent"`.

```javascript
<script async src="https://www.googletagmanager.com/gtag/js?id=TAG_ID"></script>
<script type="text/javascript">
    alloy("sendEvent", {
 
 
    })
    .then(({ renderedPropositions, nonRenderedPropositions }) => {
        // concatenate all the propositions
        const propositions = [...renderedPropositions, ...nonRenderedPropositions];
        // extractResponseTokens() extract the meta from item -> meta
        const tokens = extractResponseTokens(propositions);
        const activityNames = [];
        const experienceNames = [];
        const uniqueTokens = distinct(tokens);
    
    
        uniqueTokens.forEach(token => {
            activityNames.push(token["activity.name"]);
            experienceNames.push(token["experience.name"]);
        });
 
        gtag('config', 'TAG_ID');
        gtag('event', 'action_name', {'eventCategory': 'target',
            'eventAction': experienceNames, 'eventLabel': activityNames
        });
    });
</script>
```

### ![selo da at.js](/help/main/assets/atjs.png) Envio de dados para a Google Analytics via at.js {#ga-atjs}

Os dados podem ser enviados para o Google Analytics via at.js ao adicionar o seguinte código à página do HTML:

```javascript
<script async src="https://www.googletagmanager.com/gtag/js?id=TAG_ID"></script>

<script type="text/javascript">
    document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function(e) {
        var tokens = e.detail.responseTokens;

        if (isEmpty(tokens)) {
            return;
        }

        var activityNames = [];
        var experienceNames = [];
        var uniqueTokens = distinct(tokens);

        uniqueTokens.forEach(function(token) {
            activityNames.push(token["activity.name"]);
            experienceNames.push(token["experience.name"]);
        });

        gtag('config', 'TAG_ID');
        gtag('event', 'action_name', {'eventCategory': 'target',
            'eventAction': experienceNames, 'eventLabel': activityNames
        });
    });

    function isEmpty(val) {
        return (val === undefined || val == null || val.length <= 0) ? true : false;
    }

    function key(obj) {
        return Object.keys(obj)
        .map(function(k) { return k + "" + obj[k]; })
        .join("");
    }

    function distinct(arr) {
        var result = arr.reduce(function(acc, e) {
            acc[key(e)] = e;
            return acc;
        }, {});

        return Object.keys(result)
        .map(function(k) { return result[k]; });
    }
</script>
```

## Depuração {#debugging}

Os tokens de resposta podem ser depurados com o Google Analytics usando o código em [Enviando dados para o Google Analytics via at.js](#ga-atjs).

O equivalente do plug-in ttMeta para fins de depuração pode ser criado ao adicionar o seguinte código à página do HTML:

```javascript
<script type="text/javascript" > 
  document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function (e) { 
    window.ttMETA= typeof(window.ttMETA)!="undefined" ? window.ttMETA : []; 
 
    var tokens=e.detail.responseTokens; 
 
    if (isEmpty(tokens)) { 
      return; 
    } 
     
    var uniqueTokens = distinct(tokens); 
 
    uniqueTokens.forEach(function(token) { 
      window.ttMETA.push({ 
        'CampaignName': token["activity.name"], 
        'CampaignId' : token["activity.id"], 
        'RecipeName': token["experience.name"], 
        'RecipeId': token["experience.id"], 
        'OfferId': token["offer.id"], 
        'OfferName': token["offer.name"], 
        'MboxName': e.detail.mbox}); 
      console.log(ttMETA); 
    }); 
  }); 
 
  function isEmpty(val){ 
    return (val === undefined || val == null || val.length <= 0) ? true : false; 
  } 
 
  function key(obj) { 
     return Object.keys(obj) 
    .map(function(k) { return k + "" + obj[k]; }) 
    .join(""); 
  } 
 
  function distinct(arr) { 
    var result = arr.reduce(function(acc, e) { 
      acc[key(e)] = e; 
      return acc; 
    }, {}); 
   
    return Object.keys(result) 
    .map(function(k) { return result[k]; }); 
  } 
</script>
```

## Vídeo de treinamento {#training-video}

+++ Tokens de resposta e eventos personalizados de at.js

O vídeo a seguir explica como usar tokens de resposta e eventos personalizados de at.js para compartilhar informações de perfil do [!DNL Target] com sistemas de terceiros.

A interface do usuário do menu [!DNL Target] **[!UICONTROL Administração]** (antiga **[!UICONTROL Configuração]**) foi reprojetada para fornecer desempenho aprimorado, reduzir o tempo de manutenção necessário ao lançar novos recursos e melhorar a experiência do usuário em todo o produto. As informações no vídeo estão corretas, mas as opções estão em locais um pouco diferentes. O vídeo menciona `option.name` e `option.id`, que foram substituídos por `offer.name` e `offer.id`, respectivamente.

>[!VIDEO](https://video.tv.adobe.com/v/33346?captions=por_br)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-response-tokens.md}}
