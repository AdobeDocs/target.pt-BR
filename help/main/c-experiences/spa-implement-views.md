---
keywords: spa vec;triggerView;views;at.js 2.x;react;single page apps
description: Saiba como instalar a at.js 2.x e chamar triggerView() nas Exibições de um aplicativo de página única para que os profissionais de marketing possam usá-las no VEC do Adobe [!DNL Target].
title: Implementar exibições para o SPA VEC
feature: Visual Experience Composer (VEC)
role: Developer
level: Experienced
exl-id: 2eadb51c-4532-44af-8489-af74e9c8d130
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
source-wordcount: '604'
ht-degree: 4%
---
# Implementar exibições para o SPA VEC {#implement-views}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como instalar a at.js 2.x e chamar `triggerView()` sobre as Exibições de um aplicativo de página única, para que os profissionais de marketing possam usá-las no [!DNL Adobe Target] **[!UICONTROL Visual Experience Composer]** (VEC).

>[!ENDSHADEBOX]

O VEC detecta somente as Exibições definidas no código do SPA. Essa configuração de desenvolvedor única disponibiliza as Exibições para os profissionais de marketing, que as usam para executar testes A/B e XT no VEC.

## Instalar a at.js 2.x

A at.js 2.x foi desenvolvida para SPAs. As versões anteriores da at.js não são compatíveis com Exibições e o VEC para SPAs.

Baixe a at.js 2.x da interface [!DNL Target], em **[!UICONTROL Administração]** > **[!UICONTROL Implementação]**.

![Caixa de diálogo Detalhes da implementação](/help/main/c-experiences/assets/imp-200.png)

A at.js 2.x também pode ser implantada por meio de tags na [Adobe Experience Platform](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-using-adobe-launch.html?lang=pt-BR){target=_blank}. No entanto, a extensão [!DNL Adobe Target] para tags não está atualizada ou não tem suporte no momento.

## Chame triggerView() em cada Exibição {#trigger-view}

Depois que as Exibições de SPA que executam um teste A/B ou XT forem definidas, chame a função [triggerView()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-triggerview-atjs-2.html){target=_blank} da at.js 2.x para cada Exibição, com o nome da Exibição passado como um parâmetro. Essa chamada permite que os profissionais de marketing projetem e executem testes para essas Exibições no VEC.

Quando `triggerView()` não é chamado para uma Exibição, o VEC não detecta essa Exibição, portanto, os profissionais de marketing não podem usá-la em um teste A/B ou XT.

**`adobe.target.triggerView(viewName, options)`**

A função usa dois parâmetros:

* `viewName` (Cadeia de caracteres, obrigatório): qualquer cadeia de caracteres que represente a Exibição. Esse nome é exibido no painel **[!UICONTROL Modificações]** do VEC, onde os profissionais de marketing criam ações e executam suas atividades A/B e XT. O nome deve atender às seguintes regras:

  * Ele não tem espaços à direita e não está vazio.
  * É exclusivo para todas as páginas.
  * Ele não inicia nem termina com `/` (veja o aviso abaixo).
  * A mesma Exibição não é acionada consecutivamente várias vezes com a opção `{page: true}`.

* `options` (Objeto, opcional): contém a seguinte opção:

  * `page` (Booleano, opcional): controla se a chamada conta como uma impressão. A tabela a seguir lista os valores.

>[!WARNING]
>
>O nome da Exibição geralmente é extraído do caminho da URL, e &quot;inicial&quot; e &quot;`/home`&quot; são nomes de Exibição diferentes.

| Valor `page` | Efeito |
|---|---|
| **TRUE** (padrão) | As notificações são enviadas aos servidores do Edge para aumentar a contagem de impressões. |
| **FALSE** | As notificações não são enviadas para aumentar a contagem de impressões. Use esse valor para renderizar novamente apenas um componente de uma página com uma oferta. |

Os exemplos a seguir chamam `triggerView()` no React para o SPA hipotético de comércio eletrônico.

+++ Site inicial

Para executar testes A/B em todo o site inicial, a Exibição pode ser chamada de &quot;inicial&quot;, que é extraída do URL.

![Site inicial no React](/help/main/c-experiences/assets/react1.png)

```javascript
function targetView() {
  var viewName = window.location.hash; // or use window.location.pathName if router works on path and not hash

  viewName = viewName || 'home'; // view name cannot be empty

  // Sanitize viewName to get rid of any trailing symbols derived from URL
  if (viewName.startsWith('#') || viewName.startsWith('/')) {
    viewName = viewName.substr(1);
  }

  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

// react router v4
const history = syncHistoryWithStore(createBrowserHistory(), store);
history.listen(targetView);

// react router v3
<Router history={hashHistory} onUpdate={targetView} >
```

+++

+++ Site do produto

Para personalizar a segunda linha do site do produto, por exemplo, alterando a cor do rótulo de preço para vermelho depois que um visitante clica em **[!UICONTROL Carregar mais]**, a Exibição é acionada quando o botão é clicado.

![Site de produtos no React](/help/main/c-experiences/assets/react4.png)

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Products extends Component {
  render() {
    return (
      <button type="button" onClick={this.handleLoadMoreClicked}>Load more</button>
    );
  }

  handleLoadMoreClicked() {
    var page = this.state.page + 1; // assuming page number is derived from component's state
    this.setState({page: page});
    targetView('PRODUCTS-PAGE-' + page);
  }
}
```

+++

+++ Check-out

Para personalizar o conteúdo de acordo com a preferência de entrega selecionada, uma Exibição é criada para cada preferência: &quot;Entrega normal&quot; quando **[!UICONTROL Entrega normal]** é selecionado e &quot;Entrega expressa&quot; quando **[!UICONTROL Entrega expressa]** é selecionado.

![Check-out no React](/help/main/c-experiences/assets/react6.png)

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Checkout extends Component {
  render() {
    return (
      <div onChange={this.onDeliveryPreferenceChanged}>
        <label>
          <input type="radio" id="normal" name="deliveryPreference" value={"Normal Delivery"} defaultChecked={true}/>
          <span> Normal Delivery (7-10 business days)</span>
        </label>

        <label>
          <input type="radio" id="express" name="deliveryPreference" value={"Express Delivery"}/>
          <span> Express Delivery* (2-3 business days)</span>
        </label>
      </div>
    );
  }
  onDeliveryPreferenceChanged(evt) {
    var selectedPreferenceValue = evt.target.value;
    targetView(selectedPreferenceValue);
  }
}
```

+++

Depois que as Exibições forem implementadas, os profissionais de marketing poderão criar atividades para eles. Para obter mais informações, consulte [Criar atividades no VEC](/help/main/c-experiences/spa-visual-experience-composer.md#create-spa-activities).

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-implement-views.md}}
