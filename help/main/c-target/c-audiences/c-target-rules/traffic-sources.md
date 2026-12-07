---
keywords: Direcionamento, fontes de tráfego, fontes de tráfego do target, mecanismo de pesquisa do target, mecanismo de pesquisa, página de destino, página de destino do target, página de destino de referência
description: Saiba como criar públicos-alvo no Adobe Target que direcionem visitantes com base no mecanismo de pesquisa ou página de aterrissagem de referência para o site.
title: Fontes de tráfego
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 61902d29-36ea-4d9a-8650-f6f6690a545b
TQID: https://experienceleague.adobe.com/rRGb2gG1f43Y3lapuZlQMdVYx7cc-fe1IMCjLS2km5I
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
source-wordcount: '261'
ht-degree: 12%
---
# Fontes de tráfego {#traffic-sources}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar públicos-alvo que direcionem visitantes com base no mecanismo de pesquisa ou página de aterrissagem de referência para o site.

>[!ENDSHADEBOX]

A categoria [!UICONTROL Fontes de Tráfego] do construtor de público-alvo em [!DNL Adobe Target] é direcionada aos visitantes com base no mecanismo de pesquisa ou na página de aterrissagem de referência que os traz para o site. A página de aterrissagem de referência é a página que o visitante clicou para chegar ao site atual nessa sessão. Por exemplo, se o visitante clicou em uma publicidade no Google e ela leva à página inicial `adobe.com`, a página de aterrissagem de referência será `google.com`.

É possível combinar várias fontes de tráfego para criar uma regra complexa de direcionamento.

1. Na interface [!DNL Target], clique em **[!UICONTROL Públicos-alvo]** > **[!UICONTROL Criar público]**.
1. Nomeie o público-alvo e adicione uma descrição opcional.
1. Arraste e solte **[!UICONTROL Fontes de Tráfego]** no painel do construtor de público-alvo.

   ![Categoria de Fontes de Tráfego no construtor de público-alvo](assets/target_traffic_source.png)

1. Clique em **[!UICONTROL Select]** e selecione uma das seguintes opções:

   * **[!UICONTROL Do Baidu]**
   * **[!UICONTROL Do Bing]**
   * **[!UICONTROL Do Google]**
   * **[!UICONTROL Do Yahoo]**
   * **[!UICONTROL Página de Aterrissagem de Referência: URL]**
   * **[!UICONTROL Página de Aterrissagem de Referência: Domínio]**
   * **[!UICONTROL Página de Aterrissagem de Referência: Consulta]**

   Dependendo da seleção, podem ser necessárias informações adicionais (avaliador e valores).

   ![Categoria de Fontes de Tráfego no construtor de público-alvo](assets/target_traffic_source_2.png)

1. (Opcional) Configure regras adicionais para o público-alvo.
1. Clique em **[!UICONTROL Concluído]**.

## Vídeo de treinamento {#training-video}

+++ Criação de públicos-alvo

Este vídeo inclui informações sobre o uso de categorias de público-alvo:

* Criar públicos-alvo
* Definir categorias de públicos-alvo

>[!VIDEO](https://video.tv.adobe.com/v/3507774?captions=por_br)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-traffic-sources.md}}
