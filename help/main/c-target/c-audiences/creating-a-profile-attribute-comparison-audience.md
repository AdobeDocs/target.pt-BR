---
keywords: público-alvo, propensão, atributo de perfil, comparar, comparação, criar público-alvo, criação de público-alvo
description: Saiba como definir um público-alvo para comparar dois atributos de perfil.
title: Posso comparar dois atributos de perfil para uso em públicos-alvo?
feature: Audiences
role: User
level: Intermediate
exl-id: 033e90f1-5a05-4fce-a520-68826860a908
TQID: https://experienceleague.adobe.com/ri17ME4xHa-HoBjcwOg4fnG7QwIoy2r9Pa3-tB-ECJ8
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '447'
ht-degree: 25%
---
# Criar um público-alvo de comparação do atributo de perfil {#profile-attribute-comparison-audience}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como definir um público-alvo que compara dinamicamente os valores de dois atributos de perfil.

>[!ENDSHADEBOX]

Defina uma audiência em [!DNL Adobe Target] para comparar dois atributos de perfil, para a [Biblioteca de audiências](/help/main/c-target/c-audiences/audiences.md) ou como uma [audiência somente de atividade](/help/main/c-target/creating-activity-only-audience.md). Operadores como maior que, menor que ou igual a comparam dinamicamente os valores de dois atributos de perfil diferentes.

>[!NOTE]
>
>Esta funcionalidade está disponível somente para a categoria [**[!UICONTROL Perfil do Visitante]**](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md#visitor-profile).

## Quando usar uma comparação de atributo de perfil {#when-to-use}

Se uma das regras de um público-alvo usar a categoria **[!UICONTROL Perfil do visitante]**, a regra poderá ser baseada em um valor específico de um atributo de perfil de visitante ou poderá comparar o valor desse atributo com outro atributo de perfil de visitante.

Por exemplo, uma empresa de móveis carregou duas pontuações de propensão do cliente em [!DNL Target]:

* Probabilidade de comprar móveis para a sala de jantar nos próximos 90 dias
* Probabilidade de comprar móveis para a sala de estar nos próximos 90 dias

Um público pode ser definido como a propensão para comprar móveis para a sala de jantar sendo maior do que a propensão para comprar móveis para a sala de estar. [!DNL Target] compara dinamicamente as pontuações de propensão da sala de jantar e da sala de estar de um visitante específico para determinar se esse visitante se qualifica para esse público-alvo.

Para obter mais informações, consulte [Métodos para obter dados no Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=pt-BR){target=_blank}.

## Criar um público-alvo de comparação do atributo de perfil {#create}

Crie o público-alvo para comparar dois atributos do perfil do visitante dinamicamente, para que os visitantes se qualifiquem com base em como seus próprios valores se relacionam entre si.

1. Clique em **[!UICONTROL Públicos-alvo]** > **[!UICONTROL Criar público-alvo]**.
1. Nomeie o público-alvo e adicione uma descrição opcional.
1. Arraste e solte **[!UICONTROL Perfil do visitante]** no painel do construtor de público-alvo.
1. Na lista suspensa **[!UICONTROL Perfil do visitante]**, escolha um atributo.

   ![Pontuação de propensão 1](assets/propensity_score_1.png)

1. Escolha o avaliador.

   ![Pontuação de propensão 2](assets/propensity_score_2.png)

1. Na lista suspensa **[!UICONTROL Escolher o tipo de comparação]**, escolha **[!UICONTROL Atributo]**.

   O tipo de comparação de &quot;valor estático&quot; compara o atributo de perfil do visitante a valores específicos.

   ![Pontuação de propensão 3](assets/propensity_score_3.png)

   >[!NOTE]
   >
   >As categorias de perfil do visitante padrão, por exemplo, Novo visitante ou Visitante recorrente, são compatíveis apenas com a opção de valor estático. As opções de comparação dinâmica não estão disponíveis para as categorias padrão. Outros exemplos em que as opções de comparação dinâmica não estão disponíveis incluem &quot;Primeira página da sessão&quot;, &quot;Não em outros testes&quot;, &quot;Não é primeira página da sessão&quot; e &quot;Afinidade de categorias&quot;.

1. Escolha o atributo adicional a ser comparado ao atributo inicial.

   ![imagem de pontuação de propensão_4](assets/propensity_score_4.png)

1. Clique em **[!UICONTROL Concluído]**.

## Vídeo de treinamento {#training-video}

+++ Comparação de atributos de perfil

Assista ao vídeo a seguir para obter mais informações e um cenário no qual esse recurso possa ser usado:

>[!VIDEO](https://video.tv.adobe.com/v/30849?captions=por_br)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-creating-a-profile-attribute-comparison-audience.md}}
