---
keywords: perguntas frequentes; perguntas frequentes; analytics para target; a4T; aumento; ad hoc; construtor de relatórios; confiança
description: Encontre respostas para perguntas sobre aumento e confiança ao usar o Analytics for [!DNL Target] (A4T). O A4T habilita os relatórios do Analytics para [!DNL Target] atividades.
title: Aumento e Confiança - Perguntas frequentes sobre o A4T
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 42fd179b-944a-4a0a-b299-85ea4a7ea244
TQID: 'https://experienceleague.adobe.com/QirHdzsM8SfNeGdQPEPM51KUqD5TDFUQmaB4th4-htY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '537'
ht-degree: 4%
---
# Aumento e Confiança - Perguntas frequentes sobre o A4T {#a4t-faq-lift-and-confidence}

>[!BEGINSHADEBOX]

**Nesta página:** saiba mais sobre as respostas às perguntas frequentes sobre aumento e confiança quando [!DNL Analytics] é usado como fonte de relatórios para [!DNL Target] (A4T).

>[!ENDSHADEBOX]

Esta página responde perguntas frequentes sobre aumento e confiança quando [!DNL Adobe Analytics] é usado como fonte de relatórios para [!DNL Adobe Target] (A4T).

+++ Cálculos offline para A4T

Cálculos offline podem ser executados para A4T, mas requerem uma etapa com exportações de dados em [!DNL Analytics]. Para obter mais informações, consulte [Cálculos estatísticos em testes A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

+++

+++ Como o aumento e a confiança são calculados

**Aumento** é a diferença percentual entre os resultados da página de controle e uma variante de teste bem-sucedida.

**Confiança** é uma probabilidade, expressa como uma porcentagem, que é igual a `1 - p-value`, em que `p-value` é computado a partir de um teste t. Para obter mais informações, consulte [Cálculos estatísticos em testes A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

+++

+++ Aumento e confiança não disponíveis nas métricas calculadas

No momento, as métricas calculadas não são compatíveis com as funções de aumento e confiança. [!DNL Analytics] calcula métricas em um nível agregado, em vez de em um nível de visitante. A confiança, em particular, é um cálculo em nível de visitante.

Eventos não calculados (padrão) são aceitos em incentivo e confiança. Eles se tornam o numerador na função lift. O numerador não pode ser um cálculo em si. O denominador é a métrica de normalização (impressões, visitas ou visitantes). Alguns exemplos de eventos padrão incluem pedidos, receita, conversões de atividade, eventos personalizados 1-1000 e assim por diante. Métricas de otimização comuns, como taxa de conversão (Pedidos/Visitante) e RPV (Receita/Visitante), são compatíveis com aumento e confiança.

Exemplos de métricas ou casos de uso não compatíveis incluem:

* Valor médio de pedido (Receita/Pedido, por visitante). Não há suporte para AOV porque o numerador é uma métrica calculada. Em vez disso, a recomendação é considerar as duas métricas influenciadoras do AOV: Receita por visitante e Taxa de conversão.
* Métricas calculadas que são a soma dos eventos padrão. Por exemplo, dez formulários de cliente potencial diferentes podem ser rastreados em dez eventos separados e depois adicionados juntos para obter o total de envios de clientes potenciais. Um método recomendado para rastrear esses eventos é implementar um único evento de envio de cliente potencial em [!DNL Analytics] e usar uma eVar para coletar o tipo de formulário de cliente potencial. Esse método requer menos variáveis e garante que a métrica de envio de lead único possa ser usada em funções de aumento e confiança.

+++

+++ Cálculos de confiança no A4T

[!DNL Adobe Analytics] trata todas as métricas como não binárias e, portanto, calcula a confiança e os valores p de uma maneira diferente do uso de métricas binárias em um teste t regular. Especificamente, os cálculos usados pelo A4T permitem que cada usuário tenha um resultado de métrica contínua (não apenas 1 ou 0 para cada usuário), de modo que a variação (ou, relativamente, o desvio padrão) para cada experiência deve ser calculada adequadamente. Pedidos extremos não são considerados. Além disso, o cálculo de confiança não aplica uma correção Bonferroni para várias ofertas.

+++

+++ Aumento e confiança na Ad Hoc Analysis e no Report Builder

O incentivo e a confiança não funcionam na Ad Hoc Analysis ou no Report Builder e não podem ser calculados manualmente para variáveis contínuas. É possível calculá-los manualmente para métricas binárias.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-lift-and-confidence.md}}
