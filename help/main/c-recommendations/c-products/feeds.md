---
keywords: recommendations feed;feed;SAINT;ftp;sftp;csv;classificações;análises classificações
description: Saiba como os feeds importam entidades para [!DNL Adobe Target] [!DNL Recommendations] usando arquivos CSV, o formato de feed [!DNL Google Product Search] e as classificações de produto [!DNL Analytics].
title: Como faço para usar os [!UICONTROL Feeds] em [!DNL Target Recommendations]?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=pt-BR#premium newtab=true" tooltip="Consulte o que está incluído no Target Premium."
feature: Recommendations
role: User, Developer
level: Intermediate, Experienced
exl-id: 7b336a9e-23f4-4b09-9c8f-b9cb68162b1b
TQID: 'https://experienceleague.adobe.com/lXXX8XEXGtt1DDMI63Ck4AbCGDjzkxs60oW2nEnc0Go'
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
source-git-commit: 1a728b8cbedd47b1ecd6f3030d4853b444f5791b
workflow-type: tm+mt
source-wordcount: '2810'
ht-degree: 25%
---
# Feeds {#feeds}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como os feeds importam entidades para [!DNL Adobe Target Recommendations], quais tipos de origem estão disponíveis e como criar e monitorar um feed.

>[!ENDSHADEBOX]

Use os feeds para importar entidades no [!DNL Adobe Target Recommendations]. As entidades podem ser enviadas usando arquivos CSV, o formato de feed [!DNL Google Product Search] e as classificações de produto [!DNL Adobe Analytics].

## Visão geral dos feeds {#concept_D1E9C7347C5D4583AA69B02E79607890}

Os feeds permitem passar [entidades](/help/main/c-recommendations/c-products/products.md) ou aumentar seus dados de mbox com informações que ou não estão disponíveis na página, ou não são seguras para serem enviadas diretamente da página. Por exemplo, margem, Custo de Mercadorias Vendidas (COGS) e assim por diante. Os feeds também permitem passar informações detalhadas do item para [!DNL Recommendations], como ID do produto, categoria, nome, mensagem e outros atributos.

Você pode escolher quais colunas do seu arquivo de classificações do produto [!DNL Target] ou do arquivo [!DNL Google Product Search] você deseja enviar para o servidor [!DNL Recommendations].

Esses dados sobre cada item podem ser usados para:

* Exibir valores em designs
* Definir regras de inclusão de critérios
* Classificar itens em diferentes coleções
* Aplicar exclusões às recomendações

As descrições de item podem ser passadas para [!DNL Target] usando feeds ou mboxes. Se [!DNL Target] coletar dados usando um feed de entidade e uma mbox, os dados mais recentes prevalecerão. Normalmente, os dados mais recentes vêm de uma mbox, porque ela é vista com mais frequência. Se, por coincidência, dados do feed de entidade e da mbox chegarem ao mesmo tempo, os dados da mbox serão usados.

As entidades e os atributos de entidade carregados expiram após 61 dias. Isso significa o seguinte:

* O feed deve ser executado pelo menos uma vez por mês para garantir que o conteúdo do catálogo não expire.

* Remover um item do seu arquivo de feed não remove esse item do catálogo. Para remover o item do catálogo, exclua manualmente o item por meio da interface ou da API [!DNL Target]. Ou modifique os atributos do item (como inventário) para garantir que o item seja excluído da consideração.

* Faça upload do arquivo de feed pelo menos a cada 60 dias para evitar uma interrupção nas atividades de recomendações. Se um item não estiver incluído em um arquivo de feed (ou em outro método de atualização de entidade) pelo menos uma vez a cada 60 dias, [!DNL Target] deduzirá que o item não é mais relevante e o removerá do catálogo.

### Lista de feeds

A lista [!UICONTROL Feeds] (**[!UICONTROL Recommendations]** > **[!UICONTROL Feeds]**) fornece informações sobre quaisquer feeds criados. Ele contém as seguintes colunas:

| Coluna | Descrição |
|---|---|
| **Nome** | O nome do feed especificado durante a criação. Para editar o nome de um feed, edite o próprio feed. Quando você salva o feed com o novo nome, ele é atualizado. |
| **Status** | O [status](/help/main/c-recommendations/c-products/feeds.md#concept_E475986720D1400999868B3DFD14A7A0) atual do feed. |
| **Tipo** | Os tipos incluem [CSV](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA), [[!DNL Google Product Feed]](/help/main/c-recommendations/c-products/feeds.md#section_8EFA98B5BC064140B3F74534AA93AFFF) e [Classificações do Analytics](/help/main/c-recommendations/c-products/feeds.md#section_79E430D2C75443BEBC9AA0916A337E0A). |
| **Itens** | Exibe o número de itens no feed. |
| **Agenda** | Exibe o agendamento de atualização do feed: **[!UICONTROL Diariamente]**, **[!UICONTROL Semanalmente]**, **[!DNL Every 2 Weeks]** ou **[!UICONTROL Nunca]**. |
| **Última atualização** | Exibe a data e a hora em que o feed foi atualizado pela última vez e o nome da pessoa que atualizou o feed. |

* Clique no ícone **[!UICONTROL Personalizar Tabela]** ( ![Ícone Personalizar Tabela](/help/main/assets/icons/ColumnSetting.svg) ) para selecionar ou desmarcar as colunas que deseja exibir.
* Clique no ícone **[!UICONTROL Informações]** ( ![ícone Informações](/help/main/assets/icons/InfoOutline.svg) ) para exibir um cartão que exibe a data do último carregamento e a URL do feed.
* Clique no ícone **[!UICONTROL Mais Ações]** ( ![Ícone Mais Ações](/help/main/assets/icons/MoreSmallList.svg) ) para acessar as seguintes ações: **[!UICONTROL Desativar]**, **[!DNL Edit]**, **[!UICONTROL Copiar]** e **[!UICONTROL Excluir]**.

## Tipos de Source {#source-types}

As seções a seguir descrevem os tipos de origem que você pode usar para enviar entidades.

### CSV {#section_65CC1148C7DD448FB213FDF499D35FCA}

Você pode criar um arquivo .csv usando o formato de upload CSV proprietário do [!DNL Adobe]. O arquivo contém as informações de exibição sobre os atributos reservados e personalizados para os seus produtos. Para fazer o upload dos atributos específicos à sua implementação, substitua `CustomN` na linha de cabeçalho pelo nome do atributo que deseja usar. No exemplo abaixo, `entity.Custom1` foi substituído por: `entity.availability`. Em seguida, você pode fazer o upload em massa do arquivo para o servidor [!DNL Recommendations].

O uso do formato .csv tem as seguintes vantagens em relação ao formato de feed [!DNL Google]:

* O formato .csv não requer mapeamentos de campo.
* O formato .csv suporta atributos de vários valores (veja o exemplo abaixo).
* O formato .csv suporta até 100 atributos personalizados. Se você precisar de mais de 100 atributos personalizados, pode criar um segundo arquivo de feed com um conjunto diferentes de atributos personalizados.

Use o método de upload em massa para enviar informações de exibição se não houver mboxes na página ou se desejar complementar as informações de exibição com itens que não estejam disponíveis no site. Por exemplo, talvez você queira enviar informações sobre o inventário que podem não estar publicadas no seu site.

Qualquer dado carregado por meio do arquivo .csv, feed de produto do Google ou feed de classificação de produto do [!DNL Analytics] substitui o valor do atributo da entidade existente no banco de dados. Se você enviar informações de preço via solicitações de mbox e depois enviar valores de preço diferentes no arquivo, os valores no arquivo substituem os valores enviados na solicitação de mbox. Uma exceção a essa regra é o atributo de entidade `categoryId` no qual os valores de categoria são anexados em vez de substituídos até o limite de 250 caracteres.

>[!IMPORTANT]
>
>Não coloque os valores entre aspas duplas ( &quot; ) no arquivo .csv, a menos que seja intencional. Se colocar os valores entre aspas duplas, você poderá removê-los ao incluí-los em outro conjunto de aspas duplas. As aspas duplas que não forem removidas evitarão que o feed do Recomendações carregue corretamente.

Por exemplo, a sintaxe a seguir está incorreta:

```
"Apples "Bananas" Grapes"",
```

A sintaxe a seguir está correta:

```
"Apples ""Bananas"" Grapes""",
```

Observe que não é possível substituir um valor existente por um valor em branco. Passe outro valor em seu lugar para substituir o valor existente. No caso de um preço de venda, uma solução comum é transmitir uma mensagem &quot;NULA&quot; real ou alguma outra mensagem. Você poderá escrever uma regra do modelo para excluir itens com esse valor.

O produto estará disponível na interface de Admin aproximadamente duas horas depois de ter carregado a entidade com sucesso.

+++ Arquivo .csv de exemplo

```
## RECSRecommendations Upload File 
## RECS''## RECS'' indicates a Recommendations pre-process header. Please do not remove these lines. 
## RECS 
## RECSUse this file to upload product display information to Recommendations. Each product has its own row. Each line must contain 19 values and if not all are filled a space should be left. 
## RECSThe last 100 columns (entity.custom1 - entity.custom100) are custom. The name 'customN' can be replaced with a custom name such as 'onSale' or 'brand'. 
## RECSIf the products already exist in Recommendations then changes uploaded here will override the data in Recommendations. Any new attributes entered here will be added to the product''s entry in Recommendations. 
## RECSentity.id,entity.name,entity.categoryId,entity.message,entity.thumbnailUrl,entity.value,entity.pageUrl,entity.inventory,entity.margin,entity.last_updated_by,entity.multi_english,entity.availability,entity.tax_country,entity.tax_region,entity.tax_rate,entity.product_type,entity.item_group_id,entity.color,entity.size,entity.brand,entity.gtin 
na3456,RipCurl Watch with Titanium Dial,Watches & Sport,Cutting edge titanium with round case,https://example.com/s7/na3456_Viewer,425,https://example.com/shop/en-us/na3456_RipCurl,24,0.25,csv,"[""New"",""Web"",""Sales"",""[1,2,34,5]""]",in stock,US,CA,9.25,Shop by Category > Watches,dz1,Titanium,44mm,RipCurl,"075380 01050 5" 
na3457,RipCurl Watch with Black Dial,Watches & Sport,Cutting edge matte black with round case,https://example.com/s7/na3457_Viewer,275,https://example.com/shop/en-us/na3457_RipCurl,24,0.27,csv,"[""New"",""Web"",""Sales"",""[1,2,34,5]""]",in stock,US,CA,9.25,Shop by Category > Watches,dz1,Black,44mm,RipCurl,"075340 01060 7"
```

+++

### [!DNL Google] {#section_8EFA98B5BC064140B3F74534AA93AFFF}

>[!NOTE]
>
>Você não precisa enviar os seus dados para [!DNL Google]. Você pode importar seus próprios dados e agendar atualizações, desde que o arquivo use os nomes de atributo [!DNL Google] predefinidos.

O tipo de feed [!DNL Google Product Search] usa o formato [!DNL Google] em vez do formato CSV proprietário [!DNL Adobe]. Você pode reutilizar um [!DNL Google Product Feed] existente para importar dados do produto para o [!DNL Recommendations].

[!DNL Recommendations] aceita arquivos .xml, .txt e .tsv que seguem a especificação de feed [!DNL Google] e usa os [atributos definidos pelo Google](https://support.google.com/merchants/answer/188494?hl=en&topic=2473824&ctx=topic#US). Especifique a URL ou o local FTP do feed para que o servidor [!DNL Recommendations] possa recuperar o arquivo e criar o catálogo.

Observe que o servidor que hospeda o feed [!DNL Google] deve permitir o método POST.

Lembre-se dos seguintes requisitos e limitações:

* Uma mbox de página de produto ainda é necessária para exibir recomendações nessa página ou rastrear visualizações de produto para algoritmos baseados em visualização.
* Os feeds [!DNL Google] não dão suporte a vários valores para um atributo personalizado.

O feed é executado quando você o salva e ativa e, em seguida, diariamente uma hora depois do tempo de execução inicial.

+++ Feed de exemplo [!DNL Google Product Search] em formato .xml

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?> 
<feed xmlns="https://www.w3.org/2005/Atom" xmlns:ns2="https://base.google.com/ns/1.0" xmlns:ns3="https://base.google.com/cns/1.0"> 
    <title>Product Feed</title> 
    <link href="https://example.com"/> 
    <updated>2017-12-13T08:45:04.918-08:00</updated> 
    <author> 
        <name>Product Feed Author</name> 
    </author> 
    <id>https://example.com</id> 
    <entry> 
        <title>RipCurl Watch with Titanium Dial</title> 
        <description>Cutting edge Titanium with Round case</description> 
        <ns2:id>na3452</ns2:id> 
        <ns2:link>https://example.com/shop/en-us/na3452_RipCurl</ns2:link> 
        <ns2:availability>in stock</ns2:availability> 
        <ns2:condition>NEW</ns2:condition> 
        <ns2:google_product_category>Watches &amp; Sport</ns2:google_product_category> 
        <ns2:gtin>075380 01050 5</ns2:gtin> 
        <ns2:image_link>https://example.com/s7/na3452_Viewer</ns2:image_link> 
        <ns2:mobile_link>https://m.example.com/s7/na3452_Viewer</ns2:mobile_link> 
        <ns2:mpn>71050</ns2:mpn> 
        <ns2:price>425</ns2:price> 
        <ns2:product_review_average>5.0</ns2:product_review_average> 
        <ns2:product_review_count>30</ns2:product_review_count> 
        <ns2:product_type>Shop by Category > Watches </ns2:product_type> 
        <ns2:brand>RipCurl</ns2:brand> 
        <ns2:sale_price>375</ns2:sale_price> 
        <ns2:tax> 
          <ns2:country>US</ns2:country> 
          <ns2:region>CA</ns2:region> 
          <ns2:rate>9.25</ns2:rate> 
          <ns2:tax_ship>y</ns2:tax_ship> 
        </ns2:tax> 
        <ns2:is_bundle>N</ns2:is_bundle> 
    </entry> 
    <entry> 
        <title>RipCurl Watch with Black Dial</title> 
        <description>Cutting edge matte black with Round case</description> 
        <ns2:id>na3453</ns2:id> 
        <ns2:link>https://example.com/shop/en-us/na3453_RipCurl</ns2:link> 
        <ns2:availability>in stock</ns2:availability> 
        <ns2:condition>NEW</ns2:condition> 
        <ns2:google_product_category>Watches &amp; Sport</ns2:google_product_category> 
        <ns2:gtin>075380 013450 5</ns2:gtin> 
        <ns2:image_link>https://example.com/s7/na3453_Viewer</ns2:image_link> 
        <ns2:mobile_link>https://m.example.com/s7/na3453_Viewer</ns2:mobile_link> 
        <ns2:mpn>71050</ns2:mpn> 
        <ns2:price>275</ns2:price> 
        <ns2:product_review_average>4.8</ns2:product_review_average> 
        <ns2:product_review_count>23</ns2:product_review_count> 
        <ns2:product_type>Shop by Category > Watches </ns2:product_type> 
        <ns2:brand>RipCurl</ns2:brand> 
        <ns2:sale_price>249</ns2:sale_price> 
        <ns2:tax> 
          <ns2:country>US</ns2:country> 
          <ns2:region>CA</ns2:region> 
          <ns2:rate>9.25</ns2:rate> 
          <ns2:tax_ship>y</ns2:tax_ship> 
        </ns2:tax> 
        <ns2:is_bundle>N</ns2:is_bundle> 
    </entry> 
</feed> 
```

+++

+++ Feed de amostra [!DNL Google Product Search] em formato .tsv

```
id    title    description    link    price    condition    availability    image_link    tax    shipping_weight    shipping    google_product_category    product_type    item_group_id    color    size    gender    age_group    pattern    brand    gtin    mpn 
na3454    RipCurl Watch with Titanium Dial    Cutting edge titanium with round case    https://example.com/shop/en-us/na3454_RipCurl    425    new    in stock    https://example.com/s7/na3452_Viewer    US:CA:9.25:y    1.5 oz    US:::0.00 USD    Watches & Sport    Shop by Category > Watches    dz1    Black    44mm    male    adult    Solid    RipCurl    075380 01050 5    DZ1437 
na3455    RipCurl Watch with Black Dial    Cutting edge matte black with round case    https://example.com/shop/en-us/na3455_RipCurl    275    new    in stock    https://example.com/s7/na3452_Viewer    US:CA:9.25:y    1.5 oz    US:::0.00 USD    Watches & Sport    Shop by Category > Watches    dz1    Black    44mm    male    adult    Solid    RipCurl    075340 01060 7    DZ1446
```

+++

### [!DNL Analytics] classificações do produto {#section_79E430D2C75443BEBC9AA0916A337E0A}

A classificação do Produto [!DNL Adobe Analytics] é a única classificação disponível para recomendações. Para obter mais informações sobre esse arquivo de classificação, consulte [Sobre classificações](https://experienceleague.adobe.com/docs/analytics/components/classifications/c-classifications.html?lang=pt-BR) no guia *Componentes do Analytics*. É possível que nem todas as informações que você precisa para as recomendações estejam disponíveis em sua implementação atual do, por isso, siga o guia do usuário se desejar adicioná-las ao arquivo de classificações.

>[!IMPORTANT]
>
>Antes de importar dados de entidade para [!DNL Recommendations] usando [!DNL Analytics] classificações de produto, esteja ciente de que este não é o método preferido.
>
> Esteja ciente dos seguintes avisos:
>
>* As atualizações para os atributos da entidade têm um atraso adicional de até 24 horas.
>* [!DNL Target] dá suporte somente a **[!UICONTROL Classificações de Produto]**. O SKU do produto [!DNL Analytics] deve mapear no mesmo nível que o [!DNL Recommendations] `entity.id`. As Classificações personalizadas [!DNL Analytics] podem ser projetadas usando os **[!UICONTROL Serviços da Adobe Consulting]**. Entre em contato com o Gerente de contas se tiver dúvidas.

## Criar um feed {#steps}

Crie um feed para inserir informações sobre os produtos ou serviços no [!DNL Recommendations].

A fonte determina onde [!DNL Recommendations] recupera os dados da entidade que compila seu catálogo.

1. Na interface do [!DNL Target], clique em **[!UICONTROL Recomendações]** > **[!UICONTROL Feeds]** > **[!UICONTROL Criar Feed]**.

   ![Criar página de Feed](../assets/feeds_1.png)

1. Especifique um nome descritivo para o feed.

1. Selecione um **[!UICONTROL Tipo de Source]**.

   * **[!UICONTROL CSV]**
   * **[!UICONTROL Feed do produto Google]**
   * **[!UICONTROL Classificações do Analytics]**

   Para obter informações sobre os tipos de feed do **[!UICONTROL CSV]** e do **[!UICONTROL Feed do Produto Google]**, consulte [tipos de Source](#source-types). Você também pode [baixar um guia CSV de modelo](/help/main/c-recommendations/c-products/assets/EntityFileUploadTemplate.csv) para ajudar a formatar o feed corretamente.

   ![Criar página de Feed](../assets/feeds_2.png)

1. (Condicional) Se você selecionou **[!UICONTROL CSV]** ou **[!UICONTROL Feed do produto Google]**, especifique o local em que o feed pode ser acessado.

   * **FTP**: se você selecionar FTP, forneça as informações do servidor FTP, as credenciais de logon, o nome do arquivo e o diretório do FTP. Você pode usar o FTP com SSL (FTPS) para uploads mais seguros.

     +++ Configurações compatíveis do servidor FTP

     * FTP e FTPS devem ser definidos para usar FTP passivo.
     * Para FTPS, configure o servidor para aceitar as conexões FTPS explícitas.
     * Você pode especificar manualmente uma porta em que a conexão será iniciada (por exemplo, `ftp://ftp.yoursite.com:2121`). Se você não especificar uma porta, a porta FTP ou FTPS padrão será usada.

     +++

   * **SFTP**: digite o nome do host ou endereço IP do servidor SFTP, a porta (padrão: 22), o nome de usuário, o diretório e o nome do arquivo. Para autenticação, forneça uma senha, uma chave privada SSH ou ambas.

     +++ Configurações e limitações do servidor SFTP compatíveis

     * A autenticação usa uma senha, uma chave privada SSH ou ambas. Pelo menos um é necessário.
     * O cliente gera e é proprietário do par de chaves. Instale a chave pública no arquivo `authorized_keys` do usuário SFTP e cole a chave privada no Target como texto PEM. Os tipos de chave aceitos são RSA, Ed25519 e ECDSA, no formato PEM (`-----BEGIN RSA PRIVATE KEY-----`), PKCS#8 (`-----BEGIN PRIVATE KEY-----`) ou OpenSSH (`-----BEGIN OPENSSH PRIVATE KEY-----`).
     * Não há suporte para chaves privadas protegidas por senha. Um feed não pode ser salvo com um.
     * O Target armazena a chave privada criptografada e não a exibe novamente. Para girá-lo, edite o feed e insira a nova chave.
     * Insira um nome de host ou endereço IP simples, sem um prefixo, porta ou caminho `sftp://`. Use o campo Porta para uma porta não-padrão.
     * A chave de host do servidor é aceita na primeira conexão; não é necessária nenhuma troca de impressão digital com o Adobe.
     * O SFTP está disponível na interface do Target e na API do Recommendations, mas não na interface do administrador herdada do Recommendations Classic. A Adobe não hospeda um terminal SFTP, use um servidor hospedado pelo cliente.
     * O servidor SFTP deve ser acessível pela Internet e permitir conexões de entrada dos endereços de download da Adobe Target.

     +++

   * **URL**: se você selecionar **[!UICONTROL URL]**, especifique a URL.

1. (Condicional) Se você selecionou **[!UICONTROL Classificações do Analytics]**, escolha o conjunto de relatórios na lista suspensa.

1. Clique na seta **[!UICONTROL Avançar]** para exibir as opções de **[!UICONTROL Agendar]** e selecione uma opção de atualização:

   * **[!UICONTROL Diariamente]**
   * **[!UICONTROL Semanalmente]**
   * **[!UICONTROL A Cada 2 Semanas]**
   * **[!UICONTROL Nunca]**: não agendar uma atualização. Escolha essa opção se você não quiser que esse feed seja executado.

   ![Criar página de Feed](../assets/feeds_3.png)

1. Especifique o tempo em que deseja que o feed seja executado.

   Essa opção é baseada no fuso horário usado no seu navegador. Se desejar usar uma hora em um fuso horário diferente, deve calcular esse tempo de acordo com o seu fuso horário.

1. Clique na seta **[!UICONTROL Avançar]** para exibir as opções de **[!UICONTROL Mapeamento]** e especifique como deseja mapear seus dados para as definições de [!DNL Target].

   ![Criar página de Feed](../assets/feeds_4.png)

1. (Opcional) se você deseja que o feed pertença a um ambiente (grupo de hosts), selecione o grupo de hosts.

   Por padrão, o feed pertence a todos os grupos de hosts. Isso garante que esses itens neste feed estejam disponíveis em qualquer ambiente. Para obter mais informações, consulte [Hosts](/help/main/administrating-target/hosts.md#concept_516BB01EBFBD4449AB03940D31AEB66E).

1. Clique em **[!UICONTROL Salvar]**.

Depois de criar ou editar um feed, ele é executado imediatamente e, em seguida, é atualizado de acordo com suas configurações. O feed deve sincronizar, processar e indexar antes que seus dados estejam disponíveis. O processamento continua mesmo se você fechar [!DNL Target], e você pode seguir o progresso na lista **[!UICONTROL Feeds]** com o [status do feed](/help/main/c-recommendations/c-products/feeds.md#status).

Durante a indexação, os produtos e cabeçalhos de feed são exibidos antes de valores individuais, de modo que você já pode pesquisar produtos e criar coleções, exclusões, designs e atividades.

O status &quot;Success&quot; significa que o arquivo foi encontrado e analisado corretamente. Seus dados estão disponíveis somente após a indexação, que leva mais tempo para arquivos maiores. Uma falha pode resultar de um URL incorreto ou informações de FTP, um arquivo ausente ou um erro de análise.

## Status do feed e indicadores {#concept_E475986720D1400999868B3DFD14A7A0}

Esta seção descreve os status possíveis do feed e seus indicadores.

### Status do feed {#status}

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
| Falha na importação parcial | Nem todas as linhas do arquivo de feed foram carregadas. Consulte [Falha na importação parcial](#partial-import-failed). |
| **[!UICONTROL Falha ao indexar]** | Ocorreu uma falha na operação de índice. Tente novamente. |
| **[!UICONTROL Servidor Não Encontrado]** | Os locais FTP, SFTP ou URL são inválidos ou inacessíveis. |

#### Falha na importação parcial {#partial-import-failed}

Anteriormente, quando nem todas as linhas eram carregadas, o feed ainda era marcado como sucesso. Isso dava a falsa impressão de que todas as linhas tinham sido carregadas. A mensagem agora declara o que aconteceu: o feed é marcado como falha de importação parcial em vez de sucesso.

O cenário a seguir mostra por que uma importação parcial de feed pode ocorrer:

* Você carregou um arquivo de feed para o ambiente de produção, por exemplo, 100 linhas.
* O feed executou e carregou 80 dessas linhas e descartou 20 linhas devido à formatação incorreta, o campo excedeu os caracteres e assim por diante.
* O feed foi marcado como sucesso na interface do usuário, dando a impressão de que todas as 100 linhas foram carregadas.
* Você está esperando alguns desses 20 produtos no delivery de uma atividade, mas isso não está acontecendo.
* O feed que você carregou tem os detalhes dos produtos em questão, mas você não os vê no back-end ao consultar por meio da API de entidade, o que mostra que eles não estão no back-end.

Para atualizar um feed (por exemplo, para fazer alterações na sua configuração de feed ou arquivo de feed), abra o feed, faça qualquer alteração desejada e clique em **[!UICONTROL Salvar]**. As entidades carregadas expiram após 61 dias. Consulte a observação na [Visão geral dos feeds](#concept_D1E9C7347C5D4583AA69B02E79607890) para saber a frequência do upload.

### Indicadores de status do feed {#section_3C8A236C5CB84C769A9E9E36B8BFABA4}

O indicadores de status do feed a seguir são exibidos na coluna **[!UICONTROL Status]**:

| Indicador de status | Descrição |
|--- |--- |
| Indicador de status verde | Quando um feed acaba de indexar de modo bem-sucedido, um ponto de status verde indica que o feed está em um estado bem-sucedido. |
| Indicador de status amarelo | Quando um feed ou índice de feed é atrasado em 25% da frequência de feed, um ponto de status amarelo é exibido. Por exemplo, um ponto amarelo é exibido para um feed definido para execução diária, se o índice não tiver sido concluído seis horas após o horário agendado. Observação: assim que o status do feed for &quot;Aguardando para fila de índice&quot;, os novos valores atualizados estarão disponíveis no processamento de entrega e critérios. |
| Indicador de status branco | Quando um feed não está agendado, um ponto de status branco indica que o feed ainda não foi executado. |
| Indicador de status vermelho | Se o feed não carregar dados no servidor, um indicador de status vermelho será mostrado. |

Considere os exemplos a seguir:

**Exemplo 1:**

* Primeiro dia: o feed é processado diariamente às 9h PST.
* Dia dois: são 15h30 e o feed não funciona desde ontem às 9h.

O status deve ser amarelo, pois o índice deveria ter sido executado há aproximadamente 6,5 horas. 6,5 horas +24 é 127% da janela de feed.

**Exemplo 2:**

* 1 de janeiro: o feed mensal é processado às 9:00 PST.
* 3 de fevereiro: são 10h e o feed não é executado por um mês, um dia e uma hora atrás.

O status deve ser amarelo, pois o índice deveria ter sido executado há aproximadamente um dia e uma hora. Embora isso seja somente (31+(1/25))/30 = 1,03% da configuração de frequência, ultrapassou o máximo de atraso de um dia.

## Vídeos de treinamento

Os vídeos a seguir contêm mais informações sobre os conceitos discutidos neste artigo.

+++ Noções básicas sobre feeds no Recommendations

Este vídeo contém as seguintes informações:

* Entender a finalidade dos feeds
* Entender o valor dos feeds

>[!VIDEO](https://video.tv.adobe.com/v/33963?captions=por_br)

+++

+++ Criar um feed

Este vídeo contém as seguintes informações:

* Configurar um feed
* Saber qual tipo de feed usar

>[!VIDEO](https://video.tv.adobe.com/v/33962?captions=por_br)

+++

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-c-products-feeds.md}}
