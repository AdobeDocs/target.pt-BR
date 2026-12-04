---
keywords: Visão geral e referência;tipos de atividade;introdução
description: Saiba mais sobre as noções básicas do Adobe Target. Este artigo apresenta você ao Target, seus tipos de atividades e outros recursos.
title: Conceitos-chave do Target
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
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '1365'
ht-degree: 20%
---

# Conceitos-chave do Target {#target-key-concepts}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba mais sobre os principais conceitos do [!DNL Adobe Target]: atividades, locais, experiências, ofertas e públicos.

>[!ENDSHADEBOX]

Esses conceitos são os blocos de construção de cada teste e personalização em [!DNL Adobe Target]. Entender o que cada um descreve facilita o planejamento de atividades e a visualização de como elas trabalham em conjunto.

## Atividades e testes {#activities-and-tests}

Uma atividade determina as experiências que um visitante do site pode ter.

Por exemplo, uma atividade pode testar duas landing pages: uma que destaca sapatos femininos de verão e outra que destaca roupas de verão mais gerais. A atividade determina as condições que controlam quando cada página é exibida e as métricas que determinam qual página é mais bem-sucedida. A atividade começa e termina quando condições específicas são atendidas, como datas específicas ou aprovação da atividade e sua desativação posterior.

Planeje cuidadosamente ao projetar uma atividade. Determine quando a atividade começa e quanto tempo ela dura, então liste as ofertas e atribua um público-alvo a cada uma.

### Tipos de atividades {#activity-types}

[!DNL Target] inclui vários tipos de atividades. A tabela a seguir fornece uma visão geral de cada tipo, com links para saber mais. Para ajudar a escolher o melhor tipo de atividade, a equipe do [!DNL Target] também criou o [Guia de Atividades do Adobe Target](/help/main/c-activities/target-activities-guide.md).

| Tipo de atividade | Descrição |
|---|---|
| [Teste A/B](/help/main/c-activities/t-test-ab/test-ab.md) | Compara duas ou mais versões do conteúdo do site para ver qual versão melhora mais conversões durante um período de teste pré-especificado. |
| [Alocação automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Identifica um vencedor entre duas ou mais experiências e realoca automaticamente mais tráfego para o vencedor a fim de aumentar as conversões, enquanto o teste continua a ser executado e aprendido. |
| [Direcionamento automático](/help/main/c-activities/auto-target/auto-target-to-optimize.md)<br>![Target Premium](/help/main/assets/premium.png) | Usa aprendizagem de máquina avançada para identificar várias experiências de alto desempenho definidas pelo profissional de marketing. As atividades de Direcionamento automático oferecem a experiência mais personalizada para cada visitante, com base no perfil individual do cliente e no comportamento de visitantes anteriores com perfis semelhantes, a fim de personalizar o conteúdo e gerar conversões. |
| [Uso de dados do Analytics](/help/main/c-activities/t-test-ab/t-test-create-ab/create-a4t.md) (A4T) | Configura uma atividade para usar [!DNL Adobe Analytics] como fonte de relatórios. Este tipo de atividade requer que a conta [!DNL Adobe Experience Cloud] esteja vinculada com [!DNL Analytics] e [!DNL Target]. |
| [Teste multivariado](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | O Multivariate Testing (MVT) compara combinações de ofertas em elementos em uma página para determinar qual combinação tem o melhor desempenho para um público-alvo específico e identifica qual elemento afeta mais o sucesso da atividade. |
| [Direcionamento de experiência](/help/main/c-activities/t-experience-target/experience-target.md) | O Direcionamento de experiência (XT) fornece conteúdo a um público-alvo específico, com base em um conjunto de regras e critérios definidos pelo profissional de marketing. |
| [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>![Target Premium](/help/main/assets/premium.png) | A Automated Personalization (AP) combina ofertas ou mensagens e usa aprendizagem de máquina avançada para corresponder diferentes variações a cada visitante, com base no perfil de cliente individual, a fim de personalizar o conteúdo e gerar conversões. |
| [Recomendações](/help/main/c-recommendations/recommendations.md)<br>![Target Premium](/help/main/assets/premium.png) | Determina como um produto é sugerido a um visitante do site, dependendo das atividades desse visitante no site.<br>Por exemplo, para incentivar as pessoas que compraram uma mochila a pensar em comprar um tênis para caminhada e bastões de marcha, uma recomendação pode mostrar itens que são frequentemente comprados juntos, usando o algoritmo &quot;As pessoas que compraram isso também compraram aquilo&quot;. Para incentivar os visitantes a passar mais tempo em um site de mídia, uma recomendação pode sugerir vídeos semelhantes ao que está sendo assistido, usando o algoritmo &quot;Pessoas que viram isto viram aquilo&quot;. |

>[!NOTE]
>
>As recomendações agora podem ser incluídas nas atividades de Teste A/B (incluindo Alocação automática e Direcionamento automático) e Direcionamento de experiência. Consulte [Recomendações como oferta](/help/main/c-recommendations/recommendations-as-an-offer.md). Esta funcionalidade requer uma [licença do Target Premium](/help/main/c-intro/intro.md#premium).

## Localizações {#locations}

Basicamente, um local é uma página em um site. Um local também pode ser um local em um aplicativo móvel, um email ou qualquer outro lugar onde uma otimização é executada.

Os locais são essenciais para as atividades e experiências. Cada local pode executar um dos seguintes procedimentos, ambos ou nenhum dos dois:

* Exibir e trocar conteúdo para visitantes.
* Registrar em log o comportamento do visitante.

No [!DNL Target Standard], um local pode ser qualquer elemento em uma página, desde que cada página a ser rastreada contenha uma única linha de código na seção `<head>` que habilite o [!DNL Target]. Essa linha de código chama as bibliotecas JavaScript necessárias para coletar informações e fornecer experiências direcionadas aos visitantes.

A combinação de locais com públicos-alvo fornece um número quase infinito de opções para direcionar informações. Por exemplo, um visitante que nunca esteve no site antes pode ver um cupom de desconto para novos clientes, enquanto a página pode exibir ofertas mais otimizadas para retornar clientes a visitantes que estiveram no site antes.

Os locais também podem rastrear o progresso de um visitante em um site e se o visitante conclui uma métrica de sucesso específica, como adicionar um item ao carrinho de compras ou concluir uma compra.

## Experiências e designs de página {#experiences}

Uma experiência, às vezes chamada de fórmula, define o conteúdo que é exibido em uma página e outros elementos da página, como links.

Uma experiência determina qual oferta é exibida em um determinado local quando condições específicas de direcionamento forem cumpridas. Por exemplo, uma experiência pode exibir uma oferta de envio de dois dias na parte superior da página para um visitante recorrente e um desconto de 10% no mesmo local para um novo visitante.

Uma experiência consiste nas ofertas, ativos de imagem ou outros elementos do HTML (como links) que aparecem na página para direcionar o visitante em direção ao resultado desejado. O [!DNL Target] combina locais, ofertas e experiências para determinar qual conteúdo aparece em um site durante um teste específico.

Uma experiência também pode ser um design de página diferente. Por exemplo, uma experiência pode ter um conjunto de links na parte superior da página, enquanto outra experiência tem links diferentes, ou os mesmos links em uma ordem diferente. Um teste também pode determinar se uma imagem oferece mais aumento do que outra ou se um anúncio tem maior probabilidade de ser clicado próximo à parte superior de uma página ou em um local diferente.

O [!DNL Target] otimiza experiências para cada visitante em pontos de contato digitais e testa experiências diferentes para determinar o que é mais bem-sucedido. O direcionamento cuidadoso das experiências garante que os visitantes do site vejam as ofertas mais relevantes nos locais certos na página, o que melhora as chances de uma visita bem-sucedida.

## Ofertas {#offers}

Uma oferta é o conteúdo exibido nas páginas da Web durante campanhas ou atividades. Quando as páginas da Web são testadas, o sucesso de cada experiência é medido com diferentes ofertas nos locais.

Uma oferta pode conter tipos diferentes de conteúdo, incluindo:

* Imagem
* Texto
* HTML
* Link
* Botão

Por exemplo, uma página da Web pode exibir qualquer uma das duas ofertas, dependendo se o visitante já esteve no site antes.

## Públicos-alvo {#audiences}

Os públicos-alvo definem o público-alvo de uma atividade e são usados em qualquer lugar em que o direcionamento estiver disponível. Eles otimizam o conteúdo direcionado para participantes da atividade que atendem a critérios específicos.

Os públicos-alvo do [!DNL Target] são um conjunto definido de critérios de visitante. As ofertas podem ser direcionadas a públicos (ou segmentos) específicos e somente os visitantes que pertencem a esse público veem a experiência direcionada a eles. Por exemplo, uma atividade pode direcionar um público-alvo composto por visitantes que usam um determinado navegador ou sistema operacional, visitantes de uma região geográfica ou pessoas que acessam a página por meio de um determinado mecanismo de pesquisa.

É possível salvar os públicos-alvos para reutilização em várias atividades ou eles podem ser criados para uma atividade específica.

| Tipo de público-alvo | Descrição |
|---|---|
| Públicos-alvo reutilizáveis | Pode ser selecionado para qualquer atividade. A mudança de um desses públicos-alvo é refletida para todas as atividades que o utilizam. |
| Segmentos personalizados | Também conhecido como segmentos específicos de campanha. Específico de uma campanha no Target Classic. Criado como parte da campanha e não pode ser reutilizado em outras campanhas. |
| Públicos-alvo compartilhados | Pode ser compartilhado em [!DNL Adobe Experience Cloud] soluções. Consulte o [Audiences](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=pt-BR) para ver mais exemplos. |

Para obter informações sobre como o perfil do visitante acompanha informações sobre visitantes de um site, consulte [Perfis de visitante](/help/main/c-target/c-visitor-profile/visitor-profile.md).

## Vídeos de treinamento {#training-videos}

Os vídeos a seguir contêm mais informações sobre os conceitos discutidos nesta página.

+++ Tipos de atividade (9:03)

Este vídeo explica os tipos de atividade disponíveis no [!DNL Target Standard/Premium].

* Descreva os tipos de atividade incluídos no [!DNL Adobe Target]
* Selecione o tipo de atividade apropriado para atingir suas metas
* Descreva o fluxo de trabalho guiado em três etapas que se aplica a todos os tipos de atividade

>[!VIDEO](https://video.tv.adobe.com/v/31290?captions=por_br)

+++

+++ Uso de públicos no Adobe Target (6:21)

Este vídeo explica como usar os públicos-alvo no [!DNL Target Standard/Premium].

* Explique o termo &quot;público-alvo&quot;
* Explicar as duas maneiras como o público-alvo é usado para otimização
* Encontre públicos-alvo na lista de públicos-alvo
* Segmente uma atividade para um público-alvo
* Use públicos-alvo para relatórios passivos em uma atividade

>[!VIDEO](https://video.tv.adobe.com/v/30984?captions=por_br)

+++

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-key-concepts.md}}
