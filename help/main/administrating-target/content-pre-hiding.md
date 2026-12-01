---
keywords: cintilação,pré-ocultação,pré-ocultação,personalização,implementação,anti-cintilação,VEC,visual experience composer
description: Saiba como a pré-ocultação de conteúdo reduz a cintilação ao ocultar apenas as regiões que a personalização ativa do Adobe Target mudará, usando uma configuração no nível da conta, uma biblioteca de páginas leve e controles por atividade.
title: Pré-ocultação de conteúdo para experiências personalizadas
feature: Administration & Configuration
role: Admin
level: Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 97bd22453250c6025600854059d3d948781c4c63
workflow-type: tm+mt
source-wordcount: '594'
ht-degree: 1%
---
# Pré-ocultação de conteúdo para experiências personalizadas

Quando um visitante carrega uma página, o conteúdo padrão pode aparecer brevemente e ser substituído por conteúdo personalizado de [!DNL Adobe Target]. Essa opção visível geralmente é chamada de **cintilação**, e é um problema comum de experiência para programas de personalização.

Com a pré-ocultação de conteúdo, é possível gerenciar a cintilação ocultando apenas as partes da página que suas atividades personalizam durante o carregamento da página, para que seus clientes vejam menos cintilação e menos tempo de tela vazio.

Veja como funciona a pré-ocultação de conteúdo, desde o padrão da conta até a implementação da página e as opções por atividade.

1. Ative a pré-ocultação de conteúdo para sua conta para definir o padrão global. Ela está desativada por padrão. [Saiba mais](#content-pre-hiding-enable-account)

1. Adicione a biblioteca de pré-ocultação de conteúdo à `<head>` de todas as páginas em que você executa atividades de personalização.

1. [!DNL Target] cria um conjunto de regras a partir de [!UICONTROL atividades do Visual Experience Composer] e [!UICONTROL do Enhanced Experience Composer] ativas. O conjunto de regras lista os seletores e regiões que o delivery pode alterar.

   As atividades do [!UICONTROL Criador baseado em formulário], o código personalizado e as experiências de redirecionamento não são suportados.

1. A biblioteca busca esse conjunto de regras da CDN do Adobe e pré-oculta os elementos correspondentes apenas enquanto o conteúdo personalizado ainda está carregando.

1. Em **[!UICONTROL Metas e Configurações]**, você pode desabilitar a **[!UICONTROL pré-ocultação de conteúdo]** para atividades individuais, mas somente se ela estiver habilitada no nível da conta. [Saiba mais](#content-pre-hiding-activity)

## Ativar a pré-ocultação de conteúdo para sua instância {#content-pre-hiding-enable-account}

>[!IMPORTANT]
>
>Para habilitar a pré-ocultação de conteúdo para a instância, você deve ser um **Administrador**.

A pré-ocultação de conteúdo fica desativada para sua instância até que você a ative. Use a **[!UICONTROL Administração]** > **[!UICONTROL Implementação]** para ativar o recurso, definir padrões e acessar o download para a sua equipe de implementação.

1. Em [!DNL Target], clique em **[!UICONTROL Administração]** > **[!UICONTROL Implementação]**.

1. No menu **[!UICONTROL Pré-ocultação de conteúdo]**, habilite a opção Pré-ocultação de conteúdo.

   ![](assets/content-pre-hiding-1.png)

1. Se necessário, atualize o **[!UICONTROL Tempo limite de pré-ocultação]** em segundos.

1. Clique em **[!UICONTROL Salvar]**. Isso aplicará as configurações de gerenciamento de cintilação à sua instância.

1. Depois de habilitado, clique em **[!UICONTROL Baixar]** e adicione o arquivo à página `<head>` para que ele seja carregado antes de [!DNL at.js] ou [!DNL Web SDK]. Para obter instruções completas de implementação, consulte [Pré-ocultação de conteúdo do SDK](https://experienceleague.adobe.com/pt-br/docs/target-dev/developer/client-side/prehide-sdk).

   ![](assets/content-pre-hiding-2.png)

Sua instância agora usa as configurações de pré-ocultação e tempo limite do conteúdo salvo como padrão para atividades que aceitam.

## Ativar a pré-ocultação de conteúdo para sua atividade {#content-pre-hiding-activity}

Com a pré-ocultação habilitada para sua instância, escolha se cada atividade a usará em **[!UICONTROL Metas e Configurações]**. As atividades para as quais você habilita a pré-ocultação são incluídas no comportamento direcionado quando estão ativas.

O [!DNL Target] cria um conjunto de regras leve a partir de atividades ativas criadas no [!UICONTROL Visual Experience Composer] (VEC), descrevendo os seletores e as áreas que a entrega pode alterar.

Ao criar ou editar uma atividade:

1. Acesse a atividade que deseja ativar a opção de pré-ocultação.

1. Acesse o menu suspenso **[!UICONTROL Editar atividade]** e selecione **[!UICONTROL Editar metas e configurações]**.

   ![](assets/content-pre-hiding-3.png)

1. No menu **[!UICONTROL Pré-ocultação de conteúdo]**, alterne a opção **[!UICONTROL Habilitar pré-ocultação de conteúdo]** para aceitar ou recusar a pré-ocultação dessa atividade.

   ![](assets/content-pre-hiding-4.png)

1. Depois de concluído, clique em **[!UICONTROL Salvar e fechar]**.

Depois de salvar e à medida que as atividades entram em vigor ou são desativadas, o conjunto de regras é atualizado para que a pré-ocultação permaneça alinhada com o que está realmente entregando, sem edições no código da página para cada inicialização.

No lado do visitante, a biblioteca recupera esse conjunto de regras da CDN da Adobe em cada carregamento de página e pré-oculta os elementos correspondentes somente quando necessário, até que o conteúdo personalizado esteja pronto.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-content-pre-hiding.md}}
