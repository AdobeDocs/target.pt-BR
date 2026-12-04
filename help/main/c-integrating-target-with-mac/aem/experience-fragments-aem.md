---
keywords: experience;aem;adobe experience manager;exportar para adobe target;fragmentos de experiência;fragmentos;XF
description: Saiba como usar [!DNL Adobe Experience Manager] [!UICONTROL Fragmentos de experiência] em [!DNL Adobe Target] atividades.
title: '[!UICONTROL Fragmentos de experiência] do AEM'
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 400d0cde-e435-4cac-9bf0-64a6cad98995
TQID: https://experienceleague.adobe.com/-W1ELJx0ajes6BPEVIiS8q6ebmRLTTgIrxvGMUEWEaM
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1188'
ht-degree: 15%
---
# [!UICONTROL Fragmentos de experiência] do AEM {#aem-experience-fragments}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como configurar [!DNL Adobe Experience Manager] (AEM) **[!UICONTROL Fragmentos de experiência]** e como usá-los em atividades [!DNL Target].

>[!ENDSHADEBOX]

Os **[!UICONTROL Fragmentos de experiência]** (XFs) criados em [!DNL Adobe Experience Manager] (AEM) podem ser usados em atividades de [!DNL Target] para auxiliar na otimização e na personalização.

Para os tipos de atividades e os compositores que oferecem suporte a **[!UICONTROL Fragmentos de experiência]** e **[!UICONTROL Fragmentos de conteúdo]**, e para saber mais sobre os dois tipos de fragmento, consulte a [visão geral dos Fragmentos de experiência e Fragmentos de conteúdo do AEM](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability).

## Requisitos {#requirements}

Este recurso requer uma conta de cliente do [!DNL Adobe Experience Manager] (AEM). A funcionalidade **[!UICONTROL Fragmentos de Experiência]** deve ser provisionada dentro de [!DNL Target], e o [!DNL AEM] as a Cloud Service ou o [!DNL AEM] 6.5 (ou posterior) deve ser usado. O representante de conta pode ajudar a garantir que os seguintes requisitos sejam atendidos para usar esse recurso:

| Produto | Requisito |
|---|---|
| [!DNL Adobe Experience Manager] | [!DNL Adobe Experience Manager] as a Cloud Service ou [!DNL Adobe Experience Manager] 6.5 |
| [!DNL Adobe Target] | Conta do [!DNL Adobe Target Standard] ou [!DNL Adobe Target Premium]. |

Entre em contato com o [Atendimento ao cliente da Adobe Target](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) para habilitar a integração e obter os detalhes de autenticação.

## Configurar [!UICONTROL Fragmentos de experiência] em [!DNL AEM] {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

Para usar [!DNL AEM] **[!UICONTROL Fragmentos de experiência]** em [!DNL Target], as etapas a seguir devem ser executadas.

### Etapa 1: integrar o [!DNL AEM] com o [!DNL Target]

A integração está descrita na seguinte documentação:

| Versão | Documentação |
|---|---|
| [!DNL AEM] as a Cloud Service | [Integração com o Adobe Target](https://experienceleague.adobe.com/pt-br/docs/experience-manager-cloud-service/content/sites/integrations/integrating-adobe-target){target=_blank} |
| Adobe Developer | [Integração com o Adobe Target usando o Adobe I/O](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/integration-target-ims-adobe-io.html?lang=pt-BR){target=_blank} |
| [!DNL AEM] 6.5 | [Aceitando Adobe Analytics e Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/opt-in.html?lang=pt_BR){target=_blank} |

### Etapa 2: criar o fragmento de experiência

**[!UICONTROL Fragmentos de experiência]** criados em [!DNL AEM]. Para obter mais informações, consulte a seguinte documentação:

| Versão | Documentação |
|---|---|
| [!DNL AEM] as a Cloud Service | [[!UICONTROL Fragmentos de experiência]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/experience-fragments.html?lang=pt-BR){target=_blank} |
| [!DNL AEM] 6.5 | [[!UICONTROL Fragmentos de experiência]](https://experienceleague.adobe.com/docs/experience-manager-65/authoring/authoring/experience-fragments.html?lang=pt_BR){target=_blank} |

### Etapa 3: configurar [!DNL AEM] para compartilhar o [!UICONTROL Fragmento de experiência] com [!DNL Target]

As etapas a seguir consideram que alguém na organização tenha criado a configuração [!DNL Adobe Target].

1. Dentro de [!DNL AEM], selecione o **[!UICONTROL Fragmento de Experiência]** desejado ou sua pasta recipiente, depois clique em **[!UICONTROL Propriedades]**.

1. Clique na guia **[!UICONTROL Cloud Services]** e, na lista suspensa **[!UICONTROL Configuração do Cloud Service]**, selecione **[!UICONTROL Adobe Target]**.

1. Clique em **[!UICONTROL Salvar e fechar]**.

### Etapa 4: publique o [!UICONTROL Fragmento de experiência] e exporte-o para o [!DNL Target]

As instruções passo a passo dependem da versão [!DNL AEM]:

| Versão | Documentação |
|---|---|
| [!DNL AEM] as a Cloud Service | [Exportando [!UICONTROL Fragmentos de experiência] para o Adobe Target](https://experienceleague.adobe.com/pt-br/docs/experience-manager-cloud-service/content/sites/integrations/experience-fragments-target?lang=en){target=_blank} |
| [!DNL AEM] 6.5 | [Exportar um fragmento de experiência para o Target](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/experience-fragments-target.html?lang=pt-BR){target=_blank} |

## Usar [!UICONTROL Fragmentos de experiência] em [!DNL Target] atividades {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

Depois que as tarefas anteriores forem executadas, o **[!UICONTROL Fragmento de experiência]** será exibido na página **[!UICONTROL Ofertas]** em [!DNL Target].

### Comportamento de importação {#import-behavior}

Os pontos a seguir descrevem como os **[!UICONTROL Fragmentos de experiência]** são importados para o [!DNL Target]:

* [!DNL Target] atualmente procura por **[!UICONTROL Fragmentos de experiência]** para importar a cada dez minutos. O **[!UICONTROL Fragmento de Experiência]** importado deve estar disponível em [!DNL Target] dentro de dez minutos, mas esse intervalo de tempo deve ficar mais curto no futuro.
* O **[!UICONTROL Fragmento de experiência]** é importado para [!DNL Target] como uma oferta HTML ou JSON. A versão &quot;principal&quot; do **[!UICONTROL Fragmento de experiência]** permanece em [!DNL AEM]. O **[!UICONTROL Fragmento de experiência]** não pode ser editado em [!DNL Target].
* **[!UICONTROL Fragmentos de experiência]** não podem ser criados usando [!DNL Adobe Developer]. Crie **[!UICONTROL Fragmentos de experiência]** usando o AEM, conforme explicado acima.
* Se o **[!UICONTROL Fragmento de Experiência]** for atualizado no AEM, ele deverá ser publicado e exportado para [!DNL Target] novamente para que [!DNL Target] possa usar as alterações mais recentes.

### Exibir os fragmentos de experiência no Target {#view-fragments}

A lista de ofertas pode ser filtrada e pesquisada por **[!UICONTROL HTML XFs]** e **[!UICONTROL JSON XFs]** para distinguir entre os tipos **[!UICONTROL Fragmento de Experiência]** exportados para [!DNL Target].

![Filtrar por tipos de fragmentos de experiência (HTML ou JSON) na interface do Target](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

Para ver informações adicionais sobre um **[!UICONTROL Fragmento de experiência]**, passe o mouse sobre ele na lista e clique no ícone **[!UICONTROL Exibir]** ![ícone Informações](/help/main/assets/icons/InfoOutline.svg). As informações incluem o **[!UICONTROL Nome]**, **[!UICONTROL Tipo]**, **[!UICONTROL ID da Oferta]**, **[!UICONTROL Caminho da Oferta]** e as últimas modificações. Clique em **[!UICONTROL Exibir Detalhes Completos]** para ver as atividades que fazem referência a esta oferta.

![Pop-up de informações do fragmento de experiência](/help/main/c-integrating-target-with-mac/aem/assets/xf-info-popup.png)

### Consumir fragmentos de experiência nas atividades {#consume-fragments}

**[!UICONTROL Fragmentos de experiência]** podem ser consumidos em [!DNL Target] atividades usando o [Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) e o [Experience Composer baseado em formulário](/help/main/c-experiences/form-experience-composer.md).

>[!TIP]
>
>Use a Inteligência artificial, o Aprendizado de máquina e as recomendações com **[!UICONTROL Fragmentos de experiência]**:
>
>* Para usar toda a funcionalidade de inteligência automatizada e aprendizado de máquina do [!DNL Target], selecione [Alocação automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) ou [Direcionamento automático](/help/main/c-activities/auto-target/auto-target-to-optimize.md) ao criar uma atividade.
>
>* Não há suporte para **[!UICONTROL Fragmentos de experiência]** em [!DNL Recommendations] atividades. No entanto, para usar **[!UICONTROL Fragmentos de experiência]** para recomendações, crie uma atividade de **[!UICONTROL Teste A/B]** (incluindo **[!UICONTROL Alocação automática]** e **[!UICONTROL Direcionamento automático]**) ou uma atividade de **[!UICONTROL Direcionamento de experiência]** (XT) e [inclua recomendações como uma oferta](/help/main/c-recommendations/recommendations-as-an-offer.md).

#### Consumir fragmentos de experiência usando o VEC {#consume-vec}

1. No [!DNL Target], ao criar ou editar uma experiência no [Visual Experience Composer](/help/main/c-experiences/experiences.md#experiences-overview), clique no local da página em que o conteúdo do [!DNL AEM] deve ser inserido, em seguida, clique em **[!UICONTROL Substituir conteúdo]** > **[!UICONTROL Fragmento de experiência]** para exibir a caixa de diálogo **[!UICONTROL Fragmento de experiência]**.

   A caixa de diálogo **[!UICONTROL Fragmento de Experiência]** exibe o conteúdo criado em [!DNL AEM] que está agora nativamente disponível dentro de [!DNL Target].

   >[!NOTE]
   >
   >A opção **[!UICONTROL Substituir Conteúdo]** não está disponível para imagens. Para usar essa opção com uma imagem, clique no elemento de container que contém a imagem desejada.

   ![imagem experience_fragment_list](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

1. Selecione o **[!UICONTROL Fragmento de experiência]** desejado e clique em **[!UICONTROL Adicionar]**.

1. Termine configurando a atividade. A configuração depende do tipo de atividade:

   | Tipo de atividade | Documentação |
   |---|---|
   | **[!UICONTROL Teste A/B]** | [Criar um teste A/B](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md) |
   | **[!UICONTROL Alocação automática]** | [Alocação automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) |
   | **[!UICONTROL Direcionamento automático]** | [Direcionamento automático](/help/main/c-activities/auto-target/auto-target-to-optimize.md) |
   | **[!UICONTROL Automated Personalization]** (AP) | [Criando uma Atividade Automated Personalization](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity) |
   | **[!UICONTROL Direcionamento de experiência]** (XT) | [Criar uma atividade de direcionamento de experiência](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity) |
   | **Recommendations** em uma atividade **[!UICONTROL Teste A/B]** ou **[!UICONTROL XT]** | [Recommendations como uma oferta](/help/main/c-recommendations/recommendations-as-an-offer.md) |

>[!NOTE]
>
>**[!UICONTROL Fragmentos de experiência]** exportados como JSON em [!DNL Target] não podem ser usados em atividades criadas com o VEC. Somente **[!UICONTROL Fragmentos de experiência]** do HTML têm suporte em atividades baseadas em VEC. Para usar JSON **[!UICONTROL Fragmentos de experiência]**, use-os em atividades criadas com o [Experience Composer baseado em formulário](/help/main/c-experiences/form-experience-composer.md).

#### Consumir fragmentos de experiência usando o Experience Composer baseado em formulário {#consume-fbec}

1. No [!DNL Target], ao criar ou editar uma experiência no [Experience Composer baseado em formulário](/help/main/c-experiences/form-experience-composer.md#form-experience-composer), selecione o local da página onde o conteúdo do [!DNL AEM] deve ser inserido, clique no ícone **[!UICONTROL Mais Detalhes]** ( ![ícone Mais Detalhes](/help/main/assets/icons/MoreSmall.svg) ) e selecione **[!UICONTROL Alterar Fragmento de Experiência]** para exibir a caixa de diálogo **[!UICONTROL Alterar Fragmento de Experiência]**.

   ![imagem experience_fragment_list](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

   A caixa de diálogo **[!UICONTROL Fragmento de Experiência]** exibe o conteúdo criado em [!DNL AEM] que está agora nativamente disponível dentro de [!DNL Target].

1. Selecione o **[!UICONTROL Fragmento de experiência]** desejado e clique em **[!UICONTROL Adicionar]**.

1. Termine configurando a atividade.

## Remover clientlibs e HTML extras de [!UICONTROL Fragmentos de experiência] exportados para [!DNL Target] {#remove-clientlibs}

Quando as ofertas de **[!UICONTROL Fragmento de experiência]** são usadas com [!DNL Target] em uma página entregue pela AEM, a página de destino já contém as Bibliotecas de Clientes necessárias. Elementos extras do HTML na oferta também não são necessários.

Às vezes, páginas inteiras do HTML envolvem o **[!UICONTROL Fragmento de experiência]** e causam problemas. Certifique-se de que o **[!UICONTROL Fragmento de experiência]** seja uma pequena parte do HTML e não uma página HTML completa com HTML, HEAD, BODY e assim por diante.

Para obter mais informações, consulte [AEM 6.5: Removendo clientlibs de [!UICONTROL Fragmentos de experiência] exportados para o Target](https://www.linkedin.com/pulse/aem-65-removing-clientlibs-from-experience-fragments-exported-haser/){target=_blank}.

## Vídeo de treinamento: Usando o AEM [!UICONTROL Fragmentos de experiência] com [!DNL Adobe Target] {#training-video}

O vídeo a seguir mostra como configurar e usar **[!UICONTROL Fragmentos de experiência]**:

>[!VIDEO](https://video.tv.adobe.com/v/34848?captions=por_br)

>[!NOTE]
>
>O recurso de deeplink do [!DNL AEM] discutido aos 4:54 foi removido.

Para obter informações mais detalhadas, consulte [Usando [!UICONTROL Fragmentos de experiência] com o Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/personalization/experience-fragment-target-offer-feature-video-use.html?lang=pt_BR).

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-experience-fragments-aem.md}}
