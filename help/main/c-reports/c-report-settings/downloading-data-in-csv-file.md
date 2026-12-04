---
keywords: relatórios, baixar relatórios, csv, métrica de sucesso, detalhes do pedido
description: Saiba como baixar dados de atividades do Adobe [!DNL Target] em formato CVS para permitir uma importação rápida para Excel, Access ou outros programas de análise de dados.
title: Como baixar dados de relatório em um arquivo CSV?
feature: Reports
role: User
level: Intermediate
exl-id: b4387184-8730-4367-8bc3-52d8fbe2583e
TQID: 'https://experienceleague.adobe.com/-1FEosKnw-h8hRoK-VTO9VZsi5vIghnMnZp-fUUXo2U'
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
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '705'
ht-degree: 16%
---
# Baixar dados em um arquivo CSV {#download-csv}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como baixar dados de relatório em formato CSV, o que cada relatório exportado contém e quais limitações se aplicam.

>[!ENDSHADEBOX]

Baixar dados de relatório no formato .csv permite importá-los rapidamente para [!DNL Excel], [!DNL Access] ou outros programas de análise de dados.

## Práticas recomendadas

* Passe o parâmetro `orderTotal` para gravar um pedido.
* Os valores transmitidos pelo parâmetro de mbox `ProductPurchasedId` estão listados no relatório **[!UICONTROL Detalhes do pedido]**.
* Inclua um `orderID` e um `orderTotal`, para que pedidos duplicados sejam ignorados automaticamente.

## Avisos {#section_49B9590904A645B18E694B4EFFFC1DEF}

Os avisos a seguir se aplicam à opção **[!UICONTROL Download]**:

| Aviso | Detalhes |
|--- |--- |
| Relatórios disponíveis para download | Você pode baixar ambos os relatórios para atividades de **[!UICONTROL Teste A/B]**, **[!UICONTROL Automated Personalization]**, **[!UICONTROL Direcionamento de experiência]** e **[!UICONTROL Multivariado]**. Você não pode baixar o relatório **[!UICONTROL Métricas de sucesso]** para atividades de **[!UICONTROL Recomendações]**. |
| Experiências sem dados | Experiências sem dados associados não são registradas no relatório baixado. |
| Públicos-alvo | Os públicos aplicados na interface do usuário de relatórios [!DNL Target] não são transferidos para o relatório baixado. |
| Várias métricas | Os relatórios gerados para download como arquivos .csv são inconsistentes se a atividade usar mais de uma métrica. O relatório que pode ser baixado é gerado somente com base nas configurações do relatório e considera o mesmo valor para qualquer outra métrica usada. A fonte da verdade é sempre o relatório exibido na interface do usuário do [!DNL Target]. |

## Baixar um relatório

Dois relatórios estão disponíveis para download. Select é a que corresponde à análise que você deseja executar.

1. Clique em **[!UICONTROL Atividades]** e depois clique na atividade desejada na lista. Para filtrar uma longa lista de atividades, consulte [Exibir um relatório](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).
1. Clique na guia **[!UICONTROL Relatórios]**.
1. Clique no ícone **[!UICONTROL Download]** ( ![Ícone de download](/help/main/assets/icons/Download.svg) ) e selecione o tipo de relatório para baixar para análise em [!DNL Excel] e outras ferramentas:

   * [**[!UICONTROL Exportar relatório para CSV]**](#section_38BD9743EB254453B5F4A0A6F2720CD3)
   * [**[!UICONTROL Exportar detalhes do pedido para CSV]**](#section_96B3F578F91F4CA3AFE38BACA2A0F11E)

   ![Menu de download](assets/download.png)

## [!UICONTROL Exportar relatório para CSV] {#section_38BD9743EB254453B5F4A0A6F2720CD3}

O relatório **[!UICONTROL Métricas de Sucesso]** fornece informações sobre suas métricas de sucesso, bem como sobre as seguintes métricas que não estão disponíveis na interface do usuário do [!DNL Target]:

* Tempo médio para conversão em horas, que mostra quanto tempo o visitante médio leva para alcançar o ponto de conversão.
* Soma das receitas, ao quadrado, para cálculos de confiança estatística offline.

Os dados são salvos até o fim da atividade.

>[!NOTE]
>
>O relatório de CSV inclui apenas dados brutos. Ela não inclui métricas calculadas, como receita por visitante, aumento ou confiança usada para testes A/B. Para calcular essas métricas, baixe o arquivo do Excel [!DNL Target] [Calculadora de confiança completa](/help/main/assets/complete_confidence_calculator.xlsx) e insira os valores da atividade ou revise [Cálculos estatísticos em testes A/Bn](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

## [!UICONTROL Exportar detalhes do pedido para CSV] {#section_96B3F578F91F4CA3AFE38BACA2A0F11E}

O relatório **[!UICONTROL Detalhes do pedido]** fornece informações sobre seus pedidos. Funciona somente se você tiver pedidos. A tabela a seguir descreve as informações que ela contém:

| Informações | Detalhes |
|--- |--- |
| Data e hora do pedido | A data e a hora em que o pedido foi feito. |
| Valor do pedido | Disponível se você inseriu uma mbox Fazer pedido. |
| Sinalizador do pedido | Indica pedidos duplicados ou extremos. Para as regras que determinam quando um pedido é sinalizado como extremo, consulte [Excluir valores extremos](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#exclude-extreme-values). |
| Identificação do produto | O comprimento total das IDs do produto, concatenadas com vírgulas, não deve exceder 255 caracteres. Caso contrário, as IDs não serão exibidas corretamente no relatório. Por exemplo, se seu pedido tiver produtos com as IDs &quot;aa, bb&quot;, o comprimento total será &quot;aa,bb&quot; = 5. |
| Experiência | No relatório **[!UICONTROL Detalhes do Pedido]** para atividades de **[!UICONTROL Teste A/B]**, **[!UICONTROL Direcionamento de Experiência]** (XT) e **[!UICONTROL Teste Multivariado]** (MVT), a coluna **[!UICONTROL Experiência]** contém a experiência `localId`. Este é o valor emitido de `$campaign.recipe.id` em tokens de oferta.As atividades de <br>**[!UICONTROL Automated Personalization &#x200B;]**(AP) não têm uma coluna&#x200B;**[!UICONTROL &#x200B; Experience &#x200B;]**. A coluna&#x200B;**[!UICONTROL &#x200B; Nome do Algoritmo &#x200B;]**&#x200B;foi substituída pela terminologia &quot;Controle&quot; versus &quot;Segmentação&quot;, conforme mostrado em outro lugar em [!DNL Target].<br>**[!UICONTROL As atividades de]** do Recommendations não foram afetadas. |

>[!NOTE]
>
>* Os dados do relatório do pedido incluem quatro semanas de dados para o ambiente padrão (grupo de hosts) e duas semanas para todos os ambientes não padrão.
>* Métricas de receita definidas como **[!UICONTROL Incrementar contagem e manter o usuário nos detalhes da ordem do log da atividade]** somente para a primeira ordem feita pelo mesmo visitante. Todos os pedidos subsequentes aumentam a contagem de conversão, mas não adicionam receita a RPV, AOV ou Vendas e não estão incluídos no relatório **[!UICONTROL Detalhes do pedido]**.


{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-downloading-data-in-csv-file.md}}
