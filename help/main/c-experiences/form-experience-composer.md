---
keywords: criador de experiências baseado em forma; criador baseado em forma; refinamentos
description: Saiba como usar o Experience Composer baseado em formulário do Adobe [!DNL Target] para criação de experiência não visual. Use este compositor quando o VEC não estiver disponível ou não for prático.
title: Como usar o Experience Composer baseado em formulário?
feature: Form-based Experience Composer
role: User
level: Intermediate
exl-id: d06a271b-f058-4c83-af75-da2a29774967
TQID: 'https://experienceleague.adobe.com/X67IwQIWaOUNZECFjyXCAFsxEr3-FunVIhlRugKsWm8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c3941678-bb9e-4bea-bdba-ce89c7d01eba
    internal-label: Activity tools
subfeature_v2:
  - id: b39680ca-97f2-4fca-8fdd-bea7ed8010de
    internal-label: Form based Experience Composer
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '891'
ht-degree: 4%
---
# Experience Composer baseado em formulário {#form-experience-composer}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como criar experiências e ofertas para uma atividade com o [!DNL Adobe Target] **[!UICONTROL Experience Composer baseado em formulário]**.

>[!ENDSHADEBOX]

O **[!UICONTROL Experience Composer baseado em formulário]** é uma interface não visual para criar as experiências e ofertas de uma atividade. Use-o para atividades de **[!UICONTROL Teste A/B]**, **[!UICONTROL Direcionamento de experiência]**, **[!UICONTROL Automated Personalization]** e **[!UICONTROL Recommendations]** quando o **[!UICONTROL Visual Experience Composer]** (VEC) não estiver disponível ou não for prático, por exemplo, para fornecer experiências e ofertas em emails, quiosques e assistentes de voz.

Uma atividade **[!UICONTROL Recommendations]** não contém experiências. Em vez disso, selecione os critérios e o design. Quando vários critérios ou designs são selecionados, o [!DNL Target] gera as experiências automaticamente.

## Abrir o compositor

Comece na caixa de diálogo de criação da atividade para abrir o **[!UICONTROL Experience Composer baseado em formulário]**.

1. Clique em **[!UICONTROL Criar atividade]** e selecione o tipo de atividade: **[!UICONTROL Teste A/B]**, **[!UICONTROL Direcionamento de experiência]**, **[!UICONTROL Automated Personalization]** ou **[!UICONTROL Recommendations]**.

1. Na caixa de diálogo **[!UICONTROL Criar Atividade]**, selecione **[!UICONTROL Formulário]**.

   ![](assets/form_1.png)

1. (Condicional) Para clientes [!DNL Target Premium], selecione um [espaço de trabalho](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) na lista suspensa **[!UICONTROL Escolher Workspace]**.

   A opção **[!UICONTROL Escolher Workspace]** é um recurso [[!DNL Target Premium]](/help/main/c-intro/intro.md#premium) e pode não ser exibida com uma licença [!DNL Target Standard].

1. Selecione uma propriedade.

1. Clique em **[!UICONTROL Criar]**.

   O compositor abre. A tela é diferente para uma atividade de **[!UICONTROL Recomendações]**, pois esse tipo de atividade não tem experiências.

## Configure a atividade

Cada atividade precisa de um nome, pelo menos um local e os públicos-alvo que se qualificam para ela.

1. Clique no ícone **[!UICONTROL Renomear]** ( ![Ícone Renomear](/help/main/assets/icons/MoreSmallListVert.svg) ), clique em **[!UICONTROL Renomear]**, digite um nome para a atividade e clique em **[!UICONTROL Salvar]**.

   {{activity-name-rules}}

1. Na lista suspensa **[!UICONTROL Selecionar Local]**, selecione um local na lista de locais disponíveis.

   Um local que não está listado também pode ser inserido, por exemplo, quando a mbox ainda não foi criada ou visualizada em uma página. Insira o nome do local com cuidado: se a ortografia ou as maiúsculas forem diferentes da chamada da mbox, a atividade não será entregue. Um local inserido manualmente é salvo na lista de locais dessa atividade, para que possa ser selecionado novamente na lista suspensa **[!UICONTROL Selecionar local]**.

   >[!NOTE]
   >
   >Um local inserido manualmente é salvo somente no contexto da atividade. Ele é criado quando uma chamada de delivery de conteúdo é feita. Depois disso, ele fica disponível em outras atividades, em públicos-alvo e em outras listas suspensas de locais.

   ![](assets/form_2.png)

1. Clique em **[!UICONTROL Adicionar refinamentos de público-alvo]**, selecione um ou mais [públicos-alvo](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522) e clique em **[!UICONTROL Concluído]**.

   No **[!UICONTROL Experience Composer baseado em formulário]**, a funcionalidade completa de público-alvo substituiu refinamentos. Refinamentos de atividades existentes foram migrados para [públicos somente atividade](/help/main/c-target/creating-activity-only-audience.md#concept_A6BADCF530ED4AE1852E677FEBE68483).

## Adicionar conteúdo a um local {#add-content}

No menu avançado ( ![Ícone do menu avançado](/help/main/assets/icons/MoreSmallList.svg) ) da seção **[!UICONTROL Conteúdo]**, selecione o tipo de conteúdo a ser entregue no local e especifique esse conteúdo. As opções disponíveis dependem do tipo de atividade.

![](assets/form_3.png)

### Selecionar conteúdo existente

Use estas opções para fornecer conteúdo que já existe em [!DNL Target].

* **[!UICONTROL Alterar oferta do HTML]**: selecione uma oferta existente do HTML.
* **[!UICONTROL Alterar oferta JSON]**: selecione uma oferta JSON existente.
* **[!UICONTROL Alterar Oferta de Imagem]**: selecione uma imagem que seja salva na biblioteca de conteúdo [!DNL Target]. Para adicionar um link à imagem (click-through, destino, página de aterrissagem e assim por diante):

  1. Clique em **[!UICONTROL Alterar oferta de imagem]**.
  1. Selecione a imagem e clique em **[!UICONTROL Editar Links]**.
  1. Insira a URL ou selecione a página do site e clique em **[!UICONTROL Atualizar]**.

* **[!UICONTROL Alterar fragmento de experiência]**: selecione um fragmento de experiência. Consulte [Fragmentos de experiência](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md).
* **[!UICONTROL Alterar fragmento do conteúdo]**: selecione um fragmento do conteúdo. Consulte [Fragmentos de conteúdo](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md).
* **[!UICONTROL Alterar Oferta de Redirecionamento]**: selecione uma oferta de redirecionamento existente. Consulte [Criar ofertas de redirecionamento](/help/main/c-experiences/c-manage-content/offer-redirect.md).
* **[!UICONTROL Alterar oferta remota]**: selecione uma oferta remota existente. Consulte [Criar ofertas remotas](/help/main/c-experiences/c-manage-content/about-remote-offers.md).

### Criar novo conteúdo

Use essas opções para criar uma nova oferta de código para a localização.

**Criar uma oferta do HTML:**

1. No menu avançado ( ![ícone de menu Avançado](/help/main/assets/icons/MoreSmallList.svg) ) da seção **[!UICONTROL Conteúdo]**, clique em **[!UICONTROL Criar Oferta do HTML]**.
1. Insira um nome de oferta.
1. Insira ou cole o código HTML na caixa **[!UICONTROL Código]**.
1. Clique em **[!UICONTROL Salvar]**.

**Criar uma oferta JSON:**

1. No menu avançado ( ![ícone de menu Avançado](/help/main/assets/icons/MoreSmallList.svg) ) da seção **[!UICONTROL Conteúdo]**, clique em **[!UICONTROL Criar Oferta JSON]**.

1. Insira um nome de oferta.

1. Insira ou cole o código JSON na caixa **[!UICONTROL Código]**.

1. Clique em **[!UICONTROL Salvar]**.

### Adicionar uma recomendação ou uma decisão de oferta

* **[!UICONTROL Adicionar recomendação]**: disponível para atividades de **[!UICONTROL Recomendações]**. Selecione o tipo de página e siga as etapas da interface. O cartão de critérios selecionado também inclui um link direto para editar esses critérios. Consulte [Criar uma atividade do Recommendations](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity).
* **[!UICONTROL Adicionar decisão de oferta]**: disponível na página **[!UICONTROL Direcionamento]** do fluxo de trabalho guiado de três etapas, somente para atividades manuais de **[!UICONTROL Teste A/B]** e **[!UICONTROL Direcionamento de experiência]** (XT). Adiciona uma oferta criada em [!DNL Adobe Journey Optimizer] à atividade para fornecer a melhor oferta dinâmica e experiência com o Offer Decisioning. Consulte [Usar decisões de oferta](/help/main/c-integrating-target-with-mac/ajo/offer-decision.md).

## Concluir a atividade

Depois que o conteúdo for definido, adicione mais locais, se necessário, e continue com o fluxo de trabalho da atividade.

1. (Opcional, para atividades de **[!UICONTROL Teste A/B]**, **[!UICONTROL Automated Personalization]** e **[!UICONTROL Direcionamento de experiência]**) Para fornecer conteúdo em locais adicionais, clique em **[!UICONTROL Adicionar localização]** e configure a localização e o conteúdo.

1. Clique em **[!UICONTROL Avançar]** e conclua as etapas restantes para o tipo de atividade:

   * [Criar um teste A/B](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
   * [Criar uma atividade de direcionamento de experiência](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity)
   * [Criar uma atividade do Recomendações](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity)

## Vídeo de treinamento: criador baseado em formulário ![Selo do tutorial](/help/main/assets/tutorial.png)

Este vídeo demonstra os seguintes tópicos:

* Crie uma atividade com o **[!UICONTROL Experience Composer baseado em formulário]**.
* Entenda quando usar o **[!UICONTROL Experience Composer baseado em formulário]** em vez do **[!UICONTROL Visual Experience Composer]**.
* Use refinamentos para direcionar um local.

>[!VIDEO](https://video.tv.adobe.com/v/3507884?captions=por_br)

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-form-experience-composer.md}}
