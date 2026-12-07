---
keywords: direcionamento, móvel, dispositivos móveis do target, deviceatlas, iphone, modelos do iphone, atlas do dispositivo, displaywidth, largura de exibição, altura de exibição, tipo de dispositivo, displayheight, celular, tablet, modelo do dispositivo
description: Saiba como criar públicos-alvo no [!DNL Adobe Target] para dispositivos móveis de destino.
title: Posso definir visitantes como alvo com base nas opções de dispositivos móveis?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 73d5c80c-bfa2-4806-8c04-652781b70bf2
TQID: https://experienceleague.adobe.com/oCyCtd21XayR3G4ClrQwyqcrgyxS4nmUONE-iIwavOY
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '873'
ht-degree: 23%
---
# Dispositivo móvel {#mobile}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como direcionar dispositivos móveis em um público-alvo, como o direcionamento móvel funciona e o que considerar ao direcionar dispositivos específicos.

>[!ENDSHADEBOX]

A categoria [!UICONTROL Dispositivo móvel] do construtor de público-alvo destina-se a dispositivos móveis com base em parâmetros como dispositivo móvel, tipo de dispositivo, fornecedor de dispositivo, dimensões de tela e muito mais.

Por exemplo, para mostrar conteúdo diferente para usuários que visitam uma página usando um telefone e não para usuários que visitam usando um computador, selecione o público-alvo **[!UICONTROL Celular]** e selecione a opção **[!UICONTROL Is Celular]**. Em seguida, detalhes específicos importantes para a atividade podem ser adicionados, como o tipo de telefone e o tamanho da tela (em pixels).

## Criar um público-alvo que segmente dispositivos móveis {#create}

Crie o público-alvo para mostrar conteúdo diferente aos visitantes com base no dispositivo que eles usam.

1. Na interface [!DNL Target], clique em **[!UICONTROL Públicos-alvo]** > **[!UICONTROL Criar público]**.

1. Nomeie o público-alvo e adicione uma descrição opcional.

1. Arraste e solte o **[!UICONTROL Mobile]** no painel do construtor de público-alvo.

1. Clique em **[!UICONTROL Select]** e selecione uma das seguintes opções. Mais de uma propriedade de dispositivo móvel pode ser escolhida e várias seleções são unidas com um operador OU.

   * Nome de marketing do dispositivo
   * Modelo do dispositivo
   * Fornecedor do dispositivo
   * É dispositivo móvel
   * É celular
   * É tablet
   * SO
   * Altura de tela (px)
   * Largura de tela (px)

   >[!NOTE]
   >
   >O direcionamento por operadora de dispositivo móvel está disponível nas [configurações geográficas](/help/main/c-target/c-audiences/c-target-rules/geo.md#geo).

1. (Opcional) Configure regras adicionais para o público-alvo.

1. Clique em **[!UICONTROL Concluído]**.

A ilustração a seguir mostra um público-alvo direcionando visitantes que usam dispositivos móveis fabricados pela Google.

![Dispositivos móveis do Target](assets/target_mobile.png)

## Como funciona o direcionamento móvel {#how-it-works}

A definição de metas móvel é fornecida pelo [DeviceAtlas,](https://deviceatlas.com/device-data/user-agent-tester) um serviço de dotmobi. O DeviceAtlas é um amplo banco de dados de dispositivos móveis construídos em dados compilados a partir de diversas fontes, incluindo fabricantes e operadores de rede. Esses dados são então verificados, cruzados e validados para criar um banco de dados grande e preciso de dispositivos móveis.

A detecção do dispositivo é realizada pela análise das cadeias de caracteres Usuário-agente. Alguns fabricantes de dispositivo, como a Apple, desativam essa funcionalidade ao não fornecer informações suficientes no UA. Por exemplo, os dispositivos Apple não compartilham tokens específicos do modelo de dispositivo no UA. Como resultado, não é possível detectar modelos do iPhone (como iPhone 12 Pro, iPhone 12 e iPhone 11 Pro Max) usando um método simples baseado em palavras-chave.

### Parâmetros coletados para dispositivos Apple {#apple-parameters}

Para detectar iPhones e outros dispositivos Apple com precisão, o [!DNL Target] coleta dados adicionais usando os seguintes parâmetros:

| Parâmetro | Tipo | Descrição |
|--- |--- |--- |
| devicePixelRatio | String | Proporção entre pixels físicos e pixels independentes de dispositivo (dips) no navegador. Por exemplo, &quot;1,5&quot; ou &quot;2&quot; |
| screenOrientation | String | O dispositivo e o mecanismo JavaScript do navegador são compatíveis com a Orientação do dispositivo. Ela pode ser Paisagem ou Retrato. |
| webGLRenderer | String | Renderizador do navegador do driver gráfico. |

>[!NOTE]
>
>Os clientes que usam o Mobile SDK não precisam fazer nada para aplicar essa funcionalidade. Clientes usando at.js devem [atualizar para a nova versão at.js 1.5.0](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=pt-BR){target=_blank} (ou posterior).

Os clientes que usam uma integração personalizada (que não usa at.js ou o Mobile SDK) podem coletar esses parâmetros e passá-los como parâmetros da mbox.

## Considerações {#considerations}

Considere as informações a seguir ao direcionar dispositivos móveis.

### Dispositivos de direcionamento que executam o iOS 12.2 ou posterior

Devido às novas alterações introduzidas no iOS 12.2, a criação de um público-alvo com regras definidas pelo **[!UICONTROL Nome de Marketing do Dispositivo]** e pelo **[!UICONTROL Modelo do Dispositivo]** que especifica os Modelos do iPhone foi afetada. O [!DNL Target] não pode mais direcionar os usuários que têm iPhones com iOS 12.2 (ou posterior) instalado. No entanto, se esses usuários não tiverem o iOS 12.2 (ou posterior), o direcionamento por Modelo do iPhone continuará a funcionar corretamente.

A atualização do iOS 12.2 (ou posterior) não afeta a identificação dos seguintes modelos, pois eles não oferecem suporte à atualização para o iOS 12.2: iPhone, iPhone 3G, iPhone 3GS, iPhone 4, iPhone 4s, iPhone 5, iPhone 5c, iPad, iPad 2, iPad / Retina display, iPad Retina (4ª geração), iPod Touch 4 e iPod Touch 5.

### Dispositivos de direcionamento que executam o Safari 14.0.2 (ou posterior)

Ao usar regras para dispositivos móveis para direcionar dispositivos que executam o Safari versão 14.0.2 (ou posterior) no macOS, devido a um problema conhecido envolvendo os agentes de usuário e o DeviceAtlas da Apple, o [!DNL Target] identifica incorretamente o Safari em dispositivos Mac e iPad. Esse problema será resolvido no futuro.

### Scripts personalizados que substituem o agente do usuário {#custom-scripts-overwrite-user-agent}

O direcionamento do dispositivo móvel depende da cadeia de caracteres Usuário-Agente, portanto, qualquer script personalizado na página que modifica `navigator.userAgent` antes de [!DNL Target] lê-lo pode causar falha no direcionamento do dispositivo.

Se um site tiver um script personalizado que escute todos os eventos em vez do evento específico necessário, o script poderá interceptar involuntariamente um evento [!DNL Web SDK] e substituir `navigator.userAgent`. Como resultado, [!DNL Target] recebe informações incorretas do dispositivo em vez do dispositivo real do visitante, e a experiência esperada não é entregue.

Se o direcionamento do dispositivo móvel não estiver se comportando conforme esperado, verifique se algum script personalizado ou ouvinte de evento na página modificam `navigator.userAgent` e defina o escopo desses ouvintes da maneira mais restrita possível para que eles não interceptem involuntariamente eventos do [!DNL Target] ou do Web SDK.

## Vídeo de treinamento {#training-video}

+++ Criação de públicos-alvo

Este vídeo inclui informações sobre o uso de categorias de público-alvo:

* Criar públicos-alvo
* Definir categorias de públicos-alvo

>[!VIDEO](https://video.tv.adobe.com/v/3507774?captions=por_br)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-mobile.md}}
