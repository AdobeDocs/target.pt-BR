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
source-git-commit: 7e6fdc08939caf6dfa19d5d414bfa555ac56749c
workflow-type: tm+mt
source-wordcount: '1165'
ht-degree: 14%
---
# Notas de versão do [!DNL Target] (atuais)

Explore os recursos, aprimoramentos e correções mais recentes no [!DNL Adobe Target]. Essas notas de versão também abrangem atualizações para APIs do [!DNL Target], SDKs, o [!DNL Adobe Experience Platform Web SDK], at.js e outros componentes da plataforma, quando aplicável.

Os números de edição, como TGT-12345, são para uso interno [!DNL Adobe].

## [!DNL Target Standard/Premium] 26.12.2 (11 de dezembro de 2026)

<table>
<thead>
<tr>
<th><strong>Prioridades acionáveis adicionadas ao menu Atividades</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>A nova página <strong>Prioridades acionáveis</strong> centraliza as situações na sua conta [!DNL Target] que exigem uma decisão ou uma ação, o que elimina a necessidade de examinar cada atividade individualmente. O [!DNL Target] analisa os dados da sua conta diariamente e exibe cada situação detectada como um cartão que os descreve e recomenda a próxima etapa.</p>
<ul>
<li>A guia <strong>Precisa de atenção</strong> identifica os testes ao vivo que estão prontos para uma decisão, que estão em tendência de ganhar ou que provavelmente não produzirão um resultado conclusivo.</li>
<li>A guia <strong>Candidatos a Teste</strong> identifica locais de alto tráfego que nenhuma atividade usa e recursos de personalização que sua conta ainda não usa.</li>
<li>A guia <strong>Limpeza</strong> lista os públicos salvos que não são mais modificados ou usados, para que você possa reutilizá-los ou excluí-los.</li>
<li>Nos cartões, você pode diagnosticar um teste, criar um teste ou revisar os públicos-alvo não utilizados com o [!DNL Coworker].</li>
</ul>
<p>Para acessar esta página, selecione <strong>Atividades</strong> &gt; <strong>Prioridades acionáveis</strong>.</p>
<p>Para obter mais informações, consulte a <a href="../c-activities/actionable-priorities.md">página de prioridades acionáveis</a>.</p>
<p>Referência do problema: TGT-56868</p>
</td>
</tr>
</tbody>
</table>

<!--
<table>
<thead>
<tr>
<th><strong>Recommendations added to the Experiment Status Banner</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>The Experiment Status Banner on the <strong>AI Insights</strong> tab of eligible manual A/B activities now shows the status of the activity, recommendations, and warnings to help you decide what to do next. It replaces the previous conclusiveness and estimated time banner.</p>
<ul>
<li>The status shows the statistical significance, the leading experience, and the estimated time to significance.</li>
<li>Recommendations suggest, for example, deploying the winning experience or stopping an activity that is unlikely to reach significance.</li>
<li>Warnings flag issues such as missing views or outcomes, slowed traffic, or high negative lift.</li>
</ul>
<p>The advice is informational only. [!DNL Target] does not stop an activity or deploy an experience automatically.</p>
<p>Issue reference: TOP-6063</p>
</td>
</tr>
</tbody>
</table>
-->

<table>
<thead>
<tr>
<th><strong>Adição de mensagens de erro de teste de conexão e upload aos feeds do Recommendations</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot of the Test Connection button and the feed details panel here -->
<p>[!DNL Target] O agora fornece comentários mais detalhados sobre os uploads do feed do [!DNL Recommendations]. Quando um carregamento falha ou é importado apenas parcialmente, a interface do usuário do [!DNL Target] indica a causa do problema e a próxima etapa recomendada, que ajuda a resolver problemas de feed antes que eles afetem suas recomendações.</p>
<ul>
<li>Um botão <strong>Testar Conexão</strong> verifica se [!DNL Target] pode acessar o feed antes de salvá-lo.</li>
<li>Os detalhes do Feed mostram a última tentativa de upload, os itens com falha de uma importação parcial com o motivo de cada falha e o histórico de upload do feed.</li>
<li>Se sua organização tiver acesso a [!DNL Coworker], <strong>Peça ajuda ao colega</strong> para corrigir o erro.</li>
</ul>
<p>Para obter mais informações, consulte <a href="../c-recommendations/c-products/feed-statuses.md#upload-errors">Descobrir por que um feed falhou</a>.</p>
<p>Referência do problema: TAPER-8762</p>
</td>
</tr>
</tbody>
</table>

| Área | Alteração | Problema |
|---|---|---|
| [!UICONTROL Relatórios] | **Sobreposição de segmentos no painel lateral de relatórios de segmentos automatizados**<br> Correção de um problema em que os detalhes do segmento no painel lateral do relatório de segmentos automatizados se sobrepunham, tornando-os ilegíveis. | TGT-56780 |

## [!DNL Target Standard/Premium] 26.12.1 (3 de dezembro de 2026)

<table>
<thead>
<tr>
<th><strong>Adição do menu Colaborador às bibliotecas de Públicos-alvo e Ofertas</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Se sua organização tiver acesso a [!DNL Coworker], cada público-alvo na biblioteca <strong>Públicos-alvo</strong> e cada oferta de código na biblioteca <strong>Ofertas</strong> agora terá um menu <strong>Pergunte ao Colaborador</strong>. Escolha uma pergunta para abrir [!DNL Coworker] com um prompt sobre o público ou a oferta selecionada, ou escolha o último item para iniciar um chat com o público ou a oferta como contexto.</p>
<ul>
<li>Para públicos-alvo criados no [!DNL Target], o menu ajuda a explicar as regras de um público-alvo, criar uma cópia aprimorada, encontrar públicos-alvo duplicados ou sobrepostos e verificar onde um público-alvo é usado. Para obter mais informações, consulte <a href="../c-target/c-audiences/audiences.md#coworker">Usar o Co-worker da lista de Públicos-alvo</a>.</li>
<li>Para ofertas de código, o menu ajuda a verificar se há erros em uma oferta, gravar variantes de teste A/B, personalizar uma oferta para seus públicos, copiar uma oferta para outro espaço de trabalho e verificar onde uma oferta é usada. Para obter mais informações, consulte <a href="../c-experiences/c-manage-content/assets-working.md#coworker">Usar o Coworker da biblioteca de Ofertas de Código</a>.</li>
</ul>
<img src="../r-release-notes/assets/offer-coworker.gif">
<p>Referência do problema: TGT-56798</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.11.1 (12 de novembro de 2026)

<table>
<thead>
<tr>
<th><strong>Pontos de entrada de colaborador adicionados à lista de Atividades</strong><br/></th>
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
<th><strong>Suporte ao Safari adicionado ao Adobe Target</strong><br/></th>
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

| Área | Alteração | Problema |
|---|---|---|
| [!UICONTROL Atividades] | **Configurações de meta incorretas exibidas na Visão geral da atividade**<br> Correção de um problema no qual as configurações de meta exibidas na página **[!UICONTROL Visão geral]** de uma atividade estavam incorretas. Por exemplo, `https://` foi adicionado à URL da página, e a condição **[!UICONTROL URL contém]** não foi exibida, mesmo que a configuração de meta real estivesse correta. | TGT-56326 |
| [!UICONTROL Recomendações] | **Recomendações de backup exibidas após a atualização de uma promoção em uma atividade online**<br> Correção de um problema em que a edição de uma promoção em uma atividade online [!DNL Recommendations] fazia com que [!DNL Target] criasse novas promoções e unidades de recomendação, mesmo que nada mudasse em sua definição. | TGT-56369 |
| [!UICONTROL Relatórios] | **Predefinições de relatório excluídas após duas semanas**<br> Correção de um problema no qual as predefinições de relatório salvas pelos usuários para uma atividade eram excluídas automaticamente após aproximadamente duas semanas. | TGT-56374 |

## [!DNL Target Standard/Premium] 26.10.1 (13 de outubro de 2026)

| Área | Alteração | Problema |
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
