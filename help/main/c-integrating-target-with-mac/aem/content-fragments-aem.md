---
keywords: experiência;json;aem;gerenciador de experiência da adobe;exportar para o adobe target;fragmentos de conteúdo;fragmentos;CF;cf;headless;personalização;experimentação
description: Saiba como usar [!DNL Adobe Experience Manager] [!UICONTROL Fragmentos de conteúdo] em [!DNL Adobe Target] atividades.
title: '[!UICONTROL Fragmentos de conteúdo] do AEM'
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 2057d9fe-c0f9-41d5-82e1-529db9ef7ca5
TQID: https://experienceleague.adobe.com/tb500kFSZoR3czs10Gs3EIOWEX2ybnd7tSWwDmWSMWQ
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '661'
ht-degree: 13%
---
# [!UICONTROL Fragmentos de conteúdo] do AEM {#aem-content-fragments}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como configurar [!DNL Adobe Experience Manager] (AEM) **[!UICONTROL Fragmentos de Conteúdo]** e como usá-los em atividades [!DNL Target].

>[!ENDSHADEBOX]

Os **[!UICONTROL Fragmentos de Conteúdo]** (CFs) criados no [!DNL Adobe Experience Manager] (AEM) podem ser usados em atividades do [!DNL Target] para auxiliar na personalização e experimentação headless.

Para os tipos de atividades e os compositores que oferecem suporte a **[!UICONTROL Fragmentos de experiência]** e **[!UICONTROL Fragmentos de conteúdo]**, e para saber mais sobre os dois tipos de fragmento, consulte a [visão geral dos Fragmentos de experiência e Fragmentos de conteúdo do AEM](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability).

## Requisitos {#requirements}

Este recurso requer uma conta de cliente do [!DNL Adobe Experience Manager as a Cloud Service], portanto, o [[!DNL AEM] as a Cloud Service](https://experienceleague.adobe.com/docs/experience-manager-cloud-service.html?lang=pt-BR){target=_blank} deve ser usado. O representante de conta pode ajudar a garantir que os requisitos para usar esse recurso sejam atendidos.

Entre em contato com o [Atendimento ao cliente da Adobe Target](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) para habilitar a integração e obter os detalhes de autenticação.

## Configurar [!UICONTROL Fragmentos de conteúdo] em [!DNL AEM] {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

Para exportar **[!UICONTROL Fragmentos de conteúdo]** para usar em atividades [!DNL Target], algumas etapas preliminares devem ser executadas em [!DNL AEM]. A documentação a seguir os descreve:

| Tarefa | Documentação |
|---|---|
| Exportando **[!UICONTROL fragmentos de conteúdo]** para [!DNL Target] | [Exportar fragmentos de conteúdo para o Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/integrations/content-fragments-target.html?lang=pt-BR){target=_blank} |
| Projetar, criar, preparar e publicar **[!UICONTROL Fragmentos de conteúdo]** | [[!UICONTROL Fragmentos de conteúdo]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/content-fragments.html?lang=pt-BR){target=_blank} e [Trabalhando com Fragmentos de conteúdo](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/administering/content-fragments/content-fragments.html?lang=pt-BR){target=_blank} |

## Usar [!UICONTROL Fragmentos de conteúdo] em [!DNL Target] atividades {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

Depois que as tarefas anteriores forem executadas, o **[!UICONTROL Fragmento do conteúdo]** será exibido na página **[!UICONTROL Ofertas]** em [!DNL Target].

### Comportamento de importação {#import-behavior}

Os pontos a seguir descrevem como os **[!UICONTROL Fragmentos de conteúdo]** são importados para o [!DNL Target]:

* Atualmente, [!DNL Target] procura por **[!UICONTROL Fragmentos de conteúdo]** para importar a cada dez minutos. O **[!UICONTROL Fragmento do Conteúdo]** importado deve estar disponível em [!DNL Target] dentro de dez minutos, mas esse intervalo de tempo deve ficar mais curto no futuro.
* O **[!UICONTROL Fragmento do Conteúdo]** é importado para [!DNL Target] como uma oferta JSON. A versão &quot;principal&quot; do **[!UICONTROL Fragmento do conteúdo]** permanece em [!DNL AEM]. O **[!UICONTROL Fragmento do Conteúdo]** não pode ser editado em [!DNL Target].
* **[!UICONTROL Fragmentos de conteúdo]** não podem ser criados usando [!DNL Adobe I/O]. Crie **[!UICONTROL Fragmentos de conteúdo]** usando o AEM, conforme explicado acima.
* Se o **[!UICONTROL Fragmento de Conteúdo]** for atualizado no AEM, ele deverá ser publicado e exportado para [!DNL Target] novamente para que [!DNL Target] possa usar as alterações mais recentes.

### Visualizar os fragmentos de conteúdo no Target {#view-fragments}

A lista de ofertas pode ser filtrada e pesquisada por **[!UICONTROL HTML XFs]**, **[!UICONTROL JSON XFs]** e **[!UICONTROL Fragmentos de Conteúdo]** para distinguir entre os diferentes tipos de ofertas que são exportados para [!DNL Target].

![Filtrar por tipos de fragmento de conteúdo (HTML ou JSON) na interface do Target](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

Para ver informações adicionais sobre um **[!UICONTROL Fragmento do conteúdo]**, passe o mouse sobre ele na lista e clique no ícone **[!UICONTROL Exibir]** ![ícone Informações](/help/main/assets/icons/InfoOutline.svg). As informações incluem o **[!UICONTROL Nome]**, **[!UICONTROL Tipo]**, **[!UICONTROL ID da Oferta]**, **[!UICONTROL Caminho da Oferta]** e as últimas modificações. Clique em **[!UICONTROL Exibir Detalhes Completos]** para ver as atividades que fazem referência a esta oferta.

### Consumir fragmentos de conteúdo em atividades {#consume-fragments}

**[!UICONTROL Fragmentos de conteúdo]** podem ser consumidos em [!DNL Target] atividades usando somente o [Experience Composer baseado em formulário](/help/main/c-experiences/form-experience-composer.md). Eles *não podem* ser consumidos em [!DNL Target] atividades usando o **[!UICONTROL Visual Experience Composer]** (VEC), pois **[!UICONTROL Fragmentos de conteúdo]** são exportados como JSON no [!DNL Target] e não podem ser usados em atividades criadas usando o [VEC](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md).

>[!TIP]
>
>Use a Inteligência artificial, o Aprendizado de máquina e as recomendações com **[!UICONTROL Fragmentos de conteúdo]**:
>
>* Para usar toda a funcionalidade de inteligência automatizada e aprendizado de máquina do [!DNL Target], selecione [Alocação automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) ou [Direcionamento automático](/help/main/c-activities/auto-target/auto-target-to-optimize.md) ao criar uma atividade de **[!UICONTROL Teste A/B]**.
>
>* Não há suporte para **[!UICONTROL Fragmentos de conteúdo]** em [!DNL Recommendations] atividades. No entanto, para usar **[!UICONTROL Fragmentos de conteúdo]** para recomendações, crie uma atividade de **[!UICONTROL Teste A/B]** (incluindo **[!UICONTROL Alocação automática]** e **[!UICONTROL Direcionamento automático]**) ou uma atividade de **[!UICONTROL Direcionamento de experiência]** (XT) e [inclua recomendações como uma oferta](/help/main/c-recommendations/recommendations-as-an-offer.md).

As etapas a seguir inserem um **[!UICONTROL Fragmento do conteúdo]** em uma experiência no **[!UICONTROL Experience Composer baseado em formulário]**.

1. No [!DNL Target], ao criar ou editar uma experiência no [Experience Composer baseado em formulário](/help/main/c-experiences/form-experience-composer.md#form-experience-composer), selecione o local da página em que o conteúdo do [!DNL AEM] deve ser inserido e selecione **[!UICONTROL Alterar fragmento de conteúdo]** para exibir a lista **[!UICONTROL Alterar um fragmento de conteúdo]**.

   A lista **[!UICONTROL Fragmento do Conteúdo]** exibe o conteúdo criado em [!DNL AEM] que está agora nativamente disponível dentro de [!DNL Target].

1. Selecione o **[!UICONTROL Fragmento do conteúdo]** desejado e clique em **[!UICONTROL Salvar]**.

1. Termine configurando a atividade.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-content-fragments-aem.md}}
