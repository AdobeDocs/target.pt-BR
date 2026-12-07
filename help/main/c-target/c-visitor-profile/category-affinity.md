---
keywords: afinidade, afinidade de categorias
description: Saiba mais sobre a afinidade de categorias no [!DNL Adobe Target] que captura automaticamente as categorias visitadas por um usuário e calcula a afinidade de categoria do usuário para que possa ser direcionado e segmentado.
title: O Que É Afinidade De Categorias?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 9478a7fb-e4b5-46d9-be73-b72cb99c3e5e
TQID: https://experienceleague.adobe.com/B5H-MhD005gmDbRErDOmfifwk-WIsOubWUYpQagRKgU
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
source-wordcount: '961'
ht-degree: 16%
---
# Afinidade de categorias {#category-affinity}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como a afinidade de categorias captura as categorias que um visitante exibe, como a pontuação de afinidade é calculada e como direcionar visitantes com base nela.

>[!ENDSHADEBOX]

O recurso de afinidade de categorias no [!DNL Adobe Target] captura automaticamente as categorias de um site que um usuário visita e calcula a afinidade do usuário para cada categoria, para que possa ser direcionado e segmentado. A afinidade de categorias ajuda a garantir que o conteúdo seja direcionado para visitantes com maior probabilidade de agir de acordo com essas informações.

## Quando usar a afinidade de categorias {#when-to-use}

A atividade de um visitante em uma sessão, como qual categoria é exibida com mais frequência, pode ser usada para direcionamento em visitas subsequentes. Cada página de categoria que um visitante visualiza durante uma sessão é capturada, e a categoria &quot;favorita&quot; do visitante é calculada com base em um modelo de recenticidade e frequência. Em seguida, sempre que o visitante retornar à página inicial, a área da imagem principal poderá ser direcionada para mostrar o conteúdo relacionado à categoria favorita desse usuário.

Por exemplo, um vendedor on-line de instrumentos musicais quer direcionar promoções de vendas de guitarras baixo para visitantes que já expressaram interesse em guitarras no passado. Usando a afinidade de categorias, podem ser criadas ofertas que são exibidas somente para visitantes com essa afinidade de categorias.

## Passar informações de afinidade de categoria para [!DNL Target] {#pass-category-information}

Sempre que um usuário visitar o site, parâmetros do perfil específicos do visitante serão gravados no banco de dados do [!DNL Target]. Esses dados são vinculados ao cookie do usuário. Um parâmetro útil é `user.categoryId`, um parâmetro de mbox atribuído em uma página de produto. Conforme o visitante continua a navegação, ou retorna para outra sessão, as categorias de produtos que um usuário específico visualiza podem ser registradas. As informações de categoria também podem ser registradas passando-as de uma das seguintes maneiras:

* Como o parâmetro de mbox `user.categoryId` em qualquer mbox (incluindo uma mbox aninhada).
* Como parâmetro de URL `user.categoryId`.
* Em parâmetros de página [!DNL Target] com uma mbox global.

Consulte o representante de contas para obter mais detalhes.

Separe as categorias com uma vírgula para incluir um item em várias categorias. Por exemplo:

* `user.categoryId=clothing,shoes,nike,running,nike clothing,nike shoes,nike running shoes`

Com base na frequência e recenticidade das visitas às categorias de produtos, a afinidade de categorias (se houver) de um usuário é registrada. A afinidade de categorias pode ser usada para direcionar as populações para as atividades.

Use `user.categoryAffinities[]` em um script de perfil para retornar uma matriz das afinidades que um visitante preencheu. Para obter mais informações, consulte [user.categoryAffinities em Objetos e métodos nos atributos de perfil](/help/main/c-target/c-visitor-profile/profile-parameters.md#objects).

>[!IMPORTANT]
>
>O atributo `user.categoryId` usado para o algoritmo de afinidade de categorias é diferente do atributo `entity.categoryId` usado nas recomendações de produto e conteúdo de [!DNL Adobe Target Recommendations]. `user.categoryId` é necessário rastrear a categoria favorita de um usuário. `entity.categoryId` é necessário para basear as recomendações na categoria da página atual ou do item atual. Passe ambos os valores para [!DNL Target] para usar ambos os recursos.

## Algoritmo de afinidade de categorias {#algorithm}

O algoritmo de afinidade de categoria funciona da seguinte maneira:

* Dez pontos para primeira visualização de categoria
* Cinco pontos para cada categoria clicada após a primeira
* Quando uma nova categoria é clicada, 1 é subtraído de todas as categorias clicadas anteriormente
* Se uma categoria já tiver sido clicada (vista), clicar novamente nela não subtrai 1 de todas as outras categorias
* Se uma sexta nova categoria for clicada, a categoria com menor pontuação entre as primeiras cinco será removida do cálculo
* No final da sessão, todos os valores são divididos por 2

>[!NOTE]
>
>Quando várias categorias são passadas em uma única chamada de mbox, a ordem das categorias em `categoryAffinities` não é garantida. Uma categoria arbitrária é registrada primeiro e recebe uma pontuação de 10.

### Exemplo: algoritmo de afinidade de categoria {#algorithm-example}

Na primeira sessão, um usuário visualiza a categoria `mens-clothing`, depois `accessories`, depois `jewelry` e, em seguida, `accessories` novamente. Quando a sessão for encerrada e o usuário retornar posteriormente ao site, as pontuações serão reduzidas:

| Categoria | Pontuação no final da sessão | Cálculo | Pontuação após a metade |
| --- | --- | --- | --- |
| `accessories` | 9 | +5 - 1 + 5 | 4.5 (9/2) |
| `mens-clothing` | 8 | +10 - 1 - 1 | 4 (8/2) |
| `jewelry` | 5 | +5 | 2.5 (5/2) |

Na próxima sessão, o usuário exibirá, em ordem, `jewelry`, `accessories`, `beauty`, `shoes` e `womens-clothing`. Quando a sessão for encerrada e o usuário retornar posteriormente ao site, as pontuações serão reduzidas novamente:

| Categoria | Pontuação no final da sessão | Cálculo | Pontuação após a metade |
| --- | --- | --- | --- |
| `accessories` | 6.5 | 4.5 + 5 - 1 - 1 - 1 | 3.3 (6.5/2) |
| `womens-clothing` | 5 | +5 | 2.5 (5/2) |
| `jewelry` | 4.5 | 2.5 + 5 - 1 - 1 - 1 | 2.3 (4.5/2) |
| `shoes` | 4 | +5 - 1 | 2 (4/2) |
| `beauty` | 3 | +5 - 1 - 1 | 1.5 (3/2) |

A categoria `mens-clothing` é descartada após o clique final de `womens-clothing`, como a categoria de pontuação mais baixa com uma pontuação de 1 (4 - 1 - 1 - 1).

## Usar afinidade de categorias para direcionamento {#targeting}

Use um público-alvo da afinidade de categorias para o direcionamento em uma atividade.

### Criar um público-alvo para usar a afinidade de categorias {#create-audience}

Crie o público-alvo para direcionar os visitantes com base nas categorias que eles visualizam com mais frequência.

1. Escolha uma das seguintes opções:

   * **Crie um novo público-alvo:** Na lista **[!UICONTROL Públicos-alvo]**, clique em **[!UICONTROL Criar Público]**.
   * **Copie um público-alvo existente:** da lista **[!UICONTROL Públicos-alvo]**, passe com o mouse sobre o público-alvo desejado e clique no ícone **[!UICONTROL Copiar]**. A cópia pode ser editada para criar um público-alvo semelhante.

1. Digite um nome de público-alvo descritivo.

1. Clique em **[!UICONTROL + Adicionar regra]** > **[!UICONTROL Perfil do visitante]**.

1. Na lista suspensa **[!UICONTROL Perfil do visitante]**, selecione **[!UICONTROL Afinidade de categorias]**.

   ![Perfil do visitante > Afinidade de categorias](assets/affinity.png)

1. Select a categoria desejada: Categoria favorita, Primeira categoria, Segunda categoria, Terceira categoria, Quarta categoria ou Quinta categoria. As opções &quot;Categoria favorita&quot; e &quot;Primeira categoria&quot; são equivalentes.

   ![Afinidade de categorias > Categoria](assets/affinity-category.png)

1. Escolha o avaliador: Contém (não diferencia maiúsculas de minúsculas), Não contém (não diferencia maiúsculas de minúsculas) ou Igual a.

1. Especifique cada novo valor em uma linha separada (por exemplo, &quot;sapatos&quot;).

1. Clique em **[!UICONTROL Salvar]**.

### Usar o público-alvo da afinidade de categorias em uma atividade {#use-in-activity}

Os públicos-alvo de afinidade de categorias podem ser usados em qualquer atividade. Durante o fluxo de trabalho guiado de três etapas, na etapa **[!UICONTROL Target]**, escolha o público-alvo desejado.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-category-affinity.md}}
