---
keywords: Direcionamento, categoria de metas, condições de meta, audience manager, parâmetros de perfil personalizados, perfil do visitante, parâmetros de usuário personalizado, regras de metas
description: Saiba como usar categorias (como Navegador, Geografia, Rede, Sistema operacional, Perfil do visitante) para direcionar conteúdo.
title: Introdução a categorias para públicos
feature: Audiences
role: User
level: Beginner
exl-id: 37d6435d-4139-47c5-a871-6595e089d052
TQID: https://experienceleague.adobe.com/gdwPSImsbXfvaX2Z4bL9-hGyLwo0b0q-At0fokUfYN8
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
source-wordcount: '431'
ht-degree: 11%
---
# Introdução a categorias para públicos {#get-started-categories}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como direcionar visitantes com as categorias do construtor de público-alvo, como as regras são combinadas e como pesquisar e classificar a lista de públicos-alvo.

>[!ENDSHADEBOX]

[!DNL Adobe Target] pode segmentar qualquer um dos vários atributos de categoria. Para criar regras de direcionamento (ou grupos) para cada atributo, arraste e solte os atributos desejados no painel do audience builder.

![Atributos para públicos-alvo](/help/main/c-target/c-audiences/assets/attributes.png)

Quando uma categoria específica é selecionada, uma ou mais condições de direcionamento podem ser aplicadas. Por exemplo, na categoria **[!UICONTROL Geo]**, defina uma regra como City=San Francisco. Após a criação de uma regra, clique em **[!UICONTROL Concluído]**. Um resumo da regra é exibido ao lado do link de direcionamento do nível direcionado.

## Combinar condições e regras {#combine-rules}

Uma regra pode ser refinada adicionando mais condições ou criando regras adicionais em outras categorias:

* **Vários valores em uma categoria:** A adição de vários valores cria uma condição OR. O visitante somente deve corresponder a um dos valores para atender à condição de definição de metas. Para condições E no mesmo parâmetro, crie uma meta de expressão personalizada.
* **Regras entre categorias:** as regras criadas entre categorias são combinadas com o operador AND. Por exemplo, para direcionar somente usuários do Firefox de São Francisco que acessam o site pelo Google, defina a categoria **[!UICONTROL Geo]** para direcionar usuários de São Francisco, a categoria **[!UICONTROL Navegador]** para direcionar usuários que usam o Firefox e a categoria **[!UICONTROL Fontes de Tráfego]** para direcionar usuários que vêm do **[!UICONTROL Do Google]**. Para criar regras de direcionamento complexas que incluem operações OR entre categorias, crie um target de expressão.

## Parâmetros do perfil do Target {#profile-parameters}

Parâmetros de perfil personalizados e `user.` parâmetros também podem ser direcionados. Ao adicionar um público-alvo, arraste e solte o **[!UICONTROL Perfil do visitante]** e escolha o parâmetro a ser usado para direcionar a atividade. Se o parâmetro desejado não for exibido, o parâmetro não foi acionado por uma mbox.

## Pesquisar e classificar a lista de públicos-alvo {#search-sort}

Use a caixa de pesquisa para pesquisar a lista **[!UICONTROL Públicos-alvo]**. Uma pesquisa pode usar qualquer parte de um nome de público-alvo ou uma string específica entre aspas.

A lista **[!UICONTROL Público-alvo]** pode ser classificada por nome de público-alvo ou pela data da última modificação. Para classificar por nome ou data, clique no cabeçalho da coluna e selecione para exibir os públicos-alvo em ordem crescente ou decrescente.

## Vídeo de treinamento {#training-video}

+++ Criação de públicos-alvo

Este vídeo inclui informações sobre o uso de categorias de público-alvo:

* Criar públicos-alvo
* Definir categorias de públicos-alvo

>[!VIDEO](https://video.tv.adobe.com/v/3507774?captions=por_br)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-target-rules.md}}
