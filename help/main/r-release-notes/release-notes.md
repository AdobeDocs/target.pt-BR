---
keywords: notas de versão;novos recursos;versões;atualizações;atualizar;versão;aprimoramento;aprimoramentos;correções;correções de erros;atualizações;atualizações atuais;release notes;new features;releases;updates;update;release;enhancement;enhancements;fixes;bug fixes;updates;current updates
description: Saiba mais sobre os novos recursos, melhorias e correções incluídos na versão atual do [!DNL Adobe Target], incluindo SDKs, APIs e bibliotecas JavaScript.
landing-page-description: Saiba mais sobre os novos recursos, melhorias e correções incluídos na versão atual do [!DNL Adobe Target].
short-description: Saiba mais sobre os novos recursos, melhorias e correções incluídos na versão atual do [!DNL Target].
title: O que está incluído na versão atual?
feature: Release Notes
exl-id: 3ffead4f-113c-4153-b0b1-fc2aff710063
TQID: 'https://experienceleague.adobe.com/-Unx6cVsw3wch2LJgPtvBYPe-10rdpiJ4v9F7tMSP08'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 32d9f9b0ebb37f558bce5ea327eba5c7388cfd20
workflow-type: tm+mt
source-wordcount: '689'
ht-degree: 24%
---
# Notas de versão do [!DNL Target] (atuais)

Explore os recursos, aprimoramentos e correções mais recentes no [!DNL Adobe Target]. Essas notas de versão também abrangem atualizações para APIs do [!DNL Target], SDKs, o [!DNL Adobe Experience Platform Web SDK], at.js e outros componentes da plataforma, quando aplicável.

[!BADGE Novo]{type=Positive} marca um novo recurso ou um aprimoramento. Os números de edição, como TGT-12345, são para uso interno [!DNL Adobe].

## [!DNL Target Standard/Premium] 26.11.1 (12 de novembro de 2026)

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Pontos de entrada de colaborador adicionados à lista de Atividades</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Coworker entry points in the Activities list here, for example <p><img src="assets/do-not-localize/coworker-entry-points.gif"></p> -->
<p>Se sua organização tiver acesso a [!DNL Coworker], a lista <strong>Atividades</strong> agora incluirá um botão <strong>Revisar meus testes</strong> ao vivo e um menu <strong>Perguntar ao Colaborador</strong> para cada atividade. Use-os para que o [!DNL Coworker] analise suas atividades online ou responda a perguntas sobre uma atividade específica.</p>
<p>Para obter mais informações, consulte a <a href="../c-activities/activities.md#coworker">Lista de atividades</a>.</p>
<p>Referência do problema: TGT-56536</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.10.2 (15 de outubro de 2026)

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Suporte ao Safari adicionado ao Adobe Target</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Safari overlay in the VEC here, for example <p><img src="assets/do-not-localize/safari-support.gif"></p> -->
<p>[!DNL Target] O agora é compatível com o navegador [!DNL Safari]. Observe que o Visual Experience Composer e [!DNL Enhanced Experience Composer] não são suportados no [!DNL Safari]. Como resultado, uma sobreposição agora aparece no [!DNL VEC] para notificar os usuários que eles devem alternar para [!DNL Chrome] para usar o editor.</p>
<p>Para obter mais informações, consulte os <a href="../c-experiences/c-visual-experience-composer/visual-experience-composer.md#browser-requirements">requisitos do navegador</a>.</p>
<p>Referência do problema: TGT-55853</p>
</td>
</tr>
</tbody>
</table>

| Área | Correção | Problema |
|---|---|---|
| [!UICONTROL Atividades] | **Configurações de meta incorretas exibidas na Visão geral da atividade**<br> Correção de um problema no qual as configurações de meta exibidas na página **[!UICONTROL Visão geral]** de uma atividade estavam incorretas. Por exemplo, `https://` foi adicionado à URL da página, e a condição **[!UICONTROL URL contém]** não foi exibida, mesmo que a configuração de meta real estivesse correta. | TGT-56326 |
| [!UICONTROL Recomendações] | **Recomendações de backup exibidas após a atualização de uma promoção em uma atividade online**<br> Correção de um problema em que a edição de uma promoção em uma atividade online [!DNL Recommendations] fazia com que [!DNL Target] criasse novas promoções e unidades de recomendação, mesmo que nada mudasse em sua definição. | TGT-56369 |
| [!UICONTROL Relatórios] | **Predefinições de relatório excluídas após duas semanas**<br> Correção de um problema no qual as predefinições de relatório salvas pelos usuários para uma atividade eram excluídas automaticamente após aproximadamente duas semanas. | TGT-56374 |

## [!DNL Target Standard/Premium] 26.10.1 (13 de outubro de 2026)

| Área | Correção | Problema |
|---|---|---|
| [!UICONTROL Análises para Destino] | **Falha no relatório do A4T com um erro &quot;Algo deu errado&quot;**<br> Correção de um problema em que as atividades do [!DNL A4T] que usam um conjunto de relatórios recém-adicionado exibiam um erro &quot;Algo deu errado&quot; no relatório [!DNL Target] em vez de resultados. Clicar em **[!UICONTROL Exibir no Analytics]** também exibiu uma mensagem &quot;Conjunto de relatórios incompatível&quot; com informações de classificação [!DNL Analytics for Target] ausentes. | TGT-56389 |
| [!UICONTROL Visual Experience Composer] (VEC) | **Raw HTML exibido em vez do nome da oferta para [!DNL Experience Fragments] entregue por meio de uma mbox**<br> Correção de um problema em que o painel **[!UICONTROL Modificações]** exibia HTML/código bruto em vez do nome da oferta quando um [!DNL Experience Fragment] era entregue por meio de uma mbox. | TGT-56241 |

## Atualizações sensíveis ao tempo que você precisa saber {#time-sensitive}

>[!IMPORTANT]
>
>Para atualizações com limite de tempo relacionadas ao [!DNL Adobe Target] e à sua implementação, o [!DNL Adobe] fornece notas de versão e documentação detalhadas por meio do [!UICONTROL Experience League]. Analise os seguintes destaques principais, que são relevantes para a sua implementação.

### Desativação da alternância de versão da interface do usuário [!DNL Target]

Para obter mais informações, consulte [[!DNL Target] Perguntas frequentes sobre atualização da interface](/help/main/c-intro/updated-ui-faq.md).

## Recursos adicionais

| Recurso | Detalhes |
|---|---|
| [Notas de versão: SDK da Web da Platform Experience do Adobe Target](https://experienceleague.adobe.com/docs/experience-platform/edge/release-notes.html?lang=pt-BR) | Detalhes sobre alterações em cada versão do SDK da Web da plataforma. |
| [Detalhes da versão da at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=pt-BR){target=_blank} | Detalhes sobre alterações em cada versão da biblioteca at.js de JavaScript do [!DNL Adobe Target]. |
| [Alterações de documentação](/help/main/r-release-notes/doc-change.md) | Informações detalhadas sobre atualizações neste manual que não estão incluídas nas notas de versão. |
| [Notas de versão para versões anteriores](/help/main/r-release-notes/release-notes-for-previous-releases.md) | Informações sobre novos recursos e melhorias feitas em versões anteriores do Target Standard e do Target Premium. |
| [Notas de versão da Adobe Experience Cloud](https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=pt-BR){target=_blank} | As notas de versão mais recentes da Adobe Experience Cloud. |

## Informações de pré-lançamento {#section_5D588F0415A2435B851A4D0113ACA3A0}

Os recursos a seguir permitem ver as novidades previstas para a próxima versão do [!DNL Target].

| Recurso | Detalhes |
|---|---|
| [Atualização de produtos prioritários da Adobe](https://www.adobe.com/br/subscription/priority-product-update.html){target=_blank} | Receba notificações antecipadas sobre futuros aprimoramentos de produtos para o [!DNL Target] e outras soluções da [!DNL Adobe Experience Cloud]. |
| [Notas de versão do Target - Pré-lançamento](/help/main/r-release-notes/target-release-notes.md){target=_blank} | Informações sobre os lançamentos do [!DNL Target] do mês atual, incluindo informações de pré-lançamento. |
