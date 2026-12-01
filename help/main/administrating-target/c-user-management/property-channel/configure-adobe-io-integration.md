---
keywords: integração; funções; permissões do usuário; admin console
description: Saiba como conceder acesso às integrações existentes do Adobe I/O para todos os espaços de trabalho com a função desejada no Adobe Target.
title: Como conceder acesso ao Adobe I/O a espaços de trabalho e atribuir funções?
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
source-git-commit: 3c19f1871b617d86c6ba2ce7842db3aa6e03edab
workflow-type: tm+mt
source-wordcount: '648'
ht-degree: 50%
---
# Conceder acesso às integrações do Adobe I/O para espaços de trabalho e atribuir funções

[!UICONTROL Permissões empresariais] permite que [!DNL Target] clientes usem uma única organização, mas a dividam em espaços de trabalho para suas diferentes equipes ou fluxos de trabalho.

>[!NOTE]
>
>A funcionalidade Propriedades e permissões está disponível como parte da solução do [Target Premium](/help/main/c-intro/intro.md#premium). Não estão disponíveis no [!DNL Target Standard] sem uma licença do [!DNL Target Premium].

O recurso [!UICONTROL Permissões empresariais] facilita a escala eficaz de programas de otimização entre equipes. Embora o recurso estivesse disponível na [!DNL Target] interface do usuário, as APIs de administrador não tinham o suporte correspondente até a versão anterior em 2019. Na versão [!DNL Target] de fevereiro de 2019, a Adobe atualizou as APIs de administrador para que você possa usar a conta de integração para acessar todos os espaços de trabalho criados em sua organização. Portanto, enquanto as APIs de administrador estavam restritas apenas ao espaço de trabalho padrão, a atualização de fevereiro de 2019 concedeu acesso a todos os espaços de trabalho com acesso de [!UICONTROL Aprovador].

Com a versão [!DNL Target] de setembro de 2019, as [!DNL Target] [!UICONTROL Permissões empresariais] fornecem aos clientes os seguintes controles de acesso:

* É possível escolher os espaços de trabalho aos quais a integração pode ser aplicada
* Você pode aplicar uma função à integração do Adobe I/O: [!UICONTROL Aprovador], [!UICONTROL Editor] ou [!UICONTROL Observador].

Esta atualização oferece suporte para os seguintes casos de uso:

* Conceda acesso à integração do Adobe I/O a todos os espaços de trabalho com a função [!UICONTROL Observador] para fins de relatório, sem direitos para criar ou editar recursos.
* Conceda acesso à integração do Adobe I/O para selecionar espaços de trabalho com a função apropriada para permitir que uma equipe central faça alterações orientadas por API em apenas alguns espaços de trabalho.
* Permita que cada equipe que possui seu espaço de trabalho tenha sua própria integração sempre que estiver pronta para explorar APIs e escolher a função de acordo.
* Misture e associe qualquer cenário acima.

**Ação necessária**: os clientes que atualmente usam APIs para operações CRUD em recursos (atividades, públicos-alvos, ofertas e relatórios) em todos os espaços de trabalho precisam conceder acesso à integração do Adobe I/O existente à para todos os espaços de trabalho com a função desejada de acordo com o caso de uso. Você pode fazer isso selecionando cada [!DNL Target] [!UICONTROL Perfil de Produto] no [!DNL Adobe Admin Console] e adicionando as integrações na guia [!UICONTROL Integração]. Antes da versão de setembro, todas as integrações operavam usando o acesso de [!UICONTROL Aprovador], independentemente da escolha efetuada na lista suspensa [!UICONTROL Função do produto]. Agora você pode escolher a função desejada.

>[!NOTE]
>
>Se esta ação não for executada, após a versão de [!DNL Target] de setembro de 2019, os controles de acesso serão ativados e você observará o acesso somente ao espaço de trabalho padrão, se esta for a sua configuração atual. Não há reações adversas ao configurar integrações antecipadamente. Quanto antes você efetuar essa alteração, melhor. Dependendo do número de espaços de trabalho na organização, esse processo utiliza apenas alguns cliques para adicionar uma integração existente em espaços de trabalho com a função desejada.

**Para conceder acesso às integrações do Adobe I/O para espaços de trabalho e atribuir funções:**

1. Abra o **[Adobe Admin Console](https://adminconsole.adobe.com)**.

1. Clique na guia **[!UICONTROL Produtos]** e selecione o nome do produto desejado.

   ![Escolha o produto no Adobe Admin Console](/help/main/administrating-target/c-user-management/property-channel/assets/io-choose-product.png)

1. Selecione o espaço de trabalho desejado (Perfil do produto).

   ![Selecione o perfil do produto](/help/main/administrating-target/c-user-management/property-channel/assets/io-select-product-profile.png)

1. Clique na guia **[!UICONTROL Integrações]**.

   ![Guia Integrações](/help/main/administrating-target/c-user-management/property-channel/assets/integrations-tab.png)

1. (Condicional) Para adicionar uma nova integração, clique em **[!UICONTROL Adicionar integração]**, selecione a integração desejada e clique em **[!UICONTROL Salvar]**.

1. Na lista suspensa **[!UICONTROL Função do Produto]**, selecione a função desejada para esse espaço de trabalho:

   | Função | Descrição |
   |--- |--- |
   | Aprovador | Pode criar, editar, ativar ou parar atividades. |
   | Editor | Pode criar e editar atividades antes que elas entrem ao vivo, mas não pode aprovar a inicialização de uma atividade. |
   | Observador | Pode exibir atividades, mas não pode criá-las ou editá-las. |
   | Editor | Semelhante à função de Observador (pode exibir atividades, mas não pode criá-las ou editá-las). No entanto, a função Editor tem a permissão adicional para ativar atividades. |

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-configure-adobe-io-integration.md}}
