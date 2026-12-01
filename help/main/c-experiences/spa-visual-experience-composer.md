---
keywords: spa vec;react;angular;react.js;spa visual experience composer;opções de spa do experience composer;single page apps;single-page-app;spa;opções do mobile experience;exibição do target
description: Saiba como usar o SPA VEC no Adobe [!DNL Target] para criar testes e personalizar conteúdo em SPAs de forma autônoma, sem dependências de desenvolvimento contínuas.
title: Introdução ao SPA Visual Experience Composer
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: fd3dcfaa-e5c6-45a1-8229-9c206562e5b0
TQID: 'https://experienceleague.adobe.com/SilMhoqEp7o5GvyO2vzBt83e8EmiULUvo14Y-E-PcJA'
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
source-wordcount: '1030'
ht-degree: 13%
---
# Introdução ao SPA Visual Experience Composer {#spa-vec}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como usar o [!DNL Adobe Target] **[!UICONTROL Visual Experience Composer]** (VEC) para criar atividades de Teste A/B e Direcionamento de experiência em aplicativos de página única.

>[!ENDSHADEBOX]

O **[!UICONTROL Visual Experience Composer]** (VEC) fornece aos profissionais de marketing uma maneira autônoma de criar atividades e personalizar experiências em aplicativos de várias páginas tradicionais, por meio da mbox global do [!DNL Adobe Target]. Essa abordagem depende da recuperação de ofertas no carregamento da página ou por meio de chamadas de servidor subsequentes, o que introduz a latência, como mostrado no diagrama a seguir. Para aplicativos de página única (SPAs), essa latência diminui a experiência do usuário e o desempenho do aplicativo.

![Ciclo de vida tradicional e ciclo de vida de SPA](/help/main/c-experiences/assets/trad-vs-spa.png)

O VEC for SPAs permite que os profissionais de marketing criem testes e personalizem conteúdo em SPAs sem dependências de desenvolvimento contínuas. Ela pode ser usada para criar atividades de [Teste A/B](/help/main/c-activities/t-test-ab/test-ab.md) e [Direcionamento de experiência](/help/main/c-activities/t-experience-target/experience-target.md) (XT) em estruturas populares, como o React e o Angular.

## Exibições e aplicativos de página única {#spa-views}

O VEC for SPAs depende de um conceito chamado Exibições: um grupo lógico de elementos visuais que, juntos, constituem uma experiência de SPA. Um SPA é considerado para fazer a transição por meio de Exibições, em vez de URLs, com base nas interações do usuário. Uma Exibição pode representar um site inteiro ou um grupo de elementos visuais em um site.

A tabela a seguir lista exemplos de Exibições de um site de comércio eletrônico hipotético implementadas no React. Os links abrem o site de demonstração em uma nova guia do navegador.

<table>
<thead><tr><th>Página</th><th>O que a Exibição cobre</th><th>Nome da exibição</th><th>Exemplo</th></tr></thead>
<tbody>
<tr><td>Site inicial</td><td>O site inicial completo, que inclui uma imagem principal que promove uma venda de Páscoa e os produtos mais recentes.</td><td><code>home</code></td><td><img src="/help/main/c-experiences/assets/home.png" alt="Captura de tela do site inicial" width="600"></td></tr>
<tr><td>Site do produto</td><td>A página de produtos inteira ou os quatro produtos mostrados nessa página quando são agrupados como uma Exibição.</td><td><code>products</code></td><td><img src="/help/main/c-experiences/assets/product-site.png" alt="Captura de tela do site do produto" width="600"><img src="/help/main/c-experiences/assets/product-site-2.png" alt="Captura de tela do site do produto com os quatro produtos agrupados como uma Exibição" width="600"></td></tr>
<tr><td>Site do produto após clicar em <strong>Carregar Mais</strong></td><td>Somente a segunda linha de produtos. O URL não é alterado.</td><td><code>PRODUCTS-PAGE-2</code></td><td><img src="/help/main/c-experiences/assets/product-site-3.png" alt="Captura de tela do site do produto com a segunda linha de produtos" width="600"></td></tr>
<tr><td>Check-out</td><td>As opções de delivery (delivery normal ou delivery expresso).</td><td><code>View Delivery Preferences</code></td><td><img src="/help/main/c-experiences/assets/checkout.png" alt="Captura de tela de check-out" width="600"></td></tr>
<tr><td>Check-out com <strong>Entrega normal</strong> selecionado</td><td>Uma visualização para cada preferência de entrega, para personalizar o conteúdo dependendo da seleção.</td><td><code>Normal Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-normal.png" alt="Captura de tela com a opção Entrega normal selecionada" width="600"></td></tr>
<tr><td>Check-out com <strong>Entrega expressa</strong> selecionada</td><td>Uma visualização para cada preferência de entrega, para personalizar o conteúdo dependendo da seleção.</td><td><code>Express Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-express.png" alt="Captura de tela de check-out com a opção Entrega expressa selecionada" width="600"></td></tr>
</tbody>
</table>

Com essas Exibições, os profissionais de marketing podem executar um Teste A/B para descobrir se a alteração da cor de um botão de azul para vermelho quando a **[!UICONTROL Entrega expressa]** é selecionada aumenta as conversões, em comparação com a manutenção do botão azul para ambas as opções de entrega.

## Configurar e usar o SPA VEC {#spa-vec-workflow}

O uso do VEC em um SPA envolve uma configuração de desenvolvedor única, seguida pela criação de atividades pelos profissionais de marketing. As páginas a seguir descrevem a configuração do desenvolvedor e os cenários avançados, e a próxima seção descreve como criar atividades do:

* [Implementar exibições para o SPA VEC](/help/main/c-experiences/spa-implement-views.md): instale a at.js 2.x e chame `triggerView()` para cada exibição.
* [Tópicos avançados do SPA VEC](/help/main/c-experiences/spa-advanced-topics.md): recupere Exibições com dados de perfil atualizados, use o Analytics for Target (A4T) e defina as configurações de Entrega de página.

## Criar atividades no VEC {#create-spa-activities}

Quando `adobe.target.triggerView()` é implementado no SPA com os nomes de Exibição passados como parâmetros (consulte [Implementar Exibições para o SPA VEC](/help/main/c-experiences/spa-implement-views.md)), o VEC detecta essas Exibições e os usuários podem criar ações e modificações para suas atividades A/B ou XT.

>[!NOTE]
>
>O VEC for SPAs é o mesmo VEC usado nas páginas da Web regulares. Recursos adicionais estão disponíveis quando um SPA que implementa o `triggerView()` é aberto.

Duas melhorias no painel [Modificações](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md) e nas ações permitem que o VEC funcione com SPAs.

* Painel de **Modificações:** o painel **[!UICONTROL Modificações]** captura as ações criadas para uma Exibição e agrupa todas as ações de uma Exibição nessa Exibição.
* **Ações:** clicar em uma ação realça o elemento do site ao qual a ação se aplica. Cada ação criada em uma Exibição tem um menu, que é aberto com **[!UICONTROL Mais]** (**...**) com as opções mostradas na captura de tela a seguir.

![Painel de modificações](/help/main/c-experiences/assets/modifications.png)

| Opção | Descrição |
| --- | --- |
| Info | Exibe os detalhes da ação. |
| Editar | Edita as propriedades da ação diretamente. |
| Aplicar a mais visualizações | Aplica a ação a uma ou mais Exibições que existem no painel **[!UICONTROL Modificações]**, ou a uma ou mais Exibições que foram pesquisadas e navegadas no VEC. A ação não precisa existir no painel **[!UICONTROL Modificações]**.<br>**Observação**: após esta operação, navegue até o Modo de Exibição no VEC com **[!UICONTROL Procurar]** para verificar se a ação é válida. Um erro é exibido quando a ação não pode ser aplicada à Exibição. |
| Excluir modificação | Exclui a ação. |

>[!NOTE]
>
>Muitas ações podem ser executadas antes que a página seja carregada no VEC ou até mesmo quando a página não é carregada. Ações que não podem ser editadas antes que o site seja carregado estão desabilitadas na interface.

Para ver cenários mais avançados, consulte [Tópicos avançados do SPA VEC](/help/main/c-experiences/spa-advanced-topics.md).

## Atividades com suporte

| Tipo de atividade | Suportado? |
| --- | --- |
| [Teste A/B](/help/main/c-activities/t-test-ab/test-ab.md) | Sim |
| [Recommendations como uma oferta](/help/main/c-recommendations/recommendations-as-an-offer.md)<br>em atividades Teste A/B e Direcionamento de experiência (XT) | Sim |
| [Alocação automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Sim |
| [Direcionamento de experiência](/help/main/c-activities/t-experience-target/experience-target.md) | Sim |
| [Teste multivariado](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Não |
| [Direcionamento automático](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Não |
| [Personalização automatizada](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | Não |
| [Recomendações](/help/main/c-recommendations/recommendations.md) | Não |

O SPA VEC não é compatível com o Direcionamento automático, mas as atividades A/B de Direcionamento automático ainda podem ser executadas em um site em que a at.js 2.x esteja instalada e `triggerView()` esteja implementada.

## Integrações compatíveis

| Integração | Suportado? |
| --- | --- |
| [Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) | Sim |
| [Públicos-alvo da Experience Cloud](/help/main/c-integrating-target-with-mac/mmp.md) | Sim |
| [Atributos do cliente](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/customer-attributes.html?lang=pt-BR){target=_blank} | Sim |
| [Fragmentos de experiência do AEM](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) | Sim |

## Recursos compatíveis {#supported-features}

| Recurso | Suportado? |
| --- | --- |
| [Áreas de trabalho e propriedades](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) | Sim |
| [Links de Controle de qualidade](/help/main/c-activities/c-activity-qa/activity-qa.md) | Sim |
| [Experience Composer baseado em formulário](/help/main/c-experiences/form-experience-composer.md) | Não |
| [Código personalizado](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md) | Sim |
| [Opções de VEC](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md) | Todos |
| [Rastreamento de cliques](/help/main/c-activities/r-success-metrics/click-tracking.md) | Sim |
| [Disponibilização de várias atividades](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md) | Sim |

## Vídeo de treinamento: uso do VEC para SPAs no Adobe Target

>[!VIDEO](https://video.tv.adobe.com/v/34802?captions=por_br)

Para obter mais informações, consulte [Uso do Visual Experience Composer para Single Page Application (SPA VEC) no Adobe Target](https://helpx.adobe.com/target/kt/using/visual-experience-composer-for-single-page-applications-feature-video-use.html).

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-visual-experience-composer.md}}
