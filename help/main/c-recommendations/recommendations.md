---
keywords: Recomendações, critérios do Recomendações, algoritmos do recommendations, atividade do recommendations, critérios, direcionamento do recommendations
description: Saiba mais sobre as atividades do Recommendations no Adobe [!DNL Target] que exibem automaticamente conteúdo que pode ser do interesse dos clientes com base em atividades anteriores do usuário ou em outros algoritmos.
title: O que é o [!DNL Target] Recommendations?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=pt-BR#premium newtab=true" tooltip="Consulte o que está incluído no Target Premium."
feature: Recommendations
role: User
level: Beginner
exl-id: 0d986e17-bc99-4c08-a963-7f9a6619609a
TQID: 'https://experienceleague.adobe.com/gR3x6ABhdZNZ4lKvBHpJ-edRj7ZdCKBklMITXaLUhTA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 1a728b8cbedd47b1ecd6f3030d4853b444f5791b
workflow-type: tm+mt
source-wordcount: '861'
ht-degree: 66%
---
# Introdução ao Recommendations {#recommendations}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba o que o [!DNL Adobe Target Recommendations] faz, como uma recomendação funciona e os termos usados nesta seção.

>[!ENDSHADEBOX]

As atividades do [!DNL Adobe Target Recommendations] exibem automaticamente produtos, serviços ou conteúdo que podem ser do interesse dos visitantes com base em atividades do usuário anteriores, preferências ou outros critérios. [!DNL Recommendations] direciona os visitantes para itens relevantes que podem ser novidade para eles e fornece conteúdo relevante na hora certa e no lugar certo.

>[!NOTE]
>
>As atividades do [!DNL Recommendations] estão disponíveis como parte da [solução Target Premium. &#x200B;](/help/main/c-intro/intro.md#premium) Não estão disponíveis no [!DNL Target Standard] sem uma licença do [!DNL Target Premium].
>
>Se você tiver o [!DNL Recommendations Classic], consulte [Atividades do Recommendations Classic versus Recomendações no Target Premium](/help/main/c-recommendations/c-recommendations-faq/recommendations-classic-versus-recommendations-activities-target-premium.md) para obter mais informações sobre as duas soluções.

O [!DNL Recommendations] otimiza e personaliza sugestões em tempo real entre canais, aplicativos, páginas, mensagens de email e outras opções para aumentar a participação e a conversão enquanto reduz o esforço de gerenciamento. Com [!DNL Recommendations], você pode:

* Crie critérios sofisticados (regras) para automatizar recomendações.
* Exiba as recomendações automaticamente usando alguns trechos do JavaScript.
* Teste e otimize os critérios e os designs que exibem as recomendações.
* Relate os resultados das suas atividades do recommendations.

A ilustração a seguir mostra as recomendações em página da Web:

![imagem velocity_example](assets/velocity_example.png)

Uma recomendação determina como um produto é sugerido a um visitante, dependendo das atividades dele no site. Por exemplo:

| Ação desejada | Recomendação |
|--- |--- |
| Incentive pessoas que compram uma mochila a considerar a compra de tênis de trilha e varas de trekking. | Crie uma recomendação para mostrar itens que são frequentemente comprados juntos, usando o critério &quot;Pessoas que compraram isso também compraram aquilo&quot;. |
| Aumente o tempo que os visitantes gastam no seu site de mídia ao recomendar conteúdo de mídia similar semelhante àqueles que estão assistindo. | Crie uma recomendação que sugira outros vídeos, usando o critério &quot;Pessoas que viram isso viral aquilo&quot;. |
| Sugira que clientes que visualizaram informações sobre planos de economia no banco também leiam sobre contas IRA. | Mostre outros produtos que as pessoas adquiriram após visualizar um produto sem mostrar o primeiro produto nas recomendações, usando o critério &quot;pessoas que viram isso também compraram&quot;. |

Para mais informações sobre estes e outros critérios do [!DNL Recommendations], consulte [Critérios](/help/main/c-recommendations/c-algorithms/algorithms.md).

## Termos

Antes de usar o [!DNL Recommendations], familiarize-se com os termos usados nesta seção. Esses termos ficam mais claros à medida que você configura as atividades do [!DNL Recommendations].

| Termo | Definição |
| --- | --- |
| Atividade | As atividades no [!DNL Target] permitem personalizar o conteúdo para públicos-alvos específicos e testar designs de página. [!DNL Recommendations] é um dos tipos de atividade disponíveis em [!DNL Target]. Para obter mais informações, consulte [Tipos de atividade do Target](/help/main/c-activities/target-activities-guide.md). |
| Entidades | As entidades referem-se a itens que você quer recomendar. As entidades podem ser produtos, conteúdo (como artigos, apresentação de slides, imagens, filmes e programas de TV), listas de trabalho, restaurantes e assim por diante. Para obter mais informações, consulte [Entidades](/help/main/c-recommendations/c-products/products.md). |
| Feeds | Os feeds são usados para importar entidades no [!DNL Recommendations]. As entidades podem ser enviadas usando arquivos CSV, o formato de feed do Google Product Search e as classificações de produtos do Adobe Analytics. Para obter mais informações, consulte [Feeds](/help/main/c-recommendations/c-products/feeds.md). |
| Catálogo | Catálogos se referem a todo o conjunto de produtos (entidades). O catálogo pode conter muitas coleções, uma maneira de organizar seus produtos em buckets lógicos. |
| Coleção | As coleções se referem a um conjunto de itens semelhantes ou relacionados, como uma única categoria de produto. No entanto, você pode agrupar qualquer item em uma categoria que faça sentido para o seu negócio, como produtos em uma determinada faixa de preço ou cor, ou itens que possam ser interessantes em uma área geográfica específica. Para obter mais informações, consulte [Coleções](/help/main/c-recommendations/c-products/collections.md). |
| Critérios | Critérios são regras que determinam quais produtos recomendar com base em um conjunto predeterminado de comportamentos do visitante.<br>Alguns exemplos de critérios incluem: <ul><li>Pessoas que compraram isto, compraram aquilo</li><li>Pessoas que visualizaram isto, visualizaram aquilo</li><li>Itens com atributos similares</li><li>Último item comprado</li><li>Categoria favorita</li></ul>  Para obter mais informações, consulte [Critérios](/help/main/c-recommendations/c-algorithms/algorithms.md). |
| Designs | Os designs definem a aparência das recomendações em uma atividade do [!DNL Recommendations], como uma linha, coluna, tabela ou grade. A ilustração na parte superior deste artigo mostra um design 4 x 1. Para obter mais informações, consulte [Criar um design](/help/main/c-recommendations/c-design-overview/create-design.md). |
| Localizações | Os locais se referem a uma área de conteúdo específica em uma página da Web, aplicativo móvel ou email, em que você executa uma atividade para fins de personalização e otimização. |
| Públicos-alvo | Públicos são grupos de atividades semelhantes que visualizam uma atividade direcionada. Um público-alvo é um grupo de pessoas com as mesmas características, como um novo visitante, um visitante recorrente ou visitantes recorrentes do meio-oeste. O recurso Público-alvo permite direcionar conteúdo e experiências diferentes para públicos-alvo específicos para otimizar o marketing digital ao exibir as mensagens certas para as pessoas certas, na hora certa. Para obter mais informações, consulte [Públicos-alvos](/help/main/c-target/target.md). |
| Recomendações como oferta | As recomendações como uma oferta permitem inclui-las nas atividades de Teste A/B (inclusive Alocação automática e Direcionamento automático) e Direcionamento de experiência (XT). Para obter mais informações, consulte [Recomendações como uma oferta](/help/main/c-recommendations/recommendations-as-an-offer.md). |

## Vídeo de treinamento: tipos de atividade ![Selo de visão geral](/help/main/assets/overview.png)

Este vídeo explica os tipos de atividade disponíveis no [!DNL Target Standard/Premium]. [!DNL Recommendations] é discutido a partir de 7:20.

* Descreva os tipos de atividade incluídos no [!DNL Adobe Target]
* Selecione o tipo de atividade apropriado para atingir suas metas
* Descreva o fluxo de trabalho guiado em três etapas que se aplica a todos os tipos de atividade

>[!VIDEO](https://video.tv.adobe.com/v/31290?captions=por_br)

<!--
## Adobe Target Basics Webinar: Introduction to Recommendations ![Tutorial badge](/help/main/assets/tutorial.png) {#intro-to-recs}

The *Introduction to Recommendations* webinar includes an in-depth exploration of how to leverage the value of [!DNL Adobe Target Recommendations]. Find out how this [!DNL Target] activity automatically displays products or content that might interest your customers by optimizing real-time suggestions based on previous visits. Further, dive into the [!DNL Target] UI for a step-by-step overview of how to build a [!DNL Recommendations] activity.

[Introduction to Recommendations](https://adobecustomersuccess.adobeconnect.com/p8gt31drhs3e/?OWASP_CSRFTOKEN=4bd6cac5d0806167ee0a5449ba93d6300548d09c922bcb751c38973897a5703a)
-->

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-recommendations.md}}
