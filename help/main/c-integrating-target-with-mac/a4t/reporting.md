---
keywords: analytics para target;a4T;analytics como fonte de relatórios;analytics
description: Saiba como usar o Analytics for [!DNL Target] (A4T). O A4T fornece acesso aos relatórios do Analytics para [!DNL Target] atividades que usam métricas e segmentos de público-alvo do Analytics.
title: Relatórios do A4T
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: cab5dc5f-166a-468e-8382-ae734684afdd
TQID: 'https://experienceleague.adobe.com/oYF9-9IHLmdxfWV-k3FLYd26rkXgOE9CddNTldF9TSY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1378'
ht-degree: 14%
---
# Relatórios do A4T {#a4t-reporting}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como os relatórios do [!DNL Analytics for Target] (A4T) funcionam no [!DNL Analytics] e no [!DNL Target] e como calcular a confiança offline para atividades do A4T.

>[!ENDSHADEBOX]

Usar o [!DNL Adobe Analytics] como fonte de relatórios para [!DNL Adobe Target] (A4T) fornece acesso aos relatórios [!DNL Analytics] para as atividades [!DNL Target]. Os relatórios de uma atividade podem ser exibidos em [!DNL Analytics] e [!DNL Target]. Para obter as práticas recomendadas de relatório com [!DNL Analytics] para [!DNL Target], consulte [esta página do Adobe Express](https://express.adobe.com/page/Lo3Spm4oBOvwF/).

## Visão geral {#section_035A62D65608423285D8A5A54731E2C5}

Os relatórios de [!DNL Analytics] e [!DNL Target] medem os participantes (as pessoas que entram nos testes), em vez dos visitantes do site.

Toda vez que um visitante visualiza o conteúdo da atividade na página, o [!DNL Target] faz uma chamada direta de servidor para servidor para [!DNL Analytics], incluindo qual atividade e experiência o visitante viu. [!DNL Target] também chama [!DNL Analytics] sempre que a conversão é feita. [!DNL Analytics] adiciona a conversão como um novo evento [!DNL Analytics] específico chamado &quot;Conversão de Atividade&quot;, que é rastreado junto com outros dados que [!DNL Analytics] coleta.

Quando a operação **[!UICONTROL Selecionar]** é usada e o relatório é classificado em *Participantes*, somente as experiências que receberam participantes durante o período selecionado são exibidas nos relatórios.

>[!NOTE]
>
>Os relatórios fornecidos por [!DNL Target] têm uma latência de quatro minutos. Para atividades viabilizadas pelo A4T, nos relatórios do [!DNL Target] e do [!DNL Analytics], pode levar até 24 horas após a atividade ser salva inicialmente para que os dados do relatório possam ser analisados por experiências. Os dados coletados durante as primeiras 24 horas ainda são precisos e atribuídos à experiência correta.

## Relatórios no Analytics {#analytics}

Após habilitar a integração A4T, o [!DNL Analytics] fornece várias dimensões e métricas para os relatórios A4T.

### Dimensões

| Dimensão | Descrição |
|---|---|
| **[!UICONTROL Análises para Destino]** | A ID principal transmitida pela integração. O formato dessa dimensão é `Activity ID:Experience ID:3rd ID`. As outras dimensões são classificações dessa dimensão. |
| **[!UICONTROL Atividades do Target]** | Uma classificação da dimensão **[!UICONTROL Analytics for Target]**. |
| **[!UICONTROL Experiências do Target]** | Uma classificação da dimensão **[!UICONTROL Analytics for Target]**. |
| **[!UICONTROL Atividade do Target]** > **[!UICONTROL Experiência]** | Uma classificação da dimensão **[!UICONTROL Analytics for Target]**. |
| **[!UICONTROL 3ª ID]** | Pode ser ignorada. |

### Métricas

| Métrica | Descrição |
|---|---|
| **[!UICONTROL Impressões da atividade]** | Corresponde ao número **[!UICONTROL Participantes]** no relatório [!DNL Target]. |
| **[!UICONTROL Conversões de atividade]** | Corresponde ao número de **[!UICONTROL Conversões personalizadas]** no relatório [!DNL Target]. |

Em [!DNL Analysis Workspace], use o painel **[!UICONTROL Analytics for Target]** para analisar atividades e experiências de [!DNL Target] com leveza e confiança. Para obter mais informações, consulte [Painel do Analytics for Target (A4T)](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/a4t-panel.html?lang=pt-BR).

>[!IMPORTANT]
>
>Se o relatório **[!UICONTROL Atividades do Target]** em [!DNL Analytics] listar &quot;não especificado&quot; em vez de listar as atividades, será necessária uma atualização da conta provisionada. Entre em contato com o Atendimento ao cliente para resolver esse problema.

Para obter informações e exemplos detalhados, abra o [tutorial Analytics &amp; Target: práticas recomendadas para análise](https://express.adobe.com/page/Lo3Spm4oBOvwF/), fornecido pela Adobe Experience League.

## Relatórios em [!DNL Target] {#section_C0D1F17F88374B6690BF904D7B83B42E}

Quando [!DNL Analytics] é usado como fonte de relatórios, os relatórios em [!DNL Target] mostram os dados coletados de [!DNL Analytics]. O relatório é um pouco diferente de outros [!DNL Target] relatórios:

* A lista **[!UICONTROL Públicos-alvo]** mostra os públicos-alvo disponíveis para o conjunto de relatórios [!DNL Analytics].
* A lista **[!UICONTROL Métrica]** mostra todas as métricas disponíveis até [!DNL Analytics], incluindo as métricas personalizadas ou calculadas que estão integradas ao [!DNL Analytics].
* Qualquer número que aumente será mostrado como um positivo no relatório, mesmo quando um aumento for indesejado. Por exemplo, mesmo que uma taxa de rejeição mais baixa seja o objetivo, uma taxa de rejeição mais alta será mostrada como o vencedor com o maior aumento. Ao tomar decisões com base nos relatórios, esteja ciente dessas métricas e de outras semelhantes, e se é preferível aumentar ou diminuir o valor.

Uma métrica ou um público pode ser aplicado ao relatório em [!DNL Target] após o início da atividade ou mesmo após a conclusão do teste. Não é necessário saber de antemão exatamente o que medir. O relatório [!DNL Analytics] completo pode ser visualizado diretamente da página do relatório de atividades.

## Criação da atividade {#section_311586E3FF5541E7A91D1A3CE5F9ACE3}

Durante a criação da atividade, uma meta deve ser especificada para a atividade na página **[!UICONTROL Configurações]**. Esta meta torna-se a métrica padrão para o relatório e é sempre listada como a primeira opção no seletor de métricas. Os segmentos para relatórios não podem ser selecionados como em uma atividade [!DNL Target] comum, pois um teste com [!DNL Analytics] usa [!DNL Adobe Analytics] segmentos em vez de [!DNL Target] públicos-alvo. Para obter o procedimento completo, consulte [Criar uma atividade que usa o Analytics como fonte de relatórios](/help/main/c-integrating-target-with-mac/a4t/campaign-creation.md).

## Cálculos de confiança offline {#section_B34BD016C8274C97AC9564F426B9607E}

Os intervalos de confiança e confiança para A4T podem ser calculados offline com o arquivo do Excel [!DNL Target] [Calculadora de confiança completa](/help/main/assets/complete_confidence_calculator.xlsx). O cálculo requer uma exportação de dados de [!DNL Analytics].

### Como a confiança é calculada {#offline-concept}

Para o A4T, um cálculo [Welch&#39;s t-test](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank} é usado para variáveis contínuas (em vez de métricas binárias). Em [!DNL Analytics], um visitante é sempre rastreado e cada ação executada é contada. Portanto, se um visitante comprar várias vezes ou atingir uma métrica de sucesso várias vezes, as ocorrências adicionais serão contadas. Isso torna a métrica uma variável contínua.

Para realizar o cálculo t-test de Welch, a &quot;soma dos quadrados&quot; é necessária para calcular a variância, que é usada no denominador da estatística t. [Cálculos estatísticos em testes A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md) explica os detalhes das fórmulas matemáticas usadas. A soma dos quadrados pode ser recuperada de [!DNL Analytics]. Para obter a soma dos dados dos quadrados, uma exportação em nível de visitante é necessária para a métrica que está sendo otimizada, por um período de tempo de amostra.

Por exemplo, ao otimizar para exibições de página por visitante, exporte uma amostra do número total de exibições de página por visitante para um intervalo de tempo especificado, talvez alguns dias (alguns milhares de pontos de dados são necessários). Em seguida, calcule o quadrado de cada valor e some os totais (a ordem das operações é crítica aqui). Este valor de &quot;soma dos quadrados&quot; é então usado na Calculadora de confiança completa. Use a seção &quot;receita&quot; dessa planilha para esses valores.

### Exportar dados de nível de visitante {#export-visitor-data}

As etapas a seguir usam o recurso de exportação de dados [!DNL Analytics] para solicitar os dados de nível de visitante.

1. Efetue logon no [!DNL Adobe Analytics].

1. Clique em **[!UICONTROL Ferramentas]** > **[!UICONTROL Data Warehouse]**.

1. Na guia **[!UICONTROL Solicitação de Data Warehouse]**, preencha os campos. Para obter mais informações sobre cada campo, consulte &quot;Descrições do Data Warehouse&quot; em [Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse.html?lang=pt-BR).

   +++ campos de solicitação do Data Warehouse

   | Campo | Instruções |
   |---|---|
   | **[!UICONTROL Nome da solicitação]** | Especifique um nome para a solicitação. |
   | **[!UICONTROL Data de relatório]** | Especifique um período de tempo e granularidade. |
   | **[!UICONTROL Segmentos disponíveis]** | Aplique um segmento, se necessário. |
   | **[!UICONTROL Detalhamentos]** | Selecione as dimensões desejadas. O padrão é pronto (OOTB), enquanto o Personalizado inclui eVars e props. |
   | **[!UICONTROL Métricas]** | Selecione as métricas desejadas. O padrão é OOTB, enquanto o Personalizado inclui eventos personalizados. |
   | **[!UICONTROL Visualização do relatório]** | Revise as configurações antes de agendar o relatório. |
   | **[!UICONTROL Agendar entrega]** | Digite um endereço de email para entregar o arquivo, nomeie o arquivo e selecione **[!UICONTROL Enviar imediatamente]**. |

   **[!UICONTROL Data do relatório]**: como prática recomendada, escolha não mais do que uma hora ou um dia de dados para a primeira solicitação. Os arquivos Data Warehouse demoram mais para processar quanto maior o período solicitado, portanto, é sempre uma prática recomendada solicitar um pequeno período de dados primeiro para garantir que o arquivo retorne o resultado esperado. Em seguida, acesse o Gerenciador de solicitações, duplique a solicitação e solicite mais dados na segunda vez. Além disso, se a granularidade for alternada para algo diferente de &quot;Nenhum&quot;, o tamanho do arquivo aumentará drasticamente.

   ![Data Warehouse](/help/main/c-reports/assets/datawarehouse.png)

   **[!UICONTROL Detalhamentos]**: é recomendável usar &quot;ID de visitante&quot; se as informações de nível de ID de visitante forem necessárias, em vez de &quot;ID de visitante da Experience Cloud&quot;.

   * ID de Visitante é a ID final usada por [!DNL Analytics]. É AID (se o cliente for antigo) ou MID (se o cliente for novo ou os cookies foram apagados desde a inicialização do serviço de ID de visitante da EMC).
   * A ID de visitante da Experience Cloud está definida somente para clientes novos ou que limparam os cookies desde a inicialização do serviço de ID de visitante da EMC.

   **[!UICONTROL Visualização do relatório]**:

   ![Data Warehouse 2](/help/main/c-reports/assets/datawarehouse2.png)

   **[!UICONTROL Agendar Entrega]**: o arquivo pode ser entregue via FTP em **[!UICONTROL Opções Avançadas de Entrega]**.

   ![Agendar entrega](/help/main/c-reports/assets/datawarehouse3.png)

   +++

1. Clique em **[!UICONTROL Solicitar esse relatório]**.

   A entrega do arquivo pode levar até 72 horas, dependendo da quantidade de dados solicitada. O progresso da solicitação pode ser verificado a qualquer momento clicando em **[!UICONTROL Ferramentas]** > **[!UICONTROL Data Warehouse]** > **[!UICONTROL Gerenciador de Solicitações]**. Para solicitar novamente os dados solicitados no passado, duplique a solicitação antiga do **[!UICONTROL Gerenciador de Solicitações]**.

Para obter mais informações sobre [!DNL Data Warehouse], consulte os seguintes links na documentação de ajuda do [!DNL Analytics]:

* [Criar uma solicitação do Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/t-dw-create-request.html?lang=pt-BR)
* [Práticas recomendadas do Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse-bp.html?lang=pt-BR)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-reporting.md}}
