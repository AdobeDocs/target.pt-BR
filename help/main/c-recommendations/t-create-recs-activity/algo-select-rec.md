---
keywords: recomendações;atividade de recomendações;critérios;algoritmo;recommendations;recommendations activity;criteria;algorithm
description: Saiba como selecionar os critérios (regras que determinam quais produtos ou conteúdo recomendar) para usar na atividade do Adobe [!DNL Target] Recommendations.
title: Como usar os critérios do Select para uma atividade do Recommendations?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=pt-BR#premium newtab=true" tooltip="Consulte o que está incluído no Target Premium."
feature: Recommendations
role: User
level: Intermediate
exl-id: 119227ec-88c3-4de9-b2cf-f7d5fa2e98f6
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '421'
ht-degree: 62%
---
# Selecione o critério

Select os [critérios](/help/main/c-recommendations/c-algorithms/algorithms.md) para usar na atividade [!DNL Adobe Target Recommendations]. Critérios são regras que determinam quais produtos recomendar com base em um conjunto predeterminado de comportamentos do visitante.

Você pode testar vários tipos de recomendação ao incluir mais um critério.

Se você selecionar vários critérios, o tráfego será dividido igualmente entre eles. Por exemplo, se você tiver selecionado dois critérios, e sua atividade for projetada para exibir conteúdo padrão para 20% dos participantes da atividade, então 40% dos participantes da atividade verão as recomendações controladas por cada critério. Não há opções para alterar as porcentagens de cada critério.

* Para pesquisar um critério existente (por exemplo, se forem exibidos muitos cartões de critério), digite no campo de pesquisa até que os critérios desejados sejam exibidos, selecione o critério e clique em **[!UICONTROL Concluído]**.

  Alguns critérios são fornecidos com o [!DNL Recommendations]. Você e sua equipe também podem criar seus próprios critérios personalizados.

* Para criar um novo critério, clique em **[!UICONTROL Criar critério]** > **[!UICONTROL Criar critério]** e preencha as informações para o novo critério. Para obter informações sobre como criar novos critérios, consulte [Criar um novo critério](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md#create-criteria).

**Para selecionar o critério:**

1. Ao [criar uma nova recomendação](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity), na caixa de diálogo **[!UICONTROL Critérios do Select]**, localize e selecione um ou mais critérios.

   Você pode usar o filtro **[!UICONTROL Tipo de Setor]**, o filtro **[!UICONTROL Tipo de Página]** e a caixa de seleção **[!UICONTROL Compatível]** para filtrar a lista de critérios. Essas opções ajudam a localizar os critérios desejados.

   * **Tipo de setor:** o tipo de setor é usado para ajudar a classificar os critérios de [!DNL Recommendations]. Para alterar o ramo do setor padrão, clique em **[!UICONTROL Recomendações]** > **[!UICONTROL Configurações]** e selecione a configuração de **[!UICONTROL Ramo do setor]** padrão desejada.
   * **Tipo de página:** o tipo de página ajuda a categorizar suas recomendações. Também há critérios integrados que podem ser escolhidos para cada tipo de página.
   * **Compatível:** mostra apenas os critérios pelos quais a página selecionada passa os dados solicitados. Nem todos os critérios serão executados corretamente em cada página. A página e a mbox precisam passar pela `entity.id` ou `entity.categoryId` para as recomendações do item atual/categoria atual para serem compatíveis. Em geral, é melhor mostrar apenas critérios compatíveis. No entanto, se você desejar que critérios incompatíveis estejam disponíveis para a atividade, desmarque a caixa de seleção **[!UICONTROL Compatível]**. Esta opção pode ser desabilitada ou habilitada nas configurações: **[!UICONTROL Recomendações]** > **[!UICONTROL Configurações]**.

1. Clique em **[!UICONTROL Avançar]** para exibir a caixa de diálogo [Select Design](/help/main/c-recommendations/c-design-overview/design-overview.md).

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-t-create-recs-activity-algo-select-rec.md}}
