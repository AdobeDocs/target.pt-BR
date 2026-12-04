---
keywords: aem;experience manager;adobe experience manager;integrar;integração;fragmentos de experiência;fragmentos de conteúdo
description: Saiba como usar os fragmentos de experiência e conteúdo do [!DNL Adobe Experience Manager] em atividades do [!DNL Adobe Target].
title: Introdução aos [!UICONTROL Fragmentos de experiência] e [!UICONTROL Fragmentos de conteúdo] do AEM
feature: Integrations
role: User
level: Beginner, Intermediate
exl-id: 6f1a02da-8f59-4a8b-8e97-c20444ef53c8
TQID: https://experienceleague.adobe.com/OlgveSjoE0rh1orFsbEZVCSbjd3TKEk8fdBbbXtLxhA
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
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '390'
ht-degree: 12%
---
# Introdução aos [!UICONTROL Fragmentos de experiência] e [!UICONTROL Fragmentos de conteúdo] do AEM {#aem-fragments}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como os [!DNL Adobe Experience Manager] (AEM) **[!UICONTROL Fragmentos de experiência]** e os **[!UICONTROL Fragmentos de conteúdo]** são usados em atividades [!DNL Target] e onde cada tipo de fragmento está disponível.

>[!ENDSHADEBOX]

Os **[!UICONTROL Fragmentos de Experiência]** (XFs) e os **[!UICONTROL Fragmentos de Conteúdo]** (CFs) criados no [!DNL Adobe Experience Manager] (AEM) podem ser usados em atividades do [!DNL Target] para auxiliar na otimização e na personalização.

## Visão Geral {#overview}

O uso de **[!UICONTROL Fragmentos de Experiência]** e **[!UICONTROL Fragmentos de Conteúdo]** criados em [!DNL AEM] em [!DNL Target] atividades combina a facilidade de uso e o poder do [!DNL AEM] com os recursos de Inteligência Artificial (AI) e Aprendizado de Máquina (ML) do [!DNL Target], para testar e personalizar experiências em escala.

O [!DNL AEM] reúne todo o conteúdo e ativos em um local central, o que impulsiona a estratégia de personalização. O [!DNL AEM] possibilita a criação de conteúdo para desktops, tablets e dispositivos móveis em um único local sem escrever código. Não há necessidade de criar páginas para cada dispositivo, pois o [!DNL AEM] ajusta automaticamente cada experiência para cada dispositivo usando o conteúdo.

O [!DNL Target] fornece experiências personalizadas em escala com base em uma combinação de abordagens de aprendizado de máquina baseadas em regras e AI que incorporam variáveis comportamentais, contextuais e offline.

**[!UICONTROL Fragmentos de experiência]** e **[!UICONTROL Fragmentos de conteúdo]** vinculam os criadores e gerentes de conteúdo e experiência aos profissionais de otimização e personalização que impulsionam os resultados de negócios usando o [!DNL Target].

## Disponibilidade e requisitos {#availability}

Esses recursos exigem uma conta de cliente do [!DNL Adobe Experience Manager] (AEM). Os requisitos e os compositores diferem para cada tipo de fragmento.

| Tipo de fragmento | Requisitos | Compositores que podem consumir o fragmento |
|---|---|---|
| **[!UICONTROL Fragmentos de experiência]** | [Requisitos de Fragmento de experiência](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md#requirements) | O [Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) e o [Experience Composer baseado em formulário](/help/main/c-experiences/form-experience-composer.md) |
| **[!UICONTROL Fragmentos de conteúdo]** | [Requisitos do fragmento de conteúdo](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md#requirements) | Somente o [Experience Composer baseado em formulário](/help/main/c-experiences/form-experience-composer.md) |

A disponibilidade dos **[!UICONTROL Fragmentos de experiência]** e **[!UICONTROL Fragmentos de conteúdo]** depende do tipo de atividade.

| Tipo de atividade | Disponível |
|---|---|
| [**[!UICONTROL Teste A/B]**](/help/main/c-activities/t-test-ab/test-ab.md) | Sim |
| [**[!UICONTROL Alocação automática]**](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Sim |
| [**[!UICONTROL Direcionamento automático]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Sim |
| [**[!UICONTROL Automated Personalization &#x200B;]**(AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | Sim |
| [**[!UICONTROL Direcionamento de experiência &#x200B;]**(XT)](/help/main/c-activities/t-experience-target/experience-target.md) | Sim |
| [**[!UICONTROL Teste multivariado &#x200B;]**(MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Não |
| [**[!UICONTROL Recomendações]**](/help/main/c-recommendations/recommendations.md) | Não |

## Diferença entre Fragmentos de experiência e Fragmentos de conteúdo {#difference}

[!DNL Adobe Experience Manager] **[!UICONTROL Fragmentos de experiência]** e **[!UICONTROL Fragmentos de conteúdo]** podem parecer semelhantes na superfície, mas cada tipo de fragmento desempenha funções principais em casos de uso diferentes.

Para obter mais informações sobre como os **[!UICONTROL Fragmentos de experiência]** e os **[!UICONTROL Fragmentos de conteúdo]** são semelhantes e diferentes, e quando e como usá-los, consulte [Entender os [!UICONTROL Fragmentos de conteúdo] e os [!UICONTROL Fragmentos de experiência]](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/content-fragments/understand-content-fragments-and-experience-fragments.html?lang=pt-BR){target=_blank}.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-aem-experience-and-content-fragments.md}}
