---
keywords: páginas do site;páginas do site do target;direcionamento;página atual;página atual do target;página anterior;página anterior do target;página de aterrissagem;página de aterrissagem do target;cabeçalho http
description: Saiba como direcionar visitantes usando o [!DNL Adobe Target] que estão em uma página específica do site.
title: Posso definir visitantes como alvo com base nas páginas do site?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 4c770b7b-775f-4483-aced-43f18a9a68c1
TQID: https://experienceleague.adobe.com/ROMKabnbH3yE-W61IQk9CtNpKMg7zA6-qdxu272EVOI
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
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '967'
ht-degree: 9%
---
# Páginas do site {#site-pages}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como direcionar visitantes em um público com base na página exibida, na página de onde eles vieram, na página em que eles chegaram ou no cabeçalho HTTP da solicitação.

>[!ENDSHADEBOX]

A categoria [!UICONTROL Páginas do Site] do construtor de público-alvo destina-se aos visitantes que usam [!DNL Adobe Target] e acessam uma página específica em um site.

## Criar um público-alvo direcionado às páginas do site {#create}

Crie o público-alvo para direcionar os visitantes com base nas páginas visitadas ou nas informações no cabeçalho HTTP da solicitação.

1. Na interface [!DNL Target], clique em **[!UICONTROL Públicos-alvo]** > **[!UICONTROL Criar público]**.

1. Nomeie o público-alvo e adicione uma descrição opcional.

1. Arraste e solte **[!UICONTROL Páginas do Site]** no painel do construtor de público-alvo.

   ![Público-alvo de Páginas do site](assets/target_site_pages.png)

1. Clique na lista suspensa **[!UICONTROL Select]**, selecione uma das opções descritas em [Opções de página do site](#site-page-options) e configure a regra conforme desejado.

   As opções e os avaliadores disponíveis nas listas suspensas subsequentes da regra variam de acordo com a opção selecionada. A ilustração a seguir mostra as opções disponíveis se a **[!UICONTROL Página atual]** for escolhida:

   ![Página Atual](assets/current-page.png)

1. (Opcional) Configure regras adicionais para o público-alvo.

1. Clique em **[!UICONTROL Concluído]**.

## Opções da página do site {#site-page-options}

As opções a seguir estão disponíveis na lista suspensa inicial quando **[!UICONTROL Select]** é escolhido.

| Opção | Metas | Opções na segunda lista suspensa |
| --- | --- | --- |
| **[!UICONTROL Página Atual]** | A página que o usuário está visualizando. | **[!UICONTROL URL]**, **[!UICONTROL Domínio]**, **[!UICONTROL Consulta]**, **[!UICONTROL Subdomínio]**, **[!UICONTROL Domínio de Nível Superior]**, **[!UICONTROL Caminho]**, **[!UICONTROL Fragmento de hash (#)]** |
| **[!UICONTROL Página anterior]** | A página que o usuário estava visualizando antes de clicar na página atual. | **[!UICONTROL URL]**, **[!UICONTROL Domínio]**, **[!UICONTROL Consulta]**, **[!UICONTROL Subdomínio]**, **[!UICONTROL Domínio de Nível Superior]**, **[!UICONTROL Caminho]** |
| **[!UICONTROL Página de aterrissagem]** | A primeira página que o visitante vê ao acessar o site. | **[!UICONTROL URL]**, **[!UICONTROL Domínio]**, **[!UICONTROL Consulta]**, **[!UICONTROL Subdomínio]**, **[!UICONTROL Domínio de Nível Superior]**, **[!UICONTROL Caminho]**, **[!UICONTROL Fragmento de hash (#)]** |
| **[!UICONTROL Cabeçalho HTTP]** | As informações no cabeçalho HTTP da solicitação [!DNL Target]. | Os cabeçalhos HTTP listados em [Cabeçalho HTTP](#http-header) |

Para obter mais informações sobre como [!DNL Target] avalia URLs, consulte [Perguntas frequentes sobre direcionamentos e público-alvo](/help/main/c-target/c-troubleshooting-targets-and-audiences/troubleshooting-targets-and-audiences.md).

### Página anterior {#previous-page}

O usuário deve clicar em da página anterior para a página atual para que a página seja rastreada. A página anterior não é rastreada se o usuário digitar um novo URL no navegador. O conteúdo real desta página depende do design do site. Por exemplo, se a página atual exibir informações sobre um produto específico, a página anterior poderá ser uma página de categoria em que o visitante seleciona o item específico (por exemplo, uma página que exibe várias câmeras de um determinado tipo), ou poderá ser a página inicial que leva à página final.

### Página de destino {#landing-page}

A landing page é a primeira página que o visitante vê ao acessar o site. Por exemplo, se o visitante clica em um link no Google, que leva a uma página da categoria, a página da categoria é a página de aterrissagem. Se o link abrir a home page, ela será a landing page. A página de aterrissagem é lembrada pela sessão do visitante, portanto, o direcionamento mais profundo no site pode ser baseado na página de aterrissagem do visitante nesta sessão.

>[!NOTE]
>
>O objeto `landing.url` é redefinido em uma alteração de subdomínio ou em uma substituição do URL direto.

### Cabeçalho HTTP {#http-header}

Esta opção avalia as informações no cabeçalho HTTP da solicitação [!DNL Target]. Por exemplo, se o cabeçalho HTTP contiver informações de idioma, uma regra que contém a condição `Accept-Language: es` será direcionada a visitantes que acessam a página em espanhol.

+++ Cabeçalhos HTTP disponíveis

**[!UICONTROL Aceitar]**, **[!UICONTROL Aceitar-Conjunto de Caracteres]**, **[!UICONTROL Aceitar-Codificação]**, **[!UICONTROL Aceitar-Idioma]**, **[!UICONTROL Autorização]**, **[!UICONTROL Controle de Cache]**, **[!UICONTROL Conexão]**, **[!UICONTROL Comprimento-Conteúdo]**, **[!UICONTROL MDS-Conteúdo]**, **[!UICONTROL Tipo-Conteúdo]**, **[!UICONTROL Data]**, **[!UICONTROL Esperar]**, **[!UICONTROL De]**, **[!UICONTROL Host]**, **[!UICONTROL Se-Corresponder]**, **[!UICONTROL Se-Modificado-Desde]**, **[!UICONTROL Se-Nenhum-Corresponder]**, **[!UICONTROL Se-Intervalo]**, **[!UICONTROL Se-Não-Modificado-Desde]**, **[!UICONTROL Máx-Encaminhamentos]**, **[!UICONTROL Pragma]**, **[!UICONTROL Autorização-Proxy]**, **[!UICONTROL Intervalo]**, **[!UICONTROL Referenciador]**, **[!UICONTROL TE]**, **[!UICONTROL Atualização]**, **[!UICONTROL Agente-Usuário]**, **[!UICONTROL Via]** e **[!UICONTROL Aviso]**

+++

### Domínio e consulta {#domain-query}

Se a **[!UICONTROL Página Atual]**, a **[!UICONTROL Página Anterior]** ou a **[!UICONTROL Página de Aterrissagem]** for escolhida, as opções **[!UICONTROL Domínio]** e **[!UICONTROL Consulta]** estarão disponíveis. Considere o seguinte ao escolher essas opções:

* **Domínio:** o domínio completo da página. Ao especificar um domínio, a prática recomendada é usar &quot;contém&quot;. Por exemplo, &quot;Domínio igual a facebook.com&quot; não aceita `m.facebook.com` ou `www.facebook.com`. &quot;Domínio contém facebook.com&quot; aceita qualquer variante de facebook.com.
* **Consulta:** o conteúdo da URL após o primeiro ponto de interrogação (?).

  `foo.html?e0a72cb2a2c7`

### Parâmetros e cabeçalhos de consulta definidos pelo usuário {#user-defined}

Públicos de páginas do site também podem ser criados usando um &quot;parâmetro de consulta definido pelo usuário&quot; ou um &quot;cabeçalho definido pelo usuário&quot;. Use um:

* Consultar parâmetro se a regra selecionada pelo usuário for **[!UICONTROL Página Atual]**, **[!UICONTROL Página de Aterrissagem]** ou **[!UICONTROL Página Anterior]**
* Cabeçalho se a regra selecionada pelo usuário for um cabeçalho HTTP

## Solução de problemas {#ts}

* Para que os públicos-alvo da página de aterrissagem funcionem corretamente, as solicitações devem ter o parâmetro `mboxReferrer` definido (para a API de Entrega, o parâmetro `context.address.referringUrl`) que a biblioteca at.js de JavaScript obtém da página usando o atributo `document.referrer`. Este atributo `HTMLDocument` retorna o URI da página pela qual o usuário navegou. O valor desse atributo é uma string vazia quando o usuário navega diretamente para a página (não por meio de um link, mas, por exemplo, por meio de um marcador).

  Se esse comportamento não corresponder aos requisitos, considere executar uma das seguintes ações:

  * Passe [parâmetros de mbox](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=pt-BR){target=_blank} para [!DNL Target] para serem usados para fins de direcionamento.
  * Use uma [atividade de Teste A/B](/help/main/c-activities/t-test-ab/test-ab.md) em vez de uma atividade de página de aterrissagem. As atividades de Teste A/B não alternam experiências para o mesmo visitante.
  * Em vez disso, use um [perfil de visitante](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md).

* Ao usar avaliadores &quot;inicia/termina com&quot; em cadeias de caracteres que contêm vírgulas, essas cadeias de caracteres são avaliadas como uma matriz de valores, na qual cada valor separado por uma vírgula é avaliado. Por exemplo, o valor `Accept-Language: en,zh;q=0.9,en-IN;q=0.8,zh-CN;q=0.7` para um cabeçalho se qualifica para condições como:

  * começa com zh,
  * começa com en,
  * termina com 0,7,
  * termina com 0,8.

## Vídeo de treinamento {#training-video}

+++ Criação de públicos-alvo

Este vídeo inclui informações sobre o uso de categorias de público-alvo:

* Criar públicos-alvo
* Definir categorias de públicos-alvo

>[!VIDEO](https://video.tv.adobe.com/v/3507774?captions=por_br)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-site-pages.md}}
