---
keywords: público-alvo, regras de público-alvo, criar público-alvo, criação de público-alvo, direcionamento de público-alvo, geração de relatório de público-alvo, relatar público-alvo, segmento, parâmetros de perfil personalizado, definição de público-alvo, lista de público-alvo
description: Saiba como usar públicos no [!DNL Adobe Target].
title: Como usar a lista de públicos-alvo?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 7af7f101-f550-4fdc-bcd9-90e4107b0415
TQID: https://experienceleague.adobe.com/nILXQc8jdwte7CL1S0v7NDmyeh72N8yeI-gwBP2wz8g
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1022'
ht-degree: 10%
---
# Introdução à lista de Públicos {#get-started-audiences-list}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como os públicos-alvo funcionam no [!DNL Adobe Target], como usar a lista **[!UICONTROL Públicos-alvo]** e como exibir as definições e o uso dos públicos-alvo.

>[!ENDSHADEBOX]

Os públicos-alvo em [!DNL Adobe Target] determinam quem vê o conteúdo e as experiências em uma atividade direcionada. Os público-alvo são usados sempre que o direcionamento estiver disponível. Ao direcionar uma atividade, as seguintes opções estão disponíveis:

* Select um público-alvo reutilizável da lista **[!UICONTROL Públicos-alvo]**.
* [Crie um público-alvo específico para a atividade](/help/main/c-target/creating-activity-only-audience.md) e direcione-o.
* [Combine vários públicos-alvo](/help/main/c-target/combining-multiple-audiences.md#combine-audiences) para criar um público-alvo ad hoc.

Os dados de público-alvo coletados por [!DNL Adobe Analytics] também podem ser usados para direcionamento e personalização em tempo real no [!DNL Target] e em outros aplicativos do [!DNL Adobe Experience Cloud]. Para obter mais informações, consulte [Experience Cloud Audiences](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=pt-BR).

Há dois tipos de público-alvo em [!DNL Target]:

* **Direcionamento de públicos-alvo**: forneça conteúdo diferente para diferentes tipos de visitantes.
* **Relatórios de públicos-alvo**: determine como diferentes tipos de visitantes respondem ao mesmo conteúdo, para que os resultados dos testes possam ser analisados.

Em [!DNL Target], os públicos-alvo de relatórios podem ser configurados somente se [!DNL Target] for a fonte de relatórios. Se o [Adobe Analytics for a fonte de relatórios](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T), os públicos-alvo de relatórios deverão ser configurados em [!DNL Analytics].

Parâmetros de perfil personalizados e `user.` parâmetros também podem ser direcionados. Ao criar um público-alvo, arraste os atributos a serem usados para direcionar a atividade na janela do construtor de público-alvo. Se o atributo desejado não for exibido, o atributo não foi acionado por uma mbox. Outros parâmetros de mbox personalizados estão disponíveis na lista suspensa **[!UICONTROL Parâmetros personalizados]**.

## Usar a lista de Públicos {#use-list}

Para acessar a lista **[!UICONTROL Públicos-alvo]**, clique em **[!UICONTROL Públicos-alvo]** na barra de menu superior.

![[!UICONTROL Lista de &#x200B;] públicos-alvo](assets/audiences_list.png)

A lista **[!UICONTROL Públicos-alvo]** contém os públicos-alvo que podem ser usados em atividades. Use-o para criar, editar, duplicar, copiar ou combinar públicos. Qualquer público pode ser editado, incluindo públicos criados com a API [!DNL Adobe Target] ou o [[!DNL Adobe Target] servidor MCP](/help/main/c-integrating-target-with-mac/mcp/target-mcp.md). A lista também mostra a fonte onde o público-alvo foi criado:

* [!DNL Adobe Target]
* API [!DNL Adobe Target]
* [!DNL Adobe Target] servidor MCP
* [!DNL Adobe Target Classic]
* [!DNL Experience Cloud]
* [!DNL Adobe Experience Platform]

  >[!NOTE]
  >
  >A origem [!DNL Adobe Experience Platform] está disponível para todos os clientes [!DNL Target] que usam o [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=pt-BR){target=_blank}. Os públicos-alvo disponíveis em [!DNL Adobe Experience Platform] podem ser usados como estão ou [combinados com públicos-alvo existentes](/help/main/c-target/combining-multiple-audiences.md).
  >
  >Os usuários devem ter o status **[!UICONTROL Aprovador]** ou superior em [!DNL Target] para configurar cartões [!DNL Target] **[!UICONTROL Destinos]** no AEP/RTCDP ([!DNL Real-time Customer Data Platform]).
  >
  >Para obter mais informações, consulte [Usar públicos do Adobe Experience Platform](#aep).

Públicos predefinidos, como **[!UICONTROL Novos visitantes]** e **[!UICONTROL Visitantes recorrentes]**, não podem ser renomeados.

Ao trabalhar com públicos originalmente criados em [!DNL Experience Cloud] ou [!DNL Adobe Experience Platform], [!DNL Target] exibe um alerta se uma atividade faz referência a um público que já foi excluído em [!DNL Experience Cloud] ou [!DNL Adobe Experience Platform]:

* Um ícone de aviso é exibido na lista **[!UICONTROL Público-alvo]** e no seletor de público-alvo. Uma dica de ferramenta na interface do usuário [!DNL Target] também indica que o público-alvo foi excluído em [!DNL Experience Cloud] ou [!DNL Adobe Experience Platform].
* Uma mensagem de aviso é exibida ao tentar combinar vários públicos-alvo com um público-alvo excluído ou ao salvar uma atividade que faz referência a um público excluído.

## Localizar públicos-alvo na lista {#find}

Use as seguintes opções para localizar um público-alvo na lista **[!UICONTROL Públicos-alvo]**:

* **Filtro:** Use o botão **[!UICONTROL Filtros]** para filtrar a lista por origem: [!DNL Adobe Target], [!DNL Adobe Target Classic], [!DNL Experience Cloud] e [!DNL Adobe Experience Platform].

  Opção ![Filtros na lista [!UICONTROL Públicos-alvo]](assets/filters.png)

* **Pesquisar:** use a caixa **[!UICONTROL Pesquisar públicos-alvo]** para pesquisar a lista. Procure qualquer parte de um nome de público-alvo ou coloque uma string específica entre aspas.
* **Classificar:** clique no cabeçalho da coluna para classificar a lista por nome de público-alvo ou pela data da última modificação e selecione ordem crescente ou decrescente.

## Usar Colaborador na lista de Públicos-alvo {#coworker}

Se sua organização tiver acesso a [!DNL Coworker], a lista **[!UICONTROL Públicos-alvo]** fornecerá um menu **[!UICONTROL Pergunte ao Colaborador]** ao lado de cada público-alvo criado em [!DNL Target]. O menu não está disponível para públicos importados, públicos somente atividade ou o seletor de público de uma atividade.

![Menu de colaborador para a lista de Públicos-alvo](assets/audience_coworker.png){zoomable="yes"}

Escolha um dos itens a seguir para abrir [!DNL Coworker] com uma pergunta sobre esse público:

* **[!UICONTROL Explicar as regras deste público-alvo]**: peça a [!DNL Coworker] para explicar as regras do público-alvo em linguagem simples.
* **[!UICONTROL Criar uma cópia aprimorada]**: faça [!DNL Coworker] criar um novo público-alvo com base no público selecionado, com melhorias sugeridas. Esse item só estará disponível se os públicos-alvo puderem ser editados e duplicados.
* **[!UICONTROL Localizar públicos-alvo duplicados ou sobrepostos]**: peça a [!DNL Coworker] para comparar as regras do público-alvo com os outros públicos-alvo na biblioteca e recomendar mesclá-los, mantê-los ou excluí-los.
* **[!UICONTROL Verificar onde este público-alvo é usado]**: faça com que o [!DNL Coworker] liste as atividades que usam o público-alvo e sinalize as atividades ativas que uma alteração no público-alvo afetará.
* **[!UICONTROL Pergunte ao Colaborador sobre este público-alvo]**: abra [!DNL Coworker] com o público-alvo como contexto e faça sua própria pergunta.

Para obter mais informações, consulte [Habilidades de colega de trabalho para o Adobe Target](/help/main/c-intro/coworker-skills.md).

## Exibir definições de público-alvo {#section_11B9C4A777E14D36BA1E925021945780}

Os detalhes da definição de público-alvo podem ser exibidos em um cartão pop-up em vários locais na interface do usuário do [!DNL Target] sem precisar abrir o público-alvo. Essa funcionalidade aplica-se aos públicos-alvo criados em [!DNL Target Standard/Premium] e aos públicos-alvo importados de [!DNL Target Classic] ou criados com a API.

Por exemplo, o cartão de definição de público-alvo a seguir é acessado clicando no ícone **[!UICONTROL Exibir detalhes]** para o público-alvo desejado:

![Atividades > Definição de público-alvo](assets/audience_definition_list.png)

O seguinte cartão de definição de público-alvo é acessado clicando no ícone **[!UICONTROL Exibir detalhes]** na página **[!UICONTROL Visão geral]** de uma atividade:

![Atividades > Definição de público-alvo](assets/view-details-activity-overview.png)

O cartão de definição de público-alvo mostra o tipo, a fonte e os atributos do público-alvo. Clique em **[!UICONTROL Exibir detalhes completos]** para ver outras atividades que fazem referência a esse público-alvo, se aplicável. Na página **[!UICONTROL Visão geral]** de uma atividade, clique em **[!UICONTROL Uso de público-alvo]**.

As informações de uso do público ajudam a evitar impacto acidental em outras atividades ao editar públicos. As informações incluem **[!UICONTROL Atividades online]**, **[!UICONTROL Atividades inativas]**, **[!UICONTROL Atividades arquivadas]** e **[!UICONTROL Atividades de sincronização]**. Este recurso está disponível para todos os públicos-alvo (Biblioteca de públicos-alvo e [somente atividade](/help/main/c-target/creating-activity-only-audience.md#activity-only-audience)).

Se um público-alvo for [combinado com outro público-alvo](/help/main/c-target/combining-multiple-audiences.md) e o público-alvo combinado for usado para criar uma atividade, as informações de uso para ambos os públicos-alvo listarão essa atividade recém-criada.

<!--
The following audience definition card is for an audience imported from the Adobe Experience Cloud. In this instance, the audience was imported from Adobe Audience Manager (AAM).

![Usage tab on Audience Definition card](assets/audience_definition_mc.png)

The following details are available for these imported audience types:

| Audience Type | Details |
|--- |--- |
|Mobile audience|Marketing Name, Vendor, and Model.<br>The `matches | does not match` operator displays instead of `equals | does not equal`<br>![Imported Mobile Audience](/help/main/c-target/c-audiences/assets/imported_mobile_audience.png).|
|Visitor-behavior audience|**user.categoryAffinity:** `categoryAffinity` with `FAVORITE` parameter.<br>![Imported Category Affinity](/help/main/c-target/c-audiences/assets/imported_category_affinity.png)<br>**Monitoring:** Monitoring service equals true.<br>**No Monitoring Service:** Monitoring service equals false.<br>![Imported Monitoring](/help/main/c-target/c-audiences/assets/imported_monitoring.png)|
|Audiences using the NOT operator|**Single Rule:** Target displays the audience in the format `[All Visitor AND [NOT [rule]`. Single NOT rule displays with AND with `AllVisitor` audience.<br>![Imported Not Audience](/help/main/c-target/c-audiences/assets/imported_not_audience.png)|

Keep the following points in mind as you work with imported audiences:

* Expression target audiences are no longer supported in Target Standard/Premium. 
* Target Standard/Premium does not support some deprecated audiences or has improved operators for ease of use. Because of this, the definition of an imported audience, although working as per definition, does not mean that same is now available for creation in the Standard/Premium interface. For example, Social Audiences are visible with their rules but Target Standard/Premium does not allow social audiences to be created.
-->

## Usar públicos-alvos da [!DNL Adobe Experience Platform] {#aep}

Os públicos-alvo criados no [!DNL Adobe Experience Platform] fornecem dados mais avançados do cliente, o que resulta em personalizações mais impactantes. Para obter mais informações, consulte [Usar públicos-alvo de [!DNL Adobe Experience Platform]](/help/main/c-integrating-target-with-mac/integrating-with-rtcdp.md#aep).

## Vídeo de treinamento {#training-video}

+++ Uso de públicos-alvo

Este vídeo inclui informações sobre o uso de públicos-alvo:

* Explique o termo &quot;público-alvo&quot;
* Explicar as duas maneiras como o público-alvo é usado para otimização
* Encontre públicos-alvo na lista de públicos-alvo
* Segmente uma atividade para um público-alvo
* Use públicos-alvo para relatórios passivos em uma atividade

>[!VIDEO](https://video.tv.adobe.com/v/30984?captions=por_br)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-audiences.md}}
