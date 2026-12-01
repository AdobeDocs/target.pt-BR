---
keywords: a4t; A4T; Analytics como fonte de relatórios para Target
description: Saiba como configurar uma atividade no Adobe [!DNL Target] que use o Adobe Analytics como fonte de relatórios (A4T).
title: Crie uma atividade que use o Analytics como fonte de relatórios
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 6a09764a-8bf1-4f69-b871-fb23136f933e
TQID: 'https://experienceleague.adobe.com/7fdf22c0HzpPYQbKgGjHEy23oJQsjQTJpfqy93mG1kI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '663'
ht-degree: 11%
---
# Crie uma atividade que use o Analytics como fonte de relatórios {#create-a4t-activity}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como criar uma atividade no [!DNL Adobe Target] que use o [!DNL Adobe Analytics] como fonte de relatórios (A4T).

>[!ENDSHADEBOX]

Uma atividade em [!DNL Adobe Target] pode usar [!DNL Adobe Analytics] como fonte de relatórios (A4T). A criação dessa atividade é semelhante à configuração de uma atividade [!DNL Target] comum, com algumas diferenças importantes. Por exemplo, um segmento para relatório não pode ser selecionado enquanto a atividade é criada, pois todos os segmentos disponíveis em [!DNL Analytics] podem ser aplicados quando um relatório é visualizado.

## Antes de começar {#before-you-begin}

Antes de configurar uma atividade que use [!DNL Analytics] como fonte de relatórios, estabeleça a meta da atividade, como melhorar a receita por visitante (RPV) ou aumentar os cliques no carrinho de compras. Escolha uma métrica de sucesso final para a atividade. Mais métricas podem ser selecionadas a qualquer momento em [!DNL Analytics], mas uma métrica específica que se espera que o teste afete ainda deve ser especificada.

## Considerações {#a4t-activity-considerations}

Os pontos a seguir descrevem como uma atividade do A4T difere de uma atividade regular.

### Nomes de atividade

* Um nome de atividade não pode incluir o caractere &quot;%&quot; se [!DNL Analytics] for usado como a fonte de relatórios.
* O mesmo nome de atividade não deve ser usado para duas atividades de [espaços de trabalho](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) separados que estão usando os relatórios A4T.

### Meta da atividade {#activity-goal}

Cada atividade requer uma métrica de sucesso como meta. O objetivo é a atividade de conversão que sinaliza uma atividade bem-sucedida. Como prática recomendada, nunca execute um teste sem uma meta para melhorar de alguma maneira específica. Definir uma meta não impede o uso de outra métrica quando os resultados do teste são avaliados. O objetivo é, no entanto, um lembrete de uma coisa que deve ser melhorada com a atividade.

Uma métrica personalizada com base em [!DNL Target] pode ser enviada para [!DNL Analytics] em vez de depender apenas dos dados de [!DNL Analytics]. Por exemplo, é possível monitorar um clique em uma página que [!DNL Analytics] normalmente não rastreia. Esta métrica personalizada é enviada automaticamente para [!DNL Analytics] a partir do servidor [!DNL Target] e aparece como a métrica de &quot;[!DNL Target] Conversão&quot; no seletor de métricas em [!DNL Analytics]. A métrica de Conversão [!DNL Target] fica vazia quando [!DNL Analytics] métricas são usadas.

### Visitantes após a meta

O visitante permanece na atividade após atingir a meta. O visitante continua vendo o conteúdo da atividade, mas não é contado como uma nova entrada de atividade.

### Públicos-alvo para relatórios

Quando uma atividade é configurada depois de [!DNL Analytics] ser definida como fonte de relatórios, não há opção para configurar públicos-alvo para relatórios. [!DNL Analytics] segmentos estão disponíveis no relatório de [!DNL Target] atividades.

## Criar a atividade {#create-activity}

As etapas a seguir criam uma atividade cujo relatório é baseado nos dados [!DNL Analytics]. Para as regras de nomenclatura do A4T, consulte [Considerações](#a4t-activity-considerations).

1. Clique em **[!UICONTROL Criar atividade]**.

1. Selecione o tipo de atividade e comece a configurar a atividade.

   Para criar uma atividade de **[!UICONTROL Alocação automática]** ou **[!UICONTROL Direcionamento automático]**, consulte o [Suporte do A4T para atividades de Alocação automática e Direcionamento automático](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md).

1. Na etapa **[!UICONTROL Configurações]** do fluxo de criação da atividade, escolha **[!UICONTROL Adobe Analytics]** e especifique a empresa.
   ![](assets/campaign_creation_1.png)

1. Selecione um conjunto de relatórios.

   É possível escolher qualquer conjunto de relatórios disponível em [!DNL Analytics]. O conjunto de relatórios define onde os dados coletados estão disponíveis. Os conjuntos de relatórios virtuais não estão incluídos na lista de conjuntos de relatórios.

   +++ Solução de problemas de seleção de conjunto de relatórios

   **Não há conjuntos de relatórios disponíveis, embora a conta esteja configurada corretamente.** Verifique a empresa [!DNL Analytics]. Se a conta [!DNL Adobe Experience Cloud] estiver vinculada a mais de uma empresa [!DNL Analytics], saia de [!DNL Target] e faça logon em [!DNL Analytics] na empresa correta. Em seguida, retorne a [!DNL Target] e o conjunto de relatórios seja carregado.

   **O conjunto de relatórios esperado não está listado.** Somente conjuntos de relatórios provisionados para conexão com [!DNL Target] estão disponíveis para seleção. Primeiro, faça logoff e logon novamente em [!DNL Adobe Experience Cloud] e tente novamente. Se um ou mais conjuntos de relatórios ainda estiverem ausentes da lista, [entre em contato com o Atendimento ao Cliente](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

   +++

1. Especifique o servidor de rastreamento. Consulte [Usar um servidor de rastreamento do Analytics](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server).

1. Defina a experiência.

1. Especifique a meta da atividade. É possível escolher qualquer métrica [!DNL Analytics] disponível no seletor de métricas [!DNL Analytics]. Para obter mais informações, consulte [Meta da atividade](#activity-goal).

1. Clique em **[!UICONTROL Salvar]**.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-campaign-creation.md}}
