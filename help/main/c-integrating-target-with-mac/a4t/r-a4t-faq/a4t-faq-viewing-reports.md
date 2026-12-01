---
keywords: perguntas frequentes; perguntas frequentes; analytics para target; a4T; relatório; relatórios; exibir relatórios; relatórios; metodologia de contagem; impressões; visitantes; visitas; métrica padrão; conversões de atividade; não especificado
description: Encontre respostas para perguntas frequentes sobre como visualizar relatórios ao usar o Analytics for [!DNL Target] (A4T). O A4T habilita os relatórios do Analytics para [!DNL Target] atividades.
title: Exibição de relatórios - Perguntas frequentes sobre o A4T
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: a02eeb34-3975-424b-a046-e51f10ae1823
TQID: 'https://experienceleague.adobe.com/H1hpX9csogL5grp85Zn1HZleM9GF85W5LU-y-k9MSyc'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '2641'
ht-degree: 14%
---
# Exibição de relatórios - Perguntas frequentes sobre o A4T {#a4t-faq-viewing-reports}

>[!BEGINSHADEBOX]

**Nesta página:** saiba mais sobre as respostas às perguntas frequentes sobre a exibição de relatórios quando [!DNL Analytics] é usado como fonte de relatórios para [!DNL Target] (A4T), incluindo [!DNL Analysis Workspace], contagem e atribuição, persistência e [!UICONTROL Direcionamento automático].

>[!ENDSHADEBOX]

Esta página responde perguntas frequentes sobre como visualizar relatórios quando [!DNL Adobe Analytics] é usado como fonte de relatórios para [!DNL Adobe Target] (A4T).

## Analysis Workspace e segmentos

+++ Exibição de dados de atividade do Target no Analysis Workspace

[!DNL Analysis Workspace] pode ser usado para analisar [!DNL Target] atividades e experiências. O [painel Analytics for Target](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/a4t-panel.html?lang=pt-BR) mostra o aumento e a confiança de até três métricas de sucesso. Tabelas e visualizações podem ser usadas para analisar mais detalhadamente os dados.

Para obter informações e exemplos detalhados, abra o [tutorial do Analytics &amp; Target: práticas recomendadas para análise](https://express.adobe.com/page/Lo3Spm4oBOvwF/), fornecido pelo [!UICONTROL Adobe Experience League].

+++

+++ Aplicação de segmentos no Analysis Workspace

Segmentos são usados com mais frequência na parte superior de um painel, na área de soltar do segmento. O segmento é aplicado a todas as tabelas e visualizações no painel. Essa técnica é mais útil para ver como o teste afeta um subconjunto de pessoas (por exemplo, como o teste foi executado para pessoas no Reino Unido).

Um segmento também pode ser sobreposto diretamente na tabela de forma livre. Para preservar os cálculos de aumento e confiança no painel A4T, o segmento deve ser sobreposto em toda a tabela. No momento, os segmentos de nível de coluna não são compatíveis com o painel.

+++

+++ Modelo do Attribution IQ usado no Analysis Workspace

Quando [!DNL Target] impressões e conversões de atividades são usadas em [!DNL Analysis Workspace], o modelo do Attribution IQ &quot;Mesmo toque&quot; é o modelo padrão aplicado às métricas para garantir uma contagem precisa. Esse modelo funciona bem em 99% dos casos. No entanto, essa atribuição padrão pode ser substituída no Attribution IQ.

+++

+++ Experiências não relacionadas retornadas quando um segmento de ocorrência é aplicado a uma atividade do Target

A variável do [!DNL Target] enviada para o [!DNL Analytics] tem um período de expiração padrão de 90 dias. Esse período de expiração pode ser ajustado pelo Atendimento ao cliente, se necessário. À medida que os visitantes navegam pelo site em toda essa janela de expiração, eles fazem parte de muitas atividades [!DNL Target], todas coletadas na dimensão.

Quando um segmento é aplicado para uma atividade estar presente em uma ocorrência, todas as experiências que fazem parte dessa atividade são retornadas, *mais* quaisquer outras experiências que persistam nessa ocorrência.

+++

+++ Rastreamento de impressões de atividades no Analysis Workspace

As impressões da atividade são contadas com precisão em [!DNL Analysis Workspace] quando o modelo de atribuição Same Touch é aplicado.

1. Na interface do usuário do [!DNL Target], clique em **[!UICONTROL Exibir no Analytics]**.

1. Adicione a coluna **[!UICONTROL Impressões da atividade]** ao relatório [[!DNL Analytics Workspace]](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/home.html?lang=pt-BR){target=_blank}.

1. Na coluna **[!UICONTROL Impressões de atividade]**, clique no ícone **[!UICONTROL Engrenagem]**.

1. Clique em **[!UICONTROL Usar modelo de atribuição não padrão]**.

1. Selecione **[!UICONTROL Mesmo modelo de toque]** > **[!UICONTROL Aplicar]**.

+++

## Contagem e atribuição

+++ Métrica de normalização (metodologia de contagem): visitantes, visitas ou impressões de atividade

Há várias opções para normalizar métricas nos relatórios do A4T. Essa métrica, também conhecida como metodologia de contagem, torna-se o denominador do cálculo do incentivo. Além disso, afeta a maneira como os dados são agregados antes da aplicação do cálculo “confidence”.

* ***Visitantes únicos*** aumentam uma vez quando um usuário se qualifica pela primeira vez para uma atividade.
* O incremento de ***Visitas*** para cada sessão assim que um usuário (Visitante único) entra em uma atividade, mesmo que a atividade não seja visualizada em visitas subsequentes.
* ***Impressões de atividade*** aumentam sempre que o conteúdo da atividade é exibido. (Medido por [!DNL Target].)

Quando um visitante exibe uma página que contém uma atividade, uma variável é definida para esse visitante e contém o nome dessa atividade.

Considere o seguinte:

* As métricas anteriores são acionadas quando um usuário se qualifica para uma atividade e o conteúdo é retornado de [!DNL Target]. Isso não significa necessariamente que o usuário viu a oferta. Se uma experiência de atividade estiver abaixo da dobra e o usuário não rolar a página para baixo, a oferta foi distribuída por [!DNL Target], mas não foi vista pelo usuário.
* **[!UICONTROL Impressões de Atividade]** (medidas por [!DNL Target]) e **[!UICONTROL Instâncias]** (medidas por [!DNL Analytics]) são iguais, a menos que haja várias chamadas de mbox na mesma página e na mesma atividade. Isso faz com que várias impressões de atividade sejam contadas, mas somente uma única instância.

Para obter mais informações, consulte [Como configurar relatórios do A4T no Analysis Workspace para atividades de Direcionamento automático](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-target-activities.html?lang=pt-BR) em *Tutoriais do Adobe Target*.

+++

+++ Impressões de atividade e conversões de atividade mais altas no Analysis Workspace do que no Reports &amp; Analytics

[!DNL Reports & Analytics] aplica um modelo de atribuição do mesmo toque a &quot;impressões de atividade&quot; e &quot;conversões de atividade&quot;, enquanto [!DNL Analysis Workspace] exibe as métricas brutas, que podem parecer infladas devido à persistência da dimensão [!DNL Target].

Para avaliar métricas **[!UICONTROL Impressões de Atividade]** e **[!UICONTROL Conversões de Atividade]** precisas em [!DNL Analysis Workspace], verifique se ambas as métricas aplicaram o modelo de atribuição **[!UICONTROL Mesmo toque]**. Os modelos podem ser aplicados clicando na engrenagem das configurações de coluna, habilitando **[!UICONTROL Modelos de atribuição não padrão]** e selecionando **[!UICONTROL Mesmo toque]**. Para obter mais informações sobre atribuição, consulte [visão geral do Attribution IQ](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/attribution.html?lang=pt-BR) no *Guia de Ferramentas do Analytics*.

+++

+++ Significado de &quot;conversões de atividade&quot; quando uma métrica do Analytics é selecionada durante a configuração da atividade

As &quot;Conversões de atividade&quot; estarão vazias se uma métrica [!DNL Analytics] tiver sido selecionada como a métrica de conversão para a atividade.

+++

+++ Números diferentes de Visitantes únicos no Analytics e no A4T

Quando um teste A/B é executado, que usa o [teste t de Welch](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank} (a métrica de confiança) para escolher um vencedor do teste, uma das premissas é que há um horizonte de tempo fixo. O teste não é estatisticamente válido, a menos que se observe o tamanho fixo da amostra.

A métrica **[!UICONTROL Visitantes únicos]** é diferente em [!DNL Analytics] e [!DNL Target] somente quando um período que é menor que o teste real é visualizado. Se o tamanho da amostra não tiver sido atingido, o teste não é tão confiável. Para obter mais informações, consulte [Como não executar um teste A/B](https://www.evanmiller.org/how-not-to-run-an-ab-test.html) no [site de Evan Miller](https://www.evanmiller.org/index.html).

A métrica **[!UICONTROL Visitantes únicos]** exibe o número de pessoas que foram expostas ao teste e que visitaram o site durante o período especificado. Essas pessoas fazem parte do teste e devem ser contadas. Para ver apenas o número de pessoas que foram expostas durante uma única semana, crie um segmento de visitantes que tiveram uma impressão de atividade e aplique-a ao relatório.

O tempo em que a variável [!DNL Target] persiste pode ser reduzido para uma sessão. No entanto, isso é problemático para testes em que o evento de conversão não tem a mesma probabilidade de ocorrer na mesma sessão.

+++

+++ O mesmo visitante contado em várias experiências no Analytics

O mesmo visitante pode ser contado em várias experiências em [!DNL Analytics] pelos seguintes motivos:

* O perfil [!DNL Target] expirou, mas o cookie [!DNL Analytics] ainda está lá. Nessa situação, [!DNL Target] reavalia o usuário, mas [!DNL Analytics] considera o visitante a mesma pessoa.
* Se o visitante estiver usando o `mbox3rdPartyId`, quando o visitante anônimo for mesclado ao perfil de ID de terceiros, o [!DNL Target] poderá colocar o visitante em uma experiência diferente para corresponder ao ID de terceiros. Para obter mais informações, consulte [Sincronização de perfil em tempo real para mbox3rdPartyID](/help/main/c-target/c-visitor-profile/3rd-party-id.md#concept_BF4113593F614987B1D3E359AE1C5732).
* [!DNL Analytics] pode rastrear diferentes dispositivos como o mesmo visitante de uma maneira diferente que [!DNL Target] rastreia esses dispositivos: a configuração da ID de terceiros em [!DNL Target] é diferente da configuração em [!DNL Analytics].

+++

## Dados e persistência não especificados

+++ &quot;Não especificado&quot; nos relatórios do Analytics

Em outros relatórios, &quot;não especificado&quot; significa que os dados não atendiam a uma regra de classificação, mas no A4T isso nunca deve acontecer. Se &quot;não especificado&quot; for exibido, o serviço de classificação ainda não foi executado. Em geral, leva entre 24 e 72 horas para que os dados da atividade apareçam nos relatórios. Mesmo que as atividades não apareçam neste relatório até esse momento, todos os dados de visitantes vinculados a essas atividades serão capturados e exibidos quando a classificação for concluída.

Após o período de classificação, os dados são exibidos nesses relatórios, aproximadamente uma hora depois de serem coletados no site. Todas as métricas, segmentos e valores nos relatórios são provenientes do conjunto de relatórios que foi selecionado quando a atividade foi configurada.

Se a classificação foi feita para a atividade e uma linha &quot;Não especificado&quot; ainda é exibida no relatório, verifique se o relatório não está usando uma métrica não-[!DNL Target] para exibir os dados. A menos que o relatório esteja usando uma métrica específica de [!DNL Target], que a linha &quot;Não especificado&quot; contenha eventos para chamadas que não estão associadas a [!DNL Target]. Essa linha não contém nenhuma informação associada a [!DNL Target] (por exemplo, visitantes, visitas ou impressões).

+++

+++ Métricas do Target enviadas ao Analytics após a desativação da atividade

A variável do [!DNL Target] enviada para o [!DNL Analytics] tem um período de expiração padrão de 90 dias. Esse período de expiração pode ser ajustado pelo Atendimento ao cliente, se necessário. Essa configuração é global para todas as atividades, no entanto, não deve ser ajustada para um caso.

As variáveis [!DNL Target] podem ser enviadas para [!DNL Analytics] após o período de expiração, pois a expiração é de 90 dias, mas somente se esse usuário nunca vir outra atividade [!DNL Target] habilitada para A4T. Se um usuário voltar ao site no dia 45 e vir outra atividade, todo o valor eVar do A4T terá seu contador redefinido para 90 dias. Isso significa que a primeira campanha do dia 1 pode persistir por até 45 + 90 = 135 dias. Se o usuário continuar voltando, as métricas de atividades muito mais antigas podem aparecer nos relatórios. À medida que os usuários excluem cookies e não retornam ao site, os números nessa atividade caem, mas ainda podem ser vistos.

Isso significa que as atividades continuam a obter exibições de página, visitas e assim por diante, por até 90 dias após o término da atividade, para visitantes que se tornaram parte da atividade enquanto ela estava ativa. No entanto, a métrica **[!UICONTROL Impressões de atividade]** não deve mostrar nenhuma impressão após o término da atividade.

Esse é um comportamento normal e esperado. A variável A4T funciona como qualquer outro eVar: o valor é associado ao usuário até atingir o período de expiração (90 dias). Como resultado, se uma atividade estiver ativa por apenas duas semanas, o valor ainda será associado ao usuário pelos próximos 90 dias.

Como prática recomendada, visualize os relatórios dessa atividade somente para o período em que a atividade esteve ativa. As datas são definidas corretamente por padrão quando a atividade é visualizada em [!DNL Analytics], portanto, a menos que a data tenha sido estendida manualmente, isso não deve ser um problema do ponto de vista dos relatórios.

Como exemplo, suponha que a variável A4T expire após 90 dias e o teste esteja ativo de 1º de janeiro a 15 de janeiro.

Em 1 de janeiro, o usuário acessa o site e vê a atividade XYZ uma vez e tem cinco exibições de página depois disso. Nas próximas duas semanas, o usuário nunca retorna ao site. Os dados são assim para este usuário:

| Nome da atividade | Instâncias (Impressões) | Exibições de página | Visitas | Visitantes únicos |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 5 | 1 | 1 |

O usuário retorna em 1º de fevereiro, visualiza mais cinco páginas e não encontra mais nenhuma atividade [!DNL Target], e a atividade original não está mais ativa. Mesmo que a atividade não esteja mais ativa, ela ainda está seguindo o usuário por meio da persistência de eVar. Agora os dados ficam assim:

| Nome da atividade | Instâncias (Impressões) | Exibições de página | Visitas | Visitantes únicos |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 10 | 2 | 1 |

O usuário volta em 1 de março e vê uma nova atividade, ABC. O usuário também visualiza cinco páginas. A atividade XYZ ainda está seguindo o usuário por meio da persistência e esse usuário tem ABC definido, portanto, dois itens de linha aparecem no relatório:

| Nome da atividade | Instâncias (Impressões) | Exibições de página | Visitas | Visitantes únicos |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 15 | 3 | 1 |
| ABC | 1 | 5 | 1 | 1 |

O usuário volta em 1 de abril, visualiza outras cinco páginas e faz uma compra. A expiração de 90 dias desse primeiro valor de eVar é redefinida em 1º de abril, o que é refletido no relatório. Todas as [!DNL Target] atividades que o usuário vê recebem o crédito pela conversão, mas o número total de conversões é desduplicado:

| Nome da atividade | Instâncias (Impressões) | Exibições de página | Visitas | Visitantes únicos | Pedidos |
|--- |--- |--- |--- |--- |--- |
| XYZ | 1 | 20 | 4 | 1 | 1 |
| ABC | 1 | 10 | 2 | 1 | 1 |
| Total | 2 | 20 | 3 | 1 | 1 |

Ambas as experiências foram vistas antes da conversão, para que ambas recebam &quot;crédito&quot; pelo pedido. No entanto, apenas um pedido ocorreu no sistema, e o total reflete isso. Para os relatórios de [!DNL Target], uma atividade [!DNL Target] não é colocada em relação a outra atividade para ver qual é mais bem-sucedida, portanto, não importa se todas as atividades que o usuário viu receberam crédito. Os resultados de dois itens dentro da única atividade são comparados. Não é possível para um usuário ver experiências diferentes na mesma atividade, portanto, a contaminação cruzada do crédito de pedido não é uma preocupação.

Para obter mais informações, consulte [Variáveis de conversão (eVar)](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/conversion-variables/conversion-var-admin.html?lang=pt-BR) no *Guia de administração do Analytics*.

+++

+++ Mais impressões após a desativação da atividade

Uma fonte de impressões no relatório de uma atividade do A4T após a desativação pode ser o tráfego do modo de QA. [!DNL Target] normalmente não registra eventos para uma atividade desativada, mas [!DNL Analytics] não tem uma maneira de saber que as impressões estão vindo do modo de QA. Quando o relatório de atividades [!DNL Target] é recuperado de [!DNL Analytics], ele mostra essas impressões. Isso está funcionando como projetado, pois os clientes precisam de uma maneira de verificar os relatórios do A4T com o modo de QA, mesmo que a atividade não esteja ativa.

+++

## Configurações de atividade e conjuntos de relatórios

+++ Configurações avançadas não acessíveis para métricas de meta

Para atividades que usam [!DNL Analytics] como fonte de relatórios (A4T), a métrica de meta usa as configurações **[!UICONTROL Incrementar contagem e manter usuário na atividade]** e **[!UICONTROL Em todas as impressões]**. Estas configurações são *não* configuráveis.

Para obter mais informações, consulte &quot;Configurações avançadas não acessíveis para métricas de meta&quot; em [Definições de métrica - Perguntas frequentes sobre o A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md).

+++

+++ Conjuntos de relatórios virtuais

Embora os conjuntos de relatórios virtuais não estejam incluídos na lista **[!UICONTROL Conjunto de relatórios]**, todos os dados A4T compartilhados com um conjunto de relatórios vinculado a um conjunto de relatórios virtual no [!DNL Analytics] terão acesso a esses dados. Observe que qualquer público criado a partir de um conjunto de relatórios virtual não pode ser compartilhado novamente com [!DNL Target].

+++

+++ Alteração da porcentagem da alocação de tráfego após a ativação da atividade

Alterar a porcentagem da alocação de tráfego em uma atividade após a ativação pode causar relatórios inconsistentes no [!DNL Analytics], pois a alteração afeta apenas os novos visitantes. Os visitantes recorrentes não são afetados.

Como prática recomendada, interrompa a atividade existente e crie uma nova atividade em vez de alterar a porcentagem após a ativação. Os relatórios para a nova atividade começam com os novos visitantes e os dados de visitantes recorrentes não causam relatórios inconsistentes.

+++

## Direcionamento automático

+++ Contagem de visitas e alocação de crédito de conversão em uma atividade de Direcionamento automático que usa o A4T

Quando um visitante é qualificado para, visualiza conteúdo ou converte em uma atividade A4T, [!DNL Target] envia dados do evento para [!DNL Analytics]. Estes dados de evento permitem que o [!DNL Analytics] atribua eventos de conversão e outros eventos de sequência de cliques que ocorrem na página às atividades e experiências relevantes do [!DNL Target].

Lembre-se dos pontos a seguir ao exibir [!DNL Analytics] relatórios:

* Em geral, como prática recomendada, a janela de relatórios deve começar a partir da data de início da atividade.
* Se ocorrer uma conversão fora da janela do relatório, ela não estará visível em [!DNL Analytics].
* Quando estiver na parte &quot;direcionada&quot; do tráfego para atividades de [!UICONTROL Direcionamento automático], os visitantes poderão ver experiências diferentes de uma sessão para outra. Por exemplo, o perfil ou o contexto de um visitante pode ter mudado, e os algoritmos de aprendizado de máquina do [!DNL Target] decidem que o visitante tem mais probabilidade de se converter em uma nova experiência. À medida que os visitantes mudam de experiência para experiência, a contagem de visitas é incrementada para cada experiência vista. Isso é diferente das atividades normais de Teste A/B, onde as experiências são fixadas para um visitante nas visitas.
* Se um visitante visualizar várias experiências nas visitas, qualquer conversão será sempre atribuída à última experiência que o visitante viu. Como mencionado, a contagem de visitas aumenta para cada experiência que o visitante viu. Isso pode reduzir artificialmente as taxas de conversão por experiência ao visualizar experiências na dimensão **[!UICONTROL Direcionado]** nos relatórios [!DNL Adobe Analytics].

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-viewing-reports.md}}
