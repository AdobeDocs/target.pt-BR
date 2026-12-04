---
keywords: oferta de redirecionamento;criar oferta de redirecionamento;adicionar oferta html;Passar todos os parâmetros de URL no redirecionamento
description: Saiba como criar ofertas de redirecionamento que enviam visitantes para uma página diferente e como aplicá-las em atividades.
title: Criar Ofertas de redirecionamento
feature: Experiences and Offers
role: User
level: Intermediate
exl-id: b7b960cb-5057-455b-8fab-86dd37343a04
TQID: 'https://experienceleague.adobe.com/-kFkgCCbzb34aNAxW-Q1CqmyK9rETL0qVMQeEP9JtrY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1076'
ht-degree: 1%
---
# Criar Ofertas de redirecionamento {#create-redirect-offers}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar ofertas de redirecionamento que enviam visitantes para uma página diferente e como aplicá-las em atividades.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>Consulte o consultor de implementação antes de iniciar testes que usam ofertas de redirecionamento.

Uma oferta de redirecionamento envia visitantes para uma página diferente em vez de alterar partes do conteúdo em uma página. Ela se adapta à comparação de duas páginas completamente diferentes, em que um teste A/B compara a página A com a página B. A atividade **[!UICONTROL Teste A/B]** tem duas experiências: uma aponta para a página A padrão e a outra usa uma oferta de redirecionamento para enviar o visitante para a página B.

A oferta de redirecionamento executa o código JavaScript que redireciona o navegador. O código usa o método `window.location.replace();`, de modo que a página a partir da qual o visitante é redirecionado não é armazenada no histórico do navegador. Portanto, os visitantes ainda podem usar o botão Voltar do navegador. Para passar o valor do referenciador da landing page, use uma oferta do HTML em vez de uma oferta de redirecionamento.

>[!NOTE]
>
>* As ofertas de redirecionamento podem ser criadas na página **[!UICONTROL Ofertas]** > **[!UICONTROL Ofertas de código]** ou no [Experience Composer baseado em formulário](/help/main/c-experiences/form-experience-composer.md). Eles não podem ser criados ou aplicados no **[!UICONTROL Visual Experience Composer]** (VEC), pois o conteúdo está inserido nos locais de solicitação [!DNL Target], que provavelmente não são apropriados para uma solicitação global [!DNL Target].
>
>* Ofertas de redirecionamento não podem ser usadas em mboxes AJAX (`mboxUpdate`).
>
>* As ofertas de redirecionamento nas atividades que usam o [**[!UICONTROL Analytics como fonte de relatórios]**](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) exigem uma implementação que atenda aos requisitos mínimos, e outras informações importantes se aplicam. Consulte [Ofertas de redirecionamento - Perguntas frequentes sobre o A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md).
>
>* Para configurar uma experiência com redirecionamento, consulte [Redirecionar para uma URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md#redirect-to-url).


## URL de redirecionamento e opções {#redirect-url-and-options}

O URL e as opções de uma oferta de redirecionamento definem para onde os visitantes são enviados e quais informações são passadas para a página de destino. Ambos os procedimentos de criação nesta página os usam.

O URL de redirecionamento deve ser um URL absoluto.

>[!NOTE]
>
>Uma oferta de redirecionamento causa um loop infinito se o URL de redirecionamento também qualificar o visitante para a mesma atividade. Para evitar o loop, adicione um parâmetro de consulta à URL de redirecionamento (por exemplo, `?redirect=true`) e verifique no público-alvo da atividade ou na regra de modelo se esse parâmetro não está presente. O visitante não se requalifica para a atividade após o redirecionamento.

As seguintes opções personalizam uma oferta de redirecionamento:

* **[!UICONTROL Incluir todos os parâmetros de URL]:** Propaga todos os parâmetros de URL presentes na página anterior para a página redirecionada.

  Por exemplo, o redirecionamento de uma página masculina para uma página de categoria masculina pode manter os parâmetros dinâmicos do URL, que rastreia se os visitantes chegaram ao site por email, banner publicitário, pesquisa de anúncio ou organicamente. Com esta opção habilitada, a oferta de redirecionamento na página `https://www.mycompany.com/mens.html?emailId=123` automaticamente se torna `https://www.mycompany.com/mensShirts.html?emailId=123` quando apenas `https://www.mycompany.com/mensShirts.html` foi inserido na caixa de URL.

* **[!UICONTROL Passar ID de sessão da mbox]:** Inclui o `sessionId` automaticamente no redirecionamento. Essa opção é necessária para redirecionar para um domínio diferente, mas somente ao testar cliques de um email ou cliques de um domínio para outro. O `sessionId` corresponde ao cookie do visitante, portanto, o visitante continua a ser monitorado e o conteúdo correto é exibido.

  Com a configuração de cookies próprios e de terceiros, a ID de sessão da mbox não precisa ser passada ao atravessar domínios. A ID persiste no cookie de terceiros, portanto, não é necessária no URL.

## Criar uma oferta de redirecionamento a partir da página [!UICONTROL Ofertas de código] {#create-from-code-offers}

Uma oferta de redirecionamento criada na página **[!UICONTROL Ofertas de código]** envia os visitantes para uma página diferente, por exemplo, para comparar duas páginas completamente diferentes em um teste A/B.

1. Clique em **[!UICONTROL Ofertas]** e selecione a guia **[!UICONTROL Ofertas de código]**.

1. Clique em **[!UICONTROL Criar oferta]** > **[!UICONTROL Redirecionar oferta]**.

   ![Guia Ofertas de código da página Ofertas com o menu Criar oferta aberto e Oferta de redirecionamento realçada](assets/offer_redirect_1.png)

1. Insira um nome descritivo para a oferta.

   Um nome descritivo ajuda os usuários a localizar a oferta rapidamente na biblioteca **[!UICONTROL Assets]**.

1. (Condicional) Para uma [[!DNL Target Premium] conta](/help/main/c-intro/intro.md#premium), selecione o [espaço de trabalho](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace).

1. Insira o URL absoluto do conteúdo ou destino para o qual redirecionar.

1. Selecione as opções para personalizar a oferta de redirecionamento. Consulte [Opções e URL de redirecionamento](#redirect-url-and-options).

   ![Caixa de diálogo Criar Oferta de Redirecionamento com os campos Nome, Workspace e URL de Redirecionamento e com as opções Incluir todos os parâmetros de URL e Passar ID de sessão da mbox destacadas](assets/offer_redirect_2.png)

1. Clique em **[!UICONTROL Criar]**.

## Crie uma oferta de redirecionamento no [!UICONTROL Experience Composer baseado em formulário] {#create-from-form-composer}

Uma oferta de redirecionamento também pode ser criada enquanto uma atividade é criada no [Experience Composer baseado em formulário](/help/main/c-experiences/form-experience-composer.md), para enviar os visitantes de um local nessa atividade para uma página diferente.

1. Ao criar a atividade, selecione o local para exibir a seção **[!UICONTROL Conteúdo]**.

1. Clique na lista suspensa **[!UICONTROL Conteúdo]**, clique no ícone **[!UICONTROL Mais Ações]** ( ![ícone Mais Ações](/help/main/assets/icons/MoreSmallList.svg) ) e clique em **[!UICONTROL Alterar Oferta de Redirecionamento]**.

   ![Menu Conteúdo de um local no Experience Composer baseado em formulário com oferta de redirecionamento de alteração realçado](assets/offer_redirect_3.png)

1. Clique em **[!UICONTROL Criar oferta]** > **[!UICONTROL Redirecionar oferta]**.

   ![Caixa de diálogo Alterar Oferta de Redirecionamento com o menu Criar Oferta aberto e Oferta de Redirecionamento realçada](assets/offer_redirect_4.png)

1. Insira um nome descritivo para a oferta.

   Um nome descritivo ajuda os usuários a localizar a oferta rapidamente na biblioteca **[!UICONTROL Assets]**.

1. Insira o URL absoluto do conteúdo ou destino para o qual redirecionar.

1. Selecione as opções para personalizar a oferta de redirecionamento. Consulte [Opções e URL de redirecionamento](#redirect-url-and-options).

   ![Caixa de diálogo Criar Oferta de Redirecionamento com os campos Nome, Workspace e URL de Redirecionamento e com as opções Incluir todos os parâmetros de URL e Passar ID de sessão da mbox destacadas](assets/offer_redirect_2.png)

1. Clique em **[!UICONTROL Criar]**.

## Usar ofertas de redirecionamento em atividades {#use-redirect-offers}

As ofertas de redirecionamento são aplicadas com o [[!UICONTROL Experience Composer baseado em formulário]](/help/main/c-experiences/form-experience-composer.md), uma interface não visual para criar experiências e ofertas. O compositor é útil em **[!UICONTROL atividades de Testes A/B]**, **[!UICONTROL Direcionamento de experiência]** (XT), **[!UICONTROL Automated Personalization]** (AP) e **[!UICONTROL Recommendations]** quando o **[!UICONTROL Visual Experience Composer]** não estiver disponível ou for prático, por exemplo, para criar experiências que usam ofertas de redirecionamento. As ofertas de redirecionamento não podem ser aplicadas no **[!UICONTROL Visual Experience Composer]** (VEC).

1. Crie ou edite uma atividade no **[!UICONTROL Experience Composer baseado em formulário]**.

   Consulte o [Experience Composer baseado em formulário](/help/main/c-experiences/form-experience-composer.md) para obter instruções detalhadas passo a passo.

1. Especifique o local e adicione os refinamentos de público necessários.

1. Clique na lista suspensa **[!UICONTROL Conteúdo]**, clique no ícone **[!UICONTROL Mais Ações]** ( ![ícone Mais Ações](/help/main/assets/icons/MoreSmallList.svg) ) e clique em **[!UICONTROL Alterar Oferta de Redirecionamento]**.

   ![Menu Conteúdo de um local no Experience Composer baseado em formulário com oferta de redirecionamento de alteração realçado](assets/offer_redirect_3.png)

1. Select a oferta de redirecionamento na caixa de diálogo **[!UICONTROL Alterar Oferta de Redirecionamento]** e clique em **[!UICONTROL Adicionar]**.

   ![Caixa de diálogo Alterar Oferta de Redirecionamento com uma oferta de redirecionamento selecionada e o botão Adicionar](assets/offer_redirect_5.png)

1. Termine configurando a atividade.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-offer-redirect.md}}
