---
keywords: conteúdo, ativos, administração de conteúdo, ofertas, administração de ativos, inserção do modo de seleção, modo de seleção
description: Saiba como gerenciar ofertas de código e imagem usando a biblioteca de ofertas no Adobe Target.
title: Como gerenciar ofertas de código e imagem?
feature: Experiences and Offers
role: User
level: Beginner
exl-id: d8c24656-64d6-4a4b-a5f2-bcde57180007
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
source-git-commit: 227570cabfbc788a00fff746867b0ddb01569605
workflow-type: tm+mt
source-wordcount: '471'
ht-degree: 16%
---
# Ofertas

Use a biblioteca [!UICONTROL Ofertas] no [!DNL Adobe Target] para gerenciar sua oferta de código e conteúdo de oferta de imagem.

1. Clique em **[!UICONTROL Ofertas]** para abrir a biblioteca.

   A biblioteca contém as ofertas que foram configuradas por [!DNL Target Standard/Premium] [!DNL Target Classic], [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] (AMS) e APIs. As ofertas criadas em [!DNL Target Classic] ou outras soluções são editáveis [!DNL Target Standard/Premium].

   A página [!UICONTROL Ofertas] tem duas guias no lado direito: [!UICONTROL Ofertas de Código] e [!UICONTROL Ofertas de Imagem] que permitem exibir ofertas por tipo.

   ![Página Ofertas mostrando as guias Ofertas de código e Ofertas de imagem](/help/main/c-experiences/c-manage-content/assets/offers-page.png)

1. (Opcional) Clique na lista suspensa **[!UICONTROL Tipo]** para filtrar ofertas por tipo (Oferta do HTML, [Fragmentos de experiência](/help/main/c-experiences/c-manage-content/aem-experience-fragments.md), [Oferta de redirecionamento](/help/main/c-experiences/c-manage-content/offer-redirect.md), [Oferta remota](/help/main/c-experiences/c-manage-content/about-remote-offers.md), [Ofertas JSON](/help/main/c-experiences/c-manage-content/create-json-offer.md) e [Pastas](/help/main/c-experiences/c-manage-content/create-content-folder.md)).

   ![imagem de offer_filter](assets/offers_filter.png)

1. (Opcional) Clique na lista suspensa **[!UICONTROL Source]** para filtrar ofertas por origem (Adobe Target, Adobe Target Classic e Adobe Experience Manager).

1. (Opcional) Execute tarefas adicionais passando o cursor do mouse sobre a oferta ou a pasta desejada na guia [!UICONTROL Ofertas de código] e clicando no ícone desejado.

   ![Opções de Ofertas de Código](assets/offer-picker-large.png)

   As opções incluem:

   * Exibir (Para obter mais informações, consulte [Exibindo definições de oferta](#section_6B059DD121434E6292CAB393507D010E) abaixo.)
   * Editar
   * Copiar
   * Mover (por exemplo, para mover um ou mais itens para uma pasta, clique no ícone **[!UICONTROL Mover]** para o item desejado, clique na pasta desejada e clique em **[!UICONTROL Soltar]**.)
   * Excluir

   Dependendo das suas permissões, talvez você não veja ícones para todas as opções. Por exemplo, um usuário com permissões de [!UICONTROL Observador] não tem direitos para usar a opção [!UICONTROL Copiar].

   Para obter informações detalhadas sobre as tarefas que você pode executar em ofertas e pastas, consulte [Trabalhar com conteúdo na biblioteca de Ativos](/help/main/c-experiences/c-manage-content/assets-working.md).

1. (Opcional) Execute tarefas adicionais passando o cursor do mouse sobre a oferta ou a pasta da imagem desejada na guia [!UICONTROL Ofertas de imagem] e clicando no ícone desejado.

   ![Opções de Ofertas de Imagem](/help/main/c-experiences/c-manage-content/assets/image-offers-icons.png)

   As opções incluem:

   * Selecionar
   * Baixar
   * Propriedades da exibição
   * Editar
   * Anotar
   * Copiar

   Para obter informações detalhadas sobre as tarefas que você pode executar em ofertas e pastas, consulte [Trabalhar com conteúdo na biblioteca de Ativos](/help/main/c-experiences/c-manage-content/assets-working.md).

   >[!NOTE]
   >
   >As ofertas de imagem não fazem parte do modelo [Permissões de Usuário Corporativo](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).


## Exibição de definições de oferta {#section_6B059DD121434E6292CAB393507D010E}

Você pode exibir os detalhes da definição de oferta em um cartão pop-up na biblioteca [!UICONTROL Ofertas] sem abrir a oferta.

Por exemplo, o seguinte cartão de definição de oferta para uma oferta do HTML é acessado clicando no ícone de informações:

![imagem offer-card-html](assets/offer-card-html-new.png)

As informações a seguir estão disponíveis:

* Nome
* ID da oferta
* Tipo
* Última modificação

Clique no link [!UICONTROL Exibir detalhes completos] para exibir o conteúdo da oferta e as atividades que fazem referência a uma oferta de código. Dessa forma, é possível evitar um impacto nas outras atividades ao editar as ofertas. As informações incluem [!UICONTROL Atividades online] e [!UICONTROL Atividades inativas].

As informações disponíveis em cada cartão variam de acordo com o tipo de oferta: Oferta do HTML, [Fragmentos de experiência](/help/main/c-experiences/c-manage-content/aem-experience-fragments.md), [Oferta de redirecionamento](/help/main/c-experiences/c-manage-content/offer-redirect.md), [Oferta remota](/help/main/c-experiences/c-manage-content/about-remote-offers.md) ou [Ofertas JSON](/help/main/c-experiences/c-manage-content/create-json-offer.md).

A funcionalidade de detalhes da oferta não se aplica a ofertas de imagem.

<!--

## Training video: The Content Repository ![Overview badge](/help/main/assets/overview.png)

This video includes information about managing offers.

* Connection between the [Experience Cloud Asset Library](https://experienceleague.adobe.com/docs/core-services/interface/assets/creative-cloud.html) and the Target Content Library 
* Custom HTML Offers 
* Custom HTML Offer in the [!UICONTROL Visual Experience Composer]

>[!VIDEO](https://video.tv.adobe.com/v/3507956?captions=por_br)

-->
