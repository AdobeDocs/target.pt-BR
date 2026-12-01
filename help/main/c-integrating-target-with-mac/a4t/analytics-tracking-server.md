---
keywords: servidor de rastreamento de análises;A4T;Adobe Experience Cloud Debugger;Adobe Experience Platform debugger;fonte de relatórios;ferramentas do desenvolvedor
description: Saiba como especificar um servidor de rastreamento do Analytics para atividades que usam o Analytics for [!DNL Target] (A4T) com uma versão mais antiga da at.js.
title: Usar um servidor de rastreamento do Analytics
feature: Analytics for Target (A4T)
role: User, Developer
level: Intermediate
exl-id: 8066d6a6-661e-428b-9d5c-18537a80fb43
TQID: 'https://experienceleague.adobe.com/mJM5kZPQfnWodzwQ3qDKxu1e1Oq2Y53fA2LpSB4SVSc'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '550'
ht-degree: 8%
---
# Usar um servidor de rastreamento do [!DNL Analytics] {#analytics-tracking-server}

>[!BEGINSHADEBOX]

**Nesta página:** saiba quando um servidor de rastreamento [!DNL Analytics] deve ser especificado para atividades A4T, como identificá-lo e onde inseri-lo.

>[!ENDSHADEBOX]

As atividades que usam o [!DNL Adobe Analytics] for [!DNL Adobe Target] (A4T) com uma versão mais antiga da at.js exigem um servidor de rastreamento [!DNL Analytics]. Para garantir que os dados de [!DNL Target] vão para o local correto em [!DNL Analytics], O A4T requer que um servidor de rastreamento [!DNL Analytics] seja enviado em todas as chamadas para Modstats de [!DNL Target]. Para implementações que usam vários servidores de rastreamento, use o [!DNL Adobe Experience Platform Debugger] ou as Ferramentas do desenvolvedor do navegador para determinar o servidor de rastreamento correto para a atividade.

>[!NOTE]
>
>Um servidor de rastreamento não precisa ser especificado durante a criação da atividade com a at.js versão 0.9.1 (ou posterior). A biblioteca at.js envia automaticamente os valores do servidor de rastreamento ao [!DNL Target]. Portanto, o campo **[!UICONTROL Servidor de Rastreamento]** na página **[!UICONTROL Metas e Configurações]** pode ser deixado em branco durante a criação da atividade.

A equipe do [!DNL Target] é compatível com at.js 1.*x* e at.js 2.*x*. Atualize para a atualização mais recente de qualquer versão principal do at.js para garantir que uma versão compatível esteja em execução. Para obter mais informações, consulte [detalhes da versão do at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=pt-BR){target=_blank}.

## Tipos de servidor de rastreamento {#tracking-server-types}

O nome de host de uma solicitação identifica o servidor de rastreamento. A tabela a seguir descreve os tipos de servidores de rastreamento.

| Tipo | Como reconhecer | Exemplo |
|---|---|---|
| Servidor de rastreamento próprio | O nome do host da solicitação corresponde ao domínio da página. | Em `adobe.com`, `adobe.com` é o servidor de rastreamento próprio. |
| Servidor de rastreamento de terceiros | Normalmente, o nome do host é `[company].sc.omtrdc.net`, em que empresa é o nome da empresa, e sempre termina em `sc.omtrdc.net`. | `[company].sc.omtrdc.net` |
| Implementação CNAME | Um servidor de rastreamento primário CNAME. | `sstats.adobe.com` para uma solicitação https (segura). `stats.adobe.com` para uma página http (não segura). |

## Localizar o servidor de rastreamento {#find-tracking-server}

Exiba o servidor de rastreamento em uma página em que a atividade é entregue, para garantir que o servidor de rastreamento correto esteja selecionado. Um servidor de rastreamento padrão também pode ser especificado para cada conta. Entre em contato com o Atendimento ao cliente para especificar ou modificar o padrão.

### Usar o Debugger {#use-debugger}

1. Na página em que a atividade foi criada, abra o [!DNL Adobe Experience Platform Debugger].

   Se o depurador não estiver instalado, consulte [visão geral do Adobe Experience Platform Debugger](https://experienceleague.adobe.com/docs/platform-learn/data-collection/debugger/overview.html?lang=pt-BR).

1. Clique em **[!UICONTROL Analytics]** no menu de navegação esquerdo. O servidor de rastreamento [!DNL Analytics] foi encontrado na seção **[!UICONTROL Nome do host]** do depurador.

   ![Imagem de Screen_DebuggerTrackServ](assets/Screen_DebuggerTrackServ.png)

### Usar as Ferramentas do desenvolvedor do navegador {#use-developer-tools}

1. Na página em que a atividade é criada, abra as Ferramentas do desenvolvedor do navegador. No Google Chrome, clique nos três elipses verticais no canto superior direito > **Mais ferramentas** > **Ferramentas do desenvolvedor**.

   ![ferramentas para desenvolvedores do Chrome](/help/main/c-integrating-target-with-mac/a4t/assets/chrome-dev-tools.png)

1. Clique na guia **[!UICONTROL Rede]**.

1. Filtro para `/ss,` para exibir as [!DNL Analytics] solicitações. O servidor de rastreamento é o nome de host da solicitação.

   ![ferramentas para desenvolvedores do Chrome com /ss search](/help/main/c-integrating-target-with-mac/a4t/assets/chrome-search.png)

## Insira o servidor de rastreamento {#enter-tracking-server}

Depois que o servidor de rastreamento for identificado, insira-o nas configurações da atividade.

1. Copie todo o conteúdo do campo.

1. Na seção **[!UICONTROL Configurações de Relatórios]** da página **[!UICONTROL Metas e Configurações]** da atividade, cole as informações do servidor de rastreamento no campo **[!UICONTROL Servidor de Rastreamento]**.

   >[!NOTE]
   >
   >Selecione **[!UICONTROL Analytics]** como a **[!UICONTROL Source de relatórios]** para a atividade para que o campo **[!UICONTROL Servidor de rastreamento]** esteja disponível.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-analytics-tracking-server.md}}
