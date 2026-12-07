---
keywords: variáveis, perfis, parâmetros, perfis internos, métodos, variáveis de url, perfis geográficos, perfis de terceiros, variáveis da mbox, variáveis de campanha, atributos do cliente
description: Veja uma lista de vários perfis, variáveis e parâmetros úteis em scripts de perfil no Adobe Target.
title: Quais Perfis, Variáveis e Parâmetros São Usados em [!DNL Target]?
feature: Audiences
role: User, Developer
level: Experienced
exl-id: 96ef9a56-fe76-428e-a164-c01829fdf45d
TQID: https://experienceleague.adobe.com/YMF4eXnu758kloK--c2mBzP-rwLBNRO2jLoV6s-P5JM
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '743'
ht-degree: 42%
---
# Glossário de variáveis e perfis {#profile-variable-glossary}

>[!BEGINSHADEBOX]

**Nesta página:** encontre os perfis, variáveis e parâmetros internos que são úteis nos scripts de perfil em [!DNL Adobe Target].

>[!ENDSHADEBOX]

Essa página lista perfis, variáveis e parâmetros úteis em scripts de perfil.

## Perfis incorporados {#built-in-profiles}

### Perfis de usuário {#user-profiles}

| Perfil | Notas |
|--- |--- |
| user.activeActivities<br>user.activeCampaigns | Retorne a ID da campanha para todas as campanhas/atividades nas quais o usuário está, mesmo que o usuário não tenha interagido com a campanha/atividade na sessão atual. |
| user.pcId |  |
| user.sessionId |  |
| user.categoryAffinity |  |
| user.categoryAffinities | Retorne uma matriz das afinidades que um visitante preencheu |
| user.isFirstSession |  |
| user.isNewSession |  |
| user.daysSinceLastVisit |  |
| user.browser | O agente do usuário |
| user.browserType | Retorna o tipo de navegador, por exemplo, safari, chrome e assim por diante. |
| user.parameter | Atributos de perfil persistentes criados a partir de scripts de perfil. Também referencia perfis de &quot;sistema&quot; como geolocalização, contagem de visitas e assim por diante. |

### Solicitar perfis de cabeçalho {#header-profiles}

| Perfil | Notas |
|--- |--- |
| user.header | Todos os perfis `user.header` são integrados nos dados do cabeçalho da solicitação de mbox |
| user.header(&#39;x-forwarded-for&#39;) | O endereço IP voltado para o público da conexão de rede do visitante.<br>Este endereço pode ser obtido de várias maneiras, por exemplo [whatismyip.com](https://www.whatismyip.com/). O endereço IP não é o endereço NAT (endereço interno), que começa com 10., 192.168. ou 172.<br>Observação: user.header(&#39;x-cluster-client-ip&#39;) foi descontinuado. |
| user.header(&#39;host&#39;) | Nome do host do site |
| user.header(&#39;cookie&#39;) | Dados de cookie do visitante |
| user.header(&#39;user-agent&#39;) | Agente do usuário do navegador do visitante |
| user.header(&#39;accept-language&#39;) | Idioma do visitante |
| user.header(&#39;accept-encoding&#39;) | Codificação de caractere do visitante |
| user.header(&#39;accept&#39;) | Idioma e codificação de caractere do visitante |
| user.header(&#39;connection&#39;) | Conexão do servidor. Por exemplo: keep-live |
| user.header(&#39;referrer&#39;) | URL do site da página atual do visitante. Não funciona no Internet Explorer. |

### Métodos {#methods}

| Método | Notas |
|--- |--- |
| user.getLocal(&#39;param_name&#39;); | Recupere o valor definido usando `user.setLocal`. |
| user.setLocal(&#39;param_name&#39;,&#39;value&#39;) | Crie valores de perfil persistentes em um script de perfil. Esses valores persistem como um script de perfil, mas podem ser acessados somente no script em que foram definidos. |
| user.get(&#39;param_name&#39;) |  |
| profile.get(&#39;param_name&#39;) | A maneira correta de obter um parâmetro de perfil a ser usado em um script de perfil é o método profile.get(&#39;param_name&#39;). |
| profile.param(&#39;param_name&#39;); |  |
| profile.parameter(&#39;parameter_name&#39;); | Os parâmetros da mbox que são tornados persistentes devido ao seu prefixo profile.  prefixo. |

### Outros perfis {#other-profiles}

| Perfil | Notas |
|--- |--- |
| profile.browserTime | A hora do navegador local do visitante. Para a hora do sistema, crie um novo objeto de data no script de perfil |
| profile.averageDaysBetweenVisits |  |
| profile.sessionCount |  |
| profile.mobile.isTablet | O dispositivo do visitante é um tablet.<P>**OBSERVAÇÃO**: este perfil substitui o Navegador herdado obsoleto pela categoria de público-alvo do iPad. Consulte [Navegador](/help/main/c-target/c-audiences/c-target-rules/browser.md#profile-scripts) para obter mais informações. |
| profile.mobile.isMobilePhone | O dispositivo do visitante é um telefone celular.<P>**OBSERVAÇÃO**: este perfil substitui o Navegador herdado obsoleto pela categoria de público-alvo do iPhone. Consulte [Navegador](/help/main/c-target/c-audiences/c-target-rules/browser.md#profile-scripts) para obter mais informações. |
| parameter= | Termo genérico para valores adicionais transmitidos com uma mbox, normalmente como pares de nome/valor. Não é persistente, a menos que tornado persistente com `profile.parameter` ou `user.parameter`. |

## Variáveis de URL {#url-variables}

| `landing` | `referrer` | `page` |
|---|---|---|
| `landing.url` | `referrer.url` | `page.url` |
| `landing.domain` | `referrer.domain` | `page.domain` |
| `landing.protocol` | `referrer.protocol` | `page.protocol` |
| `landing.param` | `referrer.param` | `page.param` |
| `landing.query` | `referrer.query` | `page.query` |

## Perfis de operadora de celular e geografia {#geo-profiles}

Os perfis a seguir estão disponíveis. Para obter mais informações, consulte [Geográfico](/help/main/c-target/c-audiences/c-target-rules/geo.md#profile-scripts-tokens).

* `profile.geolocation.country`
* `profile.geolocation.state`
* `profile.geolocation.city`
* `profile.geolocation.zip`
* `profile.geolocation.dma`
* `profile.geolocation.domainName`
* `profile.geolocation.ispName`
* `profile.geolocation.connectionSpeed`
* `profile.geolocation.mobileCarrier`
* `profile.geolocation.latitude`
* `profile.geolocation.longitude`

## Variáveis da mbox {#mbox-variables}

| Variável | Notas |
|--- |--- |
| `mbox.name` |  |
| mbox.param(&#39;param_name&#39;) |  |
| Parâmetros enviados automaticamente com cada solicitação:<ul><li>mbox.param(&#39;browserHeight&#39;)</li><li>mbox.param(&#39;browserTimeOffset&#39;)</li><li>mbox.param(&#39;browserWidth&#39;)</li><li>mbox.param(&#39;colorDepth&#39;)</li><li>mbox.param(&#39;mboxXDomain&#39;)</li><li>mbox.param(&#39;mboxTime&#39;)</li><li>mbox.param(&#39;screenHeight&#39;)</li><li>mbox.param(&#39;screenWidth&#39;)</li></ul> |  |
| Parâmetros enviados com as mboxes do pedido:<ul><li>mbox.param(&#39;orderId&#39;)</li><li>mbox.param(&#39;orderTotal&#39;)</li><li>mbox.param(&#39;productPurchasedId&#39;)</li></ul> |  |
| mbox3rdPartyId | Um parâmetro de mbox para sincronizar uma ID de cliente com a mboxPCID do Target. Uma ID do cliente é uma ID que uma empresa usa para rastrear visitantes, como uma ID de CRM, ID de associação ou algo semelhante. Essa ID pode ser usada para adicionar informações por meio das APIs de perfil e dos [Atributos do cliente](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/customer-attributes.html?lang=pt-BR){target=_blank}. |
| mboxPageValue | Em cada chamada de mbox, a página recebe um valor. |
| mboxDebug | Usado somente para depurar informações. Adicionado ao url da página em que o at.js procura isso. |
| mboxOverride.browserIp | Define uma geografia diferente do local real para testar como algo seria em outro local. Consulte a nota abaixo. |

>[!NOTE]
>
>O uso de `mboxOverride` parâmetros deve ser feito somente durante o teste da atividade e não em produção. O uso de qualquer parâmetro `mboxOverride` pode causar discrepâncias no relatório ao usar o [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T). Use o [modo de QA da atividade](/help/main/c-activities/c-activity-qa/activity-qa.md) durante o teste para garantir que a atividade funciona como o esperado antes de enviar a atividade para o ambiente ativo.

## Atributos do cliente {#customer-attributes}

Os atributos do cliente podem ser referenciados em scripts de perfil, formatados como `crs.get('<Datasource Name>.<Attribute name>')`.

Esses atributos também ficam disponíveis como tokens em scripts de perfil e diretamente em ofertas, sem exigir primeiramente um script de perfil. O token deve estar no formato: `${crs.datasourceName.attributeName}`. Observe que os espaços em `datasourceName` devem ser removidos de qualquer chamada de API.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-variables-profiles-parameters-methods.md}}
