---
keywords: spa vec;getOffers;applyOffers;A4T;entrega de página;exibições
description: Saiba como recuperar Exibições com dados de perfil atualizados, usar o A4T e definir as configurações de Entrega de Página para o Adobe [!DNL Target] SPA VEC.
title: Tópicos avançados do SPA VEC
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: df418dc5-f41a-4094-b463-18e1a050c898
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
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
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1379069678c1705b3268c68de6c1999878eebd78
workflow-type: tm+mt
source-wordcount: '1327'
ht-degree: 2%
---
# Tópicos avançados do SPA VEC {#spa-advanced-topics}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como recuperar Exibições com dados de perfil atualizados, usar o Analytics for Target (A4T) e definir as configurações de Entrega de Página para o SPA VEC.

>[!ENDSHADEBOX]

## Recuperar exibições com dados de perfil atualizados {#getoffers-applyoffers}

Com a at.js 2.x, todas as Exibições e ações são armazenadas em cache quando o site é carregado, para que as ações subsequentes do usuário não acionem chamadas do servidor para recuperar ofertas. Para recuperar as Exibições que dependem dos dados de perfil mais atualizados, que podem ter sido alteradas pelas ações subsequentes do usuário, chame `getOffers()` e `applyOffers()` com o público-alvo ou os dados de perfil mais recentes.

+++ Exemplo: um SPA de telecom

Por exemplo, uma empresa de telecomunicações tem um SPA que usa a at.js 2.x e os seguintes objetivos:

* Para um usuário desconectado ou anônimo, mostre a promoção da empresa mais recente, como uma oferta principal de &quot;Primeiro mês gratuito&quot; em `http://www.telecom.com/home`.
* Para um usuário conectado, mostre uma oferta promocional de atualização para usuários cujos contratos estão surgindo, como &quot;Você está qualificado para receber um telefone gratuito!&quot; em `http://www.telecom.com/loggedIn/home`.

Os desenvolvedores nomeiam as Exibições e chamam `triggerView()` da seguinte maneira:

* Para `http://www.telecom.com/home`, o nome da Exibição é &quot;Página Inicial Desconectada&quot;, e `triggerView("Logged Out Home")` é chamado.
* Para `http://www.telecom.com/loggedIn/home`, o nome da Exibição é &quot;Logon conectado&quot;, e `triggerView("Logged In Home")` é chamado na alteração da rota.

Os profissionais de marketing executam as seguintes atividades A/B no VEC:

* Uma atividade A/B com a oferta &quot;Primeiro mês gratuito&quot;, para públicos-alvo com o parâmetro &quot;`loggedIn= false`&quot;, exibido em `http://www.telecom.com/home`, onde o nome da Exibição está Desconectado do Início.
* Uma atividade A/B com a variável &quot;Você está qualificado para receber um telefone gratuito!&quot; oferta, para públicos-alvo com o parâmetro &quot;`loggedIn=true`&quot;, exibido em `http://www.telecom.com/loggedIn/home`, onde o nome da Exibição é Logon no Início.

Considere o seguinte fluxo de usuários:

1. Um usuário anônimo desconectado chega à página.
1. Com a at.js 2.x, o parâmetro &quot;`loggedIn = false`&quot; é transmitido no carregamento da página para recuperar todas as Exibições das atividades ativas qualificadas para esse parâmetro.
1. A at.js 2.x recupera a Exibição de início desconectada e a ação que mostra a oferta &quot;Primeiro mês gratuito&quot;, e a armazena no cache.
1. Quando `triggerView("Logged Out Home")` é invocado, a oferta &quot;Primeiro Mês Gratuito&quot; é recuperada do cache e exibida sem uma chamada de servidor.
1. O usuário clica em **Fazer logon** e fornece credenciais.
1. O site é um SPA, portanto, não ocorre carregamento de página completo. O usuário é encaminhado para `http://www.telecom.com/loggedIn/home`.

O problema ocorre nesse ponto. O código que invoca `triggerView("Logged In Home")` é colocado na alteração da rota. Ela instrui a at.js 2.x a recuperar a Exibição e as ações do cache, mas a única Exibição no cache é o Logout da página inicial. A Exibição Conectado à Página Inicial deve ser recuperada para mostrar &quot;Você está qualificado para receber um telefone gratuito!&quot; oferta. Além disso, todas as ações subsequentes são executadas de uma perspectiva conectada, de modo que também devem resultar em ofertas personalizadas para usuários conectados.

As funções `getOffers()` e `applyOffers()` da at.js 2.x resolvem esse problema:

```javascript
adobe.target.getOffers({
  request: {
  prefetch: {
    "views": [
      {
        "parameters": {
          "loggedIn": true
        },
      }
    ]
  },
});
```

Passar a resposta de `getOffers()` para `applyOffers()`. Todas as exibições e ações associadas a &quot;loggedIn = true&quot; atualizam o cache do at.js. Ou seja, a at.js 2.x recupera Exibições, ações e ofertas com os dados do público-alvo mais atualizados sob demanda.

+++

## Analytics for Target (A4T) {#spa-a4t}

A at.js 2.x oferece suporte ao A4T para SPAs por meio da função `triggerView()`, desde que o Adobe Analytics e o Serviço de ID de visitante da Experience Cloud estejam implementados. O diagrama a seguir mostra o fluxo e a tabela descreve cada etapa.

![Fluxo do Target](/help/main/c-experiences/assets/atjs-spa-flow.png)

| Etapa | Descrição |
| --- | --- |
| 1 | `triggerView()` é chamado no SPA para renderizar uma Exibição e aplicar as ações que modificam os elementos visuais associados à Exibição. |
| 2 | O conteúdo direcionado para a Exibição é lido do cache. |
| 3 | O conteúdo direcionado é revelado o mais rápido possível, sem cintilação do conteúdo padrão. |
| 4 | Uma solicitação de notificação é enviada para a Loja do perfil do Target para contar o visitante nas métricas de atividade e incremento. |
| 5 | Os dados do Analytics são enviados aos Servidores de coleta de dados. |
| 6 | Os dados do Target são correspondidos aos dados do Analytics por meio da SDID, e processados no armazenamento de relatórios do Analytics. Em seguida, os dados do Analytics podem ser exibidos no Analytics e no Target pelos relatórios do A4T. |

>[!NOTE]
>
>Para evitar o envio de uma notificação ao Adobe Analytics para contagem de impressões sempre que uma Exibição for acionada, passe `{page: false}` para a função `triggerView()`. Essa opção impede contagens de impressões infladas quando uma Exibição é acionada várias vezes para um componente renderizado constantemente. Por exemplo:
>
>`adobe.target.triggerView("PRODUCTS-PAGE-2", {page:false})`

## Configurações de entrega de página para o SPA VEC {#page-delivery-settings}

As configurações de **[!UICONTROL Entrega de página]** definem as regras que determinam quando uma atividade [!DNL Target] é qualificada e executada para um público-alvo. Para abri-los do fluxo de trabalho de criação de atividade guiada de três etapas do VEC, vá para a etapa **[!UICONTROL Experiências]** e clique em **[!UICONTROL Configurar]** (ícone de engrenagem) > **[!UICONTROL Entrega de página]**.

![Caixa de diálogo de opções de Entrega de página](/help/main/c-experiences/assets/page-delivery.png)

Com as configurações de **[!UICONTROL Entrega de página]** mostradas acima, uma atividade [!DNL Target] é qualificada e executada quando um visitante acessa diretamente `https://www.adobe.com/br` *ou* em qualquer URL que contenha `https://www.adobe.com/br/products`. Essa configuração funciona para qualquer aplicativo de várias páginas no qual cada interação com a página chama um recarregamento de página, pois a at.js recupera as atividades qualificadas para o URL ao qual o usuário navega.

Os SPAs funcionam de forma diferente, portanto, as configurações de **[!UICONTROL Entrega de página]** devem ser definidas de forma a permitir que todas as ações sejam aplicadas às Exibições definidas na atividade de SPA VEC.

### Exemplo de caso de uso

Neste exemplo, as seguintes alterações foram feitas:

![Painel de Modificações de SPA VEC](/help/main/c-experiences/assets/page-delivery-example.png)

* A cor do plano de fundo foi alterada no Modo de Exibição Inicial, localizado na URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`.
* A cor do botão foi alterada na Exibição de Produtos, localizada na URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`.

Considere o caso em que as configurações de **[!UICONTROL Entrega de página]** incluem apenas `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/` em um SPA com at.js 2.*x*.

![Caixa de diálogo Entrega de página](/help/main/c-experiences/assets/spa-page-delivery.png)

A ilustração a seguir mostra o fluxo do Target para uma solicitação de carregamento de página na at.js 2.*x*.

![Fluxo do Target - Solicitação de carregamento de página da at.js 2.0](/help/main/c-experiences/assets/page-load-request.png)

+++ Jornada de usuário 1

* Um usuário navega diretamente para `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`.
* O at.js 2.*x* consulta a Edge para descobrir se alguma atividade deve ser executada para esse URL.
* Na etapa 6, o Edge [!DNL Target] retorna as ações para as Exibições de Página Inicial e Produtos, para que sejam armazenadas em cache no navegador.

**Resultado**: o usuário vê a cor de fundo verde na exibição Início. Quando o usuário navega para `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`, a cor de fundo azul do botão é exibida, pois a ação é armazenada em cache no navegador no Modo de Exibição de Produtos.

Navegar até a página Produtos não acionou um carregamento de página.

+++

+++ Jornada do usuário 2

* Um usuário navega diretamente para `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`.
* O at.js 2.*x* consulta a Edge para descobrir se alguma atividade deve ser executada para esse URL.
* Nenhuma atividade se qualifica para esse URL.
* Nenhuma atividade se qualifica, portanto, nenhuma ação ou Exibição é armazenada em cache para at.js 2.*x* acionar.

**Resultado**: mesmo quando `triggerView()` é definido para a exibição Produtos e uma ação é feita na exibição Produtos no SPA VEC, a ação esperada não é exibida. Nenhuma regra nas configurações de **[!UICONTROL Entrega de Página]** inclui `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`.

+++

### Prática recomendada

Os usuários podem acessar qualquer URL de um SPA e navegar para qualquer outra página, o que dificulta o gerenciamento da jornada do usuário. Especifique uma regra de **[!UICONTROL Entrega de página]** que inclua a URL base, para que a regra cubra todo o SPA. Em seguida, não há necessidade de considerar todas as jornadas e caminhos que um usuário pode tomar para chegar a uma página em que uma atividade de Teste A/B ou Direcionamento de experiência (XT) é executada.

Por exemplo, para resolver o problema do exemplo anterior, especifique a URL base nas configurações de **[!UICONTROL Entrega de página]**.

![Caixa de diálogo Entrega de página](/help/main/c-experiences/assets/conclusion.png)

Com essa regra, as ações são aplicadas sempre que um visitante acessa o SPA e, em seguida, navega até a Página inicial ou Exibição de produtos.

Sempre que uma ação é adicionada a uma Exibição no SPA VEC, uma mensagem pop-up lembra o usuário de considerar as regras de **[!UICONTROL Entrega de página]**. A mensagem é exibida quando a primeira ação é adicionada a uma Exibição para cada nova atividade e ajuda a garantir que todos na organização saibam aplicar essas regras corretamente.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-advanced-topics.md}}
