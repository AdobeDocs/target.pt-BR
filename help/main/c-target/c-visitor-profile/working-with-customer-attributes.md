---
keywords: gerenciamento de relacionamento com o cliente;serviço de registro do cliente;crs;crm;mbox3rdpartyid;atributos do cliente;direcionamento;csv;crm;pessoas da adobe experience cloud
description: Saiba como usar os dados de clientes corporativos de um banco de dados do gerenciamento de relacionamento com o cliente (CRM) para o direcionamento de conteúdo no [!DNL Adobe Target].
title: O que são atributos do cliente e como usá-los?
feature: Audiences
role: User, Admin, Developer
level: Intermediate, Experienced
exl-id: 4a36230a-ae86-42a2-b6fe-60e7ab45e1a8
TQID: https://experienceleague.adobe.com/Ahg5FSw4ugzcnpccVs6s5r5JMe37Oet4lEbC8CS21u4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1531'
ht-degree: 14%
---
# Atributos do cliente {#customer-attributes}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como usar os dados de clientes corporativos de um banco de dados de gerenciamento de relacionamento com o cliente (CRM) para o direcionamento de conteúdo em [!DNL Adobe Target] e como resolver os problemas mais frequentes.

>[!ENDSHADEBOX]

Os dados de clientes de empresas provenientes de bancos de dados do Gerenciamento de Relacionamento com o Cliente (CRM) podem ser usados para o direcionamento de conteúdo no [!DNL Adobe Target] usando o serviço de Atributos do Cliente.

Os dados de clientes corporativos coletados por meio de várias fontes e armazenados em bancos de dados de CRM podem ser usados no [!DNL Target] para fornecer estrategicamente o conteúdo mais relevante para os clientes, concentrando-se principalmente em seu retorno. Públicos-alvo e atributos do cliente unem a coleta e a análise de dados à otimização e realização de testes, o que possibilita a execução de dados e insights.

## Como os atributos do cliente funcionam {#overview}

O serviço [Atributos do Cliente](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/attributes.html?lang=pt-BR) faz parte da [!DNL Adobe Experience Cloud] e fornece às empresas uma ferramenta para enviar os dados dos clientes para a plataforma [!DNL Experience Cloud].

Os dados incorporados à [!DNL Experience Cloud] estão disponíveis para todos os fluxos de trabalho da [!DNL Experience Cloud]. [!DNL Target] usa esses dados para direcionar clientes recorrentes com base em atributos. [!DNL Adobe Analytics] consome esses atributos, e eles podem ser usados para análise e segmentação.

![exemplo de crs](/help/main/c-target/c-visitor-profile/assets/crs.png)

## Antes de começar {#before-you-begin}

Considere as informações a seguir ao trabalhar com atributos do cliente e [!DNL Target].

### Pré-requisitos e uploads {#prerequisites-uploads}

* Alguns pré-requisitos devem ser atendidos antes de usar o serviço **[!UICONTROL Atributos do cliente]**. Para obter mais informações, consulte [Atributos do cliente](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/attributes.html?lang=pt-BR#section_BD38693AFBF34926BA28E964963B4EA0).
* Esteja ciente das limitações relacionadas aos uploads de arquivo, conforme documentado em [arquivos de dados e fontes de atributos do cliente](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=pt-BR). Como prática recomendada:

  * Carregar arquivos grandes únicos (dentro dos [limites especificados](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=pt-BR)). Arquivos grandes únicos são preferidos sobre vários arquivos menores.
  * Se o upload precisar ser dividido em vários arquivos, verifique se cada arquivo em um lote está totalmente processado antes de enviar o próximo arquivo no lote.

### Disponibilidade de dados {#data-availability}

* A [!DNL Adobe] não garante que 100% dos dados do atributo do cliente (perfil do visitante) dos bancos de dados do CRM sejam incorporados à [!DNL Experience Cloud] e, portanto, estejam disponíveis para uso de direcionamento em [!DNL Target]. No design atual, há a possibilidade de uma pequena porcentagem de dados (até 0,1% de grandes lotes de produção) não ser integrada.
* O tempo de vida dos dados de Atributos do cliente importados de [!DNL Experience Cloud] para [!DNL Target] depende do tempo de vida do perfil do visitante, que é de 14 dias por padrão. Para obter mais informações, consulte [Vida útil do perfil do visitante](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md#visitor-profile-lifetime).

### Identificação do visitante {#visitor-identification}

* Se os parâmetros `vst.*` forem a única coisa que identifica o visitante, o perfil &quot;autenticado&quot; existente não será recuperado, desde que `authState` seja UNAUTHENTICATED (0). O perfil entra em ação somente se `authState` for alterado para AUTENTICADO (1).

  Por exemplo, se o parâmetro `vst.myDataSource.id` for usado para identificar o visitante (onde `myDataSource` é o alias da fonte de dados) e não há MCID ou ID de terceiros, o uso do parâmetro `vst.myDataSource.authState=0` não buscará o perfil, que pode ter sido criado por meio de uma importação dos Atributos do cliente. Se o comportamento desejado for buscar o perfil autenticado, `vst.myDataSource.authState` deve ter o valor de 1 (AUTENTICADO).

* Os seguintes caracteres não podem ser enviados em `mbox3rdPartyID`: sinal de adição (+) e barra invertida (/).

## Usar dados do CRM em [!DNL Target] {#use-crm-data}

Use os dados do CRM em [!DNL Target] carregando um arquivo de dados do cliente para o serviço [!DNL Customer Attributes] e assinando [!DNL Target] nos atributos.

Conclua as etapas a seguir para usar os dados do CRM no [!DNL Target], conforme ilustrado abaixo:

![fluxo de trabalho do crm](/help/main/c-target/c-visitor-profile/assets/crm_workflow.png)

As instruções detalhadas para concluir cada uma das seguintes tarefas podem ser encontradas em [Criar uma fonte de atributo do cliente e carregar o arquivo de dados](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/t-crs-usecase.html?lang=pt-BR).

1. Em [!DNL Experience Cloud], clique no ícone de menu ( ![ícone de menu](/help/main/c-target/c-visitor-profile/assets/menu-icon.png) ) e clique em **[!UICONTROL Atributos do cliente]**.

   ![Pessoas](/help/main/c-target/c-visitor-profile/assets/people.png)

1. Criar um arquivo de dados.

   Exporte os dados do cliente do formato CRM para o para criar um arquivo .csv. Como alternativa, um arquivo zip ou gzip pode ser criado para o upload. Certifique-se de que a primeira linha do arquivo CSV seja o cabeçalho e que todas as linhas (dados do cliente) tenham o mesmo número de entradas.

   A ilustração a seguir mostra um exemplo de arquivo de dados de clientes corporativos:

   ![amostra de crs](/help/main/c-target/c-visitor-profile/assets/CRS_sample.png)

   A ilustração a seguir mostra um exemplo de arquivo .csv de cliente corporativo:

   ![amostra do csv](/help/main/c-target/c-visitor-profile/assets/CRS_CSV_sample.png)

1. Criar a fonte de atributo e fazer upload do arquivo de dados.

   Especifique um Nome e uma Descrição da fonte de dados e a ID do alias. A ID do alias é uma ID exclusiva a ser usada no código de Atributo do Cliente em `VisitorAPI.js`.

   >[!IMPORTANT]
   >
   >O nome da fonte de dados e o nome do atributo não podem conter ponto.

   O arquivo de dados deve estar em conformidade com os requisitos de upload de arquivo e não deve exceder 100 MB. Se o arquivo for muito grande ou os dados tiverem de ser carregados de forma recorrente, os arquivos poderão ser carregados por FTP.

   * **HTTPS:** arraste e solte o arquivo de dados .csv ou clique em **[!UICONTROL Procurar]** para carregar do sistema de arquivos.
   * **FTP:** clique no link do FTP para [carregar o arquivo por meio do FTP](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-upload-attributes-ftp.html?lang=pt-BR). Primeiro, forneça uma senha para o servidor FTP fornecido pela Adobe. Especifique a senha e clique em **[!UICONTROL Concluído]**.

   Em seguida, transfira o arquivo CSV, ZIP ou GZIP para o servidor FTP. Após a transferência ser bem-sucedida, crie um arquivo com o mesmo nome e a extensão `.fin`. Transfira este arquivo vazio para o servidor. Isso indica um Fim de Transferência, e o [!DNL Experience Cloud] começa a processar o arquivo de dados.

1. Validar o esquema.

   O processo de validação possibilita mapear nomes de exibição e descrições para atributos carregados (sequências, números inteiros, números e assim por diante). Mapeie cada atributo para seu tipo de dados, nome de exibição e descrição corretos.

   Clique em **[!UICONTROL Salvar]** após a conclusão da validação do esquema. O tempo de upload do arquivo varia dependendo do tamanho.

   ![Validar esquema](/help/main/c-target/c-visitor-profile/assets/SchemaValidate.png)

1. Configurar assinaturas e ativar a fonte de atributo.

   Clique em **[!UICONTROL Adicionar inscrição]**, em seguida, selecione a solução para inscrever esses atributos. [Configurar assinaturas](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/subscription.html?lang=pt-BR) define o fluxo de dados entre o [!DNL Experience Cloud] e as soluções. Ativar a fonte de atributo permite que os dados fluam para as soluções assinadas. Os registros do cliente que foram carregados são combinados com sinais de ID recebidos do site ou aplicativo. Para os limites que se aplicam a esta etapa, consulte [Limites](#limits).

### Limites {#limits}

Esteja ciente das seguintes limitações ao fazer upload de arquivos de dados e assinar atributos:

| Limite | Valor |
| --- | --- |
| Tamanho máximo de arquivo para cada upload usando o método de HTTP | 100 MB |
| Tamanho máximo de arquivo para cada upload usando o método de FTP | 4 GB |
| Número de atributos permitidos para inscrição | 5 para [!DNL Target Standard] e 200 para [!DNL Target Premium] |

## Usar os atributos do cliente em [!DNL Target] {#use-in-target}

Os atributos do cliente podem ser usados em [!DNL Target] das seguintes maneiras.

### Criar públicos-alvo de direcionamento {#targeting-audiences}

Em [!DNL Target], selecione um atributo do cliente na seção **[!UICONTROL Perfil do Visitante]** ao criar um público-alvo. Todos os atributos do cliente têm o prefixo &lt; data_source_name > na lista. Combine esses atributos como necessário a outros atributos de dados para construir públicos-alvo.

![Público-alvo](/help/main/c-target/c-visitor-profile/assets/TargetAudience.png)

### Criar scripts de perfil usando tokens {#profile-scripts}

Os atributos de cliente podem ser referenciados nos scripts de perfil, usando o formato `crs.get('<Datasource Name>.<Attribute name>')`.

Esse script de perfil pode ser usado diretamente nas ofertas para entrega de atributos que pertencem ao visitante atual.

### Usar mbox3rdPartyID no site {#mbox3rdpartyid}

Para uma implementação bem-sucedida, passe `mbox3rdPartyId` como parâmetro para a mbox global dentro do método `targetPageParams()`. O valor de `mbox3rdPartyId` deve ser definido para a ID do cliente que estava presente no arquivo de dados CSV.

```javascript
<script type="text/javascript">
            function targetPageParams() {
               return 'mbox3rdPartyId=2000578';
            }
</script>
```

### Usar o serviço da Experience Cloud ID {#experience-cloud-id}

Se o serviço da Experience Cloud ID for usado, a ID do cliente e o Estado de autenticação deverão ser definidos para usar os atributos do cliente no direcionamento. Para obter mais informações, consulte [IDs do cliente e Estado de autenticação](https://experienceleague.adobe.com/docs/id-service/using/reference/authenticated-state.html?lang=pt-BR).

Para obter mais informações sobre como usar os Atributos do cliente no [!DNL Target], consulte [Criar e carregar dados de atributos do cliente](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-crs-usecase.html?lang=pt-BR).

## Problemas encontrados com frequência {#issues}

Os seguintes problemas podem ser encontrados ao trabalhar com atributos do cliente e [!DNL Target].

| Problema | Detalhes |
| --- | --- |
| Os atributos do cliente são removidos, pois o perfil é muito grande | Não há limite de caracteres em um campo específico no perfil do usuário, mas se o perfil for maior que 64 K, ele será truncado removendo os atributos mais antigos até que o perfil fique abaixo de 64 K novamente. |
| Atributos não listados na Biblioteca de Público-Alvo em [!DNL Target], mesmo depois de vários dias | Isso geralmente é um problema de conexão do pipeline. Como resolução, peça à equipe de Atributos do cliente para republicar o feed. |
| A entrega não funciona com base no atributo | O perfil ainda não foi atualizado na borda. Como resolução, peça à equipe de Atributos do cliente para republicar o feed. |
| Problemas de implementação | A ID do Visitante não foi passada corretamente (a ID foi passada em `mboxMCGVID` em vez de `setCustomerId`), ou a ID do Visitante foi passada corretamente, mas o estado de AUTENTICAÇÃO não foi definido como Autenticado, ou `mbox3rdPartyId` não foi transmitido corretamente. |
| `mboxUpdate` não foi executado corretamente | `mboxUpdate` não foi executado adequadamente com `mbox3rdPartyId`. |
| Os atributos do cliente não estão sendo importados para [!DNL Target] | Se os dados dos Atributos do cliente não puderem ser encontrados em [!DNL Target], verifique se a importação ocorreu nos últimos *x* dias, onde *x* é o valor [!DNL Target] [Duração do perfil do visitante](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md) (14 dias por padrão). |

## Vídeo de treinamento {#training-video}

+++ Fazer upload de dados offline usando atributos do cliente

Este vídeo mostra como importar CRM offline, suporte técnico, ponto de venda e outros dados de marketing para o serviço [!DNL Customer Attributes] e como associá-los a visitantes que usam suas IDs conhecidas.

>[!VIDEO](https://video.tv.adobe.com/v/17802t1/)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-working-with-customer-attributes.md}}
