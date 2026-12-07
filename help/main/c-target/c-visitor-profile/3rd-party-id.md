---
keywords: mbox;mbox3rdPartyId;sincronização de perfil;sincronização de perfil;PCID
description: Saiba como usar a mbox3rdPartyId, que é a ID de visitante da sua empresa, como a ID de associação ou o programa de fidelidade da sua empresa.
title: Como utilizar a sincronização de perfil em tempo real para mbox3rdPartyId?
feature: Audiences
role: Developer
level: Intermediate, Experienced
exl-id: ed409225-fa35-49da-87d1-1770221f2ae0
TQID: https://experienceleague.adobe.com/72tenrUdLD52p36hO1O70-zhr1Cg0jTVLfKXUR7iNhU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '781'
ht-degree: 31%
---
# Sincronização de perfil em tempo real para mbox3rdPartyId {#real-time-profile-syncing}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como o [!DNL Adobe Target] mescla o perfil de um visitante que faz logon com o `mbox3rdPartyId` e como enviar IDs do cliente para o [!DNL Target].

>[!ENDSHADEBOX]

O `mbox3rdPartyId` em [!DNL Adobe Target] é a ID de visitante de uma empresa, como a ID de associação do programa de fidelidade da empresa.

Quando um visitante faz logon no site de uma empresa, a empresa normalmente cria uma ID vinculada à conta, ao cartão de fidelidade, ao número de associado ou a outros identificadores aplicáveis do visitante.

Quando um visitante acessa uma página em que o [!DNL Target] está habilitado, esse visitante recebe uma PCID do [!DNL Target]. Se o visitante fizer logon e a implementação transmitir a `mbox3rdPartyId` para [!DNL Target], [!DNL Target] conectará a `mbox3rdPartyId` desse visitante com a PCID [!DNL Target].

## Como os perfis são mesclados {#how-merged}

As seguintes regras se aplicam quando a PCID e o `mbox3rdPartyId` de um visitante são conectados:

* As atualizações são sincronizadas com a loja de perfis a cada 5-10 minutos.
* Quando a sessão do visitante terminar, os dados mesclados substituirão os dados anteriores associados ao `mbox3rdPartyId`, criando um registro completo das ações desse visitante.
* Se o mesmo atributo existir em ambas as IDs, o atributo armazenado em `mbox3rdPartyId` substituirá o atributo da PCID. Por exemplo, a PCID tem category=hats e a `mbox3rdPartyId` tem category=skis, ou o visitante viu a experiência A antes de fazer logon, mas a experiência B está armazenada na `mbox3rdPartyId`.
* Se o visitante estava em uma atividade ou experiência antes de fazer logon, mas uma atividade e uma experiência diferente está armazenada na `mbox3rdPartyId`, esse visitante é colocado na atividade e na experiência da `mbox3rdPartyId` após o logon.

| PCID (sem logon) | mbox3rdPartyId (com logon) | Mesclado e salvo em mbox3rdPartyId |
|---|---|---|
| category=hats | category=skis | category=skis |
|   | store=94103 | store=94103 |
| Atividade 1, experiência A | Atividade 1, experiência B | Atividade 1, experiência B |
| Atividade 1 |  | Atividade 1 |

Quando o visitante faz logoff, o perfil mesclado é mantido.

## Limitações com outros identificadores {#limitations}

Para distinguir usuários autenticados (conectados) de usuários não autenticados, use o [!DNL Adobe Experience Cloud Identity Service] (ECID) no lugar da mbox3rdPartyID. Depois que um usuário é associado à mbox3rdPartyID, ela permanece associada ao usuário mesmo após desconectar.

As metas do [!DNL Adobe Analytics] não são rastreadas nos casos em que a ID do [!DNL Adobe Experience Cloud] (ECID) é alterada (por exemplo, o visitante muda os dispositivos), embora o perfil do [!DNL Target] possa ser combinado com base na mbox3rdPartyId e ainda ter informações de atividade. Para visitantes identificados com a mesma ECID (aqueles que acessam a página com o mesmo dispositivo), o [!DNL Analytics for Target] (A4T) deve funcionar conforme esperado.

## Considerações {#considerations}

### Páginas com várias mboxes {#several-mboxes}

Se uma página contiver várias mboxes e somente algumas usarem a `3rdPartyID`, a [!DNL Target] não terá um perfil do visitante/contexto separado para cada solicitação do visitante. O contexto da `3rdPartyID` tem prioridade sobre o contexto da PCID. Basta que uma mbox transmita `3rdPartyId` para que o contexto tenha prioridade sobre a PCID.

Por exemplo, um visitante acessa uma página antes de fazer logon e visualiza uma experiência. A mbox global não usa a `3rdPartyID`. Depois de fazer logon, o visitante visualiza uma das três experiências com mboxes filhas, sendo que algumas usam a `3rdPartyID`. O visitante visita várias páginas no site e usa o botão Voltar para retornar à página principal acessada antes de fazer logon e visualizar uma experiência diferente. Neste cenário, a mbox global não transmitiu a `3rdPartyID`, mas uma ou mais mboxes filhas transmitiram. A `3rdPartyID` teve prioridade sobre a PCID.

### Enviar IDs do cliente para [!DNL Target] {#send-customer-ids}

As IDs de clientes dos visitantes podem ser enviadas para [!DNL Target] usando duas abordagens:

| | `mbox3rdPartyId`/`thirdPartyId` | `setCustomerId`/`customerIds` |
| --- | --- | --- |
| **Nomes de parâmetros** | `mbox3rdPartyId` é o nome do parâmetro ao usar `targetPageParams` ou `targetPageParamsAll`. `thirdPartyId` é o nome de parâmetro definido diretamente na carga da API de entrega. | `setCustomerId` é uma função que pode ser usada em implementações do lado do cliente (navegador) quando VisitorAPI.js estiver disponível na página. `customerIds` é o nome do parâmetro usado quando definido diretamente na carga da API de entrega, geralmente em implementações do lado do servidor ou de IOT (Internet das Coisas). |
| **Número de IDs** | Somente um valor pode ser enviado neste parâmetro. | Várias IDs podem ser enviadas como uma lista. O [!DNL Target] oferece suporte apenas a uma única ID de cliente por TnT Id, portanto, usa a primeira ID na lista com um alias conhecido (alias configurado na interface do usuário de atributos do cliente). |
| **Quando usar** | Se [!DNL Target] for a única solução [!DNL Adobe Experience Cloud] e os Atributos do cliente não forem usados. | Para todos os outros casos, use `setCustomerId`/`customerIds` para enviar IDs do cliente. |

>[!IMPORTANT]
>
>Usar ambas as abordagens alternadamente para um único visitante pode resultar em mesclagens incorretas dos perfis [!DNL Target] autenticados e não autenticados.
>
>A Adobe não recomenda usar `mbox3rdPartyId`/`thirdPartyId` e `setCustomerID`/`customerIds` juntos.
>
>Se ambas as abordagens precisarem ser usadas alternadamente, verifique se a primeira ID na lista usada por `setCustomerID`/`customerIds` é a mesma usada por `thirdPartyId`/`mbox3rdPartyId` e vice-versa.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-3rd-party-id.md}}
