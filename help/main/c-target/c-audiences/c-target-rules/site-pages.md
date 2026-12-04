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
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '930'
ht-degree: 19%
---
# Páginas do site

Você pode direcionar os visitantes usando o [!DNL Adobe Target] que acessam uma página específica no seu site.

1. Na interface [!DNL Target], clique em **[!UICONTROL Públicos-alvo]** > **[!UICONTROL Criar público]**.
1. Nomeie o público-alvo e adicione uma descrição opcional.
1. Arraste e solte **[!UICONTROL Páginas do Site]** no painel do construtor de público-alvo.

   ![Público-alvo de Páginas do site](assets/target_site_pages.png)

1. Clique na lista suspensa **[!UICONTROL Selecionar]**, selecione uma das opções a seguir e configure a regra conforme desejado.

   As opções e os avaliadores disponíveis nas listas suspensas subsequentes na regra variam de acordo com a opção escolhida. A ilustração a seguir mostra as opções disponíveis se você escolher **[!UICONTROL Página atual]**:

   ![Página Atual](assets/current-page.png)

   As opções a seguir estão disponíveis na lista suspensa inicial quando você escolhe **[!UICONTROL Selecionar]**.

   * **[!UICONTROL Página Atual]:** A página que o usuário está visualizando.

     As seguintes opções estarão disponíveis na segunda lista suspensa se você escolher essa opção:

     * **[!UICONTROL URL]** (Para obter mais informações sobre como [!DNL Target] avalia URLs, consulte [Perguntas frequentes sobre direcionamentos e público-alvo](/help/main/c-target/c-troubleshooting-targets-and-audiences/troubleshooting-targets-and-audiences.md).)
     * **[!UICONTROL Domínio]**
     * **[!UICONTROL Consulta]**
     * **[!UICONTROL Subdomínio]**
     * **[!UICONTROL Domínio de nível superior]**
     * **[!UICONTROL Caminho]**
     * **[!UICONTROL Fragmento de hash (#)]**

   * **[!UICONTROL Página anterior]:** a página que o usuário visualizou antes de clicar na página atual. O usuário deve clicar em da página anterior para a página atual para que a página seja rastreada. A página anterior não é rastreada se o usuário digitar um novo URL no navegador. O conteúdo atual dessa página depende do design do seu site. Por exemplo, se a página atual exibir informações sobre um produto específico, a página anterior pode ser uma página de categoria em que o visitante seleciona o item específico. Por exemplo, uma página que exibe várias câmeras de um determinado tipo ou pode ser a página inicial que leva à página final.

     As seguintes opções estarão disponíveis na segunda lista suspensa se você escolher essa opção:

     * **[!UICONTROL URL]** (Para obter mais informações sobre como o Target avalia URLs, consulte [Perguntas frequentes sobre direcionamentos e público-alvo](/help/main/c-target/c-troubleshooting-targets-and-audiences/troubleshooting-targets-and-audiences.md).)
     * **[!UICONTROL Domínio]**
     * **[!UICONTROL Consulta]**
     * **[!UICONTROL Subdomínio]**
     * **[!UICONTROL Domínio de nível superior]**
     * **[!UICONTROL Caminho]**

   * **[!UICONTROL Página de aterrissagem]:** A página de aterrissagem é a primeira página que o visitante vê ao acessar seu site. Por exemplo, se o visitante clica em um link no Google, que leva a uma página da categoria, a página da categoria é a página de aterrissagem. Se o link leva para sua home page, a home page é a página de aterrissagem. A página de aterrissagem é lembrada para a sessão do visitante. É possível direcionar mais profundo no site baseado em que a página de aterrissagem do visitante estava nessa sessão.

     As seguintes opções estarão disponíveis na segunda lista suspensa se você escolher essa opção:

     * **[!UICONTROL URL]** (Para obter mais informações sobre como o Target avalia URLs, consulte [Perguntas frequentes sobre direcionamentos e público-alvo](/help/main/c-target/c-troubleshooting-targets-and-audiences/troubleshooting-targets-and-audiences.md).)
     * **[!UICONTROL Domínio]**
     * **[!UICONTROL Consulta]**
     * **[!UICONTROL Subdomínio]**
     * **[!UICONTROL Domínio de nível superior]**
     * **[!UICONTROL Caminho]**
     * **[!UICONTROL Fragmento de hash (#)]**

     >[!NOTE]
     >
     >O objeto `landing.url` é redefinido em uma alteração de subdomínio ou em uma substituição do URL direto.

   * **[!UICONTROL Cabeçalho HTTP]:** Esta opção avalia as informações no cabeçalho HTTP da solicitação [!DNL Target]. Por exemplo, se o cabeçalho HTTP contiver informações de idioma, você poderá criar uma regra que contenha a condição `Accept-Language: es` para direcionar visitantes que acessam a página em espanhol.

     As seguintes opções estarão disponíveis na segunda lista suspensa se você escolher essa opção:

     * **[!UICONTROL Aceitar]**
     * **[!UICONTROL Aceitar-Charset]**
     * **[!UICONTROL Aceitar-Codificação]**
     * **[!UICONTROL Accept-Language]**
     * **[!UICONTROL Autorização]**
     * **[!UICONTROL Controle de Cache]**
     * **[!UICONTROL Conexão]**
     * **[!UICONTROL Comprimento-do-Conteúdo]**
     * **[!UICONTROL Content-MDS]**
     * **[!UICONTROL Tipo de conteúdo]**
     * **[!UICONTROL Data]**
     * **[!UICONTROL Esperar]**
     * **[!UICONTROL De]**
     * **[!UICONTROL Host]**
     * **[!UICONTROL Se-Corresponder]**
     * **[!UICONTROL Se-Modificado-Desde]**
     * **[!UICONTROL Se-Nenhum-Corresponder]**
     * **[!UICONTROL Se-Intervalo]**
     * **[!UICONTROL Se-Não-Modificado-Desde]**
     * **[!UICONTROL Máx-Encaminhamentos]**
     * **[!UICONTROL Pragma]**
     * **[!UICONTROL Autorização-Proxy]**
     * **[!UICONTROL Intervalo]**
     * **[!UICONTROL Referenciador]**
     * **[!UICONTROL TE]**
     * **[!UICONTROL Atualizar]**
     * **[!UICONTROL User-Agent]**
     * **[!UICONTROL Via]**
     * **[!UICONTROL Aviso]**

   Se você escolheu **[!UICONTROL Página Atual]**, **[!UICONTROL Página Anterior]** ou **[!UICONTROL Página de Aterrissagem]**, as opções **[!UICONTROL Domínio]** e **[!UICONTROL Consulta]** estão disponíveis. Considere o seguinte ao escolher essas opções:

   * **Domínio:** o domínio completo da página. Ao especificar um domínio, a prática recomendada é usar &quot;contém&quot;. Por exemplo, &quot;Domínio igual a facebook.com&quot; não aceita `m.facebook.com` ou `www.facebook.com`. &quot;Domínio contém facebook.com&quot; aceita qualquer variante de facebook.com.
   * **Consulta:** o conteúdo da URL após o primeiro ponto de interrogação (?).

     `foo.html?e0a72cb2a2c7`

1. (Opcional) Configure regras adicionais para o público-alvo.
1. Clique em **[!UICONTROL Concluído]**.

É possível criar públicos-alvo de páginas do site usando seu próprio &quot;parâmetro de consulta definido pelo usuário&quot; ou &quot;cabeçalho definido pelo usuário&quot;.

Use um:

* Consultar parâmetro se a regra selecionada pelo usuário for **[!UICONTROL Página Atual]**, **[!UICONTROL Página de Aterrissagem]** ou **[!UICONTROL Página Anterior]**
* Cabeçalho se a regra selecionada pelo usuário for um cabeçalho HTTP

## Solução de problemas {#ts}

* Para que os públicos-alvo da página de aterrissagem funcionem corretamente, as solicitações devem ter o parâmetro `mboxReferrer` definido (para a API de entrega, o parâmetro `context.address.referringUrl`) que a biblioteca at.js de JavaScript coleta da página usando o atributo `document.referrer`. Este atributo `HTMLDocument` retorna o URI da página pela qual o usuário navegou. O valor desse atributo é uma string vazia quando o usuário navega diretamente para a página (não por meio de um link, mas, por exemplo, por meio de um marcador).

  Se esse comportamento não corresponder aos seus requisitos, considere executar uma das seguintes ações:

  * Passe [parâmetros de mbox](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=pt-BR){target=_blank} para [!DNL Target] para serem usados para fins de direcionamento.
  * Use uma [atividade de Teste A/B](/help/main/c-activities/t-test-ab/test-ab.md) em vez de uma atividade de página de aterrissagem. As atividades de Teste A/B não alternam experiências para o mesmo visitante.
  * Em vez disso, use um [perfil de visitante](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md).

* Ao usar avaliadores &quot;inicia/termina com&quot; em cadeias de caracteres que contêm vírgulas, essas cadeias de caracteres são avaliadas como uma matriz de valores, na qual cada valor separado por vírgula é avaliado. Por exemplo, se você tiver o valor de um cabeçalho: `Accept-Language: en,zh;q=0.9,en-IN;q=0.8,zh-CN;q=0.7` ele se qualifica para condições como:
  * começa com zh,
  * começa com en,
  * termina com 0,7,
  * termina com 0,8.

## Vídeo de treinamento: Criação de públicos-alvo

Este vídeo inclui as informações sobre o uso das categorias de público-alvo.

* Criar públicos-alvo
* Definir categorias de públicos-alvo

>[!VIDEO](https://video.tv.adobe.com/v/3507774?captions=por_br)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-site-pages.md}}
