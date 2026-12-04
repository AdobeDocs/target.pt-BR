---
keywords: kit de boas-vindas;kit de boas-vindas do target;introdução;introdução do
description: Introdução a uma primeira atividade no Adobe [!DNL Target] para obter o ROI sobre o investimento.
title: 'Capítulo 7: Criar e executar a primeira atividade do [!DNL Target]'
feature: Overview
role: User
level: Beginner
exl-id: 4d07b088-a577-4c82-b35f-18d0be8428d8
TQID: 'https://experienceleague.adobe.com/q9wWzcT6SV-CjcPBnxGmf4Nqwh8hIFBclxBo5O8nQ-M'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '1596'
ht-degree: 13%
---

# Capítulo 7: Criar e executar a primeira atividade do [!DNL Target] {#welcome-kit-7}

>[!BEGINSHADEBOX]

**Nesta página:** Aprenda a escolher uma rota, gerar uma ideia e planejar uma primeira atividade [!DNL Target] com o Planejador de Atividades antes de criá-la e iniciá-la.

>[!ENDSHADEBOX]

Uma primeira atividade [!DNL Target] para um site, site móvel ou aplicativo móvel não precisa ser muito complexa, mas pode fornecer ROI rápido e mostrar o potencial de usar o [!DNL Target] para testar e personalizar. Dependendo da organização e de seu foco, há três rotas para essa primeira atividade.

A chave para uma primeira atividade é estabelecer uma linha de base da métrica de negócios a ser melhorada, como receita, click-throughs, envios de formulários ou registros concluídos. Em um teste A/B, a experiência ou oferta atual pode ser usada com frequência como um &quot;controle&quot; e o impacto de uma variante dessa experiência ou oferta é medido em relação a ela. Com a maioria das atividades de personalização, o desempenho da experiência atual é determinado idealmente antes do lançamento de uma versão personalizada. Isso permite medir o impacto da personalização.

## Escolha um roteiro para a primeira atividade

### Rota 1: Teste A/B para todo o tráfego de visitantes

Uma atividade básica de [Teste A/B](/help/main/c-activities/t-test-ab/test-ab.md) testa uma variação de uma oferta ou experiência em relação a uma ou mais variações para ver quais deles os visitantes preferem. Quando somente a variante vencedora é necessária, a IA pode fornecer resultados mais rápidos selecionando [Alocação automática](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) na segunda etapa do fluxo de trabalho de configuração do teste A/B.

Exemplo: uma empresa de mídia testa sua cópia atual para uma oferta de assinatura de presente em sua página inicial da web ou site móvel para ver qual variação faz com que mais visitantes comprem uma assinatura de presente. Com a Alocação automática, a atividade muda mais tráfego para a variante vencedora conforme o teste é executado. Caso contrário, a experiência vencedora será colocada em funcionamento manualmente após a conclusão do teste.

### Rota 2: Personalizar para um público-alvo específico

Uma atividade de [Direcionamento de experiência](/help/main/c-activities/t-experience-target/experience-target.md) (XT) segmenta um público específico que é conhecido por ser valioso com uma oferta ou experiência que é conhecida por ter uma boa repercussão com ela.

Exemplo: uma companhia aérea é direcionada a seus membros de nível platinum com uma oferta especial que dobra seus pontos em sua próxima compra de voo para recompensá-los e aumentar ainda mais a fidelização do cliente.

### Rota 3: Aplicar IA e automação para personalizar em escala para visitantes individuais

Uma atividade orientada por IA pode fornecer a melhor experiência de vários visitantes, selecionando [Direcionamento automático](/help/main/c-activities/auto-target/auto-target-to-optimize.md) na segunda etapa do fluxo de trabalho de configuração do teste A/B. O uso do Direcionamento automático para uma primeira atividade é útil quando não se sabe qual experiência terá impacto com visitantes diferentes. Com o Direcionamento automático, o aprendizado de máquina avalia e classifica atributos preditivos em tempo real e determina quais atributos de visitantes são mais importantes para decidir qual experiência fornecer.

Exemplo: uma empresa de telecomunicações que vende várias marcas e modelos de telefone ativa o Direcionamento automático para usar automação e aprendizado de máquina para determinar qual de quatro experiências ou ofertas diferentes em sua página inicial ou tela de abertura de aplicativos móveis terá melhor repercussão com sua grande variedade de visitantes.

## Gerar uma ideia de atividade

Um teste básico de cor de botão ou alteração de cópia é possível, mas um teste que mostra como o [!DNL Target] pode mover as métricas empresariais mais importantes é mais valioso. Idealmente, a atividade também chama a atenção dos executivos da suíte C e dos líderes das unidades de negócios.

Veja a seguir algumas maneiras de criar ideias de atividade que são simples de implementar, mas que podem causar um grande impacto nos negócios:

* **Usar o que já é conhecido.** Os clientes podem já ser bem conhecidos, com uma boa noção do que vai repercutir bem com eles. Use-o para desenvolver experiências personalizadas.
* **Usar a solução de análise.** Procure locais no site onde os clientes abandonaram um fluxo de compra ou rejeitaram uma página. Revise as páginas e faça uma hipótese sobre o que pode estar fazendo com que elas saiam antes de executar a ação desejada.
* **Usar observação.** Analise algumas páginas principais no site e use o instinto para identificar coisas que precisam ser melhoradas. A página de detalhes do produto pode estar cheia de texto e poluída, então simplifique-a. Um botão de compra pode ser difícil de encontrar, portanto, mova-o para um local mais visível.
* **Analise os concorrentes.** Uma análise rápida de sites de concorrentes pode revelar designs, ofertas, cópias e outros elementos que parecem altamente eficazes na obtenção de resultados comerciais. Considere maneiras de experimentar essas abordagens no site.
* **Use o feedback do cliente.** Os clientes podem ter sugerido melhorias em sua experiência por meio de uma pesquisa online ou chamada ao atendimento ao cliente. Identifique um ponto problemático que vários mencionaram e crie uma experiência que possa eliminá-lo.

Uma ideia de teste proposta deve ser explicável, idealmente com dados, em termos de por que ela pode melhorar a experiência do cliente e as métricas que são importantes para a empresa.

## Planejar a atividade com o Planejador de atividades

O [Planejador do Adobe Target Activity](/help/main/assets/activity-planner.pdf) está incluído como um PDF independente que pode ser salvo e usado repetidamente. Clique no link para exibir o arquivo do PDF e clique com o botão direito do mouse para baixá-lo. Cada área do planejador precisa ser concluída para executar uma atividade eficaz. Use o planejador ao debater ideias para atividades de teste e personalização com outras pessoas.

![Planejador do Adobe Target Activity](/help/main/c-intro/assets/activity-planner.png)

A lista a seguir descreve o tipo de pensamento que entra em cada área do planejador:

* **O que pode ser melhorado?**

  Select o canal ou ponto de contato para melhorar. Adicione o URL do item ou descreva-o. Nesse caso, adicione o URL da página da Web para a qual uma variação de teste ou experiência personalizada está planejada.

* **Qual é a sua hipótese?**

  Explique claramente o problema com a experiência da página da Web atual, incluindo dados ou fontes usados para identificar o problema. Explique o que está planejado para mudar e por que acredita-se que a mudança melhore a experiência do cliente. Por fim, explique o resultado esperado e descreva o valor comercial, em termos de métricas de sucesso de negócios, que a nova experiência deve fornecer.

* **Que tipo de atividade é necessário?**

  Select a caixa de seleção do tipo de atividade a ser executada. [Tipos de atividade do Target](/help/main/c-activities/target-activities-guide.md) e [Capítulo 2: Principais características do Target](/help/main/c-intro/target-welcome-kit-2.md) descrevem os diferentes tipos de atividade disponíveis.

* **Quem é o público-alvo?**

  Em um teste A/B com uma experiência de controle e uma variante, por exemplo, toda a população de visitantes pode ser incluída. Por padrão, o [!DNL Target] fornece 50% para o controle e 50% para a variante. Ao personalizar, descreva o público ou públicos para personalizar. Ao usar IA, observe que ela é personalizada para o indivíduo. A hipótese deve indicar por que um público-alvo específico é escolhido para uma atividade, se um for escolhido.

* **Quais são as métricas primária e secundária para medir o impacto da atividade?**

  Descreva as métricas de negócios que indicam o sucesso da atividade, por exemplo, maior receita por visitante (RPV), taxa de conversão ou valor médio de pedido (AOV). Quanto mais impacto vincular aos resultados financeiros da empresa, melhor. Portanto, vincular o impacto à receita é o ideal.

  As métricas secundárias seguem a mesma abordagem. O Select é uma métrica que ajuda a medir o impacto da atividade nos negócios.

* **Quais recursos e equipes precisam estar envolvidos?**

  Se a atividade exigir a assistência de um designer, um desenvolvedor da Web ou um analista de dados, documente isso aqui, explicando o que cada um precisa fazer como parte da atividade.

* **Se estiver executando um teste, por quanto tempo esse teste precisa ser executado para atingir significância?**

  Um determinado número de visitantes na população de teste é necessário para tirar uma conclusão estatisticamente significativa do teste. Com apenas dois participantes, por exemplo, haveria pouca confiança nos resultados.

  [!DNL Target] depende de princípios estatísticos para determinar se os resultados de um teste são estatisticamente válidos. A [!DNL Adobe Target] [Calculadora de Tamanho da Amostra](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6) ajuda a determinar por quanto tempo executar um teste, com base na confiança necessária nos resultados. Clique no link **[!UICONTROL Saiba Mais]** nesta caixa do planejador para abrir e usar a calculadora.

* **Qual é a importância desta atividade?**

  Nenhuma organização tem recursos ilimitados para executar todas as atividades de teste e personalização desejadas. Use essa área para atribuir um número, por exemplo, de 1 a 5, ou um rótulo, como baixo, médio ou alto, que reflita a importância relativa da atividade para a empresa. Em muitos casos, uma atividade é priorizada considerando o nível de esforço, tempo e custo de configurá-la em relação ao nível de compensação que ela pode oferecer.

* **Quais são os resultados?**

  Depois que a atividade for concluída, documente os resultados vinculando-os à hipótese original, aos públicos-alvo importantes usados na atividade e às métricas de sucesso primárias e secundárias anotadas acima. [Capítulo 8: Comunicar os resultados da atividade](/help/main/c-intro/target-welcome-kit-8.md) descreve como comunicá-los.

* **O que precisa ser refinado na atividade? Quais são as próximas etapas?**

  Os resultados da atividade geralmente fornecem insights sobre as próximas ações. Se uma variação de experiência tiver sido extremamente bem-sucedida, talvez valha a pena codificá-la no site. Pode haver oportunidades para aplicar esse sucesso em outras páginas semelhantes. Os resultados também podem indicar mais trabalho necessário para melhorar a experiência do cliente na página. Use essa área para documentar os principais aprendizados da atividade e o que será feito com base nesses aprendizados.

## Abrir o Target e criar e iniciar a atividade

Após a conclusão do Planejador de atividades, crie a atividade em [!DNL Target]. No [!DNL Target], uma página da Web pode ser modificada no [Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md#vec-overview). Para obter instruções passo a passo, consulte [Criar uma atividade de Teste A/B](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md#create-ab-activity).

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-7.md}}
