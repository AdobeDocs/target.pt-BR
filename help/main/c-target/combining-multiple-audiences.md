---
keywords: público-alvo, regras de público-alvo, combinar públicos-alvo, exclusão, adicionar exclusão, excluir, combinação de públicos-alvo, público-alvo adhoc, público-alvo ad hoc
description: Saiba como combinar vários públicos-alvo (incluindo públicos-alvo da Adobe Experience Cloud e [!DNL Target]) rapidamente para criar públicos-alvo ad hoc.
title: Posso combinar vários públicos para criar um novo público-alvo?
feature: Audiences
role: User
level: Intermediate
exl-id: 1d9bff9c-f63b-4e15-9809-71b046158b71
TQID: https://experienceleague.adobe.com/Y46Mlx-YgD1-N5U9tC4stYJeS0SfOpTJ87TAhTrSPQc
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '927'
ht-degree: 11%
---
# Combinar vários públicos-alvos {#combine-audiences}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como combinar vários públicos-alvo instantaneamente para criar um público-alvo ad hoc e onde iniciar a combinação em uma atividade.

>[!ENDSHADEBOX]

Combine vários públicos-alvo (incluindo [!DNL Adobe Experience Cloud], [!DNL Adobe Experience Platform] e [!DNL Target] públicos-alvo) rapidamente para criar públicos-alvo ad hoc. Regras de exclusão também podem ser criadas e os públicos-alvo podem ser excluídos de uma regra.

>[!NOTE]
>
>A origem [!DNL Adobe Experience Platform] está disponível para todos os clientes [!DNL Target] que usam o [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=pt-BR){target=_blank}. Os públicos-alvo disponíveis em [!DNL Adobe Experience Platform] podem ser usados como estão ou combinados com públicos-alvo existentes, conforme explicado nesta página.
>
>Para obter mais informações, consulte [Usar públicos do Adobe Experience Platform](/help/main/c-target/c-audiences/audiences.md#aep).

Por exemplo, um público-alvo de &quot;Novos visitantes&quot; e um público-alvo de &quot;Usuários do Chrome&quot; podem ser combinados para uma atividade específica para direcionar novos visitantes usando navegadores Chrome. Em vez de criar um terceiro público-alvo e armazená-lo na biblioteca de **[!UICONTROL Públicos-alvo]**, os dois públicos-alvo podem ser combinados durante a criação da atividade ou ao editar uma atividade existente.

Como outro exemplo, todos os clientes de fidelidade podem ser direcionados incluindo um público-alvo [!DNL Audience Manager] específico para o status de fidelidade e combinando-o com um público-alvo [!DNL Target] composto por pessoas que se inscreveram no programa de fidelidade durante a sessão atual. Combinar esses dois públicos é mais fácil do que criar um terceiro público-alvo permanente.

Até 20 públicos-alvo podem ser combinados com operadores AND e OR. Públicos combinados podem ser criados e usados em vários locais na interface do usuário do [!DNL Target].

## Combinar públicos-alvo {#combine}

Combine públicos na página **[!UICONTROL Adicionar público-alvo]** para criar um público-alvo ad hoc que não esteja armazenado na biblioteca **[!UICONTROL Públicos-alvo]**. Para os locais dos quais esta página abre, consulte [Abrir a página Adicionar Público](#open-add-audience).

1. Na página **[!UICONTROL Adicionar público-alvo]**, clique em **[!UICONTROL Combinar vários públicos-alvo]** no canto superior direito.

   ![Resultado da etapa](assets/combine_multiple_audiences2.png)

1. Arraste e solte os **[!UICONTROL Públicos-alvo]** que você deseja combinar.

   ![Resultado da etapa](assets/combine_multiple_audiences1.png)

1. Forneça um nome descritivo para o público combinado e clique em **[!UICONTROL Concluído]**.

### Adicionar um público-alvo a uma seção {#add-to-section}

Use a funcionalidade arrastar e soltar para adicionar públicos-alvo em uma seção existente como um elemento de nível 2.

Por exemplo, para incluir usuários do Safari no público-alvo combinado do exemplo anterior, procure e arraste o público-alvo &quot;Navegador Safari&quot; para a caixa &quot;Navegador Firefox&quot; à direita, como no exemplo a seguir:

![combinar_vários_públicos3 imagem](assets/combine_multiple_audiences3.png)

O operador entre os dois públicos-alvo do tipo de navegador é &quot;E&quot;. Selecione a lista suspensa **[!UICONTROL And]** e altere-a para &quot;OR&quot; para criar um novo público-alvo combinado para os novos visitantes que usam o Firefox ou o Safari. Tenha cuidado para evitar criar regras que excluem todos membros em potencial do público-alvo. Por exemplo, não é possível alguém visitar sua página usando o Firefox e o Safari simultaneamente.

>[!NOTE]
>
>O operador (E ou) deve permanecer o mesmo, pois os públicos-alvo são combinados. Os operadores não podem ser misturados.

### Adicionar uma exclusão a uma regra {#add-exclusion}

Para adicionar uma exclusão a uma regra, clique em **[!UICONTROL Excluir]**.

![combinar_vários_públicos3uma imagem](assets/combine_multiple_audiences3a.png)

Arraste e solte um público. Por exemplo, para excluir visitantes dos Estados Unidos de novos visitantes, arraste o público-alvo Mercado: Estados Unidos para a caixa.

Esse público-alvo combinado inclui todos os novos visitantes do site (excluindo os de São Francisco) usando o Safari ou o Firefox.

### Excluir um público-alvo de uma regra {#exclude-audience}

Para excluir um público de uma regra, clique em **[!UICONTROL Exclusão]** > **[!UICONTROL Excluir este público-alvo]**.

Por exemplo, um público-alvo combinado pode incluir todos os novos visitantes do site, excluindo os que usam o Firefox. Excluir visitantes usando o Firefox é mais fácil e rápido do que criar um público-alvo combinado que inclua explicitamente vários navegadores (Safari, Chrome e Internet Explorer), mas não inclua o Firefox.

## Abra a página [!UICONTROL Adicionar público-alvo] {#open-add-audience}

A página **[!UICONTROL Adicionar público-alvo]** é aberta a partir de vários locais em uma atividade. Depois que ele for aberto, continue com [Combinar públicos-alvo](#combine).

### Ao criar uma atividade do {#open-creating}

Um público-alvo ad hoc combinado pode ser criado na página **[!UICONTROL Direcionamento]** da atividade durante o fluxo de trabalho guiado de três etapas.

1. Ao criar uma [atividade](/help/main/c-activities/activities.md), na página **[!UICONTROL Direcionamento]**, clique nos sinal de três pontos verticais e clique em **[!UICONTROL Substituir público]**.

   ![Resultado da etapa](assets/edit_audience.png)

### Para uso no direcionamento por métrica {#open-metric}

Um público-alvo combinado ad hoc pode ser criado na página **[!UICONTROL Metas e configurações]** da atividade para ser usado no direcionamento por métrica. As etapas a seguir criam direcionamento com base na conversão usando um público-alvo combinado.

1. Ao editar ou criar uma [atividade](/help/main/c-activities/activities.md), na página **[!UICONTROL Metas e Configurações]**, selecione **[!UICONTROL Conversão]** para a métrica de sucesso e, em seguida, selecione **[!UICONTROL Uma Mbox visualizada]** como ação.

1. Selecione a mbox desejada no campo **[!UICONTROL Pesquisar mbox]**.

   ![combinar_vários_públicos4 imagem](assets/combine_multiple_audiences4.png)

1. Clique no ícone de engrenagem e, em seguida, clique em **[!UICONTROL Adicionar segmentação de público-alvo]**.

1. Clique no link **[!UICONTROL Adicionar público-alvo/condição de segmentação]** para exibir a caixa de diálogo **[!UICONTROL Adicionar público-alvo]**.

   ![combinar_vários_públicos5 imagem](assets/combine_multiple_audiences5.png)

### Para uso em relatórios {#open-reporting}

Um público-alvo combinado ad hoc pode ser criado na página **[!UICONTROL Metas e configurações]** da atividade para ser usado em relatórios.

1. Ao editar ou criar uma [atividade](/help/main/c-activities/activities.md), na página **[!UICONTROL Metas e Configurações]**, clique no ícone **[!UICONTROL Adicionar Público]** para exibir a página **[!UICONTROL Adicionar Público]**.

   ![combinar_vários_públicos6 imagem](assets/combine_multiple_audiences6.png)

### Ao editar uma atividade {#open-editing}

Um público-alvo combinado ad hoc pode ser criado durante a edição de uma atividade existente.

1. Abra a atividade para edição de uma das seguintes maneiras:

   * Na página **[!UICONTROL Atividades]**, passe o mouse sobre a atividade desejada, depois clique no ícone **[!UICONTROL Editar.]**
   * Clique na atividade desejada para abri-la, depois clique em **[!UICONTROL Editar atividade]**.

1. Clique em **[!UICONTROL Configurar]** > **[!UICONTROL Públicos-alvo]** > **[!UICONTROL Vários Públicos-Alvo]**.

   ![Configurar > Públicos > Vários públicos-alvos](assets/combine_multiple_audiences7.png)

1. Clique no ícone de mais opções (três elipses verticais) ao lado do público-alvo atual da atividade, depois clique em **[!UICONTROL Alterar público-alvo]**.

   ![Alterar público-alvo](assets/combine_multiple_audiences8.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-combining-multiple-audiences.md}}
