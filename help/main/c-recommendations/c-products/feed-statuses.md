---
keywords: feed de recomendações;status do feed;erro de upload;testar conexão;solução de problemas
description: Saiba como ler o status de um feed, entender erros de carregamento e corrigir falhas comuns de feed em [!DNL Adobe Target] [!DNL Recommendations].
title: Status do Feed e Erros de Upload em [!DNL Target Recommendations]
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=pt-BR#premium newtab=true" tooltip="Consulte o que está incluído no Target Premium."
feature: Recommendations
role: User, Developer
level: Intermediate, Experienced
hide: true
hidefromtoc: true
exl-id: 2068cbdb-da07-4013-94fe-e28d8c1b4d68
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: ca9a0f01ffff5c8a32c2a9d8d36c18042587c3fa
workflow-type: tm+mt
source-wordcount: '1039'
ht-degree: 4%
---
# Status do feed e erros de upload {#feed-statuses}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como ler o status de um feed, entender erros de carregamento e corrigir falhas comuns de feed.

>[!ENDSHADEBOX]

Use os status e os indicadores do feed na lista **[!UICONTROL Feeds]** para acompanhar o progresso de um feed. Para obter informações sobre como criar um feed, consulte [Feeds](/help/main/c-recommendations/c-products/feeds.md).

## Status do feed {#status}

A seguir, estão os possíveis status de um feed:

| Status | Descrição |
|--- |--- |
| **[!UICONTROL Sincronizando]** | Os detalhes de configuração do feed estão sendo salvos em [!DNL Target]. |
| **[!UICONTROL Falha na sincronização]** | Os detalhes de configuração do feed não puderam ser salvos em [!DNL Target]. Tente novamente. |
| **[!UICONTROL Nenhum feed executado]** | Você criou um feed, mas ele não foi agendado (a frequência está definida como Nunca). |
| Agendado na *data e hora* | O feed não foi executado, mas está agendado para execução na data e hora especificada. |
| **[!UICONTROL Aguardando o download]** | [!DNL Target] está se preparando para baixar o arquivo de feed. |
| **[!UICONTROL Baixando Arquivo de Feed]** | [!DNL Target] está baixando o arquivo de feed. |
| **[!UICONTROL Importando itens]** | [!DNL Target] está importando itens do arquivo de feed. |
| Feed importado com êxito no *momento* | [!DNL Target] importou o arquivo de feed para o sistema de entrega de conteúdo. Os atributos do item foram alterados no sistema de entrega de conteúdo e serão refletidos em breve nas recomendações entregues. Se você não vir as alterações esperadas, tente novamente e atualize a página que contém as recomendações.<br>Observações:<ul><li>Se as alterações nos atributos de um item resultarem na exclusão de um item das recomendações, a exclusão será refletida imediatamente. Se um item for recém-adicionado ou se as alterações nos atributos resultarem na exclusão de um item *não mais* das recomendações, isso não será refletido até a atualização do próximo algoritmo, que ocorre em 24 horas.</li><li>Quando este status é exibido, as atualizações podem ainda não ser refletidas na interface do usuário da **[!UICONTROL Pesquisa no catálogo]**. Um status separado está listado em **[!UICONTROL Pesquisa no Catálogo]**, indicando a última vez que o catálogo pesquisável foi atualizado.</li></ul> |
| **[!UICONTROL Parcialmente importado]** | Nem todas as linhas do arquivo de feed foram carregadas. Consulte [Descobrir por que um feed falhou](#upload-errors). |
| **[!UICONTROL Falha ao indexar]** | Ocorreu uma falha na operação de índice. Tente novamente. |
| **[!UICONTROL Servidor Não Encontrado]** | Os locais FTP, SFTP ou URL são inválidos ou inacessíveis. |

## Descobrir por que um feed falhou {#upload-errors}

Quando um feed não é carregado ou importa apenas alguns de seus itens, a coluna **[!UICONTROL Status]** da lista **[!UICONTROL Feeds]** exibe **[!UICONTROL Falha no carregamento]**, **[!UICONTROL Falha na análise do arquivo]** ou **[!UICONTROL Parcialmente importado]**. Para descobrir o que deu errado, use uma das opções a seguir.

**Opção 1: abrir os detalhes do feed**

1. Na lista **[!UICONTROL Feeds]**, selecione o feed com o status **[!UICONTROL Falha de carregamento]**, **[!UICONTROL Falha na análise de arquivos]** ou **[!UICONTROL Parcialmente importado]**.

   A caixa de diálogo de detalhes exibe a data e a hora da última tentativa, o tipo de origem, o local do arquivo de feed e o número de itens importados em comparação ao número de itens no arquivo.

1. Para um feed parcialmente importado, clique em **[!UICONTROL Revisar itens com falha]** para exibir os itens com falha na importação e o motivo de cada falha, com a linha e a ID da entidade.

   ![Criar página de Feed](../assets/feeds_7.png)

1. Clique em **[!UICONTROL Exibir histórico de carregamento]** para exibir os carregamentos anteriores do feed.

1. Se sua organização tiver acesso ao Colaborador, você também poderá clicar em **[!UICONTROL Solicitar ajuda]** para obter ajuda e corrigir o erro.

   ![Criar página de Feed](../assets/feeds_8.png)

**Opção 2: Abrir o histórico de carregamentos**

1. Na lista **[!UICONTROL Feeds]**, clique no ícone **[!UICONTROL Mais Ações]** ( ![Ícone Mais Ações](/help/main/assets/icons/MoreSmallList.svg) ) do feed e selecione **[!UICONTROL Exibir histórico de carregamento]**.

   ![Criar página de Feed](../assets/feeds_5.png)

1. Select **[!UICONTROL Exibir erro]** na execução que não conseguiu ver o motivo.

   ![Criar página de Feed](../assets/feeds_6.png)

1. Se sua organização tiver acesso ao Colaborador, você também poderá clicar em **[!UICONTROL Solicitar ajuda]** para obter ajuda e corrigir o erro.

Depois de encontrar o motivo, clique em **[!UICONTROL Editar feed]**, altere a configuração do feed ou o arquivo de feed e clique em **[!UICONTROL Salvar]**.

Para as causas de erros comuns, consulte [Solucionar problemas de erros de carregamento de feed](#troubleshoot-upload-errors).


## Solução de problemas de upload de feed {#troubleshoot-upload-errors}

A tabela a seguir lista os erros que podem ocorrer quando um feed não é carregado ou importa apenas alguns de seus itens e como corrigi-los.

| Erro | Solução |
|---|---|
| **Arquivo não encontrado (404)** | Nenhum arquivo foi encontrado na URL do feed. Verifique se o caminho do arquivo está correto e se o arquivo ainda existe. |
| **Acesso negado (403)** | O servidor que hospeda o arquivo negou acesso. Verifique se o arquivo está acessível publicamente ou se [!DNL Target] tem permissão para baixá-lo. |
| **Falha na autenticação (401 ou credenciais)** | [!DNL Target] não pôde entrar no servidor que hospeda o arquivo. Atualize o nome de usuário e a senha do feed. |
| **Servidor não encontrado (DNS)** | Não foi possível encontrar o endereço do servidor. Verifique o nome do host no URL do feed. |
| **A conexão foi recusada ou expirou** | [!DNL Target] não pôde se conectar ao servidor que hospeda o arquivo. Verifique se o servidor está online e aceitando conexões. |
| **Erro de servidor do cliente** | O servidor que hospeda o arquivo retornou um erro. Verifique se o servidor está funcionando corretamente. |
| **Falha ao baixar FTP ou FTPS** | O [!DNL Target] não pôde baixar o arquivo do servidor FTP. Verifique o host FTP, o caminho do arquivo e as credenciais. |
| **Não foi possível recuperar o arquivo** | [!DNL Target] não pôde recuperar o arquivo. Verifique se o URL do feed está correto e acessível. |
| **Formato de arquivo sem suporte** | O arquivo não está em um formato compatível. Os feeds devem ser arquivos CSV ou [!DNL Google Product Feed]. |
| **Cabeçalho ausente ou inválido** | A linha de cabeçalho está ausente ou incompleta. Verifique se a primeira linha contém todos os nomes de coluna necessários. Consulte o [formato CSV](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA). |
| **Pasta FTP não encontrada** | Não foi possível localizar a pasta FTP nas configurações do feed. Verifique o caminho da pasta. |
| **Classificação do Analytics não encontrada** | [!DNL Target] não pôde encontrar a classificação [!DNL Analytics] que o feed usa. Verifique a classificação nas configurações do feed. |
| **Parcialmente importado** | Algumas linhas foram ignoradas porque eram inválidas, portanto, [!DNL Recommendations] pode perder alguns itens. Revise os itens com falha e corrija o arquivo de origem. Consulte o [formato CSV](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA). |
| **Falha na liberação** | Algo deu errado no lado de [!DNL Adobe] ao salvar o feed. Crie um tíquete de Atendimento ao cliente. |
| **Qualquer outro erro** | Se sua organização tiver acesso ao Colaborador, clique em **[!UICONTROL Solicitar ajuda]** para solucionar o erro. |

Após corrigir o problema, edite o feed e use **[!UICONTROL Testar Conexão]** para confirmar que [!DNL Target] pode acessar o feed e, em seguida, salve o feed.
