---
keywords: perfil do visitante, perfil do visitante do target
description: Saiba como criar públicos-alvo no [!DNL Adobe Target] para direcionar visitantes que atendem a parâmetros de perfil específicos, como visitantes novos ou recorrentes, afinidade de categorias e muito mais.
title: Perfil do visitante
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: aca45b80-660d-4b8e-a0d7-84627b8fd77b
TQID: https://experienceleague.adobe.com/lGNJLzHHa7aBUY3ZzJUU-9I8aPNsZgye1zmnN2mGHc4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '285'
ht-degree: 16%
---
# Perfil do visitante {#visitor-profile}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como criar públicos-alvo que direcionem visitantes que atendam a parâmetros de perfil específicos.

>[!ENDSHADEBOX]

A categoria [!UICONTROL Perfil do Visitante] do construtor de público-alvo em [!DNL Adobe Target] é direcionada a visitantes que atendem a parâmetros de perfil específicos, como visitantes novos ou recorrentes, afinidade de categorias e muito mais. Os parâmetros de perfil do visitante são passados por meio da mbox (perfil).

1. Na interface [!DNL Target], clique em **[!UICONTROL Públicos-alvo]** > **[!UICONTROL Criar público]**.

1. Nomeie o público-alvo e adicione uma descrição opcional.

1. Arraste e solte **[!UICONTROL Perfil do visitante]** no painel do construtor de público-alvo.

   ![Categoria de Perfil do Visitante no construtor de público-alvo](assets/target_visitor_profile.png)

1. Clique em **[!UICONTROL Select]** e selecione uma das seguintes opções. Os visitantes novos ou recorrentes podem ser direcionados ou todos os usuários podem ser incluídos.

   * **[!UICONTROL Novo visitante]**
   * **[!UICONTROL Visitante Recorrente]**
   * **[!UICONTROL Em Outros Testes]**
   * **[!UICONTROL Não Em Outros Testes]**
   * **[!UICONTROL Primeira Página da Sessão]**
   * **[!UICONTROL Não é a Primeira Página da Sessão]**
   * **[!UICONTROL Afinidade de categorias]**

   Um perfil de visitante é criado na memória de borda local para cada chamada de mbox com um novo `mboxPC`. Após 30 minutos de inatividade, o perfil é salvo no banco de dados [!DNL Target] e pode ser acessado de outras bordas.

   Quando um visitante do site faz logon no meio de uma sessão e obtém um `3rdpartyId`, todos os atributos de perfil previamente carregados e vinculados ao `3rdPartyId` ficam imediatamente disponíveis.

   Parâmetros de perfil personalizados e `user.` parâmetros também podem ser direcionados. Escolha o parâmetro a ser usado para direcionar a atividade. Se o parâmetro desejado não for exibido, o parâmetro não foi acionado por uma mbox.

   ![Categoria de Perfil do Visitante no construtor de público-alvo](assets/target_visitor_profile_2.png)

1. (Opcional) Configure regras adicionais para o público-alvo.
1. Clique em **[!UICONTROL Concluído]**.

## Vídeo de treinamento {#training-video}

+++ Criação de públicos-alvo

Este vídeo inclui informações sobre o uso de categorias de público-alvo:

* Criar públicos-alvo
* Definir categorias de públicos-alvo

>[!VIDEO](https://video.tv.adobe.com/v/3507774?captions=por_br)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-visitor-profile.md}}
