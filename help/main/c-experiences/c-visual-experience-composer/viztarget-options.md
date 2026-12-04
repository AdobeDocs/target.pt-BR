---
keywords: opções do visual experience composer;opções do visual experience composer;opções de experiência;editar texto;editar html;editar texto/html;editar cor de fundo;cor de fundo;inserir elemento;editar link;link;link do visual experience composer;editar classe css;classe css;trocar oferta;troca de oferta;trocar imagem;troca de imagem;remover item;item remover;ocultar item;ocultar item;reorganizar;mover elemento;elemento mover;redimensionar elemento;elemento redimensionar;elemento;expandir seleção;navegar até este link;navegar no link;navegar;link;navegar;desfazer;refazer/refazer;eventos personalizados;componentes da web;decisão de oferta;decisão de oferta
description: Explore as opções disponíveis no [!DNL Adobe Target] [!UICONTROL Visual Experience Composer] (VEC).
title: Opções do Visual Experience Composer
feature: Visual Experience Composer (VEC)
role: User
level: Intermediate
exl-id: 50993d6c-5025-488a-8b33-9ed7c142de6e
TQID: 'https://experienceleague.adobe.com/pC9GSE2Uf3f-WCG72O6gUxVwgYY18y6frQ0VCk-jvpA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '2045'
ht-degree: 3%
---
# [!UICONTROL Opções do Visual Experience Composer] {#vec-options}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba mais sobre as opções do [!DNL Adobe Target] **[!UICONTROL Visual Experience Composer]** (VEC) atualizado: os painéis, a tela do **[!UICONTROL Design]**, as opções de edição para imagens, texto e HTML e o caminho DOM.

>[!ENDSHADEBOX]

O **[!UICONTROL Visual Experience Composer]** (VEC) atualizado foi introduzido na versão [!DNL Adobe Target Standard/Premium] 25.2.1. Esta página descreve sua interface e as opções que ela oferece.

>[!TIP]
>
>Para saber como o VEC atualizado difere do VEC herdado, consulte [alterações do Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md).

>[!IMPORTANT]
>
>O **[!UICONTROL Visual Experience Composer]** atualizado requer a [!DNL Adobe Experience Cloud] [[!UICONTROL extensão de Auxiliar de Edição Visual]](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md), que está disponível no [!DNL Chrome Web Store].

O VEC é aberto quando uma atividade é criada ou editada.

![Visual Experience Composer (VEC)](/help/main/c-experiences/c-visual-experience-composer/assets/new-vec.png)

## Visão geral da interface do VEC

As seções a seguir descrevem as opções do VEC atualizado para uma atividade **[!UICONTROL Teste A/B]**. As opções disponíveis variam com o tipo de atividade.

### Painel [!UICONTROL Experiências]

O painel **[!UICONTROL Experiências]**, no lado esquerdo do VEC, gerencia as experiências da atividade: ele as visualiza, cria, renomeia e remove.

![Painel de experiências](/help/main/c-experiences/c-visual-experience-composer/assets/experiences-panel.png)

As seguintes opções estão disponíveis no painel **[!UICONTROL Experiências]**:

* **Exibir uma experiência**: clique na experiência para exibi-la na tela **[!UICONTROL Design]**.
* **Adicionar uma experiência**: clique no ícone **[!UICONTROL Adicionar]** ( ![Ícone Adicionar](/help/main/assets/icons/Add.svg) ) para criar uma experiência e, em seguida, a configure conforme necessário.
* **Renomear uma experiência**: clique no ícone **[!UICONTROL Renomear]** ( ![Ícone Renomear](/help/main/assets/icons/Rename.svg) ) para exibir a caixa de diálogo **[!UICONTROL Renomear Experiência]**. Especifique o novo nome e clique em **[!UICONTROL Salvar]**.
* **Duplicar, excluir ou redirecionar uma experiência**: clique no ícone **[!UICONTROL Mais Ações]** ( ![Ícone Mais Ações](/help/main/assets/icons/MoreSmall.svg) ) e escolha **[!UICONTROL Duplicar]**, **[!UICONTROL Excluir]** ou **[!UICONTROL Redirecionar para a URL]**.

### Configurações/configurações de atividade {#settings}

Clique no ícone **[!UICONTROL Configurar]** ( ![Ícone Configurar](/help/main/assets/icons/Setting.svg) ) na parte superior da tela **[!UICONTROL Design]** para exibir o menu de propriedades da atividade.

![Opções de configurações da atividade](/help/main/c-experiences/c-visual-experience-composer/assets/configure-options.png)

As opções disponíveis são as seguintes:

* **[!UICONTROL Propriedades]**: atribuir propriedades à atividade ou remover propriedades dela. **[!UICONTROL Propriedades]** é um recurso [[!DNL Target Premium]](/help/main/c-intro/intro.md#premium). Para obter mais informações, consulte [Permissões de usuário do Enterprise](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).
* **[!UICONTROL Entrega de página]**: fornecer a mesma experiência em páginas semelhantes do site. Essa opção adapta-se às páginas que compartilham um modelo ou elementos semelhantes, para testar variações em elementos de página estruturadas de forma semelhante ou em um domínio inteiro. Para obter mais informações, consulte [Incluir a mesma experiência em páginas semelhantes](/help/main/c-experiences/c-visual-experience-composer/temtest.md).
* **[!UICONTROL Preferências do Site]**: configure as preferências do site para especificar como [!DNL Target] gera seletores de CSS. Para obter mais informações, consulte _Seletores de CSS_ em [Configurar o [!UICONTROL Visual Experience Composer]](/help/main/administrating-target/visual-experience-composer-set-up.md).
* **Adicionar mais páginas**: adicione páginas à atividade para criar uma atividade multipáginas, uma história contada em várias páginas, com um design específico para cada página. Para obter mais informações, consulte [Atividade multipáginas](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md).
* **Público-alvo**: use um único público para a atividade.
* **Vários públicos-alvo**: atribua vários públicos-alvo à atividade. Clique no ícone Adicionar públicos-alvo ( ![Ícone Adicionar](/help/main/assets/icons/Add.svg) ) e selecione um ou mais públicos-alvo da lista. Os públicos também podem ser [combinados](/help/main/c-target/combining-multiple-audiences.md) ou [criados](/help/main/c-target/c-audiences/create-audience.md) a partir da caixa de diálogo **[!UICONTROL Adicionar públicos-alvo]**.

### [!UICONTROL Design]/[!UICONTROL Procurar] modos

Use os botões **[!UICONTROL Procurar]**/**[!UICONTROL Procurar]** na parte superior da tela **[!UICONTROL Design]** para alternar entre o modo de design e o modo de navegação.

![Alternância de design e navegação](/help/main/c-experiences/c-visual-experience-composer/assets/design-browse-mode.png)

O modo **[!UICONTROL Procurar]** navega pelo site para escolher o modo de exibição ou a página a ser atualizada. O modo **[!UICONTROL Design]** adiciona ou edita as alterações.

### [!UICONTROL Desfazer]/[!UICONTROL Refazer]

Clique no ícone **[!UICONTROL Desfazer]** ( ![ícone Desfazer](/help/main/assets/icons/Undo.svg) ) para desfazer as alterações.

![Ícone Desfazer no VEC](/help/main/c-experiences/c-visual-experience-composer/assets/undo.png)

Para refazer uma ação, expanda o grupo de botões **[!UICONTROL Desfazer]**/**[!UICONTROL Refazer]** e escolha **[!UICONTROL Refazer]**.

### Painel [!UICONTROL Componentes] {#components}

O painel **[!UICONTROL Componentes]** insere componentes na página da Web. Os componentes inseridos podem ser editados conforme necessário.

![Painel de componentes](/help/main/c-experiences/c-visual-experience-composer/assets/components-panel.png)

>[!NOTE]
>
>Quando o painel **[!UICONTROL Modificações]** for exibido nesta área em vez do painel **[!UICONTROL Componentes]**, clique no ícone **[!UICONTROL Mostrar Componentes]** ( ![ícone Mostrar Componentes](/help/main/assets/icons/Add.svg) ). O ícone **[!UICONTROL Mostrar Componentes]** e o ícone **[!UICONTROL Mostrar Modificações]** ( ![Mostrar painel Modificações](/help/main/assets/icons/History.svg) ) atuam como alternadores para mostrar as opções apropriadas.
>
>Para recolher o painel **[!UICONTROL Componentes]** e ampliar a tela **[!UICONTROL Design]**, clique no ícone **[!UICONTROL Mostrar Componentes]** ( ![ícone Mostrar Componentes](/help/main/assets/icons/Add.svg) ) enquanto o painel estiver aberto.

Para adicionar um novo componente a uma experiência:

1. Clique no componente a ser adicionado para realçá-lo.

   Os componentes disponíveis são agrupados em contêineres lógicos:

   * **[!UICONTROL Básico]**
     * **[!UICONTROL Divisor]**
     * **[!UICONTROL HTML]**
     * **[!UICONTROL Imagem]**
   * **[!UICONTROL Texto]**
     * **[!UICONTROL Cabeçalho]**
     * **[!UICONTROL Parágrafo]**
     * **[!UICONTROL Link]**
   * **[!UICONTROL Dinâmico]**
     * [[!UICONTROL Recomendação]](/help/main/c-recommendations/recommendations-as-an-offer.md)
     * [[!UICONTROL Fragmento de experiência]](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md)
     * [[!UICONTROL Oferta da HTML]](/help/main/c-experiences/c-manage-content/manage-content.md)

1. Arraste o componente sobre um elemento de página existente na tela **[!UICONTROL Design]**.
1. Escolha substituir o elemento selecionado ou inserir o componente antes ou depois dele.

### Painel [!UICONTROL Modificações]

Para abrir o painel **[!UICONTROL Modificações]**, clique no ícone **[!UICONTROL Mostrar modificações]** ( ![Mostrar painel Modificações](/help/main/assets/icons/History.svg) ) no painel **[!UICONTROL Componentes]**.

![Painel de modificações](/help/main/c-experiences/c-visual-experience-composer/assets/modifications-panel.png)

>[!NOTE]
>
>O ícone **[!UICONTROL Mostrar Componentes]** ( ![Ícone Mostrar Componentes](/help/main/assets/icons/Add.svg) ) e o ícone **[!UICONTROL Mostrar Modificações]** ( ![Mostrar painel Modificações](/help/main/assets/icons/History.svg) ) atuam como alternadores para mostrar as opções apropriadas.
>
>Para recolher o painel **[!UICONTROL Modificações]** e ampliar a tela **[!UICONTROL Design]**, clique no ícone **[!UICONTROL Mostrar Modificações]** enquanto o painel estiver aberto.

O painel **[!UICONTROL Modificações]** mostra todas as alterações feitas na página no **[!UICONTROL Visual Experience Composer]** (VEC) e permite alterações adicionais, como Seletor de CSS, Mbox e Código personalizado.

Clique no ícone **[!UICONTROL Mais Opções]** ( ![Ícone Mais Ações](/help/main/assets/icons/MoreSmall.svg) ) no cabeçalho do painel para adicionar uma modificação, excluir todas as modificações ou excluir todas as modificações inválidas. Clique em **[!UICONTROL Selecionar]** para executar operações em massa: **[!UICONTROL Aplicar a Todas as Páginas]** ou **[!UICONTROL Excluir]**.

Clique no ícone **[!UICONTROL Mais Opções]** ( ![Ícone Mais Ações](/help/main/assets/icons/MoreSmall.svg) ) ao lado de uma modificação para exibir suas informações, excluí-las ou aplicá-las a mais exibições.

### Tela [!UICONTROL Design]

A tela **[!UICONTROL Design]** permite selecionar janelas de visualização, incluindo ajuste à tela, **[!UICONTROL Área de Trabalho]**, **[!UICONTROL Tablet]**, **[!UICONTROL Paisagem Móvel]** e **[!UICONTROL Retrato Móvel]**. Por padrão, a tela se ajusta à página, juntamente com os visores definidos na seção [Administração](/help/main/administrating-target/visual-experience-composer-set-up.md).

![Opções de viewport](/help/main/c-experiences/c-visual-experience-composer/assets/viewports.png)

Clique nos ícones de zoom para ampliar ( ![ícone de Mais zoom](/help/main/assets/icons/ZoomIn.svg) ) ou reduzir ( ![ícone de Menos Zoom](/help/main/assets/icons/ZoomOut.svg) ).

Clicar em um elemento de página na tela **[!UICONTROL Design]** abre um menu com as opções disponíveis para esse tipo de elemento e mostra um caminho DOM na parte inferior da página para navegar pela estrutura da página.

O VEC agrupa suas ações em opções de menu para acelerar o trabalho:

![Menu de opções de VEC](/help/main/c-experiences/c-visual-experience-composer/assets/vec-options.png)

>[!NOTE]
>
>As opções disponíveis dependem do tipo de atividade e do elemento criado ou editado. Para obter mais informações sobre a edição de imagens e ofertas em uma atividade de **[!UICONTROL Teste A/B]**, consulte [Editar elementos usando a tela [!UICONTROL Design]](#design).

### Painel [!UICONTROL Propriedades]

O painel **[!UICONTROL Propriedades]** edita as propriedades do elemento selecionado, seja ele um elemento HTML ou um objeto específico para [!DNL Target], como uma recomendação ou uma oferta.

![Painel de propriedades](/help/main/c-experiences/c-visual-experience-composer/assets/properties-panel.png)

Os ícones na parte superior do painel editam o código HTML, excluem, duplicam ou ocultam o elemento. As alterações resultantes aparecem no painel **[!UICONTROL Modificações]**.

Para ampliar a tela **[!UICONTROL Design]**, recolha o painel **[!UICONTROL Propriedades]** com o ícone **[!UICONTROL Mostrar/Ocultar Propriedades]** ( ![ícone Propriedades](/help/main/assets/icons/Propertie.svg) ) à direita do painel. Clique no ícone novamente para exibir o painel.

## Editar elementos usando a tela [!UICONTROL Design] {#design}

Juntamente com os painéis **[!UICONTROL Componentes]**, **[!UICONTROL Modificações]** e **[!UICONTROL Propriedades]**, a tela **[!UICONTROL Design]** fornece as ferramentas para criar as experiências de uma atividade. As seções a seguir descrevem como editar imagens e texto.

Imagens e texto compartilham as seguintes partes do VEC em uma atividade de **[!UICONTROL Teste A/B]**:

* **[!UICONTROL Componentes] quadro**: insira os elementos listados na seção do painel [[!UICONTROL Componentes]](#components) selecionando componentes no quadro no lado esquerdo.
* **Ícones na parte superior do quadro**: Edite o HTML ( ![Ícone Inserir HTML](/help/main/assets/icons/Code.svg) ), duplique o elemento ( ![Ícone Duplicar](/help/main/assets/icons/Duplicate.svg) ), exclua-o ( ![Ícone Excluir](/help/main/assets/icons/Delete.svg) ) ou oculte-o ( ![Ícone Ocultar](/help/main/assets/icons/VisibilityOff.svg) ). Para obter mais informações sobre como editar o HTML, consulte [Editar HTML](#html).
* Painel **[!UICONTROL Propriedades]**: o painel no lado direito configura outras propriedades do elemento.

### Opções de imagem

Quando uma imagem é selecionada em uma atividade de **[!UICONTROL Teste A/B]**, o VEC é semelhante à seguinte ilustração:

![VEC com imagem selecionada](/help/main/c-experiences/c-visual-experience-composer/assets/vec-image.png)

O menu na parte superior da imagem faz o seguinte:

* Inserir um link ( ![ícone Inserir link](/help/main/assets/icons/Link.svg) ).
* Altere a imagem ( ![Ícone Escolher imagem](/help/main/assets/icons/Images.svg) ).
* Adicionar personalização ( ![Ícone Adicionar Personalization](/help/main/assets/icons/PersonalizationField.svg) ).
* Excluir a imagem ( ![Ícone Excluir](/help/main/assets/icons/Delete.svg) ).

As opções no quadro direito fazem o seguinte:

* Edite a classe CSS.
* Configure as propriedades da imagem (fonte, título, texto alternativo).
* Edite o URL do link.
* Configure o tamanho da imagem (altura e largura). Clique em **[!UICONTROL Mostrar Opções Avançadas]** para configurar o tamanho mínimo e máximo, a largura, a altura, o estouro e o ajuste do objeto.
* Configure a posição da imagem na página (absoluta, fixa, relativa, estática ou fixa).
* Configure o espaçamento do elemento, incluindo margem e preenchimento.
* Configure os efeitos do elemento (opacidade). Clique em **[!UICONTROL Mostrar opções avançadas]** para configurar os valores de sépia, escala de cinza, contraste, brilho e desfoque da imagem. A imagem também pode ser invertida ou girada.
* Configure os estilos em linha da imagem.

### Opções de texto

Quando o texto é selecionado em uma atividade de **[!UICONTROL Teste A/B]**, o VEC é semelhante à seguinte ilustração:

![VEC com texto selecionado](/help/main/c-experiences/c-visual-experience-composer/assets/vec-text.png)

Clique no ícone **[!UICONTROL Mostrar modificações]** ( ![ícone Mostrar modificações](/help/main/assets/icons/History.svg) ) para exibir as modificações na experiência.

O menu na parte superior do elemento de texto faz o seguinte:

* Configure as propriedades do texto (nível de cabeçalho, parágrafo, citação em bloco ou monoespaço).
* Selecione a cor do texto ( ![ícone Cor do Texto](/help/main/assets/icons/TextColor.svg) ).
* Configure os atributos do texto (negrito, itálico, sublinhado ou tachado) ( ![Ícone Escolher atributos de texto](/help/main/assets/icons/Text.svg) ).
* Configure o alinhamento do texto (esquerda, centro, direita ou justificado) ( ![Ícone de Alinhamento de Texto](/help/main/assets/icons/TextAlignCenter.svg) ).
* Inserir um link ( ![ícone Inserir link](/help/main/assets/icons/Link.svg) ).
* Substitua o conteúdo por uma oferta do HTML, [Fragmento de experiência](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) ou [Recomendação](/help/main/c-recommendations/recommendations-as-an-offer.md).
* Edite o HTML ( ![Ícone Inserir HTML](/help/main/assets/icons/Code.svg) ).
* Adicionar personalização ( ![Ícone Adicionar Personalization](/help/main/assets/icons/PersonalizationField.svg) ).
* Exclua o texto ( ![Ícone Excluir](/help/main/assets/icons/Delete.svg) ).

As opções no quadro direito fazem o seguinte:

* Edite a classe CSS.
* Configure a cor de fundo e a imagem do texto.
* Configure a tipografia do texto (estilo do cabeçalho, tamanho da fonte, peso da fonte, altura da linha, alinhamento, cor do texto e estilo do texto: negrito, itálico, sublinhado ou tachado).
* Configure listas, incluindo com marcadores, numeradas ou A, B, C.
* Escolha a cor da borda.
* Configure o tamanho da caixa de texto (altura e largura). Clique em **[!UICONTROL Mostrar Opções Avançadas]** para configurar o tamanho mínimo e máximo, a largura, a altura, o estouro e o ajuste do objeto.
* Configure a posição da caixa de texto na página (absoluta, fixa, relativa, estática ou fixa) e defina o número de pixels entre a parte superior, direita, inferior e esquerda.
* Configure o espaçamento do elemento, incluindo margem e preenchimento.
* Configure os efeitos do elemento (opacidade). Clique em **[!UICONTROL Mostrar opções avançadas]** para configurar os valores de sépia, escala de cinza, contraste, brilho e desfoque. O texto também pode ser invertido ou girado.
* Configure os estilos em linha.

## Editar HTML {#html}

O editor do HTML lida com código HTML e JavaScript personalizado, que pode ser editado e inserido.

As atividades de **[!UICONTROL A/B]** e **[!UICONTROL Direcionamento de Experiência]** oferecem formatação rich text para texto e HTML, como fonte, estilo de fonte, alinhamento de texto e outras opções padrão. Quando o HTML é modificado, a visualização de código e a visualização de edição avançada estão disponíveis.

As seguintes tags de HTML 5 podem ser aninhadas:

| Adicionar tag | Tags aninhadas permitidas |
| --- | --- |
| `<a>` | `<h1-h6>`, `<p>`, `<ul>`, `<ol>`, `<menu>`, `<div>`, `<figure>`, `<figcaption>` |
| `<ins>` | `<h1-h6>`, `<p>`, `<ul>`, `<ol>`, `<menu>` |
| `<del>` | `<ul>`, `<ol>`, `<menu>`, `<h1-h6>`, `<p>` |
| `<label>` | `<p>` |

## Navegar pelos elementos usando o caminho DOM {#dom-path}

Clicar em um elemento na página abre o menu de opções do VEC e mostra o caminho DOM correspondente na parte inferior da página.

![Caminho DOM](/help/main/c-experiences/c-visual-experience-composer/assets/dom-path-refresh.png)

Quando o caminho DOM não for exibido, clique no ícone **[!UICONTROL Mostrar DOM]** ( ![Mostrar ícone DOM](/help/main/assets/icons/LayersBringToFront.svg) ).

O caminho DOM mostra o tipo, a ID e a classe do elemento selecionado. Mover para cima ou para baixo no caminho seleciona o elemento pai, irmão ou filho necessário.

O recurso de caminho DOM também está disponível ao configurar o [rastreamento de cliques](/help/main/c-activities/r-success-metrics/click-tracking.md).

## Mais informações sobre a interface atualizada

* Notas de versão do [[!DNL Target Standard/Premium] 25.2.1 (17 de fevereiro de 2025)](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-2): Um resumo das principais alterações na interface do usuário do [!DNL Target] para **[!UICONTROL Atividades]**, **[!UICONTROL Recomendações]** e o **[!UICONTROL Visual Experience Composer]** (VEC).
* Notas de versão do [[!DNL Target Standard/Premium] 25.1.1 (9 de janeiro de 2025)](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1): Um resumo das principais alterações na interface do usuário do [!DNL Target] para a **[!UICONTROL Biblioteca de Ofertas]**.
* [Entenda a [!DNL Target] Interface do Usuário](/help/main/c-intro/understand-the-target-ui.md): uma breve visão geral para se familiarizar com o [!DNL Target], com links para informações mais detalhadas e instruções passo a passo.
* [[!UICONTROL Alterações no Visual Experience Composer]](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md): as diferenças entre as versões herdadas e atualizadas do VEC.
* [[!DNL Target] Perguntas frequentes sobre atualização da interface do usuário](/help/main/c-intro/updated-ui-faq.md): respostas a perguntas comuns sobre a nova interface do usuário [!DNL Target] e o **[!UICONTROL Visual Experience Composer]** (VEC), incluindo alterações de navegação, locais de recursos e a desativação da opção de versão temporária da interface do usuário.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-visual-experience-composer-viztarget-options.md}}
