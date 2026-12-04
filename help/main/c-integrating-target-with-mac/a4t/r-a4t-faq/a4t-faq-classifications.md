---
keywords: perguntas frequentes;perguntas frequentes;analytics para target;a4T;classificações;classificação;importador de classificações;post-tnt-action;códigos de evento
description: Encontre respostas para perguntas sobre classificações e uso do [!UICONTROL Analytics for Target] (A4T).
title: Classificações - Perguntas frequentes sobre o A4T
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 875f6c1c-1bda-40a9-96f2-d58c00d91d20
TQID: 'https://experienceleague.adobe.com/-BIklVbPaO9QGmnjN0eQdbLFXGA7c2sR-3s6OUli8BM'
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
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '343'
ht-degree: 7%
---
# Classificações - Perguntas frequentes sobre o A4T {#a4t-faq-classifications}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como corresponder o valor `post_tnt_action` a um nome de atividade usando as classificações de [!DNL Analytics] para [!DNL Target] (A4T).

>[!ENDSHADEBOX]

Depois que o **[!UICONTROL Importador de classificações]** é usado para baixar classificações, o valor `post_tnt_action` pode ser combinado com um nome de atividade. Esta página explica como, e descreve o formato da string TNT.

## Baixar as classificações

As classificações da sequência A4T/TNT podem ser baixadas do [Importador de classificação](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/c-working-with-saint.html?lang=pt-BR) das Ferramentas administrativas. A variável é chamada de &quot;TNT&quot; na lista de exportação. Os dados baixados incluem os nomes amigáveis para atividades, experiências e assim por diante.

Esse arquivo de pesquisa é útil para clientes que recebem o feed de dados de sequência de cliques do [!DNL Adobe]. O arquivo fornece nomes amigáveis para as colunas `post_tnt` e `post_tnt_action`.

## Formato de cadeia de caracteres TNT {#tnt-string-format}

O formato da string TNT depende do tipo de atividade.

| Tipo de atividade | Formato |
|---|---|
| **[!UICONTROL Teste A/B padrão]** e **[!UICONTROL Direcionamento de experiência]** (XT) | `activityID:experienceID:targettype\|event` |
| **[!UICONTROL Alocação automática]** e **[!UICONTROL Direcionamento automático]** | `activityId:experienceId:targettype:algorithmId\|event` |

Os valores `targettype` e `algorithmId` são identificadores internos usados pelas atividades **[!UICONTROL Alocação automática]** e **[!UICONTROL Direcionamento automático]**.

O valor `event` é um dos seguintes:

| Evento | Significado |
|---|---|
| 0 | Uma entrada de experiência. |
| 1 | Uma visita de experiência. |
| 2 | Uma impressão de atividade. |
| 3-32766 | Uma ID de métrica de sucesso [!DNL Analytics]. |
| 32767 | Uma conversão de atividade. |
| -1 ou 65535 | O usuário é removido da atividade ou experiência. Essa situação geralmente acontece quando o visitante converte. O visitante é liberado da experiência e agora está disponível para se qualificar para qualquer outra experiência. |

## Importar o arquivo de classificação

O arquivo de classificação pode ser importado com frequência da interface do usuário usando uma [importação de navegador](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/browser-import.html?lang=pt-BR) ou uma [importação de FTP](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/import-file.html?lang=pt-BR). Os Serviços de engenharia também podem ser envolvidos para obter o arquivo como uma tabela de pesquisa junto com um feed de dados de sequência de cliques.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-classifications.md}}
