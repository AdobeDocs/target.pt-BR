---
keywords: opções do visual experience composer;opções do experience composer;opções de experiência;decisão de oferta;offer decisioning;ajo;otimizador de jornadas
description: Saiba como adicionar a uma atividade uma decisão de oferta criada em [!DNL Adobe Journey Optimizer].
title: Usar decisões de oferta
feature: Integrations
role: User
level: Intermediate
exl-id: cec46d5c-bb5e-4cc9-8785-370f158d3f8e
badge: label="Legado" type="Informative"
TQID: https://experienceleague.adobe.com/xEae4As4rNbPv-an3Iu8PCMzxftSAmN4iu0PEq6VDFQ
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1008'
ht-degree: 3%
---
# Usar decisões de oferta {#offer-decision}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como adicionar uma decisão de oferta criada em [!DNL Adobe Journey Optimizer] a uma atividade [!DNL Target], incluindo os requisitos, casos de uso de exemplo e limitações.

>[!ENDSHADEBOX]

O [!DNL Adobe Target] com [!DNL Adobe Journey Optimizer] decisões de oferta determina e entrega a próxima melhor oferta para visitantes na Web e em dispositivos móveis.

As decisões de oferta criadas em [!DNL Adobe Journey Optimizer] podem ser adicionadas às atividades [!DNL Target] (teste A/B manual **[!UICONTROL 3&rbrace; ou**&#x200B;[!UICONTROL &#x200B; Direcionamento de experiência &#x200B;]&#x200B;**) usando o**&#x200B;[!UICONTROL &#x200B; Visual Experience Composer &#x200B;]&#x200B;**(VEC) ou o**&#x200B;[!UICONTROL &#x200B; Form-Based Composer &#x200B;]&#x200B;**), para testar e entregar ofertas personalizadas aos visitantes nos canais de entrada alimentados pelo [!DNL Target].]**

Para obter mais informações sobre [!DNL Adobe Journey Optimizer] e decisões de oferta, consulte [Introdução ao Journey Optimizer](https://experienceleague.adobe.com/docs/journey-optimizer/using/get-started/get-started.html?lang=pt-BR) e [Sobre o Gerenciamento de Decisões](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/get-started-decision/starting-offer-decisioning.html?lang=pt-BR).

## Requisitos {#requirements}

Os requisitos a seguir se aplicam ao uso de decisões de oferta em [!DNL Target].

| Requisito | Detalhes |
|---|---|
| Implementação | [!DNL Adobe Target Standard] ou [!DNL Adobe Target Premium] implementados usando o [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=pt-BR){target=_blank}. O recurso não está disponível quando [!DNL Target] é implementado com a at.js ou outros [!DNL Target] SDKs. |
| [!DNL Adobe Journey Optimizer] | [!DNL Adobe Journey Optimizer Ultimate] (AJO + Offer Decisioning), ou [!DNL Adobe Experience Platform] e o complemento de serviços de aplicativos **[!UICONTROL Offer Decisioning]**. |
| Tipos de atividades | A integração [!DNL Target]/[!DNL Adobe Journey Optimizer] dá suporte somente às atividades [manuais **[!UICONTROL Teste A/B]**](/help/main/c-activities/t-test-ab/test-ab.md#types) e [**[!UICONTROL Direcionamento de Experiência]**](/help/main/c-activities/t-experience-target/experience-target.md) (XT). O recurso não está disponível para outros tipos de atividade. |

## Casos de uso de exemplo {#sample-use-cases}

Os exemplos a seguir mostram como a integração [!DNL Target]/[!DNL Adobe Journey Optimizer] pode ser usada para fornecer decisões de oferta em atividades [!DNL Target].

### Merchandising esportivo

Um profissional de marketing de uma liga esportiva deseja personalizar o conteúdo na página inicial (no desktop e no site para dispositivos móveis). O conteúdo é personalizado com base em várias dimensões e uma oferta para comprar produtos de franquia relacionados é apresentada. As dimensões são:

* A equipe favorita do visitante
* Atividade recente de atleta ou jogador (por exemplo, movimento da equipe, atualizações de contrato ou lesões)

Por exemplo, uma experiência personalizada é entregue para cada uma das seguintes regiões: Dortmund, Frankfurt e Bochum, e para usuários que são fãs implícitos e explícitos dessas equipes. Como métricas, o profissional de marketing observa as visitas e clica no site de mercadorias.

O profissional de marketing projeta uma atividade **[!UICONTROL Teste A/B]** (divisão 50/50) entre a experiência padrão e a experiência personalizada (que inclui uma decisão de oferta com ofertas para cada região e equipe). Essa atividade determina a conversão e o aumento da experiência personalizada em relação ao controle.

### Plataformas de streaming de jogos

Um profissional de marketing de uma organização de jogos deseja fornecer uma oferta personalizada de uma plataforma de streaming de jogos para usuários de desktop e dispositivos móveis de diferentes regiões: Alemanha, França, México e Brasil. Quando um visitante acessa o site de desktop ou móvel de uma dessas regiões geográficas, uma oferta para transmissão de jogos é entregue no idioma local e com um preço correspondente na moeda local.

No [!DNL Adobe Journey Optimizer], uma oferta principal da página inicial personalizada pode ser criada para cada uma das regiões geográficas direcionadas, além de uma oferta substituta com uma página inicial principal padrão. Uma decisão de oferta que incorpore essas ofertas e suas regras de qualificação pode ser criada. Em seguida, em [!DNL Target], uma atividade do [!DNL Experience Targeting] (XT) pode ser criada e essa decisão de oferta pode ser inserida no site de desktop ou móvel para fornecer a experiência personalizada aos visitantes.

## Criar uma experiência que use uma decisão de oferta {#create-experience}

Para testar e entregar ofertas personalizadas, adicione uma decisão de oferta a uma experiência de uma atividade [!DNL Target].

1. Ao editar ou criar uma atividade manual de **[!UICONTROL Teste A/B]** ou **[!UICONTROL Direcionamento de experiência]** (XT) no **[!UICONTROL Visual Experience Composer]** (VEC), clique em um elemento de página para exibir o [menu de opções](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md).

   ![Menu Opções no Visual Experience Composer](assets/options-menu1.png)

   >[!NOTE]
   >
   >Uma experiência que usa **[!UICONTROL Decisões de oferta]** também pode ser criada no [**[!UICONTROL Experience Composer baseado em formulário]**](/help/main/c-experiences/form-experience-composer.md).

1. Clique em **[!UICONTROL Substituir conteúdo]** e em **[!UICONTROL Decisão de oferta]**.

   A opção **[!UICONTROL Offer Decision]** está disponível somente ao editar ou criar [atividades manuais de **[!UICONTROL Teste A/B]**](/help/main/c-activities/t-test-ab/test-ab.md#types) ou [**[!UICONTROL Direcionamento de experiência]**](/help/main/c-activities/t-experience-target/experience-target.md) (XT). Essa opção não está disponível para outros tipos de atividade. As opções disponíveis no menu variam de acordo com o elemento selecionado.

   ![Menu Opções no Visual Experience Composer](assets/options-menu.png)

1. No painel **[!UICONTROL Adicionar decisão de oferta]** no lado direito do VEC, selecione a sandbox desejada e clique em **[!UICONTROL Selecionar decisão de oferta]**.

   Uma [sandbox](https://experienceleague.adobe.com/docs/experience-platform/sandbox/ui/overview.html?lang=pt-BR){target=_blank} em [!DNL Adobe Experience Platform] particiona uma instância em ambientes virtuais. Por exemplo, um ambiente de produção e um ambiente de preparo podem existir. Um [posicionamento](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/create-components/creating-placements.html?lang=pt-BR){target=_blank} em [!DNL Adobe Journey Optimizer] ajuda a garantir que o conteúdo de oferta correto seja exibido no local correto.

   ![Listas suspensas de Sandbox e Posicionamentos na caixa de diálogo Adicionar Decisão de Oferta](/help/main/c-integrating-target-with-mac/ajo/assets/sandbox-placement.png)

1. Selecione o posicionamento de oferta e a decisão de oferta desejados e clique em **[!UICONTROL Adicionar]**.

   ![Caixa de diálogo Selecionar decisão de oferta](/help/main/c-integrating-target-with-mac/ajo/assets/select-offer-decision.png)

1. O site é exibido no VEC, onde a decisão de oferta recém-criada é mostrada no painel **[!UICONTROL Modificações]**. Uma oferta em **[!UICONTROL Visualização da oferta]** na parte inferior do painel **[!UICONTROL Decisão da oferta]** pode ser clicada para examinar a decisão da oferta.

   <!--You can examine the various offers contained in the offer by clicking the appropriate icon at the bottom of the [!UICONTROL Offer Preview] dialog box, including the fallback offer. A fallback offer is the default offer displayed when a visitor is not eligible for any of the personalized offers in the collection.-->

   ![Visualização da oferta](assets/offer-preview2.png)

1. Conclua a criação da atividade concluindo as etapas **[!UICONTROL Direcionamento]** e **[!UICONTROL Metas e Configurações]** do fluxo de trabalho guiado de três partes.

   >[!IMPORTANT]
   >
   >Para garantir que a atividade [!DNL Target] seja personalizada, verifique se as datas de início e término da atividade atual estão sincronizadas com as datas de início e término da decisão de oferta em [!DNL Adobe Journey Optimizer]. Se as datas de início e término de [!DNL Target] estiverem fora do intervalo de datas da decisão de oferta, o conteúdo [!DNL Target] padrão será exibido para os visitantes.

## Observações e limitações {#limitations}

Considere as seguintes informações ao trabalhar com decisões de oferta:

* O [[!UICONTROL Analytics como fonte de relatórios]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) não pode ser usado quando decisões de oferta são usadas em uma atividade. Escolha [!DNL Target] como fonte de relatórios na página **[!UICONTROL Metas e configurações]** durante a configuração da atividade se as decisões de oferta forem usadas na atividade.
* Ofertas com o tipo de conteúdo text/html não são compatíveis com a entrega de conteúdo deliveryURL. A deliveryURL é suportada somente pelo [Experience Composer baseado em formulário](/help/main/c-experiences/form-experience-composer.md), onde o cliente é responsável por buscar e compor explicitamente o conteúdo.
* Os relatórios de [!DNL Target] não fornecem relatórios de nível de decisão de oferta.
* A visualização de [links de controle de qualidade](/help/main/c-activities/c-activity-qa/activity-qa.md) para [!DNL Target] experiências que contêm decisões de oferta afeta o limite de frequência definido em [!DNL Adobe Journey Optimizer] para essas decisões de oferta.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-offer-decision.md}}
