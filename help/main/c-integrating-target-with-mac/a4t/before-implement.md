---
keywords: Recomendações
description: Saiba mais sobre os requisitos de implementação do Analytics para [!DNL Target] (A4T) e o que considerar antes de implementar essa integração.
title: Antes de implementar o A4T com a at.js
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: 1c98b20b-4dd1-4011-b0cd-5096471af095
TQID: 'https://experienceleague.adobe.com/KtHxPpwI1XiyK-Wz8BegBgsBfdPpcW8f9v08jCgVv0k'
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
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '929'
ht-degree: 8%
---
# Antes de implementar o Analytics for Target (A4T) com a at.js {#before-implement-a4t}

>[!BEGINSHADEBOX]

**Nesta página:** saiba mais sobre as versões da biblioteca, a etapa de provisionamento e as alterações na coleção de dados que devem ser revisadas antes de implementar o [!DNL Analytics for Target] (A4T) com a at.js.

>[!ENDSHADEBOX]

Habilitar [!DNL Adobe Analytics] como fonte de relatórios para [!DNL Adobe Target] (A4T) altera vários aspectos do processo de coleta de dados. A revisão das seções a seguir ajuda a decidir se usará a integração e a avaliar seu impacto nos processos de relatórios.

>[!NOTE]
>
>Esta página se aplica somente às implementações da at.js. Para obter informações sobre como implementar o [!UICONTROL Analytics for Target] (A4T) com o [!DNL Adobe Experience Platform Web SDK], consulte o log do [Adobe Analytics for Target (A4T) no Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/a4t/overview-a4t.html?lang=pt-BR){target=_blank}.

## Requisitos de implementação {#section_A0D2EF18033D4C3997B08A6EBB34C17A}

A integração A4T requer as seguintes versões de biblioteca ou versões mais recentes. As versões necessárias dependem se as ofertas de redirecionamento são usadas com o A4T e se as linhas seguem a ordem das operações.

| Biblioteca | Sem ofertas de redirecionamento | Com ofertas de redirecionamento |
|---|---|---|
| [!DNL Experience Cloud Visitor ID Service] (visitorAPI.js) | 1.8.0 | 2.3.0 |
| [!DNL Adobe Target] (at.js) | 0.9.1 | 1.6.2 |
| Adobe Analytics (appMeasurement.js) | 1.7.0 | 2.1 |

O at.js 1.8.0+ e o at.js 2.x+ não funcionam mais com as versões da API do visitante anteriores à 2.5.0 para transmitir parâmetros do Adobe Audience Manager (AAM).

>[!NOTE]
>
>As versões listadas são as **mínimas** versões da at.js necessárias para implementar o A4T. A equipe do [!DNL Target] mantém apenas duas versões do [!DNL at.js]: a versão atual e a segunda versão mais recente. Atualize [!DNL at.js] conforme necessário para executar uma versão com suporte. Para obter mais informações sobre cada versão, consulte [Detalhes da versão da at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=pt-BR){target=_blank}.

As instruções de download e implantação para as bibliotecas estão disponíveis em [Implementação do Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md). Para obter informações sobre como implementar o A4T com o [!DNL Platform Web SDK], consulte [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=pt-BR){target=_blank}.

## Provisionamento {#provisioning}

A integração é habilitada em novas atividades quando [!DNL Analytics] é selecionado como a fonte de relatórios. As atividades existentes não são afetadas após as alterações de implementação descritas nesta página serem feitas.

Configurar [!DNL Analytics] como fonte de relatórios para [!DNL Target] inclui várias etapas de implementação, seguidas por uma etapa de provisionamento. É aconselhável ler todo o processo antes de implementar. Após a conclusão das etapas, [!DNL Analytics] poderá ser usado como fonte de relatórios quando a integração estiver habilitada para a conta.

>[!IMPORTANT]
>
>A conta deve ser provisionada para a integração antes que o A4T possa ser usado. Para solicitar o provisionamento, use o [Formulário de provisionamento de Integrações do Marketing Cloud](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}. O processo de provisionamento pode levar até cinco dias úteis.

### Públicos-alvo compartilhados {#shared-audiences}

O formulário de provisionamento inclui a opção **[!UICONTROL Públicos-alvo compartilhados]** em &quot;[!UICONTROL Para quais recursos você está solicitando o provisionamento]?&quot;. Observe as informações a seguir antes de preencher o formulário.

![Formulário de solicitação](/help/main/c-integrating-target-with-mac/a4t/assets/request-form.png)

A solicitação de **[!UICONTROL Públicos-alvo compartilhados]** permite que o [!UICONTROL Target] e o [!UICONTROL Adobe Audience Manager] (AAM) compartilhem informações, neste caso, públicos-alvo.

>[!IMPORTANT]
>
>Esta integração entre o [!UICONTROL Target] e o AAM gera custos adicionais. Cada chamada do [!UICONTROL Target] no AAM é cobrada.

## Alterações na coleta de dados {#data-collection-changes}

As seções a seguir descrevem como a integração afeta a identificação do visitante, a latência de dados [!DNL Analytics] e a ID complementar da qual o A4T depende.

### Serviço de ID de visitante {#visitor-id-service}

O [!DNL Visitor ID service] cria um [!DNL Visitor ID] compartilhado em [!DNL Adobe Experience Cloud]. Ela não substitui a ID de mboxPC [!DNL Target] nem a UUID de [!DNL Audience Manager], mas substitui a forma como [!DNL Analytics] identifica novos visitantes. Quando o serviço é configurado corretamente, os visitantes [!DNL Analytics] recorrentes também são identificados pela ID [!DNL Analytics] antiga. Além disso, o mboxPCid [!DNL Target] permanece intacto, portanto, nenhum dado de perfil de visitante [!DNL Target] é perdido ao atualizar para o [!DNL Visitor ID service].

O [!DNL Visitor ID service] deve ser executado antes do código de página [!DNL Analytics] e [!DNL Target]. Verifique se `VisitorAPI.js` aparece acima das marcas para todas as outras soluções [!DNL Experience Cloud].

### Latência {#section_9489BE6FD21641A4844E591711E3F813}

Após habilitar a integração, a latência de [!DNL Analytics] aumenta de 5 a 10 minutos adicionais. O aumento permite que dados de [!DNL Analytics] e [!DNL Target] sejam armazenados na mesma ocorrência, o que torna possível detalhar atividades por página e seção do site.

O aumento é refletido em todos os serviços e ferramentas do [!DNL Analytics], incluindo transmissão ao vivo e relatórios em tempo real, e se aplica aos seguintes cenários:

* Para transmissão ao vivo, relatórios em tempo real e solicitações de API, e dados atuais para variáveis de tráfego, somente as ocorrências com uma ID de dados complementar são atrasadas.
* Para dados atuais sobre métricas de conversão, dados finalizados e feeds de dados, todas as ocorrências são atrasadas em 5 a 7 minutos adicionais.

O aumento da latência começa após a implementação do serviço de ID de visitante [!DNL Experience Cloud], mesmo que a integração não esteja totalmente implementada.

### ID suplementar {#section_2C1F745A2B7D41FE9E30915539226E3A}

Para que o A4T funcione corretamente, cada chamada do [!DNL Target] que uma atividade do A4T usa para fornecer conteúdo ou registrar a métrica de meta deve ter uma ocorrência do [!DNL Analytics] correspondente que compartilhe a ID complementar.

As ocorrências que contêm dados de [!DNL Analytics] e [!DNL Target] contêm uma ID de dados complementar. Esta ID está visível no [Adobe Experience Cloud Debugger](https://experienceleague.adobe.com/docs/debugger/using/experience-cloud-debugger.html?lang=pt-BR) como o parâmetro `sdid`, por exemplo `sdid=2F3C18E511F618CC-45F83E994AEE93A0`. A ID é gerada sempre que os seguintes critérios são atendidos:

* O serviço de ID de visitante está implementado.

Ao [solucionar problemas](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md), confirme se a ID complementar está presente em [!DNL Analytics] ocorrências.

## Registro de análises do cliente {#client-side}

Quando a at.js, o [!DNL Experience Cloud Visitor ID Service] e o appMeasurement.js estão na página, o [!DNL Analytics] e o [!DNL Target] unem os eventos corretamente no back-end para fins de relatório e análise, desde que a ID adicional correta esteja incluída na página. Nenhuma operação adicional é necessária para que o A4T funcione corretamente.

Em alguns casos, pode ser necessário ter mais controle sobre quando e como os dados de análise relacionados a [!DNL Target] são enviados para [!DNL Analytics]. Por exemplo, uma ferramenta de análise interna pode ser usada para fins internos, enquanto os dados também devem ser enviados para [!DNL Analytics] por meio dessa ferramenta, para que outros membros da organização possam continuar usando [!DNL Analytics] como uma fonte de relatórios visuais. Para obter mais informações, consulte a etapa que faz referência à at.js em todas as páginas do site em [Etapas de implementação da at.js](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#section_73961BAD5BB4430A95E073DE5C026277) em *Implementação do Analytics for Target*.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-before-implement.md}}
