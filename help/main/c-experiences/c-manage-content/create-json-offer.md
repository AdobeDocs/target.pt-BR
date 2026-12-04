---
keywords: oferta json;criar oferta json
description: Saiba como criar ofertas JSON no [!DNL Adobe Target] e como recuperar o conteúdo em uma página ou um aplicativo.
title: Criar ofertas JSON
feature: Experiences and Offers
role: User, Developer
level: Experienced
exl-id: 793665a4-4cd6-458f-8225-ba23e503a115
TQID: 'https://experienceleague.adobe.com/BI7N44iK4Ce2xOiz1vgh4O9efGZFAvK83RsL1368ItU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '540'
ht-degree: 3%
---
# Criar ofertas JSON {#create-json-offers}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como criar ofertas JSON no [!DNL Adobe Target] e como recuperar o conteúdo em uma página ou um aplicativo.

>[!ENDSHADEBOX]

As ofertas JSON são criadas na **[!UICONTROL Biblioteca de ofertas]** de [!DNL Adobe Target] para uso no **[!UICONTROL Experience Composer baseado em formulário]**. Em atividades baseadas em formulário, elas aceitam casos de uso em que a decisão do [!DNL Target] deve enviar uma oferta no formato JSON, para consumo em uma estrutura SPA ou em integrações do lado do servidor.

## Considerações JSON

As seguintes informações se aplicam às ofertas JSON:

* As ofertas JSON estão disponíveis no momento apenas para atividades de **[!UICONTROL Teste A/B]**, **[!UICONTROL Automated Personalization]** (AP) e **[!UICONTROL Direcionamento de experiência]** (XT).
* As ofertas JSON podem ser usadas somente em [atividades baseadas em formulário](/help/main/c-experiences/form-experience-composer.md).
* As ofertas JSON podem ser recuperadas diretamente com as [APIs do Server Side e os SDKs Node.js, Java, .NET e Python](https://experienceleague.adobe.com/pt-br/docs/target-dev/developer/server-side/server-side-overview){target=_blank}.
* No navegador, as ofertas JSON podem ser recuperadas apenas com a at.js 1.2.3 ou posterior, por meio de [getOffer()](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}, filtrando as ações na ação `setJson`.
* As ofertas JSON são entregues como objetos JSON nativos, e não como cadeia de caracteres. Os consumidores desses objetos não precisam mais manipulá-los como cadeias de caracteres e convertê-los em objetos JSON.
* Diferentemente de outras ofertas, como ofertas do HTML, as ofertas JSON não são aplicadas automaticamente, pois não são visuais. Os desenvolvedores devem gravar o código que obtém explicitamente a oferta com [getOffer()](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}.

## Criar uma oferta JSON {#section_BB9C72D59DEA4EFB97A906AE7569AD7A}

Uma oferta JSON contém o conteúdo JSON que a decisão do [!DNL Target] envia para uma estrutura SPA ou para uma integração do lado do servidor.

1. Clique em **[!UICONTROL Ofertas]** > **[!UICONTROL Ofertas de código]**.

1. Clique em **[!UICONTROL Criar oferta]** > **[!UICONTROL Oferta JSON]**.

   ![Caixa de diálogo Alterar Oferta de Redirecionamento com uma oferta de redirecionamento selecionada e o botão Adicionar](assets/json_offer.png)

1. Insira um nome para a oferta.

1. (Condicional) Para uma [[!DNL Target Premium] conta](/help/main/c-intro/intro.md#premium), selecione o [espaço de trabalho](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms).
1. (Condicional) Select os atributos do perfil.

   Os atributos de perfil do Real-Time CDP podem ser compartilhados com [!DNL Target] para uso em ofertas HTML e JSON. Consulte [Compartilhar atributos de perfil do Real-Time CDP com o [!DNL Target]](/help/main/c-integrating-target-with-mac/integrating-with-rtcdp.md#rtcdp-profile-attributes).

1. Digite ou cole o código JSON na caixa **[!UICONTROL Código]**.

   ![Caixa de diálogo Criar Oferta JSON com os campos Nome e Workspace, a lista Atributos do Perfil com as pastas Adobe Experience Platform e Adobe Target e a caixa Código](/help/main/c-experiences/c-manage-content/assets/json-example.png)

1. Clique em **[!UICONTROL Criar]**.

Para exibir somente ofertas JSON na biblioteca **[!UICONTROL Ofertas]**, clique no ícone **[!UICONTROL Mostrar filtros]** ( ![ícone Mostrar filtros](/help/main/assets/icons/Filter.svg) ) e marque a caixa de seleção **[!UICONTROL Ofertas JSON]**.

## Estrutura da matriz de ações {#section_A54F7BB2B55D4B7ABCD5002E0C72D8C9}

Só há suporte para ofertas JSON em atividades criadas com o [Experience Composer baseado em formulário](/help/main/c-experiences/form-experience-composer.md). Atualmente, as ofertas JSON podem ser usadas somente por meio de chamadas diretas à API ou SDK.

As ações passadas para o retorno de chamada bem-sucedido são uma matriz de objetos. Por exemplo, uma única oferta JSON pode ter o seguinte conteúdo:

```json
{ 
  "demo": {"a": 1, "b": 2} 
}
```

A matriz de ações tem a seguinte estrutura:

```javascript
[ 
 { 
   action: "setJson", 
   content: [{ 
     "demo": {"a": 1, "b": 2} 
   }] 
 }  
]
```

Para extrair a oferta JSON, repita as ações, localize a ação com a ação `setJson` e, em seguida, percorra a matriz de conteúdo.

## Exemplo: acessar um atributo {#section_85B07907B51A43239C8E3498EF58B1E5}

Neste exemplo, a seguinte oferta JSON é entregue a uma página da Web:

```json
{ 
    "_id": "5a65d24d8fafc966921e9169", 
    "index": 0, 
    "guid": "7c006504-c6f7-468d-a46f-f72531ea454c", 
    "isActive": true, 
    "balance": "$2,075.06", 
    "picture": "https://placehold.it/32x32", 
    "tags": [ 
      "esse", 
      "commodo", 
      "excepteur"
    ], 
    "friends": [ 
      { 
        "id": 0, 
        "name": "Carla Lyons" 
      }, 
      { 
        "id": 1, 
        "name": "Ollie Mooney" 
      } 
    ], 
    "greeting": "Hello, Stephenson Fernandez! You have 4 unread messages.", 
    "favoriteFruit": "strawberry" 
} 
  
```

O código a seguir acessa o atributo `greeting`:

```javascript
adobe.target.getOffer({   
  "mbox": "name_of_mbox", 
  "params": {}, 
  "success": function(offer) {           
        console.log(offer[0].content[0].greeting); 
  },   
  "error": function(status, error) {           
      console.log('Error', status, error); 
  } 
});
```

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-create-json-offer.md}}
