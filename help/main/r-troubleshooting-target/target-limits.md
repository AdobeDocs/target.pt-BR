---
keywords: limite de caracteres;parâmetros da mbox;api de entrega em lote;parâmetros do perfil, limites;perfis incorporados;máximo;limite;restrição;caractere;prática recomendada;orderid;orderTotal;mbox3rdPartyID;categoria;categoryID
description: Exiba uma lista de limites de caracteres e outros limites que afetam as atividades e outros elementos em [!DNL Adobe Target].
title: Quais são os vários limites de caracteres, tamanho e outros limites em [!DNL Adobe Target]?
feature: Troubleshooting
role: Admin, Developer
level: Intermediate
mini-toc-levels: 3
exl-id: b318ab16-1382-4f3a-8764-064adf384d6b
TQID: 'https://experienceleague.adobe.com/C9NXf7sgqNPwX-vH5VmU-GhJApj-tHzQcf7t7w-P8i4'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: b1d5cd6a-4ed3-43f6-9a52-2721acea1129
    internal-label: Troubleshooting
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: d0d868ba40d84043a1ca27146e363cc9c2675baf
workflow-type: tm+mt
source-wordcount: '1814'
ht-degree: 28%
---

# Limites {#target-limits}

>[!BEGINSHADEBOX]

**Nesta página:** localize os limites de caracteres e outros limites (tamanho da oferta, públicos, perfis, valores, parâmetros, etc.) que afetam as atividades e outros elementos em [!DNL Adobe Target], agrupados por área.

>[!ENDSHADEBOX]

Conhecer os limites do [!DNL Adobe Target] ajuda a projetar atividades, públicos e implementações que funcionam como esperado. Nas tabelas, a coluna **Type** mostra se um limite é rígido ou recomendado.

>[!NOTE]
>
>Os limites listados nesta página são limites rígidos, a menos que sejam especificados conforme recomendado.
>
>Quando um limite recomendado é atingido ou excedido, o desempenho pode ficar lento. A redução do tempo de carregamento da interface também pode ser causada por uma atividade bastante complexa, como muitos públicos-alvo, destinos e experiências em uma mesma atividade.
>
>Revise atividades altamente complexas com a Consultoria do [!DNL Adobe] e teste-as em um ambiente limitado antes de liberá-las para produção.

## Atividades e experiências

| Item | Limite | Tipo | Detalhes |
|---|---|---|---|
| Nomes de atividade | 250 caracteres | Permanente | |
| Atividades ativas por conta | 10,000 | Recomendado | |
| Atividades salvas (e não encerradas) ativas por conta | 10,000 | Recomendado | |
| Nomes de experiência | 50 caracteres | Permanente | |
| Experiências por **[!UICONTROL Direcionamento de experiência]** (XT), **[!UICONTROL Teste A/B]**, **[!UICONTROL Teste multivariado]** (MVT) e atividade do **[!UICONTROL Direcionamento automático]** | 2,000 | Permanente | |
| Experiências por atividade de Automated Personalization (AP) | 30,000 | Permanente | |
| Modificações por experiência | 50 | Permanente | Aplica-se a qualquer atividade. |
| Métricas de sucesso por atividade | 200 | Permanente | |

## Públicos, direcionamento e relatórios

| Item | Limite | Tipo | Detalhes |
|---|---|---|---|
| Nomes do público-alvo | 255 caracteres | Permanente | |
| Públicos-alvo reutilizáveis por conta | 20,000 | Recomendado | |
| Públicos-alvo por mbox, métrica ou experiência | 50 | Permanente | |
| Relatórios de públicos-alvo/segmentos por atividade | 50 | Permanente | |
| Valores de condição de destino | 1,000 | Recomendado | O número de valores separados por linha na área de texto para construção do target, por exemplo, inserir 1.000 códigos postais em um target de código postal. |

### Regras de direcionamento {#targeting-rules}

| Item | Limite | Tipo |
|---|---|---|
| Caracteres por valor de regra de direcionamento | 2,500 | Recomendado |
| Valores únicos por público nas regras de direcionamento | 50,000 | Recomendado |
| Valores únicos de regras de direcionamento por atividade | 100,000 | Recomendado |

## Mboxes e parâmetros

| Item | Limite | Tipo |
|---|---|---|
| Nomes de perfil da in-mbox | 128 caracteres | Permanente |
| URLs de solicitação de mbox | 2.083 caracteres | Permanente |
| parâmetro mbox3rdPartyId | 256 caracteres | Permanente |

### nomes de mbox {#mbox-names}

O limite para nomes de mbox é de 250 caracteres (limite rígido).

Para integrações [!DNL Delivery API] (at.js 2.*x*), Batch mbox V2 e [!DNL Adobe Experience Platform Web SDK] (alloy.js), os nomes de mbox *can* contêm caracteres alfanuméricos (A-Z, a-z, 0-9) e qualquer um dos seguintes caracteres:

```
- , . _ / = ` : ; & ! @ # $ % ^ & * ( ) _ + | ? ~ [ ] { }
```

Para integrações at.js 1.*x*, os nomes de mbox *não podem* conter nenhum dos seguintes caracteres:

```
' " %22 %27 < > %3C %3E 
```

### Valor do atributo de perfil da in-mbox {#in-mbox}

O limite para valores de atributo de perfil na mbox é de 256 caracteres (limite rígido).

Valores com mais de 256 caracteres são truncados ao usar a at.js 1.*x*. Ao usar at.js 2.*x* ou [!DNL Adobe Experience Platform Web SDK], o envio de valores com mais de 256 caracteres retorna uma mensagem de erro. Os valores não são truncados automaticamente.

### parâmetros de mbox {#mbox-parameters}

Os limites a seguir se aplicam aos parâmetros da mbox (limites rígidos).

+++ Para chamadas de mbox padrão

| Tipo de parâmetro | Limite |
|---|---|
| parâmetros de mbox | 500 por mbox |
| Parâmetros do perfil | 500 por mbox |
| Outros parâmetros (URL, URL de referência etc.) | 50 por mbox para cada tipo de parâmetro |

Esses limites se aplicam a menos que a solicitação seja diminuída devido a limitações do navegador da Web.

+++

+++ Para a API de entrega em lote

Para a API de entrega em lote, os seguintes limites são aplicáveis:

| Solicitação | Limite |
|---|---|
| API de entrega em lote | 50 mboxes por solicitação em lote |
| API de entrega em lote no SDK do Mobile Services | 50 parâmetros de mbox, 50 parâmetros de perfil e 50 para cada tipo de parâmetro |

Os limites do SDK do Mobile Services são limitações da própria API, portanto, não é possível enviar uma solicitação que contenha mais que esses números. Se uma solicitação excede esses limites, a API retorna a seguinte mensagem de erro:

&quot;O número de mboxParameters não pode exceder 50.&quot;
+++

+++ Para os pontos de extremidade de **Batch mbox v2** e **API de Entrega**

Os seguintes limites estão definidos para os pontos de extremidade da **Mbox de lote v2** e da **API de entrega** (os limites são idênticos para ambos):

| Parâmetro | Limite |
|---|---|
| parâmetros de mbox | 100 |
| nome do parâmetro da mbox | Tamanho máximo de 128 |
| valor do parâmetro da mbox | Não pode ser nulo. Limite de 5000. |
| Parâmetros do perfil | 50 |
| Nome do parâmetro do perfil | Tamanho máximo de 128 |
| Valor do parâmetro de perfil | Não pode ser nulo. Comprimento máximo de 256. |

+++

### sessionID

A ID da sessão pode ser qualquer string imprimível, exceto um espaço, um ponto de interrogação ( ? ), chaves ( { } ) ou uma barra ( / ). O comprimento deve ter entre 1 e 128 caracteres.

## Entrega de conteúdo e chamadas de API

### Chamadas de API do Target

O limite é de 50 chamadas por minuto para as APIs de Administração, Relatórios e atualização de perfil em massa (limite rígido). Esse limite não se aplica às APIs de entrega e atualização de perfil único.

Se você fizer mais de 50 chamadas de API por minuto, o [!DNL Target] retornará uma mensagem de erro &quot;Status HTTP 503&quot;.

### Entrega de conteúdo {#content-delivery}

| Item | Limite | Tipo |
|---|---|---|
| [!DNL Target] solicitações simultâneas de entrega de conteúdo por sessão de usuário | 100 | Permanente |
| mboxes por [!DNL Target] solicitação de mbox em lote de entrega de conteúdo | 50 | Permanente |
| Tamanho do corpo POST do HTTP para [!DNL Target] solicitações de entrega de conteúdo | 60 MB | Permanente |
| Notificações por [!DNL Target] solicitação de lote de entrega | 50 | Recomendado |

#### Solicitações simultâneas

Se mais de 100 solicitações simultâneas de entrega de conteúdo [!DNL Target] forem enviadas para determinada sessão de usuário, todas as solicitações subsequentes para essa sessão de usuário serão bloqueadas. Duas ou mais solicitações serão consideradas simultâneas se todas forem enviadas ao servidor [!DNL Target] antes que a resposta seja recebida para qualquer uma delas. [!DNL Target] processa solicitações simultâneas para a mesma sessão sequencialmente.

O comportamento de erro depende da integração:

| Integração | Comportamento de erro |
|---|---|
| API de entrega e mBox de lote v2 | Código de erro: HTTP 420 Demasiadas Solicitações<br>Mensagem de erro: &quot;Demasiadas solicitações com a mesma ID de sessão&quot; |
| API mbox herdada | Conteúdo padrão com comentário &quot;Muitas solicitações com a mesma ID de sessão&quot; |
| at.js | Conteúdo padrão exibido |

#### Solicitações de mbox de lote

Exceder 50 mboxes por [!DNL Target] solicitação de mbox em lote de entrega de conteúdo resulta em um código de erro de resposta `HTTP 400` com a mensagem de erro `size must be between 0 and 50`.

As solicitações de mbox de lote são processadas sequencialmente, aumentando o tempo de resposta geral com cada iteração. Quanto mais mboxes na solicitação em lote, mais latência de resposta pode ser esperada e, portanto, mais potencial para tempos limite. Se a renderização da experiência estiver bloqueada nessas solicitações em lote de alta latência, a latência pode resultar em uma experiência do usuário degradada, à medida que os usuários aguardam a renderização das experiências.

#### Tamanho do corpo da solicitação

Exceder 60 MB no tamanho do corpo HTTP POST de uma solicitação de entrega de conteúdo [!DNL Target] resulta em um código de erro de resposta `HTTP 413 Request Entity Too Large`.

#### Notificações em lote

Exceder 50 notificações por [!DNL Target] solicitação de lote de entrega provavelmente resulta em maior latência de resposta e tempos limite.

As solicitações de notificação em lote são processadas sequencialmente, aumentando o tempo de resposta geral com cada iteração. Quanto mais notificações na solicitação em lote, mais latência de resposta pode ser esperada e, portanto, mais potencial de tempos limite. Algumas latências adicionais nas solicitações de notificação em lote podem ser aceitáveis para alguns clientes, mas esteja ciente de que tempos limite e quaisquer tentativas subsequentes podem causar ainda mais latência.

## Ofertas

| Item | Limite | Tipo | Detalhes |
|---|---|---|---|
| Nomes da oferta | 250 caracteres | Permanente | |
| Número de ofertas | 150.000 ofertas totais | Permanente | Erros de sincronização de atividade ocorrem se o limite de 150.000 ofertas for excedido. |

### Tamanho da oferta {#offer-size}

Os seguintes limites de tamanho se aplicam a ofertas (limites rígidos):

* 1024 KB para ofertas HTML.
* 1024 KB (para cada experiência) para ofertas visuais da interface do usuário.
* 1024 KB da API.

Se estiver usando uma mbox global, o limite será para todo o conjunto de conteúdo retornado para a página. A limitação do tamanho da oferta melhora o tempo de carregamento da página. Se o limite for excedido, a seguinte mensagem será exibida:

&quot;O conteúdo da experiência é grande demais para entrega. Modifique a experiência para afetar menos o código da página.&quot;

## Perfis e scripts

| Item | Limite | Tipo | Detalhes |
|---|---|---|---|
| Scripts de perfil ativos (aqueles que estão ativados) | 300 | Recomendado | |
| Total de scripts de perfil por conta | 2,000 | Recomendado | |
| Caixa de entrada de perfil de script na interface do [!DNL Target] | 2.000 caracteres | Recomendado | O limite depende do tamanho da string codificada, que pode ser muito maior do que a string bruta. Se a cadeia de caracteres for muito grande, ela falhará antes de chegar a [!DNL Adobe Target]. |
| Nomes de perfil de script | 50 caracteres | Permanente | |
| Valores de perfil de script | 2.048 caracteres | Permanente | Consulte a seção a seguir. |

Os scripts de perfil podem executar um número limitado de instruções. Para obter mais informações sobre como limitar a complexidade do script de perfil, consulte [Práticas recomendadas](/help/main/c-target/c-visitor-profile/profile-parameters.md#best).

### Valores de perfil de script

Por motivos de desempenho, recomenda-se um valor de retorno que não ultrapasse 256 caracteres.

* Para um valor de retorno de string, se o tamanho do valor de retorno exceder 2.048 caracteres, o script será desativado pelo sistema.
* Para um valor de retorno de matriz, se o tamanho dos valores concatenados da matriz exceder 2.048 caracteres, o script será desativado pelo sistema.

## Recomendações

| Item | Limite | Tipo | Detalhes |
|---|---|---|---|
| parâmetro categoryId | 256 caracteres | Permanente | |
| parâmetro orderId | 120 caracteres | Recomendado | |
| parâmetro orderTotal | 120 caracteres | Recomendado | |
| parâmetro productPurchasedId | 50 caracteres por valor separado por vírgulas e 250 caracteres no total | Permanente | Valores individuais com mais de 50 caracteres são truncados pelo sistema. Um tamanho total superior a 250 caracteres pode resultar em um erro 400. |

### Número de entidades

| Item | Limite | Tipo | Detalhes |
|---|---|---|---|
| Entidades referenciadas em um design, codificadas ou por meio de loops | 99 | Máximo | |
| Tamanho do catálogo para obter o melhor desempenho | Menos de um milhão de itens por ambiente e menos de dez milhões em todos os ambientes | Recomendado | |
| Tamanho do catálogo | Dez milhões de itens por ambiente e 100 milhões de itens em todos os ambientes | Máximo | Se você tiver entre um milhão e dez milhões de itens por ambiente, o desempenho da interface do **[!UICONTROL Pesquisa no catálogo]** será afetado. No entanto, o [!DNL Target Recommendations] continua a produzir e fornecer recomendações. |

### Atributos personalizados da entidade

O número máximo de atributos de entidade personalizados é 100. O tamanho máximo depende do tipo de atributo e do idioma.

| Tipo de atributo | Limite |
|---|---|
| Valor único | 15.000 caracteres para idiomas codificados de um e dois bytes UTF-8, como inglês e outros alfabetos de script latinos<br>10.000 caracteres para idiomas codificados em três bytes UTF-8, como chinês, japonês e coreano |
| Multivalor | 500 valores, com 100 caracteres por valor |

O número total de caracteres em todos os valores de um atributo de vários valores deve estar em conformidade com os limites do comprimento máximo dos atributos personalizados da entidade de valor único.

### entity.id

| Implementação | Limite |
|---|---|
| Implementações que exigem a captura de informações de compra | 50 caracteres |
| Implementações que exigem apenas algoritmos baseados em visualização | 1.000 caracteres |

O limite de 50 caracteres é aplicado porque o parâmetro da mbox `productPurchasedId` captura entity.ids, o que limita a contagem de caracteres a 50.

Os algoritmos baseados em visualização incluem visualização/visualização, a mais exibida, a mais exibida recentemente e assim por diante.

### excludedIds {#excludedid}

O limite é de 5 KB para solicitações POST e 2.083 caracteres menos o comprimento do URL para solicitações GET.

Para solicitações GET, embora o limite no back end seja de 5 KB, o Microsoft Internet Explorer limita o URL a 2.083 caracteres, portanto, o limite realista é de 2.083 caracteres menos o comprimento atual do URL.

## Atributos e propriedades do cliente

| Item | Limite | Tipo | Detalhes |
|---|---|---|---|
| Nomes do atributo do cliente | 250 caracteres | Permanente | Por meio de feed ou API. |
| ID de alias do atributo do cliente | 50 caracteres | Permanente | |
| Tamanho máximo de arquivo para cada upload de atributo do cliente usando o método HTTP | 100 MB | Permanente | |
| Tamanho máximo de arquivo para cada upload de atributo do cliente usando o método de FTP | 4 GB | Permanente | |
| Atributos do cliente com permissão para inscrição | 5 para [!DNL Target Standard] e 200 para [!DNL Target Premium] | Permanente | |
| Propriedades | 5,000 | Recomendado | |

{{$include /help/_includes/do-not-localize/r-troubleshooting-target/ai-augmented-target-limits.md}}
