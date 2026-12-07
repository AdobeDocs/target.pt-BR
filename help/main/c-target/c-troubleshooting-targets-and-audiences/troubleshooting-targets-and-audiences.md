---
keywords: solução de problemas, perguntas frequentes, perguntas frequentes, perguntas frequentes, metas, públicos-alvo
description: Exiba as perguntas frequentes sobre o direcionamento de experiência e os públicos usados nas atividades [!DNL Target] do Adobe.
title: Onde posso encontrar perguntas e respostas sobre direcionamentos e públicos-alvo?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f829bd4a-852a-4eb1-85d1-89e74c14b37e
TQID: https://experienceleague.adobe.com/WI8A9wqYpjiCCUABg5cBxJ92WwFLYN7qM-0DeYkrxOk
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1019'
ht-degree: 20%
---
# Perguntas frequentes sobre direcionamentos e públicos-alvos {#targets-audiences-faq}

>[!BEGINSHADEBOX]

**Nesta página:** encontre respostas para perguntas frequentes sobre o direcionamento de experiência e públicos-alvo em [!DNL Adobe Target].

>[!ENDSHADEBOX]

As perguntas a seguir são frequentes sobre o direcionamento da experiência e os públicos-alvo, e sobre como [!DNL Target] avalia os valores usados para direcioná-los.

## Avaliar URLs e valores {#evaluate}

+++ Como o [!DNL Target] avalia as URLs no direcionamento?

[!DNL Target] avalia as URLs de forma diferente se o direcionamento da URL de público-alvo for usado durante a criação de uma atividade ou se o direcionamento da URL for usado durante a criação de um público-alvo.

Considere o seguinte URL:

`http://www.example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`

**Direcionamento de URL de público**

Para aplicar o direcionamento de URL de público-alvo, ao criar uma atividade, na página **[!UICONTROL Experiências]** (etapa um do fluxo de trabalho guiado de três etapas), clique no ícone **[!UICONTROL Configurar]** ( ![Ícone Configurar](/help/main/assets/icons/Setting.svg) ), clique em **[!UICONTROL Entrega de página]** e especifique a URL desejada.

![URL de Entrega de Página](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/activity-url.png)

O direcionamento de URL de público-alvo procura uma correspondência exata de URL. Se a URL corresponder, [!DNL Target] não considerará outra lógica. Na URL acima, se a atividade estiver definida para ser acionada em `www.example.com`, a URL corresponderá às seguintes URLs, pois o direcionamento da URL de público-alvo é agnóstico em relação à consulta:

* `www.example.com?query=something`
* `www.example.com?query=anything`
* `www.example.com?query=nothing&qa=true&stuff=random&product=shoes&height=superTall`

Além do direcionamento de público-alvo no URL, valores específicos que podem estar no query também podem ser especificados.

O direcionamento de URL de público-alvo e o direcionamento de URL adicionados por meio de **[!UICONTROL Regras de modelo]** são avaliados como direcionamento de URL (consulte o direcionamento de URL abaixo).

**Direcionamento de URL**

Para aplicar o direcionamento de URL, ao criar um público-alvo, arraste as **[!UICONTROL Páginas do Site]** e solte-as no painel **[!UICONTROL Criar Públicos-alvo]**, clique em **[!UICONTROL Páginas do Site]**, selecione uma opção na primeira lista suspensa (**[!UICONTROL Página Atual]**, **[!UICONTROL Página Anterior]** ou **[!UICONTROL Página Inicial]**), selecione a **[!UICONTROL URL]** na segunda lista suspensa, especifique um avaliador e especifique a URL desejada.

![Páginas do Site > Página Atual > URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/site-url.png)

O direcionamento de URL transforma o URL em um conjunto de regras para avaliar:

* URL = `example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`
* Domínio = `example.com`
* Caminho = `path1/path2/path3`
* Consulta = `queryStringParam1=test123&queryStringParam2=test7`

+++

+++ Ao criar cadeias de caracteres de URL complexas, [!DNL Target] avalia a URL inteira?

Se o mesmo nome de parâmetro for usado mais de uma vez em uma string de URL, HTTP considerará o primeiro nome de parâmetro e ignorará os parâmetros subsequentes com o mesmo nome.

Por exemplo, na seguinte string de URL:

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438&Category=C000047`

a primeira instância do parâmetro `Category` é avaliada e o segundo parâmetro `Category` é ignorado.

A prática recomendada é ter vários valores associados a uma única categoria, conforme mostrado abaixo:

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438,C000047`

+++

+++ Como o [!DNL Target] compara cadeias de caracteres que representam números?

Cadeias de caracteres que representam números (números de ponto flutuante também são compatíveis) são comparadas como números. Se a parte esquerda e direita das expressões “é igual a” puder ser interpretada como um número, as duas partes serão comparadas como números e não como cadeias de caracteres.

Por exemplo:

| Valor | Critérios de direcionamento | Resultado |
| --- | --- | --- |
| 1.0 | é igual a 1 | true |
| 1 | equalsIgnoreCase 1.0 | true |
| 1,230 | é igual a 1 | true |
| 1,500 | é igual a 1,5 | true |
| 1,200 | é menor que 2 | true |
| 2 | é maior que 3,0 | false |
| 045 | é igual a 45 | true |

Os números escritos em notação científica são sempre comparados como cadeias de caracteres. Por exemplo, &quot;4e-2&quot; somente é igual a &quot;4e-2&quot;. *não* é igual a &quot;0,04&quot;.

+++

## Públicos e perfis {#audiences-profiles}

+++ Ao criar públicos-alvo, por que os públicos-alvo pré-criados na Biblioteca [!DNL Target] podem ser vistos em outras categorias?

Os públicos pré-construídos na categoria Biblioteca do Target são herdados e existem em outras categorias. Por exemplo, o público-alvo herdado da Biblioteca do Target > Novos visitantes tem uma contraparte atualizada: Perfil do visitante > Novo visitante.

A prática recomendada é usar os públicos-alvo mais recentes, pois eles melhoraram o desempenho. Alguns clientes podem estar usando públicos-alvo pré-criados herdados, de modo que não foram removidos da interface do [!DNL Target].

+++

+++ Por que os nomes para o mesmo público-alvo do [!DNL Target], da Adobe Audience Manager (AAM) e da Biblioteca de público-alvo nos serviços principais são diferentes?

Os nomes de público-alvo em [!DNL Target] são exclusivos. No entanto, em [!DNL AAM] e [!DNL Audience Library], o mesmo nome pode ser usado para vários públicos (se estiverem em pastas diferentes). Quando [!DNL Target] encontra um nome de público-alvo que corresponde a um público-alvo de [!DNL AAM] ou [!DNL Audience Library], [!DNL Target] adiciona &quot;#&lt;number>&quot; ao nome.

Por exemplo, os seguintes públicos-alvo podem ser vistos: &quot;usuários de PC&quot; (em [!DNL AAM]) e &quot;usuários de PC #1&quot; (em [!DNL Target]).

+++

+++ Por que não posso renomear um público-alvo?

Alguns públicos-alvo do [!DNL Target] são predefinidos, como &quot;Novos visitantes&quot; e &quot;Visitantes recorrentes&quot;. Esses públicos-alvo predefinidos não podem ser renomeados pelos usuários.

+++

+++ Por que todos os parâmetros de perfil não são exibidos na interface do usuário [!DNL Target]?

O [!DNL Target] tem um limite de 50 atributos de perfil exclusivos por chamada de mbox. Se mais de 50 atributos de perfil precisarem ser passados para [!DNL Target], passe-os usando o método de API **[!UICONTROL Atualização de Perfil]**. Para obter mais informações, consulte [Atualização do perfil](https://developers.adobetarget.com/api/#authentication-tokens).

+++

+++ Por que as alterações feitas aos públicos-alvo criadas por meio da API não são refletidas na interface do usuário do [!DNL Target]?

Diferentemente de ofertas e scripts de perfil, as alterações feitas pela API para públicos criadas via [!DNL Target Standard] atualmente não são sincronizadas com a interface do usuário [!DNL Target].

+++

## Experiências e tráfego {#experiences-traffic}

+++ Como sei a forma que o tráfego será dividido entre os públicos-alvo?

Por padrão, o tráfego é dividido igualmente entre as experiências. No entanto, as metas de porcentagem podem ser especificadas para cada experiência. Nesse caso, um número aleatório será gerado e usado para escolher a experiência que será exibida. As porcentagens resultantes podem não corresponder exatamente aos destinos especificados, mas com mais tráfego, as experiências são divididas mais perto dos objetivos do destino.

+++

+++ Qual experiência é exibida se um usuário se qualificar para uma atividade que contém várias experiências com vários públicos-alvo qualificados?

O usuário se qualifica para a primeira experiência/público-alvo exibido na página **[!UICONTROL Target]** da atividade.

Por exemplo, suponha que a experiência/público-alvo liste o Windows como Experiência A, o iOS como Experiência B e a Califórnia como Experiência C. Um usuário da Califórnia que usa um dispositivo Windows se qualifica para a Experiência A (público-alvo do Windows) e a Experiência C (público-alvo da Califórnia). Experiência A é mostrada para este usuário porque ela é exibida na lista acima da Experiência C na página **[!UICONTROL Destino]**.

+++

+++ Por que os visitantes veem experiências para uma atividade de AP que não deveriam ver?

As atividades de Personalização automatizada são avaliadas uma vez por sessão. Se houver sessões ativas qualificadas para uma experiência específica e novas ofertas tiverem sido adicionadas a ela, os usuários verão o novo conteúdo junto com as ofertas mostradas anteriormente. Os usuários que se qualificaram anteriormente para essas experiências ainda as verão durante a sessão. Para avaliar isso em cada visita de página única, altere para o tipo de atividade Direcionamento de experiência (XT).

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-troubleshooting-targets-and-audiences-troubleshooting-targets-and-audiences.md}}
