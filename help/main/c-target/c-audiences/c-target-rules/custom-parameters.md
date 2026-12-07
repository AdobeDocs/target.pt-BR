---
keywords: parâmetros personalizados, parâmetros personalizados do target, targetpageparams, parâmetros mbox de direcionamento
description: Saiba como transmitir parâmetros personalizados para [!DNL Adobe Target] para uso em públicos-alvo.
title: Posso definir visitantes como alvo com base em parâmetros personalizados?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f0669888-6b9e-4738-9ed4-0418ea56fffa
TQID: https://experienceleague.adobe.com/IiMsTLXIYWfd8vXInIfyQtFZ4RDNTe28bPfvqFgi77U
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '572'
ht-degree: 11%
---
# Parâmetros personalizados {#custom-parameters}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar um público-alvo com base em parâmetros personalizados passados para [!DNL Adobe Target] e o que considerar ao direcioná-lo.

>[!ENDSHADEBOX]

Parâmetros personalizados são parâmetros mbox em [!DNL Adobe Target]. Todos os parâmetros de mbox passados para mboxes, ou passados com a função `targetPageParams`, aparecem na categoria **[!UICONTROL Personalizado]** para uso em públicos-alvo. Para obter mais informações, consulte [Passar parâmetros para uma mbox global](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=pt-BR){target=_blank}.

Ao criar uma audiência personalizada com base em um parâmetro de mbox, `mboxParameter` não solicita mais `mboxName`. O nome da mbox agora é opcional. Essa alteração possibilita usar parâmetros de várias mboxes ou referenciar um parâmetro que ainda não foi gravado na borda.

## Criar um público-alvo com base em um parâmetro personalizado {#create}

Crie o público-alvo para direcionar os visitantes com base no valor de um parâmetro de mbox, independentemente da mbox que passa.

1. Na interface [!DNL Target], clique em **[!UICONTROL Públicos-alvo]** > **[!UICONTROL Criar público]**.

1. Nomeie o público-alvo e adicione uma descrição opcional.

1. Arraste e solte **[!UICONTROL Personalizado]** no painel do construtor de público-alvo e selecione o parâmetro desejado de uma das seguintes maneiras:

   * Select um nome de parâmetro da lista, comece digitando os primeiros caracteres do nome do parâmetro ou digite o nome completo do parâmetro.
   * Se o nome da mbox for conhecido, mas não o nome do parâmetro, use a lista suspensa **[!UICONTROL Filtrar por]** para filtrar por uma mbox conhecida que esteja transmitindo o parâmetro desejado.

   Com qualquer método de seleção, não há link entre a mbox e o parâmetro. O público-alvo funciona com base no parâmetro em todas as mboxes que passam esse parâmetro. Se um público existente for editado, os critérios de filtragem serão exibidos com o nome da mbox fornecido durante a criação.

   >[!NOTE]
   >
   >A mbox selecionada na lista suspensa **[!UICONTROL Filtrar por]** não é salva ao criar a atividade. Essa opção filtra apenas os parâmetros com base na mbox selecionada.

1. Escolha um avaliador:

   * Para comparar valores: Contém (não diferencia maiúsculas de minúsculas), Não contém (não diferencia maiúsculas de minúsculas), É igual, Não é igual, É maior que, É maior que ou igual a, É menor que, É menor que ou igual a, Começa com, Termina com.
   * Para verificar se um parâmetro ou seu valor existe: o parâmetro está presente, o parâmetro não está presente, o valor do parâmetro está presente, o valor do parâmetro não está presente, o parâmetro ou o valor não está presente.

   ![Público-alvo personalizado do parâmetro](assets/custom.png)

1. Insira cada valor em uma nova linha.

1. (Opcional) Configure regras adicionais para o público-alvo.

1. Clique em **[!UICONTROL Concluído]**.

## Cartão de definição de público-alvo {#definition-card}

O cartão pop-up [detalhes da definição](/help/main/c-target/c-audiences/audiences.md#section_11B9C4A777E14D36BA1E925021945780) do público-alvo mostra o nome do parâmetro na seção **[!UICONTROL Regras]**. Não há referência à mbox usada para filtragem.

>[!NOTE]
>
>Para públicos-alvo personalizados criados antes do lançamento do [!DNL Target] 18.5.1 (22 de maio de 2018), os nomes de mbox não são exibidos no cartão pop-up de definição do público-alvo. Salve o público-alvo personalizado novamente para mostrar o nome da mbox no cartão.

## Considerações {#considerations}

* Os públicos-alvo e as atividades são avaliados para uma mbox específica. Por exemplo, se a mbox global transmitir determinado parâmetro, mas a mbox regional não, a atividade ou o público-alvo que direciona esse parâmetro não será qualificado para a mbox regional.
* O direcionamento não é avaliado em parâmetros da mbox interna, como mboxPC, mboxSession, mbox3rdPartyId, mboxMCSDID, mboxMCAVID, mboxMCGVID, mboxCount, mboxId e mboxVersion.

## Vídeo de treinamento {#training-video}

+++ Criação de públicos-alvo

Este vídeo inclui informações sobre o uso de categorias de público-alvo:

* Criar públicos-alvo
* Definir categorias de públicos-alvo

>[!VIDEO](https://video.tv.adobe.com/v/3507774?captions=por_br)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-custom-parameters.md}}
