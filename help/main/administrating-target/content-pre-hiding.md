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
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '640'
ht-degree: 0%
---
# Pré-ocultação de conteúdo para experiências personalizadas {#content-pre-hiding}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como a pré-ocultação de conteúdo reduz a cintilação e como habilitá-la para uma conta e atividades individuais.

>[!ENDSHADEBOX]

Quando um visitante carrega uma página, o conteúdo padrão pode aparecer brevemente e ser substituído por conteúdo personalizado de [!DNL Adobe Target]. Esta opção visível é frequentemente chamada de **cintilação** e é um problema comum de experiência para programas de personalização.

A pré-ocultação de conteúdo gerencia a cintilação ocultando apenas as partes da página que as atividades personalizam durante o carregamento da página, para que os clientes vejam menos cintilação e menos tempo de tela vazio.

## Como funciona a pré-ocultação de conteúdo

A pré-ocultação de conteúdo funciona desde o padrão da conta até a implementação da página e as opções por atividade:

1. A pré-ocultação de conteúdo é ativada para que a conta defina o padrão global. Ela está desativada por padrão. Para obter mais informações, consulte [Habilitar pré-ocultação de conteúdo para a conta](#content-pre-hiding-enable-account).
1. A biblioteca de pré-ocultação de conteúdo é adicionada à `<head>` de todas as páginas em que as atividades de personalização são executadas.
1. [!DNL Target] cria um conjunto de regras a partir de **[!UICONTROL atividades do Visual Experience Composer]** e **[!UICONTROL do Enhanced Experience Composer]** ativas. O conjunto de regras lista os seletores e regiões que o delivery pode alterar. Não há suporte para atividades, código personalizado e experiências de redirecionamento do **[!UICONTROL Criador baseado em formulário]**.
1. A biblioteca busca esse conjunto de regras da CDN do Adobe e pré-oculta os elementos correspondentes apenas enquanto o conteúdo personalizado ainda está carregando.
1. Em **[!UICONTROL Metas e Configurações]**, a **[!UICONTROL pré-ocultação de conteúdo]** pode ser desabilitada para atividades individuais, mas somente se estiver habilitada no nível da conta. Para obter mais informações, consulte [Habilitar a pré-ocultação de conteúdo para uma atividade](#content-pre-hiding-activity).

## Ativar pré-ocultação de conteúdo para a conta {#content-pre-hiding-enable-account}

>[!IMPORTANT]
>
>Somente um **Administrador** pode habilitar a pré-ocultação de conteúdo para a instância.

A pré-ocultação de conteúdo fica desativada para a instância até que ela seja ativada. Use a **[!UICONTROL Administração]** > **[!UICONTROL Implementação]** para ativar o recurso, definir os padrões e acessar o download para a equipe de implementação.

1. Em [!DNL Target], clique em **[!UICONTROL Administração]** > **[!UICONTROL Implementação]**.
1. No menu **[!UICONTROL Pré-ocultação de conteúdo]**, habilite a opção Pré-ocultação de conteúdo.

   ![](assets/content-pre-hiding-1.png)

1. Se necessário, atualize o **[!UICONTROL Tempo limite de pré-ocultação]** em segundos.
1. Clique em **[!UICONTROL Salvar]** para aplicar as configurações de gerenciamento de cintilação à instância.
1. Clique em **[!UICONTROL Baixar]** e adicione o arquivo à página `<head>` para que ele seja carregado antes de [!DNL at.js] ou [!DNL Web SDK]. Para obter instruções completas de implementação, consulte [Pré-ocultação de conteúdo do SDK](https://experienceleague.adobe.com/pt-br/docs/target-dev/developer/client-side/prehide-sdk).

   ![](assets/content-pre-hiding-2.png)

A instância agora usa as configurações de pré-ocultação e tempo limite do conteúdo salvo como padrão para as atividades que aceitam.

## Ativar a pré-ocultação de conteúdo para uma atividade {#content-pre-hiding-activity}

Com a pré-ocultação habilitada para a instância, cada atividade pode aceitar ou recusar **[!UICONTROL Metas e Configurações]**. As atividades com a pré-ocultação ativada são incluídas no comportamento direcionado quando estão ativas. O [!DNL Target] cria um conjunto de regras leve a partir das atividades ativas criadas no **[!UICONTROL Visual Experience Composer]** (VEC), descrevendo os seletores e as áreas que a entrega pode alterar.

Ao criar ou editar uma atividade:

1. Abra a atividade para ativar a opção de pré-ocultação para o.
1. Clique no menu suspenso **[!UICONTROL Editar atividade]** e selecione **[!UICONTROL Editar metas e configurações]**.

   ![](assets/content-pre-hiding-3.png)

1. No menu **[!UICONTROL Pré-ocultação de conteúdo]**, alterne a opção **[!UICONTROL Habilitar pré-ocultação de conteúdo]** para aceitar ou recusar a pré-ocultação da atividade.

   ![](assets/content-pre-hiding-4.png)

1. Clique em **[!UICONTROL Salvar e fechar]**.

Depois que a atividade é salva e, à medida que as atividades entram em funcionamento ou são desativadas, o conjunto de regras é atualizado para que a pré-ocultação permaneça alinhada com o que está realmente entregando, sem edições no código de página de cada inicialização. No lado do visitante, a biblioteca recupera o conjunto de regras da CDN da Adobe em cada carregamento de página e pré-oculta os elementos correspondentes somente quando necessário, até que o conteúdo personalizado esteja pronto.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-content-pre-hiding.md}}
