---
keywords: Target Standard; Recomendações; Target Premium; Automated Personalization; direcionamento automático; direcionamento automático; permissões; o que é o adobe target;
description: Aprenda os conceitos básicos do Adobe [!DNL Target] Standard e do Adobe [!DNL Target] Premium. [!DNL Target] A versão Premium inclui recursos avançados não disponíveis no produto padrão.
landing-page-description: Personalize a experiência de seus clientes para maximizar a receita em sites da Web e móveis, aplicativos, mídia social e outros canais digitais.
short-description: Personalize a experiência de seus clientes para maximizar a receita em sites da Web e móveis, aplicativos, mídia social e outros canais digitais.
title: O que é o Target?
feature: Overview
role: User, Leader
level: Beginner
exl-id: 0e729c71-618b-4ab8-93a3-d37e73ec2740
TQID: 'https://experienceleague.adobe.com/Mr8fwY1FNfJShSezC50YX1QeBagmuovUySsQUO8jPqo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1635'
ht-degree: 47%
---
# Introdução ao [!DNL Target] {#intro-target}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba o que é [!DNL Adobe Target], como [!DNL Target Standard] e [!DNL Target Premium] diferem e onde encontrar o kit de boas-vindas e os recursos de treinamento.

>[!ENDSHADEBOX]


>[!CONTEXTUALHELP]
>id="target_sample_size_ab_daily_traffic"
>title="Tráfego diário"
>abstract="Quantos usuários entram no experimento a cada dia. Se não souber o tráfego diário, escolha \&quot;Volume de tráfego\&quot; acima e a calculadora calculará esse valor usando as demais entradas."

>[!CONTEXTUALHELP]
>id="target_sample_size_setup"
>title="Configurar o teste"
>abstract="Esses campos definem o teste A/B, o que se espera ver e o grau de confiança necessário no resultado. O campo vinculado ao que foi selecionado acima será calculado automaticamente. Preencha o restante com os valores esperados."

>[!CONTEXTUALHELP]
>id="target_sample_size_number_experiences"
>title="Número de experiências"
>abstract="Número de variantes no experimento, incluindo o controle. Um teste A/B tem 2 braços. Cinco variantes mais um controle é igual a 6. Mais braços exige proporcionalmente mais tráfego para manter a potência estatística."

>[!CONTEXTUALHELP]
>id="target_sample_size_duration"
>title="Duração do teste A/B"
>abstract="Por quantos dias o experimento será realizado. Durações mais longas dão ao experimento mais tempo para coletar dados, permitindo detectar efeitos menores de maneira confiável. Durações mais curtas precisam de efeitos maiores ou de mais tráfego diário para alcançar um resultado confiável."

>[!CONTEXTUALHELP]
>id="target_sample_size_minimum_detectable_effect"
>title="Efeito mínimo detectável"
>abstract="A menor melhoria que vale a pena detectar, a alteração mínima na métrica que motivaria uma ação. Este é o tamanho do aumento em pontos percentuais, não a alteração percentual em relação à linha de base. Por exemplo, se a linha de base for 5% e um aumento de 1 ponto percentual for relevante, digite 1."

>[!CONTEXTUALHELP]
>id="target_sample_size_expected_improvement"
>title="Melhorias esperadas"
>abstract="A melhoria que se espera que o experimento produza."

>[!CONTEXTUALHELP]
>id="target_sample_size_variance"
>title="Variância"
>abstract="A dispersão dos valores da métrica, não a média dela. Uma métrica como taxa de cliques (em sua maioria 0 s e 1 s) tem baixa variância, uma métrica como receita por usuário (poucos usuários que gastam muito, muitos que gastam pouco) pode ter variância muito maior. Se não tiver certeza, deixe o valor padrão de 1."

>[!CONTEXTUALHELP]
>id="target_sample_size_confidence_level"
>title="Nível de confiança"
>abstract="A confiança necessária para considerar que um resultado não é um simples acaso antes de chamá-lo de real, o limiar de significância estatística. Um nível de confiança de 95% significa que há no máximo 5% de chance de um falso positivo. Valores mais altos reduzem falsos positivos, mas exigem mais dados."

>[!CONTEXTUALHELP]
>id="target_sample_size_statistical_power"
>title="Potência estatística"
>abstract="A probabilidade de detectar um efeito se realmente existir, a sensibilidade do experimento. 80% de potência significa que há 80% de chance de detectar um efeito real. Uma potência mais alta reduz os falsos negativos, mas exige mais tráfego ou um tempo de execução mais longo."

>[!CONTEXTUALHELP]
>id="target_sample_size_traffic_mode"
>title="Modo de tráfego"
>abstract="Como os usuários entram no experimento. Contínuo: os usuários entram diariamente durante o experimento. O tráfego muda automaticamente para variantes de melhor desempenho à medida que os resultados chegam."

>[!CONTEXTUALHELP]
>id="target_sample_size_metric_type"
>title="Tipo de métrica"
>abstract="Que tipo de métrica você está medindo. Porcentagem: use essa opção para resultados binários, como cliques ou conversões, em que cada usuário faz ou não algo. Número: use essa opção para métricas como receita ou exibições de página, onde o valor pode variar bastante de usuário para usuário."

>[!CONTEXTUALHELP]
>id="target_sample_size_auto_daily_traffic"
>title="Tráfego diário"
>abstract="Quantos usuários entram no experimento a cada dia. Usado para experimentos contínuos executados ao longo de vários dias, com o tráfego sendo direcionado automaticamente para variantes de melhor desempenho à medida que os resultados chegam."

>[!CONTEXTUALHELP]
>id="target_sample_size_baseline_metric_rate"
>title="Taxa de métrica da linha de base"
>abstract="O desempenho atual antes do início do experimento, a média do braço de controle. Sempre obrigatório. Para métricas de porcentagem, insira como uma porcentagem: se 5% dos visitantes clicarem em Comprar hoje, insira 5. Para métricas de contagem, insira o valor decimal bruto."


O [!DNL Adobe Target], parte do [!DNL Adobe Experience Cloud], fornece ferramentas para personalizar a experiência do cliente na Web, em sites móveis, em aplicativos, em redes sociais e em outros canais digitais. O [!DNL Target] ajuda a maximizar a receita e pode ser licenciado como [!DNL Target Standard] ou [!DNL Target Premium].

O diagrama a seguir resume os recursos das duas licenças:

![Visão geral do Adobe Target: os recursos do Target Standard e do Target Premium](/help/main/c-intro/assets/target-overview.png)

## [!UICONTROL Target Standard] {#section_ACD5EFF17AAB4E979CBEFA0145CCD905}

[!DNL Target Standard] é o front-end para [!DNL Adobe Target]. Ela permite a criação visual e o gerenciamento de testes A/B e atividades de direcionamento baseadas em regras. O [!DNL Target] oferece suporte para a inserção de código personalizado dentro e fora do fluxo de trabalho do [**[!UICONTROL Visual Experience Composer]**](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC). O [!DNL Target Standard] oferece uma estratégia de implementação simplificada para suas propriedades digitais, com uma única linha de código em cada página que gerencia toda a comunicação entre o seu site e o [!DNL Target].

As práticas recomendadas do setor estão integradas no [!DNL Target Standard], o que o torna adequado para usuários novos e experientes. Você pode compartilhar dados e resultados e colaborar com membros da equipe usando o [!DNL Adobe Experience Cloud].

## [!DNL Target Premium] {#premium}

[!BADGE Premium]{type=Positive}

[!DNL Target Premium] é uma oferta avançada que requer uma licença para adicionar recursos premium ao [!DNL Target Standard]. Todos os artigos [!DNL Target Premium] nos guias [!DNL Target] incluem o selo **[!UICONTROL Premium]** na parte superior de cada página ou incorporados próximos ao texto afetado. A medalha **[!UICONTROL Premium]** é clicável e está vinculada a esta seção.

[!DNL Target Premium] inclui os seguintes recursos:

| Recurso | Detalhes |
|--- |--- |
| [**[!UICONTROL Automated Personalization]**](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview) (AP) | Usa algoritmos avançados de aprendizado automatizado para fornecer experiências personalizadas e melhorar as taxas de conversão para interações digitais. A AP registra a atividade do visitante e cria perfis para direcionar conteúdo a visitantes semelhantes. Ele rastreia as respostas ao conteúdo para indivíduos e para a população e usa a modelagem para direcionar automaticamente a cada visitante com base em tudo o que se sabe sobre ele. A AP é totalmente automatizada e aprende continuamente com o mínimo de análise humana. Ele cria modelos que determinam em quais produtos um visitante provavelmente está interessado e coleta e armazena informações nos perfis do visitante. Vários algoritmos garantem o melhor modelo para o seu sistema. |
| [**[!UICONTROL Direcionamento automático]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Usa aprendizagem de máquina avançada para identificar experiências de alto desempenho definidas pelo profissional de marketing. Em seguida, ele oferece a experiência mais personalizada para cada visitante, com base nos perfis individuais do cliente e no comportamento de visitantes anteriores com perfis semelhantes. O **[!UICONTROL Direcionamento automático]** ajuda a personalizar o conteúdo e a gerar conversões. |
| [**[!UICONTROL Recomendações]**](/help/main/c-recommendations/recommendations.md) | Atividades que exibem automaticamente produtos ou conteúdo que podem ser do interesse dos clientes, com base na atividade anterior do usuário. O **[!UICONTROL Recommendations]** ajuda a direcionar os clientes para itens relevantes que podem ser novidade para eles. Consulte [Exemplos de recomendações](#recommendations-examples). |
| [**[!UICONTROL Recommendations como uma oferta]**](/help/main/c-recommendations/recommendations-as-an-offer.md) | Permite incluir recomendações nas atividades de **[!UICONTROL Teste A/B]**, **[!UICONTROL Alocação automática]**, **[!UICONTROL Direcionamento automático]** e **[!UICONTROL Direcionamento de experiência]** (XT). Consulte [Recomendações como oferta](#recommendations-as-an-offer). |
| [**[!UICONTROL Permissões de usuário empresarial]**](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#enterprise-permissions) | Permite criar projetos diferentes e atribuir permissões diferentes a um único usuário para cada projeto. Consulte [Permissões de Usuário Empresarial](#enterprise-user-permissions). |

### Exemplos do Recommendations {#recommendations-examples}

Uma recomendação determina como um produto é sugerido para um cliente, dependendo das atividades desse cliente no site. A tabela a seguir mostra exemplos:

| Meta | Recomendação |
|--- |--- |
| Incentive pessoas que compram uma mochila a considerar a compra de tênis de trilha e varas de trekking. | Crie uma recomendação para mostrar itens que são frequentemente comprados juntos, usando o critério &quot;Pessoas que compraram isso também compraram aquilo&quot;. |
| Aumente o tempo que os visitantes gastam no site de mídia recomendando conteúdo de vídeo semelhante ao que estão assistindo no momento. | Crie uma recomendação que sugira outros vídeos, usando o critério &quot;Pessoas que viram isso viral aquilo&quot;. |
| Sugira que clientes que visualizaram informações sobre planos de economia no banco também leiam sobre contas IRA. | Crie uma recomendação que mostre outros produtos que as pessoas compraram depois de visualizar um produto, sem mostrar o primeiro produto nas recomendações, usando o critério &quot;as pessoas que visualizaram isto também compraram&quot;. |

### Recomendações como oferta {#recommendations-as-an-offer}

O [**[!UICONTROL Recommendations como uma oferta]**](/help/main/c-recommendations/recommendations-as-an-offer.md) permite que você inclua recomendações nas atividades de **[!UICONTROL Teste A/B]**, **[!UICONTROL Alocação automática]**, **[!UICONTROL Direcionamento automático]** e **[!UICONTROL Direcionamento de experiência]** (XT). Ele oferece os seguintes recursos:

* Teste e direcione conteúdo de recomendações e não recomendações em uma mesma atividade.
* Experimente a colocação de recomendações na página, incluindo a ordem de várias recomendações.
* Impulsione automaticamente o tráfego para a experiência do recommendations com melhor desempenho usando **[!UICONTROL Alocação automática]**.
* Atribua de maneira dinâmica os visitantes a experiências de recomendação personalizadas com base em perfis individuais usando o **[!UICONTROL Direcionamento automático]**.

### Permissões de usuário empresarial {#enterprise-user-permissions}

As [**[!UICONTROL Permissões de usuário empresarial]**](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#enterprise-permissions) permitem que você crie projetos diferentes (chamados de &quot;Perfis de produto&quot; no [!DNL Adobe Admin Console for Enterprise]). Você pode atribuir permissões diferentes a um único usuário para definir os direitos de acesso desse usuário para cada projeto.

Esses projetos podem ser comparados à maneira como os conjuntos de relatórios funcionam no [!DNL Adobe Analytics]. Cada projeto pode ter usuários específicos com funções específicas que se aplicam a um conjunto de propriedades. Como resultado, é possível restringir o acesso de exibição, edição, aprovação e publicação dos usuários. Você pode restringir usuários com base na região, no ambiente (dev/estágio/prod), no canal ou em outros critérios personalizados.

## Recursos do Beta {#beta}

[!BADGE Beta]{type=Informative}

A equipe do [!DNL Adobe Target] geralmente habilita novos recursos para clientes selecionados para fins de teste e feedback. Após a conclusão do período de teste, esses recursos serão habilitados para todos os clientes em versões futuras do [!DNL Target Standard/Premium] e anunciados nas notas de versão.

Os artigos nos guias do [!DNL Target] que descrevem os recursos do Beta incluem o selo do Beta na parte superior de cada página ou em linha próximo ao texto afetado. O símbolo do Beta é clicável e inclui um link para esta seção.

## Recommendations Classic {#section_9554068100054D2DBDB298CBE5A0E413}

>[!IMPORTANT]
>
>O [!DNL Recommendations Classic] é um produto herdado e não é mais licenciado para novos clientes. Para obter a melhor experiência [!DNL Recommendations], atualize para as atividades [!DNL Recommendations] disponíveis em [!DNL Adobe Target Premium], descritas na seção [Target Premium](#premium).

O [!DNL Recommendations Classic] exibe automaticamente os produtos ou conteúdos que talvez interessem aos seus clientes, com base na atividade anterior do usuário no seu site. O Recommendations ajuda a direcionar clientes para itens que, de outra forma, eles talvez eles não conhecessem, o que melhora as vendas geradas em seu site.

Para obter mais informações, consulte a [documentação do Recommendations Classic](/help/main/assets/adobe-recommendations-classic.pdf).

## Experience League: O kit de boas-vindas [!DNL Target] do Adobe {#kit}

Crie seu programa de otimização e personalização em [!DNL Adobe Target] com o Kit de Boas-vindas. O kit de boas-vindas inclui informações importantes, ferramentas e recursos para ajudá-lo a se preparar e iniciar sua primeira atividade do [!DNL Target], bem como ideias para ganhos rápidos em curto prazo e estratégias de otimização em longo prazo.

[O kit de boas-vindas Adobe Target](/help/main/c-intro/target-welcome-kit.md)

## Vídeo de treinamento: tipos de atividades (9:03) ![Selo de visão geral](/help/main/assets/overview.png)

O vídeo a seguir explica os tipos de atividade disponíveis no [!DNL Target Standard/Premium] e como o fluxo de Trabalho guiado em três etapas do [!DNL Target] pode ajudar você a alcançar as metas do seu site. Depois de assistir ao vídeo, você pode:

* Descreva os tipos de atividades incluídas em [!DNL Adobe Target].
* Selecione o tipo de atividade apropriado para atingir suas metas.
* Descreva o fluxo de trabalho guiado de três etapas que se aplica a todos os tipos de atividade.

>[!VIDEO](https://video.tv.adobe.com/v/31290?captions=por_br)

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-intro.md}}
