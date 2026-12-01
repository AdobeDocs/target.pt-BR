---
keywords: servidor de rastreamento de análises;A4T;segmentos de análise;conjuntos de relatórios;dados incorretos;órfão;sdid;VisitorAPI.js;mboxMCSDID;fictício;não especificado
description: Confira problemas comuns que os clientes encontraram ao usar o Analytics for [!DNL Target] (A4T).
title: Solução de problemas da integração do Analytics e do [!DNL Target] (A4T)
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: 7d155cbe-e799-43b5-afc2-1aea43f432ba
TQID: 'https://experienceleague.adobe.com/R-gDENE45OcDN1OmptsqpH3iMF9f2pllHJbJl2Vmk2o'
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1016'
ht-degree: 24%
---
# Solução de problemas da integração do Analytics e do [!DNL Target] (A4T) {#troubleshoot-a4t}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como resolver problemas comuns que ocorrem quando [!DNL Adobe Analytics] é usado como fonte de relatórios para [!DNL Adobe Target] (A4T).

>[!ENDSHADEBOX]

Esta página descreve problemas comuns encontrados no A4T, com a causa das verificações a serem executadas para cada um. Cada problema abaixo começa com uma resposta curta. Expanda um problema para obter detalhes.


+++ As atividades são listadas como &quot;não especificadas&quot; no Analytics

**A classificação não está concluída, o conjunto de relatórios ainda não tem ocorrências ou houve falha na chamada de classificação.**

Vários motivos podem fazer com que os dados sejam exibidos como &quot;não especificados&quot;:

* A classificação em [!DNL Target] não foi totalmente processada. A classificação geralmente leva entre 24 e 72 horas após a primeira gravação.
* O conjunto de relatórios não contém nenhum dado, mas [!DNL Target] tentou classificar os hits. O [!DNL Target] não pode classificar os dados até que o primeiro hit ocorra. Verifique se o conjunto de relatórios teve pelo menos um hit.
* Houve falha na chamada de classificação do [!DNL Target] para o [!DNL Analytics]. [Entre em contato com o Atendimento ao cliente](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) para obter assistência.

Se a linha &quot;não especificado&quot; for dividida pela dimensão **[!UICONTROL Analytics for Target]** e não listar IDs de atividade, tudo será classificado corretamente. Se as IDs de atividade estiverem listadas, um problema de classificação será indicado.

>[!NOTE]
>
>Às vezes, os dados são exibidos corretamente nos relatórios, mas depois são revertidos para &quot;não especificados&quot; porque foi adicionada uma nova atividade que não concluiu a classificação. A classificação geralmente leva entre 24 e 72 horas após a primeira gravação.
>
>Nenhum dado é perdido quando listado como &quot;não especificado&quot;. Os dados são adequadamente atribuídos à atividade ou experiência apropriada após a execução da classificação.

+++

+++ Uma linha &quot;Não especificado&quot; com muitos eventos nos relatórios de atividade do A4T

**Isso é esperado com métricas que não são específicas de [!DNL Target].**

Uma linha de eventos &quot;[!UICONTROL Não especificado]&quot; pode ser mostrada em um relatório, dependendo da métrica usada para exibir os dados.

Normalmente, esta linha é exibida quando uma métrica comum que não é específica de [!DNL Target] é escolhida no relatório (por exemplo, **[!UICONTROL Exibições de página]**, **[!UICONTROL Visitas]** ou **[!UICONTROL Visitantes únicos]**). Nesse caso, a linha &quot;[!UICONTROL Não especificado]&quot; inclui todas as exibições de página, visitas e visitantes únicos que não estão associados às atividades [!DNL Target].

Essa linha não tem nenhuma informação associada a [!DNL Target] (por exemplo, nenhum visitante, visita ou impressão). Para obter mais informações, consulte [“Não especificados”, “Nenhum”, “Outros” e “Desconhecidos” nos relatórios](https://experienceleague.adobe.com/docs/analytics/technotes/unspecified.html?lang=pt-BR) nas *notas técnicas do Analytics*.

Quando uma métrica específica [!DNL Target] é escolhida no relatório, a linha &quot;[!UICONTROL Não especificado]&quot; não é exibida. A única maneira de evitar a linha no relatório completamente é definir uma chamada do [!DNL Target] em cada solicitação enviada dessa página, o que não é comum ou necessário.

+++

+++ O aumento estimado na métrica da receita não está mostrando os dados corretos

**O incentivo e a confiança estão disponíveis somente em [!DNL Target] relatórios.**

Os detalhes do aumento e da confiança não estão disponíveis em [!DNL Analytics]. No entanto, eles estão disponíveis nos relatórios [!DNL Target].

+++

+++ As atividades não aparecem nos relatórios do Analytics

**Um servidor de rastreamento [!DNL Analytics] deve ser especificado.**

As atividades do A4T requerem a especificação de um servidor de rastreamento [!DNL Analytics]. Consulte [Usar um servidor de rastreamento do Analytics](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server) para verificar se o servidor de rastreamento está configurado corretamente.

>[!NOTE]
>
>Um servidor de rastreamento não precisa ser especificado durante a criação da atividade com a at.js versão 0.9.1 (ou posterior). A biblioteca at.js envia automaticamente os valores do servidor de rastreamento ao [!DNL Target]. Portanto, o campo **[!UICONTROL Servidor de Rastreamento]** na página **[!UICONTROL Metas e Configurações]** pode ser deixado em branco durante a criação da atividade.

+++

+++ Segmentos do Analytics não aparecem no Target

**Verifique as permissões e o acesso a [!DNL Analytics] e [!DNL Target].**

Verifique se as seguintes permissões estão em vigor antes da criação das atividades do A4T:

* Associação no grupo de Acesso aos Serviços da Web em [!DNL Adobe Analytics], para poder usar [!DNL Analytics] como fonte de relatórios para [!DNL Target].
* Associação em um ou mais grupos [!DNL Experience Cloud] com acesso a [!DNL Analytics] e [!DNL Target].
* [!DNL Analytics] e [!DNL Target] aparecem na seção Marketing Apps da navegação à esquerda.

Para obter mais informações, consulte [Permissões para A4T](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md).

+++

+++ Taxas de rejeição, rejeições e métricas de saída aparecem como positivas nos relatórios

**Este é um problema conhecido. O aumento é mostrado como se as métricas fossem positivas.**

Essas métricas que aparecem como positivas nos relatórios são um problema conhecido.

Embora essas métricas sejam negativas, o aumento é mostrado como se fossem positivas nos relatórios [!DNL Target]. Por exemplo, mesmo que uma taxa de rejeição mais baixa seja o objetivo, uma taxa de rejeição mais alta será mostrada como o vencedor com o maior aumento. Ao tomar decisões com base nos relatórios, esteja ciente dessas métricas e de outras semelhantes, e se é preferível aumentar ou diminuir o valor.

+++

+++ O conjunto de relatórios necessário não é exibido

**Somente conjuntos de relatórios configurados para A4T estão listados.**

A lista de conjuntos de relatórios que aparece no [!DNL Target Standard/Premium] é a lista de conjuntos de relatórios que foram configurados para o [!DNL Analytics] como a fonte de geração de relatórios do [!DNL Target] (A4T). Nem todo conjunto de relatórios disponível é necessariamente listado.

Quando várias fontes de relatórios são usadas, os conjuntos de relatórios também devem estar presentes na fonte de relatórios padrão definida em [!DNL Target]. Se os conjuntos de relatórios não estiverem na fonte de relatórios padrão, eles não serão exibidos.

Se o conjunto de relatórios ainda não estiver listado, contate o [Atendimento ao Cliente](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) para ativá-lo.

+++

+++ Menos dados nos relatórios que o esperado

**As IDs de dados complementares devem corresponder nas chamadas [!DNL Target] e [!DNL Analytics].**

Revise a implementação, especialmente em páginas nas quais os visitantes se qualificam para experiências, e certifique-se de que as IDs de dados complementares correspondam às chamadas de [!DNL Target] e [!DNL Analytics].

* **at.js 1.x**: na chamada do [!DNL Target], a ID complementar está contida no parâmetro `mboxMCSDID`. Na chamada do [!DNL Analytics], a ID complementar está contida no parâmetro `sdid`.
* **at.js 2.x**: na chamada do [!DNL Target], a ID complementar é retornada no cabeçalho HTTP como o valor de `experienceCloud.analytics.supplementalDataId`. Na chamada do [!DNL Analytics], a ID complementar está contida no parâmetro `sdid`.

A ID complementar é examinada mais facilmente com o [!DNL Adobe Experience Platform Debugger]. Se o depurador não estiver instalado, consulte [Introdução ao Adobe Experience Platform Debugger](https://experienceleague.adobe.com/docs/platform-learn/tutorials/data-ingestion/web-sdk/introduction-to-the-experience-platform-debugger.html?lang=pt-BR).

![Depurador](/help/main/c-integrating-target-with-mac/a4t/assets/debugger.png)

Se não houver uma ID de dados complementar na chamada do [!DNL Target], confirme se o arquivo [!DNL VisitorAPI.js] foi carregado antes de [!DNL at.js]. Se não houver uma ID de dados complementar na chamada do [!DNL Analytics], confirme se a chamada do [!DNL Target] é acionada antes da chamada do [!DNL Analytics].

Para obter mais informações, consulte [Implementação do Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#a4t-implementation) ou entre em contato com o [Atendimento ao cliente](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-c-a4t-troubleshooting-a4t-troubleshooting.md}}
