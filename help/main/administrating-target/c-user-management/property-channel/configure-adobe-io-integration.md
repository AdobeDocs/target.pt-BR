---
keywords: integração; funções; permissões do usuário; admin console
description: Saiba como conceder acesso às integrações existentes do Adobe I/O para todos os espaços de trabalho com a função desejada no Adobe Target.
title: Conceder acesso às integrações do Adobe I/O para espaços de trabalho e atribuir funções
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=pt-BR#premium newtab=true" tooltip="Consulte o que está incluído no Target Premium."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 62f6399f-c590-470c-ac3b-e0c84db63112
TQID: 'https://experienceleague.adobe.com/8WUCeb4ztjDdWUEtawLYeC-4FDgn1SiGarmS1hqGNgI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '397'
ht-degree: 16%
---
# Conceder acesso às integrações do Adobe I/O para espaços de trabalho e atribuir funções {#grant-io-access}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como conceder acesso às integrações existentes do Adobe I/O para os espaços de trabalho de uma organização e atribuir a elas uma função no [!DNL Target Premium].

>[!ENDSHADEBOX]

**[!UICONTROL Permissões empresariais]** permite que [!DNL Target] clientes usem uma única organização, mas a dividam em espaços de trabalho para suas diferentes equipes ou fluxos de trabalho. O recurso facilita a escala eficaz de programas de otimização em equipes.

>[!NOTE]
>
>A funcionalidade Propriedades e permissões está disponível como parte da solução do [Target Premium](/help/main/c-intro/intro.md#premium). Não estão disponíveis no [!DNL Target Standard] sem uma licença do [!DNL Target Premium].

## Ação necessária {#action-needed}

Atualmente, os clientes que usam APIs para operações CRUD em recursos (atividades, públicos, ofertas e relatórios) em todos os espaços de trabalho precisam conceder acesso à integração do Adobe I/O existente à para todos os espaços de trabalho com a função desejada, de acordo com o caso de uso. Para fazer isso, selecione cada [!DNL Target] **[!UICONTROL Perfil de Produto]** no [!DNL Adobe Admin Console] e adicione as integrações na guia **[!UICONTROL Integração]**. Antes da versão de setembro, todas as integrações operavam com acesso de **[!UICONTROL Aprovador]**, independentemente da escolha feita na lista suspensa **[!UICONTROL Função do produto]**. A função desejada agora pode ser escolhida.

>[!NOTE]
>
>Se esta ação não for executada, após a versão de [!DNL Target] de setembro de 2019, os controles de acesso serão ativados e o acesso será limitado ao espaço de trabalho padrão, se esta for a configuração atual da organização. Não há reações adversas ao configurar integrações antecipadamente. Portanto, quanto mais cedo essa alteração for feita, melhor. Dependendo do número de espaços de trabalho na organização, esse processo utiliza apenas alguns cliques para adicionar uma integração existente em espaços de trabalho com a função desejada.

## Conceder acesso e atribuir funções {#grant-access}

1. Abra o **[Adobe Admin Console](https://adminconsole.adobe.com)**.

1. Clique na guia **[!UICONTROL Produtos]** e selecione o nome do produto desejado.

   ![Escolha o produto no Adobe Admin Console](/help/main/administrating-target/c-user-management/property-channel/assets/io-choose-product.png)

1. Selecione o espaço de trabalho desejado (Perfil do produto).

   ![Selecione o perfil do produto](/help/main/administrating-target/c-user-management/property-channel/assets/io-select-product-profile.png)

1. Clique na guia **[!UICONTROL Integrações]**.

1. (Condicional) Para adicionar uma nova integração, clique em **[!UICONTROL Adicionar integração]**, selecione a integração desejada e clique em **[!UICONTROL Salvar]**.

1. Na lista suspensa **[!UICONTROL Função do Produto]**, selecione a função desejada para esse espaço de trabalho. Para obter a descrição de cada função, consulte [Termos e definições](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms).

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-configure-adobe-io-integration.md}}
