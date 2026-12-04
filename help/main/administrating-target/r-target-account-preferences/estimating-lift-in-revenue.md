---
keywords: aumento de receita, receita, estimativa de aumento de receita, calcular aumento, valor estimado
description: Estime o aumento que pode ser alcançado se cada visitante visualizar a experiência vencedora, se as tendências continuarem como durante o teste.
title: Aumento estimado na receita
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: a3c5e20e-f5d5-4b6f-b169-59d5916584ab
TQID: 'https://experienceleague.adobe.com/eWWLgz5vRvlFKz5k52nASWHGRx4uzbxbPqcWD8sSzBE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '510'
ht-degree: 11%
---
# Aumento estimado na receita {#estimating-lift}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como o [!DNL Target] estima o aumento de receita se todos os visitantes visualizarem a experiência vencedora e quando a estimativa não for exibida.

>[!ENDSHADEBOX]

>[!NOTE]
>
>O aumento estimado não está disponível para atividades de **[!UICONTROL Direcionamento de experiência]** (XT) no momento.

O [!DNL Adobe Target] pode fazer uma estimativa do aumento de receita que será obtido se todos os visitantes visualizarem a experiência vencedora e as tendências continuarem da mesma forma que durante o teste. A estimativa é baseada no aumento alcançado pela experiência vencedora e no número total de visitantes ao longo da vida da atividade.

>[!IMPORTANT]
>
>O aumento estimado é apenas uma estimativa. Sua exatidão depende de uma série de fatores, incluindo números projetados se as tendências atuais continuarem. Os valores são baseados no desempenho passado e não devem ser usados para orientação financeira. Os resultados futuros podem variar.

Por padrão, o recurso de estimativa de aumento fica desativado. Somente [!DNL Experience Cloud] usuários administradores podem habilitá-lo ou desabilitá-lo nas preferências da conta. Para obter mais informações, consulte [Configurar relatórios](/help/main/administrating-target/reporting.md). Quando o recurso está desativado, os campos correspondentes não aparecem na interface. Desativá-la não resulta em perda de dados, incluindo os dados usados para as estimativas, pois esses dados são coletados independentemente de o recurso estar ou não ativado.

## Como a estimativa é calculada

O aumento estimado na receita é baseado na Receita por visita (RPV) da métrica **[!UICONTROL Meta principal]**, usando a seguinte fórmula:

`(<winning experience RPV> - <control experience RPV>) * <total number of visitors in the activity>`

O resultado é condensado e arredondado para um máximo de uma casa decimal quando o formulário condensado tem apenas um dígito antes do decimal. Por exemplo: $ 1.6 milhão, $ 60 mil, $ 900, $ 8.5 mil, $ 205 mil.

Considere os exemplos a seguir:

* A experiência vencedora mostra um aumento de US$ 0,59 e a experiência de controle mostra um aumento de US$ 0,15, uma diferença de US$ 0,44 por visitante. Com 75.000 visitantes, o aumento na receita será de US$ 33.000 se todos os visitantes visualizarem a experiência vencedora e as tendências atuais continuarem.
* A experiência vencedora mostra um aumento de US$ 0,17 em relação à experiência de controle, e o teste teve 192.000 visitantes. O aumento de receita esperado é de US$ 32.640 se as tendências atuais continuarem.

A receita estimada se 100% dos visitantes visualizarem a experiência vencedora aparecerá na parte superior dos relatórios do [!DNL Target].

## Valor estimado de uma meta

Ao configurar as metas de uma atividade, o campo **[!UICONTROL Valor Estimado]** fornece um valor monetário para a meta. Este valor habilita [!DNL Target] para calcular o aumento estimado na receita. O campo é opcional, mas a receita incremental de qualquer métrica não receita não pode ser calculada sem ele. O tipo de dados é moeda e o campo é exibido progressivamente depois que o usuário indica a ação tomada para atender à meta.

O aumento estimado no campo de receita mostra &quot;—&quot; nas seguintes circunstâncias:

* Não houve visitantes suficientes para calcular uma estimativa razoável.
* Nenhum valor estimado foi fornecido para a métrica na página de configuração de métricas.
* A experiência com melhor desempenho é o controle.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-r-target-account-preferences-estimating-lift-in-revenue.md}}
