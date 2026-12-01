---
keywords: perguntas frequentes; perguntas frequentes; analytics para target; a4T; métrica; definições de métricas
description: Encontre respostas para perguntas sobre definições de métrica e uso do Analytics para [!DNL Target] (A4T). O A4T habilita os relatórios do Analytics para [!DNL Target] atividades.
title: Definições de métricas - Perguntas frequentes sobre o A4T
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 97442622-ba6d-46f8-bfac-72638875d889
TQID: 'https://experienceleague.adobe.com/CLUm25T-5PCOzdXVL94kCgvqM-OL3dZzWXkG1qmN8IE'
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
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '361'
ht-degree: 10%
---
# Definições de métricas - Perguntas frequentes sobre o A4T {#a4t-faq-metric-definition}

>[!BEGINSHADEBOX]

**Nesta página:** saiba mais sobre as respostas às perguntas frequentes sobre definições de métrica quando [!DNL Analytics] é usado como fonte de relatórios para [!DNL Target] (A4T).

>[!ENDSHADEBOX]

Esta página responde perguntas frequentes sobre definições de métrica quando [!DNL Adobe Analytics] é usado como fonte de relatórios para [!DNL Adobe Target] (A4T).

+++ Expiração da associação da atividade

A expiração padrão da atividade é de 90 dias após a última interação de um visitante com a atividade. As ações de um visitante são contadas na atividade até então, mesmo que o visitante não veja a atividade novamente. Essa configuração pode ser ajustada pelo Atendimento ao cliente, se necessário. Essa configuração é global para todas as atividades, no entanto, não deve ser ajustada para um caso.

+++

+++ Configurações avançadas não acessíveis para métricas de meta

As opções de **[!UICONTROL Configurações Avançadas]** não estão disponíveis para atividades que usam [!DNL Analytics] como fonte de relatórios (A4T).

Para atividades que usam o A4T, a métrica de meta sempre usa as configurações **[!UICONTROL Aumentar Contagem e Manter Usuário na Atividade]** e **[!UICONTROL Em Todas as Impressões]**. Estas configurações são *não* configuráveis.

Para atividades que não são do A4T, as [opções de Configurações Avançadas](/help/main/c-activities/r-success-metrics/success-metrics.md#section_7CE95A2FA8F5438E936C365A6D43BC5B) gerenciam a forma como o sucesso é medido. As opções incluem adicionar dependências, escolher se deseja manter o usuário na atividade ou removê-lo e se deseja contar a métrica uma vez por participante ou em cada impressão. As opções **[!UICONTROL Configurações Avançadas]** são acessadas em uma atividade que não seja do A4T clicando nas reticências verticais > **[!UICONTROL Configurações Avançadas]**, conforme mostrado abaixo:

![Configurações avançadas](/help/main/c-activities/r-success-metrics/assets/advanced-settings.png)

+++

+++ Métricas calculadas e a mbox do SiteCatalyst:Event

As métricas calculadas criam métricas personalizadas que são derivadas de segmentos ou cálculos matemáticos. Anteriormente, a mbox `SiteCatalyst:Event` era usada, onde `evar27=shoes` e o evento era `purchase`. Agora, um segmento é criado onde `evar27=shoes` e, em seguida, uma métrica calculada é criada onde o evento é `purchase`, com o segmento aplicado. Essas métricas podem ser criadas a qualquer momento, mesmo depois que a atividade estiver em andamento. Eles podem ser usados em qualquer relatório no [!DNL Analytics].

+++

+++ Atribuição de conversões a várias campanhas

Sim, o A4T atribui conversões a várias campanhas quando a configuração &quot;Alocação completa&quot; é usada.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-metric-definition.md}}
