---
keywords: Direcionamento, categoria de metas, condições de meta, audience manager, parâmetros de perfil personalizados, perfil do visitante, parâmetros de usuário personalizado, regras de metas
description: Saiba como usar categorias (como Navegador, Geografia, Rede, Sistema operacional, Perfil do visitante) para direcionar conteúdo.
title: Quais são as categorias para públicos-alvo?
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
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '388'
ht-degree: 49%
---
# Introdução a categorias para públicos

Você pode direcionar qualquer um dos vários atributos de categoria usando [!DNL Adobe Target]. Para criar regras de direcionamento (ou grupos) para cada atributo, arraste e solte os atributos desejados no painel do Audience Builder.

![Atributos para públicos-alvo](/help/main/c-target/c-audiences/assets/attributes.png)

Quando uma categoria específica é selecionada, você pode aplicar uma ou mais condições de definição de metas. Por exemplo, na categoria Geo, defina uma regra como Cidade=São Francisco. Uma condição OR é criada quando múltiplos valores são adicionados. O visitante somente deve corresponder a um dos valores para atender à condição de definição de metas. Para condições E no mesmo parâmetro, crie uma meta de expressão personalizada.

Após criar uma regra, clique em **[!UICONTROL Concluído]**. Um resumo das regras é exibido ao lado do link de direcionamento do nível.

Você pode refinar uma regra ao adicionar mais condições, ou criar regras adicionais em outras categorias. Por exemplo, você pode direcionar somente usuários do Firefox de São Francisco que acessam seu site pelo Google. Defina a categoria **[!UICONTROL Geo]** para direcionar usuários de São Francisco, a categoria **[!UICONTROL Navegador]** para direcionar usuários usando o Firefox e a categoria **[!UICONTROL Fontes de Tráfego]** para direcionar usuários provenientes de **[!UICONTROL Do Google]**. As regras criadas entre categorias são combinadas com o operador AND.

Para criar regras de direcionamento complexas que incluem operações OR entre categorias, crie um target de expressão.

Você também pode direcionar parâmetros de perfis personalizados e parâmetros de `user.`. Ao adicionar um público-alvo, arraste e solte o **[!UICONTROL Perfil do visitante]** e escolha o parâmetro que você deseja usar para direcionar sua atividade. Se o parâmetro desejado não for exibido, o parâmetro não foi acionado por uma mbox.

Use a caixa de pesquisa para pesquisar sua lista de **[!UICONTROL Públicos-alvo]**. Você pode procurar qualquer parte de um nome de público-alvo ou pode colocar uma determinada sequência de caracteres entre aspas.

Você pode classificar a lista **[!UICONTROL Público-alvo]** por nome de público-alvo ou pela data da última modificação. Para classificar por nome ou data, clique no cabeçalho da coluna e selecione para exibir os públicos-alvo em ordem crescente ou decrescente.

## Vídeo de treinamento: Criando públicos-alvo ![Selo do tutorial](/help/main/assets/tutorial.png)

Este vídeo inclui as informações sobre o uso das categorias de público-alvo.

* Criar públicos-alvo
* Definir categorias de públicos-alvo

>[!VIDEO](https://video.tv.adobe.com/v/3507774?captions=por_br)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-target-rules.md}}
