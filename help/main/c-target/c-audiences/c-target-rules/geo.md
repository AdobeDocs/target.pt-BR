---
keywords: direcionamento, a4t, geografia, geolocalização, precisão de geolocalização, país, estado, cidade, CEP, dma, operadora de celular, códigos de cidade, códigos de região, códigos de país, códigos metropolitanos, scripts de perfil, scripts de perfil de geolocalização, dispositivos móveis de geolocalização
description: Saiba como criar públicos no [!DNL Adobe Target] para direcionar usuários com base em sua localização geográfica.
title: Posso definir visitantes como alvo com base na localização?
feature: Audiences
role: User, Developer
level: Intermediate
solution: Target,Analytics
exl-id: e4a71a4d-e8f3-4f94-a1a7-fd250f4d5095
TQID: https://experienceleague.adobe.com/1ksd0-jtTMia-wqAfr6SxPqGVgd9t17dKSEyYrfYp1U
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1106'
ht-degree: 21%
---
# Geografia {#geo}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como direcionar usuários em um público-alvo com base em sua localização geográfica, como é preciso o direcionamento geográfico e como usar informações geográficas em scripts de perfil e tokens.

>[!ENDSHADEBOX]

Os parâmetros de localização geográfica direcionam atividades e experiências com base na geografia dos visitantes. Os visitantes podem ser incluídos ou excluídos com base no país, estado/província, cidade, código postal/CEP, latitude, longitude, DMA ou operadora de celular. Esses dados são enviados a cada solicitação [!DNL Target] e baseiam-se no endereço IP do visitante. Esses parâmetros são selecionados como qualquer outro valor de direcionamento.

## Criar um público-alvo com geolocalização {#create}

Crie o público-alvo para incluir ou excluir visitantes com base em de onde eles acessam uma atividade.

1. Na interface [!DNL Target], clique em **[!UICONTROL Públicos-alvo]** > **[!UICONTROL Criar público]**.

1. Nomeie o público-alvo e adicione uma descrição opcional.

1. Arraste e solte **[!UICONTROL Geo]** no painel do construtor de público-alvo.

1. Clique em **[!UICONTROL Selecionar]** e selecione uma destas opções:

   * **[!UICONTROL País/Região]**
   * **[!UICONTROL Estado]**
   * **[!UICONTROL Cidade]**
   * **[!UICONTROL CEP]**
   * **[!UICONTROL Longitude]**
   * **[!UICONTROL Latitude]**
   * **[!UICONTROL DMA]**
   * **[!UICONTROL Operadora de celular]**

1. Especifique um operador e o valor apropriado.

1. (Opcional) Configure regras adicionais para o público-alvo.

1. Clique em **[!UICONTROL Concluído]**.

A ilustração a seguir mostra um público-alvo que direciona os usuários que acessam a atividade de uma latitude maior que 44° e de uma longitude menor que 22°.

![imagem target_geo](assets/target_geo.png)

### Como as informações geográficas são determinadas {#geo-determined}

As informações geográficas de um visitante são determinadas a partir do endereço IP de origem de uma solicitação de localização do [!DNL Target] (solicitação de mbox). A resolução “IP para informações geográficas” é feita para a primeira chamada de uma nova sessão. Isso significa que, se o endereço IP de um visitante mudar durante uma sessão, as informações geográficas ainda serão baseadas no endereço IP da primeira chamada.

Para **[!UICONTROL Operadora de celular]**, [!DNL Target] usa os dados de registro do endereço IP (que possui o bloco de endereços IP) para determinar a operadora de celular apropriada usando [Códigos de País Móveis (MCC) e Códigos de Rede Móveis (MNC)](https://www.mcc-mnc.com).

## Precisão {#accuracy}

A precisão do geolocalização depende de vários fatores:

* As conexões de Wi-Fi estão mais precisas que as redes de celular. As conexões de rede baseada em torres de celular podem ser menos precisas que as conexões com fio ou Wi-Fi.
* Quando um visitante estiver usando uma conexão de dados de celular, a precisão da geolocalização pode ser afetada pelo local, relacionamento de dados do provedor com [DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester) e outros fatores.
* O endereço IP de um visitante pode estar mapeado para o local do ISP do visitante, que pode não ser o mesmo que o local real do visitante.

Alguns problemas de localização geográfica móvel podem ser resolvidos usando a [API de Localização Geográfica](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API).

A tabela a seguir mostra a precisão das informações geográficas baseadas em IP de [DigitalEnvoy](https://www.digitalelement.com/solutions/) para conexões de Internet com fuio ou Wi-Fi. A precisão global é de mais de 99,9% no nível do país e de até 97% no nível da cidade. As informações de precisão não se aplicam a redes baseadas em torre de celular.

| País | Estado | Cidade | Região |
|--- |--- |--- |--- |
| BR | 99.99% | 96% | 94% |
| Canadá | 99.99% | 96% | 94% |
| Europa | 99.99% |  |  |
| Reino Unido | 99.99% |  | 87% |
| Alemanha | 99.99% | 95% | 93% |
| Escandinávia | 99% | Próximo de 90 | Próximo de 85 |
| Espanha | 99.99% | Em torno de 90% | Entre 85 e 90 |
| Ásia | 99% | Próximo de 95 | Próximo de 90 |
| Japão | 99.99% | Próximo de 95 | Próximo de 90 |
| Austrália | 99.99% | 94% | 91% |

## Usar informações geográficas em scripts e tokens de perfil {#profile-scripts-tokens}

As informações geográficas podem ser usadas em scripts de perfil, e os valores `profile.geolocation` podem ser usados diretamente como tokens em ofertas, plug-ins e outros locais.

| Valor | Script de perfil | Token |
| --- | --- | --- |
| País | `profile.geolocation.country` | `${profile.geolocation.country}` |
| Estado | `profile.geolocation.state` | `${profile.geolocation.state}` |
| Cidade | `profile.geolocation.city` | `${profile.geolocation.city}` |
| Código postal | `profile.geolocation.zip` | `${profile.geolocation.zip}` |
| DMA | `profile.geolocation.dma` | `${profile.geolocation.dma}` |
| Nome do domínio | `profile.geolocation.domainName` | `${profile.geolocation.domainName}` |
| Nome do ISP | `profile.geolocation.ispName` | `${profile.geolocation.ispName}` |
| Velocidade da conexão | `profile.geolocation.connectionSpeed` | `${profile.geolocation.connectionSpeed}` |
| Operadora de celular | `profile.geolocation.mobileCarrier` | `${profile.geolocation.mobileCarrier}` |
| Latitude | | `${profile.geolocation.latitude}` |
| Longitude | | `${profile.geolocation.longitude}` |

Por exemplo, uma expressão de definição chamada &quot;Da América do Norte&quot; pode ser escrita com o seguinte código:

`return profile.geolocation.country == 'united states' || profile.geolocation.country == 'canada' || profile.geolocation.country == 'mexico';`

## Perguntas frequentes sobre geolocalização {#faq}

As perguntas a seguir são frequentes sobre geolocalização.

+++ Como posso especificar a latitude e a longitude?

* O valor de latitude e longitude deve ser um valor numérico em graus.
* O valor de latitude e longitude pode ter uma precisão máxima de cinco casas decimais.
* O valor de latitude deve estar entre -90 e 90.
* O valor de longitude deve estar entre -180 e 180.

+++

+++ Como a geolocalização funciona em dispositivos móveis?

A maioria dos usuários de dispositivos móveis acessa o conteúdo via WiFi, o que significa que o direcionamento geográfico baseado em IP de [!DNL Target] é tão preciso quanto em um desktop. As conexões baseadas em torre de célula podem ser menos precisas, pois o endereço IP do visitante se baseia na torre em que o sinal está sendo captado. Alguns problemas de localização geográfica móvel podem ser resolvidos usando a [API de Localização Geográfica](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API).

+++

+++ Como o recurso geográfico trata visitantes da AOL?

Devido à forma como o AOL faz proxy de seu tráfego, [!DNL Target] só pode direcioná-lo em um nível de país. Por exemplo, uma campanha direcionada à França direciona com sucesso os usuários da AOL na França. Mas uma campanha direcionada a Paris não tem como alvo os usuários da AOL em Paris. Para direcionar especificamente os usuários da AOL, defina o campo Região como &quot;aol&quot;. Por exemplo, os usuários da AOL dos EUA podem ser direcionados especificando duas condições de direcionamento: o país corresponde exatamente a &quot;estados unidos&quot; e a região corresponde exatamente a &quot;aol&quot;.

+++

+++ Que nível de granularidade de localidade é fornecido pelo geolocalização?

* País - global
* Estado/município/região - global
* Cidade - global
* CEP/código postal - EUA, Alemanha, Canadá
* DMA/ITV (Reino Unido) - EUA, Reino Unido
* Operadora de celular - global

+++

+++ Como as atividades podem ser testadas como se o visitante viesse de um local diferente?

* **at.js 1.*x***: substitua o endereço IP por um endereço IP de um local diferente usando o parâmetro de URL `mboxOverride.browserIp`. Por exemplo, se uma empresa está no Reino Unido, mas sua campanha global é direcionada a visitantes em Auckland, Nova Zelândia, use este estilo de URL, assumindo que `60.234.0.39` é um endereço IP em Auckland:

  `https://www.mycompany.com?mboxOverride.browserIp=60.234.0.39`

  Limpe os cookies antes de testar a atividade.

  >[!NOTE]
  >
  >Somente a at.js 1.*x* oferece suporte a `mboxOverride.browserIp`. Esta funcionalidade não é suportada no at.js 2.*x*.

* **at.js 2.*x***: para substituir o endereço IP por at.js 2.*x*, instale uma extensão/plug-in de navegador (como o Cabeçalho X-Forwarded-For para Chrome ou Firefox). Essa extensão passa o cabeçalho x-forwarded-for nas solicitações da página.

+++

+++ Como territórios, como Porto Rico e Hong Kong, são mapeados dentro da estrutura de geolocalização?

Porto Rico, Hong Konge outros territórios são tratados como valores de &quot;País&quot; separados.

+++

+++ O [!DNL Target] captura (e armazena) informações como CEP quando a atividade é direcionada com recursos de direcionamento por localização geográfica?

Não, o [!DNL Target] usa dados geográficos somente durante a sessão e, em seguida, os dados são descartados.

+++

## Vídeo de treinamento {#training-video}

+++ Criação de públicos-alvo

Este vídeo inclui informações sobre o uso de categorias de público-alvo:

* Criar públicos-alvo
* Definir categorias de públicos-alvo

>[!VIDEO](https://video.tv.adobe.com/v/3507774?captions=por_br)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-geo.md}}
