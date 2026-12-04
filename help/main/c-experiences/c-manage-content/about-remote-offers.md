---
keywords: oferta remota;conteúdo em cache;conteúdo dinâmico;tipo de url
description: Saiba como criar ofertas remotas que fornecem conteúdo hospedado fora do [!DNL Target] e como escolher entre ofertas remotas dinâmicas e em cache.
title: Criar ofertas remotas
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: 6a5283ee-c1fb-49f7-8e7f-c23ccde26ade
TQID: 'https://experienceleague.adobe.com/maKcis5ROOKMcc3-axxGv1qJIQzC6o-Qc-Cjl8clQ1I'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1278'
ht-degree: 6%
---
# Criar ofertas remotas {#create-remote-offers}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como criar ofertas remotas que fornecem conteúdo hospedado fora do [!DNL Target] e como escolher entre ofertas remotas dinâmicas e em cache.

>[!ENDSHADEBOX]

Uma oferta remota contém conteúdo hospedado fora de [!DNL Adobe Target]. [!DNL Target] faz referência a este conteúdo e o entrega aos sites. O conteúdo pode residir em um sistema de gerenciamento de conteúdo (CMS) ou em outro sistema, para facilidade de uso ou por motivos de segurança.

Exemplos de ofertas remotas incluem:

* Diferentes versões de vendas cruzadas
* Mensagens do carrinho de compras dinâmico
* Formulários
* Calculadoras
* Atualizações de taxa de juros
* E-mails
* Quiosques
* Assistentes de voz

>[!NOTE]
>
>As ofertas remotas podem ser criadas na página **[!UICONTROL Ofertas]** > **[!UICONTROL Ofertas de código]** ou no [Experience Composer baseado em formulário](/help/main/c-experiences/form-experience-composer.md). Eles não podem ser criados ou aplicados no **[!UICONTROL Visual Experience Composer]** (VEC), pois o conteúdo está inserido nos locais de solicitação [!DNL Target], que provavelmente não são apropriados para uma solicitação global [!DNL Target].

## Práticas recomendadas para usar ofertas remotas {#section_7718512D08E14121B6F6B8C38134F4BC}

As práticas recomendadas a seguir se aplicam a ofertas remotas em atividades do.

* As ofertas remotas são compatíveis com o:

  * Atividades A/B
  * Atividades do Direcionamento de experiência (XT)
  * Fluxos de trabalho baseados em formulário

* As ofertas remotas não são compatíveis com o:

  * [Recursos Premium](/help/main/c-intro/intro.md#premium): Automated Personalization (AP), Direcionamento automático e Recommendations
  * Multivariate Testing (MVT), que depende do VEC, e o VEC não é compatível com ofertas remotas

* Quando a oferta reside no mesmo domínio que as solicitações [!DNL Target], a opção **[!UICONTROL Em Cache no Site]** permite URLs relativas para o local da oferta. Quando a atividade muda dos servidores de preparo para a produção, o conteúdo permanece acessível sem uma alteração manual do URL.

* Para um teste que envolve dados gerados dinamicamente pelo servidor, a opção **[!UICONTROL Dinâmica no site]** pode ser a escolha certa.
* Para testar somente a aparência do conteúdo de oferta remota existente, use o **[!UICONTROL Visual Experience Composer]** para alterar a aparência do conteúdo retornado do sistema de gerenciamento de conteúdo.
* A [matriz de seleção de oferta remota](#reference_B23BEDD29DDD47709A7651AFD27E776B) ajuda a escolher o tipo de oferta mais adequado a um caso específico. Se tiver dúvidas, consulte o representante de conta.

## [!UICONTROL URLs Armazenadas em Cache] e [!UICONTROL Dinâmicas no Site] {#url-type}

O tipo de URL de uma oferta remota determina se o conteúdo é veiculado a partir de [!DNL Target] ou do sistema que o hospeda.

### URL [!UICONTROL Em Cache] No Site {#onsite-cached}

O conteúdo de uma oferta remota em cache é distribuído de [!DNL Target].

A cada duas horas, [!DNL Target] busca o conteúdo na URL remota e o armazena dentro de [!DNL Target]. Quando os visitantes carregam um site com uma experiência que inclui a oferta remota, o [!DNL Target] entrega a oferta.

As ofertas remotas em cache fornecem segurança aprimorada: um usuário conectado no [!DNL Target] não pode alterar o conteúdo. Alterar o conteúdo requer fazer logon no sistema de gerenciamento de conteúdo ou em outro sistema e alterá-lo lá.

Uma oferta remota em cache aceita um URL absoluto ou relativo.

### URL [!UICONTROL Dinâmica] no Site {#onsite-dynamic}

Uma oferta remota dinâmica é servida a partir do sistema de gerenciamento de conteúdo ou outro sistema, em vez de a partir de [!DNL Target].

Em vez do conteúdo que é armazenado em cache periodicamente e entregue por [!DNL Target] sempre que os visitantes carregam o site, uma oferta remota dinâmica chama o sistema que hospeda o conteúdo. Informações específicas podem ser passadas nessa chamada, para que a oferta retornada possa ser dinâmica ou diferente para cada usuário. Por exemplo, quando um usuário faz logon em um site de cartão de crédito com uma experiência que inclui uma oferta remota dinâmica, os parâmetros com as informações da conta do usuário podem ser passados para o URL. O site pode então fornecer informações específicas do usuário, como o saldo da conta.

Para adicionar uma ou mais solicitações [!DNL Target] ou parâmetros de solicitação, clique em **[!UICONTROL Adicionar Parâmetro]**.

### Como funcionam as ofertas dinâmicas remotas {#concept_CC2A969420B34364A9FA78C1CE251818}

As ofertas dinâmicas remotas usam a tecnologia de página dinâmica do site para transmitir valores para a oferta.

A oferta é executada após a renderização da página. Um iFrame invisível reúne os dados, copia os dados do quadro e os insere na página com os valores transmitidos.

![Diagrama das cinco etapas de uma oferta remota dinâmica entre o navegador do visitante, o site e o Target](assets/remote_offer_howitworks_2.png)

1. O navegador do visitante solicita uma página do servidor.
1. O navegador renderiza a página, incluindo as mboxes.
1. A chamada `mboxCreate` inclui os parâmetros necessários para renderizar o conteúdo dinâmico.
1. [!DNL Target] retorna uma URL com o local do conteúdo dinâmico e seus parâmetros e define um iFrame na área da mbox.
1. O navegador solicita o URL e renderiza o conteúdo na página.

### Matriz de seleção de oferta remota {#reference_B23BEDD29DDD47709A7651AFD27E776B}

A matriz de seleção de oferta remota ajuda a decidir qual tipo de oferta remota escolher: **[!UICONTROL No Site em Cache]** ou **[!UICONTROL No Site Dinâmico]**.

| Recurso | Em cache no local | Dinâmica no local |
|--- |--- |--- |
| Atualizado sempre que o usuário faz uma solicitação. | Não | Sim |
| Atualizações de conteúdo | Armazenado em cache a cada duas horas | Atualizado imediatamente após cada solicitação |
| Tempo de carregamento | Mais rápido | Mais lento devido ao processamento do pedido |
| JavaScript pode ser visto na página | Sim | Não, mas pode enviar via URL |
| As ofertas podem incluir JavaScript | Sim | Sim |
| URL de oferta | Absoluto ou relativo | Relativo |
| Computador solicitante | Servidores da Adobe | O computador do visitante, que carrega os cookies do visitante |

## Criar uma oferta remota a partir da página [!UICONTROL Ofertas de código] {#create-from-code-offers}

Uma oferta remota criada na página **[!UICONTROL Ofertas de código]** faz referência ao conteúdo hospedado em um CMS ou em outro sistema, para que o [!DNL Target] possa fornecer esse conteúdo em atividades.

1. Clique em **[!UICONTROL Ofertas]** e selecione a guia **[!UICONTROL Ofertas de código]**.
1. Clique em **[!UICONTROL Criar oferta]** > **[!UICONTROL Oferta remota]**.

   ![Caixa de diálogo Alterar Oferta de Redirecionamento com uma oferta de redirecionamento selecionada e o botão Adicionar](assets/remote_offer_2.png)

1. Na caixa de diálogo **[!UICONTROL Criar Oferta Remota]**, digite um nome descritivo para a oferta.

   Um nome descritivo ajuda os usuários a localizar a oferta rapidamente na biblioteca **[!UICONTROL Ofertas]**.

1. (Condicional) Para uma [[!DNL Target Premium] conta](/help/main/c-intro/intro.md#premium), selecione o [espaço de trabalho](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace).

1. Selecione o tipo de URL, **[!UICONTROL No Site Armazenado em Cache]** ou **[!UICONTROL No Site Dinâmico]**. Consulte [URLs dinâmicos no site e em cache](#url-type).

   ![Caixa de diálogo Alterar Oferta de Redirecionamento com uma oferta de redirecionamento selecionada e o botão Adicionar](assets/remote_offer_1.png)

1. Insira o URL remoto da oferta.

1. Clique em **[!UICONTROL Criar]**.

## Crie uma oferta remota no [!UICONTROL Experience Composer baseado em formulário] {#create-from-form-composer}

Uma oferta remota também pode ser criada enquanto uma atividade é criada no [Experience Composer baseado em formulário](/help/main/c-experiences/form-experience-composer.md), para usar o conteúdo hospedado diretamente em um local dessa atividade.

1. Ao criar a atividade, selecione o local para exibir a seção **[!UICONTROL Conteúdo]**.

1. Clique na lista suspensa **[!UICONTROL Conteúdo]**, clique no ícone **[!UICONTROL Mais Ações]** ( ![ícone Mais Ações](/help/main/assets/icons/MoreSmallList.svg) ) e clique em **[!UICONTROL Alterar Oferta Remota]**.

   ![Caixa de diálogo Alterar Oferta de Redirecionamento com uma oferta de redirecionamento selecionada e o botão Adicionar](assets/remote_offer_3.png)

1. Clique em **[!UICONTROL Criar oferta]** > **[!UICONTROL Oferta remota]**.

   ![Caixa de diálogo Alterar Oferta de Redirecionamento com uma oferta de redirecionamento selecionada e o botão Adicionar](assets/remote_offer_4.png)

1. Insira um nome descritivo para a oferta.

   Um nome descritivo ajuda os usuários a localizar a oferta rapidamente na biblioteca **[!UICONTROL Assets]**.

1. (Condicional) Para uma [[!DNL Target Premium] conta](/help/main/c-intro/intro.md#premium), selecione o [espaço de trabalho](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace).

1. Selecione o tipo de URL, **[!UICONTROL No Site Armazenado em Cache]** ou **[!UICONTROL No Site Dinâmico]**. Consulte [URLs dinâmicos no site e em cache](#url-type).

   ![Caixa de diálogo Alterar Oferta de Redirecionamento com uma oferta de redirecionamento selecionada e o botão Adicionar](assets/remote_offer_1.png)

1. Insira o URL remoto da oferta.

1. Clique em **[!UICONTROL Criar]**.

## Usar ofertas remotas em atividades {#use-remote-offers}

As ofertas remotas são aplicadas com o [[!UICONTROL Experience Composer baseado em formulário]](/help/main/c-experiences/form-experience-composer.md), uma interface não visual para criar experiências e ofertas. O compositor é útil em **[!UICONTROL atividades de Testes A/B]**, **[!UICONTROL Direcionamento de experiência]** (XT), **[!UICONTROL Automated Personalization]** (AP) e **[!UICONTROL Recommendations]** quando o **[!UICONTROL Visual Experience Composer]** não estiver disponível ou for prático, por exemplo, para criar experiências que usam ofertas remotas. As ofertas remotas não podem ser aplicadas no **[!UICONTROL Visual Experience Composer]** (VEC).

1. Crie ou edite uma atividade no **[!UICONTROL Experience Composer baseado em formulário]**.

   Consulte o [Experience Composer baseado em formulário](/help/main/c-experiences/form-experience-composer.md) para obter instruções detalhadas passo a passo.

1. Especifique o local e adicione os refinamentos de público necessários.

1. Clique na lista suspensa **[!UICONTROL Conteúdo]**, clique no ícone **[!UICONTROL Mais Ações]** ( ![ícone Mais Ações](/help/main/assets/icons/MoreSmallList.svg) ) e clique em **[!UICONTROL Alterar Oferta Remota]**.

   ![Caixa de diálogo Alterar Oferta de Redirecionamento com uma oferta de redirecionamento selecionada e o botão Adicionar](assets/remote_offer_3.png)

1. Selecione a oferta remota na caixa de diálogo **[!UICONTROL Alterar oferta remota]** e clique em **[!UICONTROL Adicionar]**.

1. Termine configurando a atividade.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-about-remote-offers.md}}
