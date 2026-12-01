---
keywords: perguntas frequentes; perguntas frequentes; analytics para target; a4T; provisionamento; provisionamento; adobe Experience Cloud
description: Encontre respostas para as perguntas mais frequentes sobre o provisionamento do Analytics para [!DNL Target] (A4T), que habilita os relatórios do Analytics para [!DNL Target] atividades.
title: Provisionamento inicial - Perguntas frequentes sobre o A4T
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate
exl-id: 4b098444-3e5b-45e3-b635-1857c2c8d183
TQID: 'https://experienceleague.adobe.com/O2NhhiytLUaXarno3zH4DHi4EechHxUCMr8QifbEltw'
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
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '410'
ht-degree: 9%
---
# Provisionamento inicial - Perguntas frequentes sobre o A4T {#a4t-faq-initial-provisioning}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como configurar uma atividade de várias páginas do A4T, como verificar se o A4T está habilitado e como resolver problemas de provisionamento.

>[!ENDSHADEBOX]

Esta página responde perguntas frequentes sobre o provisionamento do [!DNL Adobe Analytics] como a fonte de relatórios do [!DNL Adobe Target] (A4T).

+++ Configurar uma atividade de várias páginas do A4T

Um caso de uso básico de várias páginas do A4T é implementado da seguinte maneira:

* Implemente as bibliotecas JavaScript para [!DNL Target] e [!DNL Analytics] na URL ou página de aterrissagem da atividade. A implementação de ambas as soluções une os dados do [!DNL Target] com os dados do [!DNL Analytics] de cada visitante. Esses dados permanecem em [!DNL Analytics] até que expirem, com a expiração padrão definida como 90 dias.

* Para as páginas restantes do site, onde somente as métricas [!DNL Analytics] devem ser rastreadas, implemente [!DNL Analytics]. Não é necessário implementar [!DNL Target] nessas páginas. As métricas [!DNL Analytics] capturadas nessas páginas se unem automaticamente à atividade [!DNL Target] para a qual o visitante foi qualificado inicialmente, com base nas informações [!DNL Target] anexadas a esse visitante a partir da página de aterrissagem.

+++

+++ Verifique se o A4T está habilitado em uma conta de Destino {#section_4437D284448F4313BF953D4B6EDBACA6}

Para poder selecionar um conjunto de relatórios quando uma atividade [!DNL Analytics] é definida, é necessário ter uma conta de usuário [!DNL Analytics] e uma conta de usuário [!DNL Target]. As contas de usuário devem ser configuradas conforme descrito em [Permissões para A4T](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md#a4t-permissions).

Depois que o usuário for membro de um ou mais grupos do [!DNL Experience Cloud] com acesso ao [!DNL Analytics] e ao [!DNL Target], e tiver acesso a todos os conjuntos de relatórios, a opção para criar um teste A/B que use [!DNL Analytics] deverá aparecer em **[!UICONTROL Criar atividade]**.

Se ocorrerem problemas de provisionamento, verifique se o A4T está provisionado corretamente.

+++

+++ Os conjuntos de relatórios não são carregados, as opções do Analytics ou os relatórios do A4T estão ausentes ou os relatórios do Target estão vazios

Os seguintes problemas têm a mesma causa raiz:

* Os conjuntos de relatórios não são carregados.
* As opções [!DNL Analytics] não aparecem em [!DNL Target].
* Os relatórios do A4T não aparecem em [!DNL Analytics].
* Os relatórios em [!DNL Target] estão vazios.

Verifique o seguinte quando qualquer um desses problemas ocorrer:

* Verifique se as contas [!DNL Analytics] e [!DNL Target] estão vinculadas no [!DNL Experience Cloud].
* Alguns clientes usam vários logons de empresa [!DNL Analytics] na mesma empresa [!DNL Experience Cloud]. Com vários logons, verifique se a última empresa [!DNL Analytics] conectada é a que está vinculada à conta [!DNL Target] para a integração.
* Após várias horas logadas no [!DNL Experience Cloud], a sessão [!DNL Analytics] às vezes pode expirar. Saia e faça login novamente para tentar de novo.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-initial-provisioning.md}}
