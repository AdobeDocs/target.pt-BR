---
keywords: solução de problemas;discrepâncias de métricas;FAQ;relatórios;novo visitante;novos visitantes;visitante recorrente;visitantes recorrentes;visita de retorno;nova visita
description: Explore uma lista de perguntas frequentes e respostas sobre os relatórios do Adobe [!DNL Target].
title: Onde posso encontrar respostas para perguntas sobre os relatórios do [!DNL Target]?
feature: Reports
role: User
level: Intermediate
exl-id: 1a345a67-5050-4bd3-858d-99731d2c1dd3
TQID: 'https://experienceleague.adobe.com/Gy7-jh5QTTwq8xAkwkQKSkZ0rCnEef92NfnjeAQxnDM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1382'
ht-degree: 9%
---
# Perguntas frequentes de geração de relatórios {#reporting-faq}

>[!BEGINSHADEBOX]

**Nesta página:** encontre respostas para perguntas frequentes sobre como o [!DNL Adobe Target] conta visitantes e visitas, e sobre os dados exibidos pelos relatórios.

>[!ENDSHADEBOX]

Esta página responde perguntas frequentes sobre relatórios no [!DNL Adobe Target]. A primeira seção explica como as métricas de Novos visitantes e Visitantes recorrentes são contadas e as perguntas que se seguem abrangem dados de relatório ausentes, baixos ou irregulares.

## Como novos visitantes e visitantes recorrentes são contados {#methodology}

A primeira visita de um novo visitante dura desde que o visitante esteja ativo no site. Se o visitante estiver inativo por 30 minutos ou mais, a sessão será redefinida. Após a redefinição, o visitante se torna um Visitante recorrente na próxima visita ou quando o visitante se torna ativo novamente após 30 minutos de inatividade.

Se um visitante se mover pelo site a cada 29 minutos por um dia inteiro, ele será contado como um Novo visitante durante todo o dia. A sessão nunca é redefinida, pois o visitante nunca ultrapassa o limite de 30 minutos.

As seções a seguir explicam com mais detalhes como Novos visitantes e Visitantes recorrentes são contados, com exemplos que explicam por que a soma desses dois segmentos nem sempre soma o número total de visitantes.

### Novos visitantes

Um visitante é incluído no segmento Novos visitantes se uma das seguintes condições for atendida:

* É a primeira vez que o visitante visita o site.
* É a primeira vez que o visitante visita o site desde a limpeza dos cookies.
* É a primeira vez que o visitante acessa o site desde que a [duração do perfil do visitante](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md) expirou.

### Visitantes que retornam

Um visitante é incluído no segmento Visitantes recorrentes se ele tiver visitado o site antes, sair dele por pelo menos 30 minutos, e retornar com os mesmos cookies. Desde que um visitante retorne dentro da duração do perfil, ele será um Visitante recorrente.

Por exemplo, suponha que a duração do seu perfil esteja definida como 14 dias (o padrão). Um visitante é incluído no segmento Visitantes recorrentes se as seguintes condições forem atendidas:

* O visitante visita o site pela primeira vez e é registrado como um Novo visitante.
* O visitante sai do site, mas retorna seis dias depois.

O tempo de vida do perfil é definido como 14 dias, portanto, esse visitante é incluído no segmento Visitantes recorrentes. Se o visitante tiver excluído os cookies dentro desse período de seis dias, ele será incluído no segmento Novos visitantes.

### Exemplos de discrepâncias entre contagens de métricas

**Exemplo 1**: se esses dois segmentos forem aplicados a uma atividade, o segmento Novos visitantes e o segmento Visitantes recorrentes nem sempre somarão o número total de visitantes. Considere o exemplo a seguir, com base nas condições descritas acima para Novos visitantes e Visitantes recorrentes:

* Um visitante visita o site pela primeira vez e é contado como um Novo visitante.
* O visitante retorna ao site depois que as condições são atendidas para Visitantes recorrentes e é contado como um Visitante recorrente.

Esse visitante é contado como um único visitante na contagem geral de visitantes da atividade, mesmo que o visitante seja contado nos segmentos Novos visitantes e Visitantes recorrentes.

**Exemplo 2**: as discrepâncias entre as contagens de Novos visitantes e Visitantes recorrentes também dependem de como você configura as [métricas de sucesso](/help/main/c-activities/r-success-metrics/success-metrics.md) da atividade. Por exemplo:

Vários novos visitantes visitam seu site e se qualificam para uma atividade. Esses novos visitantes são contados no segmento Novos visitantes e todos eles também registram uma visita nessa atividade.

Alguns visitantes atingem a métrica de conversão, que foi configurada como **[!UICONTROL Aumentar contagem e manter o usuário na atividade]**. Se alguns desses visitantes atingirem a métrica de conversão várias vezes, a métrica de conversão não aumentará. Com essa configuração, no entanto, alguns visitantes podem alcançar a métrica de conversão e navegar de volta para a página inicial, o que os qualifica para a atividade novamente e registra uma nova visita.

## Mais perguntas

+++ Os relatórios de Direcionamento de experiência (XT) contêm métricas para controlar experiências

As atividades de XT devem sempre ter uma experiência de controle. Se você usar uma atividade de XT de maneira semelhante a uma atividade de **[!UICONTROL Teste A/B]**, que é um cenário bastante comum, os dados da experiência de controle são úteis. Você pode ignorar os dados da experiência de controle se eles não forem úteis nos relatórios.

+++

+++ O número de visitas é menor no Target do que em outras soluções da Adobe Experience Cloud

Os números de métrica informados por [!DNL Target], por exemplo, visitas, são sempre menores que os números informados em outras soluções do [!DNL Experience Cloud], pelos seguintes motivos:

* O [!DNL Target] conta visitas somente para visitantes que se qualificaram para a atividade. Outra soluções contam as visitas de visitantes que exibem a página, independentemente de qual atividade os levou à página.
* Atividades diferentes podem competir pelo mesmo local (mutuamente exclusivo). Como resultado, os visitantes visualizam diferentes conteúdos em uma página da Web, afetando os números de métrica informados pelo [!DNL Target].

+++

+++ Não há dados disponíveis para o relatório de uma atividade

Se o conteúdo de uma atividade foi entregue com sucesso aos visitantes, mas o relatório não contiver dados, você poderá ver a seguinte mensagem de erro: &quot;Não há dados disponíveis para as configurações de relatório selecionadas&quot;.

Os dados podem estar ausentes no relatório de uma atividade pelos seguintes motivos:

| Causa | O que verificar |
|--- |--- |
| O ambiente correto não está selecionado nas configurações do relatório | Verifique se o ambiente correto ([grupo de hosts](/help/main/administrating-target/hosts.md)) está selecionado nas configurações do relatório. Os dados do relatório podem não estar disponíveis se um ambiente de desenvolvimento for selecionado. Para obter mais informações sobre os ambientes, consulte [Hosts](/help/main/administrating-target/hosts.md#hosts). |
| Nenhum tráfego é alocado para a experiência de controle | Certifique-se de usar uma experiência com tráfego como experiência de controle. Para obter mais informações sobre como atualizar uma atividade de **[!UICONTROL Automated Personalization]** (AP) e alterar a experiência de controle para uma experiência que receba tráfego, consulte [Selecionar a experiência de controle](/help/main/c-activities/t-automated-personalization/experience-as-control.md). |

Para corrigir qualquer uma das causas nas configurações do relatório:

1. Clique em **[!UICONTROL Atividades]**, clique na atividade desejada da lista, em seguida, clique na guia **[!UICONTROL Relatórios]**.
1. Clique no ícone de engrenagem para definir as configurações do relatório.

   ![Caixa de diálogo Configurações A/B](/help/main/c-reports/c-report-settings/assets/ab_settings_dialog.png)

1. Atualize a configuração que se aplica:

   * Na lista suspensa **[!UICONTROL Controle]**, selecione uma experiência que receba tráfego.
   * Na lista suspensa **[!UICONTROL Ambiente]**, selecione **[!UICONTROL Produção]**.

1. Clique em **[!UICONTROL Salvar]**.

+++

+++ A divisão de tráfego entre experiências é desigual em uma atividade A/B ou MVT

Por exemplo, a divisão de tráfego é definida como 50/50 ou 25/25/25/25, mas a distribuição entre as experiências no relatório é muito diferente. Há vários motivos explicáveis para contagens desiguais de visitantes no relatório [!DNL Target]:

* Quando uma atividade [!DNL Target] é iniciada pela primeira vez, a distribuição de tráfego pode ser desigual devido à arquitetura de nó de borda que o [!DNL Target] usa para otimizar a entrega de experiência. A prática recomendada é dar à atividade algum tempo para coletar mais dados e a distribuição se normaliza. Para obter mais informações sobre a arquitetura [!DNL Adobe Target] e os nós de borda, consulte [Como o Adobe Target funciona](/help/main/c-intro/how-target-works.md).
* [!DNL Target] é um sistema com base em visitantes e a distribuição de tráfego para um teste A/B ou MVT é atribuída no nível do visitante. Se você estiver em [!DNL Target] ou [!DNL Analytics] e usar a métrica **[!UICONTROL Visitas]**, a distribuição de tráfego poderá parecer desigual, pois alguns visitantes podem ter várias visitas. Visitantes é a métrica de normalização padrão ao avaliar o desempenho de uma atividade.
* A prática recomendada para testes A/B e MVT é manter as divisões de tráfego uniformes. Alterar a distribuição de tráfego entre as experiências durante um teste (por exemplo, de 90/10 para 50/50) pode levar a visitantes desiguais entre experiências. A experiência com tráfego mais baixo pode nunca &quot;alcançar o topo&quot;.

Se você seguir essas práticas recomendadas e a divisão de tráfego não normalizar ao longo do tempo, verifique o seguinte:

* Você está usando a biblioteca at.js mais recente? Para obter mais informações sobre a versão atual e as notas de versão associadas, consulte [detalhes de versão da at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=pt-BR){target=_blank}.
* É um teste de redirecionamento? O tempo incorreto das tags que são acionadas na página pode levar a divisões de tráfego desiguais, especialmente quando [!DNL Analytics] é a fonte de dados de uma atividade [!DNL Target]. Para obter detalhes sobre como solucionar a distribuição de tráfego desigual em uma atividade de redirecionamento com o Analytics for Target (A4T), consulte [Perguntas frequentes sobre ofertas de redirecionamento - A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md).

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-reporting-frequently-asked-questions.md}}
