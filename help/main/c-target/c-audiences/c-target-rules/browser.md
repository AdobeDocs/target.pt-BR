---
keywords: opções do navegador, tipo, tipo do navegador, idioma do navegador, idioma, versão, versão do navegador
description: Saiba como criar públicos-alvo no [!DNL Adobe Target] para direcionar os usuários que utilizam um determinado navegador ou determinadas opções de navegador quando visitam sua página.
title: Posso definir visitantes como alvo com base no tipo de navegador?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 8420bbe3-b58a-4ddb-89bb-0265dab6b5fc
TQID: https://experienceleague.adobe.com/D7cLw1OVT61u8SgkjpzEvWylcX1uz14Ia4rf8jAJyXs
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 8f73984fe921e25296d5b7d30f186936c127a3ea
workflow-type: tm+mt
source-wordcount: '831'
ht-degree: 21%
---
# [!UICONTROL Navegador] {#browser}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como direcionar ou excluir visitantes em um público-alvo com base no navegador usado, no idioma ou na versão e em como os atributos iPad e iPhone foram atualizados.

>[!ENDSHADEBOX]

A categoria [!UICONTROL Navegador] do construtor de público-alvo destina-se aos usuários que utilizam um determinado navegador ou determinadas opções de navegador quando visitam uma página. Estes navegadores podem ser direcionados:

* **[!UICONTROL Chrome]**
* **[!UICONTROL Firefox]**
* **[!UICONTROL Safari]**
* **[!UICONTROL Internet Explorer]**
* **[!UICONTROL Microsoft Edge]**
* **[!UICONTROL Opera]**
* [!DNL iPad]
* [!DNL iPhone]

## Escolher como direcionar navegadores {#how-to-target}

Há duas maneiras de direcionar navegadores.

### Público pré-construído {#pre-built-audience}

Use o público-alvo pré-criado para direcionar somente os visitantes que usam um navegador específico para visitar o site. Por exemplo, para uma extensão [!DNL Chrome], direcione somente [!DNL Chrome] usuários.

Ao configurar a atividade, selecione o navegador na lista suspensa. Essa opção direciona a atividade somente a visitantes que usam um navegador especificado.

![Usuários do Chrome do Target](/help/main/c-target/c-audiences/c-target-rules/assets/target-chrome.png)

### Regra de público-alvo de navegador personalizado {#customized-rule}

Um público-alvo personalizado direciona a vários navegadores ou configura regras ou exclusões para navegadores, versões de navegadores ou idiomas específicos. Essa funcionalidade oferece flexibilidade significativa no direcionamento de uma atividade com base em atributos de navegador.

1. Na interface [!DNL Target], clique em **[!UICONTROL Públicos-alvo]** > **[!UICONTROL Criar público]**.

1. Nomeie o público-alvo e adicione uma descrição opcional.

1. Arraste e solte o **[!UICONTROL Navegador]** no painel do construtor de público-alvo.

   ![Regras > Navegador](assets/target_browser.png)

1. Clique em **[!UICONTROL Select]** e selecione uma das seguintes opções. Para obter mais informações, consulte [Opções do navegador](#browser-options).

   * **Tipo:** direcione ou exclua um determinado navegador.
   * **Idioma:** Direcione ou exclua determinados navegadores configurados para usar idiomas específicos.
   * **Versão:** direcione ou exclua determinadas versões de um navegador.

1. (Opcional) Configure regras adicionais para o público-alvo.

1. Clique em **[!UICONTROL Concluído]**.

O exemplo a seguir mostra um público-alvo que inclui [!DNL Microsoft Edge] usuários nas versões 91 ou 92:

![Edge 91 ou 92 do Target](assets/target_edge.png)

## Opções de navegador {#browser-options}

Direcione ou exclua participantes da atividade com base no tipo de navegador, idioma ou versão. Várias opções estão conectadas a um OR.

| Opção | Use-o para | Operadores |
| --- | --- | --- |
| **[!UICONTROL Tipo]** | Direcione ou exclua um determinado navegador. Selecione um ou mais navegadores. | **[!UICONTROL Igual]** direciona os navegadores selecionados. **[!UICONTROL Não é igual]** exclui os navegadores selecionados. |
| **[!UICONTROL Idioma]** | Direcione ou exclua determinados navegadores configurados para usar idiomas específicos. Selecione um ou mais idiomas. | **[!UICONTROL Igual]** destina-se aos idiomas de navegador selecionados. **[!UICONTROL Não é igual]** exclui os idiomas do navegador selecionados. |
| **[!UICONTROL Versão]** | Direcione ou exclua determinadas versões de um navegador. | **[!UICONTROL É igual]**, **[!UICONTROL Não é igual]**, **[!UICONTROL É maior que]**, **[!UICONTROL É maior que ou igual a]**, **[!UICONTROL É menor que]** e **[!UICONTROL É menor que ou igual a]** |

### Idioma {#language}

Por exemplo, se uma oferta estiver disponível em inglês, direcione navegadores com o idioma definido como inglês. Ou, se uma página não tiver o recurso de byte duplo ativado, exclua os navegadores definidos para idiomas do Leste Asiático.

A inclusão ou exclusão de idiomas de navegador pode proporcionar um direcionamento de visitante mais preciso do que o direcionamento baseado em localização geográfica nos casos em que o idioma é mais importante que o local. Por exemplo, para oferecer um artigo escrito em inglês, direcione países de língua inglesa ou navegadores de destino definidos como inglês. O direcionamento ao navegador disponibiliza o artigo para falantes de inglês em países nos quais o inglês não é o idioma principal.

Os seguintes idiomas do navegador podem ser direcionados ou excluídos: inglês, francês, alemão, japonês, coreano, português, russo, espanhol e chinês tradicional.

### Versão {#version}

Por exemplo, se uma página não for exibida corretamente no [!DNL Internet Explorer] versão 11 ou anterior, crie um público-alvo que exclua essas versões. Configure uma regra em que o tipo de navegador seja igual a [!DNL Internet Explorer] e adicione uma segunda regra em que a versão seja menor ou igual a 11.

Somente versões principais podem ser inseridas no campo de texto. A versão especificada inclui todas as versões intermediárias. Por exemplo, se a versão 10 for especificada, os visitantes da versão 10.1 também serão incluídos.

### Públicos-alvo criados usando a interface do usuário [!DNL Target] {#ui}

As seguintes configurações podem ser usadas a partir de agora:

* **Para correspondências de navegador[!DNL Apple]**: **[!UICONTROL Celular]** > **[!UICONTROL Fornecedor de Dispositivo]** **[!UICONTROL correspondências]** [!DNL Apple]

  ![Apple](/help/main/r-release-notes/assets/apple.png)

* **Para navegador corresponde ao tablet**: **[!UICONTROL Celular]** > **[!UICONTROL é Tablet]** > **[!UICONTROL true]**

  ![dispositivo móvel é tablet](/help/main/r-release-notes/assets/is-tablet.png)

* **Para correspondência de navegador iPad**: **[!UICONTROL Mobile]** > **[!UICONTROL Nome de Marketing do Dispositivo]** **[!UICONTROL corresponde]** [!DNL iPad] com um contêiner E com **[!UICONTROL Mobile]** > **[!UICONTROL Is Tablet]** é [!DNL true]

  ![iPad](/help/main/r-release-notes/assets/ipad.png)

* **Para correspondência de navegador iPhone**: **[!UICONTROL Celular]** > **[!UICONTROL Nome de Marketing do Dispositivo]** **[!UICONTROL corresponde]** [!DNL iPhone] com um contêiner E com **[!UICONTROL Celular]** > **[!UICONTROL É Celular]** é [!DNL true]

  ![iPhone](/help/main/r-release-notes/assets/iphone.png)

Muitas outras configurações são possíveis, por exemplo, quando as condições são negadas. Exemplos de condições negadas incluem:

* **Para navegador não corresponde ao iPhone**: **[!UICONTROL Celular]** > **[!UICONTROL Fornecedor de Dispositivo]** **[!UICONTROL não corresponde]** **[!UICONTROL Apple]** com um contêiner Ou com **[!UICONTROL Celular]** > **[!UICONTROL Is Celular]** é **[!UICONTROL falso]**

  ![Não é celular](/help/main/r-release-notes/assets/mobile-phone-false.png)

* **Para navegador não corresponde ao iPad**: **[!UICONTROL Mobile]** > **[!UICONTROL Fornecedor do Dispositivo]** **[!UICONTROL não corresponde]** **[!UICONTROL Apple]** com um contêiner Ou com **[!UICONTROL Mobile]** > **[!UICONTROL Is Tablet]** é **[!UICONTROL false]**

  ![Não é tablet](/help/main/r-release-notes/assets/tablet-false.png)

### Públicos-alvo criados usando scripts de perfil {#profile-scripts}

Se `user.browserType` for usado em públicos-alvo [!DNL Target Classic] herdados ou em scripts de perfil, faça as seguintes alterações:

* **BrowserType é iPhone:** Substitua `user.browserType=="iphone"` por `profile.mobile.deviceVendor == "Apple" && profile.mobile.isMobilePhone`.
* **BrowserType não é iPhone:** Substitua `user.browserType!="iphone"` por `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isMobilePhone`.
* **BrowserType é iPad:** Substitua `user.browserType=="ipad"` por `profile.mobile.deviceVendor == "Apple" && profile.mobile.isTablet`.
* **BrowserType não é iPad:** Substitua `user.browserType!="ipad"` por `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isTablet`.

## Vídeo de treinamento {#training-video}

+++ Criação de públicos-alvo

Este vídeo inclui informações sobre o uso de categorias de público-alvo:

* Criar públicos-alvo
* Definir categorias de públicos-alvo

>[!VIDEO](https://video.tv.adobe.com/v/3507774?captions=por_br)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-browser.md}}
