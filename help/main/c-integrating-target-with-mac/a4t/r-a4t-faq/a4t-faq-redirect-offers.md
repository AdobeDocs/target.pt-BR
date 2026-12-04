---
keywords: perguntas frequentes; perguntas frequentes; analytics para target; a4T; redirecionar; oferta de redirecionamento; adobe-mc-sdid; adobe_mc_ref
description: Encontre respostas para perguntas sobre o uso de ofertas de redirecionamento ao usar o Analytics para [!DNL Target] (A4T). O A4T habilita os relatórios do Analytics para [!DNL Target] atividades.
title: Ofertas de redirecionamento - Perguntas frequentes sobre o A4T
feature: Analytics for Target (A4T)
role: Developer, User
level: Intermediate, Experienced
exl-id: 4706057f-bd8b-4562-94e0-be22b2e19297
TQID: 'https://experienceleague.adobe.com/hB-Umhf7zuD0T13ArxfxId2JA1SAi7siLBdPQklWLmA'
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
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1316'
ht-degree: 14%
---
# Ofertas de redirecionamento - Perguntas frequentes sobre o A4T {#a4t-faq-redirect-offers}

>[!BEGINSHADEBOX]

**Nesta página:** saiba mais sobre as respostas às perguntas frequentes sobre o uso de ofertas de redirecionamento em atividades que usam o [!DNL Analytics] como fonte de relatórios (A4T), incluindo os requisitos, os parâmetros de URL de redirecionamento e as discrepâncias de dados.

>[!ENDSHADEBOX]

Esta página responde perguntas frequentes sobre o uso de ofertas de redirecionamento quando o [!DNL Adobe Analytics] é usado como fonte de relatórios do [!DNL Adobe Target] (A4T).

## Suporte e requisitos

+++ Suporte para ofertas de redirecionamento no A4T

[!DNL Analytics for Adobe Target] (A4T) dá suporte a [ofertas de redirecionamento](/help/main/c-experiences/c-manage-content/offer-redirect.md#task_33C80CD722564303B687948261484F94) com as seguintes implementações.

| Implementação | Suporte |
|---|---|
| [!DNL at.js] | Sim. A implementação deve atender aos requisitos mínimos listados em &quot;Requisitos mínimos para ofertas de redirecionamento com A4T&quot; para usar ofertas de redirecionamento em atividades que usam o [!DNL Analytics] como fonte de relatórios. |
| [!DNL Adobe Experience Platform Web SDK] | Sim. O A4T por meio do [!DNL Platform Web SDK] é compatível com as ofertas de redirecionamento. |

+++

+++ Requisitos mínimos para ofertas de redirecionamento com A4T

A implementação deve atender aos seguintes requisitos mínimos:

* [!DNL Experience Cloud Visitor ID Service]: [!DNL visitorAPI.js] versão 2.3.0 ou posterior.
* [!DNL Adobe Analytics]: [!DNL appMeasurement.js] versão 2.1.
* [!DNL Adobe Target]: [!DNL at.js] versão 1.6.2 ou posterior.

As três bibliotecas devem ser incluídas na página com a oferta de redirecionamento e na página para a qual o visitante será redirecionado.

+++

+++ Suporte para o Visual Experience Composer e o Experience Composer baseado em formulário

Sim, o [[!UICONTROL Visual Experience Composer]](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) e o [[!UICONTROL Experience Composer baseado em formulário]](/help/main/c-experiences/form-experience-composer.md) são compatíveis com o [!DNL at.js] e com o [!DNL Platform Web SDK], desde que as ofertas de redirecionamento integradas sejam usadas.

Quando o código personalizado é usado para o redirecionamento, os dois novos parâmetros associados às URLs de redirecionamento (`adobe_mc_sdid` e `adobe_mc_ref`, explicados em [Parâmetros de URL de redirecionamento](#redirect-url-parameters)) devem ser preenchidos.

+++

+++ Ofertas de redirecionamento personalizadas ou do HTML

Não, uma oferta de redirecionamento interna deve ser usada para atividades que usam [!DNL Analytics] como fonte de relatórios (A4T). Isso se aplica a [!DNL at.js] e a [!DNL Platform Web SDK]. Da perspectiva do [!DNL Target], as ofertas do HTML são opacas: [!DNL Target] não pode saber que uma determinada parte do HTML contém JavaScript que instancia um redirecionamento.

+++

## Redirecionar parâmetros de URL {#redirect-url-parameters}

+++ Novos parâmetros de sequência de consulta adicionados aos URLs de redirecionamento

Os seguintes parâmetros de cadeia de caracteres de consulta estão associados a ofertas de redirecionamento:

| Parâmetro | Descrição |
|--- |--- |
| `adobe_mc_sdid` | O parâmetro `adobe_mc_sdid` passa a Id de Dados Complementares (SDID) e a Id de Organização da Experience Cloud da página padrão para a nova página. Essas IDs permitem que o A4T &quot;identifique&quot; ao mesmo tempo a solicitação do [!DNL Target] na página padrão com a solicitação do [!DNL Analytics] na página nova.<br>O formato esperado para passar sdid na URL (para aplicativos híbridos ou de um aplicativo para o site ou de um site para outro) é `ex. adobe_mc_sdid=SDID=123\|MCORGID=123456789@AdobeOrg\|TS=1498569322` |
| `adobe_mc_ref` | O parâmetro `adobe_mc_ref` passa o URL de referência da página padrão para a página nova. Quando usado com o AppMeasurement.js versão 2.1 (ou posterior), [!DNL Analytics] usa esse valor de parâmetro como a URL de referência na nova página. |

Esses parâmetros são adicionados automaticamente aos URLs de redirecionamento quando as ofertas de redirecionamento integradas no VEC e no Experience Composer baseado em formulário são usadas e o serviço de ID do visitante é implementado na página. Quando o código de redirecionamento personalizado é usado no VEC ou no Form-Based Composer, esses parâmetros devem ser passados com o código personalizado.

+++

+++ Por que o URL de referência deve ser passado para a nova página

Suponha que um visitante clique em um link em [!DNL `www.google.com`] na página inicial de um site (`www.mysite.com/index.html`) no qual uma atividade de redirecionamento está ao vivo e será redirecionado para uma nova página (`www.mysite.com/index2.html`).

Anteriormente, a solicitação [!DNL Analytics] na nova página relatava uma URL de referência de [!DNL `www.mysite.com/index.html`] em vez de [!DNL `www.google.com`]. Isso causava a geração de relatórios imprecisos no [!DNL Analytics] associados aos URLs de referência (relatórios de canal de marketing, por exemplo). Os relatórios perderam o fato de que a visita veio de [!DNL `www.google.com`].

Com o [!DNL at.js] versão 0.9.6 (ou posterior) e o [!DNL AppMeasurement.js] 2.1 (ou posterior), a solicitação do [!DNL Analytics] na nova página relata uma URL de referência do [!DNL `www.google.com`].

+++

+++ Servidores da Web removendo os parâmetros dos URLs

Trabalhe com a equipe de TI para que os parâmetros `adobe_mc_sdid` e `adobe_mc_ref` sejam incluídos na lista de permissões.

+++

+++ Atividade de redirecionamento sem o A4T e sem os parâmetros extras

Use um redirecionamento codificado personalizado se todos os itens a seguir se aplicarem:

* O A4T não é usado com a atividade de redirecionamento.
* O serviço de ID de visitante está implementado.
* Os parâmetros não devem ser adicionados automaticamente aos URLs.

No entanto, como prática recomendada, o parâmetro `adobe_mc_ref` pode ser mantido na URL para relatar as informações do referenciador a [!DNL Analytics] corretamente.

+++

+++ Codificação de URL duplo dos parâmetros adobe_mc_ref e adobe_mc_sdid

Quando o A4T e ofertas de redirecionamento são usados, o [!DNL Target] anexa os parâmetros `adobe_mc_ref` e `adobe_mc_sdid` à URL. Esses valores já estão codificados por URL. Na maioria das vezes, tudo funciona conforme o esperado. No entanto, alguns clientes podem ter balanceadores de carga ou servidores da Web que tentam codificar os parâmetros da cadeia de caracteres de consulta mais uma vez.

Com essa codificação dupla, a API de visitante não pode extrair o valor SDID ao tentar decodificar o valor `adobe_mc_sdid` e gerar um novo SDID. Esse processo resulta no envio de valores SDID incorretos para [!DNL Target] e [!DNL Analytics], além de uma divisão desigual para redirecionamentos nos relatórios [!DNL Analytics].

A [!DNL Adobe] recomenda conversar com a equipe de TI para garantir que `adobe_mc_ref` e `adobe_mc_sdid` sejam transformados para que esses valores não sejam transformados de forma alguma.

+++

## Discrepâncias e contagens de dados

+++ Discrepâncias de dados entre o A4T e o Analytics

Algumas discrepâncias de dados são esperadas. Para obter mais informações, consulte [Variações de dados esperadas entre o Target e o Analytics ao usar ou não o A4T](/help/main/c-integrating-target-with-mac/a4t/understanding-expected-data-variances.md).

+++

+++ Minimizar discrepâncias na distribuição de tráfego com ofertas de redirecionamento em atividades do A4T

Um número limitado de clientes relatou graus mais altos de variação na distribuição de tráfego ao usar ofertas de redirecionamento em atividades configuradas com o **[!UICONTROL Analytics for Target]** (A4T).

Considere o seguinte:

* Uma ordem incorreta de chamadas [!DNL Target] e [!DNL Analytics] pode ser responsável por graus mais altos de variação.

  A chamada [!DNL Target] deve preceder a chamada [!DNL Analytics] na página de origem (onde o redirecionamento ocorre) e na página de destino (onde o redirecionamento termina).

* Certifique-se de que as ofertas de redirecionamento sejam usadas nas atividades de redirecionamento do A4T.
* Se houver várias solicitações de local [!DNL Target] na página de origem (onde o redirecionamento ocorre), o [!DNL Adobe] recomenda executar a atividade de redirecionamento na primeira solicitação de local [!DNL Target].

  Executar a atividade de redirecionamento na primeira solicitação de localização [!DNL Target] reduz as chances de qualquer qualificação de atividade ocorrer em outras solicitações de localização [!DNL Target] e ser contada no relatório. Os visitantes redirecionados não precisam ser contados nos relatórios de outras atividades, pois não veem as experiências.

+++

+++ Exibições de página contadas na página original e na página de redirecionamento

Quando a at.js versão 1.6.3 ou posterior é usada, contar exibições de página em ambas as páginas não é um problema. Essa condição de corrida afeta apenas os clientes que usam versões anteriores. A equipe do [!DNL Target] mantém duas versões do at.js: a versão atual e a segunda versão mais recente. Atualize o at.js conforme necessário para garantir que uma [versão com suporte](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=pt-BR){target=_blank} esteja em execução.

Com uma versão anterior não compatível do at.js, pode ocorrer uma condição de corrida que faz com que a chamada do [!DNL Analytics] seja acionada antes que o redirecionamento seja executado na primeira página. Essa situação pode fazer com que as exibições de página na página original e na página de redirecionamento sejam contadas. Isso resulta em uma visualização de página extra na primeira página, quando o visitante nunca &quot;viu&quot; realmente essa primeira página.

Recomendam-se as seguintes práticas:

* Use o Experience Composer baseado em formulário para criar uma atividade de redirecionamento, para aumentar a velocidade do redirecionamento da página devido ao local em que o código é executado na página.
* Crie uma oferta de redirecionamento para cada experiência, até mesmo a experiência padrão, em que o redirecionamento retornaria a página original. Criar uma oferta de redirecionamento para cada experiência garante que, se ocorrer uma contagem incorreta, ela ocorra em todas as experiências. Os relatórios e as análises ainda são válidos para o teste.

Um motivo para usar ofertas de redirecionamento para todas as experiências na atividade, incluindo a experiência padrão (controle), é colocar as mesmas condições em todas as experiências. Por exemplo, se a experiência padrão não tiver uma oferta de redirecionamento, mas as outras experiências tiverem ofertas redirecionadas, a velocidade da experiência sem a oferta de redirecionamento terá uma vantagem inerente.

O redirecionamento de ofertas é recomendado apenas para cenários temporários, como testes. O redirecionamento de ofertas não é recomendado para cenários permanentes, como personalização. Depois que o &quot;vencedor&quot; for determinado, remova o redirecionamento para melhorar o desempenho do carregamento da página.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-redirect-offers.md}}
