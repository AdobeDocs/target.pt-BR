---
keywords: Rastreamento de cliques;rastrear cliques;cliques;AppMeasurement
description: Saiba como o [!DNL Adobe Target] permite rastrear cliques em qualquer elemento como uma métrica de sucesso.
title: O que é o rastreamento de cliques?
feature: Success Metrics
role: User
level: Intermediate
exl-id: 9181424b-179e-49fc-b760-b764a0c3458a
TQID: 'https://experienceleague.adobe.com/Nk1MANDrtYMHmUQfcJi-gT-HoW1j--sikurxSloM2LU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: eb2bfbe8-b0f3-4cc3-ae8d-af79179585eb
    internal-label: Success metrics
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '1004'
ht-degree: 51%
---
# Rastreamento de cliques {#click-tracking}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como rastrear cliques nos elementos da página como uma métrica de sucesso, como gerenciar os elementos selecionados e o que considerar ao selecionar elementos.

>[!ENDSHADEBOX]

[!DNL Adobe Target] permite rastrear cliques em qualquer elemento como uma métrica de sucesso. O rastreamento de cliques refere-se ao processo de monitoramento e gravação das interações do usuário, especificamente cliques, em elementos em uma página da Web ou experiência. Essa é uma parte essencial da medição de envolvimento e desempenho em testes A/B, testes multivariados e atividades de personalização.

>[!NOTE]
>
>O rastreamento de cliques não é suportado na solicitação global do [!DNL Target] quando usada como um local em uma atividade baseada em formulário.

## Configurar o rastreamento de cliques {#section_5540C5A533114E57BAE022A600B02E72}

O rastreamento de cliques é um tipo de métrica de sucesso de conversão. Ela conta os cliques que os participantes da atividade fazem nos elementos de página selecionados, para que você possa medir como os visitantes se envolvem com esses elementos. Qualquer elemento de uma página pode ser rastreado, como um link, um botão ou uma imagem.

1. Ao definir suas metas na página **[!UICONTROL Metas e configurações]** para a atividade, selecione a métrica de sucesso **[!UICONTROL Conversão]**.

1. Para ação, selecione **[!UICONTROL Clicou em um elemento]** e clique em **[!UICONTROL Selecionar elementos]**.

   ![Elementos selecionados](../assets/click-tracking-1.png)

   A página é aberta no **[!UICONTROL Visual Experience Composer]** (VEC).

1. Selecione os elementos que deseja rastrear.

   Consulte [Considerações](#considerations) para obter dicas sobre como selecionar elementos.

1. Clique em **[!UICONTROL Concluído]** na parte superior da tela para salvar suas seleções.

   A métrica de meta na página **[!UICONTROL Metas e configurações]** mostra o número de elementos selecionados. Passe o mouse sobre ele para ver os elementos.

   ![Elementos selecionados](../assets/click-tracking-2.png)

Quando um participante da atividade clica em um elemento selecionado, esse clique é contado como uma conversão.

## Painel Elementos selecionados {#selected-elements}

Para atividades de **[!UICONTROL Teste A/B]**, **[!UICONTROL Direcionamento de Experiência]** (XT), **[!UICONTROL Automated Personalization]** (AP) e **[!UICONTROL Teste Multivariado]** (MVT), um painel **[!UICONTROL Elementos Selecionados]** lista os elementos selecionados para o rastreamento de cliques no lado esquerdo.

Painel ![Elementos selecionados](../assets/click-tracking-3.png)

Há várias ações que podem ser aplicadas quando você clica em um elemento no painel **[!UICONTROL Elementos selecionados]**. A tabela a seguir descreve cada ação que pode ser executada em um elemento:

| Ação | Descrição |
| --- | --- |
| **[!UICONTROL Ações rastreadas]** | Exibe a ação do elemento. |
| **[!UICONTROL Seletor de CSS]** | Permite editar o seletor de CSS. |
| [!DNL Delete] | Exclui o elemento. |

### Adicionar elemento

Se você já conhece o caminho DOM para o seletor, poderá adicioná-lo manualmente clicando no ícone **[!UICONTROL Adicionar componente]** na parte superior do painel.

![Ícone Adicionar componente](../assets/click-tracking-4.png)

## Considerações {#considerations}

### Selecionar elementos

* Ao clicar em um elemento, o menu de opções do VEC é exibido e o caminho DOM do elemento é exibido na parte inferior da página. Use o caminho DOM para ver informações sobre o elemento (tipo, ID e classe) e para mover para cima ou para baixo o caminho para selecionar o elemento desejado.

  O elemento selecionado no caminho DOM é exibido como **[!UICONTROL Selecionado]** no VEC. Para desmarcar, clique novamente no caminho DOM ou na caixa **[!UICONTROL Selecionado]** do VEC.

  ![Seletor de caminho DOM](../assets/click-tracking-5.png)

  Para obter mais informações, consulte [Navegar pelos elementos usando o caminho DOM](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md#dom-path) nas *Opções do Visual Experience Composer*.

* É possível navegar para uma página diferente para rastrear cliques em uma página em que talvez você não esteja alterando o conteúdo. Esta página diferente deve ser incluída na atividade usando o [recurso multipáginas](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md) e [!DNL at.js] deve ser implementada nela.
* Certifique-se de selecionar o nível do elemento que deseja rastrear. Por exemplo, ao especificar um botão, certifique-se de selecionar o link e não o texto do botão.
* Se selecionar mais de um elemento, caso um participante clique em um dos elementos escolhidos, o clique será contado. Para contar cada item separadamente, configure métricas de sucesso individuais para cada elemento. Para contar um item clicando em vários elementos de uma página, edite o Seletor de elemento CSS para corresponder a vários elementos.
* Para atividades de **[!UICONTROL Automated Personalization]** (AP) e Direcionamento automático em aplicativos de página única (SPAs), você pode selecionar elementos para o rastreamento de cliques que pertencem a uma Exibição [!DNL Target] específica. Para obter mais informações sobre Exibições, consulte [Exibições do Adobe Target e Aplicativos de Página Única](/help/main/c-experiences/spa-visual-experience-composer.md).

### Como os cliques são contados

* Os eventos de clique são enviados para o [!DNL Target] na mesma página de destino do clique.
* As métricas de rastreamento de cliques não estão vinculadas a nenhuma experiência específica em uma atividade.
* Use públicos-alvo se for necessário restringir o escopo das métricas de rastreamento de cliques.
* Várias atividades podem definir uma métrica de rastreamento de cliques para o mesmo seletor. Em caso positivo, quando um visitante se qualifica para uma dessas atividades e clica nesse seletor, a métrica de rastreamento de cliques aumenta para todas as atividades associadas para as quais o visitante se qualificou.

### Analytics e at.js

* Se a métrica de rastreamento de cliques for a métrica de objetivo de uma atividade do **[!UICONTROL Analytics for Target]** (A4T), o visitante deverá clicar nesse elemento dentro de 60 segundos do carregamento da página para que a métrica possa rastrear.
* Se usar o [!DNL at.js] rastreamento de cliques  e também o [!DNL Analytics] AppMeasurement, [!DNL at.js] o rastreamento de cliques cancelará todos os outros manipuladores de eventos de clique. Como resultado, o manipulador de cliques do AppMeasurement nunca é executado.

  [!DNL at.js] tem um processamento especial para o rastreamento de cliques quando o elemento subjacente é uma tag `A`A (link) ou `FORM`. As seguintes etapas são executadas pela [!DNL at.js] quando o evento de rastreamento de cliques é adicionado uma tag `A`A (link) ou `FORM`:

  1. Chame `event.preventDefault()`.

  1. Disparar a solicitação do [!DNL Target].

  1. Na chamada de retorno com êxito ou erro da solicitação do [!DNL Target], execute o comportamento padrão:

     * Tag `A` (link): o comportamento padrão é navegar até o URL definido pela atributo HREF.
     * Tag `FORM`: o comportamento padrão é enviar o formulário.

  Este comportamento padrão pode interferir no rastreamento de cliques do [!DNL Analytics]. Se estiver usando o [!DNL Analytics], você deverá confiar no [!DNL Analytics] para o rastreamento de cliques em vez do [!DNL Target].

### Limites

* O rastreamento de cliques não funciona em elementos que incluem caracteres ignorados em seus seletores, incluindo os seguintes:

  | Caractere | Descrição |
  |---|---|
  | # | Sinal de número ou hash |
  | : | Dois-pontos |
  | . | Ponto |
  | $ | Símbolo de moeda |
  | `[ ]` | Colchetes |

* O rastreamento de cliques não é registrado quando a página e o URL da atividade pertencerem a propriedades diferentes. As permissões de usuários corporativos são um recurso do [!DNL Target Premium]. Para obter mais informações, consulte [Permissões de usuário do Enterprise](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).

## Vídeo de treinamento {#section_36607204DAE146E3B8E2C609D244EDB1}

Este vídeo inclui informações sobre a criação de métricas de sucesso de rastreamento de cliques.

* Compreender métricas de &quot;meta&quot;
* Compreender e compilar métricas de **[!UICONTROL Conversão]**, **[!UICONTROL Receita]** e **[!UICONTROL Envolvimento]**
* Criar uma métrica de rastreamento de cliques

>[!VIDEO](https://video.tv.adobe.com/v/3507819?captions=por_br)

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-r-success-metrics-click-tracking.md}}
