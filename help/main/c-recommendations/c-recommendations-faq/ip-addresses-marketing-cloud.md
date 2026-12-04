---
keywords: Endereço IP; endereços IP; lista de permissões; lista de permissões; firewall; recs; feed; servidores; adobe experience cloud; recomendações
description: Exiba uma lista de endereços IP usados nos servidores de processamento de feed do Recommendations do [!DNL Target] para ajudá-lo a configurar seu firewall para permitir endereços IP originados de servidores da Adobe.
title: Quais são os endereços IP usados pelos servidores de processamento de feed do Recomendações?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=pt-BR#premium newtab=true" tooltip="Consulte o que está incluído no Target Premium."
feature: Recommendations
role: Admin
level: Intermediate
exl-id: a666cfc4-ed74-44e8-9ff5-212e4fd65c03
TQID: 'https://experienceleague.adobe.com/-EhfjK6jTuHX33utQig-XYhf-nzkWlxb58VRmK9fLWo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '193'
ht-degree: 19%
---
# Endereços IP usados por [!DNL Recommendations] servidores de processamento de feed {#recs-ip-addresses}

>[!BEGINSHADEBOX]

**Nesta página:** Localize os endereços IP que os servidores de processamento de feed do [!DNL Adobe Target] [!DNL Recommendations] usam para configurar um firewall que permita os endereços IP originados de servidores do [!DNL Adobe].

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>A equipe [!DNL Target] está atualizando os endereços de gateway NAT para baixar os feeds [!DNL Recommendations]. Quando o incluir na lista de permissões de IP estiver implementado, inclua na lista de permissões os novos hosts do AWS a seguir. Os hosts existentes estão programados para serem desativados em 30 de junho de 2024. Para garantir uma transição suave, inclua na lista de permissões todos os nove endereços. Não há urgência para remover os endereços existentes.

As atividades do [!DNL Target] **[!UICONTROL Recommendations]** usam os seguintes hosts da AWS ao acessar os servidores FTP dos clientes.

**Novos hosts**:

| Localização | Host |
| --- | --- |
| Oregon | `52.40.124.129` |
| Oregon | `54.148.219.69` |
| Oregon | `54.189.208.212` |
| Oregon | `44.230.236.35` |
| Oregon | `54.190.78.243` |
| Oregon | `52.41.73.133` |

**Hosts existentes**:

| Localização | Host |
| --- | --- |
| Oregon | `44.241.237.28` |
| Oregon | `44.232.167.82` |
| Oregon | `52.41.252.205` |

As APIs do [!DNL Target] **[!UICONTROL Recommendations]** também usam os mesmos hosts do AWS.
