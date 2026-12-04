---
keywords: Target, relatórios, configurações de relatório, predefinição, predefinição de direcionamento, métrica, público-alvo, intervalo de datas, configurações, download, exibição de tabela, exibição em gráfico, elevação média, elevação, limite de elevação, intervalo de confiança, confiança, contribuição de localização, média de execução, metodologia de contagem
description: Saiba como definir configurações de relatório no Adobe Target, incluindo métricas, públicos, intervalos de datas e muito mais.
title: Como Definir Configurações De Relatório?
feature: Reports
role: User
level: Beginner, Intermediate
exl-id: 337579d1-c678-43b6-9e80-b5abe159c2d3
TQID: 'https://experienceleague.adobe.com/Nz7EFST7BeVE2FqfFkbWnp-hRJug7HPlOodak73H-Uo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1932'
ht-degree: 14%
---
# Introdução às configurações de relatório {#report-settings}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como salvar predefinições de relatório, escolher a métrica, o público-alvo e o intervalo de datas de um relatório e usar as configurações, o modo de exibição de tabela e as opções de modo de exibição de gráfico.

>[!ENDSHADEBOX]

As configurações de relatório determinam os elementos que aparecem em um relatório em [!DNL Adobe Target], como a métrica, o público-alvo, o intervalo de datas, a metodologia de contagem e a exibição. As configurações do relatório podem ser salvas como predefinições para uso posterior.

Para exibir um relatório:

1. Clique em **[!UICONTROL Atividades]** e depois clique na atividade desejada na lista.

1. Clique na guia **[!UICONTROL Relatórios]**.

   ![Interface de relatórios](/help/main/c-reports/c-report-settings/assets/report-ui-refresh.png)

## Predefinição do Target {#section_51F67341465045BEB4F1A2FB638A8EB1}

Após configurar o relatório de uma atividade individual como desejado (métricas, intervalos de datas, públicos-alvo, configurações avançadas e assim por diante), é possível salvar até dez predefinições diferentes. Todos os usuários do [!DNL Target] podem exibir, editar e excluir as predefinições, independentemente de quem as criou.

Você também pode salvar a configuração como sua predefinição padrão (favorita). Essa é a exibição exibida sempre que você exibe o relatório dessa atividade.

### Criar e gerenciar predefinições

1. Configure o relatório da atividade conforme desejado.

   As configurações disponíveis são descritas nas seções a seguir.

1. Ao lado de **[!UICONTROL Predefinição do Target]**, clique no ícone **[!UICONTROL Mais Opções]** ( ![Mais Opções](/help/main/assets/icons/MoreSmallListVert.svg) ) > **[!UICONTROL Salvar como Novo]**.

   A caixa de diálogo **[!UICONTROL Criar predefinição]** é exibida.

   ![Caixa de diálogo Nova predefinição](/help/main/c-reports/c-report-settings/assets/report_preset_dialog-new.png)

1. Adicione um **[!UICONTROL Nome de predefinição]** e revise as informações na seção **[!UICONTROL Filtros]** para garantir que o relatório esteja configurado como desejado.

1. (Condicional) Para tornar essa predefinição sua exibição de relatório padrão, deslize a opção **[!UICONTROL Definir como predefinição padrão]** para a posição Ativado.

1. Clique em **[!UICONTROL Criar]**.

1. Para trabalhar com uma predefinição existente, siga um destes procedimentos:

   * **Select uma predefinição:** Select a predefinição desejada da lista suspensa **[!UICONTROL Predefinição do Target]**.
   * **Edite uma predefinição:** aplique a predefinição ao Select e edite a configuração do relatório conforme desejado. Após editar a configuração e clicar em **[!UICONTROL Salvar]**, um asterisco ( &#42; ) será exibido depois do nome predefinido para indicar que a predefinição foi alterada. Para criar uma nova predefinição a partir das alterações, clique no ícone **[!UICONTROL Mais Opções]** ( ![Ícone Mais Opções](/help/main/assets/icons/MoreSmallListVert.svg) ) > **[!UICONTROL Atualizar]**.

     ![Caixa de diálogo Nova predefinição](/help/main/c-reports/c-report-settings/assets/report_preset.png)

   * **Excluir uma predefinição:** no Select, clique no ícone **[!UICONTROL Mais Opções]** ( ![Mais Opções](/help/main/assets/icons/MoreSmallListVert.svg) ) > **[!UICONTROL Excluir]** e em **[!UICONTROL Excluir]** novamente para confirmar. As predefinições excluídas não podem ser recuperadas.

### Tratamento de erros de predefinição

Alertas e mensagens dentro de relatórios indicam quando uma predefinição se torna inválida. O alerta ou a mensagem instrui a escolher outro público-alvo, métrica, grupo de hosts ou experiência para tornar uma predefinição válida.

Uma predefinição pode se tornar inválida nas seguintes situações:

* Um público-alvo do relatório foi removido da atividade, mas é referenciado na definição predefinida.
* Uma ou mais métricas foram excluídas, mas são mencionadas na definição predefinida. Por exemplo, você pode excluir uma ou mais métricas da atividade e, em seguida, adicionar novas métricas.
* Um ou mais grupos de hosts (ambientes) não existem, mas são referenciados na definição predefinida.
* Uma ou mais experiências foram excluídas após a criação da predefinição, mas são mencionadas na definição da predefinição.
* As entidades referenciadas ainda existem, mas foram atualizadas de forma a alterar o significado da definição predefinida. Por exemplo, suponha que você crie uma predefinição chamada &quot;Receita no Chrome&quot; e atualize posteriormente a atividade para medir a métrica **[!UICONTROL Conversão]** em vez de **[!UICONTROL Receita]**. Essa atualização invalida a definição da predefinição semanticamente.

## Barra de ferramentas Relatório {#report-toolbar}

A barra de ferramentas do relatório permite escolher o que o relatório exibe e como é salvo, atualizado ou baixado.

![Barra de ferramentas de relatórios](/help/main/c-reports/c-report-settings/assets/report-toolbar.png)

| # | Campo | Detalhes |
|--- |--- |--- |
| 1 | **[!UICONTROL Predefinições]** | O Select cria uma predefinição salva na lista suspensa. Consulte [Criar e gerenciar predefinições](#create-and-manage-presets). |
| 2 | **[!UICONTROL Mais Opções]** ( ![ícone Mais Opções](/help/main/assets/icons/MoreSmallListVert.svg) ) | Acesse as opções **[!UICONTROL Salvar como Novo]** e **[!UICONTROL Excluir]**. |
| 3 | **[!UICONTROL Métrica de relatório]** | Select uma [métrica de sucesso](/help/main/c-activities/r-success-metrics/success-metrics.md#overview) diferente ou várias métricas para exibir no gráfico. Por padrão, a métrica primária é aquela determinada na configuração de métricas de sucesso ao criar a atividade. Se você alterar a configuração e salvar a atividade novamente, a métrica principal do relatório será atualizada. Para obter mais informações sobre como selecionar várias métricas, consulte [Exibir várias métricas em um relatório](/help/main/c-reports/c-report-settings/view-multiple-metrics.md#view-multiple-metrics). |
| 4 | **[!UICONTROL Público-alvo]** | Alterar o público exibido no relatório. Para obter mais informações, consulte [Públicos-alvo](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522). |
| 5 | **[!UICONTROL Intervalo de datas predefinido]** | Escolha um intervalo de datas predefinido. Consulte [Intervalo de datas](#date-range). |
| 6 | **[!UICONTROL Data inicial]** | Exibe a data de início do intervalo de datas atual do relatório. |
| 7 | **[!UICONTROL Data de término]** | Exibe a data final do intervalo de datas atual do relatório. Clique no ícone **[!UICONTROL Calendário]** ( ![Ícone de calendário](/help/main/assets/icons/Calendar.svg) ) para selecionar novas datas de **[!UICONTROL Início]** e **[!UICONTROL Término]**. |
| 8 | **[!UICONTROL Configurações de Relatório]** ( ![ícone de Configurações de Relatório](/help/main/assets/icons/Setting.svg) ) | Configure a metodologia de contagem, o controle, o ambiente e muito mais. Consulte [Configurações do relatório](#section_D99CE462107D45CABE0960F820E1E972). |
| 9 | **[!UICONTROL Baixar]** ( ![Ícone de download](/help/main/assets/icons/Download.svg) ) | Baixe os dados do relatório no formato [!DNL .csv] para permitir uma importação rápida para Excel, Access ou outros programas de análise de dados. Para obter mais informações, consulte [Fazendo download de dados em um arquivo CSV](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md). |
| 10 | **[!UICONTROL Atualizar]** ( ![Ícone Atualizar](/help/main/assets/icons/Refresh.svg) ) | Atualizar a tabela e a exibição de gráfico do relatório sem atualizar a página inteira, sua configuração ou seu intervalo de datas. |

### Intervalo de data {#section_A410A768403C4E01891F95CB357E63ED}

Você pode selecionar o intervalo **[!UICONTROL Últimos 7 Dias]**, **[!UICONTROL Últimos 15 Dias]**, **[!UICONTROL Últimos 30 Dias]** ou os intervalos **[!UICONTROL Início da Atividade]** e **[!UICONTROL Início da Atividade - Fim da Atividade]**. Esses intervalos são contínuos: se a data de início da atividade for anterior ao número de dias escolhido, o calendário exibirá o intervalo a partir da data de início. O intervalo é rolado para a frente assim que a data de início se torna mais antiga que o número de dias escolhido à medida que a duração da atividade aumenta.

Os relatórios têm as seguintes restrições de data:

| Relatório | Restrição |
|--- |--- |
| Todos os relatórios | A data de início deve estar nos últimos dois anos. |
| Relatórios do grupo de ofertas | Limitado a 99 dias a partir da data atual. |
| Relatórios por hora | Limitado a 15 dias. |

### Configurações do relatório {#section_D99CE462107D45CABE0960F820E1E972}

As opções disponíveis variam de acordo com o tipo de atividade selecionado. Para definir as configurações do relatório:

1. Clique no ícone **[!UICONTROL Configurações do Relatório]** ( ![Ícone Configurações do Relatório](/help/main/assets/icons/Setting.svg) ) (**8** na ilustração).

1. Faça as alterações desejadas, conforme descrito nas seguintes opções:

   +++ Metodologia de contagem

   Select a metodologia desejada: **[!UICONTROL Visitantes]**, **[!UICONTROL Visitas]** ou **[!UICONTROL Impressões de Atividade]**.

   A metodologia de contagem também pode ser escolhida para o gráfico do relatório, ao exibir um relatório no modo de gráfico. Para fazer isso, clique na lista suspensa **[!UICONTROL Minha meta primária]** e selecione a metodologia de contagem. A metodologia é a mesma que a selecionada na caixa de diálogo **[!UICONTROL Configurações do Relatório]**. A metodologia de contagem para gráficos não tem suporte para atividades de **[!UICONTROL Automated Personalization]** (AP).

   Considere os seguintes avisos:

   * Para [**[!UICONTROL atividades de Direcionamento automático &#x200B;]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md), não há opção para selecionar&#x200B;**[!UICONTROL &#x200B; Visitantes &#x200B;]**&#x200B;como a metodologia de contagem.**[!UICONTROL &#x200B; Direcionamento automático &#x200B;]**&#x200B;é o único tipo de atividade que você não pode plotar por visitantes.
   * Para atividades que usam o [Analytics como fonte de relatórios (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md), não é possível plotar visitantes, visitas ou impressões cumulativamente.

   +++

   +++ Controle

   Select a experiência de controle a ser usada ao calcular e comparar aumentos.

   +++

   +++ Ambiente

   Select o ambiente (grupo de hosts) a ser usado para o relatório. Para obter mais informações, consulte [Hosts](/help/main/administrating-target/hosts.md#hosts).

   Se sua organização usar o [Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/landing/home.html?lang=pt-BR){target=_blank} (AEP) para enviar dados de métricas para [!DNL Target], o ambiente na sequência de dados do AEP deverá corresponder ao ambiente nas configurações de relatório do [!DNL Target].

   +++

   +++ Excluir valores extremos

   A opção **[!UICONTROL Excluir Valores Extremos]** aplica-se apenas a atividades com tipos de métricas **[!UICONTROL Receita]** e **[!UICONTROL Envolvimento]**. Para obter mais informações, consulte [Exceto pedidos extremos](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#exclude-extreme-values).

   +++

   +++ Redefinir dados do relatório

   Clique em **[!UICONTROL Redefinir dados de relatório]** para remover dados de relatórios antigos. Os visitantes atuais permanecem na atividade. Esta opção está disponível somente para usuários com permissões de **[!UICONTROL Aprovador]**.

   >[!IMPORTANT]
   >
   >Essa é uma ação permanente que não pode ser desfeita.

   +++

   +++ Dimensão

   Select a dimensão: Receita por visitante (RPV), Taxa de pedido, Valor médio de pedido (AOV) ou Vendas totais.

   +++

1. Clique em **[!UICONTROL Salvar]** ao concluir.

## Exibir opções

Dependendo do tipo de atividade, é possível exibir o relatório em vários formatos. Select o ícone desejado:

| Exibir | Detalhes |
|--- |--- |
| **[!UICONTROL Modo de Exibição de Tabela]** ( ![ícone do Modo de Exibição de Tabela](/help/main/assets/icons/Table.svg) ) | Exibe o relatório como uma tabela. |
| **[!UICONTROL Exibição em gráfico]** ( ![ícone de Exibição em gráfico](/help/main/assets/icons/GraphTrend.svg) ) | Exibe o relatório como um gráfico. |
| **[!UICONTROL Segmentos automatizados]** ( ![ícone de Segmentos automatizados](/help/main/assets/icons/AutomatedSegment.svg) ) | Exibe o [relatório de Segmentos automatizados](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md). Disponível somente para atividades de **[!UICONTROL Automated Personalization]** (AP) e **[!UICONTROL Direcionamento automático]** (AT). |
| **[!UICONTROL Atributos importantes]** ( ![ícone de Atributos importantes](/help/main/assets/icons/ViewList.svg) ) | Exibe o [relatório de Atributos Importantes](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md). Disponível somente para atividades de **[!UICONTROL Automated Personalization]** (AP) e **[!UICONTROL Direcionamento automático]** (AT). |

## Opções de exibição de tabela

### Média de aumento, Limites de aumento e Intervalo de confiança {#section_0D87615B1D3344B3858BA494EEBC16FB}

Os relatórios incluem vários pontos de dados e visualizações que mostram os limites de aumento e o nível de confiança associado à sua atividade. Esses elementos ajudam a determinar um vencedor com mais precisão. Para obter mais informações, consulte [Cálculos estatísticos em testes A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

Considere o seguinte:

* Este recurso está disponível somente quando você exibe relatórios em **[!UICONTROL Exibição de Tabela]**.
* Este recurso não está disponível para atividades que usam o [Analytics como fonte de relatórios (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md).

### Contribuição de localização {#section_5832F126AC114AE1ABFFF4D9B904393B}

Clique no ícone de [**[!UICONTROL Contribuição de localização]**](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md) ( ![Contribuição de localização](/help/main/assets/icons/LocationContribution.svg) ) para que o relatório mostre a contribuição por localização para as atividades de Teste Multivariado (MVT).

## Opções de exibição de gráfico

As opções a seguir estão disponíveis somente quando você exibe o relatório em **[!UICONTROL Exibição em Gráfico]**.

### Experiências {#section_3A450DE1FA7E43F0AAB73165EC3D1C34}

Select ou desmarque experiências no lado esquerdo do gráfico para exibir ou ocultar as experiências correspondentes no gráfico.

### Média móvel {#section_59066693158C4433B87D07402C2BC6CD}

A média em execução reflete as conversões cumulativas (do início da janela de relatórios até a data representada no gráfico) divididas pelos visitantes cumulativos.

Select a visualização de gráfico desejada na lista suspensa. O nome dessa lista suspensa varia dependendo da exibição selecionada, e é um dos seguintes:

* **[!UICONTROL Média móvel]**
* **[!UICONTROL Aumento Médio de Execução]**
* **[!UICONTROL Diariamente]**
* **[!UICONTROL Aumento Diário]**

Como padrão, o gráfico é criado em modo **[!UICONTROL Diário]**. Para alterar o modo, clique na lista suspensa **[!UICONTROL Diariamente]** e selecione uma opção cumulativa. O nome dessa lista suspensa varia dependendo do modo selecionado.

Há quatro modos para atividades de **[!UICONTROL Direcionamento automático]**: **[!UICONTROL Controle diário]**, **[!UICONTROL Direcionado diário]**, **[!UICONTROL Controle cumulativo]** e **[!UICONTROL Direcionado cumulativo]**.

### Ordem de plotagem

A ordem padrão na qual o gráfico é plotado depende do tipo de atividade:

| Tipo de atividade | Pedido |
|--- |--- |
| **[!UICONTROL Teste A/B]** (incluindo **[!UICONTROL Alocação automática]** e **[!UICONTROL Automated Personalization]**) | Ordem de criação da experiência, em ordem decrescente. |
| **[!UICONTROL Direcionamento de experiência]** (XT) | Ordem das experiências na atividade. |
| **[!UICONTROL Teste multivariado]** (MVT) | Em ordem alfabética por nome de experiência. |
| **[!UICONTROL Recomendações]** | Ordem de criação da experiência, em ordem decrescente. |

### Gráficos com mais de 16 experiências

Se uma atividade tem menos de 16 experiências, cada experiência é representada em uma cor diferente no gráfico.

Se uma atividade tiver mais de 16 experiências, as linhas coloridas para as primeiras 16 experiências serão exibidas no gráfico (algumas linhas se sobrepõem, portanto, parece que há menos de 16 linhas). As linhas para somente 16 experiências podem ser mostradas em qualquer momento. Um ponto colorido ao lado de cada nome de experiência no painel **[!UICONTROL Experiências]**, no lado esquerdo, indica que a linha de plotagem da experiência é exibida na cor correspondente.

As experiências restantes estão esmaecidas no painel **[!UICONTROL Experiências]** e nenhuma linha de plotagem correspondente é exibida no gráfico. Ao rolar para baixo no painel **[!UICONTROL Experiências]**, os nomes das experiências de 17 a 26 ficam esmaecidos, conforme mostrado na seguinte ilustração:

Se você passar o mouse sobre uma experiência acinzentada, uma nova linha cinza correspondente a essa experiência será exibida temporariamente no gráfico.

Para exibir a linha de plotagem de uma experiência acinzentada em cores, desmarque uma experiência que é exibida em cores clicando no nome e selecione a experiência acinzentada desejada clicando no nome. Por exemplo, suponha que você deseja exibir a linha de plotagem para a Experiência R e não deseja ver a linha para a Experiência P. Clique no nome da Experiência P para desmarcá-la e clique no nome da Experiência R para selecioná-la, conforme mostrado abaixo:

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-report-settings.md}}
