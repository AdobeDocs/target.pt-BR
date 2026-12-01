---
keywords: Visão geral e referência
description: Saiba como usar o Adobe [!DNL Target] com o Adobe Campaign para otimizar conteúdo de email.
title: Integração do Target ao Adobe Campaign
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 605b8fe4-e32f-43bc-9131-245008b655e1
TQID: https://experienceleague.adobe.com/RMW9ijj8UqzrDr1-PKwwfw5aWfH4YmtSi1HR7rLDSZ4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '422'
ht-degree: 29%
---
# Integrar o [!DNL Target] ao Adobe Campaign {#campaign-target-integration}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como o [!DNL Target] e o [!DNL Adobe Campaign] trabalham juntos para otimizar o conteúdo de email, incluindo as limitações e as etapas para incluir uma oferta do [!DNL Target] em um email.

>[!ENDSHADEBOX]

O [!DNL Target] com [!DNL Adobe Campaign] otimiza o conteúdo do email. Uma oferta de redirecionamento é criada em [!DNL Target], e [!DNL Adobe Campaign] gerencia as ofertas de email. Por exemplo, diferentes ofertas podem ser exibidas para recipients do sexo masculino e feminino.

## Como funciona a integração {#how-it-works}

A integração ocorre quando o email é aberto. Quando o cliente abre o email, é feita uma chamada para [!DNL Target] e uma versão dinâmica do conteúdo é exibida. O conteúdo consiste em uma imagem estática compatível com todos os navegadores. [!DNL Target] rastreia a reação à oferta no nível da sessão ou do público-alvo, e esses dados estão disponíveis nos relatórios [!DNL Target].

[!DNL Target] pode rastrear os seguintes dados:

* Agente do usuário
* Endereço IP
* Localização geográfica
* Segmento associado à ID do visitante em [!DNL Target] (sujeito a aprovação legal)
* Dados do Datamart [!DNL Campaign]

Ambas as soluções são usadas para configurar diferentes partes da integração:

| Solução | Parte da integração |
|---|---|
| [!DNL Target] | A caixa bruta e a experiência |
| [!DNL Campaign] | A entrega |

>[!NOTE]
>
>Ao usar um rawbox e o [!DNL Target], consulte o aviso de segurança importante em [Criar listas de permissões que especificam hosts autorizados a enviar chamadas de mbox para o Target](/help/main/administrating-target/hosts.md#allowlist).

## Limitações {#limitations}

A integração tem as seguintes limitações:

* O conteúdo não pode ser personalizado porque somente uma imagem pode ser usada.
* O rastreamento não está consolidado em [!DNL Adobe Campaign].
* Não há experiência de usuário unificada.

## Antes de começar {#section_FF19BF1BCA064260930BF6C141313B0E}

Antes de [!DNL Adobe Campaign] ser usado para configurar as ofertas de email direcionadas, configure o seguinte em [!DNL Target]:

* Duas ou mais ofertas de redirecionamento [!DNL Target]

  Consulte [Criar oferta de redirecionamento](/help/main/c-experiences/c-manage-content/offer-redirect.md).

* Uma atividade [!DNL Target] com experiência para cada oferta e a [métrica de sucesso](/help/main/c-activities/r-success-metrics/success-metrics.md) desejada.

  Consulte [Redirecionar para um URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md).

Inicie a atividade em [!DNL Target] antes de configurar a parte [!DNL Campaign] da integração.

## Incluir uma oferta [!DNL Target] em um email [!DNL Adobe Campaign] {#section_B201BBE27A704E18AF0D553F35695837}

Uma oferta [!DNL Target] está incluída em um email em [!DNL Adobe Campaign] como uma imagem dinâmica veiculada por [!DNL Adobe Target].

1. Crie um email em [!DNL Adobe Campaign].

1. Nas propriedades do email, clique em **[!UICONTROL Incluir]** > **[!UICONTROL Imagem dinâmica fornecida pelo Adobe Target]**.

1. Selecione a imagem padrão nos ativos compartilhados.

1. Especifique o local (rawbox).

1. Adicione quaisquer outros parâmetros de tomada de decisão, como o gênero do destinatário.

1. Visualize o email, selecionando pelo menos um destinatário por cada oferta (nesse caso, um destinatário do sexo masculino e um do sexo feminino).

1. Em [!DNL Campaign], defina o servidor do Edge [!DNL Target] usado para controlar a atividade e o nome do locatário.

1. Especifique a conta externa usada para [!DNL Adobe Experience Cloud], para que os recursos em [!DNL Experience Cloud] possam ser acessados.

Para obter mais informações, consulte a documentação do [!DNL Adobe Campaign].

## Vídeo: Integrar [!DNL Target] com [!DNL Campaign] {#video}

>[!VIDEO](https://video.tv.adobe.com/v/3508010?captions=por_br)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-campaign-and-target.md}}
