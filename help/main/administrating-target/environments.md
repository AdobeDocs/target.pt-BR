---
keywords: ambiente;solução de problemas;práticas recomendadas;ubox;redireciona;redirecionar;lista de permissões;lista negra;incluir na lista de permissões;environment;troubleshooting;best practices;ubox;redirects;redirect;whitelist;blacklist;file;inclui na lista de bloqueios
description: Saiba como usar ambientes no Adobe [!DNL Target] para organizar os sites e ambientes de pré-produção para facilitar o gerenciamento e os relatórios separados.
title: Ambientes
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 820a116a-15f9-4ba0-94f3-8e35aa0f90da
TQID: 'https://experienceleague.adobe.com/ve3zhtylLWwRv890FaptsA9shmINkioM6-Yrq-nmmm0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '712'
ht-degree: 9%
---
# Ambientes {#environments}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como adicionar, renomear e excluir ambientes, definir o ambiente padrão para relatórios e filtrar coleções e exclusões do Recommendations por ambiente.

>[!ENDSHADEBOX]

Organize os sites e ambientes de pré-produção para facilitar o gerenciamento e gerar relatórios separados.

Os hosts são agrupados em ambientes para facilitar o gerenciamento. Por exemplo, dezenas de hosts podem ser agrupados em dois ou três ambientes. Os ambientes predefinidos são **[!UICONTROL Produção]**, **[!UICONTROL Preparo]** e **[!UICONTROL Desenvolvimento]**. Novos ambientes podem ser adicionados e os ambientes existentes podem ser renomeados.

Um ambiente, o ambiente padrão, é pré-nomeado como **[!UICONTROL Produção]**. Esse ambiente padrão não pode ser excluído, mesmo se for renomeado. [!DNL Target] presume que este é o local onde as atividades finais, aprovadas e testes são atendidos.

Quando uma solicitação [!DNL Target] é recebida de um novo site ou domínio, o domínio sempre aparece no ambiente **[!UICONTROL Produção]**. As configurações do ambiente de **[!UICONTROL Produção]** não podem ser alteradas, portanto, sites novos ou desconhecidos têm garantia de ver somente o conteúdo que está ativo e pronto. O gerenciamento de host também garante a qualidade de novas atividades e conteúdo nos ambientes de teste, preparo e desenvolvimento antes que as atividades sejam ativadas.

{{permissions-update}}

Para gerenciar ambientes, clique em **[!UICONTROL Administração]** > **[!UICONTROL Ambientes]**.

## Gerenciar ambientes {#manage-environments}

>[!NOTE]
>
>O ambiente de **[!UICONTROL Produção]** não pode ser excluído, mas pode ser renomeado.

Novos ambientes agrupam hosts além dos ambientes predefinidos **[!UICONTROL Produção]**, **[!UICONTROL Preparo]** e **[!UICONTROL Desenvolvimento]**, para facilitar o gerenciamento e gerar relatórios separados. Os ambientes também podem ser renomeados ou excluídos quando não são mais necessários.

Para adicionar um ambiente:

1. Na lista **[!UICONTROL Ambientes]**, clique em **[!UICONTROL Adicionar ambiente]**.

   ![](assets/env_create_1.png)

1. Especifique um nome descritivo para o ambiente.

1. Especifique o modo ativo desejado para o ambiente: **[!UICONTROL Atividades ativas]** ou **[!UICONTROL Atividades ativas e inativas]**.

   Quando **[!UICONTROL Atividades Ativas e Inativas]** é especificado, os hosts desse ambiente também exibem atividades inativas.

   ![](assets/env_create_2.png)

1. Clique em **[!UICONTROL Salvar]**.

1. Para gerenciar o **[!UICONTROL Ambiente]** criado, clique no ícone **[!UICONTROL Editar]**.

   ![](assets/env_create_3.png)

1. Para excluir um ambiente quando ele não for mais necessário, clique no ícone **[!UICONTROL Excluir]**.

1. Clique em **[!UICONTROL Excluir]** para confirmar a exclusão.

## Definir o ambiente padrão para relatórios {#default-environment}

Um ambiente pode ser selecionado como padrão para todos os relatórios de atividades. Quando **[!UICONTROL Produção]** é o padrão, todos os hosts desconhecidos são automaticamente adicionados lá, e os dados de relatório desses hosts são incluídos no modo de exibição de relatório padrão. Em vez disso, criar um ambiente &quot;limpo&quot; garante que somente os sites e domínios principais sejam incluídos.

Para definir o ambiente padrão para relatórios, na lista **[!UICONTROL Ambientes]**, clique no ícone Iniciar.

![](assets/env_create_4.png)

>[!NOTE]
>
>[!DNL Recommendations]Os usuários do devem recriar sua base de dados comportamental e a base de dados de produtos se os hosts alternarem os grupos de host.
>
>Quando um ambiente [padrão é especificado em uma  [!DNL Adobe Experience Platform] sequência de dados](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=pt-BR#target){target=_blank}, essa configuração substitui a configuração em [!DNL Target].

## [!BADGE Premium]{type=Positive url="/help/main/c-intro/intro.md#premium newtab=true" tooltip="Consulte o que está incluído no Target Premium."} Recommendations: filtre coleções e exclusões por ambiente (grupo de hosts) {#recs-environment}

{{premium-note}}

O conteúdo das coleções e exclusões do Recommendations pode ser visualizado para um ambiente selecionado (grupo de hosts). Um ambiente pode ser usado para separar os itens disponíveis no catálogo para diferentes usos, por exemplo, os ambientes de **[!UICONTROL Desenvolvimento]** e **[!UICONTROL Produção]**, diferentes marcas ou diferentes regiões.

Por padrão, os resultados de visualização na Pesquisa no catálogo, nas Coleções e nas Exclusões estão baseados no grupo de hosts padrão. Um grupo de hosts diferente pode ser selecionado para visualizar os resultados usando o filtro **[!UICONTROL Ambiente]**. Depois de alterar o ambiente selecionado, clique em **[!UICONTROL Pesquisar]** para atualizar os resultados retornados.

Por padrão, os itens recém adicionados ficam disponíveis em todos os grupos de hosts, a menos que uma ID de ambiente seja especificada ao criar ou atualizar o item.

>[!NOTE]
>
>As recomendações entregues dependem do grupo de hosts ou da ID de ambiente especificada na solicitação.

Quando os produtos não estiverem visíveis, certifique-se de que o grupo correto de hosts esteja sendo usado. Por exemplo, quando uma recomendação é configurada para usar um ambiente de preparo e o grupo de hosts é definido como Preparo, as coleções podem precisar ser recriadas no ambiente de preparo para serem exibidas pelos produtos. Para ver quais produtos estão disponíveis em cada ambiente, use a Pesquisa de catálogo com cada ambiente.

O filtro **[!UICONTROL Ambiente]** está disponível nos seguintes locais na interface do usuário do [!DNL Target]:

* Pesquisa no catálogo (**[!UICONTROL Recommendations]** > **[!UICONTROL Pesquisa no catálogo]**)
* Caixa de diálogo Criar Coleção (**[!UICONTROL Recommendations]** > **[!UICONTROL Coleções]** > **[!UICONTROL Criar Novo]**)
* Caixa de diálogo Atualizar coleção (**[!UICONTROL Recommendations]** > **[!UICONTROL Coleções]** > **[!UICONTROL Editar]**)
* Caixa de diálogo Criar Exclusão (**[!UICONTROL Recommendations]** > **[!UICONTROL Exclusões]** > **[!UICONTROL Criar Novo]**)
* Caixa de diálogo Atualizar exclusão (**[!UICONTROL Recommendations]** > **[!UICONTROL Exclusões]** > **[!UICONTROL Editar]**)

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-environments.md}}
