---
keywords: dados dinâmicos; ativos; dados; ofertas; ofertas personalizadas; ofertas pessoais; substituição de token
description: Saiba como exibir informações de visitantes e atividades em ofertas com valores dinâmicos que [!DNL Adobe Target] substitui no lado do servidor.
title: Envio de dados dinâmicos em ofertas
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: b8f9c6eb-1000-41a2-aa3f-bc42c1ef5669
TQID: 'https://experienceleague.adobe.com/SzzxgYAYlWviRCrG-LhAixFJbgHEN73shrt7jZOmp4Y'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '587'
ht-degree: 12%
---
# Envio de dados dinâmicos em ofertas {#pass-dynamic-data}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como exibir informações de visitantes e atividades em ofertas com valores dinâmicos que [!DNL Adobe Target] substitui no lado do servidor.

>[!ENDSHADEBOX]

As ofertas podem exibir informações de visitante armazenadas no perfil [!DNL Adobe Target]. As informações da atividade, como o nome da atividade ou da experiência, podem ser usadas da mesma maneira. Uma única oferta retorna o conteúdo personalizado com base nos interesses, comportamento anterior e perfil geral de cada visitante.

As preferências, os comportamentos e o status de um visitante podem ser armazenados no perfil, para que a mensagem possa ser repetida nas próximas visitas. As ofertas dinâmicas também são dimensionadas: uma única oferta em uma atividade exibe mensagens personalizadas para todos os visitantes. À medida que a intenção de um visitante muda, o conteúdo do site reflete essas alterações automaticamente.

## Casos de negócios

* Promova uma oferta com desconto para &quot;recarregar&quot; ou &quot;repor&quot; o último produto comprado. Em vez de uma oferta separada para cada item no catálogo, uma oferta com texto dinâmico lê o &quot;último produto comprado&quot; do perfil e exibe um link na oferta.
* Um visitante chega à página de aterrissagem com `keyword=world cup`. A oferta exibe o termo *Copa do mundo*.
* Personalize um rótulo de recomendações com informações como (1) o último item adicionado ao carrinho do visitante (Nike Air Max 1000s), (2) a preferência de cor do visitante (preto) e (3) a categoria favorita do visitante sem ser sapatos (moletons). Exemplo: &quot;Complemente o look do seu &#39;Nike Air Max 1000s&#39; com esse &#39;moletom&#39; &#39;preto&#39; despojado!&quot;

## Exemplo

Com a at.js 2.x, o parâmetro do perfil é passado na solicitação de carregamento de página com [targetPageParams()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparams.html):

```javascript
targetPageParams = function() {
  return {
    "profile.keyword": "World Cup"
  };
};
```

A oferta usa o parâmetro:

* Código de oferta do HTML: `Get your ${profile.keyword} information here!`
* Texto exibido para o visitante: Obtenha suas informações sobre a Copa aqui!

## Valores disponíveis para substituição de token {#token-values}

Os seguintes valores podem ser substituídos por seu conteúdo em uma oferta:

| Valor | Exemplos |
|--- |--- |
| Parâmetros do perfil da in-mbox | `${profile.age}` |
| Parâmetros do perfil de script | `${user.lifetimeSpend}` |
| Parâmetros de mbox | `${mbox.favoriteColor}` |
| Informações da campanha | `${campaign.name}`, `${campaign.recipe.name}`, `${campaign.id}`, `${campaign.recipe.id}` e `${campaign.recipe.trafficType}` |
| Identificador de visitante único | `${user.pcId}` |
| ID única da sessão | `${user.sessionId}` |
| Primeira sessão do visitante (true ou false) | `${user.isFirstSession}` |
| Comportamento anterior | `${user.endpoint.lastPurchasedEntity}`, `${user.endpoint.lastViewedEntity}`, `${user.endpoint.mostViewedEntity}`, `${user.endpoint.categoryAffinity}` |

Para fins de depuração, informações como `${campaign.name}`, `${campaign.id}`, `${campaign.recipe.name}`, `${campaign.recipe.id}`, `${offer.name}` e `${offer.id}` podem ser registradas no console.

Para designs do [!DNL Recommendations], consulte os exemplos adicionais em [Visão geral do design](/help/main/c-recommendations/c-design-overview/design-overview.md).

## Implementação

Os parâmetros do perfil passados para uma mbox usam a seguinte sintaxe:

```text
${profile.parameter}
```

Os parâmetros de perfil criados em um script de perfil usam a seguinte sintaxe:

```text
${user.parameter}
```

Em um design do [!DNL Recommendations], um atributo dinâmico é renderizado corretamente somente com uma barra invertida ( \ ) antes do cifrão ( $ ):

```text
\${user.endpoint.lastViewedEntity}
```

Essas variáveis são substituídas por seu valor no lado do servidor, de modo que a exibição não requer aspas ou outro JavaScript.

Os valores expostos às ofertas também podem ter um valor padrão, com a seguinte sintaxe:

```text
${user.testAttribute default="All Items!"}
```

Quando `testAttribute` não existe ou está em branco, &quot;Todos os itens!&quot; está escrito. Quando um valor de atributo vazio for válido e precisar ser gravado em vez do padrão, use:

```text
${user.testAttribute default="All Items!" show_blank="true"}
```

Os valores exibidos também podem ser escapados e sem escape. Por exemplo, um valor com um apóstrofo pode ter escape para que não quebre o JavaScript na página: as ofertas são escritas em JavaScript, portanto, um único apóstrofo pode ser confundido com uma citação. Por exemplo:

```text
${user.encodedValue encode="unescape"}
```

```text
${user.unencodedValue encode="escape"}
```

Os parâmetros de oferta (`offer.name`, `offer.id`) usados no conteúdo de uma oferta são avaliados no nível de experiência. Quando a oferta é uma das várias ofertas definidas em uma experiência, o parâmetro assume o valor da última oferta adicionada.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-passing-profile-attributes-to-the-html-offer.md}}
