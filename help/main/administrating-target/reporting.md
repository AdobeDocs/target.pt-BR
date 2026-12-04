---
keywords: relatório;relatórios;relatório;solução da experience cloud;fuso horário;fuso horário;moeda;excluir IPs;aumento estimado na receita;receita;aumento na receita;prioridades otimizadas;otimizado
description: Use [!DNL Target], [!DNL Adobe Analytics] ou [!DNL Adobe Customer Journey Analytics] como fonte de relatórios, especifique o fuso horário padrão e o formato da moeda, adicione endereços IP a serem excluídos dos relatórios e muito mais.
title: Configurar relatórios em [!DNL Target]
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: fd83e60e-64a6-4d0e-909f-480d13bac32b
TQID: 'https://experienceleague.adobe.com/Vdi1o6bvCbgrhWUrJfCOyxqN3JkhEe3Rd9J-3NmLVyY'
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '686'
ht-degree: 6%
---
# Configurar relatórios em [!DNL Target] {#reporting}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como definir as configurações de relatórios em toda a conta: a solução de relatórios, o fuso horário e a moeda, os endereços IP a serem excluídos, o aumento estimado na receita e as prioridades otimizadas.

>[!ENDSHADEBOX]

Definir as configurações gerais usadas nos relatórios de [!DNL Adobe Target]. Essas configurações se aplicam a toda a conta [!DNL Target].

{{permissions-update}}

Para acessar a página de configuração **[!UICONTROL Relatórios]**, clique em **[!UICONTROL Administração]** > **[!UICONTROL Relatórios].**

>[!NOTE]
>
>O fuso horário, a moeda e os endereços IP para excluir as configurações aplicam-se às atividades que usam os relatórios do [!DNL Target]. Estas configurações não se aplicam a atividades que usam o [Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) ou o [!DNL Customer Journey Analytics] como fonte de relatórios.

![Página de relatórios](/help/main/administrating-target/assets/reporting.png)

As seguintes configurações estão disponíveis nesta página, além da [solução de relatórios](#solution):

* **Fuso horário para relatórios:** especifique o fuso horário a ser usado para relatórios.
* **Moeda para relatórios:** especifique a moeda a ser usada para relatórios.
* **IPs a serem excluídos dos [!DNL Target] dados de relatório:** Especifique os endereços IP a serem excluídos dos dados de relatório, inserindo cada endereço IP em uma nova linha. Por exemplo, excluir endereços internos da empresa ajuda a garantir que os dados de relatório reflitam as interações do cliente no site.
* **Mostrar aumento estimado na receita:** O aumento estimado na receita pode ser mostrado quando um valor monetário é inserido para a meta. O [!DNL Target] pode fazer uma estimativa do aumento de receita que será obtido se todos os usuários visualizarem a experiência vencedora. O recurso de aumento estimado está desativado por padrão.

  Apenas [!DNL Experience Cloud] usuários administradores podem habilitar ou desabilitar este recurso. Quando o aumento estimado está desativado, os campos correspondentes não aparecem na interface. Desativar o recurso não resulta em perda de dados, incluindo os dados usados para as estimativas, pois as estimativas se baseiam em dados coletados, independentemente de o recurso estar ou não ativado. Para obter mais informações, consulte [Aumento estimado na receita](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md).

* **Habilitar prioridades otimizadas:** Permite entradas de prioridade numérica de 0 a 999. Dependendo das configurações, a interface do usuário e as opções de **[!UICONTROL Prioridade]** variam: as configurações herdadas de Baixo, Medium ou Alto estão disponíveis ou as prioridades otimizadas de 0 a 999 podem ser habilitadas.

  A prioridade é usada se várias atividades forem atribuídas para o mesmo local com o mesmo público-alvo. Se duas ou mais atividades forem atribuídas ao local, a atividade com a maior prioridade é exibida.

## Solução de relatórios {#solution}

Defina as opções que determinam quais dados são usados para resultados e relatórios.

Select a fonte de relatórios das atividades: [!DNL Target], [!DNL Adobe Analytics] ou [!DNL Adobe Customer Journey Analytics]. A fonte de relatórios também pode ser selecionada por atividade no fluxo de trabalho guiado de três partes ao criar a atividade.

A configuração no nível da conta determina quais atividades podem ser criadas e ativadas:

| Configuração no nível da conta | Atividades que podem ser criadas e ativadas |
|---|---|
| **[!DNL Adobe Target]** | Atividades que usam relatórios [!DNL Target] |
| **[!DNL Adobe Analytics]** | Atividades que usam relatórios de [!DNL Analytics] (A4T) |
| **[!DNL Adobe Customer Journey Analytics]** | Atividades que usam relatórios [!DNL Customer Journey Analytics] |
| **[!UICONTROL Select por atividade]** | Qualquer atividade compatível com a fonte de relatórios selecionada para ela |

Para usar uma atividade com uma fonte de relatórios diferente da configuração no nível da conta, altere a configuração para **[!UICONTROL Select por atividade]**.

Alguns tipos de atividades têm exceções:

* **[!UICONTROL Automated Personalization]** (AP): a criação e a ativação são permitidas independentemente da fonte de relatórios selecionada. Não há suporte para atividades de AP quando [!DNL Analytics] ([Adobe Analytics como fonte de relatórios do Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)) ou [!DNL Customer Journey Analytics] ([Adobe Customer Journey Analytics como fonte de relatórios](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md)) são escolhidos para uma atividade. Mesmo quando qualquer uma delas é especificada como fonte de relatórios, [!DNL Target] é usada como fonte de relatórios para atividades de AP.
* **[!UICONTROL Direcionamento automático]**: a criação e a ativação são permitidas independentemente da fonte de relatórios selecionada no nível da conta. Não há suporte para atividades de Direcionamento automático quando [!DNL Customer Journey Analytics] é escolhido como a fonte de relatórios para uma atividade. Quando [!DNL Customer Journey Analytics] é especificado como a fonte de relatórios para atividades de Direcionamento automático, [!DNL Target] ou [!DNL Analytics] pode ser usado como a fonte de relatórios.
* **[!UICONTROL Alocação automática]**: essas atividades podem usar [!DNL Customer Journey Analytics] como fonte de relatórios. Consulte [Criar uma atividade que usa [!DNL Customer Journey Analytics] como fonte de relatórios](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source).

Para obter uma matriz das atividades compatíveis, consulte [Tipos de atividades compatíveis](/help/main/c-integrating-target-with-mac/a4t/a4t.md#section_F487896214BF4803AF78C552EF1669AA) para [!DNL Analytics] (A4T) e [Tipos de atividades compatíveis](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#supported-activities) para [!DNL Customer Journey Analytics].

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-reporting.md}}
