---
keywords: biblioteca de conteúdo; ativos; anotar; copiar; excluir ativo; baixar ativo; editar conteúdo; compartilhar cartão; exibir propriedades do conteúdo
description: Saiba quais tarefas estão disponíveis em ofertas de código, ofertas de imagem e pastas na biblioteca [!UICONTROL Ofertas] de [!DNL Adobe Target].
title: Trabalhar com conteúdo na biblioteca
feature: Experiences and Offers
role: User
level: Intermediate
exl-id: 2668ba68-29c8-4c3f-bebc-ba62760a8a61
TQID: 'https://experienceleague.adobe.com/xETbt9jN1zca-gyeKLFVxPvcYEQVBJn-N1zoimiDJko'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 465cefb71c06567cdb9d1ec005f14704a5ecac20
workflow-type: tm+mt
source-wordcount: '1028'
ht-degree: 2%
---

# Trabalhar com conteúdo na biblioteca {#work-with-offers}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba quais tarefas estão disponíveis em ofertas de código, ofertas de imagem e pastas na biblioteca **[!UICONTROL Ofertas]** do [!DNL Adobe Target].

>[!ENDSHADEBOX]

Ofertas de código, ofertas de imagem e suas pastas são gerenciadas na biblioteca **[!UICONTROL Ofertas]** de [!DNL Adobe Target]. As tarefas disponíveis incluem anotar, copiar, excluir, baixar, editar, compartilhar e visualizar propriedades.

## Acessar a biblioteca de Ofertas

A biblioteca oferece acesso a todas as ofertas de código e de imagem, para que possam ser organizadas e mantidas.

1. Clique em **[!UICONTROL Ofertas]** > **[!UICONTROL Ofertas de código]** ou **[!UICONTROL Ofertas de imagem]**.

   Para obter informações sobre como pesquisar a biblioteca **[!UICONTROL Ofertas]**, consulte [Pesquisar e filtrar conteúdo](/help/main/c-experiences/c-manage-content/filter-and-search-content.md).

1. (Condicional) Para ofertas de imagem, para alternar entre a **[!UICONTROL Exibição de Cartão]** e a **[!UICONTROL Exibição de Lista]**, clique no ícone **[!UICONTROL Exibição de Cartão]** ( ![ícone Exibição de Cartão](/help/main/assets/icons/ViewCard.svg) ) ou no ícone **[!UICONTROL Exibição de Lista]** ( ![ícone Exibição de Lista](/help/main/assets/icons/ViewList.svg) ) no canto superior direito da biblioteca.

As ações disponíveis estão descritas em [Opções de Ofertas de Código](#code-offers-options) e [Opções de Ofertas de Imagem](#image-offers-options).

## Opções de [!UICONTROL Ofertas de código] {#code-offers-options}

Na página **[!UICONTROL Ofertas de código]**, as ações em uma oferta ou pasta estão disponíveis por meio do ícone **[!UICONTROL Informações rápidas]** ( ![ícone Informações rápidas](/help/main/assets/icons/InfoOutline.svg) ) ou do ícone **[!UICONTROL Mais ações]** ( ![ícone Mais ações](/help/main/assets/icons/MoreSmallList.svg) ) ao lado do item.

* **Informações**: o ícone **[!UICONTROL Informações Rápidas]** exibe as informações da oferta, e seu link **[!UICONTROL Exibir Detalhes Completos]** exibe os atributos da oferta e o uso da atividade. Consulte [Informações rápidas](/help/main/c-experiences/c-manage-content/manage-content.md#section_6B059DD121434E6292CAB393507D010E).
* **[!UICONTROL Editar]**: clique no ícone **[!UICONTROL Mais Ações]** > **[!UICONTROL Editar]** para editar a pasta ou a oferta.
* **[!UICONTROL Copiar]**: clique no ícone **[!UICONTROL Mais Ações]** > **[!UICONTROL Copiar]** para copiar a oferta. Uma cópia editada se torna uma nova oferta semelhante.
* **[!UICONTROL Excluir]**: clique no ícone **[!UICONTROL Mais Ações]** > **[!UICONTROL Excluir]** para excluir a oferta ou a pasta. Consulte [Considerações ao excluir itens](#delete).
* **[!UICONTROL Mover]**: clique no ícone **[!UICONTROL Mais Ações]** > **[!UICONTROL Mover]**, navegue até o destino da oferta ou pasta e clique em **[!UICONTROL Mover]**. Por exemplo, mover uma ou mais pastas para outra pasta cria subpastas.

## Usar o Coworker da biblioteca de Ofertas de código {#coworker}

Se você tiver acesso a [!DNL Coworker] com sua organização, a página **[!UICONTROL Ofertas de código]** fornecerá um menu **[!UICONTROL Pergunte ao Colaborador]** ao lado de cada oferta. O menu não está disponível no seletor de ofertas de uma atividade, na página **[!UICONTROL Ofertas de imagem]**, ou para ofertas [!DNL Visual] e [!DNL Offer Decisions].

![Menu de colaborador para a lista de ofertas](assets/offers_coworker.png){zoomable="yes"}

Escolha um dos itens a seguir para abrir [!DNL Coworker] com uma pergunta sobre essa oferta:

* **[!UICONTROL Verificar se há erros nesta oferta]**: peça a [!DNL Coworker] para explicar o que a oferta mostra aos visitantes e verificar se há HTML corrompido ou JSON inválido, links ausentes e tokens de personalização que não foram resolvidos. Esse item está disponível para ofertas do HTML e JSON, incluindo ofertas do AEM.
* **[!UICONTROL Gravar variantes de teste A/B]**: faça [!DNL Coworker] gravar três variantes da oferta para um teste A/B, cada uma com uma hipótese. Este item está disponível para ofertas HTML e JSON, exceto ofertas AEM.
* **[!UICONTROL Personalizar para meus públicos-alvo]**: peça a [!DNL Coworker] para sugerir os três de seus públicos-alvo que se encaixem melhor na oferta e escrever uma versão da oferta para cada um. Este item está disponível para ofertas HTML e JSON, exceto ofertas AEM.
* **[!UICONTROL Copiar para outro espaço de trabalho]**: Faça [!DNL Coworker] copiar a oferta para outro espaço de trabalho onde você possa editar. Esse item só estará disponível se você puder editar a oferta e outro espaço de trabalho, e não para ofertas do AEM.
* **[!UICONTROL Verificar onde esta oferta é usada]**: faça com que o [!DNL Coworker] liste as atividades e experiências que usam a oferta e sinalize as atividades ativas que uma alteração na oferta afetará.
* **[!UICONTROL Pergunte ao Colaborador sobre esta oferta]**: abra [!DNL Coworker] com a oferta como contexto e faça sua própria pergunta.

Para obter mais informações sobre as habilidades disponíveis, consulte [Habilidades de colega de trabalho para o Adobe Target](/help/main/c-intro/coworker-skills.md).

## Opções de [!UICONTROL Ofertas de imagem] {#image-offers-options}

Na página **[!UICONTROL Ofertas de imagem]**, uma oferta ou uma pasta é selecionada ao clicar em sua miniatura no lado esquerdo da coluna **[!UICONTROL Título]**. A ação é então selecionada para esse item.

* **Pastas**: as seguintes ações se aplicam a uma ou mais pastas selecionadas:

  * **[!UICONTROL Baixar]**: baixa a pasta e seu conteúdo.
  * **[!UICONTROL Copiar]**: copia a pasta e seu conteúdo.
  * **[!UICONTROL Mover]**: clique no ícone **[!UICONTROL Mover]**, mantenha o nome da pasta ou renomeie-a, clique em **[!UICONTROL Destino do Select]** para selecionar o destino da pasta e clique em **[!UICONTROL Mover]**.
  * **[!UICONTROL Excluir]**: exclui a pasta. Consulte [Considerações ao excluir itens](#delete).

* **Ofertas**: as seguintes ações se aplicam a uma ou mais ofertas de imagem selecionadas:

  * **[!UICONTROL Compartilhar]**: compartilha a oferta de imagem com pessoas ou grupos na organização.
  * **[!UICONTROL Baixar]**: baixa a oferta de imagem ou a pasta e seu conteúdo.
  * **[!UICONTROL Exibir Propriedades]**: exibe as propriedades do item. As guias **[!UICONTROL Básico]** e **[!UICONTROL Avançado]** juntas mostram todas as informações disponíveis. As propriedades podem ser editadas e concluídas com metadados, status da publicação e dados de licença.
  * **[!UICONTROL Editar]**: edita a pasta ou a oferta.
  * **[!UICONTROL Anotar]**: adiciona uma observação ao ativo. Clique no ativo, selecione a área à qual deseja fazer anotações e digite a nota.
  * **[!UICONTROL Copiar]**: copia a oferta. Uma cópia editada se torna uma nova oferta semelhante.
  * **[!UICONTROL Mover]**: clique no ícone **[!UICONTROL Mover]**, navegue até o destino da oferta ou pasta e clique em **[!UICONTROL Mover]**. Por exemplo, mover uma ou mais pastas para outra pasta cria subpastas.
  * **[!UICONTROL Excluir]**: exclui a oferta. Consulte [Considerações ao excluir itens](#delete).

## Considerações ao excluir itens {#delete}

Os pontos a seguir se aplicam quando ofertas e pastas são excluídas. Para as etapas, consulte [Excluir ofertas de imagem ou pastas](/help/main/c-experiences/c-manage-content/assets-upload.md#delete-image-offers).

* Uma pasta inteira pode ser excluída, com qualquer quantidade de ativos e subpastas. Este recurso está disponível na interface do usuário do [!DNL Target] e na interface do usuário do [!DNL Adobe Experience Cloud Assets].
* Quando uma pasta com um grande número de imagens é excluída, o processo em segundo plano pode levar vários minutos antes que a interface do usuário seja atualizada e mostre o estado final. O tempo depende do número de imagens, não do tamanho: uma boa estimativa é de dez minutos para 2 mil imagens. Outros trabalhos podem continuar enquanto isso, e o estado final pode ser verificado posteriormente para verificar a exclusão.
* As pastas que não estão vazias na biblioteca **[!UICONTROL Ofertas de imagem]** podem ser excluídas. Quando nenhuma imagem na pasta é referenciada em uma atividade, a pasta inteira e seu conteúdo são excluídos. Quando algumas imagens da pasta são referenciadas em uma atividade, todas as imagens não referenciadas são excluídas e as imagens referenciadas e as pastas que as contêm são mantidas.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-assets-working.md}}
