---
keywords: servidor de rastreamento de análises;A4T;segmentos de análise;conjuntos de relatórios;dados incorretos;órfão;sdid;VisitorAPI.js;mboxMCSDID;fictício;não especificado
description: Confira problemas comuns que os clientes encontraram ao usar o Analytics for [!DNL Target] (A4T).
title: Como solucionar problemas da integração do Analytics e do [!DNL Target] (A4T)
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '972'
ht-degree: 78%
---
# Solução de problemas da integração do Analytics e do [!DNL Target] (A4T)

Este tópico aborda alguns problemas comuns encontrados durante o uso do [!DNL Adobe Analytics] como a fonte de geração de relatórios do [!DNL Adobe Target] (A4T).

## As atividades não mostram dados no Analytics, mas são listadas como &quot;não especificadas&quot;. {#unspecified}

Há vários motivos pelos quais dados exibidos como “não especificados” podem ocorrer:

* A classificação em [!DNL Target] não foi totalmente processada.

  A classificação geralmente leva entre 24 e 72 horas para relatórios após a primeira gravação.

* O conjunto de relatórios não contém nenhum dado, mas [!DNL Target] tentou classificar os hits. O [!DNL Target] não pode classificar os dados até que o primeiro hit ocorra.

  Verifique se o conjunto de relatórios teve pelo menos um hit.

* Houve falha na chamada de classificação do [!DNL Target] para o [!DNL Analytics].

  [Entre em contato com o Atendimento ao cliente](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) para obter assistência.

Se você detalhar a linha “não especificado” pela dimensão “Analytics for Target” e ela não consistir em IDs de atividade, significa que tudo está classificado corretamente. Se as ids de atividade estiverem listadas lá, elas servirão como indicação para um problema de classificação.

>[!NOTE]
>
>Às vezes, os dados são exibidos corretamente nos relatórios, mas depois são revertidos para &quot;não especificados&quot; porque foi adicionada uma nova atividade que não concluiu a classificação. Lembre-se de que a classificação geralmente leva entre 24 e 72 horas para relatórios após a primeira gravação.
>
>Nenhum dado é perdido quando listado como &quot;não especificado&quot;. Os dados são adequadamente atribuídos à atividade ou experiência apropriada após a execução da classificação.

## Os relatórios de atividade do A4T incluem uma linha com muitos eventos “não especificados”. {#added_unspecified_events}

Pode haver uma linha de eventos &quot;[!UICONTROL Não especificado]&quot; no relatório dependendo da métrica usada para exibir seus dados.

Normalmente, esta linha é exibida se você escolher uma métrica comum no relatório que não é específico de [!DNL Target] (por exemplo, [!UICONTROL Exibições de página], [!UICONTROL Visitas], [!UICONTROL Visitantes únicos] e assim por diante). Neste caso, a linha [!UICONTROL &quot;Não especificado&quot;] inclui todas as [!UICONTROL Exibições de Página], [!UICONTROL Visitas] e [!UICONTROL Visitantes Únicos] que não estão associadas a [!DNL Target] atividades.

Essa linha não terá nenhuma informação associada a [!DNL Target] (por exemplo, sem visitantes, visitas ou impressões). Para obter mais informações, consulte [“Não especificados”, “Nenhum”, “Outros” e “Desconhecidos” nos relatórios](https://experienceleague.adobe.com/docs/analytics/technotes/unspecified.html?lang=pt-BR) nas *notas técnicas do Analytics*.

Se você escolher uma métrica específica para [!DNL Target] no relatório, que [!UICONTROL &#x200B; &quot;Não especificado&quot;] linha não é exibida. A única maneira de evitar que isso aconteça no relatório é definir uma chamada do [!DNL Target] em cada solicitação enviada dessa página, o que não é comum ou necessário.

## O aumento estimado na métrica da receita não está mostrando os dados corretos. {#section_35D766E5E4D347C39E15D08AA883FBB0}

Os detalhes de incentivo e confiança não estão disponíveis no Analytics. No entanto, eles estão disponíveis nos relatórios do Target.

## As atividades não aparecem nos relatórios do Analytics. {#section_F7001EB4670F4B3497CC7DA60BBDA6D5}

As atividades do A4T exigem que um servidor de rastreamento de análise seja especificado. Consulte [Usar um servidor de rastreamento de análise](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#task_72077BA7E93C4A65A715A18F32228823) para verificar se seu servidor de rastreamento de análise está configurado corretamente.

>[!NOTE]
>
>Você não precisa especificar um servidor de rastreamento durante a criação da atividade se estiver usando a at.js versão 0.9.1 (ou posterior). A biblioteca at.js envia automaticamente os valores do servidor de rastreamento ao [!DNL Target]. Durante a criação da atividade, é possível deixar o campo [!UICONTROL Servidor de rastreamento] em branco na página [!UICONTROL Metas e configurações].

## Meus segmentos do Analytics não aparecem no Target. {#section_DEE87F1557834F448E99381D3D02EEEF}

Verifique se você tem as permissões certas antes de começar a criar atividades do A4T:

* Você deve fazer parte do grupo de acesso a serviços da Web no Adobe Analytics para usar o Analytics como a fonte de geração de relatórios para o Target
* Você deve ser um membro de um ou mais grupos da Experience Cloud com acesso ao Analytics e Target.
* Verifique se o Analytics e Target são exibidos na seção Marketing Apps da navegação à esquerda.

## Taxas de rejeição, rejeições e métricas de saída aparecem como positivas nos relatórios. {#section_B5C3D56EF0344407AE67ABEB93037F5A}

Essas métricas que aparecem como positivas nos relatórios são um problema conhecido.

Apesar de essas métricas serem negativas, o incentivo é mostrado como se elas fossem positivas nos relatórios do Target. Por exemplo, mesmo que você queira uma taxa de rejeição mais baixa, a taxa de rejeição mais alta é mostrada como vencedora com o maior incentivo. Considere essas métricas de métricas semelhantes, bem como sua preferência por diminuir ou aumentar os números, ao tomar decisões baseadas nos relatórios.

## O conjunto de relatórios de que preciso não é exibido. {#section_BD8F956E41D6475B98B7BF0C74CC387C}

A lista de conjuntos de relatórios que aparece no [!DNL Target Standard/Premium] é a lista de conjuntos de relatórios que foram configurados para o [!DNL Analytics] como a fonte de geração de relatórios do [!DNL Target] (A4T). Talvez você não veja todos os conjuntos de relatórios que possui.

Se você estiver usando várias fontes de relatórios, os conjuntos de relatórios deverão estar presentes na fonte de relatórios padrão definida no [!DNL Target] também. Se os conjuntos de relatórios não estiverem na fonte de relatórios padrão, eles não serão exibidos.

Se você ainda não vir o conjunto de relatórios que está procurando, contate o [Atendimento ao Cliente](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) para ativá-lo.

## Não vejo tantos dados nos relatórios quanto esperado. {#section_75002584FA63456D8D9086172925DD8D}

Revise sua implementação, especialmente em páginas nas quais seus visitantes se qualificam para experiências e garanta que as IDs de dados complementares correspondam às chamadas do [!DNL Target] e do [!DNL Analytics].

* **at.js 1.x**: na chamada do [!DNL Target], a ID complementar está contida no parâmetro `mboxMCSDID`. Na chamada do [!DNL Analytics], a ID complementar está contida no parâmetro `sdid`.
* **at.js 2.x**: na chamada do [!DNL Target], a ID complementar é retornada no cabeçalho HTTP como o valor de `experienceCloud.analytics.supplementalDataId`. Na chamada do [!DNL Analytics], a ID complementar está contida no parâmetro `sdid`.

A maneira mais fácil de examinar a ID complementar é usando o Adobe Experience Platform Debugger.

Se você não tiver instalado o depurador, consulte [Introdução ao Adobe Experience Platform Debugger](https://experienceleague.adobe.com/docs/platform-learn/tutorials/data-ingestion/web-sdk/introduction-to-the-experience-platform-debugger.html?lang=pt-BR).

![Depurador](/help/main/c-integrating-target-with-mac/a4t/assets/debugger.png)

Se não houver uma ID de dados complementar na chamada do [!DNL Target], confirme se o arquivo [!DNL VisitorAPI.js] foi carregado antes de [!DNL at.js]. Se não houver uma ID de dados complementar na chamada do [!DNL Analytics], confirme se a chamada do [!DNL Target] é acionada antes da chamada do [!DNL Analytics].

Para obter mais informações, consulte [Implementação do Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#concept_CE78750AC2A4487D8ACD9369B3EAC85A) ou entre em contato com o [Atendimento ao cliente](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-c-a4t-troubleshooting-a4t-troubleshooting.md}}
