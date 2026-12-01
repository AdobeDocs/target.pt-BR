---
keywords: variâncias de dados; análises; diferenças; variance; a4T; analytics para target; análises como fonte de relatórios; discrepâncias; discrepância
description: Saiba mais sobre as variações de dados esperadas entre o Adobe [!DNL Target] e o Analytics ao não usar o Analytics for [!DNL Target] (A4T), o que elimina a variância de dados completamente.
title: Variações de dados esperadas entre o Target e o Analytics
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 9e63f309-8ec1-4ed5-a1f9-6c3098a7b8f6
TQID: 'https://experienceleague.adobe.com/ElzOVANCbFvKaQX5D9-gyhWTjAA1rRU1BZZj-tkpdQg'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '722'
ht-degree: 15%
---
# Variações de dados esperadas entre [!DNL Target] e [!DNL Analytics] {#expected-data-variances}

>[!BEGINSHADEBOX]

**Nesta página:** saiba mais sobre as variações de dados esperadas entre [!DNL Adobe Target] e [!DNL Adobe Analytics] quando [!DNL Analytics] é usado e não é usado como fonte de relatórios (A4T).

>[!ENDSHADEBOX]

Variações de dados entre [!DNL Target] e [!DNL Analytics] são esperadas quando o Analytics *não* é usado como a fonte de relatórios. A4T reduz significativamente a variação de dados.

## Variação de dados esperada ao usar o A4T {#expected-using-a4t}

Com o A4T, os relatórios de atividades do [!DNL Analytics] e do [!DNL Target] usam dados do [!DNL Analytics] exclusivamente, portanto, há pouca variação entre as soluções nos relatórios de atividades do [!DNL Target]. No entanto, em algumas circunstâncias, os clientes comparam dados do [!DNL Target] com dados do [!DNL Analytics] fora do escopo da integração do A4T e, portanto, enfrentam os problemas de variação descritos nesta seção.

O A4T permite uma ocorrência de [!DNL Target] (parte superior da página), mas nenhuma ocorrência de [!DNL Analytics] (parte inferior da página). Por exemplo, um visitante carrega a página, mas fecha o navegador antes que a chamada [!DNL Analytics] seja acionada. Nesses casos, o A4T exclui a ocorrência [!DNL Target] dos dados. Permitir que [!DNL Target] ocorrências (novamente, na parte superior da página) contem como [!DNL Analytics] ocorrências, na ausência de uma chamada [!DNL Analytics] real, cria inconsistências com o conjunto de dados em [!DNL Analytics] (aumento de visitantes e assim por diante).

Se um teste de redirecionamento estiver configurado em [!DNL Target] para dividir o tráfego 50/50 (ou 25/25/25/25, e assim por diante), o comportamento do usuário pode não ser dividido uniformemente. Uma divisão desigual significa que um grupo de usuários falhou ao executar uma chamada [!DNL Analytics] na página de aterrissagem com mais frequência do que os outros grupos. Essa falha na execução da chamada [!DNL Analytics] para um grupo fez com que a ocorrência [!DNL Target] desse usuário fosse excluída, criando a desigualdade.

A Adobe espera abordar esse problema no futuro, à medida que as equipes do Adobe trabalharem com o A4T no Adobe Experience Platform. As equipes do Adobe estão determinando como lidar com esses diferentes eventos em momentos diferentes na página.

## Variação de dados esperada quando não está usando A4T {#expected-not-using-a4t}

Quando [!DNL Analytics] não é usado como fonte de relatórios, a variação esperada depende de como os dois sistemas contam.

| Variância | Significado |
|---|---|
| 15-20% | Normal, mesmo com conjuntos de dados semelhantes. |
| 35-50% | Possível com sistemas que contam de forma diferente. |
| Maior | Às vezes, as variações podem ser ainda maiores. |

Apesar de os dados reais poderem variar de forma significativa, as tendências normalmente são consistentes. Contanto que as diferenças e as tendências permaneçam constantes, os dados permanecerão valiosos e úteis. Se as diferenças e as tendências forem inconsistentes, isso pode significar que algo foi configurado de forma incorreta. Nesse caso, entre em contato com o representante da conta para obter assistência.

[!DNL Analytics]O usa um sistema com base em visitas e transações, enquanto o usa métricas com base em visitantes. [!DNL Target] Sempre que um visitante abrir uma página, ela será contada como uma visita em [!DNL Analytics], mas [!DNL Target] não contará a visita até que as condições definidas na atividade sejam atendidas.

Os relatórios em [!DNL Target] mostram o desempenho com base na mbox de conversão selecionada quando a atividade é definida. No entanto, esses dados da mbox de conversão não são enviados para [!DNL Analytics], que tem suas próprias variáveis de conversão, conforme definido pela implementação de marcação [!DNL Analytics]. Onde dados idênticos são esperados (por exemplo, se a página de confirmação de pedido de uma retailer contiver uma mbox de conversão e um evento de compra [!DNL Analytics]), os dados podem diferir devido à colocação dessas tags. Em geral, as tendências nos relatórios dos dois produtos são semelhantes.

As variações de dados esperadas podem ser causadas por variações técnicas e comerciais.

### Exemplos de variações técnicas {#section_C3B50ED2E2F9416FAC91437CF1A87369}

Os itens a seguir podem causar variações técnicas com base em diferenças técnicas:

* [!DNL Target] visitantes devem permitir cookies e JavaScript.
* Cookies próprios e de terceiros são processados de forma diferente. Como resultado, os dados desses tipos de cookies não correspondem.
* Localização relativa de tags nas páginas e &quot;vazamento&quot; causado pelos visitantes que saem da página antes que ela seja totalmente carregada.
* Considerações sobre fuso horário.
* Diferenças nas quais os dispositivos podem ser contados.

### Exemplos de variações comerciais {#section_2E1EB5E15BB64A1A80E4CDB1A5062AEE}

Os itens a seguir podem causar variações de dados com base em diferenças comerciais:

* Diferenças entre métricas de visitante e de visita.
* O direcionamento em atividades exclui alguns visitantes.
* Uma única mbox em várias páginas, contando os visitantes em cada uma dessas páginas.
* As prioridades de atividade podem incluir alguns visitantes e excluir outros em uma página.
* Os visitantes que se converteram uma vez podem ser contados novamente ao entrarem na atividade novamente.
* [!DNL Analytics] conta todas as conversões de todas as visitas e visitantes, mas [!DNL Target] conta somente conversões das visitas e visitantes incluídos na atividade.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-understanding-expected-data-variances.md}}
