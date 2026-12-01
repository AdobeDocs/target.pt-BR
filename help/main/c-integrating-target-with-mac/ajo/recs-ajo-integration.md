---
keywords: ajo;adobe jornada otimizer;adobe jornada otimizer destino integração;recomendações;direcionar recomendações;integração;ajo;adobe otimizer;adobe otimizer target integration;recommendations;target recommendations
description: Integrar [!DNL Adobe Target Recommendations] com [!DNL Adobe Journey Optimizer].
title: Integração do Target Recommendations e do Adobe Journey Optimizer
feature: Integrations
role: User
level: Intermediate
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=pt-BR#premium newtab=true" tooltip="Consulte o que está incluído no Target Premium."
badgeBeta: label="Beta" type="Informative" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=pt-BR#beta newtab=true" tooltip="O que são recursos do Beta em [!DNL Adobe Target]."
hide: true
hidefromtoc: true
exl-id: 81bbbd51-47fc-4e23-a1cb-7c18fea1c159
TQID: https://experienceleague.adobe.com/JA--Ll80bDZwn9WtGqIb-z3YxyJLOvOYPzuhZeKA17w
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '701'
ht-degree: 3%
---
# Integrar [!DNL Adobe Target Recommendations] e [!DNL Adobe Journey Optimizer] {#recs-ajo-integration}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como o [!DNL Adobe Target Recommendations] se integra ao [!DNL Adobe Journey Optimizer], incluindo os requisitos e casos de uso de exemplo.

>[!ENDSHADEBOX]

Esta página fornece casos de uso e orientação para a integração do [!DNL Adobe Target Recommendations] com o [!DNL Adobe Journey Optimizer], a fim de fornecer experiências conectadas, contextuais e personalizadas ao cliente.

A integração ajuda a gerar mais conversões e mostra o impacto de mensagens de email que contêm recomendações personalizadas.

## Requisitos {#requirements}

Os requisitos a seguir se aplicam à integração do [!DNL Target Recommendations] e do [!DNL Adobe Journey Optimizer].

| Requisito | Detalhes |
|---|---|
| [!DNL Adobe Target] | [[!DNL Adobe Target Premium]](/help/main/c-intro/intro.md#premium) implementado usando o [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/pt-br/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}. Este recurso não está disponível com uma licença do [!DNL Target Standard] ou quando o [!DNL Target] é implementado com a at.js ou outros [!DNL Target] SDKs. |
| [!DNL Adobe Journey Optimizer] | [[!DNL Adobe Journey Optimizer]](https://experienceleague.adobe.com/pt-br/docs/journey-optimizer/using/ajo-home){target=_blank}. |

## Casos de uso de exemplo {#sample-use-cases}

Os casos de uso a seguir são alguns dos possíveis para integrar o [!DNL Target Recommendations] ao [!DNL Adobe Journey Optimizer].

### Email personalizado após o abandono do carrinho

[!DNL Adobe Journey Optimizer] envia um email personalizado após o abandono do carrinho. Esse caso de uso se baseia no fato de um cliente visitar um site, colocar itens no carrinho de compras e depois sair do site sem concluir o processo de compra.

Após um período especificado, talvez algumas horas ou um dia, uma ação personalizada no [!DNL Journey Optimizer] faz uma chamada para [!DNL Target Recommendations] para determinar o conteúdo do carrinho de compras abandonado usando um algoritmo de [recomendações baseadas em carrinho](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md). [!DNL Journey Optimizer] então envia a esse visitante um email personalizado como lembrete de que o processo de compra não foi concluído, juntamente com imagens e links para os itens abandonados.

Por exemplo, um visitante visita o site de uma empresa de roupas e coloca dois casacos de inverno e uma camiseta no carrinho de compras. O visitante então se distrai e sai do site ou não tem certeza das compras e fecha o navegador ou aplicativo.

### Email em massa após visitas ao site para lembrar aos visitantes quais itens foram visualizados

[!DNL Adobe Journey Optimizer] envia um email em massa após visitas ao site para lembrar aos visitantes quais itens foram visualizados. Esse caso de uso se baseia nos visitantes que visitam um site, visualizam vários itens e depois saem do site ou aplicativo sem colocar itens no carrinho de compras.

Após um período especificado, uma ação personalizada no [!DNL Journey Optimizer] faz uma chamada para [!DNL Target Recommendations] determinar quais itens cada visitante visualizou, usando a [!DNL Adobe Experience Cloud Identifier] (ECID) de cada visitante, o perfil [!DNL Target] do visitante e um algoritmo [baseado no usuário](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md). [!DNL Adobe Journey Optimizer] em seguida, envia a cada membro do público qualificado um email personalizado com imagens e links para os itens que o visitante visualizou, para que o visitante retorne e faça uma compra.

Neste cenário, a **[!UICONTROL ID de visitante da Experience Cloud]** (ECID) e o conteúdo do perfil [!DNL Target] de cada visitante são usados para gerar a recomendação com base no algoritmo visualizado recentemente.

Por exemplo, um visitante visita um site de varejo e visualiza vários relógios. O perfil [!DNL Target] desse visitante é atualizado com uma lista de inspeções visualizadas. Usando a ECID e o perfil [!DNL Target] do visitante, [!DNL Target] envia a recomendação para [!DNL Journey Optimizer]. [!DNL Journey Optimizer] em seguida, envia um email contendo imagens e links para os relógios que este visitante visualizou, usando o algoritmo visualizado recentemente. Outro visitante recebe um email personalizado contendo imagens e links para os itens que esse visitante visualizou. Cada mensagem de email é personalizada para cada visitante.

### Email em massa para visitantes qualificados após visitas ao site para sugerir itens populares

[!DNL Adobe Journey Optimizer] envia um email em massa para visitantes qualificados após visitas ao site para sugerir itens populares. Este caso de uso se baseia em um visitante que visita um site, mas não exibe itens específicos. O email é enviado em massa para todos os visitantes qualificados para um público específico.

Por exemplo, um visitante não exibe nenhum relógio específico. Talvez o visitante simplesmente tenha clicado no site e visualizado páginas de categoria ou entradas do blog. Como resultado, o perfil [!DNL Target] não tem informações específicas sobre itens visualizados recentemente. Nesta situação, o [!DNL Target Recommendations] usa uma [recomendação de backup](/help/main/c-recommendations/c-algorithms/backup-recs.md) para que o [!DNL Journey Optimizer] possa enviar um email com imagens e links para itens populares no site, para que o visitante retorne e possivelmente faça uma compra.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-recs-ajo-integration.md}}
