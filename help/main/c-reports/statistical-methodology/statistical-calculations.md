---
keywords: relatórios;metodologia estatística;cálculos estatísticos;estatísticas;média;taxa de conversão;receita por visitante;rpv;intervalo de confiança;aumento;teste t de correção;cálculos offline
description: Saiba mais sobre os cálculos estatísticos usados nas atividades manuais [!UICONTROL Teste A/B] em [!DNL Adobe Target].
title: Como posso saber mais sobre os cálculos estatísticos usados nas atividades de [!UICONTROL Teste A/B]?
feature: Reports
role: User
level: Experienced
exl-id: 5f7377b9-0567-4b6f-8968-4696b2088d0a
TQID: 'https://experienceleague.adobe.com/LEFFg6KjhxYM0jMRGOPcHwLzZ07SOBh-Faf3JK3Pfn4'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '1506'
ht-degree: 1%
---
# Cálculos estatísticos em testes A/Bn

Este artigo documenta os cálculos estatísticos detalhados usados em testes A/Bn manuais no [!DNL Adobe Target]. As definições são fornecidas para **[!UICONTROL Taxa de Conversão]**, **[!UICONTROL Intervalo de Confiança da Taxa de Conversão]**, **[!UICONTROL Aumento]**, **[!UICONTROL Intervalo de Confiança para Aumento]**, **[!UICONTROL Confiança]** e **[!UICONTROL Métricas de decisão Bayesianas]**.

Uma atividade **[!UICONTROL Teste A/B]** (Manual) dá suporte a duas metodologias estatísticas, selecionadas por atividade em [Metas e Configurações](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_statistical-methodology):

* [Teste t de Welch](#welchs-t-test): uma metodologia frequencista que relata uma porcentagem de **[!UICONTROL Confiança]** e um intervalo de confiança, com base em um teste de hipótese de tamanho de amostra fixo. Usado para atividades com uma meta principal de **[!UICONTROL Receita]** ou **[!UICONTROL Envolvimento]**.

* [Bayesiano](#bayesian-statistics): relata resultados como probabilidades, como **[!UICONTROL Chance de Controlar]** e intervalos confiáveis, calculados a partir da distribuição posterior completa da métrica de meta de cada experiência. Esta configuração só está disponível para atividades cuja métrica de meta principal é **[!UICONTROL Conversão]**.

## Teste t de Welch

### Desempenho médio

A seção a seguir explica os cálculos usados na ilustração a seguir.

![Relatório de destino mostrando a [!UICONTROL Taxa de conversão], [!UICONTROL Intervalo médio de elevação e confiança] e [!UICONTROL Confiança] de uma atividade de Teste A/B.](/help/main/c-reports/statistical-methodology/img/target_report.png)

#### Taxa de conversão e Campanhas de receita por visitante (RPV)

A ilustração a seguir mostra **[!UICONTROL Taxa de Conversão]**, **[!UICONTROL Intervalo de Confiança da Taxa de Conversão]** e o número de **[!UICONTROL Conversões]** em um relatório [!DNL Target]. Por exemplo, a primeira linha mostra que para a Experiência A: a **[!UICONTROL Taxa de Conversão]** é 25,81% com um **[!UICONTROL Intervalo de Confiança]** de ±7,7% e 32 conversões foram registradas. Considerando que 124 visitantes visualizaram a experiência, isso equivale a 32/124 = 25,81%.

<p style="text-align:center;"><img width="25%" src="img/conv_rate.png"></p>

A taxa de conversão ou a **média**, *μ<sub>ν</sub>*, para cada experiência *ν* em um experimento é definida como uma proporção da soma da métrica em relação ao número de unidades atribuídas a essa métrica, *N<sub>ν</sub>*:

<p style="text-align:center;"><img width="125px" src="img/mean_definition.png"></p>

Aqui,

* *Y<sub>iewer</sub>* é o valor da métrica para cada unidade *i* atribuída a uma determinada experiência *ν*.

* A soma sobre as unidades *i* depende da escolha da metodologia de contagem.

  * Se **[!UICONTROL Visitors]** for usado como a metodologia de contagem, cada unidade será um visitante único definido como um participante único na atividade durante toda a vida útil da atividade.
  * Se **[!UICONTROL Visitas]** for usada como a metodologia de contagem, cada unidade será uma visita única definida como um participante único em uma experiência durante uma sessão [!DNL Target] (com uma única `sessionId`). Quando o `sessionId` é alterado ou o visitante atinge a etapa de conversão, uma nova visita é contada.
  * Se **[!UICONTROL Impressões de atividade]** for usada como a metodologia de contagem, cada unidade será uma impressão exclusiva definida sempre que um visitante carregar qualquer página da atividade.

### [!UICONTROL Intervalo de confiança de Média]/[!UICONTROL Taxa de conversão]

O intervalo de confiança da taxa de conversão é intuitivamente definido como um intervalo de taxas de conversão possíveis consistente com os dados subjacentes.

Ao executar experimentos, o índice de conversão para uma determinada experiência é uma *estimativa* do índice de conversão &quot;verdadeiro&quot;. Para quantificar a incerteza nesta estimativa, [!DNL Target] usa um intervalo de confiança. [!DNL Target] sempre relata um intervalo de confiança de 95%, o que significa que, no final, 95% dos intervalos de confiança calculados incluem o verdadeiro índice de conversão da experiência.

Um número de &quot;Confiança&quot; também é relatado ao lado da experiência principal ou vencedora no momento. Este número é relatado somente até que a **[!UICONTROL Confiança]** da experiência principal atinja pelo menos 60%. Se duas experiências estiverem presentes na atividade, esse número representará o nível de confiança de que a experiência está tendo um desempenho melhor do que a outra experiência. Se mais de duas experiências estiverem presentes na atividade, esse número representará o nível de confiança de que a experiência está tendo um desempenho melhor do que a experiência de &quot;Controle&quot; definida. Se a experiência de &quot;Controle&quot; estiver ganhando, nenhum valor de &quot;Confiança&quot; será relatado.

Um intervalo de confiança de 95% da taxa de conversão *μ<sub>ν</sub>* é definido como o intervalo de valores:

<p style="text-align:center;"><img width="30%" src="img/confidence_interval.png"></p>

Quando o erro-padrão da média é definido como

<p style="text-align:center;"><img width="75px" src="img/se_conv_continuous.png"></p>

Se for utilizada uma estimativa imparcial do desvio-padrão da amostra:

<p style="text-align:center;"><img width="200px" src="img/stdev_definition.png"></p>

Quando a campanha é uma campanha de taxa de conversão (ou seja, a métrica de conversão é binária), o erro padrão se reduz a:

<p style="text-align:center;"><img width="150px" src="img/se_conv.png"></p>

### Aumento

A ilustração a seguir mostra **[!UICONTROL Aumento]** e **[!UICONTROL Intervalo de Confiança do Aumento]** em um Relatório [!DNL Target]. O número representa a média do intervalo dos limites de aumento, e a seta reflete se o aumento é positivo ou negativo. A seta é exibida em cinza até que a confiança passe de 95%. Depois que a confiança ultrapassa o limite, a seta é verde ou vermelha com base em um aumento positivo ou negativo.

<p style="text-align:center;"><img width="35%" src="img/lift.png"></p>

O aumento entre uma experiência *ν* e a experiência de controle *ν<sub>0</sub>* é o &quot;delta&quot; relativo em taxas de conversão, definido como

<p style="text-align:center;"><img width="15%" src="img/lift_definition.png"></p>

Em que as taxas de conversão individuais são as definidas acima. De maneira mais simples,

```
Lift(Experience N) = (Performance_Experience_N - Performance_Control)/ Performance_Control
```

Se o índice de conversão da experiência de controle *ν<sub>0</sub>* for 0, não haverá aumento.

### [!DNL Confidence Interval of Lift]

O gráfico boxplot na coluna **[!UICONTROL Intervalo de aumento médio e de confiança]** representa o valor médio e 95% **[!UICONTROL Intervalo de confiança de aumento]**. O boxplot é cinza quando há qualquer sobreposição no intervalo de confiança de uma determinada experiência de não controle com o intervalo de confiança da experiência de controle. O boxplot é verde ou vermelho quando o intervalo de confiança da experiência é acima ou abaixo do intervalo de confiança da experiência de controle.

O erro padrão do aumento entre uma experiência *ν* e a experiência de controle *ν<sub>0</sub>* é definido como:

<p style="text-align:center;"><img width="35%" src="img/se_lift.png" alt="metric-average"></p>

Em seguida, o Intervalo de confiança de 95% do aumento é:

<p style="text-align:center;"><img width="40%" src="img/lift_CI.png"></p>

Este cálculo usa o método &quot;Delta&quot; e é descrito [com mais detalhes neste documento](/help/main/assets/confidence_interval_lift.pdf)

### [!UICONTROL Confiança]

A última coluna mostra a confiança em um relatório [!DNL Target]. A confiança de uma experiência é uma probabilidade (denotada como uma porcentagem) de obter um resultado tão extremo quanto o observado, dada a hipótese nula ser verdadeira. Em termos de valores p, a confiança exibida é de *1 - valor p*. Intuitivamente, maior confiança significa que é menos provável que a experiência de controle e não controle tenha taxas de conversão iguais.

Em [!DNL Target], um teste t de **Welch** de duas caudas é executado entre a experiência de teste e a experiência de controle para testar se os meios de experiências de teste e controle são os mesmos. Como geralmente não sabemos se os tamanhos e as variações de amostra de dois grupos são os mesmos antes de executar o experimento, e o [!DNL Target] também permite que porcentagens desiguais de tráfego sejam enviadas para cada experiência, não pressupomos que a variação de cada experiência seja igual. Assim, o teste t de Welch é escolhido em vez do teste t de Student.

Para executar o teste t de Welch, primeiro começamos a calcular a estatística t e os graus de liberdade, em seguida, executamos um teste t de duas caudas para gerar o valor p. Por fim, calculamos a confiança com base no valor p.

A estatística *t* é definida como a diferença entre as médias de quaisquer duas variáveis aleatórias independentes, *ν* e *ν<sub>0</sub>*, dividida pelo erro padrão da diferença:

<p style="text-align:center;"><img width="100px" src="img/t_value.png"></p>

Onde *μ<sub>v</sub>* e *μ<sub>v0</sub>* são os meios de *ν* e *ν<sub>0{10 μ{12 μ<sub>, respectivamente, e o erro padrão da diferença entre*&#x200B;µ}v </sub>*e*&#x200B;µ}v0 </sub>*é dado por:</sub>*<sub>

<p style="text-align:center;"><img width="150px" src="img/standard_error_diff.png"></p>

Onde *σ<sup>2</sup><sub>v</sub>* e *σ<sup>2</sup><sub>v<sub>0</sub></sub>* são as variações de duas experiências *ν* e *ν<sub>0{13 ν{22 ν<sub>0</sub>*, respectivamente, e *N<sub>v</sub>* e *N<sub>v<sub>0</sub></sub>* são tamanhos de amostra para *µ} e*&#x200B;µ}, respectivamente.</sub>**

Para o teste t de Welch, o grau de liberdade é calculado do seguinte modo:

<p style="text-align:center;"><img width="180px" src="img/degree_of_freedom.png"></p>

O grau de liberdade para *ν* e *ν<sub>0</sub>* é definido como:

<p style="text-align:center;"><img width="100px" src="img/df_v.png"></p>

<p style="text-align:center;"><img width="100px" src="img/df_v0.png"></p>

Em seguida, o valor p pode ser calculado a partir da área na parte traseira da distribuição *t*:

<p style="text-align:center;"><img width="20%" src="img/p_value.png"></p>

Finalmente, a confiança relatada em [!DNL Target] é definida como:

<p style="text-align:center;"><img width="20%" src="img/confidence.png"></p>

## Estatísticas bayesianas

Em vez de calcular um valor p a partir de uma distribuição aproximada, o relatório de uma atividade **[!UICONTROL bayesiana]** expressa resultados como probabilidades, computadas a partir da distribuição posterior completa da métrica de meta de cada experiência. Isso torna seguro monitorar um relatório **[!UICONTROL Bayesiano]** continuamente, pois não há nenhuma penalidade estatística para verificar os resultados antes de um tamanho de amostra fixo ser atingido, e ele pode convergir mais rápido em amostras menores que o teste t de **[!UICONTROL Welch]**.

A metodologia **[!UICONTROL Bayesiana]** também permite que profissionais de marketing se alimentem de uma hipótese com base em suas experiências passadas e resultados para a variante de controle.

A metodologia **[!UICONTROL Bayesiana]** só está disponível para atividades cuja métrica de meta primária é **[!UICONTROL Conversão]**, atividades com uma **[!UICONTROL Receita]** ou **[!UICONTROL Envolvimento]** meta principal sempre usam **[!UICONTROL teste t de Welch]**. Para obter mais informações sobre como selecionar uma metodologia, consulte [Metas e configurações](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_statistical-methodology).

### Intervalo médio de aumento e credibilidade

<p style="text-align:center;"><img width="35%" src="img/bayesian_1.png"></p>

O aumento médio e o intervalo de credibilidade juntos medem a melhora do desempenho e sua incerteza em uma atividade **[!UICONTROL Bayesiana]**. O aumento médio é a variação percentual média entre um tratamento e o controlo, enquanto o intervalo de credibilidade define o intervalo dentro do qual o aumento verdadeiro se situa a uma probabilidade especificada.

### [!UICONTROL Chance de Controlar]

<p style="text-align:center;"><img width="35%" src="img/bayesian_2.png"></p>

**[!UICONTROL Chance de Superar o Controle]** é a probabilidade de a métrica de meta de uma experiência superar a experiência **[!UICONTROL Controle]**, por exemplo, &quot;92% de chance B supera A&quot;. Esta é a principal métrica de decisão para uma atividade **[!UICONTROL Bayesiana]**: uma experiência desafiante é uma candidata a substituir **[!UICONTROL Controle]** quando sua **[!UICONTROL Chance de Superar Controle]** atingir o limite de decisão da atividade.

<!--
### [!UICONTROL Probability to be Best]

[!UICONTROL Probability to be Best] is the probability that an experience is the single best of all experiences in the activity. Use this decision metric to pick which winner to ship in a test with more than one challenger experience.
-->

## Execução de cálculos offline

O [download do relatório de CSV](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md) inclui apenas dados brutos e não inclui métricas calculadas, como receita por visitante, aumento ou confiança usada para testes A/B.

Para calcular essas quantidades estatísticas, baixe o arquivo do Excel [!DNL Target] [Calculadora de Confiança Completa](/help/main/assets/complete_confidence_calculator.xlsx) para inserir o valor da atividade.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-statistical-methodology-statistical-calculations.md}}
