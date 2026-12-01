---
keywords: Visão geral e referência;tipos de atividade;introdução
description: Saiba mais sobre as noções básicas do Adobe Target. Este artigo apresenta você ao Target, seus tipos de atividades e outros recursos.
title: Como usar o Target?
feature: Overview
role: User
level: Beginner
exl-id: c9555d79-d505-41ff-ba4b-ab94793f9efa
TQID: 'https://experienceleague.adobe.com/l4bZ9esCTiZNakTrNp89n5mAeFci5dp0HCLZYV-GleA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: b077c1f1-7e5f-4dbf-a193-70e9fe784bb2
    internal-label: Analytics data
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
  - id: c2923fce-066f-4e68-bc28-ac56b57ccb5c
    internal-label: Custom segments
  - id: ca2e0bf6-f9f8-4b6b-a630-a3c4b1455817
    internal-label: Reusable audiences
  - id: db15a02f-03cd-46fe-a53e-02064cdeadfa
    internal-label: Auto target
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
  - id: f2d0aafb-18af-41a0-a32e-2788eafacc2b
    internal-label: Auto-allocate
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 9cae5f17730b26a3c4f080bb63bbd4a25e4624e0
workflow-type: tm+mt
source-wordcount: '1540'
ht-degree: 84%
---
# Conceitos-chave do Target

Informações sobre os principais conceitos que ajudarão você a entender os recursos e características do [!DNL Adobe Target].

## Atividades e testes {#section_BEA0A0C51A8847579B566060206DE7E8}

Uma atividade determina as experiências que um visitante do site pode ter.

Por exemplo, você pode criar uma atividade que teste duas páginas de aterrissagem diferentes, uma destacando informações sobre sapatos femininos de verão e outra destacando vestuário de verão mais geral. A atividade determina as condições que controlam quando cada uma dessas páginas de aterrissagem será exibida e as métricas que determinam qual página tem maior sucesso. A atividade é configurada para começar e terminar quando condições específicas são atendidas. Essas condições podem incluir iniciar e encerrar a atividade entre datas específicas ou iniciar quando a atividade é aprovada e terminar quando ela é desativada.

Planeje cuidadosamente ao projetar uma atividade. Determine quando a atividade começa e quanto tempo ela dura. Depois, relacione as ofertas e atribua um público-alvo a cada uma.

O Target inclui vários tipos de atividades. A tabela a seguir fornece uma visão geral de cada tipo de atividade com links para ajudá-lo a saber mais. Para ajudá-lo a escolher de maneira mais eficaz o melhor tipo de atividade para suas finalidades, também criamos o [&#x200B; Manual de atividades do Adobe Target](/help/main/c-activities/target-activities-guide.md).

| Tipo de atividade | Descrição |
|--- |--- |
| [Teste A/B](/help/main/c-activities/t-test-ab/test-ab.md) | O Teste A/B compara duas ou mais versões do conteúdo do seu site para ver qual versão melhora suas conversões durante um período de teste pré-especificado.<br>**Observação:** agora você pode incluir [recomendações nas atividades de Teste A/B](/help/main/c-recommendations/recommendations-as-an-offer.md). Essa funcionalidade exige uma [licença do Target Premium](/help/main/c-intro/intro.md#premium). |
| [Alocação automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | A Alocação automática identifica um vencedor entre duas ou mais experiências e realoca automaticamente mais tráfego para o vencedor, a fim de aumentar as conversões enquanto o teste continua a ser executado e aprendido.<br>**Observação:** agora você pode incluir [recomendações nas atividades de Alocação automática](/help/main/c-recommendations/recommendations-as-an-offer.md). Essa funcionalidade exige uma [licença do Target Premium](/help/main/c-intro/intro.md#premium). |
| [Direcionamento automático](/help/main/c-activities/auto-target/auto-target-to-optimize.md)<br>![Target Premium](/help/main/assets/premium.png) | O Direcionamento automático usa aprendizado de máquina avançado para identificar várias experiências definidas pelo profissional de marketing com desempenho elevado. As atividades de Direcionamento automático oferecem a experiência mais personalizada para cada visitante com base em seu perfil de cliente individual e no comportamento de visitantes anteriores com perfis similares, a fim de personalizar o conteúdo e gerar conversões.<br>**Observação:** agora você pode incluir [recomendações nas atividades de Direcionamento automático](/help/main/c-recommendations/recommendations-as-an-offer.md). Essa funcionalidade exige uma [licença do Target Premium](/help/main/c-intro/intro.md#premium). |
| [Uso de dados do Analytics](/help/main/c-activities/t-test-ab/t-test-create-ab/create-a4t.md) (A4T) | Você pode configurar uma atividade para usar o [!DNL Adobe Analytics] como fonte de geração de relatórios. Este tipo de atividade requer a vinculação da sua conta da [!DNL Adobe Experience Cloud] ao [!DNL Analytics] e ao [!DNL Target]. |
| [Teste multivariado](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | O Multivariate Testing (MVT) compara combinações de ofertas em elementos em uma página para determinar qual combinação tem o melhor desempenho para um público-alvo específico e identifica qual elemento afeta mais o sucesso da atividade. |
| [Direcionamento de experiência](/help/main/c-activities/t-experience-target/experience-target.md) | O Direcionamento de experiência (XT) fornece conteúdo a um público específico com base em um conjunto de regras e critérios definidos pelo profissional de marketing.<br>**Observação:** agora você pode incluir [recomendações nas atividades de Direcionamento de experiência](/help/main/c-recommendations/recommendations-as-an-offer.md). Essa funcionalidade exige uma [licença do Target Premium](/help/main/c-intro/intro.md#premium). |
| [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>![Target Premium](/help/main/assets/premium.png) | A Automated Personalization (AP) combina ofertas ou mensagens e usa aprendizagem de máquina avançada para corresponder diferentes variações a cada visitante com base em seu perfil de cliente individual, a fim de personalizar o conteúdo e impulsionar conversões. |
| [Recomendações](/help/main/c-recommendations/recommendations.md)<br>![Target Premium](/help/main/assets/premium.png) | Uma recomendação determina como um produto é sugerido para um usuário do site, dependendo das atividades desse usuário no site.<br>Por exemplo, talvez você queira incentivar as pessoas que compraram uma mochila a pensar em comprar um tênis para caminhada e bastões de marcha. Você pode criar uma recomendação que mostre itens que são frequentemente comprados juntos, usando o algoritmo &quot;Pessoas que compraram isso também compraram aquilo&quot;. Ou talvez você queira incentivar os visitantes a passar mais tempo no seu site de mídia recomendando um vídeo semelhante ao que eles estão assistindo, usando o algoritmo &quot;Pessoas que viram isto viram aquilo&quot;.<br>**Observação:** agora você pode incluir recomendações nas atividades de Teste A/B (incluindo Alocação automática e Direcionamento automático) e Direcionamento de experiência (XT). Consulte [Recomendações como oferta](/help/main/c-recommendations/recommendations-as-an-offer.md). |

## Localizações {#section_F18FBF1ED23340ED9F39C51971A4E874}

Fundamentalmente, uma localização é uma página no site. Pode também referir-se a um local em um aplicativo móvel, um email ou qualquer outro lugar onde você executa uma otimização.

Os locais são essenciais para as atividades e experiências. Você pode decidir se um local executará uma, ambas ou nenhuma das funções a seguir:

* Exibir e trocar conteúdo para visitantes.
* Registrar em log o comportamento do visitante.

No [!DNL Target Standard], um local pode ser qualquer elemento em uma página, desde que a página contenha uma única linha de código que habilite o [!DNL Target] na seção `<head>` de cada página que você deseja rastrear. Essa linha de código chama as bibliotecas JavaScript necessárias para coletar informações e oferecer experiências direcionadas aos visitantes.

As localizações são combinadas aos públicos-alvos para fornecer um número quase infinito de opções para direcionar informações para os clientes. Por exemplo, se um visitante nunca tiver visitado o site antes, você poderá exibir um cupom de desconto para novos clientes. Da mesma forma, a página poderá ser alterada para exibir ofertas mais otimizadas para clientes que retornam.

Você também pode usar locais para rastrear o progresso de um visitante em seu site. Você também pode usar os locais para rastrear se o visitante conclui uma métrica de sucesso específica, como adicionar um item ao carrinho de compras ou concluir uma compra.

## Experiências e designs de página {#section_B806FB752EC1470784755C1EB3D4AC70}

Uma experiência, às vezes chamada de fórmula, define o conteúdo que é exibido na página, bem como os outros elementos da página, como links.

Uma experiência determina qual oferta é exibida em um determinado local quando condições específicas de direcionamento forem cumpridas. Por exemplo, a experiência determina que, quando um visitante visitar seu site a partir de Utah, uma oferta de envio em dois dias seja exibida em uma mbox no topo da página. A experiência também determina que, quando um novo visitante visualiza a página, um desconto de 10% aparece no mesmo local.

Uma experiência consiste em ofertas, ativos de imagem ou outros elementos HTML (como links) que aparecem na página para ajudar a direcionar o visitante para o resultado desejado. O [!DNL Target] combina locais, ofertas e experiências para determinar qual conteúdo é exibido em seu site durante um teste específico.

Uma experiência também pode ser um design de página diferente. Por exemplo, uma experiência pode ter um conjunto de links na parte superior da página, onde outra experiência tem links diferentes ou os mesmos links organizados em uma ordem diferente. Talvez você queira testar se uma imagem é mais importante do que outra, ou se um anúncio tem maior probabilidade de receber um clique perto da parte superior da sua página ou em um local diferente.

O [!DNL Target] otimiza experiências para cada um dos visitantes nos pontos de contato digitais e para testar experiências diferentes para determinar o que terá maior sucesso. Ao planejar cuidadosamente o direcionamento das experiências, você pode garantir que os visitantes do seu site vejam as ofertas mais relevantes nos locais certos na sua página, melhorando suas chances de uma visita bem-sucedida.

## Ofertas {#section_973D4CC4CEB44711BBB9A21BF74B89E9}

Uma oferta é o conteúdo exibido nas suas páginas da Web durante campanhas ou atividades.

Ao testar suas páginas da Web, você mede o sucesso de cada experiência com diferentes ofertas em seus locais.

Uma oferta pode conter tipos diferentes de conteúdo, incluindo:

* Imagem
* Texto
* HTML
* Link
* Botão

Por exemplo, uma página da Web pode exibir uma de duas ofertas, dependendo se o visitante já esteve no site antes.

Uma *experiência* determina qual conteúdo será exibido quando condições específicas forem cumpridas.

## Públicos-alvo {#section_3F32DA46BDF947878DD79DBB97040D01}

Otimize o conteúdo de destino para os participantes da atividade que atenderem aos critérios específicos.

Os públicos-alvo definem a meta para sua atividade e são usados em qualquer lugar em que o direcionamento estiver disponível.

Os públicos-alvo do [!DNL Target] são um conjunto definido de critérios de visitante. As ofertas podem ser direcionadas a públicos-alvo específicos (ou segmentos). Somente os visitantes que pertencerem a esse público-alvo visualizarão a experiência direcionada a eles.

Por exemplo, talvez você queira direcionar uma atividade a um público-alvo constituído por visitantes que usam um determinado navegador ou sistema operacional.

Ou sua atividade deve ser direcionada aos visitantes de uma região geográfica ou a pessoas que acessam sua página usando determinado mecanismo de busca.

É possível salvar os públicos-alvos para reutilização em várias atividades ou eles podem ser criados para uma atividade específica.

| Tipo de público-alvo | Descrição |
|--- |--- |
| Públicos-alvo reutilizáveis | Os públicos-alvos reutilizáveis podem ser selecionados para qualquer atividade. A mudança de um desses públicos-alvo é refletida para todas as atividades que o utilizam. |
| Segmentos personalizados | Segmentos personalizados (conhecidos também como segmentos específicos de campanha) são específicos de uma campanha no Target Classic. Eles são criados como parte da campanha e não podem ser reutilizados em outras campanhas. |
| Públicos-alvo compartilhados | Os públicos-alvo podem ser compartilhados nas soluções [!DNL Adobe Experience Cloud]. Consulte o [Audiences](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=pt-BR) para ver mais exemplos. |

Para obter informações sobre como o perfil do visitante acompanha informações sobre visitantes do site, consulte [Perfis de visitante](/help/main/c-target/c-visitor-profile/visitor-profile.md#concept_5E53D1A6DF224D7BAE76F4AE390B9DA1).

## Vídeos de treinamento:

Os vídeos a seguir contêm mais informações sobre os conceitos discutidos neste artigo.

### Tipos de atividades (9:03) ![Selo de visão geral](/help/main/assets/overview.png)

Este vídeo explica os tipos de atividade disponíveis no [!DNL Target Standard/Premium].

* Descreva os tipos de atividade incluídos no [!DNL Adobe Target]
* Selecione o tipo de atividade apropriado para atingir suas metas
* Descreva o fluxo de trabalho guiado em três etapas que se aplica a todos os tipos de atividade

>[!VIDEO](https://video.tv.adobe.com/v/31290?captions=por_br)

### Uso do Audiences na Adobe Target (6:21) ![Selo de visão geral](/help/main/assets/overview.png)

Este vídeo explica como usar os públicos-alvo no [!DNL Target Standard/Premium].

* Explique o termo &quot;público-alvo&quot;
* Explicar as duas maneiras como o público-alvo é usado para otimização
* Encontre públicos-alvo na lista de públicos-alvo
* Segmente uma atividade para um público-alvo
* Use públicos-alvo para relatórios passivos em uma atividade

>[!VIDEO](https://video.tv.adobe.com/v/30984?captions=por_br)

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-key-concepts.md}}
