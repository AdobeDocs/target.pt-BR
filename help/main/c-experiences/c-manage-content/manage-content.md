---
keywords: conteúdo, ativos, administração de conteúdo, ofertas, administração de ativos, inserção do modo de seleção, modo de seleção
description: Saiba como gerenciar ofertas de código e imagem na biblioteca de [!UICONTROL Ofertas] do [!DNL Adobe Target].
title: Introdução às ofertas
feature: Experiences and Offers
role: User
level: Beginner
exl-id: d8c24656-64d6-4a4b-a5f2-bcde57180007
TQID: 'https://experienceleague.adobe.com/A8ZLHW-FrWHGPJR7P-mhl2pO6SPoDc--LWpFEjtQzBY'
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
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '813'
ht-degree: 5%
---
# Introdução às ofertas {#manage-offers}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como gerenciar ofertas de código e imagem na biblioteca **[!UICONTROL Ofertas]** do [!DNL Adobe Target]: navegar, filtrar e pesquisar ofertas e executar ações rápidas nelas.

>[!ENDSHADEBOX]

Para exibir a biblioteca **[!UICONTROL Ofertas]**, clique na guia **[!UICONTROL Ofertas]** na parte superior da interface do usuário do [!DNL Target].

![Página de ofertas](assets/offers-page-new.png)

A biblioteca **[!UICONTROL Ofertas]** contém as ofertas configuradas por meio de [!DNL Target Standard/Premium], [!DNL Target Classic], [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] (AMS) e APIs. As ofertas criadas em [!DNL Target Classic] ou outras soluções são editáveis [!DNL Target Standard/Premium]. As ofertas criadas por meio da API [!DNL Adobe Target] ou do servidor MCP [!DNL Adobe Target] também podem ser editadas na interface do usuário do [!DNL Target].

A biblioteca fornece uma visão geral de todas as ofertas de código e imagem, com os seguintes elementos, que são numerados na captura de tela:

1. **Painel de navegação à esquerda**: alterna entre a exibição de **[!UICONTROL Ofertas de código]** e **[!UICONTROL Ofertas de imagem]**.
1. **[!UICONTROL Ícone Mostrar Pastas] / [!UICONTROL Ocultar Pastas]** ( ![ícone Mostrar Filtros/Ocultar Filtros](/help/main/assets/icons/RailLeft.svg) ): alterna a exibição da estrutura de pastas de ofertas. Para obter mais informações, consulte [Criar pastas de ofertas](/help/main/c-experiences/c-manage-content/create-content-folder.md).
1. Ícone **[!UICONTROL Mostrar filtros]** ( ![Ícone Mostrar filtros](/help/main/assets/icons/Filter.svg) ): Ofertas de filtros de **[!UICONTROL Tipo]**, **[!UICONTROL Source]** e **[!UICONTROL AEM Tipo]**. Para obter mais informações, consulte [Filtrar a biblioteca de ofertas](#filters).
1. **Campos de pesquisa**: os campos **[!UICONTROL Pesquisar em]** localizam uma oferta rapidamente ou reduzem o número de ofertas exibidas na biblioteca. A pesquisa abrange **[!UICONTROL Nome da Oferta]**, **[!UICONTROL Caminhos do AEM]** e **[!UICONTROL Marcas do AEM]**. As opções de pesquisa são persistentes na sessão.
1. **[!UICONTROL Criar Pasta]**: cria pastas para conter ofertas de código, ofertas de imagem e outras pastas, o que cria uma estrutura de subpastas. Para obter mais informações, consulte [Criar pastas de ofertas](/help/main/c-experiences/c-manage-content/create-content-folder.md).
1. **[!UICONTROL Criar oferta]**: cria uma oferta. Para obter mais informações sobre cada tipo de oferta, consulte:

   * Oferta em HTML
   * [Oferta JSON](/help/main/c-experiences/c-manage-content/create-json-offer.md)
   * [Redirecionar oferta](/help/main/c-experiences/c-manage-content/offer-redirect.md)
   * [Oferta remota](/help/main/c-experiences/c-manage-content/about-remote-offers.md)

1. **Caixas de seleção de operações em massa** ( ![Ícone de operações em massa](/help/main/assets/icons/Rectangle.svg) ): Select todas as ofertas ou ofertas específicas para executar operações em massa nelas. As ações disponíveis dependem das permissões e do status da oferta. Para obter mais informações, consulte [Executar ações rápidas](#quick-actions).
1. **[!UICONTROL Nome]**: o nome de cada oferta. Clique no cabeçalho da tabela para classificar a lista alfabeticamente em ordem crescente ou decrescente por nome. Dois ícones ficam ao lado de cada nome:

   * O ícone **[!UICONTROL Informações Rápidas]** ( ![ícone Informações Rápidas](/help/main/assets/icons/InfoOutline.svg) ) exibe mais informações sobre a oferta em um cartão pop-up.
   * O ícone **[!UICONTROL Mais Ações]** ( ![Ícone Mais Ações](/help/main/assets/icons/MoreSmallList.svg) ) abre um menu de ações rápidas: **[!UICONTROL Editar]**, **[!UICONTROL Copiar]**, **[!UICONTROL Excluir]** e **[!UICONTROL Mover]**, dependendo das permissões e do status da oferta.

   Para obter mais informações, consulte [Executar ações rápidas](#quick-actions).

1. **[!UICONTROL Tipo]**: o tipo de oferta: **[!UICONTROL Ofertas da HTML]**, [[!UICONTROL Ofertas de Redirecionamento]](/help/main/c-experiences/c-manage-content/offer-redirect.md), [[!UICONTROL Ofertas Remotas]](/help/main/c-experiences/c-manage-content/about-remote-offers.md) e [[!UICONTROL Ofertas JSON]](/help/main/c-experiences/c-manage-content/create-json-offer.md).
1. **[!UICONTROL Source]**: o local onde a oferta foi criada: [!DNL Adobe Target], [!DNL Adobe Target Classic] ou [!DNL Adobe Experience Manager].
1. **[!UICONTROL Última atualização]**: a data e a hora da última modificação da oferta e a pessoa que a fez. Clique no cabeçalho da tabela para classificar a lista em ordem crescente ou decrescente por data.

## Filtrar a biblioteca de ofertas {#filters}

O ícone **[!UICONTROL Mostrar filtros]** ( ![Ícone Mostrar filtros na página Ofertas](/help/main/assets/icons/Filter.svg) ) filtra as ofertas das seguintes categorias:

* **[!UICONTROL Tipo]**: **[!UICONTROL Oferta do HTML]**, [[!UICONTROL Oferta de Redirecionamento]](/help/main/c-experiences/c-manage-content/offer-redirect.md), [[!UICONTROL Oferta Remota]](/help/main/c-experiences/c-manage-content/about-remote-offers.md) e [[!UICONTROL Oferta JSON]](/help/main/c-experiences/c-manage-content/create-json-offer.md).
* **[!UICONTROL Source]**: [!DNL Adobe Target], [!DNL Adobe Target Classic] e [!DNL Adobe Experience Manager].
* **Tipo de AEM**: [Fragmentos de conteúdo](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md) e [Fragmentos de experiência](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md). Para obter mais informações sobre os tipos de fragmento, consulte a [visão geral dos Fragmentos de experiência e Fragmentos de conteúdo do AEM](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md).

Os filtros são persistentes na sessão.

## Executar ações rápidas {#quick-actions}

As ações rápidas estão disponíveis por meio dos ícones ao lado de cada oferta.

### Informações rápidas {#section_6B059DD121434E6292CAB393507D010E}

O ícone de **[!UICONTROL Informações Rápidas]** ( ![ícone de Informações Rápidas](/help/main/assets/icons/InfoOutline.svg) ) ao lado de um nome de oferta exibe a definição da oferta em um cartão pop-up, sem abrir a oferta. O cartão mostra as seguintes informações, e as opções disponíveis dependem do tipo de oferta (**[!UICONTROL Oferta do HTML]**, [[!UICONTROL Oferta JSON]](/help/main/c-experiences/c-manage-content/create-json-offer.md), [[!UICONTROL Oferta de Redirecionamento]](/help/main/c-experiences/c-manage-content/offer-redirect.md) ou [[!UICONTROL Oferta Remota]](/help/main/c-experiences/c-manage-content/about-remote-offers.md)):

* **[!UICONTROL Nome]**
* **[!UICONTROL ID da oferta]**
* **[!UICONTROL Tipo]**
* **[!UICONTROL Última modificação]**

O link **[!UICONTROL Exibir Detalhes Completos]** do cartão exibe os atributos de uma oferta de código e as atividades que fazem referência a ela, incluindo as **[!UICONTROL Atividades Ativas]** e **[!UICONTROL Atividades Inativas]**. Essas informações ajudam a evitar um impacto em outras atividades quando uma oferta é editada. Isso não se aplica a ofertas de imagem.

### Mais ações

As ações disponíveis para **[!UICONTROL Ofertas de código]** e **[!UICONTROL Ofertas de imagem]** são ligeiramente diferentes.

#### Opções da [!UICONTROL Oferta de código]

O ícone **[!UICONTROL Mais ações]** ( ![Ícone Mais Ações](/help/main/assets/icons/MoreSmallList.svg) ) ao lado de um nome de oferta abre um menu de ações rápidas. As seguintes ações estão disponíveis, dependendo das permissões e do status da oferta:

* **[!UICONTROL Editar]**
* **[!UICONTROL Copiar]**
* **[!UICONTROL Excluir]**
* **[!UICONTROL Mover]**: para mover um ou mais itens para uma pasta, clique em **[!UICONTROL Mover]** ao lado do item, clique na pasta e em **[!UICONTROL Mover]**.

As permissões determinam quais opções são exibidas. Por exemplo, um usuário com permissões de **[!UICONTROL Observador]** não tem direitos para usar a opção **[!UICONTROL Copiar]**.

Para obter informações detalhadas sobre as tarefas disponíveis para ofertas e pastas, consulte [Trabalhar com conteúdo na biblioteca](/help/main/c-experiences/c-manage-content/assets-working.md).

#### Opções da [!UICONTROL Oferta de imagem]

Na guia **[!UICONTROL Ofertas de imagem]**, passe o mouse sobre a oferta de imagem ou a pasta e clique no ícone da tarefa. As opções disponíveis são as seguintes:

* **[!UICONTROL Selecionar]**
* **[!UICONTROL Download]**
* **[!UICONTROL Exibir Propriedades]**
* **[!UICONTROL Mais Ações]**
* **[!UICONTROL Editar]**
* **[!UICONTROL Anotar]**
* **[!UICONTROL Copiar]**

Para obter informações detalhadas sobre as tarefas disponíveis para ofertas e pastas, consulte [Trabalhar com conteúdo na biblioteca](/help/main/c-experiences/c-manage-content/assets-working.md).

>[!NOTE]
>
>As ofertas de imagem não fazem parte do modelo [Permissões de Usuário Corporativo](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-manage-content.md}}
